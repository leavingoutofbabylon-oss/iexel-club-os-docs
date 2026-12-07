# Your Club OS commercial vision and growth strategy — Finance and Accounting addendum

6 December 2026 · Product Owner-confirmed strategic direction

The Product Owner confirmed full club Finance and Accounting as a major commercial pillar and a priority development programme immediately after successful MVP launch. The existing Treasurer experience is sufficient for MVP. Future functionality should support the complete financial management needs of grassroots football clubs, integrate with established accounting software and give clubs whose needs are fully supported the option to replace separate accounting subscriptions. A single annual Your Club OS licence offers clubs an opportunity to consolidate software spending. Pricing and savings are outside this decision.

The named commercial strategy v1.1 was unavailable in the current repository, available project sources and connected Pages search. This dated addendum records the new approved direction and can be reconciled into the original when it is available. It carries planning scope only. [Backlog and requirement inventory](CLUB_OS_DEVELOPMENT_BACKLOG.md#post-mvp-finance-and-accounting-programme) · [Finance Architecture](../architecture/FINANCE_ARCHITECTURE.md)

## Post-MVP finance and accounting programme

| Reference | Commercial scope |
| --- | --- |
| FIN-POST-001 | Club income and expenditure including sponsorship, fundraising, donations, affiliation costs, pitch hire, referee fees, insurance and general operating costs. Reuse existing income sources without double-counting collected funds. |
| FIN-POST-002 | Suppliers, purchase requests, purchase orders, equipment and café stock purchases, supplier bills, receipts, volunteer expense claims, approvals and reimbursements. |
| FIN-POST-003 | Annual club, team, programme and event budgets, cost allocation, cash-flow forecasting and budget-versus-actual reporting. |
| FIN-POST-004 | Compatibility with Xero, QuickBooks and suitable alternatives. Support controlled exports, imports and migration. Detailed integration design requires separate approval. |
| FIN-POST-005 | Bank statement imports, suitable bank feeds, transaction matching and financial reconciliation. |
| FIN-POST-006 | Native accounting with a chart of accounts, double-entry bookkeeping, journals, opening balances, periods, financial statements and annual accounts. Address applicable club legal structures, accounting, charity, restricted funding and VAT obligations through reviewed designs. |
| FIN-POST-007 | Spending approvals, delegated authority, financial audit trails, accountant access, period controls, traceable corrections, financial exports and Treasurer handover. |
| FIN-POST-008 | Grants & Funding from opportunity and application through award, receipt, conditions, restricted balances, eligible expenditure, evidence, deadlines, funder reports, unspent balances and potential repayment. Treat awards, received funds, committed spend and actual eligible spend as distinct. Restricted funds carry their funding conditions through spending and reporting. |

FIN-POST-004 governs integration and migration design. FIN-POST-007 governs controls, custody and authorised export. FIN-POST-008 governs funder-specific tracking and restrictions. Existing billing, Fundraising and proposed membership-fee requirements retain their own scope. Independent professional review is required before broader commercial accounting compliance or replacement claims. Any replacement claim must be bounded to verified features, club structures and obligations.

## Flagship club and professional input

IEXEL FC at `iexelfc.co.uk` is the flagship production club following authorised MVP launch. IXL Football Academy remains the testing environment. Each operates its own independent single-site WordPress installation with the standalone Club OS plugin. Normal updates use the verified plugin ZIP.

The Product Owner intends to involve the IEXEL FC Treasurer, who is a registered accountant professionally and serves the club in a voluntary role. The proposed collaboration covers real use of the current Treasurer workspace, practical club requirements, accounting architecture, financial control and reporting review, usability feedback and operational acceptance of incremental releases. Independent professional review remains a separate requirement before broader claims.

1. Collect IEXEL FC operational feedback.
2. Consult the Product Architect and accountant on the bounded change.
3. Implement locally under separate authorisation.
4. Validate the exact package and rehearse recovery.
5. Obtain Academy testing and physical acceptance.
6. Commit and push approved changes.
7. Obtain separate authorisation for the IEXEL FC production update and install the verified ZIP.
8. Evaluate real-world results and record follow-up.

The existing launch and release gates apply. [MVP-to-production release strategy](CLUB_OS_MVP_TO_PRODUCTION_RELEASE_STRATEGY.md)
