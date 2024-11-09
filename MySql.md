Let's get started with fundamental MySql Queries.
Basic CRUD Operations.

## Create a Database and Table
* Query to create a database
> `create database abc_storage;`
* Query to use a database
> `USE abc_storage;`
* Query to create a table x_brand
> `CREATE TABLE x_brand( id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), cost_price int, sales_price int, expiry_date DATE);`

## Insert Data into a Table
* Query to insert values into a single row
> `Insert into x_brand ( name, cost_price, sales_price, expiry_date) values ('product1','800','900','2025-10-21');`
* Query to insert multiple rows:
> `Insert into x_brand ( name, cost_price, sales_price, expiry_date) values ('product1','800','900','2025-10-21'),('product1','300','400','2024-12-21');`

## Retrieve Data
* Query to select all columns from the table:
> `select * from table;`
* Query to select specific columns from the table:
> `select col1, col2 from table;`
* Query with a WHERE clause
> `select * from table where col1 = 'value1';`

## Update Data
* Query to update columns
> `UPDATE table set col1 = 'val1', col2='val2' where col1 = 'val3';`

## Delete Data
* Query to delete all employees in a specific department
> `Delete from employees where department = "HR";

## Sorting and Limiting Results
* Use order by at the end with "ORDER BY' followed by column name.
* LIMIT gives the top 2 responses after the sort.

## AGGREGATION FUNCTIONS
# SUM()
> `select SUM(quantity) AS total_quantity FROM Sales;`

# AVG()
* use the same way, calculates the average.

# COUNT()
* counts the of rows or non-null values in a column.

# MAX()
* finds the maximum value in a column.

# MIN()
* finds the minimum value in a column.

# GROUP_CONCAT()
* concatenates the values from multiple rows into a single string
> `SELECT GROUP_CONCAT(price ORDER BY price ASC) AS price_list FROM Sales;`

# VARIANCE()
* calculates the variance of values in a column
> `SELECT VARIANCE(price) AS price_variance FROM Sales;`

# STDDEV()
* calculate the standard deviation of values in a column
> `select STDDEV(price) from Sales;`

# BIT_AND(), BIT_OR() and BIT_XOR()
* performs a bitwise AND/OR and XOR on all values in a column.

# JSON_ARRAYAGG()

* Purpose: Aggregates values from multiple rows into a JSON array. Each value becomes an element of the JSON array. Syntax:
> `JSON_ARRAYAGG(column_name [ORDER BY clause])`
* Example: Suppose we have a Products table:
![image](https://github.com/user-attachments/assets/12220765-8897-4df4-9a76-5da5933e987b)
* Code:
> `SELECT category, JSON_ARRAYAGG(product_id) AS product_ids FROM Products GROUP BY category;`
* Result:
![image](https://github.com/user-attachments/assets/33f5bef0-cf59-4ef6-822f-23bfb306cfbc)
* Use Cases:
1. Aggregating multiple values under a category into a single JSON array for easier API consumption.
2. Reducing data retrieval complexity by representing related data as an array in one row.

# JSON_OBJECTAGG()
* Purpose: Aggregates rows into a JSON object, where each key-value pair is formed from two columns—one representing the key, the other the value.
* Syntax:
> `JSON_OBJECTAGG(key_column, value_column)`
* Example: Using the same Products table, let’s say we want a JSON object mapping each product_id to its category.
> `SELECT JSON_OBJETAGG(product_id, category) AS product_categories
FROM Products;`
* Result: 
![image](https://github.com/user-attachments/assets/7df7d0c4-e238-4f24-ae8a-05c17387aeab)
* Use Cases:
1. Creating JSON key-value mappings, such as an ID to name or code lookup.
2. Building JSON responses directly within MySQL for APIs, saving transformation steps in the application code.
3. Aggregating and associating values for structured data interchange.










