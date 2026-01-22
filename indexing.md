# Indexing in SQL

## What is an Index?

An **index** is a data structure that improves the speed of data retrieval operations on a database table. Think of it like a book's index — instead of reading every page to find a topic, you look up the index to find the exact page number.

Without an index, the database must perform a **full table scan** (reading every row) to find matching records. With an index, it can jump directly to the relevant rows.

---

## Why Use Indexes?

| Benefit | Description |
|---------|-------------|
| **Faster SELECT queries** | Locate rows without scanning entire table |
| **Faster JOINs** | Quickly match rows between tables |
| **Faster ORDER BY** | Pre-sorted data eliminates sort operations |
| **Faster WHERE clauses** | Direct lookup instead of sequential scan |
| **Enforce uniqueness** | UNIQUE indexes prevent duplicate values |

### Trade-offs

| Cost | Description |
|------|-------------|
| **Storage space** | Indexes consume additional disk space |
| **Slower writes** | INSERT, UPDATE, DELETE must update indexes |
| **Maintenance overhead** | Indexes can become fragmented |

---

## Types of Indexes

### 1. Primary Key Index (Clustered)

Automatically created when you define a PRIMARY KEY. Data is physically stored in this order.

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,  -- Automatic clustered index
    username VARCHAR(50),
    email VARCHAR(100)
);
```

### 2. Unique Index

Ensures all values in the column are unique.

```sql
-- Created automatically with UNIQUE constraint
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE  -- Automatic unique index
);

-- Or create explicitly
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

### 3. Non-Unique Index (Regular Index)

Standard index for frequently queried columns.

```sql
CREATE INDEX idx_users_username ON users(username);
```

### 4. Composite Index (Multi-Column)

Index on multiple columns — order matters!

```sql
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);
```

### 5. Full-Text Index

For searching text content efficiently.

```sql
CREATE FULLTEXT INDEX idx_articles_content ON articles(title, body);

-- Query using full-text search
SELECT * FROM articles 
WHERE MATCH(title, body) AGAINST('database optimization');
```

### 6. Partial Index (PostgreSQL) / Filtered Index (SQL Server)

Index only a subset of rows.

```sql
-- PostgreSQL
CREATE INDEX idx_active_users ON users(email) WHERE is_active = TRUE;

-- SQL Server
CREATE INDEX idx_active_users ON users(email) WHERE is_active = 1;
```

### 7. Covering Index (Include Columns)

Includes additional columns to satisfy queries entirely from the index.

```sql
-- SQL Server / PostgreSQL
CREATE INDEX idx_orders_covering ON orders(customer_id) 
INCLUDE (order_date, total_amount, status);

-- MySQL (use composite index)
CREATE INDEX idx_orders_covering ON orders(customer_id, order_date, total_amount, status);
```

---

## Index Syntax by Database

### MySQL / MariaDB

```sql
-- Create index
CREATE INDEX idx_name ON table_name(column_name);
CREATE INDEX idx_name ON table_name(col1, col2);
CREATE UNIQUE INDEX idx_name ON table_name(column_name);

-- Create index with table
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100),
    name VARCHAR(100),
    INDEX idx_email (email),
    INDEX idx_name_email (name, email)
);

-- Drop index
DROP INDEX idx_name ON table_name;

-- Show indexes
SHOW INDEX FROM table_name;
```

### PostgreSQL

```sql
-- Create index
CREATE INDEX idx_name ON table_name(column_name);
CREATE INDEX idx_name ON table_name(col1, col2);
CREATE UNIQUE INDEX idx_name ON table_name(column_name);

-- Concurrent index creation (no locks)
CREATE INDEX CONCURRENTLY idx_name ON table_name(column_name);

-- Partial index
CREATE INDEX idx_name ON table_name(column_name) WHERE condition;

-- Expression index
CREATE INDEX idx_lower_email ON users(LOWER(email));

-- Drop index
DROP INDEX idx_name;

-- Show indexes
SELECT * FROM pg_indexes WHERE tablename = 'table_name';
```

### SQL Server

```sql
-- Create index
CREATE INDEX idx_name ON table_name(column_name);
CREATE NONCLUSTERED INDEX idx_name ON table_name(col1, col2);
CREATE UNIQUE INDEX idx_name ON table_name(column_name);

-- Include columns (covering index)
CREATE INDEX idx_name ON table_name(col1) INCLUDE (col2, col3);

-- Filtered index
CREATE INDEX idx_name ON table_name(column_name) WHERE condition;

-- Drop index
DROP INDEX idx_name ON table_name;

-- Show indexes
EXEC sp_helpindex 'table_name';
```

