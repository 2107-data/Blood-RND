# SLA Uptime & Credit-Penalty Calculator (`85_sla_uptime_credit_calculator`)

A zero-dependency **Blood v0.0.28** CLI tool that parses incident-downtime logs, filters out excluded case-insensitive scheduled maintenance windows, calculates monthly uptime percentages against a 30-day (`43,200` minutes) SLA baseline, and computes tiered service-credit penalties in USD.

## Why This Tool Exists

Cloud SLA credits are never paid automatically. Organizations must aggregate tenant-specific downtime minutes, exclude scheduled maintenance, and file formal claims before strict month-end deadlines.

## SLA Credit Tiers (99.9% Commitment)

| Monthly Uptime | Credit Tier | Status |
|---|---|---|
| `>= 99.90%` | `0%` | SLA Met |
| `99.00% – 99.89%` | `25%` | Tier 1 Breach |
| `95.00% – 98.99%` | `50%` | Tier 2 Breach |
| `< 95.00%` | `100%` | Tier 3 Critical Breach |

## Quick Start

```sh
blood run main.blood -- sample_incidents.csv
```

## Exit Codes
- `0`: All SLas met (0 breaches, 0 malformed rows)
- **1`**: SLA Breach(es) detected, malformed CSV input, missing CLI args, or I/O error

## SEO & Keywords

`blood-lang`, `sla-uptime-calculator`, `cloud-outage-credit`, `finops`, `sre-reliability`, `downtime-auditor`, `incident-log-parser`, `systems-programming`
