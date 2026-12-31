# nodejs-ai-lab

An organized experimentation and study environment for exploring **Node.js and
TypeScript** in the context of applied AI engineering — covering APIs, agent
orchestration, service integrations, and ecosystem tooling.

Rather than a single application, this repository is structured as a collection
of small, self-contained technical experiments designed to be easy to browse,
run, and evaluate independently.

## Scope and purpose

- **What this repository is:** A hands-on engineering lab used to test
  concepts, validate how architectural patterns from my primary Python stack
  translate to Node.js/TypeScript, and document practical findings along the
  way.
- **What this repository is not:** A monolithic application, a production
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


## Are you interested in applied AI/ML?

If you would like to learn more about AI Engineering or ML Engineering projects designed for production, check out the pinned projects on the main page of [my profile](https://github.com/wrlxavier).
