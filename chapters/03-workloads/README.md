# Chapter 03: ByteBistro-এর একাধিক Application Copy

> ByteBistro-এর menu page এখন Kubernetes-এ চলছে। কিন্তু একটি Pod দিয়ে production traffic সামলানো যাবে না। Pod বন্ধ হলে replacement কে তৈরি করবে? নতুন version release হলে কীভাবে update হবে?

[← Tutorial home](../../README.md) · [← Chapter 02](../02-pods/README.md)

## 1. একটি Pod যথেষ্ট নয়

ধরো, ByteBistro-এর menu page-এর একটি Pod চলছে। হঠাৎ সেটি crash করল। Standalone Pod-এর container restart হতে পারে, কিন্তু Pod object delete হয়ে গেলে Kubernetes নিজে থেকে আরেকটি Pod তৈরি করবে না।

আরেকটি সমস্যা হলো capacity। User বেড়ে গেলে একই application-এর একাধিক copy চালানো দরকার হতে পারে। হাতে হাতে Pod তৈরি করলে count ধরে রাখা, failure সামলানো এবং version update করা কঠিন।

আমাদের এমন একটি resource দরকার, যাকে বলব: “এই application-এর তিনটি copy সবসময় চালু রাখার চেষ্টা করো।”

## 2. Desired replicas: আমরা কী চাই?

Kubernetes-এ **replica** বলতে একই workload-এর একটি running copy বোঝানো হয়। আমরা যদি তিনটি replica চাই, সেটি desired state-এ ঘোষণা করব।

```mermaid
flowchart TD
  D[Desired: 3 replicas] --> C[Controller observes actual state]
  C -->|2 exist| A[Create one replacement]
  C -->|4 exist| R[Remove one excess]
  A --> O[Observe again]
  R --> O
  O --> C
```

এই বারবার desired state ও actual state মিলিয়ে দেখার প্রক্রিয়াকে **Reconciliation** বলা হয়। Controller একবার command চালিয়ে শেষ করে না; সে continuously observe করে এবং প্রয়োজনীয় action নেয়।

## 3. ReplicaSet: replica সংখ্যা বজায় রাখা

**ReplicaSet** selector দিয়ে নিজের Pod শনাক্ত করে এবং নির্দিষ্ট replica count বজায় রাখার চেষ্টা করে।

এর তিনটি গুরুত্বপূর্ণ অংশ:

| Field | কাজ |
|---|---|
| `replicas` | কতটি Pod চাই |
| `selector` | কোন Pod-গুলো এই ReplicaSet-এর অধীনে |
| `template` | নতুন Pod তৈরি করার blueprint |

```mermaid
flowchart TD
  RS[ReplicaSet: 3 desired] --> P1[Pod 1]
  RS --> P2[Pod 2]
  RS --> P3[Pod 3]
  P2 -. deleted .-> GAP[Only 2 remain]
  RS --> NEW[Create replacement]
  NEW --> P4[New Pod]
```

ReplicaSet-এর selector অবশ্যই Pod template-এর label-এর সঙ্গে match করতে হবে। Selector ভুল হলে কাঙ্ক্ষিত Pod manage হবে না। Label দিয়ে Kubernetes resource-কে চিহ্নিত ও group করা যায়।

## 4. Deployment: application পরিচালনার সহজ interface

ReplicaSet replica count বজায় রাখে। কিন্তু application-এর নতুন version release, rollout history এবং rollback-এর জন্য আরও উচ্চস্তরের resource দরকার।

**Deployment** হলো stateless application workload manage করার সাধারণ Kubernetes resource। Deployment নিজে Pod সরাসরি চালায় না; এটি ReplicaSet তৈরি ও পরিচালনা করে। ReplicaSet Pod তৈরি ও replica count বজায় রাখে।

```mermaid
flowchart TD
  D[Deployment: menu-web] --> RS[ReplicaSet]
  RS --> P1[Pod 1]
  RS --> P2[Pod 2]
  RS --> P3[Pod 3]
```

সাধারণত আমরা Deployment manage করব। Deployment-এর তৈরি ReplicaSet ও Pod সরাসরি edit করে desired state পরিবর্তনের চেষ্টা করব না।

## 5. Deployment manifest পড়ি

```yaml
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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

এখানে:
- `replicas: 3` হলো কাঙ্ক্ষিত Pod সংখ্যা।
- `selector` বলে Deployment কোন Pod-গুলো manage করবে।
- `template` হলো নতুন Pod তৈরির blueprint।
- Template-এর labels selector-এর সঙ্গে match করতে হবে।

এই manifest apply করলে Deployment একটি ReplicaSet তৈরি করবে; ReplicaSet তিনটি Pod তৈরি করার চেষ্টা করবে।

## 6. Pod হারিয়ে গেলে কী ঘটে?

Deployment-managed Pod delete করলে ReplicaSet controller desired count-এর তুলনায় কম Pod দেখতে পায়। সে replacement Pod তৈরি করে। নতুন Pod-এর নাম ও IP আগের Pod-এর মতো হবে না।

```mermaid
sequenceDiagram
  participant You
  participant API as API Server
  participant RS as ReplicaSet controller
  participant S as Scheduler
  participant K as kubelet
  You->>API: Delete one Pod
  RS->>API: Observe replicas below desired
  RS->>API: Create replacement Pod
  S->>API: Assign Node
  K->>API: Start container
  K->>API: Report status
