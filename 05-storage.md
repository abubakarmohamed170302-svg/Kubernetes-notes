# Kubernetes Storage

## Why persistent storage matters

A container filesystem and many Pod volumes disappear with the Pod. Databases and uploads typically need persistent storage with appropriate backup and recovery strategies.

| Concept | Meaning |
|---|---|
| Volume | Storage mounted into a Pod |
| PersistentVolume (PV) | Cluster-scoped provisioned storage resource |
| PersistentVolumeClaim (PVC) | Namespaced request for storage |
| StorageClass | Describes how a provisioner creates storage |
| CSI | Standard interface for storage drivers |

```text
Pod -> PVC -> PV -> Storage backend
                ^ 
          StorageClass/CSI provisioner (dynamic provisioning)
```

With dynamic provisioning, a compatible StorageClass and driver create a PV when a claim is made. With static provisioning, the administrator creates PVs first. Some classes wait for the first consuming Pod to choose a storage topology.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
```

This relies on a default compatible StorageClass. Check `kubectl get storageclass`. ReadWriteOnce refers to mounting read-write from one node (not necessarily one Pod). ReadWriteMany allows multiple nodes with a compatible backend.

## StatefulSets

Deployments suit interchangeable stateless Pods. StatefulSets offer stable names/identities and can create separate storage claims per replica. They do not automatically implement database replication, backups or failover logic.

A headless Service commonly provides stable Pod DNS for a StatefulSet. Deleting a StatefulSet does not necessarily delete existing PVCs—review the retention and reclaim policy before cleanup.

## Ephemeral volumes and reclaim policy

An emptyDir lasts for the Pod lifecycle (survives individual container restarts but not Pod deletion). A CSI ephemeral volume or generic ephemeral volume provides temporary storage backed by appropriate drivers. A PV reclaim policy (Retain or Delete) governs what happens after a claim is released.

## Debugging storage

```bash
kubectl get pvc,pv
kubectl get sc
kubectl describe pvc data
kubectl describe pod <pod>
```

Pending PVC: check available provisioner, StorageClass, requested access mode, capacity, zone and whether first consumer binding is expected.

[Storage concepts](https://kubernetes.io/docs/concepts/storage/)
