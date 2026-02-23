# DEVOPS CORE CONCEPTS Interview Questions & Answers
## (Culture, Principles, SRE, GitOps, Agile, Cloud)

---

### Q1: What is DevOps? Explain in your own words.
**Answer:**
DevOps is a **culture and set of practices** that brings Development and Operations together to deliver software **faster, more reliably, and continuously**.

**Key Pillars:**
```
┌─────────────────────────────────────────────┐
│               DevOps = CAMS                 │
│                                             │
│  C - Culture     (collaboration, trust)     │
│  A - Automation  (CI/CD, IaC, testing)      │
│  M - Measurement (metrics, feedback)        │
│  S - Sharing     (knowledge, postmortems)   │
└─────────────────────────────────────────────┘
```

**Before DevOps:**
```
Developers write code → "Throw over the wall" → Operations deploys
Slow releases (months), blame culture, manual deployments
```

**With DevOps:**
```
Dev + Ops collaborate throughout → Automated pipelines → Fast, reliable releases
Multiple daily deployments, shared responsibility, automation
```

---

### Q2: What is the DevOps lifecycle?
**Answer:**
```
        ∞ DevOps Infinity Loop

    Plan → Code → Build → Test
     ↑                        ↓
  Monitor ← Operate ← Deploy ← Release
```

| Phase | Activities | Tools |
|-------|-----------|-------|
| **Plan** | Requirements, sprint planning | Jira, Trello |
| **Code** | Write code, version control | Git, GitHub, VS Code |
| **Build** | Compile, package, create artifacts | Maven, Docker, npm |
| **Test** | Unit, integration, security tests | Jest, Selenium, SonarQube |
| **Release** | Version, approval gates | GitHub Releases, tags |
| **Deploy** | Push to environments | Terraform, Ansible, K8s |
| **Operate** | Run, scale, manage | AWS, Kubernetes |
| **Monitor** | Logs, metrics, alerts | Prometheus, Grafana, ELK |

---

### Q3: What is CI/CD and why is it important?
**Answer:**

| Term | Definition |
|------|-----------|
| **Continuous Integration (CI)** | Developers merge code frequently; each merge triggers automated build + tests |
| **Continuous Delivery (CD)** | Code is always in a deployable state; deploy to production with one click |
| **Continuous Deployment** | Every change that passes tests is automatically deployed to production |

```
CI:          Code → Build → Test → ✓ (automated)
CD Delivery: Code → Build → Test → Staging → [Manual Approve] → Prod
CD Deploy:   Code → Build → Test → Staging → Prod (fully automated)
```

**Benefits:**
- Catch bugs early (fail fast)
- Faster releases
- Consistent, repeatable deployments
- Reduced manual errors
- Developer confidence

---

### Q4: What is Infrastructure as Code (IaC)?
**Answer:**
IaC = **Managing infrastructure using code files** instead of manual processes.

**Manual vs IaC:**
```
Manual:
  SSH to server → sudo apt install nginx → configure manually → repeat 50 times

IaC:
  Write code once → Run terraform apply → 50 servers configured identically
```

**Benefits:**
| Benefit | Description |
|---------|-------------|
| Version controlled | Track changes in Git |
| Repeatable | Same result every time |
| Self-documenting | Code IS the documentation |
| Testable | Validate before applying |
| Auditable | Who changed what, when |
| Fast | Provision in minutes, not days |

**Types:**
| Type | Tools | Purpose |
|------|-------|---------|
| Declarative | Terraform, CloudFormation | Define desired state |
| Imperative | Ansible, scripts | Define step-by-step actions |

---

### Q5: What is the difference between Mutable and Immutable Infrastructure?
**Answer:**

**Mutable Infrastructure:**
```
Server → Update in place → Update again → Drift over time
(like pet — you care for each one)
```
- Servers are updated/patched in place
- Configuration drift over time
- "Works on my server" problems
- Example: ssh into server, install patches

**Immutable Infrastructure:**
```
Server v1 → Replace with Server v2 → Replace with Server v3
(like cattle — replaceable, identical)
```
- Never modify existing servers
- Create new server with updates, destroy old one
- No configuration drift
- Example: New AMI → New Auto Scaling launch → Terminate old instances

**DevOps Best Practice:** Use **immutable infrastructure** with tools like Terraform, Docker, and AMIs.

---

### Q6: What is SRE (Site Reliability Engineering)?
**Answer:**
SRE is Google's approach to operations — **"Software engineer managing infrastructure."**

**Key SRE Concepts:**

| Concept | Definition |
|---------|-----------|
| **SLA** (Service Level Agreement) | Contract with customers — "99.9% uptime" |
| **SLO** (Service Level Objective) | Internal target — "99.95% uptime" (stricter) |
| **SLI** (Service Level Indicator) | Actual measurement — "Current uptime: 99.97%" |
| **Error Budget** | Allowed downtime: 100% - SLO = error budget |
| **Toil** | Repetitive manual work that should be automated |

