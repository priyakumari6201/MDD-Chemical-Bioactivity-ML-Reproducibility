# Disease-Informed Explainable Machine Learning for Structure-Based Prediction of Chemical Bioactivity across Major Depressive Disorder-Associated Molecular Targets

## Overview

This repository contains the processed datasets, molecular representations,
cross-validation assignments, computational notebooks, model-performance
summaries, and explainability outputs associated with the study:

**Disease-Informed Explainable Machine Learning for Structure-Based Prediction
of Chemical Bioactivity across Major Depressive Disorder-Associated Molecular Targets**

The workflow integrates human genetic and brain transcriptomic evidence for
major depressive disorder (MDD) with ToxCast/Tox21 chemical bioactivity data
and structure-based machine-learning models.

The repository provides the materials required to inspect and reproduce the
principal computational analyses reported in the manuscript.

---

## Study workflow

1. Identification of MDD-associated genes from genome-wide association and
   brain transcriptomic evidence.
2. Integration of the two disease-evidence sources.
3. Mapping of MDD-associated genes to ToxCast/Tox21 molecular targets.
4. Construction of target-specific chemical activity labels.
5. Preparation of stereo-corrected chemical structures.
6. Calculation of RDKit molecular descriptors and chirality-aware Morgan
   ECFP4 fingerprints.
7. Construction of stereo-family-aware structural leakage blocks.
8. Generation of repeated grouped cross-validation assignments.
9. Training and comparison of structure-based machine-learning models.
10. Evaluation using PR-AUC and complementary classification metrics.
11. Comparison of PR-AUC with target-specific positive-class prevalence.
12. Explainability analysis of stable target-specific models.
13. Cross-target analysis of recurrent molecular descriptors.

---

## Final modelling dataset

The final modelling workflow contains:

- 4,984 stereo-corrected exact chemical structures
- 13 MDD-associated molecular targets
- 40 compact RDKit molecular descriptors
- 2,048-bit chirality-aware Morgan ECFP4 fingerprints
- 2,559 stereo-family-aware structural leakage blocks
- 5 repeats x 5 folds grouped cross-validation

Structurally related stereochemical families were assigned to the same
leakage block before cross-validation to reduce structure-family leakage
between training and test partitions.

---

## Repository structure

MDD_Chemical_Bioactivity_ML_Reproducibility/

- 01_data/
  - disease_evidence/
  - model_inputs/
  - molecular_features/
  - cross_validation/
- 02_notebooks/
- 03_results/
  - performance/
  - xai/
- 04_revision_support/
- 05_documentation/

---

## 01_data/disease_evidence

Contains the processed MDD gene-evidence tables and final
GWAS/transcriptomic integration outputs.

Key files include:

- MDD_Primary_GWAS_All_Prioritised_Genes.csv
- MDD_Primary_Transcriptomic_All_Significant_Genes.csv
- MDD_GWAS_Transcriptomic_Master_Matrix.csv
- MDD_Integrated_Core_Gene_Evidence.csv
- MDD_GWAS_Transcriptomic_Convergent_Genes.csv
- MDD_GWAS_Transcriptomic_Integration_Manifest.json

The disease-informed gene set was constructed from 1,223 GWAS-prioritized
genes and 809 unique transcriptomic genes, yielding 2,003 unique genes.
Twenty-nine genes were represented in both evidence sources.

---

## 01_data/model_inputs

Contains the final modelling master table:

Chemical_Stereo_Corrected_FINAL_Stereo_Family_Aware_Gene_Modeling_Master_Table.csv

This table represents the final aligned chemical universe used for the
structure-based modelling workflow.

---

## 01_data/molecular_features

Contains:

- compact RDKit molecular descriptors
- descriptor-panel definitions
- chirality-aware Morgan ECFP4 binary fingerprints
- Morgan ECFP4 count fingerprints
- fingerprint feature names
- molecular-feature row mapping

The row-mapping file should be retained when reproducing the analyses so that
chemical structures, descriptor matrices, fingerprints, and target labels
remain correctly aligned.

---

## 01_data/cross_validation

Contains the final stereo-family-aware validation files, including:

- leakage-block assignments
- structure-level fold assignments
- block-level fold assignments
- target-fold support audits
- repeat-diversity checks
- leakage-violation checks
- cross-validation configuration

The final validation design contains 2,559 stereo-family-aware leakage blocks
and five distinct repeated grouped partitions.

---

## 02_notebooks

Contains the 11 computational notebooks included in the reported and portable reproducibility workflow.

The notebooks retain their original numbering so that the analytical sequence
and project provenance remain clear.

---

## 03_results/performance

Contains final manuscript-level summaries of:

- consolidated model comparison
- target-specific PR-AUC
- positive-class prevalence
- prevalence-relative performance
- XAI eligibility and selected model per target

PR-AUC is the primary performance metric because the target-specific
classification tasks have different positive-class prevalences.

Cross-target mean performance values summarize heterogeneous target-specific
tasks and should not be interpreted as the performance of a single universal
classifier.

The models are intended for target-specific chemical prioritization and
structure-bioactivity hypothesis generation rather than standalone
toxicological decision-making.

---

## 03_results/xai

Contains final explainability outputs for the seven Primary XAI targets.

Primary XAI analysis was restricted to targets for which the same
model/representation combination was selected across all five validation
repeats.

Feature contributions were normalized within target before cross-target
comparison. Raw SHAP magnitudes from different model families were not
directly averaged.

SHAP-derived feature importance describes how fitted models use molecular
features within the analysed chemical space. It should not be interpreted as
direct evidence of molecular mechanism or causality.

---

## 04_revision_support

Contains manuscript-revision audit tables documenting:

- the 29 genes shared between GWAS and transcriptomic evidence
- ToxCast coverage of the convergent subset
- disease-evidence provenance of the final 13 modelled targets
- target-specific PR-AUC interpretation

These files are retained for transparency of the revised analyses.

---

## 05_documentation

Contains repository documentation, including:

- FILE_MANIFEST.csv
- REPRODUCIBILITY_WORKFLOW.md
- DATA_DICTIONARY.csv
- EXTERNAL_DATA_SOURCES.md
- requirements.txt

---

## Reproducibility notes

This repository contains processed analysis-ready datasets rather than a full
redistribution of all raw third-party databases.

Users wishing to reconstruct the workflow directly from original public
resources should retrieve the corresponding source data from the original
providers and follow the processing notebooks supplied here.

The archived repository version associated with the manuscript should be used
for reproduction because the larger working project may contain exploratory
or post-manuscript analyses not used in the reported results.

---

## File integrity

05_documentation/FILE_MANIFEST.csv records the relative path, file size, extension, and SHA256 checksum of repository files.

The checksums can be used to verify whether archived files have changed.

---

## Data availability

The processed datasets, molecular-feature tables, target labels,
cross-validation assignments, model-evaluation summaries, explainability
outputs, and computational notebooks required to reproduce the principal
analyses are included in this repository.

Raw information originating from external public resources, including
ToxCast/Tox21 and the primary MDD genetic and transcriptomic studies, remains
subject to the access conditions and documentation of the corresponding
source resources.

---

## Citation

Please cite the associated manuscript and permanent repository record when
using these materials.

The final article citation and repository DOI should be added after archival
and publication.

---

## Authors

Priya Kumari  
Department of Chemistry & Chemical Biology  
Indian Institute of Technology (Indian School of Mines), Dhanbad, India

Madhulika Gupta  
Department of Chemistry & Chemical Biology  
Indian Institute of Technology (Indian School of Mines), Dhanbad, India
