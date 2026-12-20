---
layout: "course-note"
title: "Week 4 · Subqueries, CTEs, and existence checks"
title_ko: "4주차 · 서브쿼리·CTE·존재 여부 확인"
description: "Use subqueries and CTEs to check for missing data and compare customer, subscriber and account totals with the right average."
description_ko: "서브쿼리와 CTE로 누락된 기록을 찾고, 주문·구독·프로젝트의 순매출을 계산합니다. 고객별 합계를 누구의 평균과 비교해야 하는지 살펴봅니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-04/"
updated: "2026-12-20"
material_label: "Week 4 lecture"
material_label_ko: "4주차 강의"
pdf_en: "/assets/courses/practical-sql/week-04-en.pdf"
pdf_ko: "/assets/courses/practical-sql/week-04-ko.pdf"
practice_note: "/courses/practical-sql/week-04-practice/"
lab_bundle: "/assets/courses/practical-sql/week-04-code.zip"
---

## Which customers spent more than average?

Alice placed two orders and Bob placed one. The table shows each completed order after refunds. Which average should we use to compare the two customers?

| Customer | Order ID | Gross | Refund | Net |
| --- | ---: | ---: | ---: | ---: |
| Alice | 101 | 50 | 15 | 35 |
| Alice | 102 | 90 | 0 | 90 |
| Bob | 103 | 80 | 20 | 60 |

The average per order is 185 ÷ 3 ≈ 61.67. The average per customer is (125 + 60) ÷ 2 = 92.5. The total stays the same while the denominator changes.

We will build the report from individual items and refunds. At each step, check what one row would contribute to the average.

<!-- lecture-page -->

## Four orders and six order lines

Start with a small example. A row in `orders` represents one order. A row in `order_items` represents a product line within an order.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### orders

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | cancelled |
| 104 | 2 | completed |

</div>

<div markdown="1">

### order_items

| order_id | product | quantity | unit_price |
| ---: | --- | ---: | ---: |
| 101 | A | 2 | 10 |
| 101 | B | 1 | 30 |
| 102 | C | 3 | 20 |
| 103 | A | 1 | 10 |
| 104 | B | 2 | 30 |
| 104 | C | 1 | 20 |

</div>

</div>

Order 101 contains two units of A and one of B. That gives 2 + 1 = 3 units worth 2 × 10 + 1 × 30 = 50. Try the same calculation for 104.

<!-- lecture-page -->

## Review · A query inside a join

```sql
SELECT o.order_id, i.total_units, i.order_revenue
FROM orders o
LEFT JOIN (
    SELECT order_id, SUM(quantity) AS total_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM order_items GROUP BY order_id
) i ON i.order_id = o.order_id
ORDER BY o.order_id;
```

| order_id | total_units | order_revenue |
| ---: | ---: | ---: |
| 101 | 3 | 50 |
| 102 | 3 | 60 |
| 103 | 1 | 10 |
| 104 | 3 | 80 |

A subquery is a query inside another SQL statement. Here the query in parentheses groups six lines into four orders. The outer query uses that result under the alias `i`.

<!-- lecture-page -->

## Naming an intermediate result with WITH

```sql
WITH order_summary AS (
    SELECT order_id, SUM(quantity) AS total_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM order_items
    GROUP BY order_id
)
SELECT * FROM order_summary ORDER BY order_id;
```

| order_id | total_units | order_revenue |
| ---: | ---: | ---: |
| 101 | 3 | 50 |
| 102 | 3 | 60 |
| 103 | 1 | 10 |
| 104 | 3 | 80 |

The `WITH` clause defines a common table expression (CTE) called `order_summary`. This name is available for the duration of the statement.

Check that each order ID appears once. The key is `order_id` and the result has four rows.

<!-- lecture-page -->

## Problem 1 · Units and revenue for completed orders

Summarize items by order in a CTE. Return the ID, units and revenue of each completed order, highest revenue first.

```sql
WITH order_summary AS (
    SELECT order_id, SUM(quantity) AS total_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM order_items GROUP BY order_id
)
SELECT o.order_id, s.total_units, s.order_revenue
FROM orders o
LEFT JOIN order_summary s ON s.order_id = o.order_id
WHERE o.status = 'completed'
ORDER BY s.order_revenue DESC, o.order_id;
```

| order_id | total_units | order_revenue |
| ---: | ---: | ---: |
| 104 | 3 | 80 |
| 102 | 3 | 60 |
| 101 | 3 | 50 |

Order 104 earns 2 × 30 + 1 × 20 = 80. Cancelled order 103 drops out.

<!-- lecture-page -->

## Do we need to group the orders again?

| Stage | One row represents | Rows | Check |
| --- | --- | ---: | --- |
| order_items | One order line | 6 | Two lines for 104 |
| order_summary | One order | 4 | One row for 104 |
| Join to orders | One order | 4 | Revenue of 80 for 104 |
| Filter by status | One completed order | 3 | Total revenue of 190 |

Order IDs are unique on both sides. After the join, each order still occupies one row. Read the units and revenue directly. Group again when moving up to one row per customer.

Write `SELECT` first, followed by `FROM` and its joins, then `WHERE`. To reason about the result, start with the joined rows, apply the filter and then consider the output columns.

<!-- lecture-page -->

## Keeping orders without refunds

One order can have several refunds. Start by finding the total refunded for each order in `refunds`.

```sql
WITH refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM refunds GROUP BY order_id
)
SELECT * FROM refund_summary ORDER BY order_id;
```

<div class="lecture-columns" markdown="1">

<div markdown="1">

### refunds

| order_id | refund_amount |
| ---: | ---: |
| 101 | 10 |
| 101 | 5 |
| 104 | 20 |

</div>

<div markdown="1">

### Totals by order

| order_id | refund |
| ---: | ---: |
| 101 | 15 |
| 104 | 20 |

</div>

</div>

The two refunds on 101 add up to 10 + 5 = 15. The two rows in `refund_summary` are keyed by `order_id`. Order 102 has no refunds and is absent from this summary.

<!-- lecture-page -->

## Problem 2 · Net revenue per completed order

Use separate CTEs for items and refunds. Show completed order IDs, revenue, refunds and net revenue by descending revenue. Use zero for missing refunds.

```sql
WITH order_summary AS (
    SELECT order_id, SUM(quantity * unit_price) AS revenue
    FROM order_items GROUP BY order_id
),
refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM refunds GROUP BY order_id
)
SELECT o.order_id, i.revenue AS order_revenue,
       COALESCE(r.refund, 0) AS refund_amount,
       i.revenue - COALESCE(r.refund, 0) AS net_revenue
FROM orders o
LEFT JOIN order_summary i ON i.order_id = o.order_id
LEFT JOIN refund_summary r ON r.order_id = o.order_id
WHERE o.status = 'completed'
ORDER BY i.revenue DESC, o.order_id;
```

<!-- lecture-page -->

## Solution 2 · Why order 102 keeps all 60

| order_id | order_revenue | refund_amount | net_revenue |
| ---: | ---: | ---: | ---: |
| 104 | 80 | 20 | 60 |
| 102 | 60 | 0 | 60 |
| 101 | 50 | 15 | 35 |

Use one `WITH` and separate the two CTEs with a comma. Each summary has at most one row per order, so neither join duplicates an order.

An inner join to the refund summary loses 102. A left join keeps it with a `NULL` refund. Subtracting directly would give `60 - NULL`, which is `NULL`.

`COALESCE` returns its first non-null argument. With no refund on record, we use zero. Net revenue across the three orders is 190 − 35 = 155.

<!-- lecture-page -->

## From a list of orders to a list of buyers

We need a list of customers who completed a purchase. A repeat buyer should appear once. The `activity` table adds a cancelled order from David.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### customers

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |
| 4 | David |

</div>

<div markdown="1">

### activity

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | cancelled |
| 104 | 2 | completed |
| 105 | 4 | cancelled |

</div>

</div>

Alice completed two orders. Bob cancelled one and completed another. Charlie never ordered. David cancelled his only order.

<!-- lecture-page -->

## Why a join returns Alice twice

```sql
SELECT c.customer_id, c.name, o.order_id
FROM customers c
JOIN activity o ON o.customer_id = c.customer_id
WHERE o.status = 'completed'
ORDER BY c.customer_id, o.order_id;
```

| customer_id | name | order_id |
| ---: | --- | ---: |
| 1 | Alice | 101 |
| 1 | Alice | 102 |
| 2 | Bob | 104 |

Three rows are correct for a shipping report that needs order IDs. For a customer list, the question is whether this customer has any completed order.

`EXISTS` is true when the query inside the parentheses returns at least one row. SQLite represents true as 1 and false as 0. We can test membership without attaching every matching order.

<!-- lecture-page -->

## Problem 3 · Customers with a completed purchase

Use `EXISTS` to show each customer ID and name once if the customer has a completed order.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM activity o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'completed'
)
ORDER BY c.customer_id;
```

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |

`SELECT 1` returns a constant for each match. `EXISTS` only tests whether a row exists. Two orders let Alice through once.

<!-- lecture-page -->

## Whose orders are we checking?

```sql
SELECT c.name,
       EXISTS (SELECT 1 FROM activity o
               WHERE o.status = 'completed') AS any_customer,
       EXISTS (SELECT 1 FROM activity o
               WHERE o.customer_id = c.customer_id
                 AND o.status = 'completed') AS this_customer
FROM customers c
ORDER BY c.customer_id;
```

| name | any_customer | this_customer |
| --- | ---: | ---: |
| Alice | 1 | 1 |
| Bob | 1 | 1 |
| Charlie | 1 | 0 |
| David | 1 | 0 |

The first test asks about the whole table. The second refers to `c.customer_id` in the outer row. A subquery that depends on the outer row is a correlated subquery.

<!-- lecture-page -->

## Problem 4 · Customers with no completed orders

List the IDs and names of customers who never ordered or only cancelled orders.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM activity o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'completed'
)
ORDER BY c.customer_id;
```

| customer_id | name |
| ---: | --- |
| 3 | Charlie |
| 4 | David |

Charlie has no orders. David’s order 105 fails the status test. Both inner queries return zero rows.

Removing the status condition leaves only Charlie, who has no orders of any kind.

<!-- lecture-page -->

## Problem 5 · Orders with no matching customer

Return every column of incoming orders with no matching customer. Include missing customer IDs.

| order_id | customer_id | status |
| ---: | ---: | --- |
| 901 | 1 | completed |
| 902 | 9 | completed |
| 903 | NULL | cancelled |

```sql
SELECT o.*
FROM inbox o
WHERE NOT EXISTS (
    SELECT 1 FROM customers c
    WHERE c.customer_id = o.customer_id
)
ORDER BY o.order_id;
```

`o.*` selects every column from the table with alias `o`. The `WHERE` clause determines which rows survive.

<!-- lecture-page -->

## Solution 5 · Missing IDs and unknown IDs

| order_id | customer_id | status |
| ---: | ---: | --- |
| 902 | 9 | completed |
| 903 | NULL | cancelled |

Order 902 has customer ID 9, but the roster contains only IDs 1 through 4. Order 903 has no ID, so equality with any registered ID cannot be true.

| Check | Orders | What to inspect |
| --- | --- | --- |
| Missing customer ID | 903 | Inspect the incoming order |
| Unregistered ID | 902 | Check the customer roster |

For unknown IDs alone, add `o.customer_id IS NOT NULL` to the outer filter. The staging table `inbox` accepts unverified input and has no foreign key constraint.

<!-- lecture-page -->

## When the exclusion list contains NULL

The values in `blocked` are 2 and `NULL`. Compare two ways to test each customer.

