# Terraform EC2 + Jenkins CI/CD

This repository has been converted to provide an example Terraform configuration to provision an EC2 instance and a Jenkins pipeline that performs Terraform operations (init, plan, apply) on the Jenkins controller (master).

---

## What you'll get ✅
- `terraform/` — Terraform configuration that creates an EC2 instance with a security group and outputs such as public IP.
- `Jenkinsfile` — Declarative Jenkins pipeline that runs on the **Jenkins master** and executes Terraform commands using AWS credentials stored in Jenkins.

---

## Requirements
- A Jenkins server (controller) with the ability to run shell (`sh`) commands and with Terraform installed.
- An AWS account and an IAM user with permissions to create EC2 and security groups. Prefer an IAM user with least privilege.
- A Jenkins credential for AWS, stored as **Username with password** (`credentialsId`: `aws-creds`) where username = `AWS_ACCESS_KEY_ID` and password = `AWS_SECRET_ACCESS_KEY`.

---

## Terraform structure
- `terraform/main.tf` — resources (aws_instance, aws_security_group)
- `terraform/variables.tf` — variables for `aws_region`, `ami`, `instance_type`, `key_name`.
- `terraform/outputs.tf` — instance outputs (public IP, DNS, instance ID).

> Note: For production use, configure a remote backend (S3 + DynamoDB) for state locking.

---

## Usage (Locally)
1. Install Terraform (v1.3+ recommended).
2. Copy `terraform/terraform.tfvars.example` to `terraform/terraform.tfvars` and update variables (AMI, key_name, region, instance_type).
3. Run:

```bash
# Ubuntu 24.04 (login user: ubuntu)
aws ssm get-parameter --name "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id" --region us-east-1 --query "Parameter.Value" --output text

#instance types your account is allowed
aws ec2 describe-instance-types --filters Name=free-tier-eligible,Values=true --query "InstanceTypes[*].InstanceType" --output text --region us-east-1



cd terraform
terraform init
terraform plan -out=tfplan
terraform apply 


choco install terraform-docs -y
terraform-docs tfvars hcl . > terraform.tfvars


# Generated tfvar file
ami           = "ami-014035e58e83d7505"
aws_region    = "us-east-1"
instance_type = "t3.small" # m7i-flex.large
key_name      = "Test_Key" # without .pem

```

---

## Usage with Jenkins pipeline
1. In Jenkins, create a Pipeline job (Multibranch Pipeline or Pipeline from SCM) pointing to this repo.
2. Add a Jenkins credential (`aws-creds`) of type **Username with password** (username = AWS key, password = AWS secret).
3. Run the pipeline. By default it will:
   - `terraform init` and `terraform plan` (artifacts stored)
   - pause for manual approval (unless `AUTO_APPROVE=true` parameter is passed)
   - apply the plan and archive outputs


---

## Security & Notes ⚠️
- Running Terraform on the Jenkins controller (master) and having the controller manage infrastructure is a deliberate choice with security implications — consider using a dedicated, isolated agent instead.
- Use an AWS IAM user with the minimum required privileges, and prefer remote state backends with locking.

---

# Send email after build completed
Check the SMTP settings under Manage Jenkins → System → Extended E-mail Notification.
--create account and configure with below detail into jenkins
https://mailtrap.io/home
User:     11dfc0af2278c6
Password: 91e0d678724484
Port:     587
Type: SMTP/TCP

Go to test → Configure → Post-build Actions → Editable Email Notification:
Set Project Recipient List to your email address.
   Click Advanced Settings… and scroll down to Triggers.
   Click Add Trigger → Always (or Success if you only want success emails).
   On that trigger, click Advanced and under Send To add Recipient List. You can remove "Developers".
   Save and build again. The console should now say Email was triggered for: Always, followed by Sending email to: you@….
   If it then says "triggered" but no email arrives
