# AGE-ELIG-001 development handover — 7 December 2026

**Status.** Corrected and locally validated. The mandatory pre-MVP gate stays open for Product Architect review and Academy physical acceptance. No installation, staging, commit or push. Batch 005F retains its accepted closure.

This is the local implementation record. The subsequent [closure handover](DEVELOPMENT_HANDOVER_2026-12-07-AGE-ELIG-001-CLOSURE.md) records 18/18 Academy acceptance and the remaining release gates.

## Reproduction and implementation

The exact accepted 005F application offered U13 and U14 on the direct Secretary Team Assignment form for a synthetic natural U13 player training with U14. Move to Match Player showed U14 and U15. Both the transition's dropdown and its initial validation used the Training Membership group as the baseline. The downstream Team Assignment repository independently applied the correct canonical DOB/Season rule. A real authenticated 005F form submission of the displayed U15 option failed and rolled back. A state comparison showed unchanged Training Membership, assignments, Registration, financial records, Push jobs and person audit. The exact tested path did not persist an ineligible assignment. The original Academy record and historical impact remain unverified.

The transition now checks canonical Person DOB and the active Season for both the selector and the locked, server-side pre-write check. It calls the same `GrassrootsCompetitiveAgePolicy` entry point as direct Team Assignment. Established permitted play-up, the first competitive birthday exception and Senior eligibility remain canonical. Invalid age evidence or an unavailable Team is rejected. The Secretary request handler validates the submitted Team ID as a positive integer and retains the route-specific nonce, workspace capability, Person and delegated approval checks. The final assignment repository remains a second enforcement point. A successful transition still ends Training Only, creates one assignment and records one 005F Treasurer review. Existing Registration, payment, billing and notification operations retain their accepted boundaries.

## Exact packages

| Archive | Runtime files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-AGE-ELIG-001-ACADEMY.zip` | 2,484 | 11,976,799 | `aa7db4532453112ad5f47b1b5e62605a382b46270cfb6d9ed99f657a200823d2` |
| `iexel-club-os-AGE-ELIG-001-COMPAT-ROLLBACK-ACADEMY.zip` | 2,484 | 11,977,123 | `055a5f4631736563b42808da1303f6138049472162f6789c3a57f8fceb5f7e85` |

Artifacts, runtime manifests, validation matrix, synthetic screenshots and retained-database fingerprints are in `worktrees/age-elig-001-release-evidence/`. Schema remains `2026.12.6` and data remains `2026.10.4`. There is no migration or backfill.

The compatible recovery derives from accepted 005F and holds **Move to Match Player** at the preview and mutation boundaries, including delegated progression. It preserves Registration and Training Membership reads and the rest of the 005F runtime. Use that dedicated recovery ZIP with the same retained database if the corrected candidate must be withdrawn. The unmodified 005F archives contain the reproduced misleading selection and are preserved for historical evidence. Confirm that recovery shows the hold, no assignment is created via that route and December records and 1 January 2027 remain present. Reinstall the exact candidate when approved, then verify canonical choices and a normal authorised decision. Keep automated billing paused throughout.

## Historical impact

The local exact 005F reproduction demonstrates rollback for the reported route and target. It gives no count of Academy assignments or of effects on older or imported records. The assessment in the evidence directory reads transition audit metadata and resolves only the linked canonical Person, assignment, Team Season and Season. It applies the historical assignment date where required, with the correct fixed cutoff for the recorded Season. It reports aggregate categories and exposes no child identifiers or DOBs. Candidate findings for historical rows require corroboration if the original DOB, Team Season group, date or policy is uncertain. No automatic history repair or Finance adjustment is authorised. Use a separately approved offline, access-controlled copy if actual Academy impact must be assessed.

## Focused physical Academy acceptance

1. Obtain Product Architect approval and take a fresh matched files-and-database backup. Verify the candidate SHA-256 and use normal WordPress plugin replacement. Confirm the existing Web Push subscription preference is retained. Check schema/data versions after update.
2. On authorised test identities and matching active Team Seasons, compare both Secretary routes for natural U13 training with U14. The transition must offer U13 and permitted U14 and exclude U15. Verify the keyboard-accessible Team selector and readable controls on desktop and on a physical phone.
3. Perform one natural-cohort transition and one permitted play-up on separate sanctioned fixtures. Verify one active Team Assignment, ended Training Membership and unchanged Registered state for each. Confirm one Treasurer review and Priority Alert, including the correct exclusion or £0 recommendation where applicable. Retry only the designated test flow and confirm no duplicate.
4. Confirm a representative unavailable or stale target, or the wrong role, fails safely using the approved test plan. Verify no membership, Registration or Finance delta. Use native local evidence for deliberate invalid submission details.
5. Recheck accepted direct assignment, ordinary team transfer and Match Player to Training Only as proportionate spot checks. Confirm December billing and the 1 January 2027 next generation remain present, with automated billing paused. Keep physical Web Push delivery, the 13 integrated cases and Batch 008 release gates separate.

## Continuity

Application `feature/notify004a-adult-web-push` remains at `5a136f829e29fa0d06f13859653477cd6d5ade23`. Documentation `docs/registration-package-step-validation` remains at `12ba618d520dfeef25d79307afb52832f488d20d`. Batch 006, Batch 007, Batch 008, Training Member commitments, Media Centre proposals and approved post-MVP Finance work remain recorded. The 005F standalone sibling validator bootstrap exception and passing native sibling evidence remain historical. The separate Prospect offline test fails identically on accepted 005F and AGE-ELIG-001. The native Prospect lifecycle regression passed.
