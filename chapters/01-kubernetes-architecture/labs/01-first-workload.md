# Lab 01: ByteBistro-এর প্রথম Kubernetes workload

[← Chapter 01](../README.md)

## ByteBistro-র সমস্যা

Developer-এর laptop-এ menu web container চলছে, কিন্তু team-এর অন্য engineer-রা একইভাবে environment তৈরি করতে পারছে না। হাতে-কলমে একটি repeatable Kubernetes workload তৈরি করে দেখি, manifest থেকে running Pod পর্যন্ত কী ঘটে।

এই lab-এ Minikube cluster-এ আলাদা Namespace ও NGINX Pod তৈরি করব। এরপর Pod status, Events ও HTTP response inspect করব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই lab-এর Namespace হলো `bytebistro-ch01`। Apply করার আগে নিশ্চিত হও এই Namespace-এ আগের কোনো গুরুত্বপূর্ণ resource নেই। Cleanup-এ Namespace delete করলে তার সব namespaced resource-ও মুছে যাবে।

## 1. Context ও cluster যাচাই

~~~bash
minikube status -p minikube
kubectl config current-context
kubectl get nodes
~~~

Minikube cluster চালু থাকতে হবে এবং Node `Ready` হতে হবে। Minikube বা kubectl install না থাকলে repository root-এর [Learning environment](../../../README.md#learning-environment) অংশ অনুসরণ করো। Cluster বন্ধ থাকলে `minikube start --driver=docker` চালাও।

Context `minikube` না হলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Output `minikube` না হলে থামো। Cluster চালু না থাকলে Chapter 00-এর setup অনুসরণ করো।

## 2. Namespace আগে থেকেই আছে কি না দেখো

~~~bash
kubectl get namespace bytebistro-ch01
~~~

যদি Namespace পাওয়া যায়, আগে তার resource inspect করো:

~~~bash
kubectl get all,configmap,secret,pvc,serviceaccount -n bytebistro-ch01
~~~

যদি output-এ অন্য কাজের resource থাকে, Lab চালিও না এবং Namespace delete কোরো না। কেবল তখনই নিচের cleanup command চালাবে, যখন নিশ্চিত হয়েছ Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল এবং এতে অন্য কোনো প্রয়োজনীয় resource নেই:

~~~bash
kubectl delete namespace bytebistro-ch01
kubectl wait --for=delete namespace/bytebistro-ch01 --timeout=60s
~~~

Namespace delete হওয়ার পর পরের ধাপে যাও। Namespace না থাকলেও সরাসরি পরের ধাপে যেতে পারো।

## 3. Manifest তৈরি

~~~bash
cat > bytebistro-first-pod.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: bytebistro-ch01
---
apiVersion: v1
kind: Pod
metadata:
  name: menu-web
  namespace: bytebistro-ch01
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
~~~

Manifest-এ দুটি object আছে। প্রথমটি Namespace তৈরি করে, দ্বিতীয়টি সেই Namespace-এর মধ্যে Pod তৈরি করে। `---` YAML document আলাদা করে।

Pod specification-এ image, label ও container port declare করা হয়েছে। Label হলো key-value metadata, যা পরে Service ও controller-কে Pod খুঁজে পেতে সাহায্য করে। এই Lab-এ label-টি inspect করব; Service-এর সঙ্গে এর ব্যবহার Chapter 04-তে শিখব।

`containerPort: 80` application কোন port-এ listen করার কথা তা document করে। এটি নিজে থেকে Pod-কে Internet বা host machine থেকে reachable করে না। Network access Chapter 04-তে শিখব।

## 4. Apply এবং observe

~~~bash
kubectl apply -f bytebistro-first-pod.yaml
kubectl get namespace bytebistro-ch01
kubectl get pods -n bytebistro-ch01 -o wide
kubectl describe pod menu-web -n bytebistro-ch01
~~~

প্রথমবার image download হতে সময় লাগতে পারে। Pod Ready না হওয়া পর্যন্ত অপেক্ষা করো:

~~~bash
kubectl wait --for=condition=Ready pod/menu-web -n bytebistro-ch01 --timeout=120s
kubectl get pod menu-web -n bytebistro-ch01 -o wide
~~~

Event দেখো:

~~~bash
kubectl get events -n bytebistro-ch01 --sort-by=.metadata.creationTimestamp
~~~

Pod Pending বা ImagePullBackOff হলে `describe` output-এর Events অংশ দেখো। Pending মানে Pod এখনো চালু হওয়ার জন্য প্রয়োজনীয় ধাপ শেষ করেনি। ImagePullBackOff মানে Kubernetes image download করতে পারছে না এবং retry করছে।

## 5. Application-এ request পাঠাও

একটি terminal-এ port-forward চালাও:

~~~bash
kubectl port-forward pod/menu-web 8080:80 -n bytebistro-ch01
~~~

এই command তোমার local machine-এর port 8080-কে Pod-এর port 80-এর সঙ্গে সাময়িকভাবে forward করে। Command চলমান থাকা অবস্থায় অন্য terminal-এ:

~~~bash
curl -I http://localhost:8080
~~~

HTTP response পাওয়া উচিত। কাজ শেষে port-forward terminal-এ Ctrl+C চাপো। Port-forward debugging-এর সুবিধা; এটি production exposure পদ্ধতি নয়।

## 6. Resource inspect করো

~~~bash
kubectl get pod menu-web -n bytebistro-ch01 -o yaml
kubectl get pod menu-web -n bytebistro-ch01 -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}{.spec.nodeName}{"\n"}'
kubectl get nodes -o wide
~~~

