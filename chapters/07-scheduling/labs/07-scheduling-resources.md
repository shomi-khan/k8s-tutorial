# Lab 07: Requests, Limits ও Node Placement

[← Chapter 07](../README.md)

## ByteBistro-র incident

Lunch rush-এ নতুন order worker replica তৈরি হয়েছে, কিন্তু একটি Pod Pending। আমরা প্রথমে একটি valid worker চালাব, তারপর ভুল Node selector দিয়ে একই failure পুনরায় তৈরি করব। Scheduler Events থেকে কারণ বের করে configuration ঠিক করব।

এই lab-এ Minikube Node-এ label, Deployment-এ resource requests/limits ও nodeSelector ব্যবহার করব।

> **Safety:** Lab resource থাকবে `scheduling-lab` namespace-এ। Minikube Node-এ `workload=general` label যোগ হবে, cleanup-এ সেটি remove করা হবে। অন্য কোনো Node label পরিবর্তন কোরো না।

## 1. Context ও Node name

```bash
kubectl config current-context
kubectl get nodes
```

Context `minikube` না হলে:

```bash
kubectl config use-context minikube
```

Node name বের করো:

```bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
echo "$NODE"
```

## 2. Node-এ lab label যোগ করো

```bash
kubectl label node "$NODE" workload=general --overwrite
kubectl get nodes --show-labels
```

## 3. Deployment schedule করো

`placement.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: scheduling-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: menu-worker
  namespace: scheduling-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: menu-worker
  template:
    metadata:
      labels:
        app: menu-worker
    spec:
      nodeSelector:
        workload: general
      containers:
        - name: worker
          image: busybox:1.36.1
          command: ["sh", "-c", "while true; do sleep 3600; done"]
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 300m
              memory: 128Mi
```

Apply করো:

```bash
kubectl apply -f placement.yaml
kubectl rollout status deployment/menu-worker -n scheduling-lab
kubectl get pods -n scheduling-lab -o wide
kubectl describe node "$NODE"
```

Pod কোন Node-এ schedule হয়েছে এবং Node-এর Allocated resources অংশে requests কীভাবে যোগ হয়েছে দেখো।

## 4. ভুল selector দিয়ে Pending তৈরি করো

একটি standalone Pod manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: impossible-placement
  namespace: scheduling-lab
spec:
  nodeSelector:
    workload: gpu-only
  containers:
    - name: pause
      image: busybox:1.36.1
      command: ["sh", "-c", "sleep 3600"]
```

Apply ও inspect:

```bash
kubectl apply -f impossible-placement.yaml
kubectl get pod impossible-placement -n scheduling-lab -w
```

Watch শেষ করতে Ctrl+C:

```bash
kubectl describe pod impossible-placement -n scheduling-lab
kubectl get events -n scheduling-lab --sort-by=.metadata.creationTimestamp
```

Scheduler কেন Pod place করতে পারছে না, Events-এ খুঁজে বের করো।

## 5. Selector ঠিক করো

```bash
kubectl label node "$NODE" workload=gpu-only --overwrite
kubectl get pod impossible-placement -n scheduling-lab -w
```

Pod schedule হলে watch বন্ধ করো। এরপর label-এর মান আবার general করো:

```bash
kubectl label node "$NODE" workload=general --overwrite
```

## 6. Resource request ও actual usage

```bash
kubectl get pods -n scheduling-lab
kubectl describe node "$NODE"
```

ঐচ্ছিকভাবে metrics-server enable থাকলে:

```bash
kubectl top nodes
kubectl top pods -n scheduling-lab
```

Request হলো scheduling-এর input; এটি actual CPU usage বা guaranteed dedicated core নয়। Limit হলো runtime enforcement boundary।

## 7. Cleanup

```bash
kubectl delete namespace scheduling-lab
kubectl label node "$NODE" workload-
```

শেষ command label remove করে। অন্য কোনো label পরিবর্তন করবে না।

## Checkpoint

1. ভুল nodeSelector দিলে Pod কেন Pending হয়?
2. Scheduler Events-এ কীভাবে কারণ খুঁজলে?
3. Request ও limit-এর কাজ কীভাবে আলাদা?
4. Single-node Minikube-এ Node affinity/anti-affinity experiment-এর সীমাবদ্ধতা কী?
