# Project

## Status

- Phase: Active setup
- Last reviewed: 2026-07-30
- Repository state: AI-DOS และ Obsidian LLM Wiki vault

## Purpose

สร้างแม่แบบ project ที่รวม AI Development Operating System กับ Obsidian vault
สำหรับสะสมและสังเคราะห์ความรู้ตามแนวคิด LLM Wiki ของ Andrej Karpathy

## Scope

### In scope

- Project memory สำหรับ AI-assisted development
- Personal knowledge management: Home, Inbox, Daily, Projects, Areas, Resources และ Archive
- LLM Wiki แบบ raw sources, synthesized wiki และ governing schema
- Obsidian core configuration โดยไม่พึ่ง community plugin

### Out of scope

- Application-specific implementation
- Community plugins และ configuration จากเครื่องอื่น
- Cloud sync, publishing และ multi-user collaboration

## Users and stakeholders

- Primary users: เจ้าของ vault และ AI agent ที่ได้รับอนุญาต
- Product owner: Vault owner
- Technical owner: Vault owner

## Success criteria

- เปิดเป็น Obsidian vault ได้โดยไม่มี JSON config ผิดรูปแบบ
- internal wikilinks ที่ไม่ใช่ template placeholder resolve ได้
- raw source มี provenance และ body hash ก่อนถูกกำหนด immutable
- ทุก Wiki action ถูกบันทึกใน append-only log

## Constraints

- รักษา backward compatibility เมื่อเริ่มมีผู้ใช้งานจริง
- รองรับการพัฒนาต่อเนื่องโดยไม่ต้องเริ่มระบบใหม่
- ไฟล์ข้อความและข้อความภาษาไทยใช้ UTF-8
- ใช้เฉพาะ Obsidian core plugins จนกว่าจะได้รับอนุญาต
- ไม่เก็บ secret หรือข้อมูลส่วนบุคคลที่ไม่จำเป็น

## Environments

| Environment | Purpose | Location |
|---|---|---|
| Local | Obsidian vault และ Git working tree | `C:\Users\DELL\Documents\00promtAI` |
| Test/Staging | ไม่ใช้ในปัจจุบัน | N/A |
| Production | ไม่ใช้ในปัจจุบัน | N/A |
