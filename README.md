# Customer Data Cleaning & Preprocessing

\<p align="center">   \<strong>A Python & Pandas project focused on transforming raw customer data into a clean, consistent and analysis-ready dataset.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas)" />   \<img src="[https://img.shields.io/badge/NumPy-Data%20Processing-013243?logo=numpy](https://img.shields.io/badge/NumPy-Data%20Processing-013243?logo=numpy)" />   \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" />   \<img src="[https://img.shields.io/badge/Version-1.0-blue](https://img.shields.io/badge/Version-1.0-blue)" /> \</p>

---

## Overview

Raw datasets often contain missing values, inconsistent formatting, invalid entries and data quality issues that can affect further analysis.

This project demonstrates a complete data cleaning and preprocessing workflow using **Python and Pandas**.

The project works with a customer dataset containing approximately **51,000 records and 23 original columns**, transforming it into a structured dataset containing 30 columns.

The objective is to improve data quality, maintain consistency and prepare the dataset for further exploratory data analysis and machine learning applications.

## Project Objectives

- Identify and investigate data quality issues.
- Handle missing and invalid values.
- Standardize text and categorical information.
- Verify duplicate records and potential outliers.
- Improve data types and column consistency.
- Engineer additional useful features.
- Export and validate the cleaned dataset.

## Dataset Information

| Attribute        | Details             |
| ---------------- | ------------------- |
| Dataset type     | Customer Data       |
| Original records | 51,000              |
| Original columns | 23                  |
| Final columns    | 30                  |
| Original file    | `raw_dataset.csv`   |
| Processed file   | `clean_dataset.csv` |

## Data Cleaning Workflow

The following operations were performed:

**1. Data Inspection**

- Loaded and examined the original dataset.
- Checked dimensions, data types and column information.
- Identified missing values and potential inconsistencies.

**2. Missing & Invalid Values**

- Filled 34 missing `country_code` values using the corresponding country information (Namibia = `NA`).
- Converted 1 invalid phone number into a missing value.

**3. Text Standardization**

- Removed extra and stray spaces from 85 text cells.
- Converted email addresses to lowercase.

**4. Duplicate & Outlier Checks**

- Checked for duplicate records; none were found.
- Investigated coordinate values and retained valid observations.
- Preserved large street numbers because they represent identifiers rather than numerical measurements.

**5. Data Type Optimization**

- Converted `street_number` to text.
- Converted suitable low-cardinality columns to categorical data types.

**6. Feature Engineering**

Created 7 additional features:

| Feature           | Description                         |
| ----------------- | ----------------------------------- |
| `full_name`       | Combines first and last names       |
| `email_domain`    | Extracts the email domain           |
| `email_tld`       | Extracts the email top-level domain |
| `is_free_email`   | Identifies free email providers     |
| `area_code`       | Extracts the phone area code        |
| `has_valid_phone` | Indicates phone number validity     |
| `tz_region`       | Extracts the timezone region        |

## Before vs After Cleaning

| Data Quality Check      | Before | After |
| ----------------------- | -----: | ----: |
| Missing values          |     34 |     1 |
| Invalid phone numbers   |      1 |     0 |
| Cells with extra spaces |     85 |     0 |
| Number of columns       |     23 |    30 |

The preprocessing workflow reduced identified data quality issues and introduced seven additional analytical features.

## Repository Structure

```text
Customer-Data-Cleaning-Preprocessing/
│
├── data/
│   ├── raw/
│   │   └── raw_dataset.csv
│   │
│   └── processed/
│       └── clean_dataset.csv
│
├── notebooks/
│   └── Data_Cleaning_Preprocessing.ipynb
│
├── reports/
│   ├── visualizations/
│   └── cleaning_summary.md
│
├── docs/
│   ├── data_dictionary.md
│   └── data_source.md
│
├── README.md
├── requirements.txt
├── CHANGELOG.md
├── LICENSE
└── .gitignore
```

## Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Interactive analysis environment

## How to Run

1. Clone this repository.

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory.

```bash
cd Customer-Data-Cleaning-Preprocessing
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the notebook.

```bash
jupyter notebook notebooks/Data_Cleaning_Preprocessing.ipynb
```

5. Run the notebook cells to explore the preprocessing workflow.

## Important Note

When loading the cleaned dataset, use:

```python
pd.read_csv(
    "data/processed/clean_dataset.csv",
    keep_default_na=False,
    na_values=[""]
)
```

This prevents the Namibia country code `NA` from being incorrectly interpreted as a missing value by Pandas.

## Project Outcomes

- Developed a structured data cleaning workflow.
- Improved consistency across customer records.
- Handled missing and invalid information.
- Optimized data types.
- Created seven additional features.
- Generated a cleaned dataset ready for further analysis.

## Future Improvements

- Perform exploratory data analysis (EDA).
- Investigate customer distribution and demographic patterns.
- Develop customer segmentation using clustering algorithms.
- Build a customer analytics dashboard.

## Author

**Priya Yadav**


---

*If you find this project useful, consider giving the repository a star!*
