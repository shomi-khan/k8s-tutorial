# Chapter 08: Application Healthy কি না?

[← Tutorial home](../../README.md) · [← Chapter 07: Scheduling](../07-scheduling/README.md)

ByteBistro-র নতুন Backend Pod Kubernetes-এ `Running` দেখাচ্ছে। কিন্তু application এখনো database connection তৈরি করছে। এই সময়ে request এলে error হতে পারে। আবার process চললেও application-এর ভেতরে deadlock তৈরি হয়ে request handle করা বন্ধ হতে পারে।

তাই **Running**, **Ready** এবং **Healthy** এক অর্থে ব্যবহার করা যাবে না। এই chapter-এ Startup, Readiness ও Liveness probe কীভাবে আলাদা সমস্যার উত্তর দেয়, তা শিখব।

## 1. Container Running মানেই User-এর জন্য Ready নয়

Pod-এর phase `Running` মানে Pod একটি Node-এ bind হয়েছে, তার সব container তৈরি হয়েছে এবং অন্তত একটি container running, starting অথবা restarting অবস্থায় আছে। এটি শুধু Kubernetes-এর lifecycle status। Application customer-এর request নিতে প্রস্তুত কি না, সেটি এর দ্বারা নিশ্চিত হয় না।

উদাহরণ:
- Application process চলছে, কিন্তু database migration এখনো শেষ হয়নি।
- HTTP server start হয়েছে, কিন্তু cache warm-up চলছে।
- Process alive, কিন্তু internal deadlock-এর কারণে request handle করছে না।

এখানে তিনটি আলাদা প্রশ্ন আছে:

- **Running:** Container process চলছে কি?
- **Ready:** Pod এখন Service-এর traffic নিতে পারবে কি?
- **Healthy:** Application-এর প্রয়োজনীয় কাজ সঠিকভাবে করছে কি?

Kubernetes-এর Ready condition এবং Probe দিয়ে application-এর readiness ও liveness-এর নির্দিষ্ট দিক পরীক্ষা করা যায়। কিন্তু কোনো probe success করলেই পুরো business workflow ঠিকমতো চলছে, এমন নিশ্চয়তা পাওয়া যায় না।

## 2. Service-এর সঙ্গে Readiness-এর সম্পর্ক

ByteBistro-এর Backend Deployment-এর সামনে একটি Service আছে। Service-এর selector matching Pod খুঁজে পায়, আর EndpointSlice controller তাদের endpoint তথ্য প্রকাশ করে।

Pod Ready না থাকলে তার endpoint সাধারণত Service-এর নতুন traffic নেওয়ার জন্য eligible থাকে না। ফলে application startup-এর মধ্যে থাকলে বা সাময়িকভাবে request নিতে না পারলে Service সাধারণত সেই Pod-এ নতুন request পাঠায় না।

Readiness probe fail করলে container restart হয় না। Pod শুধু Service traffic নেওয়ার জন্য unready হয়ে যায়।

## 3. তিনটি Probe, তিনটি আলাদা প্রশ্ন

| Probe | প্রশ্ন | Failure হলে |
|---|---|---|
| Startup | Application startup শেষ করেছে? | Failure threshold পূরণ হলে kubelet container terminate করে; এরপর Pod-এর `restartPolicy` অনুযায়ী restart হবে কি না নির্ধারিত হয় |
| Readiness | এখন traffic নিতে প্রস্তুত? | Pod Ready নয়; Service endpoint traffic-এর জন্য eligible থাকে না |
| Liveness | Application আটকে গেছে বা recover করা দরকার? | Failure threshold পূরণ হলে kubelet container terminate করে; এরপর Pod-এর `restartPolicy` অনুযায়ী restart হবে কি না নির্ধারিত হয় |

### Startup probe

কিছু application start হতে অনেক সময় নেয়। Startup probe না থাকলে aggressive liveness probe application startup শেষ হওয়ার আগেই তাকে restart করতে পারে।

