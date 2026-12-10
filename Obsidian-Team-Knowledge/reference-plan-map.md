---
name: reference-plan-map
description: part ไหนของ docs/PoC.md และ docs/MASTER_PLAN_V1.0.md ตอบอะไร — scope, architecture, repo layout, phase, gate
type: reference
---

สองเอกสารนี้เป็นตัวกำหนด product · มันคือแหล่งความจริง; note นี้เป็นแค่แผนที่ไปยังมัน

- `docs/PoC.md` — problem statement ต้นฉบับ (การค้นหาข้อมูล และความรู้ที่หายไปพร้อมคนที่ถือมันอยู่) และ
  scope สองส่วน: **Discord bot** (Q&A บน GitHub PR/issue, passive meeting recorder และ minutes,
  decision memory และเหตุผลย้อนหลัง, การจัดนัดจาก Google Calendar) และ **web dashboard** (ความ
  คืบหน้าของโปรเจกต์และ feature, ownership, API readiness, PR และ issue สด, การจัดการทีม) · อ่าน
  §1–4; เขียนเป็นภาษาไทย
- `docs/MASTER_PLAN_V1.0.md` — implementation baseline · §2 requirement FR-01…FR-13 และ non-goals;
  §4 architecture (NestJS API เป็น authority, OpenCode runtime แยกอยู่หลัง MCP gateway,
  Supabase/PostgreSQL + pgvector, Redis/BullMQ); §5 stack และ version policy; §6 การออกแบบ OpenCode
  agent และ MCP tool catalogue; §8 knowledge และ decision memory; §9 data model; §10 API และ event
  contract; §15 tree ของ `apps/` + `packages/` ที่เสนอไว้; §16 roadmap แบบเป็น phase P0-01…P8-06
  พร้อม gate G0–G8; §20 decision register (DEC-001…DEC-014) และ decision ที่ยังเปิด; §21 คำสั่ง
  สำหรับ agent ที่ทำ implementation

**Why:** แผนยาว 860 บรรทัดและอ่านไล่ทั้งไฟล์เปลือง context; gate ที่งานหนึ่งติดอยู่คือทางที่เร็วที่สุด
ที่จะรู้ว่ามันเริ่มได้หรือยัง

**How to apply:** เริ่มงานที่ §16 Phase 0 / P0-01 เว้นแต่ gate ของมันผ่านแล้ว · แผนระบุ stack,
schema และ threshold ทั้งชุดของตัวเองว่าเป็น *ข้อเสนอ* ที่ต้องยืนยันด้วยหลักฐานจาก Phase 0 — อย่าถือ
§5 หรือ §9 ว่าลงตัวแล้ว · ถ้า `docs/MASTER_PLAN_V1.0.md` หายหรือถูกตัดใน working tree ให้ restore จาก
`main` ก่อนวางแผน แทนที่จะทำงานจากความจำของมัน

Related: [[project-bootstrap-tier]].
