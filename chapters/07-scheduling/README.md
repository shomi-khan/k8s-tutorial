# Chapter 07: ByteBistro-র নতুন Worker কেন Pending?

[← Tutorial home](../../README.md) · [← Chapter 06: Storage](../06-storage/README.md)

## ByteBistro-র ঘটনা: Lunch rush-এর সময় নতুন worker চালু হচ্ছে না

দুপুর ১২টা। ByteBistro-তে order বেড়ে গেছে। Team background order processor-এর replica ২ থেকে ৫ করতে চাইল। Deployment update হয়েছে, কিন্তু নতুন Pod-গুলোর কয়েকটি Pending অবস্থায় পড়ে আছে।

~~~bash
kubectl get pods -n bytebistro -o wide
~~~

পুরোনো Pod চলছে। নতুন Pod তৈরি হয়েছে, কিন্তু কোনো Node-এ জায়গা পাচ্ছে না। Team-এর ধারণা, Kubernetes container start করতে ভুলে গেছে। কিন্তু container এখনো start-ই হয়নি। আগে ঠিক করতে হবে Pod-টি কোন Node-এ চলবে।

এই সিদ্ধান্তের দায়িত্ব Scheduler-এর।

## 1. Scheduler কীভাবে সিদ্ধান্ত নেয়?

Pod তৈরি হলে উপযুক্ত Node খুঁজতে হয়। Scheduler প্রথমে দেখে কোন Node-গুলো Pod-এর requirements পূরণ করতে পারে। তারপর feasible Node-গুলোর মধ্যে score করে একটি বেছে নেয় এবং Pod-কে সেই Node-এর সঙ্গে bind করে।

~~~mermaid
flowchart TD
  P["New ByteBistro Pod"] --> F["Filter: কোন Node-এ চালানো সম্ভব?"]
  F --> S["Score: feasible Node ranking"]
  S --> N["একটি Node নির্বাচন"]
  N --> B["Pod bind"]
  B --> K["Node-এর kubelet Pod চালানোর চেষ্টা করে"]
~~~

Scheduler “যে Node-এ CPU usage সবচেয়ে কম” সেটি বেছে নেয়, এমন সরল নিয়ম নয়। Resource availability, affinity, taints ও অন্যান্য scheduling rule বিবেচনায় আসে।

## 2. Node-এর capacity শেষ হয়ে গেলে?

Node-এর সব CPU ও memory Pod-কে দেওয়া যায় না। Operating system ও Kubernetes system component-এর জন্যও resource দরকার। Scheduler Node-এর Allocatable capacity বিবেচনা করে।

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

- Request Scheduler-এর placement হিসাবের input।
- Limit runtime-এ container resource consumption-এর upper bound।
- 250m মানে 0.25 CPU core।
- Memory limit ছাড়ালে container OOMKilled হতে পারে; CPU limit হলে throttling হতে পারে।

Request actual usage নয়, আর request থাকলেই dedicated CPU core বরাদ্দ হয় না।

## 3. Pending Pod-এর কারণ বের করো

অনুমান না করে evidence পড়ি:

~~~bash
kubectl describe pod <pod-name> -n bytebistro
kubectl get events -n bytebistro --sort-by=.metadata.creationTimestamp
kubectl describe node <node-name>
~~~

Events-এ Insufficient cpu, Insufficient memory বা scheduling constraint-এর কারণ দেখা যেতে পারে। অন্য কারণও থাকতে পারে:
- কোনো Node-এ পর্যাপ্ত allocatable CPU বা memory নেই।
- nodeSelector বা affinity কোনো Node-এর সঙ্গে match করছে না।
- Taint-এর জন্য Pod-এর toleration নেই।
- PVC বা অন্য scheduling constraint unresolved।
- Cluster-এ উপযুক্ত Node নেই।

## 4. ByteBistro-র worker কোথায় চলতে পারবে?

কিছু workload-এর জন্য নির্দিষ্ট Node group দরকার হয়। যেমন, একটি batch worker শুধু general-purpose Node-এ চলবে।

### nodeSelector

~~~yaml
spec:
  nodeSelector:
    workload: general
~~~

এমন label-সহ Node না থাকলে Pod schedule হবে না।

### Node affinity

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

Required rule না মিললে Pod schedule হবে না। Preferred rule hard guarantee নয়।

### Taints ও tolerations

একটি Node শুধু payment workload-এর জন্য reserve করা হলে taint দেওয়া যায়। Matching toleration ছাড়া সাধারণ Pod সেখানে schedule হবে না। Toleration taint remove করে না; শুধু Pod-কে ওই taint সহ্য করার অনুমতি দেয়।

~~~yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: payments
    effect: NoSchedule
~~~

### Pod affinity ও anti-affinity

কিছু workload একে অপরের কাছাকাছি বা আলাদা topology-তে রাখতে হয়। Pod affinity/anti-affinity label selector ও topology key ব্যবহার করে এই সম্পর্ক প্রকাশ করে। অতিরিক্ত hard constraint scheduling কঠিন করে তুলতে পারে।

## 5. Failure domain জুড়ে replica ছড়ানো

সব replica একই Node-এ থাকলে Node failure-এ সবগুলো একসঙ্গে unavailable হতে পারে। Topology spread constraint replica-কে Node বা zone-এর মতো topology domain-এ ছড়িয়ে দিতে সাহায্য করে।

Single-node Minikube-এ multi-Node spread বা zone resilience পরীক্ষা করা যাবে না। Lab-এ placement rule ও Pending reason শেখা হবে; production-এ একাধিক Node/zone দরকার।

## 6. Lab 07: Worker schedule করো, তারপর আটকে দাও

[Lab 07: Requests, limits ও node placement](labs/07-scheduling-resources.md)

Lab-এ ByteBistro-র worker Deployment তৈরি করবে। Node label ও nodeSelector দিয়ে placement নির্ধারণ করবে। তারপর ভুল selector দিয়ে Pod Pending করিয়ে Scheduler Events থেকে কারণ বের করবে, এবং selector ঠিক করে Pod schedule করবে।

## Checkpoint

1. ByteBistro-র নতুন worker Pending কেন ছিল?
2. Scheduler ও kubelet-এর দায়িত্ব কীভাবে আলাদা?
3. Request এবং limit-এর পার্থক্য কী?
4. CPU limit ও memory limit ছাড়ালে কী হতে পারে?
5. Pod Pending হলে scheduler Events কোথায় দেখবে?
6. Toleration কি Node taint remove করে?
7. Single-node cluster-এ topology spread-এর সীমাবদ্ধতা কী?

## Next Chapter

[Chapter 08: Application Health ও Probes](../08-health-probes/README.md)

Pod সঠিক Node-এ schedule হচ্ছে। কিন্তু Pod Running হলেই কি application customer-এর request নিতে প্রস্তুত? পরের chapter-এ ByteBistro-র সেই সমস্যা দেখব।
