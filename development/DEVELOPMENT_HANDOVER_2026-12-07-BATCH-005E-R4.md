# 7 December 2026 · Batch 005E-R4 payment attribution

## Academy position

The Product Owner confirmed R2 targeted physical acceptance at **20/20**, R3 physical acceptance at **23/23**, and successful genuine hosted SumUp Sandbox payment processing on Academy R3 with both authorised Parents. The accepted payment sequence for INV-000207 was:

| Receipt | Club OS member | Amount | Outstanding |
| --- | --- | ---: | ---: |
| PAY-000022 | Test Parent | £20.00 | £52.00 |
| PAY-000023 | Secretary Test | £30.00 | £22.00 |
| PAY-000024 | Test Parent | £22.00 | £0.00 |

The Product Owner observed Paid status, three distinct active allocations, £0.00 available credit after each allocation, and corresponding receipt and allocation timeline events. INV-000207 was £72.00, issued 7 December and due 21 December 2026. These are supplied Academy acceptance facts. The R4 validation used different records and account names in isolated WordPress with simulated provider responses. Academy was not accessed, and the availability of the original checkout links for these three Academy receipts has not been independently verified.

## R4 change

R3 already recorded the canonical member and WP account at checkout reservation. On verified settlement the provider attempt links to the original invoice and canonical payment. It records the full, part or final classification when the allocation is applied. R4 reuses these records through one read-only projection and a shared member receipt component. It requires an exact recorded invoice, debtor, checkout, verified provider transaction and ledger link. Member-facing “you” compares canonical Person IDs. A missing or ambiguous historical link, including a manually recorded payment without independent payer evidence, uses neutral wording. An adjustment, waiver, reversal or refund marker cannot generate a latest receipt claim.

Family Finance, Shared Family Finance and adult Your Finance separate the latest receipt from the total applied and balance. Restricted child-charge views keep their existing scope. The Treasurer’s general Payments, Payment Detail, invoice allocations and timeline show the verified member where available and keep the recorded billing contact distinct. Existing provider and ledger references, allocation and audit records, settings, permissions, checkout and settlement remain authoritative. Schema **2026.12.5** and data **2026.10.4** stay in place.

## Exact packages

| Academy package | Files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-ACCELERATED-BATCH-005E-R4-PAYMENT-ATTRIBUTION-ACADEMY.zip` | 2,484 | 11,970,652 | `d6f4080fb8bbfdfea3557f4b4bde1ba134a8301e828eb222607a9dec37742133` |
| `iexel-club-os-ACCELERATED-BATCH-005E-R4-PAYMENT-ATTRIBUTION-COMPAT-ROLLBACK-ACADEMY.zip` | 2,474 | 11,943,333 | `06183f38d11e90c2382cbe5be9905d0a2eefe765197955f1085ee3b5d4a65153` |

The separately named recovery ZIP is byte-identical to the approved R3 recovery ZIP. This compatibility runtime pauses new invoice checkouts and sharing changes and retains reconciliation of already verified or in-flight payments. Its older interfaces omit the R4 display. Retain the database for routine compatibility recovery. Prior to any approved Academy installation, retain a fresh matched database and runtime backup and verify both ZIP hashes. If recovery is needed, pause further member payment action, use the compatibility archive rather than a historical runtime, reconcile in-flight payments, and reinstall the exact R4 candidate after review. Do not overwrite post-backup activity with a database restore as a routine rollback. Keep automated billing paused throughout.

## Local validation and recovery results

The exact candidate passed case-sensitive autoload and full package syntax, manifest reconciliation, standalone activation, retained upgrade and repeat migration. Authenticated checks passed at 1440px, 390px and 320px. The same-database rehearsal retained existing attribution links and confirmed that a simulated late final £20 after revocation settled once under the compatibility runtime. Re-upgrade retained the recorded member, original debtor, allocation, revoked consent, December billing, January cycle, registration, audit and Push data. All 11 protected paths, 149 historical archives and earlier releases were verified. The disposable WordPress configuration and simulated transport were restored and the owned listeners stopped.

## Focused Academy physical acceptance after approval

1. Using the existing Sandbox invoice and both approved accounts, verify the three receipts in order. Confirm the contributor wording switches by account, the original two rows remain part payments, the last is final, the total is £72.00 and the invoice shows Paid with £0.00 outstanding. If an historical receipt has no stored evidence, record the neutral result without backfilling or altering the record. A fresh Sandbox payment is only needed to confirm the forward path if retained evidence cannot demonstrate it.
2. In the Treasurer workspace check the Payments list, Payment Detail, invoice allocations and timeline. Match payment numbers, amounts, the verified member and billing contact, the original audit trail and the existing correction controls. Confirm an ordinary own payment shows one name and a manual payment uses neutral account wording.
3. On mobile and desktop check Family Finance, Shared Family Finance and an ordinary adult Your Finance invoice. Confirm the payment history is readable and restricted child-only views reveal no amounts or names from invoice-wide payment history.

## Repository and operational holds

Application `feature/notify004a-adult-web-push` at `50c5779494a3bcf8aff3a5529ccf05ade480891d`. Documentation `docs/registration-package-step-validation` at `272ab6042b9d30e3a51ba8afd62ead7775d3f0d5`. R4 remains unstaged. Evidence, exact manifests, package validation, same-database rehearsal and screenshots are in `worktrees/accelerated-batch-005e-r4-release-evidence`.

Batch 005E remains open. Preserve December billing records and the next normal generation date of 1 January 2027. Automated Academy billing remains paused. R4 physical presentation acceptance, genuine provider lifecycle scenarios beyond the confirmed successful Sandbox journey, physical Web Push delivery and all 13 wider integrated physical cases remain open. No Academy installation, production change, live payment, staging, commit or push was performed.

Existing Shop basket staff-only assertion parity, offline WordPress/bootstrap gaps and older scheduler and draft-recovery validator exceptions stay recorded. Batch 007 continues to own the existing gold section icon, floating back-to-top and broader mobile presentation adjustments.
