# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**
A data type defines what kind of data a column can store, such as strings, integers, floats, and numerics. It matters because you want consistency throughout your table. If you use the wrong data type, SQL will be strict about it, meaning it will reject any data that doesn't match the column's defined type. For example, if you try to insert a string into an INT column, it will return an error.
---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**
A constraint is a set of rules applied to a column in a database table that defines specific conditions on the data it stores. A `UNIQUE` constraint ensures that there are no repeated values in a column. A `NOT NULL` constraint ensures that a column must always have a value and cannot be empty.
---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**
The `WHERE` clause filters specific rows based on a condition before grouping. The `HAVING` clause filters grouped results after aggregation. For example, after using `GROUP BY`, you can use `HAVING` to filter results based on aggregate functions like `SUM` or `COUNT`. Yes, both can be used in the same query. `WHERE` is applied first to limit rows, then `GROUP BY` groups the data, and lastly `HAVING` filters the aggregated results.
---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**
A seed file is a script used to populate a database from a file. Seeding allows developers recreate the same database, reset it anytime, and keep the schema and data in sync. Without seeding, developers would need to manually run SQL commands on their local databases, which can lead to inconsistent data and make it harder to maintain accurate data.
---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- Your query here
SELECT customer_name, SUM(total) AS total_spending
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