**Error Budget Example (99.9% SLA):**
```
Monthly allowed downtime: 30 days × 24h × 0.1% = 43.2 minutes/month

If you've used 30 min this month → 13.2 min left
If budget exhausted → Focus on reliability, slow down feature releases
```

**SRE Principles:**
1. Eliminate toil through automation
2. Measure everything (SLIs/SLOs)
3. Blameless postmortems
4. Progressive rollouts (canary, blue-green)
5. Capacity planning

---

### Q7: What is GitOps?
**Answer:**
GitOps = **Git as the single source of truth** for infrastructure and application deployments.

**How it works:**
```
Developer → Push to Git → GitOps Tool detects → Sync to Cluster
                              (ArgoCD/Flux)
```

**Traditional vs GitOps:**
```
Traditional: Developer → kubectl apply / terraform apply (push)
GitOps:      Developer → Git commit → ArgoCD syncs automatically (pull)
```

**Key Principles:**
1. **Declarative** — Desired state in Git (YAML/HCL)
2. **Versioned** — All changes go through Git
3. **Automated** — Changes applied automatically
4. **Self-healing** — System corrects drift to match Git state

**Tools:** ArgoCD, Flux CD, Jenkins X

**Benefits:**
- Audit trail (Git history)
- Easy rollback (git revert)
- Security (no direct cluster access needed)
- Consistency (Git = truth)

---

### Q8: What is a Microservices Architecture vs Monolith?
**Answer:**

| Aspect | Monolith | Microservices |
|--------|----------|---------------|
| Structure | Single application | Multiple small services |
| Deployment | Deploy everything | Deploy independently |
| Scaling | Scale entire app | Scale individual services |
| Technology | One tech stack | Different stacks per service |
| Database | One shared DB | DB per service |
| Complexity | Simple initially | Complex initially |
| Team | One large team | Small independent teams |

```
Monolith:                    Microservices:
┌──────────────┐            ┌─────┐ ┌─────┐ ┌─────┐
│  Frontend    │            │User │ │Order│ │Pay- │
│  Backend     │            │Svc  │ │Svc  │ │ment │
│  Database    │            │     │ │     │ │Svc  │
│  All-in-one  │            ├─────┤ ├─────┤ ├─────┤
└──────────────┘            │ DB1 │ │ DB2 │ │ DB3 │
                            └─────┘ └─────┘ └─────┘
```

**DevOps with Microservices:**
- Use Docker containers for each service
- Kubernetes for orchestration
- CI/CD pipeline per service
- Service mesh (Istio) for communication
- API Gateway for external traffic
- Centralized logging and monitoring

---

### Q9: What are the different deployment strategies?
**Answer:**

| Strategy | Description | Downtime | Risk |
|----------|-------------|----------|------|
| **Recreate** | Stop old → Start new | Yes | High |
| **Rolling** | Gradually replace instances | No | Medium |
| **Blue-Green** | Two environments, switch traffic | No | Low |
| **Canary** | Route small % to new version | No | Lowest |

**Rolling Update:**
```
Time 0:  [v1] [v1] [v1] [v1]
Time 1:  [v2] [v1] [v1] [v1]    ← Replace one at a time
Time 2:  [v2] [v2] [v1] [v1]
Time 3:  [v2] [v2] [v2] [v1]
Time 4:  [v2] [v2] [v2] [v2]    ← Complete
```

**Blue-Green:**
```
Before:   LB → [Blue v1] (active)    [Green idle]
Deploy:   LB → [Blue v1] (active)    [Green v2] (tested)
Switch:   LB → [Green v2] (active)   [Blue v1] (standby)
Rollback: LB → [Blue v1] (active)    [Green v2] (standby)
```

**Canary:**
```
Phase 1:  LB → 95% [v1] + 5% [v2]     ← Test with small traffic
Phase 2:  LB → 75% [v1] + 25% [v2]    ← Increase if healthy
Phase 3:  LB → 50% [v1] + 50% [v2]    ← Monitor metrics
Phase 4:  LB → 0% [v1] + 100% [v2]    ← Full rollout
```

---

### Q10: What is the difference between Horizontal and Vertical Scaling?
**Answer:**

```
Vertical Scaling (Scale Up):        Horizontal Scaling (Scale Out):
┌──────────────┐                    ┌────┐ ┌────┐ ┌────┐ ┌────┐
│              │                    │ S1 │ │ S2 │ │ S3 │ │ S4 │
│  BIGGER      │                    │    │ │    │ │    │ │    │
│  SERVER      │                    └────┘ └────┘ └────┘ └────┘
│  (more CPU,  │                    More smaller servers
│   more RAM)  │                    behind a Load Balancer
│              │
└──────────────┘
```

| Aspect | Vertical (Scale Up) | Horizontal (Scale Out) |
|--------|-------------------|----------------------|
| How | Add more CPU/RAM | Add more servers |
| Limit | Hardware limit | Almost unlimited |
| Downtime | Often requires restart | No downtime |
| Cost | Expensive at scale | Cost-effective |
| Complexity | Simple | Needs load balancer |
| HA | Single point of failure | Built-in redundancy |

