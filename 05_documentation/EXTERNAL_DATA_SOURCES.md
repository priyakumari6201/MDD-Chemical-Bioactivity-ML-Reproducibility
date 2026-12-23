# External Data Sources

## Purpose

This document identifies the principal external data sources used to construct
the processed datasets contained in this reproducibility package.

The repository provides processed analysis-ready files and computational
notebooks. It does not redistribute complete copies of all original
third-party databases.

Users wishing to reconstruct the workflow from the original sources should
obtain the corresponding source datasets from the original providers and
follow the processing notebooks supplied in this repository.

---

## 1. Major depressive disorder GWAS evidence

### Source

Meng et al. (2024)

### Role in this study

The selected genome-wide association study was used as the primary genetic
evidence source for MDD-associated genes.

The processed GWAS evidence retained in this repository contains:

- 1,223 prioritized genes;
- gene identifiers;
- prioritization evidence;
- supporting evidence provenance.

### Processed repository file

`01_data/disease_evidence/MDD_Primary_GWAS_All_Prioritised_Genes.csv`

### Processing notebooks

- `01_02_Register_Primary_MDD_GWAS.ipynb`
- `01_03_Audit_MDD_GWAS_Gene_Prioritization.ipynb`
- `01_04_Create_Primary_MDD_GWAS_Gene_Set.ipynb`

Users should consult the original publication and associated public resources
for the primary GWAS data and access conditions.

---

## 2. MDD brain transcriptomic evidence

### Source

Goes et al. (2025)

### Role in this study

The brain transcriptomic study was used as the primary transcriptomic
disease-evidence source.

The final processed transcriptomic evidence contains 809 unique significant
genes after identifier harmonization.

### Processed repository file

`01_data/disease_evidence/MDD_Primary_Transcriptomic_All_Significant_Genes.csv`

### Processing notebook

`01_05_Register_MDD_Transcriptomic_Evidence.ipynb`

Transcriptomic association is treated as disease-associated evidence and not
as proof of genetic causality.

Users should consult the original publication and associated data repository
for primary expression data and access conditions.

---

## 3. Integrated MDD disease-evidence set

The GWAS and transcriptomic evidence were integrated while preserving evidence
provenance.

Final integrated counts:

- GWAS-prioritized genes: 1,223
- transcriptomic genes: 809
- unique union: 2,003
- genes represented in both sources: 29

### Processed repository files

- `MDD_GWAS_Transcriptomic_Master_Matrix.csv`
- `MDD_Integrated_Core_Gene_Evidence.csv`
- `MDD_GWAS_Transcriptomic_Convergent_Genes.csv`
- `MDD_GWAS_Transcriptomic_Integration_Manifest.json`

### Processing notebook

`01_07_Integrate_GWAS_and_Transcriptomic_MDD_Evidence.ipynb`

---

## 4. ToxCast/Tox21 bioactivity data

### Source

United States Environmental Protection Agency ToxCast/Tox21 public chemical
bioactivity resources.

### Role in this study

ToxCast/Tox21 records were used to:

- identify assays linked to MDD-associated molecular targets;
- construct the environmental chemical universe;
- derive target-specific chemical bioactivity labels;
- incorporate assay-quality and cytotoxicity-related information;
- distinguish active, reliably inactive, and unresolved observations.

### Processing notebooks

- `02_01_Create_Environmental_Chemical_Universe.ipynb`
- `02_02_Integrate_Cytotoxicity_and_Assay_Quality.ipynb`
- `07_02_Construct_Chemical_MDD_Gene_and_Pathway_Target_Matrices.ipynb`

### Important note

The complete raw ToxCast/Tox21 database is not redistributed in this
repository.

Users reproducing the workflow from source should retrieve the relevant
records from the official public resource and follow the processing logic in
the supplied notebooks.

---

## 5. Chemical structure information

Chemical identifiers and molecular structures were standardized before feature
generation.

The final modelling universe contains 4,984 stereo-corrected exact chemical
structures.

Structure processing included preservation of stereochemical identity and
construction of exact isomeric structure groups.

### Processing notebook

`07_03_Prepare_Chemical_Structures_and_Molecular_Features.ipynb`

### Derived repository files

- final modelling master table;
- stereo-corrected RDKit descriptor matrix;
- chirality-aware Morgan ECFP4 matrices;
- molecular-feature row mapping;
- stereo-family-aware leakage-block assignments.

---

## 6. RDKit-derived molecular features

RDKit was used to derive molecular representations from the standardized
chemical structures.

Representations used in the final workflow include:

- 40 compact molecular descriptors;
- 2,048-bit chirality-aware Morgan ECFP4 binary fingerprints;
- 2,048-dimensional Morgan ECFP4 count fingerprints.

These feature matrices are derived data and are included in the repository.

---

## 7. Data redistribution and provenance

Processed and derived files necessary to inspect and reproduce the reported
analyses are included in this repository.

Raw third-party data remain subject to the licensing, citation, access, and
redistribution conditions of their original providers.

For archival publication, users should cite both:

1. the associated manuscript/repository record; and
2. the original external data sources used to construct the processed files.

---

## 8. Versioning

The archived repository version associated with the manuscript should be used
for exact reproduction.

The larger working project may contain exploratory, superseded, or
post-manuscript files that are not part of the reported analysis.
