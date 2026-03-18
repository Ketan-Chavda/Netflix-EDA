# 🎬 Netflix Content Strategy — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Portfolio](https://img.shields.io/badge/Portfolio-Project%202%20of%205-E50914)

> **DA/BA Portfolio Project 2** — Exploratory Data Analysis on Netflix's content catalog to uncover strategy patterns, audience targeting, and market trends.

---

## 📌 Problem Statement

Netflix operates in **190+ countries** with a catalog of **8,800+ titles**. As a Data Analyst, the goal is to explore this dataset and answer real business questions:

- What type of content dominates Netflix's catalog — Movies or TV Shows?
- Who is Netflix's primary target audience based on content ratings?
- Which countries and genres dominate the platform?
- How has Netflix's content strategy evolved over time?
- Is Netflix shifting its focus toward TV originals?

---

## 📂 Repository Structure

```
Netflix-EDA/
│
├── Netflix_EDA_Ketan_Chavda.ipynb     # Main Jupyter Notebook (full analysis)
├── netflix_titles.csv                  # Dataset (Kaggle)
├── Netflix_EDA_Report.pdf             # EDA Summary Report
├── Netflix_EDA_Presentation.pptx      # Presentation Deck (9 slides)
└── README.md                          # This file
```

---

## 📊 Dataset Information

| Detail | Info |
|--------|------|
| Source | [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| Rows | 8,807 |
| Columns | 12 |
| Time Period | 2008 to 2021 |

**Columns:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

---

## 🔧 Tools & Libraries

```python
import pandas as pd           # Data manipulation
import numpy as np            # Numerical operations
import matplotlib.pyplot as plt    # Base plotting
import seaborn as sns          # Statistical visualization
import calendar                # Month name conversion
```

---

## 🗂️ Project Workflow

```
1. Import Libraries
2. Load Dataset
3. Initial Data Exploration  →  shape, dtypes, nulls, describe
4. Data Cleaning             →  handle nulls, fix dates, feature engineering
5. EDA
   ├── Univariate Analysis   →  Movies vs TV Shows, Ratings, Year trends
   ├── Bivariate Analysis    →  Countries, Genres, Movie duration
   └── Multivariate Analysis →  Content type over years, Monthly patterns
6. Business Insights & Recommendations
```

---

## 🧹 Data Cleaning Summary

| Column | Missing % | Strategy | Reason |
|--------|-----------|----------|--------|
| `director` | 29.9% | Fill → 'Unknown' | Missing is meaningful |
| `cast` | 9.4% | Fill → 'Unknown' | Missing is meaningful |
| `country` | 9.4% | Fill → 'Unknown' | Missing is meaningful |
| `rating` | 0.04% | Fill → Mode | Very few missing |
| `date_added` | 0.11% | Drop rows | Negligible, needed for analysis |
| `duration` | 0.03% | Fix data error | Values misplaced in rating column |

**Result:** 8,807 rows → **8,797 rows** | 12 columns → **14 columns**  
**New features created:** `year_added`, `month_added`

---

## 📈 Key Findings

### 1. 🎬 Movies vs TV Shows — 70/30 Split
- 70% Movies vs 30% TV Shows
- Gap is **narrowing post-2019** — Netflix is shifting toward TV originals
- TV Shows recovered faster post-COVID

### 2. 👥 Adult Audience Dominates
- **TV-MA** is the most common rating (18+ content)
- Family/kids content is underrepresented — a retention opportunity

### 3. 📅 Content Peaked in 2019
- Highest number of titles added in 2019
- Sharp **COVID-19 dip in 2020** — production shutdowns impacted the pipeline
- Recovery visible in 2021

### 4. 🌍 USA #1, India #2
- USA leads content production by a large margin
- **India ranks 2nd** — reflects aggressive expansion into the Indian market

### 5. 🌐 International Movies is the #1 Genre
- 2,752 titles — Netflix's global strategy is its competitive advantage
- Cross-border content (Squid Game, Money Heist) drives international growth

### 6. 🎥 Average Movie Duration ~99 Minutes
- Near-normal distribution centered at 90–100 mins
- Outliers: 3 min (short films/errors) to 312 min (documentaries)

### 7. 📉 Movies vs TV Gap Narrowing Post-2019
- Movies took a sharper COVID hit
- TV Shows more resilient and recovering faster

### 8. 📅 July & December — Peak Addition Months
- Aligns with **summer holidays** and **Christmas/New Year** season
- February is the slowest month — targeted retention opportunity

---

## 💡 Business Recommendations

| # | Recommendation |
|---|----------------|
| 01 | Invest in TV originals — they reduce churn and boost watch time |
| 02 | Expand family/kids content to capture household subscriptions |
| 03 | Double down on India, Korea, Spain for cross-border content |
| 04 | Build a content buffer to handle supply disruptions |
| 05 | Launch retention campaigns in Jan–Feb to counter post-holiday churn |
| 06 | Use viewership data to identify regional content with global potential |

---

## 🛠️ Skills Demonstrated

| Technique | Purpose |
|-----------|---------|
| `fillna()`, `dropna()` | Handling 6 columns with missing values |
| `pd.to_datetime()` | Fixing date column data type |
| `str.split().explode()` | Flattening multi-value columns (country, genres) |
| `str.extract('\d+')` | Extracting numeric values from strings |
| `groupby().size()` | Multivariate aggregation |
| Feature Engineering | `year_added`, `month_added` from `date_added` |
| Visualizations | countplot, barplot, lineplot, histplot |

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Ketan-Chavda/Netflix-EDA.git
cd Netflix-EDA

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch Jupyter Notebook
jupyter notebook Netflix_EDA_Ketan_Chavda.ipynb
```

---

## 📁 Portfolio Roadmap

| # | Project | Status |
|---|---------|--------|
| 01 | RSVP Movies — SQL Case Study | ✅ Completed |
| 02 | Netflix — EDA with Python | ✅ Completed |
| 03 | Lead Scoring — Logistic Regression | 🔄 Up Next |
| 04 | Credit Risk — Classification | ⏳ Upcoming |
| 05 | E-commerce — Capstone Project | ⏳ Upcoming |

---

## 👤 Author

**Ketan Chavda**  
📎 GitHub: [github.com/Ketan-Chavda](https://github.com/Ketan-Chavda)

---

*Project 2 of 5 — DA/BA Portfolio*
