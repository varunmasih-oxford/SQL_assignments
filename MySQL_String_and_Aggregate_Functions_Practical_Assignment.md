# MySQL Practical Assignment: String and Aggregate Functions

**Project:** Sales and Customer Data Analysis\
**Difficulty:** Beginner to Intermediate\
**Scenario:** You are working as a Junior Data Analyst in a retail
company. The company wants you to clean customer information and analyze
sales records using MySQL built-in functions.

## 1. Functions to Practice

### A. String Functions

  Sr. No.   Function      Purpose
  --------- ------------- -------------------------------------
  1         `LENGTH()`    Returns string length in bytes
  2         `UPPER()`     Converts text to uppercase
  3         `LOWER()`     Converts text to lowercase
  4         `TRIM()`      Removes leading and trailing spaces
  5         `LTRIM()`     Removes leading spaces
  6         `RTRIM()`     Removes trailing spaces
  7         `LEFT()`      Extracts characters from the left
  8         `RIGHT()`     Extracts characters from the right
  9         `REPLACE()`   Replaces specific text

### B. Aggregate Functions

  Sr. No.   Function    Purpose
  --------- ----------- ---------------------
  1         `COUNT()`   Counts records
  2         `SUM()`     Calculates total
  3         `AVG()`     Calculates average
  4         `MIN()`     Finds minimum value
  5         `MAX()`     Finds maximum value

## 2. Business Scenario

You are working for a retail company named **RetailPro India**.

The company maintains customer and sales information in a database. The
management has identified these problems and reporting requirements:

-   Customer names contain inconsistent uppercase and lowercase letters.
-   Some customer records contain unnecessary spaces.
-   Customer contact information needs formatting.
-   Management needs sales performance reports.
-   The company wants average, minimum, and maximum sales values.
-   The sales department needs customer and product summaries.

Your task is to clean, analyze, and summarize the data using MySQL
functions.

## 3. Create Database and Table

### Step 1: Create the database

``` sql
CREATE DATABASE retailpro_db;

USE retailpro_db;
```

### Step 2: Create the table

``` sql
CREATE TABLE sales_orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(20),
    city VARCHAR(50),
    product_name VARCHAR(100),
    category VARCHAR(50),
    quantity INT,
    unit_price DECIMAL(10,2),
    total_amount DECIMAL(10,2),
    order_status VARCHAR(30),
    order_date DATE
);
```

## 4. Insert the Business Dataset

The following sample dataset contains 25 realistic retail sales records.
Some names and email addresses intentionally contain inconsistent text
formatting so that you can practice data cleaning.

