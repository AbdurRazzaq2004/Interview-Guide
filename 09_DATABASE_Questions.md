# DATABASE Interview Questions & Answers - Junior DevOps Engineer
## (MySQL, PostgreSQL, MongoDB, DynamoDB)

---

## SECTION 1: DATABASE FUNDAMENTALS

### Q1: What is the difference between SQL and NoSQL databases?
**Answer:**

| Feature | SQL (Relational) | NoSQL (Non-Relational) |
|---------|-------------------|----------------------|
| **Data Model** | Tables (rows & columns) | Document, Key-Value, Graph, Column |
| **Schema** | Fixed schema | Flexible/schema-less |
| **Scaling** | Vertical (bigger server) | Horizontal (more servers) |
| **Joins** | Supports complex joins | Limited or no joins |
| **ACID** | Strong ACID compliance | Eventual consistency (BASE) |
| **Query Language** | SQL | Varies (MongoDB: MQL, etc.) |
| **Best For** | Structured data, relationships | Unstructured, high scale |
| **Examples** | MySQL, PostgreSQL, Oracle | MongoDB, DynamoDB, Redis |

**When to use SQL:**
- Data with relationships (users → orders → products)
- Need for complex queries and joins
- ACID transactions (banking, e-commerce)

**When to use NoSQL:**
- Flexible schema (different fields per document)
- Massive scale (millions of reads/writes per second)
- Real-time applications (chat, IoT, gaming)

---

### Q2: Explain ACID properties.
**Answer:**
ACID ensures reliable database transactions:

| Property | Description | Example |
|----------|-------------|---------|
| **Atomicity** | All or nothing — transaction completes fully or not at all | Bank transfer: debit AND credit both succeed or both fail |
| **Consistency** | Data stays valid before and after transaction | Balance can't go negative |
| **Isolation** | Concurrent transactions don't interfere | Two people buying last item |
| **Durability** | Committed data survives crashes | Power loss after commit = data safe |

---

## SECTION 2: MYSQL / POSTGRESQL

### Q3: Essential SQL commands a DevOps engineer should know.
**Answer:**

```sql
-- DATABASE OPERATIONS
CREATE DATABASE myapp;
DROP DATABASE myapp;
SHOW DATABASES;
USE myapp;

-- TABLE OPERATIONS
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SHOW TABLES;
DESCRIBE users;            -- Show table structure

-- CRUD OPERATIONS
INSERT INTO users (name, email) VALUES ('John', 'john@example.com');
SELECT * FROM users;
SELECT name, email FROM users WHERE id = 1;
UPDATE users SET name = 'Jane' WHERE id = 1;
DELETE FROM users WHERE id = 1;

-- USEFUL QUERIES
SELECT COUNT(*) FROM users;                    -- Count rows
SELECT * FROM users ORDER BY created_at DESC;  -- Sort
SELECT * FROM users LIMIT 10;                  -- Limit results
SELECT * FROM users WHERE name LIKE '%john%';  -- Search

-- JOINS
SELECT u.name, o.total 
FROM users u 
JOIN orders o ON u.id = o.user_id;

-- USER MANAGEMENT (DevOps focus)
CREATE USER 'appuser'@'%' IDENTIFIED BY 'password123';
GRANT SELECT, INSERT, UPDATE ON myapp.* TO 'appuser'@'%';
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'appuser'@'%';
```

---

### Q4: How do you manage databases as a DevOps engineer?
**Answer:**

```bash
# MySQL Administration
mysql -u root -p                           # Connect to MySQL
mysqldump -u root -p mydb > backup.sql     # Backup database
mysql -u root -p mydb < backup.sql         # Restore database

# PostgreSQL Administration
psql -U postgres                           # Connect to PostgreSQL
pg_dump mydb > backup.sql                  # Backup
pg_restore -d mydb backup.sql             # Restore
psql -U postgres -c "SELECT pg_database_size('mydb');"  # Check size

# Common DevOps Tasks:
# 1. Automated backups (cron + mysqldump/pg_dump)
# 2. Monitor replication lag
# 3. Check slow queries
# 4. Manage users and permissions
# 5. Monitor disk space
# 6. Database migrations in CI/CD
```

**MySQL Config File:** `/etc/mysql/my.cnf` or `/etc/my.cnf`
**PostgreSQL Config:** `/etc/postgresql/*/main/postgresql.conf`

---

### Q5: What is database replication?
**Answer:**
Replication copies data from one database server (primary/master) to others (replica/slave).

```
               ┌──────────────┐
               │   Primary    │ ← All writes go here
               │  (Master)    │
               └──────┬───────┘
                     │ Replication
          ┌──────────┼──────────┐
          ▼          ▼          ▼
    ┌──────────┐┌──────────┐┌──────────┐
    │ Replica 1││ Replica 2││ Replica 3│ ← Reads distributed here
    │ (Slave)  ││ (Slave)  ││ (Slave)  │
    └──────────┘└──────────┘└──────────┘
```

**Types:**
- **Synchronous** — Primary waits for replica to confirm write (slower, no data loss)
- **Asynchronous** — Primary doesn't wait (faster, possible data loss)

**AWS RDS Equivalents:**
- **Multi-AZ** — Synchronous standby in another AZ (HA, automatic failover)
- **Read Replicas** — Asynchronous copies for read scaling

---

### Q6: What are database backups and strategies?
**Answer:**

| Type | Description | Speed | Size |
|------|-------------|-------|------|
| **Full Backup** | Complete database dump | Slow | Large |
| **Incremental** | Only changes since last backup | Fast | Small |
| **Differential** | Changes since last full backup | Medium | Medium |
| **Point-in-Time** | Restore to any second | Via logs | Varies |

