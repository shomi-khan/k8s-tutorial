# Chapter 11: ByteBistro Down! Evidence দিয়ে Troubleshooting

[← Tutorial home](../../README.md) · [← Chapter 10: Control Plane](../10-control-plane/README.md)

Customer বলছে ByteBistro খুলছে না। Developer বলছে Pod Running। Operations team বলছে Node Ready। তাহলে request কোথায় আটকে আছে?

Troubleshooting মানে এলোমেলোভাবে command চালানো নয়। প্রথমে একটি সম্ভাব্য কারণ (hypothesis) ভাবতে হবে, তারপর evidence সংগ্রহ করে failure কোন layer-এ ঘটছে তা চিহ্নিত করতে হবে। পরিবর্তন করার পর ফলাফলও যাচাই করতে হবে।

## 1. Request journey-কে layer-এ ভাগ করো

```mermaid
flowchart TD
  U["Client"] --> DNS["DNS resolution"]
  DNS --> EXT["External entry point / Ingress<br/>(if used)"]
  EXT --> SVC["Service virtual IP / NodePort"]
  SVC --> DP["Service data plane"]
  DP --> POD["Selected backend Pod"]
  POD --> APP["Application process"]
  APP --> DEP["Database / dependency"]

  EP["EndpointSlice<br/>backend endpoint information"] -. "watched by" .-> DP["Service data plane<br/>kube-proxy or replacement"]
```

Request যাত্রার যে ধাপে সমস্যা হচ্ছে, সেখান থেকেই diagnosis শুরু করো। Client যদি DNS resolve করতে না পারে, তাহলে Pod restart করে লাভ নেই। আবার DNS ঠিক থাকলেও Service-এর কোনো endpoint না থাকলে healthy application process-এও request পৌঁছাবে না। তাই আগে failure-এর layer খুঁজে বের করো, তারপর সেই layer-এর evidence পরীক্ষা করো।

## 2. প্রথমে scope ও symptom নির্ধারণ

প্রশ্ন করো:
- সব user আক্রান্ত, নাকি একটি user?
- সব endpoint, নাকি একটি path?
- একটি namespace, নাকি cluster-wide?
- সদ্য deploy বা config change হয়েছে?
- Error timeout, connection refused, 404, 503, নাকি 500?

প্রথমে সমস্যাটি কতটা বিস্তৃত, তা বোঝো। শুধু একটি endpoint fail করলে পুরো cluster restart করার কথা ভাবার প্রয়োজন নেই। একটি Namespace-এর সব Pod fail করলে namespace-level configuration বা shared dependency দেখো; সব Namespace আক্রান্ত হলে Node, network বা control plane-এর দিকে investigation বাড়াও।

প্রথম evidence:

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## 3. Pod layer

```bash
kubectl get pods -n <namespace> -o wide
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
```

- **Pending:** Pod এখনো Node পায়নি, অথবা Node-এ assign হওয়ার পর image pull বা volume setup-এর মতো কাজ শেষ হওয়ার অপেক্ষায় আছে। `kubectl get pod -o wide`-এ NODE column ফাঁকা কি না দেখো। Node assign হয়ে থাকলে `describe`-এর Events দেখো।
- **ImagePullBackOff:** এটি container-এর waiting reason, Pod-এর phase নয়। Kubernetes container image download করতে পারছে না। Image name/tag, registry DNS/network, private registry credential ও image existence যাচাই করো।
- **CrashLoopBackOff:** এটিও container-এর waiting reason, Pod-এর phase নয়। Container বারবার বন্ধ হয়ে যাচ্ছে, তাই Kubernetes প্রতিবার restart-এর আগে অপেক্ষার সময় বাড়াচ্ছে (backoff)। `--previous` logs, exit code, command/args, configuration ও OOMKilled reason দেখো।
- **Running but NotReady:** Process চলছে, কিন্তু readiness condition false। Probe path/port, startup, dependency ও EndpointSlice inspect করো।
- **OOMKilled:** Container-এর process memory pressure-এর কারণে kill হয়েছে। সাধারণত container তার memory limit ছাড়ালে এমন হয়। তবে Node-এর সামগ্রিক memory pressure-ও পরীক্ষা করতে হতে পারে। Container limit, request, usage, Node condition ও application memory pattern তুলনা করো।

একাধিক container থাকলে `-c <container>` দাও।

## 4. Deployment ও rollout layer

```bash
kubectl get deployment,replicaset -n <namespace>
kubectl describe deployment <name> -n <namespace>
kubectl rollout status deployment/<name> -n <namespace>
kubectl rollout history deployment/<name> -n <namespace>
```

Desired, updated, ready ও available replica count তুলনা করো। সাম্প্রতিক release-এ regression হলে rollback বিবেচনা করো, কিন্তু rollback database migration reverse করে না।

## 5. Service ও EndpointSlice

```bash
kubectl get service -n <namespace>
kubectl describe service <service> -n <namespace>
kubectl get endpointslices -n <namespace> \
  -l kubernetes.io/service-name=<service> -o yaml
```

EndpointSlice-এ traffic নেওয়ার উপযুক্ত endpoint না থাকলে নিচের বিষয়গুলো পরীক্ষা করো:
- Service selector Pod label-এর সঙ্গে match করে?
- Pod Ready?
- Service port ও targetPort ঠিক?
- Pod-এর application সত্যিই targetPort-এ listen করছে?

Service ClusterIP আছে মানেই backend endpoint আছে, এমন নয়। Selector match করলেও Pod Ready না হলে endpoint traffic-এর জন্য eligible নাও হতে পারে। EndpointSlice-এ address, port ও conditions.ready একসঙ্গে পড়ো। Address আছে কিন্তু client connection fail করলে targetPort-এ application listen করছে কি না পরীক্ষা করো।