এখানে Pod-এর UID, IP এবং কোন Node-এ schedule হয়েছে তা দেখবে।

- **UID:** এই Pod object-এর unique identity। একই নামের নতুন Pod তৈরি হলেও UID আলাদা হবে।
- **Pod IP:** Cluster-এর ভিতরে Pod-কে address করার IP। এটি স্থায়ী ধরে application configuration-এ hard-code করা উচিত নয়।
- **Node name:** Scheduler Pod-টিকে যে Node-এ assign করেছে।

Pod IP ও stable Service discovery Chapter 04-তে বিস্তারিত শিখব।

## 7. Experiment

আগে অনুমান করো, তারপর পরীক্ষা করো:

1. `containerPort` value 80 থেকে 8080 করলে NGINX কি নিজে 8080-এ listen করবে? কেন?
2. `kubectl get pods -n bytebistro-ch01` আর `kubectl get pods -A`-এর পার্থক্য কী?
3. `kubectl describe`-এর Events থেকে Pod তৈরি হওয়ার ধাপগুলো খুঁজে দেখো।
4. Pod Ready হওয়ার আগে HTTP request পাঠালে কী হতে পারে?
5. এই Pod object delete করলে কি Kubernetes নিজে থেকে নতুন Pod তৈরি করবে? Chapter 03-তে Deployment শিখলে এই behavior কীভাবে বদলাবে?

## 8. Cleanup

~~~bash
kubectl delete namespace bytebistro-ch01
kubectl get namespace bytebistro-ch01
~~~

Namespace delete করলে এর সব namespaced resource-ও delete হবে। তাই নিশ্চিত হও Namespace-টি শুধু এই Lab-এর জন্যই ব্যবহার করেছ। দ্বিতীয় command-এ `NotFound` দেখালে Namespace delete হয়েছে।

## Checkpoint

- Namespace কেন ব্যবহার করেছি?
- Pod-এর `containerPort` কি বাইরে থেকে access নিশ্চিত করে?
- Pod-এর Node ও IP কীভাবে inspect করলে?
- `kubectl apply` এবং `kubectl get`-এর কাজ আলাদা কী?
- Pod delete করলে replacement কে তৈরি করে?
- Pod Ready হওয়ার আগে HTTP request পাঠালে কী হতে পারে?
