
# TechMove Global Logistics Management System (GLMS)

---

## Overview

An enterprise-grade, service-oriented logistics platform. Part 3 decouples the original
monolithic MVC prototype into a **Service-Oriented Architecture (SOA)**:

- **TechMove.GLMS.API** — ASP.NET Core Web API (owns the database, business logic, design patterns, JWT auth, Swagger)
- **TechMove.GLMS** — ASP.NET Core MVC frontend (talks ONLY to the API via HttpClient; no database)
- **TechMove.GLMS.Tests** — NUnit unit tests + integration tests against the live API

The whole system is containerised with Docker and orchestrated with Docker Compose.

## Architecture

```
[ Browser ] -> [ MVC Frontend (glms-frontend-web) ] --HTTP--> [ Web API (glms-backend-api) ] --EF Core--> [ SQL Server (sql-server-db) ]
```

## Design Patterns (in the API)

- **Strategy** — `ExchangeRateApiStrategy` (live USD/EUR/GBP -> ZAR currency conversion)
- **Factory Method** — `ContractFactory` (centralised contract creation with business rules)
- **Observer** — `ContractStatusObserver` (reacts to contract status changes)
- **Repository** — per-entity repositories abstracting EF Core
- **Service Layer** — orchestrates repositories + patterns, keeps controllers thin

## API Endpoints

| Verb  | Route                          | Description                  |
|-------|--------------------------------|------------------------------|
| POST  | /api/auth/login                | Get a JWT (admin/Admin@123)  |
| GET   | /api/contracts?status=         | List/filter contracts        |
| GET   | /api/contracts/{id}            | Get one contract             |
| POST  | /api/contracts                 | Create a contract            |
| PATCH | /api/contracts/{id}/status     | Update contract status       |
| GET   | /api/clients                   | List clients                 |
| POST  | /api/clients                   | Create a client              |
| GET   | /api/servicerequests           | List service requests        |
| POST  | /api/servicerequests           | Create a service request     |

## Running with Docker (recommended)

```bash
docker-compose up --build
```

- API + Swagger: http://localhost:5000
- MVC Frontend:  http://localhost:8081

## Running locally (Visual Studio)

1. Set multiple startup projects: TechMove.GLMS.API + TechMove.GLMS (both "Start").
2. Press F5.

- API + Swagger: http://localhost:5000
- MVC Frontend:  http://localhost:5100

## Login Credentials (demo)

- Username: `admin`
- Password: `Admin@123`

## Technologies

- .NET 8.0 / ASP.NET Core (MVC + Web API)
- Entity Framework Core 8 + SQL Server
- JWT Bearer authentication
- Swagger / OpenAPI
- NUnit + Moq + WebApplicationFactory (integration tests)
- Docker + Docker Compose

## Security note

Replace the ExchangeRate API key in `appsettings.json` and `docker-compose.yml`
with your own key, and never commit real secrets.

---

## Submission Details

**Submitted by:** Gomolemo Tshenye 


### Submission Artefacts

| Artefact | Location |
|---|---|
| Source code | This repository (all three projects + tests) |
| Dockerfiles | `TechMove.GLMS.API/Dockerfile`, `TechMove.GLMS/Dockerfile` |
| Container orchestration | `docker-compose.yml` (root of repository) |
| Technical Reflection Report | Submitted separately as `TechMove_GLMS_POE_Report.docx` / PDF |
| Demo video | Submitted separately (YouTube unlisted link in portal) |
| Setup instructions | See `START_HERE.md` in the repository root |

### Acknowledgement

This is my own original work, completed in fulfilment of the requirements of the PROG7311 Programming 3A module at The Independent Institute of Education. All external sources used in this project are referenced in the accompanying Technical Reflection Report using the IIE Harvard referencing convention.
