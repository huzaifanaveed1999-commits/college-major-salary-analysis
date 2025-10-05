# 🎓 College Major Salary Analysis

## 🧠 Overview

This project explores how different college majors affect salary potential over the course of a career, using real-world data.

It is part of **Angela Yu’s _100 Days of Code: Python Bootcamp_**,  
specifically **Section 72 — Day 72: Advanced Pandas — College Major vs. Your Salary**.

The dataset **`salaries_by_college_major.csv`** was provided in the course’s lesson resources.

---

## 📊 Dataset

**File:** `salaries_by_college_major.csv`  
**Source:** Angela Yu’s Bootcamp (100 Days of Code)

Each row represents one college major and its associated salary statistics.

| Column | Description |
|---------|-------------|
| **Undergraduate Major** | Name of the college major |
| **Starting Median Salary** | Median salary for graduates with 0–5 years of experience |
| **Mid-Career Median Salary** | Median salary for graduates with 10+ years of experience |
| **Mid-Career 10th Percentile Salary** | Lower-end salary for mid-career professionals |
| **Mid-Career 90th Percentile Salary** | Upper-end salary for mid-career professionals |
| **Group** | Field of study (e.g. STEM, Humanities, Business) |

---

## 🧩 Objectives So Far

The notebook performs the following data exploration and analysis steps:

1. Importing and inspecting the dataset  
2. Cleaning data (removing rows with missing values)  
3. Exploring columns and overall structure  
4. Sorting and filtering based on different metrics  
5. Creating a new **Spread** column — difference between the 90th and 10th percentile salaries  
6. Analyzing salary consistency by sorting based on the new `Spread` column  

---

## 💡 Key Learnings

1. Loading, inspecting, and cleaning CSV data using **Pandas**  
2. Creating new columns through **vectorized operations**  
3. Using **`df.insert()`** to add a column at a specific position  
4. Understanding how **salary spread** reflects risk and reward in career choices  
5. Sorting, filtering, and grouping to identify trends across majors  

---

## 📂 Dataset After Analysis

| Column | Description |
|---------|-------------|
| **Undergraduate Major** | Name of the college major |
| **Starting Median Salary** | Median salary for graduates with 0–5 years of experience |
| **Mid-Career Median Salary** | Median salary for graduates with 10+ years of experience |
| **Mid-Career 10th Percentile Salary** | Lower-end salary for mid-career professionals |
| **Mid-Career 90th Percentile Salary** | Upper-end salary for mid-career professionals |
| **Spread** | Difference between 90th and 10th percentile salaries (measures variability) |
| **Group** | Field of study (e.g., STEM, Humanities, Business) |
| **Growth %** | Percentage growth from starting to mid-career median salary |

---

## 🧮 Key Analysis Performed

- Calculated **Spread** and **Growth %** for each major  
- Identified **low-risk (stable)** vs **high-risk (variable)** career paths  
- Compared **average salaries** by field/group  
- Visualized salary distributions and growth trends  

---

## 📊 Visualizations

- Top 10 majors with **largest salary spreads**  
- Top 10 majors by **Mid-Career Median Salary**  
- Top 10 majors with **lowest salary variation** (most stable careers)  

---

## 🧰 Technologies Used

- Python 🐍  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

---

## 📚 Credits

**Instructor:** Angela Yu  
**Course:** [100 Days of Code: The Complete Python Pro Bootcamp for 2023+]  
**Student Notebook Author:** Huzaifa Naveed  
**Dataset:** Provided by course materials  

---

## 💼 Notes

This analysis was conducted as part of the course to strengthen data analysis and visualization skills using **Pandas** and **Matplotlib**, focusing on practical insights rather than just syntax.

