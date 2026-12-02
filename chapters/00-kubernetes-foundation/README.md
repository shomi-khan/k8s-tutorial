# Chapter 00: ByteBistro-এর গল্প শুরু

> Kubernetes-এর resource মুখস্থ করার আগে বুঝে নেওয়া যাক, ByteBistro-র মতো একটি application চালু রাখা সময়ের সঙ্গে কঠিন হয়ে ওঠে কেন। এই অধ্যায়ে আমরা সেই সমস্যাগুলো থেকে application, server, container এবং orchestration-এর প্রয়োজনীয়তা বুঝব।

[← Tutorial home](../../README.md)

## আমাদের গল্প: ByteBistro

ByteBistro একটি online food-ordering service। শুরুতে অল্প কিছু মানুষ এটি ব্যবহার করে। Engineering Team-এর কাছে একটি Backend application আছে, যেটি HTTP request নেয়, restaurant ও menu-এর তথ্য দেয় এবং order তৈরি করে।

প্রথম দিকে developer নিজের computer-এ application চালায়। পরে সেটি একটি server-এ deploy করা হয়। Customer browser বা mobile app থেকে request পাঠায়, server-এর application response দেয়।

এই গল্পে তুমি ByteBistro-র Engineering Team-এর একজন সদস্য। তোমার কাজ শুধু application একবার চালু করা নয়; ব্যবহারকারী বাড়লেও service-টি সচল ও নির্ভরযোগ্য রাখা।

## 1. Code লিখলেই application চালু হয় না

ধরো, Backend Go দিয়ে লেখা। Source code-এ request handle করার logic আছে। কিন্তু code-কে execute করার উপযোগী করতে হবে। Go-এর ক্ষেত্রে সাধারণত source code build করে executable তৈরি করা হয়। Python-এর মতো interpreted language-এ interpreter program চালায়। তারপর Operating System-এ process হিসেবে application চলে এবং network port-এ request শোনে।

Application চালাতে সাধারণত লাগে:

- Application code বা executable
- Language runtime বা interpreter, যেখানে প্রয়োজন
- প্রয়োজনীয় library ও dependency
- Configuration, যেমন database address ও port
- Operating System-এর resource, যেমন CPU, memory, disk ও network

এই বিষয়গুলোর কোনোটি অস্পষ্ট হলে [Code থেকে Container: একটি Application কীভাবে চলে?](./01-from-code-to-container.md) পাঠটি আগে পড়ো। সেখানে Process, Operating System, Server, Dependency ও Container Image-এর ভিত্তি তৈরি করা হয়েছে।

## 2. ByteBistro-র প্রথম production setup

ByteBistro-র প্রথম release একটি Virtual Machine-এ চলছে।

~~~mermaid
flowchart TD
  U["Customer"] -->|"HTTP request"| VM["Virtual Machine"]
  VM --> P["Backend process"]
  P --> DB[("Database")]
~~~

Database হলো এমন একটি system যেখানে application প্রয়োজনীয় data সংরক্ষণ করে। ByteBistro-র Backend menu ও order-এর তথ্য পড়তে বা লিখতে Database-এর সঙ্গে যোগাযোগ করে। Diagram-এ Database আলাদা দেখানো হয়েছে, কারণ Backend process আর data store একই জিনিস নয়।

Virtual Machine (VM) হলো software দিয়ে তৈরি একটি আলাদা computer environment। এর নিজের Operating System থাকতে পারে। ByteBistro-র Backend process সেই Operating System-এর উপর চলে।

এখন পর্যন্ত সব ঠিক আছে। কিন্তু কয়েক মাস পর customer বাড়তে শুরু করল।

### ঘটনা ১: Server ধীর হয়ে যাচ্ছে

