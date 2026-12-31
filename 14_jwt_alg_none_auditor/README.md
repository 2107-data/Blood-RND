# JWT Alg=None & Unsigned Token Auditor (Blood CLI)

zero-dependency Blood `v0.0.28` CLI utility for auditing JWT token logs against alg=none signature bypasses, unsigned tokens, and malformed 3-part structures.

## What It Checks
- `alg=none` / `NONE` / `None` signature bypass headers
- Unsigned JWTs (empty signature segment after the second dot)
- Malformed JWTs (not exactly 3 dot-separated segments)
- Secret Hygiene: all findings report line numbers with `[REDACTED]`

## Usage
```bash
blood run main.blood -- sample_jwts.log
```

## Exit Codes
- `0`: Clean audit (0 findings)
- `1`: Security findings detected or missing CLI arguments
