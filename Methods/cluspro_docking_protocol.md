# ClusPro Antibody–Antigen Docking Protocol

## 1. Objective

To evaluate whether ClusPro can reproduce the experimentally observed binding orientation of the D1.3 antibody Fv fragment and hen egg-white lysozyme (HEWL), using PDB 1VFB as the reference complex.

## 2. Docking Software

ClusPro protein–protein docking server.

Website: https://cluspro.org/

## 3. Input Structures

| Component | Input file | Chains |
|---|---|---|
| Receptor | D13_antibody_ClusPro.pdb | A and B |
| Ligand | HEWL_antigen_ClusPro.pdb | C |

## 4. Docking Configuration

- Docking type: Antibody–antigen docking
- Docking mode: Antibody Mode
- Receptor: D1.3 antibody Fv fragment
- Ligand: Hen egg-white lysozyme

## 5. Experimental Reference

The original PDB 1VFB complex will be retained as the reference for evaluating predicted docking poses.

## 6. Evaluation Parameters

The docking results will be examined using:

- Cluster population and ranking.
- ClusPro docking scores.
- Structural alignment with the native complex.
- Interface residue identification.
- Interface contact comparison.
- Hydrogen-bond and salt-bridge analysis, where appropriate.

## 7. Limitations

ClusPro performs rigid-body protein–protein docking. Protein flexibility and conformational changes may not be fully represented.

Docking scores are not direct measurements of binding affinity or experimental binding strength.

The use of structures extracted from the native complex means this experiment evaluates redocking rather than independent prediction from unbound structures.
