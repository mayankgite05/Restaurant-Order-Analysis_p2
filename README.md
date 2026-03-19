# Restaurant Order Analysis SQL Project

## Project Overview

**Project Title**: Taste of the World Cafe – Order Analysis
**Level**: Beginner–Intermediate  
**Database**: `restaurant_db`

This project demonstrates SQL skills applied to restaurant order data. The analysis focuses on exploring menu performance, customer ordering behavior, and high-value transactions. The dataset includes details of menu items and customer orders, allowing insights into which dishes are most popular, which categories drive revenue, and what top-spending customers prefer.
The project is designed to showcase SQL techniques for data extraction, aggregation, and generating actionable insights that can help optimize menu offerings and improve business decisions.

## Objectives

1. **Explore the menu_items table**: Understand the new menu offerings introduced at the start of the year.
2. **Explore the order_details table**: Analyze the order data collected, including date ranges, order volumes, and item counts.
3. **Combining table for deeper insights**: Use joins to connect menu items with order details and uncover customer preferences.
4. **Business Analysis**: Use SQL to answer key questions about menu performance, customer spending, and ordering patterns.

## Project Structure

### 1. Orders Table Exploration

- **Date Range**: Identify the earliest and latest orders.
- **Order Volume**: Count total orders and items ordered.
- **Order Size**: Find which orders had the most items and how many exceeded 12 items.
```sql
SELECT MIN(order_date), MAX(order_date) FROM order_details;
SELECT COUNT(DISTINCT order_id) FROM order_details;
SELECT order_id, COUNT(item_id) AS num_items
FROM order_details
GROUP BY order_id
ORDER BY num_items DESC;
```

### 2. Menu Table Exploration

- **Join Tables**: Combine menu_tables and order_details for the analysis.
- **Item Popularity**: Identify least and most ordered items, along with their categories.
- **Customer SpSpend**: Find top 5 orders by spend and analyze their category breakdown.

```sql
SELECT item_name, COUNT(order_details_id) AS num_purchases
FROM order_details od 
LEFT JOIN menu_items mi ON od.item_id = mi.menu_item_id
GROUP BY item_name
ORDER BY num_purchases DESC;
```

### 3. Business Analysis & Findings

The following SQL queries were developed to answer specific business questions:

1. **View the order_details table**:
```sql
SELECT *FROM order_details;
```

2. **What is the date range of the table?**:
```sql
SELECT MIN(order_date), MAX(order_date) FROM order_details;
```

3. **How many orders were made within this date range?**:
```sql
SELECT COUNT(DISTINCT order_id) FROM order_details;
```

4. **How many items were ordered within this date range?**:
```sql
SELECT COUNT(*) FROM order_details;
```

5. **Which order has the most number of items?**:
```sql
SELECT order_id, COUNT(item_id) AS num_items
FROM order_details
GROUP BY order_id
ORDER BY num_items DESC;
```

6. **How many orders had more than 12 items?**:
```sql
SELECT COUNT(*) FROM
(SELECT order_id, COUNT(item_id) AS num_items
FROM order_details
GROUP BY order_id
HAVING num_items > 12) AS num_orders;
```

1. **View the menu items table.**:
```sql
SELECT *FROM menu_items;
```

2. **Find the number of items on the menu.**:
```sql
SELECT COUNT(*) FROM menu_items;
```

3. **What are the least and most expensive items on the menu?**:
```sql
SELECT* FROM menu_items
ORDER BY price;

SELECT* FROM menu_items
ORDER BY price DESC;
```

4. **How many Italian dishes are on the menu?**:
```sql
SELECT COUNT(*) FROM menu_items
WHERE category = 'Italian';
```

5. **What are the least and the most expensive Italian dishes on the menu?**:
```sql
SELECT* FROM menu_items
WHERE category = 'Italian'
ORDER BY price;

SELECT* FROM menu_items
WHERE category = 'Italian'
ORDER BY price DESC;
```

6. **How many dishes are in each category?**:
```sql
SSELECT category, COUNT(menu_item_id) AS num_dishes
FROM menu_items
GROUP BY category;
```
7. **What is the average dish price within each category?**:
```sql
SELECT category, AVG(price) AS avg_price
FROM menu_items
GROUP BY category;
```
1. **VCombine menu_items and order_details tables into a single table.**:
```sql
SELECT *FROM order_details od LEFT JOIN menu_items mi
ON od.item_id = mi.menu_item_id;
```

2. **FWhat were the least and the most ordered items? What categories were they in?**:
```sql
SELECT item_name, COUNT(order_details_id) AS num_purchases
FROM order_details od LEFT JOIN menu_items mi
ON od.item_id = mi.menu_item_id
GROUP BY item_name
ORDER BY num_purchases;
```

3. **What were the top 5 orders that spent the most money?**:
```sql
SELECT order_id, SUM(price) AS total_spend
FROM order_details od LEFT JOIN menu_items mi
ON od.item_id = mi.menu_item_id
GROUP BY order_id
ORDER BY total_spend DESC
LIMIT 5;
```

4. **View the details of the highest spend order. What insights can you gather from the results?**:
```sql
SELECT category, COUNT(item_id) AS num_items
FROM order_details od LEFT JOIN menu_items mi
ON od.item_id = mi.menu_item_id
WHERE order_id = 440
GROUP BY category;
```

5. **View the details of the top 5 highest spend orders. What insights can you gather from the results?**:
```sql
SELECT order_id, category, COUNT(item_id) AS num_items
FROM order_details od LEFT JOIN menu_items mi
ON od.item_id = mi.menu_item_id
WHERE order_id IN(440, 2075, 1957, 330, 2675)
GROUP BY order_id, category;
```

**##Problem**

Restaurants often struggle to identify which menu items resonate with customers and which fail to gain traction. Raw order data alone doesn’t provide clear insights into customer preferences or spending behavior.
The goal of this project is to use SQL queries to answer business-critical questions such as:
- Which menu items are most and least popular?
- What categories drive the highest spending?
- Who are the top customers, and what do they order?

## Findings

- Menu Performance: Italian dishes dominate high-spending orders, while some items show low purchase counts.
- Customer Behavior: Top 5 highest spend orders reveal strong preferences for Italian cuisine.
- Order Trends: Several orders exceed 12 items, highlighting group dining or bulk purchases.
- Revenue Drivers: High-value orders are concentrated in specific categories, suggesting targeted promotions could boost sales further.

## Conclusion

SQL-driven analysis transforms raw restaurant order data into actionable insights. Businesses can leverage these findings to:
- Optimize menu offerings by focusing on popular categories.
- Adjust pricing or promotions for underperforming items.
- Target marketing toward high-spending customers and their preferred cuisines.
- Improve operations by anticipating demand for specific categories.
This project demonstrates how SQL can uncover customer preferences and guide smarter restaurant decisions, paving the way for advanced dashboards and predictive analytics.

## Author - Mayank Gite
- **LinkedIn**: www.linkedin.com/in/mayank-gite-45373a144


This SQL project showcases my ability to turn raw data into actionable decisions and insights by analyzing data through SQL queries in PostgreSQL. 
If you're looking for a data -driven professional who can bridge the gap between numbers and insights/decisions, let's connect to know more details about my experience!

