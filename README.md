# Blinkit_delivery_analysis

## Part A — Database foundation in MySQL

CREATE DATABASE blinkit_ops;
USE blinkit_ops;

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
