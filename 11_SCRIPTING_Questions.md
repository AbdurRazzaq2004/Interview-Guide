# SCRIPTING Interview Questions & Answers - Junior DevOps Engineer
## (Bash, Shell, Python Automation)

---

## SECTION 1: BASH SCRIPTING

### Q1: What is Bash scripting and why is it important for DevOps?
**Answer:**
Bash (Bourne Again Shell) scripting automates repetitive tasks on Linux systems.

**DevOps Use Cases:**
- Automate server setup and configuration
- Backup scripts
- Log rotation and cleanup
- Health checks and monitoring
- CI/CD pipeline steps
- Deployment automation
- System administration tasks

---

### Q2: Write a basic Bash script with best practices.
**Answer:**
```bash
#!/bin/bash
# Script: deploy.sh
# Purpose: Deploy application to server
# Author: DevOps Team
# Date: 2025-01-01

set -euo pipefail    # IMPORTANT! Best practice!
# -e: Exit on error
# -u: Error on undefined variables
# -o pipefail: Catch pipe failures

# === VARIABLES ===
APP_NAME="myapp"
DEPLOY_DIR="/opt/${APP_NAME}"
LOG_FILE="/var/log/${APP_NAME}/deploy.log"
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')
BACKUP_DIR="/opt/backups"

# === FUNCTIONS ===
log() {
    echo "[$TIMESTAMP] $1" | tee -a "$LOG_FILE"
}

check_prerequisites() {
    log "Checking prerequisites..."
    
    # Check if running as root
    if [[ $EUID -ne 0 ]]; then
        log "ERROR: Must run as root"
        exit 1
    fi
    
    # Check if Docker is installed
    if ! command -v docker &> /dev/null; then
        log "ERROR: Docker not installed"
        exit 1
    fi
}

backup() {
    log "Creating backup..."
    mkdir -p "$BACKUP_DIR"
    tar -czf "${BACKUP_DIR}/${APP_NAME}_$(date +%Y%m%d_%H%M%S).tar.gz" "$DEPLOY_DIR" 2>/dev/null || true
    log "Backup created"
}

deploy() {
    log "Deploying ${APP_NAME}..."
    
    cd "$DEPLOY_DIR"
    
    # Pull latest image
    docker compose pull
    
    # Deploy with zero downtime
    docker compose up -d --remove-orphans
    
    # Wait for health check
    sleep 10
    
    if curl -sf http://localhost:8080/health > /dev/null; then
        log "Deployment successful! ✓"
    else
        log "ERROR: Health check failed! Rolling back..."
        rollback
        exit 1
    fi
}

rollback() {
    log "Rolling back..."
    docker compose down
    # Restore from backup
    tar -xzf "$(ls -t ${BACKUP_DIR}/*.tar.gz | head -1)" -C /
    docker compose up -d
    log "Rollback completed"
}

# === MAIN ===
log "=== Starting deployment ==="
check_prerequisites
backup
deploy
log "=== Deployment complete ==="
```

---

### Q3: Explain important Bash concepts.
**Answer:**

**Variables:**
```bash
# Variable assignment (no spaces around =)
NAME="John"
COUNT=5
RESULT=$(whoami)          # Command substitution
FILES=$(ls -la)

# Use variables
echo "$NAME"              # Always quote variables!
echo "${NAME}_backup"     # Braces for clarity
echo "There are $COUNT items"

# Special variables
$0    # Script name
$1    # First argument
$2    # Second argument
$@    # All arguments
$#    # Number of arguments
$?    # Exit code of last command
$$    # Current process ID
```

