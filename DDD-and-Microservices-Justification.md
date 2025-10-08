# Citizen Folder System (DDD)

## 1. Gain a deep understanding of the domain.

### 1.1. Domain Overview

The Citizen Folder System (Carpeta Ciudadana) is a national digital platform designed to end the need for citizens to act as couriers between government entities, ensuring that documents can be securely stored, exchanged, and verified online.

At its core, the system provides each citizen with a personal digital folder where all documents relevant to them are permanently stored, classified, and protected with digital signatures and metadata. These documents can be issued, requested, shared, or replaced by both citizens and entities, always under strict authorization and traceability policies.

**Problem the Domain Solves**

Traditional government and private procedures require citizens to physically manage and deliver paper documents between institutions. This results in:

- Redundant verification and storage of identical information across agencies.
- Loss of authenticity and trust in digital exchanges.
- Low efficiency, high costs, and dependence on manual steps.

The Citizen Folder system addresses these issues by creating a federated digital repository managed by independent Operators under government oversight, where documents:

- Are authenticated once and remain valid across all entities.
- Can be shared securely without the citizen re-submitting them.
- Maintain permanent traceability and certification.

---

### 1.2. Ubiquitous Language (Glossary)

**Citizen**  
The individual owner of a Citizen Folder who can receive, store, send, or request documents.  
*Verified by an Operator; may act as both sender and requester.*

**Citizen Folder (Folder)**  
Logical container that holds all documents, metadata, and permissions for one citizen.  
*Exactly one per citizen; managed by one Operator.*

**Operator**  
Service provider that manages citizen folders and verifies identities.  
*Acts as intermediary for document transfer, certification, and notifications. Provides infrastructure.*

**Entity**  
Any public or private organization that issues, requests, or receives documents through the platform.  
*Examples: embassies, universities, registries, companies.*

**Central Registry (Centralizer)**  
National service for discovering operator affiliations and creating basic user records (email + operator).  
*Handles only discovery and affiliation; never stores document payloads.*

**Immutable Address**  
Unique, permanent email-like address assigned to each citizen folder at registration.  
*Used for automatic document ingestion and identification; cannot be changed.*

**Document**  
Digital file stored in a citizen’s folder, including all mandatory metadata and state.  
*Can be official, certified, or temporary.*

**Metadata**  
Structured descriptive information about a document: type, issuer, issue / received date, context, certification status, etc.  
*Mandatory for every document to ensure classification and traceability.*

**Document State**  
Lifecycle value of a document: `TEMPORARY`, `OFFICIAL`, or `REPLACED`.  
*Temporaries may be replaced by official versions while keeping history.*

**Certification Status**  
Indicates whether a document is verified and digitally signed: `NONE`, `PENDING`, `CERTIFIED`, `FAILED`.  
*Determines trust level and size-policy exemption.*

**Package**  
A bundle of one or more documents assembled for delivery to an entity.  
*May target entities with an Operator (operator-to-operator) or without (email channel).*

**Request / Petition**  
A formal demand for documents or information between a Citizen and an Entity.  
*Two directions: (1) Inbound Request (Entity → Citizen) – entity asks a citizen for documents, requiring citizen consent. (2) Outbound Request (Citizen → Entity) – citizen asks an entity for new or official documents.*

**Consent**  
Citizen’s explicit approval to share requested documents with a requesting entity.  
*Logged and auditable per request; required before outbound transfer.*

**Notification**  
Message that informs citizens or entities of relevant events (new document, petition update, replacement, etc.).  
*Sent by email, SMS, or in-app; includes details and timestamps.*

**Analyst**  
Authorized staff of a public entity who can query aggregated metadata for reporting and policy analysis.  
*Has no access to document contents; only anonymized metadata.*

**Operator Discovery**  
Process of identifying which operator manages a target citizen or entity folder through the Central Registry.  
*Enables direct operator-to-operator communication.*

**Ingestion**  
Receiving and processing incoming documents (via citizen upload, operator transfer via email).  
*Involves validation, metadata assignment, and notifications.*

**Temporary Document Replacement**  
Mechanism to substitute a temporary document with its official certified version, preserving traceability and history.  
*Ensures audit continuity.*

**Permission / Access Rule**  
Authorization configuration defining which entities or operators may view, request, or download a citizen’s documents.  
*Managed directly by the citizen (see US-20).*

**Premium Service (PQRS)**  
Value-added service offered by some operators to companies for managing PQRS cases linked to citizen folders.  
*Involves company registration (US-23) and case management (US-22).*

**Audit Trail**  
Immutable log of every significant action (upload, request, approval, replacement, transfer).  
*Ensures legal traceability and accountability.*

**Event**  
Any significant occurrence in the system (document added, request approved, notification sent).  
*Triggers notifications, analytics updates, or inter-operator messages.*

---

### 1.3. Domain Stories

#### 1.3.1. Citizen Onboarding & Immutable Address
- **Trigger:** A person decides to join the Citizen Folder ecosystem.  
- **Primary actors:** Citizen, Operator, Civil Registry, Central Registry.  
- **Preconditions:** The person chooses an Operator.  
- **Main flow:**
  1. Operator verifies identity with the Civil Registry and creates the Citizen Folder.
  2. An immutable folder address is assigned to the citizen.
  3. The citizen’s single affiliation is registered in the Central Registry.
- **Postconditions / Value:** The citizen owns a verified folder and a permanent address that will not change across operator transfers.

