---
layout: "course-note"
title: "Week 5 · Window functions and event order"
title_ko: "5주차 · 윈도 함수와 이벤트 순서"
description: "Use window functions to rank tied salaries, track cumulative orders and compare the last two valid readings for each tank."
description_ko: "윈도 함수로 동점자의 급여 순위와 주문 누적액을 구하고, 탱크별 최신 유효 측정값과 직전 값을 비교합니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-05/"
updated: "2026-12-21"
material_label: "Week 5 lecture"
material_label_ko: "5주차 강의"
pdf_en: "/assets/courses/practical-sql/week-05-en.pdf"
pdf_ko: "/assets/courses/practical-sql/week-05-ko.pdf"
practice_note: "/courses/practical-sql/week-05-practice/"
lab_bundle: "/assets/courses/practical-sql/week-05-code.zip"
---

## Which reading belongs in the shift report?

At handover, record the latest valid mass in tank T1 and the change since its previous valid reading. Two readings share the same time.

| Reading ID | Time (UTC) | Mass (kg) | Quality |
| ---: | --- | ---: | --- |
| 701 | 09:00 | 500 | Valid |
| 702 | 09:15 | 515 | Valid |
| 703 | 09:15 | 512 | Valid |
| 704 | 09:30 | 999 | Invalid |

The plant treats the higher ID as later when times tie. We will return to this log after working through averages and ranks.

<!-- lecture-page -->

## How does each salary compare with its department mean?

Each row in `employees` represents one employee. To find how far Alice is above her department mean, we need both her pay and the mean.

| employee_id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | Engineering | 120000 |
| 2 | Bob | Engineering | 100000 |
| 3 | Carol | Engineering | 90000 |
| 4 | David | Finance | 110000 |
| 5 | Emma | Finance | 80000 |

Engineering pays 310,000 across three employees. The mean is 103,333.33, so Alice earns about 16,666.67 above it.

<!-- lecture-page -->

## GROUP BY returns one row per department

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY department;
```

| department | avg_salary |
| --- | ---: |
| Engineering | 103333.33 |
| Finance | 95000 |

The Finance mean is (110,000 + 80,000) ÷ 2 = 95,000. The result has one row for each of two departments.

Adding the employee ID to `GROUP BY` makes each group a single employee. The average then equals that employee’s salary.

<!-- lecture-page -->

## OVER places a department mean beside each salary

```sql
SELECT name, department, salary,
       AVG(salary) OVER (PARTITION BY department) AS dept_avg_salary
FROM employees
ORDER BY employee_id;
```

| name | department | salary | dept_avg_salary |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 103333.33 |
| Bob | Engineering | 100000 | 103333.33 |
| Carol | Engineering | 90000 | 103333.33 |
| David | Finance | 110000 | 95000 |
| Emma | Finance | 80000 | 95000 |

A window function keeps each row and calculates a value using related rows. Here `PARTITION BY department` puts employees from the same department together.

<!-- lecture-page -->

## Whose salary counts when OVER is empty?

```sql
SELECT name, salary,
       AVG(salary) OVER () AS company_avg,
       AVG(salary) OVER (PARTITION BY department) AS dept_avg
FROM employees
ORDER BY employee_id;
```

| name | salary | company_avg | dept_avg |
| --- | ---: | ---: | ---: |
| Alice | 120000 | 100000 | 103333.33 |
| Bob | 100000 | 100000 | 103333.33 |
| Carol | 90000 | 100000 | 103333.33 |
| David | 110000 | 100000 | 95000 |
| Emma | 80000 | 100000 | 95000 |

`OVER ()` treats all five input rows as one partition. Bob earns the company mean and about 3,333.33 less than his department mean.

<!-- lecture-page -->

## Which orders count toward the average?

| order_id | customer_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | 2026-01-03 | 100 | completed |
| 2 | 101 | 2026-01-10 | 200 | completed |
| 3 | 102 | 2026-01-05 | 150 | completed |
| 4 | 101 | 2026-01-15 | 50 | cancelled |
| 5 | 102 | 2026-01-20 | 250 | completed |
| 6 | 103 | 2026-01-08 | 300 | completed |

Dates in `orders` use `YYYY-MM-DD` and the same business calendar. There is no time of day. For ties, treat the higher order ID as later.

Customer 101 cancelled order 4. Calculate the mean of the completed orders by hand.

<!-- lecture-page -->

## Problem 1 · Customer mean on each completed order

For each completed order, show the order ID, customer ID, amount and customer’s mean completed amount. Sort by customer ID, then order ID, both ascending.

```sql
SELECT order_id, customer_id, amount,
       AVG(amount) OVER (PARTITION BY customer_id)
           AS customer_avg_amount
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_id;
```

Five orders pass `WHERE` and enter the calculation. A comma separates the sort keys. Ascending order is the default.

With the alias in `FROM orders o`, write `ORDER BY o.customer_id, o.order_id`. A dot separates the alias from the column name.

<!-- lecture-page -->

## Solution 1 · Why the mean appears twice

| order_id | customer_id | amount | customer_avg_amount |
| ---: | ---: | ---: | ---: |
| 1 | 101 | 100 | 150 |
| 2 | 101 | 200 | 150 |
| 3 | 102 | 150 | 200 |
| 5 | 102 | 250 | 200 |
| 6 | 103 | 300 | 300 |

For customer 101, (100 + 200) ÷ 2 = 150. Both orders keep a row, so the value 150 appears twice.

Customer 103 has a single completed order, so its amount of 300 is also the mean.

<!-- lecture-page -->

## What if the filter comes after the average?

```sql
WITH all_orders AS (
    SELECT order_id, customer_id, amount, status,
           AVG(amount) OVER (PARTITION BY customer_id) AS avg_amount
    FROM orders
)
SELECT order_id, amount, avg_amount
FROM all_orders
WHERE status = 'completed' AND customer_id = 101
ORDER BY order_id;
```

| order_id | amount | avg_amount |
| ---: | ---: | ---: |
| 1 | 100 | 116.67 |
| 2 | 200 | 116.67 |

The inner query already used (100 + 200 + 50) ÷ 3. Removing the cancelled row later leaves its 50 in the mean.

<!-- lecture-page -->

## Two ORDER BY clauses, two different jobs

```sql
SELECT customer_id, order_id, order_date,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_date DESC, order_id DESC
       ) AS rn
FROM orders
ORDER BY customer_id, order_date, order_id;
```

Inside `OVER`, numbering starts with the newest order for each customer. The final sort displays each customer’s oldest order first.

Include cancellations this time. Predict the number on the first displayed row for customer 101.

<!-- lecture-page -->

## Why the first displayed row has number 3

| customer_id | order_id | order_date | rn |
| ---: | ---: | --- | ---: |
| 101 | 1 | 2026-01-03 | 3 |
| 101 | 2 | 2026-01-10 | 2 |
| 101 | 4 | 2026-01-15 | 1 |
| 102 | 3 | 2026-01-05 | 2 |
| 102 | 5 | 2026-01-20 | 1 |
| 103 | 6 | 2026-01-08 | 1 |

Order 4 is the newest for customer 101, so it gets `rn = 1`. Order 1 keeps number 3 even when it appears first.

Numbering restarts with customer 102. Sorting by customer alone would leave a single sequence.

<!-- lecture-page -->

## Problem 2 · Number the newest order first

Show the ID, customer, date and amount of each completed order. Number orders from newest to oldest per customer, higher IDs first on ties. Display in that order by customer.

```sql
SELECT order_id, customer_id, order_date, amount,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_date DESC, order_id DESC
       ) AS order_rank
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_date DESC, order_id DESC;
```

Write `PARTITION BY` and `ORDER BY` without a comma between them. End the full statement with a semicolon.

<!-- lecture-page -->

## Solution 2 · A new first row for customer 101

| order_id | customer_id | order_date | amount | order_rank |
| ---: | ---: | --- | ---: | ---: |
| 2 | 101 | 2026-01-10 | 200 | 1 |
| 1 | 101 | 2026-01-03 | 100 | 2 |
| 5 | 102 | 2026-01-20 | 250 | 1 |
| 3 | 102 | 2026-01-05 | 150 | 2 |
| 6 | 103 | 2026-01-08 | 300 | 1 |

Excluding order 4 before numbering puts order 2 first for customer 101. Orders 5 and 6 lead their own customers’ partitions.

In `order_date DESC, order_id DESC`, the date takes priority. The second key matters only for equal dates.

Use one `ORDER BY` per window, with a direction for each key. In `ORDER BY order_date, order_id DESC`, the date is still ascending.

<!-- lecture-page -->

## What rank should two equal salaries receive?

| employee_id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | Engineering | 120000 |
| 2 | Bob | Engineering | 100000 |
| 3 | Carol | Engineering | 100000 |
| 4 | David | Engineering | 90000 |
| 5 | Emma | Finance | 110000 |
| 6 | Frank | Finance | 110000 |
| 7 | Grace | Finance | 80000 |

The separate `payroll` example has ties. Bob and Carol share second place in Engineering. Emma and Frank share first in Finance.

<!-- lecture-page -->

## Row number, competition rank and dense rank

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC, employee_id) AS rn,
       RANK() OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM payroll
WHERE department = 'Engineering'
ORDER BY salary DESC, employee_id;
```

| name | salary | rn | rnk | dense_rnk |
| --- | ---: | ---: | ---: | ---: |
| Alice | 120000 | 1 | 1 | 1 |
| Bob | 100000 | 2 | 2 | 2 |
| Carol | 100000 | 3 | 2 | 2 |
| David | 90000 | 4 | 4 | 3 |

Three people earn more than David, so his `RANK()` is 4. They earn two distinct salaries, so his `DENSE_RANK()` is 3.

<!-- lecture-page -->

## Problem 3 · Salary rank by department

Show name, department, salary and rank within the department. Give ties the same rank and skip places accordingly. Display by department, then salary descending and employee ID ascending.

```sql
SELECT name, department, salary,
       RANK() OVER (
           PARTITION BY department ORDER BY salary DESC
       ) AS salary_rank
FROM payroll
ORDER BY department, salary DESC, employee_id;
```

`RANK()` takes no argument. Its ordering goes inside `OVER`. Employee ID appears only in the display sort, preserving salary ties.

<!-- lecture-page -->

## Solution 3 · Two first places, then third

| name | department | salary | salary_rank |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 100000 | 2 |
| Carol | Engineering | 100000 | 2 |
| David | Engineering | 90000 | 4 |
| Emma | Finance | 110000 | 1 |
| Frank | Finance | 110000 | 1 |
| Grace | Finance | 80000 | 3 |

Two people in Finance earn more than Grace, placing her third. Adding employee ID inside the window would break the tie for first.

<!-- lecture-page -->

## Problem 4 · One latest completed order

For each customer with completed orders, return the customer ID, order ID, date and amount of the latest completed order. Prefer the higher ID on the same day.

