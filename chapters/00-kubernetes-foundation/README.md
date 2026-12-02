# Chapter 00: Kubernetes কেন দরকার?

> এই অধ্যায়ের লক্ষ্য Kubernetes-এর command বা YAML শেখা নয়। লক্ষ্য হলো এমন সমস্যাগুলো বোঝা, যেগুলো Kubernetes-এর মতো একটি platform-এর প্রয়োজন তৈরি করেছে।

[← Tutorial home](../../README.md)

## এই অধ্যায় পড়ার পথ

এই অধ্যায়টি এমন পাঠকের জন্য, যে Kubernetes আগে শেখেনি। তাই আমরা সরাসরি Kubernetes-এর component বা YAML দিয়ে শুরু করব না। আগে বুঝব একটি সাধারণ application computer-এ কীভাবে চলে, তারপর দেখব traffic ও failure বাড়লে কী সমস্যা তৈরি হয়, এরপর container কেন কাজে আসে, এবং সবশেষে Kubernetes কীভাবে সেই container-গুলো পরিচালনা করে।

**Kubernetes বা Docker-এর ধারণা আগে থেকে জানা না থাকলে, প্রথমে [Code থেকে Container: একটি Application কীভাবে চলে](./01-from-code-to-container.md) পড়ে নাও।** সেখানে Process, Operating System, Server, Dependency, Container এবং Container Image-এর ধারণাগুলো ধাপে ধাপে ব্যাখ্যা করা হয়েছে।

এরপর এই chapter-টি এই ক্রমে পড়ো:

1. একটি application ও server-এর পরিচিত setup
2. Traffic, failure এবং একাধিক application copy পরিচালনার সমস্যা
3. Container কীভাবে deployment সহজ করে, কিন্তু operations-এর সব সমস্যা সমাধান করে না
4. Kubernetes-এর মৌলিক building block এবং desired state
5. Application scaling বনাম infrastructure scaling
6. Local lab environment

কোনো নতুন Kubernetes term প্রথমবার এলে তার কাজ ও প্রয়োজন আগে ব্যাখ্যা করা হবে, তারপর সেই term ব্যবহার করে পরের ধারণায় যাওয়া হবে।

---

## এই অধ্যায়ে কী শিখবে

এই chapter শেষে তুমি:

- বুঝতে পারবে একটি application deploy করে চালু রাখা কেন ধীরে ধীরে কঠিন হয়ে ওঠে।
- Server, process, container, replica এবং infrastructure-এর সম্পর্ক বুঝবে।
- Scaling-এর বিভিন্ন ধরন আলাদা করতে পারবে।
- AWS Auto Scaling Group (ASG) কী করে এবং Kubernetes তার থেকে আলাদা কোন সমস্যার সমাধান করে তা ব্যাখ্যা করতে পারবে।
- বুঝবে Kubernetes শুধু scaling tool নয়; এটি application-এর desired state বজায় রাখার একটি control system।
- পরের chapter-গুলোর জন্য প্রয়োজনীয় mental model তৈরি করবে।

---

## 1. গল্পটা শুরু করি: একটা application, একটা server

ধরো, তুমি একটা web application বানালে। Backend-এ একটি API server, database, আর frontend আছে। প্রথম দিকে traffic খুব কম। একটি EC2 instance-এ backend চালিয়ে দিলেই কাজ হচ্ছে।

```mermaid
flowchart TD
    U[Users] --> S[One EC2 server]
    S --> A[Backend application]
    A --> D[(Database)]
```

প্রথমে সবকিছু সহজ:

- Server চালু আছে।
- Application process চলছে।
- User request আসছে, application response দিচ্ছে।
- Server-এ SSH করে log দেখা যায়।
- নতুন version deploy করতে process restart করা যায়।

কিন্তু application জনপ্রিয় হতে শুরু করলে, এই সরল setup-এ ফাটল দেখা দেয়।

## 2. Traffic বাড়লে কী কী সমস্যা হয়?

### সমস্যা ১: Server-এর capacity শেষ

ধরো server একসাথে 500টি request ভালোভাবে handle করতে পারে। হঠাৎ 2,000 user request পাঠালে CPU, memory, connection pool বা অন্য কোনো resource bottleneck হতে পারে। Request ধীর হয়ে যায়, timeout হয়, কখনো application crash-ও করতে পারে।

প্রথম সমাধান হতে পারে বড় server নেওয়া। এটাকে সাধারণভাবে **vertical scaling** বা scale up বলা হয়।

```mermaid
flowchart LR
    A[Small server<br/>2 CPU / 4 GB] -->|Upgrade| B[Large server<br/>8 CPU / 16 GB]
```

বড় server কিছুদিন সাহায্য করতে পারে। কিন্তু এর সীমা আছে:

- বড় machine-এর দাম দ্রুত বাড়তে পারে।
- Machine-এর সর্বোচ্চ capacity-র সীমা আছে।
- এক machine-এ সব থাকলে machine failure একটি বড় outage তৈরি করতে পারে।
- Capacity বাড়ালেও application-এর একটিমাত্র instance-ই থাকলে application-level failure-এর ঝুঁকি থেকেই যায়।

### সমস্যা ২: একাধিক application instance চালাতে হবে

একটি server-এর বদলে একই application-এর কয়েকটি instance চালানো যায়। একে **horizontal scaling** বা scale out বলে।

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A1[Backend instance 1]
    LB --> A2[Backend instance 2]
    LB --> A3[Backend instance 3]
    A1 --> DB[(Shared Database)]
    A2 --> DB
    A3 --> DB
```

এতে request বিভিন্ন instance-এ ভাগ করা যায়। কিন্তু নতুন প্রশ্ন তৈরি হয়:

- কোন instance-এ request পাঠাব?
- একটি instance মারা গেলে traffic কীভাবে বন্ধ করব?
- Instance-টি আবার কীভাবে চালু করব?
- কতগুলো instance দরকার?
- Traffic কমলে instance কমাব কীভাবে?
- নতুন version deploy করলে সব instance একসাথে restart না করে কীভাবে update করব?

Load balancer traffic ভাগ করতে পারে, কিন্তু application instance তৈরি করা, সেগুলোর health বজায় রাখা, update করা এবং capacity অনুযায়ী সংখ্যা পরিবর্তন করার পুরো দায়িত্ব একা load balancer-এর নয়।

### সমস্যা ৩: Instance মারা গেলে?

তিনটি instance চলছে। একটি process crash করল বা machine নষ্ট হলো।

```mermaid
flowchart TD
    LB[Load Balancer] --> A1[Instance 1: healthy]
    LB --> A2[Instance 2: FAILED]
    LB --> A3[Instance 3: healthy]
    A2 -.-> X[Traffic should stop<br/>but who replaces it?]
```

Load balancer হয়তো unhealthy instance-এ traffic পাঠানো বন্ধ করবে। কিন্তু traffic বন্ধ করা আর replacement instance তৈরি করা এক কাজ নয়।

কেউ বা কোনো system-কে জানতে হবে:

1. Desired instance count কত?
2. বর্তমানে healthy instance কতটি?
3. একটি কম থাকলে replacement কোথায় তৈরি হবে?
4. নতুন instance ready হয়েছে কিনা?
5. Ready না হওয়া পর্যন্ত user traffic কীভাবে এড়াবে?

এই দায়িত্বগুলো হাতে সামলানো দ্রুত জটিল হয়ে ওঠে।

---

## 3. Containers আমাদের কী সাহায্য করল?

আগের [পড়ার অংশে](./01-from-code-to-container.md) আমরা দেখেছি, application চালাতে code-এর পাশাপাশি language runtime, library এবং configuration-এর মতো dependency লাগে। এগুলো এক machine-এ ঠিকমতো থাকলেও অন্য machine-এ version বা setup আলাদা হলে application কাজ নাও করতে পারে।

এই সমস্যার একটি সমাধান হলো **Container Image**। এটি application চালানোর জন্য প্রয়োজনীয় filesystem, application code এবং dependency-গুলোকে একটি version করা package হিসেবে সাজায়। পরে সেই image থেকে বিভিন্ন environment-এ container চালানো যায়।

```mermaid
flowchart TD
    C[Application code] --> I[Container image]
    D[Dependencies] --> I
    R[Runtime configuration defaults] --> I
    I --> E1[Container on dev]
    I --> E2[Container on test]
    I --> E3[Container on production]
