# Antibody–Antigen Docking Using ClusPro and PyMOL

## Overview

This repository documents a workshop-inspired practical implementation of antibody–antigen docking using **ClusPro** and structural visualisation and analysis using **PyMOL**.

The practical work was carried out using the experimentally determined antibody–antigen complex **PDB: 1VFB**, containing the D1.3 monoclonal antibody Fv fragment and hen egg-white lysozyme (HEWL).

The purpose was to independently apply selected immunoinformatics and structural bioinformatics techniques introduced during a hands-on workshop, with particular emphasis on protein structure preparation, antibody-mode docking, interface inspection and structural comparison.

This repository is a **practical learning and skills-demonstration record**, not a claim of novel research or a complete vaccine-design pipeline.

## Workshop Background

**Workshop:** Vaccine Designing by Using Immunoinformatics  
**Organiser:** Amplikon Biosystems, Hyderabad  
**Certificate:** Certificate of Participation in Hands-On Workshop  
**Tools introduced:** ClusPro and VectorBuilder

The workshop introduced tools used in immunoinformatics and vaccine-design workflows. Following the workshop, ClusPro was independently explored and applied for the docking exercise documented here.

VectorBuilder was introduced during the workshop but was not used in this implementation.

The participation certificate is available in the [`Certificates/`](Certificates/) folder.

## Objective

The practical objectives were to:

1. Understand the structural components of an antibody–antigen complex.
2. Identify and extract the antibody and antigen chains from a PDB structure.
3. Prepare protein structures for ClusPro docking.
4. Perform antibody-mode docking using ClusPro.
5. Inspect the representative docking model from Cluster 0.
6. Identify native and predicted interface residues using PyMOL.
7. Compare the native and predicted interfaces.
8. Align the predicted complex with the native structure and assess antibody positioning.

## Biological Structure Used

| Parameter | Details |
|---|---|
| PDB ID | `1VFB` |
| Antibody | D1.3 monoclonal antibody Fv fragment |
| Antigen | Hen egg-white lysozyme (HEWL) |
| Chain A | Antibody light chain |
| Chain B | Antibody heavy chain |
| Chain C | HEWL antigen |
| Structure source | RCSB Protein Data Bank |

