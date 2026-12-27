# PyMOL Analysis Sessions

This folder contains saved PyMOL session files generated during the practical implementation of antibody–antigen docking and structural comparison using PDB entry `1VFB` and the ClusPro Cluster 0 docking model.

The sessions preserve different stages of molecular structure inspection, docking analysis, structural alignment and visual comparison.

## Session Files

### 1. `1VFB_native_inspection.pse`

Saved session for inspecting the native antibody–antigen complex (PDB: 1VFB).

**Purpose:**
- Inspect the native antibody–antigen structure.
- Examine the antibody light chain, heavy chain and HEWL antigen.
- Explore the native complex and its interface.

### 2. `cluster0_docking_analysis.pse`

Saved session for analysing the representative ClusPro Cluster 0 docking model.

**Purpose:**
- Inspect the predicted antibody–antigen complex.
- Visualise the antibody receptor and HEWL antigen.
- Examine the predicted docking interface.
- Support interface residue analysis.

### 3. `cluster0_aligned_analysis.pse`

Saved session associated with the structural alignment and comparison of the Cluster 0 model with the native 1VFB structure.

**Purpose:**
- Preserve the aligned structural models.
- Support inspection of antigen-based structural alignment.
- Examine antibody positioning relative to the native reference.

### 4. `cluster0_native_overlay.pse`

Saved session for visualising the native and predicted antibody–antigen complexes together.

**Purpose:**
- Compare the native and predicted complex arrangements.
- Visually inspect antigen overlap after structural alignment.
- Examine differences in antibody positioning.

## Software

- PyMOL 2.5.0

## How to Open a Session

1. Open PyMOL.
2. Select **File → Open**.
3. Navigate to the required `.pse` file.
4. Open it to restore the saved visualisation session.

Alternatively, use the PyMOL command:

```pymol
load cluster0_native_overlay.pse
```

Replace the filename with the session you want to open.

## Importance of Session Files

PyMOL session files preserve the saved molecular visualisation environment, including the loaded objects, selections, display settings and other session information.

They are included to make the structural inspection and visual analysis easier to revisit without repeating the complete setup process.

**Note:** The session files are supplementary analysis records. The representative ClusPro docking structure is provided separately as `model.000.00.pdb`.
