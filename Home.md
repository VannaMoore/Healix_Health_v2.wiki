# Healix Health v2 — Wiki Home

Welcome to the official development wiki for **Healix Health v2**, a full-stack 
Electronic Health Records (EHR) system built for general medical practice.

This wiki serves as the living documentation for all architectural decisions, 
development guidelines, and technical implementation details made throughout 
the project. It is intended for both technical reviewers and recruiters who 
want a deeper understanding of the decisions behind the codebase.

---

## About The Project

Healix Health v2 is a complete rebuild of an academic project that lacked 
clean architecture, security, and proper authentication. This version was 
built from the ground up with professional development practices in mind.

The system supports a range of users reflecting the real-world complexity 
of a modern doctor's office:

- **Providers** — Physicians, Nurse Practitioners (NPs), APRNs
- **Clinical Staff** — Registered Nurses (RNs), LPNs, Medical Assistants (MAs)
- **Clerical Staff** — Front desk and administrative personnel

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

## Wiki Pages

### Planning & Architecture
- [Project Overview](./Project-Overview) — What Healix is, why it was built, and what it demonstrates
- [Architecture Overview](./Architecture-Overview) — Patterns, structure, and technical decisions
- [Domain Model](./Domain-Model) — Core entities, relationships, and ERD

### API & Security
- [API Documentation](./API-Documentation) — Endpoints, expected inputs, outputs, and access levels
- [Security](./Security) — Authentication, authorization, JWT strategy, and role-based access control

### Development
- [Development Guidelines](./Development-Guidelines) — Branching strategy, commit conventions, and workflow
- [Testing Strategy](./Testing-Strategy) — Unit and integration testing approach and how to run tests
- [CI/CD Pipeline](./CICD-Pipeline) — GitHub Actions workflow and pipeline breakdown

### Progress
- [Changelog](./Changelog) — What has been built, what is in progress, and what is planned

---

*This wiki is maintained alongside active development. 
Pages will be updated as features are built and decisions are made.*
