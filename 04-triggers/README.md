# 04 Triggers

The `on:` key lists the events that start a workflow. Filters narrow them: by branch, by changed path, by activity type.

## Events you will use most

| Event | Starts when | RoboShop use |
|---|---|---|
| `push` | commits are pushed (filter by `branches`, `branches-ignore`, `tags`, `paths`) | branch pipeline, main pipeline |
| `pull_request` | a PR is opened or updated (filter by target branch) | checks before merge |
| `workflow_dispatch` | someone clicks **Run workflow** (can take inputs) | manual redeploy |
| `schedule` | a cron time, in UTC | weekly image rescan |
| `workflow_call` | another workflow calls this one | reusable CI (topic 10) |
| `workflow_run` | another workflow finishes | follow-up jobs |

## Rules

- You cannot use `branches` and `branches-ignore` for the same event.
- `paths` skips the run when no matching file changed.
- `inputs.<name>` exists only for `workflow_dispatch` and `workflow_call`. Other events leave it empty, so use `|| 'default'` as in this file.
- `schedule` runs on the default branch only, in UTC.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/04-triggers/triggers.yml .github/workflows/
git add .github/workflows/triggers.yml && git commit -m "Add triggers workflow" && git push
```

Then try each trigger:

1. Push a change to a branch named `feature/x` that changes a file under `app/`. Does it run?
2. Push a change that touches only `README.md`. Does it run? Why not?
3. Open **Run workflow**, pick `qa`, and read the `environment=` line in the log.
4. Open a pull request into `main`. Which event does the log show?
