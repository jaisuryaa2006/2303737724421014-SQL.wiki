CREATE TABLE Projects (
    project_id INT PRIMARY KEY,
    project_name VARCHAR(50) NOT NULL,
    start_date DATE,
    end_date DATE
);

CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    job_title VARCHAR(20) DEFAULT 'unassigned',
    project_id INT,
    FOREIGN KEY (project_id) REFERENCES Projects(project_id)
);

INSERT INTO Projects (project_id, project_name, start_date, end_date) VALUES
(1, 'Website Redesign', '2024-01-01', '2024-06-30'),
(2, 'Budget Analysis Tool', '2024-02-15', '2024-08-15'),
(3, 'Mobile App Development', '2024-03-01', '2024-09-30');

INSERT INTO Employees (emp_id, emp_name, job_title, project_id) VALUES
(1, 'Thamem', 'Project Manager', 2),
(2, 'Aisha', 'UX Designer', 1),
(3, 'Ravi', 'Data Analyst', 3);

SELECT * FROM Projects;

SELECT * FROM Employees;

![image](https://github.com/user-attachments/assets/c6160158-1d2e-48f9-857f-c370782f7f85)

# EXPLANATION
A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.
