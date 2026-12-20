---
layout: "course-note"
title: "Week 1 · Tables, grain, and basic queries"
title_ko: "1주차 · 테이블, 행의 단위와 기본 조회"
description: "Identify equipment for inspection, check which orders qualify, and build a salary ranking one condition at a time."
description_ko: "점검할 설비와 조건에 맞는 주문을 찾고, 직원의 급여 순위를 구하며 각 조건이 결과에 미치는 영향을 확인합니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-01/"
updated: "2026-12-20"
material_label: "Week 1 lecture"
material_label_ko: "1주차 강의"
pdf_en: "/assets/courses/practical-sql/week-01-en.pdf"
pdf_ko: "/assets/courses/practical-sql/week-01-ko.pdf"
practice_note: "/courses/practical-sql/week-01-practice/"
lab_bundle: "/assets/courses/practical-sql/week-01-code.zip"
---

## Equipment to inspect at Plant B

At shift change, the operator needs the ID, temperature and pressure of every unit at Plant B with a temperature reading of at least 500. Which unit would slip onto the list if we checked temperature alone?

| equipment_id | plant | temperature | pressure | status |
| --- | --- | ---: | ---: | --- |
| R101 | Plant_A | 450 | 20 | normal |
| R102 | Plant_A | 520 | 25 | warning |
| R103 | Plant_B | 480 | 22 | normal |
| R104 | Plant_B | 550 | 30 | critical |

Both R102 and R104 exceed 500. The `plant` column tells us which one belongs on the list.

<!-- lecture-page -->

## One row per unit

Each row of `equipment_status` gives the current state of one unit. The equipment ID, `equipment_id`, uniquely identifies the row and serves as the primary key.

```sql
SELECT equipment_id, temperature, pressure
FROM equipment_status
WHERE plant = 'Plant_B'
  AND temperature >= 500;
```

| Step | Units remaining | Reason |
| --- | --- | --- |
| Input | R101, R102, R103, R104 | All four units |
| Check plant | R103, R104 | R102 reads 520 but belongs to Plant A |
| Check temperature | R104 | R103 reads only 480 |

The operator receives one row, `R104, 550, 30`. The query uses the plant name to check eligibility and can omit it from the output.

<!-- lecture-page -->

## An order and a customer

Each row of `orders` represents one order. The term *grain* describes what a single row represents.

| order_id | customer_id | product | amount | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | Laptop | 1200 | completed |
| 2 | 102 | Mouse | 30 | completed |
| 3 | 101 | Monitor | 400 | pending |
| 4 | 103 | Keyboard | 80 | cancelled |
| 5 | 104 | Laptop | 1500 | completed |

Each order has a different `order_id`. Customer 101 placed two orders, so `customer_id` alone cannot distinguish them.

A schema specifies column names, data types and constraints such as keys. Here `amount` is an integer and `status` is text.

<!-- lecture-page -->

## Choosing columns with SELECT and FROM

The asterisk in `SELECT * FROM orders;` requests every column. To see just the customer ID and order amount, list the two column names separated by a comma.

```sql
SELECT customer_id, amount
FROM orders;
```

| customer_id | amount |
| ---: | ---: |
| 101 | 1200 |
| 102 | 30 |
| 101 | 400 |
| 103 | 80 |
| 104 | 1500 |

The output still contains five orders. Selecting two columns leaves both amounts for customer 101 on separate rows.

<!-- lecture-page -->

## Filtering orders with WHERE

Find the product and amount for each order over 100 dollars.

```sql
SELECT product, amount
FROM orders
WHERE amount > 100;
```

| How to read the query | Intermediate result |
| --- | --- |
| `FROM orders` | Start with five orders |
| `WHERE amount > 100` | Orders 1, 3 and 5 qualify |
| `SELECT product, amount` | Laptop 1200, Monitor 400, Laptop 1500 |

In relational algebra, *selection* picks rows and *projection* picks columns.

SQL is declarative. The query describes the result we want. These steps explain its meaning, while the database decides how to access the data.

<!-- lecture-page -->

## Order amount and completion status

Retrieve completed orders worth at least 100 dollars. Use `AND` because an order must pass both tests.

```sql
SELECT order_id, product, amount
FROM orders
WHERE amount >= 100
  AND status = 'completed';
```

| order_id | product | amount |
| ---: | --- | ---: |
| 1 | Laptop | 1200 |
| 5 | Laptop | 1500 |

Order 3 is worth 400 dollars but is still pending. Order 2 is complete but worth only 30 dollars.

Enclose text values in single quotes. Use `status = 'completed'` for equality and `status <> 'completed'` for inequality. SQLite also accepts `!=`.

<!-- lecture-page -->

## Lists of values and inclusive ranges

Use `OR` to accept an order if it is pending or cancelled. When comparing the same column with several values, `IN` lists the alternatives.

```sql
SELECT order_id, status
FROM orders
WHERE status IN ('pending', 'cancelled');
```

The condition `status = 'pending' OR status = 'cancelled'` gives the same result. Order 3 is pending and order 4 is cancelled.

### Including both endpoints

```sql
SELECT order_id, amount
FROM orders
WHERE amount BETWEEN 100 AND 1000;
```

Only order 3, worth 400 dollars, qualifies. `BETWEEN` means `amount >= 100 AND amount <= 1000` here, so an order for exactly 100 or 1000 dollars would also qualify.

<!-- lecture-page -->

## The employees table and problem 1

Each row in `employees` represents one employee. The key is `employee_id`. A value of 1 in `active` means the employee is active, and 0 means inactive.

