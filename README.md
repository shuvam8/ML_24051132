# Wine Dataset – Data Cleaning and Exploratory Data Analysis

## About the Project

This project focuses on data cleaning, preprocessing, and Exploratory Data Analysis (EDA) using Python.

The Wine Dataset is analyzed to understand the distribution of different wine features, identify outliers, examine correlations, and visualize relationships between variables.

## Dataset Information

- **Dataset:** Wine Dataset
- **Total Features:** 13
- **Target Column:** Class
- **File Format:** CSV
- **Output File:** `wine_cleaned.csv`

### Features
1. Alcohol
2. Malic Acid
3. Ash
4. Alcalinity of Ash
5. Magnesium
6. Total Phenols
7. Flavanoids
8. Nonflavanoid Phenols
9. Proanthocyanins
10. Color Intensity
11. Hue
12. OD280/OD315
13. Proline

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Project Workflow

### 1. Data Loading
- Imported the Wine Dataset using Pandas.
- Assigned appropriate column names.

### 2. Data Understanding
- Examined dataset shape and structure.
- Checked data types.
- Generated descriptive statistics.

### 3. Data Cleaning
- Checked missing values.
- Identified duplicate records.
- Converted the Class column into categorical data.
- Checked infinite values.
- Identified outliers using the IQR method.

### 4. Exploratory Data Analysis (EDA)
- Histograms for feature distributions.
- Boxplots for outlier visualization.
- Count plot for wine class distribution.
- Scatter plot for Alcohol vs Malic Acid.
- Correlation matrix.
- Correlation heatmap.
- Pairplot for selected features.

### 5. Data Export
- Saved the cleaned dataset as `wine_cleaned.csv`.

## Repository Structure

```text
ML_24051132/
│
├── README.md
├── clean_and_visualize.ipynb
└── wine_cleaned.csv
```

## Installation

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

## How to Run

1. Clone this repository.
2. Open the project folder in Jupyter Notebook.
3. Open `clean_and_visualize.ipynb`.
4. Ensure the original Wine Dataset file is available at the path used in the notebook.
5. Run all cells sequentially.

## Learning Outcomes

- Understanding data preprocessing.
- Handling missing and duplicate values.
- Identifying outliers using IQR.
- Performing Exploratory Data Analysis.
- Creating meaningful data visualizations.
- Understanding correlations between numerical features.

## Author

**Shuvam Senapati**

GitHub: https://github.com/shuvam8

---

*This project is part of my Machine Learning and Python learning journey.*
