# Deployment Guide

Replace `<ACCOUNT_ID>` with your 12-digit AWS account ID. Region: `ap-south-1`.
Run commands in Git Bash (add `MSYS_NO_PATHCONV=1` before any command containing a path that starts with `/`).

## 1. Prerequisites
- AWS account and AWS CLI v2 configured (`aws sts get-caller-identity` works)
- Git, Docker Desktop, Python 3.12+
- GitHub repository with `app/`, `infra/task-definition.json`, `.github/workflows/`

## 2. One-time AWS setup
```bash
# ECR repository
aws ecr create-repository --repository-name cicd-foundation-app \
  --image-scanning-configuration scanOnPush=true --region ap-south-1

# ECS cluster, execution role, log group
aws ecs create-cluster --cluster-name cicd-foundation --region ap-south-1
aws iam create-role --role-name cicdFoundationTaskExecutionRole \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ecs-tasks.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
aws iam attach-role-policy --role-name cicdFoundationTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
MSYS_NO_PATHCONV=1 aws logs create-log-group --log-group-name /ecs/cicd-foundation --region ap-south-1
```

Network (security group open to your IP only):
```bash
VPC=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text --region ap-south-1)
SG=$(aws ec2 create-security-group --group-name cicd-foundation-sg --description "CICD foundation app" --vpc-id $VPC --query GroupId --output text --region ap-south-1)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 5000 --cidr $(curl -s https://checkip.amazonaws.com)/32 --region ap-south-1
```

First image and service (the pipeline handles later releases):
```bash
aws ecs register-task-definition --cli-input-json file://infra/task-definition.json --region ap-south-1
aws ecs create-service --cluster cicd-foundation --service-name cicd-foundation-svc \
  --task-definition cicd-foundation-app --desired-count 1 --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[<SUBNET_1>,<SUBNET_2>],securityGroups=[$SG],assignPublicIp=ENABLED}" \
  --region ap-south-1
```

## 3. GitHub-to-AWS trust (OIDC)
1. Create the OIDC provider: `aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com`
2. Create role `cicdFoundationGithubDeployRole` with a trust policy for `token.actions.githubusercontent.com` where `aud` is `sts.amazonaws.com` and `sub` matches your repository on `main`.
3. Attach an inline policy allowing only: `ecr:GetAuthorizationToken`; ECR push actions on the one repository; `ecs:RegisterTaskDefinition`, `ecs:DescribeTaskDefinition`; `ecs:UpdateService`, `ecs:DescribeServices` on the one service; `iam:PassRole` on the task execution role.

**Important:** GitHub may send the `sub` claim with numeric IDs, for example `repo:OWNER@<owner-id>/REPO@<repo-id>:ref:refs/heads/main`. Allow both formats in the trust policy. To see the real value, print the claims from a workflow run (and remove that step afterwards).

## 4. Normal release process
1. `git checkout -b feature/<change>`, commit, push.
2. Open a pull request. The **CI / test** check must be green.
3. Review using `code-review-checklist.md`, then merge.
4. The **Deploy** workflow runs automatically (about 4 minutes): assume role, build, push image tagged with the commit SHA, render the task definition, deploy and wait for stability.

## 5. Verify a deployment
```bash
TASK=$(aws ecs list-tasks --cluster cicd-foundation --desired-status RUNNING --region ap-south-1 --query 'taskArns[0]' --output text)
ENI=$(aws ecs describe-tasks --cluster cicd-foundation --tasks $TASK --region ap-south-1 --query 'tasks[0].attachments[0].details[?name==`networkInterfaceId`].value' --output text)
aws ec2 describe-network-interfaces --network-interface-ids $ENI --region ap-south-1 --query 'NetworkInterfaces[0].Association.PublicIp' --output text
```
Open `http://<ip>:5000` and `http://<ip>:5000/health`. The second should return `{"status":"ok"}`.

## 6. Roll back
Find an earlier task definition revision and point the service at it:
```bash
aws ecs list-task-definitions --family-prefix cicd-foundation-app --region ap-south-1
aws ecs update-service --cluster cicd-foundation --service cicd-foundation-svc \
  --task-definition cicd-foundation-app:<REVISION> --region ap-south-1
```
For a lasting fix, revert the commit through a pull request. The next merge to `main` deploys again.

## 7. Save credits
- Stop: `aws ecs update-service --cluster cicd-foundation --service cicd-foundation-svc --desired-count 0 --region ap-south-1`
- Start: the same command with `--desired-count 1`

## 8. Tear everything down
```bash
aws ecs update-service --cluster cicd-foundation --service cicd-foundation-svc --desired-count 0 --region ap-south-1
aws ecs delete-service --cluster cicd-foundation --service cicd-foundation-svc --force --region ap-south-1
aws ecs delete-cluster --cluster cicd-foundation --region ap-south-1
aws ecr delete-repository --repository-name cicd-foundation-app --force --region ap-south-1
MSYS_NO_PATHCONV=1 aws logs delete-log-group --log-group-name /ecs/cicd-foundation --region ap-south-1
aws ec2 delete-security-group --group-id <SG_ID> --region ap-south-1   # after the tasks are gone
aws iam delete-role-policy --role-name cicdFoundationGithubDeployRole --policy-name deploy-permissions
aws iam delete-role --role-name cicdFoundationGithubDeployRole
aws iam detach-role-policy --role-name cicdFoundationTaskExecutionRole --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name cicdFoundationTaskExecutionRole
aws iam delete-open-id-connect-provider --open-id-connect-provider-arn arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com
```

## 9. Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy `sub` does not match GitHub's claim | Print the real claim, update the trust policy |
| `logGroupName failed to satisfy constraint` in Git Bash | Git Bash rewrites paths beginning with `/` | Prefix the command with `MSYS_NO_PATHCONV=1` |
| App not reachable after deploy | New task has a new public IP | Look up the IP again (section 5) |
| App not reachable from home | Your IP changed, so the security group no longer allows it | Authorize the new IP, revoke the old one |
| Task keeps stopping | Image or log permission problem | `aws ecs describe-tasks ... --query 'tasks[0].stoppedReason'` and check CloudWatch logs |
| `docker build` cannot find the Dockerfile | Wrong folder | `cd` to `app/` first |

## 10. Jenkins (local comparison pipeline)
1. Build the image: `docker build -t jenkins-cicd jenkins`
2. Run it:
```bash
MSYS_NO_PATHCONV=1 docker run -d --name jenkins -u root -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins-cicd
```
3. Open `http://localhost:8080`, unlock with `docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword`, install the suggested plugins and create an admin user.
4. Add a credential (Manage Jenkins > Credentials > Global): kind "Username with password", username = your GitHub user, password = a fine-grained token with **Contents: Read-only** on this repository only, ID `github-token`.
5. Create a Pipeline job: definition "Pipeline script from SCM", Git, this repository URL, the `github-token` credential, branch `*/main`, script path `Jenkinsfile`.
6. Click **Build Now**. A healthy run ends with `Finished: SUCCESS` after the Checkout, Test and Build image stages.
7. Stop or remove it: `docker stop jenkins` or `docker rm -f jenkins` (delete the volume with `docker volume rm jenkins_home`). Revoke the GitHub token when finished.

Known limits: the pipeline does not push to ECR or deploy. The mounted Docker socket and root user are only suitable for a personal laptop.
