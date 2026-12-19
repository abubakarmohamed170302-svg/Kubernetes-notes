# Kubernetes Fundamentals

## What is Kubernetes?

Kubernetes (K8s) is a system that helps run containers across a cluster of machines. A cluster consists of a control plane and one or more worker nodes. Rather than manually logging into each server, you tell the Kubernetes API what you want and its controllers continuously try to make reality match that desired state.

Example: a web application must have three running replicas. If one Pod fails, the controller tries to replace it. If more capacity is required, you can increase replicas, assuming the cluster has space.

### Why we need orchestration

Docker can build and run containers. Managing many containers manually introduces challenges: failure recovery, updates, service discovery, networking, scheduling and scaling. Kubernetes provides standard APIs for these problems. It does not guarantee availability or eliminate infrastructure costs.

| Virtual machine | Container |
|---|---|
| Virtualised hardware and own guest OS | Isolated processes sharing the host OS kernel |
| Usually heavier and boots an OS | Starts a packaged application |
| Stronger isolation boundary in typical setups | Lower overhead, shares host kernel |

Containers need a runtime on the node. OCI describes image and runtime standards. The Container Runtime Interface (CRI) connects the kubelet to implementations such as containerd or CRI-O. Kubernetes no longer needs Docker Engine as its node runtime; Docker-built OCI-compatible images can still run.

## When not to use Kubernetes

Kubernetes adds operational complexity. A simple static website may suit object storage or managed web hosting; a small application can run on a managed container service or a VM. Use Kubernetes when its orchestration capabilities justify the complexity.

## Architecture

```text
Developer -> kubectl -> API server <-> etcd
                          |
             scheduler / controllers
                          |
                   Worker nodes
                   ├─ kubelet
                   ├─ container runtime
                   ├─ network implementation
                   └─ Pods (containers)
```

| Component | Role |
|---|---|
| API server | Entry point for commands and API objects |
| etcd | Distributed key-value store for cluster state |
| Scheduler | Selects suitable nodes for unscheduled Pods |
| Controller manager | Runs controllers that reconcile desired and actual state |
| Kubelet | Node agent that ensures assigned Pods run |
| Container runtime | Pulls images and starts/stops containers |
| kube-proxy or alternative | Implements Service traffic forwarding |
| CNI plugin | Configures Pod networking |
| CoreDNS | Provides cluster service DNS |

A control plane can be managed by a cloud provider, as with EKS, or self-managed. Pods can be managed without knowing the specific physical server they use.

## Install a local learning environment

Use Ubuntu with Docker installed and running. Install kubectl from the [official instructions](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) and kind from its [official quick start](https://kind.sigs.k8s.io/docs/user/quick-start/). Use a stable release matching your CPU architecture. Check the published installation/checksum guidance before running binaries.

```bash
docker version
kubectl version --client
kind version
kind create cluster --name devops-lab
kubectl config get-contexts
kubectl config use-context kind-devops-lab
kubectl cluster-info
kubectl get nodes
```

The expected result is a Ready node. kind runs Kubernetes nodes as containers; Minikube and k3d are alternative local options. Use the local context for exercises, not a production cluster.

## Namespaces

Namespaces group namespaced resources logically, for example applications for development and testing. Nodes and PersistentVolumes are cluster-scoped; Pods and Services are namespaced.

```bash
kubectl create namespace learning
kubectl get namespaces
kubectl get pods -A
kubectl get pods -n learning
kubectl config set-context --current --namespace=learning
```

Namespaces alone do not provide network isolation or user permissions. Add RBAC, policies and quotas when needed.

## Quick Questions

- What is the smallest deployable unit? A Pod (one or more closely related containers).
- What is desired state? The state described in resource specifications that controllers try to maintain.
- Does Kubernetes replace Docker? It orchestrates containerised workloads; Docker is still useful for building images.
- Why use kind? A local environment for testing without provisioning cloud resources.

## References

[Kubernetes concepts](https://kubernetes.io/docs/concepts/) · [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/) · [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