```

Container আমাদের সাহায্য করে:

- একই image বিভিন্ন environment-এ চালাতে।
- Application release-কে version করতে।
- Deployment-এর সময় dependency install করার অনিশ্চয়তা কমাতে।
- Application-কে infrastructure থেকে কিছুটা বিচ্ছিন্ন করতে।

কিন্তু গুরুত্বপূর্ণ কথা:

> **Container application-কে package করে এবং চালাতে সাহায্য করে। Container fleet পরিচালনা করার সম্পূর্ণ সমাধান এটি নিজে নয়।**

আমরা এখন একটি application-এর container image তৈরি করতে পারি। কিন্তু production-এ 20টি container চালাতে হলে সেগুলো কোথায় চলবে, কীভাবে health monitor হবে, কীভাবে traffic পাবে, failure হলে replacement হবে কিনা, এবং load অনুযায়ী সংখ্যা বাড়বে/কমবে কিনা, এসব প্রশ্নের উত্তর এখনও দরকার।

---

## 4. Container বাড়লে নতুন সমস্যা: Operations

ধরো, একই application-এর 8টি চলমান copy (এগুলোকে replica বলা হয়) 4টি server-এ ভাগ করে চালানো হচ্ছে।

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> C1[Container 1]
    LB --> C2[Container 2]
    LB --> C3[Container 3]
    LB --> C4[Container 4]
    LB --> C5[Container 5]
    LB --> C6[Container 6]
    LB --> C7[Container 7]
    LB --> C8[Container 8]
    subgraph Hosts[Several machines]
      C1
      C2
      C3
      C4
      C5
      C6
      C7
      C8
    end
```

Container-গুলো চালানো সম্ভব, কিন্তু পরিচালনার কাজ বাড়ে। একটি operations platform-কে অন্তত এসব প্রশ্নের উত্তর দিতে হয়:

| প্রশ্ন | আমাদের কী দরকার? |
|---|---|
| কোন machine-এ container চালাব? | কোন machine-এ container চলবে, সেই সিদ্ধান্ত |
| Container crash করলে? | Health detection ও recovery |
| Instance সংখ্যা কীভাবে বজায় রাখব? | Desired-state management |
| নতুন version deploy করব কীভাবে? | Controlled rollout |
| Traffic কোন instance-এ যাবে? | Service discovery ও load balancing |
| CPU/memory সীমা কীভাবে নির্ধারণ করব? | Resource management |
| Application config কোথায় রাখব? | Configuration management |
| Machine-এ জায়গা না থাকলে? | Capacity management |
| Traffic কমলে অতিরিক্ত instance কীভাবে কমাব? | Scale-in |
| Deployment ভুল হলে? | Rollback / recovery |

এগুলো একেকটি feature নয় মাত্র। এগুলো একসঙ্গে কাজ করার মতো একটি management system-এর প্রয়োজন তৈরি করে।

এখানে **scheduling** বলতে সাধারণভাবে বোঝায়: কোনো application workload-কে কোন machine-এ চালানো হবে, সেই সিদ্ধান্ত। Kubernetes-এ এই সিদ্ধান্ত নেওয়ার জন্য Scheduler নামে একটি component আছে। এর কাজটি পরে Kubernetes-এর মৌলিক শব্দগুলোর সঙ্গে মিলিয়ে দেখব।

---

## 5. Kubernetes-এর আগে: এগুলো কি নিজে করা যেত না?

অবশ্যই যেত। Kubernetes আসার আগে এবং Kubernetes ছাড়া আজও বিভিন্ন tool, script, cloud service ও platform দিয়ে এই কাজগুলো করা হয়।

নিজস্ব scripts দিয়ে:

- Instance তৈরি করা
- Process/container চালু করা
- Health check করা
- Failure হলে restart করা
- Load balancer update করা
- Deployment script চালানো

Cloud services দিয়ে:

- Virtual machine তৈরি করা
- Instance group পরিচালনা করা
- Load balancing
- Metrics-ভিত্তিক scaling

কিন্তু custom automation-এর একটি সমস্যা হলো, application বড় হওয়ার সাথে সাথে অনেক script, trigger, state, retry, failure handling ও dependency একে অপরের সাথে জড়িয়ে যেতে পারে।

যেমন, একটি script instance তৈরি করল, আরেকটি script load balancer update করল, আরেকটি health check করল। Instance তৈরি হলেও application ready না হলে traffic পাঠানো যাবে না। Script মাঝপথে ব্যর্থ হলে? একই কাজ দুইবার trigger হলে? পুরনো instance সরানোর আগে নতুন instance ready না হলে?

এসব সমস্যা সমাধান সম্ভব, কিন্তু একটি consistent system তৈরি ও maintain করার খরচ বাড়তে থাকে।

Kubernetes এই management problem-কে একটি সাধারণ API, desired state এবং continuously running control processes-এর মাধ্যমে সমাধানের চেষ্টা করে।

---

## 6. Kubernetes আসলে কী করে?

Kubernetes একটি open-source platform, যা containerized application deploy, manage ও scale করতে সাহায্য করে। এর একটি মৌলিক বৈশিষ্ট্য হলো: তুমি শুধু কোনো কাজের command দাও না, বরং application-কে কোন অবস্থায় রাখতে চাও সেটিও declare করো।

### Kubernetes-এর কয়েকটি শব্দ আগে চিনে নিই

এখন পর্যন্ত আমরা application, process, server এবং container নিয়ে কথা বলেছি। Kubernetes এই container-গুলোকে পরিচালনা করার জন্য কিছু নির্দিষ্ট ধারণা ব্যবহার করে। এগুলো না বুঝে পরের উদাহরণে গেলে বারবার থামতে হবে, তাই আগে একটি ছোট মানচিত্র দেখে নিই।

| শব্দ | সহজ অর্থ |
|---|---|
| **Cluster** | এক বা একাধিক machine এবং সেগুলো পরিচালনার Kubernetes software মিলে যে system তৈরি হয়। |
| **Node** | Cluster-এর অংশ হিসেবে যুক্ত একটি machine, যেখানে application-এর workload চালানো যায়। |
| **Pod** | Kubernetes-এ application চালানোর সবচেয়ে ছোট deployable unit। সাধারণত একটি Pod-এর ভেতরে একটি application container থাকে; বিশেষ ক্ষেত্রে একাধিক container থাকতে পারে। |
| **Deployment** | কোন application-এর কতগুলো Pod চালু রাখতে হবে এবং কীভাবে update করতে হবে, তা declare করার Kubernetes resource। |
| **ReplicaSet** | Deployment-এর চাহিদা অনুযায়ী নির্দিষ্ট সংখ্যক Pod চালু রাখার দায়িত্বে থাকা resource। |
| **Scheduler** | নতুন Pod-কে কোন উপযুক্ত Node-এ চালানো হবে, সেই সিদ্ধান্ত নেয়। |
| **kubelet** | প্রতিটি Node-এ চলা agent, যা API Server থেকে নিজের Node-এর জন্য নির্ধারিত Pod-এর নির্দেশনা পায় এবং সেগুলো চালানোর ব্যবস্থা করে। |
| **API Server** | Kubernetes cluster-এর মূল API entry point। kubectl-সহ অন্যান্য component এর মাধ্যমে cluster-এর state পড়ে বা পরিবর্তন করে। |
| **Container Runtime** | Node-এর software, যা container তৈরি ও চালায়। Kubernetes সাধারণত CRI-এর মাধ্যমে এর সঙ্গে যোগাযোগ করে; যেমন containerd। |

এই শব্দগুলোর সম্পর্ক একবার কল্পনা করো: Cluster-এর মধ্যে কয়েকটি Node আছে। তুমি একটি Deployment দিয়ে বললে, application-এর 3টি Pod দরকার। Deployment-এর সঙ্গে থাকা ReplicaSet সেই সংখ্যা বজায় রাখে। Scheduler প্রতিটি নতুন Pod-এর জন্য Node বেছে নেয়। সেই Node-এর kubelet Container Runtime-এর সাহায্যে container চালায়।

এটি শুধু প্রাথমিক মানচিত্র। Control Plane, Worker Node, API Server, Scheduler এবং kubelet কীভাবে একসঙ্গে কাজ করে, তা পরের **Chapter 01: Kubernetes Architecture**-এ বিস্তারিত শিখব।

