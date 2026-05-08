# UFOS Functional Specification: Collateral, Clearing, and Post-Trade

## 1. Collateral Management (Market Context)
Managing security for OTC and cleared derivatives.
*   **Agreements:** Support for ISDA/CSA, GMRA (Repo), and GMSLA (Securities Lending).
*   **Margin Types:** Variation Margin (VM), Initial Margin (IM), Independent Amount.
*   **Workflow:** Margin call generation, dispute management, substitution requests, and interest on cash collateral.
*   **Eligibility & Haircuts:** Rule-based eligibility schedules and haircut application based on asset quality.

## 2. Clearing and CCP Connectivity
Direct and indirect clearing for exchange-traded and OTC products.
*   **Clearing Roles:** Clearing Member, Client, CCP (Central Counterparty).
*   **Lifecycle:** Novation to CCP, trade give-up/take-up, and clearing fee calculation.
*   **Margin Flows:** Integration with CCP margin calls and default fund contributions.

## 3. Securities Finance
*   **Repo/Reverse Repo:** Trade booking, collateral allocation, and lifecycle (open/term repo).
*   **Securities Lending:** Borrowing and lending of securities with automated fee calculation and rebate processing.
*   **Triparty Connectivity:** Integration with triparty agents for automated collateral management.

## 4. Back-Office Operations
*   **Settlement Engine:** Automated generation of SWIFT MT2xx/MT5xx or ISO 20022 messages.
*   **Fails Management:** Tracking of failed trades, penalty calculation (e.g., CSDR), and repair workflow.
*   **SSI Master:** Centralized repository for Standard Settlement Instructions with maker-checker approval.

## 5. Corporate Actions (Operations)
*   **Event Identification:** Ingestion of corporate action announcements from vendors (e.g., SIX, IHS Markit).
*   **Workflow:** Notification to front office/clients, election management for voluntary events, and automated posting of proceeds.
*   **Tax:** Withholding tax calculation based on residency and treaty rules.
