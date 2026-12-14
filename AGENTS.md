# AGENTS.md

Dial Coder is a terminal coding agent (the `dial` command) that runs changes through a multi-stage propose, critique and synthesize review pipeline before applying them.

There is no `CLAUDE.md` or `GEMINI.md` in this repo. `DIAL.md` is the per-project context file the CLI itself reads at runtime (`DEFAULT_CONTEXT_FILENAME` in `packages/core/src/tools/memoryTool.ts`). It is a product feature, not a contributor guide; this file is the guide.

## Commands

Node version: `.nvmrc` (currently 20). `package.json` requires Node >= 20. These are the steps CI runs (`.github/workflows/ci.yml`):

```
npm ci                                # install (do not use npm install in CI-like runs)
npm run check:lockfile                # lockfile sanity check
npm run lint:ci                       # ESLint, zero warnings (CI calls it via node scripts/lint.js --eslint)
npm run build                         # build all workspaces; tests in packages/cli import packages/core from dist/
npm run test:ci                       # vitest in every workspace plus scripts/tests
```

Other useful commands:

- `npm run format`: Prettier over the whole repo
- `npm run typecheck`: `tsc --noEmit` in each workspace
- `npm test --workspace=packages/core -- <path/to/file.test.ts>`: run one test file
- `npm run preflight`: clean, install, format, lint, build, typecheck and test in one go (slow)
- `npm run test:e2e`: integration tests in `integration-tests/` (not run in CI; may need API credentials)

## Project layout

- `packages/cli/`: the `dial` binary (`@dial-coder/cli`): yargs config in `src/config/config.ts`, Ink UI in `src/ui/`, slash commands in `src/ui/commands/`, translations in `src/i18n/`
- `packages/core/`: `@dial-coder/core`: the dialectic pipeline (`src/orchestrator/`, `src/agents/`), memory (`src/memory/`), LLM providers (`src/llm/`), and tools (`src/tools/`)
- `packages/test-utils/`: shared test helpers
- `packages/vscode-ide-companion/`: the VS Code companion extension
- `integration-tests/`: end-to-end tests run against a built CLI
- `scripts/`: build, lint, release and telemetry scripts
- `eslint-rules/`: custom ESLint rules (for example `no-relative-cross-package-imports`)
- `docs/`: developer docs and ADRs (`docs/adr/`)
- `documentation/`: user docs site (MkDocs, `documentation/mkdocs.yml`)

## Conventions

- TypeScript ESM. Tests are vitest files next to the code (`*.test.ts`) or in a local `__tests__/` folder.
- Import other packages by package name (`@dial-coder/core`), never by relative path; ESLint enforces this.
- Source files start with the `@license` / `SPDX-License-Identifier: Apache-2.0` header; copy it from a neighbouring file.
- User-facing strings in the CLI go through `t()` from `packages/cli/src/i18n/`.
- Headless output formats (`--output-format text|json|stream-json`) are documented in `documentation/docs/user-guide/headless.md`; keep them backward compatible.
- Commits follow Conventional Commits (`CONTRIBUTING.md`). User-facing changes update the docs in the same PR.

## What not to touch

- `package-lock.json`, except when you add or change a dependency on purpose.
- Generated files: `packages/cli/src/generated/` and `packages/core/src/generated/` (gitignored, produced by `npm run generate`), plus `dist/`, `coverage/` and `junit.xml`.
- Release and publishing: `scripts/version.js`, `scripts/prepare-package.js`, `scripts/get-release-version.js`, the `release:*` and `auth*` npm scripts, `Dockerfile`, and anything needing registry credentials. Release work is tracked in #99.
- `.github/workflows/`: ask on an issue first.
- README claims and install instructions: open or comment on an issue instead (see #97 and #98).

## Picking work

- Start with issues labelled `agent-ready`: https://github.com/tokenshore/dial-coder/issues?q=is%3Aissue+is%3Aopen+label%3Aagent-ready
- Project board: https://github.com/orgs/tokenshore/projects/1
- Comment on the issue to claim it before you start. One issue per PR, and link the issue in the PR.
- Run `npm run lint:ci`, `npm run build` and `npm run test:ci` before opening a PR.
