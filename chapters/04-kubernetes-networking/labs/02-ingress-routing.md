# Lab 04.2: Ingress দিয়ে Host ও Path Routing

এই lab-এ আমরা আলাদা `ingress-lab` Minikube profile তৈরি করব। সেই isolated cluster-এ একাধিক application deploy করে একটি Ingress resource দিয়ে hostname ও URL path অনুযায়ী traffic route করব। তারপর Traefik dashboard-এ তৈরি হওয়া router inspect করব এবং local TLS termination পরীক্ষা করব। আলাদা profile ব্যবহার করায় তোমার default `minikube` cluster ও তার Ingress Controller পরিবর্তন করতে হবে না।

এখানে আমরা Minikube-এর **Traefik addon** ব্যবহার করব। এটি Traefik Labs-maintained third-party addon, Minikube maintainers এটি maintain বা verify করেন না। Minikube-এর documentation অনুযায়ী addon-টির জন্য Minikube v1.39.0 বা পরবর্তী version প্রয়োজন। Legacy `ingress` addon এবং `traefik` addon একই সঙ্গে চালানো যায় না, কারণ দুটোই Node-এর 80 ও 443 port bind করে। Legacy ingress-nginx controller-টি unmaintained হওয়ায় নতুন lab-এ Traefik ব্যবহার করছি।

> **Safety:** এই lab-এর জন্য আলাদা Minikube profile `ingress-lab` ব্যবহার করো। Traefik একটি cluster-level addon, তাই shared cluster-এ এটি enable/disable করলে অন্য application-এর ingress traffic প্রভাবিত হতে পারে। Isolated profile-টি lab শেষে delete করব।

## 1. আলাদা Minikube profile তৈরি ও context যাচাই

এই lab-এর Traefik addon Node-এর 80 ও 443 port ব্যবহার করবে। তাই তোমার default cluster-এ আগে থেকেই Ingress Controller থাকলে সেটির সঙ্গে port conflict হতে পারে। আলাদা profile ব্যবহার করলে এই lab-এর cluster-level change অন্য cluster-কে স্পর্শ করবে না।

প্রথমে version যাচাই করো:

~~~bash
minikube version
~~~

Traefik addon-এর জন্য Minikube v1.39.0 বা পরবর্তী version প্রয়োজন। এরপর আলাদা cluster তৈরি করো:

~~~bash
minikube start -p ingress-lab --driver=docker
~~~

Context স্পষ্টভাবে select ও verify করো:

~~~bash
kubectl config use-context ingress-lab
kubectl config current-context
minikube status -p ingress-lab
kubectl get nodes
~~~

`kubectl config current-context`-এ `ingress-lab` এবং Node-এর status `Ready` না দেখা পর্যন্ত পরের ধাপে যেও না।

## 2. Traefik Ingress Controller চালু করো

~~~bash
minikube addons enable traefik -p ingress-lab
~~~

প্রথমবার Traefik image ও chart install হতে কয়েক মিনিট লাগতে পারে। Pod Ready হওয়া পর্যন্ত অপেক্ষা করো:

~~~bash
kubectl wait --for=condition=Ready pod -l app.kubernetes.io/name=traefik -n kube-system --timeout=180s
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
~~~

অন্য terminal-এ IngressClass দেখো:

~~~bash
kubectl get ingressclass
kubectl describe ingressclass traefik
~~~

Traefik controller চালু আছে বলেই application expose হয়নি। Controller request গ্রহণের infrastructure প্রস্তুত করেছে। কোন host/path কোন Service-এ যাবে, সেটি আমরা Ingress resource দিয়ে ঘোষণা করব।

## 3. তিনটি application deploy করো

`apps.yaml` নামে নিচের manifest save করো:

~~~yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ingress-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: ingress-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: echo
          image: kicbase/echo-server:1.0
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: ingress-lab
spec:
  selector:
    app: frontend
  ports:
    - port: 8080
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: ingress-lab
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
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: ingress-lab
spec:
  selector:
    app: backend
  ports:
    - port: 8080
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: admin
  namespace: ingress-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: admin
  template:
    metadata:
      labels:
        app: admin
    spec:
      containers:
        - name: echo
          image: kicbase/echo-server:1.0
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: admin
  namespace: ingress-lab
spec:
  selector:
    app: admin
  ports:
    - port: 8080
      targetPort: 8080
~~~

Apply করে rollout complete হওয়া পর্যন্ত অপেক্ষা করো:

~~~bash
kubectl apply -f apps.yaml
kubectl rollout status deployment/frontend -n ingress-lab
kubectl rollout status deployment/backend -n ingress-lab
kubectl rollout status deployment/admin -n ingress-lab
kubectl get deployments,services -n ingress-lab
~~~

