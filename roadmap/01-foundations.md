# 1. Foundations

**Goal:** be comfortable in one language, your editor, the terminal and Git, so the tools stop getting in the way.

[Back to the roadmap](../README.md) · Next: [Web APIs and data](02-web-apis-and-data.md)

## Learn, in this order

1. **One language, properly.** I'd pick C#: it's statically typed, fast, well documented, and used for everything from APIs to games. Cover types, classes and records, interfaces, generics, collections, LINQ, exceptions, and nullable reference types.
2. **async/await.** Almost all real .NET code is asynchronous. Understand what `await` actually does, why you shouldn't block on async code (`.Result`, `.Wait()`), and how `CancellationToken` flows through a call.
3. **Your tools.** Pick an IDE (Visual Studio, Rider or VS Code with C# Dev Kit) and learn to use the debugger: breakpoints, conditional breakpoints, stepping, watching variables, reading a stack trace. Debugging well is worth more than any framework.
4. **The command line.** Navigate, search files, pipe output, run `dotnet` commands. You'll live here when things go wrong on a server.
5. **Git.** Commit, branch, merge, rebase, resolve conflicts, and read history (`git log`, `git blame`). Learn how it works underneath (commits as snapshots, branches as pointers) and the commands stop being scary.
6. **Core data structures.** Arrays and lists, dictionaries/hash maps, sets, queues, stacks, trees. Know what each is good at and its rough cost (Big O). You don't need to implement a red-black tree; you need to know why a `Dictionary` lookup beats searching a `List`.
7. **How the web works.** HTTP requests and responses, methods, status codes, headers, cookies, DNS, TLS. Open your browser's network tab and watch it happen.

## Build

A command-line tool that does something you actually want: a file renamer, an expense tracker that reads a CSV, a tool that calls a public API and summarises the result. Requirements:

- Reads input (arguments or a file), handles bad input without crashing
- Uses `async` for any I/O
- Lives in a Git repo with small, well-described commits
- Has a README that says what it does and how to run it

## Checkpoint

You can write and debug a small program without a tutorial open, explain what `await` does, and fix a merge conflict without panicking.

## Resources

**C# and .NET**
- [A tour of the C# language](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/) — the official starting point
- [What's new in .NET 10](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/overview) and [C# 14](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14) — so you learn current syntax, not 2015's. .NET 10 is the long-term support release; [.NET 11](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview) is newer but only supported for 24 months, against 36 for LTS.
- [Exercism C# track](https://exercism.org/tracks/csharp) — free practice exercises with mentoring
- [LINQ overview](https://learn.microsoft.com/en-us/dotnet/csharp/linq/)
- [Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/null-safety/nullable-reference-types)

**async/await**
- [Asynchronous programming with async and await](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
- [David Fowler's async guidance](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/AsyncGuidance.md) — the do and don't list I still point people at

**Tools**
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) — shell, editors, Git, debugging; the course I wish I'd had
- [Debugger feature tour (Visual Studio)](https://learn.microsoft.com/en-us/visualstudio/debugger/debugger-feature-tour)
- [Pro Git](https://git-scm.com/book/en/v2) — free, and the "Git Internals" chapter is what makes it all click
- [Learn Git Branching](https://learngitbranching.js.org/) — interactive and visual

**How the web works**
- [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN: HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
