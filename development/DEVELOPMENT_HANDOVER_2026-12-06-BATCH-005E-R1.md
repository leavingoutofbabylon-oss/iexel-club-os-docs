# 6 December 2026 · Batch 005E-R1 Academy acceptance corrections

## Position and release holds

The Product Owner installed 005E for controlled Academy acceptance and reported defects during desktop and mobile PWA testing. Seven earlier installation and sharing-placement checks were reported as confirmed in aggregate. The individual checklist entries were not supplied. Preserve the historical confirmation and repeat the affected placement and permission checks on R1. Hosted payment and billing outcomes remain unverified.

Batch 005E remains open. Keep automated Academy billing paused and all 13 wider integrated physical cases open. Genuine SumUp sandbox and physical Web Push acceptance remain outstanding. Application branch `feature/notify004a-adult-web-push` is at `50c5779494a3bcf8aff3a5529ccf05ade480891d`. Documentation branch `docs/registration-package-step-validation` is at `272ab6042b9d30e3a51ba8afd62ead7775d3f0d5`. R1 changes are unstaged.

## Corrections and source findings

| Academy finding | Root cause and correction |
| --- | --- |
| Detached sharing cards | Dashboard appended one standalone card per child. The existing expandable control now sits inside each child card, as it does on Your Children. Existing Player Preview, Development and Team Hub actions remain available. |
| Recipient saw grant management | The previous control and grant validation used relationship eligibility to offer prospective grants. The debtor must also have actual eligible attributed charges in their own Finance records. A recipient can review and decline received access. A Guardian with independently owned charges can manage their own grants. |
| Oversized avatars and uneven finance cards | Compact Family Finance card presentation brings the child, known charges and sharing control together. |
| Both children showed £0.00 | The old breakdown proportioned some whole-invoice balances using child-attributed line weights and could show zero when ownership or attribution was missing. R1 shows exact balances for wholly attributed single-child invoices. Mixed beneficiary invoices show identifiable child charges and the whole authorised invoice balance separately. Shared balances remain separate from debtor-owned totals. Academy records were outside validation. |
| Long invoice history | Large and capped legacy fetches were unsuitable for history navigation. Family Finance, Your Finance and shared collections now page independently in stable five-item sets, with contextual links and full-history totals. Shared eligibility is checked before counting. |
| INV-000162 showed Family Charge twice | The exact Academy record was unavailable for inspection. The original Parent fallback labelled every unknown item Family Charge. Known linked beneficiaries show their real names. A line explicitly attributed to the debtor remains a Personal Charge. Untagged historical lines stay neutral. No canonical household marker was found on the untagged examples. Registration package and optional kit writers already persist the player identifier, and R1 makes the existing attribution legible on desktop and mobile. |
| Merchant bound borders vanished | The two GBP inputs now have a normal-state border and the established keyboard focus treatment on the Treasurer surface. |
| Bank transfer text was unreadable | The administrative shell gave the embedded dark panel dark foreground and the heading used an inline override. Scope the high-contrast foreground to the personal Finance bank panel and reference area. |
| Payment selector visual hierarchy | Make the existing default full-payment option prominent, keep part payment secondary and show payment today and expected balance with the existing terms. Checkout, amount enforcement, reservation and settlement stay on the canonical path. |
| December billing blocked | Preview and Run Now were anchored to the automatic cursor. A current eligible monthly period can now be explicitly previewed and issued after its generation day. Automatic processing keeps its cursor. Use actual issue date plus configured terms. Confirmed inputs are recalculated and compared under the existing run uniqueness, schedule and beneficiary protection. Use Billing Runs to recover original drafts when issuance was incomplete. |

## Validation and package identity

The synthetic December schedule produced one invoice for the billing Parent with both child identifiers. Billing period **01/12/2026 to 31/12/2026**, issue **06/12/2026**, due **20/12/2026**, next normal generation **01/01/2027**. The generation day remained 1. The membership fixture showed £36 + £36 less £6 for eligible siblings and excluded an authorised third member. Concurrent manual and scheduler execution produced one run and one invoice. Incomplete issuance reused the original draft.

| Package | Runtime files | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `iexel-club-os-ACCELERATED-BATCH-005E-R1-SHARED-FAMILY-FINANCE-ACADEMY.zip` | 2,481 | 11,963,119 | `c95f0a0bd986eb92bdc24cacec107a67e06f857edc601c87d778d719dac91d5d` |
| `iexel-club-os-ACCELERATED-BATCH-005E-R1-SHARED-FAMILY-FINANCE-COMPAT-ROLLBACK-ACADEMY.zip` | 2,474 | 11,943,333 | `06183f38d11e90c2382cbe5be9905d0a2eefe765197955f1085ee3b5d4a65153` |

Evidence is retained in `worktrees/accelerated-batch-005e-r1-release-evidence`, including per-file runtime manifests, browser images, billing records, package checks and same-database fingerprints. The compatibility archive extends the previous validated recovery runtime by the five billing files only. Current 005E schema and data versions remain `2026.12.5` and `2026.10.4`. Review runner exceptions in the release evidence. The existing Shop staff-only basket assertion failed on both 005D and 005E because the approved personal Shop route admits eligible adult staff. Youth and unlinked actors must remain blocked by the actual access policy.

## Academy checklist and recovery

1. Record the installed checksum and take a fresh current-state database and application backup before switching runtimes. Verify the intended Sandbox and keep automated billing paused. Prepare both exact archives and take note of pending invoice checkouts.
2. Reconfirm both Guardian experiences on desktop and mobile PWA, including Dashboard, Your Children and Family Finance. Confirm Preview Player Experience, Support Football Development and Team Hub. Try the consent and decline journeys with test identities, including independent debtor ownership.
3. Review the exact single-child balance and mixed-invoice charge breakdown. Navigate beyond page one in each permitted invoice collection. Verify a currently attributed package and optional kit as well as an untagged historical item.
4. Test Treasury GBP bounds normal, focus, invalid and disabled styling, and personal Finance bank details in authorised administrative workspaces. Check full-payment-first presentation and the part-payment summary at narrow widths.
5. Use only approved Academy sandbox test invoices. Check £70 against £135, £110 against £130, a final payment, view-only denial, revocation and return. Verify provider reference and Treasurer allocation after each genuine sandbox flow. Merchant limits already confirmed for the current credential pair need no extra setup. Otherwise confirm the account's actual GBP bounds through SumUp and save them in Treasurer · SumUp Payments · Online invoice payment limits. The merchant identity endpoint and method-availability API do not supply an authoritative merchant GBP limit range.
6. With express approval to issue Academy test invoices only, preview an eligible current-period schedule using the live date and terms. Confirm exact audience, exclusions and totals before pressing Run Now. Review the single recorded run and next calendar generation. If the period already exists, use Billing Runs and leave the existing invoices in place.
7. For operational recovery pause new invoice checkout attempts and schedule activity while switching, keep the retained database, and use the exact R1 compatibility archive. Its held features include new sharing and new invoice online checkouts. Continue to reconcile verified pending or late provider payments using retained records. Compare financial and notification state before re-upgrade. Use the fresh matched database backup only under an approved recovery decision that accounts for intervening activity.

Provider references: [Merchant API](https://developer.sumup.com/api/merchants/get/), [payment method availability](https://developer.sumup.com/api/checkouts/list-available-payment-methods/), [checkout create schema](https://developer.sumup.com/api/schemas/CheckoutCreateRequest/).