### SQLite

```sql
-- Create index
CREATE INDEX idx_name ON table_name(column_name);
CREATE UNIQUE INDEX idx_name ON table_name(column_name);

-- Partial index
CREATE INDEX idx_name ON table_name(column_name) WHERE condition;

-- Drop index
DROP INDEX idx_name;

-- Show indexes
.indexes table_name
-- or
SELECT * FROM sqlite_master WHERE type = 'index';
```

---

## Complete Working Example

```sql
-- Create database
CREATE DATABASE shop_db;
USE shop_db;

-- =====================
-- Create tables
-- =====================
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    city VARCHAR(100),
    country VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(200) NOT NULL,
    category VARCHAR(100),
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    total_amount DECIMAL(10, 2),
    shipping_city VARCHAR(100),
    shipping_country VARCHAR(100),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- =====================
-- Add Strategic Indexes
-- =====================

-- Foreign key indexes (essential for JOINs)
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);

-- Frequently filtered columns
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_date ON orders(order_date);
CREATE INDEX idx_customers_country ON customers(country);
CREATE INDEX idx_products_category ON products(category);

-- Composite indexes for common query patterns
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date DESC);
CREATE INDEX idx_orders_status_date ON orders(status, order_date);
CREATE INDEX idx_customers_country_city ON customers(country, city);

-- Covering index for frequent query
CREATE INDEX idx_products_category_price ON products(category, price, product_name);
```

---

## How Indexes Work

### B-Tree Index Structure (Most Common)

```
                    ┌─────────────────┐
                    │   Root Node     │
                    │  [50] [100]     │
                    └───────┬─────────┘
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
        ┌─────────┐   ┌─────────┐   ┌─────────┐
        │ [25][40]│   │ [75][90]│   │[125][150│
        └────┬────┘   └────┬────┘   └────┬────┘
             │             │             │
        ┌────┴────┐   ┌────┴────┐   ┌────┴────┐
        ▼    ▼    ▼   ▼    ▼    ▼   ▼    ▼    ▼
      Leaf Nodes contain actual data pointers
```

**Lookup Process:**
1. Start at root node
2. Compare search value, follow appropriate branch
3. Repeat until reaching leaf node
4. Leaf contains pointer to actual data row

**Time Complexity:** O(log n) vs O(n) for full scan

---

## Using EXPLAIN to Analyze Queries

### MySQL

```sql
-- Basic explain
EXPLAIN SELECT * FROM orders WHERE customer_id = 5;

-- Detailed explain
EXPLAIN FORMAT=JSON SELECT * FROM orders WHERE customer_id = 5;

-- Analyze actual execution
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 5;
```

### PostgreSQL

```sql
-- Basic explain
EXPLAIN SELECT * FROM orders WHERE customer_id = 5;

-- With execution statistics
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 5;

-- Verbose output
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT * FROM orders WHERE customer_id = 5;
```

### Understanding EXPLAIN Output

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 5;
```

**Good (Using Index):**
```
+----+-------------+--------+------+---------------------+---------------------+---------+-------+------+-------+
| id | select_type | table  | type | possible_keys       | key                 | key_len | ref   | rows | Extra |
+----+-------------+--------+------+---------------------+---------------------+---------+-------+------+-------+
|  1 | SIMPLE      | orders | ref  | idx_orders_customer | idx_orders_customer | 4       | const |   12 | NULL  |
+----+-------------+--------+------+---------------------+---------------------+---------+-------+------+-------+
```

**Bad (Full Table Scan):**
```
+----+-------------+--------+------+---------------+------+---------+------+--------+-------------+
| id | select_type | table  | type | possible_keys | key  | key_len | ref  | rows   | Extra       |
+----+-------------+--------+------+---------------+------+---------+------+--------+-------------+
|  1 | SIMPLE      | orders | ALL  | NULL          | NULL | NULL    | NULL | 100000 | Using where |
+----+-------------+--------+------+---------------+------+---------+------+--------+-------------+
```

### Key Indicators

| Type | Meaning | Performance |
|------|---------|-------------|
| `const` | Single row (PK/UNIQUE lookup) | Excellent |
| `eq_ref` | One row per join (PK/UNIQUE) | Excellent |
| `ref` | Multiple rows via index | Good |
| `range` | Index range scan | Good |
| `index` | Full index scan | Moderate |
| `ALL` | Full table scan | Poor |

---

## Composite Index Column Order

**Rule: Put most selective/filtered column FIRST**

```sql
-- Index: (country, city, customer_id)
CREATE INDEX idx_location ON customers(country, city, customer_id);
```

### Which queries use this index?

```sql
-- ✅ Uses index (leftmost columns)
SELECT * FROM customers WHERE country = 'USA';
SELECT * FROM customers WHERE country = 'USA' AND city = 'New York';
SELECT * FROM customers WHERE country = 'USA' AND city = 'New York' AND customer_id = 5;

