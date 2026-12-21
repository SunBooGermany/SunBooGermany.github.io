---
layout: "course-resource"
title: "Week 5 · SQLite exercises"
title_ko: "5주차 · SQLite 실습 문제"
description: "Practice ranking, running totals, previous values and latest valid readings in SQLite."
description_ko: "SQLite에서 순위, 누적액, 직전 값과 최신 유효 측정값을 구하는 문제를 풉니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-05-practice/"
---

## Getting started

[Download the SQLite exercises](/assets/courses/practical-sql/week-05-code.zip) · [Lecture and solutions](/courses/practical-sql/week-05/) · [Both PDFs and exercises](/assets/courses/practical-sql/week-05-materials.zip)

- In a browser, copy the setup SQL below into [SQLite Fiddle](https://sqlite.org/fiddle/) and run it once on a blank database. Clear the input area and run your own queries in the same tab.
- To work locally, unzip the files and open `week-05.db` in SQLite. It already contains the data. Write your queries in `exercises.sql` and check the results in `solutions.sql`.

<details>
<summary>Show setup SQL</summary>
<pre><code>-- Practical SQL, Week 5. Run once on a blank SQLite database.
-- Order dates are business dates. Tank readings use UTC.
BEGIN;

CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Alice', 'Engineering', 120000),
  (2, 'Bob', 'Engineering', 100000),
  (3, 'Carol', 'Engineering', 90000),
  (4, 'David', 'Finance', 110000),
  (5, 'Emma', 'Finance', 80000);

CREATE TABLE payroll (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO payroll VALUES
  (1, 'Alice', 'Engineering', 120000),
  (2, 'Bob', 'Engineering', 100000),
  (3, 'Carol', 'Engineering', 100000),
  (4, 'David', 'Engineering', 90000),
  (5, 'Emma', 'Finance', 110000),
  (6, 'Frank', 'Finance', 110000),
  (7, 'Grace', 'Finance', 80000);

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO orders VALUES
  (1, 101, '2026-01-03', 100, 'completed'),
  (2, 101, '2026-01-10', 200, 'completed'),
  (3, 102, '2026-01-05', 150, 'completed'),
  (4, 101, '2026-01-15', 50, 'cancelled'),
  (5, 102, '2026-01-20', 250, 'completed'),
  (6, 103, '2026-01-08', 300, 'completed');

CREATE TABLE peers (
  employee TEXT PRIMARY KEY,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO peers VALUES
  ('A', 'R&amp;D', 120),
  ('B', 'R&amp;D', 100),
  ('C', 'R&amp;D', 100),
  ('D', 'R&amp;D', 90);

CREATE TABLE date_ties (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL
);
INSERT INTO date_ties VALUES
  (10, 101, '2026-01-20'),
  (11, 101, '2026-01-20'),
  (12, 101, '2026-01-10');

CREATE TABLE review_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO review_orders VALUES
  (10, 101, '2026-01-10', 100, 'completed'),
  (11, 101, '2026-01-20', 200, 'completed'),
  (12, 101, '2026-01-20', 300, 'completed');

CREATE TABLE ledger (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO ledger VALUES
  (21, 101, '2026-01-03', 100, 'completed'),
  (22, 101, '2026-01-10', 200, 'completed'),
  (23, 101, '2026-01-15', 900, 'cancelled'),
  (24, 101, '2026-01-20', 50, 'completed'),
  (25, 102, '2026-01-05', 100, 'completed'),
  (26, 102, '2026-01-20', 200, 'completed'),
  (27, 102, '2026-01-20', 150, 'completed'),
  (28, 103, '2026-01-06', 0, 'completed'),
  (29, 103, '2026-01-12', 80, 'completed'),
  (30, 104, '2026-01-13', 120, 'cancelled');

CREATE TABLE readings (
  reading_id INTEGER PRIMARY KEY,
  tank TEXT NOT NULL,
  recorded_at TEXT NOT NULL,
  mass_kg INTEGER NOT NULL,
  valid INTEGER NOT NULL CHECK (valid IN (0, 1))
);
INSERT INTO readings VALUES
  (701, 'T1', '2026-01-20 09:00', 500, 1),
  (702, 'T1', '2026-01-20 09:15', 515, 1),
  (703, 'T1', '2026-01-20 09:15', 512, 1),
  (704, 'T1', '2026-01-20 09:30', 999, 0),
  (705, 'T2', '2026-01-20 09:05', 310, 1),
  (706, 'T2', '2026-01-20 09:25', 330, 1),
  (707, 'T3', '2026-01-20 09:20', 710, 0);

COMMIT;
</code></pre>
</details>

### Checking the input

Run `SELECT * FROM orders;` to see six orders. Each table is a separate case. Use `status = 'completed'` for completed orders and `valid = 1` for valid readings. Orders use business dates and readings use UTC. Treat a higher ID as later when dates or timestamps tie.

| Table | One row represents | Rows |
| --- | --- | ---: |
| `employees` | Employee salary | 5 |
| `payroll` | Employee in the salary tie example | 7 |
| `orders` | Order in the main example | 6 |
| `peers` | Employee in the review | 4 |
| `date_ties` | Order in the date tie example | 3 |
| `review_orders` | Order in the review | 3 |
| `ledger` | Order in the extended example | 10 |
| `readings` | Tank mass reading | 7 |

## Exercises

Predict what each row means and how many to expect. Use `steps.sql` to inspect intermediate results and `solutions.sql` to check final answers. After problem 4, try the [four review questions](/courses/practical-sql/week-05/#en-page-23).

### Problem 1 · `orders`

For each completed order, show the order ID, customer ID, amount and customer’s mean completed amount. Sort by customer ID, then order ID, both ascending. [Solution on page 7](/courses/practical-sql/week-05/#en-page-7)

### Problem 2 · `orders`

Show the ID, customer, date and amount of each completed order. Number orders from newest to oldest per customer, higher IDs first on ties. Display in that order by customer. [Solution on page 12](/courses/practical-sql/week-05/#en-page-12)

### Problem 3 · `payroll`

Show name, department, salary and rank within the department. Give ties the same rank and skip places accordingly. Display by department, then salary descending and employee ID ascending. [Solution on page 16](/courses/practical-sql/week-05/#en-page-16)

### Problem 4 · `orders`

For each customer with completed orders, return the customer ID, order ID, date and amount of the latest completed order. Prefer the higher ID on the same day. [Solution on page 18](/courses/practical-sql/week-05/#en-page-18)

### Problem 5 · `orders`

Show customer ID, order ID, date, amount and cumulative amount from the first completed order through the current one. Use completed orders in ascending date and ID order per customer. [Solution on page 29](/courses/practical-sql/week-05/#en-page-29)

### Problem 6 · `orders`

Beside the customer ID, order ID, date and amount of each completed order, show the previous completed amount for that customer. Use ascending date and ID order and return NULL for the first. [Solution on page 33](/courses/practical-sql/week-05/#en-page-33)

### Problem 7 · `orders`

For each completed order, return customer ID, order ID, date, amount, running total, previous completed amount and change. Within each customer, sort by date then ID ascending. Subtract the previous amount from the current amount. Leave the first previous amount and change NULL. [Solution on page 36](/courses/practical-sql/week-05/#en-page-36)

### Problem 8 · `payroll`

Select the two highest earners in each department, preferring lower employee IDs on ties. Return department, name, salary and position. [Solution on page 38](/courses/practical-sql/week-05/#en-page-38)

### Problem 9 · `payroll`

Return everyone ranked first or second in each department by salary. Two people tied for first put the next in third. Show department, name, salary and rank. [Solution on page 39](/courses/practical-sql/week-05/#en-page-39)

### Problem 10 · `payroll`

Find every employee earning one of the two highest distinct salaries in their department. Return department, name, salary and the rank of that pay level. [Solution on page 40](/courses/practical-sql/week-05/#en-page-40)

### Problem 11 · `ledger`

Return all completed orders on each customer’s latest completed order date. Show customer ID, order ID, date and amount. [Solution on page 43](/courses/practical-sql/week-05/#en-page-43)

### Problem 12 · `ledger`

For completed orders, show customer, order ID, amount, running total and previous completed amount. Calculate per customer in ascending date and ID order. [Solution on page 45](/courses/practical-sql/week-05/#en-page-45)

### Problem 13 · `ledger`

For each customer, sort completed orders by date then ID. Average the current and previous amounts, using just the first amount at the start. Show customer, order ID, amount and average. [Solution on page 47](/courses/practical-sql/week-05/#en-page-47)

### Problem 14 · `ledger`

Keep only completed orders smaller than the preceding completed order. Compare by date and ID per customer. Show customer, order ID, amount, previous amount and change. [Solution on page 49](/courses/practical-sql/week-05/#en-page-49)

### Problem 15 · `ledger`

For each customer with completed orders, show the latest completed order ID and amount, total completed amount, previous amount and change. A higher ID is later on the same date. [Solution on page 52](/courses/practical-sql/week-05/#en-page-52)

### Problem 16 · `ledger`

For each customer and date with completed orders, show customer ID, date, daily total and total on the previous date with completed orders. Skip dates with no completed orders. [Solution on page 54](/courses/practical-sql/week-05/#en-page-54)

### Problem 17 · `readings`

Show tank, reading ID, UTC time, mass and previous valid mass for each valid reading. Within each tank, sort by time and then by ascending reading ID. [Solution on page 57](/courses/practical-sql/week-05/#en-page-57)

### Problem 18 · `readings`

For each tank with valid readings, select its latest valid record. Show tank, ID, UTC time, mass, previous valid mass and change in kg. Break time ties by treating higher IDs as later. [Solution on page 60](/courses/practical-sql/week-05/#en-page-60)

### Problem 19 · `readings`

For every tank in the log, show the latest valid reading ID and mass. Prefer the higher ID on ties. Leave both values NULL when there is no valid reading. [Solution on page 62](/courses/practical-sql/week-05/#en-page-62)

<!-- ko -->

## 실습 준비

[SQLite 실습 파일 내려받기](/assets/courses/practical-sql/week-05-code.zip) · [강의와 해설](/courses/practical-sql/week-05/) · [한·영 PDF와 실습 파일](/assets/courses/practical-sql/week-05-materials.zip)

- 브라우저에서 풀려면 [SQLite Fiddle](https://sqlite.org/fiddle/)의 빈 데이터베이스에 아래 준비 코드를 복사해 한 번 실행합니다. 입력창의 코드를 지운 뒤 같은 탭에서 문제별 쿼리를 실행합니다.
- 컴퓨터에서 풀려면 압축을 풀고 SQLite에서 `week-05.db`를 엽니다. 이 파일에는 데이터가 이미 들어 있습니다. `exercises.sql`에 답을 작성하고 `solutions.sql`에서 결과를 확인합니다.

<details>
<summary>준비 코드 펼치기</summary>
<pre><code>-- Practical SQL, Week 5. Run once on a blank SQLite database.
-- Order dates are business dates. Tank readings use UTC.
BEGIN;

CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Alice', 'Engineering', 120000),
  (2, 'Bob', 'Engineering', 100000),
  (3, 'Carol', 'Engineering', 90000),
  (4, 'David', 'Finance', 110000),
  (5, 'Emma', 'Finance', 80000);

CREATE TABLE payroll (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO payroll VALUES
  (1, 'Alice', 'Engineering', 120000),
  (2, 'Bob', 'Engineering', 100000),
  (3, 'Carol', 'Engineering', 100000),
  (4, 'David', 'Engineering', 90000),
  (5, 'Emma', 'Finance', 110000),
  (6, 'Frank', 'Finance', 110000),
  (7, 'Grace', 'Finance', 80000);

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO orders VALUES
  (1, 101, '2026-01-03', 100, 'completed'),
  (2, 101, '2026-01-10', 200, 'completed'),
  (3, 102, '2026-01-05', 150, 'completed'),
  (4, 101, '2026-01-15', 50, 'cancelled'),
  (5, 102, '2026-01-20', 250, 'completed'),
  (6, 103, '2026-01-08', 300, 'completed');

CREATE TABLE peers (
  employee TEXT PRIMARY KEY,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO peers VALUES
  ('A', 'R&amp;D', 120),
  ('B', 'R&amp;D', 100),
  ('C', 'R&amp;D', 100),
  ('D', 'R&amp;D', 90);

CREATE TABLE date_ties (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL
);
INSERT INTO date_ties VALUES
  (10, 101, '2026-01-20'),
  (11, 101, '2026-01-20'),
  (12, 101, '2026-01-10');

CREATE TABLE review_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO review_orders VALUES
  (10, 101, '2026-01-10', 100, 'completed'),
  (11, 101, '2026-01-20', 200, 'completed'),
  (12, 101, '2026-01-20', 300, 'completed');

CREATE TABLE ledger (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  order_date TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO ledger VALUES
  (21, 101, '2026-01-03', 100, 'completed'),
  (22, 101, '2026-01-10', 200, 'completed'),
  (23, 101, '2026-01-15', 900, 'cancelled'),
  (24, 101, '2026-01-20', 50, 'completed'),
  (25, 102, '2026-01-05', 100, 'completed'),
  (26, 102, '2026-01-20', 200, 'completed'),
  (27, 102, '2026-01-20', 150, 'completed'),
  (28, 103, '2026-01-06', 0, 'completed'),
  (29, 103, '2026-01-12', 80, 'completed'),
  (30, 104, '2026-01-13', 120, 'cancelled');

CREATE TABLE readings (
  reading_id INTEGER PRIMARY KEY,
  tank TEXT NOT NULL,
  recorded_at TEXT NOT NULL,
  mass_kg INTEGER NOT NULL,
  valid INTEGER NOT NULL CHECK (valid IN (0, 1))
);
INSERT INTO readings VALUES
  (701, 'T1', '2026-01-20 09:00', 500, 1),
  (702, 'T1', '2026-01-20 09:15', 515, 1),
  (703, 'T1', '2026-01-20 09:15', 512, 1),
  (704, 'T1', '2026-01-20 09:30', 999, 0),
  (705, 'T2', '2026-01-20 09:05', 310, 1),
  (706, 'T2', '2026-01-20 09:25', 330, 1),
  (707, 'T3', '2026-01-20 09:20', 710, 0);

COMMIT;
</code></pre>
</details>

### 입력 표 확인

`SELECT * FROM orders;`를 실행하면 주문 여섯 건이 나옵니다. 표마다 별도의 사례입니다. 완료 주문은 `status = 'completed'`, 유효한 측정값은 `valid = 1`입니다. 주문일은 영업일 기준이고 측정 시각은 UTC입니다. 같은 날짜나 같은 시각에는 번호가 클수록 나중 기록으로 봅니다.

| 표 | 한 행의 의미 | 행 수 |
| --- | --- | ---: |
| `employees` | 직원 한 명의 급여 | 5 |
| `payroll` | 동점이 있는 급여표의 직원 | 7 |
| `orders` | 기본 예제의 주문 | 6 |
| `peers` | 복습용 직원 | 4 |
| `date_ties` | 날짜가 겹치는 주문 사례 | 3 |
| `review_orders` | 복습용 주문 | 3 |
| `ledger` | 응용 문제의 주문 | 10 |
| `readings` | 탱크 질량 측정 기록 | 7 |

## 연습 문제

한 행이 나타내는 대상과 예상 행 수를 먼저 적으세요. `steps.sql`에서 중간 결과, `solutions.sql`에서 최종 결과를 확인할 수 있습니다. 4번을 푼 뒤 [복습 네 문항](/courses/practical-sql/week-05/#ko-page-23)을 풀어 보세요.

### 문제 1 · `orders`

완료 주문마다 주문 번호, 고객 번호, 금액, 고객별 완료 주문 평균을 출력하세요. 고객 번호, 주문 번호 순으로 오름차순 정렬하세요. [풀이 7쪽](/courses/practical-sql/week-05/#ko-page-7)

### 문제 2 · `orders`

완료 주문의 번호, 고객, 날짜, 금액과 고객별 최신순 일련번호를 출력하세요. 날짜가 같으면 큰 주문 번호가 먼저입니다. 고객별로 최신순으로 보여 주세요. [풀이 12쪽](/courses/practical-sql/week-05/#ko-page-12)

### 문제 3 · `payroll`

이름, 부서, 급여와 부서 내 급여 순위를 출력하세요. 동점자는 같은 등수로 두고 그 다음 등수에 동점자 수를 반영하세요. 부서별 급여 내림차순, 동점이면 직원 번호순으로 표시하세요. [풀이 16쪽](/courses/practical-sql/week-05/#ko-page-16)

### 문제 4 · `orders`

완료 주문이 있는 고객마다 가장 최근 완료 주문 한 건의 고객 번호, 주문 번호, 날짜, 금액을 출력하세요. 같은 날에는 큰 주문 번호를 선택하세요. [풀이 18쪽](/courses/practical-sql/week-05/#ko-page-18)

### 문제 5 · `orders`

완료 주문마다 고객 번호, 주문 번호, 주문일, 금액, 첫 완료 주문부터 현재 주문까지의 누적액을 구하세요. 고객별로 날짜와 주문 번호가 작은 순서로 계산하세요. [풀이 29쪽](/courses/practical-sql/week-05/#ko-page-29)

### 문제 6 · `orders`

각 완료 주문의 고객 번호, 주문 번호, 날짜, 금액 옆에 같은 고객의 직전 완료 주문 금액을 표시하세요. 날짜와 주문 번호순으로 보며 첫 주문에는 NULL을 표시하세요. [풀이 33쪽](/courses/practical-sql/week-05/#ko-page-33)

### 문제 7 · `orders`

완료 주문마다 고객 번호, 주문 번호, 날짜, 금액, 누적액, 직전 완료 금액, 증감액을 출력하세요. 고객별로 날짜와 주문 번호 오름차순을 따릅니다. 증감액은 현재 금액에서 직전 금액을 뺀 값입니다. 첫 행의 직전 금액과 증감액은 NULL로 두세요. [풀이 36쪽](/courses/practical-sql/week-05/#ko-page-36)

### 문제 8 · `payroll`

부서별로 급여가 높은 두 사람을 뽑으세요. 동점이면 직원 번호가 작은 사람이 먼저입니다. 부서, 이름, 급여, 순번을 출력하세요. [풀이 38쪽](/courses/practical-sql/week-05/#ko-page-38)

### 문제 9 · `payroll`

부서별 급여 순위가 1위 또는 2위인 직원을 모두 출력하세요. 공동 1위가 두 명이면 그다음은 3위입니다. 부서, 이름, 급여, 순위를 표시하세요. [풀이 39쪽](/courses/practical-sql/week-05/#ko-page-39)

### 문제 10 · `payroll`

부서마다 서로 다른 급여액 중 가장 높은 두 값에 해당하는 직원을 모두 찾으세요. 부서, 이름, 급여, 급여액 순위를 출력하세요. [풀이 40쪽](/courses/practical-sql/week-05/#ko-page-40)

### 문제 11 · `ledger`

각 고객의 마지막 완료 주문일에 속하는 완료 주문을 전부 구하세요. 고객 번호, 주문 번호, 날짜와 금액을 표시하세요. [풀이 43쪽](/courses/practical-sql/week-05/#ko-page-43)

### 문제 12 · `ledger`

완료 주문별로 고객 번호, 주문 번호, 금액, 고객별 누적액과 직전 완료 주문액을 표시하세요. 날짜와 주문 번호 오름차순으로 계산하세요. [풀이 45쪽](/courses/practical-sql/week-05/#ko-page-45)

### 문제 13 · `ledger`

고객별로 완료 주문을 날짜와 번호순으로 놓고 현재 주문과 직전 주문의 평균을 구하세요. 첫 주문은 자기 금액만 사용합니다. 고객, 주문 번호, 금액, 평균을 출력하세요. [풀이 47쪽](/courses/practical-sql/week-05/#ko-page-47)

### 문제 14 · `ledger`

직전 완료 주문보다 금액이 줄어든 주문만 찾으세요. 고객별 날짜와 번호순으로 비교해 고객, 주문 번호, 금액, 직전 금액과 증감액을 출력하세요. [풀이 49쪽](/courses/practical-sql/week-05/#ko-page-49)

### 문제 15 · `ledger`

완료 주문이 있는 고객별로 최신 주문 한 건의 번호와 금액, 전체 완료 금액, 직전 완료 금액, 증감액을 출력하세요. 날짜가 같으면 큰 번호가 더 최근입니다. [풀이 52쪽](/courses/practical-sql/week-05/#ko-page-52)

### 문제 16 · `ledger`

완료 주문이 있는 날마다 고객 번호, 주문일, 당일 합계와 같은 고객의 직전 완료 주문일 합계를 출력하세요. 주문이 없는 날짜는 건너뜁니다. [풀이 54쪽](/courses/practical-sql/week-05/#ko-page-54)

### 문제 17 · `readings`

탱크별로 유효한 기록의 탱크, 번호, UTC 시각, 질량과 직전 유효 질량을 출력하세요. 같은 시각에는 기록 번호가 작은 순서로 읽으세요. [풀이 57쪽](/courses/practical-sql/week-05/#ko-page-57)

### 문제 18 · `readings`

유효한 측정값이 있는 탱크마다 최신 유효 기록 한 건을 고르세요. 탱크, 번호, UTC 시각, 질량, 직전 유효 질량, 변화량을 kg 단위로 표시하세요. 시각이 같으면 큰 번호가 나중입니다. [풀이 60쪽](/courses/practical-sql/week-05/#ko-page-60)

### 문제 19 · `readings`

기록에 등장한 모든 탱크에 대해 최신 유효 기록 번호와 질량을 표시하세요. 시각이 같으면 큰 번호를 고릅니다. 유효 기록이 없으면 두 값을 NULL로 두세요. [풀이 62쪽](/courses/practical-sql/week-05/#ko-page-62)
