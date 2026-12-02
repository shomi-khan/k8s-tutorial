# Chapter 05: ByteBistro-র Configuration ও Secret

[← Tutorial home](../../README.md) · [← Chapter 04: Networking](../04-kubernetes-networking/README.md)

ByteBistro এখন Kubernetes-এ চলছে। Frontend Service দিয়ে Backend-এ request পাঠাতে পারছে। এবার নতুন release এল। Development environment-এ Backend-এর database address এক রকম, staging-এ আরেক রকম, production-এ অন্য রকম।

প্রতিটি environment-এর জন্য আলাদা Container Image তৈরি করতে চাই না। আবার database password application image বা Git repository-তে রাখাও নিরাপদ নয়।

তাহলে একই application image-কে environment অনুযায়ী আলাদা configuration কীভাবে দেব?

Kubernetes-এ এর জন্য **ConfigMap** এবং **Secret** আছে।

## 1. Application configuration image থেকে আলাদা কেন?

একটি application-এর code বা binary সাধারণত সব environment-এ একই রাখা যায়। কিন্তু কোন database-এ connect করবে, কত বিস্তারিত log করবে বা কোন feature চালু থাকবে, এসব setting environment অনুযায়ী বদলাতে পারে।

যেমন:

| Setting | Development | Production |
|---|---|---|
| `APP_ENV` | development | production |
| `LOG_LEVEL` | debug | warn |
| `DATABASE_HOST` | local database | production database |
| `DATABASE_PASSWORD` | dummy password | production credential |

এই value-গুলো code-এর মধ্যে hard-code করলে environment বদলানোর সময় code edit করে আবার build করতে হতে পারে। Configuration আলাদা রাখলে একই image বিভিন্ন environment-এ ব্যবহার করা যায়।

Configuration-এর সব value কিন্তু একই ধরনের নয়। Log level বা database hostname sensitive নয়; password বা API token sensitive। এই পার্থক্য থেকেই ConfigMap ও Secret-এর প্রয়োজন।

## 2. ConfigMap: sensitive নয় এমন configuration

**ConfigMap** হলো Kubernetes API resource। এতে password বা token-এর মতো sensitive নয়, এমন configuration key-value আকারে রাখা যায়। যেমন:

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: bytebistro
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  DATABASE_HOST: "postgres.bytebistro.svc.cluster.local"
  app.yaml: |
    menu:
      currency: BDT
      allow_guest_checkout: false
~~~

এখানে `data`-তে সাধারণ text value রাখা হয়েছে। `app.yaml` একটি file-এর content হিসেবে সংরক্ষিত। ConfigMap-এ password, API token বা private key রাখা উচিত নয়।

ConfigMap manifest-এর field-গুলো হলো:

- **`kind: ConfigMap`**: object-এর ধরন ConfigMap নির্ধারণ করে।
- **`metadata.name` / `metadata.namespace`**: object-এর নাম ও Namespace নির্ধারণ করে।
- **`data`**: key-value map; প্রতিটি key configuration value-এর নাম, আর তার পরের text হলো value।
- **`|`**: YAML block-scalar চিহ্ন। এর পরে একাধিক line থাকলে সেগুলো newline-সহ একটি text value হিসেবে রাখা হয়.

ConfigMap-এর value Pod-এ দুইভাবে পৌঁছাতে পারে:

1. Environment variable হিসেবে।
2. Container-এর filesystem-এ file হিসেবে mount করে।

~~~mermaid
flowchart LR
  CM["ConfigMap"] --> ENV["Environment variables"]
  CM --> FILE["Mounted configuration files"]
  ENV --> APP["Backend process"]
  FILE --> APP
~~~

Environment variable application process শুরু হওয়ার সময় তার environment-এর অংশ হয়। Mounted file application filesystem-এ পাওয়া যায়, তাই application চাইলে file আবার পড়ে configuration reload করতে পারে।

## 3. Secret: sensitive configuration

Password, API token এবং private key-এর মতো sensitive data রাখার জন্য Kubernetes **Secret** resource দেয়।

~~~yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-credentials
  namespace: bytebistro
type: Opaque
stringData:
  DATABASE_USER: "bytebistro_app"
  DATABASE_PASSWORD: "local-lab-only"
~~~

