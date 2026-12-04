<div align="center">

<!-- Banner / Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:3b82f6&height=220&section=header&text=Feature%20Engineering&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Hands-on%20Feature%20Engineering%20with%20Python%20%7C%20Pandas%20%7C%20NumPy&descAlignY=58&descSize=16" alt="Feature Engineering Banner"/>

<br/>

<!-- Tech Icons - Dark theme style for better visibility -->
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="60" height="60" style="background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 10px;" alt="Python"/>
&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" width="60" height="60" style="background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 10px;" alt="Pandas"/>
&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" width="60" height="60" style="background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 10px;" alt="NumPy"/>
&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg" width="60" height="60" style="background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 10px;" alt="Jupyter"/>
&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg" width="60" height="60" style="background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 10px;" alt="Scikit-learn"/>

<br/><br/>

<!-- Badges -->
<img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
<img src="https://img.shields.io/badge/Level-Beginner%20→%20Intermediate-22c55e?style=for-the-badge" alt="Level"/>

<br/>

<img src="https://img.shields.io/github/stars/shivamkumar98017/Feature-Engineering?style=social" alt="Stars"/>
<img src="https://img.shields.io/github/forks/shivamkumar98017/Feature-Engineering?style=social" alt="Forks"/>
<img src="https://img.shields.io/github/last-commit/shivamkumar98017/Feature-Engineering?style=flat-square" alt="Last Commit"/>
<img src="https://img.shields.io/github/license/shivamkumar98017/Feature-Engineering?style=flat-square" alt="License"/>

<br/><br/>

**Master the art of creating powerful features that make machine learning models shine**  
*Good features often beat complex algorithms.*

</div>

---

### 📚 Recommended Learning Path

> Follow this sequence for the strongest foundation:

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

## 🚀 Overview

This repository contains carefully structured **Jupyter notebooks** focused on the practical side of **Feature Engineering** — one of the highest-leverage skills in Machine Learning.

Instead of jumping straight into algorithms, you will learn how to **create meaningful features from raw data** using pure Python, Pandas and NumPy.

---

## 🎯 Learning Objectives

By the end of this repository you will be able to:

- Create derived features using arithmetic operations
- Build conditional features with `np.where` and `np.select`
- Apply row-wise transformations using `.apply()` and lambda functions
- Write clean custom functions for complex feature logic
- Map categorical values using `.map()`
- Convert numerical features into meaningful categories using `pd.cut` & `np.select`
- Perform binning / discretization on continuous variables
- Create combined features (Total, Average, Percentage) and derive Pass/Fail style labels
- Calculate & interpret descriptive statistics (mean, median, mode, min, max, std)
- Understand the impact of outliers on mean vs median
- Think systematically about which new features can improve a model

---

## 📂 Topics Covered

| # | Topic | Notebook |
|:-:|-------|----------|
| 01 | Feature Creation with Arithmetic & Conditions | [`01_Feature_Engineering.ipynb`](./01_Feature_Engineering.ipynb) |
| 02 | Feature Creation with `.apply()` & `.map()` | [`02_Feature_Engineering.ipynb`](./02_Feature_Engineering.ipynb) |
| 03 | Categorical Features from Numerical Features | [`03_Categorical_features_from_Numerical_Features.ipynb`](./03_Categorical_features_from_Numerical_Features.ipynb) |
| 04 | Descriptive Statistics | [`04_Descriptive_Statistics.ipynb`](./04_Descriptive_Statistics.ipynb) |

### 🔍 Detailed Breakdown

<details>
<summary><b>Notebook 1 – Feature Creation with Arithmetic & Conditions</b></summary>

- Creating Total, Average, Percentage features
- Applying discounts and price transformations
- Conditional features using `np.where`
- Multi-level categories (Grades, Performance levels, Experience bands)
- Cleaner multi-condition logic with `np.select`

</details>

<details>
<summary><b>Notebook 2 – Feature Creation with `.apply()` & `.map()`</b></summary>

- Transformations using `.apply()` + lambda
- Custom functions for row-wise logic
- Multi-column feature creation
- Mapping categories (Branch codes → Full names, Ratings → Labels)

</details>

<details>
<summary><b>Notebook 3 – Categorical Features from Numerical Features</b></summary>

- Converting numerical scores into categorical remarks using `np.select`
- Binning continuous variables with `pd.cut` (Marks → Performance, Salary bands, Spending Category, Study Hours)
- Creating string-based features (Full Name, Product ID)
- End-to-end feature creation on a multi-subject student dataset:
  - Total Marks, Average Marks, Percentage
  - Pass/Fail result using `np.where`
  - Conditional flags using `.apply()` + lambda

</details>

<details>
<summary><b>Notebook 4 – Descriptive Statistics</b></summary>

- Calculating mean (column-wise and student-wise average marks)
- Understanding median and proving it is robust to outliers (unlike mean)
- Finding mode for numerical series and categorical columns
- Finding minimum and maximum values across subjects
- Identifying the student with the highest marks
- Comparing standard deviation between two distributions

</details>

---

## ⚙️ How to Use

```bash
# 1. Clone the repository
git clone https://github.com/shivamkumar98017/Feature-Engineering.git
cd Feature-Engineering

# 2. Install dependencies
pip install numpy pandas scikit-learn jupyter

# 3. Launch Jupyter
jupyter notebook
```

Open the notebooks **in order** and run the cells sequentially.

---

## ✅ Prerequisites

- Basic Python knowledge
- Familiarity with Pandas DataFrames
- Understanding of NumPy basics

> Recommended: Complete **[Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice)** before starting this repository.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** | Core language |
| **Pandas** | Data manipulation & feature creation |
| **NumPy** | Numerical operations & conditional logic |
| **Jupyter Notebook** | Interactive learning environment |
| **Scikit-learn** | Ready for future feature selection & pipelines |

---

## 💡 Why This Repository Matters

Feature Engineering is often the difference between an average model and a strong one.  
Many beginners jump straight to algorithms without learning how to create useful features.

This repository focuses purely on the practical skill of **creating features from raw data** — the foundation of almost every real-world ML project.

A teacher or interviewer can clearly see:
- Structured progression from simple → slightly complex feature logic
- Clean use of Pandas & NumPy patterns
- Real examples that mirror actual data work

---

## 🔮 Upcoming Topics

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

<div align="center">

## 👨‍💻 Author

<!-- Profile Picture with strong border + glow -->
<img src="https://avatars.githubusercontent.com/u/318993960?v=4" width="140" height="140" style="border-radius: 50%; border: 5px solid #3b82f6; box-shadow: 0 0 0 6px #dbeafe, 0 8px 24px rgba(59, 130, 246, 0.35);" alt="Shivam Kumar"/>

<br/><br/>

### **Shivam Kumar**
**AI/ML Engineer • Cybersecurity Enthusiast**  
Motihari, Bihar, India

<br/>

<a href="https://github.com/shivamkumar98017">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="https://www.linkedin.com/in/shivam-kumar-b24677431/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="https://x.com/shivamk344007">
  <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
</a>
<a href="https://www.instagram.com/shivamkumar98017/">
  <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
</a>
<a href="mailto:shivamk34442@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

<br/><br/>

⭐ **If you found this repository helpful, please give it a star!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:3b82f6&height=120&section=footer" alt="Footer"/>

</div>
