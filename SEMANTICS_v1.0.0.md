# EXECUTION COURT v1.0.0

## TECHNICAL DOSSIER

**Classification:** UNCLASSIFIED  
**Document Version:** 1.0.0  
**Release Date:** 2025-12-28  
**Status:** FROZEN

---

## 1. SYSTEM DEFINITION

Execution Court is a deterministic control layer that governs the execution of side effects within a computational environment. It operates on a single invariant: no side effect executes without prior admission, and every attempt produces a signed receipt.

The system interposes between intent and effect. When a process requests to perform a side effect, that request is submitted as a petition. The Court evaluates the petition against its ruleset and renders one of two outcomes: admission or silent refusal. There is no third state.

Execution Court does not replace the underlying runtime, scheduler, or operating system. It is a gate, not a replacement.

---

## 2. ENFORCEMENT MODEL

### 2.1 Core Invariant

Every side-effect attempt MUST produce exactly one of:

1. An admission receipt followed by execution
2. A refusal receipt with no execution

There is no silent pass-through. There is no execution without petition. There is no petition without receipt.

### 2.2 What the System Enforces

The following behaviors are guaranteed under correct deployment:

- **Petition-before-effect**: No side effect can occur unless a petition was submitted and admitted.
- **Receipt-or-nonexistence**: Every petition attempt generates a receipt. If no receipt exists, no attempt occurred.
- **Deterministic adjudication**: Given identical petition and ruleset, the same outcome is produced.
- **Immutable audit trail**: Receipts, once written, cannot be modified or deleted by the governed process.
- **Fail-closed semantics**: If the Court cannot render a decision, the petition is refused.

### 2.3 What the System Guarantees

The following properties hold when the system is operating within its defined boundaries:

- Every side-effect attempt is logged with cryptographic integrity.
- No admitted operation can occur without a corresponding receipt.
- The ruleset in effect at petition time is recorded in the receipt.
- Temporal ordering of receipts is preserved.
- The system cannot be silently bypassed from within the governed execution context.

### 2.4 What the System Does NOT Do

The following are explicitly outside the scope of Execution Court v1.0.0:

- It does not prevent a privileged operator from disabling the Court.
- It does not protect against hardware-level compromise.
- It does not validate the correctness of the side effect itself.
- It does not enforce policy across network boundaries.
- It does not authenticate the identity of the petitioner beyond process-level attribution.
- It does not encrypt receipts at rest (this is deferred to the deployment environment).
- It does not provide real-time alerting (this is a downstream concern).

---

## 3. THREAT MODEL

### 3.1 Assumptions

Execution Court v1.0.0 is designed under the following assumptions:

1. The deployment host is not compromised at the kernel level.
2. The Court binary and configuration have not been tampered with post-installation.
3. The receipt storage location is append-only or write-protected against the governed process.
4. The operator deploying the Court has verified the artifact integrity prior to installation.
5. The ruleset is authored by a trusted party and has not been modified by the governed process.

### 3.2 In-Scope Threats

The system is designed to detect or prevent:

- Unauthorized side-effect execution by governed processes
- Unlogged side-effect attempts
- Retroactive modification of execution history
- Silent failures that would allow untracked operations
- Ruleset circumvention by the governed process

### 3.3 Out-of-Scope Threats

The following are not addressed by v1.0.0:

- Kernel-level rootkits or hypervisor compromise
- Physical access attacks
- Side-channel attacks
- Denial of service against the Court itself
- Compromise of the operator or deployment pipeline
- Network-based attacks against distributed deployments

---

## 4. OPERATIONAL BOUNDARIES

### 4.1 Scope of Governance

Execution Court governs side effects that are:

- Explicitly registered in the governed process manifest
- Routed through the Court's interposition layer
- Declared in the active ruleset

Side effects not registered or routed are outside the Court's visibility.

### 4.2 Resource Constraints

The following operational limits apply:

- Maximum concurrent petitions: Configurable, default 1024
- Maximum receipt size: 64 KB
- Maximum ruleset size: 16 MB
- Minimum receipt storage: 1 GB recommended for production
- Receipt retention: Operator-defined, no automatic expiration

### 4.3 Latency Characteristics

Petition adjudication adds overhead to each governed operation. Typical latency:

- Simple rule match: < 1 ms
- Complex ruleset (1000+ rules): 1-5 ms
- Receipt write (local SSD): 1-3 ms

Operators should benchmark against their specific workload before production deployment.

---

## 5. RUNTIME MODES

Execution Court operates in exactly one of three modes at any given time. Mode selection occurs at startup and cannot be changed without restart.

### 5.1 OBSERVE Mode

