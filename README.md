# HR Employee Attrition – Statistical Analysis and Trend Identification

## Project Overview
This project focuses on performing statistical analysis and identifying employee attrition trends using an HR dataset containing 14,999 employee records.

The main objective is to understand employee attrition patterns, explore relationships between employee characteristics and attrition, and identify important factors that may require further investigation by HR teams.

## Objectives
- Perform descriptive statistical analysis.
- Analyse overall employee attrition.
- Identify attrition trends across departments and salary categories.
- Examine the relationship between working hours and employee attrition.
- Perform correlation analysis.
- Conduct hypothesis testing using statistical methods.
- Detect potential outliers using the IQR method.
- Provide data-driven findings and recommendations.

## Dataset Information
- Total Records: 14,999 employees
- Total Columns: 9
- Target Variable: `left`
  - 0 = Employee stayed
  - 1 = Employee left

## Analysis Performed

1. **Descriptive Statistics:** Mean, median, mode, standard deviation, variance, quartiles and IQR.
2. **Attrition Analysis:** Overall, department-wise, salary-wise and promotion-wise attrition.
3. **Working Hours Analysis:** Comparison of working hours between employees who stayed and left.
4. **Correlation Analysis:** Spearman correlation to identify relationships between numerical variables.
5. **Hypothesis Testing:** Welch's independent-samples t-test and Chi-square tests of independence.
6. **Outlier Detection:** IQR method to identify potential outliers.

## Key Findings

- Total employees analysed: 14,999.
- Employees who left: 3,571.
- Overall attrition rate: 23.81%.
- HR department recorded the highest attrition rate at 29.09%.
- Management department recorded the lowest attrition rate at 14.44%.
- Employees in the low-salary category had the highest attrition rate at 29.69%.
- Employees without a promotion in the last five years had an attrition rate of 24.20%.
- Employees who left worked an average of 207.42 hours per month, compared with 199.06 hours for employees who stayed.
- Statistical tests identified significant associations between attrition and salary, department and promotion history.

## Project Deliverables

- `HR_Statistical_Analysis_Report.docx` – Detailed statistical analysis report.
- `HR_Statistical_Analysis.xlsx` – Excel workbook containing statistical results.
- `HR_Analysis_Charts.zip` – Data visualization charts.
- `HR_Statistical_Analysis.ipynb` – Python analysis notebook.

## Recommendations

- Review salary structures and compensation policies.
- Improve employee career development and promotion opportunities.
- Investigate departments with higher attrition rates.
- Monitor employee workload and monthly working hours.
- Develop employee retention strategies based on further investigation.

## Conclusion

The statistical analysis identified several patterns associated with employee attrition, particularly salary category, department, promotion history and working hours.

These findings can help HR teams identify areas that require further investigation and support evidence-based employee retention strategies.

