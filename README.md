<p align="center">
  <img src="assets/aurora-header.svg" alt="Abdihakim Said, Platform and SRE Engineer building cost-safe, human-approved AI infrastructure" width="100%">
</p>

**Platform / SRE engineer building cost-safe, human-approved AI infrastructure.**

London. Six years in production infrastructure on AWS, Azure and Kubernetes (CKA). Open to **permanent or contract roles** as a Platform Engineer, SRE, DevOps or Cloud Engineer.

[CV](https://abdihakim-said.github.io/cv.html) · [Portfolio](https://abdihakim-said.github.io) · [HumanLayer AI](https://humanlayer.uk) · [LinkedIn](https://www.linkedin.com/in/said-devops/)

## Results from real jobs

| Where | What changed |
|---|---|
| Moorfields Private Eye Hospital | Cut AWS costs by **63%** (right-sizing, scheduling, removing what nobody used) while patient-facing systems held **99.95%** uptime. |
| Luul Solutions (SRE, since 2022) | Built an SLO framework with automated alerting across **15+ services**; run on-call, runbooks and blameless postmortems on it. |

## How I build

The model, the script or the pipeline can propose a change. Deterministic code and a named person decide whether it happens. The projects below follow that rule: plans before applies, approvals bound to exact arguments, budgets enforced before the call, and an audit trail you can verify.

## Pinned projects

| Project | What it shows | Stack |
|---|---|---|
| [aws-finops-platform](https://github.com/abdihakim-said/aws-finops-platform) | Finds cloud waste and writes a plan; nothing changes until a named person approves that exact plan, and every action is re-checked live first. | Python · Terraform · Lambda · AWS / Azure / GCP |
| [llm-guardrails-gateway](https://github.com/abdihakim-said/llm-guardrails-gateway) | Per-team LLM budgets (reserve, then settle), cost per call, PII redaction, deny-by-default tool allow-lists, human approval and a hash-chained audit log. | Python · Claude · OpenTelemetry |
| [uk-banking-agent-platform](https://github.com/abdihakim-said/uk-banking-agent-platform) | Reference multi-agent assistant with synthetic data: PII redacted before the LLM, MCP tool servers bound to the signed-in customer, writes only after the customer confirms. | LangGraph · MCP · Helm · Prometheus |
| [llm-pilot-to-production](https://github.com/abdihakim-said/llm-pilot-to-production) | Reference build: a GenAI pilot on private GKE in London, released as canaries that only promote when the evaluation suite passes. | GKE · vLLM · Argo Rollouts · MLflow |
| [robot-shop-azure-platform](https://github.com/abdihakim-said/robot-shop-azure-platform) | GitOps and DevSecOps platform around Instana's Robot Shop on AKS. Public rebuild of platform work I did at Luul Solutions. | AKS · Terraform · Argo CD · Trivy · Key Vault CSI |
| [jenkins-enterprise-platform](https://github.com/abdihakim-said/jenkins-enterprise-platform) | Rebuildable Jenkins on AWS: Packer golden AMI, disposable controller with state on EFS, plan → approval → apply. Public rebuild of platform work I did at Luul Solutions. | Packer · Terraform · EFS · tfsec |

Each repo has an architecture diagram, design decisions (ADRs), a security model, failure modes and honest limitations.

<details>
<summary>More builds</summary>

- [trunk-based-cicd-reference](https://github.com/abdihakim-said/trunk-based-cicd-reference): protected trunk, feature flags, one SHA-tagged image promoted dev → staging → prod behind an approval gate. Reference build.
- [cloudmart-enterprise-iam-automation](https://github.com/abdihakim-said/cloudmart-enterprise-iam-automation): Amazon Bedrock drafts least-privilege IAM policies; permission boundaries cap what any policy can grant. Anonymised rebuild of client work.
- [healthhub-enterprise-platform](https://github.com/abdihakim-said/healthhub-enterprise-platform): serverless multi-cloud AI on AWS Lambda with Cognito and Terraform. Anonymised rebuild of client work, sample data only.

</details>

## Tools

Kubernetes (EKS, AKS, GKE) · AWS · Azure · Google Cloud · Terraform · Argo CD · Helm · GitHub Actions · Jenkins · Packer · Docker · Prometheus · Grafana · OpenTelemetry · Trivy · Python · Bash · Linux

## Work with me

- **Roles:** open to permanent or contract roles. London, UK remote, Austria and Romania all work.
- **Right to work:** British citizen; right to work in the UK, Austria and Romania, no sponsorship needed. SC eligible.
- **Certifications:** Certified Kubernetes Administrator (CKA); AWS Certified Solutions Architect – Associate.
- **Consultancy:** fixed-price cloud cost and AI guardrails reviews through [HumanLayer AI Ltd](https://humanlayer.uk).
