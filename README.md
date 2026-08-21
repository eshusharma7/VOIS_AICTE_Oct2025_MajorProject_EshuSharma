# 🎬 Netflix Movies & TV Shows Data Analysis & Visualization

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Data%20Visualization-3776AB?style=for-the-badge)](https://seaborn.pydata.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Internship](https://img.shields.io/badge/Project-VOIS%20%2F%20AICTE-008080?style=for-the-badge)](https://www.aicte-india.org/)

An in-depth Exploratory Data Analysis (EDA) on 7,780+ Netflix titles to uncover global content distribution, genre popularity, temporal addition trends, and country-level production patterns.

Completed as part of the **Vodafone Idea Foundation (VOIS) & AICTE Internship Program**.

---

## 📌 Business & Analytical Objectives

1. **Content Type Breakdown:** Analyze the volume split between Movies and TV Shows.
2. **Geographical Distribution:** Identify top content-producing nations globally.
3. **Genre & Trend Analysis:** Trace the evolution of top genres added over time (2008–2021).
4. **Data Cleaning & Pipeline:** Handle missing values, parse date formats, and explode multi-value genre/country records for accurate metrics.

---

## 📊 Key Insights & Analytical Findings

### 🌍 Top Content Producing Countries
* **United States** leads globally with **3,296 titles**.
* **India** ranks 2nd with **990 titles**, driven heavily by Bollywood films.
* **United Kingdom** ranks 3rd with **722 titles**.
* Other notable contributors: *Canada (412), France (349), Japan (287), South Korea (212)*.

### 🎭 Most Popular Genres on Netflix
1. **International Movies:** 2,437 titles
2. **Dramas:** 2,106 titles
3. **Comedies:** 1,471 titles
4. **International TV Shows:** 1,199 titles
5. **Documentaries:** 786 titles

### 📈 Temporal Growth Trends
* Content additions experienced **exponential growth after 2015**, peaking around 2019–2020.
* Movies consistently outpace TV Shows in annual content additions.

---

## 🛠️ Data Cleaning & Pipeline (Python Code)

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 1. Load Dataset & Remove Duplicates
df = pd.read_csv('Netflix Dataset.csv')
df.drop_duplicates(inplace=True)

# 2. Impute Missing Values
df['Country'].fillna('Unknown', inplace=True)
df['Rating'].fillna('Not Rated', inplace=True)

# 3. Parse Dates & Extract Addition Year
df['Release_Date'] = pd.to_datetime(df['Release_Date'].astype(str).str.strip(), errors='coerce')
df['Year_Added'] = df['Release_Date'].dt.year

# 4. Explode Multi-Value Country & Genre Columns
countries_exploded = df['Country'].str.split(', ').explode()
genres_exploded = df['Type'].str.split(', ').explode()
