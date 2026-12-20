---
layout: "course-note"
title: "Week 3 · Joins and matching grains"
title_ko: "3주차 · JOIN과 집계 단위 맞추기"
description: "Keep customers with no orders and check why refunds can inflate sales. Reconcile orders, items and refunds before adding up revenue."
description_ko: "주문이 없는 고객을 남기고, 환불 내역을 연결할 때 주문액이 중복되는 이유를 살펴봅니다. 주문별로 품목과 환불을 집계해 고객별 매출을 검산합니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-03/"
updated: "2026-12-20"
material_label: "Week 3 lecture"
material_label_ko: "3주차 강의"
pdf_en: "/assets/courses/practical-sql/week-03-en.pdf"
pdf_ko: "/assets/courses/practical-sql/week-03-ko.pdf"
practice_note: "/courses/practical-sql/week-03-practice/"
lab_bundle: "/assets/courses/practical-sql/week-03-code.zip"
---

## How did two orders become three?

Alice placed orders 101 and 102 for a total of 600 + 400 = 1,000. After adding refund records, a report shows three orders worth 1,600.

| Order ID | Order amount | Refund ID | Refund amount |
| ---: | ---: | ---: | ---: |
| 101 | 600 | 501 | 100 |
| 101 | 600 | 502 | 50 |
| 102 | 400 | NULL | NULL |

Order 101 has two refunds. Which column can we safely add up? How can we keep a customer who has never ordered anything?

A `JOIN` pairs rows from two tables. We will check what each row represents every time we add another table.

<!-- lecture-page -->

## Linking two tables by customer ID

Each row in `intro_customers` represents one customer. The primary key (PK), `customer_id`, identifies that person.

In `intro_orders` the order ID is the primary key. The foreign key (FK), `customer_id`, refers to an ID in the customer table.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### intro_customers

| customer_id | name | country |
| ---: | --- | --- |
| 1 | Alice | US |
| 2 | Bob | Korea |
| 3 | Charlie | US |
| 4 | David | Japan |

</div>

<div markdown="1">

### intro_orders

| order_id | customer_id | product | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | Laptop | 1500 |
| 102 | 1 | Mouse | 50 |
| 103 | 2 | Monitor | 400 |
| 104 | 3 | Keyboard | 100 |
| 105 | 2 | Laptop | 1400 |

</div>

</div>

Customer ID 1 occurs once on the left and twice on the right.

<!-- lecture-page -->

## INNER JOIN and table aliases

Show the customer name, product and amount for each order.

```sql
SELECT o.order_id, c.name, o.product, o.amount
FROM intro_customers AS c
JOIN intro_orders AS o ON c.customer_id = o.customer_id
ORDER BY o.order_id;
```

| order_id | name | product | amount |
| ---: | --- | --- | ---: |
| 101 | Alice | Laptop | 1500 |
| 102 | Alice | Mouse | 50 |
| 103 | Bob | Monitor | 400 |
| 104 | Charlie | Keyboard | 100 |
| 105 | Bob | Laptop | 1400 |

`AS c` and `AS o` give the tables short names called aliases. `ON` specifies which rows form a pair. Here `JOIN` means `INNER JOIN`. Only matching pairs appear.

One customer can place many orders. In this one-to-many relationship, Alice appears twice. David has no orders and does not appear.

<!-- lecture-page -->

## Finding an employee’s department

`employees` holds names, department IDs and salaries. Each department name appears once in `departments`.

| employee_id | name | department_id | salary |
| ---: | --- | ---: | ---: |
| 1 | Alice | 10 | 120000 |
| 2 | Bob | 20 | 90000 |
| 3 | Charlie | 10 | 110000 |
| 4 | David | 30 | 80000 |
| 5 | Eve | 20 | 130000 |

| department_id | department_name |
| ---: | --- |
| 10 | Engineering |
| 20 | Finance |
| 30 | Sales |

Alice and Charlie both have department ID 10. Looking up 10 in the department table gives Engineering for each of them.

<!-- lecture-page -->

## Problem 1 · Departments and salaries

List each employee’s name, department name and salary in employee ID order.

```sql
SELECT e.name, d.department_name, e.salary
FROM employees e
JOIN departments d ON e.department_id = d.department_id
ORDER BY e.employee_id;
```

| name | department_name | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Bob | Finance | 90000 |
| Charlie | Engineering | 110000 |
| David | Sales | 80000 |
| Eve | Finance | 130000 |

`e.department_id` identifies the employee’s department. Since `d.department_id` is the primary key of the department table, at most one department matches each employee.

All five employees have a matching department, so the result has five rows.

<!-- lecture-page -->

## Problem 2 · Engineering salaries

List the names, departments and salaries of Engineering employees earning at least 100,000. Put the highest salary first.

```sql
SELECT e.name, d.department_name, e.salary
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'Engineering' AND e.salary >= 100000
ORDER BY e.salary DESC;
```

| name | department_name | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Charlie | Engineering | 110000 |

Read the department name from `d` and salary from `e`. Single quotes mark the string literal. The comparison `>=` includes exactly 100,000.

Eve earns the most at 130,000, but she works in Finance. Only Alice and Charlie satisfy both conditions.

<!-- lecture-page -->

## Four customers and four orders

The next examples use `customers` and `orders`. These records are independent of the opening product example.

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

### orders

| order_id | customer_id | amount |
| ---: | ---: | ---: |
| 101 | 1 | 500 |
| 102 | 1 | 300 |
| 103 | 2 | 1000 |
| 104 | 3 | 200 |

</div>

</div>

Alice has two orders, Bob and Charlie have one each, and David has none. Equal row counts in the two tables tell us little about how many orders match each customer.

<!-- lecture-page -->

## Customers with matching orders

Find every pair of rows with the same customer ID.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | ---: | ---: |
| Alice | 101 | 500 |
| Alice | 102 | 300 |
| Bob | 103 | 1000 |
| Charlie | 104 | 200 |

Orders 101 and 102 share customer ID 1, so Alice appears twice. No order carries David’s ID, 4.

We still see four rows, but only three names. Checking just the row count would miss David’s disappearance.

<!-- lecture-page -->

## The fifth row in a LEFT JOIN

A `LEFT JOIN` pairs each left row with all its matches. When there are no matches, it supplies one row with `NULL` in the right-hand columns.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | ---: | ---: |
| Alice | 101 | 500 |
| Alice | 102 | 300 |
| Bob | 103 | 1000 |
| Charlie | 104 | 200 |
| David | NULL | NULL |

The left table is `customers`, so David stays. The last row has neither an order ID nor an amount. Counting it as a purchase would give David a fictitious order.

<!-- lecture-page -->

## Problem 3 · Order totals for all customers

Add up each customer’s orders. Show `NULL` for customers without orders.

```sql
SELECT c.name, SUM(o.amount) AS total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | total_amount |
| --- | ---: |
| Alice | 800 |
| Bob | 1000 |
| Charlie | 200 |
| David | NULL |

Group rows with the same customer ID and name, then add the amounts in each group. Alice’s two rows become one with a total of 500 + 300 = 800.

`SUM` skips `NULL` values. With no amounts to add, David’s total is `NULL`. The customer totals add up to 2,000, matching the original orders.

<!-- lecture-page -->

## Problem 4 · Customers with zero orders

Report each customer’s order count and total. With no orders, show a count of 0 and an amount of `NULL`.

```sql
SELECT c.name, COUNT(o.order_id) AS order_count,
       SUM(o.amount) AS total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | order_count | total_amount |
| --- | ---: | ---: |
| Alice | 2 | 800 |
| Bob | 1 | 1000 |
| Charlie | 1 | 200 |
| David | 0 | NULL |

Every actual order has an ID. `COUNT(o.order_id)` counts rows with a recorded ID, so David gets 0.

The counts add up to 2 + 1 + 1 + 0 = 4. The extra row that preserves David contributes nothing to the order count.

<!-- lecture-page -->

## Rows, order IDs and positive amounts

```sql
SELECT c.name, COUNT(*) AS joined_rows,
       COUNT(o.order_id) AS orders_seen,
       COUNT(CASE WHEN o.amount > 0 THEN 1 END) AS positive_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | joined_rows | orders_seen | positive_orders |
| --- | ---: | ---: | ---: |
| Alice | 2 | 2 | 2 |
| Bob | 1 | 1 | 1 |
| Charlie | 1 | 1 | 1 |
| David | 1 | 0 | 0 |

For David, `COUNT(*)` returns 1 because his group contains a row. Counting the order ID gives 0.

All current orders have positive amounts. Adding a zero-value order would increase the order count while leaving the `CASE` count unchanged. Testing the amount answers a different question.

<!-- lecture-page -->

## What happens if two customers share a name?

Consider two customers named Alice and two customers who have never placed an order.

| c.customer_id | c.name | o.customer_id | o.order_id |
| ---: | --- | ---: | ---: |
| 1 | Alice | 1 | 101 |
| 2 | Alice | 2 | 103 |
| 4 | David | NULL | NULL |
| 5 | Eve | NULL | NULL |

`GROUP BY c.name` merges the two Alices. `GROUP BY o.customer_id` merges David and Eve because both right-hand customer IDs are `NULL`.

The left key `c.customer_id` distinguishes all four customers. Group by the key and the name we want to display. `GROUP BY c.customer_id, c.name` produces four groups.

<!-- lecture-page -->

## Problem 5 · Orders above 500

Show the customer name, order ID and amount only for orders above 500.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.amount > 500
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | ---: | ---: |
| Bob | 103 | 1000 |

`WHERE` keeps joined rows for which the condition is true. Alice’s 500 equals the threshold, so it fails. Her 300 and Charlie’s 200 also fail.

For David, `NULL > 500` is unknown, so his row drops out. With this filter, an `INNER JOIN` would produce the same single row.

<!-- lecture-page -->

## Problem 6 · Keep every customer

List every customer with any orders above 500.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
                  AND o.amount > 500
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | --- | --- |
| Alice | NULL | NULL |
| Bob | 103 | 1000 |
| Charlie | NULL | NULL |
| David | NULL | NULL |

Neither of Alice’s orders matches the `ON` condition. Her order columns are `NULL`.

Adding `OR o.order_id IS NULL` to the filter in problem 5 would recover only David. Alice and Charlie already had matches, so neither received an empty row.

<!-- lecture-page -->

## Payment records by user

Compare five people in `users` with six transactions in `payments`.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### users

| user_id | name |
| ---: | --- |
| 1 | Anna |
| 2 | Brian |
| 3 | Chris |
| 4 | Diana |
| 5 | Eric |

</div>

<div markdown="1">

### payments

| payment_id | user_id | amount |
| ---: | ---: | ---: |
| 201 | 1 | 100 |
| 202 | 1 | 250 |
| 203 | 2 | 400 |
| 204 | 4 | 150 |
| 205 | 4 | 200 |
| 206 | 4 | 50 |

</div>

</div>

Chris and Eric have no payment records. Their IDs, 3 and 5, from the user table keep them in separate groups.

<!-- lecture-page -->

## Problem 7 · Payment counts and amounts

Report each user’s payment count and total. Show 0 and `NULL` for users without payments.

```sql
SELECT u.name, COUNT(p.payment_id) AS payment_count,
       SUM(p.amount) AS total_payment
