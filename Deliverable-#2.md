# 1. Use Cases

## 1.1. UML Diagram
![diagrama use cases (3)](https://github.com/user-attachments/assets/f5b4af8c-ffe5-4c9d-9c3a-71c7e3aef246)

## 1.2. Use Case Specification

### 1.2.1. UC-01 — Citizen registration in Carpeta Ciudadana

#### 1.2.1.1. Use Case Specification

| **Field** | **Description** |
|------------|----------------|
| **Name** | Citizen registration in Carpeta Ciudadana |
| **Identifier** | UC-01 |
| **Actors** | **Primary:** Citizen (User) <br> **Secondary/external:** Central Registry MinTIC (verification and global uniqueness) |
| **Purpose / Objective** | Create the citizen’s account in the Operator, ensuring national uniqueness through query/registration in the Central Registry. |
| **Trigger** | The citizen clicks “Register” from the landing or the navbar (CTA). |

---

#### 1.2.1.2. Preconditions
1. The citizen **must not be registered** with any operator (validation with Central Registry).  
2. The Operator’s portal is available along with the authentication services.

#### 1.2.1.3. Postconditions
- **Success:**
  - Account created in the Operator.  
  - Citizen identification registered in the Central Registry (prevents duplicates).  
  - Redirect to the **Login** page.  
- **Failure:**
  - The account is not created; the reason is reported and auditing is recorded (service outages or validation failures).

---

#### 1.2.1.4. Main Flow (Success)
1. The citizen goes to the Operator’s **landing**.  
2. Clicks **“Register”** (CTA/navbar).  
3. The system displays the **form** (required fields).  
4. The citizen fills in the fields and **accepts** the registration.  
5. The system validates **format/completeness** (password, email).  
6. The system queries the **Central Registry** to verify **uniqueness** by identification.  
7. If the identity is **unique**, the system **creates the account** in the Operator and **registers** the citizen in the Central Registry.  
8. The system shows **“Account successfully created”** and **redirects to Login**.  

---

#### 1.2.1.5. Alternate Flows / Exceptions
- **A1 — User already registered with another operator:**  
  Central Registry indicates that the identification already exists → Deny local creation and display a message.

- **A2 — Password shorter than 8 characters:**  
  The password does not meet the policy → show inline validation and do not continue until corrected.

- **A3 — Central Registry down / unavailable:**  
  Timeout or error when querying → brief retry; if it persists, stop registration and show a message.

---

#### 1.2.1.6. Business Rules
- **BR-01:** National uniqueness by identification managed by the Central Registry.  
- **BR-02:** Password ≥ 8 characters (may include complexity requirements).  
- **BR-03:** Mandatory acceptance of Terms and Data Policy.

---

#### 1.2.1.7. Non-Functional Requirements (NFR)
- **Security:** Passwords with secure hashing.  
- **Availability:** Degradation handling if Central Registry is down.  
- **Usability:** Inline validations and clear messages for common errors.  

---

#### 1.2.1.8. Data / Fields
- **Input:** ID type/number, first/last names, email, password, acceptance of terms.  
- **Integrations:**  
  - *Central Registry:* uniqueness check and registration flagging.  
- **Output:** sign-up confirmation and redirect to **Login**.

### 1.2.2. UC-02 — User authentication on the platform

#### 1.2.2.1. Use Case Specification

| **Field** | **Description** |
|---|---|
| **Name** | User Authentication (Login) |
| **Identifier** | UC-02 |
| **Actors** | **Primary:** Citizen (User) |
| **Purpose / Objective** | Allow the citizen to log in to access their profile and features (document management, etc.). |
| **Trigger** | The citizen clicks **“Log in / Login”** on the portal, enters their credentials, and confirms. |

---

#### 1.2.2.2. Preconditions
1. The citizen **is already registered** and their account is **active**.  
2. The platform and the authentication service are available.

#### 1.2.2.3. Postconditions
- **Success:**
  - The system **validates credentials** and issues a **JWT** (and refresh token).  
  - A **user session** is created and access to profile/features is enabled.
- **Failure:**
  - Login does not start; the reason is reported (invalid credentials, blocked account, etc.) and auditing is recorded.

---

#### 1.2.2.4. Main Flow (Success)
1) The citizen navigates to the **portal** and selects **“Log in”**.  
2) The system presents the **login** form.  
3) The citizen **enters email and password** and confirms.  
4) The system **validates** minimum format and user existence.  
5) The system **verifies the password** against secure storage (hash).  
6) If correct, the system **issues a JWT** (and refresh token) and **creates the session**.  
7) The system **redirects** to the home page with access to features.

---

#### 1.2.2.5. Alternate Flows / Exceptions
- **A1 — Invalid credentials:**  
  After verification, the system rejects the login and shows **“incorrect username and/or password”**. **Increment failed-attempt counter**.

- **A2 — Account locked / too many attempts:**  
  If *N* attempts are exceeded (e.g., 5), **temporarily lock** the account and display a message with next steps (wait X min, recover password).

- **A3 — Service unavailable:**  
  If the authentication/JWT service fails, inform unavailability

---

#### 1.2.2.6. Business Rules
- **BR-01:** Passwords are stored with **secure hashing**.  
- **BR-02:** **Temporary lock** after *N* failed attempts (configurable).  
- **BR-03:** **JWT** with defined **expiration** and associated **role**.  
- **BR-04:** Session policy (maximum inactivity; renewal via refresh token).

---

#### 1.2.2.7. Non-Functional Requirements (NFR)
- **Availability:** Degradation handling in case of authentication service outages.  
- **Usability:** Clear messages; “I forgot my password” option.

---

#### 1.2.2.8. Data / Fields
- **Input:** email, password.  
- **Processing:** user validation, password verification (hash), JWT issuance (minimum claims).  
- **Output:** login confirmation, **JWT** (and refresh token), **redirect to home page*.



### 1.2.3. UC-03 — Upload documents

#### 1.2.3.1. Use Case Specification

| **Field** | **Description** |
|---|---|
| **Name** | Upload documents |
| **Identifier** | UC-03 |
| **Actors** | **Primary:** Citizen (User) |
| **Purpose / Objective** | Allow the citizen to upload a document to their Folder, storing the binary and metadata (including integrity hash), with size and type validation. |
| **Trigger** | The citizen, from the documents panel, selects **“Upload document”**. |

---

#### 1.2.3.2. Preconditions
1. The citizen **is authenticated** (UC-02).  
2. The platform and the document storage are available.

#### 1.2.3.3. Postconditions
- **Success:**
  - The document is stored (binary) and **metadata** are recorded: title/name, size, MIME type, **hash** (e.g., SHA-256), date/time, status.
  - The document appears in the citizen’s **document list**.
- **Failure:**
  - The document is not stored; the cause is reported (disallowed type/size, network/server error) and auditing is recorded.

---

