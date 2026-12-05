# Accelerated Batch 005C-R1 development handover

5 December 2026

## Status

The Product Owner confirmed **12/12 targeted Academy physical checks passed** across the six original functional and six final checks. The sibling-discount reason textarea visibility defect is resolved. The Product Architect authorised the selective source checkpoint. Batch 005C-R1 closes on verified push of both source commits. The separate compatibility recovery package remains applicable. Batch 005C remains closed, Batch 005 remains open, all 13 [integrated physical cases](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) remain open and automated Academy billing remains paused.

| Repository | Branch | Verified local and remote HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `f88243156a13fd1a460ebb90fdd01750383f36ae` |
| Documentation baseline | `docs/registration-package-step-validation` | `f6520390e505d657286a1872559abe23f9f29dc6` |

This handover is part of the documenting commit. The closure verification receipt records its final local and remote SHA after push.

The Product Owner confirmed that a configured eligible 40% membership policy already discounts the cheaper £25 Training Only charge in a £45 + £25 household. This batch is limited to Registration Package drafts. Membership calculation, one-off charging, recurring billing, registration pathway configuration and role permissions remain on their accepted paths.

## Treasurer workflow

The Treasurer explicitly selects a saved percentage policy on the invoice and requests a preview. The policy must be active on the club-local date, belong to the invoice Season, cover Registration package base charges, produce a positive discount and have no Fee Rule restrictions. The frozen package has no Fee Rule identity. The action shows how to configure a policy in Finance → Discounts when none qualifies. The Treasurer configures policies explicitly. The hard-coded 25% offer has been removed.

The quote uses the frozen initial-registration or post-registration arrangement snapshot. It prices the base in pence and retains all original extra prices. The same quote determines the displayed amount and button, confirmation hash and audit. The write rechecks the invoice, source snapshot and saved policy under transaction locks. It also checks the existing Treasurer authority, current site, route, nonce, reason and explicit confirmation. A same-quote retry leaves one discount and one event. The invoice remains in draft.

The form states the minimum number of eligible children and requires Treasurer verification and attestation. The action records that attestation, reason, actor, applied rate, base, amount and policy snapshot. The reason is audit evidence. The workflow does not independently evaluate family relationships. Previously applied legacy 25% and managed discounts are read from their stored financial line and approval audit. Subsequent edits and archiving do not reprice them.

## Presentation

- Eligible Fee Rule checkboxes and labels align at 390px and desktop.
- Shared Finance summaries show canonical Season names.
- Affected Fee Rule, Discount Policy and Billing Schedule displays use UK dates. Native date inputs retain their normal ISO values.
- Attention Required renders a beneficiary name once and retains the exclusion reason and action.
- Income Source Breakdown uses **Share (%)** and retains the original values and desktop layout.

[Mobile quote](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/screenshots/mobile-policy-quote.png) · [Desktop quote](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/screenshots/desktop-policy-quote.png) · [Mobile Fee Rule options](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/screenshots/eligible-fee-rules-390.png) · [Attention Required](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/screenshots/attention-required.png) · [320px Income Source Breakdown](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/screenshots/income-share-320.png)

## Local validation