FROM users u
LEFT JOIN payments p ON u.user_id = p.user_id
GROUP BY u.user_id, u.name
ORDER BY u.user_id;
```

| name | payment_count | total_payment |
| --- | ---: | ---: |
| Anna | 2 | 350 |
| Brian | 1 | 400 |
| Chris | 0 | NULL |
| Diana | 3 | 400 |
| Eric | 0 | NULL |

Diana paid 150 + 200 + 50 = 400 in three payments. Brian paid 400 once.

<!-- lecture-page -->

## A sale and the number of units sold

Use product IDs in `products` to look up sales in `sales`.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### products

| product_id | product_name |
| ---: | --- |
| 1 | Laptop |
| 2 | Mouse |
| 3 | Keyboard |
| 4 | Monitor |

</div>

<div markdown="1">

### sales

| sale_id | product_id | quantity |
| ---: | ---: | ---: |
| 301 | 1 | 2 |
| 302 | 1 | 1 |
| 303 | 2 | 5 |
| 304 | 4 | 2 |
| 305 | 4 | 3 |

</div>

</div>

Sale 303 records five units of Mouse in a single transaction. That row contributes one to the sale count and five to the number of units.

<!-- lecture-page -->

## Problem 8 · Sales by product

Show sales and units per product. For unsold products, show 0 sales and `NULL` units.

```sql
SELECT p.product_name, COUNT(s.sale_id) AS sale_count,
       SUM(s.quantity) AS total_quantity
FROM products p
LEFT JOIN sales s ON p.product_id = s.product_id
GROUP BY p.product_id, p.product_name
ORDER BY p.product_id;
```

| product_name | sale_count | total_quantity |
| --- | ---: | ---: |
| Laptop | 2 | 3 |
| Mouse | 1 | 5 |
| Keyboard | 0 | NULL |
| Monitor | 2 | 5 |

Mouse sold five units in one transaction. Monitor sold 2 + 3 = 5 in two transactions. `COUNT(s.quantity)` would count the two records with a quantity for Monitor.

Across all products we have five sales and 3 + 5 + 5 = 13 units.

<!-- lecture-page -->

## Problem 9 · Payments in installments

Each row in `installments` records a payment. Find the total paid for each order.

```sql
SELECT order_id, SUM(amount) AS total_payment
FROM installments
GROUP BY order_id
ORDER BY order_id;
```

<div class="lecture-columns" markdown="1">

<div markdown="1">

### installments

| payment_id | order_id | amount |
| ---: | ---: | ---: |
| 1 | 101 | 100 |
| 2 | 101 | 50 |
| 3 | 102 | 200 |
| 4 | 103 | 300 |
| 5 | 103 | 100 |

</div>

<div markdown="1">

### Totals per order

| order_id | total_payment |
| ---: | ---: |
| 101 | 150 |
| 102 | 200 |
| 103 | 400 |

</div>

</div>

Five payments become three rows, one per order. Combining the two payments of 100 and 50 for order 101 gives us a single amount of 150 to attach to that order.

<!-- lecture-page -->

## Four orders and five refunds

Orders 201 and 203 in `demo_orders` each have two entries in `demo_refunds`. Order 204 has none.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### demo_orders

| order_id | customer_id | amount |
| ---: | ---: | ---: |
| 201 | 1 | 500 |
| 202 | 1 | 300 |
| 203 | 2 | 700 |
| 204 | 3 | 400 |

</div>

<div markdown="1">

### demo_refunds

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 1 | 201 | 50 |
| 2 | 201 | 30 |
| 3 | 202 | 100 |
| 4 | 203 | 40 |
| 5 | 203 | 20 |

</div>

</div>

The orders add up to 500 + 300 + 700 + 400 = 1,900. Will we get the same total after adding the refund records?

<!-- lecture-page -->

## One copy of the order amount per refund

```sql
SELECT o.order_id, o.amount, r.refund_id, r.refund_amount
FROM demo_orders o
LEFT JOIN demo_refunds r ON o.order_id = r.order_id
ORDER BY o.order_id, r.refund_id;
```

| order_id | amount | refund_id | refund_amount |
| ---: | ---: | ---: | ---: |
| 201 | 500 | 1 | 50 |
| 201 | 500 | 2 | 30 |
| 202 | 300 | 3 | 100 |
| 203 | 700 | 4 | 40 |
| 203 | 700 | 5 | 20 |
| 204 | 400 | NULL | NULL |

Four orders expand into six rows. Order 201 contributes an extra 500 and order 203 an extra 700. The total rises to 1,900 + 500 + 700 = 3,100.

Each refund ID occurs just once, so refunds still add up to 240. Two measures from the same result can behave differently.

<!-- lecture-page -->

## Problem 10 · Refund totals by order

For each order with a refund, return one row with the total refunded.

```sql
SELECT order_id, SUM(refund_amount) AS total_refund
FROM demo_refunds
GROUP BY order_id
ORDER BY order_id;
```

| order_id | total_refund |
| ---: | ---: |
| 201 | 80 |
| 202 | 100 |
| 203 | 60 |

Five refunds belong to three orders. Order 201 has 50 + 30 = 80 in refunds and order 203 has 40 + 20 = 60. Order 204 has no refund record.

Every order ID now appears at most once. Joining this result to the orders will keep a single copy of each order amount even when an order has several refunds.

<!-- lecture-page -->

## Problem 11 · Keep orders without refunds

Show every order ID, amount and refund total. Include orders with no refunds.

```sql
SELECT o.order_id, o.amount, r.total_refund
FROM demo_orders o
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS total_refund
    FROM demo_refunds
    GROUP BY order_id
) r ON o.order_id = r.order_id
ORDER BY o.order_id;
```

| order_id | amount | total_refund |
| ---: | ---: | ---: |
| 201 | 500 | 80 |
| 202 | 300 | 100 |
| 203 | 700 | 60 |
| 204 | 400 | NULL |

The complete query in parentheses is a subquery. Giving the result from problem 10 the alias `r` lets us use it as a table. Order 204 has no match in `r`, so only its refund amount is `NULL`.

<!-- lecture-page -->

## From individual orders to customers

Look up the names of the three customers in `demo_customers`.

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

| Customer | Order ID | Amount | Order refund |
| --- | ---: | ---: | ---: |
| Alice | 201 | 500 | 80 |
| Alice | 202 | 300 | 100 |
| Bob | 203 | 700 | 60 |
| Charlie | 204 | 400 | NULL |

Customers and orders share `customer_id`. Orders and refunds share `order_id`. The customer table has no order IDs.

Each row now represents one order, so we can count order IDs and add the two amount columns.

<!-- lecture-page -->

## Problem 12 · Order counts and totals

Find the order count, order total and refund total for each customer.

```sql
SELECT c.name, COUNT(o.order_id) AS order_count,
       SUM(o.amount) AS total_order_amount,
       SUM(r.order_refund) AS total_refund
FROM demo_customers c
LEFT JOIN demo_orders o ON c.customer_id = o.customer_id
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM demo_refunds GROUP BY order_id
) r ON o.order_id = r.order_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | order_count | total_order_amount | total_refund |
| --- | ---: | ---: | ---: |
| Alice | 2 | 800 | 180 |
| Bob | 1 | 700 | 60 |
| Charlie | 1 | 400 | NULL |

Alice ordered 500 + 300 = 800 and received refunds of 80 + 100 = 180.

<!-- lecture-page -->

## Designing a query across several tables

Start with the question “How much did each customer order and how much did they get back?”

| Design question | Decision for this report |
| --- | --- |
| What does a final row represent? | One customer |
| Which unmatched records matter? | Customers without orders and orders without refunds |
| What repeats when we join? | The customer for each order, the order for each refund |
| What should count once? | Each order amount per order ID, each refund per refund ID |
| How can we check? | Compare order counts and both totals before and after joining |

Run the small query for refunds per order first. Join it to the orders and confirm that four rows remain. Group by customer, then choose the output columns.

A customer can appear several times when we add up orders. Check for repeated amounts belonging to the same order ID.

<!-- lecture-page -->

## Case A · Before and after a sales threshold

For active customers in `a_customers`, report the count and value of completed orders and the associated refunds. Then list only customers with at least 1,000 in completed orders.

| customer_id | name | country | active |
| ---: | --- | --- | ---: |
| 1 | Alice | US | 1 |
| 2 | Bob | Korea | 1 |
| 3 | Charlie | US | 1 |
| 4 | David | Japan | 1 |
| 5 | Eve | US | 0 |
| 6 | Frank | Korea | 1 |

The first report should show all five active customers. Show zero orders and a `NULL` amount when none qualify. Show `NULL` for missing refunds.

The second report applies the threshold to the order total before refunds.

<!-- lecture-page -->

## Orders and cancellations in case A

In `a_orders`, `completed` marks a finished order and `cancelled` a cancellation.

| order_id | customer_id | status | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | completed | 600 |
| 102 | 1 | completed | 300 |
| 103 | 1 | cancelled | 1000 |
| 104 | 2 | completed | 1200 |
| 105 | 2 | completed | 200 |
| 106 | 3 | cancelled | 500 |
| 107 | 5 | completed | 2000 |
| 108 | 6 | completed | 400 |
| 109 | 6 | completed | 700 |
| 110 | 6 | cancelled | 900 |

Charlie cancelled his only order. David never placed one. Both should have a completed order count of zero.

<!-- lecture-page -->

## Refunds and order IDs in case A

The `UNIQUE` constraint on the order ID in `a_refunds` allows at most one refund per order in this case.

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 104 | 200 |
| 503 | 107 | 500 |
| 504 | 109 | 50 |

Refund 503 belongs to order 107. The order is complete, but its customer, Eve, is inactive. Exclude the order and its refund.

With at most one refund per order, a direct join preserves each order exactly once. If that constraint changes, check the totals again.

<!-- lecture-page -->

## Solution A1 · All five active customers

