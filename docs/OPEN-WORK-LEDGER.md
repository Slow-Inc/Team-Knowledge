# Open Work Ledger — แหล่งความจริงเดียวที่รวมไว้ (2026-12-10)

> อ่านไฟล์นี้ตอนเริ่ม session ก่อนแตะ repository · มันตอบคำถามเดียว:
> **อะไรยังเปิดอยู่ตรงนี้?** GitHub issue #1 เป็นแหล่งความจริงของงาน bootstrap ที่ติดตามอยู่ ·
> ledger นี้เป็น index สำหรับ discovery ที่เก็บของที่ไม่มี issue ครอบไว้ด้วย · งานไหนเสร็จแล้ว
> ให้อัปเดตทั้งแถวและ issue ของมัน · เจองานที่ยังไม่คุ้มจะเปิด issue ให้เพิ่มแถวไว้ อย่าให้มันหายไป
> ใน chat log
>
> ข้อเท็จจริงและการตัดสินใจถาวรอยู่ที่ memory vault `Obsidian-Team-Knowledge/` (เริ่มที่
> `Home.md`) · ไฟล์นี้เก็บงาน ไม่เก็บการตัดสินใจ

**สัญลักษณ์:** ✅ เสร็จแล้ว รอ merge · 🚧 กำลังทำ · 🟢 เริ่มได้เลยตอนนี้ · 🟡 ติด gate (ต้องมีคน,
credential หรือ layer อื่นก่อน) · 🔴 **UNTRACKED** (ไม่มี GitHub issue — เสี่ยงตกหล่นที่สุด)

**Tier:** Seed (`t4-project-bootstrap`) · กำลังติดตั้ง operating layer และยัง**ไม่มีโค้ด product** —
`apps/` กับ `packages/` ยังไม่เกิด; สิ่งที่บอกหน้าตา layout ที่จะได้มีอยู่ที่เดียวคือ
`MASTER_PLAN_V1.0.md` §15

---

## Track 1 — Bootstrap (PR นี้)

| รายการ | สถานะ | Gate | งานถัดไป |
|---|---|---|---|
| **#1 `chore(bootstrap): install T4 operating layer and OpenCode reviewer`** — hooks `.claude/`, guards `.githooks/`, check `docs` ใน CI, OpenCode bundle, memory layer ชุดนี้ (`docs/OPEN-WORK-LEDGER.md`, `DONE.md`, `Obsidian-Team-Knowledge/`), `docs/agents/**`, `docs/adr/`, `CLAUDE.md` | 🚧 | owner **lead** · branch `chore/1-t4-bootstrap-opencode` · ทุก layer ลงขนานกันใน PR เดียว | ทำ layer ที่เหลือให้ครบ, เปิด PR, ทำให้ check `docs` เขียวและถูกตั้งเป็น required บน `main`, แล้วพลิกแถวนี้เป็น ✅ พร้อมบันทึก ship ไว้ใน `DONE.md` |

## Track 2 — CI และ integration ภายนอก

| รายการ | สถานะ | Gate | งานถัดไป |
|---|---|---|---|
| **Code CI checks** — check ที่ required วันนี้คือ `docs` (markdownlint-cli2 ผ่าน `bun run docs:lint`, config `.markdownlint-cli2.jsonc`) และ `guards` (`check-issue-ref` + `check-gate-ledger`); พอมีโค้ดแล้วเปลี่ยนเป็น job `lint` / `typecheck` / `test` / `build` ของจริง | 🟢 | เริ่มเมื่อโค้ดแรกใน `apps/` หรือ `packages/` ลง; pattern: `xeno-skills` → `t4-project-bootstrap` → `references/ci-cd-layer.md` | เมื่อมี package แรก: เพิ่ม job สี่ตัวใน `.github/workflows/t4-verify.yml`, อัปเดต required checks บน `main`, แล้วให้ `.claude/t4.json` → `verify` ชี้คำสั่งเร็วฝั่ง local ตัวเดียวกัน |
| **#2 ขั้นตอนภายนอกของ OpenCode** — (1) ติดตั้ง OpenCode GitHub App บน `Slow-Inc/Team-Knowledge` (`https://github.com/apps/opencode-agent`, *Only select repositories*); (2) สร้าง OpenCode Console service account สองตัว — `Team-Knowledge PR Review` (Runs from **Pull requests**) และ `Team-Knowledge Automation` (Runs from branch `main`) — Console ผูกแต่ละตัวกับ id ของ repository นี้ (`1490569026`); (3) เก็บ client ID ของทั้งสองไว้เป็น repository variable `OPENCODE_PR_CLIENT_ID` และ `OPENCODE_AUTOMATION_CLIENT_ID`; (4) พิสูจน์ว่า `opencode-agent[bot]` โพสต์ review ที่ head SHA ของ PR จริง; (5) พลิก `"requireOpenCodeReview": true` ใน `.claude/t4.json` | 🟡 | **ติดที่ browser session ของ developer** — การติดตั้ง App และ Console service account ต้องมี owner ที่ sign in อยู่ และไม่มีคำสั่ง `gh` ตัวไหนทำแทนได้ · ณ 2026-12-10 `gh variable list` ว่างเปล่า | ตัวติดตามคือ **#2** · พา owner เดินตาม `docs/agents/opencode-setup.md` (มาใน PR นี้), ยืนยันของแต่ละชิ้น (App grant, account สองตัว, variable สองตัว), แล้วรอ review จริงที่ head SHA ก่อนพลิกสวิตช์ — ห้ามพลิกก่อน และห้ามปลอม review |
| **Ruleset ของ `main`** — บังคับ pull request, บังคับ check `docs` และ `guards`, บล็อก force-push และการลบ branch | 🟡 | สร้างหลัง workflow มีอยู่และเคยรันเขียวหนึ่งครั้งเท่านั้น; `gh api repos/Slow-Inc/Team-Knowledge/rulesets` คืน `[]` เมื่อ 2026-12-10 | สร้าง ruleset, ยืนยันด้วย `gh api repos/Slow-Inc/Team-Knowledge/rulesets`, แล้วทดสอบว่า push ตรงเข้า `main` ถูกปฏิเสธ |

