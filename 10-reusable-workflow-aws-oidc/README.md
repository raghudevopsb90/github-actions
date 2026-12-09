# 10 Reusable workflow with AWS OIDC

Eight RoboShop services share one pipeline. The shared pipeline is one **reusable workflow** in this repo (`.github/workflows/ci.yml`, `on: workflow_call`). Each service repo calls it with a few lines (`caller.yml`).

## What the reusable workflow does

1. **Gets AWS credentials with OIDC.** `aws-actions/configure-aws-credentials` asks GitHub for a signed token and exchanges it for temporary credentials for the `github-actions-ecr` role. No AWS keys are stored in GitHub.
2. **Logs in to ECR** with `aws-actions/amazon-ecr-login`.
3. **Builds and scans** with `make docker-build` and `make docker-scan`. The scan fails the job on HIGH or CRITICAL problems that have a fix.
4. **Pushes** `<registry>/roboshop-<component>:<git-sha>`.

Why `id-token: write`: it lets the job request the OIDC token. Without it, the AWS step fails. The caller and the reusable workflow both grant it.

## Files

- `../.github/workflows/ci.yml`: the reusable workflow (lives in this repo's root).
- `caller.yml`: what a service repo keeps. Uses `vars.AWS_ROLE_ARN` (an organization variable).
- `sample-app/`: a Dockerfile and a Makefile with the three targets, so you can see the contract the reusable workflow expects.

## Try the contract on your machine

```bash
cd 10-reusable-workflow-aws-oidc/sample-app
make docker-build component=cart registry=local tag=dev   # needs Docker
make docker-scan component=cart registry=local tag=dev    # needs Trivy
```

## Set up the full chain (Module 3.3.10 practical)

1. An ECR repository per component (Module 2).
2. An IAM role that trusts GitHub's OIDC provider, limited to your org and repo (Module 2, 2.4.3).
3. A self-hosted runner with Docker, Trivy, make and the AWS CLI (Module 3.3.2).
4. An organization variable `AWS_ROLE_ARN`.
5. Copy `caller.yml` into your service repo, plus the Makefile targets.
6. Merge a small change to `main`. Check that the new tag appears in ECR.

> **Note:** A reusable workflow in another repo must be referenced with `owner/repo/.github/workflows/file.yml@ref`. Pin the `@ref` to a tag or SHA once the pipeline is stable.
