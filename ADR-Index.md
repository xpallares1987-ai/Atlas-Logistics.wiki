# 📋 Architectural Decision Records (ADR) Index

Atlas Logistics uses Architectural Decision Records (ADRs) to document significant technical, architectural, and design choices.

> [!NOTE]
> This page is generated from `docs/adr/` by `scripts/build-adr-index.mjs` on every wiki sync. Edit the ADR files in the repository, not this page.

---

## Complete ADR Register (0001 — 0092)

91 records: 91 Accepted.

| ADR | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [**0001**](ADR-0001-standardization-on-pnpm) | Standardization on pnpm | Accepted | 2026-06-06 |
| [**0002**](ADR-0002-independent-hybrid-architecture) | Independent Hybrid Architecture | Accepted | 2026-06-12 |
| [**0003**](ADR-0003-transition-to-internal-monorepo-workspace) | Transition to Internal Monorepo Workspace | Accepted | 2026-06-20 |
| [**0004**](ADR-0004-zero-cost-local-architecture) | Zero-Cost Local Architecture (SQLite/libSQL + Drizzle) | Accepted | 2026-08-03 |
| [**0005**](ADR-0005-fastify-websockets-for-realtime) | Fastify WebSockets for Real-Time | Accepted | 2026-08-03 |
| [**0006**](ADR-0006-bullmq-for-background-jobs) | BullMQ for Background Jobs | Accepted | 2026-08-03 |
| [**0007**](ADR-0007-micro-frontends-for-scale) | Adopting Micro-Frontends (MFE) and E2E Testing | Accepted | 2026-08-08 |
| [**0008**](ADR-0008-scm-sqlite-cqrs-workflow-engine) | SCM Embedded SQLite Architecture, Outbox Eventing, and CQRS BFF | Accepted | 2026-10-31 |
| [**0009**](ADR-0009-sqlite-wal-mandatory-foreign-keys) | SQLite WAL Mode and Enforced Foreign Key Constraints | Accepted | 2026-11-03 |
| [**0010**](ADR-0010-zero-mock-live-persistence-standard) | Zero-Mock Live Enterprise Data Standard | Accepted | 2026-11-04 |
| [**0011**](ADR-0011-webcrypto-sat-efirma-and-mletr-blockchain) | WebCrypto SAT e-Firma Hub and MLETR Decentralized Ledger Architecture | Accepted | 2026-11-05 |
| [**0012**](ADR-0012-dcsa-booking-and-fmc-demurrage-resolution) | DCSA Ocean Booking Lifecycle and FMC Part 541 Demurrage Dispute Resolution | Accepted | 2026-11-05 |
| [**0013**](ADR-0013-gemini-free-tier-on-demand-gateway-and-env-unification) | Google Gemini AI On-Demand Gateway (Free Tier) and Environment Variable Unification | Accepted | 2026-11-06 |
| [**0014**](ADR-0014-rate-comparer-port-drayage-booking-dispatch) | Comprehensive Quote-to-Booking Integration with Port Drayage and Automated Dispatch | Accepted | 2026-11-10 |
| [**0015**](ADR-0015-production-release-v1.0.0-ci-cd-governance) | CI/CD Pipeline Stabilization, Dual-Registry Container Publishing, and Release v1.0.0 Governance | Accepted | 2026-11-11 |
| [**0016**](ADR-0016-b2b-edi-dcsa-ebl-iata-one-record) | B2B Integrations Expansion: IATA ONE Record 3.0, DCSA e-BL v3.0, and EDIFACT DESADV Gateway | Accepted | 2026-11-11 |
| [**0017**](ADR-0017-fueleu-maritime-ets-carbon-insetting) | EU Maritime Regulatory Compliance Engine, EU ETS Settlement, and Cryptographic Insetting Ledger (Book-and-Claim) | Accepted | 2026-11-11 |
| [**0018**](ADR-0018-repository-hygiene-architectural-simplification-modular-refactoring) | Repository Hygiene, Architectural Simplification, and Modular Decomposition | Accepted | 2026-11-11 |
| [**0019**](ADR-0019-booking-management-modular-decomposition) | Modular Decomposition of Booking Management and Decoupling of PDF Document Generation | Accepted | 2026-11-12 |
| [**0020**](ADR-0020-frontend-modular-decomposition-and-file-size-guardrails) | Frontend Modular Decomposition and File Size Complexity Guardrails (<1,000 Lines) | Accepted | 2026-11-12 |
| [**0021**](ADR-0021-External-Data-Governance-and-Licensing) | Agile External Data Governance, Entity Cross-Linking, and Resilient Offline Architecture (Zero-Cost SQLite) | Accepted (Pragmatic Architecture Review) | 2026-11-12 |
| [**0022**](ADR-0022-enterprise-freight-forwarding-organization-schema-and-governance) | Global Enterprise Freight Forwarding Stations, Departments, Matrix RBAC, and Carrier Allocation Contracts | Accepted | 2026-11-14 |
| [**0023**](ADR-0023-native-web-crypto-session-migration) | Migration from Deprecated Lucia/Oslo Auth to Native Web Crypto Session Engine and Node Scrypt | Accepted | 2026-11-15 |
| [**0024**](ADR-0024-github-pages-spa-continuous-deployment) | GitHub Pages SPA Continuous Deployment and Pull Request Previews | Accepted (amended 2026-12-16: PR previews retired; amended 2026-12-19: `gh-pages` branch mirror retired, see Amendments) | 2026-11-15 |
| [**0025**](ADR-0025-commercial-pricing-tariff-engine-and-gl-sync) | Commercial Pricing, Dynamic Tariff Engine, Consolidation Math, and General Ledger Synchronization | Accepted | 2026-11-18 |
| [**0026**](ADR-0026-equipment-control-and-demurrage-engine) | Equipment Control, Demurrage & Detention (D&D) Clock Engine, and SOLAS VGM Compliance | Accepted | 2026-11-18 |
| [**0027**](ADR-0027-carrier-integrations-ocean-schedules-ebl-lifecycle) | Carrier Integrations, Ocean Schedules & eBL Lifecycle Architecture | Accepted | 2026-11-19 |
| [**0028**](ADR-0028-customs-brokerage-dua-mrn-disbursements-and-cbam-compliance) | Customs Brokerage, DUA/MRN, Disbursements (Suplidos) & EU CBAM Compliance Architecture | Accepted | 2026-11-19 |
| [**0029**](ADR-0029-air-cargo-messaging-cass-and-agent-network-clearing) | IATA Air Cargo Messaging (Cargo-IMP / e-AWB), CASS Reconciliation & Agent Network Clearing Architecture | Accepted | 2026-11-19 |
| [**0030**](ADR-0030-logistics-entity-taxonomy-and-unece-standards-integration) | Strict 25-Code Logistics Entity Taxonomy, Real-World Master Data & UNECE / UN/CEFACT Standards Integration | Accepted | 2026-11-19 |
| [**0031**](ADR-0031-sovereign-native-identity-and-authentication-engine) | Sovereign Native Identity, WebAuthn Passkeys, TOTP MFA, and At-Rest Encryption Engine | Accepted | 2026-11-21 |
| [**0032**](ADR-0032-supply-chain-purchase-order-and-booking-allocation-engine) | Supply Chain Purchase Order (PO) Management & Booking Allocation Engine | Accepted | 2026-11-21 |
| [**0033**](ADR-0033-supply-chain-visibility-and-predictive-milestone-tracking) | Supply Chain Visibility & Predictive Milestone Tracking Engine | Accepted | 2026-11-22 |
| [**0034**](ADR-0034-carrier-track-and-trace-async-ingestion-and-predictive-resolution) | Multi-Modal Carrier Track & Trace Async Ingestion and Predictive Resolution Engine | Accepted | 2026-11-22 |
| [**0035**](ADR-0035-b2b-customer-and-vendor-portal-architecture) | Zero-Trust B2B Customer & Vendor Portal Experience and CQRS Projections Engine | Accepted | 2026-11-23 |
| [**0036**](ADR-0036-autonomous-disruption-resolution-and-automated-rerouting-engine) | Autonomous Disruption Resolution & Automated Rerouting Engine | Accepted | 2026-11-23 |
| [**0037**](ADR-0037-sqlite-wal-concurrency-and-monorepo-invariants) | SQLite WAL Concurrency, Busy-Timeout Safety & Monorepo Package Boundaries | Accepted | 2026-11-23 |
| [**0038**](ADR-0038-customs-mtls-and-regulatory-filing-gateway) | Sovereign Customs Authority Gateway & mTLS XML/SOAP Filing Engine | Accepted | 2026-11-23 |
| [**0039**](ADR-0039-hybrid-persistence-and-crdt-synchronization) | Distributed Hybrid Persistence & CRDT Multi-Station Synchronization Engine | Accepted | 2026-11-23 |
| [**0040**](ADR-0040-financial-settlement-automated-clearing-and-outbox-event-bus) | Autonomous Financial Settlement, Automated Clearing & Outbox Event Bus | Accepted | 2026-11-23 |
| [**0041**](ADR-0041-intelligent-document-processing-and-ruggedized-wms) | Intelligent Document Processing (IDP) & Ruggedized Mobile WMS Architecture | Accepted | 2026-11-23 |
| [**0042**](ADR-0042-maritime-decarbonization-and-cbam-financial-ledger) | Maritime Decarbonization, CBAM Financial Ledger & ISO 20022 Settlement | Accepted | 2026-11-23 |
| [**0043**](ADR-0043-eu-ets-union-registry-surrender-gateway-and-allowance-ledger) | EU ETS Maritime Union Registry Surrender Gateway & Allowance Ledger | Accepted | 2026-11-28 |
| [**0044**](ADR-0044-ncts-phase-5-transit-gateway-and-guarantee-ledger) | Sovereign NCTS Phase 5 Transit Gateway & Comprehensive Guarantee Ledger | Accepted | 2026-11-29 |
| [**0045**](ADR-0045-freight-invoice-ocr-extraction-and-3way-match-reconciler) | Layout-Aware Freight Invoice OCR Extraction, Line-Item Normalization & 3-Way Match Reconciler | Accepted | 2026-11-29 |
| [**0046**](ADR-0046-intermodal-rail-and-barge-corridor-dispatch-engine) | Intermodal Rail & Barge Corridor Dispatch & Capacity Allocation Engine | Accepted | 2026-11-29 |
| [**0047**](ADR-0047-dcsa-ebl-title-transfer-and-decentralized-trust-engine) | DCSA Electronic Bill of Lading (eBL) Title Transfer & Decentralized Trust Engine | Accepted | 2026-11-29 |
| [**0048**](ADR-0048-iata-cargo-xml-gateway-and-cass-billing-settlement-engine) | IATA Cargo-XML (XFWB/XFHL/XFSU) Gateway & CASS Billing Settlement Engine | Accepted | 2026-11-29 |
| [**0049**](ADR-0049-cold-chain-telemetry-iot-and-temperature-excursion-auto-claims-engine) | Cold Chain Telemetry IoT & Temperature Excursion Auto-Claims Engine | Accepted | 2026-11-29 † |
| [**0050**](ADR-0050-dangerous-goods-adr-imdg-iata-segregation-and-auto-stowage-checker) | Dangerous Goods (ADR / IMDG / IATA DGR) Segregation & Auto-Stowage Checker | Accepted | 2026-11-29 † |
| [**0051**](ADR-0051-fmc-ocean-demurrage-and-detention-dispute-arbitrator) | FMC Ocean Demurrage & Detention Dispute Arbitrator (OSRA-22 / 46 CFR § 541) | Accepted | 2026-11-29 † |
| [**0052**](ADR-0052-autonomous-customs-valuation-and-transfer-pricing-reconciler) | Autonomous Customs Valuation & Transfer Pricing Reconciler (WTO Valuation / OECD True-Up) | Accepted | 2026-11-30 † |
| [**0053**](ADR-0053-carrier-demurrage-and-detention-invoice-ocr-and-discrepancy-auditor) | Automated Carrier Demurrage & Detention Invoice OCR & Discrepancy Auditor | Accepted | 2026-11-30 † |
| [**0054**](ADR-0054-autonomous-multimodal-ftz-inventory-and-inverted-tariff-optimizer) | Autonomous Multimodal Free-Trade-Zone (FTZ) Inventory & Inverted Tariff Optimizer | Accepted | 2026-11-30 † |
| [**0055**](ADR-0055-autonomous-multimodal-carbon-insetting-glec-engine) | Autonomous Multimodal Rail/Road Carbon Insetting & Scope 3 GLEC Framework Engine | Accepted (Phase 13 / T-83) | 2026-11-30 † |
| [**0056**](ADR-0056-multimodal-crossdock-cfs-deconsolidation-and-drayage-orchestrator) | Multimodal Cross-Dock Cross-Border CFS Deconsolidation & Drayage Hub Orchestrator | Accepted (Phase 14 / T-84) | 2026-11-30 † |
| [**0057**](ADR-0057-autonomous-multimodal-freight-marketplace-and-dynamic-spot-surcharges) | Autonomous Multimodal Freight Marketplace, Spot Bidding & Dynamic Surcharges Engine | Accepted (Phase 7 / T-85) | 2026-11-30 † |
| [**0058**](ADR-0058-b2b-edi-310-315-214-gateway-and-discrepancy-reconciliation) | B2B EDI 310/315/214 Ocean & Motor Carrier Status Gateway & Automated Discrepancy Reconciliation | Accepted (Phase 8 / T-86) | 2026-11-30 † |
| [**0059**](ADR-0059-autonomous-customs-post-clearance-audit-and-penalty-mitigation-engine) | Autonomous Customs Post-Clearance Audit (PCA), Prior Disclosure & Statutory Penalty Mitigation Engine | Accepted | 2026-11-30 † |
| [**0060**](ADR-0060-autonomous-bonded-cfs-in-bond-transit-and-form-7512-engine) | Autonomous Bonded CFS In-Bond Transit & Electronic CBP Form 7512 / IT / T&E / IE Auto-Generation Engine | Accepted | 2026-11-30 † |
| [**0061**](ADR-0061-autonomous-inland-waterway-barge-draught-and-gauge-dispatcher) | Autonomous Inland Waterway Barge Draught & River Gauge Congestion Dispatcher (Rhine/Danube Corridor) | Accepted | 2026-11-30 † |
| [**0062**](ADR-0062-autonomous-port-call-optimization-and-jit-vessel-arrival-engine) | Autonomous Port Call Optimization & Just-In-Time (JIT) Vessel Arrival Engine (DCSA Port Call 2.0 / IMO JIT) | Accepted | 2026-11-30 † |
| [**0063**](ADR-0063-autonomous-reefer-container-telemetry-and-cold-treatment-engine) | Autonomous Reefer Container Telemetry & Cold Treatment (CT / USDA APHIS) Compliance Engine | Accepted | 2026-11-30 † |
| [**0064**](ADR-0064-autonomous-cross-border-rail-wheelset-gauge-changing-and-axle-load-engine) | Autonomous Cross-Border Rail Wheelset Gauge-Changing & Axle Load Dispatch Engine | Accepted | 2026-12-01 † |
| [**0065**](ADR-0065-autonomous-feeder-vessel-container-stowage-and-lashing-engine) | Autonomous Feeder Vessel Container Stowage & Stack Lashing Force Calculator (IMO CSS / DNV) | Accepted | 2026-12-01 † |
| [**0066**](ADR-0066-autonomous-dangerous-goods-marine-pollutant-spill-engine) | Autonomous Dangerous Goods Marine Pollutant (MARPOL Annex III / IMDG) Spill Response & Emergency Outbox Engine | Accepted | 2026-12-01 † |
| [**0067**](ADR-0067-autonomous-air-freight-uld-contour-fit-deck-dispatcher) | Autonomous Air Freight Unit Load Device (ULD) Contour Fit & Deck Position Dispatcher | Accepted | 2026-12-01 |
| [**0068**](ADR-0068-autonomous-customs-transit-guarantee-balance-monitor) | Autonomous Customs Transit Guarantee Balance & Comprehensive Bond Quota Monitor | Accepted | 2026-12-01 |
| [**0069**](ADR-0069-autonomous-pipeline-liquid-bulk-ullage-engine) | Autonomous Cross-Border Pipeline & Bulk Liquid Ullage Telemetry Engine | Accepted | 2026-12-01 |
| [**0070**](ADR-0070-autonomous-dual-use-goods-export-control-engine) | Autonomous Dual-Use Goods & Military Export Control Licensing Engine | Accepted | 2026-12-01 |
| [**0071**](ADR-0071-autonomous-cross-border-rail-cim-smgs-engine) | Autonomous Cross-Border Rail CIM/SMGS Common Consignment Note & Simplified Transit Engine | Accepted | 2026-12-01 |
| [**0072**](ADR-0072-autonomous-dry-port-intermodal-slot-allocator) | Autonomous Inland Logistics Hub Dry Port (ICD) Rail-Sea Intermodal Slot Allocator | Accepted | 2026-12-01 |
| [**0073**](ADR-0073-edi-webhook-replay-protection) | Replay Protection for Signed Inbound EDI Webhooks | Accepted | 2026-12-01 |
| [**0074**](ADR-0074-sse-ticket-authentication-contract) | SSE Ticket Authentication Contract for the Event Stream | Accepted | 2026-12-01 |
| [**0076**](ADR-0076-central-tenant-isolation-guard) | Central Tenant Isolation Guard | Accepted | 2026-12-03 |
| [**0077**](ADR-0077-unified-engine-evaluation-persistence-and-live-entity-binding) | Unified Engine Evaluation Persistence & Live Entity Binding | Accepted (Phase 28 / Wave 1: T-101) | 2026-12-04 † |
| [**0078**](ADR-0078-autonomous-road-mobility-package-tachograph-cabotage-engine) | Autonomous Road Freight EU Mobility Package I Tachograph, Cabotage Cooling-Off & ERRU Compliance Engine | Accepted | 2026-12-04 |
| [**0079**](ADR-0079-dcsa-carrier-webhook-authentication) | Fail-Closed Authentication for the DCSA Carrier Webhook | Accepted | 2026-12-09 |
| [**0080**](ADR-0080-no-runtime-demo-data-in-production) | No Runtime Demo Data or Simulated Integrations in Production | Accepted | 2026-12-09 |
| [**0081**](ADR-0081-module-federation-remote-urls) | Module Federation Remote URLs: Single Env Source and Real Remotes | Accepted | 2026-12-11 |
| [**0082**](ADR-0082-unified-operational-cohesion-event-backbone) | Unified Operational Cohesion: Outbox Backbone, Live SSE Sync, and Safe-Draft Lifecycle Handoffs | Accepted | 2026-12-11 |
| [**0083**](ADR-0083-procure-to-pay-financial-closure-and-execution-cohesion) | Procure-to-Pay (AP) Financial Closure, Safe-Draft 3-Way Match, and Operational Cost Cohesion | Accepted | 2026-12-12 |
| [**0084**](ADR-0084-carrier-tracking-edi-dcsa-webhooks-and-eta-slip-cohesion) | Carrier Tracking, EDI/DCSA Webhooks, and Autonomous ETA-Slip Cohesion | Accepted | 2026-12-12 |
| [**0085**](ADR-0085-order-to-cash-ar-collections-dunning-and-credit-hold) | Order-to-Cash (O2C) AR Collections, Automated Dunning & Credit-Hold Cohesion | Accepted | 2026-12-13 |
| [**0086**](ADR-0086-customs-cbam-duty-accrual-and-cargo-release-cohesion) | Customs & EU CBAM Automated Duty Accrual, CN Verification & Cargo Release Cohesion | Accepted | 2026-12-13 |
| [**0087**](ADR-0087-tms-road-dispatch-epod-billing-and-delivery-closure) | TMS Road Dispatch & e-POD -> Safe-Draft AR Billing, Job P&L Closure & Delivery Proof Cohesion | Accepted | 2026-12-13 |
| [**0088**](ADR-0088-wms-bonded-release-customs-gate-and-3pl-storage-billing) | WMS/CFS Bonded Warehouse Release -> ADR 0086 Customs Release Gate & 3PL Storage Billing Accruals | Accepted | 2026-12-13 |
| [**0089**](ADR-0089-zero-trust-customer-portal-delivery-proof-and-ar-visibility) | Zero-Trust Customer Portal Delivery Proof, Customs/CBAM Badge & Live AR Visibility | Accepted | 2026-12-13 |
| [**0090**](ADR-0090-cbam-definitive-quarterly-reconciliation-fifo-surrender) | EU CBAM Definitive Quarterly Reconciliation, 50 t De Minimis Guard, FIFO Certificate Surrender & NCA Settlement Cohesion | Accepted | 2026-12-13 |
| [**0091**](ADR-0091-role-aware-door-to-door-shipment-file) | Role-Aware Door-to-Door Shipment File with Incoterm-Driven Phase Ownership | Accepted | 2026-12-17 |
| [**0092**](ADR-0092-file-legs-documents-consolidations) | File Legs, Transport Documents and Consolidations | Accepted | 2026-12-24 |

† The ADR states no date; this is the date it was first committed.
