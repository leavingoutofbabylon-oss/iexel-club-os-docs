# Club OS Mobile Navigation Standard

**Status:** Approved permanent product experience principle, COACHING-WORKFLOW-002, 2026-12-01.
**Principle:** **Overview first. Detail on demand. Edit by choice.**
**Scope:** New and directly affected experiences; existing accepted journeys are retained unless separately authorised for refinement. This standard does not authorise a global redesign.

## Three levels of interaction

| Level | Purpose | Expected presentation |
| --- | --- | --- |
| Overview | Find and understand the relevant item quickly | Compact meaningful title, diagram/image, essential summary, status and clear View action |
| View | Read or deliver the full relevant content | Dedicated readable content, diagrams, explicit animation playback, instructions and authorised contextual actions |
| Manage or Edit | Deliberately change content or state | Explicit appropriately authorised action, existing editor/management workflow, clear save and safe cancellation |

Meaningful titles, diagrams and images should open their relevant viewing experience. Use native links with meaningful accessible names and a useful direct destination. Keep buttons, links, reorder handles and other controls separate; never nest interactive elements. Viewing must not automatically open an editor or publish content.

Substantial content belongs in a dedicated view rather than repeated complete editors in overview cards. A full-size native dialog may reuse an existing authorised viewer where that preserves an editable parent form. Keep short disclosures/dropdowns for concise contextual information, filters and simple controls. Avoid excessive nested cards, narrow mobile columns and unnecessary page length.

## Context, history and unsaved work

**Critical event status notices must appear before routine event information.** Product Owner-approved for NOTIFY-EVENT-CANCEL-001-FINAL (2026-12-01): place the existing red Event Cancelled notice and authorised public cancellation reason before the main Event banner, after navigation/workspace controls. It must be the first substantive Event content, especially on mobile. Keep the banner's CANCELLED status, render the notice once, wrap long reasons, and retain existing permissions and optional-reason handling. Do not add sticky behaviour, a modal or dismissal controls. This scoped correction does not authorise a wider notice-placement audit.

Build return destinations from the actual authorised event/team/session and a small allowlist of origin states. Never trust arbitrary return URLs or substitute an unrelated team from query parameters. Use football-specific labels: View Tactical Plan, View Activity, Edit Match Copy, Back to Match Event, Back to Training Event and Back to Session Plan.

Retain relevant workspace, filters, activity selection, order and scroll position where feasible. Browser Back must behave predictably. Dialog Back/Close/Escape returns focus to the activating control and leaves the original form intact. Re-fetch protected content rather than keeping a private viewer cache. Direct links must retain canonical contextual returns.

Opening a view must not silently save or discard unsaved work. Preserve draft durations, notes, activity identities and order through existing safe draft mechanisms or non-destructive viewing. Editing retains explicit Save and cancellation/navigation protection. Failed or stale saves must not silently rebase or discard a draft.

## Mobile layout and accessibility

Use the existing North Star midnight-blue/gold components, typography, buttons and design tokens. Make diagrams readable, allow long titles to wrap, avoid horizontal overflow/clipped actions, and use full-width mobile actions when helpful. Avoid adding borders/cards solely to create nesting. Practical primary touch targets should be at least 44px.

Support mouse, touch and keyboard activation with visible focus. Dialogs need an accessible name, appropriate focus containment, an obvious return control and Escape support. Preserve ordinary scrolling and accepted intentional reorder gestures. Animation remains explicitly initiated; retain reduced-motion behaviour and existing playback controls. Do not autoplay.

Verify representative 320, 360, 390, 412, 844×390, 1280 and 1366px layouts. Distinguish automated browser/mobile emulation and PWA compatibility checks from physical-device and installed-PWA acceptance.

## Shared components and safeguarding

Reuse canonical viewers, renderers, animation players, navigation components, editors and services. Do not introduce competing persistence/rendering/permission systems for the same content.

Snapshot-bound content must display the saved event/session copy, including historical content, rather than silently resolving a newer library version. Retain existing future-delivery safety warnings and deliberate replacement gates. Editing a match copy must not change its reusable source, another attachment or a separately published briefing.

Re-evaluate canonical event/team/family/role access on every protected request. Preserve private, published and withdrawn boundaries. Authorised audience views must receive only the existing audience-safe projection across HTML, embedded JSON and every animation phase. Use existing no-store safeguards and canonical read permissions. Viewing/editing does not grant access or create a new private coach-to-child communication channel.

## Future Batch 007 — Global Experience Polish

An approved wider navigation and page-length audit remains future work under **Batch 007**. Identify genuine opportunities in People, Team Hub, Staff Compliance, Fundraising, Shop and other relevant workspaces; prioritise meaningful compact overviews, direct viewing, deliberate editing and context-preserving returns. Record evidence and retain useful existing interactions. This batch does not perform that audit or implement those wider changes.

## Future Learn from a Great experience

Apply the same principle to compact image-led football personality cards, dedicated profile/educational views and links to relevant coaching resources. Verify appropriate image licensing, attribution and content rights. Preserve age-appropriate content and role/safeguarding boundaries. This records the future navigation direction only; no profiles, resources, imagery or educational content are implemented by COACHING-WORKFLOW-002.
