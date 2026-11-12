# ⚡ Zero Cost & Offline Topology — Atlas Logistics

Atlas Logistics is built around an uncompromising technical constraint: **Zero recurring infrastructure costs and 100% offline operational autonomy**. 

This document details the database topology, storage policies, caching strategies, and event sourcing mechanisms that make this possible.

---

## 1. Database Architecture (SQLite WAL + libSQL)

Rather than paying for hosted PostgreSQL, MySQL, or cloud database clusters, Atlas Logistics leverages local SQLite databases via `@libsql/client` with enterprise-grade durability settings:

```mermaid
flowchart LR
    A[Fastify Backend API] -->|PRAGMA foreign_keys = ON| B[(SQLite WAL)]
    B -->|Concurrent Reads| C[Read Queries]
    B -->|Single Writer WAL| D["Append Log (data/dev.db-wal)"]
    D -.->|Checkpointed| E["Main Database File (data/dev.db)"]
```

* **Write-Ahead Logging (WAL)**: Initialized via `PRAGMA journal_mode=WAL;` and `PRAGMA synchronous=NORMAL;`. This permits concurrent readers while writes execute, removing historical SQLite concurrency bottlenecks.
* **Foreign Key Constraints Enforced**: `PRAGMA foreign_keys = ON;` is strictly enforced on every database connection, ensuring referential integrity across all operational tables.
* **Separation of Environments**: Dedicated database files prevent environment contamination (`data/dev.db` for local development, `data/prod.db` for production instances).

---

## 2. Document Storage: Pointer Pattern (Zero BLOBs)

Storing binary files (PDFs, images, scans) inside SQLite leads to database bloating, WAL lock contention, and fragmentation. Atlas Logistics mandates the **Pointer Pattern**:

1. **Physical Filesystem Storage**: Physical files are organized into structured directories on the local filesystem (`/atlas-data/documents/YYYY/MM/type/`).
2. **Metadata in SQLite**: The `documents` table stores only:
   - Unique identifier (`id`)
   - Cryptographic SHA-256 hash (`sha256Hash`)
   - Relative path (`/api/documents/download/...`)
   - MIME type, file size, and entity associations
3. **No Absolute Paths**: SQLite never stores absolute machine paths (e.g., `C:\Atlas\...`). Fastify dynamically resolves relative paths using the `DOCS_ROOT` environment variable at runtime.
4. **Automated Disk Garbage Collection**:
   The automated worker `src/scripts/documents-garbage-collector.ts` (`pnpm run clean:documents`) scans physical storage, cross-checks against active SQLite document rows (`is_deleted = 0`), and purges orphaned files to prevent disk waste.

---

## 3. High-Performance Write-Through Memory Caching

For massive lookup tables (such as the 100,000+ UNECE UN/LOCODE port codes), performing constant SQLite SELECT queries degrades performance.

* **In-Memory Prefix Trie & LRU**: UN/LOCODEs are indexed in an in-memory Prefix Trie and LRU cache in `@atlas/shared`, enabling instant prefix searching in sub-millisecond time.
* **Write-Through Mutation**: When an operator updates or creates a port code via `POST /api/external-governance/unlocode/upsert`, `upsertUnlocode()` atomically updates the in-memory array, regenerates the trie node, invalidates LRU entries, and persists the raw record to SQLite. No server restarts are required.

---

## 4. Native SQLite ACID Backups (`VACUUM INTO`)

Standard operating system file copying (`fs.copyFile`) during active SQLite WAL execution risks **torn pages** and corrupted backups if a write transaction is committed mid-copy.

Atlas Logistics replaces OS file copying with native SQLite `VACUUM INTO`:
```sql
VACUUM INTO 'backups/atlas-erp-v2-2026-11-12T11-18-32-214Z.db';
```
Executed via `node src/scripts/backup-db.js`, this produces an immutable, defragmented, transactionally consistent snapshot of the entire database without stopping the server.

---

## 5. Offline-to-Central Event Sourcing & Outbox Synchronization

To reconcile disconnected offline workstations (`data/dev.db`) with a central company instance (`data/prod.db`):

* Direct `UPDATE` and `DELETE` queries across relational schemas create severe merge conflicts when reconciling multiple offline instances.
* All state mutations are mirrored into an append-only event stream (`scmOutboxMessages`) via `TransactionalOutboxBus.publish()`.
* Synchronization between offline and central databases consists of replaying append-only domain event envelopes (`eventId`, `eventType`, `payload`, `occurredAt`), guaranteeing deterministic, conflict-free convergence.
