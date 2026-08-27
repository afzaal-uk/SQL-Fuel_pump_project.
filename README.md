# 03-SQL-analysis-KeyStore

## Retail Sales Analysis using SQL

A SQL-based analysis of real-world retail EPOS sales data from the KeyStore system.

The purpose of this project is to use SQL to answer practical business questions around **sales, revenue, profit, margins, products, categories and sales performance**.

The repository contains 28 SQL queries, progressing from basic aggregations to more advanced analytical queries using subqueries and window functions.

---

## Project Overview

The analysis focuses on questions that could be relevant to a retail business, such as:

* How much profit is being generated?
* What are the monthly sales trends?
* Which products generate the most revenue?
* Which products generate the most profit?
* Which products are being sold at a loss?
* Which products are slow-moving?
* Which categories perform best?
* Which products have high margins?
* Which months perform above average?
* How is sales performance changing month to month?
* Which products consistently perform well?

---

## SQL Analysis

The 28 queries cover the following areas:

### Profit & Margins

* Extracting total profit using selling price and cost
* Calculating profit margin percentages
* Identifying highly profitable products
* Identifying low-profit and loss-making products
* Comparing revenue and profit by category

### Sales Performance

* Total sales by month
* Monthly sales trends
* Average sale value by department
* Busiest days of the week
* Months performing above average
* Month-on-month sales growth
* Running total sales

### Product Analysis

* Top products by revenue
* Top products by profit
* Top products within a specific category
* Highest-margin products
* Slow-moving products
* Products with high unit sales but low profit
* Top products per category
* Consistently performing products

### Category & Promotion Analysis

* Profit by category
* Number of products within each category
* Promotions by category
* Revenue versus profit by category
* Low-cost but profitable products

---

## SQL Techniques Used

The project demonstrates practical SQL techniques including:

* `SELECT`
* `WHERE`
* `GROUP BY`
* `HAVING`
* `ORDER BY`
* `DISTINCT`
* Aggregate functions

  * `SUM()`
  * `AVG()`
  * `COUNT()`
  * `MIN()`
  * `MAX()`
* `CASE`
* Subqueries
* Date extraction using `EXTRACT()`
* Calculated columns
* Filtering and ranking
* Window functions
* `LAG()`
* Running totals using `SUM() OVER()`

For example, the project uses `LAG()` to compare monthly sales with the previous month and calculate month-on-month growth.

It also uses window functions to calculate cumulative sales over time.

---

## Example Queries

### Profit by Year

The project calculates profit using selling price, cost and quantity:

```sql
SELECT
    EXTRACT(YEAR FROM S_DATE) AS sales_year,
    SUM((SELL - COST) * QTY) AS total_profit
FROM SALES_HISTORY
GROUP BY EXTRACT(YEAR FROM S_DATE)
ORDER BY sales_year;
```

### Month-on-Month Growth

Using `LAG()` to compare each month with the previous month:

```sql
LAG(total_sales) OVER (
    ORDER BY sales_month
) AS previous_month_sales
```

This allows the analysis to calculate percentage growth between periods.

### Running Total

The project also uses a window function to calculate cumulative sales:

```sql
SUM(total_sales) OVER (
    ORDER BY sales_month
) AS running_total
```

---

## Dataset

The analysis is based on retail sales data extracted from a **KeyStore EPOS database**.

The main table used throughout the project is:

```text
SALES_HISTORY
```

Key fields used in the analysis include sales date, selling price, cost, quantity and product/category information.

---

## Repository Structure

```text
03-SQL-analysis-Keystore/
│
├── 01_Extract Profit using sell-cost.sql
├── 02_Profit_margin_%.sql
├── 03_total_sales_per_month.sql
├── 04_total_sales_trend_per_month.sql
├── 05_top 20 best-selling products by revenue.sql
├── 06_products_sold_at_a_loss..sql
├── 07_top_20_products_by_profit.sql
├── 08_slow_moving_products.sql
├── 09_big units but small profit.sql
├── 10_profit_by_category.sql
├── ...
├── 27_running_total_sales.sql
├── 28_consistent_top_products.sql
│
└── README.md
```

---

## What This Project Demonstrates

This project demonstrates the ability to use SQL to move from **raw transactional data to business-focused analysis**.

The queries cover both fundamental SQL and more advanced analytical techniques, with increasing focus on:

**Aggregation → Business Metrics → Time Analysis → Product Analysis → Advanced SQL**

---

## Project Focus

**Role:** Data Analyst
**Domain:** Retail / EPOS Analytics
**Primary Skill:** SQL
**Database:** KeyStore EPOS / `SALES_HISTORY`

This repository is intentionally focused on **SQL analysis only**. Other technologies used in the wider KeyStore project are kept in separate repositories.
