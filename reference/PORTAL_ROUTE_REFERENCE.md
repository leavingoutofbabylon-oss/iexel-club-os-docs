# Portal Route Reference

**Source of truth:** `app/core/Release/ReleaseRouteInventory.php` and `app/core/Portal/PortalRouter.php`
**Last verified:** 2026-07-24

---

## Overview

All portal routes are prefixed `/club-os/`. Routes are registered as WordPress rewrite rules on the `init` hook and during plugin activation.

---

## Complete Portal Route Inventory

| Pattern | Purpose | Access boundary |
|---|---|---|
| `^club-os/login/?$` | Branded Club OS login | Public; WordPress authentication with nonce-protected POST mutations |
| `^club-os/?$` | Portal dashboard | Authenticated linked person and active experience role |
| `^club-os/player/stats/?$` | Player My Stats | Authenticated Player resolved from canonical experience context; request identity selectors are ignored |
| `^club-os/parent/stats/?$` | Parent preview My Stats | Authenticated Parent with an approved `preview_player_id` linked-child preview |
| `^club-os/([^/]+)/?$` | Portal section (generic) | Section-specific role, family, Team or audience boundary |
| `^club-os/coach/?$` | Coach experience | Active Coach role |
| `^club-os/treasurer/?$` | Treasurer dashboard | Linked Treasurer Person role plus `iexel_view_finance` |
| `^club-os/your-finance/?$` | Your Finance and authenticated reminder landing | Canonically linked active adult on standalone WordPress. Private, non-cacheable, exact personal debtor only. The active Parent workspace resolves to Family Finance. |
| `^club-os/training-member/?$` | Limited Training Member entry to Your Finance | Canonically linked adult with an active current Training Membership, or a past Training Membership and owned member-visible invoice history. |
| `^club-os/parent/finance/?$` | Family Finance and optional `shared_invoice` detail | Standalone, canonically linked adult Parent outside preview. Complete invoice, balance, contributor names and history require current invoice-wide authority. Restricted child charges remain in the authorised summary. |
| `^club-os/parent/invoices/([0-9]+)/?$` | Existing member invoice detail and payment return | Fresh account and exact recorded debtor. Uses the active workspace for navigation and return framing. |
| `^club-os/finance/(invoices(?:/(?:new|bulk))?|payments|outstanding|billing-schedules|fee-rules|discount-policies|billing-runs|reports)?/?$` | Treasurer Finance workspace | Treasurer entitlement plus granular Finance capability |
| `^club-os/teams/([0-9]+)/?$` | Team workspace | `can_view_team`; mutations require `can_manage_team` |
| `^club-os/teams/([0-9]+)/players/([0-9]+)/statistics/?$` | Player statistics | Team management plus stored Player-Team relationship |
| `^club-os/events/([0-9]+)/?$` | Event detail | Event audience or managed Team |
| `^club-os/events/([0-9]+)/attendance/?$` | Attendance register | `can_manage_team` |
| `^club-os/events/([0-9]+)/matchday/?$` | Matchday hub | `can_manage_team` |
| `^club-os/events/([0-9]+)/live/?$` | Live Match Mode | `can_manage_team` and supported Event type |
| `^club-os/events/([0-9]+)/report/?$` | Match report | `can_manage_team` and supported Event type |
| `^club-os/events/([0-9]+)/lineup/?$` | Match lineup | `can_manage_team` and supported Event type |
| `^club-os/events/([0-9]+)/goal/?$` | Goal attribution | `can_manage_team` and supported Event type |
| `^club-os/events/([0-9]+)/substitution/?$` | Substitution | `can_manage_team` and supported Event type |
| `^club-os/events/([0-9]+)/match-details/?$` | Match details | `can_manage_team` and supported Event type |
| `^club-os/events/([0-9]+)/audience/?$` | Event audience | `can_manage_team` |
| `^club-os/events/([0-9]+)/edit/?$` | Event edit | `can_manage_team` |

---

