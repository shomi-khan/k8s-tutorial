# Chapter 12: Production-এ ByteBistro চালু রাখা

[← Tutorial home](../../README.md) · [← Chapter 11: Troubleshooting](../11-troubleshooting/README.md)

ByteBistro-র traffic শুধু বাড়ছে না, traffic-এর pattern-ও বদলাচ্ছে। Lunch time-এ request বেড়ে যায়, রাতে কমে। নতুন release deploy করতে হবে, কিন্তু customer order যেন মাঝপথে হারিয়ে না যায়। একটি Pod বা Node failure হলেও পুরো service বন্ধ হওয়া চলবে না।

Production readiness মানে অনেক YAML যোগ করা নয়। এটি capacity, availability, deployment safety, observability, backup এবং incident response-এর মধ্যে trade-off বোঝা।

## 1. Reliability-এর লক্ষ্য কী?

প্রথমে application-এর user-facing behavior থেকে objective নির্ধারণ করো:
- কত শতাংশ request সফল হওয়া দরকার?
- Response latency কত হওয়া গ্রহণযোগ্য?
- কতক্ষণ downtime সহ্য করা যাবে?
- Data loss-এর সর্বোচ্চ সীমা কত?
- Incident হলে recovery time কত?

**SLI (Service Level Indicator)** হলো reliability মাপার metric, যেমন successful request ratio বা latency percentile। **SLO (Service Level Objective)** হলো সেই metric-এর target। **SLA** হলো customer-এর সঙ্গে service commitment, অনেক সময় contractual consequence-সহ।

উদাহরণ: ByteBistro ঠিক করল, এক মাসে successful request ratio কমপক্ষে 99.9% রাখতে হবে। এটি SLO; successful request ratio হলো SLI। Target-এর বাইরে যতটুকু failure অনুমোদিত, সেটিই error budget। Error budget শেষ হয়ে গেলে নতুন feature release-এর চেয়ে reliability improvement-কে অগ্রাধিকার দেওয়া যুক্তিযুক্ত হতে পারে। SLA-তে একই target customer-এর সঙ্গে contractual commitment হতে পারে, যেখানে breach হলে নির্দিষ্ট consequence থাকে।

Availability শুধু Pod count নয়। Database, DNS, Load Balancer, network, external dependency এবং application correctness সবই end-to-end reliability-তে প্রভাব ফেলে।

## 2. Replica ও failure domain

তিনটি replica একই Node-এ থাকলে Node failure-এ তিনটিই unavailable হতে পারে। Production-এ replica-কে Node বা zone জুড়ে ছড়িয়ে দিতে topology spread/anti-affinity কাজে লাগে। তবে একাধিক Node/zone, storage, network এবং control-plane capacity-ও থাকতে হবে।

```mermaid
flowchart TD
  S["Service"] --> A["Zone A"]
  S --> B["Zone B"]
  S --> C["Zone C"]
  A --> P1["Pod 1"]
  B --> P2["Pod 2"]
  C --> P3["Pod 3"]
```

Diagram-টি ধারণাগত। এখানে প্রতিটি zone আলাদা failure domain। Node failure হলে অন্য Node-এর replica traffic নিতে পারে; পুরো zone failure হলেও অন্য zone-এর replica service চালু রাখতে সাহায্য করে। তবে database, storage, network ও external dependency-ও failure domain জুড়ে resilient হতে হবে। Single-node Minikube-এ Node বা zone redundancy পরীক্ষা করা সম্ভব নয়।

## 3. Resource planning

Requests Scheduler-কে placement decision নিতে সাহায্য করে; limits runtime-এ resource consumption constrain করে। Production sizing-এ:
- Representative load test চালাও।
- CPU/memory usage এবং latency observe করো।
- Request এমনভাবে set করো যাতে scheduler realistic capacity plan করতে পারে।
- Memory limit খুব কম হলে OOMKilled হতে পারে।
- CPU limit খুব tight হলে throttling latency বাড়াতে পারে।
- Node allocatable capacity, system daemon ও burst headroom বিবেচনা করো।

শুধু average usage দেখে sizing কোরো না। Peak, startup, batch job ও failover scenario বিবেচনা করো।

## 4. Horizontal Pod Autoscaler

