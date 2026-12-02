# Lesson 04.3: NodePort, Cloud Load Balancer ও LoadBalancer Service

[← Networking Journey](../README.md) · [← Service Discovery](02-service-discovery.md)

ByteBistro-র Backend এখন ClusterIP Service দিয়ে cluster-এর ভেতরে reachable। কিন্তু Browser তো cluster-এর ভেতরে নেই। Internet-এর User কীভাবে application-এ পৌঁছাবে?

## NodePort: Node-এর IP-তে একটি দরজা

NodePort Service একটি নির্দিষ্ট port cluster-এর প্রতিটি Node-এর IP-তে expose করে। Default configuration-এ NodePort সাধারণত 30000–32767 range থেকে allocate হয়; cluster configuration-এ range বদলানো যায়।

```mermaid
flowchart LR
  U["External client"] -->|"NodeIP:NodePort"| N["Kubernetes Node"]
  N --> DP["Node Service dataplane"]
  DP --> S["Service"]
  S --> P["Eligible Pod"]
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

## Cloud Load Balancer কেন?

Production-এ একাধিক Node থাকতে পারে। User-কে Node-এর তালিকা দিয়ে বলা যায় না, “যেকোনো একটিতে request পাঠাও।” আমরা চাই একটি stable public address এবং external component, যা healthy target-এ traffic পাঠায়।

- **L4 Load Balancer:** TCP/UDP connection ও network-level metadata নিয়ে কাজ করে। HTTP URL path বোঝা এর কাজ নয়।
- **L7 Load Balancer:** HTTP/HTTPS বুঝতে পারে; host/path routing, TLS termination ইত্যাদি feature দিতে পারে।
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

## Service type LoadBalancer: Kubernetes কী অনুরোধ করে?

তুমি যখন `type: LoadBalancer` Service তৈরি করো, তখন Kubernetes API-তে জানাও যে এই Service-এর জন্য external load-balancer exposure চাই। Kubernetes নিজে AWS/GCP/Azure-এর managed load balancer হয়ে যায় না। Cluster-এর cloud controller manager বা অন্য provider integration Service object observe করে provisioning/configuration-এর কাজ করে.

```mermaid
sequenceDiagram
  participant U as User
  participant API as Kubernetes API
  participant C as Cloud/LB Controller
  participant P as Cloud Provider API
  U->>API: Create LoadBalancer Service
  C->>API: Watch Services
  API-->>C: Service observed
  C->>P: Provision/configure external LB
  P-->>C: Address and target details
  C->>API: Update Service status
  U->>API: kubectl get service
  API-->>U: External address
```

Controller বা cloud integration Service observe করে external LB provision/configure করে এবং Service status-এ address প্রকাশ করতে পারে। Provider, cluster distribution ও controller অনুযায়ী implementation আলাদা।

কিছু implementation-এ NodePort allocate হয় এবং external LB NodePort target করে। অন্য implementation Pod IP target করতে পারে। NodePort allocation সবসময় বাধ্যতামূলক নয়; `allocateLoadBalancerNodePorts` field দিয়ে behavior নিয়ন্ত্রণ করা যায়, যদি implementation support করে।

## LoadBalancer Service আর Cloud Load Balancer এক নয়

| বিষয় | Service type LoadBalancer | Cloud Load Balancer |
|---|---|---|
| কী? | Kubernetes API resource type | Provider-এর managed network component |
| কে তৈরি করে? | User API request | Controller/provider integration |
| দায়িত্ব | External exposure চাওয়া | বাস্তব external traffic receive/forward |
| Address | Service status-এ external address | Public/private IP বা DNS |

YAML-এ Service তৈরি করলেই Internet থেকে Pod-এ packet magically চলে আসে না। Controller ও external infrastructure-কে কাজ করতে হয়।

## কখন সরাসরি LoadBalancer Service?

একটি application-এর নিজস্ব external endpoint দরকার হলে Ingress ছাড়াই LoadBalancer Service ব্যবহার করা যায়। কিন্তু প্রতিটি microservice-এর জন্য আলাদা external LB তৈরি করলে cost, IP ও configuration বাড়ে। HTTP application-গুলোর জন্য shared entry point থেকে host/path দেখে route করতে চাইলে Ingress কাজে আসে।

## Minikube-এ কী পরীক্ষা করা যায়?

Minikube-এ `type: LoadBalancer` Service ও `minikube tunnel` দিয়ে Kubernetes-side behavior শেখা যায়। Tunnel local machine-এ route তৈরি করে এবং Service-এর external address assign করতে সাহায্য করে। **এটি AWS/GCP/Azure-এর managed Load Balancer তৈরি করে না**, cloud health check বা target mode emulate-ও করে না।

## নিজেকে যাচাই করো

1. NodePort এবং ClusterIP-এর exposure difference কী?
2. NodePort কি নিজে HTTP host/path routing করে?
3. Cloud LB কেন NodePort বা Pod IP target করতে পারে?
4. `type: LoadBalancer` Service কি নিজেই cloud appliance?
5. সব implementation-এ NodePort বাধ্যতামূলক কেন নয়?
6. কখন সরাসরি LoadBalancer Service যুক্তিযুক্ত?
