# Prepared Protein Structures

## Overview

This directory contains the chain-separated protein structures extracted from the experimentally determined D1.3 antibody–hen egg-white lysozyme complex (PDB: 1VFB).

The original complex was downloaded from the [RCSB Protein Data Bank](https://www.rcsb.org/structure/1VFB) and processed using PyMOL.

## Structure Components

| File | Chain(s) | Protein component |
|---|---|---|
| `D13_antibody.pdb` | A and B | D1.3 antibody Fv fragment (light and heavy chains) |
| `HEWL_antigen.pdb` | C | Hen egg-white lysozyme antigen |

## Structure Extraction Procedure

The following PyMOL commands were used to separate the antibody and antigen from the original complex.

### 1. Load the original structure

```pymol
load 1VFB.pdb, native_complex
```

### 2. Extract the antibody chains

```pymol
create D13_antibody, chain A or chain B
```

### 3. Extract the antigen chain

```pymol
create HEWL_antigen, chain C
```

### 4. Save the separated structures

```pymol
save D13_antibody.pdb, D13_antibody
save HEWL_antigen.pdb, HEWL_antigen
```

## Purpose

Separating the antibody and antigen provides the individual protein structures required for the subsequent antibody–antigen docking workflow using ClusPro.

## Important Notes

- The original `1VFB.pdb` file is retained separately in the `Original` directory.
- The structures in this directory were extracted from the native experimental complex.
- These files are chain-separated structures, not yet confirmed to be fully prepared docking inputs.
- Additional inspection and preparation checks will be performed before docking.

**Software:** PyMOL  
**Reference structure:** PDB 1VFB  
**Data source:** RCSB Protein Data Bank
