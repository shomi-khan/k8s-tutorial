# Lab 11: Kubernetes Troubleshooting Scenarios

[← Chapter 11](../README.md)

এই Lab-এ কয়েকটি নিয়ন্ত্রিত failure তৈরি করব। প্রতিটি failure-এর symptom দেখে Kubernetes-এর evidence ব্যবহার করে root cause খুঁজে বের করব। প্রতিটি scenario-র শেষে সমস্যা ঠিক করব এবং প্রয়োজনীয় cleanup করব।

> **Safety:** সব resource `troubleshooting-lab` namespace-এ। Lab-এর বাইরে অন্য namespace বা cluster resource পরিবর্তন কোরো না।

## 1. Context ও setup

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace troubleshooting-lab
```

Current context `minikube` না হলে `kubectl config use-context minikube` চালাও। এরপর `kubectl config current-context` দিয়ে যাচাই করো। Node-এর status `Ready` না হলে Lab শুরু কোরো না।

## 2. Namespace প্রস্তুত করো

Namespace `troubleshooting-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

```bash
kubectl delete namespace troubleshooting-lab
kubectl wait --for=delete namespace/troubleshooting-lab --timeout=60s
```

Namespace না থাকলে তৈরি করো:

```bash
kubectl create namespace troubleshooting-lab --dry-run=client -o yaml | kubectl apply -f -
```

## 3. Scenario A: Service-এর endpoint নেই

Deployment ও Service তৈরি করো:

```bash
kubectl create deployment web --image=traefik/whoami:v1.11.0 -n troubleshooting-lab
kubectl rollout status deployment/web -n troubleshooting-lab --timeout=120s
kubectl expose deployment web --name=web --port=80 --target-port=80 -n troubleshooting-lab
```

Service selector ভুল করে update করো:

```bash
kubectl patch service web -n troubleshooting-lab --type=merge \
  -p '{"spec":{"selector":{"app":"does-not-exist"}}}'
```

Evidence:

```bash
kubectl get pods -n troubleshooting-lab --show-labels
kubectl describe service web -n troubleshooting-lab
kubectl get endpointslices -n troubleshooting-lab \
  -l kubernetes.io/service-name=web
```

**Diagnosis:** Service-এর selector কোনো Pod-এর label-এর সঙ্গে মিলছে না। তাই Service-এর জন্য endpoint তৈরি হয়নি।

Fix:

```bash
kubectl patch service web -n troubleshooting-lab --type=merge \
  -p '{"spec":{"selector":{"app":"web"}}}'
kubectl get endpointslices -n troubleshooting-lab \
  -l kubernetes.io/service-name=web
```

## 4. Scenario B: Image pull failure

```bash
kubectl create deployment broken-image --image=example.invalid/demo/nope:v999 -n troubleshooting-lab
kubectl get pods -n troubleshooting-lab -w
```

`ImagePullBackOff` দেখা গেলে Ctrl+C দিয়ে watch বন্ধ করে inspect করো:

```bash
kubectl describe pods -n troubleshooting-lab
kubectl get events -n troubleshooting-lab --sort-by=.metadata.creationTimestamp
```

**Diagnosis:** Kubernetes registry থেকে নির্দিষ্ট image বা tag খুঁজে পাচ্ছে না, অথবা download করতে পারছে না। `ImagePullBackOff` status ও Events-এ error দেখো। এটি application process crash করার ঘটনা নয়।

Cleanup শুধু এই Deployment-এর:

```bash
kubectl delete deployment broken-image -n troubleshooting-lab
```

## 5. Scenario C: Readiness failure

```bash
kubectl create deployment not-ready --image=traefik/whoami:v1.11.0 -n troubleshooting-lab
kubectl rollout status deployment/not-ready -n troubleshooting-lab --timeout=120s
kubectl expose deployment not-ready --name=not-ready --port=80 --target-port=80 -n troubleshooting-lab
kubectl patch deployment not-ready -n troubleshooting-lab --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/readinessProbe","value":{"httpGet":{"path":"/","port":81},"periodSeconds":5,"failureThreshold":2}}]'
kubectl rollout status deployment/not-ready -n troubleshooting-lab --timeout=60s || true
kubectl get pods -n troubleshooting-lab
kubectl describe pods -n troubleshooting-lab
kubectl get endpointslices -n troubleshooting-lab \
  -l kubernetes.io/service-name=not-ready -o yaml
```

**Diagnosis:** Application process চলছে, কিন্তু readiness check port `81`-এ connection করতে পারছে না। whoami server আসলে port `80`-এ listen করে। তাই নতুন Pod Ready হচ্ছে না এবং EndpointSlice-এ তার `conditions.ready` traffic-এর জন্য eligible নয় বলে দেখাবে। Readiness failure নিজে থেকে container restart করে না। Rollout চলাকালে পুরোনো Ready Pod Service-এর traffic নিতে পারে।

Fix path:

```bash
kubectl patch deployment not-ready -n troubleshooting-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/port","value":80}]'
kubectl rollout status deployment/not-ready -n troubleshooting-lab --timeout=120s
kubectl get endpointslices -n troubleshooting-lab \
  -l kubernetes.io/service-name=not-ready -o yaml
```

## 6. Scenario D: Service targetPort mismatch

```bash
kubectl expose deployment web --name=wrong-port --port=80 --target-port=9999 -n troubleshooting-lab
kubectl get endpointslices -n troubleshooting-lab \
  -l kubernetes.io/service-name=wrong-port -o yaml
```

Service selector Pod খুঁজে পাচ্ছে বলে EndpointSlice-এ Pod-এর address থাকতে পারে। কিন্তু Service ভুল `targetPort` ব্যবহার করছে, যেখানে application listen করছে না। Client Pod থেকে পরীক্ষা করো:

```bash
kubectl run client -n troubleshooting-lab --image=busybox:1.36.1 \
  --restart=Never --command -- sleep 3600
kubectl wait --for=condition=Ready pod/client -n troubleshooting-lab --timeout=90s
kubectl exec client -n troubleshooting-lab -- wget -T 3 -S -O- http://wrong-port || true
```

Fix:

```bash
kubectl patch service wrong-port -n troubleshooting-lab --type=merge \
  -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'
kubectl exec client -n troubleshooting-lab -- wget -T 3 -S -O- http://wrong-port
```

## 7. Evidence summary

প্রতিটি scenario-তে কোন evidence দেখে root cause শনাক্ত করলে, তা লিখে রাখো:

- Pod labels ও readiness
- Service selector ও port
- EndpointSlice address/port/conditions
- Pod Events
- Container logs
- Client-side DNS/HTTP result

## 8. Cleanup

```bash
kubectl delete namespace troubleshooting-lab
kubectl wait --for=delete namespace/troubleshooting-lab --timeout=60s
kubectl get namespace troubleshooting-lab
```

Namespace delete করার আগে নিশ্চিত হও, এর মধ্যে এই Lab ছাড়া অন্য কোনো প্রয়োজনীয় resource নেই।

## Checkpoint

1. Service selector mismatch এবং targetPort mismatch-এর symptom কীভাবে আলাদা?
2. ImagePullBackOff কেন application crash নয়?
3. Readiness failure-এ Pod Running থাকতে পারে কেন?
4. EndpointSlice-এ address থাকা মানেই application ওই port-এ listen করছে, এমন কি?
