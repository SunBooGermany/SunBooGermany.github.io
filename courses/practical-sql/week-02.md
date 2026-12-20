---
layout: "course-note"
title: "Week 2 · Aggregation and conditional summaries"
title_ko: "2주차 · 집계와 조건별 요약"
description: "Group employees, count repeat buyers once and track project budgets. Check how each filter changes totals and the denominator of an average."
description_ko: "부서별 연봉과 구매 고객 수, 팀별 예산을 집계합니다. 조건을 어디에 적용하느냐에 따라 합계와 평균의 분모가 어떻게 달라지는지 확인합니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-02/"
updated: "2026-12-20"
material_label: "Week 2 lecture"
material_label_ko: "2주차 강의"
pdf_en: "/assets/courses/practical-sql/week-02-en.pdf"
pdf_ko: "/assets/courses/practical-sql/week-02-ko.pdf"
practice_note: "/courses/practical-sql/week-02-practice/"
lab_bundle: "/assets/courses/practical-sql/week-02-code.zip"
---

## Mean salary of active Engineering staff

HR wants the mean salary of active employees in each department with at least two active employees. Two reports use the same three Engineering records from `payroll`.

| name | salary | active |
| --- | ---: | ---: |
| Alice | 120000 | 1 |
| Bob | 90000 | 1 |
| Grace | 150000 | 0 |

Both reports confirm two active employees. One reports a mean of 120000 dollars and the other 105000. Which calculation includes Grace’s salary?

This week we group records by department, count repeat buyers once and apply separate conditions to headcounts and monetary totals.

<!-- lecture-page -->

## Writing a query and reading its result

Return up to three departments with at least two active employees, ranked by active employees’ mean salary. Start with the output columns in `SELECT`.

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC
LIMIT 3;
```

| Logical step | Question |
| --- | --- |
| `FROM`, `WHERE` | Which source and which rows? |
| `GROUP BY`, `HAVING` | What defines a group? Which groups qualify? |
| `SELECT`, optional `DISTINCT` | What values should appear? Should duplicates remain? |
| `ORDER BY`, `LIMIT`, `OFFSET` | In what order? How many rows should we skip and return? |

SQL syntax fixes the order of the clauses. The table explains the result logically. The database chooses how to access and process the data.

<!-- lecture-page -->

## Seven employees in three departments

In `employees`, each row represents one employee. The `salary` column holds annual pay in dollars. A value of 1 in `active` indicates an active employee.

| name | department | salary | active |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 90000 | 1 |
| Charlie | Finance | 110000 | 1 |
| David | Finance | 80000 | 0 |
| Emma | Sales | 70000 | 1 |
| Frank | Sales | 60000 | 1 |
| Grace | Engineering | 150000 | 1 |

Sorting by department keeps all seven employees. A departmental headcount report needs one row each for Engineering, Finance and Sales. The unit of the output changes from an employee to a department.

<!-- lecture-page -->

## Problem 1 · Headcount by department

Count employees by department in `employees` and label the count `employee_count`.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY department;
```

| department | employee_count |
| --- | ---: |
| Engineering | 3 |
| Finance | 2 |
| Sales | 2 |

`GROUP BY department` collects rows with the same department. The Engineering group contains Alice, Bob and Grace, so `COUNT(*)` returns 3.

`AS` gives the output column a name. Adding the headcounts gives 3 + 2 + 2 = 7, the original row count.

<!-- lecture-page -->

## Problem 2 · Departments by mean salary

Calculate each department’s mean salary using everyone in `employees`. Put the highest mean first.

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;
```

| department | avg_salary |
| --- | ---: |
| Engineering | 120000 |
| Finance | 95000 |
| Sales | 65000 |

For Engineering, (120000 + 90000 + 150000) ÷ 3 = 120000. Finance includes David at 80000, giving (110000 + 80000) ÷ 2 = 95000.

`ORDER BY` can use the output alias `avg_salary`. Omitting `DESC` puts Sales first because it has the lowest mean.

<!-- lecture-page -->

## Checking means against totals and ranges

Find the total, minimum and maximum salaries for each department.

```sql
SELECT department, SUM(salary) AS total_salary,
       MIN(salary) AS min_salary, MAX(salary) AS max_salary
FROM employees
GROUP BY department
ORDER BY department;
```

| department | total_salary | min_salary | max_salary |
| --- | ---: | ---: | ---: |
| Engineering | 360000 | 90000 | 150000 |
| Finance | 190000 | 80000 | 110000 |
| Sales | 130000 | 60000 | 70000 |

The three payrolls sum to 360000 + 190000 + 130000 = 680000 dollars. Dividing by seven employees gives an overall mean of about 97142.86 dollars.

Averaging the three department means gives about 93333.33 dollars. That calculation gives Engineering, with three employees, the same weight as Sales, with two.

<!-- lecture-page -->

## Counting rows and known values

Each row in `directory` represents one employee. One name is missing.

| employee | department |
| --- | --- |
| Alice | Engineering |
| Bob | Engineering |
| NULL | Engineering |

```sql
SELECT department, COUNT(*) AS rows_seen,
       COUNT(employee) AS known_names
FROM directory
GROUP BY department;
```

`COUNT(*)` includes all three rows, so `rows_seen` is 3. `COUNT(employee)` includes only recorded names, so `known_names` is 2. Similarly, `AVG(salary)` uses the count of recorded salaries as its denominator.

In `employees` the name column is called `name`. Check the schema before counting values in a particular column.

<!-- lecture-page -->

## Problem 3 · Two thresholds for a group

Use `employees` to report the department, headcount and mean salary for departments with at least two employees and a mean of at least 90000 dollars.

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING COUNT(*) >= 2 AND AVG(salary) >= 90000
ORDER BY department;
```

| department | employee_count | avg_salary |
| --- | ---: | ---: |
| Engineering | 3 | 120000 |
| Finance | 2 | 95000 |

All three departments pass the headcount threshold. Sales drops out with a mean of 65000.

Using `WHERE salary >= 90000` would remove David from Finance. We need both salaries in the mean before applying the threshold.

<!-- lecture-page -->

## Problem 4 · Active staff with a mean of at least 100000

Use only active employees in `employees`. Return headcount and mean salary for each department with a mean of at least 100000 dollars.

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary
FROM employees
WHERE active = 1
GROUP BY department
HAVING AVG(salary) >= 100000
ORDER BY department;
```

| department | employee_count | avg_salary |
| --- | ---: | ---: |
| Engineering | 3 | 120000 |
| Finance | 1 | 110000 |

After `WHERE` removes David, Charlie is the only person left in Finance. Its mean rises from 95000 to 110000, passing the `HAVING` test.

Use `>=` for “at least.” SQLite reads `>+ 100000` as greater than positive 100000, which excludes the boundary.

<!-- lecture-page -->

## Problem 5 · At least two active employees

In `employees`, use only active staff. Report headcount and mean salary for departments with at least two active employees, highest mean first.

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary
FROM employees
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC;
```

| department | employee_count | avg_salary |
| --- | ---: | ---: |
| Engineering | 3 | 120000 |
| Sales | 2 | 65000 |

We start with the same six people as in problem 4. Finance drops out despite its mean of 110000 because only one person remains. Sales qualifies with two people and a mean of 65000.

`WHERE` checks each person’s status. `HAVING` checks the resulting count. Adding `LIMIT 3` would still return only two rows.

<!-- lecture-page -->

## Problem 6 · Distinct buyers by department

One row in `purchases` records one purchase. Buying the same product twice creates two rows. How many customers bought something in each department?

| customer | department | product |
| --- | --- | --- |
| A | Sales | Laptop |
| A | Sales | Mouse |
| B | Sales | Laptop |
| C | Engineering | Laptop |
| C | Engineering | Laptop |

