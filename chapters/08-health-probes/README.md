# Chapter 08: Application Healthy কি না?

[← Tutorial home](../../README.md) · [← Chapter 07: Scheduling](../07-scheduling/README.md)

ByteBistro-র নতুন Backend Pod Kubernetes-এ Running দেখাচ্ছে। কিন্তু application এখনো database connection তৈরি করছে। এই সময় request পাঠালে error হতে পারে। আবার process জীবিত থাকলেও application deadlock হয়ে request handle করতে না পারে।

তাই **Running**, **Ready** এবং **Healthy** একই কথা নয়। এই chapter-এ Startup, Readiness ও Liveness probe-এর পার্থক্য শিখব।

## 1. Container Running মানেই User-এর জন্য Ready নয়

Pod-এর phase **Running** মানে Pod একটি Node-এ bind হয়েছে, তার সব container তৈরি হয়েছে এবং অন্তত একটি container running, starting বা restarting অবস্থায় আছে। এটি শুধু Kubernetes-এর lifecycle status। Application customer-এর request নিতে প্রস্তুত কি না, সেটি এর দ্বারা নিশ্চিত হয় না।

উদাহরণ:
- Application process চলছে, কিন্তু database migration এখনো শেষ হয়নি।
- HTTP server start হয়েছে, কিন্তু cache warm-up চলছে।
- Process alive, কিন্তু internal deadlock-এর কারণে request handle করছে না।

এখানে তিনটি আলাদা প্রশ্ন আছে:

- **Running:** Container process চলছে কি?
- **Ready:** Pod এখন Service-এর traffic নিতে পারবে কি?
- **Healthy:** Application-এর প্রয়োজনীয় কাজ সঠিকভাবে করছে কি?

Kubernetes-এর Ready condition ও Probe দিয়ে readiness/liveness-এর কিছু অংশ পরীক্ষা করা যায়। কিন্তু কোনো probe success মানেই পুরো business workflow healthy, এমন নয়।

## 2. Service-এর সঙ্গে Readiness-এর সম্পর্ক

ByteBistro-এর Backend Deployment-এর সামনে একটি Service আছে। Service-এর selector matching Pod খুঁজে পায়, আর EndpointSlice controller তাদের endpoint তথ্য প্রকাশ করে।

Pod Ready না হলে তার endpoint সাধারণত Service traffic-এর জন্য eligible থাকে না। ফলে application start হচ্ছে বা সাময়িকভাবে traffic নিতে পারছে না, এমন Pod-এ Service নতুন request পাঠায় না।

Readiness failure container restart করে না। এটি শুধু Pod-কে traffic-এর জন্য unready করে।

## 3. তিনটি Probe, তিনটি আলাদা প্রশ্ন

| Probe | প্রশ্ন | Failure হলে |
|---|---|---|
| Startup | Application startup শেষ করেছে? | Failure threshold পূরণ হলে kubelet container terminate করে; এরপর Pod-এর `restartPolicy` অনুযায়ী restart হবে কি না নির্ধারিত হয় |
| Readiness | এখন traffic নিতে প্রস্তুত? | Pod Ready নয়; Service endpoint traffic-এর জন্য eligible থাকে না |
| Liveness | Application আটকে গেছে বা recover করা দরকার? | Failure threshold পূরণ হলে kubelet container terminate করে; এরপর Pod-এর `restartPolicy` অনুযায়ী restart হবে কি না নির্ধারিত হয় |

### Startup probe

কিছু application start হতে অনেক সময় নেয়। Startup probe না থাকলে aggressive liveness probe application startup শেষ হওয়ার আগেই তাকে restart করতে পারে।

Startup probe configure থাকলে এটি success না হওয়া পর্যন্ত readiness ও liveness probe execution শুরু হয় না। Startup probe বারবার fail করলে failure threshold পূরণ হওয়ার পর kubelet container terminate করে। এরপর Pod-এর `restartPolicy` অনুযায়ী container আবার চালু হবে কি না নির্ধারিত হয়। Deployment-এর সাধারণ Pod-এ `restartPolicy: Always`, তাই container restart হয়।

### Readiness probe

Readiness probe বলে application এখন request নিতে পারবে কি না। Database connection তৈরি না হওয়া, cache warm-up বা temporary overload-এর কারণে application সাময়িকভাবে traffic নিতে না পারলে readiness failure হতে পারে।

Readiness failure container restart করে না। Application আবার ready হলে Pod Ready condition True হতে পারে এবং Service endpoint আবার eligible হয়।

### Liveness probe

Liveness probe application process recoverable অবস্থায় আছে কি না পরীক্ষা করে। Process alive হলেও internal deadlock বা stuck state থাকলে liveness probe fail করতে পারে। Failure threshold পূরণ হলে kubelet container terminate করে। এরপর Pod-এর `restartPolicy` অনুযায়ী container আবার চালু হবে কি না নির্ধারিত হয়। Deployment-এর সাধারণ Pod-এ `restartPolicy: Always`, তাই container restart হয়। সাধারণত Pod object ও তার UID একই থাকে; container restart count বাড়ে। Pod object replace হওয়া আলাদা ঘটনা, যা Deployment/ReplicaSet-এর মতো controller পরিচালনা করে।

Liveness probe-এ external database ping যোগ করলে database outage-এর সময় সব Pod একসঙ্গে restart হতে পারে। তাই liveness check সাধারণত application-এর নিজের recoverability যাচাই করবে; dependency readiness আলাদাভাবে readiness probe-এ বিবেচনা করা যায়।

## 4. Probe কীভাবে পরীক্ষা করে?

Kubernetes কয়েক ধরনের probe mechanism দেয়:

- **HTTP GET:** নির্দিষ্ট path-এ request পাঠায়। HTTP response status 200–399 হলে success।
- **TCP Socket:** নির্দিষ্ট port-এ connection establish করতে পারলে success।
- **Exec:** Container-এর ভিতরে command চালায়; exit code 0 হলে success।
- **gRPC:** gRPC হলো Remote Procedure Call (RPC)-ভিত্তিক communication framework। gRPC probe application-এর নির্ধারিত health-check service-কে জিজ্ঞেস করে সেটি healthy কি না।

Probe চালায় Node-এর kubelet। Probe endpoint lightweight হওয়া ভালো, কারণ kubelet নির্দিষ্ট interval-এ বারবার পরীক্ষা করে।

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

Startup probe-এর **failureThreshold × periodSeconds** দিয়ে startup-এর জন্য আনুমানিক সর্বোচ্চ সময় হিসাব করা যায়। তবে প্রথম probe-এর timing ও container startup-এর কারণে বাস্তবে কিছু পার্থক্য হতে পারে।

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

Lab-এ একটি Deployment ও Service তৈরি করবে। Startup probe fail করিয়ে restart observe করবে, readiness failure দিয়ে EndpointSlice-এর traffic eligibility দেখবে, এবং liveness failure দিয়ে container restart count বাড়তে দেখবে।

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
