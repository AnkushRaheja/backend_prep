# Part 2: Database & ORM Complete Interview Guide

## Table of Contents
1. [SQL Fundamentals](#1-sql-fundamentals)
2. [PostgreSQL Deep Dive](#2-postgresql-deep-dive)
3. [Sequelize ORM](#3-sequelize-orm)
4. [Model Definitions](#4-model-definitions)
5. [Associations](#5-associations)
6. [Queries & Operations](#6-queries--operations)
7. [Migrations & Seeders](#7-migrations--seeders)
8. [Transactions](#8-transactions)
9. [Performance Optimization](#9-performance-optimization)
10. [Supabase Integration](#10-supabase-integration)
11. [Interview Questions](#11-interview-questions)
12. [Coding Challenges](#12-coding-challenges)

---

# 🎓 Core Concepts Explained Simply

Before diving into SQL and ORMs, let's understand the fundamental concepts in simple, easy-to-understand terms.

---

## 🗄️ What is a Database? (The Simple Explanation)

**Think of a database as a super-organized filing cabinet.**

Imagine you run a small business:
- You have folders for **Customers** (names, emails, phones)
- You have folders for **Orders** (order date, items, total)
- You have folders for **Products** (name, price, stock)

A **database** is exactly like this, but digital and much more powerful:
- **Tables** = Folders (Users table, Orders table, Products table)
- **Rows** = Individual records (one specific customer)
- **Columns** = Fields of information (name, email, phone)

### Visual Example:

```
📂 DATABASE: "my_shop"
│
├── 📋 TABLE: "users"
│   ├── Row 1: { id: 1, name: "John", email: "john@email.com" }
│   ├── Row 2: { id: 2, name: "Jane", email: "jane@email.com" }
│   └── Row 3: { id: 3, name: "Bob",  email: "bob@email.com" }
│
├── 📋 TABLE: "products"
│   ├── Row 1: { id: 1, name: "Laptop", price: 999.99 }
│   └── Row 2: { id: 2, name: "Mouse",  price: 29.99 }
│
└── 📋 TABLE: "orders"
    ├── Row 1: { id: 1, user_id: 1, product_id: 1, quantity: 1 }
    └── Row 2: { id: 2, user_id: 2, product_id: 2, quantity: 3 }
```

---

## 🔗 Relational vs Non-Relational Databases

### Relational Databases (SQL):
**Like a spreadsheet with strict rules**

- Data is organized in **tables** with **fixed columns**
- Tables can be **linked/related** to each other
- Uses **SQL** (Structured Query Language) to query data
- **Examples**: PostgreSQL, MySQL, SQLite, SQL Server

```
Users Table:           Orders Table:
+----+-------+         +----+---------+--------+
| id | name  |         | id | user_id | total  |
+----+-------+         +----+---------+--------+
| 1  | John  |    ←→   | 1  | 1       | 99.99  |
| 2  | Jane  |         | 2  | 1       | 49.99  |
+----+-------+         | 3  | 2       | 29.99  |
                       +----+---------+--------+
                       
The "user_id" column LINKS to the "id" in Users table
```

### Non-Relational Databases (NoSQL):
**Like a flexible document storage**

- Data is stored as **documents** (like JSON objects)
- **No fixed schema** - each document can have different fields
- Good for unstructured or rapidly changing data
- **Examples**: MongoDB, Redis, DynamoDB, Cassandra

```json
// MongoDB - each document can be different
{ "_id": 1, "name": "John", "email": "john@email.com" }
{ "_id": 2, "name": "Jane", "phone": "555-1234" }  // No email, has phone
{ "_id": 3, "name": "Bob", "address": { "city": "NYC" } }  // Nested object
```

### When to Use Which?

| Use Relational (SQL) When: | Use Non-Relational (NoSQL) When: |
|---------------------------|----------------------------------|
| Data has clear relationships | Data structure varies a lot |
| You need complex queries (JOINs) | You need extreme scalability |
| Data integrity is crucial | Speed is more important than relationships |
| Financial, medical data | Real-time analytics, IoT data |

---

## 📝 Understanding SQL (The Language of Databases)

### SQL is like giving instructions to a librarian:

**CRUD Operations** (Create, Read, Update, Delete):

| English | SQL Command | Example |
|---------|-------------|---------|
| "Add a new customer" | INSERT | `INSERT INTO users (name) VALUES ('John')` |
| "Show me all customers" | SELECT | `SELECT * FROM users` |
| "Change John's email" | UPDATE | `UPDATE users SET email = 'new@email' WHERE name = 'John'` |
| "Remove inactive customers" | DELETE | `DELETE FROM users WHERE active = false` |

### The SELECT Statement Explained:

```sql
SELECT name, email        -- Which columns do you want?
FROM users                -- From which table?
WHERE age > 18            -- Which rows? (filter condition)
ORDER BY name ASC         -- How to sort? (A-Z)
LIMIT 10;                 -- How many results?
```

**In plain English:** "Give me the name and email of users over 18, sorted alphabetically, but only the first 10."

---

## 🔗 Understanding Relationships (JOINs)

### The Problem They Solve:

Imagine you have two separate spreadsheets:
- **Users**: id, name, email
- **Orders**: id, user_id, total, date

You want to see: "Show me all orders WITH the customer name"

The orders table only has `user_id` (like "1", "2", "3"), not the actual name!

### The Solution - JOIN:

```sql
-- Connect (JOIN) the two tables where order.user_id matches user.id
SELECT orders.id, users.name, orders.total
FROM orders
JOIN users ON orders.user_id = users.id;

-- Result:
-- +----+-------+-------+
-- | id | name  | total |
-- +----+-------+-------+
-- | 1  | John  | 99.99 |
-- | 2  | John  | 49.99 |  -- John has 2 orders
-- | 3  | Jane  | 29.99 |
-- +----+-------+-------+
```

### Types of JOINs (Visual Guide):

```
Table A               Table B
+----+------+        +----+--------+
| id | name |        | id | a_id   |
+----+------+        +----+--------+
| 1  | John |        | 1  | 1      |
| 2  | Jane |        | 2  | 1      |
| 3  | Bob  |        | 3  | 4      |  ← a_id=4 doesn't exist in A!
+----+------+        +----+--------+
```

**INNER JOIN** (Most Common)
```sql
SELECT * FROM A INNER JOIN B ON A.id = B.a_id
-- Only shows matches: John (id=1) appears twice
-- Bob (id=3) is excluded (no matching B records)
-- B record with a_id=4 is excluded (no matching A record)
```

**LEFT JOIN** (All from left table)
```sql
SELECT * FROM A LEFT JOIN B ON A.id = B.a_id
-- Shows ALL from A, even if no match in B
-- Bob (id=3) appears with NULL for B columns
```

**RIGHT JOIN** (All from right table)
```sql
SELECT * FROM B RIGHT JOIN A ON A.id = B.a_id
-- Shows ALL from B, even if no match in A
-- B record with a_id=4 appears with NULL for A columns
```

---

## 🔐 ACID Properties (Database Reliability)

### What is ACID?

ACID is a set of **guarantees** that databases provide to ensure your data stays safe and consistent.

Think of it like a bank transfer from Account A to Account B:

### **A - Atomicity** (All or Nothing)
```
Transfer $100: A → B

Step 1: Subtract $100 from A  ✓
Step 2: Add $100 to B         ✗ (Server crashes!)

WITHOUT Atomicity: A lost $100, B got nothing! Money vanished!
WITH Atomicity: The entire operation is UNDONE. A still has $100.
```
**"Either ALL steps complete, or NONE of them do."**

### **C - Consistency** (Rules Always Followed)
```
Rule: Account balance cannot be negative

Before: A = $50, B = $0
Try: Transfer $100 from A to B

WITHOUT Consistency: A = -$50, B = $100 (Invalid state!)
WITH Consistency: Transaction REJECTED. Balances unchanged.
```
**"The database always moves from one valid state to another."**

### **I - Isolation** (No Interference)
```
Two transactions at the same time:
T1: Read A's balance → $100
T2: Read A's balance → $100
T1: Subtract $100 → $0
T2: Subtract $100 → $0  ← WRONG! Should be $-100 but...

WITH Isolation: T2 waits until T1 finishes, then sees correct balance.
```
**"Concurrent transactions don't interfere with each other."**

### **D - Durability** (Permanent Once Done)
```
Transaction completes ✓
Server crashes immediately after!

WITHOUT Durability: Data might be lost
WITH Durability: Data is safely written to disk. Always recoverable.
```
**"Once committed, data survives any failure."**

---

## 🛠️ What is an ORM? (Object-Relational Mapping)

### The Problem ORMs Solve:

**Without ORM** - You have to write SQL for everything:
```javascript
// Raw SQL approach
const result = await db.query(
  'SELECT id, name, email FROM users WHERE id = $1',
  [userId]
);
const user = result.rows[0];

// Creating a user
await db.query(
  'INSERT INTO users (name, email, password) VALUES ($1, $2, $3) RETURNING *',
  [name, email, hashedPassword]
);
```

**With ORM** - You work with objects directly:
```javascript
// ORM approach (Sequelize)
const user = await User.findByPk(userId);

// Creating a user
const newUser = await User.create({
  name: 'John',
  email: 'john@email.com',
  password: hashedPassword
});
```

### Why Use an ORM?

1. **Write less code** - No raw SQL strings
2. **Prevent SQL injection** - ORM handles escaping
3. **Database-agnostic** - Switch from MySQL to PostgreSQL easily
4. **Type safety** - Get autocompletion and error checking
5. **Relationships made easy** - `user.posts` instead of complex JOINs

### The Tradeoff:

| Pros | Cons |
|------|------|
| Faster development | Slight performance overhead |
| Safer (no SQL injection) | Complex queries can be harder |
| Database portability | Need to learn ORM syntax |
| Cleaner code | Less control over exact SQL |

---

## 📊 Database Normalization (Organizing Data)

### What is Normalization?

**Normalization** is the process of organizing data to reduce redundancy and improve integrity.

### The Problem (Unnormalized Data):

```
Orders Table (BAD - data repeated everywhere):
+----+------------+--------+-------------+------------------+
| id | customer   | email  | product     | product_price    |
+----+------------+--------+-------------+------------------+
| 1  | John Doe   | j@e.co | Laptop      | 999.99           |
| 2  | John Doe   | j@e.co | Mouse       | 29.99            |  ← John's info repeated!
| 3  | Jane Smith | s@e.co | Laptop      | 999.99           |  ← Laptop info repeated!
| 4  | John Doe   | j@e.co | Keyboard    | 79.99            |  ← Again!
+----+------------+--------+-------------+------------------+

Problems:
1. If John changes email, need to update EVERY row
2. Wasted storage (John's name stored 3 times)
3. Risk of inconsistency (one row updated, others forgotten)
```

### The Solution (Normalized Data):

```
Users Table:
+----+------------+--------+
| id | name       | email  |
+----+------------+--------+
| 1  | John Doe   | j@e.co |
| 2  | Jane Smith | s@e.co |
+----+------------+--------+

Products Table:
+----+----------+--------+
| id | name     | price  |
+----+----------+--------+
| 1  | Laptop   | 999.99 |
| 2  | Mouse    | 29.99  |
| 3  | Keyboard | 79.99  |
+----+----------+--------+

Orders Table (just IDs that reference other tables):
+----+---------+------------+
| id | user_id | product_id |
+----+---------+------------+
| 1  | 1       | 1          |
| 2  | 1       | 2          |
| 3  | 2       | 1          |
| 4  | 1       | 3          |
+----+---------+------------+

Benefits:
1. Change John's email in ONE place
2. Each piece of data stored ONCE
3. Data always consistent
```

---

## 🔍 Indexes (Making Queries Fast)

### The Problem Without Indexes:

Imagine a phone book with 1 million names, but in random order (not alphabetical).

To find "John Smith", you'd have to check every single entry! That's called a **full table scan**.

### The Solution - Indexes:

An index is like the alphabetical order IN a phone book:
- "A" names start on page 1
- "S" names start on page 500
- Find "Smith" in seconds, not hours!

### How It Works in Databases:

```sql
-- Without index: Check all 1 million rows
SELECT * FROM users WHERE email = 'john@email.com';
-- Slow! ❌

-- Create an index
CREATE INDEX idx_users_email ON users(email);

-- With index: Jump directly to matching rows
SELECT * FROM users WHERE email = 'john@email.com';
-- Fast! ✅
```

### When to Create Indexes:

| Create Index When: | Don't Create When: |
|-------------------|-------------------|
| Column used in WHERE frequently | Table is small (< 1000 rows) |
| Column used in JOIN conditions | Column rarely queried |
| Column used in ORDER BY | Column has few unique values (e.g., boolean) |
| Unique constraints | Writes are far more common than reads |

### The Tradeoff:

```
Indexes speed up READS but slow down WRITES
├── Every INSERT needs to update all indexes
├── Every UPDATE needs to update affected indexes
└── Every DELETE needs to update all indexes

Rule of thumb: 
- Read-heavy apps → More indexes OK
- Write-heavy apps → Be conservative with indexes
```

---

## 🔄 Transactions (Safe Multi-Step Operations)

### The Simple Explanation:

A **transaction** is like a protective bubble around a set of operations.

Either ALL operations succeed, or NONE of them take effect.

### Real-World Example:

**Transfer $100 from Account A to Account B:**

```javascript
// WITHOUT transaction (DANGEROUS!)
await db.query('UPDATE accounts SET balance = balance - 100 WHERE id = 1');
// Server crashes here! A lost $100, B got nothing!
await db.query('UPDATE accounts SET balance = balance + 100 WHERE id = 2');

// WITH transaction (SAFE!)
const transaction = await db.beginTransaction();
try {
  await db.query('UPDATE accounts SET balance = balance - 100 WHERE id = 1');
  await db.query('UPDATE accounts SET balance = balance + 100 WHERE id = 2');
  await transaction.commit();  // All changes become permanent
} catch (error) {
  await transaction.rollback();  // All changes are undone!
  throw error;
}
```

### Key Transaction Commands:

| Command | What It Does |
|---------|-------------|
| `BEGIN` | Start a transaction bubble |
| `COMMIT` | Make all changes permanent |
| `ROLLBACK` | Undo all changes in the bubble |

---

## 📈 Connection Pooling (Database Connection Management)

### The Problem:

Creating a database connection is **expensive** (takes time and resources).

```javascript
// BAD: New connection for every request
app.get('/users', async (req, res) => {
  const connection = await createConnection();  // ~50ms to create
  const users = await connection.query('SELECT * FROM users');
  connection.close();  // Wastes the connection
  res.json(users);
});

// 1000 requests = 1000 new connections = very slow!
```

### The Solution - Connection Pool:

Create a "pool" of connections that get **reused**:

```javascript
// GOOD: Reuse connections from pool
const pool = createPool({
  min: 5,   // Always keep 5 connections ready
  max: 20,  // Never exceed 20 connections
});

app.get('/users', async (req, res) => {
  const connection = await pool.acquire();  // Grab from pool (~0ms)
  const users = await connection.query('SELECT * FROM users');
  pool.release(connection);  // Return to pool for reuse
  res.json(users);
});

// 1000 requests = reuse 20 connections = fast!
```

### Visual Explanation:

```
Without Pool:                    With Pool:
Request 1 → New Connection       Request 1 → Pool[1]  
Request 2 → New Connection       Request 2 → Pool[2]
Request 3 → New Connection       Request 3 → Pool[1] (reused!)
    ...                          Request 4 → Pool[2] (reused!)
Request N → New Connection           ...

Time: O(N × connection_time)     Time: O(N × 0) after pool created
```

---

Now let's dive into the detailed technical content with code examples!

---

# 1. SQL Fundamentals



## 1.1 Basic SQL Commands

```sql
-- CREATE: Define tables
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- INSERT: Add data
INSERT INTO users (email, name, password_hash) 
VALUES ('john@example.com', 'John Doe', 'hashed_password');

-- SELECT: Query data
SELECT id, email, name FROM users WHERE is_active = true;

-- UPDATE: Modify data
UPDATE users SET name = 'Jane Doe' WHERE id = 1;

-- DELETE: Remove data
DELETE FROM users WHERE id = 1;

-- ALTER: Modify table structure
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users DROP COLUMN phone;
ALTER TABLE users ALTER COLUMN name SET NOT NULL;
```

## 1.2 Advanced Queries

```sql
-- JOINs
SELECT 
  u.id, u.name, p.title
FROM users u
INNER JOIN posts p ON u.id = p.user_id;

-- LEFT JOIN (all from left, matching from right)
SELECT u.name, COUNT(p.id) as post_count
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id;

-- Subqueries
SELECT * FROM users 
WHERE id IN (
  SELECT DISTINCT user_id FROM posts 
  WHERE created_at > NOW() - INTERVAL '30 days'
);

-- CTEs (Common Table Expressions)
WITH active_users AS (
  SELECT id, name FROM users WHERE is_active = true
)
SELECT * FROM active_users WHERE name LIKE 'J%';

-- Window Functions
SELECT 
  name,
  email,
  created_at,
  ROW_NUMBER() OVER (ORDER BY created_at) as row_num,
  RANK() OVER (ORDER BY created_at) as rank
FROM users;

-- Aggregations
SELECT 
  DATE_TRUNC('month', created_at) as month,
  COUNT(*) as user_count
FROM users
GROUP BY month
HAVING COUNT(*) > 10
ORDER BY month DESC;
```

## 1.3 Indexes

```sql
-- B-tree index (default, good for equality and range)
CREATE INDEX idx_users_email ON users(email);

-- Unique index
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);

-- Composite index
CREATE INDEX idx_posts_user_date ON posts(user_id, created_at DESC);

-- Partial index (for subset of rows)
CREATE INDEX idx_active_users ON users(email) WHERE is_active = true;

-- GIN index (for JSONB, arrays)
CREATE INDEX idx_users_metadata ON users USING GIN(metadata);

-- Check query plan
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';
```

---

# 2. PostgreSQL Deep Dive

## 2.1 Data Types

```sql
-- Numeric types
SMALLINT       -- 2 bytes, -32768 to +32767
INTEGER        -- 4 bytes, typical choice
BIGINT         -- 8 bytes, large numbers
SERIAL         -- Auto-incrementing integer
DECIMAL(10,2)  -- Exact precision (money)
REAL           -- 4 bytes floating point
DOUBLE         -- 8 bytes floating point

-- String types
VARCHAR(n)     -- Variable length with limit
TEXT           -- Unlimited length
CHAR(n)        -- Fixed length, padded

-- Date/Time types
DATE           -- Date only
TIME           -- Time only
TIMESTAMP      -- Date and time
TIMESTAMPTZ    -- With timezone (RECOMMENDED)
INTERVAL       -- Time duration

-- Other types
BOOLEAN        -- true/false
UUID           -- Universally unique identifier
JSONB          -- Binary JSON (RECOMMENDED over JSON)
ARRAY          -- Array of any type
BYTEA          -- Binary data
```

## 2.2 JSONB Operations

```sql
-- Create table with JSONB
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255),
  metadata JSONB DEFAULT '{}'
);

-- Insert JSON data
INSERT INTO products (name, metadata) VALUES 
('Phone', '{"color": "black", "storage": 128, "features": ["5G", "wireless"]}');

-- Query JSON fields
SELECT name, metadata->>'color' as color FROM products;
SELECT name, metadata->'features' as features FROM products;

-- Query nested values
SELECT * FROM products 
WHERE metadata->>'color' = 'black';

-- Check if key exists
SELECT * FROM products 
WHERE metadata ? 'storage';

-- Check array contains value
SELECT * FROM products 
WHERE metadata->'features' ? '5G';

-- Update JSON field
UPDATE products 
SET metadata = metadata || '{"warranty": "2 years"}'
WHERE id = 1;

-- Remove key
UPDATE products 
SET metadata = metadata - 'color'
WHERE id = 1;
```

## 2.3 Transactions & ACID

```sql
-- Begin transaction
BEGIN;

-- Perform operations
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- Commit if successful
COMMIT;

-- Or rollback on error
ROLLBACK;

-- Savepoints for partial rollback
BEGIN;
INSERT INTO orders (user_id, total) VALUES (1, 100);
SAVEPOINT order_created;
INSERT INTO order_items (order_id, product_id) VALUES (1, 1);
-- If something goes wrong, rollback to savepoint
ROLLBACK TO order_created;
COMMIT;

-- Isolation levels
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;   -- Default
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;     -- Strictest
```

---

# 3. Sequelize ORM

## 3.1 Setup & Configuration

```javascript
// database/db.js
import { Sequelize } from 'sequelize';
import dotenv from 'dotenv';

dotenv.config();

const sequelize = new Sequelize(process.env.DATABASE_URL, {
  dialect: 'postgres',
  logging: process.env.NODE_ENV === 'development' ? console.log : false,
  pool: {
    max: 10,        // Maximum connections
    min: 2,         // Minimum connections
    acquire: 30000, // Max time to get connection (ms)
    idle: 10000,    // Max idle time before release (ms)
  },
  define: {
    timestamps: true,       // Add createdAt/updatedAt
    underscored: true,      // Use snake_case for columns
    freezeTableName: true,  // Don't pluralize table names
  },
});

// Test connection
async function testConnection() {
  try {
    await sequelize.authenticate();
    console.log('Database connected successfully');
  } catch (error) {
    console.error('Database connection failed:', error);
    process.exit(1);
  }
}

export { sequelize, testConnection };
export default sequelize;
```

## 3.2 Connection with SSL (Production)

```javascript
// For production with SSL (like Supabase, Heroku)
const sequelize = new Sequelize(process.env.DATABASE_URL, {
  dialect: 'postgres',
  dialectOptions: {
    ssl: {
      require: true,
      rejectUnauthorized: false, // For self-signed certs
    },
  },
  logging: false,
});
```

---

# 4. Model Definitions

## 4.1 Basic Model

```javascript
// models/User.js
import { DataTypes, Model } from 'sequelize';
import sequelize from '../database/db.js';
import bcrypt from 'bcrypt';

class User extends Model {
  // Instance methods
  async validatePassword(password) {
    return bcrypt.compare(password, this.password);
  }
  
  // Remove password from JSON output
  toJSON() {
    const values = { ...this.get() };
    delete values.password;
    return values;
  }
}

User.init({
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true,
  },
  email: {
    type: DataTypes.STRING(255),
    allowNull: false,
    unique: true,
    validate: {
      isEmail: true,
    },
  },
  name: {
    type: DataTypes.STRING(100),
    allowNull: false,
    validate: {
      len: [2, 100],
    },
  },
  password: {
    type: DataTypes.STRING(255),
    allowNull: false,
    validate: {
      len: [8, 255],
    },
  },
  role: {
    type: DataTypes.ENUM('user', 'admin', 'moderator'),
    defaultValue: 'user',
  },
  isActive: {
    type: DataTypes.BOOLEAN,
    defaultValue: true,
    field: 'is_active', // Map to snake_case column
  },
  metadata: {
    type: DataTypes.JSONB,
    defaultValue: {},
  },
  lastLoginAt: {
    type: DataTypes.DATE,
    field: 'last_login_at',
  },
}, {
  sequelize,
  modelName: 'User',
  tableName: 'users',
  timestamps: true,
  underscored: true,
  
  // Hooks
  hooks: {
    beforeCreate: async (user) => {
      if (user.password) {
        user.password = await bcrypt.hash(user.password, 12);
      }
    },
    beforeUpdate: async (user) => {
      if (user.changed('password')) {
        user.password = await bcrypt.hash(user.password, 12);
      }
    },
  },
  
  // Indexes
  indexes: [
    { fields: ['email'], unique: true },
    { fields: ['is_active'] },
    { fields: ['created_at'] },
  ],
  
  // Default scope (applied to all queries)
  defaultScope: {
    attributes: { exclude: ['password'] },
  },
  
  // Named scopes
  scopes: {
    withPassword: {
      attributes: { include: ['password'] },
    },
    active: {
      where: { isActive: true },
    },
    admins: {
      where: { role: 'admin' },
    },
  },
});

export default User;
```

## 4.2 Model with Virtual Fields

```javascript
// models/Post.js
import { DataTypes, Model } from 'sequelize';
import sequelize from '../database/db.js';

class Post extends Model {}

Post.init({
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true,
  },
  title: {
    type: DataTypes.STRING(255),
    allowNull: false,
  },
  content: {
    type: DataTypes.TEXT,
    allowNull: false,
  },
  status: {
    type: DataTypes.ENUM('draft', 'published', 'archived'),
    defaultValue: 'draft',
  },
  publishedAt: {
    type: DataTypes.DATE,
    field: 'published_at',
  },
  userId: {
    type: DataTypes.INTEGER,
    allowNull: false,
    field: 'user_id',
    references: {
      model: 'users',
      key: 'id',
    },
  },
  // Virtual field (computed, not stored)
  excerpt: {
    type: DataTypes.VIRTUAL,
    get() {
      return this.content?.substring(0, 200) + '...';
    },
  },
  // Another virtual field
  isPublished: {
    type: DataTypes.VIRTUAL,
    get() {
      return this.status === 'published';
    },
  },
}, {
  sequelize,
  modelName: 'Post',
  tableName: 'posts',
  timestamps: true,
  underscored: true,
  paranoid: true,  // Soft delete (adds deletedAt)
});

export default Post;
```

---

# 5. Associations

## 5.1 Association Types

```javascript
// models/association.js
import User from './User.js';
import Post from './Post.js';
import Comment from './Comment.js';
import Tag from './Tag.js';
import PostTag from './PostTag.js';
import Profile from './Profile.js';
import Team from './Team.js';
import TeamMember from './TeamMember.js';

// One-to-One: User has one Profile
User.hasOne(Profile, {
  foreignKey: 'userId',
  as: 'profile',
  onDelete: 'CASCADE',
});
Profile.belongsTo(User, {
  foreignKey: 'userId',
  as: 'user',
});

// One-to-Many: User has many Posts
User.hasMany(Post, {
  foreignKey: 'userId',
  as: 'posts',
  onDelete: 'CASCADE',
});
Post.belongsTo(User, {
  foreignKey: 'userId',
  as: 'author',
});

// Many-to-Many: Post has many Tags through PostTag
Post.belongsToMany(Tag, {
  through: PostTag,
  foreignKey: 'postId',
  otherKey: 'tagId',
  as: 'tags',
});
Tag.belongsToMany(Post, {
  through: PostTag,
  foreignKey: 'tagId',
  otherKey: 'postId',
  as: 'posts',
});

// Many-to-Many with additional fields
User.belongsToMany(Team, {
  through: TeamMember,
  foreignKey: 'userId',
  otherKey: 'teamId',
  as: 'teams',
});
Team.belongsToMany(User, {
  through: TeamMember,
  foreignKey: 'teamId',
  otherKey: 'userId',
  as: 'members',
});

// Self-referential: User follows User
User.belongsToMany(User, {
  through: 'user_follows',
  as: 'followers',
  foreignKey: 'followedId',
  otherKey: 'followerId',
});
User.belongsToMany(User, {
  through: 'user_follows',
  as: 'following',
  foreignKey: 'followerId',
  otherKey: 'followedId',
});

export { User, Post, Comment, Tag, PostTag, Profile, Team, TeamMember };
```

## 5.2 Querying with Associations

```javascript
// Include related data (eager loading)
const userWithPosts = await User.findByPk(1, {
  include: [
    {
      model: Post,
      as: 'posts',
      where: { status: 'published' },  // Only published posts
      required: false,  // LEFT JOIN (false) vs INNER JOIN (true)
      include: [
        {
          model: Tag,
          as: 'tags',
          attributes: ['id', 'name'],
        },
      ],
    },
    {
      model: Profile,
      as: 'profile',
    },
  ],
});

// Nested includes
const post = await Post.findByPk(1, {
  include: [
    {
      model: User,
      as: 'author',
      attributes: ['id', 'name', 'email'],
    },
    {
      model: Comment,
      as: 'comments',
      include: [
        {
          model: User,
          as: 'author',
          attributes: ['id', 'name'],
        },
      ],
    },
    {
      model: Tag,
      as: 'tags',
    },
  ],
});

// Using scopes with includes
const activeUsersWithPosts = await User.scope('active').findAll({
  include: ['posts'],
});
```

---

# 6. Queries & Operations

## 6.1 CRUD Operations

```javascript
// CREATE
const user = await User.create({
  email: 'john@example.com',
  name: 'John Doe',
  password: 'securepassword',
});

// Bulk create
const users = await User.bulkCreate([
  { email: 'user1@example.com', name: 'User 1' },
  { email: 'user2@example.com', name: 'User 2' },
], { validate: true }); // Run validations

// READ
const user = await User.findByPk(1);
const user = await User.findOne({ where: { email: 'john@example.com' } });
const users = await User.findAll({ where: { isActive: true } });

// Find or create
const [user, created] = await User.findOrCreate({
  where: { email: 'john@example.com' },
  defaults: { name: 'John Doe' },
});

// UPDATE
await user.update({ name: 'Jane Doe' });
// Or
user.name = 'Jane Doe';
await user.save();

// Bulk update
await User.update(
  { isActive: false },
  { where: { lastLoginAt: { [Op.lt]: thirtyDaysAgo } } }
);

// DELETE
await user.destroy();
// Bulk delete
await User.destroy({ where: { isActive: false } });
```

## 6.2 Complex Queries

```javascript
import { Op } from 'sequelize';

// Operators
const users = await User.findAll({
  where: {
    // AND (default)
    isActive: true,
    role: 'user',
    
    // OR
    [Op.or]: [
      { email: { [Op.like]: '%@gmail.com' } },
      { email: { [Op.like]: '%@yahoo.com' } },
    ],
    
    // Comparison operators
    createdAt: {
      [Op.gte]: new Date('2024-01-01'), // Greater than or equal
      [Op.lt]: new Date('2025-01-01'),  // Less than
    },
    
    // IN
    role: { [Op.in]: ['user', 'moderator'] },
    
    // NOT
    email: { [Op.not]: null },
    
    // BETWEEN
    metadata: {
      [Op.contains]: { verified: true }, // JSONB contains
    },
  },
  
  // Ordering
  order: [
    ['createdAt', 'DESC'],
    ['name', 'ASC'],
  ],
  
  // Pagination
  limit: 10,
  offset: 0,
  
  // Select specific fields
  attributes: ['id', 'name', 'email'],
  
  // Exclude fields
  attributes: { exclude: ['password', 'deletedAt'] },
});

// Aggregations
const stats = await Post.findAll({
  attributes: [
    'status',
    [sequelize.fn('COUNT', sequelize.col('id')), 'count'],
    [sequelize.fn('AVG', sequelize.col('viewCount')), 'avgViews'],
  ],
  group: ['status'],
  having: sequelize.where(
    sequelize.fn('COUNT', sequelize.col('id')),
    { [Op.gt]: 5 }
  ),
});

// Count
const total = await User.count({ where: { isActive: true } });

// Sum
const totalRevenue = await Order.sum('amount', {
  where: { status: 'completed' },
});
```

## 6.3 Raw Queries

```javascript
// Raw query with replacements
const users = await sequelize.query(
  'SELECT * FROM users WHERE role = :role AND is_active = :isActive',
  {
    replacements: { role: 'admin', isActive: true },
    type: sequelize.QueryTypes.SELECT,
  }
);

// Raw query with model mapping
const users = await sequelize.query(
  'SELECT * FROM users WHERE created_at > :date',
  {
    replacements: { date: new Date('2024-01-01') },
    model: User,
    mapToModel: true,
  }
);
```

---

# 7. Migrations & Seeders

## 7.1 Migrations

```javascript
// migrations/20240101000001-create-users.js
export default {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable('users', {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true,
      },
      email: {
        type: Sequelize.STRING(255),
        allowNull: false,
        unique: true,
      },
      name: {
        type: Sequelize.STRING(100),
        allowNull: false,
      },
      password: {
        type: Sequelize.STRING(255),
        allowNull: false,
      },
      role: {
        type: Sequelize.ENUM('user', 'admin', 'moderator'),
        defaultValue: 'user',
      },
      is_active: {
        type: Sequelize.BOOLEAN,
        defaultValue: true,
      },
      metadata: {
        type: Sequelize.JSONB,
        defaultValue: {},
      },
      created_at: {
        type: Sequelize.DATE,
        defaultValue: Sequelize.literal('CURRENT_TIMESTAMP'),
      },
      updated_at: {
        type: Sequelize.DATE,
        defaultValue: Sequelize.literal('CURRENT_TIMESTAMP'),
      },
    });
    
    // Add indexes
    await queryInterface.addIndex('users', ['email']);
    await queryInterface.addIndex('users', ['is_active']);
  },

  async down(queryInterface) {
    await queryInterface.dropTable('users');
  },
};

// Migration to add column
// migrations/20240102000001-add-phone-to-users.js
export default {
  async up(queryInterface, Sequelize) {
    await queryInterface.addColumn('users', 'phone', {
      type: Sequelize.STRING(20),
      allowNull: true,
    });
  },

  async down(queryInterface) {
    await queryInterface.removeColumn('users', 'phone');
  },
};
```

## 7.2 Seeders

```javascript
// seeders/20240101000001-demo-users.js
import bcrypt from 'bcrypt';

export default {
  async up(queryInterface) {
    const hashedPassword = await bcrypt.hash('password123', 12);
    
    await queryInterface.bulkInsert('users', [
      {
        email: 'admin@example.com',
        name: 'Admin User',
        password: hashedPassword,
        role: 'admin',
        is_active: true,
        created_at: new Date(),
        updated_at: new Date(),
      },
      {
        email: 'user@example.com',
        name: 'Regular User',
        password: hashedPassword,
        role: 'user',
        is_active: true,
        created_at: new Date(),
        updated_at: new Date(),
      },
    ]);
  },

  async down(queryInterface) {
    await queryInterface.bulkDelete('users', {
      email: { [Op.in]: ['admin@example.com', 'user@example.com'] },
    });
  },
};
```

---

# 8. Transactions

## 8.1 Managed Transactions

```javascript
// Managed transaction (auto commit/rollback)
const result = await sequelize.transaction(async (t) => {
  const user = await User.create({
    email: 'new@example.com',
    name: 'New User',
  }, { transaction: t });
  
  await Profile.create({
    userId: user.id,
    bio: 'Hello world',
  }, { transaction: t });
  
  await ActivityLog.create({
    userId: user.id,
    action: 'USER_CREATED',
  }, { transaction: t });
  
  return user;
});
// Automatically committed if no error, rolled back on error

// Unmanaged transaction
const t = await sequelize.transaction();

try {
  await User.create({ email: 'test@example.com' }, { transaction: t });
  await Post.create({ title: 'Hello', userId: 1 }, { transaction: t });
  
  await t.commit();
} catch (error) {
  await t.rollback();
  throw error;
}
```

## 8.2 Transaction Isolation Levels

```javascript
const { Transaction } = require('sequelize');

await sequelize.transaction({
  isolationLevel: Transaction.ISOLATION_LEVELS.SERIALIZABLE,
}, async (t) => {
  // Serializable isolation
  const balance = await Account.findByPk(1, { transaction: t, lock: true });
  await balance.decrement('amount', { by: 100, transaction: t });
});
```

---

# 9. Performance Optimization

## 9.1 Query Optimization

```javascript
// Select only needed fields
const users = await User.findAll({
  attributes: ['id', 'name'], // Don't select everything
});

// Use indexes
// Create index on frequently queried columns

// Avoid N+1 queries with eager loading
// BAD: N+1 problem
const posts = await Post.findAll();
for (const post of posts) {
  const author = await post.getAuthor(); // N queries!
}

// GOOD: Eager loading
const posts = await Post.findAll({
  include: [{ model: User, as: 'author' }], // 1 query with JOIN
});

// Pagination
const { count, rows } = await User.findAndCountAll({
  limit: 20,
  offset: (page - 1) * 20,
});

// Use raw queries for complex operations
const result = await sequelize.query(`
  SELECT u.id, u.name, COUNT(p.id) as post_count
  FROM users u
  LEFT JOIN posts p ON u.id = p.user_id
  GROUP BY u.id
  ORDER BY post_count DESC
  LIMIT 10
`, { type: sequelize.QueryTypes.SELECT });
```

## 9.2 Connection Pooling

```javascript
const sequelize = new Sequelize(DATABASE_URL, {
  pool: {
    max: 20,       // Max connections in pool
    min: 5,        // Min connections
    acquire: 60000, // Max time to acquire connection
    idle: 10000,   // Max idle time
  },
});
```

---

# 10. Supabase Integration

## 10.1 Supabase with Sequelize

```javascript
// Using Supabase PostgreSQL with Sequelize
const sequelize = new Sequelize(process.env.SUPABASE_DB_URL, {
  dialect: 'postgres',
  dialectOptions: {
    ssl: {
      require: true,
      rejectUnauthorized: false,
    },
  },
  logging: false,
});
```

## 10.2 Row Level Security (RLS)

```sql
-- Enable RLS on table
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own posts
CREATE POLICY "Users can view own posts" ON posts
  FOR SELECT
  USING (user_id = auth.uid());

-- Policy: Users can insert their own posts
CREATE POLICY "Users can insert own posts" ON posts
  FOR INSERT
  WITH CHECK (user_id = auth.uid());

-- Policy: Users can update their own posts
CREATE POLICY "Users can update own posts" ON posts
  FOR UPDATE
  USING (user_id = auth.uid());
```

---

# 11. Interview Questions

## Q1: What is ORM and why use it?

```javascript
const ORM_ANSWER = {
  definition: 'Object-Relational Mapping - maps database tables to objects',
  
  benefits: [
    'Write database queries using JavaScript',
    'Database-agnostic (switch between databases)',
    'Type safety and validation',
    'Protection against SQL injection',
    'Easier migrations and schema management',
  ],
  
  drawbacks: [
    'Performance overhead',
    'Learning curve',
    'Complex queries may be harder',
    'Less control over generated SQL',
  ],
};
```

## Q2: Explain ACID properties

```javascript
const ACID = {
  Atomicity: 'All operations succeed or all fail',
  Consistency: 'Database moves from one valid state to another',
  Isolation: 'Concurrent transactions dont interfere',
  Durability: 'Committed data survives crashes',
};
```

## Q3: What is N+1 query problem?

```javascript
// N+1 Problem Example:
// 1 query to get posts, then N queries to get each author

// BAD
const posts = await Post.findAll();
for (const post of posts) {
  console.log(await post.getAuthor()); // N additional queries!
}

// GOOD - Eager loading
const posts = await Post.findAll({
  include: ['author'], // Single query with JOIN
});
```

## Q4: Difference between SQL and NoSQL?

```javascript
const SQL_VS_NOSQL = {
  sql: {
    structure: 'Structured, predefined schema',
    scaling: 'Vertical (bigger server)',
    relations: 'Strong relationships, JOINs',
    examples: ['PostgreSQL', 'MySQL', 'SQLite'],
    useCase: 'Complex queries, transactions, ACID needed',
  },
  nosql: {
    structure: 'Flexible, schema-less',
    scaling: 'Horizontal (more servers)',
    relations: 'Embedded documents or references',
    examples: ['MongoDB', 'Redis', 'Cassandra'],
    useCase: 'High scalability, flexible data, caching',
  },
};
```

---

# 12. Coding Challenges

## Challenge 1: Implement soft delete

```javascript
// Soft delete - mark as deleted instead of removing
class SoftDeleteModel extends Model {
  static async softDelete(id) {
    return this.update(
      { deletedAt: new Date() },
      { where: { id } }
    );
  }
  
  static async restore(id) {
    return this.update(
      { deletedAt: null },
      { where: { id }, paranoid: false }
    );
  }
}

// Using paranoid mode in Sequelize
Post.init({
  // ... fields
}, {
  sequelize,
  paranoid: true, // Enables soft delete
});

// Delete (sets deletedAt)
await Post.destroy({ where: { id: 1 } });

// Force delete
await Post.destroy({ where: { id: 1 }, force: true });

// Query including deleted
await Post.findAll({ paranoid: false });
```

## Challenge 2: Implement pagination helper

```javascript
async function paginate(model, options = {}) {
  const {
    page = 1,
    limit = 10,
    where = {},
    order = [['createdAt', 'DESC']],
    include = [],
  } = options;
  
  const offset = (page - 1) * limit;
  
  const { count, rows } = await model.findAndCountAll({
    where,
    order,
    include,
    limit,
    offset,
    distinct: true, // Important for accurate count with includes
  });
  
  const totalPages = Math.ceil(count / limit);
  
  return {
    data: rows,
    pagination: {
      total: count,
      page,
      limit,
      totalPages,
      hasNextPage: page < totalPages,
      hasPrevPage: page > 1,
    },
  };
}

// Usage
const result = await paginate(User, {
  page: 2,
  limit: 20,
  where: { isActive: true },
  include: ['posts'],
});
```

---

**🎉 Part 2 Complete: Database & ORM**

**Topics Covered:**
- SQL Fundamentals & Advanced Queries
- PostgreSQL Data Types & JSONB
- Transactions & ACID Properties
- Sequelize Setup & Configuration
- Model Definitions with Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Interview Questions
- Coding Challenges

---

# 13. Advanced Database Concepts

## 13.1 Database Normalization

```sql
-- First Normal Form (1NF)
-- No repeating groups, atomic values
-- BAD: name = "John, Jane" (multiple values in one field)
-- GOOD: separate rows for each value

-- Second Normal Form (2NF)  
-- 1NF + no partial dependencies
-- All non-key attributes depend on entire primary key

-- Third Normal Form (3NF)
-- 2NF + no transitive dependencies
-- Non-key attributes don't depend on other non-key attributes

-- Example of normalization:
-- Unnormalized:
-- orders(order_id, customer_name, customer_email, product_name, price)

-- Normalized (3NF):
CREATE TABLE customers (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(255) UNIQUE
);

CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255),
  price DECIMAL(10,2)
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  customer_id INTEGER REFERENCES customers(id),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE order_items (
  id SERIAL PRIMARY KEY,
  order_id INTEGER REFERENCES orders(id),
  product_id INTEGER REFERENCES products(id),
  quantity INTEGER
);
```

## 13.2 Database Denormalization

```javascript
// When to denormalize for performance
const DENORMALIZATION_CASES = {
  readHeavy: 'Read-heavy workloads where JOINs are expensive',
  reporting: 'Reporting/analytics dashboards',
  caching: 'Computed fields that rarely change',
  
  techniques: {
    duplicateData: 'Store user_name in orders table',
    precomputedFields: 'Store total_amount instead of calculating',
    materializedViews: 'Pre-computed query results',
  },
  
  tradeoffs: {
    pros: ['Faster reads', 'Simpler queries'],
    cons: ['Data redundancy', 'Update complexity', 'Inconsistency risk'],
  },
};

// Example: Storing author name with posts
// Normalized (requires JOIN)
const postWithJoin = await Post.findByPk(1, {
  include: [{ model: User, as: 'author', attributes: ['name'] }],
});

// Denormalized (no JOIN needed)
// Add author_name column to posts table
const post = await Post.findByPk(1); // post.authorName already there
```

## 13.3 Indexing Deep Dive

```sql
-- Types of indexes in PostgreSQL

-- B-tree (default) - Good for equality and range queries
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_date ON orders(created_at DESC);

-- Hash - Only for equality comparisons (rarely used)
CREATE INDEX idx_users_id_hash ON users USING HASH(id);

-- GiST - Geometric data, full-text search
CREATE INDEX idx_locations_geom ON locations USING GiST(geom);

-- GIN - Arrays, JSONB, full-text search
CREATE INDEX idx_posts_tags ON posts USING GIN(tags);
CREATE INDEX idx_users_metadata ON users USING GIN(metadata jsonb_path_ops);

-- BRIN - Very large tables with linear correlation
CREATE INDEX idx_logs_timestamp ON logs USING BRIN(timestamp);

-- Partial indexes - Index subset of rows
CREATE INDEX idx_active_users ON users(email) WHERE is_active = true;

-- Expression indexes
CREATE INDEX idx_users_lower_email ON users(LOWER(email));

-- Multi-column indexes
CREATE INDEX idx_posts_user_status ON posts(user_id, status, created_at DESC);
-- This index helps queries filtering by:
-- user_id alone
-- user_id + status
-- user_id + status + created_at
-- But NOT status alone (leftmost prefix principle)

-- Covering indexes (include non-key columns)
CREATE INDEX idx_posts_covering ON posts(user_id) INCLUDE (title, status);
-- Query can be answered from index alone without table lookup
```

## 13.4 Query Execution Plans

```sql
-- Analyze query performance
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';

-- Understanding the output:
/*
Index Scan using idx_users_email on users  (cost=0.42..8.44 rows=1 width=128) (actual time=0.025..0.026 rows=1 loops=1)
  Index Cond: ((email)::text = 'test@example.com'::text)
Planning Time: 0.096 ms
Execution Time: 0.043 ms
*/

-- Key metrics to look for:
-- cost: Estimated cost (lower is better)
-- rows: Estimated vs actual rows
-- Seq Scan: Full table scan (often bad for large tables)
-- Index Scan: Using index (good)
-- Bitmap Heap Scan: Using index for multiple matches
-- Nested Loop: For each row in outer, scan inner
-- Hash Join: Build hash table from smaller table
```

```javascript
// In Sequelize, log queries for analysis
const sequelize = new Sequelize(DATABASE_URL, {
  logging: (sql, timing) => {
    console.log(`Query: ${sql}`);
    console.log(`Time: ${timing}ms`);
  },
  benchmark: true,
});
```

## 13.5 Connection Pool Management

```javascript
// Optimal pool configuration
const sequelize = new Sequelize(DATABASE_URL, {
  pool: {
    max: 20,                    // Max connections
    min: 5,                     // Min connections
    acquire: 60000,             // Max time to get connection (ms)
    idle: 10000,                // Max idle time before release
    evict: 1000,                // Check interval for idle connections
  },
  
  // Retry logic
  retry: {
    max: 3,                     // Max retry attempts
  },
});

// Check pool status
const pool = sequelize.connectionManager.pool;
console.log({
  size: pool.size,
  available: pool.available,
  pending: pool.pending,
});

// Manually release connection
const connection = await sequelize.connectionManager.getConnection();
try {
  // Use connection
} finally {
  sequelize.connectionManager.releaseConnection(connection);
}
```

---

# 14. Advanced Sequelize Patterns

## 14.1 Hooks in Detail

```javascript
// Model hooks
User.init({
  // ... fields
}, {
  hooks: {
    // Before/After Validation
    beforeValidate: (user, options) => {
      if (user.email) {
        user.email = user.email.toLowerCase().trim();
      }
    },
    afterValidate: (user, options) => {},
    
    // Before/After Create
    beforeCreate: async (user, options) => {
      user.password = await bcrypt.hash(user.password, 12);
    },
    afterCreate: async (user, options) => {
      await sendWelcomeEmail(user.email);
    },
    
    // Before/After Update
    beforeUpdate: async (user, options) => {
      if (user.changed('password')) {
        user.password = await bcrypt.hash(user.password, 12);
      }
    },
    afterUpdate: async (user, options) => {
      await invalidateCache(`user:${user.id}`);
    },
    
    // Before/After Destroy
    beforeDestroy: async (user, options) => {
      await archiveUserData(user);
    },
    afterDestroy: async (user, options) => {
      await redis.del(`user:${user.id}`);
    },
    
    // Before/After Bulk operations
    beforeBulkCreate: (instances, options) => {},
    afterBulkCreate: (instances, options) => {},
    beforeBulkUpdate: (options) => {},
    afterBulkUpdate: (options) => {},
    beforeBulkDestroy: (options) => {},
    afterBulkDestroy: (options) => {},
    
    // For find operations
    beforeFind: (options) => {
      // Modify query options
      if (!options.paranoid) {
        options.where = { ...options.where, deletedAt: null };
      }
    },
    afterFind: (results, options) => {
      // Process results
    },
  },
});

// Global hooks (apply to all models)
sequelize.addHook('beforeCreate', (instance, options) => {
  console.log(`Creating ${instance.constructor.name}`);
});
```

## 14.2 Advanced Scopes

```javascript
// Complex scopes
User.init({
  // ... fields
}, {
  scopes: {
    // Static scope
    active: {
      where: { isActive: true },
    },
    
    // Scope with includes
    withPosts: {
      include: [{ model: Post, as: 'posts' }],
    },
    
    // Function scope (dynamic parameters)
    byRole(role) {
      return {
        where: { role },
      };
    },
    
    // Scope with date range
    createdAfter(date) {
      return {
        where: {
          createdAt: { [Op.gte]: date },
        },
      };
    },
    
    // Combined conditions
    recentlyActive: {
      where: {
        isActive: true,
        lastLoginAt: {
          [Op.gte]: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000),
        },
      },
    },
  },
});

// Using scopes
const admins = await User.scope('active', 'byRole', ['admin']).findAll();
const recentUsers = await User.scope('recentlyActive', 'withPosts').findAll();

// Merge scopes
const users = await User.scope(['active', { method: ['createdAfter', new Date('2024-01-01')] }]).findAll();
```

## 14.3 Virtual Fields & Getters/Setters

```javascript
User.init({
  firstName: DataTypes.STRING,
  lastName: DataTypes.STRING,
  email: {
    type: DataTypes.STRING,
    set(value) {
      // Setter - called when setting value
      this.setDataValue('email', value.toLowerCase().trim());
    },
    get() {
      // Getter - called when getting value
      return this.getDataValue('email');
    },
  },
  password: {
    type: DataTypes.STRING,
    set(value) {
      // Hash on set
      this.setDataValue('password', bcrypt.hashSync(value, 12));
    },
  },
  // Virtual field (not stored in DB)
  fullName: {
    type: DataTypes.VIRTUAL,
    get() {
      return `${this.firstName} ${this.lastName}`;
    },
    set(value) {
      const [first, ...rest] = value.split(' ');
      this.setDataValue('firstName', first);
      this.setDataValue('lastName', rest.join(' '));
    },
  },
  // Virtual with dependencies
  initials: {
    type: DataTypes.VIRTUAL,
    get() {
      return `${this.firstName?.[0] || ''}${this.lastName?.[0] || ''}`.toUpperCase();
    },
  },
}, { sequelize });

// Usage
const user = await User.create({ firstName: 'John', lastName: 'Doe' });
console.log(user.fullName);   // 'John Doe'
console.log(user.initials);   // 'JD'
```

---

# 15. More Interview Questions

## Q5: What are database transactions and isolation levels?

```javascript
const TRANSACTION_ISOLATION = {
  READ_UNCOMMITTED: {
    description: 'Can read uncommitted changes from other transactions',
    problems: ['Dirty reads', 'Non-repeatable reads', 'Phantom reads'],
    useCase: 'Never use, very unsafe',
  },
  
  READ_COMMITTED: {
    description: 'Can only read committed data',
    problems: ['Non-repeatable reads', 'Phantom reads'],
    useCase: 'Default in PostgreSQL, good for most cases',
  },
  
  REPEATABLE_READ: {
    description: 'Same query returns same results within transaction',
    problems: ['Phantom reads'],
    useCase: 'Financial transactions, inventory',
  },
  
  SERIALIZABLE: {
    description: 'Transactions execute as if serial, one at a time',
    problems: ['Performance impact', 'Potential deadlocks'],
    useCase: 'Critical data integrity needs',
  },
};

// Example in Sequelize
await sequelize.transaction(
  { isolationLevel: Transaction.ISOLATION_LEVELS.SERIALIZABLE },
  async (t) => {
    // Critical operations
  }
);
```

## Q6: Explain database deadlocks and how to prevent them

```javascript
const DEADLOCK_PREVENTION = {
  what: 'Two transactions waiting for each other\'s locks',
  
  example: `
    Transaction 1: LOCK A, then try to LOCK B
    Transaction 2: LOCK B, then try to LOCK A
    Both wait forever...
  `,
  
  prevention: {
    lockOrdering: 'Always acquire locks in same order',
    shortTransactions: 'Keep transactions as short as possible',
    timeouts: 'Set lock_timeout to fail faster',
    skipLocked: 'Use SKIP LOCKED for queue-like tables',
  },
  
  handling: 'Catch deadlock error and retry transaction',
};

// Retry on deadlock
async function executeWithRetry(operation, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await sequelize.transaction(operation);
    } catch (error) {
      if (error.name === 'SequelizeDatabaseError' && 
          error.original?.code === '40P01' && // PostgreSQL deadlock code
          attempt < maxRetries) {
        await sleep(100 * attempt); // Exponential backoff
        continue;
      }
      throw error;
    }
  }
}
```

## Q7: How do you handle database migrations in production?

```javascript
const MIGRATION_BEST_PRACTICES = {
  principles: [
    'Always test migrations on staging first',
    'Make migrations backward compatible',
    'Use transactions for safety',
    'Have a rollback strategy',
  ],
  
  dangerousOperations: {
    dropColumn: 'First deploy code that doesn\'t use it',
    renameColumn: 'Add new column, copy data, update code, drop old',
    addNotNull: 'Add nullable first, fill data, then add constraint',
    changeType: 'Create new column, migrate data, swap',
  },
  
  safeDeploymentOrder: [
    '1. Deploy app that works with both schemas',
    '2. Run migrations',
    '3. Deploy app that uses new schema',
    '4. Clean up old columns/tables (optional migration)',
  ],
};
```

## Q8: What is the difference between INNER JOIN, LEFT JOIN, RIGHT JOIN?

```sql
-- Sample tables
-- users: id, name
-- orders: id, user_id, total

-- INNER JOIN: Only matching rows from both tables
SELECT u.name, o.total 
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
-- Returns: Only users who have orders

-- LEFT JOIN: All rows from left table, matching from right
SELECT u.name, o.total 
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
-- Returns: All users, orders are NULL for users without orders

-- RIGHT JOIN: All rows from right table, matching from left
SELECT u.name, o.total 
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;
-- Returns: All orders, even if user was deleted (user.name = NULL)

-- FULL OUTER JOIN: All rows from both tables
SELECT u.name, o.total 
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;
-- Returns: All users and all orders, NULLs where no match
```

```javascript
// In Sequelize
// INNER JOIN (default)
const usersWithOrders = await User.findAll({
  include: [{ model: Order, as: 'orders', required: true }],
});

// LEFT JOIN
const allUsers = await User.findAll({
  include: [{ model: Order, as: 'orders', required: false }],
});
```

---

# 16. More Coding Challenges

## Challenge 3: Implement optimistic locking

```javascript
// Optimistic locking prevents lost updates
// Add version column to detect concurrent modifications

Post.init({
  title: DataTypes.STRING,
  content: DataTypes.TEXT,
  version: {
    type: DataTypes.INTEGER,
    defaultValue: 0,
  },
}, {
  sequelize,
  version: true, // Enable optimistic locking
});

// Sequelize automatically increments version on update
// Throws OptimisticLockError if version mismatch

async function updatePost(id, data, expectedVersion) {
  const [affectedRows] = await Post.update(data, {
    where: { 
      id, 
      version: expectedVersion,
    },
  });
  
  if (affectedRows === 0) {
    throw new Error('Optimistic lock failed - record was modified');
  }
  
  return Post.findByPk(id);
}

// In controller
app.put('/posts/:id', async (req, res) => {
  try {
    const post = await updatePost(req.params.id, req.body, req.body.version);
    res.json(post);
  } catch (error) {
    if (error.message.includes('Optimistic lock')) {
      return res.status(409).json({ error: 'Conflict - please reload and try again' });
    }
    throw error;
  }
});
```

## Challenge 4: Implement cursor-based pagination

```javascript
// Cursor pagination is better than offset for large datasets
// and provides stable results when data changes

async function paginateWithCursor(model, { cursor, limit = 20, order = 'DESC' }) {
  const where = {};
  
  if (cursor) {
    // Decode cursor (base64 encoded id:timestamp)
    const decoded = Buffer.from(cursor, 'base64').toString('utf8');
    const [id, timestamp] = decoded.split(':');
    
    where[Op.or] = [
      { createdAt: { [order === 'DESC' ? Op.lt : Op.gt]: new Date(timestamp) } },
      {
        createdAt: new Date(timestamp),
        id: { [order === 'DESC' ? Op.lt : Op.gt]: parseInt(id) },
      },
    ];
  }
  
  const items = await model.findAll({
    where,
    order: [['createdAt', order], ['id', order]],
    limit: limit + 1, // Fetch one extra to check if there's more
  });
  
  const hasNextPage = items.length > limit;
  const results = hasNextPage ? items.slice(0, -1) : items;
  
  const nextCursor = hasNextPage 
    ? Buffer.from(`${results[results.length - 1].id}:${results[results.length - 1].createdAt.toISOString()}`).toString('base64')
    : null;
  
  return {
    data: results,
    pageInfo: {
      hasNextPage,
      endCursor: nextCursor,
    },
  };
}

// Usage
app.get('/posts', async (req, res) => {
  const { cursor, limit } = req.query;
  const result = await paginateWithCursor(Post, { cursor, limit: parseInt(limit) || 20 });
  res.json(result);
});
```

## Challenge 5: Implement search with full-text search

```sql
-- Create full-text search index
ALTER TABLE posts ADD COLUMN search_vector tsvector;

CREATE INDEX idx_posts_search ON posts USING GIN(search_vector);

-- Update trigger to keep search vector in sync
CREATE OR REPLACE FUNCTION update_post_search_vector()
RETURNS trigger AS $$
BEGIN
  NEW.search_vector := 
    setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(NEW.content, '')), 'B');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER post_search_vector_update
  BEFORE INSERT OR UPDATE ON posts
  FOR EACH ROW EXECUTE FUNCTION update_post_search_vector();
```

```javascript
// Search in Sequelize with raw query
async function searchPosts(query, { limit = 20, offset = 0 }) {
  const results = await sequelize.query(`
    SELECT 
      id, title, content,
      ts_rank(search_vector, plainto_tsquery('english', :query)) as rank
    FROM posts
    WHERE search_vector @@ plainto_tsquery('english', :query)
    ORDER BY rank DESC
    LIMIT :limit OFFSET :offset
  `, {
    replacements: { query, limit, offset },
    model: Post,
    mapToModel: true,
  });
  
  return results;
}
```

---

**🎉 Part 2 Complete: Database & ORM (Extended)**

**Topics Covered:**
- SQL Fundamentals & Advanced Queries
- PostgreSQL Data Types & JSONB
- Transactions & ACID Properties
- Sequelize Setup & Configuration
- Model Definitions with Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Database Normalization & Denormalization
- Indexing Strategies (B-tree, GIN, Partial)
- Query Execution Plans
- Connection Pooling
- Advanced Hooks & Scopes
- Virtual Fields & Getters/Setters
- 8+ Interview Questions
- 5+ Coding Challenges (Pagination, Search, Locking)

---

# 15. Database Replication

## 15.1 Understanding Replication

```javascript
const REPLICATION_CONCEPTS = {
  purpose: [
    'High availability (failover)',
    'Read scaling (distribute load)',
    'Disaster recovery (backups)',
    'Geographic distribution (reduce latency)',
  ],
  
  types: {
    synchronous: {
      description: 'Primary waits for replica confirmation',
      pros: 'Strong consistency, no data loss',
      cons: 'Higher latency, reduced throughput',
      useCase: 'Financial transactions, critical data',
    },
    asynchronous: {
      description: 'Primary does not wait for replica',
      pros: 'Lower latency, higher throughput',
      cons: 'Potential data loss on failover',
      useCase: 'Most web applications',
    },
  },
  
  topologies: {
    primaryReplica: 'One primary, multiple read replicas',
    primaryPrimary: 'Multiple primaries (conflict resolution needed)',
    cascading: 'Replicas can replicate to other replicas',
  },
};
```

## 15.2 PostgreSQL Replication Setup

```bash
# postgresql.conf on PRIMARY
wal_level = replica
max_wal_senders = 3
wal_keep_size = 64MB
synchronous_commit = on

# pg_hba.conf on PRIMARY
host replication replicator 10.0.0.0/24 md5

# Create replication user
CREATE USER replicator WITH REPLICATION ENCRYPTED PASSWORD 'secret';
```

```bash
# On REPLICA - create base backup
pg_basebackup -h primary-host -D /var/lib/postgresql/data -U replicator -P

# standby.signal file (PostgreSQL 12+)
touch /var/lib/postgresql/data/standby.signal

# postgresql.conf on REPLICA
primary_conninfo = 'host=primary-host port=5432 user=replicator password=secret'
hot_standby = on
```

## 15.3 Read Replicas in Sequelize

```javascript
import { Sequelize } from 'sequelize';

const sequelize = new Sequelize({
  dialect: 'postgres',
  replication: {
    read: [
      { host: 'replica-1.example.com', username: 'user', password: 'pass' },
      { host: 'replica-2.example.com', username: 'user', password: 'pass' },
    ],
    write: {
      host: 'primary.example.com',
      username: 'user',
      password: 'pass',
    },
  },
  pool: {
    max: 20,
    idle: 30000,
  },
});

// Queries automatically use appropriate connection
// SELECT queries go to read replicas (round-robin)
const users = await User.findAll(); // Uses read replica

// Write queries go to primary
const newUser = await User.create({ name: 'John' }); // Uses primary

// Force specific connection
await User.findAll({
  useMaster: true, // Force use of primary for reads
});
```

---

# 16. MongoDB Fundamentals

## 16.1 Document Database Concepts

```javascript
const MONGODB_VS_POSTGRES = {
  postgres: {
    type: 'Relational (SQL)',
    schema: 'Strict, predefined',
    scaling: 'Vertical (scale up)',
    joins: 'Excellent',
    transactions: 'ACID compliant',
    useCase: 'Complex relationships, ACID requirements',
  },
  
  mongodb: {
    type: 'Document (NoSQL)',
    schema: 'Flexible, dynamic',
    scaling: 'Horizontal (sharding)',
    joins: 'Limited ($lookup)',
    transactions: 'Supported (with limitations)',
    useCase: 'Rapid iteration, unstructured data',
  },
  
  whenToUse: {
    postgres: [
      'Complex joins and relationships',
      'Strong consistency requirements',
      'Financial data',
      'Reporting and analytics',
    ],
    mongodb: [
      'Flexible/evolving schema',
      'High write throughput',
      'Geospatial data',
      'Real-time analytics',
      'Content management',
    ],
  },
};
```

## 16.2 MongoDB with Mongoose

```javascript
import mongoose from 'mongoose';

// Connect to MongoDB
await mongoose.connect('mongodb://localhost:27017/myapp', {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

// Define Schema
const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true,
    validate: {
      validator: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v),
      message: 'Invalid email format',
    },
  },
  name: { type: String, required: true },
  age: { type: Number, min: 0, max: 150 },
  role: { type: String, enum: ['user', 'admin', 'moderator'], default: 'user' },
  
  // Embedded document
  profile: {
    bio: String,
    avatar: String,
    socialLinks: [{ platform: String, url: String }],
  },
  
  // Reference to another collection
  posts: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Post' }],
  
  // Timestamps
  createdAt: { type: Date, default: Date.now },
  updatedAt: Date,
}, {
  timestamps: true, // Auto-manage createdAt/updatedAt
  toJSON: { virtuals: true },
});

// Indexes
userSchema.index({ email: 1 }); // Single field
userSchema.index({ name: 'text', 'profile.bio': 'text' }); // Text search

// Virtual fields
userSchema.virtual('displayName').get(function() {
  return `${this.name} (${this.email})`;
});

// Instance methods
userSchema.methods.isAdmin = function() {
  return this.role === 'admin';
};

// Static methods
userSchema.statics.findByEmail = function(email) {
  return this.findOne({ email: email.toLowerCase() });
};

// Middleware (hooks)
userSchema.pre('save', function(next) {
  this.updatedAt = new Date();
  next();
});

const User = mongoose.model('User', userSchema);

// CRUD Operations
// Create
const user = await User.create({
  email: 'john@example.com',
  name: 'John Doe',
  profile: { bio: 'Developer' },
});

// Read
const users = await User.find({ role: 'user' })
  .select('name email')
  .sort({ createdAt: -1 })
  .limit(10);

const userWithPosts = await User.findById(id).populate('posts');

// Update
await User.findByIdAndUpdate(id, {
  $set: { name: 'Jane' },
  $push: { posts: postId },
});

// Delete
await User.findByIdAndDelete(id);
```

## 16.3 MongoDB Aggregation Pipeline

```javascript
// Complex aggregation example
const analytics = await User.aggregate([
  // Stage 1: Filter
  { $match: { createdAt: { $gte: startDate } } },
  
  // Stage 2: Lookup (join)
  {
    $lookup: {
      from: 'posts',
      localField: '_id',
      foreignField: 'author',
      as: 'userPosts',
    },
  },
  
  // Stage 3: Add computed fields
  {
    $addFields: {
      postCount: { $size: '$userPosts' },
      isActive: { $gt: [{ $size: '$userPosts' }, 0] },
    },
  },
  
  // Stage 4: Group
  {
    $group: {
      _id: '$role',
      count: { $sum: 1 },
      avgPosts: { $avg: '$postCount' },
      users: { $push: { name: '$name', posts: '$postCount' } },
    },
  },
  
  // Stage 5: Sort
  { $sort: { count: -1 } },
  
  // Stage 6: Project (shape output)
  {
    $project: {
      role: '$_id',
      userCount: '$count',
      averagePosts: { $round: ['$avgPosts', 2] },
      topUsers: { $slice: ['$users', 5] },
    },
  },
]);
```

---

# 17. Prisma ORM

## 17.1 Prisma Setup

```bash
npm install prisma @prisma/client
npx prisma init
```

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  role      Role     @default(USER)
  posts     Post[]
  profile   Profile?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  @@index([email])
  @@map("users")
}

model Profile {
  id     String @id @default(uuid())
  bio    String?
  avatar String?
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId String @unique
  
  @@map("profiles")
}

model Post {
  id        String   @id @default(uuid())
  title     String
  content   String
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  tags      Tag[]
  createdAt DateTime @default(now())
  
  @@index([authorId])
  @@map("posts")
}

model Tag {
  id    String @id @default(uuid())
  name  String @unique
  posts Post[]
  
  @@map("tags")
}

enum Role {
  USER
  ADMIN
  MODERATOR
}
```

## 17.2 Prisma Client Usage

```javascript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  log: ['query', 'info', 'warn', 'error'],
});

// CRUD Operations
// Create
const user = await prisma.user.create({
  data: {
    email: 'john@example.com',
    name: 'John Doe',
    profile: {
      create: { bio: 'Developer' },
    },
    posts: {
      create: [
        { title: 'First Post', content: 'Hello World' },
      ],
    },
  },
  include: {
    profile: true,
    posts: true,
  },
});

// Read with relations
const users = await prisma.user.findMany({
  where: {
    role: 'USER',
    posts: { some: { published: true } },
  },
  select: {
    id: true,
    name: true,
    email: true,
    _count: { select: { posts: true } },
  },
  orderBy: { createdAt: 'desc' },
  take: 10,
});

// Update
const updated = await prisma.user.update({
  where: { email: 'john@example.com' },
  data: {
    name: 'John Updated',
    posts: {
      updateMany: {
        where: { published: false },
        data: { published: true },
      },
    },
  },
});

// Upsert
const upserted = await prisma.user.upsert({
  where: { email: 'test@example.com' },
  create: { email: 'test@example.com', name: 'Test' },
  update: { name: 'Test Updated' },
});

// Delete with cascade
await prisma.user.delete({
  where: { id: userId },
});

// Transactions
const result = await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({ data: { ... } });
  const post = await tx.post.create({ data: { authorId: user.id, ... } });
  return { user, post };
});
```

## 17.3 Sequelize vs Prisma Comparison

```javascript
const ORM_COMPARISON = {
  prisma: {
    typing: 'Type-safe (auto-generated types)',
    schema: 'Prisma Schema Language (declarative)',
    migrations: 'Auto-generated, can be reviewed',
    rawQueries: 'prisma.$queryRaw, prisma.$executeRaw',
    relations: 'Explicit in queries (include/select)',
    learning: 'Easier for TypeScript developers',
  },
  
  sequelize: {
    typing: 'Manual TypeScript setup',
    schema: 'JavaScript/TypeScript models',
    migrations: 'Manual migration files',
    rawQueries: 'sequelize.query()',
    relations: 'Defined in model associations',
    learning: 'More traditional ORM approach',
  },
  
  usePrisma: [
    'New TypeScript projects',
    'Type safety is priority',
    'Prefer declarative schema',
  ],
  
  useSequelize: [
    'Existing Sequelize projects',
    'Need fine-grained control',
    'Complex raw SQL requirements',
  ],
};
```

---

# 18. Data Modeling Patterns

## 18.1 Soft Deletes

```javascript
// Sequelize - Soft Delete
const User = sequelize.define('User', {
  name: DataTypes.STRING,
  deletedAt: DataTypes.DATE,
}, {
  paranoid: true, // Enable soft deletes
});

// Queries automatically exclude soft-deleted
await User.findAll(); // Only non-deleted

// Include soft-deleted
await User.findAll({ paranoid: false });

// Soft delete
await user.destroy(); // Sets deletedAt

// Restore
await user.restore();

// Hard delete
await user.destroy({ force: true });
```

## 18.2 Audit Logging

```javascript
// Track all changes to a model
const AuditLog = sequelize.define('AuditLog', {
  tableName: DataTypes.STRING,
  recordId: DataTypes.STRING,
  action: DataTypes.ENUM('CREATE', 'UPDATE', 'DELETE'),
  oldValues: DataTypes.JSONB,
  newValues: DataTypes.JSONB,
  userId: DataTypes.UUID,
  timestamp: {
    type: DataTypes.DATE,
    defaultValue: DataTypes.NOW,
  },
});

// Hook for any model
const addAuditHooks = (model) => {
  model.addHook('afterCreate', async (instance, options) => {
    await AuditLog.create({
      tableName: model.tableName,
      recordId: instance.id,
      action: 'CREATE',
      newValues: instance.toJSON(),
      userId: options.userId,
    });
  });
  
  model.addHook('afterUpdate', async (instance, options) => {
    await AuditLog.create({
      tableName: model.tableName,
      recordId: instance.id,
      action: 'UPDATE',
      oldValues: instance._previousDataValues,
      newValues: instance.toJSON(),
      userId: options.userId,
    });
  });
  
  model.addHook('afterDestroy', async (instance, options) => {
    await AuditLog.create({
      tableName: model.tableName,
      recordId: instance.id,
      action: 'DELETE',
      oldValues: instance.toJSON(),
      userId: options.userId,
    });
  });
};

// Apply to models
addAuditHooks(User);
addAuditHooks(Post);
```

## 18.3 Multi-Tenancy Patterns

```javascript
// Schema-based multi-tenancy
const getTenantSchema = (tenantId) => {
  return new Sequelize({
    database: 'shared_db',
    schema: `tenant_${tenantId}`,
    ...config,
  });
};

// Row-based multi-tenancy
const User = sequelize.define('User', {
  tenantId: {
    type: DataTypes.UUID,
    allowNull: false,
  },
  name: DataTypes.STRING,
}, {
  defaultScope: {
    // Always filter by tenant in current context
  },
});

// Middleware to set tenant context
const tenantMiddleware = async (req, res, next) => {
  const tenantId = req.headers['x-tenant-id'];
  
  if (!tenantId) {
    return res.status(400).json({ error: 'Tenant ID required' });
  }
  
  req.tenantId = tenantId;
  
  // Add tenant filter to all queries
  User.addScope('defaultScope', {
    where: { tenantId },
  }, { override: true });
  
  next();
};

// All queries automatically filtered
app.get('/users', async (req, res) => {
  const users = await User.findAll(); // Only this tenant's users
  res.json(users);
});
```

---

# 19. More Interview Questions

## Q9: Explain database sharding strategies

```javascript
const SHARDING_STRATEGIES = {
  what: 'Splitting data across multiple databases',
  
  strategies: {
    range: {
      how: 'Shard by value ranges (e.g., user_id 1-1M on shard1)',
      pros: 'Simple, range queries work well',
      cons: 'Can create hotspots (uneven distribution)',
    },
    
    hash: {
      how: 'Hash shard key to determine shard (e.g., hash(user_id) % 4)',
      pros: 'Even distribution',
      cons: 'Range queries span all shards',
    },
    
    directory: {
      how: 'Lookup table maps keys to shards',
      pros: 'Flexible, can rebalance easily',
      cons: 'Directory is single point of failure',
    },
    
    geographic: {
      how: 'Shard by location (e.g., US data on shard1, EU on shard2)',
      pros: 'Reduces latency, data locality',
      cons: 'Cross-region queries are slow',
    },
  },
  
  challenges: [
    'Cross-shard queries (JOIN across shards)',
    'Maintaining referential integrity',
    'Rebalancing (adding/removing shards)',
    'Distributed transactions',
  ],
};
```

## Q10: What are database views and materialized views?

```sql
-- Regular View: Virtual table, query runs each time
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active'
  AND last_login > NOW() - INTERVAL '30 days';

-- Query the view (runs underlying query)
SELECT * FROM active_users WHERE name LIKE 'John%';

-- Materialized View: Cached result, stored on disk
CREATE MATERIALIZED VIEW user_stats AS
SELECT 
  u.id,
  u.name,
  COUNT(p.id) as post_count,
  MAX(p.created_at) as last_post_date
FROM users u
LEFT JOIN posts p ON p.author_id = u.id
GROUP BY u.id, u.name;

-- Refresh materialized view (manual)
REFRESH MATERIALIZED VIEW user_stats;

-- Refresh concurrently (non-blocking, requires unique index)
CREATE UNIQUE INDEX ON user_stats (id);
REFRESH MATERIALIZED VIEW CONCURRENTLY user_stats;
```

```javascript
const VIEWS_COMPARISON = {
  regularView: {
    storage: 'No storage, query runs each time',
    performance: 'Slower for complex queries',
    freshness: 'Always current',
    updateable: 'Sometimes (simple views)',
  },
  
  materializedView: {
    storage: 'Stores result on disk',
    performance: 'Fast reads (like a table)',
    freshness: 'Stale until refreshed',
    updateable: 'No (read-only)',
  },
  
  useCases: {
    regularView: 'Security (hide columns), simplify queries',
    materializedView: 'Expensive aggregations, reporting, dashboards',
  },
};
```

## Q11: How do you handle database connection failures gracefully?

```javascript
import { Sequelize } from 'sequelize';

const sequelize = new Sequelize(process.env.DATABASE_URL, {
  retry: {
    max: 5,
    timeout: 30000,
    match: [
      Sequelize.ConnectionError,
      Sequelize.ConnectionTimedOutError,
      Sequelize.TimeoutError,
    ],
  },
  pool: {
    max: 10,
    min: 2,
    acquire: 30000,
    idle: 10000,
    evict: 1000,
    validate: (connection) => {
      // Validate connection before using
      return connection.query('SELECT 1');
    },
  },
});

// Connection with retry logic
async function connectWithRetry(maxRetries = 5) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      await sequelize.authenticate();
      console.log('Database connected');
      return;
    } catch (error) {
      console.error(`Connection attempt ${i + 1} failed:`, error.message);
      
      if (i < maxRetries - 1) {
        const delay = Math.min(1000 * Math.pow(2, i), 30000); // Exponential backoff
        console.log(`Retrying in ${delay}ms...`);
        await new Promise(resolve => setTimeout(resolve, delay));
      }
    }
  }
  
  throw new Error('Failed to connect after max retries');
}

// Health check endpoint
app.get('/health', async (req, res) => {
  try {
    await sequelize.query('SELECT 1');
    res.json({ status: 'healthy', database: 'connected' });
  } catch (error) {
    res.status(503).json({
      status: 'unhealthy',
      database: 'disconnected',
      error: error.message,
    });
  }
});
```

---

# 20. More Coding Challenges

## Challenge 6: Implement a query builder

```javascript
class QueryBuilder {
  constructor(model) {
    this.model = model;
    this.query = {
      where: {},
      include: [],
      order: [],
      attributes: null,
      limit: null,
      offset: null,
    };
  }
  
  where(field, operator, value) {
    if (value === undefined) {
      // Two-arg form: where('name', 'John')
      this.query.where[field] = operator;
    } else {
      // Three-arg form: where('age', '>', 18)
      const opMap = {
        '>': Op.gt,
        '>=': Op.gte,
        '<': Op.lt,
        '<=': Op.lte,
        '!=': Op.ne,
        'LIKE': Op.like,
        'IN': Op.in,
      };
      this.query.where[field] = { [opMap[operator]]: value };
    }
    return this;
  }
  
  whereIn(field, values) {
    this.query.where[field] = { [Op.in]: values };
    return this;
  }
  
  include(association, options = {}) {
    this.query.include.push({ association, ...options });
    return this;
  }
  
  orderBy(field, direction = 'ASC') {
    this.query.order.push([field, direction.toUpperCase()]);
    return this;
  }
  
  select(...fields) {
    this.query.attributes = fields;
    return this;
  }
  
  limit(count) {
    this.query.limit = count;
    return this;
  }
  
  offset(count) {
    this.query.offset = count;
    return this;
  }
  
  paginate(page, perPage = 10) {
    this.query.limit = perPage;
    this.query.offset = (page - 1) * perPage;
    return this;
  }
  
  async get() {
    return this.model.findAll(this.query);
  }
  
  async first() {
    return this.model.findOne(this.query);
  }
  
  async count() {
    return this.model.count({ where: this.query.where });
  }
}

// Usage
const users = await new QueryBuilder(User)
  .where('role', 'admin')
  .where('age', '>=', 18)
  .include('posts', { where: { published: true } })
  .select('id', 'name', 'email')
  .orderBy('createdAt', 'DESC')
  .paginate(2, 20)
  .get();
```

## Challenge 7: Implement database seeding with relationships

```javascript
// seeders/seed.js
import { faker } from '@faker-js/faker';

class Seeder {
  static async run() {
    await this.seedUsers(50);
    await this.seedPosts(200);
    await this.seedComments(500);
    await this.seedTags(20);
    await this.seedPostTags();
  }
  
  static async seedUsers(count) {
    const users = [];
    
    for (let i = 0; i < count; i++) {
      users.push({
        email: faker.internet.email().toLowerCase(),
        name: faker.person.fullName(),
        password: await bcrypt.hash('password123', 10),
        role: faker.helpers.arrayElement(['user', 'user', 'user', 'admin']),
        createdAt: faker.date.past({ years: 2 }),
      });
    }
    
    await User.bulkCreate(users, { ignoreDuplicates: true });
    console.log(`✓ Seeded ${count} users`);
  }
  
  static async seedPosts(count) {
    const users = await User.findAll({ attributes: ['id'] });
    const posts = [];
    
    for (let i = 0; i < count; i++) {
      posts.push({
        title: faker.lorem.sentence(),
        content: faker.lorem.paragraphs(3),
        published: faker.datatype.boolean(0.7),
        authorId: faker.helpers.arrayElement(users).id,
        createdAt: faker.date.past({ years: 1 }),
      });
    }
    
    await Post.bulkCreate(posts);
    console.log(`✓ Seeded ${count} posts`);
  }
  
  static async seedComments(count) {
    const users = await User.findAll({ attributes: ['id'] });
    const posts = await Post.findAll({ attributes: ['id'] });
    const comments = [];
    
    for (let i = 0; i < count; i++) {
      comments.push({
        content: faker.lorem.sentences(2),
        authorId: faker.helpers.arrayElement(users).id,
        postId: faker.helpers.arrayElement(posts).id,
        createdAt: faker.date.past({ years: 1 }),
      });
    }
    
    await Comment.bulkCreate(comments);
    console.log(`✓ Seeded ${count} comments`);
  }
  
  static async seedTags(count) {
    const tagNames = new Set();
    while (tagNames.size < count) {
      tagNames.add(faker.word.noun().toLowerCase());
    }
    
    const tags = Array.from(tagNames).map(name => ({ name }));
    await Tag.bulkCreate(tags, { ignoreDuplicates: true });
    console.log(`✓ Seeded ${count} tags`);
  }
  
  static async seedPostTags() {
    const posts = await Post.findAll({ attributes: ['id'] });
    const tags = await Tag.findAll({ attributes: ['id'] });
    const postTags = [];
    
    for (const post of posts) {
      const tagCount = faker.number.int({ min: 1, max: 5 });
      const selectedTags = faker.helpers.arrayElements(tags, tagCount);
      
      for (const tag of selectedTags) {
        postTags.push({ postId: post.id, tagId: tag.id });
      }
    }
    
    await PostTag.bulkCreate(postTags, { ignoreDuplicates: true });
    console.log(`✓ Seeded post-tag relationships`);
  }
}

// Run seeder
Seeder.run()
  .then(() => console.log('Seeding complete!'))
  .catch(console.error)
  .finally(() => process.exit());
```

---

**🎉 Part 2 Complete: Database & ORM (Extended)**

**Topics Covered:**
- SQL Fundamentals & Advanced Queries
- PostgreSQL Data Types & JSONB
- Transactions & ACID Properties
- Sequelize Setup & Configuration
- Model Definitions with Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Database Normalization & Denormalization
- Indexing Strategies (B-tree, GIN, Partial)
- Query Execution Plans
- Connection Pooling
- Advanced Hooks & Scopes
- Virtual Fields & Getters/Setters
- Database Replication
- MongoDB Fundamentals with Mongoose
- MongoDB Aggregation Pipeline
- Prisma ORM
- Sequelize vs Prisma Comparison
- Data Modeling Patterns (Soft Deletes, Audit Logs, Multi-Tenancy)
- 11+ Interview Questions
- 7+ Coding Challenges

---

# 17. PostgreSQL Advanced Features

## 17.1 Stored Procedures

```sql
-- Create a stored procedure for complex operations
CREATE OR REPLACE PROCEDURE transfer_funds(
    from_account_id INT,
    to_account_id INT,
    amount DECIMAL(10, 2)
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- Start implicit transaction
    
    -- Check balance
    IF (SELECT balance FROM accounts WHERE id = from_account_id) < amount THEN
        RAISE EXCEPTION 'Insufficient funds';
    END IF;
    
    -- Deduct from sender
    UPDATE accounts 
    SET balance = balance - amount,
        updated_at = NOW()
    WHERE id = from_account_id;
    
    -- Add to receiver
    UPDATE accounts 
    SET balance = balance + amount,
        updated_at = NOW()
    WHERE id = to_account_id;
    
    -- Log the transaction
    INSERT INTO transactions (from_account, to_account, amount, created_at)
    VALUES (from_account_id, to_account_id, amount, NOW());
    
    -- Commit happens automatically if no exception
END;
$$;

-- Call the procedure
CALL transfer_funds(1, 2, 100.00);
```

## 17.2 Database Functions

```sql
-- Function to calculate user statistics
CREATE OR REPLACE FUNCTION get_user_stats(user_id_param INT)
RETURNS TABLE (
    total_orders INT,
    total_spent DECIMAL(10, 2),
    avg_order_value DECIMAL(10, 2),
    first_order_date DATE,
    last_order_date DATE,
    loyalty_tier VARCHAR
)
LANGUAGE plpgsql
AS $$
DECLARE
    spent DECIMAL(10, 2);
BEGIN
    -- Calculate values
    SELECT 
        COUNT(*),
        COALESCE(SUM(total_amount), 0),
        COALESCE(AVG(total_amount), 0),
        MIN(created_at)::DATE,
        MAX(created_at)::DATE
    INTO 
        total_orders,
        total_spent,
        avg_order_value,
        first_order_date,
        last_order_date
    FROM orders
    WHERE user_id = user_id_param;
    
    -- Calculate loyalty tier
    IF total_spent >= 10000 THEN
        loyalty_tier := 'PLATINUM';
    ELSIF total_spent >= 5000 THEN
        loyalty_tier := 'GOLD';
    ELSIF total_spent >= 1000 THEN
        loyalty_tier := 'SILVER';
    ELSE
        loyalty_tier := 'BRONZE';
    END IF;
    
    RETURN NEXT;
END;
$$;

-- Use the function
SELECT * FROM get_user_stats(123);
```

## 17.3 Triggers

```sql
-- Create audit trigger for tracking changes
CREATE OR REPLACE FUNCTION audit_trigger_function()
RETURNS TRIGGER 
LANGUAGE plpgsql
AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (
            table_name, 
            operation, 
            new_data, 
            created_at, 
            user_id
        ) VALUES (
            TG_TABLE_NAME, 
            'INSERT', 
            row_to_json(NEW), 
            NOW(),
            current_setting('app.current_user_id', true)::INT
        );
        RETURN NEW;
        
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (
            table_name, 
            operation, 
            old_data, 
            new_data, 
            created_at,
            user_id
        ) VALUES (
            TG_TABLE_NAME, 
            'UPDATE', 
            row_to_json(OLD), 
            row_to_json(NEW), 
            NOW(),
            current_setting('app.current_user_id', true)::INT
        );
        RETURN NEW;
        
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (
            table_name, 
            operation, 
            old_data, 
            created_at,
            user_id
        ) VALUES (
            TG_TABLE_NAME, 
            'DELETE', 
            row_to_json(OLD), 
            NOW(),
            current_setting('app.current_user_id', true)::INT
        );
        RETURN OLD;
    END IF;
END;
$$;

-- Apply trigger to tables
CREATE TRIGGER users_audit_trigger
    AFTER INSERT OR UPDATE OR DELETE ON users
    FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();

-- Updated_at trigger
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

## 17.4 Full-Text Search

```sql
-- Create a full-text search index
ALTER TABLE products 
ADD COLUMN search_vector tsvector;

-- Populate the search vector
UPDATE products SET search_vector = 
    setweight(to_tsvector('english', COALESCE(name, '')), 'A') ||
    setweight(to_tsvector('english', COALESCE(description, '')), 'B') ||
    setweight(to_tsvector('english', COALESCE(category, '')), 'C');

-- Create GIN index for fast searching
CREATE INDEX products_search_idx ON products USING GIN(search_vector);

-- Keep the search vector updated automatically
CREATE OR REPLACE FUNCTION products_search_trigger()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector :=
        setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B') ||
        setweight(to_tsvector('english', COALESCE(NEW.category, '')), 'C');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER products_search_update
    BEFORE INSERT OR UPDATE ON products
    FOR EACH ROW EXECUTE FUNCTION products_search_trigger();

-- Search query with ranking
SELECT 
    id,
    name,
    description,
    ts_rank(search_vector, plainto_tsquery('english', 'wireless headphones')) AS rank
FROM products
WHERE search_vector @@ plainto_tsquery('english', 'wireless headphones')
ORDER BY rank DESC
LIMIT 20;

-- Advanced search with phrase matching
SELECT * FROM products
WHERE search_vector @@ to_tsquery('english', 'wireless & (headphones | earbuds)');
```

## 17.5 JSON/JSONB Operations

```sql
-- Create a table with JSONB column
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    event_type VARCHAR(50),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Insert JSON data
INSERT INTO events (event_type, metadata) VALUES
('page_view', '{"page": "/home", "user_agent": "Chrome", "referrer": "google.com"}'),
('purchase', '{"product_id": 123, "amount": 99.99, "currency": "USD", "items": [1, 2, 3]}'),
('signup', '{"source": "organic", "plan": "pro", "features": {"dark_mode": true}}');

-- Query JSON fields
SELECT * FROM events 
WHERE metadata->>'page' = '/home';

SELECT * FROM events 
WHERE (metadata->>'amount')::numeric > 50;

-- Query nested fields
SELECT * FROM events 
WHERE metadata->'features'->>'dark_mode' = 'true';

-- Check if key exists
SELECT * FROM events 
WHERE metadata ? 'product_id';

-- Check if any of multiple keys exist
SELECT * FROM events 
WHERE metadata ?| array['product_id', 'items'];

-- Query array inside JSONB
SELECT * FROM events 
WHERE metadata->'items' @> '[1, 2]'::jsonb;

-- Update JSON field
UPDATE events 
SET metadata = jsonb_set(metadata, '{viewed}', 'true')
WHERE id = 1;

-- Add new key to JSON
UPDATE events 
SET metadata = metadata || '{"processed": true}'::jsonb
WHERE event_type = 'purchase';

-- Remove key from JSON
UPDATE events 
SET metadata = metadata - 'referrer'
WHERE id = 1;

-- Aggregate JSON data
SELECT 
    event_type,
    COUNT(*),
    jsonb_agg(metadata->'page') AS pages
FROM events
GROUP BY event_type;
```

---

# 18. Database Security

## 18.1 Row-Level Security (RLS)

```sql
-- Enable RLS on the table
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own documents
CREATE POLICY user_documents_policy ON documents
    FOR ALL
    USING (user_id = current_setting('app.current_user_id')::INT);

-- Policy: Admins can see all documents
CREATE POLICY admin_documents_policy ON documents
    FOR ALL
    USING (
        EXISTS (
            SELECT 1 FROM users 
            WHERE id = current_setting('app.current_user_id')::INT 
            AND role = 'admin'
        )
    );

-- Policy: Users can only insert their own documents
CREATE POLICY user_insert_documents ON documents
    FOR INSERT
    WITH CHECK (user_id = current_setting('app.current_user_id')::INT);

-- Using RLS in your application
async function getDocuments(userId: number) {
    // Set the current user for RLS
    await db.query("SELECT set_config('app.current_user_id', $1, true)", [userId.toString()]);
    
    // Now this query automatically filters by user
    const result = await db.query('SELECT * FROM documents');
    return result.rows;
}
```

## 18.2 Database User Permissions

```sql
-- Create roles with specific permissions
CREATE ROLE app_readonly;
GRANT CONNECT ON DATABASE myapp TO app_readonly;
GRANT USAGE ON SCHEMA public TO app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;

CREATE ROLE app_readwrite;
GRANT CONNECT ON DATABASE myapp TO app_readwrite;
GRANT USAGE ON SCHEMA public TO app_readwrite;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_readwrite;

-- Create application users
CREATE USER api_server WITH PASSWORD 'secure_password';
GRANT app_readwrite TO api_server;

CREATE USER analytics_user WITH PASSWORD 'analytics_password';
GRANT app_readonly TO analytics_user;

-- Revoke dangerous permissions
REVOKE ALL ON SCHEMA public FROM PUBLIC;
REVOKE ALL ON ALL TABLES IN SCHEMA public FROM PUBLIC;
```

---

# 19. More Interview Questions (Extended)

## Q12: Explain the difference between TRUNCATE and DELETE

```sql
DELETE_VS_TRUNCATE = {
    DELETE: {
        operation: 'DML (Data Manipulation Language)',
        logging: 'Logs each row deletion (slow for large tables)',
        triggers: 'Fires DELETE triggers',
        WHERE_clause: 'Supported - can delete specific rows',
        transaction: 'Can be rolled back',
        identity_reset: 'Does NOT reset identity/serial',
        foreign_keys: 'Respects foreign key constraints',
        locks: 'Row-level locks',
        example: 'DELETE FROM users WHERE created_at < NOW() - INTERVAL \'1 year\''
    },
    
    TRUNCATE: {
        operation: 'DDL (Data Definition Language)',
        logging: 'Minimal logging (fast)',
        triggers: 'Fires TRUNCATE triggers (not DELETE triggers)',
        WHERE_clause: 'NOT supported - removes ALL rows',
        transaction: 'Can be rolled back in PostgreSQL',
        identity_reset: 'Resets identity/serial to start value',
        foreign_keys: 'Cannot truncate if referenced by FK (unless CASCADE)',
        locks: 'Table-level lock',
        example: 'TRUNCATE TABLE temp_data RESTART IDENTITY'
    },
    
    when_to_use: {
        DELETE: 'Removing specific rows, need triggers, audit trail needed',
        TRUNCATE: 'Removing ALL rows quickly, resetting test data'
    }
}
```

## Q13: What is database connection pooling and why is it important?

```javascript
const CONNECTION_POOLING = {
    problem: {
        description: 'Creating database connections is expensive',
        createTime: '50-100ms per connection',
        resources: 'Each connection uses memory on DB server',
        limits: 'Databases have max connection limits (e.g., 100)',
    },
    
    solution: {
        description: 'Maintain a pool of reusable connections',
        benefits: [
            'No connection creation overhead for each request',
            'Connection reuse = faster response times',
            'Controlled resource usage',
            'Handles connection failures gracefully',
        ],
    },
    
    configuration: `
        const pool = new Pool({
            host: 'localhost',
            database: 'myapp',
            user: 'app_user',
            password: 'password',
            
            // Pool configuration
            min: 5,              // Minimum connections to keep
            max: 20,             // Maximum connections allowed
            
            // Timeouts
            idleTimeoutMillis: 30000,      // Close idle connections after 30s
            connectionTimeoutMillis: 5000, // Fail if can't connect in 5s
            
            // Health checks
            keepAlive: true,
            keepAliveInitialDelayMillis: 10000,
        });
    `,
    
    bestPractices: [
        'Set pool size based on: (DB max connections) / (number of app instances)',
        'Always release connections back to pool (use try/finally)',
        'Use health checks to detect stale connections',
        'Monitor pool usage metrics',
    ],
};
```

## Q14: How do you handle database migrations in production?

```javascript
const MIGRATION_STRATEGIES = {
    principles: [
        'Migrations must be backwards compatible',
        'Never run destructive migrations during peak hours',
        'Always have a rollback plan',
        'Test migrations on staging first',
        'Take backups before major migrations',
    ],
    
    addingColumn: {
        safe: `
            -- Safe: Add nullable column with default
            ALTER TABLE users ADD COLUMN middle_name VARCHAR(50);
            
            -- Then backfill
            UPDATE users SET middle_name = '' WHERE middle_name IS NULL;
            
            -- Then add constraint if needed
            ALTER TABLE users ALTER COLUMN middle_name SET NOT NULL;
        `,
        unsafe: `
            -- UNSAFE: Adding NOT NULL without default locks table!
            ALTER TABLE users ADD COLUMN middle_name VARCHAR(50) NOT NULL;
        `,
    },
    
    removingColumn: {
        step1_code: 'Stop reading from the column in your code',
        step2_code: 'Stop writing to the column in your code',
        step3_deploy: 'Deploy code changes',
        step4_migrate: 'DROP COLUMN after code is deployed',
    },
    
    renamingColumn: {
        strategy: 'Create new, copy data, drop old',
        steps: `
            -- Step 1: Add new column
            ALTER TABLE users ADD COLUMN full_name VARCHAR(100);
            
            -- Step 2: Copy data
            UPDATE users SET full_name = name;
            
            -- Step 3: Update code to use both columns (dual write)
            -- Deploy code
            
            -- Step 4: Stop using old column
            -- Deploy code
            
            -- Step 5: Drop old column
            ALTER TABLE users DROP COLUMN name;
        `,
    },
};
```

---

# 20. More Coding Challenges (Extended)

## Challenge 8: Implement a Query Builder

```javascript
class QueryBuilder {
    private tableName: string = '';
    private selectColumns: string[] = ['*'];
    private whereClauses: string[] = [];
    private whereParams: any[] = [];
    private paramIndex: number = 1;
    private orderByClause: string = '';
    private limitValue?: number;
    private offsetValue?: number;
    private joinClauses: string[] = [];
    
    static from(table: string): QueryBuilder {
        const builder = new QueryBuilder();
        builder.tableName = table;
        return builder;
    }
    
    select(...columns: string[]): this {
        this.selectColumns = columns;
        return this;
    }
    
    where(column: string, operator: string, value: any): this {
        this.whereClauses.push(`${column} ${operator} $${this.paramIndex}`);
        this.whereParams.push(value);
        this.paramIndex++;
        return this;
    }
    
    whereIn(column: string, values: any[]): this {
        const placeholders = values.map((_, i) => `$${this.paramIndex + i}`).join(', ');
        this.whereClauses.push(`${column} IN (${placeholders})`);
        this.whereParams.push(...values);
        this.paramIndex += values.length;
        return this;
    }
    
    whereNull(column: string): this {
        this.whereClauses.push(`${column} IS NULL`);
        return this;
    }
    
    whereNotNull(column: string): this {
        this.whereClauses.push(`${column} IS NOT NULL`);
        return this;
    }
    
    whereBetween(column: string, min: any, max: any): this {
        this.whereClauses.push(`${column} BETWEEN $${this.paramIndex} AND $${this.paramIndex + 1}`);
        this.whereParams.push(min, max);
        this.paramIndex += 2;
        return this;
    }
    
    join(table: string, column1: string, operator: string, column2: string): this {
        this.joinClauses.push(`INNER JOIN ${table} ON ${column1} ${operator} ${column2}`);
        return this;
    }
    
    leftJoin(table: string, column1: string, operator: string, column2: string): this {
        this.joinClauses.push(`LEFT JOIN ${table} ON ${column1} ${operator} ${column2}`);
        return this;
    }
    
    orderBy(column: string, direction: 'ASC' | 'DESC' = 'ASC'): this {
        this.orderByClause = `ORDER BY ${column} ${direction}`;
        return this;
    }
    
    limit(count: number): this {
        this.limitValue = count;
        return this;
    }
    
    offset(count: number): this {
        this.offsetValue = count;
        return this;
    }
    
    build(): { query: string; params: any[] } {
        let query = `SELECT ${this.selectColumns.join(', ')} FROM ${this.tableName}`;
        
        if (this.joinClauses.length > 0) {
            query += ` ${this.joinClauses.join(' ')}`;
        }
        
        if (this.whereClauses.length > 0) {
            query += ` WHERE ${this.whereClauses.join(' AND ')}`;
        }
        
        if (this.orderByClause) {
            query += ` ${this.orderByClause}`;
        }
        
        if (this.limitValue !== undefined) {
            query += ` LIMIT ${this.limitValue}`;
        }
        
        if (this.offsetValue !== undefined) {
            query += ` OFFSET ${this.offsetValue}`;
        }
        
        return { query, params: this.whereParams };
    }
    
    async execute(db: any): Promise<any[]> {
        const { query, params } = this.build();
        const result = await db.query(query, params);
        return result.rows;
    }
}

// Usage
const { query, params } = QueryBuilder
    .from('users')
    .select('users.id', 'users.name', 'orders.total')
    .leftJoin('orders', 'users.id', '=', 'orders.user_id')
    .where('users.status', '=', 'active')
    .whereIn('users.role', ['admin', 'moderator'])
    .whereBetween('users.created_at', '2024-01-01', '2024-12-31')
    .orderBy('users.created_at', 'DESC')
    .limit(10)
    .offset(20)
    .build();

console.log(query);
// SELECT users.id, users.name, orders.total 
// FROM users 
// LEFT JOIN orders ON users.id = orders.user_id 
// WHERE users.status = $1 
// AND users.role IN ($2, $3) 
// AND users.created_at BETWEEN $4 AND $5 
// ORDER BY users.created_at DESC 
// LIMIT 10 OFFSET 20
```

## Challenge 9: Implement Optimistic Locking

```javascript
/**
 * Optimistic Locking prevents concurrent update conflicts
 * 
 * Problem: Two users edit the same record simultaneously
 * User A reads version 1, User B reads version 1
 * User A saves (now version 2)
 * User B saves - should this overwrite User A's changes?
 * 
 * Solution: Version column - only update if version matches
 */

class OptimisticLockError extends Error {
    constructor(message: string) {
        super(message);
        this.name = 'OptimisticLockError';
    }
}

interface VersionedEntity {
    id: number;
    version: number;
    [key: string]: any;
}

class Repository<T extends VersionedEntity> {
    constructor(
        private db: any,
        private tableName: string
    ) {}
    
    async findById(id: number): Promise<T | null> {
        const result = await this.db.query(
            `SELECT * FROM ${this.tableName} WHERE id = $1`,
            [id]
        );
        return result.rows[0] || null;
    }
    
    async update(entity: T): Promise<T> {
        const currentVersion = entity.version;
        const newVersion = currentVersion + 1;
        
        // Only update if version matches (optimistic lock)
        const result = await this.db.query(
            `UPDATE ${this.tableName} 
             SET data = $1, version = $2, updated_at = NOW()
             WHERE id = $3 AND version = $4
             RETURNING *`,
            [JSON.stringify(entity), newVersion, entity.id, currentVersion]
        );
        
        if (result.rowCount === 0) {
            throw new OptimisticLockError(
                `Concurrent modification detected for ${this.tableName} id=${entity.id}. ` +
                `Expected version ${currentVersion}, but record was modified.`
            );
        }
        
        return result.rows[0];
    }
    
    async updateWithRetry(
        id: number, 
        updateFn: (entity: T) => T, 
        maxRetries = 3
    ): Promise<T> {
        for (let attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                const entity = await this.findById(id);
                if (!entity) throw new Error(`Entity not found: ${id}`);
                
                const updated = updateFn(entity);
                return await this.update(updated);
                
            } catch (error) {
                if (error instanceof OptimisticLockError && attempt < maxRetries) {
                    console.log(`Retry ${attempt}/${maxRetries} due to concurrent modification`);
                    await new Promise(r => setTimeout(r, 100 * attempt)); // Backoff
                    continue;
                }
                throw error;
            }
        }
        
        throw new Error('Should not reach here');
    }
}

// Usage
const userRepo = new Repository<User>(db, 'users');

// Simple update (may fail on concurrent access)
try {
    const user = await userRepo.findById(123);
    user.name = 'New Name';
    await userRepo.update(user);
} catch (error) {
    if (error instanceof OptimisticLockError) {
        // Handle conflict: refresh and retry, or show error to user
        console.log('Someone else modified this record. Please refresh.');
    }
}

// Update with automatic retry
const updatedUser = await userRepo.updateWithRetry(123, (user) => {
    user.loginCount += 1;
    user.lastLoginAt = new Date();
    return user;
});
```

---

**🎉 Part 2 Complete: Database & ORM (Fully Extended)**

**Topics Covered:**
- SQL Fundamentals & CRUD
- PostgreSQL Deep Dive
- Sequelize ORM (Models, Associations, Queries)
- Model Definitions with Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Database Normalization & Denormalization
- Indexing Strategies (B-tree, GIN, Partial)
- Query Execution Plans
- Connection Pooling
- Advanced Hooks & Scopes
- Virtual Fields & Getters/Setters
- Database Replication
- MongoDB Fundamentals with Mongoose
- MongoDB Aggregation Pipeline
- Prisma ORM
- Sequelize vs Prisma Comparison
- Data Modeling Patterns (Soft Deletes, Audit Logs, Multi-Tenancy)
- PostgreSQL Stored Procedures & Functions
- Database Triggers
- Full-Text Search
- JSONB Operations
- Row-Level Security
- Database Permissions
- 14+ Interview Questions
- 9+ Coding Challenges

**Next: Part 3 - Redis, Caching & Background Jobs (BullMQ)**

---

# 19. Data Migration Strategies

## 19.1 Zero-Downtime Schema Migrations

```javascript
// Strategy: Expand-Contract Pattern
// Step 1: Expand (add new column, keep old column)
// Step 2: Migrate (copy data, update application to use both)
// Step 3: Contract (remove old column)

// Migration: Add new column without dropping old
module.exports = {
  async up(queryInterface, Sequelize) {
    // EXPAND: Add new column (nullable at first)
    await queryInterface.addColumn('users', 'full_name', {
      type: Sequelize.STRING,
      allowNull: true,
    });
    
    // Backfill data in batches to avoid locking
    const batchSize = 1000;
    let offset = 0;
    let hasMore = true;
    
    while (hasMore) {
      const [updated] = await queryInterface.sequelize.query(`
        UPDATE users
        SET full_name = first_name || ' ' || last_name
        WHERE id IN (
          SELECT id FROM users
          WHERE full_name IS NULL
          LIMIT ${batchSize}
        )
      `);
      
      hasMore = updated > 0;
      offset += batchSize;
      
      // Small delay to reduce database load
      await new Promise(r => setTimeout(r, 100));
    }
    
    console.log('Migration: Data backfill complete');
  },
  
  async down(queryInterface) {
    await queryInterface.removeColumn('users', 'full_name');
  },
};

// Application code during migration (supports both)
class UserModel {
  getName() {
    // Use new field if available, fall back to old fields
    return this.full_name || `${this.first_name} ${this.last_name}`;
  }
  
  setName(fullName) {
    this.full_name = fullName;
    // Also update old fields for backward compatibility
    const [first, ...rest] = fullName.split(' ');
    this.first_name = first;
    this.last_name = rest.join(' ');
  }
}

// Migration: Contract phase (after all apps updated)
module.exports = {
  async up(queryInterface) {
    // Make new column required
    await queryInterface.changeColumn('users', 'full_name', {
      type: Sequelize.STRING,
      allowNull: false,
    });
    
    // Drop old columns
    await queryInterface.removeColumn('users', 'first_name');
    await queryInterface.removeColumn('users', 'last_name');
  },
  
  async down(queryInterface, Sequelize) {
    // Recreate old columns for rollback
    await queryInterface.addColumn('users', 'first_name', {
      type: Sequelize.STRING,
    });
    await queryInterface.addColumn('users', 'last_name', {
      type: Sequelize.STRING,
    });
  },
};
```

## 19.2 Large Data Migration with Batching

```javascript
// Migrate millions of rows without downtime
async function migrateDataInBatches({
  sourceTable,
  targetTable,
  transformFn,
  batchSize = 1000,
  parallelBatches = 5,
}) {
  const startTime = Date.now();
  let totalProcessed = 0;
  let lastId = 0;
  
  // Get total count for progress tracking
  const [[{ total }]] = await sequelize.query(
    `SELECT COUNT(*) as total FROM ${sourceTable}`
  );
  
  console.log(`Starting migration of ${total} rows`);
  
  while (true) {
    // Fetch batch using keyset pagination (more efficient than OFFSET)
    const [rows] = await sequelize.query(`
      SELECT * FROM ${sourceTable}
      WHERE id > :lastId
      ORDER BY id
      LIMIT :batchSize
    `, {
      replacements: { lastId, batchSize: batchSize * parallelBatches },
    });
    
    if (rows.length === 0) break;
    
    // Process in parallel batches
    const chunks = [];
    for (let i = 0; i < rows.length; i += batchSize) {
      chunks.push(rows.slice(i, i + batchSize));
    }
    
    await Promise.all(chunks.map(async (chunk) => {
      const transformedData = await Promise.all(
        chunk.map(row => transformFn(row))
      );
      
      // Bulk insert transformed data
      await sequelize.query(`
        INSERT INTO ${targetTable} (${Object.keys(transformedData[0]).join(', ')})
        VALUES ${transformedData.map(d => 
          `(${Object.values(d).map(v => escapeSql(v)).join(', ')})`
        ).join(', ')}
        ON CONFLICT (id) DO UPDATE SET
        ${Object.keys(transformedData[0]).filter(k => k !== 'id')
          .map(k => `${k} = EXCLUDED.${k}`).join(', ')}
      `);
    }));
    
    lastId = rows[rows.length - 1].id;
    totalProcessed += rows.length;
    
    const progress = ((totalProcessed / total) * 100).toFixed(2);
    const elapsed = (Date.now() - startTime) / 1000;
    const rate = totalProcessed / elapsed;
    const eta = (total - totalProcessed) / rate;
    
    console.log(
      `Progress: ${progress}% | ` +
      `Processed: ${totalProcessed}/${total} | ` +
      `Rate: ${rate.toFixed(0)}/sec | ` +
      `ETA: ${eta.toFixed(0)}s`
    );
  }
  
  console.log(`Migration complete! Processed ${totalProcessed} rows in ${(Date.now() - startTime) / 1000}s`);
}
```

---

# 20. Database Backup & Recovery

## 20.1 Backup Strategies

```javascript
const { exec } = require('child_process');
const { promisify } = require('util');
const AWS = require('aws-sdk');
const fs = require('fs').promises;
const path = require('path');

const execAsync = promisify(exec);
const s3 = new AWS.S3();

class DatabaseBackup {
  constructor(config) {
    this.host = config.host;
    this.database = config.database;
    this.user = config.user;
    this.password = config.password;
    this.s3Bucket = config.s3Bucket;
    this.retentionDays = config.retentionDays || 30;
  }

  async createBackup() {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const filename = `backup-${this.database}-${timestamp}.sql.gz`;
    const localPath = path.join('/tmp', filename);

    // Create compressed backup
    const dumpCommand = `PGPASSWORD="${this.password}" pg_dump \
      -h ${this.host} \
      -U ${this.user} \
      -d ${this.database} \
      --format=custom \
      --compress=9 \
      --file="${localPath}"`;

    console.log(`Creating backup: ${filename}`);
    await execAsync(dumpCommand);

    // Upload to S3
    const fileContent = await fs.readFile(localPath);
    const s3Key = `database-backups/${filename}`;

    await s3.upload({
      Bucket: this.s3Bucket,
      Key: s3Key,
      Body: fileContent,
      StorageClass: 'STANDARD_IA', // Cheaper for infrequent access
      ServerSideEncryption: 'AES256',
    }).promise();

    console.log(`Uploaded to S3: s3://${this.s3Bucket}/${s3Key}`);

    // Cleanup local file
    await fs.unlink(localPath);

    // Cleanup old backups
    await this.cleanupOldBackups();

    return s3Key;
  }

  async cleanupOldBackups() {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - this.retentionDays);

    const { Contents } = await s3.listObjectsV2({
      Bucket: this.s3Bucket,
      Prefix: 'database-backups/',
    }).promise();

    const oldBackups = Contents.filter(
      obj => obj.LastModified < cutoffDate
    );

    if (oldBackups.length > 0) {
      await s3.deleteObjects({
        Bucket: this.s3Bucket,
        Delete: {
          Objects: oldBackups.map(obj => ({ Key: obj.Key })),
        },
      }).promise();

      console.log(`Deleted ${oldBackups.length} old backups`);
    }
  }

  async restore(s3Key) {
    const localPath = `/tmp/${path.basename(s3Key)}`;

    // Download from S3
    const { Body } = await s3.getObject({
      Bucket: this.s3Bucket,
      Key: s3Key,
    }).promise();

    await fs.writeFile(localPath, Body);

    // Restore database
    const restoreCommand = `PGPASSWORD="${this.password}" pg_restore \
      -h ${this.host} \
      -U ${this.user} \
      -d ${this.database} \
      --clean \
      --if-exists \
      "${localPath}"`;

    console.log(`Restoring from: ${s3Key}`);
    await execAsync(restoreCommand);

    await fs.unlink(localPath);
    console.log('Restore complete');
  }

  async pointInTimeRecovery(targetTime) {
    // For PostgreSQL with WAL archiving
    const recoveryConf = `
      restore_command = 'aws s3 cp s3://${this.s3Bucket}/wal/%f %p'
      recovery_target_time = '${targetTime.toISOString()}'
      recovery_target_action = 'promote'
    `;

    console.log('Point-in-time recovery configuration:', recoveryConf);
    // Apply this to postgresql.conf and restart
  }
}

// Scheduled backup (run via cron)
const backup = new DatabaseBackup({
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  s3Bucket: process.env.BACKUP_BUCKET,
  retentionDays: 30,
});

// Run backup
backup.createBackup().catch(console.error);
```

---

# 21. Query Optimization Deep Dive

## 21.1 Common Query Anti-Patterns and Fixes

```sql
-- Anti-pattern 1: SELECT *
-- BAD:
SELECT * FROM orders WHERE user_id = 123;

-- GOOD: Only select needed columns
SELECT id, status, total_amount, created_at 
FROM orders WHERE user_id = 123;


-- Anti-pattern 2: N+1 queries
-- BAD: (in application code)
-- const orders = await Order.findAll();
-- for (const order of orders) {
--   order.user = await User.findByPk(order.userId);
-- }

-- GOOD: Use JOIN or include
SELECT o.*, u.name, u.email
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.created_at > NOW() - INTERVAL '30 days';


-- Anti-pattern 3: Functions on indexed columns
-- BAD: Index on created_at won't be used
SELECT * FROM orders 
WHERE DATE(created_at) = '2024-01-15';

-- GOOD: Use range query
SELECT * FROM orders 
WHERE created_at >= '2024-01-15' 
  AND created_at < '2024-01-16';


-- Anti-pattern 4: OR conditions preventing index use
-- BAD:
SELECT * FROM products 
WHERE category_id = 1 OR brand_id = 2;

-- GOOD: Use UNION
SELECT * FROM products WHERE category_id = 1
UNION
SELECT * FROM products WHERE brand_id = 2;


-- Anti-pattern 5: Using NOT IN with subquery
-- BAD: Slow with large datasets
SELECT * FROM users 
WHERE id NOT IN (SELECT user_id FROM banned_users);

-- GOOD: Use LEFT JOIN
SELECT u.* FROM users u
LEFT JOIN banned_users b ON u.id = b.user_id
WHERE b.user_id IS NULL;

-- BETTER: Use NOT EXISTS (often faster)
SELECT * FROM users u
WHERE NOT EXISTS (
  SELECT 1 FROM banned_users b WHERE b.user_id = u.id
);


-- Anti-pattern 6: OFFSET for pagination
-- BAD: Gets slower as offset increases
SELECT * FROM products ORDER BY id LIMIT 20 OFFSET 10000;

-- GOOD: Keyset pagination
SELECT * FROM products 
WHERE id > 10000 
ORDER BY id 
LIMIT 20;
```

## 21.2 Index Optimization

```sql
-- Check index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Find unused indexes (candidates for removal)
SELECT 
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) as size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;

-- Find missing indexes (tables with sequential scans)
SELECT 
    relname,
    seq_scan,
    idx_scan,
    seq_tup_read,
    CASE 
        WHEN seq_scan > 0 
        THEN seq_tup_read::float / seq_scan 
        ELSE 0 
    END as avg_rows_per_seq_scan
FROM pg_stat_user_tables
WHERE seq_scan > idx_scan
ORDER BY seq_tup_read DESC;

-- Create covering index for common query
-- Query: SELECT id, name, email FROM users WHERE status = 'active'
CREATE INDEX CONCURRENTLY idx_users_status_covering 
ON users (status) 
INCLUDE (name, email);

-- Create partial index for common filter
CREATE INDEX CONCURRENTLY idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';

-- Create expression index
CREATE INDEX CONCURRENTLY idx_users_email_lower
ON users (lower(email));
```

---

# 22. More Interview Questions (Extended)

## Q15: How do you handle database schema changes in production?

```javascript
const SCHEMA_CHANGES = {
  principles: [
    "Always backwards compatible",
    "Deploy in multiple phases",
    "Test on staging with production data snapshot",
    "Have rollback plan",
    "Monitor after deployment",
  ],
  
  addingColumn: {
    phase1: "Add nullable column (or with default)",
    phase2: "Deploy app code that writes to new column",
    phase3: "Backfill existing data",
    phase4: "Deploy app code that reads from new column",
    phase5: "Make column non-nullable (if needed)",
  },
  
  removingColumn: {
    phase1: "Deploy app code that doesn't read from column",
    phase2: "Deploy app code that doesn't write to column",
    phase3: "Keep column but stop using it (verify in monitoring)",
    phase4: "Drop column in migration",
  },
  
  renamingColumn: {
    approach: "Don't rename - add new, migrate, remove old",
    phase1: "Add new column",
    phase2: "App writes to both columns",
    phase3: "Backfill old data to new column",
    phase4: "App reads from new column",
    phase5: "App stops writing to old column",
    phase6: "Drop old column",
  },
  
  changingType: {
    approach: "Create new column with new type",
    example: `
      -- Changing INTEGER to BIGINT
      ALTER TABLE orders ADD COLUMN new_id BIGINT;
      UPDATE orders SET new_id = id; -- Batched
      -- Swap columns (rename)
      ALTER TABLE orders RENAME COLUMN id TO old_id;
      ALTER TABLE orders RENAME COLUMN new_id TO id;
      -- Later: ALTER TABLE orders DROP COLUMN old_id;
    `,
  },
};
```

## Q16: Explain ACID properties with practical examples

```javascript
const ACID_PROPERTIES = {
  atomicity: {
    meaning: "All or nothing - transaction completes fully or not at all",
    example: `
      // Money transfer must be atomic
      await sequelize.transaction(async (t) => {
        // Both must succeed or both fail
        await Account.decrement('balance', { 
          by: 100, 
          where: { id: fromAccountId },
          transaction: t 
        });
        
        await Account.increment('balance', { 
          by: 100, 
          where: { id: toAccountId },
          transaction: t 
        });
        
        // If either fails, both are rolled back
      });
    `,
  },
  
  consistency: {
    meaning: "Transaction brings database from one valid state to another",
    example: `
      // Database constraints ensure consistency
      CREATE TABLE orders (
        id SERIAL PRIMARY KEY,
        user_id INTEGER REFERENCES users(id),  -- FK constraint
        total_amount DECIMAL CHECK (total_amount >= 0),  -- Check constraint
        status VARCHAR NOT NULL  -- NOT NULL constraint
      );
      
      // Application-level consistency
      if (account.balance < withdrawalAmount) {
        throw new Error('Insufficient funds');
      }
    `,
  },
  
  isolation: {
    meaning: "Concurrent transactions don't interfere with each other",
    levels: {
      readUncommitted: "Can see uncommitted changes (dirty reads)",
      readCommitted: "Only see committed changes (default in PostgreSQL)",
      repeatableRead: "Same query returns same results within transaction",
      serializable: "Transactions appear to run one after another",
    },
    example: `
      // Prevent lost updates with proper isolation
      await sequelize.transaction({ 
        isolationLevel: Transaction.ISOLATION_LEVELS.SERIALIZABLE 
      }, async (t) => {
        const product = await Product.findByPk(id, { transaction: t });
        if (product.stock >= quantity) {
          product.stock -= quantity;
          await product.save({ transaction: t });
        }
      });
    `,
  },
  
  durability: {
    meaning: "Once committed, data survives system failure",
    implementation: [
      "Write-ahead logging (WAL)",
      "Synchronous commits",
      "Database replication",
      "Regular backups",
    ],
  },
};
```

---

# 23. More Coding Challenges (Extended)

## Challenge 10: Implement a Database Query Cache

```javascript
const crypto = require('crypto');

class QueryCache {
  constructor(redis, options = {}) {
    this.redis = redis;
    this.defaultTTL = options.defaultTTL || 300; // 5 minutes
    this.keyPrefix = options.keyPrefix || 'query_cache:';
  }

  generateKey(query, params) {
    const hash = crypto
      .createHash('sha256')
      .update(JSON.stringify({ query, params }))
      .digest('hex')
      .slice(0, 16);
    return `${this.keyPrefix}${hash}`;
  }

  async get(query, params) {
    const key = this.generateKey(query, params);
    const cached = await this.redis.get(key);
    return cached ? JSON.parse(cached) : null;
  }

  async set(query, params, result, ttl = this.defaultTTL) {
    const key = this.generateKey(query, params);
    await this.redis.setex(key, ttl, JSON.stringify(result));
  }

  async invalidate(patterns) {
    // Invalidate by pattern
    for (const pattern of patterns) {
      const keys = await this.redis.keys(`${this.keyPrefix}${pattern}*`);
      if (keys.length > 0) {
        await this.redis.del(...keys);
      }
    }
  }

  // Decorator for cached queries
  cached(ttl = this.defaultTTL) {
    return (target, propertyKey, descriptor) => {
      const originalMethod = descriptor.value;

      descriptor.value = async function (...args) {
        const cacheKey = this.queryCache.generateKey(
          `${target.constructor.name}.${propertyKey}`,
          args
        );

        const cached = await this.queryCache.redis.get(cacheKey);
        if (cached) {
          return JSON.parse(cached);
        }

        const result = await originalMethod.apply(this, args);
        await this.queryCache.redis.setex(cacheKey, ttl, JSON.stringify(result));

        return result;
      };

      return descriptor;
    };
  }
}

// Usage with decorator
class UserRepository {
  constructor(db, queryCache) {
    this.db = db;
    this.queryCache = queryCache;
  }

  @queryCache.cached(600) // Cache for 10 minutes
  async findById(id) {
    return this.db.users.findOne({ where: { id } });
  }

  @queryCache.cached(300)
  async findActiveUsers() {
    return this.db.users.findAll({ where: { status: 'active' } });
  }

  async update(id, data) {
    const result = await this.db.users.update(data, { where: { id } });
    // Invalidate cache
    await this.queryCache.invalidate([`findById:${id}`, 'findActiveUsers']);
    return result;
  }
}
```

## Challenge 11: Implement Database Connection Health Monitor

```javascript
class DatabaseHealthMonitor {
  constructor(pool, options = {}) {
    this.pool = pool;
    this.checkInterval = options.checkInterval || 30000; // 30 seconds
    this.unhealthyThreshold = options.unhealthyThreshold || 3;
    this.healthyThreshold = options.healthyThreshold || 2;
    
    this.consecutiveFailures = 0;
    this.consecutiveSuccesses = 0;
    this.status = 'unknown';
    this.lastCheck = null;
    this.metrics = {
      totalChecks: 0,
      successfulChecks: 0,
      failedChecks: 0,
      averageResponseTime: 0,
    };
    
    this.listeners = new Set();
  }

  async check() {
    const startTime = Date.now();
    
    try {
      // Perform health check
      await this.pool.query('SELECT 1');
      
      const responseTime = Date.now() - startTime;
      this.recordSuccess(responseTime);
      
      return {
        healthy: true,
        responseTime,
        status: this.status,
        metrics: this.metrics,
      };
    } catch (error) {
      this.recordFailure(error);
      
      return {
        healthy: false,
        error: error.message,
        status: this.status,
        metrics: this.metrics,
      };
    }
  }

  recordSuccess(responseTime) {
    this.consecutiveFailures = 0;
    this.consecutiveSuccesses++;
    
    this.metrics.totalChecks++;
    this.metrics.successfulChecks++;
    this.metrics.averageResponseTime = 
      (this.metrics.averageResponseTime * (this.metrics.successfulChecks - 1) + responseTime) /
      this.metrics.successfulChecks;
    
    this.lastCheck = {
      time: new Date(),
      result: 'success',
      responseTime,
    };
    
    if (this.status !== 'healthy' && this.consecutiveSuccesses >= this.healthyThreshold) {
      this.changeStatus('healthy');
    }
  }

  recordFailure(error) {
    this.consecutiveSuccesses = 0;
    this.consecutiveFailures++;
    
    this.metrics.totalChecks++;
    this.metrics.failedChecks++;
    
    this.lastCheck = {
      time: new Date(),
      result: 'failure',
      error: error.message,
    };
    
    if (this.status !== 'unhealthy' && this.consecutiveFailures >= this.unhealthyThreshold) {
      this.changeStatus('unhealthy');
    }
  }

  changeStatus(newStatus) {
    const previousStatus = this.status;
    this.status = newStatus;
    
    // Notify listeners
    for (const listener of this.listeners) {
      listener({
        previousStatus,
        newStatus,
        timestamp: new Date(),
        metrics: this.metrics,
      });
    }
  }

  onStatusChange(callback) {
    this.listeners.add(callback);
    return () => this.listeners.delete(callback);
  }

  start() {
    this.intervalId = setInterval(() => this.check(), this.checkInterval);
    return this.check(); // Initial check
  }

  stop() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
  }
}

