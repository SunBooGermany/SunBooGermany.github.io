---
layout: "course-note"
title: "Week 6 · Schema constraints and controlled writes"
title_ko: "6주차 · 스키마 제약과 데이터 변경"
description: "Summarize plant output by month, compare index plans and build inventory transactions that can handle failures and retries."
description_ko: "공장별 월 생산량을 집계하고 인덱스 실행 계획을 비교합니다. 재고 이동 중 오류와 출고 요청 재전송에 대비해 트랜잭션을 설계합니다."
course_id: "practical-sql"
permalink: "/courses/practical-sql/week-06/"
updated: "2026-12-31"
material_label: "Week 6 lecture"
material_label_ko: "6주차 강의"
pdf_en: "/assets/courses/practical-sql/week-06-en.pdf"
pdf_ko: "/assets/courses/practical-sql/week-06-ko.pdf"
practice_note: "/courses/practical-sql/week-06-practice/"
lab_bundle: "/assets/courses/practical-sql/week-06-code.zip"
---

## When a dispatch request arrives twice

Warehouse A at a hydrogen plant holds 1,000 kg. A customer orders 300 kg once. The server commits the deduction, but the reply is lost. The same request arrives again.

| Event | Recorded stock (kg) | Total ordered (kg) |
| --- | ---: | ---: |
| Before processing | 1,000 | 300 |
| First deduction | 700 | 300 |
| If the retry deducts again | 400 | 300 |

The balance stays positive, yet the ledger is off by 300 kg. What must we store to recognize the same request?

<!-- lecture-page -->

## Three questions for the plant ledger

| Question | Data needed | Check |
| --- | --- | --- |
| What did we produce in October? | Time, plant, quality, mass | Sum of valid batches |
| Did a transfer finish? | Source, destination, quantity | Same total before and after |
| Has the order been filled? | Order ID, status, receipt | One deduction per order |

We model inventory records. An internal transfer has no losses or outside flows. A confirmed dispatch to a customer reduces total stock by the quantity issued.

<!-- lecture-page -->

## Review · Which order counts as the previous one?

| customer_id | order_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | 2026-10-01 | 100 | completed |
| 1 | 102 | 2026-10-02 | 500 | cancelled |
| 1 | 103 | 2026-10-03 | 180 | completed |
| 1 | 104 | 2026-10-04 | 200 | completed |
| 2 | 201 | 2026-10-01 | 300 | completed |
| 2 | 202 | 2026-10-02 | 250 | completed |
| 2 | 203 | 2026-10-02 | 320 | completed |
| 3 | 301 | 2026-10-01 | 40 | completed |

For order 103, skipping cancelled order 102 makes 101 the previous order. Within a date, the lower ID comes first.

<!-- lecture-page -->

## Which rows enter the comparison?

```sql
SELECT order_id, amount,
       LAG(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
       ) AS previous_amount
FROM orders
WHERE status = 'completed' AND customer_id = 1
ORDER BY order_date, order_id;
```

| order_id | amount | previous_amount |
| ---: | ---: | --- |
| 101 | 100 | NULL |
| 103 | 180 | 100 |
| 104 | 200 | 180 |

`LAG(amount)` looks back within the three rows that passed `WHERE`. The increases are 180 − 100 = 80 for order 103 and 200 − 180 = 20 for 104.

<!-- lecture-page -->

## Problem 1 · Orders up by at least 50

Compare completed orders by date then ID within each customer. For increases of at least 50, show customer ID, order ID, date, amount, previous amount and change. Sort by customer, date and ID.

```sql
WITH history AS (
    SELECT customer_id, order_id, order_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS previous_amount
    FROM orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount, previous_amount,
       amount - previous_amount AS amount_change
FROM history
WHERE amount - previous_amount >= 50
ORDER BY customer_id, order_date, order_id;
```

<!-- lecture-page -->

## Solution 1 · Amount versus increase

| customer_id | order_id | order_date | amount | previous_amount | amount_change |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | 103 | 2026-10-03 | 180 | 100 | 80 |
| 2 | 203 | 2026-10-02 | 320 | 250 | 70 |

Order 104 has an amount of 200 but rises by only 20. Orders 202 and 203 share a date. Comparing in ID order gives 320 − 250 = 70.

The CTE exposes `previous_amount` for the outer filter. On a first order, the previous value is `NULL`, so the comparison cannot be true.

To require a predecessor explicitly, write `previous_amount IS NOT NULL`. Close `LAG(amount)` before putting the customer and sort keys inside `OVER`.

<!-- lecture-page -->

## Counterexample · Filtering after LAG

```sql
WITH history AS (
    SELECT order_id, amount, status,
           LAG(amount) OVER (ORDER BY order_date, order_id) AS prev
    FROM orders WHERE customer_id = 1
)
SELECT order_id, amount, prev, amount - prev AS delta
FROM history WHERE status = 'completed'
ORDER BY order_id;
```

| order_id | amount | prev | delta |
| ---: | ---: | --- | --- |
| 101 | 100 | NULL | NULL |
| 103 | 180 | 500 | -320 |
| 104 | 200 | 180 | 20 |

Reading all orders for customer 1 gives order 103 a predecessor worth 500. Hiding the cancelled row later leaves 180 − 500 = −320.

<!-- lecture-page -->

## Problem 2 · An increase on the latest order

Include one row per customer whose latest completed order rose by at least 50 from its predecessor. Higher IDs are later on a tie. Show the six columns from problem 1 in customer order.

| Customer | Latest order | Previous amount | Change |
| ---: | ---: | ---: | ---: |
| 1 | 104 | 180 | 20 |
| 2 | 203 | 250 | 70 |
| 3 | 301 | NULL | NULL |

Selecting the latest row from problem 1 would start after 104 has been discarded. Determine the last completed order before testing the change.

<!-- lecture-page -->

## Solution 2 · Reading the same history in two directions

```sql
WITH history AS (
    SELECT customer_id, order_id, order_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS previous_amount,
           RANK() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rnk
    FROM orders WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount, previous_amount,
       amount - previous_amount AS amount_change
FROM history
WHERE rnk = 1 AND amount - previous_amount >= 50
ORDER BY customer_id;
```

`LAG` runs forward in time and `RANK` starts with the newest. Both see every completed order.

<!-- lecture-page -->

## Check 2 · Why only order 203 survives

| customer_id | order_id | order_date | amount | previous_amount | amount_change |
| ---: | ---: | --- | ---: | ---: | ---: |
| 2 | 203 | 2026-10-02 | 320 | 250 | 70 |

Order 103 rose by 80, but customer 1 later placed order 104. Customer 3 has only one order. Only 203 passes both filters.

`RANK()` takes no argument. Ordering by descending date and then descending unique order ID gives exactly one first place per customer.

<!-- lecture-page -->

## A shipment at 23:59:59 on the last day

| shipment_id | warehouse_id | shipped_at | shipping_cost | status |
| ---: | --- | --- | ---: | --- |
| 1 | A | 2026-06-03 09:00:00 | 30 | completed |
| 2 | A | 2026-06-27 14:30:00 | 50 | completed |
| 3 | B | 2026-07-31 23:59:59 | 60 | completed |
| 4 | A | 2026-08-01 00:00:00 | 90 | completed |
| 5 | B | 2026-07-15 11:00:00 | 80 | cancelled |

Count shipments completed in June and July. All timestamps use UTC and fixed-width `YYYY-MM-DD HH:MM:SS` text. Their text order matches their time order.

Include shipment 3 late on July 31 and exclude shipment 4 at midnight on August 1.

<!-- lecture-page -->

## Include the start and exclude the end

Use a half-open interval from June 1 up to August 1. The next period begins at August 1, so the periods never double count a shipment.

| Stored time | `<= '2026-07-31'` | `< '2026-08-01'` |
| --- | --- | --- |
| 2026-07-30 23:00:00 | Included | Included |
| 2026-07-31 00:00:00 | Excluded | Included |
| 2026-07-31 23:59:59 | Excluded | Included |
| 2026-08-01 00:00:00 | Excluded | Excluded |

The string with a space and a time suffix sorts after the date alone.

<!-- lecture-page -->

## Extracting year and month with strftime

A mnemonic for `strftime` is string, format, time. The first argument specifies the output format and the second provides the date or timestamp.

```sql
SELECT strftime('%Y', shipped_at) AS yr,
       strftime('%m', shipped_at) AS mon,
       strftime('%Y-%m', shipped_at) AS ym,
       strftime('%H:%M', shipped_at) AS hm
FROM shipments WHERE shipment_id = 3;
```

| yr | mon | ym | hm |
| --- | --- | --- | --- |
| 2026 | 07 | 2026-07 | 23:59 |

Lowercase `%m` gives the month and uppercase `%M` gives minutes. Shipment 3 was at 23:59 on July 31, so these are `07` and `59`.

<!-- lecture-page -->

## Example · Monthly cost of completed shipments

```sql
SELECT strftime('%Y-%m', shipped_at) AS shipment_month,
       COUNT(*) AS shipment_count, SUM(shipping_cost) AS total_cost
FROM shipments
WHERE status = 'completed'
  AND shipped_at >= '2026-06-01' AND shipped_at < '2026-08-01'
GROUP BY shipment_month
ORDER BY shipment_month;
```

| shipment_month | shipment_count | total_cost |
| --- | ---: | ---: |
| 2026-06 | 2 | 80 |
| 2026-07 | 1 | 60 |

The period and status tests leave shipments 1, 2 and 3. Shipments 1 and 2 share a month. June costs 30 + 50 = 80.

<!-- lecture-page -->

## Problem 3 · September and October orders

| order_id | order_date | amount | status |
| ---: | --- | ---: | --- |
| 401 | 2026-08-31 23:59:59 | 90 | completed |
| 402 | 2026-09-01 00:00:00 | 100 | completed |
| 403 | 2026-09-30 21:30:00 | 180 | completed |
| 404 | 2026-10-01 00:00:00 | 120 | completed |
| 405 | 2026-10-15 12:00:00 | 500 | cancelled |
| 406 | 2026-10-31 23:59:59 | 220 | completed |
| 407 | 2026-11-01 00:00:00 | 400 | completed |

For September and October 2026, show year-month (YYYY-MM), count and total amount of completed orders. Include only months with completed orders, earliest first.

<!-- lecture-page -->

## Solution 3 · An upper bound that keeps order 406

```sql
SELECT strftime('%Y-%m', order_date) AS order_month,
       COUNT(*) AS completed_orders, SUM(amount) AS total_amount
FROM calendar_orders
WHERE status = 'completed'
  AND order_date >= '2026-09-01' AND order_date < '2026-11-01'
GROUP BY order_month
ORDER BY order_month;
```

| order_month | completed_orders | total_amount |
| --- | ---: | ---: |
| 2026-09 | 2 | 280 |
| 2026-10 | 2 | 340 |

September totals 100 + 180 = 280. In October, exclude cancelled order 405 and add 404 and 406 for 120 + 220 = 340. Order 407 starts the next period.

<!-- lecture-page -->

## Problem 4 · Monthly production by plant

| record_id | plant_id | recorded_at | hydrogen_kg | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | 2026-09-01 10:00:00 | 100 | normal |
| 2 | 101 | 2026-09-15 12:00:00 | 150 | normal |
| 3 | 102 | 2026-09-20 14:00:00 | 200 | normal |
| 4 | 101 | 2026-10-01 09:00:00 | 120 | normal |
| 5 | 101 | 2026-10-15 11:00:00 | 300 | error |
| 6 | 102 | 2026-10-31 23:59:59 | 180 | normal |
| 7 | 102 | 2026-11-01 00:00:00 | 250 | normal |

Use only normal records from September and October 2026. Show plant, year-month, total hydrogen and mean kg per record, sorted by plant and month.

<!-- lecture-page -->

## Solution 4 · Do we need a month table?

```sql
SELECT plant_id, strftime('%Y-%m', recorded_at) AS production_month,
       SUM(hydrogen_kg) AS total_hydrogen,
       AVG(hydrogen_kg) AS avg_hydrogen
FROM production
WHERE status = 'normal'
  AND recorded_at >= '2026-09-01' AND recorded_at < '2026-11-01'
GROUP BY plant_id, production_month
ORDER BY plant_id, production_month;
```

SQLite lets us group by the alias `production_month`. No source column shares that name here, so the reference is unambiguous.

With `%m` alone, September in 2025 and 2026 both become `09`. Including the year keeps those months separate.

<!-- lecture-page -->

## Check 4 · What divides the total?

| plant_id | production_month | total_hydrogen | avg_hydrogen |
| ---: | --- | ---: | ---: |
| 101 | 2026-09 | 250 | 125 |
| 101 | 2026-10 | 120 | 120 |
| 102 | 2026-09 | 200 | 200 |
| 102 | 2026-10 | 180 | 180 |

Plant 101 has two September batches of 100 and 150 kg. The total is 250 kg and the mean is 250 ÷ 2 = 125 kg per batch. A daily average would need daily totals and a rule for counting days.

Swapping the two `GROUP BY` columns yields the same four groups. `ORDER BY` controls the display order.

<!-- lecture-page -->

## Looking up one month for one plant

```sql
SELECT recorded_at, hydrogen_kg
FROM production
WHERE plant_id = 101
  AND recorded_at >= '2026-09-01' AND recorded_at < '2026-10-01'
ORDER BY recorded_at;
```

