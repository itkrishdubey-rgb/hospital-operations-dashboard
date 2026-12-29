# Hospital Operations Dashboard (Power BI)

**How busy is the hospital, how fast does it respond, and where are the problems?**

![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%7C%20Power%20Query-F2C811) ![Data Modelling](https://img.shields.io/badge/Data%20Modelling-Star%20Schema-0B7A6C)

## Business problem
Hospital management needs one place to track patients, revenue, bed occupancy, emergency response time and patient satisfaction by department, so they can spot where care is slow and where resources are short.

## Data
4 tables, **2,506 patients**:

| Table | What it holds |
|---|---|
| `Patient Detail` | Fact table: one row per patient visit (department, bed, staff, age, gender, state, patient type, status, treatment cost, length of stay, ER time, rating, feedback) |
| `Department Detail` | 10 departments |
| `Bed Detail` | 2,847 beds |
| `Staff Detail` | 262 staff |

## Approach
1. **Power Query cleaning:** standardised gender and patient type, fixed department name typos, filled 755 blank bed statuses with "Unassigned", renamed unclear columns, and kept 719 missing ER times blank (not 0) so the average isn't falsely lowered.
2. **Star-schema data model:** `Patient Detail` as the fact table, linked many-to-one to department, staff and bed dimension tables.
3. **9 DAX calculated columns** (age group, stay bucket, feedback band, visit month/quarter, day type, ER response category) and **14 DAX measures**: total patients, revenue, inpatients, outpatients, discharges, deaths, ICU, readmissions, average age, length of stay, ER response time, treatment cost, rating and bed occupancy.
4. **3-page interactive dashboard** with slicers for department, age group, gender, patient type and date.

## Dashboard
**Page 1: Hospital Summary**
![Hospital summary](images/01_hospital_summary.jpg)

**Page 2: Patient Summary**
![Patient summary](images/02_patient_summary.jpg)

**Page 3: Department Summary**
![Department summary](images/03_department_summary.jpg)

## Key findings
| Finding | Number |
|---|---|
| Total patients | **2,506** (1,679 inpatients, 827 outpatients) |
| Total revenue | **₹20,22,440.70** |
| Bed occupancy | **1,751 of 2,847 beds** |
| Average ER response | **65.6 mins** |
| Readmission rate | **19.7%** (493 patients) |
| Average patient rating | **4.64 / 5** |

- **OPD handles 33% of patients (824) but has the slowest ER response: 95.6 mins**, versus 27.6 mins in OT.
- **About 1 in 5 patients is readmitted (19.7%)**, a key quality issue to investigate by department.
- Oncology, OT and Neurology have the lowest average ratings (3.67–4.04) compared with Surgery and Gynaecology (4.95+).

## Recommendations
1. **Add staff or triage capacity in OPD** at peak times to bring ER response closer to other departments.
2. **Review readmission cases** by department and diagnosis, and add follow-up calls after discharge.
3. **Collect feedback from Oncology and Neurology patients** to understand the lower ratings.

## Repository structure
```
hospital-operations-dashboard/
├── dashboard/Healthcare-Project.pbix   Power BI file (open with Power BI Desktop)
├── data/                               the 4 source tables (.xlsx)
└── images/                             dashboard screenshots
```

## How to open
Download `dashboard/Healthcare-Project.pbix` and open it in **Power BI Desktop** (free). If the data path breaks, go to **Transform data → Data source settings** and point it to the files in `data/`.

---
**Krish Pravin Dubey** · B.Sc. IT (2027) · Data Analytics Portfolio
[Portfolio](https://working-thorn-e3a.notion.site/Krish-Dubey-Data-Analytics-Portfolio-41096e3daed5812092cbe73fb5ba5fa4) · [LinkedIn](https://www.linkedin.com/in/krishpravindubey) · [GitHub](https://github.com/itkrishdubey-rgb)
