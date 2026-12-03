# Chapter 01: ByteBistro-র প্রথম Kubernetes Workload

[← Tutorial home](../../README.md) · [← Chapter 00](../00-kubernetes-foundation/README.md)

## ByteBistro-র ঘটনা: “আমার মেশিনে তো ঠিকই চলছিল!”

ByteBistro-র Backend এখন Container Image হিসেবে তৈরি। Developer নিজের laptop-এ container চালিয়ে দেখেছে, সব ঠিক আছে। কিন্তু staging server-এ deploy করতে গিয়ে সমস্যা দেখা দিল:

- কোন machine-এ application চালানো হবে, সেটি মানুষকে ঠিক করতে হচ্ছে।
- প্রতিটি machine-এ container চালানোর command আলাদা করে দিতে হচ্ছে।
- ভুল image version বা configuration ব্যবহার হলে machine-গুলোর application আলাদা হয়ে যাচ্ছে।
- কোনো machine restart হলে application আবার চালু করার দায়িত্বও কাউকে নিতে হচ্ছে।
- কতগুলো copy চলছে, কোনটি কাজ করছে, সেটি এক জায়গা থেকে বোঝা যাচ্ছে না।

Chapter 00-তে দেখেছ, container application ও dependency package করতে সাহায্য করে। কিন্তু অনেক container পরিচালনার জন্য orchestration দরকার। এবার ByteBistro Kubernetes ব্যবহার করে একটি ছোট workload চালাতে চায়।

## 1. Kubernetes-কে কী দায়িত্ব দিতে চাই?

ধরো, ByteBistro team বলল:

> “আমাদের menu web application-এর একটি copy চালু রাখো। আমরা যেন একই manifest ব্যবহার করে local test environment-এ workload তৈরি করতে পারি।”

Kubernetes একটি container orchestration platform। এখানে আমরা Kubernetes API-র মাধ্যমে resource-এর কাঙ্ক্ষিত configuration জানাই। Cluster-এর বিভিন্ন component মিলে সেই configuration বাস্তবায়নের চেষ্টা করে।

Kubernetes শুধু container চালু করার command-এর বিকল্প নয়। এটি workload কোন Node-এ চলবে তা নির্ধারণ করতে, container চালাতে এবং higher-level resource-এর সাহায্যে replica ও rollout পরিচালনা করতে পারে। এই কাজগুলো Kubernetes-এর আলাদা component ভাগ করে করে। পরের chapter-গুলোতে তাদের দায়িত্ব দেখব।

## 2. Cluster ও Node কী?

Kubernetes এক বা একাধিক machine ব্যবহার করে। এই machine-গুলোকে **Node** বলা হয়। সাধারণ cluster-এ Node physical machine বা Virtual Machine হতে পারে। Minikube-এর Docker driver ব্যবহার করলে Node একটি Docker container-এর মধ্যে তৈরি হয়, যা Kubernetes Node-এর মতো কাজ করে। এক বা একাধিক Node মিলে একটি **Cluster** তৈরি হয়।

~~~mermaid
flowchart TD
  C["Kubernetes Cluster"] --> N1["Node 1"]
  C --> N2["Node 2"]
  N1 --> P1["ByteBistro workload"]
  N2 --> P2["অন্য workload"]
~~~

একটি cluster-এ সাধারণত দুটি প্রধান ধরনের দায়িত্ব থাকে:

- **Control Plane:** Cluster-এর অবস্থা পরিচালনা ও সিদ্ধান্ত নেওয়ার component-গুলো এখানে থাকে। যেমন API Server এবং Scheduler।
- **Worker Node:** Application-এর Pod চালায়। Node-এ kubelet ও Container Runtime-এর মতো component থাকে।

~~~mermaid
flowchart TB
  subgraph CL["Kubernetes Cluster"]
    subgraph CP["Control Plane"]
      API["API Server"]
      S["Scheduler"]
      CTRL["Controllers"]
    end
    subgraph W["Worker Node"]
      K["kubelet"]
      CR["Container Runtime"]
      P["Application Pod"]
      K --> CR --> P
    end
    API <--> S
    API <--> CTRL
    API <--> K
  end
~~~

এটি ধারণা বোঝানোর diagram, সব component-এর সম্পূর্ণ যোগাযোগ দেখায় না। Control Plane-এর component-গুলো API Server-এর মাধ্যমে cluster-এর state নিয়ে কাজ করে। Worker Node-এর kubelet তার Node-এ চালানোর জন্য নির্ধারিত Pod পরিচালনা করে।

