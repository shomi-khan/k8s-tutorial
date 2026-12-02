# Lab 13: ByteBistro Full-stack Capstone

[← Chapter 13](../README.md)

এই lab-এ একটি isolated Minikube profile-এ Frontend, Backend, ConfigMap, dummy Secret, PVC, Ingress ও RBAC একত্রে deploy করব। Ingress controller-এর জন্য Minikube Traefik addon ব্যবহার করব।

> **Safety:** `capstone-lab` নামে আলাদা Minikube profile ব্যবহার করব। Cleanup-এ শুধু এই profile delete হবে। এটি default `minikube` cluster পরিবর্তন করবে না। Minikube version ও driver অনুযায়ী Traefik addon availability যাচাই করো।

## 1. Isolated cluster তৈরি

```bash
minikube start -p capstone-lab --driver=docker
kubectl config use-context capstone-lab
kubectl config current-context
kubectl get nodes
minikube addons enable traefik -p capstone-lab
```

Traefik Ready হওয়া পর্যন্ত:

```bash
kubectl get pods -n kube-system
```

## 2. Namespace ও configuration

```bash
kubectl create namespace bytebistro
kubectl create configmap backend-config -n bytebistro \
  --from-literal=APP_ENV=capstone \
  --from-literal=LOG_LEVEL=info
kubectl create secret generic backend-credentials -n bytebistro \
  --from-literal=DATABASE_USER=demo-user \
  --from-literal=DATABASE_PASSWORD=dummy-only
kubectl create serviceaccount backend-identity -n bytebistro
```

এই Secret-এর value dummy। কোনো real credential ব্যবহার করবে না।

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
          image: kicbase/echo-server:1.0
          ports:
            - containerPort: 8080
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
              port: 8080
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: 8080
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
      targetPort: 8080
```

```bash
kubectl apply -f backend.yaml
kubectl rollout status deployment/backend -n bytebistro
kubectl get pods,services -n bytebistro
kubectl get endpointslices -n bytebistro
```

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
        - name: nginx
          image: nginx:1.27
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
kubectl rollout status deployment/frontend -n bytebistro
kubectl get pods,services -n bytebistro
```

## 5. PVC ও persistent data

``pvc.yaml``:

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

Default StorageClass-এর নাম ভিন্ন হলে সেটি ব্যবহার করো:

```bash
kubectl get storageclass
kubectl apply -f pvc.yaml
kubectl get pvc -n bytebistro
```

একটি writer Pod:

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
kubectl exec data-writer -n bytebistro -- sh -c 'echo "capstone order proof" > /data/order-proof.txt'
kubectl delete pod data-writer -n bytebistro
kubectl apply -f data-writer.yaml
kubectl wait --for=condition=Ready pod/data-writer -n bytebistro --timeout=120s
kubectl exec data-writer -n bytebistro -- cat /data/order-proof.txt
```

## 6. Ingress Resource

``bytebistro-ingress.yaml``:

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

যদি driver-এর কারণে host machine থেকে Minikube IP reachable না হয়, Minikube service/driver-specific access method ব্যবহার করো। Ingress controller Node/host exposure local environment-এর ওপর নির্ভর করে।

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

প্রথমটি yes এবং দ্বিতীয়টি no হওয়া উচিত। Backend-কে API access দরকার না হলে production-এ ServiceAccount token automount বন্ধ রাখার কথা বিবেচনা করো।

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

```bash
kubectl config use-context minikube
minikube delete -p capstone-lab
```

এই profile-এর সব lab resource মুছে যাবে। অন্য Minikube profile অক্ষত থাকবে।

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
