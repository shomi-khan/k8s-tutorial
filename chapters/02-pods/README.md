# Chapter 02: Pod-এর ভেতরে কী ঘটে?

> ByteBistro-এর প্রথম web workload চলছে। এবার Engineering Team-কে বুঝতে হবে Kubernetes কেন container-কে সরাসরি manage না করে Pod নামের একটি unit ব্যবহার করে।

[← Tutorial home](../../README.md) · [← Chapter 01](../01-kubernetes-architecture/README.md)

## 1. Container থাকলে Pod কেন?

আমরা Chapter 01-এ একটি NGINX container-কে Pod-এর মধ্যে চালিয়েছি। প্রশ্ন হলো, Kubernetes সরাসরি container-কে deployable unit বানাল না কেন?

Container একটি application process ও তার runtime environment দেয়। কিন্তু Kubernetes-কে container-এর চারপাশে আরও কিছু shared resource ও lifecycle boundary দিতে হয়। যেমন:

- Network identity: Pod-এর container-গুলো একই network namespace share করে।
- Shared storage: প্রয়োজনে একই Pod-এর container-গুলো shared volume ব্যবহার করতে পারে।
- Lifecycle: Kubernetes একটি Pod-কে scheduling ও lifecycle-এর unit হিসেবে বিবেচনা করে।

তাই **Pod হলো এক বা একাধিক closely related container-এর group, যেগুলো একই network identity এবং নির্দিষ্ট shared resource ব্যবহার করে।**

সাধারণ application-এর ক্ষেত্রে একটি Pod-এ একটি container রাখাই সবচেয়ে প্রচলিত। একাধিক container তখনই রাখব, যখন তাদের একই lifecycle ও localhost/network/storage context share করার যৌক্তিক প্রয়োজন আছে।

## 2. Pod-এর mental model

```mermaid
flowchart TD
  N[Node] --> P[Pod: menu-web]
  P --> NET[Shared network namespace]
  P --> C1[Application container]
  P --> V[Optional shared volume]
  C1 --> PORT[Container listens on port 80]
```

Pod কোনো VM নয়। Pod-এর container-গুলো Node-এর Operating System kernel share করে, কিন্তু Pod-এর জন্য আলাদা network namespace ও resource boundary তৈরি হয়।

## 3. Pod object: metadata, spec, status

Kubernetes-এ Pod একটি API object। এর তিনটি গুরুত্বপূর্ণ অংশ:

- **metadata:** নাম, namespace, label-এর মতো পরিচিতি।
- **spec:** তুমি কী চাও, যেমন container image, command, volume, resource request।
- **status:** Kubernetes বর্তমানে Pod সম্পর্কে কী জানে, যেমন phase, Pod IP, container state ও condition।

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: menu-web
  namespace: bytebistro
  labels:
    app: menu-web
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
```

`spec` হলো desired configuration; `status` হলো observed information। Status হাতে edit করে application চালু করা যায় না।

## 4. Pod তৈরি হলে কী ঘটে?

Pod manifest API Server-এ পাঠালে API Server object validate করে store করে। নতুন Pod-এর Node নির্ধারিত না থাকলে Scheduler উপযুক্ত Node বেছে নেয়। সেই Node-এর kubelet Pod-এর specification দেখে container চালানোর ব্যবস্থা করে। Container Runtime image pull ও container start করতে সাহায্য করে।

```mermaid
sequenceDiagram
  participant U as kubectl
  participant A as API Server
  participant S as Scheduler
  participant K as kubelet
  participant R as Container Runtime
  U->>A: Create Pod
  A->>S: Pod needs a Node
  S->>A: Assign suitable Node
  K->>A: Observe assigned Pod
  K->>R: Ensure container is running
  R-->>K: Container state
  K->>A: Update Pod status
```

এই flow-টি simplified। Scheduler container চালায় না; kubelet-ও API Server-এর বিকল্প নয়। প্রত্যেকের দায়িত্ব আলাদা।

## 5. Pod-এর container-গুলো কী share করে?

একটি Pod-এর সব container একই Pod IP ব্যবহার করে। তারা `localhost` দিয়ে একে অপরের application port-এ connect করতে পারে। তাই একই Pod-এর দুই container একই port-এ listen করতে পারবে না, কারণ port conflict হবে।

```mermaid
flowchart LR
  P[One Pod IP] --> N[Shared network namespace]
  N --> A[Container A: localhost:8080]
  N --> B[Container B: localhost:9000]
