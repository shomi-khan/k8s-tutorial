# Chapter 10: Kubernetes-এর ভেতরে Desired State কীভাবে বাস্তব হয়?

[← Tutorial home](../../README.md) · [← Chapter 09: Security](../09-security/README.md)

ByteBistro team Deployment apply করল। কিছুক্ষণের মধ্যে Pod তৈরি হলো। কিন্তু `kubectl apply` command নিজে Node-এ গিয়ে container চালায়নি। তাহলে API request থেকে running container পর্যন্ত কারা কাজ করল?

এই chapter-এ Control Plane-এর component, API Server, etcd, Scheduler, Controller ও kubelet-এর সহযোগিতা এবং reconciliation বুঝব।

## 1. Cluster-এর দুই বড় দিক

Kubernetes cluster-কে conceptual ভাবে Control Plane এবং Worker Node-এর দায়িত্বে ভাগ করে দেখা যায়।

- **Control Plane:** cluster-এর desired state গ্রহণ, সংরক্ষণ, scheduling ও reconciliation সমন্বয় করে।
- **Worker Node:** assigned workload চালায় এবং status report করে।

```mermaid
flowchart TD
  U["kubectl / API client"] --> API["kube-apiserver"]
  API <--> ETCD[("etcd: cluster state")]
  API <--> S["kube-scheduler"]
  API <--> C["Controllers"]
  API <--> K["kubelet on Node"]
  K --> CRI["Container runtime"]
  CRI --> POD["Pod containers"]
```

Diagram-টি simplified। বাস্তবে component-গুলো API Server-এর মাধ্যমে resource watch/update করে; সব component সরাসরি etcd access করে না।

## 2. API Server: cluster-এর front door

Kubernetes API Server হলো control plane-এর প্রধান API endpoint। `kubectl` YAML-কে API request হিসেবে পাঠায়। API Server authentication, authorization, admission processing, validation এবং persistence workflow পরিচালনা করে।

একটি manifest apply করলে API Server resource গ্রহণ ও validate করে, তারপর desired state store হয়। API Server application container নিজে start করে না।

## 3. etcd: cluster state-এর persistent store

etcd হলো distributed key-value store, যেখানে Kubernetes cluster-এর state সংরক্ষিত হয়। API Server etcd-এর সঙ্গে কথা বলে। Kubernetes component-গুলো সাধারণত API Server-এর মাধ্যমে resource read/watch/update করে।

etcd application database নয়। ByteBistro-র order data এখানে রাখার কথা নয়। এটি Kubernetes-এর cluster state store।

Production-এ etcd backup, encryption, quorum, latency ও recovery অত্যন্ত গুরুত্বপূর্ণ।

## 4. Controller: desired ও actual state মিলিয়ে রাখা

Controller একটি control loop চালায়:
1. API থেকে resource state observe করে।
2. Actual state ও desired state তুলনা করে।
3. পার্থক্য থাকলে API-তে action নেয়।
4. আবার observe করে।

উদাহরণ: Deployment-এ replicas 3 চাই। ReplicaSet controller দেখে matching Pod 2টি। সে একটি Pod create করার জন্য API request পাঠায়। Pod create হয়ে গেলে Scheduler Node বেছে নেয়।

```mermaid
sequenceDiagram
  participant U as kubectl
  participant API as API Server
  participant DB as etcd
  participant D as Deployment Controller
  participant R as ReplicaSet Controller
  participant S as Scheduler
  participant K as kubelet
  U->>API: Create Deployment (replicas=3)
  API->>DB: Persist desired state
  D->>API: Observe Deployment
  D->>API: Create ReplicaSet
  R->>API: Observe ReplicaSet
  R->>API: Create 3 Pods
  S->>API: Assign Nodes
  K->>API: Observe assigned Pod
  K->>K: Ask runtime to start containers
  K->>API: Report Pod status
```

Controller কোনো একবারের script নয়। Reconciliation loop বারবার চলে, কারণ actual state বদলাতে পারে।

## 5. Scheduler: Node নির্বাচন

Scheduler unscheduled Pod দেখে feasible Node filter ও score করে একটি Node বেছে নেয়। Scheduler container চালায় না। Node assignment-এর পরে kubelet Pod চালানোর চেষ্টা করে।

Scheduling policy ও resource request Chapter 07-এ শিখেছি।

## 6. kubelet ও Container Runtime

প্রতিটি Worker Node-এ kubelet থাকে। kubelet API Server থেকে তার Node-এ assigned Pod-এর desired specification observe করে এবং container runtime-এর সঙ্গে মিলে Pod চালায়।

Container runtime image pull ও container lifecycle manage করে। CRI (Container Runtime Interface) হলো kubelet ও runtime-এর integration interface। Runtime হিসেবে containerd বা CRI-O থাকতে পারে।

## 7. Watch ও event-driven control

Component-গুলো API object watch করে পরিবর্তন দ্রুত জানতে পারে। Watch event notification দেয়; কিন্তু event হারিয়ে গেলে বা component restart হলে controller আবার current state read করে কাজ চালিয়ে যেতে পারে। তাই durable truth হলো API state, event stream নয়।

## 8. Lab 10: Reconciliation নিজের চোখে দেখো

[Lab 10: Deployment controller ও watch](labs/10-reconciliation.md)

Lab-এ Deployment apply করবে, Pod delete করবে, ReplicaSet replacement তৈরি করছে তা observe করবে। Watch stream ও Events-এর পার্থক্য দেখবে।

## Checkpoint

1. API Server কি container চালায়?
2. etcd-তে কী ধরনের state থাকে?
3. Deployment controller ও ReplicaSet controller-এর কাজ কী?
4. Scheduler ও kubelet-এর দায়িত্বের পার্থক্য কী?
5. Controller loop বারবার observe করে কেন?
6. Watch event হারালে desired state recovery কীভাবে সম্ভব?

## Next Chapter

[Chapter 11: Troubleshooting](../11-troubleshooting/README.md)

এবার application কাজ না করলে অনুমান নয়, Kubernetes-এর Events, logs, status ও endpoint evidence দিয়ে diagnosis করব।

## Further Reading

- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)
- [etcd](https://etcd.io/docs/)
