<div align="center">

# 🖼️ AI Image Analyzer

### Serverless image analysis using AWS Rekognition — built entirely on the AWS Free Tier.

[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Free Tier](https://img.shields.io/badge/Cost-$0_Free_Tier-22c55e?style=for-the-badge)](#-cost-breakdown)

</div>

---

### 📑 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Cost Breakdown](#-cost-breakdown)
- [Prerequisites](#-prerequisites-no-aws-account-yet)
- [Deploy](#-deploy)
- [Tear It Down](#-tear-it-down-important)
- [Project Structure](#-project-structure)

---

## 📘 Overview

AI Image Analyzer is a serverless web app that lets users upload a photo and instantly get back:
- A list of detected objects/scenes (via **AWS Rekognition**)
- A plain-English description generated from those labels

The entire stack — frontend hosting, backend compute, and infrastructure — is provisioned with **Terraform** and designed to stay inside the **AWS Free Tier**.

> **Note on scope:** the original idea included AWS Bedrock for AI-generated descriptions. Bedrock has **no free tier** (it's billed per token from the first request), so this build generates descriptions from Rekognition's labels directly instead, keeping the whole project at **$0**.

## 🏗️ Architecture

```
   Browser (S3 static site)
          │
          │  POST /analyze  { image: base64 }
          ▼
   API Gateway (HTTP API)
          │
          ▼
   AWS Lambda (Python)
          │
          ▼
   AWS Rekognition  →  DetectLabels
          │
          ▼
   Description built from labels (no LLM, no cost)
          │
          ▼
   JSON response → rendered in browser
```

No S3 upload bucket is needed — the image is sent straight to Lambda as base64 and passed directly to Rekognition in memory.

## 💰 Cost Breakdown

| Service | Free Tier | Duration |
|---|---|---|
| **Lambda** | 1M requests + 400,000 GB-seconds/month | **Always free** |
| **API Gateway (HTTP API)** | 1M calls/month | First 12 months |
| **Rekognition** | 5,000 images/month | First 12 months |
| **S3** | 5GB storage, 20,000 GET requests/month | First 12 months |

For a personal portfolio project with light traffic, this stays at **$0**. AWS still requires a credit card to create an account (standard for all new accounts), but you won't be charged as long as you stay within these limits — and you should **destroy the stack when you're done testing** (see [Tear It Down](#-tear-it-down-important)).

## 🧰 Prerequisites (no AWS account yet)

<details open>
<summary><strong>1. Create a free AWS account</strong></summary>
<br>

1. Go to [aws.amazon.com](https://aws.amazon.com/) → **Create an AWS Account**
2. Enter email, password, account name
3. Enter a credit card (required, but won't be charged if you stay in free tier)
4. Choose the **Basic Support Plan (Free)**
5. Verify your identity (phone/SMS step)

</details>

<details open>
<summary><strong>2. Install the AWS CLI</strong></summary>
<br>

- **Windows:** download and run the [AWS CLI MSI installer](https://awscli.amazonaws.com/AWSCLIV2.msi)
- **Mac:** `brew install awscli`
- **Linux:** `sudo apt install awscli` (or follow [AWS's official guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html))

Verify it installed:
```bash
aws --version
```

</details>

<details open>
<summary><strong>3. Create an IAM user + access keys (don't use your root account)</strong></summary>
<br>

1. In the AWS Console, go to **IAM → Users → Create user**
2. Name it e.g. `terraform-deployer`
3. Attach policy: **AdministratorAccess** (fine for a personal learning project; tighten later if you want)
4. Go to the new user → **Security credentials → Create access key** → choose **Command Line Interface (CLI)**
5. Save the **Access Key ID** and **Secret Access Key** somewhere safe — AWS only shows the secret once

</details>

<details open>
<summary><strong>4. Configure the CLI with your credentials</strong></summary>
<br>

```bash
aws configure
```
Enter your Access Key ID, Secret Access Key, a region (e.g. `us-east-1`), and output format (`json` is fine).

</details>

<details open>
<summary><strong>5. Install Terraform</strong></summary>
<br>

- **Windows:** `choco install terraform` (or download from [terraform.io/downloads](https://developer.hashicorp.com/terraform/downloads))
- **Mac:** `brew install terraform`
- **Linux:** follow [Terraform's official guide](https://developer.hashicorp.com/terraform/downloads)

Verify:
```bash
terraform --version
```

</details>

## 🚀 Deploy

```bash
# Clone the repo
git clone https://github.com/aakashsapatnekar/AI-Image-Analyzer.git
cd AI-Image-Analyzer/terraform

# Initialize Terraform (downloads AWS + archive providers)
terraform init

# Preview what will be created
terraform plan

# Deploy everything
terraform apply
# type "yes" when prompted
```

When it finishes, Terraform prints two URLs:

```
frontend_url = "http://ai-image-analyzer-frontend-xxxx.s3-website-us-east-1.amazonaws.com"
api_url      = "https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com"
```

Open `frontend_url` in your browser, upload a photo, and click **Analyze Image**.

> First deploy can take 1–2 minutes while AWS provisions everything.

## 🧹 Tear It Down (important!)

When you're done testing/demoing, destroy the stack so nothing keeps running:

```bash
terraform destroy
# type "yes" when prompted
```

This deletes the S3 bucket, Lambda function, API Gateway, and IAM role — leaving nothing billable behind.

## 📂 Project Structure

<details>
<summary>Click to expand file tree</summary>

```
AI-Image-Analyzer/
├── lambda/
│   └── lambda_function.py      # Rekognition call + description builder
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js.tmpl           # Terraform injects the live API URL into this
└── terraform/
    ├── providers.tf             # AWS provider + variables
    ├── s3_frontend.tf           # Static website hosting bucket
    ├── lambda.tf                # Lambda function + log group
    ├── iam.tf                   # Least-privilege IAM role for Lambda
    ├── api_gateway.tf           # HTTP API + route + integration
    └── outputs.tf               # Prints frontend_url & api_url after apply
```

</details>

## 👤 Author

**Aakash Sapatnekar** — [github.com/aakashsapatnekar](https://github.com/aakashsapatnekar)

## 📄 License

Open source, for personal/educational use.
