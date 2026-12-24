---
node_id: "aws-lambda"
title: "AWS Lambda"
description: "Run, read and update the functions of AWS Lambda."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aws
  - lambda
  - serverless
  - function
related_nodes:
  - aws-iam
  - aws-s3-file
  - function
  - if-else
---

<!-- SECTION: header -->
# AWS Lambda

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Run your own code hosted on [AWS Lambda](https://aws.amazon.com/lambda/), and manage it.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A Lambda function is a small program that AWS runs when it is called. The node calls it with your data and returns its answer. It can also read its settings and change its code.

### Key Features

- **Call a function:** Wait for the answer, or continue without it
- **Manage:** Change the code, the memory, the time limit and the variables
- **Versions:** Save a version of a function

### Use Cases

- Use a program that your team already has on AWS
- Start a long job without waiting for its end
- Update the code of a function after a build

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **AWS Lambda** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **AWS Lambda** node. Type your access key and the region of your functions. Keep the operation `listFunctions`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the functions of this region.

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listFunctions` | List the functions of the region | **Limit** |
| `getFunction` | Read the settings of a function | **Function Name** |
| `invokeFunction` | Run a function | **Function Name**, **Payload**, **Invocation Type** |
| `updateFunctionCode` | Replace the code with a `.zip` file stored in S3 | **Function Name**, **S3 Bucket**, **S3 Key** |
| `updateFunctionConfig` | Change the settings. The empty fields are not changed | **Function Name**, and **Description**, **Memory Size**, **Timeout** or **Environment Variables JSON** |
| `publishVersion` | Save the current code and settings as a numbered version | **Function Name**, **Description** |
| `deleteFunctionAlias` | Delete an alias, a name that points to a version. The function is not deleted | **Function Name**, **Alias Name** |
| `listLayers` | List the layers, the code shared by several functions | **Limit** |

### Get Your Access Key

1. Sign in to the [AWS console](https://console.aws.amazon.com) and open **IAM**.
2. Open **Users**, create a user, and give it the permissions below.
3. Open the user, then **Security credentials**, and click **Create access key**.
4. Copy the **Access key ID** and the **Secret access key**. AWS shows the secret only once.

Do not use the key of the root account.

### Permissions

| Operation | Permission |
|-----------|------------|
| `listFunctions` | `lambda:ListFunctions` |
| `getFunction` | `lambda:GetFunction` |
| `invokeFunction` | `lambda:InvokeFunction` |
| `updateFunctionCode` | `lambda:UpdateFunctionCode`, and `s3:GetObject` on the file |
| `updateFunctionConfig` | `lambda:UpdateFunctionConfiguration` |
| `publishVersion` | `lambda:PublishVersion` |
| `deleteFunctionAlias` | `lambda:DeleteAlias` |
| `listLayers` | `lambda:ListLayers` |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Access Key ID | `accessKeyId` | `string` | ✅ Yes | — | The ID of your access key |
| Secret Access Key | `secretAccessKey` | `string` | ✅ Yes | — | The secret of the access key |
| Region | `region` | `string` | ❌ No | `us-east-1` | The region of the functions, such as `eu-west-3` for Paris |
| Operation | `operation` | `string` | ✅ Yes | `listFunctions` | What to do: see the table above |
| Function Name | `functionName` | `string` | See the table above | — | The name of the function, or its full ARN |
| Payload | `payload` | `string` | ❌ No | `{}` | The data given to the function, in JSON: `{"name": "Sara"}` |
| Invocation Type | `invocationType` | `string` | ❌ No | `RequestResponse` | How to run the function: see below |
| S3 Bucket | `s3Bucket` | `string` | For `updateFunctionCode` | — | The bucket of the `.zip` file. It must be in the region of the function |
| S3 Key | `s3Key` | `string` | For `updateFunctionCode` | — | The path of the `.zip` file, such as `builds/hello.zip` |
| Description | `description` | `string` | ❌ No | — | The description of the function or of the version |
| Memory Size (MB) | `memorySize` | `number` | ❌ No | — | The memory of the function, from 128 to 10240 |
| Timeout (seconds) | `timeout` | `number` | ❌ No | — | The maximum time of a run, from 1 to 900 |
| Environment Variables JSON | `envVarsJson` | `string` | ❌ No | — | The variables of the function: `{"STAGE": "prod"}`. They replace all the old ones |
| Alias Name | `aliasName` | `string` | For `deleteFunctionAlias` | — | The name of the alias, such as `live` |
| Limit | `limit` | `number` | ❌ No | `50` | For the two lists. From 1 to 50 |

### Invocation Type

| Value | What happens | Result |
|-------|--------------|--------|
| `RequestResponse` | The node waits for the end of the function | The answer of the function |
| `Event` | AWS runs the function in the background | `{ "success": true }` immediately |
| `DryRun` | The function is not run. AWS checks its name and your permission | `{ "success": true }` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The answer of the function, or the answer of AWS |
| `error` | `Error` | AWS refused the operation. An error inside the code of the function comes out on `success`: see **Troubleshooting** |

### Output Structure

**`invokeFunction`:** exactly what the function returns.

```json
{ "message": "Hello Sara" }
```

**`getFunction`:** the settings are in `Configuration`.

```json
{
  "Configuration": {
    "FunctionName": "hello",
    "FunctionArn": "arn:aws:lambda:eu-west-3:123456789012:function:hello",
    "Runtime": "python3.12",
    "Handler": "index.handler",
    "Description": "Says hello",
    "MemorySize": 256,
    "Timeout": 30,
    "State": "Active",
    "Environment": { "Variables": { "STAGE": "prod" } }
  },
  "Code": { "RepositoryType": "S3", "Location": "https://…" }
}
```

| Operation | Result |
|-----------|--------|
| `listFunctions` | `{ "Functions": […] }`, with the same settings for each function |
| `updateFunctionCode`, `updateFunctionConfig` | The new settings, without `Configuration` around them |
| `publishVersion` | The same settings, with the number in `Version` |
| `deleteFunctionAlias` | `{ "success": true }` |
| `listLayers` | `{ "Layers": […] }` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Call a Function

In the AWS console, create a Python function named `hello` with this code:

```python
def lambda_handler(event, context):
    return {"message": "Hello " + event["name"]}
```

In the **AWS Lambda** node:

| Field | Value |
|-------|-------|
| Region | The region where you created the function |
| Operation | `invokeFunction` |
| Function Name | `hello` |
| Payload | `{"name": "Sara"}` |

Result:

```json
{ "message": "Hello Sara" }
```

---

### Example: Send the Data of the Previous Step

**Payload** needs a text. Add a **Function** node before **AWS Lambda**:

```javascript
return { payload: JSON.stringify(input) };
```

Then click **Expression** next to **Payload**, open **Function**, then `success`, and choose `payload`.

---

### Example: Update the Code of a Function

1. Upload the new `.zip` file to S3.
2. In **AWS Lambda**, choose `updateFunctionCode` and type the **Function Name**, the **S3 Bucket** and the **S3 Key**.
3. To save this version, add a **Delay** node of 10 seconds, then a second **AWS Lambda** node with `publishVersion`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Call an AWS Lambda function
```

Start the workflow, then click the **Manual Trigger**. The answer of the function appears in the **Log** node. Type your own access key and region first, and create the `hello` function of the first example.

### Common Patterns

- **API with your own code:** Webhook Trigger → AWS Lambda (invoke) → Respond to Webhook
- **New version:** AWS Lambda (update the code) → Delay → AWS Lambda (publish)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result has `errorMessage` and `errorType`

**Cause:** The function was called, but its own code failed.

**Solution:** Read `errorMessage`, and open the logs of the function in CloudWatch. To separate these results, add an **If-Else** node that checks `errorMessage`.

#### A function is missing from the list

**Cause:** It is in another region.

**Solution:** Change **Region**.

#### The change is refused because an update is in progress

**Cause:** AWS is still applying the previous change.

**Solution:** Add a **Delay** node of 10 seconds between two changes.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Function Name is required for invokeFunction` | **Function Name** is empty. The same message exists for the other operations | Type the name of the function |
| `Environment Variables JSON is not valid JSON` | The text is not correct JSON | Write it like `{"STAGE": "prod"}` |
| `AWS Lambda error: … The security token included in the request is invalid. …` | **Access Key ID** is wrong or was deleted | Copy the key again, or create a new one |
| `AWS Lambda error: … The request signature we calculated does not match …` | **Secret Access Key** is wrong | Copy the secret again, without spaces |
| `AWS Lambda error: … is not authorized to perform …` | Your user does not have this permission | Add the permission of the operation |
| `AWS Lambda error: … Function not found …` | No function has this name in this region | Check the name and **Region** |
| `AWS Lambda error: … ResourceConflictException …` | Another change is in progress | Wait a few seconds and try again |
| `AWS Lambda error: … Could not parse request body into json …` | **Payload** is not correct JSON | Write it like `{"name": "Sara"}` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS IAM](/docs/aws-iam) - Manage the access to your account
- [AWS S3 - File](/docs/aws-s3-file) - Upload the code of a function
- [Function](/docs/function) - Change the data with your own code
- [If-Else](/docs/if-else) - Continue only when a condition is true

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
