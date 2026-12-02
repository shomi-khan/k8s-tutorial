# Lab 02: Pod-এর network, lifecycle ও identity

এই Lab-এ ByteBistro-র জন্য একটি standalone Pod তৈরি করব। Pod-এ থাকবে whoami server web container এবং একটি helper container। Helper-এর localhost request দিয়ে shared network namespace পরীক্ষা করব। এরপর container restart ও Pod replacement-এর পার্থক্য দেখব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। Active context যাচাই না করে command চালিও না। এই Lab-এর Namespace হলো `pod-lab`; Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর Pod নয়। Namespace আগে থেকেই থাকলে সেটি যে শুধু এই Lab-এর জন্যই তৈরি হয়েছিল, তা নিশ্চিত না হওয়া পর্যন্ত Lab চালিও না।

[← Chapter 02: Pods](../README.md)

## 1. Context ও Namespace যাচাই

~~~bash
kubectl config current-context
kubectl get nodes
kubectl get namespace pod-lab
~~~

Context `minikube` এবং Node `Ready` হওয়া উচিত। অন্য context active থাকলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Output `minikube` না হলে থামো।

যদি `pod-lab` Namespace আগে থেকেই থাকে, থামো। এটি আগের Lab run থেকে রয়ে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, তা নিশ্চিত করো। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

যদি নিশ্চিত হও এটি শুধু এই Lab-এর আগের run-এর Namespace, তাহলে আগের resource cleanup করে শুরু করতে পারো:

~~~bash
kubectl delete namespace pod-lab
kubectl wait --for=delete namespace/pod-lab --timeout=60s
~~~

Namespace না থাকলে পরের ধাপে যাও।

## 2. Pod manifest তৈরি

~~~bash
cat > pod-explorer.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: pod-lab
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-explorer
  namespace: pod-lab
  labels:
    lab: pod-explorer
spec:
  restartPolicy: Always
  containers:
    - name: web
      image: traefik/whoami:v1.11.0
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: 100m
          memory: 64Mi
        limits:
          cpu: 250m
          memory: 128Mi
    - name: helper
      image: curlimages/curl:8.10.1
      command: ["sh", "-c", "exec sleep 3600"]
      resources:
        requests:
          cpu: 50m
          memory: 32Mi
        limits:
          cpu: 100m
          memory: 64Mi
EOF
~~~

Manifest-এ প্রথমে Namespace এবং পরে Pod declare করা হয়েছে। Pod-এ দুটি container আছে:

- `web`: whoami server চালায় এবং port 80-এ listen করে।
- `helper`: আপাতত sleep process চালিয়ে সচল থাকে। পরে এই container থেকে localhost request পাঠাব।

দুই container-এর resource request ও limit আলাদা করে declare করা হয়েছে। Kubernetes scheduling-এর সময় Pod-এর সব container-এর request একত্রে বিবেচনা করে। যেমন web container-এর CPU request 100m এবং helper-এর 50m, তাই Pod-এর মোট CPU request 150m। `100m` মানে 0.1 CPU core; `64Mi` মানে 64 mebibytes memory। Request actual usage নয়। Limit হলো container-এর resource usage-এর upper bound।

## 3. Apply এবং observe

~~~bash
kubectl apply -f pod-explorer.yaml
kubectl wait --for=condition=Ready pod/pod-explorer -n pod-lab --timeout=120s
kubectl get pod pod-explorer -n pod-lab -o wide
kubectl describe pod pod-explorer -n pod-lab
~~~

Pod status, IP, Node, image, resource ও Events পর্যবেক্ষণ করো। প্রথমবার image download হতে সময় লাগতে পারে। Wait timeout হলে Pod-এর Events ও container state দেখো:

~~~bash
kubectl describe pod pod-explorer -n pod-lab
kubectl get events -n pod-lab --sort-by=.metadata.creationTimestamp
~~~

## 4. Metadata, spec, status

~~~bash
kubectl get pod pod-explorer -n pod-lab -o yaml
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.labels}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.spec.containers[*].name}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.phase}{"\n"}'
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}{"\n"}'
~~~

Output থেকে metadata, desired spec এবং observed status identify করো।

- `metadata.labels`: Pod-এর label।
- `spec.containers`: Pod-এ কোন container declare করা হয়েছে।
- `status.phase`: Pod-এর lifecycle phase।
- `status.conditions`: Pod Ready কি না, তার মতো condition।

Phase `Running` হলেই Ready condition True হবে, এমন নয়। Chapter 08-এ readiness probe কীভাবে কাজ করে শিখব।

## 5. Shared localhost পরীক্ষা

~~~bash
kubectl exec pod-explorer -n pod-lab -c helper -- curl -sS http://127.0.0.1/
~~~

