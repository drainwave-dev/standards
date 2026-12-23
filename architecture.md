---
title: Architecture standards
updated: 2026-12-23
area: standards
source: claude
status: current
---

# Architecture standards

How every Drainwave app is shaped, whatever the language or kind of app. Christopher set these on 2026-11-12 and 2026-11-13, from how he builds .NET APIs. **The layout below is required as written, folders and project names included, not just its spirit**; where a rule was Claude's pick, it says so. The C# details (project names, mappers, controllers, DI, tests) are in [csharp.md](csharp.md#architecture).

> [!note]
> **Which parts apply where** (Christopher, 2026-12-23): the principles and Intent over letter apply to every app. The layout, project names and architecture tests below are for .NET repos; JavaScript repos follow the shape in [javascript.md](javascript.md).

**The rule underneath everything:** the core doesn't know how it's reached, and the edge doesn't know how the core works.

## The layout

Every app has an **Edge** (how the outside world reaches it) and a **Core** (what it is and does). Dependencies point inward, at Domain. Folders and projects, with `<Product>` matching the product's casing (`Drainwave.TheConn`, `Drainwave.PetriDish`):

```
src/
  Edge/
    Drainwave.<Product>.Contract/
    Drainwave.<Product>.Api/        (or .Cli, .Worker, .Web: the host)
    Drainwave.<Product>.Proxy/      (only when other .NET code calls the host)
  Core/
    Drainwave.<Product>.Domain/
    Drainwave.<Product>.Application/   (or one per provider: .Application.GitHub, .Application.Files)
tests/
  Drainwave.<Product>.Architecture.Tests/
  Drainwave.<Product>.<Project>.Tests/   (one per src project)
```

The solution uses the same `Edge` and `Core` solution folders. The names are Edge and Core rather than Public and Private because "public" and "private" mean access modifiers in C#, and most Edge types are `internal` (Christopher, 2026-11-13).

```mermaid
flowchart LR
    subgraph Edge
        Contract
        Host["Host (Api, Cli, Worker, Web)"]
        Client["Proxy"]
    end
    subgraph Core
        Domain
        Application
    end
    Host --> Contract
    Host --> Domain
    Host -. "registration only" .-> Application
    Client --> Contract
    Application --> Domain
```

| Project | Holds | References |
|---|---|---|
| **Contract** | The outward shape: operations, routes or commands, DTOs | nothing |
| **Host** | Serves the contract: translates DTOs to Domain and back, calls the core, turns failures into the surface's error format | everything, but uses only what each part publishes |
| **Proxy** | A package other code uses to call the host | Contract only |
| **Domain** | The model, value objects, business rules, and **all orchestration**. Defines interfaces (ports) for what it needs from outside. One project; each business area is a folder and namespace inside it (`Domain/Delivery`, `Domain/Capacity`) | nothing |
| **Application** | Implements Domain's ports: persistence, files, email, outside systems. Exposes only a registration hook. When an app has more than one provider for something, or provider independence matters, one project per provider | Domain |

## Principles

1. **Domain references nothing.** It owns the model, the rules and the interfaces for what it needs.
2. **Orchestration lives in Domain.** When work needs more than one port or more than one step, a Domain service coordinates it. The host never does.
3. **Implementations don't talk to each other.** Each implementation in Application depends only on Domain, so each could be its own project, and is split out when that helps. No separate Infrastructure layer: implementing Domain's ports, persistence included, *is* Application's job.
4. **The core publishes almost nothing.** Application exposes only its registration hook; its types stay private. The host stays loosely coupled to it.
5. **Hosts are thin.** A host maps, delegates and translates errors, nothing else. Test: you could swap the host (API for CLI, say) without touching Domain or Application.
6. **Contract first, and it references nothing.** The contract is the promise to callers, so it can't drag dependencies onto them.
7. **Routes are constants in the Contract** (Christopher, 2026-11-15). Every route the host serves is a `public const string` in the Contract project, in one `Routes` class with a nested static class per controller or resource (`Routes.Priority`), each shaped alike: a `Base` constant plus short relative constants for its actions. The host uses them in `[Route]`, `[HttpPost]` and the like (attributes need constants); the Proxy uses them to build requests; nobody types a route string twice. A route with a parameter stays a template (`/v1/{model}`), with one small helper that fills it in. Add a constant only for a route the host serves or the Proxy calls.
8. **Primitives at the edge, value objects inside.** DTOs carry primitives; enums travel as strings. Mapping into Domain goes through value objects, which validate and translate (string to enum included).
9. **Outside systems stay outside.** None of a third party's types pass its adapter. Either wrap the system in its own API and call it through a client package, or give it its own contract and implement the port against that in Application.
10. **Semantic versioning, breaking changes rare.** One build versions everything together. A breaking change bumps the major version, and older contract versions can stay published and served side by side.
11. **Enforced by tests, not by trust.** Architecture tests fail the build when a reference or a public type breaks these rules.

## Intent over letter (Christopher, 2026-12-03)

