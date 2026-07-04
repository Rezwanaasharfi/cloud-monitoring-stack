# Cloud Monitoring Stack — EC2, CloudWatch, Prometheus & Grafana

A hands-on observability project demonstrating dual-source monitoring on AWS: combining AWS-native metrics (CloudWatch) with open-source, portable metrics (Prometheus + node_exporter) in a single unified Grafana dashboard.

![Dashboard Screenshot](./dashboard-screenshot.png)

## Why this project

Most monitoring tutorials pick either a fully-managed AWS stack *or* a fully open-source stack. In real production environments, teams often need both: CloudWatch for AWS-level visibility (hypervisor metrics, billing, service integration) and Prometheus for portable, vendor-neutral, host-level observability that works the same way whether you're on AWS, GCP, or on-prem.

This project builds both side-by-side on the same EC2 instance and visualizes them together in Grafana, so the two can be compared directly.

## Architecture

```
                        ┌─────────────────────────────┐
                        │      EC2 (t3.micro)         │
                        │      Ubuntu 26.04 LTS        │
                        │                              │
  ┌──────────────┐      │  ┌────────────────────────┐  │
  │  CloudWatch  │◄─────┼──┤  CloudWatch Agent      │  │
  │  (AWS-native)│      │  │  (mem, disk, swap)     │  │
  └──────┬───────┘      │  └────────────────────────┘  │
         │              │                              │
         │              │  ┌────────────────────────┐  │
         │              │  │  node_exporter :9100   │  │
         │              │  │  (CPU, mem, disk, net) │  │
         │              │  └───────────┬────────────┘  │
         │              │              │                │
         │              │  ┌───────────▼────────────┐  │
         │              │  │  Prometheus :9090      │  │
         │              │  │  (scrapes node_exporter)│  │
         │              │  └───────────┬────────────┘  │
         │              │              │                │
         │              │  ┌───────────▼────────────┐  │
         └──────────────┼─►│  Grafana :3000         │  │
                        │  │  (dual data source)    │  │
                        │  └────────────────────────┘  │
                        └─────────────────────────────┘
                                     │
                        ┌────────────▼────────────┐
                        │   AWS Budgets Alert     │
                        │   (billing safety net)  │
                        └─────────────────────────┘
```

## Stack

| Layer | Tool | Purpose |
|---|---|---|
| Compute | EC2 (t3.micro, Ubuntu 26.04) | Host for the entire monitoring stack |
| AWS-native metrics | CloudWatch Agent | Collects memory, disk, and swap metrics not tracked by CloudWatch by default |
| Host metrics | node_exporter | Exposes detailed Linux host metrics (CPU, memory, disk, network) on port 9100 |
| Metrics database | Prometheus | Scrapes and stores node_exporter metrics on port 9090 |
| Visualization | Grafana | Unified dashboard querying both CloudWatch and Prometheus as separate data sources |
| Cost control | AWS Budgets | Alerts before unexpected billing |
| Security | IAM Role (least privilege) | Scoped EC2 instance role for CloudWatch push + read access only |

## Dashboard panels

1. **CPU Usage %** (Prometheus/node_exporter) — OS-level CPU utilization via `node_cpu_seconds_total`
2. **Memory Usage %** (Prometheus/node_exporter) — Available vs. total memory
3. **Disk Usage %** (Prometheus/node_exporter) — Root filesystem utilization
4. **EC2 CPU Utilization** (CloudWatch) — Same metric, measured from the AWS hypervisor level — a direct comparison point against panel 1

## Setup

### 1. Launch EC2 instance
- Ubuntu 26.04 LTS, t3.micro
- Security group: inbound rules for SSH (22), Grafana (3000), Prometheus (9090), node_exporter (9100) — restricted to a single IP, not open to the internet

### 2. IAM Role
Create an IAM role for EC2 with:
- `CloudWatchAgentServerPolicy` (push metrics)
- `CloudWatchReadOnlyAccess` (Grafana reads metrics back)

Attach it to the running instance via **EC2 → Actions → Security → Modify IAM role**.

### 3. Install CloudWatch Agent
```bash
sudo apt update
wget https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```
Config: see [`cloudwatch-agent-config.json`](./cloudwatch-agent-config.json)

### 4. Install node_exporter
```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvfz node_exporter-1.8.2.linux-amd64.tar.gz
cd node_exporter-1.8.2.linux-amd64
./node_exporter &
```

### 5. Install Prometheus
```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.53.0/prometheus-2.53.0.linux-amd64.tar.gz
tar xvfz prometheus-2.53.0.linux-amd64.tar.gz
cd prometheus-2.53.0.linux-amd64
./prometheus --config.file=prometheus.yml &
```
Config: see [`prometheus.yml`](./prometheus.yml)

### 6. Install Grafana
```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install -y grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

### 7. Connect data sources in Grafana
- **Prometheus:** `http://localhost:9090`
- **CloudWatch:** Auth provider = AWS SDK Default (uses the EC2 instance role), region = your instance's region

### 8. Import the dashboard
Import [`grafana-dashboard.json`](./grafana-dashboard.json) directly into Grafana via **Dashboards → New → Import**.

## Cost control

An AWS Budgets alert was configured to notify by email if projected spend exceeds a set threshold — a safety net against forgetting to stop the instance.

## Key learnings

- **CloudWatch Agent permissions are directional**: `CloudWatchAgentServerPolicy` only grants *push* access. Reading metrics back out (e.g., from Grafana) requires a separate *read* policy — a good example of least-privilege IAM design in practice.
- **Dual data sources tell a richer story than one**: comparing the same metric (CPU) from two different vantage points — inside the OS (Prometheus) vs. the AWS hypervisor (CloudWatch) — surfaces the difference between guest-level and host-level visibility.
- **Security groups scoped to a single IP** rather than `0.0.0.0/0` keep a public-facing monitoring stack from being an open door.

## Future improvements

- Add Terraform to provision this infrastructure as code
- Redeploy the same stack on EKS for container-based orchestration
- Add Grafana alerting rules on top of the existing panels
