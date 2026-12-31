# Changelog

All notable verified Blood v0.0.28 R&D tools promoted to the public repository are documented here.

## [2026-12-31]

### Added
- **`13_webhook_hmac_replay_guard` — Webhook HMAC-SHA256 & Replay Attack Guard (Blood v0.0.28)**
  - **What It Detects:** Stale or malformed webhook replay windows (`age= > 300s`, negative/non-numeric values, or trailing garbage), missing or non-64-hex HMAC-SHA256 signatures (`sig=sha256=`), and partial-key substring collisions (`stage=`, `mysig=`).
  - **Production Hardening:** Enforces strict delimiter boundaries, `i64` integer-overflow protection on massive `age=` inputs, `[REDACTED]` secret hygiene (never echoes raw payloads/tokens to stdout), and CI/CD exit codes (`0` clean, `1` findings/missing args/error).
  - **Why It Matters:** Gives DevSecOps and backend teams a zero-dependency native CLI to audit webhook ingestion logs for replay vulnerabilities and signature spoofing before deployment.
  - **Quick Test:** `blood run main.blood -- sample_webhooks.log`
  - **SEO Tags:** `blood-lang`, `cybersecurity`, `webhook-security`, `hmac-sha256`, `replay-attack`, `devsecops`, `api-security`, `log-auditor`, `cli-tool`, `zero-dependency`
- **`02_ssh_http_ioc_scanner` — SSH & HTTP Indicator-of-Compromise (IOC) Log Scanner (Blood v0.0.28)**
  - **What It Detects:** SSH brute-force probing (`Failed password`, `Invalid user`), HTTP recon and auth failures (`401`, `403`, `/.env`, `/wp-login.php`), and 2026 AI-agent credential & config targeting (`claude`, `openclaw`, `codex`, `/.claude/settings.local.json`).
  - **Why It Matters:** Gives DevOps, SRE, and DevSecOps teams a fast, zero-dependency native CLI to triage active edge-node probing without Python, Node, or heavy SIEM agents.
  - **Quick Test:** `blood run main.blood -- sample.log`
  - **SEO Tags:** `blood-lang`, `cybersecurity`, `ioc-scanner`, `ssh-brute-force`, `http-recon`, `log-analysis`, `ai-agent-security`, `devsecops`, `cli-tool`, `zero-dependency`