| employee_id | name | department | salary | active |
| ---: | --- | --- | ---: | ---: |
| 1 | Alice | Engineering | 120000 | 1 |
| 2 | Bob | Sales | 80000 | 1 |
| 3 | Charlie | Engineering | 95000 | 0 |
| 4 | David | Engineering | 135000 | 1 |
| 5 | Emma | Finance | 100000 | 1 |

### Problem 1 · Active Engineering employees

Return only the names and salaries of active employees in Engineering. Start by identifying everyone who passes `active = 1`. Who else must you remove?

<!-- lecture-page -->

## Solution 1 · Intersection of two conditions

```sql
SELECT name, salary
FROM employees
WHERE department = 'Engineering'
  AND active = 1;
```

| Condition | Employees remaining |
| --- | --- |
| Active | Alice, Bob, David, Emma |
| In Engineering | Alice, Charlie, David |
| Both conditions | Alice, David |

| name | salary |
| --- | ---: |
| Alice | 120000 |
| David | 135000 |

Checking only activity admits Bob from Sales and Emma from Finance. Checking only the department admits Charlie, who is inactive.

<!-- lecture-page -->

## Problem 2 · Two departments and a salary floor

Find the name, department and salary of each employee in Engineering or Finance earning at least 100000. Decide first whether Emma qualifies at exactly 100000.

```sql
SELECT name, department, salary
FROM employees
WHERE department IN ('Engineering', 'Finance')
  AND salary >= 100000;
```

| name | department | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| David | Engineering | 135000 |
| Emma | Finance | 100000 |

Of the four people who pass `IN`, only Charlie earns less than 100000. Using `>` would also remove Emma. The phrase “at least” includes the boundary, so use `>=`.

The `=` comparison on these text columns is case-sensitive. Match each department name as stored.

<!-- lecture-page -->

## Problem 3 · Scope of the active status test

Include everyone in Engineering and only active employees in Finance. Return name, department and activity status.

```sql
SELECT name, department, active
FROM employees
WHERE department = 'Engineering'
   OR (department = 'Finance' AND active = 1);
```

| name | department | active |
| --- | --- | ---: |
| Alice | Engineering | 1 |
| Charlie | Engineering | 0 |
| David | Engineering | 1 |
| Emma | Finance | 1 |

`AND` binds more tightly than `OR`. Parentheses around the Finance and activity tests make the scope explicit.

Combining both departments with `IN` and then requiring `AND active = 1` would remove Charlie. Under the original rule, membership in Engineering is sufficient.

<!-- lecture-page -->

## Problem 4 · Excluded departments and pay

Exclude Sales and Finance. Return the name, department and salary of every remaining employee earning at least 90000.

```sql
SELECT name, department, salary
FROM employees
WHERE department NOT IN ('Sales', 'Finance')
  AND salary >= 90000;
```

| name | department | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Charlie | Engineering | 95000 |
| David | Engineering | 135000 |

`NOT IN` keeps departments outside the list. After excluding Bob and Emma, even Charlie, the lowest earner of the three, qualifies at 95000.

Testing `department = 'Engineering'` gives the same result on these data. If a new department opens, only the `NOT IN` query will include its employees who meet the salary floor.

<!-- lecture-page -->

## Salary order and ties

List the four active employees from highest to lowest salary. `DESC` means descending and `ASC` means ascending. The default direction is ascending.

```sql
SELECT name, salary
FROM employees
WHERE active = 1
ORDER BY salary DESC, employee_id ASC;
```

| name | salary |
| --- | ---: |
| David | 135000 |
| Alice | 120000 |
| Emma | 100000 |
| Bob | 80000 |

The second key, employee ID, matters only when salaries tie. Each ID is unique, so these keys determine a single ordering for a fixed set of rows.

Without `ORDER BY`, row order is unspecified. Before taking the first few rows, check whether a tie could straddle the cutoff.

<!-- lecture-page -->

## Problem 5 · Two highest salaries in Engineering

Find the names and salaries of the two highest-paid employees in Engineering, regardless of activity status.

```sql
SELECT name, salary
FROM employees
WHERE department = 'Engineering'
ORDER BY salary DESC, employee_id ASC
LIMIT 2;
```

| Position | Name | Salary | Action |
| --- | --- | ---: | --- |
| 1 | David | 135000 | Return |
| 2 | Alice | 120000 | Return |
| 3 | Charlie | 95000 | Exclude |

Introduce the department test with `WHERE` after `FROM employees`. Write `LIMIT 2` without an equals sign. The number sets the maximum number of rows to return.

<!-- lecture-page -->

## Problem 6 · Salary order within departments

The `staff` table adds Frank from Sales to the original five employees. Return the name, department and salary of each person. Sort departments alphabetically and salaries from high to low within each department.

```sql
SELECT name, department, salary
FROM staff
ORDER BY department ASC, salary DESC;
```

| name | department | salary |
| --- | --- | ---: |
| David | Engineering | 135000 |
| Alice | Engineering | 120000 |
| Charlie | Engineering | 95000 |
| Emma | Finance | 100000 |
| Frank | Sales | 95000 |
| Bob | Sales | 80000 |

When departments differ, the first key already determines the order. Charlie at 95000 therefore precedes Emma at 100000.

<!-- lecture-page -->

## Problem 7 · A list of distinct departments

Return each department name in `staff` once, in alphabetical order.

```sql
SELECT DISTINCT department
FROM staff
ORDER BY department;
```

| Step | Output | Rows |
| --- | --- | ---: |
| `SELECT department` | Engineering × 3, Finance × 1, Sales × 2 | 6 |
| Apply `DISTINCT` | One row per department | 3 |
| `ORDER BY department` | Engineering, Finance, Sales | 3 |

