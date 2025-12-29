# OUT-OF-SCOPE DECLARATION

## Execution Court v1.0.0

This document formally enumerates capabilities, features, and behaviors that are explicitly excluded from the v1.0.0 release.

---

## 1. Purpose

This declaration exists to:
- Set clear expectations for evaluators
- Prevent scope creep during deployment
- Document intentional limitations
- Distinguish missing features from deferred features

Items listed here are not bugs. They are deliberate exclusions.

---

## 2. Not Implemented in v1.0.0

The following capabilities do not exist in v1.0.0:

### 2.1 Distributed Operation

**Excluded:** Cross-node coordination, distributed consensus, multi-host enforcement

**Rationale:** v1.0.0 establishes single-node semantics. Distributed operation introduces consensus requirements that complicate the core model.

**Implication:** Each host runs an independent Court instance. No cross-host receipt synchronization. No global ruleset coordination.

### 2.2 Receipt Encryption

**Excluded:** At-rest encryption of receipts, encrypted receipt transport

**Rationale:** Encryption is orthogonal to the Court's core function. Deployment environments vary in their encryption requirements and mechanisms.

**Implication:** Receipts are stored as plaintext JSON. Operators must apply filesystem-level encryption if required.

### 2.3 Real-Time Alerting

**Excluded:** Push notifications, webhook triggers, alert integrations

**Rationale:** Alerting is a downstream concern. The Court produces receipts; what happens next is the operator's decision.

**Implication:** Operators must implement their own receipt monitoring and alerting pipelines.

### 2.4 Remote Ruleset Management

**Excluded:** Hot-reload, remote push, API-driven ruleset updates

**Rationale:** Ruleset changes are security-sensitive operations that should require explicit operator action.

**Implication:** Rulesets are loaded at startup. Changes require Court restart. No remote management interface.

### 2.5 Identity Federation

**Excluded:** LDAP, SAML, OIDC, external identity providers

**Rationale:** v1.0.0 focuses on process-level attribution. Higher-level identity is application-specific.

**Implication:** Petitioner identity is derived from process UID/GID only. No user-level attribution.

### 2.6 Graphical Interface

**Excluded:** Web UI, dashboard, visual ruleset editor

**Rationale:** v1.0.0 is a command-line tool. Graphical interfaces are better provided by downstream tooling.

**Implication:** All interaction via CLI and configuration files.

### 2.7 Non-Linux Platforms

**Excluded:** Windows, macOS, BSD, other operating systems

**Rationale:** v1.0.0 targets Linux x86_64 exclusively to ensure well-defined system call semantics.

**Implication:** No Windows or macOS binaries. No cross-platform support.

### 2.8 ARM Architecture

**Excluded:** ARM64, ARM32, Apple Silicon

**Rationale:** x86_64 is the priority for v1.0.0. ARM support requires additional testing.

**Implication:** No ARM binaries. No Raspberry Pi or Apple M-series support.

### 2.9 Metrics Export

**Excluded:** Prometheus endpoint, StatsD, OpenTelemetry

**Rationale:** Metrics export is better handled by sidecar processes or downstream aggregation.

**Implication:** No built-in metrics endpoint. Monitor via receipts and process inspection.

### 2.10 Receipt Compression

**Excluded:** Compressed receipt storage, archival compression

**Rationale:** Compression adds complexity and latency. Storage is cheap.

**Implication:** Receipts are uncompressed JSON. Operators may apply external compression.

---

## 3. Deferred to Future Versions

The following are planned but not included in v1.0.0:

### 3.1 Distributed Receipt Consensus

**Status:** Under design  
**Target:** v1.2.0 or later

A mechanism for ensuring receipt consistency across multiple Court instances.

### 3.2 Hardware Security Module Integration

**Status:** Under design  
**Target:** v1.1.0 or later

Support for HSM-backed receipt signing and ruleset verification.

### 3.3 Role-Based Petitioner Identity

**Status:** Specified  
**Target:** v1.1.0

Mapping process-level identity to logical roles for policy evaluation.

### 3.4 Ruleset Hot-Reload

**Status:** Under design  
**Target:** v1.1.0 or later

Updating rulesets without Court restart, with transactional semantics.

### 3.5 Native Kubernetes Operator

**Status:** Specified  
**Target:** v1.2.0

A Kubernetes operator for managing Court deployments as custom resources.

### 3.6 ARM64 Support

**Status:** Planned  
**Target:** v1.1.0

Binary support for ARM64 Linux.

### 3.7 Windows Port

**Status:** Exploratory  
**Target:** v2.0.0 or later

Native Windows support with equivalent semantics.

---

## 4. Explicitly Not Planned

The following are not planned for any version:

### 4.1 Automatic Remediation

**Description:** Automatic correction or retry of refused petitions

**Rationale:** The Court is a control layer, not an automation layer. Remediation decisions belong to the governed process or operator.

### 4.2 Machine Learning-Based Ruleset Generation

**Description:** AI-driven policy inference beyond CONSTRUCT mode

**Rationale:** Rulesets are security policy. They must be human-authored and human-reviewed. CONSTRUCT mode provides behavioral data; humans make policy decisions.

### 4.3 Cloud-Hosted Court-as-a-Service

**Description:** Anthropic-operated or third-party-operated Court service

**Rationale:** The Court is infrastructure. It runs in the operator's environment under the operator's control. No cloud dependency.

### 4.4 Graphical Ruleset Editor

**Description:** WYSIWYG or drag-and-drop ruleset authoring

**Rationale:** Rulesets are JSON. They are version-controlled, reviewed, and tested like code. Graphical editors obscure this.

### 4.5 Natural Language Ruleset Authoring

**Description:** "Block all network access" → JSON ruleset

**Rationale:** Natural language is ambiguous. Security policy must be precise. The ruleset schema is the authoritative format.

---

## 5. Boundary Conditions

The following represent operational boundaries, not bugs:

### 5.1 Privileged Operator Bypass

The Court cannot prevent a privileged operator from disabling or circumventing it. This is intentional. The operator owns the system.

### 5.2 Kernel-Level Threats

The Court does not protect against kernel rootkits, hypervisor compromise, or hardware tampering. These are out of scope for user-space software.

### 5.3 Pre-Petition Side Effects

The Court governs registered side effects. Side effects that occur before Court attachment or outside registered paths are not visible.

### 5.4 Governed Process Crash Handling

If the governed process crashes, the Court terminates. In-flight petitions may not receive receipts. This is a fundamental limitation of process attachment.

### 5.5 Receipt Storage Exhaustion

If receipt storage is full, the Court fails closed. New petitions are refused. This is the safe default.

---

## 6. Acknowledgment

This document is part of the v1.0.0 release materials. Evaluators should read it before deployment to ensure alignment between expectations and capabilities.

---

**END OF OUT-OF-SCOPE DECLARATION**
