# CREATE TABLE
CREATE TABLE Employee (
    id INT PRIMARY KEY, 
    full_name VARCHAR(50), 
    job_description VARCHAR(100), 
    annual_salary DECIMAL(10, 2)
);                                                                                                                                                                                                        INSERT INTO Employee (id, full_name, job_description, annual_salary) VALUES 
(1, 'Vishnu', 'Software Engineer', 75000.00), 
(2, 'Vishak', 'Data Analyst', 95000.00), 
(3, 'jai', 'HR Manager', 50000.00), 
(4, 'jana', 'Marketing Specialist', 70000.00), 
(5, 'Sundhar', 'Product Manager', 67000.00);                                                                                                                                       SELECT * FROM Employee;

![image](https://github.com/user-attachments/assets/425ed7e8-eb4a-451d-af27-2cd250dbabde)

# WHERE
SELECT * FROM Employee WHERE annual_salary > 60000;

![image](https://github.com/user-attachments/assets/00c6f9e7-1fe0-4b63-a26a-658188fa885b)

# AND
SELECT * FROM Employee WHERE job_description = 'Software Engineer' AND annual_salary > 65000;

![image](https://github.com/user-attachments/assets/2fd326bf-880d-43de-8e91-1eb1af03878f)

# OR
SELECT * FROM Employee WHERE job_description = 'Data Analyst' OR job_description = 'HR Manager';

![image](https://github.com/user-attachments/assets/b0a2f203-de36-47e7-abe6-6a8977694c50)

# IN
SELECT * FROM Employee WHERE full_name IN ('jai', 'jana', 'Vishak');

![image](https://github.com/user-attachments/assets/e6b37564-fa5e-4e42-9a2a-b9cfdd30c400)

# NOT IN
SELECT * FROM Employee WHERE job_description NOT IN ('Product Manager', 'HR Manager');

![image](https://github.com/user-attachments/assets/5460da50-12cc-4ad6-b27d-c67e64b9984b)

# LIKE
SELECT * FROM Employee WHERE full_name LIKE 'V%';

![image](https://github.com/user-attachments/assets/b0143583-fd9e-4fb4-a764-80d86a9af2e8)

# UPDATE
UPDATE Employee SET annual_salary = 95000.00 WHERE full_name = 'jai';

**OUTPUT**

![image](https://github.com/user-attachments/assets/692d5b64-3fb8-4bd0-b012-687bd7384c92)

# EXPLANATION
1. WHERE Clause: Retrieves employees with a salary greater than 60,000.
2. AND Clause: Retrieves employees who are Software Engineers and earn more than 65,000.
3. OR Clause: Retrieves employees who are either Data Analysts or HR Managers.
4. IN Clause: Retrieves employees whose names are Dev, Mukesh, or Dharshan.
5. NOT IN Clause: Retrieves employees whose job description is not Product Manager or HR Manager.
6. LIKE Clause: Retrieves employees whose names start with the letter 'D'.
7. ** UPDATE Clause:** Updates the salary of the employee 'Dev' to 75,000