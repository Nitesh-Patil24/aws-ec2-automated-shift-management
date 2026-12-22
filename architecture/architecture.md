
# AWS System Architecture – Technical Documentation

## 1. Introduction

This document describes the technical architecture of the AWS EC2 Automated Shift Management project.

The solution uses an event-driven serverless design to manage EC2 instances according to developer-specific shift schedules.

## 2. Architecture Components

## AWS Services

- **Amazon EC2:** Hosts developer environments.
- **AWS Lambda:** Executes automation logic using Python and Boto3.
- **Amazon EventBridge Scheduler:** Triggers Lambda automatically.
- **AWS IAM:** Manages permissions securely.
- **Amazon CloudWatch:** Stores logs and monitors execution.


### Amazon EventBridge Scheduler
- Triggers the Lambda function.
- Supports scheduled start and stop events.
- Uses the configured Asia/Kolkata timezone.

### AWS Lambda
- Runs the Python automation logic.
- Retrieves eligible EC2 instances.
- Reads instance tags and shift configurations.
- Executes EC2 start and stop operations.

### Amazon EC2
- Provides dedicated computing environments.
- Uses tags for developer identification.
- Runs according to assigned schedules.

### AWS IAM
- Provides permissions to Lambda.
- Allows EventBridge Scheduler to invoke Lambda.
- Follows least-privilege access principles.

### Amazon CloudWatch
- Captures Lambda execution logs.
- Helps identify errors.
- Supports operational monitoring.

## 3. System Execution 

1. EventBridge Scheduler triggers Lambda.
2. Lambda receives the scheduled event.
3. Lambda identifies eligible EC2 instances using tags.
4. Developer shift information is evaluated.
5. The required EC2 state is determined.
6. Lambda executes the appropriate EC2 operation.
7. CloudWatch records the execution details.


## Execution Flow
```
EventBridge Scheduler
        |
        v
    AWS Lambda
        |
        v
  Read EC2 Tags
        |
        v
 Check Shift Schedule
        |
        v
 Start / Stop EC2
        |
        v
 Amazon CloudWatch Logs
```

## 4. EC2 Tagging Strategy

| Tag Key | Example Value |
|---|---|
| Project | Shift-Automation |
| AutoStartStop | True |
| Developer | Developer-1 |
| Shift | Morning |
| WorkDays | MON,TUE,WED,THU,FRI |

## 5. Technical Configuration

| Configuration | Value |
|---|---|
| Region | ap-south-1 |
| Timezone | Asia/Kolkata |
| Runtime | Python 3.12 |
| SDK | Boto3 |
| Working Days | Monday–Friday |

## 6. Security Design

- Use IAM execution roles.
- Avoid hardcoded AWS credentials.
- Restrict permissions to required AWS operations.
- Enable CloudWatch logging.
- Protect sensitive configuration data.

## 7. Scalability

New developer instances can be added by applying the required EC2 tags and configuring their shift schedules.

The Python automation should identify eligible instances dynamically without requiring hardcoded instance IDs.

## 8. Expected Outcome

A centralized, scalable automation solution that reduces manual EC2 management and unnecessary compute usage.

---

**Project:** AWS EC2 Automated Shift Management

**Architecture Type:** Event-Driven Serverless Architecture
