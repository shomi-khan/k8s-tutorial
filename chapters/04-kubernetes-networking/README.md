# Chapter 04: ByteBistro-র Networking Journey

[← Tutorial home](../../README.md) · [Chapter 03: Workloads](../03-workloads/README.md)

ByteBistro-র application এখন Kubernetes-এ চলছে। Backend-এর একাধিক Pod আছে, Deployment Pod replace করতে পারে, replica বাড়াতে পারে। কিন্তু একটি নতুন প্রশ্ন সামনে এসেছে: **একটি component অন্যটিকে খুঁজে পাবে কীভাবে? আর Internet-এর User কীভাবে সঠিক application-এ পৌঁছাবে?**

এই chapter-কে একটি glossary হিসেবে পড়বে না। এটি চারটি ছোট lesson-এর journey। প্রতিটি lesson আগের সমস্যার সমাধান করে, তারপর পরের সমস্যাটি সামনে আনে।

## শেখার মানচিত্র

| Lesson | ByteBistro-র সমস্যা | যা বুঝবে |
|---|---|---|
| [01. Pod Network](lessons/01-pod-networking.md) | Pod-গুলো কীভাবে কথা বলে? | Pod IP, network namespace, CNI, cluster network, NetworkPolicy |
| [02. Service Discovery](lessons/02-service-discovery.md) | Pod বদলালে Backend কীভাবে খুঁজব? | Service, ClusterIP, selector, EndpointSlice, DNS, data plane |
| [03. বাইরের Traffic](lessons/03-external-traffic.md) | Internet থেকে application-এ request ঢুকবে কীভাবে? | NodePort, Cloud Load Balancer, LoadBalancer Service, L4/L7 |
| [04. Ingress ও Request Routing](lessons/04-ingress-routing.md) | অনেক application-এর জন্য shared entry point কীভাবে? | Ingress resource, Controller, host/path routing, TLS, Gateway API |

## Hands-on Lab

| Lab | কী পরীক্ষা করবে |
|---|---|
| [Lab 04.1: Service, EndpointSlice ও DNS](labs/01-service-discovery.md) | Stable ClusterIP, DNS, Pod replacement ও endpoint update |
| [Lab 04.2: NodePort ও LoadBalancer](labs/02-external-traffic.md) | NodePort access এবং Minikube tunnel |
| [Lab 04.3: Ingress Routing](labs/03-ingress-routing.md) | Traefik, host/path routing ও TLS termination |

NetworkPolicy-এর ধারণা ও manifest Lesson 01-এ আছে, তবে এই তিনটি default Minikube lab-এ policy enforce করে পরীক্ষা করা হচ্ছে না। কারণ NetworkPolicy enforcement CNI plugin-এর support-এর ওপর নির্ভর করে; সব default local network setup এটি enforce করে না। বাস্তবে পরীক্ষা করতে হলে NetworkPolicy support করে এমন CNI-সহ dedicated cluster ব্যবহার করো।

সব lab-এ **Minikube with Docker driver** ব্যবহার করা হবে। Lab শুরুর আগে active context যাচাই করো:

```bash
minikube status -p minikube
kubectl config current-context
kubectl get nodes
```

Context `minikube` না হলে `kubectl config use-context minikube` চালাও। Node `Ready` না হলে lab শুরু কোরো না। Tool installation ও initial setup-এর জন্য [Chapter 00](../00-kubernetes-foundation/README.md) দেখো।

## পুরো journey-র এক নজর

```mermaid
flowchart TD
  POD["Pod network identity"] --> SVC["Service: stable endpoint"]
  SVC --> EXT["External exposure"]
  EXT --> NP["NodePort"]
  EXT --> LB["LoadBalancer Service"]
  EXT --> ING["Ingress Controller"]
  ING --> RULE["Ingress rules: host / path / TLS"]
  RULE --> APP["Application Service"]
  APP --> BACKEND["Backend Pods"]
```

এটি concept map, একটিমাত্র বাধ্যতামূলক packet path নয়। সরাসরি LoadBalancer Service ব্যবহার করলে Ingress দরকার হয় না। Ingress ব্যবহার করলে Controller-কে বাইরে থেকে expose করতে NodePort বা LoadBalancer Service লাগতে পারে। NodePort নিজে public IP দেয় না; Node-এর address reachable এবং firewall rule সঠিক হতে হয়। Cloud Load Balancer Node target করবে, নাকি Pod IP target করবে, তা provider ও integration-এর ওপর নির্ভর করে।

## Chapter শেষে তুমি যা ব্যাখ্যা করতে পারবে

- Pod IP কেন application configuration-এ hard-code করা উচিত নয়।
- Service, EndpointSlice ও DNS-এর দায়িত্ব কীভাবে আলাদা।
- NodePort, LoadBalancer Service এবং Cloud Load Balancer এক জিনিস নয় কেন।
- Ingress resource নিজে traffic proxy করে না কেন।
- Ingress Controller-কে expose করতে আরেকটি Service কেন লাগে।
- Request journey-র কোন অংশ Kubernetes, cloud provider বা controller implementation-এর দায়িত্ব।

পরের অধ্যায়ে ByteBistro-র application configuration ও sensitive data manage করব।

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