যেমন:

> “আমার application-এর 3টি replica চলতে থাকা দরকার।”

Kubernetes-এর বিভিন্ন component মিলে সেই চাহিদা পূরণের চেষ্টা করে। এই ধারণাটির নাম **desired state**। Section 8-এ আমরা desired state, actual state এবং তাদের মধ্যে পার্থক্য তৈরি হলে Kubernetes কীভাবে প্রতিক্রিয়া জানায়, তা আলাদা করে দেখব।

উদাহরণ:

- তুমি 3টি replica চাও।
- বর্তমানে 3টি চলছে।
- একটি **Pod** terminate হয়ে গেলে desired count-এর তুলনায় একটি Pod কম থাকে।
- Deployment-এর অধীনে থাকা ReplicaSet controller প্রয়োজনীয় replacement Pod তৈরি করে।
- Scheduler replacement Pod-টিকে উপযুক্ত Node-এ assign করার চেষ্টা করে।
- Node-এর kubelet এবং container runtime সেখানে container চালু করে।

এখানে Process, Container, Pod এবং Node failure এক ঘটনা নয়:

- **Application process crash:** Container-এর প্রধান process শেষ হয়ে যেতে পারে। Deployment-এর মতো workload-এ সাধারণত `restartPolicy: Always` থাকে, তাই kubelet একই Pod-এর container আবার চালু করার চেষ্টা করে।
- **Container failure:** Pod-এর `restartPolicy` অনুযায়ী kubelet container-টিকে আবার চালু করার চেষ্টা করে; এতে Pod-টি একই থাকতে পারে।
- **Pod failure বা deletion:** Pod আর recover করা সম্ভব না হলে Deployment-এর অধীনে থাকা ReplicaSet প্রয়োজন অনুযায়ী replacement Pod তৈরি করে। নতুন Pod পুরোনো Pod-এর একই object নয়; এটি নতুন Pod identity নিয়ে তৈরি হয়।
- **Node failure:** পুরো Node unavailable হলে সেখানে থাকা Pod-গুলোও unavailable হয়। Node-এর অবস্থা শনাক্ত হওয়া, Pod-গুলোকে failed/evicted হিসেবে বিবেচনা করা এবং replacement তৈরি হওয়ার মধ্যে কিছু সময় লাগতে পারে। Workload controller তখন অন্য উপযুক্ত Node-এ replacement Pod চালানোর চেষ্টা করে।

এই পার্থক্যগুলো মনে রাখলেই failure হলে Kubernetes ঠিক কী recover করছে, তা গুলিয়ে যাবে না। বিস্তারিত lifecycle পরের chapter-গুলোতে আসবে।

---

## 7. “স্কেল করার জন্য AWS ASG আছে, Kubernetes কেন?”

এখানে একটা গুরুত্বপূর্ণ প্রশ্ন আছে: AWS যদি নিজেই EC2 instance বাড়াতে ও কমাতে পারে, তাহলে Kubernetes আবার কী যোগ করছে?

উত্তরটা বুঝতে হলে আগে application আর server-কে আলাদা করে দেখতে হবে।

### 7.1 আগে বুঝি: Pod আসলে কী?

ধরো, তোমার একটি backend application আছে। Docker image থেকে application-টি চালালে একটি container তৈরি হয়।

Kubernetes-এ সাধারণত container-কে সরাসরি manage না করে **Pod** নামের একটি unit-এর মধ্যে চালানো হয়।

সহজভাবে, চারটি ধারণা আলাদা করে দেখি:

- **Process:** Operating System-এ চলমান একটি program-এর execution। যেমন তোমার API server চালু হলে তার একটি বা একাধিক process চলতে পারে।
- **Container:** Process চালানোর জন্য isolated environment। এতে application-এর filesystem, dependencies, configuration এবং runtime boundary থাকে। একটি container-এ সাধারণত একটি প্রধান application process চালানো হয়, যদিও প্রয়োজন হলে একাধিক process-ও চলতে পারে। Container নিজে process নয়; process-কে চালানোর ও isolate করার environment।
- **Pod:** Kubernetes-এর সবচেয়ে ছোট deployable ও scheduling unit। একটি Pod-এ এক বা একাধিক container থাকতে পারে। একই Pod-এর container-গুলো network namespace (যেমন একই Pod IP ও localhost) এবং নির্দিষ্ট volume share করতে পারে।
- **Replica:** কোনো workload-এর একটি running copy। Deployment-এর ক্ষেত্রে সাধারণত প্রতিটি replica একটি Pod। তাই 3টি replica বলতে সাধারণত একই application-এর 3টি Pod বোঝায়, 3টি container বা 3টি process নয়।

ধরো, আমাদের API application-এর 3টি replica দরকার:

```mermaid
flowchart TD
    D[Deployment: চাই 3টি replica] --> P1[Pod 1]
    D --> P2[Pod 2]
    D --> P3[Pod 3]
    P1 --> C1[API container]
    P2 --> C2[API container]
    P3 --> C3[API container]
```

অর্থাৎ, Kubernetes-কে আমরা বলছি: “আমার API application-এর 3টি copy চালু রাখো।” এই copy-গুলো Pod হিসেবে চলে।

### 7.2 HPA কী করে?

**HPA-এর পূর্ণরূপ Horizontal Pod Autoscaler।** নামের মধ্যেই কাজের পরিচয় আছে:

- Horizontal: একই application-এর copy বাড়ানো বা কমানো।
- Pod: Kubernetes-এ application চালানোর unit।
- Autoscaler: নির্দিষ্ট metric দেখে replica সংখ্যা স্বয়ংক্রিয়ভাবে পরিবর্তন করে।

ধরো, তোমার API-র 2টি Pod চলছে। তুমি HPA-কে এমন policy দিলে যে Pod-গুলোর গড় CPU usage নির্দিষ্ট target-এর চেয়ে বেশি হলে replica বাড়াতে হবে, আর কম থাকলে কমাতে হবে।

```mermaid
flowchart TD
    M[Pod CPU metrics] --> H[HPA checks target]
    H -->|Load is high| UP[Increase desired replicas]
    H -->|Load is low| DOWN[Decrease desired replicas]
    UP --> D[Deployment replica count]
    DOWN --> D
    D --> P[More or fewer API Pods]
```

একটি সরল উদাহরণ:

| অবস্থা | API Pod-এর সংখ্যা |
|---|---:|
| স্বাভাবিক traffic | 2 |
| Traffic বেড়েছে, CPU target ছাড়িয়েছে | 4 |
| Traffic আরও বেড়েছে | 6 |
| Traffic কমে গেছে | 2 |

এটি বোঝানোর জন্য সরল উদাহরণ। CPU utilization বোঝার জন্য একটি বিষয় জরুরি: HPA CPU usage-কে সংশ্লিষ্ট container-গুলোর CPU **request**-এর তুলনায় হিসাব করে। একটি container-যুক্ত Pod-এর ক্ষেত্রে CPU request `500m` এবং গড় usage `400m` হলে utilization হলো `80%` (`400 ÷ 500 × 100`)। একাধিক container থাকলে তাদের usage ও request একসঙ্গে বিবেচিত হয়।

CPU utilization target ব্যবহার করতে হলে সংশ্লিষ্ট container-গুলোর CPU request define করা থাকা দরকার। কোনো container-এর request না থাকলে সেই Pod-এর utilization নির্ভরযোগ্যভাবে হিসাব করা যায় না; ফলে HPA-এর metric calculation অসম্পূর্ণ হতে পারে।

বাস্তবে HPA নির্দিষ্ট সময়ের metrics, target utilization, minimum ও maximum replica এবং scaling behavior বিবেচনা করে। CPU ছাড়াও memory বা custom/external metric ব্যবহার করা যায়, উপযুক্ত metrics integration থাকলে।

একটি গুরুত্বপূর্ণ বিষয়: **HPA নিজে নতুন server বা EC2 instance তৈরি করে না।** HPA শুধু Kubernetes-কে জানায়, “এই application-এর Pod replica এতগুলো হওয়া দরকার।”

আর HPA কাজ করতে metrics সরবরাহকারী ব্যবস্থা প্রয়োজন। যেমন CPU/memory metrics-এর জন্য সাধারণত Metrics Server ব্যবহৃত হয়। HPA traffic-এর সংখ্যা নিজে থেকে জাদুর মতো জানে না; তাকে যে metric configure করা হয়েছে সেটির ওপর সিদ্ধান্ত নেয়।

