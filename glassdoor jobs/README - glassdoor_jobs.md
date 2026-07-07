# Cleaning Data Science Job Postings (Glassdoor)

## Overview
This project cleans and structures a dataset of job postings scraped from Glassdoor. The raw data is messy in ways that aren't immediately obvious as it is missing values disguised as placeholder text, salary and location fields buried in messy strings, and no great way to search postings by required skill.

**Dataset:** [Data Science Job Postings on Glassdoor](https://www.kaggle.com/datasets/rashikrahmanpritom/data-science-job-posting-on-glassdoor) — Kaggle, uploaded by Rashik Rahman

## The Problem
The raw dataset looked complete at first with `.isna().sum()` reported zero missing values across every column. That turned out to be false: missing data had been substituted with placeholder values (mostly `-1`) rather than left blank, which hid the problem from pandas null detection.

Several fields which would support filtering and aggregation — salary ranges, locations, skills — were stored as unstructured free text making them inconvenient and unusable for analysis in their original form.

## Approach
1. **Remove redundant columns** — dropped a duplicate index column
2. **Standardize column names** — lowercase, underscore separated, clarified ambiguous names (`rating` → `job_rating`)
3. **Drop duplicate rows**
4. **Uncover hidden missing values** — identified placeholder values (`-1`) across multiple columns, converted them to true nulls, then applied a different handling strategy per column type:
   - Categorical fields → filled with `"unknown"`
   - Numeric rating field → filled with median
   - Supplementary fields → left null, since fabricating values wasn't justified
5. **Clean individual columns** — removed an appended rating value that had leaked into the company name field when being scraped initially
6. **Engineer new features**:
   - Split `location` and `headquarters` into city/state
   - Parsed `salary_estimate` text into numeric `salary_min_k`, `salary_max_k`, `salary_avg_k`, and a `salary_source` flag (Glassdoor vs. employer estimate)
   - Created boolean skill flag columns (Python, SQL, AWS, Tableau, etc.) by scanning job descriptions
7. **Reorder columns** for readability and export the result to CSV/Excel

## Before → After

| | Before | After |
|---|---|---|
| Columns | 15 | 27 |
| Missing data | Hidden behind `-1` placeholders | Explicit nulls, handled per-column |
| Salary | Single text string | 3 numeric fields + source flag |
| Location | Single combined string | Separate city/state columns |
| Skills | Buried in free-text descriptions | Queryable boolean columns |

## What This Enables
With the cleaned dataset, you can directly answer questions like:
- What's the average salary for roles requiring SQL vs. not?
- How does salary vary by state?
- Which sectors have the highest average company rating?

## Tools Used
`pandas`, `numpy`, `re` (regular expressions)

## Files
- `glassdoor_jobs_cleaning.ipynb` — full cleaning notebook with step-by-step explanations
- `cleaned_glassdoor_job_postings.csv` / `.xlsx` — cleaned output
