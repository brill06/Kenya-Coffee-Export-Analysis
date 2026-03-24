# Kenya Coffee Export Analysis

A SQL-based business intelligence project analysing five years of Kenya's coffee export data (2020–2024) across exporters, destination markets, grades, and growing regions.

---

## Overview

Kenya is one of Africa's premier coffee producers, known for its high-quality AA-grade Arabica beans. This project uses PostgreSQL to answer real commercial and operational questions facing exporters, procurement teams, and market analysts.

---

## What's Inside

| Section | Business Question |
|---------|-------------------|
| Yearly Overview | Is Kenya's coffee export business growing? |
| Market Ranking | Which destination markets generate the most revenue? |
| Grade Analysis | Which grades command the highest price premiums? |
| Exporter Scorecard | Which exporters are most efficient and growing fastest? |
| Seasonal Patterns | When should logistics teams plan for peak capacity? |
| Regional Quality | Which growing regions produce the best quality beans? |
| Price Trend | Is the market price trending up or down? |

---

## Key Findings

- Export value grew from ~$1.1M (2020) to ~$2.4M (2024) — a **118% increase**
- **USA and Germany** account for ~40% of total export revenue
- **AA grade** commands a 25–30% price premium over AB grade
- **Nyeri region** consistently scores the highest bean quality (avg 90+/100)
- Peak export months are **August to November** (main crop harvest)

---

## SQL Techniques Used

`CTEs` `Window Functions` `LAG()` `RANK()` `NTILE()` `Moving Average` `CASE WHEN` `STRING_AGG()` `GENERATED ALWAYS AS`

---

## How to Run
```sql
-- PostgreSQL 12 or later
\i Kenya_Coffee_Export_Analysis.sql
```

Compatible with DBeaver, pgAdmin, TablePlus, and [db-fiddle.com](https://www.db-fiddle.com/).

---

## Data Sources

| Source | Link |
|--------|------|
| International Coffee Organization (ICO) | [ico.org/trade_statistics.asp](https://www.ico.org/trade_statistics.asp) |
| Nairobi Coffee Exchange (NCE) | [nce.co.ke](https://www.nce.co.ke) |
| Kenya Coffee Traders Association | [kcta.co.ke](https://www.kcta.co.ke) |
| KALRO — Kenya Agricultural Research | [kalro.org](https://www.kalro.org) |
| World Bank — Kenya Data | [data.worldbank.org/country/KE](https://data.worldbank.org/country/KE) |

> Dataset is synthetically generated using real price ranges, grade structures, and seasonal patterns from the above sources.

---

**Brillian Cherono** · Data Analyst · Nairobi, Kenya  
[brillian714@gmail.com](mailto:brillian714@gmail.com) · [LinkedIn](https://www.linkedin.com/in/brillian-cherono)
