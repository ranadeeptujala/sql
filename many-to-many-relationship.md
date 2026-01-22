# Many-to-Many Relationship in SQL

## What is a Many-to-Many Relationship?

A **many-to-many (M:N) relationship** occurs when multiple records in one table can be associated with multiple records in another table. Since relational databases cannot directly represent this, we use a **junction table** (also called bridge, linking, or associative table) to connect the two tables.

---

## Real-World Examples

| Table A | Table B | Junction Table | Description |
|---------|---------|----------------|-------------|
| Students | Courses | Enrollments | Students enroll in many courses; courses have many students |
| Products | Orders | Order_Items | Orders contain many products; products appear in many orders |
| Actors | Movies | Movie_Cast | Actors appear in many movies; movies have many actors |
| Users | Roles | User_Roles | Users have many roles; roles belong to many users |
| Tags | Articles | Article_Tags | Articles have many tags; tags apply to many articles |
| Authors | Books | Book_Authors | Books can have multiple authors; authors write multiple books |

---

## Implementation Structure

### The Three-Table Pattern

```
┌─────────────────┐       ┌─────────────────────┐       ┌─────────────────┐
│    Table A      │       │   Junction Table    │       │    Table B      │
├─────────────────┤       ├─────────────────────┤       ├─────────────────┤
│ id (PK)         │◄──────│ table_a_id (FK)     │       │ id (PK)         │
│ ...             │  1:N  │ table_b_id (FK)     │──────►│ ...             │
│                 │       │ (composite PK)      │  N:1  │                 │
│                 │       │ extra_attributes... │       │                 │
└─────────────────┘       └─────────────────────┘       └─────────────────┘
```

**Key Points:**
- Junction table has TWO foreign keys
- Often uses a **composite primary key** (both FKs together)
- Can store additional relationship attributes (e.g., enrollment date, quantity)

---

## Basic Implementation

```sql
-- Table A: Students
CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    enrollment_year INT
);

-- Table B: Courses
CREATE TABLE courses (
    course_id INT PRIMARY KEY AUTO_INCREMENT,
    course_code VARCHAR(20) UNIQUE NOT NULL,
    course_name VARCHAR(200) NOT NULL,
    credits INT DEFAULT 3,
    department VARCHAR(100)
);

-- Junction Table: Enrollments
CREATE TABLE enrollments (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_date DATE DEFAULT (CURRENT_DATE),
    grade VARCHAR(2),
    status ENUM('active', 'completed', 'dropped', 'withdrawn') DEFAULT 'active',
    
    -- Composite Primary Key
    PRIMARY KEY (student_id, course_id),
    
    -- Foreign Keys
    FOREIGN KEY (student_id) REFERENCES students(student_id)
        ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
        ON DELETE CASCADE
);

-- Index for reverse lookups (course → students)
CREATE INDEX idx_enrollments_course ON enrollments(course_id);
```

---

## Complete Working Example

### Scenario: E-Commerce - Products and Orders

