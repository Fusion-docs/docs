---
node_id: "amadeus"
title: "Amadeus Flight Status"
description: "Get the times of a flight from Amadeus. This service is closed."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - amadeus
  - flight
  - travel
  - airline
related_nodes:
  - http-request
  - open-sky
  - function
---

<!-- SECTION: header -->
# Amadeus Flight Status

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Get the departure and arrival times of a flight.

> **This service is closed.** Amadeus [closed its Self-Service APIs](https://developers.amadeus.com) on July 17, 2026, so the address of this node does not exist any more. This page helps you understand and replace an old workflow.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node asked Amadeus for one flight on one date, and returned its airports and its times.

### Use Cases

- Read an old workflow that contains this node
- Replace it with a service that is still open

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Replace This Node

You have two choices:

- **Your company has a contract with Amadeus:** the Enterprise APIs are still open. Ask Amadeus for the address and the way to sign in, then use the [HTTP Request](/docs/http-request) node.
- **You have no contract:** choose another flight service that has an API, and call it with the [HTTP Request](/docs/http-request) node. To see the planes that are flying now, use [OpenSky Network](/docs/open-sky).

Then change the next steps, because the names of the fields are different in each service, and delete the old node.

### Parameters

These are the fields of the old node:

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Access Token | `accessToken` | `string` | ✅ Yes | — | An Amadeus access token |
| Base URL | `baseUrl` | `string` | ❌ No | `https://test.api.amadeus.com/v2` | The address of the API |
| Operation | `operation` | `string` | ✅ Yes | `Get Flight Status` | The only operation |
| Carrier Code | `carrierCode` | `string` | ✅ Yes | — | The code of the airline: `AT` for Royal Air Maroc |
| Flight Number | `flightNumber` | `string` | ✅ Yes | — | The number without the airline code: `205` |
| Scheduled Departure Date | `scheduledDepartureDate` | `string` | ✅ Yes | — | The date of departure: `2026-12-25` |
| Operational Suffix | `operationalSuffix` | `string` | ❌ No | — | A letter after the number, when there is one |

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
| `success` | `object` | The flight |
| `error` | `Error` | The service did not answer. This is the case since it closed |

### Output Structure

An old workflow received this result:

```json
{
  "success": true,
  "operation": "Get Flight Status",
  "data": {
    "meta": { "count": 1 },
    "data": [
      {
        "type": "DatedFlight",
        "scheduledDepartureDate": "2026-06-01",
        "flightDesignator": { "carrierCode": "AT", "flightNumber": 205 },
        "flightPoints": [
          {
            "iataCode": "JFK",
            "departure": { "timings": [{ "qualifier": "STD", "value": "2026-06-01T20:30-04:00" }] }
          },
          {
            "iataCode": "CMN",
            "arrival": { "timings": [{ "qualifier": "STA", "value": "2026-06-02T08:30+01:00" }] }
          }
        ]
      }
    ]
  },
  "statusCode": 200
}
```

| Field | Description |
|-------|-------------|
| `data.data` | The flights found |
| `flightPoints` | The airports of the flight, in order |
| `STD` | The planned time of departure |
| `STA` | The planned time of arrival |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: An Old Configuration

| Field | Value |
|-------|-------|
| Operation | `Get Flight Status` |
| Carrier Code | `AT` |
| Flight Number | `205` |
| Scheduled Departure Date | `2026-06-01` |

The next step read the time of departure like this, in a **Function** node:

```javascript
const flight = input.data.data[0];

return flight.flightPoints[0].departure.timings[0].value;
```

---

### Example: The Same Work with HTTP Request

1. Create an account in the flight service that you chose, and get its API key.
2. In its documentation, find the address that returns one flight.
3. Type this address in **URL** of an **HTTP Request** node, with the flight number and the key where the documentation asks for them.
4. Start the workflow. The answer of the service is in `body`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Structure of an old Amadeus workflow
```

This example shows how the node was used. It cannot give a result, because the service is closed.

### Common Patterns

- **Before:** Manual Trigger → Amadeus Flight Status → Function → Log
- **Now:** Manual Trigger → HTTP Request → Function → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Amadeus API error: fetch failed` | The service is closed. Your token is not the cause | Replace the node, as explained in **Configuration** |
| `carrierCode is required`, `flightNumber is required`, `scheduledDepartureDate is required` | A field of the old node is empty | Replace the node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Call another flight service
- [OpenSky Network](/docs/open-sky) - See the planes that are flying in an area
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
