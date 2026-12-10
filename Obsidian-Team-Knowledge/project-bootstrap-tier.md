---
name: project-bootstrap-tier
description: tier Seed — memory ลงตั้งแต่วันแรก; CONTEXT.md / PRODUCT.md / UBIQUITOUS_LANGUAGE.md สร้างแบบ lazy ไม่ใช่ตอนนี้
type: project
---

repository นี้อยู่ที่ tier **Seed** ของ T4 bootstrap (`t4-project-bootstrap`): operating layer
(hooks, guards, CI, OpenCode reviewer, memory, workflow docs, `CLAUDE.md`) ลงใน PR เดียว (#1),
product ยัง**ไม่มีโค้ด**, และ domain ยังไม่นิ่งพอจะเขียน governance document

**Why:** ที่ tier Seed ความจำถาวรคือสิ่งที่กันไม่ให้ bootstrap ถูกทำซ้ำใหม่ทุก session · ถ้าเขียน
`CONTEXT.md`, `PRODUCT.md` และ `UBIQUITOUS_LANGUAGE.md` ตอนนี้ มันจะเป็นสำเนาของ
`docs/MASTER_PLAN_V1.0.md` ที่ไม่มีหลักฐานรองรับคำศัพท์ — แผนเองก็ระบุ stack, schema, threshold และ
policy ของตัวเองว่าเป็นข้อเสนอที่ต้องยืนยันใน Phase 0

**How to apply:** อ่าน `docs/OPEN-WORK-LEDGER.md` และ vault นี้ตอนเริ่ม session; เขียน governance
doc เมื่อมีคำหรือการตัดสินใจจริงที่ลงตัวเท่านั้น และเขียนด้วยคำของโปรเจกต์นี้เอง (Discord Q&A,
PR และ issue state, decision memory, API readiness, feature owner) — ห้ามใช้คำศัพท์ของโปรเจกต์
ข้างเคียง · product คือ Agentic Team Knowledge Assistant ที่ Discord เป็นช่องทางหลัก มี web
dashboard และ OpenCode runtime ไม่ใช่ assistant ทั่วไป

Related: [[project-opencode-gate-rollout]], [[reference-plan-map]].