| recorded_at | hydrogen_kg |
| --- | ---: |
| 2026-09-01 10:00:00 | 100 |
| 2026-09-15 12:00:00 | 150 |

The monitoring screen shows raw records regardless of status. Reading millions of rows each time we request a plant and date range would be costly even for two matches.

An index keeps search keys in order with a way back to the original row. This lets SQLite seek to a starting key and read a range.

<!-- lecture-page -->

## Which key comes first in a composite index?

The same seven records appear in two possible index orders. Each entry ends with its `record_id`.

| Plant → date → ID | Date → plant → ID |
| --- | --- |
| 101 · 09-01 · 1 | 09-01 · 101 · 1 |
| 101 · 09-15 · 2 | 09-15 · 101 · 2 |
| 101 · 10-01 · 4 | 09-20 · 102 · 3 |
| 101 · 10-15 · 5 | 10-01 · 101 · 4 |
| 102 · 09-20 · 3 | 10-15 · 101 · 5 |
| 102 · 10-31 · 6 | 10-31 · 102 · 6 |
| 102 · 11-01 · 7 | 11-01 · 102 · 7 |

The left groups plant 101 together. The right keeps all October records together across plants.

<!-- lecture-page -->

## Problem 5 · Searching by plant and time

Read September 2026 records from plant 101 in time order. Create a suitable index, inspect the query plan and justify the key order.

```sql
BEGIN;
CREATE INDEX idx_plant_time ON production(plant_id, recorded_at);
EXPLAIN QUERY PLAN
SELECT recorded_at, hydrogen_kg
FROM production
WHERE plant_id = 101
  AND recorded_at >= '2026-09-01' AND recorded_at < '2026-10-01'
ORDER BY recorded_at;
ROLLBACK;
```

Fixing the plant first puts its timestamps in order. Start with `BEGIN`, inspect the plan and use `ROLLBACK` to undo index creation so you can repeat the run.

<!-- lecture-page -->

## Three clues in the query plan

`EXPLAIN QUERY PLAN` reports the access strategy SQLite chose. Run the query separately to inspect the rows or measure time.

| Plan detail | Interpretation |
| --- | --- |
| `SCAN production` | A scan over the table |
| `SEARCH … USING INDEX` | A search restricted by index keys |
| `USE TEMP B-TREE FOR ORDER BY` | A temporary structure for sorting |

A `SCAN` can name an index when SQLite reads it in order. Look at the terms after `SEARCH` to see which keys restricted the range.

<!-- lecture-page -->

## What would indexing every column cost?

| Design | Extra indexes | On each new row |
| --- | ---: | --- |
| Separate plant, time, mass and status indexes | 4 | Add four entries |
| Combine plant and time in one key | 1 | Add one composite entry |
| Composite key plus a time index | 2 | Add two entries |

Two single-column indexes maintain separate orders. Finding plant 101 in the plant index can still leave its rows to sort by time.

Each index costs space and work on inserts. Base the choice on frequent queries.

<!-- lecture-page -->

## Problem 6 · Recent records across all plants

Keep the plant-and-period lookup. Also list records across all plants from December 1, 2026 inclusive in time order. Choose an additional index and inspect the plan.

```sql
BEGIN;
CREATE INDEX idx_plant_time ON production(plant_id, recorded_at);
CREATE INDEX idx_time ON production(recorded_at);
EXPLAIN QUERY PLAN
SELECT plant_id, recorded_at, hydrogen_kg FROM production
WHERE recorded_at >= '2026-12-01'
ORDER BY recorded_at;
ROLLBACK;
```

With no plant filter, December spans multiple plant ranges in the composite key. The time index groups those timestamps together.

<!-- lecture-page -->

## Checks 5 and 6 · Plans for 36,500 records

On a blank database, `plans.sql` creates one row per day for each of 100 plants over 365 days. These plans were observed in SQLite 3.50.4.

| Indexes | Plant 101 in September | All plants in December |
| --- | --- | --- |
| None | Scan, sort | Scan, sort |
| Plant and time separately | Plant search, sort | Time search |
| Plant-time composite | Composite search | Scan, sort |
| Composite plus time | Composite search | Time search |

The seven-row table has no December records. The larger table gives 30 and 3,100 rows respectively. Plans can vary with data, statistics and version.

<!-- lecture-page -->

## How much smaller is the range?

Plant 101 has 365 records. Only 30 are in September. Its composite index uses the plant and both date boundaries to reach those 30 entries.

A B-tree organizes sorted keys into branches. Each level narrows the search, so locating the start among N entries takes roughly `O(log N)`. Scanning K adjacent entries makes index traversal `O(log N + K)`. Table lookups and extra sorting can add work.

All four designs gave 3,555 kg for the September query and 385,950 kg for December. Changing the plan must preserve the result.

<!-- lecture-page -->

## Problem 7 · Shipments from one warehouse

Show the ID, timestamp and cost of June 2026 shipments at warehouse A in time order. Design a composite index for this query.

```sql
BEGIN;
CREATE INDEX idx_ship ON shipments(warehouse_id, shipped_at);
SELECT shipment_id, shipped_at, shipping_cost
FROM shipments
WHERE warehouse_id = 'A'
  AND shipped_at >= '2026-06-01' AND shipped_at < '2026-07-01'
ORDER BY shipped_at;
ROLLBACK;
```

| shipment_id | shipped_at | shipping_cost |
| ---: | --- | ---: |
| 1 | 2026-06-03 09:00:00 | 30 |
| 2 | 2026-06-27 14:30:00 | 50 |

Fix the warehouse, then locate the June interval. The two shipments cost 30 and 50.

<!-- lecture-page -->

## Rules for writing to the ledger

A production row represents one batch. An `inventory` row represents the current stock of one warehouse. Moving 200 kg changes two existing rows.

| warehouse_id | hydrogen_kg |
| --- | ---: |
| A | 1000 |
| B | 500 |
| Rule | Where to check |
| --- | --- |
| One row per warehouse | Primary key |
| Whole, nonnegative kg | Type and column constraints |
| Internal transfers conserve stock | Check both writes together |

<!-- lecture-page -->

## Errors the table can reject

```sql
CREATE TABLE inventory (
    warehouse_id TEXT PRIMARY KEY NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg >= 0)
) STRICT;
```

`TEXT` stores the warehouse ID and `INTEGER` holds whole kg. A `STRICT` table rejects a value that cannot be converted to its column type without loss.

`NOT NULL` prevents a missing quantity. A `CHECK` expression that evaluates to `NULL` passes, so we need both rules.

We use whole kilograms. To track grams, convert all quantities and limits to the same unit.

<!-- lecture-page -->

## Problem 8 · Define the inventory table

Create stock_test with a unique, non-NULL warehouse ID and a non-NULL stock of whole kg at least zero. Insert 1,000 kg at A and 500 kg at B. Check the count and total, then undo the exercise.

```sql
BEGIN;
CREATE TABLE stock_test (
    warehouse_id TEXT PRIMARY KEY NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg >= 0)
) STRICT;
INSERT INTO stock_test VALUES ('A',1000), ('B',500);
SELECT COUNT(*) AS warehouses, SUM(hydrogen_kg) AS total_kg
FROM stock_test;
ROLLBACK;
```

The two rows total 1,500 kg. Rolling back also undoes the table created after `BEGIN`.

<!-- lecture-page -->

## A foreign key links orders to warehouses

```sql
CREATE TABLE dispatch (
    order_id TEXT PRIMARY KEY NOT NULL,
    customer_id INTEGER NOT NULL,
    warehouse_id TEXT NOT NULL REFERENCES inventory(warehouse_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    status TEXT NOT NULL
        CHECK (status IN ('pending','completed','cancelled'))
) STRICT;
```

Each `dispatch` row is an order to issue stock. Its `warehouse_id` must refer to a registered warehouse. Quantity is positive and status is pending, completed or cancelled.

The `CHECK` limits the list of states. To prevent filling a cancelled order, the update also needs a condition on its current state.

<!-- lecture-page -->

## Is foreign key enforcement on?

```sql
PRAGMA foreign_keys = ON;
PRAGMA foreign_keys;
PRAGMA foreign_key_check;
```

The first line enables enforcement for this connection. Check that the second returns 1. Do this before starting a transaction and again on each new connection.

The last statement checks existing references. It returns no rows for the supplied data.

| Test | Expected result |
| --- | --- |
| `PRAGMA foreign_keys` | 1 |
| `PRAGMA foreign_key_check` | Zero rows |

<!-- lecture-page -->

## Why use both order and receipt numbers?

```sql
CREATE TABLE receipts (
    receipt_no INTEGER PRIMARY KEY,
    order_id TEXT NOT NULL UNIQUE REFERENCES dispatch(order_id),
    remaining_kg INTEGER NOT NULL CHECK (remaining_kg >= 0)
) STRICT;
```

A receipt has its own key, `receipt_no`. `UNIQUE` on `order_id` permits at most one receipt per order. The foreign key also checks that the order exists.

`remaining_kg` records the balance right after this order. We can replay that original reply even after other orders arrive.

<!-- lecture-page -->

## INSERT, UPDATE, DELETE and affected rows

| Operation | Example | What to check |
| --- | --- | --- |
| `INSERT` | Add a pending order | New ID and status |
| `UPDATE` | Cancel only a pending order | Number of affected rows |
| `DELETE` | Remove just the cancelled test order | Whether the row remains |

An `UPDATE` or `DELETE` applies to every matching row. Inspect the target rows first and decide how many should qualify.

`changes()` reports rows directly affected by the most recent write on this connection. Read it before the next write.

<!-- lecture-page -->

## Problem 9 · The life of a test order

Register TEST for customer 101, 20 kg from A. Cancel it only while pending, then remove only the cancelled TEST. Inspect each affected count and roll back.

```sql
BEGIN;
INSERT INTO dispatch VALUES ('TEST',101,'A',20,'pending');
SELECT changes() AS inserted;
UPDATE dispatch SET status = 'cancelled'
WHERE order_id = 'TEST' AND status = 'pending';
SELECT changes() AS cancelled;
DELETE FROM dispatch
WHERE order_id = 'TEST' AND status = 'cancelled';
SELECT changes() AS removed;
ROLLBACK;
```

Each count is 1. Repeating the update before deletion gives 0 because TEST is already cancelled.

<!-- lecture-page -->

## Problem 10 · Reject invalid input

Try a duplicate A, a missing balance, a negative balance, nonnumeric text, an order for unknown warehouse X and two receipts for the same order. Predict each rejection and check the original rows.

Turn on foreign keys and run each statement **separately**. Each should raise an error.

```sql
INSERT INTO inventory VALUES ('A',50);
```

```sql
INSERT INTO inventory VALUES ('D',NULL);
```

```sql
INSERT INTO inventory VALUES ('D',-1);
```

```sql
INSERT INTO inventory VALUES ('D','unknown');
```

<!-- lecture-page -->

## Solution 10 · What a rejected statement leaves behind

```sql
INSERT INTO dispatch VALUES ('BAD',101,'X',20,'pending');
```

```sql
INSERT INTO receipts (order_id, remaining_kg)
VALUES ('ORD-001',700), ('ORD-001',400);
```

X violates the foreign key. Both receipts belong to one statement. Under the default policy, the second value violates `UNIQUE` and undoes the first insertion too.

| Earlier input | Reason |
| --- | --- |
| A | Duplicate primary key |
| NULL | `NOT NULL` |
| −1 | `CHECK` |
| unknown | Cannot convert to integer in a `STRICT` table |

<!-- lecture-page -->

## Two checks for a 200 kg transfer

Transfer 200 kg from A to B. The debit and credit touch different rows but describe a single movement.

| Stage | A (kg) | B (kg) | Total (kg) |
| --- | ---: | ---: | ---: |
| Initial | 1,000 | 500 | 1,500 |
| After debit | 800 | 500 | 1,300 |
| After credit | 800 | 700 | 1,500 |

Every balance must be nonnegative and the final total must equal the initial total. Even the intermediate state passes the balance check.

<!-- lecture-page -->

## One transaction for both writes

Start with `BEGIN`. Verify both writes before committing with `COMMIT`. If either fails, use `ROLLBACK` to undo all uncommitted changes.

| ACID | In this transfer |
| --- | --- |
| Atomicity | Commit both changes or undo both. |
| Consistency | Enforce constraints and preserve the transfer rules. |
| Isolation | Other ordinary connections cannot see the uncommitted debit. |
| Durability | With durable settings, committed balances survive restart. |

Atomicity alone cannot establish that the destination exists or that mass is conserved.

<!-- lecture-page -->

## Problem 11 · Check both sides of a transfer