```sql
SELECT department, COUNT(DISTINCT customer) AS customer_count
FROM purchases
GROUP BY department
ORDER BY department;
```

Sales has three purchases by A, A and B, giving two buyers. Both Engineering purchases belong to C, giving one buyer. `COUNT(DISTINCT customer)` counts each customer code once within its group.

<!-- lecture-page -->

## Problem 7 · A customer list for each department

List each department and customer pair once in `purchases`. Within each department, sort by customer code.

```sql
SELECT DISTINCT department, customer
FROM purchases
ORDER BY department, customer;
```

| department | customer |
| --- | --- |
| Engineering | C |
| Sales | A |
| Sales | B |

Suppose we used `GROUP BY department` and put `customer` in the output alongside a count. Sales gets one row. Should its customer be A or B?

SQLite permits such an ungrouped column, but a simple count does not specify which customer to display. The roster needs both the department and the customer to identify an output row.

<!-- lecture-page -->

## A customer list in one cell

To keep one row per department and still show every buyer, combine the customer codes into one string.

```sql
SELECT department,
       GROUP_CONCAT(DISTINCT customer) AS customers
FROM purchases
GROUP BY department
ORDER BY department;
```

| department | customers |
| --- | --- |
| Engineering | C |
| Sales | A,B |

SQLite’s `GROUP_CONCAT` joins several values into a string. Within Sales, removing duplicates from A, A, B leaves A and B, separated by a comma.

The outer `ORDER BY department` sorts the department rows. It leaves the order inside the string unspecified, so `B,A` is also possible. Separate rows as in problem 7 make further queries by customer easier.

<!-- lecture-page -->

## Grouping by department and product

The `purchases_plus` table adds one purchase each from D and E to the five original purchases.

| customer | department | product |
| --- | --- | --- |
| A | Sales | Laptop |
| A | Sales | Mouse |
| B | Sales | Laptop |
| C | Engineering | Laptop |
| C | Engineering | Laptop |
| D | Engineering | Mouse |
| E | Sales | Mouse |

Department alone gives two groups. Each department has Laptop and Mouse purchases, so grouping by both columns gives four groups. A Laptop in Sales belongs to a different group from a Laptop in Engineering.

<!-- lecture-page -->

## Problem 8 · Counts for each product and department

Count the purchases for each department and product pair in `purchases_plus`.

```sql
SELECT department, product, COUNT(*) AS purchase_count
FROM purchases_plus
GROUP BY department, product
ORDER BY department, product;
```

| department | product | purchase_count |
| --- | --- | ---: |
| Engineering | Laptop | 2 |
| Engineering | Mouse | 1 |
| Sales | Laptop | 2 |
| Sales | Mouse | 2 |

C made both Laptop purchases in Engineering. Each row records one transaction, so we keep both.

Adding the four counts gives 2 + 1 + 2 + 2 = 7. Compare that sum with the source row count to check that each purchase went into one group.

<!-- lecture-page -->

## Problem 9 · Buyers for each product and department

Use the same groups as in problem 8. Count distinct buyers within each group.

```sql
SELECT department, product,
       COUNT(DISTINCT customer) AS customer_count
FROM purchases_plus
GROUP BY department, product
ORDER BY department, product;
```

| department | product | customer_count |
| --- | --- | ---: |
| Engineering | Laptop | 1 |
| Engineering | Mouse | 1 |
| Sales | Laptop | 2 |
| Sales | Mouse | 2 |

Engineering has C, C for Laptop, giving one customer. Sales has A, B for Laptop, giving two. Each group had two purchases.

The product counts in Sales add up to four buyers, yet only three people bought anything in Sales overall. A bought both products, so A contributes once to each product count alongside B and E.

<!-- lecture-page -->

## Problem 10 · Pairs with at least two purchases

In `purchases_plus`, keep department and product pairs with at least two purchases. Sort by descending count.

```sql
SELECT department, product, COUNT(*) AS purchase_count
FROM purchases_plus
GROUP BY department, product
HAVING COUNT(*) >= 2
ORDER BY purchase_count DESC, department, product;
```

| department | product | purchase_count |
| --- | --- | ---: |
| Engineering | Laptop | 2 |
| Sales | Laptop | 2 |
| Sales | Mouse | 2 |

Only Mouse in Engineering drops out with one purchase. The remaining counts all equal two, so department and product determine their order.

SQLite accepts `HAVING purchase_count >= 2` in this query. PostgreSQL does not allow an output alias in `HAVING` at the same query level. Writing the aggregate expression works in both.

<!-- lecture-page -->

## Assigning a value to each row with CASE

The first conditional totals use `staff`, a five-person roster. In Finance, Charlie is active and David is inactive.

```sql
SELECT name, active,
       CASE WHEN active = 1 THEN 1 ELSE 0 END AS flag
FROM staff
WHERE department = 'Finance';
```

| name | active | flag |
| --- | ---: | ---: |
| Charlie | 1 | 1 |
| David | 0 | 0 |

`CASE` evaluates the `WHEN` condition for each row. A match supplies the `THEN` value. Otherwise this expression returns 0 from `ELSE`. Close the expression with `END`.

Keeping both rows gives a headcount of two. Adding 1 and 0 in the final column gives the active count of one from the same records.

<!-- lecture-page -->

## Problem 11 · Total and active headcounts

Report total and active employees together for each department in `staff`.

| name | department | salary | active |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 90000 | 1 |
| Charlie | Finance | 110000 | 1 |
| David | Finance | 80000 | 0 |
| Emma | Sales | 70000 | 1 |

```sql
SELECT department, COUNT(*) AS total_count,
       SUM(CASE WHEN active = 1 THEN 1 ELSE 0 END) AS active_count
FROM staff
GROUP BY department
ORDER BY department;
```

Both Engineering employees are active. One of the two Finance employees is active, as is Emma, the sole employee in Sales. Across the three departments, four of five employees are active.

<!-- lecture-page -->

## Problem 12 · Salaries of at least 100000 dollars

In `staff`, show the total headcount and the count earning at least 100000 dollars in each department.

```sql
SELECT department, COUNT(*) AS total_count,
       SUM(CASE WHEN salary >= 100000 THEN 1 ELSE 0 END)
         AS high_salary_count
FROM staff
GROUP BY department
ORDER BY department;
```

| department | total_count | high_salary_count |
| --- | ---: | ---: |
| Engineering | 2 | 1 |
| Finance | 2 | 1 |
| Sales | 1 | 0 |

Alice contributes 1 and Bob 0 in Engineering. Only Charlie contributes 1 in Finance. Emma contributes 0 in Sales.

If we changed only `SUM` to `COUNT`, what would the final column show for Sales?

<!-- lecture-page -->

## How COUNT treats zero and NULL

Apply the same salary threshold to the five people in `staff`. Change only the value returned when the test fails.

```sql
SELECT COUNT(CASE WHEN salary >= 100000
                  THEN 1 ELSE 0 END) AS non_null_count,
       COUNT(CASE WHEN salary >= 100000
                  THEN 1 END) AS high_salary_count
FROM staff;
```

| When the test fails | Alice, Bob, Charlie, David, Emma | COUNT result |
| --- | --- | ---: |
| `ELSE 0` | 1, 0, 1, 0, 0 | 5 |
| No `ELSE` | 1, NULL, 1, NULL, NULL | 2 |

Zero is a known value, so `COUNT` includes it. Omitting `ELSE` gives 1 on a match and `NULL` otherwise.

To count the two qualifying employees, sum the ones and zeros or count the non-null entries in the second row.

<!-- lecture-page -->

## When WHERE removes a department

If we need only departments with at least one employee earning 100000 dollars or more and the corresponding counts, we can filter first.

```sql
SELECT department, COUNT(*) AS high_salary_count
FROM staff
WHERE salary >= 100000
GROUP BY department
ORDER BY department;
```

