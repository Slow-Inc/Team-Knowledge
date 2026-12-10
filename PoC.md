# Proof of Concept (PoC): Agentic Team Knowledge Assistant

## 1. Problem Statement & Core Concept

ในทีมพัฒนาซอฟต์แวร์ เรามักเจอปัญหาหลัก 2 เรื่องที่ทำให้การทำงานสะดุดและเสียเวลาโดยเปล่าประโยชน์:

1. **เสียเวลากับ Information Lookup:** ต้องคอยประสานงานและรอคำตอบข้ามทีมในเรื่องสถานะงาน (เช่น "API เส้นนี้แก้หรือยัง", "ใช้งานได้หรือยัง", "เมื่อวานประชุมตกลงกันว่ายังไง", "ใครรับผิดชอบฟีเจอร์นี้")
2. **บริบทและองค์ความรู้หายไปกับตัวบุคคล (Knowledge Loss & Bus Factor):** เมื่อเวลาผ่านไป ทีมมักสงสัยว่า *ทำไม Function หรือ Feature นี้ที่ดูแย่หรือซับซ้อน ตอนนั้นถึงตัดสินใจทำออกมาแบบนี้* ซึ่งหาก Dev เจ้าของงานไม่สบาย ลางาน หรือลาออกไป ความรู้และเหตุผลเบื้องหลังจะหายไปด้วย ทำให้เกิดความเสี่ยงที่ Knowledge ตกหล่น และอาจทำให้ทีมเผลอแก้โค้ดจน **ตกหลุมเดิมที่เคยเจอมาแล้วในอดีต**

**เป้าหมายของโปรเจกต์:** สร้าง **Shared Knowledge กลางของทีม** ในรูปแบบ Agentic Assistant ที่เข้าไปเกาะอยู่กับ Workflow เดิมที่ทีมใช้อยู่แล้ว (**Discord, GitHub, Google Calendar, เอกสารประชุม**) แบบ **Zero-Friction** โดยไม่บังคับให้คนในทีมเปลี่ยนพฤติกรรมการทำงาน เพื่อ:

* ลดเวลาการถาม-ตอบเชิงสถานะ และให้ทีมนำเวลาไปโฟกัสกับการแก้ปัญหาจริง (**Problem Solving**) เช่น การไล่บัคหรือออกแบบระบบ
* เก็บรักษาบริบทและเหตุผลการตัดสินใจไว้เป็นความจำกลางของทีม ช่วยลดโอกาสที่ความรู้จะตกหล่นเมื่อ Dev ไม่อยู่หรือลาออก และป้องกันไม่ให้ทีมทำพลาดซ้ำรอยเดิม

---

## 2. System Scope & Key Features

ระบบแบ่งออกเป็น 2 ส่วนหลักที่แชร์ฐานข้อมูลและบริบทร่วมกัน:

### Part A: Discord Bot (Quick Action & Passive Memory)

ออกแบบให้ทำงานแบบ **Passive + Reactive** เพื่อไม่รบกวนจังหวะการทำงานของทีม

1. **Code, PR & Issues Q&A**
   * ตอบคำถามข้ามทีมเกี่ยวกับสถานะงานหรือ API Endpoint ได้ทันทีโดยไม่ต้องรอเจ้าของงานมาตอบ
   * ดึงข้อมูลจาก **GitHub (`main`, PRs, Issues)** ผ่าน GitHub API / GitHub Actions พร้อมระบุสถานะของงานให้ชัดเจน (เช่น อยู่ใน Draft PR, รอ Review, หรือ Merge แล้ว)
2. **Passive Meeting Recorder & Minutes**
   * บอทเข้าห้อง Discord Voice เพื่อบันทึกและถอดเสียงอย่างเดียว (**ไม่แทรกพูด**)
   * แยกตัวตนผู้พูดจากสัญญาณ Active Audio (`Discord User ID`)
   * ใช้ **เอกสารประกอบการประชุม** ที่ทีมใช้นำเสนออยู่แล้วมาจับคู่กับ Transcript เพื่อลดช่องโหว่ด้านบริบท
   * สร้างรายงานการประชุมอัตโนมัติหลังจบ และเก็บลง Database / RAG เพื่อให้คนที่ไม่เข้าประชุมมาถามย้อนหลังได้
3. **Reactive Brainstorm & Decision Memory**
   * ระหว่าง Brainstorm บอทจะเงียบและตอบกลับเฉพาะตอนที่มีคน **Tag `@bot`** เท่านั้น (ช่วยหาข้อมูล ขัดเกลาไอเดีย หรือเปรียบเทียบทางเลือก)
   * บันทึกสรุปมติ (Decision Memory) ลง RAG ว่าทีมเลือก Solution / Architecture แบบไหน เพราะอะไร มี Trade-off และข้อจำกัดอะไรบ้างในตอนนั้น
   * **Preserving Historical Rationale:** ช่วยตอบคำถามย้อนหลังได้ว่าทำไม Function หรือ Feature ที่ดูไม่สวยหรือดูแย่ถึงถูกเขียนออกมาในลักษณะนั้น ทำให้องค์ความรู้ไม่หายไปพร้อมกับตัว Dev (กรณีไม่สบายหรือลาออก) ลดโอกาสที่ Knowledge ตกหล่น และป้องกันไม่ให้ทีมกลับไปตกหลุมเดิมที่เคยแก้ผ่านมาแล้ว
