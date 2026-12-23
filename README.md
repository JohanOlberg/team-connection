# Team Connection — Operational communication

A modular workplace communication system designed to help organisations publish procedural changes and track acknowledgment. It is inspired by practical operational communication challenges: employees need a consistent way to receive new instructions, and managers need visibility of whether those updates have been understood.

**Current status:** initial implementation of the Operational Updates module. The application is not yet deployed or integrated with an employer's systems.

## Current implementation

- OperationalUpdate domain entity and status value object.
- Application use cases for creating, updating and changing the status of operational updates.
- Repository interface and ASP.NET Core controller/DTO structure.
- Module-oriented directory structure.

Persistence, authentication, user groups, employee acknowledgment tracking and a React interface are planned.

## Technology and architectural decisions

| Decision | Rationale |
|---|---|
| C# and ASP.NET Core Web API | Provide a structured HTTP backend suited to business workflows and typed domain rules. |
| Modular business features | Keep operational updates separate from future communication modules, allowing each feature to evolve independently. |
| Domain entity and status value object | Represent operational updates and their lifecycle explicitly rather than spreading state transitions across controllers. |
| Application use cases and repository interface | Separate business workflows from data access and enable isolated testing as persistence is added. |
| HTTP DTOs | Keep API representations separate from internal domain models. |
| React and PostgreSQL (planned) | Provide a dedicated user interface and relational storage for acknowledgment and organizational relationships. |

## Source and roadmap

See [Operational Updates documentation](apps/api/Modules/UpdatesConnection/Feature/README.md) and [API source](apps/api).

Next milestones: complete CRUD and persistence, introduce users and teams, implement acknowledgment tracking, build an interface and add automated tests.

Team Connection is an independent product initiative using fictional examples. It is not an official product of, or affiliated with, any employer.

See the [delivery roadmap and milestone completion criteria](docs/ROADMAP.md).
