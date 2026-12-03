# Chapter 04: ByteBistro-র Networking Journey

> Application চালু করলেই কাজ শেষ হয় না। Frontend-কে Backend খুঁজে পেতে হবে, Pod বদলালেও Backend-এর address স্থির থাকতে হবে, আর বাইরের User-এর request সঠিক application-এ পৌঁছাতে হবে। এই chapter-এ একটি request-এর যাত্রা অনুসরণ করব।

[← Tutorial home](../../README.md) · [← Chapter 03: Workloads](../03-workloads/README.md)

## ByteBistro-র সমস্যা

ByteBistro-র Backend এখন Kubernetes-এ একাধিক Pod হিসেবে চলছে। Deployment Pod replace করতে পারে এবং replica count বজায় রাখার চেষ্টা করে। কিন্তু Pod-এর IP বদলে গেলে Frontend কীভাবে Backend-কে খুঁজে পাবে? আর Browser থেকে আসা request কীভাবে cluster-এর ভিতরের সঠিক Pod-এ পৌঁছাবে?

এই chapter-এ request-এর পথ ধাপে ধাপে দেখব। প্রথমে Pod কীভাবে network-এ যুক্ত হয়, তারপর Service কীভাবে স্থায়ী address দেয়, এরপর বাইরের traffic কীভাবে cluster-এ প্রবেশ করে এবং সবশেষে Ingress কীভাবে hostname ও path দেখে request সঠিক application-এ পাঠায়।

## শেখার মানচিত্র

| ধাপ | ByteBistro-র প্রশ্ন | যে ধারণা শিখবে |
|---|---|---|
| 1 | Pod-গুলো কীভাবে কথা বলে? | Pod IP, network namespace, CNI, NetworkPolicy |
| 2 | Pod বদলালেও Backend-কে কীভাবে খুঁজব? | Service, ClusterIP, selector, EndpointSlice, DNS, data plane |
| 3 | বাইরের User কীভাবে application-এ পৌঁছাবে? | NodePort, Cloud Load Balancer, LoadBalancer Service, L4/L7 |
| 4 | অনেক application-এর জন্য shared entry point কীভাবে বানাব? | Ingress resource, Controller, host/path routing, TLS, Gateway API |

## 1. Pod Networking

ByteBistro-র Frontend Pod-কে Backend Pod-এ request পাঠাতে হবে। কিন্তু Backend-এর Pod আজ যে Node-এ চলছে, কাল অন্য Node-এও চলতে পারে। Kubernetes কীভাবে Pod-গুলোর মধ্যে communication সম্ভব করে?

### Pod-এর network identity

প্রতিটি Pod-এর নিজস্ব **network namespace** থাকে। এটি Linux-এর একটি isolation ব্যবস্থা, যা process-গুলোর network interface, IP address, route এবং port space আলাদা রাখে। একই Pod-এর container-গুলো এই namespace share করে। তাই তারা একই Pod IP ব্যবহার করে এবং `localhost` দিয়ে একে অপরের application-এ connect করতে পারে। কিন্তু আলাদা Pod-এর network namespace আলাদা। তাই এক Pod-এর `localhost` দিয়ে অন্য Pod-এ পৌঁছানো যায় না।

Kubernetes networking model অনুযায়ী cluster-এর প্রতিটি Pod-কে network-এ address করা যায়। সাধারণত একটি Pod সরাসরি অন্য Pod-এর IP-তে communicate করতে পারে, Pod দুটি একই Node-এ থাকুক বা আলাদা Node-এ। এই Pod-to-Pod communication-এর জন্য সাধারণত application-কে Node IP বা host port জানতে হয় না, এবং cluster network-এ Pod-to-Pod traffic-কে NAT ছাড়াই পৌঁছানোর কথা। বাস্তব packet path CNI implementation-এর ওপর নির্ভর করে। NetworkPolicy দিয়ে সেই communication সীমিত করা যায়।

### Pod IP কে তৈরি করে?

Kubernetes API Server নিজে network interface তৈরি করে না। Node-এ kubelet ও container runtime Pod sandbox তৈরি করে। Network setup-এর জন্য runtime integration CNI plugin ব্যবহার করে।

**CNI (Container Network Interface)** হলো container networking plugin-এর interface। Cluster-এ ব্যবহৃত CNI plugin Pod-এর network interface তৈরি, IP address বরাদ্দ এবং Node-গুলোর মধ্যে network connectivity স্থাপনে কাজ করে। কেউ routed network, কেউ overlay tunnel, আবার কেউ অন্য implementation ব্যবহার করে।

```mermaid
sequenceDiagram
  participant K as kubelet
  participant CR as Container Runtime
  participant CNI as CNI Plugin
  participant P as Pod Network Namespace
  K->>CR: ① Request Pod sandbox
  CR->>CR: ② Create sandbox and network namespace
  CR->>CNI: ③ Invoke CNI ADD for the namespace
  CNI->>P: ④ Attach interface and configure IP/routes
  CNI-->>CR: ⑤ Return network configuration
  CR-->>K: ⑥ Report sandbox ready
```

