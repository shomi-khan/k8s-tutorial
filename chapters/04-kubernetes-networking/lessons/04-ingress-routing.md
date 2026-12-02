# Lesson 04.4: Ingress ও Ingress Controller

[← Networking Journey](../README.md) · [← External Traffic](03-external-traffic.md)

ByteBistro-তে Frontend, Backend API এবং Admin application আছে। প্রত্যেকটির জন্য আলাদা public LoadBalancer Service তৈরি করা যায়, কিন্তু এতে অনেক external load balancer ও public endpoint manage করতে হবে। আমাদের দরকার একটি shared HTTP entry point, যা hostname বা path দেখে request সঠিক application-এ পাঠাবে।

## Ingress কী?

**Ingress হলো Kubernetes API resource**, যেখানে HTTP/HTTPS request-এর routing rule লেখা হয়। যেমন:

- `shop.example.com/` → Frontend Service
- `shop.example.com/api` → Backend Service
- `admin.example.com/` → Admin Service

Ingress resource নিজে network packet receive করে না, reverse proxy চালায় না, rule execute-ও করে না। Rule বাস্তবায়নের জন্য **Ingress Controller** প্রয়োজন।

```mermaid
flowchart TD
  U["Browser"] --> EXT["External entry point"]
  EXT --> IC["Ingress Controller / Proxy"]
  IR["Ingress Resource: host + path"] -. "controller observes" .-> IC
  IC --> FS["Frontend Service"]
  IC --> BS["Backend Service"]
  IC --> AS["Admin Service"]
  FS --> FP["Frontend Pods"]
  BS --> BP["Backend Pods"]
  AS --> AP["Admin Pods"]
```

## Ingress Controller কী করে?

Ingress Controller হলো software/controller, যা Ingress resource observe করে এবং rule অনুযায়ী proxy/data plane configure করে। NGINX, Traefik, HAProxy, Envoy-ভিত্তিক implementation আছে। Annotation ও advanced feature controller-specific।

- **Ingress Resource:** কী routing চাই, সেই declarative rule।
- **Ingress Controller:** rule observe করে proxy configuration তৈরি/পরিচালনা করে।
- **Proxy/Data plane:** request receive করে backend-এ forward করে।

Ingress resource apply করলেই controller install হয় না। Controller না থাকলে resource API Server-এ থাকতে পারে, কিন্তু request route হবে না।

## Controller-কে বাইরে থেকে কে পাবে?

Ingress Controller-ও Kubernetes-এ চলা workload। বাইরের request তার কাছে পৌঁছানোর জন্য একটি network entry point দরকার। সাধারণত Controller Pod-গুলোকে Service দিয়ে expose করা হয়, যেমন `NodePort` বা `LoadBalancer` Service। তবে সব installation একই পদ্ধতি ব্যবহার করে না; কিছু setup-এ `hostPort` বা `hostNetwork` দিয়ে Node-এর port-এ সরাসরি bind করা হয়। এই chapter-এর Traefik lab-এ Minikube addon `hostPort` ব্যবহার করবে।

```mermaid
flowchart TD
  U["Browser"] --> DNS["Public DNS"]
  DNS --> LB["Cloud Load Balancer"]
  LB --> ICS["Ingress Controller Service<br/>type: LoadBalancer"]
  ICS --> ICP["Ingress Controller Pods"]
  IR["Ingress Resource"] -. "rules configure" .-> ICP
  ICP --> APP["Application Service<br/>usually ClusterIP"]
  APP --> POD["Application Pods"]
```

এখানে দুটি Service-এর ভূমিকা আলাদা:

1. **Controller-এর সামনে LoadBalancer Service:** Internet থেকে shared Ingress Controller-এ traffic পৌঁছায়।
2. **Application backend Service:** Controller-কে application Pod-গুলোর stable endpoint দেয়; সাধারণত ClusterIP।

