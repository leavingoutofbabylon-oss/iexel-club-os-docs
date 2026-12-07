# Finance Architecture

**Source of truth:** `app/core/Finance/`
**Last verified:** 2026-07-24

---

## Overview

The Finance module provides invoice management, payment recording, billing schedules, fee rules, discount policies and automated billing runs. It is accessible to users with `iexel_view_finance` or higher finance capabilities.

---

## Member Finance and accounting direction — 6 December 2026

Your Finance and Parent Family Finance read amounts for the signed-in canonical adult as recorded debtor. The accepted shared invoice detail and payment initiation verify the exact debtor independently. Guardian links, line beneficiary attribution and responsible billing contacts serve different purposes. Issued history retains its recorded debtor when a billing contact changes.

Batch 005E adds explicit, prospective child sharing and exact consent for eligible mixed invoices. Eligible Guardians with full invoice-wide payment authority may pay all or part of the outstanding amount. The recorded debtor, allocation and credit ownership remain canonical. [Academy closure](../development/DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005E-CLOSURE.md)

The Product Owner set full Finance and Accounting as a post-MVP priority. Reuse operational billing and payment records as source facts. Approve accounting boundaries, integrations, data migration, reconciliation, financial governance and restricted funding independently before implementation. Native bookkeeping requires a deliberate chart-of-accounts, journal and period design. Standalone per-club installation, the normal ZIP update path, Academy release validation, same-database recovery and separate IEXEL FC production approval remain the delivery architecture. [Commercial strategy and flagship release process](../development/YOUR_CLUB_OS_COMMERCIAL_VISION_AND_GROWTH_STRATEGY_FINANCE_ADDENDUM_2026-12-06.md)

### Personal member Finance presentation

Family Finance and Your Finance are member-facing views of the signed-in member's own or expressly shared financial records. Their content uses the established Parent personal Finance palette and card hierarchy, including the club-configured accent, readable totals and table entries, semantic status and payment messages, and a selectable payment reference with a contrasting foreground. Apply the presentation at the personal component boundary. Viewing as Coach, Player, Training Member, Secretary, Treasurer, Welfare, Committee or Club Admin keeps the current workspace navigation and uses the same personal Finance components where the session is authorised.

Treasurer invoice management, billing schedules and runs, membership reviews, payments and reconciliation use the Master Developer Guide's established operational Finance hierarchy. Styling follows the purpose of the component. The surrounding workspace does not determine the palette of a personal invoice or confer access to one.

### Verified invoice payment attribution — 7 December 2026

For a successful authenticated online invoice payment, Club OS identifies the member who made the payment from the canonical Person recorded in the server-side checkout reservation. The projection requires the exact invoice and a provider-verified attempt linked to the canonical receipt. The authenticated viewer’s Person ID determines “you”. The recorded invoice debtor, billing contact, accounting and credit ownership, payment allocation and administrative recording actor keep their existing meanings. Attribution describes the Club OS account used. The payment provider handles the payment instrument.

Use the classification retained when the payment was applied. A part payment reduces an outstanding balance, a full payment settles the liability without earlier contributions, and a final payment settles the remainder after earlier contributions. Keep the original classifications in payment history. “Total Payments Received” means active amounts applied to that invoice, excluding unrelated credit and club adjustments. The latest individual payment is a separate statement and is suppressed when a later correction changed the financial position. Use neutral wording where the verified member or original classification cannot be established. Historical identity cannot be inferred from contact or relationship data, browser return context or ledger ownership.

Show contributor names only after invoice-wide member access or existing operational Finance access has been authorised. Restricted child-attributed views receive no invoice-wide payment history, contributor names or amounts. In authorised operational views, identify the recorded billing contact separately from the payer when the two people differ. Preserve receipt references, allocations and the original audit events. [R4 acceptance and recovery](../development/DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005E-R4.md)

### Membership billing reviews and supplemental drafts — 7 December 2026

Canonical Training Membership and first competitive activation capture prospective join and transition reviews in the existing review ledger. The Secretary sees authorised operational follow-up through the existing Person Profile workflow. The Treasurer sees recommendation, verified supporting facts and decision history. A next-cycle or £0 recommendation stays actionable until a Treasurer records a decision. Registration package, verified payment, football activation and authorised monthly exclusion are separate facts.