একই সময়ে অনেক request এলে CPU, memory, database connection কিংবা অন্য কোনো resource bottleneck হয়ে উঠতে পারে। Backend যখন Database-এর সঙ্গে কথা বলে, তখন connection ব্যবহার করে। Connection-এর সংখ্যা সীমিত হলে request-কে অপেক্ষা করতে হয়। Database নিজেই ধীর হলে একই ঘটনা ঘটতে পারে। নির্দিষ্ট সময়ের মধ্যে response না পেলে client timeout দেখায়। Resource pressure খুব বেড়ে গেলে Operating System application process-টিকে terminate-ও করতে পারে।

যদি Backend machine-এর CPU বা memory-ই bottleneck হয়, তাহলে আরও CPU ও memory-সহ বড় machine নেওয়া একটি উপায়। একে **Vertical Scaling** বা **Scale Up** বলে। তবে bottleneck যদি Database-এর connection limit বা query performance হয়, শুধু Backend machine বড় করলে সেটি ঠিক হবে না। কোন resource আটকে আছে, আগে evidence দিয়ে সেটি বুঝতে হবে।

কিন্তু বড় machine-এরও capacity limit আছে। আর application-এর সবকিছু এক machine-এর উপর নির্ভর করলে সেই machine unavailable হলে পুরো service বন্ধ হয়ে যাওয়ার ঝুঁকি থাকে।

### ঘটনা ২: একাধিক application copy চালাতে হবে

Engineering Team সিদ্ধান্ত নিল একই application-এর একাধিক copy চালাবে। এতে একাধিক copy-তে request ভাগ করে দেওয়া যায় এবং একটি copy অচল হলে অন্য copy request নিতে পারে, যদি traffic-routing ব্যবস্থা সেটি বুঝে সঠিকভাবে কাজ করে।

একই application-এর একাধিক running copy-কে সাধারণভাবে **instance** বলা হয়।

~~~mermaid
flowchart TD
  U["Customers"] --> LB["Traffic distributor"]
  LB --> A["Backend copy A"]
  LB --> B["Backend copy B"]
  LB --> C["Backend copy C"]
  A --> DB[("Shared database")]
  B --> DB
  C --> DB
~~~

একাধিক copy চালিয়ে capacity বাড়ানোকে **Horizontal Scaling** বা **Scale Out** বলে।

তবে শুধু copy বাড়ালেই কাজ শেষ নয়। Application-কে এমনভাবে তৈরি করতে হতে পারে যেন একাধিক instance একসঙ্গে কাজ করতে পারে। যেমন, প্রতিটি instance-এর local memory-তে customer session রাখলে পরের request অন্য instance-এ গেলে session পাওয়া নাও যেতে পারে। Session বলতে login করা user-এর পরিচয় বা shopping cart-এর মতো অস্থায়ী user state বোঝাতে পারি। Shared database বা উপযুক্ত session-management পদ্ধতি লাগতে পারে।

আরও কিছু প্রশ্ন তৈরি হলো:

- কোন machine-এ নতুন copy চালাব?
- কোনো copy বা machine বন্ধ হয়ে গেলে কে replacement চালু করবে?
- কোন copy request নেওয়ার জন্য প্রস্তুত, তা কীভাবে বুঝব?
- Traffic যেন অচল বা অপ্রস্তুত copy-তে না যায়, সেটা কে দেখবে?
- নতুন version কীভাবে ধীরে ধীরে release করব?
- User কমে গেলে অতিরিক্ত copy কীভাবে কমাব?

একটি **Load Balancer** incoming request একাধিক backend instance-এর মধ্যে ভাগ করে দিতে পারে। কিন্তু এটি নিজে থেকে নতুন application instance তৈরি করে না, machine-এর capacity বাড়ায় না, কিংবা application crash হলে replacement চালু করে না। অর্থাৎ, traffic routing এবং application-এর lifecycle পরিচালনা দুটি আলাদা দায়িত্ব।

## 3. Container সমস্যার কোন অংশ সমাধান করে?

ধরো, developer-এর computer-এ application ঠিক চলছে, কিন্তু production server-এ গিয়ে library version বা runtime আলাদা হওয়ায় ব্যর্থ হলো।

