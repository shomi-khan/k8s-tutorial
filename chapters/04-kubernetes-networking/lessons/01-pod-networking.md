# Lesson 04.1: Pod-গুলোর Network

[← Networking Journey](../README.md)

ByteBistro-র Frontend Pod-কে Backend Pod-এ request পাঠাতে হবে। কিন্তু Backend-এর Pod আজ যে Node-এ চলছে, কাল অন্য Node-এও চলতে পারে। Kubernetes কীভাবে Pod-গুলোর মধ্যে communication সম্ভব করে?

## Pod-এর network identity

একটি Pod-এর নিজস্ব network namespace থাকে। একই Pod-এর container-গুলো সেই namespace share করে। তাই তারা একই Pod IP ব্যবহার করে এবং একে অপরের সঙ্গে `localhost` দিয়ে কথা বলতে পারে। আলাদা Pod-এর network namespace আলাদা, তাই এক Pod-এর `localhost` অন্য Pod-কে বোঝায় না।

Kubernetes networking model-এর লক্ষ্য হলো Pod-গুলোকে cluster network-এ addressable করা। সাধারণভাবে Pod-গুলো আলাদা Node-এ থাকলেও একে অপরের সঙ্গে communicate করতে পারে। NetworkPolicy দিয়ে সেই communication সীমিত করা যায়।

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

NetworkPolicy দিয়ে কোন Pod থেকে কোন Pod-এ ingress বা egress traffic অনুমোদিত হবে তা নির্ধারণ করা যায়। উদাহরণ: `app` namespace-এর সব Pod-এর জন্য ingress isolation চালু করা, কিন্তু কোনো ingress allow rule না দেওয়া:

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

Source Pod-এর egress policy এবং destination Pod-এর ingress policy দুটোই connection allow করতে হবে। একাধিক matching policy-র allowed traffic additive; একটি policy আরেকটিকে overwrite করে না।

## এই lesson-এর mental model

- Pod IP হলো Pod-এর network identity, স্থায়ী application address নয়।
- একই Pod-এর container-গুলো network namespace share করে।
- CNI Pod network setup করে; Service বা Ingress routing করে না।
- NetworkPolicy supported network implementation-এর মাধ্যমে Pod traffic সীমিত করে।

পরের lesson-এ দেখব Pod IP বদলালেও Frontend কীভাবে Backend-কে একই address-এ খুঁজে পাবে।

## নিজেকে যাচাই করো

1. একই Pod-এর দুই container `localhost` দিয়ে কথা বলতে পারে কেন?
2. দুইটি আলাদা Pod-এর `localhost` কি একই?
3. CNI-এর দায়িত্ব কোথায় শেষ হয়?
4. NetworkPolicy apply করেও traffic block না হলে কী যাচাই করবে?
5. Pod IP hard-code করা fragile কেন?
