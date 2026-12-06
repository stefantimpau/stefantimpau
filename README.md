## Hi, I'm Stefan 👋

I'm a cloud engineer building on **AWS**: networking, infrastructure as code, and secure, least-privilege deployments. Everything below is built, tested end to end, and documented, including what broke along the way and how I fixed it.

📍 London, UK · 🌐 [stefantimpau.com](https://stefantimpau.com) · ✉️ [contact@stefantimpau.com](mailto:contact@stefantimpau.com) · 📜 Working towards **AWS Solutions Architect – Associate (SAA-C03)**

---

### 🛒 [aws-ecommerce-platform](https://github.com/stefantimpau/aws-ecommerce-platform) (flagship project)

A full-stack e-commerce build on AWS, provisioned entirely with **Terraform** (17 reusable modules, remote state).

- **Cognito** sign-in → **React** frontend on **S3 + CloudFront** (Origin Access Control, no public bucket)
- **API Gateway** → VPC Link → internal **ALB** → four **ECS Fargate** microservices, each with its own least-privilege IAM role
- **DynamoDB** + **RDS Postgres**, **SNS/SQS** order events with a dead-letter queue
- **WAF** on both public edges, **CloudWatch** dashboards and alarms, **AWS Budgets** cost alerts
- **GitHub Actions** CI on every push, plus deploys that log in to AWS with **OIDC** (no stored keys)
- Real incident notes: every entry is something that actually broke and how it was diagnosed

### 🌐 [aws-enterprise-network](https://github.com/stefantimpau/aws-enterprise-network)

An enterprise networking lab covering multi-tier VPCs, **VPC peering** across regions, **Gateway and Interface endpoints**, a **Site-to-Site VPN** to a simulated on-prem network (Libreswan), **Client VPN** with my own certificate authority (easy-rsa), **Transit Gateway** with an isolated route table, and **PrivateLink**. It also has VPC Flow Logs with alerting, plus a security review that records an over-privileged IAM finding.

### 🖥️ [portfolio-website](https://github.com/stefantimpau/portfolio-website)

The source for [stefantimpau.com](https://stefantimpau.com): hand-written HTML/CSS on **S3 + CloudFront**, **ACM** for HTTPS, and **Route 53** DNS, including the MX/SPF/DKIM records for the custom-domain email.

---

### 🧰 Toolbox

**AWS:** VPC · Transit Gateway · VPN · PrivateLink · EC2 · ECS Fargate · ECR · ALB/NLB · API Gateway · S3 · CloudFront · Route 53 · ACM · Cognito · DynamoDB · RDS · SNS/SQS · WAF · CloudWatch · IAM · SSM<br>
**IaC & CI/CD:** Terraform · GitHub Actions · OIDC · Docker<br>
**Systems:** Linux (Rocky, Amazon Linux) · Bash · AWS CLI · Apache httpd · PKI & TLS

### 💼 Available for freelance work

Static site hosting and domains, DNS and email setup, AWS network design, Terraform, container deployments, and security hardening. Get in touch through [my site](https://stefantimpau.com) or Upwork.
