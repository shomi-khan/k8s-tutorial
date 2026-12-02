# Kubernetes টিউটোরিয়াল

Kubernetes শেখার এই যাত্রায় আমরা হাতে-কলমে দেখব, Kubernetes কেন তৈরি হয়েছে, ভেতরে কীভাবে কাজ করে এবং কীভাবে এর সাহায্যে application পরিচালনা করতে হয়।

এই repository-কে একটি learning book হিসেবে সাজানো হয়েছে। প্রতিটি নতুন concept শুরু হবে বাস্তব একটি operational problem দিয়ে। এরপর mental model, diagram, hands-on lab, experiment এবং failure analysis-এর মাধ্যমে বিষয়টি ধাপে ধাপে বোঝানো হবে।

## আমাদের গল্প: ByteBistro

আমরা একটি কাল্পনিক Online Food Ordering service, ByteBistro-এর Engineering Team-এর সঙ্গে Kubernetes শিখব। শুরুতে থাকবে একটি application ও একটি server। ধীরে ধীরে User বাড়বে, container যোগ হবে, Pod crash করবে, একাধিক replica দরকার হবে, release update করতে হবে। এরপর networking, configuration ও storage-সহ production-এর বাস্তব সমস্যাগুলোর মুখোমুখি হব।

প্রতিটি chapter আগের chapter-এর ঘটনার পরের ধাপ। আগে থেকে terminology মুখস্থ করতে হবে না। কোনো সমস্যা বুঝতে যে concept প্রয়োজন, সেটি ঠিক সেই জায়গাতেই ব্যাখ্যা করা হবে।

## শেখার লক্ষ্য

এই যাত্রা শেষে তুমি যেন:
- Kubernetes-এর গুরুত্বপূর্ণ concept এবং সেগুলো কেন প্রয়োজন, নিজের ভাষায় ব্যাখ্যা করতে পারো।
- Kubernetes-এ application deploy, inspect, scale, update ও troubleshoot করতে পারো।
- Resource-গুলোর পারস্পরিক সম্পর্ক বুঝতে পারো।
- Scheduling, networking, storage, health, security ও failure behavior নিয়ে যুক্তিসংগতভাবে চিন্তা করতে পারো।
- API Server, Controller, reconciliation, watch ও etcd-এর মতো internal mechanism বুঝতে পারো।
- অন্ধভাবে configuration copy না করে বাস্তব পরিস্থিতি অনুযায়ী সিদ্ধান্ত নিতে পারো।

## আমরা কীভাবে শিখব

প্রতিটি chapter-এ শেখার ধাপগুলো হবে:
1. **ঘটনা:** ByteBistro-তে কী সমস্যা দেখা দিল?
2. **সমস্যার কারণ:** আগের ব্যবস্থা কেন যথেষ্ট নয়?
3. **Mental model:** নতুন concept বোঝার সহজ ছবি।
4. **কীভাবে কাজ করে:** প্রয়োজনীয় terminology, resource ও component।
5. **Visualization:** Mermaid diagram, sequence ও state flow।
6. **Hands-on lab:** Minikube-এ নিজের হাতে পরীক্ষা।
7. **Experiment:** ফলাফল আগে অনুমান, পরে command চালিয়ে যাচাই।
8. **Failure analysis:** নিরাপদে failure তৈরি করে evidence দিয়ে diagnose।
9. **Checkpoint:** মুখস্থ নয়, বোঝাপড়া যাচাই।

YAML ও command হলো Kubernetes-এর behavior প্রকাশ ও পর্যবেক্ষণের মাধ্যম, শেখার চূড়ান্ত লক্ষ্য নয়।

## Chapter Roadmap

