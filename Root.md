
# **📘 Cloud Library — Full Monitoring Stack (Prometheus + Alertmanager + Grafana + Slack + EC2 Discovery)**

![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-orange?logo=prometheus)
![Alertmanager](https://img.shields.io/badge/Alerts-Alertmanager-red?logo=alert)
![Grafana](https://img.shields.io/badge/Dashboard-Grafana-yellow?logo=grafana)
![AWS](https://img.shields.io/badge/AWS-EC2%20Discovery-blue?logo=amazonaws)
![Slack](https://img.shields.io/badge/Notifications-Slack-purple?logo=slack)
![Node Exporter](https://img.shields.io/badge/Metrics-Node%20Exporter-lightgrey?logo=linux)

---

# **📁 Overview**

This repository contains a complete monitoring setup for **Cloud Library**:

* **Prometheus** → Scrapes metrics
* **Alertmanager** → Sends alerts to Slack
* **Node Exporter** → System-level metrics for each EC2
* **EC2 Auto Discovery** → Automatically detect frontend & backend instances
* **Slack Notifications** → CPU spike & page-hit spike
* **Grafana** → Dashboards (optional but recommended)

This stack monitors:

| Component      | Purpose                                             |
| -------------- | --------------------------------------------------- |
| Backend EC2    | Node app + custom counters                          |
| Frontend EC2   | Node exporter only                                  |
| Monitoring EC2 | Prometheus + Alertmanager + Grafana + Node Exporter |

---

# **🏗 1. Required AWS Setup**

## **1.1 EC2 Tags (Mandatory)**

Prometheus uses AWS EC2 discovery. Tag your EC2 instances like this:

### **Frontend EC2**

```
Role = frontend
```

### **Backend EC2**

```
Role = backend
```

### **Monitoring EC2**

```
Role = monitoring
```

---

# **🔐 2. IAM Requirements**

Attach the following policy to **Monitoring EC2 instance role**:

```
AmazonEC2ReadOnlyAccess
```

Or minimum permissions:

```json
{
  "Effect": "Allow",
  "Action": [
    "ec2:DescribeInstances",
    "ec2:DescribeTags"
  ],
  "Resource": "*"
}
```

---

# **🖥 3. Install Node Exporter (Frontend + Backend EC2)**

Run on both EC2s:

```bash
cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xzf node_exporter-1.6.1.linux-amd64.tar.gz
sudo cp node_exporter-1.6.1.linux-amd64/node_exporter /usr/local/bin/

sudo tee /etc/systemd/system/node_exporter.service >/dev/null <<EOF
[Unit]
Description=Node Exporter
After=network.target

[Service]
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
```

### **Verify Node Exporter**

```bash
curl http://localhost:9100/metrics | head
```

---

# **📡 4. Deploy Monitoring Stack on Monitoring EC2**

Launch EC2 with your **User Data script** (the dynamic version you requested).
It installs:

* Prometheus
* Alertmanager
* Node Exporter
* Slack config
* EC2 dynamic discovery
* Auto-start systemd services

---

# **📡 5. Verify Prometheus**

### **Check service**

```bash
sudo systemctl status prometheus
```

Expected:

```
active (running)
```

### **View Targets**

```
http://localhost:9090/targets
```

You should see:

| Target          | Status |
| --------------- | ------ |
| frontend:9100   | UP     |
| backend:9100    | UP     |
| backend:3000    | UP     |
| monitoring:9100 | UP     |

### **Validate Rules**

```bash
curl -s http://localhost:9090/api/v1/rules | jq
```

---

# **🚨 6. Verify Alertmanager**

```bash
sudo systemctl status alertmanager
```

Check API:

```bash
curl -s http://localhost:9093/api/v2/status | jq
```

---

# **🔔 7. Configure Slack Alerts**

Edit file:

```bash
sudo nano /etc/alertmanager/alertmanager.yml
```

Add:

```yaml
receivers:
- name: slack
  slack_configs:
  - api_url: "https://hooks.slack.com/services/XXXX/YYY/ZZZ"
    channel: "#alerts"
```

Restart:

```bash
sudo systemctl restart alertmanager
```

---

# **🔥 8. Manual Alert Testing**

## **8.1 High CPU Alert**

Install stress:

```bash
sudo yum install stress -y
```

Run:

```bash
stress --cpu 4 --timeout 120
```

Check if alert fires:

```bash
curl -s http://localhost:9090/api/v1/alerts | jq
```

Slack will send a message.

---

## **8.2 High Page Hits Alert**

Generate traffic:

```bash
for i in {1..200}; do curl -s http://localhost:3000/books > /dev/null; done
```

Check alerts:

```bash
curl -s http://localhost:9090/api/v1/alerts | jq
curl -s http://localhost:9093/api/v2/alerts | jq
```

---

# **📊 9. Setup Grafana (Optional)**

### Install:

```bash
sudo tee /etc/yum.repos.d/grafana.repo >/dev/null <<EOF
[grafana]
name=grafana
baseurl=https://packages.grafana.com/oss/rpm
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://packages.grafana.com/gpg.key
EOF

sudo yum install grafana -y
sudo systemctl enable --now grafana-server
```

### Open via SSM:

```bash
aws ssm start-session \
  --target <INSTANCE-ID> \
  --document-name AWS-StartPortForwardingSessionToLocal \
  --parameters '{"portNumber":["3000"],"localPortNumber":["3000"]}'
```

Open:

```
http://localhost:3000
```

---

# **🔍 10. Troubleshooting Commands**

### Targets:

```bash
curl -s http://localhost:9090/api/v1/targets | jq
```

### Alerts:

```bash
curl -s http://localhost:9090/api/v1/alerts | jq
```

### Alertmanager Alerts:

```bash
curl -s http://localhost:9093/api/v2/alerts | jq
```

### Prometheus Logs:

```bash
sudo journalctl -u prometheus -n 50 --no-pager
```

### Alertmanager Logs:

```bash
sudo journalctl -u alertmanager -n 50 --no-pager
```

### Validate Prometheus config:

```bash
/opt/prometheus/promtool check config /etc/prometheus/prometheus.yml
```

---

# **📐 Architecture Diagram (ASCII)**

```
                        ┌────────────────────┐
                        │   Slack Channel     │
                        └─────────▲──────────┘
                                  │ Alerts
                        ┌─────────┴──────────┐
                        │   Alertmanager      │
                        └─────────▲──────────┘
                                  │ Alert rules
                        ┌─────────┴──────────┐
                        │    Prometheus       │
                        │  (EC2 Discovery)    │
                        └─────────▲──────────┘
            ┌────────────────────┬──────────────┬──────────────────┐
            │                    │              │                  │
 ┌──────────┴──────────┐ ┌───────┴──────────┐ ┌──┴─────────────┐ ┌──────────────┐
 │ Frontend EC2        │ │ Backend EC2      │ │ Backend:3000   │ │ Monitoring EC2│
 │ Node Exporter 9100  │ │ Node Exporter    │ │ Custom Metrics  │ │ Node Exporter │
 └──────────────────────┘ └──────────────────┘ └─────────────────┘ └──────────────┘
```
