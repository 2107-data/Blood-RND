# API Latency P50/P95/P99 & SLO Error-Budget Burn-Rate Calculator

A zero-dependency **Blood v0.0.28** CLI tool that parses API request latency logs, computes `P50`, `P95`, `P99`, `Mean`, and `Max` latency percentiles, and calculates the **SLO error-budget burn rate** against a `99.0%` availability/latency target.

## Why This Tool Exists
Static threshold alerts on brief latency spikes cause severe alert fatigue, while averages hide tail-latency degradation. Modern SRE workflows treat slow requests (`>300 ms`) alongside `5xx` responses as budget-consuming events and rely on **SLO burn-rate alerting** (`1x` = budget exhausted at window end; `5x+` = fast-burn page).

## Quick Start
```sh
# Run against the included sample traffic log
blood run main.blood -- sample_latency.csv
```

## Exit Codes
| Code | Meaning |
| :--- | :--- |
| `0` | Healthy (`< 5x` burn rate) |
| `1` | Fast burn (`>= 5x`), missing CLI args, or I/O error |

## Tags
`blood-lang`, `sre`, `slo`, `error-budget`, `burn-rate`, `api-latency`, `p99`, `p95`, `observability`, `tail-latency`
