<div align="center">

# Persisto

**Reusable C# data access library: base entities, repository abstractions, EF Core and Dapper support for .NET applications.**

[![License](https://img.shields.io/github/license/jvitorsoaress/persisto-lib)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/jvitorsoaress/persisto-lib)](https://github.com/jvitorsoaress/persisto-lib/commits/main)
![Status](https://img.shields.io/badge/status-in%20development-yellow)

![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8-512BD4?logo=dotnet&logoColor=white)
![Dapper](https://img.shields.io/badge/Dapper-micro%20ORM-orange)
![xUnit](https://img.shields.io/badge/tested%20with-xUnit-5E2750)

</div>

---

## Overview

**Problem**: every new .NET service rewrites the same persistence code: base entities with `Id` and audit fields, generic repositories, `DbContext` setup, transaction handling and raw SQL helpers.

**Solution**: a set of small class libraries that centralize those patterns, so applications reference them and extend instead of copying code between projects.

**Approach**: EF Core for entity lifecycle and writes, Dapper for performance-sensitive reads and reporting queries, both behind the same abstractions.

**Out of scope**: database provisioning, migrations of consumer applications and any domain-specific logic.

> The code namespaces and projects are still named `CommonDataUtils.*`, the project's original name.

---

## Features

- [x] Base entities: `BaseEntity` (`Guid Id`), `AuditableEntity` (`CreatedAt`, `UpdatedAt`), `SoftDeleteEntity` (`IsDeleted`)
- [x] Abstractions: `IGenericRepository<T>`, `IReadRepository<T>`, `IWriteRepository<T>`, `IDapperRepository`, `ITransactionManager`, `IUnitOfWork`
- [ ] EF Core implementation: `BaseDBContext`, read/write repositories, entity configurations (skeleton only)
- [ ] Dapper implementation: repository, SQL query builder, type mapper, transaction manager (skeleton only)
- [ ] Unit of Work coordinating EF Core and Dapper in one transaction
- [ ] `IServiceCollection` extensions for registration
- [ ] Unit and integration tests
- [ ] NuGet packages

---

## Architecture

Consumers depend on `Abstractions` and `Core`; the EF Core and Dapper projects are interchangeable implementations of those contracts.

```mermaid
flowchart LR
    App([Consumer application]) --> DI[DependencyInjection]
    App --> Abs[Abstractions<br/>repositories, UoW, transactions]
    App --> Core[Core<br/>base entities]
    DI --> EF[EntityFramework]
    DI --> Dap[Dapper]
    DI --> UoW[UnitOfWork]
    EF -.implements.-> Abs
    Dap -.implements.-> Abs
    UoW -.implements.-> Abs
    EF --> Core
```

| Project | Responsibility |
|---|---|
| `CommonDataUtils.Core` | Base entity classes shared by every consumer |
| `CommonDataUtils.Abstractions` | Repository, Dapper, transaction and Unit of Work interfaces |
| `CommonDataUtils.EntityFramework` | `BaseDBContext`, EF repositories, entity configurations |
| `CommonDataUtils.Dapper` | Dapper repository, query builder, type mapping, transactions |
| `CommonDataUtils.UnitOfWork` | Unit of Work implementation |
| `CommonDataUtils.DependencyInjection` | Registration extensions for `IServiceCollection` |
| `CommonDataUtils.Extensions` | General helpers |

---

## Design Decisions

| Decision | Reason | Trade-off |
|---|---|---|
| Split read and write repository interfaces | Consumers can depend only on what they use; read side can be served by Dapper | More interfaces to maintain |
| EF Core + Dapper hybrid | EF Core for productivity on writes, Dapper for fast reads and reports | Two data access styles to learn and keep consistent |
| One project per concern | Consumers reference only the providers they need (no Dapper dependency if unused) | More projects in the solution |
| `Guid` as the base `Id` | Ids can be generated outside the database and are safe across services | Larger indexes than `int` |
| Generic repository on top of EF Core | Same contract regardless of provider | EF Core already is a repository/UoW; extra layer must justify itself |

---

## Project Structure

```text
.
├── src/
│   ├── CommonDataUtils.Abstractions/         # Interfaces (repositories, Dapper, transactions, UoW)
│   ├── CommonDataUtils.Core/                 # Base entities
│   ├── CommonDataUtils.Dapper/               # Dapper implementation
│   ├── CommonDataUtils.DependencyInjection/  # Service registration
│   ├── CommonDataUtils.EntityFramework/      # EF Core implementation
│   ├── CommonDataUtils.Extensions/           # Helpers
│   └── CommonDataUtils.UnitOfWork/           # Unit of Work implementation
├── tests/
│   └── CommonDataUtils.Tests/                # xUnit tests
└── common-data-utils.sln
```

---

## Getting Started

### Prerequisites

- [.NET SDK 8.0+](https://dotnet.microsoft.com/download)

### Building

```bash
git clone https://github.com/jvitorsoaress/persisto-lib.git
cd persisto-lib
dotnet restore
dotnet build
dotnet test
```

> The solution does not build yet: the EF Core and Dapper NuGet packages and the project references between libraries are still missing. Fixing that is the first roadmap item.

---

## Roadmap

1. Add package references (EF Core, Dapper) and project references so the solution builds
2. Implement EF Core repositories and `ApplyAllConfigurations`
3. Implement the Dapper repository and transaction manager
4. Unit of Work sharing one connection/transaction between EF Core and Dapper
5. `IServiceCollection` extensions to register each provider
6. Tests (unit + integration with a real database) and CI
7. Publish NuGet packages

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

## Author

**João Vitor Soares**

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/jvitorsoaress)
