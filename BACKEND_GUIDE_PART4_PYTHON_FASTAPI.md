# Part 4: Python & FastAPI Complete Guide

## Table of Contents
1. [Python Fundamentals](#1-python-fundamentals)
2. [Async Python](#2-async-python)
3. [FastAPI Basics](#3-fastapi-basics)
4. [Pydantic Models](#4-pydantic-models)
5. [Dependency Injection](#5-dependency-injection)
6. [Error Handling](#6-error-handling)
7. [API Integration](#7-api-integration)
8. [OpenAI Integration](#8-openai-integration)
9. [Testing](#9-testing)
10. [Interview Questions](#10-interview-questions)
11. [Coding Challenges](#11-coding-challenges)

---

# 🎓 Core Concepts Explained Simply

Before diving into Python and FastAPI, let's understand these concepts in simple, easy-to-understand terms.

---

## 🐍 Why Python for Backend? (The Simple Explanation)

**Python is the "readable" programming language.**

Compare the same logic in different languages:

```python
# Python - Reads almost like English!
if user.age >= 18 and user.is_verified:
    send_welcome_email(user.email)
```

```javascript
// JavaScript - Similar, but with more symbols
if (user.age >= 18 && user.isVerified) {
    sendWelcomeEmail(user.email);
}
```

```java
// Java - Much more verbose
if (user.getAge() >= 18 && user.getIsVerified()) {
    EmailService.sendWelcomeEmail(user.getEmail());
}
```

### Python's Strengths for Backend:

| Strength | Explanation |
|----------|-------------|
| **Readability** | Code is easy to read and maintain |
| **Rich Ecosystem** | Thousands of libraries for any task |
| **Data/ML Integration** | Best language for AI/ML (TensorFlow, PyTorch) |
| **Rapid Development** | Build features quickly |
| **Great Documentation** | Python community values documentation |

### When to Use Python vs Node.js:

| Use Python When: | Use Node.js When: |
|-----------------|-------------------|
| ML/AI integration needed | Maximum real-time I/O performance |
| Data processing/analytics | JavaScript-heavy team |
| Scientific computing | Full-stack JS desired |
| Scripting and automation | Workers/background jobs |

---

## ⚡ What is FastAPI? (The Modern Python Framework)

### The Analogy:

If Python is like having all the ingredients in your kitchen, **FastAPI** is like having a recipe book that makes cooking fast and prevents mistakes.

### FastAPI's Key Features:

**1. Automatic Data Validation**
```python
# FastAPI automatically validates incoming data!
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
    email: str

@app.post("/users")
def create_user(user: User):
    # If request body is invalid, FastAPI returns 422 error automatically!
    # No manual validation needed!
    return {"message": f"Created user {user.name}"}
```

**2. Automatic API Documentation**
```
Run your FastAPI server, then visit:
- http://localhost:8000/docs      → Interactive Swagger UI
- http://localhost:8000/redoc     → Beautiful ReDoc documentation

These are generated automatically from your code!
```

**3. Modern Python (Type Hints + Async)**
```python
# Type hints = better IDE support + documentation
async def get_user(user_id: int) -> User:
    # IDE knows: user_id is int, returns User
    return await database.get(user_id)
```

### FastAPI vs Flask vs Django:

| Framework | Best For | Learning Curve |
|-----------|----------|----------------|
| FastAPI | APIs, modern async | Medium |
| Flask | Simple apps, flexibility | Easy |
| Django | Full-stack, admin panels | Harder |

---

## 📝 Understanding Type Hints (Python's Secret Weapon)

### The Problem Without Type Hints:

```python
# What types does this function expect? Who knows! 🤷
def process_data(data, options):
    return data.get(options["key"]) * options["multiplier"]

# Call it wrong and you'll find out at runtime (crash!)
process_data("hello", 123)  # ❌ Crashes when running
```

### The Solution - Type Hints:

```python
from typing import Dict, Any

# Now it's crystal clear what's expected!
def process_data(data: Dict[str, Any], options: Dict[str, Any]) -> Any:
    return data.get(options["key"]) * options["multiplier"]

# IDE shows warning BEFORE you run!
process_data("hello", 123)  # IDE: ⚠️ Expected Dict, got str!
```

### Common Type Hints:

```python
from typing import List, Dict, Optional, Union, Any

# Basic types
name: str = "John"
age: int = 25
price: float = 19.99
is_active: bool = True

# Collections
names: List[str] = ["Alice", "Bob"]
ages: Dict[str, int] = {"Alice": 25, "Bob": 30}

# Optional - could be None
user: Optional[str] = None  # or: Union[str, None]

# Union - multiple possible types
value: Union[str, int] = "hello"  # or could be 42

# Any - any type (avoid if possible)
data: Any = {"anything": "goes"}
```

---

## 🔄 Async/Await in Python (Simple Explanation)

### The Problem (Blocking I/O):

```python
# SYNCHRONOUS (blocking) - like standing in line at one register
def get_weather_sync():
    response = requests.get("https://weather-api.com")  # Wait 500ms
    return response.json()

def get_news_sync():
    response = requests.get("https://news-api.com")      # Wait 500ms
    return response.json()

# Total time: 500ms + 500ms = 1000ms (1 second)
weather = get_weather_sync()
news = get_news_sync()
```

### The Solution (Async I/O):

```python
# ASYNCHRONOUS - like multiple registers serving at once!
import asyncio
import httpx

async def get_weather():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://weather-api.com")  # Start waiting
        return response.json()

async def get_news():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://news-api.com")     # Start waiting
        return response.json()

# Run BOTH at the same time!
weather, news = await asyncio.gather(
    get_weather(),
    get_news()
)
# Total time: max(500ms, 500ms) = 500ms (half the time!)
```

### Visual Explanation:

```
Synchronous:
Time →  0ms                500ms              1000ms
        |--- Weather API ---|--- News API ------|
        
Asynchronous:
Time →  0ms                500ms
        |--- Weather API ---|
        |--- News API ----- |
        Both complete at 500ms!
```

### The Golden Rules:

1. `async def` makes a function a coroutine
2. `await` pauses the coroutine until the operation completes
3. While awaiting, Python can run other coroutines!
4. Use `asyncio.gather()` to run multiple coroutines concurrently

---

## 📦 What is Pydantic? (Data Validation Made Easy)

### The Problem:

Users send JSON data to your API. How do you ensure it's valid?

```python
# WITHOUT Pydantic - Manual validation nightmare!
@app.post("/users")
def create_user(data: dict):
    if "name" not in data:
        return {"error": "name is required"}, 400
    if not isinstance(data["name"], str):
        return {"error": "name must be string"}, 400
    if "email" not in data:
        return {"error": "email is required"}, 400
    # ... 50 more validations ... 😫
```

### The Solution - Pydantic:

```python
from pydantic import BaseModel, EmailStr, Field

# Define the expected structure
class UserCreate(BaseModel):
    name: str = Field(..., min_length=2, max_length=50)
    email: EmailStr  # Validates email format automatically!
    age: int = Field(..., ge=0, le=150)  # ge=greater or equal, le=less or equal

# FastAPI uses Pydantic automatically!
@app.post("/users")
def create_user(user: UserCreate):  # ← All validation happens automatically!
    return {"message": f"Created {user.name}"}

# What happens with invalid data:
# POST {"name": "A", "email": "not-an-email", "age": -5}
# → 422 Unprocessable Entity
# → {"detail": [
#      {"field": "name", "message": "min length is 2"},
#      {"field": "email", "message": "invalid email format"},
#      {"field": "age", "message": "must be >= 0"}
#    ]}
```

### Pydantic Features:

| Feature | Example |
|---------|---------|
| **String validation** | `min_length`, `max_length`, `regex` |
| **Number validation** | `gt`, `ge`, `lt`, `le` (greater/less than) |
| **Email validation** | `EmailStr` type |
| **URL validation** | `HttpUrl` type |
| **Default values** | `name: str = "Guest"` |
| **Optional fields** | `bio: Optional[str] = None` |
| **Nested models** | `address: Address` |
| **Custom validation** | `@validator` decorator |

---

## 🔌 Dependency Injection (FastAPI's Superpower)

### The Concept:

**Dependency Injection** = "Give me what I need, don't make me create it"

### Without Dependency Injection:

```python
# Every endpoint has to repeat the same code!
@app.get("/users")
def get_users():
    db = create_database_connection()  # Repeated everywhere!
    user = verify_token(request.headers["Authorization"])  # Repeated!
    return db.query(User).all()

@app.get("/posts")
def get_posts():
    db = create_database_connection()  # Same code again!
    user = verify_token(request.headers["Authorization"])  # Again!
    return db.query(Post).all()
```

### With Dependency Injection:

```python
from fastapi import Depends

# Define dependencies ONCE
def get_db():
    db = SessionLocal()
    try:
        yield db  # Provide database to endpoint
    finally:
        db.close()  # Cleanup after request

def get_current_user(token: str = Header(...)):
    user = verify_token(token)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

# Endpoints just declare what they need!
@app.get("/users")
def get_users(
    db: Session = Depends(get_db),          # ← FastAPI injects database
    user: User = Depends(get_current_user)  # ← FastAPI injects user
):
    return db.query(User).all()

@app.get("/posts")
def get_posts(
    db: Session = Depends(get_db),          # Same dependencies, no repetition!
    user: User = Depends(get_current_user)
):
    return db.query(Post).all()
```

### Visual Explanation:

```
Request comes in:

1. FastAPI sees: "get_users needs db and user"
2. FastAPI calls get_db() → gets database session
3. FastAPI calls get_current_user() → validates token, gets user
4. FastAPI calls get_users(db, user) with those values!
5. After response: FastAPI cleans up (closes db connection)
```

---

## 🧪 Testing FastAPI Applications

### The Simple Approach:

```python
from fastapi.testclient import TestClient
from myapp import app

# Create a test client
client = TestClient(app)

# Test an endpoint
def test_read_users():
    # Make a request to your API
    response = client.get("/users")
    
    # Check the response
    assert response.status_code == 200
    assert isinstance(response.json(), list)

def test_create_user():
    response = client.post("/users", json={
        "name": "John",
        "email": "john@example.com",
        "age": 25
    })
    
    assert response.status_code == 201
    assert response.json()["name"] == "John"

# Run with: pytest test_main.py
```

### Test Organization:

```
tests/
├── conftest.py          # Shared fixtures (test database, etc.)
├── test_users.py        # Tests for /users endpoints
├── test_posts.py        # Tests for /posts endpoints
└── test_auth.py         # Tests for authentication
```

---

## 🔐 Authentication in FastAPI

### JWT Token Flow:

```
1. User logs in: POST /login {email, password}
   ↓
2. Server verifies credentials
   ↓
3. Server creates JWT token: {user_id, exp, ...}
   ↓
4. Server sends token to client
   ↓
5. Client stores token (localStorage, cookie)
   ↓
6. Client sends token with requests: Authorization: Bearer <token>
   ↓
7. Server verifies token on each request
```

### Simple Implementation:

```python
from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer
from jose import JWTError, jwt

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="login")

async def get_current_user(token: str = Depends(oauth2_scheme)):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user_id = payload.get("sub")
        if user_id is None:
            raise HTTPException(status_code=401)
    except JWTError:
        raise HTTPException(status_code=401)
    
    user = await get_user_by_id(user_id)
    return user

# Protected endpoint
@app.get("/profile")
async def get_profile(user: User = Depends(get_current_user)):
    return {"email": user.email, "name": user.name}
```

---

## 🚀 FastAPI vs Express.js (Quick Comparison)

### Route Definition:

```python
# FastAPI (Python)
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return await database.get(user_id)
```

```javascript
// Express (Node.js)
app.get("/users/:userId", async (req, res) => {
    const user = await database.get(req.params.userId);
    res.json(user);
});
```

### Validation:

```python
# FastAPI - Automatic validation with Pydantic
class UserCreate(BaseModel):
    name: str
    email: EmailStr

@app.post("/users")
def create_user(user: UserCreate):  # Validated automatically!
    pass
```

```javascript
// Express - Need manual validation or libraries
const { body, validationResult } = require('express-validator');

app.post('/users', [
    body('name').isString(),
    body('email').isEmail()
], (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
        return res.status(400).json({ errors: errors.array() });
    }
    // ... handle request
});
```

---

Now let's dive into the detailed technical content with code examples!

---

# 1. Python Fundamentals



## 1.1 Type Hints

```python
from typing import Optional, List, Dict, Union, Any, TypeVar, Generic, Callable

# Basic type hints
def greet(name: str) -> str:
    return f"Hello, {name}"

# Optional (can be None)
def find_user(user_id: int) -> Optional[dict]:
    return users.get(user_id)  # Returns dict or None

# Lists and Dicts
def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}

# Union (multiple types)
def parse_value(value: Union[str, int]) -> str:
    return str(value)

# Type aliases
UserId = int
UserData = Dict[str, Any]

def get_user(user_id: UserId) -> UserData:
    pass

# Generics
T = TypeVar('T')

def first_item(items: List[T]) -> Optional[T]:
    return items[0] if items else None

# Callable
def apply_function(func: Callable[[int], int], value: int) -> int:
    return func(value)
```

## 1.2 Decorators

```python
from functools import wraps
import time

# Basic decorator
def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.2f}s")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)

# Decorator with arguments
def retry(max_attempts: int = 3, delay: float = 1.0):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_exception = e
                    if attempt < max_attempts - 1:
                        time.sleep(delay)
            raise last_exception
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2.0)
def unstable_api_call():
    pass

# Class decorator
def singleton(cls):
    instances = {}
    @wraps(cls)
    def wrapper(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return wrapper

@singleton
class DatabaseConnection:
    pass
```

## 1.3 Context Managers

```python
from contextlib import contextmanager, asynccontextmanager

# Using class
class DatabaseConnection:
    def __enter__(self):
        self.connection = connect_to_db()
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.connection.close()
        return False  # Don't suppress exceptions

with DatabaseConnection() as conn:
    conn.execute("SELECT * FROM users")

# Using decorator
@contextmanager
def temp_file(filename):
    f = open(filename, 'w')
    try:
        yield f
    finally:
        f.close()

with temp_file('test.txt') as f:
    f.write('Hello')

# Async context manager
@asynccontextmanager
async def async_session():
    session = await create_session()
    try:
        yield session
    finally:
        await session.close()

async with async_session() as session:
    await session.execute(query)
```

## 1.4 Dataclasses

```python
from dataclasses import dataclass, field
from typing import List, Optional
from datetime import datetime

@dataclass
class User:
    id: int
    email: str
    name: str
    is_active: bool = True
    created_at: datetime = field(default_factory=datetime.now)
    tags: List[str] = field(default_factory=list)

user = User(id=1, email="john@example.com", name="John")

# With custom methods
@dataclass
class Post:
    id: int
    title: str
    content: str
    author_id: int
    
    @property
    def excerpt(self) -> str:
        return self.content[:100] + "..."
    
    def to_dict(self) -> dict:
        return {
            "id": self.id,
            "title": self.title,
            "content": self.content,
        }

# Immutable dataclass
@dataclass(frozen=True)
class Config:
    api_key: str
    base_url: str
```

---

# 2. Async Python

## 2.1 Asyncio Basics

```python
import asyncio
from typing import List

# Basic async function
async def fetch_data(url: str) -> dict:
    await asyncio.sleep(1)  # Simulate I/O
    return {"url": url, "data": "..."}

# Run async function
result = asyncio.run(fetch_data("https://api.example.com"))

# Multiple async operations
async def main():
    # Sequential (slow)
    result1 = await fetch_data("url1")
    result2 = await fetch_data("url2")
    
    # Concurrent (fast)
    results = await asyncio.gather(
        fetch_data("url1"),
        fetch_data("url2"),
        fetch_data("url3"),
    )
    
    return results

# With timeout
async def fetch_with_timeout(url: str) -> dict:
    try:
        return await asyncio.wait_for(fetch_data(url), timeout=5.0)
    except asyncio.TimeoutError:
        return {"error": "Timeout"}

# Create tasks
async def process_urls(urls: List[str]):
    tasks = [asyncio.create_task(fetch_data(url)) for url in urls]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return results
```

## 2.2 Async Generators

```python
from typing import AsyncGenerator

async def async_range(n: int) -> AsyncGenerator[int, None]:
    for i in range(n):
        await asyncio.sleep(0.1)
        yield i

async def consume():
    async for i in async_range(10):
        print(i)

# Async comprehension
async def get_all_users() -> List[dict]:
    return [user async for user in fetch_users()]
```

## 2.3 Error Handling in Async

```python
import asyncio
from typing import List, Tuple, Any

async def safe_fetch(url: str) -> Tuple[str, Any]:
    try:
        result = await fetch_data(url)
        return url, result
    except Exception as e:
        return url, {"error": str(e)}

async def fetch_all_safe(urls: List[str]):
    tasks = [safe_fetch(url) for url in urls]
    results = await asyncio.gather(*tasks)
    
    successes = [(url, data) for url, data in results if "error" not in data]
    failures = [(url, data) for url, data in results if "error" in data]
    
    return successes, failures
```

---

# 3. FastAPI Basics

## 3.1 Application Setup

```python
# main.py - Based on CodeHealth-AI python-server
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.core.config import settings
from app.routers import health, analyze, llmInsights, scan

app = FastAPI(
    title="CodeHealth AI Python API",
    version="0.1.0",
    docs_url="/docs",
    redoc_url="/redoc",
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(health.router, tags=["Health"])
app.include_router(analyze.router, prefix="/analyze", tags=["Analysis"])
app.include_router(llmInsights.router, prefix="/llm", tags=["LLM"])
app.include_router(scan.router, prefix="/scan", tags=["Scanning"])

@app.get("/")
def root():
    return {"message": "Welcome to CodeHealth AI Python API"}

# Startup/shutdown events
@app.on_event("startup")
async def startup():
    # Initialize connections
    pass

@app.on_event("shutdown")
async def shutdown():
    # Close connections
    pass

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("app.main:app", host="0.0.0.0", port=settings.PORT, reload=True)
```

## 3.2 Path Operations

```python
from fastapi import FastAPI, Path, Query, Body, Header
from typing import Optional, List

app = FastAPI()

# Path parameters
@app.get("/users/{user_id}")
async def get_user(
    user_id: int = Path(..., description="User ID", ge=1)
):
    return {"user_id": user_id}

# Query parameters
@app.get("/users")
async def list_users(
    skip: int = Query(0, ge=0, description="Number to skip"),
    limit: int = Query(10, ge=1, le=100, description="Max items"),
    search: Optional[str] = Query(None, min_length=2),
    status: List[str] = Query([], description="Filter by status"),
):
    return {"skip": skip, "limit": limit, "search": search}

# Request body
from pydantic import BaseModel

class UserCreate(BaseModel):
    email: str
    name: str
    password: str

@app.post("/users", status_code=201)
async def create_user(user: UserCreate):
    return {"id": 1, "email": user.email, "name": user.name}

# Headers
@app.get("/protected")
async def protected_route(
    authorization: str = Header(..., description="Bearer token")
):
    return {"token": authorization}
```

## 3.3 Response Models

```python
from fastapi import FastAPI
from pydantic import BaseModel
from typing import Optional, List
from datetime import datetime

class UserBase(BaseModel):
    email: str
    name: str

class UserCreate(UserBase):
    password: str

class UserResponse(UserBase):
    id: int
    is_active: bool
    created_at: datetime
    
    class Config:
        from_attributes = True  # For ORM compatibility

class UsersResponse(BaseModel):
    data: List[UserResponse]
    total: int
    page: int

@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(user: UserCreate):
    # Password not included in response (not in UserResponse)
    return {
        "id": 1,
        "email": user.email,
        "name": user.name,
        "is_active": True,
        "created_at": datetime.now(),
    }

@app.get("/users", response_model=UsersResponse)
async def list_users(page: int = 1, limit: int = 10):
    return {
        "data": [],
        "total": 0,
        "page": page,
    }
```

---

# 4. Pydantic Models

## 4.1 Basic Models

```python
from pydantic import BaseModel, Field, EmailStr, validator
from typing import Optional, List
from datetime import datetime
from enum import Enum

class UserRole(str, Enum):
    USER = "user"
    ADMIN = "admin"
    MODERATOR = "moderator"

class UserBase(BaseModel):
    email: EmailStr
    name: str = Field(..., min_length=2, max_length=100)
    role: UserRole = UserRole.USER

class UserCreate(UserBase):
    password: str = Field(..., min_length=8)
    
    @validator("password")
    def password_strength(cls, v):
        if not any(c.isupper() for c in v):
            raise ValueError("Password must contain uppercase")
        if not any(c.isdigit() for c in v):
            raise ValueError("Password must contain digit")
        return v

class User(UserBase):
    id: int
    is_active: bool = True
    created_at: datetime
    metadata: Optional[dict] = None
    
    class Config:
        from_attributes = True
        json_encoders = {
            datetime: lambda v: v.isoformat()
        }
```

## 4.2 Nested Models

```python
from pydantic import BaseModel
from typing import List, Optional

class Address(BaseModel):
    street: str
    city: str
    country: str
    postal_code: str

class Profile(BaseModel):
    bio: Optional[str] = None
    avatar_url: Optional[str] = None
    website: Optional[str] = None

class UserWithProfile(BaseModel):
    id: int
    email: str
    name: str
    profile: Optional[Profile] = None
    addresses: List[Address] = []

# Usage
user = UserWithProfile(
    id=1,
    email="john@example.com",
    name="John",
    profile=Profile(bio="Hello!"),
    addresses=[
        Address(street="123 Main St", city="NYC", country="USA", postal_code="10001")
    ]
)
```

## 4.3 Settings Management

```python
# core/config.py
from pydantic_settings import BaseSettings
from typing import List

class Settings(BaseSettings):
    # App settings
    APP_NAME: str = "CodeHealth AI"
    DEBUG: bool = False
    PORT: int = 8000
    
    # Database
    DATABASE_URL: str
    
    # Redis
    REDIS_URL: str = "redis://localhost:6379"
    
    # OpenAI
    OPENAI_API_KEY: str
    OPENAI_MODEL: str = "gpt-4"
    
    # CORS
    ALLOWED_ORIGINS: List[str] = ["http://localhost:3000"]
    
    class Config:
        env_file = ".env"
        case_sensitive = True

settings = Settings()

# Usage
from app.core.config import settings

print(settings.OPENAI_API_KEY)
print(settings.PORT)
```

---

# 5. Dependency Injection

## 5.1 Basic Dependencies

```python
from fastapi import Depends, HTTPException, status
from typing import Optional

# Simple dependency
async def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# Use in route
@app.get("/users")
async def get_users(db: Session = Depends(get_db)):
    return db.query(User).all()

# Auth dependency
async def get_current_user(
    authorization: str = Header(None)
) -> User:
    if not authorization:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Not authenticated"
        )
    
    try:
        token = authorization.replace("Bearer ", "")
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user = await get_user_by_id(payload["user_id"])
        if not user:
            raise HTTPException(status_code=401, detail="User not found")
        return user
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Protected route
@app.get("/me")
async def get_me(current_user: User = Depends(get_current_user)):
    return current_user

# Optional auth
async def get_optional_user(
    authorization: Optional[str] = Header(None)
) -> Optional[User]:
    if not authorization:
        return None
    return await get_current_user(authorization)
```

## 5.2 Dependency Classes

```python
from fastapi import Depends, Query

class Pagination:
    def __init__(
        self,
        page: int = Query(1, ge=1),
        limit: int = Query(10, ge=1, le=100),
    ):
        self.page = page
        self.limit = limit
        self.offset = (page - 1) * limit

@app.get("/posts")
async def list_posts(pagination: Pagination = Depends()):
    posts = await get_posts(
        offset=pagination.offset,
        limit=pagination.limit
    )
    return {"data": posts, "page": pagination.page}

# With dependencies
class AuthenticatedPagination:
    def __init__(
        self,
        user: User = Depends(get_current_user),
        pagination: Pagination = Depends(),
    ):
        self.user = user
        self.pagination = pagination
```

---

# 6. Error Handling

## 6.1 HTTP Exceptions

```python
from fastapi import FastAPI, HTTPException, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError

app = FastAPI()

# Raise HTTP exceptions
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    user = await find_user(user_id)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="User not found",
            headers={"X-Error": "User-Not-Found"},
        )
    return user

# Custom exception
class UserNotFoundException(Exception):
    def __init__(self, user_id: int):
        self.user_id = user_id

# Exception handler
@app.exception_handler(UserNotFoundException)
async def user_not_found_handler(request, exc: UserNotFoundException):
    return JSONResponse(
        status_code=404,
        content={
            "error": "USER_NOT_FOUND",
            "message": f"User {exc.user_id} not found",
        },
    )

# Validation error handler
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request, exc: RequestValidationError):
    return JSONResponse(
        status_code=422,
        content={
            "error": "VALIDATION_ERROR",
            "message": "Invalid request data",
            "details": exc.errors(),
        },
    )

# Global exception handler
@app.exception_handler(Exception)
async def global_exception_handler(request, exc: Exception):
    return JSONResponse(
        status_code=500,
        content={
            "error": "INTERNAL_ERROR",
            "message": "An unexpected error occurred",
        },
    )
```

---

# 7. API Integration

## 7.1 HTTPX Client

```python
import httpx
from typing import Optional, Dict, Any

# Async HTTP client
async def fetch_data(url: str) -> Dict[str, Any]:
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()

# With retry logic
async def fetch_with_retry(
    url: str,
    max_retries: int = 3,
    timeout: float = 30.0,
) -> Dict[str, Any]:
    async with httpx.AsyncClient(timeout=timeout) as client:
        last_exception = None
        
        for attempt in range(max_retries):
            try:
                response = await client.get(url)
                response.raise_for_status()
                return response.json()
            except httpx.HTTPStatusError as e:
                if e.response.status_code < 500:
                    raise  # Don't retry client errors
                last_exception = e
            except httpx.RequestError as e:
                last_exception = e
            
            await asyncio.sleep(2 ** attempt)  # Exponential backoff
        
        raise last_exception

# GitHub API client (from CodeHealth-AI)
class GitHubAPI:
    def __init__(self, token: str):
        self.token = token
        self.base_url = "https://api.github.com"
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Accept": "application/vnd.github.v3+json",
        }
    
    async def get_repository(self, owner: str, repo: str) -> Dict[str, Any]:
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"{self.base_url}/repos/{owner}/{repo}",
                headers=self.headers,
            )
            response.raise_for_status()
            return response.json()
    
    async def get_file_content(
        self,
        owner: str,
        repo: str,
        path: str,
        ref: str = "main",
    ) -> str:
        async with httpx.AsyncClient() as client:
            response = await client.get(
                f"{self.base_url}/repos/{owner}/{repo}/contents/{path}",
                headers=self.headers,
                params={"ref": ref},
            )
            response.raise_for_status()
            data = response.json()
            
            import base64
            return base64.b64decode(data["content"]).decode("utf-8")
```

---

# 8. OpenAI Integration

## 8.1 OpenAI Client

```python
# services/llmService.py - Based on CodeHealth-AI
from openai import AsyncOpenAI
from typing import Optional, List, Dict
from app.core.config import settings

client = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)

async def generate_completion(
    prompt: str,
    system_prompt: Optional[str] = None,
    max_tokens: int = 1000,
    temperature: float = 0.7,
) -> str:
    messages = []
    
    if system_prompt:
        messages.append({"role": "system", "content": system_prompt})
    
    messages.append({"role": "user", "content": prompt})
    
    response = await client.chat.completions.create(
        model=settings.OPENAI_MODEL,
        messages=messages,
        max_tokens=max_tokens,
        temperature=temperature,
    )
    
    return response.choices[0].message.content

async def analyze_code(code: str, language: str) -> Dict:
    system_prompt = """You are a code analysis expert. 
    Analyze the provided code and return a JSON object with:
    - issues: list of potential issues
    - suggestions: list of improvement suggestions
    - complexity: complexity score (1-10)
    - quality: quality score (1-10)
    """
    
    prompt = f"""Analyze this {language} code:

```{language}
{code}
```

Return only valid JSON."""

    response = await generate_completion(prompt, system_prompt)
    
    import json
    return json.loads(response)

async def generate_code_review(
    diff: str,
    context: Optional[str] = None,
) -> str:
    system_prompt = """You are a senior code reviewer.
    Review the code changes and provide constructive feedback.
    Focus on:
    - Bugs and potential issues
    - Code quality and best practices
    - Performance considerations
    - Security concerns
    """
    
    prompt = f"""Review this code change:

{diff}

{"Context: " + context if context else ""}

Provide a detailed review."""

    return await generate_completion(prompt, system_prompt)
```

## 8.2 Streaming Responses

```python
from fastapi.responses import StreamingResponse
from openai import AsyncOpenAI

client = AsyncOpenAI()

async def stream_completion(prompt: str):
    stream = await client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}],
        stream=True,
    )
    
    async for chunk in stream:
        if chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content

@app.get("/stream")
async def stream_response(prompt: str):
    return StreamingResponse(
        stream_completion(prompt),
        media_type="text/event-stream",
    )
```

---

# 9. Testing

## 9.1 Basic Tests

```python
# tests/test_main.py
import pytest
from fastapi.testclient import TestClient
from httpx import AsyncClient
from app.main import app

# Sync client
client = TestClient(app)

def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["message"] == "Welcome to CodeHealth AI Python API"

def test_create_user():
    response = client.post("/users", json={
        "email": "test@example.com",
        "name": "Test User",
        "password": "SecurePass123",
    })
    assert response.status_code == 201
    assert response.json()["email"] == "test@example.com"

# Async tests
@pytest.mark.asyncio
async def test_async_endpoint():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        response = await ac.get("/users")
        assert response.status_code == 200
```

## 9.2 Mocking

```python
from unittest.mock import AsyncMock, patch

@pytest.fixture
def mock_openai():
    with patch("app.services.llmService.client") as mock:
        mock.chat.completions.create = AsyncMock(return_value=MockResponse())
        yield mock

async def test_analyze_code(mock_openai):
    result = await analyze_code("print('hello')", "python")
    assert "issues" in result
    mock_openai.chat.completions.create.assert_called_once()
```

---

# 10. Interview Questions

## Q1: What is FastAPI and its advantages?

```python
FASTAPI_ADVANTAGES = {
    "speed": "One of the fastest Python frameworks",
    "async": "Native async/await support",
    "type_hints": "Automatic validation from type hints",
    "docs": "Auto-generated OpenAPI documentation",
    "pydantic": "Powerful data validation",
    "dependencies": "Built-in dependency injection",
}
```

## Q2: Explain Python async/await

```python
# async/await allows non-blocking I/O operations
# The event loop manages concurrent execution

import asyncio

async def main():
    # This runs concurrently, not parallel
    results = await asyncio.gather(
        fetch_url("url1"),  # I/O bound
        fetch_url("url2"),
        fetch_url("url3"),
    )
    # While one waits for I/O, others can run
```

## Q3: What is Pydantic?

```python
# Pydantic provides data validation using Python type hints

from pydantic import BaseModel, validator

class User(BaseModel):
    email: str
    age: int
    
    @validator("age")
    def age_must_be_positive(cls, v):
        if v < 0:
            raise ValueError("Age must be positive")
        return v

# Automatic validation
user = User(email="test@example.com", age=25)  # OK
user = User(email="test@example.com", age=-1)  # Raises ValidationError
```

---

# 11. Coding Challenges

## Challenge 1: Rate Limiter Decorator

```python
import time
from functools import wraps
from collections import defaultdict

def rate_limit(max_calls: int, period: float):
    calls = defaultdict(list)
    
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            key = args[0] if args else "default"  # Use first arg as key
            now = time.time()
            
            # Clean old calls
            calls[key] = [t for t in calls[key] if now - t < period]
            
            if len(calls[key]) >= max_calls:
                raise Exception("Rate limit exceeded")
            
            calls[key].append(now)
            return await func(*args, **kwargs)
        
        return wrapper
    return decorator

@rate_limit(max_calls=10, period=60)
async def api_call(user_id: str):
    pass
```

## Challenge 2: Async Retry with Backoff

```python
import asyncio
from functools import wraps
from typing import Type, Tuple

def async_retry(
    max_attempts: int = 3,
    exceptions: Tuple[Type[Exception], ...] = (Exception,),
    base_delay: float = 1.0,
    max_delay: float = 60.0,
):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            last_exception = None
            
            for attempt in range(max_attempts):
                try:
                    return await func(*args, **kwargs)
                except exceptions as e:
                    last_exception = e
                    if attempt < max_attempts - 1:
                        delay = min(base_delay * (2 ** attempt), max_delay)
                        await asyncio.sleep(delay)
            
            raise last_exception
        
        return wrapper
    return decorator

@async_retry(max_attempts=3, exceptions=(httpx.HTTPError,))
async def fetch_data(url: str):
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
```

---

**🎉 Part 4 Complete: Python & FastAPI**

**Topics Covered:**
- Python Type Hints & Decorators
- Async/Await & Asyncio
- FastAPI Application Structure
- Pydantic Models & Validation
- Dependency Injection
- Error Handling
- HTTPX API Integration
- OpenAI SDK Integration
- Testing with pytest
- Interview Questions
- Coding Challenges

---

# 12. SQLAlchemy ORM (Async)

## 12.1 Async SQLAlchemy Setup

```python
# database.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase
from app.core.config import settings

# Create async engine
engine = create_async_engine(
    settings.DATABASE_URL.replace('postgresql://', 'postgresql+asyncpg://'),
    echo=settings.DEBUG,
    pool_size=5,
    max_overflow=10,
)

# Session factory
async_session = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)

# Base class for models
class Base(DeclarativeBase):
    pass

# Dependency for routes
async def get_db() -> AsyncSession:
    async with async_session() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

## 12.2 SQLAlchemy Models

```python
# models/user.py
from sqlalchemy import Column, Integer, String, Boolean, DateTime, ForeignKey
from sqlalchemy.orm import relationship
from datetime import datetime
from app.database import Base

class User(Base):
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String(255), unique=True, index=True, nullable=False)
    name = Column(String(100), nullable=False)
    hashed_password = Column(String(255), nullable=False)
    is_active = Column(Boolean, default=True)
    is_superuser = Column(Boolean, default=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    posts = relationship("Post", back_populates="author", cascade="all, delete-orphan")
    
    def __repr__(self):
        return f"<User {self.email}>"

class Post(Base):
    __tablename__ = "posts"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(255), nullable=False)
    content = Column(String, nullable=False)
    author_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    author = relationship("User", back_populates="posts")
```

## 12.3 CRUD Operations

```python
# crud/user.py
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from sqlalchemy.orm import selectinload
from app.models.user import User
from app.schemas.user import UserCreate
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

async def get_user_by_email(db: AsyncSession, email: str) -> User | None:
    result = await db.execute(
        select(User).where(User.email == email)
    )
    return result.scalar_one_or_none()

async def get_user_with_posts(db: AsyncSession, user_id: int) -> User | None:
    result = await db.execute(
        select(User)
        .options(selectinload(User.posts))
        .where(User.id == user_id)
    )
    return result.scalar_one_or_none()

async def create_user(db: AsyncSession, user: UserCreate) -> User:
    hashed_password = pwd_context.hash(user.password)
    db_user = User(
        email=user.email,
        name=user.name,
        hashed_password=hashed_password,
    )
    db.add(db_user)
    await db.commit()
    await db.refresh(db_user)
    return db_user

async def get_users(
    db: AsyncSession,
    skip: int = 0,
    limit: int = 100,
) -> list[User]:
    result = await db.execute(
        select(User)
        .offset(skip)
        .limit(limit)
        .order_by(User.created_at.desc())
    )
    return result.scalars().all()
```

---

# 13. FastAPI Middleware

## 13.1 Custom Middleware

```python
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware
import time
import logging

logger = logging.getLogger(__name__)

class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start_time = time.time()
        
        # Get request info
        method = request.method
        path = request.url.path
        
        # Process request
        response = await call_next(request)
        
        # Calculate duration
        duration = time.time() - start_time
        
        # Log request
        logger.info(
            f"{method} {path} - Status: {response.status_code} - Duration: {duration:.3f}s"
        )
        
        # Add timing header
        response.headers["X-Process-Time"] = str(duration)
        
        return response

# Add to app
app.add_middleware(LoggingMiddleware)
```

## 13.2 Rate Limiting Middleware

```python
from fastapi import Request, HTTPException
from starlette.middleware.base import BaseHTTPMiddleware
from collections import defaultdict
import time

class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app, max_requests: int = 100, window_seconds: int = 60):
        super().__init__(app)
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self.requests = defaultdict(list)
    
    async def dispatch(self, request: Request, call_next):
        client_ip = request.client.host
        now = time.time()
        
        # Clean old requests
        self.requests[client_ip] = [
            t for t in self.requests[client_ip]
            if now - t < self.window_seconds
        ]
        
        # Check rate limit
        if len(self.requests[client_ip]) >= self.max_requests:
            raise HTTPException(
                status_code=429,
                detail="Too many requests"
            )
        
        # Record request
        self.requests[client_ip].append(now)
        
        return await call_next(request)
```

---

# 14. Background Tasks

## 14.1 FastAPI Background Tasks

```python
from fastapi import BackgroundTasks

async def send_email(email: str, subject: str, body: str):
    # Simulate sending email
    await asyncio.sleep(2)
    print(f"Email sent to {email}")

@app.post("/users/")
async def create_user(
    user: UserCreate,
    background_tasks: BackgroundTasks,
    db: AsyncSession = Depends(get_db),
):
    db_user = await crud.create_user(db, user)
    
    # Add background task
    background_tasks.add_task(
        send_email,
        user.email,
        "Welcome!",
        "Thanks for signing up",
    )
    
    return db_user
```

## 14.2 Celery for Heavy Tasks

```python
# celery_app.py
from celery import Celery

celery = Celery(
    "worker",
    broker="redis://localhost:6379/0",
    backend="redis://localhost:6379/1",
)

celery.conf.update(
    task_serializer="json",
    result_serializer="json",
    accept_content=["json"],
    timezone="UTC",
    enable_utc=True,
)

# tasks.py
from celery_app import celery

@celery.task
def process_data(data: dict):
    # Heavy processing
    result = heavy_computation(data)
    return result

@celery.task
def send_report_email(user_id: int):
    # Generate and send report
    report = generate_report(user_id)
    send_email(report)

# Usage in FastAPI
@app.post("/process/")
async def process(data: dict):
    task = process_data.delay(data)
    return {"task_id": task.id}

@app.get("/task/{task_id}")
async def get_task_status(task_id: str):
    task = celery.AsyncResult(task_id)
    return {
        "status": task.status,
        "result": task.result if task.ready() else None,
    }
```

---

# 15. File Uploads in FastAPI

```python
from fastapi import UploadFile, File, HTTPException
from pathlib import Path
import aiofiles
import uuid

UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)

ALLOWED_EXTENSIONS = {"png", "jpg", "jpeg", "gif", "pdf"}
MAX_FILE_SIZE = 5 * 1024 * 1024  # 5MB

def validate_file(file: UploadFile):
    # Check extension
    ext = file.filename.split(".")[-1].lower()
    if ext not in ALLOWED_EXTENSIONS:
        raise HTTPException(400, f"File type .{ext} not allowed")
    
    return ext

@app.post("/upload/")
async def upload_file(file: UploadFile = File(...)):
    ext = validate_file(file)
    
    # Check file size
    contents = await file.read()
    if len(contents) > MAX_FILE_SIZE:
        raise HTTPException(400, "File too large")
    
    # Generate unique filename
    filename = f"{uuid.uuid4()}.{ext}"
    filepath = UPLOAD_DIR / filename
    
    # Save file
    async with aiofiles.open(filepath, "wb") as f:
        await f.write(contents)
    
    return {"filename": filename, "size": len(contents)}

@app.post("/upload-multiple/")
async def upload_multiple(files: list[UploadFile] = File(...)):
    results = []
    for file in files:
        result = await upload_file(file)
        results.append(result)
    return results
```

---

# 16. Docker Deployment

## 16.1 Dockerfile for FastAPI

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy app
COPY . .

# Create non-root user
RUN adduser --disabled-password --gecos '' appuser && \
    chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 16.2 Docker Compose

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
  
  redis:
    image: redis:7-alpine

volumes:
  postgres_data:
```

---

# 17. More Interview Questions

## Q4: Explain Python GIL

```python
GIL_EXPLANATION = {
    "what": "Global Interpreter Lock - only one thread executes Python at a time",
    
    "impact": {
        "CPU_bound": "Threads don't help, use multiprocessing",
        "IO_bound": "Threads work fine because GIL is released during I/O",
    },
    
    "solutions": {
        "multiprocessing": "True parallelism with separate processes",
        "async": "Cooperative multitasking for I/O-bound work",
        "C_extensions": "Some libraries release GIL (numpy, etc.)",
    },
}

# For I/O-bound work, async is best
async def fetch_urls(urls):
    results = await asyncio.gather(*[fetch(url) for url in urls])
    return results

# For CPU-bound work, use multiprocessing
from multiprocessing import Pool

def cpu_heavy(data):
    return heavy_compute(data)

with Pool(4) as pool:
    results = pool.map(cpu_heavy, data_list)
```

## Q5: How does FastAPI handle async vs sync functions?

```python
# FastAPI handles both automatically

@app.get("/sync")
def sync_endpoint():  # Runs in thread pool
    time.sleep(1)
    return {"message": "sync"}

@app.get("/async")
async def async_endpoint():  # Runs on event loop
    await asyncio.sleep(1)
    return {"message": "async"}

# Rules:
# - Use async for I/O operations
# - Use sync for CPU-bound (FastAPI runs in thread pool)
# - Never use time.sleep() in async (use asyncio.sleep)
# - Don't mix blocking calls in async functions
```

---

# 18. More Coding Challenges

## Challenge 3: Implement API versioning

```python
from fastapi import APIRouter

# Version 1
v1_router = APIRouter(prefix="/v1")

@v1_router.get("/users/{user_id}")
async def get_user_v1(user_id: int):
    return {"id": user_id, "version": "v1"}

# Version 2 - breaking changes
v2_router = APIRouter(prefix="/v2")

@v2_router.get("/users/{user_id}")
async def get_user_v2(user_id: int):
    return {"user_id": user_id, "version": "v2", "new_field": True}

# Include both versions
app.include_router(v1_router)
app.include_router(v2_router)
```

## Challenge 4: Implement request ID tracking

```python
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware
import uuid
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="")

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        request_id_var.set(request_id)
        
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        
        return response

def get_request_id() -> str:
    return request_id_var.get()

# Use in logging
import logging

class RequestIDFilter(logging.Filter):
    def filter(self, record):
        record.request_id = get_request_id()
        return True
```

---

**🎉 Part 4 Complete: Python & FastAPI (Extended)**

**Topics Covered:**
- Python Type Hints & Decorators
- Async/Await & Asyncio
- FastAPI Application Structure
- Pydantic Models & Validation
- Dependency Injection
- Error Handling
- HTTPX API Integration
- OpenAI SDK Integration
- Testing with pytest
- SQLAlchemy Async ORM
- Custom Middleware
- Background Tasks & Celery
- File Uploads
- Docker Deployment
- 5+ Interview Questions
- 4+ Coding Challenges

---

# 16. WebSockets in FastAPI

## 16.1 Basic WebSocket Server

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import List, Dict
import json

app = FastAPI()

class ConnectionManager:
    """Manage WebSocket connections"""
    
    def __init__(self):
        # room_id -> list of connections
        self.rooms: Dict[str, List[WebSocket]] = {}
    
    async def connect(self, websocket: WebSocket, room_id: str):
        await websocket.accept()
        if room_id not in self.rooms:
            self.rooms[room_id] = []
        self.rooms[room_id].append(websocket)
    
    def disconnect(self, websocket: WebSocket, room_id: str):
        if room_id in self.rooms:
            self.rooms[room_id].remove(websocket)
            if not self.rooms[room_id]:
                del self.rooms[room_id]
    
    async def send_personal(self, message: dict, websocket: WebSocket):
        await websocket.send_json(message)
    
    async def broadcast(self, message: dict, room_id: str):
        if room_id in self.rooms:
            for connection in self.rooms[room_id]:
                await connection.send_json(message)
    
    async def broadcast_except(
        self, 
        message: dict, 
        room_id: str, 
        exclude: WebSocket
    ):
        if room_id in self.rooms:
            for connection in self.rooms[room_id]:
                if connection != exclude:
                    await connection.send_json(message)

manager = ConnectionManager()

@app.websocket("/ws/{room_id}")
async def websocket_endpoint(websocket: WebSocket, room_id: str):
    await manager.connect(websocket, room_id)
    
    try:
        # Send welcome message
        await manager.send_personal({
            "type": "connected",
            "room": room_id,
            "users": len(manager.rooms.get(room_id, []))
        }, websocket)
        
        # Notify others
        await manager.broadcast_except({
            "type": "user_joined",
            "users": len(manager.rooms[room_id])
        }, room_id, websocket)
        
        # Listen for messages
        while True:
            data = await websocket.receive_json()
            
            if data["type"] == "message":
                await manager.broadcast({
                    "type": "message",
                    "content": data["content"],
                    "sender": data.get("sender", "Anonymous")
                }, room_id)
            
            elif data["type"] == "typing":
                await manager.broadcast_except({
                    "type": "typing",
                    "user": data["user"]
                }, room_id, websocket)
    
    except WebSocketDisconnect:
        manager.disconnect(websocket, room_id)
        await manager.broadcast({
            "type": "user_left",
            "users": len(manager.rooms.get(room_id, []))
        }, room_id)
```

## 16.2 WebSocket Authentication

```python
from fastapi import WebSocket, status
import jwt

async def get_ws_user(websocket: WebSocket) -> Optional[dict]:
    """Authenticate WebSocket connection"""
    
    # Get token from query params
    token = websocket.query_params.get("token")
    
    if not token:
        # Or try from first message
        await websocket.accept()
        data = await websocket.receive_json()
        token = data.get("token")
        
        if not token:
            await websocket.close(code=status.WS_1008_POLICY_VIOLATION)
            return None
    
    try:
        payload = jwt.decode(
            token, 
            settings.SECRET_KEY, 
            algorithms=["HS256"]
        )
        return payload
    except jwt.PyJWTError:
        await websocket.close(code=status.WS_1008_POLICY_VIOLATION)
        return None

@app.websocket("/ws/chat")
async def authenticated_websocket(websocket: WebSocket):
    user = await get_ws_user(websocket)
    if not user:
        return
    
    await websocket.accept()
    
    try:
        while True:
            data = await websocket.receive_json()
            # Process message with user context
            await process_message(data, user)
    except WebSocketDisconnect:
        pass
```

---

# 17. GraphQL with Strawberry

## 17.1 Strawberry Setup

```python
from fastapi import FastAPI
from strawberry.fastapi import GraphQLRouter
import strawberry
from typing import List, Optional
from datetime import datetime

# Define types
@strawberry.type
class User:
    id: str
    email: str
    name: str
    created_at: datetime
    
    @strawberry.field
    async def posts(self, info) -> List["Post"]:
        # Fetch posts for this user
        return await info.context.loaders.posts_by_author.load(self.id)

@strawberry.type
class Post:
    id: str
    title: str
    content: str
    author_id: str
    created_at: datetime
    
    @strawberry.field
    async def author(self, info) -> User:
        return await info.context.loaders.users.load(self.author_id)

# Input types
@strawberry.input
class CreateUserInput:
    email: str
    name: str
    password: str

@strawberry.input
class CreatePostInput:
    title: str
    content: str

# Query resolver
@strawberry.type
class Query:
    @strawberry.field
    async def user(self, info, id: str) -> Optional[User]:
        return await info.context.db.get_user(id)
    
    @strawberry.field
    async def users(
        self, 
        info, 
        limit: int = 10, 
        offset: int = 0
    ) -> List[User]:
        return await info.context.db.get_users(limit, offset)
    
    @strawberry.field
    async def post(self, info, id: str) -> Optional[Post]:
        return await info.context.db.get_post(id)
    
    @strawberry.field
    async def posts(
        self, 
        info, 
        limit: int = 10, 
        offset: int = 0
    ) -> List[Post]:
        return await info.context.db.get_posts(limit, offset)

# Mutation resolver
@strawberry.type
class Mutation:
    @strawberry.mutation
    async def create_user(self, info, input: CreateUserInput) -> User:
        return await info.context.db.create_user(input)
    
    @strawberry.mutation
    async def create_post(self, info, input: CreatePostInput) -> Post:
        user = info.context.user
        if not user:
            raise Exception("Authentication required")
        
        return await info.context.db.create_post(
            title=input.title,
            content=input.content,
            author_id=user.id
        )

# Create schema
schema = strawberry.Schema(query=Query, mutation=Mutation)

# Context for requests
async def get_context(request):
    user = await get_current_user_optional(request)
    return {
        "db": DatabaseService(),
        "user": user,
        "loaders": create_data_loaders(),
    }

# Setup GraphQL router
graphql_app = GraphQLRouter(
    schema,
    context_getter=get_context,
)

app = FastAPI()
app.include_router(graphql_app, prefix="/graphql")
```

## 17.2 DataLoader for N+1 Prevention

```python
from strawberry.dataloader import DataLoader
from typing import Dict, List

async def load_users(keys: List[str]) -> List[User]:
    """Batch load users by IDs"""
    users = await db.get_users_by_ids(keys)
    user_map = {u.id: u for u in users}
    return [user_map.get(key) for key in keys]

async def load_posts_by_author(author_ids: List[str]) -> List[List[Post]]:
    """Batch load posts grouped by author"""
    posts = await db.get_posts_by_author_ids(author_ids)
    
    # Group posts by author
    posts_by_author: Dict[str, List[Post]] = {aid: [] for aid in author_ids}
    for post in posts:
        posts_by_author[post.author_id].append(post)
    
    return [posts_by_author[aid] for aid in author_ids]

def create_data_loaders():
    return {
        "users": DataLoader(load_fn=load_users),
        "posts_by_author": DataLoader(load_fn=load_posts_by_author),
    }
```

---

# 18. Caching in FastAPI

## 18.1 Redis Caching

```python
from functools import wraps
import redis.asyncio as redis
import json
import hashlib

redis_client = redis.from_url("redis://localhost:6379")

def cache(ttl: int = 300, prefix: str = "cache"):
    """Decorator for caching function results"""
    
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Generate cache key
            key_data = f"{func.__name__}:{args}:{kwargs}"
            cache_key = f"{prefix}:{hashlib.md5(key_data.encode()).hexdigest()}"
            
            # Try to get from cache
            cached = await redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Call function
            result = await func(*args, **kwargs)
            
            # Store in cache
            await redis_client.setex(
                cache_key,
                ttl,
                json.dumps(result, default=str)
            )
            
            return result
        return wrapper
    return decorator

# Usage
@cache(ttl=60, prefix="users")
async def get_user_profile(user_id: str) -> dict:
    # This is cached for 60 seconds
    user = await db.get_user(user_id)
    posts = await db.get_user_posts(user_id)
    return {"user": user, "posts": posts}

# Invalidate cache
async def invalidate_user_cache(user_id: str):
    pattern = f"users:*{user_id}*"
    async for key in redis_client.scan_iter(pattern):
        await redis_client.delete(key)
```

## 18.2 Response Caching Middleware

```python
from fastapi import Request, Response
from starlette.middleware.base import BaseHTTPMiddleware
import hashlib

class CacheMiddleware(BaseHTTPMiddleware):
    def __init__(
        self, 
        app, 
        redis_client, 
        default_ttl: int = 60,
        cache_methods: set = {"GET"}
    ):
        super().__init__(app)
        self.redis = redis_client
        self.default_ttl = default_ttl
        self.cache_methods = cache_methods
    
    async def dispatch(self, request: Request, call_next):
        # Only cache specified methods
        if request.method not in self.cache_methods:
            return await call_next(request)
        
        # Skip if no-cache header
        if request.headers.get("Cache-Control") == "no-cache":
            return await call_next(request)
        
        # Generate cache key
        cache_key = self._generate_key(request)
        
        # Try to get from cache
        cached = await self.redis.get(cache_key)
        if cached:
            data = json.loads(cached)
            return Response(
                content=data["body"],
                status_code=data["status_code"],
                headers={**data["headers"], "X-Cache": "HIT"},
                media_type=data["media_type"]
            )
        
        # Call endpoint
        response = await call_next(request)
        
        # Cache successful responses
        if 200 <= response.status_code < 300:
            body = b""
            async for chunk in response.body_iterator:
                body += chunk
            
            cache_data = {
                "body": body.decode(),
                "status_code": response.status_code,
                "headers": dict(response.headers),
                "media_type": response.media_type
            }
            
            # Get TTL from response header or use default
            ttl = int(response.headers.get("X-Cache-TTL", self.default_ttl))
            await self.redis.setex(cache_key, ttl, json.dumps(cache_data))
            
            return Response(
                content=body,
                status_code=response.status_code,
                headers={**response.headers, "X-Cache": "MISS"},
                media_type=response.media_type
            )
        
        return response
    
    def _generate_key(self, request: Request) -> str:
        # Include path, query params, and relevant headers
        key_parts = [
            request.url.path,
            str(sorted(request.query_params.items())),
        ]
        key_string = ":".join(key_parts)
        return f"response:{hashlib.md5(key_string.encode()).hexdigest()}"
```

---

# 19. Advanced Python Patterns

## 19.1 Singleton Pattern

```python
from threading import Lock

class Singleton:
    """Thread-safe Singleton pattern"""
    
    _instance = None
    _lock = Lock()
    
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            with cls._lock:
                # Double-check locking
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
        return cls._instance

# Usage
class DatabaseConnection(Singleton):
    def __init__(self):
        if not hasattr(self, 'initialized'):
            self.connection = create_connection()
            self.initialized = True

# Both are the same instance
db1 = DatabaseConnection()
db2 = DatabaseConnection()
assert db1 is db2
```

## 19.2 Factory Pattern

```python
from abc import ABC, abstractmethod
from enum import Enum

class PaymentProvider(ABC):
    @abstractmethod
    async def process_payment(self, amount: float) -> dict:
        pass

class StripePayment(PaymentProvider):
    async def process_payment(self, amount: float) -> dict:
        # Stripe implementation
        return {"provider": "stripe", "amount": amount, "status": "success"}

class PayPalPayment(PaymentProvider):
    async def process_payment(self, amount: float) -> dict:
        # PayPal implementation
        return {"provider": "paypal", "amount": amount, "status": "success"}

class RazorpayPayment(PaymentProvider):
    async def process_payment(self, amount: float) -> dict:
        return {"provider": "razorpay", "amount": amount, "status": "success"}

class PaymentType(Enum):
    STRIPE = "stripe"
    PAYPAL = "paypal"
    RAZORPAY = "razorpay"

class PaymentFactory:
    @staticmethod
    def create(payment_type: PaymentType) -> PaymentProvider:
        providers = {
            PaymentType.STRIPE: StripePayment,
            PaymentType.PAYPAL: PayPalPayment,
            PaymentType.RAZORPAY: RazorpayPayment,
        }
        
        provider_class = providers.get(payment_type)
        if not provider_class:
            raise ValueError(f"Unknown payment type: {payment_type}")
        
        return provider_class()

# Usage
payment = PaymentFactory.create(PaymentType.STRIPE)
result = await payment.process_payment(100.00)
```

## 19.3 Repository Pattern

```python
from abc import ABC, abstractmethod
from typing import Generic, TypeVar, Optional, List

T = TypeVar('T')

class Repository(ABC, Generic[T]):
    @abstractmethod
    async def get(self, id: str) -> Optional[T]:
        pass
    
    @abstractmethod
    async def get_all(self, skip: int = 0, limit: int = 100) -> List[T]:
        pass
    
    @abstractmethod
    async def create(self, entity: T) -> T:
        pass
    
    @abstractmethod
    async def update(self, id: str, entity: T) -> Optional[T]:
        pass
    
    @abstractmethod
    async def delete(self, id: str) -> bool:
        pass

class UserRepository(Repository[User]):
    def __init__(self, session: AsyncSession):
        self.session = session
    
    async def get(self, id: str) -> Optional[User]:
        result = await self.session.execute(
            select(User).where(User.id == id)
        )
        return result.scalar_one_or_none()
    
    async def get_all(self, skip: int = 0, limit: int = 100) -> List[User]:
        result = await self.session.execute(
            select(User).offset(skip).limit(limit)
        )
        return result.scalars().all()
    
    async def create(self, user: User) -> User:
        self.session.add(user)
        await self.session.commit()
        await self.session.refresh(user)
        return user
    
    async def update(self, id: str, user_data: dict) -> Optional[User]:
        user = await self.get(id)
        if user:
            for key, value in user_data.items():
                setattr(user, key, value)
            await self.session.commit()
        return user
    
    async def delete(self, id: str) -> bool:
        user = await self.get(id)
        if user:
            await self.session.delete(user)
            await self.session.commit()
            return True
        return False
    
    # Additional domain-specific methods
    async def get_by_email(self, email: str) -> Optional[User]:
        result = await self.session.execute(
            select(User).where(User.email == email)
        )
        return result.scalar_one_or_none()
```

---

# 20. Security in FastAPI

## 20.1 OAuth2 with JWT

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext
from datetime import datetime, timedelta
from pydantic import BaseModel

# Configuration
SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

class Token(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str

class TokenData(BaseModel):
    sub: str
    exp: datetime
    type: str

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)

def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire, "type": "access"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def create_refresh_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
    to_encode.update({"exp": expire, "type": "refresh"})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

async def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id: str = payload.get("sub")
        token_type: str = payload.get("type")
        
        if user_id is None or token_type != "access":
            raise credentials_exception
        
    except JWTError:
        raise credentials_exception
    
    user = await get_user_by_id(user_id)
    if user is None:
        raise credentials_exception
    
    return user

# Endpoints
@app.post("/token", response_model=Token)
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = await authenticate_user(form_data.username, form_data.password)
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
        )
    
    return Token(
        access_token=create_access_token({"sub": str(user.id)}),
        refresh_token=create_refresh_token({"sub": str(user.id)}),
        token_type="bearer"
    )

@app.post("/token/refresh", response_model=Token)
async def refresh_token(refresh_token: str):
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])
        
        if payload.get("type") != "refresh":
            raise HTTPException(status_code=401, detail="Invalid token type")
        
        user_id = payload.get("sub")
        
        return Token(
            access_token=create_access_token({"sub": user_id}),
            refresh_token=create_refresh_token({"sub": user_id}),
            token_type="bearer"
        )
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid refresh token")
```

## 20.2 Role-Based Access Control (RBAC)

```python
from enum import Enum
from functools import wraps

class Role(str, Enum):
    ADMIN = "admin"
    MODERATOR = "moderator"
    USER = "user"

class Permission(str, Enum):
    READ_USERS = "read:users"
    WRITE_USERS = "write:users"
    DELETE_USERS = "delete:users"
    READ_POSTS = "read:posts"
    WRITE_POSTS = "write:posts"
    DELETE_POSTS = "delete:posts"
    ADMIN_PANEL = "admin:panel"

# Role to permissions mapping
ROLE_PERMISSIONS = {
    Role.ADMIN: [p for p in Permission],  # All permissions
    Role.MODERATOR: [
        Permission.READ_USERS,
        Permission.READ_POSTS,
        Permission.WRITE_POSTS,
        Permission.DELETE_POSTS,
    ],
    Role.USER: [
        Permission.READ_POSTS,
        Permission.WRITE_POSTS,
    ],
}

def has_permission(user: User, permission: Permission) -> bool:
    user_permissions = ROLE_PERMISSIONS.get(user.role, [])
    return permission in user_permissions

def require_permission(permission: Permission):
    """Dependency for checking permissions"""
    
    async def permission_checker(
        current_user: User = Depends(get_current_user)
    ):
        if not has_permission(current_user, permission):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions"
            )
        return current_user
    
    return permission_checker

# Usage
@app.get("/admin/users")
async def list_all_users(
    user: User = Depends(require_permission(Permission.READ_USERS))
):
    return await get_all_users()

@app.delete("/admin/users/{user_id}")
async def delete_user(
    user_id: str,
    admin: User = Depends(require_permission(Permission.DELETE_USERS))
):
    return await delete_user_by_id(user_id)
```

---

# 21. More Interview Questions

## Q6: Explain Python's `asyncio` event loop

```python
ASYNCIO_EXPLAINED = {
    "what": "Single-threaded concurrency through cooperative multitasking",
    
    "key_concepts": {
        "event_loop": "Manages and runs async tasks",
        "coroutine": "Function defined with async def",
        "task": "Scheduled coroutine wrapped by event loop",
        "future": "Placeholder for eventual result",
    },
    
    "how_it_works": """
        1. Event loop runs tasks until they await something
        2. When task awaits, control returns to event loop
        3. Event loop runs other ready tasks
        4. When awaited operation completes, task resumes
    """,
    
    "best_for": "I/O-bound operations (network, file, database)",
    "not_for": "CPU-bound operations (use multiprocessing)",
    
    "example": '''
        async def fetch_user(user_id):
            # This is a coroutine
            user = await db.get(user_id)  # Yields control here
            return user
        
        async def main():
            # Run multiple coroutines concurrently
            users = await asyncio.gather(
                fetch_user(1),
                fetch_user(2),
                fetch_user(3),
            )
            # All three run "simultaneously" (interleaved)
    '''
}
```

## Q7: What is the difference between `threading` and `multiprocessing` in Python?

```python
CONCURRENCY_IN_PYTHON = {
    "threading": {
        "what": "Multiple threads in single process",
        "memory": "Shared memory",
        "gil": "GIL limits to one thread executing Python at a time",
        "best_for": "I/O-bound tasks, waiting on external resources",
        "example": "Web scraping, API calls, file operations",
    },
    
    "multiprocessing": {
        "what": "Multiple processes, each with own interpreter",
        "memory": "Separate memory (need IPC for communication)",
        "gil": "Each process has own GIL, true parallelism",
        "best_for": "CPU-bound tasks, heavy computation",
        "example": "Image processing, data analysis, ML training",
    },
    
    "asyncio": {
        "what": "Single thread, cooperative multitasking",
        "memory": "Shared memory",
        "gil": "Not a concern (single thread)",
        "best_for": "Many concurrent I/O operations",
        "example": "Web servers, real-time applications",
    },
    
    "choosing": """
        - Many network requests → asyncio
        - Few blocking I/O operations → threading
        - CPU-intensive work → multiprocessing
        - Mix of I/O and CPU → combine approaches
    """
}
```

## Q8: How do you handle database connections in FastAPI?

```python
DATABASE_CONNECTIONS = {
    "wrong": '''
        # DON'T: Create connection per request
        @app.get("/users")
        async def get_users():
            engine = create_async_engine(DATABASE_URL)
            async with engine.connect() as conn:
                return await conn.execute(select(User))
    ''',
    
    "right": '''
        # DO: Use connection pool with dependency injection
        
        # On startup
        engine = create_async_engine(
            DATABASE_URL,
            pool_size=20,
            max_overflow=10,
            pool_pre_ping=True,
        )
        async_session = async_sessionmaker(engine)
        
        # Dependency
        async def get_db():
            async with async_session() as session:
                try:
                    yield session
                finally:
                    await session.close()
        
        # Endpoint
        @app.get("/users")
        async def get_users(db: AsyncSession = Depends(get_db)):
            result = await db.execute(select(User))
            return result.scalars().all()
    ''',
    
    "key_points": [
        "Use connection pooling",
        "Use dependency injection",
        "Use context managers (async with)",
        "Handle session lifecycle properly",
        "Use transactions where needed",
    ]
}
```

---

# 22. More Coding Challenges

## Challenge 5: Implement a retry decorator with exponential backoff

```python
import asyncio
from functools import wraps
from typing import Type, Tuple
import random

def retry(
    max_attempts: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    exponential_base: float = 2.0,
    jitter: bool = True,
    exceptions: Tuple[Type[Exception], ...] = (Exception,)
):
    """
    Retry decorator with exponential backoff
    
    Args:
        max_attempts: Maximum retry attempts
        base_delay: Initial delay between retries
        max_delay: Maximum delay between retries
        exponential_base: Base for exponential calculation
        jitter: Add randomness to prevent thundering herd
        exceptions: Exception types to catch and retry
    """
    
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            last_exception = None
            
            for attempt in range(max_attempts):
                try:
                    return await func(*args, **kwargs)
                except exceptions as e:
                    last_exception = e
                    
                    if attempt == max_attempts - 1:
                        raise
                    
                    # Calculate delay with exponential backoff
                    delay = min(
                        base_delay * (exponential_base ** attempt),
                        max_delay
                    )
                    
                    # Add jitter
                    if jitter:
                        delay = delay * (0.5 + random.random())
                    
                    print(f"Attempt {attempt + 1} failed: {e}")
                    print(f"Retrying in {delay:.2f} seconds...")
                    
                    await asyncio.sleep(delay)
            
            raise last_exception
        
        return wrapper
    return decorator

# Usage
@retry(
    max_attempts=5,
    base_delay=1.0,
    exceptions=(ConnectionError, TimeoutError)
)
async def fetch_data(url: str) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.get(url, timeout=10)
        response.raise_for_status()
        return response.json()
```

## Challenge 6: Implement a circuit breaker

```python
import asyncio
from enum import Enum
from datetime import datetime, timedelta
from typing import Callable, Any
from functools import wraps

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, reject requests
    HALF_OPEN = "half_open"  # Testing if service recovered

class CircuitBreaker:
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: float = 30.0,
        half_open_max_calls: int = 3
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_max_calls = half_open_max_calls
        
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time: datetime = None
        self.half_open_calls = 0
    
    def can_execute(self) -> bool:
        if self.state == CircuitState.CLOSED:
            return True
        
        if self.state == CircuitState.OPEN:
            # Check if recovery timeout has passed
            if datetime.now() > self.last_failure_time + timedelta(
                seconds=self.recovery_timeout
            ):
                self.state = CircuitState.HALF_OPEN
                self.half_open_calls = 0
                return True
            return False
        
        # HALF_OPEN
        return self.half_open_calls < self.half_open_max_calls
    
    def record_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.half_open_calls += 1
            if self.half_open_calls >= self.half_open_max_calls:
                # Service recovered
                self.state = CircuitState.CLOSED
                self.failure_count = 0
        else:
            self.failure_count = 0
    
    def record_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.state == CircuitState.HALF_OPEN:
            # Failed during recovery test
            self.state = CircuitState.OPEN
        elif self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN

class CircuitBreakerError(Exception):
    pass

def circuit_breaker(breaker: CircuitBreaker):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            if not breaker.can_execute():
                raise CircuitBreakerError(
                    f"Circuit is {breaker.state.value}"
                )
            
            try:
                result = await func(*args, **kwargs)
                breaker.record_success()
                return result
            except Exception as e:
                breaker.record_failure()
                raise
        
        return wrapper
    return decorator

# Usage
db_circuit_breaker = CircuitBreaker(
    failure_threshold=5,
    recovery_timeout=30.0
)

@circuit_breaker(db_circuit_breaker)
async def query_database(query: str):
    return await db.execute(query)
```

---

# 17. Database Migrations with Alembic

## 17.1 Setting Up Alembic

```bash
# Install Alembic
pip install alembic

# Initialize Alembic in your project
alembic init alembic

# This creates:
# alembic/
#   ├── env.py           # Migration environment
#   ├── script.py.mako   # Migration template
#   └── versions/        # Migration files
# alembic.ini            # Configuration
```

```python
# alembic/env.py - Configure for async SQLAlchemy

from logging.config import fileConfig
from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config
import asyncio

from alembic import context
from app.database import Base  # Import your Base
from app.models import *       # Import all models

# Alembic Config object
config = context.config

# Setup logging
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# Set target metadata for autogenerate
target_metadata = Base.metadata


def run_migrations_offline() -> None:
    """Run migrations in 'offline' mode."""
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection: Connection) -> None:
    context.configure(connection=connection, target_metadata=target_metadata)

    with context.begin_transaction():
        context.run_migrations()


async def run_async_migrations() -> None:
    """Run migrations in async mode."""
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


def run_migrations_online() -> None:
    """Run migrations in 'online' mode."""
    asyncio.run(run_async_migrations())


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

## 17.2 Creating and Running Migrations

```bash
# Generate migration from model changes
alembic revision --autogenerate -m "Add users table"

# Apply migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# Check current version
alembic current

# View migration history
alembic history
```

```python
# alembic/versions/xxxx_add_users_table.py
"""Add users table

Revision ID: a1b2c3d4e5f6
Revises: 
Create Date: 2024-01-15 10:30:00.000000

"""
from typing import Sequence, Union
from alembic import op
import sqlalchemy as sa

revision: str = 'a1b2c3d4e5f6'
down_revision: Union[str, None] = None
branch_labels: Union[str, Sequence[str], None] = None
depends_on: Union[str, Sequence[str], None] = None


def upgrade() -> None:
    op.create_table(
        'users',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('email', sa.String(255), nullable=False),
        sa.Column('name', sa.String(100), nullable=False),
        sa.Column('password_hash', sa.String(255), nullable=False),
        sa.Column('is_active', sa.Boolean(), default=True),
        sa.Column('created_at', sa.DateTime(), server_default=sa.text('now()')),
        sa.Column('updated_at', sa.DateTime(), onupdate=sa.text('now()')),
        sa.PrimaryKeyConstraint('id'),
        sa.UniqueConstraint('email'),
    )
    
    # Create indexes
    op.create_index('ix_users_email', 'users', ['email'], unique=True)
    op.create_index('ix_users_is_active', 'users', ['is_active'])


def downgrade() -> None:
    op.drop_index('ix_users_is_active')
    op.drop_index('ix_users_email')
    op.drop_table('users')
```

---

# 18. Production Deployment

## 18.1 Production-Ready FastAPI Configuration

```python
# app/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache
from typing import Optional


class Settings(BaseSettings):
    # Application
    app_name: str = "MyAPI"
    debug: bool = False
    environment: str = "production"
    
    # Server
    host: str = "0.0.0.0"
    port: int = 8000
    workers: int = 4
    
    # Database
    database_url: str
    database_pool_size: int = 20
    database_max_overflow: int = 10
    
    # Redis
    redis_url: str = "redis://localhost:6379"
    
    # Security
    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30
    
    # CORS
    cors_origins: list[str] = ["*"]
    
    # Logging
    log_level: str = "INFO"
    
    # Rate Limiting
    rate_limit_per_minute: int = 100
    
    class Config:
        env_file = ".env"
        case_sensitive = False


@lru_cache()
def get_settings() -> Settings:
    return Settings()
```

```python
# app/main.py - Production-ready main application
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.responses import JSONResponse
from contextlib import asynccontextmanager
import structlog
import time

from app.config import get_settings
from app.database import engine, close_db
from app.routes import router
from app.middleware.rate_limit import RateLimitMiddleware
from app.middleware.logging import LoggingMiddleware


settings = get_settings()
logger = structlog.get_logger()


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    logger.info("Starting application", environment=settings.environment)
    
    # Initialize database connection pool
    # Initialize Redis connection
    # Initialize background workers
    
    yield
    
    # Shutdown
    logger.info("Shutting down application")
    await close_db()


app = FastAPI(
    title=settings.app_name,
    version="1.0.0",
    docs_url="/docs" if settings.debug else None,
    redoc_url="/redoc" if settings.debug else None,
    openapi_url="/openapi.json" if settings.debug else None,
    lifespan=lifespan,
)


# Middleware (order matters - first added = outermost)
app.add_middleware(GZipMiddleware, minimum_size=1000)
app.add_middleware(LoggingMiddleware)
app.add_middleware(RateLimitMiddleware, requests_per_minute=settings.rate_limit_per_minute)
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


# Request timing middleware
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response


# Global exception handler
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.error(
        "Unhandled exception",
        error=str(exc),
        path=request.url.path,
        method=request.method,
    )
    return JSONResponse(
        status_code=500,
        content={"detail": "Internal server error"},
    )


# Health check endpoints
@app.get("/health")
async def health_check():
    return {"status": "healthy"}


@app.get("/health/ready")
async def readiness_check():
    # Check database, redis, etc.
    checks = {
        "database": await check_database(),
        "redis": await check_redis(),
    }
    
    all_healthy = all(checks.values())
    return {
        "status": "ready" if all_healthy else "not_ready",
        "checks": checks,
    }


# Include routers
app.include_router(router, prefix="/api")
```

## 18.2 Gunicorn with Uvicorn Workers

```python
# gunicorn.conf.py
import multiprocessing
import os

# Server socket
bind = f"0.0.0.0:{os.getenv('PORT', 8000)}"
backlog = 2048

# Worker processes
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "uvicorn.workers.UvicornWorker"
worker_connections = 1000
max_requests = 10000
max_requests_jitter = 1000
timeout = 120
keepalive = 5

# Security
limit_request_line = 4094
limit_request_fields = 100
limit_request_field_size = 8190

# Logging
accesslog = "-"
errorlog = "-"
loglevel = os.getenv("LOG_LEVEL", "info")
access_log_format = '%(h)s %(l)s %(u)s %(t)s "%(r)s" %(s)s %(b)s "%(f)s" "%(a)s" %(D)s'

# Process naming
proc_name = "fastapi-app"

# Graceful shutdown
graceful_timeout = 30

# Preload app to reduce memory
preload_app = True


def on_starting(server):
    """Called just before the master process is initialized."""
    pass


def on_exit(server):
    """Called just after exiting."""
    pass


def post_worker_init(worker):
    """Called just after a worker has been forked."""
    pass
```

```dockerfile
# Dockerfile for production
FROM python:3.11-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libpq-dev \
    gcc \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY app/ app/
COPY alembic/ alembic/
COPY alembic.ini gunicorn.conf.py ./

# Create non-root user
RUN useradd --create-home appuser
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run with gunicorn
CMD ["gunicorn", "app.main:app", "-c", "gunicorn.conf.py"]
```

---

# 19. Monitoring & Observability

## 19.1 Structured Logging with Structlog

```python
# app/logging_config.py
import structlog
import logging
import sys
from typing import Any


def setup_logging(log_level: str = "INFO", json_logs: bool = True):
    """Configure structured logging for the application."""
    
    # Set up standard library logging
    logging.basicConfig(
        format="%(message)s",
        stream=sys.stdout,
        level=getattr(logging, log_level.upper()),
    )
    
    # Choose processors based on environment
    if json_logs:
        # Production: JSON output for log aggregation
        processors = [
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.JSONRenderer(),
        ]
    else:
        # Development: Pretty console output
        processors = [
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.TimeStamper(fmt="%Y-%m-%d %H:%M:%S"),
            structlog.dev.ConsoleRenderer(colors=True),
        ]
    
    structlog.configure(
        processors=processors,
        wrapper_class=structlog.make_filtering_bound_logger(
            getattr(logging, log_level.upper())
        ),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=True,
    )


# Logging middleware
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware
import uuid

class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        # Generate request ID
        request_id = str(uuid.uuid4())[:8]
        
        # Bind request info to logger context
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(
            request_id=request_id,
            path=request.url.path,
            method=request.method,
        )
        
        logger = structlog.get_logger()
        
        # Log request start
        logger.info("Request started")
        
        # Process request
        start_time = time.time()
        response = await call_next(request)
        duration_ms = (time.time() - start_time) * 1000
        
        # Log request end
        logger.info(
            "Request completed",
            status_code=response.status_code,
            duration_ms=round(duration_ms, 2),
        )
        
        # Add request ID to response headers
        response.headers["X-Request-ID"] = request_id
        
        return response
```

## 19.2 Prometheus Metrics

```python
# app/metrics.py
from prometheus_client import Counter, Histogram, Gauge, generate_latest, CONTENT_TYPE_LATEST
from fastapi import Response
import time


# Define metrics
REQUEST_COUNT = Counter(
    "http_requests_total",
    "Total HTTP requests",
    ["method", "endpoint", "status_code"]
)

REQUEST_DURATION = Histogram(
    "http_request_duration_seconds",
    "HTTP request duration",
    ["method", "endpoint"],
    buckets=[0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
)

ACTIVE_REQUESTS = Gauge(
    "http_requests_active",
    "Active HTTP requests"
)

DB_CONNECTIONS = Gauge(
    "db_connections_active",
    "Active database connections"
)


# Metrics middleware
from starlette.middleware.base import BaseHTTPMiddleware

class MetricsMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        # Skip metrics endpoint itself
        if request.url.path == "/metrics":
            return await call_next(request)
        
        # Track active requests
        ACTIVE_REQUESTS.inc()
        
        # Time the request
        start_time = time.time()
        response = await call_next(request)
        duration = time.time() - start_time
        
        # Record metrics
        endpoint = request.url.path
        method = request.method
        status_code = str(response.status_code)
        
        REQUEST_COUNT.labels(method, endpoint, status_code).inc()
        REQUEST_DURATION.labels(method, endpoint).observe(duration)
        ACTIVE_REQUESTS.dec()
        
        return response


# Metrics endpoint
@app.get("/metrics")
async def metrics():
    return Response(
        content=generate_latest(),
        media_type=CONTENT_TYPE_LATEST
    )
```

---

# 20. More Interview Questions (Extended)

## Q9: How do you handle Python's GIL in a FastAPI application?

```python
GIL_HANDLING = {
    "understanding": {
        "what_is_GIL": "Global Interpreter Lock - only one thread executes Python bytecode at a time",
        "impact": "CPU-bound tasks can't benefit from multi-threading",
        "not_affected": "I/O-bound tasks (network, file, database)",
    },
    
    "solutions": {
        "async_io": {
            "description": "Use async/await for I/O operations",
            "example": """
                async def fetch_data():
                    async with httpx.AsyncClient() as client:
                        # While waiting for response, other coroutines can run
                        response = await client.get(url)
                    return response.json()
            """,
            "when": "Network calls, database queries, file operations",
        },
        
        "multiprocessing": {
            "description": "Use multiple processes for CPU-bound work",
            "example": """
                from concurrent.futures import ProcessPoolExecutor
                import asyncio
                
                executor = ProcessPoolExecutor(max_workers=4)
                
                def cpu_intensive_task(data):
                    # Heavy computation
                    return result
                
                async def handler():
                    loop = asyncio.get_event_loop()
                    # Run in separate process
                    result = await loop.run_in_executor(
                        executor, 
                        cpu_intensive_task, 
                        data
                    )
                    return result
            """,
            "when": "Image processing, ML inference, data crunching",
        },
        
        "run_in_executor": {
            "description": "Run blocking code in thread pool",
            "example": """
                import asyncio
                
                async def handler():
                    loop = asyncio.get_event_loop()
                    # Offload to thread pool (useful for blocking I/O libraries)
                    result = await loop.run_in_executor(
                        None,  # Default executor
                        blocking_function,
                        arg1, arg2
                    )
                    return result
            """,
            "when": "Using sync libraries in async code",
        },
        
        "celery": {
            "description": "Offload heavy tasks to background workers",
            "when": "Long-running tasks, scheduled jobs",
        },
    },
    
    "best_practices": [
        "Keep request handlers async and lightweight",
        "Offload CPU-intensive work to background processes",
        "Use appropriate executor for blocking code",
        "Consider Gunicorn with multiple workers",
    ],
}
```

## Q10: Explain dependency injection in FastAPI and how to test it

```python
DEPENDENCY_INJECTION_TESTING = {
    "concept": "Replace real dependencies with test doubles during testing",
    
    "production_code": """
        # app/dependencies.py
        async def get_db():
            async with SessionLocal() as session:
                yield session
        
        async def get_current_user(
            token: str = Depends(oauth2_scheme),
            db: AsyncSession = Depends(get_db)
        ) -> User:
            user = await verify_token(token, db)
            return user
        
        # app/routes/users.py
        @router.get("/me")
        async def get_profile(
            current_user: User = Depends(get_current_user)
        ):
            return current_user
    """,
    
    "testing": """
        # tests/conftest.py
        import pytest
        from httpx import AsyncClient
        from app.main import app
        from app.dependencies import get_db, get_current_user
        
        @pytest.fixture
        def mock_user():
            return User(id=1, email="test@example.com", name="Test User")
        
        @pytest.fixture
        def mock_db():
            # In-memory database or mock
            class MockDB:
                async def execute(self, query):
                    return []
            return MockDB()
        
        @pytest.fixture
        async def client(mock_user, mock_db):
            # Override dependencies for testing
            app.dependency_overrides[get_current_user] = lambda: mock_user
            app.dependency_overrides[get_db] = lambda: mock_db
            
            async with AsyncClient(app=app, base_url="http://test") as ac:
                yield ac
            
            # Clean up overrides
            app.dependency_overrides.clear()
        
        # tests/test_users.py
        @pytest.mark.asyncio
        async def test_get_profile(client, mock_user):
            response = await client.get("/me")
            
            assert response.status_code == 200
            assert response.json()["email"] == mock_user.email
        
        @pytest.mark.asyncio
        async def test_unauthorized_without_override():
            # Remove override to test auth
            app.dependency_overrides.clear()
            
            async with AsyncClient(app=app, base_url="http://test") as ac:
                response = await ac.get("/me")
                assert response.status_code == 401
    """,
    
    "scoped_overrides": """
        # Override for specific test
        def test_specific_case():
            def get_special_user():
                return User(id=99, role='admin')
            
            with app.dependency_override(get_current_user, get_special_user):
                # This test uses the special user
                response = client.delete("/admin/users/1")
                assert response.status_code == 200
    """,
}
```

---

# 21. More Coding Challenges (Extended)

## Challenge 7: Implement a Circuit Breaker with State Persistence

```python
from enum import Enum
from datetime import datetime, timedelta
import asyncio
import redis.asyncio as redis


class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class DistributedCircuitBreaker:
    """
    Circuit breaker that works across multiple instances using Redis.
    State is shared, so if one instance opens the circuit, all instances see it.
    """
    
    def __init__(
        self,
        redis_client: redis.Redis,
        name: str,
        failure_threshold: int = 5,
        recovery_timeout: int = 30,
        half_open_max_calls: int = 3,
    ):
        self.redis = redis_client
        self.name = name
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_max_calls = half_open_max_calls
        self.key_prefix = f"circuit_breaker:{name}"
    
    async def _get_state(self) -> dict:
        data = await self.redis.hgetall(f"{self.key_prefix}:state")
        return {
            "state": CircuitState(data.get(b"state", b"closed").decode()),
            "failure_count": int(data.get(b"failure_count", 0)),
            "last_failure_time": float(data.get(b"last_failure_time", 0)),
            "half_open_calls": int(data.get(b"half_open_calls", 0)),
        }
    
    async def _set_state(self, **kwargs):
        await self.redis.hset(f"{self.key_prefix}:state", mapping={
            k: str(v.value if isinstance(v, Enum) else v)
            for k, v in kwargs.items()
        })
    
    async def can_execute(self) -> tuple[bool, CircuitState]:
        state_data = await self._get_state()
        state = state_data["state"]
        
        if state == CircuitState.CLOSED:
            return True, state
        
        if state == CircuitState.OPEN:
            # Check if recovery timeout has passed
            time_since_failure = datetime.now().timestamp() - state_data["last_failure_time"]
            
            if time_since_failure >= self.recovery_timeout:
                # Transition to half-open
                await self._set_state(
                    state=CircuitState.HALF_OPEN,
                    half_open_calls=0,
                )
                return True, CircuitState.HALF_OPEN
            
            return False, state
        
        if state == CircuitState.HALF_OPEN:
            # Allow limited calls in half-open state
            if state_data["half_open_calls"] < self.half_open_max_calls:
                await self.redis.hincrby(f"{self.key_prefix}:state", "half_open_calls", 1)
                return True, state
            
            return False, state
        
        return True, CircuitState.CLOSED
    
    async def record_success(self):
        state_data = await self._get_state()
        
        if state_data["state"] == CircuitState.HALF_OPEN:
            # After success in half-open, close the circuit
            await self._set_state(
                state=CircuitState.CLOSED,
                failure_count=0,
            )
        elif state_data["state"] == CircuitState.CLOSED:
            # Reset failure count on success
            if state_data["failure_count"] > 0:
                await self._set_state(failure_count=0)
    
    async def record_failure(self):
        state_data = await self._get_state()
        new_failure_count = state_data["failure_count"] + 1
        
        if state_data["state"] == CircuitState.HALF_OPEN:
            # Failure in half-open state reopens circuit
            await self._set_state(
                state=CircuitState.OPEN,
                last_failure_time=datetime.now().timestamp(),
            )
        elif new_failure_count >= self.failure_threshold:
            # Too many failures, open circuit
            await self._set_state(
                state=CircuitState.OPEN,
                failure_count=new_failure_count,
                last_failure_time=datetime.now().timestamp(),
            )
        else:
            # Just increment failure count
            await self.redis.hincrby(f"{self.key_prefix}:state", "failure_count", 1)
    
    async def execute(self, func, *args, **kwargs):
        can_exec, state = await self.can_execute()
        
        if not can_exec:
            raise CircuitOpenError(f"Circuit {self.name} is {state.value}")
        
        try:
            result = await func(*args, **kwargs)
            await self.record_success()
            return result
        except Exception as e:
            await self.record_failure()
            raise


class CircuitOpenError(Exception):
    pass


# Usage with FastAPI
redis_client = redis.from_url("redis://localhost:6379")

payment_circuit = DistributedCircuitBreaker(
    redis_client,
    name="payment_service",
    failure_threshold=5,
    recovery_timeout=60,
)


@app.post("/orders/{order_id}/pay")
async def process_payment(order_id: str, amount: float):
    try:
        result = await payment_circuit.execute(
            call_payment_api,
            order_id,
            amount,
        )
        return {"status": "success", "transaction_id": result}
    except CircuitOpenError:
        # Circuit is open, return a fallback response
        return {"status": "pending", "message": "Payment service temporarily unavailable"}
```

## Challenge 8: Implement Request Deduplication

```python
import hashlib
import json
from functools import wraps
from fastapi import Request, HTTPException
import redis.asyncio as redis


class RequestDeduplicator:
    """
    Prevents duplicate request processing using idempotency keys.
    Useful for payment processing, order creation, etc.
    """
    
    def __init__(
        self,
        redis_client: redis.Redis,
        ttl: int = 86400,  # 24 hours
    ):
        self.redis = redis_client
        self.ttl = ttl
    
    def generate_key(self, request: Request, body: bytes = None) -> str:
        """Generate a unique key for the request."""
        # Check for explicit idempotency key header
        idempotency_key = request.headers.get("Idempotency-Key")
        
        if idempotency_key:
            return f"idemp:{idempotency_key}"
        
        # Generate key from request content
        key_data = {
            "method": request.method,
            "path": str(request.url.path),
            "user_id": getattr(request.state, "user_id", None),
            "body_hash": hashlib.sha256(body or b"").hexdigest() if body else None,
        }
        
        key_hash = hashlib.sha256(json.dumps(key_data, sort_keys=True).encode()).hexdigest()[:16]
        return f"idemp:{request.method}:{request.url.path}:{key_hash}"
    
    async def check_and_store(
        self,
        key: str,
        response_data: dict = None,
        status: str = "processing"
    ) -> tuple[bool, dict | None]:
        """
        Check if request was already processed.
        Returns (is_duplicate, cached_response)
        """
        # Try to get existing result
        cached = await self.redis.get(key)
        
        if cached:
            data = json.loads(cached)
            if data["status"] == "completed":
                return True, data["response"]
            elif data["status"] == "processing":
                # Another request is currently processing this
                raise HTTPException(
                    status_code=409,
                    detail="Request is already being processed"
                )
        
        # Store processing status
        await self.redis.setex(
            key,
            self.ttl,
            json.dumps({"status": status, "response": None})
        )
        
        return False, None
    
    async def mark_completed(self, key: str, response: dict):
        """Mark request as completed with response."""
        await self.redis.setex(
            key,
            self.ttl,
            json.dumps({"status": "completed", "response": response})
        )
    
    async def mark_failed(self, key: str):
        """Remove key to allow retry."""
        await self.redis.delete(key)


# Decorator for idempotent endpoints
def idempotent(deduplicator: RequestDeduplicator):
    def decorator(func):
        @wraps(func)
        async def wrapper(request: Request, *args, **kwargs):
            # Get request body
            body = await request.body()
            
            # Generate idempotency key
            key = deduplicator.generate_key(request, body)
            
            # Check for duplicate
            is_duplicate, cached_response = await deduplicator.check_and_store(key)
            
            if is_duplicate:
                return cached_response
            
            try:
                # Execute the actual handler
                result = await func(request, *args, **kwargs)
                
                # Store the result
                await deduplicator.mark_completed(key, result)
                
                return result
                
            except Exception as e:
                # Allow retry on failure
                await deduplicator.mark_failed(key)
                raise
        
        return wrapper
    return decorator


# Usage
deduplicator = RequestDeduplicator(redis_client)


@app.post("/orders")
@idempotent(deduplicator)
async def create_order(request: Request, order: OrderCreate):
    """
    Create order. With Idempotency-Key header, duplicate requests
    return the same response instead of creating multiple orders.
    """
    order = await order_service.create(order)
    return {"order_id": order.id, "status": "created"}
```

---

# 22. API Versioning Strategies

## 22.1 URL Path Versioning

```python
from fastapi import FastAPI, APIRouter

app = FastAPI()

# Version 1 router
v1_router = APIRouter(prefix="/v1")

@v1_router.get("/users/{user_id}")
async def get_user_v1(user_id: int):
    return {"id": user_id, "name": "John", "version": 1}

# Version 2 router - enhanced response
v2_router = APIRouter(prefix="/v2")

@v2_router.get("/users/{user_id}")
async def get_user_v2(user_id: int):
    return {
        "id": user_id,
        "name": "John",
        "email": "john@example.com",  # Added in v2
        "profile_url": f"/users/{user_id}/profile",  # Added in v2
        "version": 2
    }

# Mount versioned routers
app.include_router(v1_router)
app.include_router(v2_router)
```

## 22.2 Header-Based Versioning

```python
from fastapi import FastAPI, Request, Depends

app = FastAPI()


def get_api_version(request: Request) -> str:
    """Extract API version from Accept header."""
    accept_header = request.headers.get("Accept", "")
    
    # Format: application/vnd.myapi.v2+json
    if "v2" in accept_header:
        return "v2"
    elif "v1" in accept_header:
        return "v1"
    
    # Default version
    return "v1"


@app.get("/users/{user_id}")
async def get_user(
    user_id: int,
    version: str = Depends(get_api_version)
):
    if version == "v2":
        return {
            "id": user_id,
            "name": "John",
            "email": "john@example.com",
            "version": 2
        }
    else:
        return {
            "id": user_id,
            "name": "John",
            "version": 1
        }
```

## 22.3 Deprecation Middleware

```python
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware
from datetime import datetime


class DeprecationMiddleware(BaseHTTPMiddleware):
    """Add deprecation warnings to old API versions."""
    
    deprecated_paths = {
        "/v1": {
            "sunset_date": "2025-06-01",
            "successor": "/v2",
        }
    }
    
    async def dispatch(self, request: Request, call_next):
        response = await call_next(request)
        
        # Check if path is deprecated
        for deprecated_prefix, info in self.deprecated_paths.items():
            if request.url.path.startswith(deprecated_prefix):
                response.headers["Deprecation"] = "true"
                response.headers["Sunset"] = info["sunset_date"]
                response.headers["Link"] = f'<{info["successor"]}>; rel="successor-version"'
                break
        
        return response


app.add_middleware(DeprecationMiddleware)
```

---

# 23. Rate Limiting with FastAPI

## 23.1 Simple Rate Limiter

```python
from fastapi import FastAPI, Request, HTTPException
from collections import defaultdict
import time
import asyncio


class RateLimiter:
    def __init__(self, requests_per_minute: int = 60):
        self.requests_per_minute = requests_per_minute
        self.requests = defaultdict(list)
        self._cleanup_task = None
    
    async def check(self, key: str) -> bool:
        now = time.time()
        minute_ago = now - 60
        
        # Remove old requests
        self.requests[key] = [
            t for t in self.requests[key] 
            if t > minute_ago
        ]
        
        if len(self.requests[key]) >= self.requests_per_minute:
            return False
        
        self.requests[key].append(now)
        return True
    
    def get_remaining(self, key: str) -> int:
        now = time.time()
        minute_ago = now - 60
        count = sum(1 for t in self.requests[key] if t > minute_ago)
        return max(0, self.requests_per_minute - count)


rate_limiter = RateLimiter(requests_per_minute=100)


@app.middleware("http")
async def rate_limit_middleware(request: Request, call_next):
    # Use IP as rate limit key (in production, consider user ID)
    key = request.client.host
    
    if not await rate_limiter.check(key):
        raise HTTPException(
            status_code=429,
            detail="Too many requests",
            headers={"Retry-After": "60"}
        )
    
    response = await call_next(request)
    
    # Add rate limit headers
    remaining = rate_limiter.get_remaining(key)
    response.headers["X-RateLimit-Limit"] = str(rate_limiter.requests_per_minute)
    response.headers["X-RateLimit-Remaining"] = str(remaining)
    
    return response
```

## 23.2 Redis-Based Rate Limiter

```python
import redis.asyncio as redis
from fastapi import Depends


class RedisRateLimiter:
    def __init__(
        self,
        redis_client: redis.Redis,
        key_prefix: str = "ratelimit"
    ):
        self.redis = redis_client
        self.key_prefix = key_prefix
    
    async def is_allowed(
        self,
        identifier: str,
        limit: int,
        window: int  # seconds
    ) -> tuple[bool, dict]:
        """
        Check if request is allowed using sliding window.
        Returns (allowed, metadata)
        """
        key = f"{self.key_prefix}:{identifier}"
        now = int(time.time())
        window_start = now - window
        
        pipe = self.redis.pipeline()
        
        # Remove old entries
        pipe.zremrangebyscore(key, 0, window_start)
        
        # Count current requests
        pipe.zcard(key)
        
        # Add current request
        pipe.zadd(key, {str(now): now})
        
        # Set expiry
        pipe.expire(key, window)
        
        results = await pipe.execute()
        request_count = results[1]
        
        allowed = request_count < limit
        
        return allowed, {
            "limit": limit,
            "remaining": max(0, limit - request_count - 1),
            "reset": now + window,
        }


# Dependency for rate limiting
async def rate_limit(
    request: Request,
    rate_limiter: RedisRateLimiter = Depends(get_rate_limiter)
):
    # Get user identifier
    user_id = getattr(request.state, "user_id", None)
    identifier = user_id or request.client.host
    
    allowed, metadata = await rate_limiter.is_allowed(
        identifier=identifier,
        limit=100,
        window=60
    )
    
    if not allowed:
        raise HTTPException(
            status_code=429,
            detail="Rate limit exceeded",
            headers={
                "X-RateLimit-Limit": str(metadata["limit"]),
                "X-RateLimit-Remaining": str(metadata["remaining"]),
                "X-RateLimit-Reset": str(metadata["reset"]),
                "Retry-After": "60",
            }
        )
    
    return metadata


# Use as dependency
@app.get("/api/resource", dependencies=[Depends(rate_limit)])
async def get_resource():
    return {"data": "resource"}
```

---

# 24. Request Context & Correlation IDs

## 24.1 Request Context Manager

```python
import contextvars
from uuid import uuid4
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware


# Context variables for request-scoped data
request_id_var: contextvars.ContextVar[str] = contextvars.ContextVar(
    "request_id", 
    default=""
)
user_id_var: contextvars.ContextVar[str] = contextvars.ContextVar(
    "user_id",
    default=""
)


class RequestContext:
    """Access current request context from anywhere."""
    
    @staticmethod
    def get_request_id() -> str:
        return request_id_var.get()
    
    @staticmethod
    def get_user_id() -> str:
        return user_id_var.get()
    
    @staticmethod
    def set_request_id(request_id: str):
        request_id_var.set(request_id)
    
    @staticmethod
    def set_user_id(user_id: str):
        user_id_var.set(user_id)


class RequestContextMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        # Generate or extract request ID
        request_id = request.headers.get(
            "X-Request-ID",
            str(uuid4())[:8]
        )
        
        # Set context variables
        token_request_id = request_id_var.set(request_id)
        
        # Extract user ID if authenticated
        user_id = getattr(request.state, "user_id", "")
        token_user_id = user_id_var.set(user_id)
        
        try:
            response = await call_next(request)
            response.headers["X-Request-ID"] = request_id
            return response
        finally:
            # Reset context
            request_id_var.reset(token_request_id)
            user_id_var.reset(token_user_id)


# Use context in any function
async def save_audit_log(action: str, details: dict):
    """Uses request context without passing parameters."""
    await db.audit_logs.insert_one({
        "request_id": RequestContext.get_request_id(),
        "user_id": RequestContext.get_user_id(),
        "action": action,
        "details": details,
        "timestamp": datetime.utcnow(),
    })


# Use in routes
@app.post("/orders")
async def create_order(order: OrderCreate):
    # RequestContext is automatically available
    logger.info(
        "Creating order",
        request_id=RequestContext.get_request_id(),
        user_id=RequestContext.get_user_id(),
    )
    
    result = await order_service.create(order)
    await save_audit_log("order_created", {"order_id": result.id})
    
    return result
```

---

# 25. Advanced Testing Patterns

## 25.1 Testing Async Code

```python
import pytest
from httpx import AsyncClient
from unittest.mock import AsyncMock, patch
from app.main import app
from app.database import get_db


@pytest.fixture
async def async_client():
    """Create async test client."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client


@pytest.fixture
def mock_db():
    """Mock database session."""
    db = AsyncMock()
    
    # Common mock methods
    db.execute = AsyncMock()
    db.commit = AsyncMock()
    db.refresh = AsyncMock()
    
    return db


@pytest.fixture
def override_db(mock_db):
    """Override database dependency."""
    async def _get_test_db():
        yield mock_db
    
    app.dependency_overrides[get_db] = _get_test_db
    yield mock_db
    app.dependency_overrides.clear()


# Test with mocked dependencies
@pytest.mark.asyncio
async def test_create_user(async_client, override_db):
    # Arrange
    user_data = {"email": "test@example.com", "name": "Test"}
    
    # Configure mock to return created user
    override_db.execute.return_value.scalar_one_or_none.return_value = None
    override_db.add = lambda x: None
    
    # Act
    response = await async_client.post("/users", json=user_data)
    
    # Assert
    assert response.status_code == 201
    assert response.json()["email"] == user_data["email"]
    override_db.commit.assert_called_once()


# Test with real database (integration test)
@pytest.fixture
async def test_db():
    """Use test database."""
    from app.database import engine, Base
    
    # Create tables
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    yield
    
    # Drop tables
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


@pytest.mark.asyncio
async def test_user_flow(async_client, test_db):
    """Integration test with real database."""
    # Create user
    response = await async_client.post("/users", json={
        "email": "integration@test.com",
        "name": "Integration Test"
    })
    assert response.status_code == 201
    user_id = response.json()["id"]
    
    # Get user
    response = await async_client.get(f"/users/{user_id}")
    assert response.status_code == 200
    assert response.json()["name"] == "Integration Test"
    
    # Update user
    response = await async_client.patch(f"/users/{user_id}", json={
        "name": "Updated Name"
    })
    assert response.status_code == 200
    
    # Delete user
    response = await async_client.delete(f"/users/{user_id}")
    assert response.status_code == 204
```

## 25.2 Testing External Services

```python
import pytest
from unittest.mock import AsyncMock, patch
import httpx


class MockResponse:
    def __init__(self, json_data, status_code=200):
        self._json_data = json_data
        self.status_code = status_code
    
    def json(self):
        return self._json_data
    
    def raise_for_status(self):
        if self.status_code >= 400:
            raise httpx.HTTPStatusError("Error", request=None, response=self)


@pytest.fixture
def mock_external_api():
    """Mock external API calls."""
    with patch("httpx.AsyncClient") as mock_client:
        mock_instance = AsyncMock()
        mock_client.return_value.__aenter__.return_value = mock_instance
        mock_client.return_value.__aexit__.return_value = None
        
        yield mock_instance


@pytest.mark.asyncio
async def test_external_service_call(async_client, mock_external_api):
    # Configure mock responses
    mock_external_api.get.return_value = MockResponse({
        "data": "from_external_api"
    })
    
    # Make request to our API that calls external service
    response = await async_client.get("/api/external-data")
    
    # Verify external API was called
    mock_external_api.get.assert_called_once()
    assert response.status_code == 200


@pytest.mark.asyncio
async def test_external_service_failure(async_client, mock_external_api):
    # Configure mock to simulate failure
    mock_external_api.get.side_effect = httpx.RequestError("Connection failed")
    
    # Our API should handle the failure gracefully
    response = await async_client.get("/api/external-data")
    
    assert response.status_code == 503
    assert "unavailable" in response.json()["detail"].lower()
```

---

# 26. More Interview Questions (Extended)

## Q11: How do you handle database transactions in FastAPI?

```python
DATABASE_TRANSACTIONS = {
    "basic_pattern": """
        from sqlalchemy.ext.asyncio import AsyncSession
        
        async def create_order_with_items(
            db: AsyncSession,
            order_data: OrderCreate,
            items: list[ItemCreate]
        ):
            async with db.begin():
                # All operations within this block are in one transaction
                order = Order(**order_data.dict())
                db.add(order)
                await db.flush()  # Get order.id
                
                for item in items:
                    db_item = OrderItem(order_id=order.id, **item.dict())
                    db.add(db_item)
                
                # Commit happens automatically if no exception
            
            await db.refresh(order)
            return order
    """,
    
    "manual_transaction": """
        async def transfer_funds(
            db: AsyncSession,
            from_account_id: int,
            to_account_id: int,
            amount: float
        ):
            try:
                # Start transaction
                async with db.begin():
                    from_account = await db.get(Account, from_account_id)
                    to_account = await db.get(Account, to_account_id)
                    
                    if from_account.balance < amount:
                        raise ValueError("Insufficient funds")
                    
                    from_account.balance -= amount
                    to_account.balance += amount
                    
                    # Log the transfer
                    transfer = Transfer(
                        from_id=from_account_id,
                        to_id=to_account_id,
                        amount=amount
                    )
                    db.add(transfer)
                    
            except Exception as e:
                # Transaction is automatically rolled back
                raise HTTPException(status_code=400, detail=str(e))
    """,
    
    "nested_transactions": """
        # Savepoints for nested transactions
        async def complex_operation(db: AsyncSession):
            async with db.begin():
                # Main transaction
                await do_step_1(db)
                
                try:
                    # Nested transaction (savepoint)
                    async with db.begin_nested():
                        await do_optional_step(db)
                except Exception:
                    # Only savepoint is rolled back
                    pass
                
                await do_step_2(db)
                # Main transaction commits
    """,
}
```

## Q12: Explain Python's asyncio event loop

```python
ASYNCIO_EVENT_LOOP = {
    "concept": """
        The event loop is the core of asyncio. It:
        1. Runs async tasks concurrently (not in parallel)
        2. Manages I/O operations without blocking
        3. Schedules callbacks and coroutines
    """,
    
    "how_it_works": """
        import asyncio
        
        async def fetch_data(url: str):
            # When we await, control returns to event loop
            async with httpx.AsyncClient() as client:
                response = await client.get(url)  # I/O wait
                return response.json()
        
        async def main():
            # Event loop runs all these concurrently
            results = await asyncio.gather(
                fetch_data("https://api1.com"),
                fetch_data("https://api2.com"),
                fetch_data("https://api3.com"),
            )
            # All complete in time of slowest, not sum of all
    """,
    
    "common_patterns": {
        "gather": "Run multiple coroutines concurrently and wait for all",
        "create_task": "Schedule coroutine to run soon",
        "wait": "Wait for multiple tasks with timeout or first completion",
        "shield": "Protect a coroutine from cancellation",
    },
    
    "pitfalls": [
        "Don't use time.sleep() - use asyncio.sleep()",
        "Don't block the event loop with CPU-bound work",
        "Use run_in_executor() for blocking I/O",
        "Be careful with async generator cleanup",
    ],
    
    "example_tasks": """
        async def background_tasks():
            # Create tasks that run in background
            task1 = asyncio.create_task(periodic_cleanup())
            task2 = asyncio.create_task(health_check())
            
            # Tasks are running, continue with other work
            await process_requests()
            
            # Cancel background tasks on shutdown
            task1.cancel()
            task2.cancel()
            
            await asyncio.gather(task1, task2, return_exceptions=True)
    """,
}
```

---

# 27. More Coding Challenges (Extended)

## Challenge 9: Implement an Async Task Queue

```python
import asyncio
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Callable, Any
import uuid


class TaskStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"


@dataclass
class Task:
    id: str
    func: Callable
    args: tuple
    kwargs: dict
    status: TaskStatus
    result: Any = None
    error: str = None
    created_at: datetime = None
    started_at: datetime = None
    completed_at: datetime = None


class AsyncTaskQueue:
    def __init__(self, max_workers: int = 5):
        self.queue: asyncio.Queue = asyncio.Queue()
        self.tasks: dict[str, Task] = {}
        self.max_workers = max_workers
        self.workers: list[asyncio.Task] = []
        self._running = False
    
    async def start(self):
        """Start the worker pool."""
        self._running = True
        for i in range(self.max_workers):
            worker = asyncio.create_task(self._worker(f"worker-{i}"))
            self.workers.append(worker)
    
    async def stop(self):
        """Stop all workers gracefully."""
        self._running = False
        
        # Wait for queue to empty
        await self.queue.join()
        
        # Cancel workers
        for worker in self.workers:
            worker.cancel()
        
        await asyncio.gather(*self.workers, return_exceptions=True)
    
    async def submit(
        self,
        func: Callable,
        *args,
        **kwargs
    ) -> str:
        """Submit a task and return its ID."""
        task_id = str(uuid.uuid4())[:8]
        
        task = Task(
            id=task_id,
            func=func,
            args=args,
            kwargs=kwargs,
            status=TaskStatus.PENDING,
            created_at=datetime.now(),
        )
        
        self.tasks[task_id] = task
        await self.queue.put(task)
        
        return task_id
    
    def get_status(self, task_id: str) -> Task | None:
        """Get task status."""
        return self.tasks.get(task_id)
    
    async def wait_for(self, task_id: str, timeout: float = None) -> Any:
        """Wait for task to complete and return result."""
        start = datetime.now()
        
        while True:
            task = self.tasks.get(task_id)
            if not task:
                raise ValueError(f"Task {task_id} not found")
            
            if task.status == TaskStatus.COMPLETED:
                return task.result
            
            if task.status == TaskStatus.FAILED:
                raise Exception(task.error)
            
            if timeout:
                elapsed = (datetime.now() - start).total_seconds()
                if elapsed > timeout:
                    raise TimeoutError(f"Task {task_id} timed out")
            
            await asyncio.sleep(0.1)
    
    async def _worker(self, name: str):
        """Worker coroutine that processes tasks."""
        while self._running:
            try:
                # Get task with timeout to allow shutdown
                try:
                    task = await asyncio.wait_for(
                        self.queue.get(),
                        timeout=1.0
                    )
                except asyncio.TimeoutError:
                    continue
                
                # Update status
                task.status = TaskStatus.RUNNING
                task.started_at = datetime.now()
                
                try:
                    # Execute the task
                    if asyncio.iscoroutinefunction(task.func):
                        result = await task.func(*task.args, **task.kwargs)
                    else:
                        # Run sync function in executor
                        loop = asyncio.get_event_loop()
                        result = await loop.run_in_executor(
                            None,
                            lambda: task.func(*task.args, **task.kwargs)
                        )
                    
                    task.result = result
                    task.status = TaskStatus.COMPLETED
                    
                except Exception as e:
                    task.error = str(e)
                    task.status = TaskStatus.FAILED
                
                finally:
                    task.completed_at = datetime.now()
                    self.queue.task_done()
                    
            except asyncio.CancelledError:
                break


# Usage
queue = AsyncTaskQueue(max_workers=3)


@app.on_event("startup")
async def start_queue():
    await queue.start()


@app.on_event("shutdown")
async def stop_queue():
    await queue.stop()


@app.post("/tasks")
async def create_task(task_type: str, data: dict):
    task_id = await queue.submit(process_task, task_type, data)
    return {"task_id": task_id}


@app.get("/tasks/{task_id}")
async def get_task(task_id: str):
    task = queue.get_status(task_id)
    if not task:
        raise HTTPException(status_code=404)
    
    return {
        "id": task.id,
        "status": task.status.value,
        "result": task.result,
        "error": task.error,
    }
```

## Challenge 10: Implement a Webhook Delivery System

```python
import asyncio
import hashlib
import hmac
import httpx
from datetime import datetime
from enum import Enum


class WebhookDeliveryStatus(Enum):
    PENDING = "pending"
    DELIVERED = "delivered"
    FAILED = "failed"
    RETRYING = "retrying"


class WebhookDelivery:
    def __init__(self, id: str, url: str, payload: dict, secret: str):
        self.id = id
        self.url = url
        self.payload = payload
        self.secret = secret
        self.status = WebhookDeliveryStatus.PENDING
        self.attempts = 0
        self.last_error: str | None = None
        self.delivered_at: datetime | None = None


class WebhookDeliverySystem:
    MAX_ATTEMPTS = 5
    RETRY_DELAYS = [5, 30, 60, 300, 900]  # seconds
    
    def __init__(self):
        self.pending: asyncio.Queue = asyncio.Queue()
        self.deliveries: dict[str, WebhookDelivery] = {}
        self._running = False
    
    async def start(self, workers: int = 3):
        self._running = True
        for _ in range(workers):
            asyncio.create_task(self._worker())
    
    def sign_payload(self, payload: str, secret: str) -> str:
        """Generate HMAC signature for payload."""
        return hmac.new(
            secret.encode(),
            payload.encode(),
            hashlib.sha256
        ).hexdigest()
    
    async def send(
        self,
        webhook_id: str,
        url: str,
        payload: dict,
        secret: str
    ) -> str:
        """Queue a webhook for delivery."""
        delivery = WebhookDelivery(
            id=webhook_id,
            url=url,
            payload=payload,
            secret=secret
        )
        
        self.deliveries[webhook_id] = delivery
        await self.pending.put(delivery)
        
        return webhook_id
    
    async def _worker(self):
        while self._running:
            try:
                delivery = await asyncio.wait_for(
                    self.pending.get(),
                    timeout=1.0
                )
            except asyncio.TimeoutError:
                continue
            
            await self._deliver(delivery)
            self.pending.task_done()
    
    async def _deliver(self, delivery: WebhookDelivery):
        """Attempt to deliver a webhook."""
        import json
        
        payload_str = json.dumps(delivery.payload)
        signature = self.sign_payload(payload_str, delivery.secret)
        
        headers = {
            "Content-Type": "application/json",
            "X-Webhook-Signature": signature,
            "X-Webhook-ID": delivery.id,
        }
        
        delivery.attempts += 1
        delivery.status = WebhookDeliveryStatus.RETRYING
        
        try:
            async with httpx.AsyncClient() as client:
                response = await client.post(
                    delivery.url,
                    content=payload_str,
                    headers=headers,
                    timeout=30.0
                )
                
                response.raise_for_status()
                
                delivery.status = WebhookDeliveryStatus.DELIVERED
                delivery.delivered_at = datetime.now()
                
        except Exception as e:
            delivery.last_error = str(e)
            
            if delivery.attempts < self.MAX_ATTEMPTS:
                # Schedule retry
                delay = self.RETRY_DELAYS[delivery.attempts - 1]
                await asyncio.sleep(delay)
                await self.pending.put(delivery)
            else:
                delivery.status = WebhookDeliveryStatus.FAILED
    
    def get_status(self, webhook_id: str) -> dict | None:
        delivery = self.deliveries.get(webhook_id)
        if not delivery:
            return None
        
        return {
            "id": delivery.id,
            "status": delivery.status.value,
            "attempts": delivery.attempts,
            "last_error": delivery.last_error,
            "delivered_at": delivery.delivered_at,
        }


# Usage in FastAPI
webhook_system = WebhookDeliverySystem()


@app.on_event("startup")
async def start_webhooks():
    await webhook_system.start(workers=5)


async def trigger_webhook(event_type: str, data: dict):
    """Called when events occur to notify subscribers."""
    # Get webhook subscriptions from database
    subscriptions = await get_active_subscriptions(event_type)
    
    for sub in subscriptions:
        await webhook_system.send(
            webhook_id=f"{event_type}:{uuid.uuid4().hex[:8]}",
            url=sub.url,
            payload={
                "event": event_type,
                "data": data,
                "timestamp": datetime.now().isoformat(),
            },
            secret=sub.secret
        )
```

---

**🎉 Part 4 Complete: Python & FastAPI (Fully Extended)**

**Topics Covered:**
- Python Type Hints & Decorators
- Async/Await & Asyncio
- FastAPI Application Structure
- Pydantic Models & Validation
- Dependency Injection
- Error Handling
- HTTPX API Integration
- OpenAI SDK Integration
- Testing with pytest
- SQLAlchemy Async ORM
- Custom Middleware
- Background Tasks & Celery
- File Uploads
- Docker Deployment
- WebSockets in FastAPI
- GraphQL with Strawberry
- DataLoaders for N+1 Prevention
- Redis Caching
- Response Caching Middleware
- Advanced Python Patterns (Singleton, Factory, Repository)
- OAuth2 with JWT
- Role-Based Access Control (RBAC)
- Database Migrations with Alembic
- Production Deployment (Gunicorn, Docker)
- Monitoring & Observability (Structured Logging, Prometheus)
- API Versioning Strategies
- Rate Limiting
- Request Context & Correlation IDs
- Advanced Testing Patterns
- 12+ Interview Questions
- 10+ Coding Challenges

**Next: Part 5 - DevOps, Deployment & System Design**

---

# 17. Advanced Async Patterns in Python

## 17.1 Concurrency Control

```python
import asyncio
from asyncio import Semaphore, Lock, Event
from typing import List, Any
from dataclasses import dataclass
from functools import wraps

class ConcurrencyController:
    """Control concurrent access to resources"""
    
    def __init__(self, max_concurrent: int = 10):
        self.semaphore = Semaphore(max_concurrent)
        self.lock = Lock()
        self.active_count = 0
        self.total_processed = 0
    
    async def acquire(self):
        await self.semaphore.acquire()
        async with self.lock:
            self.active_count += 1
    
    async def release(self):
        async with self.lock:
            self.active_count -= 1
            self.total_processed += 1
        self.semaphore.release()
    
    @property
    async def stats(self) -> dict:
        async with self.lock:
            return {
                "active": self.active_count,
                "processed": self.total_processed,
            }


def rate_limited(max_calls: int, period: float):
    """Decorator for rate limiting async functions"""
    semaphore = Semaphore(max_calls)
    
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            await semaphore.acquire()
            try:
                return await func(*args, **kwargs)
            finally:
                asyncio.create_task(release_after(period))
        
        async def release_after(delay: float):
            await asyncio.sleep(delay)
            semaphore.release()
        
        return wrapper
    return decorator


# Usage
@rate_limited(max_calls=10, period=1.0)  # 10 calls per second
async def call_external_api(data: dict) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.post("https://api.example.com/data", json=data)
        return response.json()


class BatchProcessor:
    """Process items in batches with controlled concurrency"""
    
    def __init__(
        self, 
        batch_size: int = 100,
        max_concurrent_batches: int = 5,
        process_fn: callable = None
    ):
        self.batch_size = batch_size
        self.semaphore = Semaphore(max_concurrent_batches)
        self.process_fn = process_fn
    
    async def process_all(self, items: List[Any]) -> List[Any]:
        """Process all items in batches with controlled concurrency"""
        batches = [
            items[i:i + self.batch_size] 
            for i in range(0, len(items), self.batch_size)
        ]
        
        results = await asyncio.gather(*[
            self._process_batch(batch) for batch in batches
        ])
        
        # Flatten results
        return [item for batch_result in results for item in batch_result]
    
    async def _process_batch(self, batch: List[Any]) -> List[Any]:
        async with self.semaphore:
            return await asyncio.gather(*[
                self.process_fn(item) for item in batch
            ])


# Usage
async def process_user(user_id: int) -> dict:
    # Simulated processing
    await asyncio.sleep(0.1)
    return {"user_id": user_id, "status": "processed"}

processor = BatchProcessor(
    batch_size=50,
    max_concurrent_batches=3,
    process_fn=process_user
)

user_ids = list(range(1000))
results = await processor.process_all(user_ids)
```

## 17.2 Async Context Managers

```python
from contextlib import asynccontextmanager
from typing import AsyncGenerator

@asynccontextmanager
async def managed_transaction(db_session):
    """Async context manager for database transactions"""
    async with db_session.begin() as transaction:
        try:
            yield transaction
            await transaction.commit()
        except Exception:
            await transaction.rollback()
            raise


@asynccontextmanager
async def timed_operation(
    name: str, 
    timeout: float = 30.0
) -> AsyncGenerator[None, None]:
    """Context manager with timeout and timing"""
    start = asyncio.get_event_loop().time()
    
    try:
        async with asyncio.timeout(timeout):
            yield
    finally:
        elapsed = asyncio.get_event_loop().time() - start
        print(f"{name} completed in {elapsed:.2f}s")


# Usage
async def complex_operation():
    async with timed_operation("complex_op", timeout=10.0):
        async with managed_transaction(db_session):
            await perform_database_operations()


class ResourcePool:
    """Generic async resource pool"""
    
    def __init__(self, factory, size: int = 10):
        self.factory = factory
        self.size = size
        self._pool: asyncio.Queue = asyncio.Queue(maxsize=size)
        self._initialized = False
    
    async def initialize(self):
        if self._initialized:
            return
        
        for _ in range(self.size):
            resource = await self.factory()
            await self._pool.put(resource)
        
        self._initialized = True
    
    @asynccontextmanager
    async def acquire(self):
        """Acquire a resource from the pool"""
        if not self._initialized:
            await self.initialize()
        
        resource = await self._pool.get()
        try:
            yield resource
        finally:
            await self._pool.put(resource)
    
    async def close(self):
        """Close all resources in the pool"""
        while not self._pool.empty():
            resource = await self._pool.get()
            if hasattr(resource, 'close'):
                await resource.close()


# Usage
async def create_http_client():
    return httpx.AsyncClient(timeout=30.0)

client_pool = ResourcePool(create_http_client, size=20)

async with client_pool.acquire() as client:
    response = await client.get("https://api.example.com/data")
```

---

# 18. Connection Management Patterns

## 18.1 Database Connection Pool

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import NullPool, QueuePool
from contextlib import asynccontextmanager

class DatabaseManager:
    """Manage database connections with proper pooling"""
    
    def __init__(
        self,
        database_url: str,
        pool_size: int = 20,
        max_overflow: int = 10,
        pool_timeout: float = 30.0,
        pool_recycle: int = 1800,
    ):
        self.engine = create_async_engine(
            database_url,
            poolclass=QueuePool,
            pool_size=pool_size,
            max_overflow=max_overflow,
            pool_timeout=pool_timeout,
            pool_recycle=pool_recycle,  # Recycle connections after 30 min
            pool_pre_ping=True,  # Check connection health before use
            echo=False,
        )
        
        self.async_session_factory = sessionmaker(
            bind=self.engine,
            class_=AsyncSession,
            expire_on_commit=False,
            autoflush=False,
        )
    
    @asynccontextmanager
    async def session(self) -> AsyncSession:
        """Get a database session with automatic cleanup"""
        session = self.async_session_factory()
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
    
    @asynccontextmanager
    async def read_only_session(self) -> AsyncSession:
        """Get a read-only session (no commit)"""
        session = self.async_session_factory()
        try:
            yield session
        finally:
            await session.close()
    
    async def health_check(self) -> bool:
        """Check database connectivity"""
        try:
            async with self.session() as session:
                await session.execute(text("SELECT 1"))
            return True
        except Exception:
            return False
    
    async def get_pool_status(self) -> dict:
        """Get connection pool statistics"""
        return {
            "pool_size": self.engine.pool.size(),
            "checked_in": self.engine.pool.checkedin(),
            "checked_out": self.engine.pool.checkedout(),
            "overflow": self.engine.pool.overflow(),
        }
    
    async def close(self):
        """Close all connections"""
        await self.engine.dispose()


# FastAPI integration
db_manager = DatabaseManager(
    database_url=settings.DATABASE_URL,
    pool_size=20,
    max_overflow=10,
)

async def get_db() -> AsyncSession:
    async with db_manager.session() as session:
        yield session

@app.on_event("startup")
async def startup():
    # Verify database connectivity
    if not await db_manager.health_check():
        raise RuntimeError("Database not available")

@app.on_event("shutdown")
async def shutdown():
    await db_manager.close()
```

## 18.2 Redis Connection Management

```python
import redis.asyncio as redis
from typing import Optional

class RedisManager:
    """Manage Redis connections with connection pooling"""
    
    def __init__(
        self,
        url: str,
        max_connections: int = 50,
        socket_timeout: float = 5.0,
        socket_connect_timeout: float = 5.0,
    ):
        self.pool = redis.ConnectionPool.from_url(
            url,
            max_connections=max_connections,
            socket_timeout=socket_timeout,
            socket_connect_timeout=socket_connect_timeout,
            decode_responses=True,
        )
        self._client: Optional[redis.Redis] = None
    
    @property
    def client(self) -> redis.Redis:
        if self._client is None:
            self._client = redis.Redis(connection_pool=self.pool)
        return self._client
    
    async def health_check(self) -> bool:
        try:
            await self.client.ping()
            return True
        except Exception:
            return False
    
    async def get_pool_stats(self) -> dict:
        return {
            "max_connections": self.pool.max_connections,
            "current_connections": len(self.pool._in_use_connections),
            "available_connections": len(self.pool._available_connections),
        }
    
    async def close(self):
        if self._client:
            await self._client.close()
        await self.pool.disconnect()


# Caching decorator using Redis
def cache(ttl: int = 300, prefix: str = "cache"):
    """Caching decorator for async functions"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Generate cache key
            key_parts = [prefix, func.__name__] + [str(a) for a in args]
            key_parts.extend(f"{k}:{v}" for k, v in sorted(kwargs.items()))
            cache_key = ":".join(key_parts)
            
            # Try to get from cache
            cached = await redis_manager.client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Execute function and cache result
            result = await func(*args, **kwargs)
            await redis_manager.client.setex(
                cache_key, 
                ttl, 
                json.dumps(result)
            )
            
            return result
        
        return wrapper
    return decorator


# Usage
@cache(ttl=600, prefix="users")
async def get_user_profile(user_id: int) -> dict:
    async with db_manager.session() as session:
        user = await session.get(User, user_id)
        return user.to_dict()
```

---

# 19. Error Handling Patterns

## 19.1 Comprehensive Error Handling

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
from pydantic import BaseModel, ValidationError
from typing import Optional, Dict, Any
import traceback
import logging

logger = logging.getLogger(__name__)


class ErrorResponse(BaseModel):
    error_code: str
    message: str
    details: Optional[Dict[str, Any]] = None
    request_id: Optional[str] = None


class AppError(Exception):
    """Base application error"""
    
    def __init__(
        self,
        error_code: str,
        message: str,
        status_code: int = 500,
        details: Optional[Dict[str, Any]] = None,
    ):
        self.error_code = error_code
        self.message = message
        self.status_code = status_code
        self.details = details
        super().__init__(message)
    
    def to_response(self, request_id: Optional[str] = None) -> ErrorResponse:
        return ErrorResponse(
            error_code=self.error_code,
            message=self.message,
            details=self.details,
            request_id=request_id,
        )


class NotFoundError(AppError):
    def __init__(self, resource: str, identifier: Any):
        super().__init__(
            error_code="NOT_FOUND",
            message=f"{resource} not found",
            status_code=404,
            details={"resource": resource, "identifier": str(identifier)},
        )


class ValidationError(AppError):
    def __init__(self, field: str, message: str):
        super().__init__(
            error_code="VALIDATION_ERROR",
            message=message,
            status_code=422,
            details={"field": field},
        )


class RateLimitError(AppError):
    def __init__(self, retry_after: int = 60):
        super().__init__(
            error_code="RATE_LIMITED",
            message="Too many requests. Please try again later.",
            status_code=429,
            details={"retry_after": retry_after},
        )


class AuthenticationError(AppError):
    def __init__(self, message: str = "Authentication required"):
        super().__init__(
            error_code="UNAUTHORIZED",
            message=message,
            status_code=401,
        )


class AuthorizationError(AppError):
    def __init__(self, message: str = "Access denied"):
        super().__init__(
            error_code="FORBIDDEN",
            message=message,
            status_code=403,
        )


def setup_error_handlers(app: FastAPI):
    """Configure global error handlers"""
    
    @app.exception_handler(AppError)
    async def app_error_handler(request: Request, exc: AppError):
        request_id = getattr(request.state, "request_id", None)
        
        logger.warning(
            f"Application error: {exc.error_code}",
            extra={
                "error_code": exc.error_code,
                "message": exc.message,
                "request_id": request_id,
            }
        )
        
        return JSONResponse(
            status_code=exc.status_code,
            content=exc.to_response(request_id).dict(),
        )
    
    @app.exception_handler(ValidationError)
    async def validation_error_handler(request: Request, exc: ValidationError):
        request_id = getattr(request.state, "request_id", None)
        
        errors = []
        for error in exc.errors():
            errors.append({
                "field": ".".join(str(loc) for loc in error["loc"]),
                "message": error["msg"],
                "type": error["type"],
            })
        
        return JSONResponse(
            status_code=422,
            content=ErrorResponse(
                error_code="VALIDATION_ERROR",
                message="Request validation failed",
                details={"errors": errors},
                request_id=request_id,
            ).dict(),
        )
    
    @app.exception_handler(HTTPException)
    async def http_exception_handler(request: Request, exc: HTTPException):
        request_id = getattr(request.state, "request_id", None)
        
        return JSONResponse(
            status_code=exc.status_code,
            content=ErrorResponse(
                error_code=f"HTTP_{exc.status_code}",
                message=exc.detail,
                request_id=request_id,
            ).dict(),
        )
    
    @app.exception_handler(Exception)
    async def unhandled_exception_handler(request: Request, exc: Exception):
        request_id = getattr(request.state, "request_id", None)
        
        logger.exception(
            f"Unhandled exception: {exc}",
            extra={"request_id": request_id}
        )
        
        # Don't expose internal errors in production
        return JSONResponse(
            status_code=500,
            content=ErrorResponse(
                error_code="INTERNAL_ERROR",
                message="An unexpected error occurred",
                request_id=request_id,
            ).dict(),
        )
```

---

# 20. More Interview Questions (Extended)

## Q13: How do you implement graceful shutdown in Python async applications?

```python
GRACEFUL_SHUTDOWN = {
    "concept": "Properly handle in-flight requests before stopping",
    
    "implementation": '''
import signal
import asyncio
from contextlib import asynccontextmanager

class GracefulShutdown:
    def __init__(self):
        self.shutdown_event = asyncio.Event()
        self.active_tasks: set = set()
    
    def register_task(self, task: asyncio.Task):
        self.active_tasks.add(task)
        task.add_done_callback(self.active_tasks.discard)
    
    async def wait_for_shutdown(self, timeout: float = 30.0):
        """Wait for all tasks to complete with timeout"""
        self.shutdown_event.set()
        
        if self.active_tasks:
            done, pending = await asyncio.wait(
                self.active_tasks,
                timeout=timeout
            )
            
            # Cancel remaining tasks
            for task in pending:
                task.cancel()
                try:
                    await task
                except asyncio.CancelledError:
                    pass

shutdown_manager = GracefulShutdown()

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Setup signal handlers
    loop = asyncio.get_event_loop()
    
    def handle_signal(sig):
        print(f"Received signal {sig.name}")
        shutdown_manager.shutdown_event.set()
    
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(
            sig, 
            lambda s=sig: handle_signal(s)
        )
    
    yield
    
    # Graceful shutdown
    print("Starting graceful shutdown...")
    await shutdown_manager.wait_for_shutdown(timeout=30)
    print("Shutdown complete")

app = FastAPI(lifespan=lifespan)
    ''',
    
    "key_points": [
        "Handle SIGTERM and SIGINT signals",
        "Track active connections/tasks",
        "Wait for in-flight requests with timeout",
        "Cancel remaining tasks cleanly",
    ],
}
```

## Q14: Explain Python's asyncio.gather vs asyncio.wait

```python
GATHER_VS_WAIT = {
    "asyncio.gather": {
        "description": "Run awaitables concurrently, return results in order",
        "use_when": "You want all results in a specific order",
        "example": '''
async def fetch_all_users():
    results = await asyncio.gather(
        get_user(1),
        get_user(2),
        get_user(3),
        return_exceptions=True  # Don't let one failure fail all
    )
    
    # Results are in same order as inputs
    for i, result in enumerate(results, 1):
        if isinstance(result, Exception):
            print(f"User {i} failed: {result}")
        else:
            print(f"User {i}: {result}")
        ''',
    },
    
    "asyncio.wait": {
        "description": "Run awaitables, return done and pending sets",
        "use_when": "You need more control over completion",
        "example": '''
async def fetch_with_timeout():
    tasks = [
        asyncio.create_task(get_user(1)),
        asyncio.create_task(get_user(2)),
        asyncio.create_task(get_user(3)),
    ]
    
    done, pending = await asyncio.wait(
        tasks,
        timeout=5.0,
        return_when=asyncio.FIRST_COMPLETED  # or ALL_COMPLETED
    )
    
    # Cancel remaining tasks
    for task in pending:
        task.cancel()
    
    # Process completed tasks
    for task in done:
        try:
            result = task.result()
            print(f"Completed: {result}")
        except Exception as e:
            print(f"Failed: {e}")
        ''',
    },
    
    "asyncio.as_completed": {
        "description": "Iterate over awaitables as they complete",
        "use_when": "Process results as soon as available",
        "example": '''
async def fetch_first_available():
    tasks = [get_user(i) for i in range(10)]
    
    for coro in asyncio.as_completed(tasks):
        result = await coro
        print(f"Received: {result}")
        # Can break early if needed
        ''',
    },
}
```

---

# 21. More Coding Challenges (Extended)

## Challenge 11: Implement an Async Retry Decorator

```python
import asyncio
from functools import wraps
from typing import Type, Tuple, Callable, Any
import random

def async_retry(
    max_retries: int = 3,
    exceptions: Tuple[Type[Exception], ...] = (Exception,),
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    exponential: bool = True,
    jitter: bool = True,
    on_retry: Callable[[Exception, int], None] = None,
):
    """
    Async retry decorator with exponential backoff
    
    Args:
        max_retries: Maximum number of retry attempts
        exceptions: Tuple of exceptions to catch and retry
        base_delay: Initial delay between retries
        max_delay: Maximum delay between retries
        exponential: Use exponential backoff
        jitter: Add random jitter to delays
        on_retry: Callback function called on each retry
    """
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        async def wrapper(*args: Any, **kwargs: Any) -> Any:
            last_exception = None
            
            for attempt in range(max_retries + 1):
                try:
                    return await func(*args, **kwargs)
                except exceptions as e:
                    last_exception = e
                    
                    if attempt == max_retries:
                        break
                    
                    # Calculate delay
                    if exponential:
                        delay = min(base_delay * (2 ** attempt), max_delay)
                    else:
                        delay = base_delay
                    
                    if jitter:
                        delay = delay * (0.5 + random.random())
                    
                    # Call retry callback if provided
                    if on_retry:
                        on_retry(e, attempt + 1)
                    
                    await asyncio.sleep(delay)
            
            raise last_exception
        
        return wrapper
    return decorator


# Usage
@async_retry(
    max_retries=5,
    exceptions=(ConnectionError, TimeoutError),
    base_delay=1.0,
    exponential=True,
    on_retry=lambda e, attempt: print(f"Retry {attempt}: {e}")
)
async def fetch_data(url: str) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.get(url, timeout=10.0)
        response.raise_for_status()
        return response.json()
```

## Challenge 12: Implement a Python Circuit Breaker

```python
import asyncio
from enum import Enum
from dataclasses import dataclass
from typing import Callable, Any
from datetime import datetime, timedelta

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


@dataclass
class CircuitStats:
    failures: int = 0
    successes: int = 0
    last_failure_time: datetime = None
    total_calls: int = 0


class AsyncCircuitBreaker:
    """Circuit breaker pattern for async functions"""
    
    def __init__(
        self,
        failure_threshold: int = 5,
        success_threshold: int = 3,
        timeout: float = 30.0,
        half_open_max_calls: int = 3,
    ):
        self.failure_threshold = failure_threshold
        self.success_threshold = success_threshold
        self.timeout = timeout
        self.half_open_max_calls = half_open_max_calls
        
        self._state = CircuitState.CLOSED
        self._stats = CircuitStats()
        self._lock = asyncio.Lock()
        self._half_open_calls = 0
    
    @property
    def state(self) -> CircuitState:
        return self._state
    
    async def _should_allow_request(self) -> bool:
        async with self._lock:
            if self._state == CircuitState.CLOSED:
                return True
            
            if self._state == CircuitState.OPEN:
                # Check if timeout has passed
                if self._stats.last_failure_time:
                    elapsed = datetime.now() - self._stats.last_failure_time
                    if elapsed > timedelta(seconds=self.timeout):
                        self._state = CircuitState.HALF_OPEN
                        self._half_open_calls = 0
                        return True
                return False
            
            if self._state == CircuitState.HALF_OPEN:
                if self._half_open_calls < self.half_open_max_calls:
                    self._half_open_calls += 1
                    return True
                return False
        
        return False
    
    async def _record_success(self):
        async with self._lock:
            self._stats.successes += 1
            self._stats.total_calls += 1
            
            if self._state == CircuitState.HALF_OPEN:
                if self._stats.successes >= self.success_threshold:
                    self._state = CircuitState.CLOSED
                    self._stats = CircuitStats()
    
    async def _record_failure(self, error: Exception):
        async with self._lock:
            self._stats.failures += 1
            self._stats.total_calls += 1
            self._stats.last_failure_time = datetime.now()
            
            if self._state == CircuitState.HALF_OPEN:
                self._state = CircuitState.OPEN
            elif self._stats.failures >= self.failure_threshold:
                self._state = CircuitState.OPEN
    
    async def call(self, func: Callable, *args, **kwargs) -> Any:
        if not await self._should_allow_request():
            raise CircuitOpenError(
                f"Circuit is {self._state.value}. "
                f"Failures: {self._stats.failures}"
            )
        
        try:
            result = await func(*args, **kwargs)
            await self._record_success()
            return result
        except Exception as e:
            await self._record_failure(e)
            raise
    
    def __call__(self, func: Callable) -> Callable:
        """Decorator usage"""
        @wraps(func)
        async def wrapper(*args, **kwargs):
            return await self.call(func, *args, **kwargs)
        return wrapper


class CircuitOpenError(Exception):
    pass


# Usage
external_api_breaker = AsyncCircuitBreaker(
    failure_threshold=5,
    success_threshold=2,
    timeout=60.0,
)

@external_api_breaker
async def call_external_service(data: dict) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://external-api.com/endpoint",
            json=data,
            timeout=10.0
        )
        return response.json()
```

---

**🎉 Part 4 Complete: Python & FastAPI (Fully Extended)**

**Topics Covered:**
- Python Type Hints & Decorators
- Async/Await & Asyncio
- FastAPI Application Structure
- Pydantic Models & Validation
- Dependency Injection
- Error Handling
- HTTPX API Integration
- OpenAI SDK Integration
- Testing with pytest
- SQLAlchemy Async ORM
- Custom Middleware
- Background Tasks & Celery
- File Uploads
- Docker Deployment
- WebSockets in FastAPI
- GraphQL with Strawberry
- DataLoaders for N+1 Prevention
- Redis Caching
- Response Caching Middleware
- Advanced Python Patterns (Singleton, Factory, Repository)
- OAuth2 with JWT
- Role-Based Access Control (RBAC)
- Database Migrations with Alembic
- Production Deployment (Gunicorn, Docker)
- Monitoring & Observability (Structured Logging, Prometheus)
- API Versioning Strategies
- Rate Limiting
- Request Context & Correlation IDs
- Advanced Testing Patterns
- Advanced Async Patterns (Concurrency Control, Batching)
- Connection Management Patterns
- Comprehensive Error Handling
- 14+ Interview Questions
- 12+ Coding Challenges

**Next: Part 5 - DevOps, Deployment & System Design**

---

# Appendix A: Python Fundamentals for Backend Developers

## A.1 Python vs JavaScript - Key Differences

```python
"""
If you're coming from JavaScript/Node.js, here are the key differences:

SYNTAX DIFFERENCES:
┌────────────────────┬─────────────────────┬─────────────────────┐
│ Concept            │ JavaScript          │ Python              │
├────────────────────┼─────────────────────┼─────────────────────┤
│ Variables          │ let/const name =    │ name =              │
│ Print              │ console.log()       │ print()             │
│ Strings            │ "text" or 'text'    │ "text" or 'text'    │
│ Template strings   │ `Hello ${name}`     │ f"Hello {name}"     │
│ Null               │ null                │ None                │
│ Boolean            │ true/false          │ True/False          │
│ Comments           │ // or /* */         │ # or ''' '''        │
│ Functions          │ function name()     │ def name():         │
│ Arrow functions    │ (x) => x * 2        │ lambda x: x * 2     │
│ Classes            │ class Name {}       │ class Name:         │
│ Import             │ import/require      │ import/from         │
│ Async function     │ async function()    │ async def():        │
│ Try/Catch          │ try/catch/finally   │ try/except/finally  │
└────────────────────┴─────────────────────┴─────────────────────┘
"""

# JavaScript style (what you might be used to)
# const user = { name: "John", age: 25 };
# const { name, age } = user;
# console.log(`${name} is ${age} years old`);

# Python equivalent
user = {"name": "John", "age": 25}
name, age = user["name"], user["age"]
print(f"{name} is {age} years old")

# JavaScript: Array methods
# const doubled = numbers.map(n => n * 2);
# const evens = numbers.filter(n => n % 2 === 0);

# Python: List comprehensions (more "Pythonic")
doubled = [n * 2 for n in numbers]
evens = [n for n in numbers if n % 2 == 0]

# JavaScript: Spread operator
# const combined = [...arr1, ...arr2];
# const merged = { ...obj1, ...obj2 };

# Python: Unpacking
combined = [*arr1, *arr2]
merged = {**obj1, **obj2}
```

## A.2 Python Type Hints Explained

```python
"""
TYPE HINTS = Telling Python what type each variable should be

WHY USE THEM?
- Catch bugs before running code (with mypy)
- Better IDE autocompletion
- Self-documenting code
- REQUIRED for FastAPI/Pydantic!

Python is DYNAMICALLY TYPED by default:
    x = 5        # x is an int
    x = "hello"  # x is now a string (no error!)

Type hints ADD static typing (optional, but recommended):
    x: int = 5      # x SHOULD be an int
    x = "hello"     # Type checker will warn you!
"""

# Basic types
name: str = "John"
age: int = 25
price: float = 19.99
is_active: bool = True

# Collections
names: list[str] = ["John", "Jane"]           # List of strings
scores: dict[str, int] = {"math": 95}         # Dict with str keys, int values
coordinates: tuple[float, float] = (1.0, 2.0) # Tuple of exactly 2 floats
unique_ids: set[int] = {1, 2, 3}              # Set of integers

# Optional (can be None)
from typing import Optional
middle_name: Optional[str] = None  # Can be str OR None

# Union (multiple types)
from typing import Union
id: Union[int, str] = 123  # Can be int OR str
# Python 3.10+: id: int | str = 123

# Function type hints
def greet(name: str, times: int = 1) -> str:
    """
    Args:
        name: The person's name
        times: How many times to repeat (default: 1)
    
    Returns:
        The greeting string
    """
    return f"Hello, {name}! " * times

# Callable (function as argument)
from typing import Callable

def apply_operation(x: int, operation: Callable[[int], int]) -> int:
    return operation(x)

result = apply_operation(5, lambda x: x * 2)  # 10

# Generic types (for classes that can work with any type)
from typing import TypeVar, Generic

T = TypeVar('T')

class Container(Generic[T]):
    def __init__(self, value: T):
        self.value = value
    
    def get(self) -> T:
        return self.value

int_container = Container[int](42)
str_container = Container[str]("hello")
```

## A.3 Python Decorators - The @ Magic

```python
"""
DECORATORS = Functions that modify other functions

Think of them like WRAPPING a gift:
- The gift (original function) is still there
- But it's wrapped in something extra (the decorator)

Common use cases:
- Logging
- Timing
- Authentication
- Caching
- Validation
"""

# Without decorator
def say_hello():
    return "Hello!"

def add_excitement(func):
    def wrapper():
        return func() + "!!!"
    return wrapper

say_hello = add_excitement(say_hello)
print(say_hello())  # "Hello!!!!"

# With decorator (same thing, cleaner syntax)
@add_excitement
def say_goodbye():
    return "Goodbye"

print(say_goodbye())  # "Goodbye!!!"

# Real-world example: Timing decorator
import time
from functools import wraps

def timer(func):
    @wraps(func)  # Preserves function name and docstring
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.2f} seconds")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "Done!"

slow_function()  # Prints: slow_function took 1.00 seconds

# Decorator with arguments
def retry(max_attempts: int = 3):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    print(f"Attempt {attempt + 1} failed: {e}")
            return None
        return wrapper
    return decorator

@retry(max_attempts=5)
def flaky_api_call():
    # Might fail sometimes
    pass

# FastAPI uses decorators everywhere!
from fastapi import FastAPI
app = FastAPI()

@app.get("/users")  # This is a decorator!
def get_users():
    return [{"name": "John"}]
```

---

# Appendix B: Understanding Pydantic

## B.1 What is Pydantic?

```python
"""
PYDANTIC = Data validation using Python type hints

Think of it as a SECURITY GUARD for your data:
- Checks if data matches expected types
- Converts data to correct types if possible
- Raises clear errors if data is invalid

WHY USE IT?
- Automatic validation (no manual checking!)
- Auto-conversion (string "5" → int 5)
- Clear error messages
- JSON serialization built-in
- FastAPI is built on Pydantic
"""

from pydantic import BaseModel, Field, validator
from typing import Optional
from datetime import datetime

# Without Pydantic (manual validation)
def create_user_manual(data: dict):
    if not isinstance(data.get('name'), str):
        raise ValueError("name must be a string")
    if len(data.get('name', '')) < 1:
        raise ValueError("name cannot be empty")
    if not isinstance(data.get('age'), int):
        raise ValueError("age must be an integer")
    if data.get('age', 0) < 0:
        raise ValueError("age cannot be negative")
    # ... more validation ...
    return data

# With Pydantic (declarative validation)
class User(BaseModel):
    name: str = Field(..., min_length=1)
    age: int = Field(..., ge=0)  # greater than or equal to 0
    email: str
    is_active: bool = True  # Default value
    created_at: datetime = Field(default_factory=datetime.now)

# Automatic validation!
user = User(name="John", age=25, email="john@email.com")
print(user)
# name='John' age=25 email='john@email.com' is_active=True

# Automatic type conversion!
user2 = User(name="Jane", age="30", email="jane@email.com")  # "30" → 30

# Validation errors are clear
try:
    bad_user = User(name="", age=-5, email="not-an-email")
except Exception as e:
    print(e)
    # 3 validation errors for User
    # name: String should have at least 1 characters
    # age: Input should be greater than or equal to 0
```

## B.2 Pydantic Field Validation

```python
from pydantic import BaseModel, Field, field_validator, model_validator
from email_validator import validate_email
import re

class UserCreate(BaseModel):
    username: str = Field(
        ...,  # Required (no default)
        min_length=3,
        max_length=50,
        pattern=r'^[a-zA-Z0-9_]+$',  # Regex pattern
        description="Unique username",
        examples=["john_doe123"],
    )
    
    email: str = Field(..., description="User's email address")
    
    password: str = Field(
        ...,
        min_length=8,
        description="Must contain uppercase, lowercase, and number",
    )
    
    age: int = Field(
        default=None,
        ge=13,  # Greater than or equal
        le=120,  # Less than or equal
    )
    
    @field_validator('email')
    @classmethod
    def validate_email_format(cls, v: str) -> str:
        """Custom email validation"""
        if '@' not in v:
            raise ValueError('Invalid email format')
        return v.lower()  # Also normalize to lowercase
    
    @field_validator('password')
    @classmethod
    def validate_password_strength(cls, v: str) -> str:
        """Ensure password is strong"""
        if not re.search(r'[A-Z]', v):
            raise ValueError('Password must contain uppercase letter')
        if not re.search(r'[a-z]', v):
            raise ValueError('Password must contain lowercase letter')
        if not re.search(r'[0-9]', v):
            raise ValueError('Password must contain a number')
        return v
    
    @model_validator(mode='after')
    def check_username_not_email(self):
        """Validation across multiple fields"""
        if self.username and self.email:
            if self.username.lower() in self.email.lower():
                raise ValueError('Username cannot be part of email')
        return self

# Using it with FastAPI
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.post("/users")
async def create_user(user: UserCreate):
    # Pydantic already validated the data!
    # If we're here, the data is valid
    return {"message": f"User {user.username} created!"}
```

---

# Appendix C: FastAPI Dependency Injection Explained

## C.1 What is Dependency Injection?

```python
"""
DEPENDENCY INJECTION = Providing dependencies from the outside

WITHOUT DI:
- Functions create their own dependencies
- Hard to test (can't mock dependencies)
- Tight coupling

WITH DI:
- Dependencies are passed in
- Easy to test (swap in fake dependencies)
- Loose coupling

ANALOGY: The Restaurant
Without DI: Chef grows vegetables, raises animals, cooks...
With DI: Ingredients are delivered, chef just cooks!
"""

# WITHOUT dependency injection
def get_user_orders():
    # Function creates its own database connection
    db = DatabaseConnection()  # Tight coupling!
    return db.query("SELECT * FROM orders")

# WITH dependency injection
def get_user_orders(db: DatabaseConnection):
    # Database is passed in from outside
    return db.query("SELECT * FROM orders")

# FastAPI makes this automatic!

from fastapi import FastAPI, Depends

app = FastAPI()

# Define a dependency
def get_database():
    """Create database connection"""
    db = Database()
    try:
        yield db
    finally:
        db.close()

# Use the dependency
@app.get("/orders")
async def get_orders(db = Depends(get_database)):
    # FastAPI automatically calls get_database() and passes the result
    return db.get_all_orders()
```

## C.2 Common Dependency Patterns

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from typing import Optional
import jwt

app = FastAPI()
security = HTTPBearer()

# Pattern 1: Database session
async def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        await db.close()

# Pattern 2: Current user (authentication)
async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security)
) -> User:
    token = credentials.credentials
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user_id = payload.get("sub")
        user = await get_user_by_id(user_id)
        if not user:
            raise HTTPException(status_code=401, detail="User not found")
        return user
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Pattern 3: Optional authentication
async def get_optional_user(
    credentials: Optional[HTTPAuthorizationCredentials] = Depends(
        HTTPBearer(auto_error=False)
    )
) -> Optional[User]:
    if not credentials:
        return None
    return await get_current_user(credentials)

# Pattern 4: Require specific role
def require_role(required_role: str):
    async def role_checker(
        current_user: User = Depends(get_current_user)
    ) -> User:
        if current_user.role != required_role:
            raise HTTPException(
                status_code=403,
                detail=f"Requires role: {required_role}"
            )
        return current_user
    return role_checker

# Usage
@app.get("/admin/users")
async def admin_only(
    user: User = Depends(require_role("admin"))
):
    return {"message": "Welcome, admin!"}

# Pattern 5: Pagination
class Pagination:
    def __init__(
        self,
        page: int = 1,
        page_size: int = 20,
        max_page_size: int = 100
    ):
        self.page = max(1, page)
        self.page_size = min(page_size, max_page_size)
        self.offset = (self.page - 1) * self.page_size

@app.get("/items")
async def list_items(
    pagination: Pagination = Depends(),
    db = Depends(get_db)
):
    items = await db.query(
        "SELECT * FROM items LIMIT ? OFFSET ?",
        pagination.page_size,
        pagination.offset
    )
    return items
```

---

# Appendix D: Async Python - Complete Guide

## D.1 Sync vs Async - When to Use Which

```python
"""
SYNCHRONOUS = One thing at a time (blocking)
ASYNCHRONOUS = Start many things, handle them as they complete (non-blocking)

WHEN TO USE ASYNC:
✓ Web servers (handling many requests)
✓ Database queries
✓ API calls to other services
✓ File I/O (reading/writing files)
✓ Any I/O-bound operations

WHEN TO USE SYNC:
✓ CPU-intensive calculations
✓ Simple scripts
✓ When libraries don't support async

ANALOGY: Making Breakfast
SYNC:
1. Boil water (wait 3 min)
2. Toast bread (wait 2 min)
3. Fry eggs (wait 3 min)
Total: 8 minutes

ASYNC:
1. Start boiling water
2. Start toasting bread
3. Start frying eggs
4. Everything finishes around same time
Total: ~3 minutes!
"""

import asyncio
import httpx

# SYNCHRONOUS (blocking)
def fetch_data_sync():
    response = requests.get("https://api.example.com/data")
    return response.json()

# User A calls API → Server processes → Returns data (other users wait!)
# User B waits...
# User C waits...

# ASYNCHRONOUS (non-blocking)
async def fetch_data_async():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
        return response.json()

# User A calls API → Server starts processing
# User B calls API → Server starts processing (A still working)
# User C calls API → Server starts processing (A, B still working)
# All responses return as they complete!
```

## D.2 Async/Await Patterns

```python
import asyncio
from typing import List

# Basic async function
async def greet(name: str) -> str:
    await asyncio.sleep(1)  # Simulate I/O operation
    return f"Hello, {name}!"

# Running async code
async def main():
    result = await greet("World")
    print(result)

asyncio.run(main())

# PARALLEL execution - Run multiple tasks at once
async def fetch_all_users():
    # Bad: Sequential (slow!)
    user1 = await get_user(1)
    user2 = await get_user(2)
    user3 = await get_user(3)
    # Total time: 3x single request
    
    # Good: Parallel (fast!)
    users = await asyncio.gather(
        get_user(1),
        get_user(2),
        get_user(3),
    )
    # Total time: Same as single request

# HANDLING ERRORS in parallel
async def fetch_with_errors():
    results = await asyncio.gather(
        get_user(1),
        get_user(999),  # Might fail
        get_user(3),
        return_exceptions=True  # Don't let one failure fail all
    )
    
    for result in results:
        if isinstance(result, Exception):
            print(f"Error: {result}")
        else:
            print(f"Success: {result}")

# TIMEOUT - Don't wait forever
async def fetch_with_timeout():
    try:
        result = await asyncio.wait_for(
            slow_operation(),
            timeout=5.0  # 5 second timeout
        )
        return result
    except asyncio.TimeoutError:
        print("Operation timed out!")
        return None

# BACKGROUND TASKS - Don't block the response
from fastapi import BackgroundTasks

async def send_email(email: str, message: str):
    # This takes time but doesn't block the response
    await asyncio.sleep(5)  # Simulate sending email
    print(f"Email sent to {email}")

@app.post("/register")
async def register_user(
    user: UserCreate,
    background_tasks: BackgroundTasks
):
    # Create user immediately
    new_user = await create_user(user)
    
    # Schedule email for later (doesn't block response)
    background_tasks.add_task(
        send_email,
        user.email,
        "Welcome to our platform!"
    )
    
    # Return immediately
    return {"message": "User registered!"}
```

---

**🎉 Part 4 Complete: Python & FastAPI (Fully Extended with Theory)**

**Topics Covered:**
- Python Type Hints & Decorators
- Async/Await & Asyncio
- FastAPI Application Structure
- Pydantic Models & Validation
- Dependency Injection
- Error Handling
- HTTPX API Integration
- OpenAI SDK Integration
- Testing with pytest
- SQLAlchemy Async ORM
- Custom Middleware
- Background Tasks & Celery
- File Uploads
- Docker Deployment
- WebSockets in FastAPI
- GraphQL with Strawberry
- DataLoaders for N+1 Prevention
- Redis Caching
- Response Caching Middleware
- Advanced Python Patterns (Singleton, Factory, Repository)
- OAuth2 with JWT
- Role-Based Access Control (RBAC)
- Database Migrations with Alembic
- Production Deployment (Gunicorn, Docker)
- Monitoring & Observability (Structured Logging, Prometheus)
- API Versioning Strategies
- Rate Limiting
- Request Context & Correlation IDs
- Advanced Testing Patterns
- Advanced Async Patterns (Concurrency Control, Batching)
- Connection Management Patterns
- Comprehensive Error Handling
- Python Fundamentals for Backend Developers
- Python vs JavaScript Comparison
- Type Hints Complete Guide
- Python Decorators Explained
- Pydantic Validation Deep Dive
- Dependency Injection Patterns
- Async Python Complete Guide
- 14+ Interview Questions
- 12+ Coding Challenges

**Next: Part 5 - DevOps, Deployment & System Design**


