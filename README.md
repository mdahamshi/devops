# Mohammad Dahamshi — DevOps Engineer

> Self-driven DevOps engineer turning a homelab into a production-grade learning environment. Documenting the full journey — from Docker fundamentals to Kubernetes, CI/CD, Infrastructure as Code, and cloud — one hands-on project at a time.

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)]() [![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)]() [![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)]() [![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)]() [![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)]() [![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)]() [![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)]() [![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)]() [![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)]() [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)]()

---

## About Me

DevOps and Platform Engineer with 7+ years of experience in Linux systems, infrastructure automation, and CI/CD pipelines across embedded and cloud-native environments. CKA-certified with production experience building Kubernetes clusters, containerized workloads, and end-to-end deployment pipelines — backed by a CCNA foundation and a systems-level instinct that goes all the way down to the metal. My path into DevOps wasn't a pivot: at Plaqless I was hired as an Embedded Engineer and became the person who held the entire engineering organization together — Git infrastructure, build automation, Slack integrations, servers, backups, internal tooling, all of it. That's still how I work. Today the stack is Kubernetes, Terraform, Jenkins, and Ansible, with AI-assisted workflows (Claude, OpenCode) to move faster without cutting corners.

---

## 🎯 Goals

- **Certifications**
  - **CKA — Certified Kubernetes Administrator**
  - **AWS Cloud Practitioner (CLF-C02)**
- **Target roles**
  - DevOps Engineer (primary)
  - Platform / Kubernetes Engineer (remote global)
  - Cloud Engineer (after AWS CCP)

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Containers** | Docker, Docker Compose, Kubernetes (k3s), Helm |
| **CI/CD** | Jenkins (Declarative Pipelines), GitHub Actions, Gitea webhooks |
| **IaC** | Terraform, Ansible, Ansible Vault, Kustomize |
| **Cloud** | AWS (EC2, VPC, IAM, S3, RDS, Lambda, Terraform Cloud), GHCR |
| **Monitoring** | Prometheus, Grafana, Alertmanager |
| **OS / Infra** | Linux (deep), Proxmox VE, Coolify, KVM/libvirt, Vagrant |
| **Networking** | CCNA, DNS, VPC, Ingress, Network Policies, Cloudflare Tunnel |
| **Languages** | Bash, Python, HCL, YAML, JavaScript |

---

## 📦 Projects

### [homelab](https://homelab.dahamshi.xyz/)
**Self-hosted infrastructure run end-to-end**

A production-grade homelab: Proxmox VE virtualizing everything from CI/CD to home automation, backed by ZFS snapshots replicated to a Proxmox Backup Server, Docker workloads deployed through Coolify, Traefik reverse proxying per host, and Cloudflare Tunnels keeping zero ports open to the internet — plus a separate k3s cluster for Kubernetes practice and pipeline experiments.

