CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    marks INT
);

INSERT INTO Students (student_id, student_name, department, age, marks) VALUES
(1, 'Arjun', 'Computer Science', 20, 88),
(2, 'Meera', 'Information Technology', 21, 92),
(3, 'Rahul', 'Electrical Engineering', 19, 76),
(4, 'Priya', 'Mechanical Engineering', 22, 89),
(5, 'Kiran', 'Civil Engineering', 20, 95);

SELECT * FROM Students;

![image](https://github.com/user-attachments/assets/eafdd8c7-db5e-4c44-9082-97baddcfbdd8)

## AGGREGATE FUNCTION
# COUNT
SELECT COUNT(*) AS student_count FROM Students;
![image](https://github.com/user-attachments/assets/967ebdf0-474d-4c8a-b336-dee234f97b3f)

# SUM
SELECT SUM(marks) AS total_marks FROM Students;
![image](https://github.com/user-attachments/assets/86951d60-d356-4894-bc43-07433a72bba9)

# AVG
SELECT AVG(marks) AS average_marks FROM Students;
![image](https://github.com/user-attachments/assets/d3f2acad-9b7e-42ab-b5aa-e1c8e186231e)

# MAX AND MIN
SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM Students;                                                                  
![image](https://github.com/user-attachments/assets/a986546a-684e-4e6b-9ea6-a19adca3325e)

## STRING FUNCTIONS

# UPPER
SELECT UPPER(student_name) AS name_upper FROM Students;                                                                                                        
![image](https://github.com/user-attachments/assets/5242be69-ad03-4bb2-99dd-3995184837d7)

# CONCAT
SELECT student_name || ' - ' || department AS name_department FROM Students;
![image](https://github.com/user-attachments/assets/25881c3c-cc0a-480f-94ef-578fa9f9c1ec)

## EXPLANATION
1. COUNT(): Returns the total number of rows that match a condition.
2. SUM(): Calculates the total sum of a numeric column.
3. AVG(): Computes the average value of a numeric column.
4. MAX(): Finds the highest value in a column.
5. MIN(): Finds the lowest value in a column.
6. UPPER(): Converts a string to uppercase.
7. CONCAT(): Joins two or more strings into a single string (use || for SQLite).




