---
node_id: "fmi"
title: "IMF API Node"
description: "Get International Monetary Fund (IMF) statistics, structures and metadata from the IMF SDMX 3.0 API (CPI, GDP, exchange rates, balance of payments…)."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - imf
  - fmi
  - sdmx
  - economics
  - statistics
  - open-data
related_nodes:
  - world-bank
  - http-request
---

<!-- SECTION: overview -->
# IMF API Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read **International Monetary Fund (IMF)** data from its public **SDMX 3.0** API (`https://api.imf.org/external/sdmx/3.0`). You can get time series (consumer prices, GDP, exchange rates, government finance, balance of payments…), the structures that describe them (dataflows, code lists, data structures) and their reference metadata.

No API key is needed. The API answers in SDMX-JSON.

### Use Cases

- **Economic dashboard:** Get the latest CPI of several countries each month.
- **Research:** Download a full time series for analysis in a Code or LLM node.
- **Discovery:** List the available dataflows and the country or indicator codes they use.

### SDMX in short

| Term | Meaning | Example |
|------|---------|---------|
| Agency | Who owns the data | `IMF.STA` (Statistics Department), `IMF` |
| Dataflow (resource) | A dataset | `CPI` |
| Version | Version of the dataflow | `+` (latest stable), `latest`, `5.0.0` |
| Key | Filter on the dimensions, separated by dots, `*` = all | `USA.CPI.CP01.IX.M` (country.index.item.unit.frequency) |
| Context | Type of object the request is about | `dataflow` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Operations

| Operation | Request | Required fields |
|-----------|---------|-----------------|
| `data` (default) | `GET /data/{dataContext}/{dataAgencyID}/{dataResourceID}/{dataVersion}/{dataKey}` | all 5 |
| `availability` | `GET /availability/{context}/{agencyID}/{resourceID}/{version}/{key}/{componentID}` | all 6 (`availability…` fields) |
| `metadataMetadataflow` | `GET /metadata/metadataflow/{flowAgencyID}/{flowID}/{flowVersion}/{providerRef}` | all 4 |
| `metadataMetadataset` | `GET /metadata/metadataset/{providerID}/{metadatasetID}/{version}` | all 3 |
| `metadataStructure` | `GET /metadata/structure/{artefactType}/{agencyID}/{resourceID}/{version}` | all 4 |
| `structureWithItemID` ⚠️ | `GET /structure/{structureType}/{agencyID}/{resourceID}/{version}/{itemID}` | all 5 |
| `structureWithVersion` ⚠️ | `GET /structure/{structureType}/{agencyID}/{resourceID}/{version}` | all 4 |
| `structureWithoutVersion` ⚠️ | `GET /structure/{structureType}/{agencyID}/{resourceID}` | 3 |
| `structureWithoutResourceID` ⚠️ | `GET /structure/{structureType}/{agencyID}` | 2 |
| `structureRoot` ⚠️ | `GET /structure/{structureType}` | `structureType` |

⚠️ The `structure…` fields (`structureType`, `structureAgencyID`, `structureResourceID`, `structureVersion`) are hidden in the node form, so these operations cannot be filled in from the UI. See Troubleshooting.

Every path segment is required by the node. Use `*` (all) or `+` (latest stable version) when you don't want to filter.

### Main parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `operation` | `enum` | Operation to run. Default `data`. |
| `baseUrl` | `string` | API base URL. Default `https://api.imf.org/external/sdmx/3.0`. |
| `dataContext` / `availabilityContext` | `string` | Usually `dataflow`. |
| `dataAgencyID` / `availabilityAgencyID` / … | `string` | Agency, e.g. `IMF.STA`. |
| `dataResourceID` / … | `string` | Dataflow ID, e.g. `CPI`. |
| `dataVersion` / … | `string` | `+`, `latest` or a version such as `5.0.0`. |
| `dataKey` / `availabilityKey` | `string` | Series key, e.g. `USA.CPI.CP01.IX.M`, or `*` for all. Several values: `USA+FRA.CPI.CP01.IX.M`. |
| `availabilityComponentID` | `string` | Dimension to list values for, e.g. `COUNTRY`, or `*`. |
| `metadataStructureArtefactType` | `string` | e.g. `dataflow`. |

### Query parameters (`queryParams`)

| Field | Description |
|-------|-------------|
| `lastNObservations` / `firstNObservations` | Keep only the last / first N values of each series. |
| `updatedAfter` | Only data changed after this date (ISO 8601). |
| `c` | Filter on a component, e.g. `TIME_PERIOD` range (SDMX 3.0 syntax). |
| `dimensionAtObservation` | Layout of the answer, e.g. `TIME_PERIOD` or `AllDimensions`. |
| `attributes`, `measures` | Which attributes / measures to return (`all`, `none`, `dsd`…). |
| `references`, `detail` | For structures: related artefacts to include (`children`, `all`…) and detail level (`full`, `allstubs`…). |
| `mode`, `includeHistory`, `asOf` | Availability mode, history of revisions, data as of a date. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The SDMX-JSON answer of the IMF API, unchanged. |
| `error` | `Error` | `IMF API Error (Status: <code>): <status text>`. |

