# 07 Actions and versions

An **action** is a reusable step published in a repo. You call it with `uses: owner/repo@version` and pass inputs with `with:`.

## Kinds of action

- **Official** (`actions/...`): `checkout`, `setup-node`, `setup-python`, `setup-java`, `upload-artifact`, `download-artifact`, `cache`.
- **Vendor** (published by the tool's company): `aws-actions/configure-aws-credentials`, `aws-actions/amazon-ecr-login`, `docker/build-push-action`, `hashicorp/setup-terraform`.
- **Community** (anyone can publish on the GitHub Marketplace). Treat these with the most care.

## Rules

- An action runs with your job's permissions and sees the secrets you pass to it. Treat it like a dependency.
- Read the action's README and `action.yml` for real inputs. AI tools often invent input names.
- Pin versions. `@v5` follows the latest v5 release. A full commit SHA is safest, because whoever controls the repo can move a tag.
- Let Dependabot keep pinned versions current.
- A plain `run:` command you understand is often the safest choice.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/07-actions-and-versions/setup-node.yml .github/workflows/
git add .github/workflows/setup-node.yml && git commit -m "Add actions workflow" && git push
```

## Try it

1. Change `node-version` to `"22"` and check the log. Which input did the change?
2. Change `actions/setup-node@v5` to `@v99`. What error do you get? Why does a tag need to exist?
3. Look up `actions/setup-node` on GitHub. Which inputs does it list that this file does not use? Find `cache`.
