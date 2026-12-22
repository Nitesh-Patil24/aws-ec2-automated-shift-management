
# System Architecture

## Overview

This project automates AWS EC2 instance
management according to developer shift schedules.

## AWS Components

1. Amazon EC2 - Developer instances.
2. AWS Lambda - Automation execution.
3. EventBridge Scheduler - Scheduled triggers.
4. AWS IAM - Secure permissions.
5. Amazon CloudWatch - Logs and monitoring.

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
## Configuration

- Region: ap-south-1
- Timezone: Asia/Kolkata
- Working Days: Monday to Friday
- Language: Python 3.12
- SDK: Boto3

## Benefits

- No hardcoded EC2 Instance IDs.
- Tag-based instance identification.
- Automated shift management.
- Scalable for additional developers.
