---
layout: "course-resource"
title: "Week 2 · SQLite exercises"
title_ko: "2주차 · SQLite 실습 문제"
description: "Practice grouping, conditional aggregates and report checks with SQLite."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-02-practice/"
---

## Getting started

[Download the SQLite exercises](/assets/courses/practical-sql/week-02-code.zip) · [Lecture and solutions](/courses/practical-sql/week-02/) · [Both PDFs and exercises](/assets/courses/practical-sql/week-02-materials.zip)

- In a browser, copy the setup SQL below into [SQLite Fiddle](https://sqlite.org/fiddle/) and run it once on a blank database. Clear the input area and run your own queries in the same tab.
- To work locally, unzip the files and open `week-02.db` in SQLite. It already contains the data. Write your queries in `exercises.sql` and check the results in `solutions.sql`.

<details>
<summary>Show setup SQL</summary>
<pre><code>-- Practical SQL, Week 2. Run once in a new, empty SQLite database.
BEGIN;
CREATE TABLE employees (
  name TEXT NOT NULL, department TEXT NOT NULL, salary INTEGER,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO employees VALUES
  ('Alice','Engineering',120000,1),
  ('Bob','Engineering',90000,1),
  ('Charlie','Finance',110000,1),
  ('David','Finance',80000,0),
  ('Emma','Sales',70000,1),
  ('Frank','Sales',60000,1),
  ('Grace','Engineering',150000,1);

CREATE TABLE directory (employee TEXT, department TEXT NOT NULL);
INSERT INTO directory VALUES
  ('Alice','Engineering'), ('Bob','Engineering'), (NULL,'Engineering');

CREATE TABLE purchases (
  customer TEXT NOT NULL, department TEXT NOT NULL, product TEXT NOT NULL
);
INSERT INTO purchases VALUES
  ('A','Sales','Laptop'),
  ('A','Sales','Mouse'),
  ('B','Sales','Laptop'),
  ('C','Engineering','Laptop'),
  ('C','Engineering','Laptop');

CREATE TABLE purchases_plus (
  customer TEXT NOT NULL, department TEXT NOT NULL, product TEXT NOT NULL
);
INSERT INTO purchases_plus SELECT * FROM purchases;
INSERT INTO purchases_plus VALUES ('D','Engineering','Mouse'), ('E','Sales','Mouse');

CREATE VIEW staff AS
  SELECT name, department, salary, active FROM employees
  WHERE name IN ('Alice','Bob','Charlie','David','Emma');

CREATE TABLE payroll (
  name TEXT NOT NULL, department TEXT NOT NULL, salary INTEGER NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO payroll VALUES
  ('Alice','Engineering',120000,1),
  ('Bob','Engineering',90000,1),
  ('Grace','Engineering',150000,0),
  ('Charlie','Finance',110000,1),
  ('David','Finance',80000,0),
  ('Emma','Sales',70000,1),
  ('Frank','Sales',105000,1);

CREATE TABLE roster (
  employee_id INTEGER PRIMARY KEY, name TEXT NOT NULL, department TEXT NOT NULL,
  salary INTEGER NOT NULL, active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO roster VALUES
  (1,'Alice','Engineering',120000,1),
  (2,'Bob','Engineering',90000,1),
  (3,'Chris','Engineering',150000,0),
  (4,'David','Finance',115000,1),
  (5,'Emma','Finance',95000,1),
  (6,'Frank','Finance',80000,0),
  (7,'Grace','Sales',105000,1),
  (8,'Henry','Sales',75000,1),
  (9,'Irene','Sales',65000,1);

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY, customer TEXT NOT NULL, category TEXT NOT NULL,
  product TEXT NOT NULL, amount INTEGER NOT NULL,
  completed INTEGER NOT NULL CHECK (completed IN (0, 1))
);
INSERT INTO orders VALUES
  (1,'A','Electronics','Laptop',1500,1),
  (2,'A','Electronics','Mouse',50,1),
  (3,'B','Electronics','Laptop',1400,1),
  (4,'B','Electronics','Mouse',60,0),
  (5,'C','Furniture','Desk',700,1),
  (6,'C','Furniture','Chair',300,1),
  (7,'D','Furniture','Desk',650,1),
  (8,'D','Furniture','Chair',250,0),
  (9,'E','Electronics','Laptop',1600,1),
  (10,'A','Electronics','Laptop',1450,1);

CREATE TABLE projects (
  project_id INTEGER PRIMARY KEY, team TEXT NOT NULL,
  status TEXT NOT NULL, budget INTEGER NOT NULL, priority TEXT NOT NULL
);
INSERT INTO projects VALUES
  (1,'AI','completed',500000,'high'),
  (2,'AI','active',800000,'high'),
  (3,'AI','active',300000,'medium'),
  (4,'AI','cancelled',200000,'low'),
  (5,'Cloud','active',600000,'high'),
  (6,'Cloud','completed',400000,'medium'),
  (7,'Cloud','completed',350000,'high'),
  (8,'Data','active',250000,'medium'),
  (9,'Data','cancelled',150000,'low'),
  (10,'Data','active',450000,'high');
COMMIT;
</code></pre>
</details>

### Checking the input

Run `SELECT * FROM employees;` to see seven employees. Salary and activity can vary across rosters. Use the table named in each exercise. An active employee has `active = 1`, a completed order has `completed = 1` and a high-priority project has `priority = 'high'`.

| Table | One row represents | Rows |
| --- | --- | ---: |
| `employees` | An employee in the initial roster | 7 |
| `purchases` | One purchase | 5 |
| `purchases_plus` | One purchase in the expanded data | 7 |
| `staff` | An employee in the five-person example | 5 |
| `payroll` | An employee in the payroll example | 7 |
| `roster` | An employee in case study 1 | 9 |
| `orders` | One order | 10 |
| `projects` | One project | 10 |

## Exercises

Predict the meaning and number of output rows before writing each query. The order can vary unless the question requires sorting. List the people or order IDs in a group to check your sums and averages.

### Problem 1 · `employees`

Count employees by department and call the result employee_count. [Solution on page 4](/courses/practical-sql/week-02/#en-page-4)

### Problem 2 · `employees`

Find each department’s mean salary and sort from highest to lowest mean. [Solution on page 5](/courses/practical-sql/week-02/#en-page-5)

### Problem 3 · `employees`

Return department, headcount and mean salary for departments with at least two employees and a mean of at least 90000 dollars. [Solution on page 8](/courses/practical-sql/week-02/#en-page-8)

### Problem 4 · `employees`

Use active employees only. Return department, active headcount and mean salary where the mean is at least 100000 dollars. [Solution on page 9](/courses/practical-sql/week-02/#en-page-9)

### Problem 5 · `employees`

Report active headcount and active mean salary for departments with at least two active employees, highest mean first. [Solution on page 10](/courses/practical-sql/week-02/#en-page-10)

### Problem 6 · `purchases`

Count distinct customers in each department. Count repeat buyers once within that department. [Solution on page 11](/courses/practical-sql/week-02/#en-page-11)

### Problem 7 · `purchases`

List each department and customer pair once in department and customer order. [Solution on page 12](/courses/practical-sql/week-02/#en-page-12)

### Problem 8 · `purchases_plus`

Count all purchases for each department and product pair, including repeat purchases. [Solution on page 15](/courses/practical-sql/week-02/#en-page-15)

### Problem 9 · `purchases_plus`

Count distinct customers per department and product. Identify the pair whose result differs from problem 8. [Solution on page 16](/courses/practical-sql/week-02/#en-page-16)

### Problem 10 · `purchases_plus`

Keep department and product pairs with at least two purchases. Sort by count descending, then department and product. [Solution on page 17](/courses/practical-sql/week-02/#en-page-17)

### Problem 11 · `staff`

Show total and active headcount side by side for each department. [Solution on page 19](/courses/practical-sql/week-02/#en-page-19)

### Problem 12 · `staff`

Show total headcount and the count earning at least 100000 dollars per department, including departments with no qualifying employees. [Solution on page 20](/courses/practical-sql/week-02/#en-page-20)

### Problem 13 · `payroll`

Report total, active and inactive headcounts by department. Show zero for an empty category. [Solution on page 24](/courses/practical-sql/week-02/#en-page-24)

### Problem 14 · `payroll`

For each department, count all employees, those earning at least 100000 dollars and those who also have active status. [Solution on page 25](/courses/practical-sql/week-02/#en-page-25)

### Problem 15 · `payroll`

Sum all salaries, active salaries and inactive salaries by department. Reconcile the two subtotals to the total. [Solution on page 26](/courses/practical-sql/week-02/#en-page-26)

### Problem 16 · `payroll`

Keep departments with at least two active employees. Report their active headcount, mean salary and count earning at least 100000 dollars, highest mean first. Use active employees for all three metrics. [Solution on page 29](/courses/practical-sql/week-02/#en-page-29)

### Case study 1 · `roster`

Use only active employees in the new roster. For departments with at least two, return headcount, average salary and count earning at least 100000 dollars. Sort by descending average, then department. [Solution on page 31](/courses/practical-sql/week-02/#en-page-31)

### Case study 2 · `orders`

Use only completed orders. Report order count, distinct customers and revenue per category and product. Keep pairs with at least two orders and sort by revenue descending. [Solution on page 33](/courses/practical-sql/week-02/#en-page-33)

### Case study 3 · `projects`

Keep teams with at least three projects, counting cancellations. Show total, active and completed counts and the sum of high-priority budgets. Sort by that sum descending. [Solution on page 35](/courses/practical-sql/week-02/#en-page-35)

<!-- ko -->

## 실습 준비

[SQLite 실습 파일 내려받기](/assets/courses/practical-sql/week-02-code.zip) · [강의와 해설](/courses/practical-sql/week-02/) · [한·영 PDF와 실습 파일](/assets/courses/practical-sql/week-02-materials.zip)

- 브라우저에서 풀려면 [SQLite Fiddle](https://sqlite.org/fiddle/)의 빈 데이터베이스에 아래 준비 코드를 복사해 한 번 실행합니다. 입력창의 코드를 지운 뒤 같은 탭에서 문제별 쿼리를 실행합니다.
- 컴퓨터에서 풀려면 압축을 풀고 SQLite에서 `week-02.db`를 엽니다. 이 파일에는 데이터가 이미 들어 있습니다. `exercises.sql`에 답을 작성하고 `solutions.sql`에서 결과를 확인합니다.

<details>
<summary>준비 코드 펼치기</summary>
<pre><code>-- Practical SQL, Week 2. Run once in a new, empty SQLite database.
BEGIN;
CREATE TABLE employees (
  name TEXT NOT NULL, department TEXT NOT NULL, salary INTEGER,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO employees VALUES
  ('Alice','Engineering',120000,1),
  ('Bob','Engineering',90000,1),
  ('Charlie','Finance',110000,1),
  ('David','Finance',80000,0),
  ('Emma','Sales',70000,1),
  ('Frank','Sales',60000,1),
  ('Grace','Engineering',150000,1);

CREATE TABLE directory (employee TEXT, department TEXT NOT NULL);
INSERT INTO directory VALUES
  ('Alice','Engineering'), ('Bob','Engineering'), (NULL,'Engineering');

CREATE TABLE purchases (
  customer TEXT NOT NULL, department TEXT NOT NULL, product TEXT NOT NULL
);
INSERT INTO purchases VALUES
  ('A','Sales','Laptop'),
  ('A','Sales','Mouse'),
  ('B','Sales','Laptop'),
  ('C','Engineering','Laptop'),
  ('C','Engineering','Laptop');

CREATE TABLE purchases_plus (
  customer TEXT NOT NULL, department TEXT NOT NULL, product TEXT NOT NULL
);
INSERT INTO purchases_plus SELECT * FROM purchases;
INSERT INTO purchases_plus VALUES ('D','Engineering','Mouse'), ('E','Sales','Mouse');

CREATE VIEW staff AS
  SELECT name, department, salary, active FROM employees
  WHERE name IN ('Alice','Bob','Charlie','David','Emma');

CREATE TABLE payroll (
  name TEXT NOT NULL, department TEXT NOT NULL, salary INTEGER NOT NULL,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO payroll VALUES
  ('Alice','Engineering',120000,1),
  ('Bob','Engineering',90000,1),
  ('Grace','Engineering',150000,0),
  ('Charlie','Finance',110000,1),
  ('David','Finance',80000,0),
  ('Emma','Sales',70000,1),
  ('Frank','Sales',105000,1);

CREATE TABLE roster (
  employee_id INTEGER PRIMARY KEY, name TEXT NOT NULL, department TEXT NOT NULL,
  salary INTEGER NOT NULL, active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO roster VALUES
  (1,'Alice','Engineering',120000,1),
  (2,'Bob','Engineering',90000,1),
  (3,'Chris','Engineering',150000,0),
  (4,'David','Finance',115000,1),
  (5,'Emma','Finance',95000,1),
  (6,'Frank','Finance',80000,0),
  (7,'Grace','Sales',105000,1),
  (8,'Henry','Sales',75000,1),
  (9,'Irene','Sales',65000,1);

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY, customer TEXT NOT NULL, category TEXT NOT NULL,
  product TEXT NOT NULL, amount INTEGER NOT NULL,
  completed INTEGER NOT NULL CHECK (completed IN (0, 1))
);
INSERT INTO orders VALUES
  (1,'A','Electronics','Laptop',1500,1),
  (2,'A','Electronics','Mouse',50,1),
  (3,'B','Electronics','Laptop',1400,1),
  (4,'B','Electronics','Mouse',60,0),
  (5,'C','Furniture','Desk',700,1),
  (6,'C','Furniture','Chair',300,1),
  (7,'D','Furniture','Desk',650,1),
  (8,'D','Furniture','Chair',250,0),
  (9,'E','Electronics','Laptop',1600,1),
  (10,'A','Electronics','Laptop',1450,1);

CREATE TABLE projects (
  project_id INTEGER PRIMARY KEY, team TEXT NOT NULL,
  status TEXT NOT NULL, budget INTEGER NOT NULL, priority TEXT NOT NULL
);
INSERT INTO projects VALUES
  (1,'AI','completed',500000,'high'),
  (2,'AI','active',800000,'high'),
  (3,'AI','active',300000,'medium'),
  (4,'AI','cancelled',200000,'low'),
  (5,'Cloud','active',600000,'high'),
  (6,'Cloud','completed',400000,'medium'),
  (7,'Cloud','completed',350000,'high'),
  (8,'Data','active',250000,'medium'),
  (9,'Data','cancelled',150000,'low'),
  (10,'Data','active',450000,'high');
COMMIT;
</code></pre>
</details>

### 입력 표 확인

`SELECT * FROM employees;`를 실행하면 직원 일곱 명이 나옵니다. 이름이 같아도 명부에 따라 재직 상태와 연봉이 달라집니다. 문제 제목에 적힌 표를 사용하세요. 재직 중이면 `active = 1`, 주문이 완료됐으면 `completed = 1`, 우선순위가 높으면 `priority = 'high'`입니다.

| 표 | 한 행의 의미 | 행 수 |
| --- | --- | ---: |
| `employees` | 기본 명부의 직원 | 7 |
| `purchases` | 구매 한 건 | 5 |
| `purchases_plus` | 두 건을 추가한 표의 구매 한 건 | 7 |
| `staff` | 조건부 집계를 연습할 직원 | 5 |
| `payroll` | 재직 상태와 연봉을 기록한 직원 | 7 |
| `roster` | 종합 문제 1의 직원 | 9 |
| `orders` | 주문 한 건 | 10 |
| `projects` | 프로젝트 한 건 | 10 |

## 연습 문제

쿼리를 작성하기 전에 결과 한 행의 의미와 예상 행 수를 적어 보세요. 정렬을 요구하지 않은 문제는 순서가 달라도 됩니다. 각 그룹에서 집계에 포함한 사람이나 주문 번호를 적고 합계와 평균을 검산하세요.

### 문제 1 · `employees`

부서별로 직원을 세고 결과 열을 employee_count로 지정하세요. [풀이 4쪽](/courses/practical-sql/week-02/#ko-page-4)

### 문제 2 · `employees`

부서별 평균 연봉을 구해 평균이 높은 순으로 정렬하세요. [풀이 5쪽](/courses/practical-sql/week-02/#ko-page-5)

### 문제 3 · `employees`

직원이 두 명 이상이고 평균 연봉이 90000달러 이상인 부서의 이름, 인원, 평균 연봉을 구하세요. [풀이 8쪽](/courses/practical-sql/week-02/#ko-page-8)

### 문제 4 · `employees`

재직자만 집계해 평균 연봉이 100000달러 이상인 부서의 이름, 재직자 수, 평균 연봉을 구하세요. [풀이 9쪽](/courses/practical-sql/week-02/#ko-page-9)

### 문제 5 · `employees`

재직자가 두 명 이상인 부서의 재직자 수와 평균 연봉을 구하세요. 재직자 평균이 높은 부서부터 출력하세요. [풀이 10쪽](/courses/practical-sql/week-02/#ko-page-10)

### 문제 6 · `purchases`

각 부서에서 구매한 서로 다른 고객 수를 구하세요. 같은 고객의 여러 구매는 한 명으로 셉니다. [풀이 11쪽](/courses/practical-sql/week-02/#ko-page-11)

### 문제 7 · `purchases`

부서와 고객의 조합을 한 번씩 출력하고 부서와 고객 코드 순으로 정렬하세요. [풀이 12쪽](/courses/practical-sql/week-02/#ko-page-12)

### 문제 8 · `purchases_plus`

부서와 상품의 조합마다 구매 건수를 구하세요. 같은 고객이 여러 번 구매한 건도 모두 셉니다. [풀이 15쪽](/courses/practical-sql/week-02/#ko-page-15)

### 문제 9 · `purchases_plus`

부서와 상품의 조합별로 서로 다른 고객 수를 구하세요. 문제 8과 결과가 다른 조합을 찾으세요. [풀이 16쪽](/courses/practical-sql/week-02/#ko-page-16)

### 문제 10 · `purchases_plus`

구매가 두 건 이상인 부서·상품 조합을 건수 내림차순으로 정렬하세요. 동점이면 부서, 상품 순으로 정렬하세요. [풀이 17쪽](/courses/practical-sql/week-02/#ko-page-17)

### 문제 11 · `staff`

전체 인원과 재직자 수를 부서별로 나란히 출력하세요. [풀이 19쪽](/courses/practical-sql/week-02/#ko-page-19)

### 문제 12 · `staff`

전체 인원과 연봉이 100000달러 이상인 인원을 부서별로 출력하세요. 해당자가 없는 부서도 포함하세요. [풀이 20쪽](/courses/practical-sql/week-02/#ko-page-20)

### 문제 13 · `payroll`

부서별 전체 인원, 재직자 수, 비재직자 수를 구하세요. 해당자가 없으면 0으로 표시하세요. [풀이 24쪽](/courses/practical-sql/week-02/#ko-page-24)

### 문제 14 · `payroll`

부서별로 전체 인원, 연봉 100000달러 이상인 인원, 그중 재직 중인 인원을 구하세요. [풀이 25쪽](/courses/practical-sql/week-02/#ko-page-25)

### 문제 15 · `payroll`

부서별 연봉 총액과 재직자·비재직자의 연봉 합계를 구하세요. 두 상태의 금액을 더해 총액을 검산하세요. [풀이 26쪽](/courses/practical-sql/week-02/#ko-page-26)

### 문제 16 · `payroll`

재직자가 두 명 이상인 부서에서 재직자 수, 재직자 평균 연봉, 연봉 100000달러 이상인 재직자 수를 구하고 평균 내림차순으로 정렬하세요. 세 지표에 모두 재직 조건을 적용하세요. [풀이 29쪽](/courses/practical-sql/week-02/#ko-page-29)

### 종합 문제 1 · `roster`

새 명부에서 재직자만 집계하세요. 재직자가 두 명 이상인 부서의 인원, 평균 연봉, 연봉 100000달러 이상인 인원을 평균 내림차순으로 출력하세요. 동점이면 부서명순으로 정렬하세요. [풀이 31쪽](/courses/practical-sql/week-02/#ko-page-31)

### 종합 문제 2 · `orders`

완료된 주문만 남겨 분류·상품별 주문 수, 중복 없는 고객 수, 총매출을 구하세요. 두 건 이상인 조합만 매출 내림차순으로 출력하세요. [풀이 33쪽](/courses/practical-sql/week-02/#ko-page-33)

### 종합 문제 3 · `projects`

전체 프로젝트가 세 건 이상인 팀의 전체·진행·완료 건수와 우선순위가 높은 프로젝트의 예산 합계를 구하세요. 취소 건도 포함하고 우선순위가 높은 프로젝트의 예산 합계가 큰 팀부터 출력하세요. [풀이 35쪽](/courses/practical-sql/week-02/#ko-page-35)
