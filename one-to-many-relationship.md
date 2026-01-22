# One-to-Many Relationship in SQL

## What is a One-to-Many Relationship?

A **one-to-many (1:N) relationship** occurs when a single record in one table (the parent) can be associated with multiple records in another table (the child), but each child record belongs to only one parent. This is the most common type of relationship in relational databases.

---

## Real-World Examples

| Parent (One) | Child (Many) | Description |
|--------------|--------------|-------------|
| Customer | Orders | One customer places many orders |
| Author | Books | One author writes many books |
| Department | Employees | One department has many employees |
| Category | Products | One category contains many products |
| Post | Comments | One blog post has many comments |
| Teacher | Students | One teacher teaches many students |

---

## Implementation

### Basic Structure

The "many" side table contains a **foreign key** that references the primary key of the "one" side table.

```sql
-- Parent Table (One side)
CREATE TABLE departments (
    department_id INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(100) NOT NULL,
    location VARCHAR(100),
    budget DECIMAL(15, 2)
);

-- Child Table (Many side)
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    hire_date DATE,
    salary DECIMAL(10, 2),
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

**Key Points:**
- `department_id` in `employees` is a FOREIGN KEY (not unique!)
- Multiple employees can share the same `department_id`
- Each employee belongs to at most one department

---

## Complete Working Example

### Scenario: E-Commerce - Customers and Orders

```sql
-- Create database
CREATE DATABASE ecommerce_db;
USE ecommerce_db;

-- =====================
-- PARENT TABLE: Customers
-- =====================
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    registration_date DATE DEFAULT (CURRENT_DATE),
    is_premium BOOLEAN DEFAULT FALSE
);

-- =====================
-- CHILD TABLE: Orders
-- =====================
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    total_amount DECIMAL(10, 2) NOT NULL,
    shipping_address TEXT,
    notes TEXT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);

-- =====================
-- INDEX for better performance
-- =====================
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_date ON orders(order_date);
CREATE INDEX idx_orders_status ON orders(status);

-- =====================
-- INSERT Sample Data
-- =====================
INSERT INTO customers (first_name, last_name, email, phone, is_premium) VALUES
    ('Alice', 'Johnson', 'alice@email.com', '555-0101', TRUE),
    ('Bob', 'Smith', 'bob@email.com', '555-0102', FALSE),
    ('Carol', 'Williams', 'carol@email.com', '555-0103', TRUE),
    ('David', 'Brown', 'david@email.com', '555-0104', FALSE);

INSERT INTO orders (customer_id, total_amount, status, shipping_address) VALUES
    (1, 150.00, 'delivered', '123 Main St'),
    (1, 89.99, 'shipped', '123 Main St'),
    (1, 245.50, 'pending', '123 Main St'),
    (2, 67.25, 'delivered', '456 Oak Ave'),
    (2, 199.99, 'processing', '456 Oak Ave'),
    (3, 320.00, 'delivered', '789 Pine Rd'),
    (3, 55.00, 'cancelled', '789 Pine Rd'),
    (3, 178.50, 'shipped', '789 Pine Rd'),
    (3, 92.75, 'pending', '789 Pine Rd');
-- Note: David (customer_id=4) has no orders
```

---

## Diagram

```
┌─────────────────────┐         ┌─────────────────────────┐
│     customers       │         │        orders           │
├─────────────────────┤         ├─────────────────────────┤
│ customer_id (PK)    │◄───┐    │ order_id (PK)           │
│ first_name          │    │    │ customer_id (FK)        │────┘
│ last_name           │    └────│ order_date              │
│ email               │   1:N   │ status                  │
│ phone               │         │ total_amount            │
│ is_premium          │         │ shipping_address        │
└─────────────────────┘         └─────────────────────────┘
        ONE                              MANY
```

---

## Querying One-to-Many Relationships

### Basic JOIN - Get all orders with customer info

```sql
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    o.order_id,
    o.order_date,
    o.total_amount,
    o.status
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_date DESC;
```

### LEFT JOIN - Include customers with no orders

```sql
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    o.order_id,
    o.total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id;
```

### Aggregate queries - Count and sum per customer

```sql
-- Order statistics per customer
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent,
    COALESCE(AVG(o.total_amount), 0) AS avg_order_value,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_spent DESC;
```

### Filter by aggregate - Customers with more than 2 orders

```sql
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    COUNT(o.order_id) AS order_count
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING COUNT(o.order_id) > 2;
```

### Subquery - Customers who have never ordered

```sql
SELECT 
    customer_id,
    first_name,
    last_name,
    email
FROM customers
WHERE customer_id NOT IN (
    SELECT DISTINCT customer_id FROM orders
);

-- Alternative using LEFT JOIN (often more efficient)
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    c.email
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

---

## Foreign Key Constraints Explained

### ON DELETE Options

| Option | Behavior | Use Case |
|--------|----------|----------|
| `RESTRICT` | Prevents deletion of parent if children exist | Orders depend on customers |
| `CASCADE` | Deletes all children when parent is deleted | Temporary/draft data |
| `SET NULL` | Sets FK to NULL when parent is deleted | Optional relationships |
| `SET DEFAULT` | Sets FK to default value | Reassign to default |
| `NO ACTION` | Same as RESTRICT (SQL standard) | Default behavior |

