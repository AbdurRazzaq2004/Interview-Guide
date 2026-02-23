# ADVANCED TECHNICAL Questions — Corporate / Production-Level Experience
## Questions That Show You've Worked in Real Enterprise Environments

---

> These questions go beyond textbook answers. They test whether you've actually
> worked in production, handled real incidents, and understand how things work
> at scale in a corporate environment.

---

## SECTION 1: INFRASTRUCTURE & ARCHITECTURE

### Q1: How do you design a highly available architecture on AWS?
**Answer:**
```
Production-Grade HA Architecture:

                    ┌──────────────┐
                    │   Route 53   │ ← DNS failover + health checks
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │  CloudFront  │ ← CDN, DDoS protection, caching
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │     WAF      │ ← Web Application Firewall
                    └──────┬───────┘
                           │
               ┌───────────┴───────────┐
               │    ALB (Multi-AZ)     │ ← Application Load Balancer
               └───┬───────────────┬───┘
                   │               │
            ┌──────┴──────┐ ┌─────┴───────┐
            │   AZ-1a     │ │    AZ-1b    │
            │ ┌─────────┐ │ │ ┌─────────┐ │
            │ │ EKS/ECS │ │ │ │ EKS/ECS │ │
            │ │ Pods    │ │ │ │ Pods    │ │
            │ └─────────┘ │ │ └─────────┘ │
            │  Private     │ │  Private    │
            │  Subnet      │ │  Subnet     │
            └──────┬──────┘ └──────┬──────┘
                   │               │
            ┌──────┴───────────────┴──────┐
            │  RDS Multi-AZ (Primary +    │
            │  Standby + Read Replicas)   │
            │  ElastiCache Multi-AZ       │
            └─────────────────────────────┘

KEY HA PRINCIPLES:
├── Multi-AZ deployment (minimum 2 AZs, prefer 3)
├── No single point of failure
├── Auto Scaling Groups (min 2, desired 3-4)
├── RDS Multi-AZ with automatic failover
├── ElastiCache with replication
├── S3 for static assets (11 9's durability)
├── Health checks at every layer
├── Connection draining on deregistration
├── Circuit breakers between services
└── Chaos engineering to test resilience
```

---

### Q2: Explain how you manage multiple AWS accounts in an enterprise.
**Answer:**
```
AWS ORGANIZATIONS STRUCTURE:

Root (Management Account)
├── OU: Security
│   ├── Security-Audit Account (read-only cross-account)
│   └── Log Archive Account (centralized CloudTrail/Config)
│
├── OU: Infrastructure
│   ├── Networking Account (Transit Gateway, VPC, DNS)
│   └── Shared Services Account (CI/CD, artifact repos)
│
├── OU: Workloads
│   ├── OU: Production
│   │   ├── App1-Prod Account
│   │   └── App2-Prod Account
│   ├── OU: Staging
│   │   ├── App1-Staging Account
│   │   └── App2-Staging Account
│   └── OU: Development
│       ├── App1-Dev Account
│       └── App2-Dev Account
│
└── OU: Sandbox
    └── Developer Playground Accounts

KEY ENTERPRISE PRACTICES:

1. SCPs (Service Control Policies) — Guardrails:
   ├── Deny: Leaving the AWS Organization
   ├── Deny: Disabling CloudTrail
   ├── Deny: Creating resources outside approved regions
   ├── Deny: Using non-approved instance types in prod
   └── Deny: Public S3 buckets in prod

2. Cross-Account Access:
   ├── IAM Roles with AssumeRole (not access keys!)
   ├── AWS SSO / Identity Center for human access
   └── Resource-based policies for cross-account S3, KMS

3. Networking:
   ├── Transit Gateway for hub-and-spoke connectivity
   ├── Centralized VPC Endpoints (save NAT costs)
   ├── Shared VPC for common services
   └── PrivateLink for service-to-service

4. Centralized Logging:
   ├── CloudTrail → S3 in Log Archive account
   ├── VPC Flow Logs → centralized
   ├── Config → aggregated across all accounts
   └── GuardDuty → delegated admin in Security account

5. Account Provisioning:
   └── AWS Control Tower + Account Factory for Terraform (AFT)
```

---

