# Code Review Checklist

Reviewer: tick each item or comment on the line. A pull request needs all applicable items ticked before merge.

## 1. General
- [ ] The pull request has a clear title and describes what changed and why
- [ ] The change is small and focused on one purpose
- [ ] Commit messages are meaningful
- [ ] No leftover debug code, commented-out blocks or stray files (`__pycache__`, `.env`)
- [ ] CI check is green

## 2. Application code
- [ ] Logic is correct and handles errors and bad input
- [ ] New behavior has tests, and existing tests still pass
- [ ] No hard-coded secrets, passwords, tokens or account-specific values that should be configuration
- [ ] No sensitive data written to logs
- [ ] Dependencies are necessary, pinned to a sensible range, and from a trusted source

## 3. Docker
- [ ] Base image is a small, maintained, specific version
- [ ] Container runs as a non-root user
- [ ] `.dockerignore` keeps tests, caches and secrets out of the image
- [ ] Dependencies install before application code is copied (layer caching)
- [ ] Only the required port is exposed

## 4. CI/CD workflows
- [ ] `permissions` is set to the minimum needed (`contents: read`, `id-token: write` only on deploy)
- [ ] AWS access uses OIDC, with no access keys in the repository or secrets
- [ ] Third-party actions are trusted and versioned (pin to a commit SHA where possible)
- [ ] Deploy runs only on `main` (or an approved manual trigger)
- [ ] No debug steps that print tokens, claims or secrets remain
- [ ] Images are tagged with the commit SHA, not only `latest`

## 5. AWS and IAM
- [ ] IAM policies name specific actions and resources, with no `Action: "*"` or `Resource: "*"` unless AWS requires it
- [ ] Trust policies limit who can assume a role (repository, branch)
- [ ] Security group rules are narrow: no `0.0.0.0/0` on admin ports, and no broader ranges than needed
- [ ] Data stores and logs are encrypted, and log retention is considered
- [ ] No new public exposure without a documented reason

## 6. Infrastructure and operations
- [ ] Task definition values (CPU, memory, ports, log group) are correct
- [ ] A rollback path exists for this change
- [ ] Cost impact considered: new resources, running tasks, NAT gateways, load balancers
- [ ] Documentation updated (README, architecture, deployment guide)

## 7. Decision
- [ ] Approve
- [ ] Request changes (list blocking items)
- [ ] Comment only

Reviewer notes:
