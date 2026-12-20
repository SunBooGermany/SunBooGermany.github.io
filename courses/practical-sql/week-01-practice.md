---
layout: "course-resource"
title: "Week 1 · SQLite exercises"
title_ko: "1주차 · SQLite 실습 문제"
description: "Query small employee tables and check your results against worked SQL examples."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-01-practice/"
---

## Getting started

[Download the SQLite exercises](/assets/courses/practical-sql/week-01-code.zip) · [Lecture and solutions](/courses/practical-sql/week-01/) · [Both PDFs and exercises](/assets/courses/practical-sql/week-01-materials.zip)

- In a browser, copy the setup SQL below into [SQLite Fiddle](https://sqlite.org/fiddle/) and run it once on a blank database. Clear the input area and run your own queries in the same tab.
- To work locally, unzip the files and open `week-01.db` in SQLite. It already contains the data. Write your queries in `exercises.sql` and check the results in `solutions.sql`.

<details>
<summary>Show setup SQL</summary>
<pre><code>-- Week 1 / SQLite. Run once in an empty database.
BEGIN;
CREATE TABLE equipment_status (
  equipment_id TEXT PRIMARY KEY NOT NULL,
  plant TEXT NOT NULL,
  temperature INTEGER,
  pressure INTEGER,
  status TEXT NOT NULL
);
INSERT INTO equipment_status VALUES
  ('R101', 'Plant_A', 450, 20, 'normal'),
  ('R102', 'Plant_A', 520, 25, 'warning'),
  ('R103', 'Plant_B', 480, 22, 'normal'),
  ('R104', 'Plant_B', 550, 30, 'critical');

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  product TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO orders VALUES
  (1, 101, 'Laptop',   1200, 'completed'),
  (2, 102, 'Mouse',      30, 'completed'),
  (3, 101, 'Monitor',   400, 'pending'),
  (4, 103, 'Keyboard',   80, 'cancelled'),
  (5, 104, 'Laptop',   1500, 'completed');

-- Q1-Q5, combined task, Q10-Q11, final task
CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO employees VALUES
  (1, 'Alice',   'Engineering', 120000, 1),
  (2, 'Bob',     'Sales',        80000, 1),
  (3, 'Charlie', 'Engineering',  95000, 0),
  (4, 'David',   'Engineering', 135000, 1),
  (5, 'Emma',    'Finance',     100000, 1);

-- Separate inputs for the sorting, missing value and name exercises.
CREATE TABLE staff (name TEXT NOT NULL, department TEXT NOT NULL, salary INTEGER);
INSERT INTO staff SELECT name, department, salary FROM employees;
INSERT INTO staff VALUES ('Frank', 'Sales', 95000);

CREATE TABLE pay (name TEXT NOT NULL, salary INTEGER);
INSERT INTO pay VALUES ('Alice', 120000), ('Bob', NULL), ('Charlie', 95000);

CREATE TABLE names (name TEXT NOT NULL);
INSERT INTO names VALUES ('Alice'), ('Andrew'), ('Bob'), ('David'), ('Anna');

-- Small independent examples for DISTINCT and AVG.
CREATE TABLE dept_pay (department TEXT NOT NULL, salary INTEGER);
INSERT INTO dept_pay VALUES
  ('Engineering', 120000), ('Engineering', 120000), ('Engineering', 95000);
CREATE TABLE wages (salary INTEGER);
INSERT INTO wages VALUES (100000), (120000), (NULL);
COMMIT;
</code></pre>
</details>

### Checking the input

Run `SELECT * FROM employees;` to see five employees. Use the table named in each question. For example, Bob’s salary is missing in `pay` and is 80000 in `employees`.

| Table | One row represents | Rows |
| --- | --- | ---: |
| `employees` | An employee with ID, name, department, salary and active status | 5 |
| `staff` | One employee on the roster including Frank | 6 |
| `pay` | An employee whose pay may be missing | 3 |
| `names` | A person in the name search | 5 |

## Exercises

Predict the meaning and number of output rows before writing each query. The order can vary unless the question requires sorting. In problem 5, the combined problem and the final problem, break salary ties by smaller employee ID.

### Problem 1 · `employees`

Return names and salaries of active Engineering employees. An active employee has active = 1. [Solution on page 9](/courses/practical-sql/week-01/#en-page-9)

### Problem 2 · `employees`

Return name, department and salary for employees in Engineering or Finance earning at least 100000. [Solution on page 10](/courses/practical-sql/week-01/#en-page-10)

### Problem 3 · `employees`

Return name, department and active status for everyone in Engineering and only active employees in Finance. [Solution on page 11](/courses/practical-sql/week-01/#en-page-11)

### Problem 4 · `employees`

Exclude Sales and Finance. Return name, department and salary for those earning at least 90000. [Solution on page 12](/courses/practical-sql/week-01/#en-page-12)

### Problem 5 · `employees`

Return the two highest-paid Engineering employees by descending salary. Show name and salary. [Solution on page 14](/courses/practical-sql/week-01/#en-page-14)

### Problem 6 · `staff`

List every name, department and salary by department A to Z, then by descending salary within each department. [Solution on page 15](/courses/practical-sql/week-01/#en-page-15)

### Problem 7 · `staff`

List each department once in alphabetical order. [Solution on page 16](/courses/practical-sql/week-01/#en-page-16)

### Problem 8 · `pay`

Return name and salary for employees with a recorded salary. Zero counts as recorded. [Solution on page 18](/courses/practical-sql/week-01/#en-page-18)

### Combined problem · `employees`

Return name, department and salary for the three highest earners in Engineering or Finance with a recorded salary of at least 100000, highest first. [Solution on page 20](/courses/practical-sql/week-01/#en-page-20)

### Problem 9a · `names`

Find names beginning with A. [Solution on page 21](/courses/practical-sql/week-01/#en-page-21)

### Problem 9b · `names`

Find names ending in d. [Solution on page 21](/courses/practical-sql/week-01/#en-page-21)

### Problem 10 · `employees`

Compute the mean salary for all Engineering employees. [Solution on page 22](/courses/practical-sql/week-01/#en-page-22)

### Problem 11 · `employees`

Count everyone in Engineering. [Solution on page 23](/courses/practical-sql/week-01/#en-page-23)

### Final problem · `employees`

Skip the highest earner across all departments. Return the next two names and salaries, highest first. [Solution on page 26](/courses/practical-sql/week-01/#en-page-26)

<!-- ko -->

## 실습 준비

[SQLite 실습 파일 내려받기](/assets/courses/practical-sql/week-01-code.zip) · [강의와 해설](/courses/practical-sql/week-01/) · [한·영 PDF와 실습 파일](/assets/courses/practical-sql/week-01-materials.zip)

- 브라우저에서 풀려면 [SQLite Fiddle](https://sqlite.org/fiddle/)의 빈 데이터베이스에 아래 준비 코드를 복사해 한 번 실행합니다. 입력창의 코드를 지운 뒤 같은 탭에서 문제별 쿼리를 실행합니다.
- 컴퓨터에서 풀려면 압축을 풀고 SQLite에서 `week-01.db`를 엽니다. 이 파일에는 데이터가 이미 들어 있습니다. `exercises.sql`에 답을 작성하고 `solutions.sql`에서 결과를 확인합니다.

<details>
<summary>준비 코드 펼치기</summary>
<pre><code>-- Week 1 / SQLite. Run once in an empty database.
BEGIN;
CREATE TABLE equipment_status (
  equipment_id TEXT PRIMARY KEY NOT NULL,
  plant TEXT NOT NULL,
  temperature INTEGER,
  pressure INTEGER,
  status TEXT NOT NULL
);
INSERT INTO equipment_status VALUES
  ('R101', 'Plant_A', 450, 20, 'normal'),
  ('R102', 'Plant_A', 520, 25, 'warning'),
  ('R103', 'Plant_B', 480, 22, 'normal'),
  ('R104', 'Plant_B', 550, 30, 'critical');

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  product TEXT NOT NULL,
  amount INTEGER NOT NULL,
  status TEXT NOT NULL
);
INSERT INTO orders VALUES
  (1, 101, 'Laptop',   1200, 'completed'),
  (2, 102, 'Mouse',      30, 'completed'),
  (3, 101, 'Monitor',   400, 'pending'),
  (4, 103, 'Keyboard',   80, 'cancelled'),
  (5, 104, 'Laptop',   1500, 'completed');

-- Q1-Q5, combined task, Q10-Q11, final task
CREATE TABLE employees (
  employee_id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  salary INTEGER,
  active INTEGER NOT NULL CHECK (active IN (0, 1))
);
INSERT INTO employees VALUES
  (1, 'Alice',   'Engineering', 120000, 1),
  (2, 'Bob',     'Sales',        80000, 1),
  (3, 'Charlie', 'Engineering',  95000, 0),
  (4, 'David',   'Engineering', 135000, 1),
  (5, 'Emma',    'Finance',     100000, 1);

-- Separate inputs for the sorting, missing value and name exercises.
CREATE TABLE staff (name TEXT NOT NULL, department TEXT NOT NULL, salary INTEGER);
INSERT INTO staff SELECT name, department, salary FROM employees;
INSERT INTO staff VALUES ('Frank', 'Sales', 95000);

CREATE TABLE pay (name TEXT NOT NULL, salary INTEGER);
INSERT INTO pay VALUES ('Alice', 120000), ('Bob', NULL), ('Charlie', 95000);

CREATE TABLE names (name TEXT NOT NULL);
INSERT INTO names VALUES ('Alice'), ('Andrew'), ('Bob'), ('David'), ('Anna');

-- Small independent examples for DISTINCT and AVG.
CREATE TABLE dept_pay (department TEXT NOT NULL, salary INTEGER);
INSERT INTO dept_pay VALUES
  ('Engineering', 120000), ('Engineering', 120000), ('Engineering', 95000);
CREATE TABLE wages (salary INTEGER);
INSERT INTO wages VALUES (100000), (120000), (NULL);
COMMIT;
</code></pre>
</details>

### 입력 표 확인

`SELECT * FROM employees;`를 실행하면 직원 다섯 명이 나옵니다. 문제마다 사용할 표가 다릅니다. 예를 들어 `pay`에서는 Bob의 급여가 비어 있고 `employees`에서는 80000입니다.

| 표 | 한 행의 의미 | 행 수 |
| --- | --- | ---: |
| `employees` | 직원 한 명의 사번, 이름, 부서, 급여, 재직 여부 | 5 |
| `staff` | Frank가 포함된 명단의 직원 한 명 | 6 |
| `pay` | 급여가 누락될 수 있는 직원 한 명 | 3 |
| `names` | 이름 검색용 명단의 한 사람 | 5 |

## 연습 문제

쿼리를 작성하기 전에 결과 한 행의 의미와 예상 행 수를 적어 보세요. 정렬을 요구하지 않은 문제는 순서가 달라도 됩니다. 5번, 종합 문제, 마지막 문제에서 급여가 같으면 사번이 작은 사람을 앞에 둡니다.

### 문제 1 · `employees`

Engineering 부서 재직자의 이름과 급여를 조회하세요. active가 1이면 재직 중입니다. [풀이 9쪽](/courses/practical-sql/week-01/#ko-page-9)

### 문제 2 · `employees`

Engineering 또는 Finance에서 급여가 100000 이상인 직원의 이름, 부서, 급여를 조회하세요. [풀이 10쪽](/courses/practical-sql/week-01/#ko-page-10)

### 문제 3 · `employees`

Engineering은 전원, Finance는 재직자만 포함하세요. 이름, 부서, 재직 여부를 출력하세요. [풀이 11쪽](/courses/practical-sql/week-01/#ko-page-11)

### 문제 4 · `employees`

Sales와 Finance를 제외하고 급여가 90000 이상인 직원의 이름, 부서, 급여를 조회하세요. [풀이 12쪽](/courses/practical-sql/week-01/#ko-page-12)

### 문제 5 · `employees`

Engineering에서 급여가 가장 높은 두 명의 이름과 급여를 높은 순으로 출력하세요. [풀이 14쪽](/courses/practical-sql/week-01/#ko-page-14)

### 문제 6 · `staff`

전원의 이름, 부서, 급여를 부서명 오름차순으로 출력하세요. 부서 안에서는 급여가 높은 사람이 먼저입니다. [풀이 15쪽](/courses/practical-sql/week-01/#ko-page-15)

### 문제 7 · `staff`

부서 이름을 중복 없이 알파벳순으로 조회하세요. [풀이 16쪽](/courses/practical-sql/week-01/#ko-page-16)

### 문제 8 · `pay`

급여가 입력된 직원의 이름과 급여를 조회하세요. 0은 입력된 금액입니다. [풀이 18쪽](/courses/practical-sql/week-01/#ko-page-18)

### 종합 문제 · `employees`

Engineering 또는 Finance에서 급여가 입력됐고 100000 이상인 사람 중 상위 세 명의 이름, 부서, 급여를 급여순으로 출력하세요. [풀이 20쪽](/courses/practical-sql/week-01/#ko-page-20)

### 문제 9a · `names`

A로 시작하는 이름만 출력하세요. [풀이 21쪽](/courses/practical-sql/week-01/#ko-page-21)

### 문제 9b · `names`

d로 끝나는 이름만 출력하세요. [풀이 21쪽](/courses/practical-sql/week-01/#ko-page-21)

### 문제 10 · `employees`

Engineering 직원 전체의 평균 급여를 구하세요. [풀이 22쪽](/courses/practical-sql/week-01/#ko-page-22)

### 문제 11 · `employees`

Engineering 직원이 모두 몇 명인지 구하세요. [풀이 23쪽](/courses/practical-sql/week-01/#ko-page-23)

### 마지막 문제 · `employees`

전체 직원 중 급여가 가장 높은 한 명을 건너뛰고 다음 두 명의 이름과 급여를 급여 내림차순으로 출력하세요. [풀이 26쪽](/courses/practical-sql/week-01/#ko-page-26)
