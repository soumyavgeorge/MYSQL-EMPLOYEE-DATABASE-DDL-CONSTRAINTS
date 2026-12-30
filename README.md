# MySQL EMPLOYEE DATABASE: DDL Commands & Constraints

An Employee Database built in MySQL to practise Data Definition Language (DDL) commands and table constraints.

## Basics

- **SQL (Structured Query Language)** is the standard language used to create, manage and query data in relational databases.
- **MySQL** is a popular open-source Relational Database Management System (RDBMS) that uses SQL.
- **DDL (Data Definition Language)** commands define or change the structure of databases and tables: `CREATE`, `ALTER`, `RENAME`, `TRUNCATE`, `DROP`.
- **Constraints** are rules applied to columns so that only valid and consistent data is stored.

## Files

| File | Description |
|---|---|
| `employee_constraints.sql` | Complete SQL script for the assignment |
| `README.md` | Project documentation |

## Database Schema

| Table | Columns |
|---|---|
| `departments` | department_id, department_name |
| `location` | location_id, location |
| `employees` | employee_id, employee_name, gender, age, hire_date, designation, department_id, location_id, salary |

**Relationships:** one department can have many employees, and one location can have many employees.

---

## Part 1: DDL Commands

### 1. CREATE: database and tables

```sql
CREATE DATABASE employee;
USE employee;
CREATE TABLE departments(department_id INT, department_name VARCHAR(100));
CREATE TABLE location(location_id INT, location VARCHAR(30));
CREATE TABLE employees(
    employee_id INT,
    employee_name VARCHAR(50),
    gender CHAR(1),CHECK(gender IN('M','F')),
    age INT,
    hire_date DATE,
    designation VARCHAR(100),
    department_id INT,
    location_id INT,
    salary DECIMAL(10,2)
);
```

`CREATE DATABASE` creates the database, `USE` selects it, and `CREATE TABLE` defines each table with its columns and data types.

### 2. ALTER: change the table structure

```sql
ALTER TABLE employees ADD COLUMN email VARCHAR(100);
ALTER TABLE employees MODIFY COLUMN designation VARCHAR(255);
ALTER TABLE employees DROP COLUMN age;
ALTER TABLE employees RENAME COLUMN hire_date TO date_of_joining;
```

- `ADD COLUMN` adds the new `email` column.
- `MODIFY COLUMN` increases the size of `designation` from 100 to 255 characters.
- `DROP COLUMN` removes the `age` column.
- `RENAME COLUMN` renames `hire_date` to `date_of_joining`.

### 3. RENAME: rename tables

```sql
RENAME TABLE departments TO departments_info;
RENAME TABLE location TO locations;
```

Changes the table names without affecting the data.

### 4. TRUNCATE: empty a table

```sql
TRUNCATE TABLE employees;
```

Removes all rows but keeps the table structure.

### 5. DROP: delete table and database

```sql
DROP TABLE employees;
DROP DATABASE employee;
```

`DROP` permanently deletes the object, including its structure and data.

---

## Part 2: Constraints

The database is dropped (if it exists) and recreated with constraints.

```sql
DROP DATABASE IF EXISTS employee;
CREATE DATABASE employee;
USE employee;

CREATE TABLE departments(
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE location(
    location_id INT AUTO_INCREMENT PRIMARY KEY,
    location VARCHAR(30) NOT NULL UNIQUE
);

CREATE TABLE employees(
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    gender CHAR(1),CHECK(gender IN('M','F')),
    age INT CHECK(age >= 18),
    hire_date DATE DEFAULT (CURRENT_DATE),
    designation VARCHAR(100),
    department_id INT,
    location_id INT,
    salary DECIMAL(10,2),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (location_id) REFERENCES location(location_id)
);
```

`IF EXISTS` prevents an error when the database is not present.

### Constraints used

| Constraint / feature | Applied on | Purpose |
|---|---|---|
| `PRIMARY KEY` | department_id, location_id, employee_id | Uniquely identifies each row; no duplicates or NULLs |
| `NOT NULL` | department_name, location, employee_name | A value must be provided |
| `UNIQUE` | department_name, location | Prevents duplicate values |
| `AUTO_INCREMENT` | location_id | Generates sequential IDs automatically |
| `CHAR(1) CHECK (gender IN ('M','F'))` | gender | A data type that limits values to M or F |
| `CHECK` | age | Requires age to be 18 or above |
| `DEFAULT` | hire_date | Uses the current date if none is given |
| `FOREIGN KEY` | department_id, location_id | Links employees to departments and location; rejects IDs that do not exist there |

---

## How to Run

1. Open MySQL Workbench (MySQL 8.0.16 or later, so that `CHECK` is enforced).
2. Open `employee_constraints.sql`.
3. Execute the script from top to bottom.

## What I Learned

- Creating and modifying database structures with DDL commands
- The difference between `TRUNCATE` and `DROP`
- Protecting data quality with constraints
- Connecting tables with foreign keys

## Author

**Soumya V George**
