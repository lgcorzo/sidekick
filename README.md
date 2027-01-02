<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lgcorzo/sidekick/master/sidekick_logo_dark.png">
  <img alt="sidekick" src="https://raw.githubusercontent.com/lgcorzo/sidekick/master/sidekick_logo.png">
</picture>

![build](https://github.com/lgcorzo/sidekick/workflows/Go/badge.svg) ![license](https://img.shields.io/badge/license-AGPL%20V3-blue)

Maintained fork of [minio/sidekick](https://github.com/minio/sidekick) (archived upstream). It applies security patches and maintenance fixes on top of upstream. Part of the [Dark Gravity](https://github.com/lgcorzo/rust_CACD_autonomous_factory) factory. License: AGPLv3.

> [!NOTE]
> **UPSTREAM STATUS & FORK PURPOSE**: While upstream MinIO has archived or restricted legacy repositories in favor of proprietary distributions, this repository is actively maintained and hardened under `@lgcorzo` as a critical high-performance sidecar proxy for the [Dark Gravity Autonomous CA/CD Factory](https://github.com/lgcorzo/rust_CACD_autonomous_factory).

---

## 🛡️ Dark Gravity Factory: Security Maintenance & Sovereign Rationale

### 1. Why Sovereign Maintenance Continues on this Repository

In the **Dark Gravity Autonomous CA/CD Software Factory**, *sidekick* serves as an essential client-side proxy providing high-performance, low-latency S3 load balancing, automatic failover, and request-level health verification across distributed MinIO storage nodes.

Upstream MinIO's shift toward proprietary AIStor and unannounced deprecations of community utilities creates supply-chain risks. In an autonomous multi-agent engineering factory using mTLS authentication, per-identity access policies, and audit logs:
- **Full Supply-Chain Autonomy:** Zero reliance on upstream breaking license changes or unannounced deprecations.
- **Dark Gravity Factory Core Integration:** Essential sidecar proxy powering autonomous AI agent pipelines, high-throughput storage routing, zero-downtime failover, and gVisor worker isolation.
- **Auditability & Security Maintenance:** Ongoing vulnerability scanning and security patching designed to facilitate auditing and traceability.
- **Ecosystem Interoperability:** Direct integration with the `@lgcorzo` Sovereign Storage & Dark Gravity ecosystem (MinIO Server, MC, KES, Operator, DirectPV, Console, SIMD libraries, etc.).

---

<!--DG:ECOSYSTEM-POINTER-->
## Dark Gravity & Sovereign Storage Ecosystem

This repository is an actively maintained component of the **@lgcorzo Sovereign Storage & Dark Gravity Portfolio** (`63` public repositories: `61` active + `2` archived; `22` non-fork + `41` forks, with `lgcorzo/kes` archived `FROZEN_READONLY`).

Rather than duplicating the full multi-repository catalog inside each fork, the canonical, CI-verified repository map and fork governance policy are maintained in one place:
- **Canonical Repository Map**: <https://lgcorzo.github.io/REPOSITORIES.md>
- **Fork Governance & Policy**: <https://lgcorzo.github.io/fork-policy.html>
- **Unified Ecosystem Portal**: <https://lgcorzo.github.io/start-here/>
<!--/DG:ECOSYSTEM-POINTER-->

---

### 3. Sovereign Maintenance Protocol & CI/CD Lifecycle

```mermaid
flowchart TD
    subgraph "1. Upstream & Vulnerability Tracking"
        UPSTREAM["Upstream Git Repositories"] -->|Weekly Cron Poll| SYNC_WF["GitHub Actions: Upstream Sync"]
        VULN_DB["OSV / NIST NVD / VulnCheck"] -->|Daily Security Scan| SEC_SCAN["Trivy & CodeQL SAST"]
    end

    subgraph "2. Autonomous Remediation (Dark Gravity Factory)"
        SYNC_WF -->|New Commits / Upstream Tags| MERGE_GATE{"Conflict Check"}
        SEC_SCAN -->|CVE Alert Detected| ISSUE_DISPATCH["Dispatch Mission to Hatchet DAG"]
        ISSUE_DISPATCH --> RUSTANT["Rustant Planner Agent"]
        RUSTANT --> ZERO_CLAW["ZeroClaw Dev Agent"]
        ZERO_CLAW -->|AST Surgical Fix| BRANCH_PR["Create Hardened PR"]
    end

    subgraph "3. Automated Verification Matrix"
        MERGE_GATE -->|Fast-Forward / Non-Conflicting| RUN_MATRIX["Comprehensive CI Matrix (23 Checks)"]
        BRANCH_PR --> RUN_MATRIX
        RUN_MATRIX --> TEST_PROXY["test-proxy (Load Balancing & Failover)"]
        RUN_MATRIX --> TEST_HEALTH["test-healthcheck (Readiness API)"]
        RUN_MATRIX --> TEST_RESIL["test-resiliency (Node Outage Recovery)"]
        RUN_MATRIX --> TEST_SEC["CodeQL & VulnCheck SAST"]
    end

    subgraph "4. Supply Chain Artifact Publishing"
        RUN_MATRIX -->|Green Verification| BUILD_ARTIFACTS["Multi-Arch Build (AMD64 / ARM64 / PPC64LE / S390X)"]
        BUILD_ARTIFACTS --> DOCKER_REG["GHCR (ghcr.io/lgcorzo/*)"]
        BUILD_ARTIFACTS --> LOCAL_REG["MicroK8s In-Cluster Registry (localhost:32000)"]
        BUILD_ARTIFACTS --> GH_RELEASES["GitHub Releases + Minisign Signatures"]
    end
```

---

# About sidekick

*sidekick* is a high-performance sidecar load balancer. By attaching a tiny load balancer to each client application process, you can eliminate the need for a centralized load balancer and DNS failover management. *sidekick* automatically avoids sending traffic to failed servers by checking their health via readiness APIs and HTTP error returns.

# Architecture
![architecture](https://raw.githubusercontent.com/lgcorzo/sidekick/master/arch_sidekick.png)

# Install

## Binary Releases

| OS      | ARCH    | Binary                                                                                                 |
|:-------:|:-------:|:------------------------------------------------------------------------------------------------------:|
| Linux   | amd64   | [linux-amd64](https://github.com/lgcorzo/sidekick/releases/latest/download/sidekick-linux-amd64)         |
| Linux   | arm64   | [linux-arm64](https://github.com/lgcorzo/sidekick/releases/latest/download/sidekick-linux-arm64)         |
| Linux   | ppc64le | [linux-ppc64le](https://github.com/lgcorzo/sidekick/releases/latest/download/sidekick-linux-ppc64le)     |
| Linux   | s390x   | [linux-s390x](https://github.com/lgcorzo/sidekick/releases/latest/download/sidekick-linux-s390x)         |
| Apple   | amd64   | [darwin-amd64](https://github.com/lgcorzo/sidekick/releases/latest/download/sidekick-darwin-amd64)       |
| Windows | amd64   | [windows-amd64](https://github.com/lgcorzo/sidekick/releases/latest/download/sidekick-windows-amd64.exe) |

Verify binary integrity with [minisign](https://jedisct1.github.io/minisign/):
```bash
minisign -Vm sidekick-<OS>-<ARCH> -P RWTx5Zr1tiHQLwG9keckT0c45M3AGeHD6IvimQHpyRywVWGbP1aVSGav
```

## Docker

Pull container image:
```bash
docker pull ghcr.io/lgcorzo/sidekick:latest
```

## Build from Source

```bash
go install -v github.com/lgcorzo/sidekick@latest
```

> [!IMPORTANT]
> Requires Go 1.24 or higher.

# Usage

```
NAME:
  sidekick - High-Performance sidecar load-balancer

USAGE:
  sidekick - [FLAGS] SITE1 [SITE2..]

FLAGS:
  --address value, -a value           listening address for sidekick (default: ":8080")
  --health-path value, -p value       health check path
  --read-health-path value, -r value  health check path for read access - valid only for failover site
  --health-port value                 health check port (default: 0)
  --health-duration value, -d value   health check duration in seconds (default: 5s)
  --health-timeout value              health check timeout in seconds (default: 10s)
  --insecure, -i                      disable TLS certificate verification
  --rr-dns-mode                       enable round-robin DNS mode
  --log, -l                           enable logging
  --trace value, -t value             enable request tracing - valid values are [all,application,minio] (default: "all")
  --quiet, -q                         disable console messages
  --json                              output sidekick logs and trace in json format
  --debug                             output verbose trace
  --cacert value                      CA certificate to verify peer against
  --client-cert value                 client certificate file
  --client-key value                  client private key file
  --cert value                        server certificate file
  --key value                         server private key file
  --pprof :1337                       start and listen for profiling on the specified address (e.g. :1337)
  --dns-ttl value                     choose custom DNS TTL value for DNS refreshes for load balanced endpoints (default: 10m0s)
  --errors, -e                        filter out any non-error responses
  --status-code value                 filter by given status code
  --host-balance value                specify the algorithm to select backend host when load balancing, supported values are 'least', 'random' (default: "least")
  --help, -h                          show help
  --version, -v                       print the version
```

## Examples

### Load balance across a web service using DNS provided IPs.
```bash
$ sidekick --health-path=/ready http://myapp.myorg.dom
```

### Load balance across 4 MinIO Servers.
```bash
$ sidekick --health-path=/minio/health/ready --address :8000 http://minio{1...4}:9000
```

### Load balance across two sites with four servers each
```bash
$ sidekick --health-path=/minio/health/ready http://site1-minio{1...4}:9000 http://site2-minio{1...4}:9000
```

## Realworld Example with spark-operator

With spark as *driver* and sidecars as *executor*, first install spark-operator and MinIO on your Kubernetes cluster.

### Configure *spark-operator*

```bash
helm repo add spark-operator https://googlecloudplatform.github.io/spark-on-k8s-operator
helm --namespace spark-operator install spark-operator spark-operator/spark-operator --create-namespace --set sparkJobNamespace=spark-operator --set enableWebhook=true
```

### Install *MinIO*. 

```bash
helm repo add minio-operator https://operator.min.io/
helm install operator minio-operator/operator --namespace minio-operator --create-namespace
  
helm install myminio minio-operator/tenant --namespace tenant-sidekick --create-namespace && \
kubectl --namespace tenant-sidekick patch tenant myminio --type='merge' -p '{"spec":{"requestAutoCert":false}}'
```

Once the tenant pods are running, port-forward the minio headless service to access it locally:
```bash
kubectl --namespace tenant-sidekick port-forward svc/myminio-hl 9000 &
```

Configure [`mc`](https://github.com/lgcorzo/mc) and upload test data:
```bash
mc alias set myminio http://localhost:9000 minio minio123
mc mb myminio/mybucket
mc cp /etc/hosts myminio/mybucket/mydata.txt
```

### Run Spark Job with Sidekick

```yaml
cat << EOF > spark-job.yaml
apiVersion: "sparkoperator.k8s.io/v1beta2"
kind: SparkApplication
metadata:
  name: spark-minio-app
  namespace: spark-operator
spec:
  sparkConf:
    spark.kubernetes.allocation.batch.size: "50"
  hadoopConf:
    "fs.s3a.endpoint": "http://10.43.141.149:80"
    "fs.s3a.access.key": "minio"
    "fs.s3a.secret.key": "minio123"
    "fs.s3a.path.style.access": "true"
    "fs.s3a.impl": "org.apache.hadoop.fs.s3a.S3AFileSystem"
  type: Scala
  sparkVersion: 2.4.5
  mode: cluster
  image: minio/spark:v2.4.5-hadoop-3.1
  imagePullPolicy: Always
  restartPolicy:
      type: OnFailure
      onFailureRetries: 3
      onFailureRetryInterval: 10
      onSubmissionFailureRetries: 5
      onSubmissionFailureRetryInterval: 20
  mainClass: org.apache.spark.examples.JavaWordCount
  mainApplicationFile: "local:///opt/spark/examples/target/original-spark-examples_2.11-2.4.6-SNAPSHOT.jar"
  arguments:
  - "s3a://mybucket/mydata.txt"
  driver:
    cores: 1
    memory: "512m"
    labels:
      version: 2.4.5
    sidecars:
    - name: minio-lb
      image: "ghcr.io/lgcorzo/sidekick:latest"
      imagePullPolicy: Always
      args: ["--health-path", "/minio/health/ready", "--address", ":8080", "http://myminio-pool-0-{0...3}.myminio-hl.tenant-sidekick.svc.cluster.local:9000"]
      ports:
        - containerPort: 9000
          protocol: http
  executor:
    cores: 2
    instances: 4
    memory: "1024m"
    labels:
      version: 2.4.5
    sidecars:
    - name: minio-lb
      image: "ghcr.io/lgcorzo/sidekick:latest"
      imagePullPolicy: Always
      args: ["--health-path", "/minio/health/ready", "--address", ":8080", "http://myminio-pool-0-{0...3}.myminio-hl.tenant-sidekick.svc.cluster.local:9000"]
      ports:
        - containerPort: 9000
          protocol: http
EOF
```

Execute the job:
```bash
kubectl create clusterrolebinding spark-role --clusterrole=edit --serviceaccount=spark-operator:default --namespace=spark-operator
kubectl create -f spark-job.yaml
kubectl --namespace spark-operator logs -f spark-minio-app-driver
```

## License

*sidekick* source code is released under the GNU Affero General Public License v3.0 (AGPLv3).

---

### Fork Maintenance & Agent Transparency

- **Changes vs. Upstream:** Security dependency updates, CI/CD workflow fixes, and CodeQL remediation are tracked in the [commit history](https://github.com/lgcorzo/sidekick/commits) and [Pull Requests](https://github.com/lgcorzo/sidekick/pulls?q=is%3Apr).
- **Agent Tagging (`[agent]`):** Commits and pull requests generated automatically by agents in the Dark Gravity pipeline are prefixed with `[agent]` to distinguish automated maintenance from manual work.