``` sql
INSERT INTO sales_orders VALUES
(101,'  Rahul Sharma  ','RAHUL@GMAIL.COM','9876543210',' Delhi ','Laptop','Electronics',1,55000,55000,'Completed','2026-01-05'),
(102,'PRIYA VERMA','priya@gmail.com','9876543211','Mumbai','Mobile Phone','Electronics',2,18000,36000,'Completed','2026-01-05'),
(103,'  Amit Kumar','AMIT@YAHOO.COM','9876543212','Delhi','Office Chair','Furniture',3,4500,13500,'Pending','2026-01-06'),
(104,'Neha Gupta  ','neha@gmail.com','9876543213','Pune','Keyboard','Accessories',2,1200,2400,'Completed','2026-01-06'),
(105,'ROHIT SINGH','rohit@gmail.com','9876543214','Delhi','Monitor','Electronics',1,12000,12000,'Cancelled','2026-01-07'),
(106,'  Sneha Jain  ','SNEHA@GMAIL.COM','9876543215','Jaipur','Mouse','Accessories',4,500,2000,'Completed','2026-01-07'),
(107,'Karan Mehta','karan@gmail.com','9876543216','Mumbai','Laptop','Electronics',2,55000,110000,'Completed','2026-01-08'),
(108,'ANJALI SHARMA','anjali@gmail.com','9876543217','Delhi','Printer','Electronics',1,15000,15000,'Pending','2026-01-08'),
(109,'Vikas Yadav  ','VIKAS@GMAIL.COM','9876543218','Noida','Office Table','Furniture',2,8000,16000,'Completed','2026-01-09'),
(110,'  Pooja Malhotra','pooja@gmail.com','9876543219','Delhi','Mobile Phone','Electronics',1,18000,18000,'Completed','2026-01-09'),
(111,'Arjun Kapoor','ARJUN@YAHOO.COM','9876543220','Gurgaon','Keyboard','Accessories',5,1200,6000,'Completed','2026-01-10'),
(112,'SIMRAN KAUR','simran@gmail.com','9876543221','Mumbai','Monitor','Electronics',2,12000,24000,'Pending','2026-01-10'),
(113,'  Deepak Verma  ','deepak@gmail.com','9876543222','Delhi','Mouse','Accessories',3,500,1500,'Completed','2026-01-11'),
(114,'Ritika Singh','RITIKA@GMAIL.COM','9876543223','Pune','Laptop','Electronics',1,55000,55000,'Completed','2026-01-11'),
(115,'MOHIT AGARWAL','mohit@gmail.com','9876543224','Jaipur','Office Chair','Furniture',2,4500,9000,'Cancelled','2026-01-12'),
(116,'  Kavita Rao','kavita@gmail.com','9876543225','Delhi','Printer','Electronics',2,15000,30000,'Completed','2026-01-12'),
(117,'Sahil Khan  ','SAHIL@GMAIL.COM','9876543226','Noida','Mobile Phone','Electronics',3,18000,54000,'Completed','2026-01-13'),
(118,'Meena Joshi','meena@gmail.com','9876543227','Mumbai','Office Table','Furniture',1,8000,8000,'Pending','2026-01-13'),
(119,'  Nitin Saini  ','nitin@gmail.com','9876543228','Delhi','Keyboard','Accessories',3,1200,3600,'Completed','2026-01-14'),
(120,'Tanya Arora','TANYA@YAHOO.COM','9876543229','Gurgaon','Laptop','Electronics',1,55000,55000,'Completed','2026-01-14'),
(121,'Ravi Kumar','ravi@gmail.com','9876543230','Delhi','Mouse',2,500,1000,'Completed','2026-01-15'),
(122,'  Divya Sharma  ','divya@gmail.com','9876543231','Mumbai','Printer',1,15000,15000,'Pending','2026-01-15'),
(123,'AMAN GUPTA','aman@gmail.com','9876543232','Pune','Monitor',1,12000,12000,'Completed','2026-01-16'),
(124,'Sonia Mehta  ','SONIA@GMAIL.COM','9876543233','Delhi','Office Chair',4,4500,18000,'Completed','2026-01-16'),
(125,'  Varun Malhotra  ','varun@gmail.com','9876543234','Noida','Laptop',1,55000,55000,'Pending','2026-01-17');
```

### Step 3: Verify the dataset

``` sql
SELECT * FROM sales_orders;

SELECT COUNT(*) AS total_records
FROM sales_orders;
```

Expected number of records: **25**.

## 5. Practical Assignment Questions

Complete the following questions using SQL queries. Do not modify the
original dataset unless a task specifically asks you to update it.

### Module 1: LENGTH()

**Business requirement:** The marketing department wants to analyze the
length of customer information.

1.  Display customer names along with their length using `LENGTH()`.
2.  Display the length of every customer's email address.
3.  Find customers whose names have more than 12 bytes.
4.  Display customer names and phone number lengths.
5.  Identify customer records where the email address has more than 15
    bytes.

### Module 2: UPPER() and LOWER()

**Business requirement:** The company wants consistent formatting in
customer reports.

6.  Display all customer names in uppercase.
7.  Display all customer names in lowercase.
8.  Display customer emails in lowercase.
9.  Display customer cities in uppercase.
10. Generate a customer report containing customer names in uppercase
    and emails in lowercase.
