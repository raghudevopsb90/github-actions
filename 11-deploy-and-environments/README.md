# 11 Deploy and environments

Deployment jobs need three things: an **environment** with an approval gate, the **right credentials** (from OIDC, not stored keys), and a **promotion order** (`needs:`).

## Concepts

- `environment: qa` makes the job wait for required reviewers. Its environment secrets and variables are visible only to jobs that use that environment.
- Promote the same image through each environment: the tag is the git SHA built once in topic 10, never rebuilt per environment.
- To reach EKS from a job, run `aws eks update-kubeconfig --name <cluster>` after OIDC, and make sure the IAM role has an EKS access entry.
- The RoboShop pipeline hands the final apply to Argo CD (Module 9): the job updates the desired image tag in Git, and Argo CD syncs the cluster.

## Run it

This file uses `make deploy`, which the sample Makefile in topic 10 does not define yet. Add a target for your environment, or read it as a pattern.

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/11-deploy-and-environments/deploy.yml .github/workflows/
git add .github/workflows/deploy.yml && git commit -m "Add deploy workflow" && git push
```

## Try it

1. Set a required reviewer on `qa`. Start a run. Where does it stop, and who can approve?
2. Make `deploy-qa` fail. Does `deploy-prod` start? Why not?
3. Put `AWS_ROLE_ARN` on the `prod` environment instead of the repo. Why is that safer for production?
