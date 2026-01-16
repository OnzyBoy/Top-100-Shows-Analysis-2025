# 📺 Top 100 TV Shows Analysis (Global 2025)

## 🎯 Project Overview

This project explores **the top 100 TV shows globally in 2025**, analyzing patterns in popularity, ratings, genre distribution, and country of origin.  

The main objectives were:

- Identify **most popular shows** by country 🌎  
- Identify **highest-rated shows** by country ⭐  
- Explore **genre dominance** by region 🎭  
- Analyze **popularity vs rating mismatches** 🔍  
- Discover **underrated shows** (high rating, low popularity) 💎  

This analysis helps understand **global content trends**, audience preferences, and potential hidden gems that are critically acclaimed but underexposed.

---

## 🗂 Dataset

- **Source:** Kaggle – [Top Rated TV Shows Dataset 2025](https://www.kaggle.com/datasets/raveennimbiwal/top-rated-tv-shows-dataset-global-2025/data)  
- **Total Shows:** 2,000  
- **Columns:**
  - `id` – Unique show identifier
  - `title` – International or primary title
  - `original_title` – Original language title
  - `overview` – Short description
  - `premiere_date` – First air date
  - `popularity` – TMDB popularity score
  - `genre` – Comma-separated genres
  - `country_origin` – Country of production
  - `original_language` – Original spoken language
  - `rating` – Average user rating (0–10 scale)
  - `votes` – Total user votes
  - Additional engineered columns: `genre_list`, `primary_genre`, `genre_count`, `release_year`

**Data Quality Checks:**

- ✅ No duplicate entries  
- ✅ Minor missing values in `overview` and `country_origin`  
- ✅ Ratings range: 7.086 → 8.9  
- ✅ Popularity range: 0.392 → 338.25  

---

## 📊 Key Insights

### 1️⃣ Most Popular Shows by Country

- **USA dominates global popularity** with *Stranger Things* leading at 338.25 🌟  
- **Canada** and **Japan** punch above their weight with high popularity shows (*Vikings*, *One-Punch Man*)  
- **Animation and Sci-Fi shows** often dominate non-US popularity  
- Popularity does **not always correlate with quality ratings**  

---

### 2️⃣ Highest-Rated Shows by Country

- **Breaking Bad (USA)** tops ratings at 8.9, confirming dataset integrity ✅  
- Many **highly rated shows are less popular**, e.g., *I Am Not an Animal* (UK), *Cosmos: A Personal Voyage* (USA)  
- Animation and documentaries consistently score high, suggesting **critical acclaim is genre-dependent**  

---

### 3️⃣ Genre Dominance by Country

| Country | Dominant Genre |
|---------|----------------|
| USA | Drama |
| Japan | Animation |
| UK | Drama |
| South Korea | Drama |
| Canada-US co-productions | Sci-Fi & Fantasy |

- **Drama dominates globally**, reflecting flexibility and wide appeal  
- **Japan specializes in Animation**, indicating strong cultural content identity  
- Co-productions leverage **Sci-Fi & Fantasy** for international reach  

---

### 4️⃣ Popularity vs Rating Mismatch

- **South Korea & Japan:** High ratings but moderate/low popularity → quality over exposure  
- **USA & Canada:** Moderate ratings but very high popularity → marketing-driven  
- **Mexico & Colombia:** Good content but limited global visibility  

📌 Insight: **Popularity measures reach, rating measures quality.** Both are important but not interchangeable.

---

### 5️⃣ Underrated Shows 💎

**Definition:**  
- Popularity **below median** (< 8.25)  
- Rating **≥ 75th percentile** (≥ 8.2)  

**Top 5 Underrated Shows Globally:**

| Show | Rating | Popularity | Country | Genres |
|------|--------|-----------|--------|--------|
| Kamisama Kiss | 8.64 | 8.10 | Japan | Animation, Comedy, Sci-Fi & Fantasy |
| Primal | 8.623 | 7.91 | USA | Action & Adventure, Animation, Drama |
| I Am Not an Animal | 8.6 | 1.66 | UK | Animation, Comedy, Sci-Fi & Fantasy |
| Villainous | 8.6 | 1.87 | Mexico | Animation |
| Blue Planet II | 8.6 | 2.64 | UK | Documentary, Family |

**Observations:**

- Animation and documentaries dominate underrated shows  
- Older and international shows often underexposed  
- Cult classics exist globally: high rating but low popularity  

---

## 🔍 Insights & Takeaways

1. **Popularity ≠ Quality:** Viral shows often don’t match top ratings  
2. **Country & Genre Influence:** Regional trends reflect production focus and audience preference  
3. **Hidden Gems Exist:** Underrated shows represent opportunities for **discovery, recommendation, and distribution**  
4. **Data-Driven Thresholds:** Popularity median and 75th percentile rating effectively identify hidden gems  

---

## 📢 Author

**Aristo Ayako**  
- Data Science & Analytics Enthusiast  
- Portfolio Project: TV Show Analysis & Insights  
- Connect on [LinkedIn](https://www.linkedin.com/in/aristo-ayako)  

---

- 🌎 Global insights  
- ⭐ Ratings  
- 🎭 Genre / content type  
- 💎 Hidden gems / underrated shows  
- 🔍 Analytical observation  
- ✅ Data quality check  
- 🚀 Future extensions  

---

