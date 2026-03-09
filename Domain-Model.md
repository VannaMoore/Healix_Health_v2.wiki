## Overview

This page documents the core entities of Healix Health v2, their 
attributes, and their relationships. The domain model was designed 
based on real-world EHR workflows and clinical practice experience.

All entities are implemented as C# classes and mapped to SQL Server 
tables using Entity Framework Core.

---

## Entity Relationship Summary
```
ApplicationUser
├── Provider        (extends ApplicationUser)
├── ClinicalStaff   (extends ApplicationUser)
└── ClericalStaff   (extends ApplicationUser)

Patient
├── PatientDemographics   (one-to-many — historical records)
├── PatientInsurance      (many-to-many with Insurance)
├── PatientProvider       (many-to-many with Provider)
└── Encounter             (one-to-many)

Encounter
├── EncounterType         (lookup table)
├── Order                 (one-to-many)
└── Prescription          (one-to-many)

Provider
├── ProviderType          (lookup table)
└── ProviderSpecialty     (many-to-many with Specialty)

PriorAuthorization
├── Patient
├── Provider
└── Insurance
```

---

## Entities

### ApplicationUser
Base identity entity managed by ASP.NET Identity.

| Field | Type | Notes |
|---|---|---|
| Id | GUID | Primary key |
| FirstName | string | |
| LastName | string | |
| Email | string | Login credential |
| Role | string | Provider, ClinicalStaff, ClericalStaff |

---

### Provider
Extends ApplicationUser. Represents licensed medical providers.

| Field | Type | Notes |
|---|---|---|
| ProviderId | GUID | Primary key |
| ApplicationUserId | GUID | Foreign key → ApplicationUser |
| NPI | string | National Provider Identifier (10 digits, unique) |
| ProviderTypeId | int | Foreign key → ProviderType |

---

### ClinicalStaff
Extends ApplicationUser. Represents RNs, LPNs, and MAs.

| Field | Type | Notes |
|---|---|---|
| ClinicalStaffId | GUID | Primary key |
| ApplicationUserId | GUID | Foreign key → ApplicationUser |
| EmployeeId | string | Internal employee identifier |
| PositionId | int | Foreign key → Position |

---

### ClericalStaff
Extends ApplicationUser. Represents front desk and administrative staff.

| Field | Type | Notes |
|---|---|---|
| ClericalStaffId | GUID | Primary key |
| ApplicationUserId | GUID | Foreign key → ApplicationUser |
| EmployeeId | string | Internal employee identifier |

---

### ProviderType
Lookup table for provider classifications.

| Field | Type | Notes |
|---|---|---|
| ProviderTypeId | int | Primary key |
| TypeName | string | MD, NP, APRN |

---

### Position
Lookup table for clinical staff positions.

| Field | Type | Notes |
|---|---|---|
| PositionId | int | Primary key |
| PositionName | string | RN, LPN, MA |

---

### Specialty
Lookup table for medical specialties.

| Field | Type | Notes |
|---|---|---|
| SpecialtyId | int | Primary key |
| SpecialtyName | string | e.g. Family Medicine, Cardiology |
| SpecialtyCode | string | Standardized specialty code |

---

### ProviderSpecialty
Junction table linking Providers to their Specialties.

| Field | Type | Notes |
|---|---|---|
| ProviderId | GUID | Foreign key → Provider |
| SpecialtyId | int | Foreign key → Specialty |

---

### Patient
Core patient identity. Stores stable, non-changing identity data only.

| Field | Type | Notes |
|---|---|---|
| PatientId | GUID | Primary key |
| FirstName | string | |
| LastName | string | |
| DateOfBirth | DateTime | |
| SSN | string | Encrypted at rest |

---

### PatientDemographics
Stores frequently updated patient information with full history preserved.

| Field | Type | Notes |
|---|---|---|
| PatientDemographicsId | GUID | Primary key |
| PatientId | GUID | Foreign key → Patient |
| Address | string | |
| City | string | |
| State | string | |
| ZipCode | string | |
| PhoneNumber | string | |
| CreatedAt | DateTime | When this record was created |
| IsCurrent | bool | Flags the active record |

---

### Insurance
Stores insurance payer information.

| Field | Type | Notes |
|---|---|---|
| InsuranceId | int | Primary key |
| PayerName | string | e.g. Blue Cross Blue Shield |
| PayerId | string | Unique payer identifier |
| PlanType | string | e.g. HMO, PPO, Medicare |

---

### PatientInsurance
Junction table linking Patients to their Insurance with coverage details.