`DISTINCT` keeps one copy of each result row, comparing the values of all selected columns. The six original staff records remain intact.

What would one output row represent if we selected salary as well?

<!-- lecture-page -->

## Which columns DISTINCT compares

The `dept_pay` table has three Engineering salaries of 120000, 120000 and 95000. How many rows remain when we select department and salary together?

```sql
SELECT DISTINCT department, salary
FROM dept_pay
ORDER BY salary DESC;
```

| department | salary |
| --- | ---: |
| Engineering | 120000 |
| Engineering | 95000 |

The two records at 120000 collapse into one. The record at 95000 remains separate. Selecting only the department yields one row, while selecting both columns yields two.

What if the query also selected a unique employee ID for each person? Even the two people with the same salary would differ by ID, so all three rows would remain.

<!-- lecture-page -->

## Problem 8 · Employees with a recorded salary

The `pay` table lists Alice at 120000, Bob at `NULL` and Charlie at 95000. Retrieve the name and salary of each employee with a recorded salary.

```sql
SELECT name, salary
FROM pay
WHERE salary IS NOT NULL;
```

| name | salary |
| --- | ---: |
| Alice | 120000 |
| Charlie | 95000 |

`NULL` marks a missing or unknown value. A salary of zero is a known amount and would pass this test.

Even for Bob, `salary = NULL` evaluates to unknown. `WHERE` keeps only rows for which the test is true. Use `salary IS NULL` to find employees whose pay is missing.

<!-- lecture-page -->

## Combined problem · Three highest salaries

In `employees`, consider employees in Engineering or Finance whose salary is recorded and at least 100000. Return the names, departments and salaries of the three highest earners. Break ties by smaller employee ID.

| employee_id | name | department | salary | active |
| ---: | --- | --- | ---: | ---: |
| 1 | Alice | Engineering | 120000 | 1 |
| 2 | Bob | Sales | 80000 | 1 |
| 3 | Charlie | Engineering | 95000 | 0 |
| 4 | David | Engineering | 135000 | 1 |
| 5 | Emma | Finance | 100000 | 1 |

List the qualifying IDs and put them in salary order before writing the query. Which condition decides whether Charlie and Emma each qualify?

<!-- lecture-page -->

## Combined solution · Checking the shortlist

```sql
SELECT name, department, salary
FROM employees
WHERE salary IS NOT NULL
  AND salary >= 100000
  AND department IN ('Engineering', 'Finance')
ORDER BY salary DESC, employee_id ASC
LIMIT 3;
```

| name | department | salary |
| --- | --- | ---: |
| David | Engineering | 135000 |
| Alice | Engineering | 120000 |
| Emma | Finance | 100000 |

IDs 1, 3, 4 and 5 pass the department test. Charlie (3) earns only 95000, while Emma (5) meets the cutoff exactly. Salary order gives 4, 1, 5.

The comparison `salary >= 100000` already filters out missing salaries. `IS NOT NULL` makes the requirement explicit. Without `FROM employees` the query has no source for the salary and department columns.

<!-- lecture-page -->

## Problem 9 · First and last letters

The `names` table contains Alice, Andrew, Bob, David and Anna. Write separate queries for names starting with A and names ending in d.

```sql
SELECT name
FROM names
WHERE name LIKE 'A%';
```

`%` matches zero or more characters. Alice, Andrew and Anna qualify. The condition `name = 'A%'` looks for a name containing the literal percent sign immediately after A and returns no rows here.

```sql
SELECT name
FROM names
WHERE name LIKE '%d';
```

Fixing the final letter gives David alone. SQLite’s default `LIKE` ignores case for ASCII letters.

`_` matches exactly one character. The pattern `'A_3'` matches AB3, AX3 and A13. A3 has no middle character.

<!-- lecture-page -->

## Problem 10 · Mean salary in Engineering

Calculate the average salary in Engineering using `employees`. Include Charlie because there is no activity condition.

```sql
SELECT AVG(salary)
FROM employees
WHERE department = 'Engineering';
```

| Employee | Salary | Running sum |
| --- | ---: | ---: |
| Alice | 120000 | 120000 |
| Charlie | 95000 | 215000 |
| David | 135000 | 350000 |

The three salaries add up to 350000. Dividing by 3 gives approximately 116666.67. The running sum shows how to check the arithmetic by hand.

The aggregate function `AVG` summarizes the three salaries in one value. The result row represents the entire department.

<!-- lecture-page -->

## Problem 11 · Headcount and total pay

Count the employees who belong to Engineering in `employees`.

```sql
SELECT COUNT(*)
FROM employees
WHERE department = 'Engineering';
```

IDs 1, 3 and 4 pass the filter. `COUNT(*)` counts every remaining row and returns 3.

### An independent check on the mean

```sql
SELECT SUM(salary), MIN(salary), MAX(salary)
FROM employees
WHERE department = 'Engineering';
```

The total is 350000. The mean of about 116666.67 lies between the minimum of 95000 and the maximum of 135000. We can divide by headcount here because all three employees have a recorded salary.

<!-- lecture-page -->

## Missing salaries and the denominator

The `wages` table contains one row per person with salaries 100000, 120000 and `NULL`. Can we use all three people in the calculation of the mean?

```sql
SELECT COUNT(*), COUNT(salary), AVG(salary)
FROM wages;
```

| Expression | What it counts or computes | Result |
| --- | --- | ---: |
| `COUNT(*)` | All rows | 3 |
| `COUNT(salary)` | Rows with a known salary | 2 |
| `AVG(salary)` | (100000 + 120000) ÷ 2 | 110000 |

