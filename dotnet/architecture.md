---
title: .NET architecture
updated: 2026-12-23
area: standards
source: claude
status: current
---

# .NET architecture

How [architecture.md](../architecture.md) looks in a .NET repo. **The layout below is required as written, folders and project names included, not just its spirit** (Christopher, 2026-11-12/13). The C# details (mappers, controllers, DI, tests) are in [csharp.md](csharp.md#architecture).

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


## Routes

Every route the host serves is a `public const string` in the Contract project, in one `Routes` class with a nested static class per controller or resource (`Routes.Priority`), each shaped alike: a `Base` constant plus short relative constants for its actions. The host uses them in `[Route]`, `[HttpPost]` and the like (attributes need constants); the Proxy uses them to build requests. A route with a parameter stays a template (`/v1/{model}`), with one small helper that fills it in. Add a constant only for a route the host serves or the Proxy calls (Christopher, 2026-11-15).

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
- [ ] TheConn: analyzers, architecture tests, an audit of the existing code with remediation stories, and the review step for [Intent over letter](../architecture.md#intent-over-letter-christopher-2026-12-03); the team's objective `architectural-integrity` (theconn `hosts/mithril/project-objectives.json`).
- [ ] Later: a `dotnet new` template that creates a repo with this layout, `Directory.Build.props` and the architecture tests.

