# self-hosted_LLMs_with_docker

## Requirements

To work on this repository you need:

- [uv](https://docs.astral.sh/uv/), which installs the pinned Python tools (`uv sync --locked`).
- [Trivy](https://trivy.dev), installed on your machine, for the scan that runs before `git push`. On Ubuntu and Debian it can be installed with `apt`, see the [Trivy installation guide](https://trivy.dev/latest/getting-started/installation/). Without Trivy, push with `SKIP=trivy-fs git push`. CI runs the same scan anyway.

How to set up the hooks is described in [CONTRIBUTING.md](CONTRIBUTING.md).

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