Replacing the missing salary with zero would divide 220000 by 3, lowering the mean to about 73333.33. A missing salary and a recorded zero have different effects on the average.

If all salaries are `NULL`, `COUNT(salary)` returns 0 and `AVG(salary)` returns `NULL`.

<!-- lecture-page -->

## OFFSET and page boundaries

Skip the first two employees in salary order and retrieve the next three.

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC, employee_id ASC
LIMIT 3 OFFSET 2;
```

| Position | Employee | Salary | Action |
| --- | --- | ---: | --- |
| 1 | David | 135000 | Skip |
| 2 | Alice | 120000 | Skip |
| 3 | Emma | 100000 | Return |
| 4 | Charlie | 95000 | Return |
| 5 | Bob | 80000 | Return |

`OFFSET` specifies how many rows to skip. With ten employees per screen, the first screen starts at `OFFSET 0` and the second at `OFFSET 10`.

<!-- lecture-page -->

## Final problem · Skip one and take two

Across all employees, skip the single highest earner and return the names and salaries of the next two. For equal pay, put the smaller employee ID first.

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC, employee_id ASC
LIMIT 2 OFFSET 1;
```

| name | salary |
| --- | ---: |
| Alice | 120000 |
| Emma | 100000 |

After `ORDER BY` establishes the order, `OFFSET 1` skips David. Then `LIMIT 2` returns Alice and Emma.

Even if several employees tie for the highest pay, this query skips only one row. It would not remove everyone who earns the highest salary.

<!-- lecture-page -->

## Sorting and grouping

A salary ranking needs one row per employee. For department averages, collect the salaries from the same department and produce one summary row per department.

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
ORDER BY department;
```

| department | Mean salary (rounded) | Employees included |
| --- | ---: | --- |
| Engineering | 116666.67 | Alice, Charlie, David |
| Finance | 100000.00 | Emma |
| Sales | 80000.00 | Bob |

`GROUP BY` forms three groups from five employees. `AVG` calculates each group’s mean, and `ORDER BY` sorts the three results by department. The names are shown here to check the calculation.

<!-- lecture-page -->

## Result checks and references

| Question | Row or value to check |
| --- | --- |
| Does the lower bound include equality? | Emma at 100000 |
| Which department requires active status? | Charlie in Engineering |
| Which columns define a duplicate? | Two different salaries in the same department |
| What is the denominator of the mean? | One missing salary in the three rows of `wages` |
| Who comes first in a tie? | Unique employee ID after salary |

For each [exercise](/courses/practical-sql/week-01-practice/), write down what one row means and how many rows you expect before running the query.

### Course and SQL references

- Harvard CS50 SQL, [Week 0 · Querying](https://cs50.harvard.edu/sql/weeks/0/)
- SQLite documentation · [SELECT and ordering](https://www.sqlite.org/lang_select.html) · [Expressions and patterns](https://www.sqlite.org/lang_expr.html) · [Aggregate functions](https://www.sqlite.org/lang_aggfunc.html)

<!-- ko -->

## B공장에서 점검할 설비

교대 직전, B공장에서 온도 표시값이 500 이상인 설비를 찾아 담당자에게 설비 번호와 온도, 압력을 전달해야 합니다. 온도만 보고 목록을 만들면 어떤 설비가 잘못 들어갈까요?

| equipment_id | plant | temperature | pressure | status |
| --- | --- | ---: | ---: | --- |
| R101 | Plant_A | 450 | 20 | normal |
| R102 | Plant_A | 520 | 25 | warning |
| R103 | Plant_B | 480 | 22 | normal |
| R104 | Plant_B | 550 | 30 | critical |

R102와 R104가 모두 500을 넘습니다. 두 설비 중 어느 쪽을 목록에 넣을지는 `plant` 열에서 확인할 수 있습니다.

<!-- lecture-page -->

## 한 행의 의미와 조회 조건

`equipment_status`에는 설비 한 대당 현재 상태가 한 행씩 들어 있습니다. 이 표에서는 설비 번호 `equipment_id`가 각 행을 구별하는 기본 키입니다.

```sql
SELECT equipment_id, temperature, pressure
FROM equipment_status
WHERE plant = 'Plant_B'
  AND temperature >= 500;
