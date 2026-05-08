# UFOS Model Examples: Workflow, Accounting, and Risk

## 1. Workflow Example: Corporate Loan Origination
This workflow demonstrates a long-running process managed by the Workflow Service.

1.  **Submission:** Relationship Manager submits a loan application via the Portal.
    *   *Event:* `ApplicationSubmitted`.
2.  **KYC Check:** System triggers the Party Service to verify KYC status.
    *   *Automated Task:* KYC API call to external provider.
3.  **Credit Scoring:** Loan Service calls the Rule Engine for internal scoring.
    *   *Automated Task:* Calculate DSR (Debt Service Ratio).
4.  **Approval (Four-Eyes):**
    *   *Task:* Senior Credit Officer (Maker) approves.
    *   *Task:* Risk Head (Checker) approves.
5.  **Contract Creation:**
    *   *Event:* `ContractCreated`.
6.  **Disbursement:**
    *   *Event:* `PaymentInitiated` -> `PaymentPosted`.

## 2. Accounting Example: FX Spot Trade
Tracing a financial event to the General Ledger.

*   **Business Event:** `TradeSettled` (Buy 1M EUR @ 1.10 USD).
*   **Source:** FX Trade Service.
*   **Journal Entries:**

| Entry # | GL Account | Description | Debit | Credit | Currency |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `10100` (EUR Nostro) | Settled EUR Purchase | 1,000,000 | | EUR |
| 2 | `20100` (EUR Position) | Internal EUR Position | | 1,000,000 | EUR |
| 3 | `20200` (USD Position) | Internal USD Position | 1,100,000 | | USD |
| 4 | `10200` (USD Nostro) | Settled USD Sale | | 1,100,000 | USD |

*   **Audit Trail:** Every entry linked to `EventID: FX-12345` and `TradeID: TR-987`.

## 3. Risk Example: Market Risk VaR Calculation
How UFOS calculates Value at Risk (VaR).

1.  **Data Ingestion:** Market Data Service provides historical FX rates for the last 500 days.
2.  **Position Aggregation:** Contract Service identifies all USD/EUR positions for Portfolio 'TREASURY-01'.
3.  **Simulation:** Risk Service runs a Historical Simulation:
    *   Apply 500 historical price changes to the current position.
    *   Result: 500 hypothetical P&L scenarios.
4.  **Statistical Analysis:**
    *   Sort scenarios from worst to best.
    *   Take the 5th worst scenario (99% Confidence Level).
5.  **Output:**
    *   *Metric:* 1-Day 99% VaR = $450,000.
    *   *Event:* `RiskMetricCalculated`.

## 4. Islamic Finance Example: Murabaha Contract
1.  **Purchase:** Bank buys an asset for $100,000 from a vendor.
    *   *Accounting:* Dr Asset / Cr Cash.
2.  **Sale:** Bank sells the asset to the customer for $110,000 (Cost + $10k Profit).
    *   *Event:* `MurabahaContractSigned`.
3.  **Installments:** Customer pays over 12 months.
    *   *Profit Accrual:* The $10k profit is accrued monthly using the Rule Engine's "Profit Accrual Rule".
    *   *Accounting (Monthly):* Dr Deferred Profit / Cr Income.