```sql
SELECT c.customer_id, c.name,
       c.customer_id NOT IN (SELECT customer_id FROM blocked)
           AS not_in_list,
       NOT EXISTS (SELECT 1 FROM blocked b
                   WHERE b.customer_id = c.customer_id)
           AS no_match
FROM customers c
ORDER BY c.customer_id;
```

| customer_id | name | not_in_list | no_match |
| ---: | --- | --- | ---: |
| 1 | Alice | NULL | 1 |
| 2 | Bob | 0 | 0 |
| 3 | Charlie | NULL | 1 |
| 4 | David | NULL | 1 |

ID 1 differs from 2, but comparing it with `NULL` is inconclusive. A `NULL` result from `NOT IN` fails the `WHERE` filter.

<!-- lecture-page -->

## Problem 6 · Customers outside the exclusion list

Exclude only explicitly blocked customers. Ignore blank IDs in the list and return the remaining IDs and names.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM blocked b
    WHERE b.customer_id = c.customer_id
)
ORDER BY c.customer_id;
```

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 3 | Charlie |
| 4 | David |

Only Bob’s ID, 2, has a match. All roster IDs are non-null, so removing blank IDs with `WHERE customer_id IS NOT NULL` inside `NOT IN` also leaves three customers.

<!-- lecture-page -->

## A subquery that supplies one value

Display the average salary for employees 1 through 3 alongside their salaries. A scalar subquery supplies a single value in an expression.

```sql
SELECT e.name, e.salary,
       (SELECT AVG(salary) FROM employees
        WHERE employee_id <= 3) AS avg_salary
FROM employees e
WHERE e.employee_id <= 3
ORDER BY e.employee_id;
```

| name | salary | avg_salary |
| --- | ---: | ---: |
| Alice | 120000 | 103333.33 |
| Bob | 90000 | 103333.33 |
| Charlie | 100000 | 103333.33 |

Total salaries of 310,000 divided by three give about 103,333.33. The table displays two decimals. Comparisons use the original mean.

<!-- lecture-page -->

## Problem 7 · Salaries above the company average

List names and salaries above the four-person mean. Use a scalar subquery.

| employee_id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | Engineering | 120000 |
| 2 | Bob | Engineering | 90000 |
| 3 | Charlie | Finance | 100000 |
| 4 | David | Finance | 80000 |

```sql
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(salary) FROM employees)
ORDER BY e.salary DESC;
```

| name | salary |
| --- | ---: |
| Alice | 120000 |
| Charlie | 100000 |

<!-- lecture-page -->

## How often is the average calculated?

The mean is (120,000 + 90,000 + 100,000 + 80,000) ÷ 4 = 97,500. Including David lowers the threshold enough for Charlie’s 100,000 to qualify.

The inner query in problem 7 reads no column from the outer employee. SQLite evaluates this uncorrelated subquery once and reuses the result as needed.

| Result in a scalar context | Value used by SQLite |
| --- | --- |
| One column and one row | That value |
| One column and no rows | NULL |
| One column and several rows | The first row’s value |

Relying on the first row makes the answer sensitive to ordering. To compute one overall mean, use `AVG` without `GROUP BY`.

<!-- lecture-page -->

## Problem 8 · Comparing pay within a department

Use a correlated subquery to find employees earning above their own department mean. Return name, department and salary.

```sql
SELECT e.name, e.department, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(p.salary) FROM employees p
    WHERE p.department = e.department
)
ORDER BY e.salary DESC;
```

| name | department | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Charlie | Finance | 100000 |

For Alice, `p` ranges over the two Engineering employees. Their mean is (120,000 + 90,000) ÷ 2 = 105,000. Charlie’s benchmark is the Finance mean of 90,000.

<!-- lecture-page -->

## Problem 9 · A table of department averages

Build a CTE of department means. For employees above their own mean, show name, department, salary and the mean used.

```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS mean_salary
    FROM employees GROUP BY department
)
SELECT e.name, e.department, e.salary, d.mean_salary
FROM employees e
JOIN dept_avg d ON d.department = e.department
WHERE e.salary > d.mean_salary
ORDER BY e.salary DESC;
```

| name | department | salary | mean_salary |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 105000 |
| Charlie | Finance | 100000 | 90000 |

The key of `dept_avg` is `department`. Its two rows give each employee one match. The same two employees qualify as in problem 8.

<!-- lecture-page -->

## What the department CTE gives us

| Department | Salaries used | Mean | Above the mean |
| --- | --- | ---: | --- |
| Engineering | 120,000 + 90,000 | 105,000 | Alice |
| Finance | 100,000 + 80,000 | 90,000 | Charlie |

In problem 8, the comparison group depends on the employee’s department. In problem 9, we can inspect the two department means separately. The department name identifies the group in this data.

`WITH` names the intermediate result. The query plan determines how SQLite implements it. To investigate performance, first confirm identical results on the same data, then inspect access paths with `EXPLAIN QUERY PLAN`.

<!-- lecture-page -->

## Building every combination with CROSS JOIN

Two representatives must each review three regions. The representatives are in `reps` and the regions in `regions`.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### reps

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |

</div>

<div markdown="1">

### regions

| region |
| --- |
| East |
| West |
| South |

</div>

</div>

A `CROSS JOIN` without a matching condition pairs each left row with every right row. With two representatives and three regions we expect 2 × 3 = 6 rows.

A left join preserves unmatched left rows. When generating all pairs, an empty input on either side gives zero combinations.

<!-- lecture-page -->

## Problem 10 · Every representative and region

Assign every region once to each representative. Show ID, name and region, ordered by ID and region.

```sql
SELECT p.id, p.name, r.region
FROM reps p
CROSS JOIN regions r
ORDER BY p.id, r.region;
```

| id | name | region |
| ---: | --- | --- |
| 1 | Alice | East |
| 1 | Alice | South |
| 1 | Alice | West |
| 2 | Bob | East |
| 2 | Bob | South |
| 2 | Bob | West |

Each representative occurs three times and each region twice. With 100 representatives and 30 regions the result would contain 3,000 rows.

<!-- lecture-page -->

## Problem 11 · Attach a single company average

Show each employee’s name, salary, company mean and salary minus that mean. Put the mean in a one-row CTE.

```sql
WITH company_avg AS (
    SELECT AVG(salary) AS avg_salary FROM employees
)
SELECT e.name, e.salary, a.avg_salary,
       e.salary - a.avg_salary AS difference
FROM employees e
CROSS JOIN company_avg a
ORDER BY e.employee_id;
```

| name | salary | avg_salary | difference |
| --- | ---: | ---: | ---: |
| Alice | 120000 | 97500 | 22500 |
| Bob | 90000 | 97500 | -7500 |
| Charlie | 100000 | 97500 | 2500 |
| David | 80000 | 97500 | -17500 |

One row in `company_avg` gives 4 × 1 = 4 rows. The differences sum to zero.

<!-- lecture-page -->

## Problem 12 · A sales planning template

Plan sales of products A and B in Korea, the US and Europe. List all product and region combinations in product and region order.

```sql
SELECT p.product, m.region
FROM products p
CROSS JOIN markets m
ORDER BY p.product, m.region;
```

| product | region |
| --- | --- |
| A | Europe |
| A | Korea |
| A | US |
| B | Europe |
| B | Korea |
| B | US |

The plan needs six rows even before the first sale. Adding 12 months would produce 6 × 12 = 72 rows.

<!-- lecture-page -->

## Choosing a subquery or a join

| What do we need? | Example | SQL construct |
| --- | --- | --- |
| Presence | Has this customer ordered? | EXISTS |
| Absence | Is the ID missing from the roster? | NOT EXISTS |
| One benchmark | Company mean salary | Scalar subquery |
| Related values | Each employee’s department mean | JOIN |
| Unmatched rows | Orders without refunds | LEFT JOIN |
| All pairs | Regions for every product | CROSS JOIN |
| Intermediate totals | Items per order | CTE or subquery |

A single query can use several of these tools. Build a CTE of totals by order, join it to orders and then compare each customer’s total to the mean.

<!-- lecture-page -->

## Case A · Customers above the mean

Consider only active customers with completed orders. Find those whose net revenue exceeds the mean for this group. Use zero for missing refunds.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### shop_customers

| customer_id | customer_name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 0 |

</div>

<div markdown="1">

### shop_orders

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | completed |
| 104 | 2 | cancelled |
| 105 | 4 | completed |

</div>

</div>

Show name, completed order count, gross revenue, total refunds and net revenue, highest net first. Use the `shop_` tables for this independent case.

<!-- lecture-page -->

## Case A · Items and refunds

<div class="lecture-columns" markdown="1">

<div markdown="1">

### shop_items

| order_id | quantity | unit_price |
| ---: | ---: | ---: |
| 101 | 2 | 20 |
| 101 | 1 | 10 |
| 102 | 3 | 30 |
| 103 | 2 | 40 |
| 105 | 5 | 20 |

</div>

<div markdown="1">

### shop_refunds

| order_id | refund_amount |
| ---: | ---: |
| 101 | 10 |
| 101 | 5 |
| 103 | 20 |

</div>

</div>

Every completed order has at least one item. Order 101 has two lines worth 40 and 10 and two refunds of 10 and 5.

Order 102 has one line and no refunds. Its revenue of 90 still belongs in the total.

Count occurrences of each order ID in both tables before choosing how to sum the amounts.

<!-- lecture-page -->

## Which orders qualify in case A?

```sql
SELECT o.order_id, c.customer_name
FROM shop_orders o
JOIN shop_customers c USING (customer_id)
WHERE c.active = 1 AND o.status = 'completed'
ORDER BY o.order_id;
```

| order_id | customer_name |
| ---: | --- |
| 101 | Alice |
| 102 | Alice |
| 103 | Bob |

With the same key name on both sides, `USING (customer_id)` matches the same pairs as `ON o.customer_id = c.customer_id`. The common column appears once in the joined output with `USING`.

The join to completed orders excludes Charlie. David is inactive. Since we already need matching orders to calculate counts and amounts, a separate existence test would repeat the condition.

<!-- lecture-page -->

## Why summarizing refunds alone fails

```sql
WITH refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM shop_refunds GROUP BY order_id
)
SELECT i.order_id, i.quantity * i.unit_price AS line_total,
       r.refund
FROM shop_items i
JOIN refund_summary r USING (order_id)
WHERE i.order_id = 101
ORDER BY line_total DESC;
```

| order_id | line_total | refund |
| ---: | ---: | ---: |
| 101 | 40 | 15 |
| 101 | 10 | 15 |

The refund total of 15 appears on each line. Counting these rows gives two orders and adding the refunds gives 30. Summarizing items by order as well keeps 101 on one row.

<!-- lecture-page -->

## Solution A1 · One row per order

For each completed order by an active customer, show name, order ID, gross revenue, refunds and net revenue. Sum quantity times price and use zero for missing refunds.

```sql
WITH item_summary AS (
    SELECT order_id, SUM(quantity * unit_price) AS gross
    FROM shop_items GROUP BY order_id
), refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM shop_refunds GROUP BY order_id
)
SELECT customer_name, order_id, gross, COALESCE(refund, 0) AS refund,
       gross - COALESCE(refund, 0) AS net
