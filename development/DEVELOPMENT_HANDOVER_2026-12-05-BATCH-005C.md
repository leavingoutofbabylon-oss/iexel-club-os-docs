# Accelerated Batch 005C development handover

5 December 2026

## Development position

The Product Owner approved D4 on 5 December 2026 and confirmed 8/8 Academy physical checks the same day. The Product Architect approved functional acceptance after reviewing desktop and mobile Academy screenshots. FINANCE-UX-001 and D4 are implemented and accepted. FIN-031 is closed in documentation. Batch 004 is closed, Batch 005A is published, and Batch 005B is closed after 6/6 physical acceptance. Batch 005C closes upon verified push of both commits. Batch 005 and all 13 integrated physical cases remain open. Automated Academy billing remains paused and production release requires separate approval.

| Repository | Branch | Verified local and remote starting HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `f4560fe76aae4e8d9196198428a40e30839169f3` |
| Documentation | `docs/registration-package-step-validation` | `448085b1c5be66f429d1e9ca598148b25ea65afd` |

## Implemented scope

- **D4 and Shop Finance.** View all orders opens the read-only Treasurer directory. Its canonical filters are All, Awaiting payment, Paid, Cancelled and Exception. Payment checking is shown separately. Zero-value paid orders appear in the results and stay excluded from paid-sales totals. Order search, payment method, inclusive placement dates and pagination combine, and Clear resets them. The dashboard continues to report receipts by receipt date.
- **Navigation and settlement.** Existing detail actions still use the canonical settlement flow. All Orders and Orders Awaiting Payment keep independent origins. A detail return restores validated filters and page. Direct access has a safe internal fallback. The separate pending queue remains the settlement destination. Compact date controls, the Clear button, receipt confirmation checkbox and mobile actions use scoped styling.
- **Fundraising.** Treasurer Appeal, Secretary Fundraising and Treasurer Back My Game show known receipt methods or explicitly indicate when the method is missing. Pending preferences stay distinct from receipts. Appeal reversal history remains visible. Fundraising View Campaign buttons stay inside their cards.
- **Income Source Breakdown.** The mobile table fits its container and retains every income category, amount, share and total. Desktop uses its established layout.
- **FIN-031.** Closed in the backlog and requirement ledger. The Product Owner confirmed browser caret browsing on 5 December 2026. Existing text selection, keyboard behaviour and accessibility are retained.

## Local validation

- **Authenticated WordPress and Chrome.** Shop 32/32 and Finance 14/14 at 320, 390, 768 and 1,280 CSS pixels. Tests covered all canonical states, combined filters, second-page return, pending queue layout and navigation, paid and free records, receipt layouts, direct requests, route tampering, denial for Secretary, Committee, Coach, Welfare, Parent and Player, and both authorised campaign workspaces. Shop Finance still requires canonical Treasurer authority, including for club administrators. [Shop results](../../../../../../worktrees/accelerated-batch-005c-evidence/BROWSER-SHOP-RESULTS.json) · [Finance results](../../../../../../worktrees/accelerated-batch-005c-evidence/BROWSER-FINANCE-RESULTS.json)
- **Data and site isolation.** Fourteen native checks passed. Eight tables covering orders, line items, payments, allocations, invoices, fundraising, Back My Game and payment attempts retained identical fixture rows. Receipt-date totals, manual confirmation eligibility for pending and payment-checking orders, the paid-sales count, queue results and campaign totals matched the exact 005B runtime. A two-site WordPress test verified access to the home club and denial on the second club even with cached authority. [Native evidence](../../../../../../worktrees/accelerated-batch-005c-evidence/NATIVE-REGRESSION.txt) · [Multisite](../../../../../../worktrees/accelerated-batch-005c-evidence/MULTISITE.txt)
- **Existing validators, 354 assertions.** Treasurer Home and Finance Overview 121/121, Treasurer directory UX 35/35, Appeal access 48/48, Back My Game 56/56, Fundraising and Shop payments 54/54, manual Shop payments 40/40. The manual Shop payment fixture declares single-site WordPress behaviour, with its existing assertions preserved. PHP lint and both Git whitespace checks passed. [Finance Overview](../../../../../../worktrees/accelerated-batch-005c-evidence/validate-treasurer-home-and-finance-overview.php.txt) · [Manual Shop payments](../../../../../../worktrees/accelerated-batch-005c-evidence/validate-shop-pay-001-manual-payments.php.txt) · [PHP lint](../../../../../../worktrees/accelerated-batch-005c-evidence/PHP-LINT.txt)
- **Desktop containment source validator.** The previous no-change assertion rejected the five approved mobile CSS lines. Its replacement admits only the exact scoped block for Income Source Breakdown up to 640px and rejects other stylesheet hunks, including staged changes. Desktop breakpoint and metric contract checks remain. The standalone validator proceeds through 22 assertions and still stops at its separately recorded missing WordPress `get_user_meta()` stub. [Closure validation](../../../../../../worktrees/accelerated-batch-005c-evidence/CLOSURE-CONTAINMENT.txt) · [Stylesheet isolation](../../../../../../worktrees/accelerated-batch-005c-evidence/CLOSURE-CSS-ISOLATION.json)
- **Baseline exceptions.** The sparse Back My Game fixture emitted existing missing `lines` warnings for its empty frozen snapshots. Its method display passed and fixture rows remained intact. The Secretary People HME schema-order, Parent Family Finance aggregate stub, Treasurer Finance Relationships assertion 78 and eight Training Only registration-link exceptions remain recorded. PHPCS remains unavailable. DB-gated legacy validators require their designated environments. [005B handover](DEVELOPMENT_HANDOVER_2026-12-05-BATCH-005B.md)

