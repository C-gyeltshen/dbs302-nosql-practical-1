# DBS302 NoSQL Database Management

## Practical 1 Report: Setting Up Redis, MongoDB, and Cassandra

### Title

Setting up Redis, MongoDB, and Cassandra, implementing a social media data model, and contrasting NoSQL query patterns.

### Aim

To set up three different NoSQL databases, Redis, MongoDB, and Cassandra, in a local Docker environment, implement a simple social media data model in each database, perform basic CRUD and query operations, and compare their data modelling approaches, query patterns, and performance characteristics.

### Objectives

- Install and run Redis, MongoDB, and Cassandra using Docker Compose.
- Understand the data model used by each database:
  - Redis as a key-value store.
  - MongoDB as a document database.
  - Cassandra as a column-family database.
- Implement a social media model containing users, posts, followers, timelines, and feeds.
- Execute practical commands using `redis-cli`, `mongosh`, and `cqlsh`.
- Compare the strengths, limitations, and suitable use cases of the three NoSQL systems.

## 1. Introduction

NoSQL databases are designed for flexible, scalable, and high-performance data storage. Unlike relational databases, they do not all follow a fixed table-based schema. This practical uses three major NoSQL databases to implement the same social media use case and observe how each database solves the same problem differently.

Redis is an in-memory key-value database. It is very fast and is commonly used for caching, counters, sessions, queues, and real-time features. MongoDB stores data as BSON documents and is suitable for flexible records, nested data, and rich queries. Cassandra stores data in partitioned column-family tables and is designed for distributed, write-heavy workloads with high availability.

The social media data model used in this practical includes user profiles, posts, follower relationships, timelines, likes, comments, and news feeds.

## 2. Software and Hardware Requirements

| Requirement | Details |
|---|---|
| Operating system | macOS / Windows / Linux |
| Container platform | Docker Desktop |
| Databases | Redis 7.2, MongoDB 7.0, Cassandra 4.1 |
| CLI tools | `redis-cli`, `mongosh`, `cqlsh` |
| RAM | Minimum 8 GB recommended |
| Disk space | Minimum 10 GB free space |

## 3. Docker Setup

First, the practical directory was created and opened.

```bash
mkdir practical1
cd practical1
```

The following `docker-compose.yml` file was used to run all three databases.

```yaml
version: "3.9"

services:
  redis:
    image: redis:7.2
    container_name: redis_social
    ports:
      - "6379:6379"
    command: redis-server --save 60 1 --loglevel warning
    volumes:
      - redis_data:/data

  mongodb:
    image: mongo:7.0
    container_name: mongo_social
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
    volumes:
      - mongo_data:/data/db

  cassandra:
    image: cassandra:4.1
    container_name: cassandra_social
    ports:
      - "9042:9042"
    environment:
      - CASSANDRA_CLUSTER_NAME=SocialCluster
      - CASSANDRA_DC=datacenter1
      - HEAP_NEWSIZE=128M
      - MAX_HEAP_SIZE=512M
    volumes:
      - cassandra_data:/var/lib/cassandra

volumes:
  redis_data:
  mongo_data:
  cassandra_data:
```

The containers were started with Docker Compose.

```bash
docker compose up -d
```

The running containers were verified using:

```bash
docker ps
```

![Docker containers running](./image/1.png)

## 4. Part A: Redis Key-Value Social Media Model

### 4.1 Connection to Redis

Redis was accessed using the following command:

```bash
docker exec -it redis_social redis-cli
```

![Redis CLI connection](./image/2.png)

The Redis server connection was tested using `PING`.

```redis
PING
```

Expected response:

```text
PONG
```

![Redis PING output](./image/3.png)

### 4.2 Redis Data Model

Redis stores data as keys and values. The value can be a string, hash, list, set, or sorted set. In this practical:

| Redis structure | Purpose in social media model |
|---|---|
| Hash | User profile and post details |
| Set | Followers and following relationships |
| List | User timeline |
| Sorted Set | Chronological news feed |
| String counter | Like count |

### 4.3 Creating User Profiles with Hashes