FROM shop_customers JOIN shop_orders USING (customer_id)
JOIN item_summary USING (order_id)
LEFT JOIN refund_summary USING (order_id)
WHERE active = 1 AND status = 'completed'
ORDER BY order_id;
```

<!-- lecture-page -->

## Check A1 · Where did the row count change?

| customer_name | order_id | gross | refund | net |
| --- | ---: | ---: | ---: | ---: |
| Alice | 101 | 50 | 15 | 35 |
| Alice | 102 | 90 | 0 | 90 |
| Bob | 103 | 80 | 20 | 60 |

| Intermediate result | One row represents | Key | Rows |
| --- | --- | --- | ---: |
| item_summary | An order with items | order_id | 4 |
| refund_summary | A refunded order | order_id | 2 |
| A1 result | A qualifying order | order_id | 3 |
| customer_summary | An eligible customer | customer_id | 2 |

The item summary includes David’s order 105. The customer and status filters leave 101, 102 and 103. Attaching the refund totals preserves these three rows.

<!-- lecture-page -->

## A2 · From order totals to a customer mean

Among active customers with completed orders, select those above the group’s mean net revenue. Show name, completed order count, gross revenue, refunds and net revenue, highest net first.

| customer_id | customer_name | orders | gross_revenue | total_refund | net_revenue |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Alice | 2 | 140 | 15 | 125 |
| 2 | Bob | 1 | 80 | 20 | 60 |

Alice has 35 + 90 = 125 in net revenue and Bob has 60. The two rows of `customer_summary` give a mean of (125 + 60) ÷ 2 = 92.5.

The mean over three orders is about 61.67. Both thresholds happen to select Alice alone. Looking only at the final result would miss the wrong denominator.

<!-- lecture-page -->

## Solution A2 · Compare against the customer mean

```sql
WITH item_summary AS (
    SELECT order_id, SUM(quantity * unit_price) AS gross
    FROM shop_items GROUP BY order_id
), refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM shop_refunds GROUP BY order_id
), customer_summary AS (
    SELECT customer_id, customer_name, COUNT(*) AS completed_order_count,
           SUM(gross) AS gross_revenue,
           SUM(COALESCE(refund, 0)) AS total_refund,
           SUM(gross - COALESCE(refund, 0)) AS net_revenue
    FROM shop_customers JOIN shop_orders USING (customer_id)
    JOIN item_summary USING (order_id)
    LEFT JOIN refund_summary USING (order_id)
    WHERE active = 1 AND status = 'completed'
    GROUP BY customer_id, customer_name
)
SELECT customer_name, completed_order_count, gross_revenue,
       total_refund, net_revenue
FROM customer_summary
WHERE net_revenue > (SELECT AVG(net_revenue) FROM customer_summary)
ORDER BY net_revenue DESC, customer_id;
```

<!-- lecture-page -->

## Check A2 · What the final WHERE reads

| customer_name | completed_order_count | gross_revenue | total_refund | net_revenue |
| --- | ---: | ---: | ---: | ---: |
| Alice | 2 | 140 | 15 | 125 |

The outer `WHERE` can compare individual rows because `customer_summary` already holds one row per customer. `AVG(net_revenue)` returns a single benchmark for the two eligible customers.

| Comparison | Result |
| --- | --- |
| Alice · 125 > 92.5 | Include |
| Bob · 60 > 92.5 | Exclude |

Giving Charlie a zero would change the mean to 185 ÷ 3. The requested denominator is the two active customers with completed orders.

<!-- lecture-page -->

## Case B · Net monthly subscription revenue

Find active users with an active subscription whose net monthly revenue exceeds the mean for eligible users. Check user status and subscription status separately.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### users

| user_id | user_name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 1 |
| 5 | Emma | 0 |

</div>

<div markdown="1">

### subscriptions

| subscription_id | user_id | status |
| ---: | ---: | --- |
| 201 | 1 | active |
| 202 | 1 | active |
| 203 | 2 | active |
| 204 | 3 | cancelled |
| 205 | 4 | active |
| 206 | 5 | active |

</div>

</div>

Show name, active subscription count, gross monthly revenue, credits and net monthly revenue, highest net first. Credits reduce the charge.

<!-- lecture-page -->

## Case B · Monthly service charges

A row in `subscription_items` represents one service in a subscription. Multiply quantity by monthly price to get its monthly charge.

| subscription_id | service | quantity | monthly_price |
| ---: | --- | ---: | ---: |
| 201 | Storage | 2 | 20 |
| 201 | API | 1 | 30 |
| 202 | Compute | 3 | 20 |
| 203 | Storage | 2 | 25 |
| 203 | API | 2 | 15 |
| 205 | Compute | 1 | 40 |
| 205 | Storage | 2 | 10 |
| 206 | API | 5 | 20 |

Subscription 201 has two Storage units and one API unit, for 2 × 20 + 1 × 30 = 70 per month. Alice also holds subscription 202.

<!-- lecture-page -->

## Case B · Credits and eligibility

| subscription_id | credit_amount |
| ---: | ---: |
| 201 | 10 |
| 201 | 5 |
| 203 | 20 |
| 203 | 5 |
| 206 | 10 |

Each row in `credits` is a single credit. Subscription 201 received 15 and 203 received 25. There are no credits for 202 or 205, so use zero.

Charlie cancelled subscription 204. Emma’s subscription 206 is active and has a credit of 10, but her user account is inactive. Exclude both users from the mean.

<!-- lecture-page -->

## Two services and two credits

```sql
SELECT i.subscription_id, i.service,
       i.quantity * i.monthly_price AS line_total, c.credit_amount
FROM subscription_items i
JOIN credits c USING (subscription_id)
WHERE i.subscription_id = 201
ORDER BY i.service DESC, c.credit_amount DESC;
```

| subscription_id | service | line_total | credit_amount |
| ---: | --- | ---: | ---: |
| 201 | Storage | 40 | 10 |
| 201 | Storage | 40 | 5 |
| 201 | API | 30 | 10 |
| 201 | API | 30 | 5 |

Each service matches both credits. Summing the joined columns gives charges of 140 and credits of 30. The actual net is 70 − 15 = 55. Aggregate each table by subscription ID before joining.

<!-- lecture-page -->

## Solution B1 · One row per subscription

For each active subscription of an active user, show name, subscription ID, gross monthly charges, credits and net charges. Sum quantity times monthly price and use zero for missing credits.

```sql
WITH item_summary AS (
    SELECT subscription_id, SUM(quantity * monthly_price) AS gross
    FROM subscription_items GROUP BY subscription_id
), credit_summary AS (
    SELECT subscription_id, SUM(credit_amount) AS credit
    FROM credits GROUP BY subscription_id
)
SELECT user_name, subscription_id, gross, COALESCE(credit, 0) AS credit,
       gross - COALESCE(credit, 0) AS net
FROM users JOIN subscriptions USING (user_id)
JOIN item_summary USING (subscription_id)
LEFT JOIN credit_summary USING (subscription_id)
WHERE active = 1 AND status = 'active'
ORDER BY subscription_id;
```

<!-- lecture-page -->

## Check B1 · Four subscriptions and three users

| user_name | subscription_id | gross | credit | net |
| --- | ---: | ---: | ---: | ---: |
| Alice | 201 | 70 | 15 | 55 |
| Alice | 202 | 60 | 0 | 60 |
| Bob | 203 | 80 | 25 | 55 |
| David | 205 | 60 | 0 | 60 |

| Intermediate result | One row represents | Key | Rows |
| --- | --- | --- | ---: |
| item_summary | A subscription with services | subscription_id | 5 |
| credit_summary | A credited subscription | subscription_id | 3 |
| B1 result | An eligible subscription | subscription_id | 4 |
| user_summary | An eligible user | user_id | 3 |

Alice owns subscriptions 201 and 202. Neither ID alone represents her user row. Report the count of 2 and the net total of 115.

<!-- lecture-page -->

## B2 · Choosing the users in the mean

Among active users with active subscriptions, return those above the group mean net monthly revenue. Show name, active subscription count, gross monthly revenue, credits and net monthly revenue, highest net first.

| user_id | user_name | subscriptions | gross | total_credit | net |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Alice | 2 | 130 | 15 | 115 |
| 2 | Bob | 1 | 80 | 25 | 55 |
| 4 | David | 1 | 60 | 0 | 60 |

The three net amounts are 115, 55 and 60. Dividing 230 by three gives about 76.67. Compare against the unrounded mean.

Dividing by four subscriptions instead gives 57.5. That would also admit David, changing the result.

<!-- lecture-page -->

## Solution B2 · Net revenue per user and its mean

```sql
WITH item_summary AS (
    SELECT subscription_id, SUM(quantity * monthly_price) AS gross
    FROM subscription_items GROUP BY subscription_id
), credit_summary AS (
    SELECT subscription_id, SUM(credit_amount) AS credit
    FROM credits GROUP BY subscription_id
), user_summary AS (
    SELECT user_id, user_name, COUNT(*) AS active_subscription_count,
           SUM(gross) AS gross_monthly_revenue,
           SUM(COALESCE(credit, 0)) AS total_credit,
           SUM(gross - COALESCE(credit, 0)) AS net_monthly_revenue
    FROM users JOIN subscriptions USING (user_id)
    JOIN item_summary USING (subscription_id)
    LEFT JOIN credit_summary USING (subscription_id)
    WHERE active = 1 AND status = 'active'
    GROUP BY user_id, user_name
)
SELECT user_name, active_subscription_count, gross_monthly_revenue,
       total_credit, net_monthly_revenue
FROM user_summary
WHERE net_monthly_revenue > (SELECT AVG(net_monthly_revenue) FROM user_summary)
ORDER BY net_monthly_revenue DESC, user_id;
```

<!-- lecture-page -->

## Check B2 · When to exclude inactive users

| user_name | active_subscription_count | gross_monthly_revenue | total_credit | net_monthly_revenue |
| --- | ---: | ---: | ---: | ---: |
| Alice | 2 | 130 | 15 | 115 |

Emma’s monthly charge is 5 × 20 = 100 with a credit of 10. If we filter user status only in the final output, her 90 can enter the mean.

| Population | Calculation | Mean |
| --- | --- | ---: |
| Eligible active users | (115 + 55 + 60) ÷ 3 | 76.67 |
| With Emma | (115 + 55 + 60 + 90) ÷ 4 | 80 |

Checking both statuses inside `user_summary` gives the comparison and the output the same population.

<!-- lecture-page -->

## Case C · Accounts with completed projects

Find active accounts with completed projects and net revenue at least as high as the eligible account mean. Equality qualifies.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### accounts

| account_id | account_name | active |
| ---: | --- | ---: |
| 1 | Alpha | 1 |
| 2 | Beta | 1 |
| 3 | Gamma | 1 |
| 4 | Delta | 0 |

</div>

<div markdown="1">

### projects

| project_id | account_id | status |
| ---: | ---: | --- |
| 301 | 1 | completed |
| 302 | 1 | completed |
| 303 | 2 | completed |
| 304 | 2 | ongoing |
| 305 | 3 | completed |
| 306 | 4 | completed |

</div>

</div>

Show account name, completed project count, gross revenue, discounts and net revenue, highest net first. Consider the different reasons for excluding project 304 and Delta’s project 306.

<!-- lecture-page -->

## Case C · Work logs and discounts

<div class="lecture-columns" markdown="1">

<div markdown="1">

### work_logs

| project_id | hours | hourly_rate |
| ---: | ---: | ---: |
| 301 | 10 | 100 |
| 301 | 5 | 120 |
| 302 | 8 | 100 |
| 303 | 4 | 150 |
| 303 | 6 | 100 |
| 305 | 5 | 80 |
| 306 | 10 | 100 |

</div>

<div markdown="1">

### discounts

| project_id | discount_amount |
| ---: | ---: |
| 301 | 100 |
| 301 | 50 |
| 303 | 200 |
| 305 | 50 |
| 305 | 20 |

</div>

</div>

Multiply each entry’s hours by its own rate before summing. Project 301 earned 10 × 100 + 5 × 120 = 1,600. The rates differ, so adding the hours first would lose information.

The two discounts total 100 + 50 = 150. Project 302 has no discounts, so keep its full revenue of 800.

<!-- lecture-page -->

## Solution C1 · Revenue and discounts per project

For each completed project belonging to an active account, show account name, project ID, gross revenue, discounts and net revenue. Sum hours times rate per log. Use zero for missing discounts.

```sql
WITH work_summary AS (
    SELECT project_id, SUM(hours * hourly_rate) AS gross
    FROM work_logs GROUP BY project_id
), discount_summary AS (
    SELECT project_id, SUM(discount_amount) AS discount
    FROM discounts GROUP BY project_id
)
SELECT account_name, project_id, gross, COALESCE(discount, 0) AS discount,
       gross - COALESCE(discount, 0) AS net
