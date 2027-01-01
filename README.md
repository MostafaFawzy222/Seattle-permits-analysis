# Seattle Building Permits — End-to-End Analysis

An end-to-end analysis of the City of Seattle's public building-permit data, taken from raw export to a finished dashboard across Excel, SQL, Python and Power BI.

![Power BI dashboard](dashboard.jpg)

## Dataset

- Source: City of Seattle open data portal (building permits)
- 18,088 rows × 41 columns
- Period: January 2024 – December 2026 (data runs to 1 December 2026)

## Pipeline

1. **Excel — understand and clean.** Profiled every column, converted `applieddate` and `issueddate` from text to real dates, blanked 175 zero project costs that were placeholders rather than real values, and replaced the 17,765 empty contractor cells (98% of the column) with a filterable "Unknown" instead of dropping the rows.
2. **SQL Server — profile and aggregate.** Loaded the cleaned table, then used GROUP BY, aggregates and PERCENTILE_CONT to profile permit status, project cost and monthly volumes.
3. **Python (pandas) — time series.** Checked the monthly series, excluded the incomplete final month, and tested whether permit volume actually changed year over year.
4. **Power BI — dashboard.** KPI cards for permit volume, median cost and completion rate, permits mapped by location, median cost by permit type, a status breakdown and a quarterly trend, with a year slicer and a written insights panel.

## Key findings

- **Permit volume is flat, not growing.** Monthly means were 508 (2024), 521 (2025) and 523 (2026). The yearly totals look different only because the number of months differs.
- **There is a recurring November dip** in all three years, so it is seasonal, not a one-off.
- **The mean project cost is misleading.** The mean is around $900k while the median is $129,455, because a small number of very large projects pull the average up. The median is the honest figure to report.
- **About 45% of permits are Completed**, the largest single status.
- **December 2026 was excluded** from comparisons because the month is incomplete.

## Conclusion

Permit volumes stayed stable between 2024 and 2026, with a recurring seasonal dip in November. December 2026 is excluded because the month is incomplete.

## Tools

Excel · SQL Server (T-SQL) · Python (pandas) · Power BI