11. Display product names in uppercase and category names in lowercase.

### Module 3: TRIM()

**Business requirement:** The database contains customer names with
unnecessary spaces.

12. Display customer names after removing leading and trailing spaces.
13. Display customer names alongside their original and cleaned
    versions.
14. Find customers whose names contain unnecessary leading or trailing
    spaces.
15. Display cleaned customer names with their email addresses.
16. Generate a customer report where both customer names and city names
    are cleaned using `TRIM()`.

### Module 4: LTRIM() and RTRIM()

**Business requirement:** The data cleaning team wants to identify and
remove unwanted spaces from specific sides of customer names.

17. Display customer names after removing leading spaces using
    `LTRIM()`.
18. Display customer names after removing trailing spaces using
    `RTRIM()`.
19. Display original names, `LTRIM()` results, and `RTRIM()` results
    together.
20. Find customers whose names contain leading spaces.
21. Find customers whose names contain trailing spaces.

### Module 5: LEFT() and RIGHT()

**Business requirement:** The sales department wants to generate
customer identification information and analyze contact details.

22. Display the first 3 characters of every customer's name.
23. Display the last 3 characters of every customer's name.
24. Extract the first 5 characters of every phone number.
25. Extract the last 4 digits of every phone number.
26. Display customer names with the first 2 characters in uppercase
    using `LEFT()` and `UPPER()`.
27. Generate a report displaying customer names and the last 4 digits of
    their phone numbers.

### Module 6: REPLACE()

**Business requirement:** The company wants to standardize customer
information and product descriptions.

28. Replace `GMAIL` with `gmail` in email addresses using `REPLACE()`.
29. Replace the city name `Delhi` with `New Delhi` in the output.
30. Replace spaces in customer names with underscores.
31. Replace the word `Phone` with `Device` in product names.
32. Generate a report where occurrences of `Electronics` in the category
    column are displayed as `Electronic Products`.
33. Replace the domain `gmail.com` with `company.com` in displayed email
    addresses without updating the original table.

### Module 7: COUNT()

**Business requirement:** Management wants to understand sales volume
and customer distribution.

34. Find the total number of sales orders.
35. Count the total number of customer records.
36. Count how many orders have `Completed` status.
37. Count how many orders have `Pending` status.
38. Count how many orders have `Cancelled` status.
39. Find the number of orders placed by customers from Delhi.
40. Count the number of orders for each product.
41. Count the number of orders in each city.
42. Find the total number of unique cities.
43. Find the total number of unique product categories.

### Module 8: SUM()

**Business requirement:** The finance department wants to analyze
company revenue.

44. Calculate total sales revenue.
45. Calculate the total quantity of products sold.
46. Calculate total revenue generated from Electronics.
47. Calculate total revenue generated from Furniture.
48. Calculate total revenue generated from Accessories.
49. Calculate total completed sales revenue.
50. Calculate total pending sales revenue.
51. Calculate total cancelled order value.
52. Calculate total sales revenue generated from Delhi.
53. Calculate total revenue generated by each product.
54. Calculate total revenue generated by each city.

### Module 9: AVG()

**Business requirement:** Management wants to understand average sales
performance.

55. Calculate the average order value.
56. Calculate the average quantity per order.
57. Calculate the average unit price of products.
58. Find the average order value for Completed orders.
59. Find the average order value for Pending orders.
60. Calculate the average sales value for each city.
61. Calculate the average sales value for each product.
62. Calculate the average sales value for each product category.

### Module 10: MIN() and MAX()

**Business requirement:** Management wants to identify the highest and
lowest sales performance.

63. Find the highest order value.
64. Find the lowest order value.
65. Find the highest product unit price.
66. Find the lowest product unit price.
67. Find the maximum quantity purchased in a single order.
68. Find the minimum quantity purchased in a single order.
69. Find the highest order value among Completed orders.
70. Find the lowest order value among Pending orders.
71. Find the maximum and minimum order values for each city.
72. Find the highest and lowest order values for each product category.

