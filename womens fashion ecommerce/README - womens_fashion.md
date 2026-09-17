# Cleaning a Women's Fashion E-Commerce Dataset

## Overview
This project cleans a women's fashion product listing dataset. It includes fields such as brand, product details, sizes, and pricing. The raw file has inconsistent column names, a disguised null value, and pricing fields stored as unusable text.

## The Problems
On the surface, `.isna().sum()` reported very few missing values. That turned out to be incomplete as some missing values had been recorded as the literal text string `"Nan"` rather than an actual null, which pandas doesn't recognize automatically. Meanwhile, `mrp` and `discount` were stored as text (`"Rs 1499"`, `"20% off"`), which made any kind of price comparison or calculation impossible without cleanup.

## Approach
1. **Remove redundant columns** — dropped a leftover unnamed index column from the source file
2. **Consistent column names** — fixed a typo (`Deatils` → `details`), converted to snake_case using regex, and lowercased everything
3. **Drop duplicate rows** — duplicate rows for the dataset provide no value and can be dropped
4. **Uncover a disguised null value** — identified the literal string `"Nan"`, converted it to a true null, then applied a different strategy per column:
   - `brand_name`, `details`, `sell_price` → dropped rows as it was a small share of data and too central to fill-in
   - `sizes` → filled with `"unknown"` as a large chunk was missing, but it's non-essential to core analysis
   - `mrp`, `discount` → left null as too much of the dataset affected to justify imputing
5. **Clean pricing fields** — stripped currency prefixes and percent labels from `mrp` and `discount`, converted both to proper numeric types
6. **Reset the index** one final time and export

## Before → After

| | Before | After |
|---|---|---|
| Column names | Mixed case, typos | Consistent snake_case |
| `"Nan"` string | Invisible to `.isna()` | True null, handled per-column |
| `mrp` / `discount` | Text (`"Rs 1499"`, `"20% off"`) | Clean `float` columns |

## What This Enables
With clean numeric pricing fields, now you can directly compare average discount or price by brand, look at MRP vs. sell price distributions, or filter by size.

## Tools Used
`pandas`, `numpy`, `re` (regular expressions)

## Files
- `womens_fashion_cleaning.ipynb` — full cleaning notebook with step-by-step explanations
- `cleaned_fashion_data.csv` — cleaned output