ধাপগুলো এভাবে পড়ো:

1. **Sandbox request:** kubelet Container Runtime-কে Pod sandbox তৈরি করতে বলে।
2. **Network namespace:** Runtime Pod-এর sandbox ও network namespace তৈরি করে।
3. **CNI invocation:** Runtime network setup-এর জন্য CNI plugin-কে ADD operation দিয়ে invoke করে।
4. **Network configuration:** CNI plugin Pod network namespace-এ interface যুক্ত করে এবং implementation অনুযায়ী IP address ও route configure করে।
5. **Configuration returned:** CNI plugin network configuration Runtime-কে ফেরত দেয়।
6. **Sandbox ready:** Runtime kubelet-কে জানায় যে Pod sandbox প্রস্তুত।

**মনে রাখবে:** kubelet সরাসরি CNI plugin invoke করে না; সাধারণত Container Runtime CNI integration-এর মাধ্যমে plugin চালায়। এটি Pod network setup-এর simplified flow; CNI implementation অনুযায়ী অতিরিক্ত ধাপ থাকতে পারে।

CNI-এর কাজ Pod network তৈরি করা। Service-এর stable IP/DNS দেওয়া বা HTTP URL path দেখে application বেছে নেওয়া CNI-এর কাজ নয়।

### একই Node ও আলাদা Node

দুটি Pod একই Node-এ থাকলে packet Node-এর local networking stack-এর মধ্য দিয়ে যেতে পারে। আলাদা Node-এ থাকলে cluster network-কে Node-দুটির মধ্যে packet পৌঁছে দিতে হয়। এই পথ CNI implementation-এর ওপর নির্ভর করে।

```mermaid
flowchart LR
  subgraph N1["Node A"]
    PA["Frontend Pod"] --> NA["Node networking"]
  end
  subgraph N2["Node B"]
    NB["Node networking"] --> PB["Backend Pod"]
  end
  NA <-->|"Cluster network / CNI"| NB
```

এখানে কোনো নির্দিষ্ট CNI-এর packet path দেখানো হয়নি। Overlay, routing, encapsulation বা eBPF datapath কোনটি ব্যবহৃত হবে, তা cluster implementation-এর সিদ্ধান্ত।

### NetworkPolicy: যোগাযোগের অনুমতি

NetworkPolicy দিয়ে কোন Pod-এ কোন দিক থেকে traffic ঢুকতে পারবে (**Ingress**) এবং Pod থেকে কোন দিকে traffic বের হতে পারবে (**Egress**) তা নিয়ন্ত্রণ করা যায়।

এখানে একটি default behavior বোঝা জরুরি: কোনো Pod-এর জন্য Ingress বা Egress isolation চালু না থাকলে সেই direction-এ traffic সাধারণত allow থাকে। যে direction-এ policy দিয়ে isolation চালু করা হয়, সেই direction-এর traffic matching allow rule দিয়ে অনুমোদন করতে হয়।

নিচের policy `app` Namespace-এর সব Pod-এর জন্য Ingress isolation চালু করছে, কিন্তু নিজে কোনো ingress allow rule দেয়নি। তাই অন্য কোনো matching NetworkPolicy traffic allow না করলে, অন্য Pod বা external source থেকে ওই Pod-গুলোর দিকে inbound connection allow হবে না; Egress এখনো default-এ allow থাকবে। Node থেকে আসা traffic এবং অনুমোদিত connection-এর reply traffic-এর ক্ষেত্রে Kubernetes-এর আলাদা semantics আছে, তাই এটিকে সাধারণ Pod-to-Pod traffic-এর mental model হিসেবে ধরো।

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: app
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

এটি শুধু ingress isolate করে; egress বন্ধ করে না। NetworkPolicy কার্যকর হতে cluster-এর network plugin-কে enforcement support করতে হবে। শুধু resource apply করলেই সব CNI-তে traffic block হবে না।

এবার শুধু Frontend Pod থেকে Backend Pod-এর TCP 8080 port-এ inbound traffic allow করার উদাহরণ দেখি:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: app
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
~~~

এখানে policy-এর উপরের `podSelector` বলে কোন destination Pod-কে protect করা হবে। `from`-এর `podSelector` একই Namespace-এর source Pod বেছে নেয়, আর `ports` destination Pod-এর কোন port allow হবে তা নির্দিষ্ট করে। এই policy apply হলে Backend Pod-এর Ingress isolation চালু হয়; এই policy অনুযায়ী Frontend label-যুক্ত Pod ছাড়া অন্য source allow পাবে না। তবে অন্য কোনো matching NetworkPolicy আলাদাভাবে সেই traffic allow করলে সেটিও কার্যকর হবে, কারণ matching policy-গুলোর allow rule additive।

একটি Pod থেকে অন্য Pod-এ connection সফল হতে হলে দুই দিকের isolation বিবেচনা করতে হবে। Source Pod-এর Egress isolation চালু থাকলে তার Egress rule-এ connection allow থাকতে হবে। Destination Pod-এর Ingress isolation চালু থাকলে তার Ingress rule-এও connection allow থাকতে হবে। যে direction isolated নয়, সেখানে default behavior হলো allow।