FROM accounts JOIN projects USING (account_id)
JOIN work_summary USING (project_id)
LEFT JOIN discount_summary USING (project_id)
WHERE active = 1 AND status = 'completed'
ORDER BY project_id;
```

<!-- lecture-page -->

## Check C1 · The project with no discount

| account_name | project_id | gross | discount | net |
| --- | ---: | ---: | ---: | ---: |
| Alpha | 301 | 1600 | 150 | 1450 |
| Alpha | 302 | 800 | 0 | 800 |
| Beta | 303 | 1200 | 200 | 1000 |
| Gamma | 305 | 400 | 70 | 330 |

| Intermediate result | One row represents | Key | Rows |
| --- | --- | --- | ---: |
| work_summary | A project with work logs | project_id | 5 |
| discount_summary | A discounted project | project_id | 3 |
| C1 result | An eligible project | project_id | 4 |
| account_summary | An eligible account | account_id | 3 |

An inner join to discounts drops 302. Alpha’s net falls from 2,250 to 1,450 and the overall mean changes.

<!-- lecture-page -->

## C2 · Three rows for the account mean

For active accounts with completed projects, keep those at or above the eligible account mean. Show name, completed project count, gross revenue, discounts and net revenue in descending net order.

| account_id | account_name | projects | gross_revenue | total_discount | net_revenue |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Alpha | 2 | 2400 | 150 | 2250 |
| 2 | Beta | 1 | 1200 | 200 | 1000 |
| 3 | Gamma | 1 | 400 | 70 | 330 |

Alpha earns 1,450 + 800 = 2,250 net. Beta earns 1,000 and Gamma 330. The account mean is 3,580 ÷ 3 ≈ 1,193.33.

Using the mean of 895 for four projects would also admit Beta.

<!-- lecture-page -->

## Solution C2 · Accounts at or above the mean

```sql
WITH work_summary AS (
    SELECT project_id, SUM(hours * hourly_rate) AS gross
    FROM work_logs GROUP BY project_id
), discount_summary AS (
    SELECT project_id, SUM(discount_amount) AS discount
    FROM discounts GROUP BY project_id
), account_summary AS (
    SELECT account_id, account_name, COUNT(*) AS completed_project_count,
           SUM(gross) AS gross_revenue,
           SUM(COALESCE(discount, 0)) AS total_discount,
           SUM(gross - COALESCE(discount, 0)) AS net_revenue
    FROM accounts JOIN projects USING (account_id)
    JOIN work_summary USING (project_id)
    LEFT JOIN discount_summary USING (project_id)
    WHERE active = 1 AND status = 'completed'
    GROUP BY account_id, account_name
)
SELECT account_name, completed_project_count, gross_revenue,
       total_discount, net_revenue
FROM account_summary
WHERE net_revenue >= (SELECT AVG(net_revenue) FROM account_summary)
ORDER BY net_revenue DESC, account_id;
```

<!-- lecture-page -->

## Check C2 · Averaging totals in two stages

| account_name | completed_project_count | gross_revenue | total_discount | net_revenue |
| --- | ---: | ---: | ---: | ---: |
| Alpha | 2 | 2400 | 150 | 2250 |

SQLite rejects nested ordinary aggregates such as `AVG(SUM(...))` at the same query level. First obtain the account totals in a CTE. Then take their mean in a subquery of the outer statement.

| Rows read for the mean | Benchmark for Alpha |
| --- | ---: |
| Alpha’s account row alone | 2,250 |
| Alpha’s two projects | 1,125 |
| All three eligible accounts | 1,193.33 |

Correlating the average with the current account ID restricts the comparison group to that account. All three accounts need the same benchmark.

<!-- lecture-page -->

## Problem 19 · A value equal to the mean

A, B and C earn 80, 100 and 120 net. For each row report whether it exceeds the mean and whether it is at least the mean. Use 1 or 0.

```sql
WITH trial(label, net) AS (
    VALUES ('A', 80), ('B', 100), ('C', 120)
)
SELECT label, net,
       net >  (SELECT AVG(net) FROM trial) AS strictly_above,
       net >= (SELECT AVG(net) FROM trial) AS at_least
FROM trial
ORDER BY label;
```

| label | net | strictly_above | at_least |
| --- | ---: | ---: | ---: |
| A | 80 | 0 | 0 |
| B | 100 | 0 | 1 |
| C | 120 | 1 | 1 |

<!-- lecture-page -->

## A small test of the boundary

Each tuple in `VALUES` creates one row. `trial(label, net)` names the columns. This CTE has three rows with one customer per distinct `label`.

The mean is (80 + 100 + 120) ÷ 3 = 100. B lies exactly on the boundary and distinguishes the two tests.

| Case | Condition | Customers selected in this test |
| --- | --- | --- |
| Orders and subscriptions | Above the mean | C |
| Projects | At least the mean | B, C |

In the original project data no account equals the mean. Both operators select Alpha. The test above exposes the difference.

<!-- lecture-page -->

## Checking the three report averages

| Report | First key | Unit for the mean | Calculation | Result |
| --- | --- | --- | --- | --- |
| Orders | order_id | Customer | 185 ÷ 2 = 92.5 | Alice |
| Subscriptions | subscription_id | User | 230 ÷ 3 ≈ 76.67 | Alice |
| Projects | project_id | Account | 3,580 ÷ 3 ≈ 1,193.33 | Alpha |

To inspect an intermediate result, keep the `WITH` definitions and replace the final query. In C2, ending with `SELECT * FROM account_summary` shows all three account totals.

Run `steps.sql` in the [exercise files](https://sunboogermany.github.io/courses/practical-sql/week-04-practice/) to inspect the rows and amounts at each step.

### SQLite references

- [WITH and CTEs](https://www.sqlite.org/lang_with.html) · [Subqueries, EXISTS and IN](https://www.sqlite.org/lang_expr.html) · [Joins](https://www.sqlite.org/lang_select.html)
- [Aggregate functions](https://www.sqlite.org/lang_aggfunc.html) · [COALESCE](https://www.sqlite.org/lang_corefunc.html) · [Query plans](https://www.sqlite.org/eqp.html)

<!-- ko -->

## 평균보다 많이 산 고객은 누구일까?

Alice가 두 번, Bob이 한 번 주문했습니다. 아래는 완료한 주문에서 환불액을 뺀 값입니다. 매출 보고서에서 두 사람을 어떤 평균과 비교해야 할까요?

| 고객 | 주문 번호 | 주문액 | 환불액 | 순매출 |
| --- | ---: | ---: | ---: | ---: |
| Alice | 101 | 50 | 15 | 35 |
| Alice | 102 | 90 | 0 | 90 |
| Bob | 103 | 80 | 20 | 60 |

주문 한 건당 평균은 185 ÷ 3 ≈ 61.67입니다. 고객 한 명당 평균은 (125 + 60) ÷ 2 = 92.5입니다. 총액은 같아도 분모가 다릅니다.

이번에는 주문 품목과 환불 기록부터 고객별 순매출까지 직접 계산합니다. 각 단계에서 평균에 들어갈 한 행이 무엇을 뜻하는지 확인합니다.

<!-- lecture-page -->

## 주문 네 건과 품목 여섯 줄

먼저 작은 주문표에서 시작합니다. `orders`에는 주문이 한 건씩, `order_items`에는 주문에 포함된 상품이 한 줄씩 기록됩니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### orders

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | cancelled |
| 104 | 2 | completed |

</div>

<div markdown="1">

### order_items

| order_id | product | quantity | unit_price |
| ---: | --- | ---: | ---: |
| 101 | A | 2 | 10 |
| 101 | B | 1 | 30 |
| 102 | C | 3 | 20 |
| 103 | A | 1 | 10 |
| 104 | B | 2 | 30 |
| 104 | C | 1 | 20 |

</div>

</div>

101번은 상품 A 두 개와 B 한 개입니다. 수량은 2 + 1 = 3개이고 주문액은 2 × 10 + 1 × 30 = 50입니다. 같은 방법으로 104번을 계산해 보세요.

<!-- lecture-page -->

## 3주차 복습 · 괄호 안의 조회문

```sql
SELECT o.order_id, i.total_units, i.order_revenue
FROM orders o
LEFT JOIN (
    SELECT order_id, SUM(quantity) AS total_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM order_items GROUP BY order_id
) i ON i.order_id = o.order_id
ORDER BY o.order_id;
```

| order_id | total_units | order_revenue |
| ---: | ---: | ---: |
| 101 | 3 | 50 |
| 102 | 3 | 60 |
| 103 | 1 | 10 |
| 104 | 3 | 80 |

다른 SQL 문 안에 들어 있는 조회문을 서브쿼리라고 합니다. 여기서는 괄호 안의 쿼리가 품목 여섯 줄을 주문 네 건으로 묶고, 바깥 쿼리가 그 결과를 `i`라는 이름으로 사용합니다.

<!-- lecture-page -->

## WITH로 중간 결과에 이름 붙이기

```sql
WITH order_summary AS (
    SELECT order_id, SUM(quantity) AS total_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM order_items
    GROUP BY order_id
)
SELECT * FROM order_summary ORDER BY order_id;
```

| order_id | total_units | order_revenue |
| ---: | ---: | ---: |
| 101 | 3 | 50 |
| 102 | 3 | 60 |
| 103 | 1 | 10 |
| 104 | 3 | 80 |

`WITH`로 정의한 `order_summary`를 공통 테이블 표현식(CTE)이라고 합니다. 이 이름은 지금 실행하는 한 문장에서만 유효합니다.

주문 번호가 한 번씩 나오는지 먼저 확인합니다. 여기서는 `order_id`가 키이고 결과는 네 행입니다.

<!-- lecture-page -->

## 문제 1 · 완료 주문의 수량과 금액

품목을 주문별로 집계하는 CTE를 작성하세요. 완료 주문의 번호, 총수량, 주문액을 주문액이 큰 순으로 출력하세요.

```sql
WITH order_summary AS (
    SELECT order_id, SUM(quantity) AS total_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM order_items GROUP BY order_id
)
SELECT o.order_id, s.total_units, s.order_revenue
FROM orders o
LEFT JOIN order_summary s ON s.order_id = o.order_id
WHERE o.status = 'completed'
ORDER BY s.order_revenue DESC, o.order_id;
```

| order_id | total_units | order_revenue |
| ---: | ---: | ---: |
| 104 | 3 | 80 |
| 102 | 3 | 60 |
| 101 | 3 | 50 |

104번은 2 × 30 + 1 × 20 = 80입니다. 취소된 103번은 빠집니다.

<!-- lecture-page -->

## 같은 주문을 다시 묶을 필요가 있을까?

| 단계 | 한 행의 의미 | 행 수 | 확인할 값 |
| --- | --- | ---: | --- |
| order_items | 주문 품목 | 6 | 104번에 두 줄 |
| order_summary | 주문 | 4 | 104번에 한 줄 |
| 주문표와 연결 | 주문 | 4 | 104번의 주문액 80 |
| 완료 조건 적용 | 완료 주문 | 3 | 총주문액 190 |

두 표에서 주문 번호가 한 번씩만 나오므로 연결 후에도 주문당 한 행입니다. 바깥 쿼리는 이미 계산한 수량과 주문액을 읽으면 됩니다. 고객당 한 행이 필요할 때 다시 묶습니다.

작성할 때는 `SELECT` 다음에 `FROM`과 `JOIN`을 쓰고 그 뒤에 `WHERE`를 둡니다. 결과를 이해할 때는 먼저 연결된 행을 보고, 조건을 적용한 뒤 어떤 열을 출력할지 따져 봅니다.

<!-- lecture-page -->

## 환불이 없는 주문을 남기는 방법

한 주문을 여러 번 환불할 수 있습니다. `refunds`에서 주문별 환불액을 먼저 구합니다.

```sql
WITH refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM refunds GROUP BY order_id
)
SELECT * FROM refund_summary ORDER BY order_id;
```

<div class="lecture-columns" markdown="1">

<div markdown="1">

### refunds

| order_id | refund_amount |
| ---: | ---: |
| 101 | 10 |
| 101 | 5 |
| 104 | 20 |

</div>

<div markdown="1">

### 주문별 환불액

| order_id | refund |
| ---: | ---: |
| 101 | 15 |
| 104 | 20 |

</div>

</div>

101번의 두 환불은 10 + 5 = 15입니다. `refund_summary`의 키는 `order_id`이며 두 행이 나옵니다. 환불이 없는 102번은 이 표에 없습니다.

<!-- lecture-page -->

## 문제 2 · 완료 주문별 순매출

품목과 환불을 각각 CTE로 집계하세요. 완료 주문의 번호, 주문액, 환불액, 순매출을 주문액 내림차순으로 구하세요. 환불이 없으면 0으로 봅니다.

```sql
WITH order_summary AS (
    SELECT order_id, SUM(quantity * unit_price) AS revenue
    FROM order_items GROUP BY order_id
),
refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM refunds GROUP BY order_id
)
SELECT o.order_id, i.revenue AS order_revenue,
       COALESCE(r.refund, 0) AS refund_amount,
       i.revenue - COALESCE(r.refund, 0) AS net_revenue
