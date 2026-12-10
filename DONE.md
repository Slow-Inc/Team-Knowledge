# DONE — ship log ของ agent

> entry ใหม่สุดอยู่บนสุด · หนึ่ง `##` heading ที่มีวันที่ต่อหนึ่งหน่วยที่ ship แล้ว เพื่อให้ agent
> ใหม่กระโดดไปหาได้ · พอไฟล์นี้ยาวหลักร้อยบรรทัดหรือ bootstrap phase หนึ่งปิด ให้ย้าย entry เก่าไป
> `DONE-archive-<period>.md` แล้วเหลือบรรทัด redirect ไว้ที่นี่ · entry คือหลักฐาน ไม่ใช่แผน:
> เขียนตอนหลังการเปลี่ยนแปลงเสร็จ พร้อมคำสั่งที่รันจริง

---

## PR #5 merge + Dependabot guards verification (2026-12-10, issue #2)

**Shipped (PR #5, squash merge `d6999e2`):** การบันทึกสถานะหลัง bootstrap merge, local patch ให้ reviewer รับ
`CONTRIBUTOR`, และ Dependabot exemption ใน job `guards` · review จาก `opencode-agent[bot]` ไล่จาก
1 blocker/18 major → 0 blocker/7 major → 0 blocker/9 major → **0 blocker/0 major** ที่ `7fad0ab`
(review thread 27 อัน reply + resolve ครบก่อน merge; branch protection บังคับ conversation resolution จริง)

**Dependabot verified:** หลัง merge สั่ง `@dependabot rebase` ที่ PR #4 → head `364dc73b` →
`docs` pass, `guards` pass (run `48451192590`) · exemption step ทำงานตามที่ออกแบบ และ `docs` ยังรันบน
Dependabot PR

**Known reliability gap:** reviewer อาจจบด้วย `OpenCode stalled` แล้วโพสต์ notice แทน review (เกิด 2 ครั้ง
ในรอบนี้; re-run ผ่าน) — ไม่บล็อก merge เพราะ `opencode-*` ไม่ใช่ required check

**Next:** พลิก `requireOpenCodeReview: true` ใน `.claude/t4.json` ใน PR ของมันเอง (ต้องมี review
0 blocker/0 major ที่ head ของ PR นั้น)

## OpenCode reviewer ทำงานจริงครั้งแรก + CI patches (2026-12-10, PR #5, issue #2)

**หลักฐาน:** `opencode-agent[bot]` โพสต์ review ที่ `86e81cc13e6178a008ef3ce46238ec6782c3f6fd`
(head SHA ของ PR #5 ในขณะที่ review) เมื่อ `2026-12-10T00:44:37Z` สถานะ `COMMENTED` ปิดท้าย
`Verdict: 1 blocker, 18 major` · job `review` สำเร็จ — run `48441582113` ·
ตรวจด้วย `gh api repos/Slow-Inc/Team-Knowledge/pulls/5/reviews` แล้ว

**ทำไมต้องมี local patch:** event `pull_request` ของ repo นี้รายงาน
`author_association: CONTRIBUTOR` ให้ owner (measure ด้วย debug job ชั่วคราว — run `48441288056`,
`cond2=false`) ทั้งที่ org membership เป็น admin · upstream workflow จึง skip job `review` ทุก PR
→ patch `.github/workflows/opencode-review.yml` ให้รับ `CONTRIBUTOR` เพิ่ม โดยยังบังคับ
same-repo PR และ non-draft/non-bot · นี่เป็นไฟล์เดียวใน bundle ที่ต่างจาก `xeno-skills`;
`setup-opencode.sh --force` จะทับ จึงต้อง upstream เปลี่ยนนี้ (แถวใน ledger Track 2)

**Dependabot:** `guards` เคยแดงบน Dependabot PR เพราะ PR ที่ bot สร้างฝั่ง server ไม่มี issue
reference และไม่มี `T4-Gates:` trailer · เปลี่ยนเป็น job รันเสมอและมี step exemption ที่เช็ค
`github.event.pull_request.user.login == 'dependabot[bot]'` เพื่อให้ required check รายงาน
**success จริง** ไม่ใช่ job ที่ถูก skip ซึ่งผลต่อ branch protection ต้องเดา

**ตรวจ:** review รอบนี้จับ 1 blocker + 18 major (ส่วนใหญ่คือ PR body อ้าง diff เป็น `*.md` อย่างเดียว
ทั้งที่แตะ workflow, คำอ้าง byte-identical ที่เก่าไปแล้ว, และ Area ของ ADR สองค่า) — แก้ทั้งหมดใน
PR #5 แล้ว; รอบ review ถัดไปคือหลักฐานว่า loop ปิด

**รอบสอง:** review ที่ `b20381d` (head หลังแก้ finding) ปิดท้าย `Verdict: 0 blocker, 7 major` — run `48442710493` attempt 2
(attempt 1 จบด้วย `OpenCode stalled (no progress for 4 min)` และโพสต์ notice แทน review; re-run ผ่าน)
· finding รอบสองเป็น state record ที่เก่าไปหลัง review แรกโพสต์จริง ซึ่งแก้ใน commit ถัดมา

**ทำไมไม่แก้ association ให้เป็น MEMBER:** `author_association` ของ event ยังรายงาน `CONTRIBUTOR` แม้ org membership
เป็น admin (debug run `48441288056`); ไม่มี setting ที่บังคับให้เป็น `OWNER`/`MEMBER` ได้จากฝั่ง repo
จึงต้องคง local patch ไว้จน upstream รับ

**Next:** หลัง merge ตรวจว่า Dependabot PR ได้ `guards` เขียว · upstream patch ไป `xeno-skills`

## T4 operating layer ขึ้น `main` แล้ว — hooks, guards, CI, memory และ OpenCode bundle (2026-12-10, `t4-project-bootstrap` + `xeno-skills@feat/440-bootstrap-opencode`, PR #3, issue #1)

**Goal:** ให้ repository นี้มี operating layer ของทีม T4 ครบตามระดับ Seed — กฎที่ session ใหม่
อ่านได้, ความจำถาวร, และ gate จริงระหว่างการเปลี่ยนแปลงกับ `main` — พร้อม OpenCode reviewer bundle
ที่คัดลอกมาจาก `xeno-skills` branch `feat/440-bootstrap-opencode` แบบตรงทุกไบต์

**Shipped (PR #3, squash merge `33a6968`):**

- `.claude/` — marker `t4.json`, hook script มาตรฐาน + `run-hook.cmd`, การลงทะเบียนใน `settings.json`;
  `verify` ตั้งเป็น `bun install --frozen-lockfile --silent && bun run docs:lint` เพราะ `t4-gate`
  รันมันใน worktree ที่เพิ่งสร้างและไม่มี `node_modules`
- `.githooks/` — `pre-push` + `check-issue-ref` / `check-tree-budget` / `check-gate-ledger`
- `.github/workflows/t4-verify.yml` — job `docs` (markdown lint) และ `guards` (issue ref + gate ledger)
- `.github/opencode/`, `.github/actions/opencode-run/`, `opencode-*.yml` 5 ไฟล์, reviewer skill 8 ตัว
  — 21/21 ไฟล์ SHA-256 ตรงกับ bundle ต้นทาง; `requireOpenCodeReview: false`
- memory layer (`docs/OPEN-WORK-LEDGER.md`, `DONE.md` นี้, `Obsidian-Team-Knowledge/`), tracker docs
  `docs/agents/**`, `docs/adr/`, `CLAUDE.md`, `README.md` + `README.en.md`

**Validation (คำสั่งที่รันจริงใน session เดียวกัน):**

- `bun run verify` → lint 22 ไฟล์ **0 error**
- รัน `verify` ใน `git worktree add --detach` ของ HEAD (จำลองสิ่งที่ `t4-gate` ทำ) → **exit 0**
- `sh .githooks/check-issue-ref`, `check-gate-ledger`, `check-tree-budget` → **exit 0 ทั้งสาม**;
  `check-gate-ledger` ถูกพิสูจน์ว่าตก (exit 1) ก่อนมี `T4-Gates:` trailer
- CI บน PR #3: `docs` **pass**, `guards` **pass**
- required checks: ruleset `T4 main gate` (`id 29153481`) + classic branch protection
  (contexts `["docs","guards"]`, strict, force-push/deletion ปิด) — บันทึกเหตุผลใน
  `docs/adr/0001-required-checks-mechanism.md`
- secret scan และ placeholder scan: ไม่พบ; config JSON/YAML 12 ไฟล์ parse ผ่านทั้งหมด

**Next:** review แรกจาก OpenCode (entry ถัดไป) แล้วจึงพลิก `requireOpenCodeReview`

## OpenCode external setup คืบหน้า — Console service accounts และ repo variables (2026-12-10, issue #2)

**Goal:** ทำให้ OpenCode reviewer โพสต์ review ได้จริงและเปิด merge gate ได้

**ทำแล้ว (ผ่าน browser ของ owner, ด้วยคำสั่งของ owner):**

- OpenCode Console service account 2 ตัว: `Team-Knowledge PR Review` (Runs from **Pull requests**)
  และ `Team-Knowledge Automation` (Runs from branch `main`) — ทั้งคู่ผูกกับ repo id `1490569026`
  และ permission **Models · Request**
- repo variable 2 ตัว: `OPENCODE_PR_CLIENT_ID`, `OPENCODE_AUTOMATION_CLIENT_ID`
  (ค่าเป็น credential ID `sk_…` ไม่ใช่ secret และไม่ถูกเขียนลง repo)
- หลักฐาน: `gh variable list --repo Slow-Inc/Team-Knowledge` แสดงทั้งสองตัวพร้อม timestamp

**สถานะ ณ ตอนเขียน entry นี้:** ยังไม่มี review; ต่อมา entry ถัดไปขึ้นไปบันทึกว่า review โพสต์แล้วสองรอบ
(`86e81cc` = 1 blocker/18 major, `b20381d` = 0 blocker/7 major) · `requireOpenCodeReview` ยังเป็น `false`

**Next:** เปิด PR ถัดไปแล้วรอ review; ถ้า `opencode-review` ยัง start ไม่ได้ ให้ owner ผ่าน sudo
แล้วเลือก repo นี้ใน *Only select repositories* ตาม `docs/agents/opencode-setup.md`

## T4 memory layer — open-work ledger, ship log และ memory vault (2026-12-10, `t4-agent-memory` + `t4-bro`, branch `chore/1-t4-bootstrap-opencode`, issue #1)

**Goal:** ให้ repository นี้มีความจำถาวรที่ repo ซึ่ง agent เป็นคนทำงานหลักต้องมีตั้งแต่วันแรก
เพื่อให้ session ใหม่เริ่มมาโดยรู้ว่าอะไรเปิดอยู่, session ก่อนตัดสินใจอะไรไว้, และข้อเท็จจริงถาวร
อยู่ที่ไหน แทนที่จะต้องไล่หาข้อมูลเดิมใหม่จาก planning document สองไฟล์ · นี่คือ memory layer ของ PR
bootstrap (#1) ไม่ใช่การเปลี่ยนแปลงแยก · `CONTEXT.md`, `PRODUCT.md` และ
`UBIQUITOUS_LANGUAGE.md` ยังตั้งใจไม่ให้มีที่ tier Seed

**Shipped (9 ไฟล์):**

- `docs/OPEN-WORK-LEDGER.md` — index เดียวของงานที่เปิดอยู่: PR bootstrap นี้, code CI check ที่ยัง
  defer ไว้, ขั้นตอนภายนอกของ OpenCode ที่ต้องใช้ browser ของ owner, ruleset ของ `main`, lazy
  governance docs, และ product implementation ตาม `docs/MASTER_PLAN_V1.0.md` §15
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
- `Obsidian-Team-Knowledge/reference-plan-map.md` — section ไหนของ `docs/PoC.md` และ
  `docs/MASTER_PLAN_V1.0.md` ตอบอะไร, และงานหนึ่งติด gate ไหน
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
