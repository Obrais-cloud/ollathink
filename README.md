# ollathink

**Transparent thinking-normalization proxy for Ollama.**

Hybrid "thinking" models — Qwen3\*, DeepSeek-R1, QwQ, gpt-oss, MiniMax-M2, GLM-Z, Magistral… — default to chain-of-thought reasoning. That causes two recurring, expensive problems:

1. **Empty responses.** Many hybrid models return an empty `response` / `message.content` unless the request carries `think: false`. This silently breaks pipelines, cron jobs, and scoring.
2. **Polluted output.** Their `<think>…</think>` blocks leak into the text you actually wanted, breaking parsing, diffing, and display.

`ollathink` sits in front of Ollama and fixes both — transparently, for any client, on both the native API and the OpenAI-compatible API:

- **Auto-injects `think: false`** for hybrid models on `/api/generate` and `/api/chat` — but only when the client didn't already set `think`, and never for `*-instruct` / `*-base` variants that don't think.
- **Strips (or separates) `<think>` / `<thinking>` / `<reasoning>` blocks** from responses — streaming *and* non-streaming, native `/api/*` *and* OpenAI `/v1/chat/completions`. The streaming stripper is robust to tags split across token-chunk boundaries.

Single file, Python stdlib only, zero dependencies. Same spirit as `ollafifo` / `ollasecret` / `ollaroute`.

## Where it sits in the chain

```
client ──► ollathink ──► ollafifo ──► ollasecret ──► ollama
           (this)        (queue)      (redact)
```

Point any client's base URL at `ollathink` and stop worrying about empty responses or `<think>` noise. It's opt-in: change the client URL, nothing else in the fleet has to move.

## Install

```bash
git clone <repo> ~/ollathink && cd ~/ollathink
./ollathink selftest        # no Ollama needed — proves the transforms
```

No pip, no venv. Requires Python 3.10+.

## Usage

### Run the proxy
```bash
./ollathink serve --upstream 127.0.0.1:11434 --listen 127.0.0.1:11533
# then point your client at http://127.0.0.1:11533
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--listen` | `127.0.0.1:11533` | where ollathink listens (`OLLATHINK_LISTEN`) |
| `--upstream` | `127.0.0.1:11434` | the Ollama (or next proxy) to forward to (`OLLATHINK_UPSTREAM`) |
| `--mode` | `strip` | `strip` = remove `<think>`, `keep` = passthrough, `separate` = move reasoning to a field/header (`OLLATHINK_MODE`) |
| `--think` | `auto` | `auto` = inject `think:false` only for hybrid models, `false` = always, `leave` = never (`OLLATHINK_THINK`) |

In `separate` mode the removed reasoning is preserved:
- `/api/chat` → `message.thinking`
- `/api/generate` → `thinking`
- `/v1/chat/completions` → `choices[].message.reasoning_content`
- plus an `X-Ollathink-Reasoning-Chars` response header.

### Classify your models
```bash
./ollathink scan --upstream 127.0.0.1:11434
```
```
MODEL                          THINKING?
-----                          ---------
deepseek-r1:7b                 hybrid → think:false
llama3.3:70b                   —
qwen3:30b                      hybrid → think:false
qwen3:30b-a3b-instruct-2507    —
```

### Use it as a plain text filter
```bash
some-llm-call | ./ollathink strip                 # remove <think> blocks
some-llm-call | ./ollathink strip --mode separate  # clean → stdout, reasoning → stderr
```

## Hybrid detection

Built-in patterns match `qwq`, `qwen3`, `deepseek-r1`/`r1`, `gpt-oss`, `minimax-m2`, `glm-z`, `magistral`, `phi-4-reasoning`, `cogito`, and any name containing `thinking`/`reasoning`. Exclusions: `instruct`, `base`, `no-think`, `non-thinking`.

Add your own without editing code:
```bash
OLLATHINK_HYBRID="mymodel,another-reasoner" ./ollathink serve
```

## Why `think: false` and not just stripping?

Stripping alone doesn't help when the model returns an **empty** `response` because all its output went into a thinking channel that Ollama withheld. You have to tell the model not to think in the first place — that's the `think: false` injection. Stripping is the second line of defense for models that still emit inline `<think>` tags. ollathink does both.

## Tests

`./ollathink selftest` spins up a mock Ollama upstream in-process and routes real requests through the proxy, asserting: think:false injection (native), full stripping of `<think>` split across stream chunks, OpenAI `/v1` content cleaning, and the instruct-exclusion rule. No network, no models, deterministic.

## License

MIT
