# One-to-One Relationship in SQL

## What is a One-to-One Relationship?

A **one-to-one (1:1) relationship** occurs when a single record in one table is associated with exactly one record in another table, and vice versa. This is the most restrictive type of relationship in relational databases.

---

## When to Use One-to-One Relationships

| Use Case | Description |
|----------|-------------|
| **Data Partitioning** | Splitting a large table into smaller, more manageable pieces |
| **Security/Privacy** | Separating sensitive data (e.g., salary, SSN) from general data |
| **Optional Data** | Storing data that only applies to a subset of records |
| **Performance** | Isolating frequently accessed columns from rarely accessed ones |
| **Legacy Integration** | Extending existing tables without modifying them |

---

## Implementation Methods

### Method 1: Primary Key as Foreign Key (Recommended)

The child table's primary key is also the foreign key referencing the parent table.

```sql
-- Parent Table
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Child Table (1:1 relationship)
CREATE TABLE user_profiles (
    user_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    date_of_birth DATE,
    phone_number VARCHAR(20),
    address TEXT,
    bio TEXT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

**Key Points:**
- `user_id` in `user_profiles` is both PRIMARY KEY and FOREIGN KEY
- Each user can have at most one profile
- Each profile belongs to exactly one user

---

### Method 2: Unique Foreign Key

The foreign key has a UNIQUE constraint, ensuring only one record can reference each parent.

```sql
-- Parent Table
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50)
);

-- Child Table with UNIQUE foreign key
CREATE TABLE employee_credentials (
    credential_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT UNIQUE NOT NULL,
    badge_number VARCHAR(20) UNIQUE,
    security_clearance VARCHAR(20),
    access_card_id VARCHAR(50),
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id)
        ON DELETE CASCADE
);
```

---

## Complete Working Example

### Scenario: User and Authentication Details

```sql
-- Create the database
CREATE DATABASE company_db;
USE company_db;

-- Users table (parent)
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Authentication details (child - sensitive data separated)
CREATE TABLE user_auth (
    user_id INT PRIMARY KEY,
    password_hash VARCHAR(255) NOT NULL,
    two_factor_enabled BOOLEAN DEFAULT FALSE,
    last_login TIMESTAMP,
    failed_attempts INT DEFAULT 0,
    locked_until TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

-- Insert sample data
INSERT INTO users (username, email) VALUES
    ('john_doe', 'john@example.com'),
    ('jane_smith', 'jane@example.com'),
    ('bob_wilson', 'bob@example.com');

INSERT INTO user_auth (user_id, password_hash, two_factor_enabled) VALUES
    (1, 'hashed_password_1', TRUE),
    (2, 'hashed_password_2', FALSE),
    (3, 'hashed_password_3', TRUE);
```

---

## Querying One-to-One Relationships

### INNER JOIN (Only matched records)

```sql
SELECT 
    u.id,
    u.username,
    u.email,
    ua.two_factor_enabled,
    ua.last_login
FROM users u
INNER JOIN user_auth ua ON u.id = ua.user_id;
```

### LEFT JOIN (All users, even without auth details)

```sql
SELECT 
    u.id,
    u.username,
    u.email,
    ua.two_factor_enabled,
    ua.last_login
FROM users u
LEFT JOIN user_auth ua ON u.id = ua.user_id;
```

### Update across tables

```sql
-- Update last login when user authenticates
UPDATE user_auth 
SET last_login = CURRENT_TIMESTAMP, failed_attempts = 0
WHERE user_id = (SELECT id FROM users WHERE username = 'john_doe');
```

---

## Diagram

```
┌─────────────────────┐         ┌─────────────────────────┐
│       users         │         │       user_auth         │
├─────────────────────┤         ├─────────────────────────┤
│ id (PK)             │◄───────┤│ user_id (PK, FK)        │
│ username            │    1:1  │ password_hash           │
│ email               │         │ two_factor_enabled      │
│ is_active           │         │ last_login              │
│ created_at          │         │ failed_attempts         │
└─────────────────────┘         └─────────────────────────┘
```

---

## Best Practices

### ✅ Do's

1. **Use CASCADE on delete** - Keep data consistent when parent is deleted
2. **Index the foreign key** - Improves JOIN performance
3. **Document the reason** - Make it clear why data is separated
4. **Consider using views** - Combine tables for easier querying

### ❌ Don'ts

1. **Don't overuse** - If data is always accessed together, keep it in one table
2. **Don't forget constraints** - Always add UNIQUE or make FK the primary key
3. **Don't ignore NULL handling** - Plan for optional relationships

---

## Creating a View for Easy Access

```sql
-- Combine both tables into a convenient view
CREATE VIEW user_complete AS
SELECT 
    u.id,
    u.username,
    u.email,
    u.is_active,
    u.created_at,
    ua.two_factor_enabled,
    ua.last_login,
    ua.failed_attempts
FROM users u
LEFT JOIN user_auth ua ON u.id = ua.user_id;

-- Query the view like a regular table
SELECT * FROM user_complete WHERE is_active = TRUE;
```

---

## Comparison with Other Relationships

| Relationship | Description | Example |
|--------------|-------------|---------|
| **One-to-One (1:1)** | One record relates to exactly one other record | User ↔ Profile |
| **One-to-Many (1:N)** | One record relates to many records | Author → Books |
| **Many-to-Many (M:N)** | Many records relate to many records | Students ↔ Courses |

---

## Summary

- One-to-one relationships are implemented using a **foreign key that is either the primary key or has a UNIQUE constraint**
- Use them for **security, organization, or performance** reasons
- Always include proper **constraints and cascading rules**
- Consider **views** to simplify querying joined data

---

*Document created: January 2026*
