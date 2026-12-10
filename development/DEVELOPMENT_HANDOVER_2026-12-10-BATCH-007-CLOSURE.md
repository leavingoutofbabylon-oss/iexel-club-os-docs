# Accelerated Batch 007 closure — 10 December 2026

The Product Owner completed physical Academy acceptance of the exact **Batch 007 R5.4** candidate with **14 passed, 0 failed, 0 blocked, 0 untested** across desktop and mobile devices. The Product Architect authorised closing **Batch 007** and establishing the verified application and documentation commits below. Batch 007 Academy acceptance records acceptance within the MVP development checkpoint; **Batch 008** integrated acceptance, production release assurance, and flagship launch remain separately gated and unapproved.

---

## 1. Physical Acceptance Progression & Reconciliation

Historical results are preserved explicitly across every iteration, distinguishing original defects, superseded requirements, subsequent corrections, and final R5.4 acceptance:

| Release | Recorded Physical Result & Disposition | Notes |
|---|---|---|
| **R1** | Local validation baseline (`iexel-club-os-ACCELERATED-BATCH-007-R1-ACADEMY.zip`) | Superseded by R2–R5.4. |
| **R2** | **40 passed, 3 failed, 13 untested, 0 blocked** (plus subsequent regressions reported) | Identified Your Finance / Family Finance regressions, Parent Preview permission leakage, canonical Player stats mismatch, event routing gaps, Secretary feedback inbox separation, and Welfare contact access defects. Reconciled and corrected in R3. |
| **R3** | **38 passed, 2 failed, 0 blocked, 0 untested** (physical priority acceptance, 9 Dec 2026) | Restored Your Finance / Family Finance / Shared Family Finance controls, Parent Preview isolation, canonical Player stats, Committee visibility/RSVP/routing, Secretary read-only Feedback & Club Admin management, Team Hub layout, and Coach visual fixes. Two failed items: Event Actions consolidation and mobile kit picker wrapping; plus 13 PO observations addressed in R4. |
| **R4** | **24 passed, 2 failed, 0 blocked, 1 untested** (27-point focused acceptance) | Verified Finance preservation, recurring invitation consolidation, feedback, Secretary Events, kit picker, Event Actions consolidation, and Audience selector organisation. Failed: Welfare Profile button hover state and mobile refresh icon overlap; Untested: installed iPhone Home Screen PWA refresh. Addressed in R5. |
| **R5** | **29 passed, 0 failed, 0 blocked, 1 untested** (corrected physical acceptance) | Accepted responsive mobile header refresh, North Star administrative link colours, Welfare Profile button hover states, Coach availability controls for eligible non-squad invitees, individual & recurring permanent squad / additional participant removal (`excluded_people`), and participant restoration. Outstanding iPhone Home Screen PWA refresh remained untested at R5 close; recurring recipient-context routing & availability-based removal policy opened R5.1. |
| **R5.1** | **8 passed, 3 failed, 0 blocked, 4 untested** | Accepted confirmed-availability participant removal notification policy (no notice for unanswered, viewed, or `Can't Attend`; consolidated notification for confirmed-available removal) and removal notification Parent routing. Failed: child-specific invitation push routing for individual, recurring, and re-added children; 4 untested: in-app invite routing, personal Coach invite routing, Coach Priority Alert isolation, iPhone Home Screen PWA refresh. Addressed in R5.2. |
| **R5.2** | **Suspended after clean installation** | Suspended after identifying mobile Add People / Event Audience contrast and oversized card defects; Service Worker lifecycle (`skipWaiting`, `clients.claim`, throttled `reg.update()`) and mobile Add People grid wrapping fixes preserved for R5.3. |
| **R5.3** | **36 passed, 0 failed, 0 blocked, 0 untested** *(incl. installed iPhone Home Screen PWA refresh)* | Accepted Event Audience & Add People midnight-blue-and-gold North Star consistency, compact scrolling participant rows, collapsed `Previously removed` disclosure, equal-width mobile `Select group`/`Clear group`, viewport-aware picker list, routing fixes, and installed iPhone Home Screen PWA refresh. Subsequent PO report flagged inconsistent recurring event invitation push delivery, opening R5.4. |
| **R5.4 (Final)** | **14 passed, 0 failed, 0 blocked, 0 untested** | Final Batch 007 Academy-accepted runtime across desktop & mobile: individual and recurring invitation delivery, permanent-squad & additional-invitee restoration notifications, recurring consolidation, Parent and Coach routing, confirmed-availability removal notification rules, Finance preservation, and Event Audience / Add People UX. |

