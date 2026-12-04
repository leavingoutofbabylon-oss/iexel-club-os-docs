# IEXEL Club OS development handover — 4 December 2026

**Status at this checkpoint.** Player Development is Academy accepted, committed and pushed. The Product Architect approved this continuity handover, the selective backlog update and four dated documentation pointers. **Next development scope is Accelerated Batch 004, awaiting a separate start instruction.**

## Product and release position

Your Club OS is a WordPress operating system for grassroots football clubs. The Operational MVP prioritises the approved club workflows, clear role-based member and staff experiences, limited administration, safe handling of children and family information, reliable operational communications, and safe installation and recovery. Reuse the North Star design system and canonical football, people, eligibility, event and communication services. Product development and release engineering remain coordinated tracks.

Read the application `AGENTS.md` first and follow the engineering rules and ownership in the [Master Developer Guide](MASTER_DEVELOPER_GUIDE.md). Use the [living Development Backlog](CLUB_OS_DEVELOPMENT_BACKLOG.md) for current scope, the [Sprint Releases](../SPRINTS.md) and [Experience Review and Roadmap](CLUB_OS_EXPERIENCE_REVIEW_AND_ROADMAP.md) for historical evidence and direction, and the [release strategy](CLUB_OS_MVP_TO_PRODUCTION_RELEASE_STRATEGY.md) for release gates. This dated handover resolves conflicting older current-status snapshots. Historical outcomes keep their original scope.

| Repository | Workspace-relative root | Branch | Verified Player Development closure HEAD |
|---|---|---|---|
| Application | `worktrees/notify001b2-ordinary-events` | `feature/notify004a-adult-web-push` | `45ce121d5fa564078a54cff5a0da204dd88aff40` |
| Documentation | `app/public/wp-content/plugins/iexel-club-os-docs` | `docs/registration-package-step-validation` | `2c86566cdb1559644049a55ff7cafea30e596557` |

The application commit added 220 runtime paths and modified 38. The documentation commit changed only the approved Player Development backlog sections. Both indexes were empty after the pushes. The original Synthetic runtime and configuration were reverified using read-only file hashes. The prior isolated validation verified all 113 database tables and removed its disposable copy. The commit checkpoint did not access the database.

### Working-tree preservation

- **Application.** Preserve the modified `app/core/Events/EventNotificationVisibility.php`, untracked `tools/validate-notify004b-tap-diagnostic.php` and `tools/validate-notify004b-tap-diagnostic-browser.cjs`, and the separate untracked `tools/validate-player-development-compatibility.php`. The accepted ZIP and committed runtime carry the approved notification file from the pre-Player Development HEAD. The separate NOTIFY-004B diagnostic changes remain outside this release and retain their existing containment and release gate.
- **Documentation.** Protected existing edits are in `SPRINTS.md`, `development/MASTER_DEVELOPER_GUIDE.md`, `development/CLUB_OS_EXPERIENCE_REVIEW_AND_ROADMAP.md`, `development/CLUB_OS_MVP_TO_PRODUCTION_RELEASE_STRATEGY.md`, `development/DEVELOPMENT_HANDOVER_2026-09-30.md` and `development/RELEASE_CHECKLIST.md`. The two protected untracked Academy notes are `development/ACADEMY_PASSWORD_RESET_EMAIL_TESTING.md` and `development/ACADEMY_REGISTRATION_PACKAGE_PROGRESSION_REPAIR_2026-10-22.md`. The living backlog also retains unrelated unstaged changes from before the Player Development commit. Stage future changes selectively.
- The commit checkpoint preserved all 11 protected paths and 142 baseline archives. Keep the accepted ZIP and rollback archives immutable.

## Completed batches and evidence boundary

| Delivery | Verified status |
|---|---|
| Accelerated Batch 001 | Academy-accepted staff-compliance notifications, reminder and identity safeguards committed and pushed at `3cbe92d`. Preserve the recorded device, concurrency and merge exceptions. |
| Accelerated Batch 002 | Academy-accepted shared multi-Guardian Back My Game behaviour, Parent Preview and Welfare refinements committed and pushed at `9b4f200`. That multi-Guardian use case has its own authority. |
| Accelerated Batch 003 | Implementation formally closed. Accepted lineup and prospective goalkeeper history, tactical/coaching workflow, catalogue and event changes are recorded at their separate checkpoints, including lineup `16414c2` and library `f39afef`. Lineup physical checks were 23/23 and 12/12, and library physical checks were 21/21. Outstanding integrated STUDIO-001D outcomes transferred to the controlled pilot. |
| Player Development | Product Architect visual review completed and Product Owner confirmed 5/5 physical Academy checks on the accepted Educational Imagery 003 candidate. The complete application and selective backlog update are committed and pushed at the HEADs above. Local validation and physical acceptance evidence have separate records. |
| Batch 004 onward | Batch 004 scope agreed and unstarted. The remainder of the MVP and public release roadmap retains its own decisions, validation and approvals. |

