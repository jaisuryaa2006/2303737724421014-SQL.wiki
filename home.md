# CONSTRAINTS
Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    ename VARCHAR(30) NOT NULL,
    job_desc VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    pan VARCHAR(10) UNIQUE
);

INSERT INTO employees (emp_id, ename, job_desc, salary, pan) VALUES
(1, 'Ravi', 'Team Lead', 130000, 'XYZAB1234C'),
(2, 'Priya', 'Tester', 110000, 'LMNOP5678D'),
(3, 'Vikram', 'Analyst', 115000, 'QRSTU9876E');

SELECT * FROM employees;

![image](https://github.com/user-attachments/assets/81a1afe1-3a97-4422-b67e-93529b5fb116)

 ## ERRORS 
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    ename VARCHAR(30) NOT NULL,
    job_desc VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    pan VARCHAR(10) UNIQUE
);

INSERT INTO employees (emp_id, ename, job_desc, salary, pan) VALUES
(1, 'Ravi', 'Team Lead', 130000, 'XYZAB1234C'),
(2, 'Priya', 'Tester', 110000, 'LMNOP5678D'),
(3, 'Vikram', 'Analyst', 115000, 'QRSTU9876E');

SELECT * FROM employees;

![image](https://github.com/user-attachments/assets/64538e3a-b1b0-438f-b9c8-45b2c568ab6a)

 ### EXPLANATION
1. PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
1. NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
1. DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
1. UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.
