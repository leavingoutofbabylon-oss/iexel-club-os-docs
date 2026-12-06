# Batch 005D Your Finance implementation handover

6 December 2026 · FIN-MYFINANCE-001 · Academy MVP

## Final presentation and exact release checkpoint

The Product Architect accepted all 16 requirements at the local technical implementation checkpoint and authorised the final presentation and bounded recovery preparation. **FIN-MYFINANCE-001 remains APPROVED — OUTSTANDING** pending release approval, Academy physical acceptance and repository closure. The release checkpoint below supersedes the proposed packaging and recovery steps in the preserved implementation record.

- The personal invoice labels an explicitly self-attributed line **Personal Charge**. Stored beneficiary names remain visible where the existing attribution allows them. Unassigned or indeterminate adult lines use **Invoice Charge**. The active Parent workspace retains the existing Family Charge and Family Discount treatment.
- The signed Club Adjustments amount uses the existing light foreground on the midnight-blue card. Sampled contrast was 18.60:1. At 320px the status badge sits below the invoice reference. Standard references occupied one line. A representative longer reference wrapped without horizontal overflow. The desktop layout and existing Parent template geometry were preserved. [Final presentation evidence](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/FINAL-PRESENTATION-BROWSER.txt)
- The PWA service worker was the one additional authorised compatibility path. Before the correction the sealed S1/S2 worker dropped the typed reminder destination. The candidate and recovery workers retain the destination on tap and keep the original Finance notification text and per-invoice tag. The first generated candidate remains retained as evidence. The two release-review files are the ZIPs in the `final` folder. [Exact service-worker validation](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/EXACT-WORKER-VALIDATION.txt)

| Purpose | Runtime files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| [Your Finance Academy candidate](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/final/iexel-club-os-ACCELERATED-BATCH-005D-YOUR-FINANCE-ACADEMY.zip) | 2,474 | 11,940,034 | `e3db4067f778be04823dfe5a80999ebb5468175b1bd93d839ad279800f570fe6` |
| [Your Finance compatibility recovery](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/final/iexel-club-os-ACCELERATED-BATCH-005D-YOUR-FINANCE-COMPAT-ROLLBACK-ACADEMY.zip) | 2,471 | 11,933,556 | `57a322e921ee47fd527d7a15abd787e5c8b5baa5eaf885e3f11b678f6810913a` |

The candidate uses the 20 approved runtime paths and the service worker correction. The recovery adds four compatibility edits to the exact S1/S2 Academy runtime. It recognises neutral reminder email links and the typed destination without installing Your Finance. Authenticated Parents and adults with an existing S1/S2 workspace can reach the existing member Finance view from the neutral link. A typed reminder rechecks canonical Adult identity and exact debtorship and opens the original invoice. The unmodified S1/S2 runtime returned 404 for the new email landing and 403 for typed taps. Existing issued-invoice and legacy reminder routes remained usable.

The final rehearsal used one retained database across accepted S1/S2, final candidate, designated recovery and the identical candidate. The 32 fingerprints matched at runtime swaps. Authorised queue activity advanced the original job and normal worker health metadata. Unrelated Finance, identity, Registration, Web Push preferences and subscriptions were preserved. Scheduled billing remained held. No provider connection, live payment or real communication was made. Schema remained `2026.12.4` and data version `2026.10.4`. [Final rehearsal and commands](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/RELEASE-VALIDATION.md)

The earlier S1/S2 security-patched registration compatibility artifact remains the separate 005C-R1 recovery option with the established package discount hold. It predates the reminder route and typed tap. An active PWA worker update and physical device verification are still required. During Your Finance recovery the limited Training Member workspace is unavailable, and the pre-existing Finance overview remains GBP-oriented. Exact typed invoice links retain the existing member detail for eligible S1/S2 accounts. See the [Academy installation and physical acceptance guide](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/ACADEMY-INSTALLATION-AND-PHYSICAL-ACCEPTANCE.md) before any approved replacement.

Both repository HEADs and indexes remain as recorded below. The [release preservation receipt](../../../../../../worktrees/accelerated-batch-005d-your-finance-release-evidence/FINAL-RELEASE-PRESERVATION.json) records the precise changes since implementation review. All 13 integrated physical cases remain open. Automated Academy billing remains paused, production deployment remains unauthorised, and the previously waived Academy identity assessment remains unexecuted. Batch 005E remains separate.

## Executive status

