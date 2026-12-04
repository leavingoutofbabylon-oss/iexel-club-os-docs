# Development Handover — Accelerated Batch 004 closure, 4 December 2026

**Batch 004 closed and Academy accepted.** The Product Owner reported **50/50 physical checks** on the agreed scope (original 20/20, R1 13/13 and R2 17/17). The Product Architect approved the final R2 implementation and evidence. This handover supersedes older current-status and priority snapshots. Historical acceptance retains its original scope.

## Start here

Read the application AGENTS.md and follow its required engineering references. Use the [living Development Backlog](CLUB_OS_DEVELOPMENT_BACKLOG.md) for the current scope, the [Master Developer Guide](MASTER_DEVELOPER_GUIDE.md) for engineering rules, [Sprint Releases](../SPRINTS.md) and the [Experience Review and Roadmap](CLUB_OS_EXPERIENCE_REVIEW_AND_ROADMAP.md) for history, and the [release strategy](CLUB_OS_MVP_TO_PRODUCTION_RELEASE_STRATEGY.md) for approval gates. The external Project Sources manifest and commit/push report record the actual documentation commit and remote proof after push.

| Repository | Workspace-relative root | Existing branch | Checkpoint identity |
|---|---|---|---|
| Application | worktrees/notify001b2-ordinary-events | feature/notify004a-adult-web-push | d6f0d34d628ea99aaf6a61177e7e7abc34bb5b9c, verified directly against the remote branch. Previous 45ce121d5fa564078a54cff5a0da204dd88aff40. |
| Documentation | app/public/wp-content/plugins/iexel-club-os-docs | docs/registration-package-step-validation | This six-file closure checkpoint follows 1bc12371ca4b8e016753484d341dc8aaf78942c1. Its resulting Git identity is recorded externally. |

## Academy artifacts and acceptance

| Role | Archive | Files | Bytes | SHA-256 |
|---|---|---:|---:|---|
| Accepted installed runtime | iexel-club-os-ACCELERATED-BATCH-004-R2-ACADEMY.zip | 2,458 | 11,894,865 | 57fc88394ee4dd3ddb63828cf6397af1e43653ea1c0207d95e756d721db93217 |
| Immediate runtime rollback | iexel-club-os-ACCELERATED-BATCH-004-R1-ACADEMY.zip | 2,456 | 11,890,270 | 67a91154a0602c6bcaa46fdeedcb8b07e7f99002df4abf2f3e8a68bed941b23d |
| Historical original Batch 004 | iexel-club-os-ACCELERATED-BATCH-004-ACADEMY.zip | 2,456 | 11,888,215 | c5f42cc4c9881e786760158567a17b5631ea88d0511dac42cf51179e0e87e6ad |
| Historical Player Development acceptance | iexel-club-os-PLAYER-DEVELOPMENT-001-EDUCATIONAL-IMAGERY-003-ACADEMY.zip | 2,453 | 11,878,286 | e4630f332c64dc1ca8c47af3a6448a45293769465238fd2d537817028efc0113 |

The original, R1 and R2 evidence directories are under worktrees/accelerated-batch-004-evidence, worktrees/accelerated-batch-004-r1-evidence and worktrees/accelerated-batch-004-r2-evidence. Before an authorised replacement, follow the backup and release checklist. R1 rollback and R2 re-upgrade were validated on the same disposable database and kept legitimate Person dates, Guardian links and Confirmed Adult records. R2 uses the existing schema, with no data migration. Keep rollback installation and database recovery as separate decisions. After an authorised replacement confirm Web Push stays On. The Product Owner physically confirmed this for R2.

## Delivered and accepted scope

