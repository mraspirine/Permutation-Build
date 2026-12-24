# permutation-board-builder

Skill สำหรับ Claude Code ที่ช่วย**สร้าง Permutation Board ใน Figma ตามสไตล์ของแต่ละโปรเจค** พร้อม Case ที่เห็นบน UI ของจอนั้น

วิธีใช้คือชี้จอใน Figma ให้มัน 1 จอ แล้วมันจะ:

1. อ่านจอว่าอยู่โปรเจคไหน เป็นจอแบบไหน มี component อะไรบ้าง
2. แตกเคสให้ 2 ระดับ — เคสระดับจอ (loading / empty / error / จอเล็ก ฯลฯ) กับเคสของแต่ละ component ที่อยู่บนจอ (text field ก็มีชุดของมัน dropdown ก็มีชุดของมัน)
3. สรุปเป็นตารางให้ดูก่อน ตัด/เพิ่มได้ — **อยากได้แค่ list เคสก็จบตรงนี้ ยังไม่มีอะไรถูกเขียนลงไฟล์**
4. ถ้ายืนยัน มันถึงจะสร้าง Permutation Board บน canvas ให้ หน้าตาเหมือนที่ทีมทำเองทุกอย่าง

**เวอร์ชันนี้ทำแค่โครง** — แต่ละเคสจะได้ label `Case#N` + คำอธิบาย + ช่องจอเปล่า
(`◻︎ Case Spec — awaiting design`) ไว้ให้ designer มาออกแบบต่อ ยังไม่ได้ออกแบบจอในเคสให้

---

## ติดตั้ง

```bash
cp -R permutation-board-builder ~/.claude/skills/
```

เคยลงชื่อเดิม `figma-permutation-build` ไว้ ให้ลบโฟลเดอร์เดิมใน `~/.claude/skills/` ก่อน ไม่งั้นจะมี Skill ซ้ำกัน 2 ตัว

เสร็จแล้วเรียกด้วย `/permutation-board-builder` หรือพิมพ์คุยปกติเลยก็ได้ เช่น
"สร้าง permutation board ของจอนี้", "วางโครง permutation board", "เช็ค UI Case บน permutation board"

## ต้องมีอะไรบ้าง

| ของ | เอาไว้ทำอะไร |
|---|---|
| **Figma MCP** (ตัว official) | อ่านจอ + เขียน board |
| **figma-console Desktop Bridge** | ใช้ตอนไปอ่าน board ใหญ่ๆ ที่มีอยู่แล้ว (MCP ตัว official อ่านแล้วล้น) และ board ที่เคยสร้างผ่าน Bridge |
| Node.js *(ไม่บังคับ)* | ไว้รัน self-check ของสคริปต์ เช่น `node scripts/scan-cases.js` |
| **โมเดล Sonnet ขึ้นไป** | ใช้ Sonnet, Opus หรือ Fable ไม่แนะนำ Haiku: ผลทดสอบ 2026-11-19 บน CLICX + NEXT Sonnet ได้ 9, Opus 9.5 แต่ Haiku ได้ 6.5 เพราะยังใส่แถวหลักฐานในตารางหัวข้อความ และพิมพ์ข้อความต่อท้ายหลังจุดที่ต้องหยุด แม้กฎจะเขียนไว้แล้ว |

## เช็คว่าเครื่องพร้อม (ทำครั้งเดียวตอนติดตั้ง)

1. ต่อ **Figma MCP ตัว official** ให้ Claude Code แล้วลองสั่ง "อ่านจอนี้ให้หน่อย" พร้อมลิงก์ Figma สักจอ — อ่านได้ = ผ่าน
2. เปิดไฟล์ Figma ที่คุณ **แก้ไขได้** (ไฟล์ทดลองก็ได้) แล้วบอก Claude ว่า
   "รัน `scripts/smoke-test.js` ของ permutation-board-builder กับไฟล์นี้"
3. ผลที่ต้องได้:

```
{ "ready": true, "checks": { "guard": "ok", "write": "ok", "stamp": "ok (shared store)" } }
```

สคริปต์สร้าง frame ทิ้ง 1 อันนอกจอแล้วลบเองทันที ไม่มีอะไรค้างในไฟล์
`write` ไม่ผ่าน = ไฟล์เป็น view-only · `guard` ไม่ผ่าน = ส่งชื่อ/คีย์ไฟล์ผิด (ข้อความ error บอกว่าต้องใช้อันไหน)

> **figma-console Desktop Bridge ไม่จำเป็นสำหรับการเริ่มใช้** — ต้องใช้เมื่อ section มี board เยอะจนคำตอบจาก MCP ตัว official
> ใหญ่เกิน (~20 KB แล้วจะ error) หรือเมื่อจะเช็ค UI Case บน board รุ่นเก่าที่ stamp ไว้ผ่าน Bridge

## ใช้งานอย่างเดียว ไม่แก้ไฟล์ Skill

