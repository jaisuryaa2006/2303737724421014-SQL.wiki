CREATE TABLE AttendanceRecords (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10)
);

INSERT INTO AttendanceRecords (student_id, student_name, status) VALUES
(1, 'Arjun', 'Present'),
(2, 'Meera', 'Absent'),
(3, 'Rahul', 'Present'),
(4, 'Priya', 'Present'),
(5, 'Kiran', 'Absent');

SELECT * FROM AttendanceRecords;

![image](https://github.com/user-attachments/assets/5229bf6a-4ce1-41ef-bf67-4fd776fcbb7f)

# EXPLANATION
1.DATE is used for date values (year, month, day). 2.The function used is CURRENT_DATE.