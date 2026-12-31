# RBAC Privilege Escalation & Conflict Auditor (Blood CLI)

A zero-dependency **Blood `v0.0.28`** CLI security auditor that scans Role-Based Access Control (RBAC) policy matrices for privilege escalation paths, cluster-wide secret exposure, Separation-of-Duties (SoD) conflicts, and audit-log tampering risks.

---

## Why This Tool Exists

Modern Kubernetes, cloud, and internal platform teams manage hundreds of RBAC rules across CI/CD runners, AI agents, and service accounts. Over time, small permission grants compound into silent escalation paths:
- A CI runner granted `secrets:get` at `cluster` scope can harvest production credentials.
- A service account with `rolebindings:create` and a delegation target can promote itself to `cluster_admin`.
- A single role with both `create` and `approve` on `invoices` violates Separation of Duties (SoD).
- A role with `get` + `delete` on `audit_logs` can cover its own tracks.

This tool gives security and platform teams a fast, deterministic, **CI/CD-ready gate** to catch these issues before policies reach production.

---

## What It Detects

| Severity | Check | Description |
| :--- | :--- | :--- |
| **CRITICAL** | Wildcard Privileges | Flags any rule using `*` for `resource` or `verb`. |
| **CRITICAL** | Delegation Escalation | Flags `create`/`update`/`patch`/`bind` on `rolebindings`, `roles`, or `serviceaccounts` with active `delegates_to`. |
| **HIGH** | Cluster-Wide Secret Exposure | Flags `get`/`list`/`watch` on `secrets` at `cluster` scope. |
| **MEDIUM** | Separation-of-Duties (SoD) | Bitmask check scoped by `role:resource` for `create + approve` on the same resource. |
| **MEDIUM** | Audit-Log Tampering | Flags roles with both `get` and `delete` on `audit_logs`. |
| **MEDIUM** | Malformed CSV Rows | Flags rows with fewer than 5 columns instead of silently skipping them. |

---

## Quick Start & Usage Examples

```bash
# Run against the included sample RBAC matrix
blood run main.blood -- sample_rbac.csv

# Run against your own exported RBAC policy CSV
blood run main.blood -- ./policies/prod_rbac.csv
```

### Expected CSV Format
```csv
role,resource,verb,scope,delegates_to
viewer,pods,get,namespace:dev,none
ci_runner,secrets,get,cluster,none
```

---

## Exit Codes

| Code | Meaning |
| :---: | :--- |
| `0` | **Clean** — 0 security findings detected |
| `1` | **Action Required** — Security findings detected, malformed CSV, file read error, or missing CLI arguments |

---

## Tags

`blood-lang` · `cybersecurity` · `rbac` · `privilege-escalation` · `kubernetes-security` · `devsecops` · `separation-of-duties` · `policy-auditor` · `cli-tool` · `zero-dependency`
