<!-- ⚠️ DO NOT edit or overwrite this file — Lead / Maintainers only, by Pull Request (references/governance.md) -->
# board-grammar — how permutation boards are laid out (Phase 4, Report lines for Phase 5)

> **This file is the cross-project grammar; project numbers belong in `projects/<name>.md`** — every project lays boards out differently, and a project named here is only an example.
> The real values (spacing · fonts · colors · structure) live only in **`projects/<name>.md` §Board anatomy**.
> No data for that project yet → **run `scripts/harvest-board.js` on a board the team already made**, then keep it as a LEARN draft (`governance.md` — Skill never writes the project file itself).

---

## Hard rule: harvest before scaffold
> **The sibling board nearest the new board's slot is the ground truth** — same SECTION first, else the same FLOW (the outer section); harvest it on every build (one call). Projects run several dialects per flow or page, so the neighbour outranks the project file; the project file supplies the defaults only when the flow has no board at all.
**Never build a board from memory, from generic defaults, or from another project.** On every build:
1. Find the board to harvest (`scan-cases.js` locates containers): the nearest sibling in the SECTION → else in the same FLOW. The flow has none → the project file's §Board anatomy defaults; if they were never verified in this file, harvest any team board in the file first
2. **Run `scripts/harvest-board.js` verbatim** against it (replace `BOARD_HINT`; widen `SCREEN_W` for a tablet / desktop project). **Never hand-write a shortened version** — a shortened one drops sections (the links, typically) and then reports "no connector" for a project that clearly has one. The script exists precisely so nothing gets skipped.
3. Compare with `projects/<name>.md` — if it differs or is missing, build from the harvest and put the difference in the Change Request (`governance.md` §3; as grammar — words + ratios — never per-screen geometry); never edit the project file
4. **No board in the flow and no project-file defaults** → **ask the user**, do not guess

## What the harvest must capture (miss one and the board won't match the team's)
| # | Item | What you need |
|---|---|---|
| 1 | **Shell** | How many nested levels · auto-layout direction per level · does it wrap |
| 2 | **Spacing** | gap + padding at **every level** (board / group / row / column / caption / label group) |
| 3 | **Typography** | Per role: `fontName.family` **plus style (weight)** · size · **lineHeight (PIXELS vs AUTO)** · color |
| 4 | **Colors** | Board fill · text color per role · strokes |
| 5 | **Caption shape** | How many text nodes · their order · does `Case#N` contain a space · which language sits in which node |
| 6 | **Screen slot sizes** | Normal / small / large screen widths that board uses |
| 7 | **Grouping** | Are there sub-groups · title levels · what criterion groups them |
| 8 | **Link to the screen** | Kind (CONNECTOR / VECTOR / none) · color · weight · line type · endpoints (which node, which magnet). **Do not conclude "none" without checking** — links live on the SECTION, not inside the board, and a file often has two kinds (a flow link and a permutation link) distinguished only by name and dash pattern |
| 9 | **Placement** | Which band the board sits in (x/y relative to the flow) · parent is SECTION or PAGE · where the neighbours are |
| 10 | **Naming** | Board name pattern · internal layer names |

> `harvest-board.js` returns all ten in a single call — read the result and fill in the project file.

## The shape most boards take (a common silhouette, not required values)
```
board                          ← name per project convention; fill/padding from the harvest
└── group (one per case category)   ← present or not, depending on the project
    ├── title                       ← size/weight from the harvest
    └── row (usually wrapping)
        └── case column
            ├── caption block       ← 1–3 text nodes, per the harvest
            │   └── label `Case#N` + (case name) + (description)
            └── screen slot         ← phase 1 = placeholder · phase 2 = the real screen
    stampCase(...) on the case column (scaffold-kit.js; contract-and-runtime.md §2)
```

## Rules that hold for every project (independent of style)
- **The case label is its own text node, in the project's label style** (`contract-and-runtime.md` §3 Label styles): `strict` = the whole string is `Case#N` / `Case #N` (regex `/^\s*Case\s*#?\s*(\d+)\s*$/`, renumber-compatible) · `loose` = `Case #N - <name>` · `indexed` = `<g>.<n> | <name>` or `#<n>[.<m>] <name>`. The project file says which one; never mix styles on one board
- **Everything is written inside one board node** → rollback = delete it + its Connector Line (the link lives on the SECTION)
- **Never touch the base**, and never modify the team's existing boards (an AUDIT yes may only add new cells: `learn-audit.md` AUDIT step 6)
- **line-height**: if the team sets PIXELS, set PIXELS (AUTO throws off spacing across the whole board)
- **Caption fonts ≠ the fonts inside the screens** — a harvest will show both sets; never apply a screen font to captions
- **Size the board so it cannot overlap its neighbours**: read `siblingBoards` from the harvest, then pick a column count where `n×cellW + (n-1)×gap + padding×2` fits the available gap, unless `projects/<name>.md` Board width fixes it (CLICX: one row per Group)
- **Placeholder (phase 1)**: sized like that project's real screen slot, centered label `◻︎ Case Spec — awaiting design`. **Never use the words "Pending Design"** — on some boards that is a genuine status for a case the team hasn't designed yet