এখনো application-গুলো cluster-এর ভেতরের Service দিয়ে reachable। বাইরে থেকে কোন hostname বা path-এ request এলে কোন Service-এ যাবে, সেটি পরের ধাপে নির্ধারণ করব।

## 4. Ingress routing rules তৈরি করো

`ingress.yaml` নামে save করো:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: applications
  namespace: ingress-lab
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
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 8080
    - host: admin.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin
                port:
                  number: 8080
~~~

Apply করো:

~~~bash
kubectl apply -f ingress.yaml
kubectl get ingress -n ingress-lab
kubectl describe ingress applications -n ingress-lab
~~~

`ingressClassName: traefik` দিয়ে আমরা স্পষ্ট করেছি কোন controller এই rule handle করবে।

## 5. Request flow visualize করো

~~~mermaid
flowchart TD
    C["curl / Browser"] --> IP["Minikube Node IP :80"]
    IP --> T["Traefik Ingress Controller"]
    T --> H{"Host header"}
    H -->|"shop.local"| P{"Path"}
    P -->|"/api..."| BS["backend Service"]
    P -->|"/..."| FS["frontend Service"]
    H -->|"admin.local"| AS["admin Service"]
    BS --> BP["Backend Pods"]
    FS --> FP["Frontend Pods"]
    AS --> AP["Admin Pod"]
~~~

Host header এবং path একসঙ্গে routing decision-এ অংশ নেয়। `shop.local/api` request backend Service-এ যাবে, কিন্তু `shop.local/` frontend Service-এ যাবে। `admin.local/` admin Service-এ যাবে।

## 6. Host header দিয়ে routing পরীক্ষা করো

Minikube Node IP বের করো:

~~~bash
minikube ip -p ingress-lab
~~~

Traefik addon Node-এর port 80 ও 443-এ `hostPort` দিয়ে request গ্রহণ করে। Minikube-এর Traefik addon documentation অনুযায়ী Node IP ব্যবহার করেই application access করা যায়। Docker driver-এর Linux host-এ Node IP সাধারণত সরাসরি reachable; অন্য OS/driver-এ route আলাদা হতে পারে। Host machine থেকে test করো:

~~~bash
IP=$(minikube ip -p ingress-lab)

curl -i -H "Host: shop.local" "http://$IP/"
curl -i -H "Host: shop.local" "http://$IP/api"
curl -i -H "Host: shop.local" "http://$IP/apix"
curl -i -H "Host: admin.local" "http://$IP/"
~~~

Response-এ request কোন application Pod serve করেছে তা দেখতে পাবে। `shop.local/api` backend Service-এ যাবে, `shop.local/` frontend Service-এ যাবে। `shop.local/apix` frontend-এ যাওয়ার কথা, কারণ Kubernetes-এর `Prefix` path matching arbitrary string prefix নয়, path element অনুযায়ী হয়: `/api` path `/apix`-এর prefix match করে না।

এখানে আমরা DNS বা `/etc/hosts` পরিবর্তন করিনি। `curl`-এর Host header দিয়েই virtual host পরীক্ষা করেছি। চাইলে `--resolve` ব্যবহার করে hostname-সহ request পাঠাতে পারো, তাতেও global hosts file edit করতে হবে না:

~~~bash
curl --resolve "shop.local:80:$IP" http://shop.local/
curl --resolve "admin.local:80:$IP" http://admin.local/
~~~

## 7. Traefik Controller-এর routing configuration inspect করো

~~~bash
minikube addons open traefik -p ingress-lab
~~~

Dashboard-এ HTTP Routers ও HTTP Services অংশ দেখো। `shop.local`, `admin.local`, `/api` এবং frontend/backend/admin Service-এর জন্য controller কী routing configuration তৈরি করেছে তা মিলিয়ে দেখো।

Kubernetes side থেকেও inspect করো:

~~~bash
kubectl get ingressclass
kubectl get ingress applications -n ingress-lab -o yaml
kubectl get endpointslice -n ingress-lab
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
~~~

Ingress rule Service-কে reference করে। Service EndpointSlice থেকে eligible Pod endpoint সম্পর্কে জানতে পারে। Traefik controller এই resource-গুলো observe করে request routing configure করে।

## 8. TLS Secret দিয়ে HTTPS পরীক্ষা করো

এবার local self-signed certificate তৈরি করব। Production certificate নয়, শুধু TLS termination-এর flow শেখার জন্য। Certificate-এ Subject Alternative Name (SAN) হিসেবে `shop.local` যোগ করব, কারণ আধুনিক TLS client hostname যাচাইয়ের সময় SAN ব্যবহার করে।

