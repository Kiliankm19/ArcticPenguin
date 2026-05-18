# 🐧 arcticpenguin

Final training project showcasing the design and deployment of a complete, automated and secure infrastructure, combining provisioning, monitoring and security-oriented CI/CD tooling.

The objective is to build a consistent infrastructure + services environment based on Ansible for automation, Docker for containerization (Symfony web application, monitoring stack, Nextcloud), and advanced security components (Wazuh, Cloudflare Tunnel, PKI).

## ⚠️ Security Notice

This repository contains Ansible Vault files intended for lab environments only.  
Secrets are not used in production.

## 📚 Documentation

- 🧱 Ansible (infrastructure & services): [ansible/README.md](ansible/README.md)
- ☁️ Nextcloud: [nextcloud/README.md](nextcloud/README.md)
- 📈 Monitoring: [monitoring/README.md](monitoring/README.md)
- 🌍 Webapp: [webapp/README.md](webapp/README.md)
- 🗺️ Architecture Diagram: [docs/architecture.jpg](docs/architecture.jpg)

## 🧭 Overview

**Ansible (infrastructure & services):** inventory, variables, playbooks and roles used to deploy a Linux foundation and associated services (Easy-RSA PKI, CA distribution, monitoring, exporters, Cloudflare Tunnel, Nextcloud, Wazuh, webapp, Fail2ban).

**Symfony Web Application (Docker Compose):** PHP-FPM + Nginx + PostgreSQL stack (compose files, Dockerfile, Nginx configuration, Symfony source code).

**Monitoring (Docker Compose):** Prometheus, Grafana, Alertmanager and Blackbox Exporter stack.

**Nextcloud (container + configuration):** Nextcloud docker-compose deployment and configuration files (Apache + LDAPS example).

**Security / PKI:** Certificate Authority using Easy-RSA, certificate generation (LDAPS + internal certificates for Nextcloud/Wazuh) and deployment of `ca.crt` to Linux hosts.

**Wazuh:** server configuration (indexer/manager/dashboard) used for centralized security monitoring across Linux, Windows and Docker environments. Includes advanced detection rules (brute force, privilege escalation, remote connections), VirusTotal integration for automated threat analysis, and centralized pfSense firewall log analysis.

**Security CI/CD:**

- 🧪 Semgrep (SAST): static analysis for Symfony/PHP source code and Docker/configuration files to detect vulnerability patterns.
- 🧰 Trivy FS: repository scanning (vulnerabilities + misconfigurations) with a focus on `HIGH/CRITICAL` severity levels.
- 🕵️ TruffleHog: exposed secret detection (PR diff scan or full push scan) using `--only-verified`.
- 📊 Semgrep and Trivy results are published in SARIF format within the GitHub **Security** tab.

## 🎯 Scope

✅ Included: Ansible, Docker stacks (webapp, monitoring, Nextcloud), Wazuh, PKI, Cloudflare Tunnel.  
❌ Out of scope: pfSense/Suricata, Proxmox, AD/DC, external storage/backup systems (shown in the architecture diagram only).

## 🗺️ Architecture

Project architecture diagram (network context + services).

![Architecture Diagram](docs/architecture.jpg)

The diagram notably illustrates exposure through Cloudflare Tunnel and segmented environments (Server/DMZ), with a web application behind a reverse proxy and a database hosted on a dedicated backend network.

## 🗂️ Repository Structure

- [`ansible/`](ansible/) : infrastructure automation (inventory, variables, playbooks, roles, collections).
- [`webapp/`](webapp/) : Symfony application + Docker stack (compose files, Dockerfile, Nginx configuration, Symfony codebase).
- [`monitoring/`](monitoring/) : Docker Compose monitoring stack + `.env.example`.
- [`nextcloud/`](nextcloud/) : Nextcloud stack (compose) + Apache configuration + LDAPS example.
- [`docs/`](docs/) : documentation and resources.

## 🧩 Key Components

- `Common baseline`: host, users, ssh_hardening, netplan, ufw_firewall, packages, node_exporter, process_exporter.
- [`easy_rsa`](ansible/roles/easy_rsa/) / [`easy_rsa_certs`](ansible/roles/easy_rsa_certs/) : PKI (CA) + LDAPS and internal certificate generation (Nextcloud/Wazuh).
- [`distribute_ca`](ansible/roles/distribute_ca/) : deploys `ca.crt` into Linux hosts trust stores.
- [`cloudflare_tunnel`](ansible/roles/cloudflare_tunnel/) : installs/configures cloudflared and its systemd service (token stored in Vault).
- [`webapp`](ansible/roles/webapp/) : deploys the Symfony web application through Docker Compose and generates required `.env` files (secrets managed with Vault).
- [`nextcloud`](ansible/roles/nextcloud/) : prepares Apache and LDAPS configuration for containerized Nextcloud.
- [`monitoring`](ansible/roles/monitoring/) : deploys the Prometheus/Grafana/Alertmanager/Blackbox monitoring stack through Docker Compose.
- [`wazuh_server_config`](ansible/roles/wazuh_server_config/) : deploys Wazuh configurations (indexer/manager/dashboard) + rsyslog receiver.
- [`wazuh_client_config`](ansible/roles/wazuh_client_config/) : deploys Wazuh agent configuration.
- [`fail2ban`](ansible/roles/fail2ban/) : Fail2ban deployment on web01 with Nginx filters and custom Cloudflare action.

## 🔐 Security & Secrets

Secrets are stored using Ansible Vault (e.g. `group_vars/all/vault.yml`, `host_vars/*/vault.yml`).

Examples of referenced secrets include:
- Cloudflare Tunnel token
- Cloudflare API token for Fail2ban
- Web application secrets (`APP_SECRET`, database credentials)
- Wazuh secrets (cluster key, API key, dashboard API password)

## 📄 License

Training/lab project. License: not defined (all rights reserved).