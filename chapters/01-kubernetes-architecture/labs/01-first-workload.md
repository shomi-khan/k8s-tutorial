# Lab 01: ByteBistro-এর প্রথম Kubernetes workload

## ByteBistro-র সমস্যা

Developer-এর laptop-এ menu web container চলছে, কিন্তু team-এর অন্য engineer-রা একইভাবে environment তৈরি করতে পারছে না। হাতে-কলমে একটি repeatable Kubernetes workload তৈরি করে দেখি, manifest থেকে running Pod পর্যন্ত কী ঘটে।

এই lab-এ Minikube cluster-এ Namespace ও NGINX Pod তৈরি করব। এরপর Pod status, Events ও HTTP response inspect করব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। Apply/delete করার আগে active context যাচাই করো।

[← Chapter 01](../README.md)

## 1. Context ও cluster যাচাই

```bash
minikube status -p minikube
kubectl config current-context
kubectl get nodes
```

Context `minikube` এবং Node `Ready` হতে হবে। অন্য context active থাকলে:

```bash
kubectl config use-context minikube
kubectl config current-context
```

Output `minikube` না হলে থামো। Cluster চালু না থাকলে Chapter 00-এর setup অনুসরণ করো।

## 2. Manifest তৈরি

```bash
cat > bytebistro-first-pod.yaml <<'EOF'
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
EOF
```

Namespace resource-গুলোকে এক জায়গায় group করে। Pod manifest-এ image, label ও container port declare করা হয়েছে.

`containerPort: 80` application কোন port-এ listen করার কথা তা document করে। এটি নিজে থেকে Pod-কে Internet বা host machine থেকে reachable করে না। Network access Chapter 04-তে শিখব।

## 3. Apply এবং observe

```bash
kubectl apply -f bytebistro-first-pod.yaml
kubectl get namespace bytebistro
kubectl get pods -n bytebistro -o wide
kubectl describe pod menu-web -n bytebistro
```

প্রথমবার image download হতে সময় লাগতে পারে। Pod Ready না হওয়া পর্যন্ত অপেক্ষা করো:

```bash
kubectl wait --for=condition=Ready pod/menu-web -n bytebistro --timeout=120s
kubectl get pod menu-web -n bytebistro -o wide
```

Event দেখো:

```bash
kubectl get events -n bytebistro --sort-by=.metadata.creationTimestamp
```

Pod Pending বা ImagePullBackOff হলে describe output-এর Events অংশ দেখো।

## 4. Application-এ request পাঠাও

একটি terminal-এ port-forward চালাও:

```bash
kubectl port-forward pod/menu-web 8080:80 -n bytebistro
```

অন্য terminal-এ:

```bash
curl -I http://localhost:8080
```

HTTP response পাওয়া উচিত। কাজ শেষে port-forward terminal-এ Ctrl+C চাপো। Port-forward debugging-এর সুবিধা; এটি production exposure পদ্ধতি নয়।

## 5. Resource inspect করো

```bash
kubectl get pod menu-web -n bytebistro -o yaml
kubectl get pod menu-web -n bytebistro -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}{.spec.nodeName}{"\n"}'
kubectl get nodes -o wide
```

Pod-এর UID, IP ও কোন Node-এ schedule হয়েছে তা নোট করো।

## 6. Experiment

1. `containerPort` value 80 থেকে 8080 করলে NGINX কি নিজে 8080-এ listen করবে?
2. `kubectl get pods -n bytebistro` আর `kubectl get pods -A`-এর পার্থক্য কী?
3. `kubectl describe`-এর Events থেকে Pod তৈরি হওয়ার ধাপগুলো খুঁজে দেখো।
4. Pod Ready হওয়ার আগে HTTP request পাঠালে কী হতে পারে?

## 7. Cleanup

```bash
kubectl delete namespace bytebistro
kubectl get namespace bytebistro
```

Namespace-এ আগে থেকেই অন্য resource থাকলে delete করার আগে সেগুলো inspect করো। Namespace delete করলে এর namespaced resource-গুলোও মুছে যাবে।

## Checkpoint

- Namespace কেন ব্যবহার করেছি?
- Pod-এর `containerPort` কি বাইরে থেকে access নিশ্চিত করে?
- Pod-এর Node ও IP কীভাবে inspect করলে?
- `kubectl apply` এবং `kubectl get`-এর কাজ আলাদা কী?
- Pod Ready হওয়ার আগে HTTP request পাঠালে কী হতে পারে?
