# Chapter 04: Kubernetes Networking

> Chapter 02-তে আমরা Pod তৈরি করেছি, Chapter 03-তে Deployment দিয়ে একাধিক Pod চালানো ও replace করা শিখেছি। কিন্তু Pod তৈরি ও delete হতে পারে, replica বাড়তে বা কমতে পারে, এমনকি Pod-এর IP-ও বদলে যেতে পারে। তাহলে application-এর একটি অংশ অন্য অংশকে নির্ভরযোগ্যভাবে খুঁজে পাবে কীভাবে? আর cluster-এর বাইরের একজন user কীভাবে application-এ পৌঁছাবে?

[← Tutorial home](../../README.md) · [Chapter 03: Workloads](../03-workloads/README.md)

## এই অধ্যায়ে কী শিখবে

- Pod কীভাবে IP পায়, CNI কী করে এবং NetworkPolicy দিয়ে Pod traffic কীভাবে নিয়ন্ত্রণ করা যায়।
- Kubernetes Service কেন দরকার এবং selector কীভাবে Pod-কে Service-এর সঙ্গে যুক্ত করে।
- EndpointSlice কীভাবে Service-এর backend Pod-গুলোর তথ্য ধরে রাখে।
- ClusterIP, NodePort এবং LoadBalancer কখন ব্যবহার করা হয় এবং তাদের trade-off কী।
- Kubernetes DNS কীভাবে Service-কে name দিয়ে খুঁজে পেতে সাহায্য করে।
- Ingress resource ও Ingress Controller-এর পার্থক্য কী।
- Host-based routing, path-based routing এবং TLS termination কীভাবে কাজ করে।
- Ingress API-এর সীমাবদ্ধতা এবং Gateway API-এর resource model কীভাবে আলাদা।

## 1. Lab Environment: Docker, Minikube ও kubectl

এই chapter-এর Networking lab চালাতে হলে তোমার computer-এ একটি local Kubernetes cluster দরকার। আমরা আগের chapter-গুলোর মতো এখানেও **Minikube with Docker driver** ব্যবহার করব। প্রথমবার Kubernetes শিখতে গিয়ে Docker, Minikube এবং kubectl-কে একই ধরনের tool মনে হতে পারে। কিন্তু এদের দায়িত্ব আলাদা।

- **Docker Engine:** Minikube-এর Docker driver local Kubernetes Node চালানোর জন্য Docker দিয়ে একটি container তৈরি ও পরিচালনা করে। এই container-টি Kubernetes Node হিসেবে কাজ করে। Docker এখানে Kubernetes cluster বা Pod নিজে manage করছে না।
- **Minikube:** তোমার computer-এ local Kubernetes cluster তৈরি, start, stop এবং delete করে। এই chapter-এ Minikube cluster-এর ভেতরেই Service, Ingress এবং অন্য Networking resource তৈরি করব।
- **kubectl:** Kubernetes API Server-এর সঙ্গে কথা বলার command-line client। `kubectl get`, `kubectl apply` বা `kubectl describe` চালালে এটি API Server-এ request পাঠায়। Cluster-এর resource তৈরি বা পরিচালনার কাজ Kubernetes-এর control plane ও node component-গুলো করে, kubectl নিজে নয়।

### তিনটি tool কীভাবে একসঙ্গে কাজ করে?

~~~mermaid
flowchart TB
    YOU["তুমি / Terminal"] --> K["kubectl"]
    K -->|"Kubernetes API request"| API["Kubernetes API Server"]
    MINI["Minikube"] -->|"Docker driver দিয়ে Node container তৈরি করে"| DOCKER["Docker Engine"]
    DOCKER --> NODE["Minikube Node container"]
    NODE --- API
    API --> CONTROL["Kubernetes control plane"]
    CONTROL --> KUBELET["Node-এর kubelet"]
    KUBELET --> RUNTIME["Container runtime, সাধারণত containerd"]
    RUNTIME --> POD["তোমার application Pod"]
~~~

এখানে Docker ও Minikube মিলে local Node চালানোর ব্যবস্থা করে; আর kubectl cluster-এর API-তে command পাঠায়। Node-এর ভেতরে kubelet container runtime-এর সঙ্গে কাজ করে application Pod চালায়। তাই Docker install থাকলেই Kubernetes পাওয়া যায় না, আবার kubectl install থাকলেই cluster চালু হয়ে যায় না।

### Lab শুরু করার আগে

এই chapter-এর lab-গুলোর জন্য প্রয়োজন:

1. Docker Engine বা Docker Desktop install করা এবং Docker daemon চালু থাকা।
2. Minikube install করা।
3. kubectl install করা। Minikube-এর bundled kubectl ব্যবহার করতে চাইলে standalone installation বাধ্যতামূলক নয়, তবে এই tutorial-এ command-গুলো `kubectl` ধরে লেখা।
4. Minikube cluster চালু থাকা।

