# Lab 12: HPA ও PodDisruptionBudget

[← Chapter 12](../README.md)

এই Lab-এ CPU request দেওয়া একটি Deployment তৈরি করব এবং সেটির জন্য HPA configure করব। Load generator চালিয়ে CPU utilization বাড়াব, তারপর replica count কীভাবে বদলায় তা দেখব। সবশেষে PDB-এর voluntary eviction policy পরীক্ষা করব।

> **Safety ও limitation:** এই lab শুধু `production-lab` namespace-এ কাজ করবে। Metrics-server addon cluster-level change, lab শেষে disable করবে কেবল যদি এটি আগে disabled ছিল। Single-node Minikube-এ multi-Node failure-domain resilience পরীক্ষা করা যাবে না।

## 1. Context ও metrics-server

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace production-lab
minikube addons list | grep metrics-server
```

Current context `minikube` না হলে:

```bash
kubectl config use-context minikube
kubectl config current-context
```

Output `minikube` না হলে থামো। Node-এর status `Ready` না হলে Lab শুরু কোরো না।

Metrics-server আগে থেকেই enabled কি না, তা নোট করে রাখো। আগে enabled থাকলে Lab শেষে এটি disable করবে না। Namespace `production-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। কয়েকটি resource type-এর তালিকা দেখে Namespace সম্পূর্ণ খালি বা নিরাপদ ধরে নিও না।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

```bash
kubectl delete namespace production-lab
kubectl wait --for=delete namespace/production-lab --timeout=60s
kubectl get namespace production-lab
```

Namespace না থাকলে বা নিরাপদে পরিষ্কার থাকলে পরের ধাপে যাও।

Metrics-server আগে enabled না থাকলে enable করো:

```bash
minikube addons enable metrics-server
kubectl rollout status deployment/metrics-server -n kube-system --timeout=180s
kubectl top nodes
```

Metrics API সঙ্গে সঙ্গে ready নাও হতে পারে। কিছুক্ষণ অপেক্ষা করে `kubectl top nodes` আবার চালাও।

আগে থেকেই enabled থাকলে lab শেষে disable কোরো না।

## 2. Deployment তৈরি

```bash
kubectl create namespace production-lab --dry-run=client -o yaml | kubectl apply -f -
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

এই Lab-এ `registry.k8s.io/hpa-example` image ব্যবহার করছি। এটি HPA demonstration-এর জন্য তৈরি এবং request এলে CPU load তৈরি করে। `traefik/whoami` request-এর তথ্য দেখানোর জন্য ভালো, কিন্তু নিজে থেকে যথেষ্ট CPU load তৈরি করে না। তাই HPA scaling পরীক্ষা করতে আলাদা test image ব্যবহার করছি। এটি ByteBistro-র application image নয়।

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

HPA-এর CPU utilization target 50%। অর্থাৎ container-এর actual CPU usage তার CPU request-এর তুলনায় গড়ে 50% রাখার চেষ্টা করবে। Metrics না এলে HPA-এর Conditions এবং metrics-server-এর status পরীক্ষা করো।

## 4. Load তৈরি

প্রথমে Deployment-এর সামনে Service তৈরি করো:

```bash
kubectl expose deployment menu-api --name=menu-api --port=80 -n production-lab
kubectl get service menu-api -n production-lab
```

এবার একটি temporary load generator Pod চালাও:

```bash
kubectl run load-generator -n production-lab \
  --image=busybox:1.36.1 --restart=Never \
  --command -- sh -c 'while true; do wget -q -O- http://menu-api >/dev/null; sleep 0.01; done'
kubectl wait --for=condition=Ready pod/load-generator -n production-lab --timeout=90s
```


HPA কীভাবে replica count বদলায়, তা পর্যবেক্ষণ করো:

```bash
kubectl get hpa,pods -n production-lab -w
```

Scale-up শুরু হতে কিছুটা সময় লাগতে পারে। Minikube-এর CPU বা memory সীমিত হলে HPA সর্বোচ্চ replica count-এ পৌঁছাতে নাও পারে। পর্যবেক্ষণ শেষ হলে Ctrl+C চাপো। এরপর load generator বন্ধ করো:

```bash
kubectl delete pod load-generator -n production-lab
```

Load বন্ধ করার পরও HPA সঙ্গে সঙ্গে replica কমাবে না। Scale-down stabilization window-এর কারণে কিছু সময় অপেক্ষা করতে হতে পারে।

## 5. PDB তৈরি

নিচের manifest-টি `pdb.yaml` নামে save করো:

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
kubectl get pdb menu-api -n production-lab -o yaml
```

PDB-এর status-এ `currentHealthy`, `desiredHealthy` এবং `disruptionsAllowed` field দেখো। যদি দুটি Pod healthy থাকে এবং `minAvailable: 1` হয়, তাহলে সাধারণত একটি Pod voluntary eviction-এর জন্য অনুমোদিত হতে পারে।

PDB Eviction API ব্যবহার করে করা voluntary disruption-এর সময় বিবেচিত হয়। যেমন `kubectl drain` চালালে PDB-এর শর্ত পরীক্ষা করা হয়। সরাসরি `kubectl delete pod` PDB দ্বারা সাধারণত আটকায় না, এবং Deployment rolling update PDB নয়, নিজস্ব rollout strategy দিয়ে নিয়ন্ত্রিত হয়। PDB involuntary Node failure আটকায় না। Single-node Minikube-এ Node drain করলে replacement schedule করার মতো Node নাও থাকতে পারে, তাই এখানে drain experiment চালাব না.


## 6. Observe ও cleanup

```bash
kubectl get deployment,hpa,pdb,pods -n production-lab
kubectl delete namespace production-lab
kubectl wait --for=delete namespace/production-lab --timeout=60s
kubectl get namespace production-lab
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
