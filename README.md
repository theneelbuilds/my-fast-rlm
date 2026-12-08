# my-fast-rlm

[![GitHub](https://img.shields.io/github/stars/theneelbuilds/my-fast-rlm)](https://github.com/theneelbuilds/my-fast-rlm)

A minimal implementation of Recursive Language Models (RLMs) using Deno and Pyodide.

[GitHub](https://github.com/theneelbuilds/my-fast-rlm) | [Documentation](docs/index.md)

## What are RLMs

RLMs are an inference technique where an LLM interacts with arbitrarily long prompts through an external REPL. The LLM can write code to explore, decompose, and transform the prompt. It can recursively invoke sub-agents to complete smaller subtasks. Crucially, sub-agent responses are not automatically loaded into the parent agent's context — they are returned as symbols or variables inside the parent's REPL.

## Features

- **Recursive decomposition** — agents spawn sub-agents to handle subtasks
- **REPL-based reasoning** — agents write and execute Python code iteratively
- **Custom Python tools** — register your own functions; agents can also define new tools mid-run
- **Scoped environment variables** — inject credentials into the REPL without exposing them to the model
- **Typed inputs & outputs** — pass a `dict` query and validate `FINAL` with Pydantic or JSON Schema
- **Resumable sessions** — follow-up queries reuse earlier work instead of re-exploring
- **MCP servers** — connect Model Context Protocol tools and resources inside the REPL
- **Budget controls** — hard limits on depth, calls, tokens, and dollar spend
- **Any OpenAI-compatible API** — OpenRouter, OpenAI, local models, Vertex AI, Anthropic, or a local coding agent
- **Structured logging** — every step logged as JSONL, viewable in an interactive TUI

## Install

```bash
git clone https://github.com/theneelbuilds/my-fast-rlm.git
cd my-fast-rlm
uv pip install -e .
```

Or install the published upstream package: `pip install fast-rlm`.

### Requirements

- Python 3.11+
- [Deno](https://deno.land/) 2+
  - macOS/Linux: `curl -fsSL https://deno.land/install.sh | sh`
  - Windows (npm): `npm install -g deno`
- (Optional) [Bun](https://bun.sh/) — only needed for the TUI log viewer
- (Optional) Node/npx — only needed for ACP agents (`fast-rlm acp install`)

### Environment Variables

Set your LLM API key before running:

```bash
export RLM_MODEL_API_KEY=sk-or-...
```

| Variable | Description | Default |
|----------|-------------|---------|
| `RLM_MODEL_API_KEY` | API key for the OpenAI-compatible backend (falls back to `OPENAI_API_KEY`, then `OPENROUTER_API_KEY`) | — |
| `RLM_MODEL_BASE_URL` | OpenAI-compatible base URL | `https://openrouter.ai/api/v1` |

By default fast-rlm uses [OpenRouter](https://openrouter.ai). Point it at any OpenAI-compatible API with `RLM_MODEL_BASE_URL`, or use Vertex AI, the native Anthropic API, or a local coding agent — see [Model Backends & Credentials](docs/guide/backends.md).

## Quick Start

```bash
set -a; source .env; set +a
uv run fast-rlm "Generate 50 fruits and count number of r"
```

```python
import fast_rlm
from fast_rlm import RLMConfig

# primary_agent is REQUIRED — there is no default model.
config = RLMConfig(primary_agent="z-ai/glm-5")

result = fast_rlm.run("Generate 50 fruits and count number of r", config=config)
print(result["results"])
print(result["usage"])
```

Feed a file as context with `--input-file` (`.json`/`.yaml`/`.jsonl` are parsed; anything else is raw text), and use `-q` for clean, pipeable output:

```bash
fast-rlm "Aggregate the reviews into a verdict" --input-file reviews.json --primary-agent z-ai/glm-5
```

Run `fast-rlm --help` for all flags.

### Log viewer

Every run saves a `.jsonl` log to `logs/`. Inspect it with:

```bash
fast-rlm-log logs/run_xxx.jsonl        # print stats
fast-rlm-log logs/run_xxx.jsonl --tui  # interactive viewer (requires bun)
```

## Model Backends

| Mode | Example `primary_agent` |
|---|---|
| Any OpenAI-compatible API (default) | `"gpt-5-mini"`, `"deepseek-chat"`, `"minimax/minimax-m3"` |
| Vertex AI | `"vertex/claude-sonnet-4-6"` |
| Anthropic API | `"claude-haiku-4-5"`, `"anthropic/claude-sonnet-4-6"` |
| CLI coding agent | `"cli:claude-code?model=claude-sonnet-5"`, `"cli:codex?model=…"` |
| ACP coding agent | `"acp:codex"`, `"acp:claude-code"`, `"acp:opencode"` |

Setup and credential resolution for each backend: [Model Backends & Credentials](docs/guide/backends.md).

## Documentation

| Topic | Link |
|---|---|
| Installation | [docs/getting-started/installation.md](docs/getting-started/installation.md) |
| Quick Start (long context, structured I/O, CLI) | [docs/getting-started/quickstart.md](docs/getting-started/quickstart.md) |
| Configuration | [docs/guide/configuration.md](docs/guide/configuration.md) |
| Tools, env vars & MCP | [docs/guide/tools.md](docs/guide/tools.md) |
| Resumable sessions | [docs/guide/sessions.md](docs/guide/sessions.md) |
| Progress, verbosity & instructions | [docs/guide/runtime.md](docs/guide/runtime.md) |
| CLI coding agents | [docs/guide/cli-agents.md](docs/guide/cli-agents.md) |
| ACP agents | [docs/guide/acp-agents.md](docs/guide/acp-agents.md) |
| Log viewer | [docs/guide/log-viewer.md](docs/guide/log-viewer.md) |
| Best practices & troubleshooting | [docs/guide/tips.md](docs/guide/tips.md) |
| Development from source | [docs/development/from-source.md](docs/development/from-source.md) |
| Benchmarks | [docs/development/benchmarks.md](docs/development/benchmarks.md) |

## Contributing

- **Small PRs only** — keep changes focused and minimal. Large PRs will not be accepted.
- **No LLM-generated slop** — AI-assisted code is fine, but bulk-generated boilerplate with no thought behind it will be rejected.
- **Minor features welcome** — small, well-scoped PRs that add useful functionality will be considered.
- **Large feature requests** — open an issue first to discuss the design before writing any code.

## License

MIT License. See [LICENSE](LICENSE).
