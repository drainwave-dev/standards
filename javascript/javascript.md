---
title: JavaScript and Node standards
updated: 2026-12-23
area: standards
source: claude
status: current
---

# JavaScript and Node standards

The rules for Drainwave repos written in JavaScript: Node services and tools, Cloudflare Workers and browser pages. They are Christopher's [C# standards](../dotnet/csharp.md) reborn for JavaScript (Christopher, 2026-12-23): the same intent (strong types for domain concepts, expected failures as values, small single-job units, explicit dependencies, no magic values, disciplined tests), tailored to what matters most in JavaScript, where the compiler won't catch much and the runtime will. Where a rule was Claude's pick, it says so. The shared rules in [principles.md](../principles.md) and [architecture.md](../architecture.md) apply too.

## Platform and dependencies

- **Current Node LTS** for anything that runs on Node, declared in `package.json` `engines`. A Worker or a page targets the platform it runs on.
- **ES modules only** (`"type": "module"`), no CommonJS.
- **Types are checked, strictly.** Every exported function, class and value object has its types declared, and `tsc --noEmit` checks them with `strict` on, as part of `npm run lint`. A type error fails the build, the way nullable warnings do in C#. No `any`, no casts, no `@ts-ignore` or `@ts-expect-error` to get past a check. Today that means plain JavaScript with JSDoc types and `checkJs` (`jsconfig.json`), so there is no build step. *Open: strict TypeScript instead, which adds a build step; Christopher's call.*
- **Platform first.** The standard library and web platform (`fetch`, `URL`, `crypto`, `structuredClone`, `node:test`) before any package. A **runtime** package needs real value over the platform, written in the PR. **Libraries ship with no runtime dependencies.** Dev tools (ESLint, TypeScript for checking) are fine; they don't ship.
- **Dependency hygiene:** exact versions (`save-exact`), the lock file committed, `npm ci` in CI, `npm audit --audit-level=high` in CI.
- **No UI framework** unless it earns its place, written in the PR: HTML, CSS and small modules first.

## Shape

Same Edge and Core as every Drainwave app ([architecture.md](../architecture.md)), as folders:

```
src/
  edge/
    contract/      routes and request/response shapes (JSDoc typedefs), shared by host and client
    host/          entry point (server.js, worker.js, cli.js, page.js), handlers, mappers, composition root
    client/        only when other code calls the host: a small fetch client built on contract/
  core/
    domain/        value objects, models, rules, all orchestration, ports (JSDoc typedefs of what it needs)
    application/   implementations of domain's ports, one folder per provider (github/, files/)
tests/             mirrors src/; plus tests/architecture.test.js and tests/system/
```

- **Imports point inward.** `domain` imports nothing outside `domain`. `application` imports only `domain`. `host` wires everything in its composition root and otherwise uses only what each part exports. `contract` imports nothing.
- **An architecture test enforces it**: `tests/architecture.test.js` reads every `import` under `src/` and fails on a wrong direction. Hand-written, no package. *Claude's pick.*
- **Group by business area inside a layer** (`domain/board/`, `domain/sessions/`), with a `kernel/` area for what several areas share. No folder per kind of file: in JavaScript the file name says the kind (below).
- Small tools and libraries use as few folders as the code needs, keeping the same direction.

## Values and types

JavaScript lets any value go anywhere, so the types have to be made real at runtime.

- **Domain concepts are value objects**, aggressively: every ID, email, money amount, status, count with a meaning. A primitive is fine only for something with no domain meaning.
- **A value object is a small frozen class** with a private field, so `instanceof` proves a value was checked:
  - `static parse(raw)` for untrusted input (a request, a file, env, an outside API): normalizes, validates and returns a Result with every error.
  - The constructor for trusted input (constants, stored data, tests): normalizes, validates and **throws** on a bad value.
  - `value` getter, `toString()` returning the raw value, `equals(other)`; operations return new instances. `Object.freeze(this)` at the end of the constructor.
- **Parse, don't validate, at the edge.** Untrusted data becomes value objects in the host's mappers, once. The core receives values it can trust and never re-checks shapes.
- **Closed sets of values are string unions in the types and frozen objects at runtime** (`export const STORY_PHASE = Object.freeze({ READY: 'ready', ... })`), with a value object when the value comes from outside.
- **Immutability by default:** `const` always (`let` only when reassigned, never `var`), never mutate an argument, return new objects and arrays, freeze value objects, config and constants.
- **Money** in integer minor units (cents) or a money value object, never floating-point dollars. **Time** as `Date` only at the edges; a points-in-time value object inside if the domain needs more.
- `===` always; no truthiness checks on values that can be `0` or `''`.

