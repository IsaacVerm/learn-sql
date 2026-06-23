# SQL WHERE Clause Examples

The `WHERE` clause is used to filter records. It is used to extract only those records that fulfill a specified condition.

## 1. Basic Equality
Filter records where a column matches a specific value.

```sql
-- Find all employees who work in the 'Sales' department
SELECT * 
FROM employees 
WHERE department = 'Sales';
```

## 2. Numeric Comparison
Filter records using comparison operators like `>`, `<`, `>=`, `<=`, or `<>`.

```sql
-- Find all products with a price greater than 100
SELECT product_name, price 
FROM products 
WHERE price > 100;
```

## 3. Using the `IN` Operator
Filter records where a column value matches any value in a provided list.

```sql
-- Find customers located in New York, London, or Tokyo
SELECT customer_name, city 
FROM customers 
WHERE city IN ('New York', 'London', 'Tokyo');
```

## 4. Pattern Matching with `LIKE`
Filter records based on a specified pattern using wildcards (`%` for zero or more characters, `_` for a single character).

```sql
-- Find all employees whose name starts with 'J'
SELECT first_name, last_name 
FROM employees 
WHERE first_name LIKE 'J%';
```

## 5. Combining Conditions with `AND` / `OR`
Filter records based on multiple conditions.

```sql
-- Find orders that are 'Shipped' AND have a total amount over 500
SELECT order_id, order_date, total_amount 
FROM orders 
WHERE status = 'Shipped' AND total_amount > 500;
```
