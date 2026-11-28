# sigsift

A single-binary Go CLI for plain-text observability and AI agent trace triage. Built for platform engineers, SREs, and security-conscious teams operating on private, VPC-isolated, or air-gapped LLM endpoints.

`sigsift` reads piped logs, OpenTelemetry spans, or agent execution traces, bounds and redacts sensitive fields before inference, streams clean plain text to `stdout`, and keeps diagnostics, progress, and errors on `stderr`.

---

## Why `sigsift`

* **Unix-native composability:** Accepts piped `stdin` and `-f` files, writes pure plain text to `stdout`, and sends progress, redaction counts, and errors to `stderr` so shell pipelines stay clean.
* **Security & air-gap readiness:** Zero background telemetry by default, no plaintext secrets required in configuration files (`api_key_env` / `api_key_cmd`), custom PEM CA bundle trust (`--ca-cert`), and pre-prompt redaction (`mask` or `block` modes).
* **Bounded investigation:** Supports local multi-turn sessions (`--session` / `--continue`) stored with `0700`/`0600` permissions and an opt-in, read-only `--agent` mode with explicit tool allowlists and hard step limits (`--max-steps`).
* **Deterministic exit codes:** Predictable status codes (`0`–`5`) for scripts, CI checks, and incident runbooks.

---

## Quick Start

### Build Static Binaries

```bash
CGO_ENABLED=0 go build -o bin/sigsift .
```

---

### Architecture Overview

`sigsift` separates CLI parsing, input sanitization, transport, session persistence, bounded tool execution, and optional OpenTelemetry export into isolated internal packages:

```text

stdin / -f files ──► internal/sanitize ──► internal/session (optional history)
                           │                        │
                  (head_tail + redact)              ▼
                           └──────────────► internal/llm (SSE / JSON + custom CA)
                                                    │
                       ┌────────────────────────────┴────────────────────────────┐
                       ▼                                                         ▼
            Standard Triage Mode                                     Bounded --agent Mode
     (stream plain text to stdout)                       (internal/agent: allowlisted read-only tools,
                                                          symlink-safe paths, --max-steps budget)


```


