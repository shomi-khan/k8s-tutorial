# Chapter 06: ByteBistro-র Data কোথায় থাকবে?

[← Tutorial home](../../README.md) · [← Chapter 05: Configuration](../05-configuration/README.md)

ByteBistro-র Backend এখন Deployment দিয়ে চলছে। নতুন version release হলে Pod replace হয়, Node বদলাতে পারে, container restart হতে পারে। কিন্তু Order-এর data, uploaded invoice বা application-generated file কি Pod-এর filesystem-এ রাখা যাবে?

এই chapter-এর মূল প্রশ্ন: **Compute replaceable হতে পারে, কিন্তু data-এর lifecycle কীভাবে manage করব?**

## 1. Container filesystem কেন যথেষ্ট নয়?

Container-এর writable layer container-এর lifecycle-এর সঙ্গে যুক্ত। Container recreate হলে সেই layer-এর পরিবর্তন হারিয়ে যেতে পারে। Pod-এর মধ্যে temporary data ভাগ করতে `emptyDir` ব্যবহার করা যায়, কিন্তু Pod delete হলে emptyDir-ও delete হয়।

```mermaid
flowchart TD
  POD["Pod"] --> C1["Container A"]
  POD --> C2["Container B"]
  POD --> E["emptyDir volume"]
  E --> C1
  E --> C2
  POD -. "Pod deleted" .-> LOST["emptyDir data removed"]
```

একই Pod-এর container restart হলে emptyDir data থাকে, কিন্তু Pod object replace হলে থাকে না। তাই emptyDir cache, scratch space বা একই Pod-এর container-গুলোর মধ্যে temporary sharing-এর জন্য।

## 2. Volume: Pod-এর সঙ্গে যুক্ত storage

Kubernetes Volume হলো Pod-এর container-গুলোর জন্য storage expose করার mechanism। Volume-এর backend হতে পারে node-local storage, network storage, cloud disk বা অন্য plugin।

Pod spec-এ Volume declare করে container-এর filesystem path-এ mount করা হয়। Container restart হলেও Pod-এর Volume mount একই Pod lifecycle-এ থাকে।

## 3. PersistentVolume ও PersistentVolumeClaim

Pod সরাসরি storage infrastructure-এর detail manage না করে **PersistentVolumeClaim (PVC)**-এর মাধ্যমে storage চায়।

- **PersistentVolume (PV):** Cluster-এ available storage resource।
- **PersistentVolumeClaim (PVC):** Application-এর storage request, যেমন capacity ও access mode।
- **StorageClass:** কীভাবে dynamic storage provision হবে তার class ও provisioner configuration।

```mermaid
flowchart TD
  APP["Pod"] --> M["Volume mount"]
  M --> PVC["PersistentVolumeClaim"]
  PVC --> PV["PersistentVolume"]
  PV --> SC["Storage backend / provisioner"]
```

PVC application-এর namespaced request। PV cluster-scoped resource। PVC bind হলে Kubernetes একটি matching PV-এর সঙ্গে claim যুক্ত করে।

## 4. Dynamic provisioning

আগে administrator-কে PV তৈরি করে রাখতে হতো। Dynamic provisioning-এ PVC একটি StorageClass reference করলে provisioner প্রয়োজনমতো storage তৈরি করতে পারে।

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
```

Minikube-এর default StorageClass environment অনুযায়ী hostPath-based provisioner ব্যবহার করতে পারে। Production-এ cloud disk বা distributed storage backend হতে পারে। StorageClass-এর নাম ও behavior cluster-ভেদে আলাদা।

## 5. Access mode মানে কী?

- **ReadWriteOnce (RWO):** একটি Node থেকে read-write mount; একাধিক Pod একই Node-এ mount করতে পারবে কি না, সেটি backend ও workload-এর ওপর নির্ভর করে।
- **ReadOnlyMany (ROX):** একাধিক Node থেকে read-only mount।
- **ReadWriteMany (RWX):** একাধিক Node থেকে read-write mount।
- **ReadWriteOncePod (RWOP):** একটি cluster-এ একটি Pod-এর মধ্যে read-write mount; CSI support প্রয়োজন।

Access mode storage backend-এর capability ও scheduling-এ প্রভাব ফেলে। RWO মানে সর্বদা “শুধু একটি Pod” নয়।

## 6. Reclaim policy ও data lifecycle

PVC delete হলে PV-এর reclaim policy অনুযায়ী storage retain বা delete হতে পারে:
- **Delete:** provisioned storage asset delete করার চেষ্টা।
- **Retain:** PV released হয়, কিন্তু data administrator-এর manual recovery/cleanup-এর জন্য থাকে।

PVC delete করার আগে backup, retention ও recovery plan থাকা জরুরি। Lab namespace delete করলে PVC-ও delete হবে, তাই lab-এর data disposable।

## 7. Stateful workload-এর ইঙ্গিত

Database-এর মতো workload-এ stable identity, persistent storage ও ordered lifecycle দরকার হতে পারে। Kubernetes StatefulSet stable Pod identity এবং volume claim template দিতে পারে। কিন্তু StatefulSet নিজে database replication, backup বা consistency strategy তৈরি করে না।

## Lab 06: Pod replace হলেও data রাখো

[Lab 06: PVC ও persistent storage](labs/06-persistent-volume.md)

Lab-এ PVC তৈরি করবে, Pod-এ mount করে file লিখবে, Pod delete করে নতুন Pod-এ একই claim mount করে file পড়বে। Minikube-এর StorageClass কীভাবে PVC bind করে তা inspect করবে।

## Checkpoint

1. Container writable layer ও emptyDir-এর lifecycle কীভাবে আলাদা?
2. Pod replace হলেও PVC-backed data টিকে থাকতে পারে কেন?
3. PVC ও PV-এর দায়িত্ব কী?
4. StorageClass কীভাবে dynamic provisioning-এ সাহায্য করে?
5. RWO মানে কি cluster-এ মাত্র একটি Pod?
6. Reclaim policy data retention-এ কী প্রভাব ফেলে?

## Next Chapter

[Chapter 07: Scheduling ও Resource Management](../07-scheduling/README.md)

এবার একাধিক Pod থাকলে কোন Node-এ কোন Pod চলবে এবং CPU/memory capacity কীভাবে বিবেচনা করা হয়, তা শিখব।

## Further Reading

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
