## Overview

Healix Health v2 follows a layered architecture designed around separation 
of concerns. Each layer has a single, clearly defined responsibility and 
only communicates with the layer directly adjacent to it. This structure 
makes the codebase maintainable, testable, and easy to reason about.

---

## Architectural Patterns

### MVC (Model-View-Controller)
The overall structure of the application follows the MVC pattern.

- **Model** — Represents the domain entities (Patient, Appointment, Provider, etc.)
- **View** — The React frontend consumes the API and handles all presentation
- **Controller** — ASP.NET Core controllers handle HTTP requests and delegate 
to the Service Layer

### Service Layer Pattern
The Service Layer sits between the Controller and the Repository. It is 
responsible for all business logic and orchestration. Controllers do not 
make data access decisions — they delegate to services.

### Repository Pattern
The Repository Layer is responsible exclusively for data access. It 
abstracts all database interactions away from the rest of the application. 
Business logic never lives in a repository.

---

## Layer Breakdown
```
React Frontend
      ↓
ASP.NET Core Controllers  (HTTP concerns only)
      ↓
Service Layer             (Business logic & orchestration)
      ↓
Repository Layer          (Data access only)
      ↓
Entity Framework Core
      ↓
SQL Server
```

### Each Layer's Responsibility

| Layer | Responsibility | Knows About |
|---|---|---|
| Controller | Handle HTTP requests & responses | Service Layer only |
| Service | Business rules & orchestration | Repository Layer only |
| Repository | Data access & persistence | Database/EF Core only |
| React | Presentation & user interaction | API endpoints only |

---

## Why These Patterns?

### Separation of Concerns
Each layer doing one job means changes in one layer rarely require 
changes in another. Swapping the database, for example, only affects 
the Repository Layer.

### Testability
Because each layer is isolated, each can be tested independently. 
Services can be tested without a real database by substituting a 
fake repository — a concept known as mocking.

### Recognizability
These patterns are widely adopted conventions in .NET development, 
documented in Microsoft's official ASP.NET Core architecture guidance 
and commonly used in enterprise .NET applications. A developer familiar 
with the .NET ecosystem will recognize this structure immediately.

---

## Project Structure (Planned)
```
Healix_Health_v2/
├── HealixAPI/                  # ASP.NET Core Web API
│   ├── Controllers/            # HTTP layer
│   ├── Services/               # Business logic layer
│   │   └── Interfaces/         # Service contracts
│   ├── Repositories/           # Data access layer
│   │   └── Interfaces/         # Repository contracts
│   ├── Models/                 # Domain entities
│   ├── DTOs/                   # Data Transfer Objects
│   └── Migrations/             # EF Core migrations
└── healix-client/              # React frontend
    ├── src/
    │   ├── components/         # Reusable UI components
    │   ├── pages/              # Page-level components
    │   ├── services/           # API call logic
    │   └── context/            # Global state (auth, user)
```

---

## A Note On Interfaces

Every Service and Repository has a corresponding Interface. This is 
a core OOP principle that enables two things:

1. **Loose coupling** — layers depend on contracts, not concrete implementations
2. **Testability** — interfaces can be swapped for mock implementations during testing

---

## References & Resources

The architectural decisions in this project are grounded in the following 
official documentation and reference materials:

| Resource | Description |
|---|---|
| [Common Web Application Architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) | Microsoft's official guidance on web application architecture patterns |
| [eShopOnWeb Reference Application](https://github.com/dotnet-architecture/eShopOnWeb) | Microsoft's sample application demonstrating clean architecture in .NET |
| [Repository & Unit of Work Patterns](https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application) | Microsoft's implementation guide for the Repository Pattern with EF Core |
| [JWT Authentication in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/jwt-authn) | Microsoft's official JWT authentication documentation |
| [Role-based Authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/roles) | Microsoft's official role-based authorization documentation |
| [Integration Testing in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests) | Microsoft's official integration testing guidance |

---


*For details on domain entities and their relationships, see the 
[Domain Model](./Domain-Model).*