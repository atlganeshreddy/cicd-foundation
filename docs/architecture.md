# CI/CD Architecture

## Overview
A change merged into `main` is tested, built into a container image, pushed to Amazon ECR and deployed to ECS Fargate automatically. GitHub authenticates to AWS with short-lived OIDC tokens, so no AWS keys are stored anywhere.

```mermaid
flowchart LR
    Dev[Developer] -->|feature branch + pull request| GH[GitHub repository]
    GH -->|pull request| CI[GitHub Actions: CI<br/>install, pytest]
    CI -->|checks pass, merge| Main[main branch]
    Main -->|push event| CD[GitHub Actions: Deploy]
    CD -->|OIDC token| STS[AWS STS<br/>assume deploy role]
    CD -->|docker push, tag = commit SHA| ECR[(Amazon ECR<br/>scan on push)]
    CD -->|register task definition, update service| ECS[ECS Fargate service]
    ECR -->|image pull| ECS
    ECS --> CW[CloudWatch Logs<br/>/ecs/cicd-foundation]
    User[Your browser] -->|HTTP :5000, allowed IP only| ECS
```

## Components
| Component | Name | Purpose |
|---|---|---|
| Source control | GitHub repo `cicd-foundation` (private) | Code, workflows, task definition |
| CI workflow | `.github/workflows/ci.yml` | Runs tests on every pull request and push to main |
| CD workflow | `.github/workflows/deploy.yml` | Build, push, deploy on push to main (or manual run) |
| Container image | `app/Dockerfile` | Python 3.12 slim, gunicorn, non-root user |
| Registry | ECR repo `cicd-foundation-app` | Stores images tagged with the git commit SHA; scan on push |
| Compute | ECS cluster `cicd-foundation`, service `cicd-foundation-svc` | Runs 1 Fargate task (0.25 vCPU, 512 MB) |
| Task definition | `infra/task-definition.json` | Image, CPU/memory, port 5000, log config |
| Task execution role | `cicdFoundationTaskExecutionRole` | Lets ECS pull the image and write logs |
| Deploy role | `cicdFoundationGithubDeployRole` | Assumed by GitHub via OIDC; least privilege |
| Logs | CloudWatch log group `/ecs/cicd-foundation` | Container output |
| Network | Default VPC, security group `cicd-foundation-sg` | Port 5000 open to one IP only |

## Security design
- **No stored credentials:** GitHub gets a short-lived token through OIDC. The role trusts only this repository and only the `main` branch.
- **Least privilege:** the deploy role can push to one ECR repo, update one ECS service, register task definitions and pass one role.
- **Image hygiene:** non-root container user, dev and test files excluded by `.dockerignore`, ECR scan on push.
- **Narrow network exposure:** inbound port 5000 allowed from a single IP, not the internet.
- **Review gate:** changes reach `main` only through a pull request.

## Known limitations and next improvements
| Limitation | Improvement |
|---|---|
| Public IP changes on each deploy; no HTTPS | Add an Application Load Balancer with a stable DNS name and TLS |
| ECR tags are mutable | Set tag immutability on the ECR repo |
| The "tests must pass" status check was not enforced in branch protection | Add `test` as a required check once the rule UI lists it |
| Task runs in a public subnet with a public IP | Use private subnets + NAT or VPC endpoints for production |
| Infrastructure created by hand with the CLI | Convert to Terraform (Terraform track) |
| Third-party Actions use version tags | Pin to commit SHAs |
| Jenkins pipeline tests and builds only, with no ECR push or deploy | Add an ECR push with a scoped IAM user (Jenkins cannot use GitHub OIDC) |
| No image vulnerability gate in CI | Add a Trivy scan step that fails on HIGH/CRITICAL |

## Jenkins (comparison pipeline)
Jenkins runs locally in Docker and executes the `Jenkinsfile` from the repository: checkout, test (pytest), build image. It does not push or deploy.

| Aspect | GitHub Actions | Jenkins |
|---|---|---|
| Role | Release pipeline (test, build, push, deploy) | Comparison pipeline (test, build) |
| Hosting | GitHub-managed runners | Self-hosted container on a laptop |
| AWS authentication | OIDC, short-lived, no stored keys | Not configured. Pushing to ECR would need an IAM user with a scoped access key, because Jenkins has no GitHub-style OIDC token. |
| Repository access | Built in | Read-only fine-grained GitHub token stored in Jenkins credentials |
| Maintenance | None | Jenkins, plugins and the host must be updated and secured |

**Security note:** the Jenkins container runs as root and has the host Docker socket mounted so it can build images. That is acceptable for a personal learning laptop. On a shared or production server it gives the pipeline control of the host, so use rootless builders or isolated build agents instead.