### Academy-accepted member payment entry points — 7 December 2026

Use the existing personal invoice route for the recorded debtor. Shared invoice returns use Family Finance and recheck the current grant. An authenticated, invoice-bound checkout submits `iexel_parent_finance_pay_online` through WordPress admin-post. Grant updates and recipient relinquishment use `iexel_family_finance_share` and `iexel_family_finance_relinquish` with their existing nonce, scope and permission checks. Receipt wording uses verified checkout evidence. The browser return cannot determine the payer. Treasurer payment lists and invoice and payment detail continue to use existing Finance capabilities. [Batch 005E closure](../development/DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005E-CLOSURE.md)

## Finance Sub-sections

The Finance workspace at `/club-os/finance/` provides the following sub-sections:

| Path | Section slug | Purpose |
|---|---|---|
| `/club-os/finance` | `finance` | Finance dashboard |
| `/club-os/finance/invoices` | `finance-invoices` | Invoice list |
| `/club-os/finance/invoices/new` | `finance-invoices-new` | New invoice |
| `/club-os/finance/invoices/bulk` | `finance-invoices-bulk` | Bulk invoice creation |
| `/club-os/finance/payments` | `finance-payments` | Payment list |
| `/club-os/finance/outstanding` | `finance-outstanding` | Outstanding balances |
| `/club-os/finance/billing-schedules` | `finance-billing-schedules` | Billing schedule list |
| `/club-os/finance/billing-schedules/new` | `finance-billing-schedules-new` | New billing schedule |
| `/club-os/finance/billing-schedules/edit` | `finance-billing-schedules-edit` | Edit billing schedule |
| `/club-os/finance/fee-rules` | `finance-fee-rules` | Fee rule management |
| `/club-os/finance/discount-policies` | `finance-discount-policies` | Discount policy management |
| `/club-os/finance/billing-runs` | `finance-billing-runs` | Billing run history |
| `/club-os/finance/reports` | `finance-reports` | Finance reports |

---

## Query Variables

The following WordPress query variables are registered by `PortalRouter::query_vars()`:

| Variable | Purpose |
|---|---|
| `iexel_club_os_portal` | Signals that this is a portal request (value: `1`) |
| `iexel_club_os_section` | The section slug |
| `event_id` | Event ID for event sub-pages |
| `team_id` | Team ID for team workspace |
| `person_id` | Person ID for person-scoped pages |
| `preview_player_id` | Player ID for statistics preview |

---

## Portal Page Class Mapping

| Section slug | Page class |
|---|---|
| `login` | `PortalLoginPage` |
| *(dashboard)* | Role-based (Parent/Player/Coach/Committee/Treasurer dashboard) |
| `coach` | `PortalCoachDashboardPage` |
| `treasurer` | `PortalTreasurerDashboardPage` |
| `finance*` | `PortalFinanceWorkspacePage` |
| `teams/{id}` | `PortalTeamsPage` |
| `events/{id}` | `PortalEventDetailPage` |
| `events/{id}/attendance` | `EventAttendancePage` (portal) |
| `events/{id}/matchday` | `MatchdayHubPage` |
| `events/{id}/live` | `MatchModePage` |
| `events/{id}/report` | `MatchReportPage` |
| `events/{id}/lineup` | `MatchLineupPage` |
| `events/{id}/goal` | `MatchGoalAttributionPage` |
| `events/{id}/substitution` | `MatchSubstitutionPage` |
| `events/{id}/match-details` | `PortalMatchDetailsPage` |
| `events/{id}/audience` | `PortalEventAudiencePage` |
| `events/{id}/edit` | `PortalEventEditPage` |
| `registrations` | `PortalRegistrationsPage` |
| `register` | `PortalRegistrationWizardPage` |
| `registration-status` | `PortalRegistrationStatusPage` |
| `registration-submitted` | `PortalRegistrationSubmittedPage` |
| `announcements` | `PortalAnnouncementsPage` |
| `committee` | `PortalCommitteeDashboardPage` |
