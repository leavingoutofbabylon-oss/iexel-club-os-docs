# Batch 005F functional closure — 7 December 2026

## Product Owner and Product Architect decision

The Product Owner confirmed **28/28** planned physical Academy checks passed and is satisfied with the Finance functionality. The Product Architect approved functional closure of Membership Billing Assurance. No further significant Finance features are required before MVP. Essential defect correction, visual improvements and production assurance remain in scope.

Accepted checks cover installation and preservation of existing financial data, both membership transition directions, £0 next-cycle recommendations, authorised registration-month exclusions, first Match Player and Training Only joins, late joins, supplemental drafts and deferrals, duplicate-charge prevention, Treasurer Priority Alerts and authorised destinations, Decision history and alert resolution, Secretary awareness, WP-01, existing Shared Family Finance and payment attribution, and existing PWA/Web Push preference preservation.

The original pre-005F Academy missing-review record remains unverified. On exact R4 locally, the transition was captured but next-cycle processing closed it as `no_change / next_cycle`, outside the Treasurer queue and notification selection. An explicit monthly exclusion followed a visible path. 005F keeps financially relevant zero recommendations actionable until the Treasurer decides.

## Exact accepted runtime and recovery

| Archive | Files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-ACCELERATED-BATCH-005F-MEMBERSHIP-BILLING-ACADEMY.zip` | 2,484 | 11,976,942 | `f1586f3b15075cd9344a702c6952bc75bf8901c09b5fc960d8001936302a3bb0` |
| `iexel-club-os-ACCELERATED-BATCH-005F-MEMBERSHIP-BILLING-COMPAT-ROLLBACK-ACADEMY.zip` | 2,484 | 11,976,943 | `84c0df35f2bd589183f5537a2ba5eeff1f1bbd77fbe44b04907a33891321d5cd` |

Schema is `2026.12.6` and data version remains `2026.10.4`. After the schema update, use only the dedicated 005F compatibility recovery with the retained database. Take a fresh matched files-and-database backup before a future approved replacement. The rehearse-and-re-upgrade evidence preserves 20 retained table fingerprints, holds Treasurer decisions during recovery, and restores one authorised draft decision after re-upgrade. Keep December billing intact and the next generation at **1 January 2027**. Automated billing stays paused. The historical sibling CLI bootstrap exception remains recorded. The native canonical sibling test passed.

The [local release handover](DEVELOPMENT_HANDOVER_2026-12-07-BATCH-005F.md) documents delivery and test scope. Exact ZIPs, full runtime manifests, the 37-case local matrix and recovery logs are retained under `worktrees/accelerated-batch-005f-release-evidence/`. Closure inventories and independent remote ref verification are in `worktrees/accelerated-batch-005f-closure-evidence/`. Starting commits were application `6c2ac2734431b098cad192af07910ea11bd40a6b` on `feature/notify004a-adult-web-push` and documentation `a182cdb2715e0dad42a5c88f95df8ce0023600ed` on `docs/registration-package-step-validation`.

## Outstanding assurance and next work

### AGE-ELIG-001 — Canonical Competitive Age Eligibility

**High · Mandatory pre-MVP release blocker · Next controlled correction.** The Product Owner observed a naturally U13 player training in U14. Direct Secretary Person Profile Team Assignment offered U13 and U14. The Training Membership to Match Player transition offered U14 and U15. The transition may be using the Training Membership age group as its eligibility base. Implementation cause remains unverified.

Reuse the canonical DOB, Season and competitive eligibility policy in both routes. Match the available team options and revalidate the submitted team server-side using the natural age group and existing permitted playing-up rules. Reject manipulated and ineligible targets. Assess existing assignments read-only and preserve the membership transition and Finance review behaviour. Historical assignments and Finance records require separate authority for any changes.

### Batch 006 — Membership lifecycle physical Web Push assurance

**Open.** The Product Owner reported no initial push, a later group of deliveries and a later stop in delivery while testing membership events. Wi-Fi was intermittent. The cause remains unresolved. Treasurer Priority Alerts worked and PWA/Web Push preferences persisted.

Verify four scenarios independently: Training Only to Match Player, Match Player to Training Only, new Match Player and new Training Only. For each, record subscription state, generation and dispatch, delivery and retry, deduplication, authorised recipients, preferences, PWA foreground/background/closed behaviour, temporary connectivity loss and restoration, and authorised destinations. Preserve privacy-minimised payloads and the existing notification architecture.

### Batch 007 — Essential additional visual corrections

Coordinate all four items with Antigravity WP-03/WP-04 and preserve the existing work packages. Reuse the midnight-blue-and-gold design system and shared components. Meet applicable WCAG AA text/control contrast, maintain visible keyboard focus and verify at 1440, 390 and 320 px without changing Finance behaviour.

| Requirement | Confirmed observation and required correction |
| --- | --- |
| **VIS-ADD-001 — Payment allocation banner contrast** | Treasurer Finance → Payments → Record Payment for Invoice uses near-white text on a light summary banner. Use the light-surface treatment so labels, values, references and status remain readable. Check both invoice-specific and general payment recording. Preserve recording and allocation. |
| **VIS-ADD-002 — Invisible textarea boundary** | Membership Reviews → Decline credit adjustment. Give the mandatory reason textarea a visible unfocused boundary, suitable background and text contrast and visible keyboard focus. Reuse premium form styling and retain required-reason validation and decision safeguards. |
| **VIS-ADD-003 — Unstyled financial evidence links** | Source invoice, existing membership invoice and registration package invoice links use browser-default colours. Give them consistent Club OS link or secondary-action styling, hover and focus, separate headings from actions and keep existing authorised destinations. |
| **VIS-ADD-004 — Financial evidence hierarchy · P1** | In Calculation and evidence, the registration package link appears immediately beneath the £25 outstanding amount of the membership invoice, creating a confirmed presentation ambiguity that can affect a Treasurer decision. A calculation defect has not been established. Use distinct sections with headings, a subtle divider, compact label–value summaries and consistent View invoice actions. Keep each invoice’s status, total, payments applied and outstanding balance with its own evidence. Limit nested borders, cards and mobile scrolling. Preserve amounts, allocations, ownership, permissions and decision logic. Show unavailable registration payment evidence as unknown. |

### Wider release gates

All [13 integrated physical cases](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) remain open. Preserve all Batch 008 provider lifecycle, security, safeguarding and production readiness gates, including expiry, deactivation/cancellation, competing or concurrent checkout, delayed settlement and late events, refunds and reconciliation. Wider Academy pilot, qualified goalkeeper-content, media licence and clearance, and separate commercial/production approval obligations remain at their existing milestones.

Retain UX-LANGUAGE-001, UX-PERSONALISATION-001, TM-001 and TM-002. FIN-POST-001 through FIN-POST-008 remain the approved post-MVP Finance and Accounting priority. Media Centre and Highlights Hub proposals retain their recorded discovery and approval route. The next controlled implementation checkpoint is AGE-ELIG-001. This closure grants no authority to implement the correction or other deferred work, deploy, change Academy data, perform payments or activate automated billing.