এই ধরনের environment-এর পার্থক্য কমাতে application ও তার প্রয়োজনীয় dependency-গুলোকে একটি **Container Image**-এ package করা যায়। Image থেকে **Container** তৈরি হয়। Container হলো isolated environment, যেখানে এক বা একাধিক process চলে। Container-এর filesystem তৈরি হয় image-এর file এবং runtime-এ যোগ হওয়া writable layer দিয়ে। Container runtime process isolation ও network configuration-ও পরিচালনা করে। সাধারণত একটি প্রধান application process-কে কেন্দ্র করে container তৈরি করা হয়, তবে প্রয়োজনে এর ভেতরে একাধিক process চলতে পারে।

~~~mermaid
flowchart LR
  C["Application code"] --> I["Container image"]
  D["Dependencies"] --> I
  I --> DEV["Developer machine"]
  I --> TEST["Test environment"]
  I --> PROD["Production server"]
~~~

একই image বিভিন্ন environment-এ চালানো যায়। এতে application release version করা সহজ হয় এবং deployment-এর সময় প্রতিটি machine-এ dependency আলাদাভাবে install করার অনিশ্চয়তা কমে।

Container image সাধারণত application-এর file, প্রয়োজনীয় library এবং application চালানোর metadata বহন করে। কিন্তু image-এর মধ্যে production database password বা environment-specific address bake করে রাখা ভালো পদ্ধতি নয়। Environment অনুযায়ী configuration বাইরে থেকে দেওয়া যায়। Kubernetes-এ ConfigMap ও Secret দিয়ে এ ধরনের configuration সরবরাহ করার পদ্ধতি পরে শিখব।

Container সাহায্য করে:

- Application ও তার dependency একসঙ্গে package করতে।
- বিভিন্ন environment-এ একই image চালাতে।
- Release-কে image version দিয়ে চিহ্নিত করতে।
- Host environment-এর অনেক পার্থক্য থেকে application-কে আলাদা রাখতে।

কিন্তু Container image বানালেই production-এর সব সমস্যা মিটে যায় না। ৩০টি container কোন machine-এ চলবে, কোনটি crash করেছে, কতগুলো চালু রাখা দরকার, traffic কোথায় যাবে, এসবের জন্য আলাদা management দরকার।

**Container application package ও run করতে সাহায্য করে; অনেক container-এর fleet পরিচালনা করার সম্পূর্ণ platform নয়।**

## 4. Container আর Virtual Machine কি একই জিনিস?

দুটিই application-কে আলাদা environment-এ চালাতে সাহায্য করে, কিন্তু ভিতরের architecture এক নয়।

একটি Virtual Machine সাধারণত নিজের guest Operating System চালায়। Container সাধারণত host Operating System-এর kernel share করে। Container isolation তৈরি করতে Linux-এ namespaces ও cgroups-এর মতো kernel feature ব্যবহার করা হয়। সহজভাবে, namespaces process-কে আলাদা view দেয়, আর cgroups resource usage সীমিত ও হিসাব করতে সাহায্য করে।

~~~mermaid
flowchart TD
  subgraph VM["Virtual Machine approach"]
    H1["Physical host"] --> HV["Hypervisor"]
    HV --> V1["VM: Guest OS + App"]
    HV --> V2["VM: Guest OS + App"]
  end
  subgraph CT["Container approach"]
    H2["Physical host"] --> OS["Host OS kernel"]
    OS --> C1["Container: App + files"]
    OS --> C2["Container: App + files"]
  end
~~~

এই diagram ধারণাগত, বাস্তবে container runtime ও অন্যান্য system component-ও থাকে।

Container সাধারণত VM-এর তুলনায় কম overhead-এ দ্রুত start হতে পারে, কারণ প্রতিটি container-এর জন্য আলাদা guest OS boot করতে হয় না। তবে এর অর্থ এই নয় যে container-এর isolation সব পরিস্থিতিতে VM-এর সমান security boundary, অথবা যেকোনো Operating System-এর image যেকোনো host-এ সরাসরি চলবে। Container host kernel-এর উপর নির্ভরশীল।

