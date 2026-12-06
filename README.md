# QuoteCraft Web API (`projectQuotesWebApi`)

A **Clean Architecture .NET 9 REST API** powering **[QuoteCraft](https://github.com/Denys1209/QuoteCraft)** — a study platform helping Irish Leaving Certificate English students search, tag, annotate, and favorite literature quotes.

> **Frontend Repository:** [Denys1209/QuoteCraft](https://github.com/Denys1209/QuoteCraft) · **Live App:** [quote-craft-omega.vercel.app](https://quote-craft-omega.vercel.app)

---

## Key Features

- **Structured Literature Domain:** Models literary works (`Text`), `Author`, `Act`, `Scene`, `Character`, `Quote`, user study notes (`NoteOnQuote`), `Tag`, and many-to-many relations (`FavoriteQuoteRelation`, `TagQuoteRelation`).
- **Clean Architecture on .NET 9:** Strict separation across `Domain`, `Application.Repositories`, `Application.Services`, `EfPersistence`, `Infrastructure`, `Dtos`, `Constants`, `SharedModels`, and `WebApi`.
- **Generic CRUD & Relation Controllers:** Reusable `CrudController` and `RelationController` base abstractions for consistent pagination, filtering, and sorting.
- **Auth & Transactional Email:** ASP.NET Core Identity + JWT Bearer authentication and **Mailjet** integration for account verification and password reset.
- **Type-Safe Frontend Sync:** **TypeGen 6** generates TypeScript DTOs directly from C# DTOs for the Next.js frontend.
- **Automated Testing:** **40 test files** across `projectQuotes.UnitTests` and `projectQuotes.IntegrationTests` powered by **xUnit**, **FluentAssertions**, and **Testcontainers.PostgreSql**.

---

## Solution Structure

| Project | Description |
| :--- | :--- |
| `projectQuotesWebApi` | ASP.NET Core 9 Web API entry point and 17 controllers (`Quote`, `Text`, `Author`, `Character`, `Act`, `Scene`, `NoteOnQuote`, `Tag`, `User`, `Health`, and relation controllers). |
| `projectQuotes.Domain` | Core entities, relation models, and Identity user definitions. |
| `projectQuotesWebApi.Application.Services` | Business services and AutoMapper 14 profiles. |
| `projectQuotes.Application.Repositories` | Repository interfaces. |
| `projectQuotes.EfPersistence` | `AppDbContext`, EF Core 9 configurations, and PostgreSQL migrations. |
| `projectQuotes.Infrastructure` | `Npgsql` database setup, JWT token factory, Mailjet email service, and SkiaSharp helpers. |
| `projectQuotes.Dtos` | Request/response DTOs with **TypeGen** for TypeScript generation. |
| `projectQuotes.UnitTests` & `projectQuotes.IntegrationTests` | Unit and Testcontainers-backed PostgreSQL integration test suites. |

---

## Tech Stack

- **Runtime & Framework:** .NET 9, ASP.NET Core Web API
- **Database:** PostgreSQL, Entity Framework Core 9 (`Npgsql`)
- **Auth & Services:** ASP.NET Core Identity, JWT Bearer, AutoMapper, Mailjet API, SkiaSharp, TypeGen
- **Testing:** xUnit, FluentAssertions, Testcontainers.PostgreSql

---

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [PostgreSQL 15+](https://www.postgresql.org/download/)
- [Docker](https://www.docker.com/) *(for running Testcontainers integration tests)*

### Run Locally

```bash
git clone https://github.com/Denys1209/projectQuotesWebApi.git
cd projectQuotesWebApi

# Configure connection string & JWT key via User Secrets or environment variables
dotnet run --project projectQuotesWebApi/projectQuotesWebApi.csproj
```

### Run Tests

```bash
dotnet test projectQuotesWebApi.sln
```