```sql
SELECT c.name, COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.refund_amount) AS total_refund
FROM a_customers c
LEFT JOIN a_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN a_refunds r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | completed_order_count | completed_revenue | total_refund |
| --- | ---: | ---: | ---: |
| Alice | 2 | 900 | 100 |
| Bob | 2 | 1400 | 200 |
| Charlie | 0 | NULL | NULL |
| David | 0 | NULL | NULL |
| Frank | 2 | 1100 | 50 |

`ON` selects orders and `WHERE` selects customers. Charlie and David stay. Eve drops out.

<!-- lecture-page -->

## Solution A2 · Order totals of at least 1,000

```sql
SELECT c.name, COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.refund_amount) AS total_refund
FROM a_customers c
LEFT JOIN a_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN a_refunds r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) >= 1000
ORDER BY completed_revenue DESC, c.customer_id;
```

| name | completed_order_count | completed_revenue | total_refund |
| --- | ---: | ---: | ---: |
| Bob | 2 | 1400 | 200 |
| Frank | 2 | 1100 | 50 |

`HAVING` tests each customer’s total. Bob has 1,200 + 200 = 1,400 and Frank has 400 + 700 = 1,100.

Alice has 900. Counting cancelled order 103 would put her first at 1,900. The `NULL` totals for Charlie and David also fail the test.

<!-- lecture-page -->

## Case B · Multiple refunds for an order

For every active customer in `b_customers`, report the count and value of completed orders and their refunds. Show zero for missing counts and `NULL` for missing amounts. Sort by descending order total.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### b_customers

| customer_id | name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 1 |

</div>

<div markdown="1">

### b_orders

| order_id | customer_id | status | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | completed | 600 |
| 102 | 1 | completed | 400 |
| 103 | 2 | completed | 1200 |
| 104 | 2 | cancelled | 500 |
| 105 | 3 | completed | 700 |
| 106 | 3 | completed | 300 |

</div>

</div>

<!-- lecture-page -->

## Partial refunds in case B

Each row of `b_refunds` represents a refund. Different refund IDs record separate events even when they refer to the same order.

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 101 | 50 |
| 503 | 103 | 200 |
| 504 | 105 | 100 |
| 505 | 105 | 50 |
| 506 | 105 | 25 |

Alice paid 600 for order 101 and received refunds of 100 and 50. Order 102 cost 400 and has no refunds.

Her two completed orders total 1,000 with refunds of 150. Why did the opening report show 1,600?

<!-- lecture-page -->

## How five orders became eight rows

```sql
SELECT o.customer_id, o.order_id, o.amount, r.refund_amount
FROM b_orders o
LEFT JOIN b_refunds r ON o.order_id = r.order_id
WHERE o.status = 'completed'
ORDER BY o.order_id, r.refund_id;
```

| customer_id | order_id | amount | refund_amount |
| ---: | ---: | ---: | ---: |
| 1 | 101 | 600 | 100 |
| 1 | 101 | 600 | 50 |
| 1 | 102 | 400 | NULL |
| 2 | 103 | 1200 | 200 |
| 3 | 105 | 700 | 100 |
| 3 | 105 | 700 | 50 |
| 3 | 105 | 700 | 25 |
| 3 | 106 | 300 | NULL |

Alice reaches 600 × 2 + 400 = 1,600 and Charlie reaches 700 × 3 + 300 = 2,400.

<!-- lecture-page -->

## Solution B · One refund total per order

```sql
SELECT c.name, COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.order_refund) AS total_refund
FROM b_customers c
LEFT JOIN b_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM b_refunds GROUP BY order_id
) r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name
ORDER BY completed_revenue DESC, c.customer_id;
```

The inner query gives 150 for order 101, 200 for 103 and 175 for 105. Each of the three orders gets one matching row.

Five completed orders plus a row for David give us six rows to group by customer ID.

<!-- lecture-page -->

## Check B · Equal amounts on different orders

| name | completed_order_count | completed_revenue | total_refund |
| --- | ---: | ---: | ---: |
| Bob | 1 | 1200 | 200 |
| Alice | 2 | 1000 | 150 |
| Charlie | 2 | 1000 | 175 |
| David | 0 | NULL | NULL |

The five completed orders total 1,200 + 1,000 + 1,000 = 3,200. Refunds add up to 200 + 150 + 175 = 525. David contributes zero orders.

`COUNT(DISTINCT o.order_id)` can recover the order count, but the repeated amounts still enter the sum.

Imagine two orders of 600 each. `SUM(DISTINCT o.amount)` adds the value 600 only once. To get the correct total of 1,200, distinguish the orders by their IDs.

<!-- lecture-page -->

## Case C · A customer report with country

For active customers in `c_customers`, show name, country, completed order count, completed order value and total refunds. Sort by descending order value, then by customer ID.

| customer_id | name | country | active |
| ---: | --- | --- | ---: |
| 1 | Alice | US | 1 |
| 2 | Bob | Korea | 1 |
| 3 | Charlie | US | 1 |
| 4 | David | Japan | 1 |
| 5 | Eve | Korea | 0 |
| 6 | Frank | US | 1 |

Keep customers with only cancellations or no orders. Show 0 for their order counts and `NULL` for missing amounts, including refunds.

Some names recur across cases. Use the three tables with the `c_` prefix here.

<!-- lecture-page -->

## Ten orders in case C

Exclude cancellations 103 and 106 and the inactive customer’s order 107 from `c_orders`.

| order_id | customer_id | status | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | completed | 700 |
| 102 | 1 | completed | 500 |
| 103 | 1 | cancelled | 900 |
| 104 | 2 | completed | 1500 |
| 105 | 2 | completed | 300 |
| 106 | 3 | cancelled | 800 |
| 107 | 5 | completed | 2000 |
| 108 | 6 | completed | 400 |
| 109 | 6 | completed | 700 |
| 110 | 6 | completed | 300 |

Alice has two completed orders, Bob has two and Frank has three. Adding rows for Charlie and David gives nine rows.

<!-- lecture-page -->

## Seven refunds in case C

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 101 | 50 |
| 503 | 104 | 200 |
| 504 | 104 | 100 |
| 505 | 105 | 50 |
| 506 | 109 | 100 |
| 507 | 109 | 25 |

The seven records in `c_refunds` refer to orders 101, 104, 105 and 109. Their respective refund totals are 150, 300, 50 and 125.

Bob placed orders 104 and 105. He received three refunds across these two orders, so his order count should be 2 and his refund total 300 + 50 = 350.

<!-- lecture-page -->

## Solution C · Customer ID and country

```sql
SELECT c.name, c.country,
       COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.order_refund) AS total_refund
FROM c_customers c
LEFT JOIN c_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM c_refunds GROUP BY order_id
) r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name, c.country
ORDER BY completed_revenue DESC, c.customer_id;
```

Count `o.order_id` to include orders without refunds. For example, order 102 contributes one order but has `NULL` in `r.order_id`.

<!-- lecture-page -->

## Check C · Where the totals come from

| name | country | completed_order_count | completed_revenue | total_refund |
| --- | --- | ---: | ---: | ---: |
| Bob | Korea | 2 | 1800 | 350 |
| Frank | US | 3 | 1400 | 125 |
| Alice | US | 2 | 1200 | 150 |
| Charlie | US | 0 | NULL | NULL |
| David | Japan | 0 | NULL | NULL |

| Customer | Completed orders | Order amounts | Refunds |
| --- | --- | --- | --- |
| Bob | 104, 105 | 1,500 + 300 | 200 + 100 + 50 |
| Frank | 108, 109, 110 | 400 + 700 + 300 | 100 + 25 |
| Alice | 101, 102 | 700 + 500 | 100 + 50 |

The seven completed orders total 4,400 and refunds total 625. Charlie and David both have zero orders. Charlie appears first because his ID is lower.

<!-- lecture-page -->

## Case D · Sales to corporate customers

For each active customer, show name, region, completed order count, units, gross revenue and refunds. Sort by descending gross revenue, then by customer ID.

| customer_id | customer_name | region | active |
| ---: | --- | --- | ---: |
| 1 | Alpha Corp | US | 1 |
| 2 | Beta Labs | Korea | 1 |
| 3 | Gamma Inc | US | 1 |
| 4 | Delta Systems | Japan | 1 |
| 5 | Echo AI | Korea | 0 |
| 6 | Foxtrot Tech | US | 1 |

Use `customer_name` in `d_customers`. Exclude cancellations from every measure. Keep active customers with no completed orders, showing 0 orders and `NULL` for units and revenue.

Show `NULL` for missing refunds. Gross revenue is the value of items sold before deducting refunds.

<!-- lecture-page -->

## Orders and customers in case D

`d_orders` has no amount column. Multiply quantity by unit price on each line in `d_items`.

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 1 | cancelled |
| 104 | 2 | completed |
| 105 | 2 | completed |
| 106 | 3 | cancelled |
| 107 | 5 | completed |
| 108 | 6 | completed |
| 109 | 6 | completed |
| 110 | 6 | completed |

Gamma Inc has only a cancellation and Delta Systems has no orders. Echo AI completed order 107 but is inactive.

<!-- lecture-page -->

## Twelve order lines in d_items

| item_id | order_id | product | quantity | unit_price |
| ---: | ---: | --- | ---: | ---: |
| 1001 | 101 | Server | 2 | 500 |
| 1002 | 101 | License | 5 | 100 |
| 1003 | 102 | Support | 1 | 400 |
| 1004 | 103 | Server | 1 | 800 |
| 1005 | 104 | Server | 3 | 500 |
| 1006 | 104 | License | 2 | 100 |
| 1007 | 105 | Support | 2 | 300 |
| 1008 | 107 | Server | 4 | 500 |
| 1009 | 108 | License | 3 | 100 |
| 1010 | 109 | Server | 1 | 500 |
| 1011 | 109 | Support | 1 | 300 |
| 1012 | 110 | License | 10 | 100 |

<!-- lecture-page -->

## Eight refunds in case D

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 101 | 50 |
| 503 | 104 | 200 |
| 504 | 104 | 100 |
| 505 | 105 | 50 |
| 506 | 109 | 100 |
| 507 | 109 | 25 |
| 508 | 109 | 25 |

In `d_refunds`, order 109 has refunds of 100, 25 and 25. The two refunds of 25 have different IDs, 507 and 508. Including both gives a total of 150.

The order includes one Server and one Support item. Revenue is 500 + 300 = 800. Check whether these figures survive a direct join to both tables.

<!-- lecture-page -->

## Order 109 · Two items and three refunds

```sql
SELECT o.order_id, i.item_id, i.quantity * i.unit_price AS revenue,
       r.refund_id, r.refund_amount
FROM d_orders o
LEFT JOIN d_items i ON i.order_id = o.order_id
LEFT JOIN d_refunds r ON r.order_id = o.order_id
WHERE o.order_id = 109
ORDER BY i.item_id, r.refund_id;
```

| order_id | item_id | revenue | refund_id | refund_amount |
| ---: | ---: | ---: | ---: | ---: |
| 109 | 1010 | 500 | 506 | 100 |
| 109 | 1010 | 500 | 507 | 25 |
| 109 | 1010 | 500 | 508 | 25 |
| 109 | 1011 | 300 | 506 | 100 |
| 109 | 1011 | 300 | 507 | 25 |
| 109 | 1011 | 300 | 508 | 25 |

Each item pairs with three refunds, producing 2 × 3 = 6 rows. Revenue rises to 800 × 3 = 2,400 and refunds to 150 × 2 = 300.

<!-- lecture-page -->

## Units and revenue per order

```sql
SELECT order_id, SUM(quantity) AS order_units,
       SUM(quantity * unit_price) AS order_revenue
FROM d_items GROUP BY order_id
ORDER BY order_id;
```

| order_id | order_units | order_revenue |
| ---: | ---: | ---: |
| 101 | 7 | 1500 |
| 102 | 1 | 400 |
| 103 | 1 | 800 |
| 104 | 5 | 1700 |
| 105 | 2 | 600 |
| 107 | 4 | 2000 |
| 108 | 3 | 300 |
| 109 | 2 | 800 |
| 110 | 10 | 1000 |

<!-- lecture-page -->

## Refund totals per order

Order 101 has two lines, 2 + 5 = 7 units and revenue of 2 × 500 + 5 × 100 = 1,500. Next, total the refunds for each order.

```sql
SELECT order_id, SUM(refund_amount) AS order_refund
FROM d_refunds
GROUP BY order_id
ORDER BY order_id;
```

| order_id | order_refund |
| ---: | ---: |
| 101 | 150 |
| 104 | 300 |
| 105 | 50 |
| 109 | 150 |

Eight refunds belong to four orders. Each summary contains just one entry for order 109. After we attach both summaries, we still have one row for that order.

The two refunds totaling 150 on order 101 are independent of the 150 on order 109. Adding only distinct amounts would lose 150 from the total of 650.

<!-- lecture-page -->

## Solution D · Join both summaries to orders

```sql
SELECT c.customer_name, c.region,
       COUNT(o.order_id) AS completed_order_count,
       SUM(i.order_units) AS total_units,
       SUM(i.order_revenue) AS gross_revenue,
       SUM(r.order_refund) AS total_refund
