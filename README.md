# AWS-WordPress-Disaster-Recovery-Lab
AWS WordPress Disaster Recovery Lab — UMGC Cloud Networking Unit 4 Documents the full DR lifecycle using Terraform IaC and Bash automation scripts on AWS CloudShell, including infrastructure deployment, backup, disaster simulation, automated recovery, and verification.
# ☁️ AWS WordPress Disaster Recovery Lab
### UMGC Cloud Networking — Unit 4 | Infrastructure as Code + DR Automation

![AWS](https://img.shields.io/badge/AWS-CloudShell-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-v1.5.7-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-Deployed-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Status](https://img.shields.io/badge/Recovery-100%25%20Successful-28a745?style=for-the-badge)

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Lab Walkthrough](#lab-walkthrough)
  - [Step 1 — Environment Setup](#step-1--environment-setup)
  - [Step 2 — Install & Verify Terraform](#step-2--install--verify-terraform)
  - [Step 3 — Deploy Baseline WordPress Infrastructure](#step-3--deploy-baseline-wordpress-infrastructure)
  - [Step 4 — Run the Backup Script](#step-4--run-the-backup-script)
  - [Step 5 — Simulate a Disaster](#step-5--simulate-a-disaster)
  - [Step 6 — Recover the Environment](#step-6--recover-the-environment)
  - [Step 7 — Verify Successful Recovery](#step-7--verify-successful-recovery)
- [Key Outcomes](#key-outcomes)
- [References](#references)

---

## 📌 Project Overview

This lab demonstrates a real-world **Disaster Recovery (DR)** workflow for a cloud-hosted WordPress application running on AWS. Using Terraform for Infrastructure as Code (IaC) and a suite of Bash automation scripts, the lab walks through the full DR lifecycle:

> **Backup → Simulate Failure → Recover → Verify**

The goal is to prove that a structured DR plan can protect business continuity by restoring a production-like environment with **zero manual intervention** after a simulated regional outage or service failure.

**Core concepts demonstrated:**
- Infrastructure provisioning with Terraform
- S3-backed configuration storage for DR
- ECS target group manipulation to simulate service failure
- Automated recovery via load balancer re-registration
- End-to-end verification of application availability

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          AWS Region (us-east-1)                      │
│                                                                       │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │                        VPC                                   │   │
│   │                                                               │   │
│   │   ┌──────────────┐        ┌──────────────────────────────┐  │   │
│   │   │  Public       │        │     Private Subnets           │  │   │
│   │   │  Subnet       │        │                               │  │   │
│   │   │               │        │  ┌────────────┐               │  │   │
│   │   │  ┌─────────┐  │        │  │ ECS Cluster│               │  │   │
│   │   │  │   ALB   │──┼────────┼─▶│ (WordPress)│               │  │   │
│   │   │  │(wp-alb- │  │        │  │ Tasks:     │               │  │   │
│   │   │  │ tf)     │  │        │  │10.0.2.243  │               │  │   │
│   │   │  └─────────┘  │        │  │10.0.3.254  │               │  │   │
│   │   │       │        │        │  └────────────┘               │  │   │
│   │   └───────┼────────┘        │        │                      │  │   │
│   │           │                 │  ┌─────▼──────┐               │  │   │
│   │           │                 │  │  RDS MariaDB│               │  │   │
│   │           │                 │  │  (Port 3306)│               │  │   │
│   │      Internet               │  └────────────┘               │  │   │
│   │           │                 └──────────────────────────────┘  │   │
│   └───────────┼──────────────────────────────────────────────────┘   │
│               │                                                        │
│   ┌───────────▼──────────────────────────────────────────────────┐   │
│   │              S3 Bucket (DR Config & Script Storage)           │   │
│   │         wp-alb-tf-disaster-recovery-XXXXXXXXX                 │   │
│   └──────────────────────────────────────────────────────────────┘   │
│                                                                        │
│   ┌──────────────────────────────────────────────────────────────┐   │
│   │                     AWS CloudShell                            │   │
│   │   setup.sh │ backup.sh │ simulate_disaster.sh │ recover.sh   │   │
│   └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### DR Workflow Diagram

```
  [Healthy State]
       │
       ▼
  ┌─────────┐     backup.sh          ┌─────────────────┐
  │WordPress│ ──────────────────────▶│  S3 DR Backup   │
  │  (Live) │   Capture ALB config   │  (config.txt)   │
  └─────────┘                        └─────────────────┘
       │
       ▼
  ┌─────────────────┐
  │simulate_         │   Deregister ECS targets from ALB
  │disaster.sh      │──▶  HTTP 503 confirmed ✅
  └─────────────────┘
       │
       ▼
  ┌─────────────────┐
  │  recover.sh     │   Re-register targets → Health check → Verify
  └─────────────────┘
       │
       ▼
  [Restored State]  ──▶  WordPress Dashboard accessible ✅
```

---

## ✅ Prerequisites

Before running this lab, ensure you have the following:

| Requirement | Details |
|---|---|
| AWS Account | With CloudShell access enabled |
| IAM Permissions | ECS, ELB, S3, RDS, VPC, EC2 |
| Terraform | v1.5.7 (installed during lab — see Step 2) |
| Lab Package | `unit4_disaster_recovery.zip` |
| AWS Region | `us-east-1` (N. Virginia) |

---

## 📁 Project Structure

```
unit4_disaster_recovery/
├── setup.sh                # Provisions the S3 DR bucket and stages scripts
├── backup.sh               # Captures ALB config and uploads to S3
├── simulate_disaster.sh    # Deregisters ECS targets to simulate an outage
├── recover.sh              # Re-registers targets and verifies site health
├── cleanup.sh              # Tears down all provisioned resources
└── terraform/
    ├── main.tf             # Core AWS resource definitions
    ├── variables.tf        # Input variable declarations
    ├── outputs.tf          # ALB DNS, WordPress URL, RDS endpoint outputs
    └── terraform.tfstate   # State file (auto-generated)
```

---

## 🚀 Lab Walkthrough

### Step 1 — Environment Setup

Upload and extract the lab package inside **AWS CloudShell**, then make all scripts executable and run `setup.sh`.

```bash
# Upload unit4_disaster_recovery.zip via CloudShell Actions > Upload file

# Extract the package
unzip unit4_disaster_recovery.zip
cd unit4_disaster_recovery

# Make all scripts executable
chmod +x *.sh

# Run setup to provision the S3 DR bucket
./setup.sh
```

**Expected output:**
```
WordPress Disaster Recovery - Setup
=====================================
Creating S3 bucket for disaster recovery...
Bucket "wp-alb-tf-disaster-recovery-XXXXXXXXX" created successfully.
Setup completed successfully!
Next step: Run bash ./backup.sh to create a backup of the ELB configuration.
```

> ✅ **Checkpoint:** The S3 bucket is created and the DR environment is staged.

---

### Step 2 — Install & Verify Terraform

CloudShell may not have Terraform pre-installed. Download, extract, and install it manually.

```bash
# Download Terraform binary
curl -O https://releases.hashicorp.com/terraform/1.5.7/terraform_1.5.7_linux_amd64.zip

# Unzip (note: the file may rename itself with a .1 suffix)
unzip terraform_1.5.7_linux_amd64.zip.1

# Move binary to PATH
sudo mv terraform /usr/local/bin/

# Confirm installation
terraform -version
# Expected: Terraform v1.5.7 on linux_amd64
```

**Initialize Terraform providers and backend:**

```bash
terraform init
```

**Expected output:**
```
Terraform has been successfully initialized!
- Using previously-installed hashicorp/aws v5.40.0
- Using previously-installed hashicorp/template v2.2.0
```

> ✅ **Checkpoint:** Terraform v1.5.7 installed. Backend and providers initialized.

> ⚠️ **Note:** The CLI may warn that a newer version (v1.14.4) exists. The installed version is fully functional for this lab.

---

### Step 3 — Deploy Baseline WordPress Infrastructure

Run `terraform apply` to provision all 22 AWS resources that make up the WordPress environment.

```bash
terraform apply
# Type 'yes' when prompted to approve the plan
```

**Resources provisioned:**
- VPC + Public/Private Subnets
- Security Groups (ALB, ECS, RDS)
- Application Load Balancer (ALB) + Target Group
- ECS Cluster + Task Definitions + Service
- RDS MariaDB Instance (Port 3306)
- IAM Roles, CloudWatch Log Groups

**Expected output (truncated):**
```
Apply complete! Resources: 22 added, 0 changed, 0 destroyed.

Outputs:
  alb_arn         = "arn:aws:elasticloadbalancing:us-east-1:..."
  elb_dns         = "wp-alb-tf-1929520937.us-east-1.elb.amazonaws.com"
  wordpress_url   = "http://wp-alb-tf-1929520937.us-east-1.elb.amazonaws.com/"
  rds_endpoint    = "my-mariadb-db.c176y0wos99f.us-east-1.rds.amazonaws.com:3306"
  ecs_cluster_name = "ecs-wordpress"
```

> ✅ **Checkpoint:** WordPress is live and accessible via the ALB DNS URL.

---

### Step 4 — Run the Backup Script

Navigate to the disaster recovery directory and execute `backup.sh`.

```bash
cd ~/unit4_disaster_recovery
./backup.sh
```

When prompted, **enter `1`** to select the WordPress load balancer.

**What the script does:**
1. Lists available load balancers in the account
2. Verifies the WordPress site is reachable (expects HTTP 200/302)
3. Captures the ALB ARN, target group, and registered ECS targets
4. Uploads `config.txt` to the S3 DR bucket

**Expected output:**
```
Finding load balancers...
  1: wp-alb-tf
Enter the number of the WordPress load balancer to back up: 1
Found 1 target group(s) attached to the load balancer.
Target group: wp-alb-tg-tf
Backup completed successfully!
```

> ✅ **Checkpoint:** ALB configuration captured and stored in S3.

---

### Step 5 — Simulate a Disaster

Run `simulate_disaster.sh` to trigger a controlled outage by deregistering ECS targets from the ALB.

```bash
./simulate_disaster.sh
```

**What the script does:**
1. Reads the backed-up ALB config from S3
2. Deregisters ECS task IPs from the load balancer target group
3. Verifies the site is down by confirming a non-200 HTTP response

**Expected output:**
```
Deregistering target 10.0.3.254
Deregistering target 10.0.2.243
Testing website after disaster...
WordPress website has been made unavailable to simulate a disaster.

Disaster simulation completed!
HTTP code: 302 (site unreachable / returning 5xx)

Next step: Run bash ./recover.sh to recover WordPress from backup.
```

> ✅ **Checkpoint:** Disaster successfully simulated. WordPress is down (HTTP 503).

---

### Step 6 — Recover the Environment

Execute `recover.sh` to re-register the ECS targets and restore the WordPress service.

```bash
./recover.sh
```

**What the script does:**
1. Reads target configuration from the S3 backup
2. Re-registers ECS task IPs (10.0.2.243, 10.0.3.254) back into the ALB target group
3. Polls the target health status until targets are marked `healthy`
4. Verifies the WordPress site is accessible (HTTP 200/302)

**Expected output:**
```
WordPress Disaster Recovery - Recovery
========================================
Extracting configuration variables...
Testing website before recovery...
Website is currently down (HTTP code: 503)
Re-registering targets to load balancer target groups...
Processing target group: wp-alb-tg-tf
Successfully registered target 10.0.2.243
Successfully registered 1 target(s) to target group wp-alb-tg-tf
Waiting for targets to be registered and healthy (this may take a minute)...
```

> ✅ **Checkpoint:** ECS targets re-registered. Waiting for health checks to pass.

---

### Step 7 — Verify Successful Recovery

Once `recover.sh` completes, open the WordPress URL in a browser:

```
http://wp-alb-tf-<YOUR-ID>.us-east-1.elb.amazonaws.com/
```

You should see the **WordPress installation page**, confirming the application layer is fully restored.

Complete the WordPress setup and log in to the **Admin Dashboard** to confirm full functionality.

**Verification checklist:**
- [ ] WordPress installation page loads
- [ ] Admin account created successfully
- [ ] WordPress Dashboard accessible
- [ ] Site health status shows no critical errors

> ✅ **Checkpoint:** Full end-to-end recovery verified. WordPress is operational.

---

### 🧹 Cleanup (Important — Avoid Unwanted AWS Charges)

When the lab is complete, run `cleanup.sh` followed by `terraform destroy` to tear down all resources.

```bash
./cleanup.sh

# Then destroy all Terraform-managed infrastructure
terraform destroy
# Type 'yes' when prompted
```

---

## 📊 Key Outcomes

| Phase | Script | Result |
|---|---|---|
| Setup | `setup.sh` | S3 DR bucket provisioned |
| Backup | `backup.sh` | ALB config stored in S3 |
| Disaster | `simulate_disaster.sh` | HTTP 503 confirmed |
| Recovery | `recover.sh` | Targets re-registered, site restored |
| Verification | Browser | WordPress Dashboard accessible |

**AWS Resources Provisioned:** 22 total
**Recovery Time (automated):** ~2–3 minutes
**Manual steps required during recovery:** 0

---

## 📚 References

- [AWS Disaster Recovery Workloads Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws)
- [AWS Well-Architected Framework – Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3)
- [Elastic Load Balancing Documentation](https://docs.aws.amazon.com/elasticloadbalancing)
- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/ecs)
- [Amazon RDS User Guide](https://docs.aws.amazon.com/rds)
- [HashiCorp Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Best Practices for IaC](https://developer.hashicorp.com/terraform/language/best-practices)
- Brikman, Y. (2022). *Terraform: Up & Running* (3rd ed.). O'Reilly Media.
- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)
- [Cloud Security Alliance — Cloud Controls Matrix v4](https://cloudsecurityalliance.org/artifacts/cloud-controls-matrix-v4)

---

<div align="center">

**UMGC Cloud Networking | Unit 4 — Disaster Recovery Lab**
*Demonstrating resilience, continuity, and automated recovery on AWS*

</div>
