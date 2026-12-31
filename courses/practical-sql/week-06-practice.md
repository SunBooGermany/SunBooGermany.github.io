---
layout: "course-resource"
title: "Week 6 · SQLite exercises"
title_ko: "6주차 · SQLite 실습 문제"
description: "Practice monthly aggregation, index selection and safe inventory transactions in SQLite."
description_ko: "SQLite로 월별 집계, 인덱스 선택, 재고 이동과 중복 출고 방지를 실습합니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-06-practice/"
---

## Getting started

[Download the SQLite exercises](/assets/courses/practical-sql/week-06-code.zip) · [Lecture and solutions](/courses/practical-sql/week-06/) · [Both PDFs and exercises](/assets/courses/practical-sql/week-06-materials.zip)

- Use SQLite 3.37 or later to open a copy of `week-06.db`. On each new connection, run `PRAGMA foreign_keys = ON;` and check that `PRAGMA foreign_keys;` returns 1.
- To work in [SQLite Fiddle](https://sqlite.org/fiddle/), run the setup below once on a blank database and stay in the same tab. Times are UTC. Stock is in whole kg.

<details>
<summary>Show setup SQL</summary>
<pre><code>-- Practical SQL / Week 6 / SQLite 3.37+
-- Use a blank practice database. All timestamps are UTC.
-- 빈 실습 DB에서 한 번만 실행하세요. 모든 시각은 UTC입니다.
PRAGMA foreign_keys = ON;
BEGIN;
CREATE TABLE orders (
    customer_id INTEGER NOT NULL,
    order_id INTEGER PRIMARY KEY,
    order_date TEXT NOT NULL,
    amount INTEGER NOT NULL,
    status TEXT NOT NULL
) STRICT;
INSERT INTO orders VALUES
    (1,101,'2026-10-01',100,'completed'),
    (1,102,'2026-10-02',500,'cancelled'),
    (1,103,'2026-10-03',180,'completed'),
    (1,104,'2026-10-04',200,'completed'),
    (2,201,'2026-10-01',300,'completed'),
    (2,202,'2026-10-02',250,'completed'),
    (2,203,'2026-10-02',320,'completed'),
    (3,301,'2026-10-01',40,'completed');

CREATE TABLE shipments (
    shipment_id INTEGER PRIMARY KEY,
    warehouse_id TEXT NOT NULL,
    shipped_at TEXT NOT NULL,
    shipping_cost INTEGER NOT NULL,
    status TEXT NOT NULL
) STRICT;
INSERT INTO shipments VALUES
    (1,'A','2026-06-03 09:00:00',30,'completed'),
    (2,'A','2026-06-27 14:30:00',50,'completed'),
    (3,'B','2026-07-31 23:59:59',60,'completed'),
    (4,'A','2026-08-01 00:00:00',90,'completed'),
    (5,'B','2026-07-15 11:00:00',80,'cancelled');

CREATE TABLE calendar_orders (
    order_id INTEGER PRIMARY KEY,
    order_date TEXT NOT NULL,
    amount INTEGER NOT NULL,
    status TEXT NOT NULL
) STRICT;
INSERT INTO calendar_orders VALUES
    (401,'2026-08-31 23:59:59',90,'completed'),
    (402,'2026-09-01 00:00:00',100,'completed'),
    (403,'2026-09-30 21:30:00',180,'completed'),
    (404,'2026-10-01 00:00:00',120,'completed'),
    (405,'2026-10-15 12:00:00',500,'cancelled'),
    (406,'2026-10-31 23:59:59',220,'completed'),
    (407,'2026-11-01 00:00:00',400,'completed');

CREATE TABLE production (
    record_id INTEGER PRIMARY KEY,
    plant_id INTEGER NOT NULL,
    recorded_at TEXT NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg &gt;= 0),
    status TEXT NOT NULL
) STRICT;
INSERT INTO production VALUES
    (1,101,'2026-09-01 10:00:00',100,'normal'),
    (2,101,'2026-09-15 12:00:00',150,'normal'),
    (3,102,'2026-09-20 14:00:00',200,'normal'),
    (4,101,'2026-10-01 09:00:00',120,'normal'),
    (5,101,'2026-10-15 11:00:00',300,'error'),
    (6,102,'2026-10-31 23:59:59',180,'normal'),
    (7,102,'2026-11-01 00:00:00',250,'normal');