```sql
WITH ranked_orders AS (
    SELECT customer_id, order_id, order_date, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount
FROM ranked_orders
WHERE rn = 1
ORDER BY customer_id;
```

<!-- lecture-page -->

## Solution 4 · Where the two filters belong

| customer_id | order_id | order_date | amount |
| ---: | ---: | --- | ---: |
| 101 | 2 | 2026-01-10 | 200 |
| 102 | 5 | 2026-01-20 | 250 |
| 103 | 6 | 2026-01-08 | 300 |

The inner `WHERE status = 'completed'` sets the input for numbering. The three customers have two, two and one eligible orders.

In SQLite, `WHERE` cannot use a window result from the same SELECT. Once the CTE exposes `rn` as a column, the outer query can keep number 1.

Run Q4 in `steps.sql` to identify the three survivors among the five rows.

<!-- lecture-page -->

## When the outer query checks the status

```sql
WITH ranked AS (
    SELECT customer_id, order_id, status,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
)
SELECT customer_id, order_id FROM ranked
WHERE rn = 1 AND status = 'completed'
ORDER BY customer_id;
```

| customer_id | order_id |
| ---: | ---: |
| 102 | 5 |
| 103 | 6 |

Customer 101’s order 4 is cancelled and order 2 already has `rn = 2`. Neither qualifies, so 101 disappears.

<!-- lecture-page -->

## What if two orders share the latest date?

```sql
SELECT order_id, order_date,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_date DESC, order_id DESC
       ) AS rn,
       RANK() OVER (
           PARTITION BY customer_id ORDER BY order_date DESC
       ) AS date_rank
FROM date_ties
ORDER BY rn;
```

| order_id | order_date | rn | date_rank |
| ---: | --- | ---: | ---: |
| 11 | 2026-01-20 | 1 | 1 |
| 10 | 2026-01-20 | 2 | 1 |
| 12 | 2026-01-10 | 3 | 3 |

All three rows in `date_ties` belong to customer 101. Check the date of the highest ID, 12.

<!-- lecture-page -->

## Can RANK also select a single order?

| order_id | order_date | rn | date_rank |
| ---: | --- | ---: | ---: |
| 11 | 2026-01-20 | 1 | 1 |
| 10 | 2026-01-20 | 2 | 1 |
| 12 | 2026-01-10 | 3 | 3 |

`rn = 1` picks order 11. Order 12 has a higher ID but came ten days earlier. `date_rank = 1` keeps both orders on January 20.

With a unique order ID after the date, `RANK()` also gives one first place. `ROW_NUMBER()` assigns first place to one row per partition. The date alone cannot determine which tied row gets it.

<!-- lecture-page -->

## Review 1 and 2 · Row counts and function choice

**1.** Use all of `orders`, including cancellations. How many rows does each query return and what does one row represent?

```sql
SELECT customer_id, AVG(amount) AS avg_amount
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

```sql
SELECT customer_id, amount,
       AVG(amount) OVER (PARTITION BY customer_id) AS avg_amount
FROM orders
ORDER BY customer_id, order_id;
```

**2.** Choose `ROW_NUMBER()`, `RANK()` or `DENSE_RANK()` for exactly one latest order per customer. How will you break ties?

<!-- lecture-page -->

## Review answers 1 and 2 · Three customers, six orders

| customer_id | avg_amount |
| ---: | ---: |
| 101 | 116.67 |
| 102 | 200 |
| 103 | 300 |

Each row above represents one customer. The second query returns six order rows. All three orders for customer 101 show 116.67.

For question 2, use `ROW_NUMBER()` with date and ID both descending. With the date alone, either ranking function can give several orders first place.

<!-- lecture-page -->

## Review 3 and 4 · Predict ranks and write a query

**3.** In `peers`, R&D employees A, B, C and D earn 120, 100, 100 and 90. Predict their four `RANK()` values in descending salary order.

**4.** Use a CTE and `ROW_NUMBER()` on `review_orders` below. Return customer ID, order ID, date and amount for each customer’s latest completed order. Higher IDs win ties.

| order_id | customer_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 10 | 101 | 2026-01-10 | 100 | completed |
| 11 | 101 | 2026-01-20 | 200 | completed |
| 12 | 101 | 2026-01-20 | 300 | completed |

<!-- lecture-page -->

## Review answer 3 · The fourth employee’s rank

```sql
SELECT employee, salary,
       RANK() OVER (
           PARTITION BY department ORDER BY salary DESC
       ) AS rnk
