# 13 Notifications and best practices

A failed pipeline nobody notices is the same as no pipeline. GitHub emails the person who triggered a failed run. Teams also post results to chat. Then apply the practices below to every workflow.

## Practices

- **Least privilege:** `permissions:` per job. The repo default should be read only.
- **No long-lived cloud keys:** OIDC for AWS.
- **Pin actions:** a major version at least; a full commit SHA for third-party actions.
- **Reuse, do not copy:** one reusable workflow, called by every service.
- **Timeouts:** `timeout-minutes` on every job, so a hung job does not hold a runner for six hours (the default).
- **Concurrency:** `concurrency` with `cancel-in-progress: true` so a newer push cancels an outdated run.
- **Fail fast:** lint and unit tests before slow steps. Scan before push.
- **Traceable artifacts:** tag images with the commit SHA, never only `latest`.
- **Approval gates:** environments for QA, UAT and prod (topic 11).
- **Keep runners safe:** self-hosted runners only for private repos, patched, with no stored credentials.

## Concepts in `notify.yml`

- `if: always()` on `notify` makes it run after a failed build. Read the result with `needs.build.result`.
- The webhook URL is a secret. The script checks it is set and does not print it.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/13-notifications-and-best-practices/notify.yml .github/workflows/
git add .github/workflows/notify.yml && git commit -m "Add notify workflow" && git push
```

## Try it

1. Push two commits in quick succession to `main`. Which run is cancelled?
2. Remove `timeout-minutes` from `build`, then add `sleep 3600` to it. What happens? Put the timeout back and run it again.
3. Set `SLACK_WEBHOOK_URL` to a test webhook. Make `build` fail. Does `notify` still post?
