# Chapter 07: ByteBistro-র নতুন Worker কেন Pending?

[← Tutorial home](../../README.md) · [← Chapter 06: Storage](../06-storage/README.md)

## ByteBistro-র ঘটনা: Lunch rush-এর সময় নতুন worker চালু হচ্ছে না

দুপুর ১২টা। ByteBistro-তে order বেড়ে গেছে। Team background order processor-এর replica সংখ্যা ২ থেকে ৫ করতে চাইল। Deployment update হয়েছে, কিন্তু নতুন Pod-এর কয়েকটি `Pending` অবস্থায় রয়ে গেছে।

~~~bash
kubectl get pods -n bytebistro -o wide
~~~

পুরোনো Pod-গুলো চলছে। নতুন Pod object তৈরি হয়েছে, কিন্তু `NODE` column ফাঁকা। অর্থাৎ এখনো কোনো Node-এ schedule হয়নি। Team ভাবছে Kubernetes হয়তো container চালু করতে ভুলে গেছে। আসলে container চালানোর ধাপ এখনো আসেনি। আগে Pod-টির জন্য উপযুক্ত Node খুঁজে বের করতে হবে।

এই সিদ্ধান্তের দায়িত্ব Scheduler-এর।

একটি বিষয় মনে রেখো: Pod-এর `Pending` phase মানেই সবসময় Scheduler Node খুঁজে পাচ্ছে না, এমন নয়। Pod schedule হওয়ার পর image pull বা volume setup-এর জন্যও Pending থাকতে পারে। তাই `kubectl describe pod`-এর Events এবং `NODE` column দেখে কারণ নির্ধারণ করতে হবে।

## 1. Scheduler কীভাবে সিদ্ধান্ত নেয়?

Pod তৈরি হলে Scheduler তার জন্য উপযুক্ত Node খোঁজে। সহজভাবে Scheduler-এর কাজকে তিনটি ধাপে ভাগ করা যায়:

1. **Filter:** Pod-এর resource request, nodeSelector, affinity, taint/toleration এবং অন্যান্য constraint পূরণ করে এমন Node খুঁজে।
2. **Score:** যেসব Node শর্ত পূরণ করেছে, তাদের মধ্যে ranking তৈরি করে।
3. **Bind:** একটি Node বেছে নিয়ে Pod-কে সেই Node-এর সঙ্গে bind করে।

~~~mermaid
flowchart TD
  P["New ByteBistro Pod"] --> F["Filter: কোন Node-এ চালানো সম্ভব?"]
  F --> S["Score: feasible Node ranking"]
  S --> N["একটি Node নির্বাচন"]
  N --> B["Pod bind"]
  B --> K["Node-এর kubelet Pod চালানোর চেষ্টা করে"]
~~~

Scheduler শুধু যে Node-এ CPU usage সবচেয়ে কম, সেটি বেছে নেয় না। Pod-এর resource request, node affinity, taints/tolerations, topology এবং Scheduler-এর plugin-গুলোর নিয়ম বিবেচনা করে প্রথমে উপযুক্ত Node বেছে নেয়, তারপর সেগুলোর মধ্যে score নির্ধারণ করে।

Scheduler Pod-এর Node নির্বাচন করে; container চালায় না। Node-এর kubelet Pod specification দেখে Container Runtime-এর মাধ্যমে container চালায়। এই দায়িত্বের পার্থক্য Chapter 10-এ আবার দেখব।

## 2. Node-এর Capacity ও Allocatable

একটি Node-এর CPU ও memory সবটুকু application Pod-কে দেওয়া যায় না। Operating System এবং Kubernetes system component-এর জন্যও resource দরকার।

- **Capacity:** Node-এর মোট CPU ও memory capacity।
- **Allocatable:** System reservation বাদ দিয়ে Kubernetes workload-কে দেওয়ার জন্য available resource।

