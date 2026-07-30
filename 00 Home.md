---
title: Home
created: 2026-07-30
updated: 2026-07-30
type: map
tags:
  - home
---

# Home

## งานประจำ

- [[Inbox]] — รับข้อมูลและงานใหม่ก่อนจัดหมวด
- [[Daily Notes]] — บันทึกประจำวันและงานที่เกิดขึ้น
- [[Projects]] — งานที่มีผลลัพธ์และวันสิ้นสุด
- [[Areas]] — ความรับผิดชอบที่ต้องดูแลต่อเนื่อง
- [[Resources]] — เอกสารอ้างอิงทั่วไป
- [[Archive]] — สิ่งที่จบหรือไม่ใช้งานแล้ว

## LLM Wiki

- [[index|Wiki Index]] — สารบัญความรู้
- [[LLM Wiki]] — แนวคิดหลักของ domain
- [[SCHEMA|Wiki Schema]] — กติกา ingest, query และ lint
- [[log|Wiki Log]] — ประวัติการดำเนินงานแบบ append-only

## Workflow

1. จับข้อมูลใหม่ไว้ที่ [[Inbox]]
2. งานที่มีผลลัพธ์ชัดเจนย้ายไป [[Projects]]
3. ความรับผิดชอบต่อเนื่องอยู่ใน [[Areas]] และความรู้อ้างอิงอยู่ใน [[Resources]]
4. Source สำหรับ Wiki เก็บใน `50 Wiki/raw/` แล้ว ingest ตาม [[SCHEMA]]
5. สิ่งที่จบแล้วจัดเข้า [[Archive]]

ไฟล์แนบจาก Obsidian จะไปที่ `50 Wiki/raw/assets/`; ไฟล์ทั่วไปที่จัดเองเก็บใน
`99 Attachments/`
