# shoplens-week3-customer-insights[schema_week3.sql](https://github.com/user-attachments/files/36263975/schema_week3.sql)
[seed_week3.sql](https://github.com/user-attachments/files/36263984/seed_week3.sql)[queries_week3.sql](https://github.com/user-attachments/files/36263985/queries_week3.sql)-- ==========================================
-- PART A: SUBQUERY & CTE CUSTOMER INSIGHTS
-- ==========================================

-- 1. Subquery: Customers whose total spend is above the overall average customer spend
SELECT
    c.customer_id,
    c.customer_name,
    c.city,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.status = 'Completed'
GROUP BY c.customer_id, c.customer_name, c.city
HAVING SUM(oi.quantity * oi.unit_price) > (
    SELECT AVG(cust_total)
    FROM (
        SELECT SUM(oi2.quantity * oi2.unit_price) AS cust_total
        FROM orders o2
        JOIN order_items oi2 ON o2.order_id = oi2.order_id
        WHERE o2.status = 'Completed'
        GROUP BY o2.customer_id
    )
)
ORDER BY total_spent DESC
LIMIT 15;

-- 2. Multi-Step CTE: Customer RFM-style segmentation (Orders, Total Spend, Tier)
WITH customer_metrics AS (
    SELECT
        c.customer_id,
        c.customer_name,
        c.city,
        COUNT(DISTINCT o.order_id) AS completed_orders,
        MAX(o.order_date) AS last_order_date,
        ROUND(SUM(oi.quantity * oi.unit_price), 2) AS lifetime_value
    FROM customers c
    JOIN orders o ON c.customer_id = o.customer_id
    JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.status = 'Completed'
    GROUP BY c.customer_id, c.customer_name, c.city
),
segmented_customers AS (
    SELECT
        *,
        CASE
            WHEN lifetime_value >= 35000 THEN 'VIP'
            WHEN lifetime_value >= 20000 THEN 'Loyal'
            ELSE 'Regular'
        END AS customer_tier
    FROM customer_metrics
)
SELECT
    customer_tier,
    COUNT(*) AS customers_in_tier,
    ROUND(AVG(completed_orders), 1) AS avg_orders,
    ROUND(AVG(lifetime_value), 2) AS avg_lifetime_value
FROM segmented_customers
GROUP BY customer_tier
ORDER BY avg_lifetime_value DESC;

-- ==========================================
-- PART B: REUSABLE VIEWS
-- ==========================================

-- 3. Create a reusable View for Customer Summary Reports
DROP VIEW IF EXISTS vw_customer_summary;

CREATE VIEW vw_customer_summary AS
SELECT
    c.customer_id,
    c.customer_name,
    c.city,
    COUNT(DISTINCT o.order_id) AS total_orders,
    SUM(oi.quantity) AS total_items_bought,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_revenue,
    MAX(o.order_date) AS last_purchase_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id AND o.status = 'Completed'
LEFT JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY c.customer_id, c.customer_name, c.city;

-- Query the View directly
SELECT * FROM vw_customer_summary
ORDER BY total_revenue DESC
LIMIT 10;

-- ==========================================
-- PART C: INDEXES & EXPLAIN QUERY PLAN
-- ==========================================

-- 4A. Check query plan BEFORE adding indexes (look for SCAN orders / SCAN order_items)
EXPLAIN QUERY PLAN
SELECT o.order_id, o.order_date, oi.product_id, oi.quantity
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.customer_id = 42 AND o.status = 'Completed';

-- 4B. Create Indexes on frequently filtered/joined columns
CREATE INDEX IF NOT EXISTS idx_orders_customer_status ON orders(customer_id, status);
CREATE INDEX IF NOT EXISTS idx_orders_order_date ON orders(order_date);
CREATE INDEX IF NOT EXISTS idx_order_items_order_id ON order_items(order_id);
CREATE INDEX IF NOT EXISTS idx_order_items_product_id ON order_items(product_id);

-- 4C. Check query plan AFTER adding indexes (look for SEARCH USING INDEX)
EXPLAIN QUERY PLAN
SELECT o.order_id, o.order_date, oi.product_id, oi.quantity
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.customer_id = 42 AND o.status = 'Completed';