### 7.3 Scheduler কী? এর কাজ কী?

এখন ধরো HPA বলল, 2টির বদলে 5টি Pod দরকার। Kubernetes 3টি নতুন Pod তৈরি করার চেষ্টা করল। কিন্তু Pod তৈরি করলেই তো সেগুলো কোনো machine-এ চলবে না। কোন machine-এ চলবে, সেটি ঠিক করতে হয়।

এই কাজ করে **Kubernetes Scheduler**।

Cluster-এ যে machine-গুলো Kubernetes-এর worker node হিসেবে যুক্ত আছে, সেগুলোর মধ্যে কোনটিতে নতুন Pod চালানো সম্ভব, Scheduler তা নির্বাচন করে।

ধরো:

- Node A-তে CPU ও memory-র পর্যাপ্ত জায়গা আছে।
- Node B প্রায় পূর্ণ।
- Node C-তে Pod চালানোর জন্য প্রয়োজনীয় memory নেই।

Scheduler Pod-এর resource request (যেমন CPU ও memory), node-এ available capacity এবং অন্যান্য scheduling constraint বিবেচনা করে উপযুক্ত Node নির্বাচন করে। উদাহরণ হিসেবে `nodeSelector`/node affinity, taint ও toleration, এবং volume topology-এর মতো constraint scheduling-কে প্রভাবিত করতে পারে।

```mermaid
flowchart TD
    P[New Pod: এখনও কোনো Node-এ বসেনি] --> S[Kubernetes Scheduler]
    S --> A[Node A: যথেষ্ট capacity]
    S --> B[Node B: capacity কম]
    S --> C[Node C: memory যথেষ্ট নয়]
    A --> X[Pod assigned to Node A]
```

সহজ ভাষায়, Scheduler হলো cluster-এর **কোন Pod কোন worker machine-এ চলবে, সেই সিদ্ধান্ত নেওয়ার component**।

Scheduler যা করে না:

- নতুন EC2 instance তৈরি করে না।
- নিজে application container চালায় না।
- CPU বা memory বাড়িয়ে দেয় না।

এটি শুধু উপযুক্ত বিদ্যমান node বেছে নেয়। নির্বাচিত node-এ Pod চালানোর কাজ করে সেই node-এর kubelet ও container runtime। এগুলো আমরা Architecture chapter-এ বিস্তারিত শিখব।

### 7.4 তাহলে Pod-এর জন্য Node না থাকলে কী হয়?

ধরো HPA 2টি থেকে 8টি Pod করতে বলেছে। কিন্তু বর্তমান EC2 machine-গুলোতে জায়গা আছে মাত্র 5টি Pod-এর।

- 5টি Pod Node-এ schedule হয়ে চলতে পারে।
- বাকি 3টি Pod তৈরি হলেও কোনো Node-এ জায়গা না থাকায় **Pending** অবস্থায় থাকবে।
- Scheduler উপযুক্ত Node খুঁজতে থাকবে, কিন্তু capacity না থাকলে সেগুলো schedule করতে পারবে না।

তবে মনে রেখো, **সব Pending Pod-এর কারণ capacity shortage নয়**। Pod Pending হতে পারে insufficient CPU/memory, `nodeSelector` বা affinity mismatch, untolerated taint, অথবা প্রয়োজনীয় PersistentVolume পাওয়া না যাওয়ার কারণেও। নতুন Node যোগ করলেই সব ধরনের Pending সমস্যা সমাধান হবে না।

Node autoscaler তখনই সাহায্য করতে পারে, যখন নতুন উপযুক্ত Node যোগ হলে Pod-টি schedule করা সম্ভব হবে। তাই Pending status দেখেই অন্ধভাবে Node বাড়ানো হয় না; scheduling failure-এর কারণও বুঝতে হয়।

### 7.5 AWS ASG-এর সঙ্গে Kubernetes কীভাবে কাজ করে?

এখন দুইটি আলাদা দায়িত্ব পাশাপাশি রাখি:

1. **HPA:** Application-এর কতগুলো Pod দরকার, তা নির্ধারণ করে।
2. **Node autoscaler:** Pod চালানোর মতো worker node কম থাকলে আরও machine যোগ করার ব্যবস্থা করে।

AWS-এ এই node autoscaling করার একাধিক উপায় আছে। বহুল ব্যবহৃত একটি arrangement বোঝা যাক।

#### ASG একা Kubernetes-এর Pod বোঝে না

AWS Auto Scaling Group (ASG) EC2 instance-এর সংখ্যা বাড়াতে বা কমাতে পারে। কিন্তু ASG নিজে জানে না:

- তোমার API-র কয়টি Pod দরকার,
- কোন Pod Pending অবস্থায় আছে,
- কোন worker node-এ CPU/memory-র জায়গা নেই।

ASG-এর কাজ EC2 instance fleet পরিচালনা করা। Kubernetes-এর workload কী চায়, তা ASG-কে বোঝানোর জন্য মাঝখানে integration বা node autoscaling component লাগে।

#### Cluster Autoscaler কীভাবে ASG-কে সাহায্য করে?

ধরো, EKS cluster-এ worker node-গুলো একটি EC2 Auto Scaling Group বা EKS Managed Node Group দিয়ে তৈরি করা হয়েছে।

Cluster Autoscaler cluster-এর অবস্থা দেখে। কোনো Pod unschedulable থাকলে এটি যাচাই করে configured node group-এ উপযুক্ত Node যোগ করলে Pod-টি schedule করা সম্ভব হবে কি না।

সম্ভব হলে এটি AWS-এর মাধ্যমে node group-এর size বাড়ানোর চেষ্টা করে। Node group-এর পেছনে ASG থাকলে ASG নতুন EC2 instance চালু করে।

এটি কাজ করার জন্য node group discovery, IAM permission, scaling limits এবং সঠিক cluster configuration প্রয়োজন।

নতুন EC2 instance Kubernetes cluster-এ worker node হিসেবে যুক্ত হলে Scheduler আবার Pending Pod-গুলোর জন্য জায়গা খুঁজতে পারে।

```mermaid
flowchart TD
    H[HPA: desired replicas = 8] --> D[Deployment: desired replicas = 8]
    D --> RS[ReplicaSet creates required Pods]
    RS --> P[New Pods awaiting placement]
    P --> S[Kubernetes Scheduler]
    S -->|5টি Pod schedule হয়| N[Existing EC2 worker nodes]
    S -->|3টি Pod unschedulable| PA[Pending Pods]
    PA --> CA[Cluster Autoscaler]
    CA --> ASG[AWS Auto Scaling Group capacity বাড়ায়]
    ASG --> EC2[নতুন EC2 instance চালু হয়]
    EC2 --> JOIN[নতুন worker node cluster-এ যুক্ত হয়]
    JOIN --> S
    S --> RUN[বাকি Pod-গুলো schedule হয়ে চলে]
```

এই flow-তে ASG আর Kubernetes একই কাজ করছে না:

- Kubernetes/HPA application-এর replica চাহিদা জানায়।
- Scheduler দেখে Pod কোথায় চালানো সম্ভব।
- Cluster Autoscaler বুঝতে সাহায্য করে যে আরও node দরকার।
- ASG EC2 machine-এর সংখ্যা বাড়ায়।
- নতুন machine cluster-এ যুক্ত হলে Scheduler সেখানে Pod বসায়।

**অর্থাৎ, হ্যাঁ, Kubernetes-based system AWS-এ প্রয়োজন হলে ASG-এর মাধ্যমে EC2 instance বাড়াতে পারে। কিন্তু Kubernetes Scheduler বা HPA সরাসরি ASG-কে scale করে না। Cluster Autoscaler-এর মতো integration এই দুই layer-কে যুক্ত করে।**

#### Karpenter কী?

Karpenter আরেকটি node autoscaling/provisioning tool। এটিও Pending Pod-এর resource requirement দেখে নতুন worker Node দরকার কি না নির্ধারণ করতে পারে।

তবে Cluster Autoscaler-এর মতো শুধু আগে থেকে নির্ধারিত ASG-এর desired capacity বাড়ানোর পথে সীমাবদ্ধ নয়। AWS-এ Karpenter প্রয়োজন অনুযায়ী EC2 instance provision করতে AWS API ব্যবহার করতে পারে।

