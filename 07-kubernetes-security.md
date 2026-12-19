# Kubernetes Security

## Kubernetes API request flow

```text
Client -> Authentication -> Authorisation -> Admission -> API object
          Who are you?      Are you allowed?  Is it permitted by policy?
```

Authentication validates identity (such as an OIDC identity, certificate or service-account token). Authorisation checks access; RBAC is the common approach. Admission controllers validate or mutate eligible requests after authorisation. Requests can still fail schema validation or other checks.

## RBAC

Role grants verbs on namespaced resource types. ClusterRole defines cluster-wide or reusable permissions. RoleBinding grants access in a namespace; ClusterRoleBinding grants it across the cluster.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: learning
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Bind this to a user, group or service account as appropriate. A permission to list all secrets can expose their data; avoid wildcard permissions, unnecessary cluster-admin and long-lived tokens.

```bash
kubectl auth can-i list pods -n learning
kubectl auth can-i delete deployments -n learning
```

## Service accounts

A ServiceAccount is a workload identity. Pods use it to authenticate to the API or, with cloud-specific integrations such as EKS Pod Identity or IRSA, obtain permissions for cloud operations. Separate service accounts keep permissions limited to each application. Avoid automatically mounting an API token if the app doesn't need one.

## Pod Security Standards

Pod Security Standards define Privileged, Baseline and Restricted profiles. Pod Security Admission can enforce, audit or warn according to namespace policy labels. Restricted policies typically require non-root execution, limited capabilities, and seccomp. Apply stricter profiles gradually and test the manifests.

Examples of workload hardening:
- Use a non-root image/process.
- Drop unnecessary Linux capabilities.
- Set `allowPrivilegeEscalation: false`.
- Avoid hostPath, host networking and privileged containers unless reviewed.
- Set a read-only root filesystem when the app supports it.
- Use trusted images and scan for vulnerabilities.

## Network isolation and policy

Use NetworkPolicy with a supporting CNI. A namespace is not itself a security boundary. Zero trust means verify access and allow only required traffic; combine network controls, application identity and encryption.

## Admission, policy engines and encrypted Secrets

Admission plugins and controllers can deny noncompliant manifests (for example, missing resource limits). OPA Gatekeeper and Kyverno are additional policy engines. Kubernetes Secrets need restricted access and encryption at rest configured for the control plane's data store. Base64 is not encryption. Use external secrets systems where suitable and rotate/disable access after a leak.

## Defence in depth

1. Secure cloud IAM and the Kubernetes API endpoint.
2. Apply RBAC with least privilege and strong identities.
3. Set namespace and Pod security policies.
4. Isolate network flows.
5. Scan and pin images and secure delivery pipelines.
6. Protect secret values, backups and logs.
7. Monitor and patch cluster, nodes and applications.

[Security concepts](https://kubernetes.io/docs/concepts/security/) · [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