```bash
# Automated MySQL Backup Script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/mysql"
RETENTION=7  # days

# Create backup
mysqldump -u root --all-databases --single-transaction | gzip > "$BACKUP_DIR/full_$DATE.sql.gz"

# Upload to S3
aws s3 cp "$BACKUP_DIR/full_$DATE.sql.gz" s3://my-backups/mysql/

# Delete old backups
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +$RETENTION -delete
```

**AWS RDS Backup:**
- Automated daily snapshots (configurable retention 1-35 days)
- Manual snapshots (persist until deleted)
- Point-in-time recovery (up to last 5 minutes)

---

## SECTION 3: MONGODB (NoSQL)

### Q7: What is MongoDB and when do you use it?
**Answer:**
MongoDB is a **document-oriented NoSQL database** that stores data as JSON-like documents (BSON).

```javascript
// MongoDB Document (like a JSON object)
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30,
  "address": {                    // Nested document
    "street": "123 Main St",
    "city": "New York"
  },
  "tags": ["admin", "active"],    // Array
  "created_at": ISODate("2024-01-15T10:30:00Z")
}
```

**MongoDB vs MySQL:**
| Concept | MySQL | MongoDB |
|---------|-------|---------|
| Database | Database | Database |
| Table | Table | Collection |
| Row | Row | Document |
| Column | Column | Field |
| JOIN | JOIN | Embed or $lookup |

**Basic MongoDB Commands:**
```javascript
// Connect
mongosh "mongodb://localhost:27017"

// Database operations
use mydb
show dbs
db.dropDatabase()

// CRUD
db.users.insertOne({ name: "John", email: "john@test.com" })
db.users.find({ name: "John" })
db.users.updateOne({ name: "John" }, { $set: { age: 31 } })
db.users.deleteOne({ name: "John" })

// Useful
db.users.countDocuments()
db.users.find().sort({ created_at: -1 }).limit(10)
db.users.createIndex({ email: 1 })          // Create index
```

---

## SECTION 4: DYNAMODB (AWS NoSQL)

### Q8: What is DynamoDB?
**Answer:**
DynamoDB is a **fully managed, serverless NoSQL database** by AWS.

**Key Features:**
- **Serverless** — No servers to manage
- **Single-digit millisecond latency** — Very fast
- **Auto-scaling** — Scales capacity automatically
- **Global Tables** — Multi-region replication
- **Pay per request** — Or provisioned capacity

**Key Concepts:**
| Concept | Description |
|---------|-------------|
| **Table** | Collection of items |
| **Item** | Like a row (JSON document) |
| **Attribute** | Like a column (key-value) |
| **Partition Key** | Primary key (required, for distribution) |
| **Sort Key** | Optional, enables range queries |
| **GSI** | Global Secondary Index (query on non-key attributes) |
| **LSI** | Local Secondary Index (same partition, different sort) |

```bash
# AWS CLI — DynamoDB
aws dynamodb create-table \
    --table-name Users \
    --attribute-definitions AttributeName=userId,AttributeType=S \
    --key-schema AttributeName=userId,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST

aws dynamodb put-item \
    --table-name Users \
    --item '{"userId": {"S": "user123"}, "name": {"S": "John"}}'

aws dynamodb scan --table-name Users
```

---

## SECTION 5: DATABASE IN DEVOPS CONTEXT

### Q9: How do you handle database migrations in CI/CD?
**Answer:**
```
CI/CD Pipeline with Database Migrations:

Code Change → Build → Test (with migration) → Deploy Migration → Deploy App

Tools for Migrations:
- Flyway (Java ecosystem)
- Alembic (Python/SQLAlchemy)
- Knex.js (Node.js)
- Liquibase (cross-platform)
- Django Migrations (Python)
- Rails Migrations (Ruby)

Best Practices:
1. Migrations should be version controlled (in Git)
2. Migrations must be forward-only (never edit old ones)
3. Run migrations BEFORE deploying new app code
4. Make migrations backward compatible
5. Test migrations on staging first
6. Always have a rollback plan
7. Never do destructive changes directly (drop column → deprecate first)
```

### Q10: What is RDS (Relational Database Service)?
**Answer:**
AWS RDS is a **managed relational database** service.

**Supported Engines:** MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora

**DevOps Benefits:**
- **No server management** — AWS handles patching, backups
- **Multi-AZ** — Automatic failover for HA
- **Read Replicas** — Scale reads horizontally
- **Automated Backups** — Daily snapshots + transaction logs
- **Monitoring** — CloudWatch metrics built in
- **Security** — Encryption at rest/transit, VPC isolation

```
Best Practice Architecture:
┌─────────────────┐
│   Application    │
└────────┬────────┘
         │
┌────────▼────────┐
│  RDS Primary     │ ─── Multi-AZ ──→ RDS Standby
│  (us-east-1a)   │                    (us-east-1b)
└────────┬────────┘
         │
    Read Replicas
    (for reporting/analytics)
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| SQL | Structured, tables, ACID, MySQL/PostgreSQL |
| NoSQL | Flexible schema, scalable, MongoDB/DynamoDB |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Replication | Copy data to replicas (HA + read scaling) |
| Multi-AZ | Synchronous standby, automatic failover |
| Read Replica | Async copy for read scaling |
| Backup | Full + incremental, test restores! |
| RDS | AWS managed database (no server management) |
| DynamoDB | Serverless NoSQL, millisecond latency |
| Migration | Version-controlled schema changes |
| Index | Speed up queries (B-tree) |
| Connection Pooling | Reuse DB connections (PgBouncer, ProxySQL) |

---
