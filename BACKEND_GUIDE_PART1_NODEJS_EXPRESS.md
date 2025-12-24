# Part 1: Node.js & Express.js Complete Interview Guide

## Table of Contents
1. [Node.js Fundamentals](#1-nodejs-fundamentals)
2. [Event Loop Deep Dive](#2-event-loop-deep-dive)
3. [V8 Engine Internals](#3-v8-engine-internals)
4. [Streams & Buffers](#4-streams--buffers)
5. [Modules System](#5-modules-system)
6. [Express.js Architecture](#6-expressjs-architecture)
7. [Middleware System](#7-middleware-system)
8. [Routing Patterns](#8-routing-patterns)
9. [Authentication & Security](#9-authentication--security)
10. [Error Handling](#10-error-handling)
11. [API Design Patterns](#11-api-design-patterns)
12. [Interview Questions](#12-interview-questions)
13. [Coding Challenges](#13-coding-challenges)

---

# 🎓 Core Concepts Explained Simply

Before diving into code, let's understand the fundamental concepts in simple terms. This section will help you build a strong mental model of how everything works.

---

## 🧠 What is Node.js? (The Simple Explanation)

**Imagine this scenario:**

You go to a restaurant. In a **traditional restaurant** (like PHP or Ruby):
- You place an order
- The waiter goes to the kitchen and WAITS there until your food is ready
- Only then does the waiter come back and take another order
- If 10 customers arrive, they all wait in line

In a **Node.js restaurant**:
- You place an order
- The waiter writes it down and immediately goes to the next customer
- When your food is ready, the kitchen rings a bell
- The waiter picks up your food and delivers it
- One waiter can efficiently handle many customers!

**This is the essence of Node.js** - it's **non-blocking** and **event-driven**.

### Key Takeaways:
1. **Node.js is NOT a programming language** - JavaScript is the language
2. **Node.js is NOT a framework** - Express is a framework
3. **Node.js IS a runtime** - It's an environment that lets you run JavaScript outside the browser
4. **Node.js uses Chrome's V8 engine** - The same engine that runs JavaScript in Chrome

---

## 🔄 The Event Loop (The Heart of Node.js)

### The Simple Explanation:

Think of the **event loop** as a **post office worker** with a very specific routine:

1. **Check the mailbox** (Call Stack) - Are there any letters to process?
2. **If yes**, process the letter completely before checking for more
3. **If no**, check the **"special deliveries" tray** (Microtask Queue - Promises)
4. **Then check** the **regular callbacks tray** (Callback Queue - setTimeout, I/O)
5. **Repeat forever**

### Why Does This Matter?

```
console.log('First');           // Goes to Call Stack → Executes immediately
setTimeout(() => {
  console.log('Second');        // Goes to Callback Queue → Waits for call stack to empty
}, 0);
Promise.resolve().then(() => {
  console.log('Third');         // Goes to Microtask Queue → Runs before callbacks
});
console.log('Fourth');          // Goes to Call Stack → Executes immediately

// Output: First, Fourth, Third, Second
```

**Even with setTimeout(0)**, the callback doesn't run immediately because:
1. The call stack must be empty first
2. Promises (microtasks) have priority over setTimeout (macrotasks)

### Real-World Impact:

```javascript
// BAD: This blocks the event loop!
function badCode() {
  const start = Date.now();
  while (Date.now() - start < 5000) {} // 5 second busy wait
  console.log('Done');
}
// During these 5 seconds, your server can't handle ANY requests!

// GOOD: This doesn't block
function goodCode() {
  setTimeout(() => {
    console.log('Done after 5 seconds');
  }, 5000);
}
// Server continues handling other requests during the 5 seconds
```

---

## 🚀 Asynchronous Programming (The Core Skill)

### The Evolution of Async in JavaScript:

**Generation 1: Callbacks (The Old Way)**
```javascript
// Nested callbacks = "Callback Hell" or "Pyramid of Doom"
getUser(userId, function(user) {
  getPosts(user.id, function(posts) {
    getComments(posts[0].id, function(comments) {
      // 3 levels deep already... imagine 10 levels!
      console.log(comments);
    });
  });
});
```

**Generation 2: Promises (Better)**
```javascript
// Flat chain, much easier to read
getUser(userId)
  .then(user => getPosts(user.id))
  .then(posts => getComments(posts[0].id))
  .then(comments => console.log(comments))
  .catch(error => console.error(error)); // Single error handler!
```

**Generation 3: Async/Await (Best - Current Standard)**
```javascript
// Looks like synchronous code, but it's async!
async function loadData() {
  try {
    const user = await getUser(userId);
    const posts = await getPosts(user.id);
    const comments = await getComments(posts[0].id);
    console.log(comments);
  } catch (error) {
    console.error(error); // Catches any error in the chain
  }
}
```

### The Golden Rules of Async:

1. **async functions ALWAYS return a Promise**
2. **await can ONLY be used inside async functions** (or at top level in modules)
3. **await pauses the function, NOT the entire program**
4. **Errors in async functions can be caught with try/catch**

---

## 📦 What is Express.js? (The Framework)

### The Analogy:

If Node.js is like having a **blank canvas and paints**, Express.js is like having a **paint-by-numbers kit**.

Node.js gives you the raw power to create HTTP servers. But you'd need to:
- Parse URL paths manually
- Parse request bodies manually
- Handle different HTTP methods (GET, POST, etc.) with lots of if/else
- Send responses with the right headers manually

**Express.js handles all of this for you!**

### Before Express (Raw Node.js):
```javascript
const http = require('http');
const url = require('url');

http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);
  
  if (parsedUrl.pathname === '/users' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ users: [] }));
  } else if (parsedUrl.pathname === '/users' && req.method === 'POST') {
    // Parse body manually...
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', () => {
      // Handle POST...
    });
  }
  // ... imagine handling 50 different routes!
}).listen(3000);
```

### With Express (Clean and Simple):
```javascript
const express = require('express');
const app = express();

app.use(express.json()); // Parse JSON bodies automatically!

app.get('/users', (req, res) => {
  res.json({ users: [] }); // Automatic JSON headers!
});

app.post('/users', (req, res) => {
  const user = req.body; // Already parsed!
  res.status(201).json(user);
});

app.listen(3000);
```

---

## 🔗 Middleware (The Pipeline System)

### The Simple Explanation:

**Middleware is like a security checkpoint at an airport.**

When a request comes in, it passes through multiple "checkpoints" before reaching its destination:

```
Request → [Logger] → [Auth Check] → [Body Parser] → [Route Handler] → Response
             ↓            ↓              ↓
           Logs        Validates      Parses
          request       token          JSON
```

Each middleware can:
1. **Execute code** (logging, timing, etc.)
2. **Modify the request or response** (add user info, parse body)
3. **End the request-response cycle** (send error if auth fails)
4. **Call next()** to pass control to the next middleware

### The Three Rules of Middleware:

```javascript
function middleware(req, res, next) {
  // Rule 1: Do something with req or res
  console.log('Request received at:', new Date());
  
  // Rule 2: Either send a response...
  if (!req.headers.authorization) {
    return res.status(401).json({ error: 'No auth token' });
  }
  
  // Rule 3: Or call next() to continue
  next();
}
```

**IMPORTANT:** If you don't call `next()` and don't send a response, the request will hang forever!

### Order Matters!

```javascript
// This works - body parser comes before route
app.use(express.json());
app.post('/users', (req, res) => {
  console.log(req.body); // ✅ Body is parsed
});

// This FAILS - route comes before body parser
app.post('/users', (req, res) => {
  console.log(req.body); // ❌ undefined - body not parsed yet!
});
app.use(express.json());
```

---

## 🔐 Authentication vs Authorization (Know the Difference!)

### Quick Definition:

- **Authentication** = "Who are you?" (Proving your identity)
- **Authorization** = "What can you do?" (Checking your permissions)

### Real-World Example:

1. You show your **ID card** to enter a building → **Authentication**
2. You try to enter a room, but it's only for managers → **Authorization check fails**
3. You try to enter the cafeteria (anyone can enter) → **Authorization check passes**

### In Code:

```javascript
// AUTHENTICATION: Verify the user is who they claim to be
function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  try {
    const user = jwt.verify(token, SECRET);
    req.user = user; // Now we know WHO this is
    next();
  } catch {
    res.status(401).json({ error: 'Who are you? Login first!' });
  }
}

// AUTHORIZATION: Check if the authenticated user has permission
function authorize(requiredRole) {
  return (req, res, next) => {
    if (req.user.role !== requiredRole) {
      return res.status(403).json({ 
        error: 'You are logged in, but not allowed to do this!' 
      });
    }
    next();
  };
}

// Usage:
app.delete('/admin/users/:id', 
  authenticate,                    // First: "Who are you?"
  authorize('admin'),              // Second: "Are you an admin?"
  deleteUserController             // Finally: Do the action
);
```

---

## 📝 REST API Design (The Standard Way)

### What is REST?

REST (Representational State Transfer) is a **set of conventions** for building APIs. It's not a strict protocol, but a style guide.

### The Key Principles:

1. **Use HTTP Methods Correctly**
   - `GET` = Read data (never changes anything)
   - `POST` = Create new resource
   - `PUT` = Replace entire resource
   - `PATCH` = Update part of resource
   - `DELETE` = Remove resource

2. **Use Nouns, Not Verbs in URLs**
   ```
   ✅ GET /users         (Get all users)
   ✅ GET /users/123     (Get user 123)
   ✅ POST /users        (Create user)
   ✅ DELETE /users/123  (Delete user 123)
   
   ❌ GET /getUsers
   ❌ POST /createUser
   ❌ DELETE /deleteUser/123
   ```

3. **Use Proper Status Codes**
   ```
   200 = OK (general success)
   201 = Created (new resource created)
   204 = No Content (success, nothing to return)
   400 = Bad Request (client sent wrong data)
   401 = Unauthorized (not logged in)
   403 = Forbidden (logged in, but not allowed)
   404 = Not Found
   500 = Internal Server Error (our fault)
   ```

4. **Use Nested Resources for Relationships**
   ```
   GET /users/123/posts        (Get posts by user 123)
   POST /users/123/posts       (Create a post for user 123)
   GET /posts/456/comments     (Get comments on post 456)
   ```

---

## 🛡️ Security Basics (OWASP Top 10 Simplified)

### The Most Common Attacks and How to Prevent Them:

**1. SQL Injection (Inserting malicious SQL)**
```javascript
// ❌ VULNERABLE - Don't do this!
const query = `SELECT * FROM users WHERE name = '${userName}'`;
// If userName = "'; DROP TABLE users; --" ... disaster!

// ✅ SAFE - Use parameterized queries
const query = 'SELECT * FROM users WHERE name = $1';
db.query(query, [userName]); // userName is treated as pure text
```

**2. XSS (Cross-Site Scripting)**
```javascript
// ❌ VULNERABLE - User input displayed as HTML
document.innerHTML = userComment; 
// If userComment = "<script>stealCookies()</script>" ... hacked!

// ✅ SAFE - Escape HTML entities
const escaped = userComment
  .replace(/&/g, '&amp;')
  .replace(/</g, '&lt;')
  .replace(/>/g, '&gt;');
```

**3. CSRF (Cross-Site Request Forgery)**
```
Imagine you're logged into your bank.
You visit a malicious site that has a hidden form:
<form action="https://bank.com/transfer" method="POST">
  <input name="to" value="hacker-account">
  <input name="amount" value="10000">
</form>
<script>document.forms[0].submit();</script>

Your bank thinks you submitted this form!
```
**Solution:** Use CSRF tokens - unique per session/request.

**4. Sensitive Data Exposure**
```javascript
// ❌ NEVER do these:
console.log(user.password);          // Logging passwords
res.json({ user: user });            // Sending password in response
const token = 'hardcoded-secret';    // Hardcoded secrets

// ✅ DO these:
console.log(user.email);             // Log non-sensitive data
res.json({ user: sanitize(user) });  // Remove sensitive fields
const token = process.env.SECRET;    // Use environment variables
```

---

## ⚡ Performance Tips (Making Things Fast)

### 1. Use Async Operations Correctly
```javascript
// ❌ SLOW - Running one after another
const user = await getUser(id);
const posts = await getPosts(id);
const comments = await getComments(id);
// Total time: getUser + getPosts + getComments

// ✅ FAST - Running in parallel
const [user, posts, comments] = await Promise.all([
  getUser(id),
  getPosts(id),
  getComments(id)
]);
// Total time: max(getUser, getPosts, getComments)
```

### 2. Cache Expensive Operations
```javascript
// ❌ SLOW - Database query on every request
app.get('/products', async (req, res) => {
  const products = await db.query('SELECT * FROM products');
  res.json(products);
});

// ✅ FAST - Cache the result
const cache = new Map();

app.get('/products', async (req, res) => {
  if (cache.has('products')) {
    return res.json(cache.get('products'));
  }
  
  const products = await db.query('SELECT * FROM products');
  cache.set('products', products);
  setTimeout(() => cache.delete('products'), 60000); // Clear after 1 min
  
  res.json(products);
});
```

### 3. Stream Large Files
```javascript
// ❌ BAD - Loads entire file into memory
app.get('/download', (req, res) => {
  const file = fs.readFileSync('./large-file.zip'); // 1GB in memory!
  res.send(file);
});

// ✅ GOOD - Streams file in chunks
app.get('/download', (req, res) => {
  const stream = fs.createReadStream('./large-file.zip');
  stream.pipe(res); // Only small chunks in memory at a time
});
```

---

Now let's dive into the detailed technical content with code examples!

---

# 1. Node.js Fundamentals



## 1.1 What is Node.js?

```javascript
// Node.js is NOT a framework or a language
// It's a JavaScript runtime built on Chrome's V8 engine

const NODE_JS_ARCHITECTURE = {
  core: {
    v8Engine: 'Executes JavaScript code',
    libuv: 'Handles async I/O operations',
    cppBindings: 'Bridge between JS and C++ libraries',
    nodeApi: 'JavaScript API exposed to developers',
  },
  
  keyFeatures: [
    'Single-threaded event loop',
    'Non-blocking I/O',
    'Event-driven architecture',
    'Cross-platform',
    'NPM ecosystem',
  ],
  
  useCases: [
    'REST APIs and GraphQL servers',
    'Real-time applications (WebSocket)',
    'Microservices',
    'Serverless functions',
    'CLI tools',
    'Build tools (webpack, vite)',
  ],
};
```

## 1.2 Node.js vs Browser JavaScript

```javascript
// Key differences between Node.js and browser

const NODEJS_VS_BROWSER = {
  globalObject: {
    nodejs: 'global (or globalThis)',
    browser: 'window',
  },
  
  apis: {
    nodeOnly: [
      'fs (file system)',
      'path',
      'os',
      'http/https',
      'crypto',
      'child_process',
      'cluster',
      'worker_threads',
      'process',
      'Buffer',
    ],
    browserOnly: [
      'window',
      'document',
      'DOM APIs',
      'localStorage',
      'sessionStorage',
      'fetch (native)',
      'Web APIs',
    ],
    shared: [
      'console',
      'setTimeout/setInterval',
      'Promise',
      'JSON',
      'Math',
      'Date',
    ],
  },
  
  modules: {
    nodejs: 'CommonJS (require) or ESM (import)',
    browser: 'ESM only (with bundler support for CommonJS)',
  },
};

// Node.js specific global objects
console.log(process.version);        // Node version
console.log(process.platform);       // 'darwin', 'linux', 'win32'
console.log(process.arch);           // 'x64', 'arm64'
console.log(process.env.NODE_ENV);   // Environment variables
console.log(process.cwd());          // Current working directory
console.log(__dirname);              // Directory of current file
console.log(__filename);             // Full path of current file
```

## 1.3 Process Object

```javascript
// The process object provides information and control over the Node.js process

// Environment variables
const dbUrl = process.env.DATABASE_URL;
const port = process.env.PORT || 3000;
const nodeEnv = process.env.NODE_ENV;

// Command line arguments
// node script.js arg1 arg2
console.log(process.argv);
// ['node', '/path/to/script.js', 'arg1', 'arg2']

// Process information
console.log(process.pid);        // Process ID
console.log(process.ppid);       // Parent process ID
console.log(process.title);      // Process title
console.log(process.uptime());   // Seconds since process started

// Memory usage
const memoryUsage = process.memoryUsage();
console.log({
  rss: `${Math.round(memoryUsage.rss / 1024 / 1024)}MB`,      // Resident Set Size
  heapTotal: `${Math.round(memoryUsage.heapTotal / 1024 / 1024)}MB`,
  heapUsed: `${Math.round(memoryUsage.heapUsed / 1024 / 1024)}MB`,
  external: `${Math.round(memoryUsage.external / 1024 / 1024)}MB`,
});

// CPU usage
const startUsage = process.cpuUsage();
// ... some work
const endUsage = process.cpuUsage(startUsage);
console.log(endUsage); // { user: microseconds, system: microseconds }

// Exit handlers
process.on('exit', (code) => {
  console.log(`Process exiting with code: ${code}`);
  // Only synchronous operations work here
});

process.on('SIGINT', () => {
  console.log('Received SIGINT (Ctrl+C)');
  process.exit(0);
});

process.on('SIGTERM', () => {
  console.log('Received SIGTERM');
  // Graceful shutdown
  server.close(() => {
    process.exit(0);
  });
});

// Unhandled errors
process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  process.exit(1);
});

process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection at:', promise, 'reason:', reason);
  process.exit(1);
});

// Exit the process
process.exit(0);  // Success
process.exit(1);  // Failure
```

---

# 2. Event Loop Deep Dive

## 2.1 Understanding the Event Loop

```javascript
// The event loop is what allows Node.js to perform non-blocking I/O

/*
   ┌───────────────────────────┐
┌─>│           timers          │  <- setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  <- I/O callbacks deferred to next loop
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  <- internal use only
│  └─────────────┬─────────────┘      
│  ┌─────────────┴─────────────┐
│  │           poll            │  <- retrieve new I/O events
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  <- setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  <- socket.on('close')
   └───────────────────────────┘
*/

const EVENT_LOOP_PHASES = {
  timers: {
    description: 'Executes callbacks scheduled by setTimeout() and setInterval()',
    example: 'setTimeout(() => {}, 100)',
  },
  
  pendingCallbacks: {
    description: 'Executes I/O callbacks deferred to the next loop iteration',
    example: 'Some system operations like TCP errors',
  },
  
  idle_prepare: {
    description: 'Internal use only',
  },
  
  poll: {
    description: 'Retrieves new I/O events; execute I/O related callbacks',
    example: 'fs.readFile callbacks, network operations',
  },
  
  check: {
    description: 'setImmediate() callbacks are invoked here',
    example: 'setImmediate(() => {})',
  },
  
  closeCallbacks: {
    description: 'Close callbacks, e.g. socket.on("close", ...)',
  },
};
```

## 2.2 Microtasks vs Macrotasks

```javascript
// Microtasks have higher priority than macrotasks

const TASK_TYPES = {
  microtasks: [
    'process.nextTick()',
    'Promise.then/catch/finally',
    'queueMicrotask()',
  ],
  
  macrotasks: [
    'setTimeout()',
    'setInterval()',
    'setImmediate()',
    'I/O operations',
  ],
};

// Execution order demonstration
console.log('1: Script start');

setTimeout(() => console.log('2: setTimeout'), 0);

setImmediate(() => console.log('3: setImmediate'));

Promise.resolve().then(() => console.log('4: Promise.then'));

process.nextTick(() => console.log('5: process.nextTick'));

queueMicrotask(() => console.log('6: queueMicrotask'));

console.log('7: Script end');

/*
Output order:
1: Script start
7: Script end
5: process.nextTick    <- Highest priority microtask
4: Promise.then        <- Microtask
6: queueMicrotask      <- Microtask
2: setTimeout          <- Macrotask (timer phase)
3: setImmediate        <- Macrotask (check phase)

Note: setTimeout vs setImmediate order can vary when not inside I/O cycle
*/
```

## 2.3 process.nextTick vs setImmediate

```javascript
// process.nextTick - executes in the SAME phase, before moving to next phase
// setImmediate - executes in the CHECK phase of event loop

// Use process.nextTick when:
// - You need callback to run before ANY I/O
// - You need to give users a chance to assign event handlers

class EventEmitterLike {
  constructor() {
    // Wrong: event fires before handler can be attached
    // this.emit('ready');
    
    // Correct: allow handler to be attached first
    process.nextTick(() => {
      this.emit('ready');
    });
  }
}

// Use setImmediate when:
// - You want to break up long-running operations
// - You want to yield to I/O

function processLargeArray(array, callback) {
  const chunkSize = 1000;
  let index = 0;
  
  function processChunk() {
    const end = Math.min(index + chunkSize, array.length);
    
    while (index < end) {
      // Process item
      doSomething(array[index]);
      index++;
    }
    
    if (index < array.length) {
      // Yield to event loop, allow I/O
      setImmediate(processChunk);
    } else {
      callback();
    }
  }
  
  processChunk();
}
```

## 2.4 Blocking vs Non-Blocking

```javascript
import fs from 'fs';

// BLOCKING (synchronous) - Blocks the entire event loop
const data = fs.readFileSync('/file.txt', 'utf8');
console.log(data);
// Nothing else can execute until file is read

// NON-BLOCKING (asynchronous) - Does not block
fs.readFile('/file.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});
// Other code can execute while file is being read

// Modern async/await (still non-blocking)
import { readFile } from 'fs/promises';

async function readFileAsync() {
  const data = await readFile('/file.txt', 'utf8');
  console.log(data);
}

// Why blocking is bad
function handleRequest(req, res) {
  // BAD: Blocks ALL requests while reading
  const data = fs.readFileSync('large-file.txt');
  res.send(data);
}

// GOOD: Non-blocking, can handle other requests
async function handleRequest(req, res) {
  const data = await readFile('large-file.txt');
  res.send(data);
}
```

## 2.5 libuv Thread Pool

```javascript
// libuv uses a thread pool for certain operations
// Default thread pool size: 4

// Operations that use the thread pool:
const THREAD_POOL_OPERATIONS = [
  'fs.readFile, fs.writeFile (and all fs operations)',
  'crypto.pbkdf2, crypto.randomBytes',
  'zlib compression',
  'dns.lookup (but not dns.resolve)',
];

// Increase thread pool size (before any async operations)
process.env.UV_THREADPOOL_SIZE = '8';  // Max recommended: number of CPU cores

// Example: crypto operations use thread pool
import crypto from 'crypto';

const start = Date.now();

// These run in parallel on thread pool
crypto.pbkdf2('password', 'salt', 100000, 64, 'sha512', () => {
  console.log('1:', Date.now() - start);
});

crypto.pbkdf2('password', 'salt', 100000, 64, 'sha512', () => {
  console.log('2:', Date.now() - start);
});

crypto.pbkdf2('password', 'salt', 100000, 64, 'sha512', () => {
  console.log('3:', Date.now() - start);
});

crypto.pbkdf2('password', 'salt', 100000, 64, 'sha512', () => {
  console.log('4:', Date.now() - start);
});

// With default pool size 4, all complete around same time
// If you add a 5th call, it waits for one to complete
```

---

# 3. V8 Engine Internals

## 3.1 V8 Architecture

```javascript
// V8 is Google's JavaScript engine written in C++

const V8_COMPONENTS = {
  parser: {
    description: 'Parses JavaScript into Abstract Syntax Tree (AST)',
  },
  
  ignition: {
    description: 'Interpreter that generates bytecode from AST',
    features: [
      'Fast startup',
      'Low memory overhead',
      'Collects profiling data',
    ],
  },
  
  turbofan: {
    description: 'Optimizing compiler that generates machine code',
    features: [
      'Just-In-Time (JIT) compilation',
      'Speculative optimization',
      'Inline caching',
    ],
  },
  
  orinoco: {
    description: 'Garbage collector',
    features: [
      'Generational collection',
      'Incremental marking',
      'Concurrent sweeping',
    ],
  },
};

/*
JavaScript Code
     │
     ▼
┌─────────────┐
│   Parser    │ → AST
└─────────────┘
     │
     ▼
┌─────────────┐
│  Ignition   │ → Bytecode → Runs immediately
└─────────────┘
     │ (hot code)
     ▼
┌─────────────┐
│  TurboFan   │ → Optimized Machine Code
└─────────────┘
*/
```

## 3.2 Memory Management

```javascript
// V8 divides memory into different spaces

const V8_MEMORY_SPACES = {
  newSpace: {
    description: 'Young generation - newly allocated objects',
    size: '1-8 MB',
    collection: 'Scavenge (minor GC) - fast, frequent',
  },
  
  oldSpace: {
    description: 'Old generation - survived multiple scavenges',
    size: 'Larger, configurable',
    collection: 'Mark-Sweep-Compact (major GC) - slower',
  },
  
  largeObjectSpace: {
    description: 'Objects larger than a threshold',
    note: 'Never moved by GC',
  },
  
  codeSpace: {
    description: 'Compiled code (JIT)',
  },
  
  mapSpace: {
    description: 'Hidden classes (maps) for object shapes',
  },
};

// V8 memory limits
// Default: ~1.5GB on 64-bit systems

// Increase memory limit
// node --max-old-space-size=4096 script.js  (4GB)

// Check memory usage
const v8 = require('v8');
console.log(v8.getHeapStatistics());
/*
{
  total_heap_size: 5767168,
  total_heap_size_executable: 524288,
  total_physical_size: 4883056,
  total_available_size: 1519640576,
  used_heap_size: 3906624,
  heap_size_limit: 1526909952,
  malloced_memory: 262144,
  peak_malloced_memory: 294912,
  ...
}
*/
```

## 3.3 Hidden Classes & Inline Caching

```javascript
// V8 optimizes object property access using hidden classes

// GOOD: Objects with same property order share hidden class
function Point(x, y) {
  this.x = x;
  this.y = y;
}

const p1 = new Point(1, 2);
const p2 = new Point(3, 4);
// Both share the same hidden class - fast property access

// BAD: Adding properties in different order creates different hidden classes
function BadPoint(x, y) {
  if (x > 0) {
    this.x = x;
    this.y = y;
  } else {
    this.y = y;  // Different order!
    this.x = x;
  }
}

// BAD: Deleting properties changes hidden class
const obj = { a: 1, b: 2 };
delete obj.a;  // Creates new hidden class

// Instead, set to undefined
obj.a = undefined;  // Keeps hidden class

// BAD: Adding properties after creation
const user = { name: 'John' };
user.age = 30;  // Creates new hidden class

// GOOD: Define all properties upfront
const user2 = { name: 'John', age: undefined };
user2.age = 30;  // Same hidden class
```

## 3.4 Deoptimization Traps

```javascript
// Code that causes V8 to deoptimize (fall back to slower execution)

// 1. Changing types
function add(a, b) {
  return a + b;
}

add(1, 2);       // Optimized for numbers
add(1, 2);
add(1, 2);
add('a', 'b');   // Deoptimized! Now needs to handle strings

// 2. Using arguments object
function slow() {
  const args = arguments;  // Prevents optimization
  return args[0] + args[1];
}

// Instead use rest parameters
function fast(...args) {
  return args[0] + args[1];
}

// 3. Using try-catch around the wrong code
function slowTryCatch() {
  try {
    // Entire function cannot be fully optimized
    for (let i = 0; i < 1000; i++) {
      doSomething();
    }
  } catch (e) {
    handleError(e);
  }
}

// Better: isolate try-catch
function fastTryCatch() {
  for (let i = 0; i < 1000; i++) {
    tryCatchWrapper();
  }
}

function tryCatchWrapper() {
  try {
    doSomething();
  } catch (e) {
    handleError(e);
  }
}

// 4. Using with statement (never use this)
// with (obj) { ... }  // BAD - completely deoptimizes

// 5. Using eval
// eval('code')  // BAD - prevents many optimizations
```

---

# 4. Streams & Buffers

## 4.1 Buffer Basics

```javascript
// Buffer represents fixed-length raw binary data

// Creating buffers
const buf1 = Buffer.alloc(10);           // 10 bytes, filled with zeros
const buf2 = Buffer.alloc(10, 1);        // 10 bytes, filled with 1s
const buf3 = Buffer.allocUnsafe(10);     // 10 bytes, uninitialized (faster)
const buf4 = Buffer.from([1, 2, 3]);     // From array
const buf5 = Buffer.from('Hello');       // From string (default UTF-8)
const buf6 = Buffer.from('Hello', 'utf8');
const buf7 = Buffer.from('48656c6c6f', 'hex');  // From hex string

// Buffer operations
const buf = Buffer.from('Hello World');

console.log(buf.length);                 // 11
console.log(buf.toString());             // 'Hello World'
console.log(buf.toString('base64'));     // 'SGVsbG8gV29ybGQ='
console.log(buf.toString('hex'));        // '48656c6c6f20576f726c64'

// Slicing (creates a view, not a copy)
const slice = buf.slice(0, 5);           // 'Hello'
slice[0] = 74;                           // Modifies original buffer!

// Copying (creates a copy)
const copy = Buffer.alloc(5);
buf.copy(copy, 0, 0, 5);                 // Copy first 5 bytes

// Concatenating
const bufA = Buffer.from('Hello ');
const bufB = Buffer.from('World');
const combined = Buffer.concat([bufA, bufB]);

// Comparing
Buffer.compare(bufA, bufB);              // -1, 0, or 1
bufA.equals(bufB);                       // true or false

// Encoding/decoding JSON
const json = { name: 'John', age: 30 };
const jsonBuf = Buffer.from(JSON.stringify(json));
const parsed = JSON.parse(jsonBuf.toString());
```

## 4.2 Stream Types

```javascript
import { Readable, Writable, Duplex, Transform } from 'stream';
import fs from 'fs';

// Four types of streams:
const STREAM_TYPES = {
  Readable: 'Source of data (fs.createReadStream, http.request response)',
  Writable: 'Destination for data (fs.createWriteStream, http.request)',
  Duplex: 'Both readable and writable (net.Socket)',
  Transform: 'Duplex that modifies data (zlib.createGzip)',
};

// 1. READABLE STREAM
const readable = fs.createReadStream('file.txt', {
  encoding: 'utf8',
  highWaterMark: 64 * 1024,  // 64KB chunks (default)
});

// Flowing mode (automatic)
readable.on('data', (chunk) => {
  console.log('Received:', chunk.length, 'bytes');
});

// Paused mode (manual)
readable.on('readable', () => {
  let chunk;
  while ((chunk = readable.read()) !== null) {
    console.log('Read:', chunk.length, 'bytes');
  }
});

readable.on('end', () => console.log('Stream ended'));
readable.on('error', (err) => console.error('Error:', err));

// 2. WRITABLE STREAM
const writable = fs.createWriteStream('output.txt');

writable.write('Hello ');
writable.write('World\n');
writable.end('Final line');  // Signal no more data

writable.on('finish', () => console.log('Write complete'));
writable.on('error', (err) => console.error('Error:', err));

// Handle backpressure
const ok = writable.write('data');
if (!ok) {
  // Buffer is full, wait for drain
  writable.once('drain', () => {
    // Safe to write more
  });
}

// 3. DUPLEX STREAM (both readable and writable)
import net from 'net';

const socket = net.createConnection({ port: 8080 });
socket.write('Hello Server');  // Write
socket.on('data', (data) => {  // Read
  console.log('Received:', data.toString());
});

// 4. TRANSFORM STREAM (modifies data passing through)
import zlib from 'zlib';

const gzip = zlib.createGzip();
fs.createReadStream('input.txt')
  .pipe(gzip)
  .pipe(fs.createWriteStream('input.txt.gz'));
```

## 4.3 Pipe and Pipeline

```javascript
import { pipeline } from 'stream/promises';
import fs from 'fs';
import zlib from 'zlib';

// Basic pipe - chain streams together
fs.createReadStream('input.txt')
  .pipe(zlib.createGzip())
  .pipe(fs.createWriteStream('input.txt.gz'));

// Problem: pipe doesn't handle errors well
// If intermediate stream errors, source isn't destroyed

// Solution: pipeline (handles cleanup and errors)
async function compressFile(input, output) {
  try {
    await pipeline(
      fs.createReadStream(input),
      zlib.createGzip(),
      fs.createWriteStream(output)
    );
    console.log('Compression complete');
  } catch (err) {
    console.error('Pipeline failed:', err);
  }
}

// pipeline with multiple transforms
await pipeline(
  fs.createReadStream('data.csv'),
  parseCSV(),
  transformData(),
  formatJSON(),
  fs.createWriteStream('data.json')
);
```

## 4.4 Custom Streams

```javascript
import { Readable, Writable, Transform } from 'stream';

// Custom Readable
class CounterStream extends Readable {
  constructor(max) {
    super({ objectMode: true });  // Emit objects, not buffers
    this.max = max;
    this.current = 0;
  }
  
  _read() {
    if (this.current < this.max) {
      this.push({ count: this.current++ });
    } else {
      this.push(null);  // Signal end of stream
    }
  }
}

const counter = new CounterStream(5);
counter.on('data', (data) => console.log(data));

// Custom Writable
class LogStream extends Writable {
  constructor() {
    super({ objectMode: true });
  }
  
  _write(chunk, encoding, callback) {
    console.log('LOG:', chunk);
    callback();  // Signal ready for more data
  }
}

// Custom Transform
class UppercaseTransform extends Transform {
  _transform(chunk, encoding, callback) {
    const upperChunk = chunk.toString().toUpperCase();
    this.push(upperChunk);
    callback();
  }
}

// Usage
const uppercase = new UppercaseTransform();
process.stdin.pipe(uppercase).pipe(process.stdout);
```

---

# 5. Modules System

## 5.1 CommonJS (require)

```javascript
// CommonJS - Traditional Node.js module system

// math.js - Exporting
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

module.exports = { add, subtract };

// Or export individually
exports.add = add;
exports.subtract = subtract;

// Or default export
module.exports = function calculator() { /* ... */ };

// main.js - Importing
const math = require('./math');
console.log(math.add(1, 2));

const { add, subtract } = require('./math');
console.log(add(1, 2));

// CommonJS characteristics:
// - Synchronous loading
// - Dynamic (can require conditionally)
// - Caches modules after first load
// - exports is a reference to module.exports

// Conditional require
const config = process.env.NODE_ENV === 'production'
  ? require('./config.prod')
  : require('./config.dev');

// Module caching
require('./module');  // Loads and caches
require('./module');  // Returns cached version

// Clear cache (for testing/hot reload)
delete require.cache[require.resolve('./module')];
```

## 5.2 ES Modules (import/export)

```javascript
// ES Modules - Modern JavaScript modules

// package.json - Enable ESM
{
  "type": "module"
}

// Or use .mjs extension for ESM files

// math.mjs - Named exports
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;

// Default export
export default function calculator() { /* ... */ }

// main.mjs - Importing
import { add, subtract } from './math.mjs';
import calculator from './math.mjs';
import * as math from './math.mjs';

// Dynamic import (returns Promise)
const module = await import('./math.mjs');
const { add } = await import('./math.mjs');

// ESM characteristics:
// - Static (imports hoisted to top)
// - Asynchronous loading
// - Live bindings (exports update automatically)
// - Strict mode by default

// Import JSON (requires flag in older Node)
import data from './data.json' assert { type: 'json' };

// Import CommonJS from ESM
import pkg from 'some-commonjs-package';

// Cannot use in ESM:
// __dirname and __filename
// Instead use:
import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

## 5.3 CommonJS vs ESM Comparison

```javascript
const CJS_VS_ESM = {
  loading: {
    cjs: 'Synchronous',
    esm: 'Asynchronous',
  },
  
  syntax: {
    cjs: 'require(), module.exports',
    esm: 'import, export',
  },
  
  parsing: {
    cjs: 'Runtime (can be dynamic)',
    esm: 'Static (parsed at compile time)',
  },
  
  thisValue: {
    cjs: 'module.exports',
    esm: 'undefined',
  },
  
  strictMode: {
    cjs: 'Optional',
    esm: 'Always enabled',
  },
  
  topLevelAwait: {
    cjs: 'Not supported',
    esm: 'Supported',
  },
  
  extension: {
    cjs: '.js or .cjs',
    esm: '.mjs or .js with "type": "module"',
  },
};

// ESM Top-level await
// Works in ESM only
const response = await fetch('https://api.example.com/data');
const data = await response.json();
export { data };

// Using CommonJS in ESM project
import { createRequire } from 'module';
const require = createRequire(import.meta.url);
const someCommonJSModule = require('some-cjs-package');
```

---

# 6. Express.js Architecture

## 6.1 Basic Express Application

```javascript
import express from 'express';

const app = express();
const port = process.env.PORT || 3000;

// Middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.get('/', (req, res) => {
  res.json({ message: 'Hello World' });
});

// Error handler
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong' });
});

// Start server
app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

## 6.2 Request Object

```javascript
app.post('/users/:userId', (req, res) => {
  // Route parameters
  const { userId } = req.params;  // /users/123 -> { userId: '123' }
  
  // Query string
  const { page, limit } = req.query;  // ?page=1&limit=10
  
  // Request body (requires body-parser middleware)
  const { name, email } = req.body;  // { name: 'John', email: '...' }
  
  // Headers
  const authHeader = req.get('Authorization');
  const contentType = req.get('Content-Type');
  const allHeaders = req.headers;
  
  // Request info
  console.log(req.method);       // 'POST'
  console.log(req.path);         // '/users/123'
  console.log(req.originalUrl);  // '/users/123?page=1'
  console.log(req.baseUrl);      // Base URL if mounted on router
  console.log(req.protocol);     // 'http' or 'https'
  console.log(req.hostname);     // 'localhost'
  console.log(req.ip);           // Client IP address
  
  // Cookies (requires cookie-parser middleware)
  const sessionId = req.cookies.sessionId;
  const signedCookie = req.signedCookies.user;
  
  // Check content type
  if (req.is('json')) {
    // Content-Type is application/json
  }
  
  // Check if AJAX
  if (req.xhr) {
    // XMLHttpRequest
  }
  
  res.json({ success: true });
});
```

## 6.3 Response Object

```javascript
app.get('/api/data', (req, res) => {
  // Status code
  res.status(200);
  res.status(404);
  res.status(500);
  
  // Send response
  res.send('Hello');              // Auto-sets Content-Type
  res.json({ data: 'value' });    // JSON response
  res.sendStatus(204);            // Send status only (No Content)
  
  // Headers
  res.set('X-Custom-Header', 'value');
  res.set({
    'Content-Type': 'application/json',
    'X-Custom': 'value',
  });
  
  // Cookies
  res.cookie('name', 'value', {
    httpOnly: true,
    secure: true,
    sameSite: 'strict',
    maxAge: 1000 * 60 * 60 * 24,  // 1 day
  });
  res.clearCookie('name');
  
  // Redirect
  res.redirect('/new-path');
  res.redirect(301, '/permanent-redirect');
  res.redirect('back');  // Redirect to referrer
  
  // File operations
  res.sendFile('/absolute/path/to/file.pdf');
  res.download('/path/to/file.pdf', 'custom-name.pdf');
  res.attachment('filename.pdf');  // Sets Content-Disposition
  
  // Chaining
  res.status(201).json({ created: true });
  
  // Content negotiation
  res.format({
    'text/plain': () => res.send('Plain text'),
    'text/html': () => res.send('<p>HTML</p>'),
    'application/json': () => res.json({ format: 'json' }),
    default: () => res.status(406).send('Not Acceptable'),
  });
});
```

---

# 7. Middleware System

## 7.1 Middleware Fundamentals

```javascript
// Middleware = functions that have access to req, res, and next

// Basic middleware structure
const myMiddleware = (req, res, next) => {
  // Do something with req/res
  console.log(`${req.method} ${req.path}`);
  
  // Call next() to pass control to the next middleware
  next();
  
  // Or send a response to end the cycle
  // res.send('Response sent');
  
  // Or pass an error to error-handling middleware
  // next(new Error('Something went wrong'));
};

// Using middleware
app.use(myMiddleware);                    // All routes
app.use('/api', myMiddleware);            // Routes starting with /api
app.get('/users', myMiddleware, handler); // Specific route

// Middleware order matters!
app.use(express.json());        // 1. Parse body first
app.use(authMiddleware);        // 2. Then authenticate
app.use('/api', apiRoutes);     // 3. Then routes
app.use(errorHandler);          // 4. Error handler last
```

## 7.2 Built-in Middleware

```javascript
import express from 'express';

// JSON body parser
app.use(express.json({
  limit: '10mb',              // Max body size
  strict: true,               // Only accept arrays and objects
  type: 'application/json',   // Content-Type to parse
}));

// URL-encoded body parser
app.use(express.urlencoded({
  extended: true,             // Use qs library (allows nested objects)
  limit: '10mb',
  parameterLimit: 1000,       // Max number of parameters
}));

// Raw body parser
app.use(express.raw({
  type: 'application/octet-stream',
  limit: '10mb',
}));

// Text body parser
app.use(express.text({
  type: 'text/plain',
  limit: '10mb',
}));

// Static files
app.use(express.static('public', {
  dotfiles: 'ignore',         // Ignore dot files
  etag: true,                 // Generate ETags
  index: 'index.html',        // Default file
  maxAge: '1d',               // Cache control
  redirect: true,             // Redirect to trailing /
}));

// Multiple static directories
app.use(express.static('public'));
app.use(express.static('uploads'));
app.use('/assets', express.static('assets'));  // Custom path
```

## 7.3 Third-Party Middleware

```javascript
import cors from 'cors';
import morgan from 'morgan';
import cookieParser from 'cookie-parser';
import helmet from 'helmet';
import compression from 'compression';
import rateLimit from 'express-rate-limit';

// CORS - Cross-Origin Resource Sharing
app.use(cors({
  origin: ['http://localhost:3000', 'https://myapp.com'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,          // Allow cookies
  maxAge: 86400,              // Preflight cache (24 hours)
}));

// Dynamic CORS
app.use(cors({
  origin: (origin, callback) => {
    const allowedOrigins = ['http://localhost:3000'];
    if (!origin || allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
}));

// Morgan - HTTP request logger
app.use(morgan('dev'));       // Colored output for development
app.use(morgan('combined'));  // Apache combined format
app.use(morgan('tiny'));      // Minimal output

// Custom morgan format
morgan.token('user-id', (req) => req.user?.id || 'anonymous');
app.use(morgan(':method :url :status :user-id :response-time ms'));

// Cookie Parser
app.use(cookieParser('secret-key'));  // For signed cookies

// Helmet - Security headers
app.use(helmet());

// Compression
app.use(compression({
  level: 6,                   // Compression level (0-9)
  threshold: 1024,            // Min size to compress (bytes)
  filter: (req, res) => {
    if (req.headers['x-no-compression']) {
      return false;
    }
    return compression.filter(req, res);
  },
}));

// Rate Limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,   // 15 minutes
  max: 100,                   // Max requests per window
  message: 'Too many requests, please try again later',
  standardHeaders: true,      // Return rate limit info in headers
  legacyHeaders: false,
});

app.use('/api', limiter);
```

## 7.4 Custom Middleware Examples

```javascript
// Logging middleware
const requestLogger = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path} ${res.statusCode} ${duration}ms`);
  });
  
  next();
};

// Authentication middleware
const authenticate = async (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({ error: 'No token provided' });
    }
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = await User.findByPk(decoded.userId);
    
    if (!req.user) {
      return res.status(401).json({ error: 'User not found' });
    }
    
    next();
  } catch (error) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// Authorization middleware
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Access denied' });
    }
    next();
  };
};

// Usage
app.get('/admin', authenticate, authorize('admin'), adminController);

// Validation middleware
const validateBody = (schema) => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body);
    
    if (error) {
      return res.status(400).json({
        error: 'Validation failed',
        details: error.details.map(d => d.message),
      });
    }
    
    req.body = value;  // Use validated/sanitized data
    next();
  };
};

