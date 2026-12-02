# Chapter 05: ByteBistro-র Configuration ও Secret

[← Tutorial home](../../README.md) · [← Chapter 04: Networking](../04-kubernetes-networking/README.md)

ByteBistro এখন cluster-এর ভেতরে চলছে এবং User-রা Service দিয়ে application-এ পৌঁছাতে পারছে। এবার নতুন release এল। Development environment-এ Backend database-এর address এক রকম, staging-এ আরেক রকম, production-এ অন্য রকম। প্রতিটি environment-এর জন্য image rebuild করতে চাই না। আবার database password application image বা Git repository-তে রাখাও নিরাপদ নয়।

এই chapter-এ শিখব application image থেকে configuration আলাদা রাখতে Kubernetes কী দেয়।

## 1. Configuration কেন আলাদা?

একই application binary বিভিন্ন environment-এ চলতে পারে, কিন্তু environment অনুযায়ী কিছু value বদলায়:

- Database host ও port
- Feature flag
- Log level
- External API endpoint
- Credential ও token

এই value-গুলো code-এর মধ্যে hard-code করলে environment বদলাতে code rebuild বা edit করতে হয়। Configuration আলাদা রাখলে একই image বিভিন্ন environment-এ deploy করা যায়।

## 2. ConfigMap: sensitive নয় এমন configuration

**ConfigMap** key-value configuration সংরক্ষণের Kubernetes resource। এটি Secret নয়। উদাহরণ:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: bytebistro
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  DATABASE_HOST: "postgres.bytebistro.svc"
  app.yaml: |
    menu:
      currency: BDT
      allow_guest_checkout: false
```

ConfigMap-এর value container-এ environment variable হিসেবে বা file হিসেবে mount করা যায়।

```mermaid
flowchart LR
  CM["ConfigMap"] --> ENV["Environment variables"]
  CM --> FILE["Mounted configuration files"]
  ENV --> APP["Backend process"]
  FILE --> APP
```

Environment variable process start হওয়ার সময় environment-এর অংশ হয়। ConfigMap update করলেই চলমান process-এর environment variable বদলে যায় না। নতুন Pod তৈরি বা restart লাগতে পারে।

Volume হিসেবে mount করা ConfigMap file kubelet-এর মাধ্যমে eventually update হতে পারে। Application-কে file আবার read করতে জানতে হবে। `subPath` দিয়ে mount করলে automatic update হয় না।

## 3. Secret: sensitive configuration

Password, API token বা private key-এর মতো data-এর জন্য Kubernetes **Secret** resource দেয়।

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-credentials
  namespace: bytebistro
type: Opaque
stringData:
  DATABASE_USER: "bytebistro_app"
  DATABASE_PASSWORD: "local-lab-only"
```

Secret manifest-এ `stringData` ব্যবহার করলে plain text input API Server-এ পাঠানোর সময় `data` representation-এ convert হয়। Secret-এর `data` field-এ Base64 encoding দেখা যায়, কিন্তু **Base64 encryption নয়**।

Secret ব্যবহার করলেই data স্বয়ংক্রিয়ভাবে সব জায়গায় encrypted হয়ে যায় না। Production cluster-এ:
- etcd encryption at rest configure করা দরকার।
- RBAC দিয়ে Secret read permission সীমিত করতে হবে।
- Application log বা command output-এ secret print করা যাবে না।
- External secret manager integration বিবেচনা করতে হবে।
- Secret repository-তে commit করা যাবে না।

## 4. Pod-এ configuration পৌঁছায় কীভাবে?

Environment variable:

```yaml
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
```

File mount:

```yaml
volumes:
  - name: app-config
    configMap:
      name: backend-config
containers:
  - name: backend
    volumeMounts:
      - name: app-config
        mountPath: /etc/bytebistro
        readOnly: true
```

একটি Pod template-এর মধ্যে ConfigMap ও Secret reference করা হয়। Resource-গুলো Pod-এর একই namespace-এ থাকতে হবে।

## 5. Update semantics বুঝে নাও

| Delivery method | Resource update হলে কী হয় |
|---|---|
| Environment variable | চলমান process-এর env বদলায় না; Pod recreate/restart দরকার |
| ConfigMap/Secret volume | kubelet eventually file update করে; app-কে reread করতে হবে |
| Volume with `subPath` | running container-এ automatic projected update হয় না |

Configuration change-এর পরে application reload করতে পারবে কি না, সেটি application design-এর বিষয়। Kubernetes শুধু configuration সরবরাহ করে।

## 6. ByteBistro-র সিদ্ধান্ত

- Non-sensitive setting: ConfigMap।
- Credential: Secret।
- Environment-specific configuration: Deployment template-এ reference।
- Secret access: least privilege RBAC।
- Production secret lifecycle: external secret management ও rotation plan।

## Lab 05: ConfigMap ও Secret ব্যবহার

[Lab 05: Application configuration inject করো](labs/05-configmap-secret.md)

Lab-এ একটি Deployment-এ ConfigMap environment variable, ConfigMap file এবং Secret environment variable ব্যবহার করবে। তারপর ConfigMap update করে environment variable ও mounted file-এর আচরণ তুলনা করবে।

## Checkpoint

1. ConfigMap ও Secret-এর উদ্দেশ্য কী?
2. Base64 encoding কেন encryption নয়?
3. ConfigMap environment variable update করলে চলমান process কেন value বদলায় না?
4. Volume-mounted ConfigMap file update হলে application কেন নিজে থেকে নতুন configuration নাও নিতে পারে?
5. Secret নিরাপদ রাখতে RBAC ও etcd encryption কেন গুরুত্বপূর্ণ?

## Next Chapter

[Chapter 06: Storage ও Persistent Data](../06-storage/README.md)

এবার application restart বা Pod replace হলেও data কীভাবে টিকিয়ে রাখা যায়, তা শিখব।

## Further Reading

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Distribute Credentials Securely](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/)
