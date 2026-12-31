# Study Setup (`npm init` & `package.json`)

Each study under `studies/<study-name>/` is a standalone Node.js package. Instead of writing `package.json` by hand, initialize it with `npm` and configure only the fields required for modern backend TypeScript execution on **Node.js 26 LTS**.

## Quick Bootstrap

Run these commands inside a new study directory:

```bash
mkdir -p studies/<study-name>/src
cd studies/<study-name>

echo "26" > .nvmrc
npm init -y
npm pkg set private=true --json
npm pkg set \
  type="module" \
  engines.node=">=26.0.0" \
  scripts.start="node --env-file-if-exists=.env src/index.ts" \
  scripts.typecheck="tsc --noEmit" \
  scripts.test="node --test"

cp ../../templates/tsconfig.json .
npm install -D typescript @types/node
```

Install study-specific runtime dependencies normally (e.g., `npm install zod @langchain/langgraph @langchain/core`).

## Recommended `package.json` Fields

| Field | Value | Why |
| :--- | :--- | :--- |
| `private` | `true` | Prevents accidental publishing to npm. |
| `type` | `"module"` | Enables native ESM (`import`/`export`) without `.mjs` extensions. |
| `engines.node` | `">=26.0.0"` | Documents the minimum Node.js LTS runtime expected by the study. |
| `scripts.start` | `node --env-file-if-exists=.env src/index.ts` | Runs TypeScript natively via Node's built-in type stripping and loads `.env` if present. |
| `scripts.dev` | `node --watch --env-file-if-exists=.env src/server.ts` | **Servers only** (HTTP/SSE/MCP). Avoid `--watch` on standalone agent scripts so file saves do not trigger unintended LLM API calls. |
| `scripts.typecheck` | `tsc --noEmit` | Runs static type checking, since Node strips types without validating them. |
| `scripts.test` | `node --test` | Runs focused tests using Node's built-in test runner. |

## Notes

- **Relative imports:** With native TypeScript execution and ESM, include explicit `.ts` extensions in local imports (e.g., `import { graph } from "./graph.ts";`) and use `import type` for type-only imports.
- **No `build` step by default:** Only add a `build` script if a study explicitly explores bundling, transpilation, or container packaging.
- **Fallback runner (`tsx`):** If a study requires non-erasable TypeScript syntax (such as `enum` or decorators), install `tsx` locally (`npm install -D tsx`) and replace `node` with `tsx` in that study's scripts.