- Every config is sanitized and pulled straight from the running system, nothing hand-written for show
- Per-host Traefik (v3.6) with the Docker provider; Let's Encrypt for public certs, private CA for internal hosts
- Layered backups: sanoid snapshots + ZFS replication, plus nightly `vzdump` of every VM/CT into the PBS datastore
- Source of truth: [README](https://github.com/mdahamshi/homelab) and [docs/architecture.md](https://github.com/mdahamshi/homelab/blob/main/docs/architecture.md)

### [jenkins-k3s-pipeline](https://github.com/mdahamshi/jenkins-k3s-pipeline)
**End-to-end CI/CD pipeline on k3s** — Node.js app

A full pipeline that builds, tests, pushes, and deploys a Node.js app to Kubernetes on every git push.

```
git push → Gitea (webhook) → Jenkins → Docker Build → GHCR → k3s (Kubernetes)
```

- Gitea webhook triggers Jenkins over the local network
- Custom Jenkins image with `kubectl` baked in
- Base64-encoded kubeconfig managed as a Jenkins credential, never written to disk
- Build → Test → Push (GHCR) → Deploy stages

### [learn-jenkins-app](https://github.com/mdahamshi/learn-jenkins-app)
**Multi-stage React pipeline with staging/prod promotion**

A production-style pipeline for a React app with parallel test branches, environment promotion, and Kustomize overlays.

- Jenkins Declarative Pipeline with **Jest (unit) + Playwright (E2E)** parallel stages
- Docker build → push to GHCR → deploy staging → E2E validation → promote to prod
- **Kustomize** overlays keep `staging`/`prod` configs DRY (image tag patched dynamically)
- Based on Valentin Despa's Jenkins course, extended with k3s deployment

### [ansible-homelab](https://github.com/mdahamshi/ansible-homelab)
**Configuration management for Proxmox VMs**

Ansible automation that turns fresh Ubuntu VMs into production-ready hosts.

- Installs Docker, creates a passwordless deployer user, hardens SSH
- Roles: `docker`, `users`, `ssh_hardening`
- **Ansible Vault** for encrypted secrets
- Separate `deploy.yml` playbook that deploys the top-members app to k3s — designed to be triggered by Jenkins with `-e "image_tag=${BUILD_NUMBER}"`

### [terraform-project-1](https://github.com/mdahamshi/terraform-project-1)
**AWS IAM users & roles** — YAML-driven user definitions, `for_each`, `yamldecode()`, and assume-role policies.

### [terraform-project-3](https://github.com/mdahamshi/terraform-project-3)
**Import & Lambda function URL** — Resource imports, state management, `plan -generate-config-out`, public AWS Lambda with function URL.

### [terraform-project-4](https://github.com/mdahamshi/terraform-project-4)
**Reusable RDS module** — Modular Amazon RDS deployment with input validation, postconditions, and VPC isolation.

### [terraform-project-5](https://github.com/mdahamshi/terraform-project-5)
**OIDC for AWS from Terraform Cloud** — Web-identity federation so Terraform Cloud authenticates without long-lived keys.

### [terraform-example-terraform-cloud](https://github.com/mdahamshi/terraform-example-terraform-cloud)
**Terraform Cloud remote backend** — VCS-driven workspace, private module registry, `moved` blocks for state refactoring.

### [cka-mock-exam](https://github.com/mdahamshi/cka-mock-exam)
**Self-hosted CKA exam simulator**

Three full 17-question mock exams modeled after killer.sh, running on a Vagrant-based kubeadm cluster.

- Covers all five CKA domains with realistic weights (Cluster Architecture, Networking, Storage, Workloads, Troubleshooting)
- Exam 3 targets the **Kubernetes 1.35 post-Feb 2025 curriculum** (Helm, Gateway API, PDB, PriorityClasses)
- Setup scripts, answer keys, and exam aliases (`k`, `$do`, `$now`) for speed practice

### [top-members](https://github.com/mdahamshi/top-members)
**Production full-stack app + Kubernetes migration**

A self-hosted member management platform (React, Node.js, PostgreSQL) running in production — currently being migrated from Docker Compose/Coolify to a k3s platform.

- Live demos on [Docker Compose](https://link.sarawebs.com/top-members) and [k3s](https://top-members-k3s.sarawebs.com/)
- **k8s-migration branch**: Jenkins CI/CD, GHCR image automation, Traefik ingress, persistent storage
- **ansible branch**: replaces direct `kubectl` with reusable Ansible playbooks
- Roadmap: Helm, Prometheus/Grafana, GitHub Actions, ArgoCD/GitOps

---

## 🗺️ Where I'm Headed

My [roadmap](./roadmap.md) breaks the journey into four phases:

1. **CKA** — Kubernetes certification
2. **CI/CD + IaC** — Jenkins pipelines, Ansible, Terraform (remote state, modules)
3. **Cloud + Observability** — AWS CCP exam, GitHub Actions, Prometheus/Grafana alerts
4. **Job push** — Python for DevOps, GitOps (ArgoCD), full application sprint

Each phase ships a portfolio project — proof of work, not just notes.

---

## 📚 Learning Path

| Course | Focus |
|---|---|
| CKA with Practice Tests (Mumshad) | Kubernetes |
| Jenkins: Jobs, Pipelines, CI/CD (Valentin Despa) | CI/CD |
| Dive Into Ansible (James Spurin) | Configuration Management |
| Terraform Complete Guide (Lauro Müller) | IaC |
| AWS CCP 2026 (Chetan Agrawal) | Cloud |
| AWS Mock Exams (Jon Bonso) | Cloud |

---

## 📬 Connect

- **GitHub:** [mdahamshi](https://github.com/mdahamshi)
- **Techlino:** [techlino.net](https://techlino.net?utm_source=devops_github&utm_medium=github&utm_campaign=github_repo)

---

*Built one homelab project at a time — the homelab is the production experience.*
