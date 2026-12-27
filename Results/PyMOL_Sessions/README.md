# PyMOL Analysis Sessions

This folder contains the saved PyMOL session used for structural visualisation and analysis of the antibody–antigen docking result.

## Session File

### `cluster0_docking_analysis.pse`

This PyMOL session preserves the working environment used to inspect the representative ClusPro Cluster 0 docking model.

The analysis included:

- Loading the ClusPro Cluster 0 representative docking model.
- Separating the antibody receptor and HEWL antigen components.
- Creating the combined docking complex.
- Visualising the predicted antibody–antigen interface.
- Selecting interface residues using a 5 Å distance cutoff.
- Aligning the predicted complex with the native 1VFB structure using antigen Cα atoms.
- Comparing the predicted and native antibody positions after antigen alignment.

## Software

- PyMOL 2.5.0

## How to Open the Session

1. Open PyMOL.
2. Select **File → Open**.
3. Navigate to `cluster0_docking_analysis.pse`.
4. Open the file to restore the saved molecular visualisation session.

Alternatively, use the PyMOL command:

```pymol
load cluster0_docking_analysis.pse
```

## Purpose

The session file is included to preserve the structural analysis environment and allow the visualisation to be revisited without repeating the entire setup process.

**Note:** A PyMOL session file preserves the visualisation state and associated objects. It is provided as a supplementary analysis file alongside the representative docking PDB structure and the documented results.