- **30 native WordPress checks.** Includes 25%, 10% and 40% rates, date/Season/scope and status filters, ordinary and post-registration snapshots, £120 base plus £15 extras, missing or changed policy, stale quotes, reasons and attestation, historical authority and the £60 mixed-membership regression. [Native results](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/NATIVE-REGRESSION.txt)
- **21 authenticated Chromium checks** on R1. Covers the actual picker and authorisation routes, no-policy and history views, stale submissions, route mismatch, Parent denial and 320px, 390px and desktop presentation. An independent rollback browser run reproduced both downgraded behaviours. [Browser results](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/BROWSER-WORKING-RESULTS.json) · [Attention Required](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/BROWSER-EXCLUSION-RESULTS.json) · [Rollback browser](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/BROWSER-ROLLBACK-RESULTS.json)
- Two independent native connections used the same quote concurrently and persisted one discount line and one audit. A two-site WordPress run denied the home Treasurer's quote and write on the foreign club, even when given the home context. Across application, downgrade and re-upgrade, paid and issued history, allocations, Registration snapshots and billing runs retained their fixture bytes. No issue or collection occurred. [Concurrency](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/CONCURRENCY.txt) · [Multisite](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/MULTISITE.txt) · [Pre-rollback integrity](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/PRE-ROLLBACK.txt)
- PHP lint and both Git whitespace checks passed. The sibling-policy foundation passed 99 assertions and Treasurer Finance Overview passed 121. The historical BILL-02 native tests for the retired fixed-rate entry point remain reference evidence for the 005C baseline. The R1 fixture exercises the managed replacement. [Sibling foundation](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/SIBLING-FOUNDATION.txt) · [Finance Overview](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/FINANCE-OVERVIEW.txt) · [PHP lint](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/PHP-LINT.txt)

## Same-database rollback gate

The retained exact 005C runtime preserved the managed invoice lines, discount audit, issued history, payments and allocations. It restored the hard-coded 25% offer on an unapplied draft and omitted the package-discount panel for R1 10% and 40% decisions. The invoice line remained visible. The downgrade triggered no financial execution. Reinstalling the locally verified R1 runtime on the same database restored managed history and fresh policy selection, with the same financial rows.

The immutable 005C candidate remains preserved, SHA-256 `b65b02750aad32211267ceb96becda60935bc0f5e0c9b013905f1d02e67b4658`. An unrestricted same-database rollback to it is unsafe for this feature. Use the separately validated compatibility recovery runtime below for authorised same-database recovery. [Native rollback](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/ROLLBACK-NATIVE.txt) · [Re-upgrade](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/REUPGRADE.txt) · [Restored offer evidence](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/screenshots/rollback-legacy-offer.png)

## Recovery compatibility checkpoint — 5 December 2026

The Product Architect accepted the R1 implementation for review. A separate recovery runtime now passes the local same-database rehearsal. The exact original 005C ZIP remains historical. The compatibility archive below is the recovery target for an authorised rollback from R1 and its final visual correction.

The recovery archive is built from the sealed 005C runtime and changes four files only. `FinanceRepository.php` validates the frozen package source and displays the saved rate and amount from the approval audit and matching invoice line. The repository and `FinanceService.php` deny all new package-discount writes. `FinanceAdminRequestHandler.php` returns a recovery hold for an authorised direct submission. `PortalFinanceWorkspacePage.php` displays recorded decisions and guidance for unapplied drafts. The recovery runtime retains its four-file scope and its original SHA-256. The original R1 ZIP is preserved as the accepted installation baseline.

The same database progressed from exact 005C through exact R1, recovery and exact R1 again. Recovery displayed managed **10%, 25% and 40%** authorisations and distinguished the earlier legacy 25% approval. An edited policy and an archived policy had no effect on recorded amounts. The held draft had no quote or apply action. Real old and new form submissions both received HTTP 503 under the Treasurer session. The wrong Finance route and WordPress Admin endpoint denied direct submission, and the Parent route returned 403. A native two-site rehearsal denied foreign-club access. Reinstalled R1 accepted a new explicit managed authorisation and kept the invoice in draft. [Authenticated browser results](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/BROWSER-COMPATIBILITY-RESULTS.json) · [Native recovery integrity](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/RECOVERY-AFTER-REQUESTS.txt) · [Re-upgrade](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/FINAL-INTEGRITY.txt) · [Multisite](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/MULTISITE.txt)

All 20 tracked table fingerprints matched across the recovery and pre-write re-upgrade. They include package snapshots, issued history, managed lines and audits, payments, allocations, policies, schedules and Billing Runs. The rehearsal also retained the new Person and Team, £16 unrelated draft, and £6 offline receipt and allocation recorded after upgrading to R1. The only later financial changes were the line and audit for the explicit authorised re-upgrade action and its existing invoice update. There was no automatic issue, payment collection, billing execution or mail. Cron and external transport were blocked in the owned fixture. [Activity after R1](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/POST-R1-ACTIVITY.txt) · [Final fingerprints](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/FINAL-INTEGRITY.txt)

