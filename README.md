# SQL---Assignment-2
Clauses and Joins
# SQL Employee Management & Data Analysis Project

## 📌 Project Overview

This project focuses on practicing **SQL queries and data analysis techniques** using an Employee Management database. The project covers data retrieval, filtering, sorting, aggregation, grouping, conditional filtering, and table joins using MySQL.

The objective is to understand how SQL can be used to extract meaningful information from employee, department, and location data.

---

## 🗂️ Database Structure

The project uses three main tables:

* **Employees** – Contains employee details such as name, gender, age, designation, salary, hire date, department, and location.
* **Departments** – Contains department IDs and department names.
* **Location** – Contains location IDs and location names.

### 🔗 Table Relationships

```text
Departments
     |
     | department_id
     |
Employees
     |
     | location_id
     |
Location
```

---

## 🛠️ Tools & Technologies

* **MySQL**
* **MySQL Workbench**
* **SQL**
* **GitHub**

---

## 📚 SQL Concepts Covered

### 1. Distinct Values

Retrieved unique salary values from the Employees table using `DISTINCT`.

```sql
SELECT DISTINCT salary
FROM employees;
```

---

### 2. Alias (AS)

Renamed columns using aliases for better readability.

```sql
SELECT 
    age AS Employee_Age,
    salary AS Employee_Salary
FROM employees;
```

---

### 3. WHERE Clause & Operators

#### Employees with salary greater than ₹50,000 and hired before 2016

```sql
SELECT *
FROM employees
WHERE salary > 50000
  AND hire_date < '2016-01-01';
```

#### Find employees with missing designation

```sql
SELECT *
FROM employees
WHERE designation IS NULL;
```

#### Update missing designation

```sql
UPDATE employees
SET designation = 'Data Scientist'
WHERE designation IS NULL;
```

---

# 📊 Sorting and Grouping Data

## 1. ORDER BY

Sorted employees by department ID in ascending order and salary in descending order.

```sql
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
```

---

## 2. LIMIT

Displayed the first 5 employees hired in 2018.

```sql
SELECT *
FROM employees
WHERE YEAR(hire_date) = 2018
ORDER BY hire_date ASC
LIMIT 5;
```

---

## 3. Aggregate Functions

### Total Salary in Finance Department

```sql
SELECT SUM(e.salary) AS total_finance_salary
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_name = 'Finance';
```

### Minimum Employee Age

```sql
SELECT MIN(age) AS minimum_age
FROM employees;
```

---

## 4. GROUP BY

### Maximum Salary for Each Location

```sql
SELECT 
    location_id,
    MAX(salary) AS maximum_salary
FROM employees
GROUP BY location_id;
```

### Average Salary for Analyst Designations

```sql
SELECT 
    designation,
    AVG(salary) AS average_salary
FROM employees
WHERE designation LIKE '%Analyst%'
GROUP BY designation;
```

---

## 5. HAVING

### Departments with Less Than 3 Employees

```sql
SELECT 
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) < 3;
```

### Locations with Female Employees Whose Average Age is Below 30

```sql
SELECT 
    location_id,
    AVG(age) AS average_age
FROM employees
WHERE gender = 'F'
GROUP BY location_id
HAVING AVG(age) < 30;
```

---

# 🔗 SQL Joins

## 1. INNER JOIN

Listed employee names, designations, and department names for employees assigned to a department.

```sql
SELECT 
    e.employee_name,
    e.designation,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

---

## 2. LEFT JOIN

Displayed all departments along with the total number of employees, including departments with no employees.

```sql
SELECT 
    d.department_name,
    COUNT(e.employee_id) AS total_employees
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

> `COUNT(e.employee_id)` ensures that departments with no employees are displayed with a count of **0**.

---

## 3. RIGHT JOIN

Displayed all locations along with the employees assigned to each location.

```sql
SELECT 
    l.location_name,
    e.employee_name
FROM employees e
RIGHT JOIN location l
    ON e.location_id = l.location_id;
```

> If a location has no employees, the employee name is displayed as **NULL**.

---

# 🎯 Project Objectives

* Understand basic and advanced SQL queries.
* Practice filtering data using `WHERE`.
* Sort data using `ORDER BY`.
* Limit query results using `LIMIT`.
* Perform calculations using aggregate functions.
* Group data using `GROUP BY`.
* Filter grouped results using `HAVING`.
* Understand and implement `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`.
* Analyze employee salary, age, designation, department, and location data.

---

# 💡 Key SQL Concepts

| SQL Concept  | Purpose                               |
| ------------ | ------------------------------------- |
| `DISTINCT`   | Retrieve unique values                |
| `AS`         | Create column aliases                 |
| `WHERE`      | Filter rows                           |
| `ORDER BY`   | Sort records                          |
| `LIMIT`      | Restrict number of rows               |
| `SUM()`      | Calculate total                       |
| `MIN()`      | Find minimum value                    |
| `MAX()`      | Find maximum value                    |
| `AVG()`      | Calculate average                     |
| `COUNT()`    | Count records                         |
| `GROUP BY`   | Group records                         |
| `HAVING`     | Filter grouped data                   |
| `INNER JOIN` | Match records between tables          |
| `LEFT JOIN`  | Keep all records from the left table  |
| `RIGHT JOIN` | Keep all records from the right table |

---

# 📁 Project Files

```text
SQL-Employee-Analysis/
│
├── README.md
├── Employee_Database.sql
├── SQL_Queries.sql
└── Screenshots/
```

---

# 📈 Learning Outcomes

Through this project, I strengthened my understanding of **MySQL and SQL data analysis**, especially filtering, aggregation, grouping, and joins. This project helped me practice writing SQL queries to solve real-world employee data analysis problems.

---

# 👨‍💻 Author

**Kesavaraj M**

Aspiring Data Analyst | SQL | Power BI | Excel

---

## ⭐ Conclusion

This SQL project demonstrates practical knowledge of querying and analyzing relational data using MySQL. It provides hands-on experience with commonly used SQL concepts that are essential for a **Data Analyst** role.
