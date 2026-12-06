# Batch 005D-S1/S2 security closure and Your Finance handover

6 December 2026

## Status

- [Batch 005C-R1](DEVELOPMENT_HANDOVER_2026-12-05-BATCH-005C-R1.md) remains closed. Batch 005D-D0 read-only discovery is accepted.
- S1 member Finance and standalone deployment safeguards and S2 canonical account-link integrity and safeguarding are implemented and Academy accepted. The Product Owner confirmed all 10 focused physical checks. The Product Architect authorised the selective application and documentation commits. Source closure is final upon verified pushes of both branches.
- The wider Batch 005 remains open. FIN-MYFINANCE-001 is **APPROVED — OUTSTANDING**. The Product Architect will issue its implementation prompt separately. Shared Family Finance remains a separate Batch 005E task.
- The [Development Backlog](CLUB_OS_DEVELOPMENT_BACKLOG.md) carries the chronological decisions and acceptance. This handover establishes the current position for the next engineering conversation.

## Source checkpoint

| Repository | Branch | Configured upstream | Starting local and remote HEAD | Resulting checkpoint |
| --- | --- | --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `origin/feature/notify004a-adult-web-push` | `f88243156a13fd1a460ebb90fdd01750383f36ae` | `77f055bd07a6ae8dd9c4773385b8b1dcc9b9f3de` |
| Documentation | `docs/registration-package-step-validation` | `origin/docs/registration-package-step-validation` | `21472374135c39ccb4f461544cf4fec3d4547a79` | Final external receipt |

Use the [final closure verification receipt](../../../../../../worktrees/accelerated-batch-005d-security-closure-evidence/FINAL-CLOSURE-VERIFICATION.json) for the resulting documentation SHA, both actual remote HEADs, commit boundaries and preservation. The application checkpoint has 13 accepted runtime paths and six source-only validators. NOTIFY-004B and its diagnostics remain contained in local work. The Academy packages retain the committed pre-NOTIFY-004B notification implementation. Preserve the 11 protected paths, historical archives and unrelated documentation hunks.

## Findings and accepted corrections

The D0 fixture reproduced a Person/account identity collision across sites on a WordPress Multisite network. Standalone testing independently confirmed that a conflicting or ambiguous account link could grant member Finance identity and Parent child-preview and Registration read authority. These are confirmed defects in isolated fixtures. There is no established Academy data breach. The assessment of Academy account-link records was waived for this deployment, so the record cannot establish whether live anomalies or historical unauthorised access occurred. Source review identified adjacent sensitive boundaries. It did not demonstrate disclosure through adjacent role sync, attachments or historical Registration writes.

S1 enforces exact canonical Adult/member debtor identity for relevant Finance access, including invoice detail and payment authority, and blocks Club OS activation and runtime on unsupported Multisite. S2 verifies fresh canonical account links for child-preview, Registration and the existing Player Development identity check. It requires a current authorised relationship for Parent access and prevents a cached preview from carrying over to a different Person. Positive permissions still require the applicable role, scope and relationship. Current, unique and nonconflicting legacy forward-only links remain usable. Canonical and reverse-link conflicts, competing claims and ambiguous ownership fail closed. Provisioning and explicit relinking use shared serialisation and re-check competing claims. The concurrency evidence covers one winner, rejection of competing claims and lock timeout behaviour. Account provisioning continues to use existing permissions and safeguarding. No migration or historical account repair was introduced.

## Supported deployment architecture

**Your Club OS** is the commercial product name. Each club uses an independent standalone single-site WordPress installation with club-local user accounts and operational data. WordPress Multisite and shared cross-club member identity are outside the supported MVP architecture. Academy is the hosted testing installation. IEXEL FC at `iexelfc.co.uk` is the flagship production destination. The existing installable desktop and mobile PWA is the MVP member application. Commercial licensing, the optional website theme, native store applications, discovery and future commercial services remain outside current MVP implementation.

See the [Master Developer Guide](MASTER_DEVELOPER_GUIDE.md), [Experience Review and Roadmap](CLUB_OS_EXPERIENCE_REVIEW_AND_ROADMAP.md) and [MVP to Production Release Strategy](CLUB_OS_MVP_TO_PRODUCTION_RELEASE_STRATEGY.md) for the binding deployment and engineering rules.

