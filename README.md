# Retail-Sales-Analysis-SQL-Project-
End-to-end retail sales analysis using MySQL. Includes database setup, data cleaning, exploratory data analysis (EDA), and 10 business queries leveraging CTEs, window functions (RANK), aggregations, and CASE statements to uncover sales trends, top customers, and peak order shifts.
# Retail Sales Analysis (SQL Project)

## Project Overview
This project performs an end-to-end analysis of a retail sales dataset using MySQL to uncover actionable business insights around sales performance, customer demographics, and purchasing behavior.

## Objectives
1. **Database Setup:** Create and populate the `retail_sales_db` database and `DF` table with retail transaction records.
2. **Data Cleaning:** Identify and inspect missing/null values across key transaction columns (`transactions_id`, `sale_date`, `sale_time`, `customer_id`, `gender`, `age`, `category`, `quantity`, `price_per_unit`, `cogs`, `total_sale`).
3. **Exploratory Data Analysis (EDA):** Explore total sales volume, total and unique customer counts, and distinct product categories.
4. **Business Analysis:** Answer 10 key business questions to drive data-backed decisions.

## Tech Stack & SQL Concepts Used
* **Tool:** MySQL / MySQL Workbench
* **Key Skills:** DDL (`CREATE DATABASE`, `CREATE TABLE`), Data Cleaning (`IS NULL`), Aggregations (`COUNT`, `SUM`, `AVG`), `GROUP BY` & `ORDER BY`, Date/Time Functions (`EXTRACT`), **Window Functions** (`RANK() OVER (PARTITION BY ...)`), Subqueries, **CTEs** (`WITH`), and Conditional Logic (`CASE WHEN`).

## Business Questions Answered
* **Q1:** Retrieve all sales made on a specific date (`2022-11-05`).
* **Q2:** Filter high-quantity transactions (`> 4`) in the *Clothing* category during November 2022.
* **Q3:** Calculate total sales revenue for each product category.
* **Q4:** Find the average age of customers purchasing from the *Beauty* category.
* **Q5:** Identify high-value transactions where `total_sale` exceeds 1,000.
* **Q6:** Count total transactions broken down by gender and category.
* **Q7:** Calculate average monthly sales and rank the best-selling month for each year using `RANK()`.
* **Q8:** Identify the top 5 customers based on highest total sales.
* **Q9:** Count the number of unique customers per product category.
* **Q10:** Categorize orders into **Morning** (`< 12:00`), **Afternoon** (`12:00–17:00`), and **Evening** (`> 17:00`) shifts using a CTE and `CASE` statement to analyze peak order times.

## How to Use
1. Download the SQL script and CSV dataset from this repository.
2. Run the `CREATE DATABASE` and `CREATE TABLE` statements in MySQL Workbench.
3. Import the CSV dataset into the `DF` table.
4. Execute the EDA and business analysis queries to reproduce the results.
