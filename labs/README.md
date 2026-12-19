# Local Kubernetes Practice Lab

This is an original lab mapped to the module's core exercise topics. It is designed for a disposable local kind cluster, not a production or AWS environment. The official Skool labs may include additional exact steps; consult their briefs before submitting coursework.

## 1. Set up and tour your cluster

Install Docker, kind and kubectl using the official instructions in [chapter 1](../01-kubernetes-fundamentals.md). Then:

```bash
kind create cluster --name devops-lab
kubectl config use-context kind-devops-lab
kubectl get nodes
kubectl get pods -n kube-system
kubectl api-resources
```

The Kubernetes Dashboard is an optional UI that requires additional installation and authentication. Do not expose it to the internet or give it cluster-admin just for a tour.

## 2. Apply the workload

Run from the repository root:

```bash
kubectl apply -f labs/01-namespace-config.yaml
kubectl apply -f labs/02-deployment.yaml
kubectl apply -f labs/03-service.yaml
kubectl apply -f labs/04-rbac.yaml
kubectl apply -f labs/05-pdb.yaml
kubectl -n learning rollout status deployment/web --timeout=120s
kubectl -n learning get deployments,pods,svc,endpointslices
kubectl -n learning port-forward svc/web 8080:80
```

Open another terminal and run `curl http://localhost:8080`. Expected: the learning page. If an image tag is unavailable, inspect events, choose a supported unprivileged NGINX image and update the manifest after reviewing its port and user settings.

## 3. Scale and observe self-healing

```bash
kubectl -n learning scale deployment web --replicas=3
kubectl -n learning get pods
kubectl -n learning delete pod <one-web-pod-name>
kubectl -n learning get pods -w
```

Expected: the controller creates another Pod. Stop watching with Ctrl+C. Reapply the manifest to return to the declared replica count.

## 4. Services and DNS

Stop any running port-forward before repeating it. The ClusterIP Service is internal; use port-forward for local access. Test DNS from within the namespace:

```bash
kubectl -n learning run check --image=busybox:1.36 --restart=Never --rm -it -- nslookup web
kubectl -n learning get endpointslices -l kubernetes.io/service-name=web
```

## 5. Storage (optional)

Requires a default StorageClass and local provisioner. Check it first:

```bash
kubectl get sc
kubectl apply -f labs/optional-storage.yaml
kubectl -n learning get pvc,pods
kubectl -n learning exec storage-test -- cat /data/demo.txt
```

Delete and recreate only the test Pod, not the PVC; the prior file should remain. Delete the test PVC at cleanup if the data is disposable.

## 6. ConfigMap and Secrets

The web content comes from a ConfigMap mounted read-only. Change the HTML in the manifest and reapply. Observe when the new page becomes visible. See [chapter 3](../03-resources-and-configuration.md) for practising a disposable Secret without committing credentials.

## 7. Security and networking

```bash
kubectl auth can-i list pods -n learning --as=system:serviceaccount:learning:pod-reader
kubectl auth can-i delete pods -n learning --as=system:serviceaccount:learning:pod-reader
```

This impersonation check needs suitable admin permissions. Expected: yes for list and no for delete.

Only if your CNI supports NetworkPolicy, apply the optional policy. Test a client with the matching label and one without; compare results, then delete the policy. A common mistake is assuming a policy works automatically on a local cluster.

## 8. Ingress, scheduling and observability

Learn ingress from [chapter 6](../06-ingress-and-external-access.md); install a suitable local controller before applying an Ingress example. Check the PDB with `kubectl -n learning get pdb`. Inspect actual placement, conditions, events and logs:

```bash
kubectl -n learning get pods -o wide
kubectl -n learning logs deployment/web
kubectl -n learning get events --sort-by=.metadata.creationTimestamp
```

For node maintenance, use a separate multi-node local cluster, follow chapter 8, and do not force a drain.

## 9. Collect genuine evidence

Record the local cluster context, Ready nodes, successful rollout, webpage, scaling and troubleshooting results. Do not fabricate screenshots or expose credentials.

## 10. Clean up

Make sure the context is still your disposable kind cluster. Stop port-forward with Ctrl+C, then:

```bash
kubectl config current-context
kubectl delete namespace learning
kind delete cluster --name devops-lab
```

Expected: no learning cluster or namespace data remains. Deleting a namespace is destructive; do this only for the disposable lab.

## Verification status

The core lab now passed a [GitHub Actions smoke test on a disposable kind cluster](https://github.com/abubakarmohamed170302-svg/Kubernetes-notes/actions/runs/50475394283): deployment rollout, HTTP service access, scaling and Pod replacement, RBAC and PVC persistence. Optional NetworkPolicy and ingress exercises were not included in this run. A live EKS deployment remains outstanding.
