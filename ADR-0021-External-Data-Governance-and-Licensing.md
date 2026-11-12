# ADR 0021: Lean External Data Governance, Entity Linking & Offline Resilient Topology

## Status
**Accepted**

## Diátaxis Quadrant
**Explanation & Architectural Decisions** (`docs/adr/`)

---

## Context & Problem Statement

Atlas Logistics operates under an offline-first, zero-cost architecture with SQLite and Fastify. Authoritative external data sources (UNECE UN/LOCODE, OpenStreetMap, GeoNames, GLEIF, IMO GISIS) must seamlessly enrich core operational entities (shipments, containers, ports, vessels).

Rather than adopting a heavy, hyper-normalized 11-table license compliance registry, the operational priority demands:
1. **Entity Linking**: Directly cross-referencing Atlas operational entities with external identifiers and storing raw payloads in JSON mode with SHA-256 integrity hashes.
2. **Offline-First Synchronization**: Using an append-only Event Sourcing / Outbox log (`scmOutboxMessages` / `outboxBus`) to prevent destructive `UPDATE`/`DELETE` merge conflicts when syncing local SQLite databases with central servers.
3. **Storage Hygiene**: Storing relative path pointers (`DOCS_ROOT`) and cryptographic SHA-256 hashes instead of absolute machine paths, backed by an automated Garbage Collector.
4. **Hot Memory Discovery**: Updating in-memory UN/LOCODE Prefix Trie indexes via a *Write-Through Cache* pattern without requiring server restarts.
5. **ACID Snapshot Backups**: Eliminating OS-level file copies during WAL mode via SQLite native `VACUUM INTO`.

---

## Architectural Decisions

### 1. Lean 3-Table Relational Schema
Implemented in `src/db/schema/external_governance.ts`:
* **`data_sources`**: Catalog of external data origins (`UNLOCODE`, `OPENSTREETMAP`, `GEONAMES`, `GLEIF`).
* **`source_records`**: Raw ingested JSON payloads (`rawPayload`), external IDs, ingestion timestamp, and cryptographic SHA-256 hash.
* **`entity_source_links`**: Semantic cross-references binding external records to internal Atlas entities (`PORT`, `SHIPMENT`, `CONTAINER`, `VESSEL`) with `matchConfidence` and `matchMethod`.

### 2. Append-Only Event Sourcing (Transactional Outbox)
* All ingestions and linking operations publish domain events (`external_data.record_ingested`, `external_data.entity_linked`) to `scmOutboxMessages` via `outboxBus.publish()`.
* Read views query projected relational tables, while cross-node synchronization replays the immutable append-only event stream.

### 3. File Storage Pointer Pattern & Garbage Collection
* `documents` table stores relative paths and SHA-256 hashes; Fastify resolves absolute locations via `DOCS_ROOT`.
* Automated garbage collection worker (`pnpm run clean:documents`) scans physical storage and purges unreferenced orphaned files.

### 4. Write-Through In-Memory Caching
* `packages/shared/src/unlocode.ts` updates the Prefix Trie, LRU cache, and raw dataset atomically in RAM upon record upsert, ensuring instant discovery without service downtime.

### 5. Native SQLite `VACUUM INTO` Backups
* `src/scripts/backup-db.js` uses native SQLite `VACUUM INTO`, preventing torn pages or corruption during active WAL transactions.
