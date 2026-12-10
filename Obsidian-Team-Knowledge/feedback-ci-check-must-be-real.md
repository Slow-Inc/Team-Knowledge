---
name: feedback-ci-check-must-be-real
description: CI check ที่ required ต้องรันอะไรจริง — `docs` (markdownlint) ตอนนี้, lint/typecheck/test/build เมื่อโค้ดลง, ห้ามเป็น job ว่างสี่ตัว
type: feedback
---

status check ที่ required บน `main` วันนี้มีตัวเดียวคือ **`docs`**: `markdownlint-cli2` ครอบ `**/*.md`
(config `.markdownlint-cli2.jsonc`, script `bun run docs:lint` ซึ่งเป็น `.claude/t4.json` →
`verify` ด้วย) · repo ที่มีแต่ doc ไม่มี `lint`, `typecheck`, `test` หรือ `build` ให้รัน สี่ check
นั้นจึง**ไม่**ถูกติดตั้ง

**Why:** job ที่มีอยู่แต่รันอะไรไม่จริงคือ check เขียวที่พิสูจน์อะไรไม่ได้ และมันสอนให้ทุกคน merge
บนสัญญาณปลอม · pattern (`xeno-skills` → `t4-project-bootstrap` → `references/ci-cd-layer.md`)
คือเพิ่ม check โค้ดของจริงทันทีที่โค้ดชุดแรกมี ไม่ใช่ scaffold ไว้ก่อน

**How to apply:** เมื่อ `apps/` หรือ `packages/` มีโค้ดชุดแรก ให้เพิ่ม job `lint`, `typecheck`,
`test` และ `build` ใน `.github/workflows/t4-verify.yml`, ตั้งให้ required บน `main`, และคอยให้
คำสั่งเร็วฝั่ง local ใน `.claude/t4.json` → `verify` ตรงกับมัน · จนกว่าจะถึงตอนนั้น ห้ามพูดถึง CI ว่า
"ผ่าน lint/test" — ให้พูดว่า "check `docs` เขียว"

Related: [[project-bootstrap-tier]].
