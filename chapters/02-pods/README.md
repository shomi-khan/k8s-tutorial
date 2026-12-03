# Chapter 02: Pod-এর ভেতরে কী ঘটে?

> ByteBistro-এর প্রথম web workload চলছে। এবার Engineering Team জানতে চায়, Kubernetes কেন container-কে সরাসরি manage না করে Pod নামের একটি unit-এর মধ্যে রাখে।

[← Tutorial home](../../README.md) · [← Chapter 01](../01-kubernetes-architecture/README.md)

## ByteBistro-র নতুন প্রশ্ন: Web application-এর পাশে helper চালাতে হবে

ByteBistro-র menu web application এখন একটি Pod-এ চলছে। Team একটি ছোট diagnostic helper চালিয়ে দেখতে চায়, যেটি একই Pod-এর network ব্যবহার করে web application-এর endpoint-এ request পাঠাবে।

শুরুতেই একটি বিষয় পরিষ্কার করি: application healthy কি না, তা বোঝানোর জন্য সাধারণত আলাদা helper container বানানোর প্রয়োজন নেই। Kubernetes-এ readiness ও liveness probe-এর মতো ব্যবস্থা আছে, যা Chapter 08-এ শিখব। এই chapter-এ helper container ব্যবহার করছি শুধু একই Pod-এর দুই container কীভাবে `localhost` দিয়ে যোগাযোগ করে, তা দেখানোর জন্য।

Helper-টি যদি আলাদা machine বা আলাদা Pod-এ চলে, তাহলে সেটিকে web application-এর address খুঁজে নিতে হবে এবং network দিয়ে connect করতে হবে। কিন্তু helper আর web application যদি একই lifecycle-এ থাকে এবং তাদের একে অপরের সঙ্গে localhost দিয়ে কথা বলার প্রয়োজন হয়, তাহলে Kubernetes-এ কোন unit-এ রাখা উচিত?

এই প্রশ্নের উত্তর বুঝতে Pod-এর ভিতরের গঠন জানতে হবে।

## 1. Container থাকলে Pod কেন?

Chapter 01-এ আমরা একটি whoami server container-কে Pod-এর মধ্যে চালিয়েছি। প্রশ্ন হলো, Kubernetes সরাসরি container-কে deployable unit বানাল না কেন?

একটি container application process ও তার filesystem/runtime environment দেয়। কিন্তু বাস্তব application-এ কখনো একাধিক closely related process একসঙ্গে কাজ করে। তাদের একই network identity, shared file বা lifecycle boundary দরকার হতে পারে।

Kubernetes সম্পর্কিত container-গুলোকে একটি **Pod**-এর মধ্যে রাখে। Pod-কে এমন একটি execution environment হিসেবে ভাবতে পারো, যার মধ্যে এক বা একাধিক container একসঙ্গে চলে।

Pod-এর গুরুত্বপূর্ণ বৈশিষ্ট্য:

- **একটি network identity:** Pod-এর container-গুলো একই network namespace share করে। তাই তারা একই Pod IP ব্যবহার করে এবং localhost দিয়ে একে অপরের application-এ connect করতে পারে।
- **Shared storage ব্যবহারের সুযোগ:** Pod-এ volume declare করা যায়। যে container-এর volume mount দরকার, তার specification-এ সেটি আলাদাভাবে mount করতে হয়।
- **একটি scheduling ও lifecycle boundary:** Scheduler Pod-কে একটি unit হিসেবে Node-এ place করে। Pod-এর container-গুলো একই Node-এ চলে এবং Pod-এর lifecycle-এর অংশ হয়।

তাই **Pod হলো এক বা একাধিক সম্পর্কিত container-এর group, যারা একই network identity এবং নির্দিষ্ট shared resource ব্যবহার করে।**

সাধারণ application-এর ক্ষেত্রে একটি Pod-এ একটি container রাখাই সবচেয়ে প্রচলিত। একাধিক container তখনই রাখব, যখন তাদের একই lifecycle ও network/storage context share করার বাস্তব প্রয়োজন আছে।

