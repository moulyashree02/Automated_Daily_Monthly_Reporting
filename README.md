# Automated Daily and Monthly Reporting System

**Scenario:** A fictional operations team consolidates daily activity data and prepares recurring management reports.

## Contents
- `data/operations_raw.csv` — 1,200 synthetic operational records.
- `data/reporting_time_measurement_template.csv` — blank template to record real manual and automated reporting time.
- `Automated_Reporting_Workbook.xlsx` — Excel workbook containing source data and measurement template.
- `scripts/Power_Query_M_Guide.md` — Power Query workflow.
- `scripts/Excel_Formulas.md` — formula examples.

## Build objectives
- Standardize and clean raw data.
- Use Power Query to automate repeatable transformations.
- Summarize received, completed and pending work by day, week, month, department and team.
- Compare manual reporting time with the automated refresh process.

## Measuring the 30% time-reduction target
1. Choose the same reporting period and same output for both tests.
2. Time the manual process from opening raw data to producing the finished report.
3. Repeat the process using the automated Power Query workflow, including refresh and final checks.
4. Record both measured durations in `data/reporting_time_measurement_template.csv`.
5. Calculate: `(manual minutes - automated minutes) / manual minutes * 100`.
6. Only state a 30% reduction in your resume if your measured result is at least 30%. Otherwise report the actual result.

## Data and claims
The dataset is synthetic. The 1,200-row count is verifiable. The 30% reduction is a target, not a pre-achieved result. Record actual timings before making a performance claim.
