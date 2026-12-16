# 7. Senior skills

**Goal:** go from someone who delivers tickets well to someone who makes the team and the system better.

[Back to the roadmap](../README.md) · Previous: [Design and architecture](06-design-and-architecture.md)

None of these are "later" skills; start them whenever you can. But they're what separates senior engineers from people who've just been around a long time.

## Learn

1. **Security as a habit.** Know the OWASP Top 10 well enough to spot them in a code review: broken access control above all, plus injection, misconfiguration and vulnerable dependencies. Keep dependencies patched (Dependabot, `dotnet list package --vulnerable`), and threat-model new features by asking "how could this be abused?".
2. **Performance, measured.** Profile before you optimise. Use BenchmarkDotNet for micro-benchmarks, `dotnet-counters` and `dotnet-trace` for a running app, and your tracing from stage 5 for where time goes across services. Understand allocations and the garbage collector enough to know when they matter. Most real wins are fewer database round trips and better indexes, not clever code.
3. **Reading code.** Get good at finding your way around a large unfamiliar codebase: start from an entry point, follow a request through, read the tests. Read the source of libraries you use; the ASP.NET Core repo is a good place to learn.
4. **Working with AI coding tools.** Use them for the parts they're good at (boilerplate, exploring an unfamiliar API, first drafts of tests, explaining code) and review their output as you would a junior colleague's PR. Give them context: the conventions, the constraints, the tests to pass. You're still accountable for every line that ships.
5. **Writing.** Design docs, PR descriptions, incident write-ups and ADRs. Lead with the conclusion, keep it short, and write for the person who reads it in a year.
6. **Scoping and estimating.** Break work into pieces that each ship something, spot the risky unknowns and tackle them first, and give ranges rather than single dates.
7. **Making others better.** Thorough, kind code reviews. Pairing. Explaining the why, not just the what. Unblocking people is often the highest-leverage thing you can do.
8. **Understanding the business.** Know why the thing you're building matters and who it's for. The best technical decision is often to build less.

## Build

- Run a security review of your main project against the OWASP Top 10 and the ASVS checklist, and fix what you find
- Find the slowest endpoint in your app, profile it, fix it, and write up before and after numbers
- Write a one-page design doc for a feature before building it, and ask someone to review it
- Make a contribution to an open-source project you use, even if it's docs

## Checkpoint

You can lead a feature from a vague idea to production: clarify the problem, write the design, split the work, review others' code, ship it, and measure whether it worked.

## Resources

**Security**
- [OWASP Top 10 (2025)](https://top10.owasp.org/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — practical, specific guidance, including a [.NET cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/DotNet_Security_Cheat_Sheet.html)
- [OWASP ASVS](https://asvs.owasp.org/) — a checklist for reviewing an application
- [ASP.NET Core security overview](https://learn.microsoft.com/en-us/aspnet/core/security/)

**Performance**
- [BenchmarkDotNet](https://benchmarkdotnet.org/)
- [.NET diagnostics tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/)
- [ASP.NET Core performance best practices](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices)
- [Garbage collection fundamentals](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)
- Stephen Toub's yearly "Performance improvements in .NET" posts on the [.NET blog](https://devblogs.microsoft.com/dotnet/) — long, but the best way to learn how the runtime really behaves

**Working with people and on the business**
- [StaffEng guides](https://staffeng.com/guides/) — what senior and staff engineers actually do
- *The Pragmatic Programmer* (20th anniversary edition) by David Thomas and Andrew Hunt
- *Accelerate* by Nicole Forsgren, Jez Humble and Gene Kim — the research behind good delivery practices
- [Google's technical writing courses](https://developers.google.com/tech-writing) — free and short
