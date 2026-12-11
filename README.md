ShopSphere – E-Commerce Sales Analysis (SQL)
A SQL project that builds an e-commerce database and analyzes customer orders, product sales, revenue, and customer spending. The project uses relational tables, joins, aggregate functions, Common Table Expressions (CTEs), window functions, and a SQL view to answer common business questions.
Project Overview
ShopSphere is a sample online-store database designed to explore sales performance and customer purchasing behaviour.
The SQL script:
Creates the `SHOPSPHERE_DB` database.
Creates tables for customers, products, orders, and order items.
Inserts sample records into each table.
Calculates completed-order revenue and order counts.
Compares revenue across product categories.
Ranks customers by total spending.
Calculates monthly revenue.
Identifies customers spending above the average customer spend.
Creates a customer summary view with customer segments.
Database Schema
The database contains four related tables:
Table	Purpose	Primary key
`CUSTOMERS`	Stores customer names, cities, and sign-up dates	`CUSTOMER_ID`
`PRODUCTS`	Stores product names, categories, and prices	`PRODUCT_ID`
`ORDERS`	Stores customer orders, dates, and order statuses	`ORDER_ID`
`ORDER_ITEMS`	Stores the products and quantities included in each order	`ORDER_ITEM_ID`
Table relationships
One customer can place multiple orders.
One order can contain multiple order items.
One product can appear in multiple order items.
`ORDERS.CUSTOMER_ID` references `CUSTOMERS.CUSTOMER_ID`.
`ORDER_ITEMS.ORDER_ID` references `ORDERS.ORDER_ID`.
`ORDER_ITEMS.PRODUCT_ID` references `PRODUCTS.PRODUCT_ID`.
```text
CUSTOMERS
   |
   | CUSTOMER_ID
   | one-to-many
   v
 ORDERS
   |
   | ORDER_ID
   | one-to-many
   v
ORDER_ITEMS
   ^
   | PRODUCT_ID
   | many-to-one
PRODUCTS
```
SQL Concepts Used
DDL (Data Definition Language): `CREATE DATABASE`, `CREATE TABLE`, `CREATE VIEW`
DML (Data Manipulation Language): `INSERT INTO`
Joins: `INNER JOIN` and `LEFT JOIN`
Aggregate functions: `COUNT`, `SUM`, and `AVG`
Grouping and sorting: `GROUP BY`, `ORDER BY`
Common Table Expressions: `WITH`
Window functions: `DENSE_RANK() OVER()`
Date functions: `YEAR()` and `MONTH()`
Conditional logic: `CASE`
Null handling: `COALESCE`
Subqueries: Used to compare customer spending with average spending
Business Questions & Analysis
1. Overall sales performance
Calculates the number of distinct completed orders and total revenue from completed orders.
Revenue is calculated as:
```sql
QUANTITY * PRICE
```
2. Revenue by product category
Groups completed-order revenue by product category and sorts categories from highest to lowest revenue.
3. Customer spending ranking
Calculates each customer's total spending on completed orders and ranks customers using `DENSE_RANK()`.
4. Monthly revenue
Groups completed-order revenue by year and month to show the monthly sales trend.
5. Customers spending above average
Calculates each customer's total completed-order spend and returns customers whose spending is greater than the average spend across customers represented in the CTE.
6. Customer summary and segmentation
Creates a view named `customer_summary` containing:
Customer ID, name, and city
Number of completed orders
Total spend
Customer segment
The view applies these spending rules:
Customer segment	Condition
VIP	Total spend greater than 5,000
Regular	Total spend from 1,000 to 5,000, inclusive
New / Inactive	Total spend below 1,000
Customers without completed-order spending are included through `LEFT JOIN` and receive a total spend of zero.
Revenue Calculation
For each order item, revenue is calculated by multiplying the product price by the quantity purchased. The analysis filters to orders with status `Completed` for its sales metrics, so cancelled orders are excluded from those calculations.
How to Run the Project
Requirements
Use a MySQL version that supports Common Table Expressions and window functions (MySQL 8.0 or later is recommended).
Steps
Open MySQL Workbench or another MySQL client.
Create a new SQL query window.
Copy the project SQL script into the query editor.
Execute the script to create the database, tables, and sample data, then run the analysis queries.
Run the view query to inspect the customer summary:
```sql
SELECT *
FROM customer_summary;
```
Project Structure
```text
ShopSphere-SQL-Project/
├── README.md
└── shopsphere.sql   # Save the SQL script in this file
```
Notes
The script uses MySQL-specific date functions such as `YEAR()` and `MONTH()`.
The sample dataset contains 10 customers, 8 products, 12 orders, and 12 order-item records.
The overall sales KPI query appears twice in the supplied SQL script.
The `customer_summary` view counts completed orders and sums their item revenue.
The SQL script defines the database and sample data; it does not include a separate dashboard or visual report.
Author
Vedika Diwan
---
If you find this project useful, feel free to ⭐ the repository.
