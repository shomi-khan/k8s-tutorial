# Lab 07: Requests, Limits ও Node Placement

[← Chapter 07](../README.md)

## ByteBistro-র incident

Lunch rush-এ order worker-এর নতুন replica তৈরি হয়েছে, কিন্তু একটি Pod `Pending` অবস্থায় আছে। প্রথমে সঠিক configuration দিয়ে worker চালাব। এরপর ভুল Node selector দিয়ে ইচ্ছাকৃতভাবে একই সমস্যা তৈরি করব, Scheduler-এর Events থেকে কারণ খুঁজে বের করব এবং configuration ঠিক করব।

এই Lab-এ Minikube Node-এ একটি আলাদা label যোগ করব। Deployment-এ resource request, limit এবং `nodeSelector` ব্যবহার করে Pod placement পরীক্ষা করব।

> **Safety:** Lab resource থাকবে `scheduling-lab` Namespace-এ। Node-এ শুধু এই Lab-এর জন্য `bytebistro_scheduling` label যোগ হবে এবং cleanup-এ সেটি remove করা হবে। এই label আগে থেকে থাকলে Lab শুরু কোরো না। অন্য কোনো Node label পরিবর্তন কোরো না। Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর resource নয়।

## 1. Context ও Namespace যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get namespace scheduling-lab
~~~

Context `minikube` না হলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Output `minikube` না হলে থামো। Node-এর STATUS `Ready` না হলে Lab শুরু কোরো না।