**Conditionals:**
```bash
# If-else
if [[ -f "/etc/config.yml" ]]; then
    echo "Config exists"
elif [[ -d "/etc/config.d/" ]]; then
    echo "Config directory exists"
else
    echo "No config found"
fi

# Common test operators
[[ -f file ]]     # File exists
[[ -d dir ]]      # Directory exists
[[ -z "$var" ]]   # Variable is empty
[[ -n "$var" ]]   # Variable is not empty
[[ "$a" == "$b" ]] # String equality
[[ $a -eq $b ]]   # Numeric equality
[[ $a -gt $b ]]   # Greater than
[[ $a -lt $b ]]   # Less than

# Case statement
case "$1" in
    start)   start_service ;;
    stop)    stop_service ;;
    restart) restart_service ;;
    *)       echo "Usage: $0 {start|stop|restart}" ;;
esac
```

**Loops:**
```bash
# For loop
for server in web1 web2 web3; do
    echo "Deploying to $server"
    ssh "$server" "sudo systemctl restart nginx"
done

# For loop with range
for i in {1..10}; do
    echo "Iteration $i"
done

# While loop
while read -r line; do
    echo "Processing: $line"
done < servers.txt

# While loop with counter
COUNT=0
while [[ $COUNT -lt 30 ]]; do
    if curl -sf http://localhost:8080/health; then
        echo "Service is up!"
        break
    fi
    sleep 2
    ((COUNT++))
done
```

**Functions:**
```bash
# Define function
greet() {
    local name="$1"          # Local variable
    echo "Hello, $name!"
    return 0                  # Return exit code
}

# Call function
greet "World"

# Function with error handling
check_service() {
    local service="$1"
    if systemctl is-active --quiet "$service"; then
        echo "$service is running"
        return 0
    else
        echo "$service is NOT running"
        return 1
    fi
}
```

---

### Q4: Write common DevOps Bash scripts.
**Answer:**

**Script 1: Server Health Check**
```bash
#!/bin/bash
set -euo pipefail

echo "=== Server Health Check ==="
echo "Hostname: $(hostname)"
echo "Date: $(date)"
echo ""

# CPU
echo "--- CPU ---"
echo "Load Average: $(uptime | awk -F'load average:' '{print $2}')"
echo "CPU Usage: $(top -bn1 | grep "Cpu(s)" | awk '{print $2}')%"
echo ""

# Memory
echo "--- Memory ---"
free -h | head -2
echo ""

# Disk
echo "--- Disk ---"
df -h | grep -E '^/dev'
echo ""

# Top Processes
echo "--- Top 5 CPU Processes ---"
ps aux --sort=-%cpu | head -6
echo ""

# Services
echo "--- Service Status ---"
for svc in nginx docker kubelet; do
    if systemctl is-active --quiet "$svc" 2>/dev/null; then
        echo "$svc: RUNNING ✓"
    else
        echo "$svc: STOPPED ✗"
    fi
done
```

**Script 2: Log Cleanup**
```bash
#!/bin/bash
set -euo pipefail

LOG_DIRS=("/var/log" "/opt/app/logs")
MAX_AGE=30  # days
MAX_SIZE="100M"

for dir in "${LOG_DIRS[@]}"; do
    echo "Cleaning $dir ..."
    
    # Delete old compressed logs
    find "$dir" -name "*.gz" -mtime +$MAX_AGE -delete -print
    
    # Delete old log files
    find "$dir" -name "*.log.*" -mtime +$MAX_AGE -delete -print
    
    # Truncate large active log files
    find "$dir" -name "*.log" -size +$MAX_SIZE -exec truncate -s 0 {} \; -print
done

echo "Cleanup complete"
```

