# World Layoffs SQL Analysis

## 📌 Repository Name
**world-layoffs-sql-analysis**

## 📊 Project Overview
This project focuses on **data cleaning and exploratory data analysis (EDA)** of a global layoffs dataset using **SQL**.
It uncovers trends in layoffs across companies, industries, countries, funding stages, and time periods.

The project demonstrates real-world SQL skills commonly used in data analyst and data engineer roles.

---

## 🗂️ Project Structure
```
world-layoffs-sql-analysis/
│
├── data/
│   └── layoffs.csv                 # Raw dataset
│
├── sql/
│   ├── world_layoffs.sql            # Data cleaning & staging queries
│   └── exploratory_analysis.sql     # Exploratory data analysis queries
│
└── README.md
```

---

## 🧹 Data Cleaning Steps
The `world_layoffs.sql` file performs:
- Removal of duplicate records using window functions
- Standardization of company, industry, and country names
- Date format conversion
- Handling missing and null values
- Creation of clean staging tables

---

## 🔍 Exploratory Data Analysis
The analysis includes:
- Companies with the highest total layoffs
- Layoffs by industry and country
- Yearly and monthly layoff trends
- Top companies per year based on layoffs
- Rolling totals using window functions

---

## 🛠️ SQL Concepts Used
- Common Table Expressions (CTEs)
- Window Functions (`ROW_NUMBER`, `DENSE_RANK`, rolling totals)
- Aggregate Functions (`SUM`, `AVG`, `MAX`)
- Date manipulation
- Data standardization techniques

---

## ▶️ How to Run
1. Import `layoffs.csv` into your SQL database.
2. Run `world_layoffs.sql` to clean and prepare the data.
3. Execute `exploratory_analysis.sql` to perform analysis.
4. Review query outputs for insights.

---

## 💻 Tools & Technologies
- SQL (MySQL compatible)
- CSV Dataset

---

## 👤 Author
**Your Name**  
GitHub: https://github.com/vishalyadav0403

---

## 📄 License
This project is licensed under the **MIT License**.