এই chapter-এর জন্য শুধু পার্থক্যটি মনে রাখো:

- **Cluster Autoscaler:** সাধারণত বিদ্যমান node group/ASG-এর capacity adjust করে।
- **Karpenter:** প্রয়োজন অনুযায়ী উপযুক্ত EC2 instance বেছে নিয়ে সরাসরি provision করতে পারে।

দুটিরই configuration, permission এবং infrastructure setup দরকার। এগুলো Kubernetes core-এর মধ্যে স্বয়ংক্রিয়ভাবে চালু থাকে না। Cluster Autoscaler বা Karpenter কোনোটিই প্রতিটি Pending Pod-এর সমাধান নয়; Pod-এর scheduling constraint নতুন Node দিয়েও পূরণ করা সম্ভব হতে হবে।

### 7.6 দুই ধরনের scaling একসঙ্গে: সম্পূর্ণ উদাহরণ

এবার পুরো বিষয়টি একটি উদাহরণে দেখি।

শুরুতে:
- 2টি EC2 worker node আছে।
- API application-এর 2টি Pod চলছে।

Traffic বেড়ে গেলে:
1. Application-এর CPU usage বাড়ে।
2. HPA metrics ও target utilization দেখে desired replica count 2 থেকে 8 করে।
3. Deployment-এর desired replica count update হয়; ReplicaSet controller প্রয়োজনীয় Pod object তৈরি করে।
4. Scheduler existing Node-গুলোতে Pod schedule করার চেষ্টা করে।
5. যেসব Pod-এর জন্য উপযুক্ত capacity পাওয়া যায় না, সেগুলো Pending থাকে। তবে Pending হওয়ার কারণ capacity ছাড়াও scheduling constraint হতে পারে।
6. Cluster Autoscaler API Server-এর মাধ্যমে unschedulable Pod পর্যবেক্ষণ করে এবং নতুন উপযুক্ত Node যোগ করলে Pod schedule করা সম্ভব হবে কি না যাচাই করে।
7. উপযুক্ত হলে Cluster Autoscaler configured node group-এর capacity বাড়ায়।
8. AWS ASG নতুন EC2 instance চালু করে।
9. নতুন instance bootstrap process-এ kubelet চালু হয় এবং kubelet API Server-এর মাধ্যমে Node register করে।
10. নতুন Node Ready ও eligible হলে Scheduler Pending Pod-গুলো সেখানে assign করতে পারে।
11. Node-এর kubelet Pod specification দেখে Container Runtime-এর মাধ্যমে container তৈরি ও চালায়।

```mermaid
sequenceDiagram
    participant U as Users
    participant APP as Application Pods
    participant MS as Metrics Server
    participant H as HPA
    participant API as API Server
    participant D as Deployment Controller
    participant RS as ReplicaSet Controller
    participant S as Scheduler
    participant CA as Cluster Autoscaler
    participant A as AWS ASG
    participant N as New EC2 Node
    participant K as Kubelet
    participant R as Container Runtime

    U->>APP: Send more requests

    MS->>K: Scrape resource metrics
    K-->>MS: Return Pod resource metrics

    H->>API: Query Pod metrics via metrics.k8s.io
    API->>MS: Forward aggregated metrics request
    MS-->>API: Return current Pod metrics
    API-->>H: Return metrics to HPA

    H->>API: Update Deployment scale subresource to 8
    API->>API: Persist updated desired replica count

    Note over D,API: Deployment Controller observes updated Deployment
    D->>API: Update ReplicaSet desired replica count

    Note over RS,API: ReplicaSet Controller observes updated ReplicaSet
    RS->>API: Create required Pod objects

    Note over S,API: Scheduler watches unscheduled Pods
    S->>API: Record FailedScheduling for Pods with no fit

    Note over CA,API: Cluster Autoscaler observes unschedulable Pods
    CA->>A: Increase configured node group capacity

    A->>N: Launch EC2 instance
    N->>K: Bootstrap kubelet
    K->>API: Register Node

    Note over S,API: Scheduler observes eligible Node and pending Pods
    S->>API: Bind eligible Pending Pods to new Node

    Note over K,API: Kubelet observes Pods assigned to its Node
    K->>R: Create and start containers through CRI
    R-->>K: Return runtime status
    K->>API: Report Pod status
```

Diagram-টি একটি conceptual sequence, internal implementation-এর exact timeline নয়। Kubernetes component-গুলো watch ও reconciliation loop-এর মাধ্যমে asynchronous ভাবে কাজ করে। Metrics Server kubelet থেকে resource metrics scrape করে; HPA metrics API দিয়ে metrics পায়। Controller, Scheduler ও Cluster Autoscaler API Server-এর state পর্যবেক্ষণ করে নিজেদের কাজ করে, সরাসরি notification chain ধরে নয়।

Traffic কমলে HPA desired Pod replica count কমাতে পারে। Node autoscaler configuration ও safety condition মিলে গেলে unused Node সরানোর চেষ্টা করতে পারে। Pod scaling এবং Node scaling দুটি আলাদা decision, policy এবং control loop।

এই উদাহরণে component-গুলোর দায়িত্ব:

| Component | মূল দায়িত্ব |
|---|---|
| Deployment Controller | Deployment-এর desired state পর্যবেক্ষণ করে এবং ReplicaSet-এর state update করে |
| ReplicaSet Controller | নির্দিষ্ট সংখ্যক Pod replica বজায় রাখার চেষ্টা করে |
| HPA | Metrics ও policy দেখে scale target-এর desired replica count পরিবর্তন করে |
| Scheduler | Unscheduled Pod-এর জন্য উপযুক্ত Node নির্বাচন ও binding করে |
| Kubelet | নিজের Node-এ Pod lifecycle পরিচালনা করে এবং Container Runtime-এর সঙ্গে কাজ করে |
| Container Runtime | CRI-এর মাধ্যমে container তৈরি, চালানো ও runtime lifecycle পরিচালনা করে |
| Cluster Autoscaler | নতুন Node যোগ করলে schedule হতে পারে এমন unschedulable Pod দেখে node group capacity বাড়ানোর চেষ্টা করে |
| AWS ASG | EC2 instance-এর সংখ্যা পরিচালনা করে |

### 7.7 ASG বনাম Kubernetes: সংক্ষেপে

| প্রশ্ন | AWS ASG | Kubernetes ও সংশ্লিষ্ট component |
|---|---|---|
| Application-এর কয়টি copy চলবে? | সরাসরি Pod replica বোঝে না | Deployment replica নির্ধারণ করে; HPA metric অনুযায়ী replica বদলাতে পারে |
| কোন machine-এ Pod চলবে? | Kubernetes Pod schedule করে না | Scheduler উপযুক্ত worker node নির্বাচন করে |
| নতুন EC2 machine দরকার হলে? | EC2 instance launch/terminate করে | Cluster Autoscaler বা Karpenter-এর মতো node autoscaler প্রয়োজনীয় capacity চায় |
| Application Pod crash করলে? | সাধারণত container-level recovery ASG-এর কাজ নয় | Workload controller replacement Pod তৈরি করার চেষ্টা করে |
| Application update কীভাবে হবে? | EC2 instance refresh-এর mechanism আছে | Kubernetes Deployment rolling update পরিচালনা করতে পারে |

> **ASG ও Kubernetes একে অপরের replacement নয়।** ASG machine পরিচালনা করে; Kubernetes application workload পরিচালনা করে। Node autoscaler এই দুই layer-এর মধ্যে সংযোগ তৈরি করে।

### 7.8 তাহলে শুধু ASG দিয়েই কি application চালানো যায়?

হ্যাঁ। Kubernetes সব application-এর জন্য বাধ্যতামূলক নয়।

Application ছোট ও সহজ হলে, কয়েকটি EC2 instance-এ deploy করা হলে এবং deployment/recovery/scaling automation সহজে পরিচালনা করা গেলে ASG + Load Balancer + deployment automation যথেষ্ট হতে পারে।

Kubernetes-এর মূল্য বাড়ে যখন অনেক containerized workload পরিচালনা করতে হয় এবং scheduling, health, rollout, service discovery, configuration, resource management ও application-level scaling-এর জন্য একটি consistent platform দরকার হয়।

