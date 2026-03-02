## Homelab Ansible: Service Configuration

This directory contains the **Ansible project** for configuring services on top of the Proxmox VMs created by Terraform.

### What it configures

- Base OS hardening and tooling
- k3s cluster:
  - `k3s-control-plane` role for the master
  - `k3s-worker` role for workers
- GitLab (self-hosted)
- Harbor registry
- Jenkins CI/CD
- Monitoring stack: VictoriaMetrics + Grafana + Loki
- Traefik as ingress / edge

### Structure

- `site.yml` — main playbook orchestrating all roles
- `inventories/prod/hosts.ini` — example inventory for the production-like environment
- `roles/`:
  - `common` — base packages, timezone, UFW
  - `k3s-control-plane` — installs and configures k3s server
  - `k3s-worker` — joins worker nodes to the cluster
  - `gitlab` — installs GitLab EE and configures external URL
  - `harbor` — installs Harbor via Docker
  - `jenkins` — installs Jenkins and Java runtime
  - `monitoring` — deploys VictoriaMetrics + Grafana + Loki via Docker Compose
  - `traefik` — deploys Traefik via Docker Compose

### Prerequisites

- Ansible `>= 2.14`
- Python 3 on target hosts
- SSH access to VMs provisioned by Terraform
- Optionally, Ansible collections:
  - `community.general`
  - `community.docker`

You can install them via:

```bash
ansible-galaxy collection install community.general community.docker
```

### Inventory

The example inventory is located at `inventories/prod/hosts.ini`.  
Update hostnames/IPs and SSH user/key according to the output from Terraform.

### Usage

```bash
cd ansible

export ANSIBLE_INVENTORY=inventories/prod/hosts.ini

ansible-playbook site.yml
```

You can also run roles selectively, for example only the k3s cluster:

```bash
ansible-playbook site.yml --tags k3s
```

