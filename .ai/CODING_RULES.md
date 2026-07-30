# Coding Rules

## Source of truth

เมื่อมีโค้ดแล้ว ให้ยึด config และรูปแบบที่มีอยู่ในไฟล์ข้างเคียงเป็นหลัก เช่น formatter, linter, compiler และ test configuration ห้ามเปลี่ยน style ทั้ง repository เพื่อแก้งานเฉพาะจุด

## Commands

| Purpose | Command |
|---|---|
| Install dependencies | TBD |
| Development | TBD |
| Format check | TBD |
| Lint | TBD |
| Type check | TBD |
| Unit tests | TBD |
| Integration tests | TBD |
| Build | TBD |

สำหรับ vault นี้ไม่มี build step; verification ใช้ JSON parsing, wikilink lint,
UTF-8 validation และ `git diff --check`

## General rules

- แก้เฉพาะบรรทัดและไฟล์ที่จำเป็นต่อ acceptance criteria
- รักษา naming, indentation, quotes, spacing และ import order เดิม
- ห้ามเพิ่ม dependency หากทำได้ด้วยของที่มีอยู่; ถ้าจำเป็นต้องเพิ่ม ให้อธิบายเหตุผลและความเสี่ยง
- ห้ามเปลี่ยน public behavior โดยไม่บันทึก contract และ migration path
- เพิ่มหรือแก้ test สำหรับ behavior ที่เปลี่ยนเมื่อทำได้
- comment อธิบาย “เหตุผล” ไม่ใช่ทวนสิ่งที่โค้ดทำ
- ห้าม log secret หรือข้อมูลอ่อนไหว
- ปฏิบัติต่อ warning ใหม่เป็นสิ่งที่ต้องแก้ ไม่ปล่อยเพิ่มโดยไม่มีเหตุผล

## Thai text and encoding

- ใช้ UTF-8 โดยไม่แปลงข้อความไทยเป็น escape sequence โดยไม่จำเป็น
- รักษา Markdown และ JSON เป็น LF ตาม `.gitattributes` เพื่อให้ content hash คงที่
- ห้ามแก้ข้อความภาษาไทยนอกขอบเขตงาน
- ก่อนส่งมอบ ให้ตรวจ diff ว่าไม่มี mojibake เช่น `เธ`, `เน€`, `à¸`

## Definition of done

- acceptance criteria ครบ
- diff มีขอบเขตเล็กและไม่มี unrelated changes
- test/lint/typecheck/build ที่เกี่ยวข้องผ่าน หรือระบุข้อจำกัดพร้อมหลักฐาน
- ไม่มี secret หรือ generated artifact ที่ไม่ควรถูก commit
- เอกสาร `.ai/` ที่ได้รับผลกระทบได้รับการอัปเดต
