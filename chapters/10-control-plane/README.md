# Chapter 10: ByteBistro-র Pod কে তৈরি করল?

[← Tutorial home](../../README.md) · [← Chapter 09: Security](../09-security/README.md)

## ByteBistro-র ঘটনা: একটি command, কিন্তু কাজ করল অনেক component

Team নতুন release deploy করতে kubectl apply চালাল। কিছুক্ষণ পর তিনটি Pod Running। অথচ engineer নিজে কোনো Node-এ login করেনি, container start করার command দেয়নি, কোন Node-এ Pod চলবে সেটিও বলেনি।

তারপর engineer একটি Pod delete করে দেখল, কিছুক্ষণের মধ্যেই নতুন Pod তৈরি হয়েছে।

প্রশ্নগুলো:
- API request কে গ্রহণ করল?
- Deployment থেকে ReplicaSet কে তৈরি করল?
- ReplicaSet-এর জন্য Pod কে তৈরি করল?
- Pod কোন Node-এ যাবে, কে ঠিক করল?
- Node-এ container কে চালাল?
- Pod delete হলে replacement-এর সিদ্ধান্ত কে নিল?

এই কাজগুলো Kubernetes-এর Control Plane ও Node-এর বিভিন্ন component ভাগ করে করে।

## 1. প্রথমে পুরো ঘটনাটি দেখি

~~~mermaid
flowchart TD
  U["Engineer: kubectl apply"] --> API["API Server"]
  API <--> ETCD[("etcd: cluster state")]
  API <--> CM["kube-controller-manager"]
  CM --> D["Deployment Controller"]
  CM --> R["ReplicaSet Controller"]
  API <--> S["Scheduler"]
  API <--> K["Node kubelet"]
  K --> CRI["Container Runtime"]
  CRI --> P["Running Pod"]
~~~

Diagram-টি conceptual। Component-গুলো সাধারণত API Server-এর মাধ্যমে resource read/watch/update করে। সব component সরাসরি etcd access করে না।

## 2. Control Plane-এর component-গুলো

Kubernetes-এর **Control Plane** cluster-এর desired state ও management decision সামলায়। এর প্রধান component:

- **kube-apiserver:** Kubernetes API-র entry point। kubectl ও অন্যান্য component API Server-এর সঙ্গে কথা বলে।
- **etcd:** Kubernetes cluster-এর persistent key-value store।
- **kube-scheduler:** যেসব Pod-এর Node এখনো নির্ধারিত হয়নি, তাদের জন্য উপযুক্ত Node বেছে নেয়।
- **kube-controller-manager:** Deployment, ReplicaSet, Node ও Job-এর মতো resource manage করার controller loop চালায়।

Cloud environment-এ **cloud-controller-manager** cloud provider-এর সঙ্গে integration-এর কাজ করতে পারে। এটি সব cluster-এ একইভাবে উপস্থিত থাকবে, এমন নয়।

Node-এর নিজস্ব component-ও আছে:

- **kubelet:** Node-এ assigned Pod-এর desired state দেখে container চালু রাখার কাজ করে।
- **Container Runtime:** container image pull ও container lifecycle পরিচালনা করে।
- **kube-proxy:** Service traffic forwarding-এর জন্য data-plane rule পরিচালনা করতে পারে; কিছু cluster-এ eBPF-based alternative এটি replace করে। Networking chapter-এ এ নিয়ে আলোচনা হয়েছে।

~~~mermaid
flowchart TB
  subgraph CP["Control Plane"]
    API["kube-apiserver"]
    ETCD[("etcd")]
    SCH["kube-scheduler"]
    CM["kube-controller-manager"]
    API <--> ETCD
    SCH <--> API
    CM <--> API
  end
  subgraph NODE["Worker Node"]
    K["kubelet"]
    CR["Container Runtime"]
    K --> CR
  end
  K <--> API
~~~

Control Plane component-গুলো API Server-এর মাধ্যমে resource observe ও update করে। Production cluster-এ Control Plane ও Worker Node আলাদা machine-এ থাকতে পারে। Minikube-এর local learning cluster-এ একই Node-এ Control Plane ও workload component চলতে পারে।

## 3. API Server: request গ্রহণ ও যাচাই

Kubernetes API Server হলো cluster-এর প্রধান API endpoint। kubectl YAML-কে API request হিসেবে পাঠায়। API Server authentication, authorization, admission processing, validation এবং persistence workflow পরিচালনা করে।

API Server resource গ্রহণ করলেই container চালু হয় না। এটি desired state update করার প্রবেশদ্বার।

## 4. etcd: Kubernetes-এর state কোথায় থাকে?

API Server-এর মাধ্যমে Kubernetes cluster-এর state etcd-তে সংরক্ষিত হয়। etcd একটি distributed key-value store। Key-value store-এ প্রতিটি record একটি key দিয়ে চেনা যায় এবং সেই key-এর সঙ্গে value রাখা হয়; Kubernetes object-এর state এইভাবে persist হয়। Kubernetes component-গুলো সাধারণত API Server-এর মাধ্যমে resource read/watch/update করে।

etcd ByteBistro-র order database নয়। এটি Kubernetes-এর cluster state রাখে। Production-এ etcd backup, encryption, quorum, latency ও recovery গুরুত্বপূর্ণ। **Quorum** মানে cluster-এর সিদ্ধান্ত বা write operation গ্রহণের জন্য প্রয়োজনীয় সংখ্যক healthy etcd member-এর সম্মতি।

