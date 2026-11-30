# Lab 01: Inspect a Kubernetes Cluster

এই lab-এর উদ্দেশ্য নতুন workload deploy করা নয়। উদ্দেশ্য হলো একটি Kubernetes Cluster-এর logical architecture-কে বাস্তব cluster-এর সঙ্গে মিলিয়ে দেখা।

আমরা **Minikube** ব্যবহার করব। Minikube একটি local Kubernetes cluster তৈরি করে; এই lab-এ Docker driver ব্যবহার করব। ফলে cluster-এর Node local machine-এ Docker container হিসেবে চলবে।

> **সতর্কতা:** এই lab নিজের local environment-এ চালাও। এটি কোনো production cluster পরিবর্তন করার জন্য নয়। Lab-এর জন্য আলাদা Minikube profile ব্যবহার করা হবে, যাতে তোমার default `minikube` cluster-এর সঙ্গে conflict না হয়।

[← Chapter 01: Kubernetes Architecture](../README.md)

## 1. প্রয়োজনীয় tool যাচাই

প্রয়োজন:

- Docker Engine/Desktop এবং Docker daemon চালু
- Minikube
- kubectl

Version যাচাই করো:

```bash
docker version
minikube version
kubectl version --client
```

Docker command permission error দিলে আগে Docker setup ঠিক করো। Minikube ও kubectl install করার নির্দেশনা [tutorial home-এর Minikube setup section](../../../README.md#minikube-setup)-এ আছে।

## 2. আলাদা Minikube cluster তৈরি

এই lab-এর cluster-এর নাম হবে `architecture-lab`। Minikube-এ profile name-ই kubectl context name হিসেবে ব্যবহৃত হয়।

```bash
minikube start -p architecture-lab --driver=docker
```

Cluster তৈরি হলে status এবং context যাচাই করো:

```bash
minikube status -p architecture-lab
kubectl config current-context
kubectl config get-contexts
```

Current context `architecture-lab` না হলে এই lab-এর পরবর্তী command চালানোর আগে সঠিক context select করো:

```bash
kubectl config use-context architecture-lab
kubectl cluster-info
```

> **Context safety:** নিচের lab-এর command-গুলো `architecture-lab` profile-এর জন্য। অন্য cluster-এ command চালিও না।

## 3. Cluster ও Node inspect করো

```bash
kubectl get nodes -o wide
```

Minikube-এর default single-node configuration-এ সাধারণত একটি Node দেখতে পাবে। Node-এর নাম Minikube profile অনুযায়ী হতে পারে। নাম অনুমান না করে output থেকে Node name নাও।

Node-এর বিস্তারিত দেখো:

```bash
kubectl describe node
```

## 4. System Pod inspect করো

```bash
kubectl get pods -n kube-system -o wide
```

Minikube-এর default cluster-এ সাধারণত নিচের মতো system Pod দেখতে পারো:

- `kube-apiserver`
- `etcd`
- `kube-controller-manager`
- `kube-scheduler`
- `kube-proxy`
- `coredns`
- CNI/network plugin-এর Pod

প্রথম চারটি Control Plane-এর গুরুত্বপূর্ণ component। CoreDNS ও network plugin cluster add-on; এগুলোকে Control Plane-এর core component ভেবে নিও। Minikube version ও configuration অনুযায়ী অতিরিক্ত Pod-ও থাকতে পারে।

Control Plane component-গুলো আলাদা করে দেখো:

```bash
kubectl get pods -n kube-system -o wide | grep -E 'kube-apiserver|etcd-|kube-controller-manager|kube-scheduler'
```

Minikube-এর single-node cluster-এ Control Plane component এবং Node-level agent একই Minikube node-এর ভিতরে থাকতে পারে। Logical role আলাদা হলেও physical machine/container আলাদা হওয়া বাধ্যতামূলক নয়।

## 5. Minikube Node container-এর ভেতরে runtime inspect করো

Docker driver ব্যবহার করায় Minikube Node Docker container হিসেবে চলে। Node container খুঁজে দেখো:

```bash
docker ps --filter "name=architecture-lab"
```

এবার Minikube-এর SSH command দিয়ে Node-এর container runtime-এ চলা container দেখো:

```bash
minikube -p architecture-lab ssh -- crictl ps
```

এখানে Kubernetes system Pod-এর container-ও দেখতে পারবে। `kubectl get pods` API-level object দেখায়; `crictl ps` node-এর container runtime-এ চলা container দেখায়।

> যদি `crictl` command পাওয়া না যায়, Minikube node image বা runtime tooling-এর version ভিন্ন হতে পারে। সে ক্ষেত্রে আগের `kubectl` ও `docker ps` inspection দিয়েই lab-এর মূল লক্ষ্য পূরণ করা যাবে।

## 6. Node Lease ও API health inspect করো

```bash
kubectl get leases -n kube-node-lease
kubectl get --raw='/readyz?verbose'
```

তোমার Minikube cluster-এ Node-এর নামের সঙ্গে মিল থাকা Lease দেখতে পারো। API readiness output-এ API Server-এর বিভিন্ন health check-এর ফল দেখা যাবে।

## 7. Observation recap

| Command | কী দেখায় |
|---|---|
| `kubectl cluster-info` | API Server endpoint |
| `kubectl get nodes` | Cluster-এর Node object |
| `kubectl get pods -n kube-system` | Kubernetes system ও add-on Pod |
| `etcd` Pod | Persistent cluster state |
| `docker ps` | Docker driver-এ Minikube Node container |
| `minikube -p architecture-lab ssh -- crictl ps` | Node-এর container runtime-এর container |

নিজের ভাষায় একটি ছোট diagram আঁকো: kubectl থেকে API Server, API Server থেকে etcd, Controller/Scheduler, এবং Node-এর kubelet ও runtime পর্যন্ত।

## 8. Checkpoint

1. তোমার Minikube cluster-এ কয়টি Node আছে?
2. Control Plane component-গুলো কোন namespace-এ দেখা যাচ্ছে?
3. Docker-এর কাছে Minikube Node কী হিসেবে দেখা যাচ্ছে?
4. `kubectl get pods` ও `crictl ps` কী আলাদা তথ্য দেখাচ্ছে?
5. Control Plane component-এর নাম `kube-system` namespace-এ দেখা গেলেই কি সব cluster-এ একই deployment topology থাকবে?

## 9. Cleanup

Lab শেষ হলে শুধু এই lab-এর Minikube profile মুছে ফেলো:

```bash
minikube delete -p architecture-lab
```

এটি শুধু `architecture-lab` profile মুছে দেবে। তোমার default `minikube` profile বা অন্য cluster-এ হাত দেবে না।

## Key Takeaways

- Minikube local Kubernetes cluster তৈরি ও পরিচালনা করে।
- Docker driver-এ Minikube Node Docker container হিসেবে চলে।
- kubectl Kubernetes API-এর resource দেখায়; `crictl` node-এর container runtime-এর container দেখায়।
- Control Plane ও Worker Node logical responsibility; ছোট local cluster-এ একই Node-এ দুটির component থাকতে পারে।
