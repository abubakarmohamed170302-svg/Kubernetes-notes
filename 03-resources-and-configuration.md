# Resources and Configuration

## Requests, limits and QoS

A CPU request reserves scheduling capacity; memory requests help the scheduler decide where a Pod fits. Limits cap allowed usage. CPU limit pressure typically causes throttling; exceeding a memory limit can lead to an OOM kill.

```yaml
resources:
  requests:
    cpu: 100m
    memory: 64Mi
  limits:
    cpu: 250m
    memory: 128Mi
```

100m CPU means 0.1 core; Mi is a binary mebibyte. Size values from monitoring, not arbitrary production estimates.

QoS (Quality of Service) classifications are Guaranteed (all applicable containers have equal specified CPU/memory requests and limits), Burstable (some resources specified, not Guaranteed), and BestEffort (no CPU/memory requests or limits). QoS influences eviction decisions along with other factors.

LimitRange applies per-object constraints/defaults within a namespace. ResourceQuota caps aggregate namespace consumption. They do not create extra node capacity.

## Labels, selectors and annotations

Labels are identifying key/value metadata used by selectors, including Services and workload controllers. Annotations store descriptive metadata not intended as a selector.

```yaml
metadata:
  labels:
    app: web
    environment: dev
  annotations:
    description: "Example web workload"
```

```bash
kubectl get pods -l app=web
kubectl get pods --show-labels
kubectl get pods -l 'environment in (dev,staging)'
```

## ConfigMaps

ConfigMaps hold non-sensitive settings. Consume them through environment variables or mounted files. Environment variable values are read on container startup; mounted values can update eventually, except for mounts using subPath. The app may still need to reload configuration.

```bash
kubectl create configmap app-config --from-literal=APP_MODE=dev
kubectl describe configmap app-config
```

## Secrets

Secrets are intended for sensitive values. Base64 encoding is not encryption. Avoid printing secret values, committing actual credentials or including them in screenshots. Restrict API read access and enable encryption at rest for etcd where appropriate. Use a trusted secret manager and short-lived credentials when available.

Use `valueFrom.secretKeyRef` or a Secret volume to pass a secret to a workload. A Pod that mounts a secret should only receive the keys it needs.

For a local disposable practice secret:

```bash
read -rs -p "Lab-only password: " DEMO_PASSWORD
echo
kubectl create secret generic demo-secret --from-literal=password="$DEMO_PASSWORD"
unset DEMO_PASSWORD
```

This command is for a toy value only; command arguments can be visible to other processes. In production use a secret-management workflow rather than passing credentials on a CLI.

## External Secrets and Sealed Secrets

External Secrets Operator (ESO) reads secrets from a configured external secret provider into Kubernetes Secrets. Access permissions and refresh settings matter. Sealed Secrets uses a controller to decrypt encrypted manifests for a target namespace/name scope; encrypted manifests can be stored in version control if the keys and scope are managed safely. Neither is built into Kubernetes—install the appropriate controller and CRDs.

| Tool | Source of truth |
|---|---|
| ConfigMap | Non-sensitive desired configuration |
| Kubernetes Secret | Cluster secret object |
| ESO | External secret manager |
| Sealed Secrets | Encrypted Git-stored secret material |

## Practice

Create a ConfigMap, use it as a file in the lab deployment, then change it and observe when the change becomes visible. Do not commit your actual secrets.

[Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