- **PEOPLE-001.** Secretary Add Person detects known youth Players through canonical age classification and offers optional repeatable Guardian rows. It can reuse eligible adults across sibling and family journeys or create independently verified adults. Each Person selection and relationship are independently authorised. AGE-001 and AGE-001A Confirmed Adult remains available where DOB is genuinely absent. Player, new Guardians, relationships, roles, verification and required audits persist atomically, with rollback and safe retry. Adult, age-unknown and Training Only workflows keep their established boundaries. Portal account provisioning is separate.
- **PEOPLE-DUPLICATE-PREVENTION-001.** Canonical identity review and locking protect Person materialisation in applicable Secretary and full-role admin creation, Training Only, registration and Prospect conversion paths, including family reuse. Account and relevant import pathways were inspected. Existing Person reuse is explicit and plausible matches require human review. Shared contacts or surnames alone establish neither identity nor family relationships. Historical duplicate remediation remains separate.
- **PEOPLE-MERGE-SAFETY-001.** Existing server-side containment and read-only duplicate review remain active. Full duplicate merge execution repair requires a separate controlled batch after Academy MVP and is mandatory before unrestricted commercial rollout.
- **R1.** Reusable searchable Parent/Guardian selection supports first name, surname, full and partial names, supported email, phone and Club OS reference. Eligible Person selection is explicit and changing the Person or relationship resets confirmation. Training Members search gained a visible boundary and placeholder.
- **R2.** Existing Guardian Links search gained an unfocused border, accessible focus and distinct Club OS references. NumericDateInput provides Android-confirmed numeric keypad behaviour, eight-digit DD/MM/YYYY formatting, controlled separators, editing, deletion, supported paste, native calendar synchronisation and canonical ISO submission. Authoritative server-side validation distinguishes empty, incomplete, invalid and valid input. Repeated new Guardian rows retain independent DOB states, and youth detection and Confirmed Adult were physically confirmed. Adoption is limited to standard Secretary Add Person and inline new Guardian dates. Training Only retains native controls. Edit Person, Registration, Prospect, Training, Fixtures, Seasons, Finance, scheduling and other date consumers retain their original behaviour.

The exact R2 ZIP passed 62 authenticated browser checks, 407 assertions across seven project validators, 18 database integrity checks and 29 package checks. The Secretary People Permissions validator has its existing HME schema-order failure. The Existing Training Only Player Registration Link validator retains eight pre-existing assertions. Carry the latter into Finance planning. Earlier disposable validation verified all 113 original Synthetic tables were preserved. The closure used read-only evidence and did not query or write either the original Synthetic or the installed Academy database.

## Protected work and release gates

Preserve all eleven protected paths, the original and accepted archives and the separate NOTIFY-004B release gate. The application retains the working-tree notification visibility edit, both NOTIFY-004B tap diagnostics and the unrelated Player Development compatibility validator. The Academy package and committed runtime retain the approved baseline notification file. Documentation retains the unrelated backlog hunks, protected edits in the four pointer documents, older handover and release checklist, and both untracked Academy notes. The committed documentation pointers are small dated additions.

Wider Academy pilot and integrated acceptance are outstanding, including STUDIO-001D, unrecorded role, device, exact-child and relevant workflow outcomes. Qualified goalkeeper content review is separate. Retain professional photography licensing and attribution obligations, commercial media clearance, the exact-generation provenance exceptions for Your Development, Ball Mastery and Finishing, and the existing operational readiness and unrestricted commercial release gates. Academy scope acceptance and unrestricted commercial approval have separate milestones.

## Independent educational workstreams

**PLAYER-DEVELOPMENT-CONTENT-AUDIT-001.** Antigravity reported 117/117 accessible content items reviewed, zero P0, 15 P1, seven P2 and one positive safeguarding observation. The reported PLAYER-DEVELOPMENT-CONTENT-AUDIT-001-EVIDENCE.zip has 43 files, 7,378,304 bytes and SHA-256 73fbb961ec59bf36014fc44c9b319d8fa23630a63db58cc3d9bb6f75631bb60b. The closure verified the reported status against the Product Owner brief. The separate archive was unavailable for independent hash verification. The audit is a content quality review. Qualified goalkeeper coaching review and wider role, exact-child, permission, persistence and physical device validation remain separate.

