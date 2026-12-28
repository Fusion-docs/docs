---
node_id: "aws-elb"
title: "AWS ELB"
description: "Read your AWS load balancers, their listeners and the health of their targets."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - elb
  - load-balancer
  - monitoring
related_nodes:
  - aws-acm
  - if-else
---

<!-- SECTION: header -->
# AWS ELB

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Read your AWS load balancers, their listeners and the health of their targets.

> ⚠️ **AWS is a paid service.** This page describes the settings of the node, but the node was not tested with a real AWS account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A **load balancer** shares the visits of a website between several servers, called **targets**. The **AWS ELB** node reads this information. It cannot create, change or delete anything.

### Use Cases

- Check that your servers are healthy
- List the load balancers of a region

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access Key

1. Sign in to the [AWS Console](https://console.aws.amazon.com) and open **IAM**.
2. Create a user for Fusion, and give it only the permissions it needs:

   | Operation | Permission |
   |-----------|------------|
   | `describeLoadBalancers` | `elasticloadbalancing:DescribeLoadBalancers` |
   | `describeTargetGroups` | `elasticloadbalancing:DescribeTargetGroups` |
   | `describeTargetHealth` | `elasticloadbalancing:DescribeTargetHealth` |
   | `describeListeners` | `elasticloadbalancing:DescribeListeners` |

3. Open the user, then **Security credentials → Create access key**.
4. Put the two values in `accessKeyId` and `secretAccessKey`.

> ⚠️ Keep the keys private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessKeyId` | `string` | ✅ Yes | — | Access key ID of an AWS user |
| `secretAccessKey` | `string` | ✅ Yes | — | Secret key that goes with it |
| `region` | `string` | ❌ No | `us-east-1` | AWS region of your resources, e.g. `eu-west-3` |
| `operation` | `select` | ✅ Yes | `describeLoadBalancers` | What to read, see below |
| `loadBalancerArn` | `string` | ❌ No | — | ARN (AWS address) of the load balancer |
| `targetGroupArn` | `string` | ❌ No | — | ARN of the target group |

### Operations

| Operation | What it reads | ARN it needs |
|-----------|---------------|--------------|
| `describeLoadBalancers` | The load balancers | None |
| `describeTargetGroups` | The groups of servers | None |
| `describeTargetHealth` | The health of each server in a group | `targetGroupArn` |
| `describeListeners` | The ports that a load balancer listens on | `loadBalancerArn` |

To find the ARNs, run `describeLoadBalancers` or `describeTargetGroups` first.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The answer from AWS |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: List the Load Balancers

```json
{
  "region": "us-east-1",
  "operation": "describeLoadBalancers"
}
```

### Example 2: Check the Servers of a Group

```json
{
  "region": "us-east-1",
  "operation": "describeTargetHealth",
  "targetGroupArn": "arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-group/EXAMPLE"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your AWS load balancers
```

1. Open the **AWS ELB** node and fill in `accessKeyId` and `secretAccessKey`.
2. Set `region`.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the load balancers.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### AWS refuses the key

**Cause:** The access key is wrong, was deleted, or the user does not have the permission for this operation.

**Solution:** Check both keys, then check the permissions of the user in **IAM**.

#### The ARN is missing

**Cause:** `describeTargetHealth` needs `targetGroupArn`, and `describeListeners` needs `loadBalancerArn`.

**Solution:** Fill in the ARN for the operation.

#### The result is empty, or the resource is not found

**Cause:** `region` is not the region where you created the resource.

**Solution:** Copy the region shown at the top of the AWS Console.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS Certificate Manager](/docs/aws-acm) - Manage your certificates
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
