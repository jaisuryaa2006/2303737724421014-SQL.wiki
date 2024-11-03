CREATE TABLE Teams (
    TeamID INT PRIMARY KEY,
    TeamName VARCHAR(50)
);

CREATE TABLE Staff (
    StaffID INT PRIMARY KEY,
    Name VARCHAR(50),
    TeamID INT,
    FOREIGN KEY (TeamID) REFERENCES Teams(TeamID)
);

INSERT INTO Teams (TeamID, TeamName) VALUES 
(1, 'Human Resources'), 
(2, 'Software Development'), 
(3, 'Sales');

INSERT INTO Staff (StaffID, Name, TeamID) VALUES 
(1, 'Alice', 1), 
(2, 'Bob', 2), 
(3, 'Charlie', NULL), 
(4, 'David', 1), 
(5, 'Eve', 3);

SELECT * FROM Staff;

SELECT * FROM Teams;

![image](https://github.com/user-attachments/assets/fad1a5a6-091d-49bd-b0b9-55a5f676f9cb)


# INNER JOIN
SELECT Staff.Name AS Employee, Teams.TeamName AS Team
FROM Staff
INNER JOIN Teams ON Staff.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/b8060902-273e-45b4-95ee-7aaeffe3e018)


# LEFT JOIN
SELECT Staff.Name AS Employee, Teams.TeamName AS Team
FROM Staff
LEFT JOIN Teams ON Staff.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/7fcb3684-587a-440b-9e44-a54990116796)

# RIGHT JOIN
SELECT Teams.TeamName AS Team, Staff.Name AS Employee
FROM Teams
RIGHT JOIN Staff ON Staff.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/9b2d0344-ffa2-413e-91a4-1222dc9da834)


# EXPLANATION

1. INNER JOIN: Returns rows with matching values in both tables.
2. LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.
3. RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.
4. FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.