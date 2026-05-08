# UFOS Conceptual and Logical Data Models

## 1. Conceptual Data Model (High-Level Entities)

UFOS is organized around these primary entity clusters:
*   **Party:** Customers, Counterparties, Legal Entities.
*   **Product:** Product Definitions, Rules, Fee Schedules.
*   **Account:** CASA, Deposits, Balance State.
*   **Contract:** Loans, Trades, Trade Finance instruments.
*   **Market Data:** Prices, Curves, Volatilities.
*   **Finance:** Ledger, Journal Entries, Chart of Accounts.
*   **Instruction:** Payments, Settlements, Confirmations.

## 2. Logical Data Model (Key Entities & Fields)

### Party & Customer
*   `PartyID` (UUID) - Primary Key.
*   `Type` (RETAIL, CORPORATE, FI, etc.).
*   `LegalName` (String).
*   `TaxID` (String).
*   `KYCStatus` (PENDING, APPROVED, EXPIRED).
*   `RiskRating` (LOW, MEDIUM, HIGH).
*   `ResidentJurisdiction` (ISO Country Code).

### Account
*   `AccountID` (UUID) - Primary Key.
*   `PartyID` (FK).
*   `ProductID` (FK).
*   `Currency` (ISO Currency Code).
*   `Status` (ACTIVE, DORMANT, CLOSED).
*   `LedgerBalance` (Decimal).
*   `AvailableBalance` (Decimal).
*   `BlockedAmount` (Decimal).

### Contract (Trade / Loan)
*   `ContractID` (UUID) - Primary Key.
*   `PartyID` (FK - Counterparty).
*   `LegalEntityID` (FK - Booking Entity).
*   `InstrumentID` (FK).
*   `TradeDate` (Timestamp).
*   `ValueDate` (Date).
*   `MaturityDate` (Date).
*   `NotionalAmount` (Decimal).
*   `Price/Rate` (Decimal).
*   `Status` (NEW, VALIDATED, SETTLED, CANCELED).

### Market Data Point
*   `DataPointID` (UUID).
*   `InstrumentID` (FK).
*   `SourceID` (FK - Bloomberg, etc.).
*   `Timestamp` (Timestamp).
*   `Value` (Decimal).
*   `Status` (OFFICIAL, INTRADAY, STALE).

### Journal Entry (Double-Entry)
*   `EntryID` (UUID).
*   `EventID` (FK - Source Event).
*   `GLAccountID` (FK).
*   `Amount` (Decimal).
*   `DebitCreditFlag` (D/C).
*   `Currency` (FK).
*   `ValueDate` (Date).

## 3. Relationships (ER Summary)
*   **Party (1) : (N) Account** (One customer can have many accounts).
*   **Party (1) : (N) Contract** (One counterparty can have many trades).
*   **Account (1) : (N) JournalEntry** (Each account is linked to many ledger postings).
*   **Product (1) : (N) Account/Contract** (Products define the rules for many instances).
*   **LegalEntity (1) : (N) Account/Contract** (Everything is booked under a legal entity).

## 4. Lifecycle States
*   **Active Entities:** New -> Validated -> Active -> Matured/Closed.
*   **Transactions:** Initiated -> Screened -> Posted -> Reconciled.
*   **Market Data:** Received -> Cleansed -> Validated -> Published.
