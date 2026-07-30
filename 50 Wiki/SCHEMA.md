---
title: Wiki Schema
created: 2026-07-30
updated: 2026-07-30
type: schema
tags:
  - wiki
  - governance
---

# Wiki Schema

## Domain

ฐานความรู้นี้ศึกษาการสร้าง **LLM Wiki**: ระบบความรู้แบบ persistent และ compounding
ที่ให้ LLM สังเคราะห์ Markdown wiki จาก raw sources โดยคง provenance,
cross-references และข้อขัดแย้งไว้ แนวคิดตั้งต้นมาจาก [[Karpathy LLM Wiki Source]]

## Three layers

1. `50 Wiki/raw/` — source records และ assets ที่ immutable หลัง ingest
2. `50 Wiki/` — synthesized pages ที่ LLM สร้างและดูแล
3. `50 Wiki/SCHEMA.md` — governance สำหรับโครงสร้างและ workflow

## Session startup

ก่อนทำงานกับ Wiki ทุก session:

1. อ่านไฟล์นี้ทั้งหมด
2. อ่าน [[index]]
3. อ่านรายการล่าสุด 20–30 รายการใน [[log]]
4. ตรวจ `git status` และห้ามเขียนทับการเปลี่ยนแปลงเดิมของผู้ใช้

## Conventions

- ใช้ Markdown, YAML frontmatter และ Obsidian wikilink syntax
- internal links ใช้ wikilinks; external sources ใช้ URL ปกติ
- ชื่อไฟล์ Wiki ใช้ชื่อหัวข้อที่มนุษย์อ่านได้และไม่ใส่วันที่ เว้นแต่เป็น event/revision
- ใช้ภาษาไทยกระชับและคงศัพท์เทคนิคเป็นภาษาอังกฤษ
- ห้ามเก็บ secret, credential หรือข้อมูลส่วนบุคคลที่ไม่จำเป็น
- `index.md`, `log.md` และ `SCHEMA.md` เป็น operational pages และยกเว้น Wiki-page
  frontmatter บาง field ได้ตามหน้าที่

## Raw-source frontmatter

ทุก source record ต้องมี:

```yaml
---
title: ชื่อ source
type: raw-source
source_url: URL หรือ null
ingested: YYYY-MM-DD
sha256: hash ของ body หลัง YAML frontmatter
immutable: true
---
```

- หลัง `immutable: true` ห้ามแก้ body หรือ metadata เดิม
- source เปลี่ยนให้สร้างไฟล์ revision ใหม่และเชื่อม source ก่อนหน้า
- assets ของ raw source เก็บใน `50 Wiki/raw/assets/`
- ถ้าเก็บเพียง source pointer ให้ระบุชัดเจนใน body; hash ครอบคลุม pointer body

## Wiki-page frontmatter

ทุก synthesized page ต้องมี:

```yaml
---
title: ชื่อหน้า
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: concept
tags:
  - taxonomy-tag
sources:
  - "[[Raw Source]]"
confidence: low
contested: false
---
```

`type` ที่อนุญาต: `concept`, `entity`, `method`, `comparison`, `query`,
`synthesis`, `source-summary`

`confidence` ที่อนุญาต: `low`, `medium`, `high`

## Taxonomy

- `llm-wiki` — แนวคิดและระบบ LLM Wiki
- `knowledge-base` — การจัดเก็บและเชื่อมโยงความรู้
- `ingest` — การรับและสังเคราะห์ source
- `query` — การสำรวจและสร้างคำตอบ
- `lint` — health check และ maintenance
- `provenance` — source, citations และ auditability
- `contradiction` — claims ที่ไม่สอดคล้องกัน
- `obsidian` — workflow หรือ configuration ของ Obsidian

## Page thresholds

สร้างหน้าใหม่เมื่อ:

- หัวข้อเป็นแกนหลักของ source อย่างน้อยหนึ่งรายการ; หรือ
- หัวข้อปรากฏอย่างมีสาระในอย่างน้อยสอง sources; และ
- ยังไม่มีหน้า canonical ที่ครอบคลุมหัวข้อนั้น

ก่อนสร้างหน้าให้ค้นชื่อและ synonym ใน [[index]] และ Wiki ทั้งหมด หน้าใหม่ควรมี
outbound wikilinks อย่างน้อย 2 ลิงก์เมื่อทำได้ และต้องเพิ่มใน [[index]] ทันที

## Update and contradiction policy

- claim ใหม่ต้องเชื่อมกับ raw source อย่างน้อยหนึ่งรายการ
- แก้หน้าเดิมเมื่อข้อมูลเป็น update ของ concept เดิม; อย่าสร้าง near-duplicate
- เปลี่ยน `updated` เมื่อสาระของหน้าเปลี่ยน
- เมื่อข้อมูลขัดแย้ง ห้ามเขียนทับเงียบ ๆ ให้เก็บทั้งสองมุมมอง อ้าง source ของแต่ละด้าน
  ตั้ง `contested: true` และ append เหตุการณ์ใน [[log]]
- ลดหรือเพิ่ม `confidence` ตามคุณภาพ จำนวน และความสอดคล้องของ sources

## Maintenance workflow

### Ingest

1. สร้าง raw source พร้อม provenance และ hash แล้วกำหนด immutable
2. อ่าน source และตรวจ [[index]] เพื่อหาหน้าที่เกี่ยวข้อง
3. สร้างหรือแก้ synthesized pages ตาม page thresholds
4. เพิ่มหน้าใหม่ทุกหน้าใน [[index]]
5. append `## [YYYY-MM-DD] ingest | Title` ใน [[log]]

### Query

1. อ่าน [[index]] แล้วเปิดหน้าและ raw sources ที่เกี่ยวข้อง
2. ตอบโดยแยก fact, synthesis และ uncertainty
3. ถ้าคำตอบมีคุณค่าระยะยาว ให้บันทึกใน `queries/` และเพิ่มใน [[index]]
4. append `## [YYYY-MM-DD] query | Topic` ใน [[log]]

### Lint

ตรวจ broken links, orphan pages, missing frontmatter, stale claims, duplicate topics,
unindexed pages, weak provenance และ contradictions แล้ว append
`## [YYYY-MM-DD] lint | Scope` ใน [[log]]

### Archive

ย้าย synthesized page ที่เลิกใช้ไป `_archive/` พร้อม successor link; ห้ามลบ source
และต้องบันทึกใน [[log]]
