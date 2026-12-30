---
title: TypeScript and Node standards
updated: 2026-12-30
area: standards
source: claude
status: current
---

# TypeScript and Node standards

The rules for Drainwave repos in the JavaScript world: Node services and tools, Cloudflare Workers and browser pages, written in **strict TypeScript** (Christopher, 2026-12-23). They are Christopher's [C# standards](../dotnet/csharp.md) reborn for TypeScript (Christopher, 2026-12-23): the same intent (strong types for domain concepts, expected failures as values, small single-job units, explicit dependencies, no magic values, disciplined tests), tailored to what matters most there: the type checker catches only what the types say, and anything from outside is untyped until it's parsed. Where a rule was Claude's pick, it says so. The shared rules in [principles.md](../principles.md) and [architecture.md](../architecture.md) apply too.

## Platform and dependencies

- **Current Node LTS** for anything that runs on Node, declared in `package.json` `engines`. A Worker or a page targets the platform it runs on.
- **ES modules only** (`"type": "module"`), no CommonJS.
- **Strict TypeScript.** `.ts` source with `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and `noImplicitOverride` on; `tsc --noEmit` runs in `npm run lint`, and a type error fails the build like a nullable warning in C#. No `any`, no `as` casts (`as const` is fine), no non-null `!`, no `@ts-ignore` or `@ts-expect-error` to get past a check.
- **Erasable syntax only** (`erasableSyntaxOnly`, `verbatimModuleSyntax`), so Node runs the `.ts` files directly with its built-in type stripping, stable since Node 24.12, and apps and tests need no build step. No `enum`, no `namespace` with code, no parameter properties, no decorators; `import type` for types; imports name the `.ts` file. A library published to npm compiles to JavaScript with `tsc`; a Worker uses its platform's bundler.
- **Platform first.** The standard library and web platform (`fetch`, `URL`, `crypto`, `structuredClone`, `node:test`) before any package. A **runtime** package needs real value over the platform, written in the PR. **Libraries ship with no runtime dependencies.** Dev tools (ESLint, TypeScript for checking) are fine; they don't ship.
- **Dependency hygiene:** exact versions (`save-exact`), the lock file committed, `npm ci` in CI, `npm audit --audit-level=high` in CI.
- **No UI framework** unless it earns its place, written in the PR: HTML, CSS and small modules first.

## Shape

Same Edge and Core as every Drainwave app ([architecture.md](../architecture.md)), as folders:

```
src/
  edge/
    contract/      routes and request/response types, shared by host and client
    host/          entry point (server.ts, worker.ts, cli.ts, page.ts), handlers, mappers, composition root
    client/        only when other code calls the host: a small fetch client built on contract/
  core/
    domain/        value objects, models, rules, all orchestration, ports (interfaces for what it needs)
    application/   implementations of domain's ports, one folder per provider (github/, files/)
