---
node_id: "word-templates"
title: "Word Templates"
description: "Fill a Word (.docx) template with workflow data and get the new document as Base64."
category: "storage-files"
subcategory: "files-documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - word
  - docx
  - template
  - document
  - invoice
  - base64
related_nodes:
  - function
  - generate-base64-file
  - google-drive-file
  - gmail
  - if-else
  - log
---

<!-- SECTION: header -->
# Word Templates

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Fill a Word (`.docx`) template with data from your workflow: invoices, quotes, letters, certificates or reports. You write the document once in Word, with tags such as `{{name}}` where the data goes. The node replaces the tags and returns the new document as Base64. No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads the template from a link or from Base64 text, fills it with your data, and returns the new `.docx` file on the `success` output. Nothing is saved on the server: the file only exists in the output, ready for the next node.

### Key Features

- **Three kinds of tags:** Text values, parts shown only when a condition is true, and loops that repeat a part once per item (for example, the rows of a table)
- **Two operations:** Fill one document from one set of values, or build one document from a whole list of items
- **Template from anywhere:** The share link of Google Docs, Google Drive, OneDrive or Dropbox, any download link, or Base64 text from an earlier node
- **Missing tags reported:** The result lists the tags of the template that received no value

### Use Cases

- Create an invoice for each new order
- Send a personalized letter or certificate to each participant
- Build a stock report with one table row per product
- Fill a contract with the data of a form

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

