# Lab 08: Startup, Readiness ও Liveness Probe

[← Chapter 08](../README.md)

এই Lab-এ Minikube-এ whoami server Deployment ও Service তৈরি করব। প্রথমে Startup probe failure, তারপর Readiness failure এবং শেষে Liveness failure তৈরি করব। প্রতিটি ক্ষেত্রে Pod status, EndpointSlice ও restart count পর্যবেক্ষণ করব।

> **Safety:** সব resource **probe-lab** Namespace-এ থাকবে। Cleanup-এ Namespace delete করলে এর সব namespaced resource মুছে যাবে। অন্য কাজের resource থাকলে Lab চালিও না।

## 1. Context ও Namespace যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get namespace probe-lab
~~~

Context **minikube** না হলে **kubectl config use-context minikube** চালাও। Node Ready না হলে থামো।

Namespace **probe-lab** আগে থেকেই থাকলে থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও Namespace-টি শুধু এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই cleanup করো:

~~~bash
kubectl delete namespace probe-lab
kubectl wait --for=delete namespace/probe-lab --timeout=60s
~~~

Namespace না থাকলে পরের ধাপে যাও।

## 2. Deployment ও Service তৈরি

**probe-demo.yaml**:

~~~yaml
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
        - name: whoami
          image: traefik/whoami:v1.11.0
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
~~~

Apply করো:

~~~bash
kubectl apply -f probe-demo.yaml
kubectl rollout status deployment/web -n probe-lab --timeout=120s
kubectl expose deployment web --name=web --port=80 --target-port=80 -n probe-lab
kubectl get pods,services -n probe-lab
~~~

Service-এর selector **app: web** label-যুক্ত Pod খুঁজে পাবে। এরপর EndpointSlice-এ Ready endpoint দেখা যাবে।

## 3. Startup probe failure তৈরি

Deployment-এর Pod template patch করলে নতুন ReplicaSet তৈরি হয় এবং নতুন Pod rollout শুরু হয়। পুরোনো Pod-গুলো replacement Ready না হওয়া পর্যন্ত traffic নিতে পারে। এবার Startup probe-এর port 80 থেকে 81 করব। whoami server port 80-এ listen করে, তাই port 81-এ connection সফল হবে না। Path-এর বদলে port ভুল করছি, যাতে server কোন URL path handle করে তার ওপর experiment নির্ভর না করে:

~~~bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/startupProbe/httpGet/port","value":81}]'
kubectl get pods -n probe-lab -w
~~~

Startup probe প্রতি 5 সেকেন্ডে পরীক্ষা করছে এবং 12টি consecutive failure-এর পর kubelet container terminate করবে। Pod-এর `restartPolicy: Always` হওয়ায় container আবার start হবে। প্রথম probe কখন চলবে তার ওপর নির্ভর করে প্রায় এক মিনিট অপেক্ষা করতে হতে পারে। Watch-এ restart count বাড়লে Ctrl+C চাপো।

তারপর Events দেখো:

~~~bash
kubectl describe pods -n probe-lab
~~~

Startup probe fail থাকা অবস্থায় readiness ও liveness probe execution শুরু হয় না। তাই startup failure-এর কারণে container restart হচ্ছে, অন্য probe-এর কারণে নয়।

## 4. Startup probe ঠিক করো

~~~bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/startupProbe/httpGet/port","value":80}]'
kubectl rollout status deployment/web -n probe-lab --timeout=120s
kubectl get pods -n probe-lab
~~~

Startup probe success হলে readiness ও liveness probe কাজ শুরু করতে পারে।

## 5. Readiness failure তৈরি

এবার Readiness probe-এর port 80 থেকে 81 করো। ফলে container চললেও readiness check connection করতে পারবে না:

~~~bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/port","value":81}]'
kubectl get pods -n probe-lab -w
~~~

নতুন ReplicaSet-এর তৈরি হওয়া Pod-টির Ready condition False হওয়া পর্যন্ত অপেক্ষা করো। পুরোনো Ready Pod-গুলো rollout-এর সময় traffic নিতে পারে। Watch বন্ধ করতে Ctrl+C চাপো। এরপর:

~~~bash
kubectl get pods -n probe-lab
kubectl get endpointslice -n probe-lab \
  -l kubernetes.io/service-name=web -o yaml
~~~

EndpointSlice-এর **conditions.ready** field দেখো। Readiness fail করা Pod traffic-এর জন্য eligible নয়; কিন্তু container restart count বাড়ার কথা নয়। **kubectl rollout status** এখানে চালিও না, কারণ নতুন Pod Ready না হওয়ায় rollout complete হবে না।

## 6. Readiness ঠিক করো

~~~bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/port","value":80}]'
kubectl rollout status deployment/web -n probe-lab --timeout=120s
kubectl get pods -n probe-lab
kubectl get endpointslice -n probe-lab \
  -l kubernetes.io/service-name=web -o yaml
~~~

এবার Pod Ready হওয়া এবং EndpointSlice-এ Ready endpoint ফিরে আসা দেখো।

## 7. Liveness failure তৈরি

এবার Liveness probe-এর port 80 থেকে 81 করো। Deployment আবার নতুন Pod rollout করবে; নতুন Pod startup ও readiness pass করার পর liveness check connection করতে না পেরে fail করবে:

~~~bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/port","value":81}]'
kubectl get pods -n probe-lab -w
~~~

Liveness probe প্রতি 10 সেকেন্ডে পরীক্ষা করছে এবং 3টি consecutive failure-এর পর container restart করবে। তাই restart count বাড়তে কিছু সময় লাগবে। Watch বন্ধ করতে Ctrl+C চাপো। তারপর:

~~~bash
kubectl describe pods -n probe-lab
kubectl get pods -n probe-lab -o 'custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[0].ready,RESTARTS:.status.containerStatuses[0].restartCount'
~~~

Liveness failure container restart trigger করে। Readiness failure-এর মতো শুধু endpoint eligibility সরায় না।

## 8. Liveness ঠিক করো

~~~bash
kubectl patch deployment web -n probe-lab --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/port","value":80}]'
kubectl rollout status deployment/web -n probe-lab --timeout=120s
kubectl get pods -n probe-lab
~~~

## 9. Cleanup

~~~bash
kubectl delete namespace probe-lab
kubectl wait --for=delete namespace/probe-lab --timeout=60s
kubectl get namespace probe-lab
~~~

## Checkpoint

1. Startup probe failure হলে readiness ও liveness probe কেন run করে না?
2. Readiness failure-এ EndpointSlice-এর Ready condition কীভাবে বদলায়?
3. Readiness failure-এ restart count কেন বাড়ে না?
4. Liveness failure-এ কী ঘটে?
5. Probe endpoint database outage-এর ওপর নির্ভর করলে কী ঝুঁকি?
