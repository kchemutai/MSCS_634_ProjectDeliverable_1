# MSCS 634 – Project Deliverable 1

## Data Collection, Cleaning, and Exploration

**Student:** Kevin Chemutai  
**Course:** MSCS-634 Advanced Big Data and Data Mining  
**Semester:** Spring 2026

---

# Project Overview

This project focuses on the early stages of the data mining process, including data collection, cleaning, and exploratory data analysis (EDA). The objective of this deliverable is to prepare a dataset for future modeling tasks such as regression, classification, clustering, and association rule mining.

The Adult Census Income dataset was selected for this project because it contains a large number of records, multiple demographic attributes, and both categorical and numerical features suitable for data mining tasks.

---

# Dataset Description

**Dataset Name:** Adult Census Income Dataset

**Source:**  
UCI Machine Learning Repository  
https://archive.ics.uci.edu/ml/datasets/adult

**Dataset Characteristics**

| Feature    | Description                     |
| ---------- | ------------------------------- |
| Records    | 32,561                          |
| Attributes | 14 features + 1 target variable |
| Type       | Mixed (Numerical + Categorical) |

### Features

- Age
- Workclass
- Final Weight (fnlwgt)
- Education
- Education Number
- Marital Status
- Occupation
- Relationship
- Race
- Sex
- Capital Gain
- Capital Loss
- Hours per Week
- Native Country
- Income (Target Variable)

The target variable **Income** indicates whether an individual earns **>50K or ≤50K annually**.

---

# Data Cleaning Process

Several preprocessing steps were applied to ensure the dataset was suitable for analysis.

### 1. Handling Missing Values

Missing values in the dataset were originally represented by `"?"`. These were replaced with `NaN` values and handled using imputation techniques.

- Categorical features were filled using the **mode (most frequent value)**.
- Numerical features were filled using the **median** to avoid the influence of outliers.

### 2. Removing Inconsistent Formatting

Some categorical values contained leading whitespace characters. These were removed using string trimming functions to ensure consistent formatting.

### 3. Converting Data Types

Numeric attributes such as:

- age
- fnlwgt
- education_num
- capital_gain
- capital_loss
- hours_per_week

were explicitly converted to numeric types to allow proper statistical analysis.

### 4. Removing Duplicate Records

Duplicate entries were identified and removed to maintain dataset integrity.

---

# Exploratory Data Analysis (EDA)

Several visualizations were used to better understand the dataset.

### Age Distribution

The age distribution indicates that most individuals fall between **25 and 50 years old**, with fewer individuals above age 60.

### Income Distribution

The dataset is **imbalanced**, with significantly more individuals earning **≤50K** compared to those earning **>50K**.

### Education vs Income

Higher education levels such as **Bachelors, Masters, and Doctorate** show a higher proportion of individuals earning more than 50K.

### Hours Worked vs Income

Individuals earning more than 50K tend to work slightly more hours per week, though there is still overlap between income groups.

### Correlation Analysis

A correlation matrix was generated for numeric variables. Some moderate relationships were observed between:

- education_num and income-related indicators
- capital_gain and income

These relationships suggest that education and financial factors influence income outcomes.

---

# Key Insights

1. Education level plays an important role in determining income levels.
2. Individuals working more hours per week generally have higher earnings.
3. Capital gains are strongly associated with higher income categories.
4. The dataset is imbalanced, which will be important to consider when building classification models in later deliverables.

---

# Challenges Encountered

During the preprocessing stage, several challenges were encountered:

- Missing values represented as `"?"` required conversion before imputation.
- Some numeric columns were incorrectly interpreted as string data types.
- Leading whitespace characters caused inconsistent categorical values.
- Pandas chained assignment warnings required updated code practices.

These issues were resolved through careful data cleaning and explicit type conversions.

---

# Repository Structure

MSCS_634_ProjectDeliverable_1
│
├── notebooks
│ └── data_cleaning_EDA.ipynb
│
├── data
│ └── clean_adult_dataset.csv
│
├── screenshots
│ ├── dataset_info.png
│ ├── missing_values.png
│ ├── age_distribution.png
│ ├── income_distribution.png
│ ├── correlation_matrix.png
│
├── README.md
└── .gitignore

---

# Next Steps

In Deliverable 2, regression models will be developed to predict income outcomes using engineered features and model evaluation techniques such as:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared

The insights gained from the exploratory analysis will guide feature selection and model design.

---
