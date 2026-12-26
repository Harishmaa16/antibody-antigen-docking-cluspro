# Figures — Antibody–Antigen Complex Visualisation

## Figure 1: Native D1.3 Antibody–Lysozyme Complex (PDB: 1VFB)

This figure shows the experimentally determined structure of the D1.3 monoclonal antibody Fv fragment in complex with hen egg-white lysozyme (HEWL).

The structure was retrieved from the [RCSB Protein Data Bank](https://www.rcsb.org/structure/1VFB) and visualised using **PyMOL**.

### Chain Identification and Color Representation

| Chain | Protein component | Color |
|---|---|---|
| A | Antibody light chain | Cyan |
| B | Antibody heavy chain | Marine blue |
| C | Hen egg-white lysozyme antigen | Salmon |

### Visualisation Procedure

The following PyMOL commands were used to display the protein chains in cartoon representation and assign individual colours.

```pymol
load 1VFB.pdb, native_complex

hide everything
show cartoon, polymer.protein

color cyan, chain A
color marine, chain B
color salmon, chain C

bg_color white
orient
zoom

png 1VFB_native_complex.png, 1800, 1400, ray=1
```

### Figure

![Native D1.3 antibody–lysozyme complex](1VFB_native_complex.png)

**Figure 1.** Cartoon representation of the native D1.3 antibody–lysozyme complex. The antibody light chain (A), heavy chain (B), and lysozyme antigen (C) are displayed in different colours.

### Purpose

This visualisation provides an initial structural overview of the experimentally determined antibody–antigen complex. It serves as the reference structure for subsequent protein preparation, docking, and structural comparison.

**Software:** PyMOL  
**Structure:** PDB 1VFB  
**Structure source:** RCSB Protein Data Bank
