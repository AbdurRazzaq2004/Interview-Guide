# GIT & SECURITY Interview Questions & Answers - Junior DevOps Engineer
## (Git, Version Control, IAM, DevSecOps, Compliance)

---

## SECTION 1: GIT & VERSION CONTROL

### Q1: What is Git and what are its core concepts?
**Answer:**
Git is a **distributed version control system** that tracks changes in source code.

**Core Concepts:**
```
Working Directory → Staging Area → Local Repo → Remote Repo
     (edit)        (git add)     (git commit)   (git push)
```

| Term | Description |
|------|-------------|
| Repository | Project folder tracked by Git |
| Commit | Snapshot of changes with unique SHA hash |
| Branch | Independent line of development |
| Remote | Server copy of repo (GitHub, GitLab) |
| Clone | Full copy of a remote repo |
| Fork | Personal copy of someone else's repo |
| HEAD | Pointer to current commit |

---

### Q2: What are the essential Git commands every DevOps engineer should know?
**Answer:**

```bash
# === SETUP ===
git init                        # Initialize new repo
git clone <url>                 # Clone remote repo

# === DAILY WORKFLOW ===
git status                      # Check status
git add .                       # Stage all changes
git add file.txt                # Stage specific file
git commit -m "message"         # Commit staged changes
git push origin main            # Push to remote
git pull origin main            # Pull from remote (fetch + merge)

# === BRANCHING ===
git branch                      # List branches
git branch feature-x            # Create branch
git checkout feature-x          # Switch to branch
git checkout -b feature-x       # Create + switch (shortcut)
git switch feature-x            # Modern way to switch

# === MERGING ===
git merge feature-x             # Merge branch into current
git merge --no-ff feature-x     # Merge with merge commit

# === HISTORY ===
git log --oneline -10           # Last 10 commits
git log --graph --oneline       # Visual branch history
git diff                        # Changes not staged
git diff --staged               # Changes staged

# === UNDO ===
git restore file.txt            # Discard working changes
git restore --staged file.txt   # Unstage file
git reset --soft HEAD~1         # Undo last commit, keep changes
git reset --hard HEAD~1         # Undo last commit, DELETE changes
git revert <commit>             # Create new commit that undoes a commit

# === REMOTE ===
git remote -v                   # List remotes
git fetch origin                # Download without merging
git remote add origin <url>     # Add remote

# === STASH ===
git stash                       # Save uncommitted changes
git stash pop                   # Restore stashed changes
git stash list                  # List stashes

# === TAGS ===
git tag v1.0.0                  # Create tag
git tag -a v1.0.0 -m "Release" # Annotated tag
git push --tags                 # Push tags
```

---

### Q3: What is the difference between `git merge` and `git rebase`?
**Answer:**

**Git Merge:**
```
Before:     main: A---B---C
            feat:      \---D---E

After merge: main: A---B---C---F (merge commit)
                        \---D---E---/
```
- Creates a **merge commit** combining both branches
- **Preserves history** — shows when branch was merged
- Safe for shared/public branches
- Use: Merging feature branches into main

**Git Rebase:**
```
Before:     main: A---B---C
            feat:      \---D---E

After rebase: main: A---B---C
              feat:              \---D'---E' (replayed on top)
```
- **Replays commits** on top of target branch
- Creates **linear history** — clean and easy to read
- ⚠️ **Never rebase shared/public branches** (rewrites history)
- Use: Keeping feature branch up-to-date with main

**When to use which:**
```bash
# Rebase your feature branch onto main (before merge)
git checkout feature
git rebase main

# Then merge with fast-forward
git checkout main
git merge feature
```

---

### Q4: What is a Git branching strategy? Explain GitFlow.
**Answer:**

**GitFlow:**
```
main ────────●──────────●─────────●──── (production)
              \        /          |
hotfix         \      /    hotfix-fix
                \    /
release ─────────●──/ ──────────────── (staging)
                  \
develop ───●───●───●───●───●───●────── (integration)
            \     / \     /
feature-1    \   /   \   /
              ●─●     ●─●
            feature-2
```

