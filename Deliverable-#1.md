# 1.
# 2.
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