| department | high_salary_count |
| --- | ---: |
| Engineering | 1 |
| Finance | 1 |

Only Alice and Charlie remain in `staff` after filtering. Sales has no qualifying employees and produces no group.

Problem 12 must show one employee and zero qualifying employees in Sales. Keep all rows and apply the salary condition inside `CASE` for that measure.

<!-- lecture-page -->

## Payroll and employment status

Problems 13 through 16 use `payroll`. In this roster Grace is inactive and Frank earns 105000 dollars.

| name | department | salary | active |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 90000 | 1 |
| Grace | Engineering | 150000 | 0 |
| Charlie | Finance | 110000 | 1 |
| David | Finance | 80000 | 0 |
| Emma | Sales | 70000 | 1 |
| Frank | Sales | 105000 | 1 |

Each salary is recorded and each activity flag is either 0 or 1. The two status counts should add up to headcount, and the two salary subtotals should add up to the full payroll.

<!-- lecture-page -->

## Problem 13 · Active and inactive employees

Report total, active and inactive headcounts by department in `payroll`.

```sql
SELECT department, COUNT(*) AS total_count,
       SUM(CASE WHEN active = 1 THEN 1 ELSE 0 END) AS active_count,
       SUM(CASE WHEN active = 0 THEN 1 ELSE 0 END) AS inactive_count
FROM payroll
GROUP BY department
ORDER BY department;
```

| department | total_count | active_count | inactive_count |
| --- | ---: | ---: | ---: |
| Engineering | 3 | 2 | 1 |
| Finance | 2 | 1 | 1 |
| Sales | 2 | 2 | 0 |

Both people in Sales are active. For the inactive count, `ELSE 0` gives 0 + 0 = 0. Omitting it leaves two nulls, so `SUM` returns `NULL`.

The seven employees split into five active and two inactive employees.

<!-- lecture-page -->

## Problem 14 · Employees meeting both conditions

For each department in `payroll`, count all employees, those earning at least 100000 dollars and those who also have active status.

```sql
SELECT department, COUNT(*) AS total_count,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count,
       COUNT(CASE WHEN salary >= 100000 AND active = 1
                  THEN 1 END) AS high_salary_active_count
FROM payroll
GROUP BY department
ORDER BY department;
```

| department | total_count | high_salary_count | high_salary_active_count |
| --- | ---: | ---: | ---: |
| Engineering | 3 | 2 | 1 |
| Finance | 2 | 1 | 1 |
| Sales | 2 | 1 | 1 |

In Engineering, Alice and Grace meet the salary threshold. Only Alice also satisfies `AND active = 1`. Bob is active but earns 90000 dollars.

<!-- lecture-page -->

## Problem 15 · Payroll by employment status

Use `payroll` to find each department’s total salaries and its subtotals for active and inactive employees.

```sql
SELECT department, SUM(salary) AS total_salary,
       SUM(CASE WHEN active = 1 THEN salary ELSE 0 END)
         AS active_salary,
       SUM(CASE WHEN active = 0 THEN salary ELSE 0 END)
         AS inactive_salary
FROM payroll
GROUP BY department
ORDER BY department;
```

| department | total_salary | active_salary | inactive_salary |
| --- | ---: | ---: | ---: |
| Engineering | 360000 | 210000 | 150000 |
| Finance | 190000 | 110000 | 80000 |
| Sales | 175000 | 175000 | 0 |

`THEN salary` contributes the salary of each qualifying person. In Engineering, 210000 dollars for active employees plus 150000 for inactive employees gives 360000 in total.

<!-- lecture-page -->

## The denominator of a conditional mean

When calculating mean pay for active Engineering employees, what happens if we enter zero for inactive employees?

```sql
SELECT AVG(CASE WHEN active = 1 THEN salary END) AS active_mean,
       AVG(CASE WHEN active = 1 THEN salary ELSE 0 END)
         AS zero_filled_mean
FROM payroll
WHERE department = 'Engineering';
```

| Treatment of Grace | Inputs to the mean | Calculation | Result |
| --- | --- | --- | ---: |
| No `ELSE` | 120000, 90000, NULL | 210000 ÷ 2 | 105000 |
| `ELSE 0` | 120000, 90000, 0 | 210000 ÷ 3 | 70000 |

The numerator stays the same. `AVG` includes every recorded value in the denominator. Supplying zero therefore counts Grace as a third person.

With no active employees, the active mean is `NULL` because there are no qualifying salaries to average.

<!-- lecture-page -->

## Problem 16 · One department, two means

Use `payroll` to report headcount, mean pay and the count earning at least 100000 dollars for active staff in departments with at least two active employees. Which figures below are wrong?

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count
FROM payroll
GROUP BY department
HAVING COUNT(CASE WHEN active = 1 THEN 1 END) >= 2
ORDER BY avg_salary DESC, department;
```

| department | employee_count | avg_salary | high_salary_count |
| --- | ---: | ---: | ---: |
| Engineering | 3 | 120000 | 2 |
| Sales | 2 | 87500 | 1 |

Engineering passes because it has two active employees. `HAVING` decides which groups remain, so Grace still contributes to all three measures. The opening figure of 120000 dollars is the mean for three people.

<!-- lecture-page -->

## Solution 16 · Filtering before aggregation

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count
FROM payroll
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC, department;
```

| department | employee_count | avg_salary | high_salary_count |
| --- | ---: | ---: | ---: |
| Engineering | 2 | 105000 | 1 |
| Sales | 2 | 87500 | 1 |

`WHERE` removes Grace and David. Only Alice and Bob remain in Engineering. Their mean is (120000 + 90000) ÷ 2 = 105000 dollars. Only Alice meets the salary threshold.

Finance has one remaining employee and fails `HAVING`. Both Sales employees are active, so the figures for Sales stay the same.

<!-- lecture-page -->

## Case study 1 · A new employee roster

Use `roster` to report active headcount, mean pay and the count earning at least 100000 dollars among active employees. Require at least two active employees per department. Sort by descending mean, then department.

| employee_id | name | department | salary | active |
| ---: | --- | --- | ---: | ---: |
| 1 | Alice | Engineering | 120000 | 1 |
| 2 | Bob | Engineering | 90000 | 1 |
| 3 | Chris | Engineering | 150000 | 0 |
| 4 | David | Finance | 115000 | 1 |
| 5 | Emma | Finance | 95000 | 1 |
| 6 | Frank | Finance | 80000 | 0 |
| 7 | Grace | Sales | 105000 | 1 |
| 8 | Henry | Sales | 75000 | 1 |
| 9 | Irene | Sales | 65000 | 1 |

<!-- lecture-page -->

## Solution 1 · Departments with equal means

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count
FROM roster
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC, department;
```

| department | employee_count | avg_salary | high_salary_count |
| --- | ---: | ---: | ---: |
| Engineering | 2 | 105000 | 1 |
| Finance | 2 | 105000 | 1 |
| Sales | 3 | 81666.67 | 1 |

Exclude Chris and Frank. Engineering has 120000 + 90000 and Finance has 115000 + 95000. Both totals are 210000 dollars for two employees.

Sales has 245000 ÷ 3, about 81666.67 dollars. The table displays the mean rounded to two decimal places.

<!-- lecture-page -->

## Case study 2 · Orders and sales by product

Each row of `orders` represents one order. Use completed orders only. Report order count, distinct buyers and revenue for category and product pairs with at least two orders. Sort by revenue descending.

| order_id | customer | category | product | amount | completed |
| ---: | --- | --- | --- | ---: | ---: |
| 1 | A | Electronics | Laptop | 1500 | 1 |
| 2 | A | Electronics | Mouse | 50 | 1 |
| 3 | B | Electronics | Laptop | 1400 | 1 |
| 4 | B | Electronics | Mouse | 60 | 0 |
| 5 | C | Furniture | Desk | 700 | 1 |
| 6 | C | Furniture | Chair | 300 | 1 |
| 7 | D | Furniture | Desk | 650 | 1 |
| 8 | D | Furniture | Chair | 250 | 0 |
| 9 | E | Electronics | Laptop | 1600 | 1 |
| 10 | A | Electronics | Laptop | 1450 | 1 |

<!-- lecture-page -->

## Solution 2 · Four orders from three buyers

```sql
SELECT category, product, COUNT(*) AS order_count,
       COUNT(DISTINCT customer) AS customer_count,
       SUM(amount) AS total_revenue
