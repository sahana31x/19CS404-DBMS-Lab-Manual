# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many prescriptions were written in each frequency category (e.g., once daily, twice daily)?

```sql
SELECT 
Frequency,
COUNT(*) AS TotalPrescriptions
FROM 
Prescriptions
GROUP BY
Frequency
ORDER BY
Frequency ASC;
```

**Output:**

<img width="1216" height="595" alt="image" src="https://github.com/user-attachments/assets/909bf4df-7bda-4837-a5ba-4d8e376d14c3" />

**Question 2**
---
How many medical records were created in each month?

```sql
SELECT 
strftime('%Y-%m',Date) AS Month,
COUNT(*) AS TotalRecords
FROM
MedicalRecords
GROUP BY
Month
ORDER BY
Month;
```

**Output:**

<img width="625" height="501" alt="image" src="https://github.com/user-attachments/assets/a5a1e293-e553-44c6-a6b9-de9c58e5de2a" />

**Question 3**
---
What is the average dosage prescribed for each medication?

```sql
SELECT
Medication,
AVG(Dosage) AS AvgDosage
FROM
Prescriptions
GROUP BY
Medication
ORDER BY
Medication;
```

**Output:**

<img width="623" height="817" alt="image" src="https://github.com/user-attachments/assets/609cee42-4f43-4823-ac1c-fcd2456e9f08" />

**Question 4**
---
Write a SQL query to find the number of employees whose age is greater than 32.

Sample table: employee

id
name
age
address
salary
Paul
32
California
20000
4
Mark
25
Richtown
65000
5
David
27
Texas
85000

```sql
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age>32;
```

**Output:**

<img width="397" height="372" alt="image" src="https://github.com/user-attachments/assets/926234d5-01c9-4562-9fd0-1e614b8bade1" />

**Question 5**
---
Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER

```sql
SELECT AVG(LENGTH(email)) AS avg_email_length
FROM customer;
```

**Output:**

<img width="457" height="367" alt="image" src="https://github.com/user-attachments/assets/6d9d55bc-c4cd-4106-9218-852a53b7a1ea" />

**Question 6**
---
Write a SQL query to find the shortest email address in the customer table?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER

```sql
SELECT name, email, LENGTH(email) AS min_email_length
FROM customer
ORDER BY min_email_length ASC
LIMIT 1;
```

**Output:**

<img width="1015" height="370" alt="image" src="https://github.com/user-attachments/assets/a158c03f-700e-4ddc-97b6-6b94861f6483" />

**Question 7**
---
Write a SQL query to find the minimum purchase amount.

Sample table: orders
ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70001       150.5       2012-10-05  3005         5002
70009       270.65      2012-09-10  3001         5005
70002       65.26       2012-10-05  3002         5001

```sql
SELECT MIN(purch_amt) AS MINIMUM
FROM orders;
```

**Output:**

<img width="360" height="380" alt="image" src="https://github.com/user-attachments/assets/24f5f238-28a9-4a12-a073-476ba8b98f4d" />

**Question 8**
---
Write the SQL query that achieves the grouping of data by city, calculates the total income for each city, and includes only those cities where the total income sum is greater than 200,000.

```sql
SELECT city, SUM(Income) AS Income
FROM employee
GROUP BY city
HAVING SUM(Income)>200000;
```

**Output:**

<img width="580" height="597" alt="image" src="https://github.com/user-attachments/assets/fcfd547e-0893-41bc-b314-43f48867d044" />

**Question 9**
---
Write the SQL query that accomplishes the grouping of data by age intervals using the expression (age/5)5, calculates the minimum age for each group, and excludes groups where the minimum age is not less than 25.

```sql
SELECT (age/5)*5 AS age_group, MIN(age)
FROM customer1
GROUP BY (age/5)*5 
HAVING MIN(age)<25;
```

**Output:**

<img width="561" height="367" alt="image" src="https://github.com/user-attachments/assets/db60d0e8-93fb-4429-a332-1b2ac79f8af5" />

**Question 10**
---
Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000.

```sql
SELECT city, AVG(income)
FROM employee
GROUP BY city
HAVING AVG(income)>500000;
```

**Output:**

<img width="582" height="495" alt="image" src="https://github.com/user-attachments/assets/6e57115c-cc9f-4746-8d0c-5ca60445a295" />

## Screenshot of Module 3 SEB Completion Grades
<img width="1581" height="150" alt="image" src="https://github.com/user-attachments/assets/b4335fad-a7d3-41b6-87b4-1b30215a7feb" />

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
