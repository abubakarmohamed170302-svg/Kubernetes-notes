# Kubernetes Quick Revision and Interview Questions

## Vocabulary

| Term | Short explanation |
|---|---|
| Cluster | Control plane and worker nodes |
| Node | Machine that runs Pods |
| Pod | Smallest deployable compute unit |
| Deployment | Reconciles replicas of a stateless application and manages rollouts |
| ReplicaSet | Maintains a desired number of matching Pods |
| Service | Stable network endpoint for changing backends |
| Ingress | HTTP/S routing rules implemented by an ingress controller |
| ConfigMap | Non-sensitive configuration |
| Secret | Sensitive configuration object; protect access and storage |
| PVC | Request for persistent storage |
| StatefulSet | Stable identity/storage for stateful Pods |
| DaemonSet | Pod per eligible node |
| Job / CronJob | Run-to-completion workload / scheduled Jobs |
| HPA | Adjusts replicas based on configured metrics |
| RBAC | Identity and permission-based authorisation |

## Commands

```bash
kubectl config get-contexts
kubectl config current-context
kubectl get nodes
kubectl get namespaces
kubectl get pods -A
kubectl apply -f manifest.yaml
kubectl get deployments,rs,pods,svc
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl exec -it <pod> -- sh
kubectl scale deployment web --replicas=3
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl port-forward svc/web 8080:80
kubectl get endpointslices
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl auth can-i get pods
kubectl get pv,pvc,storageclass
kubectl delete -f manifest.yaml
```

Check the context before changing or deleting anything.

## Interview Questions

1. **What does Kubernetes solve?** It schedules and reconciles containerised workloads, manages service discovery and workload lifecycle, and supports scaling and updates.
2. **What is the difference between a Pod and Deployment?** A Pod is the actual compute unit, whereas a Deployment manages a set of Pods and their updates.
3. **How do Services find Pods?** Usually by matching labels. EndpointSlices record the corresponding backend addresses.
4. **Readiness vs liveness?** Readiness controls eligibility for normal traffic; repeated liveness failures cause container restart.
5. **Why is a Pod Pending?** It might not fit the cluster's requests, scheduling constraints or storage requirements. Inspect its events.
6. **How do you investigate a CrashLoop?** Describe the Pod, inspect previous logs and exit code, then check configuration, dependencies, resource limits and probes.
7. **What is a StatefulSet?** A workload controller with stable Pod identities and support for persistent claims, suitable for applications that need those properties.
8. **What is RBAC?** Roles specify actions, bindings assign them to identities.
9. **How do you secure secrets?** Use least-privilege access, encryption at rest, appropriate external secret management, rotation and never commit plain text.
10. **What is a CNI?** A network plugin interface used to configure Pod connectivity.
11. **What do taints and tolerations do?** Taints repel Pods; tolerations permit otherwise blocked scheduling without guaranteeing placement.
12. **How does GitOps work?** A reconciler applies declared application configuration from Git and reports or corrects differences.
13. **Why not Kubernetes for every app?** Operational and cost overhead can outweigh benefits for small applications.

## Self-test

Explain a request travelling from DNS to an ingress controller to a Service and finally a Pod. Then explain what happens when the Pod dies, how the Service avoids it, and what a controller does next.

Complete the practical [local lab](./labs/README.md) before moving on to EKS.