FROM orders
WHERE completed = 1
GROUP BY category, product
HAVING COUNT(*) >= 2
ORDER BY total_revenue DESC, category, product;
```

| category | product | order_count | customer_count | total_revenue |
| --- | --- | ---: | ---: | ---: |
| Electronics | Laptop | 4 | 3 | 5950 |
| Furniture | Desk | 2 | 2 | 1350 |

Removing incomplete orders 4 and 8 leaves Mouse and Chair with one order each. Laptop orders 1, 3, 9 and 10 belong to A, B, E and A. Both of A’s orders contribute revenue, but A counts as one buyer.

Laptop revenue is 1500 + 1400 + 1600 + 1450 = 5950. Desk revenue is 700 + 650 = 1350.

<!-- lecture-page -->

## Case study 3 · Projects and budgets by team

For teams with at least three projects in `projects`, count all, active and completed projects. Include cancellations in the total. Sum the budgets of high-priority projects and put the largest sum first.

| project_id | team | status | budget | priority |
| ---: | --- | --- | ---: | --- |
| 1 | AI | completed | 500000 | high |
| 2 | AI | active | 800000 | high |
| 3 | AI | active | 300000 | medium |
| 4 | AI | cancelled | 200000 | low |
| 5 | Cloud | active | 600000 | high |
| 6 | Cloud | completed | 400000 | medium |
| 7 | Cloud | completed | 350000 | high |
| 8 | Data | active | 250000 | medium |
| 9 | Data | cancelled | 150000 | low |
| 10 | Data | active | 450000 | high |

<!-- lecture-page -->

## Solution 3 · Combining counts and budgets

```sql
SELECT team, COUNT(*) AS total_projects,
       COUNT(CASE WHEN status = 'active' THEN 1 END)
         AS active_projects,
       COUNT(CASE WHEN status = 'completed' THEN 1 END)
         AS completed_projects,
       SUM(CASE WHEN priority = 'high' THEN budget ELSE 0 END)
         AS high_priority_budget
FROM projects
GROUP BY team
HAVING COUNT(*) >= 3
ORDER BY high_priority_budget DESC, team;
```

Apply `status` to the two status counts and `priority` to the budget sum. Each cancelled project still contributes to its team’s total.

Applying `WHERE status = 'active'` first would leave AI with two projects, Cloud with one and Data with two. No team would meet the three-project threshold.

<!-- lecture-page -->

## Checking the project report

| team | total_projects | active_projects | completed_projects | high_priority_budget |
| --- | ---: | ---: | ---: | ---: |
| AI | 4 | 2 | 1 | 1300000 |
| Cloud | 3 | 1 | 2 | 950000 |
| Data | 3 | 2 | 0 | 450000 |

| Team | High-priority project IDs | Budget sum |
| --- | --- | ---: |
| AI | 1, 2 | 500000 + 800000 = 1300000 |
| Cloud | 5, 7 | 600000 + 350000 = 950000 |
| Data | 10 | 450000 |

Data has two active projects and one cancellation. It has zero completed projects but qualifies with three projects in total.

The totals add up to ten. Subtracting five active and three completed projects leaves the two cancelled projects, 4 and 9.

<!-- lecture-page -->

## Checks for a grouped report

| Question | Clause or expression | Example to check |
| --- | --- | --- |
| Which rows leave every measure? | `WHERE` | Incomplete orders 4 and 8 |
| What defines an output row? | `GROUP BY` | A department and product pair |
| How often does a buyer count? | `COUNT(DISTINCT …)` | A bought two laptops |
| Does the condition apply to one measure? | `CASE WHEN` | High-priority budgets |
| Which groups qualify? | `HAVING` | Teams with at least three projects |

Pick one group in the [exercises](/courses/practical-sql/week-02-practice/). Check the count, total and denominator of the mean by hand, then compare them with your query.

### SQL references

- SQLite · [Grouping and filtering](https://www.sqlite.org/lang_select.html) · [Aggregate functions](https://www.sqlite.org/lang_aggfunc.html) · [CASE expressions](https://www.sqlite.org/lang_expr.html)
- PostgreSQL · [Output columns and aliases in SELECT](https://www.postgresql.org/docs/current/sql-select.html)

<!-- ko -->

## Engineering 재직자의 평균 연봉

인사팀은 재직자가 두 명 이상인 부서의 재직자 평균 연봉을 요청했습니다. `payroll`에서 Engineering 직원 세 명을 뽑아 보니 보고서 두 개가 서로 다른 평균을 제시합니다.

| name | salary | active |
| --- | ---: | ---: |
| Alice | 120000 | 1 |
| Bob | 90000 | 1 |
| Grace | 150000 | 0 |

두 보고서 모두 재직자 두 명을 확인했는데 평균은 120000달러와 105000달러로 갈렸습니다. 어느 계산에 Grace의 연봉이 들어갔을까요?

이번 주에는 부서별로 행을 묶고, 반복 구매한 고객을 한 번씩 세고, 조건에 따라 인원과 금액을 따로 집계합니다.

<!-- lecture-page -->

## 쿼리 작성 순서와 결과를 읽는 순서

재직자가 두 명 이상인 부서를 평균 연봉순으로 최대 세 곳까지 조회합니다. `SELECT`에는 보고서에 표시할 열을 먼저 적습니다.

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC
LIMIT 3;
```

| 논리 순서 | 확인할 내용 |
| --- | --- |
| `FROM`, `WHERE` | 어느 표에서 누구를 남기는가? |
| `GROUP BY`, `HAVING` | 무엇을 기준으로 묶고 어떤 그룹을 남기는가? |
| `SELECT`, 필요하면 `DISTINCT` | 어떤 값을 출력하고 중복 행을 제거할 것인가? |
| `ORDER BY`, `LIMIT`, `OFFSET` | 어떤 순서로 몇 행을 건너뛰고 몇 행까지 읽는가? |

절을 적는 순서는 문법으로 정해져 있습니다. 표의 순서는 결과를 이해하는 방법이고, 실제 데이터를 읽고 계산할 순서는 데이터베이스가 결정합니다.

<!-- lecture-page -->

## 직원 일곱 명과 세 부서

기본 문제의 `employees`에는 직원 한 명당 한 행이 있습니다. `salary`는 연봉(달러)이고 `active`가 1이면 재직 중입니다.

| name | department | salary | active |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 90000 | 1 |
| Charlie | Finance | 110000 | 1 |
| David | Finance | 80000 | 0 |
| Emma | Sales | 70000 | 1 |
| Frank | Sales | 60000 | 1 |
| Grace | Engineering | 150000 | 1 |

부서명순으로 정렬해도 직원 일곱 명은 그대로입니다. 부서별 인원 보고서에는 Engineering, Finance, Sales가 한 줄씩 필요합니다. 결과 한 행이 뜻하는 대상이 직원에서 부서로 바뀝니다.

<!-- lecture-page -->

## 문제 1 · 부서별 직원 수