একাধিক matching NetworkPolicy-র allowed traffic additive; একটি policy আরেকটিকে overwrite করে না। তাই একটি policy-তে deny লিখে অন্য policy-র allow rule বাতিল করা যায় না।

### এই lesson-এর mental model

- Pod IP হলো Pod-এর network identity, স্থায়ী application address নয়।
- একই Pod-এর container-গুলো network namespace share করে।
- CNI Pod network setup করে; Service বা Ingress routing করে না।
- NetworkPolicy IP/port level-এ traffic সীমিত করে। এটি HTTP URL বা application-level user identity বোঝে না। Policy resource তৈরি করলেই enforcement হয় না; cluster-এর CNI/network plugin-কে NetworkPolicy support করতে হবে।

পরের lesson-এ দেখব Pod IP বদলালেও Frontend কীভাবে Backend-কে একই address-এ খুঁজে পাবে।

### নিজেকে যাচাই করো

1. একই Pod-এর দুই container `localhost` দিয়ে কথা বলতে পারে কেন?
2. দুইটি আলাদা Pod-এর `localhost` কি একই?
3. CNI-এর দায়িত্ব কোথায় শেষ হয়?
4. NetworkPolicy apply করেও traffic block না হলে কী যাচাই করবে?
5. Pod IP hard-code করা fragile কেন?


## 2. Service দিয়ে Backend খুঁজে পাওয়া

ByteBistro-র Frontend এখন Backend Pod-এর IP-তে request পাঠায়। Backend Deployment-এ তিনটি replica আছে। একটি Pod crash করলে Deployment নতুন Pod তৈরি করে, কিন্তু নতুন Pod-এর IP আগেরটির মতো নাও হতে পারে। Frontend-এর configuration কে update করবে?

আমাদের দরকার Pod-এর সামনে একটি স্থায়ী পরিচয়। Kubernetes **Service** সেই abstraction দেয়।

### Service কী সমস্যা সমাধান করে?

Service হলো Kubernetes API resource, যা একদল Pod-এর জন্য একটি stable network endpoint দেয়। সাধারণ ClusterIP Service-এর একটি virtual IP ও DNS name থাকে। Client সরাসরি Pod IP-তে request না পাঠিয়ে Service address ব্যবহার করে।

```mermaid
flowchart LR
  F["Frontend Pod"] -->|"backend:80"| S["backend Service<br/>stable ClusterIP"]
  S --> DP["Service data plane"]
  DP --> B1["Backend Pod A"]
  DP --> B2["Backend Pod B"]
  DP --> B3["Backend Pod C"]
```

Service-এর selector Pod-এর label match করে। যেমন `app: backend` selector `app=backend` label-যুক্ত eligible Pod-গুলোকে backend হিসেবে নির্বাচন করে। Pod replace হলে Service-এর identity একই থাকে; backend endpoint list update হয়।

এই সম্পর্কটি বুঝতে মনে রাখো: Service-এর `spec.selector` হলো search rule, আর Pod-এর `metadata.labels` হলো খোঁজার জন্য দেওয়া tag। দুই জায়গার key এবং value মিললেই Pod selector-এর সঙ্গে match করে। Selector নিজে Pod-এর label তৈরি বা পরিবর্তন করে না।

### Service manifest পড়ি

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: app
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

- `type: ClusterIP`: cluster-এর ভেতরে Service expose করে; এটিই default type।
- `selector`: কোন Pod backend হবে তা label দিয়ে নির্বাচন করে।
- `port: 80`: client Service-এ যে port-এ connect করবে।
- `targetPort: 8080`: selected Pod-এর যে port-এ application listen করছে।

YAML-এ `spec` Service-এর networking behavior নির্ধারণ করে। `type` বলে Service কীভাবে expose হবে। `selector`-এর key-value pair Pod-এর `metadata.labels`-এর সঙ্গে মেলে; এখানে `app: backend` মানে `app=backend` label-যুক্ত Pod নির্বাচন করা। `ports` একটি list, তাই `-` দিয়ে প্রতিটি port entry শুরু হয়েছে। `port` হলো Service-এর port, `targetPort` হলো backend Pod-এর application port, আর `protocol` TCP/UDP-এর মতো transport protocol নির্দিষ্ট করে। `name` port-টিকে একটি পরিচিত নাম দেয়।

Client `backend:80`-এ request পাঠায়; Pod-এ request পৌঁছায় port 8080-এ। `containerPort: 8080` লেখা থাকলেই application ওই port-এ listen করবে এমন নিশ্চয়তা নেই।

### EndpointSlice: Service-এর backend কারা?

Service-এর selector নিজে packet forward করে না। Kubernetes controller selector-এর সঙ্গে মেলে এমন Pod খুঁজে EndpointSlice resource update করে। EndpointSlice-এ backend address, port ও readiness condition থাকে।

