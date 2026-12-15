# 🍽️ Swiggy Restaurant Analysis using SQL

An end-to-end SQL analysis of Swiggy restaurant listings across India. The project covers data cleaning, exploratory analysis, and business insights on restaurant distribution, cuisine popularity, ratings, and pricing.

---

## 📌 Project Overview

India's online food delivery market is highly competitive. Understanding where restaurants are concentrated, which cuisines people prefer, and which cities offer the best value helps both customers and businesses make better decisions.

This project uses **MySQL** to clean a Swiggy restaurant dataset and answer key business questions through SQL queries.

## 🎯 Objectives

- Clean and standardise raw restaurant data (handle unrated entries, fix data types)
- Explore restaurant distribution across cities
- Identify the most popular cuisines and the biggest restaurant chains
- Find the top-rated cities and cuisines
- Identify cities offering the best value for money (high rating, low cost)


## 📂 Dataset

- **Source:** kaggle.com/datasets/ashishjangra27/swiggy-restaurants-dataset
- **Table:** `swiggy`
- **Key columns:** `name`, `city`, `cuisine`, `rating`, `cost`

## 🧹 Data Cleaning Steps

1. **Record check:** counted total rows to understand dataset size
2. **Null check:** verified missing values in `name`, `rating`, and `city`
3. **Removed unrated restaurants:** deleted rows where `rating` was `'NEW'` or `'--'`
4. **Standardised ratings:** converted rating values to numeric format for calculations

```sql
DELETE FROM swiggy
WHERE rating = 'NEW' OR rating = '--';

UPDATE swiggy
SET rating = CAST(rating AS DECIMAL(2,1))
WHERE rating NOT IN ('NEW', '--');
```

## ❓ Business Questions Answered

| # | Question |
|---|----------|
| Q1 | How many restaurants are listed per city? |
| Q2 | What are the most popular cuisines across India? |
| Q3 | Which restaurant chains have the most branches? |
| Q4 | Which are the top 5 cities with the highest average rating? |
| Q5 | Which cuisines have the highest average rating? |
| Q6 | Which city offers the best value for money? |

## 🔍 SQL Concepts Used

- Aggregate functions: `COUNT()`, `AVG()`, `ROUND()`, `SUM()`
- `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`
- Conditional logic with `CASE WHEN`
- Data type conversion with `CAST()`
- String cleaning with `REPLACE()`
- Data cleaning using `DELETE` and `UPDATE`

## 💡 Key Insights

- 🏙️ **[Noida]** has the highest number of listed restaurants, followed by **[Kothrud]** and **[Vashi]**
- 🍛 **[North Indian, Chinese]** is the most common cuisine across India
- 🏪 **[Domino's Pizza]** has the most branches, with **[429]** outlets
- ⭐ **[South Kolkata, Kolkata]** has the highest average rating (**[4.29]**) among cities with 50+ restaurants
- 💰 **[South Kolkata, Kolkata]** offers the best value for money with an average rating of **[4.23]**

```
