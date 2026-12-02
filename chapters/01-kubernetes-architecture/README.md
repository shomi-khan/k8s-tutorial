# Chapter 01: ByteBistro-র প্রথম Deployment কেন দরকার হলো?

[← Tutorial home](../../README.md) · [← Chapter 00](../00-kubernetes-foundation/README.md)

## ByteBistro-র ঘটনা: “আমার মেশিনে তো ঠিকই চলছিল!”

ByteBistro-র Backend এখন container image হিসেবে তৈরি। Developer নিজের laptop-এ container চালিয়ে দেখেছে, সব ঠিক আছে। কিন্তু staging server-এ deploy করতে গিয়ে সমস্যা দেখা দিল:

- কোন server-এ application চালানো হবে, সেটি মানুষকে ঠিক করতে হচ্ছে।
- প্রতিটি server-এ container চালানোর command আলাদা করে দিতে হচ্ছে।
- deploy করার সময় ভুল image version বা configuration ব্যবহার হলে server-গুলোর application আলাদা হয়ে যাচ্ছে।
- server restart হলে application আবার চালু করার দায়িত্বও কাউকে নিতে হচ্ছে।
- কতগুলো copy চালু আছে, কোনটি কাজ করছে, সেটি এক জায়গা থেকে বোঝা যাচ্ছে না।

Team এমন ব্যবস্থা চায় যেখানে তারা application-এর কাঙ্ক্ষিত অবস্থা জানাবে, আর platform সেই অবস্থায় পৌঁছানোর কাজ করবে।

এই প্রয়োজন থেকেই Kubernetes-এর সঙ্গে পরিচয়।

## 1. Kubernetes-কে কী দায়িত্ব দিতে চাই?

ধরো, ByteBistro team বলল: “আমাদের menu API-র একটি copy চালু রাখো। একই নিয়মে test এবং production-এ deploy করতে চাই।”

Kubernetes একটি container orchestration platform। আমরা resource-এর desired configuration declare করি। Kubernetes-এর বিভিন্ন component সেই desired state বাস্তবায়নের চেষ্টা করে।

এটি শুধু container start করার command-এর বিকল্প নয়। Scheduling, restart/replacement, service discovery ও rollout-এর মতো operational কাজও সামলায়। প্রতিটি কাজের জন্য আলাদা concept আছে, এবং ByteBistro-র প্রয়োজন অনুযায়ী সেগুলো শিখব।

## 2. Application কোথায় চলবে?

Kubernetes workload চালানোর জন্য এক বা একাধিক machine ব্যবহার করে। Cluster-এর machine-গুলোকে Node বলা হয়। এই Node-গুলোর সমষ্টি হলো Cluster।

~~~mermaid
flowchart TD
  C["ByteBistro Kubernetes Cluster"] --> N1["Node 1"]
  C --> N2["Node 2"]
  N1 --> W1["Application workload"]
  N2 --> W2["Application workload"]
~~~

Local learning-এর জন্য Minikube ব্যবহার করব। সাধারণত একটি local Node-সহ cluster তৈরি হবে। তাই এখানে multi-Node failure দেখা যাবে না, কিন্তু Kubernetes-এর মৌলিক workflow শেখা যাবে।

## 3. Kubernetes-কে কীভাবে নির্দেশ দেব?

Team terminal থেকে resource তৈরি বা inspect করতে চায়। এ কাজের জন্য kubectl ব্যবহার করব। এটি Kubernetes API-তে request পাঠানো client।

Cluster-এর API Server হলো Kubernetes API-র entry point। Resource create, read বা update করার request API Server-এর মাধ্যমে যায়।

~~~mermaid
flowchart LR
  DEV["ByteBistro engineer"] --> K["kubectl"]
  K --> API["Kubernetes API Server"]
  API --> STATE["Cluster desired state"]
~~~

API Server request গ্রহণ করলেই container নিজে থেকে চালু হয় না। Scheduler, controller এবং Node-এর agent-দের মতো component পরবর্তী কাজ করে। এই মুহূর্তে তাদের সব detail জানা জরুরি নয়।

