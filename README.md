🗂️ SQL Database Operations — Customer & Employee
📘 Project Overview

This SQL project demonstrates complete database operations on two related tables:
Customer and Employee.
It covers all major SQL command categories — DDL, DML, DCL, TCL — and showcases Joins and Set Operations using realistic sample data.

🧩 Database Schema
🧍 Employee Table
Column	Type	Description
emp_id	INT (PK)	Unique ID for each employee
emp_name	VARCHAR	Employee full name
department	VARCHAR	Department name (Sales, HR, IT, etc.)
city	VARCHAR	Work location
salary	DECIMAL	Employee salary
🧾 Customer Table
Column	Type	Description
customer_id	INT (PK)	Unique ID for each customer
cust_name	VARCHAR	Customer/Company name
city	VARCHAR	City of the customer
phone	VARCHAR	Contact number
sales_rep_id	INT (FK)	Employee ID of assigned sales rep
email	VARCHAR	Customer email (added later using ALTER)
⚙️ SQL Operations Demonstrated
🧱 1. DDL (Data Definition Language)

Commands that define and modify database structure.

Command	Description	Example
CREATE	Create new tables	CREATE TABLE Customer (...)
ALTER	Modify table (add/modify columns)	ALTER TABLE Customer ADD email VARCHAR(100);
TRUNCATE	Remove all data but keep structure	TRUNCATE TABLE Customer;
DROP	Delete entire table structure	DROP TABLE Employee;
🧮 2. DML (Data Manipulation Language)

Commands used to manage table data.

Command	Description	Example
INSERT	Add new records	INSERT INTO Employee VALUES (...);
SELECT	Retrieve data	SELECT * FROM Customer;
UPDATE	Modify existing records	UPDATE Employee SET salary = salary * 1.1;
DELETE	Remove specific records	DELETE FROM Customer WHERE customer_id = 5;
🔐 3. DCL (Data Control Language)

Commands that control access to the database.

Command	Description	Example
GRANT	Give user privileges	GRANT SELECT, INSERT ON Customer TO app_user;
REVOKE	Remove user privileges	REVOKE DELETE ON Customer FROM app_user;
💾 4. TCL (Transaction Control Language)

Commands that manage transactions and data integrity.

Command	Description	Example
COMMIT	Save changes permanently	COMMIT;
ROLLBACK	Undo uncommitted changes	ROLLBACK;
SAVEPOINT	Create a checkpoint	SAVEPOINT before_update;
🔗 JOIN OPERATIONS

Join operations combine data from both tables using matching columns (sales_rep_id ↔ emp_id).

Join Type	Description	Example Output
INNER JOIN	Shows only matching records in both tables	Customers that have assigned employees
LEFT JOIN	Shows all customers + matching employees	Includes customers without reps
RIGHT JOIN	Shows all employees + matching customers	Includes employees not assigned to customers
FULL OUTER JOIN	Shows all customers and employees (matched or not)	Combines LEFT + RIGHT results
CROSS JOIN	Cartesian product (all combinations)	For demonstration only

Example:

SELECT c.cust_name, e.emp_name
FROM Customer c
INNER JOIN Employee e
ON c.sales_rep_id = e.emp_id;

🧮 SET OPERATIONS
Operation	Description	Result
UNION	Combines results from both queries (removes duplicates)	Unique names from both tables
UNION ALL	Combines results (keeps duplicates)	All names from both tables
INTERSECT	Shows common records between both queries	Names present in both
MINUS / EXCEPT	Shows records in first query not in second	Names in Customer not in Employee

Example:

SELECT cust_name AS name FROM Customer
UNION
SELECT emp_name AS name FROM Employee;

🧠 Transaction Example
BEGIN;
INSERT INTO Customer VALUES (6, 'Zeta Industries', 'Hyderabad', '040-6666666', 104, 'contact@zeta.com');
SAVEPOINT before_wrong;
UPDATE Employee SET salary = salary * 10 WHERE emp_id = 999;  -- Wrong ID
ROLLBACK TO before_wrong;
COMMIT;

📊 Summary of What You’ll Learn
Category	Concept
DDL	Table design, altering schema
DML	Data handling and filtering
DCL	Database security and privileges
TCL	Transactions and checkpoints
JOINS	Combining multiple tables
SET OPS	Merging and comparing result sets
🧩 How to Run the SQL File

Open your SQL client (MySQL Workbench, Oracle SQL Developer, pgAdmin, etc.)

Create a new database (optional):

CREATE DATABASE company_db;
USE company_db;


Copy all queries from Database_Operations.sql into your SQL editor.

Execute section by section:

DDL

DML

DCL

TCL

JOINS

SET OPERATIONS

🧑‍💻 Notes

This project works on most relational databases (MySQL 8+, PostgreSQL, Oracle, SQL Server).

For Oracle, use MINUS; for PostgreSQL/MySQL, use EXCEPT instead.

For MySQL (which doesn’t support FULL OUTER JOIN), use:

SELECT ... FROM Customer c LEFT JOIN Employee e ON ...
UNION
SELECT ... FROM Customer c RIGHT JOIN Employee e ON ...

🏁 Project Deliverables
File	Description
Database_Operations.sql	Full SQL script with all commands
README.md	Documentation explaining each SQL concept
🧑‍🏫 Educational Purpose

This project is ideal for:

Understanding complete SQL command categories

Practicing joins, transactions, and privileges

Building a college DBMS lab submission or portfolio project
