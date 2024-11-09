### 1. INNER JOIN
* match on both sides

### 2. LEFT JOIN
* A LEFT JOIN returns all records from the left table (employees), and the matched records from the right table (departments). If there is no match, NULL values are returned for columns from the right table.

### 3. RIGHT JOIN
* A RIGHT JOIN is the opposite of a LEFT JOIN. It returns all records from the right table (departments), and the matched records from the left table (employees). If there’s no match, NULL values will be returned from the left table.

### 4. FULL OUTER JOIN
* In MySQL, there's no direct support for FULL OUTER JOIN, but you can achieve it using UNION between a LEFT JOIN and a RIGHT JOIN.

### 5. CROSS JOIN
* A CROSS JOIN returns the Cartesian product of the two tables, meaning it will return all possible combinations of rows.

### 6. SELF JOIN
* A SELF JOIN is used to join a table with itself. This is useful for hierarchical or tree structures, such as employee-manager relationships.

### 7. Join with Aggregation
> `SELECT departments.department_name, COUNT(employees.id) AS num_employees
FROM departments
LEFT JOIN employees ON departments.department_id = employees.department_id
GROUP BY departments.department_name;`

### 8.
