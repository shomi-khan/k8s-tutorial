# Lab 04.1: Service, EndpointSlice ও DNS

[← Networking Journey](../README.md)

এই lab-এ ByteBistro-র Backend deploy করব। এরপর Service তৈরি করে একটি স্থায়ী network endpoint পাব। DNS name ব্যবহার করে request পাঠাব, তারপর একটি Pod delete করে দেখব replacement তৈরি হলে EndpointSlice কীভাবে update হয়।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই lab `networking-lab` Namespace-এ resource তৈরি করবে। Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর resource নয়। Namespace আগে থেকেই থাকলে সেটি যে শুধু এই Lab-এর জন্যই তৈরি হয়েছিল, তা নিশ্চিত না হওয়া পর্যন্ত Lab চালিও না।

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

Namespace আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

```bash
kubectl delete namespace networking-lab
kubectl wait --for=delete namespace/networking-lab --timeout=60s
```

Namespace না থাকলে Backend Deployment তৈরি করো:

```bash
kubectl create namespace networking-lab --dry-run=client -o yaml | kubectl apply -f -
kubectl create deployment backend --image=traefik/whoami:v1.11.0 -n networking-lab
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
      targetPort: 80
      protocol: TCP
```

Manifest-টি `backend-service.yaml` নামে save করে apply করো:

```bash
kubectl apply -f backend-service.yaml
kubectl get service backend -n networking-lab
kubectl describe service backend -n networking-lab
```

এই Service-এর `port` এবং `targetPort` দুটিই 80। Client Service-এর port 80-এ request পাঠাবে। Service data plane সেই request নির্বাচিত Pod-এর port 80-এ পাঠাবে। ClusterIP-টি Pod IP থেকে আলাদা হবে। Service selector-এর `app: backend` label Deployment-এর Pod template label-এর সঙ্গে match করে।

## 4. EndpointSlice inspect করো

```bash
kubectl get endpointslice -n networking-lab
kubectl get endpointslice -n networking-lab \
  -l kubernetes.io/service-name=backend -o yaml
```

`endpoints.addresses` ও `conditions.ready` field লক্ষ্য করো। `addresses` field-এ Backend Pod-এর IP থাকে। `ready` condition জানায় endpoint-টি traffic নেওয়ার জন্য প্রস্তুত কি না। Service selector কোনো Pod-এর label-এর সঙ্গে match না করলে ready endpoint নাও থাকতে পারে। EndpointSlice endpoint-এর তথ্য রাখে, নিজে packet forward করে না।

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

তারপর একই Service-এ কয়েকটি HTTP request পাঠাও:

```bash
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
kubectl exec dns-client -n networking-lab -- wget -qO- http://backend
```

প্রতিটি whoami response-এর `Hostname` field দেখে বুঝতে পারবে কোন Pod request-টি handle করেছে। একাধিক request পাঠালে load distribution সম্পর্কে ধারণা পাবে। তবে প্রতিবার আলাদা Pod response দেবে, এমন নিশ্চয়তা নেই। Connection tracking, client connection reuse এবং Service data plane-এর আচরণের কারণে একই Pod একাধিক request পেতে পারে।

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

নতুন Pod-এর নাম ও IP আগের Pod-এর থেকে আলাদা হতে পারে। কিন্তু Service object-এর নাম ও ClusterIP একই থাকে। EndpointSlice-এ নতুন eligible Pod-এর address যোগ হয়। ফলে client-কে Pod IP মনে রাখতে বা configuration বদলাতে হয় না।

## 7. Cleanup

```bash
kubectl delete namespace networking-lab
kubectl wait --for=delete namespace/networking-lab --timeout=60s
kubectl get namespace networking-lab
```

Delete request দেওয়ার পর Kubernetes cleanup শেষ করতে কিছু সময় নিতে পারে। `kubectl wait` Namespace object পুরোপুরি মুছে যাওয়া পর্যন্ত অপেক্ষা করে। শেষের `kubectl get`-এ `NotFound` দেখালে cleanup সম্পন্ন হয়েছে। Wait timeout হলে Namespace-এর status ও Events inspect করো; বারবার delete command চালানোর আগে cleanup কেন আটকে আছে তা খুঁজে বের করো।

Namespace delete করার আগে নিশ্চিত হও এটি শুধু এই Lab-এর resource ধারণ করছে।

## নিজেকে যাচাই করো

1. Pod delete করার পরও Service-এর ClusterIP কেন একই থাকল?
2. Service selector ভুল হলে EndpointSlice-এ কী দেখতে পেতে?
3. DNS lookup এবং HTTP request-এর কাজ কীভাবে আলাদা?
4. Service port 80 ও targetPort 8080 হলে request কোথায় যায়?
5. EndpointSlice কি packet forward করে?
