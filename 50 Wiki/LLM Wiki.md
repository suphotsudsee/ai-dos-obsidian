---
title: LLM Wiki
created: 2026-07-30
updated: 2026-07-30
type: concept
tags:
  - llm-wiki
  - knowledge-base
  - provenance
sources:
  - "[[Karpathy LLM Wiki Source]]"
confidence: high
contested: false
---

# LLM Wiki

LLM Wiki คือ pattern สำหรับสร้างฐานความรู้ที่สะสมคุณค่าอย่างต่อเนื่อง แทนการให้ LLM
ค้น raw documents และสังเคราะห์ใหม่ทุกครั้ง ระบบจะนำ source ใหม่มาปรับ summary,
concept pages, cross-references และข้อขัดแย้งที่มีอยู่

## Architecture

ระบบแบ่งเป็น 3 ชั้นตาม [[SCHEMA]]:

1. **Raw sources** เป็น source of truth ที่ immutable
2. **Wiki pages** เป็นผลสังเคราะห์ที่แก้ไขและเชื่อมโยงได้
3. **Schema** กำหนดรูปแบบและวินัยการดูแล

## Core operations

- **Ingest** — รับ source ใหม่และ integrate เข้ากับหน้าที่มีอยู่
- **Query** — ค้นจาก [[index]] และสร้าง synthesis ที่อาจเก็บกลับเข้า Wiki
- **Lint** — ตรวจ orphan, stale claims, missing links และ contradictions

## Why it compounds

ความรู้ที่สังเคราะห์แล้วคงอยู่บน disk จึงไม่ต้องค้นพบความสัมพันธ์เดิมซ้ำทุก query
มนุษย์เลือก sources และกำกับคำถาม ส่วน LLM ดูแล bookkeeping และ cross-references

## Source

รายละเอียดต้นทางเก็บเป็น provenance ใน [[Karpathy LLM Wiki Source]] และกิจกรรม
การดูแลบันทึกใน [[log]]
