# 09 Conditionals

`if:` decides whether a job or a step runs. Inside `if:` you can leave out `${{ }}`.

## Useful conditions

- Branch or event: `github.ref == 'refs/heads/main'`, `github.event_name == 'pull_request'`.
- Inputs: `inputs.app_type == 'java'` (the RoboShop pattern: one reusable workflow serving several languages).
- Status functions: `success()` (the default), `failure()`, `always()`, `cancelled()`.
- Results of earlier jobs: `needs.build.result == 'success'`.

## Rule to remember

A skipped job skips every job that `needs` it, unless that job uses `always()` or checks the results itself. That is why `notify` in this file uses `if: always()`.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/09-conditionals/conditionals.yml .github/workflows/
git add .github/workflows/conditionals.yml && git commit -m "Add conditionals workflow" && git push
```

`push` runs it on the `main` branch; `workflow_dispatch` runs it by hand.

## Try it

1. Push to a branch other than `main`. Which jobs are skipped? Does `notify` still run?
2. Run from the Actions tab with the `fail` input set to `true`. What do `build`, `deploy-dev` and `notify` show? `deploy-dev` is skipped because it needs `build`. Which job still reports, and why?
