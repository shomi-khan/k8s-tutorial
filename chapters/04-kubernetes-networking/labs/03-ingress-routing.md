# Lab 04.3: Ingress Controller দিয়ে Host ও Path Routing

[← Networking Journey](../README.md)

এই lab-এ একাধিক application-এর জন্য একটি shared HTTP entry point তৈরি করব। Traefik Ingress Controller host ও path দেখে request route করবে। আলাদা Minikube profile ব্যবহার করব, যাতে default cluster-এর addon configuration পরিবর্তন না হয়।

> **Safety:** এই lab শুধু `ingress-lab` Minikube profile-এ কাজ করবে। Profile-টি আলাদা cluster; cleanup-এ সেটিই delete হবে। এই profile-এ অন্য কোনো কাজের workload রেখো না। Traefik addon-এর জন্য Minikube v1.39.0 বা পরবর্তী version প্রয়োজন। এটি third-party addon; Minikube maintainers এটি maintain বা verify করে না। [Official addon instructions](https://minikube.sigs.k8s.io/docs/handbook/addons/traefik/) দেখে version ও behavior যাচাই করো।

## 1. Isolated profile তৈরি করো

~~~bash
minikube version
minikube profile list
~~~

যদি `ingress-lab` profile আগে থেকেই থাকে, সেটি আগের এই Lab-এর leftover কি না নিশ্চিত হও। Profile-এ অন্য কাজের cluster/data থাকলে থামো। নিশ্চিত হও এটি শুধু আগের Lab-এর cluster, তাহলে fresh শুরু করতে:

~~~bash
minikube delete -p ingress-lab
~~~

এরপর isolated cluster তৈরি করো:

~~~bash
minikube start -p ingress-lab --driver=docker
kubectl config use-context ingress-lab
kubectl config current-context
kubectl get nodes
~~~

Context `ingress-lab` এবং Node `Ready` হতে হবে।

এই profile-এ `bytebistro` Namespace আগে থেকে আছে কি না দেখো:

~~~bash
kubectl get namespace bytebistro
~~~

Namespace পাওয়া গেলে থামো। এটি আগের এই Lab-এর leftover কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। কয়েকটি resource type-এর তালিকা দেখে Namespace সম্পূর্ণ খালি বা নিরাপদ ধরে নিও না। যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace bytebistro
kubectl wait --for=delete namespace/bytebistro --timeout=60s
~~~

Namespace না থাকলে সরাসরি পরের ধাপে যাও।

## 2. Traefik addon enable করো

~~~bash
minikube addons enable traefik -p ingress-lab
kubectl get pods -n kube-system
~~~

Traefik addon একটি Ingress Controller install করে। এই addon-এর Traefik Pod-এর HTTP ও HTTPS entrypoint যথাক্রমে Node-এর 80 ও 443 port-এ `hostPort` দিয়ে bind করা থাকে। Traefik-এর Kubernetes Service-ও তৈরি হয়, কিন্তু এই Lab-এ Node IP দিয়ে সরাসরি HTTP/HTTPS request পাঠাব। Addon enable করার সময় third-party addon warning দেখলে মনে রেখো, এটি Minikube-এর core component নয়।

Traefik Pod Ready হওয়া পর্যন্ত অপেক্ষা করো:

~~~bash
kubectl wait --for=condition=Ready pods \
  -l app.kubernetes.io/name=traefik \
  -n kube-system --timeout=180s
kubectl get service traefik -n kube-system
kubectl get ingressclass
~~~

## 3. Application ও Service তৈরি করো

~~~bash
kubectl create namespace bytebistro --dry-run=client -o yaml | kubectl apply -f -
kubectl create deployment frontend --image=kicbase/echo-server:1.0 -n bytebistro
kubectl create deployment backend --image=kicbase/echo-server:1.0 -n bytebistro
kubectl expose deployment frontend --name=frontend --port=80 --target-port=8080 -n bytebistro
kubectl expose deployment backend --name=backend --port=80 --target-port=8080 -n bytebistro
kubectl rollout status deployment/frontend -n bytebistro --timeout=120s
kubectl rollout status deployment/backend -n bytebistro --timeout=120s
kubectl get pods,services -n bytebistro
~~~

দুটি Service-ই ClusterIP। External traffic প্রথমে Traefik controller-এ আসবে; Traefik rule অনুযায়ী Service-গুলোর দিকে route করবে। এখানে echo server ব্যবহার করছি, যাতে response দেখে কোন application request পেয়েছে বোঝা যায়।

## 4. Ingress Resource তৈরি করো

`bytebistro-ingress.yaml` নামে save করো:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bytebistro
  namespace: bytebistro
spec:
  ingressClassName: traefik
  rules:
    - host: shop.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
~~~

Apply ও inspect:

~~~bash
kubectl apply -f bytebistro-ingress.yaml
kubectl get ingress -n bytebistro
kubectl describe ingress bytebistro -n bytebistro
kubectl get ingressclass
~~~

Ingress resource-এ routing intent আছে। Traefik controller সেটি observe করে proxy routing configure করে। `ingressClassName: traefik` নিশ্চিত করে এই Ingress কোন controller handle করবে।

## 5. Host ও path routing পরীক্ষা

~~~bash
MINIKUBE_IP=$(minikube ip -p ingress-lab)
echo "$MINIKUBE_IP"
~~~

Traefik addon Node-এর port 80 ও 443-এ request গ্রহণের ব্যবস্থা করে। Host header দিয়ে test করো:

~~~bash
curl -i -H "Host: shop.local" "http://$MINIKUBE_IP/"
curl -i -H "Host: shop.local" "http://$MINIKUBE_IP/api"
curl -i -H "Host: shop.local" "http://$MINIKUBE_IP/apix"
~~~

প্রত্যাশা:

- `shop.local/` → frontend Service
- `shop.local/api` → backend Service
- `shop.local/apix` → frontend Service; Prefix path matching path element অনুযায়ী হয়, তাই `/api` rule `/apix`-কে match করে না।

Host header-সহ hostname test করতে চাইলে:

~~~bash
curl --resolve "shop.local:80:$MINIKUBE_IP" http://shop.local/
curl --resolve "shop.local:80:$MINIKUBE_IP" http://shop.local/api
~~~

যদি Node IP host machine থেকে reachable না হয়, একটি terminal-এ Traefik Service-এ port-forward চালাও:

~~~bash
kubectl port-forward -n kube-system svc/traefik 8080:80
~~~

অন্য terminal-এ:

~~~bash
curl -i -H "Host: shop.local" http://localhost:8080/
curl -i -H "Host: shop.local" http://localhost:8080/api
~~~

Port-forward terminal খোলা রাখতে হবে; কাজ শেষে Ctrl+C চাপো। সব driver-এ `minikube ip` host থেকে reachable হবে, এমন ধরে নিও না।

## 6. Controller আর Resource আলাদা করে দেখো

~~~bash
kubectl get ingress bytebistro -n bytebistro -o yaml
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
kubectl get services -n kube-system
kubectl get services -n bytebistro
kubectl get endpointslices -n bytebistro
~~~

এই lab-এ application Services ClusterIP। Traefik addon-এর external exposure lab-specific Node/host-port setup; এটি Cloud Load Balancer নয়।

## 7. TLS termination (ঐচ্ছিক extension)

Local self-signed certificate তৈরি করো:

~~~bash
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout shop.local.key \
  -out shop.local.crt \
  -subj "/CN=shop.local" \
  -addext "subjectAltName=DNS:shop.local"
~~~

TLS Secret তৈরি করো:

~~~bash
kubectl create secret tls shop-local-tls \
  --cert=shop.local.crt \
  --key=shop.local.key \
  -n bytebistro
~~~

Ingress manifest-এর `spec`-এ `rules`-এর পাশাপাশি যোগ করো:

~~~yaml
  tls:
    - hosts:
        - shop.local
      secretName: shop-local-tls
~~~

TLS Secret-টি Ingress resource-এর একই Namespace-এ থাকতে হবে। Apply করো:

~~~bash
kubectl apply -f bytebistro-ingress.yaml
~~~

HTTPS request:

~~~bash
curl --cacert shop.local.crt \
  --resolve "shop.local:443:$MINIKUBE_IP" \
  https://shop.local/
~~~

এখানে self-signed certificate-টি client-এর trust হিসেবে দেওয়া হয়েছে, কিন্তু hostname verification বন্ধ করা হয়নি। Production-এ trusted CA certificate ব্যবহার করতে হবে। Controller-এ TLS terminate হলে backend connection স্বয়ংক্রিয়ভাবে HTTPS হয়ে যায় না।

Node IP host থেকে reachable না হলে HTTPS port-এ port-forward করে hostname verification বজায় রাখতে পারো। একটি terminal-এ:

~~~bash
kubectl port-forward -n kube-system svc/traefik 8443:443
~~~

অন্য terminal-এ:

~~~bash
curl --cacert shop.local.crt \
  --connect-to shop.local:443:127.0.0.1:8443 \
  https://shop.local/
~~~

## 8. Cleanup

যদি HTTP বা HTTPS port-forward terminal এখনো চালু থাকে, আগে সেখানে Ctrl+C চাপো। এরপর profile cleanup করো:

~~~bash
rm -f shop.local.key shop.local.crt
minikube delete -p ingress-lab
kubectl config use-context minikube
kubectl config current-context
~~~

## Troubleshooting

- **Traefik Pod Ready নয়:** `kubectl describe pod` ও `kubectl logs` দিয়ে image pull/Event দেখো।
- **404:** Host header, path এবং `ingressClassName` মিলিয়ে দেখো।
- **503:** Backend Pod Ready কি না, Service selector ও EndpointSlice-এ endpoint আছে কি না দেখো।
- **Ingress status address ফাঁকা:** Local lab-এ এটি একাই failure প্রমাণ করে না; Minikube Node IP বা port-forward দিয়ে request test করো।

## নিজেকে যাচাই করো

1. Ingress resource আর Ingress Controller-এর কাজ কীভাবে আলাদা?
2. একই IP ও port-এ একাধিক hostname route হয় কীভাবে?
3. `/api` এবং `/` rule-এর মধ্যে কোনটি request handle করবে?
4. Application Service ClusterIP হলেও বাইরের request পৌঁছায় কীভাবে?
5. Controller-এ TLS terminate হলে backend traffic সম্পর্কে কী নিশ্চিত হওয়া যায়?