Startup probe configure করা থাকলে এটি সফল না হওয়া পর্যন্ত readiness ও liveness probe চালু হয় না। Startup probe নির্ধারিত সংখ্যকবার fail করলে kubelet container terminate করে। এরপর Pod-এর `restartPolicy` অনুযায়ী container আবার চালু হবে কি না ঠিক হয়। Deployment-এর সাধারণ Pod-এ `restartPolicy: Always`, তাই container restart হয়।

### Readiness probe

Readiness probe বলে application এখন request নিতে পারবে কি না। Database connection তৈরি না হওয়া, cache warm-up বা temporary overload-এর কারণে application সাময়িকভাবে traffic নিতে না পারলে readiness failure হতে পারে।

Readiness failure container restart করে না। Application আবার ready হলে Pod Ready condition True হতে পারে এবং Service endpoint আবার eligible হয়।

### Liveness probe

Liveness probe পরীক্ষা করে application এমন অবস্থায় আছে কি না, যেখান থেকে নিজে recover করতে পারবে। Process alive হলেও internal deadlock বা stuck state থাকলে liveness probe fail করতে পারে। Failure threshold পূরণ হলে kubelet container terminate করে। এরপর Pod-এর `restartPolicy` অনুযায়ী container আবার চালু হবে কি না নির্ধারিত হয়। Deployment-এর সাধারণ Pod-এ `restartPolicy: Always`, তাই container restart হয়। সাধারণত Pod object ও তার UID একই থাকে; container restart count বাড়ে। Pod object replace হওয়া আলাদা ঘটনা, যা Deployment/ReplicaSet-এর মতো controller পরিচালনা করে।

Liveness probe-এ external database ping যোগ করলে database outage-এর সময় সব Pod একসঙ্গে restart হতে পারে। তাই liveness check সাধারণত application-এর নিজের recoverability যাচাই করবে; dependency readiness আলাদাভাবে readiness probe-এ বিবেচনা করা যায়।

## 4. Probe কীভাবে পরীক্ষা করে?

Kubernetes কয়েক ধরনের probe mechanism দেয়:

- **HTTP GET:** নির্দিষ্ট path-এ request পাঠায়। HTTP response status 200–399 হলে success।
- **TCP Socket:** নির্দিষ্ট port-এ connection establish করতে পারলে success।
- **Exec:** Container-এর ভিতরে command চালায়; exit code 0 হলে success।
- **gRPC:** gRPC হলো Remote Procedure Call (RPC)-ভিত্তিক communication framework। gRPC probe application-এর নির্ধারিত health-check service-কে জিজ্ঞেস করে সেটি healthy কি না।

Node-এর kubelet Probe চালায়। Probe endpoint হালকা ও দ্রুত হওয়া ভালো, কারণ kubelet নির্দিষ্ট সময় পরপর বারবার পরীক্ষা করে।

## 5. Probe timing-এর গুরুত্বপূর্ণ setting

~~~yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
~~~

- **initialDelaySeconds:** Container start হওয়ার পর প্রথম probe-এর আগে কতক্ষণ অপেক্ষা করবে।
- **periodSeconds:** পরপর probe attempt-এর মধ্যবর্তী সময়।
- **timeoutSeconds:** একটি probe response-এর জন্য সর্বোচ্চ কতক্ষণ অপেক্ষা করবে।
- **failureThreshold:** পরপর কতটি failure হলে probe-কে failed ধরা হবে।

Probe configuration-এর YAML structure এভাবে পড়বে:

- **`readinessProbe`**: container specification-এর field; Pod-এর root-level field নয়।
- **`httpGet`**: kubelet-কে HTTP request দিয়ে পরীক্ষা করতে বলে।
- **`path`**: request-এর URL path।
- **`port`**: container-এর কোন port-এ request পাঠানো হবে।
- **`initialDelaySeconds`**: container শুরু হওয়ার পর প্রথম probe-এর আগে কতক্ষণ অপেক্ষা করবে।
- **`periodSeconds`**: কতক্ষণ পরপর probe চালাবে।
- **`timeoutSeconds`**: একটি probe response-এর জন্য সর্বোচ্চ কতক্ষণ অপেক্ষা করবে।
- **`failureThreshold`**: পরপর কতটি failure হলে probe failed ধরা হবে।
- একই ধরনের structure `startupProbe` ও `livenessProbe`-এর জন্যও ব্যবহার করা যায়। Indentation দেখে বোঝো probe-টি নির্দিষ্ট container-এর child field.

Startup probe-এর `failureThreshold × periodSeconds` ব্যবহার করে startup-এর জন্য আনুমানিক failure window হিসাব করা যায়। তবে প্রথম probe কখন শুরু হচ্ছে এবং container কখন চালু হচ্ছে, তার ওপর বাস্তব সময় কিছুটা বদলাতে পারে।

## 6. Probe configuration-এর উদাহরণ

~~~yaml
containers:
  - name: backend
    image: traefik/whoami:v1.11.0
    ports:
      - containerPort: 80
    startupProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 5
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 5
      failureThreshold: 2
    livenessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 10
      failureThreshold: 3
~~~

এখানে startup probe-এর failure window আনুমানিক 150 সেকেন্ড। Startup success না হওয়া পর্যন্ত readiness ও liveness probe চলবে না।

এই উদাহরণে whoami server-এর root path দিয়ে তিনটি probe-ই পরীক্ষা হচ্ছে। বাস্তব Backend-এ আলাদা endpoint ব্যবহার করা ভালো হতে পারে, যেমন **/startup**, **/ready** এবং **/healthz**। Endpoint-এর semantics application team-কে নির্ধারণ করতে হবে।

## 7. Probe design-এর সতর্কতা

- Readiness check এমন হওয়া উচিত যা সত্যিই traffic নিতে পারার অবস্থা বোঝায়।
- Liveness check-এ external database ping যোগ করলে database outage-এ সব Pod একসঙ্গে restart হতে পারে।
- Liveness probe খুব aggressive হলে startup বা temporary pause-এ অযথা restart হবে।
- Probe endpoint-এর কাজ lightweight রাখা ভালো।
- Probe success মানেই end-to-end user journey বা সব downstream dependency healthy, এমন নিশ্চয়তা নয়।
- Startup, readiness ও liveness একই endpoint ব্যবহার করতেই হবে, এমন নয়। প্রতিটি probe-এর উদ্দেশ্য অনুযায়ী endpoint design করো।

## 8. Lab 08: Probe behavior পরীক্ষা

[Lab 08: Startup, readiness ও liveness](labs/08-probes.md)

Lab-এ একটি Deployment ও Service তৈরি করবে। Startup probe ইচ্ছাকৃতভাবে fail করিয়ে container restart দেখবে। Readiness probe fail করিয়ে EndpointSlice-এ endpoint-এর eligibility পরীক্ষা করবে। সবশেষে liveness probe fail করিয়ে restart count বাড়তে দেখবে।

## Checkpoint

1. Pod Running কিন্তু Ready false হতে পারে কেন?
2. Readiness failure-এ container restart হয় কি?
3. Startup probe success না হওয়া পর্যন্ত অন্য probe-গুলো কী করে?
4. Liveness probe failure threshold পূরণ হলে কী ঘটে?
5. Database outage হলে liveness probe কীভাবে ভুলভাবে সব Pod restart করাতে পারে?
6. periodSeconds ও failureThreshold একসঙ্গে probe failure detection time-এ কী প্রভাব ফেলে?
7. Probe success কি application-এর সব dependency healthy প্রমাণ করে?

## Next Chapter

[Chapter 09: Kubernetes Security ও RBAC](../09-security/README.md)

এবার ByteBistro team-এর সব developer যেন production Secret বা সব Namespace-এর resource access করতে না পারে, সে ব্যবস্থা করব।

## Further Reading

- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
