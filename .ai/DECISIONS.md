# Decisions

บันทึกเฉพาะการตัดสินใจที่มีผลระยะยาวต่อ architecture, contract, dependency, security หรือ workflow

## ADR-0001: Use repository-local AI project memory

- Date: 2026-07-30
- Status: Accepted
- Context: Repository ยังไม่มีระบบความจำถาวรสำหรับส่งต่อบริบทระหว่าง AI agent และ session
- Decision: ใช้ `AGENTS.md` เป็น entry point และ `.ai/` เป็นแหล่งข้อมูลโครงการที่ version control ได้
- Consequences:
  - agent ใหม่สามารถอ่านสถานะและข้อจำกัดจาก repository ได้
  - ผู้พัฒนาต้องอัปเดตเอกสารที่เกี่ยวข้องเมื่อ contract หรือสถานะเปลี่ยน
  - ห้ามเก็บ secret หรือข้อมูลอ่อนไหวใน project memory
- Supersedes: None

---

## Decision template

## ADR-0002: Combine AI-DOS with an Obsidian LLM Wiki vault

- Date: 2026-07-30
- Status: Accepted
- Context: ต้องการใช้ project memory และ knowledge base ในทุก project โดยให้ AI
  ทำงานต่อเนื่องจากข้อมูลบน disk
- Options considered: แยก vault ออกจาก project; ใช้ RAG อย่างเดียว; เก็บ vault
  และ AI-DOS ใน repository เดียวกัน
- Decision: ใช้ repository เดียว โดยแยก `.ai/` สำหรับ engineering memory และ
  `50 Wiki/` สำหรับ domain knowledge; raw sources เป็น immutable
- Consequences: เปิดดูด้วย Obsidian และติดตามด้วย Git ได้ แต่ต้องรักษา schema,
  index และ log ทุกครั้งที่แก้ Wiki
- Rollback/migration: ย้ายโฟลเดอร์ Obsidian ออกจาก repository โดยคง `.ai/`
- Supersedes: None

---

### ADR-NNNN: Title

- Date: YYYY-MM-DD
- Status: Proposed | Accepted | Superseded | Rejected
- Context:
- Options considered:
- Decision:
- Consequences:
- Rollback/migration:
- Supersedes:
