# GitHub Actions — Learning Notes

Reference notes built while setting up CI for this repo. Ties back to
[`.github/workflows/ci.yml`](https://github.com/pyaephyokyaw15/github-action-in-practice/blob/main/.github/workflows/ci.yml).

## `on` vs `jobs`

- `on` = **when** the workflow runs (the trigger/event list). If none of these
  events fire, nothing else in the file ever executes.
- `jobs` = **what** runs once triggered — one or more jobs, each on its own
  fresh VM, each with a sequence of `steps`.

Analogy: `on` is the doorbell, `jobs` is what happens inside once someone
rings it.

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:   # adds a manual "Run workflow" button in the Actions tab
```

- `workflow_dispatch` **adds** a manual trigger on top of the others — it
  doesn't replace `push`/`pull_request`. Without it, the "Run workflow"
  button doesn't appear at all.
- Multiple jobs under `jobs:` run **in parallel** by default. Use `needs:` to
  force an order (see CI vs CD below).

## `pull_request.branches` is the *target* branch, not the source

`branches: [main]` under `pull_request` filters on the **base branch the PR
merges into** — not the branch you're working on. So a PR `feature-x → main`
triggers the workflow (base matches `main`), even though the code being
tested is `feature-x`.

By default `actions/checkout` on a `pull_request` event checks out a **merge
commit**: your branch merged into current `main`. So CI tests "what main
would look like after this PR merges," not the branch in isolation.

If a PR targeted a different base (e.g. `feature-x → develop`), this
workflow would not trigger at all — `develop` isn't in the `branches: [main]`
list.

## Steps: `name`, `run`, `uses`

```yaml
- name: Run tests
  run: pytest -v
```

- `name` — human-readable label shown in the Actions UI log. Purely
  cosmetic; if omitted, GitHub just displays the `run` command as the label.
- `run` — raw shell command(s) executed on the runner.
- A step is either `run` (shell command) or `uses` (a packaged action) — not
  both.
- Each `run:` step is its own shell session by default — `cd` or exported env
  vars don't carry to the *next* step unless passed via `$GITHUB_ENV` /
  `$GITHUB_OUTPUT`.
- Multi-line commands:
  ```yaml
  run: |
    echo "starting tests"
    pytest -v
  ```

## `uses:` — reusable actions

`uses: owner/repo@ref` — runs someone else's packaged, reusable logic
instead of a raw command.

### `actions/checkout@v4`

Every fresh runner VM starts **empty** — no repo files. `checkout` does the
`git clone`/checkout of the commit that triggered the run, so later steps
(install deps, lint, test) have something to work with. Almost always the
first step in a job.

- Default is a **shallow clone** (`fetch-depth: 1`, latest commit only). Add
  `with: fetch-depth: 0` if a step needs full git history (e.g. diffing
  against a previous commit).

### `actions/setup-python@v5`

```yaml
- name: Set up Python ${{ matrix.python-version }}
  uses: actions/setup-python@v5
  with:
    python-version: ${{ matrix.python-version }}
    cache: "pip"
```

- Downloads/installs the requested Python version, adds it to `PATH`.
- `with:` = the action's inputs (like function arguments) — each action
  defines its own, documented in its README/`action.yml`.
- `${{ }}` = GitHub Actions expression syntax, evaluated before the step
  runs.
- `cache: "pip"` caches dependencies keyed on a hash of `requirements.txt` —
  first run downloads fresh and saves the cache; later runs restore it if
  the file hasn't changed, speeding up `pip install`.
- `@v4` / `@v5` = pinned major version tag. Can pin an exact commit SHA for
  max reproducibility, or `@main` for bleeding edge (riskier).

## Matrix builds

```yaml
strategy:
  matrix:
    python-version: ["3.10", "3.11", "3.12"]
```

Runs the job once **per value** — here, 3 parallel job instances, each with
`matrix.python-version` set differently, each on its own fresh VM. Shows as
separate rows in the Actions UI (`test (3.10)`, `test (3.11)`, ...). Catches
"works on 3.12 but breaks on 3.10" bugs.

- **Multi-dimensional**: adding a second axis (e.g. `os:
  [ubuntu-latest, macos-latest]`) runs the full **cross product** (3 × 2 = 6
  instances).
- **`fail-fast`**: default `true` — any matrix failure cancels the rest.
  Set `false` to let all combinations finish.
- **`max-parallel`**: caps concurrent matrix jobs.
- **`include` / `exclude`**: fine-tune auto-generated combinations.

## CI vs CD

Same YAML mechanism either way — "CD" is just a job whose steps **deploy**
something (Docker image, server, static site) instead of/after testing it.
Chain them with `needs:` so deploy only runs after tests pass:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      # ... lint/test steps ...

  deploy:
    needs: test                # waits for ALL matrix instances of `test`
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production    # optional: approval gates, scoped secrets
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        run: echo "deploy steps go here (ssh, docker push, etc.)"
```

- `needs: test` — creates a dependency; turns parallel jobs into a pipeline.
- `if:` guards so deploy only fires on real pushes to `main`, not every PR.
- `environment:` — ties to GitHub Environments: manual approval gates,
  environment-scoped secrets, deployment history in the repo's
  "Environments" tab.

## The `github` context and `github.ref`

`github` is a built-in context object carrying metadata about the triggering
event (who, what branch, what commit).

- `github.ref` — full ref that triggered the run, e.g. `refs/heads/main`
  (git's full internal name for a branch).
  - `refs/heads/<branch>` — a branch
  - `refs/tags/<tag>` — a tag
  - `refs/pull/<pr-number>/merge` — a PR's merge ref (this is what
    `github.ref` is on `pull_request` events — **not** `refs/heads/<branch>`,
    even if the PR targets `main`)
- `github.ref_name` — shorthand, strips the prefix (`main` instead of
  `refs/heads/main`).
- Other useful fields: `github.actor` (who triggered it), `github.sha`
  (commit hash), `github.repository` (`owner/repo`), `github.event_name`
  (`push`, `pull_request`, `workflow_dispatch`, ...).

## GitHub Pages: static hosting only

GitHub Pages serves **static files only** (HTML/CSS/JS) from a CDN — no
server-side runtime. A Flask/Django app (or anything needing a live process)
cannot run on Pages, period.

Two deploy mechanisms:

1. **Classic/built-in** (Settings → Pages): pick a branch + folder, GitHub
   auto-republishes on every push. No workflow file needed, no build step.
2. **Actions-based**: a workflow builds the site (`npm run build`, Sphinx,
   MkDocs, Jekyll, Hugo — Python can be used *at build time* to generate
   static output) then publishes via official actions:
   ```yaml
   permissions:
     pages: write
     id-token: write

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - run: echo "build your static site here"
         - uses: actions/upload-pages-artifact@v3
           with:
             path: ./dist

     deploy:
       needs: build
       runs-on: ubuntu-latest
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       steps:
         - id: deployment
           uses: actions/deploy-pages@v4
   ```

### Deploying a real server-side app (Python backend, etc.)

Two separate concerns:

1. **Provision the server-capable platform yourself first** (Render, Fly.io,
   AWS ECS, a VM, ...) — this is what actually runs the process 24/7.
   GitHub Actions doesn't host anything long-running; the runner VM is
   destroyed after the job finishes.
2. **The `deploy` job just pushes to that platform** — build & push a Docker
   image to a registry, call the platform's deploy CLI/API
   (`flyctl deploy`, `eb deploy`), or `rsync`/SSH into a VM and restart the
   service.

Credentials (API tokens, SSH keys) go in **GitHub Secrets** (Settings →
Secrets and variables → Actions), referenced as `${{ secrets.MY_TOKEN }}` —
never hardcoded in the YAML.

Mental model: GitHub Actions = the pipeline that *triggers and pushes* a
deploy; the other platform = where the app actually *lives and runs*. Pages
is the one exception where GitHub is both, only because it's static-only.

## Scoping triggers with `paths`

By default, `push`/`pull_request` triggers fire on **every** matching commit,
regardless of which files actually changed — so a docs-only commit still
reruns the full test matrix, and an app-code commit still rebuilds the docs
site. `paths` (and its inverse, `paths-ignore`) narrows that:

```yaml
on:
  push:
    branches: [main]
    paths:
      - "docs/**"
      - "mkdocs.yml"
      - "requirements-docs.txt"
      - ".github/workflows/pages.yml"
```

The workflow only runs if at least one changed file matches one of these
globs. Including the workflow file's own path is a common convention — so
edits to the workflow itself still get exercised, even if no other tracked
file changed.

## This repo's current `ci.yml`

- Triggers: push to `main`, PR into `main`, manual dispatch — scoped via
  `paths` to app-code changes only (`calc.py`, `test_calc.py`,
  `requirements.txt`, `ci.yml` itself).
- One job (`test`), matrixed across Python 3.10/3.11/3.12 → 3 parallel
  instances.
- Steps: checkout → setup-python (with pip cache) → `pip install -r
  requirements.txt` → `flake8` lint → `pytest -v`.

## This repo's `pages.yml`

- Triggers: push to `main` (scoped via `paths` to `docs/**`, `mkdocs.yml`,
  `requirements-docs.txt`, `pages.yml` itself), plus manual dispatch.
- `build` job: checkout → setup-python → `mkdocs build --strict` →
  `configure-pages` → `upload-pages-artifact`.
- `deploy` job (`needs: build`): `deploy-pages`, publishing to GitHub
  Pages. Uses the `github-pages` environment and `id-token: write` /
  `pages: write` permissions for OIDC-based publishing.

## Check runs attach to a commit SHA, not to a PR

`pull_request.branches` filters (and `push.branches`) are evaluated **once**,
at the moment the triggering event fires — GitHub does not re-check the
filter later if the PR's base changes afterward. Two easy-to-hit points of
confusion follow from this:

**1. A PR's Checks tab can show runs it never triggered.**
Workflow runs are recorded against a **commit SHA**, and the GitHub UI shows
"whatever check runs exist for this commit" on every open PR that currently
points at that commit — regardless of which PR (or which base branch) was
open when the run actually fired. So if branch `feature` has an open PR into
`main` (which legitimately triggers CI) and you *also* open a second PR from
the same `feature` branch into some other base, that second PR will display
the exact same check results, even though its own `opened` event never
matched the `branches: [main]` filter and never queued a run of its own.

Closing the original PR doesn't erase this — the checks stay attached to the
commit and simply reattribute their display to whichever open PR still
shares that SHA.

**2. The only way to get a genuinely check-free PR against a non-matching
base is a fresh commit** — one that has never been the HEAD of a PR whose
base matched the filter. Editing the PR's base field doesn't retroactively
add or remove any checks; only new events (`opened`, `synchronize`,
`reopened` by default) can queue new runs, and each new event still goes
through the same `branches`/`paths` filter check independently.

**How to verify this for real, instead of guessing from the UI:** GitHub's
REST API exposes exactly this, and works unauthenticated for public repos:

```bash
# A PR's base/head branch and head commit SHA
curl -s "https://api.github.com/repos/<owner>/<repo>/pulls/<number>"

# Every workflow run for a given commit, including which PRs
# (and their base branches) are currently associated with it
curl -s "https://api.github.com/repos/<owner>/<repo>/actions/runs?head_sha=<sha>"
```

The `pull_requests` array on a workflow run lists every currently-open PR
sharing that commit's branch — cross-referencing `total_count` (how many
runs actually exist for a SHA) against a PR's displayed checks is what
proves whether a given PR's *own* event triggered anything, versus it just
inheriting a pre-existing result. `gh` (GitHub CLI) wraps the same API more
conveniently (`gh pr view <n> --json baseRefName,headRefOid`,
`gh api repos/<owner>/<repo>/actions/runs?head_sha=<sha>`) if installed and
authenticated.
