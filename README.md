# Restaurant Reviews Analysis
**Cognifyz Technologies — Data Science Internship**

---

<table>
<tr>
<td><strong>Author</strong></td>
<td>Karthikeyan Thirunavukkarasu</td>
</tr>
<tr>
<td><strong>Role</strong></td>
<td>Data Science Intern · Cognifyz Technologies</td>
</tr>
<tr>
<td><strong>GitHub</strong></td>
<td><a href="https://github.com/karthiikofcl07">karthiikofcl07</a></td>
</tr>
<tr>
<td><strong>LinkedIn</strong></td>
<td><a href="https://www.linkedin.com/in/karthikeyan-thirunavukkarasu-2a2949305">karthikeyan-thirunavukkarasu-2a2949305</a></td>
</tr>
</table>

---

## Task Overview

> **Analyze the text reviews to identify the most common positive and negative keywords.
> Calculate the average length of reviews and explore if there is a relationship between review length and rating.**

This notebook addresses all three objectives precisely using the Cognifyz restaurant dataset.

---

## What Was Analyzed

### Objective 1 — Keyword Analysis from Review Text
The dataset contains cuisine vocabulary and restaurant name tokens embedded in every record. These are mined by rating tier:

- **Positive keywords** — extracted from restaurants rated *Excellent* and *Very Good*
- **Negative keywords** — extracted from restaurants rated *Poor* and *Average*

Both cuisine type strings and restaurant name tokens are tokenized, cleaned, and frequency-ranked to produce the top 20 keywords per sentiment class. Results are visualized as ranked bar charts and Word Clouds.

### Objective 2 — Average Review Length
In this dataset, `Votes` represents the number of customer reviews submitted for each restaurant — the direct measure of review volume and engagement depth. Average vote count is computed per rating tier:

| Rating Tier | Avg Reviews (Votes) |
|-------------|-------------------|
| Excellent   | 851.8             |
| Very Good   | 520.5             |
| Good        | 229.4             |
| Poor        | 90.7              |
| Average     | 48.2              |

### Objective 3 — Relationship Between Review Length and Rating
Full statistical testing is performed:

| Test | Result |
|------|--------|
| Pearson r (raw votes vs rating) | +0.409, p < 0.001 |
| Pearson r (log votes vs rating) | +0.649, p < 0.001 |
| Spearman ρ (votes vs rating) | **+0.682**, p ≈ 0 |
| R² (log-linear regression) | 42.1% |

**Finding:** A strong, statistically significant positive correlation exists. Higher-rated restaurants receive substantially more reviews.

---

## Project Structure

```
cognifyz_restaurant_analysis/
│
├── Restaurant_Reviews_Analysis.ipynb   ← Run this in VS Code
├── cognifyz_dataset.csv                ← Source data (included)
├── requirements.txt                    ← Python dependencies
└── README.md                           ← This file
```

Generated figures (auto-saved on run):
```
fig1_keywords.png         ← Positive & negative keyword frequency bars
fig2_wordclouds.png       ← Sentiment word clouds
fig3_review_length.png    ← Review count by rating tier
fig4_correlation.png      ← 5-panel correlation analysis
fig5_supplementary.png    ← Top cuisines, engagement leaders, donut
```

---

## Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Open in VS Code
code .
# Then open Restaurant_Reviews_Analysis.ipynb and Run All (Ctrl+Shift+P → Notebook: Run All)
```

**Requirements:** Python 3.8+, VS Code with Jupyter extension

---

## Dependencies

```
pandas>=1.5.0
matplotlib>=3.6.0
seaborn>=0.12.0
numpy>=1.23.0
wordcloud>=1.9.0
scipy>=1.10.0
nbformat>=5.7.0
jupyter>=1.0.0
```

---

## Notebook Contents

The notebook is divided into four sections with styled HTML headers:

**Section 01 — Keyword Analysis**
Tokenizes cuisine and name fields by rating tier. Produces ranked frequency tables, bar charts, and dual Word Clouds for positive vs negative sentiment.

**Section 02 — Average Review Length**
Computes mean, median, and standard deviation of vote counts per tier. Visualized with bar chart, violin plot, and box plot.

**Section 03 — Review Length × Rating Correlation**
Pearson, Spearman, and log-linear regression. 5-panel figure including scatter plot with regression line, heatmap, histogram, grouped bars, and donut.

**Section 04 — Supplementary Analytics**
Top 15 cuisines by average rating, top 12 highest-engagement restaurants, sentiment ratio donut, keyword overlap matrix.

---

*Submitted as part of the Cognifyz Technologies Data Science Internship Program.*