`employees`에서 부서별로 직원 수를 세고 열 이름을 `employee_count`로 지정하세요.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
ORDER BY department;
```

| department | employee_count |
| --- | ---: |
| Engineering | 3 |
| Finance | 2 |
| Sales | 2 |

`GROUP BY department`는 같은 부서의 행을 모읍니다. Engineering에는 Alice, Bob, Grace의 세 행이 있으므로 `COUNT(*)`가 3을 반환합니다.

`AS`로 결과 열에 이름을 붙입니다. 부서별 인원을 더하면 3 + 2 + 2 = 7로 원래 행 수와 일치합니다.

<!-- lecture-page -->

## 문제 2 · 평균 연봉이 높은 부서부터

`employees`에서 재직 여부에 관계없이 부서별 평균 연봉을 구하고 높은 순서대로 정렬하세요.

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;
```

| department | avg_salary |
| --- | ---: |
| Engineering | 120000 |
| Finance | 95000 |
| Sales | 65000 |

Engineering은 (120000 + 90000 + 150000) ÷ 3 = 120000입니다. Finance에서는 David의 80000도 포함하므로 (110000 + 80000) ÷ 2 = 95000입니다.

`ORDER BY`에서 결과 열의 별칭 `avg_salary`를 사용할 수 있습니다. `DESC`를 생략하면 평균이 가장 낮은 Sales부터 나옵니다.

<!-- lecture-page -->

## 합계와 범위로 평균 검산하기

부서별 연봉 총액과 최저·최고 연봉을 함께 구합니다.

```sql
SELECT department, SUM(salary) AS total_salary,
       MIN(salary) AS min_salary, MAX(salary) AS max_salary
FROM employees
GROUP BY department
ORDER BY department;
```

| department | total_salary | min_salary | max_salary |
| --- | ---: | ---: | ---: |
| Engineering | 360000 | 90000 | 150000 |
| Finance | 190000 | 80000 | 110000 |
| Sales | 130000 | 60000 | 70000 |

세 부서의 총액을 더하면 360000 + 190000 + 130000 = 680000달러입니다. 일곱 명의 전체 평균은 약 97142.86달러입니다.

부서 평균 세 개를 더해 3으로 나누면 약 93333.33달러가 됩니다. 직원이 세 명인 Engineering과 두 명인 Sales에 같은 가중치를 주기 때문에 직원별 평균과 차이가 납니다.

<!-- lecture-page -->

## COUNT가 세는 행과 값

`directory`에는 직원마다 한 행이 있지만 한 명의 이름이 누락됐습니다.

| employee | department |
| --- | --- |
| Alice | Engineering |
| Bob | Engineering |
| NULL | Engineering |

```sql
SELECT department, COUNT(*) AS rows_seen,
       COUNT(employee) AS known_names
FROM directory
GROUP BY department;
```

`COUNT(*)`는 세 행을 모두 세므로 `rows_seen`은 3입니다. `COUNT(employee)`는 이름이 있는 두 행만 세므로 `known_names`는 2입니다. `AVG(salary)`도 연봉이 입력된 행 수를 분모로 사용합니다.

`employees`의 이름 열은 `name`입니다. 열을 지정해 셀 때는 해당 표의 스키마부터 확인합니다.

<!-- lecture-page -->

## 문제 3 · 인원과 평균을 모두 충족하는 부서

`employees`에서 직원이 두 명 이상이고 평균 연봉이 90000달러 이상인 부서의 이름, 인원, 평균을 구하세요.

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING COUNT(*) >= 2 AND AVG(salary) >= 90000
ORDER BY department;
```

| department | employee_count | avg_salary |
| --- | ---: | ---: |
| Engineering | 3 | 120000 |
| Finance | 2 | 95000 |

세 부서가 모두 인원 기준을 통과하지만 Sales는 평균이 65000이라 제외됩니다.

`WHERE salary >= 90000`으로 먼저 거르면 Finance에서 David가 빠집니다. 두 사람의 평균을 구한 뒤 그 평균에 90000달러 기준을 적용해야 합니다.

<!-- lecture-page -->

## 문제 4 · 재직자 평균이 100000달러 이상인 부서

`employees`에서 재직자만 남긴 뒤 부서별 인원과 평균 연봉을 구하세요. 평균이 100000달러 이상인 부서만 출력합니다.

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary
FROM employees
WHERE active = 1
GROUP BY department
HAVING AVG(salary) >= 100000
ORDER BY department;
```

| department | employee_count | avg_salary |
| --- | ---: | ---: |
| Engineering | 3 | 120000 |
| Finance | 1 | 110000 |

`WHERE`가 David를 제외하면 Finance에는 Charlie 한 명만 남습니다. 평균이 95000에서 110000으로 바뀌어 `HAVING`을 통과합니다.

‘이상’은 `>=`로 적습니다. SQLite에서 `>+ 100000`은 양수 100000보다 커야 한다는 뜻으로 해석되므로 경계값을 놓칩니다.

<!-- lecture-page -->

## 문제 5 · 재직자가 두 명 이상인 부서

`employees`에서 재직자만 집계합니다. 재직자가 두 명 이상인 부서의 인원과 평균 연봉을 구해 평균이 높은 순으로 정렬하세요.

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary
FROM employees
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC;
```

| department | employee_count | avg_salary |
| --- | ---: | ---: |
| Engineering | 3 | 120000 |
| Sales | 2 | 65000 |

문제 4와 같은 여섯 명에서 출발합니다. 이번에는 평균이 110000인 Finance가 한 명이라 빠지고 평균이 65000인 Sales는 두 명이라 남습니다.

`WHERE`에서 개인의 재직 여부를 검사하고 `HAVING`에서 집계한 인원수를 검사합니다. 이 쿼리에 `LIMIT 3`을 붙여도 결과는 두 행입니다.

<!-- lecture-page -->

## 문제 6 · 부서별로 서로 다른 고객 수

`purchases`의 한 행은 구매 한 건입니다. 같은 고객이 같은 상품을 두 번 사면 두 행이 생깁니다. 부서별로 몇 명이 구매했을까요?

| customer | department | product |
| --- | --- | --- |
| A | Sales | Laptop |
| A | Sales | Mouse |
| B | Sales | Laptop |
| C | Engineering | Laptop |
| C | Engineering | Laptop |

```sql
SELECT department, COUNT(DISTINCT customer) AS customer_count
FROM purchases
GROUP BY department
ORDER BY department;
```

Sales는 A, A, B의 세 건을 두 명이 구매했습니다. Engineering은 두 건 모두 C가 구매해 고객 수가 한 명입니다. `COUNT(DISTINCT customer)`는 부서 안에서 고객 코드의 중복을 제거한 뒤 셉니다.

<!-- lecture-page -->

## 문제 7 · 부서별 고객 명단

`purchases`에서 부서와 고객의 조합을 한 번씩 나열하세요. 부서가 같으면 고객 코드 순으로 정렬합니다.

```sql
SELECT DISTINCT department, customer
FROM purchases
ORDER BY department, customer;
```

| department | customer |
| --- | --- |
| Engineering | C |
| Sales | A |
| Sales | B |

`GROUP BY department`로 Sales를 한 행으로 줄인 뒤 `customer`를 그대로 출력한다면 그 칸에 A와 B 중 누구를 적어야 할까요?

SQLite는 이처럼 그룹 안에서 값이 하나로 정해지지 않는 열도 허용하지만, 단순히 인원수를 세는 쿼리에서는 어떤 고객이 표시될지 보장하지 않습니다. 명단에는 부서와 고객이 모두 필요합니다.

<!-- lecture-page -->

## 고객 명단을 한 칸에 표시하는 방법

보고서에서 부서별로 한 행을 유지하면서 고객을 전부 표시하려면 고객 코드를 문자열 하나로 모읍니다.

```sql
SELECT department,
       GROUP_CONCAT(DISTINCT customer) AS customers