Rehearse a 200 kg transfer from A to B, provided A has enough. Check each affected count and both balances, then undo the rehearsal.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 200
WHERE warehouse_id = 'A' AND hydrogen_kg >= 200;
SELECT changes() AS debited;
UPDATE inventory SET hydrogen_kg = hydrogen_kg + 200
WHERE warehouse_id = 'B';
SELECT changes() AS credited;
SELECT warehouse_id, hydrogen_kg FROM inventory ORDER BY warehouse_id;
ROLLBACK;
```

Each count is 1. The balances reach 800 and 700 kg. The last line restores 1,000 and 500 kg.

<!-- lecture-page -->

## Problem 12 · What if B is missing?

Temporarily rename B to C. Debit 200 kg from A and try to credit B. Check both row counts and the total, roll back the transaction and verify the starting total.

| Step | A (kg) | B | C (kg) | Total (kg) |
| --- | ---: | --- | ---: | ---: |
| Renamed | 1,000 | Missing | 500 | 1,500 |
| Debited A | 800 | Missing | 500 | 1,300 |
| Tried B | 800 | Missing | 500 | 1,300 |

An update matching no rows can still finish successfully. Committing now would lose 200 kg from the ledger.

<!-- lecture-page -->

## Solution 12 · A zero count can mean failure

```sql
BEGIN;
UPDATE inventory SET warehouse_id = 'C' WHERE warehouse_id = 'B';
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 200
WHERE warehouse_id = 'A' AND hydrogen_kg >= 200;
SELECT changes() AS debited;
UPDATE inventory SET hydrogen_kg = hydrogen_kg + 200
WHERE warehouse_id = 'B';
SELECT changes() AS credited;
SELECT SUM(hydrogen_kg) AS before_rollback FROM inventory;
ROLLBACK;
SELECT SUM(hydrogen_kg) AS restored FROM inventory;
```

The debit affects one row and the credit affects zero. `ROLLBACK` undoes the debit and the rename, restoring 1,500 kg.

<!-- lecture-page -->

## Problem 13 · Failure on the second write

Debit 200 kg from A, then try to set B to −1 kg. In the same connection compare balances immediately after the error and after rollback. Run the recovery block separately.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 200
WHERE warehouse_id = 'A' AND hydrogen_kg >= 200;
SELECT changes() AS debited;
UPDATE inventory SET hydrogen_kg = -1 WHERE warehouse_id = 'B';
```

The last statement violates `CHECK`. This exercise uses SQLite’s default `ABORT` behavior. Run the recovery block before closing the connection.

<!-- lecture-page -->

## Solution 13 · Statement failure and transaction rollback

```sql
SELECT warehouse_id, hydrogen_kg FROM inventory ORDER BY warehouse_id;
ROLLBACK;
SELECT warehouse_id, hydrogen_kg FROM inventory ORDER BY warehouse_id;
```

| Observation | A (kg) | B (kg) | Total (kg) |
| --- | ---: | ---: | ---: |
| After the constraint error | 800 | 500 | 1,300 |
| After rollback | 1,000 | 500 | 1,500 |

Only the failed statement was undone. The debit remains in the open transaction. On an exception, check whether a transaction remains active and roll it back.

<!-- lecture-page -->

## Connecting to the practice database from Python

```python
from contextlib import contextmanager
import sqlite3


def connect(path, timeout=2.0):
    db = sqlite3.connect(path, timeout=timeout, isolation_level=None)
    db.execute("PRAGMA foreign_keys = ON")
    if db.execute("PRAGMA foreign_keys").fetchone() != (1,):
        db.close()
        raise RuntimeError("Foreign keys unavailable")
    return db
```

`connect` takes a file path or an in-memory database name. With `isolation_level=None` and the default legacy transaction mode, our code starts and ends transactions with SQL.

Check that the row from `fetchone()` is `(1,)`. Stop if foreign keys are disabled.

<!-- lecture-page -->

## When Python commits a change

```python
@contextmanager
def write(db):
    db.execute("BEGIN IMMEDIATE")
    try:
        yield
        db.execute("COMMIT")
    except BaseException:
        if db.in_transaction:
            db.execute("ROLLBACK")
        raise
```

In `operations.py`, `write` requests a write transaction up front with `BEGIN IMMEDIATE`. At `yield`, Python runs the work inside `with write(db)`.

A clean exit commits. On failure, the code rolls back any open transaction and passes the exception on. Approve a dispatch only after the commit succeeds.

<!-- lecture-page -->

## Checking for exactly one affected row

```python
def require_one(cursor):
    if cursor.rowcount != 1:
        raise ValueError("Expected one affected row")


def debit(db, warehouse, kg):
    if type(kg) is not int or kg <= 0:
        raise ValueError("Expected positive whole kg")
    cur = db.execute("""
        UPDATE inventory SET hydrogen_kg = hydrogen_kg - ?
        WHERE warehouse_id = ? AND hydrogen_kg >= ?
    """, (kg, warehouse, kg))
    require_one(cur)
```

The three `?` placeholders take quantity, warehouse and quantity again. For `(200, 'A', 200)`, A must have at least 200 kg to allow the debit.

A `cursor.rowcount` of 0 can mean a missing warehouse or insufficient stock. The count alone cannot distinguish them.

<!-- lecture-page -->

## Committing both sides together

```python
def transfer(db, src, dst, kg):
    if src == dst:
        raise ValueError("Choose distinct warehouses")
    with write(db):
        debit(db, src, kg)
        require_one(db.execute("""
            UPDATE inventory SET hydrogen_kg = hydrogen_kg + ?
            WHERE warehouse_id = ?
        """, (kg, dst)))
```

For `transfer(db, 'A', 'B', 200)`, a successful transfer commits 800 and 700 kg. A missing B raises an exception on the credit and `write` also reverses the debit.

The code rejects a transfer to the same warehouse and a nonpositive amount. Either could otherwise pass a row-count check.

<!-- lecture-page -->

## When two customers both read 1,000 kg

Suppose each program reads stock, calculates a balance and stores that number later. The reads and writes run as separate transactions.

| Step | First request | Second request | DB stock (kg) |
| ---: | --- | --- | ---: |
| 1 | Read 1,000 | Read 1,000 | 1,000 |
| 2 | 1,000 − 700 = 300 | 1,000 − 600 = 400 | 1,000 |
| 3 | Write 300 | Wait | 300 |
| 4 | Done | Write 400 | 400 |

This race lets the second write overwrite the first, a lost update. Approving both requests would promise 300 kg more than the stock on hand.

<!-- lecture-page -->

## Problem 14 · Two competing requests

Start A at 1,000 kg. Request 700 kg then 600 kg, deducting only if stock is sufficient. Check each affected count and the remaining stock. Predict the reverse order. Roll back each test.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 700
WHERE warehouse_id = 'A' AND hydrogen_kg >= 700;
SELECT changes() AS first_request;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 600
WHERE warehouse_id = 'A' AND hydrogen_kg >= 600;
SELECT changes() AS second_request;
SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A';
ROLLBACK;
```

This uses one connection to test the order. The next experiment checks locking with two connections.

<!-- lecture-page -->

## Solution 14 · What if the second client saw stale stock?

| Requests (kg) | First count | Second count | Final kg |
| --- | ---: | ---: | ---: |
| 700 → 600 | 1 | 0 | 300 |
| 600 → 700 | 1 | 0 | 400 |

The second client might still display 1,000 kg. A conditional `UPDATE` checks the database value when it runs. On a fresh attempt after the first request commits 700 kg, the test 300 ≥ 600 is false.

An exact match passes `>=` and leaves zero stock.

<!-- lecture-page -->

## A busy database or zero affected rows?

SQLite allows one writer at a time per database. In the lab the first connection holds a write transaction and the second uses a zero timeout.

| Second connection | Meaning and action |
| --- | --- |
| `SQLITE_BUSY` | Could not acquire the write lock. Retry in a fresh transaction after release. |
| `rowcount = 0` | The statement ran and no row qualified. |
| `rowcount = 1` | One row qualified. Wait for a successful commit before approval. |

Do not report a lock error as a stock shortage. Bound retries and wait times.

<!-- lecture-page -->

## Three outcomes with two connections

In `demo.py` two connections open the same temporary file. The second connection initially reads 1,000 kg. After the first releases its lock, the second retries the conditional debit.

| First connection | Next request | Stock at retry (kg) | Final kg |
| --- | ---: | ---: | ---: |
| Commit 700 kg | 600 kg | 300 | 300 |
| Commit 600 kg | 700 kg | 400 | 400 |
| Roll back 700 kg | 600 kg | 1,000 | 400 |

Only the rollback restores 1,000 kg and lets the second deduction succeed.

<!-- lecture-page -->

## Problem 15 · Retrying the same request

A holds 1,000 kg. Submit the same 300 kg order twice, checking only the available balance. Inspect both counts and the balance, then roll back. Compare with the expected balance for one order.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 300
WHERE warehouse_id = 'A' AND hydrogen_kg >= 300;
SELECT changes() AS first_request;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 300
WHERE warehouse_id = 'A' AND hydrogen_kg >= 300;
SELECT changes() AS retry;
SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A';
ROLLBACK;
```

Each request affects one row. The balance is 1,000 − 300 − 300 = 400 kg.

<!-- lecture-page -->

## Distinguishing a retry from another order

The same customer requests 300 kg twice, five seconds apart. Customer, quantity and timestamps alone cannot tell us why.

| Scenario | Initial ID | Next ID | Deducted kg |
| --- | --- | --- | ---: |
| Retry after a lost reply | ORD-001 | ORD-001 | 300 |
| Another order of equal size | ORD-001 | ORD-002 | 600 |

Assign the ID when creating the order and reuse it on retries. **Idempotency** means repeating a request has the same effect on the ledger as processing it once.

<!-- lecture-page -->

## Is a unique order ID enough?

| order_id | customer_id | warehouse_id | quantity | status |
| --- | ---: | --- | ---: | --- |
| ORD-001 | 101 | A | 300 | pending |
| ORD-002 | 101 | A | 300 | pending |
| ORD-003 | 103 | A | 500 | cancelled |
| ORD-004 | 104 | A | 1100 | pending |

Orders are registered in advance. If two programs each read `pending` for `ORD-001` and both deduct 300 kg, the single order row has caused two deductions.

Test whether the order is still pending **inside the update**. Keep the state transition and stock deduction in one transaction.

<!-- lecture-page -->

## Problem 16 · Attempt the same transition twice

Change ORD-001 to completed only if still pending. Repeat the same transition, compare the counts and roll back. Leave stock untouched in this test.

```sql
BEGIN;
UPDATE dispatch SET status = 'completed'
WHERE order_id = 'ORD-001' AND status = 'pending';
SELECT changes() AS claimed;
UPDATE dispatch SET status = 'completed'
WHERE order_id = 'ORD-001' AND status = 'pending';
SELECT changes() AS repeated;
ROLLBACK;
```

The counts are 1 then 0. On zero, stop before debiting. Distinguish an existing completion from a cancellation or unknown order.

<!-- lecture-page -->

## Problem 17 · Insufficient stock after a state change

Mark pending ORD-004 completed, then try to deduct its 1,100 kg from A if available. On failure undo both operations and check the order state and balance.

```sql
BEGIN;
UPDATE dispatch SET status = 'completed'
WHERE order_id = 'ORD-004' AND status = 'pending';
SELECT changes() AS claimed;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 1100
WHERE warehouse_id = 'A' AND hydrogen_kg >= 1100;
SELECT changes() AS debited;
ROLLBACK;
SELECT status FROM dispatch WHERE order_id = 'ORD-004';
SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A';
```

<!-- lecture-page -->

## Solution 17 · A provisional status and a commit

| Step | State on this connection | Stock (kg) | Affected |
| --- | --- | ---: | ---: |
| Start | pending | 1,000 | — |
| Change status | completed | 1,000 | 1 |
| Attempt debit | completed | 1,000 | 0 |
| Roll back | pending | 1,000 | — |

A zero count on the debit requires undoing the first update too. Committing status early would make a retry look successful even though stock never changed.

<!-- lecture-page -->

## Problem 18 · A lost reply and the original receipt

Show ID, quantity, status and the balance on the receipt for ORD-001 and ORD-002, including orders with no receipt. Predict each reply and current balance for the first order, its retry, the second order and another retry of the first.

```sql
SELECT d.order_id, d.quantity, d.status, r.remaining_kg
FROM dispatch AS d
LEFT JOIN receipts AS r ON r.order_id = d.order_id
WHERE d.order_id IN ('ORD-001','ORD-002')
ORDER BY d.order_id;
```

| order_id | quantity | status | remaining_kg |
| --- | ---: | --- | --- |
| ORD-001 | 300 | pending | NULL |
| ORD-002 | 300 | pending | NULL |

Both orders start pending. The `LEFT JOIN` retains both even before receipts exist.

<!-- lecture-page -->

## Solution 18 · Verify the ID and the request

```python
def issue(db, key, customer, warehouse, kg):
    if type(kg) is not int or kg <= 0 or type(customer) is not int:
        raise ValueError("Invalid quantity or customer")
    with write(db):
        row = db.execute("""
            SELECT customer_id, warehouse_id, quantity, status
            FROM dispatch WHERE order_id = ?
        """, (key,)).fetchone()
        if row is None or row[:3] != (customer, warehouse, kg):
            raise ValueError("Unknown order or payload mismatch")
```

`key` stays fixed across retries. `row[:3]` holds the original customer, warehouse and quantity. Reject reuse of the ID if any of the three differs.

For example, changing ORD-001 from 300 to 250 kg produces an error.

<!-- lecture-page -->

## What does a completed order return?

```python
        if row[3] == "completed":
            saved = db.execute("""
                SELECT remaining_kg FROM receipts WHERE order_id = ?
            """, (key,)).fetchone()
            if saved is None:
                raise ValueError("Missing receipt")
            return saved[0]
```

On a completed order, read the saved balance. A missing receipt indicates inconsistent records. Raise an error and stop before another deduction.

The receipt for ORD-001 may say 700 kg while the live balance is 400 kg. They describe different points in time.

<!-- lecture-page -->

## Save the state, debit and receipt together