FROM d_customers c
LEFT JOIN d_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(quantity) AS order_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM d_items GROUP BY order_id
) i ON i.order_id = o.order_id
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM d_refunds GROUP BY order_id
) r ON r.order_id = o.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.customer_name, c.region
ORDER BY gross_revenue DESC, c.customer_id;
```

<!-- lecture-page -->

## Check D · Units and revenue by customer

| customer_name | region | completed_order_count | total_units | gross_revenue | total_refund |
| --- | --- | ---: | ---: | ---: | ---: |
| Beta Labs | Korea | 2 | 7 | 2300 | 350 |
| Foxtrot Tech | US | 3 | 15 | 2100 | 150 |
| Alpha Corp | US | 2 | 8 | 1900 | 150 |
| Gamma Inc | US | 0 | NULL | NULL | NULL |
| Delta Systems | Japan | 0 | NULL | NULL | NULL |

| Customer | Orders | Units | Revenue | Refunds |
| --- | --- | --- | --- | --- |
| Beta Labs | 104, 105 | 5 + 2 | 1,700 + 600 | 300 + 50 |
| Foxtrot Tech | 108, 109, 110 | 3 + 2 + 10 | 300 + 800 + 1,000 | 150 |
| Alpha Corp | 101, 102 | 7 + 1 | 1,500 + 400 | 150 |

Each summary supplies at most one row per order. The customer counts from `COUNT(o.order_id)` add up to seven. Both customers without completed orders remain in the report.

<!-- lecture-page -->

## Check D · Row counts after each join

Start with active customers. A dash marks a measure we have yet to calculate.

| Stage | Rows | Orders | Units | Revenue | Refunds |
| --- | ---: | ---: | ---: | ---: | ---: |
| Active customers | 5 | — | — | — | — |
| Attach completed orders | 9 | 7 | — | — | — |
| Attach item totals | 9 | 7 | 30 | 6,300 | — |
| Attach refund totals | 9 | 7 | 30 | 6,300 | 650 |
| Group by customer | 5 | 7 | 30 | 6,300 | 650 |

Seven orders plus two customers without completed orders give nine rows. If either of the next two joins increases the count, look for repeated order IDs.

Grouping by customer reduces nine rows to five. The order count, unit count, revenue and refunds all stay the same.

<!-- lecture-page -->

## Review · Revenue after refunds

Use `net_customers` and `net_orders` to report completed orders for active customers. Show name, order count, units, gross revenue, refunds and net revenue.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### net_customers

| customer_id | customer_name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Chris | 1 |
| 4 | David | 0 |

</div>

<div markdown="1">

### net_orders

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 1 | cancelled |
| 104 | 2 | completed |
| 105 | 4 | completed |

</div>

</div>

Subtract refunds from gross revenue. Keep active customers without orders and show 0 for all missing numbers. Sort by descending net revenue.

<!-- lecture-page -->

## Review data · Items and refunds

Each row in `net_items` represents a product on an order. Multiply its quantity by its unit price.

There are two refunds for 101 and one for 104 in `net_refunds`.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### net_items

| order_id | product | quantity | unit_price |
| ---: | --- | ---: | ---: |
| 101 | A | 2 | 10 |
| 101 | B | 1 | 20 |
| 102 | C | 3 | 5 |
| 104 | A | 1 | 10 |
| 104 | B | 2 | 20 |
| 104 | C | 1 | 30 |
| 105 | A | 5 | 10 |

</div>

<div markdown="1">

### net_refunds

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 1 | 101 | 5 |
| 2 | 101 | 3 |
| 3 | 104 | 10 |

</div>

</div>

<!-- lecture-page -->

## Net revenue for an order without refunds

Order 102 earned 3 × 5 = 15. What should we subtract when the missing refund gives us `NULL` on the right?

```sql
SELECT 15 - NULL AS missing, 15 - COALESCE(NULL, 0) AS net,
       COALESCE(NULL, 0) AS no_sales;
```

| missing | net | no_sales |
| --- | ---: | ---: |
| NULL | 15 | 0 |

`COALESCE` returns the first non-null argument from the left. Here the report treats an absent refund as zero.

For Alice, subtracting on each row gives 40 − 8 = 32 and 15 − NULL = NULL. Adding these results leaves only 32. Summing revenue and refunds separately and subtracting the totals gives 55 − 8 = 47.

<!-- lecture-page -->

## Review solution · Net revenue and zeros

```sql
SELECT c.customer_name, COUNT(o.order_id) AS completed_order_count,
       COALESCE(SUM(i.units), 0) AS total_units,
       COALESCE(SUM(i.revenue), 0) AS gross_revenue,
       COALESCE(SUM(r.refund), 0) AS total_refund,
       COALESCE(SUM(i.revenue), 0) - COALESCE(SUM(r.refund), 0)
           AS net_revenue
FROM net_customers c
LEFT JOIN net_orders o ON c.customer_id = o.customer_id
                      AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(quantity) AS units,
           SUM(quantity * unit_price) AS revenue
    FROM net_items GROUP BY order_id
) i ON i.order_id = o.order_id
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM net_refunds GROUP BY order_id
) r ON r.order_id = o.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.customer_name
ORDER BY net_revenue DESC, c.customer_id;
```

<!-- lecture-page -->

## Review check · Net revenue for Bob and Alice

| customer_name | completed_order_count | total_units | gross_revenue | total_refund | net_revenue |
| --- | ---: | ---: | ---: | ---: | ---: |
| Bob | 1 | 4 | 80 | 10 | 70 |
| Alice | 2 | 6 | 55 | 8 | 47 |
| Chris | 0 | 0 | 0 | 0 | 0 |

Bob’s order 104 earned 1 × 10 + 2 × 20 + 1 × 30 = 80. Subtracting the refund of 10 leaves 70.

Alice’s orders 101 and 102 contain six units and earned 40 + 15 = 55. Refunds total 5 + 3 = 8, so her net revenue is 47.

Chris has zero orders. We use `COALESCE` on the sums to show zeros for missing amounts. Total net revenue of 70 + 47 = 117 agrees with gross revenue of 135 less refunds of 18.

<!-- lecture-page -->

## Checks for an order report

| Question | How to check |
| --- | --- |
| Who should remain? | Look for a customer with no orders and one with only cancellations. |
| What does each row represent? | Count occurrences of each order and refund ID. |
| Which condition removed rows? | Inspect the results after `ON`, `WHERE` and `HAVING`. |
| Which amounts repeat? | Reconcile each order amount before and after the join. |
| How should missing amounts appear? | Check whether the report calls for `NULL` or zero. |

Pick an order in the [exercises](https://sunboogermany.github.io/courses/practical-sql/week-03-practice/). List its items and refunds, then compare the hand calculation with your query.

### SQLite references

- [Primary and foreign keys](https://www.sqlite.org/foreignkeys.html) · [Joins and filtering](https://www.sqlite.org/lang_select.html)
- [Aggregate functions](https://www.sqlite.org/lang_aggfunc.html) · [COALESCE](https://www.sqlite.org/lang_corefunc.html)

<!-- ko -->

## 주문 두 건이 왜 세 건으로 보일까?

Alice의 주문은 101번과 102번입니다. 주문액 합계는 600 + 400 = 1,000입니다. 환불 내역을 붙인 보고서에는 주문이 세 건, 합계가 1,600으로 나옵니다.

| 주문 번호 | 주문액 | 환불 번호 | 환불액 |
| ---: | ---: | ---: | ---: |
| 101 | 600 | 501 | 100 |
| 101 | 600 | 502 | 50 |
| 102 | 400 | NULL | NULL |

101번 주문은 한 건인데 환불은 두 건입니다. 표에서 어느 열을 그대로 더해도 될까요? 주문이 없는 고객은 보고서에 어떻게 남길까요?

두 표의 행을 연결하는 `JOIN`을 이용해 주문과 환불을 대조합니다. 표를 하나씩 붙일 때마다 한 행이 무엇을 뜻하는지 확인합니다.

<!-- lecture-page -->

## 고객 번호로 두 표 연결하기

`intro_customers`에는 고객 한 명당 한 행이 있습니다. 기본키(PK)인 `customer_id`로 각 고객을 구분합니다.

`intro_orders`에서는 주문 번호가 기본키입니다. 외래키(FK)인 `customer_id`는 고객 표에 등록된 번호를 가리킵니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### intro_customers

| customer_id | name | country |
| ---: | --- | --- |
| 1 | Alice | US |
| 2 | Bob | Korea |
| 3 | Charlie | US |
| 4 | David | Japan |

</div>

<div markdown="1">

### intro_orders

| order_id | customer_id | product | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | Laptop | 1500 |
| 102 | 1 | Mouse | 50 |
| 103 | 2 | Monitor | 400 |
| 104 | 3 | Keyboard | 100 |
| 105 | 2 | Laptop | 1400 |

</div>

</div>

고객 번호 1은 왼쪽 표에 한 번, 오른쪽 표에 두 번 나옵니다.

<!-- lecture-page -->

## INNER JOIN과 테이블 별칭

주문별로 고객 이름과 상품, 금액을 한 줄에 표시해 봅시다.

```sql
SELECT o.order_id, c.name, o.product, o.amount
FROM intro_customers AS c
JOIN intro_orders AS o ON c.customer_id = o.customer_id
ORDER BY o.order_id;
```

| order_id | name | product | amount |
| ---: | --- | --- | ---: |
| 101 | Alice | Laptop | 1500 |
| 102 | Alice | Mouse | 50 |
| 103 | Bob | Monitor | 400 |
| 104 | Charlie | Keyboard | 100 |
| 105 | Bob | Laptop | 1400 |

`AS c`와 `AS o`는 각 표에 붙인 별칭입니다. `ON`은 어떤 두 행을 짝지을지 정합니다. 여기서 `JOIN`은 `INNER JOIN`과 같아서 짝이 있는 행만 나옵니다.

한 고객이 여러 번 주문할 수 있는 관계를 1:N이라고 합니다. Alice는 두 번 나오고 주문이 없는 David는 나오지 않습니다.

<!-- lecture-page -->

## 직원의 소속 부서를 찾는 열

`employees`에는 직원의 이름과 부서 번호, 연봉이 있습니다. 부서 이름은 `departments`에 한 번씩만 기록합니다.

| employee_id | name | department_id | salary |
| ---: | --- | ---: | ---: |
| 1 | Alice | 10 | 120000 |
| 2 | Bob | 20 | 90000 |
| 3 | Charlie | 10 | 110000 |
| 4 | David | 30 | 80000 |
| 5 | Eve | 20 | 130000 |

| department_id | department_name |
| ---: | --- |
| 10 | Engineering |
| 20 | Finance |
| 30 | Sales |

Alice와 Charlie의 부서 번호는 모두 10입니다. 부서 표에서 10을 찾으면 두 사람의 소속이 Engineering임을 알 수 있습니다.

<!-- lecture-page -->

## 문제 1 · 직원별 부서명과 연봉

모든 직원의 이름, 부서명, 연봉을 직원 번호순으로 출력하세요.

```sql
SELECT e.name, d.department_name, e.salary
FROM employees e
JOIN departments d ON e.department_id = d.department_id
ORDER BY e.employee_id;
```

| name | department_name | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Bob | Finance | 90000 |
| Charlie | Engineering | 110000 |
| David | Sales | 80000 |
| Eve | Finance | 130000 |

`e.department_id`는 직원의 소속을 나타냅니다. `d.department_id`는 부서 표의 기본키이므로 한 직원에게 부서가 두 개 붙을 수 없습니다.

이 명부에서는 직원 다섯 명의 부서 번호가 모두 등록되어 있어 결과도 다섯 행입니다.

<!-- lecture-page -->

## 문제 2 · 연봉이 높은 Engineering 직원

Engineering에서 연봉이 100,000 이상인 직원의 이름, 부서명, 연봉을 연봉 내림차순으로 출력하세요.

```sql
SELECT e.name, d.department_name, e.salary
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'Engineering' AND e.salary >= 100000
ORDER BY e.salary DESC;
```

| name | department_name | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Charlie | Engineering | 110000 |

부서명은 `d`에서, 연봉은 `e`에서 읽습니다. 부서 이름은 문자열이므로 작은따옴표로 감쌉니다. `>=`는 경계값 100,000을 포함합니다.

Eve의 연봉은 130,000으로 가장 높지만 Finance 소속입니다. 두 조건을 모두 만족하는 직원은 Alice와 Charlie입니다.

<!-- lecture-page -->

## 고객 네 명과 주문 네 건

이제 `customers`와 `orders`를 사용합니다. 앞의 상품 예제와는 별개인 주문 내역입니다.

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

### orders

| order_id | customer_id | amount |
| ---: | ---: | ---: |
| 101 | 1 | 500 |
| 102 | 1 | 300 |
| 103 | 2 | 1000 |
| 104 | 3 | 200 |

</div>

</div>

고객별로 주문을 세면 Alice 두 건, Bob 한 건, Charlie 한 건, David는 0건입니다. 두 표의 행 수가 같아도 고객과 주문이 하나씩 짝을 이루지는 않습니다.

<!-- lecture-page -->

## 주문이 있는 고객만 남는 경우

두 표에서 고객 번호가 같은 행을 모두 찾습니다.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | ---: | ---: |
| Alice | 101 | 500 |
| Alice | 102 | 300 |
| Bob | 103 | 1000 |
| Charlie | 104 | 200 |

주문 101과 102에는 같은 고객 번호 1이 있습니다. 따라서 Alice의 이름은 두 행에 들어갑니다. David의 번호 4와 짝이 되는 주문은 없습니다.

출력도 네 행이지만 이름은 세 명뿐입니다. 전체 행 수만 비교하면 David가 사라진 사실을 놓칩니다.

<!-- lecture-page -->

## LEFT JOIN이 만드는 다섯 번째 행

`LEFT JOIN`은 왼쪽의 각 행에 맞는 오른쪽 행을 모두 붙입니다. 짝이 하나도 없을 때는 오른쪽 열을 `NULL`로 채운 행을 하나 만듭니다.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | ---: | ---: |
| Alice | 101 | 500 |
| Alice | 102 | 300 |
| Bob | 103 | 1000 |
| Charlie | 104 | 200 |
| David | NULL | NULL |

왼쪽 표가 `customers`이므로 David도 남습니다. 마지막 행은 주문 번호와 금액이 모두 비어 있습니다. 이 행을 주문 한 건으로 세면 안 됩니다.

<!-- lecture-page -->

## 문제 3 · 모든 고객의 주문액 합계

고객별 주문액을 합산하세요. 주문이 없는 고객의 합계는 `NULL`로 표시하세요.

```sql
SELECT c.name, SUM(o.amount) AS total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | total_amount |
| --- | ---: |
| Alice | 800 |
| Bob | 1000 |
| Charlie | 200 |
| David | NULL |

