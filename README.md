# AWS VPC Lifecycle Management Using Terraform

![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonwebservices&logoColor=white)
![HCL](https://img.shields.io/badge/Language-HCL-623CE4)
![Region](https://img.shields.io/badge/Region-ap--south--1-blue)
![Lab](https://img.shields.io/badge/Lab-Completed-success)

## Overview

A hands-on Infrastructure as Code (IaC) project demonstrating the lifecycle of an Amazon Virtual Private Cloud (VPC) using Terraform. The lab provisions an AWS VPC, modifies its primary IPv4 CIDR and environment tag, observes Terraform's replacement behavior, inspects the resulting state, and destroys the infrastructure.

**Completed:** December 20, 2026  
**AWS Region:** Asia Pacific (Mumbai) — `ap-south-1`

## Objectives

- Configure the HashiCorp AWS provider and authenticate to AWS.
- Provision a VPC with DNS resolution and DNS hostnames enabled.
- Understand how Terraform handles changes to immutable resource attributes.
- Verify infrastructure changes using Terraform state and the AWS Management Console.
- Safely remove the infrastructure after testing.

## Architecture and lifecycle

```mermaid
flowchart TD
    A["Terraform configuration: main.tf, provider.tf, variable.tf"] --> B["AWS provider"]
    B --> C["AWS VPC: 10.0.0.0/16 • Development"]
    C --> D["Change CIDR and Environment tag"]
    D --> E["Destroy original VPC"]
    E --> F["Create replacement VPC: 192.168.0.0/16 • Testing"]
    F --> G["Verify AWS Console and Terraform state"]
    G --> H["Destroy test VPC"]
```

This project intentionally creates only a standalone VPC, rather than subnets, EC2 instances, gateways, or a production network.

## Technologies used

| Technology | Purpose |
| --- | --- |
| Terraform | Infrastructure provisioning and lifecycle management |
| HashiCorp AWS Provider | Interaction with AWS APIs |
| HCL | Declarative infrastructure configuration |
| AWS VPC | Private virtual network |
| AWS CLI / IAM | Authentication and authorization |
| Cursor / macOS | Local development environment |
| Git / GitHub | Version control and project documentation |

The screenshots show AWS provider **v6.75.0**, selected using the version constraint `~> 6.0`.

## Repository structure

```text
terraform-aws-vpc-lifecycle/
├── main.tf                 # VPC resource configuration
├── provider.tf             # AWS provider configuration
├── variable.tf             # Input variables
├── .terraform.lock.hcl     # Provider dependency lock
├── .gitignore              # Excludes local and sensitive files
├── README.md               # Project documentation
└── screenshots/
    ├── 01-terraform-init-start.png
    ├── 02-terraform-init-success.png
    ├── 03-terraform-plan.png
    ├── 04-terraform-validate.png
    ├── 05-terraform-apply.png
    ├── 06-vpc-creation-success.png
    ├── 07-aws-vpc-verification.png
    ├── 08-update-cidr-and-tags.png
    ├── 09-terraform-replacement-plan.png
    ├── 10-replacement-confirmation.png
    ├── 11-vpc-replacement-success.png
    ├── 12-aws-updated-tags.png
    ├── 13-terraform-state-list.png
    ├── 14-terraform-state-show.png
    ├── 15-terraform-destroy-plan.png
    └── 16-terraform-destroy-success.png
```

Terraform generates its local state file and backup during the workflow. These files should not be committed.

## Prerequisites

- Terraform CLI installed.
- AWS CLI installed.
- An AWS account and an IAM identity with permissions to create, describe, modify, tag, and delete VPC resources.
- AWS credentials configured locally.

Verify the tools and AWS identity:

```bash
terraform version
aws --version
aws configure
aws sts get-caller-identity
```

Prefer temporary credentials or an AWS CLI profile with least-privilege permissions. Never hardcode access keys or secret access keys in Terraform files or upload them to GitHub.

## Terraform configuration

### provider.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

### variable.tf

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "ap-south-1"
}
```

### main.tf — initial configuration

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "Terraform-VPC"
    Environment = "Development"
    Project     = "Terraform-Lifecycle"
  }
}
```

## Implementation

### 1. Initialize and validate Terraform

```bash
terraform fmt
terraform init
terraform validate
```

The AWS provider initialized successfully and configuration validation passed.

```text
Terraform has been successfully initialized!
Success! The configuration is valid.
```

**Screenshot 01: Terraform init start**

`01-terraform-init-start.png`

![Terraform init start](screenshots/01-terraform-init-start.png)

**Screenshot 02: Terraform init success**

`02-terraform-init-success.png`

![Terraform init success](screenshots/02-terraform-init-success.png)

**Screenshot 04: Terraform validate**

`04-terraform-validate.png`

![Terraform validate](screenshots/04-terraform-validate.png)

### 2. Preview and create the initial VPC

```bash
terraform plan
terraform apply
```

Review the plan and enter `yes` when prompted.

Observed results:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

The AWS VPC console confirmed that `Terraform-VPC` was available in Mumbai.

**Screenshot 03: Terraform plan**

`03-terraform-plan.png`

![Terraform plan](screenshots/03-terraform-plan.png)

**Screenshot 05: Terraform apply**

`05-terraform-apply.png`

![Terraform apply](screenshots/05-terraform-apply.png)

**Screenshot 06: Vpc creation success**

`06-vpc-creation-success.png`

![Vpc creation success](screenshots/06-vpc-creation-success.png)

**Screenshot 07: Aws vpc verification**

`07-aws-vpc-verification.png`

![Aws vpc verification](screenshots/07-aws-vpc-verification.png)

### 3. Modify the CIDR block and environment tag

The following configuration was applied in the lab:

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "192.168.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "Terraform-VPC"
    Environment = "Testing"
    Project     = "Terraform-Lifecycle"
  }
}
```

```bash
terraform plan
terraform apply
```

Observed plan:

```text
aws_vpc.main must be replaced
cidr_block = "10.0.0.0/16" -> "192.168.0.0/16" # forces replacement
Plan: 1 to add, 0 to change, 1 to destroy.
```

Observed apply result:

```text
Apply complete! Resources: 1 added, 0 changed, 1 destroyed.
```

The primary IPv4 CIDR cannot be removed from an existing AWS VPC. Terraform therefore destroyed the original VPC and created a replacement with a different VPC ID. The `Environment` tag also changed from `Development` to `Testing` during that same replacement.

> **Important:** Replacing a VPC containing workloads or dependent resources can be disruptive. Always review replacement plans before approval.

**Screenshot 08: Update cidr and tags**

`08-update-cidr-and-tags.png`

![Update cidr and tags](screenshots/08-update-cidr-and-tags.png)

**Screenshot 09: Terraform replacement plan**

`09-terraform-replacement-plan.png`

![Terraform replacement plan](screenshots/09-terraform-replacement-plan.png)

**Screenshot 10: Replacement confirmation**

`10-replacement-confirmation.png`

![Replacement confirmation](screenshots/10-replacement-confirmation.png)

**Screenshot 11: Vpc replacement success**

`11-vpc-replacement-success.png`

![Vpc replacement success](screenshots/11-vpc-replacement-success.png)

**Screenshot 12: Aws updated tags**

`12-aws-updated-tags.png`

![Aws updated tags](screenshots/12-aws-updated-tags.png)

### 4. Inspect Terraform state

```bash
terraform state list
terraform state show aws_vpc.main
```

The state list returned:

```text
aws_vpc.main
```

The resource state confirmed the following configuration:

| Attribute | Verified value |
| --- | --- |
| Resource address | `aws_vpc.main` |
| Region | `ap-south-1` |
| IPv4 CIDR | `192.168.0.0/16` |
| DNS hostnames | Enabled |
| DNS support | Enabled |
| Name | Terraform-VPC |
| Environment | Testing |
| Project | Terraform-Lifecycle |

The AWS Management Console also confirmed the updated tags on the replacement VPC.

**Screenshot 13: Terraform state list**

`13-terraform-state-list.png`

![Terraform state list](screenshots/13-terraform-state-list.png)

**Screenshot 14: Terraform state show**

`14-terraform-state-show.png`

![Terraform state show](screenshots/14-terraform-state-show.png)

### 5. Destroy the infrastructure

```bash
terraform plan -destroy
terraform destroy
```

After reviewing the destruction plan, enter `yes` to confirm.

Observed result:

```text
Plan: 0 to add, 0 to change, 1 to destroy.
Destroy complete! Resources: 1 destroyed.
```

The lab VPC was successfully removed at the end of the project. Running `terraform apply` again with the final configuration would recreate it.

**Screenshot 15: Terraform destroy plan**

`15-terraform-destroy-plan.png`

![Terraform destroy plan](screenshots/15-terraform-destroy-plan.png)

**Screenshot 16: Terraform destroy success**

`16-terraform-destroy-success.png`

![Terraform destroy success](screenshots/16-terraform-destroy-success.png)

## Execution results

| Operation | Added | Changed in place | Destroyed | Result |
| --- | ---: | ---: | ---: | --- |
| Initial VPC creation | 1 | 0 | 0 | Successful |
| CIDR and environment modification | 1 | 0 | 1 | Replacement successful |
| State inspection | — | — | — | Final configuration verified |
| Infrastructure cleanup | 0 | 0 | 1 | Successful |

## Additional experiment: in-place tag updates

The recorded lab changed the CIDR and tag together. To demonstrate an independent in-place update in a future run, first deploy the final configuration, then change **only** the environment tag:

```hcl
Environment = "Production"
```

Keep the CIDR block unchanged at `192.168.0.0/16` and run:

```bash
terraform plan
terraform apply
terraform state show aws_vpc.main
```

Expected result (not recorded in the supplied execution screenshots):

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

A tag-only change should preserve the VPC ID. Run `terraform plan` again without modifying the configuration to test idempotency, then destroy the test infrastructure.

## Terraform lifecycle symbols

| Symbol | Operation |
| --- | --- |
| `+` | Create a resource |
| `~` | Update a resource in place |
| `-` | Destroy a resource |
| `-/+` | Destroy and then create a replacement |
| `+/-` | Create replacement before destroying the original |

## Security and version control

The recommended `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
.terraform.tfstate.lock.info
crash.log
crash.*.log
.env
```

- Commit Terraform configuration files and `.terraform.lock.hcl`.
- Do not commit credentials, state files, state backups, or saved plans.
- Review screenshots and mask AWS account IDs, IAM usernames, ARNs, credentials, and infrastructure identifiers before publishing.
- Review every Terraform plan before applying destructive operations.

## Key learnings

- Declarative infrastructure provisioning with Terraform and HCL.
- AWS provider configuration and input variables.
- CIDR-based VPC replacement and destructive change detection.
- Terraform plan interpretation, state refresh, and resource inspection.
- Tag management and resource lifecycle fundamentals.
- Secure configuration and infrastructure cleanup.

## Future improvements

- Move CIDR blocks and tags into configurable input variables.
- Create public and private subnets across availability zones.
- Add routing, an internet gateway, and appropriate security controls.
- Configure a secure remote backend with state locking.
- Integrate Terraform formatting, validation, and plan checks into GitHub Actions.

## References

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [AWS VPC Terraform resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc)
- [Amazon VPC — Add or remove a CIDR block](https://docs.aws.amazon.com/vpc/latest/userguide/add-ipv4-cidr.html)
- [Terraform configuration style guide](https://developer.hashicorp.com/terraform/language/style)

## Author

**Sathvik M M**  
Cloud & DevOps | Cybersecurity | Infrastructure as Code

- GitHub: [Sathvikmm18](https://github.com/Sathvikmm18)
- Portfolio: [sathvikmm.in](https://sathvikmm.in)

