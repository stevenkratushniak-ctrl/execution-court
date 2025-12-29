# INSTALLATION AND OPERATIONS GUIDE

## Execution Court v1.0.0

This document provides detailed procedures for installing, configuring, and operating Execution Court v1.0.0.

---

## 1. System Requirements

### Hardware

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 1 core | 2+ cores |
| RAM | 512 MB | 2 GB |
| Disk (receipts) | 1 GB | 10 GB+ |
| Disk (installation) | 50 MB | 50 MB |

### Software

| Requirement | Version |
|-------------|---------|
| Linux kernel | 5.4 or later |
| Architecture | x86_64 |
| glibc | 2.31 or later |
| GPG (for verification) | 2.2 or later |

### Permissions

The Court binary requires:
- Read access to the ruleset file
- Write access to the receipt directory
- Sufficient privileges to attach to the governed process

Root is not required if the operator has appropriate capabilities.

---

## 2. Pre-Installation

### Download Artifacts

Obtain the following files from the official distribution point:

- `execution-court-v1.0.0.tar.gz`
- `execution-court-v1.0.0.tar.gz.sha256`
- `execution-court-v1.0.0.tar.gz.sig`
- `execution-court-release-key.asc`

### Verify Artifacts

Follow the procedures in VERIFICATION.md. Do not proceed until verification succeeds.

---

## 3. Installation

### Standard Installation (system-wide)

```bash
# Extract to /opt
sudo tar -xzf execution-court-v1.0.0.tar.gz -C /opt/

# Set ownership
sudo chown -R root:root /opt/execution-court-v1.0.0/

# Set permissions
sudo chmod 755 /opt/execution-court-v1.0.0/bin/execution-court
sudo chmod 644 /opt/execution-court-v1.0.0/etc/*.json

# Create symlink for convenience
sudo ln -s /opt/execution-court-v1.0.0 /opt/execution-court

# Create receipt storage
sudo mkdir -p /var/lib/execution-court/receipts
sudo chmod 700 /var/lib/execution-court/receipts
```

### User-Local Installation

```bash
# Extract to home directory
tar -xzf execution-court-v1.0.0.tar.gz -C ~/

# Create receipt storage
mkdir -p ~/.execution-court/receipts
chmod 700 ~/.execution-court/receipts
```

### Containerized Installation

```dockerfile
FROM ubuntu:24.04
COPY execution-court-v1.0.0.tar.gz /tmp/
RUN tar -xzf /tmp/execution-court-v1.0.0.tar.gz -C /opt/ && \
    rm /tmp/execution-court-v1.0.0.tar.gz && \
    mkdir -p /var/lib/execution-court/receipts
ENTRYPOINT ["/opt/execution-court-v1.0.0/bin/execution-court"]
```

---

## 4. Configuration

### Ruleset Location

The Court requires a ruleset file. Copy a template and customize:

```bash
cp /opt/execution-court/etc/default-ruleset.json /etc/execution-court/ruleset.json
```

Or for restrictive baseline:

```bash
cp /opt/execution-court/etc/strict-ruleset.json /etc/execution-court/ruleset.json
```

### Receipt Storage

Receipts are written to the directory specified by `--receipts`. Requirements:

- Must be writable by the Court process
- Should be on storage with low latency
- Should have sufficient capacity for expected receipt volume
- Should be append-only or protected against governed process modification

### Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `EC_RULESET` | Default ruleset path | None |
| `EC_RECEIPTS` | Default receipt directory | None |
| `EC_MODE` | Default runtime mode | None |
| `EC_LOG_LEVEL` | Log verbosity (error, warn, info, debug) | info |

Command-line arguments override environment variables.

---

## 5. Execution

### Command-Line Syntax

```
execution-court [OPTIONS] -- COMMAND [ARGS...]
```

### Required Options

| Option | Description |
|--------|-------------|
| `--mode=MODE` | Runtime mode: OBSERVE, ENFORCE, or CONSTRUCT |
| `--ruleset=PATH` | Path to ruleset file |
| `--receipts=PATH` | Path to receipt storage directory |

### Optional Options

| Option | Description | Default |
|--------|-------------|---------|
| `--log-level=LEVEL` | Log verbosity | info |
| `--max-concurrent=N` | Maximum concurrent petitions | 1024 |
| `--receipt-flush=MODE` | Receipt flush strategy: sync, async, batch | sync |
| `--construct-interval=SECS` | CONSTRUCT mode ruleset write interval | 60 |

### Attaching to Running Process

```bash
execution-court \
  --mode=OBSERVE \
  --ruleset=/etc/execution-court/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  --target-pid=12345
```

### Wrapping Process Launch

```bash
execution-court \
  --mode=ENFORCE \
  --ruleset=/etc/execution-court/ruleset.json \
  --receipts=/var/lib/execution-court/receipts \
  -- /usr/bin/my-application --config /etc/app.conf
```

---

## 6. CI/CD Integration

### General Pattern

The Court wraps the test or build command. The CI runner invokes the Court.

```
[CI Runner] → [execution-court] → [governed command]
```

