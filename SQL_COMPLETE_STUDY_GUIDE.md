# Complete SQL Study Guide for Python & Go Developers

> **A Comprehensive Guide to Master SQL for Interviews and Real-World Applications**
> 
> This guide covers SQL fundamentals to advanced concepts with practical examples in both Python and Go.

---

# 🎯 Easy Concept Explanations (Read This First!)

> **Before diving into code, let's understand every SQL concept in simple terms with real-world analogies.**

## 📚 Database Basics - The Library Analogy

```
Think of a DATABASE as a LIBRARY:

🏛️ DATABASE = The entire library building
📁 SCHEMA = Different sections (Fiction, Science, History)
📋 TABLE = A specific bookshelf
📝 ROW = One book on the shelf
📎 COLUMN = Information about each book (title, author, ISBN)

EXAMPLE:
Library: "City Library" (Database)
└── Fiction Section (Schema)
    └── Mystery Books Shelf (Table: mystery_books)
        └── Book 1 (Row): Title="Sherlock Holmes", Author="Doyle", Year=1887
        └── Book 2 (Row): Title="Murder on Orient Express", Author="Christie", Year=1934
```

## 🔑 Keys Explained - The ID Card Analogy

```
PRIMARY KEY = Your unique ID card number
- Every person has ONE unique ID
- No two people share the same ID
- Used to identify you specifically

FOREIGN KEY = Reference to someone else's ID
- Like a "Contact" field that stores another person's ID
- Creates a connection between two tables
- Example: An order has a customer_id pointing to a specific customer

EXAMPLE:
┌─────────────────────────────┐     ┌─────────────────────────────┐
│ CUSTOMERS                   │     │ ORDERS                      │
├─────────────────────────────┤     ├─────────────────────────────┤
│ id (PRIMARY KEY) │ name     │     │ id │ customer_id │ total    │
│ 1                │ John     │◄────│ 1  │ 1 (FK)      │ $100     │
│ 2                │ Jane     │◄────│ 2  │ 2 (FK)      │ $50      │
└─────────────────────────────┘     │ 3  │ 1 (FK)      │ $75      │
                                    └─────────────────────────────┘
John (id=1) has 2 orders, Jane (id=2) has 1 order
```

## 🔗 Relationships Explained - The Social Network Analogy

```
ONE-TO-ONE (1:1) = You and your passport
- One person has exactly one passport
- One passport belongs to exactly one person

ONE-TO-MANY (1:N) = You and your posts on social media
- One user can have MANY posts
- Each post belongs to only ONE user

MANY-TO-MANY (N:M) = Students and courses
- One student takes MANY courses
- One course has MANY students
- Requires a "junction table" in between

VISUAL:
1:1 ──── [Person] ──── [Passport]
1:N ──── [User] ──┬── [Post 1]
                  ├── [Post 2]
                  └── [Post 3]
N:M ──── [Student]──┬──[Course]
         (through)  │
         [Enrollment Table]
```

## 📊 CRUD Operations - The Notebook Analogy

```
CRUD = Create, Read, Update, Delete

Imagine you have a notebook (database table):

CREATE (INSERT) = Writing a new entry
- "Dear Diary, today I learned SQL..."

READ (SELECT) = Reading existing entries
- "Let me find my entry from last Monday..."

UPDATE = Editing an entry with whiteout
- "I need to fix that typo on page 5..."

DELETE = Ripping out a page
- "I don't need this entry anymore..."

SQL Commands:
INSERT INTO diary (date, content) VALUES ('2024-01-01', 'Hello World');
SELECT * FROM diary WHERE date = '2024-01-01';
UPDATE diary SET content = 'Hello SQL!' WHERE date = '2024-01-01';
DELETE FROM diary WHERE date = '2024-01-01';
```

## 🔍 WHERE Clause - The Filter Analogy

```
WHERE = A search filter, like on an e-commerce website

Without filter: "Show me ALL products" → SELECT * FROM products;
With filter: "Show me products under $50" → SELECT * FROM products WHERE price < 50;

FILTER OPERATORS:
=       Equals                  WHERE status = 'active'
<>      Not equals              WHERE status <> 'deleted'
<       Less than               WHERE age < 18
>       Greater than            WHERE price > 100
<=      Less than or equal      WHERE quantity <= 10
>=      Greater or equal        WHERE rating >= 4
LIKE    Pattern match           WHERE name LIKE 'John%' (starts with John)
IN      In a list               WHERE country IN ('USA', 'UK', 'Canada')
BETWEEN Between range           WHERE age BETWEEN 18 AND 30
IS NULL Is empty                WHERE phone IS NULL
```

## 🔗 JOINs Explained - The Venn Diagram Analogy

```
JOINs = Combining information from two tables

Imagine two circles: USERS and ORDERS

INNER JOIN (∩) - Only the overlap
┌─────────────────────────────────────────────┐
│   USERS        MATCHED         ORDERS       │
│     ○─────────────●─────────────○           │
│                   │                         │
│  (users who    (RESULT)    (orders with    │
│   have no                   orphan data)   │
│   orders)                                   │
└─────────────────────────────────────────────┘
Result: Only users WHO HAVE orders

LEFT JOIN - All from left + matches from right
┌─────────────────────────────────────────────┐
│   USERS        MATCHED         ORDERS       │
│     ●─────────────●─────────────○           │
│     │             │                         │
│   (all          (RESULT)    (not included) │
│   users)                                    │
└─────────────────────────────────────────────┘
Result: ALL users, with their orders (NULL if no orders)

RIGHT JOIN - All from right + matches from left
LEFT JOIN in reverse

FULL OUTER JOIN - Everything from both sides
┌─────────────────────────────────────────────┐
│   USERS        MATCHED         ORDERS       │
│     ●─────────────●─────────────●           │
│     │             │             │           │
│   (all          (RESULT)     (all          │
│   users)                     orders)        │
└─────────────────────────────────────────────┘
Result: Everyone, matched where possible, NULL where not
```

## 📈 Aggregations - The Math Class Analogy

```
Aggregations = Calculations on groups of rows

COUNT - How many students are in class?
        SELECT COUNT(*) FROM students;

SUM   - Total of all test scores?
        SELECT SUM(score) FROM tests;

AVG   - Average score?
        SELECT AVG(score) FROM tests;

MIN   - Lowest score?
        SELECT MIN(score) FROM tests;

MAX   - Highest score?
        SELECT MAX(score) FROM tests;

GROUP BY - Calculate PER GROUP
"What's the average score PER CLASS?"
SELECT class_id, AVG(score) 
FROM tests 
GROUP BY class_id;

HAVING - Filter AFTER grouping
"Which classes have average above 80?"
SELECT class_id, AVG(score) 
FROM tests 
GROUP BY class_id 
HAVING AVG(score) > 80;
```

## 📦 Subqueries & CTEs - The Recipe Analogy

```
SUBQUERY = A recipe step that produces an ingredient

Main recipe: "Make a cake"
Sub-recipe: "First, make the frosting"

SELECT * FROM users 
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);
│                    └──── Subquery: "Find customer IDs with big orders"
└──── Main query: "Get those customers"

CTE (Common Table Expression) = Named sub-recipe
WITH frosting AS (
    -- Make the frosting first
    SELECT user_id FROM orders WHERE total > 100
)
SELECT * FROM users 
WHERE id IN (SELECT user_id FROM frosting);

WHY USE CTE?
- More readable
- Can reuse the result multiple times
- Like saving a step to reuse later
```

## 🗂️ Indexes - The Book Index Analogy

```
INDEX = The index at the back of a textbook

WITHOUT INDEX:
"Find all mentions of 'photosynthesis'"
→ Read EVERY page (slow!)

WITH INDEX:
"Find all mentions of 'photosynthesis'"
→ Look in index: "Photosynthesis: pages 45, 78, 156"
→ Go directly to those pages (fast!)

DATABASE INDEX:
CREATE INDEX idx_email ON users(email);

Before: Searching email scans all 1 million rows
After: Searching email uses index, finds instantly

WHEN TO USE:
✅ Columns in WHERE clauses
✅ Columns in JOIN conditions
✅ Columns in ORDER BY

WHEN NOT TO USE:
❌ Columns rarely searched
❌ Tables with very few rows
❌ Columns that change constantly
```

## 💰 Transactions & ACID - The Bank Transfer Analogy

```
TRANSACTION = A group of operations that must ALL succeed or ALL fail

EXAMPLE: Transfer $100 from Account A to Account B

Step 1: Subtract $100 from Account A
Step 2: Add $100 to Account B

WHAT IF step 1 succeeds but step 2 fails?
Without transaction: A loses $100, B gets nothing! 😱
With transaction: BOTH steps roll back, nothing changes ✓

ACID Properties:

A - ATOMICITY (All or Nothing)
    "Either all steps complete, or none do"
    Like a light switch: ON or OFF, not halfway

C - CONSISTENCY (Rules Followed)
    "Database goes from valid state to valid state"
    Balance can't go negative if rule says so

I - ISOLATION (No Interference)
    "Transactions don't see each other's uncommitted work"
    Like each person working in a private room

D - DURABILITY (Permanent)
    "Once committed, data survives crashes"
    Like saving a document - it's there even after restart
```

## 🔐 SQL Injection - The Security Analogy

```
SQL INJECTION = Hacker tricks your system with malicious input

VULNERABLE CODE (Never do this!):
query = "SELECT * FROM users WHERE email = '" + user_input + "'"

If user enters: admin@email.com' OR '1'='1

Query becomes:
SELECT * FROM users WHERE email = 'admin@email.com' OR '1'='1'
                                                        ↑ Always true!
Result: Returns ALL users! 😱

SAFE CODE (Always use parameters):
query = "SELECT * FROM users WHERE email = ?"
db.execute(query, [user_input])  # Input treated as data, not code

WHY IT'S SAFE:
- Database treats input as pure DATA
- Special characters are escaped
- Can't break out of the string
```

## 🔄 Normalization - The Organization Analogy

```
NORMALIZATION = Organizing data to reduce repetition

BEFORE (Not Normalized):
┌──────────────────────────────────────────────────────────┐
│ Orders Table                                              │
├──────────────────────────────────────────────────────────┤
│ order_id │ customer_name │ customer_phone │ product      │
│ 1        │ John Smith    │ 555-1234       │ Widget       │
│ 2        │ John Smith    │ 555-1234       │ Gadget       │
│ 3        │ John Smith    │ 555-1234       │ Thingamajig  │
└──────────────────────────────────────────────────────────┘
Problem: John's info repeated 3 times!
         If phone changes, update 3 rows!

AFTER (Normalized):
┌─────────────────────────┐     ┌─────────────────────────┐
│ Customers               │     │ Orders                  │
├─────────────────────────┤     ├─────────────────────────┤
│ id │ name    │ phone    │     │ id │ customer_id │ product   │
│ 1  │ John    │ 555-1234 │◄────│ 1  │ 1           │ Widget    │
└─────────────────────────┘     │ 2  │ 1           │ Gadget    │
John's info stored ONCE!        │ 3  │ 1           │ Thingamajig│
If phone changes, update 1 row! └─────────────────────────┘
```

