---
title: Principles for every language
updated: 2026-12-30
area: standards
source: claude
status: current
---

# Principles for every language

What Christopher's standards protect, whatever the language (Christopher, 2026-12-23: the C# rules are these ideas in C#; other languages carry the same ideas in their own idiom). Each language's file says how they look there: [.NET](dotnet/csharp.md), [TypeScript and Node](javascript/javascript.md), [Python](python/README.md).

1. **Intent over letter.** Code that meets a rule's letter while defeating its intent is a violation, even when everything builds and passes ([architecture.md](architecture.md#intent-over-letter-christopher-2026-12-03)).
2. **The core doesn't know how it's reached; the edge doesn't know how the core works.** Edge and Core, dependencies pointing inward, enforced by a test ([architecture.md](architecture.md)).
3. **Domain concepts get real types.** IDs, emails, money, statuses: value objects that normalize and validate, never bare primitives. Untrusted input is parsed into them once, at the edge.
4. **Expected failures are values.** Not found, invalid, conflict, not allowed come back as a result the caller must handle, listing every problem. Exceptions are for bugs, caught once at the edge.
5. **Small units with one job.** About 200 lines at most; split rather than grow, and never split a file just to dodge the limit.
6. **Dependencies are explicit.** Passed in, never reached for: no service locators, singletons or hidden globals. One composition root per entry point, and only it reads configuration.
7. **The core never touches the outside world directly.** No real clock, randomness, network, files or console in the core; they come in through ports, so tests control them.
8. **No magic values.** Every literal with meaning is a named constant in the narrowest scope that works.
9. **Minimal visibility.** Expose only what another part uses.
10. **Names say what a thing is.** No abbreviations beyond the universal ones; a role's name carries its role (Repository, Service, Mapper).
11. **Few dependencies.** The platform first; a package only for real value, written down. Libraries ship with none.
12. **The implementer writes the tests**, in the same PR: one behavior per test, Arrange/Act/Assert, fakes only at the boundaries, builders for test data. System tests are the tester's.
13. **Tests have no temporal dependencies.** A test never relies on what ran before it, what runs beside it, or how long something takes (Christopher, 2026-12-30: "Tests should never be interdependent or depend on timing", "No temporal dependencies"). Each makes its own data, files and output, so it passes alone, in any order and next to any other. A sleep, a retry or "run this one by itself" hides the dependency; it doesn't remove it.
14. **Never log secrets or personal data.**

## Which standards a repo follows

Every repo follows the files at the root of this repo (these principles, [architecture.md](architecture.md), [agent-workflow.md](agent-workflow.md), [business-questions.md](business-questions.md)) plus the folder for each language it contains:

| Folder | The repo has |
|---|---|
| [dotnet/](dotnet/csharp.md) | a `*.csproj`, `*.sln` or `*.slnx` |
| [javascript/](javascript/javascript.md) | a `package.json` |
| [python/](python/README.md) | a `pyproject.toml` or `requirements.txt` |

A file named `.standards` at the repo root overrides the detection: one folder name per line (`dotnet`, `javascript`). Never apply one language's rules to code in another (Christopher, 2026-12-23).