ทุกคนใช้ไฟล์ชุดเดียวกันเป็นจุดกลาง งานจะได้ออกมาเหมือนกันมากที่สุด ตอนใช้งาน Skill จึงไม่เขียนไฟล์ของตัวเอง
และไม่ชวนให้แก้ สิ่งที่คุณตอบหรือตัดออกมีผลแค่รอบนั้น อยากให้ใช้ทุกครั้ง แจ้งทีมดูแล Skill

## ใช้กับโปรเจคตัวเองครั้งแรก

ในนี้แถมโปรเจคที่สอนไว้แล้ว 5 ตัว (`projects/next.md`, `projects/dgl.md`, `projects/clicx.md`, `projects/ptp.md`, `projects/tungngern.md`)
แต่นั่นคือ**ธรรมเนียมของทีมนึงเท่านั้น ไม่ใช่ค่ากลางของทุกคน** — พอเอาไปใช้กับโปรเจคที่ยังไม่ได้สอน มันจะรู้ตัวว่าไม่รู้จัก แล้วใช้ Case Library กลางทำ Case List ให้ แต่ยังไม่สร้าง board

ทีมดูแล Skill เพิ่มโปรเจคใหม่ได้ด้วยโหมด LEARN:

1. สั่ง "LEARN โปรเจคใหม่" พร้อมลิงก์ board ที่ทีมเคยทำไว้
2. Skill วัด board นั้นด้วย `scripts/harvest-board.js` แล้วทำไฟล์ร่างจาก template ไว้นอกโฟลเดอร์ Skill
3. ทีมดูแลตรวจ แล้วเอาไฟล์ไปใส่ใน `projects/`
4. หลังจากนั้น board ทุกอันจะถูกสร้างตามค่าที่วัดมาเป๊ะๆ

ถ้ายังไม่เคยมี board เลยสักอัน มันจะถามคุณ ไม่เดาเอง

> เรื่องจริงที่อยากให้รู้: 2 ใน 5 โปรเจคที่แถมมา (NEXT กับ DGL Revamp) อยู่**แอปเดียวกัน
> อยู่ไฟล์ Figma เดียวกันด้วยซ้ำ** แต่ board คนละสไตล์เลย — ฟอนต์ สี ระยะ รูปแบบ label
> ระบบนับเลข ต่างหมด นี่แหละเหตุผลที่ skill ถูกบังคับให้ไปวัดของจริงก่อนสร้างทุกครั้ง (gate G1)
> แทนที่จะเชื่อชื่อโปรเจค

## ข้างในมีอะไร

```
permutation-board-builder/
├── SKILL.md                    ตัวคุมเกม: ลำดับงาน 6 เฟส (0–5), ด่าน 6 ด่าน, ข้อความที่ส่งคนรัน, กติกากลาง
├── README.md                   เอกสารฉบับนี้
├── CHANGELOG.md                บันทึกการเปลี่ยนแปลงที่มีผลต่อพฤติกรรม
├── references/                 ความรู้กลาง ใช้ได้ทุกโปรเจค
│   ├── case-library.md         คลังเคส — ระดับจอ + ราย component
│   ├── archetype-cases.md      ประเภทจอ 6 แบบ + 9 แกนที่ต้องไล่ให้ครบ
│   ├── board-layout-rules.md   กติกาการวาง board + checklist 10 ข้อตอนไปวัดของทีม
│   │                           (ตั้งใจไม่มีตัวเลขของโปรเจคไหนอยู่ในไฟล์นี้เลย)
│   ├── contract-and-runtime.md สัญญากลางของ board · stamp · label style · runtime · วิธีเขียนลง Figma
│   └── learn-audit.md          โหมด LEARN (สอนโปรเจคใหม่ สำหรับทีมดูแล) + AUDIT (เช็ค UI Case บน Permutation Board ที่มีอยู่ + ความคืบหน้า)
├── projects/                   ความจริงของแต่ละโปรเจค
│   ├── next.md                 NEXT — label แบบ strict, จอ 390×844
│   ├── dgl.md                  DGL Revamp — อยู่แอปเดียวกับ NEXT แต่ board คนละสไตล์
│   ├── clicx.md                CLICX — caption เป็น instance, จอ 375×812
│   ├── ptp.md                  PTP — board เป็น GRID, label แบบ `1.2 | ชื่อ`, จอเป็น instance 390×844
│   ├── tungngern.md            TungNgern — board วางอิสระ (ไม่มี auto-layout), label แบบ `Case N: ชื่อ`, จอเป็น frame 360×640
│   └── _template.md            แบบฟอร์มเปล่าสำหรับบันทึกโปรเจคใหม่
└── scripts/                    โค้ดที่ยิงเข้า Figma
    ├── scan-cases.js           สำรวจว่ามี board/เคสอะไรอยู่แล้ว ทำไปกี่ %
    ├── harvest-board.js        วัดสไตล์ board ของทีม (ด่าน G1)
    ├── scaffold-kit.js         ชุดฟังก์ชันสร้างของ — ตัวเดียวที่เขียนไฟล์จริง
    ├── smoke-test.js           เช็คว่าเครื่องพร้อม: เขียนได้ · stamp ติด · guard ทำงาน
    └── verify-board.js         ชุดตรวจ 9 ข้อ (รวมเส้นโยง + ขอบ section) ต้องผ่านถึงเรียกว่าเสร็จ (ด่าน G5)
```

