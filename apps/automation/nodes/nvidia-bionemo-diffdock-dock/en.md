---
node_id: "nvidia-bionemo-diffdock-dock"
title: "BioNeMo: DiffDock Dock"
description: "Predict how a small molecule binds to a protein with NVIDIA DiffDock, and get the docking poses with a confidence score for each."
category: "Healthcare & Life Sciences"
subcategory: "BioNeMo"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - nvidia
  - bionemo
  - diffdock
  - docking
  - drug-discovery
related_nodes:
  - nvidia-bionemo-smiles-to-sdf
  - nvidia-bionemo-boltz2-predict
  - nvidia-bionemo-openfold3-predict
  - http-request
  - function
---

<!-- SECTION: header -->
# BioNeMo: DiffDock Dock

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Predict where and how a small molecule (the ligand) fits on a protein with [DiffDock](https://build.nvidia.com/mit/diffdock), a model of MIT hosted by NVIDIA BioNeMo.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the 3D structure of a protein as a PDB text, and a molecule as SDF, MOL2 or SMILES text. DiffDock generates several positions of the molecule on the protein, called poses, and gives each pose a confidence score.

DiffDock predicts the position of the molecule. It does not predict how strongly the molecule binds (the binding affinity).

### Key Features

- **Three ligand formats:** SDF, MOL2, or a SMILES text such as `CCO`
- **Several poses:** From 1 to 100 poses per run, each with its confidence
- **Long jobs:** The node waits for the result and checks the job until it is done

### Use Cases

- Check where a drug candidate can bind on a target protein
- Compare several molecules on the same protein, and keep the ones with the best confidence
- Prepare poses before a more precise study

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **BioNeMo: DiffDock Dock** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **DiffDock Dock** node. Fill in **API Key**. Paste the text of a PDB file in **Protein**, type `CC(=O)OC1=CC=CC=C1C(=O)O` in **Ligand**, and choose `txt` in **Ligand File Type**.
3. Save, start the workflow, then click the **Manual Trigger**. After some seconds, the **Log** node shows the poses.

### Get Your API Key

1. Sign in to [build.nvidia.com](https://build.nvidia.com) with an NVIDIA account.
2. Open the [DiffDock](https://build.nvidia.com/mit/diffdock) page, and click **Get API Key**.
3. Copy the key, which starts with `nvapi-`, and save it in the Fusion **Secrets**.

### Get a Protein File

A PDB file describes the atoms of a protein. Download one from the [RCSB Protein Data Bank](https://www.rcsb.org): open a structure, then **Download Files** → **PDB Format**. Open the file in a text editor and paste all its text in **Protein**. The text must have lines that start with `ATOM` or `HETATM`.

Remove the molecules that are already in the pocket (lines `HETATM` of the old ligand) when you want DiffDock to place yours there.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Base URL | `baseUrl` | `string` | ✅ Yes | `https://health.api.nvidia.com/v1` | The address of NVIDIA BioNeMo. Keep the default |
| API Key | `apiKey` | `string` | ✅ Yes | — | Your NVIDIA key, `nvapi-…` |
| Poll Seconds | `pollSeconds` | `number` | ❌ No | `1` | How often the node checks a long job, in seconds. Above `10`, `10` is used |
| Timeout | `timeout` | `number` | ❌ No | `600` | How long to wait for the result, in seconds, from 30 to 3600 |
| Protein | `protein` | `string` | ✅ Yes | — | The text of the PDB file. Not a link to the file |
| Ligand | `ligand` | `string` | ✅ Yes | — | The text of the molecule, in the format of **Ligand File Type**. Not a link |
| Ligand File Type | `ligand_file_type` | `string` | ✅ Yes | `sdf` | `sdf`, `mol2`, or `txt` for a SMILES text |
| Number of Poses | `num_poses` | `number` | ✅ Yes | `10` | The number of poses to generate, from 1 to 100 |
| Time Divisions | `time_divisions` | `number` | ✅ Yes | `20` | The steps of the diffusion schedule, from 3 to 20 |
| Steps | `steps` | `number` | ✅ Yes | `18` | The steps actually run, from 1 to 18. Fewer steps are faster and less precise |
| Save Trajectory | `save_trajectory` | `boolean` | ✅ Yes | `false` | Also return the path of each pose during the diffusion. The result is much bigger |
| Skip Conformer Generation | `skip_gen_conformer` | `boolean` | ❌ No | `false` | Use the 3D shape of the ligand as it is, without generating a new one |
| Inputs Are Uploaded Assets | `is_staged` | `boolean` | ✅ Yes | `false` | Keep it off: paste the protein and the ligand as text |

Keep **Time Divisions** and **Steps** at their default for the best results.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. **Protein** and **Ligand** can read the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The poses predicted by DiffDock |
| `error` | `Error` | A field is wrong, the key is refused, or the job did not finish in time |

### Output Structure

```json
{
  "status": "success",
  "details": "...",
  "protein": "ATOM      1  N   ...",
  "ligand": "CC(=O)OC1=CC=CC=C1C(=O)O",
  "ligand_positions": [
    "\n     RDKit          3D\n\n 13 13  0  0  0  0  0  0  0  0999 V2000\n ..."
  ],
  "position_confidence": [0.57, -0.98, -1.62]
}
```

| Field | Description |
|-------|-------------|
| `status` | `success` or `fail` |
| `details` | More information on the success or the failure |
| `ligand_positions` | The poses, one SDF text per pose |
| `position_confidence` | The confidence of each pose, in the same order as `ligand_positions` |
| `trajectory` | Only with **Save Trajectory**: the path of each pose, as PDB text |

### Read the Confidence

A higher score means a more reliable pose. The authors of DiffDock give this guide for the best pose:

| Confidence | Meaning |
|------------|---------|
| Above `0` | High confidence |
| From `-1.5` to `0` | Moderate confidence |
| Below `-1.5` | Low confidence |

These limits are lower for big molecules, big proteins, or proteins whose structure was measured without a ligand.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Dock a SMILES on a Protein

| Field | Value |
|-------|-------|
| API Key | Your key, from the **Secrets** |
| Protein | The text of your PDB file |
| Ligand | `CC(=O)OC1=CC=CC=C1C(=O)O` |
| Ligand File Type | `txt` |
| Number of Poses | `5` |

---

### Example: Dock an SDF File

| Field | Value |
|-------|-------|
| Protein | The text of your PDB file |
| Ligand | The text of the SDF file, from the first line to `$$$$` |
| Ligand File Type | `sdf` |
| Skip Conformer Generation | On, to keep the 3D shape of your file |

---

### Example: Keep the Best Pose

A **Function** node after DiffDock:

```javascript
const scores = input.position_confidence || [];
const best = scores.indexOf(Math.max(...scores));
return {
  bestConfidence: scores[best],
  bestPoseSdf: input.ligand_positions[best],
};
```

Save `bestPoseSdf` as a `.sdf` file to open it with the protein in a viewer such as PyMOL.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Dock aspirin to a protein with DiffDock
```

Type your NVIDIA key and paste the text of a PDB file in **Protein**, then start the workflow and click the **Manual Trigger**. DiffDock places aspirin on the protein 5 times. The **Function** node keeps the number of poses, the best confidence and the best pose, and the **Log** node shows them.

### Common Patterns

- **Molecule from a name:** SMILES to SDF → DiffDock Dock → Function
- **Structure, then docking:** OpenFold3 or Boltz-2 (structure of the protein) → DiffDock Dock
- **Compare molecules:** Loop over SMILES → DiffDock Dock → Function (best confidence) → Google Sheets Values

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### All the confidences are very low

**Cause:** The molecule does not fit well, the protein is big, or the pocket is already taken by another molecule of the PDB file.

**Solution:** Remove the other molecules (`HETATM` lines) from the PDB text, or use only the chain of the protein that has the pocket.

#### The result is very big

**Cause:** **Save Trajectory** is on, or **Number of Poses** is high.

**Solution:** Turn off **Save Trajectory**, and ask for fewer poses.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `NVIDIA API key is required` | **API Key** is empty | Fill it in |
| `Authorization failed`, `Authentication failed` | The key is wrong or expired | Create a new key on build.nvidia.com |
| `protein must contain raw file content, not a file URL.` | **Protein** has a link | Paste the text of the file |
| `protein must be raw PDB content containing at least one ATOM or HETATM record.` | **Protein** is not a PDB text | Paste the whole PDB file |
| `ligand_file_type=sdf requires raw SDF content` | **Ligand** is not SDF text | Choose the right **Ligand File Type**, or paste the SDF text |
| `ligand_file_type=mol2 requires raw MOL2 content` | **Ligand** is not MOL2 text | Choose the right **Ligand File Type**, or paste the MOL2 text |
| `is_staged is not supported by this node` | **Inputs Are Uploaded Assets** is on | Turn it off |
| `Invalid request parameters (422)` | NVIDIA refused a value | Check the protein, the ligand and the numbers |
| `Rate limit exceeded` | Too many requests | Wait a few minutes |
| `Polling timeout after` | The job did not finish within **Timeout** | Raise **Timeout**, or ask for fewer poses |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [BioNeMo: SMILES to SDF](/docs/nvidia-bionemo-smiles-to-sdf) - Make a 3D molecule from a SMILES
- [BioNeMo: Boltz-2 Predict](/docs/nvidia-bionemo-boltz2-predict) - Predict the structure of a protein
- [BioNeMo: OpenFold3 Predict](/docs/nvidia-bionemo-openfold3-predict) - Predict the structure of a protein
- [Function](/docs/function) - Keep the best pose

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
