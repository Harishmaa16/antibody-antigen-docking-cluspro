# ClusPro Antibody–Antigen Docking Protocol

## 1. Objective

To perform antibody–antigen protein docking between the D1.3 monoclonal antibody Fv fragment and hen egg-white lysozyme (HEWL), using ClusPro, and compare the predicted docking poses with the experimentally determined native complex (PDB: 1VFB).

## 2. Docking Software

- **Server:** ClusPro Protein–Protein Docking
- **Website:** https://cluspro.org/
- **Docking approach:** Rigid-body protein–protein docking
- **Selected option:** Antibody mode

## 3. Input Structures

The protein structures were extracted from the native complex (PDB ID: 1VFB) and prepared separately using PyMOL.

| Component | Protein | Chain IDs | Input file |
|---|---|---|---|
| Receptor | D1.3 antibody Fv fragment | A, B | `D13_antibody_ClusPro_clean.pdb` |
| Ligand | Hen egg-white lysozyme (HEWL) | C | `HEWL_antigen_ClusPro_clean.pdb` |

## 4. Docking Procedure

1. Accessed the ClusPro web server.
2. Uploaded the prepared D1.3 antibody structure as the receptor.
3. Uploaded the HEWL structure as the ligand.
4. Specified receptor chains A and B.
5. Specified ligand chain C.
6. Enabled **Use antibody mode** under Advanced Options.
7. Submitted the docking job for computational processing.

## 5. Job Submission Details

| Parameter | Details |
|---|---|
| Job ID | 1490876 |
| Job name | D13 HEWL Corrected R |
| Submission date | 26 December 2026 |
| Initial status | In queue on supercomputer |

## 6. Expected Result Analysis

After completion, the following parameters will be examined:

- Cluster rankings and cluster populations.
- Representative docking poses.
- Predicted antibody–antigen interaction interfaces.
- Interface residue comparison with native PDB 1VFB.
- Structural superposition and RMSD analysis.

## 7. Important Methodological Considerations

- The docking inputs were extracted from the experimentally determined bound complex (PDB: 1VFB). Therefore, this experiment represents a bound-structure redocking benchmark rather than independent docking using unbound structures.
- ClusPro performs rigid-body docking; conformational changes and antibody CDR flexibility may not be fully represented.
- Docking scores and cluster rankings should not be interpreted directly as experimental binding affinities.
- The final interpretation will depend on structural comparison and interface analysis, not cluster ranking alone.

## 8. References

Kozakov, D., et al. (2017). The ClusPro web server for protein–protein docking. *Nature Protocols*, 12, 255–278.

ClusPro Protein–Protein Docking Server: https://cluspro.org/
