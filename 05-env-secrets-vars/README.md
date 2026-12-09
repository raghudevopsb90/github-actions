# 05 Environment variables, configuration variables and secrets

Three kinds of values reach a workflow:

| Kind | Set in | Read with | Visible in logs? |
|---|---|---|---|
| Environment variable | `env:` at workflow, job or step | `$NAME` in `run:`, or `env.NAME` | yes |
| Configuration variable | Settings -> Secrets and variables -> **Variables** (org, repo or environment) | `vars.NAME` | yes |
| Secret | Settings -> Secrets and variables -> **Secrets** | `secrets.NAME` | masked as `***` |

GitHub also sets defaults in every job: `GITHUB_SHA`, `GITHUB_REF_NAME`, `GITHUB_REPOSITORY`, `GITHUB_ACTOR`.

## Rules

- The closest level wins: a step's `env:` overrides a job's, which overrides the workflow's.
- Pass a secret only to the step that needs it, through `env:`. Use `"$SONAR_TOKEN"` in the script, not `${{ secrets.SONAR_TOKEN }}` inside the command text. Text inside the command can end up in logs.
- Never `echo` a secret, write it to an artifact, or send it to an untrusted action.
- Prefer no secret at all. For AWS use OIDC (topic 10).
- Put shared values at org level and environment-specific values on the environment. A prod secret is then usable only by jobs that passed the prod approval.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/05-env-secrets-vars/env-and-secrets.yml .github/workflows/
git add .github/workflows/env-and-secrets.yml && git commit -m "Add env and secrets workflow" && git push
```

## Try it

1. Run once without setting `ECR_REGISTRY` and `SONAR_TOKEN`. Read the three messages.
2. Set the variable and the secret, run again. Did the secret value appear anywhere in the log?
3. Move `SONAR_TOKEN` from the step's `env:` to the workflow's `env:`. Which steps can see it now?
