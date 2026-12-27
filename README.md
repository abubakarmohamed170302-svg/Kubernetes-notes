# Kubernetes Notes

This repository documents my learning of Kubernetes and container orchestration as part of the CoderCo DevOps Academy. It starts with the Docker concepts I have already learned, then builds towards managing containerised applications and diagnosing problems.

The chapters are organised around the course lesson outline. Examples are original learning references; cloud deployment evidence is recorded separately from configuration.

---

## New to Kubernetes?

Start with the [beginner learning guide](./START-HERE.md): plain-English explanations, worked examples, a guided walkthrough of the existing projects, troubleshooting, chapter order and self-check questions. Then use the detailed chapters below at your own pace.

## Repository Contents

| Chapter | Topics |
|---|---|
| [01. Kubernetes Fundamentals](./01-kubernetes-fundamentals.md) | Containers, orchestration, runtimes, architecture, kind and namespaces |
| [02. Pods and Workloads](./02-pods-and-workloads.md) | Pods, Deployments, ReplicaSets, lifecycle, containers, probes and rollouts |
| [03. Resources and Configuration](./03-resources-and-configuration.md) | CPU/memory, QoS, quotas, labels, annotations, ConfigMaps and Secrets |
| [04. Services and Networking](./04-services-and-networking.md) | Services, DNS, CNI, EndpointSlices, service mesh and NetworkPolicy |
| [05. Storage](./05-storage.md) | PV, PVC, StorageClass, CSI, StatefulSets and ephemeral volumes |
| [06. Ingress and External Access](./06-ingress-and-external-access.md) | Ingress, Gateway API, certificates, DNS and routing |
| [07. Kubernetes Security](./07-kubernetes-security.md) | Authentication, authorisation, RBAC, service accounts, admission and defence in depth |
| [08. Scheduling and Node Management](./08-scheduling-node-management.md) | Affinity, taints, topology, disruption budgets, jobs and node operations |
| [09. Observability and Troubleshooting](./09-observability-troubleshooting.md) | Metrics, logs, events, debugging and extensibility |
| [10. EKS and GitOps](./10-eks-and-gitops.md) | EKS architecture, Terraform, Argo CD and assignment roadmap |
| [11. Quick Revision and Interview Questions](./11-quick-revision-interview.md) | Commands, mental models and practice questions |

---

## Learning Approach

```text
Understand a concept
        |
        v
Create a local cluster
        |
        v
Deploy and inspect a workload
        |
        v
Break it safely and troubleshoot
        |
        v
Document what actually happened
```

## Practical Lab

[Local Kubernetes lab](./labs/README.md) contains example manifests and exercises for a local kind cluster, including Deployments, Services, probes, ConfigMaps, storage, RBAC and scheduling.

The manifests are learning configurations, not a production environment. The [automated local-cluster smoke test](https://github.com/abubakarmohamed170302-svg/Kubernetes-notes/actions/runs/50475394283) passed the core workload, service, scaling, RBAC and storage checks. The EKS assignment requires real AWS deployment and verification.

### Hands-on lab evidence — 19 December 2026

I ran the core exercises in a local Ubuntu VM using kind (Kubernetes v1.37.0). The application rolled out successfully, served HTTP traffic, scaled from two to three replicas, recovered from Pod deletion, enforced scoped RBAC permissions, and retained data across Pod recreation. I also inspected DNS, service endpoints, the disruption budget and application logs.

[View the practical lab results and screenshots](./labs/README.md#local-execution-evidence).

The local cluster was cleaned up after testing. Optional advanced exercises and the AWS EKS deployment remain separate from this completed local practice.

## Core Skills

| Technology | Purpose |
|---|---|
| Kubernetes | Reconciles desired state for workloads |
| kubectl | Client for the Kubernetes API |
| kind | Local learning cluster using container-based nodes |
| Docker / OCI images | Package applications |
| Terraform | Provision the infrastructure underlying clusters |
| AWS EKS | Managed Kubernetes control plane on AWS |
| Argo CD | GitOps reconciliation from a Git repository |

## Author

**Abubakar Mohamed**

Aspiring DevOps Engineer currently completing the CoderCo DevOps Academy.

[Connect with me on LinkedIn](https://www.linkedin.com/in/abubakar-mohamed-3047a5211/)

## Review Status

This is a first-pass learning reference covering the full topic outline, based on the course catalogue, introductory transcript review, official assignment hub and Kubernetes documentation. The core local practice lab was tested manually and automatically. Individual lesson-by-lesson transcript verification, optional advanced exercises and a live AWS EKS deployment remain outstanding.

