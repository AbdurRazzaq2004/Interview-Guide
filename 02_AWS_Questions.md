# AWS Interview Questions & Answers - Junior DevOps Engineer
## (EC2, S3, IAM, VPC, Security Groups, CloudWatch, Lambda, EKS, CodePipeline)

---

## SECTION 1: AWS FUNDAMENTALS

### Q1: What is AWS and what are its key advantages?
**Answer:**
AWS (Amazon Web Services) is the world's largest cloud computing platform, providing on-demand IT resources over the internet with pay-as-you-go pricing.

**Key Advantages:**
- **Pay-as-you-go** — Only pay for what you use
- **Scalability** — Scale up/down instantly based on demand
- **Global Infrastructure** — 30+ Regions, 90+ Availability Zones worldwide
- **Reliability** — Built-in redundancy, high availability
- **Security** — Shared responsibility model, compliance certifications
- **Breadth of Services** — 200+ services covering compute, storage, databases, ML, etc.

---

### Q2: Explain the AWS Global Infrastructure.
**Answer:**
```
Region (e.g., us-east-1)
├── Availability Zone 1 (us-east-1a) — One or more data centers
├── Availability Zone 2 (us-east-1b) — Physically separated
└── Availability Zone 3 (us-east-1c) — Connected via low-latency links

Edge Locations — For CDN (CloudFront), DNS (Route 53)
Local Zones — Extension of a Region for ultra-low latency
```

- **Region:** Geographic area with 2+ AZs (e.g., us-east-1 = N. Virginia)
- **Availability Zone (AZ):** Isolated data center(s) within a region
- **Edge Location:** Cache points for CloudFront CDN (300+ globally)

**Best Practice:** Deploy across multiple AZs for high availability.

---

### Q3: What is the AWS Shared Responsibility Model?
**Answer:**
```
┌─────────────────────────────────────────────┐
│           CUSTOMER RESPONSIBILITY            │
│         "Security IN the Cloud"              │
│                                              │
│  • Data encryption & integrity               │
│  • Identity & access management (IAM)        │
│  • Operating system patching (EC2)           │
│  • Network & firewall configuration          │
│  • Application security                      │
│  • Customer data                             │
├─────────────────────────────────────────────┤
│            AWS RESPONSIBILITY                │
│         "Security OF the Cloud"              │
│                                              │
│  • Physical security of data centers         │
│  • Hardware & infrastructure                 │
│  • Network infrastructure                    │
│  • Hypervisor / Virtualization layer         │
│  • Managed services' underlying platform     │
└─────────────────────────────────────────────┘
```

---

## SECTION 2: EC2 (Elastic Compute Cloud)

### Q4: What is EC2 and what are its instance types?
**Answer:**
EC2 provides resizable virtual servers (instances) in the cloud.

**Instance Type Families:**
| Family | Purpose | Example | Use Case |
|--------|---------|---------|----------|
| **t** | General purpose (burstable) | t3.micro | Dev/test, small apps |
| **m** | General purpose | m5.xlarge | Web servers, app servers |
| **c** | Compute optimized | c5.2xlarge | CPU-intensive tasks |
| **r** | Memory optimized | r5.large | Databases, caching |
| **g/p** | GPU instances | p3.2xlarge | ML, video processing |
| **i** | Storage optimized | i3.xlarge | High I/O databases |

**Instance Naming:** `m5.xlarge`
- m = family
- 5 = generation
- xlarge = size

---

### Q5: What are the EC2 pricing models?
**Answer:**
| Model | Description | Savings | Use Case |
|-------|-------------|---------|----------|
| **On-Demand** | Pay per hour/second, no commitment | 0% | Short-term, unpredictable |
| **Reserved** | 1 or 3 year commitment | Up to 72% | Steady-state workloads |
| **Spot** | Bid on unused capacity | Up to 90% | Fault-tolerant, batch jobs |
| **Savings Plans** | Commit to $/hour for 1-3 years | Up to 72% | Flexible commitment |
| **Dedicated Hosts** | Physical server for you only | Varies | Compliance, licensing |

**Key Interview Point:** Spot instances can be terminated by AWS with 2-minute notice. Use them for stateless, fault-tolerant workloads.