**Behavior:** The Court intercepts all registered side-effect attempts, evaluates them against the ruleset, and emits receipts. However, no petition is refused. All side effects proceed regardless of adjudication outcome.

**Use Case:** Initial deployment, baseline establishment, ruleset validation, audit-only requirements.

**Receipt Marking:** Receipts indicate `mode: OBSERVE` and include a `would_refuse` boolean field showing what would have occurred under ENFORCE.

**Operational Note:** OBSERVE mode provides full visibility without enforcement risk. It is the recommended starting mode for any new deployment.

### 5.2 ENFORCE Mode

**Behavior:** The Court intercepts all registered side-effect attempts, evaluates them against the ruleset, and enforces the outcome. Admitted petitions proceed. Refused petitions are blocked, and the governed process receives a refusal signal.

**Use Case:** Production enforcement, security-critical environments, compliance-driven deployments.

**Receipt Marking:** Receipts indicate `mode: ENFORCE` and include the final `outcome` field as either `ADMITTED` or `REFUSED`.

**Operational Note:** ENFORCE mode is the primary operational mode. Transition from OBSERVE to ENFORCE should occur only after ruleset validation.

### 5.3 CONSTRUCT Mode

**Behavior:** The Court operates in OBSERVE mode but additionally generates a candidate ruleset based on observed behavior. The generated ruleset represents a permissive baseline derived from actual execution patterns.

**Use Case:** Ruleset authoring, behavior discovery, migration from uncontrolled environments.

**Receipt Marking:** Receipts indicate `mode: CONSTRUCT`. A separate artifact `generated-ruleset.json` is produced at operator-specified intervals or on shutdown.

**Operational Note:** CONSTRUCT mode is a bootstrap mechanism. The generated ruleset is a starting point, not a production-ready policy. Human review is required before promotion.

---

## 6. INSTALLATION AND EXECUTION

### 6.1 Prerequisites

- Linux x86_64 (kernel 5.4 or later)
- 512 MB available RAM
- 1 GB available disk for receipt storage
- Write access to designated receipt directory
- Read access to ruleset file

### 6.2 Installation Procedure

1. Obtain the release archive: `execution-court-v1.0.0.tar.gz`
2. Verify integrity (see Section 7)
3. Extract to target directory:
   ```
   tar -xzf execution-court-v1.0.0.tar.gz -C /opt/execution-court/
   ```
4. Set ownership and permissions:
   ```
   chown -R root:root /opt/execution-court/
   chmod 755 /opt/execution-court/bin/execution-court
   chmod 644 /opt/execution-court/etc/default-ruleset.json
   ```
5. Create receipt storage directory:
   ```
   mkdir -p /var/lib/execution-court/receipts
   chmod 700 /var/lib/execution-court/receipts
   ```

### 6.3 Execution in OBSERVE Mode

```
/opt/execution-court/bin/execution-court \
  --mode=OBSERVE \
  --ruleset=/opt/execution-court/etc/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  --target-pid=<PID>
```

Or attach at process launch:

```
/opt/execution-court/bin/execution-court \
  --mode=OBSERVE \
  --ruleset=/opt/execution-court/etc/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  -- /path/to/governed-process [args...]
```

### 6.4 Execution in ENFORCE Mode

```
/opt/execution-court/bin/execution-court \
  --mode=ENFORCE \
  --ruleset=/opt/execution-court/etc/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  -- /path/to/governed-process [args...]
```

### 6.5 CI/CD Integration

Execution Court integrates with CI runners and automation systems without replacing them. The Court wraps the target process; the runner invokes the Court.

Example GitLab CI configuration:

```yaml
test:
  script:
    - /opt/execution-court/bin/execution-court \
        --mode=ENFORCE \
        --ruleset=./ci-ruleset.json \
        --receipts=./receipts \
        -- pytest tests/
  artifacts:
    paths:
      - receipts/
```

Example GitHub Actions configuration:

```yaml
- name: Run tests under Execution Court
  run: |
    /opt/execution-court/bin/execution-court \
      --mode=ENFORCE \
      --ruleset=./ci-ruleset.json \
      --receipts=./receipts \
      -- npm test
```

The Court does not modify the runner, does not require elevated privileges beyond those needed by the governed process, and produces receipts as standard artifacts.

---

## 7. VERIFICATION PROCEDURE

### 7.1 Artifact Integrity

Every official release includes:

- `execution-court-v1.0.0.tar.gz` - The release archive
- `execution-court-v1.0.0.tar.gz.sha256` - SHA-256 checksum
- `execution-court-v1.0.0.tar.gz.sig` - Detached GPG signature

### 7.2 Checksum Verification

```
sha256sum -c execution-court-v1.0.0.tar.gz.sha256
```

Expected output:
```
execution-court-v1.0.0.tar.gz: OK
```

