# Lab 02: Pod-এর network, lifecycle ও identity

এই Lab-এ ByteBistro-র জন্য একটি standalone Pod তৈরি করব। Pod-এ দুটি container থাকবে: whoami server এবং একটি helper। Helper container থেকে `localhost`-এ request পাঠিয়ে shared network namespace পরীক্ষা করব। এরপর container restart এবং Pod replacement-এর পার্থক্য দেখব।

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

যদি `pod-lab` Namespace আগে থেকেই থাকে, এখানে থামো। এটি আগেরবার Lab চালানোর পর থেকে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, আগে নিশ্চিত হও। শুধু `kubectl get all` বা কয়েকটি resource type inspect করে সিদ্ধান্ত নিও না, কারণ Kubernetes-এ আরও অনেক ধরনের namespaced resource থাকতে পারে।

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

Manifest-এ প্রথমে Namespace, তারপর Pod declare করা হয়েছে। Pod-এ দুটি container থাকবে:

- `web`: whoami server চালায় এবং port 80-এ listen করে।
- `helper`: আপাতত sleep process চালিয়ে সচল থাকে। পরে এই container থেকে localhost request পাঠাব।

দুই container-এর জন্য CPU ও memory request এবং limit আলাদাভাবে দেওয়া হয়েছে। Pod কোন Node-এ চলবে, তা হিসাব করার সময় Scheduler সব container-এর request যোগ করে। যেমন web container-এর CPU request `100m` এবং helper-এর `50m`; তাই Pod-এর মোট CPU request `150m`। `100m` মানে 0.1 CPU core, আর `64Mi` মানে 64 mebibytes memory। Request হলো scheduling-এর হিসাবের জন্য চাওয়া resource, container-এর বর্তমান ব্যবহার নয়। Limit container-এর resource ব্যবহারের সর্বোচ্চ সীমা নির্ধারণ করে।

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

Output-এ metadata, desired spec এবং observed status-এর অংশগুলো খুঁজে বের করো।

- `metadata.labels`: Pod-এর label।
- `spec.containers`: Pod-এ কোন container declare করা হয়েছে।
- `status.phase`: Pod-এর lifecycle phase।
- `status.conditions`: Pod Ready কি না, তার মতো condition।

Phase `Running` হলেই Ready condition True হবে, এমন নয়। Chapter 08-এ readiness probe কীভাবে কাজ করে শিখব।

## 5. Shared localhost পরীক্ষা

Command-এর অংশগুলো হলো:

- **`kubectl exec`**: Pod-এর ভেতরে command চালায়।
- **`-n pod-lab`**: Pod-টি কোন Namespace-এ আছে তা নির্দিষ্ট করে।
- **`-c helper`**: Pod-এর কোন container-এ command চালাবে তা বেছে নেয়।
- **`--`**: kubectl-এর option শেষ করে; এর পরের অংশটি container-এর command, এখানে `curl`।

~~~bash
kubectl exec pod-explorer -n pod-lab -c helper -- curl -sS http://127.0.0.1/
~~~

whoami server থেকে plain-text HTTP response পাওয়ার কথা। Response-এ request এবং server container-এর তথ্য থাকবে। Helper container-এর `127.0.0.1` একই Pod-এর network namespace ব্যবহার করছে। তাই `localhost` request-টি web container-এর port 80-এ পৌঁছায়।

এখানে দুই container আলাদা Pod-এ থাকলে তাদের localhost আলাদা হতো। তখন localhost দিয়ে একে অপরকে পাওয়া যেত না।

## 6. Pod IP ও UID নোট করো

~~~bash
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}'
~~~

UID ও Pod IP নোট করো।

- **UID:** Pod object-এর unique identity।
- **Pod IP:** Cluster-এর ভিতরে Pod-কে address করার IP। এটি স্থায়ী ধরে নেওয়া যাবে না।

## 7. Container restart observe করো

