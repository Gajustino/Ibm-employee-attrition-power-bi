# Power BI Dashboard — IBM Employee Attrition Analysis  

This project was developed to analyze, visualize, and present in a clear and interactive way the main indicators related to employee turnover at IBM, helping to identify patterns and factors that influence employee departures.  

I used **Power BI** to transform raw data into a modern and functional executive dashboard, allowing HR managers and People Analytics teams to quickly understand key metrics.  

**[Click here to view the Dashboard on Power BI](https://app.powerbi.com/view?r=eyJrIjoiMDY2YTNjNmItNDNjMC00YTMyLTgwMDMtYmY4ZDg4MWJlYTk2IiwidCI6Ijc5YzcwOGI2LWRkODMtNDgwYS04ZDNkLTI5YTYyZTg3N2IyMSJ9&pageName=aaa6ed3fb422a178533d)**  

---

## Objective  
Create an interactive dashboard to monitor the company’s turnover rate and support decision-making in employee retention strategies, focusing on:  

- Overall and department-level turnover percentage  
- Profile of terminated employees (age, education level, job role, marital status)  
- Impact of overtime work on employee exits  
- Distribution by department and role  
- Correlation between job satisfaction, work-life balance, and turnover  

---

## Tools Used  
- **Power BI Desktop**  
- Hierarchical slicers, drill-through, and navigation buttons  
- DAX measures for custom metrics (% Turnover, % Overtime, Average Age, etc.)  
- Bar charts, line charts, donut charts, area charts, KPIs, and tables  
- Parameters and buttons for page navigation  

---

## Features and Highlights  

### Page 1 – Overview  
- KPI cards with **Total Employees**, **Total Terminations**, **% Turnover**, **Average Age**, and **Average Years in Company**  
- Turnover by Department  
- Employee distribution by Age and Distance from Home  
- Job Satisfaction and Work-Life Balance levels  
- Gender distribution and Overtime Status  
- Navigation button to details page  

### Page 2 – Details  
- Distribution by Business Travel Frequency, Education Level, and Job Level  
- Overtime comparison (Yes/No) for terminated employees  
- Marital Status distribution  
- Detailed table with **Department**, **Total Employees**, **Total Terminations**, **% Turnover**, and **Total Monthly Income**  

---

## Data Model Organization  
- **Fact Table:** `ibm_final` (employee and termination records)  
- **DAX Measures** for turnover, overtime, and demographic indicators  
- Visual slicers for dynamic filtering by role, department, and employee attributes  

---

## Key Insights  
- The **Research & Development** department has the highest number of terminations.  
- Employees who work **overtime** have a higher exit rate compared to those who don’t.  
- Employees with shorter tenure tend to leave sooner.  
- Lower job satisfaction levels are linked to higher turnover.  