# Data Analysis Projects 📊

Two Python data science analyses completed as the final project for **CS 322 — Data Wrangling** at Northeastern Illinois University (December 2024).

**Authors:** Jessica Salgado & Jennifer McDonnell
**Instructor:** Professor Lizi Zhu

---

## Part 1 — K-Means Clustering: Chicago TIF District Property Tax & Expenses

### What It Does
Groups Chicago Tax Increment Financing (TIF) districts into clusters based on their Property Tax Extraction and Expense patterns, using a **custom-built K-Means algorithm implemented from scratch**.

### Key Findings
- Districts were grouped into **4 clusters** revealing distinct financial profiles:
  - Cluster 1: Low property tax, low expenses
  - Cluster 2: High property tax, high expenses
  - Clusters 3 & 4: Mid-range combinations
- **Silhouette Score: 0.4360** — indicates moderately well-defined clusters with some natural overlap between district profiles

### Methodology
- **Data cleaning:** Removed districts with 8 or fewer valid observations; filled missing values with district-level averages
- **Algorithm:** Custom K-Means implementation (not sklearn) — includes centroid initialization, cluster assignment, centroid updating, and convergence checking
- **Evaluation:** Silhouette Score to measure cluster cohesion and separation

### Tools & Libraries
`Python` `NumPy` `pandas` `matplotlib` `scikit-learn (silhouette_score only)`

📓 **Notebook:** [`part_one.ipynb`](part_one.ipynb)

---

## Part 2 — Linear Regression: Palmer Penguins Dataset

### What It Does
Investigates the relationship between **bill length** and **flipper length** across three penguin species using linear regression and hypothesis testing.

### Key Findings
| Metric | Value |
|---|---|
| Correlation (bill length vs. flipper length) | 0.65 (moderate positive) |
| Regression equation | Flipper Length = 127.33 + 1.67 × Bill Length |
| R-squared | 0.427 (bill length explains 42.7% of flipper length variability) |
| t-statistic | 15.69 |
| p-value | < 0.001 (7.21e-42) |

**Conclusion:** Bill length is a statistically significant predictor of flipper length. Gentoo penguins show notably longer flipper lengths compared to Adelie and Chinstrap species.

### Methodology
1. **Preliminary analysis** — mean, covariance, correlation, and correlation heatmap
2. **Linear regression** — OLS model via statsmodels
3. **Hypothesis testing** — t-test to confirm statistical significance (rejected null hypothesis)
4. **Visualization** — scatterplot with regression line, boxplot by species

### Tools & Libraries
`Python` `pandas` `NumPy` `statsmodels` `scipy` `matplotlib` `palmerpenguins`

📓 **Notebook:** [`part_two.ipynb`](part_two.ipynb)

---

## How to Run

**Prerequisites:**
```bash
pip install numpy pandas matplotlib scikit-learn statsmodels scipy palmerpenguins
```

**Part 1** — Update the `file_path` variable in `part_one.ipynb` to point to your local copy of the Chicago TIF dataset, then run all cells.

**Part 2** — No dataset download needed. The Palmer Penguins library loads the dataset automatically. Run all cells in `part_two.ipynb`.

---

## Repository Contents

| File | Description |
|---|---|
| `part_one.ipynb` | K-Means clustering notebook (Chicago TIF data) |
| `part_two.ipynb` | Linear regression notebook (Palmer Penguins) |
| `CS_322_Final_Report.pdf` | Written report with full methodology and results |
| `CS322_Final_Pres.pdf` | Presentation slides |

---

## Author

**Jessica Salgado**
Data Analyst — Chicago, IL
[LinkedIn](https://linkedin.com/in/jessica-salgado-933964191) · [GitHub](https://github.com/jess-salgado)