| Chapter | ByteBistro-র ঘটনা | বিষয় ও Chapter |
|---|---|---|
| 00 | একটি application চালাতে গিয়ে server, traffic ও failure-এর সমস্যা | [Foundation](chapters/00-kubernetes-foundation/README.md): Process, server, container, orchestration ও Kubernetes কেন |
| 01 | প্রথমবার Kubernetes-এ Backend চালানো | [First Workload](chapters/01-kubernetes-architecture/README.md): Cluster, Node, API Server ও প্রথম Pod |
| 02 | Pod-এর ভেতরে কী ঘটে এবং container restart কীভাবে কাজ করে | [Pods](chapters/02-pods/README.md): Shared network, lifecycle, identity ও multi-container |
| 03 | একটি Pod যথেষ্ট নয়; replacement ও release দরকার | [Workloads](chapters/03-workloads/README.md): ReplicaSet, Deployment, reconciliation, scaling, rollout ও rollback |
| 04 | User-রা কীভাবে application-এ পৌঁছাবে? | [Networking Journey](chapters/04-kubernetes-networking/README.md): Pod network → Service discovery → External traffic → Ingress |
| 05 | Environment অনুযায়ী configuration বদলাতে হবে | [Configuration](chapters/05-configuration/README.md): ConfigMap, Secret, environment variable ও mounted file |
| 06 | Container restart হলেও data টিকে থাকতে হবে | [Storage](chapters/06-storage/README.md): Volume, PV, PVC ও StorageClass |
| 07 | Node capacity ও Pod placement নিয়ে সিদ্ধান্ত | [Scheduling](chapters/07-scheduling/README.md): Scheduler, requests/limits, affinity, taints ও tolerations |
| 08 | Application healthy কি না এবং release নিরাপদ কি না | [Health & Probes](chapters/08-health-probes/README.md): Startup/readiness/liveness probe |
| 09 | কে কী করতে পারবে? | [Security](chapters/09-security/README.md): Authentication, authorization, RBAC, ServiceAccount |
| 10 | Kubernetes ভেতরে কীভাবে desired state বজায় রাখে | [Control Plane](chapters/10-control-plane/README.md): API Server, etcd, controllers, reconciliation ও watch |
| 11 | সমস্যা হলে evidence দিয়ে খুঁজে বের করা | [Troubleshooting](chapters/11-troubleshooting/README.md): Events, logs, metrics ও request-path diagnosis |
| 12 | Production-এ reliability ও operational trade-off | [Production Operations](chapters/12-production/README.md): HPA, PDB, rollout safety, observability ও backup |
| 13 | সব concept একত্রে প্রয়োগ | [ByteBistro Capstone](chapters/13-capstone/README.md): Application stack simulation, configuration, storage, security ও troubleshooting |

প্রতিটি chapter-এর মধ্যে সংশ্লিষ্ট hands-on lab-এর link দেওয়া আছে। Chapter-এর ক্রম ধরে এগোলে নতুন ধারণাগুলো আগের শেখার ওপর ভিত্তি করে তৈরি হবে। প্রয়োজন হলে যেকোনো Lab-এ সরাসরি ফিরে যেতে পারবে।

## Lab application image

Hands-on Lab-গুলোতে আলাদা ByteBistro application image build বা খুঁজতে হবে না। Application workload-এর জন্য `traefik/whoami:v1.11.0` ব্যবহার করব। এটি একটি ছোট HTTP server। Request পাঠালে response-এ request এবং container-এর তথ্য দেখায়। তাই Pod, Deployment, replica, Service, load balancing, Ingress ও troubleshooting-এর experiment করা যায়।

কিছু lab-এ `busybox` বা `curlimages/curl`-এর মতো helper image থাকতে পারে। সেগুলো application নয়; DNS lookup, HTTP request, shell command বা storage test-এর মতো নির্দিষ্ট lab utility হিসেবে ব্যবহৃত হয়। HPA lab-এ CPU load তৈরি করার জন্য আলাদা `registry.k8s.io/hpa-example` test image ব্যবহার করা হয়েছে; এটি ByteBistro application নয়, HPA demonstration-এর জন্য বিশেষভাবে তৈরি।

## Learning environment

Kubernetes cluster-ভিত্তিক hands-on Lab-এ **Minikube with Docker driver** ব্যবহার করব। প্রথম Container Lab-এ Docker Engine সরাসরি ব্যবহার হবে। কোনো Cloud account প্রয়োজন নেই।

| Tool | দায়িত্ব |
|---|---|
| Docker Engine | Minikube-এর Docker driver-কে local Kubernetes Node container চালাতে সাহায্য করে |
| Minikube | Local Kubernetes cluster create, start, stop ও delete করে |
| kubectl | Kubernetes API Server-এর মাধ্যমে resource inspect ও manage করে |
| Terminal | Command চালানো ও output/failure অনুসন্ধান |
| Git | Manifest ও tutorial পরিবর্তন track |

