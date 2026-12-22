# 🏗️ AWS System Architecture

## Overview

This directory contains the architecture documentation and visual representation of the **AWS EC2 Automated Shift Management** project.

The architecture demonstrates how AWS services work together to automatically manage EC2 instances according to individual developer shift schedules.

## 🎯 Architecture Objectives

- Automate EC2 instance start and stop operations.
- Manage instances using AWS tags.
- Execute operations according to developer shift timings.
- Restrict automation to Monday through Friday.
- Monitor execution through Amazon CloudWatch.
- Support additional developers without changing Python code.

## ☁️ AWS Services Used

| AWS Service | Responsibility |
|---|---|
| Amazon EC2 | Hosts developer environments |
| AWS Lambda | Executes Python automation |
| EventBridge Scheduler | Triggers scheduled Lambda executions |
| AWS IAM | Controls secure service permissions |
| Amazon CloudWatch | Stores logs and monitors execution |

## 🔄 Architecture Workflow

```mermaid
flowchart TD
    A["EventBridge Scheduler"] --> B["AWS Lambda"]
    B --> C["Retrieve EC2 Instances"]
    C --> D["Identify Instances Using Tags"]
    D --> E["Evaluate Shift Schedule"]
    E --> F{"Required EC2 State?"}
    F -->|Running| G["Start EC2 Instance"]
    F -->|Stopped| H["Stop EC2 Instance"]
    G --> I["CloudWatch Logs"]
    H --> I
    I --> J["Monitoring and Troubleshooting"]
```

## ⚙️ Execution Process

**Step 1 — EventBridge Scheduler**

Triggers the Lambda function according to the configured schedule.

**Step 2 — AWS Lambda**

Executes Python code using the Boto3 SDK.

**Step 3 — EC2 Tag Identification**

Finds eligible instances using predefined tags instead of hardcoded instance IDs.

**Step 4 — Shift Evaluation**

Checks developer shift timings and working days.

**Step 5 — EC2 Operations**

Starts or stops instances according to the required state.

**Step 6 — CloudWatch Monitoring**

Records execution logs, operation results, and errors.

## 🏷️ EC2 Identification Strategy

Example instance tags:

| Tag Key | Example Value |
|---|---|
| Project | Shift-Automation |
| AutoStartStop | True |
| Developer | Developer-1 |
| Shift | Morning |
| WorkDays | MON,TUE,WED,THU,FRI |

## 🌐 Project Configuration

| Configuration | Value |
|---|---|
| AWS Region | ap-south-1 |
| Timezone | Asia/Kolkata |
| Runtime | Python 3.12 |
| SDK | Boto3 |
| Working Days | Monday–Friday |

## 📁 Architecture Files

| File | Description |
|---|---|
| `README.md` | Architecture overview and workflow |
| `architecture.md` | Technical architecture documentation |
| `architecture-diagram.png` | Visual AWS architecture diagram |

## 💡 Key Benefits

- Reduced manual infrastructure management.
- Improved resource utilization.
- Automated developer shift management.
- Scalable tag-based architecture.
- Centralized monitoring and troubleshooting.

---

**Project:** AWS EC2 Automated Shift Management

**Category:** Cloud Engineering | AWS Automation

**Architecture Style:** Event-Driven Serverless Architecture
