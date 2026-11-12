# 🏛️ Architecture Overview — Atlas Logistics SCM

Atlas Logistics is an event-driven, domain-driven Supply Chain Management (SCM) operating system engineered for end-to-end multimodal logistics execution (Ocean, Air, Road, Rail, Drayage, Customs, and Warehouse Operations).

---

## 1. High-Level System Architecture

The architecture separates operational mutations from fast UI query projections through a Command Query Responsibility Segregation (CQRS) and Backend-for-Frontend (BFF) topology.

```mermaid
flowchart TD
    subgraph UI ["Frontend Workspaces (React 19 + Vite)"]
        W1[Shipment 360 Workspace]
        W2[Operations Cockpit]
        W3[Container Planner]
        W4[BPMN Workflow Modeler]
    end

    subgraph BFF ["Fastify Operations BFF (/api)"]
        BFF1["GET /operational/shipments-360"]
        BFF2["GET /operational/cockpit (Work Queue)"]
        BFF3["POST /operational/cockpit/:id/execute"]
    end

    subgraph Projections ["CQRS Read Models"]
        PR1[(op_intelligence_shipment_360_views_v2)]
        PR2[(op_intelligence_cockpit_items_v2)]
    end

    subgraph Core ["Transactional Operational Core (SQLite WAL)"]
        OB[(scmOutboxMessages)]
        AGG1[Party & CRM]
        AGG2[Shipment Execution]
        AGG3[Transport Planning]
        AGG4[Work Management DAG]
    end

    subgraph Bus ["Outbox Bus & Resilient Relayers"]
        BUS[TransactionalOutboxBus]
        INBOX[(scmInboxProcessedMessages)]
    end

    UI -->|Queries| BFF
    BFF -->|High-Speed Reads| Projections
    UI -->|Commands| Core
    Core -->|Atomic DB Tx| OB
    OB -->|Relays Pending Events| BUS
    BUS -->|Idempotent Delivery| INBOX
    BUS -->|Async Projection Refresh| Projections
```

---

## 2. Core Architectural Principles

### 1. CQRS & Read-Through Projection Store
Rather than performing expensive multi-table joins across dozens of relational tables during interactive user sessions, the platform maintains pre-computed JSON projections for:
* **Shipment 360 View (`op_intelligence_shipment_360_views_v2`)**: Consolidates status, parties, legs, containers, active exceptions, and financial margins.
* **Operations Cockpit Item (`op_intelligence_cockpit_items_v2`)**: Powers the operator work queue with an algorithmic **Attention Score (0–100)** to triage urgent operational tasks.

### 2. Transactional Outbox Pattern
Domain mutations (e.g. creating a shipment, resolving an exception, linking external data) are written to SQLite within an atomic transaction that simultaneously inserts an event record into `scmOutboxMessages`.
* Eliminates dual-write discrepancies between the relational store and the event dispatcher.
* Supports retry policies with exponential backoff and Dead Letter Queue (DLQ) routing for poisoned payloads.

### 3. Directed Acyclic Graph (DAG) Workflow Engine
Task execution is governed by a versioned DAG engine that validates dependency graphs for cycles prior to activation. When an operator executes a task, completed milestones automatically unblock dependent successor tasks throughout the shipment journey.

---

## 3. Technology Stack

* **Runtime**: Node.js v20+ / v22+
* **Package Manager**: `pnpm` workspaces (Turborepo)
* **Backend API Framework**: Fastify 5
* **ORM & Database Client**: Drizzle ORM + `@libsql/client` (SQLite 3 with WAL mode)
* **Frontend UI**: React 19, Vite, Tailwind CSS, Radix UI
* **Validation & Contracts**: Zod schemas shared across backend and frontend in `@atlas/shared`
* **Testing**: Vitest (Unit & Integration) + Playwright (End-to-End)
