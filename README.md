# self-hosted_LLMs_with_docker

## Get started

This repository has "repo hygiene" checks: automatic checks on file format, security and secrets. They run on your machine before a commit and a push (pre-commit checks), and again on GitHub for every pull request (CI pipeline checks). Both use the same tools, so a problem that CI would find can be found and fixed on your machine first.

### Requirements

- [Git](https://git-scm.com) and a shell.
- [uv](https://docs.astral.sh/uv/), which installs the pinned Python tools (and Python itself, if needed) from `uv.lock`.
- [Trivy](https://trivy.dev), installed on your machine, for the scan that runs before `git push`. On Ubuntu and Debian it can be installed with `apt`, see the [Trivy installation guide](https://trivy.dev/latest/getting-started/installation/). Without Trivy, push with `SKIP=trivy-fs git push`. CI runs the same scan anyway.

### Set up the checks

Run these once per clone:

```bash
uv sync --locked            # creates .venv with the pinned tools
uv run pre-commit install   # installs the Git hooks (on commit and on push)
```

Run every check on every file at any time:

```bash
uv run pre-commit run --all-files
```

The first run downloads the hook tools, so it takes a few minutes. Details, and how to update the pinned versions, are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Pre-commit checks

The hooks are set up in `.pre-commit-config.yaml`. Each hook repository is pinned to a commit, so a tool cannot change under you.

| When | What is checked | Tool |
| --- | --- | --- |
| Commit | Secrets in your changes | [gitleaks](https://github.com/gitleaks/gitleaks) |
| Commit | Direct commits to `main` or `master` are blocked | [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) |
| Commit | Private keys, files over 500 kB (keeps model files out of Git), merge conflict markers, file name case clashes | [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) |
| Commit | YAML syntax, line endings, trailing whitespace and the final newline (fixed for you) | [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) |
| Commit | Python lint, security rules and format | [Ruff](https://github.com/astral-sh/ruff) |
| Commit | Docker Compose file structure, checked against the Compose specification | [check-jsonschema](https://github.com/python-jsonschema/check-jsonschema) |
| Commit | YAML and Markdown style | [yamllint](https://github.com/adrienverge/yamllint), [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) |
| Commit | GitHub Actions syntax and security | [actionlint](https://github.com/rhysd/actionlint), [zizmor](https://github.com/zizmorcore/zizmor) |
| Push | Fixable HIGH and CRITICAL vulnerabilities, misconfigurations and secrets | [Trivy](https://trivy.dev) |

If a hook changes a file, the commit stops. Check the change, add the file again with `git add`, and repeat the commit. Do not skip the hooks with `--no-verify`.

## CI pipeline checks

The workflow is `.github/workflows/ci.yml`. It runs on every pull request, on every push to `main`, every Monday (new vulnerabilities are published without any code change) and when started by hand. It repeats the checks above, and adds checks that only make sense on the server:

| Job | What it does |
| --- | --- |
| `lint` | Runs all the pre-commit hooks on all files, with the tools from `uv.lock`. zizmor runs as its own step. |
| `gitleaks` | Scans the full git history for secrets, not only the latest changes. |
| `trivy` | Scans the files for vulnerabilities, misconfigurations and secrets. Then scans every container image named in the Compose files. The job fails on a fixable HIGH or CRITICAL finding, on an image without an `@sha256:` digest, and if it finds no image. |
| `compose` | Checks that the Compose files are valid, using `.env.example`. |

The pipeline itself is hardened:

- The workflow token has no permissions by default, and each job only gets read access to the code.
- Every action is pinned to a full commit SHA, and checkout does not keep credentials.
- gitleaks and Trivy are official release binaries, checked against a SHA-256 value kept in the workflow.
- No security step may fail silently (`continue-on-error` is not used).
- Dependabot proposes updates weekly, for releases at least 7 days old.

The settings a maintainer must apply on GitHub, such as branch protection, are listed in [CONTRIBUTING.md](CONTRIBUTING.md).

## Pinned tool versions

The Git hooks and the CI pipeline use pinned versions of every tool, so that a tool cannot change under you. This table shows what is pinned, and what each release brings. How to update the pins is described in [CONTRIBUTING.md](CONTRIBUTING.md).

**Last checked: 2027-01-01.** On that date every pin was the newest release its project had published.

| Tool | Used for | Pinned | Released | What this release brings |
| --- | --- | --- | --- | --- |
| [pre-commit](https://github.com/pre-commit/pre-commit) | Runs the hooks (locked in `uv.lock`) | 4.7.0 | — | The newest version the lock file allows. |
| [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) | File hygiene and safety nets | v6.0.0 | 2025-08-09 | Needs Python 3.9+, and removes two old hooks. No newer release exists. |
| [gitleaks](https://github.com/gitleaks/gitleaks) | Secret scanning (hook and CI) | v8.30.1 | 2026-03-21 | Build and report-template maintenance. No security fix is listed. |
| [Ruff](https://github.com/astral-sh/ruff) | Python lint, security rules and format | v0.17.8 | 2026-12-17 | Rule categories are updated, and several rules are now on by default (E713, E714, PTH201, RUF021, RUF105, RUF201). |
| [yamllint](https://github.com/adrienverge/yamllint) | YAML style | v1.38.0 | 2026-01-13 | Python 3.14 support, gitignore-style `ignore` handling, and a new `quote-type: consistent` option. |
| [check-jsonschema](https://github.com/python-jsonschema/check-jsonschema) | Docker Compose structure (`check-compose-spec` hook) | 0.40.0 | 2026-11-28 | Release notes not read yet. The date comes from a third-party package page, so check both before the next update. |
| [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) | Markdown style | v0.25.0 | 2026-12-18 | A `--no-modules` option, `inherit` in overrides, and dependency updates. |
| [actionlint](https://github.com/rhysd/actionlint) | GitHub Actions syntax | v1.7.12 | 2026-03-30 | Checks `on.schedule` timezones and `environment.deployment`, and knows the `macos-26-intel` runner. |
| [zizmor](https://github.com/zizmorcore/zizmor) | GitHub Actions security | v1.34.0 | 2026-12-29 | A new `weak-keygen` audit, faster audits, and support for pre-commit configs. Fixes a crash on YAML tags and false positives in `template-injection` and `obfuscation`. |
| [Trivy](https://github.com/aquasecurity/trivy) | Vulnerabilities, misconfigurations, secrets (push and CI) | v0.77.0 | 2026-12-01 | New crypto-asset checks, and it now fails on read errors in `.trivyignore`. |
| [uv](https://github.com/astral-sh/uv) | Installs the Python tools (CI) | 0.14.0 | 2026-12-17 | A release with breaking changes, such as a content-addressed cache by default. |
| [setup-uv](https://github.com/astral-sh/setup-uv) | GitHub Action that installs uv | v10.4.2 | 2026-12-03 | Fixes a bug so that the mirror setting is respected. |
| [checkout](https://github.com/actions/checkout) | GitHub Action that checks out the code | v7.0.1 | 2026-07-20 | Hardening fixes, including escaping of values passed to `--unset`. |
| [setup-python](https://github.com/actions/setup-python) | GitHub Action that installs Python | v7.1.0 | 2026-10-22 | New `mirror` inputs, clearer errors, and dependency updates. |

Notes:

- New releases normally wait 7 days before they are adopted, in case a release is hijacked. A release that fixes a security problem or a bug that affects this repository is taken right away. zizmor v1.34.0 is one such exception, taken for its bug fixes.
- A tool can look old because its project has not released anything newer. "Pinned" and "newest" are compared on the "Last checked" date.
- Only the start of the Trivy and uv release notes was read. Read the full notes before you update them.
