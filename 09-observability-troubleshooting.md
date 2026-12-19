# Kubernetes Observability and Troubleshooting

## Monitoring versus observability

Monitoring tracks known signals and sends alerts. Observability helps understand unfamiliar failures by correlating metrics, logs and traces. Examples: CPU usage, HTTP error logs and a trace following one request across services.

Metrics Server supplies resource metrics for kubectl top and resource-based Horizontal Pod Autoscaling. It is not a long-term monitoring database. Prometheus/Grafana and other systems can provide time-series monitoring; log collectors ship stdout/stderr to a central store. A DaemonSet is a common way to run node-local log collectors.

## Debugging workflow

```bash
kubectl config current-context
kubectl get pods -n learning -o wide
kubectl describe pod <pod> -n learning
kubectl logs <pod> -n learning --all-containers=true
kubectl logs <pod> -n learning -c <container> --previous
kubectl get events -n learning --sort-by=.metadata.creationTimestamp
kubectl get deployment,rs,svc,endpointslice -n learning
```

Avoid displaying secrets in logs/screenshots. If the container has a shell, use `kubectl exec -it <pod> -- sh`. Distroless images may not have a shell; ephemeral debug containers can be useful where permitted.

| Symptom | What to inspect |
|---|---|
| Pending | Scheduling events, requests, taints, PVC binding |
| ImagePullBackOff | Image tag/repository, registry credentials, network |
| CrashLoopBackOff | Previous logs, exit code, command and probes |
| OOMKilled | Memory limits and actual application usage |
| Ready=false | Readiness probe and application dependencies |
| Service fails | Selector, ready EndpointSlices, protocol, targetPort, NetworkPolicy |
| Ingress fails | DNS, TLS, ingress class/controller and Service health |

Metrics Server installation is required for `kubectl top pods`; if unavailable, inspect events, metrics from your existing system or container/node logs. Configure HPA only after metrics are present and resource requests set.

## Events

Events provide useful recent observations about scheduling, image pulling, eviction and other activity. They are not a durable audit-log archive. Start troubleshooting with events and resource descriptions before changing things.

## Extending Kubernetes

Custom Resource Definitions (CRDs) add new API object types. An operator/controller reconciles custom resources. Kubernetes is extensible through controllers, admission webhooks, CNI and CSI interfaces and other integrations. Adding a CRD alone does not implement the behaviour.

## Interview approach

Explain what you observed, which command you ran, your hypothesis, the smallest safe fix, and how you verified recovery. Do not say "I restart everything" as your first step.

[Debug applications](https://kubernetes.io/docs/tasks/debug/debug-application/) · [Extend Kubernetes](https://kubernetes.io/docs/concepts/extend-kubernetes/)
