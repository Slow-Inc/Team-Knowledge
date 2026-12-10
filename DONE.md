# DONE — ship log ของ agent

> entry ใหม่สุดอยู่บนสุด · หนึ่ง `##` heading ที่มีวันที่ต่อหนึ่งหน่วยที่ ship แล้ว เพื่อให้ agent
> ใหม่กระโดดไปหาได้ · พอไฟล์นี้ยาวหลักร้อยบรรทัดหรือ bootstrap phase หนึ่งปิด ให้ย้าย entry เก่าไป
> `DONE-archive-<period>.md` แล้วเหลือบรรทัด redirect ไว้ที่นี่ · entry คือหลักฐาน ไม่ใช่แผน:
> เขียนตอนหลังการเปลี่ยนแปลงเสร็จ พร้อมคำสั่งที่รันจริง

---

## T4 memory layer — open-work ledger, ship log และ memory vault (2026-12-10, `t4-agent-memory` + `t4-bro`, branch `chore/1-t4-bootstrap-opencode`, issue #1)

**Goal:** ให้ repository นี้มีความจำถาวรที่ repo ซึ่ง agent เป็นคนทำงานหลักต้องมีตั้งแต่วันแรก
เพื่อให้ session ใหม่เริ่มมาโดยรู้ว่าอะไรเปิดอยู่, session ก่อนตัดสินใจอะไรไว้, และข้อเท็จจริงถาวร
อยู่ที่ไหน แทนที่จะต้องไล่หาข้อมูลเดิมใหม่จาก planning document สองไฟล์ · นี่คือ memory layer ของ PR
bootstrap (#1) ไม่ใช่การเปลี่ยนแปลงแยก · `CONTEXT.md`, `PRODUCT.md` และ
`UBIQUITOUS_LANGUAGE.md` ยังตั้งใจไม่ให้มีที่ tier Seed

**Shipped (9 ไฟล์):**

- `docs/OPEN-WORK-LEDGER.md` — index เดียวของงานที่เปิดอยู่: PR bootstrap นี้, code CI check ที่ยัง
  defer ไว้, ขั้นตอนภายนอกของ OpenCode ที่ต้องใช้ browser ของ owner, ruleset ของ `main`, lazy
  governance docs, และ product implementation ตาม `MASTER_PLAN_V1.0.md` §15
- `DONE.md` — ship log นี้ (entry ใหม่สุดอยู่บนสุด, archive ตาม period เมื่อมันโต)
- `Obsidian-Team-Knowledge/Home.md` — index Map-of-Content ของ vault พร้อมรูปแบบ note ที่ทุก
  memory note ทำตาม
- `Obsidian-Team-Knowledge/project-bootstrap-tier.md` — tier Seed: memory ลงตอนนี้, governance
  doc สร้างเมื่อมีคำหรือการตัดสินใจที่ลงตัว
- `Obsidian-Team-Knowledge/feedback-ci-check-must-be-real.md` — check ที่ required ต้องรันอะไรจริง:
  `docs` วันนี้, `lint`/`typecheck`/`test`/`build` เมื่อโค้ดลง, ห้ามเป็น job ว่างสี่ตัว
- `Obsidian-Team-Knowledge/project-opencode-gate-rollout.md` — `requireOpenCodeReview: false`
  จนกว่า review ที่ head SHA จะพิสูจน์ setup ได้
- `Obsidian-Team-Knowledge/reference-opencode-setup.md` — ขั้นตอน App/Console ที่ owner เท่านั้น
  ทำได้, ทำไมต้องมี service account สองตัว, และ repository variable สองตัว
- `Obsidian-Team-Knowledge/reference-plan-map.md` — section ไหนของ `PoC.md` และ
  `MASTER_PLAN_V1.0.md` ตอบอะไร, และงานหนึ่งติด gate ไหน
- `Obsidian-Team-Knowledge/project-superpowers-model-invocable.md` — superpowers ติดตั้งใน
  harness ท้องถิ่น และ skill ของ Matt Pocock สามตัวเรียกได้โดย model ที่นี่; สถานะนั้นไม่ติดไปกับ
  repository

**Also changed outside the repository:** ชุด skill ของ harness บนเครื่องนี้ — ติดตั้ง superpowers skill
แล้ว และ `to-prd`, `to-issues`, `setup-matt-pocock-skills` ถูกทำให้ model เรียกได้ในเครื่อง (ไม่มี
`disable-model-invocation` ใน frontmatter) เพื่อไม่ให้ T4 planning pipeline ติดที่ developer ต้อง
เรียกเองด้วยมือ · บันทึกไว้ที่ `Obsidian-Team-Knowledge/project-superpowers-model-invocable.md` และสรุปสั้น ๆ ใน `CLAUDE.md` §ตัดสินใจไว้แล้ว

**Validation:** เก้าไฟล์นี้ผ่าน `markdownlint-cli2` ตาม config ของ repository
(`bunx markdownlint-cli2 --no-globs` บนไฟล์ชุดนี้: 0 errors); สแกนหา placeholder marker ในไฟล์
ชุดนี้แล้วได้ผลว่าง · ณ ตอนที่เขียน `bun run docs:lint` ทั้ง repository แดงอยู่ที่
`.github/opencode/skills/**` เท่านั้น (OpenCode bundle ที่ต้อง byte-identical); layer OpenCode
แก้ด้วยการตัด directory ที่ vendored นั้นออกจาก glob ของ lint ใน `.markdownlint-cli2.jsonc`
เพราะถ้า reformat มันจะพังการเทียบ byte กับ `xeno-skills` · มี bare URL ใน `docs/agents/opencode-setup.md` ถูกแก้ตอน review · ผลลัพธ์สุดท้ายของทั้ง repo ตอนเปิด PR: `bun run docs:lint` → lint 22 ไฟล์ 0 error · ไม่มีโค้ด product ให้ test

**Next:** ขั้นตอนภายนอกของ OpenCode ใน Track 2 ของ ledger เป็น follow-up เดียวของ memory layer;
ต้องใช้ browser ของ owner ก่อนจะพลิก `"requireOpenCodeReview"` เป็น `true` ได้
