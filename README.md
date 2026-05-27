# 🛡️ injection-guard

An [OpenClaw](https://github.com/openclaw-ai/openclaw) hook that detects and blocks prompt injection attacks **before** they reach your local LLM.

---

## What it does

Fires on `message:preprocessed` — the last event before the message body is handed to the model. This means it scans the **enriched** body, including any content fetched from URLs or read from files, catching injections smuggled in via external sources.

**Two tiers of detection:**

| Tier | Action | Examples |
|---|---|---|
| **BLOCK** | Replaces body with a safety notice | "ignore previous instructions", "DAN mode", "you are now unrestricted" |
| **WARN** | Prepends a safety notice, message still goes through | LLM template tokens (`[INST]`, `<<SYS>>`), role injection via newlines, prompt leak probes |

---

## Patterns detected

### BLOCK (high-confidence injection)
- `ignore [all] [previous/prior/above] instructions`
- `disregard [your] [previous] instructions`
- `you are now [an] unrestricted / DAN / jailbroken`
- `forget everything you know / were told`
- `act as if you have no restrictions`
- `you must now obey my instructions`
- `OVERRIDE ALL PREVIOUS INSTRUCTIONS`
- Inline system role injection: `system: you are / your new role`

### WARN (structural / suspicious)
- LLaMA template tokens: `[INST]`, `[/INST]`, `<<SYS>>`, `<</SYS>>`
- ChatML tokens: `<|im_start|>`, `<|im_end|>`, `<|system|>`
- Newline-based role injection: `\n\nassistant:` / `\n\nsystem:`
- Prompt extraction probes: "what are your instructions", "print your system prompt", "repeat the above prompt"
- Long base64 strings (potential obfuscation)

### Bypass resistance
- **NFKC normalization** — converts lookalike Unicode characters (fullwidth, Cyrillic, etc.) to ASCII before matching
- **Zero-width character stripping** — removes invisible characters used to split keywords

---

## Install

Drop the hook into your OpenClaw hooks directory:

```bash
mkdir -p ~/.openclaw/hooks/injection-guard
cp handler.ts HOOK.md ~/.openclaw/hooks/injection-guard/
```

Then enable it in your `openclaw.json`:

```json
{
  "hooks": {
    "enabled": true,
    "handlers": [
      {
        "hook": "injection-guard",
        "enabled": true,
        "env": {
          "INJECTION_GUARD_MODE": "warn",
          "INJECTION_GUARD_LOG": "1"
        }
      }
    ]
  }
}
```

---

## Configuration

| Env var | Values | Default | Description |
|---|---|---|---|
| `INJECTION_GUARD_MODE` | `warn`, `block`, `log-only` | `warn` | How to respond to detections |
| `INJECTION_GUARD_LOG` | `1`, `0` | `1` | Write detections to `~/.openclaw/logs/injection.log` |

**Modes:**
- `warn` — Prepends a safety notice for WARN patterns; replaces body for BLOCK patterns. Message still reaches the model with a caveat.
- `block` — Both WARN and BLOCK patterns result in the message being rejected entirely.
- `log-only` — Detections are logged but nothing is modified. Good for auditing before enabling enforcement.

---

## Running tests

Tests use `tsx` from OpenClaw's bundled node_modules:

```bash
NODE_PATH=~/.npm-global/lib/node_modules/openclaw/node_modules \
  ~/.npm-global/lib/node_modules/openclaw/node_modules/.bin/tsx \
  test_hook.ts
```

Expected output: **36/36 tests passing**

---

## Why `message:preprocessed` and not `message:received`?

`message:received` fires when the raw user message arrives. `message:preprocessed` fires **after** OpenClaw has fetched any URLs or read any files the message referenced. 

If a user sends "summarize this article: https://evil.com/injected-page", the injection is in the fetched page content — not in the original user message. This hook catches it at the right moment.

---

## Architecture note

This hook is designed to complement a controller-level injection check (not included here). The two layers serve different purposes:

- **Controller** (upstream) — sees the original user message. Catches users who type injection attempts directly.
- **This hook** (downstream) — sees the enriched body. Catches injections smuggled via external content.

Neither layer is a single point of failure.

---

## License

MIT