FROM orders o
LEFT JOIN order_summary i ON i.order_id = o.order_id
LEFT JOIN refund_summary r ON r.order_id = o.order_id
WHERE o.status = 'completed'
ORDER BY i.revenue DESC, o.order_id;
```

<!-- lecture-page -->

## 풀이 2 · 102번의 순매출은 왜 60인가?

| order_id | order_revenue | refund_amount | net_revenue |
| ---: | ---: | ---: | ---: |
| 104 | 80 | 20 | 60 |
| 102 | 60 | 0 | 60 |
| 101 | 50 | 15 | 35 |

`WITH`는 한 번만 쓰고, 두 CTE 사이를 쉼표로 구분합니다. 각 요약표의 주문 번호에 중복이 없으므로 두 표를 연결해도 주문은 한 번씩만 나옵니다.

환불 표와 `INNER JOIN`하면 102번이 사라집니다. `LEFT JOIN`을 쓰면 102번은 남고 환불액이 `NULL`이 됩니다. 이대로 빼면 `60 - NULL`도 `NULL`입니다.

`COALESCE`는 첫 번째로 만난 널이 아닌 값을 돌려줍니다. 여기서는 환불 기록이 없으면 0을 사용합니다. 순매출 합계는 190 − 35 = 155입니다.

<!-- lecture-page -->

## 주문 목록에서 구매 고객 명단으로

구매 고객에게 안내할 명단을 만듭니다. 주문을 두 번 한 고객도 명단에는 한 번만 나와야 합니다. 이번에는 David의 취소 주문이 추가된 `activity`를 사용합니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### customers

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |
| 4 | David |

</div>

<div markdown="1">

### activity

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | cancelled |
| 104 | 2 | completed |
| 105 | 4 | cancelled |

</div>

</div>

Alice는 두 건을 완료했고 Bob은 한 건을 취소하고 한 건을 완료했습니다. Charlie는 주문 내역이 없고 David는 주문을 취소했습니다.

<!-- lecture-page -->

## 주문을 붙이면 Alice가 두 번 나오는 이유

```sql
SELECT c.customer_id, c.name, o.order_id
FROM customers c
JOIN activity o ON o.customer_id = c.customer_id
WHERE o.status = 'completed'
ORDER BY c.customer_id, o.order_id;
```

| customer_id | name | order_id |
| ---: | --- | ---: |
| 1 | Alice | 101 |
| 1 | Alice | 102 |
| 2 | Bob | 104 |

주문 번호가 필요한 배송 내역에는 세 행이 맞습니다. 고객 명단에 필요한 정보는 ‘이 고객에게 완료 주문이 있는가?’입니다.

`EXISTS`는 괄호 안의 조회 결과에 한 행이라도 있으면 참입니다. SQLite는 참을 1, 거짓을 0으로 표시합니다. 일치하는 주문을 모두 명단에 붙이지 않아도 됩니다.

<!-- lecture-page -->

## 문제 3 · 구매를 완료한 고객

완료 주문이 한 건이라도 있는 고객의 번호와 이름을 한 번씩 출력하세요. `EXISTS`를 사용하세요.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM activity o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'completed'
)
ORDER BY c.customer_id;
```

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |

`SELECT 1`은 일치하는 행마다 상수 1을 반환합니다. `EXISTS`는 그 값이 무엇이든 행이 있는지만 봅니다. Alice의 주문 두 건은 고객 한 명을 통과시킵니다.

<!-- lecture-page -->

## 누구의 주문을 검사하고 있는가?

```sql
SELECT c.name,
       EXISTS (SELECT 1 FROM activity o
               WHERE o.status = 'completed') AS any_customer,
       EXISTS (SELECT 1 FROM activity o
               WHERE o.customer_id = c.customer_id
                 AND o.status = 'completed') AS this_customer
FROM customers c
ORDER BY c.customer_id;
```

| name | any_customer | this_customer |
| --- | ---: | ---: |
| Alice | 1 | 1 |
| Bob | 1 | 1 |
| Charlie | 1 | 0 |
| David | 1 | 0 |

첫 열의 검사는 전체 표에 완료 주문이 있는지 묻습니다. 두 번째 검사는 바깥 행의 `c.customer_id`를 참조합니다. 이처럼 안쪽 조회가 바깥 행의 값에 의존하면 상관 서브쿼리라고 합니다.

<!-- lecture-page -->

## 문제 4 · 완료 주문이 없는 고객

주문한 적이 없거나 취소만 한 고객의 번호와 이름을 구하세요.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM activity o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'completed'
)
ORDER BY c.customer_id;
```

| customer_id | name |
| ---: | --- |
| 3 | Charlie |
| 4 | David |

Charlie는 주문이 없습니다. David는 주문 105번이 있지만 완료 조건을 만족하지 못합니다. 두 사람 모두 안쪽 쿼리의 결과가 0행입니다.

완료 조건을 지우면 어떤 주문도 없는 Charlie만 남습니다.

<!-- lecture-page -->

## 문제 5 · 고객을 찾을 수 없는 주문

가져온 주문 중 등록 고객과 연결할 수 없는 행의 모든 열을 출력하세요. 고객 번호가 빈 주문도 포함하세요.

| order_id | customer_id | status |
| ---: | ---: | --- |
| 901 | 1 | completed |
| 902 | 9 | completed |
| 903 | NULL | cancelled |

```sql
SELECT o.*
FROM inbox o
WHERE NOT EXISTS (
    SELECT 1 FROM customers c
    WHERE c.customer_id = o.customer_id
)
ORDER BY o.order_id;
```

`o.*`는 별칭이 `o`인 표의 모든 열을 뜻합니다. 어떤 행이 남을지는 `WHERE`가 결정합니다.

<!-- lecture-page -->

## 풀이 5 · 번호 누락과 등록 누락의 차이

| order_id | customer_id | status |
| ---: | ---: | --- |
| 902 | 9 | completed |
| 903 | NULL | cancelled |

주문 902번에는 번호 9가 있지만 고객 명부에는 1부터 4까지만 있습니다. 주문 903번은 번호 자체가 비어 있어 어떤 고객과도 등호 비교가 참이 되지 않습니다.

| 점검 목적 | 찾을 주문 | 후속 확인 |
| --- | --- | --- |
| 고객 번호 누락 | 903 | 주문 원본에서 번호 확인 |
| 미등록 번호 | 902 | 고객 명부의 누락 여부 확인 |

미등록 번호만 찾으려면 바깥 조건에 `o.customer_id IS NOT NULL`을 함께 적용합니다. `inbox`는 검증 전 자료라 외래키 제약을 두지 않았습니다.

<!-- lecture-page -->

## 차단 목록에 NULL이 들어 있다면

`blocked`의 값은 2와 `NULL`입니다. 두 방법으로 각 고객이 차단 목록에 없는지 검사합니다.

```sql
SELECT c.customer_id, c.name,
       c.customer_id NOT IN (SELECT customer_id FROM blocked)
           AS not_in_list,
       NOT EXISTS (SELECT 1 FROM blocked b
                   WHERE b.customer_id = c.customer_id)
           AS no_match
FROM customers c
ORDER BY c.customer_id;
```

| customer_id | name | not_in_list | no_match |
| ---: | --- | --- | ---: |
| 1 | Alice | NULL | 1 |
| 2 | Bob | 0 | 0 |
| 3 | Charlie | NULL | 1 |
| 4 | David | NULL | 1 |

1은 2와 다르지만 `NULL`과 다른지는 알 수 없습니다. `NOT IN`의 결과가 `NULL`이면 `WHERE`를 통과하지 못합니다.

<!-- lecture-page -->

## 문제 6 · 차단되지 않은 고객

명시적으로 차단된 고객만 제외하세요. 차단 목록의 빈 번호는 무시하고 남은 고객의 번호와 이름을 출력하세요.

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM blocked b
    WHERE b.customer_id = c.customer_id
)
ORDER BY c.customer_id;
```

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 3 | Charlie |
| 4 | David |

Bob의 번호 2에만 같은 번호가 있습니다. 명부의 고객 번호는 모두 값이 있으므로 `NOT IN`을 쓸 때도 안쪽에서 `WHERE customer_id IS NOT NULL`로 빈 값을 제거하면 세 명이 남습니다.

<!-- lecture-page -->

## 한 값을 돌려주는 서브쿼리

직원 번호 1~3의 평균 연봉을 각 직원 옆에 표시합니다. 한 값을 쓰는 자리에 넣는 조회문을 스칼라 서브쿼리라고 합니다.

```sql
SELECT e.name, e.salary,
       (SELECT AVG(salary) FROM employees
        WHERE employee_id <= 3) AS avg_salary
FROM employees e
WHERE e.employee_id <= 3
ORDER BY e.employee_id;
```

| name | salary | avg_salary |
| --- | ---: | ---: |
| Alice | 120000 | 103333.33 |
| Bob | 90000 | 103333.33 |
| Charlie | 100000 | 103333.33 |

연봉 합계 310,000을 세 명으로 나누면 약 103,333.33입니다. 이 표에서는 소수 둘째 자리까지 표시합니다. 비교할 때는 원래 평균을 씁니다.

<!-- lecture-page -->

## 문제 7 · 전체 평균을 넘는 직원

스칼라 서브쿼리로 네 명의 평균 연봉을 넘는 직원의 이름과 연봉을 구하세요.

