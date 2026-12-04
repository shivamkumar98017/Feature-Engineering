<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="90">
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" alt="Pandas" width="90">
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" alt="NumPy" width="90">
</p>

<h1 align="center">Feature Engineering</h1>

<p align="center">
  <b>Hands-on Feature Engineering practice with Python, Pandas & NumPy</b><br>
  Building strong foundations for Machine Learning through practical feature creation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy%20%7C%20Scikit--learn-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-success" alt="Level">
  <img src="https://img.shields.io/badge/Focus-Feature%20Creation-blue" alt="Focus">
  <img src="https://img.shields.io/badge/Format-Jupyter%20Notebooks-orange" alt="Format">
</p>

---

### 📚 Recommended Learning Path

Follow this sequence for the best results:

| Step | Repository | Focus |
|:----:|------------|-------|
| 01 | [Python Essentials](https://github.com/shivamkumar98017/Python-Essential) | Core Python fundamentals |
| 02 | [Python for AI/ML Foundations](https://github.com/shivamkumar98017/py-aiml-foundations) | Intermediate + Advanced Python |
| 03 | [SQL Practice](https://github.com/shivamkumar98017/SQL) | Analytical SQL queries |
| 04 | [NumPy Playground](https://github.com/shivamkumar98017/numpy-playground) | Numerical computing with NumPy |
| 05 | [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice) | Data Analysis & Exploratory Data Analysis |
| **06** | **[Feature Engineering](https://github.com/shivamkumar98017/Feature-Engineering)** ← **You are here** | Creating powerful features for ML |

> Complete Pandas EDA Practice first, then start Feature Engineering.

---

## Overview

This repository contains carefully structured Jupyter notebooks focused on the practical side of **Feature Engineering**. Feature Engineering is one of the most important skills in Machine Learning — good features often matter more than complex models.

The notebooks are designed for learners who already know basic Pandas and want to start creating meaningful features from raw data.

---

## Learning Objectives

By completing this repository, a learner will be able to:

- Create derived features using arithmetic operations
- Build conditional features with `np.where` and `np.select`
- Apply row-wise transformations using `.apply()` and lambda functions
- Write custom functions for complex feature logic
- Map categorical values cleanly using `.map()`
- Convert numerical features into meaningful categories using `pd.cut` and `np.select`
- Perform binning / discretization on continuous variables (marks, salary, spending, study hours)
- Create combined features (Total, Average, Percentage) and derive Pass/Fail style labels
- Calculate and interpret descriptive statistics (mean, median, mode, min, max, standard deviation)
- Understand the impact of outliers on mean vs median
- Think systematically about what new features can improve a model

---

## Topics Covered

| # | Topic | File |
|---|-------|------|
| 01 | Feature Creation with Arithmetic & Conditions | `01_Feature_Engineering.ipynb` |
| 02 | Feature Creation with `.apply()` & `.map()` | `02_Feature_Engineering.ipynb` |
| 03 | Categorical Features from Numerical Features | `03_Categorical_features_from_Numerical_Features.ipynb` |
| 04 | Descriptive Statistics | `04_DesDescriptive_Statistics.ipynb` |

### Detailed Breakdown

**Notebook 1 – `01_Feature_Engineering.ipynb`**
- Creating Total, Average, Percentage features
- Applying discounts and price transformations
- Conditional features using `np.where`
- Multi-level categories (Grades, Performance levels, Experience bands)
- Cleaner multi-condition logic with `np.select`

**Notebook 2 – `02_Feature_Engineering.ipynb`**
- Transformations using `.apply()` + lambda
- Custom functions for row-wise logic
- Multi-column feature creation
- Mapping categories (Branch codes → Full names, Ratings → Labels)

**Notebook 3 – `03_Categorical_features_from_Numerical_Features.ipynb`**
- Converting numerical scores into categorical remarks using `np.select`
- Binning continuous variables with `pd.cut` (Marks → Performance, Salary → Salary bands, Spending → Spending Category, Study Hours → Study Category)
- Creating string-based features (Full Name, Product ID)
- End-to-end feature creation on a multi-subject student dataset:
  - Total Marks, Average Marks, Percentage
  - Pass/Fail result using `np.where`
  - Conditional flags using `.apply()` + lambda

**Notebook 4 – `04_Descriptive_Statistics.ipynb`**
- Calculating mean (column-wise and student-wise average marks)
- Understanding median and proving it is robust to outliers (unlike mean)
- Finding mode for numerical series and categorical columns (Department)
- Finding minimum and maximum values across subjects
- Identifying the student with the highest marks in a subject
- Comparing standard deviation between two distributions

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/shivamkumar98017/Feature-Engineering.git
   cd Feature-Engineering
   ```

2. Install required libraries:
   ```bash
   pip install numpy pandas scikit-learn jupyter
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open the notebooks in order and run the cells sequentially.

---

## Prerequisites

- Basic Python knowledge
- Familiarity with Pandas DataFrames
- Understanding of NumPy basics

> Recommended: Complete **Pandas EDA Practice** before starting this repository.

---

## Tech Stack

- **Python**
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations & conditional logic
- **Jupyter Notebook** – Interactive learning environment

---

## Why This Repository Matters

Feature Engineering is often the difference between an average model and a strong one. Many beginners jump straight to algorithms without learning how to create useful features.

This repository focuses on the practical skill of **creating features from raw data** — the foundation of almost every real-world ML project.

A teacher or interviewer can clearly see:
- Structured progression from simple to slightly complex feature logic
- Clean use of Pandas & NumPy patterns
- Real examples that mirror actual data work

---

## Upcoming Topics

Future notebooks will cover:

- Handling Missing Values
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
