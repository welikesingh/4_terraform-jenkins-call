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
<<<<<<< HEAD
User:     
Password: 
=======
User:      
Password:  
>>>>>>> ce9d01d (JenkinsfileImproved added to pipeline refinements)
Port:     587
Type: SMTP/TCP

Go to test → Configure → Post-build Actions → Editable Email Notification:
Set Project Recipient List to your email address.
   Click Advanced Settings… and scroll down to Triggers.
   Click Add Trigger → Always (or Success if you only want success emails).
   On that trigger, click Advanced and under Send To add Recipient List. You can remove "Developers".
   Save and build again. The console should now say Email was triggered for: Always, followed by Sending email to: you@….
   If it then says "triggered" but no email arrives


---

# Run this project from Jenkins (Ubuntu, Terraform not installed)

These steps assume Jenkins was installed with apt, runs builds on that same machine, and has its home in `/var/lib/jenkins`.

## 1. Install Terraform on the Ubuntu machine

```bash
sudo apt-get update && sudo apt-get install -y gnupg wget lsb-release git

wget -O- https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt-get update && sudo apt-get install -y terraform

# Check that the jenkins user can run it
sudo -u jenkins -H terraform version
```

## 2. Give Jenkins AWS access

The current `Jenkinsfile` does not use the `aws-creds` credential mentioned above, so set up access this way instead.

**If Jenkins runs on EC2:** attach an IAM role with `AmazonEC2FullAccess` to the instance. No keys are needed.

**If it runs anywhere else:** create an IAM user with `AmazonEC2FullAccess`, generate an access key, then run:

```bash
sudo -u jenkins mkdir -p /var/lib/jenkins/.aws
sudo -u jenkins nano /var/lib/jenkins/.aws/credentials
```

Add this and save:

```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
```

```bash
sudo chmod 700 /var/lib/jenkins/.aws
sudo chmod 600 /var/lib/jenkins/.aws/credentials
```

## 3. Check AWS (us-east-1)

- A key pair named `Test_Key` exists.
- The AMI `ami-014035e58e83d7505` is available.
- A default VPC exists.
- No security group named `web-sg` exists in that VPC.

## 4. Create the Jenkins job

1. Go to **New Item**, enter `terraform-ec2`, and choose **Pipeline**.
2. Tick **Do not allow concurrent builds**.
3. To see the plan before anything is created, tick **This project is parameterized**. Add a Boolean parameter named `APPLY` and leave it unchecked.
4. Under **Pipeline**, set:
   - **Definition:** Pipeline script from SCM
   - **SCM:** Git
   - **Repository URL:** `https://github.com/welikesingh/4_terraform-jenkins-call.git`
   - **Credentials:** none if the repo is public, otherwise your GitHub username and a personal access token
   - **Branch:** `*/main` (the default is `*/master`)
   - **Script Path:** `Jenkinsfile`
5. Save.

## 5. Run it

1. Click **Build with Parameters**, leave `APPLY` unchecked, and review the plan in **Console Output**. It should end with `Plan: 2 to add`.
2. Build again with `APPLY` checked. After this first run, it is checked by default.
3. Open `http://<public_ip>` using the IP from the console output. Allow a few minutes for nginx to start.



## Improvement in JenkinsfileImproved
This JenkinsfileImproved defaults to a plan and asks before changing anything. It also lets you destroy the infrastructure from Jenkins.


After you push it, run one build so Jenkins replaces the old APPLY checkbox with the ACTION list.

# In improved pipeline Each time you rerun
1. Push your change, then build with apply.
2. Read the plan before approving. must be replaced means the EC2 instance will be deleted and recreated, with a new IP. Changing the AMI does this.
3. Build with destroy when you no longer need the instance, to stop the charges.

## Move the Terraform state to S3

By default, the state exists only in the Jenkins workspace. If that is wiped or the job is renamed, the next run tries to create everything again.

The commands below use the job name `terraformInfraProject`. Replace it if your Jenkins job has a different name.

1. In AWS, create a private S3 bucket in `us-east-1` with **versioning enabled**.
2. Give the Jenkins IAM user or role `s3:ListBucket` on the bucket, and `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on its objects.
3. On the Jenkins machine, create the backend file:

   ```bash
   sudo -u jenkins nano /var/lib/jenkins/workspace/terraformInfraProject/terraform/backend.tf
   ```

   ```hcl
   terraform {
     backend "s3" {
       bucket       = "YOUR_BUCKET_NAME"
       key          = "terraformInfraProject/terraform.tfstate"
       region       = "us-east-1"
       encrypt      = true
       use_lockfile = true # needs Terraform 1.10+
     }
   }
   ```

4. Copy the existing state to S3, answering `yes` if prompted:

   ```bash
   sudo -u jenkins -H bash -c 'cd /var/lib/jenkins/workspace/terraformInfraProject/terraform && terraform init -migrate-state'
   ```

5. Commit the same `backend.tf` to the repo's `terraform/` folder **before the next build**.