আরও বিস্তারিত জানতে [Code থেকে Container](./01-from-code-to-container.md) পাঠে ফিরে যেতে পারো।

## 5. এবার ByteBistro-র আসল সমস্যা

ধরো, এখন ByteBistro-র ১২টি container চারটি machine-এ চলছে। রাতের বেলায় একটি machine বন্ধ হয়ে গেল। সেই machine-এর container-গুলোও আর চলছে না।

কেউ যদি শুধু একটি failed container restart করে, কিন্তু machine-টাই unavailable থাকে, তাহলে সমস্যার সমাধান হবে না। আবার machine ঠিক থাকলেও application process crash করতে পারে।

Engineering Team-এর এমন একটি system দরকার, যা:

1. কতগুলো application copy দরকার তা জানবে।
2. বর্তমানে কী চলছে তা পর্যবেক্ষণ করবে।
3. দরকার হলে উপযুক্ত machine-এ নতুন copy চালাবে।
4. Application update করার সময় পুরোনো ও নতুন version সামলাবে।
5. Application-এর network access ও configuration পরিচালনায় সাহায্য করবে।

এই ধরনের কাজকে **Container Orchestration** বলা হয়।

এখানে একটি গুরুত্বপূর্ণ সীমা আছে: Kubernetes সাধারণত নিজে থেকে নতুন Virtual Machine বা physical machine তৈরি করে না। Cluster-এ আগে থেকেই অন্য কোনো উপযুক্ত Node-এর capacity থাকলে, failed Node-এর workload নতুন Node-এ চালানোর ব্যবস্থা করতে পারে। কিন্তু সব Node-এ capacity শেষ হয়ে গেলে নতুন machine জোগাড় করার দায়িত্ব Kubernetes-এর core অংশের নয়। Cloud provider integration বা আলাদা infrastructure automation যুক্ত থাকলে সেই ব্যবস্থা Node যোগ করতে পারে। এই পার্থক্যটি মনে রাখো: **Kubernetes workload পরিচালনা করে; underlying machine সরবরাহ করা আলাদা infrastructure-এর দায়িত্ব।**

## 6. Kubernetes কেন এলো?

**Kubernetes হলো containerized application deploy, manage ও scale করার platform।** এখানে আমরা application-এর কাঙ্ক্ষিত অবস্থা ঘোষণা করি। Cluster-এর বিভিন্ন component সেই অবস্থা অর্জন করতে এবং বজায় রাখতে কাজ করে।

এখন শুধু একটি ধারণা মনে রাখো:

> আমরা Kubernetes-কে বলব Application-টি কেমন অবস্থায় চাই। Kubernetes সেই অবস্থার দিকে system-কে নিয়ে যাওয়ার চেষ্টা করবে।

এই ধারণাকে **Desired State** বলা হয়। বাস্তবে এই মুহূর্তে যা চলছে, সেটি **Actual State**। Desired ও Actual State-এর মধ্যে পার্থক্য থাকলে Kubernetes-এর control processes সেই gap কমানোর চেষ্টা করে।

~~~mermaid
flowchart LR
  W["Declare desired state"] --> K["Kubernetes"]
  K --> O["Observe actual state"]
  O --> D{"Matches desired?"}
  D -->|"No"| A["Take corrective action"]
  A --> O
  D -->|"Yes"| O
~~~

এটি একটি high-level mental model। Kubernetes কোনো জাদুর বোতাম নয়। Machine capacity, application bug, database failure বা ভুল configuration নিজে থেকে সবসময় ঠিক করতে পারে না। যেমন, cluster-এ কোনো Node-এর capacity না থাকলে নতুন Pod চালানোর জায়গা Kubernetes তৈরি করে দিতে পারবে না, যদি না উপযুক্ত infrastructure integration ও capacity থাকে।

## 7. এই Tutorial-এ ByteBistro-র পরের ঘটনাগুলো

আমরা একবারে সব Kubernetes শব্দ শিখব না। গল্পের পরবর্তী সমস্যার জন্য যতটুকু দরকার, ঠিক ততটুকুই শিখব।

