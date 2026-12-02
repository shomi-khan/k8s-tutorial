# Lab 04.1: Service, EndpointSlice ও DNS

[← Networking Journey](../README.md)

এই lab-এ ByteBistro-র Backend deploy করব। তারপর Service দিয়ে stable endpoint তৈরি করব, DNS name দিয়ে request পাঠাব এবং একটি Pod delete করে দেখব Deployment replacement তৈরি করলে EndpointSlice কীভাবে update হয়।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই lab শুধু `networking-lab` namespace-এ resource তৈরি করবে। Cleanup-এ শুধু এই namespace delete হবে।

## 1. Cluster context যাচাই

```bash
minikube status -p minikube
kubectl config current-context
kubectl get nodes
```

Context `minikube` না হলে:

```bash
kubectl config use-context minikube
```

Node `Ready` না হলে lab শুরু কোরো না।

## 2. Namespace আগে থেকেই আছে কি না দেখো

```bash
kubectl get namespace networking-lab
```

Namespace আগে থেকেই থাকলে resource inspect করো:

```bash
kubectl get all,configmap,secret,pvc,serviceaccount -n networking-lab
```

অন্য কাজের resource থাকলে Lab চালিও না এবং Namespace delete কোরো না। নিশ্চিত হও Namespace-টি শুধু এই Networking Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তারপর প্রয়োজন হলে:

```bash
kubectl delete namespace networking-lab
kubectl wait --for=delete namespace/networking-lab --timeout=60s
```

Namespace না থাকলে Backend Deployment তৈরি করো:

```bash
kubectl create namespace networking-lab --dry-run=client -o yaml | kubectl apply -f -
kubectl create deployment backend --image=kicbase/echo-server:1.0 -n networking-lab
kubectl scale deployment/backend --replicas=2 -n networking-lab
kubectl rollout status deployment/backend -n networking-lab --timeout=120s
kubectl get pods -n networking-lab -o wide --show-labels
```

দুটি Pod-এর label লক্ষ্য করো। Deployment-এর Pod template-এ `app=backend` label রয়েছে।

## 3. Service তৈরি

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: networking-lab
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

Manifest-টি `backend-service.yaml` নামে save করে apply করো:

```bash
kubectl apply -f backend-service.yaml
kubectl get service backend -n networking-lab
kubectl describe service backend -n networking-lab
```

Service port 80, কিন্তু Pod-এর targetPort 8080। Client Service-এর port 80-এ request পাঠাবে; Service data plane সেটি selected Pod-এর port 8080-এ forward করবে। ClusterIP-টি Pod IP থেকে আলাদা হবে। Service selector-এর `app: backend` label Deployment-এর Pod template label-এর সঙ্গে match করে।

## 4. EndpointSlice inspect করো

```bash
kubectl get endpointslice -n networking-lab
kubectl get endpointslice -n networking-lab \
  -l kubernetes.io/service-name=backend -o yaml
```

`endpoints.addresses` ও `conditions.ready` field লক্ষ্য করো। Address-এ backend Pod-এর IP থাকে; `ready` condition endpoint traffic নেওয়ার উপযুক্ত কি না জানায়। Service selector কোনো Pod-এর label-এর সঙ্গে match না করলে ready endpoint নাও থাকতে পারে। EndpointSlice endpoint-এর তথ্য রাখে, নিজে packet forward করে না।

## 5. DNS name দিয়ে request পাঠাও

একটি temporary client Pod তৈরি করো:

```bash
kubectl run dns-client -n networking-lab \
  --image=busybox:1.36.1 --restart=Never --command -- sleep 3600

kubectl wait --for=condition=Ready pod/dns-client \
  -n networking-lab --timeout=90s
```

DNS lookup:

```bash
kubectl exec dns-client -n networking-lab -- nslookup backend
kubectl exec dns-client -n networking-lab -- \
  nslookup backend.networking-lab.svc.cluster.local
```

তারপর HTTP request:

```bash
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
```

Echo server response-এ কোন Pod request serve করেছে তা দেখতে পাবে। Service একাধিক eligible endpoint-এর মধ্যে request পাঠাতে পারে, কিন্তু প্রতিবার একই Pod response দেবে এমন guarantee নেই।

## 6. Pod replace হলে কী হয়?

বর্তমান Pod ও endpoint list দেখো:

```bash
kubectl get pods -n networking-lab -o wide
kubectl get endpointslice -n networking-lab \
  -l kubernetes.io/service-name=backend
```

একটি Backend Pod delete করো:

```bash
POD_TO_DELETE=$(kubectl get pods -n networking-lab \
  -l app=backend -o jsonpath='{.items[0].metadata.name}')

kubectl delete pod "$POD_TO_DELETE" -n networking-lab
kubectl rollout status deployment/backend -n networking-lab
```

আবার দেখো:

```bash
kubectl get pods -n networking-lab -o wide
kubectl get endpointslice -n networking-lab \
  -l kubernetes.io/service-name=backend -o yaml
kubectl get service backend -n networking-lab
```

নতুন Pod-এর নাম ও IP বদলাতে পারে, কিন্তু একই Service object-এর নাম ও ClusterIP অপরিবর্তিত থাকে। EndpointSlice নতুন eligible endpoint প্রকাশ করে। Client-কে Pod IP মনে রাখতে হয় না।

## 7. Cleanup

```bash
kubectl delete namespace networking-lab
```

Namespace delete করার আগে নিশ্চিত হও এটি শুধু এই Lab-এর resource ধারণ করছে।

## নিজেকে যাচাই করো

1. Pod delete করার পরও Service-এর ClusterIP কেন একই থাকল?
2. Service selector ভুল হলে EndpointSlice-এ কী দেখতে পেতে?
3. DNS lookup এবং HTTP request-এর কাজ কীভাবে আলাদা?
4. Service port 80 ও targetPort 8080 হলে request কোথায় যায়?
5. EndpointSlice কি packet forward করে?