// Usage
const monitor = new DatabaseHealthMonitor(pool);

monitor.onStatusChange(({ previousStatus, newStatus }) => {
  console.log(`Database status changed: ${previousStatus} -> ${newStatus}`);
  
  if (newStatus === 'unhealthy') {
    // Alert on-call
    alertService.send({
      severity: 'critical',
      message: 'Database connection unhealthy',
    });
  }
});

monitor.start();
```

---

**🎉 Part 2 Complete: Database & ORM (Fully Extended)**

**Topics Covered:**
- SQL Fundamentals & CRUD
- PostgreSQL Deep Dive
- Sequelize ORM (Models, Associations, Queries)
- Model Definitions with Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Database Normalization & Denormalization
- Indexing Strategies (B-tree, GIN, Partial)
- Query Execution Plans
- Connection Pooling
- Advanced Hooks & Scopes
- Virtual Fields & Getters/Setters
- Database Replication
- MongoDB Fundamentals with Mongoose
- MongoDB Aggregation Pipeline
- Prisma ORM
- Sequelize vs Prisma Comparison
- Data Modeling Patterns (Soft Deletes, Audit Logs, Multi-Tenancy)
- PostgreSQL Stored Procedures & Functions
- Database Triggers
- Full-Text Search
- JSONB Operations
- Row-Level Security
- Database Permissions
- Data Migration Strategies
- Database Backup & Recovery
- Query Optimization Deep Dive
- 16+ Interview Questions
- 11+ Coding Challenges

**Next: Part 3 - Redis, Caching & Background Jobs (BullMQ)**

---

# Appendix A: Database Fundamentals - Beginner's Guide

## A.1 What is a Database?

```
A DATABASE is like a super-organized filing cabinet for your data.

Imagine your app without a database:
- Like running a library with sticky notes
- Customer signs up... where do you store their info?
- They close the browser... all data is gone!

A database solves this by:
- Storing data permanently (persists after restart)
- Organizing data efficiently (easy to find things)
- Allowing multiple users to access data safely
- Keeping data secure and backed up

TWO MAIN TYPES:

1. RELATIONAL DATABASES (SQL)
   - Data organized in TABLES (like spreadsheets)
   - Tables are connected through RELATIONSHIPS
   - Examples: PostgreSQL, MySQL, SQLite
   - Best for: Structured data, complex queries, transactions
   
2. NON-RELATIONAL DATABASES (NoSQL)
   - Data stored in flexible formats
   - Types: Documents, Key-Value, Graph, Time-Series
   - Examples: MongoDB, Redis, Neo4j
   - Best for: Flexible schemas, high scalability, simple queries
```

## A.2 Relational Database Concepts Made Simple

```
TABLE (also called RELATION)
==============================================
Think of it like an Excel spreadsheet.
Each table stores ONE type of thing (users, orders, products).

EXAMPLE - Users Table:
┌────┬──────────┬─────────────────────┬─────────┐
│ id │ name     │ email               │ age     │
├────┼──────────┼─────────────────────┼─────────┤
│ 1  │ John     │ john@email.com      │ 25      │
│ 2  │ Sarah    │ sarah@email.com     │ 30      │
│ 3  │ Mike     │ mike@email.com      │ 28      │
└────┴──────────┴─────────────────────┴─────────┘

