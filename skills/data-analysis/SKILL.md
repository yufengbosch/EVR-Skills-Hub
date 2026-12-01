---
name: data-analysis
description: Inspect tabular data, check data quality, compare groups or periods, and report findings with traceable calculations. Use for exploratory analysis, KPI summaries, trends, or missing and duplicate values when the main output is findings rather than an edited workbook.
---

# Data Analysis

## Workflow

1. Define the question, the unit of observation, the date range, and any metric or denominator that affects the result. Ask only when an ambiguity can materially change the answer; otherwise state the assumption.
2. Read the supplied data without changing it. For CSV or TSV, parse the file with a tabular tool rather than splitting on delimiters. For spreadsheets, identify the relevant sheets and header rows. Preserve identifiers with leading zeros and do not silently alter units or date formats.
3. Check row counts, relevant column types, missing values, and duplicates at the expected record key. Do not equate missing values with zero or drop records silently. Record every exclusion and report how many rows it affects.
4. Compute the requested metrics from the included records. Use a weighted calculation when group sizes or exposures differ, and show denominators for rates and percentages. Check totals against a direct aggregation or an independent spot check. Label incomplete periods and avoid causal claims from descriptive comparisons.
5. Present the main findings first, then a short table or chart when it helps answer the question. State the source, effective filters, sample sizes, assumptions, and limitations. Match the user's requested language.

Create or modify files only when requested. If the requested output is a workbook, use the `xlsx` skill for workbook authoring and apply the checks above to the calculations reported in it.