**AWS Example:**
- Vertical: Change EC2 from t3.micro to t3.xlarge
- Horizontal: Auto Scaling Group adds more t3.micro instances

**Best Practice:** Use **horizontal scaling** for stateless applications (web servers, APIs).

---

### Q11: What is High Availability (HA)?
**Answer:**
HA = System remains operational even when components fail.

**Availability Targets:**
| Level | Uptime | Downtime/Year |
|-------|--------|---------------|
| 99% | "Two nines" | 3.65 days |
| 99.9% | "Three nines" | 8.76 hours |
| 99.99% | "Four nines" | 52.6 minutes |
| 99.999% | "Five nines" | 5.26 minutes |

**How to achieve HA in AWS:**
```
┌─────────────────────────────────────┐
│           Route 53 (DNS)            │
│         ↓           ↓               │
│    ┌─────────┐  ┌─────────┐        │
│    │ AZ-1a   │  │ AZ-1b   │        │
│    │┌───────┐│  │┌───────┐│        │
│    ││EC2  EC2││  ││EC2  EC2││       │
│    │└───────┘│  │└───────┘│        │
│    │   ALB   │  │   ALB   │        │
│    │┌───────┐│  │┌───────┐│        │
│    ││ RDS   ││←→││ RDS   ││        │
│    ││Primary││  ││Standby││        │
│    │└───────┘│  │└───────┘│        │
│    └─────────┘  └─────────┘        │
└─────────────────────────────────────┘
```

**Key HA Strategies:**
1. Multi-AZ deployments
2. Auto Scaling Groups
3. Load Balancing (ALB/NLB)
4. RDS Multi-AZ (automatic failover)
5. S3 (11 nines durability, built-in)
6. Health checks and auto-recovery
7. Multi-region for disaster recovery

---

### Q12: What is
 a Blameless Postmortem?
**Answer:**
A meeting after an incident to learn what happened, **without blaming individuals**.

**Purpose:** Prevent the incident from happening again.

**Postmortem Template:**
```markdown
# Incident Postmortem

## Summary
What happened in 1-2 sentences

## Timeline
- 14:00 - Alert fired for high error rate
- 14:05 - On-call engineer acknowledged
- 14:15 - Root cause identified (bad config push)
- 14:20 - Rolled back configuration
- 14:25 - Service recovered

## Root Cause
A misconfigured Nginx rule blocked API requests

## Impact
- Duration: 25 minutes
- Users affected: ~5,000
- Revenue impact: ~$2,000

## What Went Well
- Alerting caught it quickly
- Rollback was fast

## What Went Wrong
- No config validation in CI/CD
- No canary deployment for config changes

## Action Items
1. Add config validation step to pipeline [Owner: Jane]
2. Implement canary for config deployments [Owner: Bob]
3. Add better testing for Nginx configs [Owner: Team]
```

**Key Principle:** "The system allowed this to happen" — not "Person X caused this."

---

### Q13: What are the 12-Factor App principles? (Name key ones)
**Answer:**
Guidelines for building modern, cloud-native applications:

| Factor | Principle | DevOps Relevance |
|--------|-----------|-----------------|
| **Codebase** | One codebase in version control | Git |
| **Dependencies** | Explicitly declare dependencies | package.json, requirements.txt |
| **Config** | Store config in environment | Env vars, ConfigMaps |
| **Backing Services** | Treat DBs, caches as attached resources | RDS, ElastiCache |
| **Build, Release, Run** | Separate build and run stages | CI/CD pipeline |
| **Processes** | Stateless processes | Containers, horizontal scaling |
| **Port Binding** | Export services via port binding | Docker EXPOSE |
| **Concurrency** | Scale via processes | Kubernetes replicas |
| **Disposability** | Fast startup, graceful shutdown | Container lifecycle |
| **Dev/Prod Parity** | Keep environments similar | Docker, Terraform |
| **Logs** | Treat logs as event streams | stdout → ELK |
| **Admin Processes** | Run admin tasks as one-off processes | K8s Jobs |

---

## QUICK REVISION CHEAT SHEET

| Concept | One-Line Summary |
|---------|-----------------|
| DevOps | Culture + Automation + Measurement + Sharing |
| CI | Automated build + test on every commit |
| CD | Always deployable / auto-deploy |
| IaC | Infrastructure defined as code (Terraform) |
| Immutable | Replace servers, never patch in place |
| SRE | Software engineering for operations |
| SLA/SLO/SLI | Agreement / Objective / Indicator for uptime |
| Error Budget | Allowed downtime = 100% - SLO |
| GitOps | Git is single source of truth |
| Microservices | Small, independent, deployable services |
| Blue-Green | Two envs, switch traffic for zero-downtime |
| Canary | Small traffic % to new version first |
| Horizontal | Add more servers (preferred) |
| Vertical | Bigger server (limited) |
| HA | Multi-AZ, Auto Scaling, Load Balancing |
| Postmortem | Blameless learning from incidents |
| 12-Factor | Cloud-native app design principles |

---
