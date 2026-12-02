# 🎬 Netflix Data Analysis – SQL Project

This project is an **end-to-end exploratory data analysis (EDA) of Netflix's content catalogue** using **SQL (MySQL)**.
It analyzes **movies, TV shows, directors, cast, countries, ratings, genres, and release trends** to uncover insights about what Netflix offers and how its library has evolved.

---

## 📌 Problem Statement
Netflix serves 280M+ paid members across 190+ countries and hosts thousands of titles. This project aims to answer:
- How many Movies vs TV Shows are on the platform?
- Which countries, genres, ratings, and release years dominate the catalogue?
- Who are the notable directors and actors (with a focus on Indian content)?
- How much content contains mature themes, and how complete is the metadata?

---

## 🛠️ Tools & Technologies
- **SQL (MySQL Workbench)** → Database creation, data loading, querying, and analysis
- **SQL Concepts Used** → `SELECT`, `WHERE` (`IS NULL`, `IS NOT NULL`, `LIKE`), `GROUP BY`, `ORDER BY`, `LIMIT`, aggregate functions (`SUM()`, `COUNT()`, `MAX()`), `CASE` statements, subqueries, and string/type functions (`CAST()`, `TRIM()`, `REPLACE()`)

---

## 🗂️ Dataset Description
The dataset contains **8,807 titles** stored in a single table, `netflix`.

| Column | Description |
|---|---|
| `show_id` | Unique ID of each title |
| `type` | Movie or TV Show |
| `title` | Name of the movie / TV show |
| `director` | Director(s) of the title |
| `casts` | Cast members (actors / actresses) |
| `country` | Country of origin |
| `date_added` | Date the title was added to Netflix |
| `release_year` | Year the title was released |
| `rating` | Age-restriction rating (e.g., TV-MA, PG-13) |
| `duration` | Length in minutes (movies) or number of seasons (TV shows) |
| `listed_in` | Genre(s) of the title |
| `description` | Short summary of the title |

### Schema
```sql
CREATE DATABASE netflix_database;
USE netflix_database;

CREATE TABLE netflix (
    show_id      VARCHAR(5),
    type         VARCHAR(10),
    title        VARCHAR(250),
    director     VARCHAR(550),
    casts        VARCHAR(1050),
    country      VARCHAR(550),
    date_added   VARCHAR(55),
    release_year INT,
    rating       VARCHAR(15),
    duration     VARCHAR(15),
    listed_in    VARCHAR(250),
    description  VARCHAR(550)
);
```

---

## 🔄 Project Workflow
1. **Database & Table Creation**
   - Created `netflix_database` and the `netflix` table with appropriate data types
2. **Data Loading**
   - Inserted the Netflix titles into the table using `INSERT INTO ... VALUES`
3. **Exploratory Analysis with SQL**
   - Wrote 15 business-driven queries covering content mix, ratings, geography, genres, people, and content themes
4. **Insight Generation**
   - Interpreted query results to summarize trends and strategic takeaways

---

## ❓ Business Questions Solved
1. Count the number of Movies vs TV Shows
2. Find the most common rating
3. List all movies released in a specific year (e.g., 2020)
4. Find the top 5 countries with the most content on Netflix
5. Identify the longest movie
6. Find content added in the last 5 years
7. Find all movies/TV shows by director *Rajiv Chilaka*
8. List all TV shows with more than 5 seasons
9. Count the number of content items in each genre
10. Find the years with the highest content release in India (top 5)
11. List all movies that are documentaries
12. Find all content without a director
13. Find how many movies actor *Salman Khan* appeared in during the last 10 years
14. Find the top actors appearing in the most Indian-produced content
15. Categorize content as **'Bad'** / **'Good'** based on the keywords *'kill'* and *'violence'* in the description

---

## 💻 Sample Queries

**1. Movies vs TV Shows**
```sql
SELECT SUM(CASE WHEN type = 'movie'   THEN 1 ELSE 0 END) AS 'Number of Movies',
       SUM(CASE WHEN type = 'tv show' THEN 1 ELSE 0 END) AS 'Number of TV Shows'
FROM netflix;
```

**5. Longest movie**
```sql
SELECT title AS 'Movie', duration AS 'Duration'
FROM netflix
WHERE type = 'movie'
  AND CAST(TRIM(REPLACE(duration, ' min', '')) AS UNSIGNED) =
      (SELECT MAX(CAST(TRIM(REPLACE(duration, ' min', '')) AS UNSIGNED))
       FROM netflix WHERE type = 'movie');
```

**15. Content categorization using CASE**
```sql
SELECT
  SUM(CASE WHEN description LIKE '%kill%' OR description LIKE '%violence%' THEN 1 ELSE 0 END) AS 'Number of Bad content',
  SUM(CASE WHEN description LIKE '%kill%' OR description LIKE '%violence%' THEN 0 ELSE 1 END) AS 'Number of Good content'
FROM netflix;
```

---

## 📊 Key Results

| Question | Result |
|---|---|
| Movies vs TV Shows | **6,131 Movies** vs **2,676 TV Shows** (~70% / 30%) |
| Most common rating | **TV-MA** |
| Top 5 countries | United States, India, United Kingdom, Japan, South Korea |
| Longest movie | **Black Mirror: Bandersnatch** (312 min) |
| TV shows with > 5 seasons | The Great British Baking Show (9), Saved by the Bell (9), Grace and Frankie (7), Nailed It (6), Numberblocks (6), Lucifer (6) |
| Top Indian release years (by count) | 2017 (101), 2018 (94), 2019 (87), 2020 (75), 2016 (73) |
| Salman Khan movies (last 10 years) | 1 |
| 'Bad' vs 'Good' content (keyword-based) | **342** vs **8,465** |

---

## 🔍 Key Insights
- 🎥 **Movies outnumber TV Shows** roughly 70% to 30%
- 🔞 **TV-MA** is the most common rating, pointing to a strong mature-audience catalogue
- 🌍 The **United States** leads in content volume, with **India** in second place
- 🇮🇳 Indian content peaked around **2016–2020**, with 2017 the highest year
- 📚 Documentaries are a large genre, and several long-running series exceed 5 seasons
- ⚠️ **Metadata gaps** are common: many titles are missing director and/or cast information
- 🎭 About **4%** of descriptions contain violence-related keywords (`kill` / `violence`)

---

## ✅ Conclusion
The analysis shows Netflix has grown into a globally diversified platform with an emphasis on:
- International and regional content (especially from India)
- Long-form TV series and documentaries
- Diverse genres with a notable share of mature themes

These findings can support **content acquisition strategy**, **regional expansion decisions**, and **improved data quality** initiatives, while highlighting challenges such as metadata completeness and growing market competition.

---

## 🚀 Future Enhancements
- Split multi-value columns (`casts`, `country`, `listed_in`) into separate rows for accurate per-actor, per-country, and per-genre counts
- Use `date_added` (converted to a proper `DATE`) for the "last 5 years" analysis
- Add window functions and CTEs for deeper trend analysis
- Build a **Power BI / Tableau** dashboard on top of the SQL results
- Add sentiment or topic analysis on descriptions instead of simple keyword matching

---

## 📁 Repository Structure
```
├── Netflix_Project_Report.pdf   # Full project report with queries and outputs
├── netflix_queries.sql          # SQL scripts (schema + 15 queries)
└── README.md
```

---

### Author
**Gautam Yadav** | Aspiring Data Analyst | Passionate about turning raw data into actionable insights
