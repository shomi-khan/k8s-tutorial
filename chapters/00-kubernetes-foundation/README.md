# Chapter 00: ByteBistro-এর গল্প শুরু

> এই অধ্যায়ে Kubernetes-এর resource মুখস্থ করব না। আগে এমন একটি application-এর গল্প দেখব, যেটি ছোট থেকে বড় হচ্ছে এবং পরিচালনা করতে গিয়ে Engineering Team একের পর এক সমস্যায় পড়ছে।

[← Tutorial home](../../README.md)

## আমাদের গল্প: ByteBistro

ByteBistro একটি Online Food Ordering service। শুরুতে অল্প কিছু মানুষ ব্যবহার করে। Engineering Team-এর কাছে একটি Backend application আছে, যেটি HTTP request নেয়, restaurant ও menu-এর তথ্য দেয় এবং order তৈরি করে।

প্রথম দিকে সবকিছু খুব সাধারণ। একজন developer নিজের computer-এ application চালায়। পরে সেটি একটি server-এ deploy করা হয়। User browser বা mobile app থেকে request পাঠায়, server-এর application response দেয়।

এই গল্পে তুমি ByteBistro-এর Engineering Team-এর একজন সদস্য। তোমার কাজ শুধু application চালু করা নয়; ব্যবহারকারী বাড়লেও service-টি নির্ভরযোগ্যভাবে চালু রাখা।

## 1. Code লিখলেই application চালু হয় না

ধরো, Backend Go দিয়ে লেখা। Source code-এ request handle করার logic আছে। কিন্তু code-কে execute করতে Go program build করতে হবে, Operating System-এ process হিসেবে চালাতে হবে, এবং network port-এ request শোনার ব্যবস্থা করতে হবে।

একটি application চালাতে সাধারণত লাগে:

- Application code বা executable
- Language runtime ও প্রয়োজনীয় library
- Configuration
- Operating System-এর resource, যেমন CPU, memory ও network

এই অংশগুলো আগে থেকে পরিষ্কার না হলে [Code থেকে Container: একটি Application কীভাবে চলে?](./01-from-code-to-container.md) পড়ো। সেখানে Process, Operating System, Server, Dependency ও Container Image-এর ভিত্তি তৈরি করা হয়েছে।

## 2. প্রথম production setup

ByteBistro-এর প্রথম release একটি Virtual Machine-এ চলছে।

```mermaid
flowchart TD
  U[Customer] -->|HTTP request| VM[Virtual Machine]
  VM --> P[Backend process]
  P --> DB[(Database)]
```

এখন পর্যন্ত কাজ হচ্ছে। কিন্তু কয়েক মাস পর User বাড়তে শুরু করল।

### ঘটনা ১: Server ধীর হয়ে যাচ্ছে

একই সময়ে অনেক request এলে CPU, memory, database connection বা অন্য resource bottleneck হতে পারে। ফলে response ধীর হয়, timeout হয়, কখনো process crash করে।

একটি উপায় হলো আরও CPU ও memory-সহ বড় machine নেওয়া। একে **Vertical Scaling** বা Scale Up বলে।

কিন্তু বড় machine-এরও capacity limit আছে। আর সবকিছু এক machine-এ থাকলে সেটি নষ্ট হওয়া মানে পুরো application বন্ধ হয়ে যাওয়ার ঝুঁকি।

### ঘটনা ২: একাধিক copy চালাতে হবে

Engineering Team সিদ্ধান্ত নিল একই application-এর একাধিক copy চালাবে। এতে request ভাগ করা যায় এবং একটি copy সমস্যায় পড়লেও অন্যগুলো কাজ চালিয়ে যেতে পারে।

একই application-এর একাধিক running copy-কে সাধারণভাবে **instance** বলা হয়।

```mermaid
flowchart TD
  U[Customers] --> LB[Traffic distributor]
  LB --> A[Backend copy A]
  LB --> B[Backend copy B]
  LB --> C[Backend copy C]
  A --> DB[(Shared database)]
  B --> DB
  C --> DB
```

একাধিক copy চালালে capacity বাড়তে পারে। একে **Horizontal Scaling** বা Scale Out বলে।

