# Architecture

## Current state

Repository เป็น Markdown-first Obsidian vault ที่อยู่ร่วมกับ AI-DOS

## System context

- Clients: Obsidian และ AI coding agents
- Application/services: ไม่มี
- Data stores: Markdown/YAML/JSON ใน local Git repository
- External systems: แหล่งข้อมูลบนเว็บที่บันทึก provenance ไว้ใน raw source
- Authentication/authorization: สิทธิ์ local filesystem และสิทธิ์ของ source ภายนอก

## Components

| Component | Responsibility | Technology | Depends on |
|---|---|---|---|
| AI-DOS | Project context และ engineering workflow | Markdown | Git |
| Obsidian vault | Navigation, notes และ templates | Markdown/JSON | Obsidian |
| Raw sources | Source-of-truth แบบ immutable | Markdown/assets | Source provenance |
| Synthesized Wiki | ความรู้ที่เชื่อมโยงและปรับปรุงต่อเนื่อง | Markdown/YAML | Raw sources |
| Wiki schema | Governance และ maintenance workflow | Markdown | Vault owner |

## Repository layout

| Path | Responsibility |
|---|---|
| `.ai/` | Project memory และ workflow สำหรับ AI-assisted development |
| `AGENTS.md` | กติกาหลักและลำดับเอกสารที่ agent ต้องอ่าน |
| `.obsidian/` | Vault configuration; ไม่เก็บ `workspace.json` |
| `01 Inbox/`–`40 Archive/` | Personal knowledge and work management |
| `50 Wiki/raw/` | Immutable source records และ source assets |
| `50 Wiki/` | Synthesized pages, index, log และ schema |
| `90 Templates/` | Obsidian core templates |
| `99 Attachments/` | ไฟล์ทั่วไปที่ผู้ใช้จัดเก็บเอง |

## Data and request flow

Source → `50 Wiki/raw/` → ingest ตาม `SCHEMA.md` → Wiki pages → `index.md`
และ append-only `log.md` → query/lint → ปรับ Wiki โดยคง provenance

## Boundaries and invariants

- ห้ามเปลี่ยน architecture ที่บันทึกไว้โดยไม่มี decision record และการอนุมัติ
- dependency ต้องไหลตามทิศทางที่ระบุในเอกสารนี้เมื่อมีการกำหนด
- การเปลี่ยน contract ระหว่าง component ต้องอัปเดต `API.md` หรือ `DATABASE.md`
- raw source ที่ ingest แล้วห้ามแก้ไข; หาก source เปลี่ยนให้สร้าง revision ใหม่
- ห้ามสร้างหรือคัดลอก `.obsidian/workspace.json`

## Quality attributes

- Reliability: Git history, immutable source policy และ verification
- Security: local-first, no secrets, no unauthorized community plugins
- Performance: `index.md` สำหรับระดับหลายร้อยหน้า; ประเมิน search tool เมื่อโตขึ้น
- Scalability: แยก raw/wiki/schema และใช้ taxonomy
- Observability: `50 Wiki/log.md`, Wiki lint และ Git diff
