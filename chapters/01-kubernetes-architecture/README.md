# Chapter 01: Kubernetes-এ ByteBistro-এর প্রথম Application

> ByteBistro-এর Backend-কে এবার Kubernetes-এ চালাব। প্রথমে শুধু প্রয়োজনীয় কয়েকটি ধারণা শিখব। Cluster-এর প্রতিটি internal component-এর তালিকা মুখস্থ করার চেষ্টা করব না।

[← Tutorial home](../../README.md) · [← Chapter 00](../00-kubernetes-foundation/README.md)

## 1. নতুন দায়িত্ব: Backend-কে Kubernetes-এ চালাও

ByteBistro-এর application এখন Container Image হিসেবে প্রস্তুত। Engineering Team চায় নিজের computer-এ Kubernetes environment তৈরি করে সেখানে application চালাতে, যাতে production-এর আগে deployment process পরীক্ষা করা যায়।

আমরা Minikube ব্যবহার করব। এটি local machine-এ Kubernetes cluster চালাতে সাহায্য করে।

### Cluster মানে কী?

একটি Kubernetes **Cluster** হলো Kubernetes-এর মাধ্যমে পরিচালিত machine-গুলোর সমষ্টি। যে machine-এ application workload চলে, Kubernetes সেটিকে **Node** বলে।

Local Minikube setup-এ সাধারণত একটি Node-ই থাকে। Production-এ একাধিক Node থাকতে পারে।

```mermaid
flowchart TD
  C[Kubernetes Cluster]
  C --> N1[Node]
  N1 --> W[Application workload]
```

এখন Node-এর ভিতরের সব component জানার দরকার নেই। শুধু মনে রাখো, Node হলো cluster-এর সেই machine যেখানে application চালানোর ব্যবস্থা থাকে।

## 2. Kubernetes-কে নির্দেশ দেওয়ার দরজা

Kubernetes-এর সঙ্গে কথা বলার জন্য আমরা `kubectl` ব্যবহার করব। এটি Kubernetes API-তে request পাঠায়।

Cluster-এর **API Server** হলো Kubernetes-এর মূল API entry point। Resource তৈরি, পড়া বা পরিবর্তনের request API Server-এর মাধ্যমে যায়।

```mermaid
flowchart LR
  YOU[You in terminal] --> K[kubectl]
  K --> API[API Server]
  API --> STATE[Kubernetes cluster state]
```

এখানে `kubectl` Kubernetes নিজে নয়; এটি client। আর API Server-এ request পাঠানো মানেই application container সঙ্গে সঙ্গে চালু হয়ে গেছে, এমন নয়। Cluster-এর অন্য component-গুলো পরবর্তী কাজ করে।

## 3. প্রথম workload চালাতে Pod-এর প্রয়োজন

Kubernetes-এ container সরাসরি deploy করার বদলে **Pod**-এর মধ্যে চালানো হয়। Pod হলো Kubernetes-এর সবচেয়ে ছোট deployable unit। সাধারণত একটি application Pod-এ একটি container থাকে।

এখন Pod-এর গভীরতা শেখার আগে শুধু এই সম্পর্কটি মনে রাখো:

```mermaid
flowchart TD
  CL[Cluster] --> N[Node]
  N --> P[Pod]
  P --> C[Container: ByteBistro API]
```

আমাদের প্রথম mission হলো একটি Pod তৈরি করে তার মধ্যে web server চালানো।

## 4. Minikube environment যাচাই

Chapter 00-এর setup অনুসারে Docker, Minikube ও kubectl install থাকতে হবে।

```bash
minikube start --driver=docker
kubectl config current-context
kubectl get nodes
```

- Minikube local cluster চালু করে।
- `kubectl config current-context` দেখায় command কোন cluster context-এ যাবে।
- `kubectl get nodes` cluster-এর Node দেখায়।

Active context `minikube` এবং Node `Ready` না হলে পরের command চালিও না।

## 5. ByteBistro-এর প্রথম Pod

আমরা আপাতত NGINX image ব্যবহার করব। এটি একটি web server, তাই application চালু হয়েছে কি না HTTP response দিয়ে পরীক্ষা করা সহজ হবে। এটি ByteBistro-এর আসল Backend নয়, বরং deployment শেখার জন্য ছোট একটি stand-in application।

Lab-এর সব resource `bytebistro` namespace-এ থাকবে। Namespace Kubernetes resource-গুলোকে আলাদা group-এ রাখতে সাহায্য করে।

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bytebistro
---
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
        - name: http
          containerPort: 80