Receipts are collected as build artifacts.

### GitLab CI

```yaml
stages:
  - test

governed-test:
  stage: test
  script:
    - /opt/execution-court/bin/execution-court \
        --mode=ENFORCE \
        --ruleset=./ci-ruleset.json \
        --receipts=./receipts \
        -- pytest tests/
  artifacts:
    when: always
    paths:
      - receipts/
    expire_in: 30 days
```

### GitHub Actions

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Execution Court
        run: |
          tar -xzf execution-court-v1.0.0.tar.gz -C /opt/
          mkdir -p ./receipts
      
      - name: Run governed tests
        run: |
          /opt/execution-court-v1.0.0/bin/execution-court \
            --mode=ENFORCE \
            --ruleset=./ci-ruleset.json \
            --receipts=./receipts \
            -- npm test
      
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: receipts
          path: receipts/
```

### Jenkins

```groovy
pipeline {
    agent any
    stages {
        stage('Test') {
            steps {
                sh '''
                    /opt/execution-court/bin/execution-court \
                        --mode=ENFORCE \
                        --ruleset=./ci-ruleset.json \
                        --receipts=./receipts \
                        -- ./gradlew test
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'receipts/**'
                }
            }
        }
    }
}
```

### Drone

```yaml
steps:
  - name: governed-test
    commands:
      - /opt/execution-court/bin/execution-court \
          --mode=ENFORCE \
          --ruleset=./ci-ruleset.json \
          --receipts=./receipts \
          -- cargo test
```

---

## 7. systemd Integration

### Service Unit

Create `/etc/systemd/system/execution-court@.service`:

```ini
[Unit]
Description=Execution Court for %i
After=network.target

[Service]
Type=simple
ExecStart=/opt/execution-court/bin/execution-court \
    --mode=ENFORCE \
    --ruleset=/etc/execution-court/%i-ruleset.json \
    --receipts=/var/lib/execution-court/receipts/%i \
    -- /usr/bin/%i
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Usage

```bash
# Enable and start for a specific service
sudo systemctl enable execution-court@myapp
sudo systemctl start execution-court@myapp

# View logs
sudo journalctl -u execution-court@myapp
```

---

## 8. Receipt Management

### Receipt Format

Each receipt is a single JSON file:

```
receipts/2025-12-28T14-30-00Z-0001.receipt.json
```

Filename format: `{ISO8601_TIMESTAMP}-{SEQUENCE}.receipt.json`

### Receipt Retention

The Court does not automatically delete receipts. Retention is an operator responsibility.

Recommended approaches:

- Rotate via logrotate
- Archive to cold storage after N days
- Forward to log aggregation system

### Receipt Validation

Validate receipts against the schema:

```bash
# Using jsonschema
pip install jsonschema
jsonschema --instance receipt.json \
    /opt/execution-court/share/schema/receipt-schema.json
```

### Receipt Volume Estimation

| Governed Operations/Hour | Receipt Size (avg) | Storage/Day |
|--------------------------|-------------------|-------------|
| 100 | 2 KB | 5 MB |
| 1,000 | 2 KB | 50 MB |
| 10,000 | 2 KB | 500 MB |
| 100,000 | 2 KB | 5 GB |

Plan storage accordingly.

---

## 9. Monitoring

### Health Check

```bash
# Verify process is running
pgrep -f execution-court

# Verify receipts are being written
ls -lt /var/lib/execution-court/receipts/ | head
```

### Metrics Endpoint

v1.0.0 does not include a metrics endpoint. Monitor via:

- Receipt file count and age
- Process resource usage
- Governed process behavior

### Log Analysis

```bash
# Count refused petitions in last hour
find /var/lib/execution-court/receipts/ -mmin -60 -exec grep -l '"outcome": "REFUSED"' {} \; | wc -l

# List all refusal reasons
grep -h '"refusal_reason"' /var/lib/execution-court/receipts/*.json | sort | uniq -c
```

---

## 10. Troubleshooting

### Court Fails to Start

| Symptom | Cause | Resolution |
|---------|-------|------------|
| "Ruleset not found" | Missing or inaccessible ruleset | Verify path and permissions |
| "Invalid ruleset" | Malformed JSON or schema violation | Validate against schema |
| "Receipt directory not writable" | Permission denied | Check directory permissions |
| "Cannot attach to process" | Insufficient privileges | Run with appropriate capabilities |

### Governed Process Fails

| Symptom | Cause | Resolution |
|---------|-------|------------|
| All operations refused | Ruleset too restrictive | Review ruleset, use OBSERVE mode |
| Performance degradation | Receipt write latency | Use faster storage, async flush |
| Process crash on refusal | No refusal handling | Add refusal handling to application |

### Receipt Issues

| Symptom | Cause | Resolution |
|---------|-------|------------|
| Receipts not appearing | Write failure | Check disk space and permissions |
| Receipts corrupted | Disk failure or interruption | Restore from backup, investigate cause |
| Receipt directory full | No retention policy | Implement archival/rotation |

---

**END OF INSTALLATION AND OPERATIONS GUIDE**
