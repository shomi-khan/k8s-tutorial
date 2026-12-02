# Chapter 13: ByteBistro Capstone

[← Tutorial home](../../README.md) · [← Chapter 12: Production](../12-production/README.md)

এতক্ষণে ByteBistro-র application চালানো, Pod lifecycle, Deployment, networking, configuration, storage, scheduling, health check, security এবং production reliability-এর মৌলিক ধারণা শিখেছ। এবার আলাদা আলাদা concept একত্রে ব্যবহার করব।

এই capstone একটি learning environment, production-ready commerce platform নয়। Database, payment gateway, real credential, TLS certificate authority বা cloud infrastructure থাকবে না। লক্ষ্য হলো Kubernetes resource-গুলোর সম্পর্ক ও operational behavior বোঝা।

## 1. Architecture

আমাদের stack:
- **Frontend:** NGINX web workload।
- **Backend:** HTTP echo workload, যাতে request route হওয়া বোঝা যায়।
- **Configuration:** ConfigMap।
- **Credential example:** dummy Secret, কোনো real password নয়।
- **Persistent data:** একটি PVC ও file-writer Pod, যা storage lifecycle দেখায়।
- **Networking:** Frontend ও Backend-এর ClusterIP Service।
- **External entry:** Ingress Controller ও Ingress resource।
- **Health:** readiness/liveness probe।
- **Security:** dedicated ServiceAccount ও namespace-scoped RBAC।

```mermaid
flowchart TD
  U["Browser / curl"] --> IC["Ingress Controller"]
  IC --> F["Frontend Service"]
  IC --> B["Backend Service"]
  F --> FP["Frontend Deployment Pods"]
  B --> BP["Backend Deployment Pods"]
  BP --> CM["ConfigMap"]
  BP --> SEC["Secret"]
  DATA["Data writer Pod"] --> PVC["PersistentVolumeClaim"]
  PVC --> PV["PersistentVolume"]
```

## 2. Capstone deliverables

Capstone শেষ হলে তোমার কাছে থাকবে:
- একটি Namespace-এ deploy করা application stack।
- দুইটি Deployment ও তাদের Service।
- ConfigMap ও dummy Secret reference।
- PVC-backed data persistence demonstration।
- Readiness ও liveness probe।
- Ingress rule।
- Least-privilege ServiceAccount/Role/RoleBinding।
- Troubleshooting evidence ও short architecture explanation।

## 3. Build sequence

একবারে সব manifest apply না করে নিচের order-এ এগোও:

1. Minikube context ও Ingress Controller যাচাই।
2. Namespace, ConfigMap, Secret ও ServiceAccount।
3. Backend Deployment ও Service।
4. Frontend Deployment ও Service।
5. PVC ও data-writer Pod।
6. Ingress Resource।
7. RBAC permission verify।
8. Request path test।
9. Failure experiment ও diagnosis।
10. Cleanup।

## 4. Lab 13: ByteBistro deploy ও troubleshoot

[Lab 13: Full stack capstone](labs/13-bytebistro-capstone.md)

Lab-এ step-by-step manifest তৈরি করবে, deploy করবে, request route করবে, Pod replacement ও PVC persistence পরীক্ষা করবে, এবং controlled selector failure diagnose করবে।

## 5. Architecture review questions

1. Frontend কেন Backend Pod IP hard-code করে না?
2. Ingress Resource এবং Controller-এর কাজ কীভাবে আলাদা?
3. ConfigMap ও Secret-এর value কীভাবে Pod-এ পৌঁছায়?
4. Backend Pod replace হলে Service কীভাবে নতুন endpoint পায়?
5. PVC কেন Deployment-এর container filesystem থেকে আলাদা?
6. Readiness failure হলে Service traffic behavior কী?
7. ServiceAccount-কে cluster-admin না দিয়ে Role দেওয়া হলো কেন?
8. একটি Node failure হলে এই single-node lab environment-এর কী সীমাবদ্ধতা?
9. Real production-এ কোন componentগুলো external managed service হবে?
10. কোন data backup, monitoring ও recovery strategy এখনো অনুপস্থিত?

## Completion criteria

Capstone complete তখনই, যখন শুধু `kubectl apply` সফল হয়েছে তা নয়, তুমি ব্যাখ্যা করতে পারবে:
- প্রতিটি resource কেন আছে।
- কোন controller resource তৈরি বা reconcile করে।
- Request কোথা দিয়ে Pod-এ পৌঁছায়।
- Pod replace হলে কোন identity বদলায়, কোনটি থাকে।
- Configuration/Secret কীভাবে delivered হয়।
- Failure হলে কোন evidence দিয়ে root cause খুঁজবে।
- Local Minikube demonstration আর production cloud architecture কোথায় আলাদা।

## শেখা চালিয়ে যাও

Kubernetes শেখা এই capstone-এ শেষ নয়। এরপর তুমি Gateway API, StatefulSet, Jobs/CronJobs, NetworkPolicy, Helm, GitOps, policy engines, service mesh, observability stack এবং managed Kubernetes-এর মতো topic গভীরভাবে শিখতে পারো। প্রতিটি নতুন tool শেখার আগে কোন operational problem সেটি সমাধান করছে, সেটি চিহ্নিত করো।
