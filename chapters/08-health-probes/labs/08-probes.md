# Lab 08: Startup, Readiness ও Liveness Probe

[← Chapter 08](../README.md)

এই lab-এ Minikube-এ NGINX Deployment তৈরি করব। Readiness endpoint ভুল করে traffic eligibility বন্ধ করব, পরে ঠিক করব। Liveness endpoint ব্যর্থ করে container restart observe করব।

> **Safety:** সব resource `probe-lab` namespace-এ থাকবে। শুধু lab-এর Deployment update করবে।

## 1. Context যাচাই

```bash
kubectl config current-context
kubectl get nodes
```

Context `minikube` না হলে `kubectl config use-context minikube` চালাও।

## 2. Deployment তৈরি

`probe-demo.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: probe-lab
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: probe-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          startupProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
            failureThreshold: 12
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
            failureThreshold: 3
```

Apply করো:

```bash
kubectl apply -f probe-demo.yaml
kubectl rollout status deployment/web -n probe-lab
kubectl get pods -n probe-lab
```

## 3. Readiness failure তৈরি

Deployment-এর readiness path এমন একটি path-এ বদলাও যা NGINX-এ নেই:

```bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/not-found"}]'
kubectl rollout status deployment/web -n probe-lab
kubectl get pods -n probe-lab
kubectl get endpointslices -n probe-lab
```

Pod process চললেও Ready false হবে। Service endpoint-এর readiness condition inspect করো। এই lab-এ Service না থাকলেও Pod Ready status observe করা যায়।

## 4. Readiness ঠিক করো

```bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}]'
kubectl rollout status deployment/web -n probe-lab
kubectl get pods -n probe-lab
```

## 5. Liveness failure তৈরি

Liveness path ভুল করে update করো:

```bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/not-found"}]'
kubectl get pods -n probe-lab -w
```

কিছুক্ষণ পরে restart count বাড়তে পারে। Watch বন্ধ করতে Ctrl+C চাপো। তারপর:

```bash
kubectl describe pods -n probe-lab
kubectl get pods -n probe-lab -o custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[0].ready,RESTARTS:.status.containerStatuses[0].restartCount
```

Liveness failure container restart trigger করে; readiness failure শুধু traffic readiness সরায়। Probe threshold অনুযায়ী restart হতে সময় লাগে।

## 6. Liveness ঠিক করো

```bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/"}]'
kubectl rollout status deployment/web -n probe-lab
```

## 7. Cleanup

```bash
kubectl delete namespace probe-lab
```

## Checkpoint

1. Readiness failure-এ restart count কেন বাড়ে না?
2. Liveness failure-এ কী ঘটে?
3. Startup probe অন্য probe-গুলোকে কখন পর্যন্ত delay করে?
4. Probe endpoint database outage-এর ওপর নির্ভর করলে কী ঝুঁকি?
