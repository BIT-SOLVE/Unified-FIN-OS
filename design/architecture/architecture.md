# UFOS Domain-Driven Architecture and Service Catalog

## 1. High-Level Architecture Diagram (Text Representation)

```text
+---------------------------------------------------------------------------------------+
|                                  DIGITAL EXPERIENCE LAYER                             |
|    [Customer Portal]    [Branch Portal]    [Treasury Terminal]    [Ops Dashboard]     |
+------------------------------------------+--------------------------------------------+
                                           |
+------------------------------------------v--------------------------------------------+
|                                  INTEGRATION GATEWAY                                  |
|    [REST/GraphQL API]    [ISO 20022]    [SWIFT MT/MX]    [FIX]    [Event Stream]      |
+------------------------------------------+--------------------------------------------+
                                           |
+------------------------------------------v--------------------------------------------+
|                                DOMAIN MICROSERVICES LAYER                             |
|  +-------------------+  +-------------------+  +-------------------+  +-------------+ |
|  |   Party Service   |  |  Account Service  |  |  Product Factory  |  | IAM Service | |
|  +-------------------+  +-------------------+  +-------------------+  +-------------+ |
|  |  Contract Service |  |  Payment Engine   |  | Workflow Service  |  | Rule Engine | |
|  +-------------------+  +-------------------+  +-------------------+  +-------------+ |
|  | Settlement Engine |  |  Collateral Mgr   |  |  Risk Analytics   |  | Pricing Lib | |
|  +-------------------+  +-------------------+  +-------------------+  +-------------+ |
+------------------------------------------+--------------------------------------------+
                                           |
+------------------------------------------v--------------------------------------------+
|                                FINANCIAL CORE (EVENT LEDGER)                          |
|  [Accounting Engine] <---(Events)---> [Balance Engine] <---(Events)---> [Audit Log]   |
+------------------------------------------+--------------------------------------------+
                                           |
+------------------------------------------v--------------------------------------------+
|                                    DATA PLATFORM                                      |
|    [PostgreSQL (State)]    [Kafka (Events)]    [Redis (Cache)]    [OpenSearch (Logs)] |
+---------------------------------------------------------------------------------------+
```

## 2. Service Decomposition (Service Catalog)

### Foundation Services
*   **Identity Service:** Handles authentication (OIDC/SAML), authorization (RBAC/ABAC), and session management.
*   **Party Service:** Manages customer/counterparty master data and KYC attributes.
*   **Product Factory Service:** Stores product templates, rules, and parameter versions.
*   **Parameter Service:** System-wide configuration management (Calendars, Currencies, Branches).

### Core Banking & Lending Services
*   **Account Service:** Manages CASA and Deposit lifecycle and mandates.
*   **Loan Service:** Manages retail and corporate loan contracts, schedules, and disbursements.
*   **Balance Engine:** Real-time state management for all account balances (ledger, available, blocked).

### Treasury & Markets Services
*   **Contract/Trade Service:** Handles booking and lifecycle events for market instruments.
*   **Market Data Service:** Ingests and provides validated market rates, curves, and surfaces.
*   **Pricing Service:** Stateless service for instrument valuation and sensitivity calculation.
*   **Risk Service:** Aggregates positions and market data for VaR, PFE, and Stress Testing.

### Operational Services
*   **Payment Orchestrator:** Manages the end-to-end lifecycle of payment instructions.
*   **Settlement Service:** Handles matching, SSIs, and instruction generation (SWIFT).
*   **Workflow Engine:** (e.g., Temporal/Camunda) Manages long-running business processes and approvals.
*   **Accounting Engine:** Listens to system events and generates double-entry journal postings.

### Cross-Cutting Services
*   **Audit Service:** Immutable store for all system actions and state changes.
*   **Notification Service:** Dispatches alerts via Email, SMS, Push, and Webhooks.
*   **Document Service:** Manages storage, metadata, and e-signature status of documents.

## 3. Technology Stack Recommendation

### Option A: JVM Enterprise (Preferred)
*   **Language:** Java 21 / Kotlin.
*   **Framework:** Spring Boot 3.x (Cloud-Native).
*   **Persistence:** PostgreSQL (Relational), Redis (Caching), Kafka (Event Streaming).
*   **Orchestration:** Kubernetes (EKS/GKE/AKS).
*   **Workflow:** Temporal.io or Camunda 8.

### Option B: .NET Enterprise
*   **Language:** C# (.NET 8).
*   **Framework:** ASP.NET Core Microservices.
*   **Persistence:** PostgreSQL or SQL Server.
*   **Orchestration:** Kubernetes.
*   **Workflow:** Elsa Workflow or Azure Durable Functions.