## 4. Container-কে Kubernetes কীভাবে চালায়?

Kubernetes-এ container-কে সরাসরি deploy করার বদলে Pod-এর মধ্যে চালানো হয়। Pod হলো Kubernetes-এর সবচেয়ে ছোট deployable unit। সাধারণ application-এর ক্ষেত্রে একটি Pod-এ একটি application container থাকে।

~~~mermaid
flowchart TD
  CL["Cluster"] --> N["Node"]
  N --> P["Pod"]
  P --> C["Container: ByteBistro menu web"]
~~~

প্রথমে একটি Pod চালাব। পরে Pod replace, scale বা update করার প্রয়োজন হলে Deployment-এর মতো higher-level resource শিখব।

## 5. Minikube প্রস্তুত কি না যাচাই

Chapter 00-এর setup অনুসারে Docker Engine, Minikube এবং kubectl install থাকতে হবে।

~~~bash
minikube start --driver=docker
kubectl config current-context
kubectl get nodes
~~~

Active context minikube এবং Node Ready না হলে পরের command চালিও না।

## 6. ByteBistro-র প্রথম workload

NGINX image ব্যবহার করব। এটি ByteBistro-র আসল Backend নয়, বরং deployment শেখার জন্য ছোট একটি stand-in web application।

~~~yaml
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
~~~

Manifest-এ apiVersion API version, kind resource type, metadata পরিচয়, spec desired configuration এবং containers-এর image ও port নির্দিষ্ট করে। containerPort application কোন port-এ listen করবে তা document করে; এটি নিজে থেকে বাইরে port expose করে না।

File-টি menu-web.yaml নামে save করে Lab 01 অনুসরণ করো।

## 7. Apply করার পর কী ঘটল?

kubectl apply manifest API Server-এ পাঠায়। API Server object গ্রহণ ও validate করে। তারপর cluster-এর component-গুলো desired state বাস্তবায়নের চেষ্টা করে।

~~~mermaid
sequenceDiagram
  participant You
  participant K as kubectl
  participant API as API Server
  participant Cluster as Cluster components
  participant Node as Node
  You->>K: apply manifest
  K->>API: Create Namespace and Pod
  API-->>K: Request accepted
  Cluster->>API: Observe desired Pod
  Cluster->>Node: Assign workload
  Node->>Node: Start container
~~~

এটি simplified flow। বাস্তবে Scheduler Node নির্বাচন করে, kubelet assigned Pod observe করে এবং Container Runtime-এর মাধ্যমে container চালায়। Chapter 10-এ পুরো control loop খুলে দেখব।

## 8. Lab 01: প্রথম workload deploy করো

[Lab 01: ByteBistro-এর প্রথম Kubernetes workload](labs/01-first-workload.md)

Lab-এ Minikube context যাচাই, Namespace ও Pod তৈরি, Pod status/Events দেখা, port-forward দিয়ে HTTP response পরীক্ষা এবং cleanup করবে।

## Optional: cluster-এর ভেতরে উঁকি

প্রথম workload deploy করে behavior বোঝার পর [Optional Lab: Kubernetes Architecture inspect](labs/01-inspect-cluster.md) অনুসরণ করো। এটি মূল learning path-এর prerequisite নয়।

## Checkpoint

1. ByteBistro-র manual deployment workflow-এ কী সমস্যা ছিল?
2. Kubernetes কোন operational কাজ automate করতে সাহায্য করে?
3. Cluster ও Node-এর পার্থক্য কী?
4. kubectl কি Kubernetes-এর ভিতরের component?
5. API Server-এর কাজ কী?
6. Pod কেন Kubernetes-এর deployable unit?
7. containerPort লিখলেই কি Internet থেকে application access করা যায়?

## Next Chapter

[Chapter 02: Pod-এর ভেতরে কী ঘটে?](../02-pods/README.md)

প্রথম Pod চালানো হয়েছে। কিন্তু Pod-এর container-গুলো কী share করে? Pod replace হলে কী বদলায়? পরের chapter-এ এই প্রশ্নগুলোর উত্তর খুঁজব।
