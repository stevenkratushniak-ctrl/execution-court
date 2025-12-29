# ARTIFACT MANIFEST

## Execution Court v1.0.0

This document enumerates all files included in the v1.0.0 release archive and defines their classification.

---

## 1. Release Archive Structure

```
execution-court-v1.0.0/
├── bin/
│   └── execution-court
├── lib/
│   └── libexecution-court.so
├── etc/
│   ├── default-ruleset.json
│   └── strict-ruleset.json
├── share/
│   ├── schema/
│   │   ├── ruleset-schema.json
│   │   └── receipt-schema.json
│   └── examples/
│       ├── ci-gitlab.yml
│       ├── ci-github.yml
│       ├── systemd-unit.service
│       └── sample-ruleset.json
├── LICENSE
├── VERSION
├── CHANGELOG.md
└── README.md
```

---

## 2. File Descriptions

### bin/execution-court

**Type:** Executable  
**Classification:** IMMUTABLE  
**Size:** Approximately 8 MB  
**Purpose:** Primary Execution Court binary. Interposes on governed processes, evaluates petitions, and emits receipts.

This file MUST NOT be modified. Any modification invalidates the release.

### lib/libexecution-court.so

**Type:** Shared Library  
**Classification:** IMMUTABLE  
**Size:** Approximately 2 MB  
**Purpose:** Shared library for programmatic integration. Allows applications to link directly against the Court for in-process governance.

This file MUST NOT be modified.

### etc/default-ruleset.json

**Type:** Configuration Template  
**Classification:** TEMPLATE  
**Size:** Approximately 2 KB  
**Purpose:** Minimal permissive ruleset. Admits most common operations. Intended as a starting point for OBSERVE mode deployment.

This file SHOULD be copied, not modified in place.

### etc/strict-ruleset.json

**Type:** Configuration Template  
**Classification:** TEMPLATE  
**Size:** Approximately 4 KB  
**Purpose:** Restrictive baseline ruleset. Denies by default, admits only explicitly listed operations. Intended for security-sensitive environments.

This file SHOULD be copied, not modified in place.

### share/schema/ruleset-schema.json

**Type:** JSON Schema  
**Classification:** IMMUTABLE  
**Size:** Approximately 8 KB  
**Purpose:** Formal schema for ruleset validation. All rulesets must conform to this schema.

This file MUST NOT be modified. It defines the v1.0.0 ruleset contract.

### share/schema/receipt-schema.json

**Type:** JSON Schema  
**Classification:** IMMUTABLE  
**Size:** Approximately 6 KB  
**Purpose:** Formal schema for receipt validation. All receipts emitted by v1.0.0 conform to this schema.

This file MUST NOT be modified. It defines the v1.0.0 receipt contract.

### share/examples/ci-gitlab.yml

**Type:** Example Configuration  
**Classification:** REFERENCE  
**Size:** Approximately 1 KB  
**Purpose:** Example GitLab CI configuration demonstrating Court integration.

This file is informational.

### share/examples/ci-github.yml

**Type:** Example Configuration  
**Classification:** REFERENCE  
**Size:** Approximately 1 KB  
**Purpose:** Example GitHub Actions configuration demonstrating Court integration.

This file is informational.

### share/examples/systemd-unit.service

**Type:** Example Configuration  
**Classification:** REFERENCE  
**Size:** Approximately 500 bytes  
**Purpose:** Example systemd unit file for running Court as a service.

This file is informational.

### share/examples/sample-ruleset.json

**Type:** Example Configuration  
**Classification:** REFERENCE  
**Size:** Approximately 3 KB  
**Purpose:** Annotated example ruleset demonstrating common patterns.

This file is informational.

### LICENSE

**Type:** Legal Document  
**Classification:** IMMUTABLE  
**Size:** Approximately 1 KB  
**Purpose:** License terms governing use, modification, and distribution.

This file MUST NOT be modified.

### VERSION

**Type:** Metadata  
**Classification:** IMMUTABLE  
**Size:** 6 bytes  
**Contents:** `1.0.0\n`  
**Purpose:** Machine-readable version identifier.

This file MUST NOT be modified.

### CHANGELOG.md

**Type:** Documentation  
**Classification:** IMMUTABLE  
**Size:** Approximately 2 KB  
**Purpose:** Release history and change documentation.

This file MUST NOT be modified within the release archive.

### README.md

**Type:** Documentation  
**Classification:** REFERENCE  
**Size:** Approximately 3 KB  
**Purpose:** Quick start guide and overview.

This file is informational.

---

## 3. File Classifications

### IMMUTABLE

Files classified as IMMUTABLE:
- Define the behavioral contract of v1.0.0
- MUST NOT be modified under any circumstances
- Modification invalidates the release
- Are covered by the release signature

Immutable files:
- `bin/execution-court`
- `lib/libexecution-court.so`
- `share/schema/ruleset-schema.json`
- `share/schema/receipt-schema.json`
- `VERSION`
- `LICENSE`
- `CHANGELOG.md`

### TEMPLATE

Files classified as TEMPLATE:
- Are provided as starting points
- SHOULD be copied to a separate location before customization
- The originals SHOULD remain unmodified for reference

Template files:
- `etc/default-ruleset.json`
- `etc/strict-ruleset.json`

### REFERENCE

Files classified as REFERENCE:
- Are informational only
- Do not affect system behavior
- May be modified, copied, or ignored

Reference files:
- `share/examples/*`
- `README.md`

---

## 4. Checksums

The following SHA-256 checksums apply to immutable files within the archive:

```
[CHECKSUM]  bin/execution-court
[CHECKSUM]  lib/libexecution-court.so
[CHECKSUM]  share/schema/ruleset-schema.json
[CHECKSUM]  share/schema/receipt-schema.json
[CHECKSUM]  VERSION
[CHECKSUM]  LICENSE
[CHECKSUM]  CHANGELOG.md
```

Actual checksums are populated at release build time.

---

## 5. Runtime Artifacts

The following files are created during operation and are NOT part of the release archive:

### Receipts

**Location:** Operator-specified receipt directory  
**Format:** `{TIMESTAMP}-{SEQUENCE}.receipt.json`  
**Classification:** APPEND-ONLY

Receipts are the authoritative record of all petition attempts.

### Runtime State

**Location:** `/var/lib/execution-court/state/court.state` (default)  
**Classification:** EPHEMERAL

Contains runtime state for recovery. Not authoritative. May be deleted.

### Generated Ruleset (CONSTRUCT mode only)

**Location:** `/var/lib/execution-court/generated/generated-ruleset.json` (default)  
**Classification:** GENERATED

Output of CONSTRUCT mode. Requires human review before use.

---

## 6. Permissions Summary

| File/Directory | Owner | Permissions |
|----------------|-------|-------------|
| `bin/execution-court` | root:root | 755 |
| `lib/libexecution-court.so` | root:root | 644 |
| `etc/*.json` | root:root | 644 |
| `share/schema/*.json` | root:root | 644 |
| Receipt directory | operator | 700 |
| State directory | operator | 700 |

---

**END OF ARTIFACT MANIFEST**