Namespace `scheduling-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace scheduling-lab
kubectl wait --for=delete namespace/scheduling-lab --timeout=60s
~~~

Namespace না থাকলে পরের ধাপে যাও।

## 2. Node name ও label যাচাই

~~~bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
echo "$NODE"
kubectl get node "$NODE" --show-labels
~~~

Node-এ এই Lab-এর জন্য নির্ধারিত label আগে থেকেই আছে কি না পরীক্ষা করো:

~~~bash
EXISTING_LABEL=$(kubectl get node "$NODE" -o jsonpath='{.metadata.labels.bytebistro_scheduling}')
echo "$EXISTING_LABEL"
~~~

যদি `EXISTING_LABEL`-এ কোনো value থাকে, থামো। Label-টি অন্য কোনো কাজের জন্য ব্যবহৃত হতে পারে। তাই যাচাই না করে overwrite বা delete কোরো না। যদি নিশ্চিত হও এটি আগের interrupted Lab run-এর leftover label, তাহলে শুধু এই Lab-এর label remove করো:

~~~bash
kubectl label node "$NODE" bytebistro_scheduling-
~~~

তারপর label check আবার চালাও।

## 3. Node-এ lab label যোগ করো

~~~bash
kubectl label node "$NODE" bytebistro_scheduling=general
kubectl get nodes --show-labels
~~~

এই label শুধু Lab-এর Node placement experiment-এ ব্যবহার হবে। অন্য কোনো কাজে এটি ব্যবহার কোরো না।

## 4. Deployment schedule করো

`placement.yaml`:

~~~yaml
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
        bytebistro_scheduling: general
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
~~~

Apply করো:

~~~bash
kubectl apply -f placement.yaml
kubectl rollout status deployment/menu-worker -n scheduling-lab --timeout=120s
kubectl get pods -n scheduling-lab -o wide
kubectl describe node "$NODE"
~~~

Pod দুটি কোন Node-এ schedule হয়েছে, তা `NODE` column-এ দেখো। `describe node` output-এর `Allocated resources` অংশে request-গুলো কীভাবে যোগ হয়েছে, সেটিও দেখো। দুইটি Pod-এর মোট CPU request `200m` এবং memory request `128Mi`।

## 5. ভুল selector দিয়ে Pending তৈরি করো

একটি standalone Pod manifest:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: impossible-placement
  namespace: scheduling-lab
spec:
  nodeSelector:
    bytebistro_scheduling: gpu-only
  containers:
    - name: pause
      image: busybox:1.36.1
      command: ["sh", "-c", "sleep 3600"]
~~~

Apply ও inspect:

~~~bash
kubectl apply -f impossible-placement.yaml
kubectl get pod impossible-placement -n scheduling-lab -w
~~~

Pod Pending অবস্থায় থাকলে watch শেষ করতে Ctrl+C চাপো:

~~~bash
kubectl describe pod impossible-placement -n scheduling-lab
kubectl get events -n scheduling-lab --sort-by=.metadata.creationTimestamp
~~~

Scheduler Events-এ এমন message দেখতে পাবে যে `bytebistro_scheduling=gpu-only` শর্ত পূরণ করে এমন কোনো Node নেই। তাই Pod schedule করা যাচ্ছে না।

## 6. Selector-এর শর্ত পূরণ করো

~~~bash
kubectl label node "$NODE" bytebistro_scheduling=gpu-only --overwrite
kubectl get pod impossible-placement -n scheduling-lab -w
~~~

Pod schedule হলে watch বন্ধ করো। এবার Node label আবার general করো:

~~~bash
kubectl label node "$NODE" bytebistro_scheduling=general --overwrite
~~~

খেয়াল করো, Node-এর label বদলানোর পরও আগে থেকে চলমান Deployment Pod-গুলো সরানো হয়নি। কারণ `nodeSelector` Pod schedule করার সময় পরীক্ষা করা হয়। পরে Node-এর label বদলালে চলমান Pod স্বয়ংক্রিয়ভাবে অন্য Node-এ সরে যায় না।

## 7. Resource request-এর কারণে Pending তৈরি করো

এবার এমন একটি Pod তৈরি করব, যার CPU request Minikube Node-এর Allocatable capacity-এর চেয়ে অনেক বেশি। এটি ইচ্ছাকৃত failure experiment। নিচের manifest-টি `cpu-hungry.yaml` নামে save করো:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-hungry
  namespace: scheduling-lab
spec:
  nodeSelector:
    bytebistro_scheduling: general
  containers:
    - name: probe
      image: busybox:1.36.1
      command: ["sh", "-c", "sleep 3600"]
      resources:
        requests:
          cpu: "100"
          memory: 32Mi
~~~

`cpu: "100"` মানে 100টি CPU core request করা হয়েছে। একটি সাধারণ Minikube Node-এর Allocatable CPU এর চেয়ে অনেক কম, তাই এই Pod schedule হওয়ার কথা নয়।

Apply ও inspect করো:

~~~bash
kubectl apply -f cpu-hungry.yaml
kubectl get pod cpu-hungry -n scheduling-lab -w
~~~

Pod Pending হলে Ctrl+C চাপো, তারপর:

~~~bash
kubectl describe pod cpu-hungry -n scheduling-lab
kubectl get events -n scheduling-lab --sort-by=.metadata.creationTimestamp
kubectl delete pod cpu-hungry -n scheduling-lab
~~~

Events-এ `Insufficient cpu` message খুঁজে দেখো। এটি বোঝায়, Scheduler placement-এর সময় actual CPU usage নয়, Pod-এর declared request এবং Node-এর Allocatable capacity বিবেচনা করে।

## 8. Resource request ও actual usage

~~~bash
kubectl get pods -n scheduling-lab
kubectl describe node "$NODE"
~~~

Node-এর Allocatable ও Allocated resources অংশ তুলনা করো। Request Scheduler-কে Pod placement-এর হিসাব করতে সাহায্য করে। এটি actual CPU usage নয় এবং dedicated CPU core পাওয়ার নিশ্চয়তাও দেয় না। Limit container চলার সময় resource usage-এর সীমা নির্ধারণ করে।

ঐচ্ছিকভাবে metrics-server enable থাকলে:

~~~bash
kubectl top nodes
kubectl top pods -n scheduling-lab
~~~

## 9. Cleanup

প্রথমে Lab-এর resource delete করো:

~~~bash
kubectl delete namespace scheduling-lab
kubectl wait --for=delete namespace/scheduling-lab --timeout=60s
~~~

এরপর Node থেকে শুধু এই Lab-এর label-টি সরিয়ে ফেলো। অন্য terminal থেকে cleanup করলে Node-এর নাম আবার বের করে নাও:

~~~bash
NODE=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl label node "$NODE" bytebistro_scheduling-
~~~

শেষে যাচাই করো:

~~~bash
kubectl get node "$NODE" --show-labels
kubectl get namespace scheduling-lab
~~~

## Checkpoint

1. ভুল nodeSelector দিলে Pod কেন Pending হয়?
2. Scheduler Events-এ কীভাবে কারণ খুঁজলে?
3. Request ও limit-এর কাজ কীভাবে আলাদা?
4. Node label বদলানোর পর আগে থেকে চলমান Pod কেন evict হয়নি?
5. Single-node Minikube-এ Node affinity/anti-affinity experiment-এর সীমাবদ্ধতা কী?
