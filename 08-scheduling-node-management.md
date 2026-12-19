# Scheduling and Node Management

## Scheduler

When a Pod has no assigned node, the scheduler filters out unsuitable nodes (resource requests, selectors, taints and other constraints), then scores eligible nodes and binds the Pod to one. Kubelet starts its containers.

`kubectl get nodes` shows node readiness; `kubectl describe node <name>` shows capacity, allocatable resources, conditions and taints. A Pending Pod may need capacity or a less restrictive scheduling rule.

## Placement controls

| Mechanism | Purpose |
|---|---|
| nodeSelector | Requires a node's labels to match |
| Node affinity | Required or preferred node placement |
| Pod affinity | Place Pods near other matching Pods |
| Pod anti-affinity | Spread Pods away from matching Pods |
| Taints/tolerations | Repel Pods that do not tolerate a taint; toleration is permission, not a selection guarantee |
| Topology spread constraints | Distribute Pods across failure domains such as zones or hostnames |
| PriorityClass | Influences scheduling priority; high priority Pods may preempt lower priority Pods |

```yaml
nodeSelector:
  kubernetes.io/os: linux
```

Example Pod scheduling fragment—place it in Pod spec (or Deployment pod template spec). Node affinity offers more expressive selectors than nodeSelector. Use required constraints only when genuinely necessary; an overly restrictive policy leaves Pods Pending.

Taints: NoSchedule prevents new non-tolerating Pods, PreferNoSchedule is a preference, and NoExecute can also evict non-tolerating running Pods.

## PodDisruptionBudget (PDB)

A PDB describes an availability requirement for voluntary evictions (such as drain). It does not protect against all unplanned node failures and does not limit a Deployment controller's rolling update strategy. Choose a PDB that allows safe maintenance given the replica count.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: web
```

## Other workload types

- DaemonSet: ensures eligible nodes each run a Pod (e.g. logging agent).
- Job: runs Pods until a completion goal is met.
- CronJob: creates Jobs on a schedule; configure concurrency policy and idempotent tasks.
- Static Pod: kubelet manages it from local node configuration, rather than an API workload controller.

## Maintenance and eviction

Cordon makes a node unschedulable for ordinary new Pods. Drain evicts eligible workloads for maintenance and respects eviction policies. Uncordon permits scheduling again. Do not drain a production node without checking workload redundancy, PDBs and storage; some Pods (DaemonSets, static Pods, local data) need special consideration.

Practice *only* using a disposable multi-node lab, with no important data:

```bash
kubectl get nodes
kubectl cordon <worker-node>
kubectl drain <worker-node> --ignore-daemonsets
kubectl uncordon <worker-node>
```

Do not use force or delete-emptydir-data flags simply to bypass safety errors. Investigate why the operation has stopped. Node-pressure evictions happen when nodes run short of resources; controllers can create replacement Pods if appropriate capacity exists.

[Scheduling, preemption and eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/) · [Workloads](https://kubernetes.io/docs/concepts/workloads/)