```

এটিকে self-healing behavior বলা হয়। তবে Kubernetes replacement তৈরি করার চেষ্টা করে, application-এর bug বা database failure ঠিক করে না। Image pull error বা Node capacity shortage থাকলে replacement Pod Ready নাও হতে পারে।

## 7. Scale: তিনটি থেকে পাঁচটি replica

Traffic বাড়লে Deployment-এর replica count বাড়াতে পারি:

```bash
kubectl scale deployment/menu-web --replicas=5 -n bytebistro
kubectl get deployment,replicaset,pods -n bytebistro
```

এখানে পাঁচটি replica চাওয়া হয়েছে। কিন্তু Node-এ পর্যাপ্ত CPU/memory না থাকলে সব Pod schedule নাও হতে পারে। Replica count বাড়ানো মানেই নতুন VM বা Node তৈরি হওয়া নয়। Infrastructure scaling আলাদা mechanism; সেটি পরে শিখব।

## 8. Rolling update: নতুন version ধীরে release

ByteBistro-এর নতুন release এসেছে। সব Pod একসঙ্গে বন্ধ করে নতুন version চালালে downtime হতে পারে। Deployment rolling update-এর মাধ্যমে পুরোনো Pod ধীরে ধীরে বদলে নতুন Pod চালু করতে পারে।

```mermaid
flowchart TD
  A[Deployment v1: 3 Pods] --> B[New ReplicaSet v2]
  B --> C[Create new Pod]
  C --> D[Wait for availability]
  D --> E[Reduce old ReplicaSet]
  E --> F[Rollout complete]
```

Image update করতে:

```bash
kubectl set image deployment/menu-web web=nginx:1.27-alpine -n bytebistro
kubectl rollout status deployment/menu-web -n bytebistro
```

Rolling update মানেই zero downtime guarantee নয়। Readiness probe, application compatibility, resource capacity ও dependency-এর অবস্থা গুরুত্বপূর্ণ। Readiness probe পরে আলাদা অধ্যায়ে বিস্তারিত শিখব।

## 9. Rollback: আগের version-এ ফিরে যাওয়া

নতুন release সমস্যা তৈরি করলে Deployment-এর আগের revision-এ ফিরে যেতে পারি:

```bash
kubectl rollout history deployment/menu-web -n bytebistro
kubectl rollout undo deployment/menu-web -n bytebistro
kubectl rollout status deployment/menu-web -n bytebistro
```

Rollback Deployment-এর Pod template আগের revision-এ ফেরায়। Database migration বা external side effect নিজে থেকে reverse করে না।

## 10. Lab: ByteBistro-এর workload resilient করো

[Lab 03: Deployment, scaling, self-healing ও rollout](labs/03-deployment-replicaset.md)

Lab-এ:
1. Namespace-এ Deployment তৈরি করবে।
2. Deployment, ReplicaSet ও Pod-এর সম্পর্ক দেখবে।
3. একটি Pod delete করে replacement observe করবে।
4. Replica count বাড়াবে ও কমাবে।
5. Image update করে rollout দেখবে।
6. Rollback করে আগের revision-এ ফিরবে।

## Checkpoint

1. Standalone Pod delete হলে replacement নিশ্চিত নয় কেন?
2. ReplicaSet-এর দায়িত্ব কী?
3. Deployment কেন ReplicaSet ব্যবহার করে?
4. Selector ও Pod template label-এর মধ্যে সম্পর্ক কী?
5. Desired replicas 3 হলেও Ready Pod কম থাকতে পারে কেন?
6. Scaling application replica বাড়ায়, Node নয়। কেন?
7. Rolling update কীভাবে কাজ করে?
8. Rollback কী ফিরিয়ে আনে, আর কী ফিরিয়ে আনে না?

## Key Takeaways

- Pod একটি workload-এর running unit; একা replica count বজায় রাখে না।
- ReplicaSet desired Pod count বজায় রাখার চেষ্টা করে।
- Deployment ReplicaSet manage করে এবং rollout/rollback workflow দেয়।
- Kubernetes failure-এর পর replacement চেষ্টা করে, কিন্তু application correctness guarantee করে না।
- Scaling, readiness ও capacity পরস্পরের সঙ্গে সম্পর্কিত।

## Next Chapter

[Chapter 04: Kubernetes Networking](../04-kubernetes-networking/README.md)

এখন একাধিক Pod চলছে। কিন্তু Pod-এর IP পরিবর্তন হতে পারে এবং User-দের প্রতিটি Pod-এর address জানা উচিত নয়। পরের অধ্যায়ে Service কীভাবে stable access দেয়, তা শিখব।

## Further Reading

- [Kubernetes: Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes: ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes: Updating a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