### Example with different constraints

```sql
-- Cannot delete customer if they have orders
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    ON DELETE RESTRICT

-- Delete all orders when customer is deleted
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    ON DELETE CASCADE

-- Set customer_id to NULL when customer is deleted
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    ON DELETE SET NULL
```

---

## Advanced Patterns

### Nested One-to-Many (Three-level hierarchy)

```sql
-- Level 1: Categories
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100) NOT NULL
);

-- Level 2: Products (many per category)
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(200) NOT NULL,
    price DECIMAL(10, 2),
    category_id INT,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- Level 3: Reviews (many per product)
CREATE TABLE reviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    comment TEXT,
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(product_id)
        ON DELETE CASCADE
);

-- Query across all three levels
SELECT 
    cat.category_name,
    p.product_name,
    COUNT(r.review_id) AS review_count,
    AVG(r.rating) AS avg_rating
FROM categories cat
LEFT JOIN products p ON cat.category_id = p.category_id
LEFT JOIN reviews r ON p.product_id = r.product_id
GROUP BY cat.category_id, cat.category_name, p.product_id, p.product_name
ORDER BY cat.category_name, p.product_name;
```

### Self-Referencing One-to-Many (Employees & Managers)

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    position VARCHAR(100),
    manager_id INT NULL,
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
        ON DELETE SET NULL
);

-- Insert data
INSERT INTO employees (name, position, manager_id) VALUES
    ('John CEO', 'CEO', NULL),
    ('Sarah VP', 'VP Sales', 1),
    ('Mike VP', 'VP Engineering', 1),
    ('Lisa Manager', 'Sales Manager', 2),
    ('Tom Dev', 'Senior Developer', 3),
    ('Amy Dev', 'Developer', 3);

-- Find employees and their managers
SELECT 
    e.name AS employee,
    e.position,
    m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;

-- Find all direct reports for each manager
SELECT 
    m.name AS manager,
    GROUP_CONCAT(e.name ORDER BY e.name) AS direct_reports
FROM employees m
LEFT JOIN employees e ON m.employee_id = e.manager_id
WHERE e.employee_id IS NOT NULL
GROUP BY m.employee_id, m.name;
```

---

## Creating Views for Common Queries

```sql
-- Customer order summary view
CREATE VIEW customer_order_summary AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    c.email,
    c.is_premium,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS lifetime_value,
    MAX(o.order_date) AS last_order_date,
    CASE 
        WHEN COUNT(o.order_id) = 0 THEN 'No Orders'
        WHEN COUNT(o.order_id) < 3 THEN 'New'
        WHEN COUNT(o.order_id) < 10 THEN 'Regular'
        ELSE 'VIP'
    END AS customer_tier
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.email, c.is_premium;

-- Use the view
SELECT * FROM customer_order_summary WHERE customer_tier = 'VIP';
SELECT * FROM customer_order_summary ORDER BY lifetime_value DESC LIMIT 10;
```

---

## Best Practices

### ✅ Do's

1. **Always index foreign keys** - Critical for JOIN performance
2. **Choose appropriate ON DELETE** - Match your business rules
3. **Use NOT NULL when required** - If every child must have a parent
4. **Name foreign keys clearly** - Use `parent_table_id` convention
5. **Consider soft deletes** - Add `is_active` flag instead of deleting

### ❌ Don'ts

1. **Don't skip foreign key constraints** - Maintain data integrity
2. **Don't use CASCADE carelessly** - Can cause unintended data loss
3. **Don't forget NULL handling** - Plan for optional relationships
4. **Don't over-nest** - More than 3 levels becomes hard to query

---

## Performance Tips

```sql
-- 1. Always index the foreign key column
CREATE INDEX idx_orders_customer_id ON orders(customer_id);

-- 2. Use EXPLAIN to check query plans
EXPLAIN SELECT * FROM customers c 
JOIN orders o ON c.customer_id = o.customer_id;

-- 3. Limit results when possible
SELECT * FROM orders 
WHERE customer_id = 1 
ORDER BY order_date DESC 
LIMIT 10;

-- 4. Use EXISTS instead of IN for large datasets
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.customer_id 
    AND o.status = 'pending'
);
```

---

## Comparison with Other Relationships

| Relationship | Foreign Key Location | Constraint | Example |
|--------------|---------------------|------------|---------|
| **One-to-One (1:1)** | Child table | FK is PK or UNIQUE | User ↔ Profile |
| **One-to-Many (1:N)** | Child table | FK (no UNIQUE) | Customer → Orders |
| **Many-to-Many (M:N)** | Junction table | Two FKs | Students ↔ Courses |

---

## Summary

- One-to-many is the **most common** relationship type
- Implemented with a **foreign key in the child table**
- No UNIQUE constraint on the FK (allows multiple children per parent)
- **Index foreign keys** for performance
- Choose **ON DELETE behavior** carefully based on business rules
- Use **aggregate functions** (COUNT, SUM, AVG) with GROUP BY for summaries
- Create **views** for frequently used join queries

---

*Document created: January 2026*