| Branch | Purpose | Created From | Merges Into |
|--------|---------|--------------|-------------|
| `main` | Production code | - | - |
| `develop` | Integration branch | main | release |
| `feature/*` | New features | develop | develop |
| `release/*` | Pre-production | develop | main + develop |
| `hotfix/*` | Emergency fixes | main | main + develop |

**Simpler Alternative — GitHub Flow:**
1. Create feature branch from `main`
2. Make changes, commit, push
3. Open Pull Request
4. Code review
5. Merge to `main`
6. Deploy

**Trunk-Based Development:**
- Everyone commits to `main` frequently
- Short-lived feature branches (< 1 day)
- Feature flags for incomplete features
- Best for CI/CD and DevOps

---

### Q5: What is a Pull Request (PR) and why is it important?
**Answer:**
A Pull Request is a request to merge changes from one branch to another.

**Why important for DevOps:**
- **Code review** — Peers review before merging
- **Quality gate** — Run CI/CD checks before merge
- **Knowledge sharing** — Team sees all changes
- **Audit trail** — Record of who approved what

**PR Best Practices:**
- Small, focused PRs (not 500+ file changes)
- Clear description of what and why
- Link to ticket/issue
- Add reviewers
- Require CI checks to pass
- Require at least 1 approval
- Squash commits when merging (clean history)

---

### Q6: How do you handle merge conflicts?
**Answer:**
Merge conflicts happen when two branches modify the same lines.

```bash
# 1. Pull latest and try merge
git checkout feature
git merge main

# 2. Git shows conflict markers in files:
<<<<<<< HEAD
your changes
=======
their changes
>>>>>>> main

# 3. Edit the file — keep the correct code, remove markers

# 4. Stage resolved files
git add resolved-file.txt

# 5. Complete the merge
git commit

# 6. Push
git push
```

**Prevention tips:**
- Pull from main frequently
- Keep branches short-lived
- Communicate with team about shared files
- Use feature flags to avoid long branches

---

### Q7: What is `.gitignore` and what should DevOps engineers ignore?
**Answer:**
`.gitignore` tells Git which files to NOT track.

```gitignore
# Terraform
*.tfstate
*.tfstate.*
.terraform/
*.tfvars       # May contain secrets!

# Ansible
*.retry

# Docker
.env           # Contains secrets

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db

# Secrets / Credentials - NEVER commit these!
*.pem
*.key
*.secret
credentials
.aws/
*.env

# Build artifacts
node_modules/
__pycache__/
*.pyc
dist/
build/

# Logs
*.log
```

---

## SECTION 2: SECURITY & COMPLIANCE

### Q8: What is IAM (Identity and Access Management) in AWS?
**Answer:**
IAM controls **who** (authentication) can do **what** (authorization) in AWS.

**Key Components:**
| Component | Description |
|-----------|-------------|
| Users | Individual people/service accounts |
| Groups | Collection of users with shared permissions |
| Roles | Temporary credentials for services/users |
| Policies | JSON documents defining permissions |

