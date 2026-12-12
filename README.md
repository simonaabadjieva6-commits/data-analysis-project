# Netflix Movie Catalog & TMDB Metadata Analysis

## Overview
This project explores movies available on Netflix combined with metadata from TMDB (ratings, popularity, budget, revenue, and release year) using exploratory data analysis (EDA), data visualizations, and statistical hypothesis testing in Python.

## Repository Structure
- `data/` — raw CSV datasets
- `notebooks/` — Jupyter Notebook with data cleaning, merging, EDA, and hypothesis tests
- `src/` — helper scripts (if needed)

## Main Notebook
- `notebooks/FINAL_netflix_tmdb_analysis.ipynb`

## Data Sources
1. **Netflix Shows Dataset (`netflix_titles.csv`)** — Netflix Movies and TV Shows catalog dataset hosted on Kaggle (Shivam Bansal).
2. **TMDB 5000 Movies Dataset (`tmdb_5000_movies.csv`)** — movie metadata dataset from The Movie Database (TMDB), accessed via Kaggle.

## Key Findings (n = 644 matched movies)
- **Ratings (`vote_average`):** Mean = 6.32, SD = 0.88.
- **Spearman Correlation:** r = 0.3491, p = 6.77e-20 (statistically significant moderate positive correlation).
- **Mann-Whitney U Test (`>= 6.5` vs. `< 6.5`):** Median popularity 32.27 (n = 285) vs. 20.69 (n = 359), U = 66677.0, p = 3.65e-11 (reject $H_0$ at $\alpha = 0.05$ in favor of a difference in location/medians).

## Notes & Self-Assessment
- **Data caveats:** Inner merging on normalized title and release year retains 644 movies (dropping ~89.5% of Netflix movies and ~86.6% of TMDB entries due to catalog/era differences and exact-match constraints). `budget` and `revenue` contain `0.0` entries that likely represent missing/unreported metadata rather than true zero budgets.
- **Self-assessment:** The pipeline is reproducible end-to-end and aligns statistical tests with non-parametric assumptions; main areas for future work are explicit handling of zero financial metadata (`np.nan`), pre-merge duplicate/NaN audits, and optional text analysis (`overview`/`description`).