## ⚡ Query Optimization - The Speed Analogy

```
SLOW QUERY vs FAST QUERY

❌ SLOW: Full Table Scan (reading every row)
"Find John's orders in a table of 10 million rows"
→ Checks row 1... row 2... row 3... (takes forever)

✅ FAST: Index Scan (jump directly)
"Find John's orders using customer_id index"
→ Index says "John is at rows 5, 892, 10034"
→ Jump directly to those rows

COMMON OPTIMIZATIONS:

1. Add indexes on WHERE/JOIN columns
   CREATE INDEX idx_customer ON orders(customer_id);

2. Don't use SELECT * - specify columns
   SELECT id, name FROM users;  -- not SELECT *

3. Use LIMIT for pagination
   SELECT * FROM products LIMIT 20 OFFSET 40;

4. Use EXPLAIN to see query plan
   EXPLAIN SELECT * FROM users WHERE email = 'john@test.com';
```

---

## Table of Contents

1. [SQL Fundamentals](#1-sql-fundamentals)
2. [Database Setup with Python & Go](#2-database-setup)
3. [CRUD Operations](#3-crud-operations)
4. [Advanced Queries](#4-advanced-queries)
5. [JOINs Deep Dive](#5-joins-deep-dive)
6. [Aggregations & Grouping](#6-aggregations-and-grouping)
7. [Subqueries & CTEs](#7-subqueries-and-ctes)
8. [Indexing & Performance](#8-indexing-and-performance)
9. [Transactions & ACID](#9-transactions-and-acid)
10. [Database Design Patterns](#10-database-design-patterns)
11. [Interview Questions](#11-interview-questions)
12. [Coding Challenges](#12-coding-challenges)

---


# 1. SQL Fundamentals

## 1.1 What is SQL?

```
SQL = Structured Query Language

SQL is the standard language for communicating with relational databases.
It allows you to:
- CREATE tables and databases
- READ (query) data
- UPDATE existing data
- DELETE data
- Control access and permissions

ANALOGY: SQL is like speaking to a librarian
- "Find all books by author 'Tolkien'" → SELECT query
- "Add this new book to the library" → INSERT
- "Update the price of this book" → UPDATE
- "Remove this damaged book" → DELETE
```

## 1.2 Relational Database Concepts

```
TABLE = A collection of related data organized in rows and columns
        Like a spreadsheet with a specific structure

ROW (Record/Tuple) = A single entry in a table
                     Example: One user's complete information

COLUMN (Field/Attribute) = A specific piece of data stored for all records
                          Example: email, name, age

PRIMARY KEY = Unique identifier for each row
              Usually an auto-incrementing ID

FOREIGN KEY = Reference to a primary key in another table
              Creates relationships between tables

SCHEMA = The structure/design of a database
         Defines tables, columns, types, constraints
```

## 1.3 Data Types

```sql
-- NUMERIC TYPES
INTEGER / INT          -- Whole numbers: -2147483648 to 2147483647
BIGINT                 -- Larger integers
SMALLINT               -- Smaller range integers
DECIMAL(precision, scale)  -- Exact decimal: DECIMAL(10,2) for money
FLOAT / REAL           -- Floating-point numbers
BOOLEAN / BOOL         -- TRUE or FALSE

-- TEXT TYPES
CHAR(n)                -- Fixed-length string (padded with spaces)
VARCHAR(n)             -- Variable-length string (max n characters)
TEXT                   -- Unlimited length text

-- DATE/TIME TYPES
DATE                   -- Date only: '2024-01-15'
TIME                   -- Time only: '14:30:00'
TIMESTAMP              -- Date + Time: '2024-01-15 14:30:00'
TIMESTAMP WITH TIME ZONE  -- Includes timezone info

-- SPECIAL TYPES
UUID                   -- Universally Unique Identifier
JSON / JSONB           -- JSON data (JSONB is binary, faster)
ARRAY                  -- Arrays of any type
BYTEA                  -- Binary data (images, files)
```

---

# 2. Database Setup

## 2.1 Python Setup with PostgreSQL

```python
# requirements.txt
# psycopg2-binary==2.9.9  (PostgreSQL driver)
# sqlalchemy==2.0.23      (ORM)

# ----- Option 1: Raw psycopg2 -----
import psycopg2
from psycopg2.extras import RealDictCursor

class Database:
    def __init__(self):
        self.connection = psycopg2.connect(
            host="localhost",
            database="myapp",
            user="postgres",
            password="password",
            port=5432
        )
        self.cursor = self.connection.cursor(cursor_factory=RealDictCursor)
    
    def execute(self, query, params=None):
        """Execute a query and return results"""
        self.cursor.execute(query, params)
        if query.strip().upper().startswith('SELECT'):
            return self.cursor.fetchall()
        self.connection.commit()
        return self.cursor.rowcount
    
    def close(self):
        self.cursor.close()
        self.connection.close()

# Usage
db = Database()
users = db.execute("SELECT * FROM users WHERE age > %s", (25,))
print(users)
db.close()


# ----- Option 2: SQLAlchemy (Recommended) -----
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker

# Connection string format: dialect://user:password@host:port/database
DATABASE_URL = "postgresql://postgres:password@localhost:5432/myapp"

engine = create_engine(DATABASE_URL, echo=True)  # echo=True for debugging
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# Execute raw SQL with SQLAlchemy
with engine.connect() as conn:
    result = conn.execute(text("SELECT * FROM users WHERE age > :age"), {"age": 25})
    users = result.fetchall()
    print(users)
```

## 2.2 Go Setup with PostgreSQL

```go
// go.mod dependencies:
// github.com/lib/pq           (PostgreSQL driver)
// github.com/jmoiron/sqlx     (Enhanced database/sql)

package main

import (
    "database/sql"
    "fmt"
    "log"
    
    _ "github.com/lib/pq"
    "github.com/jmoiron/sqlx"
)

// ----- Option 1: Standard database/sql -----
func connectWithStandardLib() *sql.DB {
    connStr := "host=localhost port=5432 user=postgres password=password dbname=myapp sslmode=disable"
    
    db, err := sql.Open("postgres", connStr)
    if err != nil {
        log.Fatal(err)
    }
    
    // Verify connection
    if err := db.Ping(); err != nil {
        log.Fatal(err)
    }
    
    // Configure connection pool
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(5)
    db.SetConnMaxLifetime(5 * time.Minute)
    
    return db
}

// ----- Option 2: sqlx (Recommended) -----
type User struct {
    ID        int       `db:"id"`
    Name      string    `db:"name"`
    Email     string    `db:"email"`
    Age       int       `db:"age"`
    CreatedAt time.Time `db:"created_at"`
}

func connectWithSqlx() *sqlx.DB {
    connStr := "host=localhost port=5432 user=postgres password=password dbname=myapp sslmode=disable"
    
    db, err := sqlx.Connect("postgres", connStr)
    if err != nil {
        log.Fatal(err)
    }
    
    return db
}

func main() {
    db := connectWithSqlx()
    defer db.Close()
    
    // Query into struct
    var users []User
    err := db.Select(&users, "SELECT * FROM users WHERE age > $1", 25)
    if err != nil {
        log.Fatal(err)
    }
    
    for _, user := range users {
        fmt.Printf("%s (%d years old)\n", user.Name, user.Age)
    }
}
```

## 2.3 Connection Pooling Best Practices

```
CONNECTION POOLING = Reusing database connections instead of creating new ones

WHY?
- Creating connections is expensive (network handshake, authentication)
- Databases have connection limits
- Reusing connections improves performance

POOL SETTINGS:
┌─────────────────────────┬──────────────────────────────────────────┐
│ Setting                 │ Recommendation                           │
├─────────────────────────┼──────────────────────────────────────────┤
│ Max Open Connections    │ 25-50 (depends on database capacity)     │
│ Max Idle Connections    │ 5-10 (keep some ready)                   │
│ Connection Max Lifetime │ 5-10 minutes (prevent stale connections) │
│ Connection Max Idle Time│ 1-5 minutes                              │
└─────────────────────────┴──────────────────────────────────────────┘
```

---

# 3. CRUD Operations

## 3.1 CREATE (INSERT)

```sql
-- Basic INSERT
INSERT INTO users (name, email, age)
VALUES ('John Doe', 'john@example.com', 25);

-- Insert multiple rows
INSERT INTO users (name, email, age) VALUES
    ('Alice', 'alice@example.com', 30),
    ('Bob', 'bob@example.com', 28),
    ('Charlie', 'charlie@example.com', 35);

-- Insert and return the new row (PostgreSQL)
INSERT INTO users (name, email, age)
VALUES ('Jane', 'jane@example.com', 27)
RETURNING id, name, email;

-- Insert from SELECT (copy data)
INSERT INTO users_backup (name, email, age)
SELECT name, email, age FROM users WHERE created_at < '2024-01-01';

-- UPSERT (Insert or Update if exists)
INSERT INTO users (email, name, age)
VALUES ('john@example.com', 'John Updated', 26)
ON CONFLICT (email) 
DO UPDATE SET name = EXCLUDED.name, age = EXCLUDED.age;
```

### Python INSERT Examples

```python
# psycopg2
def create_user(db, name: str, email: str, age: int) -> int:
    query = """
        INSERT INTO users (name, email, age)
        VALUES (%s, %s, %s)
        RETURNING id
    """
    result = db.execute(query, (name, email, age))
    return result[0]['id']

# SQLAlchemy with ORM
from sqlalchemy import Column, Integer, String, DateTime
from sqlalchemy.orm import declarative_base
from datetime import datetime

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    email = Column(String(255), unique=True, nullable=False)
    age = Column(Integer)
    created_at = Column(DateTime, default=datetime.utcnow)

def create_user_orm(session, name: str, email: str, age: int) -> User:
    user = User(name=name, email=email, age=age)
    session.add(user)
    session.commit()
    session.refresh(user)  # Get the generated ID
    return user

# Bulk insert
def bulk_create_users(session, users_data: list):
    users = [User(**data) for data in users_data]
    session.add_all(users)
    session.commit()
```

### Go INSERT Examples

```go
// Standard database/sql
func CreateUser(db *sql.DB, name, email string, age int) (int, error) {
    var id int
    query := `
        INSERT INTO users (name, email, age)
        VALUES ($1, $2, $3)
        RETURNING id
    `
    err := db.QueryRow(query, name, email, age).Scan(&id)
    if err != nil {
        return 0, err
    }
    return id, nil
}

// sqlx with named parameters
func CreateUserSqlx(db *sqlx.DB, user *User) error {
    query := `
        INSERT INTO users (name, email, age)
        VALUES (:name, :email, :age)
        RETURNING id, created_at
    `
    rows, err := db.NamedQuery(query, user)
    if err != nil {
        return err
    }
    defer rows.Close()
    
    if rows.Next() {
        err = rows.Scan(&user.ID, &user.CreatedAt)
    }
    return err
}

// Bulk insert with transaction
func BulkCreateUsers(db *sqlx.DB, users []User) error {
    tx, err := db.Beginx()
    if err != nil {
        return err
    }
    defer tx.Rollback()  // Rollback if not committed
    
    stmt, err := tx.Preparex(`
        INSERT INTO users (name, email, age)
        VALUES ($1, $2, $3)
    `)
    if err != nil {
        return err
    }
    defer stmt.Close()
    
    for _, user := range users {
        _, err := stmt.Exec(user.Name, user.Email, user.Age)
        if err != nil {
            return err
        }
    }
    
    return tx.Commit()
}
```

## 3.2 READ (SELECT)

```sql
-- Basic SELECT
SELECT * FROM users;                          -- All columns
SELECT name, email FROM users;                -- Specific columns
SELECT DISTINCT country FROM users;           -- Unique values only

-- WHERE clause (filtering)
SELECT * FROM users WHERE age > 25;
SELECT * FROM users WHERE name = 'John';
SELECT * FROM users WHERE email LIKE '%@gmail.com';
SELECT * FROM users WHERE age BETWEEN 20 AND 30;
SELECT * FROM users WHERE country IN ('USA', 'UK', 'Canada');
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;

-- Multiple conditions
SELECT * FROM users 
WHERE age > 25 AND country = 'USA';

SELECT * FROM users 
WHERE country = 'USA' OR country = 'UK';

SELECT * FROM users 
WHERE age > 25 AND (country = 'USA' OR country = 'UK');

-- Sorting
SELECT * FROM users ORDER BY name ASC;        -- Ascending (default)
SELECT * FROM users ORDER BY age DESC;        -- Descending
SELECT * FROM users ORDER BY country, name;   -- Multiple columns

-- Pagination
SELECT * FROM users LIMIT 10;                 -- First 10 rows
SELECT * FROM users LIMIT 10 OFFSET 20;       -- Skip 20, get next 10

-- Aliases
SELECT 
    name AS user_name,
    email AS user_email,
    age * 12 AS age_in_months
FROM users;
```

### Python SELECT Examples

```python
# Basic query
def get_all_users(db):
    return db.execute("SELECT * FROM users")

# With parameters (ALWAYS use parameterized queries!)
def get_users_by_age(db, min_age: int):
    query = "SELECT * FROM users WHERE age > %s ORDER BY age DESC"
    return db.execute(query, (min_age,))

# Pagination
def get_users_paginated(db, page: int = 1, per_page: int = 20):
    offset = (page - 1) * per_page
    query = """
        SELECT * FROM users 
        ORDER BY created_at DESC
        LIMIT %s OFFSET %s
    """
    return db.execute(query, (per_page, offset))

# SQLAlchemy ORM queries
def get_users_orm(session):
    # All users
    users = session.query(User).all()
    
    # With filter
    adults = session.query(User).filter(User.age >= 18).all()
    
    # Complex filter
    from sqlalchemy import and_, or_
    
    results = session.query(User).filter(
        and_(
            User.age >= 25,
            or_(User.country == 'USA', User.country == 'UK')
        )
    ).order_by(User.name.asc()).limit(10).all()
    
    return results

# Using SQLAlchemy 2.0 style
from sqlalchemy import select

def get_users_sqlalchemy2(session):
    stmt = select(User).where(User.age > 25).order_by(User.name)
    result = session.execute(stmt)
    return result.scalars().all()
```

### Go SELECT Examples

```go
// Get single row
func GetUserByID(db *sqlx.DB, id int) (*User, error) {
    var user User
    query := "SELECT * FROM users WHERE id = $1"
    err := db.Get(&user, query, id)
    if err == sql.ErrNoRows {
        return nil, nil  // Not found
    }
    if err != nil {
        return nil, err
    }
    return &user, nil
}

// Get multiple rows
func GetUsersByAge(db *sqlx.DB, minAge int) ([]User, error) {
    var users []User
    query := "SELECT * FROM users WHERE age > $1 ORDER BY age DESC"
    err := db.Select(&users, query, minAge)
    return users, err
}

// Pagination
func GetUsersPaginated(db *sqlx.DB, page, perPage int) ([]User, int, error) {
    offset := (page - 1) * perPage
    
    // Get total count
    var total int
    err := db.Get(&total, "SELECT COUNT(*) FROM users")
    if err != nil {
        return nil, 0, err
    }
    
    // Get paginated results
    var users []User
    query := `
        SELECT * FROM users 
        ORDER BY created_at DESC
        LIMIT $1 OFFSET $2
    `
    err = db.Select(&users, query, perPage, offset)
    return users, total, err
}

// Dynamic query building
func SearchUsers(db *sqlx.DB, name, email string, minAge, maxAge int) ([]User, error) {
    query := "SELECT * FROM users WHERE 1=1"
    args := []interface{}{}
    argNum := 1
    
    if name != "" {
        query += fmt.Sprintf(" AND name ILIKE $%d", argNum)
        args = append(args, "%"+name+"%")
        argNum++
    }
    
    if email != "" {
        query += fmt.Sprintf(" AND email = $%d", argNum)
        args = append(args, email)
        argNum++
    }
    
    if minAge > 0 {
        query += fmt.Sprintf(" AND age >= $%d", argNum)
        args = append(args, minAge)
        argNum++
    }
    
    if maxAge > 0 {
        query += fmt.Sprintf(" AND age <= $%d", argNum)
        args = append(args, maxAge)
        argNum++
    }
    
    query += " ORDER BY name"
    
    var users []User
    err := db.Select(&users, query, args...)
    return users, err
}
```

## 3.3 UPDATE

```sql
-- Basic UPDATE
UPDATE users SET age = 26 WHERE id = 1;

-- Update multiple columns
UPDATE users 
SET name = 'John Updated', age = 26, updated_at = NOW()
WHERE id = 1;

-- Update with calculation
UPDATE products 
SET price = price * 1.1  -- 10% price increase
WHERE category = 'electronics';

-- Update and return (PostgreSQL)
UPDATE users 
SET age = age + 1 
WHERE id = 1
RETURNING *;

-- Update with subquery
UPDATE orders 
SET status = 'shipped'
WHERE user_id IN (SELECT id FROM users WHERE is_premium = true);

-- ⚠️ DANGER: This updates ALL rows!
UPDATE users SET status = 'active';  -- Missing WHERE clause!
```

### Python UPDATE Examples

```python
def update_user(db, user_id: int, name: str = None, age: int = None):
    updates = []
    params = []
    
    if name:
        updates.append("name = %s")
        params.append(name)
    if age:
        updates.append("age = %s")
        params.append(age)
    
    if not updates:
        return 0
    
    updates.append("updated_at = NOW()")
    params.append(user_id)
    
    query = f"""
        UPDATE users 
        SET {', '.join(updates)}
        WHERE id = %s
    """
    return db.execute(query, tuple(params))

# SQLAlchemy ORM
def update_user_orm(session, user_id: int, **kwargs):
    user = session.query(User).filter(User.id == user_id).first()
    if not user:
        return None
    
    for key, value in kwargs.items():
        if hasattr(user, key):
            setattr(user, key, value)
    
    user.updated_at = datetime.utcnow()
    session.commit()
    return user

# Bulk update
def bulk_update_status(session, user_ids: list, status: str):
    session.query(User).filter(User.id.in_(user_ids)).update(
        {User.status: status, User.updated_at: datetime.utcnow()},
        synchronize_session='fetch'
    )
    session.commit()
```

### Go UPDATE Examples

```go
func UpdateUser(db *sqlx.DB, id int, name string, age int) error {
    query := `
        UPDATE users 
        SET name = $1, age = $2, updated_at = NOW()
        WHERE id = $3
    `
    result, err := db.Exec(query, name, age, id)
    if err != nil {
        return err
    }
    
    rowsAffected, _ := result.RowsAffected()
    if rowsAffected == 0 {
        return errors.New("user not found")
    }
    return nil
}

// Partial update with map
func PartialUpdateUser(db *sqlx.DB, id int, updates map[string]interface{}) error {
    if len(updates) == 0 {
        return nil
    }
    
    setClauses := []string{}
    args := []interface{}{}
    argNum := 1
    
    for column, value := range updates {
        setClauses = append(setClauses, fmt.Sprintf("%s = $%d", column, argNum))
        args = append(args, value)
        argNum++
    }
    
    // Add updated_at
    setClauses = append(setClauses, fmt.Sprintf("updated_at = $%d", argNum))
    args = append(args, time.Now())
    argNum++
    
    // Add WHERE id
    args = append(args, id)
    
    query := fmt.Sprintf(
        "UPDATE users SET %s WHERE id = $%d",
        strings.Join(setClauses, ", "),
        argNum,
    )
    
    _, err := db.Exec(query, args...)
    return err
}
```

## 3.4 DELETE

```sql
-- Basic DELETE
DELETE FROM users WHERE id = 1;

-- Delete with multiple conditions
DELETE FROM users WHERE age < 18 AND status = 'unverified';

-- Delete and return (PostgreSQL)
DELETE FROM users WHERE id = 1 RETURNING *;

-- Delete all matching a subquery
DELETE FROM orders 
WHERE user_id IN (SELECT id FROM users WHERE deleted_at IS NOT NULL);

-- ⚠️ DANGER: Deletes ALL rows!
DELETE FROM users;  -- Missing WHERE clause!

-- Safer: TRUNCATE (faster for deleting all rows)
TRUNCATE TABLE users;  -- Removes all rows, resets ID sequence
```

### Python DELETE Examples

```python
def delete_user(db, user_id: int):
    query = "DELETE FROM users WHERE id = %s RETURNING id"
    result = db.execute(query, (user_id,))
    return len(result) > 0

# Soft delete (recommended)
def soft_delete_user(db, user_id: int):
    query = "UPDATE users SET deleted_at = NOW() WHERE id = %s"
    return db.execute(query, (user_id,))

# SQLAlchemy ORM
def delete_user_orm(session, user_id: int):
    user = session.query(User).filter(User.id == user_id).first()
    if user:
        session.delete(user)
        session.commit()
        return True
    return False

# Bulk delete
def delete_old_users(session, days: int):
    cutoff = datetime.utcnow() - timedelta(days=days)
    deleted_count = session.query(User).filter(
        User.last_login < cutoff,
        User.status == 'inactive'
    ).delete(synchronize_session='fetch')
    session.commit()
    return deleted_count
```

### Go DELETE Examples

```go
func DeleteUser(db *sqlx.DB, id int) error {
    result, err := db.Exec("DELETE FROM users WHERE id = $1", id)
    if err != nil {
        return err
    }
    
    rowsAffected, _ := result.RowsAffected()
    if rowsAffected == 0 {
        return errors.New("user not found")
    }
    return nil
}

// Soft delete
func SoftDeleteUser(db *sqlx.DB, id int) error {
    query := "UPDATE users SET deleted_at = NOW() WHERE id = $1 AND deleted_at IS NULL"
    result, err := db.Exec(query, id)
    if err != nil {
        return err
    }
    
    rowsAffected, _ := result.RowsAffected()
    if rowsAffected == 0 {
        return errors.New("user not found or already deleted")
    }
    return nil
}

// Bulk delete with transaction
func DeleteInactiveUsers(db *sqlx.DB, inactiveDays int) (int64, error) {
    tx, err := db.Beginx()
    if err != nil {
        return 0, err
    }
    defer tx.Rollback()
    
    cutoff := time.Now().AddDate(0, 0, -inactiveDays)
    
    result, err := tx.Exec(`
        DELETE FROM users 
        WHERE last_login < $1 AND status = 'inactive'
    `, cutoff)
    if err != nil {
        return 0, err
    }
    
    rowsAffected, _ := result.RowsAffected()
    
    if err := tx.Commit(); err != nil {
        return 0, err
    }
    
    return rowsAffected, nil
}
```

---

# 4. Advanced Queries

## 4.1 Pattern Matching

```sql
-- LIKE operator (case-sensitive in PostgreSQL)
SELECT * FROM users WHERE name LIKE 'John%';       -- Starts with 'John'
SELECT * FROM users WHERE name LIKE '%son';        -- Ends with 'son'
SELECT * FROM users WHERE name LIKE '%ohn%';       -- Contains 'ohn'
SELECT * FROM users WHERE name LIKE 'J_hn';        -- Single character wildcard

-- ILIKE (case-insensitive, PostgreSQL only)
SELECT * FROM users WHERE name ILIKE 'john%';

-- Regular expressions (PostgreSQL)
SELECT * FROM users WHERE email ~ '^[a-z]+@gmail\.com$';
SELECT * FROM users WHERE name ~* 'john|jane';     -- Case-insensitive

-- Full-text search (PostgreSQL)
SELECT * FROM articles 
WHERE to_tsvector('english', title || ' ' || content) @@ to_tsquery('english', 'python & database');
```

## 4.2 NULL Handling

```sql
-- Check for NULL
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;

-- COALESCE - Return first non-NULL value
SELECT 
    name,
    COALESCE(phone, email, 'No contact') AS contact
FROM users;

-- NULLIF - Return NULL if values are equal
SELECT NULLIF(discount, 0);  -- Returns NULL if discount is 0

-- NULL-safe comparison
SELECT * FROM users 
WHERE phone IS DISTINCT FROM '555-1234';  -- Works with NULLs
```

## 4.3 CASE Expressions

```sql
-- Simple CASE
SELECT 
    name,
    CASE status
        WHEN 'active' THEN 'Active User'
        WHEN 'inactive' THEN 'Inactive User'
        WHEN 'banned' THEN 'Banned'
        ELSE 'Unknown'
    END AS status_label
FROM users;

-- Searched CASE (with conditions)
SELECT 
    name,
    age,
    CASE 
        WHEN age < 18 THEN 'Minor'
        WHEN age BETWEEN 18 AND 24 THEN 'Young Adult'
        WHEN age BETWEEN 25 AND 64 THEN 'Adult'
        ELSE 'Senior'
    END AS age_group
FROM users;

-- CASE in ORDER BY
SELECT * FROM orders
ORDER BY 
    CASE status
        WHEN 'urgent' THEN 1
        WHEN 'pending' THEN 2
        WHEN 'processing' THEN 3
        ELSE 4
    END;


-- CASE in aggregate
SELECT 
    COUNT(CASE WHEN status = 'active' THEN 1 END) AS active_count,
    COUNT(CASE WHEN status = 'inactive' THEN 1 END) AS inactive_count
FROM users;
```

---

# 5. JOINs Deep Dive

## 5.1 Types of JOINs

```sql
-- INNER JOIN - Only matching rows from BOTH tables
SELECT u.name, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- LEFT JOIN - All from LEFT, matching from right
SELECT u.name, o.total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;

-- RIGHT JOIN - All from RIGHT, matching from left
SELECT u.name, o.total
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;

-- FULL OUTER JOIN - All from BOTH tables
SELECT u.name, o.total
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;

-- SELF JOIN - Join table to itself
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

## 5.2 Python JOIN Example

```python
def get_users_with_orders(session):
    from sqlalchemy.orm import joinedload
    return session.query(User).options(joinedload(User.orders)).all()
```

## 5.3 Go JOIN Example

```go
func GetUsersWithOrders(db *sqlx.DB) error {
    query := `
        SELECT u.id, u.name, o.id as order_id, o.total
        FROM users u
        LEFT JOIN orders o ON u.id = o.user_id
    `
    rows, err := db.Queryx(query)
    // Process rows...
    return err
}
```

---

# 6. Aggregations

```sql
SELECT 
    department,
    COUNT(*) AS employee_count,
    AVG(salary) AS avg_salary,
    SUM(salary) AS total_payroll
FROM employees
GROUP BY department
HAVING COUNT(*) > 5
ORDER BY avg_salary DESC;

-- Window functions
SELECT 
    name, salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;
```

---

# 7. Subqueries and CTEs

```sql
-- CTE
WITH active_users AS (
    SELECT * FROM users WHERE status = 'active'
)
SELECT * FROM active_users WHERE age > 25;

-- Subquery
SELECT * FROM users 
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);
```

---

# 8. Indexing

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';
```

---

# 9. Transactions

```python
# Python
def transfer(session, from_id, to_id, amount):
    try:
        session.begin()
        # Debit and Credit
        session.commit()
    except:
        session.rollback()
        raise
```

```go
// Go
func Transfer(db *sqlx.DB, fromID, toID int, amount float64) error {
    tx, _ := db.Beginx()
    defer tx.Rollback()
    // Execute operations
    return tx.Commit()
}
```

---

# 10. Interview Questions

**Q1: Find second highest salary**
```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

**Q2: Find duplicates**
```sql
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;
```

**Q3: Running total**
```sql
SELECT order_date, amount, SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

**Q4: Employees earning more than manager**
```sql
SELECT e.name FROM employees e JOIN employees m ON e.manager_id = m.id WHERE e.salary > m.salary;
```

**Q5: Find consecutive login days**
```sql
WITH login_dates AS (
    SELECT 
        user_id,
        login_date,
        login_date - ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date)::int AS group_id
    FROM user_logins
)
SELECT user_id, COUNT(*) AS consecutive_days
FROM login_dates
GROUP BY user_id, group_id
HAVING COUNT(*) >= 3;  -- At least 3 consecutive days
```

**Q6: Nth highest salary per department**
```sql
WITH ranked AS (
    SELECT 
        department_id,
        employee_name,
        salary,
        DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rank
    FROM employees
)
SELECT * FROM ranked WHERE rank = 3;  -- 3rd highest
```

**Q7: Difference between DELETE, TRUNCATE, and DROP**
```
DELETE:
- Removes specific rows (can use WHERE)
- Can be rolled back
- Triggers fire
- Slower for large data

TRUNCATE:
- Removes ALL rows
- Cannot be rolled back (in most DBs)
- Faster than DELETE
- Resets auto-increment

DROP:
- Removes entire table structure
- Cannot be undone
- Data and schema gone
```

**Q8: What is a deadlock and how to prevent it?**
```
DEADLOCK: Two transactions waiting for each other to release locks

Transaction A: Locks Row 1, wants Row 2
Transaction B: Locks Row 2, wants Row 1
Result: Both wait forever!

PREVENTION:
1. Lock resources in consistent order
2. Keep transactions short
3. Use lower isolation levels when possible
4. Set lock timeouts
```

---

# 11. Coding Challenges

## Challenge 1: Customer Analytics Dashboard

```sql
-- Top 5 customers by total spending with their last order date
WITH customer_stats AS (
    SELECT 
        u.id,
        u.name,
        u.email,
        COUNT(o.id) AS total_orders,
        SUM(o.total) AS total_spent,
        MAX(o.created_at) AS last_order_date
    FROM users u
    LEFT JOIN orders o ON u.id = o.user_id
    GROUP BY u.id, u.name, u.email
)
SELECT 
    name,
    email,
    total_orders,
    ROUND(total_spent::numeric, 2) AS total_spent,
    last_order_date,
    CASE 
        WHEN last_order_date > NOW() - INTERVAL '30 days' THEN 'Active'
        WHEN last_order_date > NOW() - INTERVAL '90 days' THEN 'At Risk'
        ELSE 'Churned'
    END AS customer_status
FROM customer_stats
WHERE total_orders > 0
ORDER BY total_spent DESC
LIMIT 5;
```

### Python Implementation

```python
from sqlalchemy import text

def get_top_customers(session, limit: int = 5):
    query = text("""
        WITH customer_stats AS (
            SELECT 
                u.id, u.name, u.email,
                COUNT(o.id) AS total_orders,
                COALESCE(SUM(o.total), 0) AS total_spent,
                MAX(o.created_at) AS last_order_date
            FROM users u
            LEFT JOIN orders o ON u.id = o.user_id
            GROUP BY u.id, u.name, u.email
        )
        SELECT * FROM customer_stats
        WHERE total_orders > 0
        ORDER BY total_spent DESC
        LIMIT :limit
    """)
    
    result = session.execute(query, {"limit": limit})
    return [dict(row._mapping) for row in result]
```

### Go Implementation

```go
type CustomerStats struct {
    ID            int       `db:"id"`
    Name          string    `db:"name"`
    Email         string    `db:"email"`
    TotalOrders   int       `db:"total_orders"`
    TotalSpent    float64   `db:"total_spent"`
    LastOrderDate time.Time `db:"last_order_date"`
}

func GetTopCustomers(db *sqlx.DB, limit int) ([]CustomerStats, error) {
    query := `
        WITH customer_stats AS (
            SELECT 
                u.id, u.name, u.email,
                COUNT(o.id) AS total_orders,
                COALESCE(SUM(o.total), 0) AS total_spent,
                MAX(o.created_at) AS last_order_date
            FROM users u
            LEFT JOIN orders o ON u.id = o.user_id
            GROUP BY u.id, u.name, u.email
        )
        SELECT * FROM customer_stats
        WHERE total_orders > 0
        ORDER BY total_spent DESC
        LIMIT $1
    `
    
    var customers []CustomerStats
    err := db.Select(&customers, query, limit)
    return customers, err
}
```

## Challenge 2: Product Inventory Report

```sql
-- Products with low stock and their sales velocity
WITH sales_velocity AS (
    SELECT 
        product_id,
        COUNT(*) AS orders_last_30_days,
        SUM(quantity) AS units_sold_30_days
    FROM order_items oi
    JOIN orders o ON oi.order_id = o.id
    WHERE o.created_at >= NOW() - INTERVAL '30 days'
    GROUP BY product_id
)
SELECT 
    p.id,
    p.name,
    p.stock_quantity,
    COALESCE(sv.units_sold_30_days, 0) AS monthly_sales,
    CASE 
        WHEN sv.units_sold_30_days > 0 THEN 
            ROUND(p.stock_quantity::numeric / (sv.units_sold_30_days / 30.0), 1)
        ELSE NULL
    END AS days_of_stock_remaining,
    CASE 
        WHEN p.stock_quantity <= 10 THEN 'Critical'
        WHEN p.stock_quantity <= 50 THEN 'Low'
        ELSE 'OK'
    END AS stock_status
FROM products p
LEFT JOIN sales_velocity sv ON p.id = sv.product_id
WHERE p.stock_quantity <= 50
ORDER BY p.stock_quantity ASC;
```

## Challenge 3: Monthly Revenue Trend

```sql
-- Monthly revenue with month-over-month growth
WITH monthly_revenue AS (
    SELECT 
        DATE_TRUNC('month', created_at) AS month,
        SUM(total) AS revenue
    FROM orders
    WHERE status = 'completed'
    GROUP BY DATE_TRUNC('month', created_at)
)
SELECT 
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_month_revenue,
    ROUND(
        ((revenue - LAG(revenue) OVER (ORDER BY month)) / 
         LAG(revenue) OVER (ORDER BY month) * 100)::numeric, 
        2
    ) AS growth_percentage
FROM monthly_revenue
ORDER BY month DESC
LIMIT 12;
```

---

# 12. Database Design Patterns

## 12.1 Soft Deletes

```sql
-- Add soft delete column
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP NULL;

-- Create index for active records
CREATE INDEX idx_users_active ON users(id) WHERE deleted_at IS NULL;

-- Soft delete query
UPDATE users SET deleted_at = NOW() WHERE id = 1;

-- Query only active users
SELECT * FROM users WHERE deleted_at IS NULL;
```

### Python Soft Delete Mixin

```python
from sqlalchemy import Column, DateTime
from datetime import datetime

class SoftDeleteMixin:
    deleted_at = Column(DateTime, nullable=True)
    
    def soft_delete(self):
        self.deleted_at = datetime.utcnow()
    
    def restore(self):
        self.deleted_at = None
    
    @classmethod
    def active(cls, query):
        return query.filter(cls.deleted_at.is_(None))

# Usage
class User(Base, SoftDeleteMixin):
    __tablename__ = 'users'
    # ... other columns
```

### Go Soft Delete

```go
type SoftDeleteModel struct {
    DeletedAt *time.Time `db:"deleted_at"`
}

func (m *SoftDeleteModel) SoftDelete(db *sqlx.DB, table string, id int) error {
    query := fmt.Sprintf("UPDATE %s SET deleted_at = NOW() WHERE id = $1", table)
    _, err := db.Exec(query, id)
    return err
}

func GetActiveRecords(db *sqlx.DB, dest interface{}, table string) error {
    query := fmt.Sprintf("SELECT * FROM %s WHERE deleted_at IS NULL", table)
    return db.Select(dest, query)
}
```

## 12.2 Audit Logging with Triggers

```sql
-- Create audit table
CREATE TABLE audit_log (
    id SERIAL PRIMARY KEY,
    table_name VARCHAR(100) NOT NULL,
    record_id INTEGER NOT NULL,
    action VARCHAR(20) NOT NULL,
    old_data JSONB,
    new_data JSONB,
    user_id INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create trigger function
CREATE OR REPLACE FUNCTION audit_trigger_func()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, record_id, action, new_data)
        VALUES (TG_TABLE_NAME, NEW.id, 'INSERT', row_to_json(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, record_id, action, old_data, new_data)
        VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', row_to_json(OLD), row_to_json(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, record_id, action, old_data)
        VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', row_to_json(OLD));
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Apply to table
CREATE TRIGGER users_audit_trigger
AFTER INSERT OR UPDATE OR DELETE ON users
FOR EACH ROW EXECUTE FUNCTION audit_trigger_func();
```

## 12.3 Full-Text Search

```sql
-- Add tsvector column
ALTER TABLE articles ADD COLUMN search_vector tsvector;

-- Create GIN index
CREATE INDEX idx_articles_search ON articles USING GIN(search_vector);

-- Update search vector on insert/update
CREATE OR REPLACE FUNCTION update_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector := 
        setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.content, '')), 'B');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER articles_search_trigger
BEFORE INSERT OR UPDATE ON articles
FOR EACH ROW EXECUTE FUNCTION update_search_vector();

-- Search query
SELECT id, title, 
    ts_rank(search_vector, query) AS rank
FROM articles, 
    to_tsquery('english', 'python & database') AS query
WHERE search_vector @@ query
ORDER BY rank DESC
LIMIT 10;
```

---

# 13. Performance Optimization Cheatsheet

## 13.1 Query Optimization Tips

```sql
-- ❌ BAD: SELECT *
SELECT * FROM users;

-- ✅ GOOD: Select only needed columns
SELECT id, name, email FROM users;

-- ❌ BAD: OFFSET pagination (slow for large offsets)
SELECT * FROM products LIMIT 20 OFFSET 10000;

-- ✅ GOOD: Keyset pagination
SELECT * FROM products WHERE id > 10000 ORDER BY id LIMIT 20;

-- ❌ BAD: Functions on indexed columns
SELECT * FROM users WHERE YEAR(created_at) = 2024;

-- ✅ GOOD: Range query
SELECT * FROM users WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';

-- ❌ BAD: OR conditions on different columns
SELECT * FROM users WHERE email = 'a@b.com' OR name = 'John';

-- ✅ BETTER: UNION (can use indexes)
SELECT * FROM users WHERE email = 'a@b.com'
UNION
SELECT * FROM users WHERE name = 'John';
```

## 13.2 Index Strategy

```sql
-- Index for equality + range queries (order matters!)
CREATE INDEX idx_orders_status_date ON orders(status, created_at);

-- Partial index for common filters
CREATE INDEX idx_active_users ON users(email) WHERE status = 'active';

-- Covering index (includes all needed columns)
CREATE INDEX idx_orders_covering ON orders(user_id) INCLUDE (total, status);

-- Check unused indexes
SELECT indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND indexrelname NOT LIKE 'pg_%';
```

---

# 14. Quick Reference Card

## SQL Syntax Reference

```sql
-- CREATE TABLE
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);

-- ALTER TABLE
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users DROP COLUMN phone;
ALTER TABLE users RENAME COLUMN name TO full_name;

-- CREATE INDEX
CREATE INDEX idx_name ON table(column);
CREATE UNIQUE INDEX idx_unique ON table(column);
DROP INDEX idx_name;

-- FOREIGN KEY
ALTER TABLE orders 
ADD CONSTRAINT fk_user 
FOREIGN KEY (user_id) REFERENCES users(id);
```

## Common Patterns

```sql
-- UPSERT (Insert or Update)
INSERT INTO users (email, name) VALUES ('a@b.com', 'John')
ON CONFLICT (email) 
DO UPDATE SET name = EXCLUDED.name, updated_at = NOW();

-- RETURNING clause
INSERT INTO users (email) VALUES ('a@b.com') RETURNING id;
UPDATE users SET name = 'John' WHERE id = 1 RETURNING *;
DELETE FROM users WHERE id = 1 RETURNING *;

-- Generate series (for date ranges)
SELECT generate_series('2024-01-01'::date, '2024-01-31', '1 day'::interval) AS date;

-- JSON operations
SELECT data->>'name' FROM users;  -- Get as text
SELECT data->'address'->'city' FROM users;  -- Nested access
SELECT * FROM users WHERE data @> '{"active": true}';  -- Contains
```

---

**🎉 Complete SQL Study Guide for Python & Go Developers**

**Topics Covered:**
- SQL Fundamentals & Data Types
- Database Setup (Python: psycopg2, SQLAlchemy | Go: database/sql, sqlx)
- Complete CRUD Operations with parameterized queries
- Pattern Matching, NULL handling, CASE expressions
- All JOIN types with practical examples
- Aggregations & Window Functions
- Subqueries & CTEs (including recursive)
- Indexing strategies & EXPLAIN ANALYZE
- Transactions & ACID with Python/Go examples
- Database Design Patterns (Soft Deletes, Audit Logs, Full-Text Search)
- Performance Optimization techniques
- 10+ Interview Questions with solutions
- 5+ Real-world Coding Challenges
- Quick Reference Card

**Good luck with your Python and Go interviews! 🚀**

---

# 15. Database Migrations

## 15.1 What are Migrations?

```
MIGRATIONS = Version control for your database schema

Just like Git tracks code changes, migrations track database changes.
Each migration file contains:
- UP: Changes to apply (add column, create table)
- DOWN: How to undo those changes (drop column, drop table)

Benefits:
- Team sync (everyone has same schema)
- Deployment consistency
- Rollback capability
- Change history/audit trail
```

## 15.2 Python Migrations with Alembic

```python
# Install: pip install alembic

# Initialize Alembic
# alembic init migrations

# alembic.ini - configure database URL
# sqlalchemy.url = postgresql://user:pass@localhost/mydb

# Create migration
# alembic revision --autogenerate -m "add users table"

# migrations/versions/001_add_users_table.py
"""add users table

Revision ID: 001
Create Date: 2024-01-15
"""
from alembic import op
import sqlalchemy as sa

revision = '001'
down_revision = None

def upgrade():
    op.create_table(
        'users',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('email', sa.String(255), nullable=False, unique=True),
        sa.Column('name', sa.String(100)),
        sa.Column('created_at', sa.DateTime(), server_default=sa.func.now()),
    )
    op.create_index('idx_users_email', 'users', ['email'])

def downgrade():
    op.drop_index('idx_users_email')
    op.drop_table('users')

# Run migrations
# alembic upgrade head    # Apply all migrations
# alembic downgrade -1    # Rollback last migration
# alembic history         # Show migration history
```

## 15.3 Go Migrations with golang-migrate

```go
// Install: go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest

// Create migration files
// migrate create -ext sql -dir migrations -seq add_users_table

// migrations/000001_add_users_table.up.sql
/*
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
*/

// migrations/000001_add_users_table.down.sql
/*
DROP INDEX IF EXISTS idx_users_email;
DROP TABLE IF EXISTS users;
*/

// Run migrations programmatically
package main

import (
    "database/sql"
    "log"
    
    "github.com/golang-migrate/migrate/v4"
    "github.com/golang-migrate/migrate/v4/database/postgres"
    _ "github.com/golang-migrate/migrate/v4/source/file"
)

func RunMigrations(db *sql.DB) error {
    driver, err := postgres.WithInstance(db, &postgres.Config{})
    if err != nil {
        return err
    }
    
    m, err := migrate.NewWithDatabaseInstance(
        "file://migrations",
        "postgres", 
        driver,
    )
    if err != nil {
        return err
    }
    
    if err := m.Up(); err != nil && err != migrate.ErrNoChange {
        return err
    }
    
    log.Println("Migrations completed successfully")
    return nil
}

// CLI commands:
// migrate -path migrations -database "postgres://user:pass@localhost/db?sslmode=disable" up
// migrate -path migrations -database "..." down 1
// migrate -path migrations -database "..." version
```

---

# 16. Connection Pooling Best Practices

## 16.1 Why Connection Pooling Matters

```
WITHOUT POOLING:
Request 1 → Create Connection → Query → Close Connection
Request 2 → Create Connection → Query → Close Connection
...
Each connection costs 50-100ms to establish!

WITH POOLING:
Application Start → Create 10 Connections (pool)
Request 1 → Borrow Connection → Query → Return to Pool
Request 2 → Borrow Connection → Query → Return to Pool
...
Connections are reused, no overhead!
```

## 16.2 Python Connection Pool

```python
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

# SQLAlchemy with connection pool settings
engine = create_engine(
    "postgresql://user:pass@localhost/mydb",
    
    # Pool settings
    poolclass=QueuePool,
    pool_size=10,           # Number of permanent connections
    max_overflow=20,        # Extra connections if pool is full
    pool_timeout=30,        # Seconds to wait for available connection
    pool_recycle=1800,      # Recycle connections after 30 minutes
    pool_pre_ping=True,     # Test connections before using
    
    # Echo SQL for debugging (disable in production)
    echo=False,
)

# Context manager for connection handling
from contextlib import contextmanager

@contextmanager
def get_connection():
    conn = engine.connect()
    try:
        yield conn
    finally:
        conn.close()  # Returns to pool, doesn't actually close

# Usage
with get_connection() as conn:
    result = conn.execute(text("SELECT * FROM users"))
    users = result.fetchall()

# Check pool status
print(f"Pool size: {engine.pool.size()}")
print(f"Checked out: {engine.pool.checkedout()}")
```

## 16.3 Go Connection Pool

```go
package database

import (
    "database/sql"
    "time"
    
    _ "github.com/lib/pq"
)

type DBConfig struct {
    DSN             string
    MaxOpenConns    int
    MaxIdleConns    int
    ConnMaxLifetime time.Duration
    ConnMaxIdleTime time.Duration
}

func NewDB(cfg DBConfig) (*sql.DB, error) {
    db, err := sql.Open("postgres", cfg.DSN)
    if err != nil {
        return nil, err
    }
    
    // Configure the connection pool
    db.SetMaxOpenConns(cfg.MaxOpenConns)       // Max total connections
    db.SetMaxIdleConns(cfg.MaxIdleConns)       // Max idle connections
    db.SetConnMaxLifetime(cfg.ConnMaxLifetime) // Max connection age
    db.SetConnMaxIdleTime(cfg.ConnMaxIdleTime) // Max idle time
    
    // Verify connection
    if err := db.Ping(); err != nil {
        return nil, err
    }
    
    return db, nil
}

// Usage
func main() {
    db, err := NewDB(DBConfig{
        DSN:             "postgres://user:pass@localhost/mydb?sslmode=disable",
        MaxOpenConns:    25,
        MaxIdleConns:    5,
        ConnMaxLifetime: 5 * time.Minute,
        ConnMaxIdleTime: 1 * time.Minute,
    })
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()
    
    // Check pool stats
    stats := db.Stats()
    fmt.Printf("Open connections: %d\n", stats.OpenConnections)
    fmt.Printf("In use: %d\n", stats.InUse)
    fmt.Printf("Idle: %d\n", stats.Idle)
}
```

---

# 17. Prepared Statements

## 17.1 What are Prepared Statements?

```
PREPARED STATEMENT = Pre-compiled SQL query that can be reused

Benefits:
1. SECURITY: Prevents SQL injection
2. PERFORMANCE: Query is parsed once, executed many times
3. TYPE SAFETY: Parameters are type-checked

How it works:
1. PREPARE: Parse and compile query with placeholders
2. EXECUTE: Run with actual values (can repeat)
3. DEALLOCATE: Free resources (optional)
```

## 17.2 Python Prepared Statements

```python
# psycopg2 - Uses %s placeholders
def get_user_by_email(db, email: str):
    # NEVER do this (SQL injection vulnerability!)
    # query = f"SELECT * FROM users WHERE email = '{email}'"
    
    # ALWAYS use parameterized queries
    query = "SELECT * FROM users WHERE email = %s"
    db.cursor.execute(query, (email,))
    return db.cursor.fetchone()

# SQLAlchemy - Uses :name placeholders
from sqlalchemy import text

def get_user_by_email_sa(session, email: str):
    query = text("SELECT * FROM users WHERE email = :email")
    result = session.execute(query, {"email": email})
    return result.fetchone()

# Batch operations with executemany
def bulk_insert_users(db, users: list):
    query = "INSERT INTO users (name, email) VALUES (%s, %s)"
    data = [(u['name'], u['email']) for u in users]
    db.cursor.executemany(query, data)
    db.connection.commit()
```

## 17.3 Go Prepared Statements

```go
// Standard database/sql - Uses $1, $2, ... (PostgreSQL)
func GetUserByEmail(db *sql.DB, email string) (*User, error) {
    // NEVER do string concatenation!
    // query := "SELECT * FROM users WHERE email = '" + email + "'"
    
    // ALWAYS use placeholders
    query := "SELECT id, name, email FROM users WHERE email = $1"
    
    var user User
    err := db.QueryRow(query, email).Scan(&user.ID, &user.Name, &user.Email)
    if err == sql.ErrNoRows {
        return nil, nil
    }
    return &user, err
}

// Explicitly prepared statement (for repeated queries)
func PreparedQueries(db *sql.DB) error {
    // Prepare once
    stmt, err := db.Prepare("SELECT * FROM users WHERE id = $1")
    if err != nil {
        return err
    }
    defer stmt.Close()
    
    // Execute many times
    for _, id := range []int{1, 2, 3, 4, 5} {
        var user User
        err := stmt.QueryRow(id).Scan(&user.ID, &user.Name, &user.Email)
        if err != nil {
            continue
        }
        fmt.Println(user.Name)
    }
    
    return nil
}

// Named parameters with sqlx
func GetUserByEmailSqlx(db *sqlx.DB, email string) (*User, error) {
    query := `SELECT * FROM users WHERE email = :email`
    
    var user User
    rows, err := db.NamedQuery(query, map[string]interface{}{
        "email": email,
    })
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    if rows.Next() {
        err = rows.StructScan(&user)
        return &user, err
    }
    return nil, nil
}
```

---

# 18. More Interview Questions

## 18.1 SQL Theory Questions

**Q9: What is database normalization?**
```
Normalization = Organizing data to reduce redundancy

1NF: Each cell contains single value, each row is unique
2NF: 1NF + No partial dependencies on composite key
3NF: 2NF + No transitive dependencies

Example of denormalized data:
| OrderID | Customer | CustomerPhone | Product |
| 1       | John     | 555-1234      | Widget  |
| 2       | John     | 555-1234      | Gadget  |

Problem: John's phone is duplicated. If it changes, update many rows!

Normalized:
Customers: | ID | Name | Phone    |
           | 1  | John | 555-1234 |

Orders:    | ID | CustomerID | Product |
           | 1  | 1          | Widget  |
           | 2  | 1          | Gadget  |
```

**Q10: Explain isolation levels**
```
READ UNCOMMITTED: Can read uncommitted changes (dirty reads)
READ COMMITTED: Only read committed data (default in PostgreSQL)
REPEATABLE READ: Same query returns same results within transaction
SERIALIZABLE: Full isolation, transactions appear sequential

Higher isolation = More consistency, Less concurrency
Lower isolation = Less consistency, More concurrency
```

**Q11: What is a covering index?**
```
COVERING INDEX = Index that contains ALL columns needed by a query

Regular index:
CREATE INDEX idx_users_email ON users(email);
SELECT name, age FROM users WHERE email = 'a@b.com';
-- Index lookup → Table lookup (to get name, age)

Covering index:
CREATE INDEX idx_users_email ON users(email) INCLUDE (name, age);
SELECT name, age FROM users WHERE email = 'a@b.com';
-- Index-only scan (no table lookup needed!)
```

**Q12: How would you optimize a slow query?**
```
1. EXPLAIN ANALYZE the query
2. Check for missing indexes
3. Look for full table scans (Seq Scan)
4. Check JOIN order and types
5. Verify WHERE conditions use indexes
6. Consider query rewriting
7. Check for N+1 query patterns
8. Analyze data distribution (statistics)
9. Consider partitioning for large tables
10. Review memory/work_mem settings
```

## 18.2 Practical SQL Questions

**Q13: Write a query to find gaps in sequence**
```sql
SELECT t1.id + 1 AS gap_start, 
       MIN(t2.id) - 1 AS gap_end
FROM orders t1
LEFT JOIN orders t2 ON t2.id > t1.id
WHERE NOT EXISTS (
    SELECT 1 FROM orders WHERE id = t1.id + 1
)
AND t2.id IS NOT NULL
GROUP BY t1.id;
```

**Q14: Pivot table (rows to columns)**
```sql
SELECT 
    product_id,
    SUM(CASE WHEN month = 'Jan' THEN sales ELSE 0 END) AS jan_sales,
    SUM(CASE WHEN month = 'Feb' THEN sales ELSE 0 END) AS feb_sales,
    SUM(CASE WHEN month = 'Mar' THEN sales ELSE 0 END) AS mar_sales
FROM monthly_sales
GROUP BY product_id;
```

**Q15: Find overlapping date ranges**
```sql
SELECT a.id, b.id
FROM bookings a
JOIN bookings b ON a.id < b.id
WHERE a.start_date <= b.end_date 
  AND a.end_date >= b.start_date
  AND a.room_id = b.room_id;
```

---

# 19. ORM Comparison: Python vs Go

## 19.1 SQLAlchemy (Python)

```python
from sqlalchemy import Column, Integer, String, ForeignKey, relationship
from sqlalchemy.orm import declarative_base, Session

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100))
    email = Column(String(255), unique=True)
    
    # Relationship
    posts = relationship("Post", back_populates="author")

class Post(Base):
    __tablename__ = 'posts'
    
    id = Column(Integer, primary_key=True)
    title = Column(String(255))
    user_id = Column(Integer, ForeignKey('users.id'))
    
    author = relationship("User", back_populates="posts")

# Create
user = User(name="John", email="john@example.com")
session.add(user)
session.commit()

# Read with eager loading
users = session.query(User).options(joinedload(User.posts)).all()

# Update
user.name = "John Updated"
session.commit()

# Delete
session.delete(user)
session.commit()
```

## 19.2 GORM (Go)

```go
import (
    "gorm.io/gorm"
    "gorm.io/driver/postgres"
)

type User struct {
    gorm.Model
    Name  string
    Email string `gorm:"uniqueIndex"`
    Posts []Post `gorm:"foreignKey:UserID"`
}

type Post struct {
    gorm.Model
    Title  string
    UserID uint
    Author User `gorm:"foreignKey:UserID"`
}

// Connect
dsn := "host=localhost user=postgres password=pass dbname=mydb"
db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})

// Auto migrate
db.AutoMigrate(&User{}, &Post{})

// Create
user := User{Name: "John", Email: "john@example.com"}
db.Create(&user)

// Read with preload
var users []User
db.Preload("Posts").Find(&users)

// Update
db.Model(&user).Updates(User{Name: "John Updated"})

// Delete
db.Delete(&user)
```

## 19.3 Comparison Table

```
Feature              | SQLAlchemy (Python)      | GORM (Go)
---------------------|--------------------------|------------------
Query Builder        | Powerful, flexible       | Good, simpler
Raw SQL Support      | Excellent                | Good
Migrations           | Alembic (separate)       | Built-in AutoMigrate
Relationships        | Comprehensive            | Good
Lazy Loading         | Yes                      | No (use Preload)
Connection Pool      | Built-in                 | Built-in
Learning Curve       | Steeper                  | Moderate
Type Safety          | Runtime checks           | Compile-time
```

---

**🎉 Complete SQL Study Guide - Final Summary**

**Total Topics Covered (1500+ lines):**
- SQL Fundamentals & Data Types
- Database Setup (Python & Go)
- CRUD Operations
- Pattern Matching & CASE
- JOINs (all types)
- Aggregations & Window Functions
- CTEs & Subqueries
- Indexing & Performance
- Transactions & ACID
- Database Design Patterns
- Migrations (Alembic & golang-migrate)
- Connection Pooling
- Prepared Statements
- 15+ Interview Questions
- 5+ Coding Challenges
- ORM Comparison
- Quick Reference

**You're now ready for SQL interviews in both Python AND Go! 🚀**

---

# 20. PostgreSQL vs MySQL Comparison

## 20.1 Feature Comparison

```
Feature              | PostgreSQL           | MySQL
---------------------|----------------------|---------------------
ACID Compliance      | Full                 | Full (InnoDB)
JSON Support         | Excellent (JSONB)    | Good (JSON)
Full-Text Search     | Built-in             | Built-in (basic)
Window Functions     | Excellent            | Good (MySQL 8+)
CTEs                 | Excellent            | Good (MySQL 8+)
Partitioning         | Declarative          | Range/List/Hash
Replication          | Streaming            | Binary log
Extensions           | Extensive (PostGIS)  | Limited
Default Port         | 5432                 | 3306
License              | PostgreSQL License   | GPL/Commercial
```

## 20.2 Syntax Differences

```sql
-- AUTO INCREMENT
-- PostgreSQL
CREATE TABLE users (
    id SERIAL PRIMARY KEY,        -- or BIGSERIAL for bigint
    name VARCHAR(100)
);
-- Or with IDENTITY (SQL standard)
CREATE TABLE users (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100)
);

-- MySQL
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

-- STRING CONCATENATION
-- PostgreSQL
SELECT first_name || ' ' || last_name AS full_name FROM users;

-- MySQL
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM users;

-- LIMIT WITH OFFSET
-- PostgreSQL (Standard SQL)
SELECT * FROM users LIMIT 10 OFFSET 20;

-- MySQL (same, but also supports:)
SELECT * FROM users LIMIT 20, 10;  -- offset, limit

-- UPSERT
-- PostgreSQL
INSERT INTO users (email, name) VALUES ('a@b.com', 'John')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;

-- MySQL
INSERT INTO users (email, name) VALUES ('a@b.com', 'John')
ON DUPLICATE KEY UPDATE name = VALUES(name);

-- BOOLEAN
-- PostgreSQL: Native BOOLEAN type
SELECT * FROM users WHERE is_active = true;

-- MySQL: TINYINT(1) for boolean
SELECT * FROM users WHERE is_active = 1;

-- CASE SENSITIVITY
-- PostgreSQL: Case-sensitive by default
SELECT * FROM users WHERE name = 'John';  -- Won't match 'JOHN'
SELECT * FROM users WHERE name ILIKE 'john';  -- Case-insensitive

-- MySQL: Case-insensitive by default (depends on collation)
SELECT * FROM users WHERE name = 'John';  -- Matches 'JOHN'
SELECT * FROM users WHERE BINARY name = 'John';  -- Case-sensitive
```

## 20.3 When to Choose Which

```
CHOOSE POSTGRESQL WHEN:
- Complex queries and analytics
- Geographic data (PostGIS)
- JSON document storage
- Strict data integrity needed
- Advanced features (window functions, CTEs)
- Open source requirement

CHOOSE MYSQL WHEN:
- Simple CRUD applications
- Web applications (LAMP stack)
- Read-heavy workloads
- Familiarity/team expertise
- WordPress, Drupal, etc.
- Commercial support needed (Oracle)
```

---

# 21. Table Partitioning

## 21.1 What is Partitioning?

```
PARTITIONING = Splitting a large table into smaller pieces

Benefits:
- Faster queries (scan only relevant partitions)
- Easier maintenance (drop old partitions)
- Parallel processing
- Better vacuuming/indexing

Types:
1. RANGE: By date ranges, numeric ranges
2. LIST: By specific values (country, category)
3. HASH: Distribute evenly across partitions
```

## 21.2 PostgreSQL Partitioning

```sql
-- Create partitioned table
CREATE TABLE orders (
    id SERIAL,
    customer_id INT,
    order_date DATE NOT NULL,
    total DECIMAL(10,2),
    PRIMARY KEY (id, order_date)
) PARTITION BY RANGE (order_date);

-- Create partitions
CREATE TABLE orders_2024_q1 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE orders_2024_q2 PARTITION OF orders
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

CREATE TABLE orders_2024_q3 PARTITION OF orders
    FOR VALUES FROM ('2024-07-01') TO ('2024-10-01');

CREATE TABLE orders_2024_q4 PARTITION OF orders
    FOR VALUES FROM ('2024-10-01') TO ('2025-01-01');

-- Queries automatically use correct partition
SELECT * FROM orders WHERE order_date = '2024-05-15';
-- PostgreSQL only scans orders_2024_q2!

-- Drop old partition (fast way to delete old data)
DROP TABLE orders_2024_q1;

-- Detach partition (keep data but remove from main table)
ALTER TABLE orders DETACH PARTITION orders_2024_q1;
```

## 21.3 Partition Management in Python

```python
from datetime import datetime, timedelta
from sqlalchemy import text

def create_monthly_partitions(engine, table_name: str, months_ahead: int = 3):
    """Create partitions for upcoming months"""
    today = datetime.now()
    
    for i in range(months_ahead):
        start_date = (today + timedelta(days=30*i)).replace(day=1)
        end_date = (start_date + timedelta(days=32)).replace(day=1)
        
        partition_name = f"{table_name}_{start_date.strftime('%Y_%m')}"
        
        query = text(f"""
            CREATE TABLE IF NOT EXISTS {partition_name} 
            PARTITION OF {table_name}
            FOR VALUES FROM ('{start_date.strftime('%Y-%m-%d')}') 
            TO ('{end_date.strftime('%Y-%m-%d')}')
        """)
        
        with engine.connect() as conn:
            try:
                conn.execute(query)
                conn.commit()
                print(f"Created partition: {partition_name}")
            except Exception as e:
                print(f"Partition exists or error: {e}")

def drop_old_partitions(engine, table_name: str, keep_months: int = 12):
    """Drop partitions older than keep_months"""
    cutoff = datetime.now() - timedelta(days=30*keep_months)
    
    query = text("""
        SELECT tablename FROM pg_tables 
        WHERE tablename LIKE :pattern
    """)
    
    with engine.connect() as conn:
        result = conn.execute(query, {"pattern": f"{table_name}_%"})
        
        for row in result:
            partition_name = row[0]
            # Parse date from partition name
            try:
                partition_date = datetime.strptime(
                    partition_name.split('_')[-2] + '_' + partition_name.split('_')[-1],
                    '%Y_%m'
                )
                if partition_date < cutoff:
                    conn.execute(text(f"DROP TABLE {partition_name}"))
                    print(f"Dropped partition: {partition_name}")
            except:
                continue
        
        conn.commit()
```

## 21.4 Partition Management in Go

```go
package database

import (
    "fmt"
    "time"
    
    "github.com/jmoiron/sqlx"
)

func CreateMonthlyPartitions(db *sqlx.DB, tableName string, monthsAhead int) error {
    now := time.Now()
    
    for i := 0; i < monthsAhead; i++ {
        startDate := time.Date(now.Year(), now.Month()+time.Month(i), 1, 0, 0, 0, 0, time.UTC)
        endDate := startDate.AddDate(0, 1, 0)
        
        partitionName := fmt.Sprintf("%s_%s", tableName, startDate.Format("2006_01"))
        
        query := fmt.Sprintf(`
            CREATE TABLE IF NOT EXISTS %s 
            PARTITION OF %s
            FOR VALUES FROM ('%s') TO ('%s')
        `, partitionName, tableName, 
           startDate.Format("2006-01-02"), 
           endDate.Format("2006-01-02"))
        
        _, err := db.Exec(query)
        if err != nil {
            // Partition might already exist
            continue
        }
        fmt.Printf("Created partition: %s\n", partitionName)
    }
    
    return nil
}

func DropOldPartitions(db *sqlx.DB, tableName string, keepMonths int) error {
    cutoff := time.Now().AddDate(0, -keepMonths, 0)
    
    query := `
        SELECT tablename FROM pg_tables 
        WHERE tablename LIKE $1
    `
    
    var partitions []string
    err := db.Select(&partitions, query, tableName+"_%")
    if err != nil {
        return err
    }
    
    for _, partition := range partitions {
        // Parse date from partition name (e.g., orders_2024_01)
        dateStr := partition[len(tableName)+1:]
        partitionDate, err := time.Parse("2006_01", dateStr)
        if err != nil {
            continue
        }
        
        if partitionDate.Before(cutoff) {
            _, err := db.Exec(fmt.Sprintf("DROP TABLE %s", partition))
            if err != nil {
                return err
            }
            fmt.Printf("Dropped partition: %s\n", partition)
        }
    }
    
    return nil
}
```

---

# 22. Database Security

## 22.1 SQL Injection Prevention

```python
# ❌ VULNERABLE - Never do this!
def bad_query(email):
    query = f"SELECT * FROM users WHERE email = '{email}'"
    # Attacker inputs: ' OR '1'='1
    # Results in: SELECT * FROM users WHERE email = '' OR '1'='1'
    # Returns ALL users!

# ✅ SAFE - Always use parameterized queries
def safe_query(db, email):
    query = "SELECT * FROM users WHERE email = %s"
    db.execute(query, (email,))
```

```go
// ❌ VULNERABLE
func badQuery(db *sql.DB, email string) {
    query := "SELECT * FROM users WHERE email = '" + email + "'"
    db.Query(query)  // NEVER!
}

// ✅ SAFE
func safeQuery(db *sql.DB, email string) {
    query := "SELECT * FROM users WHERE email = $1"
    db.Query(query, email)  // Always use placeholders
}
```

## 22.2 Role-Based Access Control

```sql
-- Create roles
CREATE ROLE app_read;
CREATE ROLE app_write;
CREATE ROLE app_admin;

-- Grant permissions
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_read;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_write;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO app_admin;

-- Create users with roles
CREATE USER app_reader WITH PASSWORD 'read_password';
GRANT app_read TO app_reader;

CREATE USER app_writer WITH PASSWORD 'write_password';
GRANT app_write TO app_writer;

-- Row-Level Security (RLS)
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own orders
CREATE POLICY user_orders ON orders
    FOR ALL
    USING (user_id = current_setting('app.current_user_id')::INT);

-- In application, set user context
SET app.current_user_id = '123';
SELECT * FROM orders;  -- Only shows user 123's orders
```

## 22.3 Encryption

```sql
-- Encrypt sensitive data
-- PostgreSQL with pgcrypto extension
CREATE EXTENSION pgcrypto;

-- Encrypt on insert
INSERT INTO users (email, ssn_encrypted)
VALUES (
    'john@example.com',
    pgp_sym_encrypt('123-45-6789', 'encryption_key')
);

-- Decrypt on select
SELECT 
    email,
    pgp_sym_decrypt(ssn_encrypted::bytea, 'encryption_key') AS ssn
FROM users;

-- Hash passwords (never store plain text!)
INSERT INTO users (email, password_hash)
VALUES (
    'john@example.com',
    crypt('user_password', gen_salt('bf'))  -- bcrypt
);

-- Verify password
SELECT * FROM users
WHERE email = 'john@example.com'
AND password_hash = crypt('user_password', password_hash);
```

---

# 23. Real-World Query Examples

## 23.1 E-Commerce Queries

```sql
-- Find best-selling products this month
SELECT 
    p.id,
    p.name,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.quantity * oi.price) AS revenue
FROM products p
JOIN order_items oi ON p.id = oi.product_id
JOIN orders o ON oi.order_id = o.id
WHERE o.created_at >= DATE_TRUNC('month', CURRENT_DATE)
AND o.status = 'completed'
GROUP BY p.id, p.name
ORDER BY revenue DESC
LIMIT 10;

-- Customer lifetime value (CLV)
SELECT 
    u.id,
    u.email,
    COUNT(DISTINCT o.id) AS total_orders,
    SUM(o.total) AS lifetime_value,
    AVG(o.total) AS avg_order_value,
    MIN(o.created_at) AS first_order,
    MAX(o.created_at) AS last_order,
    EXTRACT(DAYS FROM MAX(o.created_at) - MIN(o.created_at)) AS customer_tenure_days
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed'
GROUP BY u.id, u.email
HAVING COUNT(o.id) > 0
ORDER BY lifetime_value DESC;

-- Shopping cart abandonment analysis
SELECT 
    DATE(created_at) AS date,
    COUNT(*) AS carts_created,
    COUNT(CASE WHEN converted_at IS NOT NULL THEN 1 END) AS converted,
    ROUND(
        COUNT(CASE WHEN converted_at IS NOT NULL THEN 1 END)::DECIMAL / 
        COUNT(*)::DECIMAL * 100, 2
    ) AS conversion_rate
FROM shopping_carts
WHERE created_at >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

## 23.2 Analytics Queries

```sql
-- Daily Active Users (DAU)
SELECT 
    DATE(event_time) AS date,
    COUNT(DISTINCT user_id) AS dau
FROM user_events
WHERE event_time >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY DATE(event_time)
ORDER BY date;

-- Cohort Retention Analysis
WITH cohorts AS (
    SELECT 
        user_id,
        DATE_TRUNC('month', MIN(created_at)) AS cohort_month
    FROM orders
    GROUP BY user_id
),
user_activities AS (
    SELECT 
        c.cohort_month,
        DATE_TRUNC('month', o.created_at) AS activity_month,
        COUNT(DISTINCT o.user_id) AS users
    FROM cohorts c
    JOIN orders o ON c.user_id = o.user_id
    GROUP BY c.cohort_month, DATE_TRUNC('month', o.created_at)
)
SELECT 
    cohort_month,
    activity_month,
    users,
    EXTRACT(MONTH FROM activity_month - cohort_month) AS months_since_signup
FROM user_activities
ORDER BY cohort_month, activity_month;

-- Funnel Analysis
WITH funnel AS (
    SELECT 
        COUNT(DISTINCT CASE WHEN event = 'page_view' THEN user_id END) AS views,
        COUNT(DISTINCT CASE WHEN event = 'add_to_cart' THEN user_id END) AS add_to_cart,
        COUNT(DISTINCT CASE WHEN event = 'checkout_start' THEN user_id END) AS checkout,
        COUNT(DISTINCT CASE WHEN event = 'purchase' THEN user_id END) AS purchase
    FROM user_events
    WHERE event_time >= CURRENT_DATE - INTERVAL '7 days'
)
SELECT 
    views,
    add_to_cart,
    ROUND(add_to_cart::DECIMAL / views * 100, 2) AS view_to_cart_rate,
    checkout,
    ROUND(checkout::DECIMAL / add_to_cart * 100, 2) AS cart_to_checkout_rate,
    purchase,
    ROUND(purchase::DECIMAL / checkout * 100, 2) AS checkout_to_purchase_rate,
    ROUND(purchase::DECIMAL / views * 100, 2) AS overall_conversion_rate
FROM funnel;
```

---

# 24. Bonus: Common Mistakes to Avoid

```sql
-- ❌ MISTAKE 1: SELECT * in production
SELECT * FROM large_table;  -- Fetches unnecessary columns

-- ✅ FIX: Select only needed columns
SELECT id, name, email FROM users;

-- ❌ MISTAKE 2: Not using indexes
SELECT * FROM orders WHERE status = 'pending';  -- Full table scan

-- ✅ FIX: Add index on frequently filtered columns
CREATE INDEX idx_orders_status ON orders(status);

-- ❌ MISTAKE 3: N+1 queries
for user in users:
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user.id)

-- ✅ FIX: Use JOINs or batch queries
SELECT u.*, o.* FROM users u LEFT JOIN orders o ON u.id = o.user_id;

-- ❌ MISTAKE 4: No transaction for related changes
INSERT INTO orders (user_id, total) VALUES (1, 100);
INSERT INTO order_items (order_id, product_id) VALUES (LAST_ID, 5);
-- If second query fails, order exists without items!

-- ✅ FIX: Use transactions
BEGIN;
INSERT INTO orders (user_id, total) VALUES (1, 100) RETURNING id;
INSERT INTO order_items (order_id, product_id) VALUES (:order_id, 5);
COMMIT;

-- ❌ MISTAKE 5: Storing computed values that can change
ALTER TABLE users ADD COLUMN order_count INT;
-- Now you have to update this every time an order is placed!

-- ✅ FIX: Compute when needed or use materialized views
SELECT user_id, COUNT(*) as order_count FROM orders GROUP BY user_id;

-- ❌ MISTAKE 6: Not handling NULL properly
SELECT * FROM users WHERE phone = '';  -- Won't find NULL phones

-- ✅ FIX: Use IS NULL or COALESCE
SELECT * FROM users WHERE phone IS NULL OR phone = '';
```

---

**🎉 Complete SQL Study Guide - All Topics**

**Final Line Count: 2500+ lines**

**Complete Topic List:**
1. SQL Fundamentals & Data Types
2. Database Setup (Python & Go)
3. CRUD Operations
4. Advanced Queries
5. JOINs (all types)
6. Aggregations & Window Functions
7. CTEs & Subqueries
8. Indexing & Performance
9. Transactions & ACID
10. Interview Questions (15+)
11. Coding Challenges (5+)
12. Database Design Patterns
13. Performance Optimization
14. Quick Reference Card
15. Database Migrations
16. Connection Pooling
17. Prepared Statements
18. ORM Comparison
19. PostgreSQL vs MySQL
20. Table Partitioning
21. Database Security
22. Real-World Query Examples
23. Common Mistakes to Avoid

**You're fully prepared for SQL interviews in Python AND Go! 🚀**

