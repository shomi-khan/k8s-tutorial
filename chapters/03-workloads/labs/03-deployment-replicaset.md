# Lab 03: ByteBistro-এর Deployment, scaling ও rollout

এই Lab-এ ByteBistro-এর menu web workload-কে Deployment দিয়ে manage করব। Deployment → ReplicaSet → Pod relationship, self-healing, scaling, rolling update ও rollback পর্যবেক্ষণ করব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই Lab-এর Namespace হলো `workload-lab`; Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর Deployment নয়। Namespace আগে থেকেই থাকলে সেটি যে শুধু এই Lab-এর জন্যই তৈরি হয়েছিল, তা নিশ্চিত না হওয়া পর্যন্ত Lab চালিও না।

[← Chapter 03: Workloads](../README.md)

## 1. Context ও Namespace যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get namespace workload-lab
~~~

Context `minikube` এবং Node `Ready` হওয়া উচিত। অন্য context active থাকলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Output `minikube` না হলে থামো।

যদি `workload-lab` Namespace আগে থেকেই থাকে, থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace workload-lab
kubectl wait --for=delete namespace/workload-lab --timeout=60s
~~~

Namespace না থাকলে পরের ধাপে যাও।

## 2. Deployment তৈরি

~~~bash
cat > bytebistro-deployment.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: workload-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: menu-web
  namespace: workload-lab
  labels:
    app: menu-web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: menu-web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: menu-web
    spec:
      containers:
        - name: web
          image: traefik/whoami:v1.10.3
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
EOF
~~~

Manifest-এ Deployment-এর তিনটি গুরুত্বপূর্ণ বিষয় দেখো:

- `replicas: 3` তিনটি Pod চায়।
- `selector.matchLabels` বলে Deployment কোন Pod manage করবে।
- `template` নতুন Pod তৈরির blueprint।

`maxSurge: 1` rollout-এর সময় desired count-এর বাইরে একটি অতিরিক্ত Pod তৈরি করতে দেয়। `maxUnavailable: 0` rollout চলাকালে available Pod-এর সংখ্যা desired count-এর নিচে নামতে দেয় না। তাই নতুন Pod চালানোর মতো অতিরিক্ত Node capacity থাকা দরকার।

Container-এর CPU request 50m, অর্থাৎ 0.05 core; memory request 64Mi। Request scheduling-এর সময় বিবেচিত হয়। Limit container-এর usage cap করে।

Manifest review করে apply করো:

~~~bash
kubectl apply -f bytebistro-deployment.yaml
kubectl rollout status deployment/menu-web -n workload-lab --timeout=120s
kubectl get deployment,replicaset,pods -n workload-lab -l app=menu-web -o wide
~~~

একটি Deployment, একটি ReplicaSet ও তিনটি Pod দেখতে পাওয়ার কথা। Ready হতে সময় লাগতে পারে। Deployment-এর `READY`, `UP-TO-DATE` ও `AVAILABLE` column দেখো। Desired replica count তিন হলেও capacity বা image issue থাকলে সবগুলো Ready/Available নাও হতে পারে।

## 3. Ownership inspect করো

~~~bash
kubectl describe deployment menu-web -n workload-lab
kubectl get rs -n workload-lab -l app=menu-web
kubectl get pods -n workload-lab -l app=menu-web --show-labels
kubectl get pods -n workload-lab -l app=menu-web -o jsonpath='{range .items[*]}{.metadata.name}{" owner="}{.metadata.ownerReferences[0].name}{" uid="}{.metadata.uid}{"\n"}{end}'
~~~

প্রতিটি Pod কোন ReplicaSet-এর owned এবং Pod নামগুলো কেন একই prefix-এর তা ব্যাখ্যা করার চেষ্টা করো। Owner reference Kubernetes-কে জানায় কোন controller resource-টি manage করছে।

## 4. Self-healing observe করো

প্রথমে বর্তমান Pod-গুলো দেখো:

~~~bash
kubectl get pods -n workload-lab -l app=menu-web
~~~

একটি Pod name নিয়ে delete করো:

~~~bash
kubectl delete pod <pod-name> -n workload-lab
kubectl get pods -n workload-lab -l app=menu-web -w
~~~

Watch শেষ করতে Ctrl+C চাপো। নতুন Pod আসবে, তার UID ও নাম পুরোনো Pod-এর থেকে আলাদা হবে। ReplicaSet desired count পূরণের চেষ্টা করছে। পুরোনো Pod-এর container restart হয়নি; নতুন Pod object তৈরি হয়েছে।

## 5. Scale up ও down

~~~bash
kubectl scale deployment/menu-web --replicas=5 -n workload-lab
kubectl get deployment -n workload-lab -w
~~~

Deployment-এর `READY` column-এ `5/5` দেখলে Ctrl+C চাপো। এরপর scale down করো:

~~~bash
kubectl scale deployment/menu-web --replicas=2 -n workload-lab
kubectl get deployment -n workload-lab -w
~~~

