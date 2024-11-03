CREATE TABLE scholars (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    gpa DECIMAL(3, 2)
);

INSERT INTO scholars (id, name, gpa) VALUES
(1, 'Arjun', 3.85),
(2, 'Meera', 3.65),
(3, 'Rahul', 3.95),
(4, 'Priya', 3.55),
(5, 'Kiran', 3.75),
(6, 'Sita', 3.45),
(7, 'Ravi', 3.80),
(8, 'Anjali', 3.90);

SELECT * FROM scholars;

**OUTPUT**

![image](https://github.com/user-attachments/assets/3c497610-7f84-4153-80a8-ebaa9acd2abb)

# EXPLANATION
1. CREATE TABLE: Creates a table named students with columns id, name, and gpa.
2. INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.
3. SELECT * FROM students: Retrieves and displays all records from the students table.
