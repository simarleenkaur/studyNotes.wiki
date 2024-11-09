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











