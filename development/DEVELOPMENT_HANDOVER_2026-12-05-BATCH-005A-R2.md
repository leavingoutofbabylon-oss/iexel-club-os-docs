# IEXEL Club OS development handover — 5 December 2026

## Current checkpoint

Accelerated Batch 005A implements FINANCE-FEES-001 through R2. The cumulative R2 candidate awaits Product Architect review and targeted Product Owner physical Academy acceptance. The application and documentation changes are unstaged. Accepted Batch 004 remains closed and its merge containment stays in force. The [4 December Batch 004 closure](DEVELOPMENT_HANDOVER_2026-12-04-BATCH-004-CLOSURE.md), [living backlog](CLUB_OS_DEVELOPMENT_BACKLOG.md) and engineering rules remain the continuity sources for the wider programme.

| Repository | Branch | Local and verified remote HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `d6f0d34d628ea99aaf6a61177e7e7abc34bb5b9c` |
| Documentation | `docs/registration-package-step-validation` | `fd8708be92fafd8b40c0d269657d468e420111b0` |

The candidate is `iexel-club-os-ACCELERATED-BATCH-005A-R2-ACADEMY.zip`, 2,463 runtime files and 11,907,991 bytes. SHA-256 `c035a1c33b5df144399c967f56187c780f33b5fca33938080b5c50bdcc084132`. Schema `2026.12.3` and data version `2026.10.4` are unchanged from R1.

The R2 package, per-file hashes, exact runtime inventory and source reconciliation are in `worktrees/accelerated-batch-005a-r2-evidence` under the development root. Start with `IMPLEMENTATION-HANDOVER.md`, `PACKAGE-VERIFICATION.json`, and `ACADEMY-ACCEPTANCE-AND-RECOVERY.md`. Preserve the 11 protected paths, 149 historical archive hashes, NOTIFY-004B working changes and the approved packaged notification baseline.

## R2 decisions and implementation

- Create Invoice supports all active Match Players, all active Training Only members and all active playing members using the existing audience identifiers. Existing `entire_club` definitions still mean Match Player-only. Schedule configuration uses the calendar month for the first eligible run. Actual execution re-evaluates live inputs. Overlapping monthly rates stay fail-closed.
- Selected saved rates use canonical eligibility, the persisted month and beneficiary, and cross-source duplicate prevention. Appropriate non-membership charges can target active Persons without a team or competitive registration. Youth billing resolves via the authorised adult contact, including in per-player mode. Adult-only invoice and payment paths check canonical age and retain ownership and site checks. Existing Family Finance is retained.
- Sibling eligibility uses canonical relationship evidence within the selected policy’s eligible fee scope. A shared payer alone is insufficient. Ambiguous cases require Treasurer review. Existing history and transition adjustment rules remain governed by the original Finance records and audits.
- Academy’s registration-fee payment-month exclusion has no safe existing per-Person control. Hold affected live runs or issuance pending a reviewed workflow. The bounded proposal and nine policy scenarios are in `REGISTRATION-FEE-MONTH-DECISION.md`. Do not equate payment dates with activation, registration completion or issue dates.
- FIN-MYFINANCE-001 is approved for Academy MVP under the user-facing name **Your Finance**, within wider Batch 005. Shared Family Finance is separately approved for Academy MVP and requires explicit visibility and payer authority. Its original source reference remains unverified. Preserve Family Finance before any minimal scoped refinement.
- Automatic initial membership invoicing and proration, four-weekly billing and the Annual Membership Income Calculator remain post-MVP. `FINANCE-FEES-002` is a proposed identifier for deferred initial membership billing. Maintain the registration-independent foundation for future club services, with no new activity module authorised here.

## Review and recovery sequence

1. Product Architect reviews R2 implementation evidence.
2. Product Owner completes targeted physical acceptance, including **Web Push remains On** on the same physical device following replacement.
3. A separate instruction authorises the accepted 005A Git checkpoint.
4. Your Finance and any minimal approved Family Finance extension.
5. Separately scoped Shared Family Finance.
6. Remaining approved Batch 005 Treasurer items, then integrated acceptance and closure.

The immediate R1 runtime rollback is SHA-256 `31409f0b47059c0ce15094f74c35c72247b70cb52d5332d612692f4fb6a37247`. Keep affected billing and payment workflows suspended while R1 is installed. Use the accepted Batch 004 R2 package with its matching pre-005A database only under an authorised recovery and transaction reconciliation decision. Replacing a runtime does not reverse migrations or financial records. Existing wider Academy pilot, safeguard/content, commercial clearance and release gates carry forward unchanged.