고객 번호와 이름이 같은 행을 모은 뒤 각 그룹의 금액을 더합니다. Alice의 두 행은 500 + 300 = 800인 한 행으로 합쳐집니다.

`SUM`은 `NULL`을 건너뜁니다. David처럼 더할 값이 하나도 없으면 결과는 `NULL`입니다. 네 고객의 주문액을 합하면 원래 주문 총액 2,000과 같습니다.

<!-- lecture-page -->

## 문제 4 · 주문이 없는 고객의 주문 수

고객별로 주문 수와 합계를 구하세요. 주문이 없으면 건수는 0, 합계는 `NULL`입니다.

```sql
SELECT c.name, COUNT(o.order_id) AS order_count,
       SUM(o.amount) AS total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | order_count | total_amount |
| --- | ---: | ---: |
| Alice | 2 | 800 |
| Bob | 1 | 1000 |
| Charlie | 1 | 200 |
| David | 0 | NULL |

모든 실제 주문에는 주문 번호가 있습니다. `COUNT(o.order_id)`는 번호가 있는 행만 세므로 David의 주문 수는 0입니다.

주문 수의 합은 2 + 1 + 1 + 0 = 4입니다. 고객을 남기려고 추가한 한 행은 이 합계에 들어가지 않습니다.

<!-- lecture-page -->

## 행 수, 주문 수, 양수인 주문 수

```sql
SELECT c.name, COUNT(*) AS joined_rows,
       COUNT(o.order_id) AS orders_seen,
       COUNT(CASE WHEN o.amount > 0 THEN 1 END) AS positive_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | joined_rows | orders_seen | positive_orders |
| --- | ---: | ---: | ---: |
| Alice | 2 | 2 | 2 |
| Bob | 1 | 1 | 1 |
| Charlie | 1 | 1 | 1 |
| David | 1 | 0 | 0 |

David의 `COUNT(*)`는 1입니다. 주문이 없어도 고객을 위한 한 행이 있습니다. 오른쪽 주문 번호를 세면 0입니다.

지금은 주문액이 모두 양수입니다. 금액이 0인 주문을 하나 추가하면 주문 수는 늘지만 `CASE` 조건에 맞는 건수는 그대로입니다. 금액으로 주문의 존재를 판단하면 이 차이를 놓칩니다.

<!-- lecture-page -->

## 고객 이름만으로 묶으면 생기는 일

같은 이름을 쓰는 고객 두 명과 주문이 없는 고객 두 명이 있다고 가정합니다.

| c.customer_id | c.name | o.customer_id | o.order_id |
| ---: | --- | ---: | ---: |
| 1 | Alice | 1 | 101 |
| 2 | Alice | 2 | 103 |
| 4 | David | NULL | NULL |
| 5 | Eve | NULL | NULL |

`GROUP BY c.name`은 두 Alice를 하나로 묶습니다. `GROUP BY o.customer_id`는 오른쪽 번호가 모두 `NULL`인 David와 Eve를 한 그룹으로 묶습니다.

왼쪽의 `c.customer_id`는 네 명을 구분합니다. 출력할 이름도 함께 적어 `GROUP BY c.customer_id, c.name`으로 묶으면 네 그룹이 생깁니다.

<!-- lecture-page -->

## 문제 5 · 500을 초과한 주문

금액이 500을 초과한 주문의 고객 이름, 주문 번호, 금액만 출력하세요.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.amount > 500
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | ---: | ---: |
| Bob | 103 | 1000 |

`WHERE`는 두 표를 연결한 뒤 조건이 참인 행만 남깁니다. Alice의 500은 경계값과 같아 탈락합니다. 300과 Charlie의 200도 탈락합니다.

David의 `NULL > 500`은 참인지 알 수 없어 통과하지 못합니다. 이 조건에서는 `INNER JOIN`을 써도 같은 한 행을 얻습니다.

<!-- lecture-page -->

## 문제 6 · 같은 조건으로 모든 고객 표시

모든 고객을 표시하되 500을 초과한 주문만 붙이세요.

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
                  AND o.amount > 500
ORDER BY c.customer_id, o.order_id;
```

| name | order_id | amount |
| --- | --- | --- |
| Alice | NULL | NULL |
| Bob | 103 | 1000 |
| Charlie | NULL | NULL |
| David | NULL | NULL |

Alice는 두 주문 모두 `ON` 조건에 맞지 않아 주문 열이 `NULL`로 남습니다.

문제 5에 `OR o.order_id IS NULL`을 추가해도 David만 돌아옵니다. Alice와 Charlie에게는 이미 연결된 주문이 있습니다.

<!-- lecture-page -->

## 사용자별 결제 기록

`users`의 사용자 다섯 명과 `payments`의 결제 여섯 건을 비교합니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### users

| user_id | name |
| ---: | --- |
| 1 | Anna |
| 2 | Brian |
| 3 | Chris |
| 4 | Diana |
| 5 | Eric |

</div>

<div markdown="1">

### payments

| payment_id | user_id | amount |
| ---: | ---: | ---: |
| 201 | 1 | 100 |
| 202 | 1 | 250 |
| 203 | 2 | 400 |
| 204 | 4 | 150 |
| 205 | 4 | 200 |
| 206 | 4 | 50 |

</div>

</div>

3번 Chris와 5번 Eric의 번호는 결제 기록에 없습니다. 두 사람을 따로 표시하려면 사용자 표의 번호로 구분해야 합니다.

<!-- lecture-page -->

## 문제 7 · 결제 횟수와 결제액

모든 사용자의 결제 횟수와 결제액 합계를 구하세요. 결제가 없으면 0건과 `NULL`로 표시하세요.

```sql
SELECT u.name, COUNT(p.payment_id) AS payment_count,
       SUM(p.amount) AS total_payment
FROM users u
LEFT JOIN payments p ON u.user_id = p.user_id
GROUP BY u.user_id, u.name
ORDER BY u.user_id;
```

| name | payment_count | total_payment |
| --- | ---: | ---: |
| Anna | 2 | 350 |
| Brian | 1 | 400 |
| Chris | 0 | NULL |
| Diana | 3 | 400 |
| Eric | 0 | NULL |

Diana는 세 번에 걸쳐 150 + 200 + 50 = 400을 냈습니다. Brian은 한 번에 400을 냈습니다.

<!-- lecture-page -->

## 판매 기록 한 건과 제품 수량

`products`의 제품 번호로 `sales`의 판매 내역을 찾습니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### products

| product_id | product_name |
| ---: | --- |
| 1 | Laptop |
| 2 | Mouse |
| 3 | Keyboard |
| 4 | Monitor |

</div>

<div markdown="1">

### sales

| sale_id | product_id | quantity |
| ---: | ---: | ---: |
| 301 | 1 | 2 |
| 302 | 1 | 1 |
| 303 | 2 | 5 |
| 304 | 4 | 2 |
| 305 | 4 | 3 |

</div>

</div>

판매 303번은 Mouse 다섯 개를 한 번에 판매한 기록입니다. 이 한 행은 판매 건수에 1, 판매 수량에 5를 더합니다.

<!-- lecture-page -->

## 문제 8 · 제품별 판매 실적

모든 제품의 판매 건수와 수량 합계를 구하세요. 팔리지 않은 제품은 0건과 `NULL`로 표시하세요.

```sql
SELECT p.product_name, COUNT(s.sale_id) AS sale_count,
       SUM(s.quantity) AS total_quantity
