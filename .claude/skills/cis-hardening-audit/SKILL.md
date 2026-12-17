---
name: cis-hardening-audit
description: Audit infrastructure-as-code and deployment config for hardening issues using CIS Benchmarks practice. Covers Dockerfiles and Compose, Kubernetes manifests and Helm, Terraform / CloudFormation for AWS, Azure, and GCP, Linux host scripts, and web server and database configs. Read-only. Use when the user asks for a CIS audit, infrastructure hardening, container/k8s/cloud misconfiguration review, or "is my Docker/K8s/Terraform secure".
---

# CIS Benchmarks hardening audit

CIS Benchmarks are consensus hardening guides from the Center for Internet Security, with one benchmark per technology. They come in two profiles:
- **Level 1**: practical, low-impact settings. This is the default target.
- **Level 2**: defense in depth. It may reduce functionality and is meant for high-security environments.

The official benchmarks are free PDFs that require registration, and their item numbers change between versions. **Do not cite CIS item numbers unless you have the benchmark document in hand.** Cite the control by name, and say which benchmark it belongs to (e.g. "CIS Docker Benchmark: container runs as non-root").

## Rules

- Read-only. Never apply changes, run `terraform apply`, or contact cloud APIs.
- Scanners, if installed, may be run on local files: `checkov -d .`, `trivy config .`, `kube-score`, `hadolint`, `tfsec`. Verify their results by reading the files, and report the scanner rule IDs as well. Do not install scanners without asking. Never run `docker-bench-security` or `kube-bench` on hosts unless the user asks, because they inspect live systems.
- Report only what is in the files. State the live settings the files cannot show.

## Checklist by technology (detect which apply)

**Docker (CIS Docker Benchmark: images, build files, container runtime)**
- The image runs as a non-root `USER`.
- The base image is pinned by tag and digest, and is minimal or distroless.
- There are no secrets in `ENV`, `ARG`, or `COPY`, and `.dockerignore` excludes `.env` and `.git`.
- `COPY` is used instead of `ADD`, and there is no `curl | sh`.
- A `HEALTHCHECK` is present.
- No `--privileged` and no `cap_add: ALL`; capabilities are dropped (`cap_drop: [ALL]`).
- `read_only: true` rootfs, `no-new-privileges:true`, and memory/CPU/PID limits.
- No `/var/run/docker.sock` mount, no host network/PID/IPC, and no sensitive host paths mounted.

**Kubernetes (CIS Kubernetes Benchmark: policies, worker and control-plane config)**
- `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `privileged: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, and a `seccompProfile` of `RuntimeDefault`.
- No `hostNetwork`, `hostPID`, `hostIPC`, or `hostPath`.
- Resource requests and limits are set, and images are pinned by digest.
- No `cluster-admin` bindings to service accounts, no wildcard RBAC verbs or resources, and `automountServiceAccountToken: false` when not needed.
- Default-deny NetworkPolicy and Pod Security Admission `restricted` labels on namespaces.
- Secrets are not in plain manifests: use an external secrets store, sealed secrets, or encryption at rest.

**Cloud IaC (CIS AWS / Azure / GCP Foundations)**
- No public storage buckets or blobs, and block-public-access is enabled.
- Encryption at rest is on (S3/EBS/RDS/KMS, disk encryption), and TLS is enforced.
- No `0.0.0.0/0` ingress on 22, 3389, or database ports.
- IAM: no `*:*` policies, no long-lived access keys in code, MFA for root and admins, and least-privilege roles.
- Logging is on: CloudTrail / Activity Log / Audit Logs on all regions, log file validation, and flow logs.
- KMS key rotation is on and databases are not publicly accessible.

**Linux hosts (CIS distribution benchmarks, from provisioning scripts, Ansible, or cloud-init)**
- SSH: `PermitRootLogin no`, `PasswordAuthentication no`, and strong ciphers.
- A firewall is enabled, unused services are disabled, automatic security updates are on, and auditd or logging is configured.

**Web servers and databases (CIS NGINX / Apache / PostgreSQL / MySQL)**
- Server tokens and version are hidden, TLS 1.2+ only, and security headers are set.
- Directory listing is off.
- The database is not listening on `0.0.0.0` without need, no default or empty passwords, and the app does not connect as the superuser.

## Report

```
## CIS Benchmarks hardening audit (Level 1 target)
Technologies: <Docker, Kubernetes, Terraform-AWS, ...>
Result: <n> findings (<h> High, <m> Medium, <l> Low) across <k> files

| Benchmark | Control | Severity | Location | Fix |
|-----------|---------|----------|----------|-----|
| Docker | Container runs as root | High | Dockerfile:1 (no USER) | add non-root USER |

### Cannot be verified from files
- <live/host settings to check with kube-bench / docker-bench-security / cloud console>
```
