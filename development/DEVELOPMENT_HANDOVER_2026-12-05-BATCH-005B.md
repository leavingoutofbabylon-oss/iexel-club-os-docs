# IEXEL Club OS development handover — Accelerated Batch 005B

**5 December 2026 · Implementation and local validation complete · Academy physical acceptance 6/6**

## Scope and baselines

Batch 005B delivered full Secretary responsible billing contact designation and reassignment, plus the grouped billing preview correction. The Product Owner accepted both workflows. The Product Architect approved physical acceptance and the controlled source checkpoint. Batch 005A is committed and pushed. Batch 004 is closed, Batch 005 remains open, and all 13 [integrated physical cases](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) remain open. Existing fee, discount, invoice and permission policies carry forward.

| Repository | Branch | Verified pre-005B checkpoint HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `8dfd3bb26dbfb5b903bdd6e41c7dd1f505054e05` |
| Documentation | `docs/registration-package-step-validation` | `24e404502726aa17ea91a8da3e5d332b1b653d79` |

## Secretary and preview behaviour

- **People → Player → Guardian Links** shows a missing or current designation and lets a full Secretary choose an eligible existing Parent or Guardian. Youth Training Only and Match Player records use the same exact-child relationship path. The existing People profile reached after creation supplies a follow-up link. The action uses its own POST and Player/relationship-bound nonce, same-club authority and canonical adult/relationship checks. Existing transaction, row locks and activity audit preserve the designation. Treasurer uses the same persisted relationship. No account, new financial capability, shared family visibility or invoice access is granted.
- **Treasurer grouped preview** shows the beneficiary once. A charge with the exact generated name, team and separator retains that text, and a plain description receives beneficiary attribution from the snapshot or exact Person ID. Grouping, line data, calculations, billing periods, payment history and descriptions on stored invoices are preserved.

## Exact source inventory

| Status | Path |
| --- | --- |
| Modified | `app/core/Portal/PortalRouter.php` |
| Modified | `app/core/Relationships/PersonRelationshipManagementService.php` |
| Modified | `app/core/Relationships/PersonRelationshipRepository.php` |
| New | `app/core/Relationships/SecretaryBillingContactRequestHandler.php` |
| Modified | `app/core/Release/ReleaseRouteInventory.php` |
| Modified | `app/core/UI/Pages/PortalFinanceWorkspacePage.php` |
| Modified | `app/core/UI/Pages/PortalSecretaryGuardianLinksPage.php` |
| Modified | `app/core/UI/Pages/PortalSecretaryPersonProfilePage.php` |
| Modified | `tools/validate-treasurer-finance-relationships.php` |
| New | `tools/validate-batch-005b-billing-preview.php` |
| Modified | `development/CLUB_OS_DEVELOPMENT_BACKLOG.md` |
| Modified | `development/BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md` |
| New | `development/DEVELOPMENT_HANDOVER_2026-12-05-BATCH-005B.md` |

Both indexes are empty. The four pre-existing application paths and nine documentation paths, including unrelated backlog hunks, were preserved. All 11 protected and 149 historical archive hashes matched. The current and previous candidate packages retain the committed NOTIFY-004B visibility baseline. [Preservation verification](../../../../../../worktrees/accelerated-batch-005b-evidence/PRESERVATION-VERIFICATION.json)

## Validation