| Field | Type | Notes |
|---|---|---|
| PatientInsuranceId | GUID | Primary key |
| PatientId | GUID | Foreign key → Patient |
| InsuranceId | int | Foreign key → Insurance |
| MemberId | string | Patient's member ID |
| GroupNumber | string | |
| CoverageStartDate | DateTime | |
| CoverageEndDate | DateTime | Null if currently active |
| IsPrimary | bool | Primary vs secondary coverage |

---

### PatientProvider
Junction table linking Patients to their care team.

| Field | Type | Notes |
|---|---|---|
| PatientId | GUID | Foreign key → Patient |
| ProviderId | GUID | Foreign key → Provider |
| AssignedDate | DateTime | When provider was assigned |

---

### Encounter
Represents any clinical interaction between a patient and a provider.

| Field | Type | Notes |
|---|---|---|
| EncounterId | GUID | Primary key |
| PatientId | GUID | Foreign key → Patient |
| ProviderId | GUID | Foreign key → Provider |
| EncounterTypeId | int | Foreign key → EncounterType |
| EncounterDate | DateTime | |
| ReasonForVisit | string | |
| HpiNotes | string | History of Present Illness |

---

### EncounterType
Lookup table for encounter classifications.

| Field | Type | Notes |
|---|---|---|
| EncounterTypeId | int | Primary key |
| TypeName | string | In-person, Telehealth, Phone Call |

---

### Order
Represents clinical orders placed by a provider during an encounter.

| Field | Type | Notes |
|---|---|---|
| OrderId | GUID | Primary key |
| EncounterId | GUID | Foreign key → Encounter |
| PatientId | GUID | Foreign key → Patient |
| ProviderId | GUID | Foreign key → Provider |
| OrderTypeId | int | Foreign key → OrderType |
| OrderDate | DateTime | |
| Status | string | Pending, Completed, Cancelled |
| Notes | string | |

---

### OrderType
Lookup table for order classifications.

| Field | Type | Notes |
|---|---|---|
| OrderTypeId | int | Primary key |
| TypeName | string | Lab, Imaging, Referral, Procedure |

---

### Prescription
Represents medication orders placed by a provider.

| Field | Type | Notes |
|---|---|---|
| PrescriptionId | GUID | Primary key |
| EncounterId | GUID | Foreign key → Encounter |
| PatientId | GUID | Foreign key → Patient |
| ProviderId | GUID | Foreign key → Provider |
| DrugName | string | |
| NDC | string | National Drug Code |
| Dosage | string | e.g. 10mg |
| Frequency | string | e.g. Twice daily |
| Quantity | int | |
| Refills | int | |
| PrescriptionDate | DateTime | |

---

### PriorAuthorization
Represents insurance approval requests for medications or procedures.

| Field | Type | Notes |
|---|---|---|
| PriorAuthId | GUID | Primary key |
| PatientId | GUID | Foreign key → Patient |
| ProviderId | GUID | Foreign key → Provider |
| InsuranceId | int | Foreign key → Insurance |
| RequestDate | DateTime | |
| Status | string | Pending, Approved, Denied |
| ExpirationDate | DateTime | Null if not yet approved |
| Notes | string | |

---

## Relationship Types Reference

| Relationship | Example |
|---|---|
| One-to-Many | One Patient has many Encounters |
| Many-to-Many | One Patient has many Providers, one Provider has many Patients |
| Lookup Table | EncounterType, ProviderType, OrderType |
| Historical Record | PatientDemographics preserves address & contact history |
| Inheritance | Provider, ClinicalStaff, ClericalStaff all extend ApplicationUser |

---
## ERD
<img width="2196" height="1498" alt="Healix_Health_v2" src="https://github.com/user-attachments/assets/4cd4a34c-d1b3-4b7c-bc4e-59fb3bfcba62" />
---

## Design Decisions

**Why is SSN stored on Patient?**
SSN is stable identity data that rarely changes. It is stored encrypted 
at rest and access is restricted by role-based authorization.

**Why does PatientDemographics use IsCurrent instead of deletion?**
Deleting old records would destroy the audit trail. In healthcare, 
historical address and contact information can be clinically and 
legally significant.

**Why are lookup tables used instead of enums?**
Lookup tables allow new values to be added without code changes. 
They also make the database self-documenting.

**Why is HPI stored on Encounter instead of its own table?**
For MVP scope, HPI is a text field on Encounter. In a production 
system it may warrant its own structured table.

---

*For details on API endpoints and access levels, see 
[API Documentation](./API-Documentation).*