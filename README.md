# DevOps Engineer Guide — Beginner to 5+ Years

![DevOps Engineer Guide](./assets/devops-overview.png)

A practical, production-oriented handbook for learning DevOps from the ground up and progressing toward **mid-level / 5-year DevOps, Cloud, Platform and SRE interviews**.

> **Learning philosophy:** understand the system, practise the workflow, learn how to verify it, and then learn how to recover it when it fails. Memorising commands is not operational competence.

---

## Table of contents

1. [What DevOps is](#1-what-devops-is)
2. [DevOps principles and lifecycle](#2-devops-principles-and-lifecycle)
3. [Prerequisites: Linux, networking and scripting](#3-prerequisites-linux-networking-and-scripting)
4. [Git and collaboration](#4-git-and-collaboration)
5. [Build systems and artifact management](#5-build-systems-and-artifact-management)
6. [CI/CD: Jenkins, GitHub Actions and GitLab CI](#6-cicd-jenkins-github-actions-and-gitlab-ci)
7. [Containers and Docker](#7-containers-and-docker)
8. [Kubernetes and container orchestration](#8-kubernetes-and-container-orchestration)
9. [Infrastructure as Code: Terraform and OpenTofu](#9-infrastructure-as-code-terraform-and-opentofu)
10. [Configuration management: Ansible](#10-configuration-management-ansible)
11. [Cloud engineering: AWS, Azure and GCP](#11-cloud-engineering-aws-azure-and-gcp)
12. [Networking for DevOps](#12-networking-for-devops)
13. [Secrets, identity and security / DevSecOps](#13-secrets-identity-and-security--devsecops)
14. [Observability: metrics, logs and traces](#14-observability-metrics-logs-and-traces)
15. [Reliability engineering and SRE](#15-reliability-engineering-and-sre)
16. [Release, deployment and rollback strategies](#16-release-deployment-and-rollback-strategies)
17. [GitOps and platform engineering](#17-gitops-and-platform-engineering)
18. [Databases, queues and stateful systems](#18-databases-queues-and-stateful-systems)
19. [Cost, capacity and performance](#19-cost-capacity-and-performance)
20. [Production troubleshooting playbook](#20-production-troubleshooting-playbook)
21. [Common errors and practical fixes](#21-common-errors-and-practical-fixes)
22. [Production architecture patterns](#22-production-architecture-patterns)
23. [Hands-on projects](#23-hands-on-projects)
24. [Interview preparation: 0–5+ years](#24-interview-preparation-05-years)
25. [Learning roadmap](#25-learning-roadmap)
26. [Daily operational checklists](#26-daily-operational-checklists)
27. [Command reference](#27-command-reference)
28. [Glossary](#28-glossary)
29. [Official learning resources](#29-official-learning-resources)

---

## 1. What DevOps is

DevOps is a combination of culture, engineering practices and automation that helps development and operations teams deliver software safely and frequently. It is not a single tool, job title or pipeline.

A DevOps engineer helps build and operate the delivery platform: source control, automated builds, tests, artifact storage, infrastructure provisioning, deployment, security, monitoring and incident response.

### What DevOps is — and is not

| DevOps is | DevOps is not |
|---|---|
| Shared responsibility for delivery and operations | A team that receives every task after developers finish |
| Automation with repeatable, reviewable workflows | Blindly running scripts |
| Fast feedback and small changes | Deploying quickly without controls |
| Reliability, security and operability built in | Only installing Jenkins and Docker |
| Continuous improvement based on evidence | A fixed list of tools |

### Typical responsibilities

- Maintain source-control workflows and CI/CD pipelines.
- Build, scan, version and publish application artifacts and container images.
- Provision cloud and on-prem infrastructure using IaC.
- Operate container platforms and Kubernetes workloads.
- Automate configuration, patching and routine operations.
- Manage secrets, identity, network boundaries and policy.
- Instrument services and respond to alerts and incidents.
- Improve deployment safety, availability, recovery and cloud cost.
- Document systems, runbooks, ownership and operational decisions.

### Developer, DevOps, SRE and platform engineering

| Role | Main focus |
|---|---|
| Software developer | Application behaviour, code quality and features |
| DevOps engineer | Delivery automation and operational enablement |
| SRE | Reliability engineering, SLOs, toil reduction and incident response |
| Platform engineer | Internal platforms and reusable developer workflows |
| Cloud engineer | Cloud foundations, networking, identity and managed services |

These roles overlap. The actual job description and team operating model matter more than the title.

---

## 2. DevOps principles and lifecycle

<figure>
  <img src="./assets/devops-overview.png" alt="DevOps lifecycle and toolchain overview" width="100%">
  <figcaption>DevOps lifecycle, sample toolchain, architecture and learning stages.</figcaption>
</figure>

A typical delivery loop:

```text
Plan → Code → Review → Build → Test → Scan → Package
  ↑                                          ↓
Feedback ← Observe ← Operate ← Deploy ← Release
```

### Core principles

1. **Version everything:** application code, pipeline definitions, infrastructure, configuration and operational documentation.
2. **Automate repeatable work:** build, test, provisioning, deployment, validation and recovery where safe.
3. **Make changes small:** smaller changes are easier to review, diagnose and roll back.
4. **Use feedback quickly:** tests, code review, security scans, telemetry and production signals.
5. **Design for failure:** assume processes, nodes, networks, dependencies and zones can fail.
6. **Measure outcomes:** deployment frequency, lead time, change failure rate, recovery time and service-level objectives.
7. **Reduce toil:** automate repetitive manual work without hiding important decisions.

### DORA delivery metrics

- **Deployment frequency:** how often a team successfully releases to production.
- **Lead time for changes:** time from a code change being committed to running in production.
- **Change failure rate:** proportion of deployments that cause a failure requiring intervention.
- **Failed deployment recovery time:** time to restore service after a deployment failure.

Use metrics to improve the system, not to rank individuals or encourage unsafe deployment volume.

---

## 3. Prerequisites: Linux, networking and scripting

A DevOps engineer must be comfortable investigating a running system. Linux and networking are not optional foundations.

### Linux essentials

Learn:

- Filesystem: `/`, `/etc`, `/var`, `/opt`, `/home`, `/tmp`, `/proc`, `/sys`.
- Permissions: owner, group, mode bits, `chmod`, `chown`, `umask`, ACL basics.
- Users and groups: `useradd`, `usermod`, `passwd`, `id`, `sudo`.
- Processes: `ps`, `top`, `htop`, `pgrep`, `kill`, signals, exit codes.
- Services: `systemctl`, `journalctl`, unit files, service dependencies.
- Logs: `/var/log`, log rotation, structured application logs.
- Storage: `df`, `du`, `lsblk`, `mount`, `findmnt`, inode usage.
- Memory and CPU: `free`, `vmstat`, `uptime`, `iostat`, `sar` where available.
- Package management: `apt`, `dnf`, `yum`, repositories and package versions.
- SSH: key authentication, `ssh-agent`, `scp`, `sftp`, known hosts.
- Scheduling: cron and systemd timers.
- Shell: pipes, redirects, quoting, environment variables, exit status, `grep`, `awk`, `sed`, `find`, `xargs`, `jq`.

### Linux commands to practise

```bash
# Identity, host and OS
whoami
id
hostnamectl
cat /etc/os-release
uname -a

# Processes and resource use
ps aux --sort=-%cpu | head
free -h
df -hT
df -i
du -sh /var/log/*
uptime

# Services and logs
systemctl status nginx
systemctl is-enabled nginx
journalctl -u nginx --since "30 minutes ago"
journalctl -p err -b

# Files and permissions
find /var/log -type f -mtime -1
stat /path/to/file
namei -l /path/to/file
chmod 640 file
chown app:app file

# Network inspection
ip addr
ip route
ss -lntup
getent hosts example.com
curl -v https://example.com
```

Do not run destructive commands copied from an online answer without understanding the target path, permissions and impact.

### Networking essentials

Understand the practical meaning of:

- IP address, subnet, CIDR, default gateway and routing table.
- Public vs private address, NAT and egress.
- TCP handshake, connection reset, timeout and retransmission.
- UDP and where it is used.
- DNS resolution, records, TTL, recursive resolver and caching.
- HTTP methods, status codes, headers, TLS and certificates.
- Reverse proxy, forward proxy, load balancer and API gateway.
- Firewall, security group, network ACL and host firewall.
- Ports: SSH 22, DNS 53, HTTP 80, HTTPS 443, PostgreSQL 5432, MySQL 3306 (defaults; deployments can differ).

```bash
# DNS
dig example.com
dig +short example.com
nslookup example.com
getent hosts example.com

# Connectivity
ping -c 4 1.1.1.1
traceroute example.com
curl -I https://example.com
curl -vk https://example.com
nc -vz host.example.com 443
openssl s_client -connect example.com:443 -servername example.com

# Listening sockets and routes
ss -lntup
ip route
```

A successful `ping` does not prove an application port is reachable. ICMP may be blocked while TCP works, or the reverse.

### Bash scripting

Know variables, arguments, arrays, functions, loops, conditions, quoting, traps and exit codes.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

ENVIRONMENT="${1:-dev}"
echo "Deploying to ${ENVIRONMENT}"

if [[ "$ENVIRONMENT" != "dev" && "$ENVIRONMENT" != "stage" && "$ENVIRONMENT" != "prod" ]]; then
  echo "Unsupported environment: $ENVIRONMENT" >&2
  exit 2
fi

cleanup() {
  echo "Cleanup or diagnostic hook"
}
trap cleanup EXIT
```

`set -Eeuo pipefail` is useful but not a substitute for deliberate error handling. Understand its behaviour, especially in pipelines, subshells and conditional expressions.

### Python for automation

Learn strings, lists, dictionaries, functions, exceptions, modules, virtual environments, JSON/YAML handling, HTTP APIs, subprocesses and logging.

```python
import json
from pathlib import Path

config = json.loads(Path("config.json").read_text())
required = ("environment", "region")

missing = [key for key in required if key not in config]
if missing:
    raise ValueError(f"Missing configuration: {missing}")

print(f"Deploying {config['environment']} in {config['region']}")
```

Prefer APIs and structured data over brittle parsing of human-formatted command output.

---

## 4. Git and collaboration

Git provides version history and collaboration. A production workflow should make changes reviewable and traceable.

### Core commands

```bash
git init
git clone <repository-url>
git status
git switch -c feature/add-health-check
git add .
git commit -m "Add health check"
git fetch origin
git pull --rebase
git push -u origin feature/add-health-check
git log --oneline --graph --decorate --all
git diff
git diff --staged
git show <commit>
git revert <commit>
```

### Concepts to understand

- Working tree, staging area, commit, branch, tag and remote.
- Merge vs rebase; fast-forward vs three-way merge.
- Pull request / merge request reviews and branch protection.
- Conflict resolution and safe history rewriting.
- `.gitignore`, secrets hygiene, signed commits and release tags.
- Semantic versioning and release notes.
- Monorepo vs multi-repository trade-offs.

### Safe Git practices

- Never commit cloud credentials, private keys, tokens or `.env` files.
- Use secret scanning and rotate a secret immediately if it is exposed.
- Protect the default branch and require review/status checks.
- Prefer `git revert` for shared history; use `reset` only when you understand its impact.
- Keep pipeline and infrastructure changes in reviewable commits.

---

## 5. Build systems and artifact management

A build turns source code into a versioned artifact that can be tested, stored and deployed.

### Common build tools

| Ecosystem | Build tools |
|---|---|
| Java | Maven, Gradle |
| JavaScript / TypeScript | npm, pnpm, yarn |
| .NET | `dotnet` CLI, MSBuild |
| Python | pip, Poetry, uv, build |
| Go | `go build`, Go modules |

### Artifact repositories

Examples include JFrog Artifactory, Sonatype Nexus Repository, GitHub Packages, GitLab Package Registry and cloud container registries.

Important concepts:

- Immutable versioned artifacts.
- Snapshot vs release versions.
- Dependency pinning and lockfiles.
- Checksums, signatures, provenance and retention.
- Repository permissions and upstream proxying.
- Promotion between development, staging and production.

**Good pattern:** build once, identify the artifact by immutable version or digest, and promote that same artifact through environments. Avoid rebuilding different binaries for each environment.

---

## 6. CI/CD: Jenkins, GitHub Actions and GitLab CI

CI/CD automates the path from a code change to a verified release.

### CI vs continuous delivery vs continuous deployment

- **Continuous integration:** frequently merge code and automatically build/test it.
- **Continuous delivery:** keep software in a deployable state; production release may require approval.
- **Continuous deployment:** every change meeting release controls is deployed automatically.

### Example pipeline stages

```text
Checkout
  ↓
Static checks + dependency checks
  ↓
Compile / Build
  ↓
Unit tests → Integration tests
  ↓
SAST + secret scan + dependency scan
  ↓
Build container image
  ↓
Image scan + SBOM + sign
  ↓
Publish immutable artifact
  ↓
Deploy to test environment
  ↓
Smoke / integration tests
  ↓
Approval (if required)
  ↓
Production rollout
  ↓
Health verification + telemetry
```

### Jenkins

Core concepts:

- Controller and agents; do not overload the controller with builds.
- Declarative vs scripted pipelines.
- `Jenkinsfile`, stages, steps, post actions and shared libraries.
- Credentials store and scoped credential access.
- Agent labels, executors, workspaces and tool configuration.
- Plugins, plugin updates, backup and controller security.
- Build retention, artifact archiving and pipeline logs.

Example declarative pipeline:

```groovy
pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Test') {
      steps {
        sh 'mvn -B test'
      }
    }
    stage('Package') {
      steps {
        sh 'mvn -B package'
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
      }
    }
  }

  post {
    always {
      junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
    }
  }
}
```

This is a teaching example. Production pipelines should use controlled agents, pinned tools, credential bindings, dependency caching, security checks, artifact publishing and deployment verification.

### GitHub Actions

Key concepts: workflows, events, jobs, steps, runners, actions, artifacts, environments, reusable workflows, matrices, concurrency and OIDC federation.

```yaml
name: build
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
      - name: Test
        run: mvn -B test
```

Pin third-party actions to reviewed immutable commit SHAs for stronger supply-chain control. Grant only the permissions each job needs.

### GitLab CI

Understand `.gitlab-ci.yml`, stages, jobs, runners, `needs`, `rules`, variables, environments, artifacts, caches and protected variables.

```yaml
stages: [test, package]

unit-tests:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn -B test

package:
  stage: package
  image: maven:3.9-eclipse-temurin-21
  script:
    - mvn -B package
  artifacts:
    paths:
      - target/*.jar
```

### Pipeline design and production controls

- Use separate build, test, scan, publish and deploy stages.
- Keep credentials out of source and logs.
- Use short-lived identity federation where supported.
- Make jobs idempotent and fail clearly.
- Use environment approvals and protected branches for production.
- Add concurrency controls to prevent conflicting deployments.
- Preserve logs, test reports, SBOMs and release metadata.
- Verify the deployment after the command returns success.
- Define rollback or forward-fix procedures before production rollout.

### CI/CD failure investigation

1. Identify the failed job and exact failing command.
2. Read the first meaningful error, not only the final summary.
3. Determine whether failure is code, dependency, runner, credentials, network, quota or environment related.
4. Reproduce the command locally or on a clean runner.
5. Check recent changes, dependency versions and runner image changes.
6. Fix the root cause; do not disable tests or scans just to make a pipeline green.

---

## 7. Containers and Docker

Containers package an application with its runtime dependencies while sharing the host kernel. They are isolated processes, not lightweight virtual machines.

### Core concepts

- Image layers, container writable layer and registry.
- Dockerfile instructions and build context.
- Namespaces and cgroups.
- Entrypoint vs command.
- Bind mounts vs named volumes.
- Bridge, host and overlay networking.
- Health checks, restart policies and resource limits.
- Multi-stage builds and non-root runtime users.

### Docker commands

```bash
docker version
docker info
docker images
docker pull nginx:stable
docker build -t myapp:1.0 .
docker run --name web -d -p 8080:80 nginx:stable
docker ps -a
docker logs --tail 100 -f web
docker exec -it web sh
docker inspect web
docker stats
docker stop web
docker rm web
docker rmi myapp:1.0
```

### Example production-minded Dockerfile

```dockerfile
# Illustrative Java build/runtime pattern.
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd --system --uid 10001 appuser
COPY --from=build /src/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

For production, pin base images by digest, scan images, minimise packages, avoid embedding secrets, configure JVM/container memory appropriately and publish an SBOM.

### Docker Compose

Use Compose for local multi-container development and integration testing. Understand services, networks, volumes, health checks, environment variables and dependency readiness. `depends_on` alone does not prove that a dependency is ready to accept traffic.

### Container troubleshooting

```bash
docker ps -a
docker logs <container>
docker inspect <container>
docker events
docker exec -it <container> sh
docker stats
docker system df
```

Check exit code, entrypoint, environment, mounted files, permissions, DNS, port mapping, resource use and host kernel/runtime logs.

---

## 8. Kubernetes and container orchestration

Kubernetes automates scheduling and lifecycle management for containerised applications. Learn the control plane, worker nodes, desired state, controllers, networking, storage, security and troubleshooting.

### Architecture

Control plane: API server, etcd, scheduler, controller manager and optionally cloud controller manager.

Worker node: kubelet, container runtime, networking implementation and workload Pods.

### Core resources

- Pod, ReplicaSet, Deployment.
- StatefulSet, DaemonSet, Job, CronJob.
- Service, EndpointSlice, Ingress and Gateway API.
- ConfigMap, Secret, ServiceAccount.
- Namespace, ResourceQuota, LimitRange.
- PersistentVolume, PersistentVolumeClaim, StorageClass.
- Role, ClusterRole, RoleBinding, ClusterRoleBinding.
- NetworkPolicy, PodDisruptionBudget, HPA.

### Essential commands

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get deploy,svc,ingress -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl logs -f deploy/<deployment> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get endpointslices -n <namespace>
kubectl rollout status deployment/<name> -n <namespace>
kubectl rollout history deployment/<name> -n <namespace>
kubectl rollout undo deployment/<name> -n <namespace>
kubectl top pods -A
kubectl auth can-i get secrets -n <namespace>
```

### Kubernetes operational topics

- Readiness, liveness and startup probes.
- Requests, limits, QoS and OOM behaviour.
- Scheduling, taints, tolerations, affinity and topology spread.
- Cluster DNS, CNI, Services and NetworkPolicy.
- Persistent storage and CSI drivers.
- RBAC, admission control and Pod Security Standards.
- Node draining, upgrades, backups and disaster recovery.
- Helm, Kustomize, GitOps and policy enforcement.

### Frequent Pod states and first checks

| State / symptom | First checks |
|---|---|
| `Pending` | `describe pod`; scheduling events, resources, taints, PVC |
| `ImagePullBackOff` | image name/tag, registry auth, DNS/egress, image pull secret |
| `CrashLoopBackOff` | current and previous logs, exit code, probes, config, dependencies |
| `CreateContainerConfigError` | missing Secret/ConfigMap/key, invalid references |
| `OOMKilled` | memory limit, actual usage, leak, JVM/container sizing |
| `Running` but unavailable | readiness, Service selector, EndpointSlice, app port, NetworkPolicy |

For deeper Kubernetes study, maintain a separate cluster lab and work through a full beginner-to-advanced cluster guide. Do not treat a Pod being `Running` as proof that the application is healthy.

---

## 9. Infrastructure as Code: Terraform and OpenTofu

IaC defines infrastructure declaratively and makes changes reviewable, repeatable and testable.

### Terraform workflow

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output
terraform state list
terraform show
terraform destroy
```

Never run `destroy` against a shared or production workspace without an approved change and a verified target.

### Core concepts

- Providers, resources, data sources and modules.
- Variables, locals, outputs and expressions.
- Dependency graph and implicit/explicit dependencies.
- State, state locking, backend and workspaces.
- `count`, `for_each`, dynamic blocks and lifecycle rules.
- Import, moved blocks, `state mv`, `state rm` and drift.
- Provider version constraints and `.terraform.lock.hcl`.
- Module versioning, testing and documentation.
- Secrets in plans/state and secure state storage.

### Example module structure

```text
infra/
├── environments/
│   ├── dev/
│   └── prod/
├── modules/
│   ├── network/
│   ├── compute/
│   └── database/
├── versions.tf
├── providers.tf
└── README.md
```

### Example resource

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

resource "aws_s3_bucket" "artifacts" {
  bucket = var.artifact_bucket_name

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

Example only: bucket naming, encryption, access controls, versioning, logging and lifecycle policies need to be designed for the actual workload.

### State safety

- Use a remote backend with access control, encryption, versioning and locking.
- Restrict state access: it can contain sensitive values.
- Do not commit state files or local credentials.
- Back up state and test recovery procedures.
- Do not manually edit state JSON.
- Understand `-refresh-only`, import and state operations before using them.
- Review plans; `apply` is not a harmless syntax check.

### Drift management

Drift means real infrastructure differs from the configuration/state expectation. Identify who or what changed it, decide whether code or infrastructure is authoritative, then reconcile deliberately. Do not automatically overwrite a manual production fix without understanding why it happened.

---

## 10. Configuration management: Ansible

Ansible configures systems over SSH (and other connection methods) using inventory, modules, playbooks and roles.

### Concepts

- Inventory: hosts, groups, variables and dynamic inventory.
- Modules: idempotent units of work.
- Playbooks, tasks, handlers, facts and templates.
- Roles and collections.
- Variables, precedence, vault and secrets.
- Check mode, diff mode, tags and serial execution.
- Delegation, rolling changes and error handling.

### Example playbook

```yaml
---
- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Commands:

```bash
ansible-inventory --graph
ansible all -m ping
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --limit web
```

Idempotency means running the same playbook again should not cause unnecessary changes. Check mode is useful but not every module supports it perfectly.

---

## 11. Cloud engineering: AWS, Azure and GCP

Cloud platforms provide compute, networking, storage, identity, databases and managed services. The concepts transfer across providers, but service behaviour and security models differ.

### Common service mapping

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual machines | EC2 | Virtual Machines | Compute Engine |
| Kubernetes | EKS | AKS | GKE |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Virtual network | VPC | VNet | VPC |
| Managed relational DB | RDS / Aurora | Azure SQL / Database services | Cloud SQL / AlloyDB |
| Secrets | Secrets Manager / SSM Parameter Store | Key Vault | Secret Manager |
| Identity | IAM / roles | Microsoft Entra ID / RBAC | Cloud IAM |
| Load balancing | ELB family | Azure Load Balancer / Application Gateway | Cloud Load Balancing |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |

Do not assume equivalent names imply identical semantics. Learn the provider's network, IAM, logging, quota, billing and managed-service behaviour.

### AWS topics

- IAM users, groups, roles, policies, trust policies and STS.
- VPC, subnets, route tables, IGW, NAT, security groups and NACLs.
- EC2, Auto Scaling, load balancers and launch templates.
- S3, lifecycle, encryption, access policy and versioning.
- RDS, backups, Multi-AZ and connectivity.
- EKS, ECR, ECS and container workloads.
- CloudWatch, CloudTrail, Config and Systems Manager.
- Secrets Manager, Parameter Store, KMS and workload roles.
- Terraform provisioning, remote state and CI/CD federation.

### Azure topics

- Subscriptions, resource groups, management groups.
- Entra ID, managed identities, RBAC and service principals.
- VNets, subnets, NSGs, route tables and private endpoints.
- Virtual Machines, VM Scale Sets and AKS.
- Storage accounts, Blob Storage and Azure Files.
- Azure SQL and managed databases.
- Key Vault, Monitor, Log Analytics and Application Insights.
- Azure DevOps pipelines and workload identity federation.

### GCP topics

- Organization, folders, projects, billing accounts.
- IAM roles, service accounts and Workload Identity Federation.
- VPC networks, subnets, routes, firewall rules and Cloud NAT.
- Compute Engine, GKE and Cloud Run.
- Cloud Storage, Cloud SQL and Artifact Registry.
- Secret Manager, Cloud KMS and Cloud Logging/Monitoring.
- Cloud Build, deploy pipelines and Terraform.

### Cloud design questions

For every workload, answer:

1. What is the availability target and failure domain?
2. How does traffic enter and leave?
3. How are identities authenticated and authorised?
4. Where are secrets stored and rotated?
5. How is data encrypted, backed up and restored?
6. How is the service monitored and alerted?
7. How is it deployed and rolled back?
8. What are the quotas, capacity limits and cost drivers?

---

## 12. Networking for DevOps

A production DevOps engineer must trace a request across DNS, routing, firewalls, load balancers, proxies, service meshes, application processes and dependencies.

### HTTP and TLS

Understand HTTP/1.1, HTTP/2, HTTP/3 at a high level; methods; status codes; headers; cookies; keep-alive; connection pools; TLS handshake; certificates; SNI; trust chains; expiry and hostname validation.

### Load balancing

- Layer 4: transport-level distribution (TCP/UDP).
- Layer 7: application-aware routing (HTTP host/path/header).
- Health checks, connection draining, stickiness and cross-zone behaviour.
- Reverse proxies and upstream pools.
- TLS termination vs end-to-end TLS.

### Diagnostic sequence

```bash
# 1. Resolve name
dig +short app.example.com

# 2. Check route and port
ip route
nc -vz app.example.com 443

# 3. Check TLS certificate and SNI
openssl s_client -connect app.example.com:443 -servername app.example.com

# 4. Inspect HTTP response
curl -sv https://app.example.com/health

# 5. Check local listener
ss -lntup
```

Work from the client toward the server one layer at a time. “Network issue” is not a diagnosis.

---

## 13. Secrets, identity and security / DevSecOps

Security is part of the delivery system, not a final pipeline checkbox.

### Identity and access

- Least privilege and separation of duties.
- Human identities vs workload identities.
- Short-lived credentials and role assumption.
- Federation / OIDC instead of long-lived cloud keys where possible.
- RBAC and policy-as-code.
- Periodic access review and audit trails.

### Secrets management

Use a dedicated secret manager or approved encrypted mechanism. Avoid secrets in Git, Docker layers, image environment defaults, Terraform outputs, shell history, pipeline logs and plain-text config files.

Operational practices:
- Scope access to the exact workload and secret.
- Rotate credentials and test rotation.
- Prefer dynamic or short-lived credentials where available.
- Audit reads and changes.
- Ensure backup and recovery requirements are understood.
- Never print secret values in logs or debugging output.

### DevSecOps controls

| Area | Examples |
|---|---|
| Source | Branch protection, code review, secret scanning |
| Code | SAST, linting, unit tests |
| Dependencies | SCA, lockfiles, vulnerability policies |
| Container | Image scanning, minimal base images, signing |
| IaC | Misconfiguration scanning, policy checks |
| Runtime | RBAC, network controls, runtime detection |
| Supply chain | SBOM, provenance, trusted build systems |
| Governance | Audit, evidence, exception expiry and ownership |

Tools may include SonarQube, Semgrep, Trivy, Checkov, tfsec, Gitleaks, OWASP Dependency-Check, Syft, Grype and Cosign. Tool output needs triage: validate severity, exploitability, reachability and remediation.

### Security incident response

1. Contain access or workload exposure using an approved procedure.
2. Preserve logs and evidence.
3. Revoke/rotate exposed credentials.
4. Identify scope and blast radius.
5. Patch or mitigate the root cause.
6. Verify recovery and monitor for recurrence.
7. Record timeline, decisions and follow-up actions.

---

## 14. Observability: metrics, logs and traces

Observability helps explain what is happening inside a system using its outputs.

### Three pillars and beyond

- **Metrics:** numerical time series such as request rate, latency, errors, CPU and memory.
- **Logs:** timestamped events with context and severity.
- **Traces:** request paths across services and dependencies.
- **Profiles:** where code spends CPU/memory; useful for performance analysis.
- **Events:** changes in infrastructure and orchestration systems.

### Common tools

- Prometheus and Alertmanager.
- Grafana.
- ELK / Elastic Stack or OpenSearch.
- Loki and Fluent Bit / Fluentd.
- OpenTelemetry.
- Jaeger or Tempo.
- Datadog, Dynatrace, New Relic and cloud-native monitoring services.

### Prometheus basics

Understand scrape targets, exporters, labels, time series, PromQL, recording rules, alert rules, Alertmanager routing and cardinality.

Example PromQL:

```promql
# Request rate over five minutes
sum(rate(http_requests_total[5m]))

# 95th percentile latency when histogram buckets are exposed
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

Avoid unbounded labels such as user IDs, request IDs or raw URLs. High cardinality can make monitoring expensive and unstable.

### Useful dashboards

- Golden signals: latency, traffic, errors and saturation.
- Node health: CPU, memory, disk, network and filesystem.
- Kubernetes: node/pod status, restarts, requests/limits, pending pods.
- CI/CD: queue time, build duration, failure rate and deployment outcomes.
- Cloud: quota, load balancer, database, NAT and cost metrics.

### Alert design

An alert should be actionable, owned and tied to user impact or a meaningful risk. Avoid alerting on every transient metric fluctuation. Include a runbook link, service owner and clear severity.

---

## 15. Reliability engineering and SRE

SRE applies software engineering to operations and reliability.

### Key concepts

- **SLI:** quantitative measure of service behaviour.
- **SLO:** target for an SLI over a defined window.
- **SLA:** external commitment, often with consequences if missed.
- **Error budget:** acceptable unreliability implied by the SLO.
- **Toil:** repetitive, manual, automatable operational work.
- **MTTR:** ambiguous in practice; clarify whether it means mean time to repair, recover or resolve.
- **RTO:** target time to restore a service after disruption.
- **RPO:** acceptable data-loss window.

### Example availability SLO

If a service targets 99.9% successful requests over a 30-day window, the error budget is the remaining 0.1% of eligible requests. Define eligibility, measurement source, exclusions and window precisely.

### Incident management

- Declare incident severity and incident commander.
- Establish a communication channel and shared timeline.
- Stabilise user impact before pursuing perfect root cause.
- Assign investigation and mitigation owners.
- Communicate status and next update time.
- Verify service recovery using user-facing signals.
- Conduct a blameless review with concrete action items.

### Blameless postmortem template

```text
Incident:
Impact:
Start / detection / mitigation / resolution times:
Customer and internal impact:
Timeline:
What happened:
Contributing factors:
What went well:
What made response harder:
Root causes and systemic conditions:
Corrective actions (owner, due date, priority):
How we will verify the fixes:
```

---

## 16. Release, deployment and rollback strategies

### Common strategies

| Strategy | How it works | Main trade-off |
|---|---|---|
| Rolling | Replace instances gradually | Mixed versions coexist temporarily |
| Blue/green | Run two environments and switch traffic | Extra capacity and state coordination |
| Canary | Send a small portion of traffic to new version | Requires good metrics and traffic control |
| Recreate | Stop old version, start new version | Downtime unless other capacity exists |
| Feature flags | Release code while controlling feature exposure | Flag lifecycle and complexity |

### Safe deployment checklist

- Artifact identity and version are immutable.
- Database and API compatibility are reviewed.
- Pre-deployment health and capacity are acceptable.
- Deployment has an owner and approved window if required.
- Smoke tests and service-level checks are ready.
- Rollback or forward-fix decision criteria are explicit.
- Monitoring and communication are active.
- Deployment completion is verified from the user perspective.

Rollback is not always safe: schema migrations, irreversible data changes and external side effects may require a forward fix or a carefully designed compensating action.

---

## 17. GitOps and platform engineering

### GitOps

Git is the desired-state source of truth; a reconciler continuously compares declared state with actual state and applies authorised changes.

Common tools: Argo CD and Flux.

Understand:
- Desired state vs live state and reconciliation.
- Sync, drift, health, pruning and self-heal.
- App-of-apps / application sets and environment promotion.
- Secrets integration and repository access.
- Rollback by reverting Git state.
- Separation of application and platform ownership.

### Platform engineering

An internal developer platform offers standardised, supported paths for teams to build and operate services.

Examples:
- Service templates and golden paths.
- Self-service environment creation.
- Standard CI/CD and deployment workflows.
- Centralised observability and security defaults.
- Developer portals such as Backstage.
- Policy guardrails, documentation and ownership metadata.

A platform should reduce cognitive load without hiding essential operational responsibilities.

---

## 18. Databases, queues and stateful systems

DevOps engineers do not need to replace database engineers, but they must understand the operational characteristics of dependencies.

### Databases

- Connection strings, connection pools and TLS.
- Backups, point-in-time recovery and restore testing.
- Replication, failover and read replicas.
- Storage growth, IOPS, locks, slow queries and connection exhaustion.
- Schema migrations and backward compatibility.
- Encryption, access control and audit logs.

### Queues and streaming

Understand producers, consumers, partitions, offsets, acknowledgements, retries, dead-letter queues, ordering, retention and consumer lag.

Examples: Amazon SQS/SNS, Kafka, RabbitMQ, Azure Service Bus and Google Pub/Sub.

### Common operational questions

- What happens when the database is unavailable?
- Does the application retry with backoff and jitter?
- Can retries create duplicate writes?
- Is the operation idempotent?
- How is queue backlog measured and drained?
- How do you restore data and validate integrity?

---

## 19. Cost, capacity and performance

Reliability and cost are connected. Overprovisioning can hide inefficient workloads; underprovisioning can cause incidents.

### Cost controls

- Tag resources with owner, environment, application and cost centre.
- Set budgets and alerts.
- Review idle resources, unattached disks and old snapshots.
- Right-size compute using measured utilisation.
- Use autoscaling with sensible bounds.
- Apply storage lifecycle and retention policies.
- Review data transfer, NAT, logging and managed-service charges.
- Use reserved/committed capacity only when usage is predictable.

### Capacity planning

Estimate normal, peak and failure-mode demand. Consider CPU, memory, disk, network, connections, queue depth, API quotas and regional capacity.

### Performance investigation

1. Establish the user-visible symptom and time window.
2. Compare current metrics with baseline.
3. Identify the slow layer using traces and dependency metrics.
4. Check saturation, queues, connection pools and retries.
5. Correlate with deployment/configuration changes.
6. Mitigate safely and measure whether the change helped.

---

## 20. Production troubleshooting playbook

Use a repeatable process rather than random command execution.

### Step 1 — Establish impact

- Which service, environment, region and users are affected?
- Is it total outage, partial failure, latency or data correctness?
- When did it start? Is it ongoing or intermittent?
- What changed recently?

### Step 2 — Protect the service

- Follow incident severity and change-control policy.
- Avoid speculative production changes.
- Preserve logs and relevant evidence.
- Prefer reversible mitigations with known blast radius.

### Step 3 — Trace the request path

```text
Client
  → DNS
  → Network / Firewall
  → Load balancer / Reverse proxy
  → Ingress / Service
  → Application process / Pod
  → Database / Queue / External API
```

Check each hop. A 502 at the proxy is a symptom; determine whether the upstream is unreachable, unhealthy, timing out or returning an invalid response.

### Step 4 — Inspect recent changes

- Deployment and image digest.
- Configuration and secret rotation.
- Infrastructure plan/apply history.
- IAM and network policy changes.
- Certificate renewal.
- Dependency or platform upgrades.
- Traffic and capacity changes.

### Step 5 — Form and test a hypothesis

State: “I believe X is failing because Y; I will verify using Z.” Change one variable at a time where possible.

### Step 6 — Recover and verify

Use approved rollback, failover, scale or mitigation procedure. Confirm recovery with user-facing SLI, logs and dependency health.

### Step 7 — Prevent recurrence

Create a blameless review, automate detection/recovery where appropriate, improve runbooks and assign corrective actions.

---

## 21. Common errors and practical fixes

These are starting points, not universal fixes. Always inspect the exact error, environment and recent changes before changing production.

### Linux and networking

| Error / symptom | Likely causes | Checks | Practical response |
|---|---|---|---|
| `Permission denied` | Ownership, mode bits, ACL, parent directory permissions | `id`, `namei -l`, `stat`, `getfacl` | Correct the minimum required ownership/permission; avoid blanket `chmod 777` |
| `No space left on device` | Filesystem full or inode exhaustion | `df -h`, `df -i`, `du -xhd1` | Find growth, rotate/clean safely, expand capacity; preserve required logs |
| `Address already in use` | Another process owns the port | `ss -lntup`, `lsof -i :PORT` | Identify process/service; resolve port conflict or correct listener configuration |
| `Connection refused` | No listener, wrong port, active reject | `ss -lntup`, `nc -vz`, service logs | Verify process, bind address, port and firewall path |
| `Connection timed out` | Drop rule, route, unreachable host, overloaded dependency | `ip route`, `traceroute`, `nc`, flow logs | Trace path and policy hop by hop; do not assume application bug |
| DNS `NXDOMAIN` | Record absent, wrong zone/name, resolver issue | `dig`, `getent hosts`, resolver config | Correct record/zone or resolver; account for caching and TTL |
| TLS certificate verify failed | Expired/wrong SAN, missing CA chain, wrong SNI or clock | `openssl s_client`, `date -u` | Renew/fix chain/SAN/SNI and time; do not disable verification |
| Process exits immediately | Bad args/config, missing dependency, unhandled error | `systemctl status`, `journalctl`, exit code | Fix root cause; validate config and dependencies before restart |

### Git and CI/CD

| Error / symptom | Likely causes | Checks | Practical response |
|---|---|---|---|
| `Permission denied (publickey)` | Wrong key, agent, user or server `authorized_keys` | `ssh -vvv`, `ssh-add -l` | Verify correct identity, server user and key permissions |
| `non-fast-forward` | Remote branch advanced | `git fetch`, `git log`, `git status` | Rebase/merge intentionally; resolve conflicts and retest |
| Merge conflict | Concurrent edits | `git status`, conflict markers, `git diff` | Resolve semantically; run tests before commit |
| Pipeline cannot find command | Tool absent or PATH differs on runner | Runner image, `which`, environment | Install/pin tool or use a known build image |
| Dependency download fails | Registry outage, DNS, auth, rate limit, proxy | Build logs, `curl`, registry status | Verify endpoint, credentials, network and cache; retry only transient failures |
| Pipeline secret is empty | Wrong scope/name, protected variable, fork restrictions | Variable config and masked logs | Correct scope and permissions; never echo the secret |
| Jenkins agent offline | Agent process, network, disk, Java or credential issue | Controller/agent logs, disk, connectivity | Restore agent safely; isolate controller and agent responsibilities |
| Build passes locally but fails in CI | Environment/tool/version mismatch | Compare runtime, lockfile, env and architecture | Reproduce in same pinned image; eliminate hidden local dependencies |

### Docker and container registry

| Error / symptom | Likely causes | Checks | Practical response |
|---|---|---|---|
| `Cannot connect to the Docker daemon` | Daemon stopped, socket permission or context mismatch | `docker context ls`, `systemctl status docker` | Start service or correct context/group access under policy |
| `no space left on device` | Image layers, logs or volumes consume disk | `docker system df`, `df -h` | Identify safe-to-remove data; prune only after confirming impact |
| `exec format error` | Image architecture mismatch or invalid executable | `docker image inspect`, binary format | Build/pull correct architecture; verify entrypoint executable |
| Container exits with code 1 | App/config/entrypoint failure | `docker logs`, `docker inspect` | Fix startup error; do not rely on restart loop alone |
| `manifest unknown` | Wrong tag or repository | Registry tags, image reference | Publish/use valid immutable tag or digest |
| `unauthorized: authentication required` | Missing/expired registry auth or wrong permissions | `docker login`, registry audit | Refresh scoped credentials; avoid storing passwords in shell history |
| Container cannot resolve host | DNS/network config or resolver issue | `docker exec`, `getent hosts`, network inspect | Verify container network and DNS configuration |
| Port not reachable | Wrong mapping, app bound to localhost, firewall | `docker port`, `ss`, `curl` | Bind app to container interface and verify host/network rules |

### Kubernetes

| Error / symptom | Likely causes | Checks | Practical response |
|---|---|---|---|
| `ImagePullBackOff` | Wrong image/tag, registry auth, egress/DNS | `describe pod`, image pull secret, node logs | Correct image and credentials; verify node-to-registry path |
| `CrashLoopBackOff` | App exits, bad config, failed dependency or probe | `logs --previous`, `describe pod`, events | Fix startup/config/dependency; tune probes only when justified |
| `Pending` | Insufficient resources, taints, PVC not bound | `describe pod`, scheduler events, PVC | Resolve capacity, constraints or storage issue |
| `OOMKilled` | Container exceeded memory limit | `describe pod`, metrics, app profile | Find leak/peak usage; right-size requests/limits and application |
| Service has no endpoints | Selector mismatch or Pods not Ready | `get svc`, `get pods --show-labels`, EndpointSlices | Correct selectors/labels or readiness condition |
| `Forbidden` | RBAC missing or wrong namespace/resource | `kubectl auth can-i`, RoleBindings | Grant minimum required permission to correct subject |
| PVC stuck `Pending` | StorageClass/provisioner/quota/zone issue | PVC events, StorageClass, CSI logs | Fix provisioner, capacity, access mode or topology |
| `NodeNotReady` | Kubelet, runtime, network, disk or memory pressure | `describe node`, node logs, conditions | Diagnose node health; cordon/drain only using safe procedure |
| Ingress returns 404/502/503 | Host/path rule, backend, endpoint or controller issue | Ingress, Service, EndpointSlices, controller logs | Trace routing chain and verify backend readiness |

### Terraform and Ansible

| Error / symptom | Likely causes | Checks | Practical response |
|---|---|---|---|
| Terraform provider not found | Wrong source address or provider block | `required_providers`, init output | Correct provider source/version and run `terraform init` |
| Backend configuration changed | Backend settings differ from cached init | Review backend and state location | Choose `-reconfigure` or `-migrate-state` deliberately; back up first |
| State lock error | Concurrent operation or stale lock | Backend lock metadata, active CI jobs | Confirm no operation is active; unlock only after verifying stale lock |
| `Invalid index` / `Unsupported attribute` | Wrong expression or absent object key | Plan context, variable shape | Correct types/index/key and add validation |
| Unexpected destroy/replacement | Force-new attribute or resource address change | `terraform plan`, lifecycle/provider docs | Stop; understand replacement and use moved/import/state workflow if appropriate |
| Terraform drift | Manual or external changes | Refresh/plan and cloud audit logs | Reconcile code/state intentionally; preserve emergency changes if required |
| Ansible unreachable | SSH, DNS, firewall, user or Python issue | `ansible -m ping -vvv`, SSH test | Fix connectivity/identity/interpreter |
| Ansible changed every run | Non-idempotent command or unstable template | `--check --diff`, task output | Use modules and stable desired state; add `changed_when` only when correct |

### Cloud and security

| Error / symptom | Likely causes | Checks | Practical response |
|---|---|---|---|
| `AccessDenied` / `Forbidden` | Identity policy, resource policy, boundary, org policy or conditions | Caller identity, audit trail, policy simulator where available | Identify principal and full policy evaluation path; grant least privilege |
| STS assume-role denied | Trust policy, caller permission, external ID or conditions | Trust and identity policies, request context | Correct both sides of role assumption and condition values |
| Secret retrieval denied | Workload identity or secret resource policy/KMS key policy | Caller identity, secret policy, key policy, audit logs | Grant scoped read/decrypt to the workload role |
| Quota exceeded | Service quota, account/region limit | Quota dashboards and API error | Request quota or reduce/redistribute usage |
| Load balancer unhealthy targets | App path/port, SG/firewall, protocol mismatch | Health-check config, target logs, flow logs | Align health path/port/protocol and network access |
| Cloud VM unreachable | Route, firewall, OS firewall, SSH/RDP or boot issue | Serial console, cloud logs, route and SG/NSG | Use approved console/recovery method; preserve evidence |
| Unexpected cloud bill | Idle resources, traffic, logs, snapshots, NAT or data transfer | Cost explorer/billing export, tags | Attribute cost, stop/delete safely and add budgets/alerts |

---

## 22. Production architecture patterns

### Reference web application architecture

```text
Users
  |
DNS + CDN / WAF
  |
Public Load Balancer
  |
Ingress / API Gateway
  |
Kubernetes or VM application tier
  |                 \
  |                  → Cache
  |
Private database tier
  |
Backups / replicas / recovery

CI pipeline → image/artifact registry → deployment controller
     |                                      |
     └── security checks / provenance       └── rollout verification

Metrics + logs + traces → dashboards + alerts → on-call / incident process
```

### Design considerations

- Multiple availability zones where supported and justified.
- Private application/data subnets; only required public entry points.
- Least-privilege workload identities.
- Central secrets and certificate management.
- Encrypted transport and storage.
- Backups with restore tests and documented RPO/RTO.
- Health checks, graceful shutdown and connection draining.
- Autoscaling with safe minimum and maximum bounds.
- Centralised telemetry with retention and access controls.
- IaC and peer-reviewed changes.
- Documented rollback, failover and incident ownership.

---

## 23. Hands-on projects

Build these in order. Use a README in every repository with architecture, prerequisites, setup, deployment, validation, troubleshooting, cleanup and cost warnings.

### Project 1 — Linux operations lab

- Create a Linux VM.
- Configure users, SSH, firewall, systemd service and log rotation.
- Deploy a simple web application.
- Simulate a failed service, full disk in a disposable filesystem, and permission error.
- Write a troubleshooting runbook.

### Project 2 — Git + CI pipeline

- Create a Java, Python or Node application.
- Add tests, linting and build.
- Create a Jenkins or GitHub Actions pipeline.
- Publish a versioned artifact.
- Add branch protection and secret scanning.

### Project 3 — Dockerised application

- Create a multi-stage Dockerfile.
- Run as non-root.
- Add health check and resource constraints.
- Use Compose for app + database locally.
- Scan the image and publish to a registry.

### Project 4 — Terraform cloud foundation

- Create network, subnets, routes and security boundaries.
- Provision compute and a managed database where budget allows.
- Use remote state, locking and separate environments.
- Add outputs, tags, variables and reusable modules.
- Test plan review, drift and safe destroy.

### Project 5 — Ansible configuration

- Configure Linux instances using inventory and roles.
- Install and configure a web service.
- Template environment-specific configuration.
- Demonstrate idempotency and check mode.

### Project 6 — Kubernetes deployment

- Deploy a containerised application.
- Add Deployment, Service, ConfigMap, Secret, probes and resource requests/limits.
- Add Ingress/Gateway according to your cluster.
- Simulate image pull, crash loop, pending Pod and bad readiness probe.
- Capture diagnostic commands and resolutions.

### Project 7 — Observability stack

- Instrument an application.
- Collect Prometheus metrics and application logs.
- Create Grafana dashboards and actionable alerts.
- Add distributed traces with OpenTelemetry.
- Demonstrate a latency/error investigation.

### Project 8 — Secure CI/CD to Kubernetes

- Build, test, scan, sign and publish an image.
- Use short-lived cloud identity from the CI platform.
- Deploy to a non-production cluster.
- Add approval and progressive production rollout.
- Verify deployment and demonstrate rollback.

### Project 9 — GitOps platform

- Install Argo CD or Flux in a lab cluster.
- Keep manifests/Helm values in Git.
- Demonstrate drift detection, sync, rollback and environment promotion.
- Add policy and secrets integration.

### Project 10 — SRE incident simulation

- Introduce controlled failure: dependency outage, bad release or resource pressure.
- Detect via SLI alert.
- Follow an incident runbook and restore service.
- Write a blameless postmortem and automate one preventive action.

**Portfolio quality matters:** include architecture diagrams, commands, screenshots where useful, test evidence, cost/cleanup instructions and explanations of trade-offs. Never publish credentials or real customer data.

---

## 24. Interview preparation: 0–5+ years

### Beginner / 0–1 year

1. What problem does DevOps solve?
2. Explain CI vs CD.
3. What happens when you run `git push`?
4. Explain a Linux process and service.
5. How do you find which process is listening on a port?
6. What is DNS? How would you debug name resolution?
7. What is a Docker image vs container?
8. What is a Dockerfile and why use multi-stage builds?
9. What is Infrastructure as Code?
10. What does a basic CI pipeline do?

### Intermediate / 1–3 years

11. Design a pipeline from commit to production.
12. How do you manage secrets in Jenkins or GitHub Actions?
13. How do you reduce Docker image size and attack surface?
14. Explain Kubernetes Deployment, Service and Ingress.
15. What causes `CrashLoopBackOff` and how do you investigate it?
16. Explain Terraform state and state locking.
17. How do you handle Terraform drift?
18. How do you make an Ansible playbook idempotent?
19. How do you deploy the same artifact across environments?
20. How do you investigate a 502 from a reverse proxy?
21. How do you design a private cloud network for an application?
22. How do you configure least-privilege workload access to a secret?

### Advanced / 3–5+ years

23. Design a highly available CI/CD platform with isolated build agents.
24. How would you secure the software supply chain from source to runtime?
25. How do you design Terraform modules and promote infrastructure across environments?
26. How do you recover from a corrupted or inaccessible Terraform state backend?
27. Design a Kubernetes platform for multiple teams with quotas, RBAC and network isolation.
28. A rollout is healthy at Pod level but customer errors rise. How do you investigate?
29. How would you implement canary release analysis and automatic abort?
30. How do you design multi-region recovery and test RTO/RPO?
31. How do you define SLOs and use error budgets to manage release risk?
32. How do you prevent alert fatigue while maintaining detection coverage?
33. How do you troubleshoot intermittent DNS or TLS failures across services?
34. How do you handle a leaked cloud credential discovered in a public repository?
35. How would you reduce cloud spend without reducing availability?
36. Design observability for a microservices platform.
37. How do you safely upgrade a production Kubernetes cluster?
38. What is GitOps, and what happens when live state drifts from Git?
39. How would you design secrets rotation without downtime?
40. Describe an incident you owned: detection, mitigation, communication, recovery and prevention.

### Scenario answer framework

Use this sequence in interviews:

1. **Clarify impact:** environment, users, scope, start time and severity.
2. **State hypotheses:** list plausible causes without claiming certainty.
3. **Inspect evidence:** logs, metrics, events, recent changes and dependency health.
4. **Mitigate safely:** choose the lowest-risk action with a clear rollback.
5. **Verify:** use user-facing health signals, not only command success.
6. **Prevent:** monitoring, automation, tests, documentation and ownership.

### What a genuine 5-year-level answer demonstrates

- You can explain architecture and trade-offs, not just tool syntax.
- You understand failure modes, blast radius and rollback.
- You can troubleshoot systematically under pressure.
- You understand security, identity and auditability.
- You design for availability, recovery, capacity and cost.
- You communicate impact, uncertainty, decisions and status.
- You can improve the platform and reduce toil for other engineers.

Do not claim production ownership for a lab project. Be precise about what you personally built, operated, debugged and measured.

---

## 25. Learning roadmap

The time required depends on prior experience and daily practice. Treat these as learning stages, not guaranteed calendar durations.

| Stage | Focus | Evidence you should produce |
|---|---|---|
| 1. Foundations | Linux, Git, networking, Bash | Diagnose service, disk, DNS and port issues |
| 2. Delivery | Build tools, CI/CD, artifacts | Working pipeline with tests and release artifact |
| 3. Containers | Docker, Compose, registries | Secure, reproducible container image |
| 4. IaC/config | Terraform/OpenTofu, Ansible | Reusable infrastructure and idempotent configuration |
| 5. Cloud | IAM, networking, compute, storage, DB | Deploy a secure multi-tier workload |
| 6. Orchestration | Kubernetes, Helm, networking, storage | Operate and troubleshoot a cluster workload |
| 7. Operations | Metrics, logs, traces, alerts | Diagnose a simulated production incident |
| 8. Security/SRE | DevSecOps, SLO, DR, GitOps | Secure release and tested recovery plan |
| 9. Advanced | Platform, scale, cost, multi-region | Explain architecture decisions and failure trade-offs |

### Suggested weekly practice rhythm

- 40% hands-on implementation.
- 25% troubleshooting deliberately broken systems.
- 20% concepts and documentation.
- 15% interview explanation and written notes.

Keep a lab journal: symptom, hypothesis, command, evidence, root cause, fix and prevention. This is more valuable than collecting command lists.

---

## 26. Daily operational checklists

### Before a production deployment

- [ ] Correct repository, branch, environment and artifact digest.
- [ ] Tests, security checks and approvals passed.
- [ ] Infrastructure and configuration changes reviewed.
- [ ] Capacity and dependency health acceptable.
- [ ] Secrets and permissions verified.
- [ ] Rollback / forward-fix plan understood.
- [ ] Monitoring, smoke tests and owner available.

### During deployment

- [ ] Observe rollout and error/latency/saturation signals.
- [ ] Verify target version and healthy instances.
- [ ] Watch database, queue and external dependency impact.
- [ ] Stop or abort if agreed thresholds are breached.
- [ ] Communicate material changes and incidents.

### After deployment

- [ ] Validate user-facing functionality.
- [ ] Confirm telemetry and alerts are working.
- [ ] Record release version and outcome.
- [ ] Close temporary access and change windows.
- [ ] Document follow-up work and lessons.

### Infrastructure change

- [ ] Confirm account, project, region and workspace.
- [ ] Review plan and destructive actions.
- [ ] Confirm state backend and lock.
- [ ] Validate backup/recovery implications.
- [ ] Apply through approved workflow.
- [ ] Verify actual resources and outputs.

---

## 27. Command reference

| Task | Command |
|---|---|
| Linux processes | `ps aux`, `top`, `pgrep -af <name>` |
| Linux services | `systemctl status <service>` |
| Service logs | `journalctl -u <service> -f` |
| Disk usage | `df -hT`, `df -i`, `du -sh <path>` |
| Listening ports | `ss -lntup` |
| DNS lookup | `dig <name>`, `getent hosts <name>` |
| HTTP test | `curl -sv <url>` |
| TLS test | `openssl s_client -connect host:443 -servername host` |
| Git history | `git log --oneline --graph --all` |
| Docker logs | `docker logs -f <container>` |
| Docker resource use | `docker stats` |
| Kubernetes events | `kubectl get events -A --sort-by=.lastTimestamp` |
| Kubernetes previous logs | `kubectl logs <pod> --previous` |
| Terraform plan | `terraform plan -out=tfplan` |
| Terraform validate | `terraform validate` |
| Ansible dry-run | `ansible-playbook site.yml --check --diff` |

---

## 28. Glossary

| Term | Meaning |
|---|---|
| CI | Continuous Integration |
| CD | Continuous Delivery / Deployment |
| IaC | Infrastructure as Code |
| immutable artifact | Versioned artifact that is not modified after publication |
| idempotency | Repeating an operation produces the same intended state |
| drift | Difference between declared and actual state |
| canary | Small initial release exposure used to validate a change |
| rollback | Return to a previously working release/configuration |
| SLI | Service Level Indicator |
| SLO | Service Level Objective |
| SLA | Service Level Agreement |
| RTO | Recovery Time Objective |
| RPO | Recovery Point Objective |
| MTTR | Mean Time to Repair/Recover/Resolve; clarify definition |
| toil | Repetitive manual operational work |
| SBOM | Software Bill of Materials |
| SAST | Static Application Security Testing |
| SCA | Software Composition Analysis |
| GitOps | Reconciliation of declared system state from Git |
| blast radius | Scope of systems/users affected by a failure or change |

---

## 29. Official learning resources

Prefer official documentation for current syntax and behaviour.

### Foundations and Linux
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [The Linux Documentation Project](https://tldp.org/)
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Python documentation](https://docs.python.org/3/)

### Git and CI/CD
- [Pro Git book](https://git-scm.com/book/en/v2)
- [GitHub Actions documentation](https://docs.github.com/actions)
- [Jenkins documentation](https://www.jenkins.io/doc/)
- [GitLab CI/CD documentation](https://docs.gitlab.com/ci/)

### Containers and Kubernetes
- [Docker documentation](https://docs.docker.com/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Helm documentation](https://helm.sh/docs/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/)

### IaC and configuration
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [OpenTofu documentation](https://opentofu.org/docs/)
- [Ansible documentation](https://docs.ansible.com/)

### Cloud
- [AWS documentation](https://docs.aws.amazon.com/)
- [Microsoft Azure documentation](https://learn.microsoft.com/azure/)
- [Google Cloud documentation](https://cloud.google.com/docs)

### Observability and reliability
- [Prometheus documentation](https://prometheus.io/docs/)
- [Grafana documentation](https://grafana.com/docs/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Google SRE books](https://sre.google/books/)
- [DORA resources](https://dora.dev/)

---

## Final advice

Do not try to learn every tool at once. Build one end-to-end system and understand every hop: source code → build → tests → artifact → image → infrastructure → deployment → telemetry → incident recovery.

A strong DevOps engineer is not someone who knows the most commands. It is someone who can make delivery repeatable, systems observable, access secure, failures recoverable and changes safe.

**Suggested repository structure**

```text
devops-guide/
├── README.md
└── assets/
    ├── devops-overview.png
    └── devops-lifecycle.gif
```

If this guide helps, star the repository and improve it with tested examples and real troubleshooting notes.
