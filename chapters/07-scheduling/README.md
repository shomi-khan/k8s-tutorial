# Chapter 07: কোন Node-এ কোন Pod চলবে?

[← Tutorial home](../../README.md) · [← Chapter 06: Storage](../06-storage/README.md)

ByteBistro-র order processing, menu API ও background worker এখন একাধিক Pod-এ চলছে। কিন্তু সব Pod কি যেকোনো Node-এ চালানো যায়? Node-এর CPU ও memory সীমিত। Database-adjacent worker-কে নির্দিষ্ট hardware-এ চালাতে হতে পারে। Kubernetes কীভাবে ঠিক করে কোন Pod কোথায় চলবে?

এই chapter-এ Scheduler এবং resource-aware placement শিখব।

## 1. Scheduler-এর কাজ

Pod তৈরি হলে শুরুতে তার `spec.nodeName` নির্দিষ্ট নাও থাকতে পারে। Kubernetes Scheduler উপযুক্ত Node নির্বাচন করে এবং Pod-কে সেই Node-এ bind করে। Node-এর kubelet এরপর Pod চালানোর দায়িত্ব নেয়।

```mermaid
flowchart TD
  P["Pod without assigned Node"] --> S["Scheduler"]
  S --> F["Filter: feasible Nodes"]
  F --> C["Score: rank feasible Nodes"]
  C --> N["Choose a Node"]
  N --> B["Bind Pod to Node"]
  B --> K["Node kubelet starts Pod"]
```

Scheduler সাধারণভাবে আগে infeasible Node বাদ দেয়, তারপর feasible Node-গুলোর score করে একটি বেছে নেয়। এটি “সবচেয়ে কম CPU ব্যবহার হচ্ছে এমন Node” বেছে নেওয়ার সরল নিয়ম নয়। অনেক scheduling constraint একসঙ্গে বিবেচনা করা হয়।

## 2. Requests ও Limits

Container-এর জন্য CPU ও memory request/limit declare করা যায়।

- **Request:** Scheduling-এর সময় resource requirement হিসেবে ব্যবহৃত হয়। Node-এর allocatable resource থেকে request বিবেচনা করে Pod fit কি না দেখা হয়।
- **Limit:** Container resource consumption-এর upper bound। CPU limit হলে throttling হতে পারে; memory limit ছাড়ালে container OOMKilled হতে পারে।

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

CPU-র `250m` মানে 0.25 CPU core। Memory-র `Mi` হলো mebibyte, আর `Gi` হলো gibibyte।

Request বাস্তব usage-এর guarantee নয়; এটি scheduling reservation/placement হিসাবের input। Limit request-এর চেয়ে ছোট হলে configuration অযৌক্তিক হতে পারে এবং Pod admission fail করতে পারে।

## 3. Node-এর allocatable capacity

Node-এর total hardware resource-এর সবটুকু Pod-এর জন্য available নয়। System component-এর জন্য কিছু resource reserve থাকে। Scheduler Node-এর allocatable capacity ও ইতোমধ্যে scheduled Pod-এর requests দেখে।

```bash
kubectl describe node
kubectl top nodes
kubectl top pods -A
```

`kubectl top` চালাতে metrics-server দরকার। Minikube-এ addon enable করতে হতে পারে:

```bash
minikube addons enable metrics-server
```

Metrics না থাকলেও `kubectl describe node`-এর Allocated resources অংশ দেখা যায়।

## 4. Pod কেন Pending হতে পারে?

একটি Pod Pending থাকতে পারে কারণ:
- কোনো Node-এ পর্যাপ্ত allocatable CPU বা memory নেই।
- nodeSelector বা affinity কোনো Node-এর সঙ্গে match করছে না।
- Taint-এর জন্য Pod-এর toleration নেই।
- PVC বা অন্য scheduling constraint unresolved।
- Cluster-এ উপযুক্ত Node নেই।

Pod-এর Events-এ scheduler-এর reason পাওয়া যায়:

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## 5. Placement control

### nodeSelector

সহজ label-based constraint:

```yaml
spec:
  nodeSelector:
    workload: general
```

Node-এর label না থাকলে Pod schedule হবে না।

### Node affinity

আরও expressive required/preferred rule:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: workload
              operator: In
              values: ["general"]
```

Required rule না মিললে Pod schedule হবে না। Preferred rule scheduler-এর score-এ প্রভাব ফেলে, hard guarantee নয়।

### Taints ও tolerations

Node-এ taint থাকলে matching toleration ছাড়া Pod সেখানে schedule হবে না। Toleration taint-কে remove করে না; শুধু Pod-কে ওই taint সহ্য করার অনুমতি দেয়। অন্য scheduling constraint তখনও প্রযোজ্য।

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: payments
    effect: NoSchedule
```

### Pod affinity / anti-affinity

একটি Pod অন্য Pod-এর কাছাকাছি বা আলাদা topology-তে রাখতে চাইলে affinity/anti-affinity ব্যবহার করা যায়। এটি label selector ও topology key-এর ওপর নির্ভর করে। অতিরিক্ত hard constraint scheduling কঠিন করে তুলতে পারে।

## 6. Topology spread

একই application-এর replica যেন সবগুলো এক Node বা zone-এ জমা না হয়, তার জন্য topology spread constraint ব্যবহার করা যায়। এটি failure domain জুড়ে replica ছড়িয়ে দিতে সাহায্য করে। Single-node Minikube-এ বাস্তব multi-Node spread দেখা যাবে না; concept ও manifest বোঝা যাবে।

## 7. Lab 07: Scheduling experiment

[Lab 07: Requests, limits ও node placement](labs/07-scheduling-resources.md)

Lab-এ Node label, nodeSelector, resource requests/limits এবং Pending Pod-এর scheduler Events পরীক্ষা করবে। Single-node Minikube-এর সীমাবদ্ধতা আলাদা করে দেখবে।

## Checkpoint

1. Scheduler ও kubelet-এর দায়িত্ব কীভাবে আলাদা?
2. Request এবং limit-এর পার্থক্য কী?
3. CPU limit ও memory limit ছাড়ালে কী ধরনের behavior হতে পারে?
4. Pod Pending হলে scheduler Events কোথায় দেখবে?
5. Toleration কি Node taint remove করে?
6. Single-node cluster-এ topology spread-এর বাস্তব সীমাবদ্ধতা কী?

## Next Chapter

[Chapter 08: Application Health ও Probes](../08-health-probes/README.md)

Pod Running দেখালেই application request নিতে প্রস্তুত, এমন নয়। এবার startup, readiness ও liveness আলাদা করে বুঝব।

## Further Reading

- [Kubernetes Scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
