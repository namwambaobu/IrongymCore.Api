# 🏋️ IronCore – Multi-Branch Gym Management System

A scalable, production-ready multi-branch gym management platform built with:

* **Frontend:** React (TypeScript)
* **Backend:** ASP.NET Core Web API
* **Database:** SQL Server
* **Logging:** Serilog (structured logging)
* **Architecture:** Clean Architecture principles

---

## 📌 Project Vision

IronCore is designed as a **multi-branch within one organization system**, meaning:

* One organization owns multiple branches
* Members belong to a branch (but can transfer)
* Staff may assist across branches
* Membership plans may become branch-customizable
* The system is built to scale

This architecture allows future expansion into:

* SaaS multi-tenant model
* Franchises
* Analytics dashboards
* Centralized reporting
* Distributed deployments

---

# 🏗 Architecture Overview

## Backend – Clean Architecture

```
IronCore.sln
│
├── IronCore.Api            → Presentation Layer (Controllers, Middleware)
├── IronCore.Application    → Business Logic (Services, DTOs, Interfaces)
├── IronCore.Domain         → Core Entities & Enums
├── IronCore.Infrastructure → EF Core, Database, External Services
```

### Why Clean Architecture?

* Keeps business logic independent of frameworks
* Makes testing easier
* Allows infrastructure changes without breaking core logic
* Enforces separation of concerns

---

## Frontend – React (TypeScript)

```
src/
│
├── app/              → App configuration & routing
├── features/         → Feature-based modules (members, branches, etc.)
├── shared/           → Reusable UI components
├── services/         → API communication layer
├── types/            → Shared TypeScript interfaces
```

### Frontend Principles

* Feature-based structure
* Centralized API service layer
* Strong typing with DTOs
* Separation between UI and data-fetching logic

---

# 🏢 Core Domain Model

## Organization

* Root entity
* Owns multiple branches

## Branch

* Belongs to an organization
* Has members
* Has staff
* Can have custom membership plans (future)

## Member

* Assigned to one branch
* Can transfer branches
* Has membership plan

## Staff

* Assigned to home branch
* Can assist other branches

---

# 🔐 Multi-Branch Strategy

The system enforces branch isolation using:

* `BranchId` on all relevant entities
* Query filtering
* Future-ready for role-based branch access control

This ensures:

* Data integrity
* Proper reporting
* Secure branch-level access

---

# 🧾 Logging Strategy (Serilog)

IronCore uses **structured logging with Serilog**.

## Features

* Console logging (development)
* Rolling file logs (daily)
* Structured JSON-ready logs
* Correlation IDs per request
* Centralized exception logging

## Why Structured Logging?

Because in real production systems:

* Logs must be searchable
* Logs must be filterable
* Logs must work with tools like Seq, ELK, or Datadog

---

# 🚀 Running the Backend

### 1️⃣ Install Dependencies

```bash
dotnet restore
```

### 2️⃣ Update Database Connection

Edit `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=IronCoreDb;Trusted_Connection=True;"
}
```

### 3️⃣ Apply Migrations

```bash
dotnet ef database update
```

### 4️⃣ Run the API

```bash
dotnet run --project IronCore.Api
```

Swagger will be available at:

```
https://localhost:xxxx/swagger
```

---

# 🌐 Running the Frontend

```bash
cd ironcore-frontend
npm install
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

---

# 🔄 How Frontend & Backend Connect

1. React calls backend endpoints via Axios
2. Backend controllers call Application services
3. Services execute business logic
4. Infrastructure layer handles EF Core & database
5. Response DTOs return to frontend

This keeps UI completely separated from business rules.

---

# 🛡 Security & Best Practices

* DTOs instead of exposing entities
* Global exception middleware
* Request logging middleware
* Correlation ID tracking
* Clean architecture boundaries
* Dependency injection everywhere

---

# 🧪 Future Enhancements

* JWT authentication
* Role-based access control
* Branch-level permissions
* Dashboard analytics
* Background jobs (Hangfire)
* Docker containerization
* CI/CD pipeline
* Integration tests
* SaaS tenant isolation

---

# 🎯 Learning Goals of This Project

This system is designed to help developers:

* Think in domain models
* Design scalable architecture
* Understand backend layering
* Connect React to ASP.NET properly
* Implement structured logging
* Build production-grade APIs

---

# 📊 Production Readiness Checklist

* [x] Clean Architecture
* [x] Multi-branch domain design
* [x] Structured logging
* [ ] Authentication
* [ ] Authorization
* [ ] Monitoring integration
* [ ] Deployment pipeline

---

# 👨‍💻 Author

Built as a professional full-stack learning project using:

* React (TypeScript)
* ASP.NET Core
* SQL Server
* Serilog
