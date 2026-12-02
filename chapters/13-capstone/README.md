# Chapter 13: ByteBistro-র Release Day: Capstone

[← Tutorial home](../../README.md) · [← Chapter 12: Production](../12-production/README.md)

## Incident: নতুন release-এর পর ByteBistro-তে order নেওয়া যাচ্ছে না

ByteBistro নতুন release-এর rehearsal করছে। এই capstone-এ বাস্তব Frontend বা order-processing Backend তৈরি করব না। তার বদলে দুটি আলাদা demo workload ব্যবহার করে Frontend ও Backend-এর network role simulate করব। Release-এর আগে team কয়েকটি প্রশ্নের উত্তর চায়:

- Frontend কীভাবে Backend খুঁজে পাবে, যখন Pod IP বদলে যেতে পারে?
- Application configuration কীভাবে image rebuild না করে বদলানো যাবে?
- Dedicated data-writer Pod replace হলেও proof file কীভাবে থাকবে?
- Application healthy না হলে traffic কীভাবে থামবে?
- কে Kubernetes API-তে কী করতে পারবে?
- Request route না হলে কোন evidence দিয়ে কারণ খুঁজবে?

আগের chapter-গুলোতে প্রতিটি সমস্যার সমাধান আলাদাভাবে শিখেছ। এবার ByteBistro-র release day-তে সেই ধারণাগুলো একসঙ্গে কাজে লাগাবে।

এই Capstone একটি learning environment, production-ready commerce platform নয়। এখানে real database, payment gateway, production credential, trusted TLS Certificate Authority বা cloud infrastructure ব্যবহার করা হবে না।

## 1. Release plan: সমস্যা থেকে সমাধান

| ByteBistro-র প্রয়োজন | যে failure এড়াতে চাই | Kubernetes সমাধান |
|---|---|---|
| Frontend-কে Backend খুঁজে পেতে হবে | Pod IP বদলালে connection ভেঙে যায় | ClusterIP Service ও Ingress |
| Replica-র configuration একই হতে হবে | Image rebuild বা manual edit | ConfigMap ও Secret |
| Pod replacement-এর পর data রাখতে হবে | Container filesystem হারিয়ে যায় | PVC |
| Unhealthy Pod-এ traffic যাওয়া যাবে না | Process চলছে, কিন্তু application প্রস্তুত নয় | Readiness/Liveness Probe |
| API access সীমিত করতে হবে | Application অপ্রয়োজনীয় privilege পায় | ServiceAccount ও RBAC |
| Failure-এর কারণ জানতে হবে | অনুমান করে debugging | Events, EndpointSlice ও logs |

## 2. Target architecture

~~~mermaid
flowchart TD
  U["Customer / curl"] --> IC["Ingress Controller"]
  IC --> FS["Frontend Service"]
  IC --> BS["Backend Service"]
  FS --> FP["Frontend Pods"]
  BS --> BP["Backend Pods"]
  CM["ConfigMap"] --> BP
  SEC["Secret"] --> BP
  DATA["Data-writer Pod"] --> PVC["PersistentVolumeClaim"]
  PVC --> PV["PersistentVolume"]
  SA["ServiceAccount + RBAC"] -.-> BP
~~~

Architecture-টি শেখার সুবিধার জন্য সরল রাখা হয়েছে। Local Minikube-এ Traefik Controller Node বা host-এর HTTP entry point-এ expose হবে। বাস্তব cloud environment-এ Controller-কে সাধারণত NodePort বা LoadBalancer Service এবং সংশ্লিষ্ট cloud integration-এর মাধ্যমে expose করা হয়। Frontend ও Backend Service-এর ClusterIP address stable রাখে; Ingress Controller host/path rule অনুযায়ী Service বেছে নেয়।

এই Capstone-এ Frontend এবং Backend দুটোই `traefik/whoami` image চালাবে। আলাদা Deployment ও Service থাকার কারণে তাদের network identity এবং routing আলাদাভাবে পরীক্ষা করা যাবে। তবে এগুলো বাস্তব business logic চালায় না এবং Frontend থেকে Backend API call-ও করে না। Data-writer Pod আলাদাভাবে PVC পরীক্ষা করবে। Ingress-এর `/api` path Backend Service-এ route হবে। তবে Frontend demo endpoint নিজে Backend API call করবে না। ConfigMap ও Secret কীভাবে Pod-এ inject হয়, তা দেখানো হবে। তবে whoami server এই value ব্যবহার করে database connection তৈরি করবে না। এখানে real database, order processing logic, message broker, payment provider, trusted production certificate, secret manager, monitoring বা backup system নেই। এগুলো production design-এর আলাদা দায়িত্ব।

## 3. Mission 1: Frontend ও Backend আলাদা workload

**সমস্যা:** Frontend ও Backend একই workload-এ রাখলে তাদের আলাদাভাবে scale বা release করা কঠিন হতে পারে।

**সমাধান:** Frontend ও Backend-এর জন্য আলাদা Deployment তৈরি করব। প্রতিটি Deployment নিজের Pod-এর replica সংখ্যা বজায় রাখার চেষ্টা করবে।

## 4. Mission 2: Pod IP বদলালেও service discovery

