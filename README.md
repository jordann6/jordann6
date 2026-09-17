# Hi, I'm Jordan

Multi-cloud engineer working across AWS, Azure, and GCP: platform engineering, FinOps guardrails, Kubernetes, and cloud security. Currently a DevOps Engineer at Snorkel AI.

I build the same pattern twice where it counts, once on AWS and once on Azure, to prove the pattern rather than the provider. Everything is Terraform-managed, deployed with GitHub Actions OIDC so there are no stored cloud credentials, and torn down after demos to keep spend near zero.

## Flagship projects

Paved roads, and the cost and policy guardrails that keep them safe.

| Project | What it shows |
|---|---|
| [governed-data-pipeline](https://github.com/jordann6/governed-data-pipeline) | One Terraform module stamps out an S3 to Glue to Athena pipeline with tagging, a cost ceiling, encryption, and least privilege already wired in. An OPA gate in CI refuses to ship a pipeline that skips any of them, and the same gate produces the change-control audit trail. A per-tier budget, Cost Anomaly Detection, and an AWS Config rule catch what the gate cannot. |
| [aws-golden-path-copilot](https://github.com/jordann6/aws-golden-path-copilot) | Self-service provisioning copilot: Claude on Bedrock maps a plain-language request onto vetted Terraform modules, right-sizes for FinOps, checks the budget, runs an OPA gate, and opens a PR. Never a direct apply. |
| [platform-guardrails](https://github.com/jordann6/platform-guardrails) | The reusable guardrails my other projects call: callable GitHub Actions CI gates (gitleaks, tflint, Checkov, Trivy, conftest), an OPA policy suite for tags, cost, and network, and a destroy guard that blocks any plan deleting stateful resources. |
| [gpu-platform](https://github.com/jordann6/gpu-platform) | GPU scheduling on EKS: Karpenter spot GPU NodePools, the NVIDIA GPU Operator with time-slicing, Kueue quotas and preemption, per-second cost attribution, and an idle-GPU reaper. The cost view showed 54% of GPU spend going to idle capacity. |
| [aws-cost-intelligence-dashboard](https://github.com/jordann6/aws-cost-intelligence-dashboard) | FinOps platform: Cost Explorer ingestion, z-score anomaly detection, a 14-day forecast, and tag-compliance scoring, with a React frontend on S3 and CloudFront. Ported to Azure in [azure-finops-dashboard](https://github.com/jordann6/azure-finops-dashboard). |
| [order-management-api](https://github.com/jordann6/order-management-api) | Production .NET 8 order API on ECS Fargate with CodeDeploy blue/green and auto-rollback, a domain-enforced status lifecycle, and credential-free RDS via Secrets Manager. The platform work rests on real application code. |

## More, across clouds and domains

**Security and supply chain**
- [cloud-security-lab](https://github.com/jordann6/cloud-security-lab): a full MITRE ATT&CK kill chain against an intentionally vulnerable AWS environment, with Falco and OPA detection
- [secure-software-factory](https://github.com/jordann6/secure-software-factory): Cosign keyless signing, SBOM and vuln-scan attestations enforced by Kyverno, and Vault with KMS auto-unseal, on EKS
- [aws-incident-forensics](https://github.com/jordann6/aws-incident-forensics): GuardDuty-triggered EC2 isolation, evidence capture, and credential revocation orchestrated by Step Functions

**Landing zones and governance**
- [gcp-landing-zone](https://github.com/jordann6/gcp-landing-zone): GCP org as code, nine org-policy constraints at the root, Shared VPC with no public SSH path, and an org-wide audit sink to BigQuery
- [landing-zone-automator](https://github.com/jordann6/landing-zone-automator): an AWS account vending machine, org guardrails, SSO, centralized audit logging, and budget alarms from one tfvars block
- [gcp-workload-identity-federation](https://github.com/jordann6/gcp-workload-identity-federation): keyless CI auth to GCP across four federation paths, plus org policy that makes service-account keys impossible to create

**Data and HPC**
- [aws-lakehouse-dbt](https://github.com/jordann6/aws-lakehouse-dbt): analytics engineering with dbt on Athena, bronze, silver, and gold models with 12 data tests
- [azure-medallion-lakehouse](https://github.com/jordann6/azure-medallion-lakehouse): an ADLS Gen2 medallion with Synapse serverless CETAS and managed-identity auth
- [hpc-slurm-cluster](https://github.com/jordann6/hpc-slurm-cluster): Slurm on AWS ParallelCluster with an EFA fabric queue and FSx for Lustre, compute scaling from zero

**Developer platforms**
- [aws-developer-platform](https://github.com/jordann6/aws-developer-platform) and [azure-developer-platform](https://github.com/jordann6/azure-developer-platform): the same golden-path pattern on EKS and AKS with deliberately different toolchains, ArgoCD, Crossplane, and Backstage on one, Flux and Workload Identity on the other

## How I work

- **Platforms over pipelines**: self-service golden paths, policy-as-code guardrails, GitOps reconciliation
- **Security by default**: least-privilege IAM, managed identities, encryption at rest, no static credentials anywhere
- **Cost-aware**: FinOps guardrails enforced preventively, in the gate, not just watched on a dashboard after the spend
- **Proof over slides**: every project is deployed, demonstrated, and destroyed, with the receipts left in the repo

## Find me

- Portfolio: [jordandesigns.io](https://jordandesigns.io)
- LinkedIn: [jordan-nelson](https://linkedin.com/in/jordan-nelson-aa0828165)