VOCABULARY:
- ROW = One record (one user, one order)
- COLUMN = One attribute (name, email, age)
- PRIMARY KEY = Unique identifier for each row (usually 'id')
- FOREIGN KEY = Reference to another table's primary key


RELATIONSHIPS
==============================================
Tables can be connected! This is the POWER of relational databases.

ONE-TO-ONE (1:1)
Example: User → Profile (each user has exactly one profile)
┌────────────┐     ┌────────────┐
│   users    │     │  profiles  │
├────────────┤     ├────────────┤
│ id ────────────○─│ user_id    │
│ name       │     │ avatar     │
│ email      │     │ bio        │
└────────────┘     └────────────┘

ONE-TO-MANY (1:N)
Example: User → Orders (one user can have many orders)
┌────────────┐     ┌────────────┐
│   users    │     │   orders   │
├────────────┤     ├────────────┤
│ id ────────────<─│ user_id    │
│ name       │     │ total      │
│ email      │     │ status     │
└────────────┘     └────────────┘
(The < means "many" - many orders point to one user)

MANY-TO-MANY (N:M)
Example: Students ↔ Courses (students take many courses, courses have many students)
┌────────────┐     ┌────────────────┐     ┌────────────┐
│  students  │     │ student_courses│     │  courses   │
├────────────┤     ├────────────────┤     ├────────────┤
│ id ────────────<─│ student_id     │─>───│ id         │
│ name       │     │ course_id      │     │ name       │
└────────────┘     │ grade          │     └────────────┘
                   └────────────────┘