The approved personal Finance experience is implemented locally. Eligible adults can open a private overview, see commitments and payments, browse owned invoices and continue through the existing member payment flow. **FIN-MYFINANCE-001 remains APPROVED — OUTSTANDING** pending Product Architect review, the exact-package release and recovery checkpoint, and Product Owner physical acceptance. D0 discovery is accepted. The S1/S2 closure remains the authorised application and documentation baseline. The batch scope still excludes Shared Family Finance and further Treasurer features. [Accepted S1/S2 handover](DEVELOPMENT_HANDOVER_2026-12-06-BATCH-005D-S1-S2-CLOSURE.md)

## Starting and final repository position

| Repository | Existing branch | Starting and final local and upstream-tracking HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `77f055bd07a6ae8dd9c4773385b8b1dcc9b9f3de` |
| Documentation | `docs/registration-package-step-validation` | `03a648b1a6d11a8a49a43a4fdb0c45d4ac77dd63` |

Both starting indexes were empty. The application had one tracked edit and three untracked paths. Documentation had seven tracked edits and two untracked paths. These matched the final S1/S2 closure receipt. Both indexes remain empty and the existing content is preserved. The authorised backlog note is a reversible insertion into a pre-existing modified document. The [preservation and Git inventory](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/FINAL-PRESERVATION.json) lists each retained and new path, checksum and status. It verifies the 11 protected paths, 149 historical archives, prior Finance packages, original security evidence and both accepted S1/S2 packages.

## Requirements and local acceptance

| ID | Implemented scope and local evidence |
| --- | --- |
| YF-01 | Private `/club-os/your-finance/` overview using the shared portal shell and protected route registration. Authenticated HTTP observed private, no-store and noindex headers. |
| YF-02 | Permanent menu entry for eligible adults. Authenticated staff and confirmed-adult empty ledgers and desktop/mobile Player menu paths passed. |
| YF-03 | Canonical active Adult, current WordPress actor and supported standalone context. Fresh account-link check retains unique legacy forward-only links. Existing S1/S2 denial and eligibility checks passed. |
| YF-04 | Owner derives from the trusted server context. The provider, legacy detail and payment action enforce exact debtor ownership. Unrelated, draft and cancelled detail calls deny access. |
| YF-05 | Outstanding and overdue totals, invoice counts, latest payment and next due. Canonical calculations passed mixed currency, allocations and applied/unallocated credit cases. |
| YF-06 | Open and historical invoice sections have separate pagination, with stable issue date and descending ID order. A ledger with 506 visible invoices returned its oldest invoices on page 51. |
| YF-07 | Reuses `/club-os/parent/invoices/{id}/`. The trusted active workspace supplies the heading, current menu item and return link. Existing detail and return URLs remain valid. |
| YF-08 | Reuses allocated payment history and member-safe adjustments. Latest payment and its unallocated portion are separately labelled. No unallocated amount is netted against invoice balances. |
| YF-09 | Reuses frozen bank instructions, reference, existing nonce-bound SumUp checkout and return. GBP-only provider availability and disabled configuration checks passed. Existing provider-backed settlement semantics are retained. |
| YF-10 | Issued invoice email and prior Push detail links retain their destinations. New reminder emails and newly queued reminder Push taps use the authenticated workspace-aware landing. Transport and routing doubles passed. Physical device delivery remains open. |
| YF-11 | Distinct empty, settled history, no outstanding, no upcoming and payment-method-unavailable messages passed. |
| YF-12 | Canonical role switching, personal ownership and navigation passed for Parent/Treasurer and the tested adult workspaces. Competitive Players retain the existing Player workspace. Training Member and retained former-member contexts were verified without artificial assignments. |
| YF-13 | Active Parent retains Family Finance, household framing, child attribution, allocations and existing Parent Home entry. Existing Parent regression suite passed. |
| YF-14 | Shared adult identity, staff privilege and Guardian designation grant no inheritance of another Person's invoices. Historical debtor and relationship-change regression checks passed. |
| YF-15 | Real Chromium portal and invoice pages verified at 1,440px, 390px and 320px. Shared desktop/mobile menu click-through worked, with no page-level horizontal overflow or clipped summary values. Installed-device acceptance remains open. |
| YF-16 | Finance, identity, Registration and Web Push fingerprints remained equal across the new HTTP journeys. Schema `2026.12.4` and data `2026.10.4` stayed at the accepted versions. |

## Identity, workspaces and financial behaviour

The private route and menu use `MemberFinanceAccess::allows_personal()`. It verifies the authenticated WordPress actor, standalone installation, non-preview context and the accepted fresh Adult/account-link boundary. Stale, inactive, unknown, youth, revoked, duplicate, competing and reverse-conflicting identities remain denied. An administrator requires the same exact active Adult identity as any other member. The existing shared invoice provider and payment handler still independently check the canonical debtor for each invoice.

