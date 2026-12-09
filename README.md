<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# HR Attrition Dashboard (Excel)

### Who leaves, from where and at what stage, on one interactive page

![Excel](https://img.shields.io/badge/Microsoft%20Excel-Dashboard-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Pivot tables](https://img.shields.io/badge/PivotTables-Slicers-0E7490?style=for-the-badge)
![HR analytics](https://img.shields.io/badge/Domain-HR%20Analytics-63A537?style=for-the-badge)

**AMDOR Analytics Data Science Programme &nbsp;·&nbsp; Excel project**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**What stands out**](#what-stands-out) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

A company is losing staff and wants to know where. **Which groups of employees leave most, and what do they have in common?**

## Key results

| Measure | Value |
|---|---|
| Employees | **1,470** (882 male, 588 female) |
| Leavers | **237**, an attrition rate of **16%** |
| Average age | 37 |
| Departments | 3: Research & Development, Sales, Human Resources |
| Leavers by gender | 150 male (17.0% of men) and 87 female (14.8% of women) |
| Overtime | Employees working overtime left at 30.5%, against 10.4% for those who did not |

## The dashboard

One page with headline cards, a gender and attrition slicer, and twelve charts: employees and leavers by age group, department, job level, job role, education, marital status, business travel and job satisfaction.

<div align="center">
<img src="assets/hr_attrition_dashboard.png" alt="HR attrition dashboard built in Excel" width="900">
</div>

## What stands out

Rates are leavers divided by headcount, recalculated from the raw data in `data/`.

| Group | Leavers | Headcount | Attrition rate |
|---|---|---|---|
| Works overtime | 127 | 416 | **30.5%** |
| No overtime | 110 | 1,054 | 10.4% |
| Travels frequently | 69 | 277 | **24.9%** |
| Travels rarely | 156 | 1,043 | 15.0% |
| Does not travel | 12 | 150 | 8.0% |
| Single | 120 | 470 | **25.5%** |
| Married | 84 | 673 | 12.5% |
| Divorced | 33 | 327 | 10.1% |
| Age 18-25 | 44 | 123 | **35.8%** |
| Age 26-35 | 116 | 606 | 19.1% |
| Age 36-45 | 43 | 468 | 9.2% |
| Job Level 1 | 143 | 543 | **26.3%** |
| Job Level 2 to 5 | 94 | 927 | 10.1% |
| Sales Representative | 33 | 83 | **39.8%** |
| Laboratory Technician | 62 | 259 | 23.9% |
| Research Director | 2 | 80 | 2.5% |
| Sales department | 92 | 446 | 20.6% |
| Human Resources department | 12 | 63 | 19.0% |
| Research & Development department | 133 | 961 | 13.8% |

- **Overtime is the strongest single signal.** Employees who work overtime leave at three times the rate of those who do not.
- **Early-career, junior and single employees leave most.** Leavers had a median monthly income of 3,202 against 5,204 for stayers, and a median of 3 years at the company against 6.
- **Counts can mislead.** Research & Development has the most leavers (133, 56%) simply because it is the biggest department. Its rate (13.8%) is the lowest of the three. Sales has the highest rate (20.6%).
- **Job satisfaction matters in the expected direction.** Attrition is 22.8% at satisfaction level 1 and 11.3% at level 4. The dashboard shows only counts, which hides this.
- **Gender is a small difference:** 17.0% of men and 14.8% of women left.

## Limits

- The dashboard charts show counts of leavers. Counts follow group size, so use the rates above to compare groups.
- These are associations in one snapshot. Overtime, travel and income move together, and none is shown to cause people to leave.
- The data has no dates, so it cannot show trends or when people left.
- Rates for small groups (for example Research Director, 80 employees) rest on few cases.

## Files

| File | Purpose |
|---|---|
| `data/Amdor_Analytics_Attrition.csv` | Employee data used for the dashboard (1,470 rows, 35 columns) |
| `assets/hr_attrition_dashboard.png` | Screenshot of the Excel dashboard |
| `assets/amdor_logo.png` | Logo |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
