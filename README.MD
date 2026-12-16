# Resilient AWS web service with Terraform

I built this project to learn how to put a website on the internet while keeping its servers private. I also wanted to see how a load balancer and Auto Scaling could keep the site reachable if a server failed.

The application is a static Nginx test page. The focus is the infrastructure around it. One public Application Load Balancer accepts requests. Behind it, an Auto Scaling group runs EC2 instances in private subnets across two Availability Zones. I developed the Terraform module locally with Floci, deployed it to AWS in `us-east-1`, and destroyed the resources after validation to avoid ongoing charges.

[See the AWS deployment evidence](docs/evidence/README.md)

## How a request reaches Nginx

[![One public load balancer spans two public subnets and forwards HTTP requests to private EC2 instances across two Availability Zones.](docs/architecture/aws-resilient-web-service.png)](docs/architecture/aws-resilient-web-service.svg)

Each Availability Zone has one public subnet and one private subnet. The load balancer spans both public subnets and accepts HTTP on port 80. The EC2 security group accepts application traffic only from the load balancer's security group. Visitors can reach Nginx through the load balancer while the instances stay off the public internet.

The public subnets share a route table with a default route to the Internet Gateway. Each private subnet has its own route table with no default internet route. I used VPC endpoints for the AWS services the instances need, so the lab can run without a NAT Gateway.

## How the service handles an unhealthy instance

The load balancer checks the Nginx homepage and normally routes requests to healthy targets. Auto Scaling uses the load balancer's health checks to identify and replace unhealthy instances. The group starts with three instances across two Availability Zones, so the service has more than one place to run.

CloudWatch alarms can adjust capacity between three and four instances based on CPU usage. Terraform sets the starting capacity and lets Auto Scaling manage changes after deployment. The launch template gives replacement instances the same startup steps, and rolling instance refresh allows updates in batches.

## How I access the servers and install software

**Session Manager gives me a terminal on a private server.** I can use it to check whether Nginx is running or read its logs. The SSM agent on EC2 opens an outbound HTTPS connection through the VPC endpoints. I can start a session with my AWS permissions without a public IP on the instance, an inbound SSH port, or an SSH key. [AWS Session Manager documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

There are two interface endpoints because there are two services. The agent uses `ssm` for Systems Manager API calls and `ssmmessages` for session traffic. Each endpoint has one network interface with a private IP in each private subnet. That makes four endpoint network interfaces across the two Availability Zones. [Systems Manager VPC endpoint documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)

**Amazon S3 gives the servers access to the software they need.** At startup, EC2 downloads Nginx from the Amazon Linux 2023 package repository, which AWS hosts in S3. The S3 gateway endpoint adds a route to both private route tables so the instances can download packages without a NAT Gateway. Nginx on EC2 serves the test page. [Amazon Linux repository documentation](https://docs.aws.amazon.com/linux/al2023/ug/live-patching.html) · [S3 gateway endpoint documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

## What I verified in AWS

- The public load balancer returned the Nginx test page, and all three targets were healthy across two Availability Zones.
- The instances had no public IPv4 addresses. All three registered with Systems Manager, and I opened a shell through Session Manager.
- After deployment, Terraform reported no pending changes. I destroyed the AWS resources after testing.

## Tradeoffs and next steps

- **The page is static.** This keeps the proof of concept focused on networking and instance recovery. A service that saves user data would need a separate plan for storage, backups, and recovery.
- **The public listener uses HTTP.** Private subnets limit direct access to EC2, while browser traffic remains unencrypted. I would add an HTTPS listener with an AWS Certificate Manager certificate before serving sensitive traffic.
- **The private subnets have limited outbound access.** The S3 endpoint covers the Amazon Linux repository. If a future application needs a third-party API or repository, I would choose an outbound path for that dependency.
- **The AWS test covered deployment and access.** A useful next test is to stop one instance, send requests during recovery, and record how long Auto Scaling takes to register a healthy replacement. The three-to-four-instance range is sized for the lab, and a load test would help choose capacity for a real workload.
- **Terraform state is local.** If a team used this project, I would move state to encrypted shared storage with locking so two people cannot apply changes at the same time.

## Run the project

Both `environments/aws` and `environments/floci` use the same `modules/web_service` module. The AWS environment uses your local AWS credentials. The Floci environment targets the local emulator.

For AWS, authenticate with a configured AWS CLI profile. If the profile uses single sign-on, run `aws sso login --profile terraform-lab` with your profile name. Review the plan before applying. EC2, the load balancer, and the interface endpoints can incur charges until you destroy them.

```bash
cd environments/aws
export AWS_PROFILE=terraform-lab  # Replace with your profile name.
terraform init
terraform plan
terraform apply
terraform output -raw alb_dns_name
```

Open the returned hostname using `http://`. When you finish testing, run `terraform destroy` from the same directory. Keep credentials and Terraform state out of Git.

For local development, run `docker compose up -d floci` from the repository root. Run `terraform init`, `terraform plan`, and `terraform apply` from `environments/floci` while Floci is listening on port 4566.