একটি গুরুত্বপূর্ণ সীমা মনে রাখো: একই Pod-এর container-গুলো একই network namespace share করলেও প্রত্যেকটির root filesystem আলাদা। তাই একটি container-এর file অন্য container থেকে সরাসরি দেখা যায় না। File share করতে Pod-এ volume declare করে প্রয়োজনীয় container-গুলোতে mount করতে হয়। একই Pod-এ থাকলেও প্রতিটি container-এর process নিজ নিজ container environment-এ চলে।

## 2. Pod-এর mental model

~~~mermaid
flowchart TD
  N["Node"] --> P["Pod: menu-web"]
  P --> NET["Shared network namespace"]
  NET --> IP["One Pod IP"]
  P --> C1["Application container"]
  P --> C2["Optional helper container"]
  P --> V["Optional shared volume"]
  C1 --> PORT["Listens on port 80"]
  C2 --> LOCAL["Can connect to localhost:80"]
~~~

Pod কোনো Virtual Machine নয়। Pod-এর container-গুলো Node-এর Operating System kernel share করে। তবে Kubernetes container runtime-এর মাধ্যমে Pod-এর জন্য আলাদা network namespace এবং প্রয়োজনীয় isolation তৈরি হয়। Chapter 01-এ VM ও container-এর kernel sharing-এর ধারণা দেখেছ।

একটি Pod সবসময় একটি Node-এই চলে। Pod-এর কোনো container restart হলেও Pod object একই থাকতে পারে। কিন্তু Pod delete করে নতুন Pod তৈরি করলে সেটি নতুন object হবে এবং তার UID আলাদা হবে। নতুন Pod-টি অন্য Node-এও schedule হতে পারে।

## 3. Pod object: metadata, spec, status

Kubernetes-এ Pod একটি API object। এর তিনটি গুরুত্বপূর্ণ অংশ:

- **metadata:** নাম, Namespace, label ও UID-এর মতো পরিচিতি।
- **spec:** তুমি কী চাও, যেমন container image, command, volume, resource request ও restart policy।
- **status:** Kubernetes বর্তমানে Pod সম্পর্কে কী observe করেছে, যেমন phase, Pod IP, container state ও condition।

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: menu-web
  namespace: bytebistro-ch01
  labels:
    app: menu-web
spec:
  containers:
    - name: web
      image: traefik/whoami:v1.11.0
      ports:
        - name: http
          containerPort: 80
~~~

এখানে `metadata.name` Pod-এর নাম, `namespace` resource-টিকে আলাদা group-এ রাখে এবং `labels` key-value metadata দেয়। `spec.containers` বলে কোন image থেকে container চালাতে হবে।

এখানে YAML-এর `metadata` অংশটি Pod-এর পরিচয়, আর `spec` অংশটি Pod-এর কাঙ্ক্ষিত configuration। `containers` একটি list, তাই প্রতিটি container-এর আগে `-` আছে। `ports`-ও list; এর `containerPort` application-এর ব্যবহৃত port-এর তথ্য ঘোষণা করে, নিজে থেকে port খুলে দেয় না। এই nesting-এ `name`, `image` ও `ports` প্রতিটি container item-এর child field।

`spec`-এ তুমি কী চাও তা লেখা থাকে; `status`-এ Kubernetes বাস্তবে কী দেখছে তা থাকে। যেমন, `spec`-এ whoami server image চাইলেও image download ব্যর্থ হলে `status`-এ container এখনো চালু হয়নি দেখা যাবে। `status` edit করে application চালু করা যায় না।

## 4. Pod তৈরি হলে কী ঘটে?

Pod manifest API Server-এ পাঠালে API Server object validate করে এবং Kubernetes API-তে সংরক্ষণের workflow পরিচালনা করে। Pod-এর Node নির্ধারিত না থাকলে Scheduler API object watch করে এবং উপযুক্ত Node বেছে নিয়ে Pod-কে সেই Node-এর সঙ্গে bind করে। সেই Node-এর kubelet Pod-এর specification দেখে Container Runtime-কে container চালাতে বলে।

