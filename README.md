# Dexter CyberLab – Cloud Infrastructure Challenge

**Candidate:** Caleb Adaofuoyi Ogwuche  
**Role:** Cloud & Infrastructure Engineer  
**GitHub:** https://github.com/Calito55831

---

## Repository Structure
---

## Part 1 — Architecture Design

### Scenario
Design and provision cloud infrastructure for a Nigerian fintech digital wallet backend handling user accounts, transactions, and KYC on AWS.

### VPC Design
- **CIDR:** `10.0.0.0/16` across 2 Availability Zones (`eu-west-1a`, `eu-west-1b`)
- **Public subnets** (`10.0.1.0/24`, `10.0.2.0/24`) — host the Application Load Balancer only
- **Private subnets** (`10.0.10.0/24`, `10.0.11.0/24`) — host ECS Fargate tasks and RDS; no direct internet exposure
- **Internet Gateway** — outbound for public subnets
- **NAT Gateway** — outbound for private subnets without inbound exposure
- **Route tables** — public routes via IGW, private routes via NAT

### Compute — ECS Fargate
Chosen over EKS or EC2 because:
- No server management or patching overhead
- Per-task billing — cost scales with actual usage
- Native AWS integration with IAM, Secrets Manager, and CloudWatch
- EKS adds orchestration complexity not justified at this stage

ECS tasks run in private subnets, reachable only through the ALB. Desired count set to 2 for baseline HA across AZs.

### Database — RDS PostgreSQL
- Multi-AZ enabled — automatic failover if primary fails
- Storage encryption enabled using AWS-managed KMS key
- Automated backups — 7-day retention, daily at 03:00 UTC
- Deletion protection enabled
- Publicly accessible: false — accessible only from ECS security group on port 5432
- Final snapshot taken on deletion

### Load Balancing & Scaling
- ALB in public subnets routes HTTP traffic to ECS tasks
- Target group health checks on `/health` — unhealthy tasks deregistered automatically
- Traffic spread across tasks in both AZs

### Secrets Management
- DB credentials stored in AWS Secrets Manager — never hardcoded
- ECS task role scoped to read only `dexter-fintech/*` secrets — least privilege
- Secret contains host, port, username, password, and database name as JSON

### Security Posture
- Security groups enforce strict ingress:
  - ALB SG: accepts 80/443 from internet
  - ECS SG: accepts 8080 from ALB SG only
  - RDS SG: accepts 5432 from ECS SG only
- IAM roles follow least privilege throughout
- No hardcoded credentials anywhere in codebase
- Encryption at rest on RDS

### Cost Awareness
- Fargate: per vCPU/memory second — no idle EC2 cost
- `db.t3.micro` sufficient for early-stage load; upgradeable without downtime
- NAT Gateway per-GB cost minimized by keeping traffic within VPC
- CloudWatch log retention set to 30 days

---

## Part 2 — Terraform IaC

All infrastructure defined in `terraform/`:

| File | Contents |
|------|----------|
| `main.tf` | VPC, subnets, IGW, NAT, route tables, security groups, ALB, ECS cluster, task definition, ECS service, RDS, Secrets Manager |
| `variables.tf` | All input variables with descriptions and defaults |
| `outputs.tf` | ALB DNS, VPC ID, subnet IDs, RDS endpoint, Secrets Manager ARN |
| `terraform.tfvars` | Environment-specific values (gitignored in production) |

**Validated with:**
```bash
terraform init
terraform fmt
terraform validate
# Output: Success! The configuration is valid.
```

---

## Part 3 — Containerization & CI

### Application
Flask API with `/` and `/health` endpoints.

### Dockerfile highlights
- Base image: `python:3.11-slim` — minimal attack surface
- Non-root user enforced — container does not run as root
- Gunicorn as production WSGI server
- Dependency layer cached separately from application code

### Local run
```bash
cd app && docker-compose up
# API available at http://localhost:8080
```

### CI Pipeline — GitHub Actions
On every push to `main` or `develop`:
1. Checkout code
2. Build Docker image
3. Run container
4. Verify `/health` endpoint responds correctly via curl
5. Clean up

✅ Pipeline passing — see Actions tab for run history.

---

## What I Would Add to Make This Production-Ready

- HTTPS — ACM certificate on ALB port 443, HTTP redirected
- WAF — AWS WAF on ALB to filter SQLi, XSS — critical for fintech
- VPC Flow Logs — network-level audit trail
- CloudTrail — API-level audit across the account
- Auto Scaling — ECS Application Auto Scaling tied to ALB request count
- ECR — private container registry instead of public image reference
- Terraform remote state — S3 backend with DynamoDB locking
- Environment separation — separate Terraform workspaces for staging and production
- DKIM/SPF/DMARC — transactional email deliverability for KYC and notifications

## What I Would Improve With More Time

- Terraform modules for reusability across environments
- `terraform plan` step in CI pipeline to catch IaC drift
- Blue/green deployment on ECS via CodeDeploy
- Integration tests beyond the health endpoint check
- Structured JSON logging for better CloudWatch filtering

---

## Submission

- **Repo:** https://github.com/Calito55831/dexter-cyberlab-challenge
- **Submitted to:** moses@dextercyberlab.com
- **Deadline:** July 12, 2026
