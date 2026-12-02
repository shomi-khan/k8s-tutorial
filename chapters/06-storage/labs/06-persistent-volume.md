# Lab 06: PVC দিয়ে Pod replacement-এর পর data ধরে রাখা

[← Chapter 06](../README.md)

এই lab-এ Minikube-এর default StorageClass ব্যবহার করে PVC তৈরি করব। একটি Pod-এ file লিখে Pod delete করব, তারপর নতুন Pod-এ একই PVC mount করে file পড়ব।

> **Safety:** Resource থাকবে `storage-lab` namespace-এ। Namespace delete করলে PVC ও provisioned lab storage delete হতে পারে। এখানে production data রাখবে না।

## 1. Cluster ও StorageClass যাচাই

```bash
kubectl config current-context
kubectl get nodes
kubectl get storageclass
```

Context `minikube` না হলে `kubectl config use-context minikube` চালাও। Default StorageClass-এর নাম দেখে নাও। Minikube installation অনুযায়ী নাম `standard` হতে পারে।

## 2. PVC তৈরি

`pvc.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: storage-lab
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
  namespace: storage-lab
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
```

যদি তোমার default StorageClass-এর নাম `standard` না হয়, manifest-এ সঠিক নাম বসাও। Apply করো:

```bash
kubectl apply -f pvc.yaml
kubectl get pvc -n storage-lab -w
```

PVC `Bound` হলে watch বন্ধ করো। Provisioning ব্যর্থ হলে PVC describe করে Events দেখো।

## 3. PVC mount করা Pod

`writer.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-writer
  namespace: storage-lab
spec:
  containers:
    - name: writer
      image: busybox:1.36.1
      command: ["sh", "-c", "while true; do sleep 3600; done"]
      volumeMounts:
        - name: orders
          mountPath: /data
  volumes:
    - name: orders
      persistentVolumeClaim:
        claimName: orders-data
```

```bash
kubectl apply -f writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n storage-lab --timeout=120s
kubectl exec data-writer -n storage-lab -- sh -c 'date > /data/lab-proof.txt && echo "order data saved" >> /data/lab-proof.txt'
kubectl exec data-writer -n storage-lab -- cat /data/lab-proof.txt
```

## 4. Pod delete করে data যাচাই

```bash
kubectl delete pod data-writer -n storage-lab
kubectl apply -f writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n storage-lab --timeout=120s
kubectl exec data-writer -n storage-lab -- cat /data/lab-proof.txt
```

File-এর content আগের মতো পাওয়া গেলে একই PVC-backed volume নতুন Pod-এ mount হয়েছে। Pod object ও UID বদলেছে, কিন্তু PVC claim একই।

## 5. Kubernetes storage relationship inspect

```bash
kubectl get pvc -n storage-lab
kubectl get pv
kubectl describe pvc orders-data -n storage-lab
kubectl get storageclass
```

PVC-এর Bound PV-এর নাম, capacity, access mode ও reclaim policy inspect করো। Lab-এর data disposable; reclaim policy অনুযায়ী namespace delete করলে provisioned storage delete হতে পারে।

## 6. Cleanup

```bash
kubectl delete namespace storage-lab
kubectl get pvc -A
```

যদি PV `Released` অবস্থায় থাকে, reclaim policy ও Minikube provisioner অনুযায়ী cleanup প্রয়োজন হতে পারে। Lab-এর বাইরে অন্য PVC/PV delete কোরো না।

## Checkpoint

1. Pod delete হলে PVC কেন delete হয় না?
2. PVC ও PV-এর মধ্যে binding কী?
3. PVC Pending থাকলে কোন evidence দেখবে?
4. RWO কি একই Node-এ একাধিক Pod mount সম্পূর্ণ নিষিদ্ধ করে?
5. Production data-এর জন্য backup ও reclaim policy আগে থেকে ঠিক করা কেন জরুরি?