**Script 3: AWS EC2 Backup**
```bash
#!/bin/bash
set -euo pipefail

INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)
DATE=$(date +%Y-%m-%d)
RETENTION=7

# Create AMI
AMI_ID=$(aws ec2 create-image \
    --instance-id "$INSTANCE_ID" \
    --name "backup-${INSTANCE_ID}-${DATE}" \
    --no-reboot \
    --query 'ImageId' \
    --output text)

echo "Created AMI: $AMI_ID"

# Tag it
aws ec2 create-tags \
    --resources "$AMI_ID" \
    --tags Key=Name,Value="Auto-Backup-${DATE}" Key=RetentionDays,Value=$RETENTION

# Delete old AMIs
OLD_AMIS=$(aws ec2 describe-images \
    --owners self \
    --filters "Name=tag:RetentionDays,Values=$RETENTION" \
    --query "Images[?CreationDate<='$(date -d "-${RETENTION} days" +%Y-%m-%d)'].ImageId" \
    --output text)

for ami in $OLD_AMIS; do
    echo "Deregistering old AMI: $ami"
    aws ec2 deregister-image --image-id "$ami"
done
```

---

## SECTION 2: PYTHON SCRIPTING FOR DEVOPS

### Q5: Why Python for DevOps? Write common scripts.
**Answer:**
Python is preferred for DevOps because:
- **Easy to learn** — Clean syntax
- **Boto3** — AWS SDK for Python
- **Rich libraries** — requests, paramiko, yaml, json
- **Cross-platform** — Works on Linux, Mac, Windows
- **API integration** — REST APIs, webhooks

**Script 1: AWS EC2 Management with Boto3**
```python
#!/usr/bin/env python3
"""Manage EC2 instances with Boto3"""

import boto3
import sys

ec2 = boto3.client('ec2', region_name='us-east-1')

def list_instances():
    """List all EC2 instances with their status"""
    response = ec2.describe_instances()
    
    for reservation in response['Reservations']:
        for instance in reservation['Instances']:
            name = 'N/A'
            for tag in instance.get('Tags', []):
                if tag['Key'] == 'Name':
                    name = tag['Value']
            
            print(f"ID: {instance['InstanceId']}, "
                  f"Name: {name}, "
                  f"State: {instance['State']['Name']}, "
                  f"Type: {instance['InstanceType']}, "
                  f"IP: {instance.get('PublicIpAddress', 'N/A')}")

def stop_instances_by_tag(tag_key, tag_value):
    """Stop instances matching a tag"""
    response = ec2.describe_instances(
        Filters=[
            {'Name': f'tag:{tag_key}', 'Values': [tag_value]},
            {'Name': 'instance-state-name', 'Values': ['running']}
        ]
    )
    
    instance_ids = []
    for reservation in response['Reservations']:
        for instance in reservation['Instances']:
            instance_ids.append(instance['InstanceId'])
    
    if instance_ids:
        ec2.stop_instances(InstanceIds=instance_ids)
        print(f"Stopping instances: {instance_ids}")
    else:
        print("No matching running instances found")

if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("Usage: python ec2_manage.py [list|stop]")
        sys.exit(1)
    
    action = sys.argv[1]
    if action == 'list':
        list_instances()
    elif action == 'stop':
        stop_instances_by_tag('Environment', 'development')
```

**Script 2: Health Check with Notifications**
```python
#!/usr/bin/env python3
"""Health check multiple endpoints and send alerts"""

import requests
import json
import sys
from datetime import datetime

ENDPOINTS = [
    {"name": "Web App", "url": "https://myapp.com/health", "expected_status": 200},
    {"name": "API", "url": "https://api.myapp.com/health", "expected_status": 200},
    {"name": "Database", "url": "http://localhost:5432", "expected_status": None},
]

SLACK_WEBHOOK = "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

def check_endpoint(endpoint):
    """Check if an endpoint is healthy"""
    try:
        response = requests.get(endpoint["url"], timeout=10)
        is_healthy = response.status_code == endpoint["expected_status"]
        return {
            "name": endpoint["name"],
            "healthy": is_healthy,
            "status_code": response.status_code,
            "response_time": response.elapsed.total_seconds()
        }
    except requests.exceptions.RequestException as e:
        return {
            "name": endpoint["name"],
            "healthy": False,
            "error": str(e)
        }

def send_slack_alert(message):
    """Send alert to Slack"""
    payload = {"text": message}
    try:
        requests.post(SLACK_WEBHOOK, json=payload, timeout=5)
    except Exception as e:
        print(f"Failed to send Slack alert: {e}")

def main():
    print(f"Health Check - {datetime.now().isoformat()}")
    print("-" * 50)
    
    alerts = []
    for endpoint in ENDPOINTS:
        result = check_endpoint(endpoint)
        status = "✓ HEALTHY" if result["healthy"] else "✗ UNHEALTHY"
        print(f"{result['name']}: {status}")
        
        if not result["healthy"]:
            alerts.append(result["name"])
    
    if alerts:
        message = f"🚨 ALERT: The following services are DOWN: {', '.join(alerts)}"
        send_slack_alert(message)
        print(f"\nAlert sent for: {', '.join(alerts)}")
        sys.exit(1)  # Exit with error for monitoring tools

if __name__ == "__main__":
    main()
```

