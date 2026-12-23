# Reproducibility Status

## Repository scope

This repository contains the frozen analytical inputs, structure-aware cross-validation assignments, model-training workflow, final predictive-performance results, and SHAP-based explainability outputs associated with the manuscript.

## Reproducibility verification

The packaged workflow was independently verified using the frozen repository inputs and final grouped cross-validation framework. Regenerated outputs for the tested stages agreed with the corresponding original computational reference results.

The repository provides the complete code, frozen inputs, cross-validation assignments, model-selection outputs, predictive-performance results, and explainability files required to reproduce the full analysis.

## Scientific methodology

Repository preparation and reproducibility verification did not alter the scientific methodology, including:

- chemical-target labels,
- molecular representations,
- descriptor selection,
- grouped cross-validation assignments,
- model hyperparameters,
- model-selection criteria,
- performance metrics, or
- explainability methodology.

## Recommended reproduction pathway

For manuscript-level reproduction, use:

`02_notebooks/07_05_Reproduce_Final_Manuscript_Results.ipynb`

For provenance and upstream analytical steps, consult the numbered notebooks in `02_notebooks`.
