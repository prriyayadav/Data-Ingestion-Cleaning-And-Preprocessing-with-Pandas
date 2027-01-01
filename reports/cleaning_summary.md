# Data Cleaning & Preprocessing Report

## 1. Project Overview

This report documents the data quality assessment, cleaning operations, preprocessing decisions and validation results performed on the customer dataset using Python and Pandas.

The objective was to identify inconsistencies, handle missing and invalid values, standardize data formats, optimize data types and engineer additional features to produce an analysis-ready dataset.

## 2. Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Customer Segmentation |
| Original records | 51,000 |
| Original columns | 23 |
| Final records | 51,000 |
| Final columns | 30 |
| Features engineered | 7 |
| File format | CSV |
| Tools | Python, Pandas, NumPy |

## 3. Initial Data Quality Assessment

The raw dataset was inspected for missing values, duplicate records, inconsistent text, invalid phone numbers and geographical coordinate issues.

### Initial Audit Results

| Quality Check | Before Cleaning |
|---|---:|
| Total missing values | 34 |
| Duplicate rows | 0 |
| Duplicate emails | 0 |
| Cells with extra or inconsistent spaces | 85 |
| Invalid phone numbers | 1 |
| Emails not lowercase | 0 |
| Invalid latitude/longitude values | 0 |

### Identified Issues

**Missing country codes**

- 34 records had missing `country_code` values.
- All 34 records belonged to Namibia.
- The missing values were resolved using the corresponding country code `NA`.

**Invalid phone number**

- One phone number, `-247-7524`, did not follow the expected `XXX-XXX-XXXX` format.
- The value could not be reliably repaired.
- It was converted to a missing value rather than inventing information.

**Inconsistent text formatting**

- 85 text cells contained extra, leading, trailing or repeated spaces.
- Text values were standardized by removing unnecessary whitespace.
- Email addresses were converted to lowercase.

## 4. Cleaning Operations Performed

| Operation | Method | Result |
|---|---|---|
| Text standardization | Trimmed and collapsed repeated whitespace | 85 cells standardized |
| Email normalization | Converted emails to lowercase | Consistent formatting |
| Missing country codes | Country-to-code mapping | 34 values filled |
| Phone validation | Regular expression validation | 1 invalid value identified |
| Duplicate checking | Duplicate row and email checks | No duplicates found |
| Coordinate validation | Geographic range checks | All coordinates valid |
| Data type optimization | String and categorical conversion | Improved data representation |

## 5. Outlier Investigation

An Interquartile Range (IQR) check was performed on `street_number`.

- 8,496 values were flagged by the IQR method.
- Values ranged from 0 to 99,997.
- These values represent street or building identifiers rather than measurable quantities.

**Decision:** The flagged values were retained because unusually large street numbers can represent legitimate addresses. Applying statistical outlier removal or capping would potentially corrupt address information.

Latitude and longitude values were also checked and all observations were within their valid geographical ranges.

## 6. Data Type Optimization

Selected columns were converted to more appropriate data types.

- `street_number` was converted to string because it represents an identifier.
- Low-cardinality columns such as `title`, `gender`, `country`, `country_code`, `street_suffix`, `department` and `language` were converted to categorical types.
- Latitude and longitude were maintained as 64-bit floating-point values.

## 7. Feature Engineering

Seven additional features were created.

| New Feature | Description |
|---|---|
| `full_name` | Combines first and last names |
| `email_domain` | Extracts the email domain |
| `email_tld` | Extracts the top-level email domain |
| `is_free_email` | Identifies commonly used free email providers |
| `area_code` | Extracts the phone area code |
| `has_valid_phone` | Indicates whether a valid phone number is available |
| `tz_region` | Extracts the broad timezone region |

These features provide additional information for potential customer analysis and segmentation.

## 8. Before vs After Comparison

| Quality Metric | Before | After |
|---|---:|---:|
| Total missing values | 34 | 1 |
| Duplicate rows | 0 | 0 |
| Duplicate emails | 0 | 0 |
| Inconsistent text cells | 85 | 0 |
| Invalid phone numbers | 1 | 0 |
| Non-lowercase emails | 0 | 0 |
| Invalid coordinates | 0 | 0 |
| Number of columns | 23 | 30 |
| Number of records | 51,000 | 51,000 |

### Final Missing Values

Two columns contain one missing value each:

- `phone`: 1 missing value.
- `area_code`: 1 missing value.

The missing area code results from the invalid phone number that was intentionally set to missing.

## 9. Memory Usage Comparison

| Dataset | Memory Usage |
|---|---:|
| Before preprocessing | 63.0 MB |
| After preprocessing | 57.7 MB |

The cleaned dataset uses approximately 5.3 MB less memory despite containing seven additional engineered features.

This improvement is associated with the selected data type optimizations.

## 10. Validation Results

The following consistency checks were performed:

- Country and country code relationships were checked for one-to-one consistency.
- Email addresses were checked against a basic email format pattern.
- Email addresses were verified as unique.
- IP addresses were checked against a basic IPv4 format pattern.
- Geographic coordinates were validated.
- The exported CSV was reloaded and checked for shape and column consistency.
- Namibia's country code `NA` was verified after export.

All implemented assertions passed.

## 11. Final Outcome

The preprocessing workflow successfully transformed the original 51,000 × 23 dataset into a 51,000 × 30 dataset.

Key outcomes:

- Resolved 34 missing country codes.
- Identified and handled one invalid phone number.
- Standardized 85 inconsistent text cells.
- Verified the absence of duplicate rows and duplicate emails.
- Optimized selected data types.
- Engineered seven additional features.
- Reduced memory usage from 63.0 MB to 57.7 MB.
- Exported and validated the cleaned dataset.

## 12. Conclusion

This project demonstrates a structured approach to customer data cleaning and preprocessing using Python and Pandas.

The resulting dataset has improved consistency, validated fields and additional engineered features. It can serve as a starting point for further exploratory data analysis and customer segmentation.

---

**Project:** Customer Data Cleaning & Preprocessing  
**Version:** 1.0.0  
**Report Date:** 1 January 2027  
**Environment:** Python, Pandas, NumPy, Matplotlib, Jupyter Notebook
