Task 1: Data Cleaning & Preprocessing

Project Overview
This project focuses on cleaning and preparing raw data for Machine Learning using Python. The Titanic dataset is used to perform different data preprocessing techniques.

Objective
To understand and implement data cleaning and preprocessing techniques, including:
- Handling missing values.
- Encoding categorical features.
- Normalizing and standardizing numerical features.
- Detecting and removing outliers.

Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

Dataset
Titanic Dataset

The dataset contains passenger information such as age, sex, passenger class, fare, and survival status.

Implementation

1. Data Exploration
- Loaded the Titanic dataset.
- Checked dataset shape, data types and missing values.
- Generated statistical summaries.

2. Missing Value Treatment
- Identified missing values.
- Visualized missing data using a heatmap.
- Removed columns with more than 50% missing values.
- Handled numerical missing values using median.
- Handled categorical missing values using mode.

3. Categorical Encoding
- Identified categorical features.
- Applied One-Hot Encoding using Pandas.

4. Feature Scaling
- Applied Min-Max Normalization.
- Applied Standardization using StandardScaler.

5. Outlier Detection and Removal
- Visualized outliers using boxplots.
- Detected outliers using the IQR method.
- Removed rows containing outliers in selected numerical columns.
- Compared boxplots before and after outlier removal.

Results
- Missing values were handled.
- Categorical features were converted into numerical values.
- Numerical features were scaled.
- Outliers were identified and treated.
- Generated a cleaned dataset.

Project Structure

Task-1-Data-Cleaning-Preprocessing/
│
├── dataset/
│   ├── Titanic-Dataset.csv
│   └── Titanic-Cleaned-Dataset.csv
│
├── outputs/
│   ├── missing_values.png
│   ├── boxplot_before.png
│   └── boxplot_after.png
│
├── Data_Cleaning_Preprocessing.ipynb
│
└── README.md

**Internship:** AI & ML Internship  
**Task:** Task 1 – Data Cleaning & Preprocessing  
**Dataset:** Titanic Dataset
