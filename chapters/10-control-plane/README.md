# Chapter 10: ByteBistro-র Pod কে তৈরি করল?

[← Tutorial home](../../README.md) · [← Chapter 09: Security](../09-security/README.md)

## ByteBistro-র ঘটনা: একটি command, কিন্তু কাজ করল অনেক component

Team নতুন release deploy করতে `kubectl apply` চালাল। কিছুক্ষণ পর তিনটি Pod `Running`। অথচ engineer কোনো Node-এ login করেনি, container চালু করার command দেয়নি, এমনকি Pod কোন Node-এ চলবে সেটিও ঠিক করেনি।

তারপর engineer একটি Pod delete করে দেখল, কিছুক্ষণের মধ্যেই নতুন Pod তৈরি হয়েছে।

প্রশ্নগুলো:
- API request কে গ্রহণ করল?
- Deployment থেকে ReplicaSet কে তৈরি করল?
- ReplicaSet-এর জন্য Pod কে তৈরি করল?
- Pod কোন Node-এ যাবে, কে ঠিক করল?
- Node-এ container কে চালাল?
- Pod delete হলে replacement-এর সিদ্ধান্ত কে নিল?

এই কাজগুলো Kubernetes-এর Control Plane এবং Node-এর একাধিক component নিজেদের দায়িত্ব অনুযায়ী সম্পন্ন করে।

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

Diagram-টি ধারণা বোঝানোর জন্য। Component-গুলো সাধারণত API Server-এর মাধ্যমে resource read, watch এবং update করে। সব component সরাসরি etcd-এর সঙ্গে যোগাযোগ করে না।

## 2. Control Plane-এর component-গুলো

Kubernetes-এর **Control Plane** cluster-এর desired state এবং cluster পরিচালনার সিদ্ধান্তগুলো সামলায়। এর প্রধান component:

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

Kubernetes API Server হলো cluster-এর প্রধান API endpoint। `kubectl` YAML manifest-কে API request হিসেবে পাঠায়। API Server authentication, authorization, admission processing, validation এবং state persistence-এর workflow পরিচালনা করে।

API Server resource গ্রহণ করলেই container চালু হয় না। এটি desired state update করার প্রবেশদ্বার।

## 4. etcd: Kubernetes-এর state কোথায় থাকে?

Kubernetes-এর cluster state API Server-এর মাধ্যমে etcd-তে সংরক্ষিত হয়। etcd একটি distributed key-value store। এখানে প্রতিটি value একটি unique key-এর সঙ্গে সংরক্ষিত থাকে। Kubernetes object-এর state-ও এই ব্যবস্থায় persist হয়। Kubernetes component-গুলো সাধারণত API Server-এর মাধ্যমে resource read/watch/update করে।

etcd ByteBistro-র order database নয়। এটি Kubernetes-এর cluster state রাখে। Production-এ etcd backup, encryption, quorum, latency ও recovery গুরুত্বপূর্ণ। **Quorum** মানে cluster-এর সিদ্ধান্ত বা write operation গ্রহণের জন্য প্রয়োজনীয় সংখ্যক healthy etcd member-এর সম্মতি।

## 5. kube-controller-manager ও Controller: “তিনটি Pod চাই” কথাটিকে বাস্তব করা

Deployment manifest-এ replicas: 3 থাকলে সেটি desired state। কিন্তু বাস্তবে Pod শূন্য বা দুইটি হতে পারে। Controller-গুলো desired state ও actual state-এর পার্থক্য দেখে action নেয়।

**kube-controller-manager একটি process। এর ভেতরে Deployment controller ও ReplicaSet controller-এর মতো একাধিক আলাদা logical controller চলে।** প্রতিটি controller নির্দিষ্ট resource type watch করে। Deployment controller Deployment-এর desired state দেখে ReplicaSet তৈরি/পরিচালনা করে; ReplicaSet controller Pod-এর সংখ্যা বজায় রাখে। এগুলো আলাদা API Server নয়, একই Kubernetes API-এর সঙ্গে কথা বলে।

একটি controller loop:
1. API থেকে resource state observe করে।
2. Desired state-এর সঙ্গে actual state তুলনা করে।
3. পার্থক্য থাকলে API-তে action নেয়।
4. আবার observe করে।

Desired state ও actual state-এর পার্থক্য কমানোর এই চলমান প্রক্রিয়াকে **reconciliation** বলা হয়। Controller একবার command চালিয়ে থেমে যায় না। এটি বারবার state পরীক্ষা করে এবং প্রয়োজনমতো action নেয়, যতক্ষণ না actual state desired state-এর কাছাকাছি আসে অথবা কোনো বাধা দেখা দেয়।

