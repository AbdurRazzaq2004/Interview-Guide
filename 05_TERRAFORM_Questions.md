# TERRAFORM Interview Questions & Answers - Junior DevOps Engineer
## (Infrastructure as Code, State, Providers, Modules)

---

## SECTION 1: TERRAFORM FUNDAMENTALS

### Q1: What is Terraform? Why do we use it?
**Answer:**
Terraform is an open-source **Infrastructure as Code (IaC)** tool by HashiCorp. It lets you define, provision, and manage infrastructure using declarative configuration files (HCL).

**Why Terraform?**
- **Declarative** — You describe the desired state, Terraform figures out how to get there
- **Multi-cloud** — Works with AWS, GCP, Azure, Kubernetes, etc.
- **Version Control** — Infrastructure code in Git (auditable, reviewable)
- **Idempotent** — Running the same config multiple times produces the same result
- **Execution Plan** — `terraform plan` shows what will change BEFORE applying
- **State Management** — Tracks what's been created
- **Modules** — Reusable infrastructure components
- **Community** — Huge provider and module ecosystem

---

### Q2: What is the difference between Terraform and Ansible?
**Answer:**

| Feature | Terraform | Ansible |
|---------|-----------|---------|
| **Type** | Infrastructure provisioning | Configuration management |
| **Approach** | Declarative (what) | Procedural (how) |
| **Language** | HCL | YAML |
| **State** | Maintains state file | Stateless |
| **Best For** | Creating infrastructure | Configuring servers |
| **Agent** | Agentless (API calls) | Agentless (SSH) |
| **Idempotent** | By design | Must write idempotent tasks |
| **Example** | Create EC2, VPC, S3 | Install packages, configure services |

**Used Together:**
1. **Terraform** creates EC2 instances, VPCs, databases
2. **Ansible** configures those servers (install software, set up configs)

---

### Q3: Explain the Terraform workflow.
**Answer:**
```
Write → Init → Plan → Apply → Destroy (when done)
```

```bash
# Step 1: Write configuration files (.tf)
# Step 2: Initialize — download providers, modules
terraform init

# Step 3: Plan — preview changes
terraform plan

# Step 4: Apply — create/modify infrastructure
terraform apply

# Step 5: Destroy — tear down everything
terraform destroy
```

```
terraform init
    ↓
Downloads providers (AWS, GCP, etc.)
Downloads modules
Initializes backend (state storage)
    ↓
terraform plan
    ↓
Reads state file
Compares desired state vs actual state
Shows what will be: + created, ~ modified, - destroyed
    ↓
terraform apply
    ↓
Creates/modifies/destroys resources
Updates state file
    ↓
terraform destroy
    ↓
Destroys all resources in state
```

---

### Q4: What is Terraform State?
**Answer:**
The **state file** (`terraform.tfstate`) is a JSON file that maps your Terraform configuration to real-world resources.

```
terraform.tfstate contains:
├── Resource mappings (config → real world)
│   e.g., aws_instance.web → i-1234567890
├── Metadata (dependencies, attributes)
├── Resource attributes (IP addresses, ARNs, etc.)
└── Sensitive data (passwords, keys) ← IMPORTANT!
```

**Why State Matters:**
- Terraform knows what exists vs what needs to be created
- Without state, Terraform would try to recreate everything
- State enables `terraform plan` to show accurate diffs

**State Best Practices:**
1. **NEVER commit state to Git** — Contains sensitive data
2. **Use remote backend** (S3 + DynamoDB) for team collaboration
3. **Enable state locking** — Prevent concurrent modifications
4. **Enable encryption** — State contains secrets

```hcl
# Remote backend configuration
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"    # State locking
    encrypt        = true                  # Encryption at rest
  }
}
```

---

### Q5: What are Terraform Providers?
**Answer:**
Providers are plugins that let Terraform interact with APIs (AWS, GCP, Azure, Kubernetes, etc.).

```hcl
# Specify required providers
terraform {
  required_version = ">= 1.5"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"    # >= 5.0, < 6.0
    }
  }
}

# Configure the provider
provider "aws" {
  region  = "us-east-1"
  profile = "default"

  default_tags {
    tags = {
      Environment = "production"
      ManagedBy   = "terraform"
    }
  }
}

# Multiple providers (multi-region)
provider "aws" {
  alias  = "us_west"
  region = "us-west-2"
}

resource "aws_instance" "west_server" {
  provider = aws.us_west
  # ...
}
```

---

## SECTION 2: HCL (HashiCorp Configuration Language)

### Q6: Write a basic Terraform configuration to create AWS infrastructure.
**Answer:**

