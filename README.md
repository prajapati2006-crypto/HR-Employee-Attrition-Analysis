# HR Analytics – Employee Attrition Analysis

## Project Overview
This project analyses employee attrition using Python to identify workforce patterns and understand which employee groups have higher attrition rates.

The objective is to help HR teams identify potential employee retention challenges and make data-informed decisions.

**Note:** This project uses a synthetically generated dataset for educational and portfolio purposes. The findings do not represent a real organisation.

## Business Problem
Employee attrition can increase recruitment costs, affect productivity and create workforce planning challenges.

This analysis explores employee characteristics and workplace factors associated with attrition to identify areas where HR management may need further investigation.

## Objectives
- Calculate the overall employee attrition rate.
- Analyse attrition across departments and job roles.
- Examine attrition across different age and income groups.
- Understand the relationship between overtime and attrition.
- Analyse job satisfaction and work-life balance.
- Examine employee tenure and retention patterns.
- Identify key business insights and provide recommendations.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Dataset
The dataset contains 1,000 employee records and 18 original columns.

Key attributes include:
- Employee ID
- Age
- Department
- Job Role
- Monthly Income
- Job Satisfaction
- Work-Life Balance
- Overtime
- Years at Company
- Attrition

Additional analytical columns:
- AgeGroup
- TenureGroup
- IncomeGroup
- Attrition_Numeric

## Project Workflow
1. Created and loaded the employee dataset.
2. Explored the dataset using Pandas.
3. Checked missing values and duplicate records.
4. Created a separate working copy.
5. Generated age, tenure and income groups.
6. Calculated HR performance indicators.
7. Performed department-wise and job-role-wise attrition analysis.
8. Analysed age, income, overtime and employee satisfaction.
9. Examined tenure and work-life balance.
10. Performed correlation analysis.
11. Created visualisations using Matplotlib and Seaborn.
12. Developed business insights and recommendations.
13. Exported the cleaned dataset.

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Employees | 1,000 |
| Employees Who Left | 169 |
| Employees Who Stayed | 831 |
| Attrition Rate | 16.90% |
| Retention Rate | 83.10% |

## Key Findings

1. **Department:** Human Resources recorded the highest attrition rate at 19.10%.
2. **Job Role:** Research Scientists had the highest attrition rate at 19.70%.
3. **Age Group:** Employees aged 20–29 recorded the highest attrition rate at 20.99%.
4. **Income:** Employees earning 10,000–14,999 recorded the highest attrition rate at 18.96%.
5. **Overtime:** Employees working overtime had a 30.13% attrition rate, compared with 10.90% for employees not working overtime.
6. **Job Satisfaction:** Employees with a satisfaction score of 1 had the highest attrition rate at 24.19%.
7. **Work-Life Balance:** Employees with a score of 1 had the highest attrition rate at 18.82%.
8. **Tenure:** Employees with 0–2 years of service recorded the highest attrition rate at 24.68%.

## Business Recommendations

- Review overtime schedules and workload distribution.
- Improve onboarding and mentorship for new employees.
- Conduct employee satisfaction surveys.
- Investigate department-specific retention challenges.
- Provide career development and training opportunities.
- Introduce initiatives to support employee well-being.

## Visualisations
The project includes:
- Department-wise attrition bar chart.
- Job-role-wise attrition chart.
- Age-group attrition chart.
- Income-group attrition chart.
- Overtime attrition chart.
- Job satisfaction attrition chart.
- Work-life balance attrition chart.
- Tenure-wise attrition chart.
- Correlation heatmap.

## Project Files

- `HR_Employee_Attrition_Analysis.ipynb` – Complete Python analysis and visualisations.
- `hr_employee_attrition_dataset.csv` – Original synthetic dataset.
- `hr_employee_attrition_cleaned.csv` – Processed dataset with additional analytical columns.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates how Python can be used for HR analytics, data exploration, data cleaning, exploratory data analysis (EDA), data visualisation and business insight generation.

The analysis highlights overtime, early employee tenure and job satisfaction as areas worth investigating when developing employee retention strategies.

**Disclaimer:** All employee records are synthetically generated. Observed patterns are illustrative and should not be interpreted as evidence of real-world causal relationships.