**Script 3: Parse and Analyze Logs**
```python
#!/usr/bin/env python3
"""Analyze Nginx access logs"""

import re
from collections import Counter

LOG_FILE = "/var/log/nginx/access.log"

# Nginx log pattern
pattern = r'(\d+\.\d+\.\d+\.\d+).*?"(\w+)\s+(\S+).*?"\s+(\d+)\s+(\d+)'

status_counts = Counter()
ip_counts = Counter()
error_urls = []

with open(LOG_FILE, 'r') as f:
    for line in f:
        match = re.search(pattern, line)
        if match:
            ip, method, url, status, size = match.groups()
            status_counts[status] += 1
            ip_counts[ip] += 1
            
            if status.startswith('5'):
                error_urls.append(url)

print("=== Status Code Distribution ===")
for status, count in status_counts.most_common():
    print(f"  {status}: {count}")

print("\n=== Top 10 IPs ===")
for ip, count in ip_counts.most_common(10):
    print(f"  {ip}: {count} requests")

print(f"\n=== 5xx Errors: {len(error_urls)} ===")
for url in set(error_urls):
    print(f"  {url}")
```

---

## SECTION 3: IMPORTANT CONCEPTS

### Q6: What is `set -euo pipefail` and why should you always use it?
**Answer:**
```bash
set -e          # Exit immediately if any command fails
set -u          # Treat undefined variables as errors
set -o pipefail # Pipeline fails if ANY command in pipe fails (not just last)

# Combined:
set -euo pipefail

# Without -e:
rm /tmp/missingfile    # Error, but script continues (dangerous!)

# With -e:
rm /tmp/missingfile    # Error, script stops immediately

# Without -o pipefail:
false | true           # Exit code 0 (bug! false failure hidden)

# With -o pipefail:
false | true           # Exit code 1 (failure caught)
```

### Q7: How do you handle errors in Bash?
**Answer:**
```bash
# Method 1: trap (cleanup on error/exit)
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/lockfile
}
trap cleanup EXIT ERR

# Method 2: || for fallback
command_that_might_fail || echo "Command failed, but continuing"

# Method 3: if/else
if ! docker build -t myapp .; then
    echo "Docker build failed!"
    exit 1
fi

# Method 4: Check exit code
docker push myapp:latest
if [[ $? -ne 0 ]]; then
    echo "Push failed!"
    exit 1
fi
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| `set -euo pipefail` | Always use — fail safely |
| `$?` | Exit code of last command (0=success) |
| `$1, $2, $@` | Script arguments |
| `[[ ]]` | Modern test syntax |
| `$(command)` | Command substitution |
| `"$var"` | Always quote variables |
| `local` | Scope variable to function |
| `trap` | Cleanup on exit/error |
| `>&2` | Print to stderr |
| `tee` | Write to file AND stdout |
| Boto3 | AWS SDK for Python |
| requests | Python HTTP library |
| shebang | `#!/bin/bash` first line |

---
