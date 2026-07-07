# Data Cleaning Portfolio

A collection of data cleaning projects with each documenting not just the code but the reasoning behind it - what was wrong with the raw data, why I made the choices I did, and what the cleaned result enable.

Each project follows the same general process: explore the data, identify what's actually wrong with it (which is often more subtle than it first appears), make deliberate column-by-column decisions rather than blanket fixes, and export a dataset that's ready for analysis.

## Projects

| Project | Dataset | Highlights |
|---|---|---|
| [Data Science Job Postings (Glassdoor)](./glassdoor-jobs) | Glassdoor job listings | Uncovering disguised null values (`-1` placeholders), parsing salary/location text into structured fields, engineering skill flag features from job descriptions |
| [Women's Fashion E-Commerce Data](./womens-fashion) | Product listings, pricing & sizing | Catching a `"Nan"` string masquerading as a real value, regex-based column renaming, converting currency/percent text into numeric types |
| [Netflix Movies & TV Shows](./netflix-titles) | Netflix title catalog & metadata | Data type fixes (ID, date), and a deliberate dual-export strategy for handling missing values rather than a single blanket rule |

## Skills Demonstrated
- **pandas** — filtering, grouping, type conversion, missing data handling, merging/splitting columns
- **regex** — column name normalization, text parsing (salaries, prices, discounts)
- **Data quality investigation** — catching disguised/placeholder missing values that don't show up under a naive null check
- **Decision-making under ambiguity** — choosing per-column strategies for nulls (drop vs. fill vs. leave, or export multiple versions) rather than a blanket approach
- **Feature engineering** — turning unstructured text into structured, analysis-ready columns

## About This Portfolio
Each project folder contains:
- A Jupyter notebook with the full cleaning process, annotated with markdown explaining the reasoning at each step
- A project-specific README summarizing the problem, approach, and results
- The cleaned output file(s)

Feel free to explore any project's notebook to see the full step-by-step process.
# data-cleaning-projects