```redis
HSET user:1001 username "alice" name "Alice Johnson" bio "Software engineer and coffee lover." joined "2024-01-15" followers_count 0 following_count 0
HSET user:1002 username "bob" name "Bob Smith" bio "Tech enthusiast and open-source contributor." joined "2024-02-20" followers_count 0 following_count 0
HSET user:1003 username "carol" name "Carol Williams" bio "Designer and digital artist." joined "2024-03-10" followers_count 0 following_count 0
```

![Redis user hashes](./image/4.png)

The complete profile for Alice was retrieved.

```redis
HGETALL user:1001
```

![Redis HGETALL output](./image/5.png)

A single field was retrieved from the user hash.

```redis
HGET user:1001 username
```

![Redis HGET output](./image/6.png)

### 4.4 Modelling Followers with Sets

Redis sets were used because a user should not appear more than once in the follower or following list.

```redis
SADD following:1001 1002 1003
SADD followers:1002 1001
SADD followers:1003 1001
SADD following:1002 1003
SADD followers:1003 1002
```

![Redis follower sets](./image/7.png)

The users followed by Alice were retrieved.

```redis
SMEMBERS following:1001
```

![Redis SMEMBERS output](./image/8.png)

The follow relationship between Alice and Bob was checked.

```redis
SISMEMBER following:1001 1002
```

![Redis SISMEMBER output](./image/9.png)

Mutual following was calculated using set intersection.

```redis
SINTERSTORE mutual:1001:1002 following:1001 following:1002
SMEMBERS mutual:1001:1002
```

![Redis set intersection output](./image/10.png)

Follower and following counts were updated atomically.

```redis
HINCRBY user:1001 following_count 2
HINCRBY user:1002 followers_count 1
HINCRBY user:1003 followers_count 2
```

![Redis HINCRBY output](./image/11.png)

### 4.5 Creating Posts and Timelines

Each post was stored as a Redis hash.

```redis
HSET post:p001 user_id 1001 content "Just set up my NoSQL development environment. Redis is incredibly fast!" timestamp "2025-05-01T10:00:00Z" likes 0
HSET post:p002 user_id 1001 content "MongoDB's document model makes data modeling so intuitive." timestamp "2025-05-01T11:30:00Z" likes 0
HSET post:p003 user_id 1002 content "Learning about CAP theorem today. Fascinating trade-offs in distributed systems." timestamp "2025-05-01T09:00:00Z" likes 0
```

![Redis post hashes](./image/12.png)

Post IDs were pushed into user timelines using lists.

```redis
LPUSH timeline:1001 p001 p002
LPUSH timeline:1002 p003
```

![Redis timeline LPUSH output](./image/13.png)

Alice's recent posts were retrieved.

```redis
LRANGE timeline:1001 0 9
```

![Redis LRANGE output](./image/14.png)

### 4.6 Creating News Feed with Sorted Set

A sorted set was used to maintain posts in timestamp order.

```redis
ZADD feed:1003 1746345600 p001
ZADD feed:1003 1746352200 p002
ZADD feed:1003 1746338400 p003
```

![Redis ZADD output](./image/15.png)

Carol's feed was retrieved in reverse chronological order.

```redis
ZREVRANGE feed:1003 0 9 WITHSCORES
```

![Redis ZREVRANGE output](./image/16.png)

### 4.7 Like Counter

Redis atomic increment was used for counting likes.

```redis
INCR post:p001:likes
INCR post:p001:likes
INCR post:p001:likes
GET post:p001:likes
```

![Redis like counter output](./image/17.png)

### 4.8 Redis Observations

Redis was the fastest and simplest database for counters, timelines, membership checks, and feed ordering. However, it requires careful key naming and application-side logic because it does not provide joins or rich ad-hoc querying.

## 5. Part B: MongoDB Document Social Media Model

### 5.1 Connection to MongoDB

MongoDB was accessed using:

```bash
docker exec -it mongo_social mongosh -u admin -p password123 --authenticationDatabase admin
```

![MongoDB shell connection](./image/18.png)

The database was selected.

```javascript
use social_media_db
```

![MongoDB database selection](./image/19.png)