```python
        require_one(db.execute("""
            UPDATE dispatch SET status = 'completed'
            WHERE order_id = ? AND status = 'pending'
        """, (key,)))
        debit(db, warehouse, kg)
        left = db.execute("""
            SELECT hydrogen_kg FROM inventory WHERE warehouse_id = ?
        """, (warehouse,)).fetchone()[0]
        require_one(db.execute("""
            INSERT INTO receipts (order_id, remaining_kg)
            VALUES (?, ?)
        """, (key, left)))
    return left
```

Only a pending order can change. The `with` block commits after the debit and receipt both succeed. An exception rolls back the whole operation.

<!-- lecture-page -->

## Try it · Change the order of the requests

```python
from pathlib import Path
from operations import connect, issue

db = connect(":memory:")
db.executescript(Path("setup.sql").read_text(encoding="utf-8"))
for key in ["ORD-001", "ORD-001", "ORD-002", "ORD-001"]:
    reply = issue(db, key, 101, "A", 300)
    live = db.execute("""
        SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A'
    """).fetchone()[0]
    print(key, reply, live)
db.close()
```

Run `python retry.py` from the extracted folder. Each run starts with a fresh in-memory database. It prints the order ID, balance on its receipt and current balance.

Change the list to `["ORD-002", "ORD-001", "ORD-002"]`. What are the last two numbers on the final line?

<!-- lecture-page -->

## Check 18 · Original reply versus current balance

| Request | Reply (kg) | Stock now (kg) | Receipts |
| --- | ---: | ---: | ---: |
| ORD-001 | 700 | 700 | 1 |
| Retry ORD-001 | 700 | 700 | 1 |
| ORD-002 | 400 | 400 | 2 |
| Retry ORD-001 again | 700 | 400 | 2 |

The fourth reply replays the first order’s result. Query current inventory separately for a live balance.

With the revised list, the last two numbers are again 700 and 400. This time ORD-002 went first and its receipt records 700 kg.

In a separate run, two connections submitted ORD-001 concurrently. Both returned 700 kg. There was one receipt and a single 300 kg debit.

<!-- lecture-page -->

## Does a single writer guarantee first come, first served?

| Requirement | Rule to implement |
| --- | --- |
| Avoid overselling | Conditional debit and confirmed commit |
| Fill the earliest request first | Queue by intake sequence |
| Serve priority customers first | Priority, then intake sequence |

The connection that acquires the writer lock first may represent a later request. For first-come service, record the intake sequence and use it to decide who is served.

<!-- lecture-page -->

## Problem 19 · Which customer receives stock?

Stock is 1,000 kg. Ticket 1 is customer 101 requesting 700 kg at priority 0. Ticket 2 is customer 102 requesting 600 kg at priority 1. Compute arrival order and higher-priority-first order, breaking ties by ticket. Compare balances for whole orders only.

```sql
WITH queue(ticket, customer, kg, priority) AS (
    VALUES (1,101,700,0), (2,102,600,1)
)
SELECT ticket, customer, kg,
       ROW_NUMBER() OVER (ORDER BY ticket) AS fifo,
       ROW_NUMBER() OVER (ORDER BY priority DESC, ticket) AS by_priority
FROM queue
ORDER BY ticket;
```

`queue` is local to this query. `ticket` records arrival order and higher `priority` values go first.

<!-- lecture-page -->

## Solution 19 · Choose the order, then test stock

| ticket | customer | kg | fifo | by_priority |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 101 | 700 | 1 | 2 |
| 2 | 102 | 600 | 2 | 1 |

First come, first served issues 700 kg to 101 and leaves 300 kg. Priority first issues 600 kg to 102 and leaves 400 kg. Neither balance covers the other order in full.

The query only ranks requests. A real queue must coordinate selection and claiming so two workers cannot take the same order.

<!-- lecture-page -->

## Review · What evidence would settle each case?

**1.** A valid October 31 record at 23:59:59 is missing from the monthly report. What upper bound would you use for timestamp text?

**2.** A transfer debits one row and credits zero. There is no SQL exception and all balances are positive. Should it commit?

**3.** A customer retries a 300 kg order with the same ID after losing the response. There are still 700 kg available. What should you check first?

<!-- lecture-page -->

## Review answers · Boundaries, counts and history

**1.** Use `recorded_at < '2026-11-01'` to keep the last instant of October and exclude midnight on November 1.

**2.** Roll back. Zero credited rows leave the transfer incomplete. A debit alone takes the total from 1,500 to 1,300 kg.

**3.** Match the stored customer, warehouse and quantity. Replay the receipt for a completed order. For a pending one, commit the conditional state change and the debit together.

<!-- lecture-page -->

## Exercises and references · Queries and constraints

