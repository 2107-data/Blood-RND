# Env & Config Secret Leak Scanner (Blood CLI)

Zero-dependency Blood `v0.0.28` CLI utility for catching exposed API keys, private key headers, and database credentials in `.env` and configuration files before they leak into version control or CI/CD logs.

## Why This Tool Exists
Accidentally committing `.env` files or echoing raw secrets in CI/CD pipelines remains one of the fastest paths to cloud and API account compromise. This scanner runs locally or in automated pre-commit/CI gates with zero external dependencies and strict `[REDACTED]` output hygiene.

## Detections & Severity
| Severity | Pattern | Examples |
| :--- | :--- | :--- |
| `CRITICAL` | `AWS_KEY`, `STRIPE_LIVE_KEY`, `GITHUB_TOKEN`, `AI_API_KEY`, `PRIVATE_KEY_HEADER` | `AKIA...`, `sk_live_...`, `ghp_...`, `github_pat_...`, `sk-proj-...`, `sk-ant-...`, `BEGIN OPENSSH PRIVATE KEY` |
| `HIGH` | `SLACK_TOKEN`, `DB_CONNECTION_STRING` | `xoxb-...`, `xoxp-...`, `postgres://user:pass@...` |
| `MEDIUM` | `GENERIC_SECRET_ASSIGNMENT` | `SECRET=...`, `PASSWORD=...` |

- **Noise Filtering:** Skips `#` comments and placeholder templates (`EXAMPLE`, `YOUR_KEY`, `changeme`).
- **Secret Hygiene:** Never echoes raw credentials to stdout—reports line numbers with `[REDACTED]`.

## Quick Start
```bash
blood run main.blood -- sample.env
```

## Exit Codes
- `0`: Clean scan (0 findings)
- `1`: Security findings detected, missing CLI arguments, or I/O error

## Tags
`blood-lang` `cybersecurity` `secret-scanner` `env-leaks` `devsecops` `ci-cd-security` `cli-tool` `zero-dependency`
