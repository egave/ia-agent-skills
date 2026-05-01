---
name: nosql-expert
description: "Expert guidance for distributed NoSQL and KV stores (Cassandra, DynamoDB, DenoKV). Focuses on mental models, query-first modeling, single-table design, lexicographical key ordering, and avoiding hot partitions."
risk: unknown
source: community
date_added: "2026-04-30"
---

# NoSQL & Key-Value Expert (Cassandra, DynamoDB, DenoKV)

## Overview

This skill provides professional mental models and design patterns for **distributed wide-column and ordered key-value stores**. Unlike relational databases, these systems require you to **model your data specifically to satisfy access patterns**, prioritizing read efficiency and horizontal scalability over normalization.

## When to Use
- **Designing for Scale**: Moving beyond single-node databases to distributed clusters.
- **Technology Selection**: Evaluating **Cassandra/ScyllaDB**, **DynamoDB**, or **DenoKV/FoundationDB**.
- **Performance Tuning**: Troubleshooting "hot partitions," high latency, or throttling.
- **Atomic Workflows**: Implementing distributed transactions or "Check-and-Set" (CAS) operations.

## The Mental Shift: SQL vs. Distributed NoSQL/KV

| Feature | SQL (Relational) | Distributed NoSQL/KV |
| :--- | :--- | :--- |
| **Data modeling** | Model Entities + Relationships | Model **Queries** (Access Patterns) |
| **Joins** | CPU-intensive, at read time | **Pre-computed** (Denormalized) at write time |
| **Storage cost** | Expensive (minimize duplication) | Cheap (duplicate data for read speed) |
| **Consistency** | ACID (Strong) | **BASE (Eventual)** or **Distributed ACID** (DenoKV) |
| **Scalability** | Vertical (Bigger machine) | **Horizontal** (Partitioning/Sharding) |

> **The Golden Rule:** In SQL, you design the data model to answer *any* query. In NoSQL, you design the data model to answer *specific* queries efficiently.

## Core Design Patterns

### 1. Query-First Modeling (Access Patterns)
In partitioned systems, you typically cannot "add a query later" efficiently without a migration or a new index.
- **Process:** List all Access Patterns first (e.g., "Get User by Email", "Get Top 10 Scores by Date").
- **Design for the Scan:** In DenoKV or DynamoDB, design keys so that related data is physically adjacent, allowing for efficient range/prefix scans.

### 2. Partition Keys & Lexicographical Ordering
- **Partitioning:** Data is spread across nodes based on the start of the key (the **Partition Key**). Use high-cardinality values (UUIDs) to avoid **Hot Partitions**.
- **Ordering:** Stores like DenoKV and Cassandra (Clustering Keys) store data in a sorted order on disk.
- **Pattern:** Use timestamps or sorted IDs as the suffix of a key to allow "Get Latest" queries via prefix scans.

### 3. Single-Table Design / Adjacency Lists
Storing multiple entity types in one table/namespace to enable "pre-joined" reads in a single network request.

| PK (Partition) | SK / Key Tuple | Data Fields... |
| :--- | :--- | :--- |
| `USER#123` | `PROFILE` | `{ name: "Ian", email: "..." }` |
| `USER#123` | `ORDER#998` | `{ total: 50.00, status: "shipped" }` |

- **Query:** Fetching `prefix: ["USER#123"]` (DenoKV) or `PK="USER#123"` (DynamoDB) returns the profile and all orders at once.

### 4. Secondary Indexes & Denormalization
- **Manual GSIs:** Since distributed KV stores often lack automatic secondary indexes, you must write to two keys (the "Data Key" and the "Index Key") simultaneously.
- **Atomic Updates:** In DenoKV, use `kv.atomic()` to ensure the primary record and its secondary index stay in sync.

---

## Specific Guidance

### Apache Cassandra / ScyllaDB
- **Primary Key Structure:** `((Partition Key), Clustering Columns)`.
- **Writes are Cheap:** Built on LSM trees; updates/inserts are fast, but **Deletes (Tombstones)** can degrade performance.
- **Avoid `ALLOW FILTERING`:** If this is required, your data model is likely incorrect for the query.

### AWS DynamoDB
- **GSI/LSI:** Use Global Secondary Indexes for alternative access patterns (eventually consistent).
- **WCU/RCU:** Understand capacity modes; single-table design maximizes the utility of allocated throughput.
- **TTL:** Use Time-To-Live to expire data for free, avoiding manual delete overhead.

### DenoKV (FoundationDB-backed)
- **Key Tuples:** Keys are arrays (e.g., `["users", 123]`). They are sorted lexicographically by element.
- **Distributed ACID:** Supports multi-key atomic transactions, allowing for strict consistency where other NoSQL stores usually offer eventual consistency.
- **Constraints:** Max key size **2KB**, max value **64KB**. Large blobs should be stored in Object Storage with metadata in KV.

---

## Expert Checklist
- [ ] **Cardinality Check:** Does the partition key have enough unique values to spread traffic evenly?
- [ ] **Prefix Scan Alignment:** Does the key order allow for fetching common data using a single range query?
- [ ] **Atomic Footprint:** For DenoKV, are transactions limited to a small number of keys to prevent contention?
- [ ] **Split Partition Risk:** Will any single partition grow beyond recommended limits (e.g., >10GB in DynamoDB)?

## Common Anti-Patterns
❌ **The Scatter-Gather (Full Scan):** Querying without a partition key, forcing the DB to check every node in the cluster.
❌ **Relational Modeling:** Creating separate "tables" and performing multiple `get` requests to simulate a Join in the application.
❌ **Low-Cardinality PKs:** Partitioning by "Status" or "Gender," which bottlenecks all traffic to a single physical node.