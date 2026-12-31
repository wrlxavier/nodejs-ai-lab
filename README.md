# nodejs-ai-lab

An organized study and exploration environment for **Node.js and TypeScript**
in the context of applied AI engineering — covering APIs, agent orchestration,
service integrations, and ecosystem tooling.

Rather than a single application, this repository is structured as a collection
of small, self-contained technical studies designed to be easy to browse, run,
and evaluate independently.

## Scope and purpose

**What this repository is:** A hands-on engineering lab used to explore
concepts, see how architectural patterns from my primary Python stack translate
to Node.js/TypeScript, and document practical findings along the way.

**What this repository is not:** A monolithic application, a production
service, or a primary portfolio showcase.

## Repository architecture

This repository intentionally **does not use a shared root `package.json`** or
a heavy monorepo orchestrator. Each study under `studies/` is a fully
independent Node.js project with its own dependencies, lockfile, configuration,
and documentation.

```text
nodejs-ai-lab/
├── README.md                    # Repository guide, scope, and conventions (this file)
├── .gitignore                   # Shared ignore rules for Node.js, env files, and local state
├── docs/                        # Optional cross-cutting notes and ecosystem comparisons
├── studies/                     # Self-contained technical studies
│   └── <study-name>/            # One isolated directory per topic or prototype
│       ├── README.md            # What is being explored, setup steps, and key takeaways
│       ├── package.json         # Isolated dependencies and runnable scripts
│       ├── package-lock.json    # Pinned dependency versions for reproducibility
│       ├── tsconfig.json        # TypeScript compiler config (when using TypeScript)
│       ├── .env.example         # Template of required environment variables (when needed)
│       ├── src/                 # Study source code
│       └── tests/               # Focused verification tests (when applicable)
└── templates/                   # Reusable configuration templates (e.g., tsconfig.json)
```

### Why isolated packages per study?

This layout prioritizes **dependency freedom**, **zero monorepo friction**, and
an **independent lifecycle**, so individual studies can evolve or be removed
without affecting the rest of the lab.

## Organization conventions

To keep the lab easy to navigate for both the author and external readers, each
study follows a lightweight set of rules:

1. **Descriptive folder naming:** Studies live under `studies/` using clear
   lowercase `kebab-case` names that reflect the topic or capability being
   explored.
2. **Mandatory local `README.md`:** Every study documents four essentials:
   - the question, pattern, or technology being explored;
   - the stack and runtime requirements;
   - exact commands to install and run it;
   - brief technical notes or takeaways (what worked, trade-offs, and limits).
3. **Predictable `npm` scripts:** Where applicable, each `package.json` exposes
   consistent script names (`dev`, `build`, `typecheck`, `test`) so navigating
   between studies stays uniform.
4. **Secrets hygiene:** API keys and local settings live strictly in `.env`
   files (ignored by Git). Any required variables are documented in a committed
   `.env.example`.
5. **Explicit runtime baseline:** Studies target modern **Node.js LTS**
   (declared via `engines` in `package.json` or a `.nvmrc` file when relevant)
   and favor strict TypeScript when exploring typed architectures.

## How to explore and run a study

Because instructions are specific to each study, this root `README.md` only
provides the general workflow:

1. Browse the `studies/` directory and pick a topic of interest.
2. Open the study's local `README.md` to understand its goal, stack, and
   prerequisites.
3. Navigate into the folder and install its isolated dependencies:

   ```bash
   cd studies/<study-name>
   npm install
   ```

4. If the study includes an `.env.example`, copy it to `.env` and fill in the
   required values:

   ```bash
   cp .env.example .env
   ```

5. Run the study using the scripts documented in its local `README.md`
   (typically `npm run dev`, `npm run typecheck`, or `npm test`).

## Are you interested in applied AI/ML?

If you would like to learn more about AI Engineering or ML Engineering projects
designed for production, check out the pinned repositories on
[my GitHub profile](https://github.com/wrlxavier).
