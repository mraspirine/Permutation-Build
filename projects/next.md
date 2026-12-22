<!-- ⚠️ DO NOT edit or overwrite this file — Lead / Maintainers only, by Pull Request (references/governance.md) -->
# Project: NEXT (Krungthai NEXT) — permutation profile

> Corrected against live boards (first harvest 2026-07-27). New harvests reach this file through a Change Request (`references/governance.md`).

## About / recognition
- Product: Krungthai NEXT — Thai mobile banking (iOS-first)
- Detect (the official MCP returns variable NAMES, not collections): `Typography/font family` = Krungthai Next · `Primary/KTBlue` · `Text/Default/*` · `Spacing/<n>` — on the Bridge: nodes in the base bind to variable collection `❖ NEXT` (key `e03564337abb1e70e48a18da6dd9084714728372`), usually alongside `3. Size` and `4. Typography`; or the file name contains "NEXT"
- **Default screen size:** 390 × 844 (legacy 375 × 812) · Small = 360 wide · Large = 440
- Font in the product: Krungthai Next (Regular / SemiBold only). Legacy screens use `Krungthai Fast`

## Board anatomy — **harvested 2026-07-27** (file `[Test Case] UI State & Edge Case Generator`, boards 8.1 / 14.1 / 11.1)
> Ground truth for **NEXT USP Revamp Payment**. Other projects have their own values — never copy these across projects.
> Re-harvest with `scripts/harvest-board.js` if the team changes style.

```
FRAME 'Permutation_<full screen name>'   [V · gap 64 · padding 64 all round]  fill #E5E7EB   parent = the flow's SECTION
└── FRAME 'case'                         [V · gap 64]                    ← one group per case category
    ├── TEXT '<Category> Permutations'    32px                           ← sub-group title
    │   (a further nested category → 24px)
    └── FRAME 'case'                     [H · gap 64 · WRAP]             ← row (fixed width)
        └── FRAME 'case'                 [V · gap 40]                    ← case column
            ├── FRAME 'Description'      [V · gap 24]                    ← caption block
            │   ├── FRAME 'case'         [V · gap 0]                     ← label group
            │   │   ├── TEXT 'Case#N'                ← no space
            │   │   └── TEXT '<case name, EN>'
            │   └── TEXT '<Thai description "กรณี…">'   width 375
            └── <screen slot 390×844>    (small 360 · legacy 375×812 · tall scroll screens keep the base height)
```

| Role | Font | Size / line-height | Color |
|---|---|---|---|
| Sub-group title | Krungthai Next **SemiBold** | 32 / **48px** | `#020617` |
| `Case#N` + case name (EN) | Krungthai Next **SemiBold** | 24 / **36px** | `#475569` |
| Thai description | Krungthai Next Regular | 16 / **24px** | `#020617` |

