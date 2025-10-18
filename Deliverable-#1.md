Participants
- Kristian Restrepo Osorio
- Miguel Angel Cock Cano
- Daniel Alejandro Garcia Zuluaica

# 1. Functional Requirements
Aligned to the final container diagram with four core services. [click here to detail requirements](https://github.com/users/kristianrpo/projects/7/views/1)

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

ID | User Story / Functional Area | Updated Summary / Functional Description
-- | -- | --
FR-O01 | Registry Lookup | Query external registries (e.g., MINTIC Central Registry or external Operator APIs) for citizen/operator information. The system handles the call asynchronously if needed. AC: Returns 202 Accepted for queued jobs or 200 OK if resolved immediately; standardized result payload with registry metadata; all lookups persisted and auditable via correlationId.
FR-O02 | Operator Registration | Submit new operator or citizen registration records to external systems through /apis/registerCitizen or equivalent. AC: Request is enqueued with state PENDING; successful execution sets state COMPLETED; failures set FAILED with provider error code; emits ConnectivityResult event on completion; idempotent by idempotencyKey.
FR-O03 | Operator Transfer | Execute operator transfer workflows (ownership or affiliation transfer) across registries. AC: Each transfer job deduplicated via idempotencyKey; full state transitions tracked (PENDING → RUNNING → COMPLETED/FAILED); emits standardized result event to Event Bus; supports retry/backoff for transient errors.
FR-O04 | Registry Deletion | Request deletion of operator or citizen entries in external registries (when allowed by external policy). AC: Successful deletions return COMPLETED; policy-denied operations return 409 Conflict with standardized reason; all actions logged and auditable; supports replay on transient errors.
FR-O05 | Work Queue Processing | Handle all integration jobs asynchronously via the Work Queue. Workers read persisted jobs, transition states, and invoke external APIs. AC: Jobs stored with payload + idempotencyKey; state machine transitions: PENDING → RUNNING → RETRY → COMPLETED/FAILED; max retry count with exponential backoff; failed jobs moved to Dead Letter Queue after exhaustion.
FR-O06 | Resiliency (Retry / Backoff / Circuit Breaker) | Ensure reliability when external APIs become unstable or unavailable. AC: Automatic retry with exponential backoff; circuit breaker trips on repeated external failures (returns 503 Retry-After to callers); metrics exposed for retry count, circuit state, and job latency; external failures do not block incoming requests (requests accepted into queue).
FR-O07 | Result Publication | Publish normalized job outcomes to the Event Bus for downstream consumers (e.g., Affiliation Management, Document Lifecycle). AC: Each published result includes job ID, external provider response, and correlation ID; deduplication ensures exactly-once delivery using delivery token; delivery confirmation required; queued if Event Bus unavailable.
FR-O08 | Audit & Traceability | Record all external calls (endpoint, payload hash, execution result, latency, correlationId) for traceability and debugging. AC: Each operation logged with timestamp and state; searchable by correlationId or idempotencyKey; PII masked per data retention policy; failures annotated with external provider code and reason.
FR-O09 | Secrets & Credentials Management | Securely manage per-operator API credentials, certificates, and tokens for external integrations. AC: Supports credential rotation without downtime; access is scoped to operator context; credentials stored encrypted and audited on read/write; unauthorized access attempts logged and alerted.
FR-O10 | Offline Continuity / Deferred Execution | Continue accepting requests when external systems or RabbitMQ are unavailable. AC: Requests accepted and stored as PENDING; background workers resume processing automatically when connectivity is restored; maintains job order and idempotency; system ensures eventual consistency.
FR-O11 | Event Consumption | Consume internal events (e.g., from Affiliation Management or Document Lifecycle) to trigger integration workflows. AC: Subscribed topics mapped to job types (e.g., affiliation.created → citizen.register); events persisted before processing; deduplication enforced by event ID.
FR-O12 | Job Introspection & Monitoring | Expose APIs (e.g., /operator/jobs) and metrics for job inspection, filtering, and observability. AC: Returns job states, attempt count, and timestamps; exposes metrics via Prometheus; allows querying by type/state/date for operational insight.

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
Below is a summary of all **Non-Functional Requirements (NFRs)** — quality and operational expectations that guide architecture, scalability, performance, and reliability. [click here to detail requirements](https://github.com/users/kristianrpo/projects/7/views/1)

ID | Title | Summary / Description
-- | -- | --
NFR-01 | Capacity and Scalability Model | The system must define expected user load and usage patterns. It should include mechanisms to monitor real usage and compare it against planned capacity, allowing proactive scaling when usage significantly increases.
NFR-02 | High Availability Architecture | Tier-0 services (authentication, affiliation, operator connectivity, and docuemnts management) must be architected for high availability and resilience. Deployments must support regional redundancy, health checks, and isolation from lower-priority services.
NFR-03 | Business Continuity and Disaster Recovery | The platform must ensure disaster recovery and data durability for both metadata and certified documents. Recovery procedures must be defined, tested, and documented to minimize downtime and data loss.
NFR-04 | Performance and Responsiveness | The system must provide responsive user interactions, particularly in authentication and access flows. Design should include performance testing, request tracing, and caching mechanisms for slow dependencies.
NFR-05 | Efficient File Delivery | The system must optimize file delivery by separating metadata and binary serving. Large files should use efficient transfer mechanisms such as streaming or chunked transfer.
NFR-06 | Service Granularity and Modularity Policy | The system must include guidelines to decide when to split or merge services. These decisions should be justified in Architecture Decision Records (ADRs) based on factors such as cohesion, volatility, and SLA differences.
NFR-07 | Reliable Data Transfer Between Operators | The system must ensure reliable, idempotent data transfer between operators. It should include mechanisms for retries, deduplication, and handling failed messages through dead-letter queues or equivalent recovery workflows.

# 3. Quality of Service (QoS) Targets (Associated to Non-functional Requirements)
This table defines the measurable Quality of Service (QoS) targets associated with the system’s non-functional requirements. Each QoS entry specifies a quantifiable performance, reliability, or capacity metric that ensures the system meets its expected operational standards.


ID | Title | QoS Description
-- | -- | --
QoS-01 | Capacity & Scalability (NFR-01) | To fulfill NFR-01 – Capacity and Scalability Model, the system must trigger scaling actions or planning when sustained traffic increases by more than 3× the defined baseline usage.
QoS-02 | High Availability Targets (NFR-02) | To meet NFR-02 – High Availability Architecture, Tier-0 services (Auth, Documents, Affiliation, Operator Connectivity) must maintain 99.99% availability, support regional redundancy, and achieve zero-downtime deployments.
QoS-03 | Continuity & Durability Metrics (NFR-03) | To ensure compliance with NFR-03 – Business Continuity and Disaster Recovery, the system must achieve RTO ≤ 30 min and RPO ≤ 5 min, with certified document durability reaching (99.9%).
QoS-04 | Authentication Responsiveness (NFR-04) | In alignment with NFR-04 – Performance and Responsiveness, authentication endpoints must achieve p95 ≤ 300 ms and p99 ≤ 600 ms latency under expected load.
QoS-05 | File Delivery Efficiency (NFR-05) | To comply with NFR-05 – Efficient File Delivery, files ≤ 10 MB must download within 2 s (p95), and files > 10 MB must use streaming or chunked transfer for delivery.
QoS-06 | Service Modularity Review (NFR-06) | To implement NFR-06 – Service Granularity and Modularity Policy, service boundaries must be re-evaluated when a component’s change rate exceeds 3× within 3 months or when SLA differences appear.
QoS-07 | Reliable Operator Data Transfers (NFR-07) | To uphold NFR-07 – Reliable Data Transfer Between Operators, transfers up to 25 MB must complete within 10 s (p95) and remain idempotent, with retry and deduplication mechanisms in place.


# 4. Context Diagram Explanation

![ADVANCE ARCHITECTURES - CONTEXT DIAGRAM (C4 PHASE #1)](https://github.com/user-attachments/assets/f2d2cc62-5d14-4c9d-a491-39c5232fa746)


The **Citizen Folder System (Operator)** acts as the central platform that enables interactions between citizens, government entities, identity providers, and external operators.  
This context diagram illustrates all **external actors** and the **information flows** that connect them to the system.  
It focuses exclusively on the *inputs* and *outputs* (data exchanges) without exposing any internal processing or technical architecture.

---

## 4.1. Overview

The Citizen Folder System is responsible for managing digital citizen records, authenticating user identities, verifying documents, and synchronizing citizen registration data across connected entities.  
Each external actor interacts with the platform through specific data flows — requests, responses, or status updates — as described below.

---

## 4.2. Main External Actors and Interactions

### 4.2.1. CITIZEN
Citizens are the primary users of the system. They can register, authenticate, and manage their personal documents within the Citizen Folder platform.

**Inbound (to Operator):**
- Sign-up / Login request (identity data)
- Upload or delete document
- Request document authenticity verification
- Request operator transfer (to another provider)

**Outbound (from Operator):**
- Document list, metadata, and status
- Available operator catalog
- Download links for documents
- Authentication or affiliation status
- Error and operation feedback

---

### 4.2.2. IdP (Identity Provider)
The Identity Provider is responsible for user authentication and identity validation.

**Inbound:**
- Authentication request (login initiation, redirect, token validation)

**Outbound:**
- Identity assertion / authentication token
- User verification result

This ensures secure access and single sign-on mechanisms between the Citizen Folder System and national identity services.

---

### 4.2.3. Authentication Files Entity
This entity verifies the authenticity of digital documents uploaded by citizens.

**Inbound:**
- Document verification request

**Outbound:**
- Authenticity result confirmation

It guarantees that only validated and trusted documents are stored or shared within the system.

---

### 4.2.4. CENTRAL REGISTRY (MINTIC)
The Central Registry manages the official registration and affiliation of citizens and operators.

**Inbound:**
- Register citizen in central registry  
- Validate citizen affiliation (uniqueness check)  
- Unregister citizen from registry  
- Request transfer of citizens  
- Operator information for registration

**Outbound:**
- Operation result (registered/unregistered status)  
- Citizen record status (exists / not exists)

This ensures centralized control and synchronization between multiple operators.

---

### 4.2.5. EXTERNAL OPERATOR
An external operator represents another instance of the Citizen Folder System that can exchange citizen data when users transfer between operators.

**Inbound:**
- Inbound transfer request (initiate)
- Document manifest (pre-signed URLs)
- Citizen information
- Confirm transfer request

**Outbound:**
- Transfer status / Acknowledgment (ACK)
- Document manifest (pre-signed URLs)
- Citizen information

This supports interoperability between different operators managing citizen data.

---

### 4.2.6. ADMIN
The administrative actor supervises and approves data transfers, affiliation updates, and operational changes within the system.

**Inbound:**
- Transfer requests awaiting approval

**Outbound:**
- Approve or deny transfer

- Transfer status updates (associated with affiliations)


## 5. Container Diagram — High-Level Overview

![ADVANCE ARCHITECTURES - Copy of CONTIANER DIAGRAM (C4 PHASE #2) (9)](https://github.com/user-attachments/assets/7103553d-4c80-4812-9beb-1510c3b93714)

The platform is organized as a small, cohesive set of **four microservices** that share the same reason for change (citizen folder lifecycle) and evolve together. Each service exposes a clear API surface and communicates through a combination of **synchronous REST** (via the API Gateway) and **asynchronous events** (via an Event Bus/Work Queue). The architecture is **fault-tolerant**, horizontally scalable, and observable end-to-end.

### 5.1. Containers (Microservices)

1) **Identity & Authentication**  
   - **Purpose:** Sign-up, sign-in, logout, token issuance (JWT access/refresh), token rotation, throttling/lockout, JWKS exposure.  
   - **Integrations:** IdP (OIDC/SAML) for identity assertions; Auth DB and Session/Token Cache.  
   - **Notes:** Enforces RBAC; emits security/audit events; exposes `/.well-known/jwks.json`.

2) **Affiliation Management**  
   - **Purpose:** Full citizen↔operator affiliation lifecycle: request, eligibility verification, admin approval/rejection, confirmation/cancel, removal, and operator-to-operator transfers.  
   - **Integrations:** Operator Connectivity (for eligibility and registry effects), Document Lifecycle (for manifests), Event Bus, Affiliation DB.  
   - **Notes:** Idempotent commands via `requestId`; emits domain events (e.g., `AffiliationRequested`, `Approved`, `Rejected`, `Removed`).

3) **Operator Connectivity**  
   - **Purpose:** Gateway for external operator/registry interactions (Central Registry/MINTIC, Authentication Files Entity, external operators).  
   - **Integrations:** Connectivity DB for lookups/status; Work Queue for long-running or retriable calls; Event Bus for outcomes.  
   - **Notes:** Handles retries, backoff, and circuit breakers to isolate upstream failures.

4) **Document Lifecycle**  
   - **Purpose:** Document CRUD within a citizen folder: request upload/download URLs (S3), commit metadata (Dynamo/relational), delete, and authenticity verification.  
   - **Integrations:** Object Storage (buckets) for binaries; Metadata DB for descriptors and audit; Event Bus for `Document*` events.  
   - **Notes:** Generates **manifests/snapshots** (pre-signed GETs) for affiliations or date ranges.

> **API Gateway**: Fronts all client traffic (Web UI, internal tools). Performs request routing, authN/Z enforcement, rate limiting, and request shaping (pagination, sorting).

### 5.2. Data Stores

- **Auth DB & Session/Token Cache:** Credentials, user profiles, token/jti revocation lists.
- **Affiliation DB:** Affiliation state machine, approvals, transfers, audit trails.
- **Connectivity DB:** External operator catalog, registry statuses, integration metadata.
- **Metadata DB:** Document descriptors, hashes, authenticity state.
- **Object Storage (Bucket):** Immutable document binaries via **pre-signed URLs**.

### 5.3. Eventing & Asynchrony

- **Event Bus (e.g., RabbitMQ):**  
  - Publishes domain events: `AffiliationRequested/Approved/Rejected/Removed`, `DocumentAuthenticating/Authenticated/Unauthenticated`, `CitizenDocumentsDeleted`, etc.  
  - **At-least-once** delivery with **idempotent** consumers (`eventId`) to avoid duplicate effects.
- **Work Queue:**  
  - Offloads long-running, flaky, or external operations (registry calls, document verification).  
  - Supports retries with exponential backoff and dead-lettering.