FROM purchases
GROUP BY department
ORDER BY department;
```

| department | customers |
| --- | --- |
| Engineering | C |
| Sales | A,B |

`GROUP_CONCAT`은 SQLite에서 여러 값을 이어 붙이는 집계 함수입니다. Sales의 A, A, B에서 중복을 제거하고 A와 B를 쉼표로 연결합니다.

바깥의 `ORDER BY department`는 부서 행만 정렬합니다. 문자열 내부의 순서는 이 쿼리에서 보장되지 않으므로 `B,A`도 같은 명단입니다. 고객별로 다시 조회할 때는 문제 7의 행 구조가 편합니다.

<!-- lecture-page -->

## 부서와 상품을 함께 묶는 기준

`purchases_plus`는 다섯 건의 구매에 D와 E의 구매 한 건씩을 더한 표입니다.

| customer | department | product |
| --- | --- | --- |
| A | Sales | Laptop |
| A | Sales | Mouse |
| B | Sales | Laptop |
| C | Engineering | Laptop |
| C | Engineering | Laptop |
| D | Engineering | Mouse |
| E | Sales | Mouse |

부서만 구별하면 두 그룹입니다. 부서와 상품을 함께 구별하면 각 부서에 Laptop과 Mouse가 있어 네 그룹입니다. 같은 Laptop이라도 부서가 다르면 별도 그룹에 넣습니다.

<!-- lecture-page -->

## 문제 8 · 부서·상품별 구매 횟수

`purchases_plus`에서 부서와 상품의 조합마다 구매 건수를 구하세요.

```sql
SELECT department, product, COUNT(*) AS purchase_count
FROM purchases_plus
GROUP BY department, product
ORDER BY department, product;
```

| department | product | purchase_count |
| --- | --- | ---: |
| Engineering | Laptop | 2 |
| Engineering | Mouse | 1 |
| Sales | Laptop | 2 |
| Sales | Mouse | 2 |

Engineering의 Laptop 두 건은 모두 C가 샀습니다. 한 행이 구매 한 건이므로 두 행을 그대로 셉니다.

네 그룹의 구매 건수는 2 + 1 + 2 + 2 = 7입니다. 구매 한 건이 정확히 한 그룹에 들어갔는지 원본 행 수와 대조할 수 있습니다.

<!-- lecture-page -->

## 문제 9 · 부서·상품별 구매 고객 수

문제 8과 똑같이 묶고, 각 상품을 구입한 서로 다른 고객 수를 구하세요.

```sql
SELECT department, product,
       COUNT(DISTINCT customer) AS customer_count
FROM purchases_plus
GROUP BY department, product
ORDER BY department, product;
```

| department | product | customer_count |
| --- | --- | ---: |
| Engineering | Laptop | 1 |
| Engineering | Mouse | 1 |
| Sales | Laptop | 2 |
| Sales | Mouse | 2 |

Engineering의 Laptop은 C, C이므로 1명입니다. Sales의 Laptop은 A, B이므로 2명입니다. 두 그룹 모두 구매는 두 건이었습니다.

Sales에서 상품별 고객 수를 더하면 4명이지만 부서 전체로는 A, B, E 세 명입니다. A가 두 상품을 모두 샀기 때문에 상품별로 한 번씩 집계됩니다.

<!-- lecture-page -->

## 문제 10 · 두 번 이상 팔린 조합

`purchases_plus`에서 부서·상품별 구매가 두 건 이상인 조합을 건수 내림차순으로 출력하세요.

```sql
SELECT department, product, COUNT(*) AS purchase_count
FROM purchases_plus
GROUP BY department, product
HAVING COUNT(*) >= 2
ORDER BY purchase_count DESC, department, product;
```

| department | product | purchase_count |
| --- | --- | ---: |
| Engineering | Laptop | 2 |
| Sales | Laptop | 2 |
| Sales | Mouse | 2 |

Engineering의 Mouse만 한 건이라 빠집니다. 남은 세 그룹은 모두 두 건이어서 부서와 상품을 차례로 비교해 순서를 정합니다.

SQLite에서는 이 쿼리의 `HAVING purchase_count >= 2`도 동작합니다. PostgreSQL에서는 `HAVING`에서 같은 단계의 출력 별칭을 참조할 수 없어 집계식을 직접 사용합니다.

<!-- lecture-page -->

## CASE로 각 행에 값 부여하기

조건부 집계의 첫 입력인 `staff`에는 다섯 명이 있습니다. Finance의 Charlie는 재직 중이고 David는 비재직 상태입니다.

```sql
SELECT name, active,
       CASE WHEN active = 1 THEN 1 ELSE 0 END AS flag
FROM staff
WHERE department = 'Finance';
```

| name | active | flag |
| --- | ---: | ---: |
| Charlie | 1 | 1 |
| David | 0 | 0 |

`CASE`는 행마다 `WHEN` 조건을 검사합니다. 참이면 `THEN` 뒤의 값을, 거짓이면 여기서는 `ELSE` 뒤의 0을 반환합니다. `END`로 식을 닫습니다.

두 행을 모두 유지하면 전체 인원은 2명입니다. 마지막 열의 1과 0을 더하면 재직자 수 1명도 같은 표에서 구할 수 있습니다.

<!-- lecture-page -->

## 문제 11 · 전체 직원 수와 재직자 수

`staff`에서 부서별 전체 인원과 재직자 수를 한 쿼리로 구하세요.

| name | department | salary | active |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 90000 | 1 |
| Charlie | Finance | 110000 | 1 |
| David | Finance | 80000 | 0 |
| Emma | Sales | 70000 | 1 |

```sql
SELECT department, COUNT(*) AS total_count,
       SUM(CASE WHEN active = 1 THEN 1 ELSE 0 END) AS active_count
FROM staff
GROUP BY department
ORDER BY department;
```

Engineering은 두 명 모두 재직 중이고 Finance는 두 명 중 한 명만 재직 중입니다. Sales의 유일한 직원 Emma도 재직 중입니다. 세 부서의 전체 인원은 5명, 재직자는 4명입니다.

<!-- lecture-page -->

## 문제 12 · 연봉 100000달러 이상인 직원 수

`staff`에서 부서별 전체 인원과 연봉이 100000달러 이상인 인원을 나란히 출력하세요.

```sql
SELECT department, COUNT(*) AS total_count,
       SUM(CASE WHEN salary >= 100000 THEN 1 ELSE 0 END)
         AS high_salary_count
FROM staff
GROUP BY department
ORDER BY department;
```

| department | total_count | high_salary_count |
| --- | ---: | ---: |
| Engineering | 2 | 1 |
| Finance | 2 | 1 |
| Sales | 1 | 0 |

Engineering에서는 Alice가 1, Bob이 0을 더합니다. Finance에서는 Charlie만 1을 더하고 Sales에서는 Emma가 0을 더합니다.

이때 `SUM`을 `COUNT`로만 바꾸면 Sales의 마지막 열은 어떻게 될까요?

<!-- lecture-page -->

## COUNT에서 0과 NULL의 차이

`staff` 다섯 명의 연봉을 같은 조건으로 검사하되, 조건을 만족하지 않는 경우에만 반환값을 바꿉니다.

```sql
SELECT COUNT(CASE WHEN salary >= 100000
                  THEN 1 ELSE 0 END) AS non_null_count,
       COUNT(CASE WHEN salary >= 100000
                  THEN 1 END) AS high_salary_count