### 5.2 MongoDB Data Model

MongoDB stores data as BSON documents inside collections. This model is suitable for social media data because posts can contain embedded arrays such as likes, comments, and tags.

### 5.3 Creating Users Collection

```javascript
db.users.insertMany([
  {
    _id: "user_1001",
    username: "alice",
    name: "Alice Johnson",
    bio: "Software engineer and coffee lover.",
    joined: new Date("2024-01-15"),
    followers_count: 2,
    following_count: 1,
    following: ["user_1002", "user_1003"]
  },
  {
    _id: "user_1002",
    username: "bob",
    name: "Bob Smith",
    bio: "Tech enthusiast and open-source contributor.",
    joined: new Date("2024-02-20"),
    followers_count: 1,
    following_count: 1,
    following: ["user_1003"]
  },
  {
    _id: "user_1003",
    username: "carol",
    name: "Carol Williams",
    bio: "Designer and digital artist.",
    joined: new Date("2024-03-10"),
    followers_count: 2,
    following_count: 0,
    following: []
  }
])
```

![MongoDB users insert output](./image/20.png)

### 5.4 Creating Posts Collection

Each post document contains content, author details, likes, comments, and tags.

```javascript
db.posts.insertMany([
  {
    _id: "post_p001",
    user_id: "user_1001",
    username: "alice",
    content: "Just set up my NoSQL development environment. Redis is incredibly fast!",
    created_at: new Date("2025-05-01T10:00:00Z"),
    likes: [],
    comments: [],
    tags: ["redis", "nosql", "databases"]
  },
  {
    _id: "post_p002",
    user_id: "user_1001",
    username: "alice",
    content: "MongoDB's document model makes data modeling so intuitive.",
    created_at: new Date("2025-05-01T11:30:00Z"),
    likes: ["user_1002"],
    comments: [
      {
        user_id: "user_1002",
        username: "bob",
        text: "Absolutely agree! Especially for nested data.",
        created_at: new Date("2025-05-01T12:00:00Z")
      }
    ],
    tags: ["mongodb", "nosql", "datamodeling"]
  },
  {
    _id: "post_p003",
    user_id: "user_1002",
    username: "bob",
    content: "Learning about CAP theorem today. Fascinating trade-offs in distributed systems.",
    created_at: new Date("2025-05-01T09:00:00Z"),
    likes: ["user_1001", "user_1003"],
    comments: [],
    tags: ["cap", "distributed-systems", "nosql"]
  },
  {
    _id: "post_p004",
    user_id: "user_1003",
    username: "carol",
    content: "Designed a new UI mockup for a social feed. Sharing soon!",
    created_at: new Date("2025-05-01T14:00:00Z"),
    likes: [],
    comments: [],
    tags: ["design", "ui", "ux"]
  }
])
```

![MongoDB posts insert output](./image/21.png)

### 5.5 Basic Read Queries

All posts by Alice were retrieved.

```javascript
db.posts.find({ user_id: "user_1001" }).pretty()
```

![MongoDB find posts by user output](./image/22.png)

Projection was used to return only selected fields.

```javascript
db.posts.find(
  { user_id: "user_1001" },
  { content: 1, created_at: 1, _id: 0 }
)
```

![MongoDB projection output](./image/23.png)

Posts containing the tag `nosql` were retrieved.

```javascript
db.posts.find({ tags: "nosql" }).pretty()
```

![MongoDB tag query output](./image/24.png)

Posts with at least one like were retrieved.

```javascript
db.posts.find({ "likes.0": { $exists: true } })
```

![MongoDB likes query output](./image/25.png)

### 5.6 Update Operations

A like was added to a post.

```javascript
db.posts.updateOne(
  { _id: "post_p001" },
  {
    $push: { likes: "user_1003" },
    $inc: { likes_count: 1 }
  }
)
```

![MongoDB update like output](./image/26.png)

A comment was added to a post.

```javascript
db.posts.updateOne(
  { _id: "post_p001" },
  {
    $push: {
      comments: {
        user_id: "user_1003",
        username: "carol",
        text: "Great setup! Which OS are you using?",
        created_at: new Date()
      }
    }
  }
)
```