// Async middleware wrapper
const asyncHandler = (fn) => {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
};

// Usage - no try/catch needed
app.get('/users', asyncHandler(async (req, res) => {
  const users = await User.findAll();
  res.json(users);
}));
```

---

# 8. Routing Patterns

## 8.1 Route Methods

```javascript
// HTTP methods
app.get('/users', getUsers);          // Read
app.post('/users', createUser);       // Create
app.put('/users/:id', updateUser);    // Full update
app.patch('/users/:id', patchUser);   // Partial update
app.delete('/users/:id', deleteUser); // Delete

// All methods
app.all('/secret', (req, res, next) => {
  console.log('Accessing secret...');
  next();
});

// Method chaining
app.route('/books')
  .get(getBooks)
  .post(createBook)
  .put(updateBooks);

app.route('/books/:id')
  .get(getBook)
  .put(updateBook)
  .delete(deleteBook);
```

## 8.2 Route Parameters

```javascript
// Basic parameters
app.get('/users/:userId', (req, res) => {
  const { userId } = req.params;
  // userId is a string
});

// Multiple parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
});

// Optional parameters (use separate routes or regex)
app.get('/files/:name.:ext?', (req, res) => {
  // /files/image       -> { name: 'image', ext: undefined }
  // /files/image.png   -> { name: 'image', ext: 'png' }
});

// Parameter validation with regex
app.get('/users/:userId(\\d+)', (req, res) => {
  // Only matches if userId is digits
  // /users/123     -> matches
  // /users/abc     -> 404
});

// Parameter middleware (runs before route handlers)
app.param('userId', async (req, res, next, userId) => {
  try {
    const user = await User.findByPk(userId);
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    req.user = user;
    next();
  } catch (error) {
    next(error);
  }
});

// Now any route with :userId has req.user populated
app.get('/users/:userId', (req, res) => {
  res.json(req.user);
});
```

## 8.3 Router Module

```javascript
// routes/users.js
import { Router } from 'express';
import { authenticate } from '../middleware/auth.js';

const router = Router();

// Router-level middleware
router.use(authenticate);

// Routes are relative to mount path
router.get('/', getAllUsers);        // GET /users
router.get('/:id', getUserById);     // GET /users/:id
router.post('/', createUser);        // POST /users
router.put('/:id', updateUser);      // PUT /users/:id
router.delete('/:id', deleteUser);   // DELETE /users/:id

// Nested routes
router.get('/:userId/posts', getUserPosts);

export default router;

// app.js - Mount the router
import userRoutes from './routes/users.js';
import authRoutes from './routes/auth.js';
import teamRoutes from './routes/teams.js';

app.use('/api/v1/users', userRoutes);
app.use('/api/v1/auth', authRoutes);
app.use('/api/v1/teams', teamRoutes);
```

## 8.4 Route Organization Patterns

```javascript
// Pattern 1: Controller-based
// controllers/userController.js
export const getUsers = async (req, res) => { /* ... */ };
export const getUser = async (req, res) => { /* ... */ };
export const createUser = async (req, res) => { /* ... */ };

// routes/users.js
import * as userController from '../controllers/userController.js';

router.get('/', userController.getUsers);
router.get('/:id', userController.getUser);
router.post('/', userController.createUser);

// Pattern 2: Service layer
// services/userService.js
export class UserService {
  async findAll() {
    return User.findAll();
  }
  
  async findById(id) {
    return User.findByPk(id);
  }
  
  async create(data) {
    return User.create(data);
  }
}

// controllers/userController.js
import { UserService } from '../services/userService.js';

const userService = new UserService();

export const getUsers = async (req, res, next) => {
  try {
    const users = await userService.findAll();
    res.json(users);
  } catch (error) {
    next(error);
  }
};

// Pattern 3: Resource-based file structure
/*
src/
├── resources/
│   ├── users/
│   │   ├── user.model.js
│   │   ├── user.controller.js
│   │   ├── user.service.js
│   │   ├── user.routes.js
│   │   └── user.validation.js
│   ├── posts/
│   │   ├── post.model.js
│   │   └── ...
*/
```

---

# 9. Authentication & Security

## 9.1 JWT (JSON Web Tokens)

```javascript
import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET;
const JWT_EXPIRES_IN = '7d';
const JWT_REFRESH_EXPIRES_IN = '30d';

// Generate tokens
function generateTokens(userId) {
  const accessToken = jwt.sign(
    { userId, type: 'access' },
    JWT_SECRET,
    { expiresIn: JWT_EXPIRES_IN }
  );
  
  const refreshToken = jwt.sign(
    { userId, type: 'refresh' },
    JWT_SECRET,
    { expiresIn: JWT_REFRESH_EXPIRES_IN }
  );
  
  return { accessToken, refreshToken };
}

// Verify token
function verifyToken(token) {
  try {
    return jwt.verify(token, JWT_SECRET);
  } catch (error) {
    if (error instanceof jwt.TokenExpiredError) {
      throw new Error('Token expired');
    }
    if (error instanceof jwt.JsonWebTokenError) {
      throw new Error('Invalid token');
    }
    throw error;
  }
}

// Login endpoint
app.post('/auth/login', async (req, res) => {
  const { email, password } = req.body;
  
  const user = await User.findOne({ where: { email } });
  
  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  const tokens = generateTokens(user.id);
  
  // Set refresh token in HTTP-only cookie
  res.cookie('refreshToken', tokens.refreshToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 30 * 24 * 60 * 60 * 1000, // 30 days
  });
  
  res.json({
    user: { id: user.id, email: user.email, name: user.name },
    accessToken: tokens.accessToken,
  });
});

// Refresh token endpoint
app.post('/auth/refresh', async (req, res) => {
  const refreshToken = req.cookies.refreshToken;
  
  if (!refreshToken) {
    return res.status(401).json({ error: 'Refresh token required' });
  }
  
  try {
    const decoded = verifyToken(refreshToken);
    
    if (decoded.type !== 'refresh') {
      return res.status(401).json({ error: 'Invalid token type' });
    }
    
    const tokens = generateTokens(decoded.userId);
    
    res.cookie('refreshToken', tokens.refreshToken, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 30 * 24 * 60 * 60 * 1000,
    });
    
    res.json({ accessToken: tokens.accessToken });
  } catch (error) {
    res.status(401).json({ error: error.message });
  }
});

// Logout
app.post('/auth/logout', (req, res) => {
  res.clearCookie('refreshToken');
  res.json({ message: 'Logged out' });
});
```

## 9.2 Password Hashing

```javascript
import bcrypt from 'bcrypt';

const SALT_ROUNDS = 12;

// Hash password
async function hashPassword(password) {
  return bcrypt.hash(password, SALT_ROUNDS);
}

// Compare password
async function comparePassword(password, hash) {
  return bcrypt.compare(password, hash);
}

// Registration
app.post('/auth/register', async (req, res) => {
  const { email, password, name } = req.body;
  
  // Check if user exists
  const existingUser = await User.findOne({ where: { email } });
  if (existingUser) {
    return res.status(400).json({ error: 'Email already registered' });
  }
  
  // Hash password
  const hashedPassword = await hashPassword(password);
  
  // Create user
  const user = await User.create({
    email,
    password: hashedPassword,
    name,
  });
  
  // Generate tokens
  const tokens = generateTokens(user.id);
  
  res.status(201).json({
    user: { id: user.id, email: user.email, name: user.name },
    accessToken: tokens.accessToken,
  });
});
```

## 9.3 OAuth 2.0 with Arctic

```javascript
// Based on CodeHealth-AI backend
import { Google, GitHub } from 'arctic';

// Initialize OAuth providers
const google = new Google(
  process.env.GOOGLE_CLIENT_ID,
  process.env.GOOGLE_CLIENT_SECRET,
  process.env.GOOGLE_REDIRECT_URI
);

const github = new GitHub(
  process.env.GITHUB_CLIENT_ID,
  process.env.GITHUB_CLIENT_SECRET,
  process.env.GITHUB_REDIRECT_URI
);

// Initiate OAuth flow
app.get('/auth/google', (req, res) => {
  const state = crypto.randomBytes(16).toString('hex');
  const scopes = ['openid', 'email', 'profile'];
  
  // Store state in session/cookie for verification
  res.cookie('oauth_state', state, { httpOnly: true, maxAge: 60000 });
  
  const url = google.createAuthorizationURL(state, scopes);
  res.redirect(url.toString());
});

// OAuth callback
app.get('/auth/google/callback', async (req, res) => {
  const { code, state } = req.query;
  const storedState = req.cookies.oauth_state;
  
  // Verify state
  if (state !== storedState) {
    return res.status(400).json({ error: 'Invalid state' });
  }
  
  try {
    // Exchange code for tokens
    const tokens = await google.validateAuthorizationCode(code);
    
    // Get user info
    const response = await fetch('https://openidconnect.googleapis.com/v1/userinfo', {
      headers: { Authorization: `Bearer ${tokens.accessToken}` },
    });
    const googleUser = await response.json();
    
    // Find or create user
    let user = await User.findOne({ 
      where: { email: googleUser.email } 
    });
    
    if (!user) {
      user = await User.create({
        email: googleUser.email,
        name: googleUser.name,
        picture: googleUser.picture,
        provider: 'google',
        providerId: googleUser.sub,
      });
    }
    
    // Generate app tokens
    const appTokens = generateTokens(user.id);
    
    // Redirect to frontend with token
    res.redirect(`${process.env.FRONTEND_URL}/auth/callback?token=${appTokens.accessToken}`);
  } catch (error) {
    console.error('OAuth error:', error);
    res.redirect(`${process.env.FRONTEND_URL}/auth/error`);
  }
});
```

## 9.4 Auth Middleware

```javascript
// middleware/auth.middleware.js

