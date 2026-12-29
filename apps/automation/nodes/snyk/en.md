---
node_id: "snyk"
title: Snyk CVE Lookup
description: The Snyk CVE Lookup action checks a specific package version for known security vulnerabilities (CVEs).
category: Security & Networking
subcategory: Security Intelligence
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- snyk
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# Snyk CVE Lookup

> **Category:** Security & Networking | **Subcategory:** Security Intelligence
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The Snyk CVE Lookup action checks a specific package version for known security vulnerabilities (CVEs). It can be used in dependency review and vulnerability monitoring workflows to obtain information about a package from Snyk.

| Property | Value |
| --- | --- |
| Node ID | snyk |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| packageName | String | Optional in UI | Name of the dependency to look up. |
| packageManager | Enum | npm | Package ecosystem; see supported values below. |
| version | String | Optional in UI | Exact version of the dependency. |
| apiKey | String | Yes | Snyk API-enabled credential. Reference a stored secret. |

Supported package manager values: npm, maven, pypi, composer, nuget, gem, go, hex, pub, swiftpm and cocoapods. Expression mode is available for action parameters.

### Authentication and API access

The supplied form identifies API Key as a required field. Snyk documents that personal tokens on Free and Team plans cannot authenticate to the direct API; API-enabled entitlement is required. Confirm the applicable organization plan and credentials before using the action.

For the API access requirements, see Snyk’s official authentication guide:

[Snyk — Authentication for API](https://docs.snyk.io/developer-tools/snyk-api/authentication-for-api)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Receives the trigger event or upstream workflow data. |
| Success | Intended to return vulnerability lookup results; actual response structure has not been observed. |
| Error | Returns operation failure information, including authentication failures. |

Use an authorized API credential stored in Fusion’s secret manager. Never include the credential in documentation or committed workflow files.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: Snyk CVE Lookup example
```

Connect Manual Trigger to Snyk CVE Lookup. Supply an authorized API-enabled key securely, then use the package name, ecosystem and exact version in the example graph. Connect Success to Log to inspect the result. This example was not executed because an API-enabled credential was unavailable. No lookup response is asserted.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