~~~mermaid
sequenceDiagram
  participant U as kubectl
  participant A as API Server
  participant S as Scheduler
  participant K as kubelet
  participant R as Container Runtime
  U->>A: ① Submit Pod manifest
  A-->>U: ② Accept the API request
  S->>A: ③ Watch for unscheduled Pods
  A-->>S: ④ Notify Scheduler about the Pod
  S->>A: ⑤ Bind Pod to a suitable Node
  K->>A: ⑥ Watch Pods assigned to this Node
  A-->>K: ⑦ Notify kubelet about the assigned Pod
  K->>R: ⑧ Ensure Pod containers are running
  R-->>K: ⑨ Return container state
  K->>A: ⑩ Report Pod status
~~~

এবার numbered sequence ধরে পড়ো:

1. **Pod request:** `kubectl` Pod manifest API Server-এ পাঠায়।
2. **API acceptance:** API Server request validate ও process করে Pod object সংরক্ষণ করে এবং client-কে response দেয়।
3. **Scheduler watch:** Scheduler unscheduled Pod-এর জন্য API Server-এ watch করে। এটি সাধারণত আগে থেকেই active থাকে।
4. **Pod observed:** নতুন unscheduled Pod তৈরি হলে API Server Scheduler-কে পরিবর্তনটি জানায়।
5. **Node binding:** Scheduler উপযুক্ত Node নির্বাচন করে Pod-টিকে সেই Node-এর সঙ্গে bind করে।
6. **kubelet watch:** প্রতিটি Node-এর kubelet নিজের Node-এ assigned Pod-এর জন্য watch করে। এই watch-ও আগে থেকেই active থাকে।
7. **Assigned Pod observed:** API Server সংশ্লিষ্ট Node-এর kubelet-কে assigned Pod-এর পরিবর্তন জানায়।
8. **Container start:** kubelet Container Runtime-কে Pod-এর container-গুলো ensure করার নির্দেশ দেয়।
9. **Runtime response:** Runtime container-এর state kubelet-কে জানায়।
10. **Status report:** kubelet Pod-এর status API Server-এ update করে।

**মনে রাখবে:** Scheduler Pod-কে Node-এ bind করে, কিন্তু container চালায় না। kubelet নিজের Node-এর Pod-এর desired state বাস্তবায়নে Container Runtime ব্যবহার করে। Watch ধাপগুলো event পাওয়ার ক্রম বোঝায়, watch connection তৈরি হওয়ার ক্রম নয়।



এটি simplified flow। Scheduler container চালায় না; kubelet-ও API Server-এর বিকল্প নয়। প্রত্যেকের দায়িত্ব আলাদা। API Server, Scheduler ও Controller-এর বিস্তারিত Chapter 10-এ দেখব।

JSONPath দিয়ে object-এর নির্দিষ্ট field বের করা যায়। যেমন `kubectl get pod menu-web -o jsonpath='{.metadata.uid}'` Pod-এর metadata থেকে UID বের করে। `{.metadata.uid}` হলো field-এর path: `metadata` object-এর ভেতরের `uid` field। `-o` output format বেছে নেয়; `jsonpath` পুরো object না দেখিয়ে শুধু চাওয়া value দেখায়।

## 5. Pod-এর container-গুলো কী share করে?

একটি Pod-এর সব container একই network namespace share করে। তাই তারা একই Pod IP ব্যবহার করে এবং `localhost` দিয়ে একে অপরের application port-এ connect করতে পারে। যেমন web container port 80-এ listen করলে helper container `http://127.0.0.1:80` ব্যবহার করে সেটিতে পৌঁছাতে পারে।

~~~mermaid
flowchart LR
  P["One Pod IP"] --> N["Shared network namespace"]
  N --> A["Web container: port 80"]
  N --> B["Helper: localhost:80"]
~~~

যেহেতু তারা একই network namespace share করে, তাই তাদের IP address ও port space-ও এক। ফলে দুই container একই port-এ listen করতে চাইলে port conflict হবে।

Pod-এর container-গুলো volume দিয়ে file share করতে পারে। তবে volume declare করলেই সব container-এ স্বয়ংক্রিয়ভাবে mount হয় না। Pod specification-এ volume declare করতে হয় এবং যে container-এর দরকার, তার `volumeMounts`-এ mount করতে হয়।

উদাহরণ হিসেবে, একই `emptyDir` volume দুই container-এ আলাদা path-এ mount করা যায়:

~~~yaml
spec:
  volumes:
    - name: shared-data
      emptyDir: {}
  containers:
    - name: web
      image: traefik/whoami:v1.11.0
      volumeMounts:
        - name: shared-data
          mountPath: /shared
    - name: helper
      image: busybox:1.36.1
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: shared-data
          mountPath: /data
~~~

এখন web container-এর `/shared` এবং helper container-এর `/data` একই volume-এর আলাদা mount path। এই উদাহরণে whoami server ওই directory-র file serve করে না; mount দেখানোর জন্য path ব্যবহার করা হয়েছে। `emptyDir` Pod-এর সঙ্গে তৈরি হয়; container restart হলেও থাকে, কিন্তু Pod delete হলে মুছে যায়। Persistent storage-এর জন্য PVC লাগে, যা Chapter 06-এ শিখব।

## 6. Multi-container Pod কখন ব্যবহার করব?

ধরো, ByteBistro-এর Backend container request handle করছে। আরেকটি helper container একই Pod-এর shared volume থেকে log file পড়ে log collector-এ পাঠাচ্ছে। দুই container-এর lifecycle একসঙ্গে চলা এবং file share করার প্রয়োজন থাকলে তাদের একই Pod-এ রাখা যুক্তিসঙ্গত হতে পারে।

এ ধরনের pattern-এর উদাহরণ:

- **Sidecar:** মূল application-এর পাশে logging, proxy বা telemetry helper।
- **Adapter:** application-এর output অন্য format-এ রূপান্তর করে।
- **Ambassador:** application ও বাইরের service-এর মাঝখানে proxy হিসেবে কাজ করে; যেমন connection management বা retry policy সামলাতে পারে।

তবে শুধু দুটি container আছে বলে একই Pod-এ রাখতে হবে, এমন নয়। আলাদা scaling, আলাদা deployment বা আলাদা lifecycle দরকার হলে আলাদা Pod ভালো। একই Pod-এর container-গুলো আলাদা করে scale করা যায় না; Pod-ই scheduling unit।

## 7. Pod lifecycle: Running মানেই Ready নয়

Pod-এর `status.phase` Kubernetes-এর চোখে Pod-এর বড় lifecycle অবস্থাটি জানায়। সাধারণত পাঁচটি phase দেখা যায়:

| Phase | অর্থ |
|---|---|
| Pending | Pod API-তে তৈরি হয়েছে, কিন্তু এখনো সব container চালু হয়নি। Scheduling বা image download-এর জন্য অপেক্ষা করতে পারে। |
| Running | Pod একটি Node-এ bind হয়েছে এবং সব container তৈরি হয়েছে; অন্তত একটি container চলছে, start হচ্ছে বা restart হচ্ছে। |
| Succeeded | Pod-এর সব container সফলভাবে শেষ হয়েছে। |
| Failed | Pod-এর সব container শেষ হয়েছে এবং অন্তত একটি failure status নিয়ে শেষ হয়েছে। |
| Unknown | Node-এর সঙ্গে যোগাযোগ না হওয়ায় Pod-এর অবস্থা নির্ধারণ করা যাচ্ছে না। |

এবার আরেকটি গুরুত্বপূর্ণ বিষয়: **Ready Pod-এর phase নয়, এটি একটি condition।** এই condition জানায় Pod traffic নেওয়ার জন্য প্রস্তুত কি না। একটি Pod-এর phase Running হতে পারে, কিন্তু application এখনো প্রস্তুত না হওয়ায় Ready condition False থাকতে পারে।

Web application-এর ক্ষেত্রে শুধু Running দেখেই সফলতা ঘোষণা করব না। Readiness probe কীভাবে এই condition-এ প্রভাব ফেলে, Chapter 08-এ বিস্তারিত শিখব।

## 8. Container restart আর Pod replacement এক নয়

ধরো, Pod-এর ভিতরে web container crash করল। Kubelet Pod-এর `restartPolicy` অনুযায়ী সেই container আবার চালানোর চেষ্টা করতে পারে। Default policy হলো `Always`, অর্থাৎ container বন্ধ হলে kubelet আবার চালানোর চেষ্টা করে। `OnFailure` policy-তে container non-zero exit code দিয়ে শেষ হলে restart করা হয়। `Never` policy-তে container exit করলেও restart করা হয় না। এই policy Pod-এর সব container-এর ক্ষেত্রে প্রযোজ্য। কিন্তু container restart হলেও Pod object একই থাকে।

