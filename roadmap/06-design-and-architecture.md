# 6. Design and architecture

**Goal:** make structural decisions on purpose, understand the trade-offs, and be able to explain them to other people.

[Back to the roadmap](../README.md) · Previous: [Shipping and running it](05-shipping.md) · Next: [Senior skills](07-senior-skills.md)

## Learn, in this order

1. **Design at the code level.** Cohesion and coupling first; they explain most of SOLID. Deep modules with simple interfaces. Prefer composition. Know a handful of patterns (strategy, decorator, factory, adapter) well enough to spot when one fits, and when it's ceremony.
2. **Structuring an application.** Layered vs vertical slices vs clean/onion architecture. Each solves a real problem and each adds cost; pick based on the size of the domain, not a template. Organise by feature before you organise by technical layer.
3. **The modular monolith.** One deployable, with clear module boundaries enforced in code. It gets you most of the benefits people want from microservices without the distributed systems problems.
4. **Domain-driven design, the useful parts.** Ubiquitous language, bounded contexts, aggregates as consistency boundaries. Strategic DDD (where the boundaries go) matters more than the tactical patterns.
5. **Caching.** In-memory vs distributed, cache-aside, expiry and invalidation, stampedes. In .NET, `HybridCache` handles the two-level case and stampede protection for you.
6. **Messaging and async workflows.** Queues vs topics, at-least-once delivery and idempotent consumers, the outbox pattern, eventual consistency. Know when a message queue makes things simpler and when it just moves the problem.
7. **Resilience.** Timeouts, retries with backoff and jitter, circuit breakers, rate limiting, bulkheads. Retries without timeouts and idempotency make outages worse.
8. **Distributed systems basics.** Latency, partial failure, consistency trade-offs (CAP in practice), replication, partitioning and choosing a shard key.
9. **Microservices, and when not to.** Service boundaries should follow business capabilities and team ownership. Most teams should start with a monolith and split when a specific pressure (scaling, deployment independence, team size) justifies it.
10. **System design.** Work through designing systems end to end: requirements, rough capacity numbers, data model, API, then scaling the bottleneck. Practise drawing and explaining it.
11. **Writing decisions down.** Architecture Decision Records: a short note of the context, the decision and the consequences. Future you will thank you.

## Build

Pick two:

- Split your main project into a modular monolith with at least two modules that only talk through public interfaces, and a test that fails if one reaches into another's internals
- Add a feature that's naturally asynchronous (email notifications, an import job) using a queue, an idempotent consumer and the outbox pattern
- Add caching to your hottest endpoint with `HybridCache`, and measure the difference
- Add resilience to an outbound HTTP call, then prove it works by making the dependency fail
- Write three ADRs for decisions you've already made in the project

## Checkpoint

You can sketch your system on a whiteboard, explain why it's split the way it is, name what you'd change at ten times the load, and point to where those decisions are written down.

## Resources

**Design**
- *A Philosophy of Software Design* by John Ousterhout — short and changes how you think about complexity
- [Refactoring.Guru: design patterns](https://refactoring.guru/design-patterns)
- [Martin Fowler: Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) and [Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler: Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)

**.NET and Azure architecture**
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) — reference architectures and the [cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) catalogue
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [eShop reference application](https://github.com/dotnet/eShop) — Microsoft's sample of a modern distributed .NET app
- [HybridCache in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)
- [Build resilient HTTP apps](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)
- [Rate limiting middleware](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit)

**Distributed systems and system design**
- *Designing Data-Intensive Applications* by Martin Kleppmann — the book to read if you only read one on this
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) — the vocabulary of messaging
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Architecture Decision Records](https://adr.github.io/)
