### 1. Find the second highest salary
* This is a common interview question where you need to retrieve the second highest salary from a table.
* Scenario: Given an employees table with columns id, name, and salary, find the second highest salary.

`SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);`

* Explanation:
1. We first get the highest salary with a subquery.
2. Then we select the maximum salary that is less than the highest, which gives the second highest salary.

### 2. Find all employees who earn more than their manager
* Given an employees table where each employee has a manager_id that references another employee in the same table, find employees whose salary is greater than their manager’s salary.

`SELECT e.name AS employee_name, e.salary AS employee_salary, m.name AS manager_name, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;`

* Explanation:
> We join the employees table with itself by comparing each employee with their respective manager.
> The query selects employees where their salary is greater than their manager's.

### 3. Retrieve departments with more than 10 employees
* Scenario: Given two tables: employees (with employee_id, department_id) and departments (with department_id, department_name), find departments that have more than 10 employees.

`SELECT d.department_name, COUNT(e.employee_id) AS num_employees
FROM employees e
JOIN departments d ON e.department_id = d.department_id
GROUP BY d.department_name
HAVING COUNT(e.employee_id) > 10;`
* Explanation:
> We use JOIN to combine data from both tables.
> Grouping by department_name, we count the number of employees in each department, then filter using HAVING to only show departments with more than 10 employees.

### 4. Find duplicate entries in a table
* Scenario: Suppose we have a users table with id, email, and other user information. Find duplicate email addresses.

`SELECT email, COUNT(*) AS count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;`
* Explanation:
> We group by email and count the number of occurrences for each email address.
> The HAVING clause filters those emails that appear more than once.

### 5. Find the Nth highest salary
* Scenario: Given an employees table, find the Nth highest salary (e.g., 3rd highest).

`SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET N-1;`
* Explanation:
> We order the salaries in descending order and then use LIMIT and OFFSET to get the Nth highest salary.
> OFFSET N-1 skips the first N-1 rows, so we retrieve the Nth row.

### 6. Find employees who have never been assigned a project
* Scenario: There are two tables: employees (with employee_id, name) and projects (with employee_id, project_id). Find all employees who have never been assigned to a project.

`SELECT e.name
FROM employees e
LEFT JOIN projects p ON e.employee_id = p.employee_id
WHERE p.project_id IS NULL;`
* Explanation:
> We perform a LEFT JOIN between employees and projects tables.
> The WHERE p.project_id IS NULL filters employees who don't have any associated projects.

### 7. Find the employee(s) with the maximum salary in each department
* Scenario: Given an employees table with employee_id, name, salary, and department_id, find the employee with the highest salary in each department.

`SELECT e1.name, e1.salary, e1.department_id
FROM employees e1
WHERE e1.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e1.department_id
);`

* Explanation:
> For each employee, we check if their salary matches the maximum salary in their department.
> The subquery retrieves the maximum salary for each department.

### 8. Find all employees who joined in the last 6 months
* Scenario: Given an employees table with employee_id, name, and hire_date, find all employees who joined in the last 6 months.
sql

`SELECT name
FROM employees
WHERE hire_date > NOW() - INTERVAL 6 MONTH;`

* Explanation:
> The query filters employees whose hire_date is within the last 6 months from the current date (NOW()).
> The INTERVAL keyword makes it easy to subtract 6 months from the current date.

### 9. Find departments that have no employees
* Scenario: Given employees and departments tables, find departments that don’t have any employees assigned.

`SELECT d.department_name
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
WHERE e.employee_id IS NULL;`
* Explanation:
> A LEFT JOIN is used to find all departments, including those with no employees.
> The WHERE e.employee_id IS NULL filters out departments that have no employees.

### 10. Retrieve employees with the longest tenure
* Scenario: Given an employees table with employee_id, name, and hire_date, find employees with the longest tenure in the company.

`SELECT name, hire_date
FROM employees
ORDER BY hire_date ASC
LIMIT 1;`
* Explanation:
> We order employees by their hire_date in ascending order to find those with the earliest hire date.
> LIMIT 1 ensures that only the employee with the earliest hire date is returned.

### 11. Find managers who manage the most employees
* Scenario: Given an employees table with employee_id and manager_id, find the manager who has the most direct reports.

`SELECT manager_id, COUNT(employee_id) AS num_reports
FROM employees
WHERE manager_id IS NOT NULL
GROUP BY manager_id
ORDER BY num_reports DESC
LIMIT 1;`
* Explanation:
> We group by manager_id to count the number of employees under each manager.
> The ORDER BY num_reports DESC LIMIT 1 retrieves the manager with the most direct reports.

### 12. Find employees whose salaries are above the department average
* Scenario: Given an employees table with employee_id, name, salary, and department_id, find employees whose salary is higher than the average salary in their department.

`SELECT e.name, e.salary, e.department_id
FROM employees e
JOIN (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) avg_dept ON e.department_id = avg_dept.department_id
WHERE e.salary > avg_dept.avg_salary;`

* Explanation:
> We first calculate the average salary for each department using a subquery.
> Then, we join this result with the employees table to filter employees with a salary higher than the department average.

***
Practice tips:
* Understand the data: Before writing the SQL query, ensure you understand the table structure and the relationships between them.
* Use joins wisely: Ensure you're familiar with the different types of joins and when to use them.
* Optimize the query: Always try to write efficient queries. Think about how the query scales as the data grows.
* Prepare for follow-up questions: In interviews, there may be follow-ups asking about performance, indexing, or optimizations.




