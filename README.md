# migracheck — Database Migration Risk Analysis for GitHub Actions

> Catch risky Aurora MySQL migrations **before they merge**. migracheck analyzes your
> Flyway and Liquibase scripts against your production schema and fails the check when a
> migration could lock a table, stall replication, or block rollback.

A single bad `ALTER TABLE` can take a database down for minutes — locking writes, backing up
connections, and cascading into an outage. migracheck reads each migration the way an expert
Aurora DBA would: it classifies every statement, checks it against your real table sizes and
foreign keys, and flags the operations that are unsafe at scale **as a pull-request check**.

## What it does

- 🔒 **Locking analysis** — detects `ALTER`s that hold metadata or table locks (and where Aurora's `INSTANT`/`INPLACE` algorithms *won't* save you, including version-specific bugs).
- 🔁 **Replication risk** — flags long-running DML and schema changes that lag read replicas.
- ↩️ **Rollback safety** — surfaces destructive or irreversible changes.
- 📊 **Schema-aware** — scores risk against your production metadata (row counts, indexes, inbound FKs), not generic rules of thumb.
- 💬 **PR-native** — posts a findings report as a check run + PR comment, and fails the build on the severities you choose.

## Quick start

1. Create a project and an API key at **[app.migracheck.app](https://app.migracheck.app)**.
2. Add the key as a repository secret named `MIGRACHECK_API_KEY`
   (*Settings → Secrets and variables → Actions*).
3. Add a workflow:

```yaml
name: Migration risk check
on:
  pull_request:
    paths:
      - 'db/migration/**'

permissions:
  contents: read
  pull-requests: write   # post the report as a PR comment
  checks: write          # publish a check run

jobs:
  migracheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: beachygreg/migracheck-action@v1
        with:
          project-id: "42"
          script: db/migration/V5__add_index.sql
          api-key: ${{ secrets.MIGRACHECK_API_KEY }}
```

> Pin to a released tag (`@v1`) rather than `main`.

## Analyzing every changed migration in a PR

Use a `git diff` to discover changed files and a matrix to fan out one job per migration:

```yaml
jobs:
  detect:
    runs-on: ubuntu-latest
    outputs:
      files: ${{ steps.changed.outputs.files }}
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - id: changed
        run: |
          set -euo pipefail
          git fetch origin "$GITHUB_BASE_REF" --depth=1 || true
          mapfile -t files < <(git diff --name-only --diff-filter=AM \
            "origin/$GITHUB_BASE_REF...HEAD" -- 'db/migration/*.sql')
          json=$(printf '%s\n' "${files[@]}" | jq -R . | jq -sc .)
          echo "files=${json:-[]}" >> "$GITHUB_OUTPUT"

  analyze:
    needs: detect
    if: needs.detect.outputs.files != '[]'
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        file: ${{ fromJson(needs.detect.outputs.files) }}
    steps:
      - uses: actions/checkout@v4
      - uses: beachygreg/migracheck-action@v1
        with:
          project-id: "42"
          script: ${{ matrix.file }}
          api-key: ${{ secrets.MIGRACHECK_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `project-id` | ✅ | — | migracheck project ID (from the web UI). |
| `script` | ✅ | — | Path to the migration script to analyze. |
| `api-key` | ✅ | — | migracheck API key. Pass via `secrets.MIGRACHECK_API_KEY`. |
| `fail-on` | | `critical,high` | Comma-separated severities that fail the check (`critical,high,medium`). |
| `migration-tool` | | `flyway` | Migration tool — `flyway` or `liquibase`. |
| `aurora-version` | | `8.0.28` | Target Aurora MySQL version (e.g. `8.0.28`, `3.04.0`). |
| `replica-count` | | `1` | Number of read replicas — used to assess replication lag risk. |
| `version` | | `latest` | migracheck CLI version to install (e.g. `v0.5.0`). |

## Severity levels

migracheck assigns each finding a severity. By default the check **fails on `critical` and `high`**
and passes (with an advisory report) on `medium` and below. Tune the gate with `fail-on` — e.g.
`fail-on: critical` for a soft rollout, or `fail-on: critical,high,medium` to be strict.

## Also available for GitLab CI

Same engine, as a CI/CD Catalog component:
`gitlab.com/migracheck/gitlab-component/analyze@~latest` —
see [the catalog listing](https://gitlab.com/explore/catalog/migracheck/gitlab-component).

## Links

- 🌐 **Web app:** https://app.migracheck.app
- 📚 **Docs:** https://app.migracheck.app/docs/github-action

## License

MIT
