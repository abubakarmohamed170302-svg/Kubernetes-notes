# Services and Networking

## Why Services exist

Pod IP addresses and Pods change. An application needs a stable destination. A Service provides a stable address or DNS name for a group of backends, usually selected by Pod labels.

```text
Client -> Service web:80 -> Ready Pods on targetPort 8080
                            ├─ Pod A
                            └─ Pod B
```

| Service type | Purpose |
|---|---|
| ClusterIP | Internal stable address (default) |
| NodePort | Exposes a port on nodes, useful for a controlled lab |
| LoadBalancer | Requests an external load balancer from a supported implementation |
| ExternalName | DNS CNAME mapping to an external name |

A headless Service (`clusterIP: None`) publishes backend addresses instead of a single virtual IP and is useful for stable discovery of StatefulSet members. An ExternalName service does not proxy traffic; hostname mismatch may matter for HTTP and TLS.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

```bash
kubectl get svc
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl port-forward svc/web 8080:80
# In another terminal: curl http://localhost:8080
```

Port-forward is a temporary developer tunnel. It is not a production exposure mechanism.

## Pod networking and DNS

Each ordinary Pod has its own IP; containers in one Pod share networking and reach each other through localhost. The cluster network is implemented by a CNI plugin. Kubernetes supports a flat Pod network model and can impose network policy segmentation. The Service forwarding implementation uses EndpointSlices to discover backends.

CoreDNS resolves e.g. `web.learning.svc.cluster.local` (cluster domain may vary). From the same namespace, `web` is usually enough.

Troubleshoot with a disposable debug Pod:

```bash
kubectl run dns-test --image=busybox:1.36 --restart=Never --rm -it -- nslookup web
```

Check your namespace, DNS service, Service selector, target port, Pod readiness and endpoint addresses.

## Endpoints versus EndpointSlices

Traditional Endpoints objects are a single collection for a Service and have scaling limitations. EndpointSlice objects divide addresses into smaller sets and are the modern API to inspect.

## North-south and east-west

North-south traffic crosses the cluster boundary (internet -> web application). East-west traffic moves between services (web -> backend -> database). An Ingress or Gateway generally manages incoming traffic; a service mesh can provide application-level traffic control, mTLS and observability for service-to-service traffic.

## NetworkPolicy

NetworkPolicies are rules for allowed Pod traffic (typically L3/L4). By default, Pods are not isolated by NetworkPolicy. A policy selects Pods and defines allowed ingress/egress; rules are additive. If both source egress and destination ingress are isolated, both must allow the connection. The selected CNI must implement NetworkPolicy; merely creating the object does not guarantee enforcement.

Default deny is a useful starting point, followed by explicit DNS and application traffic rules. In a lab, test both an allowed and a denied connection. See [optional policy example](./labs/optional-networkpolicy.yaml).

## Service meshes

Istio and Linkerd are examples of service meshes. A data plane and control plane can enable service-level identity, encrypted transport, retry/traffic policies and telemetry. Architecture varies by mesh. Use only when needed; operational complexity is real.

[Services and networking](https://kubernetes.io/docs/concepts/services-networking/) · [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
