# Data Dictionary

## Overview

This document describes the columns available in the Customer Data Cleaning & Preprocessing dataset.

The dataset contains customer information, contact details, geographical attributes, professional information and additional features created during preprocessing.

**Dataset schema:** 30 columns

## Column Descriptions

### 1. Personal Information

| Column | Description | Data Type |
|---|---|---|
| `first_name` | Customer's first name | String |
| `last_name` | Customer's last name | String |
| `title` | Customer's title or honorific | String |
| `gender` | Customer's recorded gender | String |
| `full_name` | Combined first and last name | String |

### 2. Contact Information

| Column | Description | Data Type |
|---|---|---|
| `email` | Customer's email address | String |
| `phone` | Customer's phone number | String |
| `email_domain` | Domain extracted from email address | String |
| `email_tld` | Top-level domain extracted from email | String |
| `is_free_email` | Indicates whether the email uses a free email provider | Boolean |
| `area_code` | Extracted telephone area code | Numeric |

### 3. Geographical Information

| Column | Description | Data Type |
|---|---|---|
| `city` | Customer's city | String |
| `country` | Customer's country | String |
| `country_code` | Country identification code | String |
| `latitude` | Geographic latitude coordinate | Float |
| `longitude` | Geographic longitude coordinate | Float |
| `street_address` | Customer's street address | String |
| `street_name` | Name of the street | String |
| `street_number` | Street or building number | String |
| `street_suffix` | Street type, such as Road or Street | String |
| `time_zone` | Customer's timezone | String |
| `tz_region` | Broad timezone region extracted from timezone | String |

### 4. Professional Information

| Column | Description | Data Type |
|---|---|---|
| `company_name` | Name of the associated company | String |
| `department` | Customer's professional department | String |
| `job_title` | Customer's professional job title | String |
| `university` | Associated university or educational institution | String |
| `linkedin_skill` | Recorded professional skill | String |

### 5. Technical Information

| Column | Description | Data Type |
|---|---|---|
| `ip_address` | Internet Protocol address associated with the record | String |

### 6. Data Validation Features

| Column | Description | Data Type |
|---|---|---|
| `has_valid_phone` | Boolean indicator of phone number validity | Boolean |

## Data Type Notes

- String columns contain textual information and identifiers.
- `latitude` and `longitude` are floating-point numerical values.
- `area_code` is stored numerically in the inspected CSV.
- Boolean columns contain True/False values.
- `street_number` is treated as text in the intended cleaned dataset to preserve its identifier-like meaning.

## Important Notes

- Missing values may exist in selected fields.
- The country code `NA` represents Namibia and should not automatically be interpreted as a missing value.
- Engineered features are derived from existing dataset columns.
- Column descriptions explain the intended meaning of each field and do not establish independent verification of the underlying customer information.

---

**Last Updated:** January 2027

**Project:** Customer Data Cleaning & Preprocessing
