# Batch 005E — Local implementation and acceptance handover

6 December 2026 · Product Architect review before packaging and hosted acceptance

| Repository | Branch | Starting HEAD |
| --- | --- | --- |
| Application | `feature/notify004a-adult-web-push` | `50c5779494a3bcf8aff3a5529ccf05ade480891d` |
| Documentation | `docs/registration-package-step-validation` | `272ab6042b9d30e3a51ba8afd62ead7775d3f0d5` |

Batch 005D remains closed and FIN-AUD-11 remains the traceable planning reference. The earlier discovery and entry-gate handovers are preserved. The Product Owner resolved the entry gate in favour of debtor-managed consent, reuse of authoritative safeguarding controls and reuse of the existing Academy SumUp sandbox at hosted acceptance. Academy configuration and credentials were outside this local implementation. No separate Welfare hold or override was introduced. With an otherwise eligible active Guardian link and no authoritative restriction, the MVP does not independently prevent regrant after an offline club concern. Dedicated disclosure restrictions are a post-MVP safeguarding review item. [D0](DEVELOPMENT_HANDOVER_2026-12-06-BATCH-005E-D0.md) · [D0-R1](DEVELOPMENT_HANDOVER_2026-12-06-BATCH-005E-D0-R1.md) · [Historical entry gate](DEVELOPMENT_HANDOVER_2026-12-06-BATCH-005E-IMPLEMENTATION.md)

## Implementation

**I1.** The existing Family Finance destination distinguishes owned invoices, fully shared invoices and filtered child charges. A shared service and component serve the Parent Dashboard, Your Children and Family Finance child cards. Active canonical adult account and child relationship checks protect each request. Child grants bind both Guardian relationships by record ID, together with the two account identities. An issuance-event watermark and effective time exclude historical charges. Active permission changes retain the original effective boundary. Revocation, relinquishment or a replacement Guardian link requires fresh consent and a new boundary.

The invoice-specific permission identifies the exact original invoice, debtor and recipient. Its fingerprint binds the source lines and effective adjustments. Complete view or pay authorisation still requires compatible grants for every child independently. Child-only grants reveal no debtor personal line. Unknown attribution, unrelated adults or children and unallocated invoice-wide adjustments fail closed for complete views. Partial shared rows expose only verified eligible charge categories, amounts and authorised child labels. Treasurers may put unrelated adult purchases on separate invoices wherever practical. Existing combined invoices remain supported.

**I2.** One transaction locks the original invoice and reserves an exact amount and currency for either payer. The attempt stores the initiator, debtor, scope fingerprint, intended expiry and provider reference. Pending and unresolved attempts hold both entry paths. The proposed expiry is 15 minutes and comes from provider creation, with no local timer promoting an uncertain attempt. Provider-backed lookup and deactivation leave a hold when evidence is unavailable. Revocation drops shared read and checkout permission immediately. The debtor revocation action, recipient relinquishment and guarded canonical unlink request deactivation where possible. The webhook retains responsibility for confirmed funds after revocation. Attempt and invoice locks plus the provider-transaction uniqueness constraint protect allocation and duplicate delivery. Surplus funds retain the full receipt and a Treasurer exception, outside automatic available-credit selection. Refunds remain an authorised provider operation tied to the original transaction. Finance reversal and reconciliation records stay distinct.

**I3.** The shared selector defaults to the full current balance. Members explicitly select a part payment and enter an amount. The same service validates precision, limits, outstanding, residual minimum, current permission and exact GBP amount immediately before checkout. Stale balances require confirmation again. The UI shows the expected remainder and original payment terms. The Make a Payment action points to eligible original invoices. No line-level allocation, scheduled payment or new provider is introduced. Under the intended provider safety gate, missing verified limits fail closed. Local fixture limits of £1–£2,000 are simulation inputs and not the Academy merchant's limits. When confirmed, the existing trusted server setup must supply integer minor-unit bounds through the invoice GBP limits configuration hook.

