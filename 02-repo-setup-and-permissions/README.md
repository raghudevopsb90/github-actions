# 02 Repo setup and permissions

Before a pipeline can run safely, the repo needs the right settings. This topic covers the settings and the `permissions:` key that controls what each job may do with `GITHUB_TOKEN`.

## Concepts

- **Actions settings** (Settings -> Actions -> General): which actions are allowed, and the default `GITHUB_TOKEN` permission. Choose **Read repository contents**.
- **`permissions:`** in the workflow or in a job overrides that default. Grant only what the job needs.
- **Environments** (Settings -> Environments): `dev`, `qa`, `uat`, `prod`. Required reviewers on `qa`, `uat` and `prod` make the run wait for approval.
- **Runners:** topics here use `ubuntu-latest` (GitHub-hosted). The RoboShop pipeline uses a self-hosted runner on EC2 (topic 10). The install scripts for that runner are not in this repo.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/02-repo-setup-and-permissions/permissions.yml .github/workflows/
git add .github/workflows/permissions.yml && git commit -m "Add permissions workflow" && git push
```

Start it from **Actions -> 02 Permissions and environment gate -> Run workflow**.

## Try it

1. Remove the `permissions:` block at the top. What does the default of your repo allow?
2. Add `required reviewers` to the `dev` environment. Run again. Where does the run wait?
3. Why does `deploy-dev` have its own `environment:` instead of a secret?

> **Note:** Do not attach a self-hosted runner to a public repo that accepts pull requests from strangers. Their workflow code would run on your machine.
