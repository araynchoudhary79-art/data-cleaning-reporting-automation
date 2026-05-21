# Data Cleaning & Reporting Automation
### Internship Project #4 | Due: 29 May 2026

---

## Project Overview
Automate data cleaning and reporting workflows using Python. The pipeline takes a raw, messy sales CSV, cleans it systematically, analyses it, and exports both a PDF visual report and a multi-sheet Excel report.

---

## Project Structure
```
data_cleaning_project/
├── raw_sales_data.csv          ← Intentionally dirty input dataset (50 rows, 12 cols)
├── data_cleaning_automation.py ← Main pipeline script
├── cleaned_sales_data.csv      ← Auto-generated: cleaned output
├── sales_report.pdf            ← Auto-generated: visual PDF report (3 pages)
├── sales_report.xlsx           ← Auto-generated: Excel report (7 sheets)
└── README.md                   ← This file
```

---

## Dataset Description (`raw_sales_data.csv`)
50 rows of e-commerce sales data with **intentional data quality issues** including:

| Issue Type | Example |
|---|---|
| Duplicate rows | Order 1002 appears twice |
| Missing values | Blank Customer_Name, missing Total_Amount |
| String "N/A" | Quantity = "N/A" |
| Inconsistent casing | Region = "south" instead of "South" |
| Wrong email format | `kevin@` (invalid) |
| Mixed date formats | `01/20/2024` vs `2024-01-20` |
| Outlier values | Total_Amount = 999999 |
| Miscalculated totals | Total_Amount ≠ Qty × Unit_Price |

---

## Setup & Run

### 1. Install dependencies
```bash
pip install pandas matplotlib openpyxl
```

### 2. Run the pipeline
```bash
python data_cleaning_automation.py
```

That's it. All output files are generated automatically in the same folder.

---

## Pipeline Steps

### Step 1 — Load Data
Reads the CSV and prints shape and column info.

### Step 2 — Profile Data
Identifies all issues: missing values, duplicates, inconsistent casing, invalid emails, outliers.

### Step 3 — Clean Data (13 operations)
1. Remove duplicate rows
2. Replace string "N/A" → NaN
3. Standardise Region casing (title-case)
4. Standardise Customer_Name casing
5. Lowercase Customer_Email
6. Validate email format via regex → flag invalid emails
7. Fill missing Customer_Name → "Unknown Customer"
8. Parse Order_Date to unified datetime
9. Convert Quantity, Unit_Price, Total_Amount to numeric
10. Recalculate incorrect/missing Total_Amount = Qty × Price
11. Remove statistical outliers (IQR method on Total_Amount)
12. Drop rows with no Quantity
13. Add helper columns: Month, Week, Revenue_Band

### Step 4 — Analyse
- KPIs: Total Revenue, Orders, Avg Order Value, Unique Customers
- Revenue by Region, Category, Month
- Top 8 Products by Revenue
- Salesperson performance table
- Order Status distribution

### Step 5 — PDF Report
3-page PDF:
- **Page 1**: KPI Dashboard (7 metric cards)
- **Page 2**: Revenue charts (region bar, category bar, monthly trend, status pie)
- **Page 3**: Top products + salesperson table

### Step 6 — Excel Report
7-sheet Excel file:
- Cleaned Data, KPIs, By Region, By Category, Monthly Trend, Salesperson, Top Products

---

## Key Results (Sample Run)
| Metric | Value |
|---|---|
| Total Revenue | ₹5,91,000 |
| Total Orders | 41 |
| Avg Order Value | ₹14,415 |
| Top Region | South |
| Top Category | Electronics |
| Top Salesperson | Priya Mehta |

---

## Technologies Used
- **Python 3** — Core language
- **pandas** — Data loading, cleaning, transformation, analysis
- **matplotlib** — Charts and PDF generation
- **openpyxl** — Excel export (multi-sheet)

---

## Learning Outcomes
- ✅ Data preprocessing: handling missing values, duplicates, type errors
- ✅ Data validation: regex email checks, IQR outlier detection
- ✅ Automation: end-to-end pipeline with zero manual steps
- ✅ Reporting: auto-generated PDF + Excel with charts and summaries
- ✅ Efficiency: from dirty CSV → clean data + full report in seconds
