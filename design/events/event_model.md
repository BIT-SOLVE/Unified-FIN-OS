# UFOS Financial Event Model

## 1. Overview
The UFOS event model ensures that every state transition in the system is captured as an immutable, timestamped, and traceable record. This supports event sourcing, real-time analytics, and high-fidelity accounting.

## 2. Core Financial Events

### Trade and Contract Events
*   **ContractCreated:** Initial booking of a banking or market contract.
*   **ContractAmended:** Modification of non-financial terms (e.g., SSI change).
*   **ContractCanceled:** Full reversal of a trade before settlement.
*   **TradeBooked:** Capture of a front-office market trade.
*   **TradeValidated:** Success of pre-trade checks and market data validation.
*   **TradeConfirmed:** External affirmation received from counterparty.
*   **TradeNovated:** Transfer of contractual obligations to a third party (e.g., CCP).
*   **TradeSettled:** Completion of final cash and/or security movement.

### Account and Payment Events
*   **AccountOpened:** Creation of a new CASA or Deposit account.
*   **AccountBlocked:** Lien or freeze placed on account funds.
*   **PaymentInitiated:** Capture of a new payment instruction.
*   **PaymentScreened:** Sanctions and AML screening completed successfully.
*   **PaymentPosted:** Financial entries created for the payment.
*   **AccountDebited:** Reduction in account ledger balance.
*   **AccountCredited:** Increase in account ledger balance.
*   **InterestAccrued:** Daily interest calculation stored for period-end posting.
*   **FeeCharged:** Deducted fee for system or banking service.

### Risk and Collateral Events
*   **MarginCalculated:** Completion of daily or intraday margin requirement calculation.
*   **MarginCallIssued:** Official notification to counterparty for collateral.
*   **CollateralPledged:** Successful receipt and booking of collateral assets.
*   **LimitBreached:** Alert event when a soft or hard limit is exceeded.
*   **RevaluationCompleted:** End-of-day market-to-market adjustment for a portfolio.

### Lifecycle and Batch Events
*   **EODStarted / EODCompleted:** Marks the boundary of the financial business day.
*   **BODStarted:** Beginning of Day initialization.
*   **ReportGenerated:** Successful creation of a regulatory or operational report.
*   **AccountingEntryPosted:** Generation of a double-entry journal record in the GL.

## 3. Event Metadata (Mandatory)
Every event must include the following envelope:
*   `eventId`: Unique UUID.
*   `correlationId`: Links related events (e.g., PaymentInitiated -> PaymentPosted).
*   `timestamp`: Precision UTC ISO-8601.
*   `version`: Version of the event schema.
*   `sourceService`: Microservice that published the event.
*   `entityId`: ID of the primary entity (Account, Trade, Party).
*   `userContext`: ID of the user or system process that triggered the event.
*   `legalEntityId`: The booking entity for the event.
*   `payload`: Domain-specific event data.
*   `signature`: Cryptographic hash to ensure immutability.
