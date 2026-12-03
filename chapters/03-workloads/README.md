# Chapter 03: ByteBistro-এর একাধিক Application Copy

> ByteBistro-এর menu page এখন একটি Pod-এ চলছে। কিন্তু একটি Pod দিয়ে production traffic সামলানো যাবে না। Pod হারিয়ে গেলে replacement কে তৈরি করবে? নতুন version release হলে কীভাবে update হবে?

[← Tutorial home](../../README.md) · [← Chapter 02](../02-pods/README.md)

## ByteBistro-র ঘটনা: একটি Pod আর যথেষ্ট নয়

ধরো, ByteBistro-এর menu page-এর একটি Pod চলছে। Lunch rush-এর সময় traffic বেড়ে গেল। একটি Pod-এর capacity যথেষ্ট হচ্ছে না, তাই team একই application-এর কয়েকটি copy চালাতে চায়।

আরেকটি সমস্যা দেখা দিল: Pod object delete হয়ে গেলে Chapter 02-তে দেখা standalone Pod নিজে থেকে replacement তৈরি করে না। Engineer-কে বারবার হাতে Pod তৈরি করতে হলে সেটি নির্ভরযোগ্য deployment পদ্ধতি হবে না।

আমাদের এমন ব্যবস্থা দরকার, যাকে বলব:

> “এই application-এর তিনটি Pod বজায় রাখার চেষ্টা করো। কোনো Pod হারিয়ে গেলে replacement তৈরি করো।”

এই কাজের জন্য Kubernetes-এ ReplicaSet ও Deployment আছে।

## 1. Replica বলতে কী বোঝায়?

একটি **replica** হলো একই workload-এর একটি Pod copy। তিনটি replica চাইলে desired state-এ তিনটি Pod চালু রাখার কথা জানাই।

তবে একটি বিষয় মনে রাখতে হবে: **তিনটি replica চাওয়া মানেই তিনটি Pod সবসময় Running বা Ready থাকবে, এমন নিশ্চয়তা নয়।** ReplicaSet মূলত selector-এর সঙ্গে মেলে এমন Pod-এর সংখ্যা desired count-এর সমান রাখার চেষ্টা করে। কোনো Pod delete হলে বা terminal state-এ পৌঁছালে ReplicaSet replacement তৈরি করতে পারে। কিন্তু কোনো Pod তৈরি হওয়ার পর image pull ব্যর্থ হলে, Node-এর capacity না থাকলে বা application readiness fail করলে Pod object থাকতে পারে, অথচ সেটি Ready নাও হতে পারে। ReplicaSet নিজে application-এর bug ঠিক করে না।

~~~mermaid
flowchart TD
  D["Desired: 3 Pod replicas"] --> C["Controller observes actual state"]
  C -->|"Only 2 Pods exist"| A["Create one replacement"]
  C -->|"4 Pods exist"| R["Remove one excess Pod"]
  A --> O["Observe again"]
  R --> O
  O --> C
~~~

Desired state ও actual state-এর পার্থক্য বারবার পর্যবেক্ষণ করে কমানোর প্রক্রিয়াকে **Reconciliation** বলে। Controller বর্তমান state দেখে প্রয়োজনীয় action নেয়, তারপর আবার state পরীক্ষা করে। এটি একবারের command নয়। Cluster-এর state বদলালে controller আবার একইভাবে কাজ করে।

## 2. ReplicaSet: Pod-এর সংখ্যা বজায় রাখা

**ReplicaSet** হলো এমন একটি Kubernetes resource, যার controller selector দিয়ে matching Pod খুঁজে desired replica count বজায় রাখার চেষ্টা করে।

এর তিনটি গুরুত্বপূর্ণ অংশ:

| Field | কাজ |
|---|---|
| `replicas` | কতটি Pod replica চাই |
| `selector` | কোন label-যুক্ত Pod এই ReplicaSet-এর অধীনে থাকবে |
| `template` | নতুন Pod তৈরি করার blueprint |