## Technical and physical acceptance

| Validation | Recorded result |
| --- | --- |
| Exact-package S1 | 21 native and 31 authenticated HTTP checks passed. |
| Exact-package S2 | 43 native identity, eight authenticated route, five concurrent writer and six real WordPress provisioning checks passed. This includes the exact Parent preview, Registration and Player Development boundaries. |
| Standalone enforcement | Separate WordPress Multisite fixtures passed 61 candidate and 60 recovery setup and boundary checks. |
| Runtime packages | Each passed 29 completeness and 1,324 case-sensitive autoload checks. Package manifests reconcile all 2,471 runtime files. Syntax passed all 13 security PHP paths. |
| Finance and navigation | Family Finance 74, role-aware navigation 286, Finance/Shop notifications 43, Registration Package progression 125 and Guardian linking 71 passed. Invoice rendering and encoding passed 7 and 48 checks, and settlement regression passed 17. |
| Historical fixtures completed with adapters | Player Development compatibility 38/38, and REST account role permissions 203/203, on both the sealed baseline and candidate. |
| Same-database rehearsal | Exact sealed 005C-R1 baseline, exact security candidate, designated compatibility recovery and identical candidate re-upgrade. The 32 operational and version entries matched across each controlled swap. |

The historical Player Progress navigation, Event/persona navigation, Parent preview navigation continuity, Registration Guardian shared-name and Secretary portal-account creation validators remain incomplete in their historical harnesses. The Secretary validation reproduced the missing offline `wp_die` fixture on both versions. The historical Registration draft ownership validator passed 61 assertions and four cleanup/preservation checks on both versions, then stopped at staff case 62 with `pathway_review_required` for a synthetic Player with no prior registration. Actual WordPress S2 coverage and independent historical limitations are recorded in the [exact-package rehearsal](../../../../../../worktrees/accelerated-batch-005d-security-release-evidence/REHEARSAL-REPORT.md) and [S2 validation commands](../../../../../../worktrees/accelerated-batch-005d-s2-evidence/VALIDATION-COMMANDS.md).

**Product Owner-confirmed Academy physical acceptance — 10/10.**

| Check | Result |
| --- | --- |
| DEP-01 — Fresh backup confirmed | PASS |
| DEP-02 — Security candidate installed successfully | PASS |
| ADM-01 — Club Admin dashboard | PASS |
| FIN-01 — Parent Family Finance and invoice access | PASS |
| ID-01 — Parent child-preview | PASS |
| REG-01 — Registration and consent | PASS |
| PD-01 — Player Development | PASS |
| ACC-01 — Secretary account management | PASS |
| PWA-01 — Installed PWA and Web Push | PASS |
| INT-01 — Final operational integrity | PASS |

Academy Web Push remains **On**. The Product Owner previously verified standalone single-site operation through Site Health. The aggregate Academy identity assessment was prepared and reviewed. The Product Architect waived its execution for this specific testing deployment following Product Owner direction. The assessment was **not executed on Academy**. The waiver applies only to this testing deployment. [Academy acceptance and preflight evidence](../../../../../../worktrees/accelerated-batch-005d-security-release-evidence/ACADEMY-PREFLIGHT-AND-ACCEPTANCE.md).

## Runtime and recovery

| Purpose | Exact archive | Runtime files | Bytes | SHA-256 |
| --- | --- | ---: | ---: | --- |
| Academy-installed security candidate | [iexel-club-os-ACCELERATED-BATCH-005D-S1-S2-SECURITY-ACADEMY.zip](../../../../../../worktrees/accelerated-batch-005d-security-release-evidence/iexel-club-os-ACCELERATED-BATCH-005D-S1-S2-SECURITY-ACADEMY.zip) | 2,471 | 11,933,423 | `176313f4d1f515a264167eab85644b82cb08d166f6ded51909ddb0c7d86a2d26` |
| Designated security-patched compatibility recovery | [iexel-club-os-ACCELERATED-BATCH-005D-S1-S2-SECURITY-COMPAT-ROLLBACK-ACADEMY.zip](../../../../../../worktrees/accelerated-batch-005d-security-release-evidence/iexel-club-os-ACCELERATED-BATCH-005D-S1-S2-SECURITY-COMPAT-ROLLBACK-ACADEMY.zip) | 2,471 | 11,930,377 | `0eb5c0330972c88543da9fbeabd5c37c4ccb0732a6cbc83488e7544436e127f8` |