FROM products p
LEFT JOIN sales s ON p.product_id = s.product_id
GROUP BY p.product_id, p.product_name
ORDER BY p.product_id;
```

| product_name | sale_count | total_quantity |
| --- | ---: | ---: |
| Laptop | 2 | 3 |
| Mouse | 1 | 5 |
| Keyboard | 0 | NULL |
| Monitor | 2 | 5 |

Mouse는 한 건에 다섯 개, Monitor는 두 건에 2 + 3 = 5개입니다. `COUNT(s.quantity)`를 쓰면 Monitor의 수량이 기록된 행 두 개를 셉니다.

전체 판매는 다섯 건이고 수량은 3 + 5 + 5 = 13개입니다.

<!-- lecture-page -->

## 문제 9 · 주문별 분할 결제액

`installments`는 한 번 결제할 때마다 한 행을 기록합니다. 주문별 총 결제액을 구하세요.

```sql
SELECT order_id, SUM(amount) AS total_payment
FROM installments
GROUP BY order_id
ORDER BY order_id;
```

<div class="lecture-columns" markdown="1">

<div markdown="1">

### installments

| payment_id | order_id | amount |
| ---: | ---: | ---: |
| 1 | 101 | 100 |
| 2 | 101 | 50 |
| 3 | 102 | 200 |
| 4 | 103 | 300 |
| 5 | 103 | 100 |

</div>

<div markdown="1">

### 주문별 합계

| order_id | total_payment |
| ---: | ---: |
| 101 | 150 |
| 102 | 200 |
| 103 | 400 |

</div>

</div>

다섯 결제에서 주문 번호 세 개가 남습니다. 주문 101의 두 결제 100과 50을 한 행에 150으로 기록하면 이 결과를 다른 표에 연결할 수 있습니다.

<!-- lecture-page -->

## 주문 네 건과 환불 다섯 건

`demo_orders`의 201번과 203번에는 `demo_refunds`의 환불이 두 건씩 있습니다. 204번에는 환불이 없습니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### demo_orders

| order_id | customer_id | amount |
| ---: | ---: | ---: |
| 201 | 1 | 500 |
| 202 | 1 | 300 |
| 203 | 2 | 700 |
| 204 | 3 | 400 |

</div>

<div markdown="1">

### demo_refunds

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 1 | 201 | 50 |
| 2 | 201 | 30 |
| 3 | 202 | 100 |
| 4 | 203 | 40 |
| 5 | 203 | 20 |

</div>

</div>

주문액 합계는 500 + 300 + 700 + 400 = 1,900입니다. 환불 내역을 붙여도 이 값이 유지되는지 확인해 봅시다.

<!-- lecture-page -->

## 환불 한 건마다 반복되는 주문액

```sql
SELECT o.order_id, o.amount, r.refund_id, r.refund_amount
FROM demo_orders o
LEFT JOIN demo_refunds r ON o.order_id = r.order_id
ORDER BY o.order_id, r.refund_id;
```

| order_id | amount | refund_id | refund_amount |
| ---: | ---: | ---: | ---: |
| 201 | 500 | 1 | 50 |
| 201 | 500 | 2 | 30 |
| 202 | 300 | 3 | 100 |
| 203 | 700 | 4 | 40 |
| 203 | 700 | 5 | 20 |
| 204 | 400 | NULL | NULL |

주문 네 건이 여섯 행이 됩니다. 201번의 500과 203번의 700을 한 번씩 더 세므로 주문액 합계는 1,900 + 500 + 700 = 3,100이 됩니다.

환불 번호는 각각 한 번씩 나옵니다. 환불액 합계는 240으로 정확합니다. 같은 표에서도 어떤 값을 더하느냐에 따라 중복 여부가 달라집니다.

<!-- lecture-page -->

## 문제 10 · 주문별 환불액

환불 내역이 있는 주문마다 총환불액을 한 행으로 구하세요.

```sql
SELECT order_id, SUM(refund_amount) AS total_refund
FROM demo_refunds
GROUP BY order_id
ORDER BY order_id;
```

| order_id | total_refund |
| ---: | ---: |
| 201 | 80 |
| 202 | 100 |
| 203 | 60 |

환불 다섯 건이 주문 세 건으로 묶입니다. 201번은 50 + 30 = 80, 203번은 40 + 20 = 60입니다. 204번은 환불 표에 없습니다.

이제 각 주문 번호가 최대 한 번 나옵니다. 이 결과를 주문에 붙이면 한 주문에 여러 환불이 있어도 주문액은 한 번만 나옵니다.

<!-- lecture-page -->

## 문제 11 · 환불이 없는 주문까지 표시

모든 주문의 번호, 주문액, 총환불액을 구하세요. 환불이 없는 주문도 남기세요.

```sql
SELECT o.order_id, o.amount, r.total_refund
FROM demo_orders o
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS total_refund
    FROM demo_refunds
    GROUP BY order_id
) r ON o.order_id = r.order_id
ORDER BY o.order_id;
```

| order_id | amount | total_refund |
| ---: | ---: | ---: |
| 201 | 500 | 80 |
| 202 | 300 | 100 |
| 203 | 700 | 60 |
| 204 | 400 | NULL |

괄호 안에 넣은 완전한 조회문을 서브쿼리라고 합니다. 문제 10의 결과에 `r`이라는 별칭을 붙여 표처럼 사용합니다. 204번은 `r`에 짝이 없어 환불액만 `NULL`입니다.

<!-- lecture-page -->

## 고객별로 다시 묶는 기준

`demo_customers`를 보면 고객 세 명의 이름을 알 수 있습니다.

| customer_id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

| 고객 | 주문 번호 | 주문액 | 주문별 환불액 |
| --- | ---: | ---: | ---: |
| Alice | 201 | 500 | 80 |
| Alice | 202 | 300 | 100 |
| Bob | 203 | 700 | 60 |
| Charlie | 204 | 400 | NULL |

고객과 주문은 `customer_id`로 연결합니다. 주문과 환불은 `order_id`로 연결합니다. 고객 표에는 주문 번호가 없습니다.

이제 한 행이 주문 한 건이므로 주문 번호를 세고 두 금액을 더할 수 있습니다.

<!-- lecture-page -->

## 문제 12 · 주문 수와 두 금액의 합

고객별 주문 수, 주문액 합계, 환불액 합계를 구하세요.

```sql
SELECT c.name, COUNT(o.order_id) AS order_count,
       SUM(o.amount) AS total_order_amount,
       SUM(r.order_refund) AS total_refund
FROM demo_customers c
LEFT JOIN demo_orders o ON c.customer_id = o.customer_id
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM demo_refunds GROUP BY order_id
) r ON o.order_id = r.order_id
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | order_count | total_order_amount | total_refund |
| --- | ---: | ---: | ---: |
| Alice | 2 | 800 | 180 |
| Bob | 1 | 700 | 60 |
| Charlie | 1 | 400 | NULL |

Alice의 주문액은 500 + 300 = 800, 환불액은 80 + 100 = 180입니다.

<!-- lecture-page -->

## 여러 표를 연결하는 쿼리의 설계 순서

“고객별로 얼마를 주문하고 얼마를 환불받았는가?”라는 질문에서 출발합니다.

| 설계할 때 던질 질문 | 고객 보고서에서의 판단 |
| --- | --- |
| 마지막 한 행은 누구를 나타내는가? | 고객 한 명 |
| 어떤 기록이 없어도 남겨야 하는가? | 주문이 없는 고객, 환불이 없는 주문 |
| 표를 연결할 때 무엇이 반복되는가? | 주문마다 고객이, 환불마다 주문이 반복됨 |
| 어느 값이 한 번씩만 더해져야 하는가? | 주문 번호별 주문액, 환불 번호별 환불액 |
| 어떻게 확인하는가? | 연결 전후 주문 수와 두 금액의 합계를 대조 |

먼저 주문별 환불액을 구하는 작은 쿼리를 실행합니다. 주문에 붙여 네 행이 유지되면 고객별로 묶고 마지막에 표시할 열을 정합니다.

고객이 여러 행에 나와도 주문액을 더할 수 있습니다. 같은 주문의 금액이 여러 번 나오면 그 원인부터 찾습니다.

<!-- lecture-page -->

## 종합 A · 매출 기준을 적용하기 전과 후

`a_customers`에서 `active = 1`인 고객의 완료 주문을 집계합니다. 먼저 모든 활성 고객의 주문 수, 주문액, 환불액을 구하고, 그중 주문액 합계가 1,000 이상인 고객을 따로 뽑습니다.

| customer_id | name | country | active |
| ---: | --- | --- | ---: |
| 1 | Alice | US | 1 |
| 2 | Bob | Korea | 1 |
| 3 | Charlie | US | 1 |
| 4 | David | Japan | 1 |
| 5 | Eve | US | 0 |
| 6 | Frank | Korea | 1 |

첫 보고서에는 활성 고객 다섯 명이 나와야 합니다. 완료 주문이 없으면 건수는 0, 금액은 `NULL`입니다. 환불이 없을 때도 환불액은 `NULL`입니다.

두 번째 보고서는 합계 기준을 통과한 고객만 남깁니다. 기준은 환불을 빼기 전 주문액입니다.

<!-- lecture-page -->

## A의 주문과 취소 내역

`a_orders`의 주문 상태는 완료(`completed`)와 취소(`cancelled`)로 나뉩니다.

| order_id | customer_id | status | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | completed | 600 |
| 102 | 1 | completed | 300 |
| 103 | 1 | cancelled | 1000 |
| 104 | 2 | completed | 1200 |
| 105 | 2 | completed | 200 |
| 106 | 3 | cancelled | 500 |
| 107 | 5 | completed | 2000 |
| 108 | 6 | completed | 400 |
| 109 | 6 | completed | 700 |
| 110 | 6 | cancelled | 900 |

Charlie는 주문을 취소했습니다. David는 주문한 적이 없습니다. 두 사람 모두 완료 주문 수가 0이어야 합니다.

<!-- lecture-page -->

## A의 환불 내역과 주문 번호

이 사례의 `a_refunds`에는 주문 번호에 `UNIQUE` 제약이 있습니다. 주문 하나에 환불을 최대 한 건만 기록합니다.

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 104 | 200 |
| 503 | 107 | 500 |
| 504 | 109 | 50 |

환불 503번은 주문 107번에 해당합니다. 주문 상태는 완료지만 고객 번호 5인 Eve가 비활성 상태이므로 이 주문과 환불은 모두 빠집니다.

주문별 환불이 최대 한 건이어서 이 표를 직접 연결해도 주문 한 건이 두 행으로 늘어나지 않습니다. 이 조건이 바뀌면 합계를 다시 점검해야 합니다.

<!-- lecture-page -->

## 풀이 A1 · 활성 고객 다섯 명의 실적

```sql
SELECT c.name, COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.refund_amount) AS total_refund
FROM a_customers c
LEFT JOIN a_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN a_refunds r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name
ORDER BY c.customer_id;
```

| name | completed_order_count | completed_revenue | total_refund |
| --- | ---: | ---: | ---: |
| Alice | 2 | 900 | 100 |
| Bob | 2 | 1400 | 200 |
| Charlie | 0 | NULL | NULL |
| David | 0 | NULL | NULL |
| Frank | 2 | 1100 | 50 |

`ON`은 완료 주문을, `WHERE`는 활성 고객을 고릅니다. Eve만 빠집니다.

<!-- lecture-page -->

## 풀이 A2 · 주문액 합계가 1,000 이상인 고객

```sql
SELECT c.name, COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.refund_amount) AS total_refund
FROM a_customers c
LEFT JOIN a_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN a_refunds r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) >= 1000
ORDER BY completed_revenue DESC, c.customer_id;
```

| name | completed_order_count | completed_revenue | total_refund |
| --- | ---: | ---: | ---: |
| Bob | 2 | 1400 | 200 |
| Frank | 2 | 1100 | 50 |

`HAVING`에서 고객별 합계를 검사합니다. Bob은 1,200 + 200 = 1,400, Frank는 400 + 700 = 1,100입니다.

Alice는 900입니다. 취소된 103번을 잘못 더하면 1,900이 되어 맨 위에 나옵니다. Charlie와 David의 `NULL` 합계도 기준을 통과하지 못합니다.

<!-- lecture-page -->

## 종합 B · 한 주문에 환불이 여러 건일 때

`b_customers`의 활성 고객마다 완료 주문 수, 주문액 합계, 환불액 합계를 구하세요. 완료 주문이 없으면 0건, 금액 자료가 없으면 `NULL`입니다. 주문액이 큰 순으로 정렬하세요.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### b_customers

| customer_id | name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 1 |

</div>

<div markdown="1">

### b_orders

