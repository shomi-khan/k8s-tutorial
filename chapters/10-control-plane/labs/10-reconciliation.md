# Lab 10: Deployment Reconciliation ও Watch

[← Chapter 10](../README.md)

## ByteBistro-র incident

Menu API-র তিনটি replica চলছে। হঠাৎ একটি Pod delete হয়ে গেল। Engineer-কে কি হাতে নতুন Pod তৈরি করতে হবে? এই Lab-এ Deployment apply করে controller কীভাবে ReplicaSet ও Pod তৈরি করে, তা দেখব। এরপর একটি Pod delete করে replacement তৈরি হওয়ার প্রক্রিয়া পর্যবেক্ষণ করব। এটি Chapter 02 ও 08-এ দেখা container restart থেকে আলাদা। Container restart হলে Pod object একই থাকে; এখানে নতুন Pod object এবং নতুন UID তৈরি হবে।

> **Safety:** সব resource `control-lab` namespace-এ থাকবে। শুধু lab-এর Pod delete করবে।

## 1. Cluster যাচাই

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace control-lab
```

Context `minikube` না হলে `kubectl config use-context minikube` করো। `kubectl get nodes` output-এ Node-এর STATUS `Ready` থাকতে হবে।

Namespace `control-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

```bash
kubectl delete namespace control-lab
kubectl wait --for=delete namespace/control-lab --timeout=60s
```

Namespace না থাকলে পরের ধাপে যাও।

## 2. Deployment apply

```bash
kubectl create namespace control-lab --dry-run=client -o yaml | kubectl apply -f -
kubectl create deployment menu-api --image=traefik/whoami:v1.11.0 -n control-lab
kubectl scale deployment/menu-api --replicas=3 -n control-lab
kubectl rollout status deployment/menu-api -n control-lab --timeout=120s
kubectl get deployment,replicaset,pods -n control-lab
```

কোন resource তুমি সরাসরি তৈরি করেছ, আর কোনগুলো controller তৈরি করেছে, তা চিহ্নিত করো।

## 3. Owner relationship inspect

```bash
kubectl get deployment menu-api -n control-lab -o yaml
kubectl get rs -n control-lab -o wide
kubectl get pods -n control-lab -o 'custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name'
```

Deployment একটি ReplicaSet পরিচালনা করে। ReplicaSet সেই Deployment-এর Pod-গুলো পরিচালনা করে। `ownerReferences` field-এ এই ownership relationship দেখা যায়।

## 4. Watch শুরু করো

Terminal A:

```bash
kubectl get pods -n control-lab -w
```

Terminal B-তে একটি Pod delete করো:

```bash
POD=$(kubectl get pods -n control-lab -o jsonpath='{.items[0].metadata.name}')
kubectl get pod "$POD" -n control-lab -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid'
kubectl delete pod "$POD" -n control-lab
```

Terminal A-তে পুরোনো Pod-এর `Terminating` হওয়া এবং নতুন Pod তৈরি হওয়ার ঘটনা দেখো। পর্যবেক্ষণ শেষ হলে Ctrl+C চাপো। এরপর Pod-গুলোর UID দেখো:

```bash
kubectl get pods -n control-lab -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid'
```

নতুন Pod-এর UID আলাদা হবে। অর্থাৎ পুরোনো container restart হয়নি; নতুন Pod object তৈরি হয়েছে।

## 5. Controller-এর evidence

```bash
kubectl get deployment,rs,pods -n control-lab
kubectl describe rs -n control-lab
kubectl get events -n control-lab --sort-by=.metadata.creationTimestamp
kubectl describe deployment menu-api -n control-lab
```

Pod delete হওয়ার পর ReplicaSet দেখেছে যে Pod-এর সংখ্যা desired count-এর চেয়ে কমে গেছে। তাই এটি replacement Pod তৈরি করেছে।

## 6. API object ও event-এর পার্থক্য

```bash
kubectl get deployment menu-api -n control-lab -o yaml
kubectl get events -n control-lab
```

Deployment object-এ desired replica count সংরক্ষিত থাকে। Events-এ Kubernetes-এর বিভিন্ন ঘটনার diagnostic record পাওয়া যায়। তবে Events স্থায়ী source of truth নয়; নির্দিষ্ট সময় পর এগুলো মুছে যেতে পারে।

## 7. Cleanup

```bash
kubectl delete namespace control-lab
kubectl wait --for=delete namespace/control-lab --timeout=60s
kubectl get namespace control-lab
```

Namespace delete করার আগে নিশ্চিত হও, এর মধ্যে এই Lab ছাড়া অন্য কোনো প্রয়োজনীয় resource নেই।

## Checkpoint

1. Deployment apply-এর পর ReplicaSet কে তৈরি করে?
2. Pod delete হলে replacement request কে পাঠায়?
3. Watch event আর desired state-এর পার্থক্য কী?
4. Event list-এ পুরোনো সব ঘটনা চিরকাল থাকবে কি?
