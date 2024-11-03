CREATE TABLE properties (
    id INT, 
    owner_name VARCHAR(50), 
    location VARCHAR(50), 
    status VARCHAR(10)
);
INSERT INTO properties (id, owner_name, location, status) VALUES 
(1, 'Arjun', 'New York', 'active'), 
(2, 'Rahul', 'Los Angeles', 'inactive'), 
(3, 'priya', 'Chicago', 'active');
SELECT * FROM properties;

![image](https://github.com/user-attachments/assets/339d25d6-7165-427a-8a5d-c237ae5ab1f2)

# VIEW

CREATE VIEW active_properties_view AS 
SELECT id, owner_name, location 
FROM properties 
WHERE status = 'active';                                                                                                                                                                             SELECT * FROM active_properties_view;

![image](https://github.com/user-attachments/assets/ab7cb545-51b6-4557-abf1-2ca178787d45)


# EXPLANATION

A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.