# SCENARIO-BASED Interview Questions & Answers (COMPREHENSIVE)
## Most Frequently Asked Real-World DevOps Scenarios

---

## SCENARIO 1: Production Outage — Website Down (502/503/504)
**Q: Your production website is down. Users report 502 errors. Walk me through your troubleshooting process.**

**Answer — Systematic Approach:**

```
STEP 1: VERIFY & ASSESS (30 seconds)
├── curl -sI https://myapp.com | head -5         (confirm from your end)
├── Check from external: downforeveryoneorjustme.com
├── Check status page / incident channel
└── Determine scope: all users or partial?

STEP 2: CHECK MONITORING DASHBOARDS (1-2 min)
├── Grafana / CloudWatch — look at last 30 min trend
├── What changed? Spike in errors? Traffic surge?
├── Error rate, latency, request count
└── Check if alerts fired — when exactly?

STEP 3: CHECK LOAD BALANCER & TARGETS (1-2 min)
├── aws elbv2 describe-target-health --target-group-arn <arn>
├── How many healthy vs unhealthy targets?
├── If ALL unhealthy → app issue
├── If SOME unhealthy → rolling restart / node issue
└── Check ALB access logs in S3 for error patterns

STEP 4: CHECK APPLICATION LAYER (2-3 min)
├── kubectl get pods -n prod (any CrashLoopBackOff / Error?)
├── kubectl logs <pod> --tail=200 (recent errors)
├── kubectl logs <pod> --previous (if restarted)
├── docker ps -a (if Docker standalone)
├── systemctl status <service>
└── Check application error logs: /var/log/app/error.log

STEP 5: CHECK INFRASTRUCTURE (2-3 min)
├── df -h (DISK FULL is #1 silent killer!)
├── free -h (OOM?)
├── top / htop (CPU 100%?)
├── ss -tlnp (is the port listening?)
├── dig myapp.com (DNS resolving correctly?)
├── curl -v http://localhost:8080/health (app responding locally?)
└── Check Security Groups / NACLs (any recent changes?)

STEP 6: CHECK RECENT CHANGES (1 min)
├── git log --oneline -5 (recent deployments?)
├── kubectl rollout history deployment/myapp
├── AWS CloudTrail — any infra changes?
├── Terraform state — any drift?
└── Was there a config change pushed?

STEP 7: RESOLVE
├── If bad deploy → kubectl rollout undo deployment/myapp
├── If disk full → clean logs, expand volume
├── If OOM → restart + increase memory limits
├── If DB connection issue → check RDS / connection pool
├── If DNS → check Route 53 records
└── If security group → revert the change

STEP 8: COMMUNICATE & DOCUMENT
├── Update #incident Slack channel with timeline
├── Notify stakeholders
├── Write postmortem (blameless)
└── Create action items to prevent recurrence
```

**Key Interview Tip:** Always mention COMMUNICATING with the team — interviewers love this.

---

## SCENARIO 2: High CPU / Memory on Production Server
**Q: You get an alert that CPU is at 95% on a production server. What do you do?**

**Answer:**
```bash
# 1. SSH to the server (or kubectl exec)
ssh prod-server

# 2. Identify the process consuming CPU
top -c                        # Interactive — press P to sort by CPU
ps aux --sort=-%cpu | head 10 # Top 10 CPU consumers

# 3. If it's the application:
#    → Check if it's a traffic spike (scale horizontally)
#    → Check for infinite loops / memory leaks in recent code
#    → Check if it's a specific endpoint (access logs)

# 4. If it's a rogue process:
#    → Identify the process: ls -l /proc/<PID>/exe
#    → Kill if unauthorized: kill -15 <PID> (graceful) or kill -9 <PID>

# 5. If it's disk I/O:
iostat -x 1 5               # Check disk utilization
iotop                        # Which process is doing I/O

# 6. Short-term fix:
#    → Restart the application
#    → Scale out (add more instances via ASG)

# 7. Long-term fix:
#    → Profile the application
#    → Set up Auto Scaling policies
#    → Set resource limits in Kubernetes:
```
```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

---

## SCENARIO 3: Database Connection Errors
**Q: Your application is throwing "too many connections" errors to the database. How do you resolve it?**

**Answer:**
```
DIAGNOSE:
├── Check current connections:
│   MySQL:  SHOW PROCESSLIST; SHOW STATUS LIKE 'Threads_connected';
│   PG:     SELECT count(*) FROM pg_stat_activity;
├── Check max connections:
│   MySQL:  SHOW VARIABLES LIKE 'max_connections';
│   PG:     SHOW max_connections;
├── Identify who's holding connections:
│   SELECT client_addr, count(*) FROM pg_stat_activity GROUP BY client_addr;
└── Check if connections are idle:
    SELECT * FROM pg_stat_activity WHERE state = 'idle';