~~~mermaid
flowchart TD
  RS["ReplicaSet: 3 desired"] --> P1["Pod 1"]
  RS --> P2["Pod 2"]
  RS --> P3["Pod 3"]
  P2 -. "deleted" .-> GAP["Only 2 Pods remain"]
  RS --> NEW["Create replacement Pod"]
  NEW --> P4["New Pod"]
~~~

ReplicaSet-এর selector অবশ্যই Pod template-এর label-এর সঙ্গে match করতে হবে। Selector `app: menu-web` হলে template-এর Pod-এও একই label থাকতে হবে। Selector ভুল হলে ReplicaSet নিজের Pod ঠিকভাবে identify করতে পারবে না।

এখানে `selector.matchLabels` হলো label match করার rule। আর `template` হলো Pod তৈরির ছাঁচ বা blueprint। Deployment-এর `template`-এর ভেতরে আবার Pod-এর নিজস্ব `metadata` ও `spec` থাকে। অর্থাৎ বাইরের `metadata` Deployment object-এর পরিচয় দেয়, আর `template.metadata` দিয়ে তৈরি হওয়া প্রতিটি Pod-এর label ও অন্যান্য metadata নির্ধারিত হয়। Template-এর `spec`-এ Pod-এর container, image, port ও অন্যান্য Pod-level setting থাকে। এই nesting-টি গুরুত্বপূর্ণ: `replicas`, `selector` ও `template` Deployment-এর `spec`-এর field; `containers` হলো Pod template-এর `spec`-এর field।

Deployment manifest-এ `metadata.namespace` Deployment-কে Namespace-এ রাখে। Template-এর মধ্যে আলাদা করে `namespace` দেওয়ার দরকার নেই; তৈরি হওয়া Pod Deployment-এর Namespace-এই তৈরি হয়।

এখানে `selector.matchLabels` হলো label match করার rule। আর `template` হলো Pod তৈরির ছাঁচ বা blueprint। Deployment-এর `template`-এর ভেতরে আবার Pod-এর নিজস্ব `metadata` ও `spec` থাকে। অর্থাৎ বাইরের `metadata` Deployment object-এর পরিচয় দেয়, আর `template.metadata` দিয়ে তৈরি হওয়া প্রতিটি Pod-এর label/name metadata নির্ধারিত হয়। Template-এর `spec`-এ Pod-এর container, image, port ও অন্যান্য Pod-level setting থাকে। এই nesting-টি গুরুত্বপূর্ণ: `replicas`, `selector` ও `template` Deployment-এর `spec`-এর field; `containers` হলো Pod template-এর `spec`-এর field।

Deployment manifest-এ `metadata.namespace` Deployment-কে Namespace-এ রাখে। Template-এর মধ্যে আলাদা করে `namespace` দেওয়ার দরকার নেই; তৈরি হওয়া Pod Deployment-এর Namespace-এই তৈরি হয়.

ReplicaSet-এর controller শুধু Pod তৈরি করে না; desired count-এর চেয়ে বেশি matching Pod থাকলে অতিরিক্ত Pod কমানোর চেষ্টাও করে। তবে সাধারণ application development-এ আমরা সচরাচর সরাসরি ReplicaSet তৈরি করি না। Deployment ব্যবহার করি, কারণ application version update ও rollback-এর workflow-ও দরকার।

## 3. Deployment: application পরিচালনার উচ্চস্তরের resource

ReplicaSet replica count বজায় রাখে। কিন্তু application-এর নতুন version release, rollout history এবং rollback-এর জন্য আরও উচ্চস্তরের resource দরকার।

**Deployment** হলো stateless application workload পরিচালনার জন্য Kubernetes-এর বহুল ব্যবহৃত resource। Deployment controller ReplicaSet তৈরি ও পরিচালনা করে। ReplicaSet controller Pod তৈরি করে এবং replica count বজায় রাখে।

