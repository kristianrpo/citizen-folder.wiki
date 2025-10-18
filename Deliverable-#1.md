# 1. Functional Requirements
Aligned to the final container diagram with four core services.

---

## 1.1 Identity & Authentication

| ID | User Story Name | Summary / Functional Description |
|----|------------------|----------------------------------|
| **FR-A01** | Login (Internal) | User authenticates with email/username + password. System validates credentials and issues **access token (JWT or opaque)** and **refresh token**. **AC:** valid → 200 + tokens; invalid → 401; audit login event. |
| **FR-A02** | Logout (Current Session) | User ends the current session. **AC:** access token revoked/blacklisted; next calls → 401; audit logout. |
| **FR-A03** | Refresh / Rotate Tokens | Exchange refresh token for a new access token; rotate refresh token. **AC:** valid & unused → 200 + new pair; reused/expired → 401; rotation enforced. |
| **FR-A04** | RBAC Enforcement | APIs enforce roles **Citizen**/**Admin** (and future roles). **AC:** insufficient role → 403; permitted → 200. |
| **FR-A05** | Sign-Up + Identity Verification | New user registers via internal form. System verifies identity (email verification and/or ID check) and creates baseline profile. **AC:** duplicate → 409; success → profileId + audit. |
| **FR-A06** | Account Deletion (User-initiated) | User deletes account after strong re-auth. **AC:** invalidate sessions; emit `UserDeleted`; block if legal hold; audit irreversible marker. |
| **FR-A07** | Key Management & JWKS | Service signs JWTs with managed keys; exposes `/.well-known/jwks.json`; supports key rotation. **AC:** old keys accepted until grace window ends; rotation event logged. |
| **FR-A08** | Throttling & Lockout | Rate-limit login attempts and temporarily lock accounts on repeated failures. **AC:** N consecutive failures → 423/429; audit throttling events. |
| **FR-A09** | Token Introspection/Revocation | Validate/kill opaque or JWT tokens via cache/DB. **AC:** revoked token → 401; propagation < T seconds; audit revocation. |

---

## 1.2 Affiliation Management

| ID | User Story Name | Summary / Functional Description |
|----|------------------|----------------------------------|
| **FR-F01** | List Eligible Operators | Citizen requests operator list and eligibility info. Service may query **Operator Connectivity** to enrich eligibility. **AC:** paginated; filters by region/type; 200. |
| **FR-F02** | Create Affiliation (Citizen→Operator) | Citizen requests affiliation with an operator. Duplicate active pair → 409 |
| **FR-F03** | Verify Eligibility | Validate citizen/operator eligibility (via **Operator Connectivity**). **AC:** eligible → proceed; ineligible → 422 with reason; audit decision. |
| **FR-F04** | Approve/Reject Transfer (Admin) | Admin approves/rejects operator transfer requests. **AC:** approve → `APPROVED` + event; reject → `REJECTED` + reason; idempotent via `requestId`. |
| **FR-F05** | Confirm/Cancel by Operator | Operator confirms or cancels a pending affiliation/transfer. **AC:** confirm → `AFFILIATED`; cancel → `CANCELLED`; emits event. |
| **FR-F06** | Remove Affiliation | Citizen/Admin removes an active affiliation. **AC:** affiliation and associated citizen record are permanently deleted from the database; emits `AffiliationRemoved`; 404 if not found. |
| **FR-F07** | Get Affiliation Status | Retrieve current status of an affiliation. **AC:** 200 with current status; 404 if not found. |
| **FR-F08** | Request Document Manifest | For an active affiliation, request document **manifest** (pre-signed GETs) from **Document Lifecycle**. **AC:** returns list with expiry; invalid/unauthorized affiliation → 403/409. |
| **FR-F09** | Events: Produce & Consume | Produce `Affiliation*` events (requested/approved/rejected/removed). Consume **Operator Connectivity** outcomes and update status. **AC:** at-least-once; idempotent by `eventId`; durable offset. |
| **FR-F10** | Pagination & Filtering | List affiliations by status, operator, date. **AC:** page/size; default sort `createdAt`; totals returned. |

---

## 1.3 Operator Connectivity

| ID | User Story Name | Summary / Functional Description |
|----|------------------|----------------------------------|
| **FR-O01** | Registry Lookup | Query central registry (MINTIC) or external operator systems for citizen/operator records. **AC:** 202 accepted job or 200 sync (if fast); standardized result payload; audit request. |
| **FR-O03** | Initiate Transfer | Execute operator transfer operations with external systems. **AC:** idempotent by `idempotencyKey`; state transitions recorded; emits result event. |
| **FR-O04** | Registry Deletion | Request deletion in external registry (where policy allows). **AC:** success → `COMPLETED`; blocked by policy → 409 + reason; audit. |
| **FR-O05** | Work Queue Processing | Jobs enqueued with payload + `idempotencyKey`; worker updates states: `PENDING` → `RUNNING` → `RETRIED`* → `COMPLETED`/`FAILED`. **AC:** max retries with backoff; dead-letter on exhaustion. |
| **FR-O06** | Resiliency (Retry/Backoff/Circuit) | Automatic retry with exponential backoff; circuit breaker for unstable endpoints. **AC:** open circuit returns 503 with `Retry-After`; metrics exposed. |
| **FR-O07** | Result Publication | Publish normalized results to event bus for consumers (Affiliation Mgmt, etc.). **AC:** exactly-once effect via dedupe key; delivery confirmed. |
| **FR-O08** | Audit & Trace | Persist external calls (endpoint, payload hash, status, latency, correlationId). **AC:** searchable by correlationId; PII scrubbed per policy. |
| **FR-O09** | Secrets & Credentials | Manage per-operator API keys/certs securely. **AC:** rotation without downtime; access scoped by operator; audit access. |
| **FR-O10** | Register Citizen | Endpoint `POST /apis/registerCitizen` to register a citizen in the system or operator registry. **AC:** validates payload; returns 201 with citizen ID; emits `CitizenRegistered` event; audit entry created. |
| **FR-O11** | Unregister Citizen | Endpoint `DELETE /apis/unregisterCitizen` to remove a citizen from registry. **AC:** 200 on success; 404 if not found; emits `CitizenUnregistered` event; audit removal action. |
| **FR-O12** | Authenticate Document | Endpoint `PUT /apis/authenticateDocument` to verify or authenticate a document associated with a citizen. **AC:** returns authentication result (`AUTHENTIC`/`TAMPERED`); emits `DocumentAuthenticated` event. |
| **FR-O13** | Validate Citizen | Endpoint `GET /apis/validateCitizen/{id}` to validate citizen status in registry. **AC:** returns verification status (`VALID`, `NOT_FOUND`, `SUSPENDED`); 404 if unknown. |
| **FR-O14** | Get Operators | Endpoint `GET /apis/getOperators` to list registered operators or external registry connections. **AC:** returns list with `operatorId`, `name`, and `status`; paginated; 200 on success. |


---

## 1.4 Document Lifecycle

| ID | User Story Name | Summary / Functional Description |
|----|------------------|----------------------------------|
| **FR-D01** | Request Upload URL | User requests to **upload a new document or version directly to S3**. **AC:** return upload endpoint + expiry; enforce size/type policy. |
| **FR-D02** | Commit Upload | After upload, client commits; system persists metadata pointer, **server-side hash**, size, `versionId`. **AC:** incomplete upload → 422; success → `DocumentUploaded` audit/event. |
| **FR-D03** | Validate Mandatory Metadata | On ingest/commit, validate: `documentType, issuer, issueDate, receivedDate, checksum/hash, size, mimeType`. **AC:** missing/invalid → 400 with field errors. |
| **FR-D04** | List Documents (Paginated) | List documents in the citizen’s folder. **AC:** page/size; default sort `createdAt`; totals returned. |
| **FR-D05** | Filter / Search Documents | Filter by type, issuer, date range, `certificationStatus`; keyword on title/notes. **AC:** combined filters supported. |
| **FR-D06** | Download URL | Generate **pre-signed GET** for a document/version. **AC:** URL + expiry; RBAC & ownership enforced; audit download issued. |
| **FR-D07** | Delete Document/Version | Delete an entire document or a specific version. **AC:** soft-delete + audit; 404 if missing; block if `certified` and policy forbids → 409. |
| **FR-D09** | Authenticate / Verify | Verify integrity/signature of a document (hash/signature). **AC:** valid → `AUTHENTIC`; invalid → `TAMPERED`; record result & timestamp. **Generates an event** on `documents.authenticate.request` and receives confirmation on completion. |
| **FR-D10** | Manifests & Snapshots | Generate **manifest** (list of pre-signed GETs + metadata) for an affiliation or time range. **AC:** includes hash + expiry; shared via Affiliation Mgmt on request. |
| **FR-D11** | Events: Produce | Publish document-related events: `DocumentAuthenticating`, `DocumentAuthenticated`, `DocumentUnauthenticated`. **AC:** at-least-once; idempotent by `eventId`; document states: `UNAUTHENTICATED`, `AUTHENTICATING`, `AUTHENTICATED`. |
| **FR-D13** | Detail Document | Retrieve full metadata, audit history, and status (including authentication state) of a specific document. **AC:** 404 if not found; includes version and event logs. |
| **FR-D14** | Delete All Citizen Documents | Delete all documents from a citizen when transferred. **AC:** all documents soft-deleted; audit + event `CitizenDocumentsDeleted`. |


---

### Cross-Cutting Notes
- **Observability:** Correlation IDs from gateway → services → queue → events; structured logs & metrics.
- **Idempotency:** All state-changing operations accept an `Idempotency-Key`; duplicates are safe.
- **Error Model:** 200/201, 202 (async accepted), 400/401/403/409/422, 429/503 (throttle/circuit).
- **Security & Privacy:** Minimize PII in events/logs; audit sensitive actions; least-privilege for DB and service accounts.


# 2. Non-Functional Requirements
Below is a summary of all **Non-Functional Requirements (NFRs)** — quality and operational expectations that guide architecture, scalability, performance, and reliability.

ID | Title | Summary / Description
-- | -- | --
NFR-01 | Capacity and Scalability Model | The system must define expected user load and usage patterns. It should include mechanisms to monitor real usage and compare it against planned capacity, allowing proactive scaling when usage significantly increases.
NFR-02 | High Availability Architecture | Tier-0 services (authentication, signatures, discovery, and certified downloads) must be architected for high availability and resilience. Deployments must support regional redundancy, health checks, and isolation from lower-priority services.
NFR-03 | Business Continuity and Disaster Recovery | The platform must ensure disaster recovery and data durability for both metadata and certified documents. Recovery procedures must be defined, tested, and documented to minimize downtime and data loss.
NFR-04 | Performance and Responsiveness | The system must provide responsive user interactions, particularly in authentication and access flows. Design should include performance testing, request tracing, and caching mechanisms for slow dependencies.
NFR-05 | Efficient File Delivery | The system must optimize file delivery by separating metadata and binary serving. Large files should use efficient transfer mechanisms such as streaming or chunked transfer.
NFR-06 | Data Retention and Storage Policy | Certified documents must be stored permanently using tamper-proof storage. Non-certified documents must follow a defined quota policy, including usage alerts and efficient handling of large transfers.
NFR-07 | Service Granularity and Modularity Policy | The system must include guidelines to decide when to split or merge services. These decisions should be justified in Architecture Decision Records (ADRs) based on factors such as cohesion, volatility, and SLA differences.
NFR-08 | Reliable Data Transfer Between Operators | The system must ensure reliable, idempotent data transfer between operators. It should include mechanisms for retries, deduplication, and handling failed messages through dead-letter queues or equivalent recovery workflows.

# 3. Quality of Service (QoS) Targets
This table defines the measurable Quality of Service (QoS) targets associated with the system’s non-functional requirements. Each QoS entry specifies a quantifiable performance, reliability, or capacity metric that ensures the system meets its expected operational standards.


ID | Title | QoS Description
-- | -- | --
QoS-01 | Capacity & Scalability (NFR-01) | To fulfill NFR-01 – Capacity and Scalability Model, the system must trigger scaling actions or planning when sustained traffic increases by more than 3× the defined baseline usage.
QoS-02 | High Availability Targets (NFR-02) | To meet NFR-02 – High Availability Architecture, Tier-0 services (Auth/OIDC, PKI, Discovery, Certified Downloads) must maintain 99.99% availability, support regional redundancy, and achieve zero-downtime deployments.
QoS-03 | Continuity & Durability Metrics (NFR-03) | To ensure compliance with NFR-03 – Business Continuity and Disaster Recovery, the system must achieve RTO ≤ 30 min and RPO ≤ 5 min, with certified document durability reaching 11×9 (99.999999999%).
QoS-04 | Authentication Responsiveness (NFR-04) | In alignment with NFR-04 – Performance and Responsiveness, authentication endpoints must achieve p95 ≤ 300 ms and p99 ≤ 600 ms latency under expected load.
QoS-05 | File Delivery Efficiency (NFR-05) | To comply with NFR-05 – Efficient File Delivery, files ≤ 10 MB must download within 2 s (p95), and files > 10 MB must use streaming or chunked transfer for delivery.
QoS-06 | Retention & Storage Compliance (NFR-06) | To satisfy NFR-06 – Data Retention and Storage Policy, certified documents must have unlimited retention using WORM storage, while non-certified files must follow quota limits and usage alerts.
QoS-07 | Service Modularity Review (NFR-07) | To implement NFR-07 – Service Granularity and Modularity Policy, service boundaries must be re-evaluated when a component’s change rate exceeds 3× within 3 months or when SLA differences appear.
QoS-08 | Reliable Operator Data Transfers (NFR-08) | To uphold NFR-08 – Reliable Data Transfer Between Operators, transfers up to 25 MB must complete within 10 s (p95) and remain idempotent, with retry and deduplication mechanisms in place.

# 4. Context Diagram
The following context diagram represents the **external interactions** of the *Citizen Folder System (Operator)* with all relevant actors in its ecosystem.  
It describes the **information flows** entering and leaving the platform without exposing any internal logic or microservice implementation details.

![ADVANCE ARCHITECTURES - CONTEXT DIAGRAM](https://github.com/user-attachments/assets/d03ee359-f63f-4d4f-af4f-2db03dff9192)

## 4.1. Overview
The **Citizen Folder System** acts as the central platform that enables citizens, public entities, and companies to exchange certified digital documents with traceability and integrity guarantees.  
It ensures that identity, authorization, and data exchange processes occur securely through coordinated interactions with external institutions.

## 4.2. Main External Actors
- **Citizen:** Registers, manages petitions, receives notifications, and accesses certified or official documents within their digital folder.  
- **Civil Registry:** Verifies citizen identity during folder creation and provides signed official ID data.  
- **Central Registry (MINTIC):** Manages operator discovery and citizen affiliation across operators.  
- **Entity (Associated to Operator):** Issues, requests, and acknowledges official documents and petitions through its own operator.  
- **Entity (Without Operator):** Non-integrated institutions that exchange document packages via secure email channels and acknowledgment receipts.  
- **Company (Premium PQRS):** Registered organizations using the platform for PQRS case management linked to citizen folders.  
- **Analyst:** Authorized public users who query aggregated and anonymized metadata for analytics and policy indicators.  
- **IdP (Identity Provider):** External authentication service handling login, SSO, and identity verification before access to the platform.