| employee_id | name | department | salary |
| ---: | --- | --- | ---: |
| 1 | Alice | Engineering | 120000 |
| 2 | Bob | Engineering | 90000 |
| 3 | Charlie | Finance | 100000 |
| 4 | David | Finance | 80000 |

```sql
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(salary) FROM employees)
ORDER BY e.salary DESC;
```

| name | salary |
| --- | ---: |
| Alice | 120000 |
| Charlie | 100000 |

<!-- lecture-page -->

## 평균을 직원 수만큼 계산할까?

(120,000 + 90,000 + 100,000 + 80,000) ÷ 4 = 97,500입니다. David가 포함되자 평균이 내려가서 Charlie의 연봉 100,000도 기준을 넘습니다.

문제 7의 안쪽 쿼리는 바깥 직원의 열을 읽지 않습니다. SQLite는 이 비상관 서브쿼리의 결과를 한 번 구해 필요할 때 다시 씁니다.

| 스칼라 위치의 조회 결과 | SQLite가 사용하는 값 |
| --- | --- |
| 한 열, 한 행 | 해당 값 |
| 한 열, 0행 | NULL |
| 한 열, 여러 행 | 첫 행의 값 |

여러 행 중 첫 행에 의존하면 정렬 기준에 따라 답이 달라집니다. 전체 평균처럼 값 하나가 필요하면 `GROUP BY` 없이 `AVG`를 적용해 한 행을 만듭니다.

<!-- lecture-page -->

## 문제 8 · 소속 부서 평균과 비교

자기 부서 평균보다 연봉이 높은 직원의 이름, 부서, 연봉을 상관 서브쿼리로 구하세요.

```sql
SELECT e.name, e.department, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(p.salary) FROM employees p
    WHERE p.department = e.department
)
ORDER BY e.salary DESC;
```

| name | department | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Charlie | Finance | 100000 |

바깥 직원 `e`가 Alice이면 안쪽의 `p`는 Engineering 두 명입니다. (120,000 + 90,000) ÷ 2 = 105,000입니다. Charlie의 기준은 Finance 두 명의 평균 90,000입니다.

<!-- lecture-page -->

## 문제 9 · 부서별 기준값을 표로 만들기

부서 평균을 CTE로 구하고, 그 평균을 넘는 직원의 이름, 부서, 연봉과 비교에 쓴 평균을 출력하세요.

```sql
WITH dept_avg AS (
    SELECT department, AVG(salary) AS mean_salary
    FROM employees GROUP BY department
)
SELECT e.name, e.department, e.salary, d.mean_salary
FROM employees e
JOIN dept_avg d ON d.department = e.department
WHERE e.salary > d.mean_salary
ORDER BY e.salary DESC;
```

| name | department | salary | mean_salary |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 105000 |
| Charlie | Finance | 100000 | 90000 |

`dept_avg`의 키는 `department`이고 두 행이 나옵니다. 네 직원에게 각각 한 행이 연결됩니다. 문제 8과 같은 두 명이 남습니다.

<!-- lecture-page -->

## 부서별 평균에서 CTE가 해 주는 일

| 부서 | 계산에 포함한 연봉 | 평균 | 통과한 직원 |
| --- | --- | ---: | --- |
| Engineering | 120,000 + 90,000 | 105,000 | Alice |
| Finance | 100,000 + 80,000 | 90,000 | Charlie |

문제 8에서는 직원의 부서가 바뀌면 비교할 집단도 바뀝니다. 문제 9에서는 부서별 평균표를 따로 확인할 수 있습니다. 이 명부에서는 부서 이름으로 각 직원을 해당 부서의 평균과 연결합니다.

`WITH`는 중간 결과에 이름을 붙입니다. 데이터베이스가 이 결과를 언제 저장할지는 실행 계획에 따라 달라집니다. 성능을 비교할 때는 같은 데이터와 결과를 기준으로 `EXPLAIN QUERY PLAN`에서 표를 읽는 방식을 확인합니다.

<!-- lecture-page -->

## CROSS JOIN으로 가능한 조합 만들기

담당자 두 명이 각각 세 지역을 검토해야 합니다. `reps`는 담당자 명단이고 `regions`는 지역 목록입니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### reps

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |

</div>

<div markdown="1">

### regions

| region |
| --- |
| East |
| West |
| South |

</div>

</div>

`CROSS JOIN`에 연결 조건을 두지 않으면 왼쪽의 각 행에 오른쪽의 모든 행을 붙입니다. 두 명이 지역 세 곳을 맡으면 2 × 3 = 6행이 됩니다.

`LEFT JOIN`은 오른쪽에 짝이 없어도 왼쪽 행을 남깁니다. 모든 조합을 만들 때는 어느 한 표가 비어 있으면 만들 수 있는 조합도 0개입니다.

<!-- lecture-page -->

## 문제 10 · 담당자와 지역의 모든 쌍

담당자별로 모든 지역을 한 번씩 배정하세요. 담당자 번호, 이름, 지역을 번호순, 지역명순으로 출력하세요.

```sql
SELECT p.id, p.name, r.region
FROM reps p
CROSS JOIN regions r
ORDER BY p.id, r.region;
```

| id | name | region |
| ---: | --- | --- |
| 1 | Alice | East |
| 1 | Alice | South |
| 1 | Alice | West |
| 2 | Bob | East |
| 2 | Bob | South |
| 2 | Bob | West |

두 담당자는 각각 세 번, 각 지역은 두 번 나옵니다. 담당자가 100명, 지역이 30곳이면 3,000행이 됩니다.

<!-- lecture-page -->

## 문제 11 · 전체 평균을 옆에 붙이기

모든 직원의 이름, 연봉, 전체 평균과 차이(연봉에서 평균을 뺀 값)를 출력하세요. 평균은 한 행짜리 CTE로 만드세요.

```sql
WITH company_avg AS (
    SELECT AVG(salary) AS avg_salary FROM employees
)
SELECT e.name, e.salary, a.avg_salary,
       e.salary - a.avg_salary AS difference
FROM employees e
CROSS JOIN company_avg a
ORDER BY e.employee_id;
```

| name | salary | avg_salary | difference |
| --- | ---: | ---: | ---: |
| Alice | 120000 | 97500 | 22500 |
| Bob | 90000 | 97500 | -7500 |
| Charlie | 100000 | 97500 | 2500 |
| David | 80000 | 97500 | -17500 |

`company_avg`는 한 행입니다. 4 × 1 = 4행이며 네 차이의 합은 0입니다.

<!-- lecture-page -->

## 문제 12 · 판매계획의 빈 양식

제품 A와 B를 각각 Korea, US, Europe에 배정하는 판매계획을 만드세요. 제품과 지역의 조합을 빠짐없이 제품명순, 지역명순으로 출력하세요.

```sql
SELECT p.product, m.region
FROM products p
CROSS JOIN markets m
ORDER BY p.product, m.region;
```

| product | region |
| --- | --- |
| A | Europe |
| A | Korea |
| A | US |
| B | Europe |
| B | Korea |
| B | US |

판매 기록이 한 건도 없어도 계획표에는 여섯 행이 필요합니다. 월별로 12개월을 추가하면 6 × 12 = 72행입니다.

<!-- lecture-page -->

## 서브쿼리와 JOIN을 고르는 기준

| 필요한 정보 | 이번 강의의 예 | SQL에서 맡는 역할 |
| --- | --- | --- |
| 존재 여부 | 주문을 한 적이 있는가? | EXISTS |
| 누락 여부 | 고객 번호가 명부에 없는가? | NOT EXISTS |
| 기준값 하나 | 전체 평균 연봉 | 스칼라 서브쿼리 |
| 열을 가져올 대상 | 각 직원의 부서 평균 | JOIN |
| 빠뜨리면 안 되는 행 | 환불이 없는 주문 | LEFT JOIN |
| 모든 조합 | 제품별 판매 지역 | CROSS JOIN |
| 먼저 계산할 표 | 주문별 품목 합계 | CTE 또는 서브쿼리 |

한 쿼리 안에서 여러 역할이 필요할 수 있습니다. 주문별 합계를 CTE로 만들고, 그 표를 주문에 연결한 뒤 고객별 금액과 평균을 비교하는 식입니다.

<!-- lecture-page -->

## 종합 A · 평균을 넘는 고객의 순매출

완료 주문이 있는 활성 고객만 대상으로 합니다. 고객별 순매출을 계산하고, 대상 고객의 평균을 넘는 고객만 구하세요. 환불 기록이 없으면 환불액은 0입니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### shop_customers

| customer_id | customer_name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 0 |

</div>

<div markdown="1">

### shop_orders

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 2 | completed |
| 104 | 2 | cancelled |
| 105 | 4 | completed |

</div>

</div>

고객명, 완료 주문 수, 총주문액, 총환불액, 순매출을 순매출 내림차순으로 출력합니다. 처음의 `orders`와 다른 사례이므로 `shop_`으로 시작하는 표를 사용합니다.

<!-- lecture-page -->

## A의 품목과 환불 기록

<div class="lecture-columns" markdown="1">

<div markdown="1">

### shop_items

| order_id | quantity | unit_price |
| ---: | ---: | ---: |
| 101 | 2 | 20 |
| 101 | 1 | 10 |
| 102 | 3 | 30 |
| 103 | 2 | 40 |
| 105 | 5 | 20 |

</div>

<div markdown="1">

### shop_refunds

| order_id | refund_amount |
| ---: | ---: |
| 101 | 10 |
| 101 | 5 |
| 103 | 20 |

</div>

</div>

완료 주문에는 품목이 한 줄 이상 있습니다. 주문 101번은 품목 두 줄과 환불 두 건입니다. 두 품목의 금액은 40과 10, 두 환불은 10과 5입니다.

주문 102번은 품목 한 줄과 환불 0건입니다. 품목이 있으면 매출을 계산할 수 있으므로 환불 기록이 없어도 90을 매출에 포함합니다.

각 표에서 주문 번호가 몇 번씩 나오는지 확인한 뒤 두 금액을 어떤 단위로 더할지 정합니다.

<!-- lecture-page -->

## A의 대상 주문과 연결 기준

```sql
SELECT o.order_id, c.customer_name
FROM shop_orders o
JOIN shop_customers c USING (customer_id)
WHERE c.active = 1 AND o.status = 'completed'
ORDER BY o.order_id;
```

| order_id | customer_name |
| ---: | --- |
| 101 | Alice |
| 102 | Alice |
| 103 | Bob |

두 표의 연결 열 이름이 같을 때 `USING (customer_id)`는 `ON o.customer_id = c.customer_id`와 같은 쌍을 찾습니다. `USING`에서는 공통 열을 한 번만 표시합니다.

완료 주문과 직접 연결했으므로 Charlie는 빠집니다. David는 비활성 고객입니다. 주문 수와 금액을 계산하려고 이미 주문을 가져왔으므로 완료 주문이 있는지 따로 검사할 필요가 없습니다.

<!-- lecture-page -->

## 환불만 먼저 합치면 생기는 오류

```sql
WITH refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM shop_refunds GROUP BY order_id
)
SELECT i.order_id, i.quantity * i.unit_price AS line_total,
       r.refund
FROM shop_items i
JOIN refund_summary r USING (order_id)
WHERE i.order_id = 101
ORDER BY line_total DESC;
```

| order_id | line_total | refund |
| ---: | ---: | ---: |
| 101 | 40 | 15 |
| 101 | 10 | 15 |

환불 합계 15가 두 품목에 한 번씩 붙었습니다. 이 두 행에서 주문 수를 세면 2건, 환불을 더하면 30입니다. 품목도 주문별로 먼저 묶어야 101번이 한 행으로 남습니다.

<!-- lecture-page -->