| অধ্যায় | ByteBistro-র ঘটনা | যে ধারণা শিখব |
|---|---|---|
| 01 | প্রথমবার Kubernetes-এ Backend চালানো | Cluster, Node, API Server-এর প্রাথমিক ভূমিকা এবং প্রথম Pod |
| 02 | Pod-এর ভেতরে কী চলছে বুঝতে হবে | Pod, container, shared network, lifecycle ও restart |
| 03 | একটি Pod যথেষ্ট নয় | Deployment, ReplicaSet, desired replicas, recovery ও rollout |
| 04 | User-রা কীভাবে application-এ পৌঁছাবে? | Pod networking, Service, NodePort, LoadBalancer ও Ingress |
| পরের অধ্যায়গুলো | Configuration, storage, capacity, security ও production operation | প্রয়োজন অনুযায়ী নতুন concept |

Architecture-এর সব component Chapter 01-এ একসঙ্গে মুখস্থ করানো হবে না। Application চালাতে গিয়ে যে component-এর কাজ বোঝা জরুরি হবে, তখন সেটি ব্যাখ্যা করব। পরে Chapter 10-এ Control Plane-এর component ও reconciliation process একত্রে দেখব।

## 8. Lab: Application-কে Container হিসেবে চালাও

[Lab 00: ByteBistro-এর প্রথম Container](labs/00-first-container.md)

এই Lab-এ Kubernetes ব্যবহার করব না। প্রথমে বুঝব Container Image থেকে Container কীভাবে চলে, Docker Client কীভাবে Docker Engine-কে নির্দেশ দেয়, এবং port mapping-এর মাধ্যমে host থেকে application-এ request কীভাবে পৌঁছায়। Kubernetes শেখার আগে এই অভিজ্ঞতা কাজে লাগবে।

## Checkpoint

1. Source code আর running process-এর মধ্যে পার্থক্য কী?
2. Traffic বেড়ে গেলে বড় machine নেওয়া এবং একাধিক application copy চালানোর মধ্যে পার্থক্য কী?
3. একাধিক copy চালালেই কি application স্বয়ংক্রিয়ভাবে request share করতে পারবে? কেন?
4. Load Balancer কেন একা failed application copy replace করতে পারে না?
5. Container Image কোন সমস্যাটি কমায়? কোন সমস্যাগুলো সমাধান করে না?
6. Container ও Virtual Machine-এর Operating System ব্যবহারে মূল পার্থক্য কী?
7. Container orchestration কেন প্রয়োজন হয়?
8. Desired State আর Actual State-এর পার্থক্য কী?

## Key Takeaways

- Application চালাতে code ছাড়াও runtime, dependency ও Operating System দরকার।
- Vertical scaling machine বড় করে; horizontal scaling application-এর একাধিক copy চালায়।
- একাধিক copy কার্যকর করতে application design ও traffic routing-ও বিবেচনা করতে হয়।
- Container Image application ও তার প্রয়োজনীয় file/dependency package করে; host kernel image-এর অংশ নয়।
- Container চালানো আর অনেক container পরিচালনা করা আলাদা সমস্যা।
- Kubernetes desired state অনুযায়ী containerized workload পরিচালনা করতে সাহায্য করে।

## Next Chapter

[Chapter 01: Kubernetes-এ ByteBistro-এর প্রথম Application](../01-kubernetes-architecture/README.md)

এবার আমরা Minikube cluster-এ প্রথম application চালাব। Cluster ও Node-এর ধারণা প্রয়োজনমতো বুঝব, তারপর নিজের চোখে Pod তৈরি হতে দেখব।

## Further Reading

- [Kubernetes: What is Kubernetes?](https://kubernetes.io/docs/concepts/overview/)
- [Kubernetes: Containers](https://kubernetes.io/docs/concepts/containers/)
- [Kubernetes: Concepts](https://kubernetes.io/docs/concepts/overview/working-with-objects/)
