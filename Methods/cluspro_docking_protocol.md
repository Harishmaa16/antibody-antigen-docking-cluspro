# ClusPro Antibody–Antigen Docking Protocol

## 1. Overview

After preparing the antibody and antigen structures, protein–protein docking was performed using the ClusPro web server.

The practical focused on understanding how ClusPro can be used to explore possible antibody–antigen docking orientations and how the predicted complexes can be examined using PyMOL.

## 2. Software and Resources

- **ClusPro:** Protein–protein docking web server.
- **PyMOL 2.5.0:** Molecular structure visualisation and structural analysis.
- **PDB 1VFB:** Experimental reference complex.

## 3. Docking Input

The prepared structures were submitted to ClusPro using the following assignments:

| Parameter | Selected structure |
|---|---|
| Receptor | D1.3 antibody |
| Receptor chains | A and B |
| Ligand | HEWL antigen |
| Ligand chain | C |
| Docking mode | Antibody mode |

The cleaned receptor and ligand PDB files were used as docking inputs.

## 4. ClusPro Job Information

| Parameter | Details |
|---|---|
| Job ID | 1490885 |
| Job name | D13 HEWL Redocking1 |
| Status | Finished |

The docking output contained 30 clusters of predicted protein complexes.

## 5. Interpretation of Docking Results

The ClusPro results were examined using the cluster population and docking scores.

The highest-population cluster was Cluster 0.

### Cluster 0 observations

| Parameter | Value |
|---|---:|
| Cluster population | 157 |
| Centre weighted score | -340.2 |
| Lowest-energy score | -371.9 |

The representative Cluster 0 centre model was selected for further practical visualisation and structural analysis.

The corresponding model file was:

`model.000.00.pdb`

The score information was obtained from:

`cluspro_scores.1490885.000.csv`

### Understanding the scores

Cluster population indicates the number of docking poses grouped into a particular cluster.

The weighted score is a computational docking score and should not be interpreted as an experimentally measured binding affinity or binding free energy.

## 6. Loading the Docking Model in PyMOL

The downloaded Cluster 0 model was loaded into PyMOL.

The loaded objects were:

- `rec` – antibody receptor, chains A and B.
- `lig.000.00` – HEWL antigen, chain C.

The structures were organised into separate objects for visualisation and analysis.

```pymol
create cluster0_antibody, rec
create cluster0_antigen, lig.000.00
```

The combined docking complex was created using:

```pymol
create cluster0_complex, cluster0_antibody or cluster0_antigen
```

The total atom count was checked:

```pymol
count_atoms cluster0_complex
```

Observed output:

```text
3395 atoms
```

## 7. Docking Complex Visualisation

The predicted antibody–antigen complex was visualised using the cartoon representation in PyMOL.

Different colours were assigned to distinguish the antibody chains and antigen.

The resulting visualisations included:

- Predicted docking complex.
- Predicted antibody–antigen interface.

The corresponding figures are available in the `Figures/` folder.

## 8. Interface Residue Identification

The protein–protein interface was examined using a 5 Å distance cutoff.

### Antibody interface

```pymol
select cluster0_ab_interface, byres (cluster0_antibody within 5.0 of cluster0_antigen)
```

### Antigen interface

```pymol
select cluster0_ag_interface, byres (cluster0_antigen within 5.0 of cluster0_antibody)
```

The `byres` selection was used to include complete residues when any atom of a residue was within the specified distance.

The native reference interface was also examined using the same 5 Å cutoff to enable a residue-level comparison.

## 9. Structural Alignment and RMSD Analysis

The predicted complex was copied to preserve the original unaligned coordinates.

```pymol
create cluster0_complex_unaligned, cluster0_complex
create cluster0_complex_aligned, cluster0_complex
```

The predicted antigen was aligned against the native HEWL antigen in chain C of PDB 1VFB.

```pymol
align cluster0_complex_aligned and chain C and name CA, 1vfb and chain C and name CA, cycles=0
```

Observed output:

```text
129 atoms aligned
RMSD = 0.774
```

After antigen-based alignment, the antibody light and heavy chains were compared with their corresponding native chains.

### C-alpha selections

```pymol
select pred_light_CA, cluster0_complex_aligned and chain A and name CA
select native_light_CA, 1vfb and chain A and name CA

select pred_heavy_CA, cluster0_complex_aligned and chain B and name CA
select native_heavy_CA, 1vfb and chain B and name CA
```

### Positional RMSD calculation

```pymol
rms_cur pred_light_CA, native_light_CA, matchmaker=4

rms_cur pred_heavy_CA, native_heavy_CA, matchmaker=4
```

Observed results:

| Comparison | RMSD |
|---|---:|
| Antigen C-alpha alignment | 0.774 Å |
| Antibody light-chain positional RMSD | 52.770 Å |
| Antibody heavy-chain positional RMSD | 47.227 Å |

The antibody RMSD calculations were performed after aligning the antigen structures. Therefore, they represent the positional deviation of the antibody chains relative to the native reference frame rather than independently fitted antibody RMSDs.

## 10. Native and Predicted Complex Overlay

The native 1VFB complex and the antigen-aligned Cluster 0 complex were displayed together in PyMOL.

The overlay was used to visually examine the difference between the native and predicted antibody positioning.

The comparison demonstrated close alignment of the antigen structures and a substantial difference in antibody positioning.

The corresponding overlay image is intended to be included in the `Figures/` folder.

## 11. Practical Outcome

This workflow demonstrated the use of ClusPro for antibody–antigen docking and PyMOL for:

- Protein structure inspection.
- Receptor and ligand visualisation.
- Protein interface identification.
- Structural superposition.
- C-alpha RMSD calculation.
- Visual comparison of predicted and experimental structures.

## 12. Limitations

- The practical used receptor and antigen structures extracted from the same experimentally determined bound complex.
- ClusPro docking is based on rigid-body docking, and protein flexibility may not be fully represented.
- Docking scores do not establish experimental binding affinity.
- Cluster 0 was selected for practical analysis based on its highest population, not experimental validation.
- The structural comparison describes this particular docking result and does not establish the general performance of ClusPro.

This work is an independent practical implementation inspired by a hands-on immunoinformatics workshop. It is intended to demonstrate computational tool usage and structural analysis skills rather than present original research.
