# Optional Lab: Kubernetes Architecture-এর ভেতরে উঁকি

এই exercise প্রথম application deploy করার পরের optional deep dive। Chapter 01-এর প্রথম workload lab শেষ না করে এটি শুরু কোরো না। এখানে Minikube-এর default single-node cluster-এর logical component-গুলো inspect করব।

> **Safety:** এটি নিজের local Minikube profile-এ চালাও। কোনো system Pod delete বা modify করবে না।

[← Chapter 01](../README.md)

## 1. Cluster ও Node

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl describe node
```

Node-এর Conditions, Capacity, Allocatable ও Non-terminated Pods অংশ দেখো। Node `Ready` মানে Node Kubernetes-এর কাছে usable; এটি প্রতিটি application healthy, এমন নিশ্চয়তা নয়।

## 2. Control Plane Pod

```bash
kubectl get pods -n kube-system -o wide
```

Minikube-এর default cluster-এ kube-apiserver, etcd, kube-controller-manager ও kube-scheduler-এর Pod দেখতে পারো। CoreDNS ও network plugin cluster add-on, Control Plane-এর core component নয়।

এই setup-এ Control Plane component-গুলো সাধারণত Static Pod হিসেবে চলে। Node-এর filesystem-এ manifest থাকে এবং kubelet সেগুলো চালায়:

```bash
minikube ssh -- sudo ls -1 /etc/kubernetes/manifests
```

Minikube bootstrap configuration ভেদে path বা file list বদলাতে পারে।

## 3. Docker Node বনাম application container

Docker driver-এ Minikube Node host Docker Engine-এ container হিসেবে চলে। Node-এর ভেতরে Kubernetes সাধারণত containerd-এর মতো CRI runtime দিয়ে Pod-এর container চালায়।

```mermaid
flowchart TB
  H[Host Machine] --> D[Docker Engine]
  D --> N[Minikube Node container]
  N --> CR[containerd]
  CR --> P[Pod sandbox]
  P --> C[Application container]
```

তিনটি layer আলাদা করে inspect করো:

```bash
docker ps
minikube ssh -- crictl pods
minikube ssh -- crictl ps
kubectl get pods -A -o wide
```

- `docker ps`: host Docker Engine-এর container।
- `crictl pods`: Node runtime-এর Pod sandbox।
- `crictl ps`: Node runtime-এর container।
- `kubectl get pods`: Kubernetes API object।

CRI sandbox ও Kubernetes Pod API object আলাদা abstraction; নাম বা তালিকা হুবহু এক হবে ধরে নিও না।

## 4. API Server ও Node heartbeat

```bash
kubectl cluster-info
kubectl get --raw='/readyz?verbose'
kubectl get leases -n kube-node-lease
```

API Server readiness check পুরো application বা সব Node healthy থাকার প্রমাণ নয়। Lease resource Node heartbeat-এর সঙ্গে সম্পর্কিত।

## 5. নিজের architecture map আঁকো

Output-এর evidence দিয়ে নিজের diagram আঁকো:
- kubectl কোন component-এর সঙ্গে কথা বলে?
- API Server-এর persistent state কোথায় রাখা হয়?
- Scheduler-এর দায়িত্ব কী?
- kubelet কোন Node-এ কাজ করে?
- Container Runtime-এর সঙ্গে Docker Engine-এর পার্থক্য কী?

এখনো component-গুলোর implementation detail মুখস্থ করার দরকার নেই। Chapter 10-তে API Server, etcd, Controller, reconciliation ও watch গভীরভাবে আলোচনা করা হবে।
