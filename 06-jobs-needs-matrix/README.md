# 06 Jobs, needs and matrix

Jobs run **in parallel** by default, each on its own runner. `needs:` makes a job wait. A job runs only if every job it needs succeeded.

## Concepts

- Total pipeline time is the longest path through `needs`, not the sum of all jobs.
- Each job starts with a clean workspace. Every job that reads code needs its own `actions/checkout`.
- `strategy.matrix` creates one job per value combination. `fail-fast: false` keeps the other jobs running when one fails.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/06-jobs-needs-matrix/jobs.yml .github/workflows/
git add .github/workflows/jobs.yml && git commit -m "Add jobs workflow" && git push
```

Run it from the Actions tab and open the graph view.

## Try it

1. Which jobs start at the same time? Check the timestamps in the graph.
2. Make `unit-test` fail (add `exit 1` to its step). Which jobs still run? Which are skipped?
3. Remove `fail-fast: false`, make one matrix entry fail, and see what happens to the other matrix jobs.
4. Add `node: ["20"]` to the matrix. How many jobs run now?