---

### Q6: What is an AMI?
**Answer:**
**AMI (Amazon Machine Image)** is a template containing the OS, software, and configuration needed to launch an EC2 instance.

```
AMI contains:
├── Root volume snapshot (OS + software)
├── Launch permissions (who can use it)
├── Block device mapping (attached volumes)
└── Architecture (x86_64, arm64)
```

**Types:**
- **AWS-provided:** Amazon Linux 2, Ubuntu, RHEL, Windows
- **Marketplace:** Pre-configured by vendors (e.g., with Nginx)
- **Custom:** You create from your running instance

```bash
# Create custom AMI from running instance (via CLI)
aws ec2 create-image --instance-id i-1234567890 --name "my-custom-ami"
```

---

### Q7: What is EC2 User Data?
**Answer:**
User Data is a script that runs automatically when an EC2 instance **first launches**. Used for bootstrapping.

```bash
#!/bin/bash
# Example User Data script
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

**Key Points:**
- Runs as root
- Runs only on **first boot** (by default)
- Maximum 16KB
- Can be shell script or cloud-init directives
- Accessible at: `http://169.254.169.254/latest/user-data`

---

### Q8: What is EC2 Instance Metadata?
**Answer:**
Instance metadata provides information about a running instance, accessible from within the instance.

```bash
# Access metadata (IMDSv1)
curl http://169.254.169.254/latest/meta-data/

# Common metadata
curl http://169.254.169.254/latest/meta-data/instance-id
curl http://169.254.169.254/latest/meta-data/public-ipv4
curl http://169.254.169.254/latest/meta-data/ami-id
curl http://169.254.169.254/latest/meta-data/instance-type
curl http://169.254.169.254/latest/meta-data/local-ipv4

# IMDSv2 (more secure, token-based)
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/
```

---

## SECTION 3: VPC & NETWORKING

### Q9: What is a VPC and how does it work?
**Answer:**
**VPC (Virtual Private Cloud)** is your own isolated virtual network in AWS where you launch resources.

```
VPC (10.0.0.0/16) — Up to 65,536 IPs
│
├── Public Subnet (10.0.1.0/24) — 256 IPs
│   ├── Internet Gateway → Internet access
│   ├── EC2 (web server) — Has public IP
│   └── NAT Gateway — For private subnet internet access
│
├── Private Subnet (10.0.2.0/24) — 256 IPs
│   ├── EC2 (app server) — No public IP
│   └── RDS (database) — No public IP
│
├── Route Tables — Control traffic routing
├── Network ACLs — Subnet-level firewall (stateless)
└── Security Groups — Instance-level firewall (stateful)
```

**Key Components:**
- **Subnets:** Segments of VPC, tied to one AZ
- **Internet Gateway (IGW):** Connects VPC to internet
- **NAT Gateway:** Lets private instances access internet (outbound only)
- **Route Table:** Rules for directing network traffic
- **Security Group:** Instance-level firewall (stateful)
- **NACL:** Subnet-level firewall (stateless)

---

### Q10: What is the difference between Security Groups and NACLs?
**Answer:**

| Feature | Security Group | NACL |
|---------|---------------|------|
| **Level** | Instance (ENI) | Subnet |
| **Stateful/Stateless** | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow both directions) |
| **Rules** | Allow only | Allow AND Deny |
| **Default** | Deny all inbound, Allow all outbound | Allow all both directions |
| **Rule Evaluation** | All rules evaluated | Rules evaluated in order (by number) |
| **Association** | Multiple SGs per instance | One NACL per subnet |

**Example Security Group:**
```
Inbound Rules:
- Type: SSH,    Port: 22,   Source: 10.0.0.0/16    (internal only)
- Type: HTTP,   Port: 80,   Source: 0.0.0.0/0       (public)
- Type: HTTPS,  Port: 443,  Source: 0.0.0.0/0       (public)

Outbound Rules:
- Type: All,    Port: All,  Destination: 0.0.0.0/0  (allow all outbound)
```

---

