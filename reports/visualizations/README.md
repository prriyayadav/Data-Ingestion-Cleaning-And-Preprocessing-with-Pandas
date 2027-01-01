# Data Cleaning Visualizations

This directory contains visual summaries of the customer data cleaning and preprocessing workflow.

## 1. Data Quality Comparison

**File:** `data_quality_comparison.png`

Compares selected data quality checks recorded in the preprocessing notebook before and after cleaning.

| Metric | Before | After |
|---|---:|---:|
| Missing values | 34 | 1 |
| Invalid phone numbers | 1 | 0 |
| Cells with extra/leading/trailing spaces | 85 | 0 |
| Emails not lowercase | 0 | 0 |

The remaining missing values are in `phone` and its derived `area_code` field. The invalid phone number was set to missing rather than being reconstructed.

## 2. Memory Usage Comparison

**File:** `memory_usage_comparison.png`

Compares the dataset memory usage reported by the notebook:

| Stage | Memory usage |
|---|---:|
| Before preprocessing | 63.0 MB |
| After preprocessing | 57.7 MB |

The after-cleaning measurement includes the seven engineered feature columns.

## How the Images Were Generated

The charts were created with Python and Matplotlib using the audit and memory-usage results recorded in:

`notebooks/Data_Cleaning_Preprocessing.ipynb`

To regenerate or update the images, rerun the corresponding plotting code after updating the notebook's audit results.

## Notes

- These visualizations reflect the results recorded in the notebook.
- The data quality chart displays issue counts, not percentages.
- The memory comparison is based on the notebook's reported values and includes the engineered columns in the final dataset.

**Project:** Customer Data Cleaning & Preprocessing  
**Version:** 1.0.0  
**Last Updated:** January 2027
