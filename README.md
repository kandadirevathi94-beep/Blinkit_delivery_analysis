# Blinkit_delivery_analysis


# Part A — Database Foundation

## A1. Database and Table Creation
- Created database: blinkit_ops

  CREATE DATABASE blinkit_ops;

  USE blinkit_ops;

- Created four tables:
  1. clusters
  2. dark_stores
  3. categories
  4. orders

  
CREATE DATABASE blinkit_ops;

USE blinkit_ops;

-- 1. Create clusters table
CREATE TABLE clusters (
    cluster_id INT PRIMARY KEY AUTO_INCREMENT,
    cluster_name VARCHAR(40) NOT NULL,
    city VARCHAR(20) NOT NULL
);

-- 2. Create dark_stores table
CREATE TABLE dark_stores (
    store_id INT PRIMARY KEY AUTO_INCREMENT,
    store_name VARCHAR(40) NOT NULL,
    cluster_id INT NULL,
    pickers_on_shift INT NOT NULL,
    FOREIGN KEY (cluster_id)
        REFERENCES clusters(cluster_id)
        ON UPDATE CASCADE
        ON DELETE SET NULL
);

-- 3. Create categories table
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(40) NOT NULL
);

-- 4. Create orders table
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    store_id INT NULL,
    category_id INT NULL,
    order_week INT NOT NULL,
    order_hour INT NOT NULL,
    day_part VARCHAR(12) NOT NULL,
    pick_minutes INT NOT NULL,
    ride_minutes INT NOT NULL,
    delivery_minutes INT NOT NULL,
    within_10_min INT NOT NULL,
    order_value_inr INT NOT NULL,
        FOREIGN KEY (store_id)
        REFERENCES dark_stores(store_id)
        ON UPDATE CASCADE
        ON DELETE SET NULL,
        FOREIGN KEY (category_id)
        REFERENCES categories(category_id)
        ON UPDATE CASCADE
        ON DELETE SET NULL
);


## A3. Data Validation

USE blinkit_ops;

SELECT COUNT(*) AS total_clusters
FROM clusters;

SELECT COUNT(*) AS total_dark_stores
FROM dark_stores;

SELECT COUNT(*) AS total_categories
FROM categories;

SELECT COUNT(*) AS total_orders
FROM orders;

SELECT
    SUM(delivery_minutes) AS total_delivery_minutes,
    SUM(order_value_inr) AS total_order_value
FROM orders;

- Clusters: 8
- Dark stores: 17
- Categories: 6
- Orders: 4947
- Total delivery minutes: 45822
- Total order value: 1826582

## A4. Integrity Checks
### A4a — Missing store orders

SELECT COUNT(*) AS missing_store_orders
FROM orders o
LEFT JOIN dark_stores ds
ON o.store_id = ds.store_id
WHERE ds.store_id IS NULL;

- missing_store_orders: 0

### A4b — Store order counts

SELECT
    ds.store_id,
    ds.store_name,
    COUNT(o.order_id) AS total_orders
FROM dark_stores ds
LEFT JOIN orders o
ON ds.store_id = o.store_id
GROUP BY ds.store_id, ds.store_name
ORDER BY total_orders ASC;

store_id  store_name  total_orders

17	Thane East Pilot DS-17	0

16	Bannerghatta DS-16	197

8	Mulund DS-8	206

7	Thane West DS-7	241

15	Electronic City DS-15	242

6	Nerul DS-6	267

3	Colaba DS-3	284

14	MG Road DS-14	308

12	Marathahalli DS-12	309

5	Vashi DS-5	322

4	Worli DS-4	331

11	Whitefield DS-11	337

1	Andheri West DS-1	339

10	HSR Layout DS-10	352

13	Indiranagar DS-13	378

2	Bandra West DS-2	413

9	Koramangala DS-9	421

### A4c — COUNT(*) comparison

COUNT(*) counts every row returned by the LEFT JOIN, including the unmatched store row. Therefore, a store with zero orders shows 1 instead of 0. COUNT(o.order_id) ignores NULL values and counts only matching orders, so it is the correct method.

SELECT
    ds.store_id,
    ds.store_name,
    COUNT(*) AS total_orders
FROM dark_stores ds
LEFT JOIN orders o
ON ds.store_id = o.store_id
GROUP BY ds.store_id, ds.store_name
ORDER BY total_orders ASC;

store_id  store_name  total_orders

17	Thane East Pilot DS-17	1

16	Bannerghatta DS-16	197

8	Mulund DS-8	206

7	Thane West DS-7	241

15	Electronic City DS-15	242

6	Nerul DS-6	267

3	Colaba DS-3	284

14	MG Road DS-14	308

12	Marathahalli DS-12	309

5	Vashi DS-5	322

4	Worli DS-4	331

11	Whitefield DS-11	337

1	Andheri West DS-1	339

10	HSR Layout DS-10	352

13	Indiranagar DS-13	378

2	Bandra West DS-2	413

9	Koramangala DS-9	421

## A5. Transaction Demonstration

START TRANSACTION;
SELECT COUNT(*) AS store16_week8_orders
FROM orders
WHERE store_id = 16
AND order_week = 8;

- store16_week8_orders: 33

DELETE FROM orders
WHERE store_id = 16
AND order_week = 8;

SELECT COUNT(*) AS orders_after_delete
FROM orders;

- orders_after_delete: 4914

ROLLBACK;

SELECT COUNT(*) AS orders_after_rollback
FROM orders;






## Part A — Database foundation in MySQL




SELECT COUNT(*) AS total_clusters
FROM clusters;
# output:
total_clusters
8

SELECT COUNT(*) AS total_dark_stores
FROM dark_stores;
# output:
total_dark_stores
17

SELECT COUNT(*) AS total_categories
FROM categories;
# output:
total_categories
6

SELECT COUNT(*) AS total_orders
FROM orders;
# output:
total_orders
4947

SELECT
    SUM(delivery_minutes) AS total_delivery_minutes,
    SUM(order_value_inr) AS total_order_value
FROM orders;
# output:
Total delivery minutes	45822
Total order value (INR)	1826582
