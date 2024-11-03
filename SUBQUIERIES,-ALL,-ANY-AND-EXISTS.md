CREATE TABLE properties ( 
    id INT, 
    owner_name VARCHAR(50), 
    location VARCHAR(50) 
);

CREATE TABLE purchases ( 
    purchase_id INT, 
    property_id INT, 
    total_amount DECIMAL(10, 2) 
);

INSERT INTO properties (id, owner_name, location) VALUES 
(1, 'Alice', 'New York'), 
(2, 'Bob', 'Los Angeles'), 
(3, 'Charlie', 'London');

INSERT INTO purchases (purchase_id, property_id, total_amount) VALUES 
(1, 1, 1200.00), 
(2, 1, 3000.00), 
(3, 2, 450.50), 
(4, 3, 750.75);

**OUTPUT**

![image](https://github.com/user-attachments/assets/1dc30282-9261-4476-ac63-498d70b74636)

![image](https://github.com/user-attachments/assets/433b90b2-ee3c-43b9-8521-09da487f011f)

# ALL
SELECT owner_name 
FROM properties 
WHERE id = ALL (SELECT property_id FROM purchases WHERE total_amount > 100);
**OUTPUT**

![image](https://github.com/user-attachments/assets/f97f572e-9c7e-42f9-8a0d-a609b800f14c)

# ANY
SELECT owner_name 
FROM properties 
WHERE id = ANY (SELECT property_id FROM purchases WHERE total_amount > 1000);
**OUTPUT**

![image](https://github.com/user-attachments/assets/0d06ed4c-b587-4b4f-bb43-24217e5767f5)

# EXISTS
SELECT owner_name 
FROM properties 
WHERE EXISTS (SELECT 1 FROM purchases WHERE properties.id = purchases.property_id);
**OUTPUT**

![image](https://github.com/user-attachments/assets/274614e4-0bab-46fa-86a1-20556cb865ec)

# EXPLANATION
1. ALL: Requires a match with all values returned by the subquery. 
2. ANY: Requires a match with at least one value returned by the subquery. 
3. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.