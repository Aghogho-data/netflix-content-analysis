# 🎬 Netflix Content Analysis (2008–2021) | Power BI Dashboard

An interactive Power BI dashboard analysing **8,807 Netflix movies and TV shows**. It covers how the catalogue grew, who it is made for, where the content comes from, and the rise of Nollywood on the platform.

![Overview](overview.png)

---

## 📌 Project Overview

**Business questions answered:**
1. How has Netflix's content library grown over time?
2. What is the balance between movies and TV shows?
3. Which audiences is the catalogue built for?
4. Which months does Netflix add the most content?
5. Which countries and genres dominate the catalogue?
6. How has Nigerian (Nollywood) content grown on Netflix?

**Tools:** Power BI Desktop · Power Query · DAX · Filled Map (Bing)

**Dataset:** [Netflix Movies and TV Shows (Kaggle, Shivam Bansal)](https://www.kaggle.com/datasets/shivamb/netflix-shows): 8,807 titles, 12 columns. It covers titles added up to September 2021.

---

## 🧹 Data Cleaning (Power Query)

| Issue found | Fix applied |
|---|---|
| **Broken rows:** line breaks inside quoted text split 2 titles across 4 rows (8,809 rows instead of 8,807) | Set the CSV source to *Ignore quoted line breaks*, which restored the correct 8,807 rows |
| Blank `director` (2,634), `cast` (825) and `country` (831) | Replaced with "Unknown" |
| 3 titles had their duration in the `rating` column (e.g. "74 min") | Moved the value to `duration` and set the rating to "NR", using conditional columns |
| `duration` mixed minutes and seasons ("90 min", "2 Seasons") | Split into `duration value` (number) and `duration unit` |
| `country` and `listed_in` held several values in one cell | Built separate **Country** (10,843 rows) and **Genre** (19,323 rows) tables using *split into rows* and *trim* |
| Untrimmed country names (" India" vs "India") inflated the country count to 197 | Trimmed, giving **123** distinct countries |
| 10 titles had no `date_added` | Kept as blank and excluded from time-based visuals only |
| `director` held several names in one cell (614 titles), splitting directors' totals | Built a separate **Director** table (split into rows, trimmed, "Unknown" removed) |
| 14 US content ratings are hard to read for a non-US audience | Grouped them into 5 **audience groups**: Kids, Older Kids, Teens, Adults, Not Rated |

---

## 🗂️ Data Model

A simple star-style model:

```
Country (many) ──► netflix_titles (1) ◄── (many) Genre
                         │ show_id
                         ▼
                   Director (many)
```

- `netflix_titles[show_id]` is linked one-to-many to `Country`, `Genre` and `Director`, with **cross-filter direction set to Both**.
- Counts use `DISTINCTCOUNT(show_id)`, so co-produced titles and multi-genre titles are not double-counted.

**Key DAX measures**
```DAX
Total Titles   = DISTINCTCOUNT(netflix_titles[show_id])
Movies         = CALCULATE([Total Titles], netflix_titles[type] = "Movie")
TV Shows       = CALCULATE([Total Titles], netflix_titles[type] = "TV Show")
% Movies       = DIVIDE([Movies], [Total Titles])
Nigerian Titles = CALCULATE([Total Titles], Country[country] = "Nigeria")

Top Country =
VAR TopRow =
    TOPN(1, FILTER(VALUES(Country[country]), Country[country] <> "Unknown"),
         [Total Titles], DESC)
RETURN MAXX(TopRow, Country[country])
```

---

## 📊 Dashboard Pages

### 1. Overview
KPI cards with icons, titles added per year, the audience breakdown (with a **ratings tooltip page** whose title changes with the group you hover over), movies vs TV shows, and additions by month.

![Overview](overview.png)

### 2. Global & Genre View
A filled map of content by country, the top 10 producing countries, the most common genres, and a **Nollywood spotlight**. Hovering over a country or a Nollywood year opens a **Top Directors tooltip page**, e.g. *Top Directors – Nigeria (2020)*.

![Global & Genre](global_genre.png)

### 3. Insights & Recommendations
![Insights](insights.png)

---

## 💡 Key Insights

1. **Content boom, then slowdown:** additions grew from 82 titles in 2015 to a peak of **2,016 in 2019**, then eased in 2020–21.
2. **Movies dominate (70%):** 6,131 movies vs 2,676 TV shows. TV additions hit their peak (595) in 2020, while movie additions fell.
3. **Adult-focused catalogue:** **46%** of titles are for adults and only **6%** are for young kids.
4. **Q4 is peak season:** December (813) and October (760) are the busiest months, and February (454) is the quietest.
5. **US-led but global:** titles come from 123 countries. The US (3,690), India (1,046) and the UK (806) lead. South Korea and Japan lean towards TV, while India is 92% movies.
6. **Nollywood is rising:** there were only 4 Nigerian titles before 2019, then **99 from 2019 to 2021**, led by directors **Kunle Afolayan (7)** and **Omoni Oboli (6)**. 91% of them are movies.

## ✅ Recommendations

1. **Focus on quality over volume** as catalogue growth slows.
2. **Invest more in series**, which keep subscribers engaged for longer.
3. **Expand kids and family content** to win household subscriptions.
4. **Keep big releases in Q4**, and use February for promotions.
5. **Grow international originals**, especially Korean and Japanese series.
6. **Commission Nigerian TV series** from proven Nollywood directors like Kunle Afolayan, to build on this momentum.

---

## ⚠️ Limitations

- The data stops in **September 2021**, so 2021 is a partial year.
- The dataset shows what was **added** to Netflix, not viewership or popularity.
- Historic country names (e.g. *Soviet Union*, *West Germany*) are kept as Netflix recorded them.

---

## 📁 Repository Structure

```
netflix-content-analysis/
├── Netflix-Dashboard.pbix
├── overview.png
├── global_genre.png
├── insights.png
└── README.md
```

The raw data (`netflix_titles.csv`) can be downloaded from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows).

---

## 👩🏾‍💼 Author

**Aghogho Faith Awaritoma, ACA**
Chartered Accountant · Microsoft Certified Power BI Data Analyst (PL-300) · Fabric Analytics Engineer (DP-600)

📧 awaritomaf@gmail.com · 🔗 [LinkedIn](https://www.linkedin.com/in/awaritomafaith) · 🌐 [Portfolio](https://aghogho-data.github.io)

*Netflix and the Netflix logo are trademarks of Netflix, Inc. This is a personal portfolio project and is not affiliated with Netflix.*