export const protectRoute = async (req, res, next) => {
  try {
    // Get token from header or cookie
    let token = null;
    
    if (req.headers.authorization?.startsWith('Bearer ')) {
      token = req.headers.authorization.split(' ')[1];
    } else if (req.cookies.accessToken) {
      token = req.cookies.accessToken;
    }
    
    if (!token) {
      return res.status(401).json({ error: 'Authentication required' });
    }
    
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Get user
    const user = await User.findByPk(decoded.userId, {
      attributes: { exclude: ['password'] },
    });
    
    if (!user) {
      return res.status(401).json({ error: 'User not found' });
    }
    
    if (!user.isActive) {
      return res.status(401).json({ error: 'Account deactivated' });
    }
    
    // Attach user to request
    req.user = user;
    next();
  } catch (error) {
    if (error instanceof jwt.TokenExpiredError) {
      return res.status(401).json({ error: 'Token expired' });
    }
    return res.status(401).json({ error: 'Invalid token' });
  }
};

// Role-based authorization
export const requireRole = (...roles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Authentication required' });
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    
    next();
  };
};

// Usage
app.get('/admin/users', 
  protectRoute, 
  requireRole('admin', 'superadmin'), 
  getAdminUsers
);
```

---

# 10. Error Handling

## 10.1 Error Types

```javascript
// Custom error classes

class AppError extends Error {
  constructor(message, statusCode, code = null) {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;  // Distinguishes from programming errors
    
    Error.captureStackTrace(this, this.constructor);
  }
}

class NotFoundError extends AppError {
  constructor(message = 'Resource not found') {
    super(message, 404, 'NOT_FOUND');
  }
}

class ValidationError extends AppError {
  constructor(message, errors = []) {
    super(message, 400, 'VALIDATION_ERROR');
    this.errors = errors;
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Authentication required') {
    super(message, 401, 'UNAUTHORIZED');
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Access denied') {
    super(message, 403, 'FORBIDDEN');
  }
}

class ConflictError extends AppError {
  constructor(message = 'Resource already exists') {
    super(message, 409, 'CONFLICT');
  }
}

// Usage
throw new NotFoundError('User not found');
throw new ValidationError('Invalid input', [
  { field: 'email', message: 'Invalid email format' },
]);
```

## 10.2 Error Handling Middleware

```javascript
// Async handler wrapper
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

// 404 handler (for unmatched routes)
app.use((req, res, next) => {
  next(new NotFoundError(`Route ${req.method} ${req.path} not found`));
});

// Global error handler (must have 4 parameters)
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  // Default values
  let statusCode = err.statusCode || 500;
  let message = err.message || 'Internal Server Error';
  let code = err.code || 'INTERNAL_ERROR';
  
  // Handle specific error types
  if (err.name === 'SequelizeValidationError') {
    statusCode = 400;
    code = 'VALIDATION_ERROR';
    message = 'Validation failed';
  }
  
  if (err.name === 'SequelizeUniqueConstraintError') {
    statusCode = 409;
    code = 'CONFLICT';
    message = 'Resource already exists';
  }
  
  if (err.name === 'JsonWebTokenError') {
    statusCode = 401;
    code = 'INVALID_TOKEN';
    message = 'Invalid token';
  }
  
  // Response format
  const response = {
    success: false,
    error: {
      code,
      message,
      ...(process.env.NODE_ENV === 'development' && {
        stack: err.stack,
      }),
      ...(err.errors && { errors: err.errors }),
    },
  };
  
  res.status(statusCode).json(response);
});
```

## 10.3 Centralized Error Handling

```javascript
// utils/errorHandler.js

export function handleError(error, req, res) {
  // Log error
  console.error({
    timestamp: new Date().toISOString(),
    method: req.method,
    path: req.path,
    userId: req.user?.id,
    error: {
      name: error.name,
      message: error.message,
      stack: error.stack,
    },
  });
  
  // Report to monitoring service (e.g., Sentry)
  if (process.env.NODE_ENV === 'production') {
    // reportToSentry(error, req);
  }
  
  // Determine if error is operational (expected)
  const isOperational = error.isOperational === true;
  
  if (!isOperational) {
    // Unexpected error - notify admins, potentially restart
    // sendAlertToAdmins(error);
    
    // In production, don't expose internal error details
    if (process.env.NODE_ENV === 'production') {
      res.status(500).json({
        success: false,
        error: {
          code: 'INTERNAL_ERROR',
          message: 'An unexpected error occurred',
        },
      });
      return;
    }
  }
  
  // Send error response
  res.status(error.statusCode || 500).json({
    success: false,
    error: {
      code: error.code || 'ERROR',
      message: error.message,
      ...(error.errors && { errors: error.errors }),
      ...(process.env.NODE_ENV === 'development' && {
        stack: error.stack,
      }),
    },
  });
}
```

---

# 11. API Design Patterns

## 11.1 RESTful API Structure

```javascript
// RESTful conventions

const REST_CONVENTIONS = {
  // Resource naming (nouns, plural)
  resources: {
    good: '/users, /posts, /comments',
    bad: '/getUsers, /createPost, /user-list',
  },
  
  // HTTP methods
  methods: {
    GET: 'Read (idempotent)',
    POST: 'Create',
    PUT: 'Full update (idempotent)',
    PATCH: 'Partial update',
    DELETE: 'Delete (idempotent)',
  },
  
  // Status codes
  statusCodes: {
    200: 'OK - Success',
    201: 'Created - Resource created',
    204: 'No Content - Success, no body',
    400: 'Bad Request - Validation error',
    401: 'Unauthorized - Auth required',
    403: 'Forbidden - No permission',
    404: 'Not Found - Resource not found',
    409: 'Conflict - Already exists',
    422: 'Unprocessable Entity - Semantic error',
    429: 'Too Many Requests - Rate limited',
    500: 'Internal Server Error',
  },
};

// Example routes
// GET    /api/v1/users           - List users
// GET    /api/v1/users/:id       - Get user
// POST   /api/v1/users           - Create user
// PUT    /api/v1/users/:id       - Update user (full)
// PATCH  /api/v1/users/:id       - Update user (partial)
// DELETE /api/v1/users/:id       - Delete user

// Nested resources
// GET    /api/v1/users/:userId/posts     - Get user's posts
// POST   /api/v1/users/:userId/posts     - Create post for user
```

## 11.2 Response Formatting

```javascript
// Consistent API response structure

// Success response
const successResponse = (res, data, statusCode = 200, meta = {}) => {
  res.status(statusCode).json({
    success: true,
    data,
    ...meta,
  });
};

// Error response
const errorResponse = (res, error, statusCode = 500) => {
  res.status(statusCode).json({
    success: false,
    error: {
      code: error.code || 'ERROR',
      message: error.message,
    },
  });
};

// Paginated response
const paginatedResponse = (res, data, pagination) => {
  res.json({
    success: true,
    data,
    pagination: {
      page: pagination.page,
      limit: pagination.limit,
      total: pagination.total,
      totalPages: Math.ceil(pagination.total / pagination.limit),
      hasNextPage: pagination.page < Math.ceil(pagination.total / pagination.limit),
      hasPrevPage: pagination.page > 1,
    },
  });
};

// Usage
app.get('/users', async (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const offset = (page - 1) * limit;
  
  const { count, rows } = await User.findAndCountAll({
    limit: parseInt(limit),
    offset,
  });
  
  paginatedResponse(res, rows, {
    page: parseInt(page),
    limit: parseInt(limit),
    total: count,
  });
});
```

## 11.3 Filtering, Sorting, Pagination

```javascript
// Query parameters for flexible APIs

app.get('/api/posts', async (req, res) => {
  const {
    // Pagination
    page = 1,
    limit = 20,
    
    // Sorting
    sortBy = 'createdAt',
    sortOrder = 'desc',
    
    // Filtering
    status,
    authorId,
    
    // Search
    search,
    
    // Field selection
    fields,
  } = req.query;
  
  // Build query
  const where = {};
  
  if (status) {
    where.status = status;
  }
  
  if (authorId) {
    where.authorId = authorId;
  }
  
  if (search) {
    where.title = { [Op.iLike]: `%${search}%` };
  }
  
  // Field selection
  const attributes = fields ? fields.split(',') : undefined;
  
  const { count, rows } = await Post.findAndCountAll({
    where,
    order: [[sortBy, sortOrder.toUpperCase()]],
    limit: parseInt(limit),
    offset: (parseInt(page) - 1) * parseInt(limit),
    attributes,
    include: [{ model: User, as: 'author', attributes: ['id', 'name'] }],
  });
  
  res.json({
    success: true,
    data: rows,
    pagination: {
      page: parseInt(page),
      limit: parseInt(limit),
      total: count,
      totalPages: Math.ceil(count / parseInt(limit)),
    },
  });
});

// Example queries:
// GET /api/posts?page=2&limit=10
// GET /api/posts?sortBy=title&sortOrder=asc
// GET /api/posts?status=published&authorId=123
// GET /api/posts?search=javascript
// GET /api/posts?fields=id,title,createdAt
```

## 11.4 API Versioning

```javascript
// URL versioning (most common)
app.use('/api/v1', v1Routes);
app.use('/api/v2', v2Routes);

// Header versioning
app.use('/api', (req, res, next) => {
  const version = req.headers['api-version'] || 'v1';
  req.apiVersion = version;
  next();
});

// Version-specific routes
app.get('/api/users', (req, res) => {
  if (req.apiVersion === 'v2') {
    return getUsersV2(req, res);
  }
  return getUsersV1(req, res);
});
```

---

# 12. Interview Questions

## 12.1 Node.js Core Questions

### Q1: Explain the Node.js event loop and its phases

```javascript
// Answer:
const EVENT_LOOP_ANSWER = {
  phases: [
    'timers - Execute setTimeout/setInterval callbacks',
    'pending callbacks - Execute I/O callbacks deferred to next iteration',
    'idle, prepare - Internal use only',
    'poll - Retrieve new I/O events and execute callbacks',
    'check - Execute setImmediate() callbacks',
    'close callbacks - Execute close event callbacks',
  ],
  
  microtasks: 'process.nextTick and Promises run between phases',
  
  keyPoints: [
    'Single-threaded for JavaScript execution',
    'libuv handles async I/O using thread pool',
    'Non-blocking I/O allows high concurrency',
  ],
};
```

### Q2: What is the difference between process.nextTick() and setImmediate()?

```javascript
// process.nextTick() - Executes BEFORE the event loop continues
// setImmediate() - Executes in the check phase of event loop

console.log('1');
setImmediate(() => console.log('2 - setImmediate'));
process.nextTick(() => console.log('3 - nextTick'));
console.log('4');

// Output: 1, 4, 3 - nextTick, 2 - setImmediate

// Use process.nextTick when you need callback to run immediately
// Use setImmediate when you want to yield to I/O
```

### Q3: How does Node.js handle child processes?

```javascript
import { spawn, exec, fork } from 'child_process';

// spawn - Streaming, good for large outputs
const ls = spawn('ls', ['-la']);
ls.stdout.on('data', (data) => console.log(`stdout: ${data}`));

// exec - Buffered, good for small outputs
exec('ls -la', (error, stdout, stderr) => {
  console.log(`stdout: ${stdout}`);
});

// fork - Special case for Node.js processes with IPC
const child = fork('worker.js');
child.send({ type: 'START' });
child.on('message', (msg) => console.log('From child:', msg));
```

### Q4: Explain clustering in Node.js

```javascript
import cluster from 'cluster';
import os from 'os';
import http from 'http';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
    cluster.fork(); // Restart worker
  });
} else {
  http.createServer((req, res) => {
    res.end(`Worker ${process.pid}`);
  }).listen(8000);
}
```

### Q5: What are Worker Threads and when should you use them?

```javascript
import { Worker, isMainThread, parentPort, workerData } from 'worker_threads';

// Worker Threads are for CPU-intensive tasks
// They share memory (unlike child processes)

if (isMainThread) {
  // Main thread
  const worker = new Worker('./worker.js', {
    workerData: { numbers: [1, 2, 3, 4, 5] }
  });
  
  worker.on('message', (result) => console.log('Result:', result));
  worker.on('error', (err) => console.error('Error:', err));
} else {
  // Worker thread
  const sum = workerData.numbers.reduce((a, b) => a + b, 0);
  parentPort.postMessage(sum);
}

// Use Worker Threads for:
// - CPU-intensive calculations
// - Image/video processing
// - Complex data transformations

// DON'T use for:
// - I/O operations (use async I/O instead)
// - Simple operations (overhead not worth it)
```

## 12.2 Express.js Questions

### Q6: Explain middleware execution order

```javascript
// Middleware executes in order of registration

app.use(middleware1);     // 1st
app.use(middleware2);     // 2nd
app.use('/api', apiRouter); // 3rd (for /api routes)
app.use(errorHandler);    // Last

// Each middleware must call next() to continue
// Error-handling middleware has 4 parameters: (err, req, res, next)
```

### Q7: How do you handle errors in async Express routes?

```javascript
// Problem: Async errors don't propagate to error handler
app.get('/broken', async (req, res) => {
  throw new Error('This crashes the server!');
});

// Solution 1: Try-catch
app.get('/safe', async (req, res, next) => {
  try {
    const data = await someAsyncOperation();
    res.json(data);
  } catch (error) {
    next(error);
  }
});

// Solution 2: Wrapper function
const asyncHandler = (fn) => (req, res, next) => 
  Promise.resolve(fn(req, res, next)).catch(next);

app.get('/clean', asyncHandler(async (req, res) => {
  const data = await someAsyncOperation();
  res.json(data);
}));

// Solution 3: express-async-errors (just import it)
import 'express-async-errors';
```

### Q8: What's the difference between app.use() and app.get()?

```javascript
// app.use() - Matches any HTTP method, path prefix matching
app.use('/api', handler);  // Matches /api, /api/users, /api/posts

// app.get() - Matches only GET method, exact path (with params)
app.get('/api', handler);  // Only matches GET /api exactly
```

## 12.3 Authentication Questions

### Q9: JWT vs Session-based authentication

```javascript
const JWT_VS_SESSION = {
  jwt: {
    pros: [
      'Stateless - no server storage needed',
      'Works across domains/services',
      'Good for mobile apps',
      'Scalable - no session sync needed',
    ],
    cons: [
      'Cannot invalidate before expiry',
      'Token size larger than session ID',
      'Need refresh token strategy',
    ],
  },
  
  session: {
    pros: [
      'Can invalidate immediately',
      'Smaller cookie size',
      'Server controls session',
    ],
    cons: [
      'Requires session storage',
      'Scaling needs session sync',
      'CSRF protection needed',
    ],
  },
};
```

### Q10: Where should you store JWT tokens on the client?

```javascript
const TOKEN_STORAGE = {
  // HTTP-only cookie (RECOMMENDED for web)
  httpOnlyCookie: {
    pros: ['Protected from XSS'],
    cons: ['Vulnerable to CSRF - use SameSite'],
  },
  
  // localStorage
  localStorage: {
    pros: ['Easy to implement'],
    cons: ['Vulnerable to XSS attacks'],
  },
  
  // Memory only (most secure for SPA)
  memory: {
    pros: ['Protected from XSS'],
    cons: ['Lost on page refresh'],
  },
  
  recommendation: 'HTTP-only cookie with SameSite=Strict for web apps',
};
```

---

# 13. Coding Challenges

## Challenge 1: Implement a Rate Limiter

```javascript
// Implement a rate limiter using sliding window

class RateLimiter {
  constructor(windowMs, maxRequests) {
    this.windowMs = windowMs;
    this.maxRequests = maxRequests;
    this.clients = new Map();
  }
  
  isAllowed(clientId) {
    const now = Date.now();
    const windowStart = now - this.windowMs;
    
    if (!this.clients.has(clientId)) {
      this.clients.set(clientId, []);
    }
    
    const requests = this.clients.get(clientId);
    
    // Remove old requests outside window
    const validRequests = requests.filter(time => time > windowStart);
    this.clients.set(clientId, validRequests);
    
    if (validRequests.length < this.maxRequests) {
      validRequests.push(now);
      return true;
    }
    
    return false;
  }
}

// Express middleware version
function rateLimitMiddleware(windowMs, maxRequests) {
  const limiter = new RateLimiter(windowMs, maxRequests);
  
  return (req, res, next) => {
    const clientId = req.ip;
    
    if (limiter.isAllowed(clientId)) {
      next();
    } else {
      res.status(429).json({ error: 'Too many requests' });
    }
  };
}
```

## Challenge 2: Implement Promise.all from scratch

```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    if (!Array.isArray(promises)) {
      return reject(new TypeError('Argument must be an array'));
    }
    
    if (promises.length === 0) {
      return resolve([]);
    }
    
    const results = new Array(promises.length);
    let completed = 0;
    
    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then((value) => {
          results[index] = value;
          completed++;
          
          if (completed === promises.length) {
            resolve(results);
          }
        })
        .catch(reject);
    });
  });
}

// Test
const p1 = Promise.resolve(1);
const p2 = new Promise(resolve => setTimeout(() => resolve(2), 100));
const p3 = Promise.resolve(3);

promiseAll([p1, p2, p3]).then(console.log); // [1, 2, 3]
```

## Challenge 3: Implement a Simple LRU Cache

```javascript
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = new Map();
  }
  
  get(key) {
    if (!this.cache.has(key)) {
      return -1;
    }
    
    // Move to end (most recently used)
    const value = this.cache.get(key);
    this.cache.delete(key);
    this.cache.set(key, value);
    return value;
  }
  
  put(key, value) {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.capacity) {
      // Delete least recently used (first item)
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    
    this.cache.set(key, value);
  }
}

// Redis middleware version
const createCacheMiddleware = (redis, ttl = 60) => {
  return async (req, res, next) => {
    if (req.method !== 'GET') return next();
    
    const key = `cache:${req.originalUrl}`;
    
    try {
      const cached = await redis.get(key);
      if (cached) {
        return res.json(JSON.parse(cached));
      }
      
      // Override res.json to cache response
      const originalJson = res.json.bind(res);
      res.json = (body) => {
        redis.setex(key, ttl, JSON.stringify(body));
        return originalJson(body);
      };
      
      next();
    } catch (error) {
      next();
    }
  };
};
```

## Challenge 4: Implement Event Emitter

```javascript
class EventEmitter {
  constructor() {
    this.events = new Map();
  }
  
  on(event, listener) {
    if (!this.events.has(event)) {
      this.events.set(event, []);
    }
    this.events.get(event).push(listener);
    return this;
  }
  
  once(event, listener) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      listener.apply(this, args);
    };
    wrapper.originalListener = listener;
    return this.on(event, wrapper);
  }
  
  off(event, listener) {
    if (!this.events.has(event)) return this;
    
    const listeners = this.events.get(event);
    const index = listeners.findIndex(
      l => l === listener || l.originalListener === listener
    );
    
    if (index !== -1) {
      listeners.splice(index, 1);
    }
    return this;
  }
  
  emit(event, ...args) {
    if (!this.events.has(event)) return false;
    
    this.events.get(event).forEach(listener => {
      listener.apply(this, args);
    });
    return true;
  }
}

// Usage
const emitter = new EventEmitter();

emitter.on('data', (data) => console.log('Received:', data));
emitter.once('connect', () => console.log('Connected!'));

emitter.emit('connect');  // "Connected!"
emitter.emit('connect');  // (nothing - once listener removed)
emitter.emit('data', { message: 'Hello' }); // "Received: { message: 'Hello' }"
```

## Challenge 5: Debounce and Throttle

```javascript
// Debounce - Executes after delay, resets on each call
function debounce(fn, delay) {
  let timeoutId;
  
  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn.apply(this, args), delay);
  };
}

// Throttle - Executes at most once per interval
function throttle(fn, interval) {
  let lastTime = 0;
  let timeoutId;
  
  return function(...args) {
    const now = Date.now();
    const remaining = interval - (now - lastTime);
    
    if (remaining <= 0) {
      clearTimeout(timeoutId);
      lastTime = now;
      fn.apply(this, args);
    } else if (!timeoutId) {
      timeoutId = setTimeout(() => {
        lastTime = Date.now();
        timeoutId = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}

// Express rate limit using throttle
const throttledHandler = throttle(async (req, res) => {
  // Heavy operation
  const result = await heavyComputation();
  res.json(result);
}, 1000);
```

---

# 14. Advanced Topics

## 14.1 Graceful Shutdown

```javascript
import http from 'http';

const server = http.createServer(app);
let isShuttingDown = false;

// Track active connections
const connections = new Set();

server.on('connection', (conn) => {
  connections.add(conn);
  conn.on('close', () => connections.delete(conn));
});

function shutdown(signal) {
  if (isShuttingDown) return;
  isShuttingDown = true;
  
  console.log(`Received ${signal}, starting graceful shutdown...`);
  
  // Stop accepting new connections
  server.close(async () => {
    console.log('HTTP server closed');
    
    // Close database connections
    await sequelize.close();
    console.log('Database connections closed');
    
    // Close Redis
    await redis.quit();
    console.log('Redis connection closed');
    
    process.exit(0);
  });
  
  // Force close after timeout
  setTimeout(() => {
    console.error('Forcing shutdown after timeout');
    connections.forEach(conn => conn.destroy());
    process.exit(1);
  }, 30000);
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));

// Health check endpoint
app.get('/health', (req, res) => {
  if (isShuttingDown) {
    res.status(503).json({ status: 'shutting_down' });
  } else {
    res.json({ status: 'healthy' });
  }
});
```

## 14.2 Performance Optimization

```javascript
// 1. Use streaming for large data
app.get('/large-file', (req, res) => {
  const stream = fs.createReadStream('large-file.csv');
  stream.pipe(res);
});

// 2. Use compression
import compression from 'compression';
app.use(compression());

// 3. Cache responses
app.get('/api/data', async (req, res) => {
  const cacheKey = `data:${req.query.id}`;
  const cached = await redis.get(cacheKey);
  
  if (cached) {
    return res.json(JSON.parse(cached));
  }
  
  const data = await fetchData(req.query.id);
  await redis.setex(cacheKey, 300, JSON.stringify(data));
  res.json(data);
});

// 4. Use connection pooling
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// 5. Avoid blocking operations
// BAD
const data = fs.readFileSync('file.txt');

// GOOD
const data = await fs.promises.readFile('file.txt');
```

## 14.3 Security Best Practices

```javascript
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';

// Security headers
app.use(helmet());

// Rate limiting
app.use(rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
}));

// Input validation
import Joi from 'joi';

const userSchema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required(),
});

app.post('/users', async (req, res) => {
  const { error, value } = userSchema.validate(req.body);
  if (error) {
    return res.status(400).json({ error: error.details });
  }
  // Use validated 'value' not 'req.body'
});

// Prevent NoSQL injection
app.get('/users/:id', async (req, res) => {
  // Validate ID format
  if (!/^\d+$/.test(req.params.id)) {
    return res.status(400).json({ error: 'Invalid ID' });
  }
  // ...
});

// Use parameterized queries
const users = await sequelize.query(
  'SELECT * FROM users WHERE id = :id',
  { replacements: { id: userId } }
);
```

---

# 15. Quick Reference

## HTTP Status Codes

```javascript
const STATUS_CODES = {
  // Success
  200: 'OK',
  201: 'Created',
  204: 'No Content',
  
  // Client errors
  400: 'Bad Request',
  401: 'Unauthorized',
  403: 'Forbidden',
  404: 'Not Found',
  409: 'Conflict',
  422: 'Unprocessable Entity',
  429: 'Too Many Requests',
  
  // Server errors
  500: 'Internal Server Error',
  502: 'Bad Gateway',
  503: 'Service Unavailable',
};
```

## Common Express Patterns

```javascript
// Async route handler
const asyncHandler = fn => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

// Validation middleware
const validate = (schema) => (req, res, next) => {
  const { error } = schema.validate(req.body);
  if (error) return res.status(400).json({ error: error.message });
  next();
};

// Auth middleware
const auth = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });
  try {
    req.user = jwt.verify(token, secret);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
};
```

---

**🎉 Part 1 Complete: Node.js & Express.js**

**Topics Covered:**
- Node.js Fundamentals & Event Loop
- V8 Engine & Performance
- Streams & Buffers
- Module Systems (CJS/ESM)
- Express.js Architecture
- Middleware Patterns
- Routing & Controllers
- JWT & OAuth Authentication
- Error Handling Patterns
- API Design Best Practices
- 10+ Interview Questions
- 5+ Coding Challenges
- Security & Performance Tips

---

# 16. Security Deep Dive

## 16.1 Understanding Security Threats (Beginner Friendly)

```javascript
/*
🔒 OWASP Top 10 Security Risks Explained Simply:

1. INJECTION
   - What: Attacker inserts malicious code into your app
   - Example: SQL Injection - user enters: ' OR '1'='1' -- in login
   - Fix: Use parameterized queries, never concatenate user input

2. BROKEN AUTHENTICATION
   - What: Weak passwords, session hijacking
   - Fix: Strong password hashing (bcrypt), secure sessions, MFA

3. SENSITIVE DATA EXPOSURE
   - What: Passwords, credit cards visible in logs/responses
   - Fix: Encrypt data, use HTTPS, never log sensitive info

4. XSS (Cross-Site Scripting)
   - What: Attacker injects JavaScript into your pages
   - Example: <script>steal_cookies()</script>
   - Fix: Sanitize all user input, use Content-Security-Policy

5. CSRF (Cross-Site Request Forgery)
   - What: Attacker tricks user into making unwanted requests
   - Fix: CSRF tokens, SameSite cookies

6. INSECURE DESERIALIZATION
   - What: Malicious serialized objects execute code
   - Fix: Validate all serialized data

7. USING VULNERABLE DEPENDENCIES
   - What: Old npm packages with known vulnerabilities
   - Fix: npm audit, keep dependencies updated

8. INSUFFICIENT LOGGING
   - What: Can't detect attacks because no logs
   - Fix: Log all security events, monitor logs
*/
```

## 16.2 Input Validation & Sanitization

```javascript
import Joi from 'joi';
import xss from 'xss';
import validator from 'validator';