```sql
-- Create database
CREATE DATABASE shop_db;
USE shop_db;

-- =====================
-- TABLE A: Products
-- =====================
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    category VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- =====================
-- TABLE B: Orders
-- =====================
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100) NOT NULL,
    customer_email VARCHAR(100) NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    shipping_address TEXT NOT NULL,
    total_amount DECIMAL(10, 2) DEFAULT 0
);

-- =====================
-- JUNCTION TABLE: Order Items
-- =====================
CREATE TABLE order_items (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    unit_price DECIMAL(10, 2) NOT NULL,
    discount_percent DECIMAL(5, 2) DEFAULT 0,
    
    -- Composite Primary Key
    PRIMARY KEY (order_id, product_id),
    
    -- Foreign Keys
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
        ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id)
        ON DELETE RESTRICT,
        
    -- Constraints
    CHECK (quantity > 0),
    CHECK (discount_percent >= 0 AND discount_percent <= 100)
);

-- Indexes
CREATE INDEX idx_order_items_product ON order_items(product_id);

-- =====================
-- INSERT Sample Data
-- =====================

-- Products
INSERT INTO products (product_name, price, stock_quantity, category) VALUES
    ('Laptop Pro 15"', 1299.99, 50, 'Electronics'),
    ('Wireless Mouse', 29.99, 200, 'Electronics'),
    ('USB-C Hub', 49.99, 150, 'Electronics'),
    ('Mechanical Keyboard', 89.99, 100, 'Electronics'),
    ('Monitor Stand', 39.99, 75, 'Accessories'),
    ('Laptop Bag', 59.99, 120, 'Accessories'),
    ('Webcam HD', 79.99, 80, 'Electronics'),
    ('Desk Lamp', 34.99, 90, 'Accessories');

-- Orders
INSERT INTO orders (customer_name, customer_email, shipping_address, status) VALUES
    ('Alice Johnson', 'alice@email.com', '123 Main St, City A', 'delivered'),
    ('Bob Smith', 'bob@email.com', '456 Oak Ave, City B', 'shipped'),
    ('Carol Williams', 'carol@email.com', '789 Pine Rd, City C', 'processing'),
    ('David Brown', 'david@email.com', '321 Elm St, City D', 'pending');

-- Order Items (Many-to-Many relationships)
INSERT INTO order_items (order_id, product_id, quantity, unit_price, discount_percent) VALUES
    -- Order 1: Alice bought laptop, mouse, and USB hub
    (1, 1, 1, 1299.99, 10),   -- Laptop with 10% discount
    (1, 2, 2, 29.99, 0),      -- 2 mice
    (1, 3, 1, 49.99, 0),      -- USB hub
    
    -- Order 2: Bob bought keyboard, monitor stand, desk lamp
    (2, 4, 1, 89.99, 5),      -- Keyboard with 5% discount
    (2, 5, 1, 39.99, 0),      -- Monitor stand
    (2, 8, 2, 34.99, 0),      -- 2 desk lamps
    
    -- Order 3: Carol bought laptop bag, webcam, mouse
    (3, 6, 1, 59.99, 0),      -- Laptop bag
    (3, 7, 1, 79.99, 15),     -- Webcam with 15% discount
    (3, 2, 1, 29.99, 0),      -- Mouse
    
    -- Order 4: David bought laptop, keyboard, webcam, laptop bag
    (4, 1, 1, 1299.99, 5),    -- Laptop with 5% discount
    (4, 4, 1, 89.99, 0),      -- Keyboard
    (4, 7, 1, 79.99, 0),      -- Webcam
    (4, 6, 1, 59.99, 0);      -- Laptop bag

-- Update order totals
UPDATE orders o
SET total_amount = (
    SELECT SUM(quantity * unit_price * (1 - discount_percent/100))
    FROM order_items oi
    WHERE oi.order_id = o.order_id
);
```

---

## Diagram

```
┌─────────────────────┐       ┌─────────────────────────┐       ┌─────────────────────┐
│      products       │       │      order_items        │       │       orders        │
├─────────────────────┤       ├─────────────────────────┤       ├─────────────────────┤
│ product_id (PK)     │◄──┐   │ order_id (PK, FK)       │───┐   │ order_id (PK)       │
│ product_name        │   │   │ product_id (PK, FK)     │   └──►│ customer_name       │
│ description         │   └───│ quantity                │       │ customer_email      │
│ price               │  1:N  │ unit_price              │  N:1  │ order_date          │
│ stock_quantity      │       │ discount_percent        │       │ status              │
│ category            │       │                         │       │ total_amount        │
└─────────────────────┘       └─────────────────────────┘       └─────────────────────┘
        MANY                       JUNCTION TABLE                       MANY
```

---

## Querying Many-to-Many Relationships

### Get all products in an order

```sql
SELECT 
    o.order_id,
    o.customer_name,
    o.order_date,
    p.product_name,
    oi.quantity,
    oi.unit_price,
    oi.discount_percent,
    (oi.quantity * oi.unit_price * (1 - oi.discount_percent/100)) AS line_total
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
WHERE o.order_id = 1
ORDER BY p.product_name;
```

### Get all orders containing a specific product

```sql
SELECT 
    o.order_id,
    o.customer_name,
    o.order_date,
    o.status,
    oi.quantity,
    oi.unit_price
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE p.product_name = 'Wireless Mouse'
ORDER BY o.order_date DESC;
```

### Product sales statistics

```sql
SELECT 
    p.product_id,
    p.product_name,
    p.category,
    COUNT(DISTINCT oi.order_id) AS times_ordered,
    SUM(oi.quantity) AS total_units_sold,
    SUM(oi.quantity * oi.unit_price * (1 - oi.discount_percent/100)) AS total_revenue
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name, p.category
ORDER BY total_revenue DESC;
```

### Find products never ordered

```sql
SELECT 
    p.product_id,
    p.product_name,
    p.price,
    p.stock_quantity
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.order_id IS NULL;
```

### Orders with product count

```sql
SELECT 
    o.order_id,
    o.customer_name,
    o.order_date,
    o.status,
    COUNT(oi.product_id) AS unique_products,
    SUM(oi.quantity) AS total_items,
    o.total_amount
FROM orders o
LEFT JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id, o.customer_name, o.order_date, o.status, o.total_amount
ORDER BY o.order_date DESC;
```

