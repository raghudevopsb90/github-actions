# 01 First workflow

Learn the building blocks: **workflow**, **event**, **job**, **step**, **runner**, **action**.

## Concepts

- A workflow is a YAML file in `.github/workflows/`.
- An event (here `push`) starts it.
- A job runs on one runner. Steps inside a job run in order.
- `uses:` calls an action (`actions/checkout` clones the repo). `run:` runs a shell command.
- `${{ ... }}` is an expression, evaluated before the step runs.

## Run it

Use a learning repo of your own (for example `learn-github-actions`). Topic files do not run from this repo.

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/01-first-workflow/hello.yml .github/workflows/
git add .github/workflows/hello.yml
git commit -m "Add hello workflow"
git push
```

Open the **Actions** tab. Before you open the run, write down what each step should print. Then compare.

## Check

- The `ls -la` step lists `.github` only if the repo has it. Why does the checkout step matter?
- Change `on: [push]` to `on: workflow_dispatch` and push again. Does the run still start on push? How do you start it now?