FROM peers
ORDER BY employee;
```

| employee | salary | rnk |
| --- | ---: | ---: |
| A | 120 | 1 |
| B | 100 | 2 |
| C | 100 | 2 |
| D | 90 | 4 |

B and C tie for second. Three people earn more than D, putting D fourth. There are three pay levels at 120, 100 and 90.

<!-- lecture-page -->

## Review answer 4 · The key after the date

```sql
WITH ranked_orders AS (
    SELECT customer_id, order_id, order_date, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM review_orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount
FROM ranked_orders WHERE rn = 1
ORDER BY customer_id;
```

| customer_id | order_id | order_date | amount |
| ---: | ---: | --- | ---: |
| 101 | 12 | 2026-01-20 | 300 |

Order 12 beats order 11 on January 20. Changing the amounts would leave this choice unchanged.

<!-- lecture-page -->

## Which rows enter a running total?

Take customer 101’s three completed orders from `ledger` in time order. Update the total after each order.

| Order ID | Amount | Values included | Running total |
| ---: | ---: | --- | ---: |
| 21 | 100 | 100 | 100 |
| 22 | 200 | 100 + 200 | 300 |
| 24 | 50 | 100 + 200 + 50 | 350 |

The frame is the set of rows used for the current sum. In a `ROWS` frame, `UNBOUNDED PRECEDING` starts at the customer’s first row and `CURRENT ROW` ends at this order.

<!-- lecture-page -->

## Problem 5 · Running amount per customer

Show customer ID, order ID, date, amount and cumulative amount from the first completed order through the current one. Use completed orders in ascending date and ID order per customer.

```sql
SELECT customer_id, order_id, order_date, amount,
       SUM(amount) OVER (
           PARTITION BY customer_id
           ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS cumulative_amount
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

`ROWS` measures the frame in ordered rows. In `orders` the amount of 50 belongs to a cancelled order.

<!-- lecture-page -->

## Solution 5 · When the customer changes

| customer_id | order_id | order_date | amount | cumulative_amount |
| ---: | ---: | --- | ---: | ---: |
| 101 | 1 | 2026-01-03 | 100 | 100 |
| 101 | 2 | 2026-01-10 | 200 | 300 |
| 102 | 3 | 2026-01-05 | 150 | 150 |
| 102 | 5 | 2026-01-20 | 250 | 400 |
| 103 | 6 | 2026-01-08 | 300 | 300 |

Customer 101 finishes at 100 + 200 = 300. Customer 102 starts at 150 and ends at 400.

The final totals of 300, 400 and 300 sum to 1,000. This matches the five original amounts counted once each.

<!-- lecture-page -->

## When two orders share a running total

```sql
SELECT order_id, order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS through_date,
       SUM(amount) OVER (
           ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS through_row
FROM review_orders
WHERE customer_id = 101 AND status = 'completed'
ORDER BY order_date, order_id;
```

| order_id | order_date | amount | through_date | through_row |
| ---: | --- | ---: | ---: | ---: |
| 10 | 2026-01-10 | 100 | 100 | 100 |
| 11 | 2026-01-20 | 200 | 600 | 300 |
| 12 | 2026-01-20 | 300 | 600 | 600 |

At order 11 the totals are 600 and 300. When does order 12 enter each sum?

<!-- lecture-page -->

## Cumulative by date or by order?

| order_id | order_date | amount | through_date | through_row |
| ---: | --- | ---: | ---: | ---: |
| 10 | 2026-01-10 | 100 | 100 | 100 |
| 11 | 2026-01-20 | 200 | 600 | 300 |
| 12 | 2026-01-20 | 300 | 600 | 600 |

For ordered `SUM`, SQLite defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Sorting by date alone includes both January 20 rows together.

Ordering by date and ID makes the sequence unique. `ROWS` then gives 300 followed by 600. The default frame also works with this unique key. `ROWS` alone cannot settle a date tie.

<!-- lecture-page -->

## Problem 6 · The previous completed amount

Beside the customer ID, order ID, date and amount of each completed order, show the previous completed amount for that customer. Use ascending date and ID order and return NULL for the first.

```sql
SELECT customer_id, order_id, order_date, amount,
       LAG(amount) OVER (
           PARTITION BY customer_id
           ORDER BY order_date, order_id
       ) AS previous_amount
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

`LAG(amount)` reads one row back in the partition. SQLite’s `LAG` ignores frame boundaries.

<!-- lecture-page -->

## Solution 6 · Where the previous row comes from

| customer_id | order_id | order_date | amount | previous_amount |
| ---: | ---: | --- | ---: | --- |
| 101 | 1 | 2026-01-03 | 100 | NULL |
| 101 | 2 | 2026-01-10 | 200 | 100 |
| 102 | 3 | 2026-01-05 | 150 | NULL |
| 102 | 5 | 2026-01-20 | 250 | 150 |
| 103 | 6 | 2026-01-08 | 300 | NULL |

Order 2 appears just above order 3, but belongs to a different customer. Order 3 has `NULL` for the previous amount. Order 5 looks back to order 3 and gets 150.

Descending order puts newer orders first. Check direction before interpreting the sign of a change.

<!-- lecture-page -->

## Problem 7 · Running total and change since last order

For each completed order, return customer ID, order ID, date, amount, running total, previous completed amount and change. Within each customer, sort by date then ID ascending. Subtract the previous amount from the current amount. Leave the first previous amount and change NULL.

| Output column | Second order of customer 101 |
| --- | ---: |
| `amount` | 200 |
| `cumulative_amount` | 300 |
| `previous_amount` | 100 |
| `amount_change` | 100 |

<!-- lecture-page -->

## Solution 7 · Use the same order twice

```sql
WITH history AS (
    SELECT customer_id, order_id, order_date, amount,
           SUM(amount) OVER (
               PARTITION BY customer_id
               ORDER BY order_date, order_id
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS cumulative_amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS previous_amount
    FROM orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount,
       cumulative_amount, previous_amount,
       amount - previous_amount AS amount_change
FROM history
ORDER BY customer_id, order_date, order_id;
```

<!-- lecture-page -->

## Check 7 · A change in totals or a change in amounts?

| customer_id | order_id | order_date | amount | cumulative_amount | previous_amount | amount_change |
| ---: | ---: | --- | ---: | ---: | --- | --- |
| 101 | 1 | 2026-01-03 | 100 | 100 | NULL | NULL |
| 101 | 2 | 2026-01-10 | 200 | 300 | 100 | 100 |
| 102 | 3 | 2026-01-05 | 150 | 150 | NULL | NULL |
| 102 | 5 | 2026-01-20 | 250 | 400 | 150 | 100 |
| 103 | 6 | 2026-01-08 | 300 | 300 | NULL | NULL |

Customer 102’s running total grows from 150 to 400. The increase of 250 is the current order. The change in order size is 250 − 150 = 100.

The CTE lets us write `amount - previous_amount` without repeating `LAG`. Without a predecessor, the result is `NULL`.

<!-- lecture-page -->

## Problem 8 · Two places per department

Select the two highest earners in each department, preferring lower employee IDs on ties. Return department, name, salary and position.

```sql
WITH ranked AS (
    SELECT employee_id, name, department, salary,
           ROW_NUMBER() OVER (
               PARTITION BY department ORDER BY salary DESC, employee_id
           ) AS position
    FROM payroll
)
SELECT department, name, salary, position
FROM ranked
WHERE position <= 2
ORDER BY department, salary DESC, employee_id;
```

Bob takes the second Engineering place because his ID is 2.

<!-- lecture-page -->

## Problem 9 · Include everyone tied for second

Return everyone ranked first or second in each department by salary. Two people tied for first put the next in third. Show department, name, salary and rank.

```sql
WITH ranked AS (
    SELECT employee_id, name, department, salary,
           RANK() OVER (
               PARTITION BY department ORDER BY salary DESC
           ) AS position
    FROM payroll
)
SELECT department, name, salary, position
FROM ranked
WHERE position <= 2
ORDER BY department, salary DESC, employee_id;
```

Carol now qualifies in Engineering. In Finance, two people already share first place.

<!-- lecture-page -->

## Problem 10 · The two highest distinct salaries

Find every employee earning one of the two highest distinct salaries in their department. Return department, name, salary and the rank of that pay level.

```sql
WITH ranked AS (
    SELECT employee_id, name, department, salary,
           DENSE_RANK() OVER (
               PARTITION BY department ORDER BY salary DESC
           ) AS position
    FROM payroll
)
SELECT department, name, salary, position
FROM ranked
WHERE position <= 2
ORDER BY department, salary DESC, employee_id;
```

Finance has just two salaries, 110,000 and 80,000. Grace now qualifies too.

<!-- lecture-page -->

## Solutions 8–10 · Three meanings of top two

| Rule | Engineering | Finance | People |
| --- | --- | --- | ---: |
| `ROW_NUMBER()` | Alice, Bob | Emma, Frank | 4 |
| `RANK()` | Alice, Bob, Carol | Emma, Frank | 5 |
| `DENSE_RANK()` | Alice, Bob, Carol | Emma, Frank, Grace | 6 |

All three use `position <= 2`. Choose the query according to whether you need two people, everyone in the first two places or everyone at the top two pay levels.

Problem 8 uses employee ID to resolve ties. Problems 9 and 10 use it only to order the displayed rows.

<!-- lecture-page -->

## Practice data · Same-day orders and a zero amount

| order_id | customer_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 21 | 101 | 2026-01-03 | 100 | completed |
| 22 | 101 | 2026-01-10 | 200 | completed |
| 23 | 101 | 2026-01-15 | 900 | cancelled |
| 24 | 101 | 2026-01-20 | 50 | completed |
| 25 | 102 | 2026-01-05 | 100 | completed |
| 26 | 102 | 2026-01-20 | 200 | completed |
| 27 | 102 | 2026-01-20 | 150 | completed |
| 28 | 103 | 2026-01-06 | 0 | completed |
| 29 | 103 | 2026-01-12 | 80 | completed |
| 30 | 104 | 2026-01-13 | 120 | cancelled |

This separate `ledger` has two orders on one day, 26 and 27. Order 28 is complete with amount zero.

<!-- lecture-page -->

## Problem 11 · Every order on the last active date

Return all completed orders on each customer’s latest completed order date. Show customer ID, order ID, date and amount.

```sql
WITH ranked AS (
    SELECT customer_id, order_id, order_date, amount,
           RANK() OVER (
               PARTITION BY customer_id ORDER BY order_date DESC
           ) AS date_rank
    FROM ledger
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount
FROM ranked WHERE date_rank = 1
ORDER BY customer_id, order_id;
```

Both orders on the latest date must survive. Ranking by ID as well as date would separate customer 102’s two orders.

<!-- lecture-page -->

## Solution 11 · Three customers and four orders

| customer_id | order_id | order_date | amount |
| ---: | ---: | --- | ---: |
| 101 | 24 | 2026-01-20 | 50 |
| 102 | 26 | 2026-01-20 | 200 |
| 102 | 27 | 2026-01-20 | 150 |
| 103 | 29 | 2026-01-12 | 80 |

Orders 26 and 27 for customer 102 both fall on January 20, so both rank first. Customer 104’s only order, 30, was cancelled.

One row represents a single completed order on the customer’s last active date. Count distinct customer IDs to count customers.

<!-- lecture-page -->

## Problem 12 · A previous order on the same day

For completed orders, show customer, order ID, amount, running total and previous completed amount. Calculate per customer in ascending date and ID order.

```sql
SELECT customer_id, order_id, amount,
       SUM(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total,
       LAG(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
       ) AS prev
FROM ledger
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

Check the order of same-day purchases in both calculations.

<!-- lecture-page -->

## Solution 12 · When the previous amount is zero

| customer_id | order_id | amount | running_total | prev |
| ---: | ---: | ---: | ---: | --- |
| 101 | 21 | 100 | 100 | NULL |
| 101 | 22 | 200 | 300 | 100 |
| 101 | 24 | 50 | 350 | 200 |
| 102 | 25 | 100 | 100 | NULL |
| 102 | 26 | 200 | 300 | 100 |
| 102 | 27 | 150 | 450 | 200 |
| 103 | 28 | 0 | 0 | NULL |
| 103 | 29 | 80 | 80 | 0 |

Order 29 follows a zero amount. Order 28 has no predecessor, so it shows `NULL`. The 450 at order 27 includes both 200 and 150 from that day.

<!-- lecture-page -->

## Problem 13 · A two-order moving average

For each customer, sort completed orders by date then ID. Average the current and previous amounts, using just the first amount at the start. Show customer, order ID, amount and average.

```sql
SELECT customer_id, order_id, amount,
       AVG(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
           ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
       ) AS recent_avg
FROM ledger
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

`1 PRECEDING` means one row back, even when the previous order was ten days ago.

<!-- lecture-page -->

## Solution 13 · Which order leaves the frame?

| customer_id | order_id | amount | recent_avg |
| ---: | ---: | ---: | ---: |
| 101 | 21 | 100 | 100 |
| 101 | 22 | 200 | 150 |
| 101 | 24 | 50 | 125 |
| 102 | 25 | 100 | 100 |
| 102 | 26 | 200 | 150 |
| 102 | 27 | 150 | 175 |
| 103 | 28 | 0 | 0 |
| 103 | 29 | 80 | 40 |

At order 24, order 21 drops out, leaving (200 + 50) ÷ 2 = 125. At order 29, zero counts as a value, giving (0 + 80) ÷ 2 = 40.

<!-- lecture-page -->

## Problem 14 · Find decreases

Keep only completed orders smaller than the preceding completed order. Compare by date and ID per customer. Show customer, order ID, amount, previous amount and change.

```sql
WITH compared AS (
    SELECT customer_id, order_id, order_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS prev
    FROM ledger
    WHERE status = 'completed'
)
SELECT customer_id, order_id, amount, prev, amount - prev AS change
FROM compared
WHERE amount < prev
ORDER BY customer_id, order_date, order_id;
```

<!-- lecture-page -->

## Solution 14 · Comparing across a cancelled order

| customer_id | order_id | amount | prev | change |
| ---: | ---: | ---: | ---: | ---: |
| 101 | 24 | 50 | 200 | -150 |
| 102 | 27 | 150 | 200 | -50 |

Customer 101 cancelled order 23. Order 24 therefore looks back to order 22 and the change is 50 − 200 = −150.

Orders 26 and 27 for customer 102 share a date. In ID order the change is 150 − 200 = −50. For a first order, `amount < prev` evaluates to `NULL` and the row drops out.

<!-- lecture-page -->

## Problem 15 · A latest-order summary

For each customer with completed orders, show the latest completed order ID and amount, total completed amount, previous amount and change. A higher ID is later on the same date.

Customer 102 ordered 100, 200 and 150 in sequence. The report needs a single row, but the calculations need all three.

| Calculation | Direction | Check |
| --- | --- | --- |
| Latest order | Newest first | ID 27 |
| Running total | Oldest first | 450 |
| Previous amount | Oldest first | 200 |

<!-- lecture-page -->

## Solution 15 · Keep one row at the end

```sql
WITH history AS (
    SELECT customer_id, order_id, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn,
           SUM(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS total,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS prev
    FROM ledger WHERE status = 'completed'
)
SELECT customer_id, order_id, amount, total, prev, amount - prev AS change
FROM history
WHERE rn = 1
ORDER BY customer_id;
```

<!-- lecture-page -->

## Check 15 · Sum the final balances

| customer_id | order_id | amount | total | prev | change |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 101 | 24 | 50 | 350 | 200 | -150 |
| 102 | 27 | 150 | 450 | 200 | -50 |
| 103 | 29 | 80 | 80 | 0 | 80 |

The totals at orders 24, 27 and 29 add up to 350 + 450 + 80 = 880. This equals all eight completed amounts in `ledger`.

Selecting the latest row before `LAG` leaves one order per customer and loses every predecessor. Inspect all eight rows in Q15 of `steps.sql`.

<!-- lecture-page -->

## Problem 16 · Total on the previous active date

For each customer and date with completed orders, show customer ID, date, daily total and total on the previous date with completed orders. Skip dates with no completed orders.

```sql
WITH daily AS (
    SELECT customer_id, order_date, SUM(amount) AS day_total
    FROM ledger
    WHERE status = 'completed'
    GROUP BY customer_id, order_date
)
SELECT customer_id, order_date, day_total,
       LAG(day_total) OVER (
           PARTITION BY customer_id ORDER BY order_date
       ) AS prev_day_total
FROM daily
ORDER BY customer_id, order_date;
```

<!-- lecture-page -->

## Solution 16 · Previous order or previous active date?

| customer_id | order_date | day_total | prev_day_total |
| ---: | --- | ---: | --- |
| 101 | 2026-01-03 | 100 | NULL |
| 101 | 2026-01-10 | 200 | 100 |
| 101 | 2026-01-20 | 50 | 200 |
| 102 | 2026-01-05 | 100 | NULL |
| 102 | 2026-01-20 | 350 | 100 |
| 103 | 2026-01-06 | 0 | NULL |
| 103 | 2026-01-12 | 80 | 0 |

For customer 102, January 20 totals 200 + 150 = 350. The previous active date is January 5 with 100. Grouping first makes a step back one active date.

<!-- lecture-page -->

## Plant log · Mass readings by tank

| reading_id | tank | recorded_at | mass_kg | valid |
| ---: | --- | --- | ---: | ---: |
| 701 | T1 | 2026-01-20 09:00 | 500 | 1 |
| 702 | T1 | 2026-01-20 09:15 | 515 | 1 |
| 703 | T1 | 2026-01-20 09:15 | 512 | 1 |
| 704 | T1 | 2026-01-20 09:30 | 999 | 0 |
| 705 | T2 | 2026-01-20 09:05 | 310 | 1 |
| 706 | T2 | 2026-01-20 09:25 | 330 | 1 |
| 707 | T3 | 2026-01-20 09:20 | 710 | 0 |

All timestamps use UTC at minute precision. Only `valid = 1` qualifies. The plant uses the higher reading ID as the later record when times tie.

<!-- lecture-page -->

## Problem 17 · Valid readings in time order

Show tank, reading ID, UTC time, mass and previous valid mass for each valid reading. Within each tank, sort by time and then by ascending reading ID.

```sql
SELECT tank, reading_id, recorded_at, mass_kg,
       LAG(mass_kg) OVER (
           PARTITION BY tank ORDER BY recorded_at, reading_id
       ) AS prev_kg
FROM readings
WHERE valid = 1
ORDER BY tank, recorded_at, reading_id;
```

Minute precision cannot establish the physical order of two readings within a minute. Here the agreed ID rule determines the sequence.

<!-- lecture-page -->

## Solution 17 · The reading before 703

| tank | reading_id | recorded_at | mass_kg | prev_kg |
| --- | ---: | --- | ---: | --- |
| T1 | 701 | 2026-01-20 09:00 | 500 | NULL |
| T1 | 702 | 2026-01-20 09:15 | 515 | 500 |
| T1 | 703 | 2026-01-20 09:15 | 512 | 515 |
| T2 | 705 | 2026-01-20 09:05 | 310 | NULL |
| T2 | 706 | 2026-01-20 09:25 | 330 | 310 |

In T1, reading 702 precedes 703 at the same timestamp. The change is 512 − 515 = −3 kg. The 09:30 reading failed validation.

T2 begins with `NULL` for the previous mass. T3 has no valid readings.

<!-- lecture-page -->

## Problem 18 · The shift report

For each tank with valid readings, select its latest valid record. Show tank, ID, UTC time, mass, previous valid mass and change in kg. Break time ties by treating higher IDs as later.

Pick the two rows to retain from the five valid readings. What information would be lost if you kept just one row per tank before looking back?

| Tank | Valid sequence | Last two masses (kg) |
| --- | --- | --- |
| T1 | 701 → 702 → 703 | 515 → 512 |
| T2 | 705 → 706 | 310 → 330 |

<!-- lecture-page -->

## Solution 18 · Look back and select the latest

```sql
WITH measured AS (
    SELECT tank, reading_id, recorded_at, mass_kg,
           LAG(mass_kg) OVER (
               PARTITION BY tank ORDER BY recorded_at, reading_id
           ) AS prev_kg,
           ROW_NUMBER() OVER (
               PARTITION BY tank
               ORDER BY recorded_at DESC, reading_id DESC
           ) AS rn
    FROM readings
    WHERE valid = 1
)
SELECT tank, reading_id, recorded_at, mass_kg, prev_kg,
       mass_kg - prev_kg AS change_kg
FROM measured WHERE rn = 1
ORDER BY tank;
```

<!-- lecture-page -->

## Check 18 · Two rows for handover

| tank | reading_id | recorded_at | mass_kg | prev_kg | change_kg |
| --- | ---: | --- | ---: | ---: | ---: |
| T1 | 703 | 2026-01-20 09:15 | 512 | 515 | -3 |
| T2 | 706 | 2026-01-20 09:25 | 330 | 310 | 20 |

Report 512 kg at reading 703 for T1, down 3 kg. For T2 report 330 kg at reading 706, up 20 kg.

These are mass differences. Both T1 timestamps fall in the same recorded minute, so the data cannot establish a rate in kg per minute.

<!-- lecture-page -->

## Problem 19 · A tank without valid readings

For every tank in the log, show the latest valid reading ID and mass. Prefer the higher ID on ties. Leave both values NULL when there is no valid reading.

```sql
WITH tanks AS (
    SELECT DISTINCT tank FROM readings
), ranked AS (
    SELECT tank, reading_id, mass_kg,
           ROW_NUMBER() OVER (
               PARTITION BY tank
               ORDER BY recorded_at DESC, reading_id DESC
           ) AS rn
    FROM readings
    WHERE valid = 1
)
SELECT t.tank, r.reading_id, r.mass_kg
FROM tanks t
LEFT JOIN ranked r ON r.tank = t.tank AND r.rn = 1
ORDER BY t.tank;
```

<!-- lecture-page -->

## Solution 19 · Why T3 remains

| tank | reading_id | mass_kg |
| --- | ---: | ---: |
| T1 | 703 | 512 |
| T2 | 706 | 330 |
| T3 | NULL | NULL |

`tanks` includes T3 even though its only reading is invalid. With `rn = 1` in `ON`, the `LEFT JOIN` retains T3. Moving that test to the outer `WHERE` would remove it.

A tank with no entries at all requires a separate equipment register. The log cannot identify it.

<!-- lecture-page -->

## Four checks for a new data set

| Question | Test |
| --- | --- |
| Which rows qualify? | Mark the newest row invalid. Does the last valid row survive? |
| What does one row mean? | Add two orders on a date. Do they share one daily total? |
| What happens on ties? | Compare one latest row with all rows on the last date. |
| Which rows enter the sum? | Do final totals add up to all completed amounts? |

Check the first two records for one customer by hand. A previous value becomes available on the second row.

<!-- lecture-page -->

## Exercises and references

Use the [Week 5 exercises and SQLite files](https://sunboogermany.github.io/courses/practical-sql/week-05-practice/) to write your own queries and open the worked solutions.

- [SQLite · Window Functions](https://www.sqlite.org/windowfunctions.html) covers ranking, `LAG` and the default frame.
- [SQLite · SELECT](https://www.sqlite.org/lang_select.html) explains how `ORDER BY` handles ties across all sort keys.
- [SQLite · The WITH Clause](https://www.sqlite.org/lang_with.html) describes how to define and query a CTE.
- [SQLite · Date And Time Functions](https://www.sqlite.org/lang_datefunc.html) lists supported time formats and explains UTC conversion.

<!-- ko -->

## 인수인계표에 어떤 측정값을 적을까?

교대 시점에 탱크 T1의 마지막 유효 질량과 직전 유효 측정 대비 변화량을 기록해야 합니다. 09시 15분에는 측정값이 두 개 있습니다.

| 기록 번호 | 시각(UTC) | 질량(kg) | 판정 |
| ---: | --- | ---: | --- |
| 701 | 09:00 | 500 | 유효 |
| 702 | 09:15 | 515 | 유효 |
| 703 | 09:15 | 512 | 유효 |
| 704 | 09:30 | 999 | 무효 |

이 설비에서는 시각이 같으면 번호가 큰 기록을 나중 값으로 봅니다. 평균과 순위를 계산하는 법을 익힌 뒤 이 기록으로 돌아옵니다.

<!-- lecture-page -->

## 직원 한 명의 급여를 부서 평균과 비교하려면

`employees`의 한 행은 직원 한 명입니다. Alice가 부서 평균보다 얼마나 더 받는지 알려면 개인 급여와 부서 평균이 모두 필요합니다.

| employee_id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | Engineering | 120000 |
| 2 | Bob | Engineering | 100000 |
| 3 | Carol | Engineering | 90000 |
| 4 | David | Finance | 110000 |
| 5 | Emma | Finance | 80000 |

Engineering의 급여 합계는 310,000입니다. 세 명의 평균은 103,333.33이고 Alice의 급여는 평균보다 약 16,666.67 높습니다.

<!-- lecture-page -->

## 부서당 한 행을 만드는 GROUP BY

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY department;
```

| department | avg_salary |
| --- | ---: |
| Engineering | 103333.33 |
| Finance | 95000 |

Finance의 평균은 (110,000 + 80,000) ÷ 2 = 95,000입니다. 결과에는 두 부서가 한 번씩 나옵니다.

`GROUP BY`에 직원 번호까지 넣으면 각 그룹에 직원이 한 명씩 들어갑니다. 그때의 평균은 그 직원의 급여와 같습니다.

<!-- lecture-page -->

## 부서 평균을 직원마다 표시하는 OVER

```sql
SELECT name, department, salary,
       AVG(salary) OVER (PARTITION BY department) AS dept_avg_salary
FROM employees
ORDER BY employee_id;
```

| name | department | salary | dept_avg_salary |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 103333.33 |
| Bob | Engineering | 100000 | 103333.33 |
| Carol | Engineering | 90000 | 103333.33 |
| David | Finance | 110000 | 95000 |
| Emma | Finance | 80000 | 95000 |

윈도 함수는 각 행을 유지하면서 관련 행을 참조해 값을 계산합니다. 여기서는 `PARTITION BY department`가 같은 부서 직원을 한 묶음으로 정합니다.

<!-- lecture-page -->

## 괄호가 비어 있으면 누가 평균에 들어갈까?

```sql
SELECT name, salary,
       AVG(salary) OVER () AS company_avg,
       AVG(salary) OVER (PARTITION BY department) AS dept_avg
FROM employees
ORDER BY employee_id;
```

| name | salary | company_avg | dept_avg |
| --- | ---: | ---: | ---: |
| Alice | 120000 | 100000 | 103333.33 |
| Bob | 100000 | 100000 | 103333.33 |
| Carol | 90000 | 100000 | 103333.33 |
| David | 110000 | 100000 | 95000 |
| Emma | 80000 | 100000 | 95000 |

`OVER ()`는 입력 다섯 행 전체를 한 묶음으로 봅니다. Bob의 급여는 전사 평균과 같고 부서 평균보다 약 3,333.33 낮습니다.

<!-- lecture-page -->

## 주문 한 건에 붙일 평균의 범위

| order_id | customer_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | 2026-01-03 | 100 | completed |
| 2 | 101 | 2026-01-10 | 200 | completed |
| 3 | 102 | 2026-01-05 | 150 | completed |
| 4 | 101 | 2026-01-15 | 50 | cancelled |
| 5 | 102 | 2026-01-20 | 250 | completed |
| 6 | 103 | 2026-01-08 | 300 | completed |

`orders`의 날짜는 같은 영업일 기준으로 기록한 `YYYY-MM-DD` 형식입니다. 시각은 없습니다. 날짜가 같으면 주문 번호가 클수록 나중 주문으로 봅니다.

고객 101의 세 주문 중 4번은 취소됐습니다. 완료 주문의 평균을 손으로 먼저 구해 보세요.

<!-- lecture-page -->

## 문제 1 · 완료 주문별 고객 평균

완료 주문마다 주문 번호, 고객 번호, 금액, 고객별 완료 주문 평균을 출력하세요. 고객 번호, 주문 번호 순으로 오름차순 정렬하세요.

```sql
SELECT order_id, customer_id, amount,
       AVG(amount) OVER (PARTITION BY customer_id)
           AS customer_avg_amount
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_id;
```

`WHERE`를 통과한 다섯 건이 평균 계산에 들어갑니다. `ORDER BY`에서 방향을 생략하면 오름차순입니다. 두 정렬 열은 쉼표로 구분합니다.

`FROM orders o`처럼 별칭을 쓰면 `ORDER BY o.customer_id, o.order_id`로 적습니다. 별칭과 열 이름은 마침표로 잇습니다.

<!-- lecture-page -->

## 문제 1 풀이 · 평균이 두 번 나오는 이유

| order_id | customer_id | amount | customer_avg_amount |
| ---: | ---: | ---: | ---: |
| 1 | 101 | 100 | 150 |
| 2 | 101 | 200 | 150 |
| 3 | 102 | 150 | 200 |
| 5 | 102 | 250 | 200 |
| 6 | 103 | 300 | 300 |

고객 101의 평균은 (100 + 200) ÷ 2 = 150입니다. 두 주문이 각각 한 행을 차지하므로 150이 두 번 표시됩니다.

고객 103은 완료 주문이 하나입니다. 그 주문의 금액 300이 곧 평균입니다.

<!-- lecture-page -->

## 먼저 평균을 내고 취소 행을 숨기면

```sql
WITH all_orders AS (
    SELECT order_id, customer_id, amount, status,
           AVG(amount) OVER (PARTITION BY customer_id) AS avg_amount
    FROM orders
)
SELECT order_id, amount, avg_amount
FROM all_orders
WHERE status = 'completed' AND customer_id = 101
ORDER BY order_id;
```

| order_id | amount | avg_amount |
| ---: | ---: | ---: |
| 1 | 100 | 116.67 |
| 2 | 200 | 116.67 |

안쪽에서 이미 (100 + 200 + 50) ÷ 3을 계산했습니다. 바깥에서 취소 행을 빼도 50이 평균에 남습니다.

<!-- lecture-page -->

## 두 ORDER BY가 정하는 순서

```sql
SELECT customer_id, order_id, order_date,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_date DESC, order_id DESC
       ) AS rn
FROM orders
ORDER BY customer_id, order_date, order_id;
```

`OVER` 안의 정렬은 고객별로 새 주문부터 번호를 매깁니다. 맨 아래 정렬은 결과를 고객별로 오래된 주문부터 보여 줍니다.

이번에는 취소 주문도 포함합니다. 101번 고객의 첫 출력 행에 표시될 번호를 예측해 보세요.

<!-- lecture-page -->

## 첫 번째로 보이는 행의 번호가 3인 이유

| customer_id | order_id | order_date | rn |
| ---: | ---: | --- | ---: |
| 101 | 1 | 2026-01-03 | 3 |
| 101 | 2 | 2026-01-10 | 2 |
| 101 | 4 | 2026-01-15 | 1 |
| 102 | 3 | 2026-01-05 | 2 |
| 102 | 5 | 2026-01-20 | 1 |
| 103 | 6 | 2026-01-08 | 1 |

고객 101의 최신 주문은 4번이므로 `rn = 1`입니다. 오래된 1번이 화면 맨 위에 오더라도 번호는 3으로 유지됩니다.

고객이 102로 바뀌면 새로 번호를 매깁니다. 고객 번호를 정렬 열로만 쓰면 번호가 다시 시작되지 않습니다.

<!-- lecture-page -->

## 문제 2 · 고객별 최신 주문부터 번호 매기기

완료 주문의 번호, 고객, 날짜, 금액과 고객별 최신순 일련번호를 출력하세요. 날짜가 같으면 큰 주문 번호가 먼저입니다. 고객별로 최신순으로 보여 주세요.

```sql
SELECT order_id, customer_id, order_date, amount,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_date DESC, order_id DESC
       ) AS order_rank
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_date DESC, order_id DESC;
```

`PARTITION BY`와 `ORDER BY` 사이에는 쉼표를 쓰지 않습니다. 세미콜론은 문장 맨 끝에 둡니다.

<!-- lecture-page -->

## 문제 2 풀이 · 고객 101의 최신 완료 주문

| order_id | customer_id | order_date | amount | order_rank |
| ---: | ---: | --- | ---: | ---: |
| 2 | 101 | 2026-01-10 | 200 | 1 |
| 1 | 101 | 2026-01-03 | 100 | 2 |
| 5 | 102 | 2026-01-20 | 250 | 1 |
| 3 | 102 | 2026-01-05 | 150 | 2 |
| 6 | 103 | 2026-01-08 | 300 | 1 |

4번을 제외하고 번호를 매겼으므로 고객 101의 2번 주문이 1위입니다. 고객 102의 5번, 고객 103의 6번도 1위입니다.

`order_date DESC, order_id DESC`에서는 날짜를 먼저 비교합니다. 날짜가 같을 때만 두 번째 열이 순서를 정합니다.

한 창 안에서는 `ORDER BY`를 한 번만 쓰고 정렬 열마다 방향을 지정합니다. `ORDER BY order_date, order_id DESC`라면 날짜는 오름차순입니다.

<!-- lecture-page -->

## 급여가 같은 두 사람은 몇 위일까?

| employee_id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | Engineering | 120000 |
| 2 | Bob | Engineering | 100000 |
| 3 | Carol | Engineering | 100000 |
| 4 | David | Engineering | 90000 |
| 5 | Emma | Finance | 110000 |
| 6 | Frank | Finance | 110000 |
| 7 | Grace | Finance | 80000 |

이제 동점이 있는 별도 급여표 `payroll`을 씁니다. Engineering에서는 Bob과 Carol이 2위로 같고, Finance에서는 Emma와 Frank가 공동 1위입니다.

<!-- lecture-page -->

## 순번, 공동 순위, 급여 수준의 순서

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC, employee_id) AS rn,
       RANK() OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM payroll
WHERE department = 'Engineering'
ORDER BY salary DESC, employee_id;
```

| name | salary | rn | rnk | dense_rnk |
| --- | ---: | ---: | ---: | ---: |
| Alice | 120000 | 1 | 1 | 1 |
| Bob | 100000 | 2 | 2 | 2 |
| Carol | 100000 | 3 | 2 | 2 |
| David | 90000 | 4 | 4 | 3 |

David 앞에는 세 명이 있어 `RANK()`는 4입니다. 더 높은 급여는 두 종류라서 `DENSE_RANK()`는 3입니다.

<!-- lecture-page -->

## 문제 3 · 부서별 급여 순위

이름, 부서, 급여와 부서 내 급여 순위를 출력하세요. 동점자는 같은 등수로 두고 그 다음 등수에 동점자 수를 반영하세요. 부서별 급여 내림차순, 동점이면 직원 번호순으로 표시하세요.

```sql
SELECT name, department, salary,
       RANK() OVER (
           PARTITION BY department ORDER BY salary DESC
       ) AS salary_rank
FROM payroll
ORDER BY department, salary DESC, employee_id;
```

`RANK()`는 인자를 받지 않으므로 괄호를 비웁니다. 비교할 값은 `OVER` 안에 씁니다. 직원 번호를 마지막 출력 정렬에만 넣어 급여가 같으면 동점으로 남깁니다.

<!-- lecture-page -->

## 문제 3 풀이 · 공동 1위 다음은 3위

| name | department | salary | salary_rank |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 100000 | 2 |
| Carol | Engineering | 100000 | 2 |
| David | Engineering | 90000 | 4 |
| Emma | Finance | 110000 | 1 |
| Frank | Finance | 110000 | 1 |
| Grace | Finance | 80000 | 3 |

Finance의 Grace보다 급여가 높은 직원은 두 명입니다. 앞선 사람 수에 1을 더하면 3위입니다. `OVER` 안에 직원 번호까지 넣으면 두 사람의 정렬 키가 달라져 공동 1위가 사라집니다.

<!-- lecture-page -->

## 문제 4 · 최신 완료 주문 한 건

완료 주문이 있는 고객마다 가장 최근 완료 주문 한 건의 고객 번호, 주문 번호, 날짜, 금액을 출력하세요. 같은 날에는 큰 주문 번호를 선택하세요.

```sql
WITH ranked_orders AS (
    SELECT customer_id, order_id, order_date, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount
FROM ranked_orders
WHERE rn = 1
ORDER BY customer_id;
```

<!-- lecture-page -->

## 문제 4 풀이 · 두 조건을 어디에 둘까?

| customer_id | order_id | order_date | amount |
| ---: | ---: | --- | ---: |
| 101 | 2 | 2026-01-10 | 200 |
| 102 | 5 | 2026-01-20 | 250 |
| 103 | 6 | 2026-01-08 | 300 |

안쪽 `WHERE status = 'completed'`가 번호를 매길 대상을 정합니다. 고객 101과 102는 두 건씩, 103은 한 건이 남습니다.

SQLite에서 같은 SELECT의 `WHERE`는 윈도 함수 결과를 쓸 수 없습니다. CTE가 만든 열 `rn`을 바깥 쿼리에서 읽고 1인 행을 고릅니다.

`steps.sql`의 Q4를 실행해 다섯 행 중 어떤 세 행이 남는지 확인하세요.

<!-- lecture-page -->

## 취소 여부를 바깥에서 검사하면

```sql
WITH ranked AS (
    SELECT customer_id, order_id, status,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM orders
)
SELECT customer_id, order_id FROM ranked
WHERE rn = 1 AND status = 'completed'
ORDER BY customer_id;
```

| customer_id | order_id |
| ---: | ---: |
| 102 | 5 |
| 103 | 6 |

101의 최신 주문 4번은 취소됐고 완료 주문 2번은 이미 `rn = 2`입니다. 두 조건을 모두 만족하는 행이 없어 101이 빠집니다.

<!-- lecture-page -->

## 최신 날짜에 주문이 두 건이라면

```sql
SELECT order_id, order_date,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_date DESC, order_id DESC
       ) AS rn,
       RANK() OVER (
           PARTITION BY customer_id ORDER BY order_date DESC
       ) AS date_rank
FROM date_ties
ORDER BY rn;
```

| order_id | order_date | rn | date_rank |
| ---: | --- | ---: | ---: |
| 11 | 2026-01-20 | 1 | 1 |
| 10 | 2026-01-20 | 2 | 1 |
| 12 | 2026-01-10 | 3 | 3 |

`date_ties`의 세 행은 모두 고객 101의 주문입니다. 가장 큰 번호 12번의 날짜부터 확인하세요.

<!-- lecture-page -->

## RANK로도 한 건을 고를 수 있을까?

| order_id | order_date | rn | date_rank |
| ---: | --- | ---: | ---: |
| 11 | 2026-01-20 | 1 | 1 |
| 10 | 2026-01-20 | 2 | 1 |
| 12 | 2026-01-10 | 3 | 3 |

`rn = 1`은 11번 한 건을 고릅니다. 12번은 번호가 커도 주문일이 열흘 빠릅니다. `date_rank = 1`은 1월 20일의 10번과 11번을 모두 고릅니다.

`RANK()`도 날짜 뒤에 고유한 주문 번호를 넣으면 1위가 하나입니다. `ROW_NUMBER()`는 고객마다 한 행에만 1을 줍니다. 날짜만 정렬하면 어느 행이 1이 될지 보장할 수 없습니다.

<!-- lecture-page -->

## 복습 1·2 · 행 수와 함수 선택

**1.** 취소 주문을 포함한 `orders`를 사용합니다. 아래 두 결과는 각각 몇 행이며 한 행은 무엇을 뜻할까요?

```sql
SELECT customer_id, AVG(amount) AS avg_amount
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

```sql
SELECT customer_id, amount,
       AVG(amount) OVER (PARTITION BY customer_id) AS avg_amount
FROM orders
ORDER BY customer_id, order_id;
```

**2.** 고객마다 최신 주문을 딱 한 건 고르려면 `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()` 중 무엇을 쓰겠습니까? 날짜가 같을 때 순서도 정해 보세요.

<!-- lecture-page -->

## 복습 1·2 풀이 · 고객 세 명, 주문 여섯 건

| customer_id | avg_amount |
| ---: | ---: |
| 101 | 116.67 |
| 102 | 200 |
| 103 | 300 |

첫 쿼리의 한 행은 고객 한 명입니다. 두 번째는 주문 한 건이므로 총 여섯 행입니다. 101의 주문 세 건에는 모두 116.67이 표시됩니다.

두 번째 질문에서는 날짜와 주문 번호를 모두 내림차순으로 정렬해 `ROW_NUMBER()`로 번호를 매깁니다. 날짜만 쓰면 두 순위 함수가 같은 날 주문을 모두 1위로 둘 수 있습니다.

<!-- lecture-page -->

## 복습 3·4 · 순위 예측과 쿼리 작성

**3.** `peers`의 R&D 부서에서 A, B, C, D의 급여는 각각 120, 100, 100, 90입니다. 급여 내림차순으로 `RANK()`를 적용한 네 값을 적으세요.

**4.** 아래 `review_orders`에서 CTE와 `ROW_NUMBER()`를 써서 고객별 최신 완료 주문의 고객 번호, 주문 번호, 날짜, 금액을 구하세요. 날짜가 같으면 큰 번호를 고릅니다.

| order_id | customer_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 10 | 101 | 2026-01-10 | 100 | completed |
| 11 | 101 | 2026-01-20 | 200 | completed |
| 12 | 101 | 2026-01-20 | 300 | completed |

<!-- lecture-page -->

## 복습 3 풀이 · 네 번째 직원의 등수

```sql
SELECT employee, salary,
       RANK() OVER (
           PARTITION BY department ORDER BY salary DESC
       ) AS rnk
FROM peers
ORDER BY employee;
```

| employee | salary | rnk |
| --- | ---: | ---: |
| A | 120 | 1 |
| B | 100 | 2 |
| C | 100 | 2 |
| D | 90 | 4 |

B와 C는 공동 2위입니다. D보다 급여가 높은 사람이 세 명이므로 D는 4위입니다. 급여 수준을 세면 120, 100, 90의 세 단계입니다.

<!-- lecture-page -->

## 복습 4 풀이 · 날짜 다음에 비교할 열

```sql
WITH ranked_orders AS (
    SELECT customer_id, order_id, order_date, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn
    FROM review_orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount
FROM ranked_orders WHERE rn = 1
ORDER BY customer_id;
```

| customer_id | order_id | order_date | amount |
| ---: | ---: | --- | ---: |
| 101 | 12 | 2026-01-20 | 300 |

1월 20일의 11번과 12번 중 12번이 남습니다. 금액이 바뀌어도 날짜와 번호가 같으면 선택은 그대로입니다.

<!-- lecture-page -->

## 누적합에 들어가는 행의 범위

`ledger`에서 고객 101의 완료 주문 세 건을 시간순으로 놓습니다. 주문 한 건이 추가될 때마다 합계를 갱신합니다.

| 주문 번호 | 금액 | 더하는 값 | 누적액 |
| ---: | ---: | --- | ---: |
| 21 | 100 | 100 | 100 |
| 22 | 200 | 100 + 200 | 300 |
| 24 | 50 | 100 + 200 + 50 | 350 |

현재 행에서 합산할 범위를 프레임이라고 합니다. `UNBOUNDED PRECEDING`은 고객의 첫 행, `CURRENT ROW`는 여기서 계산 중인 주문 행입니다.

<!-- lecture-page -->

## 문제 5 · 고객별 누적 주문액

완료 주문마다 고객 번호, 주문 번호, 주문일, 금액, 첫 완료 주문부터 현재 주문까지의 누적액을 구하세요. 고객별로 날짜와 주문 번호가 작은 순서로 계산하세요.

```sql
SELECT customer_id, order_id, order_date, amount,
       SUM(amount) OVER (
           PARTITION BY customer_id
           ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS cumulative_amount
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

`ROWS`는 정렬된 행을 기준으로 범위를 셉니다. 앞의 별도 예제와 달리 `orders`의 50은 취소 주문입니다.

<!-- lecture-page -->

## 문제 5 풀이 · 고객이 바뀔 때의 누적액

| customer_id | order_id | order_date | amount | cumulative_amount |
| ---: | ---: | --- | ---: | ---: |
| 101 | 1 | 2026-01-03 | 100 | 100 |
| 101 | 2 | 2026-01-10 | 200 | 300 |
| 102 | 3 | 2026-01-05 | 150 | 150 |
| 102 | 5 | 2026-01-20 | 250 | 400 |
| 103 | 6 | 2026-01-08 | 300 | 300 |

고객 101의 마지막 누적액은 100 + 200 = 300입니다. 102의 첫 행은 150에서 시작해 400으로 끝납니다.

고객별 마지막 값 300, 400, 300의 합은 1,000입니다. 완료 주문 다섯 건의 금액을 한 번씩 합한 값과 같습니다.

<!-- lecture-page -->

## 같은 날 두 주문의 누적액이 같아지는 경우

```sql
SELECT order_id, order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS through_date,
       SUM(amount) OVER (
           ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS through_row
FROM review_orders
WHERE customer_id = 101 AND status = 'completed'
ORDER BY order_date, order_id;
```

| order_id | order_date | amount | through_date | through_row |
| ---: | --- | ---: | ---: | ---: |
| 10 | 2026-01-10 | 100 | 100 | 100 |
| 11 | 2026-01-20 | 200 | 600 | 300 |
| 12 | 2026-01-20 | 300 | 600 | 600 |

11번에서 왼쪽 합계는 600이고 오른쪽은 300입니다. 12번의 금액이 각 합계에 언제 들어가는지 살펴보세요.

<!-- lecture-page -->

## 날짜별 누적과 주문별 누적

| order_id | order_date | amount | through_date | through_row |
| ---: | --- | ---: | ---: | ---: |
| 10 | 2026-01-10 | 100 | 100 | 100 |
| 11 | 2026-01-20 | 200 | 600 | 300 |
| 12 | 2026-01-20 | 300 | 600 | 600 |

SQLite에서 정렬한 `SUM`의 기본 프레임은 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`입니다. 날짜만 정렬하면 1월 20일 두 행이 함께 포함됩니다.

주문 번호로 순서를 확정하고 `ROWS`로 한 행씩 더하면 300 다음에 600입니다. 키가 고유하면 기본 범위로도 이 합계가 나옵니다. 날짜만 둔 채 `ROWS`를 쓰면 어느 주문을 먼저 더할지 불분명합니다.

<!-- lecture-page -->

## 문제 6 · 직전 완료 주문의 금액

각 완료 주문의 고객 번호, 주문 번호, 날짜, 금액 옆에 같은 고객의 직전 완료 주문 금액을 표시하세요. 날짜와 주문 번호순으로 보며 첫 주문에는 NULL을 표시하세요.

```sql
SELECT customer_id, order_id, order_date, amount,
       LAG(amount) OVER (
           PARTITION BY customer_id
           ORDER BY order_date, order_id
       ) AS previous_amount
FROM orders
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

`LAG(amount)`는 같은 묶음의 바로 앞 행에서 금액을 읽습니다. SQLite의 `LAG`는 프레임 경계를 무시합니다.

<!-- lecture-page -->

## 문제 6 풀이 · 고객이 달라지면 직전 행도 달라진다

| customer_id | order_id | order_date | amount | previous_amount |
| ---: | ---: | --- | ---: | --- |
| 101 | 1 | 2026-01-03 | 100 | NULL |
| 101 | 2 | 2026-01-10 | 200 | 100 |
| 102 | 3 | 2026-01-05 | 150 | NULL |
| 102 | 5 | 2026-01-20 | 250 | 150 |
| 103 | 6 | 2026-01-08 | 300 | NULL |

고객 102의 주문 3번 앞에 표시된 2번은 다른 고객의 주문입니다. 그래서 3번의 직전 값은 `NULL`입니다. 5번의 직전 값은 3번의 150입니다.

내림차순으로 바꾸면 더 최근 주문이 앞에 옵니다. 변화량의 부호를 해석할 때 정렬 방향을 확인하세요.

<!-- lecture-page -->

## 문제 7 · 누적액과 직전 대비 증감액

완료 주문마다 고객 번호, 주문 번호, 날짜, 금액, 누적액, 직전 완료 금액, 증감액을 출력하세요. 고객별로 날짜와 주문 번호 오름차순을 따릅니다. 증감액은 현재 금액에서 직전 금액을 뺀 값입니다. 첫 행의 직전 금액과 증감액은 NULL로 두세요.

| 출력 열 | 고객 101의 두 번째 주문 |
| --- | ---: |
| `amount` | 200 |
| `cumulative_amount` | 300 |
| `previous_amount` | 100 |
| `amount_change` | 100 |

<!-- lecture-page -->

## 문제 7 풀이 · 두 계산에 같은 순서 적용하기

```sql
WITH history AS (
    SELECT customer_id, order_id, order_date, amount,
           SUM(amount) OVER (
               PARTITION BY customer_id
               ORDER BY order_date, order_id
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS cumulative_amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS previous_amount
    FROM orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount,
       cumulative_amount, previous_amount,
       amount - previous_amount AS amount_change
FROM history
ORDER BY customer_id, order_date, order_id;
```

<!-- lecture-page -->

## 문제 7 검산 · 누적액 차이와 주문액 차이

| customer_id | order_id | order_date | amount | cumulative_amount | previous_amount | amount_change |
| ---: | ---: | --- | ---: | ---: | --- | --- |
| 101 | 1 | 2026-01-03 | 100 | 100 | NULL | NULL |
| 101 | 2 | 2026-01-10 | 200 | 300 | 100 | 100 |
| 102 | 3 | 2026-01-05 | 150 | 150 | NULL | NULL |
| 102 | 5 | 2026-01-20 | 250 | 400 | 150 | 100 |
| 103 | 6 | 2026-01-08 | 300 | 300 | NULL | NULL |

고객 102의 누적액은 150에서 400으로 늘어납니다. 누적액 차이 250은 이번 주문 금액입니다. 주문 금액의 차이는 250 − 150 = 100입니다.

CTE에서 직전 금액을 구하면 바깥 쿼리에서는 `LAG`를 다시 쓰지 않고 `amount - previous_amount`로 계산할 수 있습니다. 첫 행은 비교 대상이 없으므로 뺄셈 결과도 `NULL`입니다.

<!-- lecture-page -->

## 문제 8 · 부서마다 두 자리만 있다면

부서별로 급여가 높은 두 사람을 뽑으세요. 동점이면 직원 번호가 작은 사람이 먼저입니다. 부서, 이름, 급여, 순번을 출력하세요.

```sql
WITH ranked AS (
    SELECT employee_id, name, department, salary,
           ROW_NUMBER() OVER (
               PARTITION BY department ORDER BY salary DESC, employee_id
           ) AS position
    FROM payroll
)
SELECT department, name, salary, position
FROM ranked
WHERE position <= 2
ORDER BY department, salary DESC, employee_id;
```

Engineering의 두 번째 자리는 직원 번호가 2인 Bob에게 돌아갑니다.

<!-- lecture-page -->

## 문제 9 · 공동 2위까지 포함한다면

부서별 급여 순위가 1위 또는 2위인 직원을 모두 출력하세요. 공동 1위가 두 명이면 그다음은 3위입니다. 부서, 이름, 급여, 순위를 표시하세요.

```sql
WITH ranked AS (
    SELECT employee_id, name, department, salary,
           RANK() OVER (
               PARTITION BY department ORDER BY salary DESC
           ) AS position
    FROM payroll
)
SELECT department, name, salary, position
FROM ranked
WHERE position <= 2
ORDER BY department, salary DESC, employee_id;
```

Engineering에서는 Carol까지 포함됩니다. Finance에서는 두 명이 이미 공동 1위입니다.

<!-- lecture-page -->

## 문제 10 · 서로 다른 급여액 중 상위 두 값

부서마다 서로 다른 급여액 중 가장 높은 두 값에 해당하는 직원을 모두 찾으세요. 부서, 이름, 급여, 급여액 순위를 출력하세요.

```sql
WITH ranked AS (
    SELECT employee_id, name, department, salary,
           DENSE_RANK() OVER (
               PARTITION BY department ORDER BY salary DESC
           ) AS position
    FROM payroll
)
SELECT department, name, salary, position
FROM ranked
WHERE position <= 2
ORDER BY department, salary DESC, employee_id;
```

Finance의 급여는 110,000과 80,000 두 종류라서 Grace도 포함됩니다.

<!-- lecture-page -->

## 문제 8~10 풀이 · 같은 상위 2위 조건의 세 결과

| 기준 | Engineering | Finance | 전체 인원 |
| --- | --- | --- | ---: |
| `ROW_NUMBER()` | Alice, Bob | Emma, Frank | 4 |
| `RANK()` | Alice, Bob, Carol | Emma, Frank | 5 |
| `DENSE_RANK()` | Alice, Bob, Carol | Emma, Frank, Grace | 6 |

세 쿼리 모두 `position <= 2`를 사용합니다. 두 자리만 배정할지, 동점자를 포함할지, 급여액 두 종류를 고를지에 따라 쿼리를 고릅니다.

문제 8에서는 급여가 같을 때 직원 번호로 순서를 정합니다. 문제 9와 10에서는 그 번호를 표시 순서에만 씁니다.

<!-- lecture-page -->

## 응용 실습 · 같은 날 주문과 금액이 0인 주문

| order_id | customer_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 21 | 101 | 2026-01-03 | 100 | completed |
| 22 | 101 | 2026-01-10 | 200 | completed |
| 23 | 101 | 2026-01-15 | 900 | cancelled |
| 24 | 101 | 2026-01-20 | 50 | completed |
| 25 | 102 | 2026-01-05 | 100 | completed |
| 26 | 102 | 2026-01-20 | 200 | completed |
| 27 | 102 | 2026-01-20 | 150 | completed |
| 28 | 103 | 2026-01-06 | 0 | completed |
| 29 | 103 | 2026-01-12 | 80 | completed |
| 30 | 104 | 2026-01-13 | 120 | cancelled |

`ledger`는 별도 사례입니다. 26번과 27번은 같은 날이고, 28번은 금액이 0인 완료 주문입니다.

<!-- lecture-page -->

## 문제 11 · 마지막 주문일의 모든 주문

각 고객의 마지막 완료 주문일에 속하는 완료 주문을 전부 구하세요. 고객 번호, 주문 번호, 날짜와 금액을 표시하세요.

```sql
WITH ranked AS (
    SELECT customer_id, order_id, order_date, amount,
           RANK() OVER (
               PARTITION BY customer_id ORDER BY order_date DESC
           ) AS date_rank
    FROM ledger
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount
FROM ranked WHERE date_rank = 1
ORDER BY customer_id, order_id;
```

날짜가 같은 주문은 모두 남겨야 합니다. `OVER` 안에서 주문 번호까지 비교하면 102의 두 주문이 서로 다른 등수를 받습니다.

<!-- lecture-page -->

## 문제 11 풀이 · 고객 세 명과 주문 네 건

| customer_id | order_id | order_date | amount |
| ---: | ---: | --- | ---: |
| 101 | 24 | 2026-01-20 | 50 |
| 102 | 26 | 2026-01-20 | 200 |
| 102 | 27 | 2026-01-20 | 150 |
| 103 | 29 | 2026-01-12 | 80 |

102의 26번과 27번은 같은 1월 20일이므로 둘 다 1위입니다. 104의 유일한 주문 30번은 취소됐습니다.

결과의 한 행은 마지막 완료 주문일에 발생한 주문 한 건입니다. 이 표에서 고객을 세려면 고객 번호의 중복을 제거해야 합니다.

<!-- lecture-page -->

## 문제 12 · 당일의 직전 주문도 포함하기

완료 주문별로 고객 번호, 주문 번호, 금액, 고객별 누적액과 직전 완료 주문액을 표시하세요. 날짜와 주문 번호 오름차순으로 계산하세요.

```sql
SELECT customer_id, order_id, amount,
       SUM(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total,
       LAG(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
       ) AS prev
FROM ledger
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

두 계산에서 날짜가 같은 주문을 어떤 순서로 처리하는지 확인하세요.

<!-- lecture-page -->

## 문제 12 풀이 · 직전 금액이 0인 경우

| customer_id | order_id | amount | running_total | prev |
| ---: | ---: | ---: | ---: | --- |
| 101 | 21 | 100 | 100 | NULL |
| 101 | 22 | 200 | 300 | 100 |
| 101 | 24 | 50 | 350 | 200 |
| 102 | 25 | 100 | 100 | NULL |
| 102 | 26 | 200 | 300 | 100 |
| 102 | 27 | 150 | 450 | 200 |
| 103 | 28 | 0 | 0 | NULL |
| 103 | 29 | 80 | 80 | 0 |

29번의 직전 금액은 0입니다. 28번에는 앞선 주문이 없어 `NULL`이 표시됩니다. 27번의 누적액 450에는 같은 날의 200과 150이 모두 들어갑니다.

<!-- lecture-page -->

## 문제 13 · 최근 두 주문의 이동평균

고객별로 완료 주문을 날짜와 번호순으로 놓고 현재 주문과 직전 주문의 평균을 구하세요. 첫 주문은 자기 금액만 사용합니다. 고객, 주문 번호, 금액, 평균을 출력하세요.

```sql
SELECT customer_id, order_id, amount,
       AVG(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
           ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
       ) AS recent_avg
FROM ledger
WHERE status = 'completed'
ORDER BY customer_id, order_date, order_id;
```

`1 PRECEDING`은 정렬된 행에서 한 칸 전입니다. 주문 사이에 열흘이 지나도 바로 앞 주문을 씁니다.

<!-- lecture-page -->

## 문제 13 풀이 · 범위에서 빠지는 주문

| customer_id | order_id | amount | recent_avg |
| ---: | ---: | ---: | ---: |
| 101 | 21 | 100 | 100 |
| 101 | 22 | 200 | 150 |
| 101 | 24 | 50 | 125 |
| 102 | 25 | 100 | 100 |
| 102 | 26 | 200 | 150 |
| 102 | 27 | 150 | 175 |
| 103 | 28 | 0 | 0 |
| 103 | 29 | 80 | 40 |

24번에서는 21번이 빠지고 (200 + 50) ÷ 2 = 125가 됩니다. 29번에서는 0도 한 건이므로 (0 + 80) ÷ 2 = 40입니다.

<!-- lecture-page -->

## 문제 14 · 금액이 감소한 주문 찾기

직전 완료 주문보다 금액이 줄어든 주문만 찾으세요. 고객별 날짜와 번호순으로 비교해 고객, 주문 번호, 금액, 직전 금액과 증감액을 출력하세요.

```sql
WITH compared AS (
    SELECT customer_id, order_id, order_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS prev
    FROM ledger
    WHERE status = 'completed'
)
SELECT customer_id, order_id, amount, prev, amount - prev AS change
FROM compared
WHERE amount < prev
ORDER BY customer_id, order_date, order_id;
```

<!-- lecture-page -->

## 문제 14 풀이 · 취소 주문을 건너뛴 비교

| customer_id | order_id | amount | prev | change |
| ---: | ---: | ---: | ---: | ---: |
| 101 | 24 | 50 | 200 | -150 |
| 102 | 27 | 150 | 200 | -50 |

고객 101의 23번은 취소됐습니다. 24번에서 비교할 값은 22번의 200이므로 50 − 200 = −150입니다.

고객 102의 26번과 27번은 같은 날입니다. 번호순으로 비교하면 150 − 200 = −50입니다. 첫 주문의 `amount < prev`는 `NULL`이므로 통과하지 않습니다.

<!-- lecture-page -->

## 문제 15 · 고객별 최신 주문 요약

완료 주문이 있는 고객별로 최신 주문 한 건의 번호와 금액, 전체 완료 금액, 직전 완료 금액, 증감액을 출력하세요. 날짜가 같으면 큰 번호가 더 최근입니다.

고객 102는 100, 200, 150 순서로 주문했습니다. 보고서에는 한 행을 쓰지만 계산할 때는 세 행이 모두 필요합니다.

| 대상 | 계산 순서 | 확인할 값 |
| --- | --- | --- |
| 최신 주문 | 최신순 | 27번 |
| 누적액 | 시간순 | 450 |
| 직전 금액 | 시간순 | 200 |

<!-- lecture-page -->

## 문제 15 풀이 · 마지막에 한 행만 남기기

```sql
WITH history AS (
    SELECT customer_id, order_id, amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rn,
           SUM(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
           ) AS total,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS prev
    FROM ledger WHERE status = 'completed'
)
SELECT customer_id, order_id, amount, total, prev, amount - prev AS change
FROM history
WHERE rn = 1
ORDER BY customer_id;
```

<!-- lecture-page -->

## 문제 15 검산 · 최종 누적액의 합

| customer_id | order_id | amount | total | prev | change |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 101 | 24 | 50 | 350 | 200 | -150 |
| 102 | 27 | 150 | 450 | 200 | -50 |
| 103 | 29 | 80 | 80 | 0 | 80 |

24번, 27번, 29번의 누적액을 합치면 350 + 450 + 80 = 880입니다. `ledger`의 완료 주문 여덟 건을 모두 더한 값과 같습니다.

최신 행을 먼저 고른 뒤 `LAG`를 적용하면 고객별로 한 건만 남아 직전 값이 모두 사라집니다. `steps.sql`의 Q15에서 여덟 행을 먼저 확인해 보세요.

<!-- lecture-page -->

## 문제 16 · 직전 주문일의 합계

완료 주문이 있는 날마다 고객 번호, 주문일, 당일 합계와 같은 고객의 직전 완료 주문일 합계를 출력하세요. 주문이 없는 날짜는 건너뜁니다.

```sql
WITH daily AS (
    SELECT customer_id, order_date, SUM(amount) AS day_total
    FROM ledger
    WHERE status = 'completed'
    GROUP BY customer_id, order_date
)
SELECT customer_id, order_date, day_total,
       LAG(day_total) OVER (
           PARTITION BY customer_id ORDER BY order_date
       ) AS prev_day_total
FROM daily
ORDER BY customer_id, order_date;
```

<!-- lecture-page -->

## 문제 16 풀이 · 직전 주문과 직전 주문일

| customer_id | order_date | day_total | prev_day_total |
| ---: | --- | ---: | --- |
| 101 | 2026-01-03 | 100 | NULL |
| 101 | 2026-01-10 | 200 | 100 |
| 101 | 2026-01-20 | 50 | 200 |
| 102 | 2026-01-05 | 100 | NULL |
| 102 | 2026-01-20 | 350 | 100 |
| 103 | 2026-01-06 | 0 | NULL |
| 103 | 2026-01-12 | 80 | 0 |

102의 1월 20일 합계는 200 + 150 = 350입니다. 직전 주문일은 1월 5일이고 합계는 100입니다. 일별로 먼저 묶었기 때문에 `LAG`가 한 행 이동하면 한 주문일을 거슬러 갑니다.

<!-- lecture-page -->

## 실습 기록 · 탱크 질량 측정

| reading_id | tank | recorded_at | mass_kg | valid |
| ---: | --- | --- | ---: | ---: |
| 701 | T1 | 2026-01-20 09:00 | 500 | 1 |
| 702 | T1 | 2026-01-20 09:15 | 515 | 1 |
| 703 | T1 | 2026-01-20 09:15 | 512 | 1 |
| 704 | T1 | 2026-01-20 09:30 | 999 | 0 |
| 705 | T2 | 2026-01-20 09:05 | 310 | 1 |
| 706 | T2 | 2026-01-20 09:25 | 330 | 1 |
| 707 | T3 | 2026-01-20 09:20 | 710 | 0 |

시각은 모두 UTC이고 형식은 분 단위로 통일했습니다. `valid = 1`만 유효합니다. 같은 시각이면 번호가 큰 기록을 나중 값으로 처리한다는 현장 규칙을 적용합니다.

<!-- lecture-page -->

## 문제 17 · 유효한 측정값을 시간순으로 잇기

탱크별로 유효한 기록의 탱크, 번호, UTC 시각, 질량과 직전 유효 질량을 출력하세요. 같은 시각에는 기록 번호가 작은 순서로 읽으세요.

```sql
SELECT tank, reading_id, recorded_at, mass_kg,
       LAG(mass_kg) OVER (
           PARTITION BY tank ORDER BY recorded_at, reading_id
       ) AS prev_kg
FROM readings
WHERE valid = 1
ORDER BY tank, recorded_at, reading_id;
```

같은 분에 두 값이 들어오면 시각만으로 실제 측정 순서를 알 수 없습니다. 이 실습에서는 기록 번호를 쓰기로 한 약속에 따라 순서를 정합니다.

<!-- lecture-page -->

## 문제 17 풀이 · 703번과 비교할 측정값

| tank | reading_id | recorded_at | mass_kg | prev_kg |
| --- | ---: | --- | ---: | --- |
| T1 | 701 | 2026-01-20 09:00 | 500 | NULL |
| T1 | 702 | 2026-01-20 09:15 | 515 | 500 |
| T1 | 703 | 2026-01-20 09:15 | 512 | 515 |
| T2 | 705 | 2026-01-20 09:05 | 310 | NULL |
| T2 | 706 | 2026-01-20 09:25 | 330 | 310 |

T1에서 703번의 바로 앞은 같은 시각의 702번입니다. 두 값의 차이는 512 − 515 = −3 kg입니다. 09시 30분의 기록은 검사를 통과하지 못했습니다.

T2의 첫 행에서는 직전 값이 다시 `NULL`입니다. T3에는 유효한 행이 없습니다.

<!-- lecture-page -->

## 문제 18 · 교대 시점의 측정 보고서

유효한 측정값이 있는 탱크마다 최신 유효 기록 한 건을 고르세요. 탱크, 번호, UTC 시각, 질량, 직전 유효 질량, 변화량을 kg 단위로 표시하세요. 시각이 같으면 큰 번호가 나중입니다.

유효한 기록 다섯 건 중 결과에 남을 두 건을 먼저 정해 보세요. 기록을 하나만 남긴 뒤 직전 값을 계산하면 어떤 정보가 사라질까요?

| 탱크 | 유효 기록 순서 | 마지막 두 질량(kg) |
| --- | --- | --- |
| T1 | 701 → 702 → 703 | 515 → 512 |
| T2 | 705 → 706 | 310 → 330 |

<!-- lecture-page -->

## 문제 18 풀이 · 조회 방향과 비교 방향

```sql
WITH measured AS (
    SELECT tank, reading_id, recorded_at, mass_kg,
           LAG(mass_kg) OVER (
               PARTITION BY tank ORDER BY recorded_at, reading_id
           ) AS prev_kg,
           ROW_NUMBER() OVER (
               PARTITION BY tank
               ORDER BY recorded_at DESC, reading_id DESC
           ) AS rn
    FROM readings
    WHERE valid = 1
)
SELECT tank, reading_id, recorded_at, mass_kg, prev_kg,
       mass_kg - prev_kg AS change_kg
FROM measured WHERE rn = 1
ORDER BY tank;
```

<!-- lecture-page -->

## 문제 18 검산 · 인수인계표의 두 행

| tank | reading_id | recorded_at | mass_kg | prev_kg | change_kg |
| --- | ---: | --- | ---: | ---: | ---: |
| T1 | 703 | 2026-01-20 09:15 | 512 | 515 | -3 |
| T2 | 706 | 2026-01-20 09:25 | 330 | 310 | 20 |

T1에는 703번의 512 kg과 직전 대비 −3 kg을 적습니다. T2에는 706번의 330 kg과 +20 kg을 적습니다.

이 값은 두 기록 사이의 질량 차이입니다. T1은 두 기록의 시각이 분 단위로 같아서 이 자료만으로는 분당 변화율을 계산할 수 없습니다.

<!-- lecture-page -->

## 문제 19 · 유효한 측정값이 없는 탱크

기록에 등장한 모든 탱크에 대해 최신 유효 기록 번호와 질량을 표시하세요. 시각이 같으면 큰 번호를 고릅니다. 유효 기록이 없으면 두 값을 NULL로 두세요.

```sql
WITH tanks AS (
    SELECT DISTINCT tank FROM readings
), ranked AS (
    SELECT tank, reading_id, mass_kg,
           ROW_NUMBER() OVER (
               PARTITION BY tank
               ORDER BY recorded_at DESC, reading_id DESC
           ) AS rn
    FROM readings
    WHERE valid = 1
)
SELECT t.tank, r.reading_id, r.mass_kg
FROM tanks t
LEFT JOIN ranked r ON r.tank = t.tank AND r.rn = 1
ORDER BY t.tank;
```

<!-- lecture-page -->

## 문제 19 풀이 · T3가 남는 이유

| tank | reading_id | mass_kg |
| --- | ---: | ---: |
| T1 | 703 | 512 |
| T2 | 706 | 330 |
| T3 | NULL | NULL |

`tanks`에는 무효 기록만 있는 T3도 있습니다. `ON`에서 `rn = 1`을 검사하므로 일치하는 행이 없어도 `LEFT JOIN`이 T3를 남깁니다. 이 조건을 바깥 `WHERE`에 두면 T3가 사라집니다.

기록 자체가 없는 탱크까지 포함하려면 설비 목록이 따로 필요합니다. 측정 이력만으로는 그 탱크의 존재를 알 수 없습니다.

<!-- lecture-page -->

## 새 데이터에서 확인할 네 가지

| 질문 | 확인 방법 |
| --- | --- |
| 누가 계산에 들어가는가? | 최신 행을 무효로 바꿔도 직전 유효 행을 찾는가? |
| 한 행이 무엇인가? | 같은 날 두 건을 넣으면 주문은 두 행, 일별 합계는 한 행인가? |
| 동점이면 무엇을 남기는가? | 최신 한 건과 최신 날짜의 모든 건을 구별했는가? |
| 어느 범위까지 더하는가? | 고객별 마지막 누적액의 합이 전체 완료 금액과 같은가? |

한 고객의 첫 기록과 두 번째 기록을 손으로 계산해 보세요. 첫 행에는 직전 값이 없고 두 번째부터 비교할 수 있습니다.

<!-- lecture-page -->

## 실습 자료와 참고 문서

[5주차 실습 문제와 SQLite 파일](https://sunboogermany.github.io/courses/practical-sql/week-05-practice/)에서 직접 쿼리를 작성하고 문제별 풀이로 이동할 수 있습니다.

- [SQLite · Window Functions](https://www.sqlite.org/windowfunctions.html)에서 순위 함수와 `LAG`의 동작, 기본 프레임을 확인하세요.
- [SQLite · SELECT](https://www.sqlite.org/lang_select.html)의 `ORDER BY` 절은 정렬 키가 모두 같을 때의 순서를 설명합니다.
- [SQLite · The WITH Clause](https://www.sqlite.org/lang_with.html)에서 CTE를 정의하고 바깥 쿼리에서 읽는 방법을 살펴보세요.
- [SQLite · Date And Time Functions](https://www.sqlite.org/lang_datefunc.html)에서 날짜와 시각의 입력 형식, UTC 변환을 확인하세요.
