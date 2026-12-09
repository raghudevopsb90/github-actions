# 03 YAML syntax

Workflows are YAML. Most failed workflows fail because of indentation, quoting or a wrong key, not because of the commands.

## Rules

- Indent with **spaces**, never tabs. Two spaces per level.
- `key: value` makes a map. `- ` at the start of a line makes a list item.
- A colon followed by a space inside a plain value breaks parsing. `run: echo "Status: done"` is an error. Quote the whole value with single quotes: `run: 'echo "Status: done"'`.
- `|` starts a multi-line block. Each line is one command.
- `#` starts a comment.
- The main keys: `name`, `on`, `env`, `jobs`, and inside a job `runs-on`, `needs`, `if`, `steps`.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/03-yaml-syntax/syntax.yml .github/workflows/
git add .github/workflows/syntax.yml && git commit -m "Add syntax workflow" && git push
```

Run it from the Actions tab (it uses `workflow_dispatch`).

## Check before you push

- Use an editor with a YAML or GitHub Actions extension. It highlights indentation errors.
- `actionlint .github/workflows/*.yml` catches wrong keys, bad expressions and shell problems. Install it from https://github.com/rhysd/actionlint.

## Try it

1. Change `run: 'echo "Status: done"'` to `run: echo "Status: done"` (no outer quotes). Check the file with a YAML parser or push it. Which line does the error point to?
2. Replace the two spaces under `steps:` with a tab. What error do you get?
