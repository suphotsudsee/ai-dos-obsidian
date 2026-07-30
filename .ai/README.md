# AI Project Memory

ไดเรกทอรีนี้คือความจำถาวรของโปรเจกต์สำหรับมนุษย์และ AI agent ทุกตัว ข้อมูลต้องสั้น ตรวจสอบย้อนกลับได้ และตรงกับสถานะปัจจุบันของ repository

## เอกสาร

| ไฟล์ | หน้าที่ |
|---|---|
| `PROJECT.md` | เป้าหมาย ขอบเขต ผู้ใช้ และข้อจำกัดของโปรเจกต์ |
| `ARCHITECTURE.md` | โครงสร้างระบบ ส่วนประกอบ และ dependency |
| `CODING_RULES.md` | คำสั่ง build/test และมาตรฐานโค้ด |
| `API.md` | API contracts และ integrations |
| `DATABASE.md` | schema, migrations และกฎข้อมูล |
| `TODO.md` | งานที่ยืนยันแล้วและลำดับความสำคัญ |
| `DECISIONS.md` | Architecture Decision Records แบบย่อ |
| `CHANGELOG.md` | การเปลี่ยนแปลงที่เสร็จและตรวจสอบแล้ว |
| `BUGS.md` | bug, root cause, fix และ regression coverage |
| `WORKFLOW.md` | กระบวนการก่อน ระหว่าง และหลังแก้โค้ด |
| `HANDOFF.md` | สถานะล่าสุดสำหรับเริ่ม session ใหม่ |

## กติกาการดูแล

- เขียนข้อเท็จจริง ไม่เขียนสิ่งที่คาดเดา; ใช้ `TBD` เมื่อยังไม่ทราบ
- ใส่วันที่รูปแบบ `YYYY-MM-DD`
- อ้าง path, command, issue หรือ commit เมื่อมี
- แก้ข้อมูลเดิมเมื่อสถานะเปลี่ยน และหลีกเลี่ยงการเก็บข้อมูลซ้ำหลายไฟล์
- `HANDOFF.md` ต้องสะท้อนงานปัจจุบัน ไม่ใช่ประวัติถาวร
- `CHANGELOG.md` และ `BUGS.md` เก็บเฉพาะงานที่ตรวจสอบแล้ว
