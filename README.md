# 🏦 Home Loan Approval Analysis (BFSI Domain)

An end-to-end data analytics project analyzing **614 home loan applications** across urban, semi-urban, and rural areas to identify what drives loan approvals, pinpoint high-value customer segments, and surface lending risk.

---

## 📌 Business Problem
A housing finance company receives a high volume of home loan applications but faces a significant rejection rate. Management wants to answer:

> *"How can the company use its loan application data to understand what drives loan approval, identify its best customer segments, and improve its lending strategy?"*

---

## 🛠️ Tools & Workflow
* **Python & GLACIER (AI Data Analyst Assistant):** Audited missing values and duplicates, imputed nulls, standardized column names (`snake_case`), converted loan amounts to rupees (`₹`), and created `loan_term_years`.
* **Microsoft Excel:** Used pivot tables, formulas (`COUNTIF`, `AVERAGEIFS`, percentages), and summary tables to answer all 6 key business questions.
* **Power BI:** Built an interactive dashboard with KPI cards, segment visuals, and slicers for filtering.
* **Reporting & Presentation:** Compiled findings, data-cleaning audit logs, and recommendations into a stakeholder PDF report and slide deck.

---

## 🧹 Data Cleaning Summary (Executed with GLACIER)
| Step | Column / Target | Action Taken |
| :--- | :--- | :--- |
| 1 | Dataset Audit | Verified **614 rows × 13 columns**, **149 missing values** across 7 columns, and **0 duplicate rows** |
| 2 | `LoanAmount` | Filled nulls with **median**, multiplied by `1,000` (to convert to `₹`), renamed to `loan_amount_(₹)` |
| 3 | `Loan_Amount_Term` | Filled nulls with **mode**, cast to integer, renamed to `loan_term_months`, derived `loan_term_years` |
| 4 | `Credit_History` | Mapped `1.0` → `Good`, `0.0` → `Bad`, missing → `Unknown`; renamed to `credit_history` |
| 5 | `Gender` & `Married` | Filled missing values with column **mode** |
| 6 | `Dependents` | Filled missing values with `Unknown` and preserved as text to keep `3+` |

---

## 📊 Key Findings (Q1–Q6)

| Question | Key Insight |
| :--- | :--- |
| **Q1. Overall Approval Rate** | **68.73%** approved (`422`) vs. **31.27%** rejected (`192`) |
| **Q2. Credit History Impact** | **Good:** `79.58%` (`378/475`) \| **Unknown:** `74.00%` (`37/50`) \| **Bad:** `7.87%` (`7/89`) |
| **Q3. Income, Loan Amount & Term** | Median loan amount (**₹128,000**) and term (**30 years**) are identical for both groups; approved applicants have higher median co-applicant income (**₹1,239.50** vs. **₹268.00**) |
| **Q4. Demographics & Property Area** | Highest approval rates: **Semiurban** (`76.82%`), **Graduates** (`70.83%`), **Married** (`71.82%`), **2 dependents** (`75.25%`) |
| **Q5. Co-Applicant Effect** | With co-applicant: **71.85%** approved (`245/341`) vs. Solo: **64.84%** (`177/273`) |
| **Q6. Best & Riskiest Segments** | **Best Approval:** Good + Semiurban (**87.70%**, `164/187`) \| **Highest Avg Loan:** Unknown + Urban (**₹188,650**) \| **Riskiest:** Bad + Urban (**3.23%**, `1/31`) |

---

## 💡 Business Recommendations
1. **Focus Growth on Good-Credit Semiurban Applicants:** Streamline onboarding for the lowest-risk, highest-converting segment (**87.70%** approval).
2. **Mandate Credit Checks for Unknown-Credit Applicants:** Especially in Urban areas, where this group averages the largest loan size (**₹188,650**).
3. **Tighten Controls on Bad-Credit Applications:** With a **92.13%** rejection rate overall, require collateral or alternative credit-rebuilding products.
4. **Promote Joint Applications:** Adding a co-applicant lifts approval probability by **7.01 percentage points**.
5. **Tailor Products for Graduates & Rural Borrowers:** Balance higher loan demand in Rural areas (**₹151,447** avg) against lower approval rates (**61.45%**).

---

## 📁 Repository Structure
```text
├── Home_loan_dataset(Uncleaned).csv          # Raw dataset (614 rows × 13 columns)
├── Home_Loan_Dataset(Cleaned).csv            # Cleaned dataset (0 missing values)
├── Home_Loan_Dataset(cleaned).xlsx           # Excel analysis workbook (Q1–Q6)
├── Home Loan Approval Dashboard.pbix         # Interactive Power BI dashboard
├── Home-Loan-Approval-Analysis PPT.pdf       # Stakeholder presentation deck
├── Home_Loan_Approval_Analysis_Report.pdf    # Full project report (with GLACIER audit)
├── Problem statement and Deliverables.txt    # Original project brief
└── Trash Data.csv                            # Backup/scratch raw copy
