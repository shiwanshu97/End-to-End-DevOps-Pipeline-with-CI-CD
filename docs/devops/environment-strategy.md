# BookMyShow – Environment Promotion Strategy

## 1. Environment Overview

The project uses four environments in the following order:

**INT → UAT → STG → PRD**

| Environment | Purpose | Validation |
|---|---|---|
| INT | Integration environment | Build verification, API and integration tests |
| UAT | User Acceptance Testing | Functional and business workflow testing |
| STG | Staging environment | Release validation, security and deployment testing |
| PRD | Production environment | Approved production release and health verification |

## 2. Promotion Workflow

### INT – Integration
- Deploy the application after successful CI checks.
- Verify frontend and backend integration.
- Run automated API and integration tests.
- Check application health and logs.

### UAT – User Acceptance Testing
- Promote the validated application artifact from INT.
- Run functional and end-to-end tests.
- Validate important user journeys, including movie browsing and booking.
- Record test results and obtain acceptance.

### STG – Staging
- Promote the same validated artifact from UAT.
- Perform release-readiness checks.
- Run security, configuration and deployment validation.
- Verify monitoring, logging and rollback procedures.

### PRD – Production
- Require explicit manual approval.
- Promote the previously validated artifact.
- Verify application health after deployment.
- Monitor errors, metrics and alerts.
- Execute rollback procedures if release validation fails.

## 3. Promotion and Quality Gates

| Gate | Required condition |
|---|---|
| INT → UAT | Build and automated integration tests pass |
| UAT → STG | Functional tests pass and acceptance is recorded |
| STG → PRD | Release validation and security checks pass |
| PRD deployment | Authorized manual approval |

A failed quality gate must stop further promotion.

## 4. Artifact Consistency

- Build a versioned Docker image.
- Tag images using a unique version or Git commit identifier.
- Promote the same image across environments.
- Avoid rebuilding different images for each environment.
- Keep environment-specific configuration separate from the image.

## 5. Configuration and Secrets

- Maintain separate configuration for INT, UAT, STG and PRD.
- Never commit passwords, tokens, private keys or generated secrets.
- Use environment variables and approved secret-management mechanisms.
- Restrict production credentials and deployment permissions.

## 6. Deployment and Rollback

- Validate deployment health after every promotion.
- Keep the previously deployed image available for rollback.
- Stop promotion if health checks or validation fail.
- Document rollback actions and verify recovery.

## 7. Cost and Demonstration Constraints

- Demonstrate the workflow locally using Docker Desktop and Kind.
- Keep environment configurations logically separated.
- Do not provision paid AWS resources without explicit approval.
- A local environment demonstration does not represent a deployed AWS production environment.

## 8. Implementation Status

This document defines the intended promotion workflow. Jenkins pipelines, automated quality gates, approvals and rollback procedures will be implemented and tested in later sprints.