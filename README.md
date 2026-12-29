# Hybrid Cloud Infrastructure Management System

This project builds a Hybrid Cloud setup by connecting a local Private Cloud (VirtualBox Ubuntu VM) with Public Cloud (AWS Mumbai ap-south-1).

## Architecture
- Private Cloud: Oracle VirtualBox / Vagrant - Ubuntu VM
- Public Cloud: AWS EC2 - Ubuntu 26.04.1 LTS
- Network: VPC, Subnet, Security Group HybridCloud-SG
- Storage: 8 GiB Amazon EBS + S3 Bucket
- Monitoring: Amazon CloudWatch Alarm - HybridCloud-High-CPU-Alarm

## What I Did
1. Designed Hybrid Cloud Architecture
2. Provisioned Local VM and AWS EC2 Instance
3. Configured VPC, Subnet, Security Group and SSH Access
4. Attached and Verified EBS Volume
5. Installed and Configured Apache2 Web Server
6. Verified Connectivity - curl -I returned HTTP/1.1 200 OK
7. Configured CloudWatch Monitoring and Cost-Safety Cleanup

## Tech Stack
AWS EC2 | VPC | S3 | EBS | CloudWatch | Apache2 | Ubuntu Linux | VirtualBox | Vagrant

## Screenshots
![01. Architecture](01-architecture.jpeg)
![02. EC2 Instance](02-ec2.png)
![03. Security Group](03-security-group.png)
![04. EBS Volume](04-ebs.png)
![05. S3 Bucket](05-s3.png)
![06. CloudWatch Alarm](06-cloudwatch-alarm.png)
![07. Website](07-website.jpeg)
![08. Apache Status](08-apache-terminal-status.jpeg)

[09. Click Here to View Project Report PDF](09-hybrid-cloud-report.pdf)
## Key Learning
Sensitive data stays in Private Cloud, scalable apps go to Public Cloud. That is the real power of Hybrid Cloud.