Scheduler Node-এর Allocatable resource থেকে আগে schedule হওয়া Pod-গুলোর request হিসাব করে দেখে, নতুন Pod-এর request মেটানোর মতো resource বাকি আছে কি না। Node-এর actual CPU usage কম হলেও request-গুলোর যোগফল Allocatable budget পূরণ করে ফেললে নতুন Pod schedule নাও হতে পারে।

~~~bash
kubectl describe node <node-name>
~~~

Output-এর `Capacity`, `Allocatable` এবং `Allocated resources` অংশ দেখো। `Allocated resources` অংশে Node-এ schedule হওয়া Pod-গুলোর declared **Requests ও Limits-এর হিসাব** দেখানো হয়। এটি ওই মুহূর্তে CPU বা memory-এর actual usage নয়। Actual usage দেখতে metrics-server থাকলে `kubectl top node <node-name>` ব্যবহার করতে পারো।

## 3. Resource Request ও Limit

Container-এর জন্য CPU ও memory request declare করা যায়:

~~~yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
~~~

- **Request:** Pod কোন Node-এ চলতে পারবে, তা হিসাব করার সময় Scheduler এই value ব্যবহার করে। সাধারণ application container-গুলোর request যোগ করে হিসাব করা হয়। Init container থাকলে scheduling calculation-এ আলাদা নিয়ম প্রযোজ্য।
- **Limit:** Container সর্বোচ্চ কত resource ব্যবহার করতে পারবে, তার সীমা। এটি Scheduler-এর placement request নয়; container চলার সময় runtime এটি enforce করে।
- `250m` মানে 0.25 CPU core।
- `128Mi` মানে 128 mebibytes memory।

Request actual usage নয়, আর request থাকলেই dedicated CPU core বরাদ্দ হয় না। Request CPU scheduling ও relative CPU weight-এ প্রভাব ফেলে। CPU limit ছাড়ালে container throttled হতে পারে। Memory limit ছাড়ালে container OOMKilled হতে পারে।

Node-এ actual usage কম হলেও request-গুলো Allocatable capacity পূরণ করে ফেললে নতুন Pod Pending হতে পারে। বিপরীতে request কম রাখলে Pod schedule হতে পারে, কিন্তু পরে actual usage বেশি হলে Node resource pressure তৈরি হতে পারে।

## 4. Pending Pod-এর কারণ বের করো

অনুমান না করে evidence পড়ি:

~~~bash
kubectl get pod <pod-name> -n bytebistro -o wide
kubectl describe pod <pod-name> -n bytebistro
kubectl get events -n bytebistro --sort-by=.metadata.creationTimestamp
kubectl describe node <node-name>
~~~

যদি `NODE` ফাঁকা থাকে, Pod এখনো schedule হয়নি। Events-এ `Insufficient cpu`, `Insufficient memory`, বা node selector/affinity match না হওয়ার কারণ দেখা যেতে পারে।

যদি Node assign করা থাকে, কিন্তু Pod এখনো Pending থাকে, তাহলে image pull, volume attach/mount বা container setup-এর Events-ও পরীক্ষা করো।

অন্য scheduling কারণ:
- nodeSelector বা affinity কোনো Node-এর সঙ্গে match করছে না।
- Taint-এর জন্য Pod-এর toleration নেই।
- PVC বা অন্য scheduling constraint unresolved।
- Cluster-এ উপযুক্ত Node নেই।

## 5. ByteBistro-র worker কোথায় চলতে পারবে?

কিছু workload-এর জন্য নির্দিষ্ট Node group দরকার হয়। যেমন, একটি batch worker শুধু general-purpose Node-এ চলবে। Kubernetes Node label ও Pod placement rule দিয়ে এই পছন্দ বা বাধ্যবাধকতা প্রকাশ করা যায়।