একটি external LB shared controller-এ traffic পাঠায়; controller host/path অনুযায়ী অনেক internal Service-এ route করে। তাই প্রতিটি application-এর জন্য আলাদা LB প্রয়োজন হয় না।

## End-to-end request journey

```mermaid
sequenceDiagram
  participant B as Browser
  participant DNS as Public DNS
  participant LB as Cloud Load Balancer
  participant T as Node / Pod target
  participant IC as Ingress Controller
  participant S as Backend Service
  participant P as Backend Pod
  B->>DNS: Resolve shop.example.com
  DNS-->>B: External LB address
  B->>LB: HTTPS + Host + Path
  LB->>T: Forward to configured target
  T->>IC: Deliver traffic
  IC->>IC: Match host/path rule
  IC->>S: Forward to backend
  S->>P: Select eligible endpoint
```

Node target architecture-এ target হলো Node IP:NodePort। Cloud LB সরাসরি Pod IP target করলে NodePort step বাদ যায়। কিছু Controller EndpointSlice দেখে Pod IP-তে সরাসরি proxy করে; exact packet path implementation অনুযায়ী বদলাতে পারে।

## Ingress rule-এর উদাহরণ

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bytebistro
  namespace: app
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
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
```

এখানে `ingressClassName` নির্দিষ্ট করে কোন IngressClass-এর Controller resource handle করবে। IngressClass cluster-scoped resource; এটি Ingress rule-কে নির্দিষ্ট controller implementation-এর সঙ্গে যুক্ত করে। `/api` Backend-এ যায়, `/` Frontend-এ। `Prefix` matching path element অনুযায়ী হয়; `/api` rule `/apix`-কে match করে না। একই request একাধিক path rule-এর সঙ্গে match করলে সবচেয়ে দীর্ঘ matching path বেছে নেওয়া হয়। একই length হলে `Exact` match, `Prefix`-এর চেয়ে অগ্রাধিকার পায়।

## TLS termination

Ingress Controller HTTPS request receive করে TLS terminate করতে পারে। Certificate ও private key Kubernetes TLS Secret-এ রাখা হয় এবং Ingress-এর `spec.tls` সেই Secret reference করে। TLS Secret-টি Ingress resource-এর একই Namespace-এ থাকতে হবে। Controller client-এর সঙ্গে HTTPS session শেষ করে backend-এ HTTP বা HTTPS ব্যবহার করতে পারে, configuration অনুযায়ী।

Browser HTTPS ব্যবহার করেছে মানেই Controller থেকে Pod পর্যন্তও HTTPS, এমন নয়। Backend connection-ও encrypt করতে হলে সেটি আলাদাভাবে configure করতে হবে।

## Ingress বনাম Gateway API

Ingress API মূলত HTTP/HTTPS routing-এর abstraction; arbitrary TCP/UDP application expose করার general-purpose API নয়। এটি সহজ host/path routing দেয়, কিন্তু advanced traffic management-এর সব use case-এর জন্য যথেষ্ট expressive নয়। Gateway API-তে GatewayClass, Gateway ও HTTPRoute-এর মতো resource আছে। Ingress API frozen, কিন্তু removed নয়। এই tutorial-এ আগে Ingress-এর mental model পরিষ্কার করব, তারপর Gateway API-এর সঙ্গে এর পার্থক্য ও Gateway API কেন আরও বিস্তৃত routing model দেয়, তা দেখব।

## নিজেকে যাচাই করো

1. Ingress Resource তৈরি করলেই traffic route হয় না কেন?
2. Ingress Controller-এর কাজ কী?
3. Controller-এর LoadBalancer Service এবং application Service-এর পার্থক্য কী?
4. একটি external LB কীভাবে একাধিক application-এর entry point হতে পারে?
5. Cloud LB সরাসরি Pod IP target করলে NodePort hop কেন লাগে না?
6. TLS Controller-এ terminate হলে backend encryption সম্পর্কে কী নিশ্চিত হওয়া যায়?
7. Ingress ও Gateway API-এর সম্পর্ক কী?
