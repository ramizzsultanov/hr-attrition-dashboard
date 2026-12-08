# HR Attrition Analytics Dashboard (Power BI)

An interactive 4-page Power BI dashboard analyzing **1,470 employees** to answer one core question: **who leaves, and under what conditions?** The project concludes with data-backed retention recommendations for HR.

---

## Executive Summary

**237 of 1,470 employees (16.12%)** left the company. Attrition is concentrated in a clear profile: **young, single, lower-paid employees in sales roles who work overtime or travel frequently.**

| Risk Factor | Attrition Rate | Comparison Baseline |
| :--- | :--- | :--- |
| **Sales Representatives** | **39.76%** (33 of 83) | 16.12% company average |
| **Age 18–24** | **39.18%** | ~10% for ages 35–54 |
| **Poor Work-Life Balance** | **31.30%** | 14.2%–17.6% for other ratings |
| **Works Overtime** | **30.53%** | 10.44% without overtime |
| **Frequent Business Travel** | **24.91%** | 8.00% with no travel |
| **No Stock Options** | **24.41%** | 9.40% (Level 1) / 7.59% (Level 2) |

### Additional Key Signals
* **Compensation:** Leavers earned **$4.8K/month** on average, compared to **$6.8K/month** for employees who stayed.
* **Marital Status:** Single employees make up **32%** of the workforce but account for **51%** of all leavers.

---

## Business Questions Answered

1. **How big is the attrition problem, and where is it concentrated?**  
   Overall attrition is **16.12%**, highest in **Sales (20.63%)** and **Human Resources (19.05%)**, and lowest in **R&D (13.84%)**.
2. **Which roles and age groups carry the highest risk?**  
   **Sales Representatives (39.76%)**, **Laboratory Technicians (23.94%)**, and **HR staff (23.08%)** lead by role; **ages 18–24 (39.18%)** and **25–34 (20.22%)** lead by age.
3. **Do working conditions affect attrition?**  
   Yes. Overtime, frequent business travel, and poor work-life balance are each associated with substantially higher turnover.
4. **Does compensation matter?**  
   Yes. Leavers earned roughly **$2K less per month** on average, and turnover is highest among employees with no stock options.
5. **What does the baseline workforce look like?**  
   Average age **36.9**, **11.3** total working years, **2.7** previous companies, and a **60% male / 40% female** split.

---

## Detailed Findings

### Who Leaves
* **Job Role:** Highest in Sales Representatives (39.76%), Laboratory Technicians (23.94%), HR (23.08%), Sales Executives (17.48%), and Research Scientists (16.10%); lowest in Research Directors (2.50%) and Managers (4.90%).
* **Age:** Drops from **39.18%** (18–24) to roughly **10%** (35–54), then rises to **15.94%** (55+).
* **Tenure:** Leavers stayed **5.1 years** on average versus **7.0 years** across the workforce.
* **Marital Status:** Of the 237 leavers, **120 were single (50.63%)**, **84 married (35.44%)**, and **33 divorced (13.92%)**.

### Working Conditions
* **Overtime:** **30.53%** vs. **10.44%** (~3x higher)—the single largest gap in the dataset.
* **Business Travel:** Clear upward gradient from no travel (**8.00%**) to rare travel (**14.96%**) to frequent travel (**24.91%**).
* **Work-Life Balance:** Employees rating it *"Bad"* leave at **31.30%**, compared to **14.2%–17.6%** across other ratings.

### Compensation & Workforce Profile
* **Monthly Income:** Increases steadily by job level from **$2.8K** (Level 1) to **$19.2K** (Level 5), with leavers averaging **$4.8K** vs. **$6.8K** for stayers.
* **Stock Options:** Highest attrition at **Level 0 (24.41%)** and lowest at **Levels 1–2 (9.40% and 7.59%)**, while **Level 3 (17.65%)** shows a non-linear pattern.
* **Workforce Demographics:** **673 married (45.78%)**, **470 single (31.97%)**, **327 divorced (22.24%)**; **43%** live within 5 km of work; **581** have 0 years since last promotion, while **215** have waited 6+ years.

