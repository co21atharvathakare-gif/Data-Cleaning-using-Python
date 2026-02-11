## 📌 Project Overview
Real-world data is messy. This project demonstrates a comprehensive data cleaning workflow using **Python** and **Pandas** to transform a raw, inconsistent dataset of 2,000 employment records into a reliable format for analysis.

The dataset initially contained significant gaps (missing values), casing inconsistencies, and redundant categories that hindered accurate reporting.

## 🔍 Initial Data Audit
An initial inspection of the `Messy_Employment_India_Dataset.csv` revealed:
* **Missing Values:** `Years of Experience` was missing **51%** of its data; `Monthly Salary` was missing **~19%**.
* **Categorical Noise:** Inconsistent casing (e.g., `employed`, `EMPLOYED`, `Employed`) and varied delimiters in `Age Group` (e.g., `25_34` vs `25-34`).
* **Industry Redundancy:** Multiple labels for the same sector, such as `Tech`, `Technology`, and `Tech ` (with trailing spaces).

---

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Libraries:** Pandas, NumPy, Matplotlib
* **Environment:** Jupyter Notebook

---

## 🧹 Data Cleaning Pipeline

The project follows a structured cleaning process:

### 1. Standardization & Normalization
To ensure group consistency, I applied string manipulation techniques:
* **Casing:** Capitalized the first letter of values in `Status`, `AI Risk`, `Location`, and `Education`.
* **Category Merging:** * Unified `Age Group` formats to use hyphens (e.g., `25-34`).
    * Standardized `Education` levels (e.g., merging `Phd`, `Ph.d` into `Ph.D`).
    * Consolidated `Industry` sectors (e.g., merging `Healthcare` into `Health`, and `Tech` into `Technology`).

### 2. Handling Missing Values
Instead of simply dropping rows, I used context-aware imputation:
* **Categorical:** Filled missing values in `Status`, `Industry`, `Location`, and `AI Risk` with **"Unknown"**.
* **Mode Imputation:** Used the most frequent value for `Age Group` and `Education`.
* **Years of Experience:** * Filled missing values with `0`.
    * **Feature Engineering:** Added an `Experience_Missing` indicator column (binary) to flag records where experience was originally unknown, preserving data integrity for future models.

### 3. Verification & Analysis
After cleaning, I performed a sanity check by grouping the data:
* Calculated the **Average Monthly Salary by Age Group**.
* Verified that the dataset was ready for visualization by plotting the salary distribution using **Matplotlib**.

---

## 📈 Key Results
* **Data Completeness:** Reduced null values across all columns to 0%.
* **Integrity:** Removed categorical duplicates, ensuring accurate counts for Industry and Education reports.
* **Insights:** Identified that the **55+** age group holds the highest average monthly salary (~78,588 INR).


---

## 🎯 Key Learnings
* **The Importance of Imputation:** Learned when to use "Unknown" versus statistical measures like Mode.
* **Feature Engineering during Cleaning:** Creating indicator columns (like `Experience_Missing`) is crucial to avoid losing information during preprocessing.
* **String Cleaning:** Mastered regex and string replacement to handle real-world "human-entry" errors.

---

