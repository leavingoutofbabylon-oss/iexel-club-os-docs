# Your Club OS — Permanent Coaching Activity Content Standard (Adopted — Amended)

> **Document Status:** Formally Adopted Standard (Product Owner Decision 1 — `COACHING-LIBRARY-QUALITY-001B`, 2026-11-29)  
> **Scope:** All 126 existing curated activities and all future curated activities added to Your Club OS.  
> **Product Philosophy:** *Minimal Administration. Maximum Engagement.*  
> **Language & Tone:** UK English (`practise` verb, `practice` noun, `organise`, `colour`, `metres`, `defence`, `centre-back`, `goalkeeper`). Clear, practical, pitch-side grassroots football coaching language. Never invent governing-body endorsements, coaching qualifications, or unsupported universal repetition/sprint prescriptions.

---

## 1. Editorial Principles (Product Owner Amendments)

1. **Guidelines, Not Rigid Word Counts:** Recommended lengths (such as crisp single-sentence objectives or concise bullet points) are **editorial guidelines**, never mechanical rules that encourage padding or awkward phrasing.
2. **Natural Football Content Only:** Do **not** force artificial coaching points, contrived scoring rules, or unnecessary progressions/adaptations where an activity works better simply (for example, brief pre-match activation warm-ups).
3. **Quality Score Never Overrides Real Defects:** Target **≥ 36 / 40 (Premium standard)** on the 8-criterion rubric across every curated activity, **without** allowing a high numerical total to override any safety defect, diagram inaccuracy, or unclear coaching instruction.
4. **Verified Safety Guidance:** Distinguish clearly between formal UK grassroots governing-body rules (FA youth heading ban/limits, FA/HSE/BSI goalpost anchoring & safety) and proportionate recognised coaching guidance (FIFA 11+, FIFA 11+ Kids, England Football STEP framework, youth GK progressive pedagogy). Document all safety sources in `COACHING_LIBRARY_SAFETY_EVIDENCE.md`.
5. **Historical Content Protection:** Preserve all 126 canonical activity slugs and protect previously saved Training Session Plans, user-saved Session Templates, and Match Warm-up Plans via immutable frozen `drill_snapshot` payloads and the read-only `LegacyCuratedDrillCatalog` pre-001B archive.

---

## 2. Content Requirements (19 Elements)

