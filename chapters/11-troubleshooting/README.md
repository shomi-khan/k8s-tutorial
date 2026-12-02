# Chapter 11: ByteBistro Down! Evidence দিয়ে Troubleshooting

[← Tutorial home](../../README.md) · [← Chapter 10: Control Plane](../10-control-plane/README.md)

Customer বলছে ByteBistro খুলছে না। Developer বলছে Pod Running। Operations team বলছে Node Ready। তাহলে request কোথায় আটকে আছে?

Troubleshooting-এর কাজ random command চালানো নয়। একটি hypothesis তৈরি, evidence সংগ্রহ, failure boundary চিহ্নিত এবং পরিবর্তনের পর ফলাফল যাচাই করা।

## 1. Request journey-কে layer-এ ভাগ করো

```mermaid
flowchart TD
  U["Client"] --> DNS["DNS resolution"]
  DNS --> EXT["External entry point / Ingress"]
  EXT --> SVC["Service"]
  SVC --> EP["EndpointSlice"]
  EP --> POD["Pod"]
  POD --> APP["Application process"]
  APP --> DEP["Database / dependency"]
```

Request journey-র যে boundary-তে failure, সেখান থেকে diagnosis শুরু করো। সব সমস্যার জন্য Pod restart সমাধান নয়।

## 2. প্রথমে scope ও symptom নির্ধারণ

প্রশ্ন করো:
- সব user আক্রান্ত, নাকি একটি user?
- সব endpoint, নাকি একটি path?
- একটি namespace, নাকি cluster-wide?
- সদ্য deploy বা config change হয়েছে?
- Error timeout, connection refused, 404, 503, নাকি 500?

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

- **Pending:** scheduling, PVC, quota বা image pull issue।
- **ImagePullBackOff:** image name, tag, registry access বা pull secret।
- **CrashLoopBackOff:** process বারবার exit করছে; previous logs ও exit reason দেখো।
- **Running but NotReady:** readiness probe, startup বা application readiness।
- **OOMKilled:** memory limit ও usage investigate করো।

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

EndpointSlice-এ eligible address না থাকলে:
- Service selector Pod label-এর সঙ্গে match করে?
- Pod Ready?
- Service port ও targetPort ঠিক?
- Pod-এর application সত্যিই targetPort-এ listen করছে?

Service ClusterIP আছে মানেই backend endpoint আছে, এমন নয়।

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

DNS failure হলে Service name, namespace, CoreDNS Pod ও DNS policy inspect করো। DNS resolve হচ্ছে কিন্তু connection ব্যর্থ হলে Service endpoint, NetworkPolicy, port এবং application listener পরীক্ষা করো।

## 7. Ingress layer

```bash
kubectl get ingress -A
kubectl describe ingress <name> -n <namespace>
kubectl get ingressclass
kubectl get pods,services -n <controller-namespace>
kubectl logs deployment/<controller-deployment> -n <controller-namespace>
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

- **Logs:** Application বা component কী লিখেছে।
- **Events:** Kubernetes resource-এর lifecycle-এ কী ঘটেছে, তার short-lived diagnostic record।
- **Metrics:** সময়ের সঙ্গে resource usage, request rate, latency ইত্যাদি trend।

একটি log line পুরো system-এর health প্রমাণ করে না। Timestamp ও correlation ID দিয়ে request trace করতে পারলে diagnosis সহজ হয়।

## 10. Safe troubleshooting discipline

1. Current context ও namespace নিশ্চিত করো।
2. Read-only command দিয়ে evidence নাও।
3. একটি hypothesis লিখে রাখো।
4. একবারে একটি reversible change করো।
5. Change-এর আগে/পরে behavior তুলনা করো।
6. Root cause ও preventive action document করো।

Production-এ `kubectl delete pod`, `rollout restart`, Secret পরিবর্তন বা Node drain করার আগে impact ও owner নিশ্চিত করো।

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