~~~mermaid
sequenceDiagram
  participant U as kubectl
  participant API as API Server
  participant DB as etcd
  participant D as Deployment Controller
  participant R as ReplicaSet Controller
  participant S as Scheduler
  participant K as kubelet
  U->>API: ① Create Deployment with 3 replicas
  API->>DB: ② Persist desired state
  D->>API: ③ Watch Deployment objects
  API-->>D: ④ Notify controller about the Deployment
  D->>API: ⑤ Create a ReplicaSet
  R->>API: ⑥ Watch ReplicaSet objects
  API-->>R: ⑦ Notify controller about the ReplicaSet
  R->>API: ⑧ Create 3 Pod objects
  S->>API: ⑨ Watch unscheduled Pods
  API-->>S: ⑩ Notify Scheduler about a Pod
  S->>API: ⑪ Bind the Pod to a suitable Node
  K->>API: ⑫ Watch Pods assigned to this Node
  API-->>K: ⑬ Notify kubelet about the assigned Pod
  K->>K: ⑭ Ask runtime to start containers
  K->>API: ⑮ Report Pod status
~~~

ধাপগুলো এভাবে পড়ো:

1. **Deployment request:** `kubectl` তিনটি replica-সহ Deployment তৈরির request API Server-এ পাঠায়।
2. **Persist desired state:** API Server Deployment-এর desired configuration etcd-এ সংরক্ষণ করে।
3. **Deployment watch:** Deployment controller API Server-এ Deployment object watch করে।
4. **Deployment observed:** নতুন Deployment তৈরি হলে API Server controller-কে পরিবর্তনটি জানায়।
5. **ReplicaSet creation:** Deployment controller desired replica count বজায় রাখতে ReplicaSet তৈরি করে।
6. **ReplicaSet watch:** ReplicaSet controller ReplicaSet object watch করে।
7. **ReplicaSet observed:** নতুন ReplicaSet সম্পর্কে controller পরিবর্তনের notification পায়।
8. **Pod creation:** ReplicaSet controller তিনটি Pod object তৈরি করে।
9. **Scheduler watch:** Scheduler unscheduled Pod-এর জন্য watch করে।
10. **Pod observed:** API Server Scheduler-কে unscheduled Pod-এর পরিবর্তন জানায়।
11. **Node binding:** Scheduler Pod-টিকে উপযুক্ত Node-এর সঙ্গে bind করে।
12. **kubelet watch:** প্রতিটি Node-এর kubelet নিজের Node-এ assigned Pod watch করে।
13. **Assigned Pod observed:** সংশ্লিষ্ট kubelet assigned Pod-এর specification সম্পর্কে notification পায়।
14. **Container start:** kubelet Container Runtime-এর সাহায্যে Pod-এর container চালু করে।
15. **Status report:** kubelet Pod-এর status API Server-এ report করে।

**মনে রাখবে:** Controller-গুলো API Server-এর object watch করে এবং desired state বজায় রাখতে বারবার reconciliation চালায়। Scheduler Pod-এর Node নির্বাচন করে; kubelet container চালায়। তিনটি replica তৈরি হলেও তাদের scheduling ও startup আলাদা সময়ে ঘটতে পারে। Diagram-টি একটি representative Pod-এর path দেখায়, তিনটি Pod-এর সম্পূর্ণ parallel execution নয়।

Controller একবারের script নয়। এটি বারবার observe করে, কারণ Pod delete, Node failure বা user update-এ actual state বদলাতে পারে।

## 6. Scheduler: Pod-এর জন্য Node বেছে নেওয়া

ReplicaSet Pod তৈরি করার পর সেগুলোর Node assignment না-ও থাকতে পারে। Scheduler resource request ও placement constraints দেখে feasible Node বেছে নেয় এবং Pod-কে সেই Node-এর সঙ্গে bind করে। Scheduler container চালায় না।

Resource request, affinity ও taint-এর বিস্তারিত Chapter 07-এ শিখেছ।

## 7. kubelet ও Container Runtime: Node-এ workload চালানো

প্রতিটি Worker Node-এ kubelet চলে। kubelet API Server-এর মাধ্যমে নিজের Node-এ assign হওয়া Pod-এর specification দেখে এবং Container Runtime-এর সাহায্যে সেই Pod-এর container চালু রাখে।

Container Runtime image pull ও container lifecycle manage করে। CRI (Container Runtime Interface) হলো kubelet ও runtime-এর integration interface। Runtime হিসেবে containerd বা CRI-O থাকতে পারে।

## 8. Watch: component পরিবর্তন জানে কীভাবে?

Kubernetes component-গুলো API object watch করে পরিবর্তনের notification পেতে পারে। কিন্তু কোনো event miss হলে বা component restart হলে controller API Server থেকে বর্তমান state আবার পড়ে কাজ চালিয়ে যেতে পারে।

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