The [package receipt and manifests](../../../../../../worktrees/accelerated-batch-005d-security-release-evidence/PACKAGE-VERIFICATION.json) record the accepted source bytes. Expected schema is `2026.12.4` and data version is `2026.10.4`. Preserve both exact ZIPs. The two original 005C-R1 ZIPs remain immutable historical archives. Their known pre-correction security defects rule out unrestricted operational use for recovery.

For an approved recovery on a known-good database, confirm a fresh, matching, restorable current-state backup, verify the designated recovery hash and retain the current database while replacing the plugin runtime. A database restore requires a separate decision and matching backup because it can discard later activity. Keep automated Academy billing paused. In the rehearsal, managed 10%, 25% and 40% history remained readable, recovery held new package-base authorisations with Treasurer guidance and prevented the legacy fixed offer, and invoice, payment, Registration/consent, identity, relationship and Push records survived. Re-upgrade to the identical security candidate restored managed authorisation. The deliberate test generated a single discount line and audit entry on an existing draft, with zero automatic invoice issuance, collection or billing execution. Follow the [rehearsed operating steps](../../../../../../worktrees/accelerated-batch-005d-security-release-evidence/ACADEMY-PREFLIGHT-AND-ACCEPTANCE.md) and check the applicable physical flows after any authorised swap.

## Integrated acceptance and operational holds

All **13 integrated physical cases** remain open in the [Batch 005A register](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md). The focused security result is separate evidence. Retain exact invoice ownership, adult eligibility, relationship change/revocation and independent standalone-club isolation under 005A-11. Preserve 005A-13 live communications and physical device Web Push delivery, including the Message-to-Event continuity check. The release rehearsal is isolated evidence. Automated Academy billing remains paused. Production deployment remains unauthorised.

## Next separately authorised task — Batch 005D Your Finance

The Product Owner approved the business requirements and subsequent architecture decisions. Begin implementation only when the Product Architect issues the next prompt. Reuse the accepted D0 discovery and S1/S2 boundaries. D0 identified existing canonical invoice read/detail, payment and notification surfaces and a distinct need for permanent eligible-adult navigation. The Multisite collision is resolved through enforcement of the supported deployment boundary.

- Add permanent, workspace-specific **Your Finance** navigation for eligible non-Parent adult members. Keep **Family Finance** in the Parent workspace and both operational **Finance** and personal **Your Finance** in the Treasurer workspace.
- Require exact canonical Adult and personal debtor ownership. Reuse `UserLinkManager::current_link_matches()`, `PersonAgeClassification::classify_person()` and `MemberFinanceAccess`, with the canonical Finance repository and existing invoice, request and payment handlers. Preserve current Family Finance and its separate Guardian and relationship scope. Do not infer member or family access from a role or a shared contact.
- Provide the full existing member payment and historical invoice experience, including current balances, settled history, outcomes and truthful empty states. Keep existing invoice URLs and payment return paths compatible. Reuse existing balances, policies and calculations.
- Provide the limited Training Member workspace without artificial team assignments. Retain historical invoice access for eligible former Training Only members.
- Use workspace-aware existing destination mechanisms for new member Finance reminders. Preserve existing notifications and links. Validate responsive desktop and mobile presentation, including 320px and 390px, and authorised and denied access paths.
- Keep Treasurer feature expansion deferred. Shared Family Finance, broader household visibility and any delegated finance authority remain separate. Preserve the accepted independent-club, safeguarding, billing pause and integrated physical requirements.

Read `AGENTS.md`, current application and documentation status, this handover, the backlog and the authorised prompt before changing code. Reconcile actual remote branches, preserve protected work and update the acceptance evidence and development checkpoint at the end of the next accepted batch.
