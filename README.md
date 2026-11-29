# UCI Heart Disease Analytical Dashboard

## Project Overview

This project explores the UCI Heart Disease dataset through an Excel-based analytical dashboard focused on **data quality, analytical segmentation, dashboard design, and transparent interpretation**.

The dataset contains **920 records** from four contributing source sites: Cleveland, Hungary, Switzerland, and VA Long Beach.

The project initially began as a segmentation exercise. During validation, however, I found that only **299 records contained all six inputs required by the project-defined scoring framework**. Rather than allowing missing values to reduce analytical scores, I redesigned the workflow to separate descriptive analysis of the full dataset from scoring of complete records.

The result is a four-stage analytical case study covering **dataset profiling → data-quality assessment → analytical segmentation → priority review**.

> **Important:** This is a portfolio analytics simulation. The scoring framework and analytical tiers are project-defined, have not been clinically validated, and must not be used for clinical decision-making.


## Project Objectives

The project aims to:

1. Profile the demographic and source-site composition of the dataset.
2. Assess data completeness and determine which records can support the analytical scoring framework.
3. Apply a transparent, project-defined segmentation method to complete records.
4. Communicate findings, uncertainty, and methodological limitations through a stakeholder-focused Excel dashboard.

## Dataset

The workbook contains **920 records** across four contributing source sites:

- Cleveland: 304
- Hungary: 293
- Switzerland: 123
- VA Long Beach: 200

The analysis includes demographic and clinical variables such as:

- Age
- Sex
- Chest-pain type
- Resting blood pressure
- Cholesterol
- Fasting blood sugar
- ECG results
- Maximum heart rate
- Exercise-induced angina
- ST depression (`oldpeak`)
- Number of major vessels (`ca`)
- Thal classification
- Source disease label

The source-site field represents the **contributing database/site**, not the patient's place of residence.

## Data Source

This project uses the UCI Heart Disease dataset, which contains records from four contributing databases: Cleveland, Hungary, Switzerland, and VA Long Beach.

The source data was used for educational portfolio analysis. Source-site labels identify the contributing database and are not treated as patient residence.

Official Source: [UCI Machine Learning Repository – Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease)

## Stage One: Dataset & Demographic Overview

### Steps Taken

- Profiled all 920 records before applying the analytical scoring framework.
- Grouped records into age bands to understand the demographic distribution.
- Reviewed representation across the four contributing source sites: Cleveland, Hungary, Switzerland, and VA Long Beach.
- Kept this descriptive analysis separate from the scoring analysis so records with incomplete clinical variables could still contribute to the overall dataset profile.

### Visualisation

Both visualisations describe the **full dataset (n = 920)**.

![Stage One - Dataset and Demographic Overview](stage-1-demographic-overview.png)

### Key Insights

- The largest age group was **55–64 (37.5%)**, followed by **45–54 (32.0%)**.
- Records aged **35–44 accounted for 17.1%**, while older and younger age groups represented smaller proportions of the dataset.
- Cleveland contributed **33.0%** of records and Hungary **31.8%**, making them the two largest contributing source sites.
- VA Long Beach accounted for **21.7%**, while Switzerland contributed **13.4%**.
- These results describe **dataset composition only** and should not be interpreted as differences in heart-disease risk between demographic groups or source sites.

## Stage Two: Data Quality & Scoring Readiness

### Steps Taken

- Reviewed the completeness of the variables required by the project-defined analytical scoring framework.
- Assessed whether each record contained values for all six scoring inputs: age, chest-pain type, cholesterol, `oldpeak`, number of major vessels (`ca`), and `thal`.
- Treated cholesterol values of `0` as not-measured placeholders for scoring purposes.
- Standardised inconsistent `thal` terminology before applying the scoring logic.
- Classified records with missing required scoring inputs as **Insufficient Data** rather than allowing missing values to contribute zero points to the analytical score.
- Retained incomplete records for descriptive analysis while excluding them from analytical-tier calculations.

### Visualisation

The visualisation shows scoring readiness across the **full dataset (n = 920)**.

![Scoring data completeness](stage-2-data-completeness.png)

### Key Insights

- **299 records (32.5%)** contained all six inputs required by the project-defined scoring framework.
- **621 records (67.5%)** had insufficient data for complete scoring.
- This meant that fewer than one-third of records could be included in the analytical-tier analysis using the defined completeness criteria.
- Incomplete records remained valuable for describing overall dataset composition but were excluded from analytical-tier calculations.
- The high proportion of incomplete records became a central finding of the project, demonstrating how **data completeness directly affects the scope and interpretation of downstream analysis**.

## Project-Defined Analytical Scoring

Six variables are used in the analytical scoring framework:

- Age
- Chest-pain type
- Cholesterol
- ST depression (`oldpeak`)
- Number of major vessels (`ca`)
- Thal classification

The resulting score is grouped into three analytical tiers:

- **Lower analytical tier:** score below 8
- **Intermediate analytical tier:** score 8–11
- **Higher analytical tier:** score 12 or above