```mermaid
flowchart TD
  S["Service object<br/>selector"] -->|"observed by"| C["EndpointSlice controller"]
  P["Matching Pods<br/>labels and readiness"] -->|"observed by"| C
  C -->|"creates / updates"| E["EndpointSlice"]

  E -. "watched by" .-> DP["Service data plane<br/>kube-proxy or replacement"]
  U["Client"] -->|"connects to ClusterIP:port"| VIP["Service virtual IP"]
  VIP --> DP
  DP -->|"forwards to selected endpoint"| P
```

EndpointSlice হলো backend endpoint-এর control-plane representation। এটি নিজে proxy নয়, packet forward করে না।

### Packet কে forward করে?

Service-এর ClusterIP একটি virtual IP। এটি কোনো Pod-এর IP নয় এবং সাধারণত Node-এর physical network interface-এ আলাদা IP হিসেবেও বসানো হয় না। Kubernetes-এর Service implementation node-level data plane configure করে, যাতে ওই virtual IP ও port-এ আসা traffic eligible endpoint-এ forward হয়।

এখানে **Control Plane** আর **Data Plane** আলাদা করে ভাবো। Control Plane Service ও EndpointSlice-এর মতো resource-এর desired/current information maintain করে। Data Plane হলো Node-এর network forwarding mechanism, যা বাস্তবে packet সঠিক endpoint-এ পাঠায়। ঐতিহাসিকভাবে kube-proxy iptables বা IPVS rules দিয়ে করতে পারে। কিছু cluster kube-proxy বাদ দিয়ে eBPF-based implementation ব্যবহার করে।

- **Service API object:** stable service intent ও identity প্রকাশ করে।
- **EndpointSlice:** backend endpoint-এর তথ্য প্রকাশ করে।
- **kube-proxy বা বিকল্প dataplane:** packet forwarding behavior বাস্তবায়ন করে।

### DNS: IP মুখস্থ না করে নাম ব্যবহার

Cluster DNS Service-এর নাম resolve করতে সাহায্য করে। একই Namespace-এর Pod সাধারণত `http://backend` ব্যবহার করতে পারে। অন্য Namespace থেকে fully qualified service name-এর default format:

`backend.app.svc.cluster.local`

এখানে `backend` Service-এর নাম, `app` Namespace এবং `svc.cluster.local` হলো default cluster DNS suffix। Cluster domain configure করে অন্য suffix-ও ব্যবহার করা যায়।

DNS নামকে address-এ resolve করে। DNS HTTP path দেখে Backend বা Frontend বেছে নেয় না, application response proxy-ও করে না।

### Service-এর ধরন

- **ClusterIP:** cluster-এর ভেতরে stable virtual endpoint।
- **NodePort:** প্রতিটি Node-এর IP-তে নির্দিষ্ট port খুলে Service-কে বাইরে থেকে পৌঁছানোর পথ দেয়।
- **LoadBalancer:** environment-এর external load-balancer integration-কে external exposure provision/configure করতে অনুরোধ করে।
- **ExternalName:** DNS CNAME দিয়ে Service name-কে external DNS name-এর সঙ্গে map করে। এটি ClusterIP-এর মতো packet forward করে না; DNS alias দেয়।

পরের lesson-এ NodePort ও LoadBalancer-এর বাইরের traffic path আলাদা করে দেখব।

### নিজেকে যাচাই করো

1. Pod IP বদলালেও Service address একই থাকে কেন?
2. Selector ভুল হলে EndpointSlice-এ কী সমস্যা দেখা যাবে?
3. EndpointSlice এবং kube-proxy-এর দায়িত্বের পার্থক্য কী?
4. DNS কি HTTP path routing করে?
5. Service port ও targetPort আলাদা রাখা হয় কেন?


## 3. বাইরের Traffic: NodePort ও LoadBalancer

ByteBistro-র Backend এখন ClusterIP Service দিয়ে cluster-এর ভেতরে reachable। কিন্তু Browser তো cluster-এর ভেতরে নেই। Internet-এর User কীভাবে application-এ পৌঁছাবে?

### NodePort: Node-এর IP-তে একটি দরজা

NodePort Service একটি নির্দিষ্ট port cluster-এর প্রতিটি Node-এর IP-তে expose করে। Default configuration-এ NodePort সাধারণত 30000–32767 range থেকে allocate হয়; cluster configuration-এ range বদলানো যায়।

```mermaid
flowchart LR
  U["External client"] -->|"NodeIP:NodePort"| N["Kubernetes Node"]
  N --> DP["Node Service data plane"]
  S["NodePort Service object"] -. "configures" .-> DP
  DP -->|"forwards to a selected endpoint"| P["Eligible backend Pod"]
```

উদাহরণ:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

এই manifest-এ `port: 80` হলো Service-এর port, `targetPort: 8080` হলো backend Pod-এর application port এবং `nodePort: 30080` হলো প্রতিটি Node-এর address-এ expose করা port। `nodePort` না দিলে Kubernetes configured range থেকে একটি port allocate করতে পারে।

