---
layout: "course-resource"
title: "Week 4 · SQLite exercises"
title_ko: "4주차 · SQLite 실습 문제"
description: "Use subqueries and CTEs to verify missing records and calculate averages at the customer, user and account level."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-04-practice/"
---

## Getting started

[Download the SQLite exercises](/assets/courses/practical-sql/week-04-code.zip) · [Lecture and solutions](/courses/practical-sql/week-04/) · [Both PDFs and exercises](/assets/courses/practical-sql/week-04-materials.zip)

- In a browser, copy the setup SQL below into [SQLite Fiddle](https://sqlite.org/fiddle/) and run it once on a blank database. Clear the input area and run your own queries in the same tab.
- To work locally, unzip the files and open `week-04.db` in SQLite. It already contains the data. Write your queries in `exercises.sql` and check the results in `solutions.sql`.

<details>
<summary>Show setup SQL</summary>
<pre><code>-- Practical SQL, Week 4. Run once on a blank SQLite database.
PRAGMA foreign_keys = ON;
BEGIN;

CREATE TABLE customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO customers VALUES
  (1, 'Alice'),
  (2, 'Bob'),
  (3, 'Charlie'),
  (4, 'David');

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 2, 'cancelled'),
  (104, 2, 'completed');

CREATE TABLE order_items (
  order_id INTEGER NOT NULL REFERENCES orders(order_id),
  product TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL
);
INSERT INTO order_items VALUES
  (101, 'A', 2, 10),
  (101, 'B', 1, 30),
  (102, 'C', 3, 20),
  (103, 'A', 1, 10),
  (104, 'B', 2, 30),
  (104, 'C', 1, 20);

