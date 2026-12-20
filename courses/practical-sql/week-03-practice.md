---
layout: "course-resource"
title: "Week 3 · SQLite exercises"
title_ko: "3주차 · SQLite 실습 문제"
description: "Join customers, orders, items and refunds in SQLite. Check for missing rows and repeated totals."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-03-practice/"
---

## Getting started

[Download the SQLite exercises](/assets/courses/practical-sql/week-03-code.zip) · [Lecture and solutions](/courses/practical-sql/week-03/) · [Both PDFs and exercises](/assets/courses/practical-sql/week-03-materials.zip)

- In a browser, copy the setup SQL below into [SQLite Fiddle](https://sqlite.org/fiddle/) and run it once on a blank database. Clear the input area and run your own queries in the same tab.
- To work locally, unzip the files and open `week-03.db` in SQLite. It already contains the data. Write your queries in `exercises.sql` and check the results in `solutions.sql`.

<details>
<summary>Show setup SQL</summary>
<pre><code>-- Practical SQL, Week 3. Run once in a new, empty SQLite database.
PRAGMA foreign_keys = ON;
BEGIN;

CREATE TABLE intro_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  country TEXT NOT NULL
);
INSERT INTO intro_customers VALUES
  (1, 'Alice', 'US'),
  (2, 'Bob', 'Korea'),
  (3, 'Charlie', 'US'),
  (4, 'David', 'Japan');

CREATE TABLE intro_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES intro_customers(customer_id),
  product TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO intro_orders VALUES
  (101, 1, 'Laptop', 1500),
  (102, 1, 'Mouse', 50),
  (103, 2, 'Monitor', 400),
  (104, 3, 'Keyboard', 100),
  (105, 2, 'Laptop', 1400);

CREATE TABLE departments (
  department_id INTEGER PRIMARY KEY,
  department_name TEXT NOT NULL
);
INSERT INTO departments VALUES
  (10, 'Engineering'),
  (20, 'Finance'),
  (30, 'Sales');

CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department_id INTEGER NOT NULL REFERENCES departments(department_id),
  salary INTEGER NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Alice', 10, 120000),
  (2, 'Bob', 20, 90000),
  (3, 'Charlie', 10, 110000),
  (4, 'David', 30, 80000),
  (5, 'Eve', 20, 130000);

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
  amount INTEGER NOT NULL
);
INSERT INTO orders VALUES
  (101, 1, 500),
  (102, 1, 300),
  (103, 2, 1000),
  (104, 3, 200);

CREATE TABLE users (
  user_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO users VALUES
  (1, 'Anna'),
  (2, 'Brian'),
  (3, 'Chris'),
  (4, 'Diana'),
  (5, 'Eric');

CREATE TABLE payments (
  payment_id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(user_id),
  amount INTEGER NOT NULL
);
INSERT INTO payments VALUES
  (201, 1, 100),
  (202, 1, 250),
  (203, 2, 400),
  (204, 4, 150),
  (205, 4, 200),
  (206, 4, 50);

CREATE TABLE products (
  product_id INTEGER PRIMARY KEY,
  product_name TEXT NOT NULL
);
INSERT INTO products VALUES
  (1, 'Laptop'),
  (2, 'Mouse'),
  (3, 'Keyboard'),
  (4, 'Monitor');

CREATE TABLE sales (
  sale_id INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(product_id),
  quantity INTEGER NOT NULL
);
INSERT INTO sales VALUES
  (301, 1, 2),
  (302, 1, 1),
  (303, 2, 5),
  (304, 4, 2),
  (305, 4, 3);

CREATE TABLE installments (
  payment_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO installments VALUES
  (1, 101, 100),
  (2, 101, 50),
  (3, 102, 200),
  (4, 103, 300),
  (5, 103, 100);

CREATE TABLE demo_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO demo_customers VALUES
  (1, 'Alice'),
  (2, 'Bob'),
  (3, 'Charlie');

CREATE TABLE demo_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES demo_customers(customer_id),
  amount INTEGER NOT NULL
);
INSERT INTO demo_orders VALUES
  (201, 1, 500),
  (202, 1, 300),
  (203, 2, 700),
  (204, 3, 400);

CREATE TABLE demo_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES demo_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO demo_refunds VALUES
  (1, 201, 50),
  (2, 201, 30),
  (3, 202, 100),
  (4, 203, 40),
  (5, 203, 20);

CREATE TABLE a_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  country TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO a_customers VALUES
  (1, 'Alice', 'US', 1),
  (2, 'Bob', 'Korea', 1),
  (3, 'Charlie', 'US', 1),
  (4, 'David', 'Japan', 1),
  (5, 'Eve', 'US', 0),
  (6, 'Frank', 'Korea', 1);

CREATE TABLE a_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES a_customers(customer_id),
  status TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO a_orders VALUES
  (101, 1, 'completed', 600),
  (102, 1, 'completed', 300),
  (103, 1, 'cancelled', 1000),
  (104, 2, 'completed', 1200),
  (105, 2, 'completed', 200),
  (106, 3, 'cancelled', 500),
  (107, 5, 'completed', 2000),
  (108, 6, 'completed', 400),
  (109, 6, 'completed', 700),
  (110, 6, 'cancelled', 900);

CREATE TABLE a_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES a_orders(order_id),
  refund_amount INTEGER NOT NULL,
  UNIQUE (order_id)
);
INSERT INTO a_refunds VALUES
  (501, 101, 100),
  (502, 104, 200),
  (503, 107, 500),
  (504, 109, 50);

