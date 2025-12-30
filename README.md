## 📌 Project Overview
This project demonstrates an **end-to-end Power Query workflow**, starting from raw, messy data and transforming it into a **clean, optimized, business-ready dataset** using professional data preparation techniques.

The goal of this project is to showcase **real-world data cleaning, validation, optimization, and modeling skills** exactly as performed by data analysts in industry.

---

## 🎯 Objectives
- Practice Power Query from **beginner to advanced level**
- Handle **realistic messy data scenarios**
- Apply **best practices used in corporate environments**
- Build a **report-ready final dataset**
- Demonstrate **analyst-style thinking**, not just tool usage

---

## 📂 Dataset Description
The dataset contains **2000 rows** and intentionally includes a wide range of data quality issues to simulate real-world data.

### Key Challenges Included
- Duplicate primary keys  
- Nulls vs blanks vs invalid values  
- Mixed data types (text, numbers, dates)  
- Invalid dates and timestamps  
- Inconsistent categories (country, gender, status)  
- Free-text noise  
- Boolean values in multiple formats  
- Unicode and special characters  

This makes the dataset ideal for **A–Z Power Query practice**.

---

## 🛠️ Tools & Technologies
- **Power BI Desktop**
- **Power Query (M Language)**
- CSV data source

---

## 🧱 Project Structure
The project follows a **professional query-layered approach**:

```

RAW_Customers
│
├── CLEAN_Customers
│   ├── Text cleaning
│   ├── Null handling
│   ├── Conditional logic
│   ├── Validation flags
│
└── FINAL_Customers
├── Business logic
├── Optimized steps
├── Reporting-ready schema

```

---

## 🔄 Project Phases

### 🔹 Phase 1 – Data Profiling & Understanding
- Enabled column quality, distribution, and profile
- Identified nulls, errors, and inconsistencies
- Fixed data types while **preserving errors**
- Avoided premature cleaning

**Key Skill:** Data understanding before transformation

---

### 🔹 Phase 2 – Data Cleaning & Standardization
- Cleaned text (Trim, Clean, Proper Case)
- Standardized categorical values
- Safely handled invalid dates and numbers
- Differentiated between nulls, blanks, and placeholders
- Created normalized columns instead of overwriting raw data

**Key Skill:** Safe, reversible transformations

---

### 🔹 Phase 3 – Validation & Business Logic
- Identified and handled duplicate records correctly
- Created business flags (e.g., paying customer, high-risk account)
- Built validation columns instead of deleting data
- Applied Group By for aggregation and analysis

**Key Skill:** Business-driven data preparation

---

### 🔹 Phase 4 – Optimization & Final Model
- Separated RAW, CLEAN, and FINAL queries
- Removed unnecessary columns
- Reordered and renamed columns for reporting
- Optimized query steps for performance
- Disabled load for non-reporting queries

**Key Skill:** Production-ready Power Query modeling

---

## 📊 Final Output
The final dataset:
- Has a **unique primary key**
- Contains **no errors**
- Uses consistent data types
- Includes meaningful business flags
- Is optimized for Power BI visuals and reporting

---

## 💡 Key Learnings
- Power Query is not just a cleaning tool — it’s a **data modeling engine**
- Errors should be **understood, not hidden**
- Flags are better than deletions
- Query structure and step order impact performance
- Professional analysts separate raw, clean, and final layers

---

## 📁 Repository Contents
- `power_query_practice_dataset_extreme_2000_rows.csv`
- Power BI file (`.pbix`)
- README.md

---

## 🧠 Who This Project Is For
- Aspiring Data Analysts
- Power BI beginners to intermediates
- Anyone wanting **real-world Power Query practice**
- Portfolio building for analytics roles

---

## 📬 Author
**Varrun Vashisht**  
Data Analytics & Power BI Learner  
Focused on building strong foundations in data cleaning, transformation, and analytics.

---

⭐ If you found this project useful, feel free to star the repository!
```
