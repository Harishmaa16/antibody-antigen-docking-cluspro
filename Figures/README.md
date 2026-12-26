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

---

## Figure 2: Native Antibody–Antigen Binding Interface (PDB: 1VFB)

The native protein–protein interface was examined using PyMOL by selecting antibody and antigen residues with at least one atom within 5 Å of the opposing protein.

### Interface Identification

| Component | Chain(s) | Interface residues |
|---|---|---:|
| Antibody | A and B | 20 |
| HEWL antigen | C | 23 |

### Visualisation Procedure

```pymol
select 1VFB_ab_interface, byres ((1VFB and polymer.protein and (chain A or chain B)) within 5.0 of (1VFB and polymer.protein and chain C))

select 1VFB_ag_interface, byres ((1VFB and polymer.protein and chain C) within 5.0 of (1VFB and polymer.protein and (chain A or chain B)))

show sticks, 1VFB_ab_interface
show sticks, 1VFB_ag_interface

color yellow, 1VFB_ab_interface
color orange, 1VFB_ag_interface

orient 1VFB
png 1VFB_native_interface.png, 1800, 1400, ray=1
```

### Figure

![Native antibody–antigen interface](1VFB_native_interface.png)

**Figure 2.** Residues at the native D1.3 antibody–HEWL interface, identified using a 5 Å inter-chain distance cutoff. Antibody interface residues are shown in yellow and antigen interface residues in orange.

### Interpretation

The identified interface residues provide a reference dataset for subsequent comparison with the predicted ClusPro docking poses.

The 5 Å cutoff is an operational distance-based definition of the interface and does not establish the energetic contribution of individual residues.

### Purpose

This visualisation provides an initial structural overview of the experimentally determined antibody–antigen complex. It serves as the reference structure for subsequent protein preparation, docking, and structural comparison.

**Software:** PyMOL  
**Structure:** PDB 1VFB  
**Structure source:** RCSB Protein Data Bank