- Authenticated WordPress and Chrome passed **31 browser assertions** and **four targeted feedback assertions**. Cases included setup and reassignment, missing, ineligible and tampered relationships, six denied personas, Treasurer read and reassignment, historical payer access, and a mixed £70 gross / £5 discount / £65 net household with two similar names. Desktop and 390px mobile checks passed with no horizontal overflow. [Browser results](../../../../../../worktrees/accelerated-batch-005b-evidence/BROWSER-RESULTS.json) · [Feedback results](../../../../../../worktrees/accelerated-batch-005b-evidence/BROWSER-FEEDBACK-RESULTS.json) · [Mobile reassignment](../../../../../../worktrees/accelerated-batch-005b-evidence/screenshots/secretary-reassigned-mobile.png) · [Desktop grouped preview](../../../../../../worktrees/accelerated-batch-005b-evidence/screenshots/grouped-preview-desktop.png) · [Mobile grouped preview](../../../../../../worktrees/accelerated-batch-005b-evidence/screenshots/grouped-preview-mobile.png)
- Native WordPress verified confirmed-adult eligibility, site isolation including direct POST denial on a real two-site network, no Treasurer capabilities for the Secretary, persistent audit events, and byte-identical pre-existing invoice, line, payment, allocation and Billing Run records. [Native integrity](../../../../../../worktrees/accelerated-batch-005b-evidence/NATIVE-INTEGRITY.txt) · [Multisite](../../../../../../worktrees/accelerated-batch-005b-evidence/MULTISITE.txt)
- Secretary Guardian Links 71, preview display 7, Adult Self-Billing 38, Unified Treasurer Billing 271, Guided Billing 96, schedule isolation 22, and Billing Run Detail 129 checks passed. Changed PHP lint and both Git whitespace checks passed. Package validation passed 29 completeness and 1,321 case-sensitive autoload checks. [Package completeness](../../../../../../worktrees/accelerated-batch-005b-evidence/PACKAGE-COMPLETENESS.txt) · [Case-sensitive autoload](../../../../../../worktrees/accelerated-batch-005b-evidence/PACKAGE-CASE-AUTOLOAD.txt)
- Secretary People Permissions retains the baseline HME schema-order exception. Standalone Parent Family Finance retains its aggregate stub exception. Treasurer Finance Relationships stops at its existing source-text assertion 78 on both exact R3 and current source. Authenticated Treasurer and Parent journeys passed locally. The eight prior Training Only registration-link assertions and unavailable PHPCS remain recorded. Local runtime checks used disposable WordPress and fictional records.

## Package and recovery

[Academy ZIP](../../../../../../worktrees/accelerated-batch-005b-evidence/iexel-club-os-ACCELERATED-BATCH-005B-ACADEMY.zip) · **2,468 runtime files**, **11,923,553 bytes**, SHA-256 `18ab1fa2aa3a00d1ba83b38b6560d8577bb100150cd7d8920619d97a43fb33bd`. The ZIP reconciles against the exact locally exercised runtime, with seven runtime modifications and one addition relative to the retained R3 ZIP. Schema `2026.12.4` and data `2026.10.4` are unchanged. The package has no migrations or historical-data repair. [Runtime manifest](../../../../../../worktrees/accelerated-batch-005b-evidence/RUNTIME-MANIFEST.json) · [Package receipt](../../../../../../worktrees/accelerated-batch-005b-evidence/PACKAGE-VERIFICATION.json)

The acceptance record confirms the observed Academy behaviour. The installed Academy checksum was not independently recorded. For any separately authorised replacement, record the installed runtime and schema, verify the package checksum and a restorable plugin and database backup, and keep automated Academy billing paused.

The [R3 package](../../../../../../worktrees/accelerated-batch-005a-r3-evidence/iexel-club-os-ACCELERATED-BATCH-005A-R3-ACADEMY.zip), SHA-256 `3ba577e6c435791b9019759e70f1cb3214b2732e955bea31a20625c19313173d`, remains available. The same-database rehearsal passed R3 replacement and 005B source reinstatement. Both persisted designations, payer grouping, fees, discounts and historical records survived. A routine R3 code rollback can therefore retain the current database. The Secretary’s new action is removed during rollback and the Treasurer can still manage the canonical designation. If a designation itself needs correction, use the existing audited relationship workflow. Any existing invoice or payment correction remains an authorised Treasurer operation. The separate R2 recovery restrictions and billing pause still apply. [Rollback evidence](../../../../../../worktrees/accelerated-batch-005b-evidence/ROLLBACK.txt)

## Product Owner physical acceptance — 5 December 2026

| Case | Observed result | Status |
| --- | --- | --- |
| B01 | Web Push remains On after installation. | Passed |
| B02 | Secretary can see the current or missing billing contact. | Passed |
| B03 | Secretary can designate an eligible Guardian. | Passed |
| B04 | Secretary can reassign the responsible billing contact. | Passed |
| B05 | Treasurer sees the same updated billing contact. | Passed |
| B06 | Grouped billing preview no longer duplicates player names. | Passed |

All six reported cases passed. The cross-role, direct-request, site and historical finance integrity outcomes above are local evidence. Broader physical permissions and actual billing execution, duplicate-charge prevention, and financial lifecycle acceptance remain open in the integrated programme. [Integrated acceptance register](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md)

## Next development gate

Batch 005C is next and requires separate authorisation. Automated Academy billing remains paused. Production release requires separate approval.
