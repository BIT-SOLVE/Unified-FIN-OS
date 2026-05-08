# UFOS Functional Specification: Lending and Credit

## 1. Loan Lifecycle Management
End-to-end support for retail, corporate, and SME financing.
*   **Loan Types:** Personal, Auto, Mortgages, Overdraft Facilities, Revolving Credit, Project Finance, Leasing.
*   **Loan Origination (LOS):** Application capture, credit scoring integration, affordability analysis, and approval workflow.
*   **Disbursement:** Single and multi-tranche disbursement (Direct to customer or to vendor/3rd party).
*   **Repayment:** Configurable schedules (Equal installments, Bullet, Balloon, Interest-only), prepayment (Partial/Full), and moratoriums.

## 2. Credit Monitoring and Facilities
Enterprise-level limit and exposure management.
*   **Facility Management:** Hierarchical credit lines (Parent-Child limits), sub-limits by product/currency.
*   **Utilization Tracking:** Real-time exposure calculation against limits, including earmarked amounts.
*   **Covenant Monitoring:** Tracking of financial and non-financial covenants with automated alerts for breaches.
*   **NPA & Provisioning:** Automated classification of non-performing assets (SMA-0/1/2, Substandard, Doubtful, Loss) and rule-based provisioning.

## 3. Collateral Management (Lending Context)
Securing the loan book.
*   **Collateral Types:** Real Estate, Vehicles, Cash, Securities, Guarantees, Gold, Commodities.
*   **Valuation:** Periodic revaluation hooks, LTV (Loan-to-Value) monitoring, and margin call triggers.
*   **Enforcement:** Workflow for collateral repossession and liquidation in case of default.

## 4. Syndicated Lending
Support for large-scale multi-bank financing.
*   **Roles:** Arranger, Agent Bank, Participant.
*   **Agency Functions:** Centralized drawdown management, interest distribution, fee sharing, and participant reporting.
*   **Secondary Trading:** Transfer of loan participations between banks with automated accounting adjustments.

## 5. Delinquency and Collections
*   **Aging Analysis:** Real-time tracking of overdue installments.
*   **Collections Workflow:** Automated reminders (SMS/Email), task assignment to collection agents, and recovery tracking.
*   **Restructuring:** Tools for loan rescheduling, refinancing, and write-offs.
