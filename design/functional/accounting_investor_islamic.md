# UFOS Functional Specification: Accounting, Investor Servicing, and Islamic Finance

## 1. Accounting and General Ledger (GL)
The "Heart" of the system—ensuring every event has a financial footprint.
*   **Multi-GAAP:** Support for simultaneous reporting in IFRS, US GAAP, and Local GAAP.
*   **Event-Based Accounting:** Automatic generation of ledger entries from business events (e.g., `TradeBooked`, `InterestAccrued`).
*   **Real-time Postings:** Ledger is updated in real-time, allowing for intra-day balance sheets.
*   **Explainability:** Full drill-down from GL balance -> Journal Entry -> Business Event -> Source Contract -> User.
*   **Revaluation:** Automated FX and market price revaluation for all multi-currency positions.

## 2. Investor Servicing and Transfer Agency
Operating investment funds and pension products.
*   **Registry:** Unit-holder registry with support for share classes, distributors, and nominees.
*   **Transactions:** Subscriptions, Redemptions, Switches, and Transfers.
*   **Fund Pricing:** NAV (Net Asset Value) ingestion and processing for unit price calculation.
*   **Commission Engine:** Calculation of Trailer Fees, Management Fees, and Performance Fees.
*   **Reporting:** Automated generation of investor statements and tax reports.

## 3. Islamic Banking and Finance
Sharia-compliant financial products.
*   **Product Variants:** 
    *   **Murabaha:** Cost-plus financing.
    *   **Mudarabah:** Profit-sharing partnerships.
    *   **Musharakah:** Equity participation.
    *   **Ijara:** Sharia-compliant leasing.
    *   **Sukuk:** Islamic investment certificates.
*   **Profit Distribution:** Automated calculation of profit shares for investment accounts based on pool performance.
*   **Compliance:** Workflow for Sharia Board approval and periodic Sharia audits.
*   **Charity Handling:** Automated redirection of late payment penalties to charity (Gharamah).

## 4. Asset Management Operations
*   **Portfolio Management:** Tools for fund managers to manage discretionary and non-discretionary mandates.
*   **Compliance Monitoring:** Real-time checking of investment restrictions (e.g., "Max 5% in single issuer").
*   **Rebalancing:** Automated order generation to align portfolios with model benchmarks.
