---
name: project-superpowers-model-invocable
description: superpowers ติดตั้งใน harness ท้องถิ่น และ skill ของ Matt Pocock สามตัวเรียกได้โดย model ที่นี่ — สถานะนี้ไม่ติดไปกับ repository
type: project
---

บนเครื่องนี้ skill **superpowers** ติดตั้งอยู่ใน directory skill ของ harness
(`%USERPROFILE%\.agents\skills`) และ `to-prd`, `to-issues` กับ `setup-matt-pocock-skills` เป็น
**model-invocable** ในเครื่อง — frontmatter ของมันไม่มี flag `disable-model-invocation` agent จึง
เรียกได้เองโดย developer ไม่ต้องสั่งด้วยมือ · นี่คือสิ่งที่เคยบล็อก T4 pipeline: `t4-dev-workflow`
ส่งงานวางแผนต่อไปให้ `to-prd` และ `to-issues`

**Why:** นี่คือสถานะของเครื่อง ไม่ใช่สถานะของ repository · ไม่มีอะไรใน repo นี้บันทึกมันไว้ เครื่อง
อื่นหรือ harness ใหม่จึงทำงานต่างไปได้ และ agent ที่คิดว่า skill พวกนี้เรียกได้จะค้างตอนที่ skill
ที่มันต้องการไม่มีอยู่

**How to apply:** บนเครื่องนี้ เรียก `to-prd` / `to-issues` / `setup-matt-pocock-skills` ตรง ๆ
เมื่อ T4 workflow ต้องใช้ · บนเครื่องอื่นให้เช็คก่อน (ด้วย `skill` tool หรือดู directory ของ skill)
แล้วขอให้ developer ติดตั้งหรือเปิดให้ แทนที่จะคิดของเทียมขึ้นมาใช้เอง

Related: [[project-bootstrap-tier]].
