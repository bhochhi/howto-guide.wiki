### Agenda: Terraform as an Infrastructure-as-Code (IaC) tool for provisioning and managing AWS resources 
1. Understand Terraform basics and its key components.
2. Write and apply Terraform configurations to provision AWS resources.
3. Learn essential Terraform concepts like data sources, variables, outputs, and modules.
4. Explore advanced topics like state file management and rolling back changes.

#### **1. Introduction to Terraform**
- **What is Terraform?**
  - Open-source IaC tool by HashiCorp.
  - Multi-cloud support.
  - Uses declarative syntax to define infrastructure.

- **Why Terraform for AWS?**
  - Simplifies infrastructure provisioning.
  - Supports version control and collaboration.
  - Allows for multi-cloud management if needed in the future.

- **Terraform Workflow Overview**
  1. Write configurations in `.tf` files.
  2. Initialize Terraform using `terraform init`.
  3. Plan infrastructure changes using `terraform plan`.
  4. Apply changes using `terraform apply`.
  5. Manage the state using the Terraform state file.

#### **2. Setting Up Terraform**
- **Prerequisites**
  1. Install Terraform: Download from [[Terraform Downloads](https://www.terraform.io/downloads)](https://www.terraform.io/downloads).
  2. AWS CLI installed and configured with credentials.
  3. Basic knowledge of AWS services and access to an AWS account.

- **Setup AWS Credentials**
  Ensure AWS credentials are available via environment variables or AWS CLI.
  ```bash
  export AWS_ACCESS_KEY_ID=<your-access-key>
  export AWS_SECRET_ACCESS_KEY=<your-secret-key>
  ```

---

#### **3. Provisioning a Simple AWS Resource**
- **Example: Creating an S3 Bucket**

1. **Write Configuration File (`main.tf`)**
   ```hcl
   provider "aws" {
     region = "us-east-1"
   }

   resource "aws_s3_bucket" "example" {
     bucket = "my-terraform-example-bucket"
     acl    = "private"

     tags = {
       Name        = "ExampleBucket"
       Environment = "Development"
     }
   }
   ```

2. **Terraform Commands**
   - Initialize Terraform:
     ```bash
     terraform init
     ```
   - Plan the configuration:
     ```bash
     terraform plan
     ```
   - Apply the configuration:
     ```bash
     terraform apply
     ```

3. **Verify the Resource**
   - Check the S3 bucket in the AWS Management Console.

---

#### **4. Terraform Essentials**

- **Variables**
  Define inputs to make the configuration reusable.
  ```hcl
  variable "bucket_name" {
    default = "my-terraform-example-bucket"
  }

  resource "aws_s3_bucket" "example" {
    bucket = var.bucket_name
    acl    = "private"
  }
  ```

- **Data Sources**
  Use data sources to fetch existing resources in AWS.
  ```hcl
  data "aws_ami" "example" {
    most_recent = true
    owners      = ["amazon"]

    filter {
      name   = "name"
      values = ["amzn2-ami-hvm-*-x86_64-gp2"]
    }
  }

  resource "aws_instance" "example" {
    ami           = data.aws_ami.example.id
    instance_type = "t2.micro"
  }
  ```

- **Outputs**
  Share important information from your infrastructure.
  ```hcl
  output "bucket_arn" {
    value = aws_s3_bucket.example.arn
  }
  ```

---

#### **5. Advanced Topics**

- **Terraform State File**
  - Purpose: Tracks the current state of your resources.
  - Location: Default is `terraform.tfstate` in the working directory.
  - Example: Remote state storage using AWS S3:
    ```hcl
    terraform {
      backend "s3" {
        bucket         = "my-terraform-state"
        key            = "terraform.tfstate"
        region         = "us-east-1"
      }
    }
    ```

- **Managing State**
  - Check current state:
    ```bash
    terraform state list
    ```
  - Import existing resources into the state:
    ```bash
    terraform import aws_s3_bucket.example my-existing-bucket
    ```

- **Rolling Back to Previous State**
  1. Keep backups of the state file.
  2. Restore manually or via a backup state file.
     ```bash
     cp terraform.tfstate.backup terraform.tfstate
     terraform apply
     ```

- **Terraform Modules**
  - Modularize configurations for reusability.
  - Example module structure:
    ```
    modules/
      s3/
        main.tf
        variables.tf
        outputs.tf
    ```

---

#### **6. Practice Assignments**
1. Provision an EC2 instance with a security group allowing SSH and HTTP.
2. Use data sources to fetch the latest Amazon Linux AMI and use it in your EC2 configuration.
3. Create a module for an S3 bucket that accepts bucket name and tags as variables.

---

#### **7. Resources and References**
- [[Terraform Documentation](https://www.terraform.io/docs)](https://www.terraform.io/docs)
- [[AWS Terraform Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [[Hands-On Labs](https://learn.hashicorp.com/)](https://learn.hashicorp.com/)

---

This guide provides a structured approach to introducing Terraform basics on AWS and progresses to more advanced topics. Let me know if you'd like additional examples or clarifications!
