# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
From the following tables, write a SQL query to find those salespeople who earned the maximum commission. Return ord_no, purch_amt, ord_date, and salesman_id.

salesman table

name             type
---------------  ---------------
salesman_id      numeric(5)
name                 varchar(30)
city                    varchar(15)
commission       decimal(5,2)

```sql
SELECT 
    ord_no, 
    purch_amt, 
    ord_date, 
    salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM salesman
    WHERE commission = (
        SELECT MAX(commission) 
        FROM salesman
    )
);
```

**Output:**

<img width="1007" height="527" alt="image" src="https://github.com/user-attachments/assets/e652bb04-2504-4f81-8928-aba9c9546be8" />

**Question 2**
---
Write a query to display all the customers whose ID is the difference between the salesperson ID of Mc Lyon and 2001.

salesman table

name             type
---------------  ---------------
salesman_id      numeric(5)
name                 varchar(30)
city                    varchar(15)
commission       decimal(5,2)

```sql
SELECT * 
FROM customer 
WHERE customer_id = (
    SELECT salesman_id - 2001 
    FROM salesman 
    WHERE name = 'Mc Lyon'
);
```

**Output:**

<img width="1251" height="372" alt="image" src="https://github.com/user-attachments/assets/718f234a-775a-436d-ac60-da1cd29d26b6" />

**Question 3**
---
From the following tables write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.

salesman table

name                 type
---------------   ---------------
salesman_id       numeric(5)
name                  varchar(30)
city                     varchar(15)
commission       decimal(5,2)

customer table

name              type
-----------       ----------
customer_id   int
cust_name     text
city          text
grade         int
salesman_id  int

```sql
SELECT salesman_id, name
FROM salesman
WHERE salesman_id IN (
    SELECT salesman_id
    FROM customer
    GROUP BY salesman_id
    HAVING COUNT(customer_id) > 1
);
```

**Output:**

<img width="577" height="532" alt="image" src="https://github.com/user-attachments/assets/034811c6-2828-4325-a789-7e4131966fb3" />

**Question 4**
---
Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the maximum grade achieved in each subject.

```sql
SELECT student_name, grade
FROM GRADES g1
WHERE grade = (
    SELECT MAX(grade)
    FROM GRADES g2
    WHERE g2.subject = g1.subject
);
```

**Output:**

<img width="730" height="487" alt="image" src="https://github.com/user-attachments/assets/ef3389d7-a2f0-4f1e-abac-8ee6bc4a0cea" />

**Question 5**
---
Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER

```sql
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(phone) = 1
);
```

**Output:**

<img width="442" height="517" alt="image" src="https://github.com/user-attachments/assets/8e6294d0-84d0-478a-b5c4-3ccc6ab292e7" />

**Question 6**
---
Write a SQL query to Identify customers whose city is different from the city of the customer with the highest ID

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER

```sql
SELECT *
FROM customer
WHERE city <> (
    SELECT city
    FROM customer
    WHERE id = (SELECT MAX(id) FROM customer)
);
```

**Output:**

<img width="1253" height="568" alt="image" src="https://github.com/user-attachments/assets/a69d8073-a7ef-41ba-af74-4ee1ae3c5df5" />

**Question 7**
---
From the following tables, write a SQL query to find all the orders generated in New York city. Return ord_no, purch_amt, ord_date, customer_id and salesman_id.

SALESMAN TABLE

name               type
-----------        ----------
salesman_id  numeric(5)
name             varchar(30)
city                 varchar(15)
commission   decimal(5,2)

```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM ORDERS
WHERE salesman_id IN (
    SELECT salesman_id
    FROM SALESMAN
    WHERE city = 'New York'
);
```

**Output:**

<img width="1250" height="543" alt="image" src="https://github.com/user-attachments/assets/b07a57cb-bb54-4f3a-921c-c21aa395f2b6" />

**Question 8**
---
Write a SQL query that retrieve all the columns from the table "Grades", where the grade is equal to the maximum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)

```sql
SELECT *
FROM GRADES g1
WHERE grade = (
    SELECT MAX(grade)
    FROM GRADES g2
    WHERE g2.subject = g1.subject
);
```

**Output:**

<img width="1255" height="511" alt="image" src="https://github.com/user-attachments/assets/2fa1a780-1173-4783-a346-f442ff23ff38" />

**Question 9**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi and age below 30

Sample table: CUSTOMERS

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------

1          Ramesh        32              Ahmedabad     2000
2          Khilan        25              Delhi         1500
3          Kaushik       23              Kota          2000
4          Chaitali      25              Mumbai        6500
5          Hardik        27              Bhopal        8500
6          Komal         22              Hyderabad     4500
7          Muffy         24              Indore        10000

```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi' AND AGE < 30
ORDER BY ID;
```

**Output:**

<img width="1250" height="415" alt="image" src="https://github.com/user-attachments/assets/9fb0ced9-935e-4ffb-9ce3-429b0acefc5e" />

**Question 10**
---
From the following tables write a SQL query to count the number of customers with grades above the average in New York City. Return grade and count.

customer table

name         type
-----------  ----------
customer_id  int
cust_name    text
city         text
grade        int
salesman_id  int

```sql
SELECT grade, COUNT(*)
FROM customer
GROUP BY grade
HAVING grade > (
    SELECT AVG(grade)
    FROM customer
    WHERE city = 'New York'
);
```

**Output:**
<img width="570" height="395" alt="image" src="https://github.com/user-attachments/assets/f900018e-3296-42be-9c55-46490f43e4e9" />

## Screenshot of Module 4 SEB Completion Grades
<img width="1038" height="70" alt="image" src="https://github.com/user-attachments/assets/9aaf2857-3562-4e13-8877-16ef08d17a91" />

## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
