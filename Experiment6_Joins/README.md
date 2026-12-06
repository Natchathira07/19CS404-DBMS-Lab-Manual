# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
Write the SQL query that achieves the selection of all columns from the "nurses" table (aliased as "n") and the "department_name" column from the "departments" table, with an inner join on the "department_id" column.
NURSES TABLE:

ATTRIBUTES - nurse_id, first_name, last_name, department_id

DEPARTMENTS TABLE:

ATTRIBUTES - department_id, department_name

```sql
select n.*,d.department_name from nurses as n inner join departments as d on n.department_id=d.department_id; 
```

**Output:**


<img width="807" height="247" alt="image" src="https://github.com/user-attachments/assets/662553f4-8ad6-4da4-aa3d-e96ceb73c092" />


**Question 2**
---
Write the SQL query that achieves the selection of all columns from the "customer" table (aliased as "c"), with a left join on the "salesman_id" column and a condition filtering for salesman with the name 'Mc Lyon'.

Customer Table: (customer_id, cust_name, city, grade, salesman_id)

Salesman Table: (salesman_id, name, city, commission)

customer_id    |  cust_name      |  city          |   grade           | salesman_id|
--------------- | --------------- | ---------------|  --------------- | -----------|
3004             |Fabian Johns    | Paris           | 300              |5006|


```sql
select c.* from customer as c left join salesman as s on c.salesman_id=s.salesman_id where s.name="Mc Lyon";
```

**Output:**


<img width="845" height="195" alt="image" src="https://github.com/user-attachments/assets/cd00edb4-a4d4-4824-a90e-9fbde113b45c" />


**Question 3**
---
SQL statement to generate a report with customer name, city, order number, order date, order amount, salesperson name, and commission to determine if any of the existing customers have not placed orders or if they have placed orders through their salesman or by themselves.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id |
-------------|----------------|------------|-------|-------------|
        3002 | Nick Rimando   | New York   |   100 |        5001|
        3007 | Brad Davis     | New York   |   200 |        5001|
        3005 | Graham Zusi    | California |   200 |        5002|
        3008 | Julian Green   | London     |   300 |        5002|
        3004 | Fabian Johnson | Paris      |   300 |        5006|
        3009 | Geoff Cameron  | Berlin     |   100 |        5003|
        3003 | Jozy Altidor   | Moscow     |   200 |        5007|
        3001 | Brad Guzan     | London     |       |        5005|

Sample table: orders

ord_no      |purch_amt   |ord_date    |customer_id  |salesman_id|
----------  |----------  |----------  |-----------  |-----------|
70001       |150.5       |2012-10-05  |3005         |5002|
70009       |270.65      |2012-09-10  |3001         |5005|
70002      |65.26       |2012-10-05  |3002         |5001|
70004       |110.5       |2012-08-17  |3009         |5003|
70007       |948.5       |2012-09-10  |3005         |5002|
70005       |2400.6      |2012-07-27  |3007         |5001|
70008       |5760        |2012-09-10  |3002         |5001|
70010       |1983.43     |2012-10-10  |3004         |5006|
70003       |2480.4      |2012-10-10  |3009         |5003|
70012       |250.45      |2012-06-27  |3008         |5002|
70011       |75.29       |2012-08-17  |3003         |5007|
70013       |3045.6      |2012-04-25  |3002         |5001|
Sample table: salesman

salesman_id |    name    |   city   | commission |
-------------|------------|----------|------------|
        5001 | James Hoog | New York |       0.15|
        5002 | Nail Knite | Paris    |       0.13|
        5005 | Pit Alex   | London   |       0.11|
        5006 | Mc Lyon    | Paris    |       0.14|
        5007 | Paul Adam  | Rome     |       0.13|
        5003 | Lauson Hen | San Jose |       0.12|

```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt as 'Order Amount',
    s.name,
    s.commission
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
LEFT JOIN salesman AS s
    ON o.salesman_id = s.salesman_id;
```

**Output:**


<img width="815" height="525" alt="image" src="https://github.com/user-attachments/assets/2db6f90e-2e4a-41c3-817f-2c3d9285633e" />


