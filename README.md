# nodejs-ai-lab

An organized experimentation and study environment for exploring **Node.js and
TypeScript** in the context of applied AI engineering — covering APIs, agent
orchestration, service integrations, and ecosystem tooling.

Rather than a single application, this repository is structured as a collection
of small, self-contained technical experiments designed to be easy to browse,
run, and evaluate independently.

## Scope and purpose

  **What this repository is:** A hands-on engineering lab used to test
  concepts, validate how architectural patterns from my primary Python stack
  translate to Node.js/TypeScript, and document practical findings along the
  way.
  
  **What this repository is not:** A monolithic application, a production
  service, or a primary portfolio showcase.

## Repository architecture

This repository intentionally **does not use a shared root `package.json`** or
a heavy monorepo orchestrator. Each experiment under `experiments/` is a fully
independent Node.js project with its own dependencies, lockfile, configuration,
and documentation.

```text
nodejs-ai-lab/
├── README.md                    # Repository guide, scope, and conventions (this file)
├── .gitignore                   # Shared ignore rules for Node.js, env files, and local state
├── docs/                        # Optional cross-cutting notes and ecosystem comparisons
└── experiments/                 # Self-contained technical experiments
    └── <experiment-name>/       # One isolated directory per topic or prototype
        ├── README.md            # What is being tested, setup steps, and key takeaways
        ├── package.json         # Isolated dependencies and runnable scripts
        ├── package-lock.json    # Pinned dependency versions for reproducibility
        ├── tsconfig.json        # TypeScript compiler config (when using TypeScript)
        ├── .env.example         # Template of required environment variables (when needed)
        ├── src/                 # Experiment source code
        └── tests/               # Focused verification tests (when applicable)

```

### Why isolated packages per experiment?

Prioritizes **dependency freedom**, **zero monorepo friction**, and an **independent lifecycle** 
so prototypes can evolve or be removed without affecting the rest of the lab.

## Organization conventions

To keep the lab easy to navigate for both the author and external readers, each
experiment follows a lightweight set of rules:

1. **Descriptive folder naming:** Experiments live under `experiments/` using
   clear lowercase `kebab-case` names that reflect the topic or capability
   being explored.
2. **Mandatory local `README.md`:** Every experiment documents four essentials:
   - the question, pattern, or technology being tested;
   - the stack and runtime requirements;
   - exact commands to install and run it;
   - brief technical notes or takeaways (what worked, trade-offs, and limits).
3. **Predictable `npm` scripts:** Where applicable, each `package.json` exposes
   consistent script names (`dev`, `build`, `typecheck`, `test`) so navigating
   between experiments stays uniform.
4. **Secrets hygiene:** API keys and local settings live strictly in `.env`
   files (ignored by Git). Any required variables are documented in a committed
   `.env.example`.
5. **Explicit runtime baseline:** Experiments target modern **Node.js LTS**
   (declared via `engines` in `package.json` or a `.nvmrc` file when relevant)
   and favor strict TypeScript when testing typed architectures.

## How to explore and run an experiment

Because instructions are specific to each experiment, this root `README.md`
only provides the general workflow:

1. Browse the `experiments/` directory and pick a topic of interest.
2. Open the experiment's local `README.md` to understand its goal, stack, and
   prerequisites.
3. Navigate into the folder and install its isolated dependencies:

```bash
cd experiments/<experiment-name>
npm install
```

4. If the experiment includes an `.env.example`, copy it to `.env` and fill in
   the required values:

```bash
cp .env.example .env
```

5. Run the experiment using the scripts documented in its local `README.md`
   (typically `npm run dev`, `npm run typecheck`, or `npm test`).


## Are you interested in applied AI/ML?

If you would like to learn more about AI Engineering or ML Engineering projects designed for production, check out the pinned projects on the main page of [my profile](https://github.com/wrlxavier).
