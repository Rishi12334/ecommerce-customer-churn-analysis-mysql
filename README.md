# ecommerce-customer-churn-analysis-mysql
End-to-end SQL analysis of e-commerce customer churn in MySQL 8.0. Covers data cleaning (mean/mode imputation, outlier removal), transformation, 17 business queries using GROUP BY, HAVING, CASE, subqueries and JOINs, plus a returns table analysis.

# E-Commerce Customer Churn Analysis (MySQL)

A SQL project that cleans, transforms and analyzes an e-commerce customer dataset to understand **why customers churn** and which groups are most at risk. Built entirely in **MySQL 8.0** using **MySQL Workbench 8.0 CE**.

## Problem Statement

E-commerce businesses need to understand customer churn to keep customers satisfied and stay profitable. Using historical transaction data (tenure, payment mode, satisfaction score, purchase behavior and more), this project investigates the patterns behind customer attrition so that targeted retention strategies can be designed.

## Dataset

- **Database:** `ecomm`
- **Table:** `customer_churn` (5,630 customers, 20 columns)
- **Key columns:** `Churn`, `Tenure`, `PreferredLoginDevice`, `CityTier`, `WarehouseToHome`, `PreferredPaymentMode`, `Gender`, `HourSpendOnApp`, `NumberOfDeviceRegistered`, `PreferedOrderCat`, `SatisfactionScore`, `MaritalStatus`, `Complain`, `OrderAmountHikeFromlastYear`, `CouponUsed`, `OrderCount`, `DaySinceLastOrder`, `CashbackAmount`
- A second table, `customer_returns`, is created in the project and joined to the customer data.

## Repository Contents

| File | Description |
|---|---|
| `E-Commerce_Customer_churn.sql` | Full script: database setup, cleaning, transformation, analysis queries and returns table |
| `Churn_Analysis_Answers.docx` | Question-by-question answers with the approach used for each |
| `README.md` | Project overview |

## How to Run

1. Install MySQL 8.0 and MySQL Workbench.
2. Open `E-Commerce_Customer_churn.sql` in Workbench.
3. Run the whole script (lightning-bolt icon). It recreates the `ecomm` database and runs every step in order.

> The script sets `SQL_SAFE_UPDATES = 0` so that Workbench allows updates and deletes without a key column, and resets it to `1` at the end.

## Project Steps

### 1. Data Cleaning
- **Missing values (mean):** `WarehouseToHome`, `HourSpendOnApp`, `OrderAmountHikeFromlastYear`, `DaySinceLastOrder` filled with the rounded average (stored in variables to avoid MySQL error 1093).
- **Missing values (mode):** `Tenure`, `CouponUsed`, `OrderCount` filled with the most frequent value.
- **Outliers:** removed 2 rows where `WarehouseToHome > 100` (5,628 rows remain).
- **Inconsistencies:** standardized `Phone` / `Mobile` to `Mobile Phone`, `COD` to `Cash on Delivery`, `CC` to `Credit Card`.

### 2. Data Transformation
- Renamed `PreferedOrderCat` to `PreferredOrderCat` and `HourSpendOnApp` to `HoursSpentOnApp`.
- Created `ComplaintReceived` (Yes/No) and `ChurnStatus` (Churned/Active).
- Dropped the original `Churn` and `Complain` columns.

### 3. Data Exploration and Analysis
17 business questions answered with SQL, using `GROUP BY`, `HAVING`, `CASE`, subqueries, aggregate functions and sorting.

### 4. Customer Returns
Created a `customer_returns` table, inserted 8 records and used a `JOIN` to list churned customers who also complained.

## Key Findings

- **948** of 5,628 customers (about 16.8%) churned; **4,680** are active.
- **53.59%** of churned customers had raised a complaint.
- Churned customers have a very short average tenure of about **3.18 months**.
- Among churned customers who prefer *Laptop & Accessory*, **City Tier 3** has the most (150).
- **Debit Card** is the most preferred payment mode among active customers.
- **Male** customers used more coupons (5,629) than female customers (4,034).
- Customers in the **Far Distance** category (over 15 km) have the highest number of churned customers (498).
- The *Others* category has the highest average cashback (about 304), followed by *Grocery* and *Fashion*.
- No payment mode averages exactly 10 months of tenure; Credit Card, Debit Card and E wallet each average about 10 when rounded.

## SQL Concepts Used

`UPDATE` / `DELETE` / `ALTER TABLE`, user variables, `IF()`, `CASE`, `GROUP BY`, `HAVING`, `ORDER BY ... LIMIT`, `DISTINCT`, subqueries, aggregate functions (`AVG`, `SUM`, `COUNT`, `MAX`), `JOIN`, `CREATE TABLE`, `INSERT`.

## Tools

MySQL 8.0, MySQL Workbench 8.0 CE

