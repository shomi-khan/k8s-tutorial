# Lab 02: Pod-এর network, lifecycle ও identity

এই lab-এ ByteBistro namespace-এ একটি standalone Pod তৈরি করে metadata, shared network namespace, container restart এবং Pod identity পর্যবেক্ষণ করব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। Active context যাচাই না করে command চালিও না। Cleanup শুধু এই lab-এর `pod-explorer` Pod ও `pod-lab` namespace মুছবে।

[← Chapter 02: Pods](../README.md)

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

## 2. Pod manifest

```bash
cat > pod-explorer.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: pod-lab
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-explorer
  namespace: pod-lab
  labels:
    lab: pod-explorer
spec:
  restartPolicy: Always
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: 100m
          memory: 64Mi
        limits:
          cpu: 250m
          memory: 128Mi
    - name: helper
      image: curlimages/curl:8.10.1
      command: ["sh", "-c", "exec sleep 3600"]
      resources:
        requests:
          cpu: 50m
          memory: 32Mi
        limits:
          cpu: 100m
          memory: 64Mi
EOF
kubectl apply -f pod-explorer.yaml
kubectl wait --for=condition=Ready pod/pod-explorer -n pod-lab --timeout=120s
kubectl get pod pod-explorer -n pod-lab -o wide
kubectl describe pod pod-explorer -n pod-lab
```

Pod status, IP, Node, image, resource ও events পর্যবেক্ষণ করো।

## 3. Metadata, spec, status

```bash
kubectl get pod pod-explorer -n pod-lab -o yaml
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.labels}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.spec.containers[*].name}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.phase}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}{"\n"}'
```

Output থেকে metadata, desired spec এবং observed status identify করো।

## 4. Shared localhost পরীক্ষা

```bash
kubectl exec pod-explorer -n pod-lab -c helper -- curl -sS http://127.0.0.1/
```

NGINX welcome HTML পাওয়া উচিত। Helper-এর localhost application container-এর localhost, কারণ Pod container একই network namespace share করে।

## 5. Pod IP দেখো

```bash
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.podIP}{"\n"}'
```

IP নোট করো। Pod recreate হলে IP বদলাতে পারে, তবে বদলানো নিশ্চিত নয়।

## 6. Container restart observe করো

Helper container-এর main process বন্ধ করব। Manifest-এ `exec sleep 3600` ব্যবহার করেছি, তাই `sleep` process-টিই container-এর PID 1। সেটিকে terminate করলে container exit করবে। Pod-এর `restartPolicy: Always` থাকায় kubelet একই Pod-এর মধ্যে helper container আবার চালু করার চেষ্টা করবে।

```bash
kubectl exec pod-explorer -n pod-lab -c helper -- sh -c 'kill -KILL 1' || true
sleep 2
kubectl get pod pod-explorer -n pod-lab
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.containerStatuses[*].name}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.containerStatuses[*].restartCount}{"\n"}'
kubectl describe pod pod-explorer -n pod-lab
```

Restart হতে কয়েক সেকেন্ড লাগতে পারে। `restartCount` আগের চেয়ে বেড়েছে কি না দেখো। Container restart হলেও Pod object একই থাকে, তাই Pod UID বদলানোর কথা নয়।

## 7. Pod identity তুলনা

```bash
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}'
kubectl delete pod pod-explorer -n pod-lab --wait=true
kubectl apply -f pod-explorer.yaml
kubectl wait --for=condition=Ready pod/pod-explorer -n pod-lab --timeout=120s
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}'
```

নতুন UID হবে। IP একই বা ভিন্ন হতে পারে; IP পরিবর্তন guaranteed নয়। UID পরিবর্তন নতুন Pod object হওয়ার evidence।

## 8. Cleanup

```bash
kubectl delete namespace pod-lab
kubectl get namespace pod-lab
```

Namespace delete হলে lab-এর Pod-সহ এর namespaced resources মুছে যাবে।

## Checkpoint

- Pod-এর দুই container localhost share করে কেন?
- Container restart হলে UID কি বদলায়?
- Pod delete/recreate করলে UID কেন বদলায়?
- Running মানেই readiness নিশ্চিত কি?
- Production-এ standalone Pod-এর বদলে Deployment কেন ব্যবহার করা হয়?