## 6. Combined Business-Level Practical Questions

These questions combine multiple functions in the same query.

### 73. Customer Information Report

Generate a report with:

-   Customer name in uppercase.
-   Cleaned customer name using `TRIM()`.
-   Email in lowercase.
-   Last four digits of phone number.
-   Length of customer name.

### 74. Sales Summary Report

Generate a report showing:

-   Total number of orders.
-   Total sales revenue.
-   Average order value.
-   Highest order value.
-   Lowest order value.

### 75. City-Wise Sales Report

Generate a report showing:

-   City name in uppercase.
-   Number of orders.
-   Total revenue.
-   Average order value.
-   Maximum order value.
-   Minimum order value.

### 76. Product Performance Report

Generate a report showing:

-   Product name in uppercase.
-   Total orders.
-   Total quantity sold.
-   Total revenue.
-   Average order value.
-   Highest order value.

### 77. Category-Wise Sales Report

Generate a report showing:

-   Product category.
-   Total orders.
-   Total revenue.
-   Average order value.
-   Maximum order value.
-   Minimum order value.

### 78. Customer Data Cleaning Report

Generate a report displaying:

-   Original customer name.
-   Cleaned customer name.
-   Uppercase customer name.
-   Lowercase customer name.
-   Customer name length.
-   First three characters.
-   Last three characters.

### 79. Sales Status Report

Generate a report showing:

-   Order status.
-   Total number of orders.
-   Total revenue.
-   Average order value.
-   Highest order value.
-   Lowest order value.

### 80. Customer Contact Report

Generate a report containing:

-   Customer name in uppercase.
-   Email in lowercase.
-   First five digits of phone number.
-   Last four digits of phone number.
-   Email length.
-   Customer name length.

## 7. Final Mini Project: Retail Business Performance Analysis

**Project requirement:** The company management wants a complete sales
performance report.

Prepare the following reports using the functions covered in this
assignment.

  Report      Business requirement
  ----------- -------------------------------------------------
  Report 1    Total company orders and revenue
  Report 2    City-wise revenue performance
  Report 3    Product-wise sales performance
  Report 4    Category-wise sales performance
  Report 5    Completed, Pending and Cancelled sales analysis
  Report 6    Highest and lowest sales orders
  Report 7    Average order value analysis
  Report 8    Customer information cleaning
  Report 9    Customer contact information report
  Report 10   Overall management summary

**Final deliverable:** Submit 10 SQL queries with their outputs.

## 8. Important MySQL Concepts to Remember

  Concept                 Example / purpose
  ----------------------- --------------------------------
  Filtering               `WHERE`
  Grouping                `GROUP BY`
  Sorting                 `ORDER BY`
  Unique values           `DISTINCT`
  Filtering groups        `HAVING`
  Column naming           `AS`
  Combining functions     Multiple functions in `SELECT`
  Conditional filtering   `AND` / `OR`

### Important Notes

1.  `LENGTH()` returns bytes, not necessarily the number of characters.
    For character count, MySQL also provides `CHAR_LENGTH()`.
2.  `TRIM()` removes spaces from both ends by default, not spaces
    between words.
3.  `REPLACE()` performs a case-sensitive string match in MySQL.
4.  Aggregate functions generally ignore `NULL` values, except
    `COUNT(*)`, which counts rows.
5.  Use `GROUP BY` when calculating aggregate results separately for
    cities, products, categories, or order statuses.
6.  In this dataset, `total_amount` is already provided. Use it for
    order-value and revenue questions. Use `quantity * unit_price` when
    you want to independently verify the order total.
7.  The dataset is sample business data created for practice; it is not
    a real company's confidential sales data.

## 9. Suggested Learning Sequence

1.  Complete Modules 1--6 for string manipulation and data cleaning.
2.  Complete Modules 7--10 for business calculations.
3.  Solve the combined business reports using multiple functions.
4.  Finish the mini project and submit your SQL queries and result
    screenshots.
