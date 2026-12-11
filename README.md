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
  <img src="https://img.shields.io/badge/Step-06%20of%2006-blueviolet" alt="Step">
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

---

## Overview

This repository contains carefully structured Jupyter notebooks focused on the practical side of **Feature Engineering** — one of the highest-leverage skills in Machine Learning.

Instead of jumping straight into algorithms, you will learn how to **create meaningful features from raw data** using Python, Pandas and NumPy.

The repository also builds the statistical foundation needed to understand datasets before transforming them, including descriptive statistics, distribution spread, quartiles, potential outliers, correlation, covariance, and relationships between numerical variables.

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

### Detailed Breakdown


**Notebook 5 – Applied Descriptive Statistics Practice**

This notebook applies descriptive statistics to three small, practical datasets—students, product sales, and employees. It moves beyond learning statistical methods individually and demonstrates how to use them to answer everyday analytical questions.

**1. Dataset overview and summary statistics**
- Builds a sample DataFrame containing study hours, marks, sleep hours, names, and departments.
- Uses `.describe()` to summarise numerical columns.
- Uses `.describe(include="object")` to inspect categorical columns, including count, unique values, most frequent value, and frequency.
- Uses `.describe(include="all")` to view a combined summary of all column types.

**2. Student performance analysis**
- Creates a student dataset with study hours, attendance, and marks in Maths, Science, and English.
- Calculates subject-wise average marks and each student's total and average marks.
- Identifies the highest-performing student using average marks.
- Calculates median and mode to understand the distribution of marks.
- Uses variance and standard deviation to measure variation in Maths scores.
- Calculates the 75th percentile and filters students scoring above that threshold.

**3. Product sales and revenue analysis**
- Creates a sales dataset with product, quantity, and price.
- Derives revenue for each record using quantity × price.
- Calculates total and average revenue.
- Finds the minimum- and maximum-revenue records to compare sales performance.

**4. Employee salary and relationship analysis**
- Creates an employee dataset containing salary, experience, and performance.
- Calculates average, median, minimum, maximum, and total salary.
- Measures salary dispersion using standard deviation and variance.
- Calculates the 25th, 50th, and 75th salary percentiles and stores them as quartiles.
- Calculates correlation between experience and performance, and checks that reversing the order of the two variables gives the same correlation.
- Identifies the employee with the highest salary and filters employees earning above the average salary.
- Uses `.describe()` to generate numerical, categorical, and combined summaries.

**Key skills demonstrated:** Pandas DataFrame creation, descriptive statistics, aggregation, filtering, derived columns, percentiles, quartiles, revenue analysis, and correlation.


**Notebook 6 – Data Sorting & Descriptive Statistics Practice**

This notebook uses employee and student datasets to practise sorting DataFrames and applying selected descriptive-statistics techniques.

**1. Employee salary outlier analysis**
- Creates an employee dataset with salary, experience, and performance columns.
- Calculates the first quartile (Q1), third quartile (Q3), and Interquartile Range (IQR) for salaries.
- Computes lower and upper IQR bounds and filters records that fall outside those bounds as potential salary outliers.

**2. Mode of performance scores**
- Uses Pandas `.mode()` to find the most frequently occurring employee performance score.

**3. Sorting student records**
- Creates student DataFrames with marks, attendance, branch, and student names.
- Sorts records by marks in ascending and descending order.
- Sorts names alphabetically and in reverse alphabetical order.
- Compares the original DataFrame with the sorted result.
- Demonstrates sorting a copy of a DataFrame, assigning a sorted result back to a DataFrame, and using `inplace=True`.

**4. Multi-column sorting**
- Sorts by marks and attendance together.
- Applies different sort directions to different columns.
- Demonstrates priority-based sorting by branch, marks, and attendance.

**5. Sorting with missing values and indexes**
- Controls where missing marks (`NaN`) appear with `na_position="first"`.
- Practises ascending and descending sorting when missing values are present.
- Sorts DataFrame index labels with `.sort_index()` in both directions.

**Key skills demonstrated:** `sort_values()`, `sort_index()`, multi-column sorting, ascending/descending order, `na_position`, `inplace`, DataFrame copying, `.mode()`, quartiles, IQR, and potential outlier filtering.

---