```

Manifest-এ এখন কয়েকটি নতুন শব্দ আছে। একে একে বুঝি:

- `apiVersion`: কোন Kubernetes API version দিয়ে object বর্ণনা করছি।
- `kind`: কী ধরনের object তৈরি করতে চাই।
- `metadata.name`: object-এর নাম।
- `namespace`: object কোন namespace-এ থাকবে।
- `spec`: object-টি কেমন হবে, তার desired configuration।
- `containers`: Pod-এর মধ্যে কোন container চলবে।
- `image`: container তৈরি করার image।
- `containerPort`: container কোন port-এ application শোনার কথা জানাচ্ছে। এটি নিজে থেকে বাইরের network-এ port expose করে না।

এই YAML-এর প্রতিটি অংশের বিস্তারিত Pod অধ্যায়ে আসবে। এখন file-টি `menu-web.yaml` নামে save করে Lab 01 অনুসরণ করো।

## 6. Apply করার পর কী ঘটে?

`kubectl apply` manifest API Server-এ পাঠায়। API Server object গ্রহণ ও validate করে। এরপর cluster-এর বিভিন্ন component নিজেদের দায়িত্ব অনুযায়ী কাজ করে। Pod কোন Node-এ চলবে, Node-এর agent কীভাবে container চালাবে, এসব পরে গভীরভাবে দেখব।

```mermaid
sequenceDiagram
  participant You
  participant K as kubectl
  participant API as API Server
  participant Node as Kubernetes Node
  participant App as Container
  You->>K: kubectl apply -f menu-web.yaml
  K->>API: Create Pod request
  API-->>K: Object accepted
  API->>Node: Pod-এর জন্য কাজ নির্ধারিত হয়
  Node->>App: Container চালানোর ব্যবস্থা
```

Diagram-টি ইচ্ছাকৃতভাবে simplified। বাস্তবে Scheduler, kubelet ও Container Runtime-এর মতো component আলাদা দায়িত্ব পালন করে। এদের কাজ আমরা যখন প্রয়োজন হবে তখন খুলে দেখব।

## 7. Lab: প্রথম Application চালাও

[Lab 01: ByteBistro-এর প্রথম Kubernetes workload](labs/01-first-workload.md)

Lab-এ তুমি:
1. Minikube context যাচাই করবে।
2. `bytebistro` namespace তৈরি করবে।
3. NGINX Pod deploy করবে।
4. Pod-এর status ও event দেখবে।
5. Port-forward দিয়ে local browser বা curl থেকে response পরীক্ষা করবে।
6. Pod ও namespace cleanup করবে।

## Optional deep dive: Cluster Architecture inspect করো\n\nপ্রথম workload চালানো ও তার behavior বোঝার পর Control Plane ও Node-এর component নিজের cluster-এ দেখতে চাইলে [Optional Lab: Kubernetes Architecture-এর ভেতরে উঁকি](labs/01-inspect-cluster.md) অনুসরণ করো। এটি মূল learning path-এর prerequisite নয়।\n\n## 8. এই পর্যায়ে Architecture থেকে কী জানা যথেষ্ট?

এখন পর্যন্ত চারটি ধারণা যথেষ্ট:

| ধারণা | এই মুহূর্তে মনে রাখবে |
|---|---|
| Cluster | Kubernetes দিয়ে পরিচালিত machine-গুলোর সমষ্টি |
| Node | Cluster-এর একটি machine |
| API Server | Kubernetes API-তে request নেওয়ার entry point |
| Pod | Container চালানোর deployable unit |

Scheduler, Controller Manager, etcd, kubelet, kube-proxy, CNI ও CSI গুরুত্বপূর্ণ। কিন্তু প্রথম Pod deploy করার আগে এদের সবগুলোর বিস্তারিত জানা জরুরি নয়। পরবর্তী chapter-এ Pod কীভাবে চলে তা বুঝতে গিয়ে Node agent ও runtime-এর ভূমিকা দেখব। Networking ও storage অধ্যায়ে CNI/CSI-এর প্রয়োজনীয়তা আসবে। শেষে Architecture পাঠে সব component একত্র করব।

## Checkpoint

1. Cluster ও Node-এর পার্থক্য কী?
2. kubectl কি Kubernetes-এর ভিতরের component?
3. API Server-এর কাজ কী?
4. Pod কেন Kubernetes-এর deployable unit?
5. `containerPort: 80` লিখলেই কি Internet থেকে application access করা যায়? কেন?
6. `kubectl apply` command দিলে container সঙ্গে সঙ্গে চালু হয় না কেন?

## Key Takeaways

- Minikube local Kubernetes cluster তৈরি ও পরিচালনা করে।
- kubectl API Server-এর সঙ্গে কথা বলার client।
- Node হলো cluster-এর machine; Pod হলো workload চালানোর unit।
- একটি Pod-এর ভিতরে সাধারণত একটি application container থাকে।
- Manifest-এ desired configuration declare করা হয়; cluster-এর component-গুলো সেটি বাস্তবায়নের চেষ্টা করে।

## Next Chapter

[Chapter 02: Pod-এর ভেতরে কী ঘটে?](../02-pods/README.md)

এখন প্রথম Pod চালিয়েছি। পরের অধ্যায়ে বুঝব কেন Kubernetes container-কে সরাসরি নয়, Pod-এর মাধ্যমে পরিচালনা করে এবং Pod-এর container-গুলো কী share করে।

## Further Reading

- [Kubernetes: Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes: Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [kubectl overview](https://kubernetes.io/docs/reference/kubectl/)