[Desktop All Orders](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/all-orders-desktop.png) · [Mobile All Orders](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/all-orders-390.png) · [Mobile pending queue](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/pending-390.png) · [320px receipt confirmation](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/shop-receipt-320.png) · [320px Fundraising card](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/fundraising-320.png) · [320px Income Breakdown](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/income-breakdown-320.png) · [Desktop Income Breakdown](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/income-breakdown-1280.png) · [Secretary mobile receipts](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/secretary-appeal-390.png) · [Treasurer Appeal](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/treasurer-appeal-desktop.png) · [Back My Game](../../../../../../worktrees/accelerated-batch-005c-evidence/screenshots/back-my-game-desktop.png)

## Candidate and rollback

The 005C Academy candidate contains **2,470 runtime files** and is **11,927,418 bytes**. Its SHA-256 is `b65b02750aad32211267ceb96becda60935bc0f5e0c9b013905f1d02e67b4658`. It contains the committed 005B runtime plus 14 modified and two new runtime files. All archive CRCs, manifest hashes and isolated installation bytes matched. Package completeness passed 29/29 and case-sensitive autoload passed 1,323 checks. Schema `2026.12.4` and data `2026.10.4` carry forward. The committed notification-visibility blob is used in the archive. [Candidate ZIP](../../../../../../worktrees/accelerated-batch-005c-evidence/iexel-club-os-ACCELERATED-BATCH-005C-ACADEMY.zip) · [Manifest](../../../../../../worktrees/accelerated-batch-005c-evidence/RUNTIME-MANIFEST.json) · [Package verification](../../../../../../worktrees/accelerated-batch-005c-evidence/PACKAGE-VERIFICATION.json) · [Completeness](../../../../../../worktrees/accelerated-batch-005c-evidence/PACKAGE-COMPLETENESS.txt) · [Autoload](../../../../../../worktrees/accelerated-batch-005c-evidence/PACKAGE-CASE-AUTOLOAD.txt)

The Product Owner reported taking a fresh restorable backup before installing 005C. The retained candidate archive checksum was independently verified. The checksum of the package installed in Academy was not independently recorded. Keep automated Academy billing paused and retain the backup and recovery package.

The preferred rollback is the immutable 005B package, **2,468 files**, **11,923,553 bytes**, SHA-256 `18ab1fa2aa3a00d1ba83b38b6560d8577bb100150cd7d8920619d97a43fb33bd`. The rollback and re-upgrade passed against the same isolated database. The prior queue, totals and eligible receipt actions persisted. 005B removes the new directory and reverts the display corrections. Preserve the current database for a routine code rollback while retaining a matching verified backup. [005B rollback archive](../../../../../../worktrees/accelerated-batch-005b-evidence/iexel-club-os-ACCELERATED-BATCH-005B-ACADEMY.zip) · [Rollback check](../../../../../../worktrees/accelerated-batch-005c-evidence/ROLLBACK.txt) · [Re-upgrade check](../../../../../../worktrees/accelerated-batch-005c-evidence/REINSTATEMENT.txt)

Retain the R3 and R2 recovery evidence. R2 cannot enforce the R3 payment-month exclusion. Its exceptional use requires the matching restorable pre-R3 database backup, billing pause and authorised Finance reconciliation before any billable operations. The 005C disposable services were stopped after verification. [R3 recovery instructions](../../../../../../worktrees/accelerated-batch-005a-r3-evidence/ACADEMY-ACCEPTANCE-AND-RECOVERY.md) · [Fixture shutdown](../../../../../../worktrees/accelerated-batch-005c-evidence/DISPOSABLE-TEARDOWN.txt)

## Targeted Academy physical acceptance

5 December 2026 · **8/8 passed**

| Case | Physical check | Result |
| --- | --- | --- |
| C01 | Web Push remains On after installation | Passed |
| C02 | All Orders directory and status filters | Passed |
| C03 | Combined filters, Clear and order detail return navigation | Passed |
| C04 | Existing Orders Awaiting Payment queue | Passed |
| C05 | Campaign payment method presentation | Passed |
| C06 | Fundraising mobile card layout | Passed |
| C07 | Income Source Breakdown mobile layout | Passed with minor heading wrap |
| C08 | Shop Finance controls, receipt checkbox and mobile actions | Passed |