Deployment-এর `READY` column-এ `2/2` দেখলে Ctrl+C চাপো। এরপর Pod ও ReplicaSet inspect করো:

~~~bash
kubectl get deployment,replicaset,pods -n workload-lab -l app=menu-web
~~~

প্রতিটি ধাপে অনুমান করো কত Pod তৈরি বা terminate হবে। Scale command Deployment-এর desired replica count পরিবর্তন করে। Controller-এর কাজ সম্পূর্ণ হতে কিছু সময় লাগে। এটি Node বা VM-এর সংখ্যা বাড়ায় না।

## 6. Rolling update

এখন ByteBistro নতুন whoami server version release করবে:

~~~bash
kubectl set image deployment/menu-web web=traefik/whoami:v1.11.0 -n workload-lab
kubectl rollout status deployment/menu-web -n workload-lab --timeout=120s
kubectl get deployment,replicaset,pods -n workload-lab -l app=menu-web
kubectl rollout history deployment/menu-web -n workload-lab
~~~

Observe করো:

- নতুন ReplicaSet তৈরি হয়েছে কি?
- পুরোনো ও নতুন ReplicaSet কিছু সময় একসঙ্গে ছিল কি?
- নতুন Pod Available হওয়ার আগে rollout কেন এগোতে নাও পারে?
- এই Lab-এ readiness probe না থাকার সীমাবদ্ধতা কী?

এই Deployment-এ তিনটি replica চাওয়া হলেও তুমি আগের ধাপে scale down করে দুইটি করেছ। তাই rollout-এর সময় desired replica count দুই। নতুন ReplicaSet-এর Pod চালানোর মতো capacity না থাকলে `maxSurge: 1` থাকার পরও rollout আটকে যেতে পারে।

Rolling update মানেই zero downtime guarantee নয়। Readiness probe, application compatibility, capacity ও dependency গুরুত্বপূর্ণ।

## 7. Rollback

এই Lab-এ `traefik/whoami:v1.11.0` image valid, তাই rollout সফল হওয়ার পর আমরা ইচ্ছাকৃতভাবে আগের revision-এ ফিরে যাওয়ার সিদ্ধান্ত simulate করব। বাস্তবে নতুন version failure করলে একই rollback command ব্যবহার করা যায়। Image pull failure ও rollout stuck হওয়ার diagnosis Chapter 11-এ শিখব।

আগের Deployment revision-এ ফিরে যাও:

~~~bash
kubectl rollout undo deployment/menu-web -n workload-lab
kubectl rollout status deployment/menu-web -n workload-lab --timeout=120s
kubectl rollout history deployment/menu-web -n workload-lab
kubectl get deployment,replicaset,pods -n workload-lab -l app=menu-web
kubectl get deployment menu-web -n workload-lab -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
~~~

শেষ command-এ আগের image version `traefik/whoami:v1.10.3` দেখা উচিত। Rollback Deployment-এর আগের Pod template revision ফিরিয়ে আনে। এটি application data, database migration বা external side effect reverse করে না।

## 8. Event investigation

~~~bash
kubectl describe deployment menu-web -n workload-lab
kubectl get events -n workload-lab --sort-by=.metadata.creationTimestamp
~~~

কোনো Pod Pending বা NotReady হলে তার describe output-এর Events অংশ দেখো। Cluster resource কম হলে rollout আটকে যেতে পারে। Error message না পড়ে শুধু command আবার চালিয়ে যেও না।

## 9. Cleanup

~~~bash
kubectl delete namespace workload-lab
kubectl wait --for=delete namespace/workload-lab --timeout=60s
kubectl get namespace workload-lab
~~~

Namespace delete request দেওয়ার পর Kubernetes cleanup শেষ করতে কিছু সময় নিতে পারে। তাই `kubectl wait` Namespace object পুরোপুরি মুছে যাওয়া পর্যন্ত অপেক্ষা করে। শেষের `kubectl get`-এ `NotFound` দেখালে cleanup সম্পন্ন হয়েছে। Wait timeout হলে Namespace-এর status ও Events inspect করো; বারবার delete command চালানোর আগে cleanup কেন আটকে আছে তা খুঁজে বের করো।

Namespace delete হলে এর Deployment, ReplicaSet ও Pod-সহ namespaced resources মুছে যাবে। নিশ্চিত হও Namespace-টি শুধু এই Lab-এর জন্য ব্যবহার করেছ।

## Checkpoint

- Deployment, ReplicaSet ও Pod কীভাবে সম্পর্কিত?
- Pod delete করার পর replacement কে তৈরি করেছে?
- Scale command কোন state পরিবর্তন করে?
- Image update-এর পর নতুন ReplicaSet কেন তৈরি হয়?
- Rollback কোন state ফিরিয়ে আনে, আর কী ফিরিয়ে আনে না?
- `maxSurge: 1` ও `maxUnavailable: 0` rollout-এ কী বোঝায়?
- Readiness probe ছাড়া rollout-এর কী সীমাবদ্ধতা থাকে?
