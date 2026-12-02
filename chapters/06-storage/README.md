# Chapter 06: ByteBistro-র Data কোথায় থাকবে?

[← Tutorial home](../../README.md) · [← Chapter 05: Configuration](../05-configuration/README.md)

ByteBistro-র Backend এখন Deployment দিয়ে চলছে। নতুন version release হলে Pod বদলাতে পারে, Node বদলাতে পারে, আবার container restart-ও হতে পারে। কিন্তু Order-এর data, uploaded invoice বা application-এর তৈরি file কি container-এর নিজের filesystem-এ রাখা নিরাপদ?

এই chapter-এর মূল প্রশ্ন: **Compute replaceable হতে পারে, কিন্তু data-এর lifecycle কীভাবে manage করব?**

## 1. Container filesystem কেন যথেষ্ট নয়?

Container-এর writable layer নির্দিষ্ট container instance-এর সঙ্গে যুক্ত। Kubernetes যখন container instance replace করে, তখন নতুন instance image-এর filesystem থেকে শুরু হয়। আগের instance-এর writable layer-এ রাখা file নতুন instance-এ নির্ভরযোগ্যভাবে পাওয়া যায় না। তাই application-এর গুরুত্বপূর্ণ data শুধু container filesystem-এ রাখা নিরাপদ নয়। Chapter 00-এর Docker Lab-এ `docker stop` করে একই container object `docker start` করেছিলে, তাই তার writable layer অক্ষত ছিল। কিন্তু Kubernetes-এ kubelet container restart করলে নতুন container instance তৈরি হতে পারে। তাই Kubernetes workload-এর writable layer-কে স্থায়ী storage হিসেবে ব্যবহার করা উচিত নয়।

একই Pod-এর container-গুলোর মধ্যে temporary data ভাগ করতে `emptyDir` ব্যবহার করা যায়। Pod তৈরি হলে emptyDir volume তৈরি হয়। Pod-এর container restart হলেও data থাকে, কিন্তু Pod object delete হলে emptyDir-ও delete হয়।

~~~mermaid
flowchart TD
  POD["Pod"] --> C1["Container A"]
  POD --> C2["Container B"]
  POD --> E["emptyDir volume"]
  E --> C1
  E --> C2
  POD -. "Pod deleted" .-> LOST["emptyDir data removed"]
~~~

তাই emptyDir cache, scratch space বা একই Pod-এর container-গুলোর মধ্যে temporary file sharing-এর জন্য উপযুক্ত। Order-এর স্থায়ী data রাখার জন্য এটি যথেষ্ট নয়।

## 2. Volume: Pod-এর সঙ্গে যুক্ত storage

Kubernetes **Volume** হলো Pod-এর container-কে storage ব্যবহারের সুযোগ দেওয়ার ব্যবস্থা। এই storage Node-এর local directory, network storage, cloud disk বা অন্য storage system-এ থাকতে পারে।

Pod specification-এ Volume declare করে container-এর filesystem path-এ mount করা হয়। Container restart হলেও একই Pod-এর Volume mount অক্ষত থাকে। কিন্তু Pod delete হলে volume-এর fate নির্ভর করে Volume type-এর ওপর। যেমন emptyDir মুছে যায়; PVC-backed storage আলাদা PersistentVolume lifecycle অনুসরণ করতে পারে।

## 3. PersistentVolume ও PersistentVolumeClaim

ByteBistro-র order data Pod-এর lifecycle-এর বাইরে রাখতে চাই। কিন্তু application developer-কে প্রতিটি cloud disk বা storage system-এর implementation detail জানাতে চাই না।

Kubernetes-এ application **PersistentVolumeClaim (PVC)** তৈরি করে storage চায়। PVC হলো storage-এর request, disk নয়।

- **PersistentVolume (PV):** Cluster-scoped Kubernetes object, যা কোনো storage resource-কে represent করে। এর পেছনে disk, network storage বা cloud volume থাকতে পারে। PV object নিজে physical disk নয়।
- **PersistentVolumeClaim (PVC):** Application-এর storage request, যেমন capacity ও access mode।
- **StorageClass:** কোন provisioner ও কোন configuration ব্যবহার করে storage তৈরি হবে, তা নির্ধারণ করে।

~~~mermaid
flowchart TD
  APP["Pod"] --> M["Volume mount"]
  M --> PVC["PersistentVolumeClaim<br/>Storage request"]
  PVC --> PV["PersistentVolume<br/>Bound storage resource"]
  PV --> BACK["Storage backend<br/>disk / network / cloud"]
  PVC -. "requests class" .-> SC["StorageClass"]
  SC --> PROV["Provisioner"]
  PROV -. "creates / prepares" .-> BACK
~~~

PVC একটি Namespace-এর resource। তাই Pod-কে একই Namespace-এর PVC reference করতে হয়। অন্যদিকে PV পুরো cluster-এর জন্য একটি resource। PVC ও PV-এর capacity, access mode এবং StorageClass-এর শর্ত মিললে Kubernetes claim-টিকে PV-এর সঙ্গে bind করে। PVC-এর status `Bound` হলে claim একটি PV-এর সঙ্গে যুক্ত হয়েছে।

## 4. Dynamic provisioning: প্রয়োজন হলে storage তৈরি

আগে administrator-কে application-এর জন্য PV তৈরি করে রাখতে হতো। **Dynamic provisioning**-এ PVC একটি StorageClass reference করলে সেই class-এর provisioner প্রয়োজন অনুযায়ী storage তৈরি করতে পারে। তৈরি হওয়া storage-এর জন্য PV object তৈরি হয় এবং PVC তার সঙ্গে bind হয়।