### Q3: How do you handle network design in a production VPC?
**Answer:**
```
PRODUCTION VPC DESIGN:

VPC: 10.0.0.0/16 (65,536 IPs)
├── Public Subnets (ALB, NAT Gateway, Bastion)
│   ├── 10.0.1.0/24 (AZ-a) — 256 IPs
│   ├── 10.0.2.0/24 (AZ-b) — 256 IPs
│   └── 10.0.3.0/24 (AZ-c) — 256 IPs
│
├── Private Subnets (Application — EKS/ECS)
│   ├── 10.0.10.0/24 (AZ-a)
│   ├── 10.0.11.0/24 (AZ-b)
│   └── 10.0.12.0/24 (AZ-c)
│
├── Data Subnets (RDS, ElastiCache — no internet)
│   ├── 10.0.20.0/24 (AZ-a)
│   ├── 10.0.21.0/24 (AZ-b)
│   └── 10.0.22.0/24 (AZ-c)
│
└── Management Subnets (optional: VPN, monitoring)
    ├── 10.0.30.0/24 (AZ-a)
    └── 10.0.31.0/24 (AZ-b)

ROUTING:
├── Public subnets → Internet Gateway
├── Private subnets → NAT Gateway (in public subnet)
├── Data subnets → NO internet route
└── VPC Endpoints for S3, DynamoDB, ECR, etc. (save NAT costs!)

SECURITY LAYERS:
├── NACLs: Stateless, subnet-level, deny rules for known bad IPs
├── Security Groups: Stateful, instance-level, allow rules only
│   ├── ALB-SG: Allow 80/443 from 0.0.0.0/0
│   ├── App-SG: Allow 8080 from ALB-SG only
│   ├── DB-SG: Allow 5432 from App-SG only
│   └── No SG allows 0.0.0.0/0 on SSH (use SSM Session Manager!)
└── VPC Flow Logs → CloudWatch / S3 for audit

BEST PRACTICES:
├── Use /24 subnets minimum (256 IPs, minus 5 reserved by AWS)
├── Plan IP space for growth (don't use /28 and run out)
├── Use VPC Endpoints to avoid NAT Gateway costs
├── Use SSM Session Manager instead of bastion hosts
├── Tag everything: Environment, Team, Purpose
└── Use Terraform modules for consistent VPC creation
```

---

### Q4: What is Infrastructure as Code maturity in an enterprise?
**Answer:**
```
IaC MATURITY LEVELS:

Level 1: MANUAL (No IaC)
├── AWS Console clicks
├── Undocumented, unreproducible
└── "Don't touch that server, nobody knows how it was set up"

Level 2: BASIC SCRIPTS
├── Bash scripts / AWS CLI
├── Version controlled but fragile
└── Hard to maintain

Level 3: DECLARATIVE IaC
├── Terraform / CloudFormation
├── State management
├── Repeatable environments
└── Code review for infra changes

Level 4: MODULAR IaC            ← This is corporate level
├── Reusable Terraform modules
├── Module registry (public + private)
├── Standardized patterns:
│   module "vpc" {
│     source  = "app.terraform.io/company/vpc/aws"
│     version = "3.2.1"
│     environment = "production"
│   }
├── Blast radius control (small state files per component)
├── Policy as Code (OPA / Sentinel / Checkov)
└── Automated testing (terratest, kitchen-terraform)

Level 5: PLATFORM ENGINEERING   ← Enterprise goal
├── Self-service portal for developers
├── Golden paths / templates
├── Backstage / Internal Developer Platform
├── Automated compliance checking
├── GitOps for infrastructure (ArgoCD + Terraform)
└── Everything is API-driven

ENTERPRISE TERRAFORM STRUCTURE:
terraform/
├── modules/               # Reusable modules
│   ├── vpc/
│   ├── ecs-service/
│   ├── rds/
│   └── monitoring/
├── environments/
│   ├── dev/
│   │   ├── main.tf       # Uses modules
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── production/
├── global/                # Cross-environment (IAM, DNS)
└── .github/workflows/
    └── terraform.yml      # CI/CD for Terraform
```

---

## SECTION 2: KUBERNETES — PRODUCTION LEVEL

