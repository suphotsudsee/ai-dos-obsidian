# Database

## Status

ยังไม่มี database หรือ schema ที่ยืนยันแล้ว

## Technology and ownership

- Database engine/version: TBD
- Schema/ORM location: TBD
- Migration command: TBD
- Backup/restore owner: TBD

## Core entities

| Entity/table | Purpose | Key relationships | Sensitive data |
|---|---|---|---|
| TBD | TBD | TBD | TBD |

## Invariants

- TBD — เพิ่ม uniqueness, lifecycle, referential และ business constraints

## Migration policy

- ใช้ migration แบบ versioned และตรวจสอบย้อนหลังได้
- ห้ามแก้ migration ที่ใช้งานใน shared/production environment แล้ว
- schema change ต้องมี impact, rollout และ rollback/data-recovery plan
- destructive migration ต้องได้รับการอนุมัติชัดเจนและมี backup
- ห้ามใส่ production data หรือข้อมูลส่วนบุคคลลง repository
