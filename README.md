# ci-github-actions-demo

[![CI](https://github.com/yuraodegov/ci-github-actions-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/yuraodegov/ci-github-actions-demo/actions/workflows/ci.yml)
[![Scheduled build](https://github.com/yuraodegov/ci-github-actions-demo/actions/workflows/scheduled.yml/badge.svg)](https://github.com/yuraodegov/ci-github-actions-demo/actions/workflows/scheduled.yml)

DevOps Experts course - home assignment on Continuous Integration with GitHub Actions.

## Repository content

| Path | Purpose |
|------|---------|
| `main.py` | Two simple functions: `add(a, b)` and `is_even(n)` |
| `test_main.py` | 5 unit tests for them (standard `unittest` framework) |
| `requirements.txt` | Dependencies (none - `unittest` is part of the standard library) |
| `.github/workflows/ci.yml` | CI workflow - Tasks 1, 2 and 4 |
| `.github/workflows/scheduled.yml` | Scheduled workflow - Task 3 |

## Workflows

### `ci.yml` - CI (Tasks 1, 2, 4)

Trigger: every `push` to the `main` branch.

| Job | Runner | What it does |
|-----|--------|--------------|
| `hello` (Task 1) | `ubuntu-latest` | Checks out the code and prints `Hello, CI with GitHub Actions!` |
| `test` (Tasks 2 + 4) | `ubuntu-22.04` | Matrix build: for each Python version **3.7, 3.8, 3.9, 3.10** - check out, set up Python, install dependencies, run `python -m unittest discover -v` |

The two jobs run in parallel; the matrix creates 4 more parallel jobs, one per Python
version. `fail-fast: false` lets every version finish even if one of them fails, so the
result of each version is visible.

### `scheduled.yml` - Scheduled build (Task 3)

Triggers:
- `schedule` with cron `0 0 * * *` - every day at 00:00 **UTC**
  (fields: minute, hour, day of month, month, day of week);
- `workflow_dispatch` - a manual **Run workflow** button in the Actions tab, used to test
  the workflow without waiting for midnight.

It checks out the code and prints `Scheduled build completed successfully!` together
with the event that triggered it (`schedule` or `workflow_dispatch`).

Notes: scheduled workflows run only from the default branch, and GitHub may start them
a few minutes late at busy times (midnight UTC is one of them).

## Decisions and issues found

- **Action versions.** The assignment hints at `actions/checkout@v3` and
  `actions/setup-python@v4`. They run on Node.js versions that GitHub no longer supports
  and produce deprecation warnings, so the current `actions/checkout@v5` and
  `actions/setup-python@v6` are used. The inputs are the same.
- **Pinned runner for the tests.** The first Task 2 run failed:
  `The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`.
  `ubuntu-latest` had moved to Ubuntu 26.04, and the
  [python-versions manifest](https://github.com/actions/python-versions/blob/main/versions-manifest.json)
  has no 3.9 build for it (3.9 is end-of-life). Builds per Ubuntu version:

  | Python | 22.04 | 24.04 | 26.04 |
  |--------|-------|-------|-------|
  | 3.7    | yes   | no    | no    |
  | 3.8    | yes   | yes   | no    |
  | 3.9    | yes   | yes   | no    |
  | 3.10   | yes   | yes   | yes   |

  Only Ubuntu 22.04 has all four versions, so the `test` job runs on `ubuntu-22.04`.
  Lesson: `*-latest` labels can change under you; pin the runner when the job depends on it.
- **Quoted versions in the matrix.** `"3.10"` must be a string: unquoted YAML reads
  `3.10` as the number `3.1`.

## Run the tests locally

```bash
python3 -m unittest discover -v
```