### Q11: What is the difference between Public and Private subnets?
**Answer:**
| Feature | Public Subnet | Private Subnet |
|---------|---------------|----------------|
| **Route to IGW** | Yes (0.0.0.0/0 → IGW) | No |
| **Public IP** | Instances can have public IP | No public IP |
| **Internet Access** | Direct via IGW | Via NAT Gateway (outbound only) |
| **Use Case** | Web servers, Load Balancers | App servers, Databases |

---

### Q12: What is a NAT Gateway? Why do we need it?
**Answer:**
A NAT (Network Address Translation) Gateway allows instances in a **private subnet** to access the internet for updates, patches, etc., while preventing the internet from initiating connections to those instances.

```
Private Instance → NAT Gateway (in public subnet) → Internet Gateway → Internet
```

- Managed by AWS (no patching needed)
- Costs: ~$0.045/hour + data processing charges
- Place in **public subnet**, reference in **private route table**

---

## SECTION 4: S3 (Simple Storage Service)

### Q13: What is S3 and what are its storage classes?
**Answer:**
S3 is object storage with 99.999999999% (11 9's) durability. Think of it as unlimited file storage in the cloud.

**Storage Classes:**
| Class | Use Case | Availability | Cost |
|-------|----------|-------------|------|
| **S3 Standard** | Frequently accessed data | 99.99% | $$$ |
| **S3 Intelligent-Tiering** | Unknown/changing access patterns | 99.9% | Monitoring fee |
| **S3 Standard-IA** | Infrequent access, rapid retrieval | 99.9% | $$ |
| **S3 One Zone-IA** | Infrequent, recreatable data | 99.5% | $ |
| **S3 Glacier Instant** | Archive, millisecond access | 99.9% | $ |
| **S3 Glacier Flexible** | Archive, minutes to hours | 99.99% | ¢ |
| **S3 Glacier Deep Archive** | Long-term archive (7-10 years) | 99.99% | ¢¢ |

**Key Concepts:**
- **Bucket:** Container for objects (globally unique name)
- **Object:** File + metadata (max 5TB per object)
- **Key:** Full path to object (e.g., `photos/2024/cat.jpg`)
- **Versioning:** Keep multiple versions of same object
- **Lifecycle Rules:** Auto-transition between storage classes

---

### Q14: How do you secure an S3 bucket?
**Answer:**
```
S3 Security Layers:
├── Bucket Policy (JSON) — Bucket-level permissions
├── ACLs — Object/bucket-level (legacy, avoid)
├── IAM Policies — User/role-based access
├── Block Public Access — Account-level safety net
├── Encryption
│   ├── SSE-S3 — AWS-managed keys
│   ├── SSE-KMS — Customer-managed keys (KMS)
│   └── SSE-C — Customer-provided keys
└── VPC Endpoints — Access S3 without internet
```

**Example Bucket Policy (Allow read from specific IP):**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": {
      "IpAddress": {
        "aws:SourceIp": "203.0.113.0/24"
      }
    }
  }]
}
```

**Best Practices:**
- Enable "Block Public Access" by default
- Use versioning for critical data
- Enable server-side encryption
- Use VPC endpoints for private access
- Enable access logging
- Use lifecycle policies for cost optimization

---

### Q15: Common S3 CLI commands?
**Answer:**
```bash
# Bucket operations
aws s3 mb s3://my-bucket                    # Create bucket
aws s3 ls                                    # List buckets
aws s3 ls s3://my-bucket                    # List objects
aws s3 rb s3://my-bucket --force            # Delete bucket + contents

# File operations
aws s3 cp file.txt s3://my-bucket/          # Upload
aws s3 cp s3://my-bucket/file.txt ./        # Download
aws s3 sync ./local-dir s3://my-bucket/     # Sync directory
aws s3 mv s3://my-bucket/old.txt s3://my-bucket/new.txt   # Move/rename
aws s3 rm s3://my-bucket/file.txt           # Delete