The limited Training Member context resolves an active episode in the current Season, or a past episode plus owned, member-visible invoice history. Ended members can retain both outstanding and settled history. A former member with no history and no other workspace gains no retained workspace. The limited workspace uses the existing role switcher, portal shell and account controls. It has no Player Development, match, squad, coaching or operational Finance navigation. Existing competitive Player resolution and permissions still apply to legitimate assignments.

Personal invoice reads use bounded database batches ordered by issue date and ID, with exact server-derived debtor selection. The overview uses the immutable Invoice calculations for lines, discounts, balances, allocations, adjustments, waivers and overdue status. It groups amounts by stored currency. The earliest valid date from today onwards determines next due, with balances on that date grouped by currency. Overdue balances are separate. Internal Treasurer notes and audit records stay out of the member projection.

The old invoice template renders both Family Finance and Your Finance using the active workspace. Existing member lines, child attribution where applicable, invoice payment history and applied adjustments remain available. The configured payment action uses the existing nonce and payment handler. A GBP-only SumUp checkout is unavailable for a different stored currency. The accepted baseline reproduced stale “Payment Processing” on an already-settled checkout return. The revised notice derives from the latest persisted attempt for the authorised invoice. A query flag by itself cannot assert a successful payment. Provider verification, settlement, reconciliation and return URLs retain the existing path.

New reminder emails use the neutral “View club finances” link. New reminder Push jobs retain the existing Finance notification category, invoice reference, dedupe keys and recipient selection, with a distinct reminder destination that rechecks the original debtor. Previously delivered Finance Push details and invoice email URLs retain the legacy detail route. Legacy reminder links resolve through the current authenticated workspace. Active Parent routes into Family Finance and other eligible adults see Your Finance. Reminder scheduling, cooldowns and channels remain in place.

## Validation and evidence

The disposable install restored the exact sealed S1/S2 runtime, then overlaid 20 authorised runtime paths. The sealed NOTIFY-004B-excluded file was retained. WordPress, MySQL, the HTTP test client and Chromium ran against loopback fixtures with external payment transport blocked or doubled and mail intercepted. Subprocess exit codes and counts are recorded in the [validation command register](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/VALIDATION.md).

- [Focused WordPress HTTP checks](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/single/YOUR-FINANCE-HTTP.txt) and [native ledger and workspace evidence](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/single/YOUR-FINANCE-NATIVE-FINAL.txt).
- [Desktop overview](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/screenshots/desktop-overview.png), [desktop invoice](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/screenshots/desktop-invoice.png), [390px overview](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/screenshots/mobile-overview-390.png), [320px overview](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/screenshots/mobile-overview-320.png) and [320px invoice](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/screenshots/mobile-invoice-320.png).
- [Independent standalone checks](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/network/INDEPENDENT-STANDALONE.txt), [unsupported deployment checks](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/network/UNSUPPORTED-DEPLOYMENT.txt) and [financial settlement regression](../../../../../../worktrees/accelerated-batch-005d-your-finance-evidence/single/SETTLEMENT.txt).

The existing historical validator limitations and the Academy-specific identity assessment waiver remain as recorded in the S1/S2 closure. Local evidence uses synthetic identities. The physical device, provider and integrated pilot gates remain separate.

## Application inventory

| File | Scope |
| --- | --- |
| `app/core/Communications/PushAutomaticNotificationDispatcher.php` | Use the member reminder destination for new manual and overdue Finance jobs. |
| `app/core/Communications/PushDeliveryQueue.php` | Recognise the reminder destination in the existing queue. |
| `app/core/Communications/PushPilot.php` | Recheck the original debtor and resolve reminders to the member Finance landing. |
| `app/core/Communications/PushPilotController.php` | Use the queue destination allowlist for authenticated taps. |
| `app/core/Experience/MemberExperienceResolver.php` | Resolve current and eligible historical Training Member context from canonical records. |
| `app/core/Experience/MemberExperienceRole.php` | Add the limited workspace identifier and display label. |
| `app/core/Experience/MemberExperienceService.php` | Place the personal menu item and active state in the shared navigations. |
| `app/core/Finance/FinanceRepository.php` | Iterate the debtor's visible invoices in stable batches and support received-only payment lookup. |
| `app/core/Finance/Invoice.php` | Share the member-visible lifecycle predicate between read paths. |
| `app/core/Finance/InvoiceNotificationService.php` | Use a neutral workspace-aware link for new reminder emails. |
| `app/core/Finance/MemberFinanceAccess.php` | Apply the accepted canonical boundary to current standalone personal access. |
| `app/core/Finance/ParentFinanceRequestHandler.php` | Apply the existing provider's GBP currency boundary at initiation. |
| `app/core/Finance/ParentInvoiceDetailProvider.php` | Preserve owner and adjustment checks. Apply personal payment-instruction handling and canonical payment-date fallback. |
| `app/core/Finance/PersonalFinanceProvider.php` | New owner-only overview and pagination projection. |
| `app/core/Portal/MemberFinanceUrl.php` | New canonical neutral overview URL. |
| `app/core/Portal/PortalRouter.php` | Register and independently authorise private overview, Training Member and legacy Finance journeys. |
| `app/core/Release/ReleaseRouteInventory.php` | Record the new private route boundaries. |
| `app/core/UI/Pages/PortalParentInvoiceDetailPage.php` | Reuse existing invoice presentation with workspace framing, real payment options and persisted checkout feedback. |
| `app/core/UI/Pages/PortalPersonalFinancePage.php` | New responsive overview using the established Finance components. |
| `assets/css/member-experience.css` | Apply scoped personal Finance styles and keyboard focus. |
| `tools/validate-notify010a-finance-and-shop-notifications.php` | Add reminder and preserved issued-link assertions to the existing validator. |
| `tools/validate-parent-family-finance.php` | Extend the offline WordPress translation double for the shared template. |

