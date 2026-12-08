# E-commerce Sales Data Analysis using PostgreSQL

## Project Overview
This project focuses on analysing E-commerce sales data using PostgreSQL and SQL queries. The goal is to identify sales trends, customer behaviour, product performance, and revenue insights.

## Tools Used
- PostgreSQL
- pgAdmin 4
- SQL
- GitHub

## Database Structure
This project contains four tables:

1. **Customers** – Customer details such as name, email, city, and state.
2. **Products** – Product names, categories, prices, and stock quantities.
3. **Orders** – Order dates, order status, and payment methods.
4. **Order_Items** – Product quantities, unit prices, and discount percentages.

## SQL Concepts Used
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- INNER JOIN
- Aggregate Functions (SUM, COUNT, AVG, MAX, MIN)
- ROUND
- Subqueries

## Business Questions
The project answers the following business questions:

1. How many customers are registered?
2. What are the top 10 selling products?
3. Which city generates the highest sales?
4. What is the total revenue?
5. Which month has the highest sales?
6. Who are the top 10 customers by spending?
7. Which product category generates the highest revenue?
8. What is the average order value?
9. How many orders are cancelled?
10. Which payment method is most popular?

## Revenue Calculation
Revenue is calculated using:

`Quantity × Unit Price × (1 - Discount Percentage / 100)`

Cancelled and returned orders are excluded from sales and revenue analysis.

## Project Objective
To develop practical SQL skills, understand relational databases, perform data analysis, and generate meaningful business insights.

## Author
Chethan Babu V P
Aspiring Data Analyst