#### 1.3.2. Entity Issues Certified Documents via Operator Discovery
- **Trigger:** An entity (e.g., Ministry of Education) needs to deliver official diplomas to a citizen.  
- **Primary actors:** Entity, Entity’s Operator, Central Registry, Citizen’s Operator, Citizen.  
- **Preconditions:** The entity has a contract with an Operator.  
- **Main flow:**
  1. The entity’s Operator uses the Central Registry to discover the citizen’s current Operator.
  2. It sends a direct operator-to-operator transfer with the signed document and mandatory metadata.
  3. The destination Operator ingests the document into the citizen’s folder and notifies the citizen. Now the citizen can download or watch all the new files.
- **Postconditions / Value:** Certified documents arrive with integrity and metadata; discovery is centralized but payload transfer is direct.

#### 1.3.3. Email-Based Ingestion to the Immutable Address
- **Trigger:** An external sender emails documents to the citizen’s immutable address.  
- **Primary actors:** Sender (Entity), Citizen’s Operator, Citizen.  
- **Preconditions:** The citizen has an immutable address.  
- **Main flow:**
  1. Operator receives the email for that immutable address via centralizer.
  2. Valid attachments are transformed into Documents with mandatory Metadata.
  3. Documents appear automatically in the citizen’s folder and a notification is sent.
- **Postconditions / Value:** Zero-friction intake of documents without citizen intervention.

#### 1.3.4. Citizen Petition with Consent
- **Trigger:** An embassy (entity) requests documents from a citizen for any process.  
- **Primary actors:** Entity, Entity’s Operator, Citizen’s Operator, Citizen.  
- **Preconditions:** The entity registers a petition listing required items.  
- **Main flow:**
  1. Citizen is notified (SMS/email) and reviews requested items.
  2. Citizen authorizes or denies each item; authorized docs are delivered (operator-to-operator or email if the entity has no operator).
  3. If an item is missing, the citizen may upload a temporary document to proceed.
  4. Petition status and audit trail are updated for both sides.
- **Postconditions / Value:** Controlled, auditable sharing based on explicit consent, with temporary files unblocking processes.

#### 1.3.5. Entity Request for Official Documents
- **Trigger:** The citizen needs an official/certified version (e.g., diplomas) not yet in the folder.  
- **Primary actors:** Citizen, Citizen’s Operator, Issuing Entity (and its Operator).  
- **Preconditions:** Citizen initiates an outbound request to the issuing entity.  
- **Main flow:**
  1. Operator sends a formal, traceable request including the necessary metadata.
  2. The issuing entity produces a signed document and delivers it (operator-to-operator).
  3. The official document is stored and, if applicable, replaces the temporary one while preserving history.
- **Postconditions / Value:** The citizen obtains authoritative documents with full traceability and version history.

#### 1.3.6. Citizen Sends Packages to Entities (With and Without Operator)
- **Trigger:** Citizen needs to submit a set of documents to an entity for a process (e.g., job application).  
- **Primary actors:** Citizen, Citizen’s Operator, Entity (+/- Operator).  
- **Preconditions:** Citizen assembles a Package from folder documents.  
- **Main Flow:**
  1. If the entity has an Operator, the package is sent operator-to-operator to the entity’s institutional folder.
  2. If the entity has no Operator, delivery occurs via email (attachments or secure link).
  3. Delivery is audited and visible to the citizen.
- **Postconditions / Value:** Paperless, traceable submissions regardless of the entity’s integration level.

#### 1.3.7. Premium PQRS Case Management
- **Trigger:** A company subscribes to a Premium service to manage PQRS cases tied to citizen folders.  
- **Primary actors:** Company, Operator (Premium), Citizen.  
- **Preconditions:** Company is registered and verified for Premium service.  
- **Main flow:**
  1. Company opens a PQRS case linked to a citizen.
  2. The company issues document requests through the platform; the citizen provides or authorizes them.
  3. Documents and interactions are stored and traceable inside the ecosystem.
- **Postconditions / Value:** End-to-end customer case handling integrated with the citizen’s folder.

#### 1.3.8. Metadata Analytics
- **Trigger:** An authorized analyst needs aggregated insights (e.g., Notaries, Education, Civil Registry).  
- **Primary actors:** Analyst, Analytics service.  
- **Preconditions:** Only metadata is accessible (no content).  
- **Main flow:**
  1. Analyst runs domain-specific queries (volumes, certification rates, issuance times).
  2. System returns aggregated/anonymous results and visual summaries.
- **Postconditions / Value:** Policy insights with privacy preserved.

#### 1.3.9. Operator Transfer (Single Affiliation)
- **Trigger:** A citizen decides to move their folder from Operator A to Operator B.  
- **Primary actors:** Citizen, Current Operator, New Operator, Central Registry.  
- **Preconditions:** Citizen has exactly one active affiliation.  
- **Main Flow:**
  1. Citizen requests transfer to the new operator.
  2. Current operator prepares folder + documents for migration.
  3. New operator receives and activates the folder.
  4. Central Registry updates the citizen’s single affiliation to the new operator.
- **Postconditions / Value:** Seamless continuity: immutable address remains; affiliation changes are reflected centrally.

#### 1.3.10. Browse, Search & Download
- **Trigger:** A citizen needs to find and use a stored document.  
- **Primary actors:** Citizen, Operator.  
- **Preconditions:** The folder contains documents with metadata.  
- **Main Flow:**
  1. Citizen lists and filters documents by metadata (type, issuer, dates).
  2. Citizen opens a document view with key metadata and certification badge.
  3. Citizen downloads the document; the action is recorded.
- **Postconditions / Value:** Quick retrieval and lawful use of documents, as expected in the platform.

---

### Business Capabilities