CREATE TABLE b_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO b_customers VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Charlie', 1),
  (4, 'David', 1);

CREATE TABLE b_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES b_customers(customer_id),
  status TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO b_orders VALUES
  (101, 1, 'completed', 600),
  (102, 1, 'completed', 400),
  (103, 2, 'completed', 1200),
  (104, 2, 'cancelled', 500),
  (105, 3, 'completed', 700),
  (106, 3, 'completed', 300);

CREATE TABLE b_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES b_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO b_refunds VALUES
  (501, 101, 100),
  (502, 101, 50),
  (503, 103, 200),
  (504, 105, 100),
  (505, 105, 50),
  (506, 105, 25);

CREATE TABLE c_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  country TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO c_customers VALUES
  (1, 'Alice', 'US', 1),
  (2, 'Bob', 'Korea', 1),
  (3, 'Charlie', 'US', 1),
  (4, 'David', 'Japan', 1),
  (5, 'Eve', 'Korea', 0),
  (6, 'Frank', 'US', 1);

CREATE TABLE c_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES c_customers(customer_id),
  status TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO c_orders VALUES
  (101, 1, 'completed', 700),
  (102, 1, 'completed', 500),
  (103, 1, 'cancelled', 900),
  (104, 2, 'completed', 1500),
  (105, 2, 'completed', 300),
  (106, 3, 'cancelled', 800),
  (107, 5, 'completed', 2000),
  (108, 6, 'completed', 400),
  (109, 6, 'completed', 700),
  (110, 6, 'completed', 300);

CREATE TABLE c_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES c_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO c_refunds VALUES
  (501, 101, 100),
  (502, 101, 50),
  (503, 104, 200),
  (504, 104, 100),
  (505, 105, 50),
  (506, 109, 100),
  (507, 109, 25);

CREATE TABLE d_customers (
  customer_id INTEGER PRIMARY KEY,
  customer_name TEXT NOT NULL,
  region TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO d_customers VALUES
  (1, 'Alpha Corp', 'US', 1),
  (2, 'Beta Labs', 'Korea', 1),
  (3, 'Gamma Inc', 'US', 1),
  (4, 'Delta Systems', 'Japan', 1),
  (5, 'Echo AI', 'Korea', 0),
  (6, 'Foxtrot Tech', 'US', 1);

CREATE TABLE d_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES d_customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO d_orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 1, 'cancelled'),
  (104, 2, 'completed'),
  (105, 2, 'completed'),
  (106, 3, 'cancelled'),
  (107, 5, 'completed'),
  (108, 6, 'completed'),
  (109, 6, 'completed'),
  (110, 6, 'completed');

CREATE TABLE d_items (
  item_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES d_orders(order_id),
  product TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL
);
INSERT INTO d_items VALUES
  (1001, 101, 'Server', 2, 500),
  (1002, 101, 'License', 5, 100),
  (1003, 102, 'Support', 1, 400),
  (1004, 103, 'Server', 1, 800),
  (1005, 104, 'Server', 3, 500),
  (1006, 104, 'License', 2, 100),
  (1007, 105, 'Support', 2, 300),
  (1008, 107, 'Server', 4, 500),
  (1009, 108, 'License', 3, 100),
  (1010, 109, 'Server', 1, 500),
  (1011, 109, 'Support', 1, 300),
  (1012, 110, 'License', 10, 100);

