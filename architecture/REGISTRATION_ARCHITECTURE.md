# Registration Architecture

**Source of truth:** `app/core/Registrations/`
**Last verified:** 2026-07-24

---

## Overview

The Registrations module manages the player registration workflow for both administrators and families. Parents can submit registrations through the portal; administrators review and approve them.

---

## Registration Lifecycle

| Status | Description |
|---|---|
| `draft` | Started but not submitted |
| `submitted` | Submitted by parent, awaiting review |
| `under_review` | Being reviewed by administrator |
| `approved` | Approved; player is active |
| `rejected` | Rejected by administrator |
| `withdrawn` | Withdrawn by parent |

---

## Registered Training Only to Match Player progression

A Registered current-Season record is a prerequisite for progression. Competitive eligibility is a separate check. `TrainingMatchPlayerTransitionService` derives the permitted targets from the canonical Person DOB and the active Season using `GrassrootsCompetitiveAgePolicy::eligible_competitive_groups_for_person()`, as used by direct Team Assignment. The Training Membership group continues to describe training participation.

The same calculation runs over the locked Person, Season and target Team Season before ending Training Only or creating a competitive assignment. The repository still enforces competitive age eligibility and Registered status at the write boundary. A failure leaves participation, Registration and Finance untouched. Existing successful transitions keep their 005F Treasurer review. [AGE-ELIG-001 implementation handover](../development/DEVELOPMENT_HANDOVER_2026-12-07-AGE-ELIG-001.md)

AGE-ELIG-001 is functionally closed. The Product Owner accepted 18/18 physical Academy checks. Historical eligibility assessment stays read-only in Batch 008 and the original Academy impact remains unverified. [Closure handover](../development/DEVELOPMENT_HANDOVER_2026-12-07-AGE-ELIG-001-CLOSURE.md)

## Domain Entities

| Entity | Class | Table |
|---|---|---|
| Player registration | `PlayerRegistration` | `player_registrations` |

---

## Services

| Service | Responsibility |
|---|---|
| `PlayerRegistrationService` | Registration CRUD and lifecycle transitions |
| `PlayerRegistrationValidator` | Validate registration inputs |
| `PlayerRegistrationRepository` | Database access for registrations |
| `ParentRegistrationPortalService` | Portal-specific registration workflow for parents |

---

## Portal Registration Flow

1. Parent navigates to `/club-os/register` or clicks "Register a player" in their dashboard.
2. `PortalRegistrationWizardPage` renders a multi-step registration form.
3. Autosave is supported via the `iexel_registration_autosave` wp_ajax action, processed by `RegistrationPortalRequestHandler`.
4. On submission (both save draft and final submit), `PortalRegistrationWizardPage::handle_request()` processes the normal portal POST flow and updates the `PlayerRegistration` record.
5. Administrator reviews the submission in the Review Queue admin page.
6. Administrator approves or rejects the registration.

---

## Status

**MVP Complete.** Administrator and family registration workflows are implemented. The review queue, approval and rejection flows are operational.
