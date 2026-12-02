# Lab 12: HPA ও PodDisruptionBudget

[← Chapter 12](../README.md)

এই lab-এ CPU request-সহ Deployment তৈরি করে HPA configure করব। Load generator দিয়ে CPU utilization বাড়িয়ে replica count observe করব। তারপর PDB দিয়ে voluntary eviction policy inspect করব।

> **Safety ও limitation:** এই lab শুধু `production-lab` namespace-এ কাজ করবে। Metrics-server addon cluster-level change, lab শেষে disable করবে কেবল যদি এটি আগে disabled ছিল। Single-node Minikube-এ multi-Node failure-domain resilience পরীক্ষা করা যাবে না।

## 1. Context ও metrics-server

```bash
kubectl config current-context
kubectl get nodes
minikube addons list | grep metrics-server
```

Context `minikube` না হলে:

```bash
kubectl config use-context minikube
```

Metrics-server আগে enabled না থাকলে enable করো:

```bash
minikube addons enable metrics-server
kubectl rollout status deployment/metrics-server -n kube-system --timeout=180s
kubectl top nodes
```

আগে থেকেই enabled থাকলে lab শেষে disable কোরো না।

## 2. Deployment তৈরি

```bash
kubectl create namespace production-lab
```

`menu-api.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: menu-api
  namespace: production-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: menu-api
  template:
    metadata:
      labels:
        app: menu-api
    spec:
      containers:
        - name: app
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
```

Apply করো:

```bash
kubectl apply -f menu-api.yaml
kubectl rollout status deployment/menu-api -n production-lab
kubectl top pods -n production-lab
```

Metrics আসতে কিছু সময় লাগতে পারে।

## 3. HPA তৈরি

```bash
kubectl autoscale deployment menu-api -n production-lab \
  --cpu-percent=50 --min=2 --max=6

kubectl get hpa -n production-lab
kubectl describe hpa menu-api -n production-lab
```

HPA CPU utilization target 50%। Utilization container CPU request-এর তুলনায় হিসাব হয়। Metrics না এলে HPA condition ও metrics-server inspect করো।

## 4. Load তৈরি

একটি temporary load generator Pod চালাও:

```bash
kubectl run load-generator -n production-lab \
  --image=busybox:1.36.1 --restart=Never \
  --command -- sh -c 'while true; do wget -q -O- http://menu-api >/dev/null; done'
```

Service তৈরি করো:

```bash
kubectl expose deployment menu-api --name=menu-api --port=80 -n production-lab
```

Service আগে তৈরি করা হয়নি, তাই load-generator-কে delete করে পুনরায় তৈরি করো, যাতে request loop start হওয়ার সময় DNS resolution হয়:

```bash
kubectl delete pod load-generator -n production-lab
kubectl run load-generator -n production-lab \
  --image=busybox:1.36.1 --restart=Never \
  --command -- sh -c 'while true; do wget -q -O- http://menu-api >/dev/null; done'
```

HPA observe করো:

```bash
kubectl get hpa,pods -n production-lab -w
```

Scale-up হতে সময় লাগতে পারে এবং Minikube resource সীমিত হলে সর্বোচ্চ replica-তে পৌঁছাবে না। Watch শেষ করতে Ctrl+C। Load generator বন্ধ করো:

```bash
kubectl delete pod load-generator -n production-lab
```

HPA scale-down-এর জন্য stabilization window ও cooldown-এর কারণে কিছু সময় লাগবে।

## 5. PDB তৈরি

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: menu-api
  namespace: production-lab
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: menu-api
```

```bash
kubectl apply -f pdb.yaml
kubectl get pdb -n production-lab
kubectl describe pdb menu-api -n production-lab
```

PDB voluntary disruption/eviction-এ প্রযোজ্য। এটি involuntary Node failure আটকায় না। Single-node Minikube-এ Node drain করলে replacement schedule করার মতো Node নাও থাকতে পারে।

## 6. Observe ও cleanup

```bash
kubectl get deployment,hpa,pdb,pods -n production-lab
kubectl delete namespace production-lab
```

Metrics-server lab-এর আগে disabled থাকলে এখন disable করতে পারো:

```bash
minikube addons disable metrics-server
```

আগে enabled ছিল এমন cluster-এ এটি চালাবে না।

## Checkpoint

1. HPA replica count কীভাবে adjust করে?
2. CPU request না থাকলে utilization-based HPA কেন সমস্যায় পড়বে?
3. HPA কি নতুন Node তৈরি করে?
4. PDB voluntary eviction-এ কীভাবে সাহায্য করে?
5. Single-node cluster-এ PDB ও zone redundancy শেখার সীমাবদ্ধতা কী?