CREATE TABLE d_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES d_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO d_refunds VALUES
  (501, 101, 100),
  (502, 101, 50),
  (503, 104, 200),
  (504, 104, 100),
  (505, 105, 50),
  (506, 109, 100),
  (507, 109, 25),
  (508, 109, 25);

CREATE TABLE net_customers (
  customer_id INTEGER PRIMARY KEY,
  customer_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO net_customers VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Chris', 1),
  (4, 'David', 0);

CREATE TABLE net_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES net_customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO net_orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 1, 'cancelled'),
  (104, 2, 'completed'),
  (105, 4, 'completed');

CREATE TABLE net_items (
  order_id INTEGER NOT NULL REFERENCES net_orders(order_id),
  product TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL,
  PRIMARY KEY (order_id, product)
);
INSERT INTO net_items VALUES
  (101, 'A', 2, 10),
  (101, 'B', 1, 20),
  (102, 'C', 3, 5),
  (104, 'A', 1, 10),
  (104, 'B', 2, 20),
  (104, 'C', 1, 30),
  (105, 'A', 5, 10);

CREATE TABLE net_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES net_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO net_refunds VALUES
  (1, 101, 5),
  (2, 101, 3),
  (3, 104, 10);

COMMIT;
</code></pre>
</details>

### Checking the input

Run `SELECT * FROM customers;` to see four customers. Use the tables listed for each question. Order 101 in `a_orders` and order 101 in `b_orders` belong to separate cases. Active customers have `active = 1` and completed orders have `status = 'completed'`.

| Table | One row represents | Rows |
| --- | --- | ---: |
| `intro_customers` | One customer | 4 |
| `intro_orders` | One order | 5 |
| `departments` | One department | 3 |
| `employees` | One employee | 5 |
| `customers` | One customer | 4 |
| `orders` | One order | 4 |
| `users` | One user | 5 |
| `payments` | One user payment | 6 |
| `products` | One product | 4 |
| `sales` | One sale | 5 |
| `installments` | One installment | 5 |
| `demo_customers` | One customer | 3 |
| `demo_orders` | One order | 4 |
| `demo_refunds` | One refund | 5 |
| `a_customers` | One customer | 6 |
| `a_orders` | One order | 10 |
| `a_refunds` | One refund | 4 |
| `b_customers` | One customer | 4 |
| `b_orders` | One order | 6 |
| `b_refunds` | One refund | 6 |
| `c_customers` | One customer | 6 |
| `c_orders` | One order | 10 |
| `c_refunds` | One refund | 7 |
| `d_customers` | One customer | 6 |
| `d_orders` | One order | 10 |
| `d_items` | One order line | 12 |
| `d_refunds` | One refund | 8 |
| `net_customers` | One customer | 4 |
| `net_orders` | One order | 5 |
| `net_items` | One order line | 7 |
| `net_refunds` | One refund | 3 |

## Exercises

Predict the meaning and number of output rows before writing each query. The order can vary unless the question requires sorting. Check the row count at each step. For one customer, reconcile the order IDs and amounts to the original records.

### Problem 1 · `employees`, `departments`