~~~mermaid
flowchart TD
  D["Deployment: menu-web"] --> RS["ReplicaSet"]
  RS --> P1["Pod 1"]
  RS --> P2["Pod 2"]
  RS --> P3["Pod 3"]
~~~

এখানে দায়িত্ব দুটি স্তরে ভাগ করা হয়েছে:

- Deployment controller application-এর Pod template ও rollout revision দেখে ReplicaSet পরিচালনা করে।
- ReplicaSet controller matching Pod-এর সংখ্যা desired replica count-এর সঙ্গে মেলায়।

সাধারণত আমরা Deployment manage করব। Deployment-এর তৈরি ReplicaSet ও Pod সরাসরি edit করে desired state পরিবর্তনের চেষ্টা করব না; Deployment manifest-এ পরিবর্তন করাই সঠিক পদ্ধতি।

### Deployment কি সব ধরনের application-এর জন্য?

Deployment সাধারণত এমন stateless application-এর জন্য উপযুক্ত, যেখানে একটি Pod হারিয়ে গেলে অন্য একটি Pod একই কাজ শুরু করতে পারে। যেমন menu API বা frontend web server।

কিন্তু database-এর মতো workload-এর ক্ষেত্রে replica-গুলোর stable identity, ordered startup বা নির্দিষ্ট persistent storage দরকার হতে পারে। সেগুলোর জন্য StatefulSet-এর মতো resource আছে। এই tutorial-এর বর্তমান learning path-এ আমরা Deployment-এর stateless workload behavior শিখছি।

## 4. Deployment manifest পড়ি

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: menu-web
  namespace: bytebistro
  labels:
    app: menu-web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: menu-web
  template:
    metadata:
      labels:
        app: menu-web
    spec:
      containers:
        - name: web
          image: traefik/whoami:v1.10.3
          ports:
            - containerPort: 80
~~~

এই উদাহরণে ধরা হয়েছে `bytebistro` Namespace আগে থেকেই তৈরি আছে। Namespace না থাকলে Deployment apply করার আগে সেটি তৈরি করতে হবে।

এই manifest-এ বাইরের `kind: Deployment` object এবং তার ভেতরের Pod template একসঙ্গে declare করা হয়েছে। Field-গুলো পড়ার সময় মনে রাখবে, YAML indentation-ই nesting বা parent-child সম্পর্ক দেখায়।

এখানে:

- `apiVersion: apps/v1` Deployment resource-এর API group/version।
- `kind: Deployment` বলে আমরা Deployment object তৈরি করছি।
- `metadata`-তে Deployment-এর নাম, Namespace ও label আছে।
- `replicas: 3` হলো কাঙ্ক্ষিত Pod সংখ্যা।
- `selector` বলে Deployment কোন Pod-গুলোকে নিজের workload হিসেবে চিহ্নিত করবে।
- `template` হলো নতুন Pod তৈরির blueprint।
- Template-এর labels selector-এর সঙ্গে match করতে হবে।
- Template-এর `spec`-এ Pod-এর container ও image নির্দিষ্ট করা হয়।

এই manifest apply করলে Deployment controller একটি ReplicaSet তৈরি ও manage করবে; ReplicaSet controller তিনটি Pod তৈরি করার চেষ্টা করবে। `kubectl apply` সফল হওয়া মানে API Server object গ্রহণ করেছে; সব Pod Ready হয়েছে, এমন নিশ্চয়তা নয়। `kubectl rollout status` rollout শেষ হয়েছে কি না অপেক্ষা করে জানায়।

Deployment-এর status দেখতে `kubectl get deployment` চালালে তিনটি গুরুত্বপূর্ণ column পাবে:

- **READY:** কতটি Pod Ready, আর মোট কতটি desired replica।
- **UP-TO-DATE:** কতটি Pod সর্বশেষ Pod template অনুযায়ী তৈরি হয়েছে।
- **AVAILABLE:** কতটি Pod Deployment-এর availability requirement পূরণ করছে। `minReadySeconds` configure করলে Pod Ready হওয়ার পরও নির্দিষ্ট সময় healthy থাকতে হয়, তারপর Available হিসেবে গণ্য হয়। Default `minReadySeconds` হলো 0।

## 5. Pod হারিয়ে গেলে কী ঘটে?

Deployment-এর অধীনে থাকা কোনো Pod delete করলে ReplicaSet controller বুঝতে পারে যে Pod-এর সংখ্যা কমে গেছে। Desired count তিনটি, কিন্তু বর্তমানে দুটি থাকলে controller replacement Pod তৈরি করে। নতুন Pod-এর নাম ও UID আগের Pod-এর মতো হবে না। Pod IP-ও বদলাতে পারে।

~~~mermaid
sequenceDiagram
  participant You
  participant API as API Server
  participant RS as ReplicaSet controller
  participant S as Scheduler
  participant K as kubelet
  You->>API: ① Delete one Pod
  RS->>API: ② Observe fewer Pods than desired
  RS->>API: ③ Create a replacement Pod
  S->>API: ④ Bind replacement Pod to a Node
  K->>API: ⑤ Observe the assigned Pod
  K->>K: ⑥ Ask runtime to start its containers
  K->>API: ⑦ Report Pod status
~~~

ধাপগুলো এভাবে পড়ো:

1. **Pod deletion:** তুমি API Server-এ একটি Pod delete করার request পাঠাও।
2. **Replica count check:** ReplicaSet controller বর্তমান Pod সংখ্যা observe করে এবং desired count-এর তুলনায় একটি কম দেখতে পায়।
3. **Replacement creation:** ReplicaSet controller desired replica count বজায় রাখতে replacement Pod object তৈরি করে।
4. **Scheduling:** Scheduler replacement Pod-এর জন্য উপযুক্ত Node নির্বাচন করে bind করে।
5. **kubelet observes Pod:** নির্বাচিত Node-এর kubelet assigned Pod-এর পরিবর্তন observe করে।
6. **Container start:** kubelet Container Runtime-এর সাহায্যে replacement Pod-এর container চালু করে।
7. **Status report:** kubelet Pod-এর status API Server-এ report করে।

**মনে রাখবে:** ReplicaSet controller replacement Pod তৈরি করে, Scheduler Node নির্বাচন করে, আর kubelet container চালায়। Controller-এর reconciliation loop বারবার চলে; তাই এই diagram-টি একটি simplified pass দেখায়, সব action-এর exact timing নয়।

এটিকে **self-healing behavior** বলা হয়। তবে Chapter 02-এর একটি পার্থক্য মনে রাখো: Pod-এর ভেতরের container process crash করলে kubelet সাধারণত Pod-এর `restartPolicy` অনুযায়ী সেই container-টিই restart করে। এতে নতুন Pod object তৈরি হয় না। অন্যদিকে Pod object delete হলে বা terminal state-এ পৌঁছালে ReplicaSet desired count বজায় রাখতে replacement Pod তৈরি করে।

Kubernetes replacement Pod তৈরি করার চেষ্টা করে, application-এর bug বা database failure নিজে থেকে ঠিক করে না। Image pull error বা Node capacity shortage থাকলে replacement Pod Pending বা NotReady অবস্থায় থাকতে পারে।

## 6. Scale: তিনটি থেকে পাঁচটি replica

Traffic বাড়লে Deployment-এর desired replica count বাড়াতে পারি:

~~~bash
kubectl scale deployment/menu-web --replicas=5 -n bytebistro
kubectl get deployment,replicaset,pods -n bytebistro
~~~

এখানে পাঁচটি replica চাওয়া হয়েছে। Deployment controller নতুন desired count দেখে ReplicaSet-এর replica count পরিবর্তন করে; ReplicaSet controller অতিরিক্ত Pod তৈরি করে।