**Node label** হলো Node-এর metadata-তে রাখা key-value pair; যেমন `workload=general`। Selector এই label match করে Node বেছে নেয়। Label নিজে কোনো Node-কে reserve বা protect করে না। Taint-এর কাজ আলাদা: matching toleration না থাকা Pod-কে Node-এ schedule হতে বাধা দেওয়া.

### nodeSelector: সহজ hard requirement

~~~yaml
spec:
  nodeSelector:
    workload: general
~~~

এখানে Pod শুধু `workload=general` label-যুক্ত Node-এ schedule হতে পারবে। এমন Node না থাকলে Pod Pending থাকবে। এটি simple equality-based constraint।

### Node affinity: আরও expressive rule

~~~yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: workload
              operator: In
              values: ["general"]
~~~

- `requiredDuringScheduling`: Scheduling-এর সময় rule অবশ্যই match করতে হবে।
- `preferredDuringScheduling`: Rule match হলে Scheduler সেই Node-কে বেশি score দেবে, কিন্তু অন্য Node-ও বেছে নিতে পারে।
- `IgnoredDuringExecution`: Pod schedule হওয়ার পরে Node label বদলে গেলেও শুধু এই কারণে চলমান Pod evict করা হবে না।

Node affinity-এর `nodeAffinity` block-এর মধ্যে preferred rule এভাবে লেখা যায়:

~~~yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
            - key: workload
              operator: In
              values: ["general"]
~~~

এখানে weight 1 থেকে 100-এর মধ্যে preference-এর গুরুত্ব বোঝায়। Scheduler preference-টি score-এ বিবেচনা করে, কিন্তু অন্য feasible Node-ও বেছে নিতে পারে।

অর্থাৎ required rule Pod কোথায় শুরু হবে তা বাধ্যতামূলক করে, কিন্তু Node label পরিবর্তনের পর চলমান Pod সরিয়ে দেয় না।

### Taints ও tolerations: কোন Pod Node-এ আসতে পারবে?

Node label দিয়ে Pod-এর জন্য পছন্দের Node বেছে নেওয়া যায়। আর Taint দিয়ে Node জানায়, “বিশেষ অনুমতি ছাড়া এখানে Pod schedule কোরো না।”

ধরো, ByteBistro একটি Node শুধু payment workload-এর জন্য reserve করেছে। Node-এ taint দেওয়া হলো:

~~~bash
kubectl taint nodes <node-name> dedicated=payments:NoSchedule
~~~

যে Pod-এর matching toleration নেই, সেটি ওই Node-এ schedule হবে না। Payment Pod-এ toleration দিতে পারি:

~~~yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: payments
    effect: NoSchedule
~~~

Toleration Node-এর taint সরিয়ে দেয় না। Pod-কে ওই Node-এ schedule করবেই, এমন নিশ্চয়তাও দেয় না। এটি শুধু নির্দিষ্ট taint-এর কারণে Pod-কে বাদ পড়া থেকে রক্ষা করে। অন্য resource বা placement constraint-ও পূরণ করতে হবে।

প্রধান effect:
- `NoSchedule`: নতুন matching toleration ছাড়া Pod schedule হবে না।
- `PreferNoSchedule`: Scheduler সম্ভব হলে ওই Node এড়িয়ে চলবে।
- `NoExecute`: matching toleration না থাকলে চলমান Pod-ও evict হতে পারে।

### Pod affinity ও anti-affinity

কখনো Node label নয়, বরং অন্য Pod কোথায় চলছে সেটির ওপর placement নির্ভর করে।

- **Pod affinity:** নির্দিষ্ট label-এর Pod যে topology domain-এ চলছে, তার কাছাকাছি একই domain-এ চলতে চায়।
- **Pod anti-affinity:** নির্দিষ্ট Pod-এর সঙ্গে একই topology domain share করতে চায় না।

এখানে **topology domain** হলো Node বা zone-এর মতো group। `topologyKey: kubernetes.io/hostname` ব্যবহার করলে প্রতিটি Node আলাদা domain হয়। `topology.kubernetes.io/zone` ব্যবহার করলে zone অনুযায়ী domain তৈরি হয়।

