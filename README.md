# Dataset Cleaning Projects

I am looking to broadcast my data cleaning skill using Python (pandas). In this project are a collection of different datasets with various messy pieces of raw data that need cleaning before analysis can begin. Each dataset not only has the details and code to clean it, but documentation regarding my thought process and reasoning behind each decision, such as what is wrong with the raw data, and why I am cleaning/altering it a specifc way, and what the cleaned result enables.

Each dataset follows the same general process: explore the raw data, identify what's wrong and could be an issue in future analysis with it, make deliberate column-by-column decisions, and export clean organized data that's ready for analysis to answer a business question.

## Projects

| Project | Dataset | Method |
|---|---|---|
| [Data Science Job Postings (Glassdoor)](./glassdoor-jobs) | Glassdoor job listings | Plenty to be adjusted for future analysis including uncovering disguised null values (`-1` placeholders), parsing salary/location and job description text into structured fields, and engineering skill flag features from job descriptions |
| [Women's Fashion E-Commerce Data](./womens-fashion) | Product listings, pricing & sizing | Catching a `"Nan"` string masquerading as a real value, regex-based column renaming, converting currency/percent text into numeric types |
| [Netflix Movies & TV Shows](./netflix-titles) | Netflix title catalog & metadata | Data type fixes (ID, date), and a deliberate dual-export strategy to account for and handle missing values rather than a single uniform rule |

## Skills Demonstrated
- **Pandas** — filtering, grouping, type conversion, handling missing data, merging/splitting columns
- **Regex** — column name normalization, text parsing (salaries, prices, discounts)
- **Data quality investigation** — catching placeholder missing values that don't show up under a naive null check
- **Decision making under ambiguity** — choosing a per-column strategy for different nulls (drop vs. fill vs. leave, or export multiple versions) rather than a uniform approach
- **Feature engineering** — turning unstructured text into structured, analysis ready columns

## About This Portfolio
Each project folder contains:
- A Jupyter notebook with the full cleaning process, annotated with markdown explaining my reasoning for each step
- A project-specific README summarizing the problem, approach, and results
- The cleaned output files

Feel free to explore any project's notebook to see the full step-by-step process.
