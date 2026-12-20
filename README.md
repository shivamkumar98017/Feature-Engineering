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

## Quick Summary

This repository contains 8 notebooks that practise the core steps of feature engineering and applied data analysis:

- Create useful numerical and categorical features from raw columns.
- Apply conditions and transformations with NumPy and Pandas.
- Summarise data using descriptive statistics and percentiles.
- Explore potential outliers, correlation, and covariance.
- Sort, rank, and select records using practical datasets.

The work uses student, employee, product, and sales examples. It focuses on feature creation and statistical understanding—not on training or evaluating an ML model.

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

### Detailed Breakdown

A concise notebook-by-notebook guide to the concepts and exercises covered:

**Notebook 1 – Feature Creation with Arithmetic & Conditions**
- Create totals, averages, percentages, discounted prices, and other derived columns.
- Practise conditional labels with `np.where()` and `np.select()`, plus custom functions and `.apply()`.

**Notebook 2 – Row-wise Transformations & Mapping**
- Use lambda expressions, custom functions, and row-wise `DataFrame.apply(axis=1)`.
- Create eligibility, expense, scholarship, and category features; map codes with `.map()`.

**Notebook 3 – Categorical Features**
- Convert marks, salaries, spending, and study hours into labelled categories using `pd.cut()` and `np.select()`.
- Build text features and combine multiple assessment columns into student-performance features.

**Notebook 4 – Descriptive Statistics**
- Calculate mean, median, mode, spread, missing-value counts, percentiles, quartiles, and IQR.
- Explore potential outliers, correlation, covariance, and `.describe()`.

**Notebook 5 – Applied Statistics**
- Analyse student performance, product revenue, and employee salaries.
- Practise aggregation, filtering, percentiles, standard deviation, and correlation on applied datasets.

**Notebook 6 – Sorting & Outlier Practice**
- Sort rows and indexes, handle missing values, and apply multi-column sorting.
- Use Q1, Q3, and IQR to flag potential salary outliers; calculate the mode of performance scores.

**Notebook 7 – Ranking & Top/Bottom-N (Part 1)**
- Practise `.rank()` and tie-handling methods such as `average`, `min`, `dense`, and `first`.
- Select top and bottom records with `nlargest()`, `nsmallest()`, and sorting.

**Notebook 8 – Ranking & Applied Analysis (Part 2)**
- Rank employees by salary and sort student and employee records using multiple columns.
- Identify highest/lowest salaries and compare average marks across student branches.

---

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/shivamkumar98017/Feature-Engineering.git
   cd Feature-Engineering
   ```

2. Open the notebooks **in sequential order** using Google Colab or Jupyter Notebook.

3. Run every cell carefully and experiment by modifying the code.

4. Attempt the practice questions independently to reinforce learning.

> Tip: You can also open any notebook directly in Colab by clicking the badge on GitHub.

---

## Prerequisites

- Solid Python fundamentals
- Comfortable with Pandas DataFrames and NumPy arrays
- Familiarity with Jupyter Notebook or Google Colab

> Recommended: Complete **Python Essentials** → **Python for AI/ML Foundations** → **SQL** → **NumPy Playground** → **Pandas EDA Practice** first.

---

## Tech Stack

- **Python 3**
- **Pandas**
- **NumPy**
- **Jupyter Notebook / Google Colab**

---

## Why This Repository Matters

Feature Engineering is one of the highest-leverage skills in Machine Learning. This repository demonstrates deliberate practice of creating meaningful features, applying statistical thinking, and preparing data for modelling.

A reviewer can clearly observe:
- Structured progression from simple derived features to ranking and outlier analysis
- Heavy use of real-world style datasets (students, employees, sales)
- Focus on both coding patterns and statistical understanding

---

## Learning Map

```mermaid
flowchart TD
 A["Feature Creation"] --> B["Conditional & Custom Transformations"]
 B --> C["Categorical Feature Engineering"]
 C --> D["Descriptive Statistics"]
 D --> E["Outliers & Correlation"]
 E --> F["Sorting & Ranking"]
 F --> G["Applied Feature Analysis"]
```

## What I Practised & Learned

I used student, product, sales, and employee datasets to create features such as total marks, averages, percentages, discounted prices, eligibility labels, and performance categories. I practised conditional transformations with `np.where()` and `np.select()`, as well as custom functions, `.apply()`, and mapping. The statistics notebooks then extended this work into percentiles, quartiles, IQR-based outlier checks, correlation, covariance, sorting, and ranking.

**What I understood:** A derived feature is only useful when its definition matches the question. For example, a student's total marks and average marks describe performance differently, while a threshold-based label simplifies a numerical score into a category. In the applied student exercise, I calculated subject averages and each student's total and average; Neha had the highest average in that sample at 91.0. I also saw why mean and median should be considered together, and how the 75th percentile can define a threshold for selecting higher-scoring records.

**What challenged me:** Interpreting statistics rather than treating them as buttons to press. A high correlation does not by itself prove that one variable causes another, and an IQR boundary flags a *potential* outlier rather than proving that a value is wrong. Ranking also needs a deliberate tie-handling rule. These notebooks have strengthened my feature-creation and exploratory-statistics practice; they do not represent a trained or evaluated machine-learning model.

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


## Checklist for Future Notebooks

- Explain the purpose of each new feature.
- Show the input columns and the resulting output.
- Check missing values and unexpected categories.
- Avoid using information that would not be available at prediction time.
- Document assumptions and compare the data before and after transformation.

### Continue the Workflow

This repository builds the practical foundation needed before moving into more advanced feature-engineering techniques listed under Upcoming Topics.
