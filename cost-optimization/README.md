# AWS EBS Snapshot Cleaner Lambda

An AWS Lambda function written in Python that automatically cleans up stale or orphaned Elastic Block Store (EBS) snapshots to optimize storage costs.
You can additionally create a Scheduled EventBridge for invoking this Lambda periodically.

## Overview

The script scans all EBS snapshots owned by your AWS account (`self`) and deletes a snapshot if:
1. It is not associated with any volume.
2. The original volume no longer exists (`InvalidVolume.NotFound`).
3. The associated volume exists but is currently unattached (detached from any EC2 instance).

## Requirements & Setup

* **Runtime:** Python 3.x
* **Library:** `boto3` (included in AWS Lambda standard runtime)

## Boto3 Documentation (Highly recommend it if you're going to personalize my code)
https://docs.aws.amazon.com/boto3/latest/reference/core/boto3.html

### Lambda fucntion requirements:
1. Ensure the Lambda execution role has an IAM policy containing the following permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeSnapshots",
        "ec2:DescribeInstances",
        "ec2:DescribeVolumes",
        "ec2:DeleteSnapshot"
      ],
      "Resource": "*"
    }
  ]
}
```
2. Increase execution time of the Lambda function from 3s to 10s (btw AWS will charge for it)