Official guides:
- [Minikube: Start](https://minikube.sigs.k8s.io/docs/start/)
- [Minikube: Drivers](https://minikube.sigs.k8s.io/docs/drivers/)
- [kubectl install](https://kubernetes.io/docs/tasks/tools/)

Linux-এ Minikube ও kubectl install করার পর Docker daemon চালু করে:

```bash
minikube start --driver=docker
kubectl config current-context
kubectl get nodes -o wide
minikube status
```

Current context-এর নাম `minikube` এবং Node-এর status `Ready` হলে environment প্রস্তুত। প্রথমবার Minikube চালু করলে Node image download করতে কিছুটা সময় লাগতে পারে।

Minikube-এর bundled kubectl সাময়িকভাবে ব্যবহার করা যায়:

```bash
minikube kubectl -- get nodes
```

তবে tutorial-এ সাধারণত `kubectl` command ব্যবহার করব, তাই এটি আলাদাভাবে install করে নেওয়া ভালো।

### Docker, Minikube ও kubectl এক জিনিস নয়

- **Docker Engine:** Minikube-এর Docker driver-কে Node container চালাতে সাহায্য করে।
- **Minikube:** সেই Node-এর মধ্যে local Kubernetes cluster তৈরি ও পরিচালনা করে।
- **kubectl:** Kubernetes API Server-এ request পাঠিয়ে Pod, Deployment, Node ইত্যাদি inspect ও manage করে।

```mermaid
flowchart TD
  YOU[Terminal] --> K[kubectl]
  K --> API

  MINI[Minikube] -->|Docker driver| D[Docker Engine]
  D --> N

  subgraph N["Minikube Node container"]
    subgraph CP["Control Plane components"]
      API["Kubernetes API Server"]
      SCH["kube-scheduler"]
      CM["Controller Manager"]
      API <-->|"watches and updates"| SCH
      API <-->|"watches and updates"| CM
    end

    subgraph NODE["Node components"]
      KL["kubelet"]
      CR["Container Runtime"]
      POD["Application Pod"]
      KL --> CR --> POD
    end

    API <-->|"watches and reports status"| KL
  end
```

এখানে Docker Engine-এর কাজ হলো Minikube Node-কে container হিসেবে চালানো। সেই Node-এর ভেতরে Kubernetes-এর CRI-compatible runtime, সাধারণত containerd, application-এর container চালায়। তাই Docker-কে সরাসরি Kubernetes Pod পরিচালনা করে বলে ভাববে না।

## Repository structure

```text
k8s-tutorial/
├── README.md
└── chapters/
    ├── 00-kubernetes-foundation/
    ├── 01-kubernetes-architecture/
    ├── 02-pods/
    ├── 03-workloads/
    ├── 04-kubernetes-networking/
    ├── 05-configuration/
    ├── 06-storage/
    ├── 07-scheduling/
    ├── 08-health-probes/
    ├── 09-security/
    ├── 10-control-plane/
    ├── 11-troubleshooting/
    ├── 12-production/
    └── 13-capstone/
```

প্রতিটি chapter-এর README-তে মূল পাঠ, সংশ্লিষ্ট lab-এর link, checkpoint ও next-chapter navigation থাকবে। Chapter 04-এর চারটি networking lesson-ও অন্য chapter-এর মতো একই README-তে ধারাবাহিকভাবে সাজানো হয়েছে। পুরোনো lesson path-গুলো থেকে মূল পাঠের সংশ্লিষ্ট অংশে যাওয়া যাবে।

## শেখার workflow

এই Conversation-কে interactive classroom এবং repository-কে স্থায়ী reference book হিসেবে ব্যবহার করো। এখানে প্রশ্ন করে concept পরিষ্কার করবে, আর নিজের machine-এ Lab চালিয়ে behavior পর্যবেক্ষণ করবে। পরে কোনো বিষয় মনে করতে হলে সংশ্লিষ্ট chapter-এ ফিরে যেতে পারবে।

## Prerequisites

Kubernetes আগে থেকে জানা বাধ্যতামূলক নয়। Terminal-এর সাধারণ ব্যবহার, software development-এর মৌলিক ধারণা এবং IP address/port/HTTP-এর প্রাথমিক পরিচিতি থাকলে সুবিধা হবে। প্রয়োজনীয় বিষয় chapter-এর মধ্যে ব্যাখ্যা করা হবে।

## শেখার নীতিমালা

- মুখস্থ নয়, কারণ বুঝে শেখা।
- প্রতিটি নতুন term প্রয়োজনের মুহূর্তে পরিচয় করানো।
- Kubernetes-এর behavior এবং cloud provider/add-on/third-party tool-এর behavior আলাদা করে চিহ্নিত করা।
- Lab-এ destructive command-এর scope পরিষ্কার রাখা।
- Expected output-এর পাশাপাশি failure state-ও বোঝা।
- Advanced topic পরে আসবে; শুরুতেই সব component-এর glossary চাপিয়ে দেওয়া হবে না।
