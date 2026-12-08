# Model Backends & Credentials

fast-rlm picks a backend from the `primary_agent` / `sub_agent` string. **Set the credential only for the backend(s) you use** — each is validated at point of use, so an ACP-only run needs no API key at all.

| Mode | Example `primary_agent` | What it is |
|---|---|---|
| **Any OpenAI-compatible API** (default) | `"gpt-5-mini"`, `"deepseek-chat"`, `"minimax/minimax-m3"` | OpenAI, DeepSeek, OpenRouter (default), or any compatible endpoint |
| **Vertex AI** | `"vertex/claude-sonnet-4-6"` | Google Cloud (ADC auth) |
| **Anthropic API** | `"claude-haiku-4-5"`, `"anthropic/claude-sonnet-4-6"` | Native Anthropic; falls back to the OpenAI-compatible endpoint if no key |
| **CLI coding agent** | `"cli:claude-code?model=claude-sonnet-5"`, `"cli:codex?model=…"`, `"cli:opencode?model=…"` | Drives a local coding agent through its own non-interactive mode. No install step; a model is required |
| **ACP coding agent** | `"acp:codex"`, `"acp:claude-code"`, `"acp:opencode"` | Same, over the ACP protocol (opt-in: `fast-rlm acp install`) |

## Credential resolution

| Backend | Selector | Credential |
|---|---|---|
| OpenAI-compatible | unprefixed (e.g. `gpt-5-mini`) | `RLM_MODEL_API_KEY` → `OPENAI_API_KEY` → `OPENROUTER_API_KEY` (+ optional `RLM_MODEL_BASE_URL`) |
| Vertex AI | `vertex/…` or `RLM_VERTEX_AI=1` | ADC + `GOOGLE_CLOUD_PROJECT` |
| Anthropic | `claude-…` / `anthropic/…` | `ANTHROPIC_API_KEY` (or `RLM_ANTHROPIC_API_KEY`) (+ optional `ANTHROPIC_BASE_URL`) |
| CLI agent | `cli:…` | none (agent's own CLI login) |
| ACP | `acp:…` | none (agent's own CLI login); needs `fast-rlm acp install` |

## 1. OpenAI-compatible API (default)

Any OpenAI-compatible endpoint — OpenAI, DeepSeek, OpenRouter (default), or anything else.

```bash
export RLM_MODEL_API_KEY=sk-...                       # or OPENAI_API_KEY, or OPENROUTER_API_KEY
export RLM_MODEL_BASE_URL=https://api.deepseek.com    # optional; defaults to OpenRouter
```

```yaml
primary_agent: "deepseek-chat"     # or "gpt-5-mini", "minimax/minimax-m3", ...
```

## 2. Vertex AI

Google Cloud, via Application Default Credentials (no static key). Prefix the model with `vertex/`, or set `RLM_VERTEX_AI=1` (Python: `run(..., vertex=True)`) to route every model through Vertex.

```bash
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT=your-project
```

```yaml
primary_agent: "vertex/claude-sonnet-4-6"
```

| Variable | Description | Default |
|----------|-------------|---------|
| `GOOGLE_CLOUD_PROJECT` | GCP project ID | — |
| `GOOGLE_CLOUD_LOCATION` | GCP region | `us-central1` |

Either run `gcloud auth application-default login` or set `GOOGLE_APPLICATION_CREDENTIALS` to a service account key path.

## 3. Anthropic API (native)

Claude models (`claude-*` or `anthropic/claude-*`) use the native Anthropic API when `ANTHROPIC_API_KEY` is set. If the native call is unavailable, fast-rlm transparently falls back to the OpenAI-compatible endpoint — so `anthropic/...` strings keep working through OpenRouter even without an Anthropic key.

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export ANTHROPIC_BASE_URL=https://my-proxy.example.com   # optional; defaults to https://api.anthropic.com
```

```yaml
primary_agent: "claude-haiku-4-5"        # or "anthropic/claude-sonnet-4-6"
```

Token usage is reported (so budgets apply); cost shows `Unknown` (the SDK returns no cost).

**Prompt caching is automatic.** Unlike OpenAI/Gemini (which cache prefixes on their own), Claude only caches when asked, so fast-rlm attaches `cache_control` breakpoints to the system prompt and the latest message on every native-Anthropic call. This caches the large static system prompt *and* the growing conversation prefix incrementally — matching the automatic caching other providers give you. Cache hits show up as `cached_tokens` in usage. (This applies to the native path only; Claude routed through OpenRouter without an `ANTHROPIC_API_KEY` does not yet get caching.)

## 4. CLI coding agent (recommended for Claude Code / Codex / opencode)

Drives a local coding agent through its **own** non-interactive mode (`claude -p`, `codex exec`, `opencode run`) — no API key needed (the agent uses its own CLI login), no install step, and no Node/npx. Unlike ACP there is no bridge package between fast-rlm and the agent, so it cannot lag behind a CLI release; and because these CLIs report token usage, the token/cost budgets work normally.

```yaml
primary_agent: "cli:claude-code?model=claude-sonnet-5"   # model is required
```

See the [CLI agents guide](cli-agents.md) for presets, registering your own agent, and the `cli_minimal` cost option.

## 5. ACP coding agent

Drives a local coding agent (Claude Code, Codex, opencode) read-only — no API key needed (the agent uses its own CLI login). Because token/cost budgets don't apply to ACP, `max_global_calls` defaults to `50` for ACP runs.

**ACP is opt-in — install it once before first use:**

```bash
fast-rlm acp install
```

```yaml
primary_agent: "acp:opencode"      # or "acp:claude-code", "acp:codex"
```

See the [ACP agents guide](acp-agents.md) for presets, custom agents, and the tool-stripping details.