(Needs a "junction table" in the middle)
```

## A.3 SQL Basics - The Language of Databases

```sql
/*
 * SQL = Structured Query Language
 * 
 * It's how you "talk" to the database.
 * Think of it like asking questions in a specific format.
 */

-- CREATE: Make a new table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,        -- Auto-incrementing ID
    name VARCHAR(100) NOT NULL,   -- Text up to 100 chars, required
    email VARCHAR(255) UNIQUE,    -- Unique email addresses
    age INTEGER,                  -- Whole number
    created_at TIMESTAMP DEFAULT NOW()  -- Auto-set to current time
);

-- INSERT: Add new data (like filling out a form)
INSERT INTO users (name, email, age)
VALUES ('John Doe', 'john@email.com', 25);

-- Can insert multiple rows at once
INSERT INTO users (name, email, age) VALUES
('Sarah', 'sarah@email.com', 30),
('Mike', 'mike@email.com', 28);

-- SELECT: Read data (like asking a question)
SELECT * FROM users;                    -- Get ALL columns, ALL rows
SELECT name, email FROM users;          -- Only get name and email
SELECT * FROM users WHERE age > 25;     -- Only users older than 25
SELECT * FROM users ORDER BY name ASC;  -- Sorted alphabetically

-- UPDATE: Change existing data
UPDATE users 
SET age = 26 
WHERE id = 1;                -- ALWAYS use WHERE or you update EVERYONE!

