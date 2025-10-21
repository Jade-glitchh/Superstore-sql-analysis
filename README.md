Superstore SQL Analysis

This project analyzes Superstore sales data using SQL (SQLite) within a Jupyter Notebook environment. It explores sales performance across regions, categories, and customers.

Objectives

- Explore and clean raw data.
- Analyze sales trends by region and category.
- Identify top customers and most profitable regions.
- Build a clean, reproducible workflow in DB Browser

Tools Used

- SQLite (DB Browser)
- SQL
- Excel/CSV (for data source)
- Pandas
- python + Jupyter Notebook(VS Code)

Key SQL Concepts

- Aggregations (`SUM`, `AVG`, `COUNT`)
- Joins and Subqueries
- Window Functions (`RANK()`, `PARTITION BY`)
- CASE statements and conditional logic
- Data cleaning and transformation in SQL

Example Query
```sql
SELECT Region,
SUM(Sales) AS total_sales,
AVG(Sales) AS avg_order_value
FROM Superstore
GROUP BY Region
ORDER BY total_sales DESC;