Node-এর reachable IP-তে port 30080 দিয়ে request পাঠানো যায়। মনে রেখো, NodePort **public IP তৈরি করে না** এবং নতুন VM-ও provision করে না। Node-এর IP client-এর network থেকে reachable হতে হবে এবং firewall/security group-এ ওই port-এর traffic allow থাকতে হবে। Node-এর শুধু private IP থাকলে বা firewall port block করলে Internet-এর user NodePort থাকা সত্ত্বেও access করতে পারবে না।

NodePort নিজে HTTP reverse proxy নয়; এটি Service-এ external access-এর mechanism। Public DNS, TLS policy, health-based routing বা host/path routing NodePort একা দেয় না।

### Cloud Load Balancer কেন?

Production-এ একাধিক Node থাকতে পারে। User-কে Node-এর তালিকা দিয়ে বলা যায় না, “যেকোনো একটিতে request পাঠাও।” আমরা চাই একটি stable public address এবং external component, যা healthy target-এ traffic পাঠায়।

- **L4 Load Balancer:** OSI model-এর Transport Layer (Layer 4)-এ TCP/UDP connection ও port-এর মতো তথ্য দেখে traffic forward করে। HTTP URL path বোঝে না।
- **L7 Load Balancer:** Application Layer (Layer 7)-এ HTTP/HTTPS request বুঝতে পারে; তাই host/path routing, TLS termination-এর মতো feature দিতে পারে।
- **Health check:** target healthy কি না যাচাই করে; check পদ্ধতি integration-নির্ভর।
- **Target:** Load Balancer Node IP:NodePort-এ traffic পাঠাতে পারে, অথবা Pod IP-তে সরাসরি পাঠাতে পারে।

```mermaid
flowchart LR
  U["Browser"] --> DNS["Public DNS"]
  DNS --> CLB["Cloud Load Balancer"]
  CLB -->|"Node target mode"| NP["Node IP:NodePort"]
  NP --> S["Service dataplane"]
  S --> P["Pod"]
```

এটি একটি common architecture, universal rule নয়। কিছু integration-এ Cloud LB সরাসরি Pod IP target করে, ফলে NodePort hop লাগে না।

### Service type LoadBalancer: Kubernetes কী অনুরোধ করে?

`type: LoadBalancer` Service তৈরি করে Kubernetes-কে জানানো হয় যে এই Service-এর জন্য external load-balancer exposure প্রয়োজন। Kubernetes নিজে AWS/GCP/Azure-এর managed load balancer হয়ে যায় না। Cluster-এর cloud controller manager বা অন্য provider integration Service object observe করে provisioning/configuration-এর কাজ করে.

```mermaid
sequenceDiagram
  participant U as User
  participant API as Kubernetes API
  participant C as Cloud/LB Controller
  participant P as Cloud Provider API
  U->>API: ① Create LoadBalancer Service
  C->>API: ② Watch Services
  API-->>C: ③ Notify controller about the Service
  C->>P: ④ Provision/configure external LB
  P-->>C: ⑤ Return address and target details
  C->>API: ⑥ Update Service status
  U->>API: ⑦ Run kubectl get service
  API-->>U: ⑧ Show the current Service status
```

ধাপগুলো এভাবে পড়ো:

1. **Service creation:** User type: LoadBalancer-সহ Service API Server-এ তৈরি করে।
2. **Controller watch:** Cloud/LB controller Service object observe করার জন্য API Server watch করে।
3. **Service observed:** নতুন Service বা তার প্রাসঙ্গিক পরিবর্তন controller-কে জানানো হয়।
4. **External LB provisioning:** Controller cloud provider API-তে external Load Balancer তৈরি বা configure করার request পাঠায়।
5. **Provider response:** Provider address ও target configuration-এর তথ্য ফেরত দেয়।
6. **Status update:** Controller Service-এর status-এ পাওয়া external address প্রকাশ করে।
7. **Inspect Service:** User kubectl get service চালিয়ে বর্তমান Service status দেখে।
8. **Status response:** API Server তখনকার status ফেরত দেয়। Provisioning শেষ না হলে external address এখনো pending থাকতে পারে।

**মনে রাখবে:** Load Balancer provisioning asynchronous হতে পারে। তাই Service তৈরি করার সঙ্গে সঙ্গেই external address পাওয়া যাবে, এমন নিশ্চয়তা নেই। Controller ও cloud provider integration অনুযায়ী সময় এবং implementation আলাদা হতে পারে।

Controller বা cloud integration Service observe করে external LB provision/configure করে এবং Service status-এ address প্রকাশ করতে পারে। Provider, cluster distribution ও controller অনুযায়ী implementation আলাদা।

কিছু implementation-এ NodePort allocate হয় এবং external LB NodePort target করে। অন্য implementation Pod IP target করতে পারে। NodePort allocation সবসময় বাধ্যতামূলক নয়; `allocateLoadBalancerNodePorts` field দিয়ে behavior নিয়ন্ত্রণ করা যায়, যদি implementation support করে।