~~~bash
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout shop.local.key \
  -out shop.local.crt \
  -subj "/CN=shop.local" \
  -addext "subjectAltName=DNS:shop.local"
~~~

Certificate ও private key থেকে Kubernetes TLS Secret তৈরি করো:

~~~bash
kubectl create secret tls shop-local-tls \
  --cert=shop.local.crt \
  --key=shop.local.key \
  -n ingress-lab
~~~

এবার Ingress manifest-এর `spec`-এর ভেতরে `rules`-এর পাশাপাশি এই TLS section যোগ করো:

~~~yaml
  tls:
    - hosts:
        - shop.local
      secretName: shop-local-tls
~~~

File update করে apply করো:

~~~bash
kubectl apply -f ingress.yaml
kubectl describe ingress applications -n ingress-lab
~~~

HTTPS request পরীক্ষা করো:

~~~bash
curl --cacert shop.local.crt \
  --resolve "shop.local:443:$(minikube ip)" \
  -i https://shop.local/
~~~

এখানে `--cacert shop.local.crt` দিয়ে client-কে এই self-signed certificate-টিকে trusted certificate হিসেবে গ্রহণ করতে বলছি। এতে certificate-এর SAN hostname-এর সঙ্গে মেলে কি না যাচাই বন্ধ হচ্ছে না। Production environment-এ trusted CA থেকে issue করা certificate ব্যবহার করতে হবে।

এই lab-এ TLS Traefik-এ terminate হচ্ছে। Traefik থেকে backend Service-এ request সাধারণত HTTP-তে যাচ্ছে। Backend পর্যন্ত encryption দরকার হলে সেটি আলাদা করে configure করতে হবে। TLS Secret-টি `ingress-lab` namespace-এ Ingress-এর একই namespace-এ তৈরি হয়েছে, কারণ Ingress cross-namespace Secret reference করতে পারে না।

## 9. Cleanup

এই lab-এর জন্য আলাদা Minikube profile তৈরি করেছিলে। তাই পুরো profile delete করলেই namespace, application, Traefik addon এবং cluster-level resource-গুলো মুছে যাবে:

~~~bash
rm -f shop.local.key shop.local.crt
minikube delete -p ingress-lab
kubectl config use-context minikube
kubectl config current-context
~~~

এটি default `minikube` profile বা অন্য Minikube profile মুছবে না। Profile delete করার পর `kubectl` context `ingress-lab`-কে refer করতে পারে, যদিও cluster আর নেই। তাই শেষে default `minikube` context-এ ফিরে যাচ্ছি।

## Troubleshooting

### Traefik Pod Ready হচ্ছে না

~~~bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik
kubectl describe pods -n kube-system -l app.kubernetes.io/name=traefik
kubectl logs -n kube-system -l app.kubernetes.io/name=traefik
~~~

Image pull বা resource issue আছে কি না Events ও logs-এ দেখো।

### Ingress address ফাঁকা

Local Minikube setup-এ Ingress status address ফাঁকা থাকতে পারে। `minikube ip` দিয়ে Node IP বের করে test করো। Status address ফাঁকা মানেই controller কাজ করছে না, এমন নয়।

### 404 response আসছে

- Request-এর Host header rule-এর hostname-এর সঙ্গে মেলে কি না দেখো।
- Path সঠিক কি না দেখো।
- `ingressClassName: traefik` আছে কি না যাচাই করো।
- Ingress backend Service name ও port ঠিক কি না দেখো।

### 503 বা backend unavailable

- Backend Deployment-এর Pod Ready কি না দেখো।
- Service selector Pod label-এর সঙ্গে match করছে কি না দেখো।
- EndpointSlice-এ ready endpoint আছে কি না দেখো।
- Traefik logs-এ backend service discovery error আছে কি না দেখো।

## নিজেকে যাচাই করো

1. Ingress resource তৈরি হলেই traffic route হয় না কেন?
2. Traefik controller এবং Ingress resource-এর কাজ কীভাবে আলাদা?
3. একই IP ও port-এ একাধিক hostname কীভাবে আলাদা application-এ যায়?
4. `/api` এবং `/` দুটোই request-এর সঙ্গে match করলে Kubernetes কীভাবে সঠিক path বেছে নেয়?
5. TLS Secret-এ কী থাকে এবং এটি কোন component ব্যবহার করে?
6. HTTPS controller-এ terminate হলে backend traffic স্বয়ংক্রিয়ভাবে HTTPS হয় কি?
7. Ingress controller unavailable হলে existing Service কি cluster-এর ভেতরে কাজ করা বন্ধ করবে?