**HPA** metric অনুযায়ী Deployment/StatefulSet-এর replica count adjust করতে পারে। CPU utilization-based HPA-এর জন্য সাধারণত container CPU request প্রয়োজন, কারণ utilization request-এর তুলনায় হিসাব করা হয়।

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: menu-api
  namespace: bytebistro
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: menu-api
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

HPA controller current metric ও target metric তুলনা করে desired replica count হিসাব করে। একটি metric-এর সহজ mental model:

**desired replicas = ceil(current replicas × current metric / target metric)**

তারপর ফল minReplicas ও maxReplicas-এর মধ্যে সীমাবদ্ধ হয়। যেমন 2টি replica-তে average CPU utilization 80%, আর target 50% হলে হিসাব দাঁড়ায় ceil(2 × 80 / 50) = 4 replica। একাধিক metric থাকলে HPA প্রতিটির desired count হিসাব করে এবং সাধারণত সবচেয়ে বড় count বেছে নেয়।

CPU utilization হলো container-এর actual CPU usage, তার CPU request-এর তুলনায় percentage। তাই CPU utilization-based HPA-এর জন্য CPU request দরকার। Request না থাকলে utilization হিসাব করা যায় না। HPA Resource metrics ছাড়াও custom বা external metric ব্যবহার করতে পারে; এই example CPU metric ব্যবহার করছে।

HPA replica count পরিবর্তন করে, কিন্তু Node capacity তৈরি করে না। Cluster autoscaler বা managed node autoscaling আলাদা infrastructure-level mechanism। Metric source unavailable হলে HPA সঠিকভাবে scale decision নিতে পারে না।

## 5. PodDisruptionBudget