### Q5: How do you manage Kubernetes in production? What's different from dev?
**Answer:**
```
PRODUCTION KUBERNETES CHECKLIST:

1. CLUSTER SETUP:
├── Managed K8s (EKS/GKE) — don't manage control plane yourself
├── Private API endpoint (not public-facing!)
├── Multi-AZ node groups (minimum 3 AZs)
├── Separate node groups for different workloads:
│   ├── system: CoreDNS, monitoring agents
│   ├── application: app pods
│   └── spot: batch jobs, dev workloads

2. RESOURCE MANAGEMENT (Critical!):
├── ALWAYS set requests AND limits:
    resources:
      requests:        # Scheduler uses this for placement
        cpu: "250m"
        memory: "256Mi"
      limits:          # Hard cap, OOMKill if exceeded
        cpu: "500m"
        memory: "512Mi"
├── LimitRanges per namespace (enforce defaults)
├── ResourceQuotas per namespace (prevent noisy neighbors)
└── Pod Disruption Budgets (PDBs) for HA

3. SECURITY:
├── RBAC: Least privilege per team/service
├── Network Policies: Default deny, explicit allow
├── Pod Security Standards: Restricted profile
├── No containers running as root
├── Read-only root filesystem
├── Service accounts with minimal permissions
├── Secrets encrypted at rest (KMS)
├── Image scanning in CI/CD
└── OPA/Kyverno for policy enforcement

4. OBSERVABILITY:
├── Prometheus + Grafana (metrics)
├── ELK / Loki (logging)
├── Jaeger / X-Ray (tracing)
├── kube-state-metrics
├── metrics-server
├── Alert on: pod restarts, OOM kills, node NotReady, PVC usage
└── Dashboards: cluster overview, per-namespace, per-service

5. NETWORKING:
├── Ingress Controller (NGINX / ALB)
├── TLS termination at ingress
├── Service Mesh (Istio) for mTLS between services
├── DNS: CoreDNS tuning for large clusters
└── Network Policies (Calico/Cilium)

6. DEPLOYMENT PRACTICES:
├── GitOps (ArgoCD / Flux)
├── Helm charts with values per environment
├── Rolling updates with readiness probes
├── Canary deployments for critical services
├── Automated rollback on failure
└── Separate namespaces per team/service
```

---

### Q6: What are Kubernetes Network Policies and why are they important?
**Answer:**
```yaml
# Default: ALL pods can talk to ALL pods (dangerous in prod!)

# Step 1: Default deny all ingress in namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production
spec:
  podSelector: {}       # Applies to ALL pods
  policyTypes:
    - Ingress           # Deny all incoming traffic

---
# Step 2: Allow specific traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend       # Apply to backend pods
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend   # Only allow from frontend
      ports:
        - protocol: TCP
          port: 8080

# WHY THIS MATTERS in enterprise:
# → Compliance (PCI DSS requires network segmentation)
# → Blast radius control (compromised pod can't reach others)
# → Micro-segmentation between services
# → Audit requirement: explicit traffic rules
```

---

## SECTION 3: CI/CD — ENTERPRISE LEVEL

### Q7: What does a production-grade CI/CD pipeline look like?
**Answer:**
```
ENTERPRISE CI/CD PIPELINE:

┌──────────────────────────────────────────────────────────────────┐
│                    PRODUCTION PIPELINE                            │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. CODE COMMIT (Developer pushes to feature branch)             │
│     │                                                            │
│  2. PRE-COMMIT HOOKS                                            │
│     ├── Linting (eslint, pylint, hadolint for Dockerfile)       │
│     ├── Secret scanning (git-secrets, TruffleHog)               │
│     └── Commit message format (conventional commits)            │
│     │                                                            │
│  3. PULL REQUEST OPENED                                         │
│     │                                                            │
│  4. CI PIPELINE (Automated)                                     │
│     ├── Build application                                       │
│     ├── Run unit tests (coverage > 80%)                         │
│     ├── Run integration tests                                   │
│     ├── SAST scan (SonarQube / Snyk Code)                      │
│     ├── Dependency scan (Snyk / Dependabot)                     │
│     ├── Build Docker image                                      │
│     ├── Scan Docker image (Trivy — fail on CRITICAL)           │
│     ├── Push to ECR (tagged with commit SHA)                    │
│     └── Run contract tests (API compatibility)                  │
│     │                                                            │
│  5. CODE REVIEW (Human)                                         │
│     ├── Minimum 2 approvals required                            │
│     └── CODEOWNERS file for auto-assignment                     │
│     │                                                            │
│  6. MERGE TO MAIN                                               │
│     │                                                            │
│  7. CD PIPELINE — STAGING                                       │
│     ├── Deploy to staging (automatic)                           │
│     ├── Run smoke tests                                         │
│     ├── Run E2E tests                                           │
│     ├── Performance test (k6 baseline comparison)               │
│     └── DAST scan (OWASP ZAP)                                  │
│     │                                                            │
│  8. APPROVAL GATE (Manual for production)                       │
│     ├── Change request ticket created automatically             │
│     ├── Manager / Tech Lead approval                            │
│     └── Deployment window check                                 │
│     │                                                            │
│  9. CD PIPELINE — PRODUCTION                                    │
│     ├── Canary deployment (10% traffic)                         │
│     ├── Monitor error rate for 15 min                           │
│     ├── Automated rollback if error rate > threshold            │
│     ├── Progressive rollout (25% → 50% → 100%)                 │
│     └── Post-deploy smoke tests                                 │
│     │                                                            │
│  10. POST-DEPLOY                                                │
│      ├── Tag release in Git                                     │
│      ├── Update changelog                                       │
│      ├── Notify Slack #deployments channel                      │
│      └── Update deployment dashboard                            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**GitHub Actions Example (Enterprise):**
```yaml
name: Production Pipeline
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  ECR_REGISTRY: 123456789.dkr.ecr.us-east-1.amazonaws.com
  IMAGE_NAME: myapp

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: |
          pip install -r requirements.txt
          pytest --cov=app --cov-fail-under=80

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: SAST Scan
        uses: snyk/actions/python@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      - name: Secret Scan
        uses: trufflesecurity/trufflehog@main

  build-and-push:
    needs: [test, security-scan]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Login to ECR
        uses: aws-actions/amazon-ecr-login@v2
      - name: Build + Scan + Push
        run: |
          docker build -t $ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }} .
          trivy image --exit-code 1 --severity CRITICAL \
            $ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }}
          docker push $ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }}

  deploy-staging:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Deploy to EKS Staging
        run: |
          kubectl set image deployment/myapp \
            myapp=$ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }} \
            -n staging
          kubectl rollout status deployment/myapp -n staging --timeout=300s

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production     # Requires manual approval
    steps:
      - name: Deploy to EKS Production (Canary)
        run: |
          kubectl set image deployment/myapp \
            myapp=$ECR_REGISTRY/$IMAGE_NAME:${{ github.sha }} \
            -n production
          kubectl rollout status deployment/myapp -n production --timeout=600s
