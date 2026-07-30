# Changelog

บันทึกผลลัพธ์ที่ทำเสร็จและตรวจสอบแล้ว ไม่ใช้แทน Git history

## 2026-07-30

### Added

- เพิ่ม AI Development Operating System: `AGENTS.md` และ project memory ใน `.ai/`
- เพิ่ม workflow, quality gates, handoff และแม่แบบบันทึก decision/bug/change
- เพิ่ม Obsidian vault สำหรับงานและ LLM Wiki domain
- เพิ่ม core configuration, navigation notes, Wiki governance และ templates
- เพิ่ม `.gitattributes` เพื่อรักษา LF และ raw-source hash ข้ามระบบปฏิบัติการ
- เพิ่ม `README.md` ฉบับสมบูรณ์ ครอบคลุม setup, AI-DOS, Obsidian, LLM Wiki,
  verification, Git, safety และ troubleshooting

### Verification

- ตรวจสอบโครงสร้างไฟล์และลิงก์อ้างอิงภายใน
- ตรวจสอบไฟล์เป็น UTF-8 และไม่มี application code เดิมถูกเปลี่ยน
- ตรวจ JSON config, internal wikilinks และ raw-source hash