```js
import { ok, fail } from '../kernel/result.js';
import { BOARD_ERRORS } from './board-errors.js';

const MAX_LENGTH = 254;
const SHAPE = /^[^@\s]+@[^@\s]+\.[^@\s]+$/;

/** An email address, trimmed and lowercased. */
export class EmailAddress {
  #value;

  /** @param {string} value a value already known to be good; throws if it isn't */
  constructor(value) {
    const normalized = EmailAddress.#normalize(value);
    if (!EmailAddress.#isValid(normalized)) {
      throw new TypeError(`'${value}' is not a valid email address.`);
    }
    this.#value = normalized;
    Object.freeze(this);
  }

  /** @param {unknown} raw untrusted input @returns {import('../kernel/result.js').Result<EmailAddress>} */
  static parse(raw) {
    const normalized = EmailAddress.#normalize(raw);
    return EmailAddress.#isValid(normalized) ? ok(new EmailAddress(normalized)) : fail(BOARD_ERRORS.invalidEmail(raw));
  }

  get value() { return this.#value; }
  toString() { return this.#value; }
  /** @param {EmailAddress} other */
  equals(other) { return other instanceof EmailAddress && other.value === this.#value; }

  static #normalize(raw) { return typeof raw === 'string' ? raw.trim().toLowerCase() : ''; }
  static #isValid(value) { return value.length > 0 && value.length <= MAX_LENGTH && SHAPE.test(value); }
}
```

## Errors

- **Expected failures are values**, never exceptions: not found, invalid, conflict, not allowed. One shared Result shape in `core/domain/kernel/result.js`: `{ ok: true, value }` or `{ ok: false, errors }`, built with `ok(value)` and `fail(...errors)`. Callers check `ok` before touching `value`.
- **An error is `{ code, message, type }`**: `code` is `Area.Problem` (`Board.NotFound`), `type` one of `validation`, `notFound`, `conflict`, `forbidden`, `failure`. Validation returns **every** problem, not the first.
- **Exceptions are for bugs and broken environments.** Don't catch them in the core. One handler at the edge logs once and answers 500 (or exits a CLI non-zero); the host maps `type` to an HTTP status the same way the C# rules do (400, 404, 409, 403, 500) and lists all errors.
- **Always throw `Error` objects**, with `cause` when wrapping one.

## Async

- `async`/`await`; no `.then` chains, no callbacks mixed with promises.
- **No floating promises.** Every promise is awaited, returned, or handed to something that awaits it. Parallel work uses `Promise.all` / `Promise.allSettled` deliberately.
- **Cancellation with `AbortSignal`** where it matters (network, long work, timers): an options object's `signal`, passed down to every call that takes one. Timeouts with `AbortSignal.timeout(...)`, the duration a named constant.
- Never block the event loop: no `*Sync` file or crypto calls outside startup and CLIs.
- Node processes handle `unhandledRejection` and `uncaughtException` once at the entry point: log, then exit non-zero.

## Dependencies and configuration

- **Dependencies are passed in**, never reached for: a module that needs storage, the clock, a logger or `fetch` takes it as a constructor or factory parameter (a port). This is constructor injection without a container. *No DI framework.*
- **One composition root** per entry point (`host/server.js`, `host/worker.js`) builds the real implementations and wires them. Nothing else creates them.
- **No module-level state.** No singletons, no configured clients created at import time, no mutable module variables. Constants are fine.
- **Environment and secrets are read only in the composition root**, parsed once into a frozen config object (failing fast with every missing setting listed) and passed down. Worker `env` the same way.
- **The core never touches the platform directly**: no `Date.now()`, `new Date()`, `Math.random()`, `crypto.randomUUID()`, `fetch`, `process`, `console` or DOM there. They come in through ports (`clock.now()`, `ids.next()`).

## Naming