```

---

### Q8: How do you manage configurations across multiple environments?
**Answer:**
```
ENVIRONMENT MANAGEMENT STRATEGIES:

1. TERRAFORM — Per-environment tfvars:
   environments/
   ├── dev.tfvars        (instance_type = "t3.micro", min_size = 1)
   ├── staging.tfvars    (instance_type = "t3.small", min_size = 2)
   └── prod.tfvars       (instance_type = "t3.large", min_size = 3)
   
   terraform apply -var-file=environments/prod.tfvars

2. KUBERNETES — Kustomize overlays:
   k8s/
   ├── base/
   │   ├── deployment.yaml
   │   ├── service.yaml
   │   └── kustomization.yaml
   ├── overlays/
   │   ├── dev/
   │   │   ├── kustomization.yaml
   │   │   └── patch-replicas.yaml     # replicas: 1
   │   ├── staging/
   │   │   ├── kustomization.yaml
   │   │   └── patch-replicas.yaml     # replicas: 2
   │   └── production/
   │       ├── kustomization.yaml
   │       └── patch-replicas.yaml     # replicas: 4

3. HELM — Values per environment:
   helm upgrade myapp ./chart \
     -f values.yaml \
     -f values-production.yaml \
     --set image.tag=$GIT_SHA

4. APPLICATION CONFIG:
   ├── Secrets → AWS Secrets Manager / SSM Parameter Store
   ├── Feature flags → LaunchDarkly / AWS AppConfig
   └── Config → ConfigMaps (non-sensitive) per namespace

GOLDEN RULE: Same artifact, different config
   → Build image ONCE
   → Deploy same image to dev/staging/prod
   → Only config changes between environments
```

---

## SECTION 4: OPERATIONS & ON-CALL

### Q9: How do you handle on-call and incident management?
**Answer:**
```
INCIDENT MANAGEMENT PROCESS:

1. ALERT FIRES
   PagerDuty / Opsgenie → pages on-call engineer

2. ACKNOWLEDGE (within 5 min)
   ├── Acknowledge in PagerDuty
   └── Join #incident-<number> Slack channel

3. TRIAGE (Determine severity)
   ├── SEV1: Complete outage, customer-facing
   ├── SEV2: Degraded service, partial impact
   ├── SEV3: Minor issue, no customer impact
   └── SEV4: Cosmetic / low priority

4. INVESTIGATE (Follow runbooks!)
   ├── Check dashboards
   ├── Check recent deploys
   ├── Follow runbook for this alert type
   └── Escalate if beyond your expertise

5. COMMUNICATE (Every 15-30 min)
   ├── Update status page
   ├── Update Slack channel with findings
   └── If SEV1: Bridge call with stakeholders

6. RESOLVE
   ├── Apply fix / rollback
   ├── Verify metrics return to normal
   └── Update status page

7. POSTMORTEM (within 48 hours)
   ├── Timeline of events
   ├── Root cause (5 Whys analysis)
   ├── What went well
   ├── What went wrong
   ├── Action items with owners and deadlines
   └── BLAMELESS — focus on systems, not people

