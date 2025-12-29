# VERIFICATION INSTRUCTIONS

## Execution Court v1.0.0

This document describes the procedures for verifying the integrity and authenticity of the Execution Court v1.0.0 release.

---

## 1. Artifact Manifest

A valid release consists of the following files:

| File | Description |
|------|-------------|
| `execution-court-v1.0.0.tar.gz` | Release archive |
| `execution-court-v1.0.0.tar.gz.sha256` | SHA-256 checksum file |
| `execution-court-v1.0.0.tar.gz.sig` | Detached GPG signature |
| `execution-court-release-key.asc` | Release signing public key |

All four files are required for complete verification.

---

## 2. Checksum Verification

The SHA-256 checksum provides integrity verification. It confirms that the archive has not been corrupted or altered in transit.

### Procedure

```bash
sha256sum -c execution-court-v1.0.0.tar.gz.sha256
```

### Expected Output

```
execution-court-v1.0.0.tar.gz: OK
```

### Failure Conditions

Any of the following outputs indicate a verification failure:

```
execution-court-v1.0.0.tar.gz: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
```

**Action on failure:** Do not proceed with installation. Re-download the archive from the official source. If failure persists, contact the release maintainer.

---

## 3. Signature Verification

The GPG signature provides authenticity verification. It confirms that the archive was produced by the release authority and has not been modified.

### Procedure

First, import the release signing key (one-time operation):

```bash
gpg --import execution-court-release-key.asc
```

Then verify the signature:

```bash
gpg --verify execution-court-v1.0.0.tar.gz.sig execution-court-v1.0.0.tar.gz
```

### Expected Output

```
gpg: Signature made [DATE]
gpg: using RSA key [KEY_ID]
gpg: Good signature from "Execution Court Release Signing Key"
```

The critical line is `Good signature`. The date and key ID will vary.

### Trust Warning

If the key has not been marked as trusted, you may see:

```
gpg: WARNING: This key is not certified with a trusted signature!
```

This warning is informational. The signature is still valid. To suppress this warning, trust the key:

```bash
gpg --edit-key [KEY_ID]
gpg> trust
```

### Failure Conditions

Any of the following outputs indicate a verification failure:

```
gpg: BAD signature from "Execution Court Release Signing Key"
```

```
gpg: Can't check signature: No public key
```

```
gpg: Signature made [DATE] using RSA key [UNKNOWN_KEY_ID]
gpg: Can't check signature: public key not found
```

**Action on failure:** Do not proceed with installation. Re-download all artifacts from the official source. If the signing key does not match the expected key, assume compromise.

---

## 4. Archive Extraction Verification

After checksum and signature verification, extract the archive:

```bash
tar -tzf execution-court-v1.0.0.tar.gz
```

This lists the archive contents without extracting. Verify the output matches the expected manifest (see DOSSIER.md Section 8).

Then extract:

```bash
tar -xzf execution-court-v1.0.0.tar.gz
```

### Expected Behavior

Extraction completes silently with exit code 0.

### Failure Conditions

Any of the following indicate a corrupted archive:

```
tar: Error is not recoverable: exiting now
gzip: stdin: unexpected end of file
tar: Child returned status 1
```

**Action on failure:** Do not proceed. Re-download the archive.

---

## 5. Binary Verification

After extraction, verify the binary version:

```bash
./execution-court-v1.0.0/bin/execution-court --version
```

### Expected Output

```
execution-court 1.0.0
```

Any other version string indicates a packaging error or artifact mismatch.

---

## 6. Offline Verification

All verification steps described above can be performed without network access. Once the artifacts are downloaded, no external resources are required.

The checksum file and signature file are self-contained. The signing key, once imported, is stored locally.

---

## 7. Verification Checklist

Use this checklist before any installation:

- [ ] SHA-256 checksum matches
- [ ] GPG signature verifies as "Good signature"
- [ ] Archive extracts without error
- [ ] Binary reports version 1.0.0
- [ ] All expected files present in manifest

All boxes must be checked before proceeding to installation.

---

## 8. Key Fingerprint

For independent verification, the release signing key fingerprint is:

```
[FINGERPRINT TO BE INSERTED AT RELEASE TIME]
```

This fingerprint should be verified through an out-of-band channel before trusting the key.

---

**END OF VERIFICATION INSTRUCTIONS**
