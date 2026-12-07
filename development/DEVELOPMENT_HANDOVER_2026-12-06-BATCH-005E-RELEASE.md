# Batch 005E release validation handover

**6 December 2026 · Shared Family Finance · Product Architect release review**

Batch 005E remains open. I1 shared financial consent, I2 canonical secondary-Guardian checkout and I3 invoice part payments were tested locally. Exact-package WordPress and transport-double evidence is available for release review. Hosted merchant behaviour and Product Owner physical acceptance remain separate.

## Repository and package checkpoint

| Repository | Branch | Verified local and remote HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `50c5779494a3bcf8aff3a5529ccf05ade480891d` |
| Documentation | `docs/registration-package-step-validation` | `272ab6042b9d30e3a51ba8afd62ead7775d3f0d5` |

Both indexes are empty. The authorised work contains 34 application runtime paths and seven application validation paths. The current documentation checkpoint adds this dated handover and one selective backlog entry. Earlier discovery, implementation and entry-gate records are retained. The release evidence directory is `worktrees/accelerated-batch-005e-release-evidence` in the local Club OS workspace. The exact inventories, per-file manifests, preservation receipt, browser evidence and executable recovery scripts are there.

| Exact package | Runtime files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-ACCELERATED-BATCH-005E-SHARED-FAMILY-FINANCE-ACADEMY.zip` | 2,480 | 11,959,133 | `7f2862a7d7d973bf8d0deb96474e62fa8b6305faeb59a53cee7977320ac9a27c` |
| `iexel-club-os-ACCELERATED-BATCH-005E-SHARED-FAMILY-FINANCE-COMPAT-ROLLBACK-ACADEMY.zip` | 2,474 | 11,941,855 | `67ff44019eb37f9e05096f0821f98133a615dc8c0a46b567270e6de7e80606f1` |

The recovery package is the accepted 005D Your Finance runtime, SHA-256 `e3db4067f778be04823dfe5a80999ebb5468175b1bd93d839ad279800f570fe6`, plus 12 runtime changes. The exact patch is `RECOVERY-ONLY.patch`. Both 005E archives use schema 2026.12.5 and data version 2026.10.4.

## Final release corrections

- The existing active Treasurer SumUp settings now store attested GBP invoice limits against the currently configured Sandbox merchant. The authenticated save verifies the merchant and provider-reported sandbox status with a read-only request. Members get setup guidance until confirmed limits are available. The configured amounts apply to the specific merchant credential pair, and creation checks them again immediately before the provider request.
- The invoice detail uses canonical result evidence and an exact invoice attempt for payment feedback. Desktop, 390px and 320px checks cover the full default and keyboard-selected part amount, along with separate shared liabilities and payment history.
- Provider reference lookup checks checkout identity, merchant, currency and exact amount before attaching a recovered ID. A local expiry alone holds the reservation. Provider expiry or verified deactivation can release it. The existing Treasurer invoice detail now offers a permission- and nonce-checked payment reconciliation action.
- Recovery holds creation of new invoice checkouts and holds sharing visibility and writes. It preserves the current database, shares and consent, reservations, prior allocations, ownership and original due dates. Existing checkout verification, late receipt settlement and Treasurer reconciliation remain available. On re-upgrade, only still-authorised grants regain visibility.

## Exact runtime evidence

Both archives passed archive integrity and case-sensitive class loading. The candidate parsed 2,090 PHP files and passed 1,332 autoload checks. Recovery parsed 2,085 PHP files and passed 1,327 autoload checks. Both use the approved plugin root and the committed NOTIFY-004B notification implementation. Core recovery rehearsed with exact 005D, candidate, compatibility and candidate again on one retained database. Table fingerprints show only append-only boot audit at both runtime swaps. The two authorised reconciliation events mutated only the expected six Finance tables. The rehearsal preserved verified exact amounts, provider references, payment history and consent while recovering a missing provider ID and a late receipt. See `FINGERPRINT-RESULT.json`, the `EXACT-*.txt` stages and per-archive runtime manifests.

The dedicated Shop youth runner passed 63 checks with a validation-only fixture overlay for role class loading, active Person status and the WordPress escaping stub. The native Shop basket returned 166 passes and the same single failing staff-only assertion on the accepted 005D runtime and 005E. SHOP-ACCESS-001B/C, commit `f2b837d8b5e8753f7ba0ccbcf3b5e8d90fe04c44`, explicitly permits otherwise eligible adults in the Committee and other staff personas to make personal purchases. The current Personal Shop suite passed all 43 assertions, including foreign order denial and separation of operational Shop Management. The native basket separately passed youth and cross-household denial. The historical assertion conflicts with the later approved access policy. No Shop runtime correction was required.

## Regression outcomes

| Area | Verified coverage and limits |
| --- | --- |
| Canonical identity, S1/S2 | Nine native assertions covered exact bidirectional ownership, conflicting reassignment, ambiguous claims, stale reverse claims and restoration. Authenticated HTTP verified direct-route denial, a retained recovery checkout hold and Treasurer-only reconciliation. The older account-link offline suite stopped at its hard-coded additive schema version. |
| Deployment isolation | The exact candidate activated on a fresh standalone fixture and passed repeat migration. Both exact plugin bootstraps left operational hooks inactive in the unsupported-Multisite probe. An older structural validator rejects the later dedicated disposable bootstrap’s explicit DB_HOST declaration. The release runner verified the owned database name, port, data directory and blocked external transport directly. |
| Member and Treasurer finance | Parent Family Finance 74, role navigation 291, Treasurer Invoice Detail 97. Exact WordPress checks covered an adult Training Member’s own invoice, unrelated adult denial, overdue balance, reporting and reconciliation. FIN-01 and FIN-03 passed. The older FIN-02 mock lacks the WordPress deployment and canonical account fixture. Exact WordPress evidence covers the affected lifecycle, manual allocations, reversal and current owner access. |
| Registration | Package progression passed 125 checks. Both Registration Finance paths produced the exact £60 package and £25 child kit. An exact WordPress draft accepted an explicitly selected 10% managed discount on the £60 base only. The £25 kit and draft status were preserved. The older generic sibling-discount offline runner stops at a missing FeeRule bootstrap. |
| Notifications | NOTIFY-010A passed 48 checks. Invoice-issued mail was intercepted on the exact candidate and kept its existing destination. Duplicate mail was suppressed. The supplemental recovery fingerprints include populated registration, discount and notification history and the paused notification option. Physical Web Push remains open. |
| Commerce | FIN-04B passed 54, Shop youth 63, Personal Shop 43, native basket 166 with the known obsolete assertion. Appeal policy passed 48 offline checks. Native Appeal coverage used an eligible adult pledge, youth denial, exact receipt and audited reversal. Spot the Ball checkout initiation, return and settlement passed 20, 16 and 18 respectively. The older generic Appeal Foundation asks an unbound payer to pledge, the broader Appeal reversal fixture expects media attachment #138, and the specialised post-finalisation Spot the Ball historical sentinel requires its original campaign #527. Those historical fixture cases remain separate from this disposable validation. |
| Provider and UX | SumUp hosted-checkout and secure settings tests passed in local fixtures. Exact authenticated Treasurer form save, keyboard selection, full default, part balance, shared history, and desktop, 390px and 320px evidence are recorded. Merchant behaviour is still subject to genuine hosted acceptance. |

## SFF acceptance matrix

| Case | Evidence at release review |
| --- | --- |
| SFF-01 | Authenticated prospective child permission persisted and audited. |
| SFF-02 | View-only and view-and-pay covered by the dedicated policy matrix. |
| SFF-03 | Dashboard, Your Children and Family Finance sharing controls rendered on the exact candidate. |
| SFF-04 | Two separate child grants and a multi-child shared invoice verified. |
| SFF-05 | Shared presentation remains separate from original personal liabilities. |
| SFF-06 | Complete charge coverage required. Ambiguous adjustments and unsafe lines fall back to restricted views. |
| SFF-07 | Secondary Guardian full and part checkouts and competing owner checkout verified with simulated transport. |
| SFF-08 | Restricted mixed view displays only permitted lines and no full liability or payment. |
| SFF-09 | Relationship loss and unlink/relink invalidation covered by the policy matrix. Fresh prospective consent is required. |
| SFF-10 | Verified simulator receipts settled on the original invoice and debtor. |
| SFF-11 | Grant audit, checkout initiator and exact intended amount persisted. Cardholder identity was not inferred. |
| SFF-12 | One reservation for concurrent requests. Duplicate webhook and conflicting manual receipt preserved the exact ledger. |
| SFF-13 | Authenticated submissions from all three rendered controls saved through the same service, incremented the same grant revision and refreshed the secondary Guardian view. |
| SFF-14 | Shared history showed the verified receipt and stable payment classification. |
| SFF-15 | The authenticated initiator is recorded separately from the billable person and payer evidence. |
| SFF-16 | Neutral wording remains for unknown payer or classification. |
| SFF-17 | Exact verified amount and updated balance shown on the original invoice. |
| SFF-18 | Registration Finance paths and optional child kit attribution verified locally with a frozen selection. Full Academy registration journey remains a physical check. |
| SFF-19 | Explicit debtor consent required for the exact mixed invoice. |
| SFF-20 | Exact £110 receipt on £130 and £20 remaining verified. |
| SFF-21 | Changed content invalidates consent. In-flight invoice-specific revocation, denied access and late receipt verified. |
| SFF-22 | Unrelated adult and child charges remain restricted. |

## FIN-PART acceptance matrix

| Case | Evidence at release review |
| --- | --- |
| FIN-PART-001 | Verified exact part payments against the original invoice. |
| FIN-PART-002 | Explicit part amount chosen by keyboard and checked by the server. |
| FIN-PART-003 | Input, precision, positive amount, balance and minimum residual checks. Genuine merchant limits require Academy setup and confirmation. |
| FIN-PART-004 | £70 of £135 and £110 of £130 both applied once. |
| FIN-PART-005 | £65 and £20 remainders derive from whole invoices. |
| FIN-PART-006 | Original due dates preserved and overdue amount remains canonical. |
| FIN-PART-007 | Shared secondary payments of £22, £30 and £20 fully settled a £72 invoice. |
| FIN-PART-008 | Make a Payment quick action verified on an authorised shared liability. |
| FIN-PART-009 | Existing provider interfaces exercised through the local regression suites. Native Shop basket baseline exception retained. |
| FIN-PART-010 | Concurrent attempts, duplicate callbacks, late receipts, protected excess and recorded refund/reversal covered with the simulator and canonical ledger. |
| FIN-PART-011 | Full amount selected initially on 1440px, 390px and 320px. |
| FIN-PART-012 | Part selection requires a member action. No part amount is suggested. |
| FIN-PART-013 | Remaining sum follows the original invoice terms. |

## Hosted acceptance and release holds

- Recommend this exact candidate for a controlled Academy acceptance installation after Product Architect approval and a fresh backup. Keep the paired exact compatibility ZIP available and billing paused throughout.
- Product Architect release approval precedes any Academy install. Take a fresh current-state backup, verify standalone WordPress, record the exact installed package checksum and use the established Academy Sandbox.
- Confirm merchant-specific GBP limits with SumUp Support and save them using the existing active Treasurer settings. Test actual hosted full and chosen part amounts, return and duplicate notifications, expiry, deactivation, abandonment, late receipts where safely reproducible, and provider refund linked to the Treasurer ledger reversal.
- Complete the focused Product Owner mobile/PWA checklist. The evidence file `ACADEMY-ACCEPTANCE-AND-RECOVERY.md` separates browser checks from provider-assisted verification and gives the exact same-database recovery procedure.
- All 13 wider integrated physical cases remain open. Physical Web Push is unverified, the waived Academy identity assessment remains unexecuted and automated Academy billing stays paused. Dedicated Welfare financial disclosure restrictions remain a post-MVP review.
