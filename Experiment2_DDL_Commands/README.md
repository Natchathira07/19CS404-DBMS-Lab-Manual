# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Write a SQL statement to increase the salary of employees under the department 40, 90 and 110 according to the company rules.

Salary will be increased by 25% for the department 40, 15% for department 90 and 10% for the department 110 and the rest of the departments will remain same.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id

```sql
UPDATE employees 
SET salary = CASE 
    WHEN department_id = 40 THEN
ROUND(salary * 1.25)
    WHEN department_id = 90 THEN
ROUND(salary * 1.15)
    When department_id = 110 THEN 
ROUND(salary * 1.10)
    Else salary
END;
```

**Output:**

<img width="1448" height="827" alt="Screenshot 2026-12-02 110728" src="https://github.com/user-attachments/assets/8e9a0a0b-83ff-4c60-b453-04cb0f1102a0" />


**Question 2**
---
Write a SQL statement to change the first_name column of employees table with 'John' for those employees whose department_id is 80 and gets a commission_pct below 0.35.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id

```sql
UPDATE employees
SET first_name = 'John'
WHERE department_id = 80
AND commission_pct < 0.35;
```

**Output:**

<img width="1342" height="817" alt="Screenshot 2026-12-02 110810" src="https://github.com/user-attachments/assets/dfec167b-f4c6-4c29-a1c1-58589b2e3e86" />


**Question 3**
---
Write a SQL statement to Increase the selling price per unit by 5% for product ID 15 who's sale is on '2023-01-31'.

sales(sale_id,sale_date,product_id,quantity,sell_price,total_sell_price)

```sql
UPDATE sales
SET sell_price = sell_price * 1.05
WHERE product_id = 15 AND sale_date = '2023-01-31';
```

**Output:**

<img width="1323" height="731" alt="Screenshot 2026-12-02 110915" src="https://github.com/user-attachments/assets/c6b60d99-3fd4-4a4d-b720-c5679e28b80c" />

**Question 4**
---
Write a SQL statement to change the EMAIL and COMMISSION_PCT column of the following EMPLOYEES table with 'not available' and 0.55 for those employees whose DEPARTMENT_ID is 110.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id

```sql
UPDATE employees
SET email = 'not available',
    commission_pct = 0.55
WHERE department_id = 110;
```

**Output:**

<img width="1245" height="933" alt="image" src="https://github.com/user-attachments/assets/5df9d9ba-0d08-49c8-8c31-1130d64c0d15" />


**Question 5**
---
Decrease the reorder level by 30 percent where the product name contains 'cream' and quantity in stock is higher than reorder level in the products table.

PRODUCTS TABLE

name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT
 

```sql
UPDATE products 
SET reorder_lvl = reorder_lvl * 0.7
WHERE product_name LIKE '%cream%'
  AND quantity > reorder_lvl;
```

**Output:**

<img width="1267" height="950" alt="image" src="https://github.com/user-attachments/assets/cff126e7-14d6-4f6e-a209-7471a686aad7" />


**Question 6**
---
Write a SQL query to list the employee name those are starting with ‘S’ and with five characters.

Table name: emp

name        type
----------  ----------
empno       INT
ename       VARCHAR(100)
job         VARCHAR(50)
mgr         INT
hiredate    DATE
sal         DECIMAL(10,2)
comm        DECIMAL(10,2)
deptno      INT

```sql
SELECT ename
FROM emp
WHERE ename LIKE 'S____';
```

**Output:**

<img width="1045" height="915" alt="image" src="https://github.com/user-attachments/assets/bf2f8f56-4f2a-43de-a106-65b8f479bbee" />


**Question 7**
---
Write a SQL query to find employees who were hired after January 1, 2020.

emp table

cid         name        type        
----------  ----------  ---------- 
0           empno       INT         
1           ename       VARCHAR(100)
2           job         VARCHAR(50)
3           mgr         INT        
4           hiredate    DATE        
5           sal         DECIMAL(10,2)  
6           comm        DECIMAL(10,2)  
7           deptno      INT         


```sql
SELECT * 
FROM emp
WHERE hiredate > '2020-01-01';
```

**Output:**

<img width="1273" height="942" alt="image" src="https://github.com/user-attachments/assets/a32f7a09-d452-4988-ae31-25213aa3b2b7" />


**Question 8**
---
Write a SQL query to calculate the number of days between the hiredate and a specified date ('2024-12-31') for each employee using the JULIANDAY function from the emp table.

emp table

cid         name        type        
----------  ----------  ---------- 
0           empno       INT         
1           ename       VARCHAR(100)
2           job         VARCHAR(50)
3           mgr         INT        
4           hiredate    DATE        
5           sal         DECIMAL(10,2)  
6           comm        DECIMAL(10,2)  
7           deptno      INT        

```sql
SELECT 
    ename,
    hiredate,
    JULIANDAY('2024-12-31') - JULIANDAY(hiredate) AS days_worked
FROM emp;
```

**Output:**

<img width="1052" height="852" alt="image" src="https://github.com/user-attachments/assets/7d3d1f85-b64f-4a40-b97f-4d980b9e1f13" />


**Question 9**
---
Write a query to calculate the discounted_price and  discounted_price_percentage for each product from the products table. Return product_id, original_price, discount_percentage, discounted_price, and discounted_price_percentage.

Discounted Price: Calculate the price of the product after applying the discount.

Discounted Price Percentage: Calculate the percentage that the discounted price represents relative to the original price.

```sql
SELECT 
    product_id,
    original_price,
    discount_percentage,
    original_price * (1 - discount_percentage) AS discounted_price,
    CAST(ROUND((1 - discount_percentage) * 100) AS INTEGER) || '%' AS discounted_price_percentage
FROM products;
```

**Output:**

<img width="1285" height="906" alt="image" src="https://github.com/user-attachments/assets/48e58bc8-37e0-41bb-8f69-cee4e9217685" />


**Question 10**
---
Write a SQL query to identify products where the discount amount is greater than $50. Return product_id, original_price, discount_percentage, and discount_amount.

Sample table: products

product_id | original_price | discount_percentage 

------------+----------------+--------------------- 

101 | 100.00 | 0.60 

102 | 150.00 | 0.40 

103 | 200.00 | 0.10

```sql
SELECT 
    product_id,
    original_price,
    discount_percentage,
    (original_price * discount_percentage) AS discount_amount
FROM 
    products
WHERE
    (original_price * discount_percentage) > 50;
```

**Output:**

<img width="1288" height="845" alt="image" src="https://github.com/user-attachments/assets/009ffcc8-71e4-4b0f-8961-ef71a7296c53" />

## OUTPUT:
<img width="1900" height="620" alt="image" src="https://github.com/user-attachments/assets/f3482f42-f5df-4580-af2b-cf60924d3e1c" />

## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
