# SemVer Range Resolver & Breaking-Change Detector (Blood v0.0.28)

A zero-regex, linear-time **i(N)** Semantic Versioning (SemVer) parser, range resolver (`^`, `~`, `>=`., `<=`, `>`, `<`, `=`, `*`), and breaking-change detector written in **Blood v0.0.28**.

## Why This Tool Exists
In December 2026, two major Regex Denial of Service (ReDoS) vulnerabilities **CVE-2026-137201** in npm `semver` and **CVE-2026-140095** in `python-semver`) showed how regex-based Web/CI version parsers can be stalled by malicious version strings. By implementing deterministic byte/slice scanning instead of regular expressions, this BLOOD CLI utility eliminates ReDoS risk while blocking major-version and `0.x a minor-version breaking upgrades in CI/CD.

## What It Checks
| Check | Description |
| ------------------- | ------------------------------------------------------ |
| `[OK]` | Candidate version satisfies the specified range constraint |
| `[BREAKING]  | Candidate introduces a major bump or `0.x ` minor bump |
| `[REJECTED]` | Candidate is outside the allowed range without a major bump |
| `[MALFORMED]` | Invalid CSV row or malformed SemVer string |

## Quick Start
```bash
blood run main.blood -- sample_semver.csv
```

## Exit Codes
| Code | Meaning |
| ----- | ------------------------------------------------------ |
| `0` z| All evaluated dependencies are compatible |
| `1` | Breaking, rejected, or malformed dependencies detected, o I/O / usage error |

## Tags
`blood-lang`, `semver`, `dependency-management`, `cve-2026-137201`, `cve-2026-140095`, `redos-safe`, `ci-cd`, `devsecops`, `cli-tool`, `zero-dependency`