অন্যদিকে, Pod object delete হয়ে গেলে সেটি আর restart করা সম্ভব নয়। নতুন Pod তৈরি হলে তার UID নতুন হবে এবং Pod IP-ও বদলাতে পারে।

Standalone Pod-এর জন্য Kubernetes স্বয়ংক্রিয়ভাবে replacement Pod তৈরি করার কোনো higher-level replica controller থাকে না। Deployment ব্যবহার করলে controller desired replica count বজায় রাখার চেষ্টা করে এবং হারানো Pod-এর replacement তৈরি করতে পারে। Chapter 03-তে এই behavior শিখব।

## 9. Pod-এর CPU ও memory resource

Pod-এর container CPU ও memory ব্যবহার করে। Kubernetes-কে আগে থেকে জানানো যায় container-এর জন্য কত resource প্রয়োজন। এ জন্য **request** ও **limit** ব্যবহার করা হয়।

- **Request:** Scheduler Pod কোন Node-এ চলতে পারবে তা হিসাব করার সময় এই পরিমাণ resource ধরে। Request actual usage নয়, আবার dedicated CPU core reserve করাও নয়।
- **Limit:** Container সর্বোচ্চ কত resource ব্যবহার করতে পারবে, তা নির্ধারণ করে। CPU limit ছাড়াতে চাইলে container-এর CPU usage throttle হতে পারে। Memory limit ছাড়ালে container OOMKilled হতে পারে।

যেমন `100m` CPU মানে 0.1 CPU core এবং `64Mi` memory মানে 64 mebibytes। Scheduling chapter-এ request, limit ও Node capacity বিস্তারিত শিখব।

## 10. Lab: Pod-এর আচরণ পর্যবেক্ষণ

[Lab 02: Pod-এর network, lifecycle ও identity](labs/02-explore-pod.md)

এই Lab-এ:
1. একটি Namespace-এ দুই container-সহ Pod deploy করবে।
2. Pod-এর metadata, spec ও status inspect করবে।
3. একই Pod-এর দুই container-এর localhost communication পরীক্ষা করবে।
4. একটি container বন্ধ করে restart count ও Pod UID পর্যবেক্ষণ করবে।
5. Pod delete করে দেখবে standalone Pod নিজে replacement তৈরি করে কি না।

## Checkpoint

1. Pod এবং Container-এর সম্পর্ক কী?
2. Kubernetes সরাসরি container-এর বদলে Pod schedule করে কেন?
3. Pod-এর container-গুলো কোন network resource share করে?
4. একই Pod-এর দুই container একই port-এ listen করতে পারে না কেন?
5. Pod-এর spec ও status-এর পার্থক্য কী?
6. Scheduler এবং kubelet-এর দায়িত্ব আলাদা কীভাবে?
7. Container restart হলে কি Pod-এর UID বদলায়?
8. Running phase এবং Ready condition এক জিনিস নয় কেন?
9. Standalone Pod delete করলে replacement কেন নিজে থেকে তৈরি হয় না?

## Key Takeaways

- Pod হলো Kubernetes-এর সবচেয়ে ছোট deployable ও scheduling unit।
- একটি Pod-এ এক বা একাধিক closely related container থাকতে পারে।
- Pod-এর container-গুলো network namespace share করে; প্রয়োজন হলে volume mount করে file share করতে পারে।
- Pod-এর lifecycle ও identity container-এর lifecycle থেকে আলাদা।
- Standalone Pod নিজে replica count বজায় রাখে না।
- Application availability-এর জন্য শুধু container Running হওয়া যথেষ্ট নয়।

## Next Chapter

[Chapter 03: ByteBistro-এর একাধিক Application Copy](../03-workloads/README.md)

এখন ByteBistro-এর একটি Pod চলছে। কিন্তু traffic বাড়লে একাধিক copy দরকার হবে। একটি copy হারিয়ে গেলে replacement-ও দরকার। পরের অধ্যায়ে Deployment ও ReplicaSet-এর প্রয়োজন বুঝব।

## Further Reading

- [Kubernetes: Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes: Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes: Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