```hcl
# main.tf — Create a VPC, subnet, and EC2 instance

# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "${var.project}-vpc"
  }
}

# Public Subnet
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = "${var.region}a"
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project}-public-subnet"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.project}-igw"
  }
}

# Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.project}-public-rt"
  }
}

# Route Table Association
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# Security Group
resource "aws_security_group" "web" {
  name   = "${var.project}-web-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.my_ip]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "${var.project}-web-sg"
  }
}

# EC2 Instance
resource "aws_instance" "web" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = var.key_name

  user_data = <<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Hello from Terraform!</h1>" > /var/www/html/index.html
  EOF

  tags = {
    Name = "${var.project}-web-server"
  }
}
```

```hcl
# variables.tf
variable "region" {
  description = "AWS Region"
  type        = string
  default     = "us-east-1"
}

variable "project" {
  description = "Project name"
  type        = string
  default     = "myproject"
}

variable "vpc_cidr" {
  description = "VPC CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidr" {
  description = "Public subnet CIDR"
  type        = string
  default     = "10.0.1.0/24"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "ami_id" {
  description = "Amazon Machine Image ID"
  type        = string
}

variable "key_name" {
  description = "SSH key pair name"
  type        = string
}

variable "my_ip" {
  description = "Your IP for SSH access"
  type        = string
}
```

```hcl
# outputs.tf
output "instance_public_ip" {
  description = "Public IP of the web server"
  value       = aws_instance.web.public_ip
}

output "instance_id" {
  value = aws_instance.web.id
}

output "vpc_id" {
  value = aws_vpc.main.id
}
```

```hcl
# terraform.tfvars
region       = "us-east-1"
project      = "demo"
ami_id       = "ami-0c02fb55956c7d316"
key_name     = "my-key-pair"
my_ip        = "203.0.113.50/32"
```

---

### Q7: Explain Variables in Terraform.
**Answer:**

**Variable Types:**
```hcl
# String
variable "region" {
  type    = string
  default = "us-east-1"
}

# Number
variable "instance_count" {
  type    = number
  default = 2
}

# Boolean
variable "enable_monitoring" {
  type    = bool
  default = true
}

# List
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

# Map
variable "instance_tags" {
  type = map(string)
  default = {
    Environment = "production"
    Team        = "devops"
  }
}

# Object
variable "server_config" {
  type = object({
    name          = string
    instance_type = string
    ami           = string
  })
}
```

**Variable Precedence (highest to lowest):**
1. `-var` or `-var-file` command line flags
2. `*.auto.tfvars` files
3. `terraform.tfvars` file
4. Environment variables (`TF_VAR_name`)
5. Default values in variable definition

```bash
# Ways to set variables
terraform apply -var="region=us-west-2"
terraform apply -var-file="prod.tfvars"
export TF_VAR_region="us-west-2"
```

---

### Q8: What are Outputs in Terraform?
**Answer:**
Outputs display values after `terraform apply` and can be referenced by other modules.

```hcl
output "instance_ip" {
  description = "Public IP of the instance"
  value       = aws_instance.web.public_ip
}

output "db_password" {
  description = "Database password"
  value       = random_password.db.result
  sensitive   = true                        # Hide in output
}

# Access outputs
# terraform output
# terraform output instance_ip
# terraform output -json
```

---

## SECTION 3: TERRAFORM FEATURES

### Q9: What is `terraform plan` vs `terraform apply`?
**Answer:**

| Command | Purpose | Makes Changes? |
|---------|---------|---------------|
| `terraform plan` | Preview what will happen | No (read-only) |
| `terraform apply` | Execute the changes | Yes |

```bash
# Plan only
terraform plan
# Shows: + (create), ~ (modify), - (destroy)

# Apply with auto-approve (CI/CD)
terraform apply -auto-approve

# Apply specific plan file
terraform plan -out=tfplan
terraform apply tfplan

# Target specific resource
terraform apply -target=aws_instance.web
```

---

### Q10: What are Data Sources?
**Answer:**
Data sources let you **fetch information** about existing resources (not managed by your Terraform code).

```hcl
# Get latest Amazon Linux 2 AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Use it in a resource
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id    # Reference data source
  instance_type = "t3.micro"
}

# Get current AWS account info
data "aws_caller_identity" "current" {}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}

# Get existing VPC
data "aws_vpc" "existing" {
  tags = {
    Name = "production-vpc"
  }
}
```

---

### Q11: What are Terraform Modules?
**Answer:**
Modules are **reusable packages** of Terraform configuration. Like functions in programming.

```
modules/
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── ec2/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── rds/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

```hcl
# Using a local module
module "vpc" {
  source = "./modules/vpc"
  
  vpc_cidr   = "10.0.0.0/16"
  project    = "myproject"
  environment = "production"
}

module "web_server" {
  source = "./modules/ec2"
  
  subnet_id     = module.vpc.public_subnet_id    # Reference module output
  instance_type = "t3.micro"
}