#### 1.2.3.4. Main Flow (Success)
1) The citizen opens the **documents panel** and clicks **“Upload document”**.  
2) The system displays the **selector** to choose a file.  
3) The citizen selects a valid file (e.g., `application/pdf`) and confirms.  
4) The system **validates type and size** (≤ configured **MB limit**).  
5) The system processes the file’s **pre-upload**.  
6) The system calculates the document’s **hash** and prepares **metadata**.  
7) The citizen **confirms the final upload**.  
8) The system **stores** the binary and persists the **metadata** (including hash).  
9) The system shows **“Document successfully uploaded”** and updates the **list** with the new document.

---

#### 1.2.3.5. Alternate Flows / Exceptions
- **A1 — File type not allowed:**  
  In step 4, if the type is not on the list (e.g., only `application/pdf`), **reject** and show the format policy.

- **A2 — Size exceeds the maximum:**  
  In step 4, if the size exceeds the **MB limit**, **reject** and show the maximum allowed.

- **A3 — User cancels pre-upload:**  
  In step 5, if the user cancels, **discard** and return to the list without permanent changes.

---

#### 1.2.3.6. Business Rules
- **BR-01:** **Allowed types**: at least `application/pdf` (expandable by policy).  
- **BR-02:** **Maximum file size** in **MB** (configurable).  
- **BR-03:** Calculation and storage of **hash** (e.g., **SHA-256**) for integrity.  
- **BR-04:** The document is associated **only** with the authenticated citizen.

---

#### 1.2.3.7. Non-Functional Requirements (NFR)
- **Security:** Upload under **TLS**; per-user access control; secure hash; file name sanitization.  
- **Performance:** Validation/confirmation with acceptable latency; handling large files with progress feedback.  
- **Availability:** Retries and clear messages for transient failures.  
- **Usability:** Visible and accessible **pre-upload**, **confirm**, and **delete** states.

---

#### 1.2.3.8. Data / Fields
- **Input:** file (binary).  
- **Metadata:** file name, size, **MIME type**, **hash (SHA-256)**, date/time, status (pre-uploaded, uploaded).  
- **Output:** upload confirmation, document in the citizen’s **list**.


### 1.2.4. UC-04 — Delete documents

#### 1.2.4.1. Use Case Specification

| **Field** | **Description** |
|---|---|
| **Name** | Delete documents |
| **Identifier** | UC-04 |
| **Actors** | **Primary:** Citizen (User) |
| **Purpose / Objective** | Allow the citizen to delete one or more documents from their Folder and reflect the deletion in the document list. |
| **Trigger** | The citizen, from the documents panel/list, chooses **Delete** on a document or selects **Multiple** and uses **“Delete selected”**. |

---

#### 1.2.4.2. Preconditions
1. The citizen **is authenticated** (UC-02).  
2. There are **documents** in the citizen’s folder.

#### 1.2.4.3. Postconditions
- **Success:**
  - The selected document(s) are **deleted** (binary and metadata) and **no longer appear** in the list.
- **Failure:**
  - Nothing is deleted; the reason is reported (user cancellation, server error, non-existent document) and auditing is recorded.

---

#### 1.2.4.4. Main Flow (Success)
**A) Individual deletion**  
1) The citizen clicks **Delete** on a document in the list.  
2) The system shows a **confirmation dialog** (document name).  
3) The citizen **confirms** the deletion.  
4) The system **deletes** the binary and its associated **metadata**.  
5) The system **updates** the list and shows **“Document deleted”**.

**B) Multiple deletion**  
1) The citizen clicks delete all documents.  
2) The system shows a **confirmation dialog** (quantity to delete).  
3) The citizen **confirms**.  
4) The system deletes **all** selected documents (binary + metadata).  
5) The system **updates** the list and shows **“Documents deleted”**.

---

#### 1.2.4.5. Alternate Flows / Exceptions
- **A1 — User cancellation:**  
  In the confirmation steps, if the user **cancels**, nothing is deleted and the list is preserved.
- **A2 — Non-existent or already deleted document:**  
  If the document is not found during processing, **skip** that item, record the incident and continue (in multiple) or inform (in individual).
- **A3 — Server/storage error:**  
  If deletion fails (binary or metadata), **stop** the corresponding operation, inform the user, and record the event (allow retry).
- **A4 — Lack of permissions (ownership):**  
  If the document does not belong to the citizen, **deny** and record auditing.

---

#### 1.2.4.6. Business Rules
- **BR-01:** Only **documents of the authenticated citizen** can be deleted.  
- **BR-02:** Deletion applies to **binary** and **metadata** (title, type, hash, etc.).  
- **BR-03:** Explicit confirmation before deleting (individual or multiple).  
- **BR-04 (optional):** **Soft delete** vs **hard delete** policy (if regulation applies, keep in trash for X days).

---

#### 1.2.4.7. Non-Functional Requirements (NFR)
- **Security:** **Ownership** verification and access control; operations under **TLS**; deletion auditing.  
- **Performance:** Multiple deletion with efficient processing and progress feedback (if applicable).  
- **Availability:** Robust error handling and clear messages; idempotent operation where possible.  
- **Usability:** Clear confirmation dialog; visible loading/success/error states.

---

#### 1.2.4.8. Data / Fields
- **Input:** identifiers of document(s) to delete (one or several).  
- **Processing:** ownership validation, deletion of **binary** and **metadata**, auditing.  
- **Output:** confirmation message and **updated document list**.

### 1.2.5. UC-05 — View documents

#### 1.2.5.1. Use Case Specification

| **Field** | **Description** |
|---|---|
| **Name** | View documents |
| **Identifier** | UC-05 |
| **Actors** | **Primary:** Citizen (User) |
| **Purpose / Objective** | Allow the citizen to view the **document list** they have uploaded, with its **metadata** (name, size, type, authentication status) and available actions (delete, details). |
| **Trigger** | The citizen, from the documents panel, navigates to **“My documents”** or enters the documents module after authentication. |

---

#### 1.2.5.2. Preconditions
1. The citizen **is authenticated** (UC-02).  
2. There are **documents** previously uploaded **or** the system must handle the empty list case gracefully.

#### 1.2.5.3. Postconditions
- **Success:**  
  - The citizen’s **document list** is displayed with its **metadata** and available actions.  
- **Failure:**  
  - The list is not displayed; the reason is reported (server/query error) and auditing is recorded.

---

#### 1.2.5.4. Main Flow (Success)
1) The citizen accesses the **documents panel**.  
2) The system **queries** the citizen’s documents and their **metadata**.  
3) The system displays the **list/tables** with:  
   - **Document name**  
   - **Size (MB/KB)**  
   - **MIME type** (e.g., `application/pdf`)  
   - **Status**: *Authenticated* / *Not authenticated*  
   - **Actions**: **Delete**, **View details**  
4) The citizen views the list and can **interact** with the available actions (without executing them yet).

---

#### 1.2.5.5. Alternate Flows / Exceptions
- **A1 — Empty list:**  
  No documents → display **informational message** and **“Upload document” CTA**.
- **A2 — Pagination:**  
  The citizen uses pagination; the system updates the list.
- **A3 — Error when querying documents:**  
  API/DB failure → show error message, record event, and provide a **retry** option.
