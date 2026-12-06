# Retail Sales Analysis & Executive Dashboard (Excel)

**Internship:** Business Analytics (Excel + Power BI), Task 1 of 6
**Tool:** Microsoft Excel (Power BI Desktop installed for later tasks)

## Overview
An Excel analytics solution for a retail business. It cleans raw sales data, calculates business metrics, summarises results in tables, and presents an interactive executive dashboard and a written business report.

## Dataset
- Sample Superstore sales data, 21 columns, **9,994 rows** raw and **9,993 rows** after cleaning.
- Orders from **Jan 2014 to Dec 2017** across 4 regions, 3 categories and 17 sub-categories.
- Raw copy: `datasets/raw/raw_sales.csv`. Cleaned copy: `datasets/cleaned/cleaned_sales.csv`.

## Workbook structure (`excel_workbooks/sales_analysis.xlsx`)
| Sheet | Purpose |
|---|---|
| RAW_DATA | Original data, never edited |
| CLEANED_DATA | Cleaned Excel Table `tblSales` plus 15 calculated columns |
| CALCULATION | Assumptions, KPIs, year-over-year growth, target achievement, lookups, text/date functions |
| PIVOT_TABLES | Summary tables: Region, Category, Sub-Category, Segment, Salesperson, Monthly |
| DASHBOARD | Interactive executive dashboard (dropdown filters, KPI cards, 6 charts) |
| REPORT | Executive report with findings, challenges and recommendations |
| DOCUMENTATION | Cleaning log, validation checks, assumptions, metric definitions |

## Data cleaning summary
| Issue | Action | Rows |
|---|---|---|
| Exact duplicate record | Removed (all columns except Row ID) | 1 |
| Blank values | Checked, none found | 0 |
| Extra or hidden spaces, wrong case in text | TRIM and CLEAN applied, IDs upper-cased, name fixed | 314 |
| Dates stored as text | Converted to real Excel dates | 9,993 |
| ZIP codes missing leading zero | Restored as 5-digit text | 449 |
| Invalid numbers (Sales, Quantity, Discount, dates) | Validated, none found | 0 |

Seven data validation rules were added (Region, Segment, Quantity, Discount, Sales, Order Date, Ship Date).

## Business metrics
- **Revenue** = Sales (already after discount). **Cost** = Sales - Profit.
- **Profit Margin** = Profit / Sales.
- **Discount Amount** = Sales / (1 - Discount) x Discount.
- **Growth %** = (This year - last year) / last year.
- **Target** = prior-year revenue x 1.10. **Achievement** = Actual / Target.
- **Functions used:** SUM, AVERAGE, MIN, MAX, ROUND, IF, AND, OR, IFERROR, SUMIFS, COUNTIF(S), AVERAGEIFS, XLOOKUP, VLOOKUP, HLOOKUP, INDEX-MATCH, LEFT, MID, RIGHT, LEN, CONCAT, TEXTJOIN, YEAR, MONTH, DAY, DATEDIF, TODAY.

## Assumptions
1. The dataset has no sales targets, so targets are prior-year revenue plus 10% (editable in `CALCULATION!B8`). 2014 has no target.
2. The dataset has no salesperson field, so each region is mapped to a regional manager (editable in `CALCULATION!A14:B17`).
3. Negative profit values are real losses and were kept.

## Key results
| Measure | Value |
|---|---|
| Total revenue | $2,296,919 |
| Total profit | $286,409 |
| Profit margin | 12.5% |
| Revenue growth | 2015: -2.8%, 2016: +29.5%, 2017: +20.4% |
| Top region | West ($725,458, 31.6% of revenue) |
| Category margins | Technology 17.4%, Office Supplies 17.0%, Furniture 2.5% |
| Loss-making order lines | 1,870 of 9,993 (18.7%) |
| Discounts above 20% | 1,392 lines, -37.3% margin, 72% of all loss-making lines |

## Recommendations
1. Cap discounts at 20% with manager approval above it.
2. Review pricing and supplier costs for Furniture, starting with Tables.
3. Prioritise promotion of high-margin lines such as Technology.
4. Build a recovery plan for Central (lowest margin, 91% of its 2017 target).
5. Plan stock and staffing for the September to December peak (52% of revenue).

## How to use the dashboard
Open the `DASHBOARD` sheet and use the three yellow dropdowns (Year, Region, Category). The KPI cards, charts and scorecards update automatically. The chart data sits in columns V to AZ of the same sheet and should not be deleted.

## Screenshots
![Cleaned data](screenshots/01_cleaned_data.png)
![Calculated columns](screenshots/01b_calculated_columns.png)
![Cleaning log](screenshots/02_cleaning_log.png)
![Calculations](screenshots/03_calculations.png)
![Summary tables](screenshots/04_summary_tables.png)
![Dashboard](screenshots/05_dashboard.png)
![Executive report](screenshots/06_executive_report.png)

## Compatibility and known limitations
- XLOOKUP, CONCAT and TEXTJOIN need Excel 2019 or Microsoft 365. The XLOOKUP cells fall back to INDEX-MATCH automatically in older versions.
- The summary tables on `PIVOT_TABLES` are live SUMIFS formulas. Native PivotTables, PivotCharts, slicers and a timeline are added in Excel from `tblSales` (see `PIVOT_TABLES!J1`), and the dashboard uses dropdown filters in the meantime.
- Power BI Desktop is installed for later tasks and is not used in Task 1.

## Folder structure
```
Task-1/
├── datasets/raw/ and cleaned/
├── excel_workbooks/sales_analysis.xlsx
├── pivot_tables/  pivot_charts/
├── dashboards/    reports/
├── screenshots/   documentation/
└── README.md
```