![MongoDB update comment output](./image/27.png)

### 5.7 Aggregation Pipeline for Feed

MongoDB aggregation was used to construct a feed for Alice from users she follows.

```javascript
db.posts.aggregate([
  {
    $match: {
      user_id: { $in: ["user_1002", "user_1003"] }
    }
  },
  {
    $sort: { created_at: -1 }
  },
  {
    $limit: 10
  },
  {
    $project: {
      username: 1,
      content: 1,
      created_at: 1,
      likes_count: { $size: { $ifNull: ["$likes", []] } },
      comments_count: { $size: { $ifNull: ["$comments", []] } }
    }
  }
])
```

![MongoDB aggregation output](./image/28.png)

### 5.8 Indexing and Query Plan

Indexes were created to improve query performance.

```javascript
db.posts.createIndex({ user_id: 1 })
db.posts.createIndex({ user_id: 1, created_at: -1 })
db.posts.createIndex({ content: "text", tags: "text" })
```

A text search query was executed.

```javascript
db.posts.find({ $text: { $search: "distributed systems" } })
```

Indexes were verified.

```javascript
db.posts.getIndexes()
```

![MongoDB index output](./image/29.png)

The query execution plan was checked.

```javascript
db.posts.find({ user_id: "user_1001" }).explain("executionStats")
```

![MongoDB explain output](./image/30.png)

### 5.9 MongoDB Observations

MongoDB was the most flexible database for this use case. It allowed nested comments, arrays of likes, tag searches, projections, updates, and aggregation pipelines. Its query language is much richer than Redis and Cassandra, but indexing is important to avoid slow collection scans on large datasets.

## 6. Part C: Cassandra Column-Family Social Media Model

### 6.1 Connection to Cassandra

Cassandra was accessed using:

```bash
docker exec -it cassandra_social cqlsh
```

The cluster was checked.

```cql
DESCRIBE CLUSTER;
```

![Cassandra cluster output](./image/31.png)

### 6.2 Cassandra Data Model

Cassandra is query-driven. Instead of designing one normalized schema, a separate table is created for each access pattern. The partition key determines where rows are stored, and clustering columns control sort order inside a partition.

### 6.3 Creating Keyspace

```cql
CREATE KEYSPACE IF NOT EXISTS social_media
WITH replication = {
  'class': 'SimpleStrategy',
  'replication_factor': 1
};

USE social_media;
```

![Cassandra keyspace output](./image/32.png)

### 6.4 Users Table

The users table supports lookup by `user_id`.

```cql
CREATE TABLE IF NOT EXISTS users (
    user_id UUID PRIMARY KEY,
    username TEXT,
    name TEXT,
    bio TEXT,
    joined TIMESTAMP,
    followers_count COUNTER
);
```

![Cassandra users table output](./image/33.png)

User records were inserted.

```cql
INSERT INTO users (user_id, username, name, bio, joined)
VALUES (11111111-1111-1111-1111-111111111111, 'alice', 'Alice Johnson', 'Software engineer and coffee lover.', '2024-01-15 00:00:00+0000');

INSERT INTO users (user_id, username, name, bio, joined)
VALUES (22222222-2222-2222-2222-222222222222, 'bob', 'Bob Smith', 'Tech enthusiast and open-source contributor.', '2024-02-20 00:00:00+0000');

INSERT INTO users (user_id, username, name, bio, joined)
VALUES (33333333-3333-3333-3333-333333333333, 'carol', 'Carol Williams', 'Designer and digital artist.', '2024-03-10 00:00:00+0000');
```

![Cassandra users insert output](./image/34.png)

### 6.5 Posts by User Table

This table answers the query: show all posts by a user, ordered by time.

```cql
CREATE TABLE IF NOT EXISTS posts_by_user (
    user_id UUID,
    created_at TIMESTAMP,
    post_id UUID,
    username TEXT,
    content TEXT,
    tags SET<TEXT>,
    likes_count INT,
    PRIMARY KEY (user_id, created_at, post_id)
) WITH CLUSTERING ORDER BY (created_at DESC, post_id ASC);
```

