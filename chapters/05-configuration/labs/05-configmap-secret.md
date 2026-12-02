# Lab 05: ConfigMap ও Secret দিয়ে Application Configure করা

[← Chapter 05](../README.md)

এই Lab-এ ByteBistro Backend-এর environment অনুযায়ী বদলানো setting ConfigMap থেকে এবং dummy credential Secret থেকে container-এ দেব। এরপর ConfigMap update করে environment variable ও mounted file-এর আচরণের পার্থক্য দেখব।

> **Safety:** সব resource `config-lab` Namespace-এ থাকবে। Secret-এর value কেবল dummy lab value, production credential নয়। Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর resource নয়। Namespace আগে থেকেই থাকলে সেটি যে শুধু এই Lab-এর জন্যই তৈরি হয়েছিল, তা নিশ্চিত না হওয়া পর্যন্ত Lab চালিও না।

## 1. Minikube context ও Namespace যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get namespace config-lab
~~~

Current context `minikube` না হলে `kubectl config use-context minikube` চালাও। এরপর `kubectl config current-context` দিয়ে আবার যাচাই করো। Node-এর status `Ready` না হলে থামো।

Namespace `config-lab` আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace config-lab
kubectl wait --for=delete namespace/config-lab --timeout=60s
~~~

Namespace না থাকলে পরের ধাপে যাও।

## 2. Namespace ও configuration তৈরি

~~~bash
kubectl create namespace config-lab --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap backend-config \
  --from-literal=APP_ENV=development \
  --from-literal=LOG_LEVEL=debug \
  -n config-lab

kubectl create secret generic backend-credentials \
  --from-literal=DATABASE_USER=lab-user \
  --from-literal=DATABASE_PASSWORD=not-a-real-password \
  -n config-lab
~~~

ConfigMap-এ সাধারণ, sensitive নয় এমন setting রাখা হয়েছে। Secret-এ শুধু পরীক্ষার জন্য dummy username ও password আছে। Secret-এর আসল value terminal-এ print কোরো না।

Resource-এর metadata inspect করো:

~~~bash
kubectl describe configmap backend-config -n config-lab
kubectl describe secret backend-credentials -n config-lab
~~~

`describe secret` সাধারণত Secret-এর type ও key দেখায়, value প্রকাশ করে না।

## 3. Deployment তৈরি

`backend.yaml` নামে file তৈরি করো:

~~~yaml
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
~~~

এই Deployment-এর Pod-এ:
- `APP_ENV` ConfigMap থেকে environment variable হিসেবে আসবে।
- `DATABASE_PASSWORD` Secret থেকে environment variable হিসেবে আসবে।
- ConfigMap-এর key-গুলো `/etc/bytebistro` directory-তে file হিসেবে mount হবে।

File save করে Deployment apply করো। তারপর rollout শেষ হওয়া পর্যন্ত অপেক্ষা করো:

~~~bash
kubectl apply -f backend.yaml
kubectl rollout status deployment/config-demo -n config-lab --timeout=120s
kubectl get pods -n config-lab
~~~

## 4. Environment ও mounted file inspect

~~~bash
POD=$(kubectl get pod -n config-lab -l app=config-demo -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$POD" -n config-lab -- printenv APP_ENV
kubectl exec "$POD" -n config-lab -- ls -la /etc/bytebistro
kubectl exec "$POD" -n config-lab -- cat /etc/bytebistro/LOG_LEVEL
~~~

যে output দেখতে পাওয়ার কথা:
- Environment variable হিসেবে `development`।
- `/etc/bytebistro` directory-তে `APP_ENV` ও `LOG_LEVEL` file।
- `LOG_LEVEL` file-এর content `debug`।

Secret-এর value প্রকাশ না করে শুধু environment variable-এ value আছে কি না পরীক্ষা করো:

~~~bash
kubectl exec "$POD" -n config-lab -- sh -c 'test -n "$DATABASE_PASSWORD" && echo "secret is injected"'
~~~

## 5. ConfigMap update করে behavior দেখো

এবার ConfigMap-এর value বদলাও:

~~~bash
kubectl create configmap backend-config \
  --from-literal=APP_ENV=staging \
  --from-literal=LOG_LEVEL=info \
  -n config-lab --dry-run=client -o yaml | kubectl apply -f -
~~~

ConfigMap update করার সঙ্গে সঙ্গে mounted file-এ নতুন value নাও দেখা যেতে পারে। Kubelet projected volume refresh করতে কিছু সময় নেয়। নিচের loop সর্বোচ্চ দুই মিনিট অপেক্ষা করবে, যতক্ষণ না file-এর value `info` হয়:

~~~bash
for ((i=0; i<60; i++)); do
  VALUE=$(kubectl exec "$POD" -n config-lab -- cat /etc/bytebistro/LOG_LEVEL)
  [ "$VALUE" = "info" ] && break
  sleep 2
done
printf 'Mounted LOG_LEVEL: %s\n' "$VALUE"
kubectl exec "$POD" -n config-lab -- printenv APP_ENV
~~~

দুই মিনিটের মধ্যেও value না বদলালে Pod-এর volume mount ও ConfigMap Events inspect করো।

Mounted file-এ কিছুক্ষণ পর `info` দেখা যাবে। কিন্তু একই container-এর environment variable `APP_ENV` এখনো `development` থাকবে। কারণ container start হওয়ার সময় environment variable-এর value process-এ দেওয়া হয়েছিল। ConfigMap update চলমান process-এর environment বদলায় না।

নতুন environment variable value পেতে Deployment-এর Pod restart করো:

~~~bash
kubectl rollout restart deployment/config-demo -n config-lab
kubectl rollout status deployment/config-demo -n config-lab
POD=$(kubectl get pod -n config-lab -l app=config-demo -o jsonpath='{.items[0].metadata.name}')
kubectl exec "$POD" -n config-lab -- printenv APP_ENV
~~~

নতুন Pod চালু হলে `APP_ENV`-এর value `staging` দেখা উচিত।

## 6. Secret representation

~~~bash
kubectl get secret backend-credentials -n config-lab -o jsonpath='{.data.DATABASE_PASSWORD}' | wc -c
~~~

এই command Base64-encoded data-এর দৈর্ঘ্য দেখায়, Secret-এর আসল value নয়। মনে রেখো, Base64 encryption নয়। Production-এ etcd encryption at rest, least-privilege RBAC, secret rotation এবং external secret management বিবেচনা করতে হবে।

## 7. Cleanup

~~~bash
kubectl delete namespace config-lab
kubectl wait --for=delete namespace/config-lab --timeout=60s
kubectl get namespace config-lab
~~~

Namespace delete করার আগে নিশ্চিত হও, এতে এই Lab ছাড়া অন্য কোনো প্রয়োজনীয় resource নেই। শেষের command-এ `NotFound` দেখালে Namespace মুছে গেছে।

## Checkpoint

1. ConfigMap থেকে env var ও file mount-এর update behavior কেন আলাদা?
2. Secret-এর data Base64 encoded হলেই encrypted হয় কি?
3. Application config file reload না করলে update কার্যকর হবে কীভাবে?
4. Secret read permission কারা পাবে, তা কীভাবে সীমিত করবে?
