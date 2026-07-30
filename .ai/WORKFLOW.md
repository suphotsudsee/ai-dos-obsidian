# Development Workflow

## 1. Orient

1. อ่าน `AGENTS.md` และ project memory ตามลำดับ
2. ตรวจ `git status` และรักษาการเปลี่ยนแปลงเดิมของผู้ใช้
3. อ่านโค้ด config และ tests ที่เกี่ยวข้องก่อนเสนอ patch
4. แยกข้อเท็จจริง สมมติฐาน และข้อมูลที่ยังขาด

## 2. Define

ก่อนแก้ไข ให้ระบุ:

- เป้าหมายและ acceptance criteria
- current behavior และ expected behavior
- root cause พร้อมหลักฐาน; ถ้ายังไม่ทราบ ให้ทำ diagnosis ก่อน
- ไฟล์ที่จะเปลี่ยนและไฟล์ที่ไม่ควรเปลี่ยน
- impact, risk และ rollback plan
- คำสั่งหรือขั้นตอน verification

## 3. Change

- เลือก patch ที่เล็กที่สุดซึ่งแก้ root cause
- ทำทีละสมมติฐานและหลีกเลี่ยง unrelated refactor
- รักษา architecture, contracts, style และ UTF-8
- ตรวจ diff ระหว่างทำงาน โดยเฉพาะ generated files และข้อความภาษาไทย

## 4. Verify

ใช้ quality gates ที่มีในโปรเจกต์ตามลำดับที่เกี่ยวข้อง:

1. focused test หรือ reproduction เดิม
2. format/lint
3. type check
4. unit/integration tests
5. build
6. manual smoke test สำหรับ UI หรือ integration
7. `git diff --check` และตรวจ diff สุดท้าย

ถ้ารันขั้นตอนใดไม่ได้ ต้องรายงานว่าไม่ได้รัน เพราะอะไร และความเสี่ยงที่เหลือ

## 5. Record

| เมื่อเกิดเหตุการณ์ | อัปเดต |
|---|---|
| scope, owner, environment หรือเป้าหมายเปลี่ยน | `PROJECT.md` |
| component, dependency หรือ data flow เปลี่ยน | `ARCHITECTURE.md`, `DECISIONS.md` |
| command/style/quality gate เปลี่ยน | `CODING_RULES.md` |
| API contract เปลี่ยน | `API.md`, `DECISIONS.md` ถ้าเป็น breaking change |
| schema/invariant/migration เปลี่ยน | `DATABASE.md`, `DECISIONS.md` |
| งานเสร็จ | `TODO.md`, `CHANGELOG.md` |
| bug ได้รับการยืนยันหรือแก้แล้ว | `BUGS.md`, `CHANGELOG.md` |
| หยุดงานหรือส่งต่อ session | `HANDOFF.md` |

## 6. Report

คำตอบส่งมอบควรมี:

- Analysis/root cause
- Files changed และเหตุผล
- สิ่งที่เปลี่ยนโดยสรุป
- Verification ที่รันและผลลัพธ์
- ความเสี่ยงหรือข้อจำกัดที่ยังเหลือ
- rollback plan เมื่อการเปลี่ยนแปลงมีความเสี่ยง
