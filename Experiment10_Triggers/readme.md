# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

---

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger**: Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger**: Executes after the operation.
- **Row-level Trigger**: Executes for each affected row.
- **Statement-level Trigger**: Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
```

## 1. Write a trigger to log every insertion into a table.
**Steps:**
- Create two tables: `employees` (for storing data) and `employee_log` (for logging the inserts).
- Write an **AFTER INSERT** trigger on the `employees` table to log the new data into the `employee_log` table.

**Expected Output:**
- A new entry is added to the `employee_log` table each time a new record is inserted into the `employees` table.

## PROGRAM
```sql
CREATE TABLE employees (
    emp_id NUMBER PRIMARY KEY,
    name VARCHAR2(100),
    position VARCHAR2(100),
    salary NUMBER(10,2)
);

CREATE TABLE employee_log (
    emp_id NUMBER,
    name VARCHAR2(100),
    position VARCHAR2(100),
    salary NUMBER(10,2)
);

CREATE OR REPLACE TRIGGER trg_after_employee_insert
AFTER INSERT ON employees
FOR EACH ROW
BEGIN
    INSERT INTO employee_log
    VALUES (:NEW.emp_id, :NEW.name,
            :NEW.position, :NEW.salary);
END;
/

INSERT INTO employees
VALUES (1, 'Alice', 'Engineer', 75000);

SELECT * FROM employee_log;
```

## OUTPUT
<img width="872" height="282" alt="image" src="https://github.com/user-attachments/assets/407196f0-e4e4-497c-9f54-8120df61fddc" />

## 2. Write a trigger to prevent deletion of records from a sensitive table.
**Steps:**
- Write a **BEFORE DELETE** trigger on the `sensitive_data` table.
- Use `RAISE_APPLICATION_ERROR` to prevent deletion and issue a custom error message.

**Expected Output:**
- If an attempt is made to delete a record from `sensitive_data`, an error message is raised, e.g., `ERROR: Deletion not allowed on this table.`

## PROGRAM
```sql
CREATE TABLE sensitive_data (
    id NUMBER PRIMARY KEY,
    data VARCHAR2(100)
);

INSERT INTO sensitive_data
VALUES (1, 'Confidential');

CREATE OR REPLACE TRIGGER prevent_delete
BEFORE DELETE ON sensitive_data
BEGIN
    RAISE_APPLICATION_ERROR(
        -20001,
        'Deletion not allowed on this table.'
    );
END;
/

DELETE FROM sensitive_data WHERE id = 1;
```


## OUTPUT
<img width="927" height="270" alt="image" src="https://github.com/user-attachments/assets/cc5fa668-cb91-4c8e-ac78-4d9b09536478" />

## 3. Write a trigger to automatically update a `last_modified` timestamp.
**Steps:**
- Add a `last_modified` column to the `products` table.
- Write a **BEFORE UPDATE** trigger on the `products` table to set the `last_modified` column to the current timestamp whenever an update occurs.

**Expected Output:**
- The `last_modified` column in the `products` table is updated automatically to the current date and time when any record is updated.

## PROGRAM
```sql
CREATE TABLE products (
    product_id NUMBER PRIMARY KEY,
    product_name VARCHAR2(100),
    price NUMBER(10,2),
    last_modified TIMESTAMP
);

INSERT INTO products
VALUES (1, 'Laptop', 50000, SYSTIMESTAMP);

CREATE OR REPLACE TRIGGER update_timestamp
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
/

UPDATE products
SET price = 55000
WHERE product_id = 1;

SELECT * FROM products;
```

## OUTPUT
<img width="812" height="195" alt="image" src="https://github.com/user-attachments/assets/97ed90a7-c9f2-4943-af6c-4c29bf8e0138" />

## 4. Write a trigger to keep track of the number of updates made to a table.
**Steps:**
- Create an `audit_log` table with a counter column.
- Write an **AFTER UPDATE** trigger on the `customer_orders` table to increment the counter in the `audit_log` table every time a record is updated.

**Expected Output:**
- The `audit_log` table will maintain a count of how many updates have been made to the `customer_orders` table.

## PROGRAM
```sql
CREATE TABLE customer_orders (
    order_id NUMBER PRIMARY KEY,
    amount NUMBER(10,2)
);

CREATE TABLE audit_log (
    update_count NUMBER
);

INSERT INTO customer_orders VALUES (1, 5000);
INSERT INTO audit_log VALUES (0);

CREATE OR REPLACE TRIGGER count_updates
AFTER UPDATE ON customer_orders
FOR EACH ROW
BEGIN
    UPDATE audit_log
    SET update_count = update_count + 1;
END;
/

UPDATE customer_orders
SET amount = 6000
WHERE order_id = 1;

SELECT * FROM audit_log;
```

## OUTPUT
<img width="738" height="200" alt="image" src="https://github.com/user-attachments/assets/a9eeb470-0889-485c-b43e-172f4f521f0c" />


## 5. Write a trigger that checks a condition before allowing insertion into a table.
**Steps:**
- Write a **BEFORE INSERT** trigger on the `employees` table to check if the inserted salary meets a specific condition (e.g., salary must be greater than 3000).
- If the condition is not met, raise an error to prevent the insert.

**Expected Output:**
- If the inserted salary in the `employees` table is below the condition (e.g., salary < 3000), the insert operation is blocked, and an error message is raised, such as: `ERROR: Salary below minimum threshold.`


## PROGRAM
```sql
CREATE OR REPLACE TRIGGER check_salary
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF :NEW.salary < 3000 THEN
        RAISE_APPLICATION_ERROR(
            -20002,
            'Salary below minimum threshold.'
        );
    END IF;
END;
/

INSERT INTO employees
VALUES (2, 'John', 'Manager', 2000);
```

## OUTPUT
<img width="703" height="252" alt="image" src="https://github.com/user-attachments/assets/2b6c620c-2732-45f7-a8df-3cc9ef57ce44" />

## RESULT
Thus, the PL/SQL trigger programs were written and executed successfully.