#### `data` — CPI of the United States, last 2 months (shortened)

```json
{
  "meta": {},
  "data": {
    "dataSets": [
      {
        "structure": 0,
        "action": "Replace",
        "series": {
          "0:0:0:0:0": {
            "attributes": [
              0,
              null,
              0,
              "2010A",
              null
            ],
            "observations": {
              "0": [
                "149.7092999245008",
                null,
                0,
                "2010A",
                null
              ],
              "1": [
                null,
                null,
                0,
                "2010A",
                null
              ]
            }
          }
        }
      }
    ],
    "structures": [
      {
        "dimensions": {
          "series": [
            "COUNTRY",
            "INDEX_TYPE",
            "COICOP_1999",
            "TYPE_OF_TRANSFORMATION",
            "FREQUENCY"
          ],
          "observation": [
            "TIME_PERIOD"
          ]
        },
        "...": "..."
      }
    ]
  }
}
```

SDMX-JSON stores codes by position: the series key `0:0:0:0:0` and observation keys `0`, `1` are indexes into `structures[0].dimensions`, and each observation is `[value, attributes…]`. Use a Code node to turn it into a flat table.

#### `structureWithoutVersion` (`dataflow`, `IMF.STA`, `CPI`, shortened)

```json
{
  "data": {
    "dataflows": [
      {
        "id": "CPI",
        "agencyID": "IMF.STA",
        "version": "5.0.0",
        "name": "Consumer Price Index (CPI)",
        "structure": "urn:sdmx:org.sdmx.infomodel.datastructure.DataStructure=IMF.STA:DSD_CPI(5.0+.0)",
        "annotations": [
          {
            "id": "@IMF",
            "title": "H_CPI_BY_COMPONENT"
          }
        ]
      }
    ]
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get IMF CPI data
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **IMF API Node Node:** Gets the last 12 months of the US consumer price index.
3. **Log Node:** Displays the result.

### Example Configurations

#### Last 12 values of a CPI series

```json
{
  "operation": "data",
  "dataContext": "dataflow",
  "dataAgencyID": "IMF.STA",
  "dataResourceID": "CPI",
  "dataVersion": "+",
  "dataKey": "USA.CPI.CP01.IX.M",
  "queryParams": {
    "lastNObservations": "12"
  }
}
```

#### Countries available in the CPI dataflow

```json
{
  "operation": "availability",
  "availabilityContext": "dataflow",
  "availabilityAgencyID": "IMF.STA",
  "availabilityResourceID": "CPI",
  "availabilityVersion": "+",
  "availabilityKey": "*",
  "availabilityComponentID": "COUNTRY"
}
```

#### Reference metadata of all metadataflows

```json
{
  "operation": "metadataMetadataflow",
  "metadataflowFlowAgencyID": "*",
  "metadataflowFlowID": "*",
  "metadataflowFlowVersion": "*",
  "metadataflowProviderRef": "*"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. The IMF API is public.
- Large requests (`dataKey: *` on a big dataflow) can return very big answers. Filter with the key and `lastNObservations`.
- Check the IMF terms of use before republishing the data.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `structure…` operations: `All parameters are required for structure … operation`
- **Cause:** The `structureType`, `structureAgencyID`, `structureResourceID` and `structureVersion` fields are hidden in the form (their display rule can never be true), so they stay empty.
- **Solution:** Use the HTTP Request node, e.g. `GET https://api.imf.org/external/sdmx/3.0/structure/dataflow/IMF.STA/CPI`, or `/structure/dataflow` to list all dataflows. These operations work when the fields are set in the workflow JSON.

#### `All parameters are required for data operation: ...`
- **Cause:** A path field is empty.
- **Solution:** Fill all fields; use `*` or `+` instead of leaving one empty.

#### `Unexpected end of JSON input` / JSON error
- **Cause:** The API answered `204 No Content` (nothing matches, e.g. wrong agency for a code list such as `IMF.STA/CL_COUNTRY`). The node always reads JSON.
- **Solution:** Check the agency and IDs. Code lists often belong to `IMF`, e.g. `/structure/codelist/IMF/CL_COUNTRY`.

#### `IMF API Error (Status: 400)`
- **Cause:** Invalid combination, e.g. `lastNObservations` with `dimensionAtObservation: AllDimensions` (forbidden by the API), or a bad key format.
- **Solution:** Remove one of the parameters, or check the key against the dataflow dimensions.

#### Empty `dataSets` (no `series`)
- **Cause:** The key matches no series (e.g. wrong country code).
- **Solution:** Use `availability` to list the valid codes of a dimension.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