কিন্তু নতুন প্রশ্ন তৈরি হলো:

- কোন server-এ নতুন copy চালাব?
- কোনো copy বন্ধ হয়ে গেলে কে আবার চালু করবে?
- Traffic যেন বন্ধ বা অপ্রস্তুত copy-তে না যায়, সেটা কে দেখবে?
- নতুন version কীভাবে ধীরে ধীরে release করব?
- User কমে গেলে অতিরিক্ত copy কীভাবে কমাব?

Traffic ভাগ করা আর application copy তৈরি, monitor ও replace করা এক কাজ নয়। একটি load balancer একা এই সব দায়িত্ব নেয় না।

## 3. Container সমস্যার কোন অংশ সমাধান করে?

ধরো, developer-এর computer-এ application ঠিক চলছে, কিন্তু production server-এ গিয়ে library version বা configuration আলাদা হওয়ায় ব্যর্থ হলো।

এই ধরনের পার্থক্য কমাতে application ও তার প্রয়োজনীয় dependency-কে একটি **Container Image**-এ package করা যায়। Image থেকে Container তৈরি হয়। Container হলো isolated environment-এ চলমান application process এবং তার filesystem/configuration-এর runtime instance।

```mermaid
flowchart LR
  C[Application code] --> I[Container image]
  D[Dependencies] --> I
  I --> DEV[Developer machine]
  I --> TEST[Test environment]
  I --> PROD[Production server]
```

Container Image-এর সুবিধা:

- একই image বিভিন্ন environment-এ চালানো যায়।
- Application release version করা সহজ হয়।
- Deployment-এর সময় dependency আলাদা করে install করার অনিশ্চয়তা কমে।
- Application ও host environment-এর মধ্যে একটি নির্দিষ্ট boundary পাওয়া যায়।

কিন্তু Container image বানালেই production-এর সব সমস্যা মিটে যায় না। ৩০টি container কোন machine-এ চলবে, কোনটি crash করেছে, কতগুলো চালু রাখা দরকার, traffic কোথায় যাবে, এসবের জন্য আলাদা management দরকার।

**Container application package ও run করতে সাহায্য করে; অনেক container-এর fleet পরিচালনা করার সম্পূর্ণ platform নয়।**

## 4. এবার ByteBistro-এর আসল সমস্যা

ধরো, এখন ১২টি container চারটি machine-এ চলছে। রাতের বেলায় একটি machine বন্ধ হয়ে গেল। তার container-গুলোও আর চলছে না।

কেউ যদি শুধু একটি failed container restart করে, কিন্তু machine-টাই unavailable থাকে, তাহলে সমস্যার সমাধান হবে না। আবার machine ঠিক থাকলেও application process crash করতে পারে।

Engineering Team-এর এমন একটি system দরকার, যা:

1. কতগুলো application copy দরকার তা জানবে।
2. বর্তমানে কী চলছে তা পর্যবেক্ষণ করবে।
3. দরকার হলে উপযুক্ত machine-এ নতুন copy চালাবে।
4. Application update করার সময় পুরোনো ও নতুন version সামলাবে।
5. Application-এর network access ও configuration পরিচালনায় সাহায্য করবে।

এই ধরনের কাজকে container orchestration বলা হয়।

## 5. Kubernetes কেন এলো?

**Kubernetes হলো containerized application deploy, manage ও scale করার platform।** এটি application-এর কাঙ্ক্ষিত অবস্থা ঘোষণা করার interface দেয় এবং cluster-এর বিভিন্ন component সেই অবস্থা অর্জন ও বজায় রাখার চেষ্টা করে।

এখানে এখন শুধু একটি ধারণা মনে রাখো:

> আমরা Kubernetes-কে বলব Application-টি কেমন অবস্থায় চাই। Kubernetes সেই অবস্থার দিকে system-কে নিয়ে যাওয়ার চেষ্টা করবে।

এই ধারণাকে **Desired State** বলা হয়। বাস্তবে এই মুহূর্তে যা চলছে, সেটি **Actual State**। Desired ও Actual State-এর মধ্যে পার্থক্য থাকলে Kubernetes-এর control processes সেই gap কমানোর চেষ্টা করে। এর বিস্তারিত mechanism পরে শিখব।

