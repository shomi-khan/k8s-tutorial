# Lesson 04.1: Pod-গুলোর Network

[← Networking Journey](../README.md)

ByteBistro-র Frontend Pod-কে Backend Pod-এ request পাঠাতে হবে। কিন্তু Backend-এর Pod আজ যে Node-এ চলছে, কাল অন্য Node-এও চলতে পারে। Kubernetes কীভাবে Pod-গুলোর মধ্যে communication সম্ভব করে?

## Pod-এর network identity

একটি Pod-এর নিজস্ব **network namespace** থাকে। Network namespace হলো Linux-এর isolation mechanism, যা একটি process group-এর network interface, IP address, route ও port space আলাদা করে রাখে। একই Pod-এর container-গুলো সেই namespace share করে। তাই তারা একই Pod IP ব্যবহার করে এবং একে অপরের সঙ্গে `localhost` দিয়ে কথা বলতে পারে। আলাদা Pod-এর network namespace আলাদা, তাই এক Pod-এর `localhost` অন্য Pod-কে বোঝায় না।

Kubernetes networking model-এর লক্ষ্য হলো প্রতিটি Pod-কে cluster network-এ addressable করা। সাধারণত এক Pod সরাসরি অন্য Pod-এর IP-তে communicate করতে পারে, তারা একই Node-এ থাকুক বা আলাদা Node-এ। এই Pod-to-Pod communication-এর জন্য সাধারণত application-কে Node IP বা host port জানতে হয় না, এবং cluster network-এ Pod-to-Pod traffic-কে NAT ছাড়াই পৌঁছানোর কথা। বাস্তব packet path CNI implementation-এর ওপর নির্ভর করে। NetworkPolicy দিয়ে সেই communication সীমিত করা যায়।

## Pod IP কে তৈরি করে?

Kubernetes API Server নিজে network interface তৈরি করে না। Node-এ kubelet ও container runtime Pod sandbox তৈরি করে। Network setup-এর জন্য runtime integration CNI plugin ব্যবহার করে।

**CNI (Container Network Interface)** হলো container networking-এর plugin interface ও ecosystem। Cluster-এ নির্বাচিত CNI implementation Pod-এর network interface, IP allocation এবং Node-গুলোর মধ্যে connectivity তৈরি করে। কেউ routed network, কেউ overlay tunnel, আবার কেউ অন্য implementation ব্যবহার করে।

```mermaid
sequenceDiagram
  participant K as kubelet
  participant CR as Container Runtime
  participant CNI as CNI Plugin
  participant P as Pod Network Namespace
  K->>CR: Create Pod sandbox
  CR->>CNI: Configure network
  CNI->>P: Interface + IP + routes
  CNI-->>CR: Network setup complete
  CR-->>K: Sandbox ready
```

CNI-এর কাজ Pod network তৈরি করা। Service-এর stable IP/DNS দেওয়া বা HTTP URL path দেখে application বেছে নেওয়া CNI-এর কাজ নয়।

## একই Node ও আলাদা Node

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

## NetworkPolicy: যোগাযোগের অনুমতি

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

## এই lesson-এর mental model

- Pod IP হলো Pod-এর network identity, স্থায়ী application address নয়।
- একই Pod-এর container-গুলো network namespace share করে।
- CNI Pod network setup করে; Service বা Ingress routing করে না।
- NetworkPolicy IP/port level-এ traffic সীমিত করে। এটি HTTP URL বা application-level user identity বোঝে না। Policy resource তৈরি করলেই enforcement হয় না; cluster-এর CNI/network plugin-কে NetworkPolicy support করতে হবে।

পরের lesson-এ দেখব Pod IP বদলালেও Frontend কীভাবে Backend-কে একই address-এ খুঁজে পাবে।

## নিজেকে যাচাই করো

1. একই Pod-এর দুই container `localhost` দিয়ে কথা বলতে পারে কেন?
2. দুইটি আলাদা Pod-এর `localhost` কি একই?
3. CNI-এর দায়িত্ব কোথায় শেষ হয়?
4. NetworkPolicy apply করেও traffic block না হলে কী যাচাই করবে?
5. Pod IP hard-code করা fragile কেন?