tests/             mirrors src/; plus tests/architecture.test.ts and tests/system/
```

- **Imports point inward.** `domain` imports nothing outside `domain`. `application` imports only `domain`. `host` wires everything in its composition root and otherwise uses only what each part exports. `contract` imports nothing.
- **An architecture test enforces it**: `tests/architecture.test.ts` reads every `import` under `src/` and fails on a wrong direction. Hand-written, no package. *Claude's pick.*
- **Group by business area inside a layer** (`domain/board/`, `domain/sessions/`), with a `kernel/` area for what several areas share. No folder per kind of file: in TypeScript the file name says the kind (below).
- Small tools and libraries use as few folders as the code needs, keeping the same direction.

## Values and types

Types vanish at runtime, so data from outside is untyped until it's parsed, and a plain `string` accepts any string.

- **Domain concepts are value objects**, aggressively: every ID, email, money amount, status, count with a meaning. A primitive is fine only for something with no domain meaning.
- **A single-value concept is a branded type** (`type EmailAddress = Brand<string, 'EmailAddress'>`), so one can't be passed for another or for a plain string. Its module exports:
  - `parseEmailAddress(raw: unknown): Result<EmailAddress>` for untrusted input (a request, a file, env, an outside API): normalizes, validates and returns every error.
  - `emailAddress(value: string): EmailAddress` for trusted input (constants, stored data, tests): normalizes, validates and **throws** on a bad value.
  - Operations as functions on it (`addMoney(a, b)`), returning new values.
- **A value object with several fields** is a `readonly` type built the same two ways, frozen with `Object.freeze`; a small class with `#private` fields only when it needs behavior and `instanceof`.
- Going back out is free: a branded string is still a string.
- **Parse, don't validate, at the edge.** Untrusted data becomes value objects in the host's mappers, once. The core receives values it can trust and never re-checks shapes.
- **Closed sets of values are string unions**, with an `as const` object when the values are needed at runtime (`export const STORY_PHASE = { ready: 'ready', ... } as const;`), parsed like any value object when they come from outside. No TypeScript `enum`.
- **Immutability by default:** `readonly` properties and `ReadonlyArray`, `const` always (`let` only when reassigned, never `var`), never mutate an argument, return new objects and arrays, freeze config and constants.
- **Money** in integer minor units (cents) or a money value object, never floating-point dollars. **Time** as `Date` only at the edges; a points-in-time value object inside if the domain needs more.
- `===` always; no truthiness checks on values that can be `0` or `''`.

```ts
import type { Brand } from '../kernel/brand.ts';
import { ok, fail, type Result } from '../kernel/result.ts';
import { BOARD_ERRORS } from './board-errors.ts';

const MAX_LENGTH = 254;
const SHAPE = /^[^@\s]+@[^@\s]+\.[^@\s]+$/;

/** An email address, trimmed and lowercased. */
export type EmailAddress = Brand<string, 'EmailAddress'>;

/** Parses untrusted input into an email address, or every reason it isn't one. */
export function parseEmailAddress(raw: unknown): Result<EmailAddress> {
  const normalized = normalize(raw);
  return isValid(normalized) ? ok(normalized as EmailAddress) : fail(BOARD_ERRORS.invalidEmail(raw));
}

/** An email address from a value already known to be good; throws if it isn't. */
export function emailAddress(value: string): EmailAddress {
  const parsed = parseEmailAddress(value);
  if (!parsed.ok) {
    throw new TypeError(`'${value}' is not a valid email address.`);
  }
  return parsed.value;
}

function normalize(raw: unknown): string {
  return typeof raw === 'string' ? raw.trim().toLowerCase() : '';
}

function isValid(value: string): boolean {
  return value.length > 0 && value.length <= MAX_LENGTH && SHAPE.test(value);
}
```

The only `as` casts in a repo are the brand casts inside value objects' parse functions, right after the check that makes them true.

## Errors

- **Expected failures are values**, never exceptions: not found, invalid, conflict, not allowed. One shared `Result<T>` in `core/domain/kernel/result.ts`: a union of `{ ok: true; value: T }` and `{ ok: false; errors: readonly DomainError[] }`, built with `ok(value)` and `fail(...errors)`. The compiler makes callers check `ok` before touching `value`.
- **An error is `{ code, message, type }`**: `code` is `Area.Problem` (`Board.NotFound`), `type` one of `validation`, `notFound`, `conflict`, `forbidden`, `failure`. Validation returns **every** problem, not the first.
- **Exceptions are for bugs and broken environments.** Don't catch them in the core. One handler at the edge logs once and answers 500 (or exits a CLI non-zero); the host maps `type` to an HTTP status the same way the C# rules do (400, 404, 409, 403, 500) and lists all errors.
- **Always throw `Error` objects**, with `cause` when wrapping one.

## Async

