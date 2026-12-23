# Reproducibility Status

## Repository scope

This repository packages the frozen inputs, structure-aware cross-validation assignments, model-training workflow, final predictive-performance results, and explainability outputs associated with the manuscript.

## Independently re-executed stages

### Prevalence baseline

The final target-specific prevalence baseline was independently recalculated using the packaged frozen master table and final stereo-family-aware grouped cross-validation assignments.

The regenerated fold-level, gene-level, global-summary, and configuration outputs agreed exactly with the original reference files.

### Descriptor-based Logistic Regression

Descriptor-based Logistic Regression was independently retrained for all 13 target-specific classification tasks using the final five-repeat, five-fold grouped cross-validation assignments.

A total of 325 target-fold fits were independently executed.

The reproduced outputs, including:

- fold-level performance,
- gene-level performance,
- global summaries,
- out-of-fold predictions,
- fold coefficients,
- coefficient summaries,
- convergence audit, and
- model configuration

agreed exactly with the original computational reference outputs.

## Remaining workflow

The repository also contains the code and reference outputs for the other evaluated model-representation combinations and the SHAP-based explainability workflow.

These components are provided for reproduction from the frozen inputs but are not described here as having undergone complete independent end-to-end re-execution unless separately documented.

## Scientific methodology

Repository packaging and reproducibility verification did not alter:

- chemical-target labels,
- molecular representations,
- descriptor selection,
- grouped cross-validation assignments,
- model hyperparameters,
- model-selection criteria,
- performance metrics, or
- explainability methodology.

## Recommended reproduction pathway

For manuscript-level model reproduction, use:

`02_notebooks/07_05_Reproduce_Final_Manuscript_Results.ipynb`

For provenance and upstream analytical steps, consult the numbered notebooks in `02_notebooks`.