// 1. JOI VALIDATION (Schema-based)
// Best practice: Define strict schemas for all input

const userRegistrationSchema = Joi.object({
  email: Joi.string()
    .email()
    .required()
    .messages({
      'string.email': 'Please provide a valid email address',
      'any.required': 'Email is required',
    }),
  
  password: Joi.string()
    .min(8)
    .max(128)
    .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])/)
    .required()
    .messages({
      'string.min': 'Password must be at least 8 characters',
      'string.pattern.base': 'Password must include uppercase, lowercase, number, and special character',
    }),
  
  name: Joi.string()
    .min(2)
    .max(100)
    .pattern(/^[a-zA-Z\s]+$/)
    .required(),
  
  age: Joi.number()
    .integer()
    .min(13)
    .max(120)
    .optional(),
  
  website: Joi.string()
    .uri({ scheme: ['http', 'https'] })
    .optional(),
});

// Validation middleware
const validate = (schema) => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body, {
      abortEarly: false,    // Get all errors, not just first
      stripUnknown: true,   // Remove unknown fields
    });
    
    if (error) {
      const errors = error.details.map(detail => ({
        field: detail.path.join('.'),
        message: detail.message,
      }));
      return res.status(400).json({ errors });
    }
    
    req.body = value;  // Use validated/sanitized data
    next();
  };
};

// Usage
app.post('/register', validate(userRegistrationSchema), async (req, res) => {
  // req.body is now validated and sanitized
  const user = await User.create(req.body);
  res.status(201).json(user);
});

// 2. XSS PREVENTION
// Sanitize HTML content to prevent script injection

const sanitizeContent = (content) => {
  return xss(content, {
    whiteList: {
      p: [],
      br: [],
      b: [],
      i: [],
      strong: [],
      em: [],
      a: ['href', 'title', 'target'],
    },
    stripIgnoreTag: true,
    stripIgnoreTagBody: ['script', 'style'],
  });
};

// Middleware to sanitize all string inputs
const sanitizeInput = (req, res, next) => {
  const sanitizeObject = (obj) => {
    for (const key in obj) {
      if (typeof obj[key] === 'string') {
        obj[key] = xss(obj[key]);
      } else if (typeof obj[key] === 'object') {
        sanitizeObject(obj[key]);
      }
    }
  };
  
  if (req.body) sanitizeObject(req.body);
  if (req.query) sanitizeObject(req.query);
  if (req.params) sanitizeObject(req.params);
  
  next();
};
```

## 16.3 SQL Injection Prevention

```javascript
// ❌ VULNERABLE - Never do this!
const vulnerableQuery = (email) => {
  // User can enter: ' OR '1'='1' -- to bypass authentication
  return `SELECT * FROM users WHERE email = '${email}'`;
};

// ✅ SAFE - Parameterized queries
// Sequelize automatically uses parameterized queries
const user = await User.findOne({
  where: { email: userInput }  // SAFE - Sequelize escapes properly
});

// ✅ SAFE - Raw query with replacements
const users = await sequelize.query(
  'SELECT * FROM users WHERE email = :email AND status = :status',
  {
    replacements: { email: userInput, status: 'active' },
    type: sequelize.QueryTypes.SELECT,
  }
);

// ❌ DON'T use string interpolation in raw queries
// const query = `SELECT * FROM users WHERE email = '${email}'`; // VULNERABLE!
```

## 16.4 Security Headers with Helmet

```javascript
import helmet from 'helmet';

// Basic usage - applies sensible defaults
app.use(helmet());

// Detailed configuration
app.use(helmet({
  // Content-Security-Policy - Prevents XSS
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'", 'cdn.example.com'],
      styleSrc: ["'self'", "'unsafe-inline'", 'fonts.googleapis.com'],
      imgSrc: ["'self'", 'data:', 'https:'],
      connectSrc: ["'self'", 'api.example.com'],
      fontSrc: ["'self'", 'fonts.gstatic.com'],
      objectSrc: ["'none'"],
      frameSrc: ["'none'"],
    },
  },
  
  // X-Frame-Options - Prevents clickjacking
  frameguard: { action: 'deny' },
  
  // X-Content-Type-Options - Prevents MIME sniffing
  noSniff: true,
  
  // X-XSS-Protection - Old XSS protection (browsers)
  xssFilter: true,
  
  // HSTS - Force HTTPS
  hsts: {
    maxAge: 31536000, // 1 year
    includeSubDomains: true,
    preload: true,
  },
  
  // Referrer-Policy - Control referrer header
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
}));
```

## 16.5 Rate Limiting Strategies

```javascript
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';

// Basic rate limiter
const basicLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100,                   // 100 requests per window
  message: { error: 'Too many requests, please try again later' },
  standardHeaders: true,      // Return rate limit info in headers
  legacyHeaders: false,       // Disable X-RateLimit-* headers
});

// Strict limiter for login/auth endpoints
const authLimiter = rateLimit({
  windowMs: 60 * 60 * 1000,  // 1 hour
  max: 5,                     // 5 attempts per hour
  message: { error: 'Too many login attempts, try again in an hour' },
  skipSuccessfulRequests: true, // Don't count successful logins
});

// Redis-backed limiter (for distributed systems)
const redisLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args) => redis.call(...args),
  }),
  windowMs: 15 * 60 * 1000,
  max: 100,
});

// Apply different limiters
app.use('/api/', basicLimiter);
app.use('/auth/login', authLimiter);
app.use('/auth/register', authLimiter);

// Dynamic rate limiting based on user
const dynamicLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: (req) => {
    if (req.user?.isPremium) return 1000;  // Premium users
    if (req.user) return 100;              // Logged in users
    return 20;                              // Anonymous users
  },
  keyGenerator: (req) => req.user?.id || req.ip,
});
```

## 16.6 CORS Security

```javascript
import cors from 'cors';

// DON'T use in production - allows all origins
// app.use(cors()); // DANGEROUS!

// Production CORS configuration
const corsOptions = {
  // Whitelist specific origins
  origin: (origin, callback) => {
    const allowedOrigins = [
      'https://myapp.com',
      'https://www.myapp.com',
      'https://admin.myapp.com',
    ];
    
    // Allow requests with no origin (mobile apps, Postman)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  
  // Allowed HTTP methods
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  
  // Allowed headers
  allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With'],
  
  // Allow credentials (cookies, authorization headers)
  credentials: true,
  
  // Preflight cache duration
  maxAge: 86400, // 24 hours
};

app.use(cors(corsOptions));
```

## 16.7 Environment Security

```javascript
// config/security.js

// NEVER hardcode secrets!
// ❌ BAD
const JWT_SECRET = 'my-secret-key';

// ✅ GOOD - Use environment variables
const JWT_SECRET = process.env.JWT_SECRET;

// Validate required environment variables at startup
const requiredEnvVars = [
  'DATABASE_URL',
  'REDIS_URL',
  'JWT_SECRET',
  'SESSION_SECRET',
];

for (const envVar of requiredEnvVars) {
  if (!process.env[envVar]) {
    console.error(`Missing required environment variable: ${envVar}`);
    process.exit(1);
  }
}

// Secrets should be:
// - At least 32 characters for JWT secrets
// - Randomly generated (use crypto.randomBytes)
// - Different for each environment (dev, staging, prod)
// - Rotated periodically
// - Stored securely (not in git!)

import crypto from 'crypto';

// Generate a secure secret
const generateSecret = () => {
  return crypto.randomBytes(64).toString('hex');
};

// .gitignore should include:
// .env
// .env.local
// .env.production
// *.pem
// *.key
```

---

# 17. Testing Node.js Applications

## 17.1 Unit Testing with Jest

```javascript
// __tests__/userService.test.js
import { UserService } from '../services/userService';
import { User } from '../models/User';

// Mock the User model
jest.mock('../models/User');

describe('UserService', () => {
  let userService;
  
  beforeEach(() => {
    userService = new UserService();
    jest.clearAllMocks();  // Clear mocks between tests
  });
  
  describe('findById', () => {
    it('should return user when found', async () => {
      // Arrange
      const mockUser = { id: 1, name: 'John', email: 'john@example.com' };
      User.findByPk.mockResolvedValue(mockUser);
      
      // Act
      const result = await userService.findById(1);
      
      // Assert
      expect(User.findByPk).toHaveBeenCalledWith(1);
      expect(result).toEqual(mockUser);
    });
    
    it('should return null when user not found', async () => {
      User.findByPk.mockResolvedValue(null);
      
      const result = await userService.findById(999);
      
      expect(result).toBeNull();
    });
    
    it('should throw error on database failure', async () => {
      User.findByPk.mockRejectedValue(new Error('Database error'));
      
      await expect(userService.findById(1)).rejects.toThrow('Database error');
    });
  });
  
  describe('create', () => {
    it('should create user with hashed password', async () => {
      const userData = { email: 'test@example.com', password: 'password123' };
      const mockUser = { id: 1, ...userData, password: 'hashed' };
      User.create.mockResolvedValue(mockUser);
      
      const result = await userService.create(userData);
      
      expect(User.create).toHaveBeenCalled();
      expect(result).toHaveProperty('id');
    });
    
    it('should throw error for duplicate email', async () => {
      User.create.mockRejectedValue(new Error('Duplicate email'));
      
      await expect(userService.create({ email: 'existing@example.com' }))
        .rejects.toThrow('Duplicate email');
    });
  });
});
```

## 17.2 Integration Testing with Supertest

```javascript
// __tests__/auth.integration.test.js
import request from 'supertest';
import app from '../app';
import { sequelize } from '../database/db';
import { User } from '../models/User';

describe('Auth API', () => {
  // Setup: Connect to test database before all tests
  beforeAll(async () => {
    await sequelize.sync({ force: true });  // Reset database
  });
  
  // Cleanup: Close connection after all tests
  afterAll(async () => {
    await sequelize.close();
  });
  
  // Clear data between tests
  afterEach(async () => {
    await User.destroy({ where: {}, force: true });
  });
  
  describe('POST /auth/register', () => {
    it('should register a new user', async () => {
      const response = await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'SecurePass123!',
          name: 'Test User',
        })
        .expect(201);
      
      expect(response.body).toHaveProperty('user');
      expect(response.body.user.email).toBe('test@example.com');
      expect(response.body).toHaveProperty('accessToken');
      // Password should not be returned
      expect(response.body.user).not.toHaveProperty('password');
    });
    
    it('should return 400 for invalid email', async () => {
      const response = await request(app)
        .post('/auth/register')
        .send({
          email: 'invalid-email',
          password: 'SecurePass123!',
          name: 'Test User',
        })
        .expect(400);
      
      expect(response.body).toHaveProperty('errors');
    });
    
    it('should return 409 for duplicate email', async () => {
      // Create user first
      await User.create({
        email: 'existing@example.com',
        password: 'hashedpassword',
        name: 'Existing User',
      });
      
      const response = await request(app)
        .post('/auth/register')
        .send({
          email: 'existing@example.com',
          password: 'SecurePass123!',
          name: 'New User',
        })
        .expect(409);
      
      expect(response.body.error).toContain('already');
    });
  });
  
  describe('POST /auth/login', () => {
    beforeEach(async () => {
      // Create a test user
      await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'SecurePass123!',
          name: 'Test User',
        });
    });
    
    it('should login with valid credentials', async () => {
      const response = await request(app)
        .post('/auth/login')
        .send({
          email: 'test@example.com',
          password: 'SecurePass123!',
        })
        .expect(200);
      
      expect(response.body).toHaveProperty('accessToken');
    });
    
    it('should return 401 for invalid password', async () => {
      await request(app)
        .post('/auth/login')
        .send({
          email: 'test@example.com',
          password: 'wrongpassword',
        })
        .expect(401);
    });
  });
  
  describe('Protected Routes', () => {
    let authToken;
    
    beforeEach(async () => {
      const registerResponse = await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'SecurePass123!',
          name: 'Test User',
        });
      authToken = registerResponse.body.accessToken;
    });
    
    it('should access protected route with valid token', async () => {
      const response = await request(app)
        .get('/api/me')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);
      
      expect(response.body.email).toBe('test@example.com');
    });
    
    it('should return 401 without token', async () => {
      await request(app)
        .get('/api/me')
        .expect(401);
    });
  });
});
```

---

# 18. File Uploads

## 18.1 Multer File Upload

```javascript
import multer from 'multer';
import path from 'path';
import crypto from 'crypto';
import fs from 'fs';

// Configure storage
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    const uploadDir = 'uploads/';
    // Create directory if it doesn't exist
    if (!fs.existsSync(uploadDir)) {
      fs.mkdirSync(uploadDir, { recursive: true });
    }
    cb(null, uploadDir);
  },
  filename: (req, file, cb) => {
    // Generate unique filename
    const uniqueSuffix = crypto.randomBytes(16).toString('hex');
    const ext = path.extname(file.originalname);
    cb(null, `${Date.now()}-${uniqueSuffix}${ext}`);
  },
});

// File filter
const fileFilter = (req, file, cb) => {
  // Allowed file types
  const allowedMimes = ['image/jpeg', 'image/png', 'image/gif', 'application/pdf'];
  
  if (allowedMimes.includes(file.mimetype)) {
    cb(null, true);
  } else {
    cb(new Error('Invalid file type. Allowed: JPEG, PNG, GIF, PDF'), false);
  }
};

// Configure multer
const upload = multer({
  storage,
  fileFilter,
  limits: {
    fileSize: 5 * 1024 * 1024, // 5MB max
    files: 5, // Max 5 files per request
  },
});

// Single file upload
app.post('/upload/avatar', 
  authenticate,
  upload.single('avatar'),
  async (req, res) => {
    if (!req.file) {
      return res.status(400).json({ error: 'No file uploaded' });
    }
    
    // Update user's avatar
    await User.update(
      { avatar: `/uploads/${req.file.filename}` },
      { where: { id: req.user.id } }
    );
    
    res.json({
      message: 'Avatar uploaded successfully',
      file: {
        filename: req.file.filename,
        size: req.file.size,
        url: `/uploads/${req.file.filename}`,
      },
    });
  }
);

// Multiple file upload
app.post('/upload/gallery',
  authenticate,
  upload.array('images', 10),  // Max 10 images
  async (req, res) => {
    const files = req.files.map(file => ({
      filename: file.filename,
      url: `/uploads/${file.filename}`,
      size: file.size,
    }));
    
    res.json({ files });
  }
);

// Error handling middleware for multer
app.use((error, req, res, next) => {
  if (error instanceof multer.MulterError) {
    if (error.code === 'LIMIT_FILE_SIZE') {
      return res.status(400).json({ error: 'File too large. Max size is 5MB' });
    }
    if (error.code === 'LIMIT_FILE_COUNT') {
      return res.status(400).json({ error: 'Too many files. Max is 10' });
    }
  }
  next(error);
});
```

## 18.2 Cloud Storage (AWS S3)

```javascript
import { S3Client, PutObjectCommand, DeleteObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import multer from 'multer';

// Configure S3 client
const s3Client = new S3Client({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

// Use memory storage instead of disk
const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 10 * 1024 * 1024 }, // 10MB
});

// Upload to S3
app.post('/upload/s3',
  authenticate,
  upload.single('file'),
  async (req, res) => {
    const file = req.file;
    const key = `uploads/${req.user.id}/${Date.now()}-${file.originalname}`;
    
    const command = new PutObjectCommand({
      Bucket: process.env.S3_BUCKET,
      Key: key,
      Body: file.buffer,
      ContentType: file.mimetype,
      ACL: 'private', // Or 'public-read' for public files
    });
    
    await s3Client.send(command);
    
    res.json({
      key,
      url: `https://${process.env.S3_BUCKET}.s3.${process.env.AWS_REGION}.amazonaws.com/${key}`,
    });
  }
);

// Generate signed URL for private files
app.get('/files/:key/signed-url', authenticate, async (req, res) => {
  const command = new GetObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: req.params.key,
  });
  
  // URL expires in 1 hour
  const signedUrl = await getSignedUrl(s3Client, command, { expiresIn: 3600 });
  
  res.json({ url: signedUrl });
});
```

---

# 19. WebSockets & Real-time Communication

## 19.1 Socket.io Server Setup

```javascript
import { Server } from 'socket.io';
import http from 'http';
import jwt from 'jsonwebtoken';

const server = http.createServer(app);
const io = new Server(server, {
  cors: {
    origin: process.env.FRONTEND_URL,
    credentials: true,
  },
  pingTimeout: 60000,
  pingInterval: 25000,
});

// Authentication middleware
io.use(async (socket, next) => {
  try {
    const token = socket.handshake.auth.token || 
                  socket.handshake.headers.authorization?.replace('Bearer ', '');
    
    if (!token) {
      return next(new Error('Authentication required'));
    }
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    const user = await User.findByPk(decoded.userId);
    
    if (!user) {
      return next(new Error('User not found'));
    }
    
    socket.user = user;
    next();
  } catch (error) {
    next(new Error('Invalid token'));
  }
});

// Connection handler
io.on('connection', (socket) => {
  console.log(`User connected: ${socket.user.id}`);
  
  // Join personal room
  socket.join(`user:${socket.user.id}`);
  
  // Join team rooms
  socket.on('join:team', async (teamId) => {
    // Verify user is member of team
    const isMember = await TeamMember.findOne({
      where: { userId: socket.user.id, teamId },
    });
    
    if (isMember) {
      socket.join(`team:${teamId}`);
      socket.emit('joined:team', { teamId });
    }
  });
  
  // Handle chat messages
  socket.on('chat:message', async (data) => {
    const { roomId, content } = data;
    
    // Save message to database
    const message = await Message.create({
      userId: socket.user.id,
      roomId,
      content,
    });
    
    // Broadcast to room
    io.to(`room:${roomId}`).emit('chat:message', {
      id: message.id,
      content: message.content,
      user: {
        id: socket.user.id,
        name: socket.user.name,
      },
      createdAt: message.createdAt,
    });
  });
  
  // Typing indicators
  socket.on('typing:start', (data) => {
    socket.to(`room:${data.roomId}`).emit('typing:start', {
      userId: socket.user.id,
      userName: socket.user.name,
    });
  });
  
  socket.on('typing:stop', (data) => {
    socket.to(`room:${data.roomId}`).emit('typing:stop', {
      userId: socket.user.id,
    });
  });
  
  // Handle disconnection
  socket.on('disconnect', (reason) => {
    console.log(`User disconnected: ${socket.user.id}, reason: ${reason}`);
  });
});

// Emit from anywhere in the app
export function emitToUser(userId, event, data) {
  io.to(`user:${userId}`).emit(event, data);
}

export function emitToTeam(teamId, event, data) {
  io.to(`team:${teamId}`).emit(event, data);
}
```

---

# 20. Performance Optimization

## 20.1 Response Compression

```javascript
import compression from 'compression';

// Enable gzip compression
app.use(compression({
  level: 6,           // Compression level (0-9)
  threshold: 1024,    // Only compress responses > 1KB
  filter: (req, res) => {
    // Don't compress already compressed responses
    if (req.headers['x-no-compression']) {
      return false;
    }
    return compression.filter(req, res);
  },
}));
```

## 20.2 Response Caching

```javascript
import apicache from 'apicache';

const cache = apicache.middleware;

// Cache successful GET requests for 15 minutes
app.get('/api/posts', cache('15 minutes'), async (req, res) => {
  const posts = await Post.findAll();
  res.json(posts);
});

// Custom cache key
app.get('/api/users/:id', cache('1 hour'), async (req, res) => {
  const user = await User.findByPk(req.params.id);
  res.json(user);
});

// Manual cache invalidation
app.post('/api/posts', async (req, res) => {
  const post = await Post.create(req.body);
  apicache.clear('/api/posts');  // Clear cache
  res.status(201).json(post);
});
```

## 20.3 Database Query Optimization

```javascript
// 1. Select only needed fields
const users = await User.findAll({
  attributes: ['id', 'name', 'email'],  // Don't select *
});

// 2. Use eager loading to avoid N+1
const posts = await Post.findAll({
  include: [
    { model: User, as: 'author', attributes: ['id', 'name'] },
    { model: Comment, as: 'comments', limit: 5 },
  ],
});

// 3. Use pagination
const { count, rows } = await User.findAndCountAll({
  limit: 20,
  offset: (page - 1) * 20,
});

// 4. Add database indexes for frequently queried columns
// In migration:
await queryInterface.addIndex('posts', ['user_id']);
await queryInterface.addIndex('posts', ['created_at']);
await queryInterface.addIndex('posts', ['status', 'created_at']);

// 5. Use raw queries for complex operations
const result = await sequelize.query(`
  SELECT u.id, u.name, COUNT(p.id) as post_count
  FROM users u
  LEFT JOIN posts p ON u.id = p.user_id
  WHERE u.is_active = true
  GROUP BY u.id
  HAVING COUNT(p.id) > 5
  ORDER BY post_count DESC
  LIMIT 10
`, { type: sequelize.QueryTypes.SELECT });
```

---

# 21. More Interview Questions

## Q11: Explain the difference between process.nextTick(), setImmediate(), and setTimeout()

```javascript
// process.nextTick() - Executes before I/O events
// setImmediate() - Executes after I/O events
// setTimeout(cb, 0) - Executes in next timer phase

console.log('1. Start');

setTimeout(() => console.log('2. setTimeout'), 0);

setImmediate(() => console.log('3. setImmediate'));

process.nextTick(() => console.log('4. nextTick'));

console.log('5. End');

// Output:
// 1. Start
// 5. End
// 4. nextTick     <- Runs first (before event loop continues)
// 2. setTimeout   <- Timer phase
// 3. setImmediate <- Check phase (may vary with setTimeout)

// Use nextTick for: callbacks that must run immediately
// Use setImmediate for: breaking up CPU-intensive work
// Use setTimeout for: delayed execution
```

## Q12: How does Node.js handle memory management?

```javascript
const MEMORY_MANAGEMENT = {
  v8MemoryLimits: {
    default64Bit: '~1.5GB for old generation',
    increase: 'node --max-old-space-size=4096 app.js',
  },
  
  memoryLeakCauses: [
    'Global variables',
    'Event listeners not removed',
    'Closures holding references',
    'Circular references',
    'Unclosed database connections',
  ],
  
  preventionTips: [
    'Use const/let instead of var',
    'Remove event listeners when done',
    'Close database connections',
    'Use WeakMap/WeakSet for caches',
    'Monitor memory usage',
  ],
};

// Monitor memory usage
const used = process.memoryUsage();
console.log({
  heapTotal: `${Math.round(used.heapTotal / 1024 / 1024)} MB`,
  heapUsed: `${Math.round(used.heapUsed / 1024 / 1024)} MB`,
  external: `${Math.round(used.external / 1024 / 1024)} MB`,
  rss: `${Math.round(used.rss / 1024 / 1024)} MB`,
});
```

## Q13: What is the difference between authentication and authorization?

```javascript
const AUTH_COMPARISON = {
  authentication: {
    question: 'WHO are you?',
    purpose: 'Verify identity',
    examples: ['Login with password', 'OAuth', 'JWT verification'],
    httpStatus: 401,  // Unauthorized
  },
  
  authorization: {
    question: 'WHAT can you do?',
    purpose: 'Check permissions',
    examples: ['Role-based access', 'Resource ownership', 'Scopes'],
    httpStatus: 403,  // Forbidden
  },
};

// Authentication middleware
const authenticate = async (req, res, next) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) {
    return res.status(401).json({ error: 'Authentication required' });
  }
  
  try {
    const decoded = jwt.verify(token, JWT_SECRET);
    req.user = await User.findByPk(decoded.userId);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
};

// Authorization middleware
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    next();
  };
};

// Usage
app.get('/admin/users', authenticate, authorize('admin'), getUsers);
```

## Q14: Explain how to handle file uploads securely

```javascript
const FILE_UPLOAD_SECURITY = {
  risks: [
    'Malicious file execution',
    'Path traversal attacks',
    'Denial of service (large files)',
    'File type spoofing',
  ],
  
  bestPractices: [
    // 1. Validate file type by magic bytes, not just extension
    'Check file magic bytes/signature',
    
    // 2. Generate random filenames
    'Never use original filename directly',
    
    // 3. Store outside web root
    'Store files outside public directory',
    
    // 4. Limit file size
    'Set maximum file size limits',
    
    // 5. Scan for malware
    'Use antivirus scanning for sensitive apps',
    
    // 6. Use signed URLs for access
    'Generate signed URLs for private files',
  ],
};
```

---

# 22. More Coding Challenges

## Challenge 6: Implement a simple message queue

```javascript
class SimpleQueue {
  constructor() {
    this.queue = [];
    this.processing = false;
    this.handlers = new Map();
  }
  
  // Add a job to the queue
  add(jobType, data) {
    const job = {
      id: crypto.randomUUID(),
      type: jobType,
      data,
      createdAt: new Date(),
      attempts: 0,
    };
    
    this.queue.push(job);
    this.process();
    
    return job.id;
  }
  
  // Register a handler for a job type
  register(jobType, handler) {
    this.handlers.set(jobType, handler);
  }
  
  // Process jobs
  async process() {
    if (this.processing || this.queue.length === 0) return;
    
    this.processing = true;
    const job = this.queue.shift();
    
    try {
      const handler = this.handlers.get(job.type);
      if (handler) {
        await handler(job.data);
        console.log(`Job ${job.id} completed`);
      }
    } catch (error) {
      job.attempts++;
      if (job.attempts < 3) {
        // Retry with exponential backoff
        setTimeout(() => {
          this.queue.push(job);
          this.processing = false;
          this.process();
        }, 1000 * Math.pow(2, job.attempts));
        return;
      }
      console.error(`Job ${job.id} failed after 3 attempts`);
    }
    
    this.processing = false;
    this.process(); // Process next job
  }
}

// Usage
const queue = new SimpleQueue();

queue.register('send-email', async (data) => {
  await sendEmail(data.to, data.subject, data.body);
});

queue.add('send-email', {
  to: 'user@example.com',
  subject: 'Welcome!',
  body: 'Thanks for signing up',
});
```

## Challenge 7: Implement request retry with exponential backoff

```javascript
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  const { retryOn = [500, 502, 503, 504], ...fetchOptions } = options;
  
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const response = await fetch(url, fetchOptions);
      
      if (retryOn.includes(response.status)) {
        throw new Error(`Server error: ${response.status}`);
      }
      
      return response;
    } catch (error) {
      const isLastAttempt = attempt === maxRetries - 1;
      
      if (isLastAttempt) {
        throw error;
      }
      
      // Exponential backoff with jitter
      const delay = Math.min(
        1000 * Math.pow(2, attempt) + Math.random() * 1000,
        10000  // Max 10 seconds
      );
      
      console.log(`Attempt ${attempt + 1} failed, retrying in ${delay}ms...`);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}

