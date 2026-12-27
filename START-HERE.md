# Start here: Kubernetes from zero

You do not need to understand EKS, Helm or Kubernetes yet. Start with one container, one application and one request. It helps to know [Docker basics](https://github.com/abubakarmohamed170302-svg/Containers-and-Docker-notes) and how to use a terminal.

## 1. The problem Kubernetes solves

Docker can run a container containing NGINX or another application. Imagine a real application with several copies, servers, configuration and network connections. If a copy crashes, you want it replaced; if the application needs more capacity, you want more copies; if the application is updated, you want to roll out a new version safely.

Kubernetes is a container **orchestrator**. You declare the desired state and controllers try to keep the actual state matching it. It does not build your application image for you; your build process creates and publishes the image.

```text
You declare: run two copies of my web application
                        ↓
             Kubernetes API / controllers
                        ↓
               Actual state: two Pods
                        ↓
        One Pod is deleted → replacement appears
```

The reconciliation loop is the important concept. You ask for a result, and Kubernetes continuously works to maintain it.

## 2. Learn the objects before memorising commands

| Term | Plain-English explanation |
|---|---|
| Cluster | The entire Kubernetes system |
| Control plane | Manages cluster state, scheduling and reconciliation |
| Node | Machine that runs Kubernetes workloads |
| Container image | Packaged application and its runtime files |
| Pod | Smallest deployable Kubernetes unit; one or more tightly related containers |
| Deployment | Manages rolling updates and desired number of matching Pods through ReplicaSets |
| ReplicaSet | Maintains the requested number of matching Pods |
| Namespace | Groups and scopes many Kubernetes objects |
| Service | Stable network access to matching ready Pods |
| EndpointSlice | Information about backing Service endpoints |
| ConfigMap | Non-secret configuration, such as a web page or feature flag |
| Secret | Sensitive data object; base64 encoding alone is NOT encryption |
| Persistent Volume (PV) | Storage available to the cluster |
| Persistent Volume Claim (PVC) | Request for storage by a workload |
| StorageClass | Defines a type of storage and how it may be provisioned |
| Ingress | HTTP/HTTPS routing rules implemented by a suitable controller |
| Role / RoleBinding | Namespaced privileges and their assignment |
| ServiceAccount | Identity used by workloads or automation |
| PodDisruptionBudget | Limits supported voluntary disruptions; not protection from every failure |
| kubectl | Command-line client that talks to the Kubernetes API |

A Pod is not a machine or an image. A Deployment manages Pods; a Service provides a stable way to reach the right Pods. Ingress routes requests to Services, not directly to named Pods. In this lab the single node plays the control-plane and workload roles; production designs often separate roles and spread workloads across multiple nodes.

## 3. Read the YAML in your existing lab

Read [02-deployment.yaml](labs/02-deployment.yaml). Here is a map of the important parts:

| Field | What it does |
|---|---|
| apiVersion and kind | Identify which Kubernetes API and object type to use |
| metadata | Object identity, namespace, labels or annotations |
| spec | Desired state of the object |
| replicas: 2 | Ask for two copies of the web workload |
| selector.matchLabels | Identify which Pods belong to this Deployment |
| template | Blueprint for creating matched Pods |
| containers | Image, name, ports and settings for the application |
| resources | CPU/memory requests and limits |
| readinessProbe | Check whether the application should receive Service traffic |
| livenessProbe | Check whether Kubernetes should restart an unhealthy container |
| volumes / volumeMounts | Make the ConfigMap files available inside the container |

The Service [03-service.yaml](labs/03-service.yaml) uses the label app: web to select these Pods. It accepts connections on its Service port 80 and forwards traffic to the named container port http (8080).

```text
Local browser → kubectl port-forward → Service web:80 → web Pod:8080
                                  Namespace: learning
```

The actual Deployment uses an unprivileged NGINX image. The ConfigMap supplies the custom HTML. Running as non-root and restricting privileges are intentional learning examples.

## 4. Services and how traffic reaches applications

| Exposure type | Simple explanation | Lab status |
|---|---|---|
| ClusterIP | Internal, stable network endpoint | Verified |
| NodePort | Exposes the Service on a node port; external access depends on the local/host network | Practice pending |
| LoadBalancer | Asks a supporting implementation to supply external access | Practice pending |
| Ingress | HTTP/HTTPS routing based on host or path through a controller | Practice pending |

Creating a LoadBalancer Service on plain kind does not automatically create a cloud load balancer. You need a compatible implementation for local external access. An Ingress object alone will not route traffic without a suitable controller. In AWS, external infrastructure can incur charges. Port-forwarding is a debugging/local-learning convenience rather than a production front door.

## 5. Run the proven local lab yourself

Use a disposable **local kind** cluster (not an AWS cluster) with Docker, kind and kubectl installed. Ensure there is enough free disk and memory, and check that the cluster name is not already taken.

From the local repository root:

```bash
kind create cluster --name devops-lab
kubectl --context kind-devops-lab get nodes
kubectl --context kind-devops-lab get pods -A
kubectl --context kind-devops-lab apply -f labs/01-namespace-config.yaml
kubectl --context kind-devops-lab apply -f labs/02-deployment.yaml
kubectl --context kind-devops-lab apply -f labs/03-service.yaml
kubectl --context kind-devops-lab -n learning rollout status deployment/web --timeout=180s
kubectl --context kind-devops-lab -n learning get deployments,pods,svc
```

Expected: Ready control-plane node, two available web replicas and a ClusterIP Service. `apply` creates or updates declared objects; `rollout status` waits for Deployment progress; `get` observes the actual state; `-n learning` selects the namespace; `--context` avoids accidentally targeting another cluster.

Run:

```bash
kubectl --context kind-devops-lab -n learning port-forward svc/web 8080:80
```

Open http://localhost:8080 in the same machine's browser (or curl in another terminal). The web page should say **Hello from my Kubernetes learning lab!**. Stop port-forwarding with Ctrl+C.

### Scale and observe self-healing

```bash
kubectl --context kind-devops-lab -n learning scale deployment web --replicas=3
kubectl --context kind-devops-lab -n learning rollout status deployment/web --timeout=120s
kubectl --context kind-devops-lab -n learning get pods -l app=web
```

Copy one actual web Pod name from the output and substitute it for POD_NAME in the next command. Do not type the placeholder literally.

```bash
kubectl --context kind-devops-lab -n learning delete pod POD_NAME
kubectl --context kind-devops-lab -n learning get pods -w
```

Expect the Deployment's controller to create a replacement Pod because it still desires three replicas. Press Ctrl+C to stop watching. Reapply the Deployment manifest to return to its declared two replicas.

Read the [complete lab](labs/README.md) for RBAC, storage, DNS and PDB practice. On 19 December 2026 we verified that scaling, Pod replacement, ConfigMap web content, ClusterIP service, RBAC and persistent data worked. [Screenshots and genuine results](labs/README.md#local-execution-evidence) are available. They demonstrate a local cluster, not EKS.

Cleanup after practice: check `kind get clusters` and only then delete your own disposable cluster with `kind delete cluster --name devops-lab`. Deletion removes the lab's cluster data.

## 6. Troubleshoot methodically

| Symptom | Check | Why |
|---|---|---|
| Pod Pending | describe pod, events, node capacity | Scheduling or storage may be blocked |
| ImagePullBackOff | describe pod, image name/tag, registry access | Container image isn't being pulled |
| CrashLoopBackOff | logs, previous logs, describe pod | Container repeatedly exits or fails health checks |
| Running but not Ready | readiness probe and app logs | Container running is not the same as ready for traffic |
| Service unreachable | Service selector, EndpointSlices, target port, DNS | Service may have no healthy matching endpoints |
| PVC Pending | PVC events and StorageClass | Storage may not be provisioned |
| Forbidden | current context, namespace, auth can-i | Check identity and scoped permissions |

Use read-only diagnostic commands first, against the local lab context:

```bash
kubectl --context kind-devops-lab -n learning get pods -o wide
kubectl --context kind-devops-lab -n learning describe deployment web
kubectl --context kind-devops-lab -n learning logs deployment/web --tail=20
kubectl --context kind-devops-lab -n learning get events --sort-by=.metadata.creationTimestamp
kubectl --context kind-devops-lab -n learning get endpointslices
```

Don't use logs as the only diagnostic tool: events tell you about scheduling, pulls and readiness. In the verified session, a short DNS query generated extra NXDOMAIN responses; the fully qualified Service name and an in-cluster HTTP request demonstrated successful resolution and traffic.

Deliberate failed-Pod debugging exercises, Secrets, NodePort, LoadBalancer and Ingress remain to be practised. Don't confuse reading about these concepts with completing the course exercises.

## 7. Learn each chapter in this order

| Read next | By the end you should be able to explain |
|---|---|
| [01 — Fundamentals](01-kubernetes-fundamentals.md) | Container vs Pod vs node; control plane and kind |
| [02 — Pods and Workloads](02-pods-and-workloads.md) | Deployment, ReplicaSet, scheduling, probes and rollouts |
| [03 — Resources and Configuration](03-resources-and-configuration.md) | Requests and limits, labels, ConfigMaps and Secrets |
| [04 — Services and Networking](04-services-and-networking.md) | ClusterIP, NodePort, LoadBalancer, DNS, CNI and NetworkPolicy |
| [05 — Storage](05-storage.md) | PV, PVC, StorageClass and persistence across Pod restart |
| [06 — Ingress and External Access](06-ingress-and-external-access.md) | Why a routing controller and TLS are needed |
| [07 — Security](07-kubernetes-security.md) | RBAC, identities and least privilege |
| [08 — Scheduling and Node Management](08-scheduling-node-management.md) | Affinity, taints, disruption and multi-node planning |
| [09 — Observability and Troubleshooting](09-observability-troubleshooting.md) | Logs, events, health, metrics and debugging |
| [10 — EKS and GitOps](10-eks-and-gitops.md) | How Terraform provisions cloud infrastructure; how Argo CD reconciles application manifests |
| [11 — Revision](11-quick-revision-interview.md) | Explain the architecture and troubleshoot realistic scenarios |

### How the three DevOps topics fit together

Terraform creates and manages the infrastructure, CI/CD builds and tests the application and delivers a release, Kubernetes runs the containers and maintains desired workload state. Amazon EKS provides a managed Kubernetes control plane on AWS; Argo CD uses Git as a source of desired application configuration.

```text
Terraform → AWS infrastructure + EKS
Git commit → CI tests + image build → registry
GitOps manifest change → Argo CD → Kubernetes Pods + Services
```

This is an architectural learning diagram, not a claim that the EKS project has already been deployed. EKS and Argo CD remain outstanding course work. Check quota, permissions and cost before provisioning real cloud infrastructure.

## 8. Quick recall

1. What is the difference between a Deployment, a Pod and a Service?
2. Why did a new Pod appear after deleting one?
3. Does a running container always mean the application is ready?
4. Can a ConfigMap safely hold passwords?
5. Does an Ingress rule alone expose an application?
6. If your application Pod is replaced, how can its important data survive?

<details>
<summary>Answers</summary>

1. Deployment declares and manages the desired workload, Pod runs its containers, Service provides stable access to matching endpoints.
2. The controller reconciled actual Pods to the desired replica count.
3. No. Readiness determines whether the application should receive traffic.
4. No. Use appropriate secret management, access controls and encryption; do not commit real Secret values.
5. No. It requires an appropriate controller and working network path.
6. Use a suitable persistent volume with a PVC, mount it into the Pod and verify the storage lifecycle. Persistence depends on the storage system and retention policy.

</details>

**Next step:** read a chapter, explain the concept without looking, run one small exercise, and inspect what changed. Only then move to the more advanced EKS project.
