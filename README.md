# Hi, I'm Jordan

Multi-Cloud Engineer working across AWS, Azure and GCP. I build governed cloud platforms, then break them on purpose to prove they recover. Currently a Cloud Engineer on contract.

Open to full-time roles and contract (1099) work.

[Portfolio](https://jordandesigns.io) · [LinkedIn](https://linkedin.com/in/jordan-nelson-aa0828165)

## Start here

| Project | What it proves |
|---|---|
| [k8s-self-healing-platform](https://github.com/jordann6/k8s-self-healing-platform) | Kubernetes that recovers from outages, security drift and an active threat. 45 of 50 fault experiments healed across EKS, AKS and GKE, and the five that didn't are written up too. |
| [aws-landing-zone](https://github.com/jordann6/aws-landing-zone) | A multi-account AWS organization with guardrails at the root, inspected egress and a reviewer-gated pipeline. Built to the same design on [Azure](https://github.com/jordann6/azure-landing-zone) and [GCP](https://github.com/jordann6/gcp-landing-zone). |
| [release-guard](https://github.com/jordann6/release-guard) | A C# order API on .NET 10 with a release pipeline that verifies each deploy. Its first two EKS releases failed, the verifier caught both, and the README explains why. |
| [platform-guardrails](https://github.com/jordann6/platform-guardrails) | Shared CI gates my other projects call. They catch leaked secrets, insecure infrastructure, cost surprises and any plan that would delete stateful data. |
| [idp-platform](https://github.com/jordann6/idp-platform) | One developer platform over three clouds. A developer fills in one template and gets a repo, a pipeline and infrastructure through reviewed pull requests. In active development. |
| [aws-golden-path-copilot](https://github.com/jordann6/aws-golden-path-copilot) | Plain-language infrastructure requests through Claude on Bedrock. The model proposes, code checks cost and policy, and the output is a pull request, never a direct apply. |

## Security

- [eks-attack-range](https://github.com/jordann6/eks-attack-range) chains five common misconfigurations from one HTTP request to cluster-admin, then detects and reverses each step
- [eks-network-segmentation](https://github.com/jordann6/eks-network-segmentation) measures how far a compromised pod can reach before and after Cilium policy
- [aws-incident-forensics](https://github.com/jordann6/aws-incident-forensics) isolates an instance, captures evidence and revokes credentials when GuardDuty fires

## Cost

- [aws-cost-intelligence-dashboard](https://github.com/jordann6/aws-cost-intelligence-dashboard) covers anomaly detection, forecasting and tag compliance, with an [Azure version](https://github.com/jordann6/azure-finops-dashboard) in C#
- [gpu-platform](https://github.com/jordann6/gpu-platform) schedules and prices GPU workloads on EKS, and caught a GPU reporting 100% busy while 54% of its cost was wasted in a measured sample

## How I work

- **Proof over claims.** Major projects are deployed, tested and torn down, with the misses reported next to the passes.
- **Guardrails before review.** Policy blocks what it can, so people only review what needs judgment.
- **Short-lived credentials.** Pipelines sign in with OIDC instead of stored cloud keys.
- **Cost is a design input.** Anything billed by the hour comes down after the demo.
