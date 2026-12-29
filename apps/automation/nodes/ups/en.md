---
node_id: "ups"
title: "UPS"
description: "Follow a UPS parcel with its tracking number."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - ups
  - tracking
  - shipping
  - parcel
  - logistics
related_nodes:
  - dhl
  - track123
  - tracktry
---

<!-- SECTION: header -->
# UPS

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow a UPS parcel with its tracking number.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **UPS** node asks the UPS Tracking API where a parcel is. You give a tracking number, and you get the last activity or the full history.

> ⚠️ **UPS asks for a shipping account.** This page describes the settings of the node, but the node was not tested with a real account.

> ⚠️ **Client ID and Client Secret do not work alone.** The node says so in its own settings. Use an `accessToken`.

### Use Cases

- Tell a customer where the parcel is
- Check the parcels of the day and send a summary
- Start another step when a parcel is delivered

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `accessToken` | `string` | ❌ No | — | UPS OAuth token. When it is set, the node uses it first. Best choice |
| `username` | `string` | ❌ No | — | UPS user name. Needs `password` and `accessLicenseNumber` too |
| `password` | `string` | ❌ No | — | UPS password |
| `accessLicenseNumber` | `string` | ❌ No | — | UPS access license number |
| `clientId` | `string` | ❌ No | — | Does not work yet, leave it empty |
| `clientSecret` | `string` | ❌ No | — | Does not work yet, leave it empty |

No login field is marked as required, but UPS does not answer without a login.

> ⚠️ Keep the token and the password private. Remove them before you export or share the workflow.

### How to Get the Token

1. Sign in on the [UPS Developer Portal](https://developer.ups.com) with your UPS account.
2. Create an app and link it to your UPS shipping account. Add the **Tracking** product.
3. Copy the Client ID and the Client Secret of the app.
4. Ask UPS for a token with this command. Put your Client ID in it. The command then asks for a password: paste the Client Secret.

```bash
curl -X POST https://onlinetools.ups.com/security/v1/oauth/token -u "YOUR_CLIENT_ID" -d "grant_type=client_credentials"
```

5. Copy the value of `access_token` from the answer and paste it in `accessToken`.

The token stops working after some time. `expires_in` in the answer gives this time in seconds. After that, ask for a new token.

For the test server, use `https://wwwcie.ups.com` in the command in place of `https://onlinetools.ups.com`.

### Tracking

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `Track Shipment` | What to do. There is only one choice |
| `trackingNumber` | `string` | For tracking | — | UPS tracking number, e.g. `1Z999AA10123456784` |
| `requestOption` | `string` | ❌ No | `1` | `1` for the last activity only, `all` for the full history |

### Server

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `useTestEnvironment` | `boolean` | ❌ No | `false` | Use the UPS test server (CIE) |
| `baseUrl` | `string` | ❌ No | `https://onlinetools.ups.com` | Address of the UPS API. Keep the default value unless you use your own or a regional server |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from UPS |
| `error` | `Error` | UPS refused the request, or a setting is wrong |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the settings only. The token is left out.

### Example: Last Activity of a Parcel

```json
{
  "operation": "Track Shipment",
  "trackingNumber": "1Z999AA10123456784",
  "requestOption": "1"
}
```

### Example: Full History of a Parcel

```json
{
  "operation": "Track Shipment",
  "trackingNumber": "1Z999AA10123456784",
  "requestOption": "all"
}
```

### Example: Use the Test Server

```json
{
  "useTestEnvironment": true,
  "operation": "Track Shipment",
  "trackingNumber": "1Z999AA10123456784",
  "requestOption": "1"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a UPS parcel
```

1. Open the **UPS** node and paste your token in `accessToken`.
2. The example uses the test server. For a real parcel, turn off `useTestEnvironment` and write your tracking number.
3. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer from UPS.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The login fails with Client ID and Client Secret

**Cause:** The node cannot use these two fields alone yet.

**Solution:** Get a token as shown in the configuration section, and paste it in `accessToken`.

#### The token worked before, and now UPS refuses it

**Cause:** The token is too old.

**Solution:** Ask for a new token and paste it in the node.

#### UPS refuses a new token

**Cause:** The token may come from the other server.

**Solution:** Get the token from the same server as the node: test server with `useTestEnvironment` on, normal server with it off.

#### The parcel is not found

**Cause:** The number is wrong, or you look for a real parcel on the test server.

**Solution:** Check the number on the UPS website, and turn off `useTestEnvironment`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DHL](/docs/dhl) - Follow DHL parcels
- [Track123](/docs/track123) - Follow parcels of many carriers
- [Tracktry](/docs/tracktry) - Follow parcels of many carriers

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
