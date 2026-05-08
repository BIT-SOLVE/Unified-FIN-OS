# UFOS Functional Specification: Core Banking

## 1. Account Services (CASA & Deposits)
Core engine for managing customer liquidity and savings.
*   **Account Types:** Current (CASA), Savings, Overdrafts, Term Deposits (Fixed/Recurring), Structured Deposits.
*   **Balance Management:** Real-time tracking of Ledger, Available, Float, Blocked (Lien), and Shadow balances.
*   **Account Lifecycle:** Application -> Activation -> Maintenance (Mandates, Restrictions) -> Dormancy -> Closure.
*   **Mandates & Signatories:** Support for single, joint, and complex corporate mandate structures with signature verification hooks.

## 2. Interest and Charges Engine
Highly configurable rules for calculating income and expense.
*   **Interest Logic:** Simple, Compound, Tiered (Balance-based), Slab (Amount-based), Fixed, Floating (linked to Index), Stepped.
*   **Promotional Interest:** Relationship-based pricing and campaign-specific rates.
*   **Islamic Profit Sharing:** Support for Mudarabah-based profit distribution.
*   **Fee Engine:** Flat fees, percentage-based, waiver rules, tax (VAT/GST/Withholding) calculation, and automated accrual/posting.

## 3. Retail & Branch Operations (Teller)
Support for physical and digital branch workflows.
*   **Teller Workbench:** Cash deposits/withdrawals, transfers, utility payments, and manager cheque issuance.
*   **Cash Management:** Vault operations, till reconciliation, cash balancing, and teller limit monitoring.
*   **Clearing:** Inward/Outward local clearing, cheque image support, and reconciliation.
*   **Standing Instructions:** Automated internal and external periodic transfers (Standing Orders).

## 4. Liquidity Management
Advanced tools for corporate and retail cash optimization.
*   **Sweeping & Pooling:** Zero-balancing, target balancing, and notional pooling across account hierarchies.
*   **Liquidity Ladders:** Projected cash flows based on value dates and maturity profiles.

## 5. End-of-Day (EOD) Processing
Robust batch framework for lifecycle events and financial integrity.
*   **Automated Accruals:** Daily interest accrual for all active accounts.
*   **Liquidations:** Maturity processing for term deposits and loans.
*   **Reporting:** Generation of trial balances, GL updates, and daily operational reports.
*   **Exception Handling:** Real-time monitoring of EOD progress with automated alerts for failures.