CREATE TABLE inventory (
    warehouse_id TEXT PRIMARY KEY NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg &gt;= 0)
) STRICT;
INSERT INTO inventory VALUES ('A',1000), ('B',500);

CREATE TABLE dispatch (
    order_id TEXT PRIMARY KEY NOT NULL,
    customer_id INTEGER NOT NULL,
    warehouse_id TEXT NOT NULL REFERENCES inventory(warehouse_id),
    quantity INTEGER NOT NULL CHECK (quantity &gt; 0),
    status TEXT NOT NULL
        CHECK (status IN ('pending','completed','cancelled'))
) STRICT;
INSERT INTO dispatch VALUES
    ('ORD-001',101,'A',300,'pending'),
    ('ORD-002',101,'A',300,'pending'),
    ('ORD-003',103,'A',500,'cancelled'),
    ('ORD-004',104,'A',1100,'pending');

CREATE TABLE receipts (
    receipt_no INTEGER PRIMARY KEY,
    order_id TEXT NOT NULL UNIQUE REFERENCES dispatch(order_id),
    remaining_kg INTEGER NOT NULL CHECK (remaining_kg &gt;= 0)
) STRICT;
COMMIT;
PRAGMA foreign_key_check;
</code></pre>
</details>

### Checking the input

Use `orders` for the review and `calendar_orders` for month boundaries. In `production`, `normal` marks a valid record. The dispatch requests are already registered.

| Table | One row represents | Rows |
| --- | --- | ---: |
| `orders` | Order for review | 8 |
| `shipments` | Shipment | 5 |
| `calendar_orders` | Timestamped order | 7 |
| `production` | Production batch | 7 |
| `inventory` | Warehouse balance | 2 |
| `dispatch` | Dispatch order | 4 |
| `receipts` | Stored receipt | 0 |

## Exercises

Try `exercises.sql` first, inspect intermediate rows in `steps.sql` and compare with `solutions.sql`.

- **Problems 5 and 6** also use `plans.sql` on a separate blank database for a 36,500-row plan comparison.
- **Problems 10 and 13** intentionally raise errors. Run each test in `errors.sql` separately. For problem 13, run `failure.sql` in two parts on the same connection.
- **Concurrency and retries** can be tested with `python demo.py` in the extracted folder. Run `python retry.py` for the individual replies and balances. Use Python 3.11+ with SQLite 3.37+. The tests use disposable databases.

Run one problem at a time and keep `BEGIN` through `ROLLBACK` on one connection. Use `demo.py` for problem 13 if your tool automatically rolls back on error.

### Problem 1 · `orders`

