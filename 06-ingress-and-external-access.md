# Ingress and External Access

## Ingress

Ingress specifies HTTP/S routing by hostname or path to Services. It requires an implementation (an Ingress controller); a manifest alone does not create a working public endpoint.

```text
Internet -> DNS hostname -> Load balancer / ingress controller
                          -> Service -> Pods
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: example
  rules:
    - host: web.example.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

Replace `example` with the actual installed controller class. A local cluster may need port mappings or a local load balancer implementation. A cloud Service/Ingress can create chargeable load balancers.

## TLS, DNS and routing

cert-manager automates issuance and renewal using Issuer/ClusterIssuer and Certificate resources, after installing the controller and configuring a CA or ACME provider. ExternalDNS can reconcile DNS records from Service or Ingress configuration using supported DNS providers and scoped IAM credentials. Neither is built into Kubernetes.

A public ingress is internet reachable; private ingress uses an internal load balancer/network access. Route multiple services with distinct hosts/paths, and verify the effective controller rules. DNS and health-based routing can be combined across regions, but don't assume a standard Ingress provides multi-cluster failover.

## Gateway API

Gateway API is a newer, extensible approach to routing: GatewayClass describes a controller, Gateway represents traffic listeners, and HTTPRoute describes routing rules. Kubernetes' Ingress API remains supported but its feature set is frozen. Gateway API needs its CRDs and a compatible implementation.

## Troubleshooting

```bash
kubectl get ingress,svc
kubectl describe ingress web
kubectl get ingressclass
kubectl get endpointslices
```

Check DNS resolution, controller pods/events, backend Service selector/port, TLS secret, certificate status, firewall/SG and the correct ingress class. If the app works with port-forward but not ingress, isolate the problem to external routing and certificate/DNS layers.

[Ingress docs](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Gateway API](https://gateway-api.sigs.k8s.io/) · [cert-manager](https://cert-manager.io/docs/) · [ExternalDNS](https://kubernetes-sigs.github.io/external-dns/)