## The 3 layout schools (used to classify how a project lays boards out)
| School | Shape | Typically |
|---|---|---|
| **A · Flow + Perm** | Flow band on top · permutation band below · a link drawn from the screen down to its board | Long multi-step flows |
| **B · Grid-matrix** | Matrix of row=dimension × column=state · numbered sub-groups | Multi-dimensional cases / component-heavy screens |
| **C · Section-per-tab** | Section bands separating zones · multiplied by tab / branch / partner / language | Several tabs or scenarios |

Real boards **mix schools** — the primary school and the mix belong in `projects/<name>.md` (new finding → Change Request).

## Tool limitation (applies to every project)
**A design file cannot create CONNECTOR nodes through the plugin API** — `figma.createConnector` is undefined. `clone()` on an existing connector **works in some design files and throws in others** — and the gate varies by FILE **and by RUNTIME**: in the NEXT test file the desktop Bridge throws on every clone while **`use_figma` clones the same connector successfully** (proven 2026-08-18); in the CLICX file the Bridge clone worked (2026-07-31) → **always try the clone in the active runtime first; on a throw, retry the clone in the OTHER runtime (`use_figma` ↔ Bridge)**; only when both refuse fall back per the Link rule below (step 5 ③: the user duplicates a connector with Cmd+D, or — no connector in the file — draws one with `Shift+C`; Skill then re-points it).

## Link rule — replicate, don't approximate (the most-misdrawn item, in EVERY project)
The screen→board link keeps getting drawn as "a colored line, close enough" — and it gets rejected every time. The link — a cloned or user-drawn CONNECTOR (a VECTOR only where the project's own links are VECTORs) — must replicate the harvested exemplar on all five counts:
1. **Anchor** — start at the exact point the project attaches to (the screen FRAME or the main INSTANCE inside it, magnet BOTTOM = bottom-center); never a corner, never the caption. **Overflow exception:** when the main INSTANCE is taller than a clipping screen frame (`frame.clipsContent && instance.height > frame.height` — scroll screens), its bottom edge lies below the visible screen and the line looks detached → anchor the **FRAME** instead. Always read back: the line must start within ~10px of the screen frame's bottom edge
2. **Route** — screen bottom-center → board top-center: straight when they happen to align, a single elbow when they don't. Judge the route from a **healthy** exemplar (both endpoints bound to real nodes) — loose connectors pinned by position are broken leftovers, not the style
3. **End caps — the most-missed detail** — real connectors carry a different cap per end (e.g. NEXT: `TRIANGLE_FILLED` at the screen · `ARROW_LINES` into the board). A VECTOR gets per-end caps only via per-vertex `strokeCap` in `setVectorNetworkAsync`; a bare capless line is wrong
4. **Ink** — color · weight · dash · name, from `projects/<name>.md`
5. **Attachment** — if the project's links are CONNECTORs, the deliverable is an **attached** connector; an unattached look-alike gets rejected. Escalation ladder: ① `clone()`+re-point in the active runtime → ② clone throws → **retry the clone via the other runtime** (`use_figma` clones where the Bridge is blocked — proven 2026-08-18) → ③ both refuse → **re-pointing still works everywhere**: ask the user to **Cmd+D** any exemplar connector (no connector in the file → draw one with `Shift+C`), then re-point it programmatically. Ask in exactly these words — clone refused: `Skill ต่อ Connector Line เองไม่ได้ในไฟล์นี้ — ช่วยกด Cmd+D ที่ Connector Line เส้นไหนก็ได้ 1 ครั้ง แล้ว Skill จะย้ายปลายให้` · no connector in the file: `ไฟล์นี้ยังไม่มี Connector Line ให้ copy — ช่วยลากจาก Key Screen ไป Permutation Board ด้วย Shift+C 1 เส้น แล้ว Skill จะจัดปลายให้`. Never finish with an unattached VECTOR — G5 fails it, and a non-interactive run stops at Phase 3 anyway
Anchor/route/caps are harvest item **8** — if the project file does not record them yet, harvest before drawing.

## Scaffold stops (SKILL.md Phase 4 steps 2–3 ask the question; these are the tests, then the Report lines)
- **Sibling duplicate** — the confirmed set is ≥90% identical to a sibling Permutation Board whose Key Screen is another screen. Compare by caseId; unstamped siblings carry none, so compare by Case name. Read each sibling's Cases with `scan-cases.js` `DETAIL = true`, `SCOPE_ID` = that board (Phase 1 ran with `DETAIL = false`, counts only). No way to compare → the Report always adds `Skill เทียบกับ Permutation Board ข้างเคียงไม่ได้ — ไม่มี stamp ให้เทียบ`.
- **No room** — the board needs the column count `projects/<name>.md` Board width gives (fitted to the free span where the project allows that; harvest `siblingBoards` + section size). No free span where the project's ordering puts it, or a slot narrower than the project's minimum width → the SKILL.md Phase 4 step 3 stop.
- **Report lines** (SKILL.md Phase 5) — a loose or indexed label style → `เพิ่ม/ลบ Case บน Permutation Board นี้แล้วต้องไล่เลข Case# เอง` · a project without links → `โปรเจคนี้ไม่ใช้ Connector Line — Verify ข้ามข้อนี้` · Verify fails → `Verify ไม่ผ่าน:` + plain words such as "Connector Line ไม่ติดกับ Key Screen" or "Placeholder ของ Case#3 ขนาดไม่ตรงกับ Key Screen" instead of the JSON; fix and re-verify.