### Frequently bought together (products in same orders)

```sql
SELECT 
    p1.product_name AS product_1,
    p2.product_name AS product_2,
    COUNT(*) AS times_bought_together
FROM order_items oi1
JOIN order_items oi2 ON oi1.order_id = oi2.order_id 
    AND oi1.product_id < oi2.product_id
JOIN products p1 ON oi1.product_id = p1.product_id
JOIN products p2 ON oi2.product_id = p2.product_id
GROUP BY p1.product_id, p1.product_name, p2.product_id, p2.product_name
HAVING COUNT(*) > 1
ORDER BY times_bought_together DESC;
```

---

## Alternative: Surrogate Primary Key

Instead of a composite key, use an auto-increment ID:

```sql
CREATE TABLE order_items (
    item_id INT PRIMARY KEY AUTO_INCREMENT,  -- Surrogate key
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL DEFAULT 1,
    unit_price DECIMAL(10, 2) NOT NULL,
    
    -- Unique constraint replaces composite PK
    UNIQUE KEY unique_order_product (order_id, product_id),
    
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE RESTRICT
);
```

### When to use each approach:

| Composite Primary Key | Surrogate Primary Key |
|-----------------------|----------------------|
| Relationship data is simple | Need to reference junction rows by ID |
| No external references to junction | Other tables reference junction table |
| Enforces uniqueness naturally | Allows duplicate relationships (if needed) |
| Slightly better performance | More flexibility |

---

## Advanced Patterns

### Many-to-Many with Additional Attributes

```sql
-- Users and Roles with permissions and timestamps
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE roles (
    role_id INT PRIMARY KEY AUTO_INCREMENT,
    role_name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT
);

CREATE TABLE user_roles (
    user_id INT NOT NULL,
    role_id INT NOT NULL,
    assigned_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_by INT,
    expires_at TIMESTAMP NULL,
    is_active BOOLEAN DEFAULT TRUE,
    
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(role_id) ON DELETE CASCADE,
    FOREIGN KEY (assigned_by) REFERENCES users(user_id) ON DELETE SET NULL
);

-- Query: Get active roles for a user
SELECT 
    u.username,
    r.role_name,
    ur.assigned_date,
    ur.expires_at
FROM users u
JOIN user_roles ur ON u.user_id = ur.user_id
JOIN roles r ON ur.role_id = r.role_id
WHERE u.username = 'john_doe'
  AND ur.is_active = TRUE
  AND (ur.expires_at IS NULL OR ur.expires_at > NOW());
```

### Self-Referencing Many-to-Many (Social Network Friends)

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL
);

-- Friendship is bidirectional
CREATE TABLE friendships (
    user_id_1 INT NOT NULL,
    user_id_2 INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'accepted', 'blocked') DEFAULT 'pending',
    
    PRIMARY KEY (user_id_1, user_id_2),
    FOREIGN KEY (user_id_1) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id_2) REFERENCES users(user_id) ON DELETE CASCADE,
    
    -- Ensure user_id_1 < user_id_2 to avoid duplicates
    CHECK (user_id_1 < user_id_2)
);

-- Get all friends of a user
SELECT 
    CASE 
        WHEN f.user_id_1 = 1 THEN u2.username
        ELSE u1.username
    END AS friend_name,
    f.created_at,
    f.status
FROM friendships f
JOIN users u1 ON f.user_id_1 = u1.user_id
JOIN users u2 ON f.user_id_2 = u2.user_id
WHERE (f.user_id_1 = 1 OR f.user_id_2 = 1)
  AND f.status = 'accepted';
```

### Tagging System

```sql
CREATE TABLE articles (
    article_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    content TEXT,
    published_at TIMESTAMP
);

