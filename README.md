<p align="center">
  <img src="assets/aurora-header.svg" alt="Abdihakim Said, Senior Platform, SRE and Cloud FinOps Engineer" width="100%">
</p>

I like systems that stay up, and bills that don't surprise anyone.

I'm a platform, DevOps and SRE engineer in London, with 6 years in production infrastructure. Since August 2022 I've been a Site Reliability Engineer at Luul Solutions. I built an SLO framework with automated monitoring across 15+ services. I also run on-call, write runbooks and run blameless postmortems.

Before that, at Moorfields Private Eye Hospital, I cut AWS costs by 63%. Most of it came from right-sizing, scheduling and cleaning up what nobody used. Patient-facing systems held 99.95% uptime while I did it.

Day to day I work with Kubernetes, AWS, Azure, Terraform, GitOps and CI/CD. I care about the boring parts: clear alerts, safe rollbacks, and changes someone can review before they reach production.

## Open source

**[aws-finops-platform](https://github.com/abdihakim-said/aws-finops-platform)**
Finds waste on AWS, Azure and Google Cloud and writes a plan. Nothing changes until a named person approves it. Before anything runs, apply re-checks each resource live.

**[llm-guardrails-gateway](https://github.com/abdihakim-said/llm-guardrails-gateway)**
Puts per-team budgets, cost per call, redaction, tool allow-lists, human approval and a tamper-evident audit log around LLM calls.

## Platform builds

**[robot-shop-azure-platform](https://github.com/abdihakim-said/robot-shop-azure-platform)**
GitOps and DevSecOps on Azure AKS. Public rebuild of platform work I did at Luul Solutions. Layered Terraform, Argo CD, Key Vault secrets through the CSI driver, a Trivy gate with SBOMs, and SLO alerting.

**[jenkins-enterprise-platform](https://github.com/abdihakim-said/jenkins-enterprise-platform)**
Jenkins on AWS with a Packer golden AMI factory. Public rebuild of platform work I did at Luul Solutions. Terraform, an EFS-backed controller you can throw away and rebuild, and security-gated pipelines.

**[trunk-based-cicd-reference](https://github.com/abdihakim-said/trunk-based-cicd-reference)**
Trunk-based development with continuous delivery on GitHub Actions. Protected trunk, feature flags, and images promoted from dev to staging to prod with an approval gate.

## AI infrastructure builds

**[llm-pilot-to-production](https://github.com/abdihakim-said/llm-pilot-to-production)**
Reference build: taking a GenAI pilot to production on GKE with vLLM, Argo CD, and canary releases that only promote when the evaluation suite passes.

**[uk-banking-agent-platform](https://github.com/abdihakim-said/uk-banking-agent-platform)**
Reference multi-agent assistant for UK retail banking, with synthetic data. PII is redacted before the LLM sees it, and the customer confirms an action before it runs.

**[cloudmart-enterprise-iam-automation](https://github.com/abdihakim-said/cloudmart-enterprise-iam-automation)**
Lab build in my own AWS account. Amazon Bedrock drafts least-privilege IAM policies from plain-English requests, and permission boundaries cap what any policy can grant.

**[healthhub-enterprise-platform](https://github.com/abdihakim-said/healthhub-enterprise-platform)**
Lab build in my own AWS account. Serverless functions calling Azure AI Speech, OpenAI and Google Vision, with Cognito on the API and Terraform for the infrastructure.

## Tools I use

Kubernetes (EKS, AKS, GKE) · AWS · Azure · Google Cloud · Terraform · Argo CD · Helm · GitHub Actions · Jenkins · Packer · Docker · Prometheus · Grafana · OpenTelemetry · Trivy · Python · Bash · Linux

## Work

I'm open to permanent and contract roles as a Platform Engineer, SRE, DevOps or Cloud Engineer. London, UK remote, Austria and Romania all work for me.

British citizen. Right to work in the UK, Austria and Romania, no sponsorship needed. SC eligible.

Certified Kubernetes Administrator (CKA) and AWS Certified Solutions Architect - Associate.

Some teams are trying to get cloud or AI spend under control. For them, I also take on fixed-price Cloud and AI FinOps audits and guardrails sprints through HumanLayer AI Ltd.

[Portfolio](https://abdihakim-said.github.io) · [LinkedIn](https://www.linkedin.com/in/said-devops/)
