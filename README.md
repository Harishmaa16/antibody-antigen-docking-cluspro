# Antibody–Antigen Docking Using ClusPro and PyMOL

## Overview

This repository documents an independent practical implementation of antibody–antigen protein docking using the ClusPro protein–protein docking server and PyMOL for structural preparation, visualisation and analysis.

The work was undertaken as a continuation of skills introduced during a hands-on workshop on **Vaccine Designing by Using Immunoinformatics**, organised and delivered by Amplikon Biosystems, Hyderabad.

The practical exercise focuses on the antibody–antigen complex represented by PDB structure **1VFB**, containing the D1.3 monoclonal antibody fragment and hen egg-white lysozyme (HEWL).

The experimentally determined complex was used as a structural reference. Its antibody and antigen components were extracted, prepared separately and submitted to ClusPro for a redocking exercise. The resulting docking models were subsequently inspected and compared with the original structure using PyMOL.

This repository demonstrates practical experience in protein structure handling, antibody–antigen docking, docking score interpretation and structural comparison.

## Objectives

- Understand the structural organisation of an antibody–antigen complex.
- Identify and extract antibody and antigen chains from a PDB structure.
- Prepare receptor and ligand structures for protein–protein docking.
- Perform antibody–antigen redocking using ClusPro.
- Examine docking clusters, cluster populations and weighted scores.
- Visualise docking models and protein interfaces using PyMOL.
- Compare the selected predicted complex with the original experimental structure.
- Interpret structural similarities and differences without treating computational scores as experimental evidence.

## Workshop Background

**Workshop:** Vaccine Designing by Using Immunoinformatics

**Organiser:** Amplikon Biosystems, Hyderabad

**Certificate:** Certificate of Participation in Hands-On Workshop

The workshop introduced immunoinformatics-related resources and tools, including ClusPro and VectorBuilder.

Following the workshop, ClusPro was independently explored to perform the practical docking and structural analysis documented in this repository.

VectorBuilder was introduced during the workshop but was not used in this implementation.

The participation certificate is available under [`Certificates/`](Certificates/).

## Software and Resources

| Tool / Resource | Application |
|---|---|
| [RCSB Protein Data Bank](https://www.rcsb.org/) | Retrieval and inspection of the original protein structure |
| [ClusPro](https://cluspro.org/) | Antibody–antigen protein–protein docking |
| [PyMOL](https://pymol.org/) | Structure preparation, molecular visualisation and structural comparison |
| FASTA format | Storage and comparison of protein sequences |

**Visualisation software:** PyMOL 2.5.0

## Structural Dataset

### Selected PDB Structure

**PDB ID:** `1VFB`

**Structure:** D1.3 antibody Fv fragment in complex with hen egg-white lysozyme (HEWL).

The original experimental complex contains three protein chains:

| Chain | Component | Role in docking |
|---|---|---|
| A | Antibody light chain | Receptor |
| B | Antibody heavy chain | Receptor |
| C | Hen egg-white lysozyme | Ligand / antigen |

The antibody chains (A and B) were combined as the receptor, while chain C was used as the antigen ligand.

The original PDB structure is provided under [`Data/Original/`](Data/Original/).

## Methodology

### 1. Original Structure Inspection

The experimentally determined 1VFB complex was retrieved from the RCSB Protein Data Bank and inspected using PyMOL.

The antibody and antigen components were identified based on their chain assignments.

### 2. Structure Preparation

The antibody and antigen were extracted separately from the original complex.

- Antibody receptor: chains A and B.
- HEWL antigen: chain C.
- Protein atoms were selected for preparation.
- Separate receptor and ligand PDB files were generated.
- Cleaned PDB files were prepared for ClusPro submission.

The prepared structures are available under [`Data/Prepared/`](Data/Prepared/).

Detailed procedures are provided in [`Methods/structure_preparation.md`](Methods/structure_preparation.md).

### 3. Antibody–Antigen Redocking

The prepared receptor and ligand structures were submitted to ClusPro using Antibody Mode.

**Docking job details:**

| Parameter | Value |
|---|---|
| Job name | `D13_HEWL_Redocking1` |
| ClusPro job ID | `1490885` |
| Receptor | D1.3 antibody |
| Receptor chains | A and B |
| Ligand | HEWL antigen |
| Ligand chain | C |
| Docking mode | Antibody Mode |

The resulting docking clusters were examined using their populations and weighted scores.

The docking protocol is described in [`Methods/cluspro_docking_protocol.md`](Methods/cluspro_docking_protocol.md).

### 4. Docking Cluster Selection

A total of 30 docking clusters were reported.

Cluster 0 was selected for further structural inspection because it had the highest cluster population.

| Parameter | Cluster 0 |
|---|---:|
| Cluster population | 157 |
| Centre representative weighted score | −340.2 |
| Lowest-energy representative score | −371.9 |

**Important score interpretation:** The centre representative and lowest-energy representative are different model selections. The selected structure `model.000.00.pdb` is the centre representative. The score −371.9 refers to the lowest-energy representative of the cluster, not the individual score of the selected centre model.

The original score report is provided under [`Results/Docking_Scores/`](Results/Docking_Scores/).

### 5. Structural Visualisation and Interface Analysis

The original experimental complex and the selected docking model were visualised using PyMOL.

The analysis included:

- Visualisation of the native antibody–antigen complex.
- Visualisation of the selected docking complex.
- Identification of interface residues using a 5 Å distance cutoff.
- Comparison of antibody and antigen interface residues.
- Structural superposition of the predicted and native complexes.
- Cα-based RMSD analysis after alignment using antigen chain C.

### 6. Antigen Sequence Comparison

The HEWL antigen sequence from chain C of the native 1VFB structure was compared with the corresponding sequence from the representative ClusPro Cluster 0 docking model.

Both sequences were obtained in FASTA format and examined to verify sequence consistency.

**Observations:**
- Native antigen sequence length: 129 amino acids.
- Predicted antigen sequence length: 129 amino acids.
- Both sequences were identical.

This comparison confirmed that the antigen primary sequence was retained in the selected docking model, providing a consistent sequence reference for subsequent structural alignment and comparison.

The FASTA files and sequence comparison procedure are documented under [`Data/Sequence_Analysis/`](Data/Sequence_Analysis/).

## Results and Observations

### Docking Results

ClusPro generated multiple docking clusters. Cluster 0 had the largest population, with 157 members, and was selected for subsequent structural inspection.

The centre representative model was downloaded for further analysis.

### Interface Analysis

The antibody and antigen interface residues were examined using a 5 Å distance cutoff.

The comparison identified shared and differing interface residues between the original experimental complex and the selected predicted model.

This provides a structural description of the predicted interaction interface, rather than experimental confirmation of binding.

### Structural Alignment

The selected predicted complex was aligned with the native experimental complex using antigen chain C Cα atoms.

| Comparison | Result |
|---|---:|
| Antigen Cα atoms used for alignment | 129 |
| Antigen alignment RMSD | 0.774 Å |
| Antibody light-chain positional RMSD after antigen alignment | 52.770 Å |
| Antibody heavy-chain positional RMSD after antigen alignment | 47.227 Å |

The antigen structures showed close structural correspondence after alignment. However, the antibody chains showed substantial positional deviations relative to the native antibody orientation.

The antibody positional RMSD values were measured after antigen alignment and were not obtained from independent antibody-chain fitting.

### Overall Interpretation

The analysis demonstrates that the selected docking model reproduces the antigen reference structure closely after alignment, but its antibody orientation differs substantially from the original experimental complex.

Therefore, the selected model should be considered a computational docking prediction for structural inspection, not a validated reproduction of the native antibody–antigen binding pose.

Detailed observations are documented in [`Results/cluster0_observations.md`](Results/cluster0_observations.md).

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
│   │
│   ├── Original/
│   │   ├── README.md
│   │   └── 1VFB.pdb
│   │
│   ├── Prepared/
│   │   ├── README.md
│   │   ├── D13_antibody.pdb
│   │   ├── HEWL_antigen.pdb
│   │   ├── D13_antibody_ClusPro_clean.pdb
│   │   └── HEWL_antigen_ClusPro_clean.pdb
│   │
│   └── Sequence_Analysis/
│       ├── README.md
│       ├── cluster0_antigen.fasta
│       └── native_1VFB_chainC.fasta
│
├── Figures/
│   ├── README.md
│   ├── 1VFB_native_complex.png
│   ├── 1VFB_native_interface.png
│   ├── cluster0_docking_complex.png
│   ├── cluster0_docking_interface.png
│   └── cluster0_native_overlay.png
|
├── Methods/
│   ├── cluspro_docking_protocol.md
│   └── structure_preparation.md
│
├── Results/
│   ├── README.md
│   ├── cluster0_observations.md
│   │
│   ├── Docking_Model/
│   │   ├── README.md
│   │   └── model.000.00.pdb
│   │
│   ├── Docking_Scores/
│   │   ├── README.md
│   │   └── cluspro_scores.1490885.000.csv
│   │
│   └── PyMOL_Sessions/
│       ├── README.md
│       ├── 1VFB_native_inspection.pse
│       ├── cluster0_docking_analysis.pse
│       ├── cluster0_aligned_analysis.pse
│       └── cluster0_native_overlay.pse
│
└── Workflow_Screenshots/
    ├── README.md
    ├── 01_pdb_1vfb_entry_information.png
    ├── 02_cluspro_submission_settings.png
    ├── 03_cluspro_docking_models.png
    └── 04_cluspro_cluster_scores.png
```

Refer to the individual folder README files for descriptions of the corresponding data, methods, figures, results and visualisation sessions.

## Limitations

- This exercise is a computational redocking implementation using components extracted from an experimentally determined antibody–antigen complex.
- The receptor and ligand were derived from the same bound experimental structure; therefore, this is not independent docking using separately determined unbound structures.
- ClusPro cluster populations and weighted scores are computational ranking measures and should not be interpreted directly as experimental binding affinities.
- The selected docking model showed substantial antibody positional deviation after antigen-based structural alignment.
- No experimental binding assay or biological validation was performed.
- The exercise demonstrates practical computational skills and should not be interpreted as a complete vaccine-design pipeline.

## Learning Outcomes

Through this implementation, practical experience was gained in:

- Retrieving and inspecting experimentally determined protein structures.
- Identifying antibody and antigen chains.
- Extracting and preparing protein structures in PDB format.
- Performing antibody–antigen docking using ClusPro.
- Interpreting docking clusters and weighted scores.
- Visualising molecular structures and interaction interfaces using PyMOL.
- Performing sequence comparison and structural alignment.
- Interpreting RMSD values and limitations of computational docking predictions.

## Acknowledgement

I acknowledge Amplikon Biosystems, Hyderabad, for organising the hands-on workshop on Vaccine Designing by Using Immunoinformatics, which introduced relevant computational resources and tools.

This repository represents my independent practical implementation and continued learning based on the concepts introduced during the workshop.

