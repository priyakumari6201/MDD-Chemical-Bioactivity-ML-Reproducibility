# Reproducibility Workflow

## Purpose

This document describes the recommended execution order for reproducing the principal computational analyses reported in the manuscript:

**Disease-Informed Explainable Machine Learning for Structure-Based Prediction of Chemical Bioactivity across Major Depressive Disorder-Associated Molecular Targets**

The notebooks retain their original project numbering because they represent different stages of a larger research workflow.

Only the notebooks required for the analyses reported in the manuscript are included in this reproducibility package.

## Recommended execution order

### Step 1. Register the primary MDD GWAS evidence

Notebook:

`01_02_Register_Primary_MDD_GWAS.ipynb`

Purpose:

- Registers the selected primary MDD GWAS source.
- Standardizes the available gene-prioritization information.
- Establishes the initial GWAS-derived disease-evidence table.

Key output used downstream:

`MDD_Primary_GWAS_All_Prioritised_Genes.csv`

Final retained GWAS-prioritized genes:

**1,223**

---

### Step 2. Audit GWAS gene prioritization

Notebook:

`01_03_Audit_MDD_GWAS_Gene_Prioritization.ipynb`

Purpose:

- Audits the gene-prioritization evidence.
- Checks consistency among prioritization methods and identifiers.
- Documents the evidence underlying the final GWAS-derived gene set.

This notebook is primarily an audit and quality-control stage.

---

### Step 3. Create the primary GWAS gene set

Notebook:

`01_04_Create_Primary_MDD_GWAS_Gene_Set.ipynb`

Purpose:

- Produces the final GWAS-derived gene set used for integration with transcriptomic evidence.
- Preserves gene identifiers and evidence provenance.

---

### Step 4. Register the primary transcriptomic evidence

Notebook:

`01_05_Register_MDD_Transcriptomic_Evidence.ipynb`

Purpose:

- Registers the selected MDD brain-transcriptomic dataset.
- Standardizes gene identifiers across the transcriptomic evidence.
- Produces the transcriptomic disease-evidence table.

Key output used downstream:

`MDD_Primary_Transcriptomic_All_Significant_Genes.csv`

Final retained transcriptomic genes:

**809 unique genes**

---

### Step 5. Integrate GWAS and transcriptomic evidence

Notebook:

`01_07_Integrate_GWAS_and_Transcriptomic_MDD_Evidence.ipynb`

Purpose:

- Integrates GWAS and transcriptomic disease evidence.
- Preserves the provenance of each gene.
- Identifies genes supported by GWAS only, transcriptomics only, or both.

Key final outputs:

- `MDD_GWAS_Transcriptomic_Master_Matrix.csv`
- `MDD_Integrated_Core_Gene_Evidence.csv`
- `MDD_GWAS_Transcriptomic_Convergent_Genes.csv`
- `MDD_GWAS_Transcriptomic_Integration_Manifest.json`

Final integrated disease-evidence universe:

- GWAS genes: **1,223**
- Transcriptomic genes: **809**
- Unique union: **2,003**
- Shared between both sources: **29**

The transcriptomic component is treated as disease-associated evidence and not as proof of genetic causality.

---

### Step 6. Construct the environmental chemical universe

Notebook:

`02_01_Create_Environmental_Chemical_Universe.ipynb`

Purpose:

- Constructs the chemical universe used for ToxCast/Tox21 integration.
- Standardizes chemical identifiers.
- Resolves available chemical identity information for downstream bioactivity processing.

This stage provides the chemical backbone used for chemical-target integration.

---

### Step 7. Integrate cytotoxicity and assay-quality information

Notebook:

`02_02_Integrate_Cytotoxicity_and_Assay_Quality.ipynb`

Purpose:

- Integrates ToxCast/Tox21 assay activity information.
- Applies assay-quality and cytotoxicity-aware filtering.
- Distinguishes reliable activity, reliable inactivity, and insufficiently resolved observations.
- Supports construction of target-specific labels.

The activity-label framework distinguishes:

- active observations;
- sufficiently tested inactive observations; and
- unresolved or ambiguous observations.

Unknown observations are not automatically treated as negatives.

---

### Step 8. Construct chemical-target modelling matrices

Notebook:

`07_02_Construct_Chemical_MDD_Gene_and_Pathway_Target_Matrices.ipynb`

Purpose:

- Maps disease-associated genes to ToxCast/Tox21 targets.
- Constructs chemical-by-target modelling matrices.
- Applies the final target-specific activity-label definitions.
- Identifies the MDD-associated molecular targets with sufficient modelling support.

Final supervised modelling set:

**13 molecular targets**

These targets are:

- CD40
- CD69
- CXCL11
- EGR1
- ESR1
- ESR2
- FGF2
- FOS
- NR1H3
- NR3C1
- NR4A2
- PAX6
- THRA

---

### Step 9. Prepare chemical structures and molecular features

Notebook:

`07_03_Prepare_Chemical_Structures_and_Molecular_Features.ipynb`

Purpose:

- Retrieves and standardizes chemical structures.
- Preserves stereochemical identity.
- Generates exact stereo-corrected structure representations.
- Calculates RDKit molecular descriptors.
- Generates chirality-aware Morgan ECFP4 fingerprints.
- Constructs molecular-feature row mappings.
- Generates structure-based leakage groups.

