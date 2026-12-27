# Sequence Analysis

This folder contains the FASTA sequences of the HEWL antigen extracted from the native experimental structure (PDB: 1VFB) and the representative ClusPro Cluster 0 docking model.

## Purpose

The purpose of this analysis was to verify whether the antigen sequence in the selected docking model was identical to the antigen sequence in the original experimental structure.

This check was performed before interpreting the structural superposition and comparing the predicted and native antibody–antigen complexes.

## Files

| File | Description |
|---|---|
| `native_1VFB_chainC.fasta` | HEWL antigen sequence obtained from chain C of the native 1VFB structure. |
| `cluster0_antigen.fasta` | HEWL antigen sequence obtained from chain C of the representative ClusPro Cluster 0 model. |

## Sequence Comparison Procedure

1. The antigen chain C sequence was obtained from the native 1VFB structure and saved in FASTA format.
2. The antigen chain C sequence from the representative Cluster 0 docking model was also obtained and saved in FASTA format.
3. Both FASTA files were displayed in the terminal using the `cat` command.
4. The sequence characters were compared after disregarding the FASTA header lines and line wrapping.

## Observations

- Native antigen sequence length: 129 amino acids.
- Cluster 0 antigen sequence length: 129 amino acids.
- Both sequences were found to be identical.
- The amino acid sequence and residue numbering were consistent between the native and predicted antigen structures.

## Interpretation

The identical sequences indicate that the antigen sequence was retained in the representative Cluster 0 docking model.

This establishes that the native antigen chain and the predicted antigen chain have the same primary sequence, supporting their comparison as corresponding structures during the subsequent structural alignment.

However, sequence identity alone does not establish structural equivalence or confirm that the predicted antibody–antigen binding orientation is correct.

The structural alignment, RMSD measurements and interface comparison are documented separately under the `Results/` folder.

## Scope of This Analysis

This was an exact sequence comparison, not a multiple-sequence alignment or an independent homology analysis. No sequence-based prediction of binding affinity or biological activity was performed.