List employee names, department names and salaries by employee ID. [Solution on page 5](/courses/practical-sql/week-03/#en-page-5)

### Problem 2 · `employees`, `departments`

Show names, departments and salaries of Engineering employees earning at least 100,000, highest salary first. [Solution on page 6](/courses/practical-sql/week-03/#en-page-6)

### Problem 3 · `customers`, `orders`

Show every customer’s name and order total. Use NULL for customers without orders. [Solution on page 10](/courses/practical-sql/week-03/#en-page-10)

### Problem 4 · `customers`, `orders`

Show each customer’s name, order count and total. With no orders, report 0 orders and a NULL total. [Solution on page 11](/courses/practical-sql/week-03/#en-page-11)

### Problem 5 · `customers`, `orders`

List only orders above 500, showing customer name, order ID and amount. [Solution on page 14](/courses/practical-sql/week-03/#en-page-14)

### Problem 6 · `customers`, `orders`

Show every customer’s name. Attach only orders over 500 and show NULL for order ID and amount if none qualify. [Solution on page 15](/courses/practical-sql/week-03/#en-page-15)

### Problem 7 · `users`, `payments`

Show name, payment count and total for every user. Show 0 and NULL for users with no payments. [Solution on page 17](/courses/practical-sql/week-03/#en-page-17)

### Problem 8 · `products`, `sales`

Show name, sale count and units sold for each product. Include unsold products with 0 and NULL. [Solution on page 19](/courses/practical-sql/week-03/#en-page-19)

### Problem 9 · `installments`

Show each order ID and its total payment, one row per order with payments. [Solution on page 20](/courses/practical-sql/week-03/#en-page-20)

### Problem 10 · `demo_refunds`

List each order with a refund, showing the order ID and total refunded. [Solution on page 23](/courses/practical-sql/week-03/#en-page-23)

### Problem 11 · `demo_orders`, `demo_refunds`

List every order ID, amount and refund total. Show NULL for missing refunds. [Solution on page 24](/courses/practical-sql/week-03/#en-page-24)

### Problem 12 · `demo_customers`, `demo_orders`, `demo_refunds`

Report name, order count, order value and refunds per customer. Include customers without refunds and show NULL for their refunds. [Solution on page 26](/courses/practical-sql/week-03/#en-page-26)

### Case A1 · `a_customers`, `a_orders`, `a_refunds`

Report name, completed order count, completed order value and refunds on those orders for all active customers. Use 0 for missing counts and NULL for missing amounts. Each order has at most one refund. [Solution on page 31](/courses/practical-sql/week-03/#en-page-31)

### Case A2 · `a_customers`, `a_orders`, `a_refunds`

Return the same columns for customers in A1 whose completed orders total at least 1,000. Sort by the total before refunds, highest first. [Solution on page 32](/courses/practical-sql/week-03/#en-page-32)

### Case B · `b_customers`, `b_orders`, `b_refunds`

An order can have multiple refunds. Show all active customers’ names, completed order counts and values, and related refunds. Use 0 for missing counts and NULL for missing amounts. Sort by descending order total, then customer ID. [Solution on page 36](/courses/practical-sql/week-03/#en-page-36)

### Case C · `c_customers`, `c_orders`, `c_refunds`

Show name, country, completed order count, completed order value and related refunds for every active customer. Ignore cancellations. Use 0 for missing counts and NULL for missing amounts. Sort by descending order total, then customer ID. [Solution on page 41](/courses/practical-sql/week-03/#en-page-41)

### Case D · `d_customers`, `d_orders`, `d_items`, `d_refunds`

For every active customer report name, region, completed order count, units sold, gross revenue and refunds on completed orders. Revenue per item is quantity times unit price. An order can have many items and refunds. Show 0 orders and NULL for missing units and amounts. Sort by descending gross revenue, then customer ID. [Solution on page 50](/courses/practical-sql/week-03/#en-page-50)

### Review · `net_customers`, `net_orders`, `net_items`, `net_refunds`

For every active customer show name, completed order count, units, gross revenue, refunds and net revenue on completed orders. Add quantity times price across items, then subtract refunds to get net revenue. Include customers without completed orders. Show zeros for all missing numbers and sort by descending net revenue. [Solution on page 56](/courses/practical-sql/week-03/#en-page-56)

<!-- ko -->

## 실습 준비

[SQLite 실습 파일 내려받기](/assets/courses/practical-sql/week-03-code.zip) · [강의와 해설](/courses/practical-sql/week-03/) · [한·영 PDF와 실습 파일](/assets/courses/practical-sql/week-03-materials.zip)

- 브라우저에서 풀려면 [SQLite Fiddle](https://sqlite.org/fiddle/)의 빈 데이터베이스에 아래 준비 코드를 복사해 한 번 실행합니다. 입력창의 코드를 지운 뒤 같은 탭에서 문제별 쿼리를 실행합니다.
- 컴퓨터에서 풀려면 압축을 풀고 SQLite에서 `week-03.db`를 엽니다. 이 파일에는 데이터가 이미 들어 있습니다. `exercises.sql`에 답을 작성하고 `solutions.sql`에서 결과를 확인합니다.

<details>
<summary>준비 코드 펼치기</summary>
<pre><code>-- Practical SQL, Week 3. Run once in a new, empty SQLite database.
PRAGMA foreign_keys = ON;
BEGIN;

CREATE TABLE intro_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  country TEXT NOT NULL
);
INSERT INTO intro_customers VALUES
  (1, 'Alice', 'US'),
  (2, 'Bob', 'Korea'),
  (3, 'Charlie', 'US'),
  (4, 'David', 'Japan');

CREATE TABLE intro_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES intro_customers(customer_id),
  product TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO intro_orders VALUES
  (101, 1, 'Laptop', 1500),
  (102, 1, 'Mouse', 50),
  (103, 2, 'Monitor', 400),
  (104, 3, 'Keyboard', 100),
  (105, 2, 'Laptop', 1400);

CREATE TABLE departments (
  department_id INTEGER PRIMARY KEY,
  department_name TEXT NOT NULL
);
INSERT INTO departments VALUES
  (10, 'Engineering'),
  (20, 'Finance'),
  (30, 'Sales');

CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department_id INTEGER NOT NULL REFERENCES departments(department_id),
  salary INTEGER NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Alice', 10, 120000),
  (2, 'Bob', 20, 90000),
  (3, 'Charlie', 10, 110000),
  (4, 'David', 30, 80000),
  (5, 'Eve', 20, 130000);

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
  amount INTEGER NOT NULL
);
INSERT INTO orders VALUES
  (101, 1, 500),
  (102, 1, 300),
  (103, 2, 1000),
  (104, 3, 200);

CREATE TABLE users (
  user_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO users VALUES
  (1, 'Anna'),
  (2, 'Brian'),
  (3, 'Chris'),
  (4, 'Diana'),
  (5, 'Eric');

CREATE TABLE payments (
  payment_id INTEGER PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(user_id),
  amount INTEGER NOT NULL
);
INSERT INTO payments VALUES
  (201, 1, 100),
  (202, 1, 250),
  (203, 2, 400),
  (204, 4, 150),
  (205, 4, 200),
  (206, 4, 50);

CREATE TABLE products (
  product_id INTEGER PRIMARY KEY,
  product_name TEXT NOT NULL
);
INSERT INTO products VALUES
  (1, 'Laptop'),
  (2, 'Mouse'),
  (3, 'Keyboard'),
  (4, 'Monitor');

CREATE TABLE sales (
  sale_id INTEGER PRIMARY KEY,
  product_id INTEGER NOT NULL REFERENCES products(product_id),
  quantity INTEGER NOT NULL
);
INSERT INTO sales VALUES
  (301, 1, 2),
  (302, 1, 1),
  (303, 2, 5),
  (304, 4, 2),
  (305, 4, 3);

CREATE TABLE installments (
  payment_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO installments VALUES
  (1, 101, 100),
  (2, 101, 50),
  (3, 102, 200),
  (4, 103, 300),
  (5, 103, 100);

CREATE TABLE demo_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL
);
INSERT INTO demo_customers VALUES
  (1, 'Alice'),
  (2, 'Bob'),
  (3, 'Charlie');

CREATE TABLE demo_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES demo_customers(customer_id),
  amount INTEGER NOT NULL
);
INSERT INTO demo_orders VALUES
  (201, 1, 500),
  (202, 1, 300),
  (203, 2, 700),
  (204, 3, 400);

CREATE TABLE demo_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES demo_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO demo_refunds VALUES
  (1, 201, 50),
  (2, 201, 30),
  (3, 202, 100),
  (4, 203, 40),
  (5, 203, 20);

CREATE TABLE a_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  country TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO a_customers VALUES
  (1, 'Alice', 'US', 1),
  (2, 'Bob', 'Korea', 1),
  (3, 'Charlie', 'US', 1),
  (4, 'David', 'Japan', 1),
  (5, 'Eve', 'US', 0),
  (6, 'Frank', 'Korea', 1);

CREATE TABLE a_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES a_customers(customer_id),
  status TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO a_orders VALUES
  (101, 1, 'completed', 600),
  (102, 1, 'completed', 300),
  (103, 1, 'cancelled', 1000),
  (104, 2, 'completed', 1200),
  (105, 2, 'completed', 200),
  (106, 3, 'cancelled', 500),
  (107, 5, 'completed', 2000),
  (108, 6, 'completed', 400),
  (109, 6, 'completed', 700),
  (110, 6, 'cancelled', 900);

CREATE TABLE a_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES a_orders(order_id),
  refund_amount INTEGER NOT NULL,
  UNIQUE (order_id)
);
INSERT INTO a_refunds VALUES
  (501, 101, 100),
  (502, 104, 200),
  (503, 107, 500),
  (504, 109, 50);

CREATE TABLE b_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO b_customers VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Charlie', 1),
  (4, 'David', 1);

CREATE TABLE b_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES b_customers(customer_id),
  status TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO b_orders VALUES
  (101, 1, 'completed', 600),
  (102, 1, 'completed', 400),
  (103, 2, 'completed', 1200),
  (104, 2, 'cancelled', 500),
  (105, 3, 'completed', 700),
  (106, 3, 'completed', 300);

CREATE TABLE b_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES b_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO b_refunds VALUES
  (501, 101, 100),
  (502, 101, 50),
  (503, 103, 200),
  (504, 105, 100),
  (505, 105, 50),
  (506, 105, 25);

CREATE TABLE c_customers (
  customer_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  country TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO c_customers VALUES
  (1, 'Alice', 'US', 1),
  (2, 'Bob', 'Korea', 1),
  (3, 'Charlie', 'US', 1),
  (4, 'David', 'Japan', 1),
  (5, 'Eve', 'Korea', 0),
  (6, 'Frank', 'US', 1);

CREATE TABLE c_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES c_customers(customer_id),
  status TEXT NOT NULL,
  amount INTEGER NOT NULL
);
INSERT INTO c_orders VALUES
  (101, 1, 'completed', 700),
  (102, 1, 'completed', 500),
  (103, 1, 'cancelled', 900),
  (104, 2, 'completed', 1500),
  (105, 2, 'completed', 300),
  (106, 3, 'cancelled', 800),
  (107, 5, 'completed', 2000),
  (108, 6, 'completed', 400),
  (109, 6, 'completed', 700),
  (110, 6, 'completed', 300);

CREATE TABLE c_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES c_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO c_refunds VALUES
  (501, 101, 100),
  (502, 101, 50),
  (503, 104, 200),
  (504, 104, 100),
  (505, 105, 50),
  (506, 109, 100),
  (507, 109, 25);

CREATE TABLE d_customers (
  customer_id INTEGER PRIMARY KEY,
  customer_name TEXT NOT NULL,
  region TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO d_customers VALUES
  (1, 'Alpha Corp', 'US', 1),
  (2, 'Beta Labs', 'Korea', 1),
  (3, 'Gamma Inc', 'US', 1),
  (4, 'Delta Systems', 'Japan', 1),
  (5, 'Echo AI', 'Korea', 0),
  (6, 'Foxtrot Tech', 'US', 1);

CREATE TABLE d_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES d_customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO d_orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 1, 'cancelled'),
  (104, 2, 'completed'),
  (105, 2, 'completed'),
  (106, 3, 'cancelled'),
  (107, 5, 'completed'),
  (108, 6, 'completed'),
  (109, 6, 'completed'),
  (110, 6, 'completed');

CREATE TABLE d_items (
  item_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES d_orders(order_id),
  product TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL
);
INSERT INTO d_items VALUES
  (1001, 101, 'Server', 2, 500),
  (1002, 101, 'License', 5, 100),
  (1003, 102, 'Support', 1, 400),
  (1004, 103, 'Server', 1, 800),
  (1005, 104, 'Server', 3, 500),
  (1006, 104, 'License', 2, 100),
  (1007, 105, 'Support', 2, 300),
  (1008, 107, 'Server', 4, 500),
  (1009, 108, 'License', 3, 100),
  (1010, 109, 'Server', 1, 500),
  (1011, 109, 'Support', 1, 300),
  (1012, 110, 'License', 10, 100);

CREATE TABLE d_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES d_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO d_refunds VALUES
  (501, 101, 100),
  (502, 101, 50),
  (503, 104, 200),
  (504, 104, 100),
  (505, 105, 50),
  (506, 109, 100),
  (507, 109, 25),
  (508, 109, 25);

CREATE TABLE net_customers (
  customer_id INTEGER PRIMARY KEY,
  customer_name TEXT NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO net_customers VALUES
  (1, 'Alice', 1),
  (2, 'Bob', 1),
  (3, 'Chris', 1),
  (4, 'David', 0);

CREATE TABLE net_orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES net_customers(customer_id),
  status TEXT NOT NULL
);
INSERT INTO net_orders VALUES
  (101, 1, 'completed'),
  (102, 1, 'completed'),
  (103, 1, 'cancelled'),
  (104, 2, 'completed'),
  (105, 4, 'completed');

CREATE TABLE net_items (
  order_id INTEGER NOT NULL REFERENCES net_orders(order_id),
  product TEXT NOT NULL,
  quantity INTEGER NOT NULL,
  unit_price INTEGER NOT NULL,
  PRIMARY KEY (order_id, product)
);
INSERT INTO net_items VALUES
  (101, 'A', 2, 10),
  (101, 'B', 1, 20),
  (102, 'C', 3, 5),
  (104, 'A', 1, 10),
  (104, 'B', 2, 20),
  (104, 'C', 1, 30),
  (105, 'A', 5, 10);

CREATE TABLE net_refunds (
  refund_id INTEGER PRIMARY KEY,
  order_id INTEGER NOT NULL REFERENCES net_orders(order_id),
  refund_amount INTEGER NOT NULL
);
INSERT INTO net_refunds VALUES
  (1, 101, 5),
  (2, 101, 3),
  (3, 104, 10);

COMMIT;
</code></pre>
</details>

### 입력 표 확인

`SELECT * FROM customers;`를 실행하면 고객 네 명이 나옵니다. 문제별로 지정된 표를 사용하세요. 예를 들어 `a_orders`와 `b_orders`의 101번은 서로 다른 사례의 주문입니다. `active = 1`은 활성 고객, `status = 'completed'`는 완료 주문입니다.

| 표 | 한 행의 의미 | 행 수 |
| --- | --- | ---: |
| `intro_customers` | 고객 한 명 | 4 |
| `intro_orders` | 주문 한 건 | 5 |
| `departments` | 부서 하나 | 3 |
| `employees` | 직원 한 명 | 5 |
| `customers` | 고객 한 명 | 4 |
| `orders` | 주문 한 건 | 4 |
| `users` | 사용자 한 명 | 5 |
| `payments` | 사용자 결제 한 건 | 6 |
| `products` | 제품 하나 | 4 |
| `sales` | 판매 한 건 | 5 |
| `installments` | 분할 결제 한 건 | 5 |
| `demo_customers` | 고객 한 명 | 3 |
| `demo_orders` | 주문 한 건 | 4 |
| `demo_refunds` | 환불 한 건 | 5 |
| `a_customers` | 고객 한 명 | 6 |
| `a_orders` | 주문 한 건 | 10 |
| `a_refunds` | 환불 한 건 | 4 |
| `b_customers` | 고객 한 명 | 4 |
| `b_orders` | 주문 한 건 | 6 |
| `b_refunds` | 환불 한 건 | 6 |
| `c_customers` | 고객 한 명 | 6 |
| `c_orders` | 주문 한 건 | 10 |
| `c_refunds` | 환불 한 건 | 7 |
| `d_customers` | 고객 한 명 | 6 |
| `d_orders` | 주문 한 건 | 10 |
| `d_items` | 주문 품목 한 줄 | 12 |
| `d_refunds` | 환불 한 건 | 8 |
| `net_customers` | 고객 한 명 | 4 |
| `net_orders` | 주문 한 건 | 5 |
| `net_items` | 주문 품목 한 줄 | 7 |
| `net_refunds` | 환불 한 건 | 3 |

## 연습 문제

쿼리를 작성하기 전에 결과 한 행의 의미와 예상 행 수를 적어 보세요. 정렬을 요구하지 않은 문제는 순서가 달라도 됩니다. 표를 연결할 때마다 행 수를 세고, 한 고객을 골라 주문 번호와 금액을 원본에서 직접 확인하세요.

### 문제 1 · `employees`, `departments`

직원 이름, 부서명, 연봉을 직원 번호순으로 출력하세요. [풀이 5쪽](/courses/practical-sql/week-03/#ko-page-5)

### 문제 2 · `employees`, `departments`

Engineering 소속으로 연봉이 100,000 이상인 직원의 이름, 부서명, 연봉을 연봉 내림차순으로 출력하세요. [풀이 6쪽](/courses/practical-sql/week-03/#ko-page-6)

### 문제 3 · `customers`, `orders`

모든 고객의 이름과 주문액 합계를 구하세요. 주문이 없는 고객의 합계는 NULL로 표시하세요. [풀이 10쪽](/courses/practical-sql/week-03/#ko-page-10)

### 문제 4 · `customers`, `orders`

모든 고객의 이름, 주문 횟수, 주문액 합계를 구하세요. 주문이 없으면 0건, 금액은 NULL입니다. [풀이 11쪽](/courses/practical-sql/week-03/#ko-page-11)

### 문제 5 · `customers`, `orders`

금액이 500을 초과한 주문만 고객 이름, 주문 번호, 금액과 함께 출력하세요. [풀이 14쪽](/courses/practical-sql/week-03/#ko-page-14)

### 문제 6 · `customers`, `orders`

모든 고객의 이름을 표시하되 500을 초과한 주문만 번호와 금액을 붙이세요. 해당 주문이 없으면 두 열은 NULL입니다. [풀이 15쪽](/courses/practical-sql/week-03/#ko-page-15)

### 문제 7 · `users`, `payments`

사용자별 이름, 결제 횟수, 총 결제액을 구하세요. 결제가 없는 사람은 0건과 NULL로 표시하세요. [풀이 17쪽](/courses/practical-sql/week-03/#ko-page-17)

### 문제 8 · `products`, `sales`

제품별 이름, 판매 기록 건수와 판매 수량 합계를 구하세요. 판매 기록이 없는 제품도 0건과 NULL로 표시하세요. [풀이 19쪽](/courses/practical-sql/week-03/#ko-page-19)

### 문제 9 · `installments`

결제 기록이 있는 주문마다 주문 번호와 총 결제액을 한 행으로 출력하세요. [풀이 20쪽](/courses/practical-sql/week-03/#ko-page-20)

### 문제 10 · `demo_refunds`

환불 기록이 있는 주문마다 주문 번호와 환불액 합계를 구하세요. [풀이 23쪽](/courses/practical-sql/week-03/#ko-page-23)

### 문제 11 · `demo_orders`, `demo_refunds`

모든 주문의 번호, 주문액, 총환불액을 구하세요. 환불이 없으면 환불액만 NULL입니다. [풀이 24쪽](/courses/practical-sql/week-03/#ko-page-24)

### 문제 12 · `demo_customers`, `demo_orders`, `demo_refunds`

고객별 이름, 주문 수, 주문액 합계와 환불액 합계를 구하세요. 환불이 없는 고객도 포함하고 환불액은 NULL로 두세요. [풀이 26쪽](/courses/practical-sql/week-03/#ko-page-26)

### 종합 A1 · `a_customers`, `a_orders`, `a_refunds`

활성 고객별로 이름, 완료 주문 수, 완료 주문액과 해당 주문의 환불액 합계를 구하세요. 완료 주문이 없는 고객도 0건으로 남기고 없는 금액은 NULL로 두세요. 이 사례에서는 주문당 환불이 최대 한 건입니다. [풀이 31쪽](/courses/practical-sql/week-03/#ko-page-31)

### 종합 A2 · `a_customers`, `a_orders`, `a_refunds`

A1의 고객 중 완료 주문액 합계가 1,000 이상인 고객만 같은 열로 출력하세요. 환불을 차감하기 전 금액이 큰 순서로 정렬하세요. [풀이 32쪽](/courses/practical-sql/week-03/#ko-page-32)

### 종합 B · `b_customers`, `b_orders`, `b_refunds`

한 주문에 환불이 여러 건일 수 있습니다. 모든 활성 고객의 이름, 완료 주문 수, 완료 주문액과 해당 환불액 합계를 구하세요. 없는 건수는 0, 금액은 NULL입니다. 완료 주문액 내림차순, 동점은 고객 번호순입니다. [풀이 36쪽](/courses/practical-sql/week-03/#ko-page-36)

### 종합 C · `c_customers`, `c_orders`, `c_refunds`

모든 활성 고객의 이름, 국가, 완료 주문 수, 완료 주문액과 해당 환불액 합계를 구하세요. 취소 주문은 제외하고 완료 주문이 없으면 0건, 없는 금액은 NULL입니다. 완료 주문액 내림차순, 동점은 고객 번호순입니다. [풀이 41쪽](/courses/practical-sql/week-03/#ko-page-41)

### 종합 D · `d_customers`, `d_orders`, `d_items`, `d_refunds`

활성 고객별로 고객명, 지역, 완료 주문 수, 총 판매 수량, 총매출, 총환불액을 구하세요. 완료 주문의 품목별 수량에 단가를 곱해 매출을 구합니다. 완료 주문이 없으면 0건, 없는 수량과 금액은 NULL입니다. 한 주문에 품목과 환불이 각각 여러 건일 수 있습니다. 총매출 내림차순, 동점은 고객 번호순입니다. [풀이 50쪽](/courses/practical-sql/week-03/#ko-page-50)

### 복습 · `net_customers`, `net_orders`, `net_items`, `net_refunds`

활성 고객의 완료 주문만 대상으로 고객명, 주문 수, 총수량, 총매출, 총환불액과 순매출을 구하세요. 품목별 수량에 단가를 곱해 합산한 총매출에서 환불액을 빼면 순매출입니다. 완료 주문이 없는 활성 고객을 포함하고 모든 빈 숫자는 0으로 표시하세요. 순매출이 높은 순으로 정렬하세요. [풀이 56쪽](/courses/practical-sql/week-03/#ko-page-56)
