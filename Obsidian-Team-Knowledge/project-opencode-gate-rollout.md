---
name: project-opencode-gate-rollout
description: OpenCode review gate ติดตั้งมาแบบปิด และเปิดเฉพาะหลังมี review จาก opencode-agent[bot] ที่ head SHA ของ PR
type: project
---

`.claude/t4.json` มาพร้อม `"requireOpenCodeReview": false` · gate (`t4-opencode-gate`) บล็อก merge
ถ้า PR ไม่มี review จาก `opencode-agent[bot]` ที่ head SHA · เปิดสวิตช์ก่อนที่ workflow จะเคยออก
review สักครั้งจึงเท่ากับบล็อกทุก PR โดยไม่มีทางทำให้ผ่าน

**Why:** สวิตช์นี้เปิด/ปิดด้วยหลักฐาน ไม่ใช่ด้วยตารางเวลา · การเปิดสวิตช์ไม่ได้พิสูจน์
อะไรเกี่ยวกับ workflow; review จริงหนึ่งครั้งที่ head SHA พิสูจน์ทั้งการติดตั้ง App และ workflow ·
ขั้นตอนอยู่ใน `docs/agents/opencode-setup.md` และ Track 2 ของ `docs/OPEN-WORK-LEDGER.md`

**How to apply:** ห้ามพลิกสวิตช์เพื่อให้ CI ดูครบ · พลิกเมื่อมี review comment ที่ผู้เขียนคือ
`opencode-agent[bot]` และ `commit_id` เป็น head SHA ของ PR เท่านั้น — แล้วตั้ง
`"requireOpenCodeReview": true` ใน `.claude/t4.json` และยืนยันว่า PR ถัดไปถูกบล็อกเมื่อไม่มี
review · ขั้นตอนภายนอกต้องใช้ browser ของ owner (ติดตั้ง App, Console service account สองตัว,
repository variable สองตัว); agent ต้องไม่ไปสร้าง App หรือ account เองโดยไม่มีใครสั่ง

Related: [[reference-opencode-setup]], [[feedback-ci-check-must-be-real]].