// Usage
const response = await fetchWithRetry('https://api.example.com/data', {
  method: 'GET',
  headers: { 'Authorization': 'Bearer token' },
  retryOn: [500, 502, 503, 504, 429], // Also retry on rate limit
});
```

---

**🎉 Part 1 Complete: Node.js & Express.js (Extended)**

**Topics Covered:**
- Node.js Fundamentals & Event Loop
- V8 Engine & Performance
- Streams & Buffers
- Module Systems (CJS/ESM)
- Express.js Architecture
- Middleware Patterns
- Routing & Controllers
- JWT & OAuth Authentication
- Error Handling Patterns
- API Design Best Practices
- Security Deep Dive (OWASP, XSS, SQL Injection, CSRF)
- Input Validation & Sanitization
- Rate Limiting & CORS
- Testing with Jest & Supertest
- File Uploads (Local & S3)
- WebSockets & Socket.io
- Performance Optimization
- 15+ Interview Questions
- 7+ Coding Challenges

---

# 23. GraphQL with Apollo Server

## 23.1 GraphQL Setup

```javascript
import { ApolloServer } from '@apollo/server';
import { expressMiddleware } from '@apollo/server/express4';
import { makeExecutableSchema } from '@graphql-tools/schema';

// Type definitions (schema)
const typeDefs = `
  type User {
    id: ID!
    email: String!
    name: String!
    posts: [Post!]!
    createdAt: String!
  }

  type Post {
    id: ID!
    title: String!
    content: String!
    author: User!
    comments: [Comment!]!
    createdAt: String!
  }

  type Comment {
    id: ID!
    content: String!
    author: User!
    post: Post!
  }

  type Query {
    user(id: ID!): User
    users(limit: Int, offset: Int): [User!]!
    post(id: ID!): Post
    posts(limit: Int, offset: Int): [Post!]!
  }

  type Mutation {
    createUser(input: CreateUserInput!): User!
    updateUser(id: ID!, input: UpdateUserInput!): User!
    deleteUser(id: ID!): Boolean!
    
    createPost(input: CreatePostInput!): Post!
    updatePost(id: ID!, input: UpdatePostInput!): Post!
    deletePost(id: ID!): Boolean!
  }

  input CreateUserInput {
    email: String!
    name: String!
    password: String!
  }

  input UpdateUserInput {
    email: String
    name: String
  }

  input CreatePostInput {
    title: String!
    content: String!
  }

  input UpdatePostInput {
    title: String
    content: String
  }

  type Subscription {
    postCreated: Post!
    commentAdded(postId: ID!): Comment!
  }
`;

// Resolvers
const resolvers = {
  Query: {
    user: async (_, { id }, { dataSources }) => {
      return dataSources.userAPI.getUser(id);
    },
    users: async (_, { limit = 10, offset = 0 }, { dataSources }) => {
      return dataSources.userAPI.getUsers({ limit, offset });
    },
    post: async (_, { id }, { dataSources }) => {
      return dataSources.postAPI.getPost(id);
    },
    posts: async (_, { limit = 10, offset = 0 }, { dataSources }) => {
      return dataSources.postAPI.getPosts({ limit, offset });
    },
  },
  
  Mutation: {
    createUser: async (_, { input }, { dataSources }) => {
      return dataSources.userAPI.createUser(input);
    },
    createPost: async (_, { input }, { dataSources, user }) => {
      if (!user) throw new Error('Authentication required');
      return dataSources.postAPI.createPost({ ...input, authorId: user.id });
    },
  },
  
  // Field resolvers for relationships
  User: {
    posts: async (parent, _, { dataSources }) => {
      return dataSources.postAPI.getPostsByAuthor(parent.id);
    },
  },
  
  Post: {
    author: async (parent, _, { dataSources }) => {
      return dataSources.userAPI.getUser(parent.authorId);
    },
    comments: async (parent, _, { dataSources }) => {
      return dataSources.commentAPI.getCommentsByPost(parent.id);
    },
  },
};

// Create Apollo Server
const server = new ApolloServer({
  typeDefs,
  resolvers,
  formatError: (error) => {
    console.error(error);
    return {
      message: error.message,
      code: error.extensions?.code || 'INTERNAL_ERROR',
    };
  },
});

await server.start();

// Apply middleware
app.use('/graphql', expressMiddleware(server, {
  context: async ({ req }) => {
    const token = req.headers.authorization?.replace('Bearer ', '');
    const user = token ? await getUserFromToken(token) : null;
    
    return {
      user,
      dataSources: {
        userAPI: new UserDataSource(),
        postAPI: new PostDataSource(),
        commentAPI: new CommentDataSource(),
      },
    };
  },
}));
```

## 23.2 DataLoader for N+1 Prevention

```javascript
import DataLoader from 'dataloader';

// DataLoader batches multiple requests into one
class UserDataSource {
  constructor() {
    // Create loader that batches user fetches
    this.loader = new DataLoader(async (ids) => {
      // Fetch all users in one query
      const users = await User.findAll({
        where: { id: ids },
      });
      
      // Return in same order as ids
      const userMap = new Map(users.map(u => [u.id.toString(), u]));
      return ids.map(id => userMap.get(id.toString()));
    });
  }
  
  async getUser(id) {
    return this.loader.load(id);
  }
  
  async getUsers({ limit, offset }) {
    return User.findAll({ limit, offset });
  }
}

// Without DataLoader:
// N posts × 1 author query each = N+1 queries

// With DataLoader:
// 1 query for all posts + 1 batched query for all authors = 2 queries
```

## 23.3 GraphQL Subscriptions

```javascript
import { createServer } from 'http';
import { WebSocketServer } from 'ws';
import { useServer } from 'graphql-ws/lib/use/ws';
import { PubSub } from 'graphql-subscriptions';

const pubsub = new PubSub();

const resolvers = {
  Subscription: {
    postCreated: {
      subscribe: () => pubsub.asyncIterator(['POST_CREATED']),
    },
    commentAdded: {
      subscribe: (_, { postId }) => {
        return pubsub.asyncIterator([`COMMENT_ADDED_${postId}`]);
      },
    },
  },
  
  Mutation: {
    createPost: async (_, { input }, { dataSources, user }) => {
      const post = await dataSources.postAPI.createPost(input);
      
      // Publish event
      pubsub.publish('POST_CREATED', { postCreated: post });
      
      return post;
    },
  },
};

// Setup WebSocket server for subscriptions
const httpServer = createServer(app);
const wsServer = new WebSocketServer({
  server: httpServer,
  path: '/graphql',
});

useServer({ schema }, wsServer);
```

---

# 24. Advanced Authentication Patterns

## 24.1 Multi-Factor Authentication (MFA)

```javascript
import speakeasy from 'speakeasy';
import QRCode from 'qrcode';

class MFAService {
  // Generate MFA secret for user
  static generateSecret(userEmail) {
    const secret = speakeasy.generateSecret({
      name: `MyApp (${userEmail})`,
      length: 20,
    });
    
    return {
      base32: secret.base32,
      otpAuthUrl: secret.otpauth_url,
    };
  }
  
  // Generate QR code for authenticator apps
  static async generateQRCode(otpAuthUrl) {
    return QRCode.toDataURL(otpAuthUrl);
  }
  
  // Verify TOTP code
  static verifyToken(secret, token) {
    return speakeasy.totp.verify({
      secret: secret,
      encoding: 'base32',
      token: token,
      window: 1, // Allow 1 step tolerance
    });
  }
}

// Setup MFA for user
app.post('/auth/mfa/setup', authenticate, async (req, res) => {
  const { base32, otpAuthUrl } = MFAService.generateSecret(req.user.email);
  const qrCode = await MFAService.generateQRCode(otpAuthUrl);
  
  // Store secret (encrypted) temporarily until verified
  await redis.setex(`mfa:setup:${req.user.id}`, 600, base32);
  
  res.json({ qrCode, secret: base32 });
});

// Verify and enable MFA
app.post('/auth/mfa/verify', authenticate, async (req, res) => {
  const { token } = req.body;
  const secret = await redis.get(`mfa:setup:${req.user.id}`);
  
  if (!secret) {
    return res.status(400).json({ error: 'MFA setup expired' });
  }
  
  if (!MFAService.verifyToken(secret, token)) {
    return res.status(400).json({ error: 'Invalid code' });
  }
  
  // Enable MFA for user
  await User.update(
    { mfaSecret: encrypt(secret), mfaEnabled: true },
    { where: { id: req.user.id } }
  );
  
  // Generate backup codes
  const backupCodes = generateBackupCodes(10);
  await saveBackupCodes(req.user.id, backupCodes);
  
  res.json({ enabled: true, backupCodes });
});

// Login with MFA
app.post('/auth/login', async (req, res) => {
  const { email, password, mfaToken } = req.body;
  
  const user = await User.findOne({ where: { email } });
  if (!user || !await bcrypt.compare(password, user.password)) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Check if MFA is required
  if (user.mfaEnabled) {
    if (!mfaToken) {
      return res.status(200).json({ mfaRequired: true });
    }
    
    const secret = decrypt(user.mfaSecret);
    if (!MFAService.verifyToken(secret, mfaToken)) {
      return res.status(401).json({ error: 'Invalid MFA code' });
    }
  }
  
  const token = generateJWT(user);
  res.json({ token, user: sanitizeUser(user) });
});
```

## 24.2 OAuth 2.0 Provider Integration

```javascript
import passport from 'passport';
import { Strategy as GoogleStrategy } from 'passport-google-oauth20';
import { Strategy as GitHubStrategy } from 'passport-github2';

// Google OAuth
passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: '/auth/google/callback',
}, async (accessToken, refreshToken, profile, done) => {
  try {
    // Find or create user
    let user = await User.findOne({
      where: { providerId: profile.id, provider: 'google' },
    });
    
    if (!user) {
      user = await User.create({
        email: profile.emails[0].value,
        name: profile.displayName,
        avatar: profile.photos[0]?.value,
        provider: 'google',
        providerId: profile.id,
      });
    }
    
    done(null, user);
  } catch (error) {
    done(error);
  }
}));

// GitHub OAuth
passport.use(new GitHubStrategy({
  clientID: process.env.GITHUB_CLIENT_ID,
  clientSecret: process.env.GITHUB_CLIENT_SECRET,
  callbackURL: '/auth/github/callback',
  scope: ['user:email'],
}, async (accessToken, refreshToken, profile, done) => {
  try {
    let user = await User.findOne({
      where: { providerId: profile.id, provider: 'github' },
    });
    
    if (!user) {
      const email = profile.emails[0]?.value || `${profile.username}@github.local`;
      user = await User.create({
        email,
        name: profile.displayName || profile.username,
        avatar: profile.photos[0]?.value,
        provider: 'github',
        providerId: profile.id,
        githubAccessToken: accessToken, // For API access
      });
    }
    
    done(null, user);
  } catch (error) {
    done(error);
  }
}));

// Routes
app.get('/auth/google', passport.authenticate('google', {
  scope: ['profile', 'email'],
}));

app.get('/auth/google/callback',
  passport.authenticate('google', { session: false }),
  (req, res) => {
    const token = generateJWT(req.user);
    res.redirect(`${process.env.FRONTEND_URL}/auth/callback?token=${token}`);
  }
);

app.get('/auth/github', passport.authenticate('github'));

app.get('/auth/github/callback',
  passport.authenticate('github', { session: false }),
  (req, res) => {
    const token = generateJWT(req.user);
    res.redirect(`${process.env.FRONTEND_URL}/auth/callback?token=${token}`);
  }
);
```

## 24.3 Secure Session Management

```javascript
import session from 'express-session';
import RedisStore from 'connect-redis';
import crypto from 'crypto';

// Generate secure session ID
const generateSessionId = () => {
  return crypto.randomBytes(32).toString('hex');
};

// Session configuration
app.use(session({
  store: new RedisStore({ client: redis }),
  secret: process.env.SESSION_SECRET,
  name: 'sessionId', // Don't use default 'connect.sid'
  resave: false,
  saveUninitialized: false,
  genid: generateSessionId,
  cookie: {
    secure: process.env.NODE_ENV === 'production', // HTTPS only in prod
    httpOnly: true,  // Prevent XSS access
    sameSite: 'strict', // CSRF protection
    maxAge: 24 * 60 * 60 * 1000, // 24 hours
    domain: process.env.COOKIE_DOMAIN, // Limit to your domain
    path: '/',
  },
  rolling: true, // Reset expiry on activity
}));

// Session security middleware
const sessionSecurityMiddleware = (req, res, next) => {
  if (req.session && req.session.userId) {
    // Check IP hasn't changed (optional, may break for mobile)
    if (req.session.ip && req.session.ip !== req.ip) {
      req.session.destroy();
      return res.status(401).json({ error: 'Session invalidated' });
    }
    
    // Check user agent hasn't changed
    if (req.session.userAgent && req.session.userAgent !== req.get('user-agent')) {
      req.session.destroy();
      return res.status(401).json({ error: 'Session invalidated' });
    }
  }
  next();
};

// Bind session to user on login
app.post('/auth/login', async (req, res) => {
  const user = await authenticateUser(req.body);
  
  req.session.userId = user.id;
  req.session.ip = req.ip;
  req.session.userAgent = req.get('user-agent');
  req.session.loginTime = Date.now();
  
  res.json({ user: sanitizeUser(user) });
});

// Logout
app.post('/auth/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) {
      return res.status(500).json({ error: 'Logout failed' });
    }
    res.clearCookie('sessionId');
    res.json({ success: true });
  });
});

// Logout from all devices
app.post('/auth/logout-all', authenticate, async (req, res) => {
  const pattern = `sess:*`;
  const keys = [];
  
  // Find all sessions for this user
  for await (const key of redis.scanIterator({ MATCH: pattern })) {
    const session = await redis.get(key);
    if (session && JSON.parse(session).userId === req.user.id) {
      keys.push(key);
    }
  }
  
  if (keys.length > 0) {
    await redis.del(keys);
  }
  
  res.json({ sessionsDestroyed: keys.length });
});
```

---

# 25. Logging & Monitoring

## 25.1 Structured Logging with Winston

```javascript
import winston from 'winston';
import DailyRotateFile from 'winston-daily-rotate-file';

// Custom log format
const logFormat = winston.format.combine(
  winston.format.timestamp({ format: 'YYYY-MM-DD HH:mm:ss' }),
  winston.format.errors({ stack: true }),
  winston.format.printf(({ timestamp, level, message, ...meta }) => {
    const metaString = Object.keys(meta).length ? JSON.stringify(meta) : '';
    return `${timestamp} [${level.toUpperCase()}]: ${message} ${metaString}`;
  })
);

// JSON format for production
const jsonFormat = winston.format.combine(
  winston.format.timestamp(),
  winston.format.errors({ stack: true }),
  winston.format.json()
);

// Create logger
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: process.env.NODE_ENV === 'production' ? jsonFormat : logFormat,
  defaultMeta: { service: 'api-server' },
  transports: [
    // Console output
    new winston.transports.Console({
      format: winston.format.combine(
        winston.format.colorize(),
        logFormat
      ),
    }),
    
    // Rotating file for all logs
    new DailyRotateFile({
      filename: 'logs/app-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '14d',
      level: 'info',
    }),
    
    // Separate file for errors
    new DailyRotateFile({
      filename: 'logs/error-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '30d',
      level: 'error',
    }),
  ],
});

// Request logging middleware
const requestLogger = (req, res, next) => {
  const start = Date.now();
  const requestId = req.headers['x-request-id'] || crypto.randomUUID();
  
  // Add request ID to all logs in this request
  req.logger = logger.child({ requestId });
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    
    req.logger.info('HTTP Request', {
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration: `${duration}ms`,
      userId: req.user?.id,
      ip: req.ip,
      userAgent: req.get('user-agent'),
    });
  });
  
  next();
};

// Usage
logger.info('Server started', { port: 3000 });
logger.error('Database connection failed', { error: err.message, stack: err.stack });
logger.warn('Rate limit approaching', { userId: 123, current: 95, limit: 100 });
```

## 25.2 Application Metrics

```javascript
import client from 'prom-client';

// Create Registry
const register = new client.Registry();

// Add default metrics (CPU, memory, etc.)
client.collectDefaultMetrics({ register });

// Custom metrics
const httpRequestDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [0.1, 0.3, 0.5, 0.7, 1, 3, 5, 10],
});
register.registerMetric(httpRequestDuration);

const httpRequestTotal = new client.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status_code'],
});
register.registerMetric(httpRequestTotal);

const activeConnections = new client.Gauge({
  name: 'active_connections',
  help: 'Number of active connections',
});
register.registerMetric(activeConnections);

// Middleware to collect metrics
const metricsMiddleware = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    const route = req.route?.path || req.path;
    
    httpRequestDuration.observe(
      { method: req.method, route, status_code: res.statusCode },
      duration
    );
    
    httpRequestTotal.inc({
      method: req.method,
      route,
      status_code: res.statusCode,
    });
  });
  
  next();
};

// Metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

---

# 26. API Versioning Strategies

## 26.1 URL Path Versioning

```javascript
import express from 'express';

const app = express();

// Version 1 router
const v1Router = express.Router();

v1Router.get('/users', async (req, res) => {
  const users = await User.findAll();
  res.json({ data: users });
});

v1Router.get('/users/:id', async (req, res) => {
  const user = await User.findByPk(req.params.id);
  res.json({ data: user });
});

// Version 2 router (breaking changes)
const v2Router = express.Router();

v2Router.get('/users', async (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const users = await User.findAndCountAll({
    limit,
    offset: (page - 1) * limit,
  });
  
  // New response format
  res.json({
    data: users.rows,
    pagination: {
      total: users.count,
      page: parseInt(page),
      limit: parseInt(limit),
      totalPages: Math.ceil(users.count / limit),
    },
  });
});

// Mount versioned routers
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);

// Default version (latest)
app.use('/api', v2Router);
```

## 26.2 Header-Based Versioning

```javascript
// Version middleware
const versionMiddleware = (req, res, next) => {
  const version = req.headers['api-version'] || 
                  req.headers['accept-version'] ||
                  '2'; // Default to latest
  
  req.apiVersion = parseInt(version);
  next();
};

app.use(versionMiddleware);

// Route with version handling
app.get('/api/users', async (req, res) => {
  const users = await User.findAll();
  
  if (req.apiVersion === 1) {
    // V1 response format
    return res.json({ data: users });
  }
  
  // V2 response format
  res.json({
    users: users.map(u => ({
      id: u.id,
      email: u.email,
      displayName: u.name, // Renamed field
      createdAt: u.createdAt.toISOString(),
    })),
    meta: { version: 2 },
  });
});
```

---

# 27. More Interview Questions

## Q15: What is the difference between REST and GraphQL?

```javascript
const REST_VS_GRAPHQL = {
  rest: {
    structure: 'Multiple endpoints (/users, /posts)',
    dataFetching: 'Server decides what data to return',
    overFetching: 'Often returns more data than needed',
    underFetching: 'May need multiple requests for related data',
    caching: 'HTTP caching works well',
    versioning: 'Usually URL-based (/v1, /v2)',
  },
  
  graphQL: {
    structure: 'Single endpoint (/graphql)',
    dataFetching: 'Client specifies exactly what it needs',
    overFetching: 'Only requested fields returned',
    underFetching: 'Get related data in one request',
    caching: 'More complex (need client-side cache)',
    versioning: 'Schema evolution (deprecate fields)',
  },
  
  useREST: [
    'Simple CRUD operations',
    'Caching is critical',
    'Team not familiar with GraphQL',
    'File uploads (simpler in REST)',
  ],
  
  useGraphQL: [
    'Complex data relationships',
    'Mobile apps (minimize data transfer)',
    'Rapidly evolving frontend',
    'Aggregating multiple services',
  ],
};
```

## Q16: How do you handle API pagination?

```javascript
const PAGINATION_STRATEGIES = {
  offset: {
    request: 'GET /posts?page=2&limit=20',
    pros: 'Simple, random access',
    cons: 'Slow for large offsets, inconsistent with changes',
    implementation: `
      const skip = (page - 1) * limit;
      await Post.findAll({ offset: skip, limit });
    `,
  },
  
  cursor: {
    request: 'GET /posts?cursor=abc123&limit=20',
    pros: 'Consistent, performant on large datasets',
    cons: 'No random access, more complex',
    implementation: `
      await Post.findAll({
        where: { id: { [Op.gt]: decodeCursor(cursor) } },
        limit,
        order: [['id', 'ASC']],
      });
    `,
  },
  
  keyset: {
    request: 'GET /posts?after_id=123&limit=20',
    pros: 'Simple cursor, very fast',
    cons: 'Need indexed column',
    implementation: `
      await Post.findAll({
        where: { id: { [Op.gt]: after_id } },
        limit,
      });
    `,
  },
  
  recommendation: 'Use cursor/keyset for infinite scroll, offset for admin dashboards',
};
```

## Q17: How do you handle rate limiting in distributed systems?

```javascript
const DISTRIBUTED_RATE_LIMITING = {
  challenge: 'Multiple servers need to share rate limit state',
  
  solutions: {
    redis: {
      how: 'Use Redis as central rate limit store',
      pros: 'Fast, atomic operations',
      implementation: 'INCR + EXPIRE or sorted sets',
    },
    
    distributed_counter: {
      how: 'Each server tracks locally, syncs periodically',
      pros: 'Less network overhead',
      cons: 'Less accurate',
    },
    
    token_bucket_redis: {
      how: 'Implement token bucket with Redis Lua script',
      pros: 'Allows bursts, atomic',
    },
  },
  
  example: `
    // Redis sliding window
    const key = \`ratelimit:\${userId}:\${windowStart}\`;
    const count = await redis.incr(key);
    await redis.expire(key, windowSeconds);
    
    if (count > limit) {
      throw new TooManyRequestsError();
    }
  `,
};
```

## Q18: What is the N+1 query problem and how do you solve it?

```javascript
const N_PLUS_1_PROBLEM = {
  what: 'Fetching N related items causes N additional queries',
  
  example: `
    // BAD: N+1 queries
    const posts = await Post.findAll(); // 1 query
    for (const post of posts) {
      post.author = await User.findByPk(post.authorId); // N queries!
    }
  `,
  
  solutions: {
    eagerLoading: `
      // GOOD: 1-2 queries (JOIN or IN)
      const posts = await Post.findAll({
        include: [{ model: User, as: 'author' }],
      });
    `,
    
    dataLoader: `
      // GOOD: Batches into single query
      const loader = new DataLoader(async (ids) => {
        const users = await User.findAll({ where: { id: ids } });
        return ids.map(id => users.find(u => u.id === id));
      });
      
      post.author = await loader.load(post.authorId);
    `,
    
    preloading: `
      // Fetch all related data upfront
      const authorIds = posts.map(p => p.authorId);
      const authors = await User.findAll({ where: { id: authorIds } });
      const authorMap = new Map(authors.map(a => [a.id, a]));
      
      posts.forEach(p => p.author = authorMap.get(p.authorId));
    `,
  },
};
```

---

# 28. More Coding Challenges

## Challenge 8: Implement a circuit breaker

```javascript
class CircuitBreaker {
  constructor(options = {}) {
    this.failureThreshold = options.failureThreshold || 5;
    this.resetTimeout = options.resetTimeout || 30000;
    this.monitorInterval = options.monitorInterval || 10000;
    
    this.state = 'CLOSED';
    this.failureCount = 0;
    this.lastFailureTime = null;
    this.successCount = 0;
  }
  
  async execute(fn) {
    if (this.state === 'OPEN') {
      // Check if we should try again
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  onSuccess() {
    if (this.state === 'HALF_OPEN') {
      this.state = 'CLOSED';
      this.failureCount = 0;
    }
    this.successCount++;
  }
  
  onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.failureThreshold) {
      this.state = 'OPEN';
      console.log('Circuit breaker opened!');
    }
  }
  
  getState() {
    return {
      state: this.state,
      failureCount: this.failureCount,
      successCount: this.successCount,
    };
  }
}

// Usage
const dbCircuitBreaker = new CircuitBreaker({
  failureThreshold: 5,
  resetTimeout: 30000,
});

async function queryDatabase(query) {
  return dbCircuitBreaker.execute(async () => {
    return db.query(query);
  });
}
```

## Challenge 9: Implement an LRU Cache

```javascript
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = new Map();
  }
  
  get(key) {
    if (!this.cache.has(key)) {
      return undefined;
    }
    
    // Move to end (most recently used)
    const value = this.cache.get(key);
    this.cache.delete(key);
    this.cache.set(key, value);
    
    return value;
  }
  
  set(key, value) {
    if (this.cache.has(key)) {
      // Update existing - move to end
      this.cache.delete(key);
    } else if (this.cache.size >= this.capacity) {
      // Remove least recently used (first item)
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    
    this.cache.set(key, value);
  }
  
  delete(key) {
    return this.cache.delete(key);
  }
  
  clear() {
    this.cache.clear();
  }
  
  size() {
    return this.cache.size;
  }
}

// Usage
const cache = new LRUCache(3);
cache.set('a', 1);
cache.set('b', 2);
cache.set('c', 3);
cache.get('a'); // Returns 1, moves 'a' to end
cache.set('d', 4); // Evicts 'b' (least recently used)
```

## Challenge 10: Implement a job scheduler with priorities

```javascript
class PriorityQueue {
  constructor() {
    this.items = [];
  }
  
  enqueue(item, priority) {
    const queueItem = { item, priority };
    let added = false;
    
    for (let i = 0; i < this.items.length; i++) {
      if (priority < this.items[i].priority) {
        this.items.splice(i, 0, queueItem);
        added = true;
        break;
      }
    }
    
    if (!added) {
      this.items.push(queueItem);
    }
  }
  
  dequeue() {
    if (this.isEmpty()) return null;
    return this.items.shift().item;
  }
  
  isEmpty() {
    return this.items.length === 0;
  }
  
  size() {
    return this.items.length;
  }
}

class JobScheduler {
  constructor() {
    this.queue = new PriorityQueue();
    this.running = false;
    this.concurrency = 3;
    this.activeJobs = 0;
  }
  
  addJob(job, priority = 5) {
    this.queue.enqueue(job, priority);
    this.processQueue();
  }
  
