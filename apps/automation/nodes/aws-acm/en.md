---
node_id: "aws-acm"
title: "AWS Certificate Manager"
description: "List, request, import, renew and delete SSL/TLS certificates in AWS."
category: "Security & Networking"
subcategory: "Security Intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - acm
  - certificate
  - ssl
  - tls
related_nodes:
  - ssl-labs
  - aws-elb
---

<!-- SECTION: header -->
# AWS Certificate Manager

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

List, request, import, renew and delete SSL/TLS certificates in AWS.

> ⚠️ **AWS is a paid service.** This page describes the settings of the node, but the node was not tested with a real AWS account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A certificate lets a website use `https`. The **AWS Certificate Manager** node manages the certificates that you keep in AWS. AWS gives each one an address called an **ARN**.

### Use Cases

- List your certificates each week
- Request a certificate for a new domain
- Add tags to your certificates

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access Key

1. Sign in to the [AWS Console](https://console.aws.amazon.com) and open **IAM**.
2. Create a user for Fusion, and give it only the permissions it needs:

   | Operation | Permission |
   |-----------|------------|
   | `listCertificates` | `acm:ListCertificates` |
   | `describeCertificate` | `acm:DescribeCertificate` |
   | `requestCertificate` | `acm:RequestCertificate` |
   | `importCertificate` | `acm:ImportCertificate` |
   | `renewCertificate` | `acm:RenewCertificate` |
   | `deleteCertificate` | `acm:DeleteCertificate` |
   | `listTagsForCertificate` | `acm:ListTagsForCertificate` |
   | `addTagsToCertificate` | `acm:AddTagsToCertificate` |

3. Open the user, then **Security credentials → Create access key**.
4. Put the two values in `accessKeyId` and `secretAccessKey`.

> ⚠️ Keep the keys private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessKeyId` | `string` | ✅ Yes | — | Access key ID of an AWS user |
| `secretAccessKey` | `string` | ✅ Yes | — | Secret key that goes with it |
| `region` | `string` | ❌ No | `us-east-1` | AWS region of your resources, e.g. `eu-west-3` |
| `operation` | `select` | ✅ Yes | `listCertificates` | What to do, see below |
| `certificateArn` | `string` | ❌ No | — | ARN of the certificate |
| `domain` | `string` | ❌ No | — | Domain of the new certificate, e.g. `example.com` |
| `altDomains` | `string` | ❌ No | — | Other domains, with commas, e.g. `www.example.com,api.example.com` |
| `tagsJson` | `string` | ❌ No | — | Tags as JSON text, e.g. `[{"Key": "env", "Value": "prod"}]` |
| `certPem` | `string` | ❌ No | — | Certificate to import, in PEM format |
| `keyPem` | `string` | ❌ No | — | Private key of the certificate, in PEM format |
| `chainPem` | `string` | ❌ No | — | Intermediate certificates, in PEM format |
| `limit` | `number` | ❌ No | `100` | Maximum number of results |

### Operations

| Operation | What it does | Fields it uses |
|-----------|--------------|----------------|
| `listCertificates` | List your certificates | `limit` |
| `describeCertificate` | Read one certificate | `certificateArn` |
| `requestCertificate` | Ask AWS for a new certificate | `domain`, `altDomains` |
| `importCertificate` | Add a certificate from another provider | `certPem`, `keyPem`, `chainPem` |
| `renewCertificate` | Renew a certificate, if AWS allows it | `certificateArn` |
| `deleteCertificate` | Delete a certificate | `certificateArn` |
| `listTagsForCertificate` | Read the tags | `certificateArn` |
| `addTagsToCertificate` | Add tags | `certificateArn`, `tagsJson` |

> ⚠️ `keyPem` is a secret. Remove it before you export or share the workflow.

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

### Example 1: List the Certificates

```json
{
  "region": "us-east-1",
  "operation": "listCertificates",
  "limit": 100
}
```

### Example 2: Request a Certificate

```json
{
  "region": "us-east-1",
  "operation": "requestCertificate",
  "domain": "example.com",
  "altDomains": "www.example.com"
}
```

AWS gives the certificate only after you prove that the domain is yours.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your AWS certificates
```

1. Open the **AWS Certificate Manager** node and fill in `accessKeyId` and `secretAccessKey`.
2. Set `region`.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the certificates. This example only reads.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### AWS refuses the key

**Cause:** The access key is wrong, was deleted, or the user does not have the permission for this operation.

**Solution:** Check both keys, then check the permissions of the user in **IAM**.

#### A certificate cannot be deleted

**Cause:** Another AWS service, such as a load balancer, [still uses it](https://docs.aws.amazon.com/acm/latest/APIReference/API_DeleteCertificate.html).

**Solution:** Remove the certificate from that service first.

#### The result is empty, or the resource is not found

**Cause:** `region` is not the region where you created the resource.

**Solution:** Copy the region shown at the top of the AWS Console.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SSL Labs](/docs/ssl-labs) - Test the SSL of a website
- [AWS ELB](/docs/aws-elb) - Read your load balancers

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
