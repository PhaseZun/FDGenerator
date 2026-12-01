# FDGenerator

A microservice-style application built with **ASP.NET Core**, **C#**, **PostgreSQL**, **Redis** and **Docker**. The system is split into three independently deployable services that communicate over REST APIs.

## Architecture

```
                 ┌──────────────────────────┐
                 │   Frontend (UI)          │
                 └────────────┬─────────────┘
                              │ REST
                 ┌────────────▼─────────────┐        ┌─────────────┐
                 │   .NET Backend           │◄──────►│    Redis    │
                 │   (business logic)       │        │   (cache)   │
                 └────────────┬─────────────┘        └─────────────┘
                              │ REST
                 ┌────────────▼─────────────┐
                 │   Postgres API           │
                 │   (data access layer)    │
                 └────────────┬─────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │   PostgreSQL             │
                 └──────────────────────────┘
```
<!-- EDIT: move the Redis box if it is used by a different service -->

## Services

| Service | Repo | Responsibility |
|---|---|---|
| Frontend | [FDGenerator_Frontend](https://github.com/PhaseZun/FDGenerator_Frontend) | <!-- EDIT: what the UI does --> |
| .NET Backend | [FDGenerator_DotnetBackend](https://github.com/PhaseZun/FDGenerator_DotnetBackend) | <!-- EDIT: business logic, validation, calculations --> |
| Postgres API | [FDGenerator_PostgreConApi](https://github.com/PhaseZun/FDGenerator_PostgreConApi) | <!-- EDIT: database access, CRUD endpoints --> |

## Tech Stack

| Area | Technology |
|---|---|
| Language / Framework | C#, ASP.NET Core |
| Database | PostgreSQL |
| Caching | Redis |
| Containers | Docker |
| Communication | REST APIs |
| Version control | Git / GitHub (submodules) |

## Key Features

- <!-- EDIT: feature 1 -->
- <!-- EDIT: feature 2 -->
- <!-- EDIT: feature 3 -->
- Redis caching for frequently requested data <!-- EDIT: say exactly what is cached, e.g. rates or generated reports -->
- Each service runs in its own Docker container

## Screenshots

<!-- EDIT: add 2-3 screenshots, e.g. ![Home](docs/home.png) -->

## Getting Started

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- .NET SDK (only needed to run without Docker)

### 1. Clone everything
```bash
git clone --recurse-submodules https://github.com/PhaseZun/FDGenerator.git
cd FDGenerator
```

### 2. Configure
Copy `appsettings.Example.json` to `appsettings.Development.json` in each service and set your own connection strings and URLs. <!-- EDIT -->

### 3. Run with Docker
```bash
docker compose up --build
```
This starts PostgreSQL, Redis and the three services. <!-- EDIT: only keep this if a docker-compose.yml exists; otherwise add one or describe the docker run commands -->

### Run without Docker
Start PostgreSQL and Redis locally, then run the services in this order:
```bash
# 1. Postgres API
cd FDGenerator_PostgreConApi && dotnet run

# 2. .NET Backend
cd ../FDGenerator_DotnetBackend && dotnet run

# 3. Frontend
cd ../FDGenerator_Frontend && dotnet run
```

## What I Learned

- Splitting a system into separate services and connecting them over REST
- Containerising services with Docker
- Using Redis to cache data and reduce database load <!-- EDIT: adjust to match your usage -->

## Author

**Sushant Pawar**: Backend .NET Developer, Pune, India
[LinkedIn](https://www.linkedin.com/in/sushant-pawar-962667257) · [GitHub](https://github.com/PhaseZun)