**Notebook 1 – Feature Creation with Arithmetic & Conditions**
- Creating Total, Average, and Percentage features
- Applying discounts and price transformations
- Conditional features using `np.where`
- Multi-level categories (Grades, Performance levels, Experience bands)
- Cleaner multi-condition logic with `np.select`

**Notebook 2 – Feature Creation with `.apply()` & `.map()`**
- Transformations using `.apply()` + lambda
- Custom functions for row-wise logic
- Multi-column feature creation
- Mapping categories (Branch codes → Full names, Ratings → Labels)

**Notebook 3 – Categorical Features from Numerical Features**
- Converting numerical scores into categorical remarks using `np.select`
- Binning continuous variables with `pd.cut` (Marks → Performance, Salary bands, Spending Category, Study Hours)
- Creating string-based features (Full Name, Product ID)
- End-to-end feature creation on a multi-subject student dataset

**Notebook 4 – Descriptive Statistics, Outliers, Correlation & Covariance**
- Calculating mean for individual columns and student-wise average marks
- Comparing mean and median to understand the effect of outliers
- Finding mode for numerical Series and categorical columns
- Finding minimum and maximum values across subjects
- Identifying the student with the highest marks
- Comparing distributions using variance and standard deviation
- Counting missing and non-missing values
- Calculating range (maximum − minimum)
- Calculating percentiles, quantiles, and quartiles (Q1, Q2, Q3)
- Calculating the Interquartile Range (IQR)
- Identifying potential outliers using lower and upper IQR bounds
- Introducing positive, negative, and no-correlation concepts
- Calculating correlation between Study Hours and Marks, and Sleep Hours and Marks
- Calculating covariance matrix and understanding joint variation
- Clear comparison: Correlation vs Covariance (strength + direction vs direction only, unit-free vs unit-dependent)
- Using `.describe()` for quick statistical overview of numerical and categorical columns

---

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/shivamkumar98017/Feature-Engineering.git
   cd Feature-Engineering
   ```

2. Open the notebooks **in sequential order** using Google Colab or Jupyter Notebook.

3. Run every cell carefully and experiment by modifying the code.

4. Attempt the exercises independently to reinforce learning.

> Tip: You can also open any notebook directly in Colab by clicking the badge on GitHub.

---

## Prerequisites

- Basic Python knowledge
- Familiarity with Pandas DataFrames
- Understanding of NumPy basics

> Recommended: Complete [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice) before starting this repository.

---

## Tech Stack

- **Python 3**
- **Pandas**
- **NumPy**
- **Jupyter Notebook / Google Colab**
- **Scikit-learn** (for future feature selection & pipelines)

---

## Why This Repository Matters

Feature Engineering is often the difference between an average model and a strong one. Many beginners jump straight to algorithms without learning how to create useful features.

This repository combines practical feature creation with statistical exploration. Understanding distributions, spread, potential outliers, correlation, covariance, and relationships between variables helps build better decisions when preparing data for machine learning.

A teacher or interviewer can clearly see:
- Structured progression from simple → more complex feature logic
- Practical use of Pandas & NumPy
- Statistical analysis on numerical and categorical examples
- Real examples that mirror actual data work

---

## Upcoming Topics

Future notebooks will cover:

- Handling Missing Values (imputation and treatment)
- Encoding techniques (One-Hot, Label, Ordinal, Target)
- Feature Scaling & Normalization
- Outlier Detection & Treatment
- Mathematical Transformations
- Interaction & Polynomial Features
- Date-Time Feature Extraction
- Feature Selection methods
- Automated Feature Engineering

---

## Author

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/318993960?v=4" width="120" height="120" style="border-radius: 50%; border: 3px solid #e1e4e8;" alt="Shivam Kumar"/>
</p>

<p align="center">
  <b>Shivam Kumar</b><br>
  AI/ML Engineer • Cybersecurity Enthusiast<br>
  Motihari, Bihar
</p>

<p align="center">
  <a href="https://github.com/shivamkumar98017">GitHub</a> •
  <a href="https://www.instagram.com/shivamkumar98017/">Instagram</a> •
  <a href="https://www.linkedin.com/in/shivam-kumar-b24677431/">LinkedIn</a> •
  <a href="https://x.com/shivamk344007">X</a> •
  <a href="mailto:shivamk34442@gmail.com">Email</a>
</p>
