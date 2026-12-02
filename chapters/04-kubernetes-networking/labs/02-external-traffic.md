# Lab 04.2: NodePort ও LoadBalancer Service

[← Networking Journey](../README.md)

এই lab-এ ByteBistro-র Backend-কে cluster-এর বাইরে থেকে access করব। প্রথমে NodePort, তারপর `type: LoadBalancer` Service এবং Minikube tunnel পরীক্ষা করব। লক্ষ্য Kubernetes resource ও local access mechanism বোঝা, real cloud load balancer emulate করা নয়।

> **Safety:** এই lab শুধু `networking-lab` namespace-এ resource তৈরি করবে। `minikube tunnel` আলাদা terminal-এ চালু থাকবে এবং শেষে বন্ধ করতে হবে। Command চালানোর আগে context `minikube` নিশ্চিত করো।

## 1. Context ও Node যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
~~~

Context `minikube` না হলে:

~~~bash
kubectl config use-context minikube
~~~

## 2. Backend deploy করো

~~~bash
kubectl create namespace networking-lab
kubectl create deployment backend --image=kicbase/echo-server:1.0 -n networking-lab
kubectl scale deployment/backend --replicas=2 -n networking-lab
kubectl rollout status deployment/backend -n networking-lab
kubectl get pods -o wide -n networking-lab
~~~

## 3. NodePort Service তৈরি করো

~~~bash
kubectl expose deployment backend \
  --name=backend-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=8080 \
  -n networking-lab
~~~

কোন NodePort allocate হয়েছে দেখো:

~~~bash
kubectl get service backend-nodeport -n networking-lab
kubectl describe service backend-nodeport -n networking-lab
~~~

Output-এ `80:30xxx/TCP` ধরনের mapping দেখতে পাবে। এখানে 80 হলো Service port, আর 30xxx হলো NodePort।

Minikube helper দিয়ে reachable URL বের করো:

~~~bash
minikube service backend-nodeport -n networking-lab --url
~~~

Command যে URL দেখায় সেটি অন্য terminal-এ curl করো:

~~~bash
curl "PASTE_THE_URL_PRINTED_BY_MINIKUBE"
~~~

কিছু driver/OS-এ helper command terminal-এ tunnel process চালু রাখে। Request পরীক্ষা করা পর্যন্ত ওই terminal খোলা রাখবে। NodePort number অনুমান করে localhost-এ request পাঠিও না; helper যে URL দেয় সেটিই ব্যবহার করো।

## 4. LoadBalancer Service তৈরি করো

~~~bash
kubectl expose deployment backend \
  --name=backend-public \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080 \
  -n networking-lab

kubectl get service backend-public -n networking-lab -w
~~~

Local Minikube cluster-এ cloud provider-এর managed Load Balancer নেই। তাই সাধারণত external address Pending থাকবে, যতক্ষণ না local tunnel configure করছ।

## 5. Minikube tunnel চালাও

একটি নতুন terminal খুলে চালাও:

~~~bash
minikube tunnel -p minikube
~~~

এই process চালু রাখো। এটি local machine-এ route তৈরি করতে পারে এবং administrator permission চাইতে পারে। আগের terminal-এ ফিরে Service status দেখো:

~~~bash
kubectl get service backend-public -n networking-lab -o wide
kubectl describe service backend-public -n networking-lab
~~~

External address assign হলে:

~~~bash
LB_IP=$(kubectl get service backend-public -n networking-lab -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "$LB_IP"
curl "http://$LB_IP"
~~~

কিছু environment-এ address IP না হয়ে hostname হতে পারে। সে ক্ষেত্রে Service output দেখে hostname দিয়ে request পাঠাও। Address না এলে tunnel process, Minikube status এবং Service events inspect করো।

পরীক্ষা শেষে tunnel terminal-এ `Ctrl+C` চাপো।

## 6. দুই Service-এর পার্থক্য

~~~bash
kubectl get services -n networking-lab
~~~

- **NodePort:** Node IP + allocated port দিয়ে Service access।
- **LoadBalancer:** external load-balancer integration-এর জন্য request; Minikube tunnel local route ও external address-এর demonstration দেয়।
- Cloud environment-এ real external LB provider API/controller দিয়ে provision হয়; Minikube tunnel সেই managed infrastructure নয়।

## 7. Cleanup

~~~bash
kubectl delete namespace networking-lab
~~~

যদি NodePort helper terminal এখনো চালু থাকে, সেটিও `Ctrl+C` দিয়ে বন্ধ করো। `minikube tunnel` বন্ধ আছে কি না নিশ্চিত করো।

## নিজেকে যাচাই করো

1. NodePort Service-এর NodePort ও Service port-এর পার্থক্য কী?
2. NodePort কি নিজে public IP তৈরি করে?
3. Minikube tunnel কী demonstrate করে, আর কী করে না?
4. Production cloud-এ LoadBalancer Service তৈরি হলে কোন integration external LB provision করে?
5. Cloud LB Node IP:NodePort এবং Pod IP-এর মধ্যে কোনটিকে target করবে, তা কীসের ওপর নির্ভর করে?