**Attribution.** Existing history with no proof of the payer uses neutral wording. The system records the authenticated checkout initiator separately from the debtor and labels the viewer's own initiation as such. It does not claim that an initiator was the cardholder. Verified settlements record part, full or final classification at allocation. Manual payer names require reliable evidence not available from existing invoice receipts or recording-actor data. Refund review should use the original provider instrument and verified transaction, with manual Treasurer reconciliation.

## Local evidence

- PHP and JavaScript syntax and Git whitespace checks passed. Native I1 projection covered the two-child and mixed cases, hidden misattribution, view-only permissions, content changes, relationship replacement, the prospective boundary and preview denial. Authenticated HTTP confirmed private no-store and generic denial for direct owned and shared routes after revocation and rejected an invalid-nonce checkout. [HTTP evidence](../../../../../../worktrees/accelerated-batch-005e-local-evidence/AUTHENTICATED-HTTP.txt)
- Local WordPress/MySQL upgraded retained 005D data to schema `2026.12.5` with data version `2026.10.4` unchanged. Re-running the upgrade passed and a separately scoped fresh WordPress table prefix installed both new tables. No grant or payer data backfill. [Fresh install](../../../../../../worktrees/accelerated-batch-005e-local-evidence/FRESH-INSTALL.txt)
- Existing initial and post-registration Finance service methods created tagged base and optional away kit lines from the fixture's frozen package selection. The £130 mixed invoice denied payment before consent, then accepted a simulated £110 secondary checkout and retained £20 outstanding. A £70 simulated checkout against £135 was externally deactivated in the double following consent revocation. The double subsequently reported success. The actual local webhook accepted that evidence and its duplicate safely, allocated £70 once, retained the original £135, due date and debtor, and left £65 outstanding without restoring sharing. [Native evidence](../../../../../../worktrees/accelerated-batch-005e-local-evidence/MORE-NATIVE.txt)
- Concurrent independent PHP processes for debtor full and secondary part payment produced one checkout. A manual payment cleared the invoice while the checkout was active. Later provider success in the double retained the excess receipt once and kept it outside automatic credits. [Concurrency and excess-funds evidence](../../../../../../worktrees/accelerated-batch-005e-local-evidence/CONCURRENCY.txt)
- Authenticated browser captures cover all three sharing locations, mixed consent, restricted mixed charges, mixed history and child kit detail. The refined full/part selector passed at 1,440px, 390px and 320px. Each initial rendering selected the full £135. Explicitly entering £70 showed £65 expected outstanding. [Browser results](../../../../../../worktrees/accelerated-batch-005e-local-evidence/BROWSER.txt) · [Refined selector results](../../../../../../worktrees/accelerated-batch-005e-local-evidence/BROWSER-REFINED.txt) · [320px part-payment capture](../../../../../../worktrees/accelerated-batch-005e-local-evidence/screenshots/part-payment-refined-135-70-320.png)
- Baseline regressions include Family Finance 74, role navigation 291, Guardian linking 71, Registration progression 125, notifications 48 and SumUp foundation 59. Parent invoice rendering passed 7 and currency rendering passed 48 on their guarded disposable fixture with the updated selector assertions. Broader Shop, Fundraising, Spot the Ball and S1/S2 scenario coverage remains open. The Shop basket native runner requires its separately named fixture. The offline Shop youth runner initially lacked its role include. Loading that class exposed a failure in the first browsing assertion in the offline harness, so that suite is unverified. [Regression log](../../../../../../worktrees/accelerated-batch-005e-local-evidence/REGRESSIONS.txt)

## Acceptance matrix

“Local” describes the implemented behaviour tested in a local fixture. “Simulated” means the application ran with the isolated SumUp transport double. Whole-feature physical and provider acceptance are outstanding.