- `async`/`await`; no `.then` chains, no callbacks mixed with promises.
- **No floating promises** (the linter enforces it). Every promise is awaited, returned, or handed to something that awaits it. Parallel work uses `Promise.all` / `Promise.allSettled` deliberately.
- **Cancellation with `AbortSignal`** where it matters (network, long work, timers): an options object's `signal`, passed down to every call that takes one. Timeouts with `AbortSignal.timeout(...)`, the duration a named constant.
- Never block the event loop: no `*Sync` file or crypto calls outside startup and CLIs.
- Node processes handle `unhandledRejection` and `uncaughtException` once at the entry point: log, then exit non-zero.

## Dependencies and configuration

- **Dependencies are passed in**, never reached for: a module that needs storage, the clock, a logger or `fetch` takes it as a parameter typed by its port interface (`createBoardService({ stories, clock })`). This is constructor injection without a container. *No DI framework.*
- **One composition root** per entry point (`host/server.ts`, `host/worker.ts`) builds the real implementations and wires them. Nothing else creates them.
- **No module-level state.** No singletons, no configured clients created at import time, no mutable module variables. Constants are fine.
- **Environment and secrets are read only in the composition root**, parsed once into a frozen config object (failing fast with every missing setting listed) and passed down. Worker `env` the same way.
- **The core never touches the platform directly**: no `Date.now()`, `new Date()`, `Math.random()`, `crypto.randomUUID()`, `fetch`, `process`, `console` or DOM there. They come in through ports (`clock.now()`, `ids.next()`).

## Naming