IMMEDIATE FIX:
├── Kill idle connections:
│   SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle';
├── Increase max_connections (temporary):
│   ALTER SYSTEM SET max_connections = 200; (requires restart for PG)
└── Restart application pods to release connections

LONG-TERM FIX:
├── Implement connection pooling:
│   ├── PgBouncer (PostgreSQL)
│   ├── ProxySQL (MySQL)
│   └── Application-level pooling (HikariCP, SQLAlchemy pool)
├── Configure pool settings in app:
│   ├── pool_size: 10
│   ├── max_overflow: 20
│   └── pool_timeout: 30
├── Set connection timeouts:
│   └── idle connections auto-close after X seconds
├── Right-size your RDS instance
└── Consider read replicas to distribute load
```

---

## SCENARIO 4: Disk Space Full on Production
**Q: Server disk is 100% full. Application is down. What do you do?**

**Answer:**
```bash
# 1. Find what's consuming space
df -h                              # Which mount point is full?
du -sh /* | sort -rh | head 10     # Top directories
du -sh /var/log/* | sort -rh | head 10  # Usually logs!

# 2. Quick space recovery
# Clear old logs (usually the #1 cause)
find /var/log -name "*.gz" -mtime +7 -delete
find /var/log -name "*.log.*" -mtime +7 -delete
journalctl --vacuum-size=100M      # Trim systemd journal

# Truncate large active log files (don't delete — apps hold file handles!)
truncate -s 0 /var/log/large-app.log

# Clean Docker (if Docker server)
docker system prune -af --volumes   # Removes ALL unused resources
docker image prune -a               # Remove unused images

# Clean package manager cache
apt-get clean                       # Debian/Ubuntu
yum clean all                       # RHEL/CentOS

# 3. Find large files
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null

# 4. Check for deleted but open files (hidden space usage!)
lsof +L1 | grep deleted

# 5. PREVENT RECURRENCE:
# → Set up log rotation (logrotate)
# → Set up CloudWatch disk space alarm at 80%
# → Use EBS auto-scaling or monitoring
# → Docker: set log max-size in daemon.json
```
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

---

## SCENARIO 5: Deployment Failed — Rollback Required
**Q: A deployment to production just failed. Users are experiencing errors. How do you rollback?**

**Answer:**

**Kubernetes:**
```bash
# Check rollout status
kubectl rollout status deployment/myapp -n prod

# View rollout history
kubectl rollout history deployment/myapp -n prod

# ROLLBACK to previous version
kubectl rollout undo deployment/myapp -n prod

# Rollback to specific revision
kubectl rollout undo deployment/myapp -n prod --to-revision=3

# Verify rollback
kubectl get pods -n prod -w
kubectl logs -f deployment/myapp -n prod
```

**Docker / ECS:**
```bash
# Update ECS service to previous task definition version
aws ecs update-service \
    --cluster prod-cluster \
    --service myapp-service \
    --task-definition myapp:42    # Previous working version

# Or: Revert Docker image tag
docker pull myapp:v1.2.3-previous
docker tag myapp:v1.2.3-previous myapp:latest
docker push myapp:latest
```

**CI/CD Pipeline Rollback:**
```bash
# Re-run the last successful pipeline
# OR: Revert the Git commit
git revert HEAD
git push origin main
# Pipeline will auto-deploy the reverted code
```

**Blue-Green Deployment Rollback:**
```bash
# Simply switch the load balancer back to the Blue (old) environment
aws elbv2 modify-listener \
    --listener-arn <arn> \
    --default-actions Type=forward,TargetGroupArn=<blue-tg-arn>
```

---

## SCENARIO 6: SSL Certificate Expiring
**Q: You receive an alert that your SSL certificate expires in 3 days. What do you do?**

**Answer:**
```bash
# 1. Check current cert expiry
echo | openssl s_client -connect myapp.com:443 2>/dev/null | openssl x509 -noout -dates

# 2. If using AWS ACM (recommended):
#    → ACM auto-renews certificates for domains validated via DNS
#    → Check ACM console — is validation still working?
aws acm describe-certificate --certificate-arn <arn> \
    --query 'Certificate.[Status,NotAfter]'

# 3. If ACM renewal failed:
#    → Check DNS CNAME validation record still exists
#    → Re-validate if needed

# 4. If using Let's Encrypt:
sudo certbot renew                    # Auto-renew
sudo certbot certificates             # Check status
sudo systemctl reload nginx           # Apply new cert

# 5. If manual certificate:
#    → Generate CSR
#    → Submit to CA
#    → Download new cert
#    → Install on server/ALB
#    → Test with: curl -vI https://myapp.com

# PREVENT RECURRENCE:
# → Use ACM (auto-renews)
# → Set up monitoring for cert expiry (CloudWatch, Prometheus blackbox exporter)
# → Automate with certbot cron job
# → Alert at 30 days, 14 days, 7 days, 3 days
```

---

## SCENARIO 7: Someone Committed Secrets to Git
**Q: AWS access keys were accidentally committed to a public GitHub repository. What's your immediate response?**

**Answer:**
```
MINUTE 0-5 (CRITICAL — Do this NOW):
├── 1. REVOKE the exposed credentials IMMEDIATELY
│       aws iam delete-access-key --user-name <user> --access-key-id <AKIA...>
│       # Or disable first if afraid of breaking things:
│       aws iam update-access-key --status Inactive --access-key-id <AKIA...>
│
├── 2. Generate NEW credentials for legitimate use
│       aws iam create-access-key --user-name <user>
│
└── 3. Check for unauthorized usage
        aws cloudtrail lookup-events \
          --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=<AKIA...> \
          --max-results 50

MINUTE 5-30 (DAMAGE CONTROL):
├── 4. Audit what the key had access to (IAM policy)
├── 5. Check for:
│       → New EC2 instances (crypto mining!)
│       → New IAM users/roles
│       → S3 data exfiltration
│       → Lambda functions
│       → Unusual costs
├── 6. Delete resources created by attacker
└── 7. Rotate ALL other secrets that user accessed

MINUTE 30-60 (CLEANUP GIT):
├── 8. Remove from Git history:
│       # Install BFG Repo Cleaner (faster than filter-branch)
│       bfg --delete-files credentials.txt
│       bfg --replace-text passwords.txt
│       git reflog expire --expire=now --all
│       git gc --prune=now --aggressive
│       git push --force
└── 9. GitHub: Invalidate all sessions

PREVENTION:
├── Install pre-commit hooks: git-secrets, TruffleHog
├── Enable GitHub Secret Scanning (free for public repos)
├── Use IAM Roles instead of access keys
├── Use Secrets Manager / SSM Parameter Store
├── Never store secrets in code or env files
└── Enable AWS GuardDuty for anomaly detection
```

---

## SCENARIO 8: Kubernetes Pod CrashLoopBackOff
**Q: A pod is in CrashLoopBackOff. Walk me through debugging.**

**Answer:**
```bash
# Step 1: Get pod status
kubectl get pods -n prod
# NAME          READY   STATUS             RESTARTS   AGE
# myapp-xyz     0/1     CrashLoopBackOff   5          10m

# Step 2: Describe the pod — READ EVENTS SECTION!
kubectl describe pod myapp-xyz -n prod

# Step 3: Check logs from crashed container
kubectl logs myapp-xyz -n prod --previous   # Previous crashed instance
kubectl logs myapp-xyz -n prod              # Current attempt

# Step 4: Common causes & fixes:

# CAUSE 1: Application error (exit code 1)
# → Fix the application code / configuration
# → Check if config maps / secrets are mounted correctly
kubectl get configmap myapp-config -n prod -o yaml
kubectl get secret myapp-secret -n prod -o yaml

# CAUSE 2: OOMKilled (exit code 137)
kubectl describe pod myapp-xyz -n prod | grep -i oom
# → Increase memory limits:
#   resources.limits.memory: "1Gi"

# CAUSE 3: Liveness probe failing
# → Fix health endpoint or increase probe timeouts:
#   livenessProbe:
#     httpGet:
#       path: /health
#       port: 8080
#     initialDelaySeconds: 30    # Give app time to start
#     periodSeconds: 10
#     failureThreshold: 5

# CAUSE 4: Missing environment variables / secrets
# → Check if referenced ConfigMap/Secret exists
kubectl get cm,secret -n prod

# CAUSE 5: Image issue
# → Wrong image tag / doesn't exist
kubectl describe pod myapp-xyz -n prod | grep Image

# Step 5: Debug interactively
kubectl exec -it myapp-xyz -n prod -- /bin/sh
# Or run a debug container:
kubectl debug -it myapp-xyz -n prod --image=busybox
```

---

## SCENARIO 9: Terraform State Lock / Corrupted State
**Q: You run `terraform plan` and get "Error locking state". What do you do?**

**Answer:**
```bash
# Error message:
# Error locking state: Error acquiring the state lock
# Lock Info:
#   ID:        abcd-1234-efgh
#   Who:       user@hostname
#   Operation: OperationTypeApply

# Step 1: CHECK — Is someone actually running Terraform?
# → Ask the team! Check the "Who" field.
# → If yes, WAIT for them to finish.

# Step 2: If it's a stale lock (previous run crashed):
terraform force-unlock abcd-1234-efgh
# ⚠️ Only do this if you're SURE no one is running terraform!

# Step 3: Check DynamoDB lock table
aws dynamodb scan --table-name terraform-locks
```

**Q: Terraform state is corrupted or deleted. What now?**
```bash
# DON'T PANIC — Infrastructure is still running!
# DO NOT run terraform apply (it will try to recreate everything!)

# If using S3 backend with versioning (you should be!):
# 1. List previous versions
aws s3api list-object-versions \
    --bucket my-tf-state --prefix terraform.tfstate

# 2. Restore previous version
aws s3api get-object \
    --bucket my-tf-state --key terraform.tfstate \
    --version-id "VERSION_ID" terraform.tfstate.restored

# If no backup exists — import resources:
terraform import aws_instance.web i-1234567890abcdef0
terraform import aws_s3_bucket.data my-bucket-name
terraform import aws_vpc.main vpc-0123456789abcdef0
# Then: terraform plan → verify no changes

# PREVENTION:
# → Always use S3 backend with versioning + DynamoDB locking
# → Never modify state manually
# → Use CI/CD for Terraform (avoids concurrent runs)
# → Regular state backups
```

---

## SCENARIO 10: Auto Scaling Not Working
**Q: Auto Scaling is configured but EC2 instances aren't scaling out during traffic spikes. Why?**

**Answer:**
```
CHECK LIST:
1. ASG Configuration:
   aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names myapp-asg
   ├── Is max_size high enough? (If max=2, can't scale beyond 2!)
   ├── Is desired < max?
   └── Are there Availability Zones configured?

2. Scaling Policies:
   aws autoscaling describe-policies --auto-scaling-group-name myapp-asg
   ├── Are scaling policies actually attached?
   ├── What metric? (CPU, request count, custom?)
   ├── What threshold? (Too high = never triggers)
   └── Cooldown period too long? (Default 300s)

3. CloudWatch Alarms:
   aws cloudwatch describe-alarms --alarm-name-prefix myapp
   ├── Is the alarm in ALARM state?
   ├── Correct metric and threshold?
   └── Correct period and evaluation periods?

4. Launch Template:
   ├── Is the AMI still valid / available?
   ├── Is the instance type available in the AZ?
   ├── Security group allows health check port?
   └── IAM instance profile has needed permissions?

5. Target Group Health Checks:
   ├── Health check path correct? (/health vs /)
   ├── Health check passing on new instances?
   └── Correct port configured?

6. Capacity Limits:
   ├── Subnet has available IP addresses?
   ├── AWS service limit for instance type reached?
   └── Check: aws service-quotas list-service-quotas --service-code ec2
```

---

## SCENARIO 11: CI/CD Pipeline Failing
**Q: The CI/CD pipeline keeps failing. How do you troubleshoot?**

**Answer:**
```
BUILD STAGE FAILS:
├── Check build logs (Jenkins console / GitHub Actions logs)
├── Common causes:
│   ├── Dependency download failed (npm install / pip install)
│   │   → Check network, proxy, registry URL
│   │   → Use lock files (package-lock.json, Pipfile.lock)
│   ├── Docker build failed
│   │   → Dockerfile syntax error
│   │   → Base image pull failed (auth / rate limit)
│   │   → Multi-stage build referencing wrong stage
│   ├── Unit test failures
│   │   → Run tests locally: reproduce error
│   │   → Check test environment variables
│   └── Out of disk space on build agent
│       → Clean workspace, use ephemeral agents

DEPLOY STAGE FAILS:
├── Common causes:
│   ├── Authentication / permissions failed
│   │   → Check IAM role / service account
│   │   → Token or credentials expired
│   ├── Image not found in registry
│   │   → Verify image was pushed in build stage
│   │   → Check image tag matches
│   ├── Kubernetes manifest error
│   │   → kubectl apply --dry-run=client -f manifest.yaml
│   ├── Health check timeout
│   │   → App takes too long to start
│   │   → Increase initialDelaySeconds
│   └── Insufficient cluster resources
│       → kubectl describe nodes (check allocatable)

FLAKY PIPELINES (intermittent failures):
├── Race conditions in tests
├── External dependency timeouts
├── Resource contention on shared agents
└── Fix: retries, dedicated agents, containerized builds
```

---

## SCENARIO 12: Migrate Monolith to Microservices
**Q: Your team is tasked with breaking a monolith into microservices. How would you approach this from a DevOps perspective?**

**Answer:**
```
Architecture Evolution:
┌─────────────┐         ┌─────┐ ┌─────┐ ┌─────┐
│  MONOLITH   │  ──→    │Auth │ │Cart │ │Order│
│ ┌─────────┐ │         │ API │ │ API │ │ API │
│ │ Auth    │ │         └──┬──┘ └──┬──┘ └──┬──┘
│ │ Cart    │ │            │       │       │
│ │ Orders  │ │         ┌──┴───────┴───────┴──┐
│ │ Payment │ │         │    Message Queue     │
│ └─────────┘ │         │    (SQS / Kafka)     │
│ One DB      │         └─────────────────────┘
└─────────────┘         Each service → own DB

DEVOPS APPROACH — STRANGLER FIG PATTERN:
├── Don't rewrite everything at once!
├── Extract one service at a time
├── Route traffic gradually: monolith → microservice
├── Use API Gateway for routing
└── Keep monolith running until all services extracted

INFRASTRUCTURE REQUIREMENTS:
├── Kubernetes cluster (EKS) — orchestrate services
├── Container registry (ECR) — store images
├── Service mesh (Istio/Linkerd) — service-to-service comms
├── API Gateway — external traffic routing
├── Message queue (SQS/Kafka) — async communication
├── Centralized logging (ELK) — correlate across services
├── Distributed tracing (Jaeger/X-Ray) — follow requests
└── Separate CI/CD pipeline per service

KEY DEVOPS PRINCIPLES:
├── Each service independently deployable
├── Each service has its own database
├── Correlation IDs across all service logs
├── Circuit breakers for resilience
├── API versioning for backward compatibility
└── Automated integration testing between services
```

---

## SCENARIO 13: DNS Not Resolving After Change
**Q: You updated a DNS record in Route 53 but users still see the old IP. Why?**

**Answer:**
```
REASONS:
1. TTL (Time To Live) — DNS records are CACHED!
   └── If TTL=3600 (1 hour), old record cached for up to 1 hour

2. Client-side DNS cache:
   └── Browser, OS, and ISP all cache DNS

3. Route 53 propagation:
   └── Changes within AWS propagate in ~60 seconds
   └── But downstream caches respect original TTL

VERIFY:
   dig myapp.com @8.8.8.8        # Google DNS
   dig myapp.com @1.1.1.1        # Cloudflare DNS
   dig myapp.com @ns-xxx.awsdns-xx.com  # Authoritative

FIX / BEST PRACTICES:
├── Lower TTL BEFORE making changes:
│   1. Set TTL to 60 seconds (24 hours before change)
│   2. Wait for old TTL to expire
│   3. Make the DNS change
│   4. Verify propagation
│   5. After confirmed, raise TTL back to 3600
├── Flush local DNS cache
└── For zero-downtime migration:
    → Run app on BOTH old and new server
    → Change DNS → Wait for TTL → Decommission old
```

---

## SCENARIO 14: Container Image Vulnerability Found
**Q: A scan reveals a critical CVE in your production container image. What do you do?**

**Answer:**
```
STEP 1: ASSESS SEVERITY
├── CVSS score? (Critical ≥ 9.0, High ≥ 7.0)
├── Is the vulnerable component exposed / exploitable?
├── Which images/services are affected?
└── Run: trivy image myapp:latest

STEP 2: FIX
├── Update base image:
│   FROM python:3.11-slim    # Patched version
├── Update specific package:
│   RUN apt-get update && apt-get upgrade -y libssl3
├── Rebuild + push + re-scan:
│   docker build -t myapp:v1.2.4-patched .
│   trivy image --exit-code 1 --severity CRITICAL myapp:v1.2.4-patched
└── Deploy patched image to production

STEP 3: PREVENT
├── Image scanning in CI/CD (fail build on CRITICAL):
│   trivy image --exit-code 1 --severity CRITICAL $IMAGE
├── Use minimal base images (alpine, distroless)
├── Enable ECR image scanning
├── Automated alerts for new CVEs
└── Weekly/monthly base image updates
```

---

## SCENARIO 15: Multi-Region Disaster Recovery
**Q: How would you design a disaster recovery strategy for a critical application?**

**Answer:**
```
DR STRATEGIES (by RTO/RPO):
┌──────────────┬──────────┬──────────┬─────────┐
│ Strategy     │ RTO      │ RPO      │ Cost    │
├──────────────┼──────────┼──────────┼─────────┤
│ Backup/Restor│ Hours    │ Hours    │ $       │
│ Pilot Light  │ 10-30min │ Minutes  │ $$      │
│ Warm Standby │ Minutes  │ Seconds  │ $$$     │
│ Active-Active│ ~Zero    │ ~Zero    │ $$$$    │
└──────────────┴──────────┴──────────┴─────────┘

RTO = Recovery Time Objective (how fast to recover)
RPO = Recovery Point Objective (max data loss)

ACTIVE-ACTIVE SETUP:
┌─────────────────┐          ┌─────────────────┐
│   US-EAST-1     │          │   EU-WEST-1     │
│    ALB + ECS    │◄────────►│    ALB + ECS    │
│  RDS (Primary)  │  Repl.   │  RDS (Replica)  │
└────────┬────────┘          └────────┬────────┘
         └──── Route 53 (Failover Routing) ────┘

KEY COMPONENTS:
├── Route 53 health checks + failover routing
├── RDS cross-region read replicas / Aurora Global
├── S3 Cross-Region Replication (CRR)
├── Infrastructure as Code (deploy to any region)
├── Regular DR drills (quarterly)
└── Automated runbooks for failover
```

---

## SCENARIO 16: Zero-Downtime Deployment
**Q: How do you ensure zero downtime during deployments?**

**Answer:**
```
STRATEGIES:

1. ROLLING UPDATE (K8s default):
   [v1] [v1] [v1] [v1]
   [v2] [v1] [v1] [v1]
   [v2] [v2] [v2] [v2]  ← Gradual replacement
   
   strategy:
     type: RollingUpdate
     rollingUpdate:
       maxSurge: 1            # Extra pod during update
       maxUnavailable: 0      # Never below desired count

2. BLUE-GREEN:
   Blue (v1) ← LB points here
   Green (v2) ← Deploy + test
   Switch LB → Green          ← Instant cut
   
3. CANARY:
   90% → v1 | 10% → v2       ← Test on small traffic
   Monitor → gradually increase → 100% v2

REQUIREMENTS FOR ZERO DOWNTIME:
├── Readiness + Liveness probes configured
├── Graceful shutdown (handle SIGTERM, drain connections)
├── Database backward-compatible migrations
│   → Add columns BEFORE using them
│   → Never rename/drop columns in same deploy
├── Connection draining on load balancer (30-300s)
├── Pod Disruption Budgets:
│   minAvailable: 2          # Always keep 2 running
└── Pre-stop hooks:
    lifecycle:
      preStop:
        exec:
          command: ["sh", "-c", "sleep 15"]
```

---

## SCENARIO 17: Set Up Monitoring from Scratch
**Q: You join a new company and there's no monitoring. How do you set it up?**

**Answer:**
```
PHASE 1: ESSENTIALS (Week 1)
├── CloudWatch agent on all servers (CPU, mem, disk)
├── Health check endpoints (/health on every service)
├── Uptime monitoring (Route53 health checks / external)
├── Alerts to Slack:
│   → Server down, CPU > 80%, Disk > 85%, 5xx > 5%
└── Basic CloudWatch / Grafana dashboard

PHASE 2: APPLICATION (Week 2-3)
├── Centralized logging (ELK Stack or CloudWatch Logs)
├── Prometheus + exporters for metrics
├── Grafana dashboards per service
└── AlertManager rules

PHASE 3: ADVANCED (Month 2+)
├── Distributed tracing (Jaeger / X-Ray)
├── SLO/SLI tracking
├── Synthetic monitoring
├── Cost monitoring
└── Security monitoring (GuardDuty)

KEY FRAMEWORKS:
├── USE Method (infrastructure):
│   Utilization, Saturation, Errors
└── RED Method (services):
    Rate, Errors, Duration
```

---

## SCENARIO 18: AWS Bill Jumped 40%
**Q: Your AWS monthly bill jumped significantly. How do you investigate and reduce costs?**

**Answer:**
```bash
# 1. AWS Cost Explorer — Find the spike
#    → Filter by Service, Region, Tag
#    → Compare month-over-month

# 2. COMMON CULPRITS:
#    NAT Gateway data transfer (very expensive!)
#    Unattached EBS volumes
#    Idle/oversized EC2 instances
#    Old snapshots and unused AMIs
#    Forgotten dev/test environments running 24/7
#    Unused Elastic IPs ($3.6/month each!)

# 3. QUICK FIND SCRIPT:
# Unattached volumes
aws ec2 describe-volumes --filters Name=status,Values=available \
    --query 'Volumes[*].[VolumeId,Size]' --output table

# Unused Elastic IPs
aws ec2 describe-addresses \
    --query 'Addresses[?AssociationId==null].[PublicIp]' --output table

# Stopped instances (still paying for EBS)
aws ec2 describe-instances \
    --filters Name=instance-state-name,Values=stopped \
    --query 'Reservations[*].Instances[*].[InstanceId,Tags[?Key==`Name`].Value|[0]]' --output table

# 4. OPTIMIZATION:
# → Right-size (AWS Compute Optimizer)
# → Reserved Instances / Savings Plans (30-72% off)
# → Spot for fault-tolerant workloads (90% off)
# → Graviton (ARM) instances (20% cheaper)
# → S3 lifecycle → Glacier
# → gp3 over gp2 (20% cheaper)
# → Schedule dev/test shutdown (nights/weekends)
# → Set AWS Budgets with alerts
# → Mandatory tagging policy
```

---

## QUICK SCENARIO RESPONSE FRAMEWORK

**For ANY troubleshooting scenario:**
```
1. VERIFY    → Confirm it's real
2. SCOPE     → How bad? Who's affected?
3. DIAGNOSE  → Logs, metrics, recent changes
4. FIX       → Immediate fix or rollback
5. COMMUNICATE → Update team + stakeholders
6. PREVENT   → Postmortem + action items
```

| Scenario | First Command | Key Investigation |
|----------|--------------|-------------------|
| **Site Down** | `curl -I https://myapp.com` | LB targets, app logs, recent deploys |
| **High CPU** | `top -c` | Process ID, scale or restart |
| **Disk Full** | `df -h && du -sh /*` | Logs, Docker images, cleanup |
| **DB Overload** | `SHOW PROCESSLIST` | Connections, slow queries, pooling |
| **Pod Crash** | `kubectl describe pod` + `logs --previous` | Exit code, events, OOM |
| **DNS Issue** | `dig myapp.com @8.8.8.8` | TTL, propagation, record |
| **Deploy Fail** | `kubectl rollout undo` | Rollback + check pipeline |
| **Creds Leaked** | `aws iam delete-access-key` | Revoke → CloudTrail → clean Git |
| **State Lock** | `terraform force-unlock` | Confirm no one else running |
| **SSL Expiry** | `openssl s_client -connect :443` | ACM renewal, certbot |
| **Scaling Fail** | `describe-auto-scaling-groups` | max_size, policies, alarms |
| **Pipeline Fail** | Check build/deploy logs | Auth, images, resources |

---