whoami server-এর plain-text HTTP response পাওয়া উচিত। Response-এ request ও container-এর তথ্য দেখতে পাবে। Helper container-এর `127.0.0.1` একই Pod-এর network namespace ব্যবহার করছে। তাই সেটি web container-এর port 80-এ পৌঁছাতে পারছে।

এখানে দুই container আলাদা Pod-এ থাকলে তাদের localhost আলাদা হতো। তখন localhost দিয়ে একে অপরকে পাওয়া যেত না।

## 6. Pod IP ও UID নোট করো

~~~bash
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}'
~~~

UID ও Pod IP নোট করো।

- **UID:** Pod object-এর unique identity।
- **Pod IP:** Cluster-এর ভিতরে Pod-কে address করার IP। এটি স্থায়ী ধরে নেওয়া যাবে না।

## 7. Container restart observe করো

এবার helper container-এর main process বন্ধ করব। Manifest-এ `exec sleep 3600` ব্যবহার করেছি, তাই `sleep` process-টিই container-এর PID 1। সেটিকে terminate করলে container exit করবে।

~~~bash
kubectl exec pod-explorer -n pod-lab -c helper -- sh -c 'kill -KILL 1' || true
~~~

Container বন্ধ হওয়ার কারণে `kubectl exec` error দেখাতে পারে। এটি এই experiment-এ প্রত্যাশিত। Pod-এর `restartPolicy: Always` থাকায় kubelet একই Pod-এর মধ্যে helper container আবার চালানোর চেষ্টা করবে।

Restart count বাড়া পর্যন্ত পর্যবেক্ষণ করো:

~~~bash
kubectl get pod pod-explorer -n pod-lab -w
~~~

Output-এর `RESTARTS` column বাড়ার পর Pod আবার `READY 2/2` এবং `STATUS Running` হলে Ctrl+C চাপো। এতে helper container restart সম্পন্ন হয়েছে। যদি দীর্ঘ সময়েও restart না হয়, Ctrl+C দিয়ে watch বন্ধ করে `kubectl describe pod` ও Events inspect করো। তারপর:

~~~bash
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{range .status.containerStatuses[*]}{.name}{": "}{.restartCount}{"\n"}{end}'
kubectl describe pod pod-explorer -n pod-lab
kubectl exec pod-explorer -n pod-lab -c helper -- curl -sS http://127.0.0.1/ >/dev/null && echo "web container is still responding"
~~~

UID আগের মতোই থাকবে, কিন্তু helper container-এর restart count বাড়বে। অর্থাৎ container restart হয়েছে, Pod object replace হয়নি।

## 8. Pod identity বদলাও

এবার পুরো Pod object delete করব:

~~~bash
kubectl delete pod pod-explorer -n pod-lab --wait=true
kubectl get pods -n pod-lab
~~~

Pod-এর manifest এখনো file-এ আছে, কিন্তু Kubernetes নিজে থেকে নতুন Pod তৈরি করবে না। আবার apply করলে নতুন Pod object তৈরি হবে:

~~~bash
kubectl apply -f pod-explorer.yaml
kubectl wait --for=condition=Ready pod/pod-explorer -n pod-lab --timeout=120s
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}'
~~~

নতুন UID হবে। IP একই বা ভিন্ন হতে পারে; IP পরিবর্তন guaranteed নয়। UID পরিবর্তন নতুন Pod object তৈরি হওয়ার প্রমাণ।

## 9. Cleanup

~~~bash
kubectl delete namespace pod-lab
kubectl wait --for=delete namespace/pod-lab --timeout=60s
kubectl get namespace pod-lab
~~~

Namespace delete request দেওয়ার পর Kubernetes cleanup শেষ করতে কিছু সময় নিতে পারে। তাই `kubectl wait` Namespace object পুরোপুরি মুছে যাওয়া পর্যন্ত অপেক্ষা করে। শেষের `kubectl get`-এ `NotFound` দেখালে cleanup সম্পন্ন হয়েছে। Wait timeout হলে Namespace-এর status ও Events inspect করো; বারবার delete command চালানোর আগে cleanup কেন আটকে আছে তা খুঁজে বের করো।

Namespace delete হলে Lab-এর Pod-সহ এর সব namespaced resource মুছে যাবে। নিশ্চিত হও `pod-lab` Namespace-টি শুধু এই Lab-এর জন্য ব্যবহার করেছ।

## Checkpoint

- Pod-এর দুই container localhost share করে কেন?
- Container restart হলে UID কি বদলায়?
- Pod delete/recreate করলে UID কেন বদলায়?
- Running phase মানেই readiness নিশ্চিত কি?
- Production-এ standalone Pod-এর বদলে Deployment কেন ব্যবহার করা হয়?