| Thing | Rule | Example |
|---|---|---|
| Files | `kebab-case.ts`, named after what they export; the kind is in the name | `email-address.ts`, `story-repository.ts`, `board-mapper.ts` |
| Types and value objects | `PascalCase`, named for the concept; no `ValueObject` suffix, the brand says it; no `I` prefix on interfaces (*Claude's picks*) | `EmailAddress`, `StoryId` |
| Roles | Suffix the role, as in C#; an implementation names its provider | `StoryRepository` (port), `GitHubStoryRepository`, `BoardService`, `BoardMapper` |
| Functions and variables | `camelCase`, verbs for functions | `parseStory`, `toBoardView` |
| Constants | `UPPER_SNAKE_CASE`, grouped in frozen objects per area | `RETRY.MAX_ATTEMPTS` |
| Async functions | No `Async` suffix; the `Promise` return type says it | `findStory` |
| Abbreviations | None, except `id`, `url`, `api`, `http`, `json`, `sql`, `dto` | `quantity`, not `qty` |
| Tests | `describe` per unit, `it('<does what> when <scenario>')` | `it('returns not found when the story is missing')` |

## Modules and style

- **One job per module**, one main export, about **200 lines at most** (a guideline). Past that it's two modules.
- **Named exports only**, no default exports, no barrel files that re-export a whole folder.
- **Minimal exports:** export only what another module uses. A module's internals stay unexported; `#private` fields and methods inside classes.
- **No magic strings or numbers**: routes, header names, config keys, error codes, limits, timeouts and sizes are named constants, in the narrowest place that works (the module, else the area's `constants.ts`). **Routes live once in `contract/routes.ts`**, used by the host and the client alike.
- Prefer building one result over many early returns; guard clauses at the top are fine.
- `switch` with a `default`, or a lookup object, over long `if`/`else` chains.
- **No `eval`, `new Function` or string-built property access for contracts.** Intent over letter applies as in C#: no reflection on names, no string-keyed dispatch, no untyped bags (`Record<string, unknown>`, `object`) where a model belongs, no hidden dependencies.
- **A doc comment on every export** (`/** ... */`), saying what it does for the caller; comments elsewhere only for a non-obvious why.

## Edges: HTTP, data and outside systems

- **Handlers are thin:** parse the request through a mapper (which returns a Result with every invalid field), call the core, map the result to a response. No rules, no storage, no orchestration.
- **Mappers are plain functions** in the host: DTO primitives to value objects through their `parse` functions; going back out needs no conversion.
- **SQL, when there is any, is parameterized**, always; rows are mapped by hand to models with the trusted constructors.
- **Outside systems stay in their adapter** in `application/`: their response shapes never leave it.
- **Never log secrets or personal data** (tokens, keys, emails, names, addresses). The logger is passed in; errors are logged once, at the edge.

## UI

The UI is an adapter, as DDD practitioners keep it: business rules stay out of components and pages. Beyond that, a few principles that matter most, from well-regarded sources (listed below) for depth.

- **Components render and forward intent, nothing more.** View models are pure functions in the core (`toBoardView(state)`), state changes are pure and one-way (`update(state, event)`), and the shell does the I/O. API data goes through the client and is parsed before the core sees it.
- **Start with what the user needs, and do less.** Each screen does one job, in the user's words, and always shows what's going on.
- **Design every state:** loading, empty, error, stale and partly loaded, with real content (long names, many items). An error says what went wrong and how to fix it; destructive actions can be undone or are confirmed.
- **Accessible by default (WCAG 2.2 AA):** native HTML elements, full keyboard use with visible focus, enough contrast, a text name for every control.
- **Every screen and setting:** mobile first, usable at 200% zoom, honoring light and dark mode and reduced motion. Times and numbers in the viewer's own locale and time zone.
- **Consistent through design tokens:** colors, spacing and type defined once as CSS custom properties.
- **Fast where people feel it:** Core Web Vitals "good" (LCP 2.5 s, INP 200 ms, CLS 0.1); reserve space so nothing jumps; hashed asset names so a deploy never mixes old and new code.
- **Untrusted text only through safe sinks** (`textContent`, never `innerHTML` with outside data), plus a Content-Security-Policy as a second layer; no secrets in front-end code.
- **Test what the user sees and does**, not component internals, with an automated accessibility check in CI.

**Sources:** [WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/), [Core Web Vitals](https://web.dev/articles/vitals), [OWASP XSS prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [Nielsen Norman's 10 usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/), [GOV.UK design principles](https://www.gov.uk/guidance/government-design-principles), [USWDS design principles](https://designsystem.digital.gov/design-principles/).

## Testing

| Topic | Rule |
|---|---|
| Framework | Node's built-in runner, `node --test` running the `.ts` files directly, with `node:assert/strict`. No Jest, Vitest, Mocha or assertion libraries. |
| Fakes | **Passed in**, at the boundaries only (network, clock, storage, ids). Hand-written fakes or `mock.fn()` from `node:test`; **no module mocking**. |
| What's tested | All domain behavior, application adapters against fakes of the outside system, mappers and handlers through their entry point, view models, and the architecture test. |
| Who | The implementer writes unit and integration tests in the same PR as the code. System tests (`tests/system/`) are the tester's. |
| Integration tests | Real modules working together, fakes only at the boundaries. |
| Per test | One behavior; several asserts are fine if they check that same behavior. |
| Layout | `// Arrange`, `// Act`, `// Assert` comments, one per section that has code; `// Act & Assert` when they're one line. |
| Test data | Builders with fluent `with...` methods and sensible defaults: `aStory().withTitle('x').build()`. Simple value objects are built with their constructor. Builders live in `tests/builders/`. |
| Time | Tests never use real time: a fixed fake clock. **No temporal dependencies** ([principles.md](../principles.md), 13): no waiting with `setTimeout`, and no test that needs another to run first or not at the same time. |

## Linting and CI

- **ESLint** flat config with `typescript-eslint`'s strict type-checked rules (they cover floating promises, `any` and unsafe casts) plus `eqeqeq`, `prefer-const` and `no-restricted-syntax` against default exports; `--max-warnings 0`. No separate formatter unless the repo adds one. *Claude's pick.*
- `package.json` scripts: `npm test`, `npm run lint` (ESLint plus `tsc --noEmit`), and `npm run build` only for a published library or a bundled Worker or page. These are the build and test commands the repo's conn entry uses.
- CI runs `npm ci`, `npm run lint`, `npm test` and `npm audit` on Mithril's self-hosted runners, like every repo ([agent-workflow.md](../agent-workflow.md)).

## Left to the agent's judgment

- Folder names inside a business area.
- Whether a very small page needs more than one module.
- Logging levels.