এখানে `stringData` ব্যবহার করেছি, যাতে manifest-এ plain text value লেখা যায়। API Server এটি Secret-এর `data` representation-এ convert করে। Secret-এর `data` field-এ value Base64 encoded আকারে দেখা যায়।

`type: Opaque` সাধারণ key-value Secret বোঝায়। এর field-গুলো মনে রাখো:

- **`stringData`**: manifest-এ plain text value লেখার সুবিধার field। Kubernetes এটিকে Secret-এর `data` field-এ রূপান্তর করে।
- **`data`**: সরাসরি value দিলে সেটি Base64 encoded string হতে হয়।
- **Security note**: এই field-গুলো Secret তৈরি ও উপস্থাপনের পদ্ধতি; এগুলো নিজেরা encryption বা access control তৈরি করে না.

কিন্তু **Base64 encryption নয়**। এটি reversible encoding; যার কাছে encoded value আছে, সে সহজেই original value বের করতে পারে। তাই Base64 দেখে Secret নিরাপদ মনে করা যাবে না।

Secret Kubernetes-এর একটি resource, কিন্তু এটি পূর্ণাঙ্গ secret-management system নয়। Secret তৈরি করলেই data স্বয়ংক্রিয়ভাবে encrypted হয় না। কে Secret পড়তে পারবে, সেটিও নিজে থেকে সীমিত হয়ে যায় না।

### Production-এ Secret নিরাপদ রাখতে কী দরকার?

- **Encryption at rest:** Cluster administrator-কে etcd-তে Secret data encryption configure করতে হবে। এটি configure না থাকলে etcd-তে Secret data unencrypted অবস্থায় সংরক্ষিত থাকতে পারে।
- **RBAC:** কোন user বা API Secret সরাসরি read করতে পারবে, সেই permission least privilege দিয়ে সীমিত করতে হবে। Pod specification-এ Secret reference করে environment variable বা volume হিসেবে inject করতে application-এর ServiceAccount-কে Secret read permission দেওয়ার প্রয়োজন হয় না; kubelet Secret সরবরাহ করে। তবে একটি গুরুত্বপূর্ণ security boundary আছে: কোনো user যদি Namespace-এ Pod বা Deployment তৈরি করার permission পায়, সে নিজের Pod specification-এ সেই Namespace-এর Secret reference করে তার value workload-এর ভিতর থেকে পড়তে পারে। তাই Secret read permission-এর পাশাপাশি workload create/update করার permission-ও কেবল trusted user বা automation-কে দিতে হবে।
- **Safe handling:** Application log, terminal output বা error message-এ Secret value print করা যাবে না।
- **Rotation:** Password বা token পরিবর্তন হলে application কীভাবে নতুন value নেবে, তার পরিকল্পনা থাকতে হবে।
- **External secret manager:** Production-এর প্রয়োজন অনুযায়ী cloud secret manager বা অন্য external secret-management system ব্যবহার করা যেতে পারে।

Secret-এর value Git repository-তে commit কোরো না। Manifest-এ `stringData` লিখলেও সেটি plain text, তাই version control-এ রাখলে credential ফাঁস হতে পারে।

## 4. Pod-এ configuration পৌঁছায় কীভাবে?

ConfigMap বা Secret তৈরি করলেই চলমান application নতুন configuration পেয়ে যায় না। Pod specification-এ এগুলো reference করলে kubelet container তৈরি করার সময় নির্দিষ্ট value environment variable অথবা mounted file হিসেবে সরবরাহ করে।

### Environment variable হিসেবে

~~~yaml
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: backend-config
        key: LOG_LEVEL
  - name: DATABASE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: backend-credentials
        key: DATABASE_PASSWORD
~~~

এখানে `LOG_LEVEL` ConfigMap থেকে এবং `DATABASE_PASSWORD` Secret থেকে নেওয়া হচ্ছে। Resource দুটো Pod-এর একই Namespace-এ থাকতে হবে। অন্য Namespace-এর ConfigMap বা Secret-কে এই reference দিয়ে ব্যবহার করা যায় না।

এই YAML অংশটি container-এর `env` list-এর ভেতরে থাকে। field-গুলোর অর্থ:

- **`name`**: application যে environment variable name পড়বে।
- **`valueFrom`**: value manifest-এ সরাসরি না লিখে কোথা থেকে নিতে হবে তা নির্ধারণ করে।
- **`configMapKeyRef` / `secretKeyRef`**: যথাক্রমে ConfigMap বা Secret থেকে value নিতে বলে।
- **`name`**: ConfigMap/Secret object-এর নাম।
- **`key`**: ওই object-এর ভেতরের নির্দিষ্ট entry-এর নাম.

