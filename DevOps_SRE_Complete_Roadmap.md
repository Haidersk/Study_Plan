# 🚀 The Complete Multi-Cloud DevOps / DevSecOps / SRE Engineer Roadmap
### Industry-Ready · Production-Oriented · Interview-Proven

> **Scope:** Linux · Docker · Kubernetes · AWS · Azure · GCP · Terraform · Ansible · CI/CD · GitOps · DevSecOps · SRE · Platform Engineering  
> **Daily Commitment:** 6–8 hours  
> **Total Duration:** ~42 weeks (~10 months)

---

## 📋 TABLE OF CONTENTS

1. [Who This Roadmap Is For](#1-who-this-roadmap-is-for)
2. [Career Tracks & Salary Benchmarks](#2-career-tracks--salary-benchmarks)
3. [Junior vs Mid vs Senior — What Actually Differentiates Them](#3-junior-vs-mid-vs-senior)
4. [Priority Skill Index](#4-priority-skill-index)
5. [Technology Dependency Map](#5-technology-dependency-map)
6. [Daily Study Schedule Template](#6-daily-study-schedule-template)
7. [Phase 0 — Mindset & Setup (Week 0)](#7-phase-0--mindset--setup)
8. [Phase 1 — Core Foundations (Weeks 1–6)](#8-phase-1--core-foundations)
9. [Phase 2 — Containers & Orchestration (Weeks 7–12)](#9-phase-2--containers--orchestration)
10. [Phase 3 — Cloud & Infrastructure as Code (Weeks 13–18)](#10-phase-3--cloud--infrastructure-as-code)
11. [Phase 4 — CI/CD, GitOps & Automation (Weeks 19–22)](#11-phase-4--cicd-gitops--automation)
12. [Phase 5 — Observability, Monitoring & SRE (Weeks 23–26)](#12-phase-5--observability-monitoring--sre)
13. [Phase 6 — DevSecOps & Security Engineering (Weeks 27–30)](#13-phase-6--devsecops--security-engineering)
14. [Phase 7 — Multi-Cloud Architecture (Weeks 31–34)](#14-phase-7--multi-cloud-architecture)
15. [Phase 8 — Advanced SRE & Platform Engineering (Weeks 35–38)](#15-phase-8--advanced-sre--platform-engineering)
16. [Phase 9 — Interview Sprint & Portfolio Polish (Weeks 39–42)](#16-phase-9--interview-sprint--portfolio-polish)
17. [Weekly & Monthly Milestone Tracker](#17-weekly--monthly-milestone-tracker)
18. [Daily Practice Routines](#18-daily-practice-routines)
19. [Interview Preparation System](#19-interview-preparation-system)
20. [Communication & Soft Skills Program](#20-communication--soft-skills-program)
21. [Real-World Project Portfolio](#21-real-world-project-portfolio)
22. [GitHub Portfolio Strategy](#22-github-portfolio-strategy)
23. [Resume & LinkedIn Optimization](#23-resume--linkedin-optimization)
24. [Mock Interview Framework](#24-mock-interview-framework)
25. [Incident Simulation & RCA Practice](#25-incident-simulation--rca-practice)
26. [Production Architecture Deep Dives](#26-production-architecture-deep-dives)
27. [Certifications Roadmap](#27-certifications-roadmap)
28. [Advanced Troubleshooting Roadmap](#28-advanced-troubleshooting-roadmap)
29. [Mastery Checklists by Domain](#29-mastery-checklists-by-domain)
30. [What Companies Actually Test in Interviews](#30-what-companies-actually-test-in-interviews)
31. [High-Salary Skill Matrix](#31-high-salary-skill-matrix)
32. [30-60-90 Day Plan for New Roles](#32-30-60-90-day-plan-for-new-roles)

---

## 1. WHO THIS ROADMAP IS FOR

This roadmap targets:
- Career switchers moving from dev, sysadmin, or networking into DevOps
- Junior DevOps engineers aiming for mid/senior roles
- Developers who want to own infrastructure and pipelines
- SysAdmins transitioning to cloud-native operations

### Realistic Timeline by Background

| Background | Time to First Job | Time to Senior Role |
|---|---|---|
| Developer (2+ yrs) | 4–6 months | 12–18 months |
| SysAdmin (2+ yrs) | 5–7 months | 14–20 months |
| Complete beginner | 8–12 months | 24–30 months |
| Networking background | 5–8 months | 16–22 months |

> **⚠️ Reality Check:** This plan assumes 6–8 hours/day of focused effort. The #1 failure mode is studying theory without hands-on practice. Every concept must be practiced in a terminal, cluster, or cloud console.

---

## 2. CAREER TRACKS & SALARY BENCHMARKS

### Career Progression Map

```
DevOps Engineer ──────────────────► Senior DevOps Engineer
      │                                        │
      ▼                                        ▼
DevSecOps Engineer                    Platform Engineer
      │                                        │
      ▼                                        ▼
   SRE Engineer ──────────────────► Staff / Principal SRE
                                               │
                                               ▼
                                      Cloud Architect (long-term)
```

### Salary Benchmarks

#### India (LPA)
| Role | 0–2 yrs | 2–5 yrs | 5–10 yrs |
|---|---|---|---|
| DevOps Engineer | ₹6–12 LPA | ₹14–25 LPA | ₹28–45 LPA |
| Senior DevOps | ₹20–30 LPA | ₹30–50 LPA | ₹50–80 LPA |
| DevSecOps Engineer | ₹12–20 LPA | ₹22–40 LPA | ₹40–70 LPA |
| SRE | ₹15–25 LPA | ₹28–50 LPA | ₹50–90 LPA |
| Platform Engineer | ₹18–30 LPA | ₹32–55 LPA | ₹55–100 LPA |

#### US / Global (USD)
| Role | Entry | Mid | Senior |
|---|---|---|---|
| DevOps Engineer | $90K–$120K | $130K–$170K | $170K–$220K |
| SRE | $130K–$160K | $170K–$230K | $230K–$350K |
| Platform Engineer | $140K–$180K | $190K–$250K | $250K–$380K |

---

## 3. JUNIOR VS MID VS SENIOR

### 🟢 Junior DevOps Engineer (0–2 years)

**Technical bar:**
- Writes basic Bash scripts, reads Python automation
- Linux fundamentals: processes, file systems, networking, permissions
- Basic CI/CD in Jenkins or GitHub Actions
- Docker: build/run containers, understand Compose
- Kubernetes: deploy pods/services/ingress, read errors
- One cloud (AWS preferred): EC2, S3, VPC, IAM basics
- Basic Terraform: write configs, plan/apply/destroy
- Git workflows: branching, PRs, merge conflict resolution

**What separates a strong junior:**
- Troubleshoots methodically instead of guessing
- Documents work clearly
- Can independently debug a broken pipeline
- Explains WHAT they're doing and WHY

**Most common junior weaknesses:**
- Copy-pasting scripts without understanding them
- Cannot explain their own design choices
- No real networking knowledge (OSI, TCP/IP, DNS, routing)
- Cannot do Linux troubleshooting under pressure (strace, lsof, netstat)

---

### 🟡 Mid-Level DevOps Engineer (2–5 years)

**Technical bar:**
- Designs CI/CD pipelines from scratch with security gates
- Production-grade Terraform: modules, remote state, workspaces, drift detection
- Kubernetes cluster management: RBAC, network policies, resource quotas, HPA/VPA
- GitOps with ArgoCD or Flux
- Full observability stack: SLIs/SLOs, dashboards, alerting rules
- Multi-cloud experience (2+ clouds)
- Container security: image scanning, admission controllers, runtime security
- Leads incident response; writes postmortems
- Cost optimization across cloud and Kubernetes workloads
- Mentors juniors effectively

**What separates a strong mid-level:**
- Has opinions backed by production experience
- Designs systems and understands tradeoffs (speed vs reliability, cost vs performance)
- Has debugged real production outages with logs/metrics/traces
- Communicates technical decisions to non-technical stakeholders

---

### 🔴 Senior DevOps / SRE / Platform Engineer (5+ years)

**Technical bar:**
- Designs entire platform strategy: multi-cloud, multi-region, DR
- Writes and owns SLO frameworks for entire org
- Designs internal developer platforms (IDPs)
- Deep Kubernetes internals: controllers, CRDs, custom operators
- Evaluates and adopts new tools with clear business justification
- Security-by-design across all systems (zero-trust, secrets management, audit logging)
- Capacity planning, performance engineering, chaos engineering
- Influences org-wide engineering practices and architecture reviews
- Hires and evaluates engineers

**What separates a strong senior:**
- Reduces complexity, not adds it
- Makes other engineers 10x more productive
- Owns problems end-to-end without needing hand-holding
- Can say no with data and propose better alternatives

---

## 4. PRIORITY SKILL INDEX

Skills ranked by: **Interview frequency × Salary impact × Real-world criticality**

### Tier 1 — Must Master (Highest Impact)
| # | Skill | Why Critical | Priority |
|---|---|---|---|
| 1 | Linux Administration | Foundation of everything; heavily tested | 🔴 Critical |
| 2 | Kubernetes (Core + Troubleshooting) | #1 asked skill in DevOps interviews 2024 | 🔴 Critical |
| 3 | Docker & Container Fundamentals | Prerequisite for K8s; every JD requires it | 🔴 Critical |
| 4 | Bash Scripting | Daily automation; assessed in every interview | 🔴 Critical |
| 5 | AWS (Core Services) | Largest cloud market share; most jobs | 🔴 Critical |
| 6 | Terraform | IaC standard; heavily tested | 🔴 Critical |
| 7 | CI/CD Design (Jenkins + GitHub Actions) | Core DevOps function | 🔴 Critical |
| 8 | Python for DevOps | Differentiates mid from senior | 🔴 Critical |

### Tier 2 — Strong Differentiators
| # | Skill | Why Critical | Priority |
|---|---|---|---|
| 9 | GitOps / ArgoCD | Fast-growing; SRE standard | 🟠 High |
| 10 | Prometheus & Grafana | Observability standard; every SRE role | 🟠 High |
| 11 | Helm | K8s packaging standard | 🟠 High |
| 12 | Networking (DNS, Load Balancing, TLS) | Troubleshooting requires this | 🟠 High |
| 13 | Azure (AKS, DevOps) | Large enterprise market | 🟠 High |
| 14 | Ansible | Configuration management; still common | 🟠 High |
| 15 | SRE Concepts (SLI/SLO/Error Budgets) | Required for SRE titles | 🟠 High |
| 16 | DevSecOps (Trivy, SonarQube, Secrets Mgmt) | Security-shift-left becoming standard | 🟠 High |

### Tier 3 — Salary Boosters
| # | Skill | Why Critical | Priority |
|---|---|---|---|
| 17 | Service Mesh (Istio/Linkerd) | Platform/senior engineer expectation | 🟡 Medium |
| 18 | GCP | Growing; needed for multi-cloud | 🟡 Medium |
| 19 | EKS / AKS / GKE (Managed K8s) | Cloud-native standard | 🟡 Medium |
| 20 | Datadog | Enterprise observability platform | 🟡 Medium |
| 21 | ELK Stack | Log management standard | 🟡 Medium |
| 22 | Kafka Basics | Microservices/streaming data exposure | 🟡 Medium |
| 23 | Chaos Engineering | SRE advanced practice | 🟡 Medium |
| 24 | Cost Optimization | FinOps; leadership cares deeply | 🟡 Medium |

---

## 5. TECHNOLOGY DEPENDENCY MAP

Learn in this order. Each item requires its predecessors.

```
Layer 0 (Prerequisites)
└── Linux CLI & Shell → Networking Basics → Git

Layer 1 (Core Tools)
├── Bash Scripting → Python for DevOps
└── Docker → Docker Compose

Layer 2 (Orchestration)
└── Kubernetes → Helm → ArgoCD/GitOps

Layer 3 (Cloud)
├── AWS Core → AWS Networking → EKS
├── Azure Core → AKS
└── GCP Core → GKE

Layer 4 (Infrastructure as Code)
└── Terraform → Ansible → Packer

Layer 5 (CI/CD)
└── GitHub Actions → Jenkins → Pipeline Design

Layer 6 (Observability)
└── Prometheus → Grafana → ELK → Datadog → Distributed Tracing

Layer 7 (Security)
└── Container Security → Secrets Management → DevSecOps Pipeline → IAM/RBAC

Layer 8 (Advanced)
└── Service Mesh → Kubernetes Internals → Platform Engineering → Chaos Engineering
```

---

## 6. DAILY STUDY SCHEDULE TEMPLATE

### Standard 7-Hour Day (Weekdays)

| Time Block | Duration | Activity | Purpose |
|---|---|---|---|
| 06:00–06:30 | 30 min | Linux troubleshooting lab | Daily muscle memory |
| 06:30–07:00 | 30 min | Bash or Python scripting practice | Daily coding |
| 07:00–07:30 | 30 min | Interview Q&A review + scenario question | Interview prep |
| 07:30–09:30 | 2 hrs | **Main topic study + hands-on lab** | Core learning |
| 09:30–09:45 | 15 min | Break | |
| 09:45–11:45 | 2 hrs | **Hands-on project / lab continuation** | Practical application |
| 11:45–12:30 | 45 min | Lunch + light reading (docs, blog posts) | Passive learning |
| 12:30–13:30 | 1 hr | Kubernetes troubleshooting practice | K8s muscle memory |
| 13:30–14:30 | 1 hr | Cloud architecture / networking scenario | System design |
| 14:30–15:00 | 30 min | Communication exercise / mock explanation | Soft skills |
| 15:00–15:30 | 30 min | GitHub: update project / write README | Portfolio |
| 15:30–16:00 | 30 min | DevOps scenario-based question deep-dive | Scenario prep |

### Weekend Schedule (4 hours Saturday, 3 hours Sunday)

**Saturday:**
- 2 hours: Full hands-on project work or lab
- 1 hour: Mock interview (self-recorded or with peer)
- 1 hour: Weekly review, update notes, plan next week

**Sunday:**
- 1 hour: Incident simulation / RCA exercise
- 1 hour: Resume/LinkedIn update or portfolio work
- 1 hour: Light review + rest

---

## 7. PHASE 0 — MINDSET & SETUP

**Duration:** Week 0 (before starting)  
**Goal:** Build the right environment, mindset, and learning system

### Environment Setup Checklist

- [ ] Install Ubuntu 22.04 LTS (VM, WSL2, or bare metal)
- [ ] Set up VS Code with extensions: Remote SSH, Docker, Kubernetes, Terraform, GitLens
- [ ] Install: git, curl, wget, vim, tmux, htop, net-tools, nmap, jq, yq
- [ ] Create accounts: GitHub, AWS Free Tier, GCP Free Tier, Azure Free Tier
- [ ] Set up local Kubernetes: minikube or kind
- [ ] Install Docker Desktop (or Docker Engine on Linux)
- [ ] Install kubectl, helm, k9s, kubectx/kubens
- [ ] Install Terraform, AWS CLI, Azure CLI, gcloud CLI
- [ ] Set up Obsidian or Notion for structured notes
- [ ] Create private GitHub repo for daily notes/scripts
- [ ] Set up a public GitHub profile (profile README, pinned repos planned)

### Mindset Principles

1. **Never just watch — always do.** Every video you watch, type along in a terminal.
2. **Break things on purpose.** The best learning happens when you fix things you broke.
3. **Document everything.** Future you will thank present you.
4. **Teach what you learn.** Explain concepts in your GitHub README, blog, or to peers.
5. **Prioritize depth over breadth.** Master Kubernetes before you touch service mesh.
6. **Simulate production.** Think about failure modes, not just happy paths.

---

## 8. PHASE 1 — CORE FOUNDATIONS

**Duration:** Weeks 1–6  
**Goal:** Build an unshakeable foundation in Linux, networking, scripting, and Git

---

### Week 1: Linux Administration Deep Dive

**Daily Focus:** 2 hours Linux + 30 min Bash daily

#### Topics
- Filesystem hierarchy (FHS), inodes, hard/soft links
- File permissions: chmod, chown, umask, ACLs, SUID/SGID/Sticky bit
- Process management: ps, top, htop, kill, nice, renice, jobs, bg, fg, nohup
- User & group management: useradd, usermod, passwd, /etc/passwd, /etc/shadow
- Package management: apt/yum/dnf, dpkg, rpm, snap
- System services: systemd, systemctl, journalctl, service units
- Boot process: BIOS/UEFI → GRUB → kernel → init → systemd targets
- Disk management: fdisk, lsblk, df, du, mount, /etc/fstab, LVM basics
- Network basics: ip, ifconfig, ss, netstat, ping, traceroute, dig, nslookup, curl
- Log files: /var/log/, syslog, auth.log, journalctl -f, logrotate

#### Daily Labs — Week 1
```
Day 1: Navigate entire FHS. Find 5 files with SUID bit. Explain each.
Day 2: Create user, group, set ACLs, switch users, test permissions.
Day 3: Write a process monitor: alert if CPU > 80% for 30 seconds.
Day 4: Configure a systemd service for a custom shell script.
Day 5: Simulate disk full scenario. Diagnose and resolve.
Day 6: Trace a TCP connection: curl → DNS → TCP handshake → response.
Day 7: Review + document everything; write a one-page Linux cheat sheet.
```

#### Troubleshooting Scenarios — Week 1
- A service fails to start. Diagnose using journalctl, check for port conflicts.
- Disk is 100% full. Find and clean up space without deleting critical files.
- A user cannot SSH in. Trace through /etc/ssh/sshd_config, keys, and permissions.
- A process is consuming 100% CPU. Identify it and kill gracefully, then forcefully.
- Find which process is listening on port 8080.

#### Interview Questions — Week 1
1. Explain the Linux boot process step by step.
2. What is the difference between a process and a thread?
3. How does sudo work under the hood?
4. What is the difference between `kill -9` and `kill -15`?
5. Explain inode and how it differs from a filename.

---

### Week 2: Advanced Linux & Shell Mastery

#### Topics
- Text processing: grep, awk, sed, cut, sort, uniq, wc, tr, head, tail
- File operations: find, locate, xargs, watch, tee
- Networking deep-dive: iptables basics, /etc/hosts, /etc/resolv.conf, route tables
- SSH mastery: key generation, config file, tunneling, agent forwarding, ProxyJump
- Cron jobs: crontab, cron.d, anacron, at
- Environment variables, PATH, .bashrc, .bash_profile, .profile
- Shell scripting: variables, conditionals, loops, functions, arrays, error handling, traps
- Archives & compression: tar, gzip, bzip2, zip, rsync

#### Daily Labs — Week 2
```
Day 1: Parse /var/log/auth.log with awk/grep. Find top 10 failed SSH IPs.
Day 2: Build an SSH bastion setup with ProxyJump and key-based auth only.
Day 3: Set up cron to rotate logs, archive old ones, alert on size threshold.
Day 4: Write a Bash script: takes a directory, finds files older than N days, compresses and moves to archive.
Day 5: Use iptables to block an IP, allow only port 22 and 443, log dropped packets.
Day 6: Parse a CSV with awk — calculate averages per column.
Day 7: Full Linux audit: secure a fresh Ubuntu server (harden SSH, add firewall, create non-root user, disable root login).
```

#### Bash Scripting Practice Template (use daily)
```bash
#!/usr/bin/env bash
# Script: [name]
# Purpose: [description]
# Author: [you]
# Date: [date]

set -euo pipefail  # Always use this
IFS=$'\n\t'

# Constants
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly LOG_FILE="/var/log/myscript.log"

# Logging function
log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

# Error handler
error_exit() {
  log "ERROR: $1"
  exit "${2:-1}"
}

# Cleanup on exit
cleanup() {
  log "Cleaning up..."
}
trap cleanup EXIT

main() {
  log "Starting script"
  # Your logic here
}

main "$@"
```

---

### Week 3: Networking Fundamentals for DevOps

**This is the most skipped and most tested topic. Do not rush through it.**

#### Topics
- OSI model: all 7 layers with DevOps-relevant examples at each layer
- TCP/IP: TCP vs UDP, 3-way handshake, connection states, TIME_WAIT
- IP addressing: IPv4, CIDR notation, subnetting, private vs public ranges
- DNS: A, AAAA, CNAME, MX, TXT, NS, SOA records; resolution flow; TTL
- HTTP/HTTPS: methods, status codes, headers, TLS handshake, certificates
- Load balancing: L4 vs L7, algorithms (round-robin, least connections, IP hash)
- Reverse proxy: NGINX, HAProxy — configuration and use cases
- Firewall and security groups concepts
- VPN basics, NAT, PAT
- Cloud networking preview: VPC, subnets, route tables, internet gateways

#### Daily Labs — Week 3
```
Day 1: Use Wireshark/tcpdump to capture a DNS query + TCP handshake. Annotate each packet.
Day 2: Subnet a /24 network into 8 equal subnets. Calculate broadcast, first/last host.
Day 3: Set up NGINX as a reverse proxy for two backend apps on different ports.
Day 4: Simulate a DNS failure. What breaks, what doesn't? Why? Fix it.
Day 5: Set up HAProxy with health checks, test failover by killing a backend.
Day 6: Generate a self-signed TLS certificate. Configure NGINX for HTTPS. Understand the cert chain.
Day 7: Build a network troubleshooting playbook (your own reference doc).
```

#### Key Networking Commands (memorize these)
```bash
ss -tulpn                          # Show listening ports and processes
ip route show                      # Routing table
ip addr show                       # IP addresses
tcpdump -i eth0 port 80 -nn        # Capture HTTP traffic
curl -v https://example.com        # Full request/response with TLS
dig +trace example.com             # Full DNS resolution trace
nmap -sV -p 1-65535 target        # Port scan
iptables -L -n -v                  # Firewall rules
netstat -antp | grep ESTABLISHED   # Active TCP connections
traceroute -T -p 443 example.com   # TCP traceroute
```

---

### Week 4: Git, GitHub & Version Control Mastery

#### Topics
- Git internals: blobs, trees, commits, refs, HEAD, index
- Branching strategies: Git Flow, GitHub Flow, Trunk-Based Development
- Merge vs Rebase: when to use each; interactive rebase
- Conflict resolution strategies
- Git hooks: pre-commit, pre-push, commit-msg
- GitHub: PRs, code review, branch protection rules, CODEOWNERS
- Semantic versioning (SemVer)
- Conventional commits
- .gitignore, .gitattributes
- GitHub Actions introduction (full CI/CD in Phase 4)
- Monorepo vs polyrepo strategies

#### Daily Labs — Week 4
```
Day 1: Simulate a merge conflict with 3 branches. Resolve cleanly. Understand why it happened.
Day 2: Use interactive rebase to squash 5 commits into 1 clean commit.
Day 3: Set up a pre-commit hook that runs a linter and fails the commit if errors exist.
Day 4: Set up branch protection rules: require PRs, 1 reviewer, passing CI checks.
Day 5: Practice cherry-pick, git bisect to find a bug, git stash with multiple entries.
Day 6: Set up a monorepo structure with 3 microservices. Create CI rules that only trigger for changed services.
Day 7: Write Git best practices guide for a hypothetical team of 5 engineers.
```

---

### Week 5: Python for DevOps

#### Topics
- Python fundamentals: data types, control flow, functions, OOP basics
- File I/O: reading/writing files, CSV, JSON, YAML
- Error handling: try/except/finally, custom exceptions
- CLI tools: argparse, click
- HTTP clients: requests library, handling responses, errors, retries
- Subprocess: run shell commands from Python, capture output
- Environment variables and config management
- Working with AWS/cloud SDKs (boto3 preview)
- API interactions: REST APIs, authentication patterns
- Automation scripts: file processing, log parsing, report generation

#### Daily Python Practice (30 min every day)

**Week 5 Python Scripts to Write:**
```
Day 1: Log parser — parse Nginx access logs, count top 10 IPs, 404s, response times.
Day 2: File organizer — scan directory, categorize files by extension, move to folders.
Day 3: Health checker — HTTP health check for a list of URLs, report status.
Day 4: Config differ — compare two YAML files, report differences.
Day 5: Slack notifier — send messages to Slack webhook from Python.
Day 6: AWS resource lister — use boto3 to list EC2 instances, S3 buckets, their tags.
Day 7: Kubernetes pod status reporter — use kubectl subprocess, parse output, generate HTML report.
```

---

### Week 6: Phase 1 Consolidation & Mini-Project

#### Mini-Project: Infrastructure Automation Toolkit

Build a collection of production-quality scripts:

**Project structure:**
```
infra-toolkit/
├── README.md
├── linux/
│   ├── system_audit.sh          # Security audit of a server
│   ├── disk_cleanup.sh          # Find and clean old files
│   └── process_monitor.sh       # Alert on high CPU/memory
├── network/
│   ├── port_checker.sh          # Check ports across hosts
│   └── ssl_cert_checker.py      # Alert on expiring certs
├── python/
│   ├── log_analyzer.py          # Parse and summarize logs
│   ├── health_checker.py        # URL health monitoring
│   └── aws_inventory.py         # AWS resource inventory
└── docs/
    └── runbooks/                # Troubleshooting runbooks
```

#### Phase 1 Mastery Checklist

- [ ] Can navigate and administer a Linux system without Google
- [ ] Writes production-quality Bash with error handling, logging, traps
- [ ] Explains the entire DNS resolution process without notes
- [ ] Explains TCP 3-way handshake and can trace it in tcpdump
- [ ] Can subnet a network on paper in 5 minutes
- [ ] Debugs networking issues systematically (not randomly trying things)
- [ ] Python: writes a working CLI tool from scratch
- [ ] Resolves Git merge conflicts confidently
- [ ] Explains Git rebase vs merge with real use cases

---

## 9. PHASE 2 — CONTAINERS & ORCHESTRATION

**Duration:** Weeks 7–12  
**Goal:** Master Docker, Kubernetes, and Helm at a production level

---

### Week 7: Docker Mastery

#### Topics
- Container vs VM: what's actually different at the kernel level
- Docker architecture: daemon, client, registry, images, containers
- Dockerfile best practices: layer caching, multi-stage builds, minimal base images
- Docker networking: bridge, host, overlay, macvlan
- Docker volumes: bind mounts vs volumes; persistence patterns
- Docker Compose: multi-service local dev environments
- Docker security: non-root users, read-only filesystems, capabilities, seccomp, AppArmor
- Image optimization: reducing image size, security scanning with Trivy
- Docker registry: Docker Hub, ECR, GCR, Harbor
- Container lifecycle and resource limits (--memory, --cpus)

#### Daily Labs — Week 7
```
Day 1: Build a multi-stage Dockerfile for a Node.js app. Compare image sizes at each stage.
Day 2: Run containers with different network modes. Explain what changes. Capture traffic.
Day 3: Docker Compose: 3-service app (API + database + cache). Healthchecks for each.
Day 4: Scan an image with Trivy. Fix CVEs by changing base image. Scan again.
Day 5: Simulate a container escape (awareness exercise). Apply security hardening.
Day 6: Set up a private registry (Harbor or registry:2). Push/pull images.
Day 7: Build a production-hardened Dockerfile template for your toolkit.
```

#### Production Dockerfile Template
```dockerfile
# syntax=docker/dockerfile:1
FROM ubuntu:22.04 AS base
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

FROM base AS builder
WORKDIR /build
COPY . .
RUN make build

FROM gcr.io/distroless/static:nonroot AS final
COPY --from=builder /build/app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

---

### Week 8: Kubernetes Core Concepts

#### Topics
- K8s architecture: control plane (API server, etcd, scheduler, controller manager) vs worker (kubelet, kube-proxy, container runtime)
- Core objects: Pod, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, CronJob
- Services: ClusterIP, NodePort, LoadBalancer, ExternalName
- Ingress: NGINX Ingress Controller, rules, TLS termination
- ConfigMaps and Secrets
- Namespaces and resource quotas
- Labels, selectors, and annotations
- Rolling updates and rollback strategies
- Health probes: liveness, readiness, startup
- Resource requests and limits

#### Daily Labs — Week 8
```
Day 1: Deploy a 3-tier app (frontend/API/DB) in K8s. Expose via Ingress.
Day 2: Simulate a pod crash loop. Diagnose and fix using logs, describe, events.
Day 3: Set up rolling deployment. Watch rollout. Simulate bad image. Rollback.
Day 4: Configure resource limits. Deploy a pod that exceeds limits. Observe OOMKill.
Day 5: Implement liveness and readiness probes. Simulate probe failures.
Day 6: Create a CronJob that runs a cleanup script. Verify with logs.
Day 7: Full cluster audit: what's running, resource usage, pod health, events.
```

#### Essential kubectl Commands (practice daily)
```bash
# Debugging
kubectl get pods -A -o wide
kubectl describe pod <name> -n <ns>
kubectl logs <pod> -n <ns> --previous -f
kubectl events --sort-by=.lastTimestamp -n <ns>
kubectl exec -it <pod> -n <ns> -- /bin/bash
kubectl top pods -n <ns> --sort-by=cpu

# Resource management
kubectl apply -f manifest.yaml --dry-run=client
kubectl diff -f manifest.yaml
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>
kubectl scale deployment <name> --replicas=5

# Networking
kubectl port-forward svc/<name> 8080:80
kubectl run tmp --image=busybox --rm -it --restart=Never -- wget -qO- http://svc:port

# Inspection
kubectl get all -n <ns>
kubectl api-resources
kubectl explain pod.spec.containers
```

---

### Week 9: Kubernetes Advanced — RBAC, Storage, Networking

#### Topics
- RBAC: Roles, ClusterRoles, RoleBindings, ClusterRoleBindings, ServiceAccounts
- Network Policies: ingress/egress rules, namespace isolation
- Persistent storage: PV, PVC, StorageClass, dynamic provisioning
- StatefulSets: headless services, stable network identity, ordered deployment
- HPA and VPA: autoscaling based on metrics
- Pod Disruption Budgets
- Priority Classes
- Taints, tolerations, and node affinity
- Kubernetes networking internals: CNI, kube-proxy modes, CoreDNS

#### Daily Labs — Week 9
```
Day 1: Create RBAC: developer role (read-only in namespace), ops role (full access). Test with impersonation.
Day 2: Apply network policy: block all ingress, then allow only from same namespace.
Day 3: Deploy a StatefulSet (MySQL or Redis cluster). Test stable network identities.
Day 4: Configure HPA for a Deployment. Generate load with hey/k6. Watch scaling.
Day 5: Implement PodDisruptionBudget. Simulate node drain. Verify behavior.
Day 6: Deploy workload with node affinity (SSD nodes only). Use taints to keep monitoring off app nodes.
Day 7: Trace a request inside the cluster: pod → service → kube-proxy → iptables → destination.
```

---

### Week 10: Helm & Package Management

#### Topics
- Helm architecture: charts, releases, repositories, hooks
- Chart structure: Chart.yaml, values.yaml, templates/, helpers, NOTES.txt
- Go templating: functions, pipelines, conditionals, loops, named templates
- Values management: --set, --values, value hierarchy
- Chart upgrades, rollbacks, and lifecycle hooks
- Helm secrets management (helm-secrets plugin)
- Building reusable charts: sub-charts, chart dependencies
- Helmfile for multi-chart deployments
- OCI registry for Helm charts

#### Daily Labs — Week 10
```
Day 1: Install 3 community charts (NGINX, cert-manager, metrics-server). Customize each with values.
Day 2: Build a Helm chart for your own application from scratch.
Day 3: Implement chart hooks: pre-install DB migration, post-install smoke test.
Day 4: Use helm-secrets to encrypt sensitive values. Commit encrypted file.
Day 5: Create a Helmfile for a 5-chart stack. Deploy all at once with dependencies.
Day 6: Package and push a chart to an OCI registry (GitHub Container Registry).
Day 7: Simulate a bad Helm upgrade. Use rollback. Investigate what changed.
```

---

### Week 11: GitOps with ArgoCD

#### Topics
- GitOps principles: Git as single source of truth, declarative, pull-based
- ArgoCD architecture: application controller, repo server, API server, Dex
- Application CRDs: Application, AppProject, ApplicationSet
- Sync policies: manual vs automated, self-healing, pruning
- ApplicationSet: cluster generators, git generators, list generators
- Rollout strategies with Argo Rollouts: canary, blue-green
- Notifications: Slack, email, webhook on sync events
- ArgoCD RBAC and SSO integration
- Image updater for automated image tag updates
- Multi-cluster deployments

#### Daily Labs — Week 11
```
Day 1: Install ArgoCD. Deploy your app from Git repo. Modify manifest. Watch auto-sync.
Day 2: Configure AppProject with allowed repos, namespaces, and resource restrictions.
Day 3: Create ApplicationSet for 3 environments (dev/staging/prod) from one template.
Day 4: Implement Argo Rollout: canary deployment with 20% traffic step.
Day 5: Simulate drift: manually modify a K8s resource. Watch ArgoCD detect and heal it.
Day 6: Set up notifications: Slack message on deployment success/failure.
Day 7: Design multi-cluster GitOps architecture (diagram it, then implement basic version).
```

---

### Week 12: Kubernetes Internals & Troubleshooting Mastery

#### Topics
- API server internals: admission controllers, webhooks (validating/mutating)
- etcd: what's stored, backup/restore, health checks
- Scheduler internals: filtering, scoring, custom schedulers
- Controller Manager: how controllers work (reconciliation loop)
- CNI deep dive: pod network setup, inter-pod communication across nodes
- CRDs and operators: how they extend Kubernetes
- Kubernetes upgrade process
- Node troubleshooting: kubelet, kube-proxy, container runtime

#### Kubernetes Troubleshooting Playbook

**Pod not starting — systematic checklist:**
```
1. kubectl describe pod → check Events section
2. Check image: pull error? Wrong name? Registry auth?
3. Check resources: requested > available?
4. Check node: kubectl describe node → conditions, capacity
5. Check init containers: did they complete?
6. Check probes: too aggressive readiness probe?
7. Check configmaps/secrets: mounted correctly?
8. Check RBAC: service account has needed permissions?
9. Check network policy: DNS resolvable?
10. kubectl logs --previous (if CrashLoopBackOff)
```

**Service not reachable — systematic checklist:**
```
1. Is the pod running and ready?
2. Does service selector match pod labels? (kubectl get ep <svc>)
3. Is the port correct (containerPort vs servicePort)?
4. Can you reach it via ClusterIP directly?
5. Is there a network policy blocking egress/ingress?
6. kube-proxy running? iptables rules exist?
7. DNS resolving? (kubectl run dns-test --image=busybox --rm -it -- nslookup <svc>)
8. Ingress configured correctly? TLS cert valid?
```

#### Daily Labs — Week 12
```
Day 1: Implement a validating webhook that rejects pods without resource limits.
Day 2: Build a simple operator using shell scripts + kubectl (reconciles desired state).
Day 3: Backup etcd. Simulate cluster corruption. Restore from backup.
Day 4: Full cluster upgrade: control plane → worker nodes (kubeadm workflow).
Day 5: Simulate and diagnose: pod evicted, node NotReady, DNS broken, ImagePullBackOff.
Day 6: Review 10 common K8s interview problem scenarios. Solve each in < 5 min.
Day 7: Write your own K8s troubleshooting runbook (this becomes a portfolio piece).
```

#### Phase 2 Mastery Checklist

- [ ] Writes production-quality Dockerfiles with security hardening
- [ ] Deploys and manages applications in Kubernetes without GUI
- [ ] Diagnoses any K8s issue systematically within 10 minutes
- [ ] Implements RBAC from scratch for a multi-team cluster
- [ ] Builds and maintains Helm charts for real applications
- [ ] Implements GitOps workflow with ArgoCD end-to-end
- [ ] Explains Kubernetes networking internals (CNI, kube-proxy, CoreDNS)
- [ ] Implements HPA and observes autoscaling behavior
- [ ] Can recover a cluster from etcd backup

---

## 10. PHASE 3 — CLOUD & INFRASTRUCTURE AS CODE

**Duration:** Weeks 13–18  
**Goal:** Master AWS + Terraform deeply; get working knowledge of Azure + GCP

---

### Week 13: AWS Core Services

#### Topics
- IAM: users, roles, policies, trust relationships, permission boundaries, STS, MFA
- EC2: instance types, AMIs, user data, instance profiles, placement groups, spot/reserved
- VPC: subnets, route tables, internet gateways, NAT gateways, VPC peering, endpoints
- S3: bucket policies, versioning, lifecycle rules, encryption, replication, presigned URLs
- RDS: Multi-AZ, read replicas, parameter groups, snapshots, connection pooling
- ELB: ALB vs NLB vs CLB, target groups, listeners, rules, health checks
- Auto Scaling: launch templates, scaling policies, warm pools
- Route 53: hosted zones, record types, routing policies (weighted, latency, failover)
- CloudWatch: metrics, logs, alarms, dashboards, log insights queries
- Security: Security Groups, NACLs, AWS WAF, Shield, GuardDuty basics

#### Daily Labs — Week 13
```
Day 1: Build a 3-tier VPC from scratch: public/private/data subnets, NAT, IGW, route tables.
Day 2: Launch EC2 with IAM role. Access S3 without access keys. Verify instance metadata.
Day 3: Set up ALB → Auto Scaling Group. Terminate an instance. Verify replacement.
Day 4: Multi-AZ RDS. Simulate AZ failure. Measure failover time.
Day 5: Route 53 weighted routing: split traffic 80/20 between two EC2 instances.
Day 6: Build a CloudWatch alarm: CPU > 80% for 5 min → SNS → Email. Test it.
Day 7: Perform an IAM audit: find over-privileged roles, fix with least privilege.
```

---

### Week 14: Terraform — Infrastructure as Code

#### Topics
- Terraform architecture: providers, resources, data sources, state, backend
- HCL syntax: variables, outputs, locals, expressions, functions
- State management: remote state, state locking, workspaces, state import/rm/mv
- Modules: creating, calling, versioning, registry
- Provisioners (and why to avoid them)
- Terraform Cloud / Atlantis for team workflows
- Dependency management: implicit vs explicit dependencies, depends_on
- Lifecycle meta-arguments: create_before_destroy, prevent_destroy, ignore_changes
- Dynamic blocks and for_each / count
- Testing: terraform validate, tflint, checkov, terratest

#### Production Terraform Structure
```
infra/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── prod/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── eks-cluster/
│   ├── rds/
│   └── alb/
├── .terraform-version
└── versions.tf
```

#### Daily Labs — Week 14
```
Day 1: Terraform the VPC you built manually in Week 13. Verify identical output.
Day 2: Create reusable VPC module. Call it from dev and prod with different configs.
Day 3: Set up remote state in S3 + DynamoDB locking. Simulate concurrent apply. Observe lock.
Day 4: Use for_each to create 5 S3 buckets with different configs from a map.
Day 5: Import an existing EC2 instance into state. Modify it. Plan and apply.
Day 6: Run checkov on your Terraform. Fix all HIGH severity findings.
Day 7: Write a Terraform module for EKS with worker node groups, OIDC, and add-ons.
```

---

### Week 15: AWS Advanced & EKS

#### Topics
- EKS: cluster architecture, managed node groups, Fargate, add-ons
- EKS networking: VPC CNI, pod identity, IRSA (IAM Roles for Service Accounts)
- ECS vs EKS vs Lambda: when to use which
- AWS networking advanced: Transit Gateway, PrivateLink, Direct Connect concepts
- CloudTrail, Config, Security Hub, Inspector, Macie overview
- AWS Secrets Manager and Parameter Store
- Lambda: functions, triggers, layers, VPC integration, cold starts
- SQS, SNS, EventBridge: event-driven patterns
- Cost optimization: Savings Plans, Reserved Instances, Cost Explorer, cost allocation tags

#### Daily Labs — Week 15
```
Day 1: Provision EKS with Terraform (eksctl or terraform-aws-eks module). Install add-ons.
Day 2: Configure IRSA: pod accesses S3 without static credentials. Verify with aws-vault.
Day 3: Deploy a workload on EKS Fargate. Compare behavior with node group deployment.
Day 4: Set up AWS Secrets Manager. Inject secrets into K8s pods via External Secrets Operator.
Day 5: Build a serverless event pipeline: S3 upload → Lambda → SQS → processing function.
Day 6: Run AWS Cost Explorer. Identify top 3 cost drivers. Build a savings plan.
Day 7: CloudTrail investigation: find who deleted an S3 bucket and when (simulated).
```

---

### Week 16: Ansible — Configuration Management

#### Topics
- Ansible architecture: control node, managed nodes, inventory, playbooks, roles
- YAML syntax for Ansible: tasks, handlers, variables, filters, conditionals, loops
- Modules: command, shell, file, copy, template, apt/yum, service, user, git, aws_*
- Roles: directory structure, dependencies, galaxy
- Ansible Vault: encrypting secrets
- Dynamic inventory: AWS, Azure, GCP plugins
- Idempotency: understanding and testing it
- Ansible vs Terraform: when to use which
- Strategies: free, linear, rolling updates
- Testing: molecule + testinfra

#### Daily Labs — Week 16
```
Day 1: Write a playbook to fully configure a fresh Ubuntu server (user, SSH hardening, packages, firewall).
Day 2: Create a role for installing and configuring NGINX with a Jinja2 template.
Day 3: Use dynamic inventory to target all EC2 instances with tag "env=dev".
Day 4: Implement a rolling update playbook: update servers 2 at a time, check health before continuing.
Day 5: Encrypt secrets with Ansible Vault. Use them in a playbook without exposing values.
Day 6: Test a role with molecule (Docker driver). Write assertions with testinfra.
Day 7: Ansible + Terraform together: Terraform provisions infra, Ansible configures it.
```

---

### Week 17: Azure & GCP Fundamentals

#### Azure Topics
- Azure architecture: subscriptions, resource groups, management groups
- Core services: VMs, VNets, Azure DNS, Azure Load Balancer, Application Gateway
- AKS: cluster provisioning, node pools, AGIC (Application Gateway Ingress Controller)
- Azure DevOps: pipelines, repos, boards (overview)
- Azure AD / Entra ID: roles, service principals, managed identities
- ARM templates vs Bicep vs Terraform for Azure
- Azure Monitor, Log Analytics, Application Insights

#### GCP Topics
- GCP architecture: projects, folders, organization
- Core services: GCE, GCS, Cloud SQL, GKE, Cloud Run
- GKE: Autopilot vs Standard, Workload Identity
- Cloud IAM: roles, service accounts, Workload Identity Federation
- Cloud Build, Artifact Registry
- VPC, Cloud DNS, Cloud Load Balancing
- BigQuery basics for SRE (querying logs at scale)

#### Daily Labs — Week 17
```
Day 1: Provision an AKS cluster with Terraform. Deploy an application.
Day 2: Set up Azure DevOps pipeline (basic) that deploys to AKS.
Day 3: Managed identity in Azure: VM accesses Key Vault without credentials.
Day 4: Provision GKE cluster (Autopilot). Deploy app. Configure Workload Identity.
Day 5: Cloud Run: deploy a containerized API, configure traffic splitting for canary.
Day 6: Multi-cloud comparison: identical VPC/networking setup in AWS vs Azure vs GCP.
Day 7: Map equivalent services across clouds (your reference card for interviews).
```

---

### Week 18: Phase 3 Consolidation — Real-World IaC Project

#### Major Project: Multi-Environment AWS Infrastructure

Build a complete Terraform-managed infrastructure:

```
Project: production-grade-infra/
├── modules/
│   ├── networking/         # VPC, subnets, NAT, IGW
│   ├── eks/                # EKS cluster, node groups, OIDC
│   ├── rds/                # Multi-AZ RDS with parameter groups
│   ├── alb/                # ALB with HTTPS, WAF integration
│   ├── monitoring/         # CloudWatch, alarms, dashboards
│   └── security/           # IAM roles, policies, KMS keys
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── .github/workflows/
│   └── terraform.yml       # CI pipeline for Terraform
├── tests/
│   └── terratest/
└── README.md               # Architecture diagram + usage guide
```

**Deliverables:**
- [ ] All infra provisioned via Terraform, no manual clicking
- [ ] State in S3, locked with DynamoDB
- [ ] CI pipeline: plan on PR, apply on merge to main
- [ ] checkov passes (no HIGH/CRITICAL findings)
- [ ] Full README with architecture diagram

#### Phase 3 Mastery Checklist

- [ ] Can architect a production VPC from memory
- [ ] Terraform: writes modules, manages state, handles drift
- [ ] Explains IAM trust relationships and IRSA clearly
- [ ] Configures EKS/AKS from scratch with Terraform
- [ ] Ansible: writes idempotent playbooks for server configuration
- [ ] Maps equivalent services across AWS/Azure/GCP
- [ ] Has a working IaC project in GitHub portfolio

---

## 11. PHASE 4 — CI/CD, GITOPS & AUTOMATION

**Duration:** Weeks 19–22  
**Goal:** Design and build production-grade CI/CD pipelines with security integrated

---

### Week 19: GitHub Actions Deep Dive

#### Topics
- Workflow syntax: events, jobs, steps, needs, outputs, contexts
- Runners: GitHub-hosted vs self-hosted, matrix builds
- Secrets management in Actions: repository, environment, organization secrets
- Caching: cache action, layer caching for Docker
- Reusable workflows: calling workflows from other repos
- Composite actions: packaging multi-step logic
- Environments and deployment protection rules
- OIDC with cloud providers (no static credentials)
- GitHub Container Registry (GHCR)
- Security: SAST, dependency scanning, secret scanning

#### Production CI/CD Pipeline Template

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # --- Stage 1: Code Quality ---
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Lint
        run: flake8 .
      - name: Test
        run: pytest --cov=. --cov-report=xml
      - name: Upload coverage
        uses: codecov/codecov-action@v4

  # --- Stage 2: Security Scan ---
  security-scan:
    runs-on: ubuntu-latest
    needs: lint-and-test
    steps:
      - uses: actions/checkout@v4
      - name: SonarQube Scan
        uses: sonarqube-quality-gate-action@main
      - name: Dependency audit
        run: pip-audit -r requirements.txt
      - name: Secret scan
        uses: trufflesecurity/trufflehog@main

  # --- Stage 3: Build & Push ---
  build-and-push:
    runs-on: ubuntu-latest
    needs: security-scan
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
      id-token: write   # For OIDC
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/github-actions-role
          aws-region: us-east-1
      - name: Build, scan, and push image
        run: |
          docker build -t $IMAGE:${{ github.sha }} .
          trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE:${{ github.sha }}
          docker push $IMAGE:${{ github.sha }}

  # --- Stage 4: Deploy ---
  deploy:
    runs-on: ubuntu-latest
    needs: build-and-push
    environment: production
    steps:
      - name: Update ArgoCD application
        run: |
          yq e '.spec.source.helm.parameters[0].value = "${{ github.sha }}"' \
            -i argocd/app.yaml
          git commit -am "Deploy ${{ github.sha }}"
          git push
```

#### Daily Labs — Week 19
```
Day 1: Build CI pipeline: lint → test → coverage report on every PR.
Day 2: Add Docker build + Trivy scan. Fail if HIGH/CRITICAL CVE found.
Day 3: Configure OIDC with AWS. Push to ECR without static credentials.
Day 4: Set up reusable workflow: one file called by 3 microservice repos.
Day 5: Implement matrix build: test across Python 3.10, 3.11, 3.12.
Day 6: Add environment protection: production requires manual approval.
Day 7: End-to-end: commit code → tests → security scan → build → push → ArgoCD deploys.
```

---

### Week 20: Jenkins & Enterprise CI/CD

#### Topics
- Jenkins architecture: master/controller, agents, executors
- Jenkinsfile: declarative vs scripted pipelines
- Shared libraries: vars/, src/, resources/ structure
- Jenkins agents: static vs dynamic (Kubernetes plugin)
- Credentials management: Jenkins credentials store, HashiCorp Vault integration
- Multibranch pipelines and organization folders
- Jenkins X (overview)
- Pipeline optimization: parallelism, caching, workspace cleanup
- Backup, HA, and scaling Jenkins
- Jenkins as code: JCasC (Jenkins Configuration as Code)

#### Daily Labs — Week 20
```
Day 1: Install Jenkins on Kubernetes using Helm. Configure with JCasC.
Day 2: Write Declarative Jenkinsfile for your app: stages, parallel steps, post actions.
Day 3: Create a shared library. Move repeated logic (build, scan, deploy) into it.
Day 4: Configure Jenkins to use Kubernetes agents: pods spin up per build, delete after.
Day 5: Integrate Vault: Jenkins pulls secrets at pipeline runtime, never stores them.
Day 6: Implement a multibranch pipeline. Simulate PR workflow with feature branch.
Day 7: Jenkins performance: build 10 jobs in parallel. Observe agent scaling. Optimize.
```

---

### Week 21: CI/CD Design Patterns & Advanced GitOps

#### Topics
- CI/CD design principles: fast feedback, idempotent, reproducible, observable
- Pipeline patterns: fan-out, fan-in, canary, feature flags
- Deployment strategies in depth:
  - Rolling: gradual pod replacement
  - Blue-Green: two identical environments, traffic switch
  - Canary: percentage-based traffic split
  - A/B testing: user-segment routing
  - Shadow deployment: duplicate traffic, no impact
- Feature flags: LaunchDarkly, Unleash, OpenFeature
- Database migrations in CI/CD: Flyway, Liquibase patterns
- Multi-environment promotion: dev → staging → prod
- Release automation: semantic-release, conventional commits, changelogs
- GitOps advanced: Flux vs ArgoCD comparison

#### Daily Labs — Week 21
```
Day 1: Implement blue-green deployment on Kubernetes. Test zero-downtime switch.
Day 2: Argo Rollouts: canary with automated analysis (metric-based promotion/rollback).
Day 3: Implement feature flags: deploy a feature to 10% of users.
Day 4: Database migration in pipeline: Flyway migration runs before app deployment.
Day 5: Multi-env promotion: git tag triggers promotion from staging to prod (gated).
Day 6: Implement shadow deployment: duplicate production traffic to a new service version.
Day 7: Design a CI/CD architecture for a 10-microservice application (whiteboard it).
```

---

### Week 22: Phase 4 Consolidation — Complete CI/CD Platform

#### Capstone Project: Full CI/CD Platform

Build an end-to-end CI/CD platform:

**Components:**
- GitHub Actions for application CI (build/test/scan/push)
- Jenkins for infrastructure pipeline (Terraform plan/apply)
- ArgoCD for GitOps-based deployment
- Argo Rollouts for progressive delivery
- Prometheus/Grafana for pipeline observability
- Slack notifications for all pipeline events

**Pipeline flow:**
```
Developer pushes code
    → GitHub Actions: lint + test + SAST + image build + Trivy
    → On success: update GitOps repo with new image SHA
    → ArgoCD detects change: deploys with Argo Rollouts (canary)
    → Argo Rollouts: checks metrics (error rate, latency)
    → If metrics OK: promote to 100%; if not: auto-rollback
    → Slack: notify team of success or failure with details
```

---

## 12. PHASE 5 — OBSERVABILITY, MONITORING & SRE

**Duration:** Weeks 23–26  
**Goal:** Build full observability stacks; implement SRE practices from scratch

---

### Week 23: Prometheus & Grafana

#### Topics
- Observability pillars: metrics, logs, traces (the three pillars)
- Prometheus architecture: server, scrape configs, service discovery, TSDB, alertmanager
- PromQL: selectors, range vectors, aggregation operators, functions
- Kubernetes monitoring: kube-prometheus-stack, node-exporter, kube-state-metrics
- Custom metrics: instrumentation with client libraries (Python, Go)
- Alertmanager: routing, receivers, silences, inhibitions, grouping
- Grafana: data sources, dashboard building, variables, alerting
- Recording rules: pre-computing expensive queries
- Long-term storage: Thanos or Mimir for multi-cluster metrics

#### Essential PromQL Patterns
```promql
# CPU usage by pod (top consumers)
topk(10, sum(rate(container_cpu_usage_seconds_total{namespace="prod"}[5m])) by (pod))

# Memory usage % of limit
sum(container_memory_working_set_bytes) by (pod) /
sum(kube_pod_container_resource_limits{resource="memory"}) by (pod) * 100

# HTTP error rate (5xx)
sum(rate(http_requests_total{status=~"5.."}[5m])) /
sum(rate(http_requests_total[5m])) * 100

# P99 latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))

# Deployment replicas desired vs available
kube_deployment_status_replicas_available / kube_deployment_spec_replicas < 1
```

#### Daily Labs — Week 23
```
Day 1: Install kube-prometheus-stack via Helm. Explore all default dashboards.
Day 2: Write 5 custom PromQL queries for your application. Build a dashboard.
Day 3: Instrument a Python app: expose /metrics with custom counter, gauge, histogram.
Day 4: Configure Alertmanager: PagerDuty for critical, Slack for warning. Test routing.
Day 5: Recording rules: convert 3 expensive queries into recording rules. Verify speed gain.
Day 6: Set up Thanos: multi-cluster query federation. Query metrics from 2 clusters.
Day 7: Build a production Kubernetes dashboard: cluster health, app SLIs, cost overview.
```

---

### Week 24: ELK Stack & Logging

#### Topics
- ELK/EFK architecture: Elasticsearch, Logstash/Fluentd/Fluent Bit, Kibana
- Log shipping: Fluent Bit DaemonSet in Kubernetes, multi-line parsing
- Elasticsearch: indices, shards, mappings, ILM (Index Lifecycle Management)
- Kibana: Discover, dashboards, saved searches, Lens, Alerting
- Log parsing: grok patterns, JSON parsing, field extraction
- Log retention and cost management
- OpenSearch as Elasticsearch alternative
- Structured logging best practices
- Correlation IDs for distributed tracing

#### Daily Labs — Week 24
```
Day 1: Deploy EFK stack on Kubernetes. All pod logs flow into Elasticsearch automatically.
Day 2: Parse NGINX access logs with Fluent Bit grok filter. Extract: IP, method, path, status, latency.
Day 3: Kibana dashboard: top error paths, latency by endpoint, error rate over time.
Day 4: Set up ILM policy: hot (7 days, 50GB) → warm (30 days) → delete.
Day 5: Implement correlation ID: trace a single request across 3 microservices in logs.
Day 6: Alert on log patterns: 10+ ERROR logs in 1 minute → Slack notification.
Day 7: Simulate log explosion (a loop logging 10k/sec). Diagnose and mitigate backpressure.
```

---

### Week 25: Distributed Tracing, Datadog & CloudWatch

#### Topics
- Distributed tracing: why it's needed, how it works (trace ID, span, parent span)
- OpenTelemetry: the standard (SDK, collector, exporters)
- Jaeger and Zipkin: open-source tracing backends
- Datadog APM: auto-instrumentation, service map, flame graphs, log correlation
- Datadog infrastructure monitoring: agent, integrations, dashboards, monitors
- AWS CloudWatch: metrics, logs, Container Insights, dashboards, composite alarms
- CloudWatch Logs Insights: query syntax, common patterns
- AWS X-Ray: distributed tracing for AWS services

#### Daily Labs — Week 25
```
Day 1: Instrument a Python microservice with OpenTelemetry. Visualize traces in Jaeger.
Day 2: Install Datadog agent on Kubernetes. Enable APM, logs, infra monitoring.
Day 3: Datadog dashboard: P50/P95/P99 latency, error rate, throughput by service.
Day 4: CloudWatch Container Insights: EKS cluster view, pod metrics, log groups.
Day 5: CloudWatch Logs Insights: query for errors, extract metrics from unstructured logs.
Day 6: Correlate: single request → trace in Datadog → corresponding log lines in CloudWatch.
Day 7: Build an observability runbook: what to check first when an alert fires.
```

---

### Week 26: SRE Concepts & Implementation

#### Topics
- SRE philosophy: toil, error budget, reliability as a feature
- SLI (Service Level Indicator): what to measure (availability, latency, error rate, saturation)
- SLO (Service Level Objective): setting realistic targets
- SLA (Service Level Agreement): contractual commitments
- Error budgets: policy, freeze, burn rate alerts
- Toil: identifying, quantifying, eliminating
- Incident management: severity levels, on-call rotations, escalation
- Postmortem culture: blameless, five whys, action items
- Capacity planning: load testing, growth modeling
- Chaos engineering: principles, steady state, hypothesis, run, analyze (GameDay)

#### SLO Framework Implementation

```yaml
# Example SLO definitions for a web API
slos:
  availability:
    description: "99.9% of requests succeed (non-5xx)"
    sli: |
      sum(rate(http_requests_total{status!~"5.."}[1h]))
      / sum(rate(http_requests_total[1h]))
    target: 0.999
    window: 30d

  latency:
    description: "99% of requests complete in < 500ms"
    sli: |
      histogram_quantile(0.99,
        sum(rate(http_request_duration_seconds_bucket[1h])) by (le))
    target: 0.5  # seconds
    window: 30d

# Error budget calculation
# Budget = 1 - SLO = 0.1% = 43.8 minutes/month
# If burned > 50% in 7 days: freeze feature work
# If burned > 100% in 30 days: full reliability mode
```

#### Daily Labs — Week 26
```
Day 1: Define SLIs for a 3-tier application. Create SLO dashboards in Grafana.
Day 2: Implement multi-window burn rate alerts (fast burn + slow burn per Google SRE book).
Day 3: Run a chaos experiment: kill a pod, inject latency, exhaust connections. Document findings.
Day 4: Write a postmortem for a simulated outage. Follow the blameless template.
Day 5: Capacity planning exercise: given current load + 3x growth projection, what resources needed?
Day 6: Design an on-call rotation and escalation policy for a 6-person team.
Day 7: Build your SRE Portfolio piece: SLO dashboard + runbook + alert playbook for a demo app.
```

---

## 13. PHASE 6 — DEVSECOPS & SECURITY ENGINEERING

**Duration:** Weeks 27–30  
**Goal:** Integrate security throughout the development lifecycle

---

### Week 27: Container & Kubernetes Security

#### Topics
- Container security model: namespaces, cgroups, capabilities, seccomp, AppArmor
- Image security: base image selection, CVE scanning, SBOM generation
- Kubernetes security contexts: runAsNonRoot, readOnlyRootFilesystem, drop capabilities
- Pod Security Standards (PSS): privileged, baseline, restricted
- Admission controllers: OPA/Gatekeeper, Kyverno policies
- Runtime security: Falco for threat detection
- Network policies: zero-trust pod networking
- Secret management: External Secrets Operator, Vault Agent Injector
- Supply chain security: cosign image signing, SLSA framework
- CIS Kubernetes Benchmark

#### Daily Labs — Week 27
```
Day 1: Apply restricted Pod Security Standard to a namespace. Fix all violations.
Day 2: Install Kyverno. Write policies: no latest tags, require resource limits, require non-root.
Day 3: Install Falco. Trigger alerts: exec into pod, read sensitive file, unexpected outbound connection.
Day 4: Sign Docker images with cosign. Verify in admission controller before running.
Day 5: External Secrets Operator: sync secrets from AWS Secrets Manager to Kubernetes.
Day 6: Run kube-bench (CIS benchmark). Remediate HIGH severity findings.
Day 7: Design a K8s security architecture for a multi-tenant cluster (document + diagram).
```

---

### Week 28: DevSecOps Pipeline Integration

#### Topics
- Security scanning in CI/CD:
  - SAST (Static Application Security Testing): SonarQube, Semgrep
  - DAST (Dynamic Application Security Testing): OWASP ZAP
  - SCA (Software Composition Analysis): Snyk, Dependabot
  - Container scanning: Trivy, Grype
  - IaC scanning: checkov, tfsec, terrascan
  - Secret scanning: TruffleHog, GitLeaks, GitHub Secret Scanning
- Shift-left security: security gates in PRs, not after deployment
- Security as code: policy-as-code, compliance-as-code
- OWASP Top 10: understanding and mitigating each
- Software supply chain: SLSA levels, SBOM (CycloneDX, SPDX)

#### Complete DevSecOps Pipeline
```
Code Push
    ├── Pre-commit: gitleaks (secret scan), conventional commit lint
    ├── PR Gate:
    │   ├── SAST: SonarQube quality gate (coverage > 80%, no blockers)
    │   ├── SCA: Snyk (no HIGH vulns in dependencies)
    │   └── IaC scan: checkov (no CRITICAL findings)
    ├── Build Gate:
    │   ├── Container scan: Trivy (fail on CRITICAL)
    │   ├── SBOM generation: syft → attach to image
    │   └── Image signing: cosign
    ├── Staging Gate:
    │   └── DAST: OWASP ZAP against staging URL
    └── Production:
        └── Signed image only + runtime security (Falco)
```

#### Daily Labs — Week 28
```
Day 1: SonarQube: scan your Python app. Fix all blocker issues. Set quality gate.
Day 2: Full Trivy integration: scan image, scan IaC, scan SBOM. Report in CI.
Day 3: Implement gitleaks pre-commit hook. Test by "accidentally" committing a test secret.
Day 4: OWASP ZAP: run against a vulnerable app (DVWA). Analyze report.
Day 5: Checkov: scan your Terraform. Fix HIGH/CRITICAL. Add to PR pipeline.
Day 6: Generate and verify SBOM: syft for image, grype for vulnerability correlation.
Day 7: Build the complete DevSecOps pipeline in GitHub Actions from scratch.
```

---

### Week 29: Secrets Management & IAM Security

#### Topics
- HashiCorp Vault: architecture, secrets engines, auth methods, policies, leases
- Vault use cases: dynamic secrets, PKI, database credentials, transit encryption
- AWS Secrets Manager vs Parameter Store vs Vault: when to use which
- IAM best practices: least privilege, role assumption, permission boundaries
- Zero-trust networking: mTLS, service-to-service auth, SPIFFE/SPIRE
- Kubernetes secrets encryption at rest (KMS integration)
- Secret rotation: automated, zero-downtime
- Audit logging: who accessed what secret, when

#### Daily Labs — Week 29
```
Day 1: Install Vault on Kubernetes. Configure Kubernetes auth method. Inject secrets into pods.
Day 2: Vault dynamic secrets: database engine generates temporary DB credentials per request.
Day 3: Vault PKI: issue TLS certificates for internal services. Auto-rotate before expiry.
Day 4: Implement AWS IAM permission boundaries. Create a developer role that cannot escalate privileges.
Day 5: Set up secret rotation: RDS password rotates every 30 days, zero downtime.
Day 6: Encrypt K8s secrets at rest with AWS KMS. Verify encryption in etcd.
Day 7: Audit exercise: using Vault audit logs, reconstruct who accessed the production DB credentials.
```

---

### Week 30: Infrastructure Security & Compliance

#### Topics
- Cloud security posture management (CSPM): AWS Security Hub, Azure Security Center
- AWS-specific: GuardDuty, Inspector, Macie, CloudTrail, Config rules
- Infrastructure hardening: CIS benchmarks for Linux, Kubernetes, cloud
- Compliance frameworks overview: SOC 2, ISO 27001, PCI-DSS, HIPAA (DevOps implications)
- Security monitoring and SIEM basics
- Penetration testing concepts for DevOps engineers
- Incident response: detection → containment → eradication → recovery → lessons learned

#### Phase 6 Mastery Checklist

- [ ] Implements DevSecOps pipeline with scanning at every stage
- [ ] Runs Vault for dynamic secrets and PKI in Kubernetes
- [ ] Writes Kyverno/Gatekeeper policies for cluster security
- [ ] Can read and interpret Falco alerts and respond appropriately
- [ ] Explains OWASP Top 10 and mitigations for each
- [ ] Designs an IAM structure with least privilege for a 5-team org
- [ ] Can perform a CIS benchmark audit and remediate findings

---

## 14. PHASE 7 — MULTI-CLOUD ARCHITECTURE

**Duration:** Weeks 31–34  
**Goal:** Design and operate production systems across 2–3 clouds

---

### Week 31: Multi-Cloud Networking & Identity

#### Topics
- Multi-cloud networking patterns:
  - Cloud-native: each cloud independent, apps replicated
  - Interconnected: VPC peering, VPN tunnels, AWS Transit Gateway
  - Dedicated: AWS Direct Connect / Azure ExpressRoute / GCP Cloud Interconnect
- Multi-cloud identity: cross-cloud federated identity, Workload Identity Federation
- DNS across clouds: Route 53 + Azure DNS + Cloud DNS integration
- Multi-cloud load balancing and failover
- Global Accelerator, Azure Front Door, Cloud CDN
- Network latency and data transfer cost optimization

#### Daily Labs — Week 31
```
Day 1: Site-to-site VPN: connect AWS VPC and Azure VNet. Test connectivity.
Day 2: Deploy the same app on EKS and AKS. Configure Route 53 failover routing.
Day 3: Federated identity: AWS OIDC trust for GitHub Actions → same pattern on GCP.
Day 4: Multi-cloud DNS: single domain, traffic split between AWS and GCP based on latency.
Day 5: Calculate data transfer costs for a multi-cloud architecture. Identify optimization.
Day 6: Global Accelerator: route user traffic to nearest healthy deployment (AWS + GCP).
Day 7: Design a multi-region, multi-cloud DR architecture (document and diagram).
```

---

### Week 32: High Availability & Disaster Recovery

#### Topics
- HA patterns: active-active, active-passive, N+1, geographic redundancy
- RTO (Recovery Time Objective) and RPO (Recovery Point Objective)
- DR strategies: backup/restore, pilot light, warm standby, multi-site active-active
- Database HA: multi-AZ RDS, Aurora global, Postgres streaming replication
- Kubernetes HA: multi-region cluster federation, Velero for backups
- Data replication: S3 Cross-Region Replication, DynamoDB global tables
- Chaos engineering for HA validation
- DR runbooks and testing cadence

#### DR Architecture Patterns

| Strategy | RTO | RPO | Cost | Use Case |
|---|---|---|---|---|
| Backup & Restore | Hours | Hours | Low | Dev/Test |
| Pilot Light | 10–30 min | Minutes | Medium | Small prod |
| Warm Standby | 5–10 min | Seconds | High | Mid-size prod |
| Multi-site Active-Active | Seconds | Near-zero | Very High | Enterprise |

#### Daily Labs — Week 32
```
Day 1: Set up RDS Multi-AZ. Simulate AZ failure. Measure actual failover time.
Day 2: Velero: back up a K8s namespace. Delete it. Restore. Verify application health.
Day 3: S3 cross-region replication with object lock. Verify RPO for files uploaded.
Day 4: Implement pilot light DR: skeleton infra in DR region. Document runbook to activate.
Day 5: Chaos test: terminate all pods in a deployment. Verify auto-recovery meets SLO.
Day 6: Database backup validation: restore a 1-week-old backup. Verify data integrity.
Day 7: Write a DR plan and test it: document RTO/RPO targets, activation steps, verification.
```

---

### Week 33: Microservices, Service Mesh & Messaging

#### Topics
- Microservices patterns: API gateway, sidecar, strangler fig, saga, CQRS, event sourcing
- Service mesh: what it solves (mTLS, observability, traffic management, retries)
- Istio: architecture (istiod, envoy sidecar), VirtualService, DestinationRule, Gateway
- Traffic management: circuit breaker, retry, timeout, fault injection
- Linkerd as a simpler alternative
- Kafka basics: topics, partitions, consumer groups, offsets, retention
- Message queue patterns: point-to-point, pub/sub, fan-out, dead letter queue
- API gateway patterns: rate limiting, auth, request transformation

#### Daily Labs — Week 33
```
Day 1: Install Istio. Enable injection on a namespace. Verify mTLS between services.
Day 2: Istio traffic management: route 10% traffic to v2 service. Simulate canary.
Day 3: Fault injection: inject 50% failure rate + 2s delay. Observe impact on error budget.
Day 4: Deploy Kafka on Kubernetes. Produce/consume messages. Monitor consumer lag.
Day 5: Build event-driven pipeline: service A → Kafka → service B → database.
Day 6: API gateway: rate limit to 100 req/min per user. Block unauthorized access.
Day 7: Design a microservices architecture for an e-commerce platform (sketch + justify choices).
```

---

### Week 34: Cost Optimization & Performance Engineering

#### Topics
- Cloud cost management: tagging strategy, cost allocation, showback/chargeback
- AWS cost tools: Cost Explorer, Budgets, Trusted Advisor, Compute Optimizer
- Kubernetes cost: kube-cost/OpenCost, namespace/team cost allocation
- Right-sizing: EC2 instance selection, RDS sizing, K8s resource tuning
- Spot/preemptible instances: strategies for stateless workloads
- Performance engineering: profiling, load testing, benchmarking
- Autoscaling strategy: HPA + CA (Cluster Autoscaler) + Karpenter
- Database performance: connection pooling (PgBouncer), query optimization basics
- CDN and caching strategies: CloudFront, Redis/Memcached

#### Daily Labs — Week 34
```
Day 1: AWS Cost Explorer: identify top 5 cost drivers. Build a cost reduction plan.
Day 2: Deploy Karpenter on EKS. Compare node provisioning speed vs Cluster Autoscaler.
Day 3: OpenCost: see per-namespace cost in K8s. Identify the most expensive workload.
Day 4: Load test with k6: ramp from 0 to 1000 concurrent users. Find the breaking point.
Day 5: Right-size a Kubernetes deployment: analyze actual vs requested resources.
Day 6: Spot instances: convert a stateless deployment to use spot. Handle interruptions.
Day 7: Cost optimization report: document potential savings of 20–30% with specific actions.
```

---

## 15. PHASE 8 — ADVANCED SRE & PLATFORM ENGINEERING

**Duration:** Weeks 35–38  
**Goal:** Master advanced reliability engineering and build internal developer platforms

---

### Week 35: Advanced Kubernetes — Operators & Custom Controllers

#### Topics
- Kubernetes operator pattern: controller loop, reconciliation, finalizers
- Building operators: kubebuilder or operator-sdk
- CRD design: versioning, validation (CEL), conversion webhooks
- Operator lifecycle: deploy, upgrade, health management
- Real-world operators: Strimzi (Kafka), Zalando Postgres Operator, cert-manager
- Kubernetes API extension: aggregated API servers
- Admission webhook development
- Kubernetes performance: API server tuning, etcd optimization, controller tuning

#### Daily Labs — Week 35
```
Day 1: Build a simple CRD + controller: manage "Website" resources (Deployment + Service + Ingress).
Day 2: Study cert-manager source: understand its controller structure. Map it to the operator pattern.
Day 3: Build an admission webhook (Go): auto-inject a label on all pods.
Day 4: Operator upgrade: build v1alpha1, then upgrade to v1beta1. Handle conversion.
Day 5: Strimzi: deploy Kafka operator. Manage Kafka cluster via CRs only.
Day 6: API performance: measure kube-apiserver under 1000 req/sec. Identify bottlenecks.
Day 7: Design an operator for your team's most repeated manual operation.
```

---

### Week 36: Platform Engineering & Internal Developer Platforms

#### Topics
- Platform engineering vs DevOps: the distinction and overlap
- Internal Developer Platform (IDP) components: self-service portals, golden paths
- Backstage: service catalog, TechDocs, software templates, plugins
- Golden paths: pre-built templates for new services (app bootstrapping)
- Developer experience metrics: DORA metrics (deployment frequency, lead time, MTTR, change failure rate)
- Paved roads: standardized tooling, shared modules, opinionated choices
- Platform team topology: enabling team vs platform team
- SaaS platform tools: Humanitec, Port, Cortex

#### Daily Labs — Week 36
```
Day 1: Deploy Backstage locally. Add your 3 microservices to the catalog.
Day 2: Create a Backstage software template: scaffolds a new Python microservice with CI, Dockerfile, Helm chart.
Day 3: Integrate TechDocs: your runbooks appear in Backstage from your Git repos.
Day 4: Build a DORA metrics dashboard in Grafana from deployment events.
Day 5: Design a "golden path" for a new microservice: from git init to production in < 30 min.
Day 6: Write an ADR (Architecture Decision Record) for a platform technology choice.
Day 7: Present your IDP design (5-minute presentation, recorded). Practice clear communication.
```

---

### Week 37: Chaos Engineering & Production Resilience

#### Topics
- Chaos engineering principles: define steady state, form hypothesis, run experiment, analyze
- Tools: Chaos Monkey, Litmus Chaos, Gremlin, AWS Fault Injection Simulator
- Kubernetes chaos: pod failure, node failure, network partition, disk pressure
- Database chaos: connection exhaustion, slow queries, primary failure
- Network chaos: latency injection, packet loss, DNS failure
- Building a GameDay: scope, hypothesis, execution, results, retrospective
- Chaos in CI/CD: automated resilience tests in staging
- Production chaos maturity model: starting small, graduating safely

#### Daily Labs — Week 37
```
Day 1: Litmus Chaos: run pod-delete experiment on staging. Verify SLO holds.
Day 2: Network chaos: inject 500ms latency between two services. Verify timeout + retry handles it.
Day 3: DNS chaos: break CoreDNS for 30 seconds. What services fail? What self-heals?
Day 4: Node failure: drain and delete a worker node. All pods reschedule within SLO?
Day 5: DB connection exhaustion: max connections reached. Application degrades gracefully?
Day 6: Run a full GameDay: 3 simultaneous failure injections. Incident management practice.
Day 7: Write a chaos engineering program proposal for a hypothetical org.
```

---

### Week 38: System Design & Architecture Mastery

#### Topics
- System design fundamentals: scalability, reliability, availability, consistency, partition tolerance
- CAP theorem and PACELC model
- Database choices: RDBMS, NoSQL (document, key-value, column, graph), NewSQL
- Caching strategies: cache-aside, write-through, write-behind, read-through
- Message queue patterns and event-driven architecture
- API design: REST vs GraphQL vs gRPC
- Rate limiting algorithms: token bucket, leaky bucket, sliding window
- Distributed systems: consensus (Raft/Paxos), leader election, distributed locks
- Production architecture patterns: cell-based architecture, bulkheads, circuit breakers

#### Daily System Design Practice (30 min every day)

**Week 38 System Design Problems:**
```
Day 1: Design a global CDN (like Cloudflare). Focus on edge caches, routing, invalidation.
Day 2: Design a CI/CD system (like GitHub Actions). Focus on scale, isolation, artifacts.
Day 3: Design a multi-cloud logging platform. Handle 1M logs/second.
Day 4: Design an SLO tracking system. Store SLO data, calculate burn rate, alert at scale.
Day 5: Design a secrets management system (like Vault). Focus on HA, audit, dynamic secrets.
Day 6: Design Kubernetes cluster management at scale (like GKE/EKS control plane).
Day 7: Design a deployment system for 10,000 microservices (like Netflix/Uber).
```

---

## 16. PHASE 9 — INTERVIEW SPRINT & PORTFOLIO POLISH

**Duration:** Weeks 39–42  
**Goal:** Convert skills into offers; polish portfolio; ace interviews

---

### Week 39: Resume & LinkedIn Sprint

### Week 40: Mock Interviews (4 per week)

### Week 41: Portfolio Polish & GitHub

### Week 42: Active Applications & Negotiation

*(Full details in sections 19–24 below)*

---

## 17. WEEKLY & MONTHLY MILESTONE TRACKER

### Weekly Milestones

| Week | Phase | Key Milestone | Completion Check |
|---|---|---|---|
| 1 | Linux | Configure a hardened Ubuntu server from scratch | Can repeat it in < 20 min |
| 2 | Linux | Parse logs with awk/grep, write production Bash | 5 scripts in GitHub |
| 3 | Networking | Trace a full HTTP request end-to-end | Explain it without notes |
| 4 | Git | Resolve complex conflicts; explain rebase | Lead a simulated PR review |
| 5 | Python | 7 automation scripts complete | All scripts documented + tested |
| 6 | Phase 1 complete | Infrastructure Toolkit v1 in GitHub | Public repo with README |
| 7 | Docker | Hardened multi-stage Dockerfiles | Image < 50MB, passes Trivy |
| 8 | K8s Core | 3-tier app running in K8s | Exposed via Ingress, probes set |
| 9 | K8s Advanced | RBAC + NetworkPolicy + HPA working | Can explain each line |
| 10 | Helm | Custom chart for your app | Deployed to 3 environments |
| 11 | ArgoCD | GitOps workflow end-to-end | Push → deploy in < 2 min |
| 12 | K8s Internals | Diagnose any K8s issue in < 10 min | Pass troubleshooting test |
| 13 | AWS | 3-tier VPC from scratch | All manual, then Terraform |
| 14 | Terraform | VPC + EKS as modules | No hardcoded values |
| 15 | EKS | Full EKS with IRSA, add-ons | Working OIDC federation |
| 16 | Ansible | Server config management playbooks | Idempotent; tested |
| 17 | Azure/GCP | AKS + GKE both provisioned | Terraform for both |
| 18 | Phase 3 complete | Full IaC project in GitHub | Passes CI + checkov |
| 19 | GitHub Actions | Full CI pipeline | Lint→Test→Scan→Build→Push |
| 20 | Jenkins | K8s-based Jenkins with shared library | Agents scale dynamically |
| 21 | CD Patterns | Blue-green + canary implemented | Zero-downtime verified |
| 22 | Phase 4 complete | Full CI/CD platform | End-to-end demo ready |
| 23 | Prometheus | SLI dashboards for 3 services | Alerts fire correctly |
| 24 | ELK | Full logging pipeline in K8s | Kibana dashboard live |
| 25 | Tracing | Traces in Jaeger + Datadog | Single request traceable |
| 26 | SRE | SLO framework + error budgets | Postmortem written |
| 27 | Security | K8s security hardened | kube-bench GREEN |
| 28 | DevSecOps | Security gates in CI/CD | No CRITICAL vulns pass |
| 29 | Vault | Dynamic secrets in K8s | No static credentials |
| 30 | Phase 6 complete | Full DevSecOps pipeline | End-to-end demo ready |
| 31 | Multi-cloud | Two clouds connected | Failover tested |
| 32 | HA/DR | DR runbook tested | Meets RTO/RPO targets |
| 33 | Service Mesh | Istio mTLS across all services | Traffic management working |
| 34 | Cost Opt | 20% cost reduction identified | Report documented |
| 35 | Operators | Custom operator deployed | Reconciliation working |
| 36 | Platform Eng | Backstage catalog live | Developer can self-serve |
| 37 | Chaos | GameDay executed | SLO held during chaos |
| 38 | System Design | 7 design problems completed | Can explain any in 45 min |
| 39 | Resume | Resume + LinkedIn optimized | Reviewed by 2 people |
| 40 | Mock Interviews | 4 mock interviews done | Recorded and reviewed |
| 41 | Portfolio | All 5 projects polished | Each has README + demo |
| 42 | Applications | 20+ applications sent | 3+ interviews scheduled |

### Monthly Milestones

| Month | Focus | Skills Gained | Portfolio Item |
|---|---|---|---|
| Month 1 | Foundations | Linux + Networking + Bash + Python + Git | Infrastructure Toolkit scripts |
| Month 2 | Containers | Docker + Kubernetes + Helm + ArgoCD | K8s GitOps deployment system |
| Month 3 | Cloud + IaC | AWS + Terraform + Ansible + Azure/GCP | Full IaC project (multi-env) |
| Month 4 | CI/CD | GitHub Actions + Jenkins + CD patterns | Complete CI/CD platform |
| Month 5 | Observability + SRE | Prometheus + ELK + Tracing + SLOs | SLO dashboard + runbooks |
| Month 6 | Security | DevSecOps + Vault + K8s security | Secure pipeline demo |
| Month 7 | Multi-cloud + HA | Multi-cloud networking + DR + Service Mesh | Multi-cloud architecture |
| Month 8 | Advanced | Operators + Platform Eng + Chaos + Design | Platform engineering demo |
| Month 9 | Interview Sprint | All topics reviewed + mock interviews | Full polished portfolio |
| Month 10 | Job Search | Active applications + negotiation | Offer signed |

---

## 18. DAILY PRACTICE ROUTINES

These routines run **every single day** throughout all 42 weeks. They build the muscle memory that makes the difference in interviews.

---

### Daily Routine 1: Bash Scripting (30 min/day)

**Weeks 1–6:** Basic scripts
**Weeks 7–14:** Intermediate (functions, error handling, API calls)
**Weeks 15–28:** Advanced (production-grade with logging, monitoring integration)
**Weeks 29–42:** Review mode + interview scripting challenges

**Weekly Bash Challenges (rotate through these):**
```bash
# Category 1: System Administration
- Write a disk space monitor that alerts via Slack when > 80%
- Log rotation script: compress, archive, delete old logs
- User audit script: find users with sudo that haven't logged in 90 days
- Service health checker: check N services, restart if down, log the event
- Backup script: rsync to remote, verify checksum, clean old backups

# Category 2: Kubernetes Administration
- Pod restarter: find CrashLoopBackOff pods, collect logs, restart, notify
- Resource usage reporter: top N pods by CPU/memory across namespaces
- Namespace cleaner: delete completed jobs, evicted pods older than X days
- Image tagger: update all deployments in a namespace to a new image tag
- Certificate expiry checker: warn for certs expiring in < 30 days

# Category 3: CI/CD Automation
- Deployment notifier: parse git log, extract changes, post to Slack
- Environment diff: compare K8s resources across dev and staging
- Artifact cleanup: delete Docker images from registry older than 30 days
- Test reporter: parse pytest XML output, summarize failures, post to PR
```

---

### Daily Routine 2: Linux Troubleshooting (30 min/day)

Use these scenarios on rotation. Each should be solved without looking up answers after Week 4.

**Tier 1 — Beginner Scenarios (Weeks 1–4):**
```
1. A web server returns 502. What do you check first?
2. System time is wrong. Services are failing TLS checks. Fix it.
3. Disk is 100% full. You can't write to /tmp. How do you fix it?
4. SSH is timing out. The service is running. Diagnose.
5. A process is zombie. What is it? Can you kill it? How?
6. A user's home directory is owned by root. They can't login. Fix.
7. NTP sync is broken. What are the implications? How do you fix?
```

**Tier 2 — Intermediate (Weeks 5–18):**
```
1. Port 443 is in use but no process is showing in lsof. Why?
2. Application writes logs but disk fills up. Logs not rotating. Debug.
3. CPU is spiking to 100% intermittently for 30 seconds. Find cause.
4. Memory is full, swap is full, OOM killer fires. What to do next?
5. Network performance is degraded. 200ms ping to localhost. Debug.
6. iptables is blocking traffic but no explicit DENY rule visible. Why?
7. System clock drifts 5 minutes/hour. Diagnose and fix permanently.
```

**Tier 3 — Advanced (Weeks 19–42):**
```
1. Application has 10,000 open file descriptors and climbing. Diagnose.
2. System call is hanging (strace analysis required). What and why?
3. Kernel OOM kills the wrong process. How do you protect a critical process?
4. Network packets are being dropped at a rate of 1%. Find the layer.
5. A process has a memory leak but only in production. How to debug?
6. High iowait but df shows plenty of space and no writes. Debug.
7. TLS handshake failing intermittently with certificate errors. Debug.
```

---

### Daily Routine 3: Kubernetes Troubleshooting (30 min/day)

**Core K8s Debug Scenarios (rotate weekly):**

```
Scenario 1: CrashLoopBackOff
- What are the 8 common causes?
- How do you distinguish them?
- What are the first 3 commands you run?

Scenario 2: Pending Pod
- Node selector mismatch vs resource exhaustion vs PVC not bound
- How do you distinguish each?
- What if nodes exist with capacity but pod still pending?

Scenario 3: Service not reachable
- Endpoint check → selector check → kube-proxy → network policy
- How do you test from inside the cluster?
- How do you test DNS resolution?

Scenario 4: High memory / OOMKilled
- How do you find which container was OOMKilled?
- How do you set appropriate limits?
- What if limits are set but OOM still fires?

Scenario 5: Deployment stuck on rollout
- Readiness probe failing vs quota exceeded vs image issue
- How do you roll back while diagnosing?

Scenario 6: Ingress not working
- Controller logs → backend service → TLS cert → DNS
- NGINX 404 vs 502 vs 503: what each means

Scenario 7: etcd performance degraded
- Symptoms in API server behavior
- How to check etcd health and latency
- When to defrag etcd
```

---

### Daily Routine 4: Cloud Architecture & Networking (30 min/day)

**Weekly Architecture Questions:**

Week 1: "How would you architect a highly available web application in AWS?"  
Week 2: "How does Route 53 failover routing work, and when would you use it?"  
Week 3: "Explain the difference between NLB and ALB. When to use each?"  
Week 4: "How does VPC peering differ from Transit Gateway? Trade-offs?"  
Week 5: "Design a CI/CD pipeline that deploys to 3 AWS regions simultaneously."  
Week 6: "How do you design a Kubernetes cluster networking architecture?"  
Week 7: "How does service discovery work in Kubernetes?"  
Week 8: "Design a multi-cloud networking architecture for 99.99% availability."  

---

### Daily Routine 5: DevOps Scenario Questions (30 min/day)

Answer these out loud or write them out. Time yourself (target: 5 minutes per question).

**Sample Scenario Questions:**
```
1. "Production is down. Latency spiked from 50ms to 5s at 2 PM. Walk me through your investigation."
2. "A developer pushed a bad config to production via GitOps. How do you respond?"
3. "Your Kubernetes cluster's node CPU is at 90% for 3 hours. What do you do?"
4. "A CI pipeline passes but the deployment silently fails. How do you detect and fix this?"
5. "An engineer says 'the database is slow.' What questions do you ask first?"
6. "You're asked to reduce cloud costs by 30% without reducing reliability. What's your plan?"
7. "A security team finds a critical CVE in your base container image. What's your process?"
8. "A microservice is throwing 500 errors but its logs show nothing unusual. Debug."
9. "Your SLO burn rate alert fires at 3 AM. Walk through your incident response."
10. "An engineer wants to push directly to main. How do you handle this conversation?"
```

---

## 19. INTERVIEW PREPARATION SYSTEM

### The Daily Interview Prep Block (30 min/day)

**Structure (rotate weekly):**
- Monday/Wednesday/Friday: Technical concepts Q&A (5 questions deep dive)
- Tuesday/Thursday: Scenario/behavioral questions (STAR method)
- Saturday: Mock interview practice (30-minute simulated session)
- Sunday: Review the week's weak areas

### Technical Interview Topics by Frequency

**Most Frequently Asked (master these first):**

1. **Kubernetes questions (35% of DevOps interviews)**
   - Explain Kubernetes architecture
   - How do you troubleshoot a pod in CrashLoopBackOff?
   - What is the difference between Deployment, StatefulSet, and DaemonSet?
   - How does Kubernetes networking work internally?
   - Explain RBAC in Kubernetes
   - How do you scale an application in Kubernetes?
   - What is an operator and when would you build one?

2. **CI/CD questions (25%)**
   - Design a CI/CD pipeline from scratch
   - How do you implement zero-downtime deployments?
   - What is GitOps and how does it differ from push-based CI/CD?
   - How do you handle secrets in a CI/CD pipeline?
   - What metrics do you use to measure CI/CD health?

3. **Cloud/AWS questions (20%)**
   - Explain VPC, subnets, route tables, IGW, NAT
   - How does IAM work? What is a trust policy?
   - Design a 3-tier architecture in AWS
   - How do you implement least privilege in IAM?
   - Difference between security groups and NACLs?

4. **Linux/Scripting (15%)**
   - Live scripting exercise (Bash)
   - Troubleshoot a broken service (live scenario)
   - Explain the boot process
   - Write a script to do X (live coding)

5. **System Design (5%+ for senior roles)**
   - Design a deployment system
   - Design a monitoring platform
   - Design a secrets management system

### Behavioral Interview Framework (STAR + DevOps context)

**Always prepare answers for:**
```
1. "Tell me about a production incident you handled."
   → Pick one with real technical depth. Explain the SLO impact, your investigation steps,
     the root cause, the fix, and the prevention measure you put in place.

2. "Describe a time you improved a deployment process."
   → Quantify: reduced deployment time from X to Y, reduced failure rate from X to Y.

3. "Tell me about a time you disagreed with a technical decision."
   → Show you can disagree professionally, with data, and can commit once decided.

4. "How do you handle being on-call?"
   → Show you understand incident management, escalation, and postmortems.

5. "Describe your approach to infrastructure security."
   → Show security-first thinking: shift-left, least privilege, secret rotation.
```

---

## 20. COMMUNICATION & SOFT SKILLS PROGRAM

### Why This Matters

Senior engineers fail at lower levels not because of technical skills, but because they cannot:
- Explain technical decisions to stakeholders
- Handle difficult conversations about outages
- Write clear postmortems
- Present architecture proposals effectively

### Daily Communication Exercise (15 min/day)

**Week 1–6:** Practice explaining one technical concept to a non-technical audience each day  
**Week 7–12:** Record yourself answering interview questions. Watch it back. Fix filler words.  
**Week 13–20:** Write one technical paragraph daily (blog-style). Clear, concise, no jargon.  
**Week 21–30:** Give 5-minute technical presentations to yourself or peers (use Loom to record).  
**Week 31–42:** Conduct mock whiteboard interviews with peers or online (Pramp, interviewing.io).  

### Technical Explanation Templates

**"Explain X to a non-technical stakeholder" template:**
```
1. What problem does X solve? (1 sentence, no jargon)
2. How does it solve it? (1–2 sentences, analogy if possible)
3. What's the benefit to the business? (measurable if possible)
4. What's the risk of NOT having it?

Example — Explaining Kubernetes to a manager:
"Our applications run in containers, like isolated apartments. Kubernetes is the building manager —
it decides which apartment goes on which floor (server), restarts apartments that have problems,
and adds more floors automatically when the building is full. Without it, we'd have to manually
manage every server ourselves, which is error-prone and slow."
```

### Postmortem Writing Template

```markdown
## Incident Postmortem: [Title]

**Date:** [date]  
**Duration:** [start] to [end] ([X hours])  
**Severity:** SEV-[1/2/3]  
**Author(s):** [names]  
**Status:** [Open/Closed]

### Summary
[2–3 sentences. What happened, what was the impact, what resolved it.]

### Impact
- Users affected: [number or %]
- Revenue impact: [if applicable]
- SLO impact: [% burned from error budget]

### Timeline (all times UTC)
| Time | Event |
|------|-------|
| HH:MM | Alert fired for increased error rate |
| HH:MM | On-call engineer paged |
| HH:MM | Investigation began |
| HH:MM | Root cause identified |
| HH:MM | Mitigation applied |
| HH:MM | Service fully recovered |

### Root Cause
[Technical explanation of what failed and why. Be specific.]

### Contributing Factors
- [Factor 1]
- [Factor 2]

### What Went Well
- [Monitoring caught the issue quickly]
- [Team communicated effectively]

### What Could Be Improved
- [Detection time was too slow]
- [Runbook was outdated]

### Action Items
| Action | Owner | Due Date | Priority |
|--------|-------|----------|----------|
| Add latency alert with <5 min trigger | @engineer | [date] | P1 |
| Update runbook for DB failover | @engineer | [date] | P2 |
```

---

## 21. REAL-WORLD PROJECT PORTFOLIO

Five projects that demonstrate production-level skills:

---

### Project 1: Multi-Tier Production App on Kubernetes
**What it shows:** Docker, K8s, Helm, ArgoCD, Ingress, RBAC, HPA  
**Stack:** Python FastAPI + PostgreSQL + Redis + NGINX Ingress  
**Features:**
- Multi-stage Dockerfile (< 50MB final image)
- Helm chart with 3 environment values files
- ArgoCD ApplicationSet for dev/staging/prod
- HPA based on custom metrics
- RBAC: separate service accounts per tier
- Network policies: DB only reachable from API tier
- liveness + readiness + startup probes

**GitHub deliverable:** Working app, chart, ArgoCD config, architecture diagram in README

---

### Project 2: Complete CI/CD Platform
**What it shows:** GitHub Actions, Jenkins, GitOps, security scanning  
**Pipeline Flow:**
```
Code Push → Lint + Test → SAST (SonarQube) → Build → Trivy scan →
Push to ECR → Update GitOps repo → ArgoCD deploys → Argo Rollout (canary) →
Smoke test → Promote or rollback → Slack notification
```
**GitHub deliverable:** All pipeline files, shared library, documentation

---

### Project 3: Full Observability Stack
**What it shows:** Prometheus, Grafana, ELK, OpenTelemetry, SLO management  
**Components:**
- kube-prometheus-stack
- Custom Python exporter for business metrics
- Fluent Bit → Elasticsearch → Kibana
- OpenTelemetry collector + Jaeger
- 3 Grafana dashboards (cluster, app, business)
- SLO dashboard with error budget burn rate
- Alertmanager rules with Slack integration

**GitHub deliverable:** All Helm values, dashboards as JSON, alert rules, architecture doc

---

### Project 4: DevSecOps Pipeline
**What it shows:** Security-first engineering, DevSecOps maturity  
**Security layers:**
- Pre-commit: gitleaks + conventional commit
- CI: SonarQube + Snyk + checkov + Trivy + cosign image signing
- Kubernetes: Kyverno policies + Falco runtime + External Secrets Operator
- Vault: dynamic database credentials + PKI for internal mTLS
- Audit: all secret access logged and queryable

**GitHub deliverable:** All configs, policies, pipeline YAML, security runbook

---

### Project 5: Multi-Cloud Infrastructure with Terraform
**What it shows:** Multi-cloud, Terraform, HA, DR, cost optimization  
**Components:**
- AWS: VPC + EKS + RDS Multi-AZ + ALB + Route 53
- GCP: GKE + Cloud SQL (replica)
- Terraform modules for each component
- Remote state (S3 + DynamoDB)
- CI/CD for Terraform (Atlantis or GitHub Actions)
- DR: Route 53 failover to GCP on AWS outage
- Cost tracking: tags on all resources, OpenCost in K8s

**GitHub deliverable:** Complete Terraform codebase, architecture diagram, runbooks

---

## 22. GITHUB PORTFOLIO STRATEGY

### Profile Structure

```
github.com/yourname/
├── [Profile README]        ← Your billboard — make it count
├── infra-toolkit/          ← Project 1 (Bash + Python automation)
├── k8s-production-app/     ← Project 2 (K8s + GitOps)
├── cicd-platform/          ← Project 3 (CI/CD + security)
├── observability-stack/    ← Project 4 (Prometheus + ELK + SLOs)
├── multi-cloud-infra/      ← Project 5 (Terraform + multi-cloud)
├── devops-interview-prep/  ← Daily practice scripts + notes
└── til/                    ← "Today I Learned" — shows continuous learning
```

### Profile README Template
```markdown
## Hi, I'm [Name] 👋

DevOps/SRE Engineer specializing in **Kubernetes**, **multi-cloud infrastructure**, and **platform engineering**.

### 🔧 What I Build
- Production Kubernetes platforms (EKS, AKS, GKE)
- GitOps-driven CI/CD pipelines with security integrated
- Observability stacks: SLOs, alerting, distributed tracing
- Multi-cloud infrastructure with Terraform

### 📊 Stats
- [GitHub stats widget]

### 🚀 Featured Projects
| Project | Tech | What I Built |
|---------|------|-------------|
| [Multi-Cloud Infra](link) | Terraform, AWS, GCP | HA multi-cloud with automated DR |
| [K8s Production App](link) | K8s, Helm, ArgoCD | GitOps deployment with progressive delivery |
| [DevSecOps Pipeline](link) | GitHub Actions, Vault, Trivy | Secure CI/CD with shift-left security |

### 📜 Certifications
- [CKA](link) — Certified Kubernetes Administrator
- [AWS SAA](link) — Solutions Architect Associate

### 📫 Contact
[LinkedIn](link) | [Blog](link) | [Email](link)
```

### Every Repository Must Have:
- **README.md:** Architecture diagram, what it does, how to run it, design decisions
- **docs/:** Architecture docs, runbooks, troubleshooting guides
- **GitHub Actions:** CI pipeline running on the repo itself
- **Issues:** Show your planning process (open → closed)
- **Proper .gitignore:** No secrets, no binaries committed

---

## 23. RESUME & LINKEDIN OPTIMIZATION

### Resume Principles

**The ATS-First, Human-Second approach:**
1. Use standard section headers (Experience, Skills, Education, Certifications)
2. Include exact keywords from job descriptions
3. Every bullet point: action verb + technology + quantified result

### Resume Bullet Formula
```
[Action Verb] + [Technology/Tool] + [What you did] + [Result with numbers]

BAD: "Worked with Kubernetes and helped with deployments"
GOOD: "Migrated 12 microservices to Kubernetes (EKS), reducing deployment time from
      45 minutes to 8 minutes and achieving 99.95% uptime over 6 months"

BAD: "Set up monitoring with Prometheus and Grafana"
GOOD: "Built observability platform with Prometheus + Grafana covering 50+ microservices,
      implementing SLO tracking that reduced MTTR from 45 min to 12 min"
```

### Skills Section (optimized for ATS)
```
Cloud: AWS (EKS, EC2, RDS, VPC, IAM, S3, ALB, Route53), Azure (AKS, DevOps), GCP (GKE)
Containers: Docker, Kubernetes, Helm, ArgoCD, Argo Rollouts, Kyverno
IaC: Terraform, Ansible, Packer, CloudFormation
CI/CD: GitHub Actions, Jenkins, GitLab CI, Azure DevOps
Observability: Prometheus, Grafana, ELK Stack, Datadog, Jaeger, OpenTelemetry
Security: Vault, Trivy, SonarQube, OPA/Gatekeeper, Falco, AWS GuardDuty
Languages: Python, Bash, Go (basic), YAML, HCL
Databases: PostgreSQL, MySQL, Redis, DynamoDB
Networking: TCP/IP, DNS, TLS, NGINX, HAProxy, Istio, Linkerd
Methodologies: SRE, GitOps, DevSecOps, Agile, Incident Management
```

### LinkedIn Optimization Checklist

- [ ] Headline: "DevOps/SRE Engineer | Kubernetes · AWS · Terraform · CI/CD" (not just "Engineer")
- [ ] Banner: Custom banner with your tech stack (use Canva)
- [ ] About section: 3 paragraphs: who you are, what you build, what you're looking for
- [ ] All 5 portfolio projects listed under Projects section with links
- [ ] Skills section: 50 skills listed, top 3 endorsed by connections
- [ ] Certifications: all certs listed with credential IDs
- [ ] Featured section: link to your best GitHub project or a blog post
- [ ] Activity: 2–3 posts per week about what you're learning/building
- [ ] Open To Work: set to "Recruiters only" with your target roles

### LinkedIn Content Strategy (2–3 posts/week)
```
Post Type 1 — "Today I Learned" posts
  "I spent the morning debugging a Kubernetes pod that was stuck in Pending state.
   Here's what I found and what I learned about [scheduler behavior]..."
   → Shows continuous learning, problem-solving mindset

Post Type 2 — Project updates
  "I just added automated chaos engineering to my staging pipeline. Here's what it looks like..."
   → Shows practical work, drives profile views

Post Type 3 — Concepts explained simply
  "Most DevOps engineers get this wrong about Kubernetes networking [thread]..."
   → Shows expertise, gets shares and engagement
```

---

## 24. MOCK INTERVIEW FRAMEWORK

### Interview Types to Practice

| Type | Frequency | How to Practice |
|---|---|---|
| Technical screening (30 min) | 2x/week | Timed Q&A with flashcards |
| Live coding / scripting (45 min) | 2x/week | Solve on paper, then terminal |
| System design (60 min) | 1x/week | Whiteboard or excalidraw |
| Behavioral / STAR (45 min) | 1x/week | Record yourself, watch back |
| Take-home assignment (48 hrs) | 1x/month | Full project submission |

### The 45-Minute System Design Interview Format

```
Minute 0–5:   Clarify requirements (ask 3–5 good questions)
Minute 5–10:  Estimate scale (users, requests/sec, data volume, storage)
Minute 10–20: High-level design (boxes and arrows; get buy-in)
Minute 20–35: Deep dive (focus on hardest parts: scaling, storage, reliability)
Minute 35–45: Handle trade-offs, failure scenarios, evolution of design
```

**Questions to ask in system design:**
```
- What scale are we designing for? (10K users vs 10M users changes everything)
- What are the read/write patterns? (read-heavy → caching; write-heavy → queue)
- What's the consistency requirement? (eventual OK? or strong consistency?)
- What's the SLA? (99.9% vs 99.99% changes the DR design)
- Are there compliance requirements? (HIPAA, PCI-DSS changes architecture)
```

### Resources for Mock Interviews
- **Pramp.com** — Free peer mock interviews (DevOps and backend available)
- **interviewing.io** — Anonymous practice with real engineers from FAANG
- **Peer groups** — Find a study partner on Reddit (r/devops, r/kubernetes)
- **Self-recording** — Loom or OBS, answer questions to camera, watch yourself

---

## 25. INCIDENT SIMULATION & RCA PRACTICE

### Monthly Incident Simulations (run in your lab)

#### Simulation 1: The 3 AM Database Outage
**Setup:** Manually break your PostgreSQL. Set your Slack/phone alarm to trigger the scenario at an odd hour.  
**Scenario:** "Production alerts: HTTP 500 rate > 50%. All writes failing. Reads intermittent."  
**Practice:**
- Acknowledge the alert within 5 minutes
- Update your status page / Slack within 5 minutes
- Identify root cause within 20 minutes
- Resolve within 30 minutes
- Write postmortem within 24 hours

**Inject one of these breaks:**
```bash
# Option A: Full tables (disk full simulation)
dd if=/dev/zero of=/var/lib/postgresql/filler bs=1M count=10000

# Option B: Max connections
ALTER SYSTEM SET max_connections = 2;
SELECT pg_reload_conf();

# Option C: Corrupt a WAL file (advanced)
# Stop postgres, rename a WAL file, restart
```

#### Simulation 2: The Silent Kubernetes Failure
**Scenario:** "Users reporting intermittent errors. No alerts fired. SLO is at 98% (target 99.9%)."  
**Inject:**
- HPA misconfigured so it won't scale up
- One replica out of 3 has wrong config (ConfigMap typo)
- Network policy change that causes 33% of requests to timeout

**Practice finding it with only:** metrics, logs, traces — no one tells you what broke.

#### Simulation 3: The Security Incident
**Scenario:** "GuardDuty alert: unusual EC2 API calls from your Jenkins server. Cryptocurrency miner process found."  
**Practice:**
- Isolate the affected resource
- Preserve evidence (snapshots, logs)
- Identify the attack vector
- Remediate
- Write an incident report

### RCA Template (use for every simulation)

```
Root Cause Analysis

Incident: [Name]
Date: [Date]
Duration: [X hours Y minutes]
Impact: [SLO impact, users affected]

1. WHAT HAPPENED
   [Technical description of the failure mode]

2. WHY DID IT HAPPEN
   Layer 1 (immediate cause): The pod ran out of memory
   Layer 2 (proximate cause): No memory limits were set
   Layer 3 (root cause): No policy requiring memory limits existed
   Layer 4 (systemic cause): Security/policy review was skipped during fast deployment

3. DETECTION
   - How long from failure to detection? [X min]
   - What alerted us? [metric/user report/log]
   - Could detection be faster? [yes/no + how]

4. RESPONSE
   - Time to acknowledge: [X min]
   - Time to identify root cause: [X min]
   - Time to resolve: [X min]
   - Was the runbook helpful? [yes/no + gaps]

5. PREVENTION
   [Specific, measurable action items with owners and due dates]
```

---

## 26. PRODUCTION ARCHITECTURE DEEP DIVES

### Architecture Pattern 1: Zero-Downtime Deployment System

```
Load Balancer (ALB)
    │
    ├── Active Target Group (v1) ──── 80% traffic
    └── Canary Target Group (v2) ──── 20% traffic
              │
              ▼
        Argo Rollouts (analysis)
              │
        [Error rate < 1%? P99 < 200ms?]
              │
        YES: Promote to 100%
        NO:  Rollback to v1
```

**Key components:**
- ALB with weighted target groups
- Argo Rollouts with AnalysisTemplate checking Prometheus metrics
- Automated rollback trigger: if error rate > 1% in any 5-minute window during rollout
- Slack notification at each step (10%, 30%, 50%, 100% or rollback)
- Feature flags for instant kill switch without deployment

### Architecture Pattern 2: Multi-Region Active-Active

```
Region: us-east-1                    Region: eu-west-1
┌─────────────────────┐              ┌─────────────────────┐
│  EKS Cluster        │              │  EKS Cluster        │
│  ALB               │              │  ALB               │
│  RDS (Primary)     │◄────sync────►│  RDS (Primary)     │
│  ElastiCache        │              │  ElastiCache        │
└─────────────────────┘              └─────────────────────┘
           │                                    │
           └──────────── Route 53 ──────────────┘
                    Latency-based routing
                    Health check failover
```

**Key decisions:**
- Aurora Global for < 1 second replication lag between regions
- DynamoDB Global Tables for session data (native multi-region)
- S3 Cross-Region Replication for static assets
- Route 53 latency routing with health checks (failover in < 60 seconds)
- Identical Terraform modules deployed to each region via GitOps

### Architecture Pattern 3: Platform Engineering Stack

```
Developer Experience Layer
    └── Backstage (service catalog, golden paths, tech docs)

Self-Service Layer
    ├── ArgoCD (application deployment)
    ├── Crossplane (infrastructure provisioning)
    └── Vault (secrets management)

Golden Path Templates
    ├── Microservice scaffold (Python/Go + Dockerfile + Helm + CI)
    ├── Data pipeline scaffold (Kafka consumer + processor + K8s)
    └── Scheduled job scaffold (CronJob + monitoring + alerting)

Observability Layer
    ├── Prometheus + Grafana (metrics)
    ├── Fluent Bit + Elasticsearch (logs)
    └── OpenTelemetry + Jaeger (traces)

Security Layer
    ├── Kyverno (policy enforcement)
    ├── Falco (runtime security)
    └── External Secrets Operator (secret sync)
```

---

## 27. CERTIFICATIONS ROADMAP

### Recommended Certification Path

#### Priority 1 — Get these first
| Cert | Issuer | Difficulty | Study Time | Value |
|---|---|---|---|---|
| CKA (Certified Kubernetes Administrator) | CNCF | Medium | 6–8 weeks | 🔴 Critical |
| AWS SAA (Solutions Architect Associate) | Amazon | Medium | 6–8 weeks | 🔴 Critical |
| Terraform Associate | HashiCorp | Low-Medium | 3–4 weeks | 🟠 High |

#### Priority 2 — After first job
| Cert | Issuer | Difficulty | Study Time | Value |
|---|---|---|---|---|
| CKAD (Certified Kubernetes Application Developer) | CNCF | Medium | 4–6 weeks | 🟠 High |
| CKS (Certified Kubernetes Security Specialist) | CNCF | Hard | 8–10 weeks | 🟠 High |
| AWS DevOps Professional | Amazon | Hard | 8–10 weeks | 🟠 High |

#### Priority 3 — Senior / specialist track
| Cert | Issuer | Difficulty | Study Time | Value |
|---|---|---|---|---|
| AWS SAP (Solutions Architect Professional) | Amazon | Very Hard | 12+ weeks | 🟡 Medium |
| Azure DevOps Expert (AZ-400) | Microsoft | Hard | 8–10 weeks | 🟡 Medium |
| Google Professional Cloud DevOps | Google | Hard | 8–10 weeks | 🟡 Medium |
| Datadog Fundamentals | Datadog | Low | 1–2 weeks | 🟡 Medium |

### CKA Preparation Strategy

The CKA is a 2-hour hands-on exam. Theory doesn't help — only practice.

**8-Week CKA Plan:**
```
Week 1-2: Core K8s (Pods, Deployments, Services, Ingress, ConfigMaps)
Week 3: Storage (PV, PVC, StorageClass)
Week 4: Security (RBAC, Security Contexts, Network Policies)
Week 5: Cluster administration (upgrades, etcd backup, node troubleshooting)
Week 6: Troubleshooting (systematic approach to all failure types)
Week 7: Speed practice — each task in < 5 min
Week 8: Full mock exams from killer.sh (comes with CKA purchase)
```

**Essential CKA Tips:**
- Speed is everything. Set up aliases: `alias k=kubectl`; `export do='--dry-run=client -o yaml'`
- Use `kubectl explain` in the exam (no internet, but docs available)
- Bookmark: kubernetes.io/docs (you CAN use this in exam)
- killer.sh simulator is harder than real exam — if you pass killer.sh, you pass CKA

---

## 28. ADVANCED TROUBLESHOOTING ROADMAP

### The Systematic Troubleshooting Methodology

Never troubleshoot randomly. Always follow this order:

```
1. OBSERVE — What exactly is the symptom? (error message, metric, user report)
2. SCOPE — When did it start? What changed? Who is affected?
3. HYPOTHESIZE — What are the top 3 possible causes?
4. TEST — Eliminate causes one by one (don't fix everything at once)
5. FIND ROOT CAUSE — Not just symptoms; find WHY it happened
6. FIX — Apply the minimal change to resolve
7. VERIFY — Confirm the fix worked; watch for 10 minutes
8. DOCUMENT — Update runbook, create ticket for permanent fix
```

### Advanced Troubleshooting Scenarios

#### Kubernetes Advanced Scenarios

**Scenario: API Server is slow (> 2 second response times)**
```
1. Check etcd health: etcdctl endpoint health --cluster
2. Check etcd latency: etcdctl endpoint status (watch "DB SIZE")
3. If DB size > 2GB: defrag etcd
4. Check API server audit logs for expensive queries
5. Check for excessive watch connections (kubectl get --watch by scripts)
6. Check admission webhook latency (can add 100ms+ per call)
7. Check controller-manager for stuck reconciliation loops
```

**Scenario: Node is NotReady but appears healthy**
```
1. kubectl describe node → check Conditions section
2. SSH to node: systemctl status kubelet
3. journalctl -u kubelet -f (look for connection errors to API server)
4. Check node network: can it reach API server IP?
5. Check certificate expiry: kubeadm certs check-expiration
6. Check disk pressure: df -h (kubelet has eviction thresholds)
7. Check memory pressure: free -h, cat /proc/meminfo
```

**Scenario: Pods randomly evicted during business hours**
```
1. kubectl get events -A | grep Evicted
2. kubectl describe pod [evicted pod] → check "Reason" field
3. Node pressure eviction: memory/disk/PID limit reached?
4. Check QoS class: Guaranteed pods evicted last; BestEffort first
5. Solution: set resource requests (Guaranteed QoS) on critical pods
6. Check if PodDisruptionBudget is configured
```

### Linux Advanced Troubleshooting

**Memory leak hunting:**
```bash
# Track memory over time for a PID
while true; do
  ps -p $PID -o pid,rss,vsz --no-headers
  sleep 5
done

# Heap analysis (Python)
pip install memory_profiler
python -m memory_profiler your_script.py

# strace system calls (watch for mmap/brk)
strace -p $PID -e trace=memory
```

**Intermittent CPU spike (not constant):**
```bash
# Catch it in action
sar -u 1 60            # 60 seconds of 1-second CPU samples
perf top -p $PID       # Real-time function profiling
perf record -g -p $PID sleep 30  # Record 30 seconds
perf report            # Analyze flame graph
```

**Network packet drops (1% loss causing application issues):**
```bash
# Check interface stats
ethtool -S eth0 | grep -i drop
ip -s link show eth0
cat /proc/net/dev

# Check netfilter (iptables drops)
iptables -nvL | grep -v "0     0"

# Check socket buffers full
ss -s
netstat -su  # UDP statistics

# Check for SYN flood (SYN_RECV connections)
ss -n | awk '{print $1}' | sort | uniq -c | sort -rn
```

---

## 29. MASTERY CHECKLISTS BY DOMAIN

### Linux Mastery Checklist
- [ ] Explain the boot process from power button to login prompt
- [ ] Configure and troubleshoot systemd services
- [ ] Use strace, ltrace, perf to diagnose application issues
- [ ] Diagnose and resolve network issues at L2, L3, L4
- [ ] Configure iptables/nftables rules from scratch
- [ ] Explain inode exhaustion and how it differs from disk full
- [ ] Set up LVM: create, extend, snapshot volumes
- [ ] Configure SSH tunneling, ProxyJump, port forwarding
- [ ] Parse and analyze logs with awk, sed, grep pipelines
- [ ] Tune kernel parameters (sysctl) for performance/security

### Kubernetes Mastery Checklist
- [ ] Deploy and manage a production Kubernetes cluster
- [ ] Configure RBAC for a multi-team environment
- [ ] Implement network policies for zero-trust pod networking
- [ ] Set up HPA + VPA + Cluster Autoscaler
- [ ] Implement Helm chart with sub-charts and hooks
- [ ] Configure ArgoCD with multi-cluster, multi-environment
- [ ] Implement progressive delivery with Argo Rollouts
- [ ] Diagnose any K8s issue systematically (< 10 min to root cause)
- [ ] Back up and restore etcd
- [ ] Explain Kubernetes networking (CNI, kube-proxy, CoreDNS, kube-dns)
- [ ] Build a custom controller / operator
- [ ] Implement Pod Security Standards + admission controllers

### Terraform Mastery Checklist
- [ ] Write reusable modules with proper inputs/outputs
- [ ] Manage remote state with locking
- [ ] Handle state migration (import, mv, rm)
- [ ] Implement workspace strategy for multi-environment
- [ ] Detect and handle drift
- [ ] Test Terraform with terratest or checkov
- [ ] Implement Atlantis for team-based PR workflow
- [ ] Explain when NOT to use Terraform (Day 2 config → Ansible)

### CI/CD Mastery Checklist
- [ ] Design CI/CD from blank whiteboard for any app
- [ ] Implement security gates (SAST, DAST, container scan) that don't slow teams
- [ ] Build reusable pipeline templates/libraries
- [ ] Implement blue-green, canary, and shadow deployments
- [ ] Configure OIDC federation for cloud provider auth (no static creds)
- [ ] Implement branch-based environment promotion
- [ ] Measure DORA metrics for a pipeline

### SRE Mastery Checklist
- [ ] Define meaningful SLIs for any service (not just uptime)
- [ ] Set realistic SLO targets with error budget policy
- [ ] Implement multi-window burn rate alerts
- [ ] Write a complete, blameless postmortem
- [ ] Run a chaos engineering experiment end-to-end
- [ ] Design an on-call rotation with fair escalation
- [ ] Quantify and reduce toil in your own workflow
- [ ] Capacity plan for 3x traffic growth

---

## 30. WHAT COMPANIES ACTUALLY TEST IN INTERVIEWS

### What Top Companies (FAANG/MAANG, Unicorns, Large Enterprises) Actually Ask

**Google/Meta SRE:**
- System design (45–60 min): design a large-scale distributed system
- Linux fundamentals (deep: kernel, namespaces, scheduling)
- SRE concepts: SLIs, SLOs, error budgets, postmortems
- Coding: Python/Go problem solving (not LeetCode hard, but practical)
- Incident management: how would you handle X scenario

**Mid-size tech companies:**
- Live Kubernetes troubleshooting (they break it, you fix it)
- Terraform: write a module on screen
- CI/CD design: whiteboard a pipeline for their use case
- Bash scripting live: write a solution to a problem in 15 min
- AWS: VPC design, IAM policy writing

**Startups:**
- "Walk me through your most complex project" → deep technical dive
- Live troubleshooting of a real or simulated problem
- How do you think about reliability / prioritization?
- Culture fit (can you work autonomously, handle ambiguity)

**Enterprise (banks, telcos, consulting):**
- Process and methodology knowledge (ITIL, change management)
- Compliance awareness (SOX, PCI-DSS, HIPAA implications)
- Ansible/configuration management depth
- Documentation and communication skills
- Multi-cloud experience (often hybrid cloud focus)

### What They're Actually Evaluating

Beyond technical answers, interviewers evaluate:

1. **Problem-solving process** — Do you ask clarifying questions or dive in randomly?
2. **Communication** — Can you explain your thinking clearly while working?
3. **Intellectual honesty** — Do you say "I don't know" and how you'd find out, or do you bluff?
4. **Production mindset** — Do you think about failure modes, not just happy paths?
5. **Ownership** — Do you say "we fixed it" or "I diagnosed it, escalated it, and followed up"?

---

## 31. HIGH-SALARY SKILL MATRIX

### Skills That Drive Highest Salary Growth

| Skill Combination | Salary Multiplier | Why |
|---|---|---|
| Kubernetes + SRE mindset | 1.4x | On-call reliability is highly valued |
| Terraform + multi-cloud | 1.3x | Infrastructure ownership is strategic |
| DevSecOps (Vault + Trivy + SAST) | 1.35x | Security engineers are scarce |
| Platform Engineering + Backstage | 1.5x | Multiplies entire engineering org |
| Kubernetes Operators (Go) | 1.6x | Very few engineers can build these |
| FinOps + Cloud Cost Engineering | 1.2x | Direct impact on bottom line |
| Chaos Engineering + Game Days | 1.3x | Reliability at scale is hard |

### Skills That Are Overrated (Diminishing Returns After Basics)
- Learning 5+ monitoring tools vs mastering 1–2
- Certifications without hands-on experience
- Knowing 3+ clouds at basic level vs 1–2 at expert level
- Memorizing Kubernetes YAML without understanding the WHY

### The $150K+ Engineering Profile
The engineers earning the highest salaries consistently have:
1. Deep Kubernetes knowledge (internals, operators, production debugging)
2. Cloud expertise (1 cloud expert > 3 clouds novice)
3. Strong scripting (Python + Bash for real automation, not tutorials)
4. SRE mindset (SLOs, postmortems, on-call ownership)
5. Communication skills (can lead incidents, present architectures, mentor)
6. Production experience (have personally owned and broken things in production)
7. Specialty: one area of exceptional depth (security, platform eng, chaos, FinOps)

---

## 32. 30-60-90 DAY PLAN FOR NEW ROLES

### First 30 Days: Listen, Learn, Observe

**Goals:** Understand the system, don't change anything
```
Week 1:
- Set up all access: AWS console, Kubernetes clusters, CI/CD tools, monitoring
- Read all architecture documentation (even if outdated)
- Join all Slack channels, attend all standups and ceremonies
- Review the last 5 postmortems — they tell you where the pain is

Week 2:
- Shadow an on-call engineer for a week
- Review existing CI/CD pipelines (understand them, don't improve yet)
- Understand deployment process (how does code get to production?)
- Map all services and their dependencies

Week 3–4:
- Complete your first small task (bug fix, doc update, minor improvement)
- Ask "why" for every decision that seems strange (there's usually a reason)
- Identify the top 3 pain points the team has
- Present your observations to your manager (shows initiative and listening)
```

### Days 31–60: Contribute and Establish Trust

**Goals:** Deliver value, build relationships
```
- Take ownership of one small but meaningful improvement
- Handle your first on-call rotation independently
- Write your first runbook for a process that lacks one
- Contribute to a postmortem
- Propose (don't implement yet) a solution to one pain point
- Build relationships: coffee chats with 3 engineers from other teams
```

### Days 61–90: Lead and Drive Impact

**Goals:** Lead an initiative, show senior-level thinking
```
- Implement the improvement you proposed (with team buy-in)
- Measure and document the impact of your change
- Lead a tech talk or knowledge sharing session
- Start a reliability improvement project (SLO definition, chaos test, etc.)
- Provide your manager a self-assessment: what you've delivered, what you're targeting next
```

---

## APPENDIX A: TECHNOLOGY REFERENCE CARDS

### AWS Service Quick Reference
| Service | Use Case | Key Concepts |
|---|---|---|
| EC2 | Virtual machines | AMI, instance types, placement groups, spot |
| EKS | Managed Kubernetes | Node groups, Fargate, add-ons, IRSA |
| RDS | Managed databases | Multi-AZ, read replicas, parameter groups |
| S3 | Object storage | Versioning, lifecycle, replication, presigned URLs |
| ALB | HTTP load balancing | Target groups, rules, health checks |
| NLB | TCP/UDP load balancing | Static IPs, PrivateLink, ultra-low latency |
| Route 53 | DNS + routing | Hosted zones, health checks, routing policies |
| VPC | Network isolation | Subnets, route tables, IGW, NAT, peering |
| IAM | Identity & access | Roles, policies, trust relationships, STS |
| CloudWatch | Monitoring | Metrics, logs, alarms, dashboards, Insights |
| ECR | Container registry | Image scanning, lifecycle policies, cross-account |
| ECS | Container orchestration | Tasks, services, Fargate, task definitions |
| Lambda | Serverless | Triggers, layers, VPC, cold starts, concurrency |
| Secrets Manager | Secrets | Rotation, cross-account, versioning |
| ACM | TLS certificates | Auto-renewal, ALB integration |

### Kubernetes Object Quick Reference
| Object | Purpose | Key Fields |
|---|---|---|
| Pod | Runs containers | containers, volumes, nodeSelector, tolerations |
| Deployment | Stateless apps | replicas, strategy, selector, template |
| StatefulSet | Stateful apps | serviceName, volumeClaimTemplates, podManagementPolicy |
| DaemonSet | Per-node agents | selector, template, updateStrategy |
| Job | One-time task | completions, parallelism, backoffLimit |
| CronJob | Scheduled tasks | schedule, jobTemplate, concurrencyPolicy |
| Service | Network access | type, selector, ports, sessionAffinity |
| Ingress | HTTP routing | rules, tls, ingressClassName |
| ConfigMap | Configuration | data, binaryData |
| Secret | Sensitive config | type, data (base64), stringData |
| PV | Storage resource | capacity, accessModes, storageClassName |
| PVC | Storage request | resources, storageClassName, volumeName |
| HPA | Horizontal scaling | scaleTargetRef, metrics, minReplicas, maxReplicas |
| NetworkPolicy | Traffic rules | podSelector, ingress, egress |
| RBAC | Access control | rules (verbs, resources, apiGroups) |

---

## APPENDIX B: TOOLS INSTALLATION QUICK REFERENCE

```bash
# Kubernetes tools
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
brew install kubectx helm k9s stern

# Cloud CLIs
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
brew install azure-cli google-cloud-sdk

# Infrastructure
brew install terraform tfenv tflint
pip install ansible checkov

# Container tools
brew install trivy cosign syft grype

# Local Kubernetes
brew install minikube kind
kind create cluster --config kind-config.yaml

# Observability
brew install promtool
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# Security
brew install vault
brew install gitleaks trufflehog
```

---

## APPENDIX C: RECOMMENDED LEARNING RESOURCES

### Free Resources (Quality-Filtered)
- **Linux:** Linux Journey (linuxjourney.com), The Linux Command Line (book, free PDF)
- **Kubernetes:** kubernetes.io/docs (official), KodeKloud free courses, Killer.sh
- **Docker:** docs.docker.com, Play with Docker (labs.play-with-docker.com)
- **Terraform:** HashiCorp Learn (developer.hashicorp.com/terraform/tutorials)
- **AWS:** AWS Skill Builder (free tier), Adrian Cantrill's YouTube
- **Networking:** Julia Evans's networking zines (jvns.ca)
- **SRE:** Google SRE Book (sre.google/sre-book/) — free online
- **DevSecOps:** OWASP DevSecOps Guideline (free)

### Paid Resources (Worth the Investment)
- **CKA/CKAD:** KodeKloud ($15/month) — best K8s practice environment
- **AWS:** Adrian Cantrill's SAA course (~$40, lifetime) — best on market
- **System Design:** "Designing Data-Intensive Applications" by Martin Kleppmann
- **Terraform:** HashiCorp's official course + Udemy by Anton Babenko
- **SRE:** "The Site Reliability Workbook" (O'Reilly)

### YouTube Channels
- TechWorld with Nana — Kubernetes, CI/CD, Docker
- DevOps Directive — Practical DevOps tutorials
- Fireship — Quick concept overviews
- That DevOps Guy — Real-world scenarios
- Kubesimplify — Kubernetes deep dives

### Podcasts (listen during commute)
- Kubernetes Podcast (Google)
- The Ship It Podcast
- SRE Weekly (newsletter + podcast)
- The DevOps Podcast (Arrested DevOps)

---

*This roadmap is a living document. Update your copy as technologies evolve. The fundamentals (Linux, networking, scripting, Kubernetes, cloud, IaC) will remain relevant for years. The tooling (which CI/CD tool, which cloud, which monitoring stack) will evolve — your ability to learn new tools quickly is the real skill.*

---
**Version:** 1.0 | **Last Updated:** 2025 | **Covers skills through:** CKA, AWS SAA, Terraform Associate equivalents