Node-এ পর্যাপ্ত CPU/memory না থাকলে সব Pod schedule নাও হতে পারে। Replica count বাড়ানো মানেই নতুন VM বা Node তৈরি হওয়া নয়। Infrastructure scaling আলাদা mechanism; সেটি পরে শিখব।

## 7. Rolling update: নতুন version ধীরে release

ByteBistro-এর নতুন release এসেছে। সব Pod একসঙ্গে বন্ধ করে নতুন version চালালে downtime হতে পারে। Deployment-এর **RollingUpdate** strategy পুরোনো Pod ধাপে ধাপে কমিয়ে নতুন Pod চালু করতে পারে।

~~~mermaid
flowchart TD
  A["Deployment v1: 3 Pods"] --> B["Create ReplicaSet v2"]
  B --> C["Start new Pod"]
  C --> D["Wait until Pod is available"]
  D --> E["Scale down old ReplicaSet"]
  E --> F["Repeat until rollout completes"]
~~~

Rolling update-এর সময় সর্বোচ্চ কতটি অতিরিক্ত Pod তৈরি করা যাবে এবং সর্বোচ্চ কতটি Pod unavailable থাকতে পারবে, তা দুটি setting দিয়ে নিয়ন্ত্রণ করা হয়:

- **maxSurge:** Desired replica count-এর বাইরে rollout চলাকালে সর্বোচ্চ কতটি অতিরিক্ত Pod তৈরি করা যাবে।
- **maxUnavailable:** Rollout চলাকালে desired replica count-এর তুলনায় সর্বোচ্চ কতটি Pod unavailable থাকতে পারবে।

দুটির value integer অথবা percentage হতে পারে। যেমন `maxSurge: 25%` হলে desired replica count-এর এক-চতুর্থাংশের কাছাকাছি অতিরিক্ত Pod তৈরি করা যায়; percentage থেকে integer করার সময় `maxSurge` উপরের পূর্ণসংখ্যায় (round up), আর `maxUnavailable` নিচের পূর্ণসংখ্যায় (round down) round হয়। `maxSurge` ও `maxUnavailable` দুটোই 0 করা যায় না।

যেমন তিনটি replica-র Deployment-এ `maxSurge: 1` ও `maxUnavailable: 0` হলে rollout-এর সময় একটি অতিরিক্ত Pod তৈরি করা যাবে, কিন্তু Deployment ইচ্ছাকৃতভাবে available Pod-এর সংখ্যা তিনের নিচে নামাবে না। নতুন Pod available না হলে rollout আটকে থাকতে পারে। এর জন্য Node-এ অতিরিক্ত resource capacity-ও দরকার।

Image update করতে:

~~~bash
kubectl set image deployment/menu-web web=traefik/whoami:v1.11.0 -n bytebistro
kubectl rollout status deployment/menu-web -n bytebistro
~~~

Pod template-এ image-এর মতো কোনো field পরিবর্তন হলে Deployment নতুন ReplicaSet তৈরি করে। শুধু `replicas` count পরিবর্তন করলে নতুন version তৈরি হয় না।

Rolling update হলো Deployment-এর default strategy। আরেকটি strategy হলো **Recreate**: নতুন Pod তৈরি করার আগে পুরোনো Deployment Pod-গুলো terminate করা হয়। এতে পুরোনো ও নতুন version একসঙ্গে চলে না, কিন্তু transition-এর সময় downtime হতে পারে। দুই version একসঙ্গে চলতে না পারলে Recreate দরকার হতে পারে।

Rolling update মানেই zero downtime guarantee নয়। Readiness probe, application compatibility, resource capacity ও dependency-এর অবস্থা গুরুত্বপূর্ণ। Readiness probe না থাকলে Kubernetes সাধারণত container running হলেই সেটিকে ready হিসেবে বিবেচনা করতে পারে; application সত্যিই request serve করার মতো প্রস্তুত কি না, সেটি আলাদাভাবে যাচাই নাও হতে পারে। Readiness probe Chapter 08-এ শিখব।