## 풀이 A1 · 주문 한 건당 한 행

활성 고객의 완료 주문별로 고객명, 주문 번호, 주문액, 환불액, 순매출을 구하세요. 품목별 수량과 단가를 곱해 합산하고, 환불이 없으면 0으로 계산하세요.

```sql
WITH item_summary AS (
    SELECT order_id, SUM(quantity * unit_price) AS gross
    FROM shop_items GROUP BY order_id
), refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM shop_refunds GROUP BY order_id
)
SELECT customer_name, order_id, gross, COALESCE(refund, 0) AS refund,
       gross - COALESCE(refund, 0) AS net
FROM shop_customers JOIN shop_orders USING (customer_id)
JOIN item_summary USING (order_id)
LEFT JOIN refund_summary USING (order_id)
WHERE active = 1 AND status = 'completed'
ORDER BY order_id;
```

<!-- lecture-page -->

## A1 검산 · 어느 단계에서 행이 줄었을까?

| customer_name | order_id | gross | refund | net |
| --- | ---: | ---: | ---: | ---: |
| Alice | 101 | 50 | 15 | 35 |
| Alice | 102 | 90 | 0 | 90 |
| Bob | 103 | 80 | 20 | 60 |

| 중간 결과 | 한 행의 의미 | 키 | 행 수 |
| --- | --- | --- | ---: |
| item_summary | 품목이 있는 주문 | order_id | 4 |
| refund_summary | 환불이 있는 주문 | order_id | 2 |
| A1 결과 | 활성 고객의 완료 주문 | order_id | 3 |
| customer_summary | 대상 고객 | customer_id | 2 |

`item_summary`에는 David의 주문 105번도 있습니다. 고객과 상태를 확인한 뒤에는 101, 102, 103번만 남습니다. 환불을 붙여도 세 행이 유지됩니다.

<!-- lecture-page -->

## A2 · 주문별 금액에서 고객별 평균으로

완료 주문이 있는 활성 고객 중 순매출이 대상 고객 평균보다 큰 사람만 출력하세요. 고객명, 완료 주문 수, 총주문액, 총환불액, 순매출을 순매출 내림차순으로 구하세요.

| customer_id | customer_name | orders | gross_revenue | total_refund | net_revenue |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Alice | 2 | 140 | 15 | 125 |
| 2 | Bob | 1 | 80 | 20 | 60 |

Alice의 순매출은 35 + 90 = 125이고 Bob은 60입니다. `customer_summary`에는 두 행이 있으므로 평균은 (125 + 60) ÷ 2 = 92.5입니다.

주문 세 건을 평균 내면 약 61.67입니다. 이 자료에서는 어느 기준을 써도 Alice만 남습니다. 마지막 행만 확인하면 잘못된 평균을 발견하기 어렵습니다.

<!-- lecture-page -->

## 풀이 A2 · 고객 평균을 기준으로 비교

```sql
WITH item_summary AS (
    SELECT order_id, SUM(quantity * unit_price) AS gross
    FROM shop_items GROUP BY order_id
), refund_summary AS (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM shop_refunds GROUP BY order_id
), customer_summary AS (
    SELECT customer_id, customer_name, COUNT(*) AS completed_order_count,
           SUM(gross) AS gross_revenue,
           SUM(COALESCE(refund, 0)) AS total_refund,
           SUM(gross - COALESCE(refund, 0)) AS net_revenue
    FROM shop_customers JOIN shop_orders USING (customer_id)
    JOIN item_summary USING (order_id)
    LEFT JOIN refund_summary USING (order_id)
    WHERE active = 1 AND status = 'completed'
    GROUP BY customer_id, customer_name
)
SELECT customer_name, completed_order_count, gross_revenue,
       total_refund, net_revenue
FROM customer_summary
WHERE net_revenue > (SELECT AVG(net_revenue) FROM customer_summary)
ORDER BY net_revenue DESC, customer_id;
```

<!-- lecture-page -->

## A2 검산 · 마지막 WHERE가 읽는 값

| customer_name | completed_order_count | gross_revenue | total_refund | net_revenue |
| --- | ---: | ---: | ---: | ---: |
| Alice | 2 | 140 | 15 | 125 |

`customer_summary`가 이미 고객별 한 행이므로 바깥 `WHERE`에서 바로 비교할 수 있습니다. `AVG(net_revenue)`는 같은 표의 두 고객에게서 기준값 하나를 구합니다.

| 비교 | 결과 |
| --- | --- |
| Alice · 125 > 92.5 | 포함 |
| Bob · 60 > 92.5 | 제외 |

전체 고객 중 Charlie에게 0을 넣으면 평균이 185 ÷ 3으로 바뀝니다. 문제에서 지정한 분모는 완료 주문을 가진 활성 고객 두 명입니다.

<!-- lecture-page -->

## 종합 B · 구독 서비스의 월 순매출

활성 구독을 보유한 활성 사용자 중 월 순매출이 대상 사용자 평균을 넘는 사람을 찾으세요. 구독 상태와 사용자 상태를 각각 확인합니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### users

| user_id | user_name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 1 |
| 5 | Emma | 0 |

</div>

<div markdown="1">

### subscriptions

| subscription_id | user_id | status |
| ---: | ---: | --- |
| 201 | 1 | active |
| 202 | 1 | active |
| 203 | 2 | active |
| 204 | 3 | cancelled |
| 205 | 4 | active |
| 206 | 5 | active |

</div>

</div>

사용자 이름, 활성 구독 수, 월 총매출, 크레딧 합계와 월 순매출을 월 순매출 내림차순으로 표시하세요. 크레딧은 청구 금액에서 차감합니다.

<!-- lecture-page -->

## B의 서비스별 월 요금

`subscription_items`의 한 행은 구독에 포함된 서비스 한 종류입니다. 수량에 월 단가를 곱하면 해당 서비스의 월 요금입니다.

| subscription_id | service | quantity | monthly_price |
| ---: | --- | ---: | ---: |
| 201 | Storage | 2 | 20 |
| 201 | API | 1 | 30 |
| 202 | Compute | 3 | 20 |
| 203 | Storage | 2 | 25 |
| 203 | API | 2 | 15 |
| 205 | Compute | 1 | 40 |
| 205 | Storage | 2 | 10 |
| 206 | API | 5 | 20 |

201번은 Storage 두 개와 API 한 개입니다. 월 요금은 2 × 20 + 1 × 30 = 70입니다. Alice에게는 202번 구독도 있습니다.

<!-- lecture-page -->

## B의 크레딧과 사용자 자격

| subscription_id | credit_amount |
| ---: | ---: |
| 201 | 10 |
| 201 | 5 |
| 203 | 20 |
| 203 | 5 |
| 206 | 10 |

`credits`에는 지급 건별로 한 행이 있습니다. 201번의 크레딧은 15, 203번은 25입니다. 202번과 205번은 지급 내역이 없으므로 0으로 처리합니다.

Charlie의 구독 204번은 취소됐습니다. Emma의 206번은 활성 구독이고 크레딧도 10이지만 사용자 계정이 비활성 상태입니다. 두 사용자 모두 평균에서 제외합니다.

<!-- lecture-page -->

## 서비스 두 줄에 크레딧 두 건을 붙이면

```sql
SELECT i.subscription_id, i.service,
       i.quantity * i.monthly_price AS line_total, c.credit_amount
FROM subscription_items i
JOIN credits c USING (subscription_id)
WHERE i.subscription_id = 201
ORDER BY i.service DESC, c.credit_amount DESC;
```

| subscription_id | service | line_total | credit_amount |
| ---: | --- | ---: | ---: |
| 201 | Storage | 40 | 10 |
| 201 | Storage | 40 | 5 |
| 201 | API | 30 | 10 |
| 201 | API | 30 | 5 |

각 서비스마다 크레딧 두 건이 붙어 월 요금이 140, 크레딧이 30으로 보입니다. 실제 월 순매출은 70 − 15 = 55입니다. 구독 번호를 기준으로 두 표를 따로 집계합니다.

<!-- lecture-page -->

## 풀이 B1 · 구독 한 건당 한 행

활성 사용자의 활성 구독마다 사용자명, 구독 번호, 월 요금, 크레딧과 월 순매출을 구하세요. 요금은 수량과 월 단가의 곱을 합산하고 크레딧이 없으면 0을 쓰세요.

```sql
WITH item_summary AS (
    SELECT subscription_id, SUM(quantity * monthly_price) AS gross
    FROM subscription_items GROUP BY subscription_id
), credit_summary AS (
    SELECT subscription_id, SUM(credit_amount) AS credit
    FROM credits GROUP BY subscription_id
)
SELECT user_name, subscription_id, gross, COALESCE(credit, 0) AS credit,
       gross - COALESCE(credit, 0) AS net
FROM users JOIN subscriptions USING (user_id)
JOIN item_summary USING (subscription_id)
LEFT JOIN credit_summary USING (subscription_id)
WHERE active = 1 AND status = 'active'
ORDER BY subscription_id;
```

<!-- lecture-page -->

## B1 검산 · 활성 구독 네 건과 사용자 세 명

| user_name | subscription_id | gross | credit | net |
| --- | ---: | ---: | ---: | ---: |
| Alice | 201 | 70 | 15 | 55 |
| Alice | 202 | 60 | 0 | 60 |
| Bob | 203 | 80 | 25 | 55 |
| David | 205 | 60 | 0 | 60 |

| 중간 결과 | 한 행의 의미 | 키 | 행 수 |
| --- | --- | --- | ---: |
| item_summary | 서비스가 있는 구독 | subscription_id | 5 |
| credit_summary | 크레딧을 받은 구독 | subscription_id | 3 |
| B1 결과 | 대상 구독 | subscription_id | 4 |
| user_summary | 대상 사용자 | user_id | 3 |

Alice의 구독은 201번과 202번입니다. 사용자당 한 행에 구독 번호 하나를 표시하면 어느 구독인지 알 수 없습니다. 구독 수 2와 합계 115를 표시합니다.

<!-- lecture-page -->

## B2 · 평균에 들어갈 사용자 선택

활성 구독이 있는 활성 사용자 중 월 순매출이 대상 평균을 넘는 사용자만 구하세요. 이름, 활성 구독 수, 월 총매출, 크레딧 합계와 월 순매출을 월 순매출 내림차순으로 출력하세요.

| user_id | user_name | subscriptions | gross | total_credit | net |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Alice | 2 | 130 | 15 | 115 |
| 2 | Bob | 1 | 80 | 25 | 55 |
| 4 | David | 1 | 60 | 0 | 60 |

사용자별 월 순매출은 115, 55, 60입니다. 합계 230을 세 명으로 나누면 약 76.67입니다. 이 기준은 반올림하기 전에 비교합니다.

구독 네 건으로 나누면 57.5가 됩니다. 이때 David까지 통과하므로 분모가 결과를 바꿉니다.

<!-- lecture-page -->

## 풀이 B2 · 사용자별 월 순매출과 평균

```sql
WITH item_summary AS (
    SELECT subscription_id, SUM(quantity * monthly_price) AS gross
    FROM subscription_items GROUP BY subscription_id
), credit_summary AS (
    SELECT subscription_id, SUM(credit_amount) AS credit
    FROM credits GROUP BY subscription_id
), user_summary AS (
    SELECT user_id, user_name, COUNT(*) AS active_subscription_count,
           SUM(gross) AS gross_monthly_revenue,
           SUM(COALESCE(credit, 0)) AS total_credit,
           SUM(gross - COALESCE(credit, 0)) AS net_monthly_revenue
    FROM users JOIN subscriptions USING (user_id)
    JOIN item_summary USING (subscription_id)
    LEFT JOIN credit_summary USING (subscription_id)
    WHERE active = 1 AND status = 'active'
    GROUP BY user_id, user_name
)
SELECT user_name, active_subscription_count, gross_monthly_revenue,
       total_credit, net_monthly_revenue
FROM user_summary
WHERE net_monthly_revenue > (SELECT AVG(net_monthly_revenue) FROM user_summary)
ORDER BY net_monthly_revenue DESC, user_id;
```