The [Week 6 exercises and code](https://sunboogermany.github.io/courses/practical-sql/week-06-practice/) include the data and worked solutions. Use SQLite 3.37 or later.

- [Window Functions](https://www.sqlite.org/windowfunctions.html) · Inputs to `LAG` and ranking
- [Date And Time Functions](https://www.sqlite.org/lang_datefunc.html) · Time formats and `strftime`
- [Query Planning](https://www.sqlite.org/queryplanner.html) · Single-column and composite indexes
- [EXPLAIN QUERY PLAN](https://www.sqlite.org/eqp.html) · Searches and temporary sorting
- [CREATE TABLE](https://www.sqlite.org/lang_createtable.html) · [STRICT Tables](https://www.sqlite.org/stricttables.html) · Types and constraints
- [Foreign Key Support](https://www.sqlite.org/foreignkeys.html) · Enabling checks per connection

<!-- lecture-page -->

## References · Transactions and concurrency

- [SQLite · Transaction](https://www.sqlite.org/lang_transaction.html) · Beginning, committing and rolling back writes, lock conflicts
- [SQLite · Isolation](https://www.sqlite.org/isolation.html) · Visibility across connections and serialization of writes
- [SQLite · ON CONFLICT](https://www.sqlite.org/lang_conflict.html) · Effects of constraint failures on earlier statements
- [SQLite · Changes](https://www.sqlite.org/c3ref/changes.html) · Which affected rows count
- [Python · sqlite3](https://docs.python.org/3/library/sqlite3.html) · Connections, parameters, `rowcount` and exceptions

The exercises cover stock and order records inside one database. A database rollback cannot reverse physical dispatch or an external payment. Verify those effects separately.

<!-- ko -->

## 출고 요청이 두 번 도착하면

수소 공장 A 창고에 1,000 kg이 있습니다. 고객은 300 kg을 한 번 주문했고, 서버는 차감을 확정했습니다. 그런데 성공 응답이 도착하지 않아 같은 요청이 다시 들어왔습니다.

| 시점 | 전산 재고(kg) | 고객이 주문한 총량(kg) |
| --- | ---: | ---: |
| 처리 전 | 1,000 | 300 |
| 최초 차감 | 700 | 300 |
| 재전송도 차감하면 | 400 | 300 |

잔량은 매번 0 이상입니다. 그래도 장부는 300 kg 어긋납니다. 어떤 정보를 저장해야 같은 요청을 알아볼 수 있을까요?

<!-- lecture-page -->

## 공장 운영 기록에서 확인할 세 가지

| 질문 | 필요한 정보 | 검산 기준 |
| --- | --- | --- |
| 10월에 얼마를 생산했나? | 시각, 공장, 판정, 생산량 | 정상 기록의 합 |
| 창고 간 이동이 끝났나? | 출고·입고 창고와 수량 | 이동 전후 총량 일치 |
| 이미 처리한 주문인가? | 주문 번호, 상태, 처리 결과 | 주문당 한 번 차감 |

이 실습은 재고 장부를 다룹니다. 창고 간 이동 중 손실이나 외부 반출입은 없다고 가정합니다. 고객 출고가 확정될 때는 출고량만큼 총재고가 줄어야 합니다.

<!-- lecture-page -->

## 복습 · 직전 완료 주문의 기준

| customer_id | order_id | order_date | amount | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | 2026-10-01 | 100 | completed |
| 1 | 102 | 2026-10-02 | 500 | cancelled |
| 1 | 103 | 2026-10-03 | 180 | completed |
| 1 | 104 | 2026-10-04 | 200 | completed |
| 2 | 201 | 2026-10-01 | 300 | completed |
| 2 | 202 | 2026-10-02 | 250 | completed |
| 2 | 203 | 2026-10-02 | 320 | completed |
| 3 | 301 | 2026-10-01 | 40 | completed |

고객 1의 103번 주문을 비교할 때 취소된 102번을 건너뛰면 101번이 직전 주문입니다. 날짜가 같으면 작은 주문 번호가 먼저입니다.

<!-- lecture-page -->

## 비교할 행을 먼저 정하는 이유

```sql
SELECT order_id, amount,
       LAG(amount) OVER (
           PARTITION BY customer_id ORDER BY order_date, order_id
       ) AS previous_amount
FROM orders
WHERE status = 'completed' AND customer_id = 1
ORDER BY order_date, order_id;
```

| order_id | amount | previous_amount |
| ---: | ---: | --- |
| 101 | 100 | NULL |
| 103 | 180 | 100 |
| 104 | 200 | 180 |

`WHERE`를 통과한 세 행에서 `LAG(amount)`가 직전 금액을 읽습니다. 103번의 증가액은 180 − 100 = 80이고 104번은 200 − 180 = 20입니다.

<!-- lecture-page -->

## 문제 1 · 직전보다 50 이상 증가한 주문

고객별 완료 주문을 날짜와 번호순으로 비교하세요. 직전 완료 주문보다 50 이상 증가한 건의 고객 번호, 주문 번호, 날짜, 금액, 직전 금액, 증가액을 그 순서대로 표시하고 고객·날짜·번호순으로 정렬하세요.

```sql
WITH history AS (
    SELECT customer_id, order_id, order_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS previous_amount
    FROM orders
    WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount, previous_amount,
       amount - previous_amount AS amount_change
FROM history
WHERE amount - previous_amount >= 50
ORDER BY customer_id, order_date, order_id;
```

<!-- lecture-page -->

## 문제 1 풀이 · 금액과 증가액의 차이

| customer_id | order_id | order_date | amount | previous_amount | amount_change |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | 103 | 2026-10-03 | 180 | 100 | 80 |
| 2 | 203 | 2026-10-02 | 320 | 250 | 70 |

104번은 금액이 200이어도 증가액이 20이라 빠집니다. 같은 날 완료된 202번과 203번은 주문 번호순으로 비교합니다. 320 − 250 = 70입니다.

CTE가 `previous_amount`를 만들면 바깥 쿼리에서 차이를 검사할 수 있습니다. 첫 주문은 직전 값이 `NULL`이라 비교가 참이 되지 않습니다.

직전 값이 있는 행을 명시하려면 `previous_amount IS NOT NULL`을 씁니다. `LAG(amount)`의 괄호를 닫은 뒤 `OVER` 안에 고객과 정렬 조건을 적습니다.

<!-- lecture-page -->

## 반례 · 취소된 주문을 뒤늦게 빼면

```sql
WITH history AS (
    SELECT order_id, amount, status,
           LAG(amount) OVER (ORDER BY order_date, order_id) AS prev
    FROM orders WHERE customer_id = 1
)
SELECT order_id, amount, prev, amount - prev AS delta
FROM history WHERE status = 'completed'
ORDER BY order_id;
```

| order_id | amount | prev | delta |
| ---: | ---: | --- | --- |
| 101 | 100 | NULL | NULL |
| 103 | 180 | 500 | -320 |
| 104 | 200 | 180 | 20 |

고객 1의 전체 주문을 먼저 읽으면 103번의 직전 값은 500입니다. 취소 행을 숨긴 뒤에도 180 − 500 = −320으로 남습니다.

<!-- lecture-page -->

## 문제 2 · 마지막 주문에서 50 이상 증가한 고객

마지막 완료 주문이 직전 완료 주문보다 50 이상 증가한 고객만 한 행씩 출력하세요. 날짜가 같으면 큰 번호가 최신입니다. 문제 1의 여섯 열을 고객 번호순으로 표시하세요.

| 고객 | 최신 주문 | 직전 금액 | 증가액 |
| ---: | ---: | ---: | ---: |
| 1 | 104 | 180 | 20 |
| 2 | 203 | 250 | 70 |
| 3 | 301 | NULL | NULL |

문제 1의 결과에서 최신 행을 고르면 104번은 이미 없습니다. 먼저 각 고객의 마지막 주문을 정해야 합니다.

<!-- lecture-page -->

## 문제 2 풀이 · 두 방향으로 읽는 주문 기록

```sql
WITH history AS (
    SELECT customer_id, order_id, order_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id ORDER BY order_date, order_id
           ) AS previous_amount,
           RANK() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC, order_id DESC
           ) AS rnk
    FROM orders WHERE status = 'completed'
)
SELECT customer_id, order_id, order_date, amount, previous_amount,
       amount - previous_amount AS amount_change
FROM history
WHERE rnk = 1 AND amount - previous_amount >= 50
ORDER BY customer_id;
```

`LAG`는 시간순, `RANK`는 최신순입니다. 두 계산 모두 완료 주문 전체를 봅니다.

<!-- lecture-page -->

## 문제 2 검산 · 203번만 남는 이유

| customer_id | order_id | order_date | amount | previous_amount | amount_change |
| ---: | ---: | --- | ---: | ---: | ---: |
| 2 | 203 | 2026-10-02 | 320 | 250 | 70 |

고객 1의 103번은 80 증가했지만 그 뒤에 104번이 있습니다. 고객 3의 301번은 첫 주문입니다. 두 조건을 모두 만족하는 주문은 203번입니다.

`RANK()`는 인자를 받지 않습니다. 날짜 뒤에 고유한 주문 번호까지 내림차순으로 넣었으므로 1위는 고객마다 한 건입니다.

<!-- lecture-page -->

## 월말 23시 59분 59초의 배송

| shipment_id | warehouse_id | shipped_at | shipping_cost | status |
| ---: | --- | --- | ---: | --- |
| 1 | A | 2026-06-03 09:00:00 | 30 | completed |
| 2 | A | 2026-06-27 14:30:00 | 50 | completed |
| 3 | B | 2026-07-31 23:59:59 | 60 | completed |
| 4 | A | 2026-08-01 00:00:00 | 90 | completed |
| 5 | B | 2026-07-15 11:00:00 | 80 | cancelled |

6월과 7월에 완료한 배송을 셉니다. 시각은 모두 UTC 기준이며 `YYYY-MM-DD HH:MM:SS` 형식의 텍스트입니다. 이 형식에서는 문자열 순서가 시간순과 같습니다.

7월 31일 밤의 3번은 포함하고 8월 1일 자정의 4번은 제외해야 합니다.

<!-- lecture-page -->

## 기간의 시작은 포함하고 끝은 제외하기

6월 1일 이상, 8월 1일 미만인 반개구간을 사용합니다. 바로 다음 기간은 8월 1일에 시작하므로 같은 건이 두 달에 걸쳐 잡히지 않습니다.

| 저장된 시각 | `<= '2026-07-31'` | `< '2026-08-01'` |
| --- | --- | --- |
| 2026-07-30 23:00:00 | 포함 | 포함 |
| 2026-07-31 00:00:00 | 제외 | 포함 |
| 2026-07-31 23:59:59 | 제외 | 포함 |
| 2026-08-01 00:00:00 | 제외 | 제외 |

날짜 뒤에 공백과 시각이 붙은 문자열은 날짜만 적은 문자열보다 큽니다.

<!-- lecture-page -->

## strftime으로 날짜에서 연월 읽기

함수 이름은 `str`(문자열), `f`(형식), `time`(시각)으로 나눠 기억하면 쉽습니다. 첫 인자에 출력 형식, 둘째 인자에 날짜나 시각을 씁니다.

```sql
SELECT strftime('%Y', shipped_at) AS yr,
       strftime('%m', shipped_at) AS mon,
       strftime('%Y-%m', shipped_at) AS ym,
       strftime('%H:%M', shipped_at) AS hm
FROM shipments WHERE shipment_id = 3;
```

| yr | mon | ym | hm |
| --- | --- | --- | --- |
| 2026 | 07 | 2026-07 | 23:59 |

`%m`은 월이고 `%M`은 분입니다. 3번 배송은 7월 31일 23시 59분이라 각각 `07`과 `59`가 나옵니다.

<!-- lecture-page -->

## 예제 · 완료한 배송의 월별 운송비

```sql
SELECT strftime('%Y-%m', shipped_at) AS shipment_month,
       COUNT(*) AS shipment_count, SUM(shipping_cost) AS total_cost
FROM shipments
WHERE status = 'completed'
  AND shipped_at >= '2026-06-01' AND shipped_at < '2026-08-01'
GROUP BY shipment_month
ORDER BY shipment_month;
```

| shipment_month | shipment_count | total_cost |
| --- | ---: | ---: |
| 2026-06 | 2 | 80 |
| 2026-07 | 1 | 60 |

먼저 기간과 상태를 검사해 1, 2, 3번을 남깁니다. 그다음 연월이 같은 1, 2번의 운송비를 더하면 6월 합계는 30 + 50 = 80입니다.

<!-- lecture-page -->

## 문제 3 · 9월과 10월의 완료 주문

| order_id | order_date | amount | status |
| ---: | --- | ---: | --- |
| 401 | 2026-08-31 23:59:59 | 90 | completed |
| 402 | 2026-09-01 00:00:00 | 100 | completed |
| 403 | 2026-09-30 21:30:00 | 180 | completed |
| 404 | 2026-10-01 00:00:00 | 120 | completed |
| 405 | 2026-10-15 12:00:00 | 500 | cancelled |
| 406 | 2026-10-31 23:59:59 | 220 | completed |
| 407 | 2026-11-01 00:00:00 | 400 | completed |

2026년 9월과 10월에 완료한 주문을 연월별로 묶어 월(YYYY-MM), 건수, 총금액을 오래된 월부터 출력하세요. 완료 주문이 있는 달만 표시하세요.

<!-- lecture-page -->

## 문제 3 풀이 · 주문 406번을 포함하는 상한

```sql
SELECT strftime('%Y-%m', order_date) AS order_month,
       COUNT(*) AS completed_orders, SUM(amount) AS total_amount
FROM calendar_orders
WHERE status = 'completed'
  AND order_date >= '2026-09-01' AND order_date < '2026-11-01'
GROUP BY order_month
ORDER BY order_month;
```

| order_month | completed_orders | total_amount |
| --- | ---: | ---: |
| 2026-09 | 2 | 280 |
| 2026-10 | 2 | 340 |

9월은 100 + 180 = 280입니다. 10월은 취소된 405번을 빼고 404번과 406번을 더해 120 + 220 = 340입니다. 407번은 다음 기간의 첫 주문입니다.

<!-- lecture-page -->

## 문제 4 · 공장별 월 생산량과 평균

| record_id | plant_id | recorded_at | hydrogen_kg | status |
| ---: | ---: | --- | ---: | --- |
| 1 | 101 | 2026-09-01 10:00:00 | 100 | normal |
| 2 | 101 | 2026-09-15 12:00:00 | 150 | normal |
| 3 | 102 | 2026-09-20 14:00:00 | 200 | normal |
| 4 | 101 | 2026-10-01 09:00:00 | 120 | normal |
| 5 | 101 | 2026-10-15 11:00:00 | 300 | error |
| 6 | 102 | 2026-10-31 23:59:59 | 180 | normal |
| 7 | 102 | 2026-11-01 00:00:00 | 250 | normal |

2026년 9월과 10월의 정상 기록만 사용해 공장별·연월별 수소 생산량 합계와 기록 한 건당 평균을 kg 단위로 구하세요. 공장 번호, 연월순으로 표시하세요.

<!-- lecture-page -->

## 문제 4 풀이 · 연월을 별도 표에 저장해야 할까?

```sql
SELECT plant_id, strftime('%Y-%m', recorded_at) AS production_month,
       SUM(hydrogen_kg) AS total_hydrogen,
       AVG(hydrogen_kg) AS avg_hydrogen
FROM production
WHERE status = 'normal'
  AND recorded_at >= '2026-09-01' AND recorded_at < '2026-11-01'
GROUP BY plant_id, production_month
ORDER BY plant_id, production_month;
```

SQLite에서는 `SELECT`에서 붙인 `production_month`라는 이름을 그룹 기준으로 쓸 수 있습니다. 입력 표에 같은 이름의 열이 없으므로 여기서는 의미가 분명합니다.

`%m`만 쓰면 2025년 9월과 2026년 9월 모두 `09`입니다. 연도가 바뀌는 보고서에서도 두 달을 구분하려고 `%Y-%m`을 씁니다.

<!-- lecture-page -->

## 문제 4 검산 · 평균의 분모는 몇 개인가?

| plant_id | production_month | total_hydrogen | avg_hydrogen |
| ---: | --- | ---: | ---: |
| 101 | 2026-09 | 250 | 125 |
| 101 | 2026-10 | 120 | 120 |
| 102 | 2026-09 | 200 | 200 |
| 102 | 2026-10 | 180 | 180 |

101번 공장의 9월 기록은 100 kg과 150 kg입니다. 합은 250 kg, 건당 평균은 250 ÷ 2 = 125 kg입니다. 일평균을 구하려면 하루의 합계와 가동일의 정의가 필요합니다.

`GROUP BY`의 두 열을 바꿔 써도 같은 네 그룹입니다. 표시 순서는 `ORDER BY`에서 정합니다.

<!-- lecture-page -->

## 한 공장의 한 달치 기록을 찾는다면

```sql
SELECT recorded_at, hydrogen_kg
FROM production
WHERE plant_id = 101
  AND recorded_at >= '2026-09-01' AND recorded_at < '2026-10-01'
ORDER BY recorded_at;
```

| recorded_at | hydrogen_kg |
| --- | ---: |
| 2026-09-01 10:00:00 | 100 |
| 2026-09-15 12:00:00 | 150 |

운전 화면에서는 판정에 관계없이 해당 기간의 원기록을 조회합니다. 공장과 기간을 지정할 때마다 수천만 행을 읽는다면 두 행을 찾는 데도 비용이 큽니다.

인덱스는 검색에 쓰는 열을 정렬해 두고 각 항목에 원본 행을 찾는 키를 저장합니다. 원하는 구간의 시작점을 찾아 그 구간만 읽을 수 있습니다.

<!-- lecture-page -->

## 복합 인덱스의 첫 번째 열

아래는 같은 일곱 기록을 두 가지 기준으로 정렬한 모양입니다. 각 칸의 마지막 숫자는 `record_id`입니다.

| 공장 → 날짜 → 번호 | 날짜 → 공장 → 번호 |
| --- | --- |
| 101 · 09-01 · 1 | 09-01 · 101 · 1 |
| 101 · 09-15 · 2 | 09-15 · 101 · 2 |
| 101 · 10-01 · 4 | 09-20 · 102 · 3 |
| 101 · 10-15 · 5 | 10-01 · 101 · 4 |
| 102 · 09-20 · 3 | 10-15 · 101 · 5 |
| 102 · 10-31 · 6 | 10-31 · 102 · 6 |
| 102 · 11-01 · 7 | 11-01 · 102 · 7 |

왼쪽은 101번 공장이 한 구간에 모입니다. 오른쪽은 전체 공장의 10월 기록이 한 구간에 모입니다.

<!-- lecture-page -->

## 문제 5 · 공장과 시각을 함께 검색하기

101번 공장의 2026년 9월 기록을 시각순으로 읽습니다. 조회에 맞는 인덱스를 만들고 실행 계획을 확인하세요. 열 순서를 고른 이유도 설명하세요.

```sql
BEGIN;
CREATE INDEX idx_plant_time ON production(plant_id, recorded_at);
EXPLAIN QUERY PLAN
SELECT recorded_at, hydrogen_kg
FROM production
WHERE plant_id = 101
  AND recorded_at >= '2026-09-01' AND recorded_at < '2026-10-01'
ORDER BY recorded_at;
ROLLBACK;
```

공장 번호를 고정하면 그 안에서 시각이 증가합니다. `BEGIN`으로 실습을 시작하고 계획을 확인한 뒤 `ROLLBACK`으로 인덱스 생성을 취소합니다.

<!-- lecture-page -->

## 실행 계획의 세 가지 단서

`EXPLAIN QUERY PLAN`은 SQLite가 선택한 검색 방법을 보여 줍니다. 조회 결과 행이나 실측 실행 시간은 별도로 확인합니다.

| 표시 예 | 해석 |
| --- | --- |
| `SCAN production` | 표 전체를 훑는 경로 |
| `SEARCH … USING INDEX` | 인덱스의 조건에 맞는 구간 탐색 |
| `USE TEMP B-TREE FOR ORDER BY` | 출력 정렬용 임시 구조가 필요함 |

`SCAN`에도 인덱스 이름이 붙을 수 있습니다. 인덱스 전체를 순서대로 읽는 경우입니다. `SEARCH` 뒤 괄호에서 어떤 열이 범위를 좁혔는지 확인하세요.

<!-- lecture-page -->

## 모든 열에 인덱스를 두면 어떻게 될까?

| 구성 | 추가 검색 구조 | 새 기록 한 건을 넣을 때 |
| --- | ---: | --- |
| 공장, 시각, 질량, 판정에 각각 생성 | 4 | 네 인덱스에 항목 추가 |
| 공장과 시각을 한 키로 묶음 | 1 | 복합 키 한 건 추가 |
| 복합 키와 별도 시각 키 | 2 | 두 인덱스에 항목 추가 |

단일 열 인덱스 두 개는 각각 별도의 순서를 가집니다. 공장 인덱스에서 101을 찾은 뒤에도 그 공장의 기록을 시각순으로 다시 정렬해야 할 수 있습니다.

검색 구조가 늘면 저장 공간과 입력 비용도 듭니다. 자주 실행하는 조회를 기준으로 선택합니다.

<!-- lecture-page -->

## 문제 6 · 공장 구분 없이 최근 기록 찾기

공장별 기간 조회도 유지하면서 모든 공장의 2026년 12월 1일 0시부터의 기록을 시각순으로 자주 조회합니다. 어떤 인덱스를 추가할지 정하고 계획을 확인하세요.

```sql
BEGIN;
CREATE INDEX idx_plant_time ON production(plant_id, recorded_at);
CREATE INDEX idx_time ON production(recorded_at);
EXPLAIN QUERY PLAN
SELECT plant_id, recorded_at, hydrogen_kg FROM production
WHERE recorded_at >= '2026-12-01'
ORDER BY recorded_at;
ROLLBACK;
```

공장 번호가 없으면 복합 키의 여러 구간에 12월 기록이 흩어집니다. 시각 인덱스에는 12월 기록이 이어집니다.

<!-- lecture-page -->

## 문제 5·6 검산 · 36,500건으로 비교한 결과

`plans.sql`은 빈 DB에 공장 100곳의 365일 기록을 만듭니다. 공장마다 하루 한 건입니다. 아래는 SQLite 3.50.4에서 확인한 경로입니다.

| 인덱스 구성 | 101번 공장 9월 | 모든 공장 12월 |
| --- | --- | --- |
| 없음 | 전체 탐색, 정렬 | 전체 탐색, 정렬 |
| 공장, 시각 각각 | 공장 탐색, 정렬 | 시각 탐색 |
| 공장·시각 복합 | 복합 키 탐색 | 전체 탐색, 정렬 |
| 복합 및 시각 | 복합 키 탐색 | 시각 탐색 |

일곱 행의 기본 표에는 12월 기록이 없습니다. 큰 표에서는 101번 공장 9월 30건, 전체 12월 3,100건입니다. 데이터와 통계, 버전에 따라 계획은 바뀔 수 있습니다.

<!-- lecture-page -->

## 범위가 좁아지면 얼마나 덜 읽을까?

101번 공장에만 조건을 적용하면 365건입니다. 그중 9월은 30건입니다. 복합 인덱스는 공장 번호와 두 날짜 경계를 함께 사용해 그 30건을 찾습니다.

B-tree는 정렬된 키를 여러 갈래로 나눠 저장하는 트리입니다. 각 단계에서 탐색할 구간을 좁히므로 N개 중 시작점을 찾는 비용은 대략 `O(log N)`입니다. 이어진 K개 항목을 읽는 비용을 더하면 인덱스 탐색은 `O(log N + K)`입니다. 원본 행을 가져오거나 다시 정렬할 때는 비용이 더 듭니다.

네 구성 모두 9월 조회 합계는 3,555 kg, 12월은 385,950 kg이었습니다. 검색 방법을 바꿔도 결과는 같아야 합니다.

<!-- lecture-page -->

## 문제 7 · 창고별 배송 조회

창고 A에서 2026년 6월에 기록한 배송의 번호, 시각, 운송비를 시간순으로 조회하세요. 이 조회에 맞는 복합 인덱스도 작성하세요.

```sql
BEGIN;
CREATE INDEX idx_ship ON shipments(warehouse_id, shipped_at);
SELECT shipment_id, shipped_at, shipping_cost
FROM shipments
WHERE warehouse_id = 'A'
  AND shipped_at >= '2026-06-01' AND shipped_at < '2026-07-01'
ORDER BY shipped_at;
ROLLBACK;
```

| shipment_id | shipped_at | shipping_cost |
| ---: | --- | ---: |
| 1 | 2026-06-03 09:00:00 | 30 |
| 2 | 2026-06-27 14:30:00 | 50 |

창고를 먼저 고정하고 6월의 시작과 끝을 찾습니다. 두 배송의 비용은 30과 50입니다.

<!-- lecture-page -->

## 조회한 값을 장부에 쓸 때의 규칙

생산 기록은 한 행이 한 번의 생산량입니다. `inventory`에서는 한 행이 한 창고의 현재 잔량입니다. 200 kg을 옮기면 기존 두 행을 수정합니다.

| warehouse_id | hydrogen_kg |
| --- | ---: |
| A | 1000 |
| B | 500 |
| 규칙 | 확인하는 곳 |
| --- | --- |
| 창고 번호는 한 번만 등록 | 기본 키 |
| 현재 잔량은 0 이상의 정수 | 자료형과 열 제약 |
| 내부 이동 전후의 총량은 동일 | 두 변경을 묶은 뒤 확인 |

<!-- lecture-page -->

## 표를 만들 때 막을 수 있는 오류

```sql
CREATE TABLE inventory (
    warehouse_id TEXT PRIMARY KEY NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg >= 0)
) STRICT;
```

`TEXT`에는 창고 번호를, `INTEGER`에는 kg 단위의 정수량을 저장합니다. `STRICT` 표에서는 해당 자료형으로 손실 없이 바꿀 수 없는 값을 거부합니다.

`NOT NULL`은 값 누락을 막습니다. `CHECK`만 두면 식의 결과가 `NULL`일 때 검사를 통과할 수 있으므로 두 조건을 함께 둡니다.

여기서는 정수 kg로 계산합니다. g 단위가 필요하면 모든 수량과 한도를 같은 단위로 바꿔야 합니다.

<!-- lecture-page -->

## 문제 8 · 창고 재고표 만들기

창고 번호에는 NULL과 중복을 허용하지 않고, 재고는 0 이상의 정수 kg만 허용하는 stock_test 표를 만드세요. A에 1,000 kg, B에 500 kg을 넣고 창고 수와 총량을 확인한 뒤 생성을 취소하세요.

```sql
BEGIN;
CREATE TABLE stock_test (
    warehouse_id TEXT PRIMARY KEY NOT NULL,
    hydrogen_kg INTEGER NOT NULL CHECK (hydrogen_kg >= 0)
) STRICT;
INSERT INTO stock_test VALUES ('A',1000), ('B',500);
SELECT COUNT(*) AS warehouses, SUM(hydrogen_kg) AS total_kg
FROM stock_test;
ROLLBACK;
```

두 행의 합은 1,500 kg입니다. `BEGIN`과 `ROLLBACK` 사이에서 만든 실습 표도 취소됩니다.

<!-- lecture-page -->

## 주문과 창고를 잇는 외래키

```sql
CREATE TABLE dispatch (
    order_id TEXT PRIMARY KEY NOT NULL,
    customer_id INTEGER NOT NULL,
    warehouse_id TEXT NOT NULL REFERENCES inventory(warehouse_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    status TEXT NOT NULL
        CHECK (status IN ('pending','completed','cancelled'))
) STRICT;
```

`dispatch`의 한 행은 출고 주문 한 건입니다. `warehouse_id`는 이미 등록된 창고 번호를 가리킵니다. 수량은 양수이고 상태는 대기, 완료, 취소 중 하나입니다.

`CHECK`는 상태 이름을 제한합니다. 취소된 주문의 완료를 막으려면 상태를 변경하는 문장에도 조건이 필요합니다.

<!-- lecture-page -->

## 외래키가 실제로 작동하는지 확인하기

```sql
PRAGMA foreign_keys = ON;
PRAGMA foreign_keys;
PRAGMA foreign_key_check;
```

첫 줄은 현재 연결의 외래키 검사를 켭니다. 두 번째 줄의 결과가 1인지 확인합니다. 트랜잭션을 시작하기 전에 설정하고 DB를 새로 열 때마다 확인하세요.

마지막 줄은 이미 저장된 참조를 검사합니다. 현재 표에서는 위반 행이 없으므로 결과가 비어 있습니다.

| 검사 | 정상 결과 |
| --- | --- |
| `PRAGMA foreign_keys` | 1 |
| `PRAGMA foreign_key_check` | 0행 |

<!-- lecture-page -->

## 주문 번호와 영수증 번호가 필요한 이유

```sql
CREATE TABLE receipts (
    receipt_no INTEGER PRIMARY KEY,
    order_id TEXT NOT NULL UNIQUE REFERENCES dispatch(order_id),
    remaining_kg INTEGER NOT NULL CHECK (remaining_kg >= 0)
) STRICT;
```

영수증 자체의 키는 `receipt_no`입니다. `order_id`에 `UNIQUE`를 두면 한 주문의 영수증을 두 번 등록할 수 없습니다. 외래키는 그 주문이 실제로 존재하는지도 확인합니다.

`remaining_kg`에는 이 주문을 처리한 직후의 잔량을 씁니다. 나중에 다른 주문이 들어와도 최초 응답을 다시 보여 줄 수 있습니다.

<!-- lecture-page -->

## INSERT, UPDATE, DELETE와 변경 행 수

| 동작 | 예 | 확인할 값 |
| --- | --- | --- |
| `INSERT` | 대기 중인 주문 한 건 추가 | 새 주문 번호와 상태 |
| `UPDATE` | 대기 중인 주문만 취소 | 상태가 바뀐 행 수 |
| `DELETE` | 실습용 취소 주문만 삭제 | 대상이 남았는지 확인 |

`UPDATE`와 `DELETE`는 조건을 만족하는 모든 행에 적용됩니다. 먼저 같은 조건으로 대상 행을 조회하고 예상 건수를 정해 두세요.

`changes()`는 같은 연결에서 직전 변경문이 직접 처리한 행 수를 돌려줍니다. 다음 변경문을 실행하기 전에 확인합니다.

<!-- lecture-page -->

## 문제 9 · 실습 주문 한 건의 수명

고객 101이 A에 요청한 20 kg 주문 TEST를 대기 상태로 등록하세요. 대기 중일 때만 취소하고 취소된 TEST만 삭제하세요. 각 단계의 변경 행 수를 확인한 뒤 되돌리세요.

```sql
BEGIN;
INSERT INTO dispatch VALUES ('TEST',101,'A',20,'pending');
SELECT changes() AS inserted;
UPDATE dispatch SET status = 'cancelled'
WHERE order_id = 'TEST' AND status = 'pending';
SELECT changes() AS cancelled;
DELETE FROM dispatch
WHERE order_id = 'TEST' AND status = 'cancelled';
SELECT changes() AS removed;
ROLLBACK;
```

세 번 모두 1입니다. 두 번째 갱신을 삭제 전에 반복하면 이미 취소된 행이므로 0입니다.

<!-- lecture-page -->

## 문제 10 · 잘못된 입력을 거부하는 조건

기존 창고 A의 중복, 재고 누락, 음수, 숫자로 바꿀 수 없는 문자열, 미등록 창고 X 주문, 같은 주문의 영수증 두 건을 각각 시험하세요. 어떤 조건이 거부하는지 예측하고 기존 행이 유지되는지 확인하세요.

외래키를 켜고 아래 네 문장을 **한 번에 하나씩** 실행하세요. 모두 오류가 나야 합니다.

```sql
INSERT INTO inventory VALUES ('A',50);
```

```sql
INSERT INTO inventory VALUES ('D',NULL);
```

```sql
INSERT INTO inventory VALUES ('D',-1);
```

```sql
INSERT INTO inventory VALUES ('D','unknown');
```

<!-- lecture-page -->

## 문제 10 풀이 · 거부된 문장의 영향

```sql
INSERT INTO dispatch VALUES ('BAD',101,'X',20,'pending');
```

```sql
INSERT INTO receipts (order_id, remaining_kg)
VALUES ('ORD-001',700), ('ORD-001',400);
```

X를 참조하면 외래키 위반입니다. 두 영수증은 한 문장으로 넣으므로 두 번째 값이 `UNIQUE`에 걸리면 기본 동작에서는 첫 값까지 취소됩니다.

| 앞쪽 입력 | 거부 사유 |
| --- | --- |
| A | 기본 키 중복 |
| NULL | `NOT NULL` |
| −1 | `CHECK` |
| unknown | `STRICT` 정수 변환 실패 |

<!-- lecture-page -->

## 200 kg 이동에서 지켜야 할 두 조건

A에서 B로 200 kg을 옮깁니다. 출고와 입고는 서로 다른 행에 기록하지만 현장에서는 한 번의 이동입니다.

| 시점 | A (kg) | B (kg) | 합계(kg) |
| --- | ---: | ---: | ---: |
| 시작 | 1,000 | 500 | 1,500 |
| A만 차감 | 800 | 500 | 1,300 |
| B에 입고 | 800 | 700 | 1,500 |

각 창고의 잔량은 0 이상이어야 하고 내부 이동 전후의 합계는 같아야 합니다. 두 번째 행도 잔량 검사를 통과하므로 총량은 따로 확인해야 합니다.

<!-- lecture-page -->

## 한 작업으로 묶는 트랜잭션

`BEGIN`으로 작업을 시작합니다. 두 변경을 확인하고 성공하면 `COMMIT`으로 확정합니다. 한쪽이라도 실패하면 `ROLLBACK`으로 아직 확정하지 않은 변경을 취소합니다.

| ACID | 이동 사례 |
| --- | --- |
| 원자성 · Atomicity | 두 변경을 함께 확정하거나 함께 취소합니다. |
| 일관성 · Consistency | 제약과 이동 절차를 통해 유효한 상태를 유지합니다. |
| 격리성 · Isolation | 일반적인 별도 연결에서는 미확정 출고가 보이지 않습니다. |
| 지속성 · Durability | 정상적인 내구성 설정에서 확정된 잔량은 재시작 후에도 남습니다. |

원자성만으로는 목적지의 존재나 총량 보존을 확인할 수 없습니다.

<!-- lecture-page -->

## 문제 11 · 출고와 입고를 모두 확인하기

A에 충분한 재고가 있을 때 B로 200 kg을 옮기는 과정을 시험하세요. 각 변경 행 수와 두 잔량을 확인하고 실습을 되돌리세요.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 200
WHERE warehouse_id = 'A' AND hydrogen_kg >= 200;
SELECT changes() AS debited;
UPDATE inventory SET hydrogen_kg = hydrogen_kg + 200
WHERE warehouse_id = 'B';
SELECT changes() AS credited;
SELECT warehouse_id, hydrogen_kg FROM inventory ORDER BY warehouse_id;
ROLLBACK;
```

변경 행 수는 각각 1, 잔량은 800 kg과 700 kg입니다. 마지막 줄을 실행하면 1,000 kg과 500 kg으로 복원됩니다.

<!-- lecture-page -->

## 문제 12 · B가 등록되지 않았다면

실습 중에만 B의 창고 번호를 C로 바꾸세요. A에서 200 kg을 빼고 B에 더하려 할 때 두 변경 행 수와 총량을 구하세요. 전체 작업을 취소하고 원래 총량을 확인하세요.

| 단계 | A (kg) | B | C (kg) | 합계(kg) |
| --- | ---: | --- | ---: | ---: |
| 이름 변경 후 | 1,000 | 미등록 | 500 | 1,500 |
| A 차감 후 | 800 | 미등록 | 500 | 1,300 |
| B 입고 시도 후 | 800 | 미등록 | 500 | 1,300 |

대상이 없는 갱신은 오류 없이 끝납니다. 여기서 그대로 확정하면 200 kg이 장부에서 사라집니다.

<!-- lecture-page -->

## 문제 12 풀이 · 0행도 실패일 수 있다

```sql
BEGIN;
UPDATE inventory SET warehouse_id = 'C' WHERE warehouse_id = 'B';
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 200
WHERE warehouse_id = 'A' AND hydrogen_kg >= 200;
SELECT changes() AS debited;
UPDATE inventory SET hydrogen_kg = hydrogen_kg + 200
WHERE warehouse_id = 'B';
SELECT changes() AS credited;
SELECT SUM(hydrogen_kg) AS before_rollback FROM inventory;
ROLLBACK;
SELECT SUM(hydrogen_kg) AS restored FROM inventory;
```

출고 1행, 입고 0행입니다. `ROLLBACK`은 차감과 창고 이름 변경을 모두 취소합니다. 현재 합계는 다시 1,500 kg입니다.

<!-- lecture-page -->

## 문제 13 · 두 번째 변경문이 실패하면

A에서 200 kg을 뺀 뒤 B의 잔량을 −1 kg으로 바꿔 오류를 내세요. 같은 연결에서 오류 직후와 전체 취소 후의 잔량을 비교하세요. 오류 후 복구 코드는 따로 실행하세요.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 200
WHERE warehouse_id = 'A' AND hydrogen_kg >= 200;
SELECT changes() AS debited;
UPDATE inventory SET hydrogen_kg = -1 WHERE warehouse_id = 'B';
```

마지막 변경문은 `CHECK`를 위반합니다. 이 실습에서는 SQLite 기본 충돌 처리인 `ABORT`를 사용합니다. 연결을 닫기 전에 다음 쪽의 복구 문장을 실행하세요.

<!-- lecture-page -->

## 문제 13 풀이 · 문장 취소와 트랜잭션 취소

```sql
SELECT warehouse_id, hydrogen_kg FROM inventory ORDER BY warehouse_id;
ROLLBACK;
SELECT warehouse_id, hydrogen_kg FROM inventory ORDER BY warehouse_id;
```

| 확인 시점 | A (kg) | B (kg) | 합계(kg) |
| --- | ---: | ---: | ---: |
| 제약 오류 직후 | 800 | 500 | 1,300 |
| 전체 취소 후 | 1,000 | 500 | 1,500 |

실패한 두 번째 문장만 취소돼 첫 번째 차감은 아직 열려 있는 트랜잭션에 남습니다. 예외가 발생했을 때는 트랜잭션이 열려 있는지 확인하고 취소해야 합니다.

<!-- lecture-page -->

## Python에서 실습 DB에 연결하기

```python
from contextlib import contextmanager
import sqlite3


def connect(path, timeout=2.0):
    db = sqlite3.connect(path, timeout=timeout, isolation_level=None)
    db.execute("PRAGMA foreign_keys = ON")
    if db.execute("PRAGMA foreign_keys").fetchone() != (1,):
        db.close()
        raise RuntimeError("Foreign keys unavailable")
    return db
```

`connect`는 파일 경로나 메모리 DB 이름을 받아 연결을 엽니다. `isolation_level=None`으로 설정하고 이 실습에서는 트랜잭션을 SQL로 직접 시작하고 끝냅니다.

`fetchone()`이 돌려준 첫 행이 `(1,)`인지 확인합니다. 외래키가 꺼져 있다면 더 진행하지 않습니다.

<!-- lecture-page -->

## Python에서 변경을 확정하는 시점

```python
@contextmanager
def write(db):
    db.execute("BEGIN IMMEDIATE")
    try:
        yield
        db.execute("COMMIT")
    except BaseException:
        if db.in_transaction:
            db.execute("ROLLBACK")
        raise
```

`operations.py`의 `write`는 여러 변경을 한 작업으로 묶습니다. `BEGIN IMMEDIATE`는 처음부터 쓰기 권한을 요청합니다. `yield` 위치에서 `with write(db)` 안의 작업을 실행합니다.

오류 없이 끝나면 확정하고, 예외가 나면 열려 있는 작업을 취소한 뒤 예외를 다시 전달합니다. 확정이 성공해야 출고를 승인합니다.

<!-- lecture-page -->

## 한 행을 변경했는지 확인하는 코드

```python
def require_one(cursor):
    if cursor.rowcount != 1:
        raise ValueError("Expected one affected row")


def debit(db, warehouse, kg):
    if type(kg) is not int or kg <= 0:
        raise ValueError("Expected positive whole kg")
    cur = db.execute("""
        UPDATE inventory SET hydrogen_kg = hydrogen_kg - ?
        WHERE warehouse_id = ? AND hydrogen_kg >= ?
    """, (kg, warehouse, kg))
    require_one(cur)
```

`?`에는 순서대로 수량, 창고 번호, 같은 수량을 전달합니다. 예를 들어 `(200, 'A', 200)`이면 A에 200 kg 이상 있을 때만 차감합니다.

`cursor.rowcount`가 0이면 해당 창고가 없거나 재고가 부족합니다. 이 값만으로는 둘 중 어느 쪽인지 알 수 없습니다.

<!-- lecture-page -->

## 출고와 입고를 한 번에 확정하는 코드

```python
def transfer(db, src, dst, kg):
    if src == dst:
        raise ValueError("Choose distinct warehouses")
    with write(db):
        debit(db, src, kg)
        require_one(db.execute("""
            UPDATE inventory SET hydrogen_kg = hydrogen_kg + ?
            WHERE warehouse_id = ?
        """, (kg, dst)))
```

`transfer(db, 'A', 'B', 200)`을 실행하면 두 창고가 모두 있을 때 800 kg과 700 kg을 확정합니다. B가 없으면 입고 검사에서 예외가 나고 `write`가 A의 차감도 취소합니다.

같은 창고 사이의 이동과 0 이하의 수량도 거부합니다. 행 수가 1이어도 의미 없는 이동을 막기 위해서입니다.

<!-- lecture-page -->

## 두 고객이 동시에 1,000 kg을 조회했다면

각 프로그램이 따로 재고를 읽고 계산한 뒤 절대 잔량을 저장한다고 가정합니다. 읽기와 저장은 각각 독립적으로 끝납니다.

| 순서 | 첫 요청 | 두 번째 요청 | DB 잔량(kg) |
| ---: | --- | --- | ---: |
| 1 | 1,000 읽기 | 1,000 읽기 | 1,000 |
| 2 | 1,000 − 700 = 300 | 1,000 − 600 = 400 | 1,000 |
| 3 | 300 저장 | 대기 | 300 |
| 4 | 완료 | 400 저장 | 400 |

실행 순서에 따라 결과가 달라지는 경쟁 상태입니다. 뒤의 쓰기가 앞의 변경을 덮어쓰는 현상을 갱신 손실이라고 합니다. 두 건을 모두 승인하면 출고량이 재고보다 300 kg 많습니다.

<!-- lecture-page -->

## 문제 14 · 두 출고 요청의 처리 순서

A의 초기 재고는 1,000 kg입니다. 700 kg과 600 kg을 차례로 요청하고 재고가 충분한 경우에만 차감하세요. 각 변경 행 수와 최종 잔량을 구하고 순서를 바꾸면 어떻게 되는지 예측하세요. 각 실험은 취소하세요.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 700
WHERE warehouse_id = 'A' AND hydrogen_kg >= 700;
SELECT changes() AS first_request;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 600
WHERE warehouse_id = 'A' AND hydrogen_kg >= 600;
SELECT changes() AS second_request;
SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A';
ROLLBACK;
```

이 코드는 한 연결에서 두 요청을 순서대로 시험합니다. 두 연결에서의 잠금은 다음 실험에서 확인합니다.

<!-- lecture-page -->

## 문제 14 풀이 · 두 번째 고객이 옛 재고를 봤다면

| 요청 순서(kg) | 첫 변경 행 수 | 다음 변경 행 수 | 최종 잔량(kg) |
| --- | ---: | ---: | ---: |
| 700 → 600 | 1 | 0 | 300 |
| 600 → 700 | 1 | 0 | 400 |

두 번째 고객 화면에는 아직 1,000 kg이 보일 수 있습니다. 하지만 조건부 `UPDATE`는 갱신 시 DB 안의 잔량과 비교합니다. 첫 요청이 700 kg을 확정한 뒤 새로 실행하면 300 ≥ 600은 거짓입니다.

잔량이 요청량과 정확히 같을 때는 `>=` 덕분에 출고할 수 있고 잔량은 0이 됩니다.

<!-- lecture-page -->

## 잠금 오류와 변경 0행은 어떻게 다를까?

SQLite에서는 같은 데이터베이스에 쓰는 트랜잭션이 한 번에 하나만 진행됩니다. 실습에서는 첫 연결이 쓰기를 유지한 동안 두 번째 연결의 대기 시간을 0으로 정했습니다.

| 두 번째 연결의 결과 | 의미와 조치 |
| --- | --- |
| `SQLITE_BUSY` | 쓰기 권한을 얻지 못했습니다. 잠금이 풀린 뒤 새 작업으로 다시 시도합니다. |
| `rowcount = 0` | 실행했지만 조건을 만족하는 행이 없습니다. |
| `rowcount = 1` | 한 행이 대상입니다. 확정 성공을 확인한 뒤 승인합니다. |

잠금 실패를 재고 부족으로 기록하면 안 됩니다. 재시도 횟수와 대기 시간에는 한도를 둡니다.

<!-- lecture-page -->

## 두 연결에서 확인한 세 가지 결과

`demo.py`의 두 연결은 같은 임시 DB를 엽니다. 두 번째 연결은 먼저 1,000 kg을 읽습니다. 첫 연결이 작업을 끝내면 두 번째 연결이 조건부 차감을 새로 시도합니다.

| 첫 연결 | 다음 요청 | 재시도 시점(kg) | 최종(kg) |
| --- | ---: | ---: | ---: |
| 700 kg 확정 | 600 kg | 300 | 300 |
| 600 kg 확정 | 700 kg | 400 | 400 |
| 700 kg 취소 | 600 kg | 1,000 | 400 |

첫 연결이 작업을 취소하면 1,000 kg이 복원됩니다. 이때만 두 번째 요청의 차감이 성공합니다.

<!-- lecture-page -->

## 문제 15 · 같은 요청을 다시 보내면

A에 1,000 kg이 있습니다. 같은 주문의 300 kg 요청을 두 번 받습니다. 잔량 조건만 검사할 때 각 변경 행 수와 잔량을 구한 뒤 취소하세요. 한 번 주문한 경우의 기대 잔량과 비교하세요.

```sql
BEGIN;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 300
WHERE warehouse_id = 'A' AND hydrogen_kg >= 300;
SELECT changes() AS first_request;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 300
WHERE warehouse_id = 'A' AND hydrogen_kg >= 300;
SELECT changes() AS retry;
SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A';
ROLLBACK;
```

두 번 모두 한 행을 바꿉니다. 잔량은 1,000 − 300 − 300 = 400 kg입니다.

<!-- lecture-page -->

## 재전송과 추가 주문을 구분할 수 있는 정보

같은 고객이 5초 간격으로 300 kg을 두 번 요청했습니다. 고객, 수량, 시각만으로는 두 번째 요청의 의도를 알 수 없습니다.

| 상황 | 최초 번호 | 다음 번호 | 총 차감(kg) |
| --- | --- | --- | ---: |
| 응답 유실 후 재전송 | ORD-001 | ORD-001 | 300 |
| 같은 양을 추가 주문 | ORD-001 | ORD-002 | 600 |

주문을 만들 때 번호를 발급하고 재전송할 때 그대로 유지합니다. 같은 요청을 반복해도 장부에 한 번만 효과가 생기는 성질을 **멱등성**이라고 합니다.

<!-- lecture-page -->

## 주문 번호만 고유하면 충분할까?

| order_id | customer_id | warehouse_id | quantity | status |
| --- | ---: | --- | ---: | --- |
| ORD-001 | 101 | A | 300 | pending |
| ORD-002 | 101 | A | 300 | pending |
| ORD-003 | 103 | A | 500 | cancelled |
| ORD-004 | 104 | A | 1100 | pending |

주문은 미리 등록되어 있습니다. 두 프로그램이 `ORD-001`의 `pending`을 각각 읽고 각자 300 kg을 차감하면 주문 행은 하나여도 차감은 두 번입니다.

상태가 지금도 대기 중인지 **상태를 바꾸는 문장 안에서** 확인해야 합니다. 상태 변경과 재고 차감은 한 트랜잭션에서 처리합니다.

<!-- lecture-page -->

## 문제 16 · 같은 주문의 상태를 두 번 바꾸면

ORD-001의 상태를 대기 중일 때만 완료로 바꾸세요. 같은 요청을 두 번 실행하고 각 변경 행 수를 비교한 뒤 되돌리세요. 재고는 바꾸지 마세요.

```sql
BEGIN;
UPDATE dispatch SET status = 'completed'
WHERE order_id = 'ORD-001' AND status = 'pending';
SELECT changes() AS claimed;
UPDATE dispatch SET status = 'completed'
WHERE order_id = 'ORD-001' AND status = 'pending';
SELECT changes() AS repeated;
ROLLBACK;
```

처음은 1행, 두 번째는 0행입니다. 0이면 차감을 멈추고 기존 상태를 확인합니다. 완료와 취소, 미등록을 구분해야 합니다.

<!-- lecture-page -->

## 문제 17 · 상태를 바꾼 뒤 재고가 부족하면

대기 중인 ORD-004의 상태를 완료로 변경한 뒤 A에서 주문량 1,100 kg을 조건부 차감하세요. 실패 시 두 작업을 함께 취소하고 주문 상태와 잔량을 확인하세요.

```sql
BEGIN;
UPDATE dispatch SET status = 'completed'
WHERE order_id = 'ORD-004' AND status = 'pending';
SELECT changes() AS claimed;
UPDATE inventory SET hydrogen_kg = hydrogen_kg - 1100
WHERE warehouse_id = 'A' AND hydrogen_kg >= 1100;
SELECT changes() AS debited;
ROLLBACK;
SELECT status FROM dispatch WHERE order_id = 'ORD-004';
SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A';
```

<!-- lecture-page -->

## 문제 17 풀이 · 완료로 표시된 순간과 확정 시점

| 단계 | 같은 연결의 주문 상태 | 재고(kg) | 변경 행 수 |
| --- | --- | ---: | ---: |
| 시작 | pending | 1,000 | — |
| 상태 갱신 | completed | 1,000 | 1 |
| 재고 차감 시도 | completed | 1,000 | 0 |
| 전체 취소 | pending | 1,000 | — |

두 번째 변경이 0행이면 첫 변경도 취소합니다. 완료 상태를 먼저 확정해 버리면 재고가 그대로인데도 재전송을 이미 끝난 주문으로 처리하게 됩니다.

<!-- lecture-page -->

## 문제 18 · 응답이 사라진 주문의 영수증

ORD-001과 ORD-002의 번호, 수량, 상태, 영수증의 처리 직후 잔량을 조회하세요. 영수증이 없는 주문도 표시합니다. 첫 주문, 재전송, 둘째 주문, 첫 주문 재전송 순으로 처리하면 각 응답과 실제 잔량은 어떻게 달라질까요?

```sql
SELECT d.order_id, d.quantity, d.status, r.remaining_kg
FROM dispatch AS d
LEFT JOIN receipts AS r ON r.order_id = d.order_id
WHERE d.order_id IN ('ORD-001','ORD-002')
ORDER BY d.order_id;
```

| order_id | quantity | status | remaining_kg |
| --- | ---: | --- | --- |
| ORD-001 | 300 | pending | NULL |
| ORD-002 | 300 | pending | NULL |

처리 전에는 두 주문 모두 대기 중입니다. `LEFT JOIN`이 영수증이 없는 두 행을 남깁니다.

<!-- lecture-page -->

## 문제 18 풀이 · 같은 번호와 같은 내용 확인

```python
def issue(db, key, customer, warehouse, kg):
    if type(kg) is not int or kg <= 0 or type(customer) is not int:
        raise ValueError("Invalid quantity or customer")
    with write(db):
        row = db.execute("""
            SELECT customer_id, warehouse_id, quantity, status
            FROM dispatch WHERE order_id = ?
        """, (key,)).fetchone()
        if row is None or row[:3] != (customer, warehouse, kg):
            raise ValueError("Unknown order or payload mismatch")
```

`key`는 재전송해도 변하지 않는 주문 번호입니다. `row[:3]`은 기존 고객 번호, 창고, 수량입니다. 어느 하나라도 다르면 같은 번호로 새 내용을 처리하지 않습니다.

예를 들어 ORD-001의 수량을 300에서 250으로 바꿔 보내면 오류를 반환합니다.

<!-- lecture-page -->

## 완료한 주문은 어떤 값을 돌려줄까?

```python
        if row[3] == "completed":
            saved = db.execute("""
                SELECT remaining_kg FROM receipts WHERE order_id = ?
            """, (key,)).fetchone()
            if saved is None:
                raise ValueError("Missing receipt")
            return saved[0]
```

같은 주문이 이미 완료됐다면 저장한 잔량을 읽고 반환합니다. 영수증이 없다면 상태와 이력이 어긋났으므로 오류를 알립니다. 차감을 반복하면 안 됩니다.

이미 완료된 ORD-001의 영수증이 700 kg이고 현재 잔량이 400 kg일 수 있습니다. 두 값은 기준 시점이 다릅니다.

<!-- lecture-page -->

## 새 주문의 상태, 차감, 영수증을 함께 저장하기

```python
        require_one(db.execute("""
            UPDATE dispatch SET status = 'completed'
            WHERE order_id = ? AND status = 'pending'
        """, (key,)))
        debit(db, warehouse, kg)
        left = db.execute("""
            SELECT hydrogen_kg FROM inventory WHERE warehouse_id = ?
        """, (warehouse,)).fetchone()[0]
        require_one(db.execute("""
            INSERT INTO receipts (order_id, remaining_kg)
            VALUES (?, ?)
        """, (key, left)))
    return left
```

대기 주문 한 행만 변경합니다. 차감과 영수증 저장까지 성공해야 `with` 블록이 정상 종료되고 확정됩니다. 어느 단계에서든 예외가 나면 모두 취소합니다.

<!-- lecture-page -->

## 직접 실행 · 주문 순서를 바꿔 보기

```python
from pathlib import Path
from operations import connect, issue

db = connect(":memory:")
db.executescript(Path("setup.sql").read_text(encoding="utf-8"))
for key in ["ORD-001", "ORD-001", "ORD-002", "ORD-001"]:
    reply = issue(db, key, 101, "A", 300)
    live = db.execute("""
        SELECT hydrogen_kg FROM inventory WHERE warehouse_id = 'A'
    """).fetchone()[0]
    print(key, reply, live)
db.close()
```

압축을 푼 폴더에서 `python retry.py`를 실행합니다. 매번 새 메모리 DB로 시작합니다. 출력은 주문 번호, 그 주문의 처리 직후 잔량, 현재 잔량순입니다.

목록을 `["ORD-002", "ORD-001", "ORD-002"]`로 바꾸면 마지막 두 숫자는 얼마일까요?

<!-- lecture-page -->

## 문제 18 검산 · 최초 응답과 현재 잔량

| 요청 | 응답(kg) | 현재 재고(kg) | 영수증 수 |
| --- | ---: | ---: | ---: |
| ORD-001 | 700 | 700 | 1 |
| ORD-001 재전송 | 700 | 700 | 1 |
| ORD-002 | 400 | 400 | 2 |
| ORD-001 다시 전송 | 700 | 400 | 2 |

네 번째 응답은 첫 주문의 처리 결과입니다. 화면에 지금 남은 수량을 표시하려면 현재 재고를 따로 조회해야 합니다.

변경한 목록에서도 마지막 두 숫자는 700과 400입니다. 이번에는 ORD-002가 먼저 처리돼 700 kg을 기록합니다.

별도 실험에서는 두 연결이 ORD-001을 동시에 요청했습니다. 두 응답은 모두 700 kg이고 영수증은 한 장, 실제 차감은 300 kg이었습니다.

<!-- lecture-page -->

## 동시에 쓰지 못하면 선착순도 보장될까?

| 운영 요구 | 구현할 규칙 |
| --- | --- |
| 재고를 초과해 승인하지 않기 | 조건부 차감 후 확정 여부 확인 |
| 먼저 접수한 주문부터 처리 | 접수 번호와 대기열 사용 |
| 우선 고객부터 처리 | 우선순위가 같으면 접수 번호순 |

쓰기 권한을 먼저 얻은 연결이 먼저 접수한 주문이라는 보장은 없습니다. 선착순이 요구 사항이라면 서버가 주문을 접수할 때 순서를 기록하고 그 순서로 처리해야 합니다.

<!-- lecture-page -->

## 문제 19 · 두 주문 중 누구에게 출고할까?

재고는 1,000 kg입니다. 접수 1번 고객 101은 700 kg, 2번 고객 102는 600 kg을 요청했습니다. 우선순위는 각각 0과 1입니다. 선착순과 높은 우선순위 우선의 두 순번을 구하고 전량 출고만 가능한 경우 잔량을 비교하세요. 동순위는 접수순입니다.

```sql
WITH queue(ticket, customer, kg, priority) AS (
    VALUES (1,101,700,0), (2,102,600,1)
)
SELECT ticket, customer, kg,
       ROW_NUMBER() OVER (ORDER BY ticket) AS fifo,
       ROW_NUMBER() OVER (ORDER BY priority DESC, ticket) AS by_priority
FROM queue
ORDER BY ticket;
```

`queue`는 이 문장 안의 가상 표입니다. `ticket`은 접수 번호이며 `priority`가 클수록 우선합니다.

<!-- lecture-page -->

## 문제 19 풀이 · 순서를 정한 뒤 잔량 검사하기

| ticket | customer | kg | fifo | by_priority |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 101 | 700 | 1 | 2 |
| 2 | 102 | 600 | 2 | 1 |

선착순이면 101에게 700 kg을 출고하고 300 kg이 남습니다. 우선 고객부터라면 102에게 600 kg을 출고하고 400 kg이 남습니다. 두 경우 모두 다음 요청 전량을 충족할 수 없습니다.

이 조회는 처리 순서만 계산합니다. 실제로는 다음 주문을 선택하고 처리 권한을 얻는 과정도 함께 보호해야 두 작업자가 같은 주문을 가져가지 않습니다.

<!-- lecture-page -->

## 복습 · 어떤 증거로 판단할까?

**1.** 10월 31일 23시 59분 59초의 정상 기록이 월별 보고서에서 빠졌습니다. 시각이 포함된 텍스트를 비교할 때 상한을 어떻게 고칠까요?

**2.** 창고 간 이동에서 출고 1행, 입고 0행입니다. SQL 오류가 없고 두 잔량이 모두 양수라면 확정해도 될까요?

**3.** 300 kg을 요청한 고객이 응답이 없다고 같은 번호로 다시 요청했습니다. 잔량이 아직 700 kg이라면 어떤 정보부터 확인해야 할까요?

<!-- lecture-page -->

## 복습 풀이 · 경계, 변경 행 수, 주문 이력

**1.** `recorded_at < '2026-11-01'`로 씁니다. 10월의 마지막 순간은 포함하고 11월 1일 자정은 제외합니다.

**2.** 전체를 취소합니다. 입고가 0행이면 이동이 끝나지 않았습니다. 1,500 kg에서 200 kg을 빼기만 하면 1,300 kg이 됩니다.

**3.** 저장된 고객, 창고, 수량을 대조합니다. 완료된 주문이면 영수증의 값을 돌려줍니다. 대기 중이라면 조건부 상태 변경과 차감을 한 번에 처리합니다.

<!-- lecture-page -->

## 실습 및 참고 문서 · 조회와 데이터 제약

[6주차 실습과 코드](https://sunboogermany.github.io/courses/practical-sql/week-06-practice/)에서 문제별 입력과 풀이를 확인할 수 있습니다. 기본 데이터는 SQLite 3.37 이상에서 실행합니다.

- [Window Functions](https://www.sqlite.org/windowfunctions.html) · `LAG`와 순위의 계산 범위
- [Date And Time Functions](https://www.sqlite.org/lang_datefunc.html) · 시각 형식과 `strftime`
- [Query Planning](https://www.sqlite.org/queryplanner.html) · 단일 열과 복합 인덱스의 탐색 원리
- [EXPLAIN QUERY PLAN](https://www.sqlite.org/eqp.html) · 검색과 임시 정렬 표시
- [CREATE TABLE](https://www.sqlite.org/lang_createtable.html) · [STRICT Tables](https://www.sqlite.org/stricttables.html) · 자료형과 제약조건
- [Foreign Key Support](https://www.sqlite.org/foreignkeys.html) · 연결별 외래키 검사

<!-- lecture-page -->

## 참고 문서 · 트랜잭션과 동시 실행

- [SQLite · Transaction](https://www.sqlite.org/lang_transaction.html) · 쓰기 트랜잭션의 시작, 확정과 취소, 잠금 충돌
- [SQLite · Isolation](https://www.sqlite.org/isolation.html) · 다른 연결에 변경 사항이 보이는 시점과 쓰기 순서
- [SQLite · ON CONFLICT](https://www.sqlite.org/lang_conflict.html) · 제약 위반이 앞선 문장에 미치는 영향
- [SQLite · Changes](https://www.sqlite.org/c3ref/changes.html) · 직접 변경한 행을 세는 기준
- [Python · sqlite3](https://docs.python.org/3/library/sqlite3.html) · 연결 설정, 매개변수, `rowcount`와 예외 처리

실습에서 보장한 범위는 같은 DB 안의 재고와 주문 이력입니다. 실제 설비 명령이나 외부 결제는 이 DB를 되돌려도 취소되지 않으므로 별도의 처리 결과 확인이 필요합니다.