**Recovery package.** `iexel-club-os-ACCELERATED-BATCH-005C-R1-COMPAT-ROLLBACK-ACADEMY.zip` contains **2,470 files**, **11,926,992 bytes**, SHA-256 `9a7146a33beead2ec747ac3cef875f6073681881d7de69322eaa239f459f907a`. Schema `2026.12.4` and data `2026.10.4` carry forward. The recovery runtime passed 29 package completeness and 1,323 case-sensitive autoload checks. The remaining 2,466 members match sealed 005C byte for byte. [Recovery ZIP](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/iexel-club-os-ACCELERATED-BATCH-005C-R1-COMPAT-ROLLBACK-ACADEMY.zip) · [Runtime manifest](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/RUNTIME-MANIFEST.json) · [Reproducible patch](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/RECOVERY-COMPATIBILITY.patch) · [Patch inputs and file hashes](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/RECOVERY-PATCH-INPUTS.json) · [Reproduction script](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/reproduce-recovery.py) · [Preservation](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/PRESERVATION.json)

### Recovery operating instructions

1. Obtain separate operational approval. Place the site in a controlled maintenance window. Confirm a fresh restorable files and database backup, verify the R1 and recovery hashes and keep automated billing paused.
2. Replace the plugin runtime with the exact compatibility ZIP using the approved package replacement procedure. Keep the live database and its subsequent activity. Do not uninstall the plugin or restore an older database for routine recovery.
3. Before reopening access, confirm recorded managed decisions and full-price extras, one unapplied draft with the recovery hold, a denied package authorisation request, and representative unrelated records. Keep a draft awaiting a package discount unissued while recovery is active.
4. When cleared to return to R1, take a fresh backup, reinstall the authorised R1 candidate against the same current database, check the managed history and obtain a fresh quote before any explicit approval. Automated billing stays paused. Use the original 005C archive only as the sealed historical baseline.

The recovery ZIP was reproduced byte for byte. The original 005C and R1 archives, all 11 protected paths, all 149 historical archives, the committed NOTIFY-004B baseline and unrelated working-tree content were verified. Both original indexes and the detached recovery index are empty. The prior recovery rehearsal ran only in isolated WordPress. All 13 integrated physical cases remain open. [Owned fixture shutdown](../../../../../../worktrees/accelerated-batch-005c-r1-recovery-evidence/DISPOSABLE-TEARDOWN.txt)

## Review package and exact inventory

The retained R1 archive was originally produced for local review and was later approved for Academy installation. It contains **2,470 runtime files** and **11,930,030 bytes**, SHA-256 `27a429623386abf7215728a6d93b7e232a713f70765324801b16c1f7cc507c26`. Schema `2026.12.4` and data `2026.10.4` carry forward. The archive, CRC, runtime manifest and isolated installation bytes matched. Completeness passed 29 checks and case-sensitive autoload passed 1,323 checks. [Local review ZIP](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/iexel-club-os-ACCELERATED-BATCH-005C-R1-LOCAL-REVIEW.zip) · [Manifest](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/RUNTIME-MANIFEST.json) · [Exact 14-path runtime inventory](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/PACKAGE-VERIFICATION.json) · [Package completeness](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/PACKAGE-COMPLETENESS.txt) · [Case-sensitive autoload](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/PACKAGE-CASE-AUTOLOAD.txt)

Documentation changes are this dated handover and the selective 005C-R1 block in the development backlog. All 11 protected paths, 149 historical archives, excluded working-tree files, unrelated backlog hunks and recovery ZIPs were verified. The ZIP includes the committed NOTIFY-004B visibility baseline. The local review checkpoint recorded empty indexes. [Preservation](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/PRESERVATION.json) · [Owned fixture shutdown](../../../../../../worktrees/accelerated-batch-005c-r1-evidence/DISPOSABLE-TEARDOWN.txt)

