# SAA Project 01 – Highly Available Web Application on AWS

Infrastructure-as-Code project that deploys a production-style, multi-AZ web application on AWS using Terraform.

## Architecture

```
Internet
   │
   ▼
┌─────────────────────────────────────────────────────────────┐
│ Application Load Balancer (public subnets)                  │
│  - HTTP :80                                                 │
│  - Health checks against target group                       │
└──────────────────────────┬──────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│ Private Subnet AZ-a │         │ Private Subnet AZ-b │
│  EC2 (nginx)        │         │  EC2 (nginx)        │
│  Auto Scaling Group │         │  Auto Scaling Group │
└─────────────────────┘         └─────────────────────┘
           │                               │
           └───────────────┬───────────────┘
                           ▼
                    NAT Gateway
                    (outbound only)
```

### Key components

- **VPC** (`10.0.0.0/16`) with DNS support
- **2 Public subnets** + **2 Private subnets** across `eu-west-1a` / `eu-west-1b`
- **Internet Gateway** for public subnet internet access
- **NAT Gateway** + Elastic IP for private subnet outbound access
- **Application Load Balancer** (internet-facing)
- **Target Group** with HTTP health checks
- **Launch Template** (Amazon Linux 2023 + nginx)
- **Auto Scaling Group** (min 2 / desired 2 / max 4)
- **Security Groups** with least privilege:
  - ALB: allows HTTP from `0.0.0.0/0`
  - Instances: allow HTTP only from the ALB security group

## Prerequisites

- Terraform >= 1.9
- AWS CLI v2 configured with credentials that have sufficient permissions
- An AWS account (this project uses the personal account)

## Deploy

```bash
terraform init
terraform plan
terraform apply
```

After apply completes, get the URL:

```bash
terraform output alb_url
```

Open the URL in a browser. You should see a simple page served by nginx. Refreshing may show different Instance IDs / Availability Zones as the load balancer distributes traffic.

## Useful commands

```bash
# Current outputs
terraform output

# ASG status
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names saa-project-01-asg

# Target health
aws elbv2 describe-target-health \
  --target-group-arn $(aws elbv2 describe-target-groups --names saa-project-01-tg --query "TargetGroups[0].TargetGroupArn" --output text)

# Running instances
aws ec2 describe-instances \
  --filters "Name=tag:Project,Values=saa-project-01" \
  --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name,Type:InstanceType,AZ:Placement.AvailabilityZone}" \
  --output table
```

## Destroy

**Important**: The NAT Gateway incurs hourly charges. Destroy the stack when not in use.

```bash
terraform destroy
```

## Cost awareness

Approximate ongoing costs while running (eu-west-1):

| Resource                    | Approx. cost                  |
|-----------------------------|-------------------------------|
| NAT Gateway                 | ~$0.045 / hour                |
| 2 × t3.micro                | Free Tier eligible*           |
| Application Load Balancer   | ~$0.025 / hour + LCU          |
| Data transfer               | Variable                      |

\* Free Tier covers 750 hours/month of t2/t3.micro for the first 12 months of a new account.

## Project structure

```
.
├── main.tf          # All resources
├── variables.tf     # Input variables
├── outputs.tf       # Useful outputs
├── versions.tf      # Terraform & provider constraints
└── README.md
```

## Next improvements (planned)

- Fix user_data so instance metadata is correctly displayed
- Add IAM Instance Profile (remove any need for credentials on the instances)
- Add HTTPS (ACM + listener + HTTP→HTTPS redirect)
- CPU-based scaling policies
- Remote state backend (S3 + DynamoDB)
- Better tagging and naming consistency

## Author

Built as part of preparing for AWS Solutions Architect Associate and DevOps Engineer Professional certifications.
