# 📋 Architectural Decision Records (ADR) Index

Atlas Logistics uses Architectural Decision Records (ADRs) to document significant technical, architectural, and design choices.

---

## Complete ADR Register (0001 — 0021)

| ADR | Title | Status | Date | Core Scope |
| :--- | :--- | :--- | :--- | :--- |
| **0001** | Standardization on pnpm | Accepted | 2026-10-15 | Monorepo package management, fast linking, disk deduplication. |
| **0002** | Independent Hybrid Architecture | Accepted | 2026-10-16 | Decoupled frontend workspaces with shared types. |
| **0003** | Transition to Internal Monorepo Workspace | Accepted | 2026-10-18 | Migration from polyrepo to unified pnpm workspace. |
| **0004** | Zero-Cost Local Architecture | Accepted | 2026-10-20 | Offline-first philosophy; elimination of paid cloud tiers. |
| **0005** | Fastify WebSockets for Realtime Telemetry | Accepted | 2026-10-22 | Low-latency container GPS and IoT sensor streaming. |
| **0006** | BullMQ for Background Job Orchestration | Accepted | 2026-10-25 | Resilient worker queues with local fallback. |
| **0007** | Micro-Frontends for Scale | Accepted | 2026-10-28 | Isolated UI modules sharing `@atlas/ui` design system. |
| **0008** | SCM Embedded SQLite, Outbox Eventing & CQRS BFF | Accepted | 2026-10-31 | Core supply chain architecture, event bus, and projections. |
| **0009** | SQLite WAL Mode and Enforced Foreign Key Constraints | Accepted | 2026-11-01 | Concurrent read performance and strict referential integrity. |
| **0010** | Zero-Mock Live Enterprise Data Standard | Accepted | 2026-11-03 | Total elimination of artificial UI simulation buttons. |
| **0011** | WebCrypto SAT e-Firma Hub and MLETR Decentralized Ledger | Accepted | 2026-11-05 | Client-side PKI digital signatures and e-BL title registry. |
| **0012** | DCSA Ocean Booking Lifecycle and FMC Part 541 Demurrage Resolution | Accepted | 2026-11-06 | Regulatory demurrage disputes and maritime booking flows. |
| **0013** | Gemini Free-Tier On-Demand Gateway | Accepted | 2026-11-07 | Zero-cost multimodal OCR & unstructured document processing. |
| **0014** | Rate Comparer Port Drayage Booking Dispatch | Accepted | 2026-11-08 | First/last mile carrier bidding and slot dispatching. |
| **0015** | Production Release v1.0.0 CI/CD Governance | Accepted | 2026-11-09 | Release automation, Diátaxis documentation, and sign-offs. |
| **0016** | B2B EDI DCSA eBL IATA One Record | Accepted | 2026-11-10 | Multimodal EDI standards (EDI 304, 310, IFTMIN, ONE Record). |
| **0017** | FuelEU Maritime ETS Carbon Insetting | Accepted | 2026-11-11 | EU maritime emission quotas and green biofuel insetting. |
| **0018** | Repository Hygiene & Modular Refactoring | Accepted | 2026-11-11 | Standard 6-file root hygiene and Diátaxis compliance. |
| **0019** | Booking Management Modular Decomposition | Accepted | 2026-11-12 | Decomposition of large booking workspace into micro-tabs. |
| **0020** | Frontend Modular Decomposition and File Size Guardrails | Accepted | 2026-11-12 | Enforcement of <1,000 line rule per UI module. |
| **0021** | External Data Governance, Offline Topology & Zero-Cost Infrastructure | Accepted | 2026-11-12 | Lean 3-table model, Write-Through cache, VACUUM INTO, GC. |
