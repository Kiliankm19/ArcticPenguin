# 🧱 Ansible - ArcticPenguin

This Ansible repository automates the deployment and hardening of a Linux infrastructure and multiple services (Easy-RSA PKI, CA distribution, monitoring, exporters, Cloudflare Tunnel, Nextcloud, applications, Wazuh configuration, and web stack).

## Content

|                                                        |                                                 |
| ------------------------------------------------------ | ----------------------------------------------- |
| Common baseline (users, SSH, netplan, UFW, packages)   | PKI (Easy-RSA, CA, certificate distribution)   |
| Monitoring (Prometheus, Grafana, Alertmanager)         | Exporters (node_exporter, process_exporter)    |
| Cloudflare Tunnel                                       | Nextcloud (configuration, LDAPS)               |
| Wazuh Manager (configuration)                           | Wazuh Agents (configuration)                   |
| Fail2ban (jails, filters, actions)                     | Web stack                                      |

## Prerequisites

- Ansible + SSH access to target hosts.
- Collections: `community.docker` and `community.general` (see `collections/requirements.yml`).
- Secrets managed via Ansible Vault (`group_vars/all/vault.yml`, `host_vars/*/vault.yml`).

## Inventory & Variables

- Inventory: `inventory.yml` (groups `linux_servers` / `linux_desktops`).
- Global variables: `group_vars/all/*.yml`.
- Host-specific variables: `host_vars/<host>.yml`.

## Playbooks

- `playbooks/common.yml` : common baseline (host/users/SSH hardening/netplan/UFW/packages/node_exporter/process_exporter).
- `playbooks/pki.yml` : deploys PKI (Easy-RSA).
- `playbooks/certificates.yml` : generates LDAPS and internal certificates and retrieves artifacts into `.certificates/`.
- `playbooks/distributeca.yml` : installs `ca.crt` into the system trust store.
- `playbooks/nextcloud.yml` : deploys Nextcloud configuration on `nxc01`.
- `playbooks/monitoring.yml` : monitoring stack on `mon01`.
- `playbooks/exporters.yml` : exporters deployment (excluding `mon01` and `arc01`).
- `playbooks/wazuh_server.yml` : deploys Wazuh server configuration on `waz01`.
- `playbooks/wazuh-agents.yml` : deploys Wazuh agent configuration.
- `playbooks/cloudflaretunnel.yml` : Cloudflare Tunnel on `web01`.
- `playbooks/webapp.yml` : deploys the web application on `web01`.
- `playbooks/fail2ban.yml` : deploys Fail2ban on `web01`.

## Role Documentation

Each role has its own README.md file.

Examples:
- Webapp: [roles/webapp/README.md](roles/webapp/README.md)
- Monitoring: [roles/monitoring/README.md](roles/monitoring/README.md)
- Fail2ban: [roles/fail2ban/README.md](roles/fail2ban/README.md)

## Commands

Install collections:
```bash
ansible-galaxy collection install -r collections/requirements.yml
## Commandes

Installer les collections :
```bash
ansible-galaxy collection install -r collections/requirements.yml
```

Dry-run (check + diff) :

```bash
ansible-playbook -i inventory.yml playbooks/common.yml -KCD
```

Run common baseline :

```bash
ansible-playbook -i inventory.yml playbooks/common.yml -K
```