This builds the workflow of [Example Workflow](#example-workflow): a **Function** gives the data, **Word Templates** fills the document, and **Google Drive File** saves it in your Drive.

1. In Google Docs, write a document with the line `Bonjour {{nom}}, vous avez {{age}} ans.`
2. Click **Share** → **General access** → **Anyone with the link**, and copy the link. See [Share the Template](#share-the-template).
3. Drag a **Manual Trigger**, a **Function**, a **Word Templates** and a **Google Drive File** node to the canvas, and connect them in this order, from each `success` output.
4. In **Function**, write `return { nom: "Ahmed", age: 25 };`
5. In **Word Templates**, paste the link in **Template URL** and type `bonjour` in **File Name**.
6. Under **Values**, click **Add item**. Set **Key** to `nom` and **Type** to `value`. Click **Expression** next to **Value**, and choose `nom` under the `success` output of **Function** in `outputs`. Do the same for `age`.
7. In **Google Drive File**, fill the Google account fields (see [Google Drive File](/docs/google-drive-file)) and set **Operation** to `upload`. Set **Name** to `fileName` and **Content Base64** to `data` of **Word Templates** with **Expression**, and choose `application/vnd.openxmlformats-officedocument.wordprocessingml.document` in **MIME Type**.
8. Save, start the workflow, then click the **Manual Trigger**. The file `bonjour.docx` is in your Google Drive. Open it: it says `Bonjour Ahmed, vous avez 25 ans.`

### Write the Template

Write the document in Word as usual, and put a tag where the data goes. A tag is a name between `{{` and `}}`.

| Tag in the template | Type in the node | What happens |
|---------------------|------------------|--------------|
| `{{nom}}` | `value` | Replaced by the text you give |
| `{{#paye}}Payée{{/paye}}` | `condition` | The text between the two tags stays only when the value is `true` |
| `{{^paye}}Non payée{{/paye}}` | `condition` | The text between the two tags stays only when the value is `false` |
| `{{#produits}}…{{/produits}}` | `loop` | The part between the two tags is repeated once per item of the list |

**Tag names** are case sensitive: `{{nom}}` and `{{Nom}}` are two different tags. Use letters, numbers and `_`.

**Table rows:** to get one row per item, put the opening tag in the first cell and the closing tag in the last cell of the same row. Inside, use the names of the item fields:

| Produit | Quantité | Prix |
|---------|----------|------|
| `{{#produits}}{{produit}}` | `{{quantite}}` | `{{prix}}{{/produits}}` |

With two products, the table gets two rows. With an empty list, the row disappears.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `fill` | Fills the template with one set of values: one document, one invoice, one letter | Values or Raw Data |
| `fillBatch` | Fills one loop of the template with a whole list of items, plus the values outside the loop | Loop Key, Items, Values |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `fill` | `fill` or `fillBatch` |
| Template Source | `templateSource` | `string` | ✅ Yes | `url` | `url`: a link to the file. `base64`: the file as Base64 text |
| Template URL | `templateUrl` | `string` | With `url` | — | Share link of Google Docs, Google Drive, OneDrive or Dropbox, or any link that downloads the `.docx` file |
| Template (Base64) | `templateBase64` | `string` | With `base64` | — | A `.docx` file as Base64 text, such as the `data` of an earlier node, or a data URL. It always starts with `UEsDB` |
| File Name | `fileName` | `string` | ✅ Yes | — | Name of the new document. `.docx` is added when there is no extension |
| Data Source | `dataSource` | `string` | With `fill` | `form` | `form`: one row per tag in **Values**. `raw`: one JSON object in **Raw Data** |
| Values | `values` | `array` | — | — | The tags to fill. See [Values](#values) |
| Raw Data | `rawData` | `object` | With `raw` | — | One JSON object with every tag. See [Raw Data](#raw-data) |
| Loop Key | `loopKey` | `string` | With `fillBatch` | — | Name of the loop that gets the items, such as `produits` |
| Items | `items` | `array` | With `fillBatch` | — | The list of items. Leave it empty to use the data of the node before, when it is a list |
| Start Delimiter | `startDelimiter` | `string` | — | `{{` | Characters that open a tag |
| End Delimiter | `endDelimiter` | `string` | — | `}}` | Characters that close a tag |

The form only shows the fields used by the selected operation and source.

### Values

Each item of **Values** fills one tag.

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Key | `key` | Name of the tag, without braces: `nom` for `{{nom}}`, `paye` for `{{#paye}}` |
| Type | `type` | `value`, `condition` or `loop` |
| Value | `value` | What to put in the tag. The format depends on the type, see below. Leave the selector next to it on `text` |

| Type | Type this in **Value** | Example |
|------|------------------------|---------|
| `value` | Any text or number | `Ahmed`, `270` |
| `condition` | `true` or `false` (`yes`, `no`, `1` and `0` also work), typed as text | `true` |
| `loop` | A JSON list of objects, with the field names used inside the loop | `[{"produit": "Clavier", "quantite": 1, "prix": 150}]` |

> Type the key without `{{ }}`. With braces, the node still works, but the form shows a warning next to the field.

### Raw Data

With **Data Source** set to `raw`, give every tag in one JSON object. Texts are values, `true` / `false` are conditions, and lists are loops:

```json
{
  "numero": "F-201",
  "nom": "Sara",
  "paye": false,
  "produits": [
    { "produit": "Écran", "quantite": 1, "prix": 900 }
  ]
}
```

This is the easiest way when the data already comes from an earlier node: click **Expression** next to **Raw Data** and choose the `success` output of that node under `outputs`.

### Share the Template

The node downloads the template each time it runs, so the file must be shared with **anyone who has the link**. Copy the share link of your service and paste it in **Template URL** as it is: the node turns it into a download link. `https://` is added when the link does not start with it.

| Where the template is | How to share it | Link to paste |
|-----------------------|-----------------|---------------|
| Google Docs | **Share** → **General access** → **Anyone with the link** | `https://docs.google.com/document/d/DOCUMENT_ID/edit?usp=sharing` |
| Google Drive (`.docx` file) | Right-click the file → **Share** → **Anyone with the link** | `https://drive.google.com/file/d/FILE_ID/view?usp=sharing` |
| OneDrive (personal) | **Share** → **Anyone with the link can view** | `https://1drv.ms/w/c/CID/TOKEN?e=abc123` |
| Dropbox | **Share** → **Copy link** | `https://www.dropbox.com/scl/fi/…/template.docx?rlkey=…&dl=0` |
| Your own server | — | Any link that downloads the `.docx` file |

With Google Docs and OneDrive, you can edit the template online: the next run uses your changes. With Google Drive, upload a new version of the same file (**Manage versions**) to keep the same link.

> To check a link from another service, paste it in your browser. If a `.docx` file is downloaded, the link works in the node. If a page opens, it does not.

#### Links That Do Not Work

The node refuses these links with a message that says why:

| Link | Why | What to do |
|------|-----|------------|
| Google Sheets, Google Slides, Google Forms | Not a text document | Write the template in Google Docs or Word |
| A Google Drive folder (`drive.google.com/drive/folders/…`) | A folder, not a file | Open the folder, right-click the `.docx` file and share it |
| A file that is not `.docx` (`.pdf`, `.doc`, `.odt`, `.xlsx`, `.txt`, images…) | Only Word `.docx` files have tags the node can fill | Open the file in Word and save it as `.docx` |
| A file that is not shared, or shared only with some people | The node is not signed in, so it cannot open private files | Share it with **Anyone with the link** |
| OneDrive for work or school, SharePoint | The node does not turn these links into download links | Use a link that downloads the file, or put the template on another service |

> The node never changes your template. It creates a new document in its output, and the template stays as it is, ready for the next run.

### Fill a Loop from a List (`fillBatch`)

Use `fillBatch` when the list comes from an earlier node, such as rows of a sheet or products from an API.

1. In the template, write the loop, such as the table row shown in [Write the Template](#write-the-template).
2. Set **Operation** to `fillBatch` and **Loop Key** to the loop name, such as `produits`.
3. Click **Expression** next to **Items** and choose the list from an earlier node. If the node just before sends the list itself, leave **Items** empty.
4. Add the tags outside the loop, such as the title or the date, in **Values**.

Each item must be an object, such as `{"produit": "Stylo", "quantite": 2, "prix": 5}`. A list can have up to 5,000 items.

### Use Values from an Earlier Step

Every field with an **Expression** button can take a value from an earlier node. For example, to put the client name of an order in `{{nom}}`:

1. Add an item in **Values** with **Key** `nom` and **Type** `value`.
2. Click **Expression** next to **Value** and choose the client name of the order under `outputs`.

You can do the same for **File Name**, to name each document after the order number.

### Notes

- **One line per value:** A value is written as one line. Line breaks inside a value become spaces.
- **Template size:** The template can be up to 25 MB.
- **Formatting:** The filled text keeps the font, size and color of the tag in the template.
- **Lists and objects in a value tag:** When a `value` tag gets a list or an object, it is written as JSON text, such as `{"ville":"Fès"}`. Use a `loop` to show a list as lines.
- **Field names in a loop:** Use simple names such as `{{produit}}`. Names with a dot, such as `{{client.nom}}`, are not filled.
- **Other delimiters:** If your document already uses `{{` for something else, change **Start Delimiter** and **End Delimiter**, for example to `[[` and `]]`, and write the tags as `[[nom]]`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. With `fillBatch` and an empty **Items**, this data is used as the list |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The new document |
| `error` | `Error` | A missing field, a link that does not give a `.docx` file, or a broken template |

### Output Structure

```json
{
  "fileName": "facture-F-200.docx",
  "data": "UEsDBAoAAAAIAENZnF2b/TfqrQAAACkBAAALAAAAX3JlbHMvLnJlbHON...",
  "fileSize": 1446,
  "mimeType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
  "missingTags": ["remarque"]
}
```

| Field | Description |
|-------|-------------|
| `fileName` | Name of the document, always ending with `.docx` |
| `data` | The document as Base64 text. Give it to the next node, such as an email attachment or a file upload. See [Read the Document](#read-the-document) |
| `fileSize` | Size of the document in bytes |
| `mimeType` | The type of a Word document |
| `missingTags` | Tags of the template that received no value. They are left empty in the document. An empty list means every tag was filled |

### Read the Document

The document is in `data` as Base64 text, such as `UEsDBAoAAAAI…`. This text is the file itself, written with letters: it cannot be read in the **Log** node or in the output panel. To open the document, send it to a node that saves or sends files, then open it there:

| Where to read it | Node | Fields to fill |
|------------------|------|----------------|
| In your Google Drive | [Google Drive File](/docs/google-drive-file), operation `upload` | **Name**: Expression → `fileName`. **Content Base64**: Expression → `data`. **MIME Type**: choose `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
| In an email | [Gmail](/docs/gmail), operation `send`, one item in **Attachments** | **File Name**: Expression → `fileName`. **Content (base64)**: Expression → `data`. **MIME Type**: choose `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |

In each field, click **Expression** and choose the field under the `success` output of **Word Templates** in `outputs`.

Then open the file in Google Drive or in the email, with Word or Google Docs. In the **Log** node, look at `fileName`, `fileSize` and `missingTags` to check the result before you send it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above. They use this template:

```text
Facture {{numero}}
Bonjour {{nom}},
| Produit                  | Quantité      | Prix                  |
| {{#produits}}{{produit}} | {{quantite}}  | {{prix}}{{/produits}} |
Total : {{total}} DH
{{#paye}}Cette facture est payée. Merci !{{/paye}}
```

### Example: Invoice from the Form

```json
{
  "operation": "fill",
  "templateSource": "url",
  "templateUrl": "https://drive.google.com/file/d/FILE_ID/view?usp=sharing",
  "fileName": "facture-F-200",
  "dataSource": "form",
  "values": [
    { "key": "numero", "type": "value", "value": "F-200" },
    { "key": "nom", "type": "value", "value": "Karim" },
    { "key": "total", "type": "value", "value": "270" },
    { "key": "paye", "type": "condition", "value": "true" },
    { "key": "produits", "type": "loop", "value": "[{\"produit\":\"Clavier\",\"quantite\":1,\"prix\":150},{\"produit\":\"Souris\",\"quantite\":2,\"prix\":60}]" }
  ]
}
```

The document says `Bonjour Karim,`, has two rows in the table and ends with `Cette facture est payée. Merci !`.

---

### Example: Invoice from Raw Data

```json
{
  "operation": "fill",
  "templateSource": "url",
  "templateUrl": "https://drive.google.com/file/d/FILE_ID/view?usp=sharing",
  "fileName": "facture-F-201",
  "dataSource": "raw",
  "rawData": {
    "numero": "F-201",
    "nom": "Sara",
    "total": 900,
    "paye": false,
    "produits": [{ "produit": "Écran", "quantite": 1, "prix": 900 }]
  }
}
```

The payment sentence is not shown, because `paye` is `false`.

---

### Example: Stock Report from a List

```json
{
  "operation": "fillBatch",
  "templateSource": "url",
  "templateUrl": "https://drive.google.com/file/d/FILE_ID/view?usp=sharing",
  "fileName": "stock",
  "loopKey": "produits",
  "items": [
    { "produit": "Stylo", "quantite": 1, "prix": 3 },
    { "produit": "Gomme", "quantite": 2, "prix": 6 },
    { "produit": "Cahier", "quantite": 4, "prix": 12 }
  ],
  "values": [
    { "key": "numero", "type": "value", "value": "INV-01" },
    { "key": "nom", "type": "value", "value": "Magasin" }
  ]
}
```

The table gets one row per item.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Fill a Word template and save it to Google Drive
```

This workflow fills a template with the data of a **Function** and saves the new document in Google Drive. The template is a Google Doc with the line `Bonjour {{nom}}, vous avez {{age}} ans.`, shared with anyone who has the link.

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Client** (Function) | Code: `return { nom: "Ahmed", age: 25 };` |
| **Word Templates** | **Operation** `fill`, **Template URL**: the link of the Google Doc, **File Name** `bonjour`. **Values**: `nom` and `age`, type `value`, each with **Expression** → the field of the same name under **Client** |
| **Google Drive File** | Your Google account fields, **Operation** `upload`, **Name**: Expression → `fileName` of **Word Templates**, **Content Base64**: Expression → `data` of **Word Templates**, **MIME Type** `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |

Save, start the workflow, then click the **Manual Trigger**. **Google Drive File** returns the new file, and `bonjour.docx` is in your Google Drive with `Bonjour Ahmed, vous avez 25 ans.`

To send the document by email instead, replace **Google Drive File** with **Gmail**: see [Read the Document](#read-the-document).

### Common Patterns

- **Invoice per order:** Webhook → Word Templates (`fill`, Raw Data from the order) → Gmail with the document attached
- **Monthly report:** Cron → read the rows of a table → Word Templates (`fillBatch`) → Google Drive File (`upload`)
- **Check the template:** Word Templates → If-Else on `missingTags` being empty, to stop when a tag was not filled

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A tag stays empty in the document

**Cause:** The key does not match the tag. Names are case sensitive, and a space or a typo makes another name.

**Solution:** Look at `missingTags` in the result. It lists the tags of the template that got no value. Use exactly the same name in **Key**.

#### A tag is printed as it is, such as `{{nom}}`

**Cause:** **Start Delimiter** and **End Delimiter** do not match the ones in the template.

**Solution:** Use the same characters as in the template. With the default values, tags are written `{{name}}`.

#### The table has no rows

**Cause:** The loop list is empty, or the loop name is not the same in the template and in the node.

**Solution:** Check the list, and use the same name in **Key** (or **Loop Key**) and in `{{#name}}`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `the Template URL returned a web page, not a .docx file …` | The file is not shared, or the link opens a page of a service the node does not know | Share the file with **Anyone with the link**. For another service, use a link that downloads the file. See [Share the Template](#share-the-template) |
| `Template download failed [404]: check the Template URL, and that the file is shared.` | No file at this link | Check the link, or the file ID |
| `Template download failed [403]: check the Template URL, and that the file is shared.` | The site refuses to give the file, often because it is not shared | Share the file with anyone who has the link. See [Share the Template](#share-the-template) |
| `Word Templates network error: could not download the template …` | The server running Fusion cannot reach the link | Check the address, and that the site is reachable |
| `templateUrl is required when Template Source is url.` | **Template URL** is empty | Paste the link of the template |
| `templateUrl is not a valid link …` | The text is not a link, for example it has a space | Copy the whole link from the address bar or the **Share** window |
| `templateUrl is a Google Sheets link …`, `… Google Slides link …`, `… Google Forms link …` | The link is not a text document | Write the template in Google Docs or Word |
| `templateUrl is a Google Drive folder link …` | The link opens a folder | Share the `.docx` file itself and use its link |
| `templateUrl points to a .pdf file …` (or `.doc`, `.xlsx`…) | The link is not a Word `.docx` file | Save the file as `.docx` |
| `the file at the Template URL is a PDF file …`, `… is an old Word (.doc) file …` | The downloaded file is not a `.docx` file | Save the file as `.docx` |
| `the template is an Excel file …`, `… a PowerPoint file …` | The file is not a Word document | Use a Word `.docx` file |
| `Template (Base64) must be a .docx file as Base64 text (it starts with UEsDB)` | **Template (Base64)** holds something else than a `.docx` file | Give the `data` of a `.docx` file from an earlier node |
| `templateBase64 is a PDF file …`, `… is not a Word (.docx) file.` | The Base64 text is another kind of file | Give the Base64 of a `.docx` file |
| `templateBase64 is not valid Base64.` | **Template (Base64)** does not hold Base64 text | Give the `data` of a `.docx` file from an earlier node |
| `the template is not a valid .docx file.` | The file is not a Word document | Save the template as `.docx` in Word or write it in Google Docs. `.doc` files do not work |
| `Template error: The tag beginning with "{{nom" is unclosed` | A tag has no closing `}}` | Fix the tag in the template |
| `Template error: The loop with tag "produits" is unclosed` | A loop has no `{{/produits}}` | Add the closing tag |
| `condition "paye" must be true or false (or yes / no).` | A condition value is not `true` or `false` | Type `true` or `false` |
| `loop "produits" must be valid JSON.` | The loop value is not a JSON list | Type a list such as `[{"produit": "Stylo"}]` |
| `loop "produits" item 1 must be an object.` | An item of the list is not an object | Give each item as `{"name": value}` |
| `key "nom" is used twice.` | Two rows of **Values** have the same key | Keep one row per key |
| `rawData must be an object …` | **Raw Data** is not a JSON object | Give one object between `{ }` |
| `loopKey is required.` | **Loop Key** is empty with `fillBatch` | Type the loop name |
| `items is empty …` | The list for `fillBatch` has no items | Give a list, or connect a node that sends one |
| `items must be a list of objects …` | **Items** is empty and the node before does not send a list | Choose the list in **Items** |
| `key "produits" is used in Values and as Loop Key.` | The loop name is also in **Values** | Remove it from **Values** |
| `fileName must not contain \ / : * ? " < > \|.` | The file name has a character that files cannot have | Remove the character |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Prepare the data of the document
- [Google Drive File](/docs/google-drive-file) - Save the document in Google Drive
- [Gmail](/docs/gmail) - Send the document as an attachment
- [Generate Base64 File](/docs/generate-base64-file) - Create CSV, XLSX, HTML, JSON or TXT files
- [If-Else](/docs/if-else) - Stop when `missingTags` is not empty
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
