# Pods and Workloads

## Pods

A Pod wraps one or more containers which share a network namespace (IP address and ports) and can share volumes. Most applications use one main container per Pod. Scale by creating more Pods, not by packing thousands of containers into one Pod.

A resource manifest has four basic parts:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  containers:
    - name: nginx
      image: nginx:1.28-alpine
      ports:
        - containerPort: 80
```

Use a manifest (declarative) or kubectl run (imperative). The latter is handy for quick tests; a version-controlled manifest is easier to reproduce.

```bash
kubectl run web --image=nginx:1.28-alpine
kubectl get pods -o wide
kubectl describe pod web
kubectl logs web
kubectl delete pod web
```

## Deployment and ReplicaSet

A Deployment manages stateless application rollout and creates ReplicaSets. A ReplicaSet maintains the number of matching Pods. Usually create a Deployment rather than managing ReplicaSets directly.

```text
Deployment (desired replicas = 3)
            |
         ReplicaSet
        /     |     \
      Pod    Pod    Pod
```

See [the local lab](./labs/02-deployment.yaml) for a complete manifest. The Deployment's selector must match the Pod template's labels. After creation, a Deployment selector is immutable.

```bash
kubectl create deployment web --image=nginx:1.28-alpine --replicas=2
kubectl get deploy,rs,pods
kubectl scale deployment web --replicas=3
kubectl rollout status deployment/web
kubectl delete deployment web
```

## Lifecycle and container patterns

Pod phases include Pending, Running, Succeeded, Failed and Unknown. Status reasons such as CrashLoopBackOff and ImagePullBackOff are not Pod phases; they indicate repeated container crashes or failed image pulls.

| Pattern | Use |
|---|---|
| Init container | Runs to completion before ordinary app containers; useful for prerequisites |
| Sidecar | Supporting container such as a proxy alongside the app |
| Adapter | Transforms the main application's output into a useful standard format |
| Ephemeral container | Temporarily debug an existing Pod with tools not in the app image |

A regular init container must complete before app startup. Kubernetes also supports native sidecars using restartable init containers on supported versions. Check your cluster version for feature support.

## Probes

| Probe | What happens if it fails repeatedly? |
|---|---|
| Startup | Gives a slow app time to start; the container can be restarted on repeated failure |
| Readiness | Marks the Pod unready for normal Service traffic |
| Liveness | Restarts the unhealthy container |

Do not use a liveness probe to check a flaky external dependency; restarting your application usually does not repair an external database outage.

## Rollouts and rollback

RollingUpdate gradually replaces old Pods with new ones while respecting availability settings; Recreate terminates old Pods first (downtime may occur). A rollback changes the Deployment's Pod template to a previous retained revision, not external database data.

```bash
kubectl set image deployment/web nginx=nginx:1.28-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
```

Use explicit versioned images and a real previous revision for rollback practice. A change made imperatively should be reflected in your source manifest or GitOps will reconcile it back.

## Troubleshoot CrashLoopBackOff

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check exit codes, command/arguments, missing configuration, permissions, image architecture, dependency availability and probes. Fix the underlying manifest or image, not just the Pod.

## Revision Questions

1. Why are Deployments preferred to bare Pods? Controllers support lifecycle management and rollout.
2. Can two containers inside one Pod listen on the same port? Not on the same address and port simultaneously, because they share networking.
3. What does readiness do? Controls eligibility for normal traffic, not container restarts.

[Workload documentation](https://kubernetes.io/docs/concepts/workloads/)
