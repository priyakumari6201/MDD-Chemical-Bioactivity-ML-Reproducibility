# Reviewer Quick Start

## Purpose

This repository accompanies the study:

**Disease-Informed Explainable Machine Learning for Structure-Based Prediction of Chemical Bioactivity across Major Depressive Disorder-Associated Molecular Targets**

The repository contains the frozen analytical inputs, molecular feature matrices, structure-aware cross-validation assignments, model-development notebooks, final reference results, revision-support tables, and explainability outputs used in the study.

## Recommended starting point

For reproduction of the final structure-based modeling workflow, begin with:

`02_notebooks/07_05_Reproduce_Final_Manuscript_Results.ipynb`

The portable notebook is designed to use the frozen inputs contained within this repository rather than machine-specific project paths.

## Main frozen modeling inputs

- 4,984 curated exact chemical structures
- 40 frozen RDKit molecular descriptors
- 2,048-bit chirality-aware Morgan ECFP4 fingerprints
- 13 target-specific binary bioactivity tasks
- 2,559 stereo-family-aware leakage-control groups
- five repeats of five-fold grouped cross-validation

Unknown chemical-target relationships are excluded from the corresponding supervised-learning task.

## Repository organization

### `01_data`

Contains disease-evidence tables, chemical structures, target matrices, molecular features, and final grouped cross-validation assignments.

### `02_notebooks`

Contains the analytical workflow notebooks and the portable final reproduction notebook.

### `03_results`

Contains the final manuscript-facing predictive-performance and explainability results.

### `04_revision_support`

Contains focused audit tables prepared to verify disease-evidence provenance, target selection, and manuscript performance values.

### `05_documentation`

Contains the file manifest, data dictionary, variable glossary, external-data-source documentation, manuscript-result map, and reproducibility instructions.

## Manuscript-result mapping

See:

`05_documentation/MANUSCRIPT_RESULT_MAP.csv`

This table links major manuscript claims, tables, and figures to the corresponding repository result files.

## Independent execution verification

As an additional repository quality-control step, selected stages were independently re-executed from the packaged frozen inputs.

Verified stages include:

1. the prevalence baseline under final stereo-family-aware grouped cross-validation; and
2. descriptor-based Logistic Regression across all 13 targets and all 25 grouped validation folds per target.

The independently generated baseline and descriptor-Logistic-Regression reference outputs agreed exactly with the original computational outputs.

The repository contains the complete final modeling and explainability workflow for reproduction of the remaining analyses. Independent end-to-end re-execution of every model family is not claimed.

## Interpretation

The models predict experimentally observed ToxCast/Tox21 chemical-target bioactivity within the investigated assay space. They do not directly predict clinical MDD risk, neurotoxicity, environmental exposure risk, or causal target engagement.

## Software

See:

`05_documentation/requirements.txt`

and the reproducibility workflow documentation for environment information.

## External source data

See:

`05_documentation/EXTERNAL_DATA_SOURCES.md`

for provenance of externally obtained GWAS, transcriptomic, ToxCast/Tox21, and chemical-structure information.