-- DELETE: Remove data
DELETE FROM users 
WHERE id = 1;                -- ALWAYS use WHERE or you delete EVERYONE!

/*
 * COMMON WHERE CONDITIONS
 */
WHERE name = 'John'              -- Equals
WHERE age > 25                   -- Greater than
WHERE age >= 25                  -- Greater than or equal
WHERE age < 30                   -- Less than
WHERE age BETWEEN 20 AND 30      -- Range (inclusive)
WHERE name LIKE 'J%'             -- Starts with J
WHERE name LIKE '%son'           -- Ends with 'son'
WHERE email IS NULL              -- Is empty
WHERE email IS NOT NULL          -- Has a value
WHERE age IN (25, 30, 35)        -- Is one of these values
WHERE age > 25 AND name = 'John' -- Multiple conditions
WHERE age > 25 OR name = 'John'  -- Either condition

/*
 * AGGREGATIONS - Calculations across rows
 */
SELECT COUNT(*) FROM users;              -- How many users?
SELECT AVG(age) FROM users;              -- Average age
SELECT SUM(age) FROM users;              -- Total of all ages
SELECT MIN(age), MAX(age) FROM users;    -- Youngest and oldest
SELECT age, COUNT(*) FROM users GROUP BY age;  -- Count per age group
```

---

# Appendix B: ACID Properties - The Foundation of Reliable Databases

## B.1 What is ACID?

```
ACID is a set of properties that guarantee reliable database transactions.

