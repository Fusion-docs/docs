---
node_id: "zoho-forms-trigger"
title: "Zoho Forms Trigger"
description: "Start a workflow on every new entry of a Zoho Forms form, through a webhook you add to the form in Zoho Forms."
category: "triggers"
subcategory: "Zoho Forms"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - zoho
  - zoho-forms
  - forms
  - trigger
  - webhook
related_nodes:
  - webhook
  - zoho-crm
  - gmail
---

<!-- SECTION: overview -->
# Zoho Forms Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Zoho Forms form receives a new entry**. The node gives you a webhook address; you paste it once in the form's **Webhooks** integration in Zoho Forms. From then on, every submitted entry starts the workflow with all its fields.

No API key is needed. An optional **Secret Token** makes sure that only your form can start the workflow.

### Use Cases

- **Lead capture:** Send each new contact request to a CRM as soon as it is submitted.
- **Notifications:** Email the team or post in a chat channel when someone registers.
- **Data entry:** Add each entry to a spreadsheet or a database.

### How it works

1. **Workflow starts:** The node opens its webhook address, shown in the node settings.
2. **Someone submits the form:** Zoho Forms sends the entry to this address as JSON.
3. **The node checks the Secret Token** (if you set one). A request without the right `X-Fusion-Token` header is refused with `401` and never starts the workflow.
4. **The node answers Zoho Forms** with `200` and starts the workflow with the entry.
5. **Workflow stops:** The node closes its address. Zoho Forms keeps the webhook; entries sent while the workflow is stopped are not received.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `secretToken` | `string` | No | A secret of your choice. When set, every request must carry it in the `X-Fusion-Token` header, or it is refused. Store it as a Fusion secret. |

### Setup in Zoho Forms

Do this once per form, after you have added the node to your workflow.

1. **Get the webhook address.** Open the node in Fusion and click the copy button next to the address you need. You can also hover the node on the canvas and click the link icon. A draft shows two addresses:

   | Address | Use it for |
   |---------|------------|
   | **Draft URL** (`…/webhook/draft/<workflow id>/zoho-forms-trigger/<node id>`) | Testing while you build the workflow. |
   | **Production URL** (`…/webhook/<workflow id>/zoho-forms-trigger/<node id>`) | The published workflow. Use this one in your live form. |

   The address uses the workflow's and the node's IDs, so it stays the same as long as you keep this node. If you delete the node and add a new one, update the address in Zoho Forms.

2. **Open the form's webhooks.** In Zoho Forms, open the form, then **Integrations → Developer & Automation → Webhooks**, and click **Configure Webhook**.

3. **Fill in the webhook:**

   | Zoho Forms field | Value |
   |------------------|-------|
   | **Webhook URL** | The address from step 1. |
   | **Authorization Type** | General |
   | **Custom Headers** | Only if you set a Secret Token: key `X-Fusion-Token`, value = your token. |
   | **Content Type** | `application/json` |
   | **JSON Type** | Flat JSON or Nested JSON. Both work. |
   | **Payload Mapping** | Click **Auto-Map Fields**, then give each parameter a clear name (e.g. `FirstName`, `Email`). These names become the keys of `fields` in the output. |

4. Click **Save**. Make sure **Webhooks Status** is on.

5. **Test it.** Start the workflow in Fusion, then click **Test Webhook → Run Test** in Zoho Forms. A working setup shows **Status Code 200** and the response `{"received": true}`.

### Requirements

- The workflow must be **running** to receive entries.
- Zoho Forms must reach Fusion over the internet. On a local installation, use a public HTTPS tunnel to the Fusion API and put the tunnel address in place of the start of the copied URL.
- Use the **`application/json`** content type. Other content types are refused with `400`.
- File uploads are not sent: Zoho Forms does not transfer attachments with JSON.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new entry (see below). |
| `error` | `string` | A problem that happened while the workflow was running, e.g. a failed answer to Zoho Forms. |

### Event fields

| Field | Description |
|-------|-------------|
| `fields` | The entry, with the parameter names you chose in **Payload Mapping**. Subforms come as lists, and Nested JSON keeps its nesting. |
| `query` | The **URL Parameters** you added to the webhook in Zoho Forms, if any. Otherwise `{}`. |
| `receivedAt` | When Fusion received the entry (ISO 8601, UTC). |

### Answers to Zoho Forms

| Code | When |
|------|------|
| `200` | The entry was accepted and the workflow started. |
| `400` | The body is empty or is not a JSON object. |
| `401` | A Secret Token is set and the `X-Fusion-Token` header is missing or wrong. |
| `503` | The workflow is paused. |

### Output Example

```json
{
  "fields": {
    "FirstName": "Ada",
    "LastName": "Lovelace",
    "Email": "ada@example.com",
    "Message": "I would like a demo.",
    "AddedTime": "29-Dec-2026 18:19:02"
  },
  "query": {},
  "receivedAt": "2026-12-29T12:49:06.329Z"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Email the team on each new Zoho Forms entry
```

### How it flows

1. **Zoho Forms Trigger:** Starts the workflow when the form is submitted.
2. **Gmail:** Sends an email with the entry.
3. **Log Node:** Displays the result.

### Example Configurations

#### Accept only your form

```json
{
  "secretToken": "{{ secrets.ZOHO_FORMS_TOKEN }}"
}
```

In Zoho Forms, add the custom header `X-Fusion-Token` with the same value.

#### Use the entry in the next node

Use expressions with the names from **Payload Mapping**, e.g.:

- Subject: `New contact: {{ input.fields.FirstName }} {{ input.fields.LastName }}`
- Body: `{{ input.fields.Message }}`

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the Secret Token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Anyone who knows the webhook address can send data to it. Set a **Secret Token** so that only requests from your form start the workflow.
- The token is compared in constant time and is never written in logs or in answers.
- Zoho Forms sends the token in a header over HTTPS. Use an `https://` webhook address.
- Entries hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Zoho Forms shows `401`
- **Cause:** The Secret Token is set in Fusion but the header in Zoho Forms is missing or different.
- **Solution:** In the webhook settings, check the custom header: key `X-Fusion-Token`, value exactly the token (no spaces).

#### Zoho Forms shows `400`
- **Cause:** The content type is not `application/json`, or no field is mapped.
- **Solution:** Set **Content Type** to `application/json` and map at least one field in **Payload Mapping**.

#### Zoho Forms shows `404` or cannot connect
- **Cause:** The workflow is not running, the address belongs to the other version of the workflow (draft or production), or the address is not reachable from the internet.
- **Solution:** Start the workflow, then copy the address again from the node settings: the Draft URL while you test, the Production URL once the workflow is published.

#### Zoho Forms shows `503`
- **Cause:** The workflow is paused.
- **Solution:** Resume the workflow. Zoho Forms does not resend entries on its own; you can push a failed entry again from **All Entries** in Zoho Forms.

#### `Zoho Forms Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### The output keys are `Field_1`, `Field_2`…
- **Cause:** **Auto-Map Fields** gives generic names.
- **Solution:** Rename each parameter in **Payload Mapping**, then save.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Webhook](/docs/webhook) – Receive requests from any other service
- [Zoho CRM](/docs/zoho-crm) – Create leads or contacts from form entries
- [Gmail](/docs/gmail) – Email the team about each entry

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
