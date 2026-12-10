---
name: reference-opencode-setup
description: ขั้นตอนที่ owner เท่านั้นทำได้เพื่อต่อ OpenCode — ติดตั้ง App, สร้าง Console service account สองตัวผูกกับ repo นี้, ตั้ง repository variable สองตัว
type: reference
---

มีสามขั้นตอนที่อยู่นอก repository นี้ และต้องมี owner ที่ sign in อยู่ใน browser; ไม่มีคำสั่ง `gh`
ตัวไหนทำแทนได้:

1. **ติดตั้ง OpenCode GitHub App** — `https://github.com/apps/opencode-agent`, grant ให้ repository
   นี้ (*Only select repositories*) · App โพสต์ในนาม `opencode-agent[bot]` และ publisher ของมันเป็น
   คนกำหนด permission (รวมถึง `contents: write`) การเลือก repository จึงเป็นส่วนเดียวที่ installer
   ทำให้แคบลงได้
2. **สร้าง OpenCode Console service account สองตัว** — opencode.ai/console → Settings → Service
   accounts → Add → GitHub Actions: `Team-Knowledge PR Review` (Runs from **Pull requests**) และ
   `Team-Knowledge Automation` (Runs from branch `main`) · Console ผูกแต่ละ account กับ id ของ
   repository นี้ (`1490569026`)
3. **เก็บ client ID ของทั้งสองเป็น repository variable** — `OPENCODE_PR_CLIENT_ID` และ
   `OPENCODE_AUTOMATION_CLIENT_ID` · client ID `sk_…` เป็น credential id ไม่ใช่ secret แต่ต้องไม่
   ถูกใส่ในไฟล์ workflow: secret scanning อ่าน prefix นี้เป็น payment key

**Why two accounts:** event ของ PR ส่ง OIDC subject มาเป็น
`repo:Slow-Inc/Team-Knowledge:pull_request` ในขณะที่ `schedule`, `issue_comment`, `issues` และ
`workflow_dispatch` ส่ง `ref:refs/heads/main` มา · "Runs from" ของ account เดียวจับทั้งสองแบบไม่ได้
และถ้าไม่ตรง มันจะ sign in แล้วได้ token เปล่ากลับมา

**How to apply:** checklist เต็มคือ `docs/agents/opencode-setup.md` ที่มาใน PR bootstrap (#1);
สถานะงานที่เปิดอยู่คือ Track 2 ใน `docs/OPEN-WORK-LEDGER.md` · บันทึกว่าของอะไรมีอยู่จริง
(App grant แล้ว, account สองตัว, variable สองตัว — `gh variable list`) ก่อนใครจะบอกว่าสามารถเปิด
review gate ได้ · ถ้า check แดงด้วยสาเหตุ `config:` ให้ดู variable client-id ที่ว่าง, permission
`id-token: write` ที่ขาด, หรือ builder skill ที่ติดตั้งไม่สำเร็จ

Related: [[project-opencode-gate-rollout]].