```

| 단계 | 남은 설비 | 판단 근거 |
| --- | --- | --- |
| 입력 | R101, R102, R103, R104 | 전체 4대 |
| 공장 확인 | R103, R104 | R102는 온도가 520이지만 A공장 소속 |
| 온도 확인 | R104 | R103은 480으로 기준 미달 |

담당자에게 전달할 한 행은 `R104, 550, 30`입니다. 공장 이름은 조건을 검사하는 데만 사용하므로 출력에서 빼도 됩니다.

<!-- lecture-page -->

## 주문 한 건과 고객 한 명

`orders` 한 행은 주문 한 건입니다. 어떤 대상을 한 행에 기록하는지를 행의 단위(grain)라고 합니다.

| order_id | customer_id | product | amount | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | Laptop | 1200 | completed |
| 2 | 102 | Mouse | 30 | completed |
| 3 | 101 | Monitor | 400 | pending |
| 4 | 103 | Keyboard | 80 | cancelled |
| 5 | 104 | Laptop | 1500 | completed |

주문 번호 `order_id`는 행마다 다릅니다. 고객 101은 두 번 주문했으므로 `customer_id`만으로는 두 주문을 구별할 수 없습니다.

열 이름과 자료형, 키 같은 제약을 정한 것이 스키마입니다. 이 표에서 `amount`는 정수이고 `status`는 문자열입니다.

<!-- lecture-page -->

## SELECT와 FROM으로 열 선택하기

`SELECT * FROM orders;`에서 별표는 모든 열을 뜻합니다. 고객 번호와 주문 금액만 필요하면 열 이름을 쉼표로 구분합니다.

```sql
SELECT customer_id, amount
FROM orders;
```

| customer_id | amount |
| ---: | ---: |
| 101 | 1200 |
| 102 | 30 |
| 101 | 400 |
| 103 | 80 |
| 104 | 1500 |

열을 두 개만 남겨도 주문은 여전히 다섯 건입니다. 고객 101의 두 금액을 더하거나 한 행으로 합치지 않았습니다.

<!-- lecture-page -->

## WHERE로 주문 고르기

100달러를 초과한 주문의 상품명과 금액을 조회합니다.

```sql
SELECT product, amount
FROM orders
WHERE amount > 100;
```

| 쿼리를 읽는 순서 | 중간 결과 |
| --- | --- |
| `FROM orders` | 다섯 주문에서 출발 |
| `WHERE amount > 100` | 주문 1, 3, 5가 조건을 만족 |
| `SELECT product, amount` | Laptop 1200, Monitor 400, Laptop 1500 |

행을 고르는 연산을 선택(selection), 출력할 열을 고르는 연산을 투영(projection)이라고 합니다.

SQL은 원하는 결과의 조건을 명시하는 선언형 언어입니다. 위 순서는 결과를 이해하는 방법이고, 실제로 데이터를 읽는 순서는 데이터베이스가 정합니다.

<!-- lecture-page -->

## 주문 금액과 완료 상태

100달러 이상인 주문 중 주문 상태가 `completed`인 건만 찾습니다. 두 조건을 모두 만족해야 하므로 `AND`로 연결합니다.

```sql
SELECT order_id, product, amount
FROM orders
WHERE amount >= 100
  AND status = 'completed';
```

| order_id | product | amount |
| ---: | --- | ---: |
| 1 | Laptop | 1200 |
| 5 | Laptop | 1500 |

3번 주문은 400달러지만 아직 `pending`입니다. 2번은 완료됐어도 금액이 30달러라서 빠집니다.

문자열 값은 작은따옴표로 감쌉니다. `status = 'completed'`는 일치 여부를, `status <> 'completed'`는 불일치 여부를 검사합니다. SQLite에서는 `!=`도 쓸 수 있습니다.

<!-- lecture-page -->

## 상태 목록과 금액 범위

대기 중이거나 취소된 주문을 찾을 때는 두 조건을 `OR`로 연결합니다. 같은 열을 여러 값과 비교한다면 `IN`에 후보를 나열할 수 있습니다.

```sql
SELECT order_id, status
FROM orders
WHERE status IN ('pending', 'cancelled');
```

`status = 'pending' OR status = 'cancelled'`와 결과가 같습니다. 3번은 대기 중이고 4번은 취소됐습니다.

### 양 끝을 포함하는 범위

```sql
SELECT order_id, amount
FROM orders
WHERE amount BETWEEN 100 AND 1000;
```

3번 주문의 400달러만 남습니다. `BETWEEN`은 `amount >= 100 AND amount <= 1000`과 같으므로 100달러와 1000달러도 범위에 들어갑니다.

<!-- lecture-page -->

## 직원 표와 문제 1

`employees`에는 직원 한 명당 한 행이 있습니다. `employee_id`는 사번이고 `active`가 1이면 재직 중, 0이면 비재직 상태입니다.

| employee_id | name | department | salary | active |
| ---: | --- | --- | ---: | ---: |
| 1 | Alice | Engineering | 120000 | 1 |
| 2 | Bob | Sales | 80000 | 1 |
| 3 | Charlie | Engineering | 95000 | 0 |
| 4 | David | Engineering | 135000 | 1 |
| 5 | Emma | Finance | 100000 | 1 |

### 문제 1 · Engineering 재직자

Engineering 부서에서 재직 중인 직원의 이름과 급여만 조회하세요. 먼저 `active = 1` 하나만 적용했을 때 남는 사람을 찾아보세요. 그중 누구를 더 제외해야 할까요?

<!-- lecture-page -->

## 풀이 1 · 두 조건의 교집합

```sql
SELECT name, salary
FROM employees
WHERE department = 'Engineering'
  AND active = 1;
```

| 조건 | 남는 직원 |
| --- | --- |
| 재직 중 | Alice, Bob, David, Emma |
| Engineering 소속 | Alice, Charlie, David |
| 두 조건을 모두 만족 | Alice, David |

| name | salary |
| --- | ---: |
| Alice | 120000 |
| David | 135000 |

재직 여부만 검사하면 Sales의 Bob과 Finance의 Emma가 섞입니다. 반대로 부서만 검사하면 비재직자인 Charlie가 포함됩니다.

<!-- lecture-page -->

## 문제 2 · 두 부서와 급여 하한

Engineering 또는 Finance 소속으로 급여가 100000 이상인 직원의 이름, 부서, 급여를 조회하세요. 급여가 정확히 100000인 Emma를 포함할지 먼저 정합니다.

```sql
SELECT name, department, salary
FROM employees
WHERE department IN ('Engineering', 'Finance')
  AND salary >= 100000;