The accepted programme includes all six areas, both Learn from the Greats editions, 24 Player and 12 Coach profiles, eight positional pathways, 36 original practices, 24 Football Intelligence questions, eight Understand the Game topics, Surprise Me, and safeguarded Your Development integrated with Your Progress. Premium discovery uses existing Discovery Rows and Journey Tabs, responsive artwork and shared Photography & Content Credits. Preserved boundaries include Player-own visibility, linked-child Guardian support, read-only Parent Preview, scoped Coach actions and independent tactical and training copies.

**PL-026** uses canonical expandable fixture statistics beneath authorised season aggregates. **PL-027** uses participant-safe completed Match Report links on eligible milestones and fixture rows. Both were implemented and locally validated under Player Development. Wider integrated physical checks remain due where unrecorded. Batch 006 has no duplicate delivery obligation.

## Operating rules and safeguards

- Keep the canonical Person, roles, relationship, assignment, competition, report and financial ownership models. Account provisioning, administrative capabilities and member identity each need their own checks.
- Reuse established services, design components and scheduled jobs. Scope every release, preserve historical evidence, use idempotent migrations through UpgradeRunner where required and rehearse upgrade and recovery in isolated environments.
- Enforce current actor, relationship, exact child, team and visibility server-side. Validate and escape inputs and outputs, verify write authority and nonces, default to least privilege and record auditable outcomes. Use controlled fictional fixtures for development and validation. Retain role restrictions on communications and the prohibition on private adult-to-youth channels.
- Use the established programme retention schedule for development records. Club Admin operates authorised requests and erasure. Welfare or Safeguarding Lead handles applicable hold escalation. Review inactive objectives and holds, minimise audit metadata, preserve retention through recovery, and remove relationship-based access immediately on revocation. Club adoption and operator checks remain due before live use.
- Stage explicit path lists, inspect staged content and resolve material scope or safeguarding changes before proceeding. Keep acceptance, branch pushes, release approvals and deployment distinct.

## Academy package and rollback

The latest accepted installation candidate is **`iexel-club-os-PLAYER-DEVELOPMENT-001-EDUCATIONAL-IMAGERY-003-ACADEMY.zip`**, stored with the Educational Imagery 003 evidence under `worktrees/accelerated-batch-003-evidence/`. It contains **2,453 files** and is **11,878,286 bytes**. SHA-256 `e4630f332c64dc1ca8c47af3a6448a45293769465238fd2d537817028efc0113`.

The accepted build has 7/7 heroes, 8/8 skill images and 22/22 production exports. Its evidence includes 164/164 authenticated local visual checks, 58/58 exact-ZIP browser checks and 42/42 sampled contrast checks. The commit checkpoint reconciled all runtime hashes and verified 33 Git line-ending normalisations against the approved index hashes. The accepted ZIP itself is unchanged.

The immediate presentation rollback is Educational Imagery 002, SHA-256 `e366ff6e68f47bf6923b156ba55eb50f93337dd535cc88702f9f6ed6c7943074`. It restores the earlier presentation and retains the existing records. The separate Player Development compatibility rollback, SHA-256 `9e146f7fb0db858ab1e32eeb06eb7aa2ad30879d2425165af0980cb917152fb8`, must be used within its documented same-database limitations and retention/erasure safeguards. Verify the target, operator authority, exact package hash, backup and recovery path before a separately approved WordPress replacement. Verify that Web Push remains On after each Academy replacement.

## Outstanding obligations and independent work

| Obligation | Owner and next milestone |
|---|---|
| Wider Academy integrated physical pilot | Product Owner with engineering and selected role/device cohorts. Before Academy MVP sign-off, record uncompleted Coach-to-Match/Training-to-family, STUDIO-001D, exact-child, stats/report, goalkeeper-history, mobile/native-PWA, notification and relevant recovery outcomes. Retain individual case evidence. |
| Qualified goalkeeper content | Qualified goalkeeper reviewer, with Welfare/Safeguarding Lead. Review relevant Player Development recommendations and previously recorded goalkeeper/finishing resources before specialist practical endorsement. Keep existing practice safeguards. |
| Commercial media and platform release | Product Owner, rights and release leads. Confirm public/commercial rights and existing professional photography attribution obligations. Exact generation records for Your Development, Ball Mastery and Finishing remain unverified under the recorded Academy-use authorisation. Keep applicable platform policy, physical device, hosting, clean install, retained-data upgrade/recovery and separate Treatment B pitch gates. |
| PLAYER-DEVELOPMENT-CONTENT-AUDIT-001 | Independent Antigravity browser audit. Review factual accuracy, educational value, profiles, positioning, quizzes, practice suitability, age and safeguarding across Player and Coach paths. Record material safety/content defects for disposition before affected content release. The audit has no authority to change application or repository files. |
| Football Quiz & Knowledge Bank | Independent ChatGPT preparation of a future general football question catalogue. Existing Football Intelligence stays under Player Development. This preparation can proceed in parallel with the MVP programme. |
| PLAYER-DEVELOPMENT-PRACTICE-EXPANSION-001 | Post-MVP roadmap. Add meaningful progression across positions, skills and professional profiles, prioritising individual and paired practices with explicit safety and supervision. Earlier defects use normal triage. Gamification, rewards, leaderboards and separate educational games remain deferred. |

