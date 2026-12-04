## Hi, I'm Michelle! 👋

**Security Analyst | Vulnerability Management & Cloud Security | AWS • Azure • Terraform • Python | CompTIA Security+ • CySA+ • AZ-104 (in progress)**

I help businesses use the cloud safely without overspending. I build secure, repeatable infrastructure as code on AWS and Azure, automate security checks, and design cost guardrails that show where every cloud dollar goes. I'm looking for cloud engineering and cloud security roles.

### 🛡️ Certifications
- CompTIA Security+
- CompTIA CySA+
- Microsoft Azure Administrator (AZ-104), exam in progress

### ☁️ Featured Projects

#### 🚧 [Azure Cost Guardrails](https://github.com/powerup33/azure-cost-guardrails) (in progress)
**Tools:** Azure Cost Management, Azure Policy, Blob Storage, Logic Apps, Static Web Apps, Bicep

A cost-visibility system that shows a business where its cloud money goes, in plain categories like "Website" and "Backups," and warns before spending gets out of hand.
- ✅ Budget alerts at 50%, 80%, and 100%, plus forecast and anomaly alerts
- ✅ Azure Policy that requires a cost-category tag on every resource group and passes it down to every resource
- ✅ Daily cost export to private, TLS 1.2 storage with automated 90-day cleanup
- ✅ Weekly spending report by email
- 🔜 Weekly Logic App summary and a Static Web App dashboard
- 🔜 Full deployment in Bicep

#### [AWS Secure Cloud Infrastructure Automation](https://github.com/powerup33/AWS-secure-cloud-infrastructure-automation)
**Tools:** AWS, Terraform, Python/Boto3, GitHub Actions, Checkov

A secure AWS environment built entirely in Terraform that keeps servers off the open internet and records every action for audits.
- Multi-region CloudTrail audit logging with log file validation, delivered to an encrypted, TLS-only S3 bucket
- Custom VPC with public and private subnets and a locked-down default security group
- EC2 access through Systems Manager Session Manager: no SSH keys, no inbound ports, IMDSv2 required
- Least-privilege IAM and hardened S3 storage (Block Public Access, encryption, versioning)
- Python/Boto3 scripts that flag stale access keys and missing MFA
- CI/CD pipeline running Terraform validation and Checkov security scans on every push, taken from 13 failed checks to zero, with documented trade-offs

#### [Azure IaC & RBAC Deployment](https://github.com/powerup33/azure-iac-rbac-deployment)
**Tools:** Azure, Bicep, RBAC

Repeatable Azure infrastructure deployment with role-based access control, so people get only the access their job requires.

### 🏫 Real-World IT Experience
**IT Support Intern, school district:** managing Microsoft Entra ID accounts, password resets, MFA setup, and security groups for role-based access, keeping staff productive and data protected.

### 🐧 Systems Administration Labs
Hands-on RHEL and Windows Server labs: users, groups and permissions, storage and LVM, networking and troubleshooting, systemd, and Active Directory with Group Policy.

### 💻 Technologies & Tools
- **Cloud:** Microsoft Azure (Cost Management, Policy, Entra ID, Storage, Logic Apps), AWS (EC2, S3, VPC, IAM, CloudTrail, Systems Manager)
- **Infrastructure as Code:** Terraform, Bicep
- **CI/CD & Security Scanning:** GitHub Actions, Checkov
- **Security & Governance:** IAM, RBAC, least privilege, audit logging, encryption, tagging policy
- **FinOps:** budgets, cost allocation, anomaly detection, cost reporting
- **Scripting:** Python (Boto3), PowerShell
- **Operating Systems:** Linux (RHEL, Amazon Linux), Windows Server
- **Development:** JavaScript, React, HTML, CSS, Git

### 🌱 Currently Building & Learning
- Preparing for the AZ-104 exam (in progress)
- Finishing Azure Cost Guardrails, then more Azure projects: automated backups, uptime monitoring, and serverless apps
- Expanding my AWS project with CloudWatch security alerting and private-subnet networking

### 🔗 Connect With Me
- [LinkedIn](https://www.linkedin.com/in/michelleholman33/)
- [GitHub Projects](https://github.com/powerup33?tab=repositories)
