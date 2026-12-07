# Development handover — Accelerated Batch 005F

**7 December 2026 · Status** — Implementation and focused local release validation complete. Product Architect review and controlled Academy physical acceptance remain open. Academy remains on its separately accepted checkpoint. Both indexes are empty. This batch has no commit or deployment.

This is the historical local release review. The [functional closure handover](DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005F-CLOSURE.md) records subsequent Academy acceptance and open assurance.

## Starting checkpoint and Academy observation

- Application branch `feature/notify004a-adult-web-push`, HEAD `6c2ac2734431b098cad192af07910ea11bd40a6b`.
- Documentation branch `docs/registration-package-step-validation`, HEAD `a182cdb2715e0dad42a5c88f95df8ce0023600ed`.
- The [Batch 005E closure](DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005E-CLOSURE.md) records the previous remote verification and physical acceptance. Both local upstream-tracking refs retain those same commits.
- On 7 December the Product Owner moved an existing Training Only player to Match Player and assigned a team. The awaiting review and corresponding notification were absent. The player may have registered in the same calendar month. The original Academy record, exact payment state and cause remain unverified.
- On the exact accepted R4 runtime, the canonical transition captured a row. Without an active exclusion, preparation under next-cycle policy closed it as `no_change / next_cycle` before queue and notification selection. An explicit exclusion produced a visible `exception / monthly_membership_excluded` review. Both outcomes were reproduced using isolated local data.

## Delivered behaviour

- Canonical new Training Only joins, first qualifying competitive activations and both transition directions produce an auditable review. Incomplete, failed, repeated and ordinary second-team activity does not produce a duplicate. Historic review state is preserved.
- Treasurer reviews show verified fee, invoice, allocation, registration and exclusion facts. The system explains the recommended decision separately from the Treasurer’s recorded outcome. A £0 recommendation can be confirmed and remains in Decision history.
- Existing next-cycle, pro-rata and full difference through inclusive cut-off rules remain. A separate club setting can propose a first-month draft for an uncovered Match Player. The default is next cycle. Existing authorised exclusions take precedence.
- Late eligible Training Only members receive a current-period review. An authorised decision can create one supplemental draft or defer to the next cycle. Manual and scheduled billing use the same beneficiary and calendar period duplicate controls. Existing invoices and schedules are preserved. Use existing authorised Finance tools for case-specific credit, waiver and exclusion. Cases involving unresolved contacts or wider sibling changes require Treasurer review.
- Treasurer Priority Alerts and eligible notifications use the existing dispatcher, recipient and preference controls. Notification copy contains no name or amount. Secretary operational follow-up uses existing permissions and does not expose Finance details. Awaiting review, Decision history and Save transition policy use the established forms and navigation styles.
- Schema version advances to `2026.12.6` with a nullable first-activation reference and a unique key. Data version stays `2026.10.4`. No historical reviews or charges are backfilled.

## Exact artifacts and validation

| Artifact in `worktrees/accelerated-batch-005f-release-evidence/` | Runtime files | Bytes | SHA-256 |
|---|---:|---:|---|
| `iexel-club-os-ACCELERATED-BATCH-005F-MEMBERSHIP-BILLING-ACADEMY.zip` | 2,484 | 11,976,942 | `f1586f3b15075cd9344a702c6952bc75bf8901c09b5fc960d8001936302a3bb0` |
| `iexel-club-os-ACCELERATED-BATCH-005F-MEMBERSHIP-BILLING-COMPAT-ROLLBACK-ACADEMY.zip` | 2,484 | 11,976,943 | `84c0df35f2bd589183f5537a2ba5eeff1f1bbd77fbe44b04907a33891321d5cd` |

Use the two runtime manifests, validation matrix, exact rehearsal, preservation receipt and screenshots in that evidence directory. The recovery runtime differs by one decision-hold switch. Retain the same database during the normal compatibility swap and re-upgrade, retaining review reads and membership capture while Treasurer process, defer, decline and policy decisions are held. Keep automated billing paused throughout. The earlier accepted R4 candidate and R4 compatibility archive remain historical recovery artifacts for their own schema. Use the 005F-compatible recovery ZIP once the 005F upgrade is applied.

## Focused Academy acceptance after approval

1. Take and verify a fresh matching files-and-database backup. Verify the candidate SHA-256. Record the December run, next scheduled generation of **1 January 2027** and paused automated billing before and after using the normal WordPress Replace current with uploaded flow. Retain the exact recovery ZIP and record Web Push subscription persistence.
2. As Secretary, exercise a new eligible Training Only join and first competitive activation using approved Academy test identities. Confirm one appropriate review for each qualifying event and no duplicate from a repeated save or routine team move. Confirm operational follow-up offers the existing Person path and excludes Finance details.
3. As Treasurer, inspect a Training Only to Match Player review with the applicable registration-payment-month facts, and confirm a zero-charge recommendation. Verify the reverse transition and next-cycle subscription classification with a representative record. Confirm completed reviews move to Decision history and their actionable alerts clear.
4. Check a representative late-member review. Verify current-period draft versus explicit next-cycle operation, no duplicate on a manual preview and no issue or payment. Keep the original December period, existing invoices and the January cursor intact. Validate approvals only on designated test records.
5. At desktop and on a physical phone, verify Save transition policy, Awaiting review, Decision history, review controls and the authorised alert link. Record any permitted end-to-end delivery separately, including the device and subscription. Local simulated dispatch establishes no physical Web Push receipt.

## Outstanding gates

The original Academy incident is unverified. No Academy installation, hosted payment, production operation or automatic billing activation was performed. The 13 wider integrated physical acceptance cases and physical Web Push remain open. Existing Batch 008 payment lifecycle, integration, standalone production readiness and separate commercial approval gates remain at their recorded milestones. Media Centre proposals remain outside this batch. Keep existing known validator exceptions in the release record. Batch 005F and Batch 005 remain open until their respective approvals.
