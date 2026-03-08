## What Is Healix Health v2?

Healix Health v2 is a full-stack Electronic Health Records (EHR) system 
designed for general medical practice. It supports a range of users 
including providers, clinical staff, and clerical staff — reflecting 
the real-world complexity of a modern doctor's office.

This project is a complete rebuild of an academic project that lacked 
clean architecture, security, and proper authentication and authorization. 
Every decision in this version was made intentionally and documented here.

---

## Goals & Purpose

This project was built to demonstrate professional-grade .NET development 
practices including:

- **Secure API Design** — Authentication and authorization using JWT and 
role-based access control ensuring users only access what their role permits
- **Clean Architecture** — MVC pattern with a Service Layer and Repository 
Pattern maintaining clear separation of concerns across the stack
- **Object-Oriented Design** — Domain modeling that reflects real clinical 
relationships and responsibilities
- **CI/CD** — Automated build, test, and deployment pipeline using 
GitHub Actions
- **Testing** — Unit and integration tests written alongside the codebase 
using a TDD-adjacent approach

---

## User Roles

| Role | Type | Description |
|---|---|---|
| Physician | Provider | Licensed medical doctor |
| NP | Provider | Nurse Practitioner |
| APRN | Provider | Advanced Practice Registered Nurse |
| RN | Clinical Staff | Registered Nurse |
| LPN | Clinical Staff | Licensed Practical Nurse |
| MA | Clinical Staff | Medical Assistant |
| Clerical Staff | Administrative | Front desk and administrative personnel |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | ASP.NET Core Web API |
| ORM | Entity Framework Core |
| Database | SQL Server |
| Frontend | React |
| Authentication | ASP.NET Identity + JWT |
| CI/CD | GitHub Actions |

---

## Why A Doctor's Office?

A general medical practice was chosen because it naturally introduces 
complex role-based access requirements, sensitive data handling, and 
real-world relationships between entities — all of which create 
meaningful opportunities to demonstrate secure and well-architected code.

---

*For a deeper look at how the system is structured, see the 
[Architecture Overview](./Architecture-Overview).*