# Computer-system-design

A comprehensive guide covering the fundamental concepts and components of Computer system design for building scalable, reliable, and efficient distributed systems.

## Table of Contents
1.  [Core Principles of System Design](#1-core-principles-of-system-design)
2.  [Load Balancing](#2-load-balancing)
3.  [Databases: SQL vs. NoSQL](#3-databases-sql-vs-nosql)
4.  [The CAP Theorem](#4-the-cap-theorem)
5.  [Redundancy & Replication](#5-redundancy--replication)
6.  [Caching](#6-caching)
7.  [Data Partitioning (Sharding)](#7-data-partitioning-sharding)
8.  [Indexes](#8-indexes)
9.  [Proxies](#9-proxies)
10. [Queues](#10-queues)
11. [Consistent Hashing](#11-consistent-hashing)
12. [Client-Server Communication Protocols](#12-client-server-communication-protocols)

---

### 1. Core Principles of System Design

When approaching a system design problem, follow these key principles:

* **Adopt a Top-Down Approach:** Break the larger problem into smaller, manageable modules.
* **Discuss Trade-offs:** There is no perfect solution. Always discuss the pros and cons of your choices.
* **Scope the Problem:** Ask clarifying questions to understand the constraints, functional requirements, and the interviewer's intentions.
* **Create an Abstract Design:** Start with a high-level architecture.
* **Identify Bottlenecks:** Find and address potential weak points in the system.
* **Understand the Components:** Know the available architectural pieces, how they work together, and their trade-offs.

**Key Topics to Master:**
* Load Balancing
* Caching
* Data Partitioning
* Indexes
* SQL vs. NoSQL
* Replication
* CAP Theorem
* Consistent Hashing
* Proxies
* Queues

---

### 2. Load Balancing

Load Balancers (LB) distribute incoming traffic across multiple servers to ensure scalability and redundancy.

#### Distribution Strategies
* **Round Robin:** Requests are sent to servers in a rotating sequence.
* **Random:** Requests are sent to a randomly selected server.
* **Weighted Random:** A weight is assigned to each server based on its capacity (CPU, memory), and requests are distributed accordingly.

#### Types of Load Balancers

**1. Smart Clients**
* The client itself takes on the role of the load balancer.
* It maintains a pool of service hosts, balances the load, and can detect unresponsive or newly added hosts.
* This is an attractive solution for smaller-scale systems.

**2. Hardware Load Balancers**
* Dedicated hardware devices (e.g., Citrix NetScaler) that offer very high performance.
* **Cons:** They are expensive and can be complex to configure. Large companies often use them only as the first point of contact for user requests.

**3. Software Load Balancers**
* Software applications that provide load balancing, avoiding the cost of dedicated hardware. A popular open-source example is **HAProxy**.
* **Deployment Models:**
    * **On a Client Machine:** HAProxy runs on the client and manages requests on a locally bound port (e.g., `localhost:9000`).
    * **On an Intermediate Server:** The LB runs as a proxy, performing health checks and balancing requests across different server pools.

---

### 3. Databases: SQL vs. NoSQL

Choosing the right database is critical. The two main categories are SQL and NoSQL.

#### SQL (Relational Databases)
* **Structure:** Data is stored in tables with rows and columns, following a predefined schema. Each row represents an entity, and each column is a data point about that entity.
* **Examples:** MySQL, PostgreSQL, Oracle, MS SQL Server, MariaDB.

**Reasons to Use SQL:**
1.  **ACID Compliance:** Guarantees transaction reliability (Atomicity, Consistency, Isolation, Durability), which is crucial for e-commerce and financial applications. It protects data integrity and reduces anomalies.
2.  **Structured and Unchanging Data:** Ideal when your data structure is stable and you don't anticipate rapid growth that would require scaling to many servers.

#### NoSQL (Non-relational Databases)
* **Structure:** Unstructured data with a dynamic schema, often distributed across multiple servers.
* **Querying:** Uses various "Unstructured Query Languages" (UnQL) that are specific to the database.

**Reasons to Use NoSQL:**
1.  **Large Volumes of Unstructured Data:** NoSQL databases can handle vast amounts of data without a predefined schema.
2.  **Cloud Scalability:** Designed to scale horizontally across multiple data centers using commodity hardware, which is cost-effective.
3.  **Rapid Development:** A flexible schema allows for quick iterations, which is ideal for agile development.

#### Types of NoSQL Databases
* **Key-Value Stores:** Data is stored as a simple key-value pair.
    * *Examples: Redis, Dynamo, Voldemart*.
* **Document Databases:** Data is stored in documents (e.g., JSON), which are grouped into collections. Each document can have a different structure.
    * *Examples: MongoDB, CouchDB*.
* **Wide-Column Databases:** Data is stored in column families instead of tables. Each row can have a different number of columns, making it ideal for analyzing large datasets.
    * *Examples: Cassandra, HBase*.
* **Graph Databases:** Used for data where relationships are key. Data is represented as nodes (entities), properties (information about entities), and edges (connections between entities).
    * *Examples: Neo4j, InfiniteGraph*.

#### High-Level Comparison

| Property | SQL | NoSQL |
| :--- | :--- | :--- |
| **Storage Model** | Tables with rows and columns. | Various models: Key-Value, Document, Graph, etc. |
| **Schema** | Fixed, predefined schema. | Dynamic schema; columns can be added on the fly. |
| **Scalability** | **Vertically Scalable** (increase hardware power). | **Horizontally Scalable** (add more servers). |
| **Reliability** | **ACID Compliant**, ensuring data reliability and transaction guarantees. | Sacrifices strict ACID compliance for performance and scalability (follows BASE). |

---

### 4. The CAP Theorem

The CAP theorem states that a distributed data store **cannot simultaneously provide more than two** of the following three guarantees:

1.  **Consistency (C):** All nodes in the network see the same data at the same time.
2.  **Availability (A):** Every request receives a response, without a guarantee that it contains the most recent write.
3.  **Partition Tolerance (P):** The system continues to operate despite message loss or partial failure between nodes.

> **Note:** In any real-world distributed system, network partitions are a fact of life, so **Partition Tolerance (P) is mandatory**. The real trade-off is between Consistency and Availability.

* **CP (Consistency + Partition Tolerance):** The system prioritizes consistency. If a partition occurs, it may become unavailable to avoid returning stale data. *Examples: BigTable, MongoDB*.
* **AP (Availability + Partition Tolerance):** The system prioritizes availability. If a partition occurs, it will still respond, even if it means returning stale data. *Examples: Cassandra, CouchDB*.

---

### 5. Redundancy & Replication

Redundancy is the duplication of critical components, data, or services to increase the reliability of the system.

* **Goal:** To secure the system against single node failures and provide backups in case of a crisis.
* **Failover:** If a primary server fails, a secondary (replicated) server can take over its tasks.
* **Service Redundancy:** A "shared-nothing architecture" where each node is independent and there is no single point of failure. This design is resilient and helps with scalability.

---

### 6. Caching

Caching is used to store frequently accessed data temporarily in a fast-access layer (like memory), reducing the need to query a slower, primary data store.

#### Caching Strategies

1.  **Application Server Cache:** The cache is placed directly on the request layer node. It can be stored in memory (fastest) or on the node's local disk.
    * **Challenge:** If a load balancer distributes requests randomly, the same request may go to different nodes, leading to multiple cache misses.
2.  **Distributed Cache:** The cache is partitioned across multiple nodes, often using a consistent hashing function. This makes it easy to scale the cache by adding more nodes.
3.  **Global Cache:** All request nodes use a single, shared cache space.
4.  **Content Distribution Network (CDN):** A geographically distributed cache for static media (images, videos, CSS). It serves content from a location physically closer to the user, reducing latency.

#### Cache Invalidation Schemes

This ensures that data in the cache remains consistent with the data in the primary database.

* **Write-Through Cache:** Data is written to both the cache and the database at the same time.
    * **Pro:** Guarantees complete data consistency.
    * **Con:** High latency for write operations.
* **Write-Around Cache:** Data is written directly to the database, bypassing the cache.
    * **Con:** A read request for recently written data will result in a cache miss, increasing latency.
* **Write-Back Cache:** Data is written to the cache first and then written to the database at a later time.
    * **Pro:** Low latency and high throughput for write-intensive applications.
    * **Con:** Risk of data loss if the cache fails before the data is persisted to the database.

#### Cache Eviction Policies
When the cache is full, a policy decides which item to remove:
* FIFO (First-In, First-Out)
* LIFO (Last-In, First-Out)
* LRU (Least Recently Used)
* MRU (Most Recently Used)
* LFU (Least Frequently Used)
* Random Replacement

---

### 7. Data Partitioning (Sharding)

Sharding is the process of splitting up a large database into smaller, more manageable pieces called shards. This is a form of **horizontal scaling**.

#### Partitioning Methods
1.  **Horizontal Partitioning (Range-Based):** Different rows are split into different tables based on a range. For example, zip codes 1-99999 go to Table 1, and zip codes 100000+ go to Table 2.
    * **Con:** Can lead to unbalanced servers if the range is not chosen carefully.
2.  **Vertical Partitioning:** Data is partitioned by feature. For example, user information, followers, and photos could each be on a separate database server.
3.  **Directory-Based Partitioning:** A lookup service maintains a map of which shard holds which data. This abstracts the partitioning logic away from the application.

#### Common Problems with Sharding
* **Joins and Denormalization:** Performing joins across sharded tables is not feasible. The common workaround is to **denormalize** the database so queries don't require joins, but this can lead to data inconsistency.
* **Referential Integrity:** Most RDBMSs do not support foreign key constraints across sharded databases. This integrity must be enforced in the application code.
* **Rebalancing:** If data or load becomes unevenly distributed, the shards need to be rebalanced. This process involves moving data and can lead to downtime.

---

### 8. Indexes

An index is a data structure used to improve the speed of data retrieval operations on a database table.

* **Pros:** Allows for rapid random lookups and efficient access of ordered records.
* **Cons:**
    * **Increased Storage:** Indexes require additional storage space.
    * **Slower Writes:** When data is written, the corresponding index must also be updated, slowing down write operations.

---

### 9. Proxies

A proxy server acts as an intermediary for requests from clients seeking resources from other servers.

* **Functions:**
    * Filter and log requests.
    * Transform requests (e.g., encryption, compression, adding/removing headers).
    * Cache frequently requested resources.
    * **Request Collapsing:** Batch multiple identical requests into a single request to the backend, minimizing reads from the origin server.

---

### 10. Queues

Queues enable **asynchronous communication** in a distributed system, allowing services to be decoupled.

* **How it Works:** A client (producer) sends a task to a queue and receives an immediate acknowledgment. A worker service (consumer) processes tasks from the queue at its own pace.
* **Benefits:**
    * **High Performance:** Makes the system feel faster, as writes are acknowledged quickly.
    * **Decoupling:** The client doesn't need to wait for the task to be completed.
    * **Fault Tolerance:** Protects the system from service outages, as requests can be held in the queue and retried if a service fails.
* **Implementations:** RabbitMQ, ZeroMQ, ActiveMQ, BeanstalkD.

---

### 11. Consistent Hashing

Consistent hashing is a special kind of hashing that minimizes the number of keys that need to be remapped when the number of servers changes.

* **Problem with Simple Hashing:** Using a simple `hash(key) % N` formula to distribute keys across `N` servers is problematic. If you add or remove a server, `N` changes, and nearly all keys will be mapped to a new server, requiring a massive data migration and causing downtime.
* **How Consistent Hashing Works:**
    1.  The output range of a hash function is imagined as a ring.
    2.  Each server is hashed to a position on the ring.
    3.  To find which server a key belongs to, the key is hashed, and we move clockwise around the ring until the first server is found.
    4.  When a server is added or removed, only a small fraction of keys (those belonging to the adjacent server) need to be remapped.
* **Handling Unbalanced Load:** To ensure an even distribution, each server can be mapped to multiple points on the ring using **virtual replicas**.

---

### 12. Client-Server Communication Protocols

#### 1. AJAX Polling
* The client repeatedly sends requests to the server at a regular interval to check for new data.
* **Con:** Creates a lot of HTTP overhead, and many responses may be empty.

#### 2. HTTP Long-Polling
* The client makes a request, but the server holds the connection open, only sending a response when new data is available or a timeout occurs.
* After receiving a response, the client immediately sends a new long-poll request.

#### 3. WebSockets
* Provides a **full-duplex**, persistent communication channel over a single TCP connection.
* Both the client and the server can send data to each other at any time, allowing for real-time, bidirectional communication.

#### 4. Server-Sent Events (SSE)
* The client establishes a persistent connection with the server, but it is **unidirectional**.
* Only the server can send data to the client. This is ideal for situations where the client needs real-time updates from the server without needing to send data back (e.g., stock tickers, news feeds).






