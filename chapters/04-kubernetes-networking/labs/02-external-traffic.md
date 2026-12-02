# Lab 04.2: NodePort ও LoadBalancer Service

[← Networking Journey](../README.md)

এই lab-এ ByteBistro-র Backend-কে cluster-এর বাইরে থেকে access করব। প্রথমে NodePort, তারপর `type: LoadBalancer` Service এবং Minikube tunnel পরীক্ষা করব। লক্ষ্য Kubernetes resource ও local access mechanism বোঝা, real cloud load balancer emulate করা নয়।

> **Safety:** এই lab `networking-lab` Namespace-এ resource তৈরি করবে। Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর resource নয়। Namespace আগে থেকেই থাকলে সেটি যে শুধু এই Lab-এর জন্যই তৈরি হয়েছিল, তা নিশ্চিত না হওয়া পর্যন্ত Lab চালিও না। `minikube tunnel` আলাদা terminal-এ চালু থাকবে এবং শেষে বন্ধ করতে হবে।

## 1. Context ও Node যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
~~~

Context-এর নাম `minikube` না হলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Output `minikube` না হলে থামো। Node-এর status `Ready` না থাকলে cluster troubleshoot করে তারপর Lab শুরু করো।

## 2. Namespace আগে থেকেই আছে কি না দেখো

~~~bash
kubectl get namespace networking-lab
~~~

Namespace আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace networking-lab
kubectl wait --for=delete namespace/networking-lab --timeout=60s
~~~

Namespace না থাকলে Backend deploy করো:

~~~bash
kubectl create namespace networking-lab --dry-run=client -o yaml | kubectl apply -f -
kubectl create deployment backend --image=traefik/whoami:v1.11.0 -n networking-lab
kubectl scale deployment/backend --replicas=2 -n networking-lab
kubectl rollout status deployment/backend -n networking-lab --timeout=120s
kubectl get pods -o wide -n networking-lab
~~~

## 3. NodePort Service তৈরি করো

~~~bash
kubectl expose deployment backend \
  --name=backend-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80 \
  -n networking-lab
~~~

কোন NodePort allocate হয়েছে দেখো:

~~~bash
kubectl get service backend-nodeport -n networking-lab
kubectl describe service backend-nodeport -n networking-lab
~~~

Output-এ `80:30xxx/TCP` ধরনের mapping দেখতে পাবে। এখানে `80` হলো Service port, আর `30xxx` হলো NodePort। Client Node-এর reachable IP এবং NodePort-এ request পাঠায়। Service data plane request-টি backend Pod-এ forward করে। NodePort কোনো public IP বা VM তৈরি করে না। Node IP-তে network route এবং firewall permission থাকতে হবে।

Minikube helper দিয়ে reachable URL বের করো:

~~~bash
minikube service backend-nodeport -n networking-lab --url
~~~

Command যে URL দেখায় সেটি অন্য terminal-এ curl করো:

~~~bash
curl "PASTE_THE_URL_PRINTED_BY_MINIKUBE"
~~~

Request পরীক্ষা শেষে `minikube service --url` terminal-এ Ctrl+C চাপো, যাতে helper process বন্ধ হয়। Docker driver-এ host থেকে Node IP সরাসরি reachable না হলে `minikube service --url` host-এর জন্য access URL/tunnel তৈরি করতে পারে। কিছু OS-এ helper command terminal-এ tunnel process চালু রাখে। Request পরীক্ষা করা পর্যন্ত ওই terminal খোলা রাখবে। NodePort number অনুমান করে localhost-এ request পাঠিও না; helper যে URL দেয় সেটিই ব্যবহার করো।

## 4. LoadBalancer Service তৈরি করো

~~~bash
kubectl expose deployment backend \
  --name=backend-public \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80 \
  -n networking-lab

kubectl get service backend-public -n networking-lab
~~~