```

| name | department | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| David | Engineering | 135000 |
| Emma | Finance | 100000 |

`IN`을 통과한 네 명 중 Charlie의 급여만 100000보다 낮습니다. `>`를 사용하면 Emma도 빠집니다. ‘이상’에는 경계값이 포함되므로 `>=`를 사용합니다.

실습 표의 `=` 비교는 영문 대소문자를 구분합니다. 부서명은 저장된 표기 그대로 입력합니다.

<!-- lecture-page -->

## 문제 3 · 재직 조건의 적용 범위

Engineering 직원은 전원, Finance 직원은 재직자만 조회하세요. 이름, 부서와 재직 여부를 출력합니다.

```sql
SELECT name, department, active
FROM employees
WHERE department = 'Engineering'
   OR (department = 'Finance' AND active = 1);
```

| name | department | active |
| --- | --- | ---: |
| Alice | Engineering | 1 |
| Charlie | Engineering | 0 |
| David | Engineering | 1 |
| Emma | Finance | 1 |

`AND`가 `OR`보다 먼저 묶입니다. 괄호 안에 Finance와 재직 조건을 함께 적으면 어느 부서에 재직 조건을 적용했는지 분명합니다.

두 부서를 `IN`으로 묶은 뒤 `AND active = 1`을 붙이면 Charlie가 빠집니다. 원래 질문에서는 Engineering 소속만으로 충분합니다.

<!-- lecture-page -->

## 문제 4 · 제외할 부서와 최저 급여

Sales와 Finance를 제외하고 급여가 90000 이상인 직원의 이름, 부서, 급여를 조회하세요.

```sql
SELECT name, department, salary
FROM employees
WHERE department NOT IN ('Sales', 'Finance')
  AND salary >= 90000;
```

| name | department | salary |
| --- | --- | ---: |
| Alice | Engineering | 120000 |
| Charlie | Engineering | 95000 |
| David | Engineering | 135000 |

`NOT IN`은 목록에 없는 부서를 남깁니다. Bob과 Emma를 제외한 세 명 중 급여가 가장 낮은 Charlie도 95000을 받습니다.

현재 데이터에서는 `department = 'Engineering'`으로도 같은 결과가 나옵니다. 새 부서가 생기면 급여 기준을 충족한 그 부서 직원은 `NOT IN`을 사용한 쿼리에만 포함됩니다.

<!-- lecture-page -->

## 급여순 정렬과 동점 처리

재직자 네 명을 급여가 높은 순으로 나열합니다. `DESC`는 내림차순, `ASC`는 오름차순입니다. 방향을 생략하면 오름차순을 적용합니다.

```sql
SELECT name, salary
FROM employees
WHERE active = 1
ORDER BY salary DESC, employee_id ASC;
```

| name | salary |
| --- | ---: |
| David | 135000 |
| Alice | 120000 |
| Emma | 100000 |
| Bob | 80000 |

급여가 같을 때만 두 번째 기준인 사번을 비교합니다. 사번은 고유하므로 같은 데이터에서 어느 행이 먼저 올지 결정할 수 있습니다.

`ORDER BY`가 없으면 결과 순서는 보장되지 않습니다. 앞에서 몇 행만 가져올 때는 경계에 동점자가 있는지 확인합니다.

<!-- lecture-page -->

## 문제 5 · Engineering 급여 상위 두 명

Engineering 직원 중 급여가 가장 높은 두 명의 이름과 급여를 구하세요. 재직 여부는 따지지 않습니다.

```sql
SELECT name, salary
FROM employees
WHERE department = 'Engineering'
ORDER BY salary DESC, employee_id ASC
LIMIT 2;
```

| 급여순 | 이름 | 급여 | 처리 |
| --- | --- | ---: | --- |
| 1 | David | 135000 | 반환 |
| 2 | Alice | 120000 | 반환 |
| 3 | Charlie | 95000 | 제외 |

`FROM employees` 뒤에 `WHERE`를 적어 부서 조건을 시작합니다. `LIMIT 2`는 반환할 행 수의 상한을 정하므로 등호를 붙이지 않습니다.

<!-- lecture-page -->

## 문제 6 · 부서 안에서 급여순 정렬

`staff`에는 기존 다섯 명과 Sales의 Frank가 있습니다. 이름, 부서, 급여를 출력하되 부서명은 알파벳순으로, 같은 부서에서는 급여가 높은 순으로 정렬하세요.

```sql
SELECT name, department, salary
FROM staff
ORDER BY department ASC, salary DESC;
```

| name | department | salary |
| --- | --- | ---: |
| David | Engineering | 135000 |
| Alice | Engineering | 120000 |
| Charlie | Engineering | 95000 |
| Emma | Finance | 100000 |
| Frank | Sales | 95000 |
| Bob | Sales | 80000 |

첫 기준인 부서가 다르면 급여를 비교하지 않습니다. 그래서 급여가 95000인 Charlie가 100000인 Emma보다 먼저 나옵니다.

<!-- lecture-page -->

## 문제 7 · 부서 목록과 DISTINCT

`staff`에서 부서 이름을 한 번씩만 알파벳순으로 출력하세요.

```sql
SELECT DISTINCT department
FROM staff
ORDER BY department;
```

| 단계 | 출력 내용 | 행 수 |
| --- | --- | ---: |
| `SELECT department` | Engineering 3건, Finance 1건, Sales 2건 | 6 |
| `DISTINCT` 적용 | 부서마다 한 행 | 3 |
| `ORDER BY department` | Engineering, Finance, Sales | 3 |

`DISTINCT`는 선택한 열의 값이 같은 결과 행을 하나로 합칩니다. 원본 직원 여섯 명은 그대로 남아 있습니다.

부서 옆에 급여도 함께 출력하면 결과의 한 행은 무엇을 뜻할까요?

<!-- lecture-page -->

## DISTINCT가 비교하는 열

`dept_pay`에 Engineering의 급여가 120000, 120000, 95000으로 세 건 기록돼 있습니다. 부서와 급여를 함께 선택하면 몇 행이 남을까요?

```sql
SELECT DISTINCT department, salary
FROM dept_pay
ORDER BY salary DESC;
```

| department | salary |
| --- | ---: |
| Engineering | 120000 |
| Engineering | 95000 |

급여가 120000인 두 행은 하나로 합쳐지고 95000인 행은 따로 남습니다. 부서만 고르면 한 행, 부서와 급여를 고르면 두 행입니다.

세 직원의 고유한 사번까지 선택한다면 어떻게 될까요? 같은 급여를 받는 두 사람도 사번이 다르므로 세 행이 모두 남습니다.

<!-- lecture-page -->

## 문제 8 · 급여가 입력된 직원

`pay`의 급여 기록은 Alice 120000, Bob `NULL`, Charlie 95000입니다. 급여가 입력된 직원의 이름과 급여를 조회하세요.

```sql
SELECT name, salary
FROM pay
WHERE salary IS NOT NULL;
```

| name | salary |
| --- | ---: |
| Alice | 120000 |
| Charlie | 95000 |

`NULL`은 값이 없거나 알려지지 않은 상태입니다. 급여 0은 금액을 알고 있으므로 위 조건을 통과합니다.

`salary = NULL`은 Bob에게도 참이 되지 않습니다. 비교 결과가 미정(UNKNOWN)이면 `WHERE`가 그 행을 제외합니다. Bob처럼 급여가 빠진 직원을 찾을 때는 `salary IS NULL`을 사용합니다.

<!-- lecture-page -->

## 종합 문제 · 급여 상위 세 명

`employees`에서 Engineering 또는 Finance 소속이며 급여가 입력된 직원을 대상으로 합니다. 급여가 100000 이상인 사람 중 급여가 높은 세 명의 이름, 부서, 급여를 출력하세요. 동점이면 사번이 작은 사람이 먼저입니다.

| employee_id | name | department | salary | active |
| ---: | --- | --- | ---: | ---: |
| 1 | Alice | Engineering | 120000 | 1 |
| 2 | Bob | Sales | 80000 | 1 |
| 3 | Charlie | Engineering | 95000 | 0 |
| 4 | David | Engineering | 135000 | 1 |
| 5 | Emma | Finance | 100000 | 1 |

쿼리를 작성하기 전에 후보의 사번을 적고 급여순으로 배열해 보세요. Charlie와 Emma의 포함 여부를 각각 어떤 조건으로 결정했나요?

<!-- lecture-page -->

## 종합 풀이 · 후보 선별과 결과 검산

```sql
SELECT name, department, salary
FROM employees
WHERE salary IS NOT NULL
  AND salary >= 100000
  AND department IN ('Engineering', 'Finance')
