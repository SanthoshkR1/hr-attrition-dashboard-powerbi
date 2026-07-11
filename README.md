# hr-attrition-dashboard-powerbi

# HR Attrition Rate Dashboard (Power BI)

An interactive Power BI dashboard analyzing employee attrition trends across departments, 
job roles, education fields, salary bands, and tenure to help HR teams identify key drivers 
of employee turnover and support data-driven retention strategies.

## 📊 Dashboard Preview
![HR Attrition Dashboard](screenshots/dashboard.png)

## 🎯 Objective
Employee attrition is a major challenge for organizations, impacting cost, productivity, and 
morale. This dashboard was built to help HR stakeholders quickly identify which employee 
segments (department, role, tenure, salary band) are most at risk of attrition, enabling 
proactive retention planning.

## 🔑 Key Insights
- **Overall attrition rate: 16%** across 1,470 employees
- Highest attrition concentrated in employees with **0–5 years tenure**
- **Sales** and **Research & Development** departments show the highest attrition volume
- **Life Sciences** and **Medical** education fields report the highest attrition counts
- **Laboratory Technicians** and **Sales Executives** are the job roles most affected
- Employees in the **"Upto 5K"** salary slab show significantly higher attrition than higher salary bands

## 📈 Dashboard Features
- **KPI Cards** — Employee count, average monthly income, average age, average tenure, 
  total attrition, and attrition percentage
- **Attrition by Age Group** — Pie chart with average monthly income breakdown
- **Attrition by Department** — Donut chart
- **Attrition by Education Field & Department** — Stacked bar chart
- **Attrition by Years at Company** — Trend bar chart showing tenure-based risk
- **Attrition by Salary Slab** — Bar chart across salary bands
- **JobRole vs Department Matrix** — Cross-tabulated attrition breakdown by job role

## 🛠️ Tools & Technologies
- **Power BI Desktop** — Data modeling, DAX calculations, and visualization
- **DAX** — Custom measures for attrition rate, average metrics, and KPIs
- **Power Query** — Data cleaning and transformation

## 📁 Dataset
This project uses the [IBM HR Analytics Employee Attrition & Performance dataset] 
(https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset), 
containing 1,470 employee records with attributes such as department, job role, education, 
salary, age, and tenure.

## 📌 DAX Measures Used
```dax
Attrition Rate = 
DIVIDE(
    CALCULATE(COUNTROWS(HR_Data), HR_Data[Attrition] = "Yes"),
    COUNTROWS(HR_Data)
)

Sum of Attrition = 
CALCULATE(COUNTROWS(HR_Data), HR_Data[Attrition] = "Yes")

Average Monthly Income = AVERAGE(HR_Data[MonthlyIncome])
```
<img width="1311" height="741" alt="Screenshot 2026-07-11 122828" src="https://github.com/user-attachments/assets/765d5311-07e7-4bc3-b337-1d45c9316e52" />

