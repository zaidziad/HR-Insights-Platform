# HR Insights Platform — People Analytics Capstone

An interactive **Microsoft Power BI** decision-support suite developed for the **Digital Egypt Pioneers Initiative (DEPI) — Junior Data Analysis Track** (July 2026 – December 2026). The platform diagnoses the root causes of workforce attrition across **1,470 employees (2012–2022)** to address **\$19M in annual attrition payroll loss**.

## Project Overview
- **Scope:** 1,470 employee records | 3 departments (Technology, Sales, Human Resources) | 2012–2022
- **Payroll Exposure:** \$147M active annual payroll | \$19M lost to 237 exits (16.1% overall attrition)
- **Architecture:** 4-tier BI pipeline using Power Query (ETL), a relational Star Schema (`Fact_HR_Metrics`, `Dim_Employee`, `Dim_Date`), and 15+ dynamic DAX measures across 5 interactive report pages

## Key Findings & Root Causes
- **Onboarding Failure:** 33.0% of new hires exit within their first year (0–1 Year tenure — 121 of 237 total exits), compared to 5.5% attrition among 6–10 year veterans.
- **Burnout & Hiring Loop:** OverTime doubles attrition from 16.1% to 30.5%, and Frequent Travel + OverTime peaks at **41.9%**. Highest-risk roles are Sales Representative (39.8%) and Recruiter (37.5%).
- **Appraisal Blindness & Training Trap:** 0.51 rating gap (3.98 self vs. 3.47 manager) with 1,000 manager "Needs Improvement" reviews vs. 0 self-reviews; only 50.3% of training opportunities are utilized (35.65% zero-training rate).
- **Promotion Stagnation vs. Equity:** Gender pay gap is minimal (2.72%), but **55.0%** of employees have gone 3+ years without a promotion (peaking at 75.0% in HR Managers).
- **Culture vs. Job Design:** Environment Satisfaction averages **3.86**, while Job Satisfaction sits at **3.42** (declining from 3.78 in 2014 to 3.37 in 2022).
- **High-ROI Retention Lever:** Granting **Level 1 Stock Options** cuts OverTime attrition from **45.1% down to 17.4%** (and 15.8% at Level 2).

## Repository Structure
- `/dashboard` — Power BI Desktop report (`HR_Insights_Platform.pbix`)
- `/data` — Cleaned HR dataset source files
- `/docs` — Full technical documentation (DOCX/PDF) and 16:9 DEPI roadmap infographic
- `/presentation` — Executive capstone defense deck (PPTX/PDF)

## How to Run Locally
1. Ensure **Microsoft Power BI Desktop** (Windows 10/11 64-bit, 8 GB RAM+) is installed.
2. Clone this repository or download `dashboard/HR_Insights_Platform.pbix`:
   ```bash
   git clone https://github.com/zaidziad/HR-Insights-Platform.git
   ```
3. Open the `.pbix` file in Power BI Desktop.
4. If refreshing data locally, go to **Transform Data > Data Source Settings > Change Source**, point to your local `/data` folder, and click **Refresh**.
5. Use **Ctrl + Click** in Desktop view (or single click in Reading view) on the sidebar navigation buttons to switch across all 5 pages.

## Team Members
- **Ziad Mohamed Esmail Zaid** — Team Leader (Business Analysis & Executive Overview)
- **Mohamed Nabeeh Sayed Ahmed Ismail** — Data Engineer (Power Query ETL, Star Schema & Attrition Analytics)
- **Mahmoud Embaby Abdel Sattar Mohamed** — Data Analyst (DAX Measures & Performance/Training)
- **Ahmed Sayed Korashy** — KPI Specialist (Compensation Equity & Promotion Analysis)
- **Ziad Mohamed Zenhom Shebl** — UI/UX Designer (Visual Architecture & Satisfaction Analytics)
