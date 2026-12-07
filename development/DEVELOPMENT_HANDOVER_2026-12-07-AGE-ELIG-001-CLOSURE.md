# AGE-ELIG-001 functional closure — 7 December 2026

## Acceptance and disposition

AGE-ELIG-001 is functionally closed and Academy accepted. The Product Owner confirmed **18/18** focused physical checks and the Product Architect approved the source checkpoint. The Product Owner took a fresh matched runtime and database backup, verified both approved ZIP checksums and installed the candidate successfully.

Both Secretary routes offered U13 and U14 for a natural U13 player training with U14. U15 was absent. Cancellation preserved Training Membership. Eligible transitions succeeded with exactly one appropriate Treasurer review, and Priority Alerts worked. Reverse transitions, ordinary assignments and existing membership, team and Finance records were preserved. Desktop and mobile showed consistent eligibility. December billing remains intact, 1 January 2027 is next and automated billing remains paused.

On the exact local 005F baseline, the transition used the Training Membership group for its options and initial check. The final canonical write boundary rejected the local U15 attempt and the transaction rolled back safely. The accepted correction uses the same Person DOB, active Season and competitive age policy as direct Team Assignment. Original historical Academy impact remains unverified. [Implementation evidence and checklist](DEVELOPMENT_HANDOVER_2026-12-07-AGE-ELIG-001.md)

## Accepted runtime and recovery

| Archive | Files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-AGE-ELIG-001-ACADEMY.zip` | 2,484 | 11,976,799 | `aa7db4532453112ad5f47b1b5e62605a382b46270cfb6d9ed99f657a200823d2` |
| `iexel-club-os-AGE-ELIG-001-COMPAT-ROLLBACK-ACADEMY.zip` | 2,484 | 11,977,123 | `055a5f4631736563b42808da1303f6138049472162f6789c3a57f8fceb5f7e85` |

Schema `2026.12.6` and data `2026.10.4` are unchanged. The dedicated recovery holds Move to Match Player and preserves the rest of 005F. Use the exact recovery ZIP with the retained database if withdrawal is authorised. The exact local rehearsal preserved 24 tables, notification preferences and the billing pause across candidate, recovery and re-upgrade. Both accepted archives, their manifests and test evidence are retained under `worktrees/age-elig-001-release-evidence/`. The closure report and independent remote verification are under `worktrees/age-elig-001-closure-evidence/`.

The older Prospect offline validator fails identically on 005F and AGE-ELIG-001. Native Prospect conversion passed. The legacy football-age source validator expects the retired Training Membership-based minimum check. The accepted route uses the canonical policy and passed native first-competitive birthday, age-floor and Senior exception checks. PHPCS was unavailable locally.

## VIS-ADD-005 and remaining release work

**VIS-ADD-005 — Target Team select resting border.** Secretary → Training Members → Move to Match Player → Join Competitive Team. On desktop, Target Team lacks a clearly visible resting border and gains a visible border on focus. The control remains functional and all eligibility checks passed. In Batch 007, add a clearly visible resting border, clear dropdown indicator, consistent padding and rounded corners, visible keyboard focus and consistent desktop/mobile presentation. Reuse established shared form components where appropriate. Coordinate with VIS-ADD-001 through VIS-ADD-004 and the relevant Antigravity form-control work packages. Preserve eligibility and existing interactions.

- **Batch 008 read-only historical assessment.** The synthetic evidence does not establish actual historical Academy impact. Use only the approved, privacy-minimised procedure with the recorded Season and assignment-date evidence on a separately authorised offline copy. Historical assignments, memberships, registrations and Finance records require separate authority for any change.
- **Outstanding acceptance and release gates.** Physical Web Push and all [13 wider integrated physical cases](BATCH-005A-INTEGRATED-ACCEPTANCE-REGISTER.md) remain open. Preserve Batch 008 provider lifecycle, security, safeguarding, commercial and production readiness gates. Production deployment remains unauthorised.
- **Next controlled checkpoint.** Remaining essential Player Development corrections under `PLAYER-DEVELOPMENT-CONTENT-CORRECTIONS-001`, governed by the approved audit register. This closure starts no implementation.

Both source checkpoints start from application `5a136f829e29fa0d06f13859653477cd6d5ade23` on `feature/notify004a-adult-web-push` and documentation `12ba618d520dfeef25d79307afb52832f488d20d` on `docs/registration-package-step-validation`. The closure verification report records the resulting local and remote commits.