Final structure universe:

**4,984 exact stereo-corrected structures**

Molecular representations:

- 40 compact RDKit descriptors
- 2,048-bit chirality-aware Morgan ECFP4 binary fingerprints
- 2,048-dimensional Morgan ECFP4 count fingerprints

Important final files include:

- `Chemical_Stereo_Corrected_Exact_Structure_RDKit_Compact_Descriptors.csv`
- `Chemical_Stereo_Corrected_RDKit_Compact_Descriptor_Panel.csv`
- stereo-corrected exact-structure Morgan ECFP4 matrices
- molecular-feature row mapping
- stereo-family-aware leakage-block assignments

Earlier parent-structure representations should not be used for reproducing the reported modelling analyses.

---

### Step 10. Train and evaluate structure-based models

Notebook:

`07_04_Train_and_Evaluate_Structure_Based_MDD_Gene_Models.ipynb`

Purpose:

- Loads the final 4,984-structure modelling universe.
- Aligns target labels and molecular features.
- Uses stereo-family-aware grouped cross-validation.
- Compares descriptor-based and fingerprint-based model families.
- Evaluates target-specific model performance.
- Selects stable model/representation combinations.
- Performs explainability analysis.
- Generates manuscript-level performance and XAI summaries.

Final validation design:

- **2,559 stereo-family-aware leakage blocks**
- **5 repeated grouped partitions**
- **5 folds per repeat**
- no cross-fold leakage-block violations in the final audit

Primary performance metric:

**PR-AUC**

Supporting metrics may include:

- ROC-AUC
- balanced accuracy
- precision
- recall
- F1 score

Because positive-class prevalence differs substantially across targets, PR-AUC is interpreted together with the corresponding prevalence baseline.

---

## Final model interpretation

The reported cross-target mean PR-AUC values summarize heterogeneous target-specific classification problems.

They should not be interpreted as the performance of a single universal classifier.

The final models are intended for:

- target-specific chemical prioritization;
- comparative structure-bioactivity assessment; and
- hypothesis generation.

They are not intended to function as standalone toxicological decision systems.

---

## Explainability workflow

Primary XAI analysis is restricted to targets for which the same model/representation combination was selected across all five validation repeats.

Seven targets met this 5/5 stability criterion.

For cross-target comparison:

- feature contributions are normalized within each target;
- raw SHAP magnitudes from different model families are not directly averaged; and
- recurrent descriptors are interpreted at broader physicochemical levels.

SHAP results describe the behaviour of the fitted models within the analysed chemical space and should not be interpreted as direct evidence of biological causality or molecular mechanism.

---

## Final manuscript-level result files

Performance summaries are stored in:

`03_results/performance/`

Key files include:

- `FINAL_Per_Gene_PR_AUC_vs_Prevalence_Baseline.csv`
- `FINAL_XAI_Eligibility_and_Selected_Model_Per_Gene.csv`
- `FINAL_All_Core_Models_Consolidated_Comparison_Audit.json`

Explainability summaries are stored in:

`03_results/xai/`

Key files include:

- `FINAL_Seven_Primary_XAI_Genes_Explainability_Summary.csv`
- `FINAL_Seven_Primary_XAI_Genes_Consensus_Descriptor_Landscape.csv`
- `FINAL_Manuscript_Ready_Consensus_Descriptor_Interpretation.csv`

---

## Cross-validation audit files

The final validation records are stored in:

`01_data/cross_validation/`

These files document:

- stereo-family-aware block membership;
- block-level fold assignments;
- structure-level fold assignments;
- repeat diversity;
- fold-level target support;
- candidate partition auditing;
- class-support auditing;
- leakage-violation auditing; and
- final validation configuration.

Audit files are retained as part of the reproducibility record, including files documenting the absence of detected leakage violations in the final validation framework.

---

## Reproduction recommendations

For manuscript-level reproduction using the frozen inputs included in this repository, users are recommended to begin with:

`02_notebooks/07_05_Reproduce_Final_Manuscript_Results.ipynb`

This portable notebook uses the packaged modelling inputs, molecular features, and final stereo-family-aware grouped cross-validation assignments and provides the most direct route for reproducing the final modelling analyses.

For reconstruction of upstream analytical stages from source resources, the numbered notebooks may be executed in the order described above. Required third-party source data should be obtained from their original providers as documented in:

`05_documentation/EXTERNAL_DATA_SOURCES.md`

The exact archived repository version associated with the manuscript should be used for reproduction.

Earlier exploratory structure files, parent-structure representations, or pre-repair cross-validation assignments should not be substituted for the final stereo-corrected and stereo-family-aware files provided in the repository.

As an additional quality-control step, selected stages of the packaged workflow were independently re-executed using the frozen repository inputs and final grouped cross-validation framework. Regenerated outputs for the tested stages agreed with the corresponding original computational reference results. Further details are provided in:

`05_documentation/REPRODUCIBILITY_STATUS.md`

---

## Integrity checking

File paths, file sizes, and SHA256 checksums are recorded in:

`05_documentation/FILE_MANIFEST.csv`

These checksums can be used to verify file integrity after download or archival.
