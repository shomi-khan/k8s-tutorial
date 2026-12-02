# Lesson 04.2: Service দিয়ে Backend খুঁজে পাওয়া

[← Networking Journey](../README.md) · [← Pod Networking](01-pod-networking.md)

ByteBistro-র Frontend এখন Backend Pod-এর IP-তে request পাঠায়। Backend Deployment-এ তিনটি replica আছে। একটি Pod crash করলে Deployment নতুন Pod তৈরি করে, কিন্তু নতুন Pod-এর IP আগেরটির মতো নাও হতে পারে। Frontend-এর configuration কে update করবে?

আমাদের দরকার Pod-এর সামনে একটি স্থায়ী পরিচয়। Kubernetes **Service** সেই abstraction দেয়।

## Service কী সমস্যা সমাধান করে?

Service হলো Kubernetes API resource, যা একটি logical group of Pods-এর জন্য stable network endpoint প্রকাশ করে। সাধারণ ClusterIP Service-এর একটি virtual IP এবং DNS name থাকে। Client Pod IP-এর বদলে Service-এ request পাঠায়।

```mermaid
flowchart LR
  F["Frontend Pod"] -->|"backend:80"| S["backend Service<br/>stable ClusterIP"]
  S --> DP["Service data plane"]
  DP --> B1["Backend Pod A"]
  DP --> B2["Backend Pod B"]
  DP --> B3["Backend Pod C"]
```

Service-এর selector Pod-এর label match করে। যেমন `app: backend` selector `app=backend` label-যুক্ত eligible Pod-গুলোকে backend হিসেবে নির্বাচন করে। Pod replace হলে Service-এর identity একই থাকে; backend endpoint list update হয়।

## Service manifest পড়ি

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: app
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

- `type: ClusterIP`: cluster-এর ভেতরে Service expose করে; এটিই default type।
- `selector`: কোন Pod backend হবে তা label দিয়ে নির্বাচন করে।
- `port: 80`: client Service-এ যে port-এ connect করবে।
- `targetPort: 8080`: selected Pod-এর যে port-এ application listen করছে।

Client `backend:80`-এ request পাঠায়; Pod-এ request পৌঁছায় port 8080-এ। `containerPort: 8080` লেখা থাকলেই application ওই port-এ listen করবে এমন নিশ্চয়তা নেই।

## EndpointSlice: Service-এর backend কারা?

Service selector নিজে Pod-এ packet পাঠায় না। Kubernetes controller-গুলো selector অনুযায়ী matching endpoint খুঁজে EndpointSlice resource update করে। EndpointSlice-এ backend address, port ও readiness condition থাকে।

```mermaid
flowchart TD
  S["Service selector"] --> C["EndpointSlice controller"]
  C --> E["EndpointSlice"]
  E --> A["Pod IP A"]
  E --> B["Pod IP B"]
  E --> D["Pod IP C"]
  E -. "endpoint information" .-> DP["Node data plane"]
  DP --> A
  DP --> B
  DP --> D
```

EndpointSlice হলো backend endpoint-এর control-plane representation। এটি নিজে proxy নয়, packet forward করে না।

## Packet কে forward করে?

Service-এর ClusterIP সাধারণত virtual IP; এটি কোনো Pod-এর IP নয় এবং সাধারণত Node-এর physical network interface-এ আলাদা IP হিসেবে বসানোও হয় না। Kubernetes-এর Service implementation node-level data plane configure করে, যাতে ওই virtual IP ও port-এ আসা traffic eligible endpoint-এ forward হয়।

এখানে **Control Plane** আর **Data Plane** আলাদা করে ভাবো। Control Plane Service ও EndpointSlice-এর মতো resource-এর desired/current information maintain করে। Data Plane হলো Node-এর network forwarding mechanism, যা বাস্তবে packet সঠিক endpoint-এ পাঠায়। ঐতিহাসিকভাবে kube-proxy iptables বা IPVS rules দিয়ে করতে পারে। কিছু cluster kube-proxy বাদ দিয়ে eBPF-based implementation ব্যবহার করে।

- **Service API object:** stable service intent ও identity প্রকাশ করে।
- **EndpointSlice:** backend endpoint-এর তথ্য প্রকাশ করে।
- **kube-proxy বা বিকল্প dataplane:** packet forwarding behavior বাস্তবায়ন করে।

## DNS: IP মুখস্থ না করে নাম ব্যবহার

Cluster DNS Service-এর নাম resolve করতে সাহায্য করে। একই Namespace-এর Pod সাধারণত `http://backend` ব্যবহার করতে পারে। অন্য Namespace থেকে fully qualified service name-এর default format:

`backend.app.svc.cluster.local`

এখানে `backend` Service-এর নাম, `app` Namespace এবং `svc.cluster.local` হলো default cluster DNS suffix। Cluster domain configure করে অন্য suffix-ও ব্যবহার করা যায়।

DNS নামকে address-এ resolve করে। DNS HTTP path দেখে Backend বা Frontend বেছে নেয় না, application response proxy-ও করে না।

## Service-এর ধরন

- **ClusterIP:** cluster-এর ভেতরে stable virtual endpoint।
- **NodePort:** প্রতিটি Node-এর IP-তে নির্দিষ্ট port খুলে Service-কে বাইরে থেকে পৌঁছানোর পথ দেয়।
- **LoadBalancer:** environment-এর external load-balancer integration-কে external exposure provision/configure করতে অনুরোধ করে।
- **ExternalName:** DNS CNAME দিয়ে Service name-কে external DNS name-এর সঙ্গে map করে। এটি ClusterIP-এর মতো packet forward করে না; DNS alias দেয়।

পরের lesson-এ NodePort ও LoadBalancer-এর বাইরের traffic path আলাদা করে দেখব।

## নিজেকে যাচাই করো

1. Pod IP বদলালেও Service address একই থাকে কেন?
2. Selector ভুল হলে EndpointSlice-এ কী সমস্যা দেখা যাবে?
3. EndpointSlice এবং kube-proxy-এর দায়িত্বের পার্থক্য কী?
4. DNS কি HTTP path routing করে?
5. Service port ও targetPort আলাদা রাখা হয় কেন?