**PodDisruptionBudget (PDB)** voluntary disruption-এর সময় একটি workload-এর কত Pod available থাকা দরকার তা নির্ধারণে সাহায্য করে। যেমন Node drain-এর মতো eviction workflow-এ PDB বিবেচনা করা হয়।

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: menu-api
  namespace: bytebistro
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: menu-api
```

PDB মূলত Eviction API দিয়ে হওয়া voluntary disruption নিয়ন্ত্রণ করে; যেমন `kubectl drain` Node maintenance-এর সময় Pod evict করতে গেলে PDB বিবেচনা করা হয়। `minAvailable` বা `maxUnavailable` দিয়ে কত Pod available থাকতে হবে তা নির্ধারণ করা যায়; একটি PDB-তে দুটো একসঙ্গে ব্যবহার করা যায় না।

PDB involuntary failure আটকায় না। Node হঠাৎ crash করলে PDB Pod বাঁচাতে পারবে না। সরাসরি `kubectl delete pod` করলেও PDB সাধারণত সেটি আটকায় না। Deployment-এর rolling update নিজের `maxSurge` ও `maxUnavailable` strategy দিয়ে নিয়ন্ত্রিত হয়; PDB সেই rollout strategy-এর বিকল্প নয়। PDB ভুলভাবে strict হলে drain আটকে যেতে পারে।

## 6. Graceful termination ও rollout

Pod delete বা rollout হলে Kubernetes Pod-কে Terminating state-এ নেয়। একই সময়ে EndpointSlice-এ Pod-টির endpoint terminating হিসেবে চিহ্নিত হয় এবং সাধারণত নতুন traffic-এর জন্য আর ready থাকে না। এই update ও traffic routing-এর পরিবর্তন সব component-এ এক মুহূর্তে সম্পন্ন হয় না। Configured `preStop` hook চলতে পারে; এরপর container-এর PID 1 process-কে SIGTERM পাঠানো হয়। `terminationGracePeriodSeconds` শেষ হওয়ার আগে application exit না করলে kubelet SIGKILL পাঠাতে পারে। Default grace period সাধারণত 30 seconds, এবং `preStop` hook-এর সময়ও এই grace period-এর মধ্যেই গণনা হয়।

Graceful shutdown-এর সময় application-কে:
1. নতুন request গ্রহণ বন্ধ করতে হবে।
2. চলমান request শেষ করার সুযোগ দিতে হবে।
3. প্রয়োজনীয় cleanup করতে হবে।
4. নির্ধারিত grace period শেষ হওয়ার আগেই exit করতে হবে।

Readiness probe ও lifecycle hook graceful shutdown-এর অংশ হতে পারে। Deployment strategy-তে `maxSurge`, `maxUnavailable` এবং readiness configuration release behavior নিয়ন্ত্রণে সাহায্য করে।

**Rolling update** সবসময় zero downtime guarantee করে না। Backward-compatible API/schema change, database migration sequencing, connection draining এবং client retry behavior গুরুত্বপূর্ণ।

## 7. Observability: system কী করছে?

তিনটি সাধারণ signal:
- **Metrics:** কত request, কত latency, কত error, CPU/memory usage।
- **Logs:** application/component কী ঘটনার কথা বলেছে।
- **Traces:** একটি request একাধিক service পেরিয়ে কোথায় সময় ব্যয় করেছে।

Kubernetes core metrics ও event দেয়, কিন্তু production observability-এর জন্য Prometheus, Grafana, OpenTelemetry বা managed platform ব্যবহার করা হতে পারে। Tool install করাই observability নয়; actionable dashboard, alert ও runbook দরকার।

## 8. Backup ও disaster recovery

PVC থাকলেই backup হয় না। Persistent storage disk loss, accidental deletion, ransomware বা logical corruption থেকে data নিজে রক্ষা করে না।

ধরো ByteBistro-র RPO 15 মিনিট এবং RTO 1 ঘণ্টা। এর অর্থ incident হলে সর্বোচ্চ 15 মিনিটের data loss গ্রহণযোগ্য, আর service 1 ঘণ্টার মধ্যে ফিরিয়ে আনতে হবে। Backup frequency, point-in-time recovery এবং restore procedure এই objective পূরণ করতে হবে।

Database-এর জন্য:
- Application-consistent backup ও restore পরীক্ষা।
- Point-in-time recovery প্রয়োজন কি না নির্ধারণ।
- Backup অন্য failure domain/account-এ রাখা।
- RPO (কত data loss গ্রহণযোগ্য) ও RTO (কত সময়ে recovery দরকার) নির্ধারণ।
- Restore drill চালানো।

Kubernetes manifest backup এবং application data backup আলাদা বিষয়। etcd backup cluster state recovery-তে সাহায্য করে, কিন্তু database backup-এর বিকল্প নয়।

## 9. Security ও operational hygiene

- Least privilege RBAC ও ServiceAccount।
- Secret encryption at rest, rotation এবং external secret manager।
- NetworkPolicy ও Pod security controls।
- Image scanning, trusted registry, immutable tag/digest ও patching।
- Audit log ও API access monitoring।
- Resource quota/limit range দিয়ে namespace-level guardrail।
- Change review, rollout observation ও rollback plan।

## 10. Lab 12: HPA ও PDB

[Lab 12: Autoscaling ও disruption budget](labs/12-autoscaling-reliability.md)

Lab-এ metrics-server enable করবে, CPU request-সহ Deployment তৈরি করবে, HPA configure করবে এবং load generator দিয়ে scale observe করবে। তারপর PDB তৈরি করে `currentHealthy`, `desiredHealthy` ও `disruptionsAllowed` status inspect করবে। Single-node Minikube-এ Node drain দিয়ে safe disruption experiment করা হবে না; এই সীমাবদ্ধতা বুঝে PDB status পড়বে।

## Checkpoint

1. HPA ও Cluster Autoscaler-এর দায়িত্ব কীভাবে আলাদা?
2. CPU utilization HPA-এর জন্য request দরকার কেন?
3. PDB কি Node crash আটকায়?
4. Pod graceful shutdown-এ application-এর কী দায়িত্ব?
5. PVC থাকলেই backup হয়েছে বলা যায় কি?
6. SLI, SLO ও SLA কীভাবে আলাদা?
7. Production reliability-তে failure domain কেন গুরুত্বপূর্ণ?

## Next Chapter

[Chapter 13: ByteBistro Capstone](../13-capstone/README.md)

এবার আগের chapter-এর concept একত্র করে একটি ছোট কিন্তু বাস্তবসম্মত application stack deploy, expose, configure, persist ও troubleshoot করব।

## Further Reading

- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Pod Disruption Budget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Observability](https://kubernetes.io/docs/concepts/cluster-administration/observability/)