Local Minikube cluster-এ cloud provider-এর managed Load Balancer নেই। তাই সাধারণত external address Pending থাকবে, যতক্ষণ না local tunnel configure করছ। চাইলে status watch করতে আলাদা terminal-এ নিচের command চালাতে পারো; external address assign হলে Ctrl+C চাপো:

~~~bash
kubectl get service backend-public -n networking-lab -w
~~~

## 5. Minikube tunnel চালাও

একটি নতুন terminal খুলে চালাও:

~~~bash
minikube tunnel -p minikube
~~~

এই process চালু রাখো। Minikube tunnel local machine-এ route তৈরি করতে পারে, তাই administrator permission চাইতে পারে। আগের terminal-এ ফিরে Service status দেখো:

~~~bash
kubectl get service backend-public -n networking-lab -o wide
kubectl describe service backend-public -n networking-lab
~~~

Service-এর `EXTERNAL-IP` assign হয়েছে কি না নিশ্চিত হও। Address assign হলে IP অথবা hostname বের করো:

~~~bash
LB_IP=$(kubectl get service backend-public -n networking-lab -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
LB_HOST=$(kubectl get service backend-public -n networking-lab -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

if [ -n "$LB_IP" ]; then
  LB_ADDRESS="$LB_IP"
elif [ -n "$LB_HOST" ]; then
  LB_ADDRESS="$LB_HOST"
else
  echo "External address এখনো assign হয়নি"
  exit 1
fi

echo "$LB_ADDRESS"
curl "http://$LB_ADDRESS"
~~~

কিছু environment-এ external address IP-এর বদলে hostname হতে পারে। সে ক্ষেত্রে Service output থেকে hostname নিয়ে request পাঠাও। Address না এলে tunnel process, Minikube status এবং Service-এর Events পরীক্ষা করো।

পরীক্ষা শেষে tunnel terminal-এ `Ctrl+C` চাপো।

## 6. দুই Service-এর পার্থক্য

~~~bash
kubectl get services -n networking-lab
~~~

- **NodePort:** Node-এর reachable IP + allocated port দিয়ে Service access। Public IP ও firewall rule আলাদা infrastructure concern।
- **LoadBalancer:** external load-balancer integration-কে load balancer configure করার অনুরোধ জানায়। Minikube tunnel এখানে local route ও external address-এর আচরণ দেখায়।
- Cloud environment-এ real external LB provider API/controller দিয়ে provision হয়; Minikube tunnel সেই managed infrastructure নয়।

## 7. Cleanup

~~~bash
kubectl delete namespace networking-lab
kubectl wait --for=delete namespace/networking-lab --timeout=60s
kubectl get namespace networking-lab
~~~

Namespace delete করার পর Kubernetes-এর resource cleanup শেষ করতে কিছু সময় লাগতে পারে। `kubectl wait` Namespace object পুরোপুরি মুছে যাওয়া পর্যন্ত অপেক্ষা করে। শেষের `kubectl get`-এ `NotFound` দেখালে cleanup সম্পন্ন হয়েছে। Wait timeout হলে Namespace-এর status ও Events inspect করো; বারবার delete command চালানোর আগে cleanup কেন আটকে আছে তা খুঁজে বের করো। Namespace delete করার আগে নিশ্চিত হও এটি শুধু এই Lab-এর resource ধারণ করছে। যদি NodePort helper terminal এখনো চালু থাকে, সেটিও `Ctrl+C` দিয়ে বন্ধ করো। `minikube tunnel` বন্ধ আছে কি না নিশ্চিত করো।

## নিজেকে যাচাই করো

1. NodePort Service-এর NodePort ও Service port-এর পার্থক্য কী?
2. NodePort কি নিজে public IP তৈরি করে?
3. Minikube tunnel কী demonstrate করে, আর কী করে না?
4. Production cloud-এ LoadBalancer Service তৈরি হলে কোন integration external LB provision করে?
5. Cloud LB Node IP:NodePort এবং Pod IP-এর মধ্যে কোনটিকে target করবে, তা কীসের ওপর নির্ভর করে?