তবে Kubernetes নিজেও complexity নিয়ে আসে: cluster পরিচালনা, networking, storage, security, upgrades, observability এবং troubleshooting শিখতে ও maintain করতে হয়। ছোট application-এর জন্য এটি অতিরিক্ত operational burden হতে পারে।

**Kubernetes ব্যবহার করলেই খরচ কমবে বা system সহজ হবে, এমন নিশ্চয়তা নেই।** এটি অনেক operational কাজকে একটি platform ও API-তে সংগঠিত করে, কিন্তু platform পরিচালনার দায়িত্বও তৈরি করে।

---

## 8. Kubernetes-এর মূল mental model: Desired State বনাম Actual State

Section 6-এ আমরা desired state-এর সঙ্গে পরিচিত হয়েছি। এবার ধারণাটিকে একটু নির্দিষ্ট করে দেখি।

- **Desired state:** তুমি Kubernetes-কে যে কাঙ্ক্ষিত অবস্থা declare করো। যেমন, একটি Deployment-এর `replicas: 3`।
- **Actual state:** Cluster-এ এই মুহূর্তে বাস্তবে যতগুলো Pod আছে এবং সেগুলোর অবস্থা কী।

ধরো, Deployment-এ 3টি replica চাওয়া হয়েছে, কিন্তু বর্তমানে মাত্র 2টি Pod আছে। Desired state ও actual state-এর মধ্যে mismatch তৈরি হয়েছে।

```mermaid
flowchart TD
    D[Deployment desired replicas: 3] --> RS[ReplicaSet observes desired count]
    A[Actual matching Pods: 2] --> RS
    RS -->|Difference: 1 Pod| P[Create 1 replacement Pod]
    P --> S[Scheduler assigns a suitable Node]
    S --> K[Kubelet starts the Pod containers]
    K --> N[Actual state moves toward 3 Pods]
```

এই diagram-এ একটি গুরুত্বপূর্ণ বিষয় খেয়াল করো: Deployment-এর desired replica count ReplicaSet-এর মাধ্যমে বাস্তবায়িত হয়। Scheduler নিজে Pod তৈরি করে না; সে তৈরি হওয়া, এখনো Node-এ assign না হওয়া Pod-এর জন্য উপযুক্ত Node নির্বাচন করে।

**Reconciliation** হলো এই পার্থক্য পর্যবেক্ষণ করে প্রয়োজনীয় corrective action নেওয়া এবং আবার state পরীক্ষা করার ধারাবাহিক প্রক্রিয়া। এটি একবারের command নয়; controller-গুলো বারবার কাজটি করে। কোনো action নেওয়া মানেই desired state সঙ্গে সঙ্গে পাওয়া যাবে এমন নয়। পর্যাপ্ত resource বা উপযুক্ত Node না থাকলে actual state কিছু সময়ের জন্য desired state থেকে আলাদা থাকতে পারে।

Chapter 10-এ আমরা reconciliation loop, controller, API server ও watch-এর ভিতরের mechanics বিস্তারিত দেখব। এখানে শুধু mental model-টি মনে রাখো।

---

## 9. Kubernetes কী করে, আর কী তোমাকেই সামলাতে হয়?

আগের section-গুলোতে আমরা Kubernetes-এর কয়েকটি কাজ দেখেছি। এখানে সেগুলো আবার তালিকা না করে, দায়িত্বের সীমাটা পরিষ্কার করি।

| Kubernetes কোন কাজে সাহায্য করে | এর মানে কী |
|---|---|
| Workload management | Pod deploy করা এবং replica count বজায় রাখার চেষ্টা |
| Recovery ও rollout | Pod replacement, controlled update এবং rollback |
| Scheduling ও service discovery | Pod-এর জন্য Node নির্বাচন এবং workload-এ traffic পৌঁছানোর abstraction |
| Configuration ও resources | ConfigMap, Secret, resource request/limit-এর মতো API ও mechanism |
| Autoscaling integration | Metrics-ভিত্তিক workload scaling; node scaling-এর জন্য আলাদা integration/tool |

তবে এই capability-গুলোর কিছু ব্যবহার করতে configuration, metrics provider, network/storage implementation বা cloud integration প্রয়োজন হয়। Kubernetes install করলেই সবকিছু স্বয়ংক্রিয়ভাবে প্রস্তুত থাকে না।

### Kubernetes তোমার হয়ে যা নিশ্চিত করে না

- Application code-এর bug fix বা business logic-এর correctness।
- Database-এর data correctness বা backup strategy।
- প্রতিটি failure-এ zero downtime।
- Source code build ও CI/CD pipeline।
- প্রয়োজনীয় cloud infrastructure provisioning, যদি তার integration configure না করা থাকে।
- পূর্ণাঙ্গ logging, monitoring ও tracing solution।
- Cluster security, upgrade, networking, storage এবং cost management-এর সব operational দায়িত্ব।

**মূল কথা:** Kubernetes workload পরিচালনার platform, application-এর সব operational সমস্যার জাদুকরী সমাধান নয়। Application ও infrastructure-এর design দুর্বল হলে Kubernetes সেই দুর্বলতা নিজে থেকে ঠিক করে দেবে না।

---

## 10. Experiment: Kubernetes ছাড়া application পরিচালনার চিন্তা করো

এই chapter-এ এখনো cluster তৈরি করব না। আগে একটি thought experiment-এর মাধ্যমে operations-এর দায়িত্বগুলো চিনে নিই।

পরবর্তী chapter-এ local environment তৈরি করে বাস্তব Kubernetes experiment শুরু করব।

### Scenario

একটি API application-এর 3টি replica চলছে। একটি replica crash করল। Desired count এখনও 3।

### Exercise A: Manual operations

তুমি Kubernetes ছাড়া কাজ করছ। নিচের প্রশ্নগুলোর উত্তর লেখো:

1. কীভাবে বুঝবে একটি replica crash করেছে?
2. কীভাবে নিশ্চিত করবে load balancer মৃত replica-তে traffic পাঠাচ্ছে না?
3. Replacement instance/container কোথায় তৈরি করবে?
4. Replacement application ready না হওয়া পর্যন্ত traffic কীভাবে আটকাবে?
5. Replacement তৈরি করতে গিয়ে কোনো operation ব্যর্থ হলে কী করবে?
6. এই কাজগুলো 20টি service-এর জন্য করতে হলে automation কোথায় রাখবে?

### Exercise B: Demand বৃদ্ধি

ধরো, normal traffic-এ 3টি replica যথেষ্ট, কিন্তু peak traffic-এ 12টি দরকার।

- কোন metric দেখে replica বাড়ানোর সিদ্ধান্ত নেবে?
- Replica বাড়ানোর পর machine capacity না থাকলে কী হবে?
- Traffic কমলে replica কমানোর সিদ্ধান্ত কে নেবে?
- Replica সংখ্যা বাড়ানো এবং EC2 সংখ্যা বাড়ানো কি একই সিদ্ধান্ত?

### কী ধরনের উত্তর আশা করা যায়?

এখানে একটিমাত্র সঠিক architecture খুঁজে বের করা লক্ষ্য নয়। বরং উত্তরে নিচের reasoning-গুলো আছে কি না দেখো:

- **Failure detection:** Health check বা monitoring দিয়ে failure শনাক্ত করতে হবে; process চলছে কি না দেখাই সবসময় application readiness প্রমাণ করে না।
- **Traffic safety:** Load balancer-কে শুধু healthy ও ready replica-তে traffic পাঠাতে হবে।
- **Replacement:** Replacement কোথায় চলবে তা নির্ধারণের পাশাপাশি machine capacity, runtime, configuration ও dependency নিশ্চিত করতে হবে।
- **Safe recovery:** নতুন replica ready হওয়ার আগে পুরোনো replica সরালে capacity কমে যেতে পারে। তাই readiness ও rollout order গুরুত্বপূর্ণ।
- **Automation:** একই কাজ বহু service-এর জন্য করতে হলে state, retry, idempotency, observability এবং failure handling-সহ automation দরকার।

Demand বাড়ার exercise-এও দুটি সিদ্ধান্ত আলাদা রাখো:

1. **Workload scaling:** Metric ও policy দেখে application replica 3 থেকে 12 করা।
2. **Infrastructure scaling:** নতুন Pod চালানোর উপযুক্ত Node না থাকলে Node capacity বাড়ানো।

