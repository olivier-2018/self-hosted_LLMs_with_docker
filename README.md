# Self-hosted LLMs with Docker

Run large language models (LLMs) on your own machine with [Ollama](https://ollama.com) in a Docker container. It works on a plain CPU and, with one extra file, on an NVIDIA GPU.

Automatic checks on file format, security and secrets protect the repository. If you want to contribute, see [Repository checks](#repository-checks).

## What is Ollama?

Ollama is an open-source tool that downloads and runs open-weight language models, such as Llama, Mistral, Qwen or Gemma. It serves them over an HTTP API on port `11434`, which your scripts and applications can call.

With local models, your prompts and the answers stay on your machine. You need an internet connection to download the image and the models. Each model has its own licence, so check it before you use one.

## Repository layout

| Path | Purpose |
| --- | --- |
| [docker-compose.yaml](docker-compose.yaml) | The Ollama service, CPU only |
| [docker-compose.gpu.yaml](docker-compose.gpu.yaml) | Override that adds NVIDIA GPU access |
| [ollama-storage/](ollama-storage/) | Downloaded models and Ollama's key pair. Its contents are ignored by Git |
| [.pre-commit-config.yaml](.pre-commit-config.yaml) | The Git hooks that check your changes before a commit and a push |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | The CI pipeline that repeats those checks on GitHub |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to set up the checks, and how to update the pinned tool versions |

## Requirements

- Linux, or Windows with WSL2
- Docker with the Compose plugin (`docker compose version`)
- Enough disk space for the image and models. A model takes from under 1 GB to tens of GB
- Enough memory for the model. As a rough guide from the Ollama project: 8 GB of RAM for 7B models, 16 GB for 13B, 32 GB for 33B
- For GPU use only: an NVIDIA GPU, its driver, and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

## Quick start

Run these commands from the repository root.

### 1. Start Ollama

On a machine **without** a GPU:

```bash
docker compose up -d
```

On a machine **with** an NVIDIA GPU:

```bash
docker compose -f docker-compose.yaml -f docker-compose.gpu.yaml up -d
```

### 2. Download a model

This example is a small model (about 1.3 GB) that runs on a CPU:

```bash
docker compose exec ollama ollama pull llama3.2:1b
```

Other models are listed in the [Ollama library](https://ollama.com/library).

### 3. Chat with it

```bash
docker compose exec ollama ollama run llama3.2:1b
```

Type `/bye` to leave.

## Models for a CPU-only machine with up to 16 GB RAM

*Last researched: 20 December 2026. New models appear often, so check the [Ollama library](https://ollama.com/library) for changes.*

**Start with `qwen3.5:4b`.** It is a good balance of quality and speed on a CPU. Move up to `qwen3.5:9b` for better answers, or down to `lfm3:1.7b` for faster ones.

| Model | Download | Why pick it | Measured CPU speed (tokens/s) |
| --- | --- | --- | --- |
| `lfm3:1.7b` | 1.1–1.7 GB | Very light and fast, for simple tasks. One of the newest small models | 13.4 ¹ |
| `granite4.2:3b` | 2.2 GB | Scored highest of the small models in one test ¹. Apache 2.0 licence | 7.0 ¹ |
| `qwen3.5:4b` | 3.3–4.0 GB | **Recommended default.** Also reads images | 15.7 ² / 4.2 ³ |
| `gemma4:e2b` | 4.6–7.5 GB | Good answers at moderate speed. Also reads images | 7.1 ³ |
| `lfm2.5:8b` | 5.2 GB | Built for tool calling on consumer hardware | Not found |
| `granite4.2:8b` | 5.3 GB | Larger Granite model. Apache 2.0 licence | Not found |
| `qwen3.5:9b` | 6.6–7.6 GB | **Best quality for everyday use.** Also reads images | 8.7 ² |
| `gemma4:e4b` | 6.6–9.5 GB | Strong answers, but slow. Also reads images | 3.9 ³ |

Speeds come from third-party tests on different machines, so only compare figures with the same number. We have not reproduced them.

1. [Second Talent](https://www.secondtalent.com/resources/best-small-language-models-slms-with-open-source-development/): laptop with an Intel i7-1260P and 16 GB RAM, using Ollama
2. [Van de Blaak](https://www.vandeblaak.com/blog/lokaal-ai-model-laptop/?lang=en): high-end laptop with an Intel i9-13980HX and 16 GB RAM, GPU switched off, using Ollama
3. [AI Tool Labs](https://aitoollabs.dev/posts/best-small-llm-for-cpu/): old 2-core Intel i5-7200U laptop, using llama.cpp

### Tips for CPU use

- **Turn thinking off** for quick answers. Some models, including Qwen3.5, reason at length before they reply, which can take minutes on a CPU. In `ollama run`, type `/set nothink`. In API calls to `/api/generate` or `/api/chat`, add `"think": false`.
- **Leave memory free.** A model needs RAM beyond its file, and more as the context grows. On a 16 GB machine, stay with models under about 8 GB, and on an 8 GB machine, under about 4 GB.
- **Under WSL2**, Linux only gets part of the PC's RAM by default. Check with `free -h`, and raise the limit in `.wslconfig` if needed.

### Also worth knowing

- [`bonsai-2`](https://ollama.com/library/bonsai-2) is a recent family with a compact format: its 9B model is a 3.2 GB download and its 27B model 8.3 GB. We found no CPU test of it, so try it before you rely on it.
- The newest large releases do not fit in 16 GB: for example `qwen4` (37 GB) and `mistral-5-nano` (53 GB).

## Example prompts

Pass a prompt on the command line to get one answer, or type it in a chat session:

```bash
docker compose exec ollama ollama run qwen3.5:4b --think=false "Explain Docker volumes in two sentences."
```

| Task | Prompt |
| --- | --- |
| Explain | `Explain what a REST API is to a beginner, in three sentences.` |
| Summarise | `Summarise this text in three bullet points: <paste text>` |
| Rewrite | `Rewrite this email to be polite and concise: <paste email>` |
| Proofread | `Fix the spelling and grammar, and change nothing else: <paste text>` |
| Translate | `Translate into French: The meeting is moved to Friday morning.` |
| Write code | `Write a Python function that checks whether a string is a palindrome.` |
| Explain an error | `What does this error mean, and how do I fix it? <paste error>` |
| Shell help | `Give the Linux command that lists the 10 largest files in a folder.` |
| Extract data | `Extract the name, date and amount from this text as JSON: <paste text>` |
| Classify | `Is this review positive, negative or neutral? Answer with one word: <paste review>` |
| Brainstorm | `Suggest five names for a home server project.` |

Short, specific prompts work best with small models: say what you want, in which format and how long. Check facts, code and commands before you rely on them.

## Using the API

The API is available on the host at `http://127.0.0.1:11434`.

List the downloaded models:

```bash
curl http://127.0.0.1:11434/api/tags
```

Generate a completion:

```bash
curl http://127.0.0.1:11434/api/generate -d '{
  "model": "llama3.2:1b",
  "prompt": "Explain Docker in one sentence.",
  "stream": false
}'
```

Ollama also offers an OpenAI-compatible API, so many existing clients work if you set their base URL to `http://127.0.0.1:11434/v1`:

```bash
curl http://127.0.0.1:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2:1b",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

See the [API documentation](https://github.com/ollama/ollama/blob/main/docs/api.md) for all endpoints.

## Configuration

### Local settings

Docker Compose reads a `.env` file in the repository root. Git ignores it. To create one with the defaults, run `cp .env.example .env`. All of these variables are optional:

| Variable | Default | Purpose |
| --- | --- | --- |
| `OLLAMA_UID` | `1000` | User ID the container runs as |
| `OLLAMA_GID` | `1000` | Group ID the container runs as |
| `COMPOSE_FILE` | `docker-compose.yaml` | Which Compose files to load |

Check your IDs with `id`. If they are not `1000`, set both, so that the container can write to `ollama-storage/`.

On a GPU machine, add this line to `.env` so that a plain `docker compose up -d` uses the GPU:

```bash
COMPOSE_FILE=docker-compose.yaml:docker-compose.gpu.yaml
```

### Ollama server settings

To tune the server, add variables under `environment:` in [docker-compose.yaml](docker-compose.yaml), then run `docker compose up -d` again. For example:

```yaml
    environment:
      HOME: /data
      OLLAMA_KEEP_ALIVE: "30m"      # how long a model stays loaded after a request
      OLLAMA_CONTEXT_LENGTH: "8192" # default context window, in tokens
      OLLAMA_NUM_PARALLEL: "1"      # parallel requests per model
```

A longer context and more parallel requests both use more memory.

## Day-to-day operations

| Task | Command |
| --- | --- |
| Show status and health | `docker compose ps` |
| Follow the logs | `docker compose logs -f ollama` |
| List models | `docker compose exec ollama ollama list` |
| Show loaded models, and whether they use CPU or GPU | `docker compose exec ollama ollama ps` |
| Delete a model | `docker compose exec ollama ollama rm <model>` |
| Stop and remove the container | `docker compose down` |

The container restarts automatically unless you stop it. Models stay in `ollama-storage/` when the container is removed or recreated.

## Upgrading Ollama

The image is pinned to a version and a digest, so it only changes when you change it.

1. Pick a version from the [Ollama releases](https://github.com/ollama/ollama/releases).
2. Get its digest: `docker buildx imagetools inspect ollama/ollama:<version>`
3. Update the `image:` line in [docker-compose.yaml](docker-compose.yaml) with both values.
4. Apply it: `docker compose pull && docker compose up -d`

To roll back, restore the previous `image:` line and run the same commands.

## Security

- **The Ollama API has no authentication.** The port is published on `127.0.0.1` only, so other computers cannot reach it. Before you open it to a network, put an authenticating reverse proxy with TLS in front of it.
- The container runs as a non-root user, with all Linux capabilities dropped and `no-new-privileges` set.
- `ollama-storage/` holds a private key that Ollama generates (`id_ed25519`). Do not commit or share it.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| `permission denied` in the logs | Give yourself ownership of the folder with `sudo chown -R "$(id -u):$(id -g)" ollama-storage`, and check `OLLAMA_UID` and `OLLAMA_GID` |
| `port is already allocated` or `address already in use` | Another program, often an Ollama installed on the host, uses port `11434`. Stop it, or change the middle number in `127.0.0.1:11434:11434` |
| `could not select device driver "nvidia"` | Install the NVIDIA Container Toolkit, run `sudo nvidia-ctk runtime configure --runtime=docker`, and restart Docker. Without an NVIDIA GPU, use `docker-compose.yaml` alone |
| Answers are very slow | Normal for large models on a CPU. Use a smaller model |
| The model fails to load | It probably needs more memory than is free. Use a smaller model |

AMD GPUs are not covered by this setup. They need Ollama's `rocm` image and different device settings.

## Repository checks

This repository has "repo hygiene" checks: automatic checks on file format, security and secrets. They run on your machine before a commit and a push (pre-commit checks), and again on GitHub for every pull request (CI pipeline checks). Both use the same tools, so a problem that CI would find can be found and fixed on your machine first.

### Tools for the checks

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

### Pre-commit checks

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

### CI pipeline checks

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

### Pinned tool versions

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