### LoadBalancer Service আর Cloud Load Balancer এক নয়

| বিষয় | Service type LoadBalancer | Cloud Load Balancer |
|---|---|---|
| কী? | Kubernetes API resource type | Provider-এর managed network component |
| কে তৈরি করে? | User API request | Controller/provider integration |
| দায়িত্ব | External exposure চাওয়া | বাস্তব external traffic receive/forward |
| Address | Service status-এ external address | Public/private IP বা DNS |

YAML-এ Service তৈরি করলেই Internet থেকে Pod-এ packet magically চলে আসে না। Controller ও external infrastructure-কে কাজ করতে হয়।

### কখন সরাসরি LoadBalancer Service?

একটি application-এর নিজস্ব external endpoint দরকার হলে Ingress ছাড়াই LoadBalancer Service ব্যবহার করা যায়। কিন্তু প্রতিটি microservice-এর জন্য আলাদা external LB তৈরি করলে cost, IP ও configuration বাড়ে। HTTP application-গুলোর জন্য shared entry point থেকে host/path দেখে route করতে চাইলে Ingress কাজে আসে।

### Minikube-এ কী পরীক্ষা করা যায়?

Minikube-এ `type: LoadBalancer` Service ও `minikube tunnel` দিয়ে Kubernetes-side behavior শেখা যায়। Tunnel local machine-এ route তৈরি করে এবং Service-এর external address assign করতে সাহায্য করে। **এটি AWS/GCP/Azure-এর managed Load Balancer তৈরি করে না**, cloud health check বা target mode emulate-ও করে না।

### নিজেকে যাচাই করো

1. NodePort এবং ClusterIP-এর exposure difference কী?
2. NodePort কি নিজে HTTP host/path routing করে?
3. Cloud LB কেন NodePort বা Pod IP target করতে পারে?
4. `type: LoadBalancer` Service কি নিজেই cloud appliance?
5. সব implementation-এ NodePort বাধ্যতামূলক কেন নয়?
6. কখন সরাসরি LoadBalancer Service যুক্তিযুক্ত?


## 4. Ingress ও Request Routing

ByteBistro-তে Frontend, Backend API এবং Admin application আছে। প্রত্যেকটির জন্য আলাদা public LoadBalancer Service তৈরি করা যায়, কিন্তু এতে অনেক external load balancer ও public endpoint manage করতে হবে। আমাদের দরকার একটি shared HTTP entry point, যা hostname বা path দেখে request সঠিক application-এ পাঠাবে।

### Ingress কী?

**Ingress হলো Kubernetes API resource**, যেখানে HTTP/HTTPS request কোন Service-এ যাবে, সেই routing rule লেখা হয়। যেমন:

- `shop.example.com/` → Frontend Service
- `shop.example.com/api` → Backend Service
- `admin.example.com/` → Admin Service

Ingress resource নিজে network packet গ্রহণ করে না, reverse proxy চালায় না বা routing rule কার্যকর করে না। এই কাজের জন্য **Ingress Controller** প্রয়োজন।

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

### Ingress Controller কী করে?

Ingress Controller হলো এমন software, যা Ingress resource পর্যবেক্ষণ করে এবং তার rule অনুযায়ী proxy বা data plane configure করে। NGINX, Traefik, HAProxy, Envoy-ভিত্তিক implementation আছে। Annotation ও advanced feature controller-specific।

- **Ingress Resource:** কী routing চাই, সেই declarative rule।
- **Ingress Controller:** rule observe করে proxy configuration তৈরি/পরিচালনা করে।
- **Proxy/Data plane:** request receive করে backend-এ forward করে।

Ingress resource apply করলেই Ingress Controller install হয় না। Controller install না থাকলে resource API Server-এ তৈরি হতে পারে, কিন্তু routing rule কার্যকর হবে না।

### Controller-কে বাইরে থেকে কে পাবে?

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

এখানে দুটি Service-এর কাজ আলাদা:

1. **Controller-এর সামনে LoadBalancer Service:** Internet থেকে shared Ingress Controller-এ traffic পৌঁছায়।
2. **Application backend Service:** Controller-কে application Pod-গুলোর stable endpoint দেয়; সাধারণত ClusterIP।

একটি external LB shared controller-এ traffic পাঠায়; controller host/path অনুযায়ী অনেক internal Service-এ route করে। তাই প্রতিটি application-এর জন্য আলাদা LB প্রয়োজন হয় না।

### End-to-end request journey

```mermaid
sequenceDiagram
  participant B as Browser
  participant DNS as Public DNS
  participant LB as Cloud Load Balancer
  participant N as Node target
  participant IC as Ingress Controller
  participant S as Backend Service / endpoint selection
  participant P as Backend Pod
  B->>DNS: ① Resolve shop.example.com
  DNS-->>B: ② Return external LB address
  B->>LB: ③ Send HTTPS request with Host and Path
  alt Load Balancer targets a Node
    LB->>N: ④ Forward to Node IP:NodePort
    N->>IC: ⑤ Deliver traffic to Ingress Controller
  else Load Balancer targets Pod IP directly
    LB->>IC: ④ Forward directly to Ingress Controller Pod
  end
  IC->>IC: ⑥ Match host/path rule
  IC->>S: ⑦ Forward request to backend Service
  S->>P: ⑧ Route traffic to an eligible endpoint
```

