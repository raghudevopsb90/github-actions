# github-actions

GitHub Actions topics in teaching order, from Module 3.3 of the D90 course. Each topic builds on the ones above it and uses only what they taught.

Each topic folder holds a workflow file you can run and a README with the steps. The shared RoboShop pipeline is the reusable workflow in `.github/workflows/ci.yml` at the top of this repo.

## Topics

| # | Topic | Needs first |
|---|---|---|
| 01 | First workflow: events, jobs, steps, runners, actions | |
| 02 | Repo setup and permissions: `GITHUB_TOKEN`, environments | First workflow |
| 03 | YAML syntax: the rules that break workflows | First workflow |
| 04 | Triggers: push, pull_request, dispatch, schedule | YAML syntax |
| 05 | Environment variables, configuration variables and secrets | Triggers |
| 06 | Jobs, needs and matrix builds | Environment variables |
| 07 | Official and community actions, and pinning versions | Jobs |
| 08 | Artifacts and cache | Jobs |
| 09 | Conditionals: `if`, `always()`, `failure()` | Jobs, needs |
| 10 | Reusable workflow with AWS OIDC | Actions, secrets, permissions |
| 11 | Deploy and environments: approval gates, promotion | Reusable workflow |
| 12 | External services: service containers, CLIs | Secrets |
| 13 | Notifications and best practices | Everything above |
| 14 | Find the bug: review a broken pipeline | Everything above |

## How to run a topic

Topic workflows do not run from this repo. GitHub reads `.github/workflows/` only at the repo root, and this repo's root holds only the reusable `ci.yml`. To run a topic, copy its workflow into a learning repo of your own:

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/01-first-workflow/hello.yml .github/workflows/
git add .github/workflows && git commit -m "Add topic 01" && git push
```

Then open the **Actions** tab. Each topic's README has the commands and a few things to try.

## The reusable workflow

`.github/workflows/ci.yml` is called by every RoboShop service repo (topic 10). It has `on: workflow_call` only, so pushing to this repo does not run it.

## Runners

Topics use `ubuntu-latest` (GitHub-hosted), so they run without setup. The RoboShop pipeline uses a self-hosted runner on EC2 with Docker, Trivy, make and the AWS CLI (topics 02 and 10). The install scripts for that runner are not in this repo.

## Cleanup

Runs happen in your learning repo, not in this repo. Delete the learning repo when you are finished, or remove its workflow files.
