<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="80">
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" alt="Pandas" width="80">
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" width="80">
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg" alt="Scikit-learn" width="80">
</p>

<h1 align="center">Feature Engineering</h1>

<p align="center">
  <b>A structured, hands-on repository to master Feature Engineering with Python, Pandas & NumPy</b><br>
  Creating powerful features that make machine learning models shine
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-success" alt="Level">
  <img src="https://img.shields.io/badge/Step-08%20of%2008-blueviolet" alt="Step">
</p>

---

### 📚 Recommended Learning Path

Follow this exact sequence for the best results:

| Step | Repository | Focus |
|:----:|------------|-------|
| 01 | [Python Essentials](https://github.com/shivamkumar98017/Python-Essential) | Core Python fundamentals |
| 02 | [Python for AI/ML Foundations](https://github.com/shivamkumar98017/py-aiml-foundations) | Intermediate + Advanced Python |
| 03 | [SQL Practice](https://github.com/shivamkumar98017/SQL) | Analytical SQL queries |
| 04 | [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground) | Numerical computing with NumPy |
| 05 | [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice) | Data Analysis & Exploratory Data Analysis |
| **06** | **[Feature Engineering](https://github.com/shivamkumar98017/Feature-Engineering)** ← **You are here** | Creating powerful features for ML |

> Complete **Pandas EDA Practice** first, then start this repository.

> **Note:** Some concepts that are intentionally not covered in this repository are explained in detail in the next repositories of this learning series. Follow the Recommended Learning Path above so you don’t have to re-learn the same topics.

---

## Overview

This repository contains carefully structured Jupyter notebooks focused on the practical side of **Feature Engineering** — one of the highest-leverage skills in Machine Learning.

Instead of jumping straight into algorithms, you will learn how to **create meaningful features from raw data** using Python, Pandas and NumPy.

The repository also builds the statistical foundation needed to understand datasets before transforming them, including descriptive statistics, distribution spread, quartiles, potential outliers, correlation, covariance, ranking, and top/bottom-N selection.

The focus is on **conceptual clarity + hands-on fluency**, so that a serious student can demonstrate structured thinking about data and features that can improve model performance.

---

## Learning Objectives

By working through this repository, you will learn how to:

- Create derived features using arithmetic operations
- Build conditional features with `np.where` and `np.select`
- Apply row-wise transformations using `.apply()` and lambda functions
- Write clean custom functions for feature logic
- Map categorical values using `.map()`
- Convert numerical features into meaningful categories using `pd.cut` & `np.select`
- Perform binning / discretization on continuous variables
- Create combined features (Total, Average, Percentage) and derive Pass/Fail-style labels
- Calculate and interpret mean, median, mode, minimum, and maximum
- Understand variance, standard deviation, and range as measures of data spread
- Work with missing-value counts and non-missing observations
- Calculate percentiles, quantiles, quartiles, and the Interquartile Range (IQR)
- Identify potential outliers using IQR bounds
- Explore positive, negative, and no-correlation concepts with numerical examples
- Calculate and interpret covariance and understand its difference from correlation
- Apply descriptive statistics to student, sales, and employee datasets
- Analyse revenue and salary distributions using aggregation, percentiles, and filtering
- Calculate correlation between employee experience and performance
- Use `.describe()` for quick statistical summaries of numerical and categorical data
- Understand why statistical analysis is useful before feature selection and model development
- Sort DataFrames by one or multiple columns in ascending or descending order
- Control the placement of missing values (`NaN`) while sorting
- Sort DataFrame indexes and preserve the original data using `.copy()`
- Apply in-place sorting with `inplace=True` and compare it with returning a sorted DataFrame
- Detect potential salary outliers using Q1, Q3, IQR, and lower/upper bounds
- Calculate the mode of employee performance scores
- Rank values with `Series.rank()` using different methods (`average`, `min`, `max`, `dense`, `first`)
- Create rank-based features for marks, attendance, and salary
- Retrieve top-N and bottom-N rows with `nlargest()`, `nsmallest()`, and `sort_values().head()`
- Break ties while ranking or selecting top rows using secondary sort keys
- Rank employees by salary and sort employee records by department, salary, performance, and experience
- Identify highest-paid and lowest-paid employees and retrieve top-N salary records
- Filter students by branch and calculate branch-specific average marks

---

## Topics Covered

| # | Notebook | Focus Area |
|---|----------|------------|
| 01 | `01_Feature_Engineering.ipynb` | Feature Creation with Arithmetic & Conditions |
| 02 | `02_Feature_Engineering.ipynb` | Feature Creation with `.apply()` & `.map()` |
| 03 | `03_Categorical_features_from_Numerical_Features.ipynb` | Categorical Features from Numerical Features |
| 04 | `04_Descriptive_Statistics_0.1ipynb` | Descriptive Statistics, Outliers, Correlation & Covariance |
| 05 | `05_Descriptive_Statistics_0_2.ipynb` | Applied Statistics Practice with Student, Sales & Employee Datasets |
| 06 | `06_Data_Sorting_and_Descriptive_Stats.ipynb` | DataFrame Sorting, Missing-Value Placement & IQR-Based Outlier Detection |
| 07 | `07_Pandas_Ranking_and_Top_Bottom_N_0.1.ipynb` | Ranking with `.rank()` & Selecting Top/Bottom-N Records |
| 08 | `08_Pandas_Ranking_and_Top_Bottom_N_0.2.ipynb` | Employee Ranking, Multi-Column Sorting & Branch-Wise Marks Analysis |