RUNBOOK EXAMPLE (High CPU Alert):
┌────────────────────────────────────────────┐
│ Alert: prod-web CPU > 90% for 5 min       │
│                                            │
│ Step 1: Check if traffic spike             │
│   → Grafana: requests/sec dashboard       │
│   → If traffic 5x normal → check for DDoS │
│                                            │
│ Step 2: Check top processes                │
│   → ssh prod-web: top -c                  │
│   → If app process → check recent deploy  │
│                                            │
│ Step 3: Scale if needed                    │
│   → ASG: increase desired count           │
│   → Or: kubectl scale deployment myapp    │
│     --replicas=6                          │
│                                            │
│ Step 4: If caused by deploy → rollback    │
│   → kubectl rollout undo deployment/myapp │
│                                            │
│ Escalation: If unresolved after 30 min    │
│   → Page senior engineer: @oncall-senior  │
└────────────────────────────────────────────┘
```

---

### Q10: What are SLOs, SLIs, and SLAs? How do you use them?
**Answer:**
```
SLA (Service Level Agreement):
  → Contract with CUSTOMERS — business commitment
  → "We guarantee 99.9% uptime" (monetary penalty if breached)
  → 99.9% = 8.76 hours downtime/year

SLO (Service Level Objective):
  → INTERNAL target — stricter than SLA
  → "We aim for 99.95% uptime" (tighter than customer SLA)
  → Gives you error budget before SLA breach

SLI (Service Level Indicator):
  → MEASURED METRIC that feeds into SLO
  → Actual numbers from monitoring

EXAMPLE:
┌──────────────────────────────────────────────────┐
│ Service: Payment API                              │
│                                                   │
│ SLA (customer promise):                           │
│   99.9% availability = 43.8 min downtime/month   │
│                                                   │
│ SLO (internal target):                            │
│   99.95% availability = 21.9 min downtime/month  │
│   p99 latency < 500ms                            │
│   Error rate < 0.1%                              │
│                                                   │
│ SLIs (what we measure):                           │
│   Availability = successful requests / total      │
│   Latency = histogram of response times           │
│   Error rate = 5xx responses / total responses    │
│                                                   │
│ Error Budget:                                     │
│   100% - 99.95% = 0.05% = 21.9 min/month        │
│   Used 10 min this month → 11.9 min remaining    │
│                                                   │
│ If error budget exhausted:                        │
│   → Freeze feature releases                      │
│   → Focus on reliability work                    │
│   → No risky deployments until budget recovers   │
└──────────────────────────────────────────────────┘

UPTIME TABLE:
│ Uptime   │ Downtime/year │ Downtime/month │
│ 99%      │ 3.65 days     │ 7.3 hours      │
│ 99.9%    │ 8.76 hours    │ 43.8 min       │
│ 99.95%   │ 4.38 hours    │ 21.9 min       │
│ 99.99%   │ 52.6 min      │ 4.38 min       │
│ 99.999%  │ 5.26 min      │ 26.3 sec       │
```

---

## SECTION 5: SECURITY — ENTERPRISE LEVEL

### Q11: How do you implement security in a Kubernetes cluster?
**Answer:**
```yaml
# 1. Pod Security — Don't run as root!
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL

# 2. RBAC — Least privilege per team
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: team-alpha
  name: developer-role
rules:
  - apiGroups: ["", "apps"]
    resources: ["pods", "deployments", "services"]
    verbs: ["get", "list", "watch"]   # Read-only!
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]                    # Can view logs

# 3. Network Policies — Default deny + explicit allow
# 4. Image policies — Only allow from approved registries
# 5. Secrets — Encrypt at rest with KMS, use External Secrets Operator
# 6. Audit logging — Enable K8s audit logs → ship to SIEM
# 7. Runtime security — Falco for anomaly detection
# 8. Admission controllers — OPA/Kyverno to enforce policies
```

---

### Q12: How do you handle compliance requirements (SOC2/PCI/HIPAA) as a DevOps engineer?
**Answer:**
```
YOUR ROLE IN COMPLIANCE:

1. ACCESS CONTROL
   ├── MFA enforced on all accounts
   ├── SSO via identity provider (Okta, Azure AD)
   ├── Least privilege IAM policies
   ├── Regular access reviews (quarterly)
   └── Break-glass procedure for emergency access

2. AUDIT LOGGING (Everything!)
   ├── AWS CloudTrail → all API calls logged
   ├── VPC Flow Logs → network traffic
   ├── S3 access logs → data access
   ├── K8s audit logs → cluster operations
   ├── Application logs (who did what, when)
   └── Log retention: 1 year minimum (PCI), 7 years (SOC2)

