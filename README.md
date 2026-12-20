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

### Detailed Breakdown

The eight notebooks below document the concepts, coding exercises, and practical questions currently present in the repository. Examples use student, employee, product, sales, and customer datasets.

**Notebook 1 – Feature Creation with Arithmetic & Conditions**

**1. Understanding derived features**
- Understand feature engineering through examples such as combining first and last names, calculating total amounts from price and quantity, deriving age from date of birth, and calculating BMI from height and weight.
- Create total marks by combining subject marks.
- Calculate average marks and percentage from obtained and maximum marks.
- Apply a discount to product prices and calculate final prices.

**2. Conditional features with `np.where()`**
- Generate Pass/Fail labels from marks.
- Identify attendance eligibility using a minimum attendance threshold.
- Create nested performance labels such as Excellent, Good, Average, and Needs Improvement.
- Categorise employee experience into Fresher, Mid-Level, and Senior.
- Assign student grades from marks.

**3. Multiple conditions with `np.select()`**
- Re-create grade categories using ordered conditions and choices.
- Categorise employee salaries into salary bands.
- Determine placement-training eligibility when both marks and attendance requirements are met.
- Convert marks into percentages before applying student eligibility rules.
- Create multi-condition student categories such as Excellent, Average, and Needs Attention.

**4. Custom functions and `.apply()`**
- Add bonus marks using a custom function.
- Build reusable performance-classification logic.
- Calculate employee tax under the notebook's example tax slabs and derive salary after tax.
- Categorise employee experience using a custom function.
- Apply a bonus-mark transformation using a lambda function.

**Key skills demonstrated:** derived columns, arithmetic feature creation, percentage calculations, discounts, `np.where()`, `np.select()`, nested conditions, custom functions, `.apply()`, and lambda expressions.

---

**Notebook 2 – Row-wise Transformations, Lambda Functions & Mapping**

**1. Series transformations with `.apply()` and lambda**
- Add five bonus marks to student scores.
- Calculate product prices including 18% GST.
- Create Pass/Fail results using a conditional lambda expression.
- Convert student names to uppercase.

**2. Row-wise feature creation**
- Determine placement-training eligibility using both marks and attendance.
- Implement the same eligibility logic with an inline lambda and a reusable custom function.
- Calculate each employee's total expenses from rent, food, and travel.
- Assign Full, Partial, or No Scholarship using marks and family-income conditions.

**3. Categorical mapping with `.map()`**
- Convert branch codes (CSE, ECE, ME, EE) into full branch names.
- Convert customer rating values into descriptive rating labels.
- Convert department codes (IT, HR, FN) into department names.

**Key skills demonstrated:** Series-level `.apply()`, row-wise `DataFrame.apply(axis=1)`, lambda expressions, reusable functions, conditional logic, multi-column calculations, dictionary mapping, and categorical label creation.

---

**Notebook 3 – Categorical Features from Numerical & Text Data**

**1. Converting numerical values into categories**
- Convert student marks into performance remarks using `np.select()`.
- Create performance bands with `pd.cut()` and labelled intervals.
- Categorise employee salaries into Low, Medium, High, and Very High bands.
- Categorise customer spending into spending levels.
- Convert study hours into study categories using custom bin edges.

**2. Creating text-based features**
- Combine first and last names into a Full_Name column.
- Build Product_ID values by combining category codes and product numbers converted to strings.

**3. Multi-column student feature engineering**
- Work with a student dataset containing Python marks, SQL marks, attendance, study hours, and assignment marks.
- Derive total marks from three assessment components.
- Calculate average marks and percentage.
- Create a Pass/Fail result column.
- Create a student-needs indicator based on percentage.

**Key skills demonstrated:** numerical-to-categorical conversion, `np.select()`, `pd.cut()`, bin edges and labels, string concatenation, type conversion, and multi-column derived features.

---

**Notebook 4 – Descriptive Statistics, Distribution & Outlier Analysis**

**1. Central tendency**
- Calculate mean marks for an individual subject and across numerical columns.
- Calculate each student's average across Maths, Science, and English.
- Compare mean and median to demonstrate how an outlier can affect the mean.
- Calculate mode for numerical marks and categorical department values.

**2. Minimum, maximum, and spread**
- Find the minimum and maximum marks in one subject and across multiple subjects.
- Identify the student with the highest Maths marks.
- Compare two classes with different distributions using mean, variance, and standard deviation.
- Calculate the range as maximum minus minimum.

**3. Missing-value analysis**
- Count non-missing values with `.count()`.
- Count missing values with `.isnull().sum()`.
- Compare the total number of observations with the non-missing count.

**4. Percentiles, quartiles, and IQR**
- Calculate median and selected percentiles using `.quantile()`.
- Calculate the 25th, 50th, 75th, and 90th percentiles.
- Derive Q1, Q2, and Q3 and calculate the Interquartile Range.
- Calculate lower and upper IQR bounds and filter potential outliers in marks and salary examples.

**5. Correlation and covariance**
- Understand positive, negative, and no-correlation examples.
- Calculate the correlation between study hours and marks, and between sleep hours and marks.
- Generate a correlation matrix and inspect correlations with marks.
- Calculate a covariance matrix and interpret joint variation.
- Compare correlation and covariance in terms of direction, strength, range, and units.

**6. Statistical summaries**
- Use `.describe()` for numerical columns and selected subsets.
- Use `.describe(include="object")` for categorical summaries.

