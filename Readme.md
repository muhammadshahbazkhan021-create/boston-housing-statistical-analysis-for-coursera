# Boston Housing Statistical Analysis

## Project Overview

This project analyzes the Boston Housing dataset using Python. The analysis includes data exploration, visualization, hypothesis testing, correlation analysis, and linear regression modeling to identify factors influencing housing prices.

## Objectives

* Perform exploratory data analysis (EDA)
* Generate descriptive statistics
* Visualize key housing variables
* Conduct statistical hypothesis tests
* Evaluate relationships between features
* Build and interpret a linear regression model

## Dataset Features

Key variables used in the analysis include:

* MEDV – Median value of owner-occupied homes
* CHAS – Charles River dummy variable
* AGE – Proportion of owner-occupied units built before 1940
* NOX – Nitric oxide concentration
* INDUS – Non-retail business acres
* PTRATIO – Pupil-teacher ratio
* DIS – Distance to employment centers

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Statsmodels

## Analysis Performed

### Data Exploration

* First 5 rows inspection
* Data types analysis
* Missing value detection
* Duplicate record checking
* Correlation matrix generation

### Data Visualization

* MEDV boxplot
* CHAS bar chart
* MEDV vs AGE Groups boxplot
* NOX vs INDUS scatter plot
* PTRATIO histogram

### Statistical Testing

* Levene's Test
* Independent T-Test
* One-Way ANOVA
* Pearson Correlation Test

### Regression Analysis

* Simple Linear Regression
* Impact of DIS on MEDV

## Key Findings

* Homes near the Charles River tend to have higher median values.
* NOX and INDUS show a strong positive relationship.
* Housing prices vary across age groups.
* Distance to employment centers impacts housing values.

## Project Structure

```text
Boston-Housing-Analysis/
│
├── Boston_Housing.csv
├── Housing_Analysis.ipynb
├── README.md

```

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels
```

```bash
jupyter notebook
```

Open the notebook and run all cells.

---