![Cassandra posts_by_user table output](./image/35.png)

Post records were inserted.

```cql
INSERT INTO posts_by_user (user_id, created_at, post_id, username, content, tags, likes_count)
VALUES (
    11111111-1111-1111-1111-111111111111,
    '2025-05-01 10:00:00+0000',
    uuid(),
    'alice',
    'Just set up my NoSQL development environment. Redis is incredibly fast!',
    {'redis', 'nosql', 'databases'},
    0
);

INSERT INTO posts_by_user (user_id, created_at, post_id, username, content, tags, likes_count)
VALUES (
    11111111-1111-1111-1111-111111111111,
    '2025-05-01 11:30:00+0000',
    uuid(),
    'alice',
    'MongoDB''s document model makes data modeling so intuitive.',
    {'mongodb', 'nosql', 'datamodeling'},
    1
);

INSERT INTO posts_by_user (user_id, created_at, post_id, username, content, tags, likes_count)
VALUES (
    22222222-2222-2222-2222-222222222222,
    '2025-05-01 09:00:00+0000',
    uuid(),
    'bob',
    'Learning about CAP theorem today. Fascinating trade-offs in distributed systems.',
    {'cap', 'distributed-systems', 'nosql'},
    2
);
```

![Cassandra posts insert output](./image/36.png)

Posts by Alice were retrieved.

```cql
SELECT username, content, created_at, likes_count
FROM posts_by_user
WHERE user_id = 11111111-1111-1111-1111-111111111111;
```

![Cassandra posts by user output](./image/37.png)

### 6.6 Followers Table

This table answers the query: who follows a given user?

```cql
CREATE TABLE IF NOT EXISTS followers (
    user_id UUID,
    follower_id UUID,
    follower_username TEXT,
    followed_at TIMESTAMP,
    PRIMARY KEY (user_id, follower_id)
);
```

![Cassandra followers table output](./image/38.png)

Follower records were inserted.

```cql
INSERT INTO followers (user_id, follower_id, follower_username, followed_at)
VALUES (11111111-1111-1111-1111-111111111111, 22222222-2222-2222-2222-222222222222, 'bob', toTimestamp(now()));

INSERT INTO followers (user_id, follower_id, follower_username, followed_at)
VALUES (11111111-1111-1111-1111-111111111111, 33333333-3333-3333-3333-333333333333, 'carol', toTimestamp(now()));
```

![Cassandra followers insert output](./image/39.png)

Followers of Alice were retrieved.

```cql
SELECT follower_username, followed_at
FROM followers
WHERE user_id = 11111111-1111-1111-1111-111111111111;
```

![Cassandra followers query output](./image/40.png)

### 6.7 Timeline Table

This table stores a pre-computed feed for each user. It uses the fan-out-on-write approach where a post is duplicated into the timelines of followers.

```cql
CREATE TABLE IF NOT EXISTS timeline_by_user (
    user_id UUID,
    created_at TIMESTAMP,
    post_id UUID,
    author_id UUID,
    author_name TEXT,
    content TEXT,
    likes_count INT,
    PRIMARY KEY (user_id, created_at, post_id)
) WITH CLUSTERING ORDER BY (created_at DESC, post_id ASC);
```

Alice's post was inserted into Bob's and Carol's timelines.

```cql
INSERT INTO timeline_by_user (user_id, created_at, post_id, author_id, author_name, content, likes_count)
VALUES (
    22222222-2222-2222-2222-222222222222,
    '2025-05-01 10:00:00+0000',
    uuid(),
    11111111-1111-1111-1111-111111111111,
    'alice',
    'Just set up my NoSQL development environment. Redis is incredibly fast!',
    0
);

INSERT INTO timeline_by_user (user_id, created_at, post_id, author_id, author_name, content, likes_count)
VALUES (
    33333333-3333-3333-3333-333333333333,
    '2025-05-01 10:00:00+0000',
    uuid(),
    11111111-1111-1111-1111-111111111111,
    'alice',
    'Just set up my NoSQL development environment. Redis is incredibly fast!',
    0
);
```