~~~yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
  namespace: bytebistro
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
~~~

এখানে application 1Gi storage চাইছে। `storageClassName: standard` বলে কোন StorageClass ব্যবহার করতে হবে। এই নাম সব cluster-এ একই হবে না। Minikube-এর default StorageClass environment অনুযায়ী hostPath-based provisioner ব্যবহার করতে পারে; Production-এ cloud disk বা distributed storage backend হতে পারে।

PVC manifest-এর field-গুলো এভাবে পড়বে:

- **`kind: PersistentVolumeClaim`**: storage request object তৈরি করে।
- **`metadata`**: claim-এর নাম ও Namespace রাখে।
- **`spec`**: storage-এর চাহিদা নির্ধারণ করে।
- **`accessModes`**: claim কীভাবে volume access করতে পারবে তা জানায়; এটি একটি list।
- **`storageClassName`**: কোন StorageClass/provisioner ব্যবহার হবে তা বেছে নেয়।
- **`resources.requests.storage`**: কত storage capacity চাই তা জানায়। এখানে `1Gi` মানে 1 gibibyte। CPU/memory request-এর মতোই `requests` চাওয়া resource বোঝায়, তবে এখানে resource হলো storage capacity।

Dynamic provisioning না থাকলে administrator আগে থেকে PV তৈরি করে রাখতে পারেন। সে ক্ষেত্রে PVC available PV-এর সঙ্গে bind হওয়ার চেষ্টা করে।

## 5. Access mode মানে কী?

PVC-তে access mode দিয়ে storage কীভাবে mount করা যাবে, সেই capability request করা হয়:

- **ReadWriteOnce (RWO):** এক সময়ে একটি Node থেকে read-write mount। একই Node-এর একাধিক Pod volume ব্যবহার করতে পারে, যদি তাদের scheduling ও storage setup অনুমতি দেয়।
- **ReadOnlyMany (ROX):** একাধিক Node থেকে read-only mount।
- **ReadWriteMany (RWX):** একাধিক Node থেকে read-write mount।
- **ReadWriteOncePod (RWOP):** পুরো cluster-এ একটিমাত্র Pod read-write mount করতে পারবে; CSI driver support প্রয়োজন।

Access mode storage backend-এর capability এবং Pod scheduling-এ প্রভাব ফেলে। এটি application-এর file permission নয়। Volume mount হয়ে যাওয়ার পর কে file লিখতে পারবে, সেটি access mode একা নিয়ন্ত্রণ করে না। RWO মানে “শুধু একটি Pod” নয়; এটি মূলত Node-level mount constraint।

সব StorageClass বা provisioner সব access mode support করে না। PVC Pending থাকলে StorageClass ও provisioner-এর capability যাচাই করতে হবে।

## 6. Reclaim policy: PVC delete হলে storage-এর কী হবে?

PVC delete হলে সংশ্লিষ্ট PV-এর reclaim policy অনুযায়ী পরবর্তী কাজ নির্ধারিত হয়:

- **Delete:** Provisioner underlying storage asset delete করার চেষ্টা করে এবং PV-ও remove হতে পারে।
- **Retain:** PV ও underlying data রেখে দেওয়া হয়। PV সাধারণত Released state-এ যায়; administrator-কে data recovery বা cleanup করতে হয়।

তাই PVC delete করার আগে backup, retention ও recovery plan থাকা জরুরি।

আরেকটি গুরুত্বপূর্ণ সীমাবদ্ধতা: **PVC Pod replacement-এর পর data ধরে রাখতে সাহায্য করে, কিন্তু এটি backup নয়।** Underlying disk, Node-local storage বা storage backend নষ্ট হলে data হারাতে পারো। Production-এ storage backend-এর durability, replication, backup ও restore আলাদাভাবে পরিকল্পনা করতে হবে।

## 7. Stateful workload-এর ইঙ্গিত

Database-এর মতো workload-এ stable identity, persistent storage এবং ordered lifecycle দরকার হতে পারে। Kubernetes StatefulSet stable Pod identity ও volume claim template দিতে পারে।

কিন্তু StatefulSet নিজে database replication, backup, failover বা consistency strategy তৈরি করে না। Storage এবং database-এর নিজস্ব reliability design এখনও প্রয়োজন।

## 8. Lab: Pod replace হলেও data রাখো

[Lab 06: PVC ও persistent storage](labs/06-persistent-volume.md)

Lab-এ PVC তৈরি করবে, Pod-এ mount করে file লিখবে, Pod delete করে নতুন Pod-এ একই claim mount করে file পড়বে। Pod UID ও PVC/PV binding inspect করে দেখবে Pod বদলালেও storage claim কীভাবে একই থাকে।

## Checkpoint

1. Container writable layer ও emptyDir-এর lifecycle কীভাবে আলাদা?
2. Container restart হলে emptyDir data কেন থাকে, কিন্তু Pod delete হলে থাকে না?
3. PVC ও PV-এর দায়িত্ব কী?
4. StorageClass কীভাবে dynamic provisioning-এ সাহায্য করে?
5. RWO মানে কি cluster-এ মাত্র একটি Pod?
6. PVC data কি underlying disk failure থেকে নিজে থেকেই রক্ষা করে?
7. Reclaim policy data retention-এ কী প্রভাব ফেলে?

## Next Chapter

[Chapter 07: Scheduling ও Resource Management](../07-scheduling/README.md)

এবার একাধিক Pod থাকলে কোন Node-এ কোন Pod চলবে এবং CPU/memory capacity কীভাবে বিবেচনা করা হয়, তা শিখব।

## Further Reading

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
