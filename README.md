HR Attrition Analytics Dashboard (Power BI)

An interactive 4-page Power BI dashboard that analyzes 1,470 employees to answer one question: who leaves, and under what conditions? The project ends with data-backed recommendations for HR.

Overview

Executive Summary

237 of 1,470 employees (16.12%) left the company. Attrition is not spread evenly. It is concentrated in a clear profile: young, single, lower-paid employees in sales roles who work overtime or travel often.

Risk factor	Attrition rate	Compared with
Sales Representatives	39.76% (33 of 83)	16.12% company average
Age 18-24	39.18%	about 10% for ages 35-54
Works overtime	30.53%	10.44% without overtime
Poor work-life balance	31.3%	14.2%-17.6% for the other ratings
Frequent business travel	24.91%	8.00% with no travel
No stock options	24.41%	9.40% / 7.59% at levels 1-2

Two more signals point the same way:

Pay: leavers earned $4.8K per month on average, versus $6.8K for employees who stayed.
Marital status: single employees are 32% of the workforce but 51% of all leavers.
Business Questions Answered
How big is the attrition problem, and where is it? 16.12% overall; highest in Sales (20.63%) and Human Resources (19.05%), lowest in R&D (13.84%).
Which roles and age groups are most at risk? Sales Representatives (39.76%), Laboratory Technicians (23.94%) and HR staff (23.08%); ages 18-24 (39.18%), then 25-34 (20.22%).
Do working conditions matter? Yes. Overtime, frequent travel and poor work-life balance each go with a much higher attrition rate.
Does pay matter? Leavers earned about $2K less per month, and attrition is highest for employees with no stock options.
Who works here? Average age 36.9, 11.3 total working years, 2.7 previous companies, 60% male and 40% female.
Detailed Findings
Who leaves
Job role: Sales Representative (39.76%), Laboratory Technician (23.94%), Human Resources (23.08%), Sales Executive (17.48%), Research Scientist (16.10%). The lowest are Research Directors (2.50%) and Managers (4.90%).
Age: attrition falls from 39.18% (18-24) to about 10% at 35-54, then rises again to 15.94% at 55+.
Tenure: leavers stayed 5.1 years on average, versus 7.0 years for the whole workforce.
Marital status: of the 237 leavers, 120 were single (50.63%), 84 married (35.44%) and 33 divorced (13.92%).
Working conditions
Overtime is the largest single gap: 30.53% versus 10.44%, about 3x higher.
Business travel shows a clear gradient: frequent travel 24.91%, rare travel 14.96%, no travel 8.00%.
Work-life balance: employees rating it "Bad" leave at 31.3%; the other ratings range from 14.2% to 17.6%.
Compensation
Monthly income rises steadily with job level, from $2.8K (level 1) to $19.2K (level 5).
Stayed vs left: $6.8K vs $4.8K average monthly income.
Stock options: attrition is highest at level 0 (24.41%) and lowest at levels 1-2 (9.40% and 7.59%). Level 3 is 17.65%, so the effect is not a straight line.
Workforce profile
673 married (45.78%), 470 single (31.97%), 327 divorced (22.24%).
43% of employees live within 5 km of work.
581 employees show 0 years since their last promotion; 215 have waited 6+ years.
Recommendations
Review overtime policy, starting with Sales. Overtime has the biggest gap in the data (about 3x).
Build a retention plan for early-career sales staff. Sales Representatives and employees aged 18-24 have the highest attrition (around 39-40%).
Review pay and stock options at lower job levels. Leavers earn about $2K less per month, and attrition is highest with no stock options.
Reconsider heavy travel requirements. Frequent travellers leave at about 3x the rate of non-travellers.
Monitor work-life balance. A "Bad" rating goes with attrition about twice as high as other ratings.
Dashboard Pages
Page	What it shows
Overview	KPIs (headcount, attrition rate, average income, tenure, job satisfaction); attrition by department; headcount by job role, age group and education field; gender split
Attrition	Employees left, attrition rate and tenure of leavers; attrition by job role, age group, overtime, business travel and marital status
Compensation	Income by job level and stayed vs left; satisfaction by department; attrition by work-life balance and stock option level
Employee Profile	Marital status, education level, distance from home, age and income, years at company, years since last promotion

Interactivity: sidebar page navigation, cross-filtering between visuals, Department / Gender / Age Group slicers and a Reset button on the Attrition page.

Screenshots
Overview	Attrition
Overview	Attrition
Compensation	Employee Profile
Compensation	Employee Profile
Demo Video

Watch the walkthrough

How It Was Built
Data
Source: IBM HR Analytics Employee Attrition & Performance dataset (public, available on Kaggle). It is a fictional dataset created by IBM data scientists.
Size: 1,470 rows and 35 columns, loaded into a single HR table.
Data preparation

Added readable and banded fields on top of the raw columns so charts show categories in a logical order:

Age Group: 18-24, 25-34, 35-44, 45-54, 55+
Tenure Group: 0-2, 3-5, 6-10, 11-20, 21+ years
Distance Group: 0-5, 6-10, 11-20, 21+ km
Promotion Group: 0, 1-2, 3-5, 6+ years since last promotion
Attrition Status (Stayed / Left), Travel Frequency, WLB Level, Education Level: text labels for coded values
DAX measures

16 measures drive the KPI cards and charts:

Group	Measures
Headcount and attrition	Total Employees, Employees Left, Attrition Rate
Tenure	Avg Tenure, Avg Tenure of Leavers, Avg Total Working Years, Avg Companies Worked
Pay and growth	Avg Monthly Income, Avg Salary Hike %, Avg Years Since Promotion, Avg Performance Rating
Satisfaction	Avg Job Satisfaction, Avg Environment Satisfaction, Avg Work Life Balance
Profile	Avg Age, Avg Distance From Home
Design
Dark theme with a custom colour palette (cyan #22D3EE, purple #8B5CF6, pink #F472B6, amber #FBBF24); pink highlights the highest-risk bar in a chart.
Custom background image per page, with KPI cards and charts placed on top.
Canvas size 1920 x 1080 (16:9).
Limitations
The dataset is fictional and a snapshot, so findings show patterns, not causes.
Risk factors overlap (for example overtime, age, job level and role), so each result should be read as an association, not an independent effect.
Small groups, such as Sales Representatives (83 employees), give less stable percentages.
Repository Structure
├── hr.pbix              # Power BI report (data is embedded)
├── screenshots/         # dashboard page previews
└── README.md
How to Open
Download hr.pbix.
Open it in Power BI Desktop (free).

Tools
Power BI · DAX · Power Query

Author
Ramiz Sultanov 
https://www.linkedin.com/in/ramiz-sultanov/
