# Cleaning the Netflix Movies and TV Shows Dataset

## Overview
This project cleans a dataset of Netflix titles and their metadata (type, director, cast, country, date added, rating, and more). It's a lighter cleaning job than the other two projects in this portfolio, focused on getting data types right and making a deliberate, well reasoned call on how to handle missing values.

**Dataset:** [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) — Kaggle, uploaded by Shivam Bansal

## The Problem
Two fields were stored as unusable text: `show_id` (e.g. `"s1"`) instead of a plain integer, and `date_added` as a raw string instead of an actual date. Several columns (`director`, `cast`, `country`) also had missing values, not a large share of the data, but enough to require a real decision about whether to keep or drop those rows.

## Approach
1. **Fix data types** — stripped the `"s"` prefix from `show_id` and converted it to an integer; parsed `date_added` into a proper datetime type
2. **Check for duplicates** — confirmed no duplicate rows, and no duplicates in `show_id` or `title` specifically
3. **Handle missing values deliberately** — rather than picking one blanket approach, produced **two cleaned versions** of the dataset:
   - One retaining all rows (including nulls) for analyses where `director`/`cast`/`country` completeness isn't essential
   - One with all null rows dropped, for analyses requiring complete records
4. **Export both versions** to CSV and Excel

## Before → After

| | Before | After |
|---|---|---|
| `show_id` | Text (`"s1"`) | Integer |
| `date_added` | Plain text | `datetime` |
| Duplicates | Unchecked | Confirmed none |
| Missing values | Unaddressed | Two exported versions for different use cases |

## What This Enables
The dual export approach means downstream users don't have to redo the null handling decision as they can pick whichever version fits their analysis, whether that's a full catalog view or a complete-records-only dataset.

## Tools Used
`pandas`

## Files
- `netflix_titles_cleaning.ipynb` — full cleaning notebook with step-by-step explanations
- `cleaned_netflix_titles_w_nulls.csv` / `.xlsx` — cleaned, nulls retained
- `cleaned_netflix_titles_no_nulls.csv` / `.xlsx` — cleaned, nulls dropped
