# 2. Web APIs and data

**Goal:** build an HTTP API backed by a real database, with authentication, validation and errors that a client can actually use.

[Back to the roadmap](../README.md) · Previous: [Foundations](01-foundations.md) · Next: [Testing and code quality](03-testing-and-quality.md)

## Learn, in this order

1. **ASP.NET Core basics.** Start with minimal APIs: routing, binding route/query/body parameters, returning typed results. Learn controllers too; you'll meet both in real codebases.
2. **The host and its plumbing.** Dependency injection (and the three lifetimes, and why injecting a scoped service into a singleton bites you), configuration and the options pattern, logging, and the middleware pipeline. Most "weird" ASP.NET Core bugs are one of these.
3. **SQL before ORMs.** Learn to write `SELECT` with `JOIN`s, `GROUP BY`, and understand primary keys, foreign keys and indexes. Then learn why a query is slow by reading its execution plan. Postgres or SQL Server, either is fine.
4. **EF Core.** DbContext, migrations, relationships, `AsNoTracking`, projecting to DTOs with `Select`, and spotting N+1 queries. Look at the SQL it generates (log it) until you can predict it.
5. **API design.** Resource naming, correct status codes, pagination (and why cursor pagination beats offset on big tables), idempotency for `PUT`/`DELETE`, versioning. Return [Problem Details](https://www.rfc-editor.org/rfc/rfc9457) for errors so clients get a consistent shape.
6. **Validation and errors.** Validate at the edge, return `400` with field errors, never leak stack traces. Use a global exception handler, not `try`/`catch` in every endpoint.
7. **OpenAPI.** ASP.NET Core generates the OpenAPI document itself now (`Microsoft.AspNetCore.OpenApi`); add a UI such as Scalar to browse it. Treat the document as your contract.
8. **Authentication and authorisation.** Cookies vs tokens, JWT bearer auth, OAuth 2.0 and OpenID Connect at a conceptual level (who issues the token, who validates it), then policy-based authorisation. Don't build your own identity system for production; use an identity provider.
9. **Calling other services.** `IHttpClientFactory` (never `new HttpClient()` per request), timeouts, and handling failure.
10. **Background work.** `BackgroundService` for jobs that shouldn't block a request.

## Build

The backend for your main project: an API for something with at least three related entities (for example a reading list with users, books and reviews).

- CRUD endpoints with pagination and filtering
- EF Core with migrations against SQL Server or Postgres (run it in Docker, or SQL LocalDB on Windows)
- Validation with field-level errors and Problem Details for everything else
- JWT auth, with at least one endpoint only the owner of a resource can change
- An OpenAPI document and a UI to try it

## Checkpoint

You can explain what happens between a request arriving and a response leaving your API, read the SQL EF Core produced for an endpoint, and say why it is or isn't efficient.

## Resources

**ASP.NET Core**
- [APIs overview: minimal APIs and controllers](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/apis)
- [Tutorial: create a minimal API](https://learn.microsoft.com/en-us/aspnet/core/tutorials/min-web-api)
- [Dependency injection](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)
- [Configuration](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/) and [the options pattern](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options)
- [Middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/)
- [Handle errors in ASP.NET Core APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling-api)
- [OpenAPI support in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/overview) and [Scalar](https://github.com/scalar/scalar) for the UI
- [IHttpClientFactory](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/http-requests)
- [Background tasks with hosted services](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services)

**Data**
- [SQLBolt](https://sqlbolt.com/) — interactive SQL lessons, about an afternoon
- [Use The Index, Luke](https://use-the-index-luke.com/) — the best free explanation of indexes I know
- [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [EF Core documentation](https://learn.microsoft.com/en-us/ef/core/) and especially [EF Core performance](https://learn.microsoft.com/en-us/ef/core/performance/)

**API design and security**
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines) — opinionated, useful for the arguments you'll have anyway
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [ASP.NET Core authentication overview](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/)
- [Configure JWT bearer authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication)
- [OAuth 2.0 simplified](https://www.oauth.com/) — the clearest walk-through of the flows
