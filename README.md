# Self-hosted LLMs with Docker

Run large language models (LLMs) on your own machine with [Ollama](https://ollama.com) in a Docker container. It works on a plain CPU and, with one extra file, on an NVIDIA GPU.

## What is Ollama?

Ollama is an open-source tool that downloads and runs open-weight language models, such as Llama, Mistral, Qwen or Gemma. It serves them over an HTTP API on port `11434`, which your scripts and applications can call.

With local models, your prompts and the answers stay on your machine. You need an internet connection to download the image and the models. Each model has its own licence, so check it before you use one.

## Repository layout

| Path | Purpose |
| --- | --- |
| [docker-compose.yaml](docker-compose.yaml) | The Ollama service, CPU only |
| [docker-compose.gpu.yaml](docker-compose.gpu.yaml) | Override that adds NVIDIA GPU access |
| [ollama-storage/](ollama-storage/) | Downloaded models and Ollama's key pair. Its contents are ignored by Git |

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

Docker Compose reads a `.env` file in the repository root. Git ignores it. All of these variables are optional:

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