## 5. kube-controller-manager ও Controller: “তিনটি Pod চাই” কথাটিকে বাস্তব করা

Deployment manifest-এ replicas: 3 থাকলে সেটি desired state। কিন্তু বাস্তবে Pod শূন্য বা দুইটি হতে পারে। Controller-গুলো desired state ও actual state-এর পার্থক্য দেখে action নেয়।

**kube-controller-manager একটি process; Deployment controller বা ReplicaSet controller তার ভিতরে চলা আলাদা logical controller।** প্রতিটি controller নির্দিষ্ট resource type watch করে। Deployment controller Deployment-এর desired state দেখে ReplicaSet তৈরি/পরিচালনা করে; ReplicaSet controller Pod-এর সংখ্যা বজায় রাখে। এগুলো আলাদা API Server নয়, একই Kubernetes API-এর সঙ্গে কথা বলে।

একটি controller loop:
1. API থেকে resource state observe করে।
2. Desired state-এর সঙ্গে actual state তুলনা করে।
3. পার্থক্য থাকলে API-তে action নেয়।
4. আবার observe করে।

Desired state ও actual state-এর পার্থক্য কমিয়ে আনার এই চলমান প্রক্রিয়াকে **reconciliation** বলা হয়। Controller কোনো একবারের command চালিয়ে থেমে যায় না; বারবার reconcile করে, যতক্ষণ না actual state desired state-এর কাছাকাছি আসে বা কোনো বাধা থাকে.

~~~mermaid
sequenceDiagram
  participant U as kubectl
  participant API as API Server
  participant DB as etcd
  participant D as Deployment Controller
  participant R as ReplicaSet Controller
  participant S as Scheduler
  participant K as kubelet
  U->>API: Create Deployment replicas=3
  API->>DB: Persist desired state
  D->>API: Watch Deployment objects
  API-->>D: Deployment observed
  D->>API: Create ReplicaSet
  R->>API: Watch ReplicaSets
  API-->>R: ReplicaSet observed
  R->>API: Create 3 Pods
  S->>API: Watch unscheduled Pods
  API-->>S: Pod observed
  S->>API: Bind Pod to a Node
  K->>API: Watch Pods assigned to this Node
  API-->>K: Assigned Pod observed
  K->>K: Ask runtime to start containers
  K->>API: Report Pod status
~~~

Controller একবারের script নয়। এটি বারবার observe করে, কারণ Pod delete, Node failure বা user update-এ actual state বদলাতে পারে।

## 6. Scheduler: Pod-এর জন্য Node বেছে নেওয়া

ReplicaSet Pod তৈরি করার পর সেগুলোর Node assignment না-ও থাকতে পারে। Scheduler resource request ও placement constraints দেখে feasible Node বেছে নেয় এবং Pod-কে সেই Node-এর সঙ্গে bind করে। Scheduler container চালায় না।

Resource request, affinity ও taint-এর বিস্তারিত Chapter 07-এ শিখেছ।

## 7. kubelet ও Container Runtime: Node-এ workload চালানো

প্রতিটি Worker Node-এ kubelet থাকে। kubelet API Server থেকে তার Node-এ assigned Pod-এর desired specification observe করে এবং Container Runtime-এর সঙ্গে মিলে Pod চালায়।

Container Runtime image pull ও container lifecycle manage করে। CRI (Container Runtime Interface) হলো kubelet ও runtime-এর integration interface। Runtime হিসেবে containerd বা CRI-O থাকতে পারে।

## 8. Watch: component পরিবর্তন জানে কীভাবে?

Component-গুলো API object watch করে পরিবর্তনের খবর পেতে পারে। Watch event notification দেয়। কিন্তু event হারিয়ে গেলে বা component restart হলে controller current state আবার read করে কাজ চালিয়ে যেতে পারে।

তাই event stream durable source of truth নয়। Desired state API object-এ থাকে; controller সেটির সঙ্গে actual state মেলানোর চেষ্টা করে।

## 9. Lab 10: একটি Pod delete করে controller-এর কাজ দেখো

[Lab 10: Deployment reconciliation ও watch](labs/10-reconciliation.md)

Lab-এ ByteBistro-র menu API-র তিনটি replica deploy করবে। একটি Pod delete করবে, তারপর দেখবে ReplicaSet কীভাবে replacement Pod তৈরি করে। Owner reference, Events এবং watch output দিয়ে কোন component কী করেছে তা চিহ্নিত করবে।

## Checkpoint

1. ByteBistro-র engineer কি নিজে container start করেছিল?
2. API Server কি container চালায়?
3. etcd-তে কী ধরনের state থাকে?
4. Deployment controller ও ReplicaSet controller-এর কাজ কী?
5. Scheduler ও kubelet-এর দায়িত্বের পার্থক্য কী?
6. Controller loop বারবার observe করে কেন?
7. Watch event হারালে desired state recovery কীভাবে সম্ভব?

## Next Chapter

[Chapter 11: Troubleshooting](../11-troubleshooting/README.md)

এখন জানি Kubernetes-এর ভিতরে desired state কীভাবে বাস্তবায়িত হয়। পরের chapter-এ Events, logs, status ও endpoint evidence দিয়ে ByteBistro-র production incident diagnose করব।