```mermaid
flowchart LR
  W[We declare desired state] --> K[Kubernetes]
  K --> O[Observe actual state]
  O --> D{Matches desired?}
  D -->|No| A[Take corrective action]
  A --> O
  D -->|Yes| O
```

এটি একটি high-level mental model। Kubernetes কোনো জাদুর বোতাম নয়। Machine capacity, application bug, database failure বা ভুল configuration নিজে থেকে সবসময় ঠিক করতে পারে না।

## 6. এই Tutorial-এ ByteBistro-র পরের ঘটনাগুলো

আমরা একবারে সব Kubernetes শব্দ শিখব না। গল্পের পরবর্তী সমস্যার জন্য যতটুকু দরকার, ঠিক ততটুকুই শিখব।

| অধ্যায় | ByteBistro-র ঘটনা | যে ধারণা শিখব |
|---|---|---|
| 01 | প্রথমবার Kubernetes-এ Backend চালানো | Cluster, Node, API Server-এর প্রাথমিক ভূমিকা এবং প্রথম Pod |
| 02 | Pod-এর ভেতরে কী চলছে বুঝতে হবে | Pod, container, shared network, lifecycle ও restart |
| 03 | একটি Pod যথেষ্ট নয় | Deployment, ReplicaSet, desired replicas, recovery ও rollout |
| 04 | User-রা কীভাবে application-এ পৌঁছাবে? | Pod networking, Service, NodePort, LoadBalancer ও Ingress |
| পরের অধ্যায়গুলো | Configuration, storage, capacity, security ও production operation | প্রয়োজন অনুযায়ী নতুন concept |

Architecture-এর সব component Chapter 01-এ একসঙ্গে মুখস্থ করানো হবে না। Application চালাতে গিয়ে যে component-এর কাজ বোঝা জরুরি হবে, তখন সেটি ব্যাখ্যা করব। পরে আলাদা Architecture/Internals পাঠে পুরো ছবিটি একত্র করব।

## 7. Lab: Application-কে Container হিসেবে চালাও

[Lab 00: ByteBistro-এর প্রথম Container](labs/00-first-container.md)

এই Lab-এ Kubernetes ব্যবহার করব না। প্রথমে বুঝব Container Image থেকে Container কীভাবে চলে এবং সেটি host machine-এর সঙ্গে কীভাবে যুক্ত। Kubernetes শেখার আগে এই অভিজ্ঞতা কাজে লাগবে।

## Checkpoint

1. Source code আর running process-এর মধ্যে পার্থক্য কী?
2. Traffic বেড়ে গেলে বড় machine নেওয়া এবং একাধিক application copy চালানোর মধ্যে পার্থক্য কী?
3. Load balancer কেন একা failed application copy replace করতে পারে না?
4. Container Image কোন সমস্যাটি কমায়? কোন সমস্যাগুলো সমাধান করে না?
5. Container orchestration কেন প্রয়োজন হয়?
6. Desired State আর Actual State-এর পার্থক্য কী?

## Key Takeaways

- Application চালাতে code ছাড়াও runtime, dependency ও Operating System দরকার।
- Vertical scaling machine বড় করে; horizontal scaling application-এর একাধিক copy চালায়।
- Container Image application ও dependency-কে portable package-এ সাজায়।
- Container চালানো আর অনেক container পরিচালনা করা আলাদা সমস্যা।
- Kubernetes desired state অনুযায়ী containerized workload পরিচালনা করতে সাহায্য করে।

## Next Chapter

[Chapter 01: Kubernetes-এ ByteBistro-এর প্রথম Application](../01-kubernetes-architecture/README.md)

এবার আমরা Minikube cluster-এ প্রথম application চালাব। Cluster ও Node-এর ধারণা প্রয়োজনমতো বুঝব, তারপর নিজের চোখে Pod তৈরি হতে দেখব।

## Further Reading

- [Kubernetes: What is Kubernetes?](https://kubernetes.io/docs/concepts/overview/)
- [Kubernetes: Containers](https://kubernetes.io/docs/concepts/containers/)
- [Kubernetes: Concepts](https://kubernetes.io/docs/concepts/overview/working-with-objects/)
