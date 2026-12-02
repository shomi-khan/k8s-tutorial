# Lab 03: ByteBistro-এর Deployment, scaling ও rollout

এই lab-এ ByteBistro-এর menu web workload-কে Deployment দিয়ে manage করব। Deployment → ReplicaSet → Pod relationship, self-healing, scaling, rolling update ও rollback পর্যবেক্ষণ করব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই lab `workload-lab` namespace তৈরি করবে। Cleanup শুধু এই namespace-এর resource মুছবে।

[← Chapter 03: Workloads](../README.md)

## 1. Context যাচাই

```bash
kubectl config current-context
kubectl get nodes
```

Context `minikube` এবং Node `Ready` হওয়া উচিত। অন্য context active থাকলে:

```bash
kubectl config use-context minikube
kubectl config current-context
```

Output `minikube` না হলে থামো।

## 2. Deployment তৈরি

```bash
cat > bytebistro-deployment.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: workload-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: menu-web
  namespace: workload-lab
  labels:
    app: menu-web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: menu-web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
EOF
```

Manifest review করে apply করো:

```bash
kubectl apply -f bytebistro-deployment.yaml
kubectl rollout status deployment/menu-web -n workload-lab
kubectl get deployment,rs,pods -n workload-lab -l app=menu-web -o wide
```

একটি Deployment, একটি ReplicaSet ও তিনটি Pod দেখতে পাওয়ার কথা। Ready হতে সময় লাগতে পারে।

## 3. Ownership inspect করো

```bash
kubectl describe deployment menu-web -n workload-lab
kubectl get rs -n workload-lab -l app=menu-web
kubectl get pods -n workload-lab -l app=menu-web --show-labels
kubectl get pods -n workload-lab -l app=menu-web -o jsonpath='{range .items[*]}{.metadata.name}{" owner="}{.metadata.ownerReferences[0].name}{" uid="}{.metadata.uid}{"\n"}{end}'
```

প্রতিটি Pod কোন ReplicaSet-এর owned, এবং Pod নামগুলো কেন একই prefix-এর তা ব্যাখ্যা করার চেষ্টা করো।

## 4. Self-healing observe করো

```bash
kubectl get pods -n workload-lab -l app=menu-web
```

একটি Pod name নিয়ে delete করো:

```bash
kubectl delete pod <pod-name> -n workload-lab
kubectl get pods -n workload-lab -l app=menu-web -w
```

Watch শেষ করতে Ctrl+C চাপো। নতুন Pod আসতে পারে, তার UID/name পুরোনো Pod-এর থেকে আলাদা হবে। ReplicaSet desired count পূরণের চেষ্টা করছে।

## 5. Scale up ও down

```bash
kubectl scale deployment/menu-web --replicas=5 -n workload-lab
kubectl get deployment,rs,pods -n workload-lab -l app=menu-web
kubectl scale deployment/menu-web --replicas=2 -n workload-lab
kubectl get deployment,rs,pods -n workload-lab -l app=menu-web
```

প্রতিটি command-এর আগে অনুমান করো কত Pod তৈরি বা terminate হবে। Scale command desired replica count পরিবর্তন করে; controller-এর কাজ সম্পূর্ণ হতে সময় লাগে।

## 6. Rolling update

```bash
kubectl set image deployment/menu-web web=nginx:1.28 -n workload-lab
kubectl rollout status deployment/menu-web -n workload-lab
kubectl get deployment,rs,pods -n workload-lab -l app=menu-web
kubectl rollout history deployment/menu-web -n workload-lab
```

Observe করো:
- নতুন ReplicaSet তৈরি হয়েছে কি?
- পুরোনো ও নতুন ReplicaSet কিছু সময় একসঙ্গে ছিল কি?
- নতুন Pod Ready হওয়ার আগে rollout কেন এগোতে নাও পারে?
- এই lab-এ readiness probe না থাকার সীমাবদ্ধতা কী?

Rolling update মানেই zero downtime guarantee নয়। Readiness probe, application compatibility, capacity ও dependency গুরুত্বপূর্ণ।

## 7. Rollback

```bash
kubectl rollout undo deployment/menu-web -n workload-lab
kubectl rollout status deployment/menu-web -n workload-lab
kubectl rollout history deployment/menu-web -n workload-lab
kubectl get deployment,rs,pods -n workload-lab -l app=menu-web
kubectl get deployment menu-web -n workload-lab -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Rollback Deployment-এর আগের Pod template revision ফিরিয়ে আনে। এটি application data বা external side effect reverse করে না।

## 8. Event investigation

```bash
kubectl describe deployment menu-web -n workload-lab
kubectl get events -n workload-lab --sort-by=.metadata.creationTimestamp
```

কোনো Pod Pending/NotReady হলে তার describe output-এর Events অংশ দেখো। Cluster resource কম হলে experiment skip করতে পারো।

## 9. Cleanup

```bash
kubectl delete namespace workload-lab
kubectl get namespace workload-lab
```

Namespace delete হলে এর Deployment, ReplicaSet ও Pod-সহ namespaced resources মুছে যাবে।

## Checkpoint

- Deployment, ReplicaSet ও Pod কীভাবে সম্পর্কিত?
- Pod delete করার পর replacement কে তৈরি করেছে?
- Scale command কোন state পরিবর্তন করে?
- Image update-এর পর নতুন ReplicaSet কেন তৈরি হয়?
- Rollback কোন state ফিরিয়ে আনে, আর কী ফিরিয়ে আনে না?
- `maxSurge: 1` ও `maxUnavailable: 0` rollout-এ কী বোঝায়?