  async processQueue() {
    while (!this.queue.isEmpty() && this.activeJobs < this.concurrency) {
      const job = this.queue.dequeue();
      this.activeJobs++;
      
      try {
        await job.execute();
        console.log(`Job ${job.id} completed`);
      } catch (error) {
        console.error(`Job ${job.id} failed:`, error);
      } finally {
        this.activeJobs--;
        this.processQueue();
      }
    }
  }
}

// Usage
const scheduler = new JobScheduler();

scheduler.addJob({ id: 1, execute: async () => { /* work */ } }, 3); // High priority
scheduler.addJob({ id: 2, execute: async () => { /* work */ } }, 5); // Normal
scheduler.addJob({ id: 3, execute: async () => { /* work */ } }, 1); // Highest
```

---

**🎉 Part 1 Complete: Node.js & Express.js (Extended)**

**Topics Covered:**
- Node.js Fundamentals & Event Loop
- V8 Engine & Performance
- Streams & Buffers
- Module Systems (CJS/ESM)
- Express.js Architecture
- Middleware Patterns
- Routing & Controllers
- JWT & OAuth Authentication
- Error Handling Patterns
- API Design Best Practices
- Security Deep Dive (OWASP, XSS, SQL Injection, CSRF)
- Input Validation & Sanitization
- Rate Limiting & CORS
- Testing with Jest & Supertest
- File Uploads (Local & S3)
- WebSockets & Socket.io
- Performance Optimization
- GraphQL with Apollo Server
- DataLoader for N+1 Prevention
- GraphQL Subscriptions
- Multi-Factor Authentication (MFA)
- OAuth 2.0 Providers (Google, GitHub)
- Secure Session Management
- Structured Logging with Winston
- Application Metrics (Prometheus)
- API Versioning Strategies
- 18+ Interview Questions
- 10+ Coding Challenges

---

# 20. Process Management & Clustering

## 20.1 Single Thread Limitation

```javascript
// Node.js is single-threaded, but we can use multiple processes!

// Check how many CPU cores are available
import os from 'os';
console.log('CPUs:', os.cpus().length);

// By default, Node.js only uses ONE core
// A server with 8 cores is wasting 7 cores!
```

## 20.2 Cluster Module (Built-in)

```javascript
import cluster from 'cluster';
import os from 'os';
import express from 'express';

const numCPUs = os.cpus().length;

