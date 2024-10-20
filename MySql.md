Let's get started with fundamental MySql Queries.
Basic CRUD Operations.

## Create a Database and Table
* Query to create a database
> `create database abc_storage;`
* Query to use a database
> `USE abc_storage;`
* Query to create a table x_brand
> `CREATE TABLE x_brand(
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    cost_price int,
    sales_price int,
    expiry_date DATE
   );`