## มันทำงานยังไง

```
จอ → Detect → Profile → แตกเคส → Confirm ◄ หยุดตรงนี้ = ได้ list เคส ไฟล์ยังสะอาด
                            ↓ (กดยืนยันแล้วเท่านั้น)
                       Scaffold → Verify → ได้ board บน canvas
```

ทุกขั้นมีด่านกั้น สองด่านที่สำคัญสุด:

- **G1 — วัดก่อนสร้าง** ทุกโปรเจควาง board ไม่เหมือนกัน (ระยะ ฟอนต์ line-height
  รูปแบบ caption เส้นโยง) และโปรเจคเดียวกันยังต่างกันราย flow ได้ skill เลยวัด **board ข้างเคียงใน section เดียวกัน (ไม่มีก็ใน flow เดียวกัน)**
  ทุกครั้งที่มี (1 call) ห้ามเดา
- **G5 — ตรวจก่อนจบ** `verify-board.js` เช็คให้หมด: จำนวนเคส เลขซ้ำ รูปแบบ label
  ขนาดช่องจอ ไม่ทับ board ข้างๆ ไม่ล้น section **เส้นโยงต้องเกาะจริง มีหัวเส้น และเริ่มที่ขอบล่างของจอ**
  และ**จอต้นทางต้องไม่โดนแตะแม้แต่ node เดียว**
  (นับ node ก่อน-หลังเทียบกัน) ยังไม่ `pass: true` หรือ `stats.skipped` ยังไม่ว่าง = ยังไม่เสร็จ
  โปรเจคไหนนับ `Case#N` ใหม่ทุกกลุ่ม (อย่าง DGL) ก็เปิด `numbersScopedPerGroup: true`
  ให้การเช็คเลขซ้ำทำงานเป็นรายกลุ่ม

## เรื่อง label กับการ renumber

- `strict` — label เป็น `Case#N` เพียวๆ → ใช้เครื่องมือ renumber อัตโนมัติได้ (NEXT ใช้แบบนี้)
- `loose` — เป็น `Case #N - ชื่อเคส` ใน node เดียว (DGL, CLICX) → renumber เองมือ
- `indexed` — เป็น `1.2 | ชื่อเคส` ไม่มีคำว่า Case เลย (PTP) → renumber เองมือ
  ซึ่ง skill จะเตือนเรื่องนี้ในรายงานทุกครั้ง จะได้ไม่มีใครไปกดเครื่องมือแล้วงง

## ความปลอดภัย

- ทุกอย่างถูกเขียน**ในกล่อง board เดียว** — อยากย้อนกลับก็ลบ board นั้นกับเส้น Connector Line ของมัน จบ
- จอต้นทางไม่โดนแตะเลย (ขั้นตอนไหนก็ไม่ clone ด้วยซ้ำ) และ verify พิสูจน์ให้ดูด้วยการนับ node
- ทุกก้อนโค้ดที่เขียนไฟล์มี guard เช็คชื่อไฟล์ (หรือ fileKey ถ้ารันผ่าน MCP ตัว official) ก่อน กันเขียนผิดไฟล์เวลา Figma สลับแท็บ
- ตอนเช็ค UI Case เจอเคสแปลกปลอมจะแค่รายงาน **ไม่ลบของใครทิ้งเด็ดขาด**

## รัน self-check ของสคริปต์

```bash
node scripts/scan-cases.js      # เทส regex, ชื่อ board, เลขซ้ำ
node scripts/scaffold-kit.js    # เช็ค factory + stamp/guard ทั้งสอง runtime (mock)
node scripts/harvest-board.js   # เทสการจำชื่อ board + รูปแบบ label
node scripts/verify-board.js    # เทส logic ของ label + เลขซ้ำ + เส้นโยง + ขอบ section
node scripts/smoke-test.js      # เทสตัวเช็คความพร้อม (mock ทั้งสอง runtime)
```

## ข้อจำกัดที่รู้อยู่

`figma.createConnector` ใช้ในไฟล์ design ไม่ได้ (ได้เฉพาะ FigJam) — แต่ไม่ใช่ปัญหา
เพราะไฟล์ flow ส่วนใหญ่มีเส้น connector ของทีมอยู่แล้ว skill จะ **clone เส้นเดิมแล้วเปลี่ยนปลายทาง**
ได้เส้นจริงที่เกาะ node ตามปกติ ถ้า clone ไม่ได้ทั้งสอง runtime skill จะขอให้กด Cmd+D ที่เส้นไหนก็ได้ 1 ครั้ง
ไฟล์ไหนไม่มีเส้นให้ copy เลย skill จะขอให้ลากเองด้วย `Shift+C` 1 เส้น แล้วมันจัดปลายให้ — ไม่จบงานด้วยเส้น VECTOR ที่ไม่เกาะจอ

## Changelog

ย้ายไปอยู่ [CHANGELOG.md](CHANGELOG.md)
