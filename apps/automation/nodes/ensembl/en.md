---
node_id: "ensembl"
title: "Ensembl Node"
description: "Query the Ensembl REST API for genes, sequences, variants, VEP predictions, homology, ontologies, taxonomy and assembly mapping."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - ensembl
  - genomics
  - bioinformatics
  - genes
  - variants
  - vep
related_nodes:
  - ensembl-compara
  - ensembl-ld
  - ensembl-eqtl
  - ensembl-regulation
  - bio-api
  - http-request
---

<!-- SECTION: overview -->
# Ensembl Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Query **Ensembl** (`https://rest.ensembl.org`), the public genome database of EMBL-EBI. One node covers 67 operations: gene and transcript lookup, DNA and protein sequences, cross references, gene trees and homology, variants and VEP effect predictions, phenotypes, ontologies (GO, EFO…), taxonomy, linkage disequilibrium and coordinate mapping between assemblies.

No API key is needed. The API is free and rate-limited to **15 requests per second**.

### Use Cases

- **Gene lookup:** Turn a gene symbol (`BRCA2`) into its Ensembl ID, location and biotype.
- **Sequences:** Get the genomic, cDNA or protein sequence of a gene or region.
- **Variant annotation:** Predict the effect of a variant (rsID, region + allele or HGVS) with VEP.
- **Comparative genomics:** Find the mouse ortholog of a human gene.
- **Assembly conversion:** Map GRCh37 coordinates to GRCh38.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Main parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | Yes | Operation to run (see the table below). Default `infoPing`. |
| `species` | `string` | Depends | Species name or alias, e.g. `homo_sapiens`, `human`, `mouse`. |
| `id` | `string` | Depends | Ensembl stable ID (`ENSG…`, `ENST…`, `ENSP…`), rsID, GO term or taxon ID, depending on the operation. |
| `symbol` | `string` | Depends | Gene symbol, e.g. `BRCA2`. |
| `name` | `string` | Depends | Name for `xrefByName`, `ontologyByName`, `taxonomyByName`. |
| `region` | `string` | Depends | Region, e.g. `X:1000000..1000100:1` or `7:140424943-140624564`. |
| `contentType` | `string` | No | Sent as the `content-type` query parameter. Keep JSON (leave empty); other formats can't be parsed by the node. |
| `callback` | `string` | No | JSONP callback name. Not useful in workflows. |

Fields for POST operations (`archiveIds`, `lookupIds`, `lookupSymbols`, `sequenceIds`, `regions`, `vepIds`, `variants`, `hgvsNotations`, `variationIds`) take a **JSON array as text**, e.g. `["ENSG00000157764","ENSG00000139618"]`. Ensembl accepts up to 1000 items per call for most of them (200 for VEP).