উদাহরণস্বরূপ, একই Node-এ menu-worker replica একাধিক না রাখতে anti-affinity ব্যবহার করা যায়:

~~~yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: menu-worker
        topologyKey: kubernetes.io/hostname
~~~

এখানে একই `app: menu-worker` label-এর Pod একই hostname domain-এ থাকতে পারবে না। পর্যাপ্ত Node না থাকলে অতিরিক্ত replica Pending হতে পারে।

Hard affinity/anti-affinity rule দিলে উপযুক্ত topology domain না থাকলে Pod Pending হতে পারে। তাই production-এ rule বেছে নেওয়ার সময় cluster-এর বাস্তব Node/zone topology বুঝতে হবে।

## 6. Failure domain জুড়ে replica ছড়ানো

ByteBistro-এর তিনটি replica যদি একই Node-এ থাকে, সেই Node failure হলে তিনটিই একসঙ্গে unavailable হতে পারে। **Topology spread constraint** matching Pod-গুলোকে Node বা zone-এর মতো topology domain-এ যতটা সম্ভব balanced ভাবে ছড়িয়ে দিতে সাহায্য করে।

উদাহরণ:

~~~yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: menu-worker
~~~

- `topologyKey` বলে কোন label অনুযায়ী domain ভাগ হবে, এখানে zone।
- `maxSkew: 1` eligible topology domain-গুলোর মধ্যে matching Pod count-এর imbalance কতটা হতে পারবে তা নির্ধারণ করে। সহজভাবে, Scheduler সবচেয়ে কম Pod থাকা eligible domain-এর count-এর সঙ্গে অন্য domain-এর count তুলনা করে। তাই কোন Node/zone eligible হবে, সেটিও ফলাফলে প্রভাব ফেলে।
- `whenUnsatisfiable: DoNotSchedule` মানে balance rule পূরণ করা না গেলে Pod schedule করা হবে না।

Single-node Minikube-এ multi-Node বা multi-zone spread বাস্তবে পরীক্ষা করা যাবে না। Lab-এ placement rule ও Pending reason শেখা হবে; production-এ একাধিক Node/zone দরকার।

## 7. Lab 07: Worker schedule করো, তারপর আটকে দাও

[Lab 07: Requests, limits ও node placement](labs/07-scheduling-resources.md)

Lab-এ ByteBistro-র worker Deployment তৈরি করবে। একটি dedicated lab label দিয়ে Node placement নির্ধারণ করবে। তারপর ভুল selector দিয়ে Pod Pending করিয়ে Scheduler Events থেকে কারণ বের করবে, এবং selector ঠিক করে Pod schedule করবে।

## Checkpoint

1. Pod Pending হলেই কি Scheduler failure বোঝায়?
2. Capacity ও Allocatable-এর পার্থক্য কী?
3. Scheduler request দেখে কেন, actual usage দেখে সরাসরি placement করে না কেন?
4. CPU limit ও memory limit ছাড়ালে কী হতে পারে?
5. required ও preferred node affinity-এর পার্থক্য কী?
6. Toleration কি Node taint remove করে বা Pod-কে Node-এ টেনে নেয়?
7. Pod affinity/anti-affinity-তে topologyKey কী বোঝায়?
8. Topology spread-এর maxSkew কী নিয়ন্ত্রণ করে?
9. Single-node cluster-এ topology spread-এর সীমাবদ্ধতা কী?

## Next Chapter

[Chapter 08: Application Health ও Probes](../08-health-probes/README.md)

Pod সঠিক Node-এ schedule হচ্ছে। কিন্তু Pod Running হলেই কি application customer-এর request নিতে প্রস্তুত? পরের chapter-এ ByteBistro-র সেই সমস্যা দেখব।