## Track 3 — Governance และ product

| รายการ | สถานะ | Gate | งานถัดไป |
|---|---|---|---|
| **Lazy governance docs** — `CONTEXT.md`, `PRODUCT.md`, `UBIQUITOUS_LANGUAGE.md` **ตั้งใจไม่ให้มี** ที่ tier Seed | 🟡 | สร้างเมื่อมีคำหรือการตัดสินใจที่ลงตัวจริง ไม่ใช่ก่อนหน้านั้น (ตาราง tier ของ `t4-project-bootstrap`) | พอมีคำที่ตกลงได้หรือ decision ที่ accept ครั้งแรก ค่อยเขียน doc ตอนนั้น ด้วยคำของโปรเจกต์นี้เอง (Discord Q&A, decision memory, API readiness, feature owner); อย่า scaffold ไฟล์ governance เปล่า ๆ ตอนนี้ |
| **Product implementation** — `apps/{web,api,discord-bot,worker,agent-runtime}` + `packages/{contracts,database,core,opencode-client,mcp-tools,integrations,knowledge-engine,ui,config}` ตาม `MASTER_PLAN_V1.0.md` §15 | 🟢 | ยังไม่เริ่ม; ลำดับถูกตรึงไว้โดย §16 — Phase 0 feasibility (gate G0) ก่อน, integration ที่เสี่ยงที่สุดก่อน | เริ่มที่ **P0-01**: ตรวจ contract ของ OpenCode server/SDK กับ version ที่ pin ไว้ แล้วรัน isolated session ที่มี timeout/cancel (`docs/VERSIONS.md`); อย่า scaffold ทั้ง tree — §15 เองก็บอกว่าอย่าสร้าง package เปล่าเพื่อให้ตรงกับมัน · ถ้า `MASTER_PLAN_V1.0.md` หายหรือถูกตัดใน working tree ให้ restore จาก `main` ก่อนวางแผน |

---

## แผนบริหารงาน

**Phase 0 — merge PR bootstrap.** ทุกอย่างรออยู่ข้างหลังมัน: session ใหม่ไม่มีกฎให้อ่านจนกว่า
`CLAUDE.md` และ `docs/agents/**` จะมีอยู่ และ merge ครั้งแรกต้องไม่ตั้งนิสัยการ merge โดยไม่มี
check จริง

**Phase 1 — browser session เดียวกับ owner สำหรับขั้นตอนภายนอกของ OpenCode.** ขั้นตอนพวกนี้เป็น
รายการเดียวในที่นี้ที่ agent ทำคนเดียวไม่จบ; รวมไว้ในรอบเดียว owner เสียเวลาแค่ไม่กี่นาที
และปลดล็อก review gate ให้ทุก PR ที่ตามมา

**Phase 2 — product implementation เริ่มที่ Phase 0 / P0-01 ของ `MASTER_PLAN_V1.0.md` §16**
ไม่ใช่ที่ tree ของ repository ใน §15 · check `docs` จะถูกอัปเกรดเป็น check โค้ดสี่ตัวจริงตอนที่
package แรกเกิด
