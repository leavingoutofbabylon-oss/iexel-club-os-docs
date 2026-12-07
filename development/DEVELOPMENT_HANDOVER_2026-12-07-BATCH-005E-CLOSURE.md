# Batch 005E closure · 7 December 2026

## Decision

Batch 005E Shared Family Finance, online invoice part payments and verified payment attribution are functionally complete and Academy accepted. R4 is installed on Academy. The Product Owner confirmed R2 **20/20**, R3 **23/23** and R4 **26/26**, or **69/69** targeted physical checks. The Product Architect approved functional closure. Further Shared Family Finance feature development is outside the approved scope.

The genuine hosted SumUp Sandbox journey settled Academy invoice **INV-000207**, originally £72.00.

| Receipt | Member who paid | Classification | Payment | Outstanding |
| --- | --- | --- | ---: | ---: |
| PAY-000022 | Test Parent | Part | £20.00 | £52.00 |
| PAY-000023 | Secretary Test | Part | £30.00 | £22.00 |
| PAY-000024 | Test Parent | Final | £22.00 | £0.00 |

Both Guardian perspectives showed the correct personalised attribution. Treasurer payment records, allocations and timeline displayed the verified contributor and retained the payment references. Historical receipts without reliable attribution use neutral wording. The invoice was fully settled with no unexpected credit or duplicate allocation. December billing was preserved. The next scheduled generation remains **1 January 2027**. Automated Academy billing remains paused.

## Accepted package and compatibility recovery

| Runtime | Files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-ACCELERATED-BATCH-005E-R4-PAYMENT-ATTRIBUTION-ACADEMY.zip` | 2,484 | 11,970,652 | `d6f4080fb8bbfdfea3557f4b4bde1ba134a8301e828eb222607a9dec37742133` |
| `iexel-club-os-ACCELERATED-BATCH-005E-R4-PAYMENT-ATTRIBUTION-COMPAT-ROLLBACK-ACADEMY.zip` | 2,474 | 11,943,333 | `06183f38d11e90c2382cbe5be9905d0a2eefe765197955f1085ee3b5d4a65153` |

The compatibility ZIP is byte-identical to the approved R3 recovery. The local exact-package rehearsal exercised a simulated late settlement after revocation and preserved attribution, finance, audit, billing, registration and Push data on the retained database. Recovery pauses new invoice checkouts and sharing changes, holds the existing consent and attribution records, and retains verified settlement and reconciliation. Before any future approved installation, take a fresh matched runtime and database backup. Use the compatibility ZIP with the same retained database for routine recovery and reconcile in-flight payments before re-upgrade. Keep billing paused throughout. See the [R4 release handover](DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005E-R4.md).

The application branch is `feature/notify004a-adult-web-push` and the documentation branch is `docs/registration-package-step-validation`. The closure starts from application `50c5779494a3bcf8aff3a5529ccf05ade480891d` and documentation `272ab6042b9d30e3a51ba8afd62ead7775d3f0d5`. The separate closure verification record captures both resulting commit hashes and independent remote ref results. Runtime manifests and R4 validation are retained under `worktrees/accelerated-batch-005e-r4-release-evidence`. Inventories and closure verification are under `worktrees/accelerated-batch-005e-closure-evidence`.

## Batch 008 production readiness

Carry forward the unresolved genuine provider checks for checkout expiry, deactivation and cancellation, competing or concurrent checkout, delayed settlement and late provider events, refunds and reconciliation. Reuse the successful hosted payment and precise local recovery evidence for their verified scopes. The local transport double and audit-marker check do not establish the corresponding live provider refund or lifecycle behaviours.

All [13 wider integrated physical cases](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) remain open. Physical Web Push delivery remains open. Keep existing security, safeguarding, wider pilot, qualified goalkeeper-content review, media clearance and licence obligations, and all other production readiness gates. Production deployment, live transactions and automated billing activation require separate authority.

## Next controlled implementation checkpoint

Essential membership billing safeguards are next. Cover joins after the current month’s billing run for new Match Players and Training Only members, transitions from Training Only to Match Player, and coordination between registration packages and monthly subscriptions. Include Treasurer review and discretionary decisions, actionable Treasurer Priority Alerts with approved notifications, and relevant Secretary awareness. Address the WP-01 Membership Billing visual audit, including VIS-P0-01 and the relevant VIS-P1-04 sub-navigation findings. This checkpoint records the scope for the next brief. Implementation and billing configuration remain outside this closure.

TM-001 and TM-002 retain their Training Member commitments. UX-LANGUAGE-001 and UX-PERSONALISATION-001 retain their approved Batch 007 scope. FIN-POST-001 through FIN-POST-008 remain the approved post-MVP Finance and Accounting priority.

## Media Centre discovery proposals

MEDIA-001 Match Media Lite is a conditional MVP candidate. Assess feasibility before seeking separate Product Owner approval. The proposal uses a separately assignable Media Manager permission. Existing authorised team coaches submit supported external match footage or highlights links against completed matches. An approval queue supports approval, rejection and withdrawal. Approved footage uses one canonical record across the completed match and a Highlights Hub in the existing Team Hub. Require team permissions, safeguarding publication checks, lifecycle audit and suitable external-provider privacy controls. Native hosting, uploads, editing and automatic social publication are outside scope.

MEDIA-002 to MEDIA-010 are post-MVP proposals in the [Development Backlog](CLUB_OS_DEVELOPMENT_BACKLOG.md). They do not displace mandatory MVP gates or the approved Finance and Accounting priority.