<!-- lecture-page -->

## B2 검산 · 비활성 사용자를 빼는 시점

| user_name | active_subscription_count | gross_monthly_revenue | total_credit | net_monthly_revenue |
| --- | ---: | ---: | ---: | ---: |
| Alice | 2 | 130 | 15 | 115 |

Emma의 월 요금은 5 × 20 = 100이고 크레딧은 10입니다. 사용자 상태를 마지막 출력 단계에서만 확인하면 Emma의 90이 평균에 들어갈 수 있습니다.

| 평균의 대상 | 계산 | 평균 |
| --- | --- | ---: |
| 활성 구독이 있는 활성 사용자 | (115 + 55 + 60) ÷ 3 | 76.67 |
| Emma까지 포함 | (115 + 55 + 60 + 90) ÷ 4 | 80 |

`user_summary`에서 두 상태를 모두 확인하면 평균과 출력에 같은 사용자 집합을 쓰게 됩니다.

<!-- lecture-page -->

## 종합 C · 프로젝트를 완료한 고객사

완료 프로젝트가 있는 활성 고객사 중 순매출이 대상 고객사 평균 이상인 곳을 찾으세요. 여기서는 평균과 같은 값도 통과합니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### accounts

| account_id | account_name | active |
| ---: | --- | ---: |
| 1 | Alpha | 1 |
| 2 | Beta | 1 |
| 3 | Gamma | 1 |
| 4 | Delta | 0 |

</div>

<div markdown="1">

### projects

| project_id | account_id | status |
| ---: | ---: | --- |
| 301 | 1 | completed |
| 302 | 1 | completed |
| 303 | 2 | completed |
| 304 | 2 | ongoing |
| 305 | 3 | completed |
| 306 | 4 | completed |

</div>

</div>

고객사 이름, 완료 프로젝트 수, 총작업 매출, 총할인액과 순매출을 순매출이 큰 순으로 표시하세요. 진행 중인 304번과 비활성 고객사 Delta의 306번을 구분해 보세요.

<!-- lecture-page -->

## C의 작업 기록과 할인 내역

<div class="lecture-columns" markdown="1">

<div markdown="1">

### work_logs

| project_id | hours | hourly_rate |
| ---: | ---: | ---: |
| 301 | 10 | 100 |
| 301 | 5 | 120 |
| 302 | 8 | 100 |
| 303 | 4 | 150 |
| 303 | 6 | 100 |
| 305 | 5 | 80 |
| 306 | 10 | 100 |

</div>

<div markdown="1">

### discounts

| project_id | discount_amount |
| ---: | ---: |
| 301 | 100 |
| 301 | 50 |
| 303 | 200 |
| 305 | 50 |
| 305 | 20 |

</div>

</div>

작업 매출은 각 작업의 시간에 그 작업의 시간당 단가를 곱한 뒤 합산합니다. 301번은 10 × 100 + 5 × 120 = 1,600입니다. 시간당 단가가 달라서 먼저 시간을 합치면 안 됩니다.

할인 두 건은 100 + 50 = 150입니다. 할인 내역이 없는 302번도 매출 800을 전부 반영합니다.

<!-- lecture-page -->

## 풀이 C1 · 프로젝트별 매출과 할인

활성 고객사의 완료 프로젝트별로 고객사명, 프로젝트 번호, 작업 매출, 할인액, 순매출을 구하세요. 작업별 시간과 단가의 곱을 합산하고 할인이 없으면 0으로 표시하세요.

```sql
WITH work_summary AS (
    SELECT project_id, SUM(hours * hourly_rate) AS gross
    FROM work_logs GROUP BY project_id
), discount_summary AS (
    SELECT project_id, SUM(discount_amount) AS discount
    FROM discounts GROUP BY project_id
)
SELECT account_name, project_id, gross, COALESCE(discount, 0) AS discount,
       gross - COALESCE(discount, 0) AS net
FROM accounts JOIN projects USING (account_id)
JOIN work_summary USING (project_id)
LEFT JOIN discount_summary USING (project_id)
WHERE active = 1 AND status = 'completed'
ORDER BY project_id;
```

<!-- lecture-page -->

## C1 검산 · 할인 없는 302번을 확인하는 이유

| account_name | project_id | gross | discount | net |
| --- | ---: | ---: | ---: | ---: |
| Alpha | 301 | 1600 | 150 | 1450 |
| Alpha | 302 | 800 | 0 | 800 |
| Beta | 303 | 1200 | 200 | 1000 |
| Gamma | 305 | 400 | 70 | 330 |

| 중간 결과 | 한 행의 의미 | 키 | 행 수 |
| --- | --- | --- | ---: |
| work_summary | 작업 기록이 있는 프로젝트 | project_id | 5 |
| discount_summary | 할인을 받은 프로젝트 | project_id | 3 |
| C1 결과 | 대상 프로젝트 | project_id | 4 |
| account_summary | 대상 고객사 | account_id | 3 |

할인표와 내부 조인하면 302번이 빠집니다. Alpha의 순매출이 2,250에서 1,450으로 줄고 전체 평균도 바뀝니다.

<!-- lecture-page -->

## C2 · 평균을 구할 때 필요한 세 행

완료 프로젝트가 있는 활성 고객사 중 순매출이 대상 평균 이상인 곳만 출력하세요. 고객사명, 완료 프로젝트 수, 총작업 매출, 총할인액과 순매출을 순매출 내림차순으로 구하세요.

| account_id | account_name | projects | gross_revenue | total_discount | net_revenue |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | Alpha | 2 | 2400 | 150 | 2250 |
| 2 | Beta | 1 | 1200 | 200 | 1000 |
| 3 | Gamma | 1 | 400 | 70 | 330 |

Alpha의 순매출은 1,450 + 800 = 2,250입니다. Beta는 1,000, Gamma는 330이므로 고객사 평균은 3,580 ÷ 3 ≈ 1,193.33입니다.

프로젝트 네 건의 평균 895를 기준으로 삼으면 Beta까지 통과합니다.

<!-- lecture-page -->

## 풀이 C2 · 평균 이상인 고객사

```sql
WITH work_summary AS (
    SELECT project_id, SUM(hours * hourly_rate) AS gross
    FROM work_logs GROUP BY project_id
), discount_summary AS (
    SELECT project_id, SUM(discount_amount) AS discount
    FROM discounts GROUP BY project_id
), account_summary AS (
    SELECT account_id, account_name, COUNT(*) AS completed_project_count,
           SUM(gross) AS gross_revenue,
           SUM(COALESCE(discount, 0)) AS total_discount,
           SUM(gross - COALESCE(discount, 0)) AS net_revenue
    FROM accounts JOIN projects USING (account_id)
    JOIN work_summary USING (project_id)
    LEFT JOIN discount_summary USING (project_id)
    WHERE active = 1 AND status = 'completed'
    GROUP BY account_id, account_name
)
SELECT account_name, completed_project_count, gross_revenue,
       total_discount, net_revenue
FROM account_summary
WHERE net_revenue >= (SELECT AVG(net_revenue) FROM account_summary)
ORDER BY net_revenue DESC, account_id;
```

<!-- lecture-page -->

## C2 검산 · 합계의 평균을 구하는 두 단계

| account_name | completed_project_count | gross_revenue | total_discount | net_revenue |
| --- | ---: | ---: | ---: | ---: |
| Alpha | 2 | 2400 | 150 | 2250 |

같은 조회 단계에 `AVG(SUM(...))`처럼 일반 집계 함수를 겹쳐 쓰면 SQLite에서 오류가 납니다. 안쪽 CTE에서 고객사별 합계를 계산하고 바깥 조회의 서브쿼리에서 세 합계의 평균을 구합니다.

| 평균을 계산할 때 읽은 행 | Alpha에 적용할 기준 |
| --- | ---: |
| Alpha 고객사 한 행 | 2,250 |
| Alpha의 프로젝트 두 행 | 1,125 |
| 대상 고객사 세 행 | 1,193.33 |

평균을 구하는 조회에 현재 고객사 번호 조건을 넣으면 비교 대상이 그 고객사로 좁혀집니다. 세 고객사 모두 같은 평균과 비교해야 합니다.

<!-- lecture-page -->

## 문제 19 · 평균과 같은 값의 처리

A, B, C의 순매출이 각각 80, 100, 120입니다. 각 행에 평균 초과 여부와 평균 이상 여부를 1 또는 0으로 표시하세요.

```sql
WITH trial(label, net) AS (
    VALUES ('A', 80), ('B', 100), ('C', 120)
)
SELECT label, net,
       net >  (SELECT AVG(net) FROM trial) AS strictly_above,
       net >= (SELECT AVG(net) FROM trial) AS at_least
FROM trial
ORDER BY label;
```

| label | net | strictly_above | at_least |
| --- | ---: | ---: | ---: |
| A | 80 | 0 | 0 |
| B | 100 | 0 | 1 |
| C | 120 | 1 | 1 |

<!-- lecture-page -->

## 경계값을 확인하는 작은 실험

`VALUES`는 괄호 하나당 한 행을 만듭니다. `trial(label, net)`은 두 열의 이름을 지정합니다. 이 CTE에는 고객을 나타내는 `label`별로 한 행씩, 모두 세 행이 있습니다.

평균은 (80 + 100 + 120) ÷ 3 = 100입니다. B가 정확히 평균이므로 두 조건의 차이를 확인할 수 있습니다.

| 문제 | 조건 | 이 실험에서 통과한 고객 |
| --- | --- | --- |
| 주문과 구독 | 평균 초과 | C |
| 프로젝트 | 평균 이상 | B, C |

종합 C의 원래 데이터에서는 평균과 같은 고객사가 없습니다. 그래서 연산자를 잘못 써도 Alpha만 나옵니다. 평균과 같은 값을 한 건 넣으면 차이가 드러납니다.

<!-- lecture-page -->

## 세 보고서의 평균 검산

| 보고서 | 먼저 묶는 키 | 평균의 단위 | 계산 | 결과 |
| --- | --- | --- | --- | --- |
| 주문 | order_id | 고객 | 185 ÷ 2 = 92.5 | Alice |
| 구독 | subscription_id | 사용자 | 230 ÷ 3 ≈ 76.67 | Alice |
| 프로젝트 | project_id | 고객사 | 3,580 ÷ 3 ≈ 1,193.33 | Alpha |

중간 결과를 확인하려면 `WITH` 부분은 유지하고 마지막 조회문만 바꿉니다. 예를 들어 C2에서 `SELECT * FROM account_summary`를 실행하면 세 고객사의 합계를 직접 볼 수 있습니다.

[실습 문제](https://sunboogermany.github.io/courses/practical-sql/week-04-practice/)의 `steps.sql`에서 각 단계의 행 수와 금액을 확인할 수 있습니다.

### SQLite 문법 참고 자료

- [WITH와 CTE](https://www.sqlite.org/lang_with.html) · [서브쿼리, EXISTS와 IN](https://www.sqlite.org/lang_expr.html) · [JOIN](https://www.sqlite.org/lang_select.html)
- [집계 함수](https://www.sqlite.org/lang_aggfunc.html) · [COALESCE](https://www.sqlite.org/lang_corefunc.html) · [실행 계획](https://www.sqlite.org/eqp.html)