# Presigned URL (temporary access)
aws s3 presign s3://my-bucket/file.txt --expires-in 3600
```

---

## SECTION 5: IAM (Identity and Access Management)

### Q16: What is IAM and why is it important?
**Answer:**
IAM controls **who** (authentication) can do **what** (authorization) on **which resources** in AWS.

```
IAM Components:
├── Users — Individual people/applications
├── Groups — Collection of users (e.g., "developers", "admins")
├── Roles — Temporary credentials for services/applications
├── Policies — JSON documents defining permissions
└── MFA — Multi-Factor Authentication
```

---

### Q17: Explain IAM Policies with an example.
**Answer:**
IAM Policies are JSON documents that define permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3Read",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    },
    {
      "Sid": "DenyDeleteBucket",
      "Effect": "Deny",
      "Action": "s3:DeleteBucket",
      "Resource": "*"
    }
  ]
}
```

**Policy Types:**
- **AWS Managed** — Created by AWS (e.g., AmazonS3ReadOnlyAccess)
- **Customer Managed** — Created by you
- **Inline** — Embedded directly in user/group/role

**Key Principle:** **Least Privilege** — Give only the permissions needed, nothing more.

---

### Q18: What is the difference between IAM Users and IAM Roles?
**Answer:**

| Feature | IAM User | IAM Role |
|---------|----------|----------|
| **For** | People, applications | Services, cross-account access |
| **Credentials** | Permanent (password, access keys) | Temporary (STS tokens) |
| **MFA** | Yes | Via assume role |
| **Use Case** | Developer console access | EC2 accessing S3, Lambda |
| **Best Practice** | Use for human users | Use for AWS services |

**Critical Interview Point:** NEVER put access keys in EC2 instances. Use IAM Roles instead.

```bash
# Attach role to EC2 instance
aws ec2 associate-iam-instance-profile \
    --instance-id i-1234567890 \
    --iam-instance-profile Name=MyRole
```

---

### Q19: What are IAM best practices?
**Answer:**
1. **Enable MFA** on root account and all users
2. **Never use root account** for daily tasks
3. **Principle of Least Privilege** — Minimal permissions
4. **Use IAM Roles** for EC2/Lambda/ECS (not access keys)
5. **Use Groups** to assign permissions (not individual users)
6. **Rotate credentials** regularly
7. **Use strong password policy**
8. **Enable CloudTrail** for auditing API calls
9. **Use IAM Access Analyzer** to review permissions
10. **Remove unused users/roles/credentials**

---

## SECTION 6: LOAD BALANCING & AUTO SCALING

### Q20: What are the types of Load Balancers in AWS?
**Answer:**

| Type | Layer | Use Case | Protocol |
|------|-------|----------|----------|
| **ALB** (Application) | Layer 7 | Web apps, microservices | HTTP/HTTPS, WebSocket |
| **NLB** (Network) | Layer 4 | High performance, static IP | TCP/UDP/TLS |
| **CLB** (Classic) | Layer 4/7 | Legacy (avoid for new) | HTTP/HTTPS/TCP |
| **GWLB** (Gateway) | Layer 3 | Network appliances | IP |

**ALB Features:**
- Path-based routing (`/api/*` → backend, `/static/*` → S3)
- Host-based routing (`api.example.com` → service A)
- Target groups (EC2, ECS, Lambda, IP addresses)
- Health checks
- SSL/TLS termination
- Sticky sessions

---

### Q21: What is Auto Scaling? How does it work?
**Answer:**
Auto Scaling automatically adjusts the number of EC2 instances based on demand.

```
Auto Scaling Group (ASG)
├── Launch Template — What to launch (AMI, instance type, SG, etc.)
├── Minimum (e.g., 2) — Never go below
├── Desired (e.g., 3) — Target count
├── Maximum (e.g., 10) — Never go above
└── Scaling Policies
    ├── Target Tracking — Keep CPU at 60%
    ├── Step Scaling — Add 2 if CPU > 80%
    └── Scheduled — Scale up at 9 AM weekdays
```

**Scaling Types:**
- **Scale Out** = Add instances (high demand)
- **Scale In** = Remove instances (low demand)

**Cooldown Period:** Wait time (default 300s) after scaling before another action.

---

## SECTION 7: ROUTE 53 (DNS)

### Q22: What is Route 53 and what are its routing policies?
**Answer:**
Route 53 is AWS's DNS service. It translates domain names to IP addresses.

