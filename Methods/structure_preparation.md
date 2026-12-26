# Structure Preparation and Chain Extraction

## 1. Reference Structure

The experimentally determined D1.3 antibody–hen egg-white lysozyme complex (PDB: 1VFB) was selected as the reference structure.

**Source:** [RCSB Protein Data Bank — 1VFB](https://www.rcsb.org/structure/1VFB)

## 2. Chain Identification

The reference complex contains three protein chains:

| Chain | Component |
|---|---|
| A | D1.3 antibody light chain |
| B | D1.3 antibody heavy chain |
| C | Hen egg-white lysozyme (HEWL) antigen |

Chains A and B were treated together as the antibody Fv fragment, while chain C was treated as the antigen.

## 3. Software

PyMOL was used for structural inspection, chain selection, extraction, and saving the separated structures.

## 4. Extraction Commands

The original PDB structure was loaded:

```pymol
load 1VFB.pdb, native_complex
```

The antibody chains were extracted:

```pymol
create D13_antibody, chain A or chain B
```

The antigen chain was extracted:

```pymol
create HEWL_antigen, chain C
```

The resulting structures were saved separately:

```pymol
save D13_antibody.pdb, D13_antibody
save HEWL_antigen.pdb, HEWL_antigen
```

## 5. Validation

The extracted structures were reloaded into PyMOL and checked for:

- Expected chain identities.
- Non-zero atom counts.
- Presence of alpha-carbon atoms.
- Successful structural visualisation.

## 6. Output Files

| File | Description |
|---|---|
| `D13_antibody.pdb` | Extracted antibody light and heavy chains |
| `HEWL_antigen.pdb` | Extracted lysozyme antigen chain |

Both files are stored in `Data/Prepared/`.

## 7. Preparation Status and Limitations

These structures were extracted from the experimentally determined native complex. Chain extraction and visual inspection do not, by themselves, establish that all docking-input preparation requirements have been satisfied.

Further checks for missing atoms, alternate conformations, non-protein records, chain identifiers, and server-specific input requirements will be performed before docking.

The original reference structure is retained unchanged in `Data/Original/`.
