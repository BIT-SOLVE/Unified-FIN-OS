# UFOS API and Integration Catalog

## 1. API Strategy
UFOS follows an "API-First" design. Every capability in the platform is exposed via a secure, versioned, and documented REST or GraphQL API.

### Common API Standards
*   **Protocol:** HTTPS / TLS 1.3.
*   **Authentication:** OAuth2 / OpenID Connect (OIDC).
*   **Format:** JSON (Primary), Protobuf (High-performance internal).
*   **Versioning:** URI-based (e.g., `/api/v1/accounts`).
*   **Idempotency:** Required for all POST/PUT operations via `Idempotency-Key` header.

## 2. API Catalog (Core Service Endpoints)

| Service | Endpoint Category | Key Operations |
| :--- | :--- | :--- |
| **Party Service** | `/parties` | Create Party, Update KYC, Search Parties, Manage Relationships. |
| **Account Service** | `/accounts` | Open Account, Get Balance, List Transactions, Add Mandate. |
| **Loan Service** | `/loans` | Create Application, Get Schedule, Prepay Loan, List Facilities. |
| **Payment Service** | `/payments` | Initiate Payment, Check Status, Get Routing Info, List Payments. |
| **Trade Service** | `/trades` | Book Trade, Get Position, Lifecycle Event (Cancel/Amend). |
| **Market Data** | `/market-data` | Get Spot Rate, Get Yield Curve, Ingest Fixing. |
| **Risk Service** | `/risk` | Get VaR, List Limit Breaches, Run Stress Scenario. |
| **Collateral** | `/collateral` | Get Margin Requirement, List Pledged Assets, Post Margin. |
| **GL Service** | `/ledger` | Get Trial Balance, List Journal Entries, Get Profit/Loss. |

## 3. Integration Catalog (External Adapters)

### Financial Messaging
*   **SWIFT Adapter:** Bi-directional support for MT (ISO 15022) and MX (ISO 20022).
*   **FIX Adapter:** Low-latency connectivity for electronic trading and trade capture.
*   **FpML Adapter:** Processing of OTC derivative definitions and lifecycle events.

### Market Data & Trading
*   **Market Data Adapters:** Bloomberg B-Pipe, Refinitiv Real-Time, ICE, IDC.
*   **Execution Adapters:** Connectivity to major exchanges (LSE, NYSE, HKEX) and ECNs.
*   **Clearing Adapters:** Connectivity to CCPs (LCH, CME, ICE Clear).

### Regulatory & Third-Party
*   **KYC/AML Adapters:** Integration with Refinitiv World-Check, Dow Jones, Jumio, Onfido.
*   **Credit Bureau Adapters:** Equifax, Experian, TransUnion (Region-specific).
*   **Tax Portals:** FATCA/CRS reporting adapters for local tax authorities.
*   **ERP Adapters:** Connectors for SAP, Oracle ERP, and Microsoft Dynamics.

## 4. Webhooks and Streaming
*   **Event Hooks:** Subscriptions to business events (e.g., "Notify my CRM when a new account is opened").
*   **Real-time Stream:** Kafka-based firehose for high-volume data consumption by data warehouses or external analytics.
