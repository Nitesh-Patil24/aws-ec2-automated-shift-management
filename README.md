# ⚡ AWS EC2 Automated Shift Management

### Intelligent EC2 Lifecycle Automation Based on Developer Working Shifts

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/AWS-Cloud%20Automation-orange?style=for-the-badge&logo=amazonaws](https://img.shields.io/badge/AWS-Cloud%20Automation-orange?style=for-the-badge\&logo=amazonaws)" />
&#x20; \<img src="[https://img.shields.io/badge/Python-Boto3-blue?style=for-the-badge&logo=python](https://img.shields.io/badge/Python-Boto3-blue?style=for-the-badge\&logo=python)" />
&#x20; \<img src="[https://img.shields.io/badge/Architecture-Serverless-green?style=for-the-badge](https://img.shields.io/badge/Architecture-Serverless-green?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; \<b>Automate Infrastructure. Optimize Resources. Reduce Operational Costs.\</b>
\</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [AWS Services](#-aws-services)
- [Architecture](#-architecture)
- [How It Works](#-how-it-works)
- [Developer Shift Schedule](#-developer-shift-schedule)
- [EC2 Tagging Strategy](#-ec2-tagging-strategy)
- [Repository Structure](#-repository-structure)
- [Implementation Guide](#-implementation-guide)
- [Expected Results](#-expected-results)
- [Security Best Practices](#-security-best-practices)
- [Future Enhancements](#-future-enhancements)
- [Learning Outcomes](#-learning-outcomes)
- [License](#-license)

---

## 🌐 Overview

**AWS EC2 Automated Shift Management** is a cloud automation solution designed to manage Amazon EC2 instance lifecycles according to individual developer working schedules.

The project leverages AWS Lambda, Amazon EventBridge Scheduler, and EC2 resource tags to automate instance start and stop operations without hardcoding EC2 Instance IDs.

It helps organizations improve infrastructure utilization, eliminate repetitive manual operations, and reduce unnecessary EC2 running costs.

> **Core Idea:** EC2 instances should run when developers need them and stop when they don't.

---

## 🎯 Business Problem

Organizations often assign dedicated EC2 instances to developers working in different shifts.

Managing these instances manually creates several operational challenges:

| Challenge                             | Business Impact                       |
| ------------------------------------- | ------------------------------------- |
| Instances remain running after shifts | Unnecessary infrastructure costs      |
| Manual start and stop operations      | Increased operational overhead        |
| Different developer schedules         | Complex resource management           |
| Hardcoded Instance IDs                | Difficult maintenance and scalability |
| No centralized monitoring             | Reduced operational visibility        |

### 💡 Proposed Solution

Build a serverless automation system that identifies EC2 instances using tags and automatically manages their lifecycle based on developer shift schedules.

---

## 🚀 Project Objectives

- ⚙️ Automate EC2 instance start and stop operations.
- 🕒 Manage different working schedules for multiple developers.
- 📅 Execute automation only Monday through Friday.
- 🏷️ Identify EC2 instances through resource tags.
- 🔄 Add new developer instances without changing core Python code.
- 🔐 Implement secure access using AWS IAM.
- 📊 Monitor automation using Amazon CloudWatch.
- 💰 Reduce unnecessary EC2 running costs.

---

## ☁️ AWS Services & Technologies

| Service                   | Responsibility                          |
| ------------------------- | --------------------------------------- |
| **Amazon EC2**            | Hosts individual developer environments |
| **AWS Lambda**            | Executes Python automation logic        |
| **EventBridge Scheduler** | Triggers scheduled Lambda executions    |
| **AWS IAM**               | Controls service permissions and access |
| **Amazon CloudWatch**     | Collects logs and monitors execution    |
| **Python / Boto3**        | Implements AWS automation               |

---

## 🏗️ System Architecture

The solution follows a serverless, event-driven architecture.

\<p align="center">   \<img src="architecture/architecture-diagram.png" alt="AWS EC2 Automated Shift Management Architecture" width="100%" /> \</p>

### Architecture Components

1. **EventBridge Scheduler:** Triggers Lambda according to the configured schedule.
2. **AWS Lambda:** Executes the EC2 shift management logic.
3. **EC2 Resource Tags:** Identify developer instances and their shift configurations.
4. **Amazon EC2:** Performs the required start and stop operations.
5. **Amazon CloudWatch:** Stores execution logs and supports troubleshooting.
6. **AWS IAM:** Provides permissions for secure service interaction.

📖 Detailed documentation: [Architecture](architecture/architecture.md)

---

## 🔄 How It Works

```text
        EventBridge Scheduler
                 |
                 v
          AWS Lambda
                 |
                 v
       Identify EC2 Instances
            Using Tags
                 |
                 v
        Read Shift Configuration
                 |
                 v
        Evaluate Working Schedule
                 |
          +------+------+
          |             |
          v             v
      Shift Active   Shift Ended
          |             |
          v             v
      EC2 Start       EC2 Stop
          |             |
          +------+------+
                 |
                 v
          CloudWatch Logs
```

### Execution Logic

- Lambda receives the scheduled event.
- Retrieves eligible EC2 instances using their tags.
- Evaluates the current working day and shift.
- Determines whether an instance should be running or stopped.
- Performs the required EC2 operation.
- Records execution details in CloudWatch.

---

## 🕒 Developer Shift Schedule

The system supports different working schedules for individual developers.

| Developer   | Shift Start | Shift End |
| ----------- | ----------- | --------- |
| Developer-1 | 09:00 AM    | 06:00 PM  |
| Developer-2 | 10:00 AM    | 07:00 PM  |
| Developer-3 | 02:00 PM    | 11:00 PM  |
| Developer-4 | 06:00 PM    | 03:00 AM  |

**Working Days:** Monday – Friday

**Timezone:** Asia/Kolkata (IST)

*Note: These are example schedules. Actual schedules are maintained through EC2 tags. Overnight shifts require previous-day and next-day schedule evaluation.*

---

## 🏷️ EC2 Tagging Strategy

The automation uses EC2 tags instead of hardcoded instance identifiers.

| Tag Key       | Example Value       | Description              |
| ------------- | ------------------- | ------------------------ |
| Project       | Shift-Automation    | Project identification   |
| AutoStartStop | True                | Enables automation       |
| Developer     | Developer-1         | Developer identification |
| Shift         | Morning             | Shift classification     |
| WorkDays      | MON,TUE,WED,THU,FRI | Working days             |
| ShiftStart    | 09:00               | Shift starting time      |
| ShiftEnd      | 18:00               | Shift ending time        |

### Why Tag-Based Management?

- No hardcoded EC2 Instance IDs.
- Easier infrastructure management.
- Supports new developer instances.
- Improves resource identification.
- Reduces code maintenance.

---

## 📁 Repository Structure

```text
aws-ec2-automated-shift-management/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── architecture/
│   ├── architecture-diagram.png
│   └── architecture.md
│
├── services/
│   ├── ec2/
│   ├── lambda/
│   ├── eventbridge/
│   ├── iam/
│   └── cloudwatch/
│
├── config/
│   └── shift-schedule.md
│
├── docs/
│   ├── project-overview.md
│   ├── workflow.md
│   ├── deployment-guide.md
│   └── troubleshooting.md
│
├── screenshots/
│   ├── ec2/
│   ├── lambda/
│   ├── eventbridge/
│   ├── iam/
│   └── cloudwatch/
│
└── tests/
    └── test_shift_logic.py
```

---

## 🛠️ Implementation Guide

Follow the implementation sequence below:

| Step | Implementation                     | AWS Component |
| ---- | ---------------------------------- | ------------- |
| 01   | Launch developer instances         | EC2           |
| 02   | Apply developer-specific tags      | EC2           |
| 03   | Create execution role and policies | IAM           |
| 04   | Develop automation logic           | Lambda        |
| 05   | Configure scheduled execution      | EventBridge   |
| 06   | Configure logging                  | CloudWatch    |
| 07   | Test automation                    | EC2 + Lambda  |
| 08   | Verify execution results           | CloudWatch    |

📚 Refer to the [Deployment Guide](docs/deployment-guide.md).

---

## 📊 Expected Results

| Scenario              | Expected EC2 State     |
| --------------------- | ---------------------- |
| Before assigned shift | Stopped                |
| During assigned shift | Running                |
| After assigned shift  | Stopped                |
| Saturday and Sunday   | No scheduled operation |

**Success Criteria**

- Automatic EC2 lifecycle management.
- Correct shift-based execution.
- No hardcoded Instance IDs.
- Successful Lambda execution.
- Verified EC2 state changes.
- CloudWatch execution visibility.

*These are target outcomes and must be confirmed through actual implementation and testing.*

---

## 🔐 Security Best Practices

- Apply IAM least-privilege permissions.
- Never hardcode AWS credentials.
- Avoid exposing sensitive account information.
- Restrict automation to properly tagged resources.
- Monitor Lambda execution through CloudWatch.
- Keep infrastructure configuration documented.

---

## 🔮 Future Enhancements

- 📩 SNS notifications for automation status.
- 📈 CloudWatch dashboards.
- 💰 Automated EC2 cost reporting.
- 🏗️ Infrastructure as Code using Terraform.
- 📊 Centralized developer schedule management.
- 🚨 Alerts for failed automation executions.

---

## 🎓 Learning Outcomes

Through this project, you will gain practical experience in:

- AWS infrastructure management.
- Serverless application development.
- Python and Boto3 automation.
- Event-driven architecture.
- EC2 resource lifecycle management.
- IAM roles and security policies.
- CloudWatch logging and monitoring.
- Cloud infrastructure cost optimization.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

---

\<p align="center">
&#x20; \<b>BEYOND MANUAL OPERATIONS. BUILD SMARTER CLOUD INFRASTRUCTURE.\</b>
\</p>

\<p align="center">
&#x20; AWS Cloud Engineering | Automation | DevOps
\</p>
