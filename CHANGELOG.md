# Changelog

All notable verified Blood v0.0.28 R&D tools promoted to the public repository are documented here.

## [2026-12-31]

### Added
- **`02_ssh_http_ioc_scanner` — SSH & HTTP Indicator-of-Compromise (IOC) Log Scanner (Blood v0.0.28)**
  - **What It Detects:** SSH brute-force probing (`Failed password`, `Invalid user`), HTTP recon and auth failures (`401`, `403`, `/.env`, `/wp-login.php`), and 2026 AI-agent credential & config targeting (`claude`, `openclaw`, `codex`, `/.claude/settings.local.json`).
  - **Why It Matters:** Gives DevOps, SRE, and DevSecOps teams a fast, zero-dependency native CLI to triage active edge-node probing without Python, Node, or heavy SIEM agents.
  - **Quick Test:** `blood run main.blood -- sample.log`
  - **SEO Tags:** `blood-lang`, `cybersecurity`, `ioc-scanner`, `ssh-brute-force`, `http-recon`, `log-analysis`, `ai-agent-security`, `devsecops`, cli-tool`, `zero-dependency`
