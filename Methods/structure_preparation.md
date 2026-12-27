# Protein Structure Inspection and Preparation

## 1. Overview

Protein structure preparation was performed as the initial stage of the antibody–antigen docking practical.

The experimentally determined protein complex, PDB ID **1VFB**, was used as the reference structure. The structure contains the D1.3 monoclonal antibody Fv fragment in complex with hen egg-white lysozyme (HEWL).

PyMOL was used to inspect the structure, identify individual protein chains, extract the antibody and antigen components, and prepare the structures for subsequent ClusPro docking.

## 2. Software Used

- **PyMOL 2.5.0** – Protein structure inspection, chain selection, extraction and visualisation.
- **RCSB Protein Data Bank** – Source of the original experimental structure.

## 3. Structure Retrieval and Inspection

The original PDB structure was obtained from:

https://www.rcsb.org/structure/1VFB

The structure was loaded into PyMOL and inspected to identify its protein chains.

### Chain Identification

PyMOL command:

```pymol
get_chains 1VFB
```

Output:

```text
['A', 'B', 'C']
```

The chain assignments were identified as follows:

| Chain | Protein component |
|---|---|
| A | D1.3 antibody light chain |
| B | D1.3 antibody heavy chain |
| C | HEWL antigen |

## 4. Initial Structure Inspection

The original structure was inspected to understand its composition and identify the antibody and antigen components.

The observed atom and C-alpha counts were:

| Chain | Total atoms | C-alpha atoms |
|---|---:|---:|
| A | 1028 | 107 |
| B | 1137 | 116 |
| C | 1291 | 129 |

These counts were used to understand the structure before extraction.

## 5. Antibody and Antigen Extraction

The antibody consists of chains A and B, while the antigen corresponds to chain C.

The following PyMOL selections were used:

### Antibody selection

```pymol
select clean_antibody, 1VFB and polymer.protein and (chain A or chain B)
```

### Antigen selection

```pymol
select clean_antigen, 1VFB and polymer.protein and chain C
```

### Extracted structure counts

| Selection | Atom count |
|---|---:|
| Antibody | 2143 |
| Antigen | 1265 |

The antibody and antigen were maintained as separate structures for docking preparation.

## 6. Preparation of ClusPro Input Structures

The extracted structures were further prepared as cleaned PDB inputs for submission to ClusPro.

The prepared files were:

- `D13_antibody_ClusPro_clean.pdb`
- `HEWL_antigen_ClusPro_clean.pdb`

The antibody was assigned as the receptor, and HEWL was assigned as the ligand.

## 7. Purpose of Structure Preparation

Structure preparation was necessary to:

- Identify the correct protein components.
- Separate the antibody and antigen.
- Prepare individual receptor and ligand structures.
- Provide appropriate protein structure inputs for ClusPro docking.
- Preserve the original complex for subsequent structural comparison.

## 8. Output

The preparation stage produced separate antibody and antigen structures and their cleaned ClusPro input files.

These structures were subsequently used for antibody–antigen docking.

## 9. Important Note

The receptor and antigen were extracted from the same experimentally determined bound complex, PDB 1VFB. This makes the practical a redocking-based implementation using a known complex as a structural reference.

The original structure and prepared input structures are maintained separately in the repository under `Data/Original/` and `Data/Prepared/`.
