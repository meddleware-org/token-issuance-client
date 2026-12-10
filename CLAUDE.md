# CLAUDE.md — @meddleware/token-issuance-client

## What this package is

The client for [`@meddleware/token-issuance-template-sui`](https://github.com/meddleware-org/token-issuance-template-sui):
everything an app needs to deploy a Sui coin from the template without the Sui CLI — the Move and
metadata rules, the compiled template module and its patcher, the publish and finalize transactions,
publish-result parsing, owned-token discovery and the downloadable source package. Apps (the token
deployer) keep only their UI, wallet wiring and form messages.

## Architectural invariants

- **Entry points stay apart.** `.` carries no wasm, bytecode or fflate; `./template` holds the wasm
  set-up and the module; `./deploy` and `./package` import what they need. Do not re-export
  `./template` from `.`.
- **The template is pinned and generated.** `src/template/artifact.ts` (module + build info) and
  `src/template/files.ts` come only from `scripts/gen-template.mjs`, reading the exact
  `@meddleware/token-issuance-template-sui` devDependency. The generator checks the bytecode and source hashes
  against the package's `build-info.json`, a byte-exact decode/encode round trip, and that each
  identifier and default constant (text, decimals, `INITIAL_SUPPLY`, `FIXED_SUPPLY`, `FROZEN_METADATA`)
  exists once. CI runs `check:template`.
- **`@mysten/sui` is a peer dependency** (`^2.33.2`, also a devDependency for tests): the host shares one
  copy. `@mysten/move-bytecode-template` and `fflate` stay dependencies.
- **Generated files are rendered literally, in one pass.** `replaceMany` (function replacers only; never a
  replacement string, which would expand `$&`); `Move.lock` is the template's with only the root package
  line renamed; lookups keyed by a caller or node value use `Object.hasOwn`.
- **Template identifiers.** `TEMPLATE_IMPORTED_IDENTIFIERS` (rules.ts) must equal the shipped
  module's identifiers besides its own (`check:template` fails otherwise); module names avoid them.
- **One rule set.** `assertTokenConfig` (rules.ts) is called by the patcher, `deployToken` and the
  package generator. Decimals are 0–18 everywhere; text fields are printable ASCII without `"` or
  `\`, bounded by `TOKEN_LIMITS`; icons are `https://` or `ipfs://`.
- **Exact types.** Results and token listing compare parsed, normalised struct tags (typeNames.ts),
  never substrings. The coin is named by the one `0x2::coin_registry::Currency<T>` whose `T` is defined
  in the package the transaction published; its TreasuryCap, MetadataCap and initial `Coin<T>` pair with
  it by exact `T`.
- **Policies are applied by `init`, never by a later transaction.** The patched constants
  (`INITIAL_SUPPLY`, `FIXED_SUPPLY`, `FROZEN_METADATA`) make the coin's own `init` mint the supply,
  hand a fixed supply to the registry and delete a frozen `MetadataCap`, all in the publish transaction,
  so the registry records them and no cap exists to freeze or leak. The finalize transaction only
  registers the currency and moves what exists; `assertResultMatchesPolicy` stops the flow if what the
  publish created contradicts the policy. Do not add freezing or minting back to the finalize step.
- **The patched constant pool has no duplicates.** The verifier rejects a pool with equal entries, and
  patching creates them (symbol equal to name, empty strings, both flags false). `dedupeConstantPool`
  merges them and remaps `LdConst`; keep it the last step before serialising.
- **A published coin is never stranded or duplicated.** Every failure after the publish executed is a
  `PublishedError`: `DeployIncompleteError` (finish with `finalizeToken(pending)`),
  `DeployUnconfirmedError` (set up, not confirmed — do not retry) or a plain `PublishedError`
  (unreadable effects). Callers must never answer one with a fresh deploy.
- **No silent truncation.** `listMyTokens` reads every page or throws past `maxPages`, and throws when a
  wallet holds more than `maxHeldCoinTypes` packages' coins to check. It lists a coin for an owned
  TreasuryCap or MetadataCap, or for a held balance whose package the wallet published (the only way to find a
  fixed supply with frozen metadata, which has no capability); a failed lookup throws.
- **No environment reads.** No `import.meta.env`, no logging of transactions; the caller supplies the
  network, fee, treasury, gas budget and executor.
- **Wasm failures surface.** `initTemplateWasm` initialises once and rethrows a load failure (the next
  call retries). Browsers call `configureTemplateWasm(url | Response | bytes | Module)` first; Node
  needs nothing.

## Layout and commands

Targets: Node.js (CI runs 26 and a Node 24 compatibility job; `engines` is `>=24`) and browsers (via Vite). Version: see `package.json`.
Runtime dependencies: `@mysten/move-bytecode-template`, `fflate`; peer dependency `@mysten/sui`.

```text
src/
├── index.ts          main entry: types, rules, type matching, builders, results, listMyTokens
├── types.ts          TokenConfig, PublishResult, DeployedToken, OwnedObjectsClient
├── rules.ts          Move/metadata rules, TOKEN_LIMITS, assertTokenConfig
├── typeNames.ts      exact, normalised framework-type matching
├── transactions.ts   publish and finalize PTB builders
├── results.ts        toSuiTxResult, extractPublishResult (exact types, own package only)
├── tokens.ts         listMyTokens (paged; throws past the limit)
├── template/         subpath ./template: wasm set-up, patcher, GENERATED artifact.ts + files.ts
├── deploy.ts         subpath ./deploy: deployToken, Executor, DeployStep
└── package.ts        subpath ./package: buildPackageFiles, generatePackageZip
scripts/gen-template.mjs  writes/checks src/template/{artifact,files}.ts from @meddleware/token-issuance-template-sui
scripts/e2e-localnet.mjs  real deploy against `sui start --with-faucet --force-regenesis`
```

`npm run type-check`, `npm run lint`, `npm test`, `npm run e2e:localnet` (needs a local network), `npm run gen:template` /
`npm run check:template`, `npm run build` (the `.d.ts`). Never hand-edit `src/template/artifact.ts` or `src/template/files.ts`; bump the
exact `@meddleware/token-issuance-template-sui` devDependency and run `npm run gen:template`.

Release: bump `version`, push, tag `v<version>`; `npm-publish.yml` publishes via npm trusted publishing. Licence: 0BSD.

## Commands

```bash
npm ci && npm run type-check && npm run lint && npm test && npm run build   # the core of what the `check` CI job runs
npm run check:template                                                      # src/template/ matches the pinned template package (npm run gen:template rewrites it)
npm audit --audit-level=high                                                # the dependency check (this repo does not use mw-audit-gate)
npm run test:integration                                                    # live read-only suite against public testnet and mainnet; CI runs it weekly (live.yml)
npm run e2e:localnet                                                        # real-chain end to end on a local network; needs `sui`; CI runs it nightly (localnet.yml)
```

## Gotchas

- **The localnet e2e is a release gate.** `npm-publish.yml`'s `localnet-gate` blocks a tag while the newest "Localnet e2e" run on main is red, missing or older than 72 h; the nightly run has
  passed every night checked (2026-11-19 to 11-21). `.github/localnet-gate.mjs` is tested in `tests/localnet-gate.test.ts`.
- **`src/template/artifact.ts` and `files.ts` are generated.** Edit `scripts/gen-template.mjs` (a comment inside a template literal there changes the generated files, and a backtick in
  one ends the literal), never the generated files; `check:template` fails on drift.
- **`scripts/ts-resolve.mjs` holds JavaScript inside a template literal** (the loader hook is passed as a data: module). Do not put a backtick in a comment there: it ends the string.
- **Patching changes permanent facts.** The names, symbol, decimals, supply and policies a person chooses cannot be changed after publish; the patcher and the rules refuse anything that
  would break the bytecode, and the patcher re-decodes its own output to confirm the values (`src/template/patch.ts`). Keep both checks when changing either.
- **The localnet end to end needs the `sui` CLI and spends nothing real**; it refuses a public chain identifier unless `E2E_ALLOW_PUBLIC=1`.
- **There is no `mw-audit-gate`.** This repository does not depend on `@meddleware/frontend-config`; CI runs `npm audit --audit-level=high`.

## Documentation rules (workspace documentation standard, D144)

Every file has a header and every declaration a TSDoc comment (private declarations included); comments say why. `node scripts/check-docs.mjs --report token-issuance-client` (in the workspace repository) is the gate. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Related

- The audit: [`docs/audit/token-issuance-client-audit.md`](docs/audit/token-issuance-client-audit.md).
- How to propose a change: [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Consumers (ranges are in their own `package.json`): `token-issuance-ui` and `dev-site`; release them after this package. The Move template this package patches: `token-issuance-template-sui`.

## Testing

`npm test` (vitest, 156 tests): rules, type matching (look-alike packages, nested generics, long-form
addresses), builders (exact PTB commands), result parsing, deploy flow with a mock executor, wasm
initialisation, patching, Walrus-URL icons, package generation, paged token listing.
`tests/abi-table.test.ts` fails if an exported builder is missing from the ABI table
(`tests/abi-table.ts`). `npm run test:integration` reads the public testnet and mainnet full nodes:
every framework call the builders make must exist with the same visibility, type-parameter and
parameter counts (trailing `TxContext` excluded), and the chain ids written into Published.toml
must match each network.
`npm run e2e:localnet` deploys real coins on a local network and checks the balance, the listing and the
generated package; a fixed-supply, frozen-metadata coin (no caps exist, the registry's `Currency` records
`Fixed` and a deleted metadata cap); a coin whose constants are equal (merged pool); recovery through
`finalizeToken`; and a second finalize that the chain refuses without effect. CI runs it nightly
(`.github/workflows/localnet.yml`, pinned `sui` 1.85.2, no secret) and `npm-publish.yml` refuses a tag while
the latest run on main is red, missing or older than 72 h (`.github/localnet-gate.mjs`; dispatch
"Localnet e2e" before tagging). `node-ci.yml` also runs `npm test` on Node 24 (`node24-compat`).

## Interoperability

- [docs/INTEROP.md](docs/INTEROP.md): the standards this project speaks, what is planned, where to extend it, and what proves each claim.