ORDER BY salary DESC, employee_id ASC
LIMIT 3;
```

| name | department | salary |
| --- | --- | ---: |
| David | Engineering | 135000 |
| Alice | Engineering | 120000 |
| Emma | Finance | 100000 |

부서를 검사하면 사번 1, 3, 4, 5가 남습니다. 3번 Charlie는 95000이라 빠지고 5번 Emma는 하한과 정확히 일치합니다. 급여순으로 읽으면 4, 1, 5번입니다.

`salary >= 100000`만으로도 `NULL`은 걸러집니다. `IS NOT NULL`은 급여 입력 여부를 확인한다는 요구를 드러냅니다. `FROM employees`가 빠지면 급여와 부서 열을 어디서 가져올지 정할 수 없습니다.

<!-- lecture-page -->

## 문제 9 · 이름의 첫 글자와 끝 글자

`names`에는 Alice, Andrew, Bob, David, Anna가 있습니다. A로 시작하는 이름과 d로 끝나는 이름을 각각 조회하세요.

```sql
SELECT name
FROM names
WHERE name LIKE 'A%';
```

`%`는 글자가 없거나 몇 글자든 올 수 있는 자리입니다. Alice, Andrew, Anna가 남습니다. `name = 'A%'`는 퍼센트 기호까지 포함한 이름을 찾으므로 이 표에서는 결과가 없습니다.

```sql
SELECT name
FROM names
WHERE name LIKE '%d';
```

끝 글자를 d로 고정하면 David만 남습니다. SQLite의 기본 `LIKE`는 영문 알파벳의 대소문자를 구분하지 않습니다.

`_`는 한 글자만 허용합니다. `'A_3'`은 AB3, AX3, A13과 일치하지만 A3에는 가운데 글자가 없습니다.

<!-- lecture-page -->

## 문제 10 · Engineering 평균 급여

`employees`에서 Engineering 직원의 평균 급여를 구하세요. 재직 여부에 관한 조건이 없으므로 Charlie의 급여도 포함합니다.

```sql
SELECT AVG(salary)
FROM employees
WHERE department = 'Engineering';
```

| 직원 | 급여 | 지금까지 더한 금액 |
| --- | ---: | ---: |
| Alice | 120000 | 120000 |
| Charlie | 95000 | 215000 |
| David | 135000 | 350000 |

급여 세 건을 더해 350000을 얻습니다. 이를 3으로 나누면 평균은 약 116666.67입니다. 표의 누계는 평균을 손으로 검산하는 과정입니다.

집계 함수 `AVG`는 선택한 직원 세 명의 급여를 한 값으로 요약합니다. 결과의 한 행은 이 부서 전체를 나타냅니다.

<!-- lecture-page -->

## 문제 11 · 부서 인원과 급여 합계

`employees`에서 Engineering에 속한 직원이 몇 명인지 구하세요.

```sql
SELECT COUNT(*)
FROM employees
WHERE department = 'Engineering';
```

`WHERE`를 통과한 사번은 1, 3, 4입니다. `COUNT(*)`는 해당 행을 모두 세므로 3을 반환합니다.

### 평균을 확인하는 다른 방법

```sql
SELECT SUM(salary), MIN(salary), MAX(salary)
FROM employees
WHERE department = 'Engineering';
```

합계는 350000, 최솟값은 95000, 최댓값은 135000입니다. 평균 116666.67은 두 극값 사이에 있습니다. 세 명 모두 급여가 입력돼 있어 전체 인원수로 나눠도 됩니다.

<!-- lecture-page -->

## 급여 누락과 평균의 분모

`wages`에는 한 사람당 한 행씩 100000, 120000, `NULL`이 들어 있습니다. 평균을 구할 때 세 명의 급여를 모두 계산에 넣을 수 있을까요?

```sql
SELECT COUNT(*), COUNT(salary), AVG(salary)
FROM wages;
```

| 식 | 세는 대상 또는 계산 | 결과 |
| --- | --- | ---: |
| `COUNT(*)` | 전체 행 | 3 |
| `COUNT(salary)` | 급여가 있는 행 | 2 |
| `AVG(salary)` | (100000 + 120000) ÷ 2 | 110000 |

누락된 급여를 0으로 바꾸면 220000을 3으로 나누므로 평균은 약 73333.33으로 낮아집니다. 급여를 모르는 사람과 급여가 0인 사람을 구별해야 하는 이유입니다.

급여가 전부 `NULL`이면 `COUNT(salary)`는 0이고 `AVG(salary)`는 `NULL`입니다.

<!-- lecture-page -->

## OFFSET과 조회 구간

급여순으로 직원 두 명을 건너뛰고 그다음 세 명을 조회합니다.

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC, employee_id ASC
LIMIT 3 OFFSET 2;
```

