# ClusPro Docking Scores

This folder contains the score report generated from the completed ClusPro docking job `1490885`.

## File

- `cluspro_scores.1490885.000.csv` — original ClusPro score report associated with the docking job.

## Model Selection

A total of 30 docking clusters were generated.

Cluster 0 was selected for further structural inspection because it had the highest reported cluster population (157 poses).

| Parameter | Cluster 0 |
|---|---:|
| Population | 157 |
| Centre weighted score | -340.2 |
| Lowest-energy score | -371.9 |
| Representative model | `model.000.00.pdb` |

## Interpretation

The cluster population represents the number of docking poses grouped into a cluster. The centre weighted score and lowest-energy score are computational scoring outputs provided by ClusPro.

The representative centre model `model.000.00.pdb` was selected for subsequent PyMOL visualisation and structural comparison.

The lowest-energy score is a separate cluster-level score and should not be reported as the individual score of the representative centre model.

Cluster population and docking scores were considered for selecting a cluster for practical structural inspection. They do not experimentally establish binding affinity or prove that the selected pose reproduces the native binding mode.

## Purpose

The original score report is retained to provide transparency and allow inspection of the docking results beyond the selected Cluster 0 model.
