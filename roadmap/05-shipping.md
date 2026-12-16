# 5. Shipping and running it

**Goal:** get your code from `git push` to production automatically, and know what it's doing once it's there.

[Back to the roadmap](../README.md) · Previous: [Frontend](04-frontend.md) · Next: [Design and architecture](06-design-and-architecture.md)

## Learn, in this order

1. **Containers.** What an image and a container are, writing a Dockerfile (multi-stage builds), and Docker Compose for running your app with its database locally. Note that the .NET SDK can build a container image without a Dockerfile (`dotnet publish /t:PublishContainer`).
2. **CI.** A GitHub Actions workflow that restores, builds and runs every test on each pull request. Make the pipeline the thing that decides whether code can merge.
3. **CD.** Deploy automatically from `main`. Learn environments, secrets, and how to roll back.
4. **One cloud, properly.** I'd pick Azure for a .NET stack. Start with App Service or Container Apps (managed, no cluster to look after), Azure SQL or Postgres Flexible Server, Key Vault for secrets, and managed identity so your app has no connection-string passwords at all.
5. **Infrastructure as code.** Define your cloud resources in Bicep or Terraform so environments are reproducible and changes are reviewed like code.
6. **Configuration and secrets.** Twelve-factor config: the same build artifact runs in every environment, with settings from the environment. Secrets never go in Git.
7. **Observability.** Structured logs, metrics and distributed traces, using OpenTelemetry. Add health checks. Learn to answer "why was that request slow?" from the data rather than by guessing.
8. **Aspire for local orchestration.** Aspire runs your API, frontend, database and other dependencies together locally with a dashboard for logs, traces and metrics. It's the quickest way to see observability working.
9. **Running it.** Alerts that fire on symptoms users feel (error rate, latency), not every CPU blip. A simple runbook. Blameless write-ups when things break.

## Build

Ship your main project:

- Dockerfile or SDK container publish, and a Compose file (or Aspire app host) that runs everything locally with one command
- GitHub Actions: build and test on every PR; deploy on merge to `main`
- Infrastructure defined in Bicep or Terraform
- Secrets in Key Vault, accessed with managed identity
- OpenTelemetry traces and logs going somewhere you can query, plus a health check endpoint
- One alert that would tell you if the site was broken

## Checkpoint

A teammate could merge a PR and have it live in minutes without asking you anything, and when a user reports a slow page, you can find the slow request and see why.

## Resources

**Containers and CI/CD**
- [Docker: learn](https://docs.docker.com/learn/)
- [Containerise a .NET app with dotnet publish](https://learn.microsoft.com/en-us/dotnet/core/containers/sdk-publish)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Building and testing .NET with GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/net)

**Cloud and infrastructure**
- [Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview)
- [Quickstart: deploy an ASP.NET app to App Service](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore)
- [Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) or [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [The Twelve-Factor App](https://12factor.net/)

**Observability and operations**
- [OpenTelemetry for .NET](https://opentelemetry.io/docs/languages/dotnet/)
- [.NET observability with OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel)
- [Health checks in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)
- [Aspire](https://aspire.dev/)
- [Google SRE books](https://sre.google/books/) — free; start with the chapters on monitoring and postmortems
- [DORA research](https://dora.dev/) — the evidence for why small, frequent deploys are safer