- **A4 — Ownership inconsistencies:**  
  If a document is detected that **does not belong** to the citizen, do not display it and record auditing.

---

#### 1.2.5.6. Business Rules
- **BR-01:** Display **only** documents of the authenticated citizen.  
- **BR-02:** Document **statuses** (e.g., *Authenticated* / *Not authenticated*) are obtained from the system metadata.  
- **BR-03:** Pagination must be handled when there are more than *N* records.  
- **BR-04:** **Delete** and **View details** actions must be available only for own documents.

---

#### 1.2.5.7. Non-Functional Requirements (NFR)
- **Security:** Verification of document ownership; active session.  
- **Performance:** Document query must have latency < 2s under normal conditions.  
- **Usability:** Clear interface with table or cards; friendly messages for empty list or errors.

---

#### 1.2.5.8. Data / Fields
- **Input:** None explicit (only active user session).  
- **Processing:** Query citizen’s documents and load associated metadata.  
- **Output:** List with metadata for each document: name, type, size, status, date, and available actions.



### 1.2.6. UC-06 — View document details

#### 1.2.6.1. Use Case Specification

| **Field** | **Description** |
|---|---|
| **Name** | View document details |
| **Identifier** | UC-06 |
| **Actors** | **Primary:** Citizen (User)  |
| **Purpose / Objective** | Allow the citizen to view the **details** of their own document: complete metadata and **preview** via **temporary pre-signed URL**; also, offer actions such as **Delete** and **Authenticate document**. |
| **Trigger** | The citizen selects a document from **“View documents (list)”** or accesses the details via a system link. |

---

#### 1.2.6.2. Preconditions
1. The citizen **is authenticated** (UC-02).  
2. The **document exists** and **belongs** to the citizen.  
3. The document is of a **supported type** for preview.

#### 1.2.6.3. Postconditions
- **Success:**  
  - **Metadata** and **preview** are displayed (via pre-signed URL with limited expiration).  
- **Failure:**  
  - The reason is reported (does not exist, no permissions, error generating URL, etc.) and auditing is recorded.

---

#### 1.2.6.4. Main Flow (Success)
1) The citizen selects a **document** from the list.  
2) The system **validates ownership and permissions** on the document.  
3) The system **retrieves metadata** (name, MIME type, size, hash, authentication status, date).  
4) The system **generates a temporary pre-signed URL** for preview (configurable expiration time).  
5) The system displays the **details**: metadata + **viewer/preview** using the pre-signed URL.  
6) The system offers **actions**: **Delete** and **Authenticate document** (the latter triggers UC-07).

---

#### 1.2.6.5. Alternate Flows / Exceptions
- **A1 — Document not found or does not belong:**  
  Deny access, display message, and record auditing.  
- **A2 — Type not supported for preview:**  
  Display metadata; do not load embedded viewer.  
- **A3 — User not authenticated (expired session):**  
  Redirect to **Authenticate (UC-02)** and, upon return, resume the details.  
- **A4 — Server/storage error:**  
  Display message, record event, and offer to retry.

---

#### 1.2.6.6. Business Rules
- **BR-01:** The **pre-signed URL** must have a **short expiration** (e.g., 5–15 min) and be **single-use/limited in scope**.  
- **BR-02:** Only **own** documents of the authenticated citizen are displayed.  
- **BR-03:** The **authentication status** (Authenticated / Not authenticated) comes from the document’s metadata.  
- **BR-04:** The **Authenticate document** action is managed through **UC-07**, integrating with the **Authentication Entity**.

---

#### 1.2.6.7. Non-Functional Requirements (NFR)
- **Security:** Access control by owner; pre-signed URLs with expiration and minimal permissions; end-to-end TLS.  
- **Performance:** URL generation and metadata loading with acceptable latency (< 1–2 s p95).  
- **Availability:** Controlled retries when generating URL; multi-region cache/buckets (if applicable).  
- **Usability:** Clear viewer with visible actions (Delete, Authenticate); handle unsupported types with fallback to download.

---

#### 1.2.6.8. Data / Fields
- **Input:** selected document identifier.  
- **Processing:** ownership validation, metadata query, pre-signed URL generation, viewer render.  
- **Output:** details screen with metadata and preview; available actions (**Delete**, **Authenticate**).


### 1.2.7. UC-07 — Authenticate Document

#### 1.2.7.1. Use Case Specification

| **Field** | **Description** |
|---|---|
| **Name** | Authenticate Document |
| **Identifier** | UC-07 |
| **Actors** | **Primary:** Citizen (User) <br> **Secondary:** Authentication Entity (external service) |
| **Purpose / Objective** | Allow the citizen to **authenticate** a document by sending it to the **Authentication Entity** for validation. The system manages the document states: *Not authenticated → Authenticating → Authenticated*. |
| **Trigger** | The citizen, from the document details (UC-06), clicks the **“Authenticate”** button. |

---

#### 1.2.7.2. Preconditions
1. The citizen **is authenticated** (UC-02).  
2. The citizen is on the **document details (UC-06)**.  
3. The document is in **Not authenticated** status.  

#### 1.2.7.3. Postconditions
- **Success:**  
  - The document changes its status to **Authenticated**.  
  - The record is updated with **verified hash** and **authentication date**.  
- **Failure:**  
  - The document remains in its previous status and the reason for failure is reported (network error, validation, or Entity response).  

---

#### 1.2.7.4. Main Flow (Success)
1) The citizen clicks the **“Authenticate”** button in the document details.  
2) The system **verifies** that the document is not already authenticated.  
3) The system temporarily changes its status to **“Authenticating”** and **sends a request** to the **Authentication Entity** with the required data.
4) The **Authentication Entity** processes the request and responds with **success or failure**.  
5) If authentication is successful, the system changes the document status to **“Authenticated”** and updates its metadata.  
6) The system **refreshes the view** of the document details showing:  
   - Status: *Authenticated* (green color)  
   - **“Authenticate”** button disabled  

---

#### 1.2.7.5. Alternate Flows / Exceptions
- **A1 — Document already authenticated:**  
  The system does not allow re-authentication; shows message “Document already authenticated”.  
- **A2 — Failure sending to the Entity:**  
  Network error or service down → the sending is retried for a determined time.  
- **A3 — Negative response from the Entity:**  
  Authentication rejected → status “Not authenticated”, event recorded with reason.  
- **A4 — Timeout:**  
  If no response is received within the time limit, it is marked as unsuccessful. 
- **A5 — User not authenticated:**  
  If the session expires, redirect to **UC-02** before retrying.  

---

#### 1.2.7.6. Business Rules
- **BR-01:** An authenticated document **cannot be authenticated again**.  
- **BR-02:** The *Authenticating* status must be visually reflected and block simultaneous actions.  

---

#### 1.2.7.7. Non-Functional Requirements (NFR)
- **Availability:** Retry mechanism for temporary authentication service failures.  
- **Performance:** Total process time must be < 10 s on average.  
- **Usability:** Clear visual feedback of statuses; button disabled after successful authentication.  

---