> **Re-harvested 2026-08-11** (board `Permutation_JUN26.02.1.14.1_…Input Information Top-Up_Filled`, same file):
> case column gap is **40** (not 24 — 24 is the caption block's inner gap) · Thai description is `#020617` (a single legacy node uses `#000000`) · group gap is **64** · slot heights follow the base screen, so a tall scroll screen gets a tall slot (390×1381 seen there).

- **line-height is always PIXELS** (1.5×), never AUTO
- Fonts seen inside legacy screens (`Krungthai Fast`) belong to **the screens, not the captions** — do not mix
- Internal layer names: the team reuses `case` at every level (or auto names like `Frame 10000xxx`). **Team's layer-name standard (2026-09-27) when building new or converting:** group = the category title text · row = `Row` · case column = `Case#N - <name>` · caption block = `Description` · Thai description = `Note` — same geometry as above, only the names differ
- **Link:** CONNECTOR named `Permutation` · `#FAB900` · weight 5 · `ELBOWED` · from the **main INSTANCE inside the screen (magnet BOTTOM)** → **board (magnet TOP)** · parent = SECTION
  **2026-08-18 (verified on healthy team lines 302749/302753 + a hand-drawn exemplar):** caps **`TRIANGLE_FILLED` at the screen end · `ARROW_LINES` into the board**. **Anchor = the main screen INSTANCE inside the frame (magnet BOTTOM) → the board frame (magnet TOP)** — 276:304854 (frame-bound) and 276:304468 (endpoints → SECTION, loose) are broken outliers; never pick them as the exemplar. Route = screen bottom-center → board top-center (straight when aligned, elbow when not — no need to move the board). In this file the **desktop Bridge cannot clone ANY connector** (healthy ones included, 3/3 throw) and `createConnector` is undefined in both runtimes — **but `use_figma` (official MCP) clones + re-points the same lines fine** (proven 2026-08-18). Recovery ladder: ① clone + re-point via `use_figma` ② human hand-draw/Cmd+D + plugin re-point ③ capped VECTOR placeholder. The VECTOR fallback (per-vertex caps via `setVectorNetworkAsync`) is a visual placeholder only — it does not attach, and **an unattached line gets rejected**. Full checklist: board-grammar §Link rule.
  Pointer: SKILL.md Phase 4 step 5 + `board-grammar.md` §Link rule win — clone + re-point, else ask for Cmd+D (no connector in the file → the user draws one with Shift+C); never finish with an unattached VECTOR.
- **Placement:** flow band at `y≈147–4200` · permutation band at **`y≈6176`** · boards ordered by x following the screen order in the flow (leaving gaps for screens that have no board yet) · the band belongs to the SECTION that holds the flow's boards — a base sitting in a sibling section with no boards (Payment 29.1) is the *shared band in another section* case → ask (Phase 4 step 3)
- **Board width:** choose a column count that fits the gap between neighbours — `n×390 + (n-1)×64 + 128` · **minimum = 1 column = 518** — a slot narrower than that is "no free span" (Phase 4 step 3) · the formula is the default, not a law: team boards also run off-grid widths (1411 / 2289 / 3708) and leave 88–455 between boards — match the neighbours, default gap ≈ 100

> **Not to be confused with DGL Revamp** — screens named `…_DGL Revamp_NX_…` run in the NEXT app but are a **separate project** with their own board style → `projects/dgl.md`.

## Layout (school and conventions)
- **School A** (flow + permutation band + link)
- Canvas: dark on the reference boards · captions are **bilingual** (EN name + Thai condition)
- **Device variants are separate cases** (a `Small screen` case with a 360-wide slot), not extra columns
- Granularity: one board per screen; one sub-group per case category (Input / Error Handling / Screen State / Coupon State …)
- **A shared `Common Handling` board** (`Permutation_JUN26.02.1.8.1_…`) holds `Server Down · Unable Connect · Repeat Transaction · Session timeout` for the whole flow → **individual screens must not duplicate these** (check before enumerating)
- Fraud Engine (PIN / Dip Chip / consent / liveness) has its own boards `…34.1–46.1` → separate modules, do not fan them out inside a payment screen

## Naming — **always look at the existing boards in the file first and match them** (NEXT uses two forms in practice)
| Form | Where | Example |
|---|---|---|
| **`Permutation_<full screen name>`** (underscore) | file `[Test Case] UI State & Edge Case Generator` / Universal Payment — **verified 2026-07-27** | `Permutation_JUN26.02.1.13.1_NEXT_USP Revamp Payment_Payment Information` |
| Suffix `<Field> Permutations` | Apply LOC boards | `Loan Amount Permutations` |
- `scan-cases.js` recognizes `Permutation:` / `Permutation_` / `… Permutations` (and filters by node type so a title text node is not counted as a container)
- The board name carries the base screen's full name, number included — when the screen is renamed or renumbered, rename the board to match
- Section band (if present): `NEXT_Screen Flow_<REL.EPIC>_<FLOW>_<YYYYMMDD>`
- **Label is `Case#N` (no space)** in the Universal Payment file; the regex accepts both forms, but match the neighbouring boards
  - **Variant (harvest 2026-09-29, board `…1.14.1_Payment` 438:377613):** that board uses **`Case #N` (with a space)** — still strict. Payment 29.1 Confirmation (512:115111) followed it

## Component → category (Phase 1, L2 detection)
> Matches on **name patterns**. Component keys are more precise — add them here when known. No match = **flag as "unmapped", never guess**.

| If instance.name matches | → category (pack in case-library) |
|---|---|
| the top-level INSTANCE that fills the frame (named after the screen: `Confirmation Topup`, `Select Top-Up`) | **the screen itself — NOT a pack**; map its children instead |
| `/^top ?bar$/i`, `/^status ?bar$/i`, `/^header$/i`, `/iphone indicator\|home ?indicator/i` | **OS / navigation chrome — NOT a pack. Check the NOT-a-pack rows FIRST** (seen on 4/4 Top-Up screens, 2026-09-21) |
| `/^(back\|close\|symbol\|icon\|coupon icon)$/i` | **icon asset — NOT a pack** |
| `/quick ?(button\|menu)\|shortcut/i` | `fav/list-count` + `scrolling/*` (horizontal rail) · confirmed 2026-08-11 · **sits above the button row**: `Quick Button` would otherwise match `/button/` |
| `/text ?field/i`, `/input/i`, `/textbox/i` | `textfield/*` (+ `textfield-addon` if it is a money field) |
| `/date ?picker/i` | `datepicker/*` → chains to `datecalendar`, `dateroller` |
| `/calendar/i` | `datecalendar/*` |
| `/toast\|snackbar/i` | `toast/*` |
| `/radio/i` | `selection-radio/*` |
| `/checkbox/i` | `selection-checkbox/*` |
| `/image\|banner\|thumbnail\|logo/i` | `image/*` |
| `/button\|cta/i` | interaction states (Default/Pressed/Disabled) — not a separate pack · id `button/interaction-states` (Tier-3 ids table) |
| `/search ?bar\|search/i` | `textfield/*` (search field — no validation pack, no mandatory/optional) · confirmed 2026-08-11 |
| `/switch\|segment\|tab ?bar/i` | navigation — tab change (axis 9), not a component pack · confirmed 2026-08-11 |
| `/^list$\|list ?item\|row/i` | list rows → `empty/section` · `text/*` (long name) · `image/*` (row logo) · `tmpl/entitlement` (row disabled) · confirmed 2026-08-11 |
| `/^transaction$/i` (from→to card), `/text ?information/i` (label–value row) | `text/*` · confirmed 2026-10-27 (Payment 29.1 Confirmation) |

## Anchors (READ-ONLY — for harvesting and comparison)
- File `lN13minj5i19c2fEyBSF3q`: **Apply LOC** `0:1` · **Coupon** `16:20211` · Universal Payment section `Revamp Payment` `129:187281`
- Never write into reference/production files — use a scratch file for tests

## Tier-3 packs (NEXT-specific — this table is canonical here; harvest full captions per pack during LEARN)
> Pull these when the base belongs to that flow. Axis 6 (business matrix) is almost entirely Tier 3. **Real numbers must come from the brief, otherwise `⚠️ ยืนยันค่า`.**

| Pack | ~cases | Notable business rules |
|---|---|---|
| Loan Calculator / Loan Amount | 9–12 | round down to the nearest thousand · minimum · salary multipliers · maximum ⚠️ |
| Monthly Income field | 5 | maximum value · minimum threshold ⚠️ |
| Occupation / Business Type chain | 3 / 8 | dropdown → sub-dropdown → "other, please specify" → inline error |
| Referral Code | 4 | typing · validation on length |
| Address edit (legal / current / work) | ×3 contexts | save disabled/enabled · two postal codes · back |
| Consent (Model / NCB) | 3 + 3 | default (confirm disabled until scrolled to the bottom) · selected · consent error popup |
| Verify PIN | 3 | session PIN · wrong < 5 · wrong ≥ 5 (locked) |
| Coupon matrix | ~21 | discount by %/amount/product/gift · expired · ineligible · zero payable · name too long ⚠️ |
| MWA (water biller) tiers | 9 | overdue > 1 month · VAT · suspension fees · installments ⚠️ |
| Source of Fund eligibility | 4–6 | all eligible / ineligible / none / error |
| Bill payment input | 5 | empty stage · multiple fields · biller to favorite · field display |
| Bill payment error handling | 5 | reference number incorrect · incorrect biller code · outstanding payment |
| Face liveness | 12+5+3 | error catalog · motion challenge · environment — **module: run on the eKYC screen itself** |

### Tier-3 ids already on boards — reuse id + caption **verbatim** (read back from the canvas 2026-09-21)
> A Tier-3 case that recurs gets its row here the first time it is minted; the next board copies it. "On boards" names the FLOW too — another flow's screen with the same number has no board until it is built (Payment 29.1 got its own on 2026-09-29). The ids themselves are flow-agnostic: the same situation on another flow's screen reuses the id verbatim.
> A pack above that has no id yet: mint `<pack in kebab-case>/<case in kebab-case>`, use it, and add the row here after the build.

| id | caption (EN — TH) | on boards |
|---|---|---|
| `coupon/expired-at-confirm` | Coupon expired at confirm — กรณีคูปองหมดอายุ/ถูกใช้ไประหว่างยืนยันรายการ ⚠️ ยืนยัน business rule | Top-Up 29.1 Confirmation |
| `coupon/zero-payable` | Zero payable — กรณีส่วนลดเต็มยอด ยอดชำระ 0.00 บาท | Top-Up 29.1 Confirmation |
| `coupon/none` | No coupon — กรณีไม่ใช้คูปอง ⚠️ ยืนยันการแสดงแถวส่วนลด | Top-Up 29.1 Confirmation |
| `coupon/percent` | Coupon discount % — กรณีส่วนลดแบบ % ⚠️ ยืนยันการแสดงผล | Top-Up 29.1 Confirmation |
| `coupon/discount-type` | Discount type — กรณีคูปองส่วนลดแบบ % / จำนวนเงิน / สินค้า / ของแถม | Top-Up 19.1 Coupon Chooser |
| `coupon/expired` | Expired — กรณีคูปองหมดอายุ | Top-Up 19.1 Coupon Chooser |
| `coupon/ineligible` | Ineligible — กรณีคูปองใช้กับรายการนี้ไม่ได้ | Top-Up 19.1 Coupon Chooser |
| `button/interaction-states` | Button interaction states — กรณีปุ่ม Default / Pressed / Disabled (ONE case showing the three states) | Top-Up 29.1 · 19.1 · Payment 29.1 |
| `fee/charged` | Fee charged — กรณีมีค่าธรรมเนียม > 0 บาท ⚠️ ยืนยันค่า | Payment 29.1 Confirmation (minted 2026-09-29) |
| `memo/empty` | No memo — กรณีไม่กรอกบันทึกช่วยจำ ⚠️ ยืนยัน: ซ่อนแถวหรือไม่ | Payment 29.1 Confirmation (minted 2026-09-29) |
| `bill-payment-input/multiple-fields` | Multiple fields — กรณี biller มีหลาย reference ⚠️ ยืนยันจำนวน field | Payment 29.1 Confirmation (minted 2026-09-29) |
| `mwa-tiers/overdue-vat` | MWA overdue + VAT — กรณีค้างชำระเกิน 1 เดือน มี VAT | Payment 29.1 Confirmation (minted 2026-10-27) |

> Payment 29.1 Confirmation also reuses `coupon/expired-at-confirm` · `coupon/zero-payable` · `coupon/none` · `coupon/percent` verbatim (2026-09-29).
> `Transaction` · `Text Information` (unmapped 2026-09-29) → `text/*`, answered 2026-10-27 — now in §Component → category.

## Screen facts (persisted ⊘ — pre-bucket these before enumerating; do not re-propose)
> Pointer: SKILL.md Phase 2 step 1 wins — a `*` row covered by the flow's shared board counts as มีแล้ว, not ⊘.
| Screen | caseId | reason | date |
|---|---|---|---|
| `*` (any USP Revamp flow that has a `…_Common Handling` board — Top-Up: `1.12.1` · Payment: `1.8.1`) | `tmpl/server-down` · `tmpl/session-timeout` · repeat transaction | covered once by that flow's Common Handling board (Case#1–5) — check the board exists in THIS flow before applying | 2026-08-11 |
| `*` (same scope as the row above) | `screen/error-full` · `screen/retry-loading` · `screen/block-retry` | the flow's Common Handling board also owns the full-screen error and its retry (Case#1 Server Down · Case#2 Unable Connect to Server) — confirmed by the flow owner; check the board exists in THIS flow before applying | 2026-09-22 |
| `1.13.1 Select Top-Up` | `screen/empty` | the biller list is server master data and always has rows — "no rows" only happens as a fetch failure → `screen/error-full` | 2026-08-11 |
| `1.13.1 Select Top-Up` | `screen/loading-spinner` | list screens in this flow load with a skeleton, never a full-screen spinner | 2026-08-11 |
| `1.13.1 Select Top-Up` | `screen/loading-lazy` · `screen/block-retry` | the biller list is fetched once in full, no pagination | 2026-08-11 |
| `1.13.1 Select Top-Up` | `textfield/disabled` · `textfield/mandatory-optional` · `textfield/error-*` | the search bar is a filter, not a form field — no validation, never disabled | 2026-08-11 |
| `1.13.1 Select Top-Up` | `datepicker/*` · `datecalendar/*` · `dateroller/*` · `selection-radio/*` · `selection-checkbox/*` · `toast/*` · `nav/badge` | those components are not on this screen | 2026-08-11 |
| `1.13.1 Select Top-Up` | `tmpl/threshold` · `tmpl/insufficient` · `tmpl/validation-inline` · `tmpl/dropdown-dismiss` · `tmpl/sof-eligibility` | no money input on this screen — they belong to `1.14.1 Input Information Top-Up` | 2026-08-11 |
| `1.13.1 Select Top-Up` | `tmpl/ekyc` · `tmpl/consent` · `tmpl/retry-lockout` | separate modules with their own bases (Fraud Engine 1.34–1.56 · Session PIN 1.8/1.10/1.11) | 2026-08-11 |
| `1.29.1 Payment Confirmation` | `screen/loading-skeleton` | the confirmation screen does not fetch on entry — its data arrives from 1.14.1 Payment; the only loading state is the spinner after tapping confirm (`screen/loading-spinner`) | 2026-10-22 |

## Verify config (paste into `scripts/verify-board.js` CONFIG)
> Per run, add: `boardId` · `expectedCases` · `baseNodeId` + `expectedBaseNodes` · `linkId` (+ `linkCaps` from the harvest) · `knownCaseIds`. G5 lists whatever is left empty in `stats.skipped`.
```js
labelStyle: "strict",                     // Case#N exactly → renumber-compatible
slotSizes: ["390x844","360x844","440x844","375x812"],  // normal · small · large · legacy — for a standard 844 base
// Slot height follows the BASE (§Board anatomy). Base not 844 tall → replace 844 with the base height
// measured at G1, e.g. base 862 → ["390x862","360x862","440x862"]. Never resize slots to 844 to make this pass.
titlesFullWidth: false,                   // NEXT headers are not forced to span the group
```
