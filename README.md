# Software engineer roadmap

What I'd learn, and in what order, if I were starting again as a software engineer today. It leans towards the stack I work in every day (C#, .NET 10 LTS, ASP.NET Core, React, Azure), but the order and most of the advice carry over to any language.

This isn't a list of every technology you could learn. It's the shortest path I know from "I can write some code" to "I can design, build, ship and run a production system, and help other people do the same".

## How to use it

- **Go in order, but don't wait to be perfect.** Each stage ends with a checkpoint. When you can do what it says, move on. You will loop back.
- **Build something at every stage.** Every stage has a build. Reading docs without building is how people end up "knowing" ASP.NET Core and still not being able to ship an API.
- **Use the official docs first.** Most links here are to first-party docs (Microsoft Learn, MDN, react.dev). They're free, current and better than most courses.
- **Keep one project going.** The builds are designed to stack into one app: an API, then tests, then a frontend, then a pipeline, then production concerns. By the end you have a portfolio piece you can talk about in detail.

## The stages

| # | Stage | You're done when you can... |
|---|-------|-----------------------------|
| 1 | [Foundations](roadmap/01-foundations.md) | write, debug and commit a small C# program without a tutorial open |
| 2 | [Web APIs and data](roadmap/02-web-apis-and-data.md) | build a CRUD API with a real database, auth and sensible errors |
| 3 | [Testing and code quality](roadmap/03-testing-and-quality.md) | change your API confidently because the tests will tell you if you broke it |
| 4 | [Frontend](roadmap/04-frontend.md) | build a typed React UI that talks to your API |
| 5 | [Shipping and running it](roadmap/05-shipping.md) | push to `main` and have it tested, built and deployed, then see what it's doing in production |
| 6 | [Design and architecture](roadmap/06-design-and-architecture.md) | explain the trade-offs behind how your system is split up, and write them down |
| 7 | [Senior skills](roadmap/07-senior-skills.md) | find and fix a performance or security problem, and lead a piece of work end to end |

Rough timings, for someone putting in a few evenings a week: stages 1 to 3 take months, not weeks. Stages 6 and 7 never really finish.

## What I'd skip (for now)

- **Microservices.** Learn to build a well-structured monolith first. Stage 6 covers when splitting is worth it.
- **Kubernetes.** Run containers on a managed platform (Azure Container Apps, App Service) until you have a reason not to.
- **Chasing every framework.** Pick one backend stack and one frontend stack and go deep. Depth transfers; a shallow tour doesn't.
- **LeetCode grinding before you can build things.** Know your core data structures (stage 1), then practise algorithms when you're preparing for interviews that need them.

## Using AI tools while you learn

Coding assistants are part of the job now, and you should use them. But while you're learning a stage, write the code yourself first, then ask the tool to review it or explain what you missed. If the tool writes it and you can't explain every line, you've learned how to prompt, not how to build. Stage 7 has more on working with them well.

## Related

- [roadmap.sh](https://roadmap.sh/) has broad visual roadmaps, including [ASP.NET Core](https://roadmap.sh/aspnet-core) and [backend](https://roadmap.sh/backend). This repo is narrower and more opinionated, with a build at each step.
- [Microsoft Learn](https://learn.microsoft.com/en-us/training/) for free structured modules on .NET and Azure.

## Contributing

Found a dead link or a better resource? Open an issue or a PR. Please keep suggestions to things you've used yourself.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, share it, adapt it, just credit the source.