**Open Product Owner decisions.** Issue the separate Batch 004 start instruction. Confirm the pilot cohort, exposure and final MVP sign-off separately. Pending D4–D8 finance and training-only details, D9/D10 notification/account policy, D11 feedback permissions, D12 Pay-to-Play and optional features, and commercial/policy approvals remain governed by the current backlog. Treat suggested defaults as proposals wherever an approval is unrecorded.

## Remaining MVP sequence

1. **Batch 004** — `PEOPLE-001` and `PEOPLE-DUPLICATE-PREVENTION-001` under active `PEOPLE-MERGE-SAFETY-001`.
2. **Batch 005** — Treasurer mobile and fundraising payment methods, Training Only fees and transition billing, subject to the recorded policy decisions.
3. **Batch 006** — Remaining notification, account and member experience items. PL-026/027 remain with Player Development.
4. **Batch 007** — Agreed global visual/mobile polish and safeguarded Academy feedback.
5. **Batch 008** — Final Academy MVP and distinct commercial readiness gates. Full merge execution repair remains after Academy MVP and mandatory before unrestricted commercial release. Pilot and release assurance may progress in parallel when the relevant exposure prerequisites are met.

## Exact Batch 004 boundary

**PEOPLE-001 — inline Parent/Guardian capture.** In Secretary Add Person at `/club-os/secretary/people/new/`, use canonical age classification to detect a known under-18 Player and offer inline Parent/Guardian capture. The Product Owner approved one or multiple Parents/Guardians in a single youth Player creation submission, with optional repeatable sections. An authorised Secretary may explicitly select eligible existing canonical Person records from name, email and phone suggestions or create new canonical Parent/Guardian Persons. Assess each Guardian's identity, eligibility and relationship independently. Reuse an existing eligible Guardian for siblings, prevent duplicate Persons and relationship records, and create only explicitly authorised active `parent_of` or `guardian_of` links. Persist the Player, all newly created Guardians and their authorised links atomically. If a required part fails, recover without partial writes. Keep portal account provisioning separate and do not start it automatically. A two-Guardian cap requires an established technical or safeguarding justification.

**Confirmed Adult.** Reuse the existing Confirmed Adult capability from AGE-001 and AGE-001A for each inline Parent/Guardian creation. Use `PersonAgeClassification::classify_person()`, including the planned Guardian Links alignment. A valid under-18 DOB establishes `KNOWN_YOUTH`. A valid adult DOB establishes `KNOWN_ADULT`. Invalid or future DOB fails safely to `AGE_UNKNOWN`, even if there is previous adult confirmation. When DOB is absent, an active authorised manual adult confirmation can establish `KNOWN_ADULT`. Roles alone establish no adult status. Reuse the existing reasons `known_personally`, `confirmed_in_person` and `other_club_verification`, and the current capability checks, persistence, audit logging, revocation and downstream eligibility rules. Assess each Guardian independently. Maintain adult confirmation, relationship authorisation and portal account provisioning as separate checks. Preserve existing safeguards and use only real dates of birth.

**PEOPLE-DUPLICATE-PREVENTION-001.** Audit and harden canonical creation paths including youth registration, Guardian matching and reuse, sibling registration, staff creation, Secretary Add Person, account linking and imports. Shared contact data can prompt review. An authorised human chooses verified reuse. Keep read-only duplicate review and fail-closed execution containment under `3cbe92d`. Automatic merges or relationship inference from shared contacts remain outside scope.

## Starting a new development conversation

1. Provide this handover, `AGENTS.md`, the authoritative guides and the current Backlog Batch 004 section. Verify the local and remote heads, branch, actual Git status, protected bytes and approved package before applying any changes.
2. Supply a separate authorised Batch 004 instruction. Define explicit source, identity and safeguarding boundaries, confirm unresolved scope affecting the batch, inspect current code and prepare focused validation of canonical creation, permissions, rollback and duplicate review.
3. At each significant accepted batch, record the authorising decision, exact artifact and test evidence, approved paths, actual local and remote heads, outstanding obligations and next authorised task. Update the living backlog, relevant sprint and roadmap entries and the handover when they need to change. Use a targeted checkpoint for minor work. Seek approval for protected edits and keep the original historical records.
4. Reconcile the Project Sources manifest against the repository after a significant checkpoint. Use the repository as the authority when a copied source or chat report differs from it.
