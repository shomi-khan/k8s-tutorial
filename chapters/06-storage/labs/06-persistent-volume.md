# Lab 06: PVC দিয়ে Pod replacement-এর পর data ধরে রাখা

[← Chapter 06](../README.md)

এই Lab-এ Minikube-এর StorageClass ব্যবহার করে একটি PVC তৈরি করব। প্রথমে একটি Pod থেকে storage-এ file লিখব। Pod delete করে নতুন Pod তৈরি করব এবং একই PVC mount করে file পড়ব। এতে Pod-এর lifecycle আর PVC-backed storage-এর lifecycle যে আলাদা, তা হাতে-কলমে বুঝবে।

> **Safety:** Resource থাকবে `storage-lab` Namespace-এ। Namespace delete করলে PVC ও provisioned lab storage delete হতে পারে। এখানে production data রাখবে না।

## 1. Cluster, StorageClass ও Namespace যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get storageclass
kubectl get namespace storage-lab
~~~

Context `minikube` না হলে `kubectl config use-context minikube` চালাও। Node Ready না হলে থামো।

`kubectl get storageclass` চালিয়ে কোন StorageClass default হিসেবে চিহ্নিত, তা দেখো। Minikube installation অনুযায়ী নাম `standard` হতে পারে; অন্য নাম হলে PVC manifest-এ সেটি ব্যবহার করতে হবে।

Namespace `storage-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace storage-lab
kubectl wait --for=delete namespace/storage-lab --timeout=60s
~~~

Namespace না থাকলে পরের ধাপে যাও।

## 2. PVC তৈরি

`pvc.yaml` নামে file তৈরি করো:

~~~yaml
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
~~~

যদি তোমার default StorageClass-এর নাম `standard` না হয়, manifest-এ সঠিক নাম বসাও। Apply করো:

~~~bash
kubectl apply -f pvc.yaml
kubectl get pvc -n storage-lab
SC=standard # pvc.yaml-এর storageClassName-এর সঙ্গে মিলিয়ে নাও
kubectl get storageclass "$SC" -o yaml
~~~

PVC-এর status `Bound` হলে সেটি একটি PV-এর সঙ্গে যুক্ত হয়েছে। তবে StorageClass-এর `volumeBindingMode` যদি `WaitForFirstConsumer` হয়, PVC ব্যবহার করবে এমন Pod schedule না হওয়া পর্যন্ত status `Pending` থাকতে পারে। এটি স্বাভাবিক, তাই শুধু Pending দেখে Lab বন্ধ কোরো না। `Immediate` mode হলে সাধারণত Pod তৈরি হওয়ার আগেই PVC bind হয়ে যায়।

## 3. PVC mount করা Pod

`writer.yaml`:

~~~yaml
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
~~~

এখানে Pod-এর `volumes` section-এ PVC-এর নাম দেওয়া হয়েছে। Container-এর `volumeMounts` section সেই volume-কে `/data` directory-তে mount করছে।

Apply করো এবং Pod Ready হওয়া পর্যন্ত অপেক্ষা করো। Pod schedule হওয়ার পর `WaitForFirstConsumer` mode-এর PVC provision ও bind হতে পারে:

~~~bash
kubectl apply -f writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n storage-lab --timeout=120s
kubectl get pvc orders-data -n storage-lab
kubectl get pod data-writer -n storage-lab -o jsonpath='{.metadata.uid}{"\n"}'
~~~

এবার volume-এ proof file লিখে পড়ো:

~~~bash
kubectl exec data-writer -n storage-lab -- sh -c 'date > /data/lab-proof.txt && echo "order data saved" >> /data/lab-proof.txt'
kubectl exec data-writer -n storage-lab -- cat /data/lab-proof.txt
~~~

## 4. Pod delete করে data যাচাই

প্রথমে PVC এখনও Bound আছে কি না দেখো:

~~~bash
kubectl get pvc orders-data -n storage-lab
~~~

এবার Pod delete করো:

~~~bash
kubectl delete pod data-writer -n storage-lab
kubectl get pods -n storage-lab
~~~

একই manifest দিয়ে নতুন Pod তৈরি করো:

~~~bash
kubectl apply -f writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n storage-lab --timeout=120s
kubectl get pod data-writer -n storage-lab -o jsonpath='{.metadata.uid}{"\n"}'
kubectl exec data-writer -n storage-lab -- cat /data/lab-proof.txt
~~~

নতুন Pod-এর UID আগেরটির থেকে আলাদা হবে। কিন্তু file-এর content আগের মতোই পাওয়া উচিত। কারণ নতুন Pod একই PVC mount করেছে এবং PVC আগের PV-backed storage-এর সঙ্গেই যুক্ত আছে।

## 5. Kubernetes storage relationship inspect

~~~bash
kubectl get pvc -n storage-lab
kubectl get pv
kubectl describe pvc orders-data -n storage-lab
kubectl get storageclass
~~~

PVC-এর Bound PV-এর নাম, capacity, access mode, StorageClass ও reclaim policy inspect করো। Pod delete হলেও PVC ও PV binding অক্ষত আছে।

Minikube-এর default StorageClass local `hostPath`-ভিত্তিক storage ব্যবহার করতে পারে। তাই এই Lab শুধু দেখায় যে Pod replace হলেও data টিকে থাকতে পারে। Node বা underlying disk নষ্ট হলেও data নিরাপদ থাকবে, এমন নিশ্চয়তা এটি দেয় না।

## 6. Cleanup

~~~bash
kubectl delete namespace storage-lab
kubectl wait --for=delete namespace/storage-lab --timeout=60s
kubectl get namespace storage-lab
kubectl get pv
~~~

Namespace delete হলে PVC-ও delete হবে। PV-এর reclaim policy `Delete` হলে provisioner underlying lab storage-ও মুছে ফেলতে পারে। আর `Retain` হলে PV `Released` অবস্থায় থেকে যেতে পারে। Lab-এর বাইরের কোনো PVC বা PV delete কোরো না। `Released` PV থেকে গেলে তার reclaim policy ও storage backend যাচাই না করে সেটি delete কোরো না।

## Checkpoint

1. Pod delete হলে PVC কেন delete হয় না?
2. PVC ও PV-এর মধ্যে binding কী?
3. PVC Pending থাকলে কোন evidence দেখবে?
4. RWO কি একই Node-এ একাধিক Pod mount সম্পূর্ণ নিষিদ্ধ করে?
5. Pod UID বদলালেও file content একই থাকল কেন?
6. Production data-এর জন্য backup ও reclaim policy আগে থেকে ঠিক করা কেন জরুরি?