if (cluster.isPrimary) {
  console.log(`Primary ${process.pid} is running`);
  
  // Fork workers for each CPU
  for (let i = 0; i < numCPUs; i++) {
    const worker = cluster.fork();
    
    // Listen for messages from workers
    worker.on('message', (msg) => {
      console.log(`Message from worker ${worker.process.pid}:`, msg);
    });
  }
  
  // Handle worker crashes - restart them!
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died (${signal || code})`);
    console.log('Starting a new worker...');
    cluster.fork();
  });
  
  // Graceful shutdown
  process.on('SIGTERM', () => {
    console.log('Shutting down cluster...');
    for (const id in cluster.workers) {
      cluster.workers[id].send('shutdown');
      cluster.workers[id].disconnect();
    }
  });
  
} else {
  // Workers share the TCP connection
  const app = express();
  
  app.get('/', (req, res) => {
    res.json({ 
      message: 'Hello!',
      pid: process.pid 
    });
  });
  
  // CPU-intensive endpoint example
  app.get('/heavy', (req, res) => {
    // This would block one worker but others continue serving
    let sum = 0;
    for (let i = 0; i < 1e8; i++) sum += i;
    res.json({ sum, pid: process.pid });
  });
  
  const server = app.listen(3000, () => {
    console.log(`Worker ${process.pid} listening on port 3000`);
  });
  
  // Handle shutdown message from primary
  process.on('message', (msg) => {
    if (msg === 'shutdown') {
      console.log(`Worker ${process.pid} shutting down...`);
      server.close(() => process.exit(0));
    }
  });
}
```

## 20.3 PM2 Process Manager (Production)

```javascript
// ecosystem.config.js - PM2 configuration

module.exports = {
  apps: [{
    name: 'api-server',
    script: './src/server.js',
    instances: 'max',  // Use all CPUs
    exec_mode: 'cluster',
    
    // Environment variables
    env: {
      NODE_ENV: 'development',
      PORT: 3000,
    },
    env_production: {
      NODE_ENV: 'production',
      PORT: 3000,
    },
    
    // Restart settings
    max_memory_restart: '1G',
    restart_delay: 1000,
    max_restarts: 10,
    
    // Logging
    log_file: './logs/combined.log',
    error_file: './logs/error.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss',
    
    // Graceful shutdown
    kill_timeout: 5000,
    listen_timeout: 10000,
    
    // Health monitoring
    exp_backoff_restart_delay: 100,
    
    // Watch for file changes (dev only)
    watch: false,
    ignore_watch: ['node_modules', 'logs'],
  }],
  
  // Deployment configuration
  deploy: {
    production: {
      user: 'deploy',
      host: 'server.example.com',
      ref: 'origin/main',
      repo: 'git@github.com:user/repo.git',
      path: '/var/www/api',
      'post-deploy': 'npm install && pm2 reload ecosystem.config.js',
    },
  },
};
```

```bash
# PM2 Commands
pm2 start ecosystem.config.js --env production  # Start with production env
pm2 reload all                                   # Zero-downtime reload
pm2 logs                                         # View all logs
pm2 monit                                        # Real-time monitoring
pm2 status                                       # Check all processes
pm2 stop all                                     # Stop all processes
pm2 delete all                                   # Remove all processes
```

---

# 21. Graceful Shutdown

## 21.1 Why It Matters

```javascript
// WITHOUT graceful shutdown:
// 1. User makes a request
// 2. Server starts processing
// 3. Deploy happens / Server restarts
// 4. User gets connection reset error! 😤

// WITH graceful shutdown:
// 1. User makes a request
// 2. Server starts processing
// 3. Deploy signal received
// 4. Server stops accepting NEW requests
// 5. Server waits for current requests to finish
// 6. User gets their response ✓
// 7. Server shuts down cleanly
```

## 21.2 Implementation

```javascript
import express from 'express';
import { Server } from 'http';

const app = express();
let isShuttingDown = false;

// Middleware to reject new requests during shutdown
app.use((req, res, next) => {
  if (isShuttingDown) {
    res.set('Connection', 'close');
    return res.status(503).json({
      error: 'Server is shutting down',
      retryAfter: 30,
    });
  }
  next();
});

// Your routes
app.get('/', (req, res) => {
  // Simulate long request
  setTimeout(() => {
    res.json({ message: 'Hello!' });
  }, 2000);
});

const server: Server = app.listen(3000, () => {
  console.log('Server started on port 3000');
});

// Track active connections
const connections = new Set<any>();
server.on('connection', (conn) => {
  connections.add(conn);
  conn.on('close', () => connections.delete(conn));
});

// Graceful shutdown function
async function gracefulShutdown(signal: string) {
  console.log(`\n${signal} received. Starting graceful shutdown...`);
  isShuttingDown = true;
  
  // 1. Stop accepting new connections
  server.close(() => {
    console.log('HTTP server closed');
  });
  
  // 2. Set timeout for force shutdown
  const forceShutdownTimeout = setTimeout(() => {
    console.error('Force shutdown due to timeout');
    process.exit(1);
  }, 30000); // 30 seconds max
  
  // 3. Close database connections
  try {
    await database.close();
    console.log('Database connections closed');
  } catch (err) {
    console.error('Error closing database:', err);
  }
  
  // 4. Close Redis connections
  try {
    await redis.quit();
    console.log('Redis connection closed');
  } catch (err) {
    console.error('Error closing Redis:', err);
  }
  
  // 5. Close remaining connections
  for (const conn of connections) {
    conn.end();
  }
  setTimeout(() => {
    for (const conn of connections) {
      conn.destroy();
    }
  }, 5000);
  
  clearTimeout(forceShutdownTimeout);
  console.log('Graceful shutdown complete');
  process.exit(0);
}

// Listen for shutdown signals
process.on('SIGTERM', () => gracefulShutdown('SIGTERM'));
process.on('SIGINT', () => gracefulShutdown('SIGINT'));

// Handle uncaught exceptions
process.on('uncaughtException', (error) => {
  console.error('Uncaught Exception:', error);
  gracefulShutdown('Uncaught Exception');
});

process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection at:', promise, 'reason:', reason);
  // Don't exit for unhandled rejections, just log
});
```

---

# 22. Debugging Node.js Applications

## 22.1 Debug Module

```javascript
import debug from 'debug';

// Create namespaced debuggers
const dbDebug = debug('app:database');
const httpDebug = debug('app:http');
const authDebug = debug('app:auth');

// Use in your code
async function fetchUser(id: number) {
  dbDebug('Fetching user with ID:', id);
  const user = await database.findUser(id);
  dbDebug('Found user:', user?.email);
  return user;
}

app.use((req, res, next) => {
  httpDebug(`${req.method} ${req.path}`);
  next();
});

// Run with DEBUG environment variable:
// DEBUG=app:* node server.js        # All app debugging
// DEBUG=app:database node server.js # Only database
// DEBUG=app:http,app:auth node      # HTTP and auth
```

## 22.2 Node.js Inspector (Chrome DevTools)

```bash
# Start with inspector
node --inspect src/server.js

# Or break on first line
node --inspect-brk src/server.js

# With nodemon
nodemon --inspect src/server.js
```

```javascript
// Programmatic debugging
debugger;  // Code will pause here when inspector is attached

// Heap snapshot
const v8 = require('v8');
const fs = require('fs');

function takeHeapSnapshot() {
  const snapshotStream = v8.writeHeapSnapshot();
  console.log('Heap snapshot written to:', snapshotStream);
}

// Memory usage
console.log('Memory usage:', process.memoryUsage());
// {
//   rss: 35454976,        // Resident Set Size (total memory)
//   heapTotal: 6881280,   // V8 total heap
//   heapUsed: 4870816,    // V8 used heap
//   external: 8272,       // C++ objects
//   arrayBuffers: 9898    // ArrayBuffer memory
// }
```

## 22.3 Performance Profiling

```javascript
// CPU profiling
const inspector = require('inspector');

function startCpuProfile() {
  const session = new inspector.Session();
  session.connect();
  
  session.post('Profiler.enable', () => {
    session.post('Profiler.start', () => {
      console.log('CPU profiling started');
    });
  });
  
  return session;
}

function stopCpuProfile(session: any) {
  session.post('Profiler.stop', (err: any, { profile }: any) => {
    require('fs').writeFileSync(
      'profile.cpuprofile',
      JSON.stringify(profile)
    );
    console.log('CPU profile written to profile.cpuprofile');
    session.disconnect();
  });
}

// Async hooks for tracking async operations
const async_hooks = require('async_hooks');
const fs = require('fs');

const asyncOperations = new Map();

const hook = async_hooks.createHook({
  init(asyncId, type, triggerAsyncId) {
    asyncOperations.set(asyncId, { type, triggerAsyncId, start: Date.now() });
  },
  destroy(asyncId) {
    const op = asyncOperations.get(asyncId);
    if (op) {
      const duration = Date.now() - op.start;
      if (duration > 100) { // Log slow operations
        fs.writeSync(1, `Slow async operation: ${op.type} took ${duration}ms\n`);
      }
      asyncOperations.delete(asyncId);
    }
  },
});

hook.enable();
```

---

# 23. More Interview Questions (Extended)

## Q15: How do you handle memory leaks in Node.js?

```javascript
const MEMORY_LEAK_DETECTION = {
  commonCauses: [
    'Global variables accumulating data',
    'Event listeners not removed',
    'Closures holding references',
    'Caching without limits',
    'Timers not cleared',
    'Circular references with WeakMap/WeakSet not used',
  ],
  
  detection: {
    monitoring: `
      // Monitor memory over time
      setInterval(() => {
        const { heapUsed, heapTotal } = process.memoryUsage();
        console.log(\`Heap: \${(heapUsed/1024/1024).toFixed(2)}MB / \${(heapTotal/1024/1024).toFixed(2)}MB\`);
      }, 30000);
    `,
    
    heapSnapshotComparison: 'Take two snapshots, compare objects between them',
    memwatchNext: 'npm package that detects leaks automatically',
  },
  
  prevention: {
    eventListeners: `
      // BAD: Listener leaks
      class UserManager extends EventEmitter {
        addListener() {
          someEmitter.on('event', () => this.handle());
        }
      }
      
      // GOOD: Remove listeners
      class UserManager extends EventEmitter {
        addListener() {
          this.boundHandler = this.handle.bind(this);
          someEmitter.on('event', this.boundHandler);
        }
        
        cleanup() {
          someEmitter.off('event', this.boundHandler);
        }
      }
    `,
    
    cacheLimits: `
      // Use LRU cache with max size
      import LRU from 'lru-cache';
      const cache = new LRU({ max: 1000 });
    `,
    
    weakReferences: `
      // Use WeakMap for metadata
      const metadata = new WeakMap();
      metadata.set(user, { lastSeen: Date.now() });
      // When user is garbage collected, metadata is too!
    `,
  },
};
```

## Q16: What is the difference between spawn, exec, fork, and execFile?

```javascript
import { spawn, exec, fork, execFile } from 'child_process';

const CHILD_PROCESS_COMPARISON = {
  exec: {
    description: 'Spawns shell, executes command, buffers output',
    useCase: 'Simple commands where output fits in memory',
    example: `
      exec('ls -la', (error, stdout, stderr) => {
        console.log(stdout);
      });
    `,
    limitations: 'Buffer limit (default 1MB), vulnerable to shell injection',
  },
  
  spawn: {
    description: 'Spawns process, streams I/O',
    useCase: 'Long-running processes, large output',
    example: `
      const ls = spawn('ls', ['-la']);
      ls.stdout.on('data', (data) => console.log(data.toString()));
      ls.on('close', (code) => console.log('Exit code:', code));
    `,
    advantages: 'Streaming, no buffer limit, more control',
  },
  
  fork: {
    description: 'Special spawn for Node.js scripts with IPC',
    useCase: 'Running Node.js child processes, worker threads',
    example: `
      // parent.js
      const child = fork('worker.js');
      child.send({ type: 'WORK', data: payload });
      child.on('message', (result) => console.log(result));
      
      // worker.js
      process.on('message', (msg) => {
        const result = heavyWork(msg.data);
        process.send(result);
      });
    `,
    features: 'Built-in IPC channel for parent-child communication',
  },
  
  execFile: {
    description: 'Like exec but no shell, executes file directly',
    useCase: 'When you want exec-like but more secure',
    example: `
      execFile('/path/to/script.sh', ['arg1', 'arg2'], callback);
    `,
    advantages: 'Safer than exec (no shell injection possible)',
  },
};
```

## Q17: Explain worker threads vs child processes

```javascript
import { Worker, isMainThread, parentPort, workerData } from 'worker_threads';

const CONCURRENCY_COMPARISON = {
  workerThreads: {
    memory: 'Shared (can share ArrayBuffer)',
    overhead: 'Lower (same process)',
    useCase: 'CPU-intensive tasks in same process',
    communication: 'postMessage / SharedArrayBuffer',
    example: `
      // main.ts
      const worker = new Worker('./worker.js', { 
        workerData: { numbers: [1, 2, 3, 4, 5] }
      });
      worker.on('message', (result) => console.log('Sum:', result));
      
      // worker.js
      const { numbers } = workerData;
      const sum = numbers.reduce((a, b) => a + b, 0);
      parentPort.postMessage(sum);
    `,
  },
  
  childProcess: {
    memory: 'Separate (no sharing)',
    overhead: 'Higher (new V8 instance)',
    useCase: 'Isolation needed, running different programs',
    communication: 'IPC (serialized messages)',
    example: 'fork(), spawn(), exec()',
  },
  
  recommendation: {
    cpuIntensive: 'Worker Threads (lower overhead)',
    isolation: 'Child Process (crashes don\'t affect parent)',
    externalProgram: 'Child Process (spawn/exec)',
    heavyComputation: 'Both can work, threads slightly faster',
  },
};
```

---

# 24. More Coding Challenges (Extended)

## Challenge 11: Implement a Promise Pool

```javascript
/**
 * Promise Pool - Run async tasks with limited concurrency
 * 
 * Problem: You have 1000 API calls to make, but can only do 10 at a time
 * (rate limiting, resource constraints)
 */

class PromisePool<T, R> {
  private queue: T[] = [];
  private running = 0;
  private results: Map<number, R> = new Map();
  private errors: Map<number, Error> = new Map();
  private resolveAll?: (value: PromiseSettledResult<R>[]) => void;
  
  constructor(
    private concurrency: number,
    private fn: (item: T, index: number) => Promise<R>
  ) {}
  
  async process(items: T[]): Promise<PromiseSettledResult<R>[]> {
    this.queue = [...items];
    
    return new Promise((resolve) => {
      this.resolveAll = resolve;
      
      // Start initial batch
      const initialBatch = Math.min(this.concurrency, this.queue.length);
      for (let i = 0; i < initialBatch; i++) {
        this.runNext(items.length - this.queue.length);
      }
    });
  }
  
  private async runNext(currentIndex: number) {
    if (this.queue.length === 0) {
      // Check if all done
      if (this.running === 0) {
        this.finalize();
      }
      return;
    }
    
    const item = this.queue.shift()!;
    const index = currentIndex;
    this.running++;
    
    try {
      const result = await this.fn(item, index);
      this.results.set(index, result);
    } catch (error) {
      this.errors.set(index, error as Error);
    } finally {
      this.running--;
      this.runNext(currentIndex + 1);
    }
  }
  
  private finalize() {
    const totalItems = this.results.size + this.errors.size;
    const settledResults: PromiseSettledResult<R>[] = [];
    
    for (let i = 0; i < totalItems; i++) {
      if (this.results.has(i)) {
        settledResults.push({ status: 'fulfilled', value: this.results.get(i)! });
      } else {
        settledResults.push({ status: 'rejected', reason: this.errors.get(i) });
      }
    }
    
    this.resolveAll?.(settledResults);
  }
}

// Usage
async function example() {
  const urls = Array.from({ length: 100 }, (_, i) => `https://api.example.com/item/${i}`);
  
  const pool = new PromisePool<string, Response>(10, async (url) => {
    return fetch(url);
  });
  
  console.time('Fetch all');
  const results = await pool.process(urls);
  console.timeEnd('Fetch all');
  
  const successful = results.filter(r => r.status === 'fulfilled').length;
  console.log(`Successful: ${successful}/${results.length}`);
}
```

## Challenge 12: Implement a Retry Queue with Dead Letter

```javascript
interface Job<T> {
  id: string;
  data: T;
  attempts: number;
  maxAttempts: number;
  createdAt: Date;
  lastError?: string;
}

class RetryQueue<T> {
  private queue: Job<T>[] = [];
  private deadLetterQueue: Job<T>[] = [];
  private processing = false;
  
  constructor(
    private handler: (data: T) => Promise<void>,
    private options: {
      maxAttempts: number;
      retryDelay: (attempt: number) => number; // Exponential backoff
    }
  ) {}
  
  add(data: T, id?: string) {
    const job: Job<T> = {
      id: id || crypto.randomUUID(),
      data,
      attempts: 0,
      maxAttempts: this.options.maxAttempts,
      createdAt: new Date(),
    };
    
    this.queue.push(job);
    this.processQueue();
  }
  
  private async processQueue() {
    if (this.processing || this.queue.length === 0) return;
    this.processing = true;
    
    while (this.queue.length > 0) {
      const job = this.queue.shift()!;
      
      try {
        await this.handler(job.data);
        console.log(`Job ${job.id} completed successfully`);
      } catch (error) {
        job.attempts++;
        job.lastError = (error as Error).message;
        
        if (job.attempts >= job.maxAttempts) {
          // Move to dead letter queue
          console.error(`Job ${job.id} failed permanently after ${job.attempts} attempts`);
          this.deadLetterQueue.push(job);
        } else {
          // Schedule retry with exponential backoff
          const delay = this.options.retryDelay(job.attempts);
          console.log(`Job ${job.id} failed, retrying in ${delay}ms (attempt ${job.attempts}/${job.maxAttempts})`);
          
          setTimeout(() => {
            this.queue.push(job);
            this.processQueue();
          }, delay);
        }
      }
    }
    
    this.processing = false;
  }
  
  getDeadLetterQueue(): Job<T>[] {
    return [...this.deadLetterQueue];
  }
  
  retryDeadLetter(jobId: string): boolean {
    const index = this.deadLetterQueue.findIndex(j => j.id === jobId);
    if (index === -1) return false;
    
    const job = this.deadLetterQueue.splice(index, 1)[0];
    job.attempts = 0;
    this.queue.push(job);
    this.processQueue();
    return true;
  }
}

// Usage
const queue = new RetryQueue<{ url: string }>(
  async (data) => {
    const response = await fetch(data.url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
  },
  {
    maxAttempts: 5,
    retryDelay: (attempt) => Math.min(1000 * Math.pow(2, attempt), 30000), // Max 30s
  }
);

queue.add({ url: 'https://api.example.com/webhook' });
```

---

**🎉 Part 1 Complete: Node.js & Express.js (Fully Extended)**

**Topics Covered:**
- Node.js Fundamentals & Event Loop
- V8 Engine & Streams
- Express.js Architecture & Middleware
- Routing & Controllers
- JWT & OAuth Authentication
- Error Handling Patterns
- API Design Best Practices
- Security Deep Dive (OWASP, XSS, SQL Injection, CSRF)
- Input Validation & Sanitization
- Rate Limiting & CORS
- Testing with Jest & Supertest
- File Uploads (Local & S3)
- WebSockets & Socket.io
- Performance Optimization
- GraphQL with Apollo Server
- DataLoader for N+1 Prevention
- GraphQL Subscriptions
- Multi-Factor Authentication (MFA)
- OAuth 2.0 Providers (Google, GitHub)
- Secure Session Management
- Structured Logging with Winston
- Application Metrics (Prometheus)
- API Versioning Strategies
- Process Management & Clustering
- Graceful Shutdown
- Debugging Techniques
- 20+ Interview Questions
- 12+ Coding Challenges

**Next: Part 2 - Database & ORM (PostgreSQL, Sequelize, Supabase)**

---

# 26. Microservices Patterns with Node.js

## 26.1 Service-to-Service Communication

```javascript
// HTTP-based communication with retry logic
const axios = require('axios');
const axiosRetry = require('axios-retry');

// Configure retry for transient failures
const serviceClient = axios.create({
  timeout: 5000,
});

axiosRetry(serviceClient, {
  retries: 3,
  retryDelay: axiosRetry.exponentialDelay,
  retryCondition: (error) => {
    return axiosRetry.isNetworkOrIdempotentRequestError(error) 
      || error.response?.status >= 500;
  },
});

class UserServiceClient {
  constructor() {
    this.baseUrl = process.env.USER_SERVICE_URL || 'http://user-service:3001';
  }

  async getUser(userId) {
    try {
      const response = await serviceClient.get(`${this.baseUrl}/users/${userId}`);
      return response.data;
    } catch (error) {
      if (error.response?.status === 404) {
        return null;
      }
      throw new ServiceCommunicationError('User service unavailable', error);
    }
  }

  async createUser(userData) {
    const response = await serviceClient.post(`${this.baseUrl}/users`, userData);
    return response.data;
  }
}

// Circuit breaker pattern
const CircuitBreaker = require('opossum');

function createCircuitBreaker(fn, options = {}) {
  const breaker = new CircuitBreaker(fn, {
    timeout: 5000,              // 5 second timeout
    errorThresholdPercentage: 50, // Open circuit if 50% fail
    resetTimeout: 30000,        // Try again after 30 seconds
    volumeThreshold: 10,        // Min 10 requests before opening
    ...options,
  });

  // Log circuit state changes
  breaker.on('open', () => console.log('Circuit opened'));
  breaker.on('close', () => console.log('Circuit closed'));
  breaker.on('halfOpen', () => console.log('Circuit half-open'));
  breaker.on('fallback', () => console.log('Fallback executed'));

  return breaker;
}

// Usage with circuit breaker
const userServiceBreaker = createCircuitBreaker(
  async (userId) => {
    const response = await axios.get(`${process.env.USER_SERVICE_URL}/users/${userId}`);
    return response.data;
  },
  {
    fallback: () => ({
      id: null,
      name: 'Unknown User',
      cached: true,
    }),
  }
);

app.get('/orders/:orderId', async (req, res) => {
  const order = await orderRepository.findById(req.params.orderId);
  
  // Get user with circuit breaker protection
  const user = await userServiceBreaker.fire(order.userId);
  
  res.json({ order, user });
});
```

## 26.2 Event-Driven Microservices

```javascript
// Event bus using Redis Pub/Sub
const Redis = require('ioredis');

class EventBus {
  constructor() {
    this.publisher = new Redis(process.env.REDIS_URL);
    this.subscriber = new Redis(process.env.REDIS_URL);
    this.handlers = new Map();
  }

  async publish(eventType, payload) {
    const event = {
      id: crypto.randomUUID(),
      type: eventType,
      payload,
      timestamp: new Date().toISOString(),
      source: process.env.SERVICE_NAME,
    };

    await this.publisher.publish(
      `events:${eventType}`,
      JSON.stringify(event)
    );

    // Also store for replay (last 1000 events per type)
    await this.publisher.lpush(`event_log:${eventType}`, JSON.stringify(event));
    await this.publisher.ltrim(`event_log:${eventType}`, 0, 999);

    console.log(`Published event: ${eventType}`, { eventId: event.id });
    return event.id;
  }

  subscribe(eventType, handler) {
    if (!this.handlers.has(eventType)) {
      this.handlers.set(eventType, []);
      this.subscriber.subscribe(`events:${eventType}`);
    }

    this.handlers.get(eventType).push(handler);
  }

  start() {
    this.subscriber.on('message', async (channel, message) => {
      const eventType = channel.replace('events:', '');
      const event = JSON.parse(message);
      const handlers = this.handlers.get(eventType) || [];

      for (const handler of handlers) {
        try {
          await handler(event);
        } catch (error) {
          console.error(`Error handling event ${eventType}:`, error);
          // Send to dead letter queue
          await this.publisher.lpush(
            `dlq:${eventType}`,
            JSON.stringify({ event, error: error.message })
          );
        }
      }
    });
  }
}

// Usage in Order Service
const eventBus = new EventBus();

// Publish events when orders are created
async function createOrder(orderData) {
  const order = await orderRepository.create(orderData);

  // Publish event for other services
  await eventBus.publish('order.created', {
    orderId: order.id,
    userId: order.userId,
    items: order.items,
    totalAmount: order.totalAmount,
  });

  return order;
}

// Usage in Notification Service - subscribe to events
eventBus.subscribe('order.created', async (event) => {
  const { orderId, userId } = event.payload;
  
  const user = await userService.getUser(userId);
  await emailService.send({
    to: user.email,
    template: 'order-confirmation',
    data: { orderId },
  });
});

eventBus.start();
```

## 26.3 Saga Pattern for Distributed Transactions

```javascript
// Saga orchestrator for handling distributed transactions
class OrderSaga {
  constructor(eventBus, services) {
    this.eventBus = eventBus;
    this.orderService = services.order;
    this.inventoryService = services.inventory;
    this.paymentService = services.payment;
    this.shippingService = services.shipping;
  }

  async execute(orderData) {
    const sagaId = crypto.randomUUID();
    const steps = [];

    try {
      // Step 1: Create order
      const order = await this.orderService.create({
        ...orderData,
        status: 'PENDING',
        sagaId,
      });
      steps.push({ service: 'order', action: 'create', data: order.id });

      // Step 2: Reserve inventory
      await this.inventoryService.reserve(order.items, sagaId);
      steps.push({ service: 'inventory', action: 'reserve', data: order.items });

      // Step 3: Process payment
      const payment = await this.paymentService.charge({
        orderId: order.id,
        amount: order.totalAmount,
        paymentMethod: orderData.paymentMethod,
      });
      steps.push({ service: 'payment', action: 'charge', data: payment.id });

      // Step 4: Create shipment
      const shipment = await this.shippingService.create({
        orderId: order.id,
        address: orderData.shippingAddress,
      });
      steps.push({ service: 'shipping', action: 'create', data: shipment.id });

      // All steps successful - mark order as confirmed
      await this.orderService.updateStatus(order.id, 'CONFIRMED');

      return { orderId: order.id, status: 'CONFIRMED' };

    } catch (error) {
      console.error('Saga failed, starting compensation:', error);

      // Compensate in reverse order
      await this.compensate(steps);

      throw new SagaFailedError('Order saga failed', { steps, error: error.message });
    }
  }

  async compensate(steps) {
    // Execute compensating actions in reverse
    for (const step of [...steps].reverse()) {
      try {
        switch (`${step.service}:${step.action}`) {
          case 'shipping:create':
            await this.shippingService.cancel(step.data);
            break;
          case 'payment:charge':
            await this.paymentService.refund(step.data);
            break;
          case 'inventory:reserve':
            await this.inventoryService.release(step.data);
            break;
          case 'order:create':
            await this.orderService.updateStatus(step.data, 'CANCELLED');
            break;
        }
        console.log(`Compensated: ${step.service}:${step.action}`);
      } catch (compensationError) {
        console.error(`Compensation failed for ${step.service}:`, compensationError);
        // Log for manual intervention
        await this.logFailedCompensation(step, compensationError);
      }
    }
  }
}
```

---

# 27. API Gateway Pattern

## 27.1 Express-based API Gateway

```javascript
const express = require('express');
const httpProxy = require('http-proxy-middleware');
const rateLimit = require('express-rate-limit');
const jwt = require('jsonwebtoken');

const app = express();

// Service registry
const services = {
  users: process.env.USER_SERVICE_URL || 'http://localhost:3001',
  orders: process.env.ORDER_SERVICE_URL || 'http://localhost:3002',
  products: process.env.PRODUCT_SERVICE_URL || 'http://localhost:3003',
  payments: process.env.PAYMENT_SERVICE_URL || 'http://localhost:3004',
};

// Global rate limiting
const globalLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 100,
  message: { error: 'Too many requests' },
  standardHeaders: true,
  legacyHeaders: false,
});

app.use(globalLimiter);

// Request logging
app.use((req, res, next) => {
  const requestId = crypto.randomUUID().slice(0, 8);
  req.requestId = requestId;
  res.setHeader('X-Request-ID', requestId);
  
  const start = Date.now();
  res.on('finish', () => {
    console.log({
      requestId,
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration: Date.now() - start,
    });
  });
  
  next();
});

// Authentication middleware
const authenticate = (req, res, next) => {
  const authHeader = req.headers.authorization;
  
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  try {
    const token = authHeader.split(' ')[1];
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Invalid token' });
  }
};

// Permission middleware factory
const requirePermission = (...permissions) => {
  return (req, res, next) => {
    const userPermissions = req.user?.permissions || [];
    const hasPermission = permissions.some(p => userPermissions.includes(p));
    
    if (!hasPermission) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    
    next();
  };
};

// Create proxy middleware for a service
const createProxy = (serviceName, pathRewrite = {}) => {
  return httpProxy.createProxyMiddleware({
    target: services[serviceName],
    changeOrigin: true,
    pathRewrite,
    onProxyReq: (proxyReq, req) => {
      // Forward user info to downstream services
      if (req.user) {
        proxyReq.setHeader('X-User-ID', req.user.id);
        proxyReq.setHeader('X-User-Role', req.user.role);
      }
      proxyReq.setHeader('X-Request-ID', req.requestId);
    },
    onError: (err, req, res) => {
      console.error(`Proxy error for ${serviceName}:`, err);
      res.status(503).json({
        error: `${serviceName} service unavailable`,
        requestId: req.requestId,
      });
    },
  });
};

// Route definitions
app.use('/api/users', authenticate, createProxy('users', {
  '^/api/users': '/users',
}));

app.use('/api/orders', authenticate, createProxy('orders', {
  '^/api/orders': '/orders',
}));

app.use('/api/products', createProxy('products', {
  '^/api/products': '/products',
}));

app.use('/api/payments', authenticate, requirePermission('payments:write'), 
  createProxy('payments', {
    '^/api/payments': '/payments',
  })
);

// Health check for all services
app.get('/health', async (req, res) => {
  const checks = await Promise.allSettled(
    Object.entries(services).map(async ([name, url]) => {
      try {
        await axios.get(`${url}/health`, { timeout: 5000 });
        return { name, status: 'healthy' };
      } catch {
        return { name, status: 'unhealthy' };
      }
    })
  );

  const results = checks.map(c => c.value);
  const allHealthy = results.every(r => r.status === 'healthy');

  res.status(allHealthy ? 200 : 503).json({
    status: allHealthy ? 'healthy' : 'degraded',
    services: results,
  });
});

app.listen(3000, () => {
  console.log('API Gateway running on port 3000');
});
```

---

# 28. Health Monitoring & Readiness

## 28.1 Comprehensive Health Checks

```javascript
class HealthChecker {
  constructor() {
    this.checks = new Map();
  }

  register(name, checker) {
    this.checks.set(name, {
      checker,
      lastCheck: null,
      lastResult: null,
    });
  }

  async run() {
    const results = {};
    let allHealthy = true;

    for (const [name, { checker }] of this.checks) {
      try {
        const start = Date.now();
        await checker();
        results[name] = {
          status: 'healthy',
          duration: Date.now() - start,
        };
      } catch (error) {
        allHealthy = false;
        results[name] = {
          status: 'unhealthy',
          error: error.message,
        };
      }
    }

    return { healthy: allHealthy, checks: results };
  }
}

const healthChecker = new HealthChecker();

// Register database check
healthChecker.register('database', async () => {
  await pool.query('SELECT 1');
});

// Register Redis check
healthChecker.register('redis', async () => {
  await redis.ping();
});

// Register external API check
healthChecker.register('external-api', async () => {
  await axios.get('https://api.external.com/health', { timeout: 5000 });
});

// Register memory check
healthChecker.register('memory', async () => {
  const used = process.memoryUsage();
  const heapPercentage = (used.heapUsed / used.heapTotal) * 100;
  
  if (heapPercentage > 90) {
    throw new Error(`High memory usage: ${heapPercentage.toFixed(1)}%`);
  }
});

// Liveness endpoint (is the app running?)
app.get('/health/live', (req, res) => {
  res.json({ status: 'alive', timestamp: new Date().toISOString() });
});

// Readiness endpoint (is the app ready to receive traffic?)
app.get('/health/ready', async (req, res) => {
  const result = await healthChecker.run();
  res.status(result.healthy ? 200 : 503).json(result);
});

// Startup probe (has the app finished initializing?)
let startupComplete = false;

app.get('/health/startup', (req, res) => {
  if (startupComplete) {
    res.json({ status: 'started' });
  } else {
    res.status(503).json({ status: 'starting' });
  }
});

// Mark startup complete after all initializations
async function initialize() {
  await initializeDatabase();
  await initializeRedis();
  await warmupCache();
  startupComplete = true;
  console.log('Application startup complete');
}
```

---

# 29. More Interview Questions (Extended)

## Q18: How do you handle idempotency in APIs?

```javascript
const IDEMPOTENCY = {
  concept: "Idempotency means multiple identical requests have the same effect as one request",
  
  implementation: `
    // Middleware for idempotent POST/PUT requests
    const idempotencyMiddleware = async (req, res, next) => {
      // Only apply to modifying requests
      if (!['POST', 'PUT', 'PATCH'].includes(req.method)) {
        return next();
      }
      
      const idempotencyKey = req.headers['idempotency-key'];
      if (!idempotencyKey) {
        return next(); // Optional: require key for certain endpoints
      }
      
      const cacheKey = \`idempotency:\${idempotencyKey}\`;
      
      // Check if request was already processed
      const cached = await redis.get(cacheKey);
      if (cached) {
        const { statusCode, body } = JSON.parse(cached);
        return res.status(statusCode).json(body);
      }
      
      // Store processing flag to prevent concurrent requests
      const acquired = await redis.set(cacheKey, 'PROCESSING', 'NX', 'EX', 60);
      if (!acquired) {
        return res.status(409).json({ error: 'Request already processing' });
      }
      
      // Capture response
      const originalJson = res.json.bind(res);
      res.json = async (body) => {
        // Store result for future duplicate requests
        await redis.set(cacheKey, JSON.stringify({
          statusCode: res.statusCode,
          body,
        }), 'EX', 86400); // Cache for 24 hours
        
        return originalJson(body);
      };
      
      next();
    };
  `,
  
  useCases: [
    "Payment processing (prevent double charges)",
    "Order creation (prevent duplicate orders)",
    "Any operation with side effects",
  ],
};
```

## Q19: Explain the difference between horizontal and vertical scaling

```javascript
const SCALING = {
  vertical: {
    definition: "Add more resources to a single server",
    pros: [
      "Simple to implement",
      "No code changes required",
      "No distributed system complexity",
    ],
    cons: [
      "Hardware limits",
      "Single point of failure",
      "Expensive at scale",
    ],
    example: "Upgrading from 8GB to 32GB RAM, 2 to 8 CPU cores",
  },
  
  horizontal: {
    definition: "Add more servers to distribute load",
    pros: [
      "Theoretically unlimited scaling",
      "Better fault tolerance",
      "Cost-effective with commodity hardware",
    ],
    cons: [
      "Requires load balancer",
      "State management complexity",
      "Data synchronization challenges",
    ],
    
    nodeJsConsiderations: `
      // Node.js scales horizontally well because:
      // 1. Stateless design (store sessions in Redis)
      // 2. Single-threaded (use cluster for multi-core)
      // 3. Non-blocking I/O (handles many concurrent connections)
      
      // Session must be externalized
      const session = require('express-session');
      const RedisStore = require('connect-redis').default;
      
      app.use(session({
        store: new RedisStore({ client: redisClient }),
        secret: 'your-secret',
        resave: false,
        saveUninitialized: false,
      }));
      
      // Use cluster for multi-core
      const cluster = require('cluster');
      const numCPUs = require('os').cpus().length;
      
      if (cluster.isPrimary) {
        for (let i = 0; i < numCPUs; i++) {
          cluster.fork();
        }
      } else {
        startServer();
      }
    `,
  },
};
```

---

# 30. More Coding Challenges (Extended)

## Challenge 13: Implement a Simple Load Balancer

```javascript
const http = require('http');
const httpProxy = require('http-proxy');

class LoadBalancer {
  constructor(servers, algorithm = 'round-robin') {
    this.servers = servers.map(url => ({
      url,
      healthy: true,
      connections: 0,
      weight: 1,
    }));
    this.algorithm = algorithm;
    this.currentIndex = 0;
    this.proxy = httpProxy.createProxyServer({});
    
    // Health check interval
    setInterval(() => this.healthCheck(), 10000);
    
    // Handle proxy errors
    this.proxy.on('error', (err, req, res, target) => {
      console.error('Proxy error:', err.message, 'Target:', target?.host);
      this.markUnhealthy(target?.host);
      res.writeHead(503);
      res.end('Service unavailable');
    });
  }
  
  getHealthyServers() {
    return this.servers.filter(s => s.healthy);
  }
  
  getNextServer() {
    const healthy = this.getHealthyServers();
    if (healthy.length === 0) {
      throw new Error('No healthy servers available');
    }
    
    switch (this.algorithm) {
      case 'round-robin':
        return this.roundRobin(healthy);
      case 'least-connections':
        return this.leastConnections(healthy);
      case 'random':
        return this.random(healthy);
      default:
        return this.roundRobin(healthy);
    }
  }
  
  roundRobin(servers) {
    const server = servers[this.currentIndex % servers.length];
    this.currentIndex++;
    return server;
  }
  
  leastConnections(servers) {
    return servers.reduce((min, server) => 
      server.connections < min.connections ? server : min
    );
  }
  
  random(servers) {
    return servers[Math.floor(Math.random() * servers.length)];
  }
  
  async healthCheck() {
    for (const server of this.servers) {
      try {
        await fetch(`${server.url}/health`, { 
          timeout: 5000 
        });
        server.healthy = true;
      } catch {
        console.log(`Server ${server.url} marked unhealthy`);
        server.healthy = false;
      }
    }
  }
  
  markUnhealthy(host) {
    const server = this.servers.find(s => s.url.includes(host));
    if (server) {
      server.healthy = false;
    }
  }
  
  handle(req, res) {
    try {
      const server = this.getNextServer();
      server.connections++;
      
      console.log(`Routing to ${server.url}`);
      
      res.on('finish', () => {
        server.connections--;
      });
      
      this.proxy.web(req, res, { target: server.url });
    } catch (error) {
      res.writeHead(503);
      res.end(error.message);
    }
  }
}

// Usage
const lb = new LoadBalancer([
  'http://localhost:3001',
  'http://localhost:3002',
  'http://localhost:3003',
], 'least-connections');

http.createServer((req, res) => {
  lb.handle(req, res);
}).listen(3000, () => {
  console.log('Load balancer running on port 3000');
});
```

## Challenge 14: Implement Request Coalescing

```javascript
/**
 * Request Coalescing: When multiple identical requests come in simultaneously,
 * only make one actual request and share the result with all callers.
 */
class RequestCoalescer {
  constructor() {
    this.inFlight = new Map();
  }
  
  async get(key, fetcher) {
    // If request is already in flight, wait for it
    if (this.inFlight.has(key)) {
      console.log(`Coalescing request for ${key}`);
      return this.inFlight.get(key);
    }
    
    // Create new request promise
    const promise = (async () => {
      try {
        const result = await fetcher();
        return result;
      } finally {
        // Clean up after completion
        this.inFlight.delete(key);
      }
    })();
    
    // Store the promise for coalescing
    this.inFlight.set(key, promise);
    
    return promise;
  }
}

const coalescer = new RequestCoalescer();

// Usage in route handler
app.get('/users/:userId', async (req, res) => {
  const { userId } = req.params;
  
  // Even if 100 requests for the same user come in simultaneously,
  // only one database query will be made
  const user = await coalescer.get(
    `user:${userId}`,
    () => userRepository.findById(userId)
  );
  
  res.json(user);
});

// More advanced: with timeout and cache
class AdvancedCoalescer {
  constructor(options = {}) {
    this.inFlight = new Map();
    this.cache = new Map();
    this.cacheTTL = options.cacheTTL || 5000;
    this.maxWait = options.maxWait || 10000;
  }
  
  async get(key, fetcher) {
    // Check cache first
    const cached = this.cache.get(key);
    if (cached && cached.expires > Date.now()) {
      return cached.value;
    }
    
    // Coalesce in-flight requests
    if (this.inFlight.has(key)) {
      const existing = this.inFlight.get(key);
      return Promise.race([
        existing.promise,
        new Promise((_, reject) => 
          setTimeout(() => reject(new Error('Timeout')), this.maxWait)
        ),
      ]);
    }
    
    const promise = (async () => {
      try {
        const result = await fetcher();
        
        // Cache the result
        this.cache.set(key, {
          value: result,
          expires: Date.now() + this.cacheTTL,
        });
        
        return result;
      } finally {
        this.inFlight.delete(key);
      }
    })();
    
    this.inFlight.set(key, { promise, timestamp: Date.now() });
    
    return promise;
  }
}
```

---

**🎉 Part 1 Complete: Node.js & Express.js (Fully Extended)**

**Topics Covered:**
- Node.js Fundamentals & Event Loop
- V8 Engine & Streams
- Express.js Architecture & Middleware
- Routing & Controllers
- JWT & OAuth Authentication
- Error Handling Patterns
- API Design Best Practices
- Security Deep Dive (OWASP, XSS, SQL Injection, CSRF)
- Input Validation & Sanitization
- Rate Limiting & CORS
- Testing with Jest & Supertest
- File Uploads (Local & S3)
- WebSockets & Socket.io
- Performance Optimization
- GraphQL with Apollo Server
- DataLoader for N+1 Prevention
- GraphQL Subscriptions
- Multi-Factor Authentication (MFA)
- OAuth 2.0 Providers (Google, GitHub)
- Secure Session Management
- Structured Logging with Winston
- Application Metrics (Prometheus)
- API Versioning Strategies
- Process Management & Clustering
- Graceful Shutdown
- Debugging Techniques
- Microservices Patterns
- API Gateway Pattern
- Health Monitoring & Readiness
- 22+ Interview Questions
- 14+ Coding Challenges

**Next: Part 2 - Database & ORM (PostgreSQL, Sequelize, Supabase)**

---

# Appendix A: Theory Deep Dive - HTTP Protocol Explained

## A.1 What is HTTP? (Beginner-Friendly)

```
HTTP stands for HyperText Transfer Protocol. Think of it as the "language" 
that web browsers and servers use to communicate with each other.

Imagine you're at a restaurant:
- YOU (browser) = the customer
- WAITER = HTTP (the protocol/language)
- KITCHEN (server) = where the food (data) is prepared

The conversation goes:
1. You tell the waiter what you want (REQUEST)
2. The kitchen prepares it (SERVER PROCESSING)
3. The waiter brings it back (RESPONSE)

That's exactly how HTTP works!
```

### HTTP Request Anatomy

```
┌─────────────────────────────────────────────────────────────────┐
│                        HTTP REQUEST                              │
├─────────────────────────────────────────────────────────────────┤
│ Request Line:   GET /api/users/123 HTTP/1.1                     │
│                  ▲       ▲           ▲                          │
│                  │       │           └── Protocol Version       │
│                  │       └── Path (what you want)               │
│                  └── Method (what you want to do)               │
├─────────────────────────────────────────────────────────────────┤
│ Headers:        Host: api.example.com                           │
│                 Authorization: Bearer xyz123                     │
│                 Content-Type: application/json                   │
│                 Accept: application/json                         │
├─────────────────────────────────────────────────────────────────┤
│ Body:           { "name": "John" }  (optional, for POST/PUT)    │
└─────────────────────────────────────────────────────────────────┘
```

### HTTP Methods Explained Simply

```javascript
const HTTP_METHODS_EXPLAINED = {
  GET: {
    purpose: "Read/Retrieve data",
    analogy: "Looking at a menu without changing anything",
    example: "GET /users - Get all users",
    hasBody: false,
    safe: true,  // Doesn't change anything
    idempotent: true,  // Same result every time
  },
  
  POST: {
    purpose: "Create new data",
    analogy: "Ordering a new dish (creates a new order)",
    example: "POST /users - Create a new user",
    hasBody: true,
    safe: false,
    idempotent: false,  // Each call creates a new resource
  },
  
  PUT: {
    purpose: "Replace/Update entire resource",
    analogy: "Replacing your entire order with a new one",
    example: "PUT /users/123 - Replace user 123 completely",
    hasBody: true,
    safe: false,
    idempotent: true,  // Same input = same result
  },
  
  PATCH: {
    purpose: "Update part of a resource",
    analogy: "Adding extra cheese to your existing order",
    example: "PATCH /users/123 - Update just the email",
    hasBody: true,
    safe: false,
    idempotent: true,
  },
  
  DELETE: {
    purpose: "Remove a resource",
    analogy: "Canceling your order",
    example: "DELETE /users/123 - Delete user 123",
    hasBody: false,
    safe: false,
    idempotent: true,  // Deleting twice = same as once
  },
};
```

### HTTP Status Codes - The Server's Reply

```javascript
const STATUS_CODES_EXPLAINED = {
  // 2xx Success - "Everything went well!"
  200: {
    name: "OK",
    meaning: "Request successful, here's what you asked for",
    when: "GET request returns data successfully",
  },
  201: {
    name: "Created",
    meaning: "New resource was created successfully",
    when: "POST request creates a new user/item",
  },
  204: {
    name: "No Content",
    meaning: "Success, but nothing to show you",
    when: "DELETE request completes (nothing to return)",
  },
  
  // 3xx Redirection - "Look somewhere else"
  301: {
    name: "Moved Permanently",
    meaning: "This URL has moved forever, use the new one",
    when: "Website changed its URL structure",
  },
  304: {
    name: "Not Modified",
    meaning: "Nothing changed since last time, use your cached copy",
    when: "Browser cache is still valid",
  },
  
  // 4xx Client Errors - "You made a mistake"
  400: {
    name: "Bad Request",
    meaning: "Your request doesn't make sense",
    when: "Missing required fields, wrong format",
  },
  401: {
    name: "Unauthorized",
    meaning: "Who are you? Please login first",
    when: "No token provided or token expired",
  },
  403: {
    name: "Forbidden",
    meaning: "I know who you are, but you can't do this",
    when: "User tries to access admin-only resource",
  },
  404: {
    name: "Not Found",
    meaning: "This doesn't exist",
    when: "URL is wrong or resource was deleted",
  },
  422: {
    name: "Unprocessable Entity",
    meaning: "I understand your request, but the data is wrong",
    when: "Email format invalid, age is negative",
  },
  429: {
    name: "Too Many Requests",
    meaning: "Slow down! You're making too many requests",
    when: "Rate limit exceeded",
  },
  
  // 5xx Server Errors - "We made a mistake"
  500: {
    name: "Internal Server Error",
    meaning: "Something broke on our end",
    when: "Unhandled exception, bug in code",
  },
  502: {
    name: "Bad Gateway",
    meaning: "The server behind me is having issues",
    when: "Proxy can't reach the actual server",
  },
  503: {
    name: "Service Unavailable",
    meaning: "Server is down for maintenance or overloaded",
    when: "Deploying new version, too much traffic",
  },
};
```

---

# Appendix B: Understanding Asynchronous JavaScript

## B.1 The Problem: JavaScript is Single-Threaded

```javascript
/*
 * WHAT DOES "SINGLE-THREADED" MEAN?
 * 
 * Think of a single-threaded program like a coffee shop with ONE barista.
 * - Only one order can be made at a time
 * - If someone orders something complicated, everyone waits
 * 
 * JavaScript has ONE main thread to run all your code.
 * Without async, this would be a disaster!
 */

// BAD: This would freeze everything for 5 seconds
function sleepSync(ms) {
  const start = Date.now();
  while (Date.now() - start < ms) {
    // Do nothing - BLOCKS everything!
  }
}

console.log("Start");
sleepSync(5000);  // Website frozen for 5 seconds!
console.log("End");  // User can't click anything
```

## B.2 The Solution: Asynchronous Programming

```javascript
/*
 * ASYNCHRONOUS = "Don't wait, continue with other work"
 * 
 * Back to our coffee shop analogy:
 * - Barista takes your order
 * - Starts making it (puts timer on)
 * - Takes another customer's order while waiting
 * - Timer goes off, finishes your drink
 * - Continues with other orders
 * 
 * This is exactly what async JavaScript does!
 */

// GOOD: Non-blocking
console.log("Order #1 received");

setTimeout(() => {
  console.log("Order #1 ready!");  // Called later
}, 5000);

console.log("Order #2 received");  // Runs immediately, doesn't wait

// Output:
// Order #1 received
// Order #2 received
// (5 seconds later) Order #1 ready!
```

## B.3 Callbacks: The First Solution

```javascript
/*
 * CALLBACKS = "Call me back when you're done"
 * 
 * Like giving your phone number to a restaurant:
 * "Make my food, and CALL ME BACK when it's ready"
 */

// Simple callback example
function fetchData(callback) {
  // Simulate database query
  setTimeout(() => {
    const data = { name: "John", age: 30 };
    callback(null, data);  // null = no error
  }, 1000);
}

// Using the callback
fetchData((error, data) => {
  if (error) {
    console.log("Error:", error);
  } else {
    console.log("Got data:", data);
  }
});

/*
 * THE PROBLEM: CALLBACK HELL
 * 
 * When you need to do many things in sequence,
 * callbacks get nested deeper and deeper...
 */

// 😱 Callback Hell (also called "Pyramid of Doom")
getUser(userId, (err, user) => {
  if (err) return handleError(err);
  
  getOrders(user.id, (err, orders) => {
    if (err) return handleError(err);
    
    getOrderDetails(orders[0].id, (err, details) => {
      if (err) return handleError(err);
      
      getPaymentInfo(details.paymentId, (err, payment) => {
        if (err) return handleError(err);
        
        // Finally! But look at this mess...
        console.log(user, orders, details, payment);
      });
    });
  });
});
```

## B.4 Promises: A Better Way

```javascript
/*
 * PROMISES = "I promise to give you a result eventually"
 * 
 * A Promise represents a future value. It can be:
 * - PENDING: Still waiting for result
 * - FULFILLED: Success! Here's your value
 * - REJECTED: Something went wrong, here's the error
 * 
 * Think of it like a food delivery order:
 * - PENDING: Your food is being prepared
 * - FULFILLED: Food delivered successfully!
 * - REJECTED: Sorry, restaurant is closed
 */

// Creating a Promise
const myPromise = new Promise((resolve, reject) => {
  // Do something async
  setTimeout(() => {
    const success = true;
    
    if (success) {
      resolve("Here's your data!");  // Success
    } else {
      reject(new Error("Something failed"));  // Failure
    }
  }, 1000);
});

// Using a Promise
myPromise
  .then(result => console.log(result))   // "Here's your data!"
  .catch(error => console.log(error));   // Only if rejected

/*
 * PROMISE CHAINING
 * 
 * Each .then() returns a new Promise, so you can chain them!
 * This solves callback hell.
 */

// ✨ Clean and readable!
getUser(userId)
  .then(user => getOrders(user.id))
  .then(orders => getOrderDetails(orders[0].id))
  .then(details => getPaymentInfo(details.paymentId))
  .then(payment => console.log("Got payment:", payment))
  .catch(error => console.log("Error:", error));  // Catches ANY error above

/*
 * PROMISE METHODS
 */

// Promise.all - Wait for ALL to complete
const results = await Promise.all([
  fetchUser(1),
  fetchUser(2),
  fetchUser(3),
]);
// results = [user1, user2, user3]
// If ANY fails, everything fails

// Promise.allSettled - Wait for ALL, whether they succeed or fail
const results = await Promise.allSettled([
  fetchUser(1),
  fetchUser(2),
  fetchUser(999),  // This might fail
]);
// results = [
//   { status: 'fulfilled', value: user1 },
//   { status: 'fulfilled', value: user2 },
//   { status: 'rejected', reason: Error }
// ]

// Promise.race - First one to complete wins
const fastest = await Promise.race([
  fetchFromServer1(),
  fetchFromServer2(),
]);
// fastest = whichever responds first

// Promise.any - First SUCCESS wins (ignores rejections)
const firstSuccess = await Promise.any([
  fetchFromPrimaryDB(),    // Might fail
  fetchFromCacheDB(),      // Might succeed first
  fetchFromFallbackDB(),   // Backup
]);
```

## B.5 Async/Await: The Modern Way

```javascript
/*
 * ASYNC/AWAIT = Syntactic sugar for Promises
 * 
 * Makes async code LOOK like synchronous code.
 * It's just Promises under the hood, but much cleaner!
 */

// Before (with Promises)
function fetchData() {
  return fetch('/api/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.log(error));
}

// After (with async/await) - Same thing, but cleaner!
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.log(error);
  }
}

