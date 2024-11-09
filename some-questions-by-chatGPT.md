### 1. Find the second highest salary
* This is a common interview question where you need to retrieve the second highest salary from a table.
* Scenario: Given an employees table with columns id, name, and salary, find the second highest salary.

`SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);`

* Explanation:
** We first get the highest salary with a subquery.
** Then we select the maximum salary that is less than the highest, which gives the second highest salary.
