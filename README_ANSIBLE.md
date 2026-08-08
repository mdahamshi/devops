# Ansible Homelab

This project demonstrates the concepts learned from the **Dive Into Ansible** course on Udemy. It uses Ansible to automate the configuration and application deployment of a small homelab environment running on Proxmox VMs.

## What it does

- **Installs Docker** on fresh Proxmox VMs (adds the official Docker repo, installs `docker-ce`, and starts the service)
- **Creates a deployer user** with passwordless sudo and SSH key access for CI/CD automation
- **Hardens SSH** (disables root login, disables password auth, configurable SSH port)
- **Deploys application containers** via a separate playbook, designed to be triggered by Jenkins or other CI pipelines

## Inventory

Three Ubuntu VMs hosted on Proxmox:

| Host    | IP              |
|---------|-----------------|
| vm-cp   | 192.168.121.11  |
| vm-k3s-1 | 192.168.121.19 |
| vm-k3s-2 | 192.168.121.212 |

## Structure

```
├── ansible.cfg                    # Ansible configuration
├── site.yml                       # Main playbook to configure VMs
├── deploy.yml                     # Application deployment playbook
├── requirements.yml               # Ansible collection dependencies
├── inventories/homelab/
│   ├── hosts.yml                  # Inventory definition
│   └── group_vars/
│       ├── all.yml                # Shared variables
│       └── vault.yml              # Encrypted secrets (encrypt before commit)
└── roles/
    ├── docker/                    # Docker installation
    ├── users/                     # Deploy user setup
    └── ssh_hardening/             # SSH security hardening
```

## Getting started

### Prerequisites

- Ansible (tested with 2.15+)
- The required collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

### Configure secrets

```bash
ansible-vault encrypt inventories/homelab/group_vars/vault.yml
```

### Configure VMs

```bash
ansible-playbook site.yml
```

### Deploy top-members application

The Docker image is built by Jenkins from the [top-members](https://github.com/mdahamshi/top-members) repo. This playbook clones/pulls the `k8s-migration` branch onto the k3s control plane (`vm-cp`), injects the build tag into `kustomization.yaml`, and applies it:

```bash
ansible-playbook deploy.yml -e "image_tag=${BUILD_NUMBER}"
```

The repo is synced to `/opt/top-members` on `vm-cp`.

REPO_LINK=https://github.com/mdahamshi/ansible-homelab