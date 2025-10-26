# sql-data-set-
CREATE DATABASE salesdb;
USE salesdb;

CREATE TABLE orders (
    Order_Id INT,
    Order_Date DATE,
    Ship_Mode VARCHAR(50),
    Segment VARCHAR(50),
    Country VARCHAR(50),
    City VARCHAR(100),
    State VARCHAR(100),
    Postal_Code INT,
    Region VARCHAR(50),
    Category VARCHAR(50),
    Sub_Category VARCHAR(50),
    Product_Id VARCHAR(50),
    Cost_Price DECIMAL(10,2),
    List_Price DECIMAL(10,2),
    Quantity INT,
    Discount_Percent DECIMAL(5,2)
);

LOAD DATA LOCAL INFILE 'orders.csv'
INTO TABLE orders
FIELDS TERMINATED BY ',' 
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;                                      


1. View all records
SELECT * FROM orders LIMIT 10;


 2. Find all orders from California
SELECT * FROM orders WHERE State = 'California';


 3. Sort orders by order date (newest first)
SELECT * FROM orders ORDER BY Order_Date DESC;-- 4. Find total sales revenue
SELECT SUM(List_Price * Quantity * (1 - Discount_Percent/100)) AS Total_Revenue FROM orders;


 5. Calculate average discount
SELECT AVG(Discount_Percent) AS Avg_Discount FROM orders;


 6. Total orders by region
SELECT Region, COUNT(*) AS Total_Orders FROM orders GROUP BY Region;
CREATE TABLE products AS
SELECT DISTINCT Product_Id, Category, Sub_Category FROM orders;


# Join product details with orders
SELECT o.Order_Id, o.City, p.Sub_Category
FROM orders o
INNER JOIN products p
ON o.Product_Id = p.Product_Id;

 
 7. Show orders with list price above the average list price
SELECT * FROM orders
WHERE List_Price > (SELECT AVG(List_Price) FROM orders);

 
 8. Create a revenue summary view
CREATE VIEW revenue_summary AS
SELECT Region, Category,
       SUM(List_Price * Quantity * (1 - Discount_Percent/100)) AS Revenue
FROM orders
GROUP BY Region, Category;

 
 9. Add index for faster region queries
CREATE INDEX idx_region ON orders(Region);

 
 # Top 5 States by Revenue
SELECT State,
SUM(List_Price * Quantity * (1 - Discount_Percent/100)) AS Revenue
FROM orders
GROUP BY State
ORDER BY Revenue DESC
LIMIT 5;