```

Pod-এর container-গুলো volume mount করে file share করতে পারে। তবে volume নিজে থেকে সব container-এ mount হয় না; Pod specification-এ প্রত্যেক container-এর জন্য mount declare করতে হয়।

## 6. Multi-container Pod কখন ব্যবহার করব?

ধরো, ByteBistro-এর Backend container request handle করছে, আর একটি helper container একই Pod-এর shared log file থেকে log পাঠাচ্ছে। দুটির lifecycle একসঙ্গে থাকা এবং shared filesystem ব্যবহার করা যুক্তিসঙ্গত হতে পারে।

এ ধরনের pattern-এর উদাহরণ:

- **Sidecar:** মূল application-এর পাশে logging, proxy বা telemetry helper।
- **Adapter:** application-এর output অন্য format-এ রূপান্তর।
- **Ambassador:** application-এর network communication-এ helper হিসেবে কাজ।

শুধু দুটি container আছে বলে একই Pod-এ রাখতে হবে, এমন নয়। আলাদা scaling, আলাদা deployment বা আলাদা lifecycle দরকার হলে আলাদা Pod ভালো।

## 7. Pod lifecycle: Running মানেই Ready নয়

Pod সাধারণত Pending, Running, Succeeded, Failed বা Unknown phase-এ থাকতে পারে। এগুলো Pod-এর সামগ্রিক phase। Container-এর নিজস্ব state যেমন Waiting, Running ও Terminated।

গুরুত্বপূর্ণ পার্থক্য:

- **Running:** Pod কোনো Node-এ bind হয়েছে এবং অন্তত একটি container চলছে বা start হচ্ছে। এটি application request serve করার নিশ্চয়তা নয়।
- **Ready:** Pod traffic গ্রহণের জন্য প্রস্তুত বলে condition প্রকাশ করছে।
- **Succeeded:** Pod-এর সব container সফলভাবে শেষ হয়েছে।
- **Failed:** Pod-এর সব container শেষ হয়েছে এবং অন্তত একটি failure-এ শেষ হয়েছে।

Web application-এর ক্ষেত্রে শুধু Running দেখেই সফলতা ঘোষণা করব না। Readiness probe পরবর্তী health chapter-এ বিস্তারিত শিখব।

## 8. Container restart আর Pod replacement এক নয়

একটি container crash করলে kubelet Pod-এর `restartPolicy` অনুযায়ী container restart করতে পারে। কিন্তু Pod object delete হয়ে গেলে সেটি একই Pod-এর container restart নয়। Pod-এর identity, UID এবং সাধারণত IP বদলে যায়।

Standalone Pod-এর জন্য Kubernetes স্বয়ংক্রিয়ভাবে নতুন Pod তৈরি করার কোনো higher-level replica controller থাকে না। পরে Deployment ব্যবহার করলে controller হারানো Pod-এর replacement তৈরি করতে পারে।

এটাই পরের অধ্যায়ের গল্পের সূচনা।

## 9. Resources-এর প্রাথমিক ধারণা

Pod-এর container CPU ও memory ব্যবহার করে। Container specification-এ `resources.requests` দিলে Kubernetes scheduling-এর সময় প্রয়োজনীয় resource বিবেচনা করতে পারে। `limits` resource usage-এর সীমা নির্ধারণে ব্যবহৃত হয়।

এগুলো শুধু একটি Pod চালানোর জন্য নয়, cluster-এর capacity পরিকল্পনার জন্যও গুরুত্বপূর্ণ। বিস্তারিত Scheduling অধ্যায়ে আসবে। আপাতত মনে রাখো, Node-এ পর্যাপ্ত capacity না থাকলে Pod Pending থাকতে পারে।

## 10. Lab: Pod-এর আচরণ পর্যবেক্ষণ

[Lab 02: Pod-এর network, lifecycle ও identity](labs/02-explore-pod.md)

এই Lab-এ:
1. একটি Pod deploy করবে।
2. Pod-এর metadata, spec ও status inspect করবে।
3. একই Pod-এর দুই container-এর localhost communication পরীক্ষা করবে।
4. Container restart এবং Pod identity-এর পার্থক্য দেখবে।
5. Pod delete করে দেখবে standalone Pod নিজে replacement তৈরি করে কি না।

## Checkpoint

1. Pod এবং Container-এর সম্পর্ক কী?
2. Pod-এর container-গুলো কোন network resource share করে?
3. একই Pod-এর দুই container একই port-এ listen করতে পারে না কেন?
4. Pod-এর spec ও status-এর পার্থক্য কী?
5. Scheduler এবং kubelet-এর দায়িত্ব আলাদা কীভাবে?
6. Container restart হলে কি Pod-এর IP বদলায়?
7. Standalone Pod delete করলে replacement কেন নিজে থেকে তৈরি হয় না?
8. Running এবং Ready এক জিনিস নয় কেন?

## Key Takeaways

- Pod হলো Kubernetes-এর সবচেয়ে ছোট deployable unit।
- একটি Pod-এ এক বা একাধিক closely related container থাকতে পারে।
- Pod-এর container-গুলো network namespace share করে; প্রয়োজনে volume share করতে পারে।
- Pod-এর lifecycle ও identity container-এর lifecycle থেকে আলাদা।
- Standalone Pod replica count বজায় রাখে না।
- Application availability-এর জন্য শুধু container Running হওয়া যথেষ্ট নয়।

## Next Chapter

[Chapter 03: ByteBistro-এর একাধিক Application Copy](../03-workloads/README.md)

এখন ByteBistro-এর একটি Pod চলছে। কিন্তু traffic বাড়লে একাধিক copy দরকার হবে। একটি copy হারিয়ে গেলে replacement-ও দরকার। পরের অধ্যায়ে Deployment ও ReplicaSet-এর প্রয়োজন বুঝব।

## Further Reading

- [Kubernetes: Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes: Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes: Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