| # | Element | Adopted Quality Standard |
| :---: | :--- | :--- |
| **1** | **Activity identity & naming** | Immutable kebab-case canonical `slug` (never rename existing slugs). Descriptive football title clearly communicating format and theme. |
| **2** | **Football coaching category** | Exactly one of the 10 canonical `CuratedDrillLibrary::CATEGORIES` keys (`ball_mastery`, `passing_receiving`, `possession`, `attacking`, `defending`, `finishing`, `transition`, `small_sided_games`, `goalkeeping`, `warm_ups`). |
| **3** | **Primary learning objective** | Clear, concise sentence (guideline ~10–24 words) naming the observable football skill or tactical behaviour developed. |
| **4** | **Optional secondary learning objectives** | Where an activity naturally connects two moments (e.g. *Transition* + *Finishing*), weave the secondary link naturally into the objective or coaching points without bloating the header. |
| **5** | **Recommended age & ability** | Realistic `age_suitability` range, matching integer `min_age`/`max_age`, and accurate `difficulty` (`Foundation`, `Intermediate`, `Advanced`). Include age-scaled dimensions where the age span crosses pitch-format boundaries. |
| **6** | **Recommended player numbers** | Realistic `player_count_label` matching the diagram and setup, with clear scaling advice (e.g. parallel channels or twin boxes) to minimise queues for larger squads. |
| **7** | **Suggested duration** | Realistic `default_duration_minutes` (`3–8 min` for Match Warm-ups, `10–15 min` for technical/tactical practices, `15–25 min` for Small-Sided Games), with sensible recovery spacing where intensity is high. |
| **8** | **Area dimensions** | Explicit, realistic dimensions in metres (`16m × 16m`, `24m × 16m`, `Half Pitch / Penalty Area`) reconciling mathematically with station distances, plus age-scaled sizing where appropriate. Populate `board['area_dimensions']` on canonical boards. |
| **9** | **Equipment** | Complete inventory matching the diagram and active pairs/groups 1:1 (cones, flat discs, gates, mini-goals or age-appropriate main goal, footballs scaled to player numbers, bibs, mannequins/poles where drawn). Never omit goals, GKs, or spare footballs. |
| **10** | **Organisation & setup** | Clear, scannable setup steps enabling a volunteer grassroots coach to lay out the practice rapidly without external explanation. |
| **11** | **Step-by-step activity delivery** | Unambiguous flow: how each rep/phase starts, what each group does, how play restarts, and clear role-rotation intervals. |
| **12** | **Rules & scoring (where relevant)** | Concrete, practical constraints and scoring/success conditions where they add football realism. Do not invent contrived scoring for pure warm-up or technical drills. |
| **13** | **Specific coaching points** | Focused, activity-specific football behaviour cues (typically 3–4; never padded with generic boilerplate). |
| **14** | **Progressions** | Meaningful progression(s) increasing tactical, technical, or decision-making challenge where helpful. |
| **15** | **Regressions & inclusive adaptations** | Practical **Regression / Adaptation** guidance (grounded in STEP: Space, Task, Equipment, Players) making the practice accessible for younger or developing players. |
| **16** | **Safety & practical delivery** | Verified UK grassroots safety cues wherever relevant: FA youth heading rules (`U11` and below no heading; `U12+` limits), anchored/counterweighted goals, soft grass & flat discs for GK diving, progressive crouch-to-standing GK saves, GK hand-protection on rebounds/1v1s, progressive warm-up speed & deceleration run-off space. Zero invented universal rep caps or sprint percentages. |
| **17** | **Diagram requirements** | Dedicated, activity-specific diagram in the accepted canonical Drill Studio board schema (`TacticalBoardValidator` + `TacticalBoardSvgRenderer`) — zero generic shared templates. Accurate pitch/area (`full`, `half`, `grid`, `plain`), roles, teams, balls, equipment, canonical Pass/Move/Dribble/Shot arrows, zones/defensive lines, `area_dimensions`, uncluttered layout, and generic participants only (`person_id=0`, `show_photos=false`). |
| **18** | **Animation suitability & preparation** | Independent classification (**Essential**, **Beneficial**, **Static preferred**). Static boards must provide clean starting positions and stable board-local object IDs ready for subsequent animation authoring (without artificially forcing fixed phase counts or durations beyond the accepted engine limits). Open-ended games remain clearly labelled as *"Illustrative example sequence"* when animated. |
| **19** | **Quality assurance & acceptance** | Target **≥ 36 / 40** with **zero unresolved P0/P1 safety, diagram, or instruction defects**; pass `TacticalBoardValidator`, visual contact-sheet inspection on all 126 activities, historical snapshot protection checks, and all standing regression & Academy packaging gates. |

---

## 3. Canonical Data Model & Viewer Mapping (Zero DB Schema Migration)

| Standard Element | Canonical Field / Component | Implementation Notes |
| :--- | :--- | :--- |
| Identity, title, category | `DrillDefinition::$slug`, `title`, `category`, `category_label` | All 126 canonical slugs preserved. |
| Objective & metadata | `objective`, `age_suitability`, `min_age`, `max_age`, `player_count_label`, `default_duration_minutes`, `difficulty` | Rendered cleanly in `CoachingActivityViewer` & `PitchSideDrillViewer`. |
| Area dimensions | `board['area_dimensions']` | Displays `📐` pill in viewers and corner badge on SVG board. |
| Equipment | `equipment` (`string[]`) | Matches diagram and active player groups 1:1. |
| Setup, delivery, scoring & safety | `organisation` (`string[]`) | Scannable lead-ins (`Setup:`, `How it works:`, `Rotation / Scoring:`, `Safety:`) keeping mobile pitch-side screens concise. |
| Coaching points | `coaching_points` (`string[]`) | Specific observable football cues. |
| Progressions & regressions | `progressions` (`string[]`) | Clear `Regression:` / `Progression:` cues under existing `⚡ Progressions & Adaptations` box. |
| Canonical diagram & mini preview | `board` (`?array`) → `DrillDiagramRenderer` / `TacticalBoardSvgRenderer` + `CuratedDrillLibrary::client_catalog()['mini_svg']` | Direct Drill Studio editing via **Edit a Copy** without lossy conversion. |
| Historical protection | `DrillDefinition::to_session_snapshot()` / `from_snapshot()` + `LegacyCuratedDrillCatalog` | Frozen curated & custom snapshots in existing `LONGTEXT activities_json`; pre-001B fallback archive isolated from live selection; concise non-intrusive historical notice in viewers. |