**Key skills demonstrated:** mean, median, mode, min/max, range, variance, standard deviation, missing-value counts, percentiles, quartiles, IQR, potential outlier detection, correlation, covariance, and `.describe()`.

---

**Notebook 5 – Applied Descriptive Statistics with Student, Sales & Employee Data**

**1. Dataset summaries**
- Build a mixed-type dataset with study hours, marks, sleep hours, names, and departments.
- Compare `.describe()`, `.describe(include="object")`, and `.describe(include="all")`.

**2. Student performance analysis**
- Calculate subject-wise average marks.
- Derive each student's total and average marks.
- Identify the highest-performing student using average marks.
- Calculate median and mode for Maths marks.
- Measure variation using variance and standard deviation.
- Find the 75th percentile and filter students scoring above it.

**3. Product sales and revenue analysis**
- Create a sales dataset with product, quantity, and price.
- Derive revenue for each row using quantity multiplied by price.
- Calculate total and average revenue.
- Find the records with the lowest and highest revenue.

**4. Employee salary analysis**
- Calculate average, median, minimum, maximum, and total salary.
- Measure salary dispersion using standard deviation and variance.
- Calculate the 25th, 50th, and 75th salary percentiles and assign them to quartile variables.
- Calculate correlation between employee experience and performance, and compare the result when the variable order is reversed.
- Identify the highest-paid employee and filter employees earning above the average salary.
- Generate numerical, categorical, and combined descriptive summaries.

**Key skills demonstrated:** aggregation, row-wise and column-wise statistics, derived columns, filtering, revenue calculations, salary analysis, percentiles, correlation, and descriptive summaries.

---

**Notebook 6 – Data Sorting & Descriptive Statistics Practice**

**1. Employee salary outlier analysis**
- Create an employee dataset with salary, experience, and performance columns.
- Calculate Q1, Q3, and IQR for salaries.
- Compute lower and upper IQR bounds and filter potential salary outliers.

**2. Mode of performance scores**
- Use Pandas `.mode()` to find the most frequent employee performance score.

**3. Sorting student records**
- Sort student records by marks in ascending and descending order.
- Sort student names alphabetically and in reverse alphabetical order.
- Compare the original DataFrame with the sorted result.
- Create a copy with `.copy()`, assign sorted data to a DataFrame, and practise `inplace=True`.

**4. Multi-column sorting**
- Sort by marks and attendance together.
- Apply different sort directions to different columns.
- Use branch, marks, and attendance as ordered sorting priorities.

**5. Sorting with missing values and indexes**
- Sort marks when missing values (`NaN`) are present.
- Control missing-value placement with `na_position="first"`.
- Sort DataFrame index labels using `.sort_index()` in ascending and descending order.

**Key skills demonstrated:** `sort_values()`, `sort_index()`, multi-column sorting, ascending/descending order, `na_position`, DataFrame copying, `inplace`, mode, quartiles, IQR, and potential outlier filtering.

---

**Notebook 7 – Ranking & Top/Bottom-N Selection (Part 1)**

**1. Basic ranking with `.rank()`**
- Assign ranks to student marks (default ascending / average method).
- Rank from highest to lowest using `ascending=False`.
- Sort the DataFrame by the newly created Rank column.

**2. Handling ties with different rank methods**
- `method='min'` — tied values share the minimum rank; subsequent ranks are skipped.
- `method='dense'` — tied values share a rank and the next rank continues without gaps.
- `method='first'` — ties are broken by the order of appearance in the data.
- Compare how the same marks receive different ranks under each method.

**3. Multi-column ranking**
- Create separate rank columns for Marks and Attendance using dense ranking.
- Rank employee salaries (highest salary = rank 1).

**4. Selecting Top-N and Bottom-N records**
- Retrieve the highest 3 marks using `sort_values(...).head(3)` and `nlargest(3, "Marks")`.
- Retrieve the lowest 3 marks using `sort_values(...).head(3)` and `nsmallest(3, "Marks")`.
- Select Top-4 students while breaking ties alphabetically on the student name.

**Key skills demonstrated:** `Series.rank()`, rank methods (`average`, `min`, `dense`, `first`), ascending vs descending ranks, multi-column rank features, `nlargest()`, `nsmallest()`, multi-key sorting for top-N selection, and rank-based feature creation useful for modelling.

---

**Notebook 8 – Ranking, Sorting & Applied Analysis (Part 2)**

**1. Employee salary ranking**
- Create an employee dataset with employee names, departments, and salaries.
- Generate a salary-rank feature using `rank(ascending=False, method="dense")`.
- Display employees in descending salary order.

**2. Multi-column student sorting**
- Sort student records using student names and marks as multiple sorting keys.
- Apply different sort directions to different columns.
- Select the first three records after sorting.

**3. Employee salary and performance analysis**
- Sort employees by name and salary in ascending or descending order.
- Identify the highest-paid and lowest-paid employees using filtering, `nlargest()`, and `nsmallest()`.
- Sort employees by department and salary, using ascending department order and descending salary order.
- Retrieve the three highest-paid employees using two approaches.
- Create dense salary ranks and sort employees by performance and experience.

**4. Branch-wise student marks analysis**
- Calculate the average marks of all students.
- Filter CSE and MECH students and calculate each branch's average marks.

**Key skills demonstrated:** dense ranking, salary-based ranking, multi-column sorting, sorting with mixed ascending/descending priorities, highest/lowest record selection, top-N salary analysis, filtering by category, and conditional average calculations.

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
