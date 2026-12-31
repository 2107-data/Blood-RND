# TLS Certificate Expiry & Weak-Cipher Policy Checker (Blood CLI)

A zero-dependency Blood `v0.0.28` CLI utility for auditing TLS certificate inventories against 2026 cryptographic standards—including **CA/Browser Forum Ballot SC-081v3** (the 200-day maximum certificate lifespan in force in 2026, ahead of the 47-day cap) and weak TLS 1.0/1.1/CBC/static-RSA cipher deprecations.

## Why This Tool Exists
With public TLS certificate lifetimes shrinking from 398 days to 200 days in 2026 (and 47 days by 2029) while major SaaS and cloud providers retire CBC-mode and static RSA cipher suites, manual spreadsheet tracking breaks down. This tool provides a fast, offline CI/CD policy gate for certificate metadata exports.

## What It Checks
| Check | Severity | Trigger Condition |
| :--- | :--- | :--- |
| **Expired Certs** | `CRITICAL` | `days_until_expiry <= 0` |
| **Expiring Soon** | `HIGH` | `days_until_expiry <= 14` |
| **SC-081v3 Lifespan** | `WARN` | `validity_days > 200` or `<= 0` |
| **Deprecated TLS** | `CRITICAL` | `SSLv2`, `SSLv3`, `TLS1.0`, `TLS1.1` |
| **Weak Ciphers** | `HIGH` | `CBC`, `RC4`, `3DES`, `DES`, `MD5`, `EXPORT`, `NULL`, `anon`, `TLS_RSA_*` |
| **Malformed Rows** | `MALFORMED` | `< 5` CSV columns or non-integer expiry/validity |

## Quick Start
```bash
blood run main.blood -- sample_certs.csv
```

## Exit Codes
- `0`: Clean audit (0 findings)
- `1`: Findings detected, malformed input, or missing CLI arguments

## Tags
`blood-lang` `tls` `ssl` `cybersecurity` `ballot-sc-081` `cipher-suite` `devsecops` `cli-tool` `zero-dependency`
