# Employee Workforce & Performance Analysis

An Excel analysis of a simulated HR dataset (1,020 employees) that looks at where salary money goes, how performance ratings are spread, and whether pay, remote work, department or age are linked to performance.

**Full write-up:** [Notion case study](https://app.notion.com/p/3bd9ff07c43c80e7b762c91c6308c0a3)
**Tools:** Microsoft Excel (data cleaning, PivotTables, charts, dashboard) and statistical tests (chi-square, Kruskal-Wallis, Mann-Whitney U)

![Employee workforce dashboard](images/dashboard.png)

---

## Headline Results

- **Pending and Inactive staff take 65.6% of the salary bill.** Pending employees account for about £30.3M (35.7%) and Inactive employees about £25.4M (29.9%) of £84.8M in recorded salaries.
- **Pay does not follow performance.** Average salary is about £85k in every rating group, so Excellent-rated staff earn about the same as Poor-rated staff.
- **Remote and non-remote pay is almost the same.** Non-remote staff earn about 1.6% more (£85,842 vs £84,476), which is not statistically significant.
- **Ratings are evenly spread.** Average, Excellent and Good are each about 26% of employees, and Poor is about 21%.

## Business Questions

1. How much salary expenditure is associated with inactive employees?
2. What is the distribution of employee performance ratings?
3. Is employee salary associated with performance?
4. How do salary and performance differ between remote and non-remote employees?
5. Is employee status associated with remote-work status?
6. Which departments have the highest average performance?
7. Is age associated with remote-work status?
8. Is age associated with performance?

## Dataset

| Item | Details |
| --- | --- |
| Source | Kaggle (simulated employee records) |
| Date downloaded | 2026-08-07 |
| Records | 1,020 |
| Columns | 12 in the original file, 9 in the shared workbook |
| Join dates | 2020-01-01 to 2024-12-29 |
| Departments | 6 (Admin, Cloud Tech, DevOps, Finance, HR, Sales) |
| Regions | 6 (California, Florida, Illinois, Nevada, New York, Texas) |
| Currency | Not stated in the source; shown as £ in this project |

The original file contains names, emails and phone numbers. These were excluded from the analysis and are not included in this repository. The full column list is in the workbook's **Data Dictionary** sheet.

## Data Cleaning

| Issue | Result | Action |
| --- | --- | --- |
| Missing Age | 211 of 1,020 (20.7%) | Left blank; age analyses use available records |
| Missing Salary | 24 of 1,020 (2.4%) | Left blank; salary figures use recorded salaries only |
| Mixed Join_Date formats | Text and Excel dates | Converted to one date type |
| Combined Department_Region | e.g. `DevOps-California` | Split into Department and Region |
| Duplicates and outliers | None found | No action needed |
| Personal data | Names, emails, phone numbers | Excluded from analysis and removed from the shared files |

Each step is listed in the workbook's **Cleaning Log** sheet.

## Dashboard Charts

| Chart | What it shows |
| --- | --- |
| Employee Performance Rating Distribution | Share of employees in each rating |
| Average Salary by Performance Rating | Whether higher ratings earn more |
| Recorded Salary by Employee Status | Where salary spend goes: Active, Inactive, Pending |
| Remote Work Participation by Department | Remote vs non-remote split in each department |
| Salary Comparison: Remote vs Non-Remote | Pay gap between work arrangements |
| Average Salary by Age Group | How average pay changes from age 25 to 40 |

![Performance rating distribution](images/performance-distribution.png)
![Average salary by performance rating](images/avg-salary-by-performance.png)
![Recorded salary by employee status](images/salary-by-status.png)
![Remote work by department](images/remote-by-department.png)
![Remote vs non-remote salary](images/remote-vs-nonremote-salary.png)
![Average salary by age group](images/avg-salary-by-age.png)

## Other Findings

- **Departments:** Cloud Tech has the most "Good" ratings (33.6%), HR the most "Excellent" (29.8%), and Finance the most "Poor" (24.7%). The differences are small.
- **Remote work:** about half of employees in every age group, department and status work remotely. Age is not a strong factor.
- **Salary rises modestly with age (exploratory).** Average salary goes from about £83.1k at age 25 to about £88.5k at age 40. This is the only result below p = 0.05 out of seven tests, and it may not hold up after correcting for multiple tests.

## Statistical Validation

Significance tests were run to check whether the differences are larger than chance (threshold p < 0.05).

| Question | Test | p-value | Reading |
| --- | --- | --- | --- |
| Salary vs performance rating | Kruskal-Wallis | 0.70 | No significant difference |
| Salary: remote vs non-remote | Mann-Whitney U | 0.27 | No significant difference |
| Status vs remote work | Chi-square | 0.33 | No significant association |
| Performance by department | Chi-square | 0.53 | No significant association |
| Age vs remote work | Chi-square | 0.79 | No significant association |
| Age vs performance | Chi-square | 0.34 | No significant association |
| Salary by age group (exploratory) | Kruskal-Wallis | 0.039 | Significant at 5%, but not after correcting for multiple tests |

Apart from salary by age group, none of the differences are statistically significant. With seven tests, one result below 0.05 is within what chance alone can produce, so the patterns above are descriptive, not proven effects.

## Recommendations

1. **Resolve Pending and Inactive employees.** Assign them to active roles or end their contracts to reduce payroll that is not producing output.
2. **Review pay for performance.** Pay is flat across ratings, so linking pay to performance could improve motivation.
3. **Keep remote work flexible.** Pay and performance do not differ meaningfully by work arrangement.

## Limitations

- Age has 20.7% missing values and Salary 2.4%, so those analyses use available records only.
- Performance is a categorical rating, not a direct productivity measure, and how it was assigned is not documented.
- The data is simulated and observational, so it shows associations, not causes.
- The meanings of Active, Inactive and Pending are not defined in the source.
- Age is recorded in only four values (25, 30, 35, 40).

## Repository Structure

```
.
├── README.md
├── Employee_Workforce_Analysis.xlsx   # personal data removed
└── images/                            # dashboard and chart screenshots
```

| Workbook sheet | Purpose |
| --- | --- |
| Dataset Information | Source, size and purpose of the data |
| Dashboard | KPIs and six charts |
| Cleaned Data | Analysis-ready data (no names, emails or phone numbers) |
| Pivot Tables | Summaries behind every chart |
| Data Dictionary | Meaning and type of each column |
| Cleaning Log | Cleaning steps and data quality checks |

## Author

David George, Data Analytics Portfolio