/*
 * IMPORTANT RULES:
 * 
 * 1. 'await' can ONLY be used inside 'async' functions
 * 2. 'async' functions ALWAYS return a Promise
 * 3. 'await' pauses the function until the Promise resolves
 */

// Parallel vs Sequential

// 🐌 SEQUENTIAL (slow) - One after another
async function sequential() {
  const user1 = await getUser(1);  // Wait...
  const user2 = await getUser(2);  // Then wait...
  const user3 = await getUser(3);  // Then wait...
  // Total time: 3x one request
}

// 🚀 PARALLEL (fast) - All at once
async function parallel() {
  const [user1, user2, user3] = await Promise.all([
    getUser(1),
    getUser(2),
    getUser(3),
  ]);
  // Total time: Same as one request
}
```

---

# Appendix C: REST API Design Principles Explained

## C.1 What is REST?

```
REST = REpresentational State Transfer

It's NOT a technology or a library.
It's a SET OF RULES for designing web APIs.

Think of REST like the rules of the road:
- Everyone drives on the same side
- Everyone follows traffic lights
- Everyone uses the same signs

When everyone follows REST rules, APIs become:
- Predictable (you know what to expect)
- Consistent (same patterns everywhere)
- Easy to understand (new developers get it quickly)
```

## C.2 The 6 REST Constraints

```javascript
const REST_CONSTRAINTS = {
  
  1_ClientServer: {
    meaning: "Client and server are separate",
    benefit: "Develop frontend and backend independently",
    example: `
      React app (client) ←→ Node.js API (server)
      Can change either without affecting the other
    `,
  },
  
  2_Stateless: {
    meaning: "Each request contains ALL info needed",
    benefit: "Servers can be scaled easily, no session tracking",
    example: `
      // BAD: Server remembers who you are
      GET /my-orders  // Who is "me"?
      
      // GOOD: Request contains all info
      GET /orders?userId=123
      Authorization: Bearer <token>  // Token tells server who you are
    `,
  },
  
  3_Cacheable: {
    meaning: "Responses should say if they can be cached",
    benefit: "Faster responses, less server load",
    example: `
      // Response headers
      Cache-Control: max-age=3600  // Cache for 1 hour
      ETag: "abc123"  // Version identifier
    `,
  },
  
  4_UniformInterface: {
    meaning: "All APIs follow the same patterns",
    benefit: "Learn once, use everywhere",
    rules: [
      "Use HTTP methods correctly (GET, POST, PUT, DELETE)",
      "Use proper status codes (200, 404, 500)",
      "Use consistent URL patterns",
      "Return meaningful representations",
    ],
  },
  
  5_LayeredSystem: {
    meaning: "Client doesn't know if it's talking to server directly",
    benefit: "Can add load balancers, caches, proxies",
    example: `
      Client → CDN → Load Balancer → API Gateway → Server
      Client only sees one endpoint
    `,
  },
  
  6_CodeOnDemand: {
    meaning: "Server can send code to execute (optional)",
    benefit: "Extend client functionality",
    example: "Server sends JavaScript that client executes",
    note: "This is optional and rarely used",
  },
};
```

## C.3 REST URL Design Best Practices

```javascript
const URL_BEST_PRACTICES = {
  
  // USE NOUNS, NOT VERBS
  bad: [
    "/getUsers",
    "/createUser",
    "/deleteUser",
  ],
  good: [
    "GET /users",
    "POST /users",
    "DELETE /users/{id}",
  ],
  
  // USE PLURAL NOUNS
  bad: "/user/123",
  good: "/users/123",
  
  // NEST RELATED RESOURCES
  examples: [
    "GET /users/123/orders",        // Orders for user 123
    "GET /users/123/orders/456",    // Specific order
    "POST /users/123/addresses",    // Add address to user
  ],
  
  // USE QUERY PARAMS FOR FILTERING
  examples: [
    "GET /users?role=admin",              // Filter by role
    "GET /users?status=active&age=25",    // Multiple filters
    "GET /products?minPrice=10&maxPrice=50",
  ],
  
  // USE QUERY PARAMS FOR PAGINATION
  examples: [
    "GET /users?page=1&limit=20",
    "GET /users?offset=0&limit=20",
    "GET /users?cursor=abc123&limit=20",  // Cursor-based
  ],
  
  // USE QUERY PARAMS FOR SORTING
  examples: [
    "GET /users?sort=name",               // Ascending
    "GET /users?sort=-createdAt",         // Descending (- prefix)
    "GET /users?sort=lastName,firstName", // Multiple fields
  ],
  
  // AVOID DEEP NESTING (max 2-3 levels)
  bad: "/companies/123/departments/456/employees/789/tasks",
  good: "/tasks/999?employeeId=789",
};
```

---

# Appendix D: Node.js Internals - How It Really Works

## D.1 The Event Loop Visualized

```
The Event Loop is the heart of Node.js. Here's how it works:

┌───────────────────────────────────────────────────────────────┐
│                     THE EVENT LOOP                             │
│                                                                │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐   │
│   │ Timers  │───▶│ Pending │───▶│  Idle,  │───▶│  Poll   │   │
│   │setTimeout│    │Callbacks│    │ Prepare │    │         │   │
│   └─────────┘    └─────────┘    └─────────┘    └─────────┘   │
│        ▲                                             │        │
│        │                                             ▼        │
│   ┌─────────┐                                  ┌─────────┐   │
│   │  Close  │◀────────────────────────────────│  Check  │   │
│   │Callbacks│                                  │setImmed.│   │
│   └─────────┘                                  └─────────┘   │
│                                                               │
│   ┌───────────────────────────────────────────────────────┐  │
│   │        MICROTASK QUEUE (Runs between each phase)       │  │
│   │    process.nextTick() → Promise callbacks              │  │
│   └───────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘

PHASE EXPLANATION:

1. TIMERS: Execute setTimeout() and setInterval() callbacks
   - Only callbacks whose time has expired

2. PENDING CALLBACKS: Execute I/O callbacks deferred from previous loop
   - TCP errors, etc.

3. IDLE/PREPARE: Internal use only

4. POLL: Retrieve new I/O events
   - Executes I/O-related callbacks (file read, network, etc.)
   - This is where Node spends most of its time

5. CHECK: Execute setImmediate() callbacks
   - Run after Poll phase

6. CLOSE CALLBACKS: Execute close event callbacks
   - socket.on('close', ...)
```

## D.2 Understanding libuv and the Thread Pool

```javascript
/*
 * WHY NODE.JS CAN HANDLE THOUSANDS OF CONNECTIONS
 * 
 * Even though JavaScript is single-threaded,
 * Node.js uses a thread pool for heavy operations!
 * 
 * Main Thread (JavaScript): Executes your code
 * Thread Pool (libuv): Handles expensive operations in background
 *
 *            ┌─────────────────────────────────────┐
 *            │         YOUR NODE.JS APP             │
 *            │                                     │
 *            │   ┌─────────────────────────────┐   │
 *            │   │    V8 JavaScript Engine     │   │
 *            │   │   (Single-threaded, fast)   │   │
 *            │   └──────────────┬──────────────┘   │
 *            │                  │                  │
 *            │   ┌──────────────▼──────────────┐   │
 *            │   │          libuv              │   │
 *            │   │  (Event Loop + Thread Pool) │   │
 *            │   │                             │   │
 *            │   │  ┌───┐ ┌───┐ ┌───┐ ┌───┐   │   │
 *            │   │  │ T1│ │ T2│ │ T3│ │ T4│   │   │
 *            │   │  └───┘ └───┘ └───┘ └───┘   │   │
 *            │   │        Thread Pool          │   │
 *            │   │        (4 by default)       │   │
 *            │   └─────────────────────────────┘   │
 *            └─────────────────────────────────────┘
 *
 * WHAT RUNS ON THREAD POOL:
 * - File system operations (fs.readFile)
 * - DNS lookups (dns.lookup)
 * - Crypto operations (crypto.pbkdf2)
 * - Compression (zlib)
 *
 * WHAT DOESN'T USE THREAD POOL:
 * - Network I/O (handled by OS directly)
 * - Child processes
 */

// You can increase thread pool size:
process.env.UV_THREADPOOL_SIZE = 8;  // Must be set before anything runs
```

---

**🎉 Part 1 Complete: Node.js & Express.js (Fully Extended with Theory)**

**Topics Covered:**
- Node.js Fundamentals & Event Loop
- V8 Engine & Streams
- Express.js Architecture & Middleware
- Routing & Controllers
- JWT & OAuth Authentication
- Error Handling Patterns
- API Design Best Practices
- Security Deep Dive (OWASP, XSS, SQL Injection, CSRF)
- Input Validation & Sanitization
- Rate Limiting & CORS
- Testing with Jest & Supertest
- File Uploads (Local & S3)
- WebSockets & Socket.io
- Performance Optimization
- GraphQL with Apollo Server
- DataLoader for N+1 Prevention
- GraphQL Subscriptions
- Multi-Factor Authentication (MFA)
- OAuth 2.0 Providers (Google, GitHub)
- Secure Session Management
- Structured Logging with Winston
- Application Metrics (Prometheus)
- API Versioning Strategies
- Process Management & Clustering
- Graceful Shutdown
- Debugging Techniques
- Microservices Patterns
- API Gateway Pattern
- Health Monitoring & Readiness
- HTTP Protocol Deep Dive (Theory)
- Asynchronous JavaScript Explained
- REST API Design Principles
- Node.js Internals & Event Loop
- 22+ Interview Questions
- 14+ Coding Challenges

**Next: Part 2 - Database & ORM (PostgreSQL, Sequelize, Supabase)**

---

# Appendix E: Express Middleware Deep Dive

## E.1 What is Middleware?

```
MIDDLEWARE = Functions that run between the request and response

Think of it like an assembly line:
Request → [Middleware 1] → [Middleware 2] → [Route Handler] → Response

Each middleware can:
1. Execute code
2. Modify request/response
3. End the request-response cycle
4. Call the next middleware in the stack

ANALOGY: Airport Security
1. Show your ticket (Authentication)
2. Security screening (Validation)
3. Passport check (Authorization)
4. Go to gate (Route Handler)

Each step can stop you or let you pass to the next!
```

## E.2 Middleware Execution Flow

```javascript
/*
 * MIDDLEWARE ORDER MATTERS!
 * 
 * They execute in the order they are defined.
 * Think of it like a waterfall - each one flows into the next.
 */

const express = require('express');
const app = express();

// 1. LOGGING MIDDLEWARE - Runs on EVERY request
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  next();  // MUST call next() to continue to next middleware
});

// 2. BODY PARSING - Parses JSON body
app.use(express.json());

// 3. AUTHENTICATION - Checks if user is logged in
app.use((req, res, next) => {
  const token = req.headers.authorization;
  if (token) {
    req.user = verifyToken(token);  // Attach user to request
  }
  next();  // Continue even if not logged in
});

// 4. ROUTE HANDLERS
app.get('/public', (req, res) => {
  res.json({ message: 'Anyone can see this' });
});

app.get('/private', requireAuth, (req, res) => {
  res.json({ message: `Hello ${req.user.name}` });
});

// 5. ERROR HANDLING MIDDLEWARE - Catches errors (4 parameters!)
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});

/*
 * REQUEST FLOW VISUALIZATION:
 * 
 * Request: GET /private
 *     │
 *     ▼
 * ┌─────────────┐
 * │ Log Request │ ← "2024-01-15 GET /private"
 * └──────┬──────┘
 *        │ next()
 *        ▼
 * ┌─────────────┐
 * │ Parse JSON  │ ← Parses request.body
 * └──────┬──────┘
 *        │ next()
 *        ▼
 * ┌─────────────┐
 * │ Check Auth  │ ← Verifies JWT token
 * └──────┬──────┘
 *        │ next()
 *        ▼
 * ┌─────────────┐
 * │ requireAuth │ ← Route-specific middleware
 * └──────┬──────┘
 *        │ next()
 *        ▼
 * ┌─────────────┐
 * │Route Handler│ ← Returns response
 * └─────────────┘
 */
```

## E.3 Common Middleware Patterns

```javascript
// AUTHENTICATION MIDDLEWARE
const requireAuth = (req, res, next) => {
  if (!req.user) {
    return res.status(401).json({ error: 'Please login first' });
  }
  next();
};

// AUTHORIZATION MIDDLEWARE
const requireRole = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Access denied' });
    }
    next();
  };
};

// Usage
app.delete('/users/:id', requireAuth, requireRole('admin'), deleteUser);

// VALIDATION MIDDLEWARE
const validateUser = (req, res, next) => {
  const { email, password } = req.body;
  const errors = [];
  
  if (!email || !email.includes('@')) {
    errors.push('Valid email is required');
  }
  if (!password || password.length < 8) {
    errors.push('Password must be at least 8 characters');
  }
  
  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }
  
  next();
};

app.post('/register', validateUser, registerUser);

// RATE LIMITING MIDDLEWARE
const rateLimit = (maxRequests, windowMs) => {
  const requests = new Map();
  
  return (req, res, next) => {
    const ip = req.ip;
    const now = Date.now();
    
    // Clean old entries
    for (const [key, data] of requests) {
      if (now - data.startTime > windowMs) {
        requests.delete(key);
      }
    }
    
    if (!requests.has(ip)) {
      requests.set(ip, { count: 1, startTime: now });
    } else {
      requests.get(ip).count++;
    }
    
    if (requests.get(ip).count > maxRequests) {
      return res.status(429).json({ error: 'Too many requests' });
    }
    
    next();
  };
};

app.use('/api', rateLimit(100, 60000));  // 100 requests per minute
```

---

# Appendix F: Authentication Patterns Explained

## F.1 Session vs Token Authentication

```
SESSION-BASED AUTHENTICATION
================================
Server remembers you (stateful)

1. User logs in with email/password
2. Server creates a SESSION and stores it
3. Server sends back a SESSION ID cookie
4. Browser sends cookie with every request
5. Server looks up session to identify user

         ┌──────────────────────────────────────┐
         │              SERVER                   │
         │  ┌───────────────────────────────┐   │
         │  │     SESSION STORE              │   │
         │  │  session123 → { userId: 42 }   │   │
         │  │  session456 → { userId: 17 }   │   │
         │  └───────────────────────────────┘   │
         └──────────────────────────────────────┘
                         ▲
                         │ Session lookup
                         │
         ┌───────────────┴───────────────┐
         │           BROWSER              │
         │  Cookie: sessionId=session123  │
         └───────────────────────────────┘

PROS:
✓ Easy revocation (delete session)
✓ Server has full control
✓ Built-in cookie security options

CONS:
✗ Stateful (server must store sessions)
✗ Hard to scale (session sharing across servers)
✗ CSRF protection needed


TOKEN-BASED AUTHENTICATION (JWT)
================================
Client remembers you (stateless)

1. User logs in with email/password
2. Server creates a signed TOKEN
3. Server sends token to client
4. Client stores token and sends it with requests
5. Server VERIFIES token signature (no lookup needed!)

         ┌──────────────────────────────────────┐
         │              SERVER                   │
         │                                       │
         │         Just verify signature!        │
         │         No storage needed!            │
         │                                       │
         └──────────────────────────────────────┘
                         ▲
                         │ Verify JWT signature
                         │
         ┌───────────────┴───────────────┐
         │           BROWSER              │
         │  Authorization: Bearer eyJhb...│
         │                                │
         │  JWT contains:                 │
         │  { userId: 42, role: "user" }  │
         └───────────────────────────────┘

PROS:
✓ Stateless (no server storage)
✓ Easy to scale
✓ Can include user data in token
✓ Works across different domains

CONS:
✗ Hard to revoke (must wait for expiry)
✗ Token size increases with data
✗ Need secure storage on client
```

## F.2 JWT Structure Explained

```javascript
/*
 * JWT = JSON Web Token
 * 
 * Format: HEADER.PAYLOAD.SIGNATURE
 * 
 * Example:
 * eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
 * eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4ifQ.
 * SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
 */

const JWT_STRUCTURE = {
  
  // HEADER - Algorithm and token type
  header: {
    "alg": "HS256",  // Signing algorithm
    "typ": "JWT"     // Token type
  },
  // Encoded: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
  
  // PAYLOAD - The actual data (claims)
  payload: {
    // Standard claims
    "sub": "12345",      // Subject (user ID)
    "iat": 1516239022,   // Issued at (timestamp)
    "exp": 1516242622,   // Expiration time
    
    // Custom claims (your data)
    "name": "John Doe",
    "role": "admin",
    "email": "john@example.com"
  },
  // Encoded: eyJzdWIiOiIxMjM0NSIsIm5hbWUiOiJKb2huIn0
  
  // SIGNATURE - Ensures token hasn't been tampered with
  // Created by: HMACSHA256(header + "." + payload, SECRET_KEY)
  // Signature: SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
};

// Creating a JWT in Node.js
const jwt = require('jsonwebtoken');

const token = jwt.sign(
  { userId: 123, role: 'admin' },  // Payload
  'your-secret-key',               // Secret
  { expiresIn: '1h' }              // Options
);

// Verifying a JWT
try {
  const decoded = jwt.verify(token, 'your-secret-key');
  console.log(decoded);  // { userId: 123, role: 'admin', iat: ..., exp: ... }
} catch (error) {
  if (error.name === 'TokenExpiredError') {
    console.log('Token has expired');
  } else if (error.name === 'JsonWebTokenError') {
    console.log('Invalid token');
  }
}
```

---

# Appendix G: Error Handling Best Practices

## G.1 Types of Errors

```javascript
const ERROR_TYPES = {
  
  OperationalErrors: {
    description: "Expected errors that can happen during normal operation",
    examples: [
      "User not found",
      "Invalid input",
      "Database connection timeout",
      "API rate limit exceeded",
    ],
    handling: "Handle gracefully, return appropriate error response",
  },
  
  ProgrammerErrors: {
    description: "Bugs in code that should be fixed",
    examples: [
      "TypeError: Cannot read property of undefined",
      "Calling function with wrong arguments",
      "Memory leaks",
    ],
    handling: "Log, alert developers, restart if severe",
  },
};

// OPERATIONAL ERROR CLASS
class AppError extends Error {
  constructor(message, statusCode = 500, code = 'INTERNAL_ERROR') {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;
    
    Error.captureStackTrace(this, this.constructor);
  }
}

// SPECIFIC ERROR TYPES
class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, 404, 'NOT_FOUND');
  }
}

class ValidationError extends AppError {
  constructor(message) {
    super(message, 400, 'VALIDATION_ERROR');
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Authentication required') {
    super(message, 401, 'UNAUTHORIZED');
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Access denied') {
    super(message, 403, 'FORBIDDEN');
  }
}

// USAGE
async function getUser(id) {
  const user = await db.users.findById(id);
  if (!user) {
    throw new NotFoundError('User');
  }
  return user;
}
```

## G.2 Express Error Handling

```javascript
// ASYNC WRAPPER - Catches async errors automatically
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

// Usage
app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await getUser(req.params.id);
  res.json(user);
}));

// GLOBAL ERROR HANDLER (4 parameters!)
app.use((err, req, res, next) => {
  // Log error
  console.error({
    error: err.message,
    stack: err.stack,
    url: req.url,
    method: req.method,
    body: req.body,
    user: req.user?.id,
  });
  
  // Handle operational errors
  if (err.isOperational) {
    return res.status(err.statusCode).json({
      status: 'error',
      code: err.code,
      message: err.message,
    });
  }
  
  // Programmer errors - don't leak details
  console.error('PROGRAMMER ERROR:', err);
  
  res.status(500).json({
    status: 'error',
    code: 'INTERNAL_ERROR',
    message: 'Something went wrong',
  });
});

// NOT FOUND HANDLER (for undefined routes)
app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    code: 'NOT_FOUND',
    message: `Cannot ${req.method} ${req.url}`,
  });
});
```

---

# Appendix H: Performance Optimization Checklist

## H.1 Common Performance Issues

```javascript
const PERFORMANCE_ISSUES = {
  
  N_Plus_1_Query: {
    problem: "Fetching related data one by one in a loop",
    bad: `
      // 1 query for users + N queries for posts
      const users = await User.findAll();
      for (const user of users) {
        const posts = await Post.findAll({ where: { userId: user.id } });
      }
    `,
    good: `
      // 1 query with JOIN
      const users = await User.findAll({
        include: [{ model: Post }]
      });
    `,
  },
  
  Missing_Indexes: {
    problem: "Database scanning every row instead of using index",
    solution: "Add indexes on frequently queried columns",
    check: `
      EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';
      -- Look for "Seq Scan" (bad) vs "Index Scan" (good)
    `,
  },
  
  Sync_In_Async: {
    problem: "Blocking the event loop with synchronous operations",
    bad: `
      const data = fs.readFileSync('large-file.txt');  // BLOCKS!
    `,
    good: `
      const data = await fs.promises.readFile('large-file.txt');
    `,
  },
  
  Memory_Leaks: {
    problem: "Keeping references to objects that should be garbage collected",
    common_causes: [
      "Global variables growing indefinitely",
      "Event listeners not removed",
      "Closures holding references",
    ],
  },
  
  No_Caching: {
    problem: "Re-computing or re-fetching data that doesn't change",
    solution: "Add caching at appropriate levels",
    levels: [
      "In-memory (for single server)",
      "Redis (for distributed)",
      "CDN (for static assets)",
    ],
  },
};
```

## H.2 Optimization Techniques

```javascript
// 1. COMPRESSION - Reduce response size
const compression = require('compression');
app.use(compression());

// 2. CACHING - Don't recompute
const cache = new Map();

async function getUserWithCache(id) {
  const cacheKey = `user:${id}`;
  
  if (cache.has(cacheKey)) {
    return cache.get(cacheKey);
  }
  
  const user = await db.users.findById(id);
  cache.set(cacheKey, user);
  
  // Auto-expire after 5 minutes
  setTimeout(() => cache.delete(cacheKey), 5 * 60 * 1000);
  
  return user;
}

// 3. PAGINATION - Don't fetch everything at once
app.get('/users', async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 20;
  const offset = (page - 1) * limit;
  
  const { rows, count } = await User.findAndCountAll({
    limit,
    offset,
    order: [['createdAt', 'DESC']],
  });
  
  res.json({
    data: rows,
    pagination: {
      total: count,
      page,
      pages: Math.ceil(count / limit),
    },
  });
});

// 4. STREAMING - For large data
app.get('/export/users', async (req, res) => {
  res.setHeader('Content-Type', 'application/json');
  res.write('[\n');
  
  const stream = User.stream();
  let first = true;
  
  for await (const user of stream) {
    if (!first) res.write(',\n');
    res.write(JSON.stringify(user));
    first = false;
  }
  
  res.write('\n]');
  res.end();
});

// 5. CONNECTION POOLING - Reuse database connections
const { Pool } = require('pg');
const pool = new Pool({
  max: 20,  // Maximum connections in pool
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

---

**🎉 Part 1 Complete: Node.js & Express.js (Comprehensive Edition)**

**Total Topics Covered:**
- Node.js Fundamentals & Event Loop Theory
- V8 Engine & Streams
- Express.js Architecture & Middleware Deep Dive
- Routing & Controllers
- JWT & OAuth Authentication Patterns
- Session vs Token Auth Comparison
- Error Handling Best Practices
- Custom Error Classes
- API Design Best Practices
- Security Deep Dive (OWASP, XSS, SQL Injection, CSRF)
- Input Validation & Sanitization
- Rate Limiting & CORS
- Testing with Jest & Supertest
- File Uploads (Local & S3)
- WebSockets & Socket.io
- Performance Optimization Techniques
- GraphQL with Apollo Server
- DataLoader for N+1 Prevention
- GraphQL Subscriptions
- Multi-Factor Authentication (MFA)
- OAuth 2.0 Providers (Google, GitHub)
- Secure Session Management
- Structured Logging with Winston
- Application Metrics (Prometheus)
- API Versioning Strategies
- Process Management & Clustering
- Graceful Shutdown
- Debugging Techniques
- Microservices Patterns
- API Gateway Pattern
- Health Monitoring & Readiness
- HTTP Protocol Theory
- Asynchronous JavaScript Explained
- REST API Design Principles
- Node.js Internals
- Middleware Execution Flow
- Performance Optimization Checklist
- 25+ Interview Questions
- 16+ Coding Challenges

**Next: Part 2 - Database & ORM (PostgreSQL, Sequelize, Supabase)**


