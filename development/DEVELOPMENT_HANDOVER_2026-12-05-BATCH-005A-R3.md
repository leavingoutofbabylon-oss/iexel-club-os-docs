# IEXEL Club OS development handover — 5 December 2026

## Checkpoint

R2 is provisionally technically approved. Accelerated Batch 005A R3 implements the approved Treasurer-managed monthly membership exclusion and awaits Product Architect evidence review and consolidated physical Academy acceptance. FINANCE-FEES-001 remains open. Batch 004 stays closed and its existing merge containment stays in force.

| Repository | Branch | Existing local and remote HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `d6f0d34d628ea99aaf6a61177e7e7abc34bb5b9c` |
| Documentation | `docs/registration-package-step-validation` | `fd8708be92fafd8b40c0d269657d468e420111b0` |

Candidate `iexel-club-os-ACCELERATED-BATCH-005A-R3-ACADEMY.zip` has 2,467 runtime files and 11,920,657 bytes. SHA-256 `3ba577e6c435791b9019759e70f1cb3214b2732e955bea31a20625c19313173d`.

See `worktrees/accelerated-batch-005a-r3-evidence` for the candidate, checksum, exact runtime manifest, implementation handover, validation and physical checklist. Preserve the original Synthetic environment, 11 protected paths, 149 historical archive hashes, R2 candidate and evidence archive, NOTIFY-004B working changes and approved packaged notification baseline.

## R3 eligibility and Finance integrity

- The existing Treasurer **Finance → Membership Reviews → Monthly membership billing exclusions** flow authorises, amends and revokes one Person/month decision. A club may opt to use it after an actual registration fee payment. Other reasons require a private justification. Mixed, partial, unpaid, waived, reversed or unclear records require explicit Treasurer review. The following calendar month follows the same canonical eligibility as any other month.
- The site-prefixed `finance_membership_exclusions` table has one unique `(person_id, period_start)` identity and a period/status index. The calendar start is a date, and payment evidence may supply optional Season context. Private append-only decision snapshots retain version, actor, timestamp, action, reason, justification and allocation evidence. History is transactional with the current decision.
- Schema `2026.12.4` adds this table without backfill. Data version remains `2026.10.4`. The membership beneficiary lock serialises decision writes, base generation and draft issuance. Existing people, football eligibility, schedules, issued invoices, payments, allocations and balances remain separate.
- R2 detects the newer schema, and its read-only Finance preview still counts a beneficiary with an active R3 exclusion. The stored decision survives replacement. R2 requires its matching pre-R3 backup for an authorised return to that baseline. Accepted Batch 004 R2 similarly requires its matching pre-005A backup. Keep automated and manual billing and affected payment operations suspended during recovery. Preserve a new R3 database backup and reconcile affected records before any matched R2 database restoration. Replacing the ZIP does not reverse migrations.

## Next authorised work

1. Product Architect evidence review, then consolidated Academy physical acceptance. Verify Web Push remains On on the same opted-in physical device after replacement.
2. Separately authorised 005A commit, push and repository continuity checkpoint.
3. **Your Finance** under the existing `FIN-MYFINANCE-001` reference and the minimal authorised Family Finance extension, followed by separately scoped **Shared Family Finance**.
4. Remaining Batch 005 Treasurer work, then integrated acceptance and closure.

Automatic initial billing and proration, four-weekly billing and Annual Membership Income Calculator stay post-MVP. `FINANCE-FEES-002` remains the proposed reference for initial billing, separate from the implemented monthly eligibility control. The Product Owner’s FIN-AUD-09–11 decisions are recorded. The original register, original nine-item UX list and historical Shared Family Finance reference remain unavailable for independent comparison. Wider pilot, qualified content review and commercial gates carry forward.
