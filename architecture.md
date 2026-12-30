---
title: Architecture standards
updated: 2026-12-30
area: standards
source: claude
status: current
---

# Architecture standards

How every Drainwave app is shaped, whatever the language or kind of app. Christopher set these on 2026-11-12 and 2026-11-13, from how he builds .NET APIs; on 2026-12-23 he split the concrete layout out per language. Where a rule was Claude's pick, it says so.

**The rule underneath everything:** the core doesn't know how it's reached, and the edge doesn't know how the core works.

## The layout

Every app has an **Edge** (how the outside world reaches it) and a **Core** (what it is and does). Dependencies point inward, at Domain:

| Part | Holds | Depends on |
|---|---|---|
| **Contract** (Edge) | The outward shape: operations, routes or commands, DTOs | nothing |
| **Host** (Edge) | Serves the contract: translates DTOs to Domain and back, calls the core, turns failures into the surface's error format; the composition root | everything, but uses only what each part publishes |
| **Client** (Edge) | A package or module other code uses to call the host (optional) | Contract only |
| **Domain** (Core) | The model, value objects, business rules, and **all orchestration**. Defines interfaces (ports) for what it needs from outside. Each business area is a folder inside it | nothing |
| **Application** (Core) | Implements Domain's ports: persistence, files, email, outside systems. Exposes only a registration hook. One part per provider when there is more than one | Domain |