Every other Ensembl option is available as an optional field and is sent only when set, for example `homologyType` (`type`), `targetSpecies`, `format`, `sequenceType` (`sequence`), `feature`, `typeSequence` (`type`: `genomic`, `cdna`, `cds`, `protein`), `expand5prime` / `expand3prime`, `mask`, `populationName`, `r2`, `dPrime`, `windowSize`, and the VEP flags (`hgvs`, `canonical`, `protein`, `domains`, `numbers`, `refseq`, `merged`, `CSN`, `Conservation`, `Blosum62`, `MaxEntScan`, `GeneSplicer`, `UpDownDistance`, `dbNSFP`, `dbscSNV`…). See the [Ensembl REST documentation](https://rest.ensembl.org/) for what each option does.

### Operations

| Group | Operation | Request | Main parameters |
|-------|-----------|---------|-----------------|
| Archive | `archiveById` | `GET /archive/id/{archiveId}` | `archiveId` |
| Archive | `archiveByIds` | `POST /archive/id` | `archiveIds` (JSON array) |
| Comparative genomics | `genetreeById` | `GET /genetree/id/{id}` | `id` (gene tree ID, e.g. `ENSGT00390000003602`) |
| Comparative genomics | `genetreeByMemberId` ⚠️ | `GET /genetree/member/id/{id}` | `id` — see Troubleshooting |
| Comparative genomics | `genetreeByMemberSymbol` | `GET /genetree/member/symbol/{species}/{symbol}` | `species`, `symbol` |
| Comparative genomics | `alignmentByRegion` | `GET /alignment/region/{species}/{region}` | `species`, `region` |
| Comparative genomics | `homologyById` ⚠️ | `GET /homology/id/{id}` | `id` — see Troubleshooting |
| Comparative genomics | `homologyBySymbol` | `GET /homology/symbol/{species}/{symbol}` | `species`, `symbol` |
| Cross references | `xrefById` | `GET /xrefs/id/{id}` | `id` |
| Cross references | `xrefBySymbol` | `GET /xrefs/symbol/{species}/{symbol}` | `species`, `symbol` |
| Cross references | `xrefByName` | `GET /xrefs/name/{species}/{name}` | `species`, `name` |
| EQTL ⛔ | `eqtlById`, `eqtlByVariantName`, `eqtlTissues` | `GET /eqtl/...` | Removed from the Ensembl REST API |
| Information | `infoPing` (default), `infoRest`, `infoSoftware`, `infoData`, `infoComparas`, `infoSpecies`, `infoComparaMethods` | `GET /info/...` | none (`compara`, `division` optional) |
| Information | `infoAnalysis`, `infoAssembly`, `infoBiotypes`, `infoExternalDbs`, `infoVariation`, `infoVariationPopulations` | `GET /info/.../{species}` | `species` |
| Information | `infoAssemblyRegion` | `GET /info/assembly/{species}/{regionName}` | `species`, `regionName` |
| Information | `infoComparaSpeciesSets` | `GET /info/compara/species_sets/{methodParam}` | `methodParam` (e.g. `EPO`) |
| Linkage disequilibrium | `ldPairwise` | `GET /ld/{species}/pairwise/{id1}/{id2}` | `species`, `id1`, `id2` |
| Linkage disequilibrium | `ldById` ⚠️, `ldByRegion` ⚠️ | `GET /ld/{species}/{id}`, `/ld/{species}/region/{region}` | see Troubleshooting |
| Lookup | `lookupById` | `GET /lookup/id/{id}` | `id` |
| Lookup | `lookupByIds` | `POST /lookup/id` | `lookupIds` (JSON array) |
| Lookup | `lookupBySymbol` | `GET /lookup/symbol/{species}/{symbol}` | `species`, `symbol` |
| Lookup | `lookupBySymbols` | `POST /lookup/symbol/{species}` | `species`, `lookupSymbols` (JSON array) |
| Mapping | `mapCdna`, `mapCds`, `mapTranslation` | `GET /map/{cdna\|cds\|translation}/{id}/{mapRegion}` | `id`, `mapRegion` (e.g. `100..300`) |
| Mapping | `mapAssembly` | `GET /map/{species}/{asmOne}/{mapRegionParam}/{asmTwo}` | `species`, `asmOne`, `mapRegionParam`, `asmTwo` |
| Ontologies | `ontologyById`, `ontologyAncestors`, `ontologyAncestorsChart`, `ontologyDescendants` | `GET /ontology/.../{id}` | `id` (e.g. `GO:0005667`) |
| Ontologies | `ontologyByName` | `GET /ontology/name/{name}` | `name` |
| Taxonomy | `taxonomyById`, `taxonomyClassification` | `GET /taxonomy/.../{id}` | `id` (e.g. `9606`) |
| Taxonomy | `taxonomyByName` | `GET /taxonomy/name/{name}` | `name` (`%` wildcard allowed) |
| Overlap | `overlapById` | `GET /overlap/id/{id}` | `id`, `feature` |
| Overlap | `overlapByRegion` | `GET /overlap/region/{species}/{region}` | `species`, `region`, `feature` |
| Overlap | `overlapByTranslation` | `GET /overlap/translation/{id}` | `id` (protein ID) |
| Phenotype | `phenotypeByAccession` | `GET /phenotype/accession/{species}/{accession}` | `species`, `accession` (e.g. `EFO:0003900`) |
| Phenotype | `phenotypeByTerm` | `GET /phenotype/term/{species}/{term}` | `species`, `term` |
| Regulation ⛔ | `regulatory` | `GET /regulatory/{species}/{id}` | Removed from the Ensembl REST API |
| Sequence | `sequenceById` | `GET /sequence/id/{id}` | `id`, `typeSequence`, `start`, `end` |
| Sequence | `sequenceByIds` | `POST /sequence/id` | `sequenceIds` (JSON array) |
| Sequence | `sequenceByRegion` | `GET /sequence/region/{species}/{region}` | `species`, `region` |
| Sequence | `sequenceByRegionPost` | `POST /sequence/region/{species}` | `species`, `regions` (JSON array) |
| Transcript haplotypes | `transcriptHaplotypes` | `GET /transcript_haplotypes/{species}/{id}` | `species`, `id` (transcript ID) |
| VEP | `vepById` | `GET /vep/{species}/id/{id}` | `species`, `id` (e.g. `rs56116432`) |
| VEP | `vepByIds` | `POST /vep/{species}/id` | `species`, `vepIds` (JSON array) |
| VEP | `vepByRegion` | `GET /vep/{species}/region/{region}/{allele}/` | `species`, `region`, `allele` |
| VEP | `vepByRegionPost` | `POST /vep/{species}/region` | `species`, `variants` (JSON array of VCF-like strings) |
| VEP | `vepByHgvs` | `GET /vep/{species}/hgvs/{hgvsNotation}/` | `species`, `hgvsNotation` |
| VEP | `vepByHgvsPost` | `POST /vep/{species}/hgvs` | `species`, `hgvsNotations` (JSON array) |
| Variation | `variationById` | `GET /variation/{species}/{id}` | `species`, `id` |
| Variation | `variationByIds` | `POST /variation/{species}` | `species`, `variationIds` (JSON array) |

⚠️ = does not work in this all-in-one node. ⛔ = endpoint removed by Ensembl. See Troubleshooting.

> **Use the separate Ensembl nodes for these operations.** Each Ensembl group also exists as its own node (**Ensembl Archive**, **Ensembl Compara**, **Ensembl eQTL**, **Ensembl Information**, **Ensembl Linkage Disequilibrium**, **Ensembl Lookup**, **Ensembl Mapping**, **Ensembl Ontology & Taxonomy**, **Ensembl Overlap**, **Ensembl Phenotype**, **Ensembl Regulation**, **Ensembl Sequence**, **Ensembl Transcript Haplotypes**, **Ensembl Variation**, **Ensembl VEP**, **Ensembl Cross References**). The problems listed here are fixed there:
> - `homologyById` and `genetreeByMemberId` → [Ensembl Compara](/docs/ensembl-compara) (sends the species in the path).
> - `ldById` and `ldByRegion` → [Ensembl Linkage Disequilibrium](/docs/ensembl-ld) (`populationName` sent in the path).
> - eQTL → [Ensembl eQTL](/docs/ensembl-eqtl) (returns a clear `retired` status instead of a 404).
> - Regulation → [Ensembl Regulation](/docs/ensembl-regulation) (uses the Regulatory Build through `/overlap`).

### Input from the previous node

If `id` is empty, the node reads it from the input: a string, or an object with `id`, `ensemblId`, `ensembl_id`, `stableId` or `stable_id`. From an object it also fills `species` (`species` / `organism`, default `homo_sapiens`), `symbol` (`symbol` / `geneSymbol`) and `region` (`region` / `location`).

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
| `success` | `object` / `array` | The JSON returned by Ensembl, unchanged. |
| `error` | `Error` | `Ensembl <operation> failed: Ensembl Resource not found (404): <url>` or `Ensembl API Error: <status> <text> - <body>`. |

#### lookupBySymbol (`homo_sapiens`, `BRCA2`, shortened)

```json
{
  "id": "ENSG00000139618",
  "display_name": "BRCA2",
  "species": "homo_sapiens",
  "object_type": "Gene",
  "biotype": "protein_coding",
  "assembly_name": "GRCh38",
  "seq_region_name": "13",
  "start": 32315086,
  "end": 32400268,
  "strand": 1,
  "version": 19,
  "description": "BRCA2 DNA repair associated [Source:HGNC Symbol;Acc:HGNC:1101]"
}
```

#### sequenceByRegion (`human`, `X:1000000..1000050:1`)

```json
{
  "id": "chromosome:GRCh38:X:1000000:1000050:1",
  "query": "X:1000000..1000050:1",
  "molecule": "dna",
  "seq": "CTGTAGAAACATTAGCCTGGCTAACAAGGTGAAACCCCATCTCTACTAACA"
}
```

#### infoPing

```json
{
  "ping": 1
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Look up a gene in Ensembl
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Ensembl Node Node:** Looks up BRCA2 in human.
3. **Log Node:** Displays the result.

### Example Configurations

#### Look up a gene by symbol

```json
{
  "operation": "lookupBySymbol",
  "species": "homo_sapiens",
  "symbol": "BRCA2"
}
```

#### Predict the effect of a variant (VEP)

```json
{
  "operation": "vepById",
  "species": "human",
  "id": "rs56116432"
}
```

#### Mouse orthologs of a human gene

```json
{
  "operation": "homologyBySymbol",
  "species": "human",
  "symbol": "BRCA2",
  "homologyType": "orthologues",
  "targetSpecies": "mouse",
  "format": "condensed"
}
```

#### Several sequences at once (POST)

```json
{
  "operation": "sequenceByIds",
  "sequenceIds": "[\"ENSG00000157764\",\"ENSG00000139618\"]",
  "typeSequence": "cdna"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. Requests go to the public Ensembl server.
- Ensembl allows **15 requests per second** per IP. Above that it answers `429`. In loops, add a delay or use the POST operations to send many IDs in one call.
- Variant and phenotype data are for research use, not for clinical decisions.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `homologyById` / `genetreeByMemberId` return `404`
- **Cause:** Ensembl now needs the species in the path (`/homology/id/{species}/{id}`, `/genetree/member/id/{species}/{id}`). The node sends `/homology/id/{id}` and `/genetree/member/id/{id}`, which no longer exist.
- **Solution:** Use the **Ensembl Compara** node, which handles these operations correctly. In this node, `homologyBySymbol` and `genetreeByMemberSymbol` still work.

#### `ldById` / `ldByRegion`: `A population name is required for this endpoint`
- **Cause:** Ensembl expects the population in the path (`/ld/{species}/{id}/{population_name}`, `/ld/{species}/region/{region}/{population_name}`). The node sends it as a query parameter, which Ensembl ignores.
- **Solution:** Use the **Ensembl Linkage Disequilibrium** node, which handles these operations correctly. In this node, `ldPairwise` still works.

#### `eqtl*` and `regulatory` return `404`
- **Cause:** These endpoints were removed from the Ensembl REST API.
- **Solution:** Use the **Ensembl eQTL** node (clear `retired` status) and the **Ensembl Regulation** node (regulatory features by region or gene ID). For eQTL data, use the GTEx API or the EBI eQTL Catalogue.

#### `Ensembl Resource not found (404)` on other operations
- **Cause:** A required field is empty (for example `species`), so the URL has an empty segment, or the ID does not exist.
- **Solution:** Fill every field the operation needs (see the Operations table).

#### `Ensembl API Error: 400 ... - {"error":"..."}`
- **Cause:** Invalid value, e.g. an unknown term in `ontologyByName` or a bad region format.
- **Solution:** Read the Ensembl message in the error.

#### `Invalid JSON in request body`
- **Cause:** A POST field is not a valid JSON array.
- **Solution:** Write it as `["id1","id2"]` with double quotes.

#### `429` / `You have exceeded the limit of 15 requests per second`
- **Solution:** Slow down the loop or batch IDs with a POST operation.

#### `Unexpected token` / JSON parse error
- **Cause:** `contentType` set to a non-JSON format (FASTA, text, XML…).
- **Solution:** Leave `contentType` empty.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
