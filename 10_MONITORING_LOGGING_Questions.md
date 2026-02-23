# MONITORING & LOGGING Interview Questions & Answers - Junior DevOps Engineer
## (Prometheus, Grafana, ELK Stack, CloudWatch)

---

## SECTION 1: MONITORING FUNDAMENTALS

### Q1: What is monitoring and why is it important in DevOps?
**Answer:**
Monitoring is the practice of collecting, analyzing, and alerting on system metrics, logs, and traces to ensure systems are healthy and performant.

**Three Pillars of Observability:**
```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│   METRICS    │   │    LOGS      │   │   TRACES     │
│              │   │              │   │              │
│ CPU: 85%     │   │ ERROR: DB    │   │ Request flow │
│ Memory: 72%  │   │ connection   │   │ across       │
│ Latency: 50ms│   │ failed       │   │ microservices│
│ Error rate:2%│   │              │   │              │
│              │   │              │   │              │
│ Prometheus   │   │ ELK Stack    │   │ Jaeger       │
│ CloudWatch   │   │ CloudWatch   │   │ Zipkin       │
│              │   │ Loki         │   │ X-Ray        │
└─────────────┘   └─────────────┘   └─────────────┘
```

**Why Monitor?**
1. **Detect issues before users do** — Alerting on thresholds
2. **Reduce downtime** — Faster incident response
3. **Performance optimization** — Identify bottlenecks
4. **Capacity planning** — Predict when to scale
5. **SLA compliance** — Track uptime and performance
6. **Post-incident analysis** — Root cause investigation

**Key Metrics to Monitor:**
| Category | Metrics |
|----------|---------|
| **System** | CPU, Memory, Disk, Network I/O |
| **Application** | Request rate, Error rate, Latency (RED) |
| **Business** | Active users, Orders/min, Revenue |
| **Infrastructure** | Container count, Node health, Pod restarts |

---

## SECTION 2: PROMETHEUS

### Q2: What is Prometheus and how does it work?
**Answer:**
Prometheus is an open-source **time-series metrics** monitoring system with built-in alerting.

```
┌─────────────────────────────────────────────────────────┐
│ Prometheus Architecture                                  │
│                                                          │
│  ┌───────────┐    ┌─────────────┐   ┌───────────────┐  │
│  │ Targets    │◀───│ Prometheus   │──▶│ AlertManager  │  │
│  │ (exporters)│pull│ Server       │   │ (notifications│  │
│  │            │    │ ┌──────────┐ │   │  Slack/Email) │  │
│  │ node_exp   │    │ │ TSDB     │ │   └───────────────┘  │
│  │ cadvisor   │    │ │(storage) │ │                      │
│  │ app metrics│    │ └──────────┘ │   ┌───────────────┐  │
│  └───────────┘    │              │──▶│ Grafana        │  │
│                    │ PromQL       │   │ (visualization)│  │
│  ┌───────────┐    │ (query lang) │   └───────────────┘  │
│  │Pushgateway│◀───│              │                      │
│  │(short jobs)│   └─────────────┘                      │
│  └───────────┘                                          │
└─────────────────────────────────────────────────────────┘
```

**Key Concepts:**
| Concept | Description |
|---------|-------------|
| **Pull Model** | Prometheus PULLS metrics from targets (HTTP scrape) |
| **Exporters** | Expose metrics from services (/metrics endpoint) |
| **TSDB** | Time Series Database (stores metric data) |
| **PromQL** | Query language for metrics |
| **AlertManager** | Handles alerts (routing, grouping, silencing) |
| **Labels** | Key-value pairs for filtering (instance, job, etc.) |

**Common Exporters:**
| Exporter | Monitors |
|----------|----------|
| **node_exporter** | Linux server (CPU, memory, disk) |
| **cadvisor** | Docker containers |
| **kube-state-metrics** | Kubernetes objects |
| **blackbox_exporter** | HTTP/TCP endpoints (uptime) |
| **mysqld_exporter** | MySQL database |
| **postgres_exporter** | PostgreSQL database |

---

### Q3: Write a basic Prometheus configuration.
**Answer:**

```yaml
# prometheus.yml
global:
  scrape_interval: 15s          # How often to scrape
  evaluation_interval: 15s       # How often to evaluate rules

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:
  - "alert_rules.yml"

scrape_configs:
  # Monitor Prometheus itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Monitor Linux servers
  - job_name: 'nodes'
    static_configs:
      - targets:
          - 'server1:9100'
          - 'server2:9100'
          - 'server3:9100'

  # Monitor Docker containers
  - job_name: 'docker'
    static_configs:
      - targets: ['cadvisor:8080']

  # Monitor application
  - job_name: 'myapp'
    metrics_path: '/metrics'
    static_configs:
      - targets: ['app:8080']

  # Kubernetes service discovery
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

---

### Q4: Write PromQL queries.
**Answer:**

```promql
# CPU Usage (per instance)
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory Usage (percentage)
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Disk Usage (percentage)
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# HTTP Request Rate (requests per second)
rate(http_requests_total[5m])