Imagine you're transferring $100 from Account A to Account B:
1. Subtract $100 from Account A
2. Add $100 to Account B

What if the power goes out after step 1 but before step 2?
- Account A lost $100
- Account B never received it
- $100 just disappeared!

ACID prevents disasters like this.
```

## B.2 The Four Properties Explained

```javascript
const ACID_PROPERTIES = {
  
  Atomicity: {
    meaning: "All or Nothing",
    analogy: `
      Like a light switch - it's either ON or OFF.
      A transaction either FULLY completes or FULLY rolls back.
      No "halfway done" state.
    `,
    example: `
      // Money transfer
      BEGIN TRANSACTION;
        UPDATE accounts SET balance = balance - 100 WHERE id = 1;
        UPDATE accounts SET balance = balance + 100 WHERE id = 2;
      COMMIT;  -- Both changes happen...
      
      -- or --
      
      ROLLBACK;  -- Neither change happens (if error occurred)
    `,
    withoutIt: "Money disappears into thin air during transfers",
  },
  
  Consistency: {
    meaning: "Rules are Always Followed",
    analogy: `
      Like a referee in a game.
      The database enforces all the rules you set up.
      Data always moves from one valid state to another valid state.
    `,
    example: `
      -- Rule: Balance cannot be negative
      ALTER TABLE accounts 
      ADD CONSTRAINT positive_balance CHECK (balance >= 0);
      
      -- This will FAIL because it would break the rule
      UPDATE accounts SET balance = -50 WHERE id = 1;
      -- Error: violates check constraint "positive_balance"
    `,
    withoutIt: "Invalid data sneaks in (negative balances, orphaned records)",
  },
  
  Isolation: {
    meaning: "Transactions Don't Interfere",
    analogy: `
      Like private dressing rooms.
      Each person (transaction) has their own space.
      What you're doing doesn't affect others until you're done.
    `,
    problem: `
      Without isolation:
      User A reads: balance = $100
      User B reads: balance = $100
      User A subtracts $50, commits → balance = $50
      User B subtracts $50, commits → balance = $50
      Both subtracted $50, but balance should be $0!
    `,
    solution: `
      With isolation (serializable):
      User A reads and locks: balance = $100
      User B waits...
      User A commits → balance = $50
      User B reads: balance = $50
      User B commits → balance = $0 ✓
    `,
  },
  
  Durability: {
    meaning: "Committed Data is Safe Forever",
    analogy: `
      Like carving your name in stone.
      Once the database says "committed", that data survives:
      - Power outages
      - Crashes
      - Hardware failures (with backups)
    `,
    implementation: [
      "Write-ahead logging (WAL)",
      "Journaling",
      "Synchronous disk writes",
      "Replication to other servers",
    ],
    withoutIt: "Data disappears after crashes",
  },
};
```

---

# Appendix C: Database Normalization - Organizing Data Properly

## C.1 What is Normalization?

```
NORMALIZATION = Organizing data to reduce redundancy and improve integrity.

WHY?
- Less storage space
- Easier to update (change in one place)
- Fewer errors
- More flexible

ANALOGY:
Bad organization (NOT normalized):
- Every doc in your company has the CEO's full contact info
- CEO changes phone number → update 1000 documents!

Good organization (Normalized):
- "CEO Contact Info" is in ONE place
- Documents just say "See CEO Contact"
- CEO changes phone number → update 1 place!
```

## C.2 The Normal Forms Explained

```sql
/* 
 * FIRST NORMAL FORM (1NF)
 * Rule: No repeating groups, each cell has ONE value
 */

-- BAD: Multiple values in one cell ❌
CREATE TABLE orders_bad (
    order_id INT,
    products VARCHAR(255)  -- "iPhone, Case, Charger" - WRONG!
);

-- GOOD: One value per cell ✓
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT
);
-- One row per product in the order


/*
 * SECOND NORMAL FORM (2NF)
 * Rule: 1NF + all columns depend on the ENTIRE primary key
 * (Applies when you have composite keys)
 */

-- BAD: product_name depends only on product_id, not order_id ❌
CREATE TABLE order_items_bad (
    order_id INT,
    product_id INT,
    quantity INT,
    product_name VARCHAR(100),  -- WRONG! Doesn't need order_id
    PRIMARY KEY (order_id, product_id)
);

-- GOOD: product_name is in its own table ✓
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,  -- References products table
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);


/*
 * THIRD NORMAL FORM (3NF)
 * Rule: 2NF + no transitive dependencies
 * (Column A → Column B → Column C is bad)
 */

-- BAD: city → state → country is transitive ❌
CREATE TABLE customers_bad (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    city VARCHAR(50),
    state VARCHAR(50),     -- Depends on city
    country VARCHAR(50)    -- Depends on state
);

-- GOOD: Separate location data ✓
CREATE TABLE cities (
    city_id INT PRIMARY KEY,
    city_name VARCHAR(50),
    state_id INT
);

CREATE TABLE states (
    state_id INT PRIMARY KEY,
    state_name VARCHAR(50),
    country_id INT
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    city_id INT  -- References cities table
);
```

## C.3 When to Denormalize

```javascript
const DENORMALIZATION = {
  meaning: "Intentionally adding redundancy for performance",
  
  when_to_denormalize: [
    "Read-heavy applications (reports, analytics)",
    "Complex queries that join many tables",
    "When write frequency is low",
    "Caching frequently accessed computed values",
  ],
  
  example: `
    -- Instead of joining users + orders + products every time...
    -- Store frequently accessed data together:
    
    CREATE TABLE order_summary (
        order_id INT PRIMARY KEY,
        user_name VARCHAR(100),     -- Copied from users table
        product_names TEXT[],       -- Copied from products
        total_amount DECIMAL,
        created_at TIMESTAMP
    );
    
    -- Faster reads, but need to update when source changes
  `,
  
  trade_offs: {
    pros: ["Faster reads", "Simpler queries", "Better performance"],
    cons: ["Data duplication", "Harder updates", "Sync issues"],
  },
};
```

---

# Appendix D: Indexes Explained - Making Queries Fast

## D.1 What is an Index?

```
An INDEX is like the index at the back of a textbook.

