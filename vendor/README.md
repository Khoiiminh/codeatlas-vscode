# Vendored engine contract artifact

| Field | Value |
|---|---|
| File | `codeatlas-contracts-0.1.0.tgz` |
| Package | `@codeatlas/contracts` 0.1.0 (contract 0.1.0, protocol 0.1) |
| Source | `codeatlas-engine`, `packages/contracts` (`npm pack`), from the FND-03 change |
| SHA-256 | `f70f685abeee534f2d111335ba35147b35b7aa23d402a91872a0bc718a654d6c` |

This is the immutable, versioned contract artifact the extension pins (ADR-0009 rule 3). `package.json` depends on it as `file:vendor/codeatlas-contracts-0.1.0.tgz`, and `package-lock.json` records its integrity hash. Only `src/adapters/engine` and `src/adapters/platform-api` may import it (ESLint and dependency-cruiser, ADR-0012 rule 4). Never edit the tarball or copy schema files out of it.

**Reproduce:** check out the engine at the same change, then run `cd packages/contracts && npm ci && npm pack`. The tarball is byte-identical.

**Update** (until registry releases arrive with DIST-01):

1. Take the `codeatlas-contracts-<commit>` artifact from the engine's CI run on `main`, never from a pull request, or run `npm pack` yourself on that commit. Its SHA-256 must equal the one that run's `contracts` job printed.
2. Put the new `codeatlas-contracts-<version>.tgz` here and delete the old one.
3. Run `npm install --save-exact ./vendor/codeatlas-contracts-<version>.tgz`.
4. Update this table, then run `npm run typecheck` and `npm run check:architecture`.
