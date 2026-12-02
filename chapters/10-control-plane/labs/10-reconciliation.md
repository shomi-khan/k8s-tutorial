# Lab 10: Deployment Reconciliation ও Watch

[← Chapter 10](../README.md)

এই lab-এ Deployment apply করে controller-generated ReplicaSet ও Pod observe করব। একটি Pod delete করে watch করব কীভাবে desired replicas পুনরুদ্ধার হয়।

> **Safety:** সব resource `control-lab` namespace-এ থাকবে। শুধু lab-এর Pod delete করবে।

## 1. Cluster যাচাই

```bash
kubectl config current-context
kubectl get nodes
```

Context `minikube` না হলে `kubectl config use-context minikube` করো।

## 2. Deployment apply

```bash
kubectl create namespace control-lab
kubectl create deployment menu-api --image=nginx:1.27 -n control-lab
kubectl scale deployment/menu-api --replicas=3 -n control-lab
kubectl rollout status deployment/menu-api -n control-lab
kubectl get deployment,replicaset,pods -n control-lab
```

কোন resource user তৈরি করেছে, আর কোনগুলো controller তৈরি করেছে, তা চিহ্নিত করো।

## 3. Owner relationship inspect

```bash
kubectl get deployment menu-api -n control-lab -o yaml
kubectl get rs -n control-lab -o wide
kubectl get pods -n control-lab -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name
```

Deployment ReplicaSet manage করে; ReplicaSet Pod manage করে। Owner reference এই relationship প্রকাশ করে।

## 4. Watch শুরু করো

Terminal A:

```bash
kubectl get pods -n control-lab -w
```

Terminal B-তে একটি Pod delete করো:

```bash
POD=$(kubectl get pods -n control-lab -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD" -n control-lab
```

Terminal A-তে পুরোনো Pod terminating এবং নতুন Pod তৈরি হওয়ার ঘটনা দেখো। Watch শেষ করতে Ctrl+C।

## 5. Controller-এর evidence

```bash
kubectl get deployment,rs,pods -n control-lab
kubectl get events -n control-lab --sort-by=.metadata.creationTimestamp
kubectl describe deployment menu-api -n control-lab
```

Pod delete করার পর ReplicaSet desired count-এর তুলনায় কম Pod observe করেছে এবং replacement তৈরি করেছে।

## 6. API object ও event-এর পার্থক্য

```bash
kubectl get deployment menu-api -n control-lab -o yaml
kubectl get events -n control-lab
```

Deployment object desired replicas প্রকাশ করে। Events হলো ঘটনার diagnostic record; event permanent source of truth নয় এবং retention সীমিত।

## 7. Cleanup

```bash
kubectl delete namespace control-lab
```

## Checkpoint

1. Deployment apply-এর পর ReplicaSet কে তৈরি করে?
2. Pod delete হলে replacement request কে পাঠায়?
3. Watch event আর desired state-এর পার্থক্য কী?
4. Event list-এ পুরোনো সব ঘটনা চিরকাল থাকবে কি?
