# Prepared Protein Structures

## Overview

This folder contains the antibody and antigen structures extracted from the original PDB structure (1VFB) and the cleaned structures prepared for ClusPro antibody–antigen docking.

## Structure Preparation

The original PDB structure was inspected using PyMOL to identify its protein chains.

The following components were selected:

| Component | PDB chain | Role in docking |
|---|---|---|
| D1.3 antibody | A + B | Receptor |
| HEWL antigen | C | Ligand |

### PyMOL Selection Commands

The antibody and antigen were selected separately using:

```pymol
select clean_antibody, 1VFB and polymer.protein and (chain A or chain B)

select clean_antigen, 1VFB and polymer.protein and chain C
```

### Prepared Structure Atom Counts

| Structure | Number of atoms |
|---|---:|
| Antibody | 2143 |
| Antigen | 1265 |

The extracted structures were further prepared as cleaned PDB inputs for submission to ClusPro.

## Files Included

| File | Description |
|---|---|
| `D13_antibody.pdb` | Extracted D1.3 antibody structure containing chains A and B |
| `HEWL_antigen.pdb` | Extracted HEWL antigen structure containing chain C |
| `D13_antibody_ClusPro_clean.pdb` | Cleaned antibody receptor input submitted to ClusPro |
| `HEWL_antigen_ClusPro_clean.pdb` | Cleaned HEWL antigen ligand input submitted to ClusPro |

## Purpose

The purpose of structure preparation was to separate the antibody and antigen into individual protein structures so they could be submitted as receptor and ligand inputs for protein–protein docking using ClusPro.

## Software

- PyMOL – Protein structure inspection, chain selection and visualisation.
- ClusPro – Antibody–antigen docking.

## Important Note

The atom counts reported above correspond to the extracted antibody and antigen selections. The downloaded ClusPro Cluster 0 model contained 2134 receptor atoms and 1261 ligand atoms, respectively.

The original and prepared structures are retained separately to distinguish the experimental reference structure from the docking input files.
