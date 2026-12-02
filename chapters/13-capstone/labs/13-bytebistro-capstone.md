# Lab 13: ByteBistro Kubernetes Application Stack Capstone

[← Chapter 13](../README.md)

## Release-day mission: ByteBistro-কে আবার request নিতে সক্ষম করো

Release-এর আগে team জানে Frontend ও Backend আলাদা deploy করতে হবে, Backend Pod IP বদলাতে পারে, configuration environment অনুযায়ী বদলাবে এবং Pod replacement-এর পর data টিকে থাকতে হবে। Release-এর পর request route না হলে root cause-ও খুঁজে বের করতে হবে।

প্রতিটি section একটি বাস্তব operational প্রয়োজনের সমাধান। আগে সমস্যাটি বুঝবে, তারপর Kubernetes resource তৈরি করবে, শেষে evidence দিয়ে যাচাই করবে।

এই Lab-এ আলাদা Minikube profile-এ whoami-ভিত্তিক Frontend ও Backend demo workload deploy করব। পাশাপাশি ConfigMap, dummy Secret, PVC, Ingress এবং RBAC ব্যবহার করব। এটি Kubernetes resource ও request routing শেখার Capstone, বাস্তব commerce application নয়। Ingress Controller হিসেবে Minikube-এর Traefik addon ব্যবহার করব।