Every rule here and in [csharp.md](csharp.md) exists to protect a design property: strong typing, explicit contracts, real separation of responsibilities. **Meeting a rule's letter while defeating its intent is a violation, not compliance.** A change that compiles, passes every test and every automated check can still be architecturally unacceptable, and reviewers block it as such.

Prefer compile-time guarantees over runtime conventions, explicit contracts over implicit assumptions, and genuine separation of responsibilities over superficial compliance. Indirection is not abstraction.

Circumventions found in TheConn (2026-11-15/16), each banned with its reason:

| Don't | Because | Do instead |
|---|---|---|
| Reflection to inspect request models or find handlers | Moves a contract the compiler could check into runtime | A strongly typed contract or explicit registration |
| Strings or runtime type-name matching to identify or dispatch commands | A rename silently changes the contract | A typed command identifier (enum, value object or type) and explicit dispatch |
| `nameof(...)` plus string manipulation to build an identifier (e.g. `DatasetActionCatalogue`'s `CommandName(nameof(SetPriorityHandler))`) | `nameof` checks the symbol exists, not the contract; renaming the class renames the wire name | Declare the identifier as its own typed constant, independent of class names |
| `object`, `dynamic`, `Dictionary<string, object>` or other generic bags in place of a model | Hides the shape from the compiler and readers | Model the data as records and value objects |
| Service locator (`IServiceProvider.GetService` outside the composition root) | Hides dependencies and defeats DI | Constructor injection |
| A class with no meaningful interface or boundary, or an interface that only mirrors one class | No seam where one is needed, or a seam with nothing behind it | Interfaces at real boundaries (Domain ports), concrete types elsewhere |
| `partial` classes to get under a file-size limit | Splitting a file doesn't split responsibilities | Split by responsibility into separate types |
| Primitives (`string`, `int`, `Guid`) for domain concepts | Lets wrong values and mix-ups compile | Value objects ([csharp.md](csharp.md#value-objects)) |
| External contracts derived from implementation details (class names, internal enums, storage shapes) | Internal refactors break callers | Contract types defined first, in Contract, and mapped to |

**Exceptions need a written justification.** An agent never introduces one on its own judgment. A legitimate exception is a suppression or comment with a `Justification` naming the reason and the issue where it was approved, and the reviewer checks it.

**Enforcement, in order of trust:** Roslyn analyzers that flag these patterns at build time; architecture tests for dependency direction, boundaries and conventions; then an architectural review that looks specifically for circumvention, unnecessary complexity, weakened type safety and superficial compliance (see [agents/reviewer.md](agents/reviewer.md#architectural-integrity)).

## By kind of project

Same core everywhere; only the edge changes.

| Kind | Contract | Host | Client |
|---|---|---|---|
| Web API | Endpoints (routes) and DTOs | Api | Proxy NuGet package |
| CLI tool | Commands, options and output DTOs | Cli | none, unless another tool scripts it |
| Worker or daemon | Messages, events, its config shape, and any status API it serves | Worker | Proxy, if it serves an API |
| Web or UI app | The view models it renders, or the API it calls | Web | none |
| Library (NuGet) | Its public API *is* the contract | none | none |

- Every app keeps the full layout, even a small one; only Proxy is optional.
- A **library** has no host: its public types are the contract, everything else is `internal`, and the same "references nothing it doesn't need" rule applies (no third-party dependencies, per [csharp.md](csharp.md#platform-and-dependencies)).
- An app with **two hosts** (an API plus a worker, say) shares one Domain and one Application. One program that both serves an API and runs a loop is one host (the Api, with the loop as a hosted service). *Claude's picks.*

## Architecture tests

Each repo has one architecture test project that checks the rules by reading assemblies, so a wrong reference fails CI before review. Written by hand with reflection, no third-party package (*Claude's pick*). The checks, at minimum:

- Contract and Domain reference no other project and no third-party package.
- Client references only Contract.
- Application references only Domain.
- Application's only public types are its registration hooks.
- No Application project references another; nothing references a provider project except the host's composition root.
- Nothing outside Application names a third-party system's types.
- Projects sit in the folders above with the names above.

When an existing repo moves to this layout, the architecture tests land first, with each current violation listed as a known exception; every move removes its own exceptions, and the list must end empty.

## Open items

- [ ] TheConn moves to this layout: request posted on theconn feature #1 (2026-11-13); plan in [projects/theconn-rebuild.md](https://github.com/drainwave-dev/red-book/blob/main/projects/theconn-rebuild.md#requirement-edgecore-layout-christopher-2026-11-13).
- [ ] TheConn: analyzers, architecture tests, an audit of the existing code with remediation stories, and the review step for [Intent over letter](#intent-over-letter-christopher-2026-12-03); the team's objective `architectural-integrity` (theconn `hosts/mithril/project-objectives.json`).
- [ ] Later: a `dotnet new` template that creates a repo with this layout, `Directory.Build.props` and the architecture tests.