**সমস্যা:** Backend Pod delete/recreate হলে নতুন Pod-এর IP বদলাতে পারে। Frontend যদি পুরোনো Pod IP hard-code করে, request ব্যর্থ হবে।

**সমাধান:** Backend-এর সামনে ClusterIP Service থাকবে। Ingress Controller hostname ও path-এর rule দেখে Frontend অথবা Backend Service-এ request পাঠাবে।

## 5. Mission 3: Configuration ও credential আলাদা রাখা

**সমস্যা:** Environment-specific configuration image-এর মধ্যে bake করলে প্রতিটি environment-এর জন্য image rebuild করতে হয়। Credential image-এ রাখলে leak-এর ঝুঁকি থাকে।

**সমাধান:** সাধারণ configuration-এর জন্য ConfigMap এবং sensitive value সরবরাহের demonstration-এর জন্য dummy Secret ব্যবহার করব। Lab-এর Secret-এ কখনো real credential দেবে না।

## 6. Mission 4: Pod replacement-এর পর data রাখা

**সমস্যা:** Container-এর writable filesystem Pod replacement-এর সঙ্গে হারিয়ে যেতে পারে।

**সমাধান:** আলাদা data-writer Pod-এ PVC-backed volume mount করে একটি proof file রাখব। Pod delete করে নতুন Pod তৈরি করার পর file-টি অক্ষত আছে কি না পরীক্ষা করব। এই exercise PVC-এর lifecycle বোঝায়; Backend Deployment নিজে এই volume ব্যবহার করছে না। PVC Pod replacement-এর পর data ধরে রাখতে পারে, কিন্তু underlying disk/Node failure বা accidental deletion থেকে backup-এর মতো সুরক্ষা দেয় না। এটি database backup-এর বিকল্প নয়।

## 7. Mission 5: Unhealthy workload ও access control

**সমস্যা:** Process চলছে মানেই application customer-এর request নিতে প্রস্তুত নয়। Backend-এর অপ্রয়োজনীয় API permission-ও থাকা উচিত নয়।

**সমাধান:** Readiness ও Liveness probe ব্যবহার করব। ServiceAccount-এর জন্য namespace-scoped Role/RoleBinding তৈরি করে least-privilege permission দেব এবং `kubectl auth can-i` দিয়ে permission পরীক্ষা করব। Lab-এর whoami server নিজে Kubernetes API call করবে না।

## 8. Mission 6: Request failure diagnose করা

**সমস্যা:** Backend Service-এর selector ভুল হলে Pod Running থাকলেও Service-এর ready endpoint নাও থাকতে পারে।

**সমাধান:** EndpointSlice এবং Events পরীক্ষা করব। ইচ্ছাকৃতভাবে Service selector ভুল করে failure তৈরি করব, তারপর evidence দেখে কারণ খুঁজে ঠিক করব।

## 9. Lab 13: ByteBistro release deploy ও troubleshoot

[Lab 13: Kubernetes application stack capstone](labs/13-bytebistro-capstone.md)

Lab-এ isolated Minikube profile ব্যবহার করে mission-গুলো একে একে সম্পন্ন করবে। প্রতিটি ধাপে আগে failure scenario পড়বে, তারপর resource তৈরি করবে, behavior observe করবে এবং evidence দিয়ে যাচাই করবে।

## Expected request path

Customer request-এর logical path হবে:

~~~text
Customer → Minikube Node/host HTTP entry → Traefik Ingress Controller
         → Ingress host/path rule → Frontend or Backend Service → Ready Pod
~~~

এটি local lab-এর path। Production cloud-এ external Load Balancer, DNS, TLS termination ও network target mode provider অনুযায়ী আলাদা হতে পারে।

## Completion criteria

Capstone complete তখনই, যখন ব্যাখ্যা করতে পারবে:
- Frontend কেন Backend Pod IP hard-code করে না।
- Ingress Resource ও Controller-এর কাজ কীভাবে আলাদা।
- ConfigMap ও Secret কীভাবে Pod-এ পৌঁছায়।
- Backend Pod replace হলে Service কীভাবে নতুন endpoint পায়।
- PVC কেন container filesystem থেকে আলাদা।
- Readiness failure হলে traffic behavior কী।
- ServiceAccount-কে cluster-admin না দিয়ে Role দেওয়া কেন ভালো।
- Selector mismatch হলে কোন evidence root cause দেখায়।
- Local Minikube demonstration আর production cloud architecture কোথায় আলাদা।

## Reflection: ByteBistro কি release-এর জন্য প্রস্তুত?

1. কোন mission-এ কোন Kubernetes concept ব্যবহার করলে?
2. কোন failure scenario ইচ্ছাকৃতভাবে তৈরি ও diagnose করেছ?
3. এই capstone-এ কোন production concern এখনো অনুপস্থিত?
4. Real order database-এর জন্য কী ধরনের backup ও recovery দরকার?
5. Traffic বাড়লে capacity, autoscaling ও multi-Node availability কীভাবে পরিকল্পনা করবে?

নতুন tool শেখার আগে ByteBistro-র কোন operational problem সেটি সমাধান করছে, তা চিহ্নিত করো।