-- ❌ Cannot use index (skips leftmost column)
SELECT * FROM customers WHERE city = 'New York';
SELECT * FROM customers WHERE customer_id = 5;
SELECT * FROM customers WHERE city = 'New York' AND customer_id = 5;
```

### The Leftmost Prefix Rule

```
Index on (A, B, C) can be used for:
✅ WHERE A = ?
✅ WHERE A = ? AND B = ?
✅ WHERE A = ? AND B = ? AND C = ?
✅ WHERE A = ? AND B > ?
❌ WHERE B = ?
❌ WHERE C = ?
❌ WHERE B = ? AND C = ?
```

---

## Index Best Practices

### ✅ DO Index These Columns

```sql
-- 1. Foreign Keys (essential for JOINs)
CREATE INDEX idx_orders_customer ON orders(customer_id);

-- 2. Frequently used in WHERE clauses
CREATE INDEX idx_orders_status ON orders(status);

-- 3. Columns used in ORDER BY
CREATE INDEX idx_orders_date ON orders(order_date DESC);

-- 4. Columns used in GROUP BY
CREATE INDEX idx_sales_product ON sales(product_id);

-- 5. Columns with high selectivity (many unique values)
CREATE INDEX idx_users_email ON users(email);
```

### ❌ DON'T Index These Columns

```sql
-- 1. Low selectivity columns (few unique values)
-- BAD: gender has only M/F/Other
CREATE INDEX idx_users_gender ON users(gender);  -- NOT helpful

-- 2. Frequently updated columns
-- BAD: view_count changes constantly
CREATE INDEX idx_posts_views ON posts(view_count);  -- High maintenance cost

-- 3. Small tables (< 1000 rows)
-- Full scan is often faster than index lookup

-- 4. Columns rarely used in queries
-- Wastes space and slows writes
```

---

## Common Query Patterns and Indexes

### Pattern 1: Equality + Range

```sql
-- Query
SELECT * FROM orders 
WHERE status = 'shipped' AND order_date > '2024-01-01';

-- Best index: equality column first, then range column
CREATE INDEX idx_status_date ON orders(status, order_date);
```

### Pattern 2: Multiple Equality Conditions

```sql
-- Query
SELECT * FROM products 
WHERE category = 'Electronics' AND brand = 'Apple';

-- Index with most selective column first
CREATE INDEX idx_category_brand ON products(category, brand);
-- OR
CREATE INDEX idx_brand_category ON products(brand, category);
-- Check which column has more unique values
```

### Pattern 3: JOIN Operations

```sql
-- Query
SELECT c.name, o.order_date, o.total_amount
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
WHERE c.country = 'USA';

-- Indexes needed:
CREATE INDEX idx_orders_customer ON orders(customer_id);  -- For JOIN
CREATE INDEX idx_customers_country ON customers(country);  -- For WHERE
```

### Pattern 4: Sorting (ORDER BY)

```sql
-- Query
SELECT * FROM products ORDER BY price DESC LIMIT 10;

-- Index for sorting
CREATE INDEX idx_products_price ON products(price DESC);

-- Combined filter + sort
SELECT * FROM products WHERE category = 'Electronics' ORDER BY price;
CREATE INDEX idx_products_cat_price ON products(category, price);
```

### Pattern 5: Covering Index (No Table Lookup)

```sql
-- Query
SELECT customer_id, order_date, total_amount 
FROM orders 
WHERE status = 'pending';

-- Covering index includes all needed columns
CREATE INDEX idx_orders_covering ON orders(status, customer_id, order_date, total_amount);
-- Query satisfied entirely from index, no table access needed
```

---

## Index Maintenance

### Check Index Usage (MySQL)

```sql
-- Show index statistics
SHOW INDEX FROM orders;

-- Check if indexes are being used
SELECT 
    table_name,
    index_name,
    stat_value AS pages,
    stat_description
FROM mysql.innodb_index_stats
WHERE database_name = 'shop_db'
ORDER BY table_name, index_name;
```

### Check Index Usage (PostgreSQL)

```sql
-- Index usage statistics
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Find unused indexes
SELECT 
    schemaname || '.' || tablename AS table,
    indexname,
    idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
