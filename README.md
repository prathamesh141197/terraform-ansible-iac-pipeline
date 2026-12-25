# terraform-ansible-iac-pipeline

# Automated Multi-Environment Cloud Provisioner (Terraform + Ansible)

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Config_Management-EE0000?logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-ap--south--1-232F3E?logo=amazon-aws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI-2088FF?logo=github-actions&logoColor=white)

An Infrastructure as Code (IaC) and configuration management project that provisions an isolated **AWS** VPC and hardened Ubuntu EC2 web server using **Terraform**, configures **Nginx** and **UFW** firewall rules with **Ansible**, and validates every change automatically via **GitHub Actions** and **Trivy**.

---

## Project Structure

```text
terraform-ansible-iac-pipeline/
├── terraform/
│   ├── main.tf              # VPC, Subnet, IGW, Security Group, EC2 (IMDSv2)
│   ├── variables.tf         # Parameterized region, environment, instance type
│   └── outputs.tf           # Outputs VPC ID and EC2 public IP
├── ansible/
│   └── playbook.yml         # Installs Nginx, configures UFW, deploys landing page
├── .github/workflows/
│   └── iac-ci.yml           # Automated format, validate & Trivy security scan
└── README.md