| Thing | Rule | Example |
|---|---|---|
| Files | `kebab-case.js`, named after what they export; the kind is in the name | `email-address.js`, `story-repository.js`, `board-mapper.js` |
| Classes and value objects | `PascalCase`, named for the concept; no `ValueObject` suffix, the module and `instanceof` say it (*Claude's pick*) | `EmailAddress`, `StoryId` |
| Roles | Suffix the role, as in C# | `StoryRepository`, `BoardService`, `BoardMapper`, `ReorderHandler` |
| Functions and variables | `camelCase`, verbs for functions | `parseStory`, `toBoardView` |
| Constants | `UPPER_SNAKE_CASE`, grouped in frozen objects per area | `RETRY.MAX_ATTEMPTS` |
| Async functions | No `Async` suffix; JSDoc `@returns {Promise<...>}` says it | `findStory` |
| Abbreviations | None, except `id`, `url`, `api`, `http`, `json`, `sql`, `dto` | `quantity`, not `qty` |
| Tests | `describe` per unit, `it('<does what> when <scenario>')` | `it('returns not found when the story is missing')` |

## Modules and style

- **One job per module**, one main export, about **200 lines at most** (a guideline). Past that it's two modules.
- **Named exports only**, no default exports, no barrel files that re-export a whole folder.
- **Minimal exports:** export only what another module uses. A module's internals stay unexported; `#private` fields and methods inside classes.
- **No magic strings or numbers**: routes, header names, config keys, error codes, limits, timeouts and sizes are named constants, in the narrowest place that works (the module, else the area's `constants.js`). **Routes live once in `contract/routes.js`**, used by the host and the client alike.
- Prefer building one result over many early returns; guard clauses at the top are fine.
- `switch` with a `default`, or a lookup object, over long `if`/`else` chains.
- **No `eval`, `new Function` or string-built property access for contracts.** Intent over letter applies as in C#: no reflection on names, no string-keyed dispatch, no untyped bags (`Record<string, unknown>`, `object`) where a model belongs, no hidden dependencies.
- **JSDoc on exports**, saying what it does for the caller; comments elsewhere only for a non-obvious why.

## Edges: HTTP, data and outside systems

- **Handlers are thin:** parse the request through a mapper (which returns a Result with every invalid field), call the core, map the result to a response. No rules, no storage, no orchestration.
- **Mappers are plain functions** in the host: DTO primitives to value objects through `parse`, and back through `.value`.
- **SQL, when there is any, is parameterized**, always; rows are mapped by hand to models with the trusted constructors.
- **Outside systems stay in their adapter** in `application/`: their response shapes never leave it.
- **Never log secrets or personal data** (tokens, keys, emails, names, addresses). The logger is passed in; errors are logged once, at the edge.

## UI

DDD practitioners keep the same line in the browser: the UI is an adapter, so business rules stay out of components and pages.

- **Pages and components only render and forward intent.** No business rules, no `fetch`, no storage in them. They get a view model and call handlers.
- **View models are pure functions in the core** (`toBoardView(state)`), producing exactly what is shown: formatted text, flags, order. Tested without a DOM.
- **State changes are pure and one-way:** `update(state, event)` returns new state; the shell does the I/O (fetch, timers, storage) and re-renders. No component mutates shared state.
- **API calls go through the client** built on `contract/`, and responses are parsed into value objects before the core sees them.
- **Never put untrusted text into `innerHTML`** or a template without escaping; use `textContent` and DOM APIs. Set a Content-Security-Policy that forbids inline script.
- **Semantic HTML first**, labels on every control, keyboard reachable, contrast meeting WCAG AA. Colors, spacing and type sizes are design tokens (CSS custom properties), not literals scattered through the CSS.
- **Every view has its loading, empty and error states**, designed and tested, not only the happy one. A failed fetch shows what happened and how to retry; stale data says how old it is.
- **Mobile first and responsive**: works from a 360 px wide phone up, with fluid layouts and no horizontal scrolling; touch targets at least 44 px.
- **Performance budget**: the first view usable in under 2 seconds on a mid-range phone, under about 100 KB of JavaScript (compressed) unless the PR says why, images sized and lazy-loaded, no layout shift when data arrives. *Claude's pick for the numbers.*
- **Browser support**: the last two versions of the major evergreen browsers (Safari on iOS included). Use only platform features they all ship; no polyfills by default.
- **Respect user settings**: `prefers-color-scheme`, `prefers-reduced-motion` and the browser's text size.
- **Organize by feature** (`board/`, `sessions/`), with imports between features going one way through each feature's exported entry.

## Testing

| Topic | Rule |
|---|---|
| Framework | Node's built-in runner, `node --test`, with `node:assert/strict`. No Jest, Mocha or assertion libraries. |
| Fakes | **Passed in**, at the boundaries only (network, clock, storage, ids). Hand-written fakes or `mock.fn()` from `node:test`; **no module mocking**. |
| What's tested | All domain behavior, application adapters against fakes of the outside system, mappers and handlers through their entry point, view models, and the architecture test. |
| Who | The implementer writes unit and integration tests in the same PR as the code. System tests (`tests/system/`) are the tester's. |
| Integration tests | Real modules working together, fakes only at the boundaries. |
| Per test | One behavior; several asserts are fine if they check that same behavior. |
| Layout | `// Arrange`, `// Act`, `// Assert` comments, one per section that has code; `// Act & Assert` when they're one line. |
| Test data | Builders with fluent `with...` methods and sensible defaults: `aStory().withTitle('x').build()`. Simple value objects are built with their constructor. Builders live in `tests/builders/`. |
| Time | Tests never use real time: a fixed fake clock. |

## Linting and CI

- **ESLint** flat config with `@eslint/js` recommended rules plus `no-var`, `prefer-const`, `eqeqeq`, `no-implicit-coercion`, `require-await` and `no-restricted-syntax` against default exports; `--max-warnings 0`. No separate formatter unless the repo adds one. *Claude's pick.*
- `package.json` scripts: `npm test`, `npm run lint` (ESLint plus `tsc --noEmit`), and `npm run build` only when there is a build. These are the build and test commands the repo's conn entry uses.
- CI runs `npm ci`, `npm run lint`, `npm test` and `npm audit` on Mithril's self-hosted runners, like every repo ([agent-workflow.md](../agent-workflow.md)).

## Left to the agent's judgment

- Folder names inside a business area.
- Whether a very small page needs more than one module.
- Logging levels.