---

## HR Recommendations

1. **Review overtime policies, starting with Sales** — overtime shows the largest turnover gap (~3x).
2. **Create a targeted retention plan for early-career sales talent** — Sales Representatives and ages 18–24 experience ~39%–40% attrition.
3. **Audit pay and stock option allocation at lower job levels** — leavers earn ~$2K less per month and lack stock options.
4. **Re-evaluate heavy travel expectations** — frequent travelers leave at roughly 3x the rate of non-travelers.
5. **Track work-life balance closely** — *"Bad"* ratings align with roughly double the attrition rate of other levels.

---

## Dashboard Pages & Interactivity

| Page | Key Focus |
| :--- | :--- |
| **Overview** | Core KPIs (headcount, attrition rate, avg income, tenure, job satisfaction); attrition by department; headcount by role, age group, education field, and gender |
| **Attrition** | Leavers count, attrition rate, and leaver tenure; breakdowns by job role, age group, overtime, business travel, and marital status |
| **Compensation** | Income by job level and attrition status; satisfaction by department; attrition by work-life balance and stock option level |
| **Employee Profile** | Marital status, education level, distance from home, age/income, company tenure, and years since last promotion |

* **Interactive Features:** Sidebar page navigation, cross-filtering across visuals, **Department / Gender / Age Group** slicers, and a **Reset** button on the Attrition page.

---

## How It Was Built

### Data & Preparation
* **Dataset:** Public *IBM HR Analytics Employee Attrition & Performance* dataset on Kaggle (**1,470 rows**, **35 columns**, fictional IBM data science dataset) loaded into a single HR table.
* **Banding & Labels:** Added ordered groupings and readable text labels for **Age Group** (`18–24`, `25–34`, `35–44`, `45–54`, `55+`), **Tenure Group** (`0–2`, `3–5`, `6–10`, `11–20`, `21+` yrs), **Distance Group** (`0–5`, `6–10`, `11–20`, `21+` km), **Promotion Group** (`0`, `1–2`, `3–5`, `6+` yrs), **Attrition Status**, **Travel Frequency**, **WLB Level**, and **Education Level**.

### DAX Measures (16 Total)
* **Headcount & Attrition:** `Total Employees`, `Employees Left`, `Attrition Rate`
* **Tenure:** `Avg Tenure`, `Avg Tenure of Leavers`, `Avg Total Working Years`, `Avg Companies Worked`
* **Pay & Growth:** `Avg Monthly Income`, `Avg Salary Hike %`, `Avg Years Since Promotion`, `Avg Performance Rating`
* **Satisfaction:** `Avg Job Satisfaction`, `Avg Environment Satisfaction`, `Avg Work Life Balance`
* **Profile:** `Avg Age`, `Avg Distance From Home`

### Design & Visuals
* **Theme & Palette:** Dark theme on a **1920 × 1080 (16:9)** canvas with custom page backgrounds, using **cyan (`#22D3EE`)**, **purple (`#8B5CF6`)**, **pink (`#F472B6`)**, and **amber (`#FBBF24`)**, where pink highlights highest-risk bars.
* **Previews & Walkthrough:** Screenshots are stored in `screenshots/` (Overview, Attrition, Compensation, Employee Profile), alongside a demo walkthrough link.

---

## Limitations

* **Snapshot & Fictional Data:** Reflects correlations and patterns in a static dataset rather than proven causation.
* **Overlapping Risk Factors:** Variables such as age, job level, role, and overtime interact, so each metric should be read as an association rather than an isolated effect.
* **Small Sample Sizes:** Narrow segments like Sales Representatives (**83 employees**) have higher percentage variance.

---

## Repository Structure

```text
├── hr.pbix              # Power BI report (data embedded)
├── screenshots/         # Dashboard page preview images
└── README.md
