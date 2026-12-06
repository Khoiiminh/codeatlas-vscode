# CodeAtlas VS Code

The Visual Studio Code extension for CodeAtlas.

Responsibilities:
- Workspace detection
- Local engine integration
- JSON-RPC communication
- Architecture graph visualization
- Symbol exploration and source navigation

## Architecture

A light Clean Architecture ([ADR-0012](docs/adr/0012-vscode-extension-layering.md)): a small, host-free core with ports, and everything that touches VS Code or the engine process kept outside it.

```text
src/
├── core/            domain + application (use cases, ports); no `vscode` import
├── adapters/        engine (JSON-RPC, process lifecycle), vscode (settings, navigation, notifications), platform-api
├── presentation/    commands, providers, webview panel controllers
├── shared/          webview-protocol message types
└── extension.ts     composition root
webview-ui/          graph rendering front end
tests/               unit (core, no extension host), integration, architecture
```

See [`src/README.md`](src/README.md) for the import matrix.

## Build and checks

The Node version is pinned in `.node-version`; the minimum VS Code version is `engines.vscode` in `package.json`.

```sh
npm ci
npm run typecheck
npm run format:check         # Prettier, 4-space indent (npm run format fixes it)
npm run compile              # emits dist/extension.js
npm run check:architecture   # ESLint import bans + dependency-cruiser folder rules
```

CI (`.github/workflows/ci.yml`) runs the jobs `build` (which also checks formatting) and `architecture`. Mark both, `ci-ok` and `critical-review` as required in `protect-development` and `protect-main`.

Branches ([ADR-0013](https://github.com/Khoiiminh/codeatlas-engine/blob/development/docs/adr/0013-branch-promotion-and-rule-ownership.md)): work reaches `development` through pull requests, which must be up to date with `development` before they merge ("Require branches to be up to date before merging" in `protect-development`), so a squash merge lands exactly what CI tested. New pull requests default to base `main`, so set the base to `development`. `main` only moves forward to a commit of `development` (a fast-forward push by a maintainer on the `protect-main` bypass list, bypass mode Always), so both branches share one history. The `source-branch` check in `.github/workflows/branch-policy.yml` fails every pull request into `main`: even one from `development` would create new commits and split the two histories. `critical-review` fails them too, and a pull request cannot change that check. Make it required in `protect-main` only. `.github/CODEOWNERS` names the owner of every critical file. **Critical review** ([ADR-0017](https://github.com/Khoiiminh/codeatlas-engine/blob/development/docs/adr/0017-independent-verification-and-critical-review.md)): for each critical area a pull request changes, the required check `critical-review` opens a review thread that says what a person must read and check, and fails until a listed reviewer has resolved every thread ([how it works](.github/critical-review/README.md)). The required check `ci-ok` passes only if every other required job succeeded, because GitHub counts a skipped job as passed. The daily workflow `branch-rules` fails when the live branch rules are weaker than `.github/critical-review/rules.json` says. Releases are annotated `vX.Y.Z` tags on commits that `main` already points to; a tag is never moved or deleted, and a bad release gets a new patch version.

Engine contract types come from the pinned artifact in [`vendor/`](vendor/README.md) (`@codeatlas/contracts`, FND-03). They are used only in `src/adapters/engine` and `src/adapters/platform-api`.

## Decision records

See [`docs/adr/`](docs/adr/README.md).