| order_id | customer_id | status | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | completed | 600 |
| 102 | 1 | completed | 400 |
| 103 | 2 | completed | 1200 |
| 104 | 2 | cancelled | 500 |
| 105 | 3 | completed | 700 |
| 106 | 3 | completed | 300 |

</div>

</div>

<!-- lecture-page -->

## B의 부분 환불과 주문 금액

`b_refunds`의 각 행은 환불 한 건입니다. 주문 번호가 같아도 환불 번호가 다르면 별도 환불입니다.

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 101 | 50 |
| 503 | 103 | 200 |
| 504 | 105 | 100 |
| 505 | 105 | 50 |
| 506 | 105 | 25 |

Alice의 101번 주문은 600이고 두 번에 걸쳐 100과 50을 환불했습니다. 102번은 400이고 환불은 없습니다.

따라서 Alice의 완료 주문은 두 건, 주문액은 1,000, 환불액은 150입니다. 첫 장의 보고서에서는 왜 1,600이 나왔을까요?

<!-- lecture-page -->

## 원인 확인 · 다섯 주문이 여덟 행으로

```sql
SELECT o.customer_id, o.order_id, o.amount, r.refund_amount
FROM b_orders o
LEFT JOIN b_refunds r ON o.order_id = r.order_id
WHERE o.status = 'completed'
ORDER BY o.order_id, r.refund_id;
```

| customer_id | order_id | amount | refund_amount |
| ---: | ---: | ---: | ---: |
| 1 | 101 | 600 | 100 |
| 1 | 101 | 600 | 50 |
| 1 | 102 | 400 | NULL |
| 2 | 103 | 1200 | 200 |
| 3 | 105 | 700 | 100 |
| 3 | 105 | 700 | 50 |
| 3 | 105 | 700 | 25 |
| 3 | 106 | 300 | NULL |

Alice는 600 × 2 + 400 = 1,600, Charlie는 700 × 3 + 300 = 2,400으로 늘어납니다.

<!-- lecture-page -->

## 풀이 B · 주문마다 환불액 한 줄

```sql
SELECT c.name, COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.order_refund) AS total_refund
FROM b_customers c
LEFT JOIN b_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM b_refunds GROUP BY order_id
) r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name
ORDER BY completed_revenue DESC, c.customer_id;
```

안쪽 쿼리에서 101번은 150, 103번은 200, 105번은 175가 됩니다. 세 주문 모두 환불이 한 행씩만 붙습니다.

완료 주문 다섯 건에 David를 위한 빈 행 하나가 더해집니다. 이 여섯 행을 고객 번호로 묶습니다.

<!-- lecture-page -->

## B 검산 · 같은 금액을 구별하는 기준

| name | completed_order_count | completed_revenue | total_refund |
| --- | ---: | ---: | ---: |
| Bob | 1 | 1200 | 200 |
| Alice | 2 | 1000 | 150 |
| Charlie | 2 | 1000 | 175 |
| David | 0 | NULL | NULL |

완료 주문 다섯 건의 합은 1,200 + 1,000 + 1,000 = 3,200입니다. 세 고객의 환불 합계는 200 + 150 + 175 = 525입니다. David의 빈 행은 주문 수에 들어가지 않습니다.

`COUNT(DISTINCT o.order_id)`로 주문 수는 복구할 수 있지만, 반복된 주문액은 여전히 합계에 들어갑니다.

두 주문이 각각 600인 경우를 생각해 보세요. `SUM(DISTINCT o.amount)`는 같은 값 600을 한 번만 더합니다. 정답 1,200을 얻으려면 주문 번호로 두 건을 구분해야 합니다.

<!-- lecture-page -->

## 종합 C · 국가를 포함한 고객 보고서

`c_customers`의 활성 고객별로 이름, 국가, 완료 주문 수, 완료 주문액 합계와 총환불액을 구하세요. 완료 주문액이 큰 순으로 정렬하고 동점이면 고객 번호순으로 출력하세요.

| customer_id | name | country | active |
| ---: | --- | --- | ---: |
| 1 | Alice | US | 1 |
| 2 | Bob | Korea | 1 |
| 3 | Charlie | US | 1 |
| 4 | David | Japan | 1 |
| 5 | Eve | Korea | 0 |
| 6 | Frank | US | 1 |

주문이 없거나 취소만 한 고객도 남깁니다. 완료 주문이 없으면 건수는 0, 금액은 `NULL`입니다. 환불이 없으면 환불액도 `NULL`입니다.

앞에서와 같은 이름이 있어도 여기서는 `c_`로 시작하는 세 표를 사용합니다.

<!-- lecture-page -->

## C의 주문 열 건

`c_orders`에서 취소 주문 103번과 106번, 비활성 고객의 주문 107번을 제외합니다.

| order_id | customer_id | status | amount |
| ---: | ---: | --- | ---: |
| 101 | 1 | completed | 700 |
| 102 | 1 | completed | 500 |
| 103 | 1 | cancelled | 900 |
| 104 | 2 | completed | 1500 |
| 105 | 2 | completed | 300 |
| 106 | 3 | cancelled | 800 |
| 107 | 5 | completed | 2000 |
| 108 | 6 | completed | 400 |
| 109 | 6 | completed | 700 |
| 110 | 6 | completed | 300 |

완료 주문은 Alice 두 건, Bob 두 건, Frank 세 건입니다. 여기에 Charlie와 David의 빈 행을 하나씩 더하면 아홉 행입니다.

<!-- lecture-page -->

## C의 환불 일곱 건

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 101 | 50 |
| 503 | 104 | 200 |
| 504 | 104 | 100 |
| 505 | 105 | 50 |
| 506 | 109 | 100 |
| 507 | 109 | 25 |

`c_refunds`의 일곱 행은 101번, 104번, 105번, 109번에 해당합니다. 네 주문의 환불액은 각각 150, 300, 50, 125입니다.

Bob은 104번과 105번을 주문했습니다. 두 주문에서 환불을 세 번 받았으므로 주문 수는 2, 환불액은 300 + 50 = 350이어야 합니다.

<!-- lecture-page -->

## 풀이 C · 고객 번호와 국가

```sql
SELECT c.name, c.country,
       COUNT(o.order_id) AS completed_order_count,
       SUM(o.amount) AS completed_revenue,
       SUM(r.order_refund) AS total_refund
FROM c_customers c
LEFT JOIN c_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM c_refunds GROUP BY order_id
) r ON o.order_id = r.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.name, c.country
ORDER BY completed_revenue DESC, c.customer_id;
```

`o.order_id`와 `r.order_id` 중에서 주문 수를 셀 때는 `o.order_id`를 사용합니다. 환불이 없는 주문 102번의 경우 `r.order_id`가 비어 있기 때문입니다.

<!-- lecture-page -->

## C 검산 · 주문액과 환불액의 출처

| name | country | completed_order_count | completed_revenue | total_refund |
| --- | --- | ---: | ---: | ---: |
| Bob | Korea | 2 | 1800 | 350 |
| Frank | US | 3 | 1400 | 125 |
| Alice | US | 2 | 1200 | 150 |
| Charlie | US | 0 | NULL | NULL |
| David | Japan | 0 | NULL | NULL |

| 고객 | 완료 주문 번호 | 주문액 계산 | 환불액 계산 |
| --- | --- | --- | --- |
| Bob | 104, 105 | 1,500 + 300 | 200 + 100 + 50 |
| Frank | 108, 109, 110 | 400 + 700 + 300 | 100 + 25 |
| Alice | 101, 102 | 700 + 500 | 100 + 50 |

세 고객의 완료 주문은 일곱 건, 주문액은 4,400, 환불액은 625입니다. Charlie와 David는 각각 0건이며 동점일 때는 고객 번호가 작은 Charlie가 먼저 나옵니다.

<!-- lecture-page -->

## 종합 D · 기업 고객별 상품 매출

활성 고객별로 고객명, 지역, 완료 주문 수, 총 판매 수량, 총매출, 총환불액을 구하세요. 총매출이 큰 순으로, 동점이면 고객 번호순으로 정렬하세요.

| customer_id | customer_name | region | active |
| ---: | --- | --- | ---: |
| 1 | Alpha Corp | US | 1 |
| 2 | Beta Labs | Korea | 1 |
| 3 | Gamma Inc | US | 1 |
| 4 | Delta Systems | Japan | 1 |
| 5 | Echo AI | Korea | 0 |
| 6 | Foxtrot Tech | US | 1 |

`d_customers`의 고객명 열은 `customer_name`입니다. 취소 건은 모든 집계에서 제외합니다. 완료 주문이 없는 활성 고객도 0건으로 표시하고, 수량과 매출은 `NULL`로 둡니다.

환불이 없으면 환불액은 `NULL`입니다. 총매출은 환불을 차감하기 전 상품 금액입니다.

<!-- lecture-page -->

## D의 주문과 고객

`d_orders`에는 주문 금액이 없습니다. `d_items`의 각 품목에서 수량에 단가를 곱해 매출을 구합니다.

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 1 | cancelled |
| 104 | 2 | completed |
| 105 | 2 | completed |
| 106 | 3 | cancelled |
| 107 | 5 | completed |
| 108 | 6 | completed |
| 109 | 6 | completed |
| 110 | 6 | completed |

Gamma Inc는 취소 주문만 있고 Delta Systems는 주문이 없습니다. Echo AI의 주문 107번은 완료됐지만 고객이 비활성 상태입니다.

<!-- lecture-page -->

## D의 주문 품목 열두 건 · d_items

| item_id | order_id | product | quantity | unit_price |
| ---: | ---: | --- | ---: | ---: |
| 1001 | 101 | Server | 2 | 500 |
| 1002 | 101 | License | 5 | 100 |
| 1003 | 102 | Support | 1 | 400 |
| 1004 | 103 | Server | 1 | 800 |
| 1005 | 104 | Server | 3 | 500 |
| 1006 | 104 | License | 2 | 100 |
| 1007 | 105 | Support | 2 | 300 |
| 1008 | 107 | Server | 4 | 500 |
| 1009 | 108 | License | 3 | 100 |
| 1010 | 109 | Server | 1 | 500 |
| 1011 | 109 | Support | 1 | 300 |
| 1012 | 110 | License | 10 | 100 |

<!-- lecture-page -->

## D의 환불 여덟 건

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 501 | 101 | 100 |
| 502 | 101 | 50 |
| 503 | 104 | 200 |
| 504 | 104 | 100 |
| 505 | 105 | 50 |
| 506 | 109 | 100 |
| 507 | 109 | 25 |
| 508 | 109 | 25 |

`d_refunds`에서 109번 주문의 환불은 100, 25, 25입니다. 금액이 25인 두 행은 환불 번호가 507과 508로 다릅니다. 세 건을 모두 더하면 150입니다.

이 주문의 상품은 Server 한 개와 Support 한 개입니다. 매출은 500 + 300 = 800입니다. 두 내역을 한꺼번에 붙였을 때 이 값들이 유지되는지 확인해 봅시다.

<!-- lecture-page -->

## 주문 109 · 품목 두 개와 환불 세 건

```sql
SELECT o.order_id, i.item_id, i.quantity * i.unit_price AS revenue,
       r.refund_id, r.refund_amount
FROM d_orders o
LEFT JOIN d_items i ON i.order_id = o.order_id
LEFT JOIN d_refunds r ON r.order_id = o.order_id
WHERE o.order_id = 109
ORDER BY i.item_id, r.refund_id;
```

