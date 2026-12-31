# Webhook HMAC & Replay Guard (Blood CLI)

Zero-dependency Blood `v0.0.28` CLI utility for auditing webhook request logs against replay attacks and malformed HMAC-SHA256 signatures.

## What It Checks
- **Replay Window (`age=`):** Flags missing, non-numeric, or stale (`> 300s`) `age=` fields with strict token-boundary and `i64` overflow protection.
- **Signature Format (`sig=sha256=`):** Verifies exact 64-character hexadecimal SHA-256 signatures with delimiter boundaries.
- **Secret Hygiene:** Never echoes raw payloads or signatures to stdout—reports line numbers with `[REDACTED]`.

## Usage
```bash
blood run main.blood -- sample_webhooks.log
```

## Exit Codes
- `0`: Clean audit (0 findings)
- `1`: Security findings detected, missing CLI arguments, or I/O error