**Structure reference:** [RCSB PDB — 1VFB](https://www.rcsb.org/structure/1VFB)

The receptor and ligand were extracted from the same experimentally determined bound complex. Therefore, this exercise represents a redocking and structural-comparison workflow rather than independent prediction using unbound structures.

## Software and Tools

| Tool | Purpose |
|---|---|
| ClusPro | Antibody–antigen protein docking |
| PyMOL 2.5.0 | Structure preparation, visualisation, interface selection and alignment |
| RCSB PDB | Retrieval of the reference protein structure |

## Workflow

### 1. Structure Retrieval and Inspection

The native antibody–antigen complex was obtained from RCSB PDB using accession `1VFB`.

The three protein chains were inspected in PyMOL:

- Chain A — antibody light chain.
- Chain B — antibody heavy chain.
- Chain C — HEWL antigen.

### 2. Structure Preparation

The antibody chains (A and B) were selected as the receptor, while chain C was selected as the ligand.

PyMOL selections:

```pymol
select clean_antibody, 1VFB and polymer.protein and (chain A or chain B)
select clean_antigen, 1VFB and polymer.protein and chain C
```

The extracted structures were saved and prepared as separate PDB files for docking.

### 3. ClusPro Docking

The prepared antibody and antigen structures were submitted to ClusPro using **Antibody Mode**.

- Completed docking job: `1490885`
- Receptor: D1.3 antibody (chains A and B)
- Ligand: HEWL antigen (chain C)
- Total clusters: 30

Cluster 0 was selected for further inspection.

### 4. Structural Visualisation

The representative Cluster 0 model was loaded into PyMOL.

The antibody and antigen components were inspected separately and as a combined complex. The predicted interface was visualised using a 5 Å distance-based residue selection.

### 5. Interface Comparison

Native and predicted interface residues were identified using the same 5 Å cutoff.

The residue sets were compared to identify shared antibody and antigen interface residues.

### 6. Structural Alignment

The predicted complex was aligned with the native 1VFB complex using antigen Cα atoms as the reference.

The antibody chains were then compared by positional RMSD after antigen alignment to assess differences in antibody placement.

## Figures

The structural visualisations generated during the practical work are available in [`Figures/`](Figures/).

| Figure | Description |
|---|---|
| `1VFB_native_complex.png` | Native antibody–antigen complex |
| `1VFB_native_interface.png` | Native complex interface |
| `cluster0_docking_complex.png` | Predicted Cluster 0 docking complex |
| `cluster0_docking_interface.png` | Predicted Cluster 0 interface |
| `cluster0_native_overlay.png` | Native and predicted complex overlay, if included |

## Key Observations

### ClusPro Cluster 0

| Parameter | Result |
|---|---:|
| Cluster population | 157 |
| Centre weighted score | -340.2 |
| Lowest-energy score | -371.9 |

Cluster 0 was selected because it had the highest population among the reported clusters.

These are computational docking scores and should not be interpreted as experimentally measured binding affinity or binding free energy.

### Interface Comparison

| Component | Native interface | Predicted interface | Shared residues |
|---|---:|---:|---:|
| Antibody | 20 | 25 | 17 |
| Antigen | 23 | 22 | 6 |

The predicted and native interfaces showed overlap in 17 antibody residues and 6 antigen residues under the selected 5 Å criterion.

### Structural Alignment

| Comparison | Result |
|---|---:|
| Antigen alignment RMSD | 0.774 Å |
| Antigen Cα atoms used | 129 |
| Antibody light-chain positional RMSD | 52.770 Å |
| Antibody heavy-chain positional RMSD | 47.227 Å |

After antigen alignment, the antibody chains showed substantial positional deviations from their native positions. This indicates that the selected predicted docking orientation did not closely reproduce the native antibody placement.

The antibody RMSD values are positional comparisons after antigen alignment, not independently fitted antibody structural RMSDs.

Detailed observations are available in [`Results/cluster0_observations.md`](Results/cluster0_observations.md).

## Limitations

- The receptor and ligand were extracted from the same bound structure, PDB `1VFB`.
- The docking exercise is therefore a redocking implementation rather than independent docking from unbound structures.
- A high cluster population does not experimentally validate a predicted binding pose.
- ClusPro scoring values are computational scores, not direct binding-affinity measurements.
- Interface comparisons depend on the chosen 5 Å distance cutoff.
- Structural alignment and RMSD values depend on the selected reference atoms and alignment procedure.
- No experimental binding validation was performed.

## Skills Demonstrated

- Protein structure retrieval and inspection.
- Antibody and antigen chain identification.
- Protein structure extraction and preparation.
- Antibody-mode protein–protein docking using ClusPro.
- Molecular visualisation using PyMOL.
- Protein–protein interface identification.
- Interface residue comparison.
- Structural alignment and RMSD interpretation.
- Scientific documentation and reproducible workflow organisation.

## Repository Structure

```text
antibody-antigen-docking-cluspro/
│
├── README.md
│
├── Certificates/
│   ├── README.md
│   └── workshop_certificate.pdf
│
├── Data/
│   ├── Original/
│   │   ├── README.md
│   │   └── 1VFB.pdb
│   │
│   └── Prepared/
│       ├── README.md
│       ├── D13_antibody.pdb
│       ├── HEWL_antigen.pdb
│       ├── D13_antibody_ClusPro_clean.pdb
│       └── HEWL_antigen_ClusPro_clean.pdb
│
├── Figures/
│   ├── README.md
│   ├── 1VFB_native_complex.png
│   ├── 1VFB_native_interface.png
│   ├── cluster0_docking_complex.png
│   ├── cluster0_docking_interface.png
│   └── cluster0_native_overlay.png
|
│── Methods/
│   ├── structure_preparation.md
│   └── cluspro_docking_protocol.md
│
└── Results/
    ├── README.md
    ├── cluster0_observations.md
    └── Docking_Model/
        ├── README.md
        └── model.000.00.pdb
```


## Learning Outcome

This practical implementation provided an opportunity to independently apply concepts introduced during an immunoinformatics workshop and gain experience with antibody–antigen docking, protein structure preparation, molecular visualisation, interface analysis and structural comparison.

The work helped develop familiarity with a computational docking workflow and the interpretation of its outputs, including the importance of distinguishing docking scores, interface overlap and structural alignment from experimental evidence of binding.

## References

1. RCSB Protein Data Bank. [PDB entry 1VFB](https://www.rcsb.org/structure/1VFB).
2. ClusPro Protein–Protein Docking Server. [Official website and help documentation](https://cluspro.org/help.php).
3. Kozakov D. et al. The ClusPro web server for protein–protein docking. *Nature Protocols*. 2017. [Publication](https://pmc.ncbi.nlm.nih.gov/articles/PMC5540229/).