Documentation changes are this handover, one selective Development Backlog entry, and additions to the Portal Route Reference and Module Status. Unrelated local edits and protected diagnostics remain unstaged.

## Original implementation-stage package and recovery proposal

1. After Product Architect approval, assemble one binary-safe candidate using the exact accepted S1/S2 runtime as input and the verified 20-path application overlay. Exclude tools, local NOTIFY-004B, synthetic fixtures, evidence and private material. Record the complete runtime manifest, SHA-256, case-sensitive autoload and package checks.
2. Rehearse S1/S2 → Your Finance → S1/S2 → identical Your Finance on one retained, disposable database. Capture financial, identity, registration, notification and version fingerprints at each boundary. Include new and historical invoices and controlled reminder records. Verify reads and authorised checkouts with sandbox doubles. Preserve intervening authorised activity across each runtime swap.
3. Explicitly test retained links and any pending or delivered reminders. The unmodified S1/S2 runtime lacks the new Your Finance route and typed reminder tap. Those endpoints require compatibility treatment or an approved temporary operating instruction if recovery is needed after new reminders have been sent. Keep the prior issued invoice URLs and established recovery expectations in the rehearsal. Do not certify exact-package compatibility from this source checkpoint.
4. Preserve the designated security-patched compatibility recovery package and its package-base discount-authorisation hold. It is the recovery option for the earlier 005C-R1 compatibility issue. For a Your Finance-only rollback, the immediate comparison is the Academy-accepted S1/S2 candidate. Both packages remain unchanged. Verify a fresh matching restorable backup, retain the current database for a runtime-only swap and verify the invoice and payment journeys after any approved operation. [Sealed package identities and prior recovery restrictions](DEVELOPMENT_HANDOVER_2026-12-06-BATCH-005D-S1-S2-CLOSURE.md#runtime-and-recovery)

## Original implementation-stage physical acceptance proposal

After package and recovery approval, use existing fictional fixtures and the current deployment checklist.

1. Open Your Finance from the actual menu on desktop and an installed mobile PWA. Check an eligible Adult Player or staff account with no invoices and a linked Treasurer with separate operational Finance and personal Your Finance.
2. Switch a multi-role adult between Parent and Treasurer. Confirm Family Finance and its existing Parent Home entry, child attribution and invoice history, then confirm the same owned detail URL uses personal framing when back in Treasurer. Try the standard unrelated invoice and child-preview denial cases.
3. Check active Training Member without a Team Assignment, former Training Member with outstanding or settled history and a normal Player with a competitive assignment. Verify limited navigation and permitted invoice history without sporting access.
4. Check outstanding and overdue counts, next-due aggregation, UK date presentation, separate currencies, history pagination and latest payment. Review at 390px and 320px, including visible focus and no horizontal clipping.
5. Open an owned invoice from its existing detail URL. Verify configured bank reference and instructions, no method when disabled, and the sandbox return and confirmation flow. Confirm that another adult's invoice is unavailable.
6. Check an authorised newly generated manual or overdue reminder in the approved test workflow and an existing invoice link. Verify login handling, role-aware landing and revoked-access denial. Confirm the physical PWA and Web Push preference remains correct. Real delivery needs its existing authorisation.

## Remaining release decisions

Product Architect implementation review is next, followed by authorisation for packaging and the exact-package recovery rehearsal. All 13 [integrated physical cases](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) stay open. Automated Academy billing stays paused. Production deployment remains unauthorised. Wider Batch 005 remains open and Shared Family Finance remains separately scoped to Batch 005E.
