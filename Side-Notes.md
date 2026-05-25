This page captures ideas, improvements, and future features that are out of scope for the current MVP but worth revisiting later.

---

## Domain Model

### Encounter
- **Add Diagnosis support** — Add a `Diagnosis` entity with ICD-10 codes and a `DiagnosisList` navigation property on `Encounter`. This would make the clinical data model significantly more complete and is a natural refactor once the MVP is stable.

### EncounterDate
- **DateTime is intentional** — `EncounterDate` on `Encounter` uses `DateTime` instead of `DateOnly` because encounter timestamps are required for legal and attorney cases. Time of encounter is legally significant.

---

## Security & Access Control

### ClericalStaff Position & Least Privilege
- **Identity roles handle access control** — `ClericalStaff` intentionally has no `PositionId` foreign key. Access control for clerical staff (front desk vs billing vs prior auth) is handled through ASP.NET Core Identity roles rather than position classification. This was a deliberate architectural decision.

---

## Infrastructure

### Deployment
- **Target: Azure SQL with serverless tier** — Estimated cost $5-15/month for portfolio use. Set up spending limits and cost alerts before deploying. Azure free trial covers initial deployment costs.

---

*Last updated: May 2026*