Any other output indicates a corrupted or tampered artifact. Do not proceed.

### 7.3 Signature Verification

Import the release signing key (if not already present):

```
gpg --import execution-court-release-key.asc
```

Verify the signature:

```
gpg --verify execution-court-v1.0.0.tar.gz.sig execution-court-v1.0.0.tar.gz
```

Expected output includes:
```
gpg: Good signature from "Execution Court Release Signing Key"
```

If the signature is invalid or the key is not trusted, do not proceed.

### 7.4 Offline Verification

All verification steps can be performed offline. No network access is required after artifact download. The checksum file and signature file are self-contained.

### 7.5 Valid vs Invalid Artifact

**Valid artifact:**
- SHA-256 checksum matches
- GPG signature verifies against the release key
- Archive extracts without error
- Extracted binary matches embedded version string (`execution-court --version` returns `1.0.0`)

**Invalid artifact:**
- Checksum mismatch
- Signature verification failure
- Extraction errors
- Version string mismatch
- Missing files from expected manifest

An invalid artifact MUST NOT be deployed.

---

## 8. DIRECTORY LAYOUT AND ARTIFACT CONTENTS

### 8.1 Release Archive Contents

```
execution-court-v1.0.0/
├── bin/
│   └── execution-court          # Primary executable (immutable)
├── lib/
│   └── libexecution-court.so    # Shared library for programmatic integration
├── etc/
│   ├── default-ruleset.json     # Minimal permissive ruleset template
│   └── strict-ruleset.json      # Restrictive baseline ruleset template
├── share/
│   ├── schema/
│   │   ├── ruleset-schema.json  # JSON Schema for ruleset validation
│   │   └── receipt-schema.json  # JSON Schema for receipt validation
│   └── examples/
│       ├── ci-integration.md    # CI/CD integration examples
│       └── systemd-unit.md      # systemd service configuration
├── LICENSE                      # License terms
├── VERSION                      # Version string: 1.0.0
├── CHANGELOG.md                 # Release history
└── README.md                    # Quick start guide
```

### 8.2 File Classifications

**Immutable Files (MUST NOT be modified):**
- `bin/execution-court`
- `lib/libexecution-court.so`
- `share/schema/ruleset-schema.json`
- `share/schema/receipt-schema.json`
- `VERSION`
- `LICENSE`

**Template Files (SHOULD be copied, not modified in place):**
- `etc/default-ruleset.json`
- `etc/strict-ruleset.json`

**Reference Files (informational):**
- `share/examples/*`
- `CHANGELOG.md`
- `README.md`

### 8.3 Runtime Artifacts

During operation, the Court produces:

```
/var/lib/execution-court/
├── receipts/
│   ├── 2025-12-28T00-00-00Z-0001.receipt.json
│   ├── 2025-12-28T00-00-00Z-0002.receipt.json
│   └── ...
├── state/
│   └── court.state              # Current runtime state (non-authoritative)
└── generated/
    └── generated-ruleset.json   # CONSTRUCT mode output (when applicable)
```

Receipt files are append-only from the perspective of the governed process.

---

## 9. OUT-OF-SCOPE FOR v1.0.0

The following capabilities are intentionally excluded from this release:

### 9.1 Not Implemented

- **Distributed coordination**: v1.0.0 operates on a single host. Cross-node enforcement is not supported.
- **Receipt encryption**: Receipts are stored in plaintext JSON. Encryption is delegated to the deployment environment.
- **Real-time alerting**: The Court does not emit alerts. Downstream systems must consume receipts.
- **Remote ruleset updates**: Rulesets must be deployed via file replacement and Court restart.
- **Identity federation**: Petitioner identity is derived from process UID/GID only.
- **Graphical interface**: All interaction is via command line and configuration files.
- **Windows support**: Only Linux x86_64 is supported in v1.0.0.
- **ARM architecture**: Not supported in v1.0.0.

### 9.2 Deferred to Future Versions

- Distributed receipt consensus
- Hardware security module (HSM) integration
- Role-based petitioner identity
- Ruleset hot-reload without restart
- Receipt compression and archival
- Native Kubernetes operator
- ARM64 support
- Windows port

### 9.3 Explicitly Not Planned

- Automatic remediation of refused petitions
- Machine learning-based ruleset generation
- Cloud-hosted Court-as-a-Service

---

## 10. DOCUMENT CONTROL

**Document Identifier:** EC-DOSSIER-1.0.0  
**Effective Date:** 2025-12-28  
**Supersedes:** None  
**Next Review:** Upon v1.1.0 release or 12 months, whichever occurs first

This document describes the v1.0.0 release only. It does not apply to prior development versions or subsequent releases.

---

**END OF DOSSIER**