#### 1.2.7.8. Data / Fields
- **Input:** Document identifier, hash, metadata.  
- **Processing:** Status validation, sending to Authentication Entity, response handling.  
- **Output:** Updated document (status and metadata) and visual update of the details. 

# 2. Component Diagrams  
## 2.1 Logical Component Diagram  

The logical component diagram represents the **functional architecture** of the *Carpeta Ciudadana* system.  
It illustrates the **main business components**, their **responsibilities**, and the **interactions** between them — independently of the technologies used to implement them.

This view focuses on **what the system does**, not how it is deployed.  
It identifies the logical layers and components that define the core functionality of the solution, including:

- **Web UI** and **API Gateway**, which expose public APIs to citizens and route incoming requests.  
- **Business Services**, such as:
  - *Authentication & Identity*: manages user registration, login, token refresh, and identity validation.  
  - *Documents Management*: handles upload, view, detail, delete, and authentication of documents.  
  - *External Connectivity*: orchestrates communication with external entities for document validation and registry verification.  
- **Repositories**, which manage logical store authentication data, document metadata, object files, connectivity state, and message idempotency records (repository pattern with the implementation).  
- **Event Bus**, which enables asynchronous communication between components using events (publish/subscribe model).  
- **External Services**, such as the *Authentication Entity Service* and the *Central Registry Service*, that provide government-level validation and registry operations.

This logical view emphasizes **dependencies, data flow, and collaboration** among the main subsystems, providing a high-level understanding of the software structure before mapping it to specific technologies or deployments.

