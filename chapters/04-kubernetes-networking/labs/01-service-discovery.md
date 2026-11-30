# Lab 04.1: Service discovery, EndpointSlice ও DNS

এই lab-এ আমরা একটি Backend application deploy করব। তারপর Service দিয়ে stable endpoint তৈরি করব এবং একটি temporary client Pod থেকে Service-এর DNS name ব্যবহার করে request পাঠাব। শেষে একটি backend Pod delete করে দেখব Deployment replacement তৈরি করলে Service-এর backend list কীভাবে update হয়।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই lab `networking-lab` namespace-এর resource তৈরি ও মুছবে। অন্য namespace বা application-এ এর কোনো cleanup command চালাবে না।

## 1. Cluster context যাচাই

~~~bash
kubectl config current-context
minikube status
kubectl get nodes
~~~

Active context `minikube` না হলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Node-এর status `Ready` না হলে lab শুরু করো।

## 2. Lab namespace ও application তৈরি

আমরা দুটি replica-সহ একটি ছোট web Deployment তৈরি করব। Minikube-এর echo server image request-এর তথ্য response-এ দেখায়, তাই কোন Pod request serve করছে তা বোঝা সহজ হবে।

`backend.yaml` নামে নিচের manifest save করো:

~~~yaml
apiVersion: v1
kind: Namespace
metadata:
  name: networking-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: networking-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: echo
          image: kicbase/echo-server:1.0
          ports:
            - name: http
              containerPort: 8080
~~~

Apply করো:

~~~bash
kubectl apply -f backend.yaml
kubectl rollout status deployment/backend -n networking-lab
kubectl get pods -n networking-lab -o wide --show-labels
~~~

দুটি Pod-এর label-এ `app=backend` আছে কি না দেখো। Pod-এর IP ও Node-ও লক্ষ্য করো।

## 3. Service তৈরি করো

`backend-service.yaml` নামে save করো:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: networking-lab
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
~~~

Apply করে inspect করো:

~~~bash
kubectl apply -f backend-service.yaml
kubectl get service backend -n networking-lab
kubectl describe service backend -n networking-lab
~~~

Service port 80, কিন্তু Pod-এর targetPort 8080। Service-এর ClusterIP লক্ষ্য করো। Pod-এর IP-র সঙ্গে এটি এক হবে না।

## 4. EndpointSlice inspect করো

Service কোন backend Pod-কে traffic পাঠাতে পারে, সেটি EndpointSlice-এ দেখা যায়:

~~~bash
kubectl get endpointslice -n networking-lab
kubectl get endpointslice -n networking-lab -l kubernetes.io/service-name=backend -o yaml
~~~

EndpointSlice-এর `endpoints.addresses` এবং `conditions.ready` field লক্ষ্য করো। এখানে backend Pod-এর IP দেখতে পাবে। Service-এর selector কোনো Pod-এর label-এর সঙ্গে match না করলে ready endpoint নাও থাকতে পারে।

## 5. Service DNS দিয়ে request পাঠাও

একটি temporary client Pod চালু করো:

~~~bash
kubectl run dns-client   --namespace networking-lab   --image=busybox:1.36.1   --restart=Never   --command -- sleep 3600

kubectl wait --for=condition=Ready pod/dns-client -n networking-lab --timeout=90s
~~~

প্রথমে DNS lookup করো:

~~~bash
kubectl exec dns-client -n networking-lab -- nslookup backend
kubectl exec dns-client -n networking-lab -- nslookup backend.networking-lab.svc.cluster.local
~~~

দুটি command-ই Service-এর ClusterIP resolve করার কথা। এবার request পাঠাও:

~~~bash
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
~~~

Response-এ request serve করা Pod-এর hostname বা request details দেখতে পাবে। প্রতিবার একই Pod response দেবে এমন guarantee নেই। ছোট lab-এ load distribution perfectly even হবে, এমন প্রত্যাশাও করো না।

## 6. Pod replace হলে EndpointSlice কীভাবে বদলায়?

বর্তমান Pod name ও IP দেখো:

~~~bash
kubectl get pods -n networking-lab -o wide
kubectl get endpointslice -n networking-lab -l kubernetes.io/service-name=backend
~~~

একটি backend Pod delete করো। Deployment-এর desired replicas দুই, তাই ReplicaSet replacement Pod তৈরি করবে:

~~~bash
POD_TO_DELETE=$(kubectl get pods -n networking-lab -l app=backend -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD_TO_DELETE" -n networking-lab
kubectl rollout status deployment/backend -n networking-lab
~~~

আবার Pod ও EndpointSlice দেখো:

~~~bash
kubectl get pods -n networking-lab -o wide
kubectl get endpointslice -n networking-lab -l kubernetes.io/service-name=backend -o yaml
~~~

নতুন Pod-এর নাম ও IP আগেরটির থেকে আলাদা হতে পারে, কিন্তু Service-এর নাম এবং ClusterIP একই থাকে। EndpointSlice নতুন eligible backend-এর তথ্য প্রকাশ করে। এ কারণেই client-কে Pod IP ধরে রাখতে হয় না।

## 7. NodePort দিয়ে Service বাইরে থেকে access করো

ClusterIP কেবল cluster-এর ভেতর থেকে access করার জন্য। এবার NodePort Service তৈরি করব:

~~~bash
kubectl expose deployment backend \
  --name=backend-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=8080 \
  -n networking-lab

kubectl get service backend-nodeport -n networking-lab
~~~

Output-এর `PORT(S)` field-এ `80:3xxxx/TCP` ধরনের একটি NodePort দেখতে পাবে। Minikube-এর service helper দিয়ে URL বের করো:

~~~bash
minikube service backend-nodeport -n networking-lab --url
~~~

একটি terminal-এ URL বের করো:

~~~bash
minikube service backend-nodeport -n networking-lab --url
~~~

Command যে URL দেখাবে সেটি copy করো। অন্য terminal-এ request পাঠাও:

~~~bash
curl "PASTE_THE_URL_PRINTED_BY_MINIKUBE"
~~~

কিছু driver বা operating system-এ `minikube service --url` command host-side tunnel চালু রেখে দেয়। সে ক্ষেত্রে প্রথম terminal খোলা রাখো যতক্ষণ request পরীক্ষা করছ। Linux Docker driver-এ সাধারণত আলাদা tunnel প্রয়োজন হয় না।

NodePort দিয়ে access করতে পারলেও এটি hostname/path অনুযায়ী application route করার সুবিধা দেয় না। পরের lab-এ Ingress Controller দিয়ে সেটি করব।

## 8. LoadBalancer Service ও Minikube tunnel (ঐচ্ছিক)

NodePort-এর পাশাপাশি LoadBalancer type-ও পরীক্ষা করা যাক:

~~~bash
kubectl expose deployment backend \
  --name=backend-loadbalancer \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080 \
  -n networking-lab

kubectl get service backend-loadbalancer -n networking-lab
~~~

এবার **আলাদা terminal** খুলে tunnel চালু রাখো:

~~~bash
minikube tunnel
~~~

কিছু Linux setup-এ route তৈরি করতে administrator permission চাইতে পারে। Tunnel process চলতে থাকবে; এটি বন্ধ কোরো না। আগের terminal-এ ফিরে Service-এর external address দেখো:

~~~bash
kubectl get service backend-loadbalancer -n networking-lab
~~~

`EXTERNAL-IP` Pending থেকে address-এ পরিবর্তিত হলে request পাঠাও:

~~~bash
LB_IP=$(kubectl get service backend-loadbalancer -n networking-lab -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl "http://$LB_IP"
~~~

পরীক্ষা শেষ হলে tunnel চালানো terminal-এ `Ctrl+C` চাপো। এরপর namespace cleanup করলে LoadBalancer Service-টিও delete হবে।

NodePort ও LoadBalancer দুটোতেই access path আলাদা, কিন্তু hostname/path অনুযায়ী application route করার সুবিধা Ingress Controller দেয়।

## 9. Cleanup

এই lab-এর namespace মুছে ফেললে এর Deployment, Service, Pod এবং অন্যান্য namespaced resource মুছে যাবে:

~~~bash
kubectl delete namespace networking-lab
~~~

Namespace `Terminating` থাকলে কিছুক্ষণ অপেক্ষা করো:

~~~bash
kubectl get namespace networking-lab
~~~

## নিজেকে যাচাই করো

1. Pod delete করার পরও Service-এর ClusterIP কেন একই থাকল?
2. Service-এর selector ভুল হলে EndpointSlice-এ কী দেখতে পেতে?
3. DNS lookup এবং HTTP request-এর কাজ কীভাবে আলাদা?
4. Service port 80 এবং targetPort 8080 হলে request কোথায় যায়?
5. EndpointSlice কেন দরকার, Service কি নিজে Pod-এর IP list স্থায়ীভাবে ধরে রাখে?
