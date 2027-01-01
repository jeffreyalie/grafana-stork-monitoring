# Grafana Stork Monitoring

This repository implements a complete monitoring solution for Ubuntu hosts running DHCP (Kea) and DNS (BIND) services, with integration into a Prometheus/Grafana stack using kube-prometheus-stack.

## Overview

This infrastructure-as-code solution provisions and monitors Ubuntu hosts that run Kea DHCP servers and BIND DNS servers. The monitoring system:
- Installs and configures `node_exporter` on all target hosts via Ansible
- Scrape metrics from node_exporter, Kea Stork agents, and BIND Stork agents using Prometheus
- Provides comprehensive dashboards and alerting rules in Grafana

![Grafana-stork-01](images/grafana-stork01.png)
![Grafana-stork-02](images/grafana-stork02.png)
![Grafana-stork-02](images/grafana-stork03.png)

## Folder Architecture

```
.
├── ansible/                    # Ansible playbooks and roles for deploying node_exporter
│   ├── playbooks/              # Playbooks to configure hosts
│   │   └── node_exporter_playbook.yml
│   ├── roles/                  # Ansible roles
│   │   └── node_exporter/      # Role to install and configure node_exporter
│   │       ├── tasks/
│   │       │   └── main.yml
│   │       ├── templates/
│   │       │   ├── prometheus-node-exporter.default.j2
│   │       │   ├── nvidia-gpu-textfile.service.j2
│   │       │   └── nvidia-gpu-textfile.timer.j2
│   │       └── files/
│   │           └── nvidia-gpu-textfile.sh
│   └── inventory/              # Inventory configuration
├── helm-chart/                 # Helm chart for Prometheus scrape configurations and Grafana dashboards
│   ├── Chart.yaml              # Chart metadata
│   ├── values.yaml             # Default values for the chart
│   ├── templates/              # Template files for Kubernetes resources
│   │   ├── scrapeconfig.yaml   # ScrapeConfig resources for Prometheus
│   │   ├── prometheusrule.yaml # Alert rules
│   │   └── grafana-dashboard.yaml # Grafana dashboard configuration
│   └── dashboards/             # Dashboard JSON files
├── .gitea/workflows/           # Gitea CI/CD workflows
│   ├── deploy.yml              # Deployment workflow
│   └── delete.yml              # Cleanup workflow
├── hosts.yaml                  # Centralized target configuration (used by both Ansible and Helm)
└── Makefile                    # Convenience commands for linting
```

## Current Workflow

### GHA Workflow Text Diagram
```
[Manual Trigger or Git Push] 
        ↓
[Linting Jobs: YAML, Helm, Ansible]
        ↓
[Install Node Exporter Job] 
        ↓
[Deploy Helm Job]
        ↓
[Kubernetes Cluster]
```

### CI/CD Deployment Steps
1. **Workflow Trigger**: Manual deployment via Gitea UI or Git push to main branch
2. **Linting**: 
   - YAML syntax validation using yamllint
   - Helm chart linting
   - Ansible playbook linting (when applicable)
3. **Node Exporter Installation**:
   - Ansible playbook runs on target hosts
   - Installs `prometheus-node-exporter` package via apt
   - Configures node_exporter service and firewall rules
   - For GPU hosts, installs NVIDIA textfile collector scripts
4. **Helm Deployment**:
   - Deploys Prometheus ScrapeConfigs to Kubernetes cluster
   - Configures alerting rules for system metrics
   - Installs Grafana dashboard

### Manual Deployment Steps
1. Prepare target hosts (Ubuntu 24.04 with SSH access)
2. Configure `hosts.yaml` with target host information
3. Set required environment variables:
   ```bash
   export ANSIBLE_PRIVATE_KEY_FILE=~/.ssh/id_ed25519
   export KUBECONFIG=~/.kube/config
   ```
4. Run Ansible playbook to install node_exporter:
   ```bash
   ansible-playbook ansible/playbooks/node_exporter_playbook.yml
   ```
5. Deploy Helm chart to Kubernetes cluster:
   ```bash
   helm upgrade --install grafana-stork-monitoring helm-chart \
     --namespace grafana-monitoring \
     --create-namespace \
     -f hosts.yaml \
     --wait --timeout 3m
   ```

## Secrets

### GHA Workflow Secrets
The deployment workflow uses the following secrets from OpenBao (Vault):
- `VAULT_ADDR`: Vault server address
- `VAULT_ROLE_ID`: Vault role ID for authentication
- `VAULT_SECRET_ID`: Vault secret ID for authentication

Additionally, the Ansible deployment requires:
- SSH private key for accessing target hosts (stored in Vault)
- Kubernetes kubeconfig for Helm deployment (stored in Vault)

### Manual Deployment Environment Variables
For manual deployments, the following environment variables should be set:
- `ANSIBLE_PRIVATE_KEY_FILE`: Path to the SSH private key for accessing target hosts
- `KUBECONFIG`: Path to the Kubernetes configuration file

## Monitoring Components

### Target Hosts
- **Kea DHCP Servers**: Monitored with both node_exporter and Kea Stork agent metrics
- **BIND DNS Servers**: Monitored with both node_exporter and BIND Stork agent metrics

### Metrics Collected
- System resources (CPU, RAM, disk usage) via node_exporter
- Kea DHCP server metrics via Stork agent
- BIND DNS server metrics via Stork agent
- GPU utilization (on GPU-enabled hosts)

### Alerting Rules
- CPU usage alerts
- Memory usage alerts  
- Swap usage alerts
- Storage usage alerts
- GPU utilization and memory alerts

### Dashboards
- Comprehensive system monitoring dashboard for Ubuntu hosts
- Integration with existing kube-prometheus-stack Grafana installation