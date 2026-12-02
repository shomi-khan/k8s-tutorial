# Chapter 08: Application Healthy কি না?

[← Tutorial home](../../README.md) · [← Chapter 07: Scheduling](../07-scheduling/README.md)

ByteBistro-র নতুন Backend Pod Kubernetes-এ Running দেখাচ্ছে। কিন্তু application এখনো database connection তৈরি করছে। এই সময় request পাঠালে error হতে পারে। আবার process জীবিত থাকলেও application deadlock হয়ে request handle না করতে পারে।

তাই **Running**, **Ready** এবং **Healthy** একই কথা নয়। এই chapter-এ Startup, Readiness ও Liveness probe-এর পার্থক্য শিখব।

## 1. Container Running মানেই User-এর জন্য Ready নয়

Pod-এর phase Running মানে Pod-এর অন্তত একটি primary container শুরু হয়েছে বা চলছে। কিন্তু application traffic গ্রহণের জন্য প্রস্তুত কি না, সেটি আলাদা প্রশ্ন।

উদাহরণ:
- Application process চলছে, কিন্তু database migration এখনো শেষ হয়নি।
- HTTP server start হয়েছে, কিন্তু cache warm-up চলছে।
- Process alive, কিন্তু internal deadlock-এর কারণে request handle করছে না।

Service সাধারণত Ready Pod-কে traffic-এর জন্য eligible endpoint হিসেবে বিবেচনা করে। তাই readiness গুরুত্বপূর্ণ।

## 2. তিনটি Probe, তিনটি আলাদা প্রশ্ন

| Probe | প্রশ্ন | ব্যর্থ হলে |
|---|---|---|
| Startup | Application startup শেষ করেছে? | kubelet container restart করে; startup সফল না হওয়া পর্যন্ত অন্য probe স্থগিত |
| Readiness | এখন traffic নিতে প্রস্তুত? | Pod Ready নয়; Service endpoint traffic-এর জন্য eligible থাকে না |
| Liveness | Application process recoverable অবস্থায় আছে? | kubelet container restart করে |

**Startup probe** slow-starting application-কে initial boot-এর সময় premature liveness restart থেকে বাঁচায়।

**Readiness probe** application traffic নিতে পারছে কি না নির্ধারণে সাহায্য করে। এটি container restart করে না।

**Liveness probe** application আটকে গেলে container restart trigger করতে পারে। ভুল liveness probe transient dependency outage-এ restart loop তৈরি করতে পারে।

## 3. Probe-এর mechanism

Kubernetes HTTP GET, TCP socket, gRPC বা exec command দিয়ে probe চালাতে পারে। HTTP probe-এ 200–399 response success হিসেবে ধরা হয়। TCP probe connection establish করতে পারলে success। Exec probe command exit code 0 হলে success।

```mermaid
flowchart TD
  K["kubelet"] --> S["Startup probe"]
  S -->|success| R["Readiness probe"]
  S -->|failure threshold reached| X["Restart container"]
  R -->|failure| NR["Pod not Ready"]
  R -->|success| L["Liveness probe"]
  L -->|failure threshold reached| X
  L -->|success| OK["Container continues"]
```

Diagram-টি ধারণাগত। Startup probe configured থাকলে startup success না হওয়া পর্যন্ত liveness ও readiness probe execution শুরু হয় না।

## 4. Probe configuration

```yaml
containers:
  - name: backend
    image: nginx:1.27
    ports:
      - containerPort: 80
    startupProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 5
      failureThreshold: 30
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
```

এখানে startup probe সর্বোচ্চ প্রায় 150 সেকেন্ড পর্যন্ত startup-এর সুযোগ দেয় (probe timing ও initial scheduling-এর কারণে বাস্তবে সামান্য পার্থক্য হতে পারে)। Startup success না হওয়া পর্যন্ত readiness/liveness probe চলবে না।

## 5. Probe design-এর সতর্কতা

- Readiness check এমন হওয়া উচিত যা সত্যিই traffic নিতে পারার অবস্থা বোঝায়।
- Liveness check-এ external database ping যোগ করলে database outage-এ সব Pod একসঙ্গে restart হতে পারে।
- Liveness probe খুব aggressive হলে startup বা temporary pause-এ অযথা restart হবে।
- Probe endpoint-এর কাজ lightweight রাখা ভালো।
- Probe success মানেই end-to-end user journey বা সব downstream dependency healthy, এমন নিশ্চয়তা নয়।

## 6. Lab 08: Probe behavior পরীক্ষা

[Lab 08: Startup, readiness ও liveness](labs/08-probes.md)

Lab-এ একটি Deployment-এ probe configure করবে, readiness failure তৈরি করবে, liveness failure দিয়ে restart count observe করবে এবং probe-এর ভুল configuration-এর প্রভাব বুঝবে।

## Checkpoint

1. Pod Running কিন্তু Ready false হতে পারে কেন?
2. Readiness failure-এ container restart হয় কি?
3. Startup probe কেন slow-starting application-এর জন্য উপকারী?
4. Database outage হলে liveness probe কীভাবে ভুলভাবে সব Pod restart করাতে পারে?
5. Probe success কি application-এর সব dependency healthy প্রমাণ করে?

## Next Chapter

[Chapter 09: Kubernetes Security ও RBAC](../09-security/README.md)

এবার ByteBistro team-এর সব developer যেন production Secret বা সব namespace-এর resource access করতে না পারে, সে ব্যবস্থা করব।

## Further Reading

- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
