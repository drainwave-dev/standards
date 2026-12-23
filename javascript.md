---
title: JavaScript and Node standards
updated: 2026-12-23
area: standards
source: claude
status: current
---

# JavaScript and Node standards

The rules for Drainwave repos written in JavaScript: Node services and tools, Cloudflare Workers and plain browser pages. Christopher asked for them on 2026-12-23 so that .NET rules stay with .NET repos. They are short principles; where a rule was Claude's pick, it says so.

The shared ideas in [architecture.md](architecture.md) apply here too: the core doesn't know how it's reached, hosts are thin, outside systems stay outside, and Intent over letter. Its `Drainwave.<Product>.*` project layout and everything in [csharp.md](csharp.md) do not.

## Platform and dependencies

- **Current Node LTS** for anything that runs on Node, declared in `package.json` `engines`. A Worker or a page targets the platform it runs on.
- **ES modules only** (`"type": "module"`), no CommonJS.
- **Plain JavaScript, no build step**, unless the repo writes down why it needs one (TypeScript, bundling). JSDoc types on exported functions. *Claude's pick.*
- **Platform first.** Use the standard library and web platform (`fetch`, `URL`, `crypto`, `node:test`) before any package. A runtime package needs a stated reason in the PR. Libraries ship with no runtime dependencies. Dev tools are fine.
- **Lock file committed**; CI installs with `npm ci`.
- **No UI framework** unless it earns its place: HTML, CSS and small modules first.

## Shape

- `src/core/`: what the app is and does. Plain modules that never touch `fetch`, environment variables, storage, the DOM or the clock directly; whatever they need is passed in.
- `src/edge/`: how it's reached: HTTP handlers, the Worker entry, a CLI, page scripts. The edge validates input, calls the core and turns results into responses or markup, nothing else.
- The core never imports from the edge. An outside system's data shapes stay in the edge module that talks to it.
- `tests/` mirrors `src/`.

## Style

- **One job per module**, about 200 lines at most; split rather than grow.
- **Named exports only**, no default exports.
- `const` by default, `let` only when reassigned, never `var`; always `===`.
- `async`/`await`, not `.then` chains; no promise left unhandled.
- **No magic strings or numbers**: name them as constants in the module that owns them, `UPPER_SNAKE_CASE` at module level. *Claude's pick.*
- **Expected failures are values**: return `{ ok: true, value }` or `{ ok: false, errors }` and make the caller check. Throw only for bugs and broken environments, caught once at the edge.
- **Names:** `camelCase` for functions and variables, `PascalCase` for classes, `kebab-case.js` for files, no abbreviations beyond the universal ones (`id`, `url`, `api`, `http`, `json`).
- **Comments:** JSDoc on exports, saying what it does for the caller. Elsewhere only when the why isn't obvious.

## Testing

- **Node's built-in runner:** `node --test` with `node:assert/strict`. No Jest or Mocha.
- The implementer writes the tests in the same PR as the code: all core behavior, plus edge handlers through their entry point.
- **Fakes only at the boundaries** (network, clock, storage), passed in as parameters. No module mocking.
- One behavior per test, named for it (`returns not found when the story is missing`).

## Linting and CI

- **ESLint** with a flat config and `@eslint/js` recommended rules; warnings fail (`--max-warnings 0`). No separate formatter unless the repo adds one. *Claude's pick.*
- `package.json` scripts: `npm test`, `npm run lint`, and `npm run build` only when there is a build. These are the build and test commands a repo's conn entry uses.
- CI runs `npm ci`, lint and test on Mithril's self-hosted runners, like every repo ([agent-workflow.md](agent-workflow.md)).

## Left to the agent's judgment

- Folder names inside `src/core` and `src/edge`.
- Whether a very small page needs more than one module.