| # | Capability | Brief description (business-level) | Representative User Stories | Category |
|---|------------|------------------------------------|-----------------------------|---------|
| 1 | Citizen Registration & Affiliation | Register a citizen with a chosen operator, verify identity with Civil Registry, and maintain a single active affiliation. | US-01, US-02 | Core |
| 2 | Immutable Address Assignment | Issue a unique, permanent folder address for each citizen, preserved across operator transfers. | US-03 | Core |
| 3 | Document Ingestion & Long-Term Storage | Ingest documents (manual upload, operator transfer via email) and store them permanently with integrity and audit. | US-04, US-12, US-24 | Core |
| 4 | Document Catalog & Retrieval | List, filter, search, and download documents using metadata; record accesses. | US-05 | Core |
| 5 | Mandatory Metadata Management | Enforce and persist required metadata on every ingest/transfer; preserve original metadata from senders. | US-07 | Core |
| 6 | Storage Policy by Certification | Apply size limits to non-certified docs and exempt certified ones; operator-level policy control. | US-06 | Supporting |
| 7 | Digital Signature Verification & Certification | Validate signatures and expose certification status/badges for authenticity. | US-08 | Core |
| 8 | Temporary → Official Replacement & Versioning | Replace temporary docs with official certified versions while preserving history and labels. | US-09, US-18, US-21 | Core |
| 9 | Operator Discovery | Identify which operator manages a target citizen/entity via the Central Registry (discovery only). | US-10 | Supporting |
| 10 | Inter-Operator Transfer (Send/Receive) | Send signed docs + metadata operator-to-operator and receive/acknowledge at destination. | US-11, US-12 | Supporting |
| 11 | Notification Orchestration | Notify citizens/entities about arrivals, requests, updates, and replacements across channels. | US-13 | Supporting |
| 12 | Package Assembly & Delivery (Integrated Entity) | Assemble a package and deliver it operator-to-operator to an entity with operator. | US-14 | Core |
| 13 | Package Delivery (Non-Integrated Entity) | Deliver packages via email (attachments or links) to entities without operator; audit the shipment. | US-15 | Core |
| 14 | Inbound Petitions (Entity → Citizen) & Consent | Entities request documents; citizens authorize/deny per item; share accordingly; track status. | US-16, US-17, US-19 | Core |
| 15 | Outbound Official Document Requests (Citizen → Entity) | Citizens request official/certified documents from issuers; automatic delivery to the folder. | US-21 | Core |
| 16 | Access & Permission Management | Configure who can view/download/request each document; deny and audit unauthorized attempts. | US-20 | Core |
| 17 | Premium PQRS Case Management | Companies registered for Premium can manage PQRS cases linked to citizen folders and request evidence. | US-22, US-23 | Supporting |
| 18 | Metadata Analytics (Phase 1) | Allow authorized analysts to run aggregated, domain-specific queries over metadata (no content). | US-25 | Supporting |

---

## 2. Define Subdomains (Updated)

These subdomains group cohesive responsibilities that change together and keep coupling low.

### 2.1. Core Subdomains

#### 2.1.1. Folder Management
**Responsibility:** Own the lifecycle of citizen and entity folders, including registration, immutable/institutional address assignment, single-operator affiliation, and operator transfer coordination.  
**Notes:** Now models two aggregates: `CitizenFolder` and `EntityFolder` (institutional folder for integrated companies/entities).

#### 2.1.2. Document Lifecycle
**Responsibility:** Manage the end-to-end lifecycle of documents stored in any folder (citizen or entity): ingestion (upload, operator transfer, email), integrity verification, mandatory metadata, catalog & versioning, temporary→official replacement, retrieval grants, and storage/archival.  
**Notes:** Certification/Signature validation and Storage Policy & Quotas are treated as internal modules executed during ingestion and policy checks (not separate subdomains).

#### 2.1.3. Authorization & Consent
**Responsibility:** Central decision point for access and data sharing. Evaluates policies and explicit consents (purpose/scope/time-bound) and returns Permit/Deny with obligations. Maintains the authoritative consent registry.

#### 2.1.4. Inter-Entity Exchange
**Responsibility:** Orchestrate interactions with external entities and companies: inbound access requests (petitions), outbound dispatch of packages, delivery channels (operator or email), acknowledgments/receipts, retries/SLA, and case timelines.  
**Notes:** PQRS Case Management lives here as a module that reuses the same petition/dispatch pipeline and attaches a case timeline; it does not store binaries.

### 2.2. Supporting Subdomains

#### 2.2.1. Operator Connectivity (Unified)
**Responsibility:** Single place for inter-operator discovery + delivery. Resolves “who manages which folder/entity” (via Centralizer), keeps a privacy-preserving cache, and performs operator-to-operator transfers with retries/acks and endpoint catalog.

#### 2.2.2. Notification Orchestration
**Responsibility:** Multi-channel notifications (email/SMS/in-app), templates, preferences, retries, and delivery history for domain events (new document, petition updates, replacements, etc.).

#### 2.2.3. Metadata Analytics
**Responsibility:** Read-only, aggregated/anonymized metadata for analysts. Built from domain events into snapshots/dashboards. Out of the online critical path.

#### 2.2.4. Identity & Authentication (Supporting)
**Responsibility:**  
- Provide authentication and identity federation for users (citizens, operators, and entities).  
- Manage credentials and sessions.  
- Delegate all domain-level folder registration and operator affiliation to the Folder Management subdomain after successful identity verification.

---

## 3. Bounded Contexts (Updated)

Each context defines a consistent model and ubiquitous language boundary.

### 3.1. Core Bounded Contexts

#### 3.1.1. Folder Management Context
- **Subdomain:** Folder Management (Core)  
- **Responsibility:** Manage `CitizenFolder` and `EntityFolder` aggregates, their unique addresses, single affiliation, and operator transfers (initiated by the current operator/folder).  
- **Ubiquitous Language:** CitizenFolder, EntityFolder, Immutable Address, Institutional Address, Operator, Affiliation, Registration, Transfer.  
- **Key Entities & Aggregates:**
  - **CitizenFolder (AR):** `folderId`, `citizenId`, `immutableAddress (VO)`, `currentOperatorId`, `state ∈ {ACTIVE, TRANSFERRING, TRANSFERRED}`, `registrationDate`, `affiliationHistory[Affiliation]`.
  - **EntityFolder (AR):** `entityFolderId`, `companyId/entityId`, `institutionalAddress (VO)`, `currentOperatorId`, `state`, `teamRoles[]?`, `retentionPolicyRef?`, `affiliationHistory[Affiliation]`.
  - **Affiliation (VO):** one active at a time; `validFrom/validTo`, `operatorId`.
  - **ImmutableAddress (VO)** and **InstitutionalAddress (VO):** unique identifiers per folder type.
- **Domain Events:** `CitizenFolderRegistered`, `EntityFolderCreated`, `ImmutableAddressAssigned|Rejected`, `InstitutionalAddressAssigned|Rejected`, `OperatorTransferRequested|Validated|Completed|Failed`, `OperatorAffiliationChanged`.

#### 3.1.2. Document Lifecycle Context
- **Subdomain:** Document Lifecycle (Core)  
- **Responsibility:** Ingest, catalog, version, validate, and serve documents for any owner folder (citizen or entity). Issue time-bound **Retrieval Grants** for authorized consumption; execute storage/archival per policy.  
- **Ubiquitous Language:** Document, DocumentVersion, Temporary/Official, Replacement, Metadata, Integrity, RetrievalGrant, Storage Policy, Certification.  
- **Key Entities & Aggregates:**
  - **Document (AR):** `documentId`, `ownerFolderId (ref to CitizenFolder or EntityFolder)`, `classification/type`, `issuer/endorser`, `dates`, `versions[DocumentVersion]`, `currentOfficialVersionId?`.
  - **DocumentVersion (Entity):** `versionId`, `ordinal`, `status ∈ {TEMPORARY, OFFICIAL, REVOKED}`, `contentRef (VO)`, `integrity (VO)`, `metadata (VO)`, `replacesVersionId?`, `supersededByVersionId?`.
  - **RetrievalGrant (VO):** `documentId/versionId`, `validFrom/validTo`, `singleUse?`, `constraints`, `tokenRef`.
- **Internal Modules:**
  - **SignatureValidation:** PKI verification → trust badge/result; cached per version.
  - **Storage Policy & Quotas:** size/type limits, exemptions for certified docs, per-folder quotas and operator rules.
- **Domain Events:** `DocumentVersionCreated`, `DocumentReplaced`, `DocumentRetrievalGranted`, `DocumentArchived`, `DocumentIntegrityFailed`, `PolicyViolationDetected`, `DocumentRejectedByPolicy`, `SignatureValidated|Failed`.

#### 3.1.3. Authorization & Consent Context
- **Subdomain:** Authorization & Consent (Core)  
- **Responsibility:** PDP evaluates **Policy + Consent** for a `ResourceRef` (Folder/Document/Version/Grant) and actions (`READ_METADATA`, `DOWNLOAD`, `LIST`, etc.), returning **Permit | Deny** with obligations. Maintains **Consent** lifecycle (grant/revoke/expiry).  
- **Ubiquitous Language:** Policy, Consent, Subject, Resource, Purpose, Scope, Constraints, PDP, PEP, Decision, Obligations.  
- **Key Entities & Aggregates:**
  - **Policy (AR):** target resources, rules (policy-as-code), default effect, priorities, obligations.
  - **Consent (AR):** `subjectId` (owner), `granteeId` (entity/operator), `resourceRef`, `actions`, `purpose`, `scope`, `constraints`, `issuedBy/At`, `status`, `evidenceRef`.
  - **DecisionTemplate (VO), ResourceRef (VO).**
- **Domain Events:** `AccessRequestEvaluated`, `ConsentGranted|Revoked|Denied|Expired`.

#### 3.1.4. Inter-Entity Exchange Context (incl. PQRS)
- **Subdomain:** Inter-Entity Exchange (Core)  
- **Responsibility:** Coordinate inbound **Access Requests** (entity→citizen) and outbound **Dispatch** (citizen→entity), always via PDP. If permitted, request Retrieval Grants from **Document Lifecycle** and deliver via **Operator Connectivity** or **email**. Maintain receipts and **case timelines**.  
- **Ubiquitous Language:** Access Request, Purpose/Scope, Package, Dispatch, Delivery Channel, Endpoint, Receipt, SLA/Retry, Case Timeline, PQRS Case, Evidence Request, Evidence Record.  
- **Key Entities & Aggregates:**
  - **AccessRequest (AR):** `requestId`, `requesterId`, `resourceRef`, `actions`, `purpose/scope`, `SLA`, `status`, `decision`, `retrievalGrantRef?`, `auditTrail[]`.
  - **Dispatch (AR):** `dispatchId`, `recipientEntityId`, `package (VO: items/manifest/constraints)`, `channel (VO)`, `status`, `attempts[]`, `receipt?`, `sla`, `correlationId`.
  - **Receipt (VO)`, `DeliveryAttempt (VO)`, `EndpointRef (VO)`.`
  - **PQRSCase (AR – module within Exchange):** `caseId`, `citizenFolderId`, `entityFolderId?` (for integrated companies), `status`, `timeline[]`, `evidenceRequests[]`, `resolution?`.
  - **EvidenceRequest (Entity):** requested `ResourceRefs` + due dates, purpose “PQRS”.
  - **EvidenceRecord (VO):** links to delivered document/version + timestamps and checks.
- **Domain Events:** `EntityAccessRequestSubmitted`, `AccessRequestStatusChanged`, `DispatchStarted|Delivered|Failed`, `ReceiptRecorded`, `PQRSCaseOpened`, `EvidenceRequested|Provided`, `CaseClosed`.
- **Integration Rules:**
  1. Every petition/dispatch → **PDP first**.
  2. If **Permit**, Exchange → **Document Lifecycle** to issue a **Retrieval Grant**.
  3. Exchange chooses channel: **Operator Connectivity** (integrated entity; lands in `EntityFolder`) or **Email** (non-integrated).
  4. Receipts update AccessRequest/PQRS timelines.

### 3.2. Supporting Bounded Contexts

#### 3.2.1. Operator Connectivity Context (Unified)
- **Subdomain:** Operator Connectivity (Supporting)  
- **Responsibility:** Provide a facade for discovery + transfer between operators. Maintain a cache of identifier→operator, an endpoint catalog, perform transfers with retries/acks, and expose health/telemetry.  
- **Ubiquitous Language:** Centralizer, Operator Registry, Discovery, Routing, Endpoint Catalog, Transfer, Payload, Acknowledgment, Retry, Delivery Confirmation.  
- **Key Entities & Aggregates:**
  - **OperatorRegistry (AR):** hashed identifier→operator, freshness (`FRESH|STALE|UNKNOWN`), `TTL`, `evidenceRef`.
  - **EndpointCatalog (AR):** operator endpoints + capabilities (protocols, limits, auth).
  - **CentralizerAdapter (Entity):** external client (auth/normalization/retries).
  - **Transfer (AR):** `transferId`, `direction`, `source/destinationOperator`, `payloadRef`, `channel (VO)`, `status`, `retryCount`, `ack?`, `attempts[DeliveryAttempt]`.
  - **VOs:** `IdentifierRef`, `RoutingDecision`, `EndpointRef`, `PayloadRef`, `Channel`, `DeliveryAttempt`.
- **Domain Events:** `OperatorLookupRequested|Resolved|NotFound`, `EndpointCatalogUpdated`, `CentralizerSyncStarted|Completed|Failed`, `TransferInitiated|Delivered|Failed`, `AcknowledgmentReceived`.

#### 3.2.2. Notification Orchestration Context
- **Responsibility:** Notifications engine (templates, preferences, retries, history) for domain events produced by Folder, Document, Exchange, and PQRS.  
- **Key Entities:** `Notification (AR)`, `Preference`, `Template`.  
- **Domain Events:** `NotificationDispatched|Delivered|Failed`.

#### 3.2.3. Metadata Analytics Context
- **Responsibility:** Build anonymized `MetadataSnapshot` from domain events and serve `AnalyticalQuery` results (no content access).  
- **Key Entities:** `MetadataSnapshot (Read Model)`, `AnalyticalQuery`, `AnonymizationPolicy`.  
- **Domain Events:** `AnalyticalQueryExecuted`, `ReportGenerated`.

**Key behavioral clarifications (aligning diagram ↔ model)**

- **Two folder types:** all content belongs to either a `CitizenFolder` or an `EntityFolder`; deliveries to integrated companies are ingested into the `EntityFolder` of that company’s operator.
- **Single decision point:** **PDP** is mandatory in every path that exposes content; **Document Lifecycle** only serves via **Retrieval Grants**.
- **Connectivity unified:** discovery and transfer live under **Operator Connectivity**; **Exchange/Folders** call its single facade.
- **PQRS = orchestration only:** cases/timelines live in **Exchange**; binaries stay in **Document Lifecycle** under the owning folder.

#### 3.2.4. Identity & Authentication Context
- **Subdomain:** Identity & Authentication (Supporting)  
- **Responsibility:** Handle the technical process of login, signup, and authentication across user types (citizens, operators, entities). Issue and validate JWTs or session tokens. Provide single sign-on integration with external identity providers.  
- **Ubiquitous Language:** Account, Credentials, Token, Session, Role, Identity Provider (IdP), Federation, Verification, MFA.  
- **Key Entities & Aggregates:**
  - **UserAccount (AR):** `userId`, `identityRef`, `credentialsRef`, `status`, `role (Citizen, OperatorStaff, EntityStaff)`, `lastLogin`.
  - **Session (Entity):** `sessionId`, `userId`, `issuedAt`, `expiresAt`, `refreshToken`.
  - **IdentityProviderAdapter (VO):** configuration and mappings for federated login (eID, government SSO).
- **Integration points:**
  - Calls **Folder Management** on first successful signup to create a `CitizenFolder` or `EntityFolder`.
  - Provides authentication/authorization tokens for all API calls in other bounded contexts.
  - Publishes `UserRegistered`, `UserLoggedIn`, `IdentityLinked`, `SessionExpired` events.
- **Domain Events:** `UserRegistered`, `UserLoggedIn`, `SessionStarted`, `SessionExpired`, `IdentityVerified`, `IdentityProviderSyncFailed`.

---

## 4. Visual – Component Interaction (per DDD)
### 4.1. Image
![DDD diagram](https://github.com/user-attachments/assets/7a5a9729-7cd4-4b1e-a5bd-ca4db649fb09)
(Open image in new window and zoom-in to detail all components related)

### 4.2. Mermaid code
```
---
config:
  theme: mc
  layout: elk
---
flowchart TB
 %% === Identity & Authentication (Supporting) ===
 subgraph AUTH["Identity & Authentication (Supporting)"]
    AU_AUTH["Auth Service / SSO (Application)"]
    AU_USR["UserAccount (Aggregate Root)"]
    AU_SES["Session/Token Manager (Entity)"]
    AU_VO_IDP["«VO» IdentityProviderAdapter"]
 end

 %% === Folder Management ===
 subgraph FM["Folder Management"]
        FM_SVC["Folder Service (Aggregate: Folder)"]
        FM_ADDR["Immutable Address Validator"]
        FM_TR["Operator Transfer Orchestrator"]
        FM_VO_AFF["«VO» Affiliation"]
        FM_VO_IMA["«VO» ImmutableAddress"]
  end

 %% === Document Lifecycle ===
 subgraph DL["Document Lifecycle"]
        DL_ING["Document Ingestion"]
        DL_CAT["Document Catalog & Versioning"]
        DL_RET["Retrieval Grant Issuer"]
        DL_STO["Storage Adapter"]
        DL_VO_CREF["«VO» ContentRef"]
        DL_VO_INT["«VO» Integrity"]
        DL_VO_META["«VO» Metadata"]
  end

 %% === Authorization & Consent ===
 subgraph AC["Authorization & Consent"]
        AC_PDP["PDP (Policy Decision Point)"]
        AC_CONS["Consent Registry"]
        AC_POL["Policy Store"]
        AC_VO_RREF["«VO» ResourceRef"]
        AC_VO_DTPL["«VO» DecisionTemplate"]
        AC_VO_SCOPE["«VO» Scope"]
        AC_VO_CONS["«VO» Constraints"]
        AC_VO_OBL["«VO» Obligations"]
  end

 %% === Inter-Entity Exchange ===
 subgraph EX["Inter-Entity Exchange"]
        EX_INB["Access Request Inbox (Aggregate Root)"]
        EX_DISP["Dispatch (Aggregate Root)"]
        EX_REC["Receipt Tracker"]
        EX_VO_PKG["«VO» Package"]
        EX_VO_ITEM["«VO» PackageItem"]
        EX_VO_ATT["«VO» DeliveryAttempt"]
        EX_VO_CH["«VO» Channel"]
  end

 %% === Operator Connectivity (Unified) ===
 subgraph OC["Operator Connectivity (Supporting)"]
        OC_API["Operator Connectivity API (Facade)"]
        OC_REG["Operator Registry Cache (Aggregate Root)"]
        OC_CAT["Endpoint Catalog (Aggregate Root)"]
        OC_ADP["Centralizer Adapter"]
        OC_TR["Transfer (Aggregate Root)"]
        OC_VO_ID["«VO» IdentifierRef"]
        OC_VO_DEC["«VO» RoutingDecision"]
        OC_VO_TTL["«VO» TTL"]
        OC_VO_EPR["«VO» EndpointRef"]
        OC_VO_ATT["«VO» DeliveryAttempt"]
        OC_VO_PAY["«VO» PayloadRef"]
        OC_VO_CH["«VO» Channel"]
  end

 %% === Notifications ===
 subgraph NOTIF["Notification Orchestration (Supporting)"]
        NO_NOTIF["Notification (Aggregate Root)"]
        NO_PREF["Preference (Entity)"]
        NO_TPL["Template (Entity/VO)"]
        extEmail["Email/SMS Gateway (external)"]
  end

 %% === Certification & Storage Policy (as in current diagram) ===
 subgraph CERT["Certification & Signature Validation (Supporting)"]
        CE_VAL["SignatureValidation (Aggregate Root)"]
        CE_CERT["Certificate (Entity/VO)"]
        CE_BADGE["TrustBadge (VO)"]
  end

 subgraph STORP["Storage Policy Enforcement (Supporting)"]
        SP_POL["StoragePolicy (Aggregate Root)"]
        SP_EVAL["Policy Evaluator"]
        SP_QUO["QuotaUsage (Aggregate Root)"]
        SP_VO_RES["«VO» EvaluationResult"]
  end

 %% === PQRS ===
 subgraph PQRS["Premium Services (PQRS) (Supporting)"]
        PR_COMP["Company (Aggregate Root)"]
        PR_CASE["PQRSCase (Aggregate Root)"]
        PR_REQ["EvidenceRequest (Entity)"]
        PR_REC["EvidenceRecord (VO)"]
  end

 %% === Analytics ===
 subgraph ANALYTICS["Metadata Analytics (Supporting)"]
        AN_SNAP["MetadataSnapshot (Read Model)"]
        AN_QRY["AnalyticalQuery (Entity)"]
        AN_ANON["AnonymizationPolicy (VO)"]
  end

 %% --- External actors ---
    extUser["Citizen / Entity Staff / Operator Staff"] --> AU_AUTH
    extCivil["Civil Registry (external)"] --> FM_SVC
    extEntities["External Entities / Companies"] --> EX_INB
    extObj["Object Storage / CDN (infra)"]
    extCentralizer["Centralizer (external)"]
    extIdP["National eID / Gov IdP (external)"]

 %% --- AUTH relationships ---
    AU_AUTH --> AU_USR
    AU_AUTH --> AU_SES
    AU_AUTH <--> AU_VO_IDP
    AU_VO_IDP <--> extIdP

    %% First successful signup -> create citizen folder (domain identity)
    AU_AUTH -- "On first signup: CreateCitizenFolder(citizenId)" --> FM_SVC
    AU_AUTH -- "UserRegistered · UserLoggedIn · SessionStarted/Expired" --> bus(("Domain Events Bus"))

 %% --- FM relationships ---
    FM_ADDR --> FM_SVC
    FM_TR --> FM_SVC
    FM_SVC -- contains --- FM_VO_AFF & FM_VO_IMA
    FM_SVC -- "LookupIdentifier (pre-create)" --> OC_API
    FM_SVC -- "Register/Update Affiliation (post-create)" --> OC_API
    FM_TR  -- "TransferRequest" --> OC_API
    FM_SVC -- FolderRegistered · ImmutableAddressAssigned/Rejected · OperatorTransferRequested/Completed/Failed · OperatorAffiliationChanged --> bus

 %% --- Document Lifecycle internal ---
    DL_ING --> DL_CAT & SP_EVAL & SP_QUO & CE_VAL
    DL_CAT --> DL_RET
    DL_CAT <--> DL_STO
    DL_CAT -- uses in DocumentVersion --- DL_VO_CREF & DL_VO_INT & DL_VO_META
    CE_VAL --> DL_CAT
    DL_STO --- extObj
    DL_CAT -- DocumentVersionCreated · DocumentReplaced · DocumentArchived --> bus
    DL_RET -- DocumentRetrievalGranted --> bus

 %% --- Authorization core wiring ---
    AC_PDP <--> AC_POL & AC_CONS
    AC_POL -- defines --- AC_VO_OBL
    AC_CONS -- contains --- AC_VO_SCOPE & AC_VO_CONS
    AC_PDP -- returns --- AC_VO_DTPL
    AC_PDP -- evaluates over --- AC_VO_RREF
    AC_PDP -- AccessRequestEvaluated (Permit/Deny) · ConsentGranted · ConsentRevoked · ConsentDenied · (optional) ConsentExpired --> bus

 %% --- Inter-Entity Exchange (with PDP + Retrieval Grant) ---
    EX_DISP -- contains --- EX_VO_PKG
    EX_VO_PKG --- EX_VO_ITEM
    EX_DISP -- records --- EX_VO_ATT
    EX_REC -- ReceiptRecorded --> bus

    %% 1) All access requests go through PDP
    EX_INB -- "EvaluateAccessRequest(resource, actions, purpose)" --> AC_PDP
    AC_PDP -- "Decision (Permit/Deny + obligations)" --> EX_INB

    %% 2) If Permit: ask for Retrieval Grant, then dispatch
    EX_INB -- "RequestRetrievalGrant(if Permit)" --> DL_RET
    DL_RET -- "grantRef" --> EX_DISP

    %% 3) Citizen-initiated dispatch also goes through PDP
    EX_DISP -- "PreDispatchCheck(resource/package)" --> AC_PDP

    %% 4) Delivery by channel
    EX_DISP -- "Dispatch via operator (integrated)" --> OC_API
    EX_DISP -- "Dispatch via email (non-integrated)" --> extEntities

    EX_INB -- EntityAccessRequestSubmitted · AccessRequestStatusChanged --> bus
    EX_DISP -- DispatchStarted · DispatchDelivered · DispatchFailed --> bus

 %% --- Operator Connectivity internals ---
    OC_API --> OC_REG & OC_ADP & OC_TR
    OC_ADP <--> extCentralizer
    OC_ADP --> OC_REG
    OC_REG --> OC_CAT
    bus --> OC_REG & AN_SNAP
    OC_REG -- uses key --- OC_VO_ID
    OC_REG -- has --- OC_VO_TTL
    OC_REG -- returns --- OC_VO_DEC
    OC_CAT -- contains --- OC_VO_EPR
    OC_TR  -- records --- OC_VO_ATT
    OC_TR  -- uses --- OC_VO_PAY & OC_VO_CH

    OC_REG -- OperatorLookupRequested · OperatorResolved · OperatorNotFound --> bus
    OC_CAT -- EndpointCatalogUpdated --> bus
    OC_ADP -- CentralizerSyncStarted/Completed/Failed --> bus
    OC_TR  -- TransferInitiated · TransferDelivered · TransferFailed · AcknowledgmentReceived --> bus

 %% --- Notifications ---
    NO_NOTIF -- checks --- NO_PREF
    NO_NOTIF -- uses --- NO_TPL
    NO_TPL --> NO_NOTIF
    NO_NOTIF --- extEmail
    NO_NOTIF -- NotificationDispatched · NotificationDelivered · NotificationFailed --> bus

 %% --- Storage Policy / Certification events ---
    CE_VAL -- uses --- CE_CERT
    CE_VAL -- returns --- CE_BADGE
    CE_VAL -- SignatureValidated · SignatureValidationFailed · CertificationConfirmed --> bus
    SP_EVAL -- uses --- SP_POL
    SP_EVAL -- consults --- SP_QUO
    SP_EVAL -- returns --- SP_VO_RES
    SP_EVAL -- PolicyViolationDetected · DocumentRejectedByPolicy --> bus
    SP_QUO -- QuotaExceeded --> bus

 %% --- PQRS / Analytics ---
    PR_CASE -- contains --- PR_REQ
    PR_CASE -- records --- PR_REC
    PR_COMP -- CompanyRegistered --> bus
    PR_CASE -- PQRSCaseOpened · EvidenceRequested · EvidenceProvided · CaseClosed --> bus
    AN_QRY -- uses --- AN_SNAP
    AN_SNAP -- constrains --- AN_ANON
    AN_QRY -- AnalyticalQueryExecuted --> bus
    AN_SNAP -- ReportGenerated --> bus

 %% --- Styles ---
     FM_VO_AFF:::vo
     FM_VO_IMA:::vo
     DL_VO_CREF:::vo
     DL_VO_INT:::vo
     DL_VO_META:::vo
     AC_VO_RREF:::vo
     AC_VO_DTPL:::vo
     AC_VO_SCOPE:::vo
     AC_VO_CONS:::vo
     AC_VO_OBL:::vo
     EX_VO_PKG:::vo
     EX_VO_ITEM:::vo
     EX_VO_ATT:::vo
     EX_VO_CH:::vo
     OC_VO_ID:::vo
     OC_VO_DEC:::vo
     OC_VO_TTL:::vo
     OC_VO_EPR:::vo
     OC_VO_ATT:::vo
     OC_VO_PAY:::vo
     OC_VO_CH:::vo
     CE_CERT:::vo
     CE_BADGE:::vo
     SP_VO_RES:::vo
     PR_REC:::vo
     AN_ANON:::vo
    classDef vo fill:#fff,stroke:#666,stroke-dasharray: 5 5,color:#333,font-size:12px

```
## 5. Microservices Justification

### 5.1 Identity & Authentication (Auth)
- **Cohesion:** Everything is about *who you are and how you sign in* (login, tokens, SSO, MFA). These pieces always change together.
- **Rate of change:** Security controls and policies evolve frequently; if Auth were merged with Folder or Docs, every login change would force rebuilds and full regression testing across the rest.
- **Scaling:** Sign-in traffic has its own peaks; split out, Auth can scale independently without overprovisioning Folder/Docs.
- **Isolation:** If Auth fails, users can’t start new sessions, but existing folder/document operations don’t crash.
- **Evolution:** Adding a new IdP/MFA pathway doesn’t touch folder rules or document handling.

### 5.2 Folder (ownership and affiliation)
- **Cohesion:** Defines the owner, current operator, and transfers of a folder—everything revolves around *who operates which folder*.
- **Rate of change:** Administrative/business rules change for operational reasons, not security; if coupled to Auth, every ops tweak would drag authentication along.
- **Scaling:** Registrations/transfers can spike (campaigns, onboarding); split boundaries let this scale when needed without inflating login capacity.
- **Isolation:** A failure while transferring ownership must not take down access or local document reads.
- **Evolution:** New transfer/audit flows shouldn’t impact Auth or Docs.

### 5.3 Documents (ingestion, validation, versions, storage)
- **Cohesion:** Entire *document life*: ingest, validate, version, store—these parts change together.
- **Rate of change:** Validation/retention policies evolve with regulation; if fused with Auth/Folder, any document policy change would force redeploys of access or admin surfaces.
- **Scaling:** Heavy I/O and storage demands are unique; separation lets us optimize storage/throughput without overprovisioning other services.
- **Isolation:** A validation failure doesn’t break login or folder administration.
- **Evolution:** Adding validators or policies doesn’t ripple into other services.

### 5.4 Authorization & Consent (allow/deny decisions)
- **Cohesion:** Unifies *access rules + consents*; everything here is about evaluating permissions.
- **Rate of change:** Compliance/privacy rules change often; if bundled with Docs, a rule tweak would force touching storage paths.
- **Scaling:** Many short, read-heavy checks per second; split out, PDP can cache/scale without dragging storage.
- **Isolation:** An outage limits authorizations but doesn’t corrupt data or halt unrelated processes.
- **Evolution:** New rule types/purposes don’t affect ingestion or messaging.

### 5.5 Exchange (inter-entity flows / cases / PQRS)
- **Cohesion:** Orchestrates sends, receipts, states, retries—pure *exchange flow*.
- **Rate of change:** Operational processes evolve by business needs; if mixed with Docs, every flow tweak would hit storage concerns.
- **Scaling:** Queue/case volume has its own profile; dedicated workers scale without oversizing Auth or PDP.
- **Isolation:** A stuck queue shouldn’t block sign-ins or reading local documents.
- **Evolution:** New exchange types shouldn’t require rewriting Docs or PDP.

### 5.6 Connectivity (inter-operator discovery and transport)
- **Cohesion:** Focused on *finding the other side and moving data reliably* (retries, timeouts). These concerns change together.
- **Rate of change:** Protocols/endpoints/SLAs shift with infrastructure; if joined to Exchange, each network tweak would risk breaking orchestration.
- **Scaling:** Needs network throughput; separated, we tune connections without impacting business logic.
- **Isolation:** Link failures trigger circuit-breaking without taking down Authorization or Documents.
- **Evolution:** Adding a new protocol doesn’t touch case/exchange processes.

### 5.7 Notifications (email/SMS/in-app)
- **Cohesion:** Everything is *prepare and send messages* (templates, preferences, deliveries); changes arrive in bundles.
- **Rate of change:** Content/channels evolve frequently; if embedded in Exchange or Docs, a new template would force business redeploys.
- **Scaling:** Subject to spikes (campaigns, alerts); separate queues scale without taxing the core.
- **Isolation:** If SMS/email fails, the domain still runs; only delivery is deferred.
- **Evolution:** Adding WhatsApp/push doesn’t impact Authorization or Documents.

### 5.8 Analytics (reports and offline reads)
- **Cohesion:** Builds views/indicators from events—focused on *read and analyze*, not operate.
- **Rate of change:** Metrics/dashboards evolve with analytical needs; if tied to online paths, each report change would touch the critical path.
- **Scaling:** Batch/heavy queries have their own load; isolation prevents contention with transactional traffic.
- **Isolation:** If a batch job fails, operations continue; you only miss a point-in-time report.
- **Evolution:** New KPIs/exports don’t affect authentication or operational flows.

