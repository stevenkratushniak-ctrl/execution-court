# RUNTIME MODES SPECIFICATION

## Execution Court v1.0.0

This document provides formal behavioral definitions for the three runtime modes supported by Execution Court v1.0.0.

---

## 1. Mode Selection

Execution Court operates in exactly one mode at any given time. Mode is specified at startup via the `--mode` flag and cannot be changed without restarting the Court.

Valid mode values:
- `OBSERVE`
- `ENFORCE`
- `CONSTRUCT`

Mode selection is case-sensitive. Invalid mode values cause startup failure.

---

## 2. OBSERVE Mode

### Definition

In OBSERVE mode, the Court intercepts all registered side-effect attempts, evaluates each against the active ruleset, and emits a receipt for every attempt. Regardless of the evaluation outcome, all side effects are permitted to proceed.

### Behavior Table

| Petition Submitted | Ruleset Evaluation | Side Effect Outcome | Receipt Emitted |
|--------------------|--------------------|---------------------|-----------------|
| Yes | Would admit | Proceeds | Yes |
| Yes | Would refuse | Proceeds | Yes |

### Receipt Fields

Receipts generated in OBSERVE mode include:

```json
{
  "mode": "OBSERVE",
  "outcome": "OBSERVED",
  "would_refuse": false,
  "timestamp": "...",
  "petition": { ... },
  "ruleset_hash": "..."
}
```

The `would_refuse` field indicates the outcome that would have occurred under ENFORCE mode:
- `false`: The petition would have been admitted
- `true`: The petition would have been refused

### Use Cases

- Initial deployment to establish baseline behavior
- Ruleset validation before enforcement
- Audit-only requirements where blocking is prohibited
- Regression testing of ruleset changes
- Compliance monitoring without operational impact

### Operational Characteristics

- Zero enforcement risk: no side effects are blocked
- Full visibility: all attempts are logged
- Performance baseline: representative of ENFORCE mode overhead
- Receipt volume: identical to ENFORCE mode

---

## 3. ENFORCE Mode

### Definition

In ENFORCE mode, the Court intercepts all registered side-effect attempts, evaluates each against the active ruleset, and renders a binding decision. Admitted petitions proceed to execution. Refused petitions are blocked, and the governed process receives a refusal signal.

### Behavior Table

| Petition Submitted | Ruleset Evaluation | Side Effect Outcome | Receipt Emitted |
|--------------------|--------------------|---------------------|-----------------|
| Yes | Admit | Proceeds | Yes |
| Yes | Refuse | Blocked | Yes |

### Receipt Fields

Receipts generated in ENFORCE mode include:

```json
{
  "mode": "ENFORCE",
  "outcome": "ADMITTED",
  "timestamp": "...",
  "petition": { ... },
  "ruleset_hash": "..."
}
```

Or for refused petitions:

```json
{
  "mode": "ENFORCE",
  "outcome": "REFUSED",
  "refusal_reason": "...",
  "timestamp": "...",
  "petition": { ... },
  "ruleset_hash": "..."
}
```

The `outcome` field is authoritative:
- `ADMITTED`: The side effect was permitted and executed
- `REFUSED`: The side effect was blocked

### Governed Process Behavior on Refusal

When a petition is refused, the governed process receives a refusal signal. The specific mechanism depends on the integration mode:

- **Library integration**: Function returns error code
- **Process wrapper**: System call returns EPERM
- **IPC integration**: Message indicates refusal

The governed process is responsible for handling refusals gracefully.

### Use Cases

- Production security enforcement
- Compliance-mandated access control
- Side-effect governance in regulated environments
- Defense-in-depth for sensitive operations

### Operational Characteristics

- Active enforcement: violations are blocked
- Production latency: includes adjudication and receipt write time
- Failure mode: fail-closed (ambiguous petitions are refused)
- Receipt volume: identical to OBSERVE mode

---

## 4. CONSTRUCT Mode

### Definition

In CONSTRUCT mode, the Court operates identically to OBSERVE mode with one addition: it accumulates observed behavior and generates a candidate ruleset representing a permissive policy that would admit all observed petitions.

### Behavior Table

| Petition Submitted | Ruleset Evaluation | Side Effect Outcome | Receipt Emitted | Ruleset Updated |
|--------------------|--------------------|---------------------|-----------------|-----------------|
| Yes | Would admit | Proceeds | Yes | No |
| Yes | Would refuse | Proceeds | Yes | Yes |

When a petition is observed that would be refused under the current ruleset, CONSTRUCT mode adds a permissive rule to the generated ruleset.

### Receipt Fields

Receipts generated in CONSTRUCT mode include:

```json
{
  "mode": "CONSTRUCT",
  "outcome": "OBSERVED",
  "would_refuse": true,
  "generated_rule_added": true,
  "timestamp": "...",
  "petition": { ... },
  "ruleset_hash": "..."
}
```

The `generated_rule_added` field indicates whether this observation resulted in a new rule being added to the generated ruleset.

### Generated Ruleset Output

At operator-specified intervals or on shutdown, CONSTRUCT mode writes:

```
/var/lib/execution-court/generated/generated-ruleset.json
```

This file contains a ruleset that would admit all petitions observed during the CONSTRUCT session.

### Generated Ruleset Structure

```json
{
  "generated_at": "2025-12-28T00:00:00Z",
  "source_mode": "CONSTRUCT",
  "observation_count": 1234,
  "rules": [
    {
      "generated_from": "petition_hash_abc123",
      "action": "ADMIT",
      "match": { ... }
    }
  ]
}
```

### Use Cases

- Bootstrapping rulesets for legacy systems
- Discovering actual behavior of undocumented processes
- Migration from uncontrolled to controlled environments
- Baseline generation for policy authoring

### Operational Characteristics

- Zero enforcement risk: identical to OBSERVE mode
- Ruleset generation: additional disk writes for generated rules
- Human review required: generated rulesets are not production-ready
- Memory overhead: maintains in-memory rule accumulator

---

## 5. Mode Comparison

| Property | OBSERVE | ENFORCE | CONSTRUCT |
|----------|---------|---------|-----------|
| Side effects blocked | No | Yes | No |
| Receipts emitted | Yes | Yes | Yes |
| Ruleset evaluated | Yes | Yes | Yes |
| Decisions binding | No | Yes | No |
| Ruleset generated | No | No | Yes |
| Production use | Audit only | Primary | Bootstrap only |
| Fail-closed | N/A | Yes | N/A |

---

## 6. Mode Transitions

There is no runtime mode transition. Changing modes requires:

1. Stopping the current Court instance
2. Starting a new instance with the desired mode

Receipts from different mode sessions can coexist in the same receipt directory. The `mode` field in each receipt indicates the mode under which it was generated.

### Recommended Transition Path

```
CONSTRUCT (bootstrap) → OBSERVE (validate) → ENFORCE (production)
```

1. Run CONSTRUCT to generate initial ruleset
2. Review and refine generated ruleset
3. Run OBSERVE with refined ruleset to validate
4. Confirm no unexpected `would_refuse` entries
5. Transition to ENFORCE

---

**END OF RUNTIME MODES SPECIFICATION**