CREATE TABLE refunds (
  order_id INTEGER NOT NULL REFERENCES orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO refunds VALUES
  (101, 10),
  (101, 5),
  (104, 20);

CREATE TABLE activity (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO activity VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 2, 'cancelled'),
  (104, 2, 'completed'),
  (105, 4, 'cancelled');

CREATE TABLE inbox (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER,
  status TEXT NOT NULL
);
INSERT INTO inbox VALUES
  (901, 1, 'completed'),
  (902, 9, 'completed'),
  (903, NULL, 'cancelled');

CREATE TABLE blocked (
  customer_id INTEGER
);
INSERT INTO blocked VALUES
  (2),
  (NULL);

CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Alice', 'Engineering', 120000),
  (2, 'Bob', 'Engineering', 90000),
  (3, 'Charlie', 'Finance', 100000),
  (4, 'David', 'Finance', 80000);

CREATE TABLE reps (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO reps VALUES
  (1, 'Alice'),
  (2, 'Bob');

CREATE TABLE regions (
  region TEXT PRIMARY KEY
);
INSERT INTO regions VALUES
  ('East'),
  ('West'),
  ('South');

CREATE TABLE products (
  product TEXT PRIMARY KEY
);
INSERT INTO products VALUES
  ('A'),
  ('B');

CREATE TABLE markets (
  region TEXT PRIMARY KEY
);
INSERT INTO markets VALUES
  ('Korea'),
  ('US'),
  ('Europe');

CREATE TABLE shop_customers (
  customer_id INTEGER PRIMARY KEY,
  customer_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO shop_customers VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Charlie', 1),
  (4, 'David', 0);

CREATE TABLE shop_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES shop_customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO shop_orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 2, 'completed'),
  (104, 2, 'cancelled'),
  (105, 4, 'completed');

CREATE TABLE shop_items (
  order_id INTEGER NOT NULL REFERENCES shop_orders(order_id),
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL
);
INSERT INTO shop_items VALUES
  (101, 2, 20),
  (101, 1, 10),
  (102, 3, 30),
  (103, 2, 40),
  (105, 5, 20);

CREATE TABLE shop_refunds (
  order_id INTEGER NOT NULL REFERENCES shop_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO shop_refunds VALUES
  (101, 10),
  (101, 5),
  (103, 20);

CREATE TABLE users (
  user_id INTEGER PRIMARY KEY,
  user_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO users VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Charlie', 1),
  (4, 'David', 1),
  (5, 'Emma', 0);

CREATE TABLE subscriptions (
  subscription_id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(user_id),
  status TEXT NOT NULL
);
INSERT INTO subscriptions VALUES
  (201, 1, 'active'),
  (202, 1, 'active'),
  (203, 2, 'active'),
  (204, 3, 'cancelled'),
  (205, 4, 'active'),
  (206, 5, 'active');

CREATE TABLE subscription_items (
  subscription_id INTEGER NOT NULL REFERENCES subscriptions(subscription_id),
  service TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  monthly_price INTEGER NOT NULL
);
INSERT INTO subscription_items VALUES
  (201, 'Storage', 2, 20),
  (201, 'API', 1, 30),
  (202, 'Compute', 3, 20),
  (203, 'Storage', 2, 25),
  (203, 'API', 2, 15),
  (205, 'Compute', 1, 40),
  (205, 'Storage', 2, 10),
  (206, 'API', 5, 20);

CREATE TABLE credits (
  subscription_id INTEGER NOT NULL REFERENCES subscriptions(subscription_id),
  credit_amount INTEGER NOT NULL
);
INSERT INTO credits VALUES
  (201, 10),
  (201, 5),
  (203, 20),
  (203, 5),
  (206, 10);

CREATE TABLE accounts (
  account_id INTEGER PRIMARY KEY,
  account_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO accounts VALUES
  (1, 'Alpha', 1),
  (2, 'Beta', 1),
  (3, 'Gamma', 1),
  (4, 'Delta', 0);

CREATE TABLE projects (
  project_id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES accounts(account_id),
  status TEXT NOT NULL
);
INSERT INTO projects VALUES
  (301, 1, 'completed'),
  (302, 1, 'completed'),
  (303, 2, 'completed'),
  (304, 2, 'ongoing'),
  (305, 3, 'completed'),
  (306, 4, 'completed');

CREATE TABLE work_logs (
  project_id INTEGER NOT NULL REFERENCES projects(project_id),
  hours INTEGER NOT NULL,
  hourly_rate INTEGER NOT NULL
);
INSERT INTO work_logs VALUES
  (301, 10, 100),
  (301, 5, 120),
  (302, 8, 100),
  (303, 4, 150),
  (303, 6, 100),
  (305, 5, 80),
  (306, 10, 100);

CREATE TABLE discounts (
  project_id INTEGER NOT NULL REFERENCES projects(project_id),
  discount_amount INTEGER NOT NULL
);
INSERT INTO discounts VALUES
  (301, 100),
  (301, 50),
  (303, 200),
  (305, 50),
  (305, 20);

COMMIT;
</code></pre>
</details>

### Checking the input

Run `SELECT * FROM orders;` to see four orders. `activity` adds a cancelled order. `shop_orders` is a separate case. Use `'active'` for active subscriptions, `'completed'` for completed orders and projects, and `active = 1` for active users and accounts.

| Table | One row represents | Rows |
| --- | --- | ---: |
| `customers` | Customer | 4 |
| `orders` | Order | 4 |
| `order_items` | Order line | 6 |
| `refunds` | Refund | 3 |
| `activity` | Order in the expanded example | 5 |
| `inbox` | Incoming order | 3 |
| `blocked` | Exclusion list entry | 2 |
| `employees` | Employee | 4 |
| `reps` | Representative | 2 |
| `regions` | Region | 3 |
| `products` | Product | 2 |
| `markets` | Market | 3 |
| `shop_customers` | Customer in case A | 4 |
| `shop_orders` | Order in case A | 5 |
| `shop_items` | Line in case A | 5 |
| `shop_refunds` | Refund in case A | 3 |
| `users` | User | 5 |
| `subscriptions` | Subscription | 6 |
| `subscription_items` | Subscription line | 8 |
| `credits` | Credit | 5 |
| `accounts` | Account | 4 |
| `projects` | Project | 6 |
| `work_logs` | Work log | 7 |
| `discounts` | Discount | 5 |

## Exercises

Before running a query, write down the meaning of a row, the key and the expected row count for each CTE. Try the exercises before opening solutions. Check the three cases step by step with `steps.sql`. For problem 19, define `trial` from the three given values.

### Problem 1 · `orders`, `order_items`

Summarize items by order in a CTE. Return the ID, units and revenue of each completed order, highest revenue first. [Solution on page 5](/courses/practical-sql/week-04/#en-page-5)

### Problem 2 · `orders`, `order_items`, `refunds`

Use separate CTEs for items and refunds. Show completed order IDs, revenue, refunds and net revenue by descending revenue. Use zero for missing refunds. [Solution on page 8](/courses/practical-sql/week-04/#en-page-8)

### Problem 3 · `customers`, `activity`

Use EXISTS to show each customer ID and name once if the customer has a completed order. [Solution on page 12](/courses/practical-sql/week-04/#en-page-12)

### Problem 4 · `customers`, `activity`

List the IDs and names of customers who never ordered or only cancelled orders. [Solution on page 14](/courses/practical-sql/week-04/#en-page-14)

### Problem 5 · `inbox`, `customers`

Return every column of incoming orders with no matching customer. Include missing customer IDs. [Solution on page 15](/courses/practical-sql/week-04/#en-page-15)

### Problem 6 · `customers`, `blocked`

Exclude only explicitly blocked customers. Ignore blank IDs in the list and return the remaining IDs and names. [Solution on page 18](/courses/practical-sql/week-04/#en-page-18)

### Problem 7 · `employees`

Use a scalar subquery in WHERE to list names and salaries above the mean of all four employees, including David. [Solution on page 20](/courses/practical-sql/week-04/#en-page-20)

### Problem 8 · `employees`

Use a correlated subquery to find employees earning above their own department mean. Return name, department and salary. [Solution on page 22](/courses/practical-sql/week-04/#en-page-22)

### Problem 9 · `employees`

Build a CTE of department means. For employees above their own mean, show name, department, salary and the mean used. [Solution on page 23](/courses/practical-sql/week-04/#en-page-23)

### Problem 10 · `reps`, `regions`

Assign every region once to each representative. Show ID, name and region, ordered by ID and region. [Solution on page 26](/courses/practical-sql/week-04/#en-page-26)

### Problem 11 · `employees`

Show each employee’s name, salary, company mean and salary minus that mean. Put the mean in a one-row CTE. [Solution on page 27](/courses/practical-sql/week-04/#en-page-27)

### Problem 12 · `products`, `markets`

Plan sales of products A and B in Korea, the US and Europe. List all product and region combinations in product and region order. [Solution on page 28](/courses/practical-sql/week-04/#en-page-28)

### Case A1 · `shop_customers`, `shop_orders`, `shop_items`, `shop_refunds`

For each completed order by an active customer, show name, order ID, gross revenue, refunds and net revenue. Sum quantity times price and use zero for missing refunds. [Solution on page 34](/courses/practical-sql/week-04/#en-page-34)

### Case A2 · `shop_customers`, `shop_orders`, `shop_items`, `shop_refunds`

Among active customers with completed orders, select those above the group’s mean net revenue. Show name, completed order count, gross revenue, refunds and net revenue, highest net first. [Solution on page 37](/courses/practical-sql/week-04/#en-page-37)

### Case B1 · `users`, `subscriptions`, `subscription_items`, `credits`

For each active subscription of an active user, show name, subscription ID, gross monthly charges, credits and net charges. Sum quantity times monthly price and use zero for missing credits. [Solution on page 43](/courses/practical-sql/week-04/#en-page-43)

### Case B2 · `users`, `subscriptions`, `subscription_items`, `credits`

Among active users with active subscriptions, return those above the group mean net monthly revenue. Show name, active subscription count, gross monthly revenue, credits and net monthly revenue, highest net first. [Solution on page 46](/courses/practical-sql/week-04/#en-page-46)

### Case C1 · `accounts`, `projects`, `work_logs`, `discounts`

For each completed project belonging to an active account, show account name, project ID, gross revenue, discounts and net revenue. Sum hours times rate per log. Use zero for missing discounts. [Solution on page 50](/courses/practical-sql/week-04/#en-page-50)

### Case C2 · `accounts`, `projects`, `work_logs`, `discounts`

For active accounts with completed projects, keep those at or above the eligible account mean. Show name, completed project count, gross revenue, discounts and net revenue in descending net order. [Solution on page 53](/courses/practical-sql/week-04/#en-page-53)

### Problem 19 · `trial`

A, B and C earn 80, 100 and 120 net. For each row report whether it exceeds the mean and whether it is at least the mean. Use 1 or 0. [Solution on page 55](/courses/practical-sql/week-04/#en-page-55)

<!-- ko -->

## 실습 준비

[SQLite 실습 파일 내려받기](/assets/courses/practical-sql/week-04-code.zip) · [강의와 해설](/courses/practical-sql/week-04/) · [한·영 PDF와 실습 파일](/assets/courses/practical-sql/week-04-materials.zip)

- 브라우저에서 풀려면 [SQLite Fiddle](https://sqlite.org/fiddle/)의 빈 데이터베이스에 아래 준비 코드를 복사해 한 번 실행합니다. 입력창의 코드를 지운 뒤 같은 탭에서 문제별 쿼리를 실행합니다.
- 컴퓨터에서 풀려면 압축을 풀고 SQLite에서 `week-04.db`를 엽니다. 이 파일에는 데이터가 이미 들어 있습니다. `exercises.sql`에 답을 작성하고 `solutions.sql`에서 결과를 확인합니다.

<details>
<summary>준비 코드 펼치기</summary>
<pre><code>-- Practical SQL, Week 4. Run once on a blank SQLite database.
PRAGMA foreign_keys = ON;
BEGIN;

CREATE TABLE customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO customers VALUES
  (1, 'Alice'),
  (2, 'Bob'),
  (3, 'Charlie'),
  (4, 'David');

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 2, 'cancelled'),
  (104, 2, 'completed');

CREATE TABLE order_items (
  order_id INTEGER NOT NULL REFERENCES orders(order_id),
  product TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL
);
INSERT INTO order_items VALUES
  (101, 'A', 2, 10),
  (101, 'B', 1, 30),
  (102, 'C', 3, 20),
  (103, 'A', 1, 10),
  (104, 'B', 2, 30),
  (104, 'C', 1, 20);

CREATE TABLE refunds (
  order_id INTEGER NOT NULL REFERENCES orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO refunds VALUES
  (101, 10),
  (101, 5),
  (104, 20);

CREATE TABLE activity (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO activity VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 2, 'cancelled'),
  (104, 2, 'completed'),
  (105, 4, 'cancelled');

CREATE TABLE inbox (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER,
  status TEXT NOT NULL
);
INSERT INTO inbox VALUES
  (901, 1, 'completed'),
  (902, 9, 'completed'),
  (903, NULL, 'cancelled');

CREATE TABLE blocked (
  customer_id INTEGER
);
INSERT INTO blocked VALUES
  (2),
  (NULL);

CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Alice', 'Engineering', 120000),
  (2, 'Bob', 'Engineering', 90000),
  (3, 'Charlie', 'Finance', 100000),
  (4, 'David', 'Finance', 80000);

CREATE TABLE reps (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO reps VALUES
  (1, 'Alice'),
  (2, 'Bob');

CREATE TABLE regions (
  region TEXT PRIMARY KEY
);
INSERT INTO regions VALUES
  ('East'),
  ('West'),
  ('South');

CREATE TABLE products (
  product TEXT PRIMARY KEY
);
INSERT INTO products VALUES
  ('A'),
  ('B');

CREATE TABLE markets (
  region TEXT PRIMARY KEY
);
INSERT INTO markets VALUES
  ('Korea'),
  ('US'),
  ('Europe');

CREATE TABLE shop_customers (
  customer_id INTEGER PRIMARY KEY,
  customer_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO shop_customers VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Charlie', 1),
  (4, 'David', 0);

CREATE TABLE shop_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES shop_customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO shop_orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 2, 'completed'),
  (104, 2, 'cancelled'),
  (105, 4, 'completed');

CREATE TABLE shop_items (
  order_id INTEGER NOT NULL REFERENCES shop_orders(order_id),
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL
);
INSERT INTO shop_items VALUES
  (101, 2, 20),
  (101, 1, 10),
  (102, 3, 30),
  (103, 2, 40),
  (105, 5, 20);

CREATE TABLE shop_refunds (
  order_id INTEGER NOT NULL REFERENCES shop_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO shop_refunds VALUES
  (101, 10),
  (101, 5),
  (103, 20);

CREATE TABLE users (
  user_id INTEGER PRIMARY KEY,
  user_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO users VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Charlie', 1),
  (4, 'David', 1),
  (5, 'Emma', 0);

CREATE TABLE subscriptions (
  subscription_id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(user_id),
  status TEXT NOT NULL
);
INSERT INTO subscriptions VALUES
  (201, 1, 'active'),
  (202, 1, 'active'),
  (203, 2, 'active'),
  (204, 3, 'cancelled'),
  (205, 4, 'active'),
  (206, 5, 'active');

CREATE TABLE subscription_items (
  subscription_id INTEGER NOT NULL REFERENCES subscriptions(subscription_id),
  service TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  monthly_price INTEGER NOT NULL
);
INSERT INTO subscription_items VALUES
  (201, 'Storage', 2, 20),
  (201, 'API', 1, 30),
  (202, 'Compute', 3, 20),
  (203, 'Storage', 2, 25),
  (203, 'API', 2, 15),
  (205, 'Compute', 1, 40),
  (205, 'Storage', 2, 10),
  (206, 'API', 5, 20);

CREATE TABLE credits (
  subscription_id INTEGER NOT NULL REFERENCES subscriptions(subscription_id),
  credit_amount INTEGER NOT NULL
);
INSERT INTO credits VALUES
  (201, 10),
  (201, 5),
  (203, 20),
  (203, 5),
  (206, 10);

CREATE TABLE accounts (
  account_id INTEGER PRIMARY KEY,
  account_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO accounts VALUES
  (1, 'Alpha', 1),
  (2, 'Beta', 1),
  (3, 'Gamma', 1),
  (4, 'Delta', 0);

CREATE TABLE projects (
  project_id INTEGER PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES accounts(account_id),
  status TEXT NOT NULL
);
INSERT INTO projects VALUES
  (301, 1, 'completed'),
  (302, 1, 'completed'),
  (303, 2, 'completed'),
  (304, 2, 'ongoing'),
  (305, 3, 'completed'),
  (306, 4, 'completed');

CREATE TABLE work_logs (
  project_id INTEGER NOT NULL REFERENCES projects(project_id),
  hours INTEGER NOT NULL,
  hourly_rate INTEGER NOT NULL
);
INSERT INTO work_logs VALUES
  (301, 10, 100),
  (301, 5, 120),
  (302, 8, 100),
  (303, 4, 150),
  (303, 6, 100),
  (305, 5, 80),
  (306, 10, 100);

CREATE TABLE discounts (
  project_id INTEGER NOT NULL REFERENCES projects(project_id),
  discount_amount INTEGER NOT NULL
);
INSERT INTO discounts VALUES
  (301, 100),
  (301, 50),
  (303, 200),
  (305, 50),
  (305, 20);

COMMIT;
</code></pre>
</details>

### 입력 표 확인

`SELECT * FROM orders;`를 실행하면 주문 네 건이 나옵니다. `activity`에는 취소 주문이 한 건 더 있습니다. 종합 A의 `shop_orders`는 별도 사례입니다. 구독 상태는 `'active'`, 주문과 프로젝트의 완료 상태는 `'completed'`입니다. 고객이나 계정이 활성이면 `active = 1`입니다.

| 표 | 한 행의 의미 | 행 수 |
| --- | --- | ---: |
| `customers` | 고객 | 4 |
| `orders` | 주문 | 4 |
| `order_items` | 주문 품목 | 6 |
| `refunds` | 환불 건 | 3 |
| `activity` | 취소 기록을 추가한 주문 사례 | 5 |
| `inbox` | 검증 전 주문 | 3 |
| `blocked` | 차단 목록 항목 | 2 |
| `employees` | 직원 | 4 |
| `reps` | 지역 담당자 | 2 |
| `regions` | 담당 지역 | 3 |
| `products` | 계획 대상 제품 | 2 |
| `markets` | 판매 지역 | 3 |
| `shop_customers` | 종합 A 고객 | 4 |
| `shop_orders` | 종합 A 주문 | 5 |
| `shop_items` | 종합 A 주문 품목 | 5 |
| `shop_refunds` | 종합 A 환불 건 | 3 |
| `users` | 서비스 사용자 | 5 |
| `subscriptions` | 구독 | 6 |
| `subscription_items` | 구독에 포함된 서비스 | 8 |
| `credits` | 크레딧 지급 건 | 5 |
| `accounts` | 고객사 | 4 |
| `projects` | 프로젝트 | 6 |
| `work_logs` | 작업 기록 | 7 |
| `discounts` | 할인 건 | 5 |

## 연습 문제

각 CTE에서 한 행의 의미, 키, 예상 행 수를 적으세요. 정답을 보기 전에 직접 실행해 보고, 종합 문제는 `steps.sql`에서 각 단계의 결과를 대조하세요. 19번의 `trial`은 문제에서 제시한 세 값으로 직접 만듭니다.

### 문제 1 · `orders`, `order_items`

품목을 주문별로 집계하는 CTE를 작성하세요. 완료 주문의 번호, 총수량, 주문액을 주문액이 큰 순으로 출력하세요. [풀이 5쪽](/courses/practical-sql/week-04/#ko-page-5)

### 문제 2 · `orders`, `order_items`, `refunds`

품목과 환불을 각각 CTE로 집계하세요. 완료 주문의 번호, 주문액, 환불액, 순매출을 주문액 내림차순으로 구하세요. 환불이 없으면 0으로 봅니다. [풀이 8쪽](/courses/practical-sql/week-04/#ko-page-8)

### 문제 3 · `customers`, `activity`

완료 주문이 한 건이라도 있는 고객의 번호와 이름을 한 번씩 출력하세요. EXISTS를 사용하세요. [풀이 12쪽](/courses/practical-sql/week-04/#ko-page-12)

### 문제 4 · `customers`, `activity`

주문한 적이 없거나 취소만 한 고객의 번호와 이름을 구하세요. [풀이 14쪽](/courses/practical-sql/week-04/#ko-page-14)

### 문제 5 · `inbox`, `customers`

가져온 주문 중 등록 고객과 연결할 수 없는 행의 모든 열을 출력하세요. 고객 번호가 빈 주문도 포함하세요. [풀이 15쪽](/courses/practical-sql/week-04/#ko-page-15)

### 문제 6 · `customers`, `blocked`

명시적으로 차단된 고객만 제외하세요. 차단 목록의 빈 번호는 무시하고 남은 고객의 번호와 이름을 출력하세요. [풀이 18쪽](/courses/practical-sql/week-04/#ko-page-18)

### 문제 7 · `employees`

David를 포함한 네 명의 평균 연봉을 넘는 직원의 이름과 연봉을 구하세요. WHERE 안에 스칼라 서브쿼리를 사용하세요. [풀이 20쪽](/courses/practical-sql/week-04/#ko-page-20)

### 문제 8 · `employees`

자기 부서 평균보다 연봉이 높은 직원의 이름, 부서, 연봉을 상관 서브쿼리로 구하세요. [풀이 22쪽](/courses/practical-sql/week-04/#ko-page-22)

### 문제 9 · `employees`

부서 평균을 CTE로 구하고, 그 평균을 넘는 직원의 이름, 부서, 연봉과 비교에 쓴 평균을 출력하세요. [풀이 23쪽](/courses/practical-sql/week-04/#ko-page-23)

### 문제 10 · `reps`, `regions`

담당자별로 모든 지역을 한 번씩 배정하세요. 담당자 번호, 이름, 지역을 번호순, 지역명순으로 출력하세요. [풀이 26쪽](/courses/practical-sql/week-04/#ko-page-26)

### 문제 11 · `employees`

모든 직원의 이름, 연봉, 전체 평균과 차이(연봉에서 평균을 뺀 값)를 출력하세요. 평균은 한 행짜리 CTE로 만드세요. [풀이 27쪽](/courses/practical-sql/week-04/#ko-page-27)

### 문제 12 · `products`, `markets`

제품 A와 B를 각각 Korea, US, Europe에 배정하는 판매계획을 만드세요. 제품과 지역의 조합을 빠짐없이 제품명순, 지역명순으로 출력하세요. [풀이 28쪽](/courses/practical-sql/week-04/#ko-page-28)

### 종합 A1 · `shop_customers`, `shop_orders`, `shop_items`, `shop_refunds`

활성 고객의 완료 주문별로 고객명, 주문 번호, 주문액, 환불액, 순매출을 구하세요. 품목별 수량과 단가를 곱해 합산하고, 환불이 없으면 0으로 계산하세요. [풀이 34쪽](/courses/practical-sql/week-04/#ko-page-34)

### 종합 A2 · `shop_customers`, `shop_orders`, `shop_items`, `shop_refunds`

완료 주문이 있는 활성 고객 중 순매출이 대상 고객 평균보다 큰 사람만 출력하세요. 고객명, 완료 주문 수, 총주문액, 총환불액, 순매출을 순매출 내림차순으로 구하세요. [풀이 37쪽](/courses/practical-sql/week-04/#ko-page-37)

### 종합 B1 · `users`, `subscriptions`, `subscription_items`, `credits`

활성 사용자의 활성 구독마다 사용자명, 구독 번호, 월 요금, 크레딧과 월 순매출을 구하세요. 요금은 수량과 월 단가의 곱을 합산하고 크레딧이 없으면 0을 쓰세요. [풀이 43쪽](/courses/practical-sql/week-04/#ko-page-43)

### 종합 B2 · `users`, `subscriptions`, `subscription_items`, `credits`

활성 구독이 있는 활성 사용자 중 월 순매출이 대상 평균을 넘는 사용자만 구하세요. 이름, 활성 구독 수, 월 총매출, 크레딧 합계와 월 순매출을 월 순매출 내림차순으로 출력하세요. [풀이 46쪽](/courses/practical-sql/week-04/#ko-page-46)

### 종합 C1 · `accounts`, `projects`, `work_logs`, `discounts`

활성 고객사의 완료 프로젝트별로 고객사명, 프로젝트 번호, 작업 매출, 할인액, 순매출을 구하세요. 작업별 시간과 단가의 곱을 합산하고 할인이 없으면 0으로 표시하세요. [풀이 50쪽](/courses/practical-sql/week-04/#ko-page-50)

### 종합 C2 · `accounts`, `projects`, `work_logs`, `discounts`

완료 프로젝트가 있는 활성 고객사 중 순매출이 대상 평균 이상인 곳만 출력하세요. 고객사명, 완료 프로젝트 수, 총작업 매출, 총할인액과 순매출을 순매출 내림차순으로 구하세요. [풀이 53쪽](/courses/practical-sql/week-04/#ko-page-53)

### 문제 19 · `trial`

A, B, C의 순매출이 각각 80, 100, 120입니다. 각 행에 평균 초과 여부와 평균 이상 여부를 1 또는 0으로 표시하세요. [풀이 55쪽](/courses/practical-sql/week-04/#ko-page-55)
