# MediCare India — Hospital Operations & Revenue Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-Analysis-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-KPIs-6C3483?style=for-the-badge)

An interactive Power BI dashboard analysing hospital admissions, department performance, revenue, insurance coverage, bed occupancy, readmissions, patient outcomes and satisfaction.

## Project snapshot

| Item | Details |
|---|---|
| Admission records analysed | 22,000 |
| Unique patients | 8,217 |
| Total revenue | ₹111.93 crores |
| Insurance coverage | 63.64% |
| 30-day readmission rate | 9.30% |
| Average patient satisfaction | 3.81 / 5 |
| Tools | Power BI, DAX, Power Query, SQL, Microsoft Excel |

## Demo video

▶️ [Watch the dashboard demo video](video/medicare-india-dashboard-demo.mp4)

## Business questions

- Which departments handle the highest admissions and generate the highest revenue?
- How are planned, emergency and day-care admissions distributed?
- How much revenue is covered by insurance, and which insurance types contribute most?
- Which departments have the highest bed occupancy and longest average length of stay?
- What are the readmission rate, patient outcomes and satisfaction levels?
- Which locations and age groups contribute the most admissions and revenue?

## What I did

1. Cleaned the hospital dataset in Excel.
2. Used SQL to retrieve the required rows and columns for analysis.
3. Transformed and modelled the data in Power Query and Power BI.
4. Built DAX measures, KPI cards and slicers for department, insurance type and admission type.
5. Created interactive dashboard pages for hospital overview, department performance, revenue and insurance, quality of care, and hospital insights.

## KPIs developed

- Total Admissions
- Unique Patients
- Total Revenue
- Average Length of Stay (ALOS)
- Bed Occupancy %
- 30-Day Readmission Rate %
- Insurance Coverage %
- Average Patient Satisfaction

## Key insights

1. The hospital recorded **22,000 admissions** from **8,217 unique patients**, showing significant hospital service utilisation.
2. Planned admissions contributed **10,896 (49.53%)**, emergency admissions **7,799 (35.45%)**, and day-care admissions **3,305 (15.02%)**.
3. **General Medicine** recorded the highest admissions at **4,712**, while **Cardiology** generated the highest revenue of **₹17.34 crores**.
4. Overall bed occupancy was approximately **45.89%**. ENT had the highest department occupancy at **81.87%**, followed by Neurology at **62.37%**.
5. Average length of stay was approximately **5.18 days**, excluding day care and patients without a discharge date. Oncology had the longest average stay at **6.14 days**.
6. Total hospital revenue reached **₹111.93 crores**, with **₹71.23 crores** covered by insurance and **₹40.70 crores** paid out of pocket.
7. **Private Insurance** contributed the highest revenue at **₹39.03 crores**, followed by **Aarogyasri** at **₹33.61 crores**. Overall insurance coverage was **63.64%**.
8. **Hyderabad** contributed the highest revenue at **₹34.31 crores**, followed by Secunderabad at **₹14.76 crores**.
9. The 30-day readmission rate was **9.30%**. Patient outcomes were **90.29% recovered**, 4.77% referred, 3.05% LAMA and 1.90% expired.
10. Average satisfaction was **3.81 out of 5**. Patients aged **41–60** formed the largest age group, contributing **8,042 admissions (36.55%)**.

## Dashboard pages

### Main Page
![Main Page](dashboard/01-main-page.png)

### Hospital Overview
![Hospital Overview](dashboard/02-hospital-overview.png)

### Department Performance
![Department Performance](dashboard/03-department-performance.png)

### Revenue & Insurance
![Revenue and Insurance](dashboard/04-revenue-and-insurance.png)

### Quality of Care
![Quality of Care](dashboard/05-quality-of-care.png)

### Hospital Insights
![Hospital Insights](dashboard/06-hospital-insights.png)

## Repository structure

```text
dashboard/            Dashboard screenshots
video/                Dashboard demo video
README.md             Project documentation
VIDEO_DESCRIPTION.md  Ready-to-use dashboard demo video description
```

## Author

**Talabathula L S N Neeraj Kumar**  
Aspiring Data Analyst — SQL | Power BI | Excel | Python  
GitHub: https://github.com/talabathulalsnneerajkumar
