# Creation of an EC2 Instance in AWS Management Console

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Amazon Linux](https://img.shields.io/badge/Amazon_Linux-2023-232F3E?style=for-the-badge&logo=amazonlinux&logoColor=white)
![Region](https://img.shields.io/badge/Region-ap--south--1_(Mumbai)-00A8E8?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed-00BFA6?style=for-the-badge)

A visual, hands-on AWS lab by **Michael Antony** documenting the complete lifecycle of an Amazon EC2 instance — from launching it in the AWS Management Console to connecting through the browser terminal and terminating it safely to control cost.

## 📄 Documentation

**[📘 Michael_Antony_EC2_Instance_Creation_Infographic.pdf](./Michael_Antony_EC2_Instance_Creation_Infographic.pdf)**

The 19-page infographic PDF contains:

- All 11 AWS Management Console screenshots in systematic order
- Step-by-step procedure and implementation steps for every screenshot
- Production-grade implementation blueprint
- 6 real-time production use cases
- 12 interview questions with production-focused answers
- Troubleshooting guide and final cleanup checklist

## 🧪 Lab Summary

| Item | Detail |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Service | Amazon EC2 |
| Region | Asia Pacific (Mumbai) — `ap-south-1` |
| Availability Zone | `ap-south-1b` |
| AMI | Amazon Linux 2023 |
| Instance type | `t3.micro` (2 vCPU, 1 GiB memory) |
| Instance names | `demo-ec2-instance`, `michael-linux` (terminal practice) |
| Storage | 8 GiB EBS volume |
| Connection method | EC2 Instance Connect (browser) |
| Final state | Terminated after the lab (cost cleanup) |

## 🛠️ Procedure Overview

1. Sign in to the **AWS Management Console** and confirm the account and Region.
2. Open **EC2** and check the dashboard — existing resources, credits and cost.
3. Click **Launch instance**, name the instance and choose the **Amazon Linux 2023 AMI**.
4. Select the **`t3.micro`** instance type, review key-pair and network (VPC/security group) settings.
5. Review the Summary panel and click **Launch instance**.
6. Verify the instance state changes to **Running** and wait for **2/2 status checks** to pass.
7. Read the instance summary — public/private IPv4, public DNS, VPC and subnet.
8. Connect using **EC2 Instance Connect** in the browser.
9. Practise basic Linux commands: `mkdir`, `ls`, `cd ..`, `history`.
10. Use the **Instance state** menu to stop, reboot or terminate.
11. **Terminate** the lab instances and verify no leftover EBS volumes, Elastic IPs or other billable resources remain.

## 💻 Linux Commands Practised

```bash
mkdir mike      # create a directory
mkdir ant       # create another directory
ls              # list files and directories
cd ..           # move to the parent directory (note the space)
history         # view previously executed commands
```

## 🏭 Real-Time Production Use Cases Covered

- Web application / API servers behind an Application Load Balancer
- E-commerce traffic spikes with Auto Scaling Groups
- CI/CD runners and ephemeral dev/test environments
- Batch and data-processing jobs on Spot instances
- Legacy lift-and-shift migrations
- Gaming servers and ML inference on GPU instances

## 🎯 Interview Topics Covered

- EC2 fundamentals and when to choose Lambda/Fargate instead
- AMI vs instance vs EBS snapshot
- Burstable `t3` instances and CPU credits
- Public IP vs private IP vs Elastic IP
- Security groups vs NACLs
- Lost key pair recovery and SSM Session Manager
- Stop vs terminate vs reboot vs hibernate
- Status-check failures and troubleshooting
- High availability with ALB + Auto Scaling across AZs
- Production security and cost optimisation

## 🔐 Production Best Practices Highlighted

- Use an IAM role on the instance — never store access keys on disk
- Prefer SSM Session Manager over open SSH ports
- Least-privilege security groups; never open port 22 to `0.0.0.0/0`
- IMDSv2 required, encrypted EBS volumes, regular OS patching
- CloudWatch monitoring, alarms and AWS Budgets for cost control
- Tag resources with Owner, Project and Environment
- Automate with Terraform/CloudFormation and CI/CD in production

## 👤 Author

**Michael Antony** — Cloud • DevOps • Software Development

- 🌐 Portfolio: [michaelantony-tech.github.io/michael-antony](https://michaelantony-tech.github.io/michael-antony/)
- 💼 LinkedIn: [linkedin.com/in/michael-antony-11a333290](https://www.linkedin.com/in/michael-antony-11a333290)
- 🐙 GitHub: [github.com/michaelantony-tech](https://github.com/michaelantony-tech)

## 📚 Reference

- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)

---

*Created from Michael Antony's own AWS Management Console screenshots — 26 December 2026. Lab instances were terminated after completion.*