এবার helper container-এর main process বন্ধ করব। Manifest-এ `exec sleep 3600` দেওয়া আছে। `exec`-এর কারণে `sleep` process-টিই container-এর PID 1। এই process-টিকে terminate করলে container বন্ধ হয়ে যাবে।

~~~bash
kubectl exec pod-explorer -n pod-lab -c helper -- sh -c 'kill -KILL 1' || true
~~~

Process বন্ধ করার পর container exit করবে, তাই `kubectl exec` error দেখাতে পারে। এই experiment-এ সেটি প্রত্যাশিত। Pod-এর `restartPolicy: Always` থাকায় kubelet একই Pod-এর মধ্যে helper container আবার চালু করার চেষ্টা করবে।

Restart count বাড়া পর্যন্ত পর্যবেক্ষণ করো:

এই command-এ **`-w`** হলো `--watch`-এর সংক্ষিপ্ত রূপ। এটি একবার output দেখিয়ে শেষ না করে resource-এর পরিবর্তন হলে নতুন output দেখায়। Container restart count বাড়তে থাকলে তা দেখতে পাবে। Watch বন্ধ করতে `Ctrl+C` চাপো।

~~~bash
kubectl get pod pod-explorer -n pod-lab -w
~~~

`RESTARTS` column-এর সংখ্যা বাড়তে দেখবে। Pod আবার `READY 2/2` এবং `STATUS Running` হলে Ctrl+C চাপো। এর অর্থ helper container আবার চালু হয়েছে এবং Pod-এর দুই container-ই Ready। যদি দীর্ঘ সময়েও restart না হয়, Ctrl+C দিয়ে watch বন্ধ করে `kubectl describe pod` ও Events inspect করো। তারপর:

~~~bash
kubectl get pod pod-explorer -n pod-lab -o jsonpath='{.metadata.uid}{"\n"}{range .status.containerStatuses[*]}{.name}{": "}{.restartCount}{"\n"}{end}'
kubectl describe pod pod-explorer -n pod-lab
kubectl exec pod-explorer -n pod-lab -c helper -- curl -sS http://127.0.0.1/ >/dev/null && echo "web container is still responding"
~~~

UID আগের মতোই থাকবে, কিন্তু helper container-এর restart count বেড়ে যাবে। অর্থাৎ container restart হয়েছে, Pod object নতুন করে তৈরি হয়নি।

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

নতুন Pod-এর UID আগেরটির চেয়ে আলাদা হবে। Pod IP একই থাকতে পারে, আবার বদলেও যেতে পারে। IP বদলানো নিশ্চিত নয়। UID বদলানোই নতুন Pod object তৈরি হওয়ার নির্ভরযোগ্য প্রমাণ।

## 9. Cleanup

~~~bash
kubectl delete namespace pod-lab
kubectl wait --for=delete namespace/pod-lab --timeout=60s
kubectl get namespace pod-lab
~~~

Namespace delete করার পর এর ভেতরের resource সরাতে Kubernetes-এর কিছু সময় লাগতে পারে। `kubectl wait` Namespace object পুরোপুরি মুছে যাওয়া পর্যন্ত অপেক্ষা করে। শেষের `kubectl get`-এ `NotFound` দেখালে cleanup সম্পন্ন হয়েছে। Wait timeout হলে Namespace-এর status ও Events inspect করো; বারবার delete command চালানোর আগে cleanup কেন আটকে আছে তা খুঁজে বের করো।

Namespace delete হলে Lab-এর Pod-সহ এর সব namespaced resource মুছে যাবে। নিশ্চিত হও `pod-lab` Namespace-টি শুধু এই Lab-এর জন্য ব্যবহার করেছ।

## Checkpoint

- Pod-এর দুই container localhost share করে কেন?
- Container restart হলে UID কি বদলায়?
- Pod delete/recreate করলে UID কেন বদলায়?
- Running phase মানেই readiness নিশ্চিত কি?
- Production-এ standalone Pod-এর বদলে Deployment কেন ব্যবহার করা হয়?
