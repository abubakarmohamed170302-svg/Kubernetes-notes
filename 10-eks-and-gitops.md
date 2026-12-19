# EKS and GitOps

## What is EKS?

Amazon Elastic Kubernetes Service (EKS) manages the Kubernetes control plane on AWS. A managed control plane removes much of its administration burden, but you remain responsible for workload security, worker capacity, networking, upgrades, observability and costs.

Terraform provisions cloud resources and Kubernetes components; Kubernetes manages workload state. GitOps uses a Git repository as the declared desired state for applications.

```text
Developer -> Git -> CI tests and publishes OCI image
                    |
              Update manifest image reference
                    |
                    v
              Argo CD reconciles Git to EKS
                    |
      DNS -> load balancer -> Service -> Pods
                              |
                 EKS nodes across VPC subnets
```

## Official assignment roadmap

The course assignment is a production-grade EKS learning deployment (Cloud Native Adventures). The course links to [the assignment repository](https://github.com/CoderCo-Learning/eks-assignment). The assignment hub requires an ingress controller, TLS, ExternalDNS, autoscaling, basic observability, and an application delivery mechanism using GitOps or kubectl per its instructions.

This chapter is the preparation and architecture roadmap, **not** proof that an EKS cluster has been deployed. The linked repository instructions could not be retrieved during this review. Before building, read them and confirm the exact required application and prerequisites.

## Build sequence (when ready)

1. Choose the AWS region and check estimated costs, IAM identity and existing DNS zone. Use a dedicated sandbox or lab account.
2. Design VPC subnets and routing across availability zones, and choose control-plane API endpoint access.
3. Bootstrap encrypted, versioned Terraform remote state in a private S3 bucket with state locking.
4. Provision the VPC, EKS cluster, compute nodes and IAM permissions with versioned modules.
5. Configure kubectl access and verify the active context; inspect nodes and system Pods.
6. Install the required ingress or Gateway implementation, certificate management and ExternalDNS. Restrict IAM permissions to their necessary resources.
7. Configure metrics/observability and appropriate workload/node autoscaling.
8. Deploy the course application; verify Service endpoints, HTTPS, health checks and logs.
9. Install Argo CD and configure least-privilege access. Point an Application at the correct repository path and revision.
10. Change the desired image via Git, verify the sync and test rollback/reconciliation. Record real evidence.
11. Remove all chargeable resources when done; check for leftover load balancers, volumes and DNS/NAT resources.

## GitOps versus push deployment

A conventional pipeline pushes an application change into the cluster. A GitOps controller pulls declared configuration and reconciles it with the cluster. Argo CD reports synchronization and health; automated sync, pruning and self-healing are configurable. Enable them intentionally and understand how deleting an object from Git can delete the resource from the cluster.

Do not put plain-text credentials in Git or grant the GitOps controller unrestricted access without a reason. Pin trusted dependencies and use separate environments or accounts.

## Evidence checklist (pending real deployment)

- [ ] Terraform plan and apply with sensitive values removed
- [ ] Cluster and worker nodes Ready
- [ ] Ingress and public/private routing as intended
- [ ] Valid HTTPS certificate and DNS record
- [ ] Running Pods, healthy Services and metrics
- [ ] Scaling demonstration
- [ ] Argo CD application healthy and genuinely synced, where required
- [ ] Troubleshooting notes with actual findings
- [ ] Cleanup and cost confirmation

AWS resources create ongoing charges; do not apply infrastructure just to generate portfolio screenshots. Complete the prerequisites and agree a budget first.

[EKS documentation](https://docs.aws.amazon.com/eks/) · [Argo CD documentation](https://argo-cd.readthedocs.io/)
