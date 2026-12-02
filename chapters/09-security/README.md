# Chapter 09: Kubernetes-এ কে কী করতে পারবে?

[← Tutorial home](../../README.md) · [← Chapter 08: Health Probes](../08-health-probes/README.md)

ByteBistro-র Engineering Team বড় হয়েছে। Developer, QA, release automation এবং support team সবাই Kubernetes cluster ব্যবহার করে। কিন্তু সবার হাতে cluster administrator-এর permission দেওয়া নিরাপদ নয়। একজন developer যেন নিজের namespace-এর Deployment দেখতে পারে, কিন্তু production Secret পড়তে না পারে।

এই chapter-এ Authentication, Authorization, RBAC এবং Pod-এর workload identity কীভাবে কাজ করে, তা শিখব।

## 1. Kubernetes API access-এর পথ

```mermaid
flowchart LR
  U["User / automation"] --> AUTH["Authentication"]
  AUTH --> AUTHZ["Authorization"]
  AUTHZ --> AD["Admission control"]
  AD --> API["API Server persists request"]
```

- **Authentication:** request-টি কে পাঠিয়েছে?
- **Authorization:** পরিচয় যাচাই হওয়ার পর, এই identity কি নির্দিষ্ট কাজটি করতে পারবে?
- **Admission:** request-টি cluster-এর policy ও validation rule মেনে চলছে কি?

এগুলো একেকটি আলাদা ধাপ। RBAC authorization-এর একটি mechanism; এটি login বা authentication system নয়।

Kubernetes-এ human User সাধারণত আলাদা Kubernetes resource হিসেবে তৈরি হয় না। API Server client certificate, OIDC (OpenID Connect, identity provider-এর মাধ্যমে user identity যাচাইয়ের standard) বা configured authenticator-এর মতো mechanism থেকে identity পায়। তাই RoleBinding-এ `qa-engineer` লিখলেই নতুন login user তৈরি হয় না; authentication system যে identity name দেয়, সেটির সঙ্গে মিলতে হবে।

## 2. RBAC: Role-Based Access Control

RBAC বোঝার জন্য চারটি resource-এর ভূমিকা জানা দরকার:

- **Role:** একটি namespace-এর মধ্যে permission rule।
- **ClusterRole:** reusable permission rule; এতে namespaced resource (যেমন Pod) অথবা cluster-scoped resource (যেমন Node)-এর rule থাকতে পারে।
- **RoleBinding:** namespace-এর Role বা ClusterRole নির্দিষ্ট subject-কে bind করে।
- **ClusterRoleBinding:** ClusterRole-কে cluster-wide subject-এর সঙ্গে bind করে।

একটি গুরুত্বপূর্ণ পার্থক্য মনে রাখো: RoleBinding-এর মাধ্যমে ClusterRole bind করলেও permission শুধু RoleBinding-এর Namespace-এ কার্যকর হয়, যদি resource-টি namespaced হয়। ClusterRoleBinding ব্যবহার করলে ClusterRole-এর permission cluster-wide scope-এ কার্যকর হয়। ClusterRole reusable permission set; binding-এর ধরন permission-এর scope নির্ধারণ করে।

Kubernetes RBAC সাধারণত additive; explicit deny rule নেই। একাধিক RoleBinding থেকে permission যোগ হতে পারে। কোনো permission grant না থাকলে সেই permission পাওয়া যায় না।

## 3. Namespace-scoped developer access

ধরো QA engineer `bytebistro-dev` namespace-এ Deployment ও Pod দেখতে পারবে, কিন্তু Secret read করতে পারবে না।

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bytebistro-dev
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: workload-reader
  namespace: bytebistro-dev
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods", "services"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: qa-workload-reader
  namespace: bytebistro-dev
subjects:
  - kind: User
    name: qa-engineer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: workload-reader
  apiGroup: rbac.authorization.k8s.io