3. ENCRYPTION
   ├── At rest: KMS for EBS, S3, RDS, Secrets Manager
   ├── In transit: TLS 1.2+ everywhere
   ├── Key rotation: Automatic via KMS
   └── Certificate management: ACM

4. CHANGE MANAGEMENT
   ├── All changes through CI/CD (no manual changes!)
   ├── Pull request reviews with approval
   ├── Deployment audit trail
   ├── Rollback capability
   └── Change Advisory Board (CAB) for production

5. VULNERABILITY MANAGEMENT
   ├── Weekly vulnerability scans
   ├── Critical CVEs patched within 24 hours
   ├── Container image scanning in CI/CD
   ├── AWS Inspector for host scanning
   └── Penetration testing annually

6. TOOLS FOR COMPLIANCE:
   ├── AWS Security Hub — compliance dashboard
   ├── AWS Config Rules — continuous compliance
   ├── Checkov / tfsec — IaC compliance scanning
   ├── CIS Benchmarks — configuration standards
   └── Prowler — AWS security assessment
```

---

## SECTION 6: ADVANCED TROUBLESHOOTING

### Q13: An application works locally but not in Kubernetes. How do you debug?
**Answer:**
```bash
# SYSTEMATIC APPROACH:

# 1. Check if pod is running
kubectl get pods -n myapp -o wide
# → Note the IP address and node

# 2. Check pod events
kubectl describe pod <pod> -n myapp
# → Look at Events section for pull/scheduling/probe errors

# 3. Check logs
kubectl logs <pod> -n myapp -f
# → Application startup errors?

# 4. Check if app responds inside the pod
kubectl exec -it <pod> -n myapp -- curl localhost:8080/health
# → If this works, issue is networking/service, not the app

# 5. Check Service
kubectl get svc -n myapp
kubectl describe svc myapp-service -n myapp
# → Are there endpoints?
kubectl get endpoints myapp-service -n myapp
# → Empty endpoints = selector doesn't match pod labels!

# 6. Check DNS resolution
kubectl exec -it <pod> -n myapp -- nslookup myapp-service
# → Should resolve to ClusterIP

# 7. Check network policies
kubectl get networkpolicies -n myapp
# → Is traffic being blocked?

# 8. Check ConfigMaps and Secrets
kubectl get cm,secret -n myapp
# → Are environment variables set correctly?
kubectl exec -it <pod> -n myapp -- env | sort

# 9. Compare with local environment
#    → Docker run locally with same env vars
#    → Check: ports, volumes, env vars, resource limits
#    → Common issue: hardcoded "localhost" for DB connection
#      Fix: use service DNS (e.g., "postgres-service.myapp.svc.cluster.local")

# 10. Check resource limits
kubectl top pod <pod> -n myapp
# → Is it being throttled? OOMKilled?
```

---

### Q14: How do you troubleshoot network connectivity between two services?
**Answer:**
```bash
# Service A (frontend) can't reach Service B (backend)

# 1. From Service A pod, test connectivity:
kubectl exec -it frontend-pod -- curl -v http://backend-service:8080/health
# → Connection refused? Timeout? DNS error?

# 2. Check DNS
kubectl exec -it frontend-pod -- nslookup backend-service.myapp.svc.cluster.local
# → If fails: CoreDNS issue, check coredns pod logs

# 3. Check Service & Endpoints
kubectl get svc backend-service -n myapp
kubectl get endpoints backend-service -n myapp
# → Endpoints empty = pod labels don't match service selector

# 4. Check Network Policies
kubectl get netpol -n myapp -o yaml
# → Is there a default-deny blocking traffic?

# 5. Check Security Groups (EKS)
# → Node security groups must allow pod-to-pod traffic

# 6. Check if backend pod is actually listening
kubectl exec -it backend-pod -- ss -tlnp
# → Is port 8080 actually open?

# 7. Test with a debug pod
kubectl run netshoot --rm -it --image=nicolaka/netshoot -- bash
# → ping, curl, dig, traceroute, tcpdump
```

---

### Q15: How do you manage database schema changes in a CI/CD pipeline without downtime?
**Answer:**
```
ZERO-DOWNTIME DATABASE MIGRATION STRATEGY:

Rule: Database changes must be BACKWARD COMPATIBLE

WRONG (breaks old code during deploy):
  ALTER TABLE users RENAME COLUMN name TO full_name;
  → Old pods still reference "name" column → crash!

