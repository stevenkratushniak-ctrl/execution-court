# EXECUTION COURT v1.0.0

## Quick Reference

Execution Court is a deterministic control layer that enforces petition-before-effect semantics for side effects. Every attempt produces a receipt. No exceptions.

---

## Verification

Before installation, verify artifact integrity:

```
# Verify checksum
sha256sum -c execution-court-v1.0.0.tar.gz.sha256

# Verify signature
gpg --verify execution-court-v1.0.0.tar.gz.sig execution-court-v1.0.0.tar.gz
```

Both must succeed. Any failure indicates a compromised artifact.

---

## Installation

```
tar -xzf execution-court-v1.0.0.tar.gz -C /opt/execution-court/
mkdir -p /var/lib/execution-court/receipts
chmod 700 /var/lib/execution-court/receipts
```

---

## Usage

### OBSERVE Mode (audit only, no enforcement)

```
/opt/execution-court/bin/execution-court \
  --mode=OBSERVE \
  --ruleset=/path/to/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  -- /path/to/process [args...]
```

### ENFORCE Mode (production enforcement)

```
/opt/execution-court/bin/execution-court \
  --mode=ENFORCE \
  --ruleset=/path/to/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  -- /path/to/process [args...]
```

### CONSTRUCT Mode (ruleset generation)

```
/opt/execution-court/bin/execution-court \
  --mode=CONSTRUCT \
  --ruleset=/path/to/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  -- /path/to/process [args...]
```

---

## Core Guarantees

1. No side effect without prior petition
2. No petition without receipt
3. Deterministic adjudication
4. Immutable audit trail
5. Fail-closed semantics

---

## Files

| Path | Purpose |
|------|---------|
| `bin/execution-court` | Primary executable |
| `etc/default-ruleset.json` | Permissive ruleset template |
| `etc/strict-ruleset.json` | Restrictive ruleset template |
| `share/schema/ruleset-schema.json` | Ruleset validation schema |
| `share/schema/receipt-schema.json` | Receipt validation schema |

---

## Documentation

See `DOSSIER.md` for complete technical specification.

---

## Version

1.0.0 (FROZEN)

Semantics are immutable. No behavioral changes will occur under this version number.
