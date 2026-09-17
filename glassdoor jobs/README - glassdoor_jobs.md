# Cleaning Data Science Job Postings (Glassdoor)

## Overview
This project was designed to clean and structure a dataset of job postings scraped from Glassdoor. The raw data isn't obviously messy at first glance, except for a few minor things, but when looking deeper it has a fair share of things that need to be adjusted and cleaned for future use. It has missing values disguised as placeholder text, salary and location fields buried in messy strings, and no way to filter or group by required skill.

**Dataset:** [Data Science Job Postings on Glassdoor](https://www.kaggle.com/datasets/rashikrahmanpritom/data-science-job-posting-on-glassdoor) — Kaggle, uploaded by Rashik Rahman

## The Problems
The raw dataset looked near ready at first with **.isna().sum()** reporting zero missing values across every column. That turned out to be false as the missing data had been substituted with placeholder values (mostly **-1**) rather than left blank, which hid the problem from pandas null detection.

Several fields which would support filtering and aggregation — salary ranges, locations, skills — were stored as unstructured free text making them inconvenient and unusable for analysis in their original form.

## Approach
1. **Remove redundant columns** — dropped a duplicate index column
2. **Standardize column names** — snake case column names and clarified ambiguous names (`rating` → `job_rating`)
3. **Drop duplicate rows**
4. **Uncover hidden missing values** — identified placeholder values (`-1`) across multiple columns, converted them to true nulls, then had different approaches per column type:
   - Categorical fields → replaced with `"unknown"`
   - Numeric rating field → replaced with median column value
   - Supplementary fields → left null
5. **Clean individual columns**:
   - Removed an appended rating value that had gotten attached to the company name field
   - Removed \n characters baked into the job description field
6. **Added new fields**:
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
| Job Description | String with \n characters | Clean readable job descriptions |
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