**Routing Policies:**
| Policy | Description | Use Case |
|--------|-------------|----------|
| **Simple** | One record, one/multiple IPs | Basic routing |
| **Weighted** | Split traffic by weight (70/30) | A/B testing, gradual deployment |
| **Latency** | Route to lowest latency region | Multi-region apps |
| **Failover** | Active-passive failover | Disaster recovery |
| **Geolocation** | Route by user's location | Compliance, localization |
| **Multi-value** | Multiple healthy IPs | Simple load balancing |

---

## SECTION 8: CloudWatch

### Q23: What is CloudWatch and how is it used?
**Answer:**
CloudWatch is AWS's monitoring and observability service.

```
CloudWatch
├── Metrics — CPU, Network, Disk, Custom metrics
├── Alarms — Alert when metric threshold is breached
├── Logs — Collect & analyze log data
├── Dashboards — Visualize metrics
├── Events/EventBridge — React to state changes
└── Insights — Analyze log patterns
```

```bash
# Example: Create CPU alarm
aws cloudwatch put-metric-alarm \
    --alarm-name "HighCPU" \
    --metric-name CPUUtilization \
    --namespace AWS/EC2 \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --evaluation-periods 2 \
    --alarm-actions arn:aws:sns:us-east-1:123456:my-topic
```

**Key Metrics for EC2:**
- CPUUtilization
- NetworkIn/NetworkOut
- DiskReadOps/DiskWriteOps
- StatusCheckFailed

**Note:** Memory and disk space are NOT default metrics — you need the CloudWatch Agent.

---

## SECTION 9: OTHER IMPORTANT AWS SERVICES

### Q24: Explain these AWS services briefly.

**Answer:**

| Service | Purpose | Key Facts |
|---------|---------|-----------|
| **Lambda** | Serverless compute | Pay per invocation, max 15 min runtime |
| **ECS** | Container orchestration (AWS) | Runs Docker containers, Fargate = serverless |
| **EKS** | Managed Kubernetes | Kubernetes on AWS |
| **RDS** | Managed relational databases | MySQL, PostgreSQL, Aurora, etc. |
| **DynamoDB** | Managed NoSQL database | Key-value, millisecond latency |
| **ElastiCache** | In-memory caching | Redis or Memcached |
| **SNS** | Pub/Sub messaging | Email, SMS, Lambda triggers |
| **SQS** | Message queuing | Decouple microservices |
| **CloudFormation** | IaC (AWS native) | YAML/JSON templates |
| **CodePipeline** | CI/CD | Source → Build → Deploy |
| **CodeBuild** | Build service | Compile, test, produce artifacts |
| **CodeDeploy** | Deployment service | EC2, Lambda, ECS deployments |
| **ECR** | Container registry | Store Docker images |
| **Secrets Manager** | Secret storage | Rotate credentials automatically |
| **Parameter Store** | Config storage | Part of Systems Manager, free tier |
| **CloudTrail** | API audit logging | Who did what and when |
| **Config** | Resource compliance | Track configuration changes |
| **KMS** | Key management | Encryption keys |

---

### Q25: What is the difference between CloudFormation and Terraform?
**Answer:**

| Feature | CloudFormation | Terraform |
|---------|---------------|-----------|
| **Provider** | AWS native | HashiCorp (multi-cloud) |
| **Language** | YAML/JSON | HCL |
| **Multi-cloud** | No (AWS only) | Yes (AWS, GCP, Azure, etc.) |
| **State** | Managed by AWS | State file (local/S3) |
| **Cost** | Free | Free (OSS), Paid (Cloud) |
| **Drift Detection** | Yes | `terraform plan` |
| **Rollback** | Automatic on failure | Manual |

---

## SECTION 10: AWS CLI ESSENTIALS

