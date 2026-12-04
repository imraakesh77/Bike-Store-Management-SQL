# 🚲 Bike Store Management – SQL Data Analysis Project

![SQL](https://img.shields.io/badge/SQL-MySQL-blue)
![Database](https://img.shields.io/badge/Database-MySQL-orange)
![Project](https://img.shields.io/badge/Project-Data%20Analysis-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

The **Bike Store Management SQL Project** focuses on analyzing a bike retail business using MySQL. The project involves designing and working with a relational database containing information about customers, products, brands, categories, stores, staff, orders, order items, and inventory.

The primary goal is to extract meaningful business insights from sales and inventory data using SQL queries, helping understand business performance, customer behavior, product sales, and operational efficiency.

## 🎯 Business Problem

A bike retail business generates large amounts of data across multiple stores, customers, products, employees, and transactions.

Without proper data analysis, it becomes difficult to:

- Monitor overall sales and revenue performance.
- Identify top-performing products and brands.
- Understand customer purchasing behavior.
- Evaluate store and staff performance.
- Monitor inventory levels and stock availability.
- Identify sales trends and business opportunities.

This project uses SQL to transform raw business data into meaningful insights that support better decision-making.

## 🎯 Project Objectives

- Design and understand a relational database structure.
- Analyze overall sales and revenue performance.
- Identify top-selling products, brands, and categories.
- Evaluate customer purchasing patterns.
- Compare store-wise and staff-wise performance.
- Analyze inventory and stock availability.
- Apply basic, intermediate, and advanced SQL concepts.
- Generate actionable business insights through SQL queries.

## 🗄️ Database Schema

The database consists of **9 relational tables** with primary key and foreign key relationships.

| Table Name | Description |
|---|---|
| customers | Stores customer information. |
| stores | Contains store details. |
| categories | Stores product category information. |
| brands | Contains brand information. |
| staffs | Stores employee and staff details. |
| products | Contains product information and pricing. |
| orders | Stores customer order details. |
| order_items | Contains individual products associated with orders. |
| stocks | Maintains product stock information across stores. |

### Database Relationships

- Customers → Orders
- Stores → Orders
- Stores → Stocks
- Categories → Products
- Brands → Products
- Products → Order Items
- Orders → Order Items
- Staffs → Orders
- Staffs → Staffs (Self-referencing relationship)

The database uses foreign keys to maintain referential integrity and composite primary keys in the `order_items` and `stocks` tables.

## 📊 Dataset Overview

The project contains **9,071 records** distributed across 9 tables.

| Table | Records |
|---|---:|
| Brands | 9 |
| Categories | 7 |
| Stores | 3 |
| Customers | 1,445 |
| Staffs | 10 |
| Products | 321 |
| Orders | 1,615 |
| Order Items | 4,722 |
| Stocks | 939 |
| **Total** | **9,071** |

## 💻 SQL Concepts Implemented

The project covers multiple SQL concepts, from basic to advanced levels.

### 1. Basic SQL
- SELECT
- DISTINCT
- WHERE
- ORDER BY
- LIMIT
- LIKE
- BETWEEN
- IN
- IS NULL

### 2. Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

### 3. Joins
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Multiple Table Joins
- Self JOIN

### 4. Grouping and Conditional Logic
- GROUP BY
- HAVING
- CASE Statements
- IFNULL()
- COALESCE()
- NULLIF()

### 5. Subqueries
- Single Row Subqueries
- Multiple Row Subqueries
- Correlated Subqueries
- Nested Subqueries

### 6. Common Table Expressions (CTEs)
- WITH Clause
- Multiple CTEs
- Recursive CTEs

### 7. Window Functions
- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LAG()
- LEAD()
- PARTITION BY

### 8. Date Functions
- YEAR()
- MONTH()
- DAY()
- DATE_FORMAT()
- DATEDIFF()

## 📈 Key Business Insights

The following are some of the major findings from the sales analysis.

### Overall Sales Performance

| Metric | Result |
|---|---:|
| Total Revenue | $6,662,615.24 |
| Completed Orders | 1,445 |
| Units Sold | 6,318 |
| Average Order Value | $4,610.81 |

**Revenue Calculation:**

Revenue = Quantity × List Price × (1 − Discount)

Completed orders were identified using `order_status = 4`.

### Year-wise Revenue Analysis

| Year | Revenue |
|---|---:|
| 2016 | $2,372,849.20 |
| 2017 | $3,346,972.65 |
| 2018 | $942,793.40 |

The analysis helps identify year-wise revenue patterns and compare business performance over time.

### Other Areas of Analysis

- Product-wise sales performance.
- Brand and category revenue contribution.
- Customer purchasing behavior.
- Store-wise sales comparison.
- Staff performance analysis.
- Inventory and stock availability.
- Ranking products based on sales.
- Identifying high-value customers.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| MySQL | Database management and SQL queries |
| MySQL Workbench | Database creation, query execution, and ER diagram |
| GitHub | Project version control and portfolio hosting |

## 📂 Project Structure

```text
Bike-Store-Management-SQL/
│
├── SQL_Scripts/
│   ├── 01_Create_Database.sql
│   ├── 02_Create_Tables.sql
│   ├── 03_Insert_Data.sql
│   ├── 04_SQL_Queries.sql
│   └── 05_Advanced_Queries.sql
│
├── ER_Diagram/
│   └── BikeStores_ER_Diagram.png
│
├── Screenshots/
│   ├── Database_Overview.png
│   ├── Query_Results.png
│   └── Insights.png
│
└── README.md
```

*Note: The folder and file names above represent the recommended organization. Update them to match the actual uploaded files.*

## 💡 Business Recommendations

Based on the analysis, the business can:

- Focus on high-performing products and brands.
- Improve inventory planning based on product demand.
- Identify valuable customers and encourage repeat purchases.
- Evaluate store performance to identify improvement opportunities.
- Monitor yearly revenue trends for better business planning.

## 🏁 Conclusion

This project provided practical experience in relational database management and SQL-based business analysis.

By working with 9 interconnected tables and more than 9,000 records, I gained hands-on experience in writing complex SQL queries, joining multiple tables, applying aggregate functions, using subqueries, CTEs, and window functions.

The project demonstrates how SQL can be used to convert business data into meaningful insights and support data-driven decision-making.

## 👨‍💻 Author

**Rakesh Allam**

Aspiring Data Analyst | SQL | Python | Data Analysis

📍 Hyderabad, Telangana, India

🔗 **LinkedIn:** Add your LinkedIn profile URL here.

🐙 **GitHub:** https://github.com/imraakesh77

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