# Using a remote module (Terraform Registry)
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"
  
  name = "my-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
  
  enable_nat_gateway = true
}
```

---

### Q12: What are the most important Terraform commands?
**Answer:**
```bash
terraform init          # Initialize (download providers, modules)
terraform plan          # Preview changes
terraform apply         # Apply changes
terraform destroy       # Destroy all resources
terraform validate      # Validate configuration syntax
terraform fmt           # Format code (indentation, style)
terraform output        # Show outputs
terraform state list    # List resources in state
terraform state show aws_instance.web  # Show specific resource
terraform import aws_instance.web i-123    # Import existing resource
terraform workspace list    # List workspaces
terraform workspace new dev # Create new workspace
terraform graph         # Generate dependency graph
terraform console       # Interactive console for expressions
terraform refresh       # Update state with real infrastructure
```

---

### Q13: What is `terraform import`?
**Answer:**
`terraform import` brings existing infrastructure under Terraform management.

```bash
# Step 1: Write the resource block in your .tf file
resource "aws_instance" "existing_server" {
  # Will be filled after import
}

# Step 2: Import the existing resource
terraform import aws_instance.existing_server i-1234567890abcdef0

# Step 3: Run terraform plan to see the config Terraform expects
terraform plan

# Step 4: Fill in the resource block to match actual configuration
# (Copy attributes from terraform state show)
```

**Use Case:** You have manually created resources and want to manage them with Terraform.

---

### Q14: What are Terraform Workspaces?
**Answer:**
Workspaces allow you to manage multiple environments (dev, staging, prod) with the same configuration.

```bash
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod
terraform workspace list
terraform workspace select prod
terraform workspace show        # Current workspace
```

```hcl
# Use workspace name in configuration
resource "aws_instance" "web" {
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t3.micro"
  
  tags = {
    Environment = terraform.workspace
  }
}
```

---

### Q15: What is the difference between `count` and `for_each`?
**Answer:**

```hcl
# COUNT — Create multiple identical resources
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-123456"
  instance_type = "t3.micro"
  
  tags = {
    Name = "web-${count.index}"    # web-0, web-1, web-2
  }
}
# Reference: aws_instance.web[0], aws_instance.web[1]

# FOR_EACH — Create resources from a map/set (more flexible)
variable "servers" {
  default = {
    web    = "t3.micro"
    api    = "t3.small"
    worker = "t3.medium"
  }
}

resource "aws_instance" "servers" {
  for_each      = var.servers
  ami           = "ami-123456"
  instance_type = each.value
  
  tags = {
    Name = each.key    # web, api, worker
  }
}
# Reference: aws_instance.servers["web"], aws_instance.servers["api"]
```

| Feature | count | for_each |
|---------|-------|----------|
| Input | Number | Map or Set |
| Index | Numeric (0, 1, 2) | Key name |
| Deletion | Reorders (problematic) | Specific key (safe) |
| Best For | Identical resources | Unique resources |

**Best Practice:** Prefer `for_each` over `count` because removing an item from the middle of a count list causes all subsequent resources to be recreated.

---

## SECTION 4: SCENARIO-BASED QUESTIONS

### Q16: Someone manually changed an AWS resource. What happens?
**Answer:**
This is called **configuration drift**.

```bash
# Terraform detects drift on next plan/apply
terraform plan
# Will show: ~ (update) to bring resource back to desired state

# To update state without changing resources
terraform refresh    # (deprecated, but still works)
terraform apply -refresh-only

# Options:
# 1. Let Terraform fix it (terraform apply) — recommended
# 2. Update your Terraform code to match the manual change
# 3. Import the resource if it's completely new
```

---

### Q17: The state file got corrupted or lost. What do you do?
**Answer:**
```bash
# If using remote backend (S3)
# 1. Check if S3 versioning is enabled — recover previous version
# 2. If not, you must re-import all resources

# Re-import example
terraform import aws_instance.web i-1234567890
terraform import aws_vpc.main vpc-abcdef123
# Repeat for every resource...

# Prevention:
# - ALWAYS use remote backend
# - Enable S3 versioning
# - Enable DynamoDB state locking
# - Never edit state file manually
# - Use terraform state commands for state operations
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| Terraform | IaC tool, declarative, multi-cloud |
| HCL | HashiCorp Configuration Language |
| State | Maps config to real resources, sensitive! |
| Provider | Plugin for AWS/GCP/Azure API |
| Resource | Infrastructure object (EC2, VPC, etc.) |
| Data Source | Read existing resource info |
| Variable | Input parameters |
| Output | Exported values |
| Module | Reusable config package |
| Plan | Preview changes (dry run) |
| Apply | Execute changes |
| Destroy | Delete all resources |
| Remote Backend | S3 + DynamoDB for team use |
| Import | Bring existing resources under management |
| for_each vs count | for_each preferred (stable keys) |
| Workspace | Manage multiple environments |

---