## 8. Rollback: আগের version-এ ফিরে যাওয়া

নতুন release সমস্যা তৈরি করলে Deployment-এর আগের revision-এ ফিরে যেতে পারি:

~~~bash
kubectl rollout history deployment/menu-web -n bytebistro
kubectl rollout undo deployment/menu-web -n bytebistro
kubectl rollout status deployment/menu-web -n bytebistro
~~~

Pod template-এ image, command, environment বা অন্য template field বদলালে Deployment নতুন revision তৈরি করে। শুধু `replicas` count পরিবর্তন করলে নতুন revision তৈরি হয় না। Deployment-এর `revisionHistoryLimit` কতটি পুরোনো ReplicaSet revision রাখা হবে তা নিয়ন্ত্রণ করে; default value 10।

Rollback করলে Deployment আগের Pod template revision-এ ফিরে যায়। ফলে আগের image version আবার চালু হতে পারে। কিন্তু Database migration, external API call বা application-এর তৈরি করা data নিজে থেকে আগের অবস্থায় ফেরে না। তাই শুধু application rollback করলেই পুরো system আগের অবস্থায় ফিরে যাবে, এমন ধরে নেওয়া যাবে না।

## 9. Lab: ByteBistro-এর workload resilient করো

[Lab 03: Deployment, scaling, self-healing ও rollout](labs/03-deployment-replicaset.md)

Lab-এ:
1. আলাদা Namespace-এ Deployment তৈরি করবে।
2. Deployment, ReplicaSet ও Pod-এর ownership relationship দেখবে।
3. একটি Pod delete করে replacement observe করবে।
4. Replica count বাড়াবে ও কমাবে।
5. Image update করে rolling rollout দেখবে।
6. Rollback করে আগের image version ফিরেছে কি না যাচাই করবে।

## Checkpoint

1. Replica বলতে কী বোঝায়? Desired replica count কি Ready Pod-এর নিশ্চয়তা দেয়?
2. ReplicaSet-এর দায়িত্ব কী?
3. Deployment কেন ReplicaSet ব্যবহার করে?
4. Selector ও Pod template label-এর মধ্যে সম্পর্ক কী?
5. Desired replicas 3 হলেও Ready Pod কম থাকতে পারে কেন?
6. Scaling application replica বাড়ায়, Node নয়। কেন?
7. `maxSurge` ও `maxUnavailable` rollout-এ কী নিয়ন্ত্রণ করে?
8. Readiness probe ছাড়া rolling update-এর কী সীমাবদ্ধতা থাকে?
9. Rollback কী ফিরিয়ে আনে, আর কী ফিরিয়ে আনে না?

## Key Takeaways

- Pod একটি workload-এর running unit; একা replica count বজায় রাখে না।
- ReplicaSet desired Pod count বজায় রাখার চেষ্টা করে।
- Deployment ReplicaSet manage করে এবং rollout/rollback workflow দেয়।
- Kubernetes failure-এর পর replacement চেষ্টা করে, কিন্তু application correctness guarantee করে না।
- Scaling, readiness ও capacity পরস্পরের সঙ্গে সম্পর্কিত।

## Next Chapter

[Chapter 04: Kubernetes Networking](../04-kubernetes-networking/README.md)

এখন ByteBistro-এর একাধিক Pod চলছে। ReplicaSet Pod-এর সংখ্যা বজায় রাখে, কিন্তু কোন Pod-এ request পাঠাতে হবে বা Pod-এর IP বদলালে stable address কীভাবে পাওয়া যাবে, সেটি তার কাজ নয়। পরের অধ্যায়ে Service কীভাবে stable access ও traffic routing-এর ভিত্তি দেয়, তা শিখব।

## Further Reading

- [Kubernetes: Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes: ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes: Updating a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