WITHOUT INDEX (Full Table Scan):
- Want to find "Chapter on Databases"
- Read every single page until you find it
- SLOW! 📚➡️📚➡️📚➡️📚➡️📚

WITH INDEX:
- Look in the index: "Databases: page 142"
- Go directly to page 142
- FAST! 📖✓

DATABASE VERSION:
Without index: Scan 1 million rows to find email
With index: Jump directly to the matching row
```

## D.2 How Indexes Work (B-Tree Visualization)

```
B-TREE INDEX (Most common type)

Imagine looking for id = 7 in a table with 15 records:

WITHOUT INDEX: Check all 15 records one by one
                1 → 2 → 3 → 4 → 5 → 6 → 7 ✓
                (7 comparisons)

WITH B-TREE INDEX:
                         ┌───────┐
                         │   8   │ ← Start here: 7 < 8, go left
                         └───┬───┘
                    ┌────────┴────────┐
                    ▼                 ▼
               ┌───────┐         ┌───────┐
               │  4    │         │  12   │
               └───┬───┘         └───────┘
          ┌────────┼────────┐
          ▼        ▼        ▼
     ┌───────┐ ┌───────┐ ┌───────┐
     │ 1,2,3 │ │ 5,6,7 │ │ 9,10  │
     └───────┘ └───┬───┘ └───────┘
                   │
                   ▼
                  7 ✓ Found!

(Only 3 comparisons instead of 7!)

With 1 million records:
- Without index: 1,000,000 comparisons
- With B-tree index: ~20 comparisons (log₂ of 1 million)
```

## D.3 Types of Indexes

```sql
/*
 * B-TREE INDEX (Default)
 * Best for: =, <, >, <=, >=, BETWEEN, IN, LIKE 'prefix%'
 */
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_age ON users(age);

-- Multiple columns (useful when querying both together)
CREATE INDEX idx_users_name_email ON users(name, email);


/*
 * HASH INDEX
 * Best for: = (equality only, not ranges)
 * Faster than B-tree for exact matches
 */
CREATE INDEX idx_users_email_hash ON users USING hash(email);

-- Good for: WHERE email = 'john@example.com'
-- Bad for: WHERE email LIKE 'john%'


/*
 * GIN INDEX (Generalized Inverted Index)
 * Best for: Arrays, Full-text search, JSONB
 */
CREATE INDEX idx_posts_tags ON posts USING gin(tags);
CREATE INDEX idx_products_data ON products USING gin(data);

-- Good for: WHERE tags @> ARRAY['electronics']
-- Good for: WHERE data @> '{"color": "red"}'


/*
 * PARTIAL INDEX
 * Only indexes rows that match a condition
 * Smaller = faster
 */
CREATE INDEX idx_orders_pending 
ON orders(created_at) 
WHERE status = 'pending';

-- Only indexes pending orders
-- Much smaller than indexing ALL orders
-- Fast for: WHERE status = 'pending' AND created_at > ...


/*
 * COVERING INDEX (INCLUDE)
 * Stores extra columns in the index itself
 * Avoids going back to the table for those columns
 */
CREATE INDEX idx_users_email_include 
ON users(email) 
INCLUDE (name, created_at);

-- Query can be answered entirely from the index
-- No need to read the actual table!
```

---

**🎉 Part 2 Complete: Database & ORM (Fully Extended with Theory)**

**Topics Covered:**
- SQL Fundamentals & CRUD
- PostgreSQL Deep Dive
- Sequelize ORM (Models, Associations, Queries)
- Model Definitions with Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Database Normalization & Denormalization
- Indexing Strategies (B-tree, GIN, Partial)
- Query Execution Plans
- Connection Pooling
- Advanced Hooks & Scopes
- Virtual Fields & Getters/Setters
- Database Replication
- MongoDB Fundamentals with Mongoose
- MongoDB Aggregation Pipeline
- Prisma ORM
- Sequelize vs Prisma Comparison
- Data Modeling Patterns (Soft Deletes, Audit Logs, Multi-Tenancy)
- PostgreSQL Stored Procedures & Functions
- Database Triggers
- Full-Text Search
- JSONB Operations
- Row-Level Security
- Database Permissions
- Data Migration Strategies
- Database Backup & Recovery
- Query Optimization Deep Dive
- Database Fundamentals Theory
- ACID Properties Explained
- Normalization Forms Guide
- Index Types & How They Work
- 16+ Interview Questions
- 11+ Coding Challenges

**Next: Part 3 - Redis, Caching & Background Jobs (BullMQ)**

---

# Appendix E: SQL JOINs - Complete Visual Guide

## E.1 Understanding JOINs

```
JOINs = Combining data from multiple tables based on a relationship

ANALOGY: Matching Pairs of Socks
- You have a drawer of individual socks
- Each sock has a pattern (blue, red, striped)
- You want to find matching pairs

JOIN is like finding socks that match based on a condition!

TABLE 1: users               TABLE 2: orders
+----+---------+             +----+---------+--------+
| id | name    |             | id | user_id | total  |
+----+---------+             +----+---------+--------+
| 1  | John    |             | 1  | 1       | 100    |
| 2  | Jane    |             | 2  | 1       | 200    |
| 3  | Bob     |             | 3  | 2       | 150    |
+----+---------+             | 4  | 4       | 300    |
                             +----+---------+--------+

Note: Bob (id=3) has NO orders
      Order 4 has user_id=4 which doesn't exist!
```

## E.2 Types of JOINs Visualized

```
INNER JOIN - Only matching rows from BOTH tables
================================================
SELECT users.name, orders.total
FROM users
INNER JOIN orders ON users.id = orders.user_id;

Result:
+-------+-------+
| name  | total |
+-------+-------+
| John  | 100   |
| John  | 200   |
| Jane  | 150   |
+-------+-------+

    USERS                 ORDERS
   ╭─────╮               ╭─────╮
  ╱       ╲             ╱       ╲
 │    ╭───────────╮    │
 │    │  INNER    │    │
 │    │   JOIN    │    │
 │    ╰───────────╯    │
  ╲       ╱             ╲       ╱
   ╰─────╯               ╰─────╯
  (Bob excluded)    (Order 4 excluded)


LEFT JOIN - All from LEFT table, matching from right
====================================================
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;

Result:
+-------+-------+
| name  | total |
+-------+-------+
| John  | 100   |
| John  | 200   |
| Jane  | 150   |
| Bob   | NULL  |  ← Bob included even with no orders!
+-------+-------+

    USERS                 ORDERS
   ╭─────╮               ╭─────╮
  ╱       ╲             ╱       ╲
 │  ALL   ╭───────────╮    │
 │        │   LEFT    │    │
 │        │   JOIN    │    │
 │        ╰───────────╯    │
  ╲       ╱             ╲       ╱
   ╰─────╯               ╰─────╯
  (All users)       (Order 4 excluded)


RIGHT JOIN - All from RIGHT table, matching from left
=====================================================
SELECT users.name, orders.total
FROM users
RIGHT JOIN orders ON users.id = orders.user_id;

Result:
+-------+-------+
| name  | total |
+-------+-------+
| John  | 100   |
| John  | 200   |
| Jane  | 150   |
| NULL  | 300   |  ← Order 4 included even with no user!
+-------+-------+


FULL OUTER JOIN - All from BOTH tables
======================================
SELECT users.name, orders.total
FROM users
FULL OUTER JOIN orders ON users.id = orders.user_id;

Result:
+-------+-------+
| name  | total |
+-------+-------+
| John  | 100   |
| John  | 200   |
| Jane  | 150   |
| Bob   | NULL  |  ← Bob with no orders
| NULL  | 300   |  ← Order with no user
+-------+-------+
```

## E.3 Common JOIN Patterns

```sql
-- 1. Get all users with their order count
SELECT 
    users.name,
    COUNT(orders.id) as order_count
FROM users
LEFT JOIN orders ON users.id = orders.user_id
GROUP BY users.id, users.name;

-- 2. Get users who have NEVER placed an order
SELECT users.*
FROM users
LEFT JOIN orders ON users.id = orders.user_id
WHERE orders.id IS NULL;

-- 3. Get the latest order for each user
SELECT DISTINCT ON (users.id)
    users.name,
    orders.total,
    orders.created_at
FROM users
INNER JOIN orders ON users.id = orders.user_id
ORDER BY users.id, orders.created_at DESC;

-- 4. Multiple JOINs - users, orders, and products
SELECT 
    users.name as customer,
    products.name as product,
    order_items.quantity
FROM users
INNER JOIN orders ON users.id = orders.user_id
INNER JOIN order_items ON orders.id = order_items.order_id
INNER JOIN products ON order_items.product_id = products.id;
```

---

# Appendix F: Database Transactions Deep Dive

## F.1 What is a Transaction?

```
TRANSACTION = A group of database operations that must succeed or fail together

ANALOGY: Bank Transfer
To transfer $100 from Account A to Account B:
1. Subtract $100 from Account A
2. Add $100 to Account B

If step 2 fails, step 1 must be UNDONE!
Otherwise, money disappears into thin air!

A transaction ensures:
- BOTH steps complete → SUCCESS (COMMIT)
- ANY step fails → UNDO everything (ROLLBACK)
```

## F.2 Transaction States

```
┌─────────────────────────────────────────────────────────────────┐
│                    TRANSACTION LIFECYCLE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    ┌─────────┐                                                   │
│    │ ACTIVE  │ ← Transaction started, executing operations      │
│    └────┬────┘                                                   │
│         │                                                        │
│    ┌────┴────┐                                                   │
│    │ Success │                                                   │
│    │   or    │                                                   │
│    │ Failure │                                                   │
│    └────┬────┘                                                   │
│         │                                                        │
│    ┌────┴──────────────┬─────────────────┐                       │
│    │                   │                 │                       │
│    ▼                   ▼                 ▼                       │
│ ┌─────────┐      ┌──────────┐      ┌─────────┐                   │
│ │COMMITTED│      │ ABORTED  │      │ROLLBACK │                   │
│ │(Success)│      │ (Failed) │      │(Manual) │                   │
│ └─────────┘      └──────────┘      └─────────┘                   │
│                                                                  │
│ Changes are       Changes are       Changes are                  │
│ permanent!        undone!           undone!                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## F.3 Transaction Examples

```javascript
// USING SEQUELIZE TRANSACTIONS
const { sequelize } = require('./models');

// Method 1: Managed Transaction (auto-commit/rollback)
async function transferMoney(fromId, toId, amount) {
  // If any error is thrown, Sequelize will automatically rollback
  await sequelize.transaction(async (t) => {
    // Subtract from sender
    const sender = await Account.findByPk(fromId, { 
      lock: true,  // Lock row to prevent concurrent updates
      transaction: t 
    });
    
    if (sender.balance < amount) {
      throw new Error('Insufficient funds');
    }
    
    await sender.decrement('balance', { 
      by: amount, 
      transaction: t 
    });
    
    // Add to receiver
    const receiver = await Account.findByPk(toId, { 
      lock: true, 
      transaction: t 
    });
    
    await receiver.increment('balance', { 
      by: amount, 
      transaction: t 
    });
    
    // Create transfer record
    await Transfer.create({
      fromAccountId: fromId,
      toAccountId: toId,
      amount,
    }, { transaction: t });
    
    // If we reach here without errors, transaction COMMITS
  });
  
  console.log('Transfer successful!');
}

// Method 2: Unmanaged Transaction (manual commit/rollback)
async function createUserWithProfile(userData, profileData) {
  const t = await sequelize.transaction();
  
  try {
    const user = await User.create(userData, { transaction: t });
    
    await Profile.create({
      ...profileData,
      userId: user.id,
    }, { transaction: t });
    
    // Manually commit if everything succeeded
    await t.commit();
    return user;
    
  } catch (error) {
    // Manually rollback on any error
    await t.rollback();
    throw error;
  }
}
```

---

# Appendix G: Query Optimization Techniques

## G.1 Understanding EXPLAIN ANALYZE

```sql
-- EXPLAIN shows what the database PLANS to do
EXPLAIN SELECT * FROM users WHERE email = 'john@example.com';

-- EXPLAIN ANALYZE actually executes and shows REAL performance
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'john@example.com';

-- Sample output:
-- Seq Scan on users  (cost=0.00..25.88 rows=6 width=540) 
--                    (actual time=0.012..0.230 rows=1 loops=1)
--   Filter: (email = 'john@example.com'::text)
--   Rows Removed by Filter: 999
-- Planning Time: 0.064 ms
-- Execution Time: 0.251 ms

/*
 * KEY TERMS TO UNDERSTAND:
 * 
 * Seq Scan = Sequential Scan (BAD for large tables!)
 *   - Reads EVERY row in the table
 *   - Like reading a phone book page by page
 * 
 * Index Scan = Uses an index (GOOD!)
 *   - Jumps directly to matching rows
 *   - Like using the index in a phone book
 * 
 * cost = Estimated "work units" (arbitrary)
 *   - start_cost..total_cost
 *   - Lower is better
 * 
 * rows = Estimated number of rows returned
 * 
 * actual time = Real execution time in milliseconds
 *   - first_row_time..all_rows_time
 * 
 * loops = How many times this step ran
 */
```

## G.2 Common Optimization Patterns

```sql
-- 1. ADD INDEXES for frequently queried columns
-- BEFORE: Seq Scan (slow)
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'john@example.com';
-- Seq Scan on users - 250ms

CREATE INDEX idx_users_email ON users(email);

-- AFTER: Index Scan (fast!)
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'john@example.com';
-- Index Scan using idx_users_email - 0.5ms


-- 2. AVOID SELECT * - Only get columns you need
-- BAD
SELECT * FROM users WHERE id = 1;

-- GOOD
SELECT name, email FROM users WHERE id = 1;


-- 3. USE LIMIT for pagination
-- BAD - Fetches ALL matching rows, then slices
SELECT * FROM products WHERE category = 'electronics' OFFSET 1000 LIMIT 20;

-- GOOD - Use keyset pagination for better performance
SELECT * FROM products 
WHERE category = 'electronics' AND id > 1000 
ORDER BY id 
LIMIT 20;


-- 4. BATCH INSERTS instead of one-by-one
-- BAD - 1000 separate queries
for item in items:
    INSERT INTO products (name) VALUES (item.name);

-- GOOD - 1 query with multiple values
INSERT INTO products (name) VALUES 
    ('Product 1'),
    ('Product 2'),
    ('Product 3');


-- 5. USE PREPARED STATEMENTS
-- Query is parsed and optimized once, reused many times
PREPARE get_user AS SELECT * FROM users WHERE id = $1;
EXECUTE get_user(1);
EXECUTE get_user(2);
```

---

# Appendix H: Database Design Patterns

## H.1 Soft Deletes Pattern

```sql
/*
 * SOFT DELETES = Mark as deleted, don't actually remove
 * 
 * WHY?
 * - Undo accidental deletes
 * - Audit trail
 * - Keep data for analytics
 * - Cascade issues (foreign keys)
 */

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    name VARCHAR(100),
    deleted_at TIMESTAMP NULL,  -- NULL = active, timestamp = deleted
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create index for faster queries (only active records)
CREATE INDEX idx_users_active ON users(id) WHERE deleted_at IS NULL;

-- "Delete" a user (soft delete)
UPDATE users SET deleted_at = NOW() WHERE id = 1;

-- Query only active users (default behavior)
SELECT * FROM users WHERE deleted_at IS NULL;

-- Query including deleted users
SELECT * FROM users;

-- Restore a deleted user
UPDATE users SET deleted_at = NULL WHERE id = 1;

-- Permanently delete old soft-deleted records
DELETE FROM users 
WHERE deleted_at IS NOT NULL 
AND deleted_at < NOW() - INTERVAL '30 days';
```

## H.2 Audit Log Pattern

```sql
/*
 * AUDIT LOG = Track who changed what and when
 * 
 * Required for:
 * - Compliance (GDPR, HIPAA)
 * - Debugging
 * - Security investigations
 */

CREATE TABLE audit_logs (
    id SERIAL PRIMARY KEY,
    table_name VARCHAR(100) NOT NULL,
    record_id INTEGER NOT NULL,
    action VARCHAR(20) NOT NULL,  -- INSERT, UPDATE, DELETE
    old_values JSONB,
    new_values JSONB,
    user_id INTEGER,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create index for common queries
CREATE INDEX idx_audit_table_record ON audit_logs(table_name, record_id);
CREATE INDEX idx_audit_user ON audit_logs(user_id);
CREATE INDEX idx_audit_created ON audit_logs(created_at);

-- Trigger function to automatically log changes
CREATE OR REPLACE FUNCTION log_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO audit_logs (table_name, record_id, action, old_values)
        VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', row_to_json(OLD));
        RETURN OLD;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_logs (table_name, record_id, action, old_values, new_values)
        VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', row_to_json(OLD), row_to_json(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO audit_logs (table_name, record_id, action, new_values)
        VALUES (TG_TABLE_NAME, NEW.id, 'INSERT', row_to_json(NEW));
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Apply trigger to users table
CREATE TRIGGER users_audit_trigger
AFTER INSERT OR UPDATE OR DELETE ON users
FOR EACH ROW EXECUTE FUNCTION log_changes();
```

## H.3 Multi-Tenancy Pattern

```sql
/*
 * MULTI-TENANCY = One database serving multiple customers (tenants)
 * 
 * Approaches:
 * 1. Separate databases (most isolated, most expensive)
 * 2. Separate schemas (good isolation, moderate cost)
 * 3. Shared schema with tenant_id (least isolated, cheapest)
 */

-- APPROACH 3: Shared Schema with Row-Level Security (RLS)

-- Add tenant_id to every table
CREATE TABLE tenants (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    subdomain VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    tenant_id INTEGER NOT NULL REFERENCES tenants(id),
    name VARCHAR(200) NOT NULL,
    price DECIMAL(10, 2)
);

-- Create index for tenant queries
CREATE INDEX idx_products_tenant ON products(tenant_id);

-- Enable Row-Level Security
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

-- Create policy: Users can only see their tenant's data
CREATE POLICY tenant_isolation ON products
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant')::INTEGER);

-- Set tenant context in your application
SET app.current_tenant = '1';

-- Now any query automatically filters by tenant!
SELECT * FROM products;  -- Only shows tenant 1's products!
```

---

**🎉 Part 2 Complete: Database & ORM (Comprehensive Edition)**

**Total Topics Covered:**
- SQL Fundamentals & CRUD Operations
- PostgreSQL Deep Dive
- Sequelize ORM Complete Guide
- Model Definitions, Hooks & Scopes
- All Association Types (1:1, 1:N, N:M)
- Complex Queries with Operators
- Migrations & Seeders
- Performance Optimization
- Supabase Integration
- Database Normalization & Denormalization
- Indexing Strategies (B-tree, GIN, Partial, Covering)
- Query Execution Plans & EXPLAIN ANALYZE
- Connection Pooling
- Database Replication
- MongoDB Fundamentals with Mongoose
- MongoDB Aggregation Pipeline
- Prisma ORM
- Sequelize vs Prisma Comparison
- Data Modeling Patterns
- PostgreSQL Stored Procedures & Functions
- Database Triggers
- Full-Text Search
- JSONB Operations
- Row-Level Security
- Database Permissions
- Data Migration Strategies
- Database Backup & Recovery
- SQL JOINs Visual Guide
- Database Transactions Deep Dive
- Query Optimization Techniques
- Soft Deletes Pattern
- Audit Log Pattern
- Multi-Tenancy Pattern
- 18+ Interview Questions
- 13+ Coding Challenges

**Next: Part 3 - Redis, Caching & Background Jobs (BullMQ)**


