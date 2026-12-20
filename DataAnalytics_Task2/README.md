# Task 2: Exploratory Data Analysis on Titanic Dataset

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The objective was to explore passenger information, clean missing data, generate statistical summaries, identify patterns, and visualize relationships between different variables.

## Dataset

**Source:** [Titanic: Machine Learning from Disaster – Kaggle](https://www.kaggle.com/competitions/titanic/data)

- Total records: 891 passengers
- Total original columns: 12

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Tasks Performed

1. Imported the required Python libraries.
2. Loaded and explored the Titanic dataset.
3. Examined data types and missing values.
4. Visualized missing data using a heatmap.
5. Handled missing values using median and mode imputation.
6. Removed the Cabin column due to extensive missing data.
7. Converted appropriate columns into categorical data types.
8. Generated descriptive statistical summaries.
9. Created a FamilySize feature.
10. Analyzed survival rates by gender, passenger class, and embarkation port.
11. Explored age distribution and family size patterns.
12. Created bar plots, histograms, and correlation heatmaps.

## Data Cleaning

The original dataset contained missing values:

- Age: 177 missing values
- Cabin: 687 missing values
- Embarked: 2 missing values

The missing Age values were replaced with the median, missing Embarked values were replaced with the mode, and the Cabin column was removed.

After cleaning, the remaining dataset contained no missing values.

## Key Findings

- Overall survival rate: 38.38%.
- Female survival rate: 74.20%.
- Male survival rate: 18.89%.
- First-class survival rate: 62.96%.
- Second-class survival rate: 47.28%.
- Third-class survival rate: 24.24%.
- Cherbourg had the highest observed survival rate among embarkation ports at 55.36%.
- Survival outcomes varied across different family sizes.

## Conclusion

The analysis revealed that gender and passenger class were strongly associated with survival outcomes. Female and first-class passengers had considerably higher survival rates than their respective comparison groups.

The project provided practical experience in data cleaning, statistical analysis, feature creation, and data visualization using Python libraries.

## Project Files

- `Titanic_EDA_Task2.ipynb` – Complete Python analysis.
- `Titanic_Cleaned.csv` – Cleaned dataset.
- `visualizations/` – Project graphs and visualizations.

## Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis (EDA).
- Handling missing values.
- Understanding data types.
- Descriptive statistics.
- Group-based data analysis.
- Data visualization.
- Identifying patterns and correlations.
