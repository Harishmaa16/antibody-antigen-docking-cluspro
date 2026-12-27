# Workflow Screenshots

This folder contains selected screenshots documenting the practical workflow followed for antibody–antigen redocking using the ClusPro protein–protein docking server.

The screenshots provide visual documentation of the software settings and workflow. They supplement the methods, input structure files, docking results and PyMOL visualisations documented elsewhere in this repository.

## 1. ClusPro Docking Submission Settings

**File:** `01_cluspro_submission_settings.webp`

This screenshot documents the ClusPro submission settings used for the redocking exercise.

The visible settings include:

- **Job name:** `D13_HEWL_Redocking1`
- **Receptor:** D1.3 antibody
- **Receptor chains:** A and B
- **Ligand:** Hen egg-white lysozyme (HEWL)
- **Ligand chain:** C
- **Docking mode:** Antibody Mode enabled
- **Server:** CPU

The automatic masking of non-CDR regions was not enabled in this submission.

The screenshot records the selected input and docking settings. It is not, by itself, evidence of docking completion or validation of the predicted binding pose.

## Notes

- The receptor and ligand structures were prepared from PDB structure `1VFB`.
- The completed docking results are documented under `Results/`.
- Structural visualisations generated using PyMOL are provided separately in `Figures/`.
- The original docking score report is retained under `Results/Docking_Scores/`.

