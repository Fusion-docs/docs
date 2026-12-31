---
node_id: "middle-network"
title: "middle.network"
description: "Check the DNS, email setup (SPF, DKIM, DMARC), certificates, websites and network of any domain or IP address with middle.network."
category: "Security & Networking"
subcategory: "Network Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - middle.network
  - dns
  - email
  - spf
  - dmarc
  - tls
  - network
related_nodes:
  - manual-trigger
  - log
  - dns-lookup
  - whois
  - ssl-checker
---

<!-- SECTION: header -->
# middle.network

> **Category:** Security & Networking | **Subcategory:** Network Tools | **Type:** Action Node

Run more than 80 checks on any domain, website or IP address with [middle.network](https://middle.network): DNS records and propagation, email setup (SPF, DKIM, DMARC, MX, blacklists), certificates and TLS, website speed and headers, ping and traceroute from many countries, WHOIS and more. Each check returns a status, a plain-English summary and the details as JSON. The node needs a free middle.network API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each check is called a **tool**. You pick a tool, give it a domain, a URL, a host or a text, and the node returns the result of the check on the `success` output. Every result has the same shape: `status` (`pass`, `warn`, `fail` or `info`), `summary.plain` (one sentence for anyone), `summary.tech` (the technical detail), `findings` (each point found, with a fix when there is one) and `data` (all the details).

### Key Features

- **80 tools in one node:** DNS, email, certificates, websites, network, ownership and converters
- **Full reports:** `domain-report`, `email-score` and the health check run many tools at once
- **From many countries:** HTTP, ping, traceroute and DNS propagation run from probes around the world
- **Clear results:** A status and a sentence for each check, and a fix for each problem found
- **Free plan:** 1,000 units a day with no card. Each run uses 1 to 10 units, more with many locations
- **Waits for you:** When too many checks run at once, the node waits and tries again

### Use Cases

- Check every day that the SPF, DKIM and DMARC records of your domains are still right
- Check that a new DNS record is seen everywhere after a change
- Warn your team before a certificate expires
- Check that your website is up and fast from several countries
- Check if a sign-up email uses a disposable address
- Look up who owns a domain or an IP address

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Sign in at [middle.network/account/api-keys](https://middle.network/account/api-keys/) and create an API key. It is free and needs no card. The key starts with `mn_live_`.
2. Save the key as a Fusion secret.
3. Drag a **Manual Trigger**, a **middle.network** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
4. In **middle.network**, choose the secret in **API Key** with **Expression**. Keep **Operation** on `runTool`.
5. Set **Tool** to `spf` and **Domain** to `github.com`.
6. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the SPF check, with `status` and `summary.plain`.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `runTool` | Runs one tool | Tool, then the fields of this tool, Extra Input |
| `healthCheck` | Runs the checks of every section on one domain, and gives a score | Domain, Sections, Regions |
| `listTools` | Lists every tool, by group | — |
| `listProbes` | Lists the probe locations, for **Regions** | Features |
| `getKey` | Checks your key, and shows its limits and today's use | — |
| `getUsage` | Your use, by day and by tool | Days |
| `makeApiCall` | Calls any endpoint of the middle.network API | Path, Method, Headers, Query String, Body |

`listTools`, `listProbes`, `getKey` and `getUsage` use no units.

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your middle.network API key. Use a Fusion secret |
| Operation | `operation` | `string` | ✅ Yes | `runTool` | One of the [operations](#operations) |
| Tool | `tool` | `string` | With `runTool` | `domain-report` | The check to run. See [Tools](#tools) |
| Domain | `domain` | `string` | When the tool needs it | — | A domain name, such as `example.com` |
| URL | `url` | `string` | When the tool needs it | — | A web address, such as `https://example.com` |
| Target | `target` | `string` | When the tool needs it | — | A host name or an IP address. For `disposable-email`, an email address or a domain. For `asn`, a number such as `AS13335` |
| IP Address | `ip` | `string` | When the tool needs it | — | An IPv4 or IPv6 address, such as `8.8.8.8` |
| Text | `text` | `string` | When the tool needs it | — | What the tool reads: email headers, a certificate, a user agent, a value to convert, a list of IPs or URLs (one per line) |
| Record Type | `recordType` | `string` | — | `A` | The DNS record type: `A`, `AAAA`, `CNAME`, `MX`, `NS`, `TXT`, `CAA`, `SOA`, `SRV`, `DS`, `DNSKEY`, `HTTPS` or `PTR` |
| Resolver | `resolver` | `string` | — | `authoritative` | The DNS server to ask, such as `google` or `cloudflare`. `authoritative`: the domain's own name servers |
| DKIM Selector | `selector` | `string` | — | — | The DKIM selector, such as `google` or `selector1`. Empty: common selectors are tried |
| Port | `port` | `number` | — | `443` | For `tls`, `tcp-ping`, `tcp-traceroute`, `pqc-readiness`: 1 to 65535. For `smtp`: 25, 465, 587 or 2525 |
| Count | `count` | `number` | — | `4` | Pings to send: 1 to 20 for `ping`, 1 to 10 for `tcp-ping` |
| IP Version | `ipVersion` | `string` | — | `auto` | `auto`, `ipv4` or `ipv6` |
| Regions | `regions` | `string` | — | — | Probe locations, comma-separated: IDs such as `de-frankfurt`, city names or country codes. `listProbes` gives them. Empty: about 14 locations |
| Sections | `sections` | `string` | — | — | With `healthCheck`, comma-separated: `all`, `dns`, `email`, `web`, `tls`, `network`, `ownership`. Empty: all |
| Extra Input | `extraInput` | `object` | — | — | Other inputs of the tool, as a JSON object, such as `{"types": ["MX", "TXT"]}`. They are added to the fields above |
| Days | `days` | `number` | — | `30` | With `getUsage`: days of history, 1 to 31 |
| Features | `features` | `string` | — | — | With `listProbes`: only locations with all these features, such as `ipv6` |
| Path | `path` | `string` | With `makeApiCall` | — | Path such as `/v1/key`. The key is added for you |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, JSON, such as `{"input": {"domain": "example.com"}}`. Not sent with `GET` |

The form only shows the fields of the selected tool. A field in bold in the [Tools](#tools) table is required for that tool.

### Units and Limits

The free plan gives 1,000 units a day (reset at 00:00 UTC) and 10,000 a month. The **Units** column below is the price of one run. Tools with **Regions** run from each location, so they use more: with **Regions** empty, one `http` run used 42 units. Set one or two locations in **Regions** to use less. `getKey` shows `usage.remainingToday`.

The free plan runs 4 checks at the same time. When more run, for example in a loop, the node waits and tries again, for up to 2 minutes.

### Tools

Fields in **bold** are required. Inputs after "Extra Input" go in the **Extra Input** field, as JSON.

**Start here: full reports**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `domain-report` | Domain report | **Domain**, Regions; Extra Input: `parts` | 3 |
| `email-score` | Domain email score | **Domain**, DKIM Selector | 4 |

**DNS records**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `dns-lookup` | DNS lookup (all records) | **Domain**, Resolver; Extra Input: `types`, `compare`, `dnssec` | 2 |
| `dns-record` | Single record lookup | **Domain**, Record Type, Resolver; Extra Input: `dnssec` | 2 |
| `reverse-dns` | Reverse DNS (PTR) | **IP Address** | 2 |
| `subdomains` | Subdomain finder | **Domain** | 4 |
| `zone-precheck` | Zone pre-check (new nameservers) | Domain, Text; Extra Input: `ns`, `zoneRole`, `file`, `filename` | 2 |
| `zone-format` | Zone file formatter | Text, Domain; Extra Input: `file`, `filename` | 1 |

**DNS health and propagation**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `dns-propagation` | DNS propagation | **Domain**, Record Type, Regions; Extra Input: `resolvers` | 3 |
| `dns-auth-vs-cache` | Authoritative vs cached | **Domain**, Record Type, Regions; Extra Input: `resolvers` | 3 |
| `dns-health` | DNS health report | **Domain** | 2 |
| `dnssec` | DNSSEC validation | **Domain** | 2 |
| `dns-blocklists` | DNS blocklist check | **Domain**; Extra Input: `category` | 2 |
| `dns-speed` | DNS resolver speed test | **Domain**, Regions; Extra Input: `resolvers` | 3 |
| `dns-leak` | DNS leak test | —Extra Input: `token`, `sent` | 2 |

**Email authentication (SPF, DKIM, DMARC…)**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `spf` | SPF record checker | **Domain** | 2 |
| `dkim` | DKIM checker | **Domain**, DKIM Selector | 2 |
| `dmarc` | DMARC check | **Domain** | 2 |
| `bimi` | BIMI check | **Domain** | 2 |
| `mta-sts` | MTA-STS check | **Domain** | 2 |
| `tls-rpt` | TLS-RPT check | **Domain** | 2 |
| `dane` | DANE / TLSA | **Domain** | 2 |
| `email-generators` | SPF / DMARC / DKIM / BIMI generators | Domain, DKIM Selector, Text; Extra Input: `senders`, `spfPolicy`, `policy`, `subdomainPolicy`, `pct`, `rua`, `ruf`, `adkim`, `aspf`, `fo`, `keyType`, `publicKey`, `logoUrl`, `vmcUrl`, `mxHosts`, `stsMode`, `stsMaxAge` | 1 |

**Email delivery and reputation**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `mx` | MX lookup | **Domain** | 2 |
| `smtp` | SMTP test | **Domain**, Port | 2 |
| `blacklist` | Blacklist check | **Target** | 4 |
| `disposable-email` | Disposable email checker | **Target**; Extra Input: `checkMx` | 2 |
| `bulk-sender` | Bulk sender compliance | **Domain**, DKIM Selector | 4 |
| `email-headers` | Email header analyser | **Text** | 1 |
| `dmarc-reports` | DMARC report analyser | Text; Extra Input: `file`, `filename` | 1 |
| `tls-rpt-reports` | TLS-RPT report analyser | Text; Extra Input: `file`, `filename` | 1 |

**Website and HTTP**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `http` | HTTP check | **URL**, IP Version, Regions; Extra Input: `method`, `ua` | 3 |
| `is-it-down` | Is it down? | **URL**, Regions | 3 |
| `geoblock` | Geoblock checker | **URL**, IP Version, Regions; Extra Input: `ua`, `method`, `followRedirects`, `acceptLanguage` | 3 |
| `redirects` | Redirect tracer | **URL** | 2 |
| `bulk-redirects` | Bulk redirect checker | **Text**; Extra Input: `canonicalVariants` | 8 |
| `security-headers` | Security headers | **URL** | 2 |
| `hostile-check` | Malicious website checker | **URL** | 2 |
| `web-speed` | Website speed | **URL**, IP Version, Regions; Extra Input: `ua`, `includeAssets` | 3 |
| `protocols` | HTTP/2, HTTP/3, IPv6 support | **Domain** | 2 |
| `tech-detect` | What’s that site running? | **URL** | 2 |
| `crawler-files` | robots.txt, sitemap, llms.txt | **Domain** | 2 |
| `robots-builder` | robots.txt builder and tester | **Text**, Domain; Extra Input: `testUrls`, `bots` | 1 |
| `security-txt` | security.txt decoder and builder | Text, Domain; Extra Input: `comment`, `contacts`, `expires`, `expiresDays`, `encryption`, `acknowledgments`, `preferredLanguages`, `canonical`, `policy`, `hiring`, `csaf` | 1 |
| `sitemap` | Sitemap inspector | **URL** | 4 |
| `meta-links` | Meta tag / link checker | **URL** | 2 |
| `favicon` | Favicon in Search checker | **URL** | 2 |
| `web-bot-auth` | Web Bot Auth checker | **URL** | 2 |
| `bot-operator` | Verified bot operator check | **Domain** | 2 |
| `user-agent` | User-Agent lookup | **Text** | 1 |

**Certificates and TLS**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `tls` | SSL/TLS checker | **Domain**, Port | 2 |
| `pqc-readiness` | Post-Quantum Cryptography (PQC) readiness | **Domain**, Port, Regions; Extra Input: `includeMail` | 2 |
| `ct-logs` | Certificate transparency | **Domain** | 2 |
| `cert-decoder` | Certificate / CSR decoder | **Text** | 1 |
| `ja4` | JA4 fingerprint decoder | **Text** | 1 |

**Network and routing**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `ping` | Ping test (ICMP) | **Target**, Count, IP Version, Regions | 6 |
| `tcp-ping` | TCP ping | **Target**, Port, Count, IP Version, Regions | 3 |
| `traceroute` | Traceroute | **Target**, IP Version, Regions; Extra Input: `mode` | 6 |
| `tcp-traceroute` | TCP traceroute | **Target**, Port, IP Version, Regions | 6 |
| `mtr` | MTR | **Target**, IP Version, Regions | 6 |
| `port-check` | Port check | **Target**, IP Version, Regions; Extra Input: `ports` | 3 |
| `port-scan` | Port scanner | **Target**, IP Version | 10 |
| `mtu` | MTU / PMTU discovery | **Target**, IP Version, Regions | 6 |
| `asn` | BGP / ASN lookup | **Target** | 4 |
| `browser-net` | Browser network tests | —Extra Input: `rtt` | 1 |

**Domain and IP ownership**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `whois` | WHOIS / RDAP (domain) | **Domain** | 2 |
| `whois-ip` | WHOIS IP lookup | **IP Address** | 2 |
| `bulk-ip` | Bulk IP lookup | **Text** | 8 |
| `domain-age` | Domain expiry checker | **Domain** | 2 |
| `domain-available` | Domain availability | **Domain** | 2 |
| `geoip` | IP geolocation | **IP Address** | 2 |
| `reverse-ip` | Reverse IP | **IP Address** | 2 |
| `my-ip` | What is my IP / ISP | — | 1 |

**Converters and calculators**

| Tool | What it does | Fields | Units |
|------|--------------|--------|-------|
| `subnet` | Subnet / CIDR calculator | **Text** | 1 |
| `ip-convert` | IP converters | **Text** | 1 |
| `punycode` | Punycode / IDN converter | **Text** | 1 |
| `mac-vendor` | MAC vendor lookup | **Text** | 1 |
| `mac-ipv6` | MAC to IPv6 converter | **Text**; Extra Input: `prefix` | 1 |
| `encoders` | Base64 / URL / JWT decoders | **Text** | 1 |
| `time-convert` | Timestamp and TTL converter | **Text**; Extra Input: `timezone` | 1 |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result of the check, or the answer of middle.network |
| `error` | `Error` | A missing or wrong field, an input the tool refuses, a refused key, or a limit reached |

### Output Structure

**`runTool`** with `spf` (shortened)

```json
{
  "tool": "spf",
  "target": "github.com",
  "status": "warn",
  "summary": {
    "tech": "v=spf1 ip4:192.30.252.0/22 … include:sendgrid.net ~all (10/10 lookups)",
    "plain": "16 sender rule(s) are allowed to send email as github.com; everyone else is marked suspicious."
  },
  "findings": [
    {
      "level": "info",
      "tech": "`~all` (softfail)",
      "plain": "Unknown senders are marked suspicious but not rejected. That’s common and fine with DMARC.",
      "fix": "Move to `-all` once you’re sure every sender is listed."
    }
  ],
  "data": {
    "record": "v=spf1 ip4:192.30.252.0/22 … ~all",
    "lookups": 10
  },
  "ms": 35,
  "at": "2026-12-31T19:13:11.943Z",
  "share": { "id": "SE2Txu3JDtbK", "at": "2026-12-31T19:13:11.943Z" }
}
```

| Field | Description |
|-------|-------------|
| `status` | `pass` (all good), `warn` (worth a look), `fail` (a problem) or `info` (facts, no verdict) |
| `summary.plain` | One sentence anyone can read, good for a message or an email |
| `summary.tech` | The technical detail |
| `findings` | Each point found: `level`, `plain`, `tech`, and `fix` when there is one |
| `data` | All the details. Its fields depend on the tool |
| `share.id` | The result also has a public page on middle.network |

**`healthCheck`** (shortened)

```json
{
  "tool": "health-check",
  "domain": "github.com",
  "status": "warn",
  "score": 83,
  "sections": {
    "dns": {
      "name": "DNS",
      "status": "pass",
      "results": [
        { "tool": "dns-blocklists", "status": "pass", "summary": { "plain": "github.com was not found on any of the 101 DNS blocklists we checked." } }
      ]
    }
  },
  "only": ["dns", "email"],
  "ms": 2732
}
```

Each section holds the results of its tools, in the same shape as `runTool`. The full answer can be large: more than 100 KB for a big domain.

**`getKey`** (shortened)

```json
{
  "valid": true,
  "plan": "free",
  "key": { "id": "…", "name": "My key", "prefix": "mn_live_abcd", "createdAt": "2026-12-31T10:02:11.000Z" },
  "limits": { "perMinute": 120, "burst": 60, "daily": 1000, "monthly": 10000, "inFlight": 4 },
  "usage": { "usedToday": 711, "remainingToday": 289, "resetsAt": "2027-01-01T00:00:00.000Z", "usedMonth": 711 }
}
```

**`listTools`** returns `{ "groups": [ … ], "tools": [ … ] }`. Each group has `id`, `name` and the ids of its `tools`. Each tool has `id`, `name`, `group` and `input` (what it needs).

**`listProbes`** returns `{ "probes": [ … ] }`. Each probe has `id` (such as `au-sydney`, for **Regions**), `city`, `country`, `ipv6` and `features`.

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "ratelimit-remaining": "998", "x-mn-cost": "2" },
  "body": { "tool": "mx", "target": "github.com", "status": "info" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Is the Email Setup of a Domain Right?

| Field | Value |
|-------|-------|
| Operation | `runTool` |
| Tool | `email-score` |
| Domain | `example.com` |

`summary.plain` gives a score out of 100, and `findings` lists what to fix.

### Example: Is a New MX Record Seen Everywhere?

| Field | Value |
|-------|-------|
| Operation | `runTool` |
| Tool | `dns-propagation` |
| Domain | `example.com` |
| Record Type | `MX` |

### Example: Is My Website Up from Europe and the US?

| Field | Value |
|-------|-------|
| Operation | `runTool` |
| Tool | `http` |
| URL | `https://example.com` |
| Regions | `de-frankfurt, us-ashburn` |

### Example: Days Left on a Certificate

| Field | Value |
|-------|-------|
| Operation | `runTool` |
| Tool | `tls` |
| Domain | `example.com` |

`summary.plain` says how many days the certificate is still valid.

### Example: Disposable Email at Sign-up

| Field | Value |
|-------|-------|
| Operation | `runTool` |
| Tool | `disposable-email` |
| Target | <the email from the step before, with Expression> |

`status` is `warn` for a disposable address.

### Example: Only Some Records with Extra Input

| Field | Value |
|-------|-------|
| Operation | `runTool` |
| Tool | `dns-lookup` |
| Domain | `example.com` |
| Extra Input | `{"types": ["MX", "TXT"]}` |

### Example: Units Left Today

| Field | Value |
|-------|-------|
| Operation | `getKey` |

`usage.remainingToday` gives the units left until `usage.resetsAt`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check the SPF record of a domain
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **middle.network** | **API Key**: your secret, **Operation** `runTool`, **Tool** `spf`, **Domain** `github.com` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `status` and `summary.plain` of the SPF check.

### Common Patterns

- **Daily email check:** Cron → middle.network (`email-score`) → If-Else on `status` is not `pass` → Slack with `summary.plain`
- **Certificate alert:** Cron → middle.network (`tls`) → If-Else on `status` → Gmail
- **Website monitor:** Cron → middle.network (`is-it-down`, two **Regions**) → If-Else on `status` is `fail` → Telegram
- **Sign-up filter:** Webhook → middle.network (`disposable-email`) → If-Else on `status` is `warn` → stop

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The tool refuses the input

**Cause:** The domain, URL or text is not in the form the tool needs, such as a domain with no ending, or text that is not a certificate.

**Solution:** Read the message: it says what is wrong, and for a typo in a domain it may suggest the right one. Give a full domain such as `example.com`, a full URL such as `https://example.com`, or paste the whole text.

#### The daily limit is reached

**Cause:** All the units of the day are used. Tools with **Regions** use the most.

**Solution:** Wait until 00:00 UTC, set fewer locations in **Regions**, or run checks less often. `getKey` shows the units left.

#### A check takes a long time

**Cause:** Some tools visit many pages or many locations, such as `crawler-files`, `sitemap` or `dns-speed` on a big site. middle.network stops a check after about 4 minutes.

**Solution:** Set fewer **Regions**, or check a smaller site or a single page.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Choose the secret that holds your key |
| `middle.network API Error: 401 That API key isn’t valid, or it was revoked. …` | The key is wrong or was deleted | Create a new key at [middle.network/account/api-keys](https://middle.network/account/api-keys/) |
| `'domain' is required for the spf tool.` | A required field of the tool is empty | Fill the field in bold in the [Tools](#tools) table |
| `'token' in Extra Input is required for the dns-leak tool.` | A required input that has no field of its own is missing | Add it in **Extra Input** |
| `middle.network API Error: 400 “…” isn’t a full domain name …` | The domain has no ending, such as `.com` | See [The tool refuses the input](#the-tool-refuses-the-input) |
| `middle.network API Error: 400 Paste a PEM certificate or CSR …` | **Text** is not a certificate | Paste the whole certificate, with its `-----BEGIN` line |
| `'port' must be a whole number from 1 to 65535.` | **Port** is wrong | Give a port number |
| `'extraInput' must be a JSON object …` | **Extra Input** is not a JSON object | Use `{"name": value}` |
| `middle.network API Error: 403 Private scans require a Pro, Team, or Enterprise plan. …` | `private` was sent with a free key | Remove `private` from **Extra Input** or **Body** |
| `middle.network API Error: 429 …` | The daily or monthly limit is reached, or too many checks ran for more than 2 minutes | See [The daily limit is reached](#the-daily-limit-is-reached) |
| `middle.network network error: The operation was aborted due to timeout` | The check took longer than 5 minutes | See [A check takes a long time](#a-check-takes-a-long-time) |
| `'path' must be a path under https://api.middle.network …` | **Path** of `makeApiCall` points to another site | Type only the path, such as `/v1/key` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DNS Lookup](/docs/dns-lookup) - Look up the DNS records of a domain
- [WHOIS Lookup](/docs/whois) - Who owns a domain
- [SSL Certificate Checker](/docs/ssl-checker) - Check the certificate of a website
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | First version: 80 tools, health check, tools, probes, key, usage and API calls |

<!-- /SECTION: changelog -->
