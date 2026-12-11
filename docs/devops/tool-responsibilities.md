# BookMyShow – DevOps Tool Responsibilities

## 1. Source Control

**Tools:** Git, GitHub / GitLab

Responsibilities:
- Maintain application and DevOps source code.
- Track changes through commits and branches.
- Trigger Jenkins pipelines through webhooks.
- Support code reviews and controlled releases.

## 2. Infrastructure as Code

**Tool:** Terraform

Responsibilities:
- Define AWS infrastructure using reusable configurations.
- Create VPCs, subnets, networking and security groups.
- Define IAM permissions and ECR/EKS infrastructure.
- Maintain separate configurations for INT, UAT, STG and PRD.
- Validate infrastructure changes before provisioning.

## 3. Configuration Management

**Tool:** Ansible

Responsibilities:
- Automate server configuration.
- Install and configure required packages.
- Manage service configuration.
- Execute repeatable configuration playbooks.
- Maintain reusable Ansible roles and inventories.

## 4. Containerization

**Tool:** Docker

Responsibilities:
- Create custom backend and frontend Dockerfiles.
- Build reproducible application images.
- Configure container networking.
- Run the application and supporting services locally.
- Apply container security best practices.

## 5. CI/CD Automation

**Tool:** Jenkins

Responsibilities:
- Retrieve source code.
- Build backend and frontend applications.
- Execute automated tests.
- Run security and quality scans.
- Build and scan Docker images.
- Deploy applications to Kubernetes.
- Manage environment promotion and approval gates.
- Send pipeline notifications.

## 6. Container Registry

**Tool:** AWS Elastic Container Registry (ECR)

Responsibilities:
- Store versioned Docker images.
- Support image retrieval during deployment.
- Maintain consistent artifacts across environments.
- Support image scanning and access control.

For the local demonstration, Docker images will remain local unless a registry is explicitly configured.

## 7. Container Orchestration

**Tools:** Kubernetes, Kind, AWS EKS

Responsibilities:
- Deploy application workloads.
- Manage services and networking.
- Configure environment-specific deployments.
- Implement health checks and resource limits.
- Support scaling and rolling updates.
- Demonstrate local Kubernetes deployments using Kind.

AWS EKS remains a target architecture component and will not be deployed without explicit cost approval.

## 8. DevSecOps

**Tools:** Gitleaks, Semgrep, pip-audit, Trivy

| Tool | Responsibility |
|---|---|
| Gitleaks | Detect exposed credentials and secrets |
| Semgrep | Static application code analysis |
| pip-audit | Scan Python dependencies where Python dependencies exist |
| Trivy | Scan container images, filesystems and supported configuration files |

Security findings will be evaluated and appropriate quality gates will be configured in Jenkins.

## 9. Monitoring and Alerting

**Tools:** Prometheus, Grafana, Alertmanager

| Tool | Responsibility |
|---|---|
| Prometheus | Collect and store metrics |
| Grafana | Display monitoring dashboards |
| Alertmanager | Group, route and manage alerts |

Monitoring will cover application health and available infrastructure metrics.

## 10. Runtime and Cluster Security

**Tools:** Falco, Kubernetes security policies

Responsibilities:
- Monitor runtime activity.
- Detect suspicious container behavior.
- Apply Kubernetes security controls.
- Investigate security events.

## 11. AWS Infrastructure and Operations

| AWS Service | Responsibility |
|---|---|
| VPC | Isolated cloud networking |
| Subnets | Network segmentation |
| ALB | Application traffic routing |
| IAM | Identity and access management |
| ECR | Container image storage |
| EKS | Managed Kubernetes |
| S3 | Object storage |
| Secrets Manager | Secure secret storage |
| CloudWatch | Logs, metrics and alarms |
| CloudTrail | AWS API activity auditing |

AWS infrastructure will initially be represented through Terraform configuration and validated without provisioning paid resources.

## 12. AI Operations

Responsibilities:
- Analyze monitoring and deployment information.
- Identify potential anomalies.
- Assist with root-cause analysis.
- Explore failure prediction.
- Provide AI-assisted operational insights.

The initial implementation will be a demonstrable, bounded prototype rather than an assumed production-grade predictive system.

## 13. AI Chatbot and ChatOps

Responsibilities:
- Assist with deployment troubleshooting.
- Explain pipeline failures.
- Provide operational guidance.
- Help interpret monitoring alerts.
- Support troubleshooting workflows.

## 14. Implementation Constraints

- Use original DevOps configurations created for this capstone.
- Preserve the existing application source wherever possible.
- Build and validate components incrementally.
- Keep local demonstrations separate from AWS deployment.
- Do not provision paid AWS services without explicit approval.
- Do not commit credentials or secrets.
- Record actual implementation and testing results rather than claiming unverified capabilities.

## 15. Implementation Status

This document defines the intended responsibilities of the tools in the reference architecture. Actual installation, configuration, integration and testing will take place during the relevant project sprints.