4. **Smart Scheduling**
   * เมื่อต้องการคุยกับเพื่อนร่วมทีม, Senior หรือ Feature Owner สามารถให้บอทเช็กเวลาว่างจาก **Google Calendar (บัญชีทีม/องค์กร)** ของทั้งสองฝ่าย
   * เสนอช่วงเวลาที่ว่างตรงกัน และส่งแจ้งเตือนผ่าน Discord พร้อมเหตุผลที่ขอนัด เพื่อให้ผู้รับเลือก **ตอบรับ**, **คุยเพิ่ม**, หรือ **ปฏิเสธพร้อมระบุเหตุผล**

---

### Part B: Web Dashboard (Auto-Synced Big Picture)

หน้าจอแสดงภาพรวมโปรเจกต์แบบอัตโนมัติ (ดึงข้อมูลจาก GitHub และฐานข้อมูลบอทโดยไม่ต้องคอยอัปเดตมือ)

1. **Project & Feature Progress**
   * **Project Progress Bar (%):** แสดงความคืบหน้าภาพรวมทั้งโปรเจกต์
   * **Feature Status:** แสดงรายการ Feature ว่าตัวไหนเสร็จแล้ว กำลังทำ หรือยังไม่เริ่ม
   * **Feature Ownership:** ระบุชัดเจนว่าแต่ละ Feature ตามแผนมีใครเป็นผู้รับผิดชอบ (เชื่อมโยงกับ Discord ID และ Calendar)
2. **Individual Progress**
   * แสดง Progress Bar รายบุคคลว่าแต่ละคนทำงานในส่วนของตัวเองไปถึงไหนแล้ว
3. **API Readiness Tracker**
   * ตรวจสอบสถานะ API ตามแผนที่วางไว้ได้ว่า Endpoint ไหนพร้อมใช้งานแล้วบ้าง
4. **Live PRs & Issues**
   * แสดงรายการ Pull Requests และ Issues ที่กำลังเปิดอยู่แบบเรียลไทม์
5. **Team Management (สำหรับหัวหน้าทีม)**
   * จัดการสมาชิกในทีม, ผูก Repository, กำหนดแผน Feature / API ตั้งต้น และกำหนดผู้รับผิดชอบ

---

## 3. High-Level Architecture & Integrations

| Layer | Technology / Component | Role |
| :--- | :--- | :--- |
| **Interface (Chat/Voice)** | Discord Bot Library (Text + Voice Receive) | รับคำสั่ง `@bot`, ส่ง Interactive Notification, แยกเสียงตาม `User ID` |
| **Interface (Web)** | Web Frontend + Backend API | แสดง Dashboard ภาพรวมโปรเจกต์, Progress Bar, และระบบจัดการทีม |
| **AI & Knowledge** | STT Model + LLM + RAG (Vector DB) | ถอดเสียงประชุม, สรุปมติ/รายงาน, เก็บและค้นคืนความจำกลางพร้อม Metadata |
| **External Integrations** | GitHub API / GitHub Actions | ดึงข้อมูลโค้ด, PRs, Issues, Milestones และสถานะงาน |
| **Scheduling** | Google Calendar API | ตรวจสอบช่วงเวลาว่าง (Free/Busy) และสร้างนัดหมาย |

---

## 4. End-to-End Demo Flow (สำหรับพรีเซนต์ PoC)

1. **Meeting & Memory:** จำลองการประชุมใน Discord Voice พร้อมแนบเอกสารประกอบการประชุม → จบการประชุม บอทสรุปรายงานและมติ (Solution + Trade-offs + ข้อจำกัด) ลง RAG อัตโนมัติ
2. **Cross-Team Q&A & Rationale Lookup:** ผู้ใช้พิมพ์ `@bot` ในแชทถามสถานะ API เส้นหนึ่ง รวมถึงถามเหตุผลว่าทำไม Function/Feature นี้ถึงออกแบบไว้แบบนี้ → บอทตอบโดยดึงข้อมูลจาก GitHub PR/Issues + ความจำจากการประชุม พร้อมระบุชื่อ Feature Owner
3. **Smart Escalation:** ผู้ใช้สั่ง `@bot` ขอนัดคุยกับ Feature Owner เพื่อปรึกษาปัญหาจริง → บอทเช็ก Google Calendar หาเวลาว่างที่ตรงกัน และส่งแจ้งเตือนพร้อมเหตุผลให้เจ้าของงานกดตอบรับใน Discord
4. **Dashboard Overview:** เปิด Web Dashboard โชว์ภาพรวมความคืบหน้าทั้งโปรเจกต์ (%), สถานะราย Feature พร้อมชื่อผู้รับผิดชอบ, Progress Bar รายคน, สถานะ API ตามแผน และรายการ PR/Issues ที่เปิดอยู่