**PLAYER-DEVELOPMENT-CONTENT-CORRECTIONS-001** follows Batch 005 and precedes final Academy MVP sign-off for material audit findings. Use the actual audit register as authority for Your Progress navigation, truncated development focus, positional and practice mapping, diagrams and badges, factual and reference corrections, quiz wording and distractors, equipment/instruction contradictions, the goalkeeper recommendation and Football Intelligence search. Preserve safeguarding and exact-child access. Minor portrait refinements and broader expansion remain non-blocking.

**PLAYER-DEVELOPMENT-PRACTICE-EXPANSION-001** remains post-MVP. It covers more varied, age- and difficulty-appropriate positional, solo and paired practices, Football Intelligence depth, coaching content and Understand the Game resources. Animated demonstrations and club-created video have their own roadmap entries to avoid duplicating delivery.

**FOOTBALL-QUIZ-001** is separate ChatGPT content preparation for a general quiz bank, independent of Football Intelligence. Target 250 sourced and validated MVP questions in five batches of 50, with 150 as a fallback, including classifications, sources, master CSV and JSON. Expected handover FOOTBALL-QUIZ-001-HANDOVER.md and IEXEL-CLUB-OS-FOOTBALL-QUIZ-MVP-CONTENT.zip. The longer-term proposal is around 1,000 questions across ten categories, ten-question sessions, balanced difficulty, randomised question and answer order, unseen-question priority, scores and replay. Leaderboards, rewards and gamification expansion lack MVP approval. The content handover has yet to be evidenced. Integration needs separate review and authority. Preparation is independent of MVP release gating.

## Approved post-MVP roadmap additions

- **UX-DATE-INPUT-STANDARDISATION-001** extends the reusable date foundation through controlled adoption, preserving date storage, permissions, legacy workflows and time-zone semantics.
- **PLAYER-DEVELOPMENT-ANIMATED-DEMONSTRATIONS-001** adds better practice demonstrations with coaching accuracy, age suitability, accessibility, rights and qualified review. Provider selection is open.
- **PLAYER-DEVELOPMENT-CLUB-COACHING-VIDEOS-001** plans safeguarded club-created demonstrations, editorial approval and withdrawal, appropriate rights and visibility.
- **MATCH-HUB-LEAGUE-TABLES-001** assesses lawful standings feeds or external links, source and freshness, and youth competition visibility.
- **MATCH-HUB-COMPETITION-INTEGRATIONS-001** assesses authorised fixture, result, table and competition connectivity within the existing Match Hub. External data remains under explicit source, ownership and conflict rules.

All five wider initiatives are approved future work, with implementation unstarted. The date standardisation is outside Batch 007 and Academy MVP release gating.

## Agreed development sequence

1. **Batch 005, Finance and Treasurer.** FINANCE-FEES-001 is next alongside the existing Treasurer scope. Await actual club fee arrangements and separate implementation authority. Active Training Membership can be billed without competitive registration or a team assignment, using explicit Training Only targeting. Preserve Match Player entire-club targeting, issued invoices and immutable payments/history, canonical financial classifications, Treasurer permissions, duplicate-charge prevention and auditable transitions. The Product Owner still needs to decide prices, Training Only and Match Player fee structures, mid-cycle timing, next-cycle versus remainder and proposed two-week rule, full difference versus proration, treatment of already issued invoices, Treasurer review versus automation, age coverage, explicit Training Only audiences, sibling discounts and one-off Match Player joining fees.
2. **Focused Player Development corrections.** Schedule the material audit findings after Batch 005 and before final Academy MVP sign-off. Preserve the accepted programme, including PL-026/PL-027 and their local validation.
3. **Batch 006.** Notifications, account and member experience retain their established scope. Preserve the accepted PL-026/027 delivery boundary.
4. **Batch 007.** Global visual/mobile polish and safeguarded Academy feedback retain their agreed scope. Minor mobile Guardian-search placeholder truncation is non-blocking.
5. **Batch 008.** Final Academy MVP readiness, integrated acceptance and release preparation. Unrestricted commercial release requires its own readiness gates.

**Next conversation:** discuss actual club fees, Training Only and Match Player transitions and billing-cycle behaviour with the Product Owner and Product Architect. Review the updated backlog, the previous Training Only validator exception and the revised Project Sources manifest before authorising Finance implementation.