FROM staff;
```

| 조건이 거짓일 때 | Alice, Bob, Charlie, David, Emma 순 | COUNT 결과 |
| --- | --- | ---: |
| `ELSE 0` | 1, 0, 1, 0, 0 | 5 |
| `ELSE` 생략 | 1, NULL, 1, NULL, NULL | 2 |

0은 값이 있으므로 `COUNT`가 셉니다. `ELSE`를 생략하면 조건이 참인 행만 1을 반환하고 나머지는 `NULL`이 됩니다.

조건을 만족하는 두 명을 세려면 1과 0을 더하거나, 1과 `NULL` 중 값이 있는 행을 셉니다.

<!-- lecture-page -->

## WHERE로 부서가 사라지는 경우

연봉이 100000달러 이상인 직원이 있는 부서와 해당 인원만 필요하다면 먼저 행을 걸러도 됩니다.

```sql
SELECT department, COUNT(*) AS high_salary_count
FROM staff
WHERE salary >= 100000
GROUP BY department
ORDER BY department;
```

| department | high_salary_count |
| --- | ---: |
| Engineering | 1 |
| Finance | 1 |

`staff`에서 Alice와 Charlie만 남습니다. Sales는 조건을 통과한 직원이 없어 그룹 자체가 생기지 않습니다.

문제 12는 Sales도 전체 1명, 기준 충족 0명으로 표시해야 합니다. 그때는 모든 행을 유지하고 연봉 조건을 해당 집계의 `CASE` 안으로 옮깁니다.

<!-- lecture-page -->

## 급여 명부와 재직 상태

문제 13부터 16까지는 `payroll`을 사용합니다. 이 명부에서 Grace는 비재직 상태이고 Frank의 연봉은 105000달러입니다.

| name | department | salary | active |
| --- | --- | ---: | ---: |
| Alice | Engineering | 120000 | 1 |
| Bob | Engineering | 90000 | 1 |
| Grace | Engineering | 150000 | 0 |
| Charlie | Finance | 110000 | 1 |
| David | Finance | 80000 | 0 |
| Emma | Sales | 70000 | 1 |
| Frank | Sales | 105000 | 1 |

모든 사람에게 연봉이 기록돼 있고 재직 상태는 0 또는 1입니다. 이 조건에서 두 상태의 인원수를 합하면 전체 인원이 되고, 두 상태의 연봉을 합하면 총액이 됩니다.

<!-- lecture-page -->

## 문제 13 · 재직자와 비재직자

`payroll`에서 부서별 전체 인원, 재직자 수, 비재직자 수를 구하세요.

```sql
SELECT department, COUNT(*) AS total_count,
       SUM(CASE WHEN active = 1 THEN 1 ELSE 0 END) AS active_count,
       SUM(CASE WHEN active = 0 THEN 1 ELSE 0 END) AS inactive_count
FROM payroll
GROUP BY department
ORDER BY department;
```

| department | total_count | active_count | inactive_count |
| --- | ---: | ---: | ---: |
| Engineering | 3 | 2 | 1 |
| Finance | 2 | 1 | 1 |
| Sales | 2 | 2 | 0 |

Sales의 두 사람은 모두 재직자입니다. 비재직자를 셀 때 `ELSE 0`이 있으면 0 + 0 = 0입니다. 이를 빼면 두 값 모두 `NULL`이므로 `SUM`의 결과도 `NULL`입니다.

전체 일곱 명은 재직자 다섯 명과 비재직자 두 명으로 나뉩니다.

<!-- lecture-page -->

## 문제 14 · 두 조건을 동시에 만족하는 직원

`payroll`에서 전체 인원, 연봉 100000달러 이상인 인원, 그중 재직 중인 인원을 부서별로 구하세요.

```sql
SELECT department, COUNT(*) AS total_count,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count,
       COUNT(CASE WHEN salary >= 100000 AND active = 1
                  THEN 1 END) AS high_salary_active_count
FROM payroll
GROUP BY department
ORDER BY department;
```

| department | total_count | high_salary_count | high_salary_active_count |
| --- | ---: | ---: | ---: |
| Engineering | 3 | 2 | 1 |
| Finance | 2 | 1 | 1 |
| Sales | 2 | 1 | 1 |

Engineering에서 Alice와 Grace가 연봉 조건을 통과합니다. `AND active = 1`까지 만족하는 사람은 Alice뿐입니다. Bob은 재직자지만 연봉이 90000달러입니다.

<!-- lecture-page -->

## 문제 15 · 재직 상태별 연봉 합계

`payroll`에서 부서별 전체 연봉과 재직자·비재직자의 연봉 합계를 구하세요.

```sql
SELECT department, SUM(salary) AS total_salary,
       SUM(CASE WHEN active = 1 THEN salary ELSE 0 END)
         AS active_salary,
       SUM(CASE WHEN active = 0 THEN salary ELSE 0 END)
         AS inactive_salary
FROM payroll
GROUP BY department
ORDER BY department;
```

| department | total_salary | active_salary | inactive_salary |
| --- | ---: | ---: | ---: |
| Engineering | 360000 | 210000 | 150000 |
| Finance | 190000 | 110000 | 80000 |
| Sales | 175000 | 175000 | 0 |

`THEN salary`는 조건을 만족한 사람의 연봉을 더합니다. Engineering에서 재직자 210000달러와 비재직자 150000달러를 더하면 총액 360000달러가 됩니다.

<!-- lecture-page -->

## 조건부 평균의 분모

Engineering 재직자의 평균 연봉을 구할 때 비재직자의 연봉을 0으로 넣어도 될까요?

```sql
SELECT AVG(CASE WHEN active = 1 THEN salary END) AS active_mean,
       AVG(CASE WHEN active = 1 THEN salary ELSE 0 END)
         AS zero_filled_mean
FROM payroll
WHERE department = 'Engineering';
```

| Grace의 처리 | 평균에 들어간 값 | 계산 | 결과 |
| --- | --- | --- | ---: |
| `ELSE` 생략 | 120000, 90000, NULL | 210000 ÷ 2 | 105000 |
| `ELSE 0` | 120000, 90000, 0 | 210000 ÷ 3 | 70000 |

두 식은 분자가 같습니다. `AVG`는 값이 있는 행만 분모에 넣으므로 0을 넣으면 Grace도 한 명으로 셉니다.

대상자가 한 명도 없는 부서의 재직자 평균은 `NULL`입니다. 평균을 계산할 연봉이 한 건도 없기 때문입니다.

<!-- lecture-page -->

## 문제 16 · 같은 부서, 다른 평균

`payroll`에서 재직자가 두 명 이상인 부서만 남기고, 재직자의 인원·평균 연봉·연봉 100000달러 이상인 인원을 구합니다. 다음 쿼리에서 어떤 값이 잘못될까요?

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count
FROM payroll
GROUP BY department
HAVING COUNT(CASE WHEN active = 1 THEN 1 END) >= 2
ORDER BY avg_salary DESC, department;
```

| department | employee_count | avg_salary | high_salary_count |
| --- | ---: | ---: | ---: |
| Engineering | 3 | 120000 | 2 |
| Sales | 2 | 87500 | 1 |

Engineering은 재직자가 두 명이어서 통과합니다. 하지만 `HAVING`은 부서를 남길지만 결정하므로 세 집계에는 Grace도 들어갑니다. 첫 보고서의 120000달러는 세 명의 평균입니다.

<!-- lecture-page -->

## 풀이 16 · 재직자만 남긴 뒤 집계하기

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count
FROM payroll
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC, department;
```

| department | employee_count | avg_salary | high_salary_count |
| --- | ---: | ---: | ---: |
| Engineering | 2 | 105000 | 1 |
| Sales | 2 | 87500 | 1 |

`WHERE`에서 Grace와 David가 먼저 빠집니다. Engineering에는 Alice와 Bob만 남아 평균이 (120000 + 90000) ÷ 2 = 105000달러가 됩니다. 연봉 기준을 넘긴 사람은 Alice 한 명입니다.

Finance에는 한 명만 남아 `HAVING`에서 빠집니다. Sales의 두 사람은 모두 재직 중이어서 앞 쿼리와 값이 같습니다.

<!-- lecture-page -->

## 종합 문제 1 · 새 직원 명부

`roster`에서 재직자가 두 명 이상인 부서의 재직자 수, 평균 연봉, 연봉 100000달러 이상인 재직자 수를 구하세요. 평균이 높은 순으로, 동점이면 부서명순으로 정렬합니다.

| employee_id | name | department | salary | active |
| ---: | --- | --- | ---: | ---: |
| 1 | Alice | Engineering | 120000 | 1 |
| 2 | Bob | Engineering | 90000 | 1 |
| 3 | Chris | Engineering | 150000 | 0 |
| 4 | David | Finance | 115000 | 1 |
| 5 | Emma | Finance | 95000 | 1 |
| 6 | Frank | Finance | 80000 | 0 |
| 7 | Grace | Sales | 105000 | 1 |
| 8 | Henry | Sales | 75000 | 1 |
| 9 | Irene | Sales | 65000 | 1 |

<!-- lecture-page -->

## 종합 풀이 1 · 동점인 두 부서의 평균

```sql
SELECT department, COUNT(*) AS employee_count,
       AVG(salary) AS avg_salary,
       COUNT(CASE WHEN salary >= 100000 THEN 1 END)
         AS high_salary_count