![Cassandra timeline insert output](./image/41.png)

Bob's news feed was retrieved.

```cql
SELECT author_name, content, created_at, likes_count
FROM timeline_by_user
WHERE user_id = 22222222-2222-2222-2222-222222222222
LIMIT 20;
```

![Cassandra timeline query output](./image/42.png)

### 6.8 Cassandra Tracing

Tracing was enabled to observe query execution.

```cql
TRACING ON;
```

The following query was executed.

```cql
SELECT author_name, content, created_at
FROM timeline_by_user
WHERE user_id = 22222222-2222-2222-2222-222222222222
LIMIT 10;
```

![Cassandra tracing output](./image/43.png)

Tracing was disabled.

```cql
TRACING OFF;
```

![Cassandra tracing off output](./image/44.png)

### 6.9 Cassandra Observations

Cassandra requires the schema to be designed around queries. It does not support flexible filtering like MongoDB. However, when the table is designed correctly, reads are efficient because data is stored by partition key and clustering order. Cassandra is suitable for very large distributed systems and write-heavy workloads.

## 7. Query Pattern Comparison

| Task | Redis | MongoDB | Cassandra |
|---|---|---|---|
| Store user profile | `HSET user:1001 ...` | `db.users.insertOne({...})` | `INSERT INTO users ...` |
| Retrieve user profile | `HGETALL user:1001` | `db.users.findOne({_id: "user_1001"})` | `SELECT * FROM users WHERE user_id = ...` |
| Store followers | `SADD followers:1002 1001` | Array field or separate collection | Separate `followers` table |
| Check follow status | `SISMEMBER following:1001 1002` | Query array membership | Requires table designed for that lookup |
| Store timeline | `LPUSH timeline:1001 p001` | Query posts collection and sort | `posts_by_user` table |
| News feed | Sorted set or manual fan-out | Aggregation pipeline | Pre-computed `timeline_by_user` table |
| Likes | `INCR` counter | `$push` and `$inc` | Counter table or denormalized count |

## 8. Performance and Design Comparison

| Feature | Redis | MongoDB | Cassandra |
|---|---|---|---|
| NoSQL type | Key-value store | Document store | Column-family store |
| Storage style | In-memory key-value data | BSON documents | Partitioned rows |
| Schema | No fixed schema | Flexible schema | Strict table schema |
| Best strength | Very low latency | Flexible querying | Distributed write scalability |
| Query flexibility | Limited | High | Low unless modelled in advance |
| Relationship handling | Manual keys and sets | Embedded or referenced documents | Denormalized tables |
| Horizontal scaling | Redis Cluster | Sharding | Native distributed design |
| Best use case | Cache, sessions, counters, feeds | User profiles, content, flexible app data | Large timelines, logs, high write volume |

## 9. Exercises

### Exercise 1: Redis Trending Hashtags

Trending hashtags can be modelled using a Redis sorted set where the score represents hashtag usage count.

```redis
ZADD trending:hashtags 15 "#nosql"
ZADD trending:hashtags 9 "#redis"
ZADD trending:hashtags 12 "#mongodb"
ZADD trending:hashtags 7 "#cassandra"
ZADD trending:hashtags 20 "#database"

ZREVRANGE trending:hashtags 0 2 WITHSCORES
```

Expected result: the top three hashtags are returned in descending score order, with `#database`, `#nosql`, and `#mongodb` appearing as the highest-scoring values.

### Exercise 2: MongoDB Top Five Most-Liked Posts

The following aggregation calculates the number of likes, joins author data from the `users` collection, and returns the top five posts.

```javascript
db.posts.aggregate([
  {
    $addFields: {
      total_likes: { $size: { $ifNull: ["$likes", []] } }
    }
  },
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "author"
    }
  },
  { $unwind: "$author" },
  { $sort: { total_likes: -1 } },
  { $limit: 5 },
  {
    $project: {
      _id: 1,
      username: "$author.username",
      content: 1,
      total_likes: 1
    }
  }
])
```

### Exercise 3: Cassandra Posts by Tag