### Q26: Essential AWS CLI commands for DevOps.
**Answer:**
```bash
# Configuration
aws configure                          # Set access key, secret, region
aws sts get-caller-identity            # Who am I?

# EC2
aws ec2 describe-instances             # List instances
aws ec2 start-instances --instance-ids i-123
aws ec2 stop-instances --instance-ids i-123
aws ec2 describe-security-groups       # List SGs

# S3 (covered above)

# IAM
aws iam list-users                     # List users
aws iam list-roles                     # List roles
aws iam get-policy --policy-arn arn:aws:iam::...

# CloudWatch
aws logs describe-log-groups           # List log groups
aws logs tail /aws/lambda/my-func --follow

# ECS
aws ecs list-clusters
aws ecs list-services --cluster my-cluster
aws ecs update-service --cluster my-cluster --service my-svc --force-new-deployment

# Lambda
aws lambda list-functions
aws lambda invoke --function-name my-func output.json

# Systems Manager
aws ssm start-session --target i-123   # SSH alternative (no port 22 needed!)
```

---

## SECTION 11: SCENARIO-BASED AWS QUESTIONS

### Q27: How would you design a highly available web application on AWS?
**Answer:**
```
Internet
   │
   ▼
Route 53 (DNS)
   │
   ▼
CloudFront (CDN) ─── S3 (Static Assets)
   │
   ▼
ALB (Application Load Balancer)
   │                    │
   ▼                    ▼
EC2 (AZ-1)         EC2 (AZ-2)     ← Auto Scaling Group
   │                    │
   ▼                    ▼
RDS Primary (AZ-1) → RDS Standby (AZ-2)  ← Multi-AZ
   │
ElastiCache (Redis) — Session/Caching

VPC:
├── Public Subnets (ALB, NAT Gateway)
├── Private Subnets (EC2, RDS)
├── Security Groups
└── NACLs
```

**Key HA Strategies:**
1. Multi-AZ deployment
2. Auto Scaling for EC2
3. RDS Multi-AZ for database
4. ALB distributing traffic
5. CloudFront for caching
6. Route 53 health checks + failover

---

### Q28: An EC2 instance can't access the internet. How do you troubleshoot?
**Answer:**
```
Checklist:
1. ☐ Is the instance in a public subnet?
   → Check route table: 0.0.0.0/0 → IGW (public) or NAT (private)

2. ☐ Does it have a public IP or Elastic IP?
   → Private subnet: Check NAT Gateway exists and is in public subnet

3. ☐ Security Group outbound rules?
   → Allow outbound traffic (usually all traffic allowed by default)

4. ☐ NACL rules?
   → Stateless! Check both inbound AND outbound rules
   → Ephemeral ports (1024-65535) must be allowed

5. ☐ Internet Gateway attached to VPC?

6. ☐ Route table associated with subnet?

7. ☐ Instance is running?

8. ☐ DNS resolution working?
   → VPC settings: enableDnsHostnames, enableDnsSupport
```

---

### Q29: How do you reduce AWS costs?
**Answer:**
1. **Right-size instances** — Use CloudWatch to find underutilized resources
2. **Reserved Instances / Savings Plans** — For steady workloads
3. **Spot Instances** — For fault-tolerant workloads (up to 90% savings)
4. **S3 Lifecycle Policies** — Move old data to cheaper storage
5. **Delete unused resources** — EBS volumes, EIPs, old snapshots
6. **Use Auto Scaling** — Scale down during off-peak
7. **Use Graviton (ARM) instances** — 20-40% cheaper
8. **Use AWS Cost Explorer & Budgets** — Monitor and alert
9. **Use NAT Gateway wisely** — Expensive; consider NAT Instance for dev
10. **Compress data** — Reduce data transfer costs

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| EC2 | Virtual server, multiple pricing models |
| VPC | Virtual network, subnets, route tables |
| Security Group | Stateful, instance-level, allow only |
| NACL | Stateless, subnet-level, allow + deny |
| IGW | Internet access for public subnets |
| NAT GW | Internet access for private subnets (outbound) |
| S3 | Object storage, 11 9's durability |
| IAM | Users, Groups, Roles, Policies |
| ALB | Layer 7, path/host routing |
| NLB | Layer 4, high performance |
| Auto Scaling | Auto adjust instance count |
| CloudWatch | Monitoring, alarms, logs |
| Route 53 | DNS, routing policies |
| Lambda | Serverless, event-driven |
| RDS Multi-AZ | High availability database |
| CloudTrail | API audit logs |

---
