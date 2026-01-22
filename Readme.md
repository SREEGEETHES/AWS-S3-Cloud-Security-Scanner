🔐 AWS S3 Cloud Security Scanner

An automated AWS security auditing tool built with Python and Boto3 that scans S3 buckets for public exposure risks and flags misconfigurations before they become data breaches.

This project simulates a real-world Cloud Security / DevSecOps scenario, inspired by incidents like the Capital One S3 breach, and demonstrates how security checks can be automated using AWS APIs.

🚨 Problem Statement

1.Misconfigured Amazon S3 buckets are one of the most common causes of cloud data breaches.

2.A single disabled Public Access Block can expose sensitive data

3.Manual checks do not scale in large AWS environments

4.Companies need automated security scanners to detect risks early

✅ Solution

1.This project implements an AWS S3 Security Scanner that:

2.Connects securely to AWS using IAM credentials

3.Audits all S3 buckets in an account

Detects:

❌ Missing Public Access Block configuration (Critical)

⚠️ Partial public access protection (Warning)

Prevents insecure buckets from going unnoticed

🧰 Tech Stack

Python 3.12+

AWS SDK (Boto3)

AWS CLI

IAM (Access Keys)

Virtual Environments (venv)

Cursor MCP (Model Context Protocol) for automated remediation

🔍 What the Scanner Checks

Each S3 bucket is validated for all 4 Public Access Block settings:

Setting	Purpose
BlockPublicAcls	Blocks public ACLs
IgnorePublicAcls	Ignores existing public ACLs
BlockPublicPolicy	Blocks public bucket policies
RestrictPublicBuckets	Prevents public access entirely

🔴 Critical → No Public Access Block configured
🟡 Warning → Partial protection enabled
🟢 Secure → All protections enabled

📁 Project Structure
AWS-C-Guard/
│
├── scanner.py        # Main security scanner
├── venv/             # Python virtual environment
└── README.md         # Project documentation

🚀 How It Works

* Authenticates with AWS using IAM credentials

* Uses Boto3 to fetch all S3 buckets

* Loops through each bucket

* Retrieves Public Access Block configuration

* Flags security findings without crashing on errors

* Outputs a clear security report

▶️ Running the Scanner
1️⃣ Activate Virtual Environment

Mac / Linux

source venv/bin/activate


Windows

venv\Scripts\activate

2️⃣ Run the Scanner
python scanner.py

3️⃣ Sample Output
Found 3 buckets to scan

[CRITICAL] test-security-demo-18965
No Public Access Block configuration found

[WARNING] sample-bucket
Partial public access protection enabled

Scan complete: 2 issues found

🛠️ Automated Fix (Bonus)

Using Cursor MCP + AWS CLI, insecure buckets were:

Detected automatically

Remediated by enabling Public Access Blocks

Re-scanned to verify zero vulnerabilities

Scan complete: 0 issues found

🔐 Security Best Practices Followed

* Used IAM user, not root account

* Credentials stored securely (never committed)

* Least privilege discussed (Admin only for learning)

* Error handling prevents scan failure

* No hardcoded secrets

📚 What I Learned

* AWS IAM & secure authentication

* Automating cloud security checks

* Real-world S3 misconfiguration risks

* Using Boto3 for AWS automation

* Handling AWS API errors safely

* DevSecOps mindset & security-first design
