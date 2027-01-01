# Data Source & Attribution

## Overview

This project uses a customer dataset for demonstrating data cleaning, preprocessing, data quality assessment and feature engineering using Python and Pandas.

The dataset contains customer-related information, including personal attributes, contact details, geographical information and professional details.

## Dataset Files

Two CSV files are maintained in this repository.

### 1. Raw Dataset

**File:** `data/raw/raw_dataset.csv`

The original input file used for the preprocessing workflow.

| Attribute | Details |
|---|---|
| Format | CSV |
| Records | 51,510 |
| Columns | 30 |
| Purpose | Input dataset for preprocessing |

### 2. Cleaned Dataset

**File:** `data/processed/clean_dataset.csv`

The output dataset generated after data cleaning, validation and preprocessing.

| Attribute | Details |
|---|---|
| Format | CSV |
| Records | 51,000 |
| Columns | 30 |
| Purpose | Cleaned dataset for further analysis |

## Dataset Contents

The dataset includes:

- Personal information
- Email and phone information
- Geographical and location information
- Professional and educational information
- IP address information
- Additional engineered features

## Preprocessing Performed

The following operations are documented as part of the project workflow:

1. Data inspection and quality assessment.
2. Identification and handling of missing values.
3. Removal of duplicate records.
4. Standardization of inconsistent text.
5. Validation of phone numbers.
6. Data type optimization.
7. Feature engineering.
8. Export of the cleaned dataset.

## Dataset Provenance

The original publisher, source URL, publication date and original dataset license have not yet been independently documented in this repository.

These details should be added once the original dataset source has been confirmed.

| Metadata | Information |
|---|---|
| Dataset publisher | To be confirmed |
| Original source URL | To be added |
| Publication date | To be confirmed |
| Original license | To be confirmed |
| File format | CSV |

## Attribution & Usage

The original dataset's licensing and attribution requirements must be verified before redistribution or reuse.

This repository documents the preprocessing workflow and the resulting dataset. It does not claim ownership of the original source data.

## Data Limitations

- The accuracy of the original customer information has not been independently verified.
- Missing information may remain in selected fields.
- Derived features depend on the quality of their source columns.
- The dataset should not be treated as verified customer or identity information.

## Reproducibility

The preprocessing workflow is documented in:

`notebooks/Data_Cleaning_Preprocessing.ipynb`

The notebook provides the code and steps used to inspect, clean, transform and export the dataset.

---

**Last Updated:** January 2027

**Project:** Customer Data Cleaning & Preprocessing
