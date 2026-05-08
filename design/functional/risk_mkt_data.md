# UFOS Functional Specification: Market Data, Pricing, and Risk

## 1. Market Data Master
Centralized management of financial market data.
*   **Data Types:** FX Rates, Interest Rate Curves (OIS, Libor-replacements), Volatility Surfaces, Equity Prices, Credit Spreads, Inflation Indexes.
*   **Ingestion:** Support for Bloomberg, Reuters/Refinitiv, and other providers via adapters.
*   **Curve Construction:** Bootstrapping and interpolation for multiple curve types (Discount, Projection).
*   **Quality Control:** Stale data checks, outlier detection, and manual override with audit trail.

## 2. Pricing and Valuation Library
A plug-in architecture for financial mathematics.
*   **Valuation Models:** Black-Scholes, Hull-White, Monte Carlo, Finite Difference.
*   **Official Valuation:** End-of-day valuation for accounting and financial reporting.
*   **Intraday Valuation:** Real-time revaluation for risk monitoring.
*   **Independent Price Verification (IPV):** Secondary source validation for internal valuations.

## 3. Market Risk Management
*   **Sensitivities:** Calculation of Greeks (Delta, Gamma, Vega, Theta, Rho) and Durations (DV01, PV01).
*   **Value at Risk (VaR):** Historical Simulation, Parametric, and Monte Carlo VaR.
*   **Stress Testing:** Scenario analysis (e.g., Lehman crisis, COVID crash) and hypothetical stress scenarios.
*   **Backtesting:** Periodic comparison of VaR against actual P&L.

## 4. Credit Risk Management
*   **Counterparty Exposure:** Real-time tracking of Current Exposure (CE) and Potential Future Exposure (PFE).
*   **XVA:** Support for Credit Valuation Adjustment (CVA) and Funding Valuation Adjustment (FVA).
*   **Limits:** Exposure aggregation by Borrower Group, Country, and Industry.
*   **Wrong-Way Risk:** Detection of adverse correlations between exposure and counterparty credit quality.

## 5. Liquidity Risk (ALM)
*   **Cash Flow Ladder:** Categorization of cash flows into time buckets (1D, 7D, 1M, etc.).
*   **Gap Analysis:** Repricing Gap and Maturity Gap analysis.
*   **NII & EVE:** Net Interest Income sensitivity and Economic Value of Equity (EVE) calculations.
*   **Regulatory Metrics:** LCR (Liquidity Coverage Ratio) and NSFR (Net Stable Funding Ratio) monitoring.
