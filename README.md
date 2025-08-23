# UCI Heart Disease Dashboard

A multi-stage clinical dashboard analysing heart disease risk and demographic targeting using real-world patient data. Built in Excel using the Cleveland heart disease dataset from the UCI Machine Learning Repository, accessed via Kaggle.

This project simulates clinical reporting and decision support across four analytical stages:
1. **Demographic Overview** – Understand the patient population by age, sex, and location
2. **Risk Stratification** – Categorize patients into clinical risk tiers using scoring logic
3. **Blind Spot Analysis** – Identify borderline cases that may require urgent review
4. **Demographic Targeting** – Highlight key groups within the urgent review subset for follow-up

---

## Stage One: Demographic Overview

### 🔍 Steps Taken
- Aggregated patient data by age, sex, and location
- Created bar and pie charts to visualise distribution
- Highlighted dominant demographics and geographic spread

### 📊 Visualisation
![Demographic Overview](Demographic%20Overview.png)

### 💡 Insights
- Majority of patients are male and aged 55–74
- Cleveland is the most represented location

---

## Stage Two: Risk Stratification

### 🔍 Steps Taken
- Created scoring logic based on clinical variables (age, chest pain, cholesterol, etc.)
- Assigned patients to risk tiers: Susceptible, Borderline, Likely Disease
- Used filters and slicers to explore tier distribution

### 📊 Visualisation
![Risk Stratification](Risk%20Stratification.png)

### 💡 Insights
- Most patients fall into the Susceptible category
- Borderline cases represent a significant clinical gray zone

---

## Stage Three: Blind Spot Analysis

### 🔍 Steps Taken
- Isolated borderline cases for further review
- Flagged potential missed diagnoses using scoring thresholds
- Visualised proportion of urgent review cases

### 📊 Visualisation
![Blind Spot Analysis](Blind%20Spot%20Analysis.png)

### 💡 Insights
- 6.83% of borderline cases flagged for urgent review
- Highlights diagnostic uncertainty in mid-risk patients

---

## Stage Four: Demographic Targeting

### 🔍 Steps Taken
- Filtered urgent review cases by age, sex, and location
- Identified high-priority demographic groups
- Created targeted follow-up recommendations

### 📊 Visualisation
![Demographic Targeting](Demographic%20Targeting.png)

### 💡 Insights
- Males aged 55–74 in Cleveland and VA Long Beach are high-priority
- Enables targeted outreach and clinical follow-up

---

## Tools Used

- Excel (PivotTables, pivot charts, slicers and dashboards)
- UCI Heart Disease dataset
- Narrative design for clinical insight

## Author

**Doreen Olu Abara** – Junior Data Analyst transitioning from a clinical background, passionate about data-driven service improvement, dashboard design, and stakeholder reporting.

## Data Source

This dashboard uses the Cleveland heart disease dataset, originally donated to the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Heart+Disease) and accessed via [Kaggle](https://www.kaggle.com/datasets/cherngs/heart-disease-cleveland-uci).