Local learning-এর জন্য Minikube ব্যবহার করব। Minikube-এর default setup-এ সাধারণত একটি Node থাকে, এবং সেই Node-ই Control Plane ও workload দুটির দায়িত্ব পালন করতে পারে। Production cluster-এ Control Plane ও Worker Node আলাদা machine-এ রাখা হতে পারে।

## 3. Kubernetes-কে কীভাবে নির্দেশ দেব?

Team terminal থেকে resource তৈরি বা inspect করতে চায়। এ কাজের জন্য **kubectl** ব্যবহার করব। এটি Kubernetes API-তে request পাঠানো command-line client।

Cluster-এর **API Server** হলো Kubernetes API-তে request পাঠানোর মূল প্রবেশপথ। `kubectl` দিয়ে manifest apply করলে API Server-এর কাছে resource তৈরি বা update করার request যায়।

~~~mermaid
flowchart LR
  DEV["ByteBistro engineer"] --> K["kubectl"]
  K --> API["Kubernetes API Server"]
  API --> STATE["Kubernetes API objects"]
~~~

API Server request গ্রহণ করলেই container নিজে থেকে চালু হয় না। API Server request validate ও process করে; এরপর Scheduler, Controller এবং Node-এর kubelet নিজ নিজ দায়িত্ব পালন করে। API Server কীভাবে authentication, validation ও cluster state সংরক্ষণের workflow পরিচালনা করে, তা Chapter 10-এ বিস্তারিত দেখব।

## 4. Container-কে Kubernetes কীভাবে চালায়?

Kubernetes-এ container-কে সরাসরি deploy করা হয় না; container চলে **Pod**-এর মধ্যে। Pod হলো Kubernetes-এর সবচেয়ে ছোট deployable unit। Scheduler container-কে আলাদাভাবে নয়, Pod-কে একটি Node-এ place করে।

সাধারণ application-এর ক্ষেত্রে একটি Pod-এ একটি container থাকে। তবে tightly coupled একাধিক container-ও একই Pod-এ থাকতে পারে। একই Pod-এর container-গুলো network identity ও নির্দিষ্ট shared storage ব্যবহার করতে পারে। কেন এমন দরকার হয় এবং তারা কী share করে, Chapter 02-তে বিস্তারিত দেখব।

~~~mermaid
flowchart TD
  CL["Cluster"] --> N["Node"]
  N --> P["Pod"]
  P --> C["Container: ByteBistro menu web"]
~~~

Pod-কে এমন একটি resource unit হিসেবে ভাবতে পারো, যার ভেতরে application container চলে এবং Scheduler পুরো Pod-টিকে একটি Node-এ place করে। সাধারণত Pod-এর নিজস্ব cluster-internal IP থাকে। তবে Pod replace হলে IP বদলাতে পারে, তাই application configuration-এ এই IP hard-code করা ঠিক নয়। Service ও Pod networking Chapter 04-তে শিখব।

প্রথমে একটি Pod চালাব। পরে যখন Pod-এর replica maintain, replace বা update করার প্রয়োজন হবে, তখন Deployment-এর মতো higher-level resource শিখব।

## 5. Namespace দিয়ে resource আলাদা রাখা

একটি cluster-এ অনেক team বা application-এর resource থাকতে পারে। সব Pod, Service ও ConfigMap একই জায়গায় রাখলে resource খুঁজে পাওয়া এবং পরিচালনা করা কঠিন হয়।

**Namespace** হলো cluster-এর মধ্যে namespaced resource-গুলোকে আলাদা group করার উপায়। যেমন ByteBistro-র resource-গুলো `bytebistro-ch01` Namespace-এ রাখতে পারি।

Namespace resource organize করতে সাহায্য করে, কিন্তু এটি নিজে থেকে শক্ত security boundary নয়। কে কোন Namespace-এর resource দেখতে বা পরিবর্তন করতে পারবে, তা RBAC-এর মতো authorization ব্যবস্থা দিয়ে নিয়ন্ত্রণ করতে হয়। Security Chapter 09-এ শিখব।

## 6. Minikube প্রস্তুত কি না যাচাই