FROM roster
WHERE active = 1
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY avg_salary DESC, department;
```

| department | employee_count | avg_salary | high_salary_count |
| --- | ---: | ---: | ---: |
| Engineering | 2 | 105000 | 1 |
| Finance | 2 | 105000 | 1 |
| Sales | 3 | 81666.67 | 1 |

Chris와 Frank를 제외합니다. Engineering은 120000 + 90000, Finance는 115000 + 95000으로 두 부서 모두 210000달러를 두 명이 나눕니다.

Sales는 245000 ÷ 3으로 약 81666.67달러입니다. 표에서는 평균을 소수 둘째 자리까지 표시했습니다.

<!-- lecture-page -->

## 종합 문제 2 · 상품별 주문과 매출

`orders`에서 완료된 주문만 집계하세요. 분류와 상품별로 두 건 이상인 조합의 주문 수, 고객 수, 매출을 구하고 매출 내림차순으로 정렬합니다. 한 행은 주문 한 건입니다.

| order_id | customer | category | product | amount | completed |
| ---: | --- | --- | --- | ---: | ---: |
| 1 | A | Electronics | Laptop | 1500 | 1 |
| 2 | A | Electronics | Mouse | 50 | 1 |
| 3 | B | Electronics | Laptop | 1400 | 1 |
| 4 | B | Electronics | Mouse | 60 | 0 |
| 5 | C | Furniture | Desk | 700 | 1 |
| 6 | C | Furniture | Chair | 300 | 1 |
| 7 | D | Furniture | Desk | 650 | 1 |
| 8 | D | Furniture | Chair | 250 | 0 |
| 9 | E | Electronics | Laptop | 1600 | 1 |
| 10 | A | Electronics | Laptop | 1450 | 1 |

<!-- lecture-page -->

## 종합 풀이 2 · 주문 네 건과 고객 세 명

```sql
SELECT category, product, COUNT(*) AS order_count,
       COUNT(DISTINCT customer) AS customer_count,
       SUM(amount) AS total_revenue
FROM orders
WHERE completed = 1
GROUP BY category, product
HAVING COUNT(*) >= 2
ORDER BY total_revenue DESC, category, product;
```

| category | product | order_count | customer_count | total_revenue |
| --- | --- | ---: | ---: | ---: |
| Electronics | Laptop | 4 | 3 | 5950 |
| Furniture | Desk | 2 | 2 | 1350 |

미완료 주문 4, 8번을 빼면 Mouse와 Chair는 한 건씩이라 탈락합니다. Laptop 주문 1, 3, 9, 10번의 고객은 A, B, E, A입니다. A의 주문은 두 건 모두 매출에 넣고 고객 수에서는 한 번만 셉니다.

Laptop 매출은 1500 + 1400 + 1600 + 1450 = 5950, Desk는 700 + 650 = 1350입니다.

<!-- lecture-page -->

## 종합 문제 3 · 팀별 프로젝트와 예산

`projects`에서 프로젝트가 세 건 이상인 팀의 전체·진행·완료 건수를 구하세요. 취소 건도 전체에 포함합니다. 우선순위가 높은 프로젝트의 예산을 팀별로 합산해 큰 순서로 정렬하세요.

| project_id | team | status | budget | priority |
| ---: | --- | --- | ---: | --- |
| 1 | AI | completed | 500000 | high |
| 2 | AI | active | 800000 | high |
| 3 | AI | active | 300000 | medium |
| 4 | AI | cancelled | 200000 | low |
| 5 | Cloud | active | 600000 | high |
| 6 | Cloud | completed | 400000 | medium |
| 7 | Cloud | completed | 350000 | high |
| 8 | Data | active | 250000 | medium |
| 9 | Data | cancelled | 150000 | low |
| 10 | Data | active | 450000 | high |

<!-- lecture-page -->

## 종합 풀이 3 · 건수와 예산을 한 번에 집계하기

```sql
SELECT team, COUNT(*) AS total_projects,
       COUNT(CASE WHEN status = 'active' THEN 1 END)
         AS active_projects,
       COUNT(CASE WHEN status = 'completed' THEN 1 END)
         AS completed_projects,
       SUM(CASE WHEN priority = 'high' THEN budget ELSE 0 END)
         AS high_priority_budget
FROM projects
GROUP BY team
HAVING COUNT(*) >= 3
ORDER BY high_priority_budget DESC, team;
```

`status`는 두 건수에만, `priority`는 예산에만 적용합니다. 팀의 전체 프로젝트 수를 구하려면 취소된 행도 필요합니다.

`WHERE status = 'active'`를 먼저 적용하면 AI 2건, Cloud 1건, Data 2건만 남습니다. 이 상태로는 어느 팀도 세 건 기준을 통과하지 못합니다.

<!-- lecture-page -->

## 프로젝트 보고서 검산

| team | total_projects | active_projects | completed_projects | high_priority_budget |
| --- | ---: | ---: | ---: | ---: |
| AI | 4 | 2 | 1 | 1300000 |
| Cloud | 3 | 1 | 2 | 950000 |
| Data | 3 | 2 | 0 | 450000 |

| 팀 | 우선순위가 높은 프로젝트 번호 | 예산 합계 |
| --- | --- | ---: |
| AI | 1, 2 | 500000 + 800000 = 1300000 |
| Cloud | 5, 7 | 600000 + 350000 = 950000 |
| Data | 10 | 450000 |

Data는 세 건 중 두 건이 진행 중이고 한 건은 취소됐습니다. 완료 건수가 0이라도 팀 전체는 세 건이므로 보고서에 남습니다.

전체 열의 합은 10건입니다. 진행 5건과 완료 3건을 빼면 취소된 4번과 9번이 남습니다.

<!-- lecture-page -->

## 집계 쿼리 검토 기준

| 질문 | 적용할 절 또는 식 | 검산할 사례 |
| --- | --- | --- |
| 모든 지표에서 뺄 행인가? | `WHERE` | 미완료 주문 4, 8번 |
| 한 행이 어떤 집단인가? | `GROUP BY` | 부서와 상품의 조합 |
| 같은 사람을 몇 번 세는가? | `COUNT(DISTINCT …)` | Laptop을 두 번 산 A |
| 한 지표에만 적용할 조건인가? | `CASE WHEN` | 우선순위가 높은 사업 예산 |
| 어떤 그룹을 보고할 것인가? | `HAVING` | 전체 세 건 이상인 팀 |

[실습 문제](/courses/practical-sql/week-02-practice/)에서 그룹 하나를 골라 건수와 합계, 평균의 분모를 손으로 확인한 뒤 쿼리 결과와 비교해 보세요.

### SQL 문법 참고자료

- SQLite · [그룹화와 필터링](https://www.sqlite.org/lang_select.html) · [집계 함수](https://www.sqlite.org/lang_aggfunc.html) · [CASE 식](https://www.sqlite.org/lang_expr.html)
- PostgreSQL · [SELECT의 출력 열 이름과 별칭](https://www.postgresql.org/docs/current/sql-select.html)
