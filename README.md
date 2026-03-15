# 🎬 Netflix Movies & TV Shows — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-EDA-green)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs a complete **Exploratory Data Analysis (EDA)** on Netflix's content library using Python.  
The goal is to uncover patterns in content type, genres, release trends, country distribution, ratings, and movie durations — and generate actionable business insights from the data.

---

## 🎯 Key Questions Answered

1. Does Netflix have more Movies or TV Shows?
2. How has Netflix's content library grown over the years?
3. Which countries produce the most Netflix content?
4. What are the most popular genres on Netflix?
5. What age group does Netflix primarily target?
6. Which months does Netflix add the most content?
7. How long are Netflix movies on average?
8. Are there any correlations between numerical features?

---

## 📊 Visualizations Produced

| # | Analysis | Chart Type |
|---|----------|------------|
| 1 | Movies vs TV Shows | Pie Chart + Bar Chart |
| 2 | Content Growth Over Years | Line Chart |
| 3 | Top 10 Countries | Horizontal Bar Chart |
| 4 | Top 10 Genres | Horizontal Bar Chart |
| 5 | Rating Distribution | Bar Chart |
| 6 | Monthly Content Additions | Bar Chart |
| 7 | Movie Duration Distribution | Histogram + Boxplot |
| 8 | Feature Correlation | Heatmap |

---

## 🛠️ Tools & Libraries Used

| Tool | Purpose |
|------|---------|
| Python 3 | Core programming language |
| Pandas | Data loading, cleaning, manipulation |
| NumPy | Numerical operations |
| Matplotlib | Base visualizations |
| Seaborn | Statistical plots & styling |
| Jupyter Notebook | Interactive development environment |

---

## 📁 Project Structure

```
netflix-eda/
│
├── Netflix_EDA.ipynb        ← Main Jupyter Notebook with full analysis
├── netflix_titles.csv       ← Dataset (download from Kaggle)
├── README.md                ← You are here!
│
└── charts/                  ← All saved visualization images
    ├── missing_values_heatmap.png
    ├── movies_vs_tvshows.png
    ├── content_growth_yearly.png
    ├── top_countries.png
    ├── top_genres.png
    ├── rating_distribution.png
    ├── monthly_additions.png
    ├── movie_duration.png
    └── correlation_heatmap.png
```

---

## 🚀 How to Run This Project

### Step 1 — Download the Dataset
- Go to [Kaggle Netflix Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Download `netflix_titles.csv`
- Place it in the same folder as `Netflix_EDA.ipynb`

### Step 2 — Install Required Libraries
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 3 — Open the Notebook
```bash
jupyter notebook Netflix_EDA.ipynb
```

### Step 4 — Run All Cells
- Click **Kernel → Restart & Run All**
- All charts will be generated and saved automatically

---

## 💡 Key Insights

- 📽️ **~70% of Netflix content is Movies**, with TV Shows making up the rest
- 📈 **Content grew explosively between 2015–2019**, with a peak around 2019–2020
- 🇺🇸 **United States is the #1 content producer**, followed by India and UK
- 🎭 **International Movies, Dramas, and Comedies** are the top genres
- 🔞 **TV-MA (Mature Adults) is the most common rating** — Netflix targets adult audiences
- 📅 **Netflix adds the most content in Oct–Dec**, likely aligned with holiday seasons
- ⏱️ **Average movie duration is ~100 minutes**, with most between 75–120 minutes

---

## 📬 Connect With Me

- **LinkedIn:** [linkedin.com/in/neha-gangawane-528a31314](https://linkedin.com/in/neha-gangawane-528a31314)
- **Email:** nehagangawane2361@gmail.com

---

*This project was created as part of my Data Science portfolio.*