ধাপগুলো এভাবে পড়ো:

1. **DNS lookup:** Browser shop.example.com-এর address জানতে DNS query পাঠায়।
2. **DNS response:** DNS external Load Balancer-এর address ফেরত দেয়।
3. **HTTP request:** Browser সেই address-এ HTTPS request পাঠায়; request-এ Host ও Path থাকে।
4. **Load Balancer forwarding:** Load Balancer তার configured target-এ traffic পাঠায়। Target Node হলে Node IP:NodePort ব্যবহার হতে পারে; সরাসরি Pod target হলে এই Node hop থাকে না।
5. **Node forwarding:** Node target mode-এ Node traffic Ingress Controller-এর কাছে পৌঁছে দেয়। Direct Pod target mode-এ এই ধাপটি প্রযোজ্য নয়।
6. **Rule matching:** Ingress Controller request-এর Host ও Path দেখে উপযুক্ত routing rule নির্বাচন করে।
7. **Backend forwarding:** Controller নির্বাচিত backend Service-এর দিকে request পাঠায়।
8. **Service dataplane:** Cluster-এর Service dataplane একটি eligible backend endpoint-এ traffic পৌঁছে দেয়।

**মনে রাখবে:** NodePort hop সব cluster-এ বাধ্যতামূলক নয়। Cloud Load Balancer Node target করতে পারে, আবার Pod IP-ও target করতে পারে। Backend-এ traffic পাঠানোর সময় Ingress Controller Service VIP ব্যবহার করতে পারে, অথবা EndpointSlice দেখে Pod IP-তে সরাসরি পাঠাতে পারে। Service object নিজে request proxy করে না, আর exact packet path implementation অনুযায়ী বদলায়।

Node target architecture-এ target হলো Node IP:NodePort। Cloud LB সরাসরি Pod IP target করলে NodePort step বাদ যায়। কিছু Controller EndpointSlice দেখে Pod IP-তে সরাসরি proxy করে; exact packet path implementation অনুযায়ী বদলাতে পারে।

### Ingress rule-এর উদাহরণ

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

এই YAML-এ `kind: Ingress` HTTP routing rule-সহ একটি Ingress object তৈরি করে। `metadata.name` ও `metadata.namespace` object-এর পরিচয় ও অবস্থান নির্ধারণ করে। `spec.ingressClassName` বলে কোন Ingress Controller এই rule handle করবে। `rules` একটি list; প্রতিটি rule-এ `host` এবং HTTP `paths` থাকে। প্রতিটি path-এর `path` হলো URL path, `pathType` বলে কীভাবে path match হবে, আর `backend.service.name` ও `backend.service.port.number` বলে কোন Service-এ request পাঠাতে হবে। Ingress সরাসরি Pod-কে target করে না; Service-এর মাধ্যমে backend নির্বাচন করে।

এখানে `ingressClassName` নির্দিষ্ট করে কোন IngressClass-এর Controller resource handle করবে। IngressClass cluster-scoped resource; এটি Ingress rule-কে নির্দিষ্ট controller implementation-এর সঙ্গে যুক্ত করে। এই conceptual YAML-এ `nginx` উদাহরণ হিসেবে দেওয়া হয়েছে; তোমার cluster-এ যে IngressClass আছে, সেটির নাম ব্যবহার করতে হবে। এই tutorial-এর Minikube Lab-এ Traefik ব্যবহার করছি, তাই সেখানে `ingressClassName: traefik` থাকবে। `/api` Backend-এ যায়, `/` Frontend-এ। `Prefix` matching path element অনুযায়ী হয়; `/api` rule `/apix`-কে match করে না। একই request একাধিক path rule-এর সঙ্গে match করলে সবচেয়ে দীর্ঘ matching path বেছে নেওয়া হয়। একই length হলে `Exact` match, `Prefix`-এর চেয়ে অগ্রাধিকার পায়।

### TLS termination

Ingress Controller HTTPS request receive করে TLS terminate করতে পারে। Certificate ও private key Kubernetes TLS Secret-এ রাখা হয় এবং Ingress-এর `spec.tls` সেই Secret reference করে। TLS Secret-টি Ingress resource-এর একই Namespace-এ থাকতে হবে। Controller client-এর সঙ্গে HTTPS session শেষ করে backend-এ HTTP বা HTTPS ব্যবহার করতে পারে, configuration অনুযায়ী।

Browser HTTPS ব্যবহার করেছে মানেই Controller থেকে Pod পর্যন্তও HTTPS, এমন নয়। Backend connection-ও encrypt করতে হলে সেটি আলাদাভাবে configure করতে হবে।

### Ingress বনাম Gateway API