Replica বাড়ালেই EC2 বাড়াতে হবে এমন নয়। আগে existing Node-এ পর্যাপ্ত resource আছে কি না এবং Pod-এর scheduling constraint মেলে কি না দেখতে হবে। Traffic কমলে scale-in policy replica কমাবে; Node সরানোর আগে খালি করা ও workload নিরাপদে সরানোর শর্তও বিবেচনা করতে হবে।

এই reasoning-গুলোই Kubernetes শেখার সময় আমরা একে একে বাস্তবে যাচাই করব।

---

## 11. Checkpoint

নিজের ভাষায় উত্তর দেওয়ার চেষ্টা করো:

1. Container থাকলেই কেন production application পরিচালনার সমস্যা শেষ হয় না?
2. Load balancer এবং application recovery system-এর দায়িত্ব কি এক?
3. Vertical scaling ও horizontal scaling-এর পার্থক্য কী?
4. AWS ASG কী scale করে? Kubernetes HPA কী scale করে?
5. Kubernetes ছাড়া কি autoscaling সম্ভব? কীভাবে?
6. Kubernetes-এর desired state ধারণাটি কেন গুরুত্বপূর্ণ?
7. Kubernetes কি সব application-এর জন্য দরকার? কেন বা কেন নয়?
8. Pod replicas বাড়লেও কেন নতুন EC2 instance সবসময় দরকার হয় না?

এই প্রশ্নগুলোতে আটকে গেলে সমস্যা নেই। Chapter 01 ও পরবর্তী hands-on labs-এর জন্য এগুলোই আমাদের foundation।

---

## Key Takeaways

- Application ছোট থাকলে manually deploy ও operate করা সম্ভব, কিন্তু workload, traffic এবং failure বাড়লে operations জটিল হয়।
- Containers application packaging ও runtime consistency উন্নত করে; container fleet management-এর সব সমস্যা সমাধান করে না।
- Scaling একাধিক layer-এ হয়: application replica এবং infrastructure capacity।
- AWS ASG EC2 instance capacity scale করে। Kubernetes workload replicas পরিচালনা করে। Node autoscaling-এর জন্য Kubernetes cluster-এ অতিরিক্ত integration/solution লাগে।
- Kubernetes-এর শক্তিশালী ধারণা হলো declarative desired state ও continuous reconciliation।
- Kubernetes operational complexity দূর করে না; এটি সেই complexity-কে একটি extensible platform ও consistent API-এর মাধ্যমে পরিচালনা করার উপায় দেয়।
- সব application-এ Kubernetes প্রয়োজন নেই। System complexity এবং operational needs অনুযায়ী tool বেছে নিতে হয়।

## Lab Environment: Docker, Minikube ও kubectl একসঙ্গে কীভাবে কাজ করে?

Kubernetes শেখার lab চালানোর আগে আমাদের computer-এ কয়েকটি tool install করতে হবে। প্রথমবার দেখলে মনে হতে পারে, একই কাজ করার জন্য এতগুলো tool কেন? আসলে এদের কাজ আলাদা। পুরো ছবিটা বুঝতে পারলে বিষয়টি অনেক সহজ হয়ে যাবে।

আমরা এই tutorial-এ নিজের computer-এ একটি ছোট Kubernetes cluster চালাব। Cloud account বা আলাদা server লাগবে না। এই local cluster তৈরি ও চালানোর জন্য **Minikube**, আর Minikube-এর node চালানোর জন্য **Docker driver** ব্যবহার করব। Cluster-এর সঙ্গে কথা বলব **kubectl** দিয়ে।

### আগে একটি বাস্তব দৃশ্য কল্পনা করি

ধরো, তোমার computer-এ একটি Kubernetes cluster চালু করতে চাও। Cluster-টির জন্য অন্তত একটি Node দরকার। Minikube এই local Node তৈরি করে এবং তার ভেতরে Kubernetes-এর প্রয়োজনীয় component চালু করে।

আমাদের setup-এ Minikube, Docker-কে ব্যবহার করে সেই Node-এর জন্য একটি container তৈরি করে। এই container-টিকে Kubernetes Node হিসেবে ব্যবহার করা হয়। মনে রেখো, এটি তোমার application-এর Pod-এর সমান জিনিস নয়। এটি হলো Kubernetes Node চালানোর local infrastructure।

```mermaid
flowchart TB
    subgraph HOST["তোমার computer"]
        DEV["তুমি / Terminal"]
        KUBECTL["kubectl"]
        MINI["Minikube"]
        DOCKER["Docker Engine / Docker Desktop"]
        NODE["Minikube Node container"]
        DEV -->|"command চালাও"| KUBECTL
        MINI -->|"Docker driver দিয়ে Node তৈরি ও পরিচালনা করে"| DOCKER
        DOCKER -->|"চালায়"| NODE
    end

    subgraph CLUSTER["Node-এর ভেতরে: Local Kubernetes Cluster"]
        API["Kubernetes API Server"]
        ETCD[("etcd")]
        SCHED["Scheduler"]
        CTRL["Controller Manager"]
        KUBELET["kubelet"]
        RUNTIME["Container Runtime<br/>(সাধারণত containerd)"]
        POD["তোমার Application Pod"]
        API <--> ETCD
        SCHED --> API
        CTRL --> API
        KUBELET <--> API
        KUBELET --> RUNTIME
        RUNTIME --> POD
    end

    KUBECTL -->|"Kubernetes API request"| API
    NODE --- CLUSTER
```

Diagram-টি পড়ার সময় দুটি আলাদা সম্পর্ক খেয়াল করো:

1. **Docker ও Minikube-এর সম্পর্ক:** Minikube Docker driver ব্যবহার করে local Kubernetes Node-এর container তৈরি ও চালায়।
2. **Kubernetes Node-এর ভেতরের সম্পর্ক:** Node-এর kubelet, Kubernetes-এর Container Runtime-এর সঙ্গে কাজ করে application container চালায়। এই setup-এ runtime সাধারণত `containerd`; Docker Engine সরাসরি তোমার Pod চালাচ্ছে, এমন নয়।

এখন এক এক করে tool-গুলোর দায়িত্ব বুঝি।

### 1. Docker: Kubernetes Node চালানোর local ভিত্তি

Docker Engine হলো container চালানোর software। আমাদের setup-এ Minikube-এর **Docker driver** Docker-কে ব্যবহার করে একটি container তৈরি করে। Minikube সেই container-এর মধ্যে Kubernetes Node-এর প্রয়োজনীয় environment চালায়।

সহজভাবে ভাবো:

- Docker ছাড়া এই নির্দিষ্ট setup-এ Minikube-এর Docker driver Node container তৈরি করতে পারবে না।
- Docker নিজে Kubernetes cluster তৈরি বা Kubernetes resource manage করে না।
- Docker-এর কাজ এখানে Minikube-কে Node চালানোর জায়গা দেওয়া।
- Docker daemon চালু থাকতে হবে, কারণ Minikube-কে container তৈরি, start ও stop করতে হবে।

একটি গুরুত্বপূর্ণ পার্থক্য মনে রাখবে: Docker container চালাতে পারে, কিন্তু Docker install করলেই Kubernetes পাওয়া যায় না। Kubernetes হলো container-সহ application workload পরিচালনার platform; Docker এখানে সেই platform-এর local Node চালানোর সহায়ক।

### 2. Minikube: নিজের computer-এ Kubernetes cluster তৈরি ও পরিচালনা

Minikube হলো এমন একটি tool, যা তোমার local machine-এ Kubernetes cluster তৈরি ও পরিচালনা করে। এই tutorial-এ Minikube-কে Docker driver দিয়ে চালাব।

Minikube-এর দায়িত্ব:

- Kubernetes Node-এর জন্য প্রয়োজনীয় environment তৈরি করা।
- Node চালু ও বন্ধ করা।
- Local Kubernetes cluster-এর status দেখানো।
- Cluster-এর সঙ্গে কাজ করার জন্য kubeconfig/context configure করা।
- প্রয়োজন হলে cluster delete করা।

Minikube install করার পর এই command চালালে local cluster তৈরি ও চালু হবে:

```bash
minikube start --driver=docker
```

প্রথমবার চালানোর সময় Minikube প্রয়োজনীয় Kubernetes image download করতে পারে। তারপর Docker driver ব্যবহার করে Node container তৈরি করে এবং তার মধ্যে Kubernetes চালু করে।

