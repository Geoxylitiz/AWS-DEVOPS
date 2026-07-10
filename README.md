# 🚀 AWS DevOps CI/CD Pipeline with GitHub Actions & Amazon EKS

A production-inspired CI/CD pipeline that automatically builds, pushes, and deploys a containerized Flask application to **Amazon EKS** using **GitHub Actions**, **Amazon ECR**, and **GitHub OIDC authentication**.

Unlike traditional EC2 deployments that rely on SSH access, this project uses **passwordless authentication** through GitHub OpenID Connect (OIDC), eliminating the need for SSH keys or long-lived AWS credentials.

---

# 📌 Project Overview

This project demonstrates an end-to-end DevOps deployment pipeline following modern AWS deployment practices.

Every push to the `main` branch automatically:

* Builds a Docker image
* Pushes the image to Amazon ECR
* Authenticates to AWS using GitHub OIDC
* Updates the Kubernetes Deployment running on Amazon EKS
* Performs a rolling update with zero manual intervention

No SSH access is required throughout the deployment process.

---

# 🏗️ Architecture

<img width="967" height="563" alt="Screenshot 2026-07-08 003033" src="https://github.com/user-attachments/assets/86c8fa30-0697-4ca2-aab0-f7767da83699" />


# ⚙️ Tech Stack

* Amazon EKS
* Amazon ECR
* GitHub Actions
* GitHub OpenID Connect (OIDC)
* AWS IAM
* Docker
* Kubernetes
* Python Flask
* kubectl
* AWS CLI

---

# ✨ Features

* Automated CI/CD pipeline
* Passwordless AWS authentication using GitHub OIDC
* No AWS Access Keys stored in GitHub
* No SSH deployment
* Docker image versioning using Git commit SHA
* Automatic image push to Amazon ECR
* Kubernetes rolling deployments
* Secure IAM role assumption
* Infrastructure following AWS best practices

---

# 🔄 CI/CD Workflow

1. Developer pushes code to the `main` branch.
2. GitHub Actions starts the workflow.
3. GitHub authenticates to AWS using OpenID Connect (OIDC).
4. AWS IAM issues temporary credentials.
5. Docker builds the application image.
6. The image is pushed to Amazon ECR.
7. GitHub updates the Amazon EKS Deployment.
8. Kubernetes performs a rolling update.
9. The AWS Load Balancer serves the updated application.

---

# 🔐 Security

This project intentionally avoids traditional deployment methods.

Instead of using:

* SSH keys
* Port 22
* AWS Access Keys
* AWS Secret Keys

it uses:

* GitHub OpenID Connect (OIDC)
* IAM Role Assumption
* Temporary AWS Credentials
* Amazon EKS Access Entries

This significantly reduces the attack surface while following AWS recommended authentication practices.

---

# 🛠 Challenges Encountered

During deployment, GitHub Actions successfully built and pushed Docker images but the Kubernetes rollout repeatedly timed out.

Investigation showed that the issue was not related to GitHub Actions, IAM, or Amazon EKS permissions.

Using Kubernetes diagnostics (`kubectl describe pod`), the rollout failed because the scheduler returned:

```
FailedScheduling
Too many pods
```

The node group did not have enough pod capacity to create the additional pod required during the RollingUpdate strategy.

The issue was resolved by increasing the EKS managed node group capacity, allowing Kubernetes to schedule the new pod and complete the rolling deployment successfully.

This reinforced the importance of checking Kubernetes scheduling events instead of assuming CI/CD failures originate from GitHub Actions.

---

# 📚 What I Learned

* GitHub OIDC authentication
* IAM Role assumption
* Amazon EKS Access Entries
* Kubernetes rolling deployments
* Docker image versioning
* Amazon ECR integration
* Kubernetes scheduling and pod capacity
* Troubleshooting Deployment rollouts
* Secure CI/CD architecture without SSH

---

# 🚀 Future Improvements

* GitOps deployment with Argo CD
* Helm chart deployment
* Kubernetes Ingress with AWS Load Balancer Controller
* Horizontal Pod Autoscaler (HPA)
* Cluster Autoscaler / Karpenter
* Monitoring with Prometheus & Grafana
* Automated vulnerability scanning
* Infrastructure as Code using Terraform

---

# 📄 License

This project was built for educational and portfolio purposes while learning modern AWS DevOps practices.