Chapter 00-এর Lab-এ Docker Engine সম্পর্কে ধারণা পেয়েছ। Minikube ও kubectl install না থাকলে repository root-এর [Learning environment](../../README.md#learning-environment) অংশ অনুসরণ করো। এখানে Minikube local Kubernetes cluster তৈরি করবে। আমরা Docker driver ব্যবহার করব, তাই Minikube Node-টি host-এর Docker Engine-এ container হিসেবে চলবে। কিন্তু Kubernetes-এর Pod container Node-এর ভিতরের Container Runtime দিয়ে চালানো হয়; Docker host-এর container আর Kubernetes Pod-এর container একই layer নয়। Optional inspection lab-এ এই পার্থক্য নিজে দেখতে পারবে।

`kubectl context` হলো kubectl-এর একটি connection profile। এতে কোন cluster-এ connect করবে, কোন user credentials ব্যবহার করবে এবং default হিসেবে কোন Namespace ধরবে, তা নির্ধারিত থাকে। তাই command চালানোর আগে context যাচাই করা জরুরি; ভুল context থাকলে অজান্তে অন্য cluster পরিবর্তন হয়ে যেতে পারে।

~~~bash
minikube start --driver=docker
kubectl config current-context
kubectl get nodes
~~~

- `minikube start --driver=docker` local Minikube cluster চালু করে বা তৈরি করে।
- `kubectl config current-context` দেখায় kubectl বর্তমানে কোন cluster context ব্যবহার করছে।
- `kubectl get nodes` cluster-এর Node ও readiness দেখায়।

এই tutorial-এ current context-এর নাম `minikube` এবং Node-এর status `Ready` থাকা দরকার। অন্য context দেখালে থামো এবং সঠিক context নির্বাচন করো। `Ready` মানে Kubernetes-এর দৃষ্টিতে Node workload চালানোর জন্য প্রস্তুত। তবে Node-এ চলা প্রতিটি application-ও healthy, এমন নিশ্চয়তা এর অর্থ নয়।

## 7. ByteBistro-র প্রথম workload

এখন whoami server image ব্যবহার করব। এটি ByteBistro-র আসল Backend নয়, বরং একটি ছোট stand-in web application। এতে container চালু হয়েছে কি না HTTP response দিয়ে পরীক্ষা করা সহজ হবে।

~~~yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bytebistro-ch01
---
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

এই YAML file-এ দুটি Kubernetes object আছে। `---` চিহ্ন দিয়ে object দুটিকে আলাদা করা হয়েছে।

প্রথম object Namespace তৈরি করে। দ্বিতীয় object একটি Pod তৈরি করে। Pod-এর manifest-এ:

- `apiVersion` বলে কোন Kubernetes API version-এর resource ব্যবহার হচ্ছে।
- `kind` বলে resource-এর ধরন, এখানে `Pod`।
- `metadata`-তে নাম, Namespace ও label থাকে।
- `spec`-এ Pod-এর desired configuration থাকে।
- `containers`-এ কোন image থেকে container চালাতে হবে তা বলা হয়।
- `containerPort: 80` manifest-এ জানায় যে container-এর application port 80 ব্যবহার করার কথা। এটি application-কে port 80-এ listen করায় না; application-এর নিজের configuration-এই listening port নির্ধারিত হয়। এই field নিজে থেকে host বা Internet-এ port খুলে দেয় না। পরে Service-এর `targetPort` দিয়ে Pod-এর application port-এ traffic পাঠানোর বিষয়টি Chapter 04-তে শিখব।

এই manifest-এ সরাসরি একটি Pod তৈরি করছি, Deployment নয়। তাই Pod object delete করলে Kubernetes নিজে থেকে replacement Pod তৈরি করবে না। তবে Pod-এর ভেতরের container process crash করলে kubelet Pod-এর restart policy অনুযায়ী container-টি আবার চালানোর চেষ্টা করতে পারে। Container restart আর নতুন Pod তৈরি হওয়া এক ঘটনা নয়। Deployment কীভাবে Pod-এর replica সংখ্যা বজায় রাখে, Chapter 03-তে শিখব।

এই manifest পড়ার সময় কয়েকটি YAML field নতুন মনে হতে পারে। এগুলো Kubernetes object-এর পরিচয় ও configuration প্রকাশ করে:

| YAML field | অর্থ |
|---|---|
| `apiVersion` | কোন Kubernetes API version দিয়ে object-টি বর্ণনা করা হচ্ছে। যেমন core resource-এর জন্য `v1`; Deployment-এর জন্য `apps/v1`। |
| `kind` | কী ধরনের object তৈরি হবে, যেমন `Namespace`, `Pod` বা `Deployment`। |
| `metadata` | object-এর পরিচিতিমূলক তথ্য। `name` হলো object-এর নাম, `namespace` বলে এটি কোন Namespace-এ থাকবে, আর `labels` হলো object-কে চিহ্নিত করার key-value tag। |
| `spec` | object-টির desired configuration, অর্থাৎ Kubernetes-কে কেমন অবস্থা তৈরি বা বজায় রাখতে বলছি। |
| `containers` | Pod-এর মধ্যে কোন container চলবে, তার তালিকা। `image` বলে কোন Container Image ব্যবহার হবে। |

এখানে `metadata.namespace`-এ `bytebistro-ch01` দেওয়া হয়েছে, তাই Pod-টি ওই Namespace-এ তৈরি হবে। Namespace object নিজে cluster-scoped, তাই তার metadata-তে `namespace` field দেওয়া হয়নি। `labels` এখন শুধু Pod-কে চিহ্নিত করছে; পরের chapter-এ selector দিয়ে এই label ব্যবহার করে Pod খুঁজব।

YAML-এ indentation গুরুত্বপূর্ণ। একই স্তরের field একই indentation-এ থাকে। `-` দিয়ে list-এর একটি item বোঝানো হয়, যেমন `containers` list-এর `web` container। `---` দিয়ে একই file-এ একাধিক YAML document আলাদা করা হয়।

File-টি `bytebistro-first-pod.yaml` নামে save করে Lab 01 অনুসরণ করো।

## 8. Apply করার পর কী ঘটল?

`kubectl apply` manifest API Server-এ পাঠায়। API Server request validate ও process করে এবং resource object তৈরি বা update করে। এরপর Scheduler Pod-এর জন্য উপযুক্ত Node নির্বাচন করে। Node-এর kubelet সেই Pod-এর specification দেখে Container Runtime-কে container চালাতে বলে।

~~~mermaid
sequenceDiagram
  participant You
  participant K as kubectl
  participant API as API Server
  participant S as Scheduler
  participant Node as Node kubelet
  participant CR as Container Runtime
  You->>K: ① Apply the manifest
  K->>API: ② Submit Namespace and Pod objects
  API-->>K: ③ Accept the API requests
  S->>API: ④ Watch for an unscheduled Pod
  API-->>S: ⑤ Notify Scheduler about the Pod
  S->>API: ⑥ Bind the Pod to a suitable Node
  Node->>API: ⑦ Observe the Pod assigned to this Node
  Node->>CR: ⑧ Ask runtime to start the container
  CR-->>Node: ⑨ Return container state
  Node->>API: ⑩ Report Pod status
~~~

ধাপগুলো এভাবে পড়ো:

1. **Manifest apply:** তুমি `kubectl apply` চালাও।
2. **API request:** `kubectl` manifest-এর Namespace ও Pod object API Server-এ পাঠায়। Namespace আগে থেকে না থাকলে manifest-এর Namespace object-টিও তৈরি হয়।
3. **Request accepted:** API Server request validate ও process করে object সংরক্ষণ করে; `kubectl`-কে response দেয়।
4. **Scheduler watch:** Scheduler unscheduled Pod-এর পরিবর্তন দেখার জন্য API Server-এ watch করে। এই watch সাধারণত আগে থেকেই active থাকে।
5. **Pod detected:** নতুন unscheduled Pod তৈরি হওয়ায় API Server Scheduler-কে পরিবর্তনটি জানায়।
6. **Node selection:** Scheduler উপযুক্ত Node নির্বাচন করে Pod-টিকে সেই Node-এর সঙ্গে bind করে।
7. **kubelet observes Pod:** নির্বাচিত Node-এর kubelet তার Node-এ assigned Pod-এর specification observe করে। kubelet-ও আগে থেকেই watch করে।
8. **Container start:** kubelet Container Runtime-কে Pod-এর container চালু করার নির্দেশ দেয়।
9. **Container state:** Runtime container-এর বর্তমান state kubelet-কে জানায়।
10. **Status report:** kubelet Pod-এর status API Server-এ report করে।

**মনে রাখবে:** Scheduler শুধু Pod-এর জন্য Node নির্বাচন করে। Container চালানোর দায়িত্ব Node-এর kubelet ও Container Runtime-এর। Diagram-টি simplified; বাস্তবে watch connection ধাপ ৪ বা ৭-এ নতুন করে শুরু হয় না, এগুলো আগে থেকেই active থাকতে পারে।

এটি একটি simplified flow। বাস্তবে Scheduler ও kubelet API Server-এর resource watch করে। API Server cluster state সংরক্ষণের প্রক্রিয়ার সঙ্গে সমন্বয় করে। Container image download, container start এবং Pod status update হতে কিছু সময় লাগতে পারে। Chapter 10-এ Control Plane-এর component-গুলোর কাজ একসঙ্গে খুলে দেখব।

## 9. Lab 01: প্রথম workload deploy করো

Lab-এ যাওয়ার আগে command-এর কয়েকটি notation জেনে রাখো। Kubernetes tutorial-এ বারবার এগুলো দেখবে:

- `-f <file>`: `--filename`-এর ছোট রূপ। কোন YAML manifest file থেকে resource পড়তে হবে, তা বলে। যেমন `kubectl apply -f bytebistro-first-pod.yaml`।
- `-n <namespace>`: `--namespace`-এর ছোট রূপ। কোন Namespace-এর resource নিয়ে কাজ করতে হবে, তা নির্দিষ্ট করে। যেমন `kubectl get pods -n bytebistro-ch01`। এটি resource-কে অন্য Namespace-এ সরায় না; শুধু command-এর scope নির্ধারণ করে।
- `-o <format>`: `--output`-এর ছোট রূপ। Output কোন format-এ দেখতে চাও তা বলে। `wide` অতিরিক্ত column দেখায়, `yaml` object-এর YAML representation দেখায়, `json` JSON দেখায়। পরে `jsonpath` দিয়ে নির্দিষ্ট field বের করব।
- `-A`: `--all-namespaces`-এর ছোট রূপ। সব Namespace-এর resource দেখায়। এটি `-n`-এর সঙ্গে একসঙ্গে ব্যবহার করা হয় না।
- `-w`: `--watch`-এর ছোট রূপ। একবার output দেখিয়ে শেষ না করে resource বদলালে নতুন output দেখাতে থাকে; বন্ধ করতে `Ctrl+C` চাপো।
- `-c <container>`: Pod-এর কোন container-এ command চালাবে বা logs দেখবে, তা নির্দিষ্ট করে। Multi-container Pod-এ দরকার হয়।
- `--sort-by=<field>`: নির্দিষ্ট field অনুযায়ী output সাজায়। যেমন `--sort-by=.metadata.creationTimestamp` পুরোনো থেকে নতুন event সাজাতে পারে।
- `--for=<condition>` ও `--timeout=<time>`: `kubectl wait`-এ কোন condition-এর জন্য অপেক্ষা করবে এবং সর্বোচ্চ কতক্ষণ অপেক্ষা করবে, তা বলে।
- `--`: `kubectl exec`-এর option শেষ হয়েছে বোঝায়; এর পরের অংশটি container-এর ভিতরে চালানোর command।

Command-এর মূল অংশটি হলো `kubectl <verb> <resource>`। যেমন `get pods` resource দেখায়, `describe pod` বিস্তারিত তথ্য ও Events দেখায়, আর `apply` manifest-এর desired configuration API Server-এ পাঠায়। Flag command-কে অতিরিক্ত নির্দেশ দেয়.

[Lab 01: ByteBistro-এর প্রথম Kubernetes workload](labs/01-first-workload.md)

Lab-এ Minikube context যাচাই, আলাদা Namespace ও Pod তৈরি, Pod status ও Events দেখা, port-forward দিয়ে HTTP response পরীক্ষা এবং নিজের lab resource cleanup করবে।

## Optional: cluster-এর ভেতরে উঁকি

প্রথম workload deploy করে behavior বোঝার পর [Optional Lab: Kubernetes Architecture inspect](labs/01-inspect-cluster.md) অনুসরণ করো। এখানে Minikube Node, Control Plane Pod এবং host Docker container বনাম Node-এর ভিতরের Pod container-এর পার্থক্য inspect করবে। এটি মূল learning path-এর prerequisite নয়।

## Checkpoint

1. Cluster ও Node-এর পার্থক্য কী?
2. Control Plane এবং Worker Node-এর দায়িত্ব কীভাবে আলাদা?
3. Minikube-এর single-node setup-এ Control Plane ও workload কোথায় চলে?
4. kubectl কি Kubernetes-এর ভিতরের component?
5. API Server-এর কাজ কী? API Server কি নিজে container চালায়?
6. Kubernetes সরাসরি container-এর বদলে Pod schedule করে কেন?
7. Namespace কী কাজে লাগে? এটি কি নিজে security boundary?
8. Pod delete করলে কি Kubernetes নিজে থেকে নতুন Pod তৈরি করে?
9. `containerPort` লিখলেই কি Internet থেকে application access করা যায়?

## Next Chapter

[Chapter 02: Pod-এর ভেতরে কী ঘটে?](../02-pods/README.md)

প্রথম Pod চালানো হয়েছে। কিন্তু Pod-এর container-গুলো কী share করে? Pod-এর IP ও lifecycle কীভাবে কাজ করে? পরের chapter-এ এই প্রশ্নগুলোর উত্তর খুঁজব।
