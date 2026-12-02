# Lab 01: ByteBistro-এর প্রথম Kubernetes workload

[← Chapter 01](../README.md)

## ByteBistro-র সমস্যা

Developer-এর laptop-এ menu web container চলছে, কিন্তু team-এর অন্য engineer-রা একইভাবে environment তৈরি করতে পারছে না। হাতে-কলমে একটি Kubernetes workload তৈরি করে দেখি, manifest জমা দেওয়ার পর কীভাবে একটি Pod running অবস্থায় পৌঁছায়।

এই lab-এ Minikube cluster-এ আলাদা Namespace ও whoami server Pod তৈরি করব। এরপর Pod status, Events ও HTTP response inspect করব।

> **Safety:** নিজের local Minikube cluster ব্যবহার করো। এই lab-এর Namespace হলো `bytebistro-ch01`। Namespace আগে থেকেই থাকলে সেটি যে শুধু এই Lab-এর জন্যই তৈরি হয়েছিল, তা নিশ্চিত না হওয়া পর্যন্ত Lab চালিও না। Namespace delete করলে তার সব namespaced resource মুছে যাবে, শুধু এই Lab-এর Pod নয়।

## 1. Context ও cluster যাচাই

~~~bash
minikube status -p minikube
kubectl config current-context
kubectl get nodes
~~~

