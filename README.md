# Netflix Movie Catalog & TMDB Metadata Analysis

## Overview
This project explores movies available on Netflix combined with metadata from TMDB (ratings, popularity, budget, revenue, and release year) using exploratory data analysis (EDA), data visualizations, and statistical hypothesis testing in Python.

## Repository Structure
- `data/` — raw CSV datasets
- `notebooks/` — Jupyter Notebook with data cleaning, merging, EDA, and hypothesis tests
- `src/` — helper scripts (if needed)

Exploratory data analysis and statistical hypothesis testing on movies present in both the Netflix catalog and TMDB metadata.

## Main Notebook
- `notebooks/FINAL_netflix_tmdb_analysis.ipynb`

## Data Sources
1. **Netflix Shows Dataset (`netflix_titles.csv`)** — Netflix Movies and TV Shows catalog dataset hosted on Kaggle (Shivam Bansal).
2. **TMDB 5000 Movies Dataset (`tmdb_5000_movies.csv`)** — movie metadata dataset from The Movie Database (TMDB), accessed via Kaggle.

## Key Findings (n = 644 matched movies)
- **Ratings (`vote_average`):** Mean = 6.32, SD = 0.77.
- **Spearman Correlation:** r = 0.3491, p = 6.77e-20 (statistically significant moderate positive correlation).
- **Mann-Whitney U Test (`>= 6.5` vs. `< 6.5`):** Median popularity 32.27 (n = 285) vs. 20.69 (n = 359), U = 66677.0, p = 3.65e-11.