---

## 2. Delivered Scope & Final R5.4 Root Causes Resolved

- **Delivered Batch 007 Features Accepted on Academy:**
  - Personal `Your Events` workspace access for Treasurer-only, Welfare-only, and Secretary operational accounts with strict canonical audience, Guardian-only, and legacy boundaries, plus universal premium red-glass cancelled Event presentation removing misleading active readiness/missing-report prompts while preserving history.
  - Complete **Welfare** enhancements: Emergency Contacts search/team filtering/click-to-call access, five-person pagination, Concern Detail hierarchy, section spacing, mobile responsiveness, and private no-store protection without leaking contacts onto overview responses.
  - **MVP Feedback (`MVP-FEEDBACK-001`):** Canonical known-adult Issues, Fixes & Suggestions submissions, youth Guardian guidance, duplicate suppression, Secretary read-only separated Issues/Suggestions inbox with canonically stored member identity/reference, Club Admin status workflow (`New`, `Under Review`, `Planned`, `Resolved`), and audit trail.
  - **Training Member & Admin People Polish (`TM-002`):** Whole-directory WordPress Admin People search/filter/pagination preservation, Training Member navigation & General Football Development / adult Finance access with safeguarding isolation, and mobile Refresh/navigation refinements.
  - **Finance & North Star Visual Polish (`VIS-ADD-001–005`, `UX-LANGUAGE-001`, `UX-PERSONALISATION-001`):** Banner/textarea/dropdown contrast, Finance evidence separation, North Star administrative link consistency, Welfare Profile button states, authoritative first-name greetings (`WorkspaceGreeting`), contextual `Your` terminology, Event Actions Hero More consolidation, shared Kit Colour Picker mobile layout, and Event Audience / Add People North Star presentation + individual/recurring participant removal & restoration.
  - **Confirmed R5.4 Notification Root Cause (`R5.4-01`):** `PushPilot::event_delivery_context()` (`app/core/Communications/PushPilot.php`) previously called non-existent `$this->kernel->events()->for_series($series_id)` for consolidated recurring event notifications (`is_recurring = true` with non-empty `series_id`). At queue dispatch (`PushDeliveryQueue::dispatch_one()`), every recurring invitation push threw a fatal `\Error`, caught as `terminal_failure` (`EVENT_ACCESS_REVOKED`), while single-event notifications delivered normally. Replaced `for_series()` with canonical `$this->kernel->events()->creation_series_ids($series_id)` + `find($sid)`.
  - **Legacy Service Worker Ambiguity & Revoked Guardian Protection (`R5.4 §5`):** Hardened `PushPilot::latest_event_communication_for_tap()` and `authorize_destination()` to classify active candidates by recipient capacity (retaining `accepted`-first priority when unambiguous) and fall back deterministically to existing safe authorised destinations (`/club-os/events/`, `/club-os/events/?event_persona=parent`, or `/club-os/messages/`) without guessing when `notice=0` sees conflicting active capacities in either creation order. Hardened `EventCommunicationContextResolver.php` so revoked Guardian links for recorded subject children cannot fall back to `$family_hints` even if another sibling attends the same event.

---

## 3. Open P2 Observation Added to Batch 008 Acceptance

- **`UX-WORKSPACE-001 — Multi-device Workspace Continuity` (Classification: P2 intermittent observation, pending reproduction — OPEN):**
  - Immediately after R5.4 installation while using desktop PWA and mobile simultaneously, Event Audience showed current team and previously removed participants, expected removal controls were temporarily absent, and clicking Add People navigated to Secretary instead of Coach Add People. After closing mobile and restarting desktop, normal behaviour returned and all 14/14 R5.4 acceptance tests passed across desktop and mobile.
  - Root cause remains unconfirmed (do not attribute definitively to propagation, caching, Service Worker state, or concurrent device use).
  - **Explicit Batch 008 Acceptance Gate Added:** Reproduce and validate simultaneous desktop + mobile sessions, same multi-role account operating in different workspaces, independent cross-device workspace continuity, Coach Event Audience & Add People routing, participant controls, notification-driven workspace switching, refresh/relaunch/auth continuity, PWA/Service Worker transitions post-upgrade, fresh server-side authorisation regardless of selected workspace, and zero cross-role disclosure or unauthorised mutation before production release.

---

## 4. Roadmap Continuity Preserved