# HTTP Error Rate (5xx errors)
rate(http_requests_total{status=~"5.."}[5m])

# Average Response Time
rate(http_request_duration_seconds_sum[5m]) / rate(http_request_duration_seconds_count[5m])

# 99th Percentile Latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Container CPU Usage
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100

# Container Memory Usage
container_memory_usage_bytes{name!=""} / 1024 / 1024  # In MB

# Pod restarts
kube_pod_container_status_restarts_total

# Up/Down status
up{job="myapp"}   # 1 = up, 0 = down
```

---

### Q5: How do you set up alerting with Prometheus?
**Answer:**

```yaml
# alert_rules.yml
groups:
  - name: infrastructure
    rules:
      # High CPU Alert
      - alert: HighCPU
        expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m                    # Must be true for 5 minutes
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"
          description: "CPU usage is {{ $value }}% on {{ $labels.instance }}"

      # Disk Almost Full
      - alert: DiskAlmostFull
        expr: (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 > 85
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Disk almost full on {{ $labels.instance }}"
          description: "Disk usage is {{ $value }}%"

      # Instance Down
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} is DOWN"

  - name: application
    rules:
      # High Error Rate
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate: {{ $value | humanizePercentage }}"
```

---

## SECTION 3: GRAFANA

### Q6: What is Grafana and how is it used with Prometheus?
**Answer:**
Grafana is an open-source **visualization and dashboarding** platform. It connects to data sources (Prometheus, CloudWatch, Elasticsearch) and creates interactive dashboards.

```
Prometheus (data) → Grafana (visualization)
```

**Key Features:**
- Beautiful dashboards with charts, graphs, tables
- Multiple data source support (Prometheus, CloudWatch, MySQL, etc.)
- Alerting (can also alert from Grafana)
- Template variables (dropdown filters for dashboards)
- Community dashboards (import pre-built dashboards by ID)

**Popular Pre-built Dashboards:**
| Dashboard ID | Name | Monitors |
|-------------|------|----------|
| 1860 | Node Exporter Full | Linux servers |
| 11600 | Docker Container | Docker metrics |
| 315 | Kubernetes Cluster | K8s overview |
| 7249 | K8s Cluster Monitoring | K8s details |
| 12740 | MySQL Overview | MySQL metrics |

```bash
# Deploy Grafana + Prometheus with Docker Compose
# docker-compose.yml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana_data:/var/lib/grafana

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"

volumes:
  grafana_data:
```

---

## SECTION 4: ELK STACK (Elasticsearch, Logstash, Kibana)

### Q7: What is the ELK Stack?
**Answer:**
ELK is a log aggregation and analysis platform.

```
┌──────────────────────────────────────────────────────┐
│                    ELK Stack                          │
│                                                       │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────┐ │
│  │ Beats     │──▶│ Logstash     │──▶│Elasticsearch │ │
│  │(Filebeat) │   │ (Process,    │   │ (Store &     │ │
│  │           │   │  Filter,     │   │  Index)      │ │
│  │ Collect   │   │  Transform)  │   │              │ │
│  │ logs from │   │              │   │ Full-text    │ │
│  │ servers   │   │ Parse,       │   │ search       │ │
│  └──────────┘   │ enrich,      │   └──────┬───────┘ │
│                  │ filter       │          │          │
│                  └──────────────┘   ┌──────▼───────┐ │
│                                     │   Kibana      │ │
│                                     │ (Visualize,   │ │
│                                     │  Dashboard,   │ │
│                                     │  Search)      │ │
│                                     └──────────────┘ │
└──────────────────────────────────────────────────────┘
```

| Component | Role | Port |
|-----------|------|------|
| **Elasticsearch** | Store, index, search logs | 9200 |
| **Logstash** | Collect, parse, transform logs | 5044 |
| **Kibana** | Visualize, search, dashboard | 5601 |
| **Filebeat** | Lightweight log shipper (agent) | — |

**Log Flow:**
```
App → writes to /var/log/app.log
Filebeat → reads log file, ships to Logstash
Logstash → parses (grok), enriches, sends to Elasticsearch
Elasticsearch → indexes and stores
Kibana → search, visualize, create dashboards
```

**Filebeat Configuration:**
```yaml
# filebeat.yml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/nginx/access.log
      - /var/log/nginx/error.log
    fields:
      service: nginx

  - type: log
    paths:
      - /var/log/myapp/*.log
    fields:
      service: myapp
    multiline.pattern: '^[0-9]{4}-'
    multiline.negate: true
    multiline.match: after

output.logstash:
  hosts: ["logstash:5044"]
```

---

## SECTION 5: AWS CLOUDWATCH

### Q8: What is CloudWatch and how do you use it?
**Answer:**
CloudWatch is AWS's native monitoring service.

**Components:**
| Feature | Purpose |
|---------|---------|
| **Metrics** | Numeric data points (CPU, network, etc.) |
| **Alarms** | Alert when metric crosses threshold |
| **Logs** | Collect and store log data |
| **Dashboards** | Custom visualization |
| **Events/EventBridge** | React to AWS events |
| **Insights** | Analyze log patterns |

**Default EC2 Metrics (Free):**
- CPUUtilization
- NetworkIn / NetworkOut
- DiskReadOps / DiskWriteOps
- StatusCheckFailed

**Custom Metrics (Need CloudWatch Agent):**
- Memory utilization
- Disk space utilization
- Application-specific metrics

```bash
# Install CloudWatch Agent
sudo yum install -y amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard

# Create CloudWatch Alarm (CLI)
aws cloudwatch put-metric-alarm \
    --alarm-name "HighCPU" \
    --metric-name CPUUtilization \
    --namespace AWS/EC2 \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --evaluation-periods 2 \
    --alarm-actions arn:aws:sns:us-east-1:123456789:alerts \
    --dimensions Name=InstanceId,Value=i-1234567890

# View logs
aws logs describe-log-groups
aws logs tail /aws/lambda/my-function --follow
aws logs filter-log-events \
    --log-group-name /var/log/myapp \
    --filter-pattern "ERROR"
```

---

## SECTION 6: SCENARIO-BASED QUESTIONS

### Q9: How would you set up monitoring for a new application?
**Answer:**
```
Step 1: Infrastructure Monitoring (System Level)
───────────────────────────────────────────────
- Deploy node_exporter on all servers
- Deploy cadvisor for Docker containers
- Configure Prometheus to scrape these exporters
- Import Grafana dashboard (ID: 1860 for nodes)
- Set alerts: CPU > 80%, Memory > 85%, Disk > 90%

Step 2: Application Monitoring (App Level)
───────────────────────────────────────────
- Add metrics endpoint to application (/metrics)
- Track: Request rate, Error rate, Latency (RED method)
- Configure Prometheus to scrape app metrics
- Create Grafana dashboard for app metrics
- Set alerts: Error rate > 5%, Latency > 2s, 5xx spike

Step 3: Log Aggregation
───────────────────────
- Deploy Filebeat on all servers
- Ship logs to ELK or CloudWatch
- Create Kibana dashboards for log analysis
- Set up log-based alerts (ERROR patterns)

Step 4: Uptime Monitoring
─────────────────────────
- Deploy blackbox_exporter
- Probe endpoints (HTTP, TCP)
- Alert: Endpoint down for > 2 minutes

Step 5: Alerting & Notification
───────────────────────────────
- Configure AlertManager
- Route critical alerts → PagerDuty/phone
- Route warning alerts → Slack
- Route info alerts → email
- Create runbooks for each alert
```

### Q10: The monitoring shows high CPU on a server. What do you do?
**Answer:**
```bash
# 1. Check what's using CPU
ssh server
top                          # or htop
ps aux --sort=-%cpu | head   # Top CPU consumers

# 2. Is it expected?
# - Is there a deployment running?
# - Is there a cron job?
# - Is there high traffic?

# 3. Identify the process
# Common culprits:
# - Application process (memory leak → GC → CPU)
# - Runaway script or cron job
# - Backup process
# - Malware/crypto miner
# - Database queries

# 4. Short-term fix
# - Scale up (add more instances via ASG)
# - Kill runaway process
# - Redirect traffic away (LB)

# 5. Long-term fix
# - Optimize application code
# - Add caching
# - Scale horizontally
# - Set resource limits (K8s)
# - Auto-scaling policies
```

### Q11: What is the difference between Metrics, Logs, and Traces?
**Answer:**

| Aspect | Metrics | Logs | Traces |
|--------|---------|------|--------|
| **What** | Numeric measurements | Text records of events | Request flow across services |
| **Example** | CPU=80%, Latency=50ms | "ERROR: DB timeout" | User→API→DB→Cache→Response |
| **Tools** | Prometheus, CloudWatch | ELK, Loki, CloudWatch | Jaeger, Zipkin, X-Ray |
| **Storage** | Efficient (numbers) | Expensive (text) | Moderate |
| **Use** | Dashboard, alerting | Debugging, audit | Performance analysis |
| **Question** | "How much?" | "What happened?" | "Where was time spent?" |

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| Prometheus | Pull-based metrics, PromQL, TSDB |
| Grafana | Visualization, dashboards, multiple data sources |
| ELK | Elasticsearch + Logstash + Kibana = log analysis |
| Filebeat | Lightweight log shipper (agent) |
| CloudWatch | AWS native monitoring (metrics, logs, alarms) |
| Exporter | Exposes /metrics endpoint for Prometheus |
| AlertManager | Handles Prometheus alerts (routing, grouping) |
| PromQL | Prometheus query language |
| RED Method | Rate, Errors, Duration (for services) |
| USE Method | Utilization, Saturation, Errors (for resources) |
| node_exporter | Linux server metrics |
| cadvisor | Docker container metrics |

---
