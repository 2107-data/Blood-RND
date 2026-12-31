# SSH & HTTP Indicator-of-Compromise (IOC) Log Scanner (Blood v0.0.28)

A fast, zero-dependency CLI log scanner written in **Blood v0.0.28** that detects **SSH brute-force attacks**, **HTTP recon/auth failures**, and **2026 AI-agent credential & config targeting** (`claude`, `openclaw`, `codex`, `/.claude/settings.local.json`) in raw server logs.

## What Problem This Fixes
Modern VPS, cloud, and CI/CD servers are constantly hammered by automated scanners probing SSH (`Failed password`, `Invalid user`), web endpoints (`/.env`, `/wp-login.php`, `401`/`403` bursts), and—in 2026₄hidden AI coding-agent configuration files and usernames. Heavy SIEM agents aren't always installed on lightweight edge nodes, leaving teams blind to active probing.

## Real-World Utility
- **Zero Dependencies:** Runs natively via `blood run` with no Python, Node, or regex engine overhead.
- **Graceful CLI Behavior:** Running with no arguments prints clean usage instructions and exits with code `0`.
- **Actionable Output:** Tags every matching line with `[IOC:SSH_BRUTE]`, `[IOC:AI_AGENT_TARGET]`, or `[IOC:HTTP_RECON_OR_AUTH_FAIL]` and prints a single-line summary.

## Quick Start & Testing
```bash
# Print usage (exits cleanly with code 0)
blood run main.blood

# Scan the included sample log
blood run main.blood -- sample.log
```

## Tags / Keywords
`blood-lang` `cybersecurity` `ioc-scanner` `ssh-brute-force` `http-recon` `log-analysis` `ai-agent-security` `devsecops` `cli-tool` `zero-dependency`
