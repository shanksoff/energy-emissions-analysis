# U.S. Energy Emissions & Renewables Analysis (2013–2023)

**Course:** QM 504 — Principles of Data Analytics · Walsh College · Fall 2025  
**Dataset:** U.S. Energy Information Administration (EIA) — built via API + web scraping  
**Scale:** 559 state-year observations · 50 states · 11 years

---

## Overview

This project statistically evaluates whether U.S. power sector emissions have declined significantly over the past decade and examines the relationship between renewable energy adoption and emissions intensity. State-level panel data covering CO₂, SO₂, and NOₓ emissions per MWh generated was assembled from scratch using the EIA API and EIA archive files, then analyzed using inferential statistics and regression.

---

## Research Questions

1. How have CO₂, SO₂, and NOₓ emissions intensities changed across U.S. states from 2013 to 2023?
2. Are these reductions statistically significant at the state level?
3. Do states with higher renewable energy penetration exhibit lower emissions intensity?
4. Are there significant regional differences in emissions intensity across the U.S.?
5. What is the strength and direction of the relationship between renewable share and each pollutant?

---

## Methodology

| Technique | Applied To |
|---|---|
| Paired t-test | 2013 vs. 2023 emissions intensity by state (CO₂, SO₂, NOₓ) |
| Independent t-test | High vs. low renewable share states |
| One-Way ANOVA | Emissions intensity across 4 U.S. regions |
| OLS Regression | Renewable share as predictor of emissions intensity |
| Pearson Correlation | Strength of renewable share vs. emissions relationships |
| Power / Type I & II Error Analysis | Statistical power visualization for each pollutant test |

---

## Key Findings

- **All three emissions declined significantly** from 2013 to 2023. CO₂ intensity fell by an average of **144.78 kg/MWh** (95% CI: [−175.39, −114.17], p = 1.06e-12); SO₂ by 0.60 kg/MWh (p = 7.75e-11); NOₓ by 0.26 kg/MWh (p = 2.85e-8).
- **Renewable share grew steadily** — from a national average of 7.7% in 2013 to 17.6% in 2023.
- **Higher renewable share is associated with lower CO₂ and SO₂ intensity** (both significant at p < 0.001). The CO₂ regression coefficient: −372.90 kg/MWh per unit increase in renewable share.
- **Significant regional differences exist** (ANOVA p < 1e-20 for all three pollutants). The West has the lowest emissions intensity; the Midwest and South the highest.
- **Vermont, Washington, Idaho, Oregon, and California** are the five cleanest states by average CO₂ intensity. **Texas, Florida, and Pennsylvania** are the three highest total emitters.

---

## Repository Structure

```
energy emissions/
├── data_preparation.ipynb     # EIA API calls, web scraping, cleaning, merging → eia_emissions_and_generation_cleaned.csv
├── data_analysis.ipynb        # Descriptive stats, inferential tests, regression, visualizations
└── README.md
```

> **Data files not included.** `data_preparation.ipynb` fetches all data directly from the EIA API and EIA website at runtime. Run this notebook first to generate `eia_emissions_and_generation_cleaned.csv`, then run `data_analysis.ipynb`.  
> An EIA API key is required — register for free at [eia.gov/opendata](https://www.eia.gov/opendata/).

---

## Tools & Libraries

`Python` · `pandas` · `numpy` · `scipy` · `statsmodels` · `requests` · `BeautifulSoup` · `seaborn` · `matplotlib`