Minikube নিজে Kubernetes-এর বিকল্প কোনো application runtime নয়। এটি local Kubernetes cluster তৈরি ও পরিচালনার tool।

### 3. kubectl: Kubernetes-কে নির্দেশ দেওয়ার command-line client

Cluster চালু থাকলেই আমরা তার ভেতরের resource দেখতে বা পরিবর্তন করতে পারব না, যতক্ষণ না কোনো client-এর মাধ্যমে Kubernetes API-এর সঙ্গে কথা বলি। এই কাজের জন্য ব্যবহার করব `kubectl`।

যেমন:

```bash
kubectl get nodes
kubectl get pods
kubectl apply -f deployment.yaml
```

এই command-গুলোতে `kubectl` নিজে Pod তৈরি করে না বা Node চালায় না। এটি Kubernetes API Server-এ request পাঠায়। API Server request গ্রহণ ও validate করে; এরপর Kubernetes-এর controller, scheduler এবং Node-এর kubelet নিজেদের দায়িত্ব অনুযায়ী desired state বাস্তবায়নের চেষ্টা করে।

সুতরাং:

- `kubectl` হলো Kubernetes API-এর client।
- Kubernetes API Server হলো cluster-এর সঙ্গে যোগাযোগের মূল entry point।
- `kubectl` বন্ধ থাকলেও cluster এবং আগে থেকে চলা application সাধারণত চলতে থাকে। তবে নতুন command দিয়ে cluster inspect বা manage করতে পারবে না।

### একটি command দিলে ভেতরে কী ঘটে?

ধরো, তুমি একটি Pod দেখতে চাও:

```bash
kubectl get pods
```

ঘটনাগুলো মোটামুটি এই ক্রমে ঘটে:

```mermaid
sequenceDiagram
    participant YOU as তুমি
    participant K as kubectl
    participant API as API Server
    participant ETCD as etcd

    YOU->>K: kubectl get pods
    Note over K: kubeconfig থেকে cluster ও context খুঁজে নেয়
    K->>API: Pod list করার API request
    API->>ETCD: প্রয়োজনীয় state পড়ে
    ETCD-->>API: সংরক্ষিত Pod state
    API-->>K: Pod list response
    K-->>YOU: Terminal-এ Pod-এর তালিকা
```

এটি একটি সরলীকৃত read request flow। `kubectl get pods` চালালে Kubernetes নতুন Pod তৈরি করে না; শুধু API Server-এর মাধ্যমে Pod-এর বর্তমান তথ্য জানতে চায়।

এবার ধরো, তুমি একটি manifest apply করলে:

```bash
kubectl apply -f deployment.yaml
```

তখন `kubectl` manifest-এর desired configuration API Server-এ পাঠায়। API Server সেটি validate করে এবং state সংরক্ষণ করে। এরপর সংশ্লিষ্ট controller desired state ও actual state মিলিয়ে দেখে। Pod তৈরি হলে Scheduler উপযুক্ত Node নির্বাচন করে; Node-এর kubelet Container Runtime-এর মাধ্যমে container চালানোর ব্যবস্থা করে।

```mermaid
flowchart TD
    YOU["তুমি: kubectl apply -f deployment.yaml"] --> K["kubectl"]
    K --> API["API Server: request গ্রহণ ও validate"]
    API --> STORE[("etcd: desired state সংরক্ষণ")]
    STORE --> DC["Deployment Controller"]
    DC --> RS["ReplicaSet তৈরি / update"]
    RS --> RC["ReplicaSet Controller"]
    RC --> PODOBJ["প্রয়োজনীয় Pod object তৈরি"]
    PODOBJ --> SCHED["Scheduler: উপযুক্ত Node নির্বাচন"]
    SCHED --> KL["সেই Node-এর kubelet"]
    KL --> CR["Container Runtime"]
    CR --> POD["Application container / Pod চালু"]
    POD --> STATUS["kubelet status API Server-এ report করে"]
```

বাস্তবে এই component-গুলো একবারে একটি সরল chain ধরে কাজ করে না। তারা API Server-এর state observe করে এবং নিজেদের control loop অনুযায়ী asynchronous ভাবে কাজ করে। Diagram-টি শুধু একটি Deployment apply করার পর প্রধান দায়িত্বগুলোর সম্পর্ক বোঝানোর জন্য।

### তাহলে তিনটি tool-এর মধ্যে কোনটি না থাকলে কী হবে?

| Tool | আমাদের setup-এ না থাকলে কী সমস্যা হবে? |
|---|---|
| Docker Engine | Minikube-এর Docker driver Node container তৈরি ও চালাতে পারবে না। |
| Minikube | এই tutorial-এর local Kubernetes cluster তৈরি ও পরিচালনার tool থাকবে না। |
| kubectl | Cluster চালু থাকতে পারে, কিন্তু standard `kubectl` command দিয়ে resource inspect বা manage করতে পারবে না। |

এখানে “আমাদের setup” কথাটি গুরুত্বপূর্ণ। Docker সর্বক্ষেত্রে Minikube চালানোর একমাত্র উপায় নয়; Minikube অন্য driver-ও সমর্থন করে। কিন্তু এই tutorial-এ সবার environment একই রাখার জন্য Docker driver বেছে নিয়েছি। ফলে lab-এর command ও troubleshooting একইভাবে অনুসরণ করা যাবে।

### Minikube install করলে kubectl আলাদা করে install করছি কেন?

Minikube-এর সঙ্গে bundled kubectl command ব্যবহার করা যায়:

```bash
minikube kubectl -- get nodes
```

এখানে Minikube নিজের managed kubectl binary ব্যবহার করে command চালায়। অর্থাৎ শুধু Minikube থাকলেও কিছু Kubernetes command চালানো সম্ভব।

তবু আমরা `kubectl` আলাদাভাবে install করতে বলছি, কারণ:

- Tutorial-এর সব জায়গায় standard `kubectl` command ব্যবহার করতে পারব।
- Minikube ছাড়াও অন্য Kubernetes cluster-এর সঙ্গে কাজ করার সময় একই CLI ব্যবহার করা যায়।
- Kubernetes-এর official documentation ও অধিকাংশ learning resource-এ `kubectl` command-ই দেখানো হয়।

দুটি পদ্ধতিই বৈধ। এই repository-তে command-এর ধারাবাহিকতা বজায় রাখতে আলাদা `kubectl` install করব।

### নিজের environment যাচাই করো

Minikube cluster চালু করার পর নিচের command-গুলো একে একে চালাও:

```bash
# Minikube cluster চালু আছে কি না
minikube status

# kubectl কোন cluster context ব্যবহার করছে
kubectl config current-context

# Kubernetes Node Ready কি না
kubectl get nodes -o wide

# Minikube-এর Node Docker container হিসেবে চলছে কি না
docker ps
```

Expected context হলো `minikube`; Node-এর status `Ready` হলে cluster lab-এর জন্য প্রস্তুত। `docker ps`-এ Minikube Node-এর container দেখতে পাবে। মনে রেখো, এটি Kubernetes Node-এর container; তোমার Deployment-এর application Pod-গুলোকে এই তালিকার সঙ্গে এক করে ফেলবে না।

এই তিনটি tool-এর সম্পর্ক এক বাক্যে মনে রাখতে পারো: **Docker local Node চালানোর ভিত্তি দেয়, Minikube সেই Node-এর মধ্যে Kubernetes cluster তৈরি ও পরিচালনা করে, আর kubectl সেই cluster-এর API-তে command পাঠায়।**


---

## Next Chapter

**[Chapter 01: Kubernetes Architecture](../01-kubernetes-architecture/README.md)**

পরবর্তী chapter-এ Kubernetes Cluster, Control Plane, Worker Node, API Server, Scheduler, Controller Manager এবং kubelet-এর ভূমিকা বুঝব। Chapter 00-তে যে “কে এই কাজগুলো করবে?” প্রশ্নগুলো তুলেছি, Architecture chapter-এ সেগুলোর উত্তর খুঁজে শুরু করব।

---

## Further Reading

- [Kubernetes: Overview](https://kubernetes.io/docs/concepts/overview/)
- [Kubernetes: Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes: Workloads](https://kubernetes.io/docs/concepts/workloads/)
- [Kubernetes: Autoscaling Workloads](https://kubernetes.io/docs/concepts/workloads/autoscaling/)
- [Amazon EKS: Kubernetes Concepts](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-concepts.html)