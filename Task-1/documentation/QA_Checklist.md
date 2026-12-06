# Final QA Checklist (Day 7)

## Automated checks (all passed)
- Formula errors in all 7 sheets: **0**
- Total revenue ($2,296,919), profit ($286,409) and row count (9,993) match the cleaned CSV
- Live validation checks on DOCUMENTATION: blanks, Sales <= 0, Quantity <= 0, Discount outside 0-1, Ship before Order date, dates stored as text, ZIP length, invalid Region: **all 0**
- Row balance: 9,994 start - 1 duplicate = 9,993 final: **OK**
- 6 dashboard charts present, no title or legend overlap; dashboard filters tested with a sample selection (2016, West, Technology) and matched the data
- Every function in the task list is used at least once

## Rubric self-check
| Criteria | Marks | Status |
|---|---|---|
| Excel Fundamentals | 10 | Complete |
| Data Cleaning & Validation | 15 | Complete |
| Excel Functions & Formulas | 20 | Complete |
| Business Calculations | 10 | Complete |
| Pivot Tables & Pivot Charts | 20 | **Insert native PivotTables, PivotCharts, slicers and timeline in Excel** |
| Dashboard Design | 15 | Complete |
| Business Report & Recommendations | 5 | Complete |
| Workbook Organization | 3 | Complete |
| Documentation | 2 | Complete |

## Before submitting
- [ ] Insert native PivotTables and PivotCharts, add slicers and a timeline, and take screenshots into `pivot_tables/` and `pivot_charts/`
- [ ] Open the workbook once in Excel and press Ctrl + Alt + F9 to refresh all formulas
- [ ] Check every sheet opens without a repair message
- [ ] Zip the folder or push it to GitHub
