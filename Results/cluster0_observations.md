# ClusPro Cluster 0 — Docking Observations

## 1. Docking Overview

Antibody–antigen docking was performed using ClusPro with the prepared D1.3 antibody and hen egg-white lysozyme (HEWL) structures derived from PDB entry `1VFB`.

| Parameter | Observation |
|---|---|
| ClusPro job ID | `1490885` |
| Docking mode | Antibody mode |
| Receptor | D1.3 antibody (chains A and B) |
| Ligand | HEWL antigen (chain C) |
| Total clusters | 30 |
| Selected cluster | Cluster 0 |
| Cluster 0 population | 157 |
| Centre weighted score | -340.2 |
| Lowest-energy score | -371.9 |
| Representative model | `model.000.00.pdb` |

Cluster 0 was selected for further structural inspection because it had the highest population among the reported clusters.

**Score interpretation:** Cluster population represents the number of docking poses assigned to a cluster. The weighted score and lowest-energy score are ClusPro scoring outputs; they should not be interpreted directly as experimentally measured binding affinity or binding free energy.

## 2. Docking Complex Inspection

The representative Cluster 0 model was examined in PyMOL.

The receptor and ligand were loaded as separate objects and combined for visualisation.

| Component | Chains | Atom count |
|---|---|---:|
| Antibody receptor | A and B | 2,134 |
| HEWL antigen | C | 1,261 |
| Combined complex | A, B and C | 3,395 |

The combined complex was inspected to examine the predicted spatial arrangement of the antibody and antigen.

## 3. Interface Analysis

Interface residues were identified using a **5 Å distance cutoff** in PyMOL. Residue-level selections were made using `byres`.

### 3.1 Native antibody interface

The native antibody interface contained 20 residues.

**Chain A — Light chain (10 residues):**

`HIS30, TYR32, TYR49, TYR50, THR52, THR53, PHE91, TRP92, SER93, ARG96`

**Chain B — Heavy chain (10 residues):**

`THR30, GLY31, TYR32, TRP52, GLY53, ASP54, ARG99, ASP100, TYR101, ARG102`

### 3.2 Predicted Cluster 0 antibody interface

The predicted antibody interface contained 25 residues.

**Chain A — Light chain (10 residues):**

`ASN28, HIS30, ASN31, TYR32, TYR49, TYR50, TRP92, SER93, THR94, ARG96`

**Chain B — Heavy chain (15 residues):**

`THR30, GLY31, TYR32, MET50, TRP52, GLY53, ASP54, GLY55, ASN56, THR57, ASP58, ARG99, ASP100, TYR101, ARG102`

### 3.3 Native antigen interface

The native HEWL interface contained 23 residues:

`LYS13, ASP18, ASN19, ARG21, GLY22, TYR23, SER24, LEU25, GLY26, ASN27, GLY102, ASN103, LYS116, GLY117, THR118, ASP119, VAL120, GLN121, ALA122, ILE124, ARG125, GLY126, LEU129`

### 3.4 Predicted Cluster 0 antigen interface

The predicted HEWL interface contained 22 residues:

`LYS1, VAL2, PHE3, GLY4, ARG5, CYS6, GLU7, CYS30, LYS33, PHE34, ASN37, PHE38, ARG114, GLY117, THR118, ASP119, ALA122, TRP123, ARG125, GLY126, CYS127, ARG128`

## 4. Shared Interface Residues

The native and predicted interface residue sets were compared.

| Component | Native interface | Predicted interface | Shared residues |
|---|---:|---:|---:|
| Antibody | 20 | 25 | 17 |
| Antigen | 23 | 22 | 6 |

### Shared antibody interface residues

**Chain A:**

`HIS30, TYR32, TYR49, TYR50, SER93, ARG96, TRP92`

**Chain B:**

`THR30, GLY31, TYR32, TRP52, GLY53, ASP54, ARG99, ASP100, TYR101, ARG102`

### Shared antigen interface residues

`GLY117, THR118, ASP119, ALA122, ARG125, GLY126`

The comparison showed greater overlap between the native and predicted antibody interface residues than between the corresponding antigen interface residues.

Shared residues indicate overlap in the selected contact regions. They do not, by themselves, establish equivalent binding interactions or binding strength.

## 5. Structural Alignment and RMSD Comparison

The predicted Cluster 0 complex was aligned with the native 1VFB complex using the antigen Cα atoms as the reference.

### Antigen alignment

| Parameter | Result |
|---|---:|
| Atoms used | 129 Cα atoms |
| Alignment RMSD | 0.774 Å |

The antigen alignment provided a common structural reference for comparing antibody positioning.

### Antibody positional RMSD

After antigen alignment, the predicted and native antibody chains were compared using corresponding Cα atoms.

| Antibody component | Cα atoms compared | Positional RMSD |
|---|---:|---:|
| Light chain (A) | 107 | 52.770 Å |
| Heavy chain (B) | 116 | 47.227 Å |

**Important interpretation:** These antibody RMSD values represent positional deviations after aligning the antigen. The antibody chains were not independently superimposed before calculating these values. Therefore, the measurements reflect differences in antibody placement and orientation relative to the aligned antigen, rather than isolated antibody structural differences.

The results indicate that although the antigen structures aligned closely, the predicted antibody position differed substantially from its native position.

## 6. Overall Observations

1. ClusPro generated 30 docking clusters, with Cluster 0 having a population of 157 poses.
2. The representative Cluster 0 model was inspected for its predicted antibody–antigen arrangement.
3. Interface analysis identified 17 shared antibody residues and 6 shared antigen residues between the native and predicted interfaces.
4. Antigen alignment produced an RMSD of 0.774 Å using 129 Cα atoms.
5. After antigen alignment, the antibody light and heavy chains showed positional RMSDs of 52.770 Å and 47.227 Å, respectively.
6. The structural comparison showed that the predicted antibody orientation did not closely reproduce the native antibody placement.

## 7. Limitations

- The receptor and antigen structures were extracted from the same experimentally determined bound complex, PDB `1VFB`.
- The docking exercise therefore represents redocking using separated components of a known complex, rather than independent docking from unbound structures.
- A high cluster population does not prove that a pose reproduces the experimental binding mode.
- ClusPro scoring values are computational scores and are not direct experimental affinity measurements.
- Interface residue overlap is based on the selected 5 Å distance criterion.
- Structural alignment and RMSD values depend on the atoms and reference structure used.

## 8. Practical Learning Outcome

This exercise provided practical experience in:

- Preparing antibody and antigen structures for docking.
- Submitting an antibody-mode docking job using ClusPro.
- Inspecting docking clusters and representative models.
- Identifying protein–protein interface residues in PyMOL.
- Comparing native and predicted interface residue sets.
- Performing antigen-based structural alignment.
- Interpreting positional RMSD values in the context of docking orientation.

This repository documents an independent practical implementation of skills introduced through the immunoinformatics workshop. It is a learning and skills-demonstration record, not a claim of novel research or experimental validation.