The Product Architect reviewed the mobile Income Source Breakdown, mobile order detail, mobile All Orders filters and results, and desktop All Orders directory. The final letter of Contribution wraps onto a separate line on mobile. The accepted runtime retains the heading and the observation is tracked in 005C-R1.

## Additional physical billing preview

Before installing 005C, the Product Owner reported an unsaved January 2027 billing-schedule preview on accepted 005B. The combined active playing audience used Junior Lion, Young Lion and Training Only together. Displayed charges matched the selected memberships, mixed charges grouped under one billing contact, missing billing contacts and applicable fees were excluded, and grouped beneficiary names appeared correctly. The preview showed 16 expected invoices, £770 gross, £18 discounts and £752 net. Two £45 Young Lion memberships received an £18 discount (£72 net). A £45 Young Lion and £25 Training Only household showed £70 with no discount. The Product Owner requires the cheaper eligible line to receive the configured discount when both qualify: 40% of £25 is £10, giving £60 net. Configuration, fee-rule eligibility and calculation logic remain possible causes. The cause has not been verified. This evidence covers preview only.

All 13 wider cases remain open, including actual recurring execution, invoice generation and duplicate-charge prevention. [Integrated acceptance register](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md#partial-physical-evidence-from-005b)

## Exact change inventory

| Repository | Change | File |
| --- | --- | --- |
| Application | Modified | `app/core/Fundraising/FundraisingOrderRepository.php` |
| Application | Modified | `app/core/Portal/PortalRouter.php` |
| Application | Modified | `app/core/Release/ReleaseRouteInventory.php` |
| Application | Modified | `app/core/Shop/ShopFinanceAccessPolicy.php` |
| Application | Modified | `app/core/Shop/ShopFinanceRepository.php` |
| Application | Modified | `app/core/Shop/ShopFinanceService.php` |
| Application | Modified | `app/core/Shop/UI/PortalTreasurerShopFinancePage.php` |
| Application | Added | `app/core/Shop/UI/ShopFinanceOrderNavigation.php` |
| Application | Modified | `app/core/Shop/UI/TreasurerShopRequestHandler.php` |
| Application | Added | `app/core/UI/Formatting/PaymentMethodLabel.php` |
| Application | Modified | `app/core/UI/Pages/PortalSecretaryFundraisingDetailPage.php` |
| Application | Modified | `app/core/UI/Pages/PortalTreasurerAppealCampaignPage.php` |
| Application | Modified | `app/core/UI/Pages/PortalTreasurerBackMyGameCampaignPage.php` |
| Application | Modified | `app/core/UI/Pages/PortalTreasurerFundraisingPage.php` |
| Application | Modified | `assets/css/member-experience.css` |
| Application | Modified | `assets/css/shop-finance.css` |
| Application | Modified, source only | `tools/validate-shop-pay-001-manual-payments.php` |
| Application | Modified, source only | `tools/validate-treasurer-desktop-finance-overview-containment.php` |
| Documentation | Modified, selective hunks | `development/CLUB_OS_DEVELOPMENT_BACKLOG.md` |
| Documentation | Modified | `development/BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md` |
| Documentation | Added | `development/DEVELOPMENT_HANDOVER_2026-12-05-BATCH-005C.md` |

The four pre-existing application paths, all nine pre-existing documentation changes including unrelated backlog hunks, all 11 protected paths and all 149 historical archives are covered by the checkpoint verification. NOTIFY-004B remains contained. Closure does not involve the original Synthetic environment or the Academy database. [Closure verification](../../../../../../worktrees/accelerated-batch-005c-evidence/CLOSURE-COMMIT-PUSH-VERIFICATION.json) · [Exact staged inventories and expected blob hashes](../../../../../../worktrees/accelerated-batch-005c-evidence/CLOSURE-STAGED-INVENTORIES.json)

## Next targeted correction — Accelerated Batch 005C-R1

- **Unified sibling discounts.** The Product Owner requires one consistent cross-package sibling discount result in recurring billing and one-off invoice creation. Cover eligible membership packages and other explicitly eligible charges, including football trips, with club control of eligibility. Use verified family relationships and distinct eligible beneficiaries. In the approved two-beneficiary scenario, discount the cheaper eligible line. Preserve historical financial records. Investigate the existing three-or-more-child policy semantics before proposing changes. Preview and generated invoices must agree.
- **Presentation.** Show the actual season name in place of Season 1. Use established UK date formatting on the identified billing-schedule and fee-rule displays. Remove duplicate player names in Attention Required exclusions. Correct the mobile Income Source Breakdown heading wrap. Proposed label: Share (%).

The complete original nine-item Finance UX submission and dated numbered audit source remain unrecovered. 005C-R1 and 005D implementation require separate authorisation. All 13 wider physical cases remain open. Automated Academy billing remains paused.
