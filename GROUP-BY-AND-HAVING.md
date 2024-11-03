CREATE TABLE ProductSales (
    sale_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

INSERT INTO ProductSales (sale_id, product_name, sale_amount, sale_date) VALUES 
(1, 'Desktop', 1200.00, '2024-10-01'), 
(2, 'Smartwatch', 250.00, '2024-10-03'), 
(3, 'Headphones', 150.00, '2024-10-05'), 
(4, 'Monitor', 300.00, '2024-10-07'), 
(5, 'Keyboard', 50.00, '2024-10-09');

SELECT * FROM ProductSales;

![image](https://github.com/user-attachments/assets/4f76b10e-14b2-4ac6-b1b6-18dc0c565775)

# GROUP BY
SELECT product_name, COUNT(*) AS total_sales FROM ProductSales GROUP BY product_name;

![image](https://github.com/user-attachments/assets/54e9d19c-b2b3-492b-8e9f-f163ef1dbeaa)


# HAVING
SELECT product_name, SUM(sale_amount) AS total_amount FROM ProductSales GROUP BY product_name HAVING SUM(sale_amount) > 1000;

![image](https://github.com/user-attachments/assets/fa8a1104-4fdf-45da-8cc2-98fae4a11c1d)


# EXPLANATION

GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.