**IAM Policy Example:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::my-bucket/*"
        },
        {
            "Effect": "Deny",
            "Action": "s3:DeleteObject",
            "Resource": "*"
        }
    ]
}
```

**IAM Best Practices:**
1. **Least Privilege** — Only give minimum required permissions
2. **Use Roles over Users** — For EC2, Lambda, ECS
3. **Enable MFA** — For all human users, especially root
4. **Don't use Root Account** — Create admin IAM user instead
5. **Rotate Credentials** — Regularly rotate access keys
6. **Use Groups** — Assign policies to groups, not individual users
7. **Use IAM Conditions** — Restrict by IP, time, MFA status
8. **Review Permissions** — Audit with IAM Access Analyzer

---

### Q9: What is the Principle of Least Privilege?
**Answer:**
**Definition:** Give users/services the **minimum permissions** needed to perform their job — nothing more.

**Examples:**
```
BAD:  Give developer AdministratorAccess
GOOD: Give developer specific S3 read + EC2 start/stop in dev account

BAD:  Application has full database admin rights
GOOD: Application has SELECT, INSERT, UPDATE on specific tables only

BAD:  CI/CD pipeline has root access
GOOD: CI/CD has deploy permissions to specific services only
```

**How to implement:**
1. Start with zero permissions
2. Grant access as needed
3. Use AWS IAM Access Analyzer to find unused permissions
4. Regularly review and remove unused access
5. Use AWS Organizations SCPs for guardrails

---

### Q10: What is DevSecOps?
**Answer:**
DevSecOps = **Security integrated into every stage** of the DevOps pipeline.

**Traditional vs DevSecOps:**
```
Traditional: Dev → Ops → Security (at the end, too late!)
DevSecOps:   Dev+Sec + Ops+Sec (security everywhere)
```

**Security in CI/CD Pipeline:**
```
Code → Build → Test → Deploy → Monitor
 │       │       │       │        │
 ├─SAST  ├─SCA   ├─DAST  ├─Secrets│─Runtime
 │       │       │       │        │ Security
 │       │       │       │        │
 └─Secret└─Image └─Pen   └─Config └─Audit
  Scan    Scan    Test    Audit    Logging
```

| Stage | Security Practice | Tools |
|-------|-------------------|-------|
| Code | Secret scanning | GitGuardian, git-secrets, TruffleHog |
| Code | SAST (Static Analysis) | SonarQube, Snyk Code, Semgrep |
| Build | Dependency scanning (SCA) | Snyk, Dependabot, OWASP |
| Build | Container image scanning | Trivy, Snyk, ECR scanning |
| Test | DAST (Dynamic Analysis) | OWASP ZAP, Burp Suite |
| Deploy | Infrastructure scanning | Checkov, tfsec, Terrascan |
| Runtime | Monitoring & alerting | CloudWatch, Falco, GuardDuty |

---

### Q11: How do you manage secrets in DevOps?
**Answer:**
**NEVER** store secrets in code, Git, or environment variables in plaintext.

**Secret Management Solutions:**

| Tool | Type | Use Case |
|------|------|----------|
| AWS Secrets Manager | Cloud | Store & rotate secrets |
| AWS SSM Parameter Store | Cloud | Config & secrets |
| HashiCorp Vault | Self-hosted/Cloud | Enterprise secret management |
| Ansible Vault | Tool-specific | Encrypt Ansible vars |
| SOPS | Tool | Encrypt YAML/JSON files |

**AWS Secrets Manager Example:**
```bash
# Store a secret
aws secretsmanager create-secret \
    --name "prod/database/password" \
    --secret-string "MySecretPassword123"

# Retrieve a secret
aws secretsmanager get-secret-value \
    --secret-id "prod/database/password" \
    --query 'SecretString' --output text

# Use in application (Python)
import boto3
client = boto3.client('secretsmanager')
response = client.get_secret_value(SecretId='prod/database/password')
secret = response['SecretString']
```

**Kubernetes Secrets:**
```yaml
# Create secret
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: YWRtaW4=      # base64 encoded
  password: cGFzc3dvcmQ=  # base64 encoded

# Use in Pod
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: password
```

**Best Practices:**
1. Use a dedicated secret manager (not env vars)
2. Rotate secrets automatically
3. Audit secret access
4. Never commit secrets to Git
5. Use git-secrets or pre-commit hooks to prevent leaks
6. Encrypt secrets at rest and in transit

---

### Q12: What are SOC2, PCI DSS, and CIS Benchmarks?
**Answer:**

| Framework | Full Name | Purpose |
|-----------|-----------|---------|
| **SOC 2** | Service Organization Control 2 | Trust criteria for service providers |
| **PCI DSS** | Payment Card Industry Data Security Standard | Protect credit card data |
| **CIS** | Center for Internet Security Benchmarks | Security configuration best practices |

**SOC 2 — Five Trust Principles:**
1. **Security** — Protection against unauthorized access
2. **Availability** — System uptime and performance
3. **Processing Integrity** — Data processing is accurate
4. **Confidentiality** — Restricted data access
5. **Privacy** — Personal info is protected

**DevOps implications for SOC 2:**
- Audit logging for all changes
- Access control with least privilege
- Change management processes
- Incident response procedures
- Encryption of data at rest and in transit

**PCI DSS — Key Requirements:**
- Network segmentation
- Encryption of cardholder data
- Access control
- Regular security testing
- Logging and monitoring
- Vulnerability management

**CIS Benchmarks — What DevOps does:**
```bash
# Example: CIS benchmark for Linux
# 1. Ensure permissions on /etc/passwd
chmod 644 /etc/passwd

# 2. Ensure SSH root login is disabled
# /etc/ssh/sshd_config
PermitRootLogin no

# 3. Ensure firewall is enabled
systemctl enable firewalld

# Tools to check CIS compliance:
# - AWS Security Hub
# - CIS-CAT Pro
# - Lynis (open source)
# - InSpec
```

---

### Q13: How do you secure a CI/CD pipeline?
**Answer:**

```
┌─────────────────────────────────────────────┐
│         Secure CI/CD Pipeline               │
├─────────────────────────────────────────────┤
│ 1. Source Code Security                     │
│    ├─ Branch protection rules               │
│    ├─ Signed commits                        │
│    ├─ Code review required                  │
│    └─ Secret scanning pre-commit            │
│                                             │
│ 2. Build Security                           │
│    ├─ Use trusted base images               │
│    ├─ Scan dependencies (SCA)               │
│    ├─ Container image scanning              │
│    └─ SBOM (Software Bill of Materials)     │
│                                             │
│ 3. Pipeline Security                        │
│    ├─ Least privilege for pipeline roles     │
│    ├─ Secrets in vault (not env vars)       │
│    ├─ Ephemeral build environments          │
│    └─ Audit logging of all actions          │
│                                             │
│ 4. Deployment Security                      │
│    ├─ IaC scanning (Checkov, tfsec)         │
│    ├─ Approval gates for production         │
│    ├─ Rollback capability                   │
│    └─ Runtime security monitoring           │
└─────────────────────────────────────────────┘
```

**GitHub Branch Protection Rules:**
- Require pull request reviews
- Require status checks to pass
- Require signed commits
- Restrict who can push to main
- Include administrators in restrictions

---

### Q14: How do you encrypt data at rest and in transit?
**Answer:**

**At Rest (stored data):**
| AWS Service | Encryption |
|-------------|------------|
| S3 | SSE-S3, SSE-KMS, SSE-C |
| EBS | AES-256 encryption |
| RDS | KMS encryption |
| DynamoDB | AWS managed or CMK |

```bash
# Enable S3 default encryption
aws s3api put-bucket-encryption \
    --bucket my-bucket \
    --server-side-encryption-configuration '{
        "Rules": [{
            "ApplyServerSideEncryptionByDefault": {
                "SSEAlgorithm": "aws:kms",
                "KMSMasterKeyID": "alias/my-key"
            }
        }]
    }'
```

**In Transit (network):**
- Use HTTPS/TLS everywhere
- Use ACM (AWS Certificate Manager) for SSL certs
- Enforce HTTPS on ALB/CloudFront
- Use VPN or PrivateLink for internal traffic
- Use TLS for database connections

---

## QUICK REVISION CHEAT SHEET

| Topic | Key Points |
|-------|-----------|
| Git Merge vs Rebase | Merge = preserves history; Rebase = linear history |
| GitFlow | main, develop, feature/*, release/*, hotfix/* |
| GitHub Flow | Simple: branch from main → PR → merge → deploy |
| Least Privilege | Minimum permissions needed — no more |
| DevSecOps | Security at every CI/CD stage |
| Secret Management | Use Secrets Manager/Vault, never commit to Git |
| SOC 2 | Security, Availability, Processing, Confidentiality, Privacy |
| PCI DSS | Protect payment card data |
| CIS Benchmarks | Security configuration standards |
| IAM Best Practices | MFA, roles over users, least privilege, no root |
| Encrypt at Rest | KMS, SSE for S3/EBS/RDS |
| Encrypt in Transit | TLS/HTTPS, ACM certificates |

---