> **Safety:** `capstone-lab` নামে আলাদা Minikube profile ব্যবহার করব। Cleanup-এ শুধু এই profile delete হবে; default `minikube` cluster পরিবর্তন হবে না। শুরু করার আগে `minikube profile list` দিয়ে profile আছে কি না দেখো। Profile আগে থেকেই থাকলে সেটি তোমার আগের Capstone run-এর কি না নিশ্চিত হও; নিশ্চিত না হলে থামো। Traefik addon-এর জন্য Minikube v1.39.0 বা পরবর্তী version প্রয়োজন। এটি third-party addon; Minikube maintainers এটি maintain বা verify করে না। [Official addon instructions](https://minikube.sigs.k8s.io/docs/handbook/addons/traefik/) দেখে version ও behavior যাচাই করো।

## 1. Isolated cluster তৈরি

প্রথমে existing profile যাচাই করো:

```bash
minikube version
minikube profile list
```

যদি `capstone-lab` profile আগে থেকেই থাকে, সেটি আগেরবার Capstone চালানোর পর থেকে রয়ে গেছে কি না যাচাই করো। এতে অন্য কোনো প্রয়োজনীয় workload বা data থাকলে থামো। নিশ্চিত হলে যে এটি শুধু আগের Capstone run-এর profile, নতুন করে শুরু করতে:

```bash
minikube delete -p capstone-lab
```

এরপর cluster তৈরি করো:

```bash
minikube start -p capstone-lab --driver=docker
kubectl config use-context capstone-lab
kubectl config current-context
kubectl get nodes
minikube addons enable traefik -p capstone-lab
kubectl wait --for=condition=Ready pods \
  -l app.kubernetes.io/name=traefik -n kube-system --timeout=180s
kubectl get ingressclass
```

Traefik addon একটি third-party Ingress Controller install করে। Local addon Node-এর HTTP ও HTTPS entry point expose করে। এটি কোনো cloud Load Balancer তৈরি করে না।

## Mission 1: Environment ও configuration-এর ভিত্তি

একই image test ও production-এ চালাতে configuration আলাদা রাখতে হবে। Namespace দিয়ে capstone resource isolate করব; ConfigMap ও dummy Secret দিয়ে configuration delivery দেখব।

## 2. Namespace ও configuration

এই profile-এ `bytebistro` Namespace আগে থেকে আছে কি না দেখো:

```bash
kubectl get namespace bytebistro
```

Namespace আগে থেকেই থাকলে থামো। এটি আগের Capstone run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, আগে নিশ্চিত হও। কয়েকটি resource type-এর তালিকা দেখে Namespace সম্পূর্ণ খালি বা নিরাপদ ধরে নিও না। যদি নিশ্চিত হও Namespace-টি শুধু আগের Capstone run-এর resource ধারণ করছে, তখনই cleanup করো:

```bash
kubectl delete namespace bytebistro
kubectl wait --for=delete namespace/bytebistro --timeout=60s
```

Namespace না থাকলে বা আগের Lab-এর resource নিরাপদে cleanup করার পর এটি তৈরি করো:

```bash
kubectl create namespace bytebistro --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap backend-config -n bytebistro \
  --from-literal=APP_ENV=capstone \
  --from-literal=LOG_LEVEL=info
kubectl create secret generic backend-credentials -n bytebistro \
  --from-literal=DATABASE_USER=demo-user \
  --from-literal=DATABASE_PASSWORD=dummy-only
kubectl create serviceaccount backend-identity -n bytebistro
kubectl patch serviceaccount backend-identity -n bytebistro \
  --type=merge -p '{"automountServiceAccountToken":false}'
```

এই Secret-এ শুধু dummy value ব্যবহার করা হয়েছে। এখানে কোনো real credential দেবে না।

## Mission 2: Backend চালাও এবং stable address দাও

Backend Pod replace হলে তার IP বদলে যেতে পারে। তাই Frontend-এ Pod IP hard-code না করে Service-এর stable name ব্যবহার করব।

## 3. Backend workload ও Service

`backend.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: bytebistro
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      serviceAccountName: backend-identity
      containers:
        - name: backend
          image: traefik/whoami:v1.11.0
          ports:
            - containerPort: 80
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
          readinessProbe:
            tcpSocket:
              port: 80
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: bytebistro
spec:
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f backend.yaml
kubectl rollout status deployment/backend -n bytebistro --timeout=120s
kubectl get pods,services -n bytebistro
kubectl get endpointslices -n bytebistro
```

এই whoami server database connection তৈরি করে না বা environment variable ব্যবহার করে business logic চালায় না। এখানে শুধু ConfigMap/Secret কীভাবে Pod-এ পৌঁছায় এবং Service কীভাবে stable address দেয়, তা দেখানো হচ্ছে।

## Mission 3: Frontend আলাদা workload হিসেবে চালাও

Frontend ও Backend আলাদা Deployment হলে independently update ও scale করা যায়। Frontend-এর জন্যও Service তৈরি করব।

## 4. Frontend workload ও Service

`frontend.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: bytebistro
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: whoami
          image: traefik/whoami:v1.11.0
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: bytebistro
spec:
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f frontend.yaml
kubectl rollout status deployment/frontend -n bytebistro --timeout=120s
kubectl get pods,services -n bytebistro
```

Frontend-ও একটি whoami demo workload। এটি নিজে Backend API call করে না। পরের Ingress test-এ শুধু `/` এবং `/api` path সঠিক Service-এ route হচ্ছে কি না পরীক্ষা করবে।

## Mission 4: Pod replace হলেও data রাখো

Pod-এর writable container filesystem স্থায়ী storage নয়। PVC-backed volume-এ proof file রেখে Pod delete/recreate করে যাচাই করব।

## 5. PVC ও persistent data

`pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
  namespace: bytebistro
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
```

তোমার cluster-এর Default StorageClass-এর নাম `standard` না হলে manifest-এর `storageClassName`-এ সঠিক নাম বসাও:

```bash
kubectl get storageclass
kubectl apply -f pvc.yaml
kubectl get pvc -n bytebistro
kubectl describe pvc orders-data -n bytebistro
```

PVC-এর status `Bound` হলে পরের ধাপে যাও। যদি `Pending` থাকে, `kubectl describe pvc`-এর Events এবং StorageClass-এর `volumeBindingMode` পরীক্ষা করো। `WaitForFirstConsumer` হলে PVC consumer Pod schedule না হওয়া পর্যন্ত Pending থাকা স্বাভাবিক; writer Pod তৈরি করার পর আবার PVC status দেখবে।

একটি writer Pod তৈরি করব। Manifest-টি `data-writer.yaml` নামে save করো:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: data-writer
  namespace: bytebistro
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
kubectl apply -f data-writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n bytebistro --timeout=120s
kubectl get pvc orders-data -n bytebistro
kubectl get pod data-writer -n bytebistro -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid'
kubectl exec data-writer -n bytebistro -- sh -c 'echo "capstone order proof" > /data/order-proof.txt'
kubectl delete pod data-writer -n bytebistro
kubectl apply -f data-writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n bytebistro --timeout=120s
kubectl get pod data-writer -n bytebistro -o 'custom-columns=NAME:.metadata.name,UID:.metadata.uid'
kubectl exec data-writer -n bytebistro -- cat /data/order-proof.txt
```

## Mission 5: Customer request-এর entry point তৈরি করো

একাধিক application-এর জন্য আলাদা external entry না বানিয়ে host/path rule দিয়ে একটি ingress entry point-এ request route করব।

## 6. Ingress Resource

`bytebistro-ingress.yaml` নামে file তৈরি করো:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bytebistro
  namespace: bytebistro
spec:
  ingressClassName: traefik
  rules:
    - host: shop.local
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

```bash
kubectl apply -f bytebistro-ingress.yaml
kubectl get ingress -n bytebistro
kubectl get ingressclass
kubectl get pods -n kube-system
```

Minikube profile-এর IP নিয়ে host/path route test:

```bash
MINIKUBE_IP=$(minikube ip -p capstone-lab)
curl -i --resolve "shop.local:80:$MINIKUBE_IP" http://shop.local/
curl -i --resolve "shop.local:80:$MINIKUBE_IP" http://shop.local/api
```

যদি driver-এর কারণে host machine থেকে Minikube IP reachable না হয়, একটি terminal-এ Traefik Service-এ port-forward চালাও:

```bash
kubectl port-forward -n kube-system svc/traefik 8080:80
```

অন্য terminal-এ:

```bash
curl -i -H "Host: shop.local" http://localhost:8080/
curl -i -H "Host: shop.local" http://localhost:8080/api
```

Port-forward terminal খোলা রাখতে হবে; কাজ শেষে Ctrl+C চাপো। Ingress Controller-কে Node বা host-এর মাধ্যমে কীভাবে expose করা হবে, তা local environment ও Minikube driver-এর ওপর নির্ভর করে।

## Mission 6: Backend-এর permission সীমিত রাখো

Backend-এর জন্য ServiceAccount identity ও namespace-scoped permission define করব। `kubectl auth can-i` দিয়ে Pod list অনুমোদিত এবং Secret read নিষিদ্ধ কি না পরীক্ষা করব।

## 7. Least-privilege RBAC

`rbac.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: backend-pod-reader
  namespace: bytebistro
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: backend-pod-reader
  namespace: bytebistro
subjects:
  - kind: ServiceAccount
    name: backend-identity
    namespace: bytebistro
roleRef:
  kind: Role
  name: backend-pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rbac.yaml
kubectl auth can-i list pods -n bytebistro \
  --as=system:serviceaccount:bytebistro:backend-identity
kubectl auth can-i get secrets -n bytebistro \
  --as=system:serviceaccount:bytebistro:backend-identity
```

প্রথম command-এর output `yes` এবং দ্বিতীয়টির output `no` হওয়ার কথা। `kubectl auth can-i --as` impersonation দিয়ে RBAC authorization পরীক্ষা করে; এটি Backend process থেকে বাস্তব API request নয়। এখানে `get secrets` no মানে ServiceAccount Kubernetes API দিয়ে Secret resource read করতে পারে না। কিন্তু Backend Pod-এর environment-এ `DATABASE_PASSWORD` Secret থেকে explicitly inject করা হয়েছে, তাই application process সেই নির্দিষ্ট value ব্যবহার করতে পারে। API permission না থাকা আর Pod specification দিয়ে Secret inject না করা এক বিষয় নয়। এই lab-এ `automountServiceAccountToken: false`, কারণ whoami server Kubernetes API ব্যবহার করে না। Production-এ application API access প্রয়োজন হলেই কেবল প্রয়োজনীয় permission ও projected token configure করবে।

## Mission 7: Running Pod থাকা সত্ত্বেও request ব্যর্থ হলে diagnose করো

Service selector ভুল করলে Pod Running থাকলেও Service-এর endpoint হারাতে পারে। ইচ্ছাকৃত failure তৈরি করে EndpointSlice দেখে root cause খুঁজব, তারপর fix করব।

## 8. Controlled failure ও troubleshooting

Service selector ইচ্ছাকৃতভাবে ভুল করো:

```bash
kubectl patch service backend -n bytebistro --type=merge \
  -p '{"spec":{"selector":{"app":"wrong-label"}}}'
kubectl get endpointslices -n bytebistro \
  -l kubernetes.io/service-name=backend
```

EndpointSlice-এর ready endpoint হারিয়ে যাওয়ার কথা। Evidence নিয়ে root cause লিখে রাখো। তারপর fix:

```bash
kubectl patch service backend -n bytebistro --type=merge \
  -p '{"spec":{"selector":{"app":"backend"}}}'
kubectl get endpointslices -n bytebistro \
  -l kubernetes.io/service-name=backend
```

## 9. Architecture inspection

```bash
kubectl get all -n bytebistro
kubectl get configmap,secret,pvc,ingress,role,rolebinding,serviceaccount -n bytebistro
kubectl get endpointslices -n bytebistro
kubectl get events -n bytebistro --sort-by=.metadata.creationTimestamp
```

নিজেকে প্রশ্ন করো: কোন resource desired state, কোনটি backend endpoint, কোনটি runtime status, কোনটি access policy?

## 10. Cleanup

যদি port-forward terminal এখনো চালু থাকে, আগে Ctrl+C চাপো। এরপর profile cleanup করো:

```bash
kubectl config use-context minikube
minikube delete -p capstone-lab
```

এই command শুধু `capstone-lab` profile এবং এর ভেতরের সব resource মুছে দেবে। অন্য Minikube profile অক্ষত থাকবে।

## Capstone submission checklist

- [ ] Frontend ও Backend Deployment Ready
- [ ] দুইটি ClusterIP Service-এর selector সঠিক
- [ ] EndpointSlice-এ ready endpoint আছে
- [ ] ConfigMap ও dummy Secret Pod-এ inject হয়েছে
- [ ] PVC-backed file Pod replacement-এর পরও আছে
- [ ] Ingress host/path routing কাজ করছে
- [ ] ServiceAccount Pod list করতে পারে, Secret read করতে পারে না
- [ ] Selector mismatch diagnose ও fix করা হয়েছে
- [ ] Local Minikube এবং real production cloud-এর পার্থক্য ব্যাখ্যা করতে পারি

## Reflection

1. Backend Pod IP hard-code না করে Service ব্যবহার করলে কী সুবিধা?
2. Ingress Controller-এর সামনে কোন external exposure mechanism ব্যবহার করা হয়েছে?
3. Application Pod এবং data volume-এর lifecycle কীভাবে আলাদা?
4. Production-এ dummy Secret-এর বদলে credential কীভাবে manage করবে?
5. Capstone-এ কোন failure mode এখনো পরীক্ষা করা হয়নি?
