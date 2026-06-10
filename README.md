# Nepal Earthquake 2015 — Data Analysis

A data analysis project examining the 2015 Gorkha earthquake using
village-level severity index data and district-level casualty records.

---

## Project Overview

On April 25, 2015, a 7.8 magnitude earthquake struck Nepal near Gorkha
district, killing nearly 9,000 people and destroying hundreds of thousands
of homes. This project analyzes a village-level severity index across
3,985 villages and 75 districts to answer one core question:

> **Does the severity index accurately predict where people actually died
> — and what really drove earthquake impact?**

---

## Key Findings

1. **Severity and deaths correlate at only 0.443** — moderate, not strong.
   The index partially predicts casualties but misses critical factors.

2. **Hazard intensity drives 78% of the severity score.**
   Poverty and housing quality — which determine survival — barely
   influence the index (r < 0.08).

3. **94.2% of all deaths occurred in Bagmati province** across just
   13 districts, while 4 provinces had fewer than 10 deaths combined.

4. **Sindhupalchowk paradox** — highest death toll (3,425) but only
   moderate severity score (1.21). Remoteness and lack of emergency
   access explain the gap the index failed to capture.

5. **Madhesh anomaly** — relatively high severity scores but near-zero
   deaths. The index overestimates risk in vulnerable but geographically
   protected Terai districts.

6. **One outlier effect** — removing Kathmandu N.P. drops the exposure
   correlation from 0.350 to 0.274, showing how one extreme data point
   can inflate a statistic.

---

## Visualizations

### Top 15 Districts by Average Severity
![Top 15 Districts](images/top15_districts.png)

### Severity Score vs Actual Deaths by District
![Severity vs Deaths](images/severity_vs_deaths.png)

### Earthquake Impact by Province
![Provincial Impact](images/provincial_impact.png)

---

## Project Structure

```
nepal-earthquake-analysis/
├── nepal_earthquake_analysis.ipynb         # Main analysis notebook
├── README.md
├── images/
│   ├── top15_districts.png
│   ├── severity_vs_deaths.png
│   └── provincial_impact.png
└── data/
    ├── nepal-earthquake-severity-index-latest.csv
    ├── 2015-earthquake-data.csv
    ├── nepal_earthquake_clean.csv
    └── nepal_district_summary.csv
```

---

## Analysis Steps

- **Step 1** — Load, inspect, clean, and merge two datasets across
  different administrative boundary systems
- **Step 2** — Correlation analysis of severity drivers — hazard,
  exposure, housing, poverty
- **Step 3** — Regional and provincial comparison using Nepal's current
  7-province federal structure
- **Step 4** — Sensitivity checks, outlier analysis, findings documentation

---

## Tools & Libraries

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| pandas | Data manipulation and merging |
| matplotlib | Charts and visualizations |
| seaborn | Statistical heatmaps |
| Jupyter Notebook | Interactive analysis environment |

---

## Data Sources

- **Nepal Earthquake Severity Index**
  Kaggle — nepal-earthquake-severity-index-latest
 (https://www.kaggle.com/datasets/imtkaggleteam/nepal-earthquake)

- **2015 Earthquake Casualties by District**
  GitHub Gist — devachiro
  [https://gist.github.com/devachiro/566aae75340337092152d2bafc0e8821]
  Original data: Nepal National Planning Commission (NPC)

---

## How to Run

1. Clone the repo
```bash
   git clone https://github.com/yourusername/nepal-earthquake-analysis
```

2. Install dependencies
```bash
   pip install pandas matplotlib seaborn jupyter
```

3. Launch Jupyter
```bash
   jupyter notebook nepal_earthquake.ipynb
```

4. Run **Kernel → Restart & Run All**

---

## Process Note

This project was completed with AI assistance (Claude by Anthropic)
for code syntax, debugging, and technical guidance.

All analytical decisions, interpretations, and insights were my own:
- Identifying the Madhesh anomaly (high severity, near-zero deaths)
- Catching the double-counting error in regional aggregation
- Recognizing Nepal's 77-district boundary change and its impact on the data
- Deciding to remap old development regions to current 7 provinces
- Writing all findings and conclusions

AI was used as a learning tool, not a replacement for thinking.

---

## Feedback

> If you spot any errors in the analysis, incorrect data interpretations,
> or have suggestions for improvement, please open an issue or reach out.
> Always looking to learn.

---

## Author

**Sworup Dhungana**
Aspiring Data Analyst | Kathmandu, Nepal
GitHub: (https://github.com/sworup-D)

---

*Data analysis project — June 2025*