![diagrama de componentes logico (1)](https://github.com/user-attachments/assets/a27c580e-1e5b-4139-b353-d9ff9426e5e1)




## 2.2 Technical Component Diagram

The **Technical Component Diagram** illustrates the technological implementation and physical structure of the *Citizen Folder* platform.  
It focuses on how the logical components are realized through specific technologies, databases, and communication protocols.

This view shows elements that support the logical componentes in production: microservices, integrations, data stores, and monitoring tools.  
The architecture follows a **microservices-based** and **event-driven** model, where services communicate via **REST APIs** and **RabbitMQ** for asynchronous messaging.

At the top, the **Web UI** (Next.js + TypeScript + TailwindCSS) interacts through the **AWS API Gateway**, which routes traffic securely to backend services.  
The core business services — **Authentication & Identity** and **Documents Management** — are both implemented in **Go using the Gin framework**, exposing REST endpoints for user management and document operations.  
These services use a mix of **PostgreSQL**, **Redis**, **DynamoDB**, and **MinIO/S3** for persistence, combining relational, NoSQL, and object storage approaches.

An **External Connectivity Service** (TypeScript + Bun + Elysia) handles integrations with external registries and authentication entities.  
All services emit and consume domain events through **RabbitMQ**, ensuring loose coupling and scalability.

For observability, **Prometheus** collects metrics from all services, **Grafana** visualizes them, and **Alertmanager** handles automated alerts.  
This setup provides a full monitoring and health-tracking pipeline across all components.

![COMPONENTES TECNICOS](https://github.com/user-attachments/assets/ac5be63e-9a94-4602-b42e-4d9f43cad302)



# 3. Sequence diagrams

## 3.1 UC-01 Citizen Registration

This use case describes how a new citizen creates an account in the Operator’s portal while ensuring national uniqueness through the Central Registry (MinTIC). After the user submits the registration form, the system validates data, checks uniqueness with the Central Registry, registers the citizen centrally, and provisions credentials with the Identity/Auth service. On success, the user receives a confirmation and is redirected to Login; on failure (e.g., duplicates or service outage), the system explains the reason and records the event.


<img width="1075" height="847" alt="UC-01_Citizen_Registration(sequence_diagram)" src="https://github.com/user-attachments/assets/acfc7a6f-2909-41c3-a862-a222c09a9035" />

## 3.2 UC-02 — User Authentication (Login)

This use case describes how a registered citizen logs into the Carpeta Ciudadana platform to access their personal folder and services. The user enters their email and password, and the system validates the credentials against securely stored data. If successful, a JWT token (and refresh token) is issued to create an authenticated session, granting access to the user’s dashboard. In case of invalid credentials or excessive failed attempts, the system blocks login temporarily and displays a clear error message.

<img width="805" height="554" alt="UC-02_User_Auth(sequence_diagram)" src="https://github.com/user-attachments/assets/fca77d0a-07ca-435c-9c01-89b17302cfa4" />


## 3.3 UC-07 Authenticate Document

This use case describes how a citizen authenticates a document through the Authentication Entity, an external government service. When the user initiates the authentication process from the document details view, the system verifies that the document is eligible, updates its status to Authenticating, and sends the metadata and hash to the external entity. The entity validates the document’s integrity and returns a result. On success, the document’s status becomes Authenticated with an updated timestamp; on failure, the system reports the reason and logs the event for auditing.

<img width="1165" height="979" alt="UC-07_Authenticate_Document(sequence_diagram)" src="https://github.com/user-attachments/assets/b3131ac8-2890-46e7-9b45-1c70668ce6d0" />

---Perfect, Miguel. Based on all your provided information (use cases, logical and technical component diagrams, and sequence diagrams), here’s a **complete “Architectural Design that reflects the criteria of evaluation for deployment of components in the cloud”** following your required template:

---

## **1. Architectural Decision (AD)**

The *Carpeta Ciudadana* system adopts a **cloud-native microservices architecture**, deployed on **AWS**, using a combination of **containerized services**, **event-driven communication**, and **managed cloud storage** solutions.
The main architectural decision is to **decompose the platform into independently deployable services** — Authentication, Document Management, and External Connectivity — that interact through REST APIs and an event bus (RabbitMQ).

This decision enables **scalability, resilience, and modularity**, while leveraging **cloud elasticity** and **DevOps automation** (CI/CD, observability, and autoscaling).

---

## **2. Impacts and Implications**

| **Aspect**                    | **Implication**                                                                                                                                                      |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Technology Stack**          | Requires integration of multiple technologies: Go (Gin), TypeScript (Bun/Elysia), Next.js, PostgreSQL, Redis, RabbitMQ, MinIO/S3, Prometheus, and Grafana.           |
| **Deployment Model**          | Microservices deployed as **Docker containers** managed via **ECS** or **Kubernetes (EKS)**. Each service has its own lifecycle, scaling policy, and CI/CD pipeline. |
| **Scalability**               | Horizontal scaling supported per service; asynchronous events allow elasticity in high-load scenarios (e.g., massive document uploads).                              |
| **Cost**                      | Modular deployment enables cost optimization (scale down idle services). However, multi-service monitoring, data storage (S3), and network usage may increase costs. |
| **Support & Maintainability** | Each microservice can be maintained, versioned, and updated independently. Requires strong observability, distributed logging, and configuration management.         |
| **Security**                  | Fine-grained IAM policies, TLS for all connections, and strict JWT-based identity management. Sensitive data (passwords, hashes) stored securely (hashed/salted).    |
| **Resilience**                | Retry policies, message queues, and multi-AZ (Availability Zone) deployment ensure fault tolerance.                                                                  |
| **DevOps Tooling**            | Requires centralized monitoring and CI/CD pipelines (e.g., GitHub Actions + AWS CodePipeline).                                                                       |

---

## **3. Problem & Constraints**

### **3.1. Problem**

The system must provide a **secure, scalable, and reliable** citizen-facing platform for document management and authentication, capable of handling millions of users while ensuring data integrity, national uniqueness, and high availability.

### **3.2. Context**

The platform is a **cloud-hosted government service** that integrates with national systems (Central Registry and Authentication Entity). It must comply with **security standards**, support **24/7 availability**, and integrate multiple **data storage** and **external services**.

### **3.3. Scope**

The architecture covers:

* User registration and authentication.
* Document upload, view, delete, and authentication.
* Integration with external entities (MinTIC, Authentication Service).
* Monitoring, auditing, and alerting mechanisms.
* Scalable and resilient deployment in the cloud.

### **3.4. Constraints**

* **Security Compliance:** Must follow government data protection and identity verification standards (e.g., MinTIC, ISO 27001).
* **Integration:** Must interoperate with legacy external systems using REST APIs.
* **Performance:** < 2 seconds response time for main flows; < 10 seconds for authentication.
* **Availability:** Minimum 99.9% uptime.
* **Storage Limits:** Object storage for documents (up to X MB per file) and metadata stored relationally.
* **Budget:** Must optimize cloud resource use to control operational costs.

### **3.5. Assumptions**

* AWS infrastructure available with IAM, S3, RDS (PostgreSQL), and RabbitMQ (Amazon MQ).
* External entities provide stable APIs with authentication and retry support.
* Citizens use modern browsers with JavaScript enabled.
* CI/CD and infrastructure as code (IaC) are established for deployments.



# 4. Deployment Diagram

This section describes the architecture and deployment design for the system, detailing how each component interacts across AWS services and Kubernetes environments.

![Deployment diagram](https://github.com/user-attachments/assets/938a7b28-86f1-4a60-9b7d-b63557a6a112)

[Click here to detail diagram with diagram.io](https://drive.google.com/file/d/1qrlqfra3h_OQKhyo6_En_gJQMl7X0Jdw/view?usp=sharing)

## 4.1 Client Interaction Layer

The architecture starts with the **Client Browser**, which represents the end user accessing the application through their preferred web browser via the internet.  
The client communicates with the **Elastic IP** associated with the **Frontend EC2 Instance**, which acts as the entry point of the system.

Inside the EC2 instance, **Nginx** operates as a reverse proxy and load balancer, distributing incoming HTTP/HTTPS requests using the **Least Connections** method across two containerized frontend services.  
These containers handle client requests and forward API calls through the **API Gateway**.

---

## 4.2 API Gateway and Routing

The **API Gateway** manages traffic to three primary backend routes:

- `/api/docs/*` — Handles document-related operations.  
- `/api/auth/*` — Manages authentication and user identity.  
- `/api/connectivity/*` — Manages integration and communication with external systems.

All these routes connect to services running within a **Private Subnet** inside an **Amazon EKS Cluster**, ensuring secure internal communication isolated from the public network.

---

## 4.3 Kubernetes and Microservices Architecture

Within the **EKS Cluster**, each microservice runs in its own **namespace**, maintaining isolation and modularity.  
Each namespace contains the following components:

1. **Service Account** – Defines access control within the namespace.  
2. **Deployment** – Handles replica management and rolling updates.  
3. **Service** – Exposes internal endpoints to other cluster components.  
4. **Pod** – The actual running instance of the application.  
5. **Service Monitor** – Provides metrics for Prometheus monitoring.  
6. **Ingress Resource** – Detected by the AWS Load Balancer Controller to automatically provision an **Application Load Balancer (ALB)**.  
7. **HPA (Horizontal Pod Autoscaler)** – Scales pods dynamically based on performance metrics.  
8. **External Secrets** – Connects to a central namespace for secret retrieval from **AWS Secrets Manager**.  
9. **Secrets** – Locally stored Kubernetes secrets used by pods at runtime.

Each microservice follows this structure independently, allowing for seamless scaling, deployment, and management.

---

## 4.4 Microservice-Specific Dependencies

### 4.4.1. **Documents Service**
- **RabbitMQ:** Handles event-based messaging for document authentication.  
- **DynamoDB:** Stores document metadata and queue message logs to ensure idempotency.  
- **Amazon S3:** Stores binary document files (uploads).  

### 4.4.2. **Authentication Service**
- **Amazon RDS:** Stores user credentials and account information.  
- **ElastiCache (Redis):** Caches tokens and sessions for fast access.  
- **RabbitMQ:** Handles event-driven communications such as registration confirmations.

Each service has an associated **IAM Role**, defining precise permissions for accessing AWS resources according to the principle of least privilege.

---

## 4.5 Kubernetes System and Monitoring Namespaces

Apart from the service namespaces, the cluster contains system-level namespaces:

### 4.5.1. **kube-system**
- Manages Kubernetes system components and controllers, such as the **AWS Load Balancer Controller**, which identifies ingress resources and creates ALBs automatically.

### 4.5.2. **monitoring**
- Hosts **Prometheus**, **Grafana**, and **Alertmanager**.  
  - **Prometheus:** Collects and stores application and system metrics.  
  - **Alertmanager:** Sends alerts based on Prometheus rules.  
  - **Grafana:** Visualizes all metrics and alerts via dashboards.

Grafana’s **Application Load Balancer** is deployed in a **Public Subnet**, allowing external access directly over the internet.  
Additionally, **Prometheus** uses an **EBS Volume** for persistent storage of logs and metrics data.

---

## 4.6 Observability and Logging

**Amazon CloudWatch** is used for central log aggregation and monitoring across the system, collecting:

- Application logs from EKS pods.  
- RabbitMQ event logs.  
- Infrastructure metrics from EC2 instances and AWS services.

This setup ensures complete observability, enabling performance tracking and easier debugging across all layers of the system.

---

## 4.7 Security and Secrets Management

Every microservice, as well as the frontend, uses its own **AWS Secrets Manager** to securely manage credentials and sensitive configuration data.  
The **External Secrets** operator retrieves and syncs these secrets into each Kubernetes namespace, ensuring that pods always have access to up-to-date and securely managed secrets.

---

## 4.8 Summary

This deployment architecture represents a **cloud-native, microservices-based system** deployed on **AWS**, emphasizing scalability, modularity, and observability. It consists of:

- A **Frontend Layer** on EC2 with Nginx handling client traffic.  
- An **EKS Cluster** hosting microservices, each isolated by namespace.  
- **AWS Services** (S3, RDS, DynamoDB, RabbitMQ, Secrets Manager, etc.) providing storage, messaging, and security layers.  
- **Monitoring Tools** (Prometheus, Grafana, Alertmanager) ensuring visibility and operational insight.  
- **CloudWatch and IAM** for centralized logging and fine-grained access control.

This design guarantees **high availability**, **secure isolation**, **dynamic scalability**, and **comprehensive observability**, providing a robust foundation for cloud-native deployment on AWS.





---

# **5 Architectural Decision (AD)**

The _Carpeta Ciudadana_ system adopts a **cloud-native microservices architecture**, deployed on **AWS**, using a combination of **containerized services**, **event-driven communication**, and **managed cloud storage** solutions.  
The main architectural decision is to **decompose the platform into independently deployable services** — Authentication, Document Management, and External Connectivity — that interact through REST APIs and an event bus (RabbitMQ).

This decision enables **scalability, resilience, and modularity**, while leveraging **cloud elasticity** and **DevOps automation** (CI/CD, observability, and autoscaling).

---

## **5.2. Impacts and Implications**

|**Aspect**|**Implication**|
|---|---|
|**Technology Stack**|Requires integration of multiple technologies: Go (Gin), TypeScript (Bun/Elysia), Next.js, PostgreSQL, Redis, RabbitMQ, MinIO/S3, Prometheus, and Grafana.|
|**Deployment Model**|Microservices deployed as **Docker containers** managed via **ECS** or **Kubernetes (EKS)**. Each service has its own lifecycle, scaling policy, and CI/CD pipeline.|
|**Scalability**|Horizontal scaling supported per service; asynchronous events allow elasticity in high-load scenarios (e.g., massive document uploads).|
|**Cost**|Modular deployment enables cost optimization (scale down idle services). However, multi-service monitoring, data storage (S3), and network usage may increase costs.|
|**Support & Maintainability**|Each microservice can be maintained, versioned, and updated independently. Requires strong observability, distributed logging, and configuration management.|
|**Security**|Fine-grained IAM policies, TLS for all connections, and strict JWT-based identity management. Sensitive data (passwords, hashes) stored securely (hashed/salted).|
|**Resilience**|Retry policies, message queues, and multi-AZ (Availability Zone) deployment ensure fault tolerance.|
|**DevOps Tooling**|Requires centralized monitoring and CI/CD pipelines (e.g., GitHub Actions + AWS CodePipeline).|

---

## **5.3. Problem & Constraints**

### **5.3.1. Problem**

The system must provide a **secure, scalable, and reliable** citizen-facing platform for document management and authentication, capable of handling millions of users while ensuring data integrity, national uniqueness, and high availability.

### **5.3.2. Context**

The platform is a **cloud-hosted government service** that integrates with national systems (Central Registry and Authentication Entity). It must comply with **security standards**, support **24/7 availability**, and integrate multiple **data storage** and **external services**.

### **5.3.3. Scope**

The architecture covers:

- User registration and authentication.
- Document upload, view, delete, and authentication.
- Integration with external entities (MinTIC, Authentication Service).
- Monitoring, auditing, and alerting mechanisms.
- Scalable and resilient deployment in the cloud.

### **5.3.4. Constraints**

- **Security Compliance:** Must follow government data protection and identity verification standards (e.g., MinTIC, ISO 27001).
- **Integration:** Must interoperate with legacy external systems using REST APIs.
- **Performance:** < 2 seconds response time for main flows; < 10 seconds for authentication.
- **Availability:** Minimum 99.9% uptime.
- **Storage Limits:** Object storage for documents (up to X MB per file) and metadata stored relationally.
- **Budget:** Must optimize cloud resource use to control operational costs.

### **5.3.5. Assumptions**

- AWS infrastructure available with IAM, S3, RDS (PostgreSQL), and RabbitMQ (Amazon MQ).
- External entities provide stable APIs with authentication and retry support.
- Citizens use modern browsers with JavaScript enabled.
- CI/CD and infrastructure as code (IaC) are established for deployments.

---

## **5.4. Solution Analysis**

### **5.4.1. Solution Architecture**

The solution follows a **layered, event-driven microservices model**, distributed across cloud-managed services:

**Frontend Layer**
- **Next.js + TailwindCSS**: Web UI hosted on AWS Amplify or CloudFront (static hosting).
- Communicates with the backend via **AWS API Gateway** (HTTPS, JWT authentication).

**Backend Layer (Microservices)**

- **Authentication & Identity Service (Go + Gin)**
    - Manages citizen registration, login, and token management.
    - Uses PostgreSQL and Redis for persistence and caching.

- **Document Management Service (Go + Gin)**
    - Handles document upload, listing, metadata, and deletion.
    - Stores binary data in **MinIO/S3**, metadata in PostgreSQL.
    - Computes SHA-256 hashes for integrity validation.

- **External Connectivity Service (TypeScript + Elysia)**
    - Mediates secure communication with **MinTIC Central Registry** and **Authentication Entity**.
    - Uses RabbitMQ for asynchronous operations and retries.

**Integration & Messaging Layer**
- **RabbitMQ (Amazon MQ):** Enables event-based communication between services, improving decoupling and resilience.

**Storage Layer**
- **PostgreSQL (AWS RDS):** Stores users, metadata, and audit logs.
- **Redis:** Temporary session and token cache.
- **S3/MinIO:** Binary document storage with pre-signed URL access.

**Observability Layer**
- **Prometheus + Grafana + Alertmanager:** Metrics collection, visualization, and alerting.

---

### **5.4.2. Solutions Comparative Analysis**

|**Criteria**|**Monolithic Architecture**|**Microservices Architecture (Chosen)**|
|---|---|---|
|**Scalability**|Limited (entire app scales)|High (per-service autoscaling)|
|**Fault Isolation**|Single point of failure|Isolated failures (service-level)|
|**Deployment**|Slower (redeploy all)|Faster (independent CI/CD per service)|
|**Technology Flexibility**|Single stack|Polyglot (Go, TypeScript, etc.)|
|**Maintenance**|Easier for small scope|Requires strong DevOps discipline|
|**Performance**|Lower network latency (internal calls)|Slight overhead due to inter-service REST calls|
|**Cost**|Lower for small scale|More efficient at large scale (auto-scaling)|
|**Resilience**|Limited recovery options|Enhanced via retries and message queues|

**Rationale:**  
Microservices offer **modularity, resilience, and cloud scalability** — essential for a national-level service like _Carpeta Ciudadana_. Despite higher DevOps complexity, the long-term benefits in reliability and scaling outweigh the initial setup cost.

---

### **5.4.3. Rationale**

The cloud-based microservices architecture was chosen because it:

- Supports **independent scaling** of authentication, document management, and integration workloads.
- Ensures **fault tolerance** and **high availability** via AWS-managed services and multi-zone deployment.
- Enables **secure interoperability** with external government systems through isolated connectivity services.
- Facilitates **continuous delivery and monitoring**, aligned with DevOps practices.
- Provides **future extensibility** to incorporate additional citizen services or new validation entities without impacting core modules.

---


# **6. Rationale for the Selection of Technologies**

The technology stack for _Carpeta Ciudadana_ was selected based on **scalability, maintainability, interoperability, and compliance** with public-sector standards for cloud-based systems.  
The following table and explanations detail the reasoning behind each major technological decision in the architecture.

---

## **6.1. Frontend Layer**

|**Technology**|**Rationale**|
|---|---|
|**Next.js (React Framework)**|Provides a **hybrid rendering model** (SSR + SSG) that optimizes both performance and SEO. Its tight integration with React allows for a modular component system, while server-side rendering improves first-load times and accessibility—critical for a public service.|
|**TypeScript**|Enables **static typing** and improved developer productivity, reducing runtime errors and ensuring maintainability across a long-term government-grade project.|
|**TailwindCSS**|Provides **utility-first styling** that accelerates UI development while maintaining design consistency and accessibility compliance (WCAG). It also integrates smoothly with Next.js.|

---

## **6.2. API Gateway & Communication Layer**

|**Technology**|**Rationale**|
|---|---|
|**AWS API Gateway**|Provides a **fully managed entry point** for API requests, with built-in security (rate limiting, authentication, logging), and integration with **AWS Lambda** or containerized backends. Its scalability and native monitoring support fit government-grade availability requirements.|
|**TLS 1.3**|Ensures **secure data transmission** across all channels, enforcing encryption and protecting citizen data from interception.|
|**JWT (JSON Web Tokens)**|Provides **stateless, interoperable authentication**, suitable for distributed systems and easy to verify across services. It integrates with both Go and TypeScript microservices.|

---

## **6.3. Backend Services**

|**Service**|**Technology Stack**|**Rationale**|
|---|---|---|
|**Authentication & Identity Service**|**Go (Gin Framework)**|Go provides high concurrency and low memory usage, ideal for authentication workloads. Gin offers a minimal yet performant HTTP framework. It ensures fast startup and predictable performance under heavy load.|
|**Documents Management Service**|**Go (Gin Framework)**|Unified backend language and framework reduce operational complexity. Go’s native concurrency model supports efficient file handling and background tasks (hashing, uploads).|
|**External Connectivity Service**|**TypeScript (Bun + Elysia)**|TypeScript allows dynamic integration with diverse external APIs, and Bun’s runtime offers lightweight, high-performance execution for I/O-heavy network tasks. The Elysia framework simplifies service definition while maintaining strong typing.|

---

## **6.4. Messaging & Event-Driven Architecture**

| **Technology**    | **Rationale**                                                                                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RabbitMQ**      | Enables **asynchronous, reliable message delivery** between microservices, reducing coupling and ensuring resilience against partial failures. Supports **publish/subscribe** and **queue-based patterns** for high scalability and backpressure handling. |
| **Domain Events** | Encapsulates business changes (e.g., _“DocumentAuthenticated”_, _“UserRegistered”_), promoting observability and flexibility for future integrations or analytics.                                                                                         |

---

## **6.5. Persistence and Storage Layer**

|**Component**|**Technology**|**Rationale**|
|---|---|---|
|**Relational Data (Users, Metadata)**|**PostgreSQL**|ACID compliance, strong relational modeling, and support for JSONB for hybrid data needs. Open-source, mature, and compatible with AWS RDS.|
|**Caching / Session Store**|**Redis**|Provides in-memory caching for JWT sessions, token blacklists, and API rate-limiting. Reduces DB load and improves latency.|
|**Document Metadata (Flexible Schema)**|**DynamoDB**|Handles dynamic metadata and audit logs at scale. Ideal for storing records where query patterns are key-value and event-driven.|
|**Binary Object Storage**|**MinIO / AWS S3**|Offers **S3-compatible object storage**, secure, durable, and cost-effective. MinIO supports on-prem or hybrid setups; AWS S3 provides cloud-native durability (11 9’s) and pre-signed URLs for secure access.|

---

## **6.6. Observability and Monitoring**

|**Technology**|**Rationale**|
|---|---|
|**Prometheus**|Provides **metrics collection** for all containerized services, allowing time-series monitoring and threshold-based alerts.|
|**Grafana**|Visualizes system health and performance dashboards in real time. Enables operational awareness for DevOps teams.|
|**Alertmanager**|Automates alert routing and escalation, ensuring quick response to failures or anomalies. Integrated with Prometheus and Slack/email notifications.|

---

## **6.7. Deployment & DevOps**

|**Technology**|**Rationale**|
|---|---|
|**Docker**|Standardizes deployment through containerization, ensuring environment parity across development, staging, and production.|
|**AWS ECS / EKS (Kubernetes)**|Manages containers at scale, supporting auto-scaling, rolling updates, and self-healing clusters. Chosen for its maturity and native AWS integration.|
|**GitHub Actions + AWS CodePipeline**|Implements **CI/CD automation**, ensuring consistent builds, testing, and deployments with rollback capabilities.|
|**Infrastructure as Code (IaC)**|Enables repeatable and auditable infrastructure provisioning (e.g., Terraform or AWS CDK). Ensures compliance and simplifies scaling.|

---

## **6.8. Security and Compliance**

|**Aspect**|**Rationale**|
|---|---|
|**IAM Roles and Policies**|Each service operates with least privilege. Fine-grained permissions enforce separation of concerns.|
|**Hashing Algorithms (bcrypt / SHA-256)**|Used for password protection and document integrity verification. Meets national security standards.|
|**TLS Everywhere + HTTPS-only**|All external and internal communication channels are encrypted.|
|**Auditing and Logging**|Centralized logs and audit trails are maintained for every user action and system event, supporting regulatory compliance and traceability.|

---

## **6.9. Cloud-Native Rationale**

The selected technologies collectively enable **cloud-native, elastic deployment**:

- Stateless microservices with independent scaling policies.
- Decoupled communication via RabbitMQ and REST APIs.
- Managed cloud persistence (PostgreSQL, S3/DynamoDB) for data durability.
- Infrastructure designed for **multi-AZ resilience** and **auto-recovery**.
- Observability and alerting integrated from the start.

These decisions align with **AWS Well-Architected Framework pillars** (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization).

---

## **6.10. Summary Table of Rationale by Requirement Alignment**

| **System Requirement** | **Chosen Technology**           | **Justification**                                                         |
| ---------------------- | ------------------------------- | ------------------------------------------------------------------------- |
| **Scalability**        | Go (Gin), Bun, RabbitMQ, EKS    | Concurrent processing, event-driven scaling, and container orchestration. |
| **Resilience**         | RabbitMQ, Multi-AZ Databases    | Fault isolation and retry-based workflows.                                |
| **Security**           | JWT, bcrypt, TLS, IAM           | End-to-end protection and fine-grained access control.                    |
| **Availability**       | AWS ECS/EKS + S3 + Redis        | Cloud-native redundancy and caching.                                      |
| **Performance**        | Go, Redis, Prometheus           | Low-latency services and real-time metrics.                               |
| **Maintainability**    | TypeScript, Next.js, Docker     | Modular codebases, typed contracts, container parity.                     |
| **Compliance**         | PostgreSQL (RDS), S3 encryption | Adheres to government data and storage standards.                         |

# **6. Rationale for the Selection of Technologies**

The technology stack for _Carpeta Ciudadana_ was selected based on **scalability, maintainability, interoperability, and compliance** with public-sector standards for cloud-based systems.  
The following table and explanations detail the reasoning behind each major technological decision in the architecture.

---

## **6.1. Frontend Layer**

|**Technology**|**Rationale**|
|---|---|
|**Next.js (React Framework)**|Provides a **hybrid rendering model** (SSR + SSG) that optimizes both performance and SEO. Its tight integration with React allows for a modular component system, while server-side rendering improves first-load times and accessibility—critical for a public service.|
|**TypeScript**|Enables **static typing** and improved developer productivity, reducing runtime errors and ensuring maintainability across a long-term government-grade project.|
|**TailwindCSS**|Provides **utility-first styling** that accelerates UI development while maintaining design consistency and accessibility compliance (WCAG). It also integrates smoothly with Next.js.|

---

## **6.2. API Gateway & Communication Layer**

|**Technology**|**Rationale**|
|---|---|
|**AWS API Gateway**|Provides a **fully managed entry point** for API requests, with built-in security (rate limiting, authentication, logging), and integration with **AWS Lambda** or containerized backends. Its scalability and native monitoring support fit government-grade availability requirements.|
|**TLS 1.3**|Ensures **secure data transmission** across all channels, enforcing encryption and protecting citizen data from interception.|
|**JWT (JSON Web Tokens)**|Provides **stateless, interoperable authentication**, suitable for distributed systems and easy to verify across services. It integrates with both Go and TypeScript microservices.|

---

## **6.3. Backend Services**

|**Service**|**Technology Stack**|**Rationale**|
|---|---|---|
|**Authentication & Identity Service**|**Go (Gin Framework)**|Go provides high concurrency and low memory usage, ideal for authentication workloads. Gin offers a minimal yet performant HTTP framework. It ensures fast startup and predictable performance under heavy load.|
|**Documents Management Service**|**Go (Gin Framework)**|Unified backend language and framework reduce operational complexity. Go’s native concurrency model supports efficient file handling and background tasks (hashing, uploads).|
|**External Connectivity Service**|**TypeScript (Bun + Elysia)**|TypeScript allows dynamic integration with diverse external APIs, and Bun’s runtime offers lightweight, high-performance execution for I/O-heavy network tasks. The Elysia framework simplifies service definition while maintaining strong typing.|

---

## **6.4. Messaging & Event-Driven Architecture**

| **Technology**    | **Rationale**                                                                                                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RabbitMQ**      | Enables **asynchronous, reliable message delivery** between microservices, reducing coupling and ensuring resilience against partial failures. Supports **publish/subscribe** and **queue-based patterns** for high scalability and backpressure handling. |
| **Domain Events** | Encapsulates business changes (e.g., _“DocumentAuthenticated”_, _“UserRegistered”_), promoting observability and flexibility for future integrations or analytics.                                                                                         |

---

## **6.5. Persistence and Storage Layer**

|**Component**|**Technology**|**Rationale**|
|---|---|---|
|**Relational Data (Users, Metadata)**|**PostgreSQL**|ACID compliance, strong relational modeling, and support for JSONB for hybrid data needs. Open-source, mature, and compatible with AWS RDS.|
|**Caching / Session Store**|**Redis**|Provides in-memory caching for JWT sessions, token blacklists, and API rate-limiting. Reduces DB load and improves latency.|
|**Document Metadata (Flexible Schema)**|**DynamoDB**|Handles dynamic metadata and audit logs at scale. Ideal for storing records where query patterns are key-value and event-driven.|
|**Binary Object Storage**|**MinIO / AWS S3**|Offers **S3-compatible object storage**, secure, durable, and cost-effective. MinIO supports on-prem or hybrid setups; AWS S3 provides cloud-native durability (11 9’s) and pre-signed URLs for secure access.|

---

## **6.6. Observability and Monitoring**

|**Technology**|**Rationale**|
|---|---|
|**Prometheus**|Provides **metrics collection** for all containerized services, allowing time-series monitoring and threshold-based alerts.|
|**Grafana**|Visualizes system health and performance dashboards in real time. Enables operational awareness for DevOps teams.|
|**Alertmanager**|Automates alert routing and escalation, ensuring quick response to failures or anomalies. Integrated with Prometheus and Slack/email notifications.|

---

## **6.7. Deployment & DevOps**

|**Technology**|**Rationale**|
|---|---|
|**Docker**|Standardizes deployment through containerization, ensuring environment parity across development, staging, and production.|
|**AWS ECS / EKS (Kubernetes)**|Manages containers at scale, supporting auto-scaling, rolling updates, and self-healing clusters. Chosen for its maturity and native AWS integration.|
|**GitHub Actions + AWS CodePipeline**|Implements **CI/CD automation**, ensuring consistent builds, testing, and deployments with rollback capabilities.|
|**Infrastructure as Code (IaC)**|Enables repeatable and auditable infrastructure provisioning (e.g., Terraform or AWS CDK). Ensures compliance and simplifies scaling.|

---

## **6.8. Security and Compliance**

|**Aspect**|**Rationale**|
|---|---|
|**IAM Roles and Policies**|Each service operates with least privilege. Fine-grained permissions enforce separation of concerns.|
|**Hashing Algorithms (bcrypt / SHA-256)**|Used for password protection and document integrity verification. Meets national security standards.|
|**TLS Everywhere + HTTPS-only**|All external and internal communication channels are encrypted.|
|**Auditing and Logging**|Centralized logs and audit trails are maintained for every user action and system event, supporting regulatory compliance and traceability.|

---

## **6.9. Cloud-Native Rationale**

The selected technologies collectively enable **cloud-native, elastic deployment**:

- Stateless microservices with independent scaling policies.
- Decoupled communication via RabbitMQ and REST APIs.
- Managed cloud persistence (PostgreSQL, S3/DynamoDB) for data durability.
- Infrastructure designed for **multi-AZ resilience** and **auto-recovery**.
- Observability and alerting integrated from the start.

These decisions align with **AWS Well-Architected Framework pillars** (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization).

---

## **6.10. Summary Table of Rationale by Requirement Alignment**

| **System Requirement** | **Chosen Technology**           | **Justification**                                                         |
| ---------------------- | ------------------------------- | ------------------------------------------------------------------------- |
| **Scalability**        | Go (Gin), Bun, RabbitMQ, EKS    | Concurrent processing, event-driven scaling, and container orchestration. |
| **Resilience**         | RabbitMQ, Multi-AZ Databases    | Fault isolation and retry-based workflows.                                |
| **Security**           | JWT, bcrypt, TLS, IAM           | End-to-end protection and fine-grained access control.                    |
| **Availability**       | AWS ECS/EKS + S3 + Redis        | Cloud-native redundancy and caching.                                      |
| **Performance**        | Go, Redis, Prometheus           | Low-latency services and real-time metrics.                               |
| **Maintainability**    | TypeScript, Next.js, Docker     | Modular codebases, typed contracts, container parity.                     |
| **Compliance**         | PostgreSQL (RDS), S3 encryption | Adheres to government data and storage standards.                         |