Ingress API মূলত HTTP/HTTPS routing-এর abstraction; arbitrary TCP/UDP application expose করার general-purpose API নয়। এটি সহজ host/path routing দেয়, কিন্তু advanced traffic management-এর সব use case-এর জন্য যথেষ্ট expressive নয়। Gateway API-তে GatewayClass, Gateway ও HTTPRoute-এর মতো resource আছে। Ingress API-কে frozen ঘোষণা করা হয়েছে, তবে এটি Kubernetes থেকে সরিয়ে দেওয়া হয়নি। এই tutorial-এ আগে Ingress-এর mental model পরিষ্কার করব, তারপর Gateway API-এর সঙ্গে এর পার্থক্য ও Gateway API কেন আরও বিস্তৃত routing model দেয়, তা দেখব।

### নিজেকে যাচাই করো

1. Ingress Resource তৈরি করলেই traffic route হয় না কেন?
2. Ingress Controller-এর কাজ কী?
3. Controller-এর LoadBalancer Service এবং application Service-এর পার্থক্য কী?
4. একটি external LB কীভাবে একাধিক application-এর entry point হতে পারে?
5. Cloud LB সরাসরি Pod IP target করলে NodePort hop কেন লাগে না?
6. TLS Controller-এ terminate হলে backend encryption সম্পর্কে কী নিশ্চিত হওয়া যায়?
7. Ingress ও Gateway API-এর সম্পর্ক কী?


## Hands-on Labs

মূল ধারণাগুলো বোঝার পর নিচের Lab-গুলো নিজে হাতে করে দেখো:

| Lab | কী পরীক্ষা করবে |
|---|---|
| [Lab 04.1: Service, EndpointSlice ও DNS](labs/01-service-discovery.md) | Stable ClusterIP, DNS, Pod replacement ও endpoint update |
| [Lab 04.2: NodePort ও LoadBalancer](labs/02-external-traffic.md) | NodePort access এবং Minikube tunnel |
| [Lab 04.3: Ingress Routing](labs/03-ingress-routing.md) | Traefik, host/path routing ও TLS termination |

সব Lab-এ **Minikube with Docker driver** ব্যবহার করা হবে। Lab শুরুর আগে active context ও Node যাচাই করো:

~~~bash
minikube status -p minikube
kubectl config current-context
kubectl get nodes
~~~

Context `minikube` না হলে `kubectl config use-context minikube` চালাও। Node `Ready` না হলে Lab শুরু কোরো না। Tool installation ও initial setup-এর জন্য [Chapter 00](../00-kubernetes-foundation/README.md) দেখো।

**NetworkPolicy note:** NetworkPolicy-এর ধারণা ও manifest প্রথম lesson-এ আছে, তবে এই তিনটি default Minikube Lab-এ policy enforce করে পরীক্ষা করা হচ্ছে না। কারণ NetworkPolicy enforcement CNI plugin-এর support-এর ওপর নির্ভর করে; সব default local network setup এটি enforce করে না। বাস্তবে পরীক্ষা করতে হলে NetworkPolicy support করে এমন CNI-সহ dedicated cluster ব্যবহার করো।

## Chapter শেষে তুমি যা ব্যাখ্যা করতে পারবে

- Pod IP কেন application configuration-এ hard-code করা উচিত নয়।
- একই Pod-এর container-গুলো কী share করে এবং CNI কী কাজ করে।
- Service, EndpointSlice ও DNS-এর দায়িত্ব কীভাবে আলাদা।
- NodePort, LoadBalancer Service এবং Cloud Load Balancer এক জিনিস নয় কেন।
- Ingress resource নিজে traffic proxy করে না কেন।
- Ingress Controller-কে expose করতে আরেকটি Service কেন লাগে।
- Request journey-র কোন অংশ Kubernetes, cloud provider বা controller implementation-এর দায়িত্ব।

## Key Takeaways

- Pod networking Pod-গুলোর মধ্যে communication সম্ভব করে; CNI implementation অনুযায়ী packet path বদলায়।
- Service Pod-এর বদলে stable endpoint দেয়; EndpointSlice backend-এর তথ্য রাখে।
- NodePort ও LoadBalancer Service বাইরের traffic আনার আলাদা mechanism।
- Ingress resource routing rule ঘোষণা করে; Ingress Controller সেই rule বাস্তবায়ন করে।
- Minikube-এর local tunnel বা addon cloud provider-এর managed infrastructure-এর সমান নয়।

## Next Chapter

[Chapter 05: Configuration ও Secrets](../05-configuration/README.md)

এখন ByteBistro-র application-এ request পৌঁছানোর পথ জানা হলো। পরের অধ্যায়ে application-এর environment-specific configuration এবং sensitive data কীভাবে manage করতে হয়, তা শিখব।

## Further Reading

- [Kubernetes: Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [Kubernetes: Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes: DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes: Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes: Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes: NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes: Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Minikube: Accessing Services](https://minikube.sigs.k8s.io/docs/handbook/accessing/)
- [Minikube: Traefik Ingress Controller Addon](https://minikube.sigs.k8s.io/docs/handbook/addons/traefik/)
