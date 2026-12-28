---
node_id: "google-cloud-storage"
title: "Google Cloud Storage node"
description: "The Google Cloud Storage node manages buckets and objects in Google Cloud Storage."
category: "Storage & Files"
subcategory: "Files & Documents"
language: "en"
---

# Google Cloud Storage node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google Cloud Storage node manages buckets and objects in Google Cloud Storage. It enables automated file storage, retrieval and resource management.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-cloud-storage |
| Documentation status | Partially complete — live execution pending |

### Supported operations

| Operation | Purpose |
|---|---|
| listBuckets | List buckets in a Google Cloud project. |
| getBucket | Retrieve bucket information. |
| createBucket | Create a storage bucket. |
| updateBucket | Modify bucket settings. |
| deleteBucket | Delete a bucket. |
| listObjects | List objects in a bucket. |
| getObject | Retrieve object metadata. |
| uploadObject | Upload data as an object. |
| downloadObject | Retrieve object content. |
| deleteObject | Delete an object. |
| copyObject | Copy an object to a destination. |
| updateObjectMetadata | Modify object metadata. |

Source: Fusion Automation node configuration supplied by the tester. Operation names are confirmed from the selector; operation-specific execution behavior has not been tested.

### Billing prerequisite

Creating and storing data in a new bucket requires a billing-enabled Google Cloud project. Existing authorized buckets may be used without personal billing. Charges depend on resource usage. See [Cloud Storage FAQ](https://docs.cloud.google.com/storage/docs/faq).

## 2. Configuration

The supplied interface displays the following fields with listBuckets selected. Other operations may expose additional fields; their exact names are not yet confirmed.

| Parameter | Required in UI | Description |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Explanation of the node’s purpose. |
| clientId | Yes | OAuth 2.0 client identifier. |
| clientSecret | Yes | OAuth 2.0 client secret. |
| redirectUri | No | OAuth callback URI; displayed default: http://localhost. |
| refreshToken | No | OAuth credential used to obtain a new access token. |
| accessToken | No | OAuth credential for authorized API requests. |
| operation | Selector | Select the storage operation; displayed: listBuckets. |
| project | No | Google Cloud project ID; supply it for listing project buckets. |

The interface supports expression mode for operation parameters, enabling references to earlier node outputs where appropriate.

### Prerequisites

- Select a company-approved Google Cloud project with Cloud Storage access and billing enabled for new resources.
- Ensure the Cloud Storage API is available in the target project.
- Create or obtain approved OAuth client credentials and authorize an account with the appropriate Cloud Storage scope and IAM permissions.
- Use an authorized redirect URI matching the OAuth client configuration; obtain a valid access token and, when needed, a refresh token through the authorized consent flow.
- For listBuckets, grant the testing identity storage.buckets.list on the project. Use least-privilege permissions for subsequent operations.

References: [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server); [List buckets permissions](https://docs.cloud.google.com/storage/docs/listing-buckets).

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

Objective: list available buckets in a designated Google Cloud project without creating or deleting resources.

### Workflow

| Manual Trigger | Google Cloud Storage |
|---|---|
| Start execution on demand. | listBuckets — retrieve authorized project buckets. |

### Example configuration

| Parameter | Value |
|---|---|
| Label | GCS-List-Buckets |
| Description | List available project buckets. |
| clientId | &lt;OAuth client ID&gt; |
| clientSecret | &lt;OAuth client secret&gt; |
| redirectUri | Authorized OAuth redirect URI |
| refreshToken | &lt;Authorized refresh token&gt;, when applicable |
| accessToken | &lt;Valid access token&gt;, when applicable |
| operation | listBuckets |
| project | &lt;Google Cloud project ID&gt; |

### Execution steps

1. Add a Manual Trigger and connect it to the Google Cloud Storage node.
2. Select listBuckets, configure the fields above using authorized credentials, then save the workflow.
3. Execute the workflow and inspect its output. Compare the returned bucket names with the Google Cloud console for the same project.

### Expected result

An authorized request returns the project’s bucket collection (which may be empty). Capture the actual Fusion Automation output before documenting its JSON schema. No execution output is available at this stage.

## 4. Error handling and validation

The following scenarios are planned checks based on Google Cloud API behavior. They are not observed Fusion Automation errors.

| Scenario | Expected behavior |
|---|---|
| Valid credentials and project | Bucket list is retrieved, or an empty collection is returned. |
| Expired or invalid access token | Authentication fails or a valid refresh token is used; confirm connector behavior. |
| Insufficient IAM permission | Access is denied. |
| Incorrect project ID | Request fails or returns no authorized resources, depending on the API response. |
| Billing unavailable for new resources | Creation or storage operations may be blocked. |

### Validation checklist

| Test | Status |
|---|---|
| List project buckets | Not run |
| Bucket create, read, update and delete | Not run |
| Object upload, read, download, list, copy, metadata update and delete | Not run |
| Authentication and permission error handling | Not run |

### Use cases and security

Use this node for document storage, automated backups, file transfer and cloud resource inventory. Use approved test projects, synthetic files and restricted IAM permissions. Keep credentials out of documentation, workflow exports and execution logs. Do not run update or delete operations on production resources. Review costs and clean up test objects when authorized.

For cost planning, see [Cloud Storage pricing examples](https://cloud.google.com/storage/pricing-examples).

### Completion status

Done partiel. Node overview, visible configuration, available operations and a proposed example workflow are documented. Live validation and actual output/error capture remain pending because a billing-enabled testing environment is required for the full storage lifecycle.