AND indexname NOT LIKE '%_pkey';
```

### Rebuild/Reorganize Indexes

```sql
-- MySQL: Optimize table (rebuilds indexes)
OPTIMIZE TABLE orders;

-- PostgreSQL: Reindex
REINDEX INDEX idx_orders_customer;
REINDEX TABLE orders;

-- SQL Server: Rebuild index
ALTER INDEX idx_orders_customer ON orders REBUILD;
-- Or reorganize (less intensive)
ALTER INDEX idx_orders_customer ON orders REORGANIZE;
```

---

## Index Anti-Patterns

### 1. Function on Indexed Column

```sql
-- ❌ BAD: Index on email won't be used
SELECT * FROM users WHERE LOWER(email) = 'john@example.com';

-- ✅ GOOD: Store normalized or use expression index
CREATE INDEX idx_lower_email ON users(LOWER(email));  -- PostgreSQL
-- Or normalize data on insert
```

### 2. Leading Wildcard

```sql
-- ❌ BAD: Cannot use index
SELECT * FROM products WHERE product_name LIKE '%phone%';

-- ✅ GOOD: Trailing wildcard uses index
SELECT * FROM products WHERE product_name LIKE 'phone%';

-- For full text search, use FULLTEXT index
CREATE FULLTEXT INDEX idx_product_name ON products(product_name);
SELECT * FROM products WHERE MATCH(product_name) AGAINST('phone');
```

### 3. OR Conditions on Different Columns

```sql
-- ❌ BAD: May not use indexes efficiently
SELECT * FROM users WHERE email = 'a@b.com' OR phone = '555-1234';

-- ✅ GOOD: Use UNION
SELECT * FROM users WHERE email = 'a@b.com'
UNION
SELECT * FROM users WHERE phone = '555-1234';
```

### 4. NOT/!= Operations

```sql
-- ❌ BAD: Negation often prevents index use
SELECT * FROM orders WHERE status != 'cancelled';

-- ✅ GOOD: Use IN with positive values
SELECT * FROM orders WHERE status IN ('pending', 'processing', 'shipped', 'delivered');
```

### 5. Type Mismatch

```sql
-- ❌ BAD: Implicit conversion prevents index use
-- If customer_id is INT
SELECT * FROM orders WHERE customer_id = '123';  -- String comparison

-- ✅ GOOD: Use correct type
SELECT * FROM orders WHERE customer_id = 123;  -- Integer comparison
```

---

## Performance Comparison

### Before and After Index

```sql
-- Create test table with 1 million rows
CREATE TABLE test_orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATE,
    amount DECIMAL(10,2)
);

-- Insert sample data (1 million rows)
INSERT INTO test_orders (customer_id, order_date, amount)
SELECT 
    FLOOR(RAND() * 10000),
    DATE_ADD('2020-01-01', INTERVAL FLOOR(RAND() * 1000) DAY),
    ROUND(RAND() * 1000, 2)
FROM information_schema.tables t1,
     information_schema.tables t2
LIMIT 1000000;
```

**Query without index:**
```sql
SELECT * FROM test_orders WHERE customer_id = 5000;
-- Time: ~500ms (full table scan of 1M rows)
```

**Add index:**
```sql
CREATE INDEX idx_customer ON test_orders(customer_id);
```

**Query with index:**
```sql
SELECT * FROM test_orders WHERE customer_id = 5000;
-- Time: ~2ms (index lookup, ~100 rows)
```

**Result: 250x faster!**

---

## Quick Reference

### When to Create Indexes

| Scenario | Action |
|----------|--------|
| Column in WHERE clause (frequently) | Create index |
| Column in JOIN condition | Create index |
| Column in ORDER BY | Create index |
| Foreign key column | Create index |
| Primary key | Automatic |
| UNIQUE constraint | Automatic |

### Index Naming Convention

```sql
-- Pattern: idx_tablename_columnnames
idx_users_email
idx_orders_customer_id
idx_orders_status_date
idx_products_category_price
```

---

## Summary

- **Indexes speed up reads** but slow down writes
- **Primary keys** create clustered indexes automatically
- **Foreign keys** should always be indexed
- Use **composite indexes** for multi-column queries (order matters!)
- Follow the **leftmost prefix rule** for composite indexes
- Use **EXPLAIN** to verify index usage
- **Don't over-index** — each index has storage and write costs
- **Monitor and maintain** indexes regularly
- Avoid **anti-patterns**: functions on columns, leading wildcards, type mismatches

---

*Document created: January 2026*