প্রথমবার cluster তৈরি বা চালু করতে:

~~~bash
minikube start --driver=docker
~~~

তারপর তিনটি জিনিস যাচাই করো:

~~~bash
docker info
minikube status
kubectl config current-context
kubectl get nodes
~~~

`kubectl config current-context`-এর output `minikube` হওয়া উচিত এবং `kubectl get nodes`-এ Node-এর status `Ready` দেখা উচিত। অন্য context active থাকলে:

~~~bash
kubectl config use-context minikube
~~~

কোনো tool install করা না থাকলে বা Docker/Minikube setup করতে সমস্যা হলে Chapter 00-এর [Lab Environment: Docker, Minikube ও kubectl](../00-kubernetes-foundation/README.md#lab-environment-docker-minikube-ও-kubectl-একসঙ্গে-কীভাবে-কাজ-করে) section-এ installation ও setup-এর বিস্তারিত নির্দেশনা দেখো। এই chapter-এ আমরা সেই একই environment ব্যবহার করছি, নতুন কোনো Kubernetes distribution নয়।

---

## 2. Networking-এর সমস্যাটা কোথা থেকে আসে?

ধরো, তোমার application-এর তিনটি component আছে: Frontend browser থেকে request নেয়, Backend API business logic চালায়, আর Database data সংরক্ষণ করে। Application বড় হলে এদের আলাদা workload হিসেবে চালানো স্বাভাবিক। এতে প্রত্যেকটিকে আলাদাভাবে scale, update এবং recover করা যায়।

এখন Backend-কে Frontend-এর request নিতে হবে। কিন্তু Deployment-এর Pod সংখ্যা বদলাতে পারে। কোনো Pod delete হলে তার জায়গায় নতুন Pod তৈরি হয়, যার IP আগেরটির মতো নাও হতে পারে। Frontend যদি একটি নির্দিষ্ট Pod IP configuration-এ লিখে রাখে, তাহলে Pod বদলালেই যোগাযোগ ভেঙে যেতে পারে।

সমস্যাটি তাই শুধু Pod-কে network-এ যুক্ত করা নয়। আমাদের এমন ব্যবস্থা দরকার যা Pod-গুলোর মধ্যে যোগাযোগ সম্ভব করে, Pod বদলালেও stable address দেয়, cluster-এর ভেতরে Service discover করতে সাহায্য করে এবং বাইরের traffic-কে সঠিক application-এ পৌঁছে দেয়।

## 3. Kubernetes Networking-এর mental model

একটি request-এর পুরো যাত্রাকে কয়েকটি স্তরে ভাবো:

~~~mermaid
flowchart TD
    USER["Browser / External Client"] --> ENTRY["Cluster Entry Point"]
    ENTRY --> ROUTE["Ingress / Gateway routing"]
    ROUTE --> SVC["Service: stable virtual endpoint"]
    SVC --> DP["Service data plane"]
    EPS["EndpointSlice: backend endpoint data"] -. "informs" .-> DP
    DP --> POD["Application Pod"]
~~~

- **Pod network** Pod-কে network identity দেয় এবং Pod-গুলোর মধ্যে যোগাযোগ সম্ভব করে।
- **Service** পরিবর্তনশীল Pod-এর সামনে stable endpoint তৈরি করে।
- **DNS** Service-কে IP address মুখস্থ না করেও name দিয়ে খুঁজে পেতে সাহায্য করে।
- **Ingress Controller বা Gateway Controller** বাইরের request গ্রহণ করে host, path বা অন্য routing rule অনুযায়ী Service-এ পাঠায়।

Ingress, Service এবং Pod একই জিনিসের তিনটি নাম নয়। তারা request journey-র ভিন্ন স্তরে কাজ করে।

## 4. Pod Networking: Pod-গুলোর মধ্যে যোগাযোগ

Kubernetes networking model-এর একটি মৌলিক প্রত্যাশা হলো, একটি Pod অন্য Pod-এর সঙ্গে যোগাযোগ করতে পারবে, এমনকি তারা আলাদা Node-এ থাকলেও। সাধারণত Pod-কে একটি cluster-routable IP দেওয়া হয়। একই Pod-এর container-গুলো network namespace share করে, তাই তারা একই Pod IP ব্যবহার করে।

কিন্তু Kubernetes প্রতিটি environment-এ network interface তৈরি বা packet route করার একটিমাত্র implementation বেছে দেয় না। এই কাজের জন্য cluster-এ Container Network Interface বা **CNI plugin** ব্যবহৃত হয়।

### CNI কী করে?

CNI (Container Network Interface) container runtime ও network plugin-এর মধ্যে network setup-এর interface specification এবং সংশ্লিষ্ট plugin ecosystem। Kubernetes নিজে Pod-এর network interface বা IP allocation-এর implementation নির্ধারণ করে না। Cluster-এ ব্যবহৃত CNI plugin/runtime integration Pod sandbox তৈরি হওয়ার সময় network interface, IP এবং প্রয়োজনীয় routing/overlay setup করে। কোন plugin কীভাবে কাজ করবে, তা implementation অনুযায়ী আলাদা।

~~~mermaid
flowchart LR
    API["Kubernetes schedules Pod"] --> KUBELET["kubelet on Node"]
    KUBELET --> RUNTIME["Container Runtime"]
    RUNTIME --> CNI["CNI plugin"]
    CNI --> NETNS["Pod network namespace"]
    CNI --> IP["Pod receives an IP"]
    IP --> ROUTE["Cluster network routes traffic"]
~~~

এখানে kubelet Node-এ Pod lifecycle পরিচালনা করে। CRI-compatible container runtime Pod sandbox তৈরি করার সময় CNI plugin-এর মাধ্যমে network setup করায়। CNI Pod network তৈরি ও সংযুক্ত করার কাজ করে; Kubernetes Service তৈরি করা বা HTTP path routing করা তার দায়িত্ব নয়।

### NetworkPolicy: কোন Pod কার সঙ্গে কথা বলতে পারবে?

Pod network তৈরি হলেই network traffic স্বয়ংক্রিয়ভাবে secure বা isolated হয়ে যায় না। কোনো Pod-এর জন্য প্রযোজ্য NetworkPolicy না থাকলে Kubernetes-এর সাধারণ model-এ তার ingress ও egress traffic isolated নয়। **NetworkPolicy** resource দিয়ে Pod selector, namespace selector, IP block, protocol ও port ব্যবহার করে traffic সীমিত করা যায়। Ingress ও egress isolation আলাদাভাবে কার্যকর হয়; একাধিক matching policy-র allowed traffic additive, অর্থাৎ সব matching policy-র অনুমোদিত traffic একত্রে গণ্য হয়।

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: app
spec:
  podSelector: {}
  policyTypes:
    - Ingress
~~~

এই উদাহরণটি `app` namespace-এর সব Pod-কে ingress-এর জন্য isolate করে এবং কোনো ingress allow rule না থাকায় তাদের কাছে ingress traffic allow করবে না। এটি egress traffic block করে না। এটি কার্যকর হতে cluster-এর network plugin-কে NetworkPolicy enforcement support করতে হবে।

একটি গুরুত্বপূর্ণ বিষয়: NetworkPolicy resource API Server-এ তৈরি হলেই enforcement হবে না। Cluster-এর network plugin-কে NetworkPolicy support করতে হবে। Plugin support না করলে resource তৈরি হলেও traffic block নাও হতে পারে। তাই CNI নির্বাচন করার সময় NetworkPolicy support-ও যাচাই করতে হয়। এই উদাহরণটি শুধু বোঝার জন্য, lab namespace-এ apply করার নির্দেশ নয়।

Ingress ও egress policy আলাদা করে বুঝতে হবে। Source Pod-এর egress policy এবং destination Pod-এর ingress policy দুটোই connection allow করতে হবে। কোনো একটি দিক deny করলে connection হবে না। একাধিক matching NetworkPolicy একই direction-এর জন্য যে traffic allow করে, সেগুলোর union-ই effective allow list। তাই একটি policy-কে আরেকটি policy-র পরে লিখে override করা যায় না।

### একই Node বনাম আলাদা Node

দুটি Pod একই Node-এ থাকলে তাদের packet একই Node-এর networking stack-এর মধ্য দিয়ে যেতে পারে। Pod দুটি আলাদা Node-এ থাকলে cluster network-কে Node-গুলোর মধ্যে packet পৌঁছে দিতে হয়। CNI implementation অনুযায়ী এটি routed network, overlay tunnel অথবা অন্য পদ্ধতিতে হতে পারে।

~~~mermaid
flowchart TB
    subgraph NODE_A["Node A"]
      PA["Pod A<br/>10.244.1.10"]
      CNI_A["Node A networking"]
      PA --- CNI_A
    end
    subgraph NODE_B["Node B"]
      PB["Pod B<br/>10.244.2.20"]
      CNI_B["Node B networking"]
      PB --- CNI_B
    end
    CNI_A <-->|"Cluster network"| CNI_B
~~~

Diagram-এর IP-গুলো উদাহরণ মাত্র। তোমার Minikube cluster-এ Pod CIDR ও IP আলাদা হতে পারে। Pod IP Pod-এর lifecycle-এর সঙ্গে যুক্ত। Pod recreate হলে IP বদলাতে পারে। তাই application configuration-এ Pod IP hard-code করে দেওয়া সাধারণত ভালো design নয়।

## 5. Service: পরিবর্তনশীল Pod-এর সামনে স্থায়ী ঠিকানা

ধরো, Backend Deployment-এর তিনটি Pod চলছে। Frontend-কে প্রতিবার নতুন Pod তৈরি হলে তার IP খুঁজে configuration update করতে হলে system fragile হয়ে যাবে।

Kubernetes **Service** দিয়ে এই সমস্যার সমাধান করে। সাধারণ ClusterIP Service একটি stable virtual IP এবং DNS name দেয়। Service-এর selector matching label-যুক্ত Pod-গুলোকে backend হিসেবে নির্বাচন করে। Pod বদলালেও Service-এর নাম ও ClusterIP সাধারণত বদলায় না। তবে Headless Service (`clusterIP: None`) virtual ClusterIP দেয় না; সেটির DNS behavior-ও আলাদা।

~~~mermaid
flowchart TD
    CLIENT["Frontend Pod"] -->|"backend:8080"| SVC["Service: backend<br/>ClusterIP: stable"]
    SVC --> DP["Service data plane"]
    EPS["EndpointSlice<br/>backend endpoint information"] -. "endpoint updates" .-> DP
    DP --> P1["Backend Pod A"]
    DP --> P2["Backend Pod B"]
    DP --> P3["Backend Pod C"]
~~~

Frontend জানে শুধু `http://backend:8080`; তাকে Pod A, B বা C-এর IP জানতে হয় না। Backend Pod replace হলে controller-গুলো EndpointSlice-এর backend list update করে। Service-এর stable address অপরিবর্তিত থাকে।

### Service কীভাবে Pod খুঁজে পায়?

Service-এর `spec.selector` এবং Pod-এর `metadata.labels` match করে। যেমন Service-এর selector যদি `app: backend` হয়, তাহলে `app=backend` label-যুক্ত Pod-গুলো তার eligible backend হতে পারে।

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
    - name: http
      port: 8080
      targetPort: 3000
  type: ClusterIP
~~~

এখানে `port` হলো Service-এর port, অন্য workload এই port-এ connect করবে। `targetPort` হলো নির্বাচিত Pod-এর container যে port-এ listen করছে। Service port 8080 হলেও Pod-এর application port 3000 হতে পারে। Client Service-এর 8080-এ connect করবে; traffic Pod-এর 3000-এ যাবে।

### EndpointSlice: Service-এর backend তালিকা

Service selector match করে কোন Pod-গুলো backend হতে পারে, Kubernetes তা EndpointSlice resource-এ প্রকাশ করে। একটি বড় Service-এর endpoint একাধিক EndpointSlice-এ ভাগ হতে পারে। Selector-বিহীন Service-ও থাকতে পারে; সেক্ষেত্রে endpoint নিজে manage করতে হয় এবং EndpointSlice তৈরি/পরিচালনার নিয়ম আলাদা।

~~~mermaid
sequenceDiagram
    participant P as Pod
    participant API as API Server
    participant EP as EndpointSlice Controller
    participant DP as Service data plane
    P->>API: Pod labels / readiness change
    API-->>EP: Pod ও Service state change
    EP->>API: EndpointSlice create / update
    API-->>DP: Service ও EndpointSlice state
    Note over DP: Data plane configures traffic forwarding
~~~

Service object নিজে application process চালায় না। EndpointSlice backend-গুলোর তথ্য প্রকাশ করে, এটি packet চলাচলের মাঝখানে থাকা network hop নয়। Cluster-এর data plane, যেমন kube-proxy অথবা eBPF-ভিত্তিক replacement implementation, Service ও EndpointSlice-এর তথ্য ব্যবহার করে traffic সঠিক Pod-এ পাঠাতে সাহায্য করে। সব cluster-এ kube-proxy থাকতেই হবে এমন নয়।

কোনো Pod label match করলেই সেটি সবসময় traffic নেওয়ার উপযুক্ত, এমন নয়। Readiness probe configure করা থাকলে Pod Ready না হওয়া পর্যন্ত সাধারণত সেটিকে Service traffic-এর eligible endpoint হিসেবে ব্যবহার করা হয় না। Readiness probe নিয়ে Chapter 08-এ বিস্তারিত শিখব।

## 6. Service-এর ধরন: কোন traffic কোথা থেকে আসবে?

Service type মূলত ঠিক করে Service-এ কোন network scope থেকে পৌঁছানো যাবে।

### ClusterIP

ClusterIP হলো default Service type। এটি cluster-এর ভেতরে stable virtual IP দেয়। একই cluster-এর অন্য Pod বা workload Service DNS name ব্যবহার করে connect করতে পারে। Internal API বা database-এর জন্য সাধারণত এই ধরনের exposure যথেষ্ট।

### NodePort

NodePort cluster-এর প্রতিটি Node-এর একটি নির্দিষ্ট port-এ Service expose করে। বাইরের client Node-এর IP এবং ওই port ব্যবহার করে Service-এ পৌঁছাতে পারে।

~~~mermaid
flowchart LR
    CLIENT["External Client"] -->|"NodeIP:NodePort"| NODE["Kubernetes Node"]
    NODE --> SVC["Service"]
    SVC --> PODS["Backend Pods"]
~~~

NodePort-এর default port range সাধারণত 30000-32767। Cluster configuration অনুযায়ী range বদলানো সম্ভব। NodePort নিজে DNS, hostname-based routing বা TLS management দেয় না।

### LoadBalancer

LoadBalancer type Service external load balancer provision করার জন্য cluster environment-এর implementation/controller integration-এর ওপর নির্ভর করে। Cloud environment-এ সংশ্লিষ্ট controller external load balancer তৈরি বা configure করতে পারে। Local Minikube environment-এ cloud load-balancer integration না থাকলে `EXTERNAL-IP` Pending থাকতে পারে। Minikube-এর `minikube tunnel` local LoadBalancer Service পরীক্ষা করতে সাহায্য করে।

| Type | কে access করতে পারে? | সাধারণ ব্যবহার |
|---|---|---|
| ClusterIP | Cluster-এর ভেতরের client | Internal API, database, service-to-service traffic |
| NodePort | Node IP ও নির্দিষ্ট port-এ পৌঁছাতে পারে এমন client | Lab, development বা external load balancer-এর backend |
| LoadBalancer | Environment-provided external address দিয়ে client | Cloud-এ externally exposed Service |

এগুলো একে অন্যের replacement নয়। ClusterIP internal endpoint, NodePort Node-level port exposure, আর LoadBalancer external load-balancer integration। Ingress Controller সাধারণত নিজেও কোনো Service-এর মাধ্যমে বাইরে থেকে traffic গ্রহণ করে।

Minikube-এ LoadBalancer Service পরীক্ষা করতে চাইলে একটি terminal-এ `minikube tunnel` চালিয়ে রাখতে হয়। Tunnel চালু থাকা অবস্থায় অন্য terminal থেকে Service-এর `EXTERNAL-IP` দেখে সেই address-এ request পাঠানো যায়। Tunnel বন্ধ করলে তৈরি করা host route-ও সরে যায়।

## 7. DNS: IP মনে না রেখে Service-এর নাম ব্যবহার

একটি cluster-এর মধ্যে Service তৈরি হলে Kubernetes DNS সাধারণত তার জন্য DNS record তৈরি করে। একই namespace-এর Pod সাধারণত শুধু Service name ব্যবহার করতে পারে। অন্য namespace থেকে পুরো নাম ব্যবহার করা যায়:

`<service-name>.<namespace>.svc.cluster.local`

উদাহরণ: একই namespace-এ `http://backend:8080`, অন্য namespace থেকে `http://backend.payments.svc.cluster.local:8080`। সাধারণ ClusterIP Service-এর DNS record সাধারণত Service-এর ClusterIP resolve করে। Headless Service-এ `clusterIP: None` থাকলে DNS backend Pod-এর এক বা একাধিক IP return করতে পারে, কারণ সেখানে virtual ClusterIP থাকে না।

~~~mermaid
sequenceDiagram
    participant APP as Application Pod
    participant DNS as Cluster DNS
    participant SVC as Service
    APP->>DNS: backend.payments.svc.cluster.local?
    DNS-->>APP: Service ClusterIP
    APP->>SVC: Connect to ClusterIP:8080
    Note over APP,SVC: Service data plane forwards to an eligible endpoint
~~~

DNS Service-এর নাম resolve করতে সাহায্য করে। DNS নিজে request-কে Pod-এ proxy করে না। DNS থেকে পাওয়া Service IP-তে application connect করার পর Service data plane traffic backend endpoint-এ পাঠায়।

~~~bash
kubectl get services
kubectl get pods -n kube-system
kubectl get svc kube-dns -n kube-system
~~~

Cluster DNS implementation সাধারণত CoreDNS, তবে distribution অনুযায়ী deployment details ভিন্ন হতে পারে।

## 8. Service-এর বাইরে HTTP traffic expose করা

এখন পর্যন্ত আমরা cluster-এর ভেতরের communication দেখেছি। কিন্তু browser থেকে `https://shop.example.com` request এলে সেটি কীভাবে cluster-এর ভেতরের frontend Pod-এ পৌঁছাবে?

একটি Service-কে NodePort বা LoadBalancer দিয়ে expose করা যায়। কিন্তু প্রতিটি application-এর জন্য আলাদা external endpoint তৈরি করা সবসময় সুবিধাজনক নয়। অনেক application একই external IP ও port ব্যবহার করে hostname বা URL path অনুযায়ী traffic ভাগ করতে চায়।

| Incoming request | Backend Service |
|---|---|
| `shop.example.com/` | frontend |
| `shop.example.com/api` | backend |
| `admin.example.com/` | admin |

এই ধরনের HTTP/HTTPS routing-এর জন্য Kubernetes-এ Ingress API রয়েছে।

## 9. Ingress: HTTP/HTTPS routing-এর নিয়ম

**Ingress** হলো Kubernetes API resource, যেখানে বাইরের HTTP/HTTPS request কোন host বা path match করলে কোন Service-এ যাবে, তা declare করা হয়।

Ingress resource নিজে কোনো reverse proxy বা load balancer নয়। এটি routing rules-এর declarative description মাত্র।

~~~mermaid
flowchart LR
    CLIENT["Browser"] --> CTRL["Ingress Controller<br/>Reverse proxy / data plane"]
    RULE["Ingress resource<br/>Host + Path rules"] -. watched by .-> CTRL
    CTRL --> S1["frontend Service"]
    CTRL --> S2["backend Service"]
    S1 --> P1["Frontend Pods"]
    S2 --> P2["Backend Pods"]
~~~

Ingress resource-এ rule লিখলে controller সেটি observe করে এবং নিজের data plane-এ routing configuration তৈরি করে। Cluster-এ উপযুক্ত Ingress Controller না থাকলে Ingress resource তৈরি হলেও traffic route হবে না।

### Ingress Controller কী করে?

Ingress Controller সাধারণত cluster-এর ভেতরে চলা proxy বা load-balancing implementation। এটি Kubernetes API watch করে Ingress এবং সংশ্লিষ্ট Service, Secret ও endpoint information থেকে নিজের data plane-এর configuration তৈরি করে। Incoming request এলে controller host, path, TLS এবং implementation-specific configuration অনুযায়ী backend Service বা তার endpoint-এ traffic পাঠায়।

Ingress API standard rule নির্ধারণ করে, কিন্তু controller implementation অনুযায়ী কিছু behavior ও annotation আলাদা হতে পারে। তাই কোনো controller-এর specific annotation অন্য controller-এ একইভাবে কাজ করবে ধরে নেওয়া যাবে না। Ingress resource-এর backend Service reference একই namespace-এ থাকতে হয়; অন্য namespace-এর Service সরাসরি reference করা যায় না।

### IngressClass কেন আছে?

একটি cluster-এ একাধিক Ingress Controller থাকতে পারে। `IngressClass` বলে দেয় কোন controller একটি Ingress resource handle করবে। Ingress-এর `spec.ingressClassName` field দিয়ে class নির্বাচন করা হয়।

### Host-based routing

একই IP ও port-এ request আসতে পারে, কিন্তু HTTP Host header আলাদা হতে পারে। Host-based routing-এ hostname দেখে backend বেছে নেওয়া হয়।

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
spec:
  ingressClassName: traefik
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin
                port:
                  number: 80
~~~

### Path-based routing

একই hostname-এর ভিন্ন path-কে ভিন্ন Service-এ পাঠানো যায়। যেমন `/api` backend-এ এবং `/` frontend-এ যাবে।

~~~yaml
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
                number: 8080
        - path: /
          pathType: Prefix
          backend:
            service:
              name: frontend
              port:
                number: 80
~~~

`pathType: Prefix` path-এর prefix match করে। Kubernetes Ingress-এর `Exact` এবং `Prefix` path type-এর matching rule নির্দিষ্ট; এগুলো controller-specific regular expression নয়। একই request একাধিক rule match করলে longest matching path অগ্রাধিকার পায়; tie হলে Exact match অগ্রাধিকার পায়।

## 10. TLS: HTTPS কোথায় terminate হয়?

HTTPS request-এ client ও server-এর মধ্যে TLS handshake হয়। Ingress Controller TLS terminate করলে browser থেকে controller পর্যন্ত connection encrypted থাকে। Controller certificate ব্যবহার করে request decrypt করে এবং backend Service-এ সাধারণত HTTP request পাঠায়, যদি আলাদা করে backend TLS configure না করা হয়।

~~~mermaid
flowchart LR
    B["Browser"] -->|"HTTPS / TLS"| IC["Ingress Controller<br/>TLS termination"]
    SECRET["Kubernetes TLS Secret<br/>certificate + private key"] --> IC
    IC -->|"HTTP by default"| SVC["Backend Service"]
    SVC --> POD["Application Pod"]
~~~

Ingress-এর `spec.tls` field-এ host এবং Kubernetes TLS Secret-এর নাম দেওয়া হয়। Secret-এর type সাধারণত `kubernetes.io/tls`। Secret-এ certificate ও private key থাকে।

~~~yaml
spec:
  tls:
    - hosts:
        - shop.example.com
      secretName: shop-example-tls
~~~

এটি শুধু certificate কোথায় পাওয়া যাবে তা ঘোষণা করে। TLS termination-এর বাস্তব behavior Ingress Controller-এর implementation ও configuration-এর ওপর নির্ভর করে। Controller থেকে backend পর্যন্ত traffic-ও encrypted করতে চাইলে backend TLS আলাদাভাবে configure করতে হবে।

**Security note:** TLS Secret-এর private key sensitive credential-এর মতো সুরক্ষিত রাখতে হবে। Secret তৈরি করলেই encryption-at-rest, access control বা certificate renewal স্বয়ংক্রিয়ভাবে সমাধান হয় না।

## 11. Ingress এবং Gateway API: দুটিকে এক করে ফেলো না

Ingress API stable এবং Kubernetes-এ থাকবে, কিন্তু এর feature development frozen। Kubernetes project-এর Ingress API সরিয়ে ফেলার পরিকল্পনা নেই; নতুন feature development Gateway API-তে এগোচ্ছে। তাই existing cluster বোঝার জন্য Ingress শেখা জরুরি, আর নতুন traffic-management design মূল্যায়নের সময় Gateway API-ও বিবেচনা করা উচিত।

### Gateway API কেন এসেছে?

Ingress-এর resource model তুলনামূলকভাবে ছোট। অনেক advanced behavior controller-specific annotation দিয়ে configure করা হয়। এতে এক controller থেকে অন্য controller-এ migration কঠিন হতে পারে, এবং cluster operator ও application developer-এর responsibility আলাদা করে প্রকাশ করা কঠিন হয়।

Gateway API role-oriented resource model ব্যবহার করে:

| Resource | দায়িত্ব |
|---|---|
| GatewayClass | কোন controller Gateway পরিচালনা করবে তা নির্ধারণ |
| Gateway | Traffic entry point, listener ও allowed route policy ঘোষণা |
| HTTPRoute | Host, path ও HTTP rule অনুযায়ী Service-এ traffic route |
| GRPCRoute | gRPC method ও service অনুযায়ী gRPC traffic route |

~~~mermaid
flowchart TD
    GC["GatewayClass<br/>Which controller?"] --> GW["Gateway<br/>Listeners / entry point"]
    GW --> HR["HTTPRoute<br/>Host + Path + Rules"]
    HR --> SVC["Kubernetes Service"]
    SVC --> POD["Application Pods"]
~~~

Ingress-এর সঙ্গে ধারণাগত মিল থাকলেও resource structure এক নয়। Ingress-এ একটি resource-এ host/path routing rule লেখা হয়। Gateway API-তে infrastructure বা cluster operator GatewayClass/Gateway পরিচালনা করতে পারে, আর application team HTTPRoute তৈরি করতে পারে। Gateway-এর listener নির্ধারণ করে কোন port ও protocol-এ traffic গ্রহণ হবে। Route attachment policy দিয়ে কোন namespace বা route Gateway-তে যুক্ত হতে পারবে, তা নিয়ন্ত্রণ করা যায়।

Gateway API একটি add-on API family; Gateway API resource ব্যবহার করতে CRD এবং compatible Gateway Controller প্রয়োজন। শুধু CRD install করলে traffic handle হবে না।

এই chapter-এ আমরা Ingress-এর standard resource model ও বাস্তব request flow হাতে-কলমে পরীক্ষা করব। Gateway API-র resource model ও Ingress-এর পার্থক্যও বুঝব। Gateway API-র production-grade implementation, policy এবং advanced traffic management-এর জন্য পরবর্তী সময়ে আলাদা advanced lab যোগ করা যেতে পারে।

## 12. Hands-on Labs

এই chapter-এর lab-গুলো Minikube-এর একই local cluster ব্যবহার করবে। Lab শুরু করার আগে:

~~~bash
kubectl config current-context
minikube status
kubectl get nodes
~~~

Active context `minikube` হতে হবে এবং Node Ready থাকতে হবে। অন্য context active থাকলে `kubectl config use-context minikube` চালাও।

### Lab 04.1: Service, EndpointSlice ও DNS

[Lab 04.1: Service discovery](labs/01-service-discovery.md)

এই lab-এ তুমি Deployment তৈরি করবে, ClusterIP Service দিয়ে stable endpoint বানাবে, EndpointSlice inspect করবে, temporary client Pod থেকে DNS lookup ও request পাঠাবে, Pod replace হলে endpoint update দেখবে এবং NodePort দিয়ে Minikube থেকে access করবে।

### Lab 04.2: Ingress দিয়ে host ও path routing

[Lab 04.2: Ingress routing with Traefik](labs/02-ingress-routing.md)

এই lab-এ তুমি Minikube-এর Traefik addon দিয়ে Ingress Controller চালু করবে, একাধিক Deployment ও Service তৈরি করবে, host-based ও path-based routing পরীক্ষা করবে, Traefik dashboard inspect করবে এবং TLS Secret দিয়ে local HTTPS termination দেখবে।

## 13. Common misconceptions

- Pod IP পাওয়া মানেই Pod-এর IP স্থায়ী, এমন নয়।
- Service selector Pod-এর label match করে; Deployment name দেখে Pod খুঁজে পায় না।
- Service stable network endpoint দেয়, application process চালায় না।
- EndpointSlice backend endpoint-এর তথ্য প্রকাশ করে; এটি নিজে packet forward করে না।
- DNS Service name resolve করে; DNS request proxy করে না।
- Headless Service-এর DNS behavior সাধারণ ClusterIP Service-এর মতো নয়।
- NetworkPolicy enforcement-এর জন্য compatible network plugin দরকার।
- ClusterIP cluster-এর বাইরের client-এর জন্য public endpoint নয়।
- NodePort ও LoadBalancer এক জিনিস নয়।
- Ingress resource নিজে reverse proxy নয়; কাজ করার জন্য controller দরকার।
- Ingress Controller এবং IngressClass একই জিনিস নয়।
- Ingress তৈরি হলেই DNS record বা public IP তৈরি হয় না।
- TLS Secret configure করলেই certificate renewal automatically হয় না।
- Gateway API শুধু Ingress-এর নতুন নাম নয়; এটি আলাদা resource model ও role separation দেয়।

## Checkpoint

1. Pod IP hard-code করে Frontend থেকে Backend call করা fragile কেন?
2. CNI plugin-এর দায়িত্ব কী? এটি কি Service তৈরি করে?
3. Service-এর selector এবং Pod label কীভাবে একে অপরের সঙ্গে কাজ করে?
4. Service port ও targetPort-এর পার্থক্য কী?
5. EndpointSlice কী তথ্য রাখে? Pod replace হলে কী পরিবর্তন হয়?
6. ClusterIP, NodePort এবং LoadBalancer-এর পার্থক্য কী?
7. DNS Service name resolve করার পর request কীভাবে Pod-এ পৌঁছায়?
8. Ingress resource তৈরি হলেও Controller না থাকলে কী হবে?
9. IngressClass কেন দরকার?
10. Host-based এবং path-based routing-এর পার্থক্য কী?
11. TLS termination কোথায় হয়? Controller থেকে backend পর্যন্ত connection কি স্বয়ংক্রিয়ভাবে encrypted?
12. GatewayClass, Gateway এবং HTTPRoute-এর দায়িত্ব কী?
13. Ingress API frozen হওয়ার অর্থ কি Ingress remove হয়ে যাবে?

## Key Takeaways

Kubernetes networking-কে একটিমাত্র feature হিসেবে না দেখে কয়েকটি স্তর হিসেবে বোঝা সহজ:

- CNI Pod-কে network-এ যুক্ত করে; NetworkPolicy-capable plugin Pod traffic isolate করতেও পারে।
- Service Pod-এর পরিবর্তনশীল IP-এর সামনে stable endpoint দেয়।
- EndpointSlice Service-এর backend endpoint প্রকাশ করে।
- DNS Service-কে name দিয়ে discover করতে সাহায্য করে।
- Ingress Controller HTTP/HTTPS request গ্রহণ করে Ingress rule অনুযায়ী Service-এ পাঠায়।
- Gateway API আরও expressive ও role-oriented traffic management model দেয়।

সবচেয়ে গুরুত্বপূর্ণ mental model: **Pod হলো workload-এর endpoint, Service হলো stable in-cluster entry point, আর Ingress/Gateway হলো external traffic-এর application-aware entry point।**

## Next Chapter

**Chapter 05: Configuration ও Secrets**

এখন application-এর network path বুঝেছি। পরের chapter-এ শিখব application-এর configuration ও sensitive data image rebuild না করেই কীভাবে Kubernetes resource দিয়ে manage করা যায়।

## Further Reading

- [Kubernetes: Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [Kubernetes: Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes: DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes: Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes: Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes: Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Minikube: Traefik Ingress Controller Addon](https://minikube.sigs.k8s.io/docs/handbook/addons/traefik/)
- [Minikube: Accessing Services](https://minikube.sigs.k8s.io/docs/handbook/accessing/)
- [Gateway API: Introduction](https://gateway-api.sigs.k8s.io/docs/introduction/)
