# ADR NNNN — หัวข้อการตัดสินใจแบบสั้น

> **Skeleton, not a record.** ให้ copy ไฟล์นี้ไปเป็น `docs/adr/NNNN-kebab-title.md`, ตั้งเลขกับหัวข้อ,
> แล้วแทนทุกบรรทัด guidance ที่เป็นตัวเอียงข้างล่างด้วยเนื้อหาจริงของ repository นี้ · ลบบรรทัด
> guidance แต่ละบรรทัดตอนที่เติมมัน · ADR ที่ยังมีบรรทัด guidance ค้างอยู่ยังไม่พร้อม merge และ ADR
> ที่ merge แล้วต้องเล่า decision ที่มีผลบังคับใช้จริง
>
> Conventions — ชื่อไฟล์, การนับเลข, ค่า status, และอะไรควรอยู่ในแต่ละ section — อยู่ใน
> [`README.md`](README.md)

- **Status:** Accepted (decision date) — implemented
- **Area:** Backend / Frontend / Infra / Data / Process
- **Related:** link ไปยัง ADR ที่เกี่ยว, issue ที่ติดตามงาน, และ code seam ที่งานนี้ปิด

## Context (บริบท)

*แรงที่เข้ามา: ปัญหาอะไรบังคับให้ต้องตัดสินใจ, ข้อจำกัดอะไรใช้อยู่, หลักฐานอะไรที่เห็น · ใช้
identifier จริงและตัวเลขจริง — ไม่ใช่การพูด decision ซ้ำอีกที*

## Decision (การตัดสินใจ)

*เลือกอะไร ระบุให้ชัด · อ้างจุดที่โค้ดบังคับใช้ (`path/to/file.ts:42`) หรือระหว่างที่ยังไม่มี
implementation ให้อ้าง issue หรือ section ของแผนที่ตรึงข้อจำกัดไว้ · ถ้ามีกลไกมากกว่าหนึ่ง ให้ใส่เลข
กำกับแต่ละกลไก*

## Alternatives considered (ทางเลือกที่พิจารณาแล้ว)

- *ชื่อทางเลือก.* Rejected — *แพ้เพราะอะไร*
- *ชื่อทางเลือก.* Rejected — *แพ้เพราะอะไร*

## Consequences (ผลที่ตามมา)

- **Positive:** *ได้อะไรจากสิ่งนี้*
- **Negative / limits:** *ราคาที่จ่าย, invariant ที่เปราะ, ส่วนที่ต้องดูแลด้วยมือ*
- **Follow-ups:** *test ที่ยังขาด, งานที่สิ่งนี้ปลดล็อก, เงื่อนไขที่จะทำให้ decision นี้ถูกเปิดใหม่*