### File হিসেবে mount করা

~~~yaml
spec:
  containers:
    - name: backend
      image: traefik/whoami:v1.11.0
      volumeMounts:
        - name: app-config
          mountPath: /etc/bytebistro
          readOnly: true
  volumes:
    - name: app-config
      configMap:
        name: backend-config
~~~

এখানে ConfigMap-এর প্রতিটি key সাধারণত mount directory-তে একটি file হিসেবে পাওয়া যায়। যেমন `LOG_LEVEL` key থাকলে `/etc/bytebistro/LOG_LEVEL` file পাওয়া যাবে। File mount করার জন্য Pod-এ volume declare করতে হয় এবং container-এ `volumeMounts` দিয়ে সেটি attach করতে হয়।

Secret-ও volume হিসেবে mount করা যায়। এতে credential environment variable-এর বদলে file হিসেবে application-কে দেওয়া সম্ভব।

## 5. Configuration update করলে কী হয়?

এখানে একটি গুরুত্বপূর্ণ পার্থক্য আছে। ConfigMap বা Secret update করলেও চলমান process-এর environment variable বদলায় না। Container start হওয়ার সময় process তার environment variable পায়; পরে ConfigMap update হলে সেই value নিজে থেকে পরিবর্তিত হয় না।

Volume হিসেবে mount করা ConfigMap বা Secret-এর file kubelet কিছু সময় পর update করতে পারে। তবে নতুন value ব্যবহার করতে application-কে file আবার read করতে জানতে হবে। Application যদি একবার startup-এ file পড়ে value memory-তে রেখে দেয়, তাহলে file update হলেও application-এর ব্যবহৃত value বদলাবে না।

আর `subPath` দিয়ে ConfigMap বা Secret file mount করলে running container-এ projected file automatic update হয় না।

| Delivery method | ConfigMap/Secret update হলে কী হয় |
|---|---|
| Environment variable | চলমান process-এর env বদলায় না; Pod recreate/restart দরকার |
| Volume mount | Kubelet eventually file update করতে পারে; application-কে file reread করতে হবে |
| Volume mount with `subPath` | Running container-এ automatic projected update হয় না |

Configuration update-এর পর application নতুন value reload করতে পারবে কি না, তা application-এর design-এর ওপর নির্ভর করে। Kubernetes configuration সরবরাহ করে, কিন্তু application-এর internal state নিজে থেকে reload করে না।

## 6. ByteBistro-র সিদ্ধান্ত

ByteBistro-র Backend-এর জন্য আমরা এভাবে সিদ্ধান্ত নেব:

- Non-sensitive setting যেমন log level ও database hostname: ConfigMap।
- Password ও token: Secret।
- Environment-specific configuration: Deployment Pod template-এ reference।
- Secret access: least-privilege RBAC।
- Production secret lifecycle: encryption at rest, rotation এবং প্রয়োজন অনুযায়ী external secret manager।

## 7. Lab: ConfigMap ও Secret ব্যবহার

[Lab 05: Application configuration inject করো](labs/05-configmap-secret.md)

Lab-এ একটি Deployment-এ ConfigMap environment variable, ConfigMap file এবং dummy Secret environment variable ব্যবহার করবে। তারপর ConfigMap update করে environment variable ও mounted file-এর আচরণ তুলনা করবে।

## Checkpoint

1. ConfigMap ও Secret-এর উদ্দেশ্য কী?
2. Base64 encoding কেন encryption নয়?
3. ConfigMap environment variable update করলে চলমান process কেন value বদলায় না?
4. Volume-mounted ConfigMap file update হলেও application কেন নিজে থেকে নতুন configuration নাও নিতে পারে?
5. ConfigMap ও Secret একই Namespace-এ রাখতে হয় কেন?
6. Secret নিরাপদ রাখতে RBAC ও etcd encryption কেন গুরুত্বপূর্ণ?

## Next Chapter

[Chapter 06: Storage ও Persistent Data](../06-storage/README.md)

এবার application restart বা Pod replace হলেও data কীভাবে টিকিয়ে রাখা যায়, তা শিখব।

## Further Reading

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Distribute Credentials Securely](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/)