RIGHT (backward compatible):
  Step 1 (Deploy 1): ADD new column
    ALTER TABLE users ADD COLUMN full_name VARCHAR(255);
  
  Step 2 (Deploy 2): Dual-write code
    → Application writes to BOTH name AND full_name
    → Backfill existing rows
  
  Step 3 (Deploy 3): Read from new column
    → Application reads from full_name only
  
  Step 4 (Deploy 4): Drop old column
    ALTER TABLE users DROP COLUMN name;

MIGRATION TOOLS:
├── Flyway / Liquibase (Java)
├── Alembic (Python/SQLAlchemy)
├── Knex.js (Node.js)
└── Django Migrations (Python/Django)

CI/CD INTEGRATION:
├── Migrations run as a Kubernetes Job BEFORE deployment
├── Migration job must be idempotent (safe to re-run)
├── Version-tracked in the same repo as application
├── Tested in staging first
└── Rollback migration scripts always ready
```

---

## SECTION 7: QUESTIONS THAT TEST DEPTH

### Q16: What happens when you type a URL in the browser? (DevOps perspective)
**Answer:**
```
1. DNS Resolution
   Browser cache → OS cache → Router → ISP DNS → Recursive resolver
   → Route 53 authoritative NS → Returns IP (e.g., ALB IP)

2. TCP Connection
   3-way handshake (SYN → SYN-ACK → ACK)
   → Connects to ALB on port 443

3. TLS Handshake
   Client Hello → Server Hello + Certificate (from ACM)
   → Key exchange → Encrypted session established

4. HTTP Request
   GET / HTTP/1.1 → ALB receives request

5. Load Balancer
   ALB → Health check → Route to healthy target
   → Forward to EKS/ECS pod on target port

6. Application Processing
   Pod receives request → Application code runs
   → May: query database, call other services, read cache
   → Returns HTTP response (200 OK + HTML)

7. Response travels back through:
   Pod → ALB → CloudFront (cached?) → TLS → Browser

8. Browser renders the page

FROM DEVOPS PERSPECTIVE, you manage:
├── DNS (Route 53)
├── CDN (CloudFront)
├── SSL/TLS (ACM)
├── Load Balancer (ALB)
├── WAF (protection)
├── Compute (EKS/ECS)
├── Database (RDS)
├── Caching (ElastiCache/CloudFront)
├── Monitoring (every layer!)
└── Logging (access logs, app logs)
```

---

### Q17: Explain the difference between horizontal and vertical scaling. When would you use each?
**Answer:**
```
VERTICAL SCALING (Scale Up):
   Before: t3.medium (2 vCPU, 4 GB)
   After:  t3.xlarge (4 vCPU, 16 GB)
   
   Pros: Simple, no code changes
   Cons: Has a limit, downtime during resize, single point of failure
   Use: Databases (RDS), legacy apps that can't be distributed

HORIZONTAL SCALING (Scale Out):
   Before: 2 instances running
   After:  6 instances running (behind load balancer)
   
   Pros: No limit, fault tolerant, no downtime
   Cons: App must be stateless, more complex setup
   Use: Web apps, APIs, microservices

ENTERPRISE APPROACH:
├── Stateless applications → Horizontal (Auto Scaling + ALB)
├── Databases → Vertical first, then read replicas (horizontal reads)
├── Cache → Horizontal (ElastiCache cluster mode)
├── Kubernetes → Horizontal Pod Autoscaler (HPA):
│   apiVersion: autoscaling/v2
│   kind: HorizontalPodAutoscaler
│   spec:
│     scaleTargetRef:
│       apiVersion: apps/v1
│       kind: Deployment
│       name: myapp
│     minReplicas: 3
│     maxReplicas: 20
│     metrics:
│     - type: Resource
│       resource:
│         name: cpu
│         target:
│           type: Utilization
│           averageUtilization: 70
└── Cluster → Cluster Autoscaler (add/remove nodes)
```

---

### Q18: How do you handle log management at scale?
**Answer:**
```
LOG MANAGEMENT ARCHITECTURE:

Applications → Filebeat/Fluentd → Kafka → Logstash → Elasticsearch → Kibana
                 (collect)        (buffer)  (process)    (store)      (view)

WHY KAFKA AS BUFFER:
├── Handles traffic spikes without losing logs
├── Decouples producers from consumers
├── Replay capability if Elasticsearch is down
└── Multiple consumers (SIEM, alerting, analytics)

LOG LEVELS:
   DEBUG → INFO → WARN → ERROR → FATAL
   Production: INFO and above (not DEBUG — too verbose)

STRUCTURED LOGGING (Critical at scale!):
   BAD:  "User john logged in at 2025-02-23"
   GOOD: {"timestamp":"2025-02-23T10:00:00Z","level":"INFO",
          "service":"auth","action":"login","user_id":"12345",
          "ip":"10.0.1.5","request_id":"abc-123"}