| 위치 | 직원 | 급여 | 처리 |
| --- | --- | ---: | --- |
| 1 | David | 135000 | 건너뜀 |
| 2 | Alice | 120000 | 건너뜀 |
| 3 | Emma | 100000 | 반환 |
| 4 | Charlie | 95000 | 반환 |
| 5 | Bob | 80000 | 반환 |

`OFFSET`은 건너뛸 행 수입니다. 한 화면에 10명씩 표시한다면 첫 화면은 `OFFSET 0`, 다음 화면은 `OFFSET 10`으로 시작합니다.

<!-- lecture-page -->

## 마지막 문제 · 한 명을 건너뛴 뒤 두 명

전체 직원 중 급여가 가장 높은 한 명을 건너뛰고 그다음 두 명의 이름과 급여를 출력하세요. 급여가 같으면 사번이 작은 사람을 먼저 둡니다.

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC, employee_id ASC
LIMIT 2 OFFSET 1;
```

| name | salary |
| --- | ---: |
| Alice | 120000 |
| Emma | 100000 |

`ORDER BY`가 순서를 정하면 `OFFSET 1`이 David를 건너뜁니다. 그 뒤 `LIMIT 2`에 따라 Alice와 Emma를 반환합니다.

급여가 같은 직원이 여럿이어도 한 행만 건너뜁니다. 최고 급여를 받는 사람을 모두 제외하려는 경우에는 이 쿼리로 충분하지 않습니다.

<!-- lecture-page -->

## 정렬과 그룹화의 차이

급여순 명단에서는 직원마다 한 행이 필요합니다. 부서별 평균을 구할 때는 같은 부서의 급여를 모아 한 행으로 요약합니다.

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
ORDER BY department;
```

| department | 평균 급여(소수 둘째 자리까지) | 계산에 포함한 직원 |
| --- | ---: | --- |
| Engineering | 116666.67 | Alice, Charlie, David |
| Finance | 100000.00 | Emma |
| Sales | 80000.00 | Bob |

`GROUP BY`가 직원 다섯 명을 세 부서로 묶고 `AVG`가 각 부서의 평균을 구합니다. `ORDER BY`는 완성된 세 행을 부서명순으로 정렬합니다. 직원별 이름은 검산용으로 덧붙였습니다.

<!-- lecture-page -->

## 결과 검산과 참고자료

| 확인할 질문 | 검산할 행 |
| --- | --- |
| ‘이상’에 경계값이 포함됐는가? | 급여 100000인 Emma |
| 재직 조건을 어느 부서에 적용했는가? | Engineering의 Charlie |
| 중복을 판단하는 열은 무엇인가? | 같은 부서의 서로 다른 급여 두 건 |
| 평균을 몇으로 나누는가? | 급여 세 건 중 한 건이 빠진 `wages` |
| 동점일 때 누가 먼저인가? | 급여 다음에 비교할 고유한 사번 |

[실습 문제](/courses/practical-sql/week-01-practice/)에서 결과 한 행의 의미와 예상 행 수를 적고 쿼리를 실행해 보세요.

### 강의와 문법 참고자료

- Harvard CS50 SQL, [Week 0 · Querying](https://cs50.harvard.edu/sql/weeks/0/)
- SQLite 공식 문서 · [조회와 정렬](https://www.sqlite.org/lang_select.html) · [조건식과 패턴](https://www.sqlite.org/lang_expr.html) · [집계 함수](https://www.sqlite.org/lang_aggfunc.html)
