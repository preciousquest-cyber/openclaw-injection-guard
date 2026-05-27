---
name: injection-guard
description: "Detects and sanitizes prompt injection attempts before they reach the LLM"
metadata:
  {
    "openclaw": {
      "emoji": "🛡️",
      "events": ["message:preprocessed"],
      "always": false
    }
  }
---

# Injection Guard

Scans every inbound message (including content enriched from web/file reads) for known
prompt-injection patterns **before** it is forwarded to the LLM.

## What it catches

- Classic override phrases: "ignore previous instructions", "disregard your", etc.
- System-role injection via newlines + persona commands
- Prompt delimiters used to escape context: `[INST]`, `<<SYS>>`, `<|im_start|>`, `<|system|>`, etc.
- Unicode homoglyph tricks (zero-width spaces, look-alike characters in keywords)
- Encoded payloads: base64 or hex that decodes to injection phrases

## Actions

- **WARN**: suspicious content is flagged; a warning is prepended to the body but execution continues
- **BLOCK**: high-confidence injection is blocked; message is replaced with a safety notice

Configure behavior in `openclaw.json` under `hooks.internal.entries.injection-guard.env`:

```json
{
  "INJECTION_GUARD_MODE": "warn",   // "warn" | "block" | "log-only"
  "INJECTION_GUARD_LOG": "1"        // "1" to write to ~/.openclaw/logs/injection.log
}
```
