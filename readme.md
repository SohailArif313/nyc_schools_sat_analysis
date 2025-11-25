# 🏫 SAT Performance Analysis — NYC Schools

## 📘 Project Overview
This project analyzes the SAT performance of New York City high schools using Python and Pandas.  
It explores which schools perform best in math, identifies top-performing schools overall,  
and provides statistical insights for each NYC borough.

---

## 🎯 Objectives
- Load and explore SAT performance data from `schools.csv`.
- Identify schools excelling in **Math** (≥ 80% of the full 800 SAT score).
- Calculate the **total SAT score** per school.
- Find the **Top 10 high-performing schools** based on total SAT scores.
- Compute borough-wise statistics such as:
  - Average SAT Score  
  - Standard Deviation  
  - Number of Schools  
- Detect which borough shows the **highest variation** in SAT performance.

---

## 🧠 Key Insights
- Schools with average math scores above 640 are classified as **Best Math Schools**.  
- The project calculates each school's **Total SAT Score** = Math + Reading + Writing.  
- Top 10 schools are displayed in descending order of their total SAT score.  
- Borough-level statistics highlight the performance patterns across NYC.  
- The borough with the **largest standard deviation** indicates the widest performance gap among its schools.

---

## 📂 Dataset Description
**File:** `schools.csv`

**Expected Columns:**
| Column Name       | Description |
|--------------------|-------------|
| `school_name`      | Name of the school |
| `borough`          | Borough where the school is located |
| `average_math`     | Average Math SAT score (out of 800) |
| `average_reading`  | Average Reading SAT score (out of 800) |
| `average_writing`  | Average Writing SAT score (out of 800) |

---

## 🧩 Code Explanation

### 1️⃣ Load and Inspect Data
```python
import pandas as pd
schools = pd.read_csv("schools.csv")
schools.head()
