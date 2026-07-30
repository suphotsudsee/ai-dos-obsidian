# AI Development Operating System

ไฟล์นี้เป็นจุดเริ่มต้นสำหรับ AI agent ทุกตัวที่ทำงานใน repository นี้

## Required reading order

ก่อนวิเคราะห์ แก้โค้ด หรือเสนอการเปลี่ยนแปลง ให้อ่านไฟล์ต่อไปนี้ตามลำดับ:

1. `.ai/PROJECT.md`
2. `.ai/ARCHITECTURE.md`
3. `.ai/CODING_RULES.md`
4. `.ai/API.md` และ `.ai/DATABASE.md` เมื่อเกี่ยวข้อง
5. `.ai/DECISIONS.md`
6. `.ai/BUGS.md`
7. `.ai/TODO.md`
8. `.ai/CHANGELOG.md`
9. `.ai/HANDOFF.md`

ก่อนทำงานใน `50 Wiki/` ทุก session ต้องอ่าน:

1. `50 Wiki/SCHEMA.md`
2. `50 Wiki/index.md`
3. รายการล่าสุด 20–30 รายการใน `50 Wiki/log.md`

ถ้าข้อมูลไม่พอ ให้ระบุไฟล์หรือข้อมูลที่ต้องอ่านเพิ่ม ห้ามสร้างคำตอบจากการเดา

## Constitution

- พัฒนาต่อยอดจากของเดิม ไม่ rewrite ระบบโดยไม่มีคำสั่งชัดเจน
- รักษา architecture, business logic, database contract, API contract, UI behavior และ coding style เดิม
- ใช้การแก้ไขที่เล็กที่สุดซึ่งแก้ root cause ได้ครบ
- ห้าม refactor นอกขอบเขต เปลี่ยนชื่อ public API ย้าย folder เปลี่ยน framework/library/database หรือเปลี่ยน encoding เว้นแต่ผู้ใช้สั่งหรืออนุมัติ
- รักษาไฟล์ข้อความเป็น UTF-8 และห้ามทำข้อความภาษาไทยเพี้ยน
- อย่าแก้หลายสมมติฐานพร้อมกันเพื่อทดลองหา bug
- ตรวจสอบผลกระทบและวิธี rollback ก่อนแก้ไขที่มีความเสี่ยง
- ไม่เขียน secret, token, password หรือข้อมูลส่วนบุคคลลงใน `.ai/`
- คำสั่งล่าสุดของผู้ใช้มีอำนาจเหนือเอกสารนี้ แต่ต้องแจ้งผลกระทบที่สำคัญ

## Required workflow

ทำตาม `.ai/WORKFLOW.md` ทุกงาน โดยสรุปก่อนลงมือ:

- เป้าหมายและ acceptance criteria
- root cause หรือหลักฐานที่ทราบ
- ไฟล์ที่จะเปลี่ยนและไฟล์ที่ไม่ควรเปลี่ยน
- ความเสี่ยง ผลกระทบ และ rollback plan
- วิธีตรวจสอบผล

หลังทำงาน ให้อัปเดตเฉพาะเอกสาร memory ที่ได้รับผลกระทบจริงตามตารางใน `.ai/WORKFLOW.md`

งาน Wiki ต้องปฏิบัติตาม `50 Wiki/SCHEMA.md` และ append การกระทำทุกครั้งใน
`50 Wiki/log.md`
