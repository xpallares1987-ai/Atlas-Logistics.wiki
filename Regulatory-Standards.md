# ⚖️ Regulatory Standards & Compliance Reference — Atlas Logistics

Atlas Logistics natively implements and enforces key international transport, customs, and trade regulations directly within its data models and workflow engines.

---

## 1. DCSA (Digital Container Shipping Association)

* **Standard**: DCSA Operational & Commercial API v2 / v3.
* **Scope**:
  - Ocean Booking request and confirmation lifecycles.
  - Cut-off tracking (Documentation Cut-off, VGM Cut-off, Cargo Cut-off).
  - Shipping Instructions (SI) and electronic Bill of Lading (eBL) data exchange.
  - Container equipment tracking and standard status milestones.

---

## 2. FMC 46 CFR Part 541 (Demurrage & Detention Billing)

* **Regulatory Body**: Federal Maritime Commission (FMC), United States.
* **Rule Invariants**:
  - Demurrage/Detention invoices must be issued within mandatory statutory timeframes following last free day.
  - Invoices must contain required evidentiary fields (equipment ID, vessel name, terminal, free time start/end, daily rate calculation, dispute contact).
  - Disputes filed under Part 541 automatically block automatic invoice settlement and transition into the legal escalation workflow.

---

## 3. SAT CFDI 4.0 / Complemento Carta Porte 3.1 (Mexico)

* **Regulatory Body**: Servicio de Administración Tributaria (SAT), Mexico.
* **Scope**:
  - Digital tax receipt (CFDI) with freight transport endorsement (Complemento Carta Porte 3.1).
  - Mandatory fields: Unique Digital Transport Code (`IdCCP`), hazardous material codes (`CveMaterialPeligroso`), vehicle insurance policies, vehicle registration, and driver tax identification.
  - Cryptographic validation of XML stamps (`SelloCFD`, `SelloSAT`) via WebCrypto.

---

## 4. UNCITRAL MLETR (Model Law on Electronic Transferable Records)

* **Standard**: UNCITRAL Model Law on Electronic Transferable Records (2017).
* **Implementation**:
  - Enables legal equivalence of electronic Bills of Lading (eBL) to paper negotiable documents.
  - Cryptographic chain of endorsement: `ISSUED` ➔ `ENDORSED` ➔ `TRANSFERRED` ➔ `SURRENDERED`.
  - Immutable audit trail linking each holder change to a cryptographic digital signature (RSA-PSS or ECDSA) and timestamp.

---

## 5. UNECE UN/LOCODE (Port & Logistics Code Registry)

* **Standard**: United Nations Code for Trade and Transport Locations (CEFACT).
* **Scope**:
  - 5-character alphanumeric geographic identifier (e.g., `ESBCN` for Barcelona, `NLRTM` for Rotterdam).
  - In-memory Prefix Trie and LRU cache in `@atlas/shared` enables instant sub-millisecond lookup and auto-completion across all routing, booking, and rate comparison modules.
