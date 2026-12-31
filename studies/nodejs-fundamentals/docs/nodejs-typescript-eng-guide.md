# Node.js & TypeScript Engineering Guide (for Python & Applied AI Engineers)

> **Target baseline:** Node.js 26 LTS ("Lithium") · TypeScript 7.1+ · Native ESM · Built-in Type Stripping · Backend & Applied AI workloads (APIs, agent orchestration, LLM integrations, streaming, MCP servers).

This document serves as a production-minded reference for designing, structuring, and running studies inside `nodejs-ai-lab`. It intentionally omits browser/frontend concerns (DOM, React, CSS bundlers) and focuses on how senior backend engineers architect, type, test, and operate modern Node.js + TypeScript services — adapted to the lightweight, self-contained study format of this repository.

---

## Table of Contents

- [1. Purpose and Baseline Assumptions](#1-purpose-and-baseline-assumptions)
- [2. Python-to-Node.js Rosetta Stone](#2-python-to-nodejs-rosetta-stone)
- [3. Modern Node.js 26 LTS and TypeScript 7 Foundations](#3-modern-nodejs-26-lts-and-typescript-7-foundations)
  - [3.1 Node.js 26 LTS Runtime Highlights](#31-nodejs-26-lts-runtime-highlights)
  - [3.2 Native TypeScript Execution and Type Stripping](#32-native-typescript-execution-and-type-stripping)
  - [3.3 TypeScript 7 and the Native Go Compiler](#33-typescript-7-and-the-native-go-compiler)
  - [3.4 Modern Built-ins That Replace Legacy Packages](#34-modern-built-ins-that-replace-legacy-packages)
- [4. Project Bootstrap and Configuration Anatomy](#4-project-bootstrap-and-configuration-anatomy)
  - [4.1 Anatomy of a Clean package.json](#41-anatomy-of-a-clean-packagejson)
  - [4.2 Anatomy of templates/tsconfig.json](#42-anatomy-of-templatestsconfigjson)
  - [4.3 Dependency Hygiene and Reproducibility](#43-dependency-hygiene-and-reproducibility)
  - [4.4 When You Still Need a Build Step](#44-when-you-still-need-a-build-step)
- [5. File, Module, and Architectural Organization](#5-file-module-and-architectural-organization)
  - [5.1 Production Layouts: Clean Architecture vs. Vertical Slices](#51-production-layouts-clean-architecture-vs-vertical-slices)
  - [5.2 Right-Sizing Architecture for Lab Studies](#52-right-sizing-architecture-for-lab-studies)
  - [5.3 Composition Root: Separating Assembly from Process Bootstrap](#53-composition-root-separating-assembly-from-process-bootstrap)
  - [5.4 Modern ESM Rules, Subpath Imports, and Barrel-File Discipline](#54-modern-esm-rules-subpath-imports-and-barrel-file-discipline)
- [6. Idiomatic TypeScript: Organizing Functions, Types, and Boundaries](#6-idiomatic-typescript-organizing-functions-types-and-boundaries)
  - [6.1 Functions and Factories vs. Classes](#61-functions-and-factories-vs-classes)
  - [6.2 Type-System Idioms for Erasable TypeScript](#62-type-system-idioms-for-erasable-typescript)
  - [6.3 Runtime Validation at Boundaries with Zod v4](#63-runtime-validation-at-boundaries-with-zod-v4)
  - [6.4 Fail-Fast Typed Configuration](#64-fail-fast-typed-configuration)
  - [6.5 Error Handling: Typed Errors, Causes, and Result Unions](#65-error-handling-typed-errors-causes-and-result-unions)
  - [6.6 Explicit Resource Management with using and await using](#66-explicit-resource-management-with-using-and-await-using)
- [7. Core Node.js Runtime Concepts for Python Engineers](#7-core-nodejs-runtime-concepts-for-python-engineers)
  - [7.1 The Event Loop, V8, and libuv](#71-the-event-loop-v8-and-libuv)
  - [7.2 Event-Loop Blocking and Worker Threads](#72-event-loop-blocking-and-worker-threads)
  - [7.3 Asynchronous Concurrency and Bounded Parallelism](#73-asynchronous-concurrency-and-bounded-parallelism)
  - [7.4 Cancellation and Timeouts with AbortSignal](#74-cancellation-and-timeouts-with-abortsignal)
  - [7.5 Streams, Web Streams, Async Iterables, and Backpressure](#75-streams-web-streams-async-iterables-and-backpressure)
  - [7.6 Request-Scoped Context with AsyncLocalStorage](#76-request-scoped-context-with-asynclocalstorage)
  - [7.7 Process Lifecycle and Graceful Shutdown](#77-process-lifecycle-and-graceful-shutdown)
- [8. Production Engineering Practices Adapted for Lab Studies](#8-production-engineering-practices-adapted-for-lab-studies)
  - [8.1 Testing with node:test and Dependency Injection](#81-testing-with-nodetest-and-dependency-injection)
  - [8.2 Structured Logging with Pino and Correlation IDs](#82-structured-logging-with-pino-and-correlation-ids)
  - [8.3 Static Quality Gates: Type Checking, Biome, and Oxlint](#83-static-quality-gates-type-checking-biome-and-oxlint)
  - [8.4 Security and Secrets Hygiene](#84-security-and-secrets-hygiene)
- [9. Backend and Applied AI Ecosystem Map](#9-backend-and-applied-ai-ecosystem-map)
  - [9.1 HTTP Frameworks](#91-http-frameworks)
  - [9.2 Persistence and Caching](#92-persistence-and-caching)
  - [9.3 Applied AI and Agentic Libraries](#93-applied-ai-and-agentic-libraries)
- [10. End-to-End Blueprint: A Production-Shaped Study](#10-end-to-end-blueprint-a-production-shaped-study)
- [11. Anti-Patterns and Common Pitfalls Checklist](#11-anti-patterns-and-common-pitfalls-checklist)

---

## 1. Purpose and Baseline Assumptions

Writing good Node.js and TypeScript is not about memorizing framework decorators or copying frontend boilerplate. Coming from a disciplined Python backend background (Clean Architecture, FastAPI, Pydantic, `asyncio`, `pytest`, `mypy`, `ruff`), you already have the right architectural instincts:

- isolate domain rules from frameworks and I/O;
- validate untrusted data once at system boundaries;
- make dependencies explicit so code is testable without live network or LLM calls;
- separate static verification from runtime execution.

What changes in Node.js + TypeScript is **the runtime execution model** (single-threaded event loop everywhere by default), **the type system** (structural, erased completely at runtime), **the module system** (native ESM with explicit extensions), and **the idioms senior engineers prefer** (favoring plain functions, discriminated unions, and typed factories over deep class hierarchies).

Every convention in this guide aligns with the `nodejs-ai-lab` baseline:
- **Runtime:** Node.js **26 LTS ("Lithium")**, supported through April 2029.
- **Type Checker:** TypeScript **7.1+**, powered by the native Go compiler port.
- **Module Format:** Native ECMAScript Modules (`"type": "module"`).
- **Execution Model:** Direct `.ts` execution via Node's stable built-in type stripping (`node --env-file-if-exists=.env src/index.ts`) with zero build step by default.
- **Scope:** Production mindset scaled cleanly to isolated studies under `studies/<study-name>/` — modular, typed, and testable, without enterprise ceremony.

---

## 2. Python-to-Node.js Rosetta Stone

Use this table to map familiar Python backend concepts to their modern (late-2026) Node.js 26 + TypeScript 7 counterparts.

| Concern | Python Stack | Modern Node.js 26 + TypeScript 7 Equivalent | Key Mental-Model Difference |
| :--- | :--- | :--- | :--- |
| **Runtime pinning** | `.python-version` / `requires-python` | `.nvmrc` + `engines.node` (`>=26.0.0`) | Node uses `nvm`, `fnm`, `volta`, or `mise` to switch versions. |
| **Package manifest & lockfile** | `pyproject.toml` + `uv.lock` | `package.json` + `package-lock.json` | Dependencies install locally into `./node_modules/` per study (no global `.venv` activation needed). |
| **Dependency isolation** | `.venv` per project | Isolated `node_modules/` per study | Node resolves packages by walking up parent directories to the nearest `node_modules/`. |
| **Static type checker** | `mypy` / `pyright` | `tsc --noEmit` (TypeScript 7 Go compiler) | Both erase types at runtime; neither validates external JSON/env input automatically. |
| **Linter + Formatter** | `ruff check` + `ruff format` | **Biome v2** (or **Oxlint** + formatter) | Rust-based single binary replacing legacy ESLint + Prettier. |
| **Runtime schema validation** | `pydantic` v2 | **Zod v4** (or Standard Schema libraries) | TS types disappear at runtime; Zod parses untrusted input and infers the static TS type (`z.infer`). |
| **Env file & typed settings** | `python-dotenv` + `pydantic-settings` | `node --env-file-if-exists=.env` + Zod `config.ts` | Built-in CLI flag loads `.env`; a dedicated `config.ts` validates `process.env` once at boot. |
| **Interface / Port contract** | `typing.Protocol` / `abc.ABC` | TypeScript `interface` or `type` | TypeScript is **structurally typed** everywhere — no explicit `implements` required. |
| **HTTP Client** | `httpx.AsyncClient` | Global `fetch()` (powered by **Undici 8**) | Built into Node; always pair with `AbortSignal.timeout()`. |
| **HTTP API Framework** | `FastAPI` | **Fastify v5** (schema-first) or **Hono v4** (Web Standards) | Fastify mirrors FastAPI's schema/OpenAPI rigor; Hono shines for streaming/SSE and minimal overhead. |
| **Async runtime** | `asyncio` (opt-in event loop) | Built-in **V8 + libuv event loop** (always on) | Every I/O call is async by default; there is no `asyncio.run()` wrapper. |
| **Concurrency primitives** | `asyncio.gather` / `TaskGroup` | `Promise.all` / `Promise.allSettled` | Promises start executing **eagerly** the instant they are created (unlike Python coroutines, which are lazy until awaited). |
| **Cancellation & timeouts** | `asyncio.timeout` / `CancelledError` | `AbortController`, `AbortSignal.timeout`, `AbortSignal.any` | Cooperative cancellation passed explicitly via `{ signal }`. |
| **Context propagation** | `contextvars.ContextVar` | `AsyncLocalStorage` (`node:async_hooks`) | Backed by V8 `AsyncContextFrame` in Node 24/26 for low-overhead request/trace ID propagation. |
| **Context managers** | `with` / `async with` | `using` / `await using` (`Symbol.dispose` / `Symbol.asyncDispose`) | Deterministic LIFO resource cleanup on block exit, even on thrown errors. |
| **Date & time** | `datetime` + `zoneinfo` | Global **`Temporal`** API (enabled by default in Node 26) | Immutable, timezone-aware replacement for legacy JS `Date`. |
| **Structured logging** | `structlog` / JSON `logging` | **Pino** | Low-overhead JSON logger with child loggers and secret redaction. |
| **Testing** | `pytest` | Built-in **`node:test`** + `node:assert/strict` (or **Vitest**) | Zero-dependency built-in runner for studies; Vitest when rich mocking/DX is needed. |
| **Embedded SQL DB** | `sqlite3` (stdlib) | **`node:sqlite`** (`Database` class) | Built into Node 26, zero `node-gyp` build — **strictly synchronous** (caution under HTTP load!). |
| **Script entry guard** | `if __name__ == "__main__":` | `if (import.meta.main)` *(Stability 1.0)* | Prefer keeping entrypoints (`src/index.ts`) separate from importable modules instead of relying on guards. |
| **Agent orchestration** | `langgraph` + `langchain-core` | `@langchain/langgraph` + `@langchain/core` / Vercel AI SDK / MCP SDK | Same graph concepts, strongly typed state annotations and Zod tool schemas. |

---

## 3. Modern Node.js 26 LTS and TypeScript 7 Foundations

A large fraction of Node.js tutorials on the web are 4–8 years out of date (CommonJS `require()`, `dotenv`, `nodemon`, `ts-node`, `axios`, `moment`, Jest + Babel). Modern Node.js 26 LTS paired with TypeScript 7 eliminates almost all of that historical plumbing.

### 3.1 Node.js 26 LTS Runtime Highlights

Node.js 26 launched as *Current* on May 5, 2026 and transitioned to **Active LTS ("Lithium")** on October 28, 2026 (`v26.13.0`), with security maintenance scheduled through **April 30, 2029**. It is also the final release under Node's historic twice-yearly even/odd cadence; starting with Node 27, Node.js moves to a single annual major release every April, with every major release graduating to LTS.

Key platform capabilities you can rely on natively in Node.js 26:
- **V8 14.6 engine:** Brings `Temporal` enabled by default, `Map.prototype.getOrInsert()` / `getOrInsertComputed()` (plus `WeakMap`), `Iterator.concat()` and iterator helpers, `Uint8Array` Base64/Hex methods, `using` / `await using` Explicit Resource Management, `Error.isError()`, and `Float16Array`.
- **Undici 8 HTTP client:** Powers the global `fetch()`, `Request`, `Response`, `Headers`, and `WebSocket` APIs with high throughput and HTTP/1.1 + HTTP/2 connection pooling.
- **Stable `AsyncContextFrame`:** `AsyncLocalStorage` runs natively on V8's `AsyncContextFrame` (default since Node 24), avoiding legacy `async_hooks` performance penalties.
- **Process safety & diagnostics:** `--process-timeout=<duration>` (added in v26.11, e.g., `--process-timeout=30s`) exits runaway scripts with code `124` and prints the open handles keeping the event loop alive — invaluable for agent loop experiments.
- **Cleanups & removals:** Legacy `_stream_*` internal modules, `http.Server.prototype.writeHeader()`, and `--experimental-transform-types` were removed in v26.0.0. Native C++ addons require `NODE_MODULE_VERSION 147` prebuilds.

### 3.2 Native TypeScript Execution and Type Stripping

Built-in TypeScript execution became **Stable (Stability 2)** in Node.js 24.12 / 25.2 and is simply the default way Node.js 26 runs `.ts` files. Understanding what it *does* and *does not* do is critical:

1. **How it works:** When you execute `node src/index.ts`, Node passes the file through an internal SWC-based parser (`amaro`) that **replaces erasable TypeScript syntax with blank whitespace** and executes the resulting JavaScript directly in V8. Because types are replaced with spaces rather than collapsed, **line and column numbers in stack traces match your `.ts` source verbatim with no source maps required**.
2. **No code transformation:** Node 26 **removed** the `--experimental-transform-types` flag. The runtime's contract is explicit: **it erases types; it does not compile TypeScript-specific runtime constructs**. Therefore, the following fail at runtime under plain `node`:
   - `enum` declarations;
   - constructor parameter properties (`constructor(private x: number) {}`);
   - `namespace` blocks containing runtime values;
   - legacy experimental decorators (`@Injectable()`, `emitDecoratorMetadata`);
   - `import =` aliases and JSX.
3. **Zero type checking at runtime:** Node **never** checks types and **completely ignores `tsconfig.json`** (including `strict` and `paths`). A file with blatant type errors will still run if its stripped JS is syntactically valid. Just as Python ignores type annotations at runtime and relies on `mypy`/`pyright`, Node relies on `tsc --noEmit` in your editor and CI.
4. **No stripping inside `node_modules/`:** Node intentionally refuses to execute raw `.ts` files inside `node_modules/`. Published npm packages must still ship compiled `.js` + `.d.ts` files.

### 3.3 TypeScript 7 and the Native Go Compiler

TypeScript 7.0 (GA July 8, 2026) and TypeScript 7.1.2 (stable December 17, 2026) replaced the legacy JS-hosted compiler with a **native Go port** compiled ahead of time and built around a multi-threaded Language Server Protocol (LSP) architecture.

What this means in practice for your workflow:
- **8x–12x faster type checking** and dramatically lower memory consumption via parallel checker workers (`tsc --noEmit --checkers 2` on constrained CI runners).
- **Instant editor feedback:** Go-to-definition, find-all-references, and diagnostics load nearly instantaneously without the historic "Restart TS Server" stalls.
- **Modern target & module defaults:** Stable `--target es2026`, typed import attributes (`with { type: "json" }`), and source phase imports. Note that legacy `baseUrl` was deprecated in TypeScript 6.0 in favor of native Node.js subpath imports (`#imports`).
- **Clean division of labor:**
  - `node src/index.ts` → **runs code** (fast, zero build step).
  - `npm run typecheck` (`tsc --noEmit`) → **verifies types & Node compatibility** (`erasableSyntaxOnly`, `verbatimModuleSyntax`, `strict`).

### 3.4 Modern Built-ins That Replace Legacy Packages

Before running `npm install`, check whether Node.js 26 already includes a stable built-in:

| Legacy npm Package | Node.js 26 Built-in Replacement | Notes |
| :--- | :--- | :--- |
| `axios` / `node-fetch` | Global `fetch()` (Undici 8) | Supports `AbortSignal.timeout()`, streaming `response.body`, Web Standards. |
| `dotenv` | `node --env-file-if-exists=.env` | Built-in CLI flag; still validate `process.env` with Zod at boot. |
| `nodemon` | `node --watch` | Use for HTTP/SSE/MCP servers only — never on paid LLM scripts! |
| `moment` / `dayjs` / `date-fns` | Global **`Temporal`** API | Immutable, timezone-safe calendar and duration arithmetic, enabled by default. |
| `jest` / `mocha` | `node:test` + `node:assert/strict` | Built-in runner with subtests, mocks, tags, and watch mode (watch mode stabilized in v26.14). |
| `better-sqlite3` / `sqlite3` | `node:sqlite` (`Database` class in v26.11+) | Zero `node-gyp` native build failures; synchronous API (`DatabaseSync` is a deprecated alias). |
| `uuid` (v4) | `crypto.randomUUID()` (`node:crypto`) | Native CSPRNG UUIDv4 generation. |
| `minimist` / simple `yargs` | `parseArgs` (`node:util`) | Zero-dependency typed CLI argument parsing. |
| `chalk` (basic ANSI) | `styleText` (`node:util`) | Native terminal coloring without dependencies. |
| `ws` (client only) | Global `WebSocket` | Built-in client (still use `ws` or framework support for WebSocket *servers*). |
| `ts-node` / `tsx` (erasable TS) | `node file.ts` | Only reach for `tsx` if forced to use non-erasable syntax (e.g., decorators). |
| `lodash.getOrCreate` / custom helpers | `Map.prototype.getOrInsertComputed()`, `Iterator.concat()` | Native V8 14.6 utilities that eliminate small helper files. |

---

## 4. Project Bootstrap and Configuration Anatomy

Senior Node.js engineers treat `package.json` and `tsconfig.json` as **executable architecture contracts**, not boilerplate copy-pasted from a blog post.

### 4.1 Anatomy of a Clean `package.json`

When you run `npm init -y`, npm generates a few legacy fields (`"main": "index.js"`, empty `"keywords"`, `"description"`). For a private backend application or study, clean it up so every line has a deliberate purpose:

```json
{
  "name": "rag-hybrid-study",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=26.0.0"
  },
  "imports": {
    "#src/*": "./src/*"
  },
  "scripts": {
    "start": "node --env-file-if-exists=.env src/index.ts",
    "dev": "node --watch --env-file-if-exists=.env src/server.ts",
    "typecheck": "tsc --noEmit",
    "test": "node --test",
    "check": "npm run typecheck && npm test"
  },
  "dependencies": {
    "zod": "^4.0.0"
  },
  "devDependencies": {
    "@types/node": "^26.6.12",
    "typescript": "^7.1.2"
  }
}
```

Key field-by-field discipline:
- **`"private": true`**: Prevents accidental `npm publish` and signals this is an application/study, not a redistributable library.
- **`"type": "module"`**: Makes all `.js` and `.ts` files in this package native ESM without `.mjs`/`.mts` clutter.
- **Delete `"main": "index.js"`** (`npm pkg delete main`): Only libraries imported by external consumers need `"exports"` (which superseded `"main"`). Keeping `"main": "index.js"` in a TypeScript app with no `index.js` is dead metadata.
- **`"engines": { "node": ">=26.0.0" }`**: Documents the runtime floor; pair with `.nvmrc` containing `26`.
- **`"imports"` (`#src/*`)**: Native Node.js subpath imports (see [Section 5.4](#54-modern-esm-rules-subpath-imports-and-barrel-file-discipline)) — works at runtime in Node AND statically in TypeScript without `tsconfig` `paths` hacks.
- **`dependencies` vs `devDependencies`**:
  - `dependencies`: Packages imported by `src/` at runtime (`zod`, `fastify`, `pino`, `openai`, `@langchain/langgraph`).
  - `devDependencies`: Tooling never needed in production runtime (`typescript`, `@types/node`, `@biomejs/biome`, `tsx`, `vitest`). Note: in Python terms, this mirrors `[project.dependencies]` vs `[dependency-groups] dev`.
- **Predictable `scripts`**:
  - `start`: Deterministic one-shot run (safe for LLM calls).
  - `dev`: **HTTP/SSE/MCP servers only.** Never attach `--watch` to standalone LLM scripts so editor autosave never triggers unwanted API spend.
  - `typecheck`: Runs `tsc --noEmit`.
  - `test`: Runs `node --test`.
  - `check`: Single local quality gate (equivalent to `make check` in Python repos).

> **Tip:** Node.js also ships a built-in script runner (`node --run typecheck`) that skips npm CLI startup overhead (~100–200 ms faster than `npm run`). Both work identically with `package.json` scripts.

### 4.2 Anatomy of `templates/tsconfig.json`

Every single compiler option in this repository's `templates/tsconfig.json` works together as a strict safety net for Node.js 26 native TypeScript execution:

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["src", "tests"]
}
```

Why each option is non-negotiable:

| Option | What It Enforces | Why It Matters on Node.js 26 + TS 7 |
| :--- | :--- | :--- |
| `"target": "esnext"` | Enables the newest standardized JS features (`Temporal`, `using`, `Map.getOrInsert`, etc.) in type definitions. | Node.js 26 runs V8 14.6 natively; you can also pin `"es2026"` on TS 7.1+ for an exact spec boundary. |
| `"module": "nodenext"` & `"moduleResolution": "nodenext"` | Mirrors Node.js's exact ESM/CJS resolution rules (requiring explicit file extensions and honoring `"type": "module"`). | Guarantees that if `tsc` resolves an import, Node.js will resolve it identically at runtime. |
| `"strict": true` | Enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `useUnknownInCatchVariables`, etc. | The baseline for production TypeScript — non-strict TS is barely safer than untyped JS. Required by Zod. |
| `"noUncheckedIndexedAccess": true` | Typing `arr[0]` or `record[key]` yields `T \| undefined` instead of blindly assuming `T`. | Eliminates one of the most frequent runtime `TypeError: Cannot read properties of undefined` bugs in TS backends. |
| `"verbatimModuleSyntax": true` | Forces `import type { Foo }` for type-only imports and leaves value imports untouched. | **Crucial for Node type stripping:** without `import type`, Node treats a type-only import as a runtime JS import and crashes with `SyntaxError: does not provide an export named ...`. |
| `"erasableSyntaxOnly": true` | Turns non-erasable constructs (`enum`, parameter properties, runtime `namespace`) into compile-time errors. | Guarantees that any code passing `tsc --noEmit` is safe for Node 26's built-in type stripper without `tsx` or a build step. |
| `"allowImportingTsExtensions": true` | Permits writing `import { x } from "./x.ts"`. | Required when executing `.ts` files directly in Node (ESM mandates explicit extensions matching the file on disk). Requires `noEmit: true` (or `rewriteRelativeImportExtensions` if emitting). |
| `"noEmit": true` | Tells `tsc` to act strictly as a static type checker (like `mypy`) and never write `.js` files. | Node executes `.ts` directly; no `dist/` folder clutter in studies. |
| `"skipLibCheck": true` | Skips re-checking `.d.ts` files inside `node_modules/`. | Avoids noise from third-party library type conflicts and keeps checks fast. |
| `"types": ["node"]` | Explicitly scopes ambient global types to `@types/node` instead of auto-loading every `@types/*` package in `node_modules/`. | Prevents accidental global type leakage (e.g., Jest globals sneaking into `node:test` files). |

### 4.3 Dependency Hygiene and Reproducibility

- **Commit `package-lock.json` per study:** Exactly like `uv.lock`, it pins exact transitive dependency trees and SHA-512 integrity hashes.
- **`npm install` vs `npm ci`:** Use `npm install` when adding/updating dependencies locally; use **`npm ci`** in CI pipelines and Docker builds — it performs a clean install strictly from `package-lock.json` and fails if the lockfile drifts from `package.json`.
- **Supply-chain hardening (npm 11):** Node.js 26 bundles npm 11. For defense against compromised postinstall scripts and brand-new malicious package versions, senior teams configure `.npmrc` with `ignore-scripts=true` (enabling scripts selectively only when needed) and `min-release-age` (available in npm 11.10+, e.g., a multi-day cooldown on freshly published releases).

### 4.4 When You Still Need a Build Step

Zero-build native execution is ideal for lab studies, scripts, CLIs, and lightweight internal services. In production, teams still add a build step (`tsc`, `tsdown`, `esbuild`, or `swc`) in four specific scenarios:
1. **Publishing an npm library:** Node refuses to strip types inside `node_modules/`, so published packages must emit `.js` + `.d.ts` files.
2. **Decorator/metadata frameworks (e.g., NestJS):** Frameworks relying on `emitDecoratorMetadata` require transpilation.
3. **Browser / edge bundles:** Frontends and certain serverless runtimes require bundled JS.
4. **High-scale container deployments:** Some production teams pre-compile to `dist/` in a multi-stage Dockerfile so the runtime container excludes `typescript`, `@types/*`, and source files, achieving minimal image size and maximum cold-start performance.

---

## 5. File, Module, and Architectural Organization

Junior Node.js projects degrade into either a single 800-line `index.ts` or an arbitrary soup of `helpers.ts`, `utils.ts`, and `handlers.ts` where HTTP parsing, database queries, LLM calls, and business rules are tangled together. Senior Node.js teams enforce clear **dependency direction** and **module boundaries** — the exact same discipline you already apply in Python.

### 5.1 Production Layouts: Clean Architecture vs. Vertical Slices

Two organizational patterns dominate high-quality Node.js + TypeScript backends:

#### Pattern A: Layered / Clean Architecture (Domain-Centric)
Directly mirrors your `fastapi-clean-architecture-api` and `insurance-claims-multiagent-rag` layouts (`presentation → application → domain ← infrastructure`):

```text
service-root/
├── package.json
├── package-lock.json
├── tsconfig.json
├── .env.example
├── src/
│   ├── domain/                  # Pure business rules, value objects, domain errors (ZERO framework/SDK imports)
│   │   ├── claim.ts
│   │   ├── verdict.ts
│   │   └── errors.ts
│   ├── application/             # Use cases, orchestration, port interfaces (imports ONLY domain)
│   │   ├── ports/
│   │   │   ├── llm-client.ts    # TypeScript interface (like Python Protocol)
│   │   │   └── policy-repo.ts
│   │   └── assess-claim.ts
│   ├── infrastructure/          # Concrete adapters: Postgres, Redis, LangGraph, OpenAI, Pino logger
│   │   ├── db/
│   │   ├── llm/
│   │   ├── logging/
│   │   └── config.ts            # Validated env config
│   ├── presentation/            # HTTP routes/controllers (Fastify/Hono), Zod DTO schemas, CLI/MCP handlers
│   │   ├── http/
│   │   │   ├── routes/
│   │   │   └── error-handler.ts
│   │   └── schemas/
│   ├── app.ts                   # Composition root: wires adapters -> use cases -> HTTP app (testable, no listen())
│   └── server.ts                # Process entrypoint: loads config, starts app.listen(), handles SIGTERM/SIGINT
└── tests/
    ├── unit/                    # Pure domain & application tests using in-memory fake ports
    └── integration/             # Real HTTP (fastify.inject / Hono app.request) & DB tests
```

**Strengths:** Enforces strict framework isolation (keeping LangGraph, Fastify, or Drizzle out of domain logic) and makes unit testing effortless.

#### Pattern B: Feature-Based / Vertical Slice Architecture (Module-Centric)
Preferred by many senior Node.js teams once a service grows beyond 3–4 distinct business capabilities:

```text
src/
├── shared/                      # Cross-cutting infrastructure ONLY (config, logger, http-client, errors)
│   ├── config.ts
│   ├── logger.ts
│   └── errors.ts
├── modules/                     # Vertical business slices (high cohesion inside, narrow public surface)
│   ├── assessments/
│   │   ├── assessment.domain.ts
│   │   ├── assessment.service.ts
│   │   ├── assessment.repository.ts
│   │   ├── assessment.routes.ts
│   │   └── assessment.schemas.ts
│   └── policies/
│       ├── policy.domain.ts
│       ├── policy.service.ts
│       └── policy.routes.ts
├── app.ts                       # Composition root
└── server.ts                    # Process bootstrap
```

**Strengths:** Everything that changes together for a feature lives in one directory rather than jumping across four top-level folders. Inside each slice, the same inward dependency rule still holds (`routes → service → domain ← repository`).

> **Naming convention in Node.js:** Unlike Python (`snake_case.py`), TypeScript/Node.js repositories overwhelmingly use **`kebab-case.ts`** for filenames (e.g., `assess-claim.ts`, `http-llm-client.ts`, `triage-service.test.ts`), **`camelCase`** for variables/functions, **`PascalCase`** for types/interfaces/classes, and **`UPPER_SNAKE_CASE`** for module-level constants and env vars. Using `kebab-case.ts` avoids case-sensitivity bugs between macOS/Windows and Linux containers.

### 5.2 Right-Sizing Architecture for Lab Studies

Do **not** force a 15-file Clean Architecture directory onto a 60-line experiment, and do **not** cram a multi-agent workflow into a single unstructured `src/index.ts`. Use a **3-tier sizing rubric** inside `studies/<study-name>/`:

| Study Tier | When to Use | Recommended `src/` Layout |
| :--- | :--- | :--- |
| **Tier 1: Focused Concept Study** *(e.g., event loop, streams, Zod, `node:sqlite`)* | Exploring a single runtime API or language mechanic (~50–250 LOC). | `src/index.ts` (runner) + 1–3 focused modules (`src/concurrency.ts`, `src/streams.ts`) + `tests/*.test.ts`. |
| **Tier 2: Workflow / Agent Study** *(e.g., LangGraph workflow, structured extraction, RAG pipeline)* | Multi-step pipeline calling external APIs/LLMs (~200–1,000 LOC). | `src/config.ts`, `src/domain/`, `src/application/` (ports + use case), `src/infrastructure/` (LLM/HTTP/store adapters), `src/index.ts` (composition root) + `tests/`. |
| **Tier 3: Service / Protocol Study** *(e.g., Fastify/Hono SSE API, MCP server, webhook worker)* | Long-running server or protocol endpoint (~300+ LOC). | Tier 2 layout + `src/presentation/` (routes/schemas) + **`src/app.ts`** (app factory) + **`src/server.ts`** (process bootstrap + graceful shutdown). |

Even in a Tier 1 or Tier 2 study, two habits immediately elevate your code from "quick script" to "senior engineering":
1. **Separate pure logic from I/O** so core logic can be tested with `npm test` in milliseconds without burning LLM tokens.
2. **Keep `src/index.ts` thin** — it should parse config, wire dependencies, execute the entry command, and handle top-level errors/exit codes.

### 5.3 Composition Root: Separating Assembly from Process Bootstrap

One of the highest-leverage patterns in production Node.js backends is splitting **`app.ts`** (assembling the application) from **`server.ts` / `index.ts`** (touching the OS process):

- **`src/app.ts`** exports a pure factory like `createApp(deps)` or `buildServer(config, deps)`. It **never** calls `server.listen()`, never reads `process.env` directly, and never calls `process.exit()`.
- **`src/server.ts`** reads validated config, constructs real clients (DB pools, LLM SDKs, logger), passes them into `buildServer(...)`, binds the port, and registers `SIGINT`/`SIGTERM` shutdown handlers.

**Why senior engineers insist on this:**
- Integration tests import `buildServer(...)` with a fake LLM client and call `app.inject(...)` (Fastify) or `app.request(...)` (Hono) in-memory — zero open TCP ports, zero port collisions, zero flaky startup sleeps, and zero real API calls!

### 5.4 Modern ESM Rules, Subpath Imports, and Barrel-File Discipline

Modern Node.js ESM has strict, predictable module rules that differ sharply from both Python and legacy CommonJS:

1. **Always use the `node:` protocol for built-in modules:**
   ```ts
   import { readFile } from "node:fs/promises";
   import { AsyncLocalStorage } from "node:async_hooks";
   import { Database } from "node:sqlite";
   ```
   Using `node:` prevents name-squatting attacks, signals core stdlib imports immediately, and is **mandatory** for newer built-in modules like `node:test` and `node:sqlite`.

2. **Always include explicit file extensions on relative imports:**
   ```ts
   // Correct (native ESM + Node 26 type stripping)
   import { assessClaim } from "./application/assess-claim.ts";
   import type { ClaimInput } from "./domain/claim.ts";

   // Wrong — throws ERR_MODULE_NOT_FOUND in Node ESM
   import { assessClaim } from "./application/assess-claim";
   ```
   Node ESM does not auto-append `.ts`/`.js` or auto-resolve `./folder` to `./folder/index.ts`.

3. **Use `import type` for type-only imports:**
   Enforced by `"verbatimModuleSyntax": true`. If you import an `interface` or `type` without the `type` keyword, Node's type stripper will leave the import statement intact and fail at runtime because interfaces produce zero runtime JS.

4. **Importing JSON files natively (Import Attributes):**
   ```ts
   import goldenSet from "../data/golden-set.json" with { type: "json" };
   ```
   Use the standardized `with { type: "json" }` syntax (the older `assert` keyword was replaced).

5. **File/directory paths in ESM (`__dirname` does not exist):**
   CommonJS globals (`__dirname`, `__filename`, `require`, `module.exports`) do not exist in ESM. Use Node's modern built-in properties instead:
   ```ts
   import { join } from "node:path";

   // Stable since Node 20.11 / 21.2
   const promptPath = join(import.meta.dirname, "prompts", "system.md");
   const currentFile = import.meta.filename;
   ```
   *(You may also see `import.meta.main`, analogous to Python's `if __name__ == "__main__":`. Note that as of Node 26.15 it is still classified as Stability 1.0 — Early development — so prefer dedicated entrypoint files `src/index.ts` over dual-purpose script/library files.)*

6. **Use Node Subpath Imports (`#imports`) instead of `tsconfig` `paths`:**
   Because Node ignores `tsconfig.json`, TypeScript `"paths": { "@/*": ["./src/*"] }` breaks under native `node src/index.ts`. If a study grows deep enough that `../../../domain/claim.ts` feels ugly, declare native Node subpath imports in `package.json`:
   ```json
   {
     "imports": {
       "#src/*": "./src/*"
     }
   }
   ```
   ```ts
   import type { Claim } from "#src/domain/claim.ts";
   ```
   Both Node.js 26 at runtime and TypeScript 7 (`moduleResolution: "nodenext"`) resolve `#src/*` natively with zero build tooling.

7. **Prefer named exports over `export default`:**
   Named exports (`export function parseClaim(...)`) guarantee consistent symbol names across the codebase, improve IDE auto-imports and refactoring, and prevent subtle CJS/ESM `.default` interop bugs.

8. **Avoid deep "barrel files" (`index.ts` re-export chains):**
   In older TypeScript projects, developers put an `index.ts` in every subfolder re-exporting everything (`export * from "./a.ts"`). In large Node.js backends, barrel files cause **circular dependency bugs**, **slower startup & test times** (importing one type triggers evaluation of unrelated modules), and **confusing stack traces**. Import directly from the concrete module (`./domain/claim.ts`), reserving a single boundary file only if a feature module genuinely wants to expose a narrow public facade.

9. **CommonJS interop (`require(esm)`):**
   Every supported Node.js line now stably supports synchronous `require()` of ES modules, eliminating historic dual-package friction. The one remaining rule: **avoid top-level `await` inside shared library modules**, because any module graph containing top-level `await` cannot be synchronously `require()`d (throwing `ERR_REQUIRE_ASYNC_MODULE`) and can complicate module initialization order. Reserve top-level `await` for leaf entrypoint scripts (`src/index.ts`) or wrap startup in `async function main()`.

---

## 6. Idiomatic TypeScript: Organizing Functions, Types, and Boundaries

Just as experienced Python engineers write "Pythonic" code (using dataclasses, protocols, generators, comprehensions, and context managers rather than Java-style getters/setters), senior backend TypeScript engineers follow a distinct set of idioms that feel natural to JavaScript's functional core and TypeScript's structural type system.

### 6.1 Functions and Factories vs. Classes

Python developers often reach for `class` by reflex for services, repositories, and use cases. In modern TypeScript backends, senior engineers follow a clear split:

- **Default to pure functions** for stateless transformations, domain calculations, parsers, and mappers.
- **Use factory functions returning typed objects** for services and adapters with injected dependencies (closures hold dependencies privately without `this`-binding bugs or verbose constructor boilerplate):
  ```ts
  import type { Claim, TriageVerdict } from "../domain/triage.ts";

  export interface LlmClient {
    completeJson<T>(prompt: string, options?: { signal?: AbortSignal }): Promise<T>;
  }

  export interface TriageServiceDeps {
    readonly llm: LlmClient;
    readonly model: string;
  }

  export function createTriageService({ llm, model }: TriageServiceDeps) {
    return {
      async evaluate(claim: Claim, signal?: AbortSignal): Promise<TriageVerdict> {
        // Closures capture `llm` and `model` cleanly; no `this` hazards.
        const prompt = `Model=${model}\nClaim=${claim.narrative}`;
        return llm.completeJson<TriageVerdict>(prompt, { signal });
      },
    };
  }

  export type TriageService = ReturnType<typeof createTriageService>;
  ```
- **Use `class` deliberately** when you actually need:
  1. Custom `Error` subclasses (`class DomainValidationError extends Error`) — required for proper stack traces and `instanceof` / `Error.isError()`.
  2. Stateful resources with lifecycle cleanup (`[Symbol.asyncDispose]()` for `await using`, connection pools, SDK clients).
  3. High-throughput hot paths where V8 hidden-class / prototype sharing matters (millions of tiny objects per second).

> **Node 26 Reminder:** When you *do* write a `class`, never use TypeScript parameter properties (`constructor(private readonly db: Db) {}`). They are non-erasable syntax and rejected by `erasableSyntaxOnly: true` and Node 26 type stripping. Declare fields explicitly (`readonly #db: Db;`) — JavaScript's native private `#field` syntax is standard ECMAScript and works natively at runtime!

### 6.2 Type-System Idioms for Erasable TypeScript

#### 1. `as const` Objects + Union Types instead of `enum`
Because TypeScript `enum` emits runtime JS IIFEs and breaks Node 26 type stripping, idiomatic modern TypeScript uses `as const` objects:

```ts
export const VerdictStatus = {
  Compatible: "compatible",
  Incompatible: "incompatible",
  InsufficientInformation: "insufficient_information",
} as const;

export type VerdictStatus = (typeof VerdictStatus)[keyof typeof VerdictStatus];
// Inferred type: "compatible" | "incompatible" | "insufficient_information"
```
This gives you zero runtime compilation overhead, full autocomplete, runtime values (`Object.values(VerdictStatus)`), and plain string literals across JSON boundaries.

#### 2. Discriminated Unions + Exhaustive `never` Checks
Instead of nullable grab-bag structs (`{ data?: T; error?: E; needsClarification?: boolean }`), model state machines with a literal discriminator tag — essential for LangGraph nodes, tool calls, and API responses:

```ts
export type AssessmentOutcome =
  | { readonly kind: "settled"; readonly verdict: VerdictStatus; readonly citations: readonly string[] }
  | { readonly kind: "needs_clarification"; readonly missingFields: readonly string[] }
  | { readonly kind: "failed"; readonly reason: string; readonly retryable: boolean };

function assertNever(value: never): never {
  throw new Error(`Unhandled discriminated union member: ${JSON.stringify(value)}`);
}

export function formatSummary(outcome: AssessmentOutcome): string {
  switch (outcome.kind) {
    case "settled":
      return `Verdict: ${outcome.verdict} (${outcome.citations.length} citations)`;
    case "needs_clarification":
      return `Missing: ${outcome.missingFields.join(", ")}`;
    case "failed":
      return `Error (${outcome.retryable ? "retryable" : "fatal"}): ${outcome.reason}`;
    default:
      return assertNever(outcome); // Compile error if you add a new union case and forget to handle it!
  }
}
```

#### 3. `unknown` at Boundaries, Never `any`
- `any` silently disables type checking for every expression it touches.
- `unknown` forces you to narrow or validate the value (via Zod, `typeof`, `Array.isArray`, or `Error.isError`) before using it.
- Treat `JSON.parse()`, `response.json()`, `process.env`, HTTP bodies, and LLM JSON outputs as `unknown` until validated.

#### 4. `interface` vs `type`
In modern TypeScript, both are structurally typed:
- Prefer `interface` for object shapes and service ports (clearer compiler diagnostics, easily extended).
- Use `type` for unions (`A | B`), intersections, tuples, utility compositions (`Pick`, `Omit`, `Readonly`), and function signatures.

#### 5. `satisfies` for Type-Checked Literals Without Losing Narrowing
```ts
const MODEL_PRICING = {
  "gpt-5-mini": { inputPer1M: 0.25, outputPer1M: 2.0 },
  "gpt-5": { inputPer1M: 1.25, outputPer1M: 10.0 },
} as const satisfies Record<string, { readonly inputPer1M: number; readonly outputPer1M: number }>;

// TypeScript validates the shape AND still knows exact keys: "gpt-5-mini" | "gpt-5"
type SupportedModel = keyof typeof MODEL_PRICING;
```

#### 6. Branded Types for Domain Identifiers
Structural typing means two `string` parameters `(policyId: string, assessmentId: string)` can be accidentally swapped. A zero-cost branded type catches this at compile time:

```ts
declare const brand: unique symbol;
export type Brand<T, Name extends string> = T & { readonly [brand]: Name };

export type PolicyId = Brand<string, "PolicyId">;
export type AssessmentId = Brand<string, "AssessmentId">;

export function asPolicyId(value: string): PolicyId {
  return value as PolicyId;
}
```

#### 7. Living Well with `noUncheckedIndexedAccess`
With `noUncheckedIndexedAccess: true`, `items[0]` has type `Item | undefined`. Rather than slapping non-null assertions (`items[0]!`) everywhere, embrace safe idioms:
```ts
const first = items.at(0);
if (!first) {
  return null;
}
// `first` is now narrowed to `Item`
```

### 6.3 Runtime Validation at Boundaries with Zod v4

Because TypeScript types are completely erased at runtime, **every external boundary** (HTTP request bodies, environment variables, database JSONB payloads, and especially **LLM structured outputs**) must be parsed at runtime.

**Zod v4** (the current stable major release) is the direct ecosystem counterpart to Pydantic v2: significantly faster parsing and type-checking than v3, unified `error` customization, top-level format validators (`z.email()`, `z.uuid()`, `z.url()`), standalone error formatters (`z.prettifyError`, `z.flattenError`), Standard Schema compliance, and **native JSON Schema generation** via `z.toJSONSchema()`.

```ts
import * as z from "zod";

export const ClaimAssessmentSchema = z.object({
  assessmentId: z.uuid(),
  verdict: z.enum(["compatible", "incompatible", "insufficient_information"]),
  confidence: z.number().min(0).max(1),
  citations: z.array(z.string().min(1)).min(1),
  rationale: z.string().min(10),
});

// Single source of truth: derive the static TS type from the runtime schema
export type ClaimAssessment = z.infer<typeof ClaimAssessmentSchema>;

// Native JSON Schema for OpenAI / Anthropic / MCP structured outputs (no extra library!)
export const ClaimAssessmentJsonSchema = z.toJSONSchema(ClaimAssessmentSchema);

export function parseAssessment(raw: unknown): ClaimAssessment {
  const result = ClaimAssessmentSchema.safeParse(raw);
  if (!result.success) {
    throw new Error(`Invalid LLM assessment output:\n${z.prettifyError(result.error)}`);
  }
  return result.data;
}
```

### 6.4 Fail-Fast Typed Configuration

Never read `process.env.OPENAI_API_KEY` ad hoc inside deep business modules. Parse, coerce, and validate `process.env` **once at process startup** in a dedicated `src/config.ts` so missing or malformed secrets crash immediately with a readable message:

```ts
import * as z from "zod";

const EnvSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  LOG_LEVEL: z.enum(["debug", "info", "warn", "error"]).default("info"),
  LLM_API_KEY: z.string().min(1, { error: "LLM_API_KEY is required" }),
  LLM_BASE_URL: z.url().default("https://api.openai.com/v1"),
  LLM_MODEL: z.string().min(1).default("gpt-5-mini"),
  LLM_TIMEOUT_MS: z.coerce.number().int().positive().default(30_000),
});

export type AppConfig = Readonly<z.infer<typeof EnvSchema>>;

export function loadConfig(env: NodeJS.ProcessEnv = process.env): AppConfig {
  const parsed = EnvSchema.safeParse(env);
  if (!parsed.success) {
    throw new Error(`Invalid environment configuration:\n${z.prettifyError(parsed.error)}`);
  }
  return Object.freeze(parsed.data);
}
```
Notice how accepting `env: NodeJS.ProcessEnv = process.env` makes `loadConfig()` trivially unit-testable without mutating global `process.env`.

### 6.5 Error Handling: Typed Errors, Causes, and Result Unions

1. **Always narrow `catch (err)`:** Under `strict: true`, `err` is `unknown`. Never write `catch (err: any)`. Use **`Error.isError(err)`** (native in Node 24/26, works reliably even across V8 realms where `instanceof Error` can fail).
2. **Preserve error chains with `{ cause }`:** Just like Python's `raise DomainError("...") from exc`, always attach the original error via the standard ES2022 `cause` option so structured logs keep full root-cause traces:
   ```ts
   export class AppError extends Error {
     readonly code: string;
     readonly statusCode: number;
     readonly retryable: boolean;

     constructor(
       message: string,
       options: { code: string; statusCode?: number; retryable?: boolean; cause?: unknown },
     ) {
       super(message, { cause: options.cause });
       this.name = new.target.name;
       this.code = options.code;
       this.statusCode = options.statusCode ?? 500;
       this.retryable = options.retryable ?? false;
     }
   }

   export class UpstreamLlmError extends AppError {
     constructor(message: string, cause?: unknown) {
       super(message, { code: "UPSTREAM_LLM_ERROR", statusCode: 502, retryable: true, cause });
     }
   }
   ```
3. **Exceptions vs. `Result<T, E>` unions:**
   - **Throw typed `Error` subclasses** for exceptional/infrastructure failures (network timeout, DB down, corrupted config) and catch them at a centralized boundary (HTTP error handler or CLI `main()`).
   - **Return a `Result<T, E>` discriminated union** (`{ ok: true; value: T } | { ok: false; error: E }`) for *expected* domain failure branches (e.g., invalid user transition, schema validation failure, insufficient retrieval context) where callers must explicitly handle both paths:
     ```ts
     export type Result<T, E> =
       | { readonly ok: true; readonly value: T }
       | { readonly ok: false; readonly error: E };
     ```

### 6.6 Explicit Resource Management with `using` and `await using`

Node.js 24+ (and V8 14.6 in Node 26) natively supports TC39 **Explicit Resource Management** — JavaScript's direct equivalent of Python's `with` and `async with` context managers. Resources implementing `[Symbol.dispose]()` or `[Symbol.asyncDispose]()` are deterministically cleaned up in reverse (LIFO) order when leaving scope, even if an exception or `AbortSignal` interrupts execution:

```ts
export class ScopedSession implements AsyncDisposable {
  readonly id: string;
  #closed = false;

  constructor(id: string) {
    this.id = id;
  }

  async [Symbol.asyncDispose](): Promise<void> {
    if (!this.#closed) {
      this.#closed = true;
      await flushAuditLog(this.id);
    }
  }
}

export async function runAssessment(id: string): Promise<void> {
  await using session = new ScopedSession(id);
  // Even if the next line throws, session[Symbol.asyncDispose]() is guaranteed to run.
  await executePipeline(session.id);
}
```
For ad-hoc cleanup of third-party resources that don't yet implement `Symbol.asyncDispose`, use the native `AsyncDisposableStack` (`stack.defer(async () => await pool.end())`).

---

## 7. Core Node.js Runtime Concepts for Python Engineers

The biggest bugs Python developers write in Node.js come from subtle misconceptions about concurrency, blocking, and resource lifetimes. Mastering these seven concepts gives you a reliable mental model of what V8 and Node are actually doing.

### 7.1 The Event Loop, V8, and libuv

Node.js is **not** "single-threaded" in the OS sense — rather, **your JavaScript executes on a single main thread** (inside Google's V8 engine), while **libuv** delegates asynchronous I/O beneath it:

```text
┌────────────────────────────────────────────────────────────────────┐
│                     Your TypeScript / JS Code                      │
│               Single V8 Call Stack + Microtask Queue               │
│        (sync code, Promise .then/await, queueMicrotask)            │
└───────────────────────────────┬────────────────────────────────────┘
                                │ schedules async ops / receives callbacks
┌───────────────────────────────▼────────────────────────────────────┐
│                        libuv Event Loop                            │
│  Phases: [ timers ] -> [ pending ] -> [ I/O poll ] -> [ check ]    │
│                                              -> [ close callbacks ]│
└───────────────┬──────────────────────────────────┬─────────────────┘
                │                                  │
   ┌────────────▼────────────┐        ┌────────────▼─────────────┐
   │   OS Async Primitives   │        │   libuv Thread Pool      │
   │ (epoll / kqueue / IOCP) │        │  (default: 4 threads,    │
   │  TCP, HTTP, Sockets     │        │   UV_THREADPOOL_SIZE)    │
   │                         │        │  fs, dns.lookup, crypto, │
   │                         │        │  zlib compression        │
   └─────────────────────────┘        └──────────────────────────┘
```

Critical subtleties:
1. **Microtasks run between every phase (and immediately after the call stack empties):** Resolved `Promise` continuations (`await`) and `queueMicrotask()` drain completely before the event loop advances to the next I/O or timer phase. Recursively scheduling microtasks without yielding will starve timers and network I/O indefinitely.
2. **Timers are minimum delays, not exact schedules:** `setTimeout(fn, 100)` guarantees *at least* 100 ms; if the main thread is busy for 300 ms, the timer fires late.
3. **Promises are eager, unlike Python coroutines:**
   - In Python: `coro = fetch_doc(id)` does **nothing** until you `await coro` or wrap it in `asyncio.create_task(coro)`.
   - In JavaScript: `const promise = fetchDoc(id)` **immediately starts executing** `fetchDoc`! Creating a promise and forgetting to handle its rejection triggers an `unhandledRejection` crash in modern Node.js.

### 7.2 Event-Loop Blocking and Worker Threads

Because every concurrent HTTP request, SSE stream, and timer shares that **one** JS thread, **any synchronous CPU-heavy or blocking I/O work freezes the entire process for all users**:

- **Common event-loop blockers in AI/backend services:**
  - `fs.readFileSync()` / `fs.writeFileSync()` inside request handlers (fine at CLI startup; forbidden inside HTTP handlers).
  - Parsing or stringifying multi-megabyte JSON payloads synchronously.
  - Heavy chunking, PDF/text tokenization, BM25 scoring, cosine similarity over large arrays, or catastrophic-backtracking regexes.
  - **The `node:sqlite` caveat:** Node 26's built-in `node:sqlite` (`Database` / `DatabaseSync`) is **strictly synchronous**. Fast sub-millisecond point lookups are fine for CLIs, prototypes, and local agent state, but slow full-table scans or heavy disk writes inside an HTTP server will block incoming requests.
- **The escape hatch — `node:worker_threads`:**
  When you genuinely need CPU-bound work (embeddings post-processing, local tokenization, heavy parsing), offload it to a Worker Thread (or a pool like `piscina`). Each worker runs its own isolated V8 instance and event loop, communicating via structured cloning or zero-copy `SharedArrayBuffer` / `ArrayBuffer` transfers. (In Python mental-model terms: think `ProcessPoolExecutor` / `asyncio.to_thread`, except lighter weight than OS processes and without a shared GIL.)

### 7.3 Asynchronous Concurrency and Bounded Parallelism

Know the four `Promise` combinators cold:

| Combinator | Behavior | Best Use Case |
| :--- | :--- | :--- |
| `Promise.all(list)` | Runs concurrently; resolves when **all** succeed; **rejects immediately** on first error. | Fetching 2–3 mandatory parallel inputs (e.g., `compatibility` + `consistency` branches). |
| `Promise.allSettled(list)` | Waits for **all** to finish; never rejects; returns `{ status: "fulfilled", value } \| { status: "rejected", reason }`. | Batch evaluations, multi-source retrieval where partial failure is acceptable. |
| `Promise.race(list)` | Settles with the **first** promise to fulfill *or* reject. | Racing fallback providers (prefer `AbortSignal.timeout()` over `Promise.race` for timeouts!). |
| `Promise.any(list)` | Resolves with the **first fulfillment**; rejects with `AggregateError` only if *all* fail. | Hedged read requests across replicas. |

**Two classic traps to avoid:**
1. **Never use `array.forEach(async (item) => ...)`:** `Array.prototype.forEach` ignores returned promises, runs all iterations concurrently without awaiting any of them, and swallows errors into unhandled rejections. Use `for (const item of items) { await ... }` for sequential work, or bounded concurrency for parallel work.
2. **Never run unbounded `Promise.all` over large lists of LLM calls:** Mapping 500 evaluation prompts into `Promise.all(prompts.map(callLlm))` fires 500 simultaneous HTTP requests, triggering instant `429 Too Many Requests` errors and socket exhaustion. Always bound concurrency:

```ts
export async function mapWithConcurrency<TInput, TOutput>(
  items: readonly TInput[],
  concurrency: number,
  worker: (item: TInput, index: number) => Promise<TOutput>,
): Promise<TOutput[]> {
  if (concurrency < 1) throw new RangeError("concurrency must be >= 1");

  const results = new Array<TOutput>(items.length);
  let nextIndex = 0;

  async function runWorker(): Promise<void> {
    while (nextIndex < items.length) {
      const current = nextIndex++;
      const item = items[current];
      if (item === undefined) break;
      results[current] = await worker(item, current);
    }
  }

  const workerCount = Math.min(concurrency, items.length);
  await Promise.all(Array.from({ length: workerCount }, () => runWorker()));
  return results;
}
```
*(In larger projects, libraries like `p-limit` or `p-queue` provide this out of the box.)*

### 7.4 Cancellation and Timeouts with `AbortSignal`

Hand-rolling timeouts with `Promise.race` + `setTimeout` is a notorious leak: the caller stops waiting, **but the underlying HTTP socket and LLM generation keep running in the background**.

Node.js standardizes cooperative cancellation around **`AbortController`**, **`AbortSignal.timeout(ms)`**, and **`AbortSignal.any([...])`**:

```ts
export async function fetchWithDeadline(
  url: string,
  options: { body: unknown; timeoutMs: number; signal?: AbortSignal },
): Promise<unknown> {
  // Combine caller cancellation (e.g., client disconnected) with a hard per-call deadline
  const signals: AbortSignal[] = [AbortSignal.timeout(options.timeoutMs)];
  if (options.signal) {
    signals.push(options.signal);
  }
  const combinedSignal = AbortSignal.any(signals);

  const response = await fetch(url, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify(options.body),
    signal: combinedSignal,
  });

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${await response.text()}`);
  }
  return response.json();
}
```
**Production rule:** Every async port or service method that performs network I/O, LLM calls, or long loops should accept an optional `signal?: AbortSignal` parameter and forward it downstream (including into OpenAI/Anthropic/LangGraph SDK calls and `node:timers/promises` `setTimeout(ms, undefined, { signal })`). Inside custom loops, call `signal?.throwIfAborted()` at iteration boundaries.

### 7.5 Streams, Web Streams, Async Iterables, and Backpressure

Streaming is central to applied AI engineering (LLM token streams, Server-Sent Events, chunking large corpora, reading NDJSON datasets). Node.js exposes two stream families unified by one clean consumption interface:

1. **Node.js Streams (`node:stream`)**: Classic `Readable`, `Writable`, `Transform` streams used by `node:fs`, `node:zlib`, and `node:http`. **Never** chain `.pipe()` manually without error handling — always use `pipeline` from `node:stream/promises`, which handles **backpressure** (pausing fast producers when slow consumers fill buffers) and automatically destroys streams on error:
   ```ts
   import { createReadStream, createWriteStream } from "node:fs";
   import { pipeline } from "node:stream/promises";
   import { createGzip } from "node:zlib";

   await pipeline(
     createReadStream("corpus.ndjson"),
     createGzip(),
     createWriteStream("corpus.ndjson.gz"),
   );
   ```
2. **Web Streams (`ReadableStream`, `TransformStream`, `WritableStream`)**: Standard across `fetch().body`, Hono, Vercel AI SDK, and MCP transports.
3. **The Universal Bridge — `AsyncIterable<T>` (`for await...of`):**
   Both Node Streams and Web `ReadableStream`s implement `[Symbol.asyncIterator]`. In application code, **model streaming outputs as `AsyncIterable<TokenChunk>`** rather than binding domain/application layers to Node or Web stream classes:
   ```ts
   export async function* parseSseDataLines(
     body: ReadableStream<Uint8Array>,
   ): AsyncGenerator<string> {
     const decoder = new TextDecoder();
     let buffer = "";

     for await (const chunk of body) {
       buffer += decoder.decode(chunk, { stream: true });
       const lines = buffer.split("\n");
       buffer = lines.pop() ?? "";

       for (const line of lines) {
         if (line.startsWith("data: ")) {
           yield line.slice(6).trim();
         }
       }
     }
   }
   ```

### 7.6 Request-Scoped Context with `AsyncLocalStorage`

Passing `requestId`, `traceId`, or `userId` as an extra argument through 8 layers of functions ("prop drilling") pollutes every signature. Node's **`AsyncLocalStorage`** (backed by V8's fast `AsyncContextFrame` in Node 24/26) is the exact equivalent of Python's `contextvars.ContextVar`:

```ts
import { AsyncLocalStorage } from "node:async_hooks";

export interface RequestContext {
  readonly requestId: string;
  readonly startedAtMs: number;
}

export const requestContext = new AsyncLocalStorage<RequestContext>();

export function getRequestId(): string | undefined {
  return requestContext.getStore()?.requestId;
}

// Wrap each incoming HTTP request or agent run once at the boundary:
export function runWithRequestContext<T>(ctx: RequestContext, fn: () => T): T {
  return requestContext.run(ctx, fn);
}
```
Any synchronous or deeply nested `async`/`await` function inside `fn()` — including your Pino logger mixin or outbound HTTP client — can call `getRequestId()` and receive the exact isolated context for that concurrent request.

### 7.7 Process Lifecycle and Graceful Shutdown

Production Node.js servers (Tier 3 studies and real services) never simply kill connections when Docker or Kubernetes sends `SIGTERM`. A disciplined `src/server.ts` handles:

1. **Graceful signal handling (`SIGINT` for Ctrl+C, `SIGTERM` for containers):** Stop accepting new connections, wait for in-flight requests/assessments to drain within a bounded timeout, close DB/Redis clients, and exit cleanly (`0`).
2. **Fatal process errors (`unhandledRejection`, `uncaughtException`):** Log structured fatal details and **exit with code `1`** so the process supervisor restarts a clean process — never try to keep running after an `uncaughtException` leaves memory state corrupted.
3. **Runaway script guard (`--process-timeout`):** For batch/agent scripts (`src/index.ts`), Node 26.11+ supports `node --process-timeout=2m src/index.ts` to guarantee an infinite agent loop or dangling socket cannot hang CI forever.

```ts
// Minimal graceful shutdown skeleton in src/server.ts
async function shutdown(signal: string): Promise<void> {
  logger.info({ signal }, "Shutting down gracefully...");
  const forceExitTimer = setTimeout(() => {
    logger.error("Graceful shutdown timed out; forcing exit.");
    process.exit(1);
  }, 10_000).unref(); // .unref() prevents this timer from keeping the event loop alive on its own

  try {
    await server.close();
    await dbPool.end();
    clearTimeout(forceExitTimer);
    process.exit(0);
  } catch (err) {
    logger.error({ err }, "Error during shutdown");
    process.exit(1);
  }
}

process.once("SIGINT", () => void shutdown("SIGINT"));
process.once("SIGTERM", () => void shutdown("SIGTERM"));
```
Notice `.unref()` on the failsafe timer — a classic senior Node.js idiom that lets the process exit immediately once all real work closes without waiting for the 10-second timer.

---

## 8. Production Engineering Practices Adapted for Lab Studies

### 8.1 Testing with `node:test` and Dependency Injection

Node.js 26 ships a mature, zero-dependency built-in test runner (`node:test`) paired with `node:assert/strict`. By default, `node --test` discovers files matching `**/*.test.ts`, `test/**/*.ts`, etc., executes them natively via type stripping, supports watch mode (stabilized in v26.14), tag filtering (`testTagFilters` in v26.2), and `--test-forbid-only` (v26.14) to block accidentally committed `.only` tests in CI.

*(Note: `--experimental-test-coverage` and `mock.module()` remain experimental in Node 26.14. Prefer explicit dependency injection over module-level monkey-patching — it produces cleaner architecture and deterministic tests!)*

```ts
import { describe, it } from "node:test";
import assert from "node:assert/strict";
import { createTriageService, type LlmClient } from "../src/application/triage-service.ts";

describe("createTriageService", () => {
  it("returns validated verdict using an in-memory fake LLM client", async () => {
    const fakeLlm: LlmClient = {
      async completeJson() {
        return {
          verdict: "compatible",
          confidence: 0.91,
          citations: ["Clause 4.2"],
          rationale: "Garage collision is covered under standard hull terms.",
        };
      },
    };

    const service = createTriageService({ llm: fakeLlm, model: "fake-model" });
    const result = await service.evaluate({ id: "c-1", narrative: "Backed into garage gate." });

    assert.equal(result.verdict, "compatible");
    assert.deepEqual(result.citations, ["Clause 4.2"]);
  });
});
```

**When to add Vitest:** Stick to `node:test` for all standalone studies in `nodejs-ai-lab`. Reach for **Vitest** in larger production services when you want snapshot testing, rich coverage reports, JUnit/HTML reporters, or advanced module/timer mocking ergonomics.

### 8.2 Structured Logging with Pino and Correlation IDs

`console.log` is acceptable in Tier 1 micro-experiments, but it lacks log levels, structured JSON fields, secret redaction, and correlation IDs. In production Node.js backends, **Pino** is the gold standard (typically 5–8x faster than legacy Winston because it writes newline-delimited JSON with minimal serialization overhead).

Pair Pino with `AsyncLocalStorage` and redaction so every log line automatically carries `requestId` and never leaks credentials:

```ts
import pino from "pino";
import { getRequestId } from "./request-context.ts";

export function createLogger(level: string = "info") {
  return pino({
    level,
    redact: {
      paths: ["req.headers.authorization", "*.apiKey", "*.LLM_API_KEY", "*.password"],
      censor: "[REDACTED]",
    },
    mixin() {
      const requestId = getRequestId();
      return requestId ? { requestId } : {};
    },
  });
}
```
During local development, pipe stdout through `pino-pretty` (`npm run dev | npx pino-pretty`) rather than installing pretty-printing transport code into your production logging path.

### 8.3 Static Quality Gates: Type Checking, Biome, and Oxlint

Your Python quality gate (`ruff` + `mypy` + `pytest`) translates cleanly to modern Node.js:

1. **Type Checking (mandatory in every study):** `tsc --noEmit` powered by TypeScript 7.
2. **Formatting & Linting (optional for tiny studies, standard in production):**
   - **Biome v2 (`@biomejs/biome`):** The closest equivalent to Python's **Ruff** — a single Rust binary combining a Prettier-compatible formatter, 500+ lint rules, and an import organizer in one `biome.json` file, running roughly 15–56x faster than ESLint. Best greenfield choice for backend TypeScript services.
   - **Oxlint:** Ultra-fast Rust linter from the Oxc toolchain; supports stable **type-aware linting** via `tsgolint` on TypeScript 7+. Great for massive monorepos wanting deep type-aware rules (e.g., catching floating/unawaited promises).
   - **ESLint v10:** Flat config (`eslint.config.js`) is mandatory as of v10. Still relevant if a team relies on specialized third-party ESLint plugins not yet ported to Biome or Oxlint.

Recommended local gate script in `package.json`:
```json
"check": "biome check . && tsc --noEmit && node --test"
```

### 8.4 Security and Secrets Hygiene

- **Never commit `.env`:** Commit `.env.example` with placeholder values only; keep `.env` in root `.gitignore`.
- **Never log `config` or `process.env`:** Log only safe startup fields (`port`, `nodeEnv`, `llmModel`).
- **Validate all external input before use:** Use Zod on HTTP bodies, query params, webhooks, and LLM tool-call arguments (treat LLM tool arguments as *untrusted input* — especially when tools touch files, SQL, or HTTP!).
- **Node Permission Model (`--permission`):** Node.js ships a built-in runtime permission model (`--permission --allow-fs-read=... --allow-fs-write=...`, with `--allow-net` still experimental in v26.14) useful for sandboxing untrusted agent/code-execution experiments.

---

## 9. Backend and Applied AI Ecosystem Map

### 9.1 HTTP Frameworks

| Framework | Architectural Style | Strengths in 2026 | Native Node 26 Type-Stripping Fit | Best Used When |
| :--- | :--- | :--- | :--- | :--- |
| **Fastify v5** | Plugin + Schema-first (Ajv/Zod + Pino built in) | Best-in-class JSON Schema validation/serialization throughput, OpenAPI generation, encapsulated plugins. | **Excellent** (zero decorators needed). | Production REST APIs & microservices (closest peer to FastAPI). |
| **Hono v4** | Web Standards (`Request`/`Response`), minimal middleware | Ultra-clean TS ergonomics, native SSE/Web Streams helpers, high throughput via `@hono/node-server`, portable across Node/Edge/Bun. | **Excellent** (zero decorators needed). | AI streaming APIs, lightweight HTTP/SSE proxies, lab studies. |
| **Express v5** | Classic imperative middleware (`req, res, next`) | Massive legacy ecosystem; v5 finally handles rejected `async` route handlers natively. | **Excellent**. | Maintaining legacy services or integrating Express-only middleware. |
| **NestJS v12** | Enterprise DI, Modules, Decorators (Angular/Spring-like) | Strong conventions across large multi-squad teams. | **Requires build step** (`emitDecoratorMetadata` is non-erasable). | Large enterprise teams standardizing on OOP/DI conventions. |

### 9.2 Persistence and Caching

- **PostgreSQL Drivers:** `pg` (battle-tested, ubiquitous) or `postgres` (`postgres.js`, fast tagged-template SQL).
- **Query Builders & ORMs:**
  - **Drizzle ORM** / **Kysely:** SQL-first, strongly typed TypeScript query builders with zero magic and great `pgvector` compatibility. (Closest in control to SQLAlchemy Core.)
  - **Prisma:** Schema-first ORM with generated client and migrations (heavier build/codegen step).
- **Embedded Local Storage:** Built-in **`node:sqlite`** (`Database` class in v26.11+) for local study state, evaluation caches, and CLI prototypes — remember its synchronous execution model.
- **Redis & Queues:** `redis` (official client) or `ioredis`; **BullMQ** for durable Redis-backed background job queues (equivalent to Celery/ARQ in Python).

### 9.3 Applied AI and Agentic Libraries

- **Official Model SDKs:** `openai`, `@anthropic-ai/sdk`, `@google/genai` — all first-class TypeScript, streaming-capable, and accept `AbortSignal`.
- **Agent Orchestration:** `@langchain/langgraph` + `@langchain/core` (directly mirrors Python LangGraph state graphs, conditional edges, and checkpoints).
- **Provider-Agnostic AI / Streaming:** Vercel **AI SDK** (`ai`) — clean Zod v4 structured output (`generateObject`/`streamObject`), tool loops, and Web Streams SSE integration.
- **Tool & Context Protocols:** **`@modelcontextprotocol/sdk`** (Model Context Protocol servers/clients over stdio and Streamable HTTP/SSE) — TypeScript is a primary reference ecosystem for MCP.

---

## 10. End-to-End Blueprint: A Production-Shaped Study

Below is a complete Tier 2 study skeleton (`studies/claim-triage-study/`) demonstrating every principle in this guide: clean dependency flow, erasable TypeScript 7 syntax, explicit `.ts` imports, Zod v4 validation, `AbortSignal` timeouts, factory DI, and zero-network `node:test` verification.

```text
studies/claim-triage-study/
├── .nvmrc                          # "26"
├── .env.example
├── README.md
├── package.json
├── package-lock.json
├── tsconfig.json                   # Copied from ../../templates/tsconfig.json
├── src/
│   ├── config.ts                   # Fail-fast Zod env parsing
│   ├── domain/
│   │   └── triage.ts               # Pure types, `as const` enums, domain errors, pure logic
│   ├── application/
│   │   └── triage-service.ts       # Port interface + factory use case + boundary Zod parsing
│   ├── infrastructure/
│   │   └── http-llm-client.ts      # Concrete Undici fetch adapter + AbortSignal deadlines
│   └── index.ts                    # Thin composition root & process error boundary
└── tests/
    └── triage-service.test.ts      # Deterministic unit tests using node:test + fake port
```

#### `src/domain/triage.ts` (Pure Domain — Zero External Imports)
```ts
export const Verdict = {
  Compatible: "compatible",
  Incompatible: "incompatible",
  InsufficientInformation: "insufficient_information",
} as const;

export type Verdict = (typeof Verdict)[keyof typeof Verdict];

export interface ClaimNarrative {
  readonly policyRef: string;
  readonly rawText: string;
}

export interface TriageRecommendation {
  readonly verdict: Verdict;
  readonly confidence: number;
  readonly citations: readonly string[];
  readonly rationale: string;
}

export class DomainError extends Error {
  readonly code: string;

  constructor(code: string, message: string, options?: { cause?: unknown }) {
    super(message, options);
    this.name = new.target.name;
    this.code = code;
  }
}

/** Deterministic confidence ceiling applied after model output (mirrors Python domain rule). */
export function applyConfidenceCeiling(rec: TriageRecommendation): TriageRecommendation {
  const maxAllowed = rec.citations.length === 0 ? 0.5 : 0.95;
  return {
    ...rec,
    confidence: Math.min(rec.confidence, maxAllowed),
  };
}
```

#### `src/application/triage-service.ts` (Port + Orchestration + Boundary Validation)
```ts
import * as z from "zod";
import {
  applyConfidenceCeiling,
  DomainError,
  Verdict,
  type ClaimNarrative,
  type TriageRecommendation,
} from "../domain/triage.ts";

export interface StructuredLlmPort {
  generateJson(input: {
    readonly systemPrompt: string;
    readonly userPrompt: string;
    readonly jsonSchema: Record<string, unknown>;
    readonly signal?: AbortSignal;
  }): Promise<unknown>;
}

const ModelOutputSchema = z.object({
  verdict: z.enum([Verdict.Compatible, Verdict.Incompatible, Verdict.InsufficientInformation]),
  confidence: z.number().min(0).max(1),
  citations: z.array(z.string().min(1)),
  rationale: z.string().min(10),
});

const ModelOutputJsonSchema = z.toJSONSchema(ModelOutputSchema);

export interface TriageServiceDeps {
  readonly llm: StructuredLlmPort;
}

export function createTriageService({ llm }: TriageServiceDeps) {
  return {
    async assess(claim: ClaimNarrative, signal?: AbortSignal): Promise<TriageRecommendation> {
      if (claim.rawText.trim().length < 20) {
        throw new DomainError("NARRATIVE_TOO_SHORT", "Claim narrative must be at least 20 chars.");
      }

      const rawOutput = await llm.generateJson({
        systemPrompt: "Evaluate claim compatibility against policy terms and cite clauses.",
        userPrompt: `Policy: ${claim.policyRef}\nNarrative: ${claim.rawText}`,
        jsonSchema: ModelOutputJsonSchema,
        signal,
      });

      const parsed = ModelOutputSchema.safeParse(rawOutput);
      if (!parsed.success) {
        throw new DomainError(
          "INVALID_MODEL_OUTPUT",
          `Model returned malformed triage JSON:\n${z.prettifyError(parsed.error)}`,
        );
      }

      return applyConfidenceCeiling(parsed.data);
    },
  };
}
```

#### `src/infrastructure/http-llm-client.ts` (Concrete Adapter + `AbortSignal`)
```ts
import type { StructuredLlmPort } from "../application/triage-service.ts";

export interface HttpLlmClientConfig {
  readonly baseUrl: string;
  readonly apiKey: string;
  readonly model: string;
  readonly timeoutMs: number;
}

export function createHttpLlmClient(cfg: HttpLlmClientConfig): StructuredLlmPort {
  return {
    async generateJson({ systemPrompt, userPrompt, jsonSchema, signal }) {
      const signals: AbortSignal[] = [AbortSignal.timeout(cfg.timeoutMs)];
      if (signal) signals.push(signal);

      const response = await fetch(`${cfg.baseUrl}/chat/completions`, {
        method: "POST",
        headers: {
          "content-type": "application/json",
          authorization: `Bearer ${cfg.apiKey}`,
        },
        body: JSON.stringify({
          model: cfg.model,
          messages: [
            { role: "system", content: systemPrompt },
            { role: "user", content: userPrompt },
          ],
          response_format: {
            type: "json_schema",
            json_schema: { name: "triage_recommendation", strict: true, schema: jsonSchema },
          },
        }),
        signal: AbortSignal.any(signals),
      });

      if (!response.ok) {
        const body = await response.text();
        throw new Error(`LLM HTTP ${response.status}: ${body.slice(0, 300)}`);
      }

      const payload = (await response.json()) as {
        choices?: Array<{ message?: { content?: string } }>;
      };
      const content = payload.choices?.[0]?.message?.content;
      if (typeof content !== "string") {
        throw new Error("LLM response missing message content.");
      }
      return JSON.parse(content) as unknown;
    },
  };
}
```

#### `src/index.ts` (Thin Composition Root)
```ts
import { loadConfig } from "./config.ts";
import { createTriageService } from "./application/triage-service.ts";
import { createHttpLlmClient } from "./infrastructure/http-llm-client.ts";

async function main(): Promise<void> {
  const config = loadConfig();

  const llm = createHttpLlmClient({
    baseUrl: config.LLM_BASE_URL,
    apiKey: config.LLM_API_KEY,
    model: config.LLM_MODEL,
    timeoutMs: config.LLM_TIMEOUT_MS,
  });

  const triageService = createTriageService({ llm });

  const startedAt = Temporal.Now.instant();
  const recommendation = await triageService.assess({
    policyRef: "15414.610650/2024-59",
    rawText: "Backed into the home garage gate causing bumper damage estimated at R$ 4,500.",
  });
  const elapsedMs = startedAt.until(Temporal.Now.instant()).total("milliseconds");

  console.log(JSON.stringify({ elapsedMs, recommendation }, null, 2));
}

try {
  await main();
} catch (err) {
  console.error(Error.isError(err) ? err.stack ?? err.message : String(err));
  process.exitCode = 1;
}
```

#### `tests/triage-service.test.ts` (Deterministic Zero-Network Tests)
```ts
import { describe, it } from "node:test";
import assert from "node:assert/strict";
import { createTriageService, type StructuredLlmPort } from "../src/application/triage-service.ts";
import { DomainError, Verdict } from "../src/domain/triage.ts";

describe("triage-service", () => {
  it("caps confidence at 0.50 when model provides zero citations", async () => {
    const fakeLlm: StructuredLlmPort = {
      async generateJson() {
        return {
          verdict: Verdict.Compatible,
          confidence: 0.99,
          citations: [],
          rationale: "Looks consistent with standard auto coverage terms.",
        };
      },
    };

    const service = createTriageService({ llm: fakeLlm });
    const rec = await service.assess({
      policyRef: "POL-001",
      rawText: "Minor rear bumper collision while parking inside home garage.",
    });

    assert.equal(rec.verdict, Verdict.Compatible);
    assert.equal(rec.confidence, 0.5);
  });

  it("rejects narratives shorter than 20 characters before calling the LLM", async () => {
    let called = false;
    const fakeLlm: StructuredLlmPort = {
      async generateJson() {
        called = true;
        return {};
      },
    };

    const service = createTriageService({ llm: fakeLlm });

    await assert.rejects(
      () => service.assess({ policyRef: "POL-001", rawText: "Too short" }),
      (err: unknown) => err instanceof DomainError && err.code === "NARRATIVE_TOO_SHORT",
    );
    assert.equal(called, false);
  });
});
```

---

## 11. Anti-Patterns and Common Pitfalls Checklist

Keep this quick audit list handy when reviewing any study before committing:

| # | Anti-Pattern | Why It Breaks or Hurts | Senior Replacement |
| :---: | :--- | :--- | :--- |
| 1 | Using TypeScript `enum` or constructor parameter properties | Rejected by `erasableSyntaxOnly` and crashes under Node 26 native type stripping. | `as const` objects + union types; explicit `#private` or `readonly` class fields. |
| 2 | Omitting `import type` or `.ts` extensions | Node ESM crashes at runtime with `ERR_MODULE_NOT_FOUND` or missing export errors. | Always use explicit `.ts` extensions and `import type` (enforced by `tsconfig.json`). |
| 3 | Assuming `node src/index.ts` checks types | Node strips types without running `tsc` and completely ignores `tsconfig.json`. | Always run `npm run typecheck` (`tsc --noEmit`) before committing or merging. |
| 4 | Type-casting external JSON (`res.json() as MyType`) | Zero runtime protection — silently passes malformed HTTP/LLM payloads into business logic. | Validate at the boundary with **Zod v4** (`Schema.safeParse(raw)`). |
| 5 | `items.forEach(async (x) => ...)` | Drops returned promises, ignores ordering, triggers unhandled rejections. | `for (const x of items) await ...` (sequential) or `mapWithConcurrency(...)` (bounded parallel). |
| 6 | Unbounded `Promise.all(hugeList.map(callLlm))` | Hammers rate limits (`429`), exhausts sockets, spikes memory. | Bound concurrency with a worker pool / semaphore (e.g., 5–10 in-flight calls). |
| 7 | Hand-rolled `Promise.race` timeouts | Abandons the promise while the HTTP request & LLM generation keep running in the background. | `AbortSignal.timeout(ms)` composed via `AbortSignal.any([...])`. |
| 8 | Running `--watch` on LLM scripts | Every editor save re-executes the script and burns real API tokens. | Reserve `--watch` (`npm run dev`) strictly for HTTP/SSE/MCP servers. |
| 9 | Reading `process.env.FOO` deep inside services | Silent `undefined` bugs in production and painful testing. | Parse once at boot in `src/config.ts` with Zod and inject typed config. |
| 10 | Blocking the event loop in HTTP servers | Sync `fs.*Sync`, massive JSON parsing, or slow synchronous `node:sqlite` queries freeze *all* concurrent requests. | Use `node:fs/promises`, streaming, `node:worker_threads` for CPU tasks, or async DB drivers under load. |
| 11 | Deep `index.ts` barrel re-exports everywhere | Triggers circular dependency bugs, slower test startup, and opaque stack traces. | Import directly from concrete module files (`./domain/triage.ts`). |
| 12 | Catching `catch (err: any)` or losing error causes | Masks non-`Error` throws and erases root-cause stack traces in logs. | `catch (err: unknown)`, check with `Error.isError(err)`, rethrow with `{ cause: err }`. |