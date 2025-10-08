# 1. Functional Requirements
Here you can see a summary of all functional requirements, if you want to detail them, open the [backlog](https://github.com/users/kristianrpo/projects/7).
| ID | User Story Name | Summary / Functional Description |
|----|------------------|----------------------------------|
| **FR-01** | Citizen Sign-Up and Identity Verification | Allows a citizen to register with a chosen operator and have their identity verified through the Civil Registry, creating their official Citizen Folder. |
| **FR-02** | Single Affiliation and Operator Transfer | Ensures each citizen belongs to only one operator at a time and can transfer their folder and documents to another operator when needed. |
| **FR-03** | Immutable Folder Email / Account | Assigns a unique, permanent folder email address to each citizen that remains unchanged across operators for document delivery and notifications. |
| **FR-04** | Store Documents in the Citizen’s Folder | Enables citizens to permanently store documents in their folder with integrity checks, access controls, and full audit trails. |
| **FR-05** | List, Search, and Download Documents with Metadata | Allows citizens to browse, filter, and download documents with their metadata for easy access and traceability. |
| **FR-06** | Enforce Size Policy for Certified vs. Non-Certified Documents | Lets operators enforce configurable storage limits on non-certified documents while exempting certified ones. |
| **FR-07** | Persist Mandatory Metadata on Ingest | Ensures every ingested document includes required metadata such as type, issuer, and issue/received dates. |
| **FR-08** | Validate Signatures and Mark Certification Status | Validates digital signatures on documents and marks them as certified or non-certified accordingly. |
| **FR-09** | Replace Temporary Document with Official Certified Version | Allows a citizen to replace a temporary document with its certified version while preserving version history. |
| **FR-10** | Discover Citizen’s Operator via Centralizer | Enables operators to query the Central Registry to identify which operator manages a citizen’s folder. |
| **FR-11** | Send Signed Document + Metadata to Another Operator | Allows operators to send signed documents and metadata directly to another operator for delivery to the citizen’s folder. |
| **FR-12** | Receive and Store Incoming Operator-to-Operator Transfer | Allows operators to receive, validate, and store documents transferred from another operator into the citizen’s folder. |
| **FR-13** | Notify Citizen of Events in the Folder | Sends notifications to citizens for important folder events (new documents, petitions, replacements, etc.) through multiple channels. |
| **FR-14** | Create and Send a Package to an Entity with Operator | Enables citizens to assemble and send a package of documents to an entity that has an operator (operator-to-operator delivery). |
| **FR-15** | Send a Package to an Entity without Operator (Email) | Allows citizens to send document packages to non-integrated entities through email while maintaining auditability. |
| **FR-16** | Entity Creates a Documents Request (Petition) to a Citizen | Enables entities to create petitions requesting specific documents from citizens for processes or verifications. |
| **FR-17** | Citizen Authorizes or Denies a Petition | Gives citizens the ability to authorize or reject document requests in petitions, maintaining full control of data sharing. |
| **FR-18** | Provide Temporary (Non-Certified) Document | Allows citizens to upload temporary, non-certified documents to proceed with processes while awaiting official versions. |
| **FR-19** | Track Petition Status (Citizen and Entity Views) | Lets citizens and entities track the progress and current state (pending, partial, fulfilled, denied) of each petition. |
| **FR-20** | Document Access and Permission Management | Allows citizens to configure and manage who can view, download, or request their stored documents. |
| **FR-21** | Citizen Requests Official Documents from Entities | Enables citizens to formally request new official or certified documents from issuing entities through their operator. |
| **FR-22** | Company Uses Premium Service to Manage PQRS Cases | Allows companies subscribed to Premium services to open and manage PQRS cases linked to citizen folders. |
| **FR-23** | Register Company for Premium PQRS Service | Enables verified companies to register for the Premium PQRS service and gain access to case management features. |
| **FR-24** | Email-Based Document Ingestion | Allows citizens to receive and automatically store documents sent to their immutable folder email address. |
| **FR-25** | Metadata Queries and Analysis | Allows authorized analysts to perform metadata queries and analytics without accessing document content. |
| **FR-26** | Authentication and Secure Access | Enables users to register and log in through the platform or external IdP (SSO/eID), ensuring verified identity, session control, and secure access to their folders. |

# 2. Non-Functional Requirements
Below is a summary of all **Non-Functional Requirements (NFRs)** — quality and operational expectations that guide architecture, scalability, performance, and reliability.

| ID | Title | Summary / Quality Description |
|----|--------|--------------------------------|
| **NFR-01** | Capacity Model & Usage Hypotheses | Defines expected user load and usage patterns. Compares planned vs. actual usage through dashboards and quarterly reviews. Enables scaling guides when growth exceeds 3× sustained traffic. |
| **NFR-02** | Availability 99.99% (Auth/OIDC, PKI, Discovery, Certified Downloads) | Ensures Tier-0 services (login, signatures, discovery, certified downloads) remain almost always up. Includes regional health checks, no-downtime deploys, and isolation from lower tiers. |
| **NFR-03** | Continuity (RTO ≤ 30 min, RPO ≤ 5 min; Certified Docs Durability 11×9) | Guarantees disaster recovery and data durability. Metadata and certified documents have separate recovery paths; zero loss for certified data. |
| **NFR-04** | Authentication Latency p95 ≤ 300 ms / p99 ≤ 600 ms | Sets strict latency targets for authentication endpoints. Requires load tests, tracing, and caching of slow external validations. |
| **NFR-05** | Download ≤ 2 s p95 (≤10 MB); Streaming for >10 MB | Delivers small files within 2 s p95; larger ones via streaming/chunked transfer. Enforces separation between metadata and binary serving. |
| **NFR-06** | Unlimited Retention (Certified Docs); Quota for Non-Certified | Keeps certified documents forever with WORM storage. Applies per-user quotas and alerts for non-certified ones, with streaming for large transfers. |
| **NFR-07** | Granularity Policy (Cohesion / Volatility) | Guides when to split or merge services. Decisions recorded in ADRs; review based on change rate (≥3× in 3 months) or SLA differences. |
| **NFR-08** | Operator → Operator Transfer p95 ≤ 10 s (25 MB), Idempotent | Transfers up to 25 MB must complete in ≤ 10 s p95 with retries and deduplication. Uses dead-letter queue and alerts for failed messages. |

# 3.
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