- **Priority Early Post-MVP Enhancement (Documentation Only — Not Implemented in Batch 007):**
  - **`EVT-RESPONSES-001 — Unified Team Responses and Bulk Participant Management`:** Consolidate separate `Squad Availability` and `Team Responses` into one interactive Coach component inspired by Tactical Studio / Line-up Builder / Tactical Centre / Drill Centre circular player photos, initials fallbacks, and compact selection patterns (*Minimal Administration. Maximum Engagement.*) — strictly for availability management (no football pitch, tactical positions, formations, or substitute assignments), using `Available` / `Awaiting Response` / `Unavailable` groups, compact horizontal scroll default on mobile with optional/desktop expanded grid, tap-to-select without drag-and-drop, canonical availability/participant writes only, preserved response provenance/safeguarding/audit, and a mandatory read-only component & bulk-overwrite assessment plus Product Architect approval before implementation.
- **Outstanding Pre-MVP Requirements Retained (Not Implemented in Batch 007):**
  - `FIN-OPENING-001` (Financial onboarding, opening member balances, carried-forward arrears).
  - `MATCH-QUICK-RESULT-001` (Quick Match Result / Skip Match Mode).
  - `EVT-REMINDER-001` (Automatic upcoming event reminders for individual & recurring events).
  - League Tables Lite (`LEAGUE-TABLE-001`) and Match Media Lite (`MEDIA-001`).
  - Committee Voting (`COMMITTEE-VOTING-001`) and Football Learning Journeys (`FOOTBALL-LEARNING-JOURNEYS-001`) requirement/discovery review.
  - Batch 008 integrated acceptance (`BATCH-005A`, `UX-WORKSPACE-001`) and production release assurance.
- **Major Post-MVP Priority Retained:** Full Finance & Accounting expansion (`FIN-POST-001..008`, Grants & Funding) and deferred hosted private attachment activation (`DEPLOY-SETUP-001` / `SETUP-UX-001`).

---

## 5. Exact Accepted Packages, Schema, Commits & Preservation

| Artifact / Repository | Exact Details |
|---|---|
| **Accepted Candidate ZIP** | `worktrees/accelerated-batch-007-r1-release-evidence/iexel-club-os-ACCELERATED-BATCH-007-R5.4-ACADEMY.zip` · `2,501` runtime files · `12,073,804` bytes · SHA-256 `d0a0783afb1249a25b7398e981e0d0060279ea533cda37e2d5663d3e2dcd550f` |
| **Compatibility Recovery ZIP** | `worktrees/accelerated-batch-007-r1-release-evidence/iexel-club-os-ACCELERATED-BATCH-007-R5.4-COMPAT-ROLLBACK-ACADEMY.zip` · `2,493` runtime files · `12,012,124` bytes · SHA-256 `e21b0bc3ddb6e90f7b4088cbaf18d323845a5bd64a8e0c6a739f631ce79fb464` |
| **Schema / Data Versions** | Schema `2026.12.7` · Data `2026.10.4` |
| **Application Branch & Commit** | `feature/notify004a-adult-web-push` @ `727f93d97ebdb0fc8245d0661bd5d7257cbe6143` (`114` reconciled runtime paths matching candidate ZIP) |
| **Documentation Branch** | `docs/registration-package-step-validation` (remote documentation SHA verified in closure evidence & report) |
| **Automated Validation Summary** | Candidate completeness `29/29`, Recovery `30/30`, Autoload `1,318`/`1,310` (`0` mismatches), R5.4 live `23/23`, PushPilot `5/5`, R5.2 `6/6`, R5.1 `35/35`, R5 `51/51`, R4 `70/70`, 10-workspace browser/workflow matrices `64/64 + 64/64`, SW/non-leakage `5/5`, same-DB Candidate→Recovery→Re-upgrade rehearsal `14/14` + `15/15` exclusion proof, isolated fresh install (`b7r54fresh_`) `6/6`. |
| **Preserved Operational State** | Academy automated membership billing paused; December billing intact; next generation `1 January 2027`; five-minute Academy scheduler active; private attachment activation formally deferred post-MVP; disposable fixture restored to `b5a_` with ports `19991`/`19992` closed; NOTIFY-004B (`EventNotificationVisibility.php` + 4 validator files), unrelated documentation modifications, all historical archives, and setup pack preserved untouched. Batch 008 gates and production deployment remain **open** and **unauthorised**. |

[Living backlog](CLUB_OS_DEVELOPMENT_BACKLOG.md) · [Experience roadmap](CLUB_OS_EXPERIENCE_REVIEW_AND_ROADMAP.md) · [Integrated acceptance register](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) · [Release strategy](CLUB_OS_MVP_TO_PRODUCTION_RELEASE_STRATEGY.md)
