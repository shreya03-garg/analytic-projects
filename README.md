# Healthcare Data Analytics Dashboard

## Overview
This project is an **end-to-end healthcare data analytics dashboard** built using **Power BI**, designed to provide insights into patient experience, operational efficiency, and clinical outcomes. The dashboard helps healthcare teams and administrators understand **patient wait times, satisfaction scores, departmental workloads, and workflow bottlenecks**, enabling **data-driven decision-making**.

---

## Project Goals
- Analyze patient wait times and satisfaction across departments and shifts (AM/PM).  
- Track operational metrics such as **admin-flagged encounters** and **patient volume**.  
- Identify trends by **demographics** including age, gender, and encounter type.  
- Provide actionable insights to **optimize care delivery and improve patient experience**.

---

## Dataset
The project uses a **synthetic healthcare dataset** with the following columns:

| Column Name           | Description                                |
|-----------------------|--------------------------------------------|
| `date`                | Date of patient encounter                  |
| `patient_id`          | Unique patient identifier                  |
| `patient_gender`      | Gender of patient                          |
| `patient_age`         | Age of patient                             |
| `patient_sat_score`   | Patient satisfaction score                 |
| `Full Name`           | Patient name (optional/for reference)     |
| `patient_race`        | Patient race/ethnicity                     |
| `patient_admin_flag`  | Flag for administrative burden (Yes/No)   |
| `patient_waittime`    | Wait time in minutes                        |
| `department_referral` | Department where patient was seen         |
| `Encounter_Time_of_Day` | AM/PM indicator of encounter             |

> **Note:** All patient data is anonymized or synthetic to protect privacy.

---

## Key Features
- **Interactive dashboards** with slicers for date, department, and time of day.  
- **Demographic insights**: satisfaction by age group, gender, and shift.  
- **Operational metrics**: % admin-flagged encounters, patient volume, and wait time variability.  
- **Visualizations used**: Bar charts, clustered columns, stacked columns, heatmaps, line charts, scatter plots.  
- **End-to-end Power BI implementation**: data modeling, DAX measures, calculated columns, and relationships.  

---

## Example DAX Measures
```DAX
Avg_WaitTime = AVERAGE('HealthCare Data'[patient_waittime])
Avg_Satisfaction = AVERAGE('HealthCare Data'[patient_sat_score])
Percent_Admin_Flagged =
DIVIDE(SUM('HealthCare Data'[Admin_Flag_Num]), DISTINCTCOUNT('HealthCare Data'[patient_id]))