**Question 4**
---
Write a SQL statement to make a report with customer name, city, order number, order date, and order amount in ascending order according to the order date to determine whether any of the existing customers have placed an order or not.

Sample table: orders

```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS 'Order Amount'
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**


<img width="797" height="567" alt="image" src="https://github.com/user-attachments/assets/fed71704-80e5-46e1-a623-d09e825de35d" />


**Question 5**
---
Write the SQL query that achieves the selection of the "name" column from the "salesman" table (aliased as "salesman_name") and the "cust_name" column from the "customer" table (aliased as "customer_name"), with a left join on the "salesman_id" column.

Customer Table: (customer_id, cust_name, city, grade, salesman_id)

Salesman Table: (salesman_id, name, city, commission)

```sql
select s.name as salesman_name,cust_name as customer_name from salesman as s left join customer as c on s.salesman_id=c.salesman_id;
```

**Output:**


<img width="552" height="602" alt="image" src="https://github.com/user-attachments/assets/794a41bc-26c5-4005-84ff-17fe5cacf075" />


**Question 6**
---
 From the following tables write a SQL query to find the salesperson(s) and the customer(s) he represents. Return Customer Name, city, Salesman, commission.

Sample table: customer

```sql
select c.cust_name as 'Customer Name',c.city,s.name as 'Salesman', s.commission from customer as c inner join salesman as s on s.salesman_id=c.salesman_id;
```

**Output:**


<img width="741" height="522" alt="image" src="https://github.com/user-attachments/assets/8317b767-b675-435b-bb25-7d4a55d35936" />

**Question 7**
---
Write the SQL query that achieves the selection of the date of birth from the "patients" table (aliased as "p") and all columns from the "appointments" table (aliased as "a"), with an inner join on the "patient_id" column and a condition filtering for patients with the first name 'Alice'.

PATIENTS TABLE:

ATTRIBUTES - patient_id, first_name, last_name, date_of_birth, admission_date, discharge_date, doctor_id



```sql
SELECT p.date_of_birth, a.*
FROM patients AS p
INNER JOIN appointments AS a
ON p.patient_id = a.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**


<img width="805" height="187" alt="image" src="https://github.com/user-attachments/assets/ccc22c5c-e4bc-4679-8d1c-1e3b9538a95b" />


**Question 8**
---
From the following tables write a SQL query to find those customers with a grade less than 300. Return cust_name, customer city, grade, Salesman, salesmancity. The result should be ordered by ascending customer_id. 

Sample table: customer

```sql
SELECT
    c.cust_name,
    c.city,
    c.grade,
    s.name AS Salesman,
    s.city AS city
FROM customer AS c
INNER JOIN salesman AS s
ON c.salesman_id = s.salesman_id
WHERE c.grade < 300
ORDER BY c.customer_id ASC;
```

**Output:**


<img width="815" height="401" alt="image" src="https://github.com/user-attachments/assets/6cfdeec1-92dd-48e3-9f70-3c75dd75b13e" />


**Question 9**
---
Write the SQL query that achieves the selection of all columns from the "patients" table (aliased as "p"), with an inner join on the "patient_id" column and a condition filtering for test results with a test date between '2024-03-01' and '2024-03-31'.

```sql
SELECT p.*
FROM patients AS p
INNER JOIN test_results AS t
ON p.patient_id = t.patient_id
WHERE t.test_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**


<img width="763" height="195" alt="image" src="https://github.com/user-attachments/assets/ad7b69f0-26e1-4617-9c69-5f49635164fe" />


**Question 10**
---
 From the following tables write a SQL query to find salespeople who received commissions of more than 12 percent from the company. Return Customer Name, customer city, Salesman, commission.  

Sample table: customer

```sql
SELECT
    c.cust_name AS 'Customer Name',
    c.city,
    s.name AS 'Salesman',
    s.commission
FROM customer AS c
INNER JOIN salesman AS s
ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**


<img width="792" height="435" alt="image" src="https://github.com/user-attachments/assets/4d27ebbe-e2bf-4e24-a4de-f28b74c72910" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