These thresholds were created for analytical exploration and dashboard segmentation. They are **not validated clinical risk thresholds**.

## Stage Three: Analytical Tier Segmentation

### Steps Taken

- Applied the project-defined scoring framework only to records containing all six required scoring inputs.
- Calculated a combined analytical score using age, chest-pain type, cholesterol, `oldpeak`, number of major vessels (`ca`), and `thal`.
- Segmented complete records into Lower, Intermediate, and Higher analytical tiers using the documented project thresholds.
- Kept the analytical tiers separate from the source disease label so that the project score could be evaluated as an analytical framework rather than presented as a clinical diagnosis.

### Visualisation

This visualisation includes only records complete for the six scoring inputs **(n = 299)**.

![Stage Three analytical tier distribution](stage-3-analytical-tiers.png)

### Key Insights

- **166 records (55.5%)** were classified in the Lower analytical tier.
- **92 records (30.8%)** were classified in the Intermediate analytical tier.
- **41 records (13.7%)** were classified in the Higher analytical tier.
- The Intermediate and Higher tiers together represented a substantial proportion of the scoreable subset, providing the basis for further analytical review in Stage Four.
- **297 of the 299 complete records came from Cleveland**, meaning the analytical-tier distribution should be interpreted primarily as a finding from the complete Cleveland subset rather than as a balanced comparison across all four contributing source sites.



## Stage Four: Priority-Review Analysis

### Steps Taken

- Focused the review on records complete for all six scoring inputs.
- Examined records within the Intermediate analytical tier for disagreement between the project-defined analytical score and the source disease label.
- Applied a transparent priority-review rule to records where:
  - the analytical tier was Intermediate;
  - the analytical score was greater than 8; and
  - the source disease label was `No`.
- Used the flag to identify records warranting further **analytical review**, rather than treating disagreement as evidence of a clinical error or missed diagnosis.

### Visualisation

This visualisation includes only records complete for the six scoring inputs **(n = 299)**.

![Priority-Review Analysis](stage-4-priority-review.png)

### Key Insights

- **12 records (4.0%)** met the project-defined priority-review criteria.
- **287 records (96.0%)** were not flagged by this rule.
- A priority-review flag indicates a disagreement between the project-defined analytical framework and the source disease label under the stated criteria.
- The flag does **not** indicate that a diagnosis was incorrect, missed, or should be changed.
- The analysis demonstrates how transparent rule-based logic can be used to identify records for further investigation while keeping the distinction between **analytical review and clinical judgement** explicit.

## Final Dashboard Overview

The completed dashboard brings the four analytical stages together in a single stakeholder-focused view:

- **Dataset context:** age-band and contributing source-site distributions across all 920 records.
- **Data quality:** 299 records complete for scoring and 621 classified as Insufficient Data.
- **Analytical segmentation:** Lower, Intermediate, and Higher project-defined analytical tiers across the complete-record subset.
- **Priority review:** 12 records meeting the transparent project-defined review criteria.

The dashboard deliberately displays the denominator and scope of each analysis so that descriptive findings from the full dataset are not confused with analytical-tier findings from the smaller complete-record subset.

![Final UCI Heart Disease Analytical Dashboard](final-uci-heart-disease-dashboard.png)

## Key Limitations

- Only **299 of 920 records** met the completeness criteria for the six-variable analytical scoring framework.
- **297 of the 299 complete records came from Cleveland**, so analytical-tier findings primarily represent the complete Cleveland subset.
- Source-site labels identify the contributing database or site and should not be interpreted as patient residence.
- The scoring framework and thresholds are project-defined and have not been clinically validated.
- Priority-review flags indicate analytical disagreement under the project rules, not evidence of a missed or incorrect diagnosis.

## Tools & Techniques

**Microsoft Excel**

- Data cleaning and validation
- Structured tables
- Conditional scoring logic
- Data-quality flags
- `COUNTIFS` and summary calculations
- Percentage-based reporting
- Dashboard design and data visualisation
- Analytical documentation and audit logging

## What I Learned

This project reinforced an important lesson: **a technically successful calculation is not necessarily a reliable analytical conclusion**.

Initial scoring produced results across the full dataset, but further review showed that many records were missing variables required by the scoring framework.

Revisiting the methodology led to:

- Stricter completeness criteria.
- Clearer separation between source data and analytical assumptions.
- More cautious analytical terminology.
- Explicit documentation of limitations.
- A dashboard that communicates both findings and uncertainty.

The project therefore demonstrates not only Excel dashboard development but also **data-quality review, critical analytical reasoning, validation, and responsible interpretation**.

## Disclaimer

This project is an educational data-analytics portfolio exercise.

The project-defined scoring framework has not been clinically validated and should not be used for diagnosis, treatment, patient triage, or other clinical decisions.

## Author

**Doreen Olu Abara**

Junior Data Analyst with a clinical healthcare background and an interest in healthcare analytics, data quality, dashboard design, and stakeholder-focused reporting.
