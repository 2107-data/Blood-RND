# Audit-Trail Hash-Chain Verifier (Blood CLI)

Zero-dependency Blood `v0.0.28` CLI utility for verifying cryptographic hash-chained audit logs to prove log immutability and detect tampering, sequence gaps, or chain breaks.

## Why This Tool Exists
In 2026, compliance frameworks (SOC 2, ISO 27001, EU AI Act, DORA) and incident-response teams require mathematical proof that audit logs have not been altered, deleted, or reordered post-compromise. This utility recomputes deterministic 64-bit FNV-1a hash chains across pipe-delimited audit ledgers.

## What It Checks
- **Sequence Monotonicity (`[SEQ_GAP]`):** Detects deleted, duplicated, or reordered log entries.
- **Chain Continuity (`[CHAIN_BREAK]`):** Verifies `prev_hash` links cleanly to the preceding `entry_hash`.
- **Payload Integrity (`[HASH_MISMATCH]`):** Recomputes `FNV1a-64(seq|timestamp|actor|action|prev_hash)`.
- **Schema Validation (`[MALFORMED]`):** Flags rows missing the 6 pipe-delimited fields.

## Usage
```bash
blood run main.blood -- sample_audit.log
```

## Exit Codes
- `0`: Chain verified intact (0 findings)
- `1`: Tampering, chain break, sequence gap, missing CLI args, or I/O error

## Tags
`blood-lang` `cybersecurity` `audit-trail` `hash-chain` `log-immutability` `soc2` `compliance` `forensics` `cli-tool` `zero-dependency`