| Reference | Checkpoint |
| --- | --- |
| SFF-01 | Local, explicit persisted debtor consent. |
| SFF-02 | Local, independent view and pay coverage. |
| SFF-03 | Local, authenticated render in three locations. |
| SFF-04 | Local, independently authorised multiple children. |
| SFF-05 | Local, shared inside Family Finance without combining liability. |
| SFF-06 | Local, all-line policy with ambiguous adjustment denial. |
| SFF-07 | Simulated secondary part checkout and concurrent owner full path. Additional real sandbox full-payment cases pending. |
| SFF-08 | Local, filtered rows and generic direct-route denial. |
| SFF-09 | Local, revocation, matching relationship record and relink denial. Provider timing remains hosted. |
| SFF-10 | Simulated, original invoice and debtor preserved through settlement. |
| SFF-11 | Local, audit and initiator persisted. Actual funding identity is unknown without further reliable evidence. |
| SFF-12 | Simulated, competing reservation, duplicate webhook and excess preservation. |
| SFF-13 | Same service and stored state used by three rendered controls. Separate save-and-refresh scenario from each control pending. |
| SFF-14 | Local rendered history, stable classification stored for verified simulated allocations. |
| SFF-15 | Local data distinction between debtor and checkout actor. No cardholder inference. |
| SFF-16 | Neutral fallback for historical or uncertain payer. |
| SFF-17 | Local fresh server calculation after verified simulated receipt. |
| SFF-18 | Local creation through both actual Registration Finance methods with frozen fixture optional kit. Full registration UI-to-checkout acceptance pending. |
| SFF-19 | Local, debtor confirmation tied to one exact invoice. |
| SFF-20 | Simulated £110 mixed payment with £20 remainder. Other requested mixed payment amounts still require coverage. |
| SFF-21 | Local native changed-content, child grant and relationship scope checks. Additional in-flight invoice-specific revocation coverage pending. |
| SFF-22 | Local mixed consent isolation from unrelated adult and child charges. |

| Reference | Checkpoint |
| --- | --- |
| FIN-PART-001 | Simulated part payments against a single original invoice. |
| FIN-PART-002 | Browser selection step and exact simulated checkout. |
| FIN-PART-003 | Local malformed input and fake min/max/residual checks. Actual GBP limits pending. |
| FIN-PART-004 | Simulated verified exact allocation once. |
| FIN-PART-005 | Local updated balance and shared history, supported by original ledger. |
| FIN-PART-006 | Local due date retained. Overdue continues to derive from canonical balance and date. Additional overdue browser case pending. |
| FIN-PART-007 | Simulated full-coverage shared part checkout. |
| FIN-PART-008 | Implemented quick actions. Broader persona and empty-state acceptance pending. |
| FIN-PART-009 | Shared provider interface remains compatible and foundation checks passed. Full commerce regression matrix pending. |
| FIN-PART-010 | Simulated independent request race, late and duplicate webhook and protected excess. |
| FIN-PART-011 | Browser full default at all three widths. |
| FIN-PART-012 | Browser verifies active part selection with no suggested amount. |
| FIN-PART-013 | Original invoice terms displayed for the remainder. |

## Recovery and exact outstanding gates

The 005D runtime and its recovery ZIP are preserved. Neither understands the new grant or reservation tables, and 005D sees a future schema. An operational compatibility runtime must hold new member invoice checkout through both payer entrances, preserve 005E grant and attempt evidence, and continue provider verification and original-invoice settlement using the stored attempted amount. It must retain uncertain, excess and late receipts for audit and reconciliation. Before enabling normal operation, resolve existing pending provider sessions or keep that invoice's checkout on hold. Exact-package validation and same-database rollback and re-upgrade rehearsal remain mandatory.

For hosted Academy acceptance, verify the known merchant is genuinely the existing sandbox through the secure settings, then confirm its actual GBP minimum/maximum, effective residual rules and both £135/£70 and £130/£110 exact checkout amounts. Exercise full and final settlement, hosted expiry, abandoned checkout, explicit deactivation, uncertain reference lookup, late success, return/webhook order and replay, and the refund or reconciliation path using the original sandbox transaction. Complete physical mobile/desktop checks and the remaining scenarios in the acceptance matrix. Keep the 13 integrated physical cases open, including Web Push. Academy billing stays paused and the waived identity assessment remains unexecuted. Batch 005E remains open for Product Architect review.
