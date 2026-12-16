# 3. Testing and code quality

**Goal:** be able to change code without fear, and make your code easy for the next person to change.

[Back to the roadmap](../README.md) · Previous: [Web APIs and data](02-web-apis-and-data.md) · Next: [Frontend](04-frontend.md)

## Learn, in this order

1. **Unit tests.** xUnit (v3), Arrange/Act/Assert, testing behaviour rather than implementation. Test the logic that has decisions in it; don't write tests that just repeat the code.
2. **Integration tests.** For an API these give the most confidence per test. Spin up your app in memory with `WebApplicationFactory`, call it over HTTP, and assert on the response.
3. **Real dependencies in tests.** Use Testcontainers to run your actual database in Docker for integration tests. The EF Core in-memory provider behaves differently from a real database and will lie to you.
4. **Test doubles, sparingly.** Fakes and mocks for things you don't own and can't run (third-party APIs, the clock, email). If you're mocking your own repository to test your own service, ask whether an integration test would be simpler.
5. **Code quality tooling.** Turn on nullable reference types and warnings as errors, use the built-in .NET analyzers, and add an `.editorconfig` so formatting is never a code review topic.
6. **Refactoring.** Small steps with tests passing between them: extract method, rename, introduce parameter object, replace conditional with polymorphism (when it helps). Recognise the common smells.
7. **Code review.** Both sides: writing small PRs with a clear description, and reviewing for correctness and design rather than style.

## Build

Add tests to your API from stage 2:

- Unit tests for any domain logic with branches in it
- Integration tests for every endpoint's happy path and its main failure (not found, forbidden, invalid input)
- Testcontainers for the database
- `dotnet test` runs everything from a clean clone with only Docker installed

Then refactor something you're not happy with, using the tests as your safety net.

## Checkpoint

You can make a change to your API and know within a minute whether you broke anything, and a reviewer could read your PR without asking you what it's for.

## Resources

**Testing**
- [Testing in .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/)
- [Unit testing best practices](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)
- [xUnit.net v3: getting started](https://xunit.net/docs/getting-started/v3/getting-started)
- [Integration tests in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
- [Testcontainers for .NET](https://dotnet.testcontainers.org/)
- [Martin Fowler: The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)

**Quality and review**
- [Code analysis in .NET](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview)
- [Refactoring.Guru](https://refactoring.guru/refactoring) — catalogue of smells and refactorings with examples
- [Google's code review guide](https://google.github.io/eng-practices/review/) — short, and good for both author and reviewer
