# Business Performance Monitoring & Operational MIS Reporting

## 1. Project Overview

A guided portfolio project covering Excel-based MIS reporting, data management, Power Query validation and business KPI monitoring using synthetic data.

- Business Performance Monitoring & KPI Reporting: January–December 2025
- Operational MIS & Data Quality Reporting: January 2026

## 2. Business Objectives

- Prepare daily, weekly and monthly MIS reports.
- Monitor KPI targets and operational performance.
- Identify data quality exceptions and reconcile reporting totals.
- Present dashboards and business observations.

## 3. Dataset Description

The simulated technology services company has four business units: IT Support, Software Delivery, Cloud Operations and Customer Success.

| Dataset | Records |
|---|---:|
| 2025 KPI observations | 144 |
| Original operational records | 1,488 |
| Deduplicated operational records | 1,486 |
| Valid operational records | 1,480 |

## 4. Tools and Technologies

- Excel: Tables, formulas, PivotTables, conditional formatting and charts.
- Power Query: Import, transformation, duplicate removal, validation and classification.
- Power BI and basic DAX: KPI cards, measures, charts and slicers for the 2025 component.

## 5. Project Workflow

Import source data, standardize data types, detect duplicates and exceptions, classify records, prepare reports, reconcile totals, create dashboards and document findings.

## 6. Business Performance & KPI Reporting

| Metric | Result |
|---|---:|
| Total KPI observations | 144 |
| Target met | 111 |
| Below target | 33 |
| Target achievement rate | 77.08% |

Achievement rate is the proportion of observations meeting their targets, not average raw target attainment. Deliverables include KPI summaries, business unit summaries, monthly trends and Excel and Power BI dashboards.

## 7. Operational Data Quality Validation

| Metric | Records |
|---|---:|
| Original records | 1,488 |
| Duplicate rows removed | 2 |
| Records after deduplication | 1,486 |
| Valid records | 1,480 |
| Invalid business unit | 2 |
| Missing handling hours | 2 |
| Work items requiring review | 2 |
| Total flagged records | 6 |

Flagged records are excluded from validated operational reports.

## 8. Operational MIS Reporting

Daily, weekly and monthly reports summarize validated operational data.

| Metric | Result |
|---|---:|
| Work items received | 29,926 |
| Work items completed | 15,352 |
| Work items difference | 14,574 |
| Completion rate | 51.30% |
| Average recorded handling hours | 4.52 |
| Valid records | 1,480 |

Completion rate = total completed / total received × 100. Work items difference = received − completed. Handling hours are averaged across records.

## 9. Weekly Operational Performance

| Week starting | Received | Completed | Completion rate |
|---|---:|---:|---:|
| 29 Dec 2025 | 3,742 | 1,818 | 48.58% |
| 5 Jan 2026 | 6,650 | 3,512 | 52.81% |
| 12 Jan 2026 | 6,680 | 3,452 | 51.68% |
| 19 Jan 2026 | 6,802 | 3,496 | 51.40% |
| 26 Jan 2026 | 6,052 | 3,074 | 50.79% |
| Total | 29,926 | 15,352 | 51.30% |

The first and last weeks contain partial January coverage. The total rate is calculated from total volumes.

## 10. Business Observations

- Software Delivery achieved 100% KPI target achievement, followed by Cloud Operations at approximately 97%.
- Average Resolution Time recorded 12 below-target observations, Customer Retention 8 and First Response Time 6.
- August and September had the strongest monthly KPI performance.
- The week starting 5 January had the highest reported operational completion rate (52.81%).
- Daily, weekly and monthly operational report totals were reconciled.

## 11. Management Recommendations

Monitor incoming and completed work volumes, review processing capacity and handling times, investigate KPI gaps, and resolve flagged data quality exceptions. These are proposed actions, not established root causes.

## 12. Dashboard Previews

### Excel KPI Dashboard — 2025

![Excel KPI Dashboard](./Excel_Dashboard_Business_Performance_2025.png)

### Power BI KPI Dashboard — 2025

![Power BI KPI Dashboard](./PowerBI_Dashboard_Business_Performance_2025.png)

### Operational MIS Dashboard — January 2026

![Operational MIS Dashboard](./Excel_Operational_MIS_Dashboard_2026.png)

### Operational MIS Dashboard — January 2026

The expanded workbook contains six operational KPI cards, a weekly received-versus-completed chart and a weekly completion rate trend.

## 13. Project Files

| File | Description |
|---|---|
| `02_Excel_MIS.xlsx` | Expanded MIS workbook (planned upload) |
| `Business_KPI_Synthetic_Dataset.xlsx` | Original KPI source dataset |
| `Business_Performance_Monitoring_KPI_Reporting_2025.xlsx` | Original Excel KPI workbook |
| `business_performance_monitoring_KPI_reporting_2025.pbix` | Original Power BI report |
| `Excel_Dashboard_Business_Performance_2025.png` | Excel dashboard preview |
| `PowerBI_Dashboard_Business_Performance_2025.png` | Power BI dashboard preview |

## 14. How to Use

Open the expanded workbook in Excel Desktop once uploaded. Begin with Start_Here, then explore the operational dashboard, MIS reports, data quality summaries and KPI reporting worksheets. Open the PBIX in Power BI Desktop for the original interactive dashboard. Power Query source paths may require updating before refresh.

## 15. Skills Practiced

Microsoft Excel, MIS reporting, data management, data consolidation, Power Query, data validation, data cleansing, report reconciliation, PivotTables, KPI monitoring, dashboard reporting, basic Power BI and DAX.

## 16. Reporting Limitations

- Operational reports include validated records only.
- Completion rate compares volumes, not individual item completion.
- Work items difference is not necessarily confirmed backlog.
- Average handling hours is not weighted by work volume.
- Partial weeks should be interpreted with care.
- KPIs with different units and performance directions should not be aggregated indiscriminately.

## 17. Project Disclaimer

Developed through guided, AI-assisted practical learning. All datasets and results are simulated and do not represent actual organizational performance.

**Project Created By:** Nikita Sirvi

**Project Category:** MIS Reporting | Data Management | Microsoft Excel | Power Query | KPI Monitoring
