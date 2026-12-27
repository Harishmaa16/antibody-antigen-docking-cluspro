# Figures — Antibody–Antigen Docking and Structural Visualisation

This folder contains structural visualisations generated using **PyMOL 2.5.0** during the practical implementation of antibody–antigen docking with ClusPro.

The figures document the native antibody–antigen complex, the selected docking result (Cluster 0), the corresponding interface regions, and the structural comparison between the native and predicted complexes.

## 1. Native Complex Visualisation

### `1VFB_native_complex.png`

Visualisation of the native antibody–antigen complex from PDB **1VFB**.

- Chains A and B: D1.3 antibody light and heavy chains.
- Chain C: Hen egg-white lysozyme (HEWL) antigen.

**Purpose:** To inspect the original experimentally determined antibody–antigen complex and identify its overall structural arrangement.

### `1VFB_native_interface.png`

Visualisation of the native antibody–antigen interface.

The interface residues were identified using a distance cutoff of **5 Å**. The `byres` selection was used to display complete residues having atoms within the specified distance.

**Purpose:** To examine the interaction region in the native complex and establish a reference for comparison with the docking result.

## 2. ClusPro Docking Result

### `cluster0_docking_complex.png`

Visualisation of the representative docking complex from **ClusPro Cluster 0**, obtained from completed docking job `1490885`.

- Receptor: D1.3 antibody (chains A and B).
- Ligand: HEWL antigen (chain C).
- Docking mode: Antibody mode.

**Purpose:** To inspect the spatial arrangement of the antibody and antigen in the selected docking model.

### `cluster0_docking_interface.png`

Visualisation of the interface region in the Cluster 0 docking model.

Interface residues were selected using a **5 Å distance cutoff** with residue-level selection.

**Purpose:** To examine the predicted contact region between the antibody and antigen.

## 3. Native and Predicted Structure Comparison

### `cluster0_native_overlay.png`

Structural overlay of the native 1VFB complex and the Cluster 0 docking model, if included in this folder.

The predicted complex was aligned with the native complex using the antigen Cα atoms as the structural reference.

**Purpose:** To visually assess the positioning of the predicted antibody relative to the native antibody after antigen alignment.

## Software

- PyMOL 2.5.0 — molecular structure visualisation, selection, alignment and comparison.
- ClusPro — protein–protein docking.

## Notes

- These figures represent visual outputs from the practical implementation.
- Cluster 0 was selected for the documented structural inspection.
- The 5 Å interface cutoff is a distance-based selection criterion used for visual analysis; it does not independently establish binding affinity.
- Structural visualisation and comparison should be interpreted alongside the observations documented in the `Results/` folder.
