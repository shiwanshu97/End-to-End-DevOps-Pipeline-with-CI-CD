# BookMyShow – DevOps Architecture

## 1. Reference Architecture

The primary architecture reference for this project is:

`../../Architecture/Final one.png`

This document describes how we will implement the DevOps capabilities represented in that diagram.

## 2. Architecture Components

| Layer | Tools / Components | Responsibility |
|---|---|---|
| Source Control | Git, GitHub / GitLab | Source management and change tracking |
| Infrastructure as Code | Terraform | Infrastructure provisioning |
| Configuration Management | Ansible | Configuration automation |
| CI/CD | Jenkins | Build, test, scan and deployment automation |
| Containerization | Docker | Application container images |
| Container Registry | AWS ECR | Container image storage |
| Orchestration | Kubernetes / AWS EKS | Application deployment and orchestration |
| DevSecOps | Gitleaks, Semgrep, pip-audit, Trivy | Secret, code, dependency and image scanning |
| Monitoring | Prometheus, Grafana, Alertmanager | Metrics, dashboards and alerting |
| Runtime Security | Falco, Kubernetes security policies | Runtime and cluster security |
| AI Operations | Anomaly detection, RCA, failure prediction | AI-assisted operational analysis |
| AI Chatbot | ChatOps / troubleshooting assistant | Operational guidance and deployment assistance |
| AWS Services | VPC, subnets, ALB, IAM, S3, Secrets Manager, CloudWatch, CloudTrail | Cloud infrastructure and operations |

## 3. Environment Strategy

The project uses four environments in this promotion order:

1. INT – Integration testing.
2. UAT – User acceptance testing.
3. STG – Staging and pre-production validation.
4. PRD – Production deployment.

Environment configuration and deployment promotion must be controlled and separated.

## 4. CI/CD Pipeline

The intended pipeline follows these stages:

1. Source checkout.
2. Build.
3. Automated testing.
4. Static code and secret scanning.
5. Dependency and vulnerability scanning.
6. Docker image build.
7. Container image scanning.
8. Deployment to the target environment.
9. Notifications and AI-assisted operational analysis.

Exact Jenkins stages and quality gates will be finalized during implementation.

## 5. Infrastructure and Deployment Strategy

### Local demonstration

The initial implementation will use:

- Docker Desktop for container execution.
- Local Kubernetes using Kind.
- Jenkins for CI/CD demonstrations.
- Local configuration and test environments.
- Prometheus and Grafana for monitoring demonstrations.

### AWS target architecture

Terraform will define the AWS infrastructure represented in the reference diagram, including networking, IAM, ECR, EKS and supporting services.

**Cost constraint:** No paid AWS infrastructure will be provisioned without explicit approval. Terraform configuration and plans are not evidence that AWS infrastructure has been deployed.

Kind is a local Kubernetes demonstration and is not equivalent to AWS EKS.

## 6. Repository Structure

```text
BookMyShow/
├── frontend/
├── src/
├── UI/
├── devops/
│   ├── docker/
│   ├── terraform/
│   │   ├── modules/
│   │   └── environments/
│   │       ├── int/
│   │       ├── uat/
│   │       ├── stg/
│   │       └── prd/
│   ├── ansible/
│   │   ├── inventories/
│   │   ├── playbooks/
│   │   └── roles/
│   ├── jenkins/
│   ├── kubernetes/
│   │   ├── base/
│   │   └── overlays/
│   │       ├── int/
│   │       ├── uat/
│   │       ├── stg/
│   │       └── prd/
│   ├── security/
│   ├── monitoring/
│   │   ├── prometheus/
│   │   ├── grafana/
│   │   └── alertmanager/
│   ├── aiops/
│   └── scripts/
└── docs/
    └── devops/
        └── architecture.md