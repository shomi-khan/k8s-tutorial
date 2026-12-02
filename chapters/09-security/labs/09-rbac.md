# Lab 09: Role, RoleBinding ও ServiceAccount

[← Chapter 09](../README.md)

এই lab-এ namespace-scoped QA reader identity তৈরি করব। Role-এর permission কী allow করে এবং কী allow করে না, তা `kubectl auth can-i` দিয়ে যাচাই করব। এরপর ServiceAccount-কে শুধু Pod list permission দেব।

> **Safety:** সব namespaced resource `rbac-lab` namespace-এ। ClusterRoleBinding তৈরি করা হবে না। Lab user identity হলো Kubernetes authorization check-এর test subject; এটি বাস্তব login credential তৈরি করে না।

## 1. Context যাচাই ও namespace তৈরি

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace rbac-lab
```

Context `minikube` না হলে আগে `kubectl config use-context minikube` করো।

Namespace `rbac-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। কয়েকটি resource type-এর তালিকা দেখে Namespace সম্পূর্ণ খালি বা নিরাপদ ধরে নিও না।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

```bash
kubectl delete namespace rbac-lab
kubectl wait --for=delete namespace/rbac-lab --timeout=60s
```

Namespace না থাকলে তৈরি করো:

```bash
kubectl create namespace rbac-lab --dry-run=client -o yaml | kubectl apply -f -
```

তারপর পরের ধাপে যাও।

## 2. Role ও RoleBinding তৈরি

`qa-reader.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: qa-reader
  namespace: rbac-lab
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods", "services"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: qa-reader-binding
  namespace: rbac-lab
subjects:
  - kind: User
    name: qa-engineer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: qa-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f qa-reader.yaml
kubectl describe role qa-reader -n rbac-lab
kubectl describe rolebinding qa-reader-binding -n rbac-lab
```

## 3. Permission পরীক্ষা

```bash
kubectl auth can-i list pods -n rbac-lab --as=qa-engineer
kubectl auth can-i get deployments.apps -n rbac-lab --as=qa-engineer
kubectl auth can-i delete pods -n rbac-lab --as=qa-engineer
kubectl auth can-i get secrets -n rbac-lab --as=qa-engineer
kubectl auth can-i list pods -n default --as=qa-engineer
```

প্রথম দুইটি yes হওয়া উচিত। Delete, Secret read এবং অন্য Namespace-এর Pod list no হবে। `qa-engineer` এখানে RoleBinding-এর subject identity; এটি real login user নয়। `--as` impersonation ব্যবহার করে API Server-কে ওই identity হিসেবে authorization পরীক্ষা করতে বলা হচ্ছে। এর জন্য current identity-এর impersonate permission থাকতে হবে; Minikube-এর admin context-এ সাধারণত এটি থাকে।

## 4. ServiceAccount ও সীমিত permission

`app-identity.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-reader
  namespace: rbac-lab
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: rbac-lab
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: order-reader-binding
  namespace: rbac-lab
subjects:
  - kind: ServiceAccount
    name: order-reader
    namespace: rbac-lab
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: v1
kind: Pod
metadata:
  name: identity-check
  namespace: rbac-lab
spec:
  serviceAccountName: order-reader
  containers:
    - name: check
      image: busybox:1.36.1
      command: ["sh", "-c", "sleep 3600"]
```

```bash
kubectl apply -f app-identity.yaml
kubectl wait --for=condition=Ready pod/identity-check -n rbac-lab --timeout=120s
kubectl get pod identity-check -n rbac-lab -o jsonpath='{.spec.serviceAccountName}'
kubectl exec identity-check -n rbac-lab -- sh -c 'if [ -e /var/run/secrets/kubernetes.io/serviceaccount/token ]; then echo "token mounted"; else echo "token not mounted"; fi'
kubectl auth can-i list pods -n rbac-lab --as=system:serviceaccount:rbac-lab:order-reader
kubectl auth can-i get secrets -n rbac-lab --as=system:serviceaccount:rbac-lab:order-reader
```

ServiceAccount identity-এর Pod list permission yes এবং Secret read permission no হওয়া উচিত। এটি impersonation-based RBAC check; বাস্তব Pod থেকে API request পাঠানো নয়। `automountServiceAccountToken: false` Pod-এ token auto-mount বন্ধ করে। তাই RBAC permission থাকলেও token ছাড়া application API request authenticate করতে পারবে না। Workload-এর API access প্রয়োজন হলে supported projected token configure করতে হবে।

## 5. Cleanup

```bash
kubectl delete namespace rbac-lab
kubectl wait --for=delete namespace/rbac-lab --timeout=60s
kubectl get namespace rbac-lab
```

Namespace delete করার আগে নিশ্চিত হও এটি শুধু এই Lab-এর resource ধারণ করছে।

## Checkpoint

1. QA Role কেন Secret read করতে পারে না?
2. RoleBinding অন্য namespace-এর permission দেয় কি?
3. ServiceAccount identity আর human User identity-এর পার্থক্য কী?
4. `can-i` command কোন প্রশ্নের উত্তর দেয়?