## Original physical acceptance guidance

1. As Treasurer, select an eligible 25%, 10% or 40% policy on authorised initial and post-registration fixtures. Confirm the preview shows the correct base, discount and full-price extras. Verify an ineligible or absent policy cannot be applied.
2. On an approved draft only, record a reason and attest to eligibility. Confirm one discount and one approval in the draft. Verify an edited or archived policy needs a new quote and that existing recorded discounts remain readable.
3. On mobile and desktop check checkbox alignment, Season names, UK dates, one name per Attention Required item and **Share (%)**. Confirm the £45 + £25 eligible membership preview remains £60.
4. Confirm the verified recovery ZIP is available before starting Academy physical acceptance. Keep automated billing paused.

The Product Owner reported six functional passes on the preceding R1 installation. At that point, the backup from before the preceding update was retained. For the final candidate, the Product Owner confirmed a fresh restorable current-state backup and confirmed verification and installation of the exact approved ZIP (F01 and F02).

## Final visual correction

The sibling-discount reason textarea on a registration-generated draft invoice now uses the shared Club OS field styling, including a visible default border, label spacing, responsive width and the existing keyboard focus indicator. The reason constraints and Treasurer authorisation remain in place. The candidate differs from R1 in one PHP template. Its other 2,469 runtime files match the retained R1 ZIP.

**Final Academy candidate.** `iexel-club-os-ACCELERATED-BATCH-005C-R1-FINAL-ACADEMY.zip` contains **2,470 runtime files**, **11,930,038 bytes**, SHA-256 `fdba6ba26b4160bec37dfdae72afc63241adc350719a29febe6146b78045ba59`. PHP syntax, package completeness (29/29) and case-sensitive autoload (1,323 checks) passed. The exact ZIP was tested in isolated authenticated WordPress at 390px and 1,280px. Unfocused, keyboard-focused and populated states passed, as did reason validation and authorisation. [ZIP](../../../../../../worktrees/accelerated-batch-005c-r1-final-evidence/iexel-club-os-ACCELERATED-BATCH-005C-R1-FINAL-ACADEMY.zip) · [Runtime manifest](../../../../../../worktrees/accelerated-batch-005c-r1-final-evidence/RUNTIME-MANIFEST.json) · [Package receipt](../../../../../../worktrees/accelerated-batch-005c-r1-final-evidence/PACKAGE-VERIFICATION.json) · [Browser results](../../../../../../worktrees/accelerated-batch-005c-r1-final-evidence/BROWSER-FINAL-RESULTS.json)

The unchanged compatibility runtime displayed the managed approval, held an unapplied draft, and blocked the captured authorisation request. Reinstalling the corrected candidate restored managed quotes on the same database. All 20 tracked financial and unrelated table fingerprints matched across recovery and reinstallation. [Compatibility recheck](../../../../../../worktrees/accelerated-batch-005c-r1-final-evidence/AUTHENTICATED-REGRESSION.txt)

### Final Academy physical acceptance

| Case | Product Owner result |
| --- | --- |
| F01 · Fresh restorable backup | Passed |
| F02 · Verify and install final ZIP | Passed |
| F03 · Web Push remains On | Passed |
| F04 · Eligible registration draft invoice | Passed |
| F05 · Reason textarea visibility | Passed |
| F06 · Mobile presentation | Passed |

All 13 integrated physical acceptance cases remain open in the formal register, including the broader communications checks. Automated Academy billing remains paused. Production release requires separate authorisation. The Product Owner considers the Treasurer functionality sufficient for MVP. Further Treasurer feature expansion is deferred until post-MVP.

Batch 005 remains open. Batch 005D (Your Finance) is the next planned development task, subject to reconciliation with the authoritative roadmap and separate Product Architect authorisation.
