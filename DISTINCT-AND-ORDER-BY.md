CREATE TABLE CompanyDepartments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);

INSERT INTO CompanyDepartments (dept_id, dept_name) VALUES
(1, 'Research and Development'),
(2, 'Sales'),
(3, 'Human Resources'),
(4, 'Finance and Accounting'),
(5, 'Customer Support'),
(6, 'Information Technology');

SELECT * FROM CompanyDepartments;

![image](https://github.com/user-attachments/assets/45a1e567-1489-4fde-9a47-fa0530b18d1d)

# DISTINCT

SELECT DISTINCT dept_name FROM CompanyDepartments;

![image](https://github.com/user-attachments/assets/7790400a-47c0-4a2a-936c-acd77e1b97bf)

## ORDER BY

SELECT * FROM CompanyDepartments ORDER BY dept_name ASC;

![image](https://github.com/user-attachments/assets/a423c6d6-8aa5-4302-9e09-19576c783b59)

### EXPLANATION
DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.