A separate Cassandra table is needed because Cassandra cannot efficiently query by a non-key column in `posts_by_user`.

```cql
CREATE TABLE IF NOT EXISTS posts_by_tag (
    tag TEXT,
    created_at TIMESTAMP,
    post_id UUID,
    user_id UUID,
    username TEXT,
    content TEXT,
    likes_count INT,
    PRIMARY KEY (tag, created_at, post_id)
) WITH CLUSTERING ORDER BY (created_at DESC, post_id ASC);
```

Sample inserts:

```cql
INSERT INTO posts_by_tag (tag, created_at, post_id, user_id, username, content, likes_count)
VALUES ('nosql', '2025-05-01 10:00:00+0000', uuid(), 11111111-1111-1111-1111-111111111111, 'alice', 'Redis is incredibly fast.', 0);

INSERT INTO posts_by_tag (tag, created_at, post_id, user_id, username, content, likes_count)
VALUES ('nosql', '2025-05-01 11:30:00+0000', uuid(), 11111111-1111-1111-1111-111111111111, 'alice', 'MongoDB document modelling is intuitive.', 1);

INSERT INTO posts_by_tag (tag, created_at, post_id, user_id, username, content, likes_count)
VALUES ('distributed-systems', '2025-05-01 09:00:00+0000', uuid(), 22222222-2222-2222-2222-222222222222, 'bob', 'CAP theorem has interesting trade-offs.', 2);
```

Retrieval query:

```cql
SELECT username, content, created_at, likes_count
FROM posts_by_tag
WHERE tag = 'nosql'
LIMIT 10;
```

### Exercise 4: Username Change Comparison

| Database | Required update when username changes | Observation |
|---|---|---|
| Redis | Update the user hash and any duplicated username stored in post hashes or feed keys. | Fast updates, but consistency is manual. |
| MongoDB | Update the user document and any denormalized username stored inside posts or comments. | Flexible, but duplicated embedded data must be maintained. |
| Cassandra | Update every table where username is duplicated, such as `users`, `posts_by_user`, `followers`, `timeline_by_user`, and `posts_by_tag`. | Denormalization improves reads but increases update work. |
| General lesson | Username should ideally be treated as display data and the stable user ID should be used for relationships. | Stable identifiers reduce cascading updates. |

## 10. Benchmark Results

The optional Python benchmark script was not included in this submission. The practical comparison was based on manual command execution and observed database behaviour.

Expected performance trend:

| Database | Expected behaviour |
|---|---|
| Redis | Fastest for simple key lookups, counters, and set/list operations because data is stored in memory. |
| MongoDB | Strong performance for indexed document queries and aggregations on moderate datasets. |
| Cassandra | Best suited for very high write throughput and horizontally distributed workloads, especially when tables match query patterns. |

## 11. Key Lessons Learned

Redis is best for simple, extremely fast operations such as counters, membership checks, and timeline/feed storage. It does not provide rich query support, so the application must manage relationships and multi-step reads.

MongoDB is the most flexible option for this practical because the social media data can be represented naturally as documents with nested comments, tags, and likes. It supports useful query features such as projection, aggregation, text indexes, and execution plans.

Cassandra requires more planning because each table must be designed for a specific query. It is not suitable for arbitrary filtering, but it is powerful for large-scale systems where the access patterns are known and the workload is write-heavy.

For a real social media platform, a combined approach would be practical: MongoDB for user profiles and content metadata, Redis for caching feeds and counters, and Cassandra for large-scale timelines, events, or activity logs.

## 12. Conclusion

The practical successfully demonstrated the setup and use of Redis, MongoDB, and Cassandra using Docker. The same social media model was implemented in three different NoSQL styles. Redis showed the value of simple in-memory data structures, MongoDB showed the flexibility of document-based design, and Cassandra showed the importance of query-driven denormalized schema design.

This practical also made clear that NoSQL database selection depends on the application requirement. There is no single best NoSQL database for every problem. Redis is suitable when speed is the priority, MongoDB is suitable when flexible querying is required, and Cassandra is suitable when distributed write scalability and high availability are the main goals.