WHY STRUCTURED:
├── Searchable in Elasticsearch
├── Filterable by any field
├── Correlatable across services by request_id
└── Alertable on specific patterns

LOG RETENTION POLICY:
├── Hot: 7 days (SSD, fast search) — recent logs
├── Warm: 30 days (HDD, slower) — investigation
├── Cold: 90 days (S3) — compliance
└── Archive: 1-7 years (S3 Glacier) — legal/compliance

COST MANAGEMENT:
├── Don't log sensitive data (PII, passwords, tokens)
├── Sample verbose logs (log 10% of debug in prod)
├── Use log levels properly
├── Index lifecycle management in Elasticsearch
└── Send to S3 for long-term (much cheaper than ES)
```

---

### Q19: What is GitOps and how does it work?
**Answer:**
```
GITOPS = Git as the single source of truth for infrastructure AND applications

TRADITIONAL DEPLOYMENT:
   Developer → Push code → CI builds → CI deploys (push-based)

GITOPS DEPLOYMENT:
   Developer → Push code → CI builds image → Update Git manifest
   ArgoCD watches Git → Detects change → Pulls and deploys (pull-based)

GITOPS FLOW:
┌─────────────────┐     ┌──────────────────┐     ┌───────────┐
│  App Repo        │     │  Config Repo     │     │  Cluster  │
│  (source code)   │     │  (K8s manifests) │     │  (EKS)    │
│                  │     │                  │←────│  ArgoCD   │
│  Push code      │     │  image: v1.2.3   │  ← watches Git  │
│  CI builds image │────►│  replicas: 3     │     │  and syncs│
│  CI updates tag  │     │                  │     │           │
└─────────────────┘     └──────────────────┘     └───────────┘

ARGOCD EXAMPLE:
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/company/k8s-configs.git
    targetRevision: main
    path: apps/myapp/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true           # Delete resources removed from Git
      selfHeal: true         # Revert manual changes in cluster

WHY GITOPS FOR ENTERPRISE:
├── Full audit trail (Git history = deployment history)
├── Declarative — desired state in Git
├── Self-healing — drift auto-corrected
├── Rollback = git revert
├── Multi-cluster management
├── Developer-friendly (no kubectl access needed)
└── Compliance: all changes go through PR review
```

---

### Q20: How do you handle secrets rotation in production without downtime?
**Answer:**
```
STRATEGY: Dual-secret rotation

STEP 1: Create new secret (keep old active)
   aws secretsmanager put-secret-value \
     --secret-id prod/db-password \
     --secret-string "new-password" \
     --version-stages AWSPENDING

STEP 2: Update application to accept both old and new
   → Use AWS SDK to fetch latest secret at runtime
   → Connection pool refresh

STEP 3: Verify new secret works
   → Test connections with new credentials

STEP 4: Mark new as current, old as previous
   aws secretsmanager update-secret-version-stage \
     --secret-id prod/db-password \
     --version-stage AWSCURRENT \
     --move-to-version-id <new-version-id>

STEP 5: Revoke old credentials

AUTOMATED ROTATION (best practice):
   AWS Secrets Manager supports Lambda-based auto-rotation:
   ├── Rotation Lambda triggered every X days
   ├── Creates new secret
   ├── Updates database password
   ├── Tests new credentials
   └── Marks new as current

FOR KUBERNETES:
   ├── External Secrets Operator
   │   → Syncs AWS Secrets Manager → K8s Secrets
   │   → Polls for changes every X minutes
   ├── Reloader (stakater/Reloader)
   │   → Watches Secret/ConfigMap changes
   │   → Automatically restarts pods
   └── No downtime if using rolling restarts
```

---

## QUICK REFERENCE — CORPORATE EXPERIENCE SIGNALS

| What Shows Junior | What Shows Corporate/Senior |
|---|---|
| "I'd Google it" | "I'd check the runbook, then monitoring, then escalate per protocol" |
| "I'd restart the server" | "I'd check metrics, identify root cause, then apply targeted fix" |
| "We deploy manually" | "We use GitOps with ArgoCD, canary deployments, and automated rollback" |
| "We use one AWS account" | "We use AWS Organizations with SCPs and account-per-environment" |
| "I just run terraform apply" | "We run terraform plan in CI, require PR approval, and use remote state with locking" |
| "We SSH to fix things" | "We use SSM Session Manager, all changes through IaC pipeline" |
| "Logs are on the server" | "Centralized logging with ELK, structured JSON logs, correlation IDs" |
| "We test after deploy" | "We have automated tests in CI, staging E2E tests, and canary monitoring" |

---
