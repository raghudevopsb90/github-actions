# 12 Integrating external services

A real pipeline talks to other systems. Four ways to connect:

1. **A vendor action** (SonarQube, Snyk, Slack, Jira): configure it with inputs and a secret. Check its README for the real input names.
2. **The tool's CLI** in a `run:` step, installed on the runner. The RoboShop runner image includes the SonarQube scanner, Trivy, Helm and the Argo CD CLI, and the Makefiles call them.
3. **OIDC** for clouds (AWS, Azure, GCP) and HashiCorp Vault: no long-lived credentials are stored.
4. **Service containers**: a database or cache started next to the job, for integration tests.

## Concepts in `services.yml`

- `services:` starts a container. The job reaches it on `localhost` at the mapped port. The job waits for the container to start, but not necessarily for the server inside it to accept connections, which is why the file polls the port.
- The scanner reads its token from `env:` on the step, not from the command text.
- `command -v` checks the tool exists before calling it, so the workflow works on a runner without it.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/12-external-services/services.yml .github/workflows/
git add .github/workflows/services.yml && git commit -m "Add external services workflow" && git push
```

## Try it

1. Remove the polling loop. Does the test step still connect on the first try? Run it several times.
2. Change the image to a tag that does not exist. Where does the job fail?
3. Add a `SONAR_TOKEN` secret. Confirm the scanner step runs only if the CLI is installed.
