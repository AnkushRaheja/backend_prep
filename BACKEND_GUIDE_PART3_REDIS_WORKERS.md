# Part 3: Redis, Caching & Background Jobs Guide

## Table of Contents
1. [Redis Fundamentals](#1-redis-fundamentals)
2. [Data Structures](#2-data-structures)
3. [Caching Strategies](#3-caching-strategies)
4. [Session Management](#4-session-management)
5. [Pub/Sub Messaging](#5-pubsub-messaging)
6. [BullMQ Job Queues](#6-bullmq-job-queues)
7. [Worker Implementation](#7-worker-implementation)
8. [Socket.io Real-time](#8-socketio-real-time)
9. [Scaling Patterns](#9-scaling-patterns)
10. [Interview Questions](#10-interview-questions)
11. [Coding Challenges](#11-coding-challenges)

---

# 🎓 Core Concepts Explained Simply

Before diving into Redis and job queues, let's understand these concepts in simple, easy-to-understand terms.

---

## 🚀 What is Redis? (The Simple Explanation)

**Think of Redis as a super-fast sticky notes board.**

Your regular database (PostgreSQL, MySQL) is like a **filing cabinet**:
- Very organized and reliable
- Can store massive amounts of data
- But takes time to open drawers and find files

Redis is like a **whiteboard with sticky notes**:
- Instant access - just look at the board!
- Limited space (everything must fit in memory)
- Notes might fall off if not careful (data can be lost on restart)

### Why is Redis So Fast?

```
Traditional Database (PostgreSQL):
Request → Network → Parse SQL → Find on Disk → Read from SSD → Return
         ~0.1ms    ~0.1ms     ~1-10ms        ~0.01-1ms
                           Total: 1-15ms per query

Redis:
Request → Network → Find in Memory → Return
         ~0.1ms    ~0.001ms (microseconds!)
              Total: ~0.1ms per query

Redis is 10-100x faster for simple lookups!
```

### The Key Insight:
- Redis stores EVERYTHING in RAM (computer's memory)
- RAM is ~100,000x faster than SSD storage
- Trade-off: RAM is expensive and limited (usually 64GB-256GB)

---

## 💾 Understanding Caching (The Core Concept)

### What is Caching?

**Caching** is like keeping frequently used items on your desk instead of in the filing cabinet.

```
WITHOUT Caching:
User 1 requests "popular product" → Query database → 50ms
User 2 requests "popular product" → Query database → 50ms
User 3 requests "popular product" → Query database → 50ms
...
1000 users → 1000 database queries → 50 seconds total!

WITH Caching:
User 1 requests "popular product" → Query database → Store in cache → 50ms
User 2 requests "popular product" → Get from cache → 1ms
User 3 requests "popular product" → Get from cache → 1ms
...
1000 users → 1 database query + 999 cache hits → ~1 second total!
```

### The Cache Pattern (Pseudocode):

```javascript
async function getProduct(id) {
  // 1. Check if data is in cache
  const cached = await cache.get(`product:${id}`);
  
  if (cached) {
    // 2a. Cache HIT - Return immediately!
    return JSON.parse(cached);
  }
  
  // 2b. Cache MISS - Get from database
  const product = await database.findProduct(id);
  
  // 3. Store in cache for next time (expires in 5 minutes)
  await cache.set(`product:${id}`, JSON.stringify(product), 'EX', 300);
  
  return product;
}
```

### Cache Terminology:

| Term | Meaning |
|------|---------|
| **Cache Hit** | Data found in cache (fast!) |
| **Cache Miss** | Data not in cache, must query database |
| **TTL (Time To Live)** | How long data stays in cache before expiring |
| **Eviction** | Removing old data when cache is full |
| **Invalidation** | Manually removing data when it becomes outdated |

---

## 🔑 Redis Data Structures (More Than Key-Value)

### Redis isn't just a simple key-value store - it has specialized data structures:

**1. Strings** (Simple values)
```
SET user:123:name "John"
GET user:123:name → "John"

Use for: Simple caching, counters, flags
```

**2. Hashes** (Like objects/dictionaries)
```
HSET user:123 name "John" email "john@email.com" age 25
HGET user:123 name → "John"
HGETALL user:123 → {name: "John", email: "john@email.com", age: 25}

Use for: Storing objects, user profiles, configs
```

**3. Lists** (Ordered collections)
```
LPUSH notifications:123 "New message"
LPUSH notifications:123 "Friend request"
LRANGE notifications:123 0 9 → ["Friend request", "New message"]

Use for: Recent activity, message queues, timelines
```

**4. Sets** (Unique, unordered collections)
```
SADD user:123:friends 456 789 101
SMEMBERS user:123:friends → [456, 789, 101]
SISMEMBER user:123:friends 456 → true

Use for: Tags, unique visitors, social connections
```

**5. Sorted Sets** (Unique with scores)
```
ZADD leaderboard 100 "player1" 200 "player2" 150 "player3"
ZREVRANGE leaderboard 0 2 → ["player2", "player3", "player1"]

Use for: Leaderboards, priority queues, time-based data
```

### Visual Comparison:

```
String:     key → value
            "user:123:name" → "John"

Hash:       key → {field: value, field: value}
            "user:123" → {name: "John", age: 25}

List:       key → [value, value, value]
            "recent:posts" → ["post3", "post2", "post1"]

Set:        key → {value, value, value} (no duplicates)
            "tags:post1" → {"tech", "news", "startup"}

Sorted Set: key → {value: score, value: score}
            "leaderboard" → {player1: 100, player2: 200}
```

---

## 📨 What is Pub/Sub? (Publish/Subscribe)

### The Concept:

**Pub/Sub** is like a radio broadcast system.

- **Publishers** (radio stations) send messages on specific **channels**
- **Subscribers** (listeners) tune into channels they care about
- Publishers don't know who's listening
- Subscribers don't know who's publishing

### Visual Explanation:

```
                    Channel: "news"
Publisher(s)    ─────────────────────►    Subscribers
                        │
User Service    "user created"    ────►   Email Service (sends welcome email)
                        │           ────►   Analytics Service (tracks signup)
                        │           ────►   Notification Service (alerts admin)
```

### Real-World Use Cases:

1. **Real-time notifications**: User comments → All viewers see it instantly
2. **Chat applications**: Message sent → All participants receive it
3. **Microservices communication**: Service A tells Service B something happened
4. **Live updates**: Stock price changes → All dashboards update

### Simple Code Example:

```javascript
// PUBLISHER (sends messages)
redis.publish('user:signup', JSON.stringify({
  userId: 123,
  email: 'new@user.com',
  timestamp: Date.now()
}));

// SUBSCRIBER (receives messages)
redis.subscribe('user:signup');
redis.on('message', (channel, message) => {
  if (channel === 'user:signup') {
    const data = JSON.parse(message);
    console.log(`New user signed up: ${data.email}`);
    // Send welcome email, update analytics, etc.
  }
});
```

### Important: Pub/Sub is Fire-and-Forget!

If no subscribers are listening when a message is published, **the message is lost forever**.

For guaranteed delivery, use a **message queue** instead (like BullMQ, RabbitMQ).

---

## 🔄 What are Background Jobs? (The Simple Explanation)

### The Problem:

Some tasks take a long time:
- Sending 1000 emails
- Generating a PDF report
- Processing a video upload
- Resizing images

If you do these during a web request, the user waits forever!

```
WITHOUT Background Jobs:
User clicks "Export Report" → Server generates PDF (30 seconds) → User waits...
😤 User is frustrated, might refresh and trigger multiple requests!

WITH Background Jobs:
User clicks "Export Report" → Server: "OK, I'll work on it" → Respond immediately
Server works on PDF in background → Notify user when done
😊 User can continue browsing!
```

### The Architecture:

```
                     ┌─────────────────┐
User Request ──────►│   Web Server    │
                     │ (Express/Fastify)│
                     └───────┬─────────┘
                             │ "Add job to queue"
                             ▼
                     ┌─────────────────┐
                     │   Job Queue     │
                     │   (Redis/BullMQ)│
                     └───────┬─────────┘
                             │ "Pick up jobs"
                             ▼
                     ┌─────────────────┐
                     │    Worker(s)    │
                     │ (Separate process)│
                     └─────────────────┘
                             │
                             ▼
                     Execute the actual work
                     (send emails, generate PDF, etc.)
```

### Key Concepts:

| Term | Meaning |
|------|---------|
| **Job** | A unit of work to be done (e.g., "send email to user 123") |
| **Queue** | A waiting line of jobs |
| **Worker** | A process that picks up and executes jobs |
| **Producer** | Code that adds jobs to the queue |
| **Consumer** | Worker that processes jobs from the queue |

---

## 🏃 Why BullMQ? (Job Queue Library)

### BullMQ Features:

1. **Reliability**: Jobs persist in Redis, survive crashes
2. **Retries**: Failed jobs automatically retry
3. **Concurrency**: Multiple workers process jobs in parallel
4. **Priority**: Important jobs can skip the line
5. **Scheduling**: Jobs can run at specific times
6. **Rate Limiting**: Control how fast jobs are processed

### Simple Example:

```javascript
// PRODUCER (your web server)
import { Queue } from 'bullmq';
const emailQueue = new Queue('emails');

// When user signs up...
app.post('/signup', async (req, res) => {
  // 1. Create user in database
  const user = await createUser(req.body);
  
  // 2. Add email job to queue (don't wait for it!)
  await emailQueue.add('welcome-email', {
    userId: user.id,
    email: user.email
  });
  
  // 3. Respond immediately!
  res.json({ success: true, message: 'Account created!' });
});

// WORKER (separate process)
import { Worker } from 'bullmq';

const worker = new Worker('emails', async (job) => {
  // This runs in the background
  await sendWelcomeEmail(job.data.email);
  console.log(`Sent welcome email to ${job.data.email}`);
});
```

---

## 🌐 Real-Time Communication (WebSockets & Socket.io)

### The Problem with HTTP:

HTTP is **request-response only**:
```
Client: "Any new messages?"  → Server: "No"
(1 second later)
Client: "Any new messages?"  → Server: "No"
(1 second later)
Client: "Any new messages?"  → Server: "Yes, here's one"
```

This is called **polling** - wasteful and slow!

### WebSockets: A Persistent Connection

```
Client: "Let me connect and stay connected"
Server: "OK, connection open"

... time passes ...

Server: "Hey, you got a new message!" (server initiates!)
Server: "Hey, another one!"
Client: "I want to send this" (client can also initiate)
```

### Socket.io: WebSockets Made Easy

Socket.io adds:
- Automatic reconnection
- Fallback to polling if WebSockets fail
- Rooms and namespaces
- Easy-to-use event system

```javascript
// SERVER
io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  // Join a room (like a chat room)
  socket.join('room:123');
  
  // Receive message from client
  socket.on('chat:message', (message) => {
    // Broadcast to everyone else in the room
    socket.to('room:123').emit('chat:message', message);
  });
});

// CLIENT
const socket = io('http://localhost:3000');

socket.on('connect', () => {
  console.log('Connected to server!');
});

socket.on('chat:message', (message) => {
  // Received a message from someone!
  displayMessage(message);
});

// Send a message
socket.emit('chat:message', { text: 'Hello everyone!' });
```

---

## ⚡ Rate Limiting (Protecting Your Server)

### The Problem:

Without rate limiting, a single user (or attacker) could:
- Make 1000 requests per second
- Crash your server
- Use up all your API quota
- Affect other users

### The Solution:

**Rate limiting** = "You can only make X requests per Y seconds"

### Common Strategies:

**1. Fixed Window**
```
Rule: Max 100 requests per minute

Minute 1: User makes 99 requests → OK
Minute 1: User makes 1 more → OK (100 total)
Minute 1: User makes 1 more → BLOCKED (101 > 100)
Minute 2: Counter resets → User can make 100 more
```

**2. Sliding Window**
```
Rule: Max 100 requests per 60 seconds (rolling)

12:00:00 - User makes 50 requests
12:00:30 - User makes 50 requests (100 total in last 60s)
12:00:45 - User tries again → BLOCKED
12:01:00 - First 50 "expire" → User can make 50 more
```

**3. Token Bucket**
```
Imagine a bucket that fills with tokens over time:
- Bucket capacity: 100 tokens
- Refill rate: 10 tokens per second
- Each request costs 1 token

User makes 100 requests instantly → Bucket empty
User waits 1 second → 10 tokens refill
User makes 10 requests → OK, but bucket empty again
```

### Simple Redis Rate Limiter:

```javascript
async function isRateLimited(userId, limit = 100, window = 60) {
  const key = `ratelimit:${userId}`;
  
  // Increment counter
  const current = await redis.incr(key);
  
  // Set expiry on first request
  if (current === 1) {
    await redis.expire(key, window);
  }
  
  // Check if over limit
  if (current > limit) {
    return true;  // Rate limited!
  }
  
  return false;  // OK to proceed
}

// Usage in Express
app.use(async (req, res, next) => {
  const userId = req.user?.id || req.ip;
  
  if (await isRateLimited(userId)) {
    return res.status(429).json({ 
      error: 'Too many requests. Please slow down!' 
    });
  }
  
  next();
});
```

---

## 🔒 Session Management (Keeping Users Logged In)

### The Problem:

HTTP is **stateless** - each request is independent.

How does the server know you're still logged in after you close the tab?

### The Solution: Sessions

```
1. User logs in with email/password
2. Server creates a session: { id: "abc123", userId: 42, createdAt: ... }
3. Server stores session in Redis: SET session:abc123 {userId: 42}
4. Server sends session ID to browser (usually in a cookie)
5. Browser includes cookie in every request
6. Server looks up session in Redis → Knows who the user is!
```

### Why Store Sessions in Redis?

**Without Redis (In-Memory Sessions):**
```
Server 1: Has session for User A
Server 2: Has session for User B

User A's request goes to Server 2 → "Who are you?" (session not found!)
```

**With Redis (Centralized Sessions):**
```
Server 1 ─┐
          ├──► Redis (all sessions stored here)
Server 2 ─┘

User A's request goes to Server 2 → Checks Redis → Finds session! ✓
```

Redis enables **horizontal scaling** - add more servers without session issues!

---

Now let's dive into the detailed technical content with code examples!

---

# 1. Redis Fundamentals



## 1.1 What is Redis?

```javascript
// Redis = Remote Dictionary Server
// In-memory data structure store

const REDIS_FEATURES = {
  type: 'In-memory key-value store',
  speed: 'Sub-millisecond latency',
  persistence: 'Optional (RDB snapshots, AOF logging)',
  dataStructures: ['Strings', 'Lists', 'Sets', 'Sorted Sets', 'Hashes', 'Streams'],
  
  useCases: [
    'Caching',
    'Session storage',
    'Rate limiting',
    'Real-time leaderboards',
    'Pub/Sub messaging',
    'Job queues',
    'Geospatial indexing',
  ],
};
```

## 1.2 Connection Setup

```javascript
// Using ioredis (recommended)
import Redis from 'ioredis';

// Basic connection
const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: process.env.REDIS_PORT || 6379,
  password: process.env.REDIS_PASSWORD,
  db: 0,
  retryDelayOnFailover: 100,
  maxRetriesPerRequest: 3,
});

// Connection with URL (for cloud Redis like Upstash)
const redis = new Redis(process.env.REDIS_URL);

// Connection events
redis.on('connect', () => console.log('Redis connected'));
redis.on('error', (err) => console.error('Redis error:', err));
redis.on('ready', () => console.log('Redis ready'));

// Graceful shutdown
process.on('SIGTERM', async () => {
  await redis.quit();
  process.exit(0);
});
```

---

# 2. Data Structures

## 2.1 Strings

```javascript
// SET and GET
await redis.set('user:1:name', 'John Doe');
const name = await redis.get('user:1:name'); // 'John Doe'

// With expiration
await redis.set('session:abc123', 'user_data', 'EX', 3600); // 1 hour
await redis.setex('temp:key', 60, 'value'); // 60 seconds

// Only set if not exists
await redis.setnx('lock:resource', '1'); // Returns 1 if set, 0 if exists

// Increment/Decrement
await redis.set('counter', '0');
await redis.incr('counter');      // 1
await redis.incrby('counter', 5); // 6
await redis.decr('counter');      // 5

// Multiple operations
await redis.mset('key1', 'val1', 'key2', 'val2');
const values = await redis.mget('key1', 'key2'); // ['val1', 'val2']

// Check TTL
const ttl = await redis.ttl('session:abc123'); // Seconds remaining
```

## 2.2 Hashes

```javascript
// Store objects
await redis.hset('user:1', {
  name: 'John Doe',
  email: 'john@example.com',
  role: 'admin',
});

// Get single field
const email = await redis.hget('user:1', 'email');

// Get all fields
const user = await redis.hgetall('user:1');
// { name: 'John Doe', email: 'john@example.com', role: 'admin' }

// Get specific fields
const fields = await redis.hmget('user:1', 'name', 'email');

// Increment hash field
await redis.hincrby('user:1', 'loginCount', 1);

// Check field exists
const exists = await redis.hexists('user:1', 'email'); // 1 or 0

// Delete field
await redis.hdel('user:1', 'tempField');
```

## 2.3 Lists

```javascript
// Push to list
await redis.lpush('queue:tasks', 'task1'); // Left push
await redis.rpush('queue:tasks', 'task2'); // Right push

// Pop from list
const task = await redis.lpop('queue:tasks'); // Left pop
const task = await redis.rpop('queue:tasks'); // Right pop

// Blocking pop (for job queues)
const [key, value] = await redis.blpop('queue:tasks', 5); // 5 second timeout

// Get range
const items = await redis.lrange('queue:tasks', 0, -1); // All items
const items = await redis.lrange('queue:tasks', 0, 9);  // First 10

// Get length
const length = await redis.llen('queue:tasks');

// Trim (keep only range)
await redis.ltrim('notifications', 0, 99); // Keep last 100
```

## 2.4 Sets

```javascript
// Add to set (unique values)
await redis.sadd('users:online', 'user1', 'user2', 'user3');

// Remove from set
await redis.srem('users:online', 'user1');

// Check membership
const isMember = await redis.sismember('users:online', 'user2'); // 1 or 0

// Get all members
const members = await redis.smembers('users:online');

// Set operations
await redis.sadd('group:a', 'user1', 'user2', 'user3');
await redis.sadd('group:b', 'user2', 'user3', 'user4');

const intersection = await redis.sinter('group:a', 'group:b'); // ['user2', 'user3']
const union = await redis.sunion('group:a', 'group:b');         // All users
const diff = await redis.sdiff('group:a', 'group:b');           // ['user1']

// Random member
const random = await redis.srandmember('users:online');
```

## 2.5 Sorted Sets

```javascript
// Add with scores (for rankings, leaderboards)
await redis.zadd('leaderboard', 100, 'player1', 200, 'player2', 150, 'player3');

// Get by rank (lowest to highest)
const top3 = await redis.zrange('leaderboard', 0, 2);

// Get by rank (highest to lowest)
const top3 = await redis.zrevrange('leaderboard', 0, 2);

// Get with scores
const topWithScores = await redis.zrevrange('leaderboard', 0, 2, 'WITHSCORES');
// ['player2', '200', 'player3', '150', 'player1', '100']

// Get score
const score = await redis.zscore('leaderboard', 'player1'); // '100'

// Get rank
const rank = await redis.zrevrank('leaderboard', 'player1'); // 2 (0-indexed)

// Increment score
await redis.zincrby('leaderboard', 50, 'player1'); // Now 150

// Range by score
const players = await redis.zrangebyscore('leaderboard', 100, 200);
```

---

# 3. Caching Strategies

## 3.1 Cache-Aside Pattern

```javascript
// Most common pattern: Application manages cache

async function getUserById(userId) {
  const cacheKey = `user:${userId}`;
  
  // 1. Check cache first
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // 2. Cache miss - fetch from database
  const user = await User.findByPk(userId);
  
  if (user) {
    // 3. Store in cache with TTL
    await redis.setex(cacheKey, 3600, JSON.stringify(user));
  }
  
  return user;
}

// Invalidate on update
async function updateUser(userId, data) {
  await User.update(data, { where: { id: userId } });
  await redis.del(`user:${userId}`); // Invalidate cache
}
```

## 3.2 Write-Through Pattern

```javascript
// Write to cache AND database simultaneously

async function createPost(data) {
  const post = await Post.create(data);
  
  // Write to cache immediately
  await redis.setex(
    `post:${post.id}`,
    3600,
    JSON.stringify(post)
  );
  
  return post;
}
```

## 3.3 Cache Middleware

```javascript
// Express middleware for route caching

const cacheMiddleware = (ttl = 60) => {
  return async (req, res, next) => {
    // Skip for non-GET requests
    if (req.method !== 'GET') return next();
    
    const cacheKey = `api:${req.originalUrl}`;
    
    try {
      const cached = await redis.get(cacheKey);
      
      if (cached) {
        return res.json(JSON.parse(cached));
      }
      
      // Override res.json to cache the response
      const originalJson = res.json.bind(res);
      res.json = (body) => {
        redis.setex(cacheKey, ttl, JSON.stringify(body)).catch(console.error);
        return originalJson(body);
      };
      
      next();
    } catch (error) {
      next(); // Proceed without cache on error
    }
  };
};

// Usage
app.get('/api/posts', cacheMiddleware(300), getPosts);
```

## 3.4 Cache Invalidation

```javascript
// Pattern-based invalidation
async function invalidateUserCache(userId) {
  // Delete specific keys
  await redis.del(`user:${userId}`);
  await redis.del(`user:${userId}:posts`);
  
  // Delete by pattern (use with caution - slow)
  const keys = await redis.keys(`user:${userId}:*`);
  if (keys.length > 0) {
    await redis.del(...keys);
  }
}

// Using SCAN for large datasets (production-safe)
async function deleteByPattern(pattern) {
  let cursor = '0';
  do {
    const [newCursor, keys] = await redis.scan(cursor, 'MATCH', pattern, 'COUNT', 100);
    cursor = newCursor;
    if (keys.length > 0) {
      await redis.del(...keys);
    }
  } while (cursor !== '0');
}
```

---

# 4. Session Management

## 4.1 Redis Session Store

```javascript
import session from 'express-session';
import RedisStore from 'connect-redis';

// Create Redis store
const redisStore = new RedisStore({
  client: redis,
  prefix: 'session:',
  ttl: 86400, // 1 day
});

// Use with Express
app.use(session({
  store: redisStore,
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 24 * 60 * 60 * 1000, // 1 day
    sameSite: 'strict',
  },
}));

// Usage in routes
app.post('/login', (req, res) => {
  req.session.userId = user.id;
  req.session.role = user.role;
  res.json({ success: true });
});

app.get('/profile', (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({ error: 'Not authenticated' });
  }
  // ...
});
```

---

# 5. Pub/Sub Messaging

## 5.1 Basic Pub/Sub

```javascript
// Publisher
const publisher = new Redis();

async function publishEvent(channel, data) {
  await publisher.publish(channel, JSON.stringify(data));
}

// Subscriber
const subscriber = new Redis();

subscriber.subscribe('notifications', 'user-events', (err, count) => {
  console.log(`Subscribed to ${count} channels`);
});

subscriber.on('message', (channel, message) => {
  const data = JSON.parse(message);
  console.log(`Received on ${channel}:`, data);
  
  switch (channel) {
    case 'notifications':
      handleNotification(data);
      break;
    case 'user-events':
      handleUserEvent(data);
      break;
  }
});

// Pattern subscribe
subscriber.psubscribe('user:*:events', (err, count) => {
  console.log(`Pattern subscribed`);
});

subscriber.on('pmessage', (pattern, channel, message) => {
  console.log(`Pattern ${pattern} matched channel ${channel}`);
});
```

## 5.2 Socket.io Bridge with Redis

```javascript
// lib/socketBridge.js - From CodeHealth-AI backend
import { createClient } from 'redis';

const SOCKET_CHANNEL = 'socket-events';

// Subscribe to Redis and forward to Socket.io
export async function subscribeToSocketEvents(io) {
  const subscriber = createClient({ url: process.env.REDIS_URL });
  await subscriber.connect();
  
  await subscriber.subscribe(SOCKET_CHANNEL, (message) => {
    const { event, room, data } = JSON.parse(message);
    
    if (room) {
      io.to(room).emit(event, data);
    } else {
      io.emit(event, data);
    }
  });
}

// Publish from worker to main server
export async function publishSocketEvent(event, data, room = null) {
  const publisher = createClient({ url: process.env.REDIS_URL });
  await publisher.connect();
  
  await publisher.publish(SOCKET_CHANNEL, JSON.stringify({
    event,
    room,
    data,
  }));
  
  await publisher.quit();
}
```

---

# 6. BullMQ Job Queues

## 6.1 Queue Setup

```javascript
// Based on CodeHealth-AI backend
import { Queue, Worker, QueueEvents } from 'bullmq';

const connection = {
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
  password: process.env.REDIS_PASSWORD,
};

// Create queue
const analysisQueue = new Queue('analysis', {
  connection,
  defaultJobOptions: {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 1000,
    },
    removeOnComplete: 100,  // Keep last 100 completed jobs
    removeOnFail: 50,       // Keep last 50 failed jobs
  },
});

// Add job to queue
async function addAnalysisJob(data) {
  const job = await analysisQueue.add('analyze-repo', {
    repositoryId: data.repoId,
    userId: data.userId,
    branch: data.branch,
  }, {
    priority: data.priority || 0,  // Lower = higher priority
    delay: 0,                       // Process immediately
    jobId: `analysis-${data.repoId}`, // Custom job ID
  });
  
  return job.id;
}

// Scheduled jobs (cron)
await analysisQueue.add('daily-cleanup', {}, {
  repeat: {
    cron: '0 0 * * *',  // Every day at midnight
  },
});
```

## 6.2 Worker Implementation

```javascript
// workers/analysis.worker.js
import { Worker } from 'bullmq';

const worker = new Worker('analysis', async (job) => {
  console.log(`Processing job ${job.id}: ${job.name}`);
  
  const { repositoryId, userId, branch } = job.data;
  
  try {
    // Update progress
    await job.updateProgress(10);
    
    // Step 1: Fetch repository
    const repo = await fetchRepository(repositoryId);
    await job.updateProgress(30);
    
    // Step 2: Run analysis
    const results = await analyzeCode(repo, branch);
    await job.updateProgress(70);
    
    // Step 3: Save results
    await saveAnalysisResults(repositoryId, results);
    await job.updateProgress(100);
    
    // Emit socket event
    await publishSocketEvent('analysis:complete', {
      repositoryId,
      status: 'completed',
      results,
    }, `user:${userId}`);
    
    return { success: true, results };
    
  } catch (error) {
    console.error(`Job ${job.id} failed:`, error);
    
    // Emit failure event
    await publishSocketEvent('analysis:failed', {
      repositoryId,
      error: error.message,
    }, `user:${userId}`);
    
    throw error; // Re-throw to trigger retry
  }
}, {
  connection,
  concurrency: 5,  // Process 5 jobs concurrently
  limiter: {
    max: 10,       // Max 10 jobs
    duration: 1000, // Per second
  },
});

// Worker events
worker.on('completed', (job, result) => {
  console.log(`Job ${job.id} completed`);
});

worker.on('failed', (job, err) => {
  console.error(`Job ${job.id} failed:`, err.message);
});

worker.on('progress', (job, progress) => {
  console.log(`Job ${job.id} progress: ${progress}%`);
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  await worker.close();
  process.exit(0);
});
```

## 6.3 Queue Events

```javascript
// Monitor queue events
const queueEvents = new QueueEvents('analysis', { connection });

queueEvents.on('waiting', ({ jobId }) => {
  console.log(`Job ${jobId} waiting`);
});

queueEvents.on('active', ({ jobId }) => {
  console.log(`Job ${jobId} active`);
});

queueEvents.on('completed', ({ jobId, returnvalue }) => {
  console.log(`Job ${jobId} completed`);
});

queueEvents.on('failed', ({ jobId, failedReason }) => {
  console.error(`Job ${jobId} failed: ${failedReason}`);
});

queueEvents.on('progress', ({ jobId, data }) => {
  console.log(`Job ${jobId} progress: ${data}%`);
});
```

---

# 7. Worker Implementation Patterns

## 7.1 Job Processing Best Practices

```javascript
// Idempotent job processing
async function processJob(job) {
  const lockKey = `lock:job:${job.id}`;
  
  // Acquire lock
  const acquired = await redis.set(lockKey, '1', 'EX', 300, 'NX');
  if (!acquired) {
    console.log(`Job ${job.id} already being processed`);
    return;
  }
  
  try {
    // Check if already completed
    const completed = await redis.get(`completed:job:${job.id}`);
    if (completed) {
      return JSON.parse(completed);
    }
    
    // Process job
    const result = await doWork(job.data);
    
    // Mark as completed
    await redis.setex(`completed:job:${job.id}`, 86400, JSON.stringify(result));
    
    return result;
  } finally {
    await redis.del(lockKey);
  }
}
```

## 7.2 Error Handling & Retries

```javascript
// Custom retry strategy
const worker = new Worker('tasks', processTask, {
  connection,
  settings: {
    backoffStrategies: {
      custom: (attemptsMade) => {
        // Exponential backoff with jitter
        const base = Math.pow(2, attemptsMade) * 1000;
        const jitter = Math.random() * 1000;
        return base + jitter;
      },
    },
  },
});

// Per-job retry configuration
await queue.add('task', data, {
  attempts: 5,
  backoff: {
    type: 'custom',
  },
});

// Handle different error types
async function processTask(job) {
  try {
    return await doWork(job.data);
  } catch (error) {
    if (error.code === 'RATE_LIMITED') {
      // Delay and retry
      throw new DelayedError('Rate limited', 60000);
    }
    if (error.code === 'NOT_FOUND') {
      // Don't retry, move to failed
      throw new UnrecoverableError('Resource not found');
    }
    throw error; // Default retry behavior
  }
}
```

---

# 8. Socket.io Real-time

## 8.1 Server Setup

```javascript
// server.js
import { Server } from 'socket.io';
import http from 'http';
import { createAdapter } from '@socket.io/redis-adapter';

const server = http.createServer(app);
const io = new Server(server, {
  cors: {
    origin: process.env.FRONTEND_URL,
    credentials: true,
  },
});

// Redis adapter for scaling
const pubClient = new Redis(process.env.REDIS_URL);
const subClient = pubClient.duplicate();
io.adapter(createAdapter(pubClient, subClient));

// Authentication middleware
io.use(async (socket, next) => {
  const token = socket.handshake.auth.token;
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    socket.userId = decoded.userId;
    next();
  } catch (error) {
    next(new Error('Authentication failed'));
  }
});

// Connection handling
io.on('connection', (socket) => {
  console.log(`User ${socket.userId} connected`);
  
  // Join user-specific room
  socket.join(`user:${socket.userId}`);
  
  // Join team rooms
  const teams = await getUserTeams(socket.userId);
  teams.forEach(team => socket.join(`team:${team.id}`));
  
  // Handle events
  socket.on('subscribe:repo', (repoId) => {
    socket.join(`repo:${repoId}`);
  });
  
  socket.on('unsubscribe:repo', (repoId) => {
    socket.leave(`repo:${repoId}`);
  });
  
  socket.on('disconnect', () => {
    console.log(`User ${socket.userId} disconnected`);
  });
});

// Emit from anywhere
export function emitToUser(userId, event, data) {
  io.to(`user:${userId}`).emit(event, data);
}

export function emitToRoom(room, event, data) {
  io.to(room).emit(event, data);
}
```

## 8.2 Client Integration

```javascript
// React client
import { io } from 'socket.io-client';

const socket = io(process.env.NEXT_PUBLIC_API_URL, {
  autoConnect: false,
  auth: {
    token: getAccessToken(),
  },
});

// Connect on auth
useEffect(() => {
  if (user) {
    socket.connect();
    
    socket.on('connect', () => {
      console.log('Socket connected');
    });
    
    socket.on('notification', (data) => {
      showNotification(data);
    });
    
    socket.on('analysis:complete', (data) => {
      updateAnalysisStatus(data);
    });
    
    return () => {
      socket.disconnect();
    };
  }
}, [user]);
```

---

# 9. Scaling Patterns

## 9.1 Redis Cluster

```javascript
import Redis from 'ioredis';

// Cluster mode
const cluster = new Redis.Cluster([
  { host: 'redis-node-1', port: 6379 },
  { host: 'redis-node-2', port: 6379 },
  { host: 'redis-node-3', port: 6379 },
], {
  redisOptions: {
    password: process.env.REDIS_PASSWORD,
  },
  scaleReads: 'slave', // Read from replicas
});
```

## 9.2 Distributed Locking

```javascript
// Distributed lock using Redlock
import Redlock from 'redlock';

const redlock = new Redlock([redis], {
  driftFactor: 0.01,
  retryCount: 10,
  retryDelay: 200,
  retryJitter: 200,
});

async function processWithLock(resourceId) {
  const lock = await redlock.acquire([`lock:${resourceId}`], 30000);
  
  try {
    // Critical section
    await doExclusiveWork(resourceId);
  } finally {
    await lock.release();
  }
}
```

---

# 10. Interview Questions

## Q1: What is Redis and when should you use it?

```javascript
const REDIS_ANSWER = {
  what: 'In-memory data structure store',
  when: [
    'Caching frequently accessed data',
    'Session storage',
    'Real-time leaderboards',
    'Rate limiting',
    'Pub/Sub messaging',
    'Job queues',
  ],
  notWhen: [
    'Primary database (data too important)',
    'Complex queries needed',
    'Data larger than RAM',
  ],
};
```

## Q2: Explain Redis persistence options

```javascript
const PERSISTENCE = {
  RDB: {
    description: 'Point-in-time snapshots',
    pros: ['Fast restarts', 'Compact files'],
    cons: ['Data loss between snapshots'],
  },
  AOF: {
    description: 'Append-only log of operations',
    pros: ['Minimal data loss', 'Human readable'],
    cons: ['Larger files', 'Slower restarts'],
  },
  hybrid: 'Use both for best reliability',
};
```

## Q3: How do you handle cache invalidation?

```javascript
// Strategies
const CACHE_INVALIDATION = {
  'TTL': 'Set expiration time on cache entries',
  'Event-based': 'Invalidate on data changes',
  'Write-through': 'Update cache when writing to DB',
  'Pattern-based': 'Delete by key pattern (use cautiously)',
};

// Example: Event-based invalidation
async function updateUser(userId, data) {
  await User.update(data, { where: { id: userId } });
  await redis.del(`user:${userId}`);          // Clear cache
  await redis.del(`user:${userId}:profile`);  // Related caches
}
```

## Q4: Explain BullMQ worker concepts

```javascript
const BULLMQ_CONCEPTS = {
  Queue: 'Stores jobs waiting to be processed',
  Worker: 'Processes jobs from the queue',
  Job: 'Unit of work with data and options',
  
  features: {
    retries: 'Automatic retry with backoff',
    concurrency: 'Process multiple jobs in parallel',
    rate_limiting: 'Control job processing rate',
    priorities: 'Process important jobs first',
    delayed: 'Schedule jobs for later',
    repeatable: 'Cron-like recurring jobs',
  },
};
```

---

# 11. Coding Challenges

## Challenge 1: Implement Rate Limiter with Redis

```javascript
class RedisRateLimiter {
  constructor(redis, windowMs, maxRequests) {
    this.redis = redis;
    this.windowMs = windowMs;
    this.maxRequests = maxRequests;
  }
  
  async isAllowed(key) {
    const now = Date.now();
    const windowStart = now - this.windowMs;
    const redisKey = `ratelimit:${key}`;
    
    // Use transaction for atomicity
    const multi = this.redis.multi();
    
    // Remove old entries
    multi.zremrangebyscore(redisKey, 0, windowStart);
    
    // Count current entries
    multi.zcard(redisKey);
    
    // Add new entry
    multi.zadd(redisKey, now, `${now}-${Math.random()}`);
    
    // Set expiry
    multi.expire(redisKey, Math.ceil(this.windowMs / 1000));
    
    const results = await multi.exec();
    const count = results[1][1];
    
    return count < this.maxRequests;
  }
}

// Middleware
const limiter = new RedisRateLimiter(redis, 60000, 100);

app.use(async (req, res, next) => {
  const allowed = await limiter.isAllowed(req.ip);
  if (!allowed) {
    return res.status(429).json({ error: 'Rate limit exceeded' });
  }
  next();
});
```

## Challenge 2: Implement Leaderboard

```javascript
class Leaderboard {
  constructor(redis, name) {
    this.redis = redis;
    this.key = `leaderboard:${name}`;
  }
  
  async addScore(userId, score) {
    await this.redis.zadd(this.key, score, userId);
  }
  
  async incrementScore(userId, amount) {
    return this.redis.zincrby(this.key, amount, userId);
  }
  
  async getTopN(n) {
    const results = await this.redis.zrevrange(this.key, 0, n - 1, 'WITHSCORES');
    
    const leaderboard = [];
    for (let i = 0; i < results.length; i += 2) {
      leaderboard.push({
        userId: results[i],
        score: parseFloat(results[i + 1]),
        rank: i / 2 + 1,
      });
    }
    return leaderboard;
  }
  
  async getRank(userId) {
    const rank = await this.redis.zrevrank(this.key, userId);
    return rank !== null ? rank + 1 : null;
  }
  
  async getScore(userId) {
    return this.redis.zscore(this.key, userId);
  }
}
```

---

# 12. Advanced Redis Patterns

## 12.1 Redis Transactions (MULTI/EXEC)

```javascript
// Redis transactions guarantee atomicity
// All commands execute together or none do

async function transferMoney(fromUser, toUser, amount) {
  const multi = redis.multi();
  
  multi.decrby(`balance:${fromUser}`, amount);
  multi.incrby(`balance:${toUser}`, amount);
  
  // All commands execute atomically
  const results = await multi.exec();
  
  return results;
}

// Watch for optimistic locking (like CAS)
async function safeIncrement(key) {
  while (true) {
    // Watch the key for changes
    await redis.watch(key);
    
    const current = await redis.get(key);
    const newValue = parseInt(current || '0') + 1;
    
    const multi = redis.multi();
    multi.set(key, newValue);
    
    try {
      const result = await multi.exec();
      if (result) return newValue;  // Success
      // If null, key was modified, retry
    } catch (error) {
      throw error;
    }
  }
}
```

## 12.2 Redis Streams (Event Sourcing)

```javascript
// Redis Streams - append-only log for event sourcing

// Add event to stream
await redis.xadd('orders:stream', '*', 
  'event', 'order.created',
  'orderId', '12345',
  'userId', '1',
  'total', '99.99'
);

// Read from stream (consumer)
const events = await redis.xread(
  'BLOCK', 5000,          // Block for 5 seconds
  'STREAMS', 'orders:stream',
  '0-0'                    // Start from beginning
);

// Consumer groups (distributed processing)
// Create consumer group
await redis.xgroup('CREATE', 'orders:stream', 'order-processors', '0');

// Read as consumer in group
const messages = await redis.xreadgroup(
  'GROUP', 'order-processors', 'consumer-1',
  'COUNT', 10,
  'BLOCK', 5000,
  'STREAMS', 'orders:stream',
  '>'  // Only new messages
);

// Acknowledge processed messages
await redis.xack('orders:stream', 'order-processors', messageId);
```

## 12.3 Distributed Locking with Redlock

```javascript
import Redlock from 'redlock';

// Create Redlock instance (for distributed locks)
const redlock = new Redlock(
  [redis],  // Can use multiple Redis instances for safety
  {
    driftFactor: 0.01,   // Clock drift factor
    retryCount: 10,       // Max retry attempts
    retryDelay: 200,      // Delay between retries
    retryJitter: 200,     // Random jitter
  }
);

// Acquire lock and process
async function processOrder(orderId) {
  const lockKey = `lock:order:${orderId}`;
  const ttl = 30000;  // 30 seconds
  
  let lock;
  try {
    // Acquire lock
    lock = await redlock.acquire([lockKey], ttl);
    console.log(`Lock acquired for order ${orderId}`);
    
    // Process order (protected by lock)
    await doOrderProcessing(orderId);
    
  } finally {
    // Always release lock
    if (lock) {
      await lock.release();
      console.log(`Lock released for order ${orderId}`);
    }
  }
}

// Using lock with auto-extension
async function longRunningProcess(resourceId) {
  const lock = await redlock.acquire([`lock:${resourceId}`], 10000);
  
  try {
    // Extend lock if needed
    const timer = setInterval(async () => {
      await lock.extend(10000);
    }, 8000);  // Extend before expiry
    
    await doLongWork();
    
    clearInterval(timer);
  } finally {
    await lock.release();
  }
}
```

## 12.4 Redis Lua Scripts (Atomic Operations)

```javascript
// Lua scripts execute atomically in Redis
// Use for complex operations that need atomicity

// Rate limiter with sliding window (Lua script)
const rateLimiterScript = `
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

-- Remove old entries
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)

-- Count current entries
local count = redis.call('ZCARD', key)

if count < limit then
  -- Add new entry
  redis.call('ZADD', key, now, now .. '-' .. math.random())
  redis.call('EXPIRE', key, window / 1000)
  return 1  -- Allowed
else
  return 0  -- Rate limited
end
`;

// Execute Lua script
async function checkRateLimit(userId, limit, windowMs) {
  const result = await redis.eval(
    rateLimiterScript,
    1,                          // Number of keys
    `ratelimit:${userId}`,      // Key
    limit,                       // Limit
    windowMs,                    // Window in ms
    Date.now()                   // Current time
  );
  
  return result === 1;  // True if allowed
}
```

---

# 13. Background Job Patterns

## 13.1 Job Priority Queues

```javascript
import { Queue, Worker } from 'bullmq';

// Create queue with priority support
const queue = new Queue('tasks', { connection });

// Add jobs with different priorities
// Lower number = higher priority
async function addJobWithPriority(data, priority) {
  return queue.add('process', data, {
    priority,  // 1 = highest, 10 = lowest
  });
}

// High priority job
await addJobWithPriority({ type: 'urgent' }, 1);

// Normal priority
await addJobWithPriority({ type: 'normal' }, 5);

// Low priority (batch jobs)
await addJobWithPriority({ type: 'batch' }, 10);
```

## 13.2 Job Scheduling (Cron)

```javascript
// Scheduled/repeating jobs
const queue = new Queue('scheduled', { connection });

// Run every day at midnight
await queue.add('daily-report', {}, {
  repeat: {
    cron: '0 0 * * *',  // Cron syntax
  },
});

// Run every 5 minutes
await queue.add('health-check', {}, {
  repeat: {
    every: 5 * 60 * 1000,  // 5 minutes in ms
  },
});

// Run at specific time
await queue.add('reminder', { userId: 1 }, {
  delay: new Date('2024-12-25 09:00:00').getTime() - Date.now(),
});
```

## 13.3 Job Dependencies (Flow)

```javascript
import { FlowProducer } from 'bullmq';

const flow = new FlowProducer({ connection });

// Create job with children (dependencies)
await flow.add({
  name: 'send-invoice',
  queueName: 'email',
  data: { type: 'invoice' },
  children: [
    {
      name: 'generate-pdf',
      queueName: 'pdf',
      data: { templateId: 'invoice' },
      children: [
        {
          name: 'calculate-total',
          queueName: 'calculation',
          data: { orderId: 123 },
        },
      ],
    },
  ],
});

// Jobs execute in order:
// 1. calculate-total
// 2. generate-pdf (waits for calculate-total)
// 3. send-invoice (waits for generate-pdf)
```

---

# 14. Real-time Architecture Patterns

## 14.1 Presence System (Online/Offline)

```javascript
// Track user presence with Redis

class PresenceSystem {
  constructor(redis) {
    this.redis = redis;
    this.PRESENCE_TTL = 60;  // 60 seconds
  }
  
  // User sends heartbeat
  async setOnline(userId) {
    const key = `presence:${userId}`;
    await this.redis.setex(key, this.PRESENCE_TTL, Date.now());
    await this.redis.sadd('online_users', userId);
  }
  
  // Check if user is online
  async isOnline(userId) {
    const exists = await this.redis.exists(`presence:${userId}`);
    return exists === 1;
  }
  
  // Get all online users
  async getOnlineUsers() {
    return this.redis.smembers('online_users');
  }
  
  // Cleanup expired presences
  async cleanup() {
    const onlineUsers = await this.getOnlineUsers();
    
    for (const userId of onlineUsers) {
      if (!(await this.isOnline(userId))) {
        await this.redis.srem('online_users', userId);
      }
    }
  }
}

// Usage with Socket.io
io.on('connection', (socket) => {
  const presence = new PresenceSystem(redis);
  
  // Mark online
  presence.setOnline(socket.user.id);
  
  // Heartbeat every 30 seconds
  const heartbeat = setInterval(() => {
    presence.setOnline(socket.user.id);
  }, 30000);
  
  socket.on('disconnect', () => {
    clearInterval(heartbeat);
    // User will appear offline after TTL expires
  });
});
```

## 14.2 Typing Indicators

```javascript
// Ephemeral state with Redis TTL

async function startTyping(userId, roomId) {
  const key = `typing:${roomId}:${userId}`;
  await redis.setex(key, 5, '1');  // Expires in 5 seconds
  
  // Notify other room members
  pubsub.publish(`room:${roomId}:typing`, JSON.stringify({
    userId,
    typing: true,
  }));
}

async function getTypingUsers(roomId) {
  const pattern = `typing:${roomId}:*`;
  const keys = await redis.keys(pattern);
  
  return keys.map(key => key.split(':')[2]);
}
```

---

# 15. More Interview Questions

## Q5: What is the difference between Redis and Memcached?

```javascript
const REDIS_VS_MEMCACHED = {
  redis: {
    dataStructures: 'Strings, Lists, Sets, Hashes, Sorted Sets, Streams',
    persistence: 'RDB snapshots and AOF logging',
    replication: 'Built-in leader-follower replication',
    features: 'Pub/Sub, Lua scripting, Transactions, Cluster mode',
    useCase: 'Caching + Queues + Pub/Sub + Sessions',
  },
  memcached: {
    dataStructures: 'Strings only',
    persistence: 'None (pure cache)',
    replication: 'None built-in',
    features: 'Simple GET/SET, multi-threaded',
    useCase: 'Simple caching at scale',
  },
  recommendation: 'Use Redis for most cases, Memcached for simple caching at massive scale',
};
```

## Q6: How would you implement a rate limiter with Redis?

```javascript
// Sliding window rate limiter

class RateLimiter {
  constructor(redis, limit, windowMs) {
    this.redis = redis;
    this.limit = limit;
    this.windowMs = windowMs;
  }
  
  async isAllowed(identifier) {
    const key = `ratelimit:${identifier}`;
    const now = Date.now();
    const windowStart = now - this.windowMs;
    
    const pipeline = this.redis.pipeline();
    
    // Remove old entries
    pipeline.zremrangebyscore(key, 0, windowStart);
    // Count requests in window
    pipeline.zcard(key);
    // Add current request
    pipeline.zadd(key, now, `${now}-${Math.random()}`);
    // Set expiry
    pipeline.expire(key, Math.ceil(this.windowMs / 1000));
    
    const results = await pipeline.exec();
    const requestCount = results[1][1];
    
    return requestCount < this.limit;
  }
}
```

## Q7: What are the challenges of using Redis in production?

```javascript
const REDIS_PRODUCTION_CHALLENGES = {
  memoryManagement: {
    issue: 'Redis stores everything in RAM',
    solution: 'Set maxmemory and eviction policy',
  },
  
  persistence: {
    issue: 'Data loss on crash if not persisted',
    solution: 'Enable AOF with appendfsync everysec',
  },
  
  scaling: {
    issue: 'Single-threaded, can become bottleneck',
    solution: 'Redis Cluster for sharding, read replicas',
  },
  
  hotKeys: {
    issue: 'Some keys accessed much more than others',
    solution: 'Key hashing, local caching, key splitting',
  },
  
  bigKeys: {
    issue: 'Large values block Redis',
    solution: 'Break into smaller keys, use SCAN not KEYS',
  },
};
```

---

# 16. More Coding Challenges

## Challenge 3: Implement a distributed counter

```javascript
class DistributedCounter {
  constructor(redis, name) {
    this.redis = redis;
    this.key = `counter:${name}`;
  }
  
  async increment(by = 1) {
    return this.redis.incrby(this.key, by);
  }
  
  async decrement(by = 1) {
    return this.redis.decrby(this.key, by);
  }
  
  async get() {
    const value = await this.redis.get(this.key);
    return parseInt(value || '0');
  }
  
  async reset() {
    return this.redis.set(this.key, 0);
  }
}

// Usage
const viewCounter = new DistributedCounter(redis, 'page:home:views');
await viewCounter.increment();
const views = await viewCounter.get();
```

## Challenge 4: Implement a simple task scheduler

```javascript
class TaskScheduler {
  constructor(redis) {
    this.redis = redis;
    this.SCHEDULED_TASKS = 'scheduled:tasks';
  }
  
  async schedule(taskId, executeAt, data) {
    const task = JSON.stringify({ taskId, data });
    await this.redis.zadd(this.SCHEDULED_TASKS, executeAt.getTime(), task);
  }
  
  async getDueTasks() {
    const now = Date.now();
    
    // Get tasks due now
    const tasks = await this.redis.zrangebyscore(
      this.SCHEDULED_TASKS,
      0,
      now
    );
    
    // Remove fetched tasks
    if (tasks.length > 0) {
      await this.redis.zremrangebyscore(this.SCHEDULED_TASKS, 0, now);
    }
    
    return tasks.map(t => JSON.parse(t));
  }
  
  // Poll for due tasks
  async poll(callback, intervalMs = 1000) {
    setInterval(async () => {
      const tasks = await this.getDueTasks();
      for (const task of tasks) {
        await callback(task);
      }
    }, intervalMs);
  }
}

// Usage
const scheduler = new TaskScheduler(redis);

// Schedule a task for 1 hour from now
await scheduler.schedule('send-reminder', new Date(Date.now() + 3600000), {
  userId: 1,
  message: 'Don\'t forget your meeting!',
});

// Poll and process
scheduler.poll(async (task) => {
  console.log('Processing:', task);
  await sendReminder(task.data);
});
```

---

**🎉 Part 3 Complete: Redis, Caching & Background Jobs (Extended)**

**Topics Covered:**
- Redis Fundamentals & Data Structures
- Caching Strategies (Cache-Aside, Write-Through)
- Session Management
- Pub/Sub Messaging
- BullMQ Job Queues
- Worker Implementation
- Socket.io Real-time Communication
- Scaling Patterns
- Redis Transactions & Lua Scripts
- Distributed Locking (Redlock)
- Redis Streams (Event Sourcing)
- Job Priority & Scheduling
- Presence Systems
- 7+ Interview Questions
- 4+ Coding Challenges

---

# 16. Redis Cluster Mode

## 16.1 Understanding Redis Cluster

```javascript
const REDIS_CLUSTER_CONCEPTS = {
  purpose: [
    'Horizontal scaling (more data than one server)',
    'High availability (automatic failover)',
    'Performance (parallel operations)',
  ],
  
  architecture: {
    slots: '16384 hash slots distributed across nodes',
    sharding: 'Key is hashed to determine which slot/node',
    replication: 'Each master has one or more replicas',
    failover: 'Replica promoted to master if master fails',
  },
  
  consistency: {
    type: 'Eventually consistent (async replication)',
    guarantee: 'May lose writes acknowledged before failure',
    solution: 'Use WAIT command for stronger guarantees',
  },
};
```

## 16.2 Redis Cluster with ioredis

```javascript
import Redis from 'ioredis';

// Connect to cluster
const cluster = new Redis.Cluster([
  { host: 'node1.redis.example.com', port: 6379 },
  { host: 'node2.redis.example.com', port: 6379 },
  { host: 'node3.redis.example.com', port: 6379 },
], {
  redisOptions: {
    password: process.env.REDIS_PASSWORD,
    tls: process.env.NODE_ENV === 'production' ? {} : undefined,
  },
  scaleReads: 'slave', // Read from replicas
  enableReadyCheck: true,
  maxRedirections: 16,
  retryDelayOnFailover: 100,
});

// Basic operations work the same
await cluster.set('user:1', JSON.stringify(user));
const user = await cluster.get('user:1');

// Hash tags for multi-key operations
// Keys with same {tag} go to same slot
await cluster.mset(
  '{user:1}:profile', JSON.stringify(profile),
  '{user:1}:settings', JSON.stringify(settings),
  '{user:1}:preferences', JSON.stringify(preferences),
);

// Now these can be fetched in pipeline
const pipeline = cluster.pipeline();
pipeline.get('{user:1}:profile');
pipeline.get('{user:1}:settings');
pipeline.get('{user:1}:preferences');
const results = await pipeline.exec();
```

## 16.3 Cluster-Aware Caching

```javascript
class ClusterCacheService {
  constructor(cluster) {
    this.cluster = cluster;
  }
  
  // Generate consistent key with hash tag
  generateKey(type, id, subKey = null) {
    const hashTag = `{${type}:${id}}`;
    return subKey ? `${hashTag}:${subKey}` : hashTag;
  }
  
  async getUser(userId) {
    const cacheKey = this.generateKey('user', userId);
    const cached = await this.cluster.get(cacheKey);
    
    if (cached) {
      return JSON.parse(cached);
    }
    
    const user = await User.findByPk(userId);
    if (user) {
      await this.cluster.setex(cacheKey, 3600, JSON.stringify(user));
    }
    
    return user;
  }
  
  // Batch cache user-related data
  async cacheUserData(userId, userData) {
    const pipeline = this.cluster.pipeline();
    
    pipeline.setex(
      this.generateKey('user', userId, 'profile'),
      3600,
      JSON.stringify(userData.profile)
    );
    pipeline.setex(
      this.generateKey('user', userId, 'posts'),
      3600,
      JSON.stringify(userData.posts)
    );
    pipeline.setex(
      this.generateKey('user', userId, 'stats'),
      3600,
      JSON.stringify(userData.stats)
    );
    
    await pipeline.exec();
  }
}
```

---

# 17. Advanced Caching Patterns

## 17.1 Cache Stampede Prevention

```javascript
// Problem: When cache expires, many requests hit DB simultaneously

// Solution 1: Probabilistic Early Expiration
async function getWithEarlyExpiry(key, ttl, fetchFn) {
  const cached = await redis.get(key);
  
  if (cached) {
    const data = JSON.parse(cached);
    const remainingTTL = await redis.ttl(key);
    
    // Probabilistically refresh before expiry
    // Higher chance as closer to expiry
    const beta = 1; // Tuning parameter
    const shouldRefresh = Math.random() < 
      Math.exp(-remainingTTL / (ttl * beta));
    
    if (!shouldRefresh) {
      return data.value;
    }
    // Continue to refresh in background
  }
  
  // Fetch fresh data
  const freshData = await fetchFn();
  await redis.setex(key, ttl, JSON.stringify({ value: freshData }));
  
  return freshData;
}

// Solution 2: Distributed Lock on Cache Miss
async function getWithLock(key, ttl, fetchFn) {
  let cached = await redis.get(key);
  
  if (cached) {
    return JSON.parse(cached);
  }
  
  const lockKey = `lock:${key}`;
  const lockAcquired = await redis.set(lockKey, '1', 'NX', 'EX', 5);
  
  if (lockAcquired) {
    try {
      // We got the lock, fetch and cache
      const data = await fetchFn();
      await redis.setex(key, ttl, JSON.stringify(data));
      return data;
    } finally {
      await redis.del(lockKey);
    }
  } else {
    // Another process is fetching, wait and retry
    await sleep(100);
    cached = await redis.get(key);
    return cached ? JSON.parse(cached) : fetchFn();
  }
}
```

## 17.2 Stale-While-Revalidate Pattern

```javascript
class SWRCache {
  constructor(redis) {
    this.redis = redis;
  }
  
  async get(key, ttl, staleTtl, fetchFn) {
    const cached = await this.redis.hgetall(key);
    
    if (cached.value) {
      const data = JSON.parse(cached.value);
      const age = Date.now() - parseInt(cached.timestamp);
      
      if (age < ttl * 1000) {
        // Fresh cache
        return data;
      }
      
      if (age < staleTtl * 1000) {
        // Stale but usable - return and refresh in background
        this.refreshInBackground(key, ttl, staleTtl, fetchFn);
        return data;
      }
    }
    
    // No cache or expired - fetch synchronously
    return this.refresh(key, ttl, staleTtl, fetchFn);
  }
  
  async refresh(key, ttl, staleTtl, fetchFn) {
    const data = await fetchFn();
    await this.redis.hset(key, {
      value: JSON.stringify(data),
      timestamp: Date.now().toString(),
    });
    await this.redis.expire(key, staleTtl);
    return data;
  }
  
  refreshInBackground(key, ttl, staleTtl, fetchFn) {
    // Fire and forget
    this.refresh(key, ttl, staleTtl, fetchFn).catch(console.error);
  }
}

// Usage
const cache = new SWRCache(redis);

const products = await cache.get(
  'products:featured',
  60,      // Fresh for 60 seconds
  3600,    // Usable for 1 hour
  () => db.query('SELECT * FROM products WHERE featured = true')
);
```

## 17.3 Multi-Level Cache

```javascript
class MultiLevelCache {
  constructor(redis) {
    this.redis = redis;
    this.localCache = new Map();
    this.localTTL = 10000; // 10 second local cache
  }
  
  async get(key, remoteTTL, fetchFn) {
    // Level 1: Check local (in-memory) cache
    const local = this.localCache.get(key);
    if (local && Date.now() < local.expiresAt) {
      return local.value;
    }
    
    // Level 2: Check Redis cache
    const cached = await this.redis.get(key);
    if (cached) {
      const value = JSON.parse(cached);
      this.setLocal(key, value);
      return value;
    }
    
    // Level 3: Fetch from database
    const fresh = await fetchFn();
    
    // Store in both levels
    await this.redis.setex(key, remoteTTL, JSON.stringify(fresh));
    this.setLocal(key, fresh);
    
    return fresh;
  }
  
  setLocal(key, value) {
    this.localCache.set(key, {
      value,
      expiresAt: Date.now() + this.localTTL,
    });
    
    // Cleanup old entries periodically
    if (this.localCache.size > 1000) {
      this.cleanupLocalCache();
    }
  }
  
  cleanupLocalCache() {
    const now = Date.now();
    for (const [key, entry] of this.localCache) {
      if (now > entry.expiresAt) {
        this.localCache.delete(key);
      }
    }
  }
  
  async invalidate(key) {
    this.localCache.delete(key);
    await this.redis.del(key);
  }
}
```

---

# 18. Message Queue Alternatives

## 18.1 RabbitMQ with amqplib

```javascript
import amqp from 'amqplib';

// Publisher
class RabbitMQPublisher {
  async connect() {
    this.connection = await amqp.connect(process.env.RABBITMQ_URL);
    this.channel = await this.connection.createChannel();
    
    // Declare exchange
    await this.channel.assertExchange('events', 'topic', { durable: true });
  }
  
  async publish(routingKey, message) {
    const content = Buffer.from(JSON.stringify(message));
    
    this.channel.publish('events', routingKey, content, {
      persistent: true, // Survive broker restart
      contentType: 'application/json',
      timestamp: Date.now(),
    });
  }
  
  async close() {
    await this.channel.close();
    await this.connection.close();
  }
}

// Consumer
class RabbitMQConsumer {
  async connect() {
    this.connection = await amqp.connect(process.env.RABBITMQ_URL);
    this.channel = await this.connection.createChannel();
    
    // Declare queue
    await this.channel.assertQueue('order-processing', {
      durable: true,
      arguments: {
        'x-dead-letter-exchange': 'dlx',
        'x-dead-letter-routing-key': 'order.failed',
      },
    });
    
    // Bind queue to exchange
    await this.channel.bindQueue('order-processing', 'events', 'order.#');
    
    // Prefetch (process one at a time)
    await this.channel.prefetch(1);
  }
  
  async consume(handler) {
    this.channel.consume('order-processing', async (msg) => {
      if (!msg) return;
      
      try {
        const data = JSON.parse(msg.content.toString());
        await handler(data, msg.properties);
        
        // Acknowledge successful processing
        this.channel.ack(msg);
      } catch (error) {
        console.error('Processing failed:', error);
        
        // Reject and requeue (or send to DLQ)
        const requeue = msg.fields.redelivered === false;
        this.channel.nack(msg, false, requeue);
      }
    });
  }
}

// Usage
const publisher = new RabbitMQPublisher();
await publisher.connect();
await publisher.publish('order.created', { orderId: 123, total: 99.99 });

const consumer = new RabbitMQConsumer();
await consumer.connect();
await consumer.consume(async (data) => {
  console.log('Processing order:', data.orderId);
  await processOrder(data);
});
```

## 18.2 Kafka Basics with kafkajs

```javascript
import { Kafka } from 'kafkajs';

// Initialize Kafka client
const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['kafka1:9092', 'kafka2:9092'],
  ssl: true,
  sasl: {
    mechanism: 'plain',
    username: process.env.KAFKA_USERNAME,
    password: process.env.KAFKA_PASSWORD,
  },
});

// Producer
const producer = kafka.producer();

async function publishEvent(topic, key, value) {
  await producer.connect();
  
  await producer.send({
    topic,
    messages: [
      {
        key: key, // Used for partitioning
        value: JSON.stringify(value),
        headers: {
          'correlation-id': crypto.randomUUID(),
          'timestamp': Date.now().toString(),
        },
      },
    ],
  });
}

// Consumer
const consumer = kafka.consumer({ groupId: 'order-service' });

async function startConsumer() {
  await consumer.connect();
  await consumer.subscribe({ topics: ['orders', 'payments'], fromBeginning: false });
  
  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const key = message.key?.toString();
      const value = JSON.parse(message.value.toString());
      const headers = Object.fromEntries(
        Object.entries(message.headers).map(([k, v]) => [k, v.toString()])
      );
      
      console.log({
        topic,
        partition,
        offset: message.offset,
        key,
        value,
        headers,
      });
      
      await processMessage(topic, value);
    },
  });
}

// Kafka vs Redis/BullMQ comparison
const KAFKA_VS_BULLMQ = {
  kafka: {
    useCase: 'High-throughput event streaming, event sourcing',
    persistence: 'Durable, configurable retention',
    ordering: 'Guaranteed within partition',
    consumers: 'Consumer groups for parallel processing',
    scale: 'Massive (millions of messages/sec)',
  },
  
  bullmq: {
    useCase: 'Background jobs, task queues',
    persistence: 'Redis (depends on Redis persistence)',
    ordering: 'FIFO with priorities',
    consumers: 'Workers with concurrency control',
    scale: 'Medium (thousands of jobs/sec)',
  },
  
  choose_kafka: [
    'Event sourcing / audit logs',
    'Cross-service communication',
    'Real-time analytics pipelines',
    'High message volume',
  ],
  
  choose_bullmq: [
    'Background job processing',
    'Scheduled tasks',
    'Simple producer-consumer patterns',
    'Already using Redis',
  ],
};
```

---

# 19. Redis Monitoring & Debugging

## 19.1 Redis INFO Command

```javascript
// Get Redis server info
const info = await redis.info();
console.log(info);

// Parse specific sections
const memoryInfo = await redis.info('memory');
const statsInfo = await redis.info('stats');

// Key metrics to monitor
const IMPORTANT_METRICS = {
  memory: {
    'used_memory': 'Current memory usage',
    'used_memory_peak': 'Peak memory usage',
    'used_memory_rss': 'Memory from OS perspective',
    'mem_fragmentation_ratio': 'Memory fragmentation (>1.5 is problematic)',
  },
  
  stats: {
    'total_connections_received': 'Total connections',
    'connected_clients': 'Current connections',
    'keyspace_hits': 'Cache hits',
    'keyspace_misses': 'Cache misses',
    'hit_rate': 'hits / (hits + misses)',
  },
  
  replication: {
    'role': 'master or slave',
    'connected_slaves': 'Number of replicas',
    'master_link_status': 'Replication status',
  },
};
```

## 19.2 Monitoring Middleware

```javascript
class RedisMonitor {
  constructor(redis) {
    this.redis = redis;
    this.metrics = {
      operations: 0,
      errors: 0,
      latencies: [],
    };
  }
  
  async track(operation, fn) {
    const start = Date.now();
    this.metrics.operations++;
    
    try {
      const result = await fn();
      const latency = Date.now() - start;
      this.metrics.latencies.push(latency);
      
      // Keep only last 1000 latencies
      if (this.metrics.latencies.length > 1000) {
        this.metrics.latencies.shift();
      }
      
      return result;
    } catch (error) {
      this.metrics.errors++;
      throw error;
    }
  }
  
  getStats() {
    const latencies = [...this.metrics.latencies].sort((a, b) => a - b);
    
    return {
      operations: this.metrics.operations,
      errors: this.metrics.errors,
      errorRate: this.metrics.errors / this.metrics.operations,
      avgLatency: latencies.reduce((a, b) => a + b, 0) / latencies.length,
      p50Latency: latencies[Math.floor(latencies.length * 0.5)],
      p95Latency: latencies[Math.floor(latencies.length * 0.95)],
      p99Latency: latencies[Math.floor(latencies.length * 0.99)],
    };
  }
}

// Usage
const monitor = new RedisMonitor(redis);

async function cachedGet(key) {
  return monitor.track('get', () => redis.get(key));
}

// Expose metrics endpoint
app.get('/metrics/redis', (req, res) => {
  res.json(monitor.getStats());
});
```

---

# 20. More Interview Questions

## Q8: How does Redis persistence work?

```javascript
const REDIS_PERSISTENCE = {
  rdb: {
    name: 'Redis Database Backup',
    how: 'Point-in-time snapshots to disk',
    triggers: 'Time-based (every N seconds if M changes) or manual',
    pros: 'Compact, fast to load, good for backups',
    cons: 'Data loss possible between snapshots',
    config: 'save 900 1, save 300 10, save 60 10000',
  },
  
  aof: {
    name: 'Append Only File',
    how: 'Logs every write operation',
    modes: {
      always: 'fsync after every write (safest, slowest)',
      everysec: 'fsync every second (good balance)',
      no: 'Let OS decide (fastest, least safe)',
    },
    pros: 'Minimal data loss, readable log',
    cons: 'Larger files, slower startup',
  },
  
  hybrid: {
    how: 'RDB for point-in-time + AOF for recent changes',
    config: 'aof-use-rdb-preamble yes',
    pros: 'Fast restart + minimal data loss',
  },
  
  recommendation: 'Use AOF with everysec + periodic RDB backups',
};
```

## Q9: What is Redis Sentinel and when would you use it?

```javascript
const REDIS_SENTINEL = {
  purpose: [
    'Monitoring: Check if master/replicas are working',
    'Notification: Alert when something wrong',
    'Automatic failover: Promote replica to master',
    'Configuration provider: Clients ask Sentinel for master address',
  ],
  
  vs_cluster: {
    sentinel: 'High availability for small datasets (fits in one node)',
    cluster: 'Horizontal scaling for large datasets',
  },
  
  setup: `
    # sentinel.conf
    sentinel monitor mymaster 192.168.1.1 6379 2
    sentinel down-after-milliseconds mymaster 5000
    sentinel failover-timeout mymaster 60000
    sentinel parallel-syncs mymaster 1
  `,
  
  connect: `
    import Redis from 'ioredis';
    
    const redis = new Redis({
      sentinels: [
        { host: 'sentinel-1', port: 26379 },
        { host: 'sentinel-2', port: 26379 },
        { host: 'sentinel-3', port: 26379 },
      ],
      name: 'mymaster', // Master group name
    });
  `,
};
```

## Q10: How do you handle hot keys in Redis?

```javascript
const HOT_KEY_SOLUTIONS = {
  problem: 'One key receives disproportionate traffic (e.g., viral content)',
  
  solutions: {
    localCache: {
      how: 'Cache hot keys in application memory',
      pros: 'Reduces Redis load',
      cons: 'Stale data, memory usage',
      example: `
        const localCache = new Map();
        
        async function get(key) {
          const local = localCache.get(key);
          if (local && Date.now() < local.expires) {
            return local.value;
          }
          
          const value = await redis.get(key);
          if (isHotKey(key)) {
            localCache.set(key, {
              value,
              expires: Date.now() + 1000, // Very short TTL
            });
          }
          return value;
        }
      `,
    },
    
    keySharding: {
      how: 'Split hot key into multiple keys',
      example: `
        // Instead of one "viral:post:123" key
        // Use "viral:post:123:shard:N" where N = hash(requestId) % 10
        
        async function incrementViralCounter(postId, requestId) {
          const shard = hashCode(requestId) % 10;
          const key = \`viral:post:\${postId}:shard:\${shard}\`;
          await redis.incr(key);
        }
        
        async function getViralCount(postId) {
          const keys = Array(10).fill(0).map((_, i) => 
            \`viral:post:\${postId}:shard:\${i}\`
          );
          const counts = await redis.mget(keys);
          return counts.reduce((sum, c) => sum + parseInt(c || 0), 0);
        }
      `,
    },
    
    readReplicas: {
      how: 'Distribute reads across replicas',
      pros: 'Simple setup',
      cons: 'Does not help with writes',
    },
  },
};
```

---

# 21. More Coding Challenges

## Challenge 5: Implement a sliding window rate limiter

```javascript
class SlidingWindowRateLimiter {
  constructor(redis, windowMs, maxRequests) {
    this.redis = redis;
    this.windowMs = windowMs;
    this.maxRequests = maxRequests;
  }
  
  async isAllowed(identifier) {
    const now = Date.now();
    const windowStart = now - this.windowMs;
    const key = `ratelimit:${identifier}`;
    
    // Use sorted set with timestamp as score
    const pipeline = this.redis.pipeline();
    
    // Remove old entries
    pipeline.zremrangebyscore(key, 0, windowStart);
    
    // Count current entries
    pipeline.zcard(key);
    
    // Add current request
    pipeline.zadd(key, now, `${now}:${Math.random()}`);
    
    // Set expiry
    pipeline.expire(key, Math.ceil(this.windowMs / 1000));
    
    const results = await pipeline.exec();
    const currentCount = results[1][1];
    
    if (currentCount >= this.maxRequests) {
      // Remove the request we just added
      await this.redis.zremrangebyscore(key, now, now);
      return {
        allowed: false,
        remaining: 0,
        resetIn: this.windowMs - (now - windowStart),
      };
    }
    
    return {
      allowed: true,
      remaining: this.maxRequests - currentCount - 1,
      resetIn: this.windowMs,
    };
  }
}

// Usage
const limiter = new SlidingWindowRateLimiter(redis, 60000, 100);

app.use(async (req, res, next) => {
  const result = await limiter.isAllowed(req.ip);
  
  res.set('X-RateLimit-Remaining', result.remaining);
  res.set('X-RateLimit-Reset', Math.ceil(result.resetIn / 1000));
  
  if (!result.allowed) {
    return res.status(429).json({ error: 'Too many requests' });
  }
  
  next();
});
```

## Challenge 6: Implement a leaderboard with Redis

```javascript
class Leaderboard {
  constructor(redis, name) {
    this.redis = redis;
    this.key = `leaderboard:${name}`;
  }
  
  // Add or update score
  async setScore(userId, score) {
    await this.redis.zadd(this.key, score, userId);
  }
  
  // Increment score
  async incrementScore(userId, amount) {
    return this.redis.zincrby(this.key, amount, userId);
  }
  
  // Get user rank (0-indexed, lower is better)
  async getRank(userId) {
    // For high-score-better, use ZREVRANK
    const rank = await this.redis.zrevrank(this.key, userId);
    return rank !== null ? rank + 1 : null;
  }
  
  // Get user score
  async getScore(userId) {
    return this.redis.zscore(this.key, userId);
  }
  
  // Get top N users
  async getTopN(n) {
    const results = await this.redis.zrevrange(
      this.key, 0, n - 1, 'WITHSCORES'
    );
    
    return this.parseResults(results);
  }
  
  // Get users around a specific rank
  async getAroundRank(userId, count = 5) {
    const rank = await this.redis.zrevrank(this.key, userId);
    if (rank === null) return null;
    
    const start = Math.max(0, rank - count);
    const end = rank + count;
    
    const results = await this.redis.zrevrange(
      this.key, start, end, 'WITHSCORES'
    );
    
    return this.parseResults(results, start + 1);
  }
  
  // Get total players
  async getCount() {
    return this.redis.zcard(this.key);
  }
  
  parseResults(results, startRank = 1) {
    const parsed = [];
    for (let i = 0; i < results.length; i += 2) {
      parsed.push({
        rank: startRank + (i / 2),
        userId: results[i],
        score: parseFloat(results[i + 1]),
      });
    }
    return parsed;
  }
}

// Usage
const leaderboard = new Leaderboard(redis, 'weekly-scores');

await leaderboard.setScore('user:123', 1500);
await leaderboard.incrementScore('user:123', 100);

const top10 = await leaderboard.getTopN(10);
const myRank = await leaderboard.getRank('user:123');
const nearby = await leaderboard.getAroundRank('user:123', 3);
```

## Challenge 7: Implement event deduplication

```javascript
class EventDeduplicator {
  constructor(redis, ttlSeconds = 3600) {
    this.redis = redis;
    this.ttl = ttlSeconds;
  }
  
  // Generate unique event ID
  generateEventId(event) {
    const hash = crypto
      .createHash('sha256')
      .update(JSON.stringify(event))
      .digest('hex');
    return `event:${hash}`;
  }
  
  // Check if event was already processed
  async isDuplicate(eventId) {
    const exists = await this.redis.exists(eventId);
    return exists === 1;
  }
  
  // Mark event as processed
  async markProcessed(eventId) {
    await this.redis.setex(eventId, this.ttl, '1');
  }
  
  // Process event with deduplication
  async processOnce(event, handler) {
    const eventId = event.id || this.generateEventId(event);
    
    // Try to acquire lock (acts as idempotency key)
    const acquired = await this.redis.set(
      eventId, 
      'processing', 
      'NX', 
      'EX', 
      this.ttl
    );
    
    if (!acquired) {
      console.log(`Duplicate event: ${eventId}`);
      return { duplicate: true };
    }
    
    try {
      const result = await handler(event);
      
      // Mark as completed
      await this.redis.setex(eventId, this.ttl, 'completed');
      
      return { success: true, result };
    } catch (error) {
      // Remove lock so event can be retried
      await this.redis.del(eventId);
      throw error;
    }
  }
}

// Usage
const deduplicator = new EventDeduplicator(redis, 3600);

// In message consumer
async function handleMessage(message) {
  return deduplicator.processOnce(message, async (event) => {
    console.log('Processing event:', event.id);
    await processOrder(event.data);
    return { orderId: event.data.orderId };
  });
}
```

---

# 17. Event-Driven Architecture with Redis

## 17.1 Event Sourcing Pattern

```javascript
// Store events as the source of truth
class EventStore {
  constructor(private redis: Redis) {}
  
  async appendEvent(streamName: string, event: {
    type: string;
    data: any;
    metadata: any;
  }): Promise<string> {
    const eventId = await this.redis.xadd(
      `events:${streamName}`,
      '*', // Auto-generate ID
      'type', event.type,
      'data', JSON.stringify(event.data),
      'metadata', JSON.stringify({
        ...event.metadata,
        timestamp: Date.now(),
      }),
    );
    
    // Also publish for real-time subscribers
    await this.redis.publish(`events:${streamName}`, JSON.stringify({
      id: eventId,
      ...event,
    }));
    
    return eventId;
  }
  
  async readEvents(
    streamName: string,
    options: {
      fromId?: string;
      count?: number;
      direction?: 'forward' | 'backward';
    } = {}
  ): Promise<Array<{ id: string; type: string; data: any; metadata: any }>> {
    const { fromId = '0', count = 100, direction = 'forward' } = options;
    
    const results = direction === 'forward'
      ? await this.redis.xrange(`events:${streamName}`, fromId, '+', 'COUNT', count)
      : await this.redis.xrevrange(`events:${streamName}`, '+', fromId, 'COUNT', count);
    
    return results.map(([id, fields]) => ({
      id,
      type: fields[1], // fields is [key, value, key, value...]
      data: JSON.parse(fields[3]),
      metadata: JSON.parse(fields[5]),
    }));
  }
  
  // Rebuild state from events
  async replayEvents<T>(
    streamName: string,
    reducer: (state: T, event: any) => T,
    initialState: T
  ): Promise<T> {
    let state = initialState;
    let lastId = '0';
    
    while (true) {
      const events = await this.readEvents(streamName, { fromId: lastId, count: 1000 });
      if (events.length === 0) break;
      
      for (const event of events) {
        state = reducer(state, event);
      }
      
      lastId = events[events.length - 1].id;
    }
    
    return state;
  }
}

// Usage: Order aggregate using event sourcing
const eventStore = new EventStore(redis);

// Create order through events
await eventStore.appendEvent('order:123', {
  type: 'ORDER_CREATED',
  data: { 
    orderId: '123',
    userId: 'user-456',
    items: [{ productId: 'prod-1', quantity: 2, price: 29.99 }],
  },
  metadata: { userId: 'user-456', correlationId: 'req-789' },
});

await eventStore.appendEvent('order:123', {
  type: 'PAYMENT_RECEIVED',
  data: { 
    orderId: '123',
    paymentId: 'pay-001',
    amount: 59.98,
  },
  metadata: { correlationId: 'req-789' },
});

// Rebuild order state from events
interface OrderState {
  orderId: string;
  status: string;
  items: any[];
  totalPaid: number;
}

const orderState = await eventStore.replayEvents<OrderState>(
  'order:123',
  (state, event) => {
    switch (event.type) {
      case 'ORDER_CREATED':
        return { ...state, ...event.data, status: 'PENDING' };
      case 'PAYMENT_RECEIVED':
        return { ...state, status: 'PAID', totalPaid: event.data.amount };
      case 'ORDER_SHIPPED':
        return { ...state, status: 'SHIPPED' };
      default:
        return state;
    }
  },
  { orderId: '', status: '', items: [], totalPaid: 0 }
);
```

## 17.2 CQRS Pattern (Command Query Responsibility Segregation)

```javascript
// Separate read and write models for scalability
class OrderCommandService {
  constructor(
    private eventStore: EventStore,
    private redis: Redis
  ) {}
  
  // Commands (writes) - go through event store
  async createOrder(command: {
    userId: string;
    items: Array<{ productId: string; quantity: number; price: number }>;
  }): Promise<string> {
    const orderId = crypto.randomUUID();
    
    // Validate business rules
    if (command.items.length === 0) {
      throw new Error('Order must have at least one item');
    }
    
    // Store event (source of truth)
    await this.eventStore.appendEvent(`order:${orderId}`, {
      type: 'ORDER_CREATED',
      data: { orderId, ...command },
      metadata: { userId: command.userId },
    });
    
    return orderId;
  }
  
  async payOrder(orderId: string, paymentId: string, amount: number) {
    await this.eventStore.appendEvent(`order:${orderId}`, {
      type: 'PAYMENT_RECEIVED',
      data: { orderId, paymentId, amount },
      metadata: {},
    });
  }
}

class OrderQueryService {
  constructor(private redis: Redis) {}
  
  // Queries (reads) - from denormalized read model
  async getOrder(orderId: string): Promise<any> {
    const data = await this.redis.hgetall(`order:view:${orderId}`);
    if (!data || Object.keys(data).length === 0) return null;
    
    return {
      ...data,
      items: JSON.parse(data.items || '[]'),
      totalPaid: parseFloat(data.totalPaid || '0'),
    };
  }
  
  async getUserOrders(userId: string): Promise<any[]> {
    const orderIds = await this.redis.smembers(`user:${userId}:orders`);
    const orders = await Promise.all(
      orderIds.map(id => this.getOrder(id))
    );
    return orders.filter(Boolean);
  }
  
  async getOrdersByStatus(status: string): Promise<string[]> {
    return this.redis.smembers(`orders:status:${status}`);
  }
}

// Event handler that updates read models
class OrderProjection {
  constructor(private redis: Redis) {}
  
  async handleEvent(event: { type: string; data: any }) {
    switch (event.type) {
      case 'ORDER_CREATED':
        await this.onOrderCreated(event.data);
        break;
      case 'PAYMENT_RECEIVED':
        await this.onPaymentReceived(event.data);
        break;
    }
  }
  
  private async onOrderCreated(data: any) {
    const pipeline = this.redis.pipeline();
    
    // Update order view
    pipeline.hset(`order:view:${data.orderId}`, {
      orderId: data.orderId,
      userId: data.userId,
      status: 'PENDING',
      items: JSON.stringify(data.items),
      totalPaid: '0',
      createdAt: Date.now().toString(),
    });
    
    // Add to user's orders
    pipeline.sadd(`user:${data.userId}:orders`, data.orderId);
    
    // Add to status index
    pipeline.sadd('orders:status:PENDING', data.orderId);
    
    await pipeline.exec();
  }
  
  private async onPaymentReceived(data: any) {
    const pipeline = this.redis.pipeline();
    
    // Update order status
    pipeline.hset(`order:view:${data.orderId}`, {
      status: 'PAID',
      totalPaid: data.amount.toString(),
    });
    
    // Update status indices
    pipeline.smove('orders:status:PENDING', 'orders:status:PAID', data.orderId);
    
    await pipeline.exec();
  }
}
```

---

# 18. Advanced BullMQ Patterns

## 18.1 Job Flow (Dependencies)

```javascript
import { FlowProducer, Queue, Worker } from 'bullmq';

// Create a flow of dependent jobs
const flowProducer = new FlowProducer({ connection: redisConnection });

// Define a complex order processing flow
async function processOrder(orderId: string) {
  const flow = await flowProducer.add({
    name: 'process-order',
    queueName: 'orders',
    data: { orderId },
    children: [
      {
        name: 'validate-inventory',
        queueName: 'inventory',
        data: { orderId },
        children: [], // No dependencies
      },
      {
        name: 'process-payment',
        queueName: 'payments',
        data: { orderId },
        children: [
          {
            name: 'validate-inventory',
            queueName: 'inventory',
            data: { orderId },
          },
        ],
        // Payment depends on inventory validation
      },
      {
        name: 'send-confirmation',
        queueName: 'notifications',
        data: { orderId },
        children: [
          {
            name: 'process-payment',
            queueName: 'payments',
            data: { orderId },
          },
        ],
        // Notification depends on payment
      },
    ],
  });

  return flow;
}

// Workers process jobs in the correct order
const inventoryWorker = new Worker('inventory', async (job) => {
  console.log('Checking inventory for order:', job.data.orderId);
  // Check stock levels
  return { available: true };
});

const paymentWorker = new Worker('payments', async (job) => {
  console.log('Processing payment for order:', job.data.orderId);
  // Get result from parent (inventory check)
  const inventoryResult = await job.getChildrenValues();
  console.log('Inventory result:', inventoryResult);
  // Process payment
  return { paymentId: 'pay-' + Date.now() };
});

const notificationWorker = new Worker('notifications', async (job) => {
  console.log('Sending confirmation for order:', job.data.orderId);
  const paymentResult = await job.getChildrenValues();
  console.log('Payment result:', paymentResult);
  // Send email/SMS
  return { notificationSent: true };
});
```

## 18.2 Rate Limiting

```javascript
import { Queue, Worker, QueueEvents } from 'bullmq';

// Create rate-limited queue
const emailQueue = new Queue('emails', {
  connection: redisConnection,
  defaultJobOptions: {
    removeOnComplete: 100,
    removeOnFail: 1000,
  },
});

// Worker with rate limiting
const emailWorker = new Worker(
  'emails',
  async (job) => {
    await sendEmail(job.data);
    return { sent: true };
  },
  {
    connection: redisConnection,
    // Process max 100 jobs per minute
    limiter: {
      max: 100,
      duration: 60000, // 1 minute
    },
    concurrency: 5, // Max 5 concurrent jobs
  }
);

// Group-based rate limiting (e.g., per user)
const apiQueue = new Queue('api-calls', {
  connection: redisConnection,
});

const apiWorker = new Worker(
  'api-calls',
  async (job) => {
    await callExternalAPI(job.data);
  },
  {
    connection: redisConnection,
    limiter: {
      max: 10,
      duration: 1000, // 10 per second
      groupKey: 'userId', // Rate limit per user
    },
  }
);

// Add job with group key
await apiQueue.add('fetch-data', 
  { url: '/api/data', userId: 'user-123' },
  { 
    // This job belongs to user-123's rate limit group
    lifo: false, // FIFO ordering
  }
);
```

## 18.3 Job Batching

```javascript
// Batch multiple jobs for efficiency
class BatchProcessor {
  private batch: any[] = [];
  private batchTimeout?: NodeJS.Timeout;
  private readonly batchSize = 100;
  private readonly batchDelay = 5000; // 5 seconds
  
  constructor(
    private queue: Queue,
    private processor: (items: any[]) => Promise<void>
  ) {}
  
  async add(item: any) {
    this.batch.push(item);
    
    if (this.batch.length >= this.batchSize) {
      await this.flush();
    } else if (!this.batchTimeout) {
      this.batchTimeout = setTimeout(() => this.flush(), this.batchDelay);
    }
  }
  
  async flush() {
    if (this.batch.length === 0) return;
    
    const items = [...this.batch];
    this.batch = [];
    
    if (this.batchTimeout) {
      clearTimeout(this.batchTimeout);
      this.batchTimeout = undefined;
    }
    
    // Add as single batch job
    await this.queue.add('batch', { items });
  }
}

// Worker processes batches
const batchWorker = new Worker('batch-queue', async (job) => {
  const { items } = job.data;
  
  // Process all items in one database transaction
  await db.transaction(async (trx) => {
    await trx.batchInsert('events', items);
  });
  
  console.log(`Processed batch of ${items.length} items`);
});
```

---

# 19. Real-Time Analytics with Redis

## 19.1 Time-Series Data

```javascript
class TimeSeriesMetrics {
  constructor(private redis: Redis) {}
  
  // Record a metric value
  async record(metric: string, value: number, timestamp?: number) {
    const ts = timestamp || Date.now();
    const minuteKey = Math.floor(ts / 60000);
    const hourKey = Math.floor(ts / 3600000);
    const dayKey = Math.floor(ts / 86400000);
    
    const pipeline = this.redis.pipeline();
    
    // Store in minute buckets (keep for 1 hour)
    pipeline.zadd(`metrics:${metric}:minute:${minuteKey}`, ts, `${ts}:${value}`);
    pipeline.expire(`metrics:${metric}:minute:${minuteKey}`, 3600);
    
    // Aggregate in hour buckets
    pipeline.hincrby(`metrics:${metric}:hour:${hourKey}`, 'count', 1);
    pipeline.hincrbyfloat(`metrics:${metric}:hour:${hourKey}`, 'sum', value);
    pipeline.expire(`metrics:${metric}:hour:${hourKey}`, 86400);
    
    // Aggregate in day buckets
    pipeline.hincrby(`metrics:${metric}:day:${dayKey}`, 'count', 1);
    pipeline.hincrbyfloat(`metrics:${metric}:day:${dayKey}`, 'sum', value);
    pipeline.expire(`metrics:${metric}:day:${dayKey}`, 2592000); // 30 days
    
    await pipeline.exec();
  }
  
  // Get metrics for a time range
  async getRange(metric: string, startTime: number, endTime: number) {
    const results: { timestamp: number; value: number }[] = [];
    
    // Determine granularity based on range
    const range = endTime - startTime;
    const granularity = range > 86400000 ? 'hour' : 'minute';
    const bucketSize = granularity === 'hour' ? 3600000 : 60000;
    
    const startBucket = Math.floor(startTime / bucketSize);
    const endBucket = Math.floor(endTime / bucketSize);
    
    for (let bucket = startBucket; bucket <= endBucket; bucket++) {
      const key = `metrics:${metric}:${granularity}:${bucket}`;
      const data = await this.redis.hgetall(key);
      
      if (data.count) {
        results.push({
          timestamp: bucket * bucketSize,
          value: parseFloat(data.sum) / parseInt(data.count), // Average
        });
      }
    }
    
    return results;
  }
}

// Usage
const metrics = new TimeSeriesMetrics(redis);

// Record API response times
app.use(async (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    metrics.record(`response_time:${req.method}:${req.route?.path || 'unknown'}`, duration);
  });
  
  next();
});

// Get metrics for last hour
const data = await metrics.getRange('response_time:GET:/api/users', 
  Date.now() - 3600000, 
  Date.now()
);
```

## 19.2 Real-Time Dashboard

```javascript
// WebSocket server for real-time metrics
import { Server as SocketServer } from 'socket.io';
import Redis from 'ioredis';

const io = new SocketServer(server);
const redisSub = new Redis();

class RealtimeDashboard {
  private counters = new Map<string, number>();
  private flushInterval: NodeJS.Timer;
  
  constructor(private io: SocketServer, private redis: Redis) {
    // Flush counters every second
    this.flushInterval = setInterval(() => this.flush(), 1000);
    
    // Subscribe to real-time events
    this.subscribeToEvents();
  }
  
  increment(metric: string, value = 1) {
    const current = this.counters.get(metric) || 0;
    this.counters.set(metric, current + value);
  }
  
  private async flush() {
    const metrics: Record<string, number> = {};
    
    for (const [key, value] of this.counters.entries()) {
      metrics[key] = value;
    }
    
    if (Object.keys(metrics).length > 0) {
      // Broadcast to all connected dashboards
      this.io.to('dashboard').emit('metrics:update', {
        timestamp: Date.now(),
        metrics,
      });
      
      // Store in Redis for persistence
      const pipeline = this.redis.pipeline();
      for (const [key, value] of Object.entries(metrics)) {
        pipeline.incrby(`counter:${key}:${Date.now()}`, value);
      }
      await pipeline.exec();
    }
    
    this.counters.clear();
  }
  
  private async subscribeToEvents() {
    redisSub.subscribe('app:events', 'user:actions', 'system:alerts');
    
    redisSub.on('message', (channel, message) => {
      const event = JSON.parse(message);
      
      // Forward to dashboard
      this.io.to('dashboard').emit('event', {
        channel,
        ...event,
        timestamp: Date.now(),
      });
    });
  }
}

// Dashboard WebSocket handlers
io.on('connection', (socket) => {
  // Join dashboard room
  socket.on('join:dashboard', () => {
    socket.join('dashboard');
    
    // Send current state
    socket.emit('metrics:current', currentMetrics);
  });
  
  // Handle dashboard configuration
  socket.on('dashboard:subscribe', (metrics: string[]) => {
    socket.data.subscribedMetrics = metrics;
  });
});
```

---

# 20. More Interview Questions (Extended)

## Q11: How would you implement a distributed task scheduler?

```javascript
const DISTRIBUTED_SCHEDULER = {
  approach: 'Use Redis sorted sets with timestamps as scores',
  
  implementation: `
    class DistributedScheduler {
      private readonly SCHEDULER_KEY = 'scheduled:tasks';
      private running = false;
      
      constructor(
        private redis: Redis,
        private handlers: Map<string, (data: any) => Promise<void>>
      ) {}
      
      // Schedule a task for future execution
      async schedule(taskType: string, data: any, executeAt: Date) {
        const taskId = crypto.randomUUID();
        const score = executeAt.getTime();
        
        // Store task details
        await this.redis.set(
          \`task:\${taskId}\`,
          JSON.stringify({ type: taskType, data, scheduledFor: executeAt }),
          'EX', Math.ceil((score - Date.now()) / 1000) + 3600 // TTL
        );
        
        // Add to scheduled set
        await this.redis.zadd(this.SCHEDULER_KEY, score, taskId);
        
        return taskId;
      }
      
      // Start processing scheduled tasks
      async start() {
        this.running = true;
        
        while (this.running) {
          try {
            // Get tasks ready to execute (score <= now)
            const now = Date.now();
            const taskIds = await this.redis.zrangebyscore(
              this.SCHEDULER_KEY, 0, now, 'LIMIT', 0, 10
            );
            
            for (const taskId of taskIds) {
              // Try to claim the task (atomic operation)
              const claimed = await this.redis.zrem(this.SCHEDULER_KEY, taskId);
              if (claimed === 0) continue; // Another worker got it
              
              // Execute the task
              const task = await this.redis.get(\`task:\${taskId}\`);
              if (task) {
                const { type, data } = JSON.parse(task);
                const handler = this.handlers.get(type);
                if (handler) {
                  await handler(data);
                }
              }
            }
            
            // Sleep briefly if no tasks
            if (taskIds.length === 0) {
              await new Promise(r => setTimeout(r, 100));
            }
          } catch (error) {
            console.error('Scheduler error:', error);
            await new Promise(r => setTimeout(r, 1000));
          }
        }
      }
      
      stop() {
        this.running = false;
      }
    }
  `,
  
  considerations: [
    'Use ZREM for atomic claim (prevents double processing)',
    'Store task details separately with TTL',
    'Handle worker failures (dead letter queue)',
    'Consider sharding for high volume',
  ],
};
```

## Q12: Explain Redis Cluster and when to use it

```javascript
const REDIS_CLUSTER = {
  whatIsIt: 'Redis Cluster provides automatic sharding across multiple Redis nodes',
  
  howItWorks: {
    hashSlots: 'Data is divided into 16384 hash slots',
    distribution: 'Each node owns a subset of hash slots',
    hashing: 'Key is hashed to determine which slot/node',
    replication: 'Each master can have replica nodes',
  },
  
  keyDistribution: `
    // Keys are distributed based on hash slot
    CLUSTER KEYSLOT "user:123"  // Returns slot number 0-16383
    
    // Use hash tags to ensure related keys go to same slot
    {user:123}:profile
    {user:123}:orders
    {user:123}:preferences
    // All these go to same slot because of {user:123}
  `,
  
  whenToUse: [
    'Dataset larger than single node memory',
    'Need horizontal write scaling',
    'Can tolerate brief unavailability during failover',
    'Don\'t need complex multi-key operations across different slots',
  ],
  
  limitations: [
    'Multi-key operations require keys in same slot',
    'More complex to operate than single instance',
    'Slight latency overhead for redirects',
    'Transactions limited to same slot',
  ],
  
  nodeJsConfig: `
    import { Redis } from 'ioredis';
    
    const cluster = new Redis.Cluster([
      { host: 'node1.redis.example.com', port: 6379 },
      { host: 'node2.redis.example.com', port: 6379 },
      { host: 'node3.redis.example.com', port: 6379 },
    ], {
      redisOptions: {
        password: 'your-password',
        tls: {},
      },
      scaleReads: 'slave', // Read from replicas
      clusterRetryStrategy: (times) => Math.min(times * 100, 3000),
    });
  `,
};
```

---

# 21. More Coding Challenges (Extended)

## Challenge 8: Implement a Leaky Bucket Rate Limiter

```javascript
/**
 * Leaky Bucket: Requests "leak" out at a constant rate
 * Good for smoothing out bursts
 */
class LeakyBucketRateLimiter {
  constructor(
    private redis: Redis,
    private options: {
      bucketSize: number;    // Maximum requests in bucket
      leakRate: number;      // Requests that "leak" per second
    }
  ) {}
  
  async tryAcquire(key: string): Promise<{
    allowed: boolean;
    currentLevel: number;
    retryAfter?: number;
  }> {
    const bucketKey = `leaky_bucket:${key}`;
    const now = Date.now();
    
    // Lua script for atomic operation
    const script = `
      local bucket_key = KEYS[1]
      local bucket_size = tonumber(ARGV[1])
      local leak_rate = tonumber(ARGV[2])
      local now = tonumber(ARGV[3])
      
      -- Get current bucket state
      local bucket = redis.call('HMGET', bucket_key, 'level', 'last_leak')
      local level = tonumber(bucket[1]) or 0
      local last_leak = tonumber(bucket[2]) or now
      
      -- Calculate how much has leaked since last check
      local elapsed = (now - last_leak) / 1000
      local leaked = elapsed * leak_rate
      level = math.max(0, level - leaked)
      
      -- Try to add new request
      if level < bucket_size then
        level = level + 1
        redis.call('HMSET', bucket_key, 'level', level, 'last_leak', now)
        redis.call('EXPIRE', bucket_key, math.ceil(bucket_size / leak_rate + 60))
        return {1, level}  -- Allowed
      else
        -- Calculate when bucket will have room
        local wait_time = (level - bucket_size + 1) / leak_rate
        return {0, level, wait_time}  -- Denied
      end
    `;
    
    const result = await this.redis.eval(
      script,
      1,
      bucketKey,
      this.options.bucketSize,
      this.options.leakRate,
      now
    );
    
    const [allowed, currentLevel, retryAfter] = result as [number, number, number?];
    
    return {
      allowed: allowed === 1,
      currentLevel,
      retryAfter: retryAfter ? Math.ceil(retryAfter * 1000) : undefined,
    };
  }
}

// Usage
const rateLimiter = new LeakyBucketRateLimiter(redis, {
  bucketSize: 10,   // Max 10 requests in bucket
  leakRate: 1,      // 1 request leaks per second
});

app.use(async (req, res, next) => {
  const result = await rateLimiter.tryAcquire(req.ip);
  
  if (!result.allowed) {
    res.set('Retry-After', Math.ceil(result.retryAfter! / 1000).toString());
    return res.status(429).json({
      error: 'Too many requests',
      retryAfter: result.retryAfter,
    });
  }
  
  next();
});
```

## Challenge 9: Implement a Pub/Sub with Message History

```javascript
/**
 * Regular Pub/Sub loses messages if no subscribers
 * This implementation stores recent messages for late joiners
 */
class PersistentPubSub {
  private readonly HISTORY_SIZE = 100;
  private readonly SUB_REDIS: Redis;
  
  constructor(private redis: Redis) {
    this.SUB_REDIS = redis.duplicate();
  }
  
  async publish(channel: string, message: any): Promise<void> {
    const envelope = {
      id: Date.now().toString() + '-' + Math.random().toString(36).slice(2),
      timestamp: Date.now(),
      data: message,
    };
    
    const pipeline = this.redis.pipeline();
    
    // Add to history (sorted set with timestamp as score)
    pipeline.zadd(
      `channel:${channel}:history`,
      envelope.timestamp,
      JSON.stringify(envelope)
    );
    
    // Trim history to max size
    pipeline.zremrangebyrank(`channel:${channel}:history`, 0, -this.HISTORY_SIZE - 1);
    
    // Set TTL on history (24 hours)
    pipeline.expire(`channel:${channel}:history`, 86400);
    
    // Publish to real-time subscribers
    pipeline.publish(channel, JSON.stringify(envelope));
    
    await pipeline.exec();
  }
  
  async subscribe(
    channel: string,
    handler: (message: any) => void,
    options: { replayFrom?: number } = {}
  ): Promise<() => void> {
    // First, replay history if requested
    if (options.replayFrom) {
      const history = await this.redis.zrangebyscore(
        `channel:${channel}:history`,
        options.replayFrom,
        '+inf'
      );
      
      for (const item of history) {
        const envelope = JSON.parse(item);
        handler(envelope);
      }
    }
    
    // Then subscribe to real-time messages
    await this.SUB_REDIS.subscribe(channel);
    
    const messageHandler = (ch: string, msg: string) => {
      if (ch === channel) {
        handler(JSON.parse(msg));
      }
    };
    
    this.SUB_REDIS.on('message', messageHandler);
    
    // Return unsubscribe function
    return async () => {
      this.SUB_REDIS.off('message', messageHandler);
      await this.SUB_REDIS.unsubscribe(channel);
    };
  }
  
  async getHistory(
    channel: string,
    options: { since?: number; limit?: number } = {}
  ): Promise<any[]> {
    const { since = 0, limit = 100 } = options;
    
    const history = await this.redis.zrangebyscore(
      `channel:${channel}:history`,
      since,
      '+inf',
      'LIMIT',
      0,
      limit
    );
    
    return history.map(item => JSON.parse(item));
  }
}

// Usage
const pubsub = new PersistentPubSub(redis);

// Publisher
await pubsub.publish('chat:room:123', {
  type: 'message',
  userId: 'user-456',
  text: 'Hello everyone!',
});

// Subscriber with history replay
const unsubscribe = await pubsub.subscribe(
  'chat:room:123',
  (envelope) => {
    console.log('Received:', envelope.data);
  },
  {
    replayFrom: Date.now() - 60000, // Replay last minute of messages
  }
);
```

---

# 19. Advanced Message Queue Patterns

## 19.1 Dead Letter Queue (DLQ) Implementation

```javascript
// DLQ for handling failed messages
const Queue = require('bullmq').Queue;
const Worker = require('bullmq').Worker;

class MessageProcessor {
  constructor(redis) {
    this.mainQueue = new Queue('main-queue', { connection: redis });
    this.dlq = new Queue('dead-letter-queue', { connection: redis });
    this.maxRetries = 3;
  }

  async processWithDLQ() {
    const worker = new Worker(
      'main-queue',
      async (job) => {
        try {
          await this.handleMessage(job.data);
        } catch (error) {
          // Check if max retries exceeded
          const attemptsMade = job.attemptsMade;
          
          if (attemptsMade >= this.maxRetries) {
            // Move to DLQ
            await this.dlq.add('failed-message', {
              originalJob: job.data,
              error: error.message,
              stackTrace: error.stack,
              failedAt: new Date().toISOString(),
              attempts: attemptsMade,
              originalQueue: 'main-queue',
            });
            
            console.log(`Message moved to DLQ after ${attemptsMade} attempts`);
          } else {
            // Re-throw to trigger retry
            throw error;
          }
        }
      },
      {
        connection: redis,
        attempts: this.maxRetries,
        backoff: {
          type: 'exponential',
          delay: 1000,
        },
      }
    );

    return worker;
  }

  // Process DLQ - manual review or reprocessing
  async processDLQ() {
    const worker = new Worker(
      'dead-letter-queue',
      async (job) => {
        // Log for manual review
        console.log('DLQ Message:', {
          id: job.id,
          originalJob: job.data.originalJob,
          error: job.data.error,
          failedAt: job.data.failedAt,
        });

        // Optionally: attempt to fix and reprocess
        // await this.mainQueue.add('retry', job.data.originalJob);
      },
      { connection: redis }
    );

    return worker;
  }

  // Reprocess DLQ messages
  async reprocessDLQ(filter = {}) {
    const jobs = await this.dlq.getJobs(['completed', 'failed', 'waiting']);
    
    let reprocessed = 0;
    for (const job of jobs) {
      // Apply filter if provided
      if (filter.errorContains && 
          !job.data.error.includes(filter.errorContains)) {
        continue;
      }

      // Move back to main queue
      await this.mainQueue.add('reprocessed', job.data.originalJob);
      await job.remove();
      reprocessed++;
    }

    return { reprocessed, total: jobs.length };
  }
}
```

## 19.2 Priority Queue with Multiple Levels

```javascript
class PriorityQueueManager {
  constructor(redis) {
    this.redis = redis;
    
    // Create queues for different priority levels
    this.queues = {
      critical: new Queue('priority-critical', { connection: redis }),
      high: new Queue('priority-high', { connection: redis }),
      normal: new Queue('priority-normal', { connection: redis }),
      low: new Queue('priority-low', { connection: redis }),
    };
  }

  async addJob(data, priority = 'normal') {
    const queue = this.queues[priority];
    if (!queue) {
      throw new Error(`Unknown priority: ${priority}`);
    }

    return queue.add('task', data, {
      priority: this.getPriorityValue(priority),
    });
  }

  getPriorityValue(priority) {
    const values = { critical: 1, high: 2, normal: 3, low: 4 };
    return values[priority] || 3;
  }

  // Worker that processes in priority order
  startPriorityWorker(processor) {
    const workers = [];

    // Process critical with more concurrency
    workers.push(new Worker(
      'priority-critical',
      processor,
      { connection: this.redis, concurrency: 10 }
    ));

    // High priority
    workers.push(new Worker(
      'priority-high',
      processor,
      { connection: this.redis, concurrency: 5 }
    ));

    // Normal priority
    workers.push(new Worker(
      'priority-normal',
      processor,
      { connection: this.redis, concurrency: 3 }
    ));

    // Low priority - only run when others are empty
    workers.push(new Worker(
      'priority-low',
      async (job) => {
        // Check if higher priority queues have work
        const [criticalCount, highCount, normalCount] = await Promise.all([
          this.queues.critical.count(),
          this.queues.high.count(),
          this.queues.normal.count(),
        ]);

        if (criticalCount > 0 || highCount > 0 || normalCount > 0) {
          // Delay low priority if higher priority work exists
          await new Promise(r => setTimeout(r, 5000));
        }

        return processor(job);
      },
      { connection: this.redis, concurrency: 1 }
    ));

    return workers;
  }
}

// Usage
const priorityQueue = new PriorityQueueManager(redis);

// Add jobs with different priorities
await priorityQueue.addJob({ task: 'payment-alert' }, 'critical');
await priorityQueue.addJob({ task: 'user-notification' }, 'high');
await priorityQueue.addJob({ task: 'report-generation' }, 'normal');
await priorityQueue.addJob({ task: 'cleanup' }, 'low');

// Start workers
priorityQueue.startPriorityWorker(async (job) => {
  console.log(`Processing ${job.name} from ${job.queueName}`);
  await processTask(job.data);
});
```

---

# 20. Cache Consistency Patterns

## 20.1 Cache Invalidation Strategies

```javascript
class CacheConsistencyManager {
  constructor(redis, db) {
    this.redis = redis;
    this.db = db;
    this.eventEmitter = new EventEmitter();
  }

  // Pattern 1: Write-Through with Immediate Invalidation
  async writeThrough(key, data, dbUpdater) {
    const transaction = await this.db.transaction();
    
    try {
      // Update database
      await dbUpdater(transaction);
      
      // Update cache immediately
      await this.redis.set(key, JSON.stringify(data));
      
      await transaction.commit();
    } catch (error) {
      await transaction.rollback();
      // Invalidate cache on failure
      await this.redis.del(key);
      throw error;
    }
  }

  // Pattern 2: Eventual Consistency with Events
  async writeWithEventualConsistency(entity, data) {
    // Write to database
    const result = await this.db.update(entity, data);
    
    // Publish invalidation event
    await this.redis.publish('cache:invalidate', JSON.stringify({
      entity,
      id: data.id,
      timestamp: Date.now(),
    }));
    
    return result;
  }

  // Subscribe to invalidation events
  setupInvalidationListener() {
    const subscriber = this.redis.duplicate();
    
    subscriber.subscribe('cache:invalidate', (message) => {
      const { entity, id } = JSON.parse(message);
      
      // Invalidate all related cache keys
      const patterns = [
        `${entity}:${id}`,
        `${entity}:list:*`,
        `${entity}:count`,
      ];
      
      patterns.forEach(async (pattern) => {
        const keys = await this.redis.keys(pattern);
        if (keys.length > 0) {
          await this.redis.del(...keys);
        }
      });
    });
  }

  // Pattern 3: Version-Based Cache
  async getWithVersion(key, fetcher) {
    const versionKey = `${key}:version`;
    const dataKey = `${key}:data`;
    
    // Get current version
    const version = await this.redis.get(versionKey);
    
    // Check if cached data is current
    const cached = await this.redis.hgetall(dataKey);
    if (cached.version === version) {
      return JSON.parse(cached.data);
    }
    
    // Fetch fresh data
    const data = await fetcher();
    const newVersion = Date.now().toString();
    
    // Update cache with version
    await this.redis.multi()
      .hset(dataKey, { data: JSON.stringify(data), version: newVersion })
      .set(versionKey, newVersion)
      .exec();
    
    return data;
  }

  // Increment version to invalidate
  async invalidateByVersion(key) {
    const versionKey = `${key}:version`;
    await this.redis.incr(versionKey);
  }

  // Pattern 4: Tag-Based Invalidation
  async setWithTags(key, data, tags, ttl = 3600) {
    const pipeline = this.redis.pipeline();
    
    // Store data
    pipeline.setex(key, ttl, JSON.stringify(data));
    
    // Add key to each tag set
    for (const tag of tags) {
      pipeline.sadd(`tag:${tag}`, key);
      pipeline.expire(`tag:${tag}`, ttl);
    }
    
    await pipeline.exec();
  }

  async invalidateByTag(tag) {
    const keys = await this.redis.smembers(`tag:${tag}`);
    
    if (keys.length > 0) {
      await this.redis.del(...keys, `tag:${tag}`);
    }
    
    return keys.length;
  }
}

// Usage
const cacheManager = new CacheConsistencyManager(redis, db);

// Tag-based caching
await cacheManager.setWithTags(
  'user:123',
  userData,
  ['users', 'team:456', 'active-users'],
  3600
);

// Invalidate all users cache
await cacheManager.invalidateByTag('users');

// Invalidate all cache for a specific team
await cacheManager.invalidateByTag('team:456');
```

---

# 21. Redis Observability & Monitoring

## 21.1 Comprehensive Redis Monitoring

```javascript
class RedisMonitor {
  constructor(redis) {
    this.redis = redis;
    this.metrics = {
      commands: new Map(),
      latencies: [],
      errors: [],
      keyspaceEvents: [],
    };
  }

  // Monitor all commands
  startCommandMonitoring() {
    // Create a separate connection for monitoring
    const monitor = this.redis.duplicate();
    
    monitor.monitor((err, monitor) => {
      if (err) {
        console.error('Failed to start Redis monitor:', err);
        return;
      }

      monitor.on('monitor', (time, args, source, database) => {
        const command = args[0].toUpperCase();
        
        // Track command frequency
        const count = this.metrics.commands.get(command) || 0;
        this.metrics.commands.set(command, count + 1);
        
        // Log slow commands
        if (this.isSlowCommand(command, args)) {
          console.log('Slow command detected:', {
            time,
            command,
            args,
            source,
          });
        }
      });
    });
  }

  isSlowCommand(command, args) {
    // KEYS is always slow in production
    if (command === 'KEYS') return true;
    
    // Large SCAN counts
    if (command === 'SCAN' && parseInt(args[2]) > 1000) return true;
    
    // Large MGET operations
    if (command === 'MGET' && args.length > 100) return true;
    
    return false;
  }

  // Collect Redis INFO metrics
  async collectMetrics() {
    const info = await this.redis.info();
    const parsed = this.parseInfo(info);
    
    return {
      timestamp: new Date().toISOString(),
      
      // Memory metrics
      memory: {
        used: parsed.used_memory_human,
        peak: parsed.used_memory_peak_human,
        fragmentation: parsed.mem_fragmentation_ratio,
      },
      
      // Connection metrics
      connections: {
        connected: parseInt(parsed.connected_clients),
        blocked: parseInt(parsed.blocked_clients),
        rejected: parseInt(parsed.rejected_connections),
      },
      
      // Performance metrics
      performance: {
        opsPerSecond: parseInt(parsed.instantaneous_ops_per_sec),
        inputKbps: parseFloat(parsed.instantaneous_input_kbps),
        outputKbps: parseFloat(parsed.instantaneous_output_kbps),
      },
      
      // Hit rate
      cache: {
        hits: parseInt(parsed.keyspace_hits),
        misses: parseInt(parsed.keyspace_misses),
        hitRate: this.calculateHitRate(
          parsed.keyspace_hits,
          parsed.keyspace_misses
        ),
      },
      
      // Keyspace info
      keyspace: {
        totalKeys: await this.redis.dbsize(),
        expiringKeys: parseInt(parsed.expires || 0),
      },
    };
  }

  parseInfo(info) {
    const result = {};
    info.split('\n').forEach(line => {
      const [key, value] = line.split(':');
      if (key && value) {
        result[key.trim()] = value.trim();
      }
    });
    return result;
  }

  calculateHitRate(hits, misses) {
    const h = parseInt(hits) || 0;
    const m = parseInt(misses) || 0;
    const total = h + m;
    return total > 0 ? (h / total * 100).toFixed(2) : 0;
  }

  // Memory analysis
  async analyzeMemory() {
    const samples = 1000;
    const report = {
      totalKeys: await this.redis.dbsize(),
      sampleSize: samples,
      typeDistribution: {},
      largestKeys: [],
      ttlDistribution: {
        noExpiry: 0,
        under1Hour: 0,
        under1Day: 0,
        over1Day: 0,
      },
    };

    // Sample random keys
    let cursor = '0';
    let sampled = 0;

    while (sampled < samples) {
      const [newCursor, keys] = await this.redis.scan(
        cursor,
        'COUNT',
        Math.min(100, samples - sampled)
      );
      cursor = newCursor;

      for (const key of keys) {
        const type = await this.redis.type(key);
        report.typeDistribution[type] = (report.typeDistribution[type] || 0) + 1;

        // Get memory usage (Redis 4.0+)
        const memory = await this.redis.memory('USAGE', key);
        if (memory > 1024 * 1024) { // > 1MB
          report.largestKeys.push({ key, type, memory });
        }

        // Check TTL
        const ttl = await this.redis.ttl(key);
        if (ttl === -1) {
          report.ttlDistribution.noExpiry++;
        } else if (ttl < 3600) {
          report.ttlDistribution.under1Hour++;
        } else if (ttl < 86400) {
          report.ttlDistribution.under1Day++;
        } else {
          report.ttlDistribution.over1Day++;
        }

        sampled++;
      }

      if (cursor === '0') break;
    }

    // Sort largest keys
    report.largestKeys.sort((a, b) => b.memory - a.memory);
    report.largestKeys = report.largestKeys.slice(0, 10);

    return report;
  }

  // Export metrics for Prometheus
  getPrometheusMetrics() {
    const metrics = [];
    
    metrics.push(`# HELP redis_connected_clients Number of client connections`);
    metrics.push(`# TYPE redis_connected_clients gauge`);
    metrics.push(`redis_connected_clients ${this.lastMetrics?.connections?.connected || 0}`);
    
    metrics.push(`# HELP redis_memory_used_bytes Total memory used by Redis`);
    metrics.push(`# TYPE redis_memory_used_bytes gauge`);
    metrics.push(`redis_memory_used_bytes ${this.lastMetrics?.memory?.used || 0}`);
    
    metrics.push(`# HELP redis_cache_hit_rate Cache hit rate percentage`);
    metrics.push(`# TYPE redis_cache_hit_rate gauge`);
    metrics.push(`redis_cache_hit_rate ${this.lastMetrics?.cache?.hitRate || 0}`);
    
    return metrics.join('\n');
  }
}

// Usage
const monitor = new RedisMonitor(redis);

// Start monitoring
monitor.startCommandMonitoring();

// Periodic metrics collection
setInterval(async () => {
  const metrics = await monitor.collectMetrics();
  console.log('Redis Metrics:', metrics);
  
  // Alert on issues
  if (metrics.cache.hitRate < 80) {
    console.warn('Low cache hit rate:', metrics.cache.hitRate);
  }
  
  if (metrics.memory.fragmentation > 1.5) {
    console.warn('High memory fragmentation:', metrics.memory.fragmentation);
  }
}, 60000); // Every minute
```

---

# 22. More Interview Questions (Extended)

## Q13: How do you handle cache stampede/thundering herd?

```javascript
const CACHE_STAMPEDE = {
  problem: "When cache expires, many requests simultaneously hit the database",
  
  solutions: {
    lockBasedRefresh: `
      async function getWithLock(key, fetcher, ttl = 300) {
        const cached = await redis.get(key);
        if (cached) return JSON.parse(cached);
        
        const lockKey = \`lock:\${key}\`;
        const acquired = await redis.set(lockKey, '1', 'NX', 'EX', 10);
        
        if (acquired) {
          try {
            const data = await fetcher();
            await redis.setex(key, ttl, JSON.stringify(data));
            return data;
          } finally {
            await redis.del(lockKey);
          }
        } else {
          // Wait and retry
          await new Promise(r => setTimeout(r, 100));
          return getWithLock(key, fetcher, ttl);
        }
      }
    `,
    
    probabilisticEarlyExpiration: `
      async function getWithProbabilisticRefresh(key, fetcher, ttl = 300) {
        const data = await redis.hgetall(key);
        
        if (Object.keys(data).length === 0) {
          // Cache miss - fetch and store
          const fresh = await fetcher();
          await redis.hmset(key, {
            value: JSON.stringify(fresh),
            expiry: Date.now() + ttl * 1000,
          });
          await redis.expire(key, ttl);
          return fresh;
        }
        
        const remainingTime = data.expiry - Date.now();
        const delta = ttl * 1000; // Original TTL in ms
        const beta = 1; // Tuning parameter
        
        // Probability increases as expiry approaches
        const probability = Math.exp(-remainingTime / (delta * beta));
        
        if (Math.random() < probability) {
          // Refresh in background
          fetcher().then(async (fresh) => {
            await redis.hmset(key, {
              value: JSON.stringify(fresh),
              expiry: Date.now() + ttl * 1000,
            });
          });
        }
        
        return JSON.parse(data.value);
      }
    `,
    
    staleWhileRevalidate: `
      async function getWithSWR(key, fetcher, ttl = 300, staleTtl = 60) {
        const data = await redis.hgetall(key);
        
        if (Object.keys(data).length === 0) {
          // True cache miss
          const fresh = await fetcher();
          await redis.hmset(key, {
            value: JSON.stringify(fresh),
            fetchedAt: Date.now(),
          });
          await redis.expire(key, ttl + staleTtl);
          return fresh;
        }
        
        const age = Date.now() - parseInt(data.fetchedAt);
        const isStale = age > ttl * 1000;
        
        if (isStale) {
          // Return stale data, refresh in background
          fetcher().then(async (fresh) => {
            await redis.hmset(key, {
              value: JSON.stringify(fresh),
              fetchedAt: Date.now(),
            });
          });
        }
        
        return JSON.parse(data.value);
      }
    `,
  },
};
```

## Q14: Explain Redis persistence options (RDB vs AOF)

```javascript
const REDIS_PERSISTENCE = {
  rdb: {
    what: "Point-in-time snapshots",
    config: `
      # redis.conf
      save 900 1      # Save if at least 1 key changed in 900 seconds
      save 300 10     # Save if at least 10 keys changed in 300 seconds
      save 60 10000   # Save if at least 10000 keys changed in 60 seconds
    `,
    pros: [
      "Compact single-file backup",
      "Perfect for backups",
      "Faster restarts than AOF",
      "Forked child process - no performance impact",
    ],
    cons: [
      "Data loss between snapshots",
      "Can take time with large datasets",
      "Fork can cause latency spikes",
    ],
    useCase: "Backup, caching, data that can be regenerated",
  },
  
  aof: {
    what: "Append-only log of all write operations",
    config: `
      # redis.conf
      appendonly yes
      appendfsync always    # Safest, slowest
      appendfsync everysec  # Good balance (default)
      appendfsync no        # Let OS decide
    `,
    pros: [
      "Minimal data loss (at most 1 second)",
      "Append-only is very durable",
      "Readable log file",
      "Auto-rewrite to compact log",
    ],
    cons: [
      "Larger file size than RDB",
      "Slower restarts",
      "Write amplification",
    ],
    useCase: "Mission-critical data, financial applications",
  },
  
  bestPractice: "Use both RDB and AOF for maximum durability",
};
```

---

# 23. More Coding Challenges (Extended)

## Challenge 10: Implement a Distributed Counter

```javascript
class DistributedCounter {
  constructor(redis, name, options = {}) {
    this.redis = redis;
    this.name = name;
    this.shards = options.shards || 10;
    this.syncInterval = options.syncInterval || 5000;
    this.localBuffer = 0;
    
    // Start periodic sync
    this.startSync();
  }

  getShardKey(shard) {
    return `counter:${this.name}:shard:${shard}`;
  }

  // Increment locally, sync periodically
  increment(amount = 1) {
    this.localBuffer += amount;
  }

  // Sync local buffer to Redis
  async sync() {
    if (this.localBuffer === 0) return;
    
    const amount = this.localBuffer;
    this.localBuffer = 0;
    
    // Randomly choose a shard to distribute load
    const shard = Math.floor(Math.random() * this.shards);
    const key = this.getShardKey(shard);
    
    await this.redis.incrby(key, amount);
  }

  // Get total count from all shards
  async getCount() {
    const pipeline = this.redis.pipeline();
    
    for (let i = 0; i < this.shards; i++) {
      pipeline.get(this.getShardKey(i));
    }
    
    const results = await pipeline.exec();
    
    let total = this.localBuffer;
    for (const [err, value] of results) {
      if (!err && value) {
        total += parseInt(value);
      }
    }
    
    return total;
  }

  // Reset all shards
  async reset() {
    const pipeline = this.redis.pipeline();
    
    for (let i = 0; i < this.shards; i++) {
      pipeline.del(this.getShardKey(i));
    }
    
    await pipeline.exec();
    this.localBuffer = 0;
  }

  startSync() {
    this.syncTimer = setInterval(() => {
      this.sync().catch(console.error);
    }, this.syncInterval);
  }

  stop() {
    if (this.syncTimer) {
      clearInterval(this.syncTimer);
    }
    return this.sync(); // Final sync
  }
}

// Usage: High-throughput counter
const pageViews = new DistributedCounter(redis, 'pageviews', {
  shards: 20,
  syncInterval: 1000,
});

// Increment on each page view (no Redis call)
pageViews.increment();

// Get total (reads from all shards)
const total = await pageViews.getCount();
console.log(`Total page views: ${total}`);
```

## Challenge 11: Implement a Redis-Based Feature Flag System

```javascript
class FeatureFlagManager {
  constructor(redis) {
    this.redis = redis;
    this.keyPrefix = 'feature_flags:';
    this.cache = new Map();
    this.cacheTTL = 60000; // 1 minute local cache
  }

  async setFlag(flagName, config) {
    const key = `${this.keyPrefix}${flagName}`;
    const data = {
      enabled: config.enabled ?? false,
      percentage: config.percentage ?? 100,
      whitelist: config.whitelist ?? [],
      blacklist: config.blacklist ?? [],
      rules: config.rules ?? [],
      metadata: {
        updatedAt: new Date().toISOString(),
        updatedBy: config.updatedBy,
      },
    };
    
    await this.redis.set(key, JSON.stringify(data));
    this.cache.delete(flagName);
    
    // Publish update for other instances
    await this.redis.publish('feature_flags:update', JSON.stringify({
      flag: flagName,
      action: 'update',
    }));
    
    return data;
  }

  async getFlag(flagName) {
    // Check local cache
    const cached = this.cache.get(flagName);
    if (cached && cached.expires > Date.now()) {
      return cached.value;
    }
    
    const key = `${this.keyPrefix}${flagName}`;
    const data = await this.redis.get(key);
    
    if (!data) return null;
    
    const parsed = JSON.parse(data);
    
    // Cache locally
    this.cache.set(flagName, {
      value: parsed,
      expires: Date.now() + this.cacheTTL,
    });
    
    return parsed;
  }

  async isEnabled(flagName, context = {}) {
    const flag = await this.getFlag(flagName);
    
    if (!flag) return false;
    if (!flag.enabled) return false;
    
    const userId = context.userId;
    const userEmail = context.email;
    
    // Check blacklist first
    if (flag.blacklist.includes(userId) || 
        flag.blacklist.includes(userEmail)) {
      return false;
    }
    
    // Check whitelist
    if (flag.whitelist.includes(userId) || 
        flag.whitelist.includes(userEmail)) {
      return true;
    }
    
    // Check custom rules
    for (const rule of flag.rules) {
      if (this.evaluateRule(rule, context)) {
        return rule.enabled ?? true;
      }
    }
    
    // Percentage rollout
    if (flag.percentage < 100 && userId) {
      const hash = this.hashUserId(userId, flagName);
      return hash < flag.percentage;
    }
    
    return flag.percentage === 100;
  }

  evaluateRule(rule, context) {
    // Simple rule evaluation
    const value = context[rule.field];
    
    switch (rule.operator) {
      case 'equals':
        return value === rule.value;
      case 'contains':
        return String(value).includes(rule.value);
      case 'in':
        return rule.value.includes(value);
      case 'gt':
        return value > rule.value;
      case 'lt':
        return value < rule.value;
      default:
        return false;
    }
  }

  hashUserId(userId, flagName) {
    const crypto = require('crypto');
    const hash = crypto
      .createHash('md5')
      .update(`${userId}:${flagName}`)
      .digest('hex');
    
    // Convert first 8 hex chars to percentage (0-100)
    return parseInt(hash.substring(0, 8), 16) % 100;
  }

  // Subscribe to flag updates
  subscribeToUpdates() {
    const subscriber = this.redis.duplicate();
    
    subscriber.subscribe('feature_flags:update', (message) => {
      const { flag } = JSON.parse(message);
      this.cache.delete(flag);
    });
  }
}

// Usage
const flags = new FeatureFlagManager(redis);

// Set up a feature flag
await flags.setFlag('new_checkout', {
  enabled: true,
  percentage: 50, // 50% rollout
  whitelist: ['user_1', 'user_2'], // Always enabled for these users
  blacklist: [], // Never enabled for these users
  rules: [
    { field: 'plan', operator: 'equals', value: 'premium', enabled: true },
    { field: 'country', operator: 'in', value: ['US', 'UK'], enabled: true },
  ],
  updatedBy: 'admin@example.com',
});

// Check if enabled for a user
const isEnabled = await flags.isEnabled('new_checkout', {
  userId: 'user_123',
  email: 'user@example.com',
  plan: 'free',
  country: 'US',
});

if (isEnabled) {
  renderNewCheckout();
} else {
  renderOldCheckout();
}
```

---

**🎉 Part 3 Complete: Redis, Caching & Background Jobs (Fully Extended)**

**Topics Covered:**
- Redis Fundamentals & Data Structures
- Caching Strategies (Cache-Aside, Write-Through)
- Session Management
- Pub/Sub Messaging
- BullMQ Job Queues
- Worker Implementation
- Socket.io Real-time Communication
- Scaling Patterns
- Redis Transactions & Lua Scripts
- Distributed Locking (Redlock)
- Redis Streams (Event Sourcing)
- Job Priority & Scheduling
- Presence Systems
- Redis Cluster Mode
- Advanced Caching (Stampede Prevention, SWR, Multi-Level)
- RabbitMQ Integration
- Kafka Basics
- Redis Monitoring & Debugging
- Event-Driven Architecture (Event Sourcing, CQRS)
- Advanced BullMQ (Flows, Rate Limiting, Batching)
- Real-Time Analytics & Dashboards
- Time-Series Data
- Advanced Message Queue Patterns (DLQ, Priority Queues)
- Cache Consistency Patterns
- Redis Observability & Monitoring
- 14+ Interview Questions
- 11+ Coding Challenges

**Next: Part 4 - Python & FastAPI**

---

# Appendix A: Caching Fundamentals - Beginner's Guide

## A.1 What is Caching?

```
CACHING = Storing frequently used data in a fast, temporary location.

ANALOGY: The Refrigerator
Your data is like groceries:
- PRIMARY STORAGE (Database) = The grocery store
  - Has everything
  - Takes time to get to
  - Always available

- CACHE (Redis) = Your refrigerator
  - Only has what you use often
  - Super fast to access
  - Might run out (expire)

WITHOUT CACHE:
User requests profile → Query database (50ms) → Return data
User requests profile → Query database (50ms) → Return data
User requests profile → Query database (50ms) → Return data
Total: 150ms for 3 requests

WITH CACHE:
User requests profile → Cache miss → Query database (50ms) → Store in cache → Return
User requests profile → Cache hit (1ms) → Return
User requests profile → Cache hit (1ms) → Return
Total: 52ms for 3 requests (3x faster!)
```

## A.2 Cache Hit vs Cache Miss

```
CACHE HIT: Data found in cache ✓
           → Return immediately (fast!)

CACHE MISS: Data NOT in cache ✗
            → Fetch from database
            → Store in cache for next time
            → Return data

┌─────────────────────────────────────────────────────────────┐
│                      CACHE LOOKUP                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Request: "Get user 123"                                   │
│                                                             │
│   ┌─────────────┐                                           │
│   │   Check     │                                           │
│   │   Cache     │                                           │
│   └──────┬──────┘                                           │
│          │                                                  │
│    ┌─────┴─────┐                                            │
│    │           │                                            │
│   YES         NO                                            │
│    │           │                                            │
│    ▼           ▼                                            │
│ ┌──────┐  ┌─────────────┐                                   │
│ │CACHE │  │ Query       │                                   │
│ │ HIT  │  │ Database    │                                   │
│ │      │  └──────┬──────┘                                   │
│ │ 1ms  │         │                                          │
│ └──┬───┘         ▼                                          │
│    │      ┌─────────────┐                                   │
│    │      │ Store in    │                                   │
│    │      │ Cache       │                                   │
│    │      └──────┬──────┘                                   │
│    │             │                                          │
│    └──────┬──────┘                                          │
│           ▼                                                 │
│    ┌─────────────┐                                          │
│    │ Return Data │                                          │
│    └─────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## A.3 Common Caching Strategies

```javascript
const CACHING_STRATEGIES = {
  
  CacheAside: {
    name: "Cache-Aside (Lazy Loading)",
    howItWorks: `
      1. Application checks cache first
      2. If miss: fetch from DB, store in cache
      3. If hit: return cached data
    `,
    pros: ["Only caches what's needed", "Simple to implement"],
    cons: ["First request is slow (cold cache)", "Data can become stale"],
    implementation: `
      async function getUser(userId) {
        // 1. Check cache
        const cached = await redis.get(\`user:\${userId}\`);
        if (cached) {
          return JSON.parse(cached);  // HIT!
        }
        
        // 2. Miss - fetch from database
        const user = await db.query('SELECT * FROM users WHERE id = ?', [userId]);
        
        // 3. Store in cache for future
        await redis.setex(\`user:\${userId}\`, 3600, JSON.stringify(user));
        
        return user;
      }
    `,
  },
  
  WriteThrough: {
    name: "Write-Through",
    howItWorks: `
      1. Write to cache AND database together
      2. Data always consistent
    `,
    pros: ["Cache always up-to-date", "Reads are fast"],
    cons: ["Writes are slower (2 operations)", "Caches unused data"],
    implementation: `
      async function updateUser(userId, data) {
        // Write to both at once
        await Promise.all([
          db.query('UPDATE users SET ? WHERE id = ?', [data, userId]),
          redis.setex(\`user:\${userId}\`, 3600, JSON.stringify(data)),
        ]);
      }
    `,
  },
  
  WriteBehind: {
    name: "Write-Behind (Write-Back)",
    howItWorks: `
      1. Write ONLY to cache (fast!)
      2. Asynchronously write to database later
    `,
    pros: ["Super fast writes", "Batches database writes"],
    cons: ["Risk of data loss if cache crashes", "More complex"],
    implementation: `
      // Write to cache immediately
      await redis.set(\`user:\${userId}\`, JSON.stringify(data));
      
      // Add to queue for later database write
      await queue.add('sync-to-db', { userId, data });
    `,
  },
  
  ReadThrough: {
    name: "Read-Through",
    howItWorks: `
      1. Application only talks to cache
      2. Cache handles database fetching automatically
    `,
    pros: ["Simpler application code", "Consistent pattern"],
    cons: ["Cache library must support it", "Less control"],
    note: "Often built into caching libraries/CDNs",
  },
};
```

---

# Appendix B: Redis Data Structures Explained

## B.1 Why Different Data Structures?

```
Redis isn't just key-value storage!
Different data structures = Different superpowers.

Like a toolbox:
- Hammer (Strings): Good for hitting nails, not screws
- Screwdriver (Hashes): Good for screws, not nails
- Saw (Lists): Good for cutting, not joining

Use the RIGHT TOOL for the RIGHT JOB!
```

## B.2 Redis Strings

```javascript
/*
 * STRINGS - The Basic Building Block
 * 
 * Use for: Simple values, counters, small objects
 * Think of it as: A labeled box with one thing inside
 */

// Basic operations
await redis.set('name', 'John');         // Store
const name = await redis.get('name');     // Retrieve: "John"

// With expiration
await redis.setex('session:123', 3600, 'user-data');  // Expires in 1 hour

// Counters
await redis.set('visitors', 0);
await redis.incr('visitors');      // 1
await redis.incr('visitors');      // 2
await redis.incrby('visitors', 10); // 12
await redis.decr('visitors');      // 11

// Use cases:
// ✓ Caching JSON (stringified)
// ✓ Page view counters
// ✓ Session tokens
// ✓ Rate limiting counters
```

## B.3 Redis Hashes

```javascript
/*
 * HASHES - Like Objects/Dictionaries
 * 
 * Use for: Storing objects with multiple fields
 * Think of it as: A form with labeled fields
 * 
 * user:1 = {
 *   name: "John",
 *   email: "john@email.com",
 *   age: "25"
 * }
 */

// Set individual fields
await redis.hset('user:1', 'name', 'John');
await redis.hset('user:1', 'email', 'john@email.com');

// Set multiple fields at once
await redis.hset('user:1', {
  name: 'John',
  email: 'john@email.com',
  age: 25
});

// Get operations
const name = await redis.hget('user:1', 'name');       // "John"
const user = await redis.hgetall('user:1');            // All fields
const fields = await redis.hmget('user:1', 'name', 'email');  // Specific fields

// Increment a field
await redis.hincrby('user:1', 'loginCount', 1);

// Check if field exists
const exists = await redis.hexists('user:1', 'email');  // true/false

// Use cases:
// ✓ User profiles
// ✓ Shopping cart items
// ✓ Configuration objects
// ✓ Anything with named fields
```

## B.4 Redis Lists

```javascript
/*
 * LISTS - Ordered Sequences
 * 
 * Use for: Queues, recent items, activity feeds
 * Think of it as: A line of people waiting
 * 
 * recent:posts = ["Post 3", "Post 2", "Post 1"]
 */

// Push to front (left) or back (right)
await redis.lpush('queue', 'task1');  // Add to left
await redis.rpush('queue', 'task2');  // Add to right

// Pop from front or back
const first = await redis.lpop('queue');  // Get from left
const last = await redis.rpop('queue');   // Get from right

// Get range of elements
const items = await redis.lrange('queue', 0, 9);   // First 10 items
const all = await redis.lrange('queue', 0, -1);    // All items

// Get length
const length = await redis.llen('queue');

// Keep only recent N items (trim)
await redis.ltrim('recent:posts', 0, 99);  // Keep only 100 most recent

// Blocking pop (wait for new item)
const [list, item] = await redis.blpop('queue', 5);  // Wait up to 5 seconds

// Use cases:
// ✓ Job queues (FIFO)
// ✓ Recent activity feeds
// ✓ Message history
// ✓ Processing logs
```

## B.5 Redis Sets

```javascript
/*
 * SETS - Unique, Unordered Collections
 * 
 * Use for: Tags, unique items, relationships
 * Think of it as: A bag of unique items (no duplicates!)
 * 
 * user:1:tags = {"javascript", "nodejs", "redis"}
 */

// Add members
await redis.sadd('user:1:tags', 'javascript');
await redis.sadd('user:1:tags', 'nodejs', 'redis');

// Get all members
const tags = await redis.smembers('user:1:tags');  // All tags

// Check membership
const isMember = await redis.sismember('user:1:tags', 'nodejs');  // true

// Remove member
await redis.srem('user:1:tags', 'redis');

// Set operations
const common = await redis.sinter('user:1:tags', 'user:2:tags');  // Intersection
const all = await redis.sunion('user:1:tags', 'user:2:tags');      // Union
const diff = await redis.sdiff('user:1:tags', 'user:2:tags');      // Difference

// Get count
const count = await redis.scard('user:1:tags');

// Use cases:
// ✓ Tags/categories
// ✓ Online users list
// ✓ Unique visitors
// ✓ Friends/followers
// ✓ Common interests (intersection)
```

## B.6 Redis Sorted Sets

```javascript
/*
 * SORTED SETS - Unique Items with Scores
 * 
 * Use for: Leaderboards, rankings, priority queues
 * Think of it as: A scoreboard - each player has a unique score
 * 
 * leaderboard = {
 *   "player1": 1000,
 *   "player2": 800,
 *   "player3": 1200
 * }
 */

// Add members with scores
await redis.zadd('leaderboard', 1000, 'player1');
await redis.zadd('leaderboard', 800, 'player2');
await redis.zadd('leaderboard', 1200, 'player3');

// Get rank (0-indexed, highest score = rank 0)
const rank = await redis.zrevrank('leaderboard', 'player1');  // 1 (second place)

// Get score
const score = await redis.zscore('leaderboard', 'player1');  // 1000

// Increment score
await redis.zincrby('leaderboard', 50, 'player1');  // Now 1050

// Get top N
const top3 = await redis.zrevrange('leaderboard', 0, 2, 'WITHSCORES');
// ['player3', '1200', 'player1', '1050', 'player2', '800']

// Get by score range
const midRange = await redis.zrangebyscore('leaderboard', 800, 1100);

// Use cases:
// ✓ Game leaderboards
// ✓ Priority queues (score = priority)
// ✓ Rate limiting (score = timestamp)
// ✓ Trending content (score = popularity)
// ✓ Time-based data (score = timestamp)
```

---

# Appendix C: Message Queues Explained

## C.1 What is a Message Queue?

```
A MESSAGE QUEUE is like a to-do list that multiple workers share.

WITHOUT A QUEUE:
User uploads image → App processes it (5 seconds) → User waits...
Problem: User experience is terrible!

WITH A QUEUE:
User uploads image → App adds to queue (10ms) → "Upload received!"
                           ↓
                   [Worker processes later]
                           ↓
                   "Your image is ready!" (notification)

ANALOGY: Restaurant Kitchen
- Customer orders (Message Producer)
- Order ticket goes on the rail (Queue)
- Cooks work through tickets (Workers/Consumers)
- Food comes out when ready

Benefits:
✓ User doesn't wait for slow tasks
✓ Can process many tasks in parallel
✓ If worker crashes, message isn't lost (persistence)
✓ Handle traffic spikes (queue absorbs burst)
```

## C.2 Queue Patterns

```javascript
const QUEUE_PATTERNS = {
  
  WorkQueue: {
    name: "Work Queue / Task Queue",
    description: "Multiple workers share tasks",
    diagram: `
      Producer → [Queue] → Worker 1
                        → Worker 2
                        → Worker 3
      
      Each task goes to only ONE worker
    `,
    useCase: "Email sending, image processing, PDF generation",
  },
  
  PubSub: {
    name: "Publish/Subscribe",
    description: "One message goes to ALL subscribers",
    diagram: `
      Publisher → [Topic] → Subscriber 1 (gets copy)
                         → Subscriber 2 (gets copy)
                         → Subscriber 3 (gets copy)
      
      Every subscriber gets EVERY message
    `,
    useCase: "Real-time notifications, logging, event broadcasting",
  },
  
  RequestReply: {
    name: "Request/Reply",
    description: "Send request, wait for response",
    diagram: `
      Client → [Request Queue] → Worker
                                    ↓
      Client ← [Reply Queue]   ←────┘
    `,
    useCase: "RPC-style calls, sync operations via queue",
  },
};
```

## C.3 BullMQ Concepts Simplified

```javascript
/*
 * BULLMQ VOCABULARY
 */

const BULLMQ_CONCEPTS = {
  Queue: {
    meaning: "Collection of jobs waiting to be processed",
    analogy: "A to-do list",
  },
  
  Job: {
    meaning: "A single task to be processed",
    analogy: "One item on the to-do list",
    hasData: "What to process",
    hasOptions: "How to process (priority, retries, delay)",
  },
  
  Worker: {
    meaning: "Code that processes jobs",
    analogy: "A person working through the to-do list",
    note: "You can have multiple workers for same queue",
  },
  
  Producer: {
    meaning: "Code that adds jobs to queue",
    analogy: "The person writing items on the to-do list",
  },
  
  JobStates: {
    waiting: "In queue, not yet picked up",
    active: "Currently being processed",
    completed: "Finished successfully",
    failed: "Finished with error",
    delayed: "Scheduled for later",
    paused: "Queue is paused",
  },
};

// Simple example
import { Queue, Worker } from 'bullmq';

// PRODUCER: Add jobs
const queue = new Queue('email-queue');

await queue.add('send-email', {
  to: 'user@example.com',
  subject: 'Welcome!',
  body: 'Thanks for signing up!',
});

// WORKER: Process jobs
const worker = new Worker('email-queue', async (job) => {
  console.log(`Sending email to ${job.data.to}`);
  await sendEmail(job.data);
  console.log(`Email sent!`);
});

// Event listeners
worker.on('completed', (job) => {
  console.log(`Job ${job.id} completed`);
});

worker.on('failed', (job, err) => {
  console.log(`Job ${job.id} failed: ${err.message}`);
});
```

---

# Appendix D: Real-Time Communication Guide

## D.1 Polling vs WebSockets

```
POLLING: "Are we there yet? Are we there yet? Are we there yet?"
- Client repeatedly asks server for updates
- Simple but inefficient

WEBSOCKETS: "Call me when you have news"
- Server can push updates to client anytime
- Efficient but more complex

COMPARISON:
┌─────────────────┬─────────────────────┬─────────────────────┐
│ Criteria        │ Polling             │ WebSockets          │
├─────────────────┼─────────────────────┼─────────────────────┤
│ Connection      │ New for each request│ Persistent          │
│ Server Push     │ No (client asks)    │ Yes (server sends)  │
│ Latency         │ High (wait for poll)│ Low (instant)       │
│ Server Load     │ High (many requests)│ Lower (one conn)    │
│ Complexity      │ Simple              │ More complex        │
│ Use Case        │ Infrequent updates  │ Real-time updates   │
└─────────────────┴─────────────────────┴─────────────────────┘

POLLING FLOW:
Client: "Any updates?"     Server: "No"
Client: "Any updates?"     Server: "No"
Client: "Any updates?"     Server: "Yes! Here's data"
Client: "Any updates?"     Server: "No"
(continues forever...)

WEBSOCKET FLOW:
Client: "Let's open a connection"
Server: "Connection open"
... (time passes) ...
Server: "Hey! Here's an update"
Server: "Here's another update"
Client: "I want to send something"
... (bidirectional communication) ...
```

## D.2 Socket.io Basics

```javascript
/*
 * SOCKET.IO = WebSockets made easy
 * 
 * Handles:
 * - Connection management
 * - Automatic reconnection
 * - Fallback to polling if WebSocket fails
 * - Rooms (groups of sockets)
 * - Namespaces (separate channels)
 */

// SERVER SIDE
import { Server } from 'socket.io';
import http from 'http';

const server = http.createServer(app);
const io = new Server(server);

io.on('connection', (socket) => {
  console.log('User connected:', socket.id);
  
  // Listen for events from client
  socket.on('chat message', (msg) => {
    console.log('Received:', msg);
    
    // Send to ALL connected clients
    io.emit('chat message', msg);
    
    // Send only to sender
    socket.emit('acknowledgment', 'Message received!');
    
    // Send to everyone EXCEPT sender
    socket.broadcast.emit('new message', msg);
  });
  
  // Join a room
  socket.on('join room', (roomId) => {
    socket.join(roomId);
    // Send to everyone in this room
    io.to(roomId).emit('user joined', socket.id);
  });
  
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.id);
  });
});

// CLIENT SIDE
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000');

socket.on('connect', () => {
  console.log('Connected!', socket.id);
});

// Send message
socket.emit('chat message', 'Hello, world!');

// Listen for messages
socket.on('chat message', (msg) => {
  console.log('New message:', msg);
});

// Join a room
socket.emit('join room', 'room-123');
```

---

**🎉 Part 3 Complete: Redis, Caching & Background Jobs (Fully Extended with Theory)**

**Topics Covered:**
- Redis Fundamentals & Installation
- Redis Commands & Data Types
- Caching Strategies (Cache-Aside, Write-Through, Write-Behind)
- Session Management
- Rate Limiting Patterns
- Distributed Locking
- Pub/Sub Messaging
- Lua Scripting
- BullMQ Queue System
- Job Scheduling & Delayed Jobs
- Job Priority & Scheduling
- Presence Systems
- Redis Cluster Mode
- Advanced Caching (Stampede Prevention, SWR, Multi-Level)
- RabbitMQ Integration
- Kafka Basics
- Redis Monitoring & Debugging
- Event-Driven Architecture (Event Sourcing, CQRS)
- Advanced BullMQ (Flows, Rate Limiting, Batching)
- Real-Time Analytics & Dashboards
- Time-Series Data
- Advanced Message Queue Patterns (DLQ, Priority Queues)
- Cache Consistency Patterns
- Redis Observability & Monitoring
- Caching Fundamentals Theory
- Redis Data Structures Guide
- Message Queue Concepts
- Real-Time Communication Patterns
- 14+ Interview Questions
- 11+ Coding Challenges

**Next: Part 4 - Python & FastAPI**

---

# Appendix E: Distributed Systems Concepts

## E.1 CAP Theorem Explained

```
CAP THEOREM = You can only guarantee 2 out of 3 properties:

C - CONSISTENCY
    Every read receives the most recent write
    
A - AVAILABILITY  
    Every request receives a response (no errors)
    
P - PARTITION TOLERANCE
    System continues to work despite network failures

ANALOGY: The Impossible Triangle
Imagine you're running a chain of bookstores:

CONSISTENCY: All stores have the exact same inventory count
AVAILABILITY: Every customer gets served (store is always open)
PARTITION TOLERANCE: Stores work even if phone lines are down

If phones are down (partition):
- Want consistency? Close stores until phones work (sacrifice availability)
- Want availability? Keep stores open, counts may differ (sacrifice consistency)

REAL WORLD CHOICES:

CP Systems (Consistency + Partition Tolerance):
- Banks, financial systems
- Sacrifice: May reject writes during network issues
- Examples: Traditional RDBMS, ZooKeeper, etcd

AP Systems (Availability + Partition Tolerance):
- Social media, e-commerce
- Sacrifice: Data may be temporarily stale
- Examples: Cassandra, DynamoDB, CouchDB

CA Systems (Consistency + Availability):
- Only possible without network partitions
- Not realistic for distributed systems
- Example: Single-node database

MODERN APPROACH: "Eventual Consistency"
- Accept temporary inconsistency
- Data converges to consistent state over time
- Good for high-scale systems
```

## E.2 Redis in Distributed Systems

```javascript
/*
 * REDIS AS A DISTRIBUTED COORDINATOR
 * 
 * Redis can help coordinate multiple servers:
 * - Distributed locks (prevent race conditions)
 * - Leader election
 * - Rate limiting across instances
 * - Session sharing
 */

// DISTRIBUTED LOCK WITH REDLOCK ALGORITHM
const Redlock = require('redlock');
const redlock = new Redlock([redis]);

async function processPayment(paymentId) {
  // Only one server can process this payment at a time
  const lock = await redlock.acquire([`lock:payment:${paymentId}`], 5000);
  
  try {
    // Check if already processed
    const processed = await redis.get(`processed:${paymentId}`);
    if (processed) {
      return { status: 'already_processed' };
    }
    
    // Process the payment
    await processPaymentLogic(paymentId);
    
    // Mark as processed
    await redis.set(`processed:${paymentId}`, 'true', 'EX', 86400);
    
    return { status: 'success' };
  } finally {
    await lock.release();
  }
}

// LEADER ELECTION
class LeaderElection {
  constructor(redis, serviceName) {
    this.redis = redis;
    this.key = `leader:${serviceName}`;
    this.instanceId = process.env.INSTANCE_ID || uuid();
    this.isLeader = false;
  }
  
  async tryBecomeLeader() {
    // SET key IF NOT EXISTS with TTL
    const result = await this.redis.set(
      this.key, 
      this.instanceId, 
      'NX',  // Only set if doesn't exist
      'EX', 30  // Expires in 30 seconds
    );
    
    this.isLeader = result === 'OK';
    return this.isLeader;
  }
  
  async maintainLeadership() {
    if (!this.isLeader) return false;
    
    // Extend the lock
    const current = await this.redis.get(this.key);
    if (current === this.instanceId) {
      await this.redis.expire(this.key, 30);
      return true;
    }
    
    this.isLeader = false;
    return false;
  }
  
  startHeartbeat() {
    setInterval(async () => {
      if (this.isLeader) {
        await this.maintainLeadership();
      } else {
        await this.tryBecomeLeader();
      }
    }, 10000); // Every 10 seconds
  }
}

// USAGE
const election = new LeaderElection(redis, 'cron-service');
election.startHeartbeat();

// Only leader runs cron jobs
if (election.isLeader) {
  runScheduledJobs();
}
```

---

# Appendix F: Job Queue Best Practices

## F.1 Designing Reliable Jobs

```javascript
/*
 * JOB DESIGN PRINCIPLES
 * 
 * 1. IDEMPOTENT - Safe to run multiple times
 * 2. ATOMIC - All or nothing
 * 3. RECOVERABLE - Can resume after crash
 * 4. OBSERVABLE - Easy to monitor
 */

// BAD: Non-idempotent job
async function badSendEmailJob(job) {
  const { userId } = job.data;
  const user = await User.findById(userId);
  
  // If job fails after sending, retry will send AGAIN!
  await emailService.send(user.email, 'Welcome!');
  await user.update({ welcomeEmailSent: true });
}

// GOOD: Idempotent job
async function goodSendEmailJob(job) {
  const { userId } = job.data;
  const user = await User.findById(userId);
  
  // Check if already done BEFORE doing anything
  if (user.welcomeEmailSent) {
    return { status: 'already_sent', skipped: true };
  }
  
  // Use idempotency key with email service
  const idempotencyKey = `welcome-email-${userId}`;
  await emailService.send({
    to: user.email,
    subject: 'Welcome!',
    idempotencyKey,  // Email service won't send duplicate
  });
  
  await user.update({ welcomeEmailSent: true });
  return { status: 'sent', userId };
}

// GOOD: Checkpointing for long jobs
async function processLargeFileJob(job) {
  const { fileId, lastProcessedLine = 0 } = job.data;
  
  const file = await File.findById(fileId);
  const lines = await readLines(file.path);
  
  for (let i = lastProcessedLine; i < lines.length; i++) {
    await processLine(lines[i]);
    
    // Checkpoint every 100 lines
    if (i % 100 === 0) {
      await job.updateProgress((i / lines.length) * 100);
      await job.update({ data: { ...job.data, lastProcessedLine: i } });
    }
  }
  
  return { processed: lines.length };
}
```

## F.2 Error Handling in Jobs

```javascript
const { Queue, Worker } = require('bullmq');

// Configure retry behavior
const emailQueue = new Queue('emails', {
  defaultJobOptions: {
    attempts: 5,
    backoff: {
      type: 'exponential',
      delay: 1000,  // 1s, 2s, 4s, 8s, 16s
    },
    removeOnComplete: {
      count: 1000,  // Keep last 1000 completed jobs
      age: 24 * 3600,  // Or jobs younger than 24 hours
    },
    removeOnFail: {
      count: 5000,  // Keep last 5000 failed jobs
      age: 7 * 24 * 3600,  // Or 7 days
    },
  },
});

// Worker with comprehensive error handling
const worker = new Worker('emails', async (job) => {
  try {
    return await sendEmail(job.data);
  } catch (error) {
    // Classify error to decide retry behavior
    if (error.code === 'RATE_LIMITED') {
      // Delay retry
      throw new Error(`Rate limited, retry ${job.attemptsMade + 1}`);
    }
    
    if (error.code === 'INVALID_EMAIL') {
      // Don't retry, move to dead letter queue
      await deadLetterQueue.add('invalid-email', {
        originalJob: job.data,
        error: error.message,
      });
      return { status: 'moved_to_dlq' };
    }
    
    throw error;  // Default: retry according to backoff
  }
});

// Event handlers for monitoring
worker.on('completed', (job, result) => {
  console.log(`✅ Job ${job.id} completed`, result);
  metrics.jobsCompleted.inc();
});

worker.on('failed', (job, err) => {
  console.error(`❌ Job ${job.id} failed after ${job.attemptsMade} attempts:`, err);
  metrics.jobsFailed.inc();
  
  if (job.attemptsMade >= 5) {
    alerting.send(`Job ${job.name} failed permanently`, err);
  }
});

worker.on('stalled', (jobId) => {
  console.warn(`⚠️ Job ${jobId} stalled`);
  metrics.jobsStalled.inc();
});
```

---

# Appendix G: Cache Invalidation Strategies

## G.1 The Hardest Problem in Computer Science

```
"There are only two hard things in Computer Science:
cache invalidation and naming things."
- Phil Karlton

WHY IS IT HARD?
- When does cached data become stale?
- How to update cache when source changes?
- What if multiple servers have different cached values?
- What about race conditions?

STRATEGIES:
1. Time-based expiration (TTL)
2. Event-based invalidation
3. Write-through cache
4. Version-based invalidation
```

## G.2 Invalidation Patterns

```javascript
// 1. TIME-BASED EXPIRATION (TTL)
// Simplest approach - cache expires after set time
async function getUser(userId) {
  const cacheKey = `user:${userId}`;
  
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);
  
  const user = await db.users.findById(userId);
  await redis.setex(cacheKey, 3600, JSON.stringify(user));  // 1 hour TTL
  
  return user;
}

// PROS: Simple, no coordination needed
// CONS: Data can be stale up to TTL duration


// 2. EVENT-BASED INVALIDATION
// Clear cache when data changes
async function updateUser(userId, data) {
  await db.users.update(userId, data);
  
  // Invalidate cache immediately
  await redis.del(`user:${userId}`);
  
  // Or publish event for distributed systems
  await redis.publish('user-updated', JSON.stringify({ userId }));
}

// Subscribe to invalidation events (other servers)
subscriber.subscribe('user-updated', (message) => {
  const { userId } = JSON.parse(message);
  localCache.delete(`user:${userId}`);
});


// 3. WRITE-THROUGH CACHE
// Update cache AND database together
async function updateUserWriteThrough(userId, data) {
  // Update both atomically
  await Promise.all([
    db.users.update(userId, data),
    redis.setex(`user:${userId}`, 3600, JSON.stringify(data)),
  ]);
}


// 4. VERSION-BASED INVALIDATION
class VersionedCache {
  async get(key) {
    const data = await redis.hgetall(`cache:${key}`);
    if (!data || !data.value) return null;
    
    // Check if version matches current
    const currentVersion = await this.getCurrentVersion(key);
    if (data.version !== currentVersion) {
      await redis.del(`cache:${key}`);
      return null;
    }
    
    return JSON.parse(data.value);
  }
  
  async set(key, value) {
    const version = await this.getCurrentVersion(key);
    await redis.hset(`cache:${key}`, {
      value: JSON.stringify(value),
      version,
    });
    await redis.expire(`cache:${key}`, 3600);
  }
  
  async invalidate(key) {
    // Increment version instead of deleting
    await redis.incr(`version:${key}`);
  }
  
  async getCurrentVersion(key) {
    return await redis.get(`version:${key}`) || '1';
  }
}


// 5. TAG-BASED INVALIDATION
// Group related cache entries for bulk invalidation
class TaggedCache {
  async set(key, value, tags = []) {
    await redis.setex(`cache:${key}`, 3600, JSON.stringify(value));
    
    // Add key to each tag's set
    for (const tag of tags) {
      await redis.sadd(`tag:${tag}`, key);
    }
  }
  
  async invalidateByTag(tag) {
    const keys = await redis.smembers(`tag:${tag}`);
    if (keys.length > 0) {
      await redis.del(keys.map(k => `cache:${k}`));
    }
    await redis.del(`tag:${tag}`);
  }
}

// Usage
const cache = new TaggedCache();

// Cache user's posts with tags
await cache.set(`user:1:posts`, posts, ['user:1', 'posts']);

// When user updates profile, invalidate all their cached data
await cache.invalidateByTag('user:1');
```

---

# Appendix H: Production Deployment Tips

## H.1 Redis Production Checklist

```bash
# MEMORY CONFIGURATION
# Set max memory limit (don't let Redis use all server memory!)
maxmemory 4gb

# Eviction policy when memory is full
# allkeys-lru: Remove least recently used keys
# volatile-lru: Remove least recently used keys with TTL
# volatile-ttl: Remove keys with shortest TTL
maxmemory-policy allkeys-lru

# PERSISTENCE
# RDB (snapshots) - Good for backups
save 900 1       # Save if 1 key changed in 15 min
save 300 10      # Save if 10 keys changed in 5 min
save 60 10000    # Save if 10000 keys changed in 1 min

# AOF (append-only file) - Better durability
appendonly yes
appendfsync everysec  # Sync every second (good balance)

# Use both for production!
# AOF for disaster recovery, RDB for faster restarts

# SECURITY
# Require password
requirepass your-strong-password

# Disable dangerous commands
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command DEBUG ""
rename-command SHUTDOWN SHUTDOWN_PLEASE

# Bind to specific interface (not 0.0.0.0 in production!)
bind 127.0.0.1 10.0.0.1

# PERFORMANCE
# Increase client output buffer for heavy pub/sub
client-output-buffer-limit pubsub 256mb 64mb 60
```

## H.2 BullMQ Production Configuration

```javascript
import { Queue, Worker, QueueScheduler } from 'bullmq';
import Redis from 'ioredis';

// Create connection with proper settings
const connection = new Redis({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
  password: process.env.REDIS_PASSWORD,
  maxRetriesPerRequest: null,  // Required for BullMQ
  enableReadyCheck: false,
  
  // Reconnect strategy
  retryStrategy: (times) => {
    if (times > 10) {
      console.error('Redis connection failed after 10 attempts');
      return null;
    }
    return Math.min(times * 100, 3000);
  },
});

// Queue with production settings
const queue = new Queue('production-queue', {
  connection,
  defaultJobOptions: {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 1000,
    },
    removeOnComplete: { count: 1000, age: 3600 },
    removeOnFail: { count: 5000, age: 86400 * 7 },
  },
});

// IMPORTANT: QueueScheduler for delayed jobs
const scheduler = new QueueScheduler('production-queue', { connection });

// Worker with concurrency control
const worker = new Worker('production-queue', 
  async (job) => {
    // Your job logic
  },
  {
    connection,
    concurrency: 10,  // Process 10 jobs at once
    limiter: {
      max: 100,
      duration: 1000,  // Max 100 jobs per second
    },
  }
);

// Graceful shutdown
async function shutdown() {
  console.log('Shutting down gracefully...');
  
  // Stop accepting new jobs
  await worker.pause();
  
  // Wait for current jobs to finish (max 30 seconds)
  await worker.close();
  await queue.close();
  await scheduler.close();
  
  console.log('Shutdown complete');
  process.exit(0);
}

process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

---

**🎉 Part 3 Complete: Redis, Caching & Background Jobs (Comprehensive Edition)**

**Total Topics Covered:**
- Redis Fundamentals & Installation
- Redis Commands & All Data Types
- Caching Strategies Complete Guide
- Session Management Patterns
- Rate Limiting Implementations
- Distributed Locking (Redlock)
- Pub/Sub Messaging Patterns
- Lua Scripting for Atomicity
- BullMQ Complete Guide
- Job Scheduling & Delayed Jobs
- Job Priority & Scheduling
- Presence Systems
- Redis Cluster Mode
- Advanced Caching Patterns
- RabbitMQ Integration
- Kafka Basics
- Redis Monitoring & Debugging
- Event-Driven Architecture
- CAP Theorem Explained
- Distributed Systems Concepts
- Leader Election Patterns
- Job Queue Best Practices
- Idempotent Job Design
- Error Handling in Jobs
- Cache Invalidation Strategies
- Tag-Based & Version-Based Invalidation
- Production Deployment Tips
- Redis & BullMQ Configuration
- 16+ Interview Questions
- 13+ Coding Challenges

**Next: Part 4 - Python & FastAPI**