| order_id | item_id | revenue | refund_id | refund_amount |
| ---: | ---: | ---: | ---: | ---: |
| 109 | 1010 | 500 | 506 | 100 |
| 109 | 1010 | 500 | 507 | 25 |
| 109 | 1010 | 500 | 508 | 25 |
| 109 | 1011 | 300 | 506 | 100 |
| 109 | 1011 | 300 | 507 | 25 |
| 109 | 1011 | 300 | 508 | 25 |

품목마다 환불 세 건이 붙어 2 × 3 = 6행입니다. 매출 합계는 800 × 3 = 2,400으로, 환불 합계는 150 × 2 = 300으로 늘어납니다.

<!-- lecture-page -->

## 품목에서 주문별 수량과 매출로

```sql
SELECT order_id, SUM(quantity) AS order_units,
       SUM(quantity * unit_price) AS order_revenue
FROM d_items GROUP BY order_id
ORDER BY order_id;
```

| order_id | order_units | order_revenue |
| ---: | ---: | ---: |
| 101 | 7 | 1500 |
| 102 | 1 | 400 |
| 103 | 1 | 800 |
| 104 | 5 | 1700 |
| 105 | 2 | 600 |
| 107 | 4 | 2000 |
| 108 | 3 | 300 |
| 109 | 2 | 800 |
| 110 | 10 | 1000 |

<!-- lecture-page -->

## 환불에서 주문별 환불액으로

품목 두 줄인 101번의 수량은 2 + 5 = 7개, 매출은 2 × 500 + 5 × 100 = 1,500입니다. 이제 환불도 주문별로 합산합니다.

```sql
SELECT order_id, SUM(refund_amount) AS order_refund
FROM d_refunds
GROUP BY order_id
ORDER BY order_id;
```

| order_id | order_refund |
| ---: | ---: |
| 101 | 150 |
| 104 | 300 |
| 105 | 50 |
| 109 | 150 |

여덟 건의 환불이 주문 번호 네 개로 묶입니다. 두 요약표에서 109번은 각각 한 행입니다. 주문에 두 표를 붙여도 109번은 한 행입니다.

101번의 150과 109번의 150은 서로 다른 주문에서 나온 환불입니다. 같은 금액을 한 번씩만 더하면 전체 환불 650 중 150이 빠집니다.

<!-- lecture-page -->

## 풀이 D · 주문에 요약표 두 개 연결하기

```sql
SELECT c.customer_name, c.region,
       COUNT(o.order_id) AS completed_order_count,
       SUM(i.order_units) AS total_units,
       SUM(i.order_revenue) AS gross_revenue,
       SUM(r.order_refund) AS total_refund
FROM d_customers c
LEFT JOIN d_orders o ON c.customer_id = o.customer_id
                    AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(quantity) AS order_units,
           SUM(quantity * unit_price) AS order_revenue
    FROM d_items GROUP BY order_id
) i ON i.order_id = o.order_id
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS order_refund
    FROM d_refunds GROUP BY order_id
) r ON r.order_id = o.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.customer_name, c.region
ORDER BY gross_revenue DESC, c.customer_id;
```

<!-- lecture-page -->

## D 검산 · 고객별 수량과 총매출

| customer_name | region | completed_order_count | total_units | gross_revenue | total_refund |
| --- | --- | ---: | ---: | ---: | ---: |
| Beta Labs | Korea | 2 | 7 | 2300 | 350 |
| Foxtrot Tech | US | 3 | 15 | 2100 | 150 |
| Alpha Corp | US | 2 | 8 | 1900 | 150 |
| Gamma Inc | US | 0 | NULL | NULL | NULL |
| Delta Systems | Japan | 0 | NULL | NULL | NULL |

| 고객 | 주문 번호 | 수량 | 매출 | 환불 |
| --- | --- | --- | --- | --- |
| Beta Labs | 104, 105 | 5 + 2 | 1,700 + 600 | 300 + 50 |
| Foxtrot Tech | 108, 109, 110 | 3 + 2 + 10 | 300 + 800 + 1,000 | 150 |
| Alpha Corp | 101, 102 | 7 + 1 | 1,500 + 400 | 150 |

두 요약표는 주문마다 최대 한 행씩 붙습니다. 고객별 `COUNT(o.order_id)`를 합하면 일곱 건입니다. 완료 주문이 없는 두 고객도 결과에 남습니다.

<!-- lecture-page -->

## D 검산 · 표를 하나씩 붙인 뒤의 행 수

활성 고객만 추려 각 단계의 결과를 비교합니다. 대시는 해당 단계에서 아직 계산하지 않은 값입니다.

| 단계 | 행 수 | 주문 수 | 수량 | 매출 | 환불 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 활성 고객 | 5 | — | — | — | — |
| 완료 주문 연결 | 9 | 7 | — | — | — |
| 주문별 품목 합계 연결 | 9 | 7 | 30 | 6,300 | — |
| 주문별 환불 합계 연결 | 9 | 7 | 30 | 6,300 | 650 |
| 고객별 집계 | 5 | 7 | 30 | 6,300 | 650 |

주문 일곱 건에 주문이 없는 두 고객의 행이 더해져 아홉 행이 됩니다. 이후 두 번의 연결에서 행 수가 늘어나면 어느 주문 번호가 반복됐는지 확인합니다.

마지막에 고객별로 묶으면 아홉 행이 다섯 행으로 줄어듭니다. 주문 수와 수량, 매출, 환불 합계는 그대로입니다.

<!-- lecture-page -->

## 복습 · 환불을 뺀 순매출

`net_customers`와 `net_orders`에서 활성 고객의 완료 주문만 집계하세요. 고객명, 주문 수, 수량, 매출, 환불액, 순매출을 출력합니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### net_customers

| customer_id | customer_name | active |
| ---: | --- | ---: |
| 1 | Alice | 1 |
| 2 | Bob | 1 |
| 3 | Chris | 1 |
| 4 | David | 0 |

</div>

<div markdown="1">

### net_orders

| order_id | customer_id | status |
| ---: | ---: | --- |
| 101 | 1 | completed |
| 102 | 1 | completed |
| 103 | 1 | cancelled |
| 104 | 2 | completed |
| 105 | 4 | completed |

</div>

</div>

순매출은 매출에서 환불액을 뺀 값입니다. 주문이 없는 활성 고객도 남기고 모든 빈 숫자는 0으로 표시하세요. 순매출이 큰 순서로 정렬하세요.

<!-- lecture-page -->

## 복습 자료 · 판매 수량과 환불액

`net_items`의 한 행은 주문에 포함된 상품 하나입니다. 상품별로 수량에 단가를 곱합니다.

`net_refunds`에는 101번의 두 환불과 104번의 한 환불이 있습니다.

<div class="lecture-columns" markdown="1">

<div markdown="1">

### net_items

| order_id | product | quantity | unit_price |
| ---: | --- | ---: | ---: |
| 101 | A | 2 | 10 |
| 101 | B | 1 | 20 |
| 102 | C | 3 | 5 |
| 104 | A | 1 | 10 |
| 104 | B | 2 | 20 |
| 104 | C | 1 | 30 |
| 105 | A | 5 | 10 |

</div>

<div markdown="1">

### net_refunds

| refund_id | order_id | refund_amount |
| ---: | ---: | ---: |
| 1 | 101 | 5 |
| 2 | 101 | 3 |
| 3 | 104 | 10 |

</div>

</div>

<!-- lecture-page -->

## 환불이 없는 주문의 순매출

주문 102번의 매출은 3 × 5 = 15입니다. 환불이 없어 오른쪽 열이 `NULL`이면 매출에서 무엇을 빼야 할까요?

```sql
SELECT 15 - NULL AS missing, 15 - COALESCE(NULL, 0) AS net,
       COALESCE(NULL, 0) AS no_sales;
```

| missing | net | no_sales |
| --- | ---: | ---: |
| NULL | 15 | 0 |

`COALESCE`는 왼쪽부터 차례로 확인해 처음으로 `NULL`이 아닌 값을 반환합니다. 이 보고서는 환불 내역이 없을 때 환불액을 0으로 봅니다.

Alice의 두 주문을 행별로 빼면 40 − 8 = 32와 15 − NULL = NULL입니다. 그대로 합치면 32만 남습니다. 매출 55와 환불 8을 따로 합산하고 빼면 47입니다.

<!-- lecture-page -->

## 복습 풀이 · 순매출과 0의 처리

```sql
SELECT c.customer_name, COUNT(o.order_id) AS completed_order_count,
       COALESCE(SUM(i.units), 0) AS total_units,
       COALESCE(SUM(i.revenue), 0) AS gross_revenue,
       COALESCE(SUM(r.refund), 0) AS total_refund,
       COALESCE(SUM(i.revenue), 0) - COALESCE(SUM(r.refund), 0)
           AS net_revenue
FROM net_customers c
LEFT JOIN net_orders o ON c.customer_id = o.customer_id
                      AND o.status = 'completed'
LEFT JOIN (
    SELECT order_id, SUM(quantity) AS units,
           SUM(quantity * unit_price) AS revenue
    FROM net_items GROUP BY order_id
) i ON i.order_id = o.order_id
LEFT JOIN (
    SELECT order_id, SUM(refund_amount) AS refund
    FROM net_refunds GROUP BY order_id
) r ON r.order_id = o.order_id
WHERE c.active = 1
GROUP BY c.customer_id, c.customer_name
ORDER BY net_revenue DESC, c.customer_id;
```

<!-- lecture-page -->

## 복습 검산 · Bob과 Alice의 순매출

| customer_name | completed_order_count | total_units | gross_revenue | total_refund | net_revenue |
| --- | ---: | ---: | ---: | ---: | ---: |
| Bob | 1 | 4 | 80 | 10 | 70 |
| Alice | 2 | 6 | 55 | 8 | 47 |
| Chris | 0 | 0 | 0 | 0 | 0 |

Bob의 104번은 1 × 10 + 2 × 20 + 1 × 30 = 80입니다. 환불 10을 빼면 순매출은 70입니다.

Alice의 101번과 102번을 합하면 수량은 6개, 매출은 40 + 15 = 55입니다. 환불은 5 + 3 = 8이므로 순매출은 47입니다.

Chris의 주문 수는 0입니다. 금액도 0으로 표시하라는 요구에 따라 합계에 `COALESCE`를 적용했습니다. 전체 순매출은 70 + 47 = 117이고 매출 135에서 환불 18을 뺀 값과 같습니다.

<!-- lecture-page -->

## 주문 보고서의 검산 순서

| 확인할 질문 | 확인 방법 |
| --- | --- |
| 누가 결과에 남아야 하는가? | 주문이 없는 고객과 취소만 한 고객을 각각 찾아봅니다. |
| 한 행은 무엇을 뜻하는가? | 주문 번호와 환불 번호가 몇 번씩 나오는지 셉니다. |
| 어느 조건이 행을 없앴는가? | `ON`, `WHERE`, `HAVING`을 적용한 뒤의 결과를 비교합니다. |
| 어떤 금액이 반복됐는가? | 주문별 원금과 연결 후 금액을 대조합니다. |
| 빈 금액을 어떻게 표시하는가? | 보고서가 요구한 `NULL`과 0을 구분합니다. |

[실습 문제](https://sunboogermany.github.io/courses/practical-sql/week-03-practice/)에서 한 주문을 골라 품목과 환불을 직접 적고, 계산한 금액을 쿼리 결과와 비교해 보세요.

### SQLite 문법 참고 자료

- [기본키와 외래키](https://www.sqlite.org/foreignkeys.html) · [JOIN과 조회 순서](https://www.sqlite.org/lang_select.html)
- [집계 함수](https://www.sqlite.org/lang_aggfunc.html) · [COALESCE](https://www.sqlite.org/lang_corefunc.html)