The concrete layout, with folder and project names, is set per language and is required as written: [dotnet/architecture.md](dotnet/architecture.md) (.NET projects), [javascript/javascript.md](javascript/javascript.md#shape) (TypeScript and Node folders).

## Principles

1. **Domain references nothing.** It owns the model, the rules and the interfaces for what it needs.
2. **Orchestration lives in Domain.** When work needs more than one port or more than one step, a Domain service coordinates it. The host never does.
3. **Implementations don't talk to each other.** Each implementation in Application depends only on Domain, so each could be its own project, and is split out when that helps. No separate Infrastructure layer: implementing Domain's ports, persistence included, *is* Application's job.
4. **The core publishes almost nothing.** Application exposes only its registration hook; its types stay private. The host stays loosely coupled to it.
5. **Hosts are thin.** A host maps, delegates and translates errors, nothing else. Test: you could swap the host (API for CLI, say) without touching Domain or Application.
6. **Contract first, and it references nothing.** The contract is the promise to callers, so it can't drag dependencies onto them.
7. **Routes are constants in the Contract** (Christopher, 2026-11-15). Every route the host serves is a named constant in one place in the Contract, grouped per resource, used by the host to serve it and by the client to call it; nobody types a route string twice. A route with a parameter stays a template with one small helper that fills it in. How that looks per language: [dotnet/architecture.md](dotnet/architecture.md), [javascript/javascript.md](javascript/javascript.md).
8. **Primitives at the edge, value objects inside.** DTOs carry primitives; enums travel as strings. Mapping into Domain goes through value objects, which validate and translate (string to enum included).
9. **Outside systems stay outside.** None of a third party's types pass its adapter. Either wrap the system in its own API and call it through a client package, or give it its own contract and implement the port against that in Application.
10. **Semantic versioning, breaking changes rare.** One build versions everything together. A breaking change bumps the major version, and older contract versions can stay published and served side by side.
11. **Enforced by tests, not by trust.** Architecture tests fail the build when a reference or a public type breaks these rules.

## Repository independence (Christopher, 2026-12-30)

The same separation applies between repositories as within an app. **Depend on the contract, not on another repository or its implementation.**

1. **Independent lifecycle.** Each repository builds, runs its ordinary tests, versions and releases independently, using declared tools and published dependencies. Its normal build, test and release paths must not need another application's source checkout, local paths, deployment, credentials or consumer-specific tooling. A runtime integration may require an external service, but only through its public contract.
2. **Explicit, versioned interfaces.** Apps communicate through documented public APIs, commands, events or data schemas with defined version and compatibility rules. Consumers use supported versions and providers preserve compatibility or introduce a new contract version for breaking changes. A shared library is consumed as a versioned public package, not by reaching into a sibling checkout or importing internal source. Existing language-specific dependency restrictions still apply.
3. **Providers are consumer-agnostic.** A provider exposes capabilities without knowing which specific products use them. Consumers may know the public contract they use, but not the provider's internals. Host/deployment configuration may name and compose concrete products; the reusable product code does not hard-code that composition.
4. **Test ownership follows behavior.** A provider tests its public contract using controlled inputs and outputs; a consumer tests its own behavior using representative contract data or a controlled provider. UI rendering, deployment and configuration tests belong to the repo that owns them. End-to-end tests across products belong at the composition boundary, in an explicitly configured integration suite; they must not make an individual repo's ordinary tests depend on another checkout. A cross-repo objective does not change this ownership.
5. **Documentation is not a dependency.** READMEs, examples and getting-started guides may link to or recommend companion products, including an optional integration walkthrough. The standalone getting-started path remains usable without those products. A name or link in documentation, work tracking or operator-supplied configuration is not an architectural violation; turning it into a required implementation, build or test dependency is.

**Enforcement:** architecture checks and clean-checkout CI verify independent build/test paths and dependency direction; reviewers check the public contract, compatibility, test ownership and any cross-repo prerequisites. Do not enforce this by banning product names in prose or configuration; enforce the actual dependency boundary.

Example: a service publishes versioned status data without knowing which dashboards read it. Its tests verify the status contract. Each dashboard tests its rendering and integration against that contract in its own repo. Its README may recommend a dashboard, but it does not require that dashboard or its rendering tools.

## Intent over letter (Christopher, 2026-12-03)

Every rule here, in [principles.md](principles.md) and in each language's file exists to protect a design property: strong typing, explicit contracts, real separation of responsibilities. **Meeting a rule's letter while defeating its intent is a violation, not compliance.** A change that compiles, passes every test and every automated check can still be architecturally unacceptable, and reviewers block it as such.

Prefer compile-time guarantees over runtime conventions, explicit contracts over implicit assumptions, and genuine separation of responsibilities over superficial compliance. Indirection is not abstraction.

Circumventions found in TheConn (C#, 2026-11-15/16), each banned with its reason. The same intent bans their equivalents in every language; each language's file names its own forms:

| Don't | Because | Do instead |
|---|---|---|
| Reflection to inspect request models or find handlers | Moves a contract the compiler could check into runtime | A strongly typed contract or explicit registration |
| Strings or runtime type-name matching to identify or dispatch commands | A rename silently changes the contract | A typed command identifier (enum, value object or type) and explicit dispatch |
| `nameof(...)` plus string manipulation to build an identifier (e.g. `DatasetActionCatalogue`'s `CommandName(nameof(SetPriorityHandler))`) | `nameof` checks the symbol exists, not the contract; renaming the class renames the wire name | Declare the identifier as its own typed constant, independent of class names |
| `object`, `dynamic`, `Dictionary<string, object>` or other generic bags in place of a model | Hides the shape from the compiler and readers | Model the data as records and value objects |
| Service locator (`IServiceProvider.GetService` outside the composition root) | Hides dependencies and defeats DI | Constructor injection |
| A class with no meaningful interface or boundary, or an interface that only mirrors one class | No seam where one is needed, or a seam with nothing behind it | Interfaces at real boundaries (Domain ports), concrete types elsewhere |
| `partial` classes to get under a file-size limit | Splitting a file doesn't split responsibilities | Split by responsibility into separate types |
| Primitives (`string`, `int`, `Guid`) for domain concepts | Lets wrong values and mix-ups compile | Value objects ([principles.md](principles.md)) |
| External contracts derived from implementation details (class names, internal enums, storage shapes) | Internal refactors break callers | Contract types defined first, in Contract, and mapped to |

**Exceptions need a written justification.** An agent never introduces one on its own judgment. A legitimate exception is a suppression or comment with a `Justification` naming the reason and the issue where it was approved, and the reviewer checks it.

**Enforcement, in order of trust:** the language's analyzers or lint rules that flag these patterns at build time (Roslyn for .NET, ESLint and the type checker for TypeScript); architecture tests for dependency direction, boundaries and conventions; then an architectural review that looks specifically for circumvention, unnecessary complexity, weakened type safety and superficial compliance (see [agents/reviewer.md](agents/reviewer.md#architectural-integrity)).

## By kind of project

Same core everywhere; only the edge changes.

| Kind | Contract | Host | Client |
|---|---|---|---|
| Web API | Endpoints (routes) and DTOs | Api | Client package |
| CLI tool | Commands, options and output DTOs | Cli | none, unless another tool scripts it |
| Worker or daemon | Messages, events, its config shape, and any status API it serves | Worker | Client, if it serves an API |
| Web or UI app | The view models it renders, or the API it calls | Web | none |
| Library | Its public API *is* the contract | none | none |

- Every app keeps the full layout, even a small one; only the Client is optional.
- A **library** has no host: its public types are the contract, everything else stays private to it, and the same "references nothing it doesn't need" rule applies (no third-party runtime dependencies, per [principles.md](principles.md)).
- An app with **two hosts** (an API plus a worker, say) shares one Domain and one Application. One program that both serves an API and runs a loop is one host (the Api, with the loop as a hosted service). *Claude's picks.*

## Architecture tests

Each repo has a test that checks these rules from the code itself, so a wrong dependency fails CI before review. At minimum: Contract and Domain depend on nothing; the Client depends only on Contract; Application depends only on Domain and exposes only its registration hook; no Application part depends on another; nothing outside Application names a third-party system's types; parts sit where the language's layout puts them. How each language does it is in its file.

When an existing repo moves to this layout, the architecture tests land first, with each current violation listed as a known exception; every move removes its own exceptions, and the list must end empty.