```

RBAC manifest-এর প্রধান অংশগুলো আলাদা করে দেখি:

- **`rules`**: rule-এর list; প্রতিটি rule বলে নির্দিষ্ট API group-এর কোন resource-এ কী action চলবে।
- **`apiGroups`**: resource কোন API group-এর।
- **`resources`**: কোন resource type-এ permission দেওয়া হচ্ছে।
- **`verbs`**: অনুমোদিত action-এর list, যেমন `get`, `list`, `watch`।
- **`subjects`**: যাদের permission দেওয়া হবে তাদের identity, যেমন User, Group বা ServiceAccount।
- **`roleRef`**: কোন Role বা ClusterRole-এর permission bind হবে।
- **`metadata.namespace`**: Role ও RoleBinding-এর Namespace/scope নির্ধারণ করে।
- **Indentation**: `rules`, `subjects` ও `roleRef` কোন object-এর child তা YAML indentation থেকে বোঝা যায়।

RoleBinding-এ User-এর নামটি authentication system যে identity দেয়, তার সঙ্গে match করতে হবে। YAML-এ arbitrary name লিখলেই সেই user তৈরি হয় না।

RBAC rule পড়ার সময় `apiGroups` বলে resource কোন API group-এর, `resources` বলে কোন resource-এ permission দেওয়া হচ্ছে এবং `verbs` বলে কী কী action করা যাবে। যেমন Deployment-এর API group `apps`, কিন্তু Pod core API group-এ থাকে বলে `apiGroups: [""]` ব্যবহার হয়। `get`, `list`, `watch` read-oriented action; `create`, `update`, `patch`, `delete` পরিবর্তনকারী action।

## 4. ServiceAccount: Pod-এর পরিচয়

User human বা external identity provider-এর identity হতে পারে। Pod-এর ভেতরে চলা application Kubernetes API-তে request পাঠাতে চাইলে সাধারণত **ServiceAccount** identity ব্যবহার করে।

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-reader
  namespace: bytebistro-dev
automountServiceAccountToken: false
```

Pod spec-এ `serviceAccountName: order-reader` দিলে Pod ওই identity ব্যবহার করতে পারে। কোনো ServiceAccount specify না করলে Namespace-এর `default` ServiceAccount ব্যবহার হয়।

Application-এর Kubernetes API access প্রয়োজন না হলে ServiceAccount token auto-mount বন্ধ রাখা ভালো। API access প্রয়োজন হলে শুধু প্রয়োজনীয় permission দিয়ে Role/RoleBinding তৈরি করো। Modern Kubernetes-এ ServiceAccount token সাধারণত short-lived projected token; পুরোনো long-lived Secret token pattern অকারণে ব্যবহার কোরো না। Token mount বন্ধ থাকলে RBAC permission থাকলেও Pod নিজে token ছাড়া API request authenticate করতে পারবে না।

## 5. Least privilege ও security boundary

- Application Pod-কে cluster-admin দেবে না।
- Namespace অনুযায়ী permission সীমিত করো।
- Secret access আলাদা permission হিসেবে বিবেচনা করো। তবে শুধু `get secrets` permission না দিলেই Secret পুরোপুরি সুরক্ষিত হয় না: কোনো user যদি Pod create করতে বা Deployment update করতে পারে, সে একই Namespace-এর Secret Pod-এ mount করে data পড়ার চেষ্টা করতে পারে। আবার Secret-সহ চলা Pod-এ `exec` permission থাকলেও data প্রকাশ পেতে পারে। তাই workload create/update ও Pod exec permission-ও carefully সীমিত করো।
- প্রয়োজন নেই এমন ServiceAccount token mount কোরো না।
- Container security context-এ non-root user, read-only filesystem, dropped capabilities বিবেচনা করো।
- NetworkPolicy দিয়ে workload-to-workload traffic সীমিত করো।
- Image provenance, vulnerability scanning ও patching আলাদা supply-chain কাজ।

RBAC নির্ধারণ করে কে Kubernetes API-তে কোন কাজ করতে পারবে। Pod-to-Pod network traffic নিয়ন্ত্রণ করা RBAC-এর কাজ নয়; সেটি NetworkPolicy-এর কাজ।

## 6. Lab 09: Namespace-scoped RBAC

[Lab 09: Role, RoleBinding ও ServiceAccount](labs/09-rbac.md)

Lab-এ QA user-এর জন্য read-only Role/RoleBinding তৈরি করবে, `kubectl auth can-i` দিয়ে permission পরীক্ষা করবে এবং একটি ServiceAccount-কে শুধু Pod list permission দেবে।

## Checkpoint

1. Authentication ও Authorization-এর পার্থক্য কী?
2. Role এবং ClusterRole-এর scope কীভাবে আলাদা?
3. RoleBinding-এ ClusterRole reference করলে permission কি cluster-wide হয়?
4. ServiceAccount কেন Pod-এর workload identity?
5. Least privilege কীভাবে blast radius কমায়?
6. RBAC ও NetworkPolicy কি একই সমস্যা সমাধান করে?

## Next Chapter

[Chapter 10: Kubernetes Control Plane ও Reconciliation](../10-control-plane/README.md)

এবার API Server-এ Deployment apply করলে cluster-এর ভেতরে কী ঘটে, তা অনুসরণ করব।

## Further Reading

- [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Authorization Overview](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
