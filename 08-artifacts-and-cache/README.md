# 08 Artifacts and cache

Each job starts on a clean runner, so jobs do not share files.

- **Artifacts** pass output between jobs (or download it from the run page). Use them for build output, test reports and coverage. They are temporary: images go to a registry, packages to a package store.
- **Cache** keeps dependency folders (`~/.npm`, `~/.m2`) between runs. The key changes when a lock file changes. A cache miss must not break the build.

## Run it

```bash
cd learn-github-actions
mkdir -p .github/workflows
cp <path-to>/github-actions/08-artifacts-and-cache/artifacts.yml .github/workflows/
git add .github/workflows/artifacts.yml && git commit -m "Add artifacts workflow" && git push
```

## Try it

1. In the `report` job, remove `needs: test`. What happens? Why?
2. Run the workflow twice. Does the `cached-build` job print a cache hit in its log? Look for "Cache restored".
3. Download the `cart-coverage` artifact from the run page. What is inside?
