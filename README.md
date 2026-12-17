<p align="center">
  <img alt="Kvendra" src="https://kvendra.com/brand-assets/press-kit/svg/kvendra-lockup-color-on-light.svg#gh-light-mode-only" width="360">
  <img alt="Kvendra" src="https://kvendra.com/brand-assets/press-kit/svg/kvendra-lockup-color-on-dark.svg#gh-dark-mode-only" width="360">
</p>

<p align="center">
  <strong>The self-hosted Kvendra stack in one Docker Compose file.</strong><br>
  <sub>Knowledge base engine · PostgreSQL + pgvector · Local embeddings with Ollama · Backups · Signed engine image</sub>
</p>

<p align="center">
  <a href="#quick-start">Quickstart</a> &nbsp;·&nbsp;
  <a href="docs/modes.md">Operating modes</a> &nbsp;·&nbsp;
  <a href="docs/signing.md">Signing</a> &nbsp;·&nbsp;
  <a href="docs/troubleshooting.md">Troubleshooting</a> &nbsp;·&nbsp;
  <a href="https://github.com/KvendraAI/kvendra-platform">Engine</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0A0B0D?style=flat-square&labelColor=0A0B0D"></a>
  <img alt="Engine: 0.1.0-alpha.2" src="https://img.shields.io/badge/engine-0.1.0--alpha.2-0A0B0D?style=flat-square&labelColor=0A0B0D">
</p>

<hr>

> **Status:** this stack runs `kvendra-platform` `0.1.0-alpha.2`, which is maintained for security fixes only; active development happens in [hosted Kvendra](https://kvendra.com).

kvendra-reference-stack runs [kvendra-platform](https://github.com/KvendraAI/kvendra-platform) — the open, single-tenant Kvendra knowledge base engine — with everything it needs on one machine: PostgreSQL with pgvector, a local Ollama for embeddings, and a backup sidecar. No account and no API key needed. Your coding agent connects to it over MCP.

> **Working as a team?** [Hosted Kvendra](https://kvendra.com) is the multi-tenant version: workspaces with their own schema, roles and permissions, approvals, a shared inbox for agents and people, and managed embeddings. Nothing to operate. [See plans →](https://kvendra.com/pricing)

## Capabilities

| Capability | What it gives you |
|---|---|
| **One command up** | `./scripts/up.sh` starts the stack, waits for the healthchecks and pulls the embeddings model on first run. |
| **Local embeddings** | Ollama serves `mxbai-embed-large` by default, so semantic search works offline. |
| **Your own provider** | Point `EMBEDDINGS_*` at any OpenAI-compatible endpoint with a native 1024-dim model and start with `--no-ollama`. |
| **Verify before you run** | `./scripts/verify.sh` checks the cosign keyless signature and SBOM attestation of the engine image. |
| **Build from source** | `./scripts/build-from-source.sh` builds the engine image from the public repo; no Kvendra image is pulled. |
| **Backups** | A sidecar container, plus `./scripts/backup-now.sh` for an on-demand dump. |
| **Smoke test** | `./scripts/smoke.sh` creates an entry and finds it again by semantic search, end to end. |

## Two paths

| Path | For | Time | You trust |
|---|---|---|---|
| **A — prebuilt images** | Developers who want a stack up fast | ~5 min | The signed engine image and pinned upstream images |
| **B — build from source** | Regulated teams and security reviews | ~30 min | Only the public source you compile |

Both paths produce the same stack.

## Quick start

```bash
git clone https://github.com/KvendraAI/kvendra-reference-stack
cd kvendra-reference-stack
cp .env.example .env
./scripts/verify.sh   # optional: check the engine image signature (needs cosign)
./scripts/up.sh
./scripts/smoke.sh    # optional: create + semantic search end to end
```

The first run downloads the embeddings model (about 700 MB).

On a shared network: the engine port is published on all interfaces by default. Set `PLATFORM_HOST_PORT=127.0.0.1:7777` and your own `POSTGRES_PASSWORD` in `.env` before the first start. PostgreSQL is not published to the host.

## Connect your agent

```bash
TOKEN="$(cat ./data/auth.token)"
claude mcp add kvendra-platform http://localhost:7777/mcp -H "Authorization: Bearer $TOKEN"
```

Restart Claude Code. Any MCP client that supports Streamable HTTP with a bearer header can use the same endpoint.

## Build from source (Path B)

```bash
./scripts/build-from-source.sh
```

It clones `kvendra-platform`, builds the image with its multi-stage Dockerfile and points `docker-compose.yml` at your local build. PostgreSQL and Ollama still come from their upstream images; to build those too, see [`docs/troubleshooting.md`](docs/troubleshooting.md) § "Fully from-source build".

## What's not in the stack

- **`kvendra-cli`** runs on your host. It keeps credentials in a local vault unlocked by a master password; putting it in a container with that password in an environment variable would defeat its purpose. Install it from [its releases](https://github.com/KvendraAI/kvendra-cli/releases).
- **Your agent** (Claude Code or another MCP client) runs on your host and connects to `localhost:7777/mcp`.
- **Multi-tenancy, workspaces, roles, approvals and managed embeddings** are part of [hosted Kvendra](https://kvendra.com), the multi-tenant version. [See plans →](https://kvendra.com/pricing)

## Hardware

| Setup | RAM |
|---|---|
| Default (Ollama serves embeddings only) | 8 GB |
| Your own embeddings provider (`--no-ollama`) | 4 GB |
| Embeddings and a local LLM on Ollama | 16 GB minimum, 32 GB recommended; 8 GB VRAM helps |

Disk: 20 GB free minimum. On an Apple Silicon laptop without a discrete GPU, embeddings run well; an 8B local LLM is slow (about 1–2 tokens/s on CPU).

## Docs

- [Operating modes](docs/modes.md) — Ollama, your own provider, mock
- [Signing and verification](docs/signing.md)
- [Troubleshooting](docs/troubleshooting.md)

## Contributing

Issues and PRs welcome. This repo packages other projects: stack composition and scripts belong here; engine behavior goes to [`kvendra-platform`](https://github.com/KvendraAI/kvendra-platform).

## License

MIT for this orchestration layer (compose file, scripts and docs). Packaged components keep their own licenses: AGPL-3.0 for `kvendra-platform`, MIT for Ollama, the PostgreSQL License for PostgreSQL.

---

[kvendra.com](https://kvendra.com) · [kvendra.dev](https://kvendra.dev) · [github.com/KvendraAI](https://github.com/KvendraAI)