Compare completed orders by date then ID within each customer. For increases of at least 50, show customer ID, order ID, date, amount, previous amount and change. Sort by customer, date and ID. [Solution on page 5](/courses/practical-sql/week-06/#en-page-5)

### Problem 2 · `orders`

Include one row per customer whose latest completed order rose by at least 50 from its predecessor. Higher IDs are later on a tie. Show the six columns from problem 1 in customer order. [Solution on page 9](/courses/practical-sql/week-06/#en-page-9)

### Problem 3 · `calendar_orders`

For September and October 2026, show year-month (YYYY-MM), count and total amount of completed orders. Include only months with completed orders, earliest first. [Solution on page 16](/courses/practical-sql/week-06/#en-page-16)

### Problem 4 · `production`

Use only normal records from September and October 2026. Show plant, year-month, total hydrogen and mean kg per record, sorted by plant and month. [Solution on page 18](/courses/practical-sql/week-06/#en-page-18)

### Problem 5 · `production`

Read September 2026 records from plant 101 in time order. Create a suitable index, inspect the query plan and justify the key order. [Solution on page 22](/courses/practical-sql/week-06/#en-page-22)

### Problem 6 · `production`

Keep the plant-and-period lookup. Also list records across all plants from December 1, 2026 inclusive in time order. Choose an additional index and inspect the plan. [Solution on page 25](/courses/practical-sql/week-06/#en-page-25)

### Problem 7 · `shipments`

Show the ID, timestamp and cost of June 2026 shipments at warehouse A in time order. Design a composite index for this query. [Solution on page 28](/courses/practical-sql/week-06/#en-page-28)

### Problem 8 · `stock_test`

Create stock_test with a unique, non-NULL warehouse ID and a non-NULL stock of whole kg at least zero. Insert 1,000 kg at A and 500 kg at B. Check the count and total, then undo the exercise. [Solution on page 31](/courses/practical-sql/week-06/#en-page-31)

### Problem 9 · `dispatch`

Register TEST for customer 101, 20 kg from A. Cancel it only while pending, then remove only the cancelled TEST. Inspect each affected count and roll back. [Solution on page 36](/courses/practical-sql/week-06/#en-page-36)

### Problem 10 · `inventory`, `dispatch`, `receipts`

Try a duplicate A, a missing balance, a negative balance, nonnumeric text, an order for unknown warehouse X and two receipts for the same order. Predict each rejection and check the original rows. [Solution on page 37](/courses/practical-sql/week-06/#en-page-37)

### Problem 11 · `inventory`

Rehearse a 200 kg transfer from A to B, provided A has enough. Check each affected count and both balances, then undo the rehearsal. [Solution on page 41](/courses/practical-sql/week-06/#en-page-41)

### Problem 12 · `inventory`

Temporarily rename B to C. Debit 200 kg from A and try to credit B. Check both row counts and the total, roll back the transaction and verify the starting total. [Solution on page 43](/courses/practical-sql/week-06/#en-page-43)

### Problem 13 · `inventory`

Debit 200 kg from A, then try to set B to −1 kg. In the same connection compare balances immediately after the error and after rollback. Run the recovery block separately. [Solution on page 44](/courses/practical-sql/week-06/#en-page-44)

### Problem 14 · `inventory`

Start A at 1,000 kg. Request 700 kg then 600 kg, deducting only if stock is sufficient. Check each affected count and the remaining stock. Predict the reverse order. Roll back each test. [Solution on page 51](/courses/practical-sql/week-06/#en-page-51)

### Problem 15 · `inventory`

A holds 1,000 kg. Submit the same 300 kg order twice, checking only the available balance. Inspect both counts and the balance, then roll back. Compare with the expected balance for one order. [Solution on page 55](/courses/practical-sql/week-06/#en-page-55)

### Problem 16 · `dispatch`

Change ORD-001 to completed only if still pending. Repeat the same transition, compare the counts and roll back. Leave stock untouched in this test. [Solution on page 58](/courses/practical-sql/week-06/#en-page-58)

### Problem 17 · `dispatch`, `inventory`

Mark pending ORD-004 completed, then try to deduct its 1,100 kg from A if available. On failure undo both operations and check the order state and balance. [Solution on page 59](/courses/practical-sql/week-06/#en-page-59)

### Problem 18 · `dispatch`, `receipts`

Show ID, quantity, status and the balance on the receipt for ORD-001 and ORD-002, including orders with no receipt. Predict each reply and current balance for the first order, its retry, the second order and another retry of the first. [Solution on page 61](/courses/practical-sql/week-06/#en-page-61)

### Problem 19 · `queue`

Stock is 1,000 kg. Ticket 1 is customer 101 requesting 700 kg at priority 0. Ticket 2 is customer 102 requesting 600 kg at priority 1. Compute arrival order and higher-priority-first order, breaking ties by ticket. Compare balances for whole orders only. [Solution on page 68](/courses/practical-sql/week-06/#en-page-68)

<!-- ko -->

## 실습 준비

[SQLite 실습 파일 내려받기](/assets/courses/practical-sql/week-06-code.zip) · [강의와 해설](/courses/practical-sql/week-06/) · [한·영 PDF와 실습 파일](/assets/courses/practical-sql/week-06-materials.zip)

- SQLite 3.37 이상에서 `week-06.db`의 사본을 엽니다. 새 연결에서 `PRAGMA foreign_keys = ON;`을 실행하고 `PRAGMA foreign_keys;` 결과가 1인지 확인하세요.
- 브라우저에서는 [SQLite Fiddle](https://sqlite.org/fiddle/)의 빈 데이터베이스에서 아래 준비 코드를 한 번 실행한 뒤 같은 탭에서 풉니다. 시각은 모두 UTC, 재고는 정수 kg입니다.

<details>
<summary>준비 코드 펼치기</summary>
<pre><code>-- Practical SQL / Week 6 / SQLite 3.37+
-- Use a blank practice database. All timestamps are UTC.
-- 빈 실습 DB에서 한 번만 실행하세요. 모든 시각은 UTC입니다.
PRAGMA foreign_keys = ON;
BEGIN;
CREATE TABLE orders (
    customer_id INTEGER NOT NULL,
    order_id INTEGER PRIMARY KEY,
    order_date TEXT NOT NULL,
    amount INTEGER NOT NULL,
    status TEXT NOT NULL
) STRICT;
INSERT INTO orders VALUES
    (1,101,'2026-10-01',100,'completed'),
    (1,102,'2026-10-02',500,'cancelled'),
    (1,103,'2026-10-03',180,'completed'),
    (1,104,'2026-10-04',200,'completed'),
    (2,201,'2026-10-01',300,'completed'),
    (2,202,'2026-10-02',250,'completed'),
    (2,203,'2026-10-02',320,'completed'),
    (3,301,'2026-10-01',40,'completed');

CREATE TABLE shipments (
    shipment_id INTEGER PRIMARY KEY,
    warehouse_id TEXT NOT NULL,
    shipped_at TEXT NOT NULL,
    shipping_cost INTEGER NOT NULL,
    status TEXT NOT NULL
) STRICT;
INSERT INTO shipments VALUES
    (1,'A','2026-06-03 09:00:00',30,'completed'),
    (2,'A','2026-06-27 14:30:00',50,'completed'),
    (3,'B','2026-07-31 23:59:59',60,'completed'),
    (4,'A','2026-08-01 00:00:00',90,'completed'),
    (5,'B','2026-07-15 11:00:00',80,'cancelled');

CREATE TABLE calendar_orders (
    order_id INTEGER PRIMARY KEY,
    order_date TEXT NOT NULL,
    amount INTEGER NOT NULL,
    status TEXT NOT NULL
) STRICT;
INSERT INTO calendar_orders VALUES
    (401,'2026-08-31 23:59:59',90,'completed'),
    (402,'2026-09-01 00:00:00',100,'completed'),
    (403,'2026-09-30 21:30:00',180,'completed'),
    (404,'2026-10-01 00:00:00',120,'completed'),
    (405,'2026-10-15 12:00:00',500,'cancelled'),
    (406,'2026-10-31 23:59:59',220,'completed'),
    (407,'2026-11-01 00:00:00',400,'completed');

CREATE TABLE production (
    record_id INTEGER PRIMARY KEY,
    plant_id INTEGER NOT NULL,
    recorded_at TEXT NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg &gt;= 0),
    status TEXT NOT NULL
) STRICT;
INSERT INTO production VALUES
    (1,101,'2026-09-01 10:00:00',100,'normal'),
    (2,101,'2026-09-15 12:00:00',150,'normal'),
    (3,102,'2026-09-20 14:00:00',200,'normal'),
    (4,101,'2026-10-01 09:00:00',120,'normal'),
    (5,101,'2026-10-15 11:00:00',300,'error'),
    (6,102,'2026-10-31 23:59:59',180,'normal'),
    (7,102,'2026-11-01 00:00:00',250,'normal');

CREATE TABLE inventory (
    warehouse_id TEXT PRIMARY KEY NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg &gt;= 0)
) STRICT;
INSERT INTO inventory VALUES ('A',1000), ('B',500);

CREATE TABLE dispatch (
    order_id TEXT PRIMARY KEY NOT NULL,
    customer_id INTEGER NOT NULL,
    warehouse_id TEXT NOT NULL REFERENCES inventory(warehouse_id),
    quantity INTEGER NOT NULL CHECK (quantity &gt; 0),
    status TEXT NOT NULL
        CHECK (status IN ('pending','completed','cancelled'))
) STRICT;
INSERT INTO dispatch VALUES
    ('ORD-001',101,'A',300,'pending'),
    ('ORD-002',101,'A',300,'pending'),
    ('ORD-003',103,'A',500,'cancelled'),
    ('ORD-004',104,'A',1100,'pending');

CREATE TABLE receipts (
    receipt_no INTEGER PRIMARY KEY,
    order_id TEXT NOT NULL UNIQUE REFERENCES dispatch(order_id),
    remaining_kg INTEGER NOT NULL CHECK (remaining_kg &gt;= 0)
) STRICT;
COMMIT;
PRAGMA foreign_key_check;
</code></pre>
</details>

### 입력 표 확인

`orders`는 5주차 복습용 주문, `calendar_orders`는 월 경계 예제입니다. `production`의 `normal`만 정상 기록입니다. `dispatch`에는 출고 요청이 미리 등록돼 있습니다.

| 표 | 한 행의 의미 | 행 수 |
| --- | --- | ---: |
| `orders` | 완료·취소 주문 | 8 |
| `shipments` | 배송 기록 | 5 |
| `calendar_orders` | 시각이 있는 주문 | 7 |
| `production` | 생산 기록 | 7 |
| `inventory` | 창고별 잔량 | 2 |
| `dispatch` | 출고 주문 | 4 |
| `receipts` | 주문 처리 결과 | 0 |

## 연습 문제

먼저 `exercises.sql`에 직접 답을 적으세요. `steps.sql`에서 중간 결과를, `solutions.sql`에서 문제별 풀이와 검산 값을 볼 수 있습니다.

- **5·6번**은 별도의 빈 DB에서 `plans.sql`을 실행해 36,500행의 실행 계획도 비교하세요.
- **10·13번**은 오류가 나야 하는 문제입니다. 10번은 `errors.sql`을 한 문장씩, 13번은 `failure.sql`을 두 부분으로 나눠 같은 연결에서 실행하세요.
- **동시 요청과 재전송**은 압축을 푼 폴더에서 `python demo.py`로 재현합니다. `python retry.py`는 요청별 응답과 현재 재고를 함께 보여 줍니다. Python 3.11 이상과 SQLite 3.37 이상을 사용합니다. 임시 DB에서만 실행됩니다.

한 번에 한 문제씩 풉니다. 쓰기 실습은 `BEGIN`부터 `ROLLBACK`까지 같은 연결에서 진행하세요. 자동 취소 기능이 있는 도구에서는 13번을 `demo.py`로 확인하세요.

### 문제 1 · `orders`

고객별 완료 주문을 날짜와 번호순으로 비교하세요. 직전 완료 주문보다 50 이상 증가한 건의 고객 번호, 주문 번호, 날짜, 금액, 직전 금액, 증가액을 그 순서대로 표시하고 고객·날짜·번호순으로 정렬하세요. [풀이 5쪽](/courses/practical-sql/week-06/#ko-page-5)

### 문제 2 · `orders`

마지막 완료 주문이 직전 완료 주문보다 50 이상 증가한 고객만 한 행씩 출력하세요. 날짜가 같으면 큰 번호가 최신입니다. 문제 1의 여섯 열을 고객 번호순으로 표시하세요. [풀이 9쪽](/courses/practical-sql/week-06/#ko-page-9)

### 문제 3 · `calendar_orders`

2026년 9월과 10월에 완료한 주문을 연월별로 묶어 월(YYYY-MM), 건수, 총금액을 오래된 월부터 출력하세요. 완료 주문이 있는 달만 표시하세요. [풀이 16쪽](/courses/practical-sql/week-06/#ko-page-16)

### 문제 4 · `production`

2026년 9월과 10월의 정상 기록만 사용해 공장별·연월별 수소 생산량 합계와 기록 한 건당 평균을 kg 단위로 구하세요. 공장 번호, 연월순으로 표시하세요. [풀이 18쪽](/courses/practical-sql/week-06/#ko-page-18)

### 문제 5 · `production`

101번 공장의 2026년 9월 기록을 시각순으로 읽습니다. 조회에 맞는 인덱스를 만들고 실행 계획을 확인하세요. 열 순서를 고른 이유도 설명하세요. [풀이 22쪽](/courses/practical-sql/week-06/#ko-page-22)

### 문제 6 · `production`

공장별 기간 조회도 유지하면서 모든 공장의 2026년 12월 1일 0시부터의 기록을 시각순으로 자주 조회합니다. 어떤 인덱스를 추가할지 정하고 계획을 확인하세요. [풀이 25쪽](/courses/practical-sql/week-06/#ko-page-25)

### 문제 7 · `shipments`

창고 A에서 2026년 6월에 기록한 배송의 번호, 시각, 운송비를 시간순으로 조회하세요. 이 조회에 맞는 복합 인덱스도 작성하세요. [풀이 28쪽](/courses/practical-sql/week-06/#ko-page-28)

### 문제 8 · `stock_test`

창고 번호에는 NULL과 중복을 허용하지 않고, 재고는 0 이상의 정수 kg만 허용하는 stock_test 표를 만드세요. A에 1,000 kg, B에 500 kg을 넣고 창고 수와 총량을 확인한 뒤 생성을 취소하세요. [풀이 31쪽](/courses/practical-sql/week-06/#ko-page-31)

### 문제 9 · `dispatch`

고객 101이 A에 요청한 20 kg 주문 TEST를 대기 상태로 등록하세요. 대기 중일 때만 취소하고 취소된 TEST만 삭제하세요. 각 단계의 변경 행 수를 확인한 뒤 되돌리세요. [풀이 36쪽](/courses/practical-sql/week-06/#ko-page-36)

### 문제 10 · `inventory`, `dispatch`, `receipts`

기존 창고 A의 중복, 재고 누락, 음수, 숫자로 바꿀 수 없는 문자열, 미등록 창고 X 주문, 같은 주문의 영수증 두 건을 각각 시험하세요. 어떤 조건이 거부하는지 예측하고 기존 행이 유지되는지 확인하세요. [풀이 37쪽](/courses/practical-sql/week-06/#ko-page-37)

### 문제 11 · `inventory`

A에 충분한 재고가 있을 때 B로 200 kg을 옮기는 과정을 시험하세요. 각 변경 행 수와 두 잔량을 확인하고 실습을 되돌리세요. [풀이 41쪽](/courses/practical-sql/week-06/#ko-page-41)

### 문제 12 · `inventory`

실습 중에만 B의 창고 번호를 C로 바꾸세요. A에서 200 kg을 빼고 B에 더하려 할 때 두 변경 행 수와 총량을 구하세요. 전체 작업을 취소하고 원래 총량을 확인하세요. [풀이 43쪽](/courses/practical-sql/week-06/#ko-page-43)

### 문제 13 · `inventory`

A에서 200 kg을 뺀 뒤 B의 잔량을 −1 kg으로 바꿔 오류를 내세요. 같은 연결에서 오류 직후와 전체 취소 후의 잔량을 비교하세요. 오류 후 복구 코드는 따로 실행하세요. [풀이 44쪽](/courses/practical-sql/week-06/#ko-page-44)

### 문제 14 · `inventory`

A의 초기 재고는 1,000 kg입니다. 700 kg과 600 kg을 차례로 요청하고 재고가 충분한 경우에만 차감하세요. 각 변경 행 수와 최종 잔량을 구하고 순서를 바꾸면 어떻게 되는지 예측하세요. 각 실험은 취소하세요. [풀이 51쪽](/courses/practical-sql/week-06/#ko-page-51)

### 문제 15 · `inventory`

A에 1,000 kg이 있습니다. 같은 주문의 300 kg 요청을 두 번 받습니다. 잔량 조건만 검사할 때 각 변경 행 수와 잔량을 구한 뒤 취소하세요. 한 번 주문한 경우의 기대 잔량과 비교하세요. [풀이 55쪽](/courses/practical-sql/week-06/#ko-page-55)

### 문제 16 · `dispatch`

ORD-001의 상태를 대기 중일 때만 완료로 바꾸세요. 같은 요청을 두 번 실행하고 각 변경 행 수를 비교한 뒤 되돌리세요. 재고는 바꾸지 마세요. [풀이 58쪽](/courses/practical-sql/week-06/#ko-page-58)

### 문제 17 · `dispatch`, `inventory`

대기 중인 ORD-004의 상태를 완료로 변경한 뒤 A에서 주문량 1,100 kg을 조건부 차감하세요. 실패 시 두 작업을 함께 취소하고 주문 상태와 잔량을 확인하세요. [풀이 59쪽](/courses/practical-sql/week-06/#ko-page-59)

### 문제 18 · `dispatch`, `receipts`

ORD-001과 ORD-002의 번호, 수량, 상태, 영수증의 처리 직후 잔량을 조회하세요. 영수증이 없는 주문도 표시합니다. 첫 주문, 재전송, 둘째 주문, 첫 주문 재전송 순으로 처리하면 각 응답과 실제 잔량은 어떻게 달라질까요? [풀이 61쪽](/courses/practical-sql/week-06/#ko-page-61)

### 문제 19 · `queue`

재고는 1,000 kg입니다. 접수 1번 고객 101은 700 kg, 2번 고객 102는 600 kg을 요청했습니다. 우선순위는 각각 0과 1입니다. 선착순과 높은 우선순위 우선의 두 순번을 구하고 전량 출고만 가능한 경우 잔량을 비교하세요. 동순위는 접수순입니다. [풀이 68쪽](/courses/practical-sql/week-06/#ko-page-68)