Retain existing transition policy options and integer arithmetic. The club can separately allow an uncovered Match Player joining-month draft proposal. When a late Training Only join qualifies, an authorised Treasurer can create a separate current-period draft or defer explicitly. Quote recalculation, version checks and the shared beneficiary and calendar-period duplicate guard apply before a financial decision writes. Use existing authorised Finance adjustment, credit, exclusion or waiver tools for cases that require separate treatment. Existing generated invoices preserve their rate and audit snapshots. A supplemental draft does not move the ordinary billing cursor.

The additive schema records the first competitive assignment reference and its uniqueness guard. There is no historical review backfill. The compatible recovery runtime retains the new schema, captured rows, reads and billing guards while holding membership review decisions and related settings. The [005F release handover](../development/DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005F.md) records recovery and validation. The Product Owner confirmed 28/28 targeted physical checks and the Product Architect approved functional closure. December billing remains intact, with 1 January 2027 next and automated billing paused. Physical Web Push delivery and the wider Batch 008 gates remain open. [005F closure](../development/DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005F-CLOSURE.md)

## Domain Entities

| Entity | Class | Table |
|---|---|---|
| Invoice | `Invoice` | `finance_invoices` |
| Invoice line | `InvoiceLine` | `finance_invoice_lines` |
| Payment | `Payment` | `finance_payments` |
| Payment allocation | `PaymentAllocation` | `finance_payment_allocations` |
| Finance account | `FinanceAccount` | `finance_accounts` |
| Invoice event | — | `finance_invoice_events` |
| Billing schedule | `BillingSchedule` | `finance_billing_schedules` |
| Fee rule | `FeeRule` | `finance_fee_rules` |
| Discount policy | `DiscountPolicy` | `finance_discount_policies` |
| Billing run | `BillingRun` | `finance_billing_runs` |
| Billing run item | `BillingRunItem` | `finance_billing_run_items` |

---

## Services

| Service | Responsibility |
|---|---|
| `FinanceService` | Invoice and payment CRUD, allocation, reporting |
| `RecurringBillingService` | Process due billing schedules, generate invoices |
| `BillingAudienceResolver` | Resolve billing audience from schedule criteria |
| `ResponsibleBillingContactResolver` | Determine billing contact for a person |
| `FinanceValidator` | Validate invoice and payment inputs |
| `BillingScheduleValidator` | Validate billing schedule inputs |
| `FeeRuleValidator` | Validate fee rule inputs |
| `DiscountPolicyValidator` | Validate discount policy inputs |

---

## Billing Run Flow

1. `WordPressBillingScheduler` fires `iexel_club_os_process_billing_schedules` on an hourly WP-Cron schedule.
2. `RecurringBillingService::process_due()` queries all active billing schedules due for processing.
3. For each schedule, `BillingAudienceResolver` resolves the billing audience.
4. `BillingPreview` is generated showing candidates and amounts.
5. Invoices are generated for each candidate via `FinanceService`.
6. A `BillingRun` record is created with all `BillingRunItem` results.

---

## Portal Finance Workspace

The Treasurer experience provides a full Finance workspace at `/club-os/finance/`. Sub-sections:

| Path | Purpose |
|---|---|
| `/club-os/finance` | Finance dashboard |
| `/club-os/finance/invoices` | Invoice list |
| `/club-os/finance/invoices/new` | New invoice |
| `/club-os/finance/invoices/bulk` | Bulk invoice creation |
| `/club-os/finance/payments` | Payment list |
| `/club-os/finance/outstanding` | Outstanding balances |
| `/club-os/finance/billing-schedules` | Billing schedule management |
| `/club-os/finance/billing-schedules/new` | New billing schedule |
| `/club-os/finance/billing-schedules/edit` | Edit billing schedule |
| `/club-os/finance/fee-rules` | Fee rule management |
| `/club-os/finance/discount-policies` | Discount policy management |
| `/club-os/finance/billing-runs` | Billing run history |
| `/club-os/finance/reports` | Finance reports |

---

## Request Actions

All Finance mutations are handled by `FinanceAdminRequestHandler` via `admin_post_iexel_finance_{action}` hooks.

---

## Status

**MVP Complete.** Core invoice, payment and billing schedule workflows are implemented. Export functionality (`iexel_export_finance`) is declared but not yet implemented.