## 6. DNS ও Network

একটি debug Pod থেকে lookup:

```bash
kubectl run net-debug -n <namespace> --rm -it \
  --image=busybox:1.36.1 --restart=Never -- sh
```

তার shell-এ:

```sh
nslookup <service-name>
wget -S -O- http://<service-name>:<port>
```

প্রথমে DNS আলাদা করে পরীক্ষা করো:

- `nslookup backend` যদি name resolve না করে, Service name, Namespace, DNS search suffix, CoreDNS Pod/Service এবং Pod-এর DNS policy দেখো।
- DNS resolve করে IP দেয়, কিন্তু `wget` বা `curl` connection fail করে, তাহলে DNS layer পেরিয়ে গেছ। এবার Service endpoint, NetworkPolicy, port এবং application listener পরীক্ষা করো।
- Connection establish হয় কিন্তু HTTP 404/500 আসে, তাহলে request application বা Ingress routing পর্যন্ত পৌঁছেছে কি না দেখো। HTTP status ও response body থেকে পরের hypothesis তৈরি করো।

`Connection refused` সাধারণত বোঝায় destination পর্যন্ত পৌঁছানো গেছে, কিন্তু ওই port-এ কোনো process listen করছে না অথবা connection reject হয়েছে। `Timeout` হলে route, firewall, NetworkPolicy বা packet drop-এর সম্ভাবনা পরীক্ষা করো। HTTP 404 route বা path ভুল হওয়ার ইঙ্গিত দিতে পারে, 503 proxy-এর কাছে ব্যবহারযোগ্য backend না থাকার ইঙ্গিত দিতে পারে, আর 500 application-এর ভেতরের error নির্দেশ করতে পারে। এগুলো সম্ভাব্য কারণের ইঙ্গিত, নিশ্চিত root cause নয়।

## 7. Ingress layer

```bash
kubectl get ingress -A
kubectl describe ingress <name> -n <namespace>
kubectl get ingressclass
kubectl get pods,deployments,daemonsets,services -n <controller-namespace>
kubectl logs <controller-pod> -n <controller-namespace> --all-containers --tail=100
```

Host/path rule, IngressClass, controller health, TLS Secret এবং backend Service/EndpointSlice পরীক্ষা করো।

## 8. Node ও resource layer

```bash
kubectl describe node <node-name>
kubectl top nodes
kubectl top pods -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Metrics-server না থাকলে `kubectl top` কাজ করবে না। Node condition, allocatable resource, pressure, taint ও scheduler Events inspect করো।

## 9. Logs, Events ও Metrics আলাদা evidence

- **Logs:** Application বা component কী ঘটেছে তা লিখেছে। CrashLoopBackOff-এ current container-এর বদলে আগের crashed instance-এর output দরকার হলে `--previous` ব্যবহার করো।
- **Events:** Kubernetes resource lifecycle-এ scheduling, image pull, probe failure বা volume attach-এর মতো ঘটনা দেখায়। Events short-lived; সব ঘটনা চিরকাল থাকে না।
- **Metrics:** সময়ের সঙ্গে CPU/memory usage, request rate, latency বা error rate-এর trend দেখায়। `kubectl top` মূলত CPU ও memory resource metrics দেখায়; request rate বা latency দেখতে application instrumentation ও monitoring system দরকার। একটি মুহূর্তের snapshot দিয়ে trend বোঝা যায় না।
- **Traces:** একটি request একাধিক service পেরিয়ে কোথায় সময় নিচ্ছে, তা দেখতে distributed tracing দরকার হতে পারে; এই tutorial-এর lab-এ tracing setup করা হয়নি.

একটি log line দেখে পুরো system healthy কি না সিদ্ধান্ত নেওয়া যায় না। Timestamp এবং **correlation ID** (একই request-কে একাধিক service-এর log-এ শনাক্ত করার identifier) ব্যবহার করে request অনুসরণ করতে পারলে diagnosis সহজ হয়।

## 10. Safe troubleshooting discipline

1. Current context ও namespace নিশ্চিত করো।
2. Read-only command দিয়ে evidence নাও।
3. একটি hypothesis লিখে রাখো।
4. একবারে একটি reversible change করো।
5. Change-এর আগে/পরে behavior তুলনা করো।
6. Root cause ও preventive action document করো।

Production-এ `kubectl delete pod`, `rollout restart`, Secret update বা Node drain করার আগে সম্ভাব্য impact এবং resource-এর দায়িত্বে থাকা team/owner নিশ্চিত করো।

## Lab 11: ইচ্ছাকৃত failure diagnose

[Lab 11: Troubleshooting scenarios](labs/11-troubleshooting.md)

Lab-এ selector mismatch, broken readiness, ভুল image এবং service targetPort mismatch তৈরি করে Events, Pod status, EndpointSlice ও logs দিয়ে diagnosis করবে।

## Checkpoint

1. Pod Running কিন্তু request fail হলে কোন layer-গুলো inspect করবে?
2. EndpointSlice empty হলে সম্ভাব্য কারণ কী?
3. CrashLoopBackOff ও ImagePullBackOff কীভাবে আলাদা করবে?
4. DNS resolve না হওয়া এবং TCP connection fail-এর পার্থক্য কী?
5. Events ও logs কেন একে অন্যের বিকল্প নয়?
6. Troubleshooting-এ একবারে একটি change কেন ভালো?

## Next Chapter

[Chapter 12: Production Reliability ও Operations](../12-production/README.md)

এবার isolated failure diagnosis থেকে production-level capacity, availability, deployment strategy ও operational practice-এ যাব।

## Further Reading

- [Debugging Pods](https://kubernetes.io/docs/tasks/debug/)
- [Debugging Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Troubleshooting Applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
