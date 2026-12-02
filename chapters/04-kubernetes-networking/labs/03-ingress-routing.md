# Lab 04.3: Ingress Controller দিয়ে Host ও Path Routing

[← Networking Journey](../README.md)

এই lab-এ একাধিক application-এর জন্য একটি shared HTTP entry point তৈরি করব। Traefik Ingress Controller request-এর hostname ও path দেখে সঠিক application-এ পাঠাবে। আলাদা Minikube profile ব্যবহার করছি, যাতে তোমার default cluster-এর addon configuration বদলাতে না হয়।

> **Safety:** এই lab শুধু `ingress-lab` Minikube profile-এ কাজ করবে। Profile-টি আলাদা cluster; cleanup-এ সেটিই delete হবে। এই profile-এ অন্য কোনো কাজের workload রেখো না। Traefik addon-এর জন্য Minikube v1.39.0 বা পরবর্তী version প্রয়োজন। এটি third-party addon; Minikube maintainers এটি maintain বা verify করে না। [Official addon instructions](https://minikube.sigs.k8s.io/docs/handbook/addons/traefik/) দেখে version ও behavior যাচাই করো।

## 1. Isolated profile তৈরি করো

~~~bash
minikube version
minikube profile list
~~~

যদি `ingress-lab` profile আগে থেকেই থাকে, সেটি আগেরবার এই Lab চালানোর পর থেকে রয়ে গেছে কি না যাচাই করো। Profile-এ অন্য কোনো প্রয়োজনীয় cluster বা data থাকলে থামো। নিশ্চিত হলে যে এটি শুধু এই Lab-এর পুরোনো cluster, তখন নতুন করে শুরু করতে:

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

Traefik addon একটি Ingress Controller install করে। এই addon-এ Traefik Pod-এর HTTP ও HTTPS entrypoint Node-এর port `80` ও `443`-এ `hostPort` ব্যবহার করে bind করা থাকে। Traefik-এর Kubernetes Service-ও তৈরি হয়, কিন্তু এই Lab-এ Node IP দিয়ে সরাসরি HTTP/HTTPS request পাঠাব। Addon enable করার সময় third-party addon warning দেখলে মনে রেখো, এটি Minikube-এর core component নয়।

Traefik Pod-এর status `Ready` না হওয়া পর্যন্ত অপেক্ষা করো:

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
kubectl create deployment frontend --image=traefik/whoami:v1.11.0 -n bytebistro
kubectl create deployment backend --image=traefik/whoami:v1.11.0 -n bytebistro
kubectl expose deployment frontend --name=frontend --port=80 --target-port=80 -n bytebistro
kubectl expose deployment backend --name=backend --port=80 --target-port=80 -n bytebistro
kubectl rollout status deployment/frontend -n bytebistro --timeout=120s
kubectl rollout status deployment/backend -n bytebistro --timeout=120s
kubectl get pods,services -n bytebistro
~~~

দুটি application Service-ই `ClusterIP` type-এর। বাইরের request প্রথমে Traefik Controller-এর কাছে পৌঁছাবে। Traefik Ingress rule দেখে request-টি সংশ্লিষ্ট Service-এ পাঠাবে। whoami server-এর response দেখে বোঝা যাবে কোন application request পেয়েছে।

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

Ingress resource-এ routing rule লেখা আছে। Traefik Controller resource-টি observe করে সেই অনুযায়ী proxy configuration তৈরি করে। `ingressClassName: traefik` বলে দেয় কোন Ingress Controller এই resource handle করবে।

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

প্রত্যাশিত ফলাফল:

- `shop.local/` → frontend Service
- `shop.local/api` → backend Service
- `shop.local/apix` → frontend Service। কারণ `Prefix` matching path element অনুযায়ী হয়; `/api` rule `/apix`-কে match করে না।

Host header-সহ hostname test করতে চাইলে:

~~~bash
curl --resolve "shop.local:80:$MINIKUBE_IP" http://shop.local/
curl --resolve "shop.local:80:$MINIKUBE_IP" http://shop.local/api
~~~

যদি host machine থেকে Node IP-তে request পাঠানো না যায়, তাহলে একটি terminal-এ Traefik Service-এ port-forward চালাও:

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

এখানে self-signed certificate-টিকে client-এর trusted certificate হিসেবে দেওয়া হয়েছে। Hostname verification বন্ধ করা হয়নি। Production environment-এ trusted Certificate Authority (CA) থেকে পাওয়া certificate ব্যবহার করবে। মনে রেখো, Controller-এ TLS terminate হলেই Controller থেকে Backend পর্যন্ত connection স্বয়ংক্রিয়ভাবে HTTPS হয় না।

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

HTTP বা HTTPS port-forward command এখনো চললে আগে সংশ্লিষ্ট terminal-এ Ctrl+C চাপো। এরপর এই Lab-এর Minikube profile মুছে cleanup করো:

~~~bash
rm -f shop.local.key shop.local.crt
minikube delete -p ingress-lab
kubectl config use-context minikube
kubectl config current-context
~~~

## Troubleshooting

- **Traefik Pod Ready নয়:** `kubectl describe pod` ও `kubectl logs` দিয়ে image pull/Event দেখো।
- **404:** Request-এর Host header, path এবং Ingress-এর `ingressClassName` ঠিক আছে কি না দেখো।
- **503:** Backend Pod Ready কি না পরীক্ষা করো। Service selector সঠিক Pod খুঁজে পাচ্ছে কি না এবং EndpointSlice-এ ready endpoint আছে কি না দেখো।
- **Ingress status address ফাঁকা:** Local lab-এ এটি একাই failure প্রমাণ করে না; Minikube Node IP বা port-forward দিয়ে request test করো।

## নিজেকে যাচাই করো

1. Ingress resource আর Ingress Controller-এর কাজ কীভাবে আলাদা?
2. একই IP ও port-এ একাধিক hostname route হয় কীভাবে?
3. `/api` এবং `/` rule-এর মধ্যে কোনটি request handle করবে?
4. Application Service ClusterIP হলেও বাইরের request পৌঁছায় কীভাবে?
5. Controller-এ TLS terminate হলে backend traffic সম্পর্কে কী নিশ্চিত হওয়া যায়?