Minikube cluster চালু থাকতে হবে এবং Node-এর status `Ready` হতে হবে। Minikube বা kubectl install না থাকলে repository root-এর [Learning environment](../../../README.md#learning-environment) অংশ অনুসরণ করো। Cluster বন্ধ থাকলে `minikube start --driver=docker` চালাও।

Context `minikube` না হলে:

~~~bash
kubectl config use-context minikube
kubectl config current-context
~~~

Output `minikube` না হলে থামো।

## 2. Namespace আগে থেকেই আছে কি না দেখো

~~~bash
kubectl get namespace bytebistro-ch01
~~~

যদি Namespace-টি আগে থেকেই থাকে, এখানে থামো। এটি আগেরবার Lab চালানোর পর থেকে গেছে কি না এবং এর মধ্যে অন্য কোনো প্রয়োজনীয় resource আছে কি না, আগে নিশ্চিত হও। শুধু `kubectl get all` দেখে সিদ্ধান্ত নিও না, কারণ ওই command সব ধরনের namespaced resource দেখায় না।

যদি নিশ্চিত হও যে Namespace-টি কেবল এই Lab-এর আগের run-এর জন্য তৈরি হয়েছিল, তখনই নিচের command দিয়ে পরিষ্কার করতে পারো:

~~~bash
kubectl delete namespace bytebistro-ch01
kubectl wait --for=delete namespace/bytebistro-ch01 --timeout=60s
~~~

Namespace delete হওয়ার পর পরের ধাপে যাও। Namespace না থাকলে সরাসরি পরের ধাপে যেতে পারো।

## 3. Manifest তৈরি

~~~bash
cat > bytebistro-first-pod.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: bytebistro-ch01
---
apiVersion: v1
kind: Pod
metadata:
  name: menu-web
  namespace: bytebistro-ch01
  labels:
    app: menu-web
spec:
  containers:
    - name: web
      image: traefik/whoami:v1.11.0
      ports:
        - name: http
          containerPort: 80
EOF
~~~

Manifest-এ দুটি Kubernetes object আছে। প্রথম object-টি Namespace তৈরি করে। দ্বিতীয় object-টি সেই Namespace-এর মধ্যে Pod তৈরি করে। YAML-এর `---` চিহ্ন একাধিক document আলাদা করে।

দুটি object-এর field-গুলো আলাদা করে পড়ি:

- **প্রথম object**: `apiVersion: v1` core API group-এর version বোঝায়; `kind: Namespace` বলে Namespace object তৈরি হবে; `metadata.name` হলো Namespace-এর নাম।
- **দ্বিতীয় object**: `kind: Pod` বলে Pod তৈরি হবে; `metadata.name` Pod-এর নাম; `metadata.namespace` Pod-টি কোন Namespace-এ থাকবে তা নির্ধারণ করে।
- **`metadata.labels`**: `app: menu-web` একটি key-value label, যা পরে selector দিয়ে Pod খুঁজতে কাজে লাগবে।
- **`spec`**: Pod-এর desired configuration রাখে। এর `containers` list-এ container-এর নাম ও image দেওয়া হয়েছে।
- **Indentation**: YAML-এ indentation দেখে বোঝা যায় কোন field কোন object বা field-এর child।

Pod specification-এ image, label ও container port declare করা হয়েছে। Label হলো key-value metadata, যা পরে Service ও controller-কে Pod খুঁজে পেতে সাহায্য করে। এই Lab-এ label-টি inspect করব; Service-এর সঙ্গে এর ব্যবহার Chapter 04-তে শিখব।

`containerPort: 80` manifest-এ ঘোষণা করে যে container-এর application port 80 ব্যবহার করার কথা। এটি whoami server-কে port 80-এ listen করায় না; whoami server image-এর নিজস্ব configuration-ই listening port নির্ধারণ করে। এই field নিজে থেকে Pod-কে Internet বা host machine থেকে reachable করে না। Network access এবং Service-এর `targetPort` Chapter 04-তে শিখব।

## 4. Apply এবং observe

~~~bash
kubectl apply -f bytebistro-first-pod.yaml
kubectl get namespace bytebistro-ch01
kubectl get pods -n bytebistro-ch01 -o wide
kubectl describe pod menu-web -n bytebistro-ch01
~~~

এই command-এ ব্যবহৃত flag-গুলো YAML-এর অংশ নয়; এগুলো `kubectl`-কে অতিরিক্ত নির্দেশ দেয়:

- **`-f <file>`**: manifest file থেকে resource পড়তে বলে। `-f` হলো `--filename`-এর সংক্ষিপ্ত রূপ।
- **`-n <namespace>`**: কোন Namespace-এ resource খুঁজবে তা নির্দিষ্ট করে। `-n` হলো `--namespace`-এর সংক্ষিপ্ত রূপ।
- **`-o wide`**: output-এ Pod IP ও Node-এর মতো অতিরিক্ত column দেখায়। `-o` হলো `--output`-এর সংক্ষিপ্ত রূপ।

প্রথমবার image download করতে কিছুটা সময় লাগতে পারে। Pod `Ready` না হওয়া পর্যন্ত অপেক্ষা করো:

~~~bash
kubectl wait --for=condition=Ready pod/menu-web -n bytebistro-ch01 --timeout=120s
kubectl get pod menu-web -n bytebistro-ch01 -o wide
~~~

Event দেখো:

~~~bash
kubectl get events -n bytebistro-ch01 --sort-by=.metadata.creationTimestamp
~~~

Pod-এর status `Pending` বা `ImagePullBackOff` হলে `describe` command-এর output-এর Events অংশ দেখো। `Pending` মানে Pod এখনো চালু হওয়ার আগের প্রয়োজনীয় ধাপগুলো পার হতে পারেনি। `ImagePullBackOff` মানে Kubernetes image download করতে পারেনি এবং কিছুক্ষণ পর আবার চেষ্টা করবে। `kubectl wait` timeout হলে সেটি শুধু জানায় যে নির্ধারিত সময়ের মধ্যে Pod Ready হয়নি। কেন হয়নি, তা `describe` ও Events দেখে খুঁজে বের করো।

## 5. Application-এ request পাঠাও

একটি terminal খোলা রেখে সেখানে port-forward command চালাও:

~~~bash
kubectl port-forward pod/menu-web 8080:80 -n bytebistro-ch01
~~~

এই command তোমার local machine-এর port `8080` থেকে Pod-এর port `80`-এ সাময়িক connection তৈরি করে। Command-টি চলতে দাও। এবার অন্য terminal খুলে চালাও:

~~~bash
curl -I http://localhost:8080
~~~

HTTP response পাওয়া উচিত। কাজ শেষে port-forward terminal-এ Ctrl+C চাপো। Port-forward debugging-এর সুবিধা; এটি production exposure পদ্ধতি নয়।

## 6. Resource inspect করো

~~~bash
kubectl get pod menu-web -n bytebistro-ch01 -o yaml
kubectl get pod menu-web -n bytebistro-ch01 -o jsonpath='{.metadata.uid}{"\n"}{.status.podIP}{"\n"}{.spec.nodeName}{"\n"}'
kubectl get nodes -o wide
~~~

Output বেছে নেওয়ার flag `-o` দিয়ে পুরো object বা নির্দিষ্ট field দেখা যায়:

- **`-o yaml`**: পুরো Pod object YAML আকারে দেখায়।
- **`-o jsonpath=...`**: object-এর ভেতর থেকে নির্দিষ্ট field বের করে। যেমন `{.metadata.uid}` metadata-এর `uid` field এবং `{.status.podIP}` status-এর `podIP` field বোঝায়।
- **`{\"\\n\"}`**: প্রতিটি value-এর পরে newline যোগ করে, যাতে output আলাদা লাইনে দেখা যায়।

এখানে Pod-এর UID, IP এবং কোন Node-এ schedule হয়েছে তা দেখবে।

- **UID:** এই Pod object-এর unique identity। একই নামের নতুন Pod তৈরি হলেও UID আলাদা হবে।
- **Pod IP:** Cluster-এর ভেতরে Pod-কে address করার IP। Pod replace হলে এই IP বদলে যেতে পারে। তাই application configuration-এ এটি স্থায়ী ধরে hard-code কোরো না।
- **Node name:** Scheduler Pod-টিকে যে Node-এ assign করেছে।

Pod IP ও stable Service discovery Chapter 04-তে বিস্তারিত শিখব।

## 7. Experiment

আগে অনুমান করো, তারপর পরীক্ষা করো:

1. `containerPort` value 80 থেকে 8080 করলে whoami server কি নিজে 8080-এ listen করবে? কেন?
2. `kubectl get pods -n bytebistro-ch01` আর `kubectl get pods -A`-এর পার্থক্য কী?
3. `kubectl describe`-এর Events থেকে Pod তৈরি হওয়ার ধাপগুলো খুঁজে দেখো।
4. Pod Ready হওয়ার আগে HTTP request পাঠালে কী হতে পারে?
5. এই Pod object delete করলে কি Kubernetes নিজে থেকে নতুন Pod তৈরি করবে? Chapter 03-তে Deployment শিখলে এই behavior কীভাবে বদলাবে?

## 8. Cleanup

~~~bash
kubectl delete namespace bytebistro-ch01
kubectl wait --for=delete namespace/bytebistro-ch01 --timeout=60s
kubectl get namespace bytebistro-ch01
~~~

এই Namespace-এ Lab-এর বাইরের কোনো প্রয়োজনীয় resource না থাকলেই কেবল delete করবে। Namespace delete করলে এর ভেতরের সব namespaced resource-ও মুছে যাবে। Delete request দেওয়ার পর Namespace-এর ভেতরের resource সরাতে Kubernetes-এর কিছু সময় লাগতে পারে। `kubectl wait` Namespace object পুরোপুরি মুছে যাওয়া পর্যন্ত অপেক্ষা করে। শেষের `kubectl get`-এ `NotFound` দেখালে cleanup সম্পন্ন হয়েছে। Wait timeout হলে Namespace-এর status ও Events inspect করো; বারবার delete command চালিয়ে যাওয়ার বদলে আগে cleanup কেন আটকে আছে তা খুঁজে বের করো।

## Checkpoint

- Namespace কেন ব্যবহার করেছি?
- Pod-এর `containerPort` কি বাইরে থেকে access নিশ্চিত করে?
- Pod-এর Node ও IP কীভাবে inspect করলে?
- `kubectl apply` এবং `kubectl get`-এর কাজ আলাদা কী?
- Pod delete করলে replacement কে তৈরি করে?
- Pod Ready হওয়ার আগে HTTP request পাঠালে কী হতে পারে?