CREATE TABLE tags (
    tag_id INT PRIMARY KEY AUTO_INCREMENT,
    tag_name VARCHAR(50) UNIQUE NOT NULL,
    slug VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE article_tags (
    article_id INT NOT NULL,
    tag_id INT NOT NULL,
    
    PRIMARY KEY (article_id, tag_id),
    FOREIGN KEY (article_id) REFERENCES articles(article_id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(tag_id) ON DELETE CASCADE
);

-- Get articles with all their tags
SELECT 
    a.article_id,
    a.title,
    GROUP_CONCAT(t.tag_name ORDER BY t.tag_name SEPARATOR ', ') AS tags
FROM articles a
LEFT JOIN article_tags at ON a.article_id = at.article_id
LEFT JOIN tags t ON at.tag_id = t.tag_id
GROUP BY a.article_id, a.title;

-- Find articles with specific tags (AND logic - must have ALL tags)
SELECT a.article_id, a.title
FROM articles a
JOIN article_tags at ON a.article_id = at.article_id
JOIN tags t ON at.tag_id = t.tag_id
WHERE t.tag_name IN ('sql', 'database')
GROUP BY a.article_id, a.title
HAVING COUNT(DISTINCT t.tag_id) = 2;  -- Must match all 2 tags

-- Find articles with any of the tags (OR logic)
SELECT DISTINCT a.article_id, a.title
FROM articles a
JOIN article_tags at ON a.article_id = at.article_id
JOIN tags t ON at.tag_id = t.tag_id
WHERE t.tag_name IN ('sql', 'database');
```

---

## Creating Views

```sql
-- Order details view with products
CREATE VIEW order_details AS
SELECT 
    o.order_id,
    o.customer_name,
    o.customer_email,
    o.order_date,
    o.status,
    p.product_id,
    p.product_name,
    p.category,
    oi.quantity,
    oi.unit_price,
    oi.discount_percent,
    (oi.quantity * oi.unit_price * (1 - oi.discount_percent/100)) AS line_total
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id;

-- Usage
SELECT * FROM order_details WHERE order_id = 1;
SELECT * FROM order_details WHERE product_name LIKE '%Laptop%';

-- Product summary view
CREATE VIEW product_sales_summary AS
SELECT 
    p.product_id,
    p.product_name,
    p.category,
    p.price AS current_price,
    p.stock_quantity,
    COALESCE(COUNT(DISTINCT oi.order_id), 0) AS order_count,
    COALESCE(SUM(oi.quantity), 0) AS units_sold,
    COALESCE(SUM(oi.quantity * oi.unit_price * (1 - oi.discount_percent/100)), 0) AS total_revenue
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name, p.category, p.price, p.stock_quantity;

-- Usage
SELECT * FROM product_sales_summary ORDER BY total_revenue DESC;
```

---

## Best Practices

### ✅ Do's

1. **Use meaningful junction table names** - `order_items`, `user_roles`, `article_tags`
2. **Index both foreign keys** - Essential for JOIN performance
3. **Add relevant attributes** - Store relationship metadata (dates, quantities, etc.)
4. **Use CASCADE carefully** - Usually appropriate for junction tables
5. **Consider composite PK** - Natural fit for most M:N relationships

### ❌ Don'ts

1. **Don't skip the junction table** - No arrays/comma-separated values
2. **Don't forget indexes** - Both FK columns need indexes
3. **Don't duplicate data** - Store attributes in the appropriate table
4. **Don't over-complicate** - Keep junction tables focused

---

## Common Mistakes to Avoid

### ❌ Wrong: Storing IDs as comma-separated values

```sql
-- NEVER DO THIS!
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    product_ids VARCHAR(255)  -- "1,2,3,4" - BAD!
);
```

### ✅ Correct: Use proper junction table

```sql
-- ALWAYS DO THIS
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    PRIMARY KEY (order_id, product_id)
);
```

---

## Performance Considerations

```sql
-- 1. Always index foreign keys in junction table
CREATE INDEX idx_junction_fk1 ON order_items(order_id);
CREATE INDEX idx_junction_fk2 ON order_items(product_id);

-- 2. Consider covering indexes for common queries
CREATE INDEX idx_order_items_covering 
ON order_items(order_id, product_id, quantity, unit_price);

-- 3. Use EXPLAIN to analyze query plans
EXPLAIN SELECT p.product_name, COUNT(*)
FROM products p
JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY p.product_id;

-- 4. Batch inserts for bulk operations
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (1, 1, 2, 29.99),
    (1, 2, 1, 49.99),
    (1, 3, 3, 19.99);
```

---

## Comparison with Other Relationships

| Relationship | Implementation | Junction Table? | Example |
|--------------|----------------|-----------------|---------|
| **One-to-One (1:1)** | FK as PK or UNIQUE FK | No | User ↔ Profile |
| **One-to-Many (1:N)** | FK in child table | No | Customer → Orders |
| **Many-to-Many (M:N)** | Two FKs in junction | **Yes** | Products ↔ Orders |

---

## Summary

- Many-to-many requires a **junction table** with two foreign keys
- Junction table can have a **composite primary key** or a **surrogate key**
- Store **relationship attributes** in the junction table (quantity, date, etc.)
- **Index both foreign keys** for query performance
- Use **JOINs through the junction table** to query related data
- **Never use comma-separated values** - always normalize properly
- Create **views** for frequently used multi-table queries

---

*Document created: January 2026*
