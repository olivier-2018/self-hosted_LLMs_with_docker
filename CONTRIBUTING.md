# Contributing

## Set up the checks on your machine

The repository checks your changes with [pre-commit](https://pre-commit.com) before they are committed or pushed. CI runs the same checks, so installing the hooks saves you a failed build.

The tools are managed with [uv](https://docs.astral.sh/uv/). `pyproject.toml` names the Python version and the tool, and `uv.lock` pins every package with a hash. Run these once per clone:

```bash
uv sync --locked           # creates .venv with the pinned tools, and Python 3.13 if needed
uv run pre-commit install   # installs the Git hooks
```

Run all checks on all files at any time:

```bash
uv run pre-commit run --all-files
```

Without uv, this works but is not recommended: it ignores the lock file, so nothing is pinned and no package hashes are checked:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install pre-commit
.venv/bin/pre-commit install
```

Install [Trivy](https://trivy.dev) as well if you want the scan that runs before `git push`. Without it, push with `SKIP=trivy-fs git push`. CI scans anyway.

## What is checked

| Where | Check | Tool |
| --- | --- | --- |
| Commit | Secrets in your changes | gitleaks |
| Commit | Private keys, large files (over 500 kB), merge markers, line endings | pre-commit-hooks |
| Commit | Direct commits to `main` are blocked | pre-commit-hooks |
| Commit | Python lint, security rules and format | Ruff |
| Commit | YAML and Markdown style | yamllint, markdownlint |
| Commit | GitHub Actions syntax and security | actionlint, zizmor |
| Push | Vulnerabilities, misconfigurations and secrets | Trivy |
| CI | All of the above, plus the full git history for secrets, the container images named in the Compose files, and the Compose files themselves | as above |

CI also runs every Monday, because new vulnerabilities are published without any code change. GitHub pauses scheduled workflows after 60 days without activity in the repository, so start the workflow by hand from time to time if it gets quiet.

## Rules

- Never commit a secret. If one is committed by mistake, treat it as leaked: rotate it first, then remove it from the history.
- Do not skip hooks with `--no-verify`, and do not add `continue-on-error` to a security step.
- A Trivy finding you accept goes in `.trivyignore`, with a reason and an expiry date.
- Changes to `.github/` need a review by a maintainer.

## Updating the pinned versions

Everything is pinned so that a tool cannot change under you. Dependabot opens weekly PRs for most of it, for releases at least 7 days old. Check what it changed before you merge.

The 7-day wait is a default, not a rule against fixes. Take a release right away if it fixes a published vulnerability or a bug that affects this repository. Dependabot already does this for security updates. Before you do, check that the release comes from the project's own repository or registry page, read its notes, and say in the PR that the wait was skipped and why. For a Python package, bypass the wait for that one package, for example: `uv lock --upgrade-package <name> --exclude-newer-package <name>=<current date and time>`.

| What | How to update |
| --- | --- |
| Python packages (`uv.lock`) | `uv lock --upgrade`. Never edit `uv.lock` by hand |
| Pre-commit hooks | `uv run pre-commit autoupdate --freeze` (keeps full commit hashes) |
| GitHub Actions | Edit the hash and the version comment together. Take the hash from the action's own repository, for example `git ls-remote --tags https://github.com/actions/checkout` |
| uv in CI | Change `version` in the `setup-uv` step of `.github/workflows/ci.yml` |
| gitleaks and Trivy in CI | Change the version in `.github/workflows/ci.yml`, download the release, compare its SHA-256 with the `checksums.txt` file published with the release, and put the checksum in the workflow. Update the gitleaks hook in `.pre-commit-config.yaml` too. Dependabot cannot do this for you, so check these two and uv about once a month, and at once when a security fix is announced. Trivy also publishes signatures, which you can verify the first time you pin a version |
| Version table | Update the table in `README.md` in the same PR, and its "Last checked" date |

## Repository settings (maintainers)

These cannot be set from a file in the repository. In GitHub, under Settings:

- Branches: protect `main`. Require a pull request, the four CI checks to pass, up-to-date branches and resolved conversations. Block force pushes and deletion, and apply the rules to administrators. Also require review from Code Owners (see `.github/CODEOWNERS`): the scanner settings, such as `.trivyignore`, can otherwise be weakened in a PR without touching the workflow. As the only maintainer you cannot approve your own PR, so add a second reviewer or keep this rule off until you have one.
- Code security: enable Dependabot alerts and security updates, secret scanning with push protection, and private vulnerability reporting.
- Actions: set the default workflow token to read-only, allow only the actions CI uses (`actions/*` and `astral-sh/setup-uv`), and turn on "Require actions to be pinned to a full-length commit SHA", which makes GitHub refuse any workflow that uses a tag instead.
