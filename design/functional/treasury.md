# UFOS Functional Specification: Treasury and Capital Markets

## 1. Trade Capture and Lifecycle
A cross-asset trade management engine for front-to-back operations.
*   **Asset Classes:**
    *   **FX:** Spot, Forwards, Swaps, NDFs, Barrier/Vanilla Options.
    *   **Money Markets:** Deposits, Loans, Repo/Reverse Repo, Securities Lending.
    *   **Fixed Income:** Government/Corporate Bonds, FRNs, Zero Coupon, Amortizing Bonds.
    *   **Derivatives:** IRS, FRA, Caps/Floors, Swaptions, CDS, Equity Swaps, Futures & Options.
    *   **Equities:** Stocks, ETFs, Unit Trusts.
*   **Lifecycle Events:** Booking, Validation, Amendment, Cancellation, Novation, Compression, Allocation.
*   **Trade Blotters:** Real-time views for Dealers, Sales, and Risk Managers with advanced filtering.

## 2. Portfolio and Position Management
*   **Position Keeping:** Real-time tracking of positions by Legal Entity, Portfolio, Book, Currency, and Strategy.
*   **Hierarchy:** Support for nested portfolio structures with automated aggregation.
*   **P&L Tracking:** Real-time Realized and Unrealized P&L, Daily P&L, and Life-to-date P&L.
*   **Hedge Accounting:** Support for designating trades as hedging instruments (Fair Value/Cash Flow hedges).

## 3. Pre-Trade Analytics and Checks
*   **Pre-Trade Simulation:** "What-if" analysis for trade impact on limits, P&L, and risk.
*   **Limit Checks:** Real-time validation against Counterparty, Country, Industry, and Trader limits.
*   **Pricing Hooks:** Integration with the Pricing Library for real-time trade valuation during booking.

## 4. Back-Office and Settlement (Treasury)
*   **Confirmations:** Automated generation and matching of confirmations via SWIFT (MT3xx), Paper, or Electronic platforms (e.g., MarkitWire).
*   **Settlement Matching:** Automated SSI (Standard Settlement Instructions) look-up and matching.
*   **Securities Settlement:** Support for DvP/RvP and FOP settlement via central securities depositories (CSDs).

## 5. Corporate Actions
*   **Entitlement Calculation:** Automated calculation of coupons, dividends, and redemptions.
*   **Processing:** Handling of mandatory and voluntary events (Splits, Mergers, Rights Issues).
*   **Position Adjustment:** Real-time updates to securities positions and cash accounts based on event outcomes.
