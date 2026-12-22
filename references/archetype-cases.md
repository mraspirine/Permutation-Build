<!-- ⚠️ DO NOT edit or overwrite this file — Lead / Maintainers only, by Pull Request (references/governance.md) -->
# archetype-cases — archetype → signature cases + permutation axes

> Read at Phase 0 step 2 (§Several Key Screens) and in Phase 1–2. Use it to classify the base, then pull the cases that come with that screen type — on top of the component packs in `case-library.md`.
> **An archetype is a floor, not a ceiling** — real screens usually have more. Reason forward from what is actually on the screen instead of just ticking the list.

## Guessing the archetype from what is on the base (then confirm with the user)
| Archetype | Signals on the screen | Team example |
|---|---|---|
| **Form / multi-step** | input fields, labels, submit, validation hints, sliders | Apply LOC |
| **Transaction / payment** | amount, confirm, source/destination, fee, slip | Coupon |
| **Dashboard / summary** | several widgets, totals, graphs, tabs, filters | SUMMARY |
| **Home / hub** | asset cards, module tiles, greeting, skeletons | CLICX |
| **Account list / tabs** | tab bar, per-tab lists, per-tab empty states | Connext |
| **Detail** | one item, hero, entitlement, action at the bottom | Play Card |

Hybrid screens: pick the primary archetype by the screen's core task, then add one secondary set.

## Signature cases per archetype (beyond the L1/L2 basics)
| Archetype | Signature permutations |
|---|---|
| **Form / multi-step** | field default/filled/focus-out/validation · dropdown + action-sheet dismiss · calculator or slider (min/max/round-down) · confirm & edit · consent · eKYC · processing/result |
| **Transaction / payment** | search · history list · **business matrix** (coupon %/฿/gift/expired) · source-of-fund eligibility · schedule (once/monthly) · confirm · slip · face liveness (errors + motion) |
| **Dashboard / summary** | empty **per device** · void vs no-void · scrolling · tab change · graph with N channels · filter · migrated data source |
| **Home / hub** | asset registration (unregistered / no-pocket / has-pockets) · skeletons (box/circle/content/pill) · content layouts (list/paragraph/bullet) · load failure (>N retries) · module cards |
| **Account list / tabs** | per-tab empty/scrolling/error · guest mode · FX cards (many currencies) · success/notification · **TH/EN paired frames** |
| **Detail** | entitlement (enabled/disabled/registered-3D) · transaction-empty variants · menus · buy T&C |

> Most signature cases are **Tier 3 (project-specific)** — their real captions and parameters belong in `projects/<name>.md`. This table only says which dimensions a screen of this type should make you think about; it is not ready-made caption text.

## The 9 permutation axes (walk all of them when enumerating)
1. **Data volume** — Default / Filled / Empty / Long text / Max-Min / Placeholder / Scrolling / End-of-list
2. **Loading** — Skeleton / Loading screen / Pull-to-refresh
3. **Error & network** — Unable to load / Server down / Reload > N / Image placeholder / Partial error / Page not found
4. **Session & auth** — Session timeout / PIN (wrong < 5, ≥ 5) / OTP + resend / Face liveness / SDK error / App switch
5. **Input / field** — Default / Typing / Filled / Focus-out (empty) / Inline validation / Dropdown open / Keyboard / max-length / round-down
6. **Business-logic matrix** — thresholds / product-type matrices / tiered charges / partner / eligibility *(Tier 3)*
7. **Entitlement / status** — Enabled/Disabled/Registered · Guest · unregistered · eligible source of fund
8. **Device / responsive** — Small / Large *(check `projects/<name>.md` for whether the project treats these as separate cases or extra columns)*
9. **Navigation / interaction** — Back · Tab change · Scroll-to-top · Toggle · Toast · Radio/Checkbox

## Enumeration rules
- Axes 1–5 and 9 are mostly Tier 1/2 (they live in `case-library.md`) · axis 6 is Tier 3 · axes 7–8 depend on the project
- **Walk every applicable axis** and sort into ✓ exists / ✗ missing / ⊘ N/A with a reason. An axis that does not apply (a static screen that fetches nothing → axis 2 is N/A) still has to be **mentioned with its reason** — never skipped silently: a screen-level (L1) axis that does not apply gets a ตัดออก row; a component-pack axis follows SKILL.md Phase 2 step 2 (component not on screen → pack not listed).

## Several Key Screens (SKILL.md Phase 0 step 2)
SKILL.md Phase 0 step 2 asks how the screens relate before enumerating; act on the answer:
- **States of one screen** → ONE Permutation Board on the Key Screen the user names as the default. Diff the screens first and add only the Cases their differences create.
- **Related but separate screens** → one run per screen, each enumerated from that screen's own visible Components, not seeded from a sibling's Case List.
- **Mockup / template** → ask which slots vary and which stay fixed before enumerating; no answer → the Case List for ONE screen, then stop.

## Sibling copy (SKILL.md Phase 1 step 3)
A **sibling copy** is another screen in the same flow built from the same main component as the Key Screen, or with the same visible layer tree (CLICX: frames `B.01-01.A | current phone number` and `B.02-01.A | edit phone number` each wrap one instance of `edit phone number`). It matters only when the sibling owns a Permutation Board (stamp or link) and the Key Screen owns none:
1. **Diff the two screens first**: visible layers, texts, component overrides. Each difference can create a Case — except one in a layer that pulls no pack (chrome, a project row that says `no pack`) or a different sample value.
2. **Ask before the Phase 3 message**, one box: `Key Screen นี้สร้างจาก Component เดียวกับจอ "<sibling>" ที่มี Permutation Board แล้ว — นับเป็นจอเดียวกันไหม` · `จอเดียวกัน — เสนอเฉพาะ Case ที่ต่างกัน (แนะนำ)` · `จอแยกกัน — แตก Case ใหม่ทั้งชุด`.
3. **จอเดียวกัน** → header row `จอนี้สร้างจาก Component เดียวกับ "<sibling>" | เสนอเฉพาะ Case ที่ต่างกัน` (the diff is evidence: never a row of its own); the Case table holds only the Cases the diff creates; every Case on the sibling's board goes to ตัดออก in ONE row (Case names joined by ` · `, read with scan-cases `DETAIL = true` and `SCOPE_ID` = that board) with `มีแล้ว — อยู่ใน Permutation Board ของจอ "<sibling>"`. Library rows that board does not hold, and that this screen has no ⊘ reason for, are that board's gaps: one more row `ใช้กับจอนี้ไม่ได้ — ไม่อยู่ใน Permutation Board ของจอ "<sibling>" (AUDIT จอนั้นได้)`. A library row whose state IS the sibling screen (it shows the pre-filled value → Had value) → `มีแล้ว — คือจอ "<sibling>"`, as `screen/default` is for the Key Screen. **The diff creates none** → in place of the Case table write `ไม่มี Case ใหม่ — Case ของจอนี้อยู่ใน Permutation Board ของจอ "<sibling>" ครบแล้ว`; the opening line, header table and ตัดออก stay, there is no Placement line; ask no more boxes and stop. Nothing is written.
4. **จอแยกกัน** → a normal run from the Key Screen's own components, never seeded from the sibling's Case List; SKILL.md Phase 4 step 2's sibling-duplicate guard still applies.
5. **Non-interactive run** → print the message as step 3 shows it (the Case table, or the `ไม่มี Case ใหม่` sentence in its place), plus Confirm row `Key Screen นี้เป็นจอเดียวกับ "<sibling>" ไหม` · `ถ้าไม่ใช่ → Skill แตก Case ใหม่ทั้งชุด`, then stop.

