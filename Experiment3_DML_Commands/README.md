# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
How many medical records were created in each month?

Sample table:MedicalRecords Table

```sql
SELECT
    strftime('%Y-%m', Date) AS Month,
    COUNT(*) AS TotalRecords
FROM
    MedicalRecords
GROUP BY
    Month
ORDER BY 
    Month;

```

**Output:**

<img width="826" height="497" alt="image" src="https://github.com/user-attachments/assets/bb43c291-7b85-4aaf-960e-20dbe5343ec6" />

**Question 2**
---
Write a SQL Query to find how many medications are prescribed for each patient?

Sample table:MedicalRecords Table

```sql
SELECT PatientID, COUNT(Medications) AS AvgMedications
FROM MedicalRecords
GROUP BY PatientID;
```

**Output:**

<img width="633" height="646" alt="image" src="https://github.com/user-attachments/assets/f65b2a49-179c-4e9e-872a-678da181f39c" />


**Question 3**
---
What is the total number of medications prescribed for each patient?

Sample tablePrescriptions Table

```sql
SELECT
    PatientID,
    COUNT(Medication) AS TotalMedications
FROM 
    Prescriptions
GROUP BY 
    PatientID;
```

**Output:**

<img width="772" height="768" alt="image" src="https://github.com/user-attachments/assets/de6b978e-3e1e-47df-98e9-ed88cd4deee9" />

**Question 4**
---
Write a SQL query to calculate total purchase amount of all orders. Return total purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**

<img width="480" height="375" alt="image" src="https://github.com/user-attachments/assets/11d1d1b8-fc18-4dd2-8548-7086595ad361" />


**Question 5**
---
Write a SQL query to find the average length of names for people living in Chennai?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER

```sql
SELECT AVG(LENGTH(name)) AS avg_name_length
FROM customer
WHERE city = 'Chennai';
```

**Output:**


<img width="551" height="382" alt="image" src="https://github.com/user-attachments/assets/cf148604-caf9-45ab-b40b-69c51c3ed199" />


**Question 6**
---
Write a SQL query to find the difference between the maximum and minimum price of fruits?

Table: fruits

name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL

```sql
SELECT MAX(price) - MIN(price) AS price_diff
FROM fruits;
```

**Output:**


<img width="397" height="365" alt="image" src="https://github.com/user-attachments/assets/fd9cc165-c8cf-4070-b403-1df4cd769615" />


**Question 7**
---
Write a SQL query to find the youngest employee in the company?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 

```sql
SELECT name AS Employee_Name, age AS Age
FROM employee
ORDER BY age ASC
LIMIT 1;
```

**Output:**


<img width="597" height="352" alt="image" src="https://github.com/user-attachments/assets/1887a197-466d-4c9f-80a9-120c97f4622e" />


**Question 8**
---
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

```sql
SELECT age, MAX(income)
FROM employee
GROUP BY age
HAVING MAX(income) > 2000000;
```

**Output:**


<img width="585" height="398" alt="image" src="https://github.com/user-attachments/assets/4d134782-3b2e-4e19-b11d-871c7b6cacfa" />


**Question 9**
---
Write the SQL query that accomplishes the selection of total cost of all products in each category from the "products" table and includes only those products where the total cost is greater than 50.

Sample table: products

```sql
SELECT category_id, SUM(price) AS Total_Cost
FROM products
GROUP BY category_id
HAVING SUM(price) > 50;
```

**Output:**


<img width="605" height="372" alt="image" src="https://github.com/user-attachments/assets/fb2c8033-b487-4b10-af71-9f873245e858" />


**Question 10**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the average work hours for each occupation, and includes only those occupations where the average work hour falls between 10 and 12.

Sample table: employee1

```sql
SELECT occupation, AVG(workhour)
FROM employee1
GROUP BY occupation
HAVING AVG(workhour) BETWEEN 10 AND 12;
```

**Output:**


<img width="662" height="421" alt="image" src="https://github.com/user-attachments/assets/79313843-5f94-4421-814e-7c6014fe9d1c" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
