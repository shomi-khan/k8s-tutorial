# Lab 05: ConfigMap ও Secret দিয়ে Application Configure করা

[← Chapter 05](../README.md)

এই lab-এ ByteBistro Backend-এর environment-specific setting ConfigMap থেকে এবং dummy credential Secret থেকে inject করব। এরপর ConfigMap update করে environment variable ও mounted file-এর update behavior পরীক্ষা করব।

> **Safety:** সব resource `config-lab` namespace-এ থাকবে। Secret-এর value কেবল lab-এর dummy value, production credential নয়। Cleanup শুধু এই namespace delete করবে।

## 1. Minikube context যাচাই

```bash
kubectl config current-context
kubectl get nodes
```

Context `minikube` না হলে `kubectl config use-context minikube` চালাও। Node Ready না হলে থামো।

## 2. Namespace ও configuration তৈরি

```bash
kubectl create namespace config-lab
kubectl create configmap backend-config \
  --from-literal=APP_ENV=development \
  --from-literal=LOG_LEVEL=debug \
  -n config-lab

kubectl create secret generic backend-credentials \
  --from-literal=DATABASE_USER=lab-user \
  --from-literal=DATABASE_PASSWORD=not-a-real-password \
  -n config-lab
```

Secret-এর value output-এ print কোরো না। Metadata inspect করতে পারো:

```bash
kubectl describe configmap backend-config -n config-lab
kubectl describe secret backend-credentials -n config-lab
```

## 3. Deployment তৈরি

`backend.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: config-demo
  namespace: config-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: config-demo
  template:
    metadata:
      labels:
        app: config-demo
    spec:
      containers:
        - name: app
          image: busybox:1.36.1
          command: ["sh", "-c", "while true; do echo running; sleep 3600; done"]
          env:
            - name: APP_ENV
              valueFrom:
                configMapKeyRef:
                  name: backend-config
                  key: APP_ENV
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: backend-credentials
                  key: DATABASE_PASSWORD
          volumeMounts:
            - name: app-config
              mountPath: /etc/bytebistro
              readOnly: true
      volumes:
        - name: app-config
          configMap:
            name: backend-config
```

Apply ও Ready হওয়া পর্যন্ত অপেক্ষা:

```bash
kubectl apply -f backend.yaml
kubectl rollout status deployment/config-demo -n config-lab
kubectl get pods -n config-lab
```

## 4. Environment ও mounted file inspect

```bash
POD=$(kubectl get pod -n config-lab -l app=config-demo -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$POD" -n config-lab -- printenv APP_ENV
kubectl exec "$POD" -n config-lab -- ls -la /etc/bytebistro
kubectl exec "$POD" -n config-lab -- cat /etc/bytebistro/LOG_LEVEL
```

Secret value print না করে শুধু variable উপস্থিত কি না পরীক্ষা করো:

```bash
kubectl exec "$POD" -n config-lab -- sh -c 'test -n "$DATABASE_PASSWORD" && echo "secret is injected"'
```

## 5. ConfigMap update করে behavior দেখো

```bash
kubectl create configmap backend-config \
  --from-literal=APP_ENV=staging \
  --from-literal=LOG_LEVEL=info \
  -n config-lab --dry-run=client -o yaml | kubectl apply -f -
```

কিছুক্ষণ পর mounted file দেখো:

```bash
kubectl exec "$POD" -n config-lab -- cat /etc/bytebistro/LOG_LEVEL
kubectl exec "$POD" -n config-lab -- printenv APP_ENV
```

File eventually update হতে পারে, কারণ kubelet projected volume refresh করে। Environment variable চলমান process-এর মধ্যে আগের value-ই থাকবে। এটি বদলাতে Pod recreate করো:

```bash
kubectl rollout restart deployment/config-demo -n config-lab
kubectl rollout status deployment/config-demo -n config-lab
POD=$(kubectl get pod -n config-lab -l app=config-demo -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$POD" -n config-lab -- printenv APP_ENV
```

## 6. Secret representation

```bash
kubectl get secret backend-credentials -n config-lab -o jsonpath='{.data.DATABASE_PASSWORD}' | wc -c
```

এটি Base64-encoded data-এর length দেখায়, secret value নয়। Base64 encryption নয়। Production-এ etcd encryption at rest, least-privilege RBAC, secret rotation এবং external secret management বিবেচনা করতে হবে।

## 7. Cleanup

```bash
kubectl delete namespace config-lab
```

## Checkpoint

1. ConfigMap থেকে env var ও file mount-এর update behavior কেন আলাদা?
2. Secret-এর data Base64 encoded হলেই encrypted হয় কি?
3. Application config file reload না করলে update কার্যকর হবে কীভাবে?
4. Secret read permission কারা পাবে, তা কীভাবে সীমিত করবে?
