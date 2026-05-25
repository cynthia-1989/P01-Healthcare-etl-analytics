# P01 ⭐ — Healthcare ETL Pipeline 🏥

## Overview

This project builds a healthcare ETL pipeline for cleaning, validating, transforming, and processing hospital operational data including patient records, appointment history, and billing information.

The pipeline loads raw healthcare data, validates data quality, fixes data issues, transforms healthcare records, and generates a clean processed dataset ready for analytics, machine learning, and downstream healthcare reporting.

---

## Table of Contents

1. [Project Brief](#project-brief)
2. [ETL Workflow](#etl-workflow)
3. [Input and Output](#input-and-output)
4. [Project Structure](#project-structure)
5. [Data Validation](#data-validation)
6. [Data Transformation](#data-transformation)
7. [Derived Healthcare Features](#derived-healthcare-features)
8. [Data Quality Checks](#data-quality-checks)
9. [Processed Dataset](#processed-dataset)
10. [Visualisations](#visualisations)
11. [How to Run](#how-to-run)
12. [Tests](#tests)
13. [Git Workflow](#git-workflow)

---

## Project Brief

**Company:** MedCore Analytics  
**Client:** St. Aurelius General Hospital  
**Role:** Data Engineer

The healthcare dataset includes records such as:

- Patient records
- Appointment history
- Billing transactions
- Doctor information
- Department records

The raw healthcare dataset contains:

- Missing values
- Duplicate records
- Invalid values
- Incorrect data types
- Inconsistent healthcare records

The project focuses on building a complete ETL pipeline that validates, transforms, and cleans healthcare operational data.

---

## ETL Workflow

### 1. Extract

Load the raw healthcare dataset from:

```text
data/raw/raw-data.csv
```

The dataset is generated from the SQL extraction project.

---

### 2. Validate

Validate the healthcare dataset before transformation.

Validation checks include:

- Missing values
- Duplicate rows
- Invalid numeric ranges
- Wrong data types
- Empty datasets
- Invalid billing values
- Invalid age values

Validation is handled by:

```text
DataValidator
```

---

### 3. Transform

Transform and clean the healthcare dataset.

Transformations include:

- Fill missing values
- Remove duplicate records
- Fix data types
- Add derived healthcare features
- Standardise healthcare records

Transformation is handled by:

```text
DataTransformer
```

---

### 4. Load

Save the processed healthcare dataset to:

```text
data/processed/processed-data.csv
```

The clean dataset is ready for:

- EDA
- Machine learning
- Healthcare analytics
- Reporting
- Forecasting

---

## Input and Output

### Input

```text
data/raw/raw-data.csv
```

### Outputs

```text
data/processed/processed-data.csv
reports/
```

---

## Project Structure

```text
P01-healthcare-etl/
│
├── data/
│   ├── raw/
│   │   └── raw-data.csv
│   │
│   └── processed/
│       └── processed-data.csv
│
├── reports/
│
├── src/
│   ├── validator.py
│   ├── transformer.py
│   ├── etl_pipeline.py
│   ├── query_runner.py
│   └── data_extractor.py
│
├── tests/
│   ├── test_validator.py
│   ├── test_transformer.py
│   └── test_pipeline.py
│
├── run.py
├── config.py
├── requirements.txt
└── README.md
```

---

## Data Validation

The `DataValidator` checks healthcare data quality before transformation.

Validation includes:

- Null value detection
- Duplicate row detection
- Invalid healthcare values
- Invalid billing amounts
- Invalid patient ages
- Invalid appointment values
- Incorrect data types

Validation outputs include:

- Warning logs
- Critical issue logs
- Dataset statistics
- Validation summaries

---

## Data Transformation

The `DataTransformer` cleans and standardises the healthcare dataset.

Transformation operations include:

- Filling missing values
- Removing duplicates
- Fixing data types
- Standardising healthcare categories
- Adding derived healthcare columns

The transformed dataset becomes analysis-ready.

---

## Derived Healthcare Features

The project generates additional healthcare analytics columns including:

```text
age_from_dob
bill_collection_rate
appointment_month
patient_risk_flag
billing_difference
```

Derived columns improve healthcare analysis and downstream modelling.

---

## Data Quality Checks

The pipeline validates healthcare data quality using checks such as:

- Null percentage analysis
- Duplicate analysis
- Numeric range validation
- Billing consistency checks
- Patient age validation
- Appointment integrity checks

Issues are classified as:

```text
WARNING
CRITICAL
```

---

## Processed Dataset

The final processed healthcare dataset includes:

- Clean patient records
- Clean appointment records
- Clean billing records
- Derived healthcare features
- Standardised data types

Final output file:

```text
data/processed/processed-data.csv
```

---

## Visualisations

The healthcare ETL project can generate visualisations including:

- Missing value charts
- Duplicate analysis charts
- Billing distribution charts
- Patient age distributions
- Department activity charts

Saved charts are stored in:

```text
reports/
```

---

## How to Run

Run the complete healthcare ETL pipeline:

```bash
python run.py
```

The pipeline performs:

1. Data extraction
2. Data validation
3. Data transformation
4. Derived feature generation
5. Processed dataset export

---

## Tests

Run unit tests using:

```bash
pytest tests/
```

Tests cover:

- Data validation
- Data transformation
- ETL pipeline execution
- Null handling
- Duplicate removal
- Data type correction
- Derived feature generation
- CSV generation

---

## Git Workflow

```bash
git status
git add .
git commit -m "feat: complete healthcare ETL pipeline"
git push
```

---

## Success Criteria Achieved

- DataValidator implemented
- DataTransformer implemented
- ETLPipeline implemented
- Validation checks completed
- Data transformation completed
- Derived healthcare features added
- processed-data.csv generated
- Unit tests completed
- Project pushed to GitHub

---