# FDGenerator

> One-line description of what FDGenerator does. <!-- EDIT: e.g. "Generates fixed deposit schemes/reports through a microservice-based .NET system" -->

A microservice-style application built with **ASP.NET Core**, **C#** and **PostgreSQL**. The system is split into three independently deployable services.

## Architecture

```
Frontend (UI)  -->  .NET Backend (business logic)  -->  Postgres API (data access)  -->  PostgreSQL
```
<!-- EDIT: adjust if the calls go in a different direction -->

## Services

| Service | Repo | Responsibility |
|---|---|---|
| Frontend | [FDGenerator_Frontend](https://github.com/PhaseZun/FDGenerator_Frontend) | <!-- EDIT: what the UI does --> |
| .NET Backend | [FDGenerator_DotnetBackend](https://github.com/PhaseZun/FDGenerator_DotnetBackend) | <!-- EDIT: business logic, validation, calculations --> |
| Postgres API | [FDGenerator_PostgreConApi](https://github.com/PhaseZun/FDGenerator_PostgreConApi) | <!-- EDIT: database access, CRUD endpoints --> |

## Tech Stack

- C#, ASP.NET Core
- PostgreSQL
- Redis (caching)
- Docker
- REST APIs
- Git / GitHub

## Key Features

- <!-- EDIT: feature 1 -->
- <!-- EDIT: feature 2 -->
- <!-- EDIT: feature 3 -->

## Screenshots

<!-- EDIT: add 2-3 screenshots, e.g. ![Home](docs/home.png) -->

## Getting Started

### Prerequisites
- .NET SDK (version used by the projects)
- PostgreSQL

### Clone everything
```bash
git clone --recurse-submodules https://github.com/PhaseZun/FDGenerator.git
cd FDGenerator
```

### Configure
1. Create the database in PostgreSQL.
2. Copy `appsettings.Example.json` to `appsettings.Development.json` in each service and set your own connection string and URLs. <!-- EDIT -->

### Run (start in this order)
```bash
# 1. Postgres API
cd FDGenerator_PostgreConApi && dotnet run

# 2. .NET Backend
cd ../FDGenerator_DotnetBackend && dotnet run

# 3. Frontend
cd ../FDGenerator_Frontend && dotnet run
```

## Author

**Sushant Pawar**: Backend .NET Developer, Pune, India
[LinkedIn](https://www.linkedin.com/in/sushant-pawar-962667257) · [GitHub](https://github.com/PhaseZun)
