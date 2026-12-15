# Changelog

All notable changes to the NVNM Chain MCP Server are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Security

- **Anchor reads fetch at most 100 rows per chain call**, so a listing over
  registries or records with every field at its size limit no longer fails.
  `anchor_get_registries` still returns any `limit`; `anchor_get_records`
  returns at most 100 rows.
- **`anchor_get_records` rejects `registry_id` `0` without a `checksum`.**
  It used to list every record on the chain.
- Bumped the Go toolchain to 1.26.10 (`go.mod` directive, Dockerfile base
  image `golang:1.26.10-alpine` + digest, and `GOTOOLCHAIN`),
  `golang.org/x/net` to v0.60.0, and the OpenTelemetry modules to
  v1.45.0. `govulncheck` on Go 1.26.6 reported reachable advisories:
  `GO-2026-6809` (crypto/x509), `GO-2026-6613` (net/http CONNECT
  desynchronization), `GO-2026-6617` / `GO-2026-6612` (HTTP/2 server, in
  both the standard library and `golang.org/x/net` v0.58.0), and
  `GO-2026-6505` (OTLP trace exporter config logging, fixed in
  OpenTelemetry v1.45.0). No application code changes.
- Bumped the Go toolchain to 1.26.11 (same three pins) for
  `GO-2026-6859`, an HTTP/1 server crash in `net/http` from a
  `MaxBytesReader` header race, reachable through the MCP, admin, and
  health HTTP servers. No dependency or application code changes.

### Breaking

- **The server supports one chain type: fees charged in a token
  contract, no native coin.** Chain IDs `787111` and `1611` are no longer
  recognized, the `mantraUSD` / `wmantraUSD` / `mmUSD` / `wmmUSD` naming
  is gone, and balances are never read with `eth_getBalance`. A
  deployment still pointed at either retired chain ID refuses to start.
  Two chains are recognized: the testnet, `787223`, and the devnet,
  `787222` (`nvnm-tempo-devnet-1`). Either starts with
  `NVNM_EVM_RPC_URL` and `NVNM_CHAIN_ID` alone, and those two variables
  are what select the chain; the server has no default. Any other chain
  must set
  `NVNM_CHAIN_ENVIRONMENT` and all three of `NVNM_FEE_TOKEN_ADDRESS`,
  `NVNM_FEE_TOKEN_SYMBOL`, `NVNM_FEE_TOKEN_DECIMALS`, or the server
  refuses to start. Chain-side gaps and verification:
  `docs/CHAIN_COMPATIBILITY.md`.
- **Live tests, `cmd/seed-test-data`, `cmd/query-anchor`, and the
  in-process e2e target default to the devnet** instead of the retired
  testnet.

### Added

- **Fee-token balances.** `eth_getBalance` answers the same placeholder
  for every address on this chain, so `wallet_status`,
  `nvnm_setup_wizard`, and `evm_get_balance` read the fee token's
  `balanceOf` and render it at the token's scale
  (`100.000000 nUSD`). Responses gain `balance_decimals` and
  `fee_token_address`. `token_native` and `token_wrapped` are kept and
  both carry the fee token's symbol. `balance_wei` / `wei` keep their
  names but hold the token's smallest unit, not wei. An unreadable token
  balance is an error, not zero, and a balance at a block the node does
  not have returns `block not found`. A mixed-case
  `NVNM_FEE_TOKEN_ADDRESS` with a wrong EIP-55 checksum stops startup,
  the same rule the balance read applies.
- **`NVNM_FAUCET_URL`**, returned as `faucet_url` by `nvnm_overview` and
  the setup wizard. The overview and the `initialize` instructions say
  the chain has no native coin and name the fee token. The wizard's
  `unfunded` message names the token and the configured faucet or bridge
  URL; with neither configured it sends the reader to the operator
  instead of naming an absent field.
- **`anchor_get_registry` takes `registry_id`**, the name every other
  anchor tool uses. `id` still works as a deprecated alias; both are
  accepted together only when they agree. A call with neither now fails
  with `registry_id: missing required parameter` from the handler instead
  of a schema rejection.

### Changed

- **Name lookups say what the chain's name index does not support.**
  `registriesByName` serves `match=exact` only and ignores the cursor
  (observed on chain `787222`). `prefix` / `suffix` / `contains` used to
  come back as `upstream operation failed`; they now return
  `match mode not supported on this chain: …`. A `key` sent with `name`
  used to return the first page again; it is now rejected with
  `key is not supported with name on this chain: …`, detected when the
  returned page starts before the registry ID the cursor names. Page name
  matches with `offset`. Both rejections come from the chain's answer,
  so they stop firing if the chain adds the missing support.
- **Missing registries and records are reported as not found.** The
  anchoring contract reverts with `registry does not exist` and
  `record does not exist`. `anchor_get_registry`, `anchor_get_records`,
  and the prepare tools returned `upstream operation failed` for them;
  they now return `registry not found` / `record not found`.
  `uri cannot be empty` and `cannot revoke the last registry admin` are
  surfaced as stated reasons.
- **Prepared transactions use the node's priority fee when it is zero.**
  A zero `eth_maxPriorityFeePerGas` used to be replaced by a 1 gwei
  default, which made every type-2 transaction pay 1.2 gwei against a
  0.6 gwei base fee (observed on mined transactions). The tip is now the
  node's answer, including `0`; the default applies only when the node
  gives no usable answer. Zero-tip type-2 transactions from this server
  are mined and pay the base fee exactly.
- **`evm_get_logs` range errors from a reth node are classified.**
  `query exceeds max block range …` and
  `block range extends beyond current head block …` map to the curated
  range errors instead of `upstream operation failed`.
- **Live write tests skip on an unfunded signing wallet** instead of
  failing with `insufficient funds`: they read the fee token's
  `balanceOf`. Built-in historical-tx fixtures cover chains `787223` and
  `787222`.
- **Live integration tests and `cmd/seed-test-data` no longer hardcode the
  testnet.** The RPC endpoint and chain ID come from `NVNM_EVM_RPC_URL` /
  `NVNM_CHAIN_ID` (devnet defaults when unset) via the live-test
  settings in `internal/config/testenv_config.go`, so the same suites run
  against any chain.
  `seed-test-data` also refuses to run when the RPC's chain ID differs
  from the expected one. Tests that read a historical tx use
  `NVNM_TEST_TX_HASH` / `NVNM_TEST_TX_SENDER` and skip on chains without
  a fixture.
- **Deployment hot-path e2e runs writes on mainnet as well as testnet.**
  `chain_environment=mainnet` from `nvnm_overview` used to force a
  read-only skip even with a funded wallet. `make test-e2e` now walks
  the same prepare → sign → broadcast → confirm journey on whichever
  chain the target server is pinned to, still gated on advertised write
  tools and a funded signing wallet. Mainnet writes create a real
  registry and record.
- **`anchor_get_registries` name filter uses the on-chain name index.**
  A `name` (+ `match`) call now asks the precompile's `registriesByName`
  for the `offset`/`limit` window of matches -- one RPC call for a page of
  up to 200 rows -- instead of scanning the whole registry table
  client-side (20-30s on a populated chain). All four match modes stay
  case-insensitive. The chain reports no match count, so
  `pagination.total` is now `offset` + rows returned.
  `total_is_lower_bound` (and `name_match_truncated`) is only the
  last-page check: set when the page came back full, so that page is not
  the last one even though `offset + limit` equals `total`; absent on
  the last page, which came back short and whose `total` is exact.
  **Requires
  a node whose precompile implements `registriesByName`**: an older node
  fails the call with `registry name lookup unavailable`, with no fallback
  to the scan. `abi/anchoring.json` gains the method (8 methods). The
  unfiltered listing is unchanged.
- **`anchor_get_registries` name filter pages with `pagination.next_key`.**
  Testnet `registriesByName` now returns the cursor it previously left
  empty. The tool passes that cursor through, and `key` resumes a
  name-filtered page the same way it resumes an unfiltered one.
  `pagination.next_key` is included only when the page filled `limit`
  and another row exists, and is omitted on the last page. Passing that
  cursor back can itself return the last page, which has no `next_key`.
  Repeat `key` with the same `limit` and stop when `next_key` is absent.
  Offset paging is unchanged.
- **Name-filter page completion.** An offset client stops when a page
  comes back empty, even though `total_is_lower_bound` stays set: an
  exactly-full last page is followed by that empty page, and `total` 0
  there is not the match count. A cursor page keeps the flag, including
  a short final page, because `total` counts only that page. `next_key`
  is what says the cursor walk is finished.

## [1.0.0-rc21] - 2026-09-17

### Fixed (connector-directory review 2026-09-15, High items H-1/H-2/H-3, M-1)

Findings and evidence: `docs/ANTHROPIC_DIRECTORY_REVIEW_2026-09-15.md`.

- **H-1 · `evm_get_block` no longer fabricates a block.** A non-existent
  block number made the node return JSON `null`, which `go-eth` decodes as
  a zero-value block; the server normalized it into an all-zero block with
  `isError:false`. `BlockByNumber`/`BlockByHash` now return `block not
  found` for a nil or hash-less block (the genesis block keeps working: it
  has a non-zero hash). The node's `block not found for hash …` error is
  classified the same way. Negative block numbers are rejected by the
  schema (`minimum: 0` on the integer branch of every `block_number` /
  `from_block` / `to_block` input) and by `blockNumberArg.UnmarshalJSON`;
  previously the node silently mapped `-5` onto a real block.
- **H-3 · relay scope enforces `value == 0`.** `checkRelayScope` compared
  only the destination, so a signed call to the precompile carrying native
  value was broadcast, reverted on chain and burned the signer's gas (the
  precompile is not payable) while README/TOOL_REFERENCE promised value
  transfers are refused. Such transactions are now rejected before
  broadcast with the new `ErrRelayValueRejected` message; the audit line
  records `value_wei`. `MCP_RELAY_ALLOW_ANY` is unchanged (no scope at all).
- **H-2 · curated errors for the rejections a reviewer actually hits.**
  Every case below previously collapsed to `upstream operation failed`.
  The node/precompile phrasing was captured live and added to the
  substring allow-lists; only the curated text is ever surfaced:
  - `evm_send_raw_transaction`: stale/duplicate nonce
    (`ErrTxNonceConflict`), re-broadcast of a pending tx
    (`ErrTxAlreadyKnown`), signature for another chain
    (`ErrTxChainIDMismatch`), unfunded signer (`ErrInsufficientFunds`).
    The write-audit log line and `write_audit.error` keep the node's raw
    text via `apperrors.Curate`/`RawCause`; the client sees the sentinel.
  - `anchor_get_records`: unknown record / version → `record not found`;
    `record_id` without `registry_id` → an input error naming the fix.
    The precompile revert classifier now runs on the read path
    (`callPrecompile`), not only on gas estimation.
  - `anchor_prepare_grant_role` / `revoke_role`: the chain's
    `missing required role` phrasing now maps to the same curated on-chain
    role-denial text as `unauthorized`; `address does not have the
    specified role` (revoking an unheld role) gets its own message;
    `role` is validated client-side (`admin` or `editor`, exact match,
    `ErrInvalidRole`) as the docs have long claimed.
  - `anchor_prepare_add_registry`: names over the precompile's 128-char
    cap are rejected client-side (`ErrInputTooLarge`, names the cap) with
    a revert-classifier backstop; a `collections: not found … Registry`
    revert (unknown registry on `add_record`) maps to `registry not found`.
  - `evm_call_contract`: non-hex `data` is an input error
    (`ErrInvalidHexData`); a revert (`execution reverted`, precompile
    `unknown method id` / `invalid input length`) is `ErrCallReverted`
    with remediation, via the new `evm.ClassifyCallRevert` (applied only
    in the tool handler so the anchor client keeps seeing raw reasons).
  - `evm_get_balance` / `evm_get_code` / `evm_get_block` at a block past
    the head → `ErrBlockBeyondHead` ("use latest or a block at or below
    the head") instead of the generic collapse.
- **H-8 · caller-input errors no longer trip the upstream circuit
  breaker.** Found while re-testing the fixes: `gobreaker` counted every
  non-nil error as an upstream failure, so five consecutive bad lookups
  (unknown record, revert, block past the head, …) from any anonymous
  caller opened the breaker and every tool answered `service temporarily
  unavailable (circuit open)` for `CIRCUIT_BREAKER_TIMEOUT` (30 s) -- a
  trivially reachable denial of service. `IsSuccessful` now treats a
  JSON-RPC application error (`*transport.RPCError`: the node answered, so
  it is up) and any input-class / not-found sentinel as a health signal;
  transport errors, timeouts and malformed node responses still count.
- **M-1 · `anchor_prepare_*` descriptions match keyless mode.** Each
  description stated the API-key role as an unconditional requirement,
  but under `MCP_KEYLESS_READS=true` (the hosted default) the prepare
  tools run anonymously and RBAC is not consulted. The access-control
  sentence now says the role applies when the deployment authenticates the
  caller, and that on-chain permission is decided by the registry's admin.
  A test pins the wording against `authExemptTools`.

### Fixed (connector-directory review 2026-09-15, Medium / Low batch)

- **M-3 · `anchor_get_records` requires `registry_id` or `checksum`.** A
  call with neither used to list the first 100 records of the entire chain
  (142 KB on the populated testnet) through a mode the description never
  listed. It is now a fail-fast input error naming the two entry points;
  the description says so. `record_id`/`index` still need `registry_id`.
- **M-2 · silent acceptance closed.** (a) Every address parameter goes
  through `evm.ParseAddress`, which enforces the EIP-55 checksum on
  mixed-case input (all-lower/upper hex still accepted) and names the
  expected spelling in the error. (b) `anchor_get_registries` `key` must
  decode to the 8-byte registry cursor; valid-base64-of-anything-else used
  to yield a silent empty page. (c) `anchor_get_registry {id: 0}` reports
  `invalid registry ID` ("1 or greater") instead of "missing".
- **M-7 · `evm_get_block` `full_transactions` now carries `from`**
  (recovered sender, EIP-55). The never-populated `base_fee_per_gas` field
  is removed from the response type and docs rather than kept as a promise
  the decoder cannot honour.
- **L-1 · hash error wording.** A bad `block_hash` reports `invalid hash`,
  a bad log topic `invalid log topics`; only `tx_hash` says "invalid
  transaction hash". Messages state the expected size and what was received.
- **L-2 · RFC 3339 timestamps.** `created_at` / `timestamp` are re-rendered
  from the precompile's Go `time.String()` form to RFC 3339 UTC
  (`2026-04-14T13:10:26.791492184Z`), the format the docs always showed.
  Unrecognized layouts pass through unchanged. Goldens updated.
- **L-3 · `[]` not `null`** for an empty registries page (offset past the
  end, empty cursor page, empty name-match window).
- **L-9 · expired keys no longer satisfy the HTTP fail-closed boot check.**
  `ManagedKeyStore.UsableCount` counts enabled AND unexpired keys; a file
  whose only enabled key had expired used to boot a server nobody could
  authenticate to. The boot log now reports `usable` next to `enabled`.
- **L-14 · descriptions describe, they do not instruct.** "Always call this
  after submitting a transaction" → "Use it after a broadcast"; "Call this
  first if you have never used this server" → "Intended as the first call
  of a session…". A test rejects behavioural imperatives in any description.

### Documentation

- **`evm_get_block` description** now matches the schema/handler (`block_number`
  ≥ 0; missing block is not-found). `docs/TOOL_REFERENCE.md` I/O tables match
  (`+from`, `−base_fee_per_gas`, RFC 3339 timestamps, `anchor_get_records`
  requires `registry_id` or `checksum`).

### Added

- **`nonce` inside `wallet_tx_request`** on every `anchor_prepare_*`
  response (0x-hex quantity, same value as the parent `nonce`). MetaMask
  looks the nonce up itself, so the browser path never noticed it was
  missing; a headless signer passing `wallet_tx_request` straight into
  `sign_transaction` failed until someone copied the nonce by hand.
  Additive -- wallets ignore the field. (Ticket 15)

### Added

- **Cursor paging on `anchor_get_registries`.** The unfiltered listing now
  exposes both of the precompile's paging styles: `pagination.next_key`
  (the chain's cursor for the row after this page, absent when the table
  ended) is passed through, and a new optional `key` input accepts it back
  to continue -- an O(1) seek on the chain instead of the O(offset) walk
  an `offset` costs. `key` cannot be combined with a non-zero `offset`,
  `name`, `match`, or `registry_id` (`ErrInvalidCursor`). Chained fetches
  for a `limit` above the 200-row chain page also continue by cursor now.

### Changed

- **Unfiltered `anchor_get_registries` `pagination.total` is the table
  size again.** The rc21 fast path reported `offset` + rows on the page,
  so a default call on a 4400-row table said `"total": 100`. The listing
  now uses the chain's own count whenever it is non-zero; this precompile
  returns `0` with `countTotal=true` (verified on the raw return words,
  2026-09-14), so it falls back to one `reverse=true, limit=1` call for
  the highest assigned registry ID -- the same peek the name scan already
  used. A page that ends the table needs no peek. `total_is_lower_bound`
  is now set only when that peek fails. No full-table walk. Clients page
  with `offset + limit < total` or by `next_key`.

- **Unfiltered `anchor_get_registries` no longer walks the whole table.**
  "Show me the registries" used to page every registry over RPC so the
  server could return an exact total -- commonly 20–30s on a populated
  testnet, and again for every next page. The listing without `name` now
  fetches the caller's page straight from the chain (offset and limit
  forwarded as-is, in 200-row fetches when the limit exceeds the
  precompile's page cap): one round-trip for a default page (plus the
  table-size peek described above). The client-side full scan is kept
  **only** for the `name`
  filter (the precompile has no by-name index yet), isolated in its own
  branch so a chain-side by-name query can replace it without touching
  the listing. Tool description, `TOOL_REFERENCE.md` §11, and tests
  updated; `scanAllRegistries` removed. (P2, #79)
- **README Quick Start HTTP path now boots from a fresh clone.** Walked
  literally (empty tree, no `.env`, no key): `cp .env.example .env &&
  make run-http` died with `file ".mcp-keys.json" has no enabled keys`,
  because `.env.example` points at a keys file nothing told the reader to
  create. Quick Start and `.env.example` now say to run `make key-create
  NAME=… ROLES=…` first, with the four roles described; the README and
  Makefile examples that showed `ROLES` as optional are corrected
  (`key-mgmt` requires it). Re-walked: `initialize` and `tools/list`
  answer with the minted key, keyless requests still get 401. The stdio
  path needed no change. Separately, `make run-http` used to pin `:8080`
  regardless of `MCP_HTTP_ADDR` in `.env`, while `.env.example`,
  `mcp-probe`, and `healthz` all assume `:8180`; it now listens where
  `.env` says (`RUN_HTTP_ADDR=…` still overrides for one run). (Ticket 23)

### Fixed

- **`evm_get_logs` past the chain head no longer looks like an outage.**
  Live probe (2026-09-10, testnet head 3,876,423): `from_block=1,
  to_block=9999999` is rejected by the node as `invalid block range
  params` -- a different string from the width cap (`maximum [from, to]
  blocks distance`, which was and still is curated as "block range too
  wide"). The new string fell through to the generic "upstream operation
  failed". It is now mapped to a curated "invalid block range" input error
  that tells the caller to use `to_block="latest"` or a block at or below
  the head, since narrowing alone would not fix it. (Ticket 20)

### Security

- **Bumped indirect `golang.org/x/crypto` v0.55.0 → v0.56.0** to clear
  [CVE-2026-56855](https://go.dev/issue/81317) and
  [CVE-2026-78662](https://go.dev/issue/81316) (SSH mux DoS on established /
  not-yet-established channels). This server does not import
  `golang.org/x/crypto/ssh`; the bump satisfies version scanners. No
  first-party code change.
- **Bumped indirect `google.golang.org/grpc` v1.82.1 → v1.83.2** to clear
  `govulncheck` / Dependabot on [GHSA-vp52-pcj8-j9qc](https://github.com/advisories/GHSA-vp52-pcj8-j9qc)
  (HTTP/2 DATA-frame fragmentation → heap exhaustion on the receive path;
  also GHSA-qc2q-p7wx-3px3) and [CVE-2026-84445](https://github.com/advisories/GHSA-2v4p-qf9q-27wj)
  (xDS server panic when `:authority` and `Host` are both missing; fixed in
  1.83.2). gRPC is pulled by goose and the OTLP exporters; this server does
  not run a gRPC server or use `xds.NewGRPCServer`. No first-party code change.
- **F1–F5 posture recorded, item by item.** `docs/SECURITY_AUDIT.md` gains a
  dated entry replacing the stale "F1–F5 are all open" claim: F1, F4, F5
  closed with code and test evidence; F2 closed in code with the hosted
  deployment's `MCP_KEYLESS_PG_DSN` wiring still to be confirmed (the exact
  operator questions are written down); F3 (public key-request endpoint
  checks email syntax only) **accepted** -- the endpoint is off by default,
  rate limited, only creates a pending request, and the key is emailed to
  the requested address on approval, so a forged request yields queue spam,
  not a credential. The F1 residual under `MCP_RELAY_ALLOW_ANY=true` is
  likewise accepted. No code change. (P5)

## [1.0.0-rc20] - 2026-09-08

### Added

- **`creator_evm` on registry responses** (`anchor_get_registry`,
  `anchor_get_registries`). The chain reports `creator` as a bech32
  identity (`nvnm1…`) that no EVM tool accepts; the server now derives
  the 0x-hex form from the bech32 payload (the same 20-byte account)
  and returns both. `creator` stays exactly what the chain says;
  `creator_evm` feeds `wallet_status` / `evm_get_balance` /
  `evm_get_code`. Decision and rationale in
  `docs/adr/0001-creator-address-format.md`. Golden fixtures and MCP
  mocks now carry the real `nvnm1` format (the stale pre-rename
  `inveniam1` fixtures are gone), and integration tests assert the
  creator's *format*, not just non-emptiness.
- **Standard block tags on every block-number input.** `block_number`,
  `from_block`, and `to_block` (5 tools) now accept `"latest"` /
  `"earliest"` alongside an integer — previously the string every EVM
  caller reaches for first was schema-rejected before a handler ran.
  Omit-for-latest still works; unknown tags are still rejected by
  schema with the accepted forms listed.
- **Chain-freshness readiness check.** `/readyz` now compares the
  latest block's timestamp against wall clock and reports `not_ready`
  (with a `chain_head` check entry) when the chain is older than
  `NVNM_READINESS_MAX_BLOCK_AGE` (default `5m`, `0` disables). During
  the 2026-08-21 testnet halt, readiness stayed green for ~3 days while
  every write silently failed; this catches that class of outage.

### Changed

- **`make run-http` / `make run-local`** no longer fail boot when `.env`
  has `MCP_KEYLESS_WRITES=true` without `MCP_KEYLESS_PG_DSN`. Those
  targets disable keyless writes for the process (writes stay
  authenticated) and print a note. Set the DSN to keep anonymous writes
  on. The binary's fail-fast guard is unchanged.

### Fixed

- **Tool descriptions brought in line with implementation** (pre-submission
  audit): `evm_send_raw_transaction` now advertises its anchor-precompile
  relay scope, decode-or-reject behavior, and keyless per-signer gates;
  `anchor_prepare_add_registry` no longer calls the registry name
  "unique"; `evm_get_logs` states the omitted-range default (latest block
  only) and the range-cap error; `anchor_get_registries` documents
  `name_match_truncated`, and TOOL_REFERENCE §11 now describes the
  full-scan listing (exact totals, client-side limit) instead of the
  retired single-page behavior. Two behavior fixes from the same audit:
  `evm_get_block` now rejects `block_number` + `block_hash` together
  instead of silently preferring the hash, and `nvnm_overview` enforces
  the same default-deny role check as every other tool (a roleless
  authenticated key is now denied there too).
- **`anchor_get_records` checksum queries now strip a leading `0x`**, the
  same normalization the write path has always applied. Previously a
  record anchored through this server (stored bare-hex on chain) silently
  matched nothing when queried with the natural 0x-prefixed digest.
- **Health/metrics bind failure now aborts startup.** A `METRICS_ADDR`
  already in use previously logged one line and left a running instance
  with no `/healthz`, `/readyz`, or `/metrics`. Boot now fails fast
  with an actionable error.
- **Doc drift swept** (post-rc19 finding P4): README tool count (21 →
  23); `docs/TOOL_REFERENCE.md` no longer documents the rejected
  `local` chain environment or the pre-rename `INVE`/`WINVE` token
  symbols; the `evm_get_logs` example now shows the real
  `{logs, count, next_actions}` envelope; the previously undocumented
  `content_trust` and `wallet_generator_url` response fields are
  documented; `docs/METAMASK_GUIDE.md` record lookup matches the rc17
  surface (`registry_id`, not name); the k8s image pin moves rc14 →
  rc20; the README/RUNBOOK `/readyz` description matches what the probe
  actually checks (ABI state is reported but does not gate readiness);
  an RBAC e2e test no longer passes a pre-rc17 `registry` parameter.

---

## [1.0.0-rc19] - 2026-09-01

### Added

- **MCP integration covering all 23 advertised tools**
  (`internal/mcp/mcp_tools_test.go`). The mocked SDK client
  previously invoked 8 tools; the rest had no MCP-layer test at any
  speed. `TestMCP_Tools` drives every
  `tools/list` name through an in-process server with mock chain
  clients and fails if a registered tool has no invocation. No
  `//go:build integration` tag — it runs under `go test ./...` so a
  pipeline can catch tool regressions without RPC or a wallet. Live
  chain facts stay in the per-package tagged `*_integration_test.go`
  files. Deployment hot-path stays in `tests/e2e`.
- **Client integration gaps.** `CallContract` against a known EOA with
  empty calldata; mined-tx `block_number`/`block_hash`; `TransactionReceipt`
  not-found abort. These sit next to the other `internal/evm`
  integration tests.
- **Deployment hot-path e2e** (`tests/e2e`, `make test-e2e`).
  `TestE2E_HotPath_AnchorDocument` (prepare → sign → broadcast →
  confirm → read back) against `NVNM_MCP_TEST_SERVER_URL`. Credentials
  resolve from `NVNM_TEST_PRIVATE_KEY` then `.chain_credentials.txt`;
  `NVNM_E2E_REQUIRE_CHAIN=1` turns a local skip into a hard failure.
  Tool-level regression belongs in
  `TestMCP_Tools`, not here. A dedicated
  GitHub Action for this suite is later work.
- **`Server.Handler()`** exports the Streamable HTTP handler so a host
  process (or the in-process e2e target) can embed the server.
- **Test coverage for the two rc17 write methods.** `PrepareUpdateRecordStatus`
  and `PrepareRevokeRole` were at 0% statement coverage: the MCP layer only ever
  exercised them through a mocked `anchor.Client`, so the real implementations --
  their validation branches and their ABI argument order -- were never run.
  Added unit tests (`internal/anchor/prepare_rolestatus_test.go`) pinning the
  encoded calldata against a fresh encode of the same arguments, which is what
  catches a transposition of the adjacent `registryId`/`recordId`/`index`
  uint64s, plus the checksum normalization on `revokeRole` and the fail-closed
  behavior when the ABI is not loaded. Both methods are now at 100%; the
  `internal/anchor` package goes 88.5% -> 99.3%.
- **On-chain round trips for the same two methods**
  (`internal/anchor/prepare_rolestatus_integration_test.go`, build tag
  `integration`):
  `updateRecordStatus` reads the record back to confirm the status change
  actually landed, and `revokeRole` grants before revoking so the revoke is not
  vacuous, including the checksum-scoped grant/revoke pair. These were the only
  write methods with no live-testnet coverage. They skip cleanly without
  credentials.

### Changed

- **E2E is the deployment hot path only.** `make test-e2e` runs
  `TestE2E_HotPath_AnchorDocument`. There is no live all-tools MCP
  suite; tool-level regression is `TestMCP_Tools`. Auth/RBAC stays in
  `internal/mcp/server_e2e_test.go`.
- **`TestMCP_Tools` binds to the published JSON contract.** It decodes
  into local wire types (not the handler envelopes), pins `0x`
  addresses / 64-char checksum / documented status, requires type-2
  `wallet_tx_request` hex quantities to match the decimal unsigned-tx
  fields, puts a pagination cursor on the wire so SDK output-schema
  validation actually runs, requires `next_actions` (except the two
  tools that emit none), pins the first hint tool, gives each prepare
  tool distinct mock calldata, and invokes `anchor_get_registries` by
  name as well as by deprecated id.
- **Hot-path e2e anchors a document, not only a registry.** Onboard
  (wizard, verify hash/signature, chain id, balance, `anchor_info`) →
  create registry → add record → list the registry by name
  (`anchor_get_registries`, 90s HTTP wait, fail if slower than 60s) →
  read back `uri` / `is_latest` / `registry_id` →
  `update_record_status` → Superseded → observe the write through
  `evm_get_transaction` / logs / `evm_get_code` (address only — the
  precompile has no EVM bytecode) / `evm_call_contract`. Grant/revoke
  are not in this journey (admin-only MCP role).
- **`docs/TESTING.md` states each chain-facing layer's claim and the
  regressions it can turn red.** Hermetic MCP is the all-23 PR net; live
  client tests own precompile packing (including grant/revoke); e2e is
  the 21-tool operator journey on a deployed server. Tool coverage
  matrix lists who actually invokes each advertised name.
- **Dropped two thin hermetic success samples** (`TestE2E_CallTool_ChainID`,
  `TestE2E_CallTool_AnchorInfo`). `TestMCP_Tools`
  already invokes both tools and asserts published fields. Error-path SDK
  samples (`InvalidAddress`, `MissingRegistryID`) stay.

### Fixed

- **Live `findRegistryIDByName` looks at the tip first.** After
  `cmd/seed-test-data`, `make test-integration` enters `internal/anchor`
  and used to walk the registry table from ID 1 (~thousands of rows,
  tens of seconds per page) to find a registry the test had just
  created. Reverse-first lookup returns in one RPC; a stuck cursor or
  per-page timeout fails instead of hanging. `make test-integration`
  now also sets `-timeout 20m`.
- **`make test-integration` no longer runs `go test ./...`.** That
  continued after a failed package, so the last lines were a green
  `internal/telemetry` / `internal/version` and a bare `FAIL`. It also
  ran live write packages in parallel against one wallet. The target
  now runs `internal/evm`, then `internal/anchor`, then `internal/mcp`,
  with `-failfast -p` implied by separate invocations.
- **Hot-path e2e waits 90s for `anchor_get_registries`.** Listing and
  name-filtered calls page the full registry table over RPC and paginate
  in memory (commonly 20-30s). The previous 30s MCP HTTP timeout aborted
  those calls before headers arrived.
- **`evm_get_transaction` now returns `block_number`, `block_hash`, and
  `index` for mined transactions.** The normalizer already knew the tx
  was not pending but dropped the on-chain placement fields, so a caller
  with a receipt could not locate the transaction from this tool.
- **`evm_get_transaction_receipt` aborts a hung lookup after 5s** and
  returns `transaction not found` instead of pinning the MCP client for
  the HTTP timeout. A missing receipt is still a poll-and-retry, not a
  30-second wait (finding 13).
- **`anchor_prepare_update_record_status` honours an omitted (or zero)
  `index` as "latest".** The schema and tool reference already called it
  optional; the ABI is a plain 1-based `uint64`, so passing the caller's
  silence through encoded `0` and gas estimation reverted. The prepare
  path now resolves nil and `0` with one `records` read before packing
  the call. A record with no version is rejected as `record not found`.
- **`anchor_get_registries` no longer fails whenever the result carries a
  pagination cursor.** `PageResponse.NextKey` was a `[]byte`, which
  `encoding/json` marshals to a base64 *string* while the MCP SDK infers a
  `[]byte` field's output schema as an array of integers. Any response with
  a non-empty cursor therefore failed the SDK's output-schema validation
  and reached the caller as an opaque `upstream operation failed` — which
  in practice meant the unfiltered registry listing (step 3 of the
  `nvnm_overview` agent journey) never worked against a real registry
  table, while `registry_id`-filtered calls returning a single page did.
  `NextKey` is now a `string` holding that same base64, so the emitted JSON
  is byte-for-byte unchanged and the declared schema is finally true;
  `PageResponse.CursorBytes` decodes it back for the paginated scans.
  `anchor_get_records` carried the identical latent defect and is fixed by
  the same change. Regression coverage in
  `internal/mcp/output_schema_test.go` asserts, for every tool output
  envelope, that the schema the SDK derives accepts the JSON actually
  emitted — the general invariant, not just this field.
- **`docs/TESTING.md` integration inventory** corrected: `client_integration_test.go`
  lists 10 tests (was 8, `TransactionByHash` was added without a doc update), the
  new round-trip file is listed, and the credentials note now states that the test
  wallet must be funded.
- **On-chain role denials no longer arrive as `upstream operation failed`.**
  `anchor_prepare_add_record` and `anchor_prepare_update_record_status`
  collapsed the precompile's `unauthorized` revert to the generic upstream
  message, while `grant_role`/`revoke_role` returned a curated one for the
  same class of failure -- so whether a caller learned *why* a write was
  refused depended on which tool refused it. The revert classifier now
  carries a sentinel per curated reason, and `unauthorized` maps to
  `ErrPermissionDenied` so the reason survives `SafeForClient`. The message
  states that the check is chain-side, distinguishing it from this server's
  own API-key authorization.
- **Authorization denials now name the principal.** `requires role admin:
  permission denied` was ambiguous on the anchor role tools, which grant and
  revoke *on-chain* roles: a registry's own admin could be told it "requires
  role admin" with no way to tell whether the chain or their API key had
  refused. The message now reads "your API key does not hold the role this
  tool requires".
- **`evm_get_code` no longer steers precompile callers at a zero balance.**
  Empty bytecode at the anchoring precompile is expected -- it is implemented
  in the node -- but the `next_actions` hint treated it as an ordinary
  bytecode-less account and suggested inspecting its (always zero) balance.
  Precompiles now point at `anchor_info`; ordinary accounts keep the balance
  hint, reworded to say why the address has no code.
- **`evm_get_balance` reports the chain's actual gas token.** The response
  labelled the amount `ether`, which is wrong on every deployment of this
  chain (gas is `wmantraUSD` / `wmmUSD`), so an agent reading that field
  reported the wrong unit to a user. `balance_human` and `token_wrapped` are
  now returned alongside, matching `wallet_status`; `ether` is retained as a
  legacy alias and the tool description marks it as such.

## [1.0.0-rc18] - 2026-08-13

### Added

- **`anchor_get_registries` supports filtering by name**: pass `name` and an
  optional `match` (`exact` (default), `prefix`, `suffix`, or `contains`, all
  case-insensitive). Since the anchoring precompile has no by-name index,
  this scans the registry table client-side, finds **every** match rather
  than the first, and returns the `offset`/`limit` window of those matches
  (defaulting, as any listing does, to offset 0 and 100 rows) with
  `pagination.total` set to the full match count -- so no match is hidden and
  a caller can page through all of them. Registry names are caller-supplied
  and not unique, so callers should check `creator`/`created_at` to
  disambiguate. `anchor_get_registry(id)` stays ID-only and single-valued;
  the by-name path lives only on `anchor_get_registries`. (W3)

### Changed

- **`name` can be combined with `offset`/`limit`** on
  `anchor_get_registries` (they page the match set); combining it with
  `registry_id` remains rejected, and `ErrInvalidFilterCombination` now
  describes that narrower rule. `offset`/`limit` stay optional, with the page
  size defaulting to 100.

### Deprecated

- **`anchor_get_registries`' `registry_id` parameter.** It still returns that
  single registry and still rejects every listing parameter
  (`name`, `match`, non-zero `offset`/`limit`), but `anchor_get_registry` is
  the supported way to fetch one registry by ID.

### Fixed

- **`anchor_get_registries` inline doc corrections**: the `limit` field's
  schema description no longer claims chain-side pages are capped at 200 rows
  for the caller's limit -- the caller's limit is applied client-side in all
  listing paths and is never sent to the chain. The tool description now
  explicitly states that every listing mode (filtered *and* unfiltered) does a
  full client-side scan before windowing, not only the name-filtered path.
  The `defaultRegistriesPageSize` constant comment no longer implies the
  default may be applied further down in the client -- both listing branches
  resolve pagination through `resolveRegistriesPage`.
- **`anchor_prepare_update_record_status` and `anchor_prepare_revoke_role`
  are now reachable on keyless (anonymous-read) deployments**, classified
  auth-exempt alongside their sibling prepare tools. (W1)
- **Auth-exemption coverage is now enforced by construction**: a test walks
  the live registered tool list and asserts every tool is either
  auth-exempt or the one conditional write tool, failing and naming any
  tool that's missing a classification, instead of pinning independent
  size/count literals that could drift out of sync with each other. (W2)
- **`anchor_get_registries`' `next_actions` hint now accurately describes
  `anchor_get_registry` as ID-only**, and separately points callers who
  want a name-based lookup at `anchor_get_registries(name=...)`. (W4)
- **`match` without `name` is rejected** with a curated input error instead
  of being silently ignored -- silently dropping a supplied parameter would
  leave the caller believing a filter was applied when none was.
- **The by-name scan's pagination trusts `NextKey` emptiness alone** as its
  end-of-table signal (previously it also stopped on a short page, which
  would silently end the walk after one page if the chain's own page cap
  ever dropped below the client's requested page size). Same fix applied to
  the seed script's and integration helper's walks.
- **Each by-name scan emits a structured log line** (duration, match count,
  requested offset/limit, truncated flag) so operators can watch the
  client-side scan's frequency and cost. Note that paging a match set does
  not reduce that cost: each page re-runs the full scan. The scan is a
  stopgap: if the chain gains a by-name index as expected, or if indexing is
  solved off-chain, it can be retired (#79).

## [1.0.0-rc17] - 2026-08-04

### Changed

- **BREAKING: anchor registry references migrated from name to numeric ID**
  across every record and prepare surface, following the anchoring
  precompile's registry-ID redesign. `anchor_get_registry` now takes `id`
  only (`name` removed); the `registry` field on `anchor_get_records` /
  `anchor_prepare_add_record` is removed in favor of `registry_id`. The
  precompile does not support querying by name at all; `Registry.Name` is
  still returned on every registry/record response for display purposes.
  (PR #70)

### Added

- **`anchor_prepare_update_record_status`**: construct an unsigned
  `updateRecordStatus` transaction to change an existing anchored record's
  status (e.g. `Active`, `Superseded`, `Revoked`). (PR #70)
- **`anchor_prepare_revoke_role`**: construct an unsigned `revokeRole`
  transaction to remove admin or editor permissions from a registry.
  (PR #70)

## [1.0.0-rc16] - 2026-07-28

### Fixed
- **`evm_get_logs` over-wide block ranges now return an actionable message**
  ("block range too wide … narrow the range and retry") instead of the opaque
  `upstream operation failed`. The upstream node's range-cap rejection
  (observed as `maximum [from, to] blocks distance: 10000`) is recognized at
  the RPC boundary via the same curated-allowlist pattern as precompile
  reverts; the node's raw error text is never echoed. (dmome21 smoke
  2026-07-28, Finding 3)
- **`evm_get_transaction` not-found responses no longer double the message**
  (`transaction not found: transaction not found`): the handler re-wrapped the
  client's own sentinel with the same prefix, which also mislabeled genuine
  upstream failures as not-found. The `evm_get_logs` handler had the same
  latent re-prefix and was fixed alongside. (Finding 4)
- **Empty-JSON-object metadata (`{}`) rejection no longer leaks its
  classifier** (the trailing `: missing required parameter`): it now surfaces
  a dedicated input-class sentinel whose text is exactly the curated message —
  the value is present but invalid, not missing. (Finding 4)

### Changed
- **Bumped `actions/checkout` v6.0.3 → v7.0.1 across all workflows**,
  superseding Dependabot PR #60 (whose SHA update left the stale `# v6`
  comments on the pins). v7's breaking change only affects
  `pull_request_target`/`workflow_run` triggers, which no workflow here uses.
  CI-only, no image change.
- **Bumped the OpenTelemetry module family v1.43.0 → v1.44.0 (Prometheus
  exporter v0.65.0 → v0.66.0) and `modelcontextprotocol/go-sdk` v1.6.0 →
  v1.6.1** in one batch, superseding Dependabot PRs #4–#13. Transitive lifts:
  `grpc-ecosystem/grpc-gateway/v2` v2.28.0 → v2.29.0, `genproto` pins, and the
  new `go.opentelemetry.io/otel/metric/x` v0.66.0 module (all Apache-2.0 /
  BSD-3). Routine version-update hygiene, no security advisories involved;
  vendor tree regenerated.
- **Grouped future Dependabot OpenTelemetry updates into a single PR**
  ([.github/dependabot.yml](.github/dependabot.yml) `groups:` stanza) so the
  otel module family no longer arrives as 8+ interlocking PRs that conflict on
  `go.sum`/`vendor/`.
- **Dependabot bumps merged since rc15** (recorded here for image
  provenance): `pressly/goose/v3` 3.27.1 → 3.27.3 (#62),
  `prometheus/client_golang` 1.23.2 → 1.24.0 (#61), and the
  `distroless/static-debian12` base-image digest refresh (#58) — all three
  change the compiled image; `docker/login-action` 4.2.0 → 4.5.0 (#59) is
  CI-only.

## [1.0.0-rc15] - 2026-07-22

### Security
- **Scoped `id-token: write` (and `packages`/`contents: write`) from workflow
  level down to the specific jobs that need them
  ([.github/workflows/ci.yml](.github/workflows/ci.yml),
  [image.yml](.github/workflows/image.yml),
  [release.yml](.github/workflows/release.yml)).** All three workflows granted
  `id-token: write` at workflow scope, so *every* job in them could mint a
  Sigstore-attributable OIDC token — including jobs that never sign. Job-level
  `permissions` blocks replace workflow inheritance, so the token now reaches
  only the Cosign signing jobs (`check`, `image`, `build`); the publish job
  (`release`) keeps `contents: write` but not `id-token`, and any future job
  added without a block inherits the minimal `contents: read` default. Surfaced
  by the pre-red-team security assessment (finding SC-3). No image change.
- **Bumped `google.golang.org/grpc` v1.80.0 → v1.82.1 to clear a High
  Dependabot alert (GHSA gRPC-Go xDS RBAC / HTTP/2, CVSS 8.8).** gRPC is an
  indirect dependency pulled transitively via `goose` and the OTLP/gRPC
  telemetry exporters. The advisory affects gRPC's xDS RBAC authorization engine
  and HTTP/2 transport *server*; this server never runs a gRPC server and does
  not use xDS (our only gRPC use is the OTLP exporter client), so the vulnerable
  code is not reachable — this is a hygiene bump to keep the public alert page
  clean. Pulled `golang.org/x/oauth2` and `genproto/googleapis/api` forward in
  step (MVS; both permissively licensed). No first-party code change.
- **Made the Docker image build hermetic ([Dockerfile](Dockerfile)).** The
  builder stage now compiles with `-mod=vendor` against the committed `vendor/`
  tree and no longer runs `go mod download`, so the image build never contacts
  the module proxy. This removes the proxy-flake failure mode that hit PR #47's
  image job and makes the compiled dependency set supply-chain-deterministic
  (what is reviewed in `vendor/` is exactly what is built). No change to the
  compiled binary. Spotted during the pre-red-team security assessment.
- **Masked the caller email in the public key-request log line
  ([internal/mcp/keys_request_http.go](internal/mcp/keys_request_http.go)).** The
  unauthenticated `POST /api/v1/keys/request` handler logged the full requester
  email at INFO; it now logs only a masked form (`a***@example.com`) via a new
  `logging.SafeEmail` helper. `request_id` already links to the full stored
  record, so no operator capability is lost. Surfaced by the security assessment
  (finding LG-3).
- **Bounded the upstream broadcast error persisted to the write-audit trail
  ([internal/mcp/tools_evm_write.go](internal/mcp/tools_evm_write.go)).** The
  node-returned error string on a failed broadcast is now capped at 512
  characters before it reaches `write_audit.Error` or the audit log. The client
  never sees this error (`SafeForClient` collapses it), but an unbounded reply
  from a hostile/MITM'd node could otherwise bloat the audit column and log sink.
  Surfaced by the security assessment (finding LG-2).
- **`KEY_HMAC_PEPPER` now has a boot-time length floor
  ([internal/config/config.go](internal/config/config.go)).** A set pepper
  (active or previous) shorter than 32 characters fails boot with
  `ErrPepperTooShort`. Previously any non-empty value was accepted, so a weak,
  brute-forceable pepper silently weakened the key-hash MAC while giving the
  false confidence of "peppered." Unset (unpeppered) mode is unchanged. Operators
  running a pepper shorter than 32 characters must rotate to a ≥ 32-character
  high-entropy secret before upgrading. Surfaced by the pre-red-team security
  assessment (finding KS-2).
- **Hardened the untrusted RPC-node boundary against denial of service
  ([internal/evm](internal/evm), [internal/anchor](internal/anchor)).** Node/RPC
  responses are untrusted (a plaintext `http://` endpoint is permitted, so a
  hostile or MITM'd node controls the bytes). Two gaps are closed: (EV-1) every
  response body is now capped at 32 MiB via a limiting `http.RoundTripper`, so an
  unbounded reply can no longer exhaust process memory before decode; and (EV-2)
  the node-response decode/normalize paths now run under `recover()`, converting
  a malformed-response panic into an `ErrNodeResponseDecode` error instead of
  crashing the stdio process. This mirrors the `recover()` + size cap already on
  the caller-transaction decode path and satisfies supplement invariant INV-6.
  Surfaced by the pre-red-team security assessment (findings EV-1, EV-2).
- **Fuzz-hardened the untrusted decode boundary
  ([internal/evm/decode_fuzz_test.go](internal/evm/decode_fuzz_test.go),
  [internal/anchor/decode_fuzz_test.go](internal/anchor/decode_fuzz_test.go)).**
  Go native fuzz targets for the caller-tx decode (11.3M execs) and the anchor
  ABI decode (3.4M execs). The caller path held every invariant (no panic
  escapes `recover()`; `CanonicalRaw` is a signer fixed-point — the
  parser-differential defense). Fuzzing also **corrects an earlier
  characterization**: the `defiweb` ABI decoder is *not* bounds-checked — an
  unguarded probe panicked it in 1.6s with a 29-byte input (`slice bounds out of
  range [-8388608:]`, a length prefix decoded as a negative index). The EV-2
  anchor guard therefore defends a **real, trivially-craftable hostile-node DoS**,
  not a hypothetical one; that crashing input is now a regression seed.
- **Pinned the CI license-check tool: `go-licenses@latest` → `@v1.6.0`
  ([.github/workflows/ci.yml](.github/workflows/ci.yml)).** An unpinned
  `go install ...@latest` resolves to whatever the module proxy serves at run
  time and executes arbitrary Go on the runner — a supply-chain sink,
  particularly in a job that carries `id-token: write`. It sat directly beside a
  deliberately-pinned `govulncheck@v1.3.0`; this closes the asymmetry. v1.6.0
  verified to run clean under the pinned Go toolchain. Surfaced by the pre-red-team
  security assessment (finding SC-2). No image change.

### Fixed
- **Corrected an over-broad logging claim in the README.** The Observability
  section stated sensitive data "is redacted in all log output"; in fact the
  `SafeAddr`/`SafeURL`/`SafeTxData` helpers redact on **debug** lines, while the
  write-audit **broadcast** lines (INFO/WARN) deliberately record the recovered
  on-chain signer, destination, and value in full (public on-chain data forming
  the audit trail). README now matches the code and cross-references
  `docs/DATA_HANDLING.md`. Surfaced by the security assessment (finding LG-1,
  doc leg). The in-code posture is now resolved (see Documentation below):
  logging these identifiers is retained by design; the log sink's retention is
  documented as the operator's responsibility.

### Documentation
- **Corrected the audit-attribution claim in `docs/SECURITY_CONSUMER_GUIDANCE.md`**
  (finding CG-1). "Trace which API key created or modified an offending record"
  was false: the write-audit is keyed by the recovered on-chain **signer** (there
  is no `client_id` column, and anonymous keyless writes carry no API key). The
  claim now describes signer-based attribution, with the authenticated caller's
  `client_id` in the audit log line.
- **Documented the write-audit log sink as outside the retention purge**
  (finding LG-1, `docs/DATA_HANDLING.md` § 8.3). The in-process purge deletes DB
  rows only; the same signer/destination/value appear in structured audit log
  lines governed by the operator's log-pipeline retention. Logging them is
  deliberate (operator abuse-forensics; values are already public on-chain) and
  accepted — a published retention period must configure log retention to match.
- **Documented the per-signer quota as a soft ceiling under concurrency**
  (finding EA-1, `docs/DATA_HANDLING.md` § 8.2 + `SignerQuotaStore` godoc). The
  non-atomic `Count`→`Increment` can over-admit past `MCP_SIGNER_WRITE_RATE` by
  roughly the concurrency width; an accepted trade-off for a coarse, gas-bounded
  anti-abuse throttle (an exact cap would need a per-signer lock on every
  broadcast). No behavior change.

## [1.0.0-rc14] - 2026-07-21

### Changed
- **`evm_send_raw_transaction` relay scope is now enforced on the authenticated
  path too, not only under keyless writes.** The tool is a *scoped anchoring
  relay*: the server decodes each signed transaction and refuses to broadcast
  unless its destination is the anchor precompile (`ANCHOR_ADDRESS`) — other
  contracts, externally-owned accounts, native value transfers, and contract
  creation are rejected with no broadcast. Previously this check ran only on the
  anonymous keyless-write path; the authenticated/self-host path decoded
  best-effort and relayed any signed transaction. Now both paths share one gate
  (`decodeAndScope`), so a caller's signature can never be relayed through this
  server to move funds or reach an arbitrary contract. The authenticated path
  still passes the caller's original bytes through (keyless broadcasts the
  canonical re-encode). Behavior change for self-hosters: an authenticated write
  to a non-anchor destination — or a signed transaction the decoder cannot parse
  — is now rejected by default where it previously broadcast.

  New escape hatch `MCP_RELAY_ALLOW_ANY` (default `false`) restores the prior
  unscoped best-effort relay on the **authenticated path only**, for self-host
  operators who genuinely need to broadcast non-anchor transactions (registry
  deploys, admin ops, exotic tx types). It has no effect under keyless writes
  and is a **boot error** (`ErrRelayAllowAnyWithKeyless`) if combined with
  `MCP_KEYLESS_WRITES=true` — anonymous writes are always pinned to the
  precompile. Reads of any data remain unrestricted. Documented in `README.md`
  (Write Architecture + env table), `docs/TOOL_REFERENCE.md` §16, and
  `.env.example`.

- **Privacy Policy revised for the authless architecture, effective 2026-07-14.**
  The published Policy now describes the Service as it actually runs: no
  authentication on any tool, abuse controlled by the on-chain signer address
  recovered from each broadcast, and the anchor-precompile-only relay
  restriction. The retention schedule in §8 is the one the in-code purge
  enforces (shipped in rc13).

  Validated against the codebase before publication. Corrections made as a
  result: §3(c) now discloses the `method_selector` column (the four-byte
  public ABI function identifier stored alongside the calldata *length*);
  §3(d)'s IP-logging sentence now matches the code, which logs a caller IP only
  on error, authentication-rejection, Origin-rejection, and rate-limit paths
  and never on an accepted tool call; §8's `admin_audit` row no longer refers to
  "account closure" (the Service has no user accounts); and §10 no longer claims
  an Origin allowlist is enforced on *every* request, since a request carrying
  no Origin header is not rejected on that basis — the DNS-rebinding defence the
  MCP specification actually requires.

  The file is renamed `docs/NVNM_MCP_Privacy_Policy_Jun_2026.pdf` →
  `docs/NVNM_MCP_Privacy_Policy_Jul_2026.pdf` to match its new effective date;
  the four references in `README.md` and `docs/TERMS.md` are updated in the same
  commit.

### Security
- **Bumped `golang.org/x/crypto` v0.50.0 → v0.54.0** to clear seven Dependabot
  alerts (all SSH-package vulnerabilities in that module: `VerifiedPublicKeyCallback`
  permission-skip, client-driven server deadlock, agent-constraint drop on key
  forwarding, `@revoked` auth-bypass, pathological RSA/DSA DoS, certificate-
  restriction bypass, and a `CheckHostKey`/`Authenticate` server panic). The
  vulnerable `x/crypto/ssh` code is not reachable from this server — no package
  in the module imports `x/crypto` (`go mod why` confirms it is a transitive-only
  requirement via `goose` and `x/net`) — so this is a hygiene bump to keep the
  alert page clean ahead of public release, not a fix for an exploitable path.
  The upgrade pulled the rest of the `golang.org/x/*` family up in step
  (`net` 0.53→0.56, `sys` 0.43→0.47, `text` 0.36→0.40, `sync` 0.20→0.22); all
  BSD-3-Clause. Vendor tree re-synced; `go test -race ./...` green.

### Removed
- **The opt-in Docker Hub mirror is gone from the image workflow.** `image.yml`
  carried a mirror that, when the repo variable `DOCKERHUB_IMAGE` was set,
  logged into `docker.io` with `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` and
  re-tagged each GHCR manifest onto Docker Hub. It was never enabled — the
  variable was never set, so the steps always skipped — and mirroring has in
  practice been done by hand.

  It was removed rather than left dormant. This repository is headed for public
  release, and a workflow step that *references* a private-registry credential
  is a reachable sink for that credential the moment one repo variable is set;
  "currently skipped" is a configuration state, not a security boundary.
  **GHCR is now the sole registry this workflow publishes to, and the workflow
  holds no credential for any other.**

  No supply-chain guarantee is lost. The mirror never rebuilt anything — it
  re-tagged the same content-addressable digest — so an image mirrored by hand
  (`docker buildx imagetools create -t docker.io/<org>/nvnm-mcp-server:<tag>
  ghcr.io/nvnm-chain/nvnm-mcp-server:<tag>`) is byte-identical to what the
  automated step produced and carries the same Cosign signature over that
  digest. Publishing to a second registry is now a deliberate, human act.

## [1.0.0-rc13] - 2026-07-13

Cumulative since `v1.0.0-rc10`: `rc11` and `rc12` were cut without CHANGELOG
entries, so the changes they carried are recorded here rather than lost.

### Fixed
- **Container images now report their real version.** The Dockerfile built with
  `-ldflags="-s -w"` and no `-X` injection, and the image workflow passed no
  version build-arg, so the binary fell back to the hardcoded
  `version.Version = "1.0.0-rc10"`. **Every image from rc11 onward reported
  itself as `1.0.0-rc10`** — the image tag said one thing and `serverInfo` /
  `/healthz` said another. `release.yml` already injected the version correctly
  into the standalone binaries; the image build was the one path that did not.

  The Dockerfile now takes `ARG VERSION` and injects it via `-X`, and
  `image.yml` passes `${{ steps.meta.outputs.version }}`. The fallback in
  `internal/version` is now **`dev`**, not a release-shaped number: a
  plausible-but-wrong version is worse than an obviously-unset one, because it
  fails silently. That stale constant is exactly why this went unnoticed across
  two release candidates.

### Added
- **Operator-configured data retention with an enforcing purge.** The four
  Postgres tables the keyless bundle writes (`write_audit`, `signer_quota`,
  `signer_blacklist`, `admin_audit`) previously had **no purge, TTL, or expiry
  of any kind** — rows accumulated indefinitely, and the retention periods our
  own documentation cited were enforced by nothing. A new in-process purge now
  enforces per-table windows: `MCP_WRITE_AUDIT_RETENTION`,
  `MCP_WRITE_AUDIT_GRANT_ROLE_RETENTION`, `MCP_SIGNER_QUOTA_RETENTION`,
  `MCP_SIGNER_BLACKLIST_RETENTION`, `MCP_ADMIN_AUDIT_RETENTION`, and
  `MCP_RETENTION_PURGE_INTERVAL` (default `1h`).

  **Every window defaults to unset, which means retain indefinitely** — no
  existing deployment changes behavior on upgrade. Retention is deliberately
  operator-chosen rather than hardcoded: a self-hosting operator's obligations
  are theirs to determine. The point of the feature is that a window an
  operator *does* set is now enforced by the artifact rather than promised by a
  document. Boot fails on a negative window, on a window with a non-positive
  purge interval (it would never fire), and on a `grantRole` window shorter
  than the ordinary one (it would purge the administrative trail before the
  routine traffic it exists to outlive). Deletes are batched so a large first
  sweep cannot hold long row locks. See `docs/DATA_HANDLING.md` § 8.3 and
  `docs/RUNBOOK.md` § "Data retention".
- **`write_audit.method_selector` (migration 0005).** Records the 4-byte ABI
  method selector of each broadcast. Under keyless writes every relayed
  transaction shares one destination (`checkRelayScope` permits only the anchor
  precompile), so `to_addr` could not distinguish an administrative `grantRole`
  call from a routine anchor write — which made the longer `grantRole`
  retention window our privacy policy promises **unenforceable**. The selector
  is derived from the loaded ABI (`anchor.Client.MethodSelector`), never
  hardcoded: this precompile's `grantRole` takes four arguments, so its selector
  is *not* the well-known OpenZeppelin `grantRole(bytes32,address)` value. A
  selector is a public function identifier and carries no caller data. Rows
  written before this migration carry an empty selector and are treated as
  ordinary writes.
- **Trusted-proxy header hardening (C3/C5).** Two defense-in-depth
  controls, both gated on the existing `NVNM_TRUST_PROXY_HEADERS`
  (default `false`, unchanged): (C3) the fail-rate and anon-read
  limiters' client-IP derivation now walks a configurable number of
  trusted hops in from the right of `X-Forwarded-For ++ RemoteAddr`
  instead of trusting the leftmost (client-forgeable) `XFF` entry, so
  a forged left-prefix can no longer mint its own rate-limit bucket;
  (C5) a new `requireForwardedHTTPS` middleware rejects a request
  carrying an explicit non-`https` `X-Forwarded-Proto` with `403`,
  catching a plaintext-downgrade path inside the trust boundary — it
  is deliberately lenient when `X-Forwarded-Proto` is *absent* (the
  ingress remains the primary, fail-closed TLS gate; see
  `docs/RUNBOOK.md` § "Trusted-proxy header invariants (C3/C5)" for
  the fail-open rationale). New env var `NVNM_TRUSTED_PROXY_HOPS`
  (int, default `1`, must be `>= 1`; boot fails loud otherwise) sets
  the trusted chain depth (`1` = single ingress, `2` = CDN +
  ingress); documented canonically in `docs/DATA_HANDLING.md` § 5.
  Both controls are defense-in-depth behind the deploy-side
  invariants (proxy strips inbound `XFF`; ingress sets `XFP` and
  terminates TLS), which remain operator-owned.
- API-key hashing now supports HMAC-SHA256 under a server-held pepper
  (`KEY_HMAC_PEPPER`, optional; `KEY_HMAC_PEPPER_PREVIOUS` for one
  rotation window). Keys carry a `hash_version`; legacy SHA-256 keys
  (`v0`) continue to authenticate unchanged via versioned candidate
  lookup. Setting `KEY_HMAC_PEPPER_PREVIOUS` without `KEY_HMAC_PEPPER`
  fails boot.
- **Postgres key-store backend** (`KEY_STORE_BACKEND=postgres`). An
  optional Postgres-backed key store for multi-replica deployments where
  all replicas must share a single authoritative `api_keys` table.
  File backend (`KEY_STORE_BACKEND=file`) remains the default and is
  unchanged. New env vars: `KEY_STORE_BACKEND`, `KEY_STORE_DSN`
  (required when `postgres`). Dependencies added: `pgx/v5`, `goose/v3`.
- **Advisory-locked boot-time migrations.** goose migrations for the
  Postgres backend run automatically at startup under a
  `pg_advisory_lock`, making concurrent replica boot safe without a
  separate migration job.
- **Persisted lazy v0→v1 rehash** (Postgres backend). On first
  authenticated use, a legacy `v0` key (plain SHA-256) is transparently
  rehashed to `v1` (HMAC-SHA256 under `KEY_HMAC_PEPPER`) and the updated
  digest is committed to the `api_keys` table.
- **Hard pepper gate** (`ErrPepperRequired`). When
  `KEY_STORE_BACKEND=postgres` and `AUTH_PROVIDER=apikey`, boot fails
  immediately if `KEY_HMAC_PEPPER` is unset. Closes the risk of a
  misconfigured replica falling back to unprotected v0 hashing on a
  shared store.
- **Key expiry enforcement (Phase 4).** `expires_at` is now enforced at
  Lookup on both file and Postgres backends. A key expires when
  `now >= expires_at`; a zero/NULL `expires_at` never expires.
- **Three-way reject taxonomy with bounded disclosure.** Auth rejections
  are classified into three messages: `invalid API key` (no-match —
  also returned on the timing-equalised miss path so non-holders cannot
  distinguish unknown-key from known-key), `key expired` (matched row,
  expiry passed; appends ` — renew at <KEY_RENEWAL_URL>` when set), and
  `key revoked` (matched row, `enabled=false`). The specific messages
  are only reachable by a caller holding the matched key's bytes.
- **`KEY_DEFAULT_TTL`** env var (default `8760h` ≈ 1 year). Applied by
  the admin REST API and `key-mgmt create` when no per-key `ttl`
  override is given. `0` means no default expiry. Does not apply to the
  static `MCP_API_KEY` path (always non-expiring).
- **`KEY_RENEWAL_URL`** env var (optional). URL appended to the `key
  expired` rejection message; empty = no hint appended.
- **Admin REST API TTL support.** `POST /admin/keys` and
  `PATCH /admin/keys/{id}` accept an optional `"ttl"` field (duration
  string; `"0"`/`"none"`/`"never"` = no expiry; non-positive parsed
  duration → HTTP 400). Admin responses (`KeySummary`) now include
  `expires_at`; the zero-value `0001-01-01T00:00:00Z` means no expiry.
- **`key-mgmt` CLI TTL and renew.** `key-mgmt create` gains `--ttl
  <dur|0>` (default from `KEY_DEFAULT_TTL`). New `key-mgmt renew
  <client-id> --ttl <dur|0>` subcommand extends or clears expiry from
  now; `--ttl` is required (the default TTL is not applied on renew).

### Fixed
- **`nvnm_overview` no longer tells agents a keyless deployment requires an
  API key.** The `prereqs` list was a package-level constant asserting that
  broadcasting needs "an API key on this server with the writer or admin
  role" — false since the authless flip, and model-visible to every connecting
  client. It is now derived from `cfg.KeylessWrites`, the same flag
  `RequiresAuth` reads to make the actual enforcement decision, so the stated
  requirement cannot drift from the enforced one. A keyless deployment now
  reports that no credential is required and that the wallet signature is the
  only identity the server sees.
- **`docs/RUNBOOK.md` no longer claims a hosted authless deployment "runs no
  key store at all."** The code does not permit that: `loadAPIKeys` fails boot
  with `ErrHTTPAuthRequired` when neither `MCP_API_KEY` nor
  `MCP_API_KEYS_FILE` is set on the HTTP transport, and that guard has no
  keyless exception. Such a deployment holds an operator credential that is
  never issued to any caller; callers remain wholly anonymous, but the
  Bearer-validation path stays mounted and an invalid token draws a `401`. The
  same incorrect claim is corrected in `internal/config`'s `KeylessPGDSN`
  godoc.

## [1.0.0-rc10] - 2026-06-19

Fixes from the rc9 dmome21 full smoke test (testnet, real MCP client),
re-verified end-to-end against a local rc10 binary over the real MCP protocol.

### Added

- `evm_call_contract` accepts an optional `from` address so callers can
  simulate permissioned reads that check `msg.sender`; omitting it preserves
  the prior zero-address behavior. (smoke F6)

### Changed

- Recognized, caller-input precompile revert reasons (e.g. an oversized
  checksum) now surface to the client as an actionable message instead of the
  generic `upstream operation failed`. Reasons are drawn from a fixed allowlist
  at the anchor boundary and carried by a new `ErrPrecompileValidation`
  sentinel; raw chain text (internal type paths) still collapses. (smoke F5)

### Fixed

- `nvnm_setup_verify_hash` / `nvnm_setup_verify_signature`: a hash/signature
  mismatch is now returned as a successful result with `ok: false` and the
  full remediation payload (`challenge`, `expected`/`recovered_address`,
  `next_actions`) instead of an error. The SDK discards structured output when
  a handler returns an error, so the remediation the tools were designed to
  give was previously dropped over the wire. Challenge derivation is now
  documented in the tool descriptions. (smoke F2)
- `anchor_prepare_add_record`: the server now rejects the empty JSON object
  `{}` (and whitespace-only variants) for `metadata` with an actionable
  message, matching the anchoring precompile, which rejects it on-chain. Prior
  guidance to "pass `{}`" was corrected in the tool schema, README, and
  MetaMask guide. (smoke F3a)
- `anchor_prepare_grant_role`: tool description now states it requires the
  `admin` role only, matching enforcement; it previously inherited shared prose
  that incorrectly advertised the writer/admin/automation roles. (smoke F4)

## [1.0.0-rc9] - 2026-06-19

### Fixed

- **`anchor_prepare_add_record` input ergonomics (rc8 E2E findings).** The
  anchoring precompile rejects an empty `checksum_algo` or `metadata` and caps
  `checksum` at 64 chars, but those constraints were undiscoverable from the
  tool schema and surfaced only as opaque gas-estimation errors. Now:
  `checksum_algo` and `metadata` are marked **required** in the tool schema and
  validated client-side (fail-loud, wrapping `missing required parameter`)
  before any RPC; and a `checksum` passed in its natural `0x`-prefixed form is
  stripped to the bare hex digest server-side so both representations work
  (`anchor_prepare_grant_role`'s optional record-scoping `checksum` is
  normalized the same way). Documented in `TOOL_REFERENCE.md`; the
  `METAMASK_GUIDE.md` and `README.md` examples were corrected to pass valid,
  complete inputs. No on-chain behavior change — purely input validation and
  normalization at the prepare boundary.
- **`anchor_get_records` honored `registry_id` (rc8 E2E follow-on).** The
  precompile's records query is keyed by registry *name*, so a `registry_id`
  filter was silently ignored — the registry_id-based lookup modes advertised by
  the tool returned an empty set even when the registry held records (a silent
  wrong answer, not an error). `GetRecords` now resolves `registry_id → name`
  internally (an explicit `registry` name still wins; an unknown id fails loud
  with a `resolve registry_id` error). Documented the id/name interchangeability
  in `TOOL_REFERENCE.md`. Integration tests assert id and name return the same
  records and that a bad id errors.
- **Clarified `pagination.total` is not authoritative.** The nvnm-testnet-1
  precompile returns `pagination.total: 0` even with `countTotal=true` and
  records present (a chain-side limitation, not a client decode bug — the
  decode struct matches the ABI). Documented on `anchor_get_records` and
  `anchor_get_registries` that callers should page using the length of the
  returned slice plus `limit`/`offset`, not `total`.
- **`evm_get_transaction` now populates `from` and reports not-found explicitly
  (rc8 E2E findings).** The transaction normalizer never mapped the recovered
  sender, so a real mined tx came back with an empty `from`; it is now mapped.
  Separately, a well-formed but non-existent hash yielded a zero-value object
  that read as `is_pending: true` with an empty hash, because the not-found
  guard only checked for a nil transaction (the RPC/decoder returns a non-nil
  empty struct). It now also treats a missing hash as not-found (a real
  transaction — pending or mined — always carries a hash) and returns
  `ErrTxNotFound`.
- **`anchor_get_registry`/`anchor_get_records` no longer leak the internal
  Cosmos proto type path on a not-found.** The precompile returns a raw
  `collections: not found … of type …mantrachain.anchoring.v1.Registry` error
  for an unknown registry id; it is now mapped to the clean `ErrRegistryNotFound`
  sentinel at the anchor-client boundary.

### Security

- **Tool-handler errors are now sanitized before reaching the client.** Errors
  returned from a tool handler are surfaced by the MCP SDK as `CallToolResult`
  content, which bypassed the receiving middleware's `SafeForClient` (that only
  sees protocol-level method errors). As a result, raw upstream error text —
  RPC failures, gas-estimation reverts, decode errors, internal Cosmos proto
  type paths — could leak verbatim to clients. All 21 tools are now registered
  through a single `addTool` wrapper that routes the handler's error through
  `SafeForClient`: known sentinels (not-found, auth, permission, input) pass
  through unchanged; everything else collapses to a generic upstream-failure
  message. Internal-implementation disclosure, not credential exposure (keys and
  tokens are never placed in error text), but closed as defense-in-depth.
- **Bumped indirect `btcd` to `v0.24.2` (clears Dependabot HIGH `GHSA-27vh-h6mc-q6g8`).** Not a reachable risk: `govulncheck` reports 0 affected and nothing imports the `btcd` root module (`go-eth` uses the separate `btcec/v2`); the bump clears the graph-level alert. `CONTRIBUTING.md` §8 gained a Dependabot-vs-`govulncheck` triage note for vendored deps.

## [1.0.0-rc8] - 2026-06-17

### Changed

- **Stateless multi-replica operation (Option 0).** The MCP Streamable-HTTP
  handler now runs with `StreamableHTTPOptions{Stateless: true}`. The server no
  longer keeps a per-pod session map, so any replica can serve any request and
  no load-balancer session affinity is required — plain round-robin scales
  throughput.
- **Write approval is now the client/agent's responsibility, not the server's.**
  The server-side MCP elicitation prompt before `evm_send_raw_transaction` was
  the only server→client request and the sole reason sessions had to be sticky;
  it has been removed. Writes gate on RBAC role (`writer`/`admin`/`automation`)
  plus `ENABLE_WRITE_TOOLS` only. The `initialize` instructions now state that
  the client/agent must obtain human confirmation before submitting a signed
  transaction; the caller-side signature remains the security boundary.

### Removed

- `WRITE_APPROVAL_DEFAULT` env var, the per-key `write_approval` field (admin
  REST API, key store, and `key-mgmt` CLI `set-approval` command / create
  `--write-approval` flag), the FusionAuth `automation → auto` approval mapping,
  and the `required`/`auto` distinction throughout. Writes are no longer gated
  by a server-side approval policy.

### Migration

- **Breaking, fail-loud.** Startup aborts with `ErrLegacyWriteApproval` if
  `WRITE_APPROVAL_DEFAULT` is set, and with `ErrLegacyKeyWriteApproval` (naming
  the offending key IDs) if any API-key-store entry still carries a
  `write_approval` field. Remove the env var from your config and strip the
  `write_approval` field from every key entry. See
  `docs/RUNBOOK.md#write-approval-removal`. Deliberate hard cut (no silent
  fallback), consistent with the `INVENIAM_* → NVNM_*` migration.

## [1.0.0-rc7] - 2026-06-12

> **Version naming note.** Tagged `v1.0.0-rc7` (no dot), continuing the
> `rc4`/`rc5`/`rc6` form. A dotted `1.0.0-rc.7` would sort *before* `1.0.0-rc6`
> under SemVer pre-release precedence (see the rc6 note below), so the no-dot
> form is required for correct ordering. The CHANGELOG header matches the tag.

### Fixed

- Completed the "anchor precompile emits no events" privacy-claim correction
  begun in rc6 across **all** remaining surfaces — the rc6 pass corrected only
  the `initialize` instructions string and `PRIVACY_DISCUSSION.md` and missed
  the rest. The false claim (the precompile DOES emit events exposing the
  anchored SHA-256 hash and the registry name in public logs) is now corrected
  in the runtime tool strings (`nvnm_overview` incl. the `privacy_by_design`
  response field, `wallet_status`, `nvnm_setup_wizard`), and in `DESIGN.md`,
  `README.md`, `TOOL_REFERENCE.md`, `PHASE_8_DESIGN.md`, and
  `marketing/PRODUCT_BRIEF.md`. Where a tool's limitation was justified by the
  false "no events" premise, the true reason is now stated: `wallet_status` and
  the wizard read only balance and nonce, never transaction contents.
- `DESIGN.md` no longer claims error messages are "never recorded in traces" —
  they are attached to internal span events for debugging (sanitized before
  reaching clients), matching `DATA_HANDLING.md`. Removed a non-existent
  `error_type` label from the `mcp.server.tool.errors` metric row in
  `DATA_HANDLING.md` (the code emits `mcp.method` + `mcp.tool.name` only).

### Changed

- Customer-facing surfaces that presented authentication as universal now carry
  the keyless-read qualifier: under `MCP_KEYLESS_READS=true` (the Inveniam-hosted
  default) only `evm_send_raw_transaction` authenticates and records a per-client
  identifier; the `anchor_prepare_*` tools are auth-exempt and anonymous reads
  carry no `client_id` (`README.md`, `OVERVIEW.md`, `TOOL_REFERENCE.md`,
  `OWASP_AUDIT.md`, `marketing/PRODUCT_BRIEF.md`, and the `nvnm_overview`
  runtime prerequisites text).

### Security

- The container image now runs as the distroless non-root user (`USER 65532:65532`
  in the Dockerfile), so a plain `docker run` matches the non-root posture the k8s
  `securityContext` already enforces.

### Documentation

- Recorded the hosted MCP service endpoints (`mcp-testnet.nvnmchain.io` /
  `mcp.nvnmchain.io`) in the canonical reference tables (`DESIGN.md` § Target
  Chain and the `README.md` quick-reference) — they were previously only in
  roadmap docs.

## [1.0.0-rc6] - 2026-06-11

> **Version naming note.** This release is tagged `v1.0.0-rc6` (no dot),
> continuing the `v1.0.0-rc4` / `v1.0.0-rc5` form rather than the dotted
> `v1.0.0-rc.N` used through rc.3. The no-dot form is deliberate: under SemVer
> pre-release precedence a dotted `1.0.0-rc.6` would sort *before* the existing
> `1.0.0-rc5` (the identifier `"rc"` is a prefix of `"rc5"`, so `"rc" < "rc5"`),
> ranking this release as older than its predecessor. `rc6` sorts correctly
> after `rc5`. The CHANGELOG header matches the tag string exactly.

### Security

- Bumped the Go toolchain to 1.26.4 (`go.mod` directive, Dockerfile base
  image `golang:1.26.4-alpine` + digest, and `GOTOOLCHAIN`) to patch two
  reachable standard-library advisories surfaced by `govulncheck`:
  `GO-2026-5039` (net/textproto, used by the SMTP and admin-HTTP paths)
  and `GO-2026-5037` (crypto/x509). No application code changes.

### Changed

- Boolean environment variables now fail loud on an unrecognized value
  instead of silently coercing it to the default. All seven boolean flags
  (`ENABLE_WRITE_TOOLS`, `ENABLE_PROMETHEUS`, `ENABLE_STDOUT_TELEMETRY`,
  `OTLP_INSECURE`, `MCP_KEYLESS_READS`, `NVNM_KEY_REQUEST_ENABLED`,
  `NVNM_TRUST_PROXY_HEADERS`) are parsed through a new `envBool` helper
  (`strconv.ParseBool` semantics: accepts `1/t/T/TRUE/true/True` and the
  false equivalents, trims whitespace). Previously a bare `== "true"`
  compare meant `ENABLE_WRITE_TOOLS=1` or `=True` silently produced a
  read-only server with no error; such values now abort startup with a
  message naming the offending key. Valid `true`/`false` configs are
  unaffected. The five `Load()`-level flags are grouped into a new
  `loadFeatureFlags` parser.

- `MCP_KEYLESS_READS` is now set explicitly in the Helm `values.yaml` and
  k8s `configmap.yaml` (self-hoster default `false`) and documented in
  `RUNBOOK.md` as a **required `true` invariant for the Inveniam-hosted
  deployment** — the published privacy policy represents that deployment as
  keyless-read, so running `false` there would falsify it. Self-hosters
  choose their own posture. No code change; the env var already existed.

### Fixed

- MCP authorization-spec compliance for HTTP transport: Claude-class clients
  (Claude Code / Desktop) no longer report "Needs authentication" when a valid
  static `Authorization: Bearer` token is configured. Two gaps are closed.
  (1) The OAuth discovery well-known paths `/.well-known/oauth-protected-resource`
  and `/.well-known/oauth-authorization-server` now return `404` — via a new
  `wellKnownGuard` ahead of `AuthMiddleware` (`internal/mcp/wellknown.go`) —
  instead of falling through to a gated `401`. A `404` signals "no OAuth
  discovery here, use your configured credentials"; the previous `401` read to
  a client as "OAuth-protected resource you cannot reach." The guard matches
  only those two exact paths, so `/.well-known/jwks.json` and any future
  well-known resource are unaffected. (2) Every `AuthMiddleware` `401` now
  carries a plain `WWW-Authenticate: Bearer` challenge (RFC 6750 / 7235) via a
  new `writeUnauthorized` helper — deliberately with **no** `resource_metadata`
  parameter, because this server authenticates opaque API keys / FusionAuth
  JWTs supplied out-of-band, not an OAuth flow. Credential validation, RBAC,
  and rate limiting are unchanged. Server-side behavior verified end-to-end
  through the full middleware chain.

- Corrected a false "non-eventful" privacy claim. The server's `initialize`
  instructions string (returned to every MCP client at session start) and
  `PRIVACY_DISCUSSION.md` stated the anchor precompile "emits no events." On-chain
  inspection (`eth_getLogs`) shows `add_record` emits an event exposing the
  anchored SHA-256 hash and `add_registry` exposes the registry name in public
  logs. The instructions string now states the true non-custody property (no
  server-side keys; prepare-sign-submit) and that anchored data is public —
  encode anything sensitive before anchoring. Supporting docs carry a dated
  retraction. No behavior change beyond the instructions-string content.

- Write-approval elicitation is now MCP-spec compliant. `evm_send_raw_transaction`
  under `write_approval: required` sends its confirmation prompt via MCP
  elicitation; the request previously carried only a `message` and **no
  `requestedSchema`**, which spec-strict clients (e.g. Claude / Fable 5) reject as
  malformed — so the broadcast could never complete from those clients (reported
  by an integrator whose script had to bypass the tool and write to chain
  directly). The request now sends `mode: "form"` and a valid `requestedSchema`
  (an object with one boolean `approve` property). The accept/decline/cancel
  action remains the decision. The gap was invisible in CI because the go-sdk
  in-process test client tolerates a nil schema; a new e2e test now asserts the
  outgoing request carries a valid form schema.

## [1.0.0-rc.5] - 2026-06-02

> **Version naming note.** Mantra tagged the previous release as
> `v1.0.0-rc4` (no dot) rather than the project's prior `v1.0.0-rc.3`
> (dotted) convention. This release returns to the dotted form for
> strict SemVer-pre-release compliance and to keep CHANGELOG headers
> consistent with the older entries. Both forms parse as valid SemVer;
> the dot is the project's continuing convention.

Phase 11 L3 self-serve API-key request endpoint complete; Phase 10 RD3
HTTP-level error-rate SLI implemented; Phase 9.14 carried-over k8s
manifest cleanups landed (**BREAKING** for existing deployments — see
`docs/RUNBOOK.md` § "K8s manifest migration (Phase 9.14 follow-up)");
miscellaneous OSS-hygiene work including the engineering-side Terms of
Service draft, Node.js 24 action bumps ahead of the 2026-09-16 runner
cutover, and the wallet-page repo migration from `inveniamcapital/`
into `NVNM-Chain/`.

### Added

- `internal/mcp/keys_pending.go`: file-backed `PendingKeyStore` for
  self-serve API-key requests with atomic-write JSON persistence and
  double-approve race guards. (PR #8 — Phase 11 L3 PR 1/3.)
- `internal/mcp/keys_request_http.go`: public `POST /api/v1/keys/request`
  endpoint with per-source-IP `KeyRequestRateLimiter`, body-size cap,
  email validation, and 202 `{request_id, status: "pending"}` response
  per Phase 11 RD3. New env vars: `NVNM_KEY_REQUEST_ENABLED` (opt-in),
  `NVNM_KEY_PENDING_FILE`, `NVNM_KEY_REQUEST_RATE_LIMIT`,
  `NVNM_KEY_REQUEST_RATE_BURST`, `NVNM_KEY_REQUEST_MAX_BODY_BYTES`.
  (PR #9 — Phase 11 L3 PR 2/3.)
- `internal/mcp/admin_keys_pending.go`: admin pending-review endpoints
  `GET /admin/keys/pending`, `POST /admin/keys/pending/{id}/approve`,
  `POST /admin/keys/pending/{id}/reject`. Approve mints the credential,
  persists the decision under a double-approve guard, and delivers the
  notification email; approve response includes the issued key so
  reviewers using the API directly (no SMTP) can deliver out-of-band.
  (PR #10 — Phase 11 L3 PR 3/3.)
- `internal/mcp/smtp.go`: provider-agnostic `EmailSender` interface
  with two implementations — `SMTPEmailSender` (plain SMTP with
  optional PlainAuth and CR/LF header-injection defense) and
  `LogOnlyEmailSender` (no-SMTP fallback that writes approval emails
  to structured logs for operators without SMTP wiring). New env vars:
  `NVNM_SMTP_HOST` / `NVNM_SMTP_PORT` / `NVNM_SMTP_USERNAME` /
  `NVNM_SMTP_PASSWORD` / `NVNM_SMTP_FROM` / `NVNM_SMTP_FROM_NAME`.
  Per Phase 11 RD2. (PR #10.)
- `internal/telemetry/http_responses.go` + new
  `internal/mcp/response_metrics.go` middleware: Phase 10 RD3 HTTP-
  level error-rate SLI with a `class` label on the new
  `mcp_http_responses_total` counter
  (`server_fault`/`customer_impact`/`client_error`/`success`).
  Wired in `server.go` as the outermost real-request layer (inside
  CORS, outside Origin guard). Adds three Prometheus alert rules to
  `deploy/prometheus/alerts.yaml`: `NvnmMCPServerFaultRate` (warn at
  1% 5xx ratio), `NvnmMCPServerFaultRateCritical` (5%), and
  `NvnmMCPCustomerImpactRate` (5% combined 5xx+429+408 ratio). (PR #5.)
- `internal/config.Config.WalletGeneratorURL` + wizard hook: the
  `nvnm_setup_wizard` `needs_wallet` response now surfaces the
  browser-hosted wallet generator page (default
  `https://wallet.nvnmchain.io`) alongside the existing snippet flow.
  New env var `NVNM_WALLET_GENERATOR_URL`. Phase 11 D-L8-2. (PR #7.)
- `docs/TERMS.md`: engineering-side Terms of Service draft for the
  hosted Service. Bakes in resolved decisions from
  `PHASE_11_DESIGN.md` § 14 — free-for-v1 + reserve-right-to-charge +
  no-grandfather (RD4); "reasonable efforts" availability (RD5);
  wallet-page out of scope (RD8); Apache 2.0 / Service bifurcation;
  acceptable-use enumerated against the real tool surface. Counsel-
  iteration items (jurisdiction, forum, effective date) appear in
  bracketed provisional form. (PR #2.)

### Changed

- **BREAKING for existing k8s deployments**: rename across
  `deploy/k8s/*` — namespace `inveniam-mcp` → `nvnm-mcp`; API-key
  mount path `/var/run/secrets/inveniam` → `/var/run/secrets/nvnm`;
  `app.kubernetes.io/part-of: inveniam` → `nvnm-chain` on every
  manifest; phantom `inveniam-keymgmt` reference in
  `networkpolicy.yaml` removed. Also fixes a Phase-9.14-era bug in
  `deploy/k8s/secret.yaml.example` (was still naming Secrets
  `inveniam-mcp-server-*` mismatching `deployment.yaml`, and was
  still setting `INVENIAM_EVM_RPC_URL` which fails loud at startup
  per Phase 8.9). Parallel-rollover migration documented in
  `docs/RUNBOOK.md` § "K8s manifest migration (Phase 9.14 follow-up)".
  (PR #6.)
- `.github/workflows/image.yml`: bumped all 5 Docker actions to
  versions on Node.js 24 ahead of the 2026-09-16 GitHub Actions
  runner cutover — `setup-qemu-action@v4`, `setup-buildx-action@v4`,
  `metadata-action@v6`, `login-action@v4`, `build-push-action@v7`.
  Per-action breaking-change analysis inline as workflow comments.
  Drop-in for this workflow's input shapes. (PR #4.)
- `nvnm_setup_wizard` `needs_wallet` response prose updated to
  introduce the wallet-generator URL alongside the language-specific
  code snippets. (PR #7.)

### Operational

- Wallet-generator-page repo migrated from
  `inveniamcapital/nvnm-wallet-page` (interim, 2026-05-27) to the
  canonical `NVNM-Chain/nvnm-wallet-page` via mirror-push of the
  scaffolding commit (`30cb60e`; same SHA preserved). Interim repo
  archived with deprecation banner. (PR #3.)
- `docs/IMPLEMENTATION_PLAN.md`: 6 backlog rows flipped to Completed
  (Phase 11 L3, k8s cleanups, Node.js 20, wallet-page migration,
  image.yml bumps). One row remains: marketing brief brand-positioning
  review (out of engineering scope). (PR #11.)
- `docs/RUNBOOK.md`: new env-var documentation rows for
  `NVNM_WALLET_GENERATOR_URL`, the five `NVNM_KEY_REQUEST_*` knobs,
  and the six `NVNM_SMTP_*` knobs.
- `docs/PRIVACY_DISCUSSION.md` § 3 (Draft B): `[TBD]` customer-
  onboarding PII schema replaced with the concrete L3 shape (email,
  optional company, free-text intended_use) now that the endpoint
  exists. The schema in code (`KeyRequestInput`) and the schema in
  the policy now match.

### Notes

- Phase 11 engineering scope is now complete. The remaining Phase 11
  exit criteria (Privacy Policy counsel sign-off, Anthropic/OpenAI
  directory submissions, launch announcement, support mailbox
  provisioning, beta-cohort onboarding) are non-engineering scope
  per the 2026-05-27 OQ walkthrough and belong with counsel /
  Inveniam Comms / Inveniam Product / Inveniam HR.
- Repo visibility flip from `private` to `public` is business-gated
  per the Phase 9.15 plan, not engineering-gated.

## [1.0.0-rc.3] - 2026-05-27

First signed release from the `NVNM-Chain/nvnm-mcp-server` home,
validating the Phase 9.14 Cosign cert-identity path end-to-end. Helm
chart bumps 0.2.1 → 0.2.2 to track the new image-tag default. Bundles
all the work in the Unreleased section below (Phase 9.4 DCO workflow,
Phase 9.7 multi-arch image + Cosign signing, Phase 9.14 repo move +
module-path rewrite, Phase 9.16 keyless-read middleware split, plus
the 2026-05-27 OQ-walkthrough resolutions baked into the design docs).

### Detail

Phase 9.14 (repo move + module-path rewrite): canonical home moved
from `inveniamcapital/NVNM_MCP_Server` (mixed-case placeholder org)
to `NVNM-Chain/nvnm-mcp-server` (lowercase-hyphen, matches the
destination org). Go module path rewritten from the vanity
placeholder `github.com/inveniam/nvnm-mcp-server` (which never
resolved to a real GitHub org) to
`github.com/NVNM-Chain/nvnm-mcp-server` (externally resolvable for
the first time). 112 occurrences across 60 files: 54 Go imports +
build/lint tooling (`.golangci.yml` local-prefixes, `Makefile`
goimports `-local`, `ci.yml` govulncheck `--ignore`, `release.yml`
ldflags `-X` target). Container image namespace moved from
`ghcr.io/inveniamcapital/nvnm-mcp-server` to
`ghcr.io/nvnm-chain/nvnm-mcp-server` (`Image` workflow `IMAGE_NAME`,
Helm `values.yaml`, k8s `deployment.yaml`, Helm chart README,
Phase 10 design doc, marketing brief, Privacy Policy publisher
identity table). Cosign cert-identity verification regex in release
notes updated to the new GitHub URL; prior releases
(`v1.0.0-rc.1`, `v1.0.0-rc.2`) retain their original release-page
links to `inveniamcapital/NVNM_MCP_Server` since the signed binary
assets and Cosign certificates were published under that identity.
Helm chart version 0.2.0 → 0.2.1 (rendered Deployment image
repository differs). Approach: fresh push to a Mantra-team-prepared
empty repo (full git history mirrored, `v1.0.0-rc.1` tag preserved),
not a GitHub repo transfer; no downstream consumers existed at the
old vanity Go path. In passing, 7 broken Prometheus `runbook_url`
entries pointing at `github.com/inveniam/NVNM_mcp_server` (which had
neither a valid org nor valid repo casing) were repaired to the new
home. Five operator-facing runtime-identifier cleanups (k8s
namespace `inveniam-mcp`, secret mount path
`/var/run/secrets/inveniam`, `app.kubernetes.io/part-of` label,
networkpolicy comment hygiene, marketing brand-positioning audit)
deferred to the Backlog Outstanding table for their own
operator-facing migration window.

Phase 9.7 (multi-arch container image + Cosign keyless signing):
added `.github/workflows/image.yml` building `linux/amd64` +
`linux/arm64` container images via Docker buildx (QEMU
cross-compile) and pushing to GHCR
(`ghcr.io/inveniamcapital/nvnm-mcp-server`). Triggers: `push` to
`main` (publishes `:main` + `:sha-<7>` tags), tag `v*` (publishes
`:<version>` + `:<major>.<minor>` + `:sha-<7>`), and `pull_request`
(builds only, no push). Manifest digest is keyless-signed via
`sigstore/cosign-installer@v3` with identity bound to
`token.actions.githubusercontent.com`; buildx SLSA provenance and
SBOM attestations are attached to the manifest. The Dockerfile was
already multi-arch-ready (`TARGETARCH` -> `GOARCH`). Dedicated
workflow file so QEMU's slow cross-compile path does not slow the
fast Go-test feedback loop in `ci.yml`. First push exercises the
path end-to-end.

Phase 9.4 (DCO sign-off CI hook): added
`.github/workflows/dco.yml` enforcing
`Signed-off-by: Name <email>` trailers on every non-merge commit in
a pull request. Failures print the offending SHAs and a fix recipe
(`git commit --amend -s` or `git rebase --signoff`). Workflow form
chosen over GitHub-App form because App installations are ephemeral
across the planned Phase 9.14 NVNM-Chain org transfer; a workflow
moves with the repo. `CONTRIBUTING.md` § 6 (DCO) updated to point at
the workflow file. The optional DCO GitHub App for per-commit
comment threading can be added later without changing the workflow.

Phase 9.16 (keyless-read auth middleware split): split the HTTP auth
chain so read tools can run anonymously while write tools keep their
existing auth requirement. New env vars `MCP_KEYLESS_READS=false`
(default), `MCP_ANON_RATE_LIMIT=5`, `MCP_ANON_RATE_BURST=5`
(HTTP-only; stdio remains all-trusted). New components:
`internal/mcp/authpolicy.go` introduces a fail-closed exempt-tool
registry (20 read/prepare tools exempt; only
`evm_send_raw_transaction` requires auth) plus an MCP receiving
middleware that rejects anonymous calls to gated tools;
`internal/mcp/anonrate.go` adds an `AnonReadRateLimiter` that throttles
anonymous traffic per source IP and bypasses authed requests.
`AuthMiddleware` now admits anonymous requests when the
`Authorization` header is fully absent (a present-but-invalid token
is still rejected). Telemetry omits `client_id` from logs and span
attributes on anonymous calls (absent, not empty-string) so anonymous
traffic carries no per-caller identifier. `apperrors.ErrAuthRequired`
added alongside `ErrPermissionDenied` and passed through
`SafeForClient` so the rejection reaches the MCP client with its
identity intact. Documented in `.env.example`, `docs/RUNBOOK.md`
env-var table, `docs/DATA_HANDLING.md` §§2/6/7.2. The Inveniam-hosted
Draft B privacy policy can now publish honestly (its "no per-customer
identifier on read traffic" commitment is enforced in code).
End-to-end coverage in `internal/mcp/server_e2e_test.go`
(`TestE2E_Keyless_*`). Backward-compatible: with the default
`MCP_KEYLESS_READS=false`, behavior is identical to pre-9.16.

Phase 9.2 (Issue + PR templates): added `.github/ISSUE_TEMPLATE/`
(`bug_report.md`, `feature_request.md` with a thin-proxy / no-custody
scope-fit checklist, `question.md` with a `docs/RUNBOOK.md` pre-flight)
plus `config.yml` (blank issues disabled; security reports routed to the
GitHub private-advisory flow per `SECURITY.md` rather than a raw email;
Discussions + docs contact links per the GitHub Discussions decision),
and `.github/PULL_REQUEST_TEMPLATE.md` (DCO sign-off, required
linked-issue/design field, docs/tests/CHANGELOG sync checklist). Honors
CONTRIBUTING.md §5's existing forward-reference to "the PR template."
Contributor-facing only; no runtime behavior change. Sequencing step 2
of Phase 9 (OSS Readiness).

Phase 9.5 (CORS middleware): added `internal/mcp/CORSMiddleware`, wired
as the outermost HTTP layer, so browser-hosted MCP clients can make
cross-origin requests. It shares the existing `NVNM_ALLOWED_ORIGINS`
allowlist but is a distinct concern from the Phase 8 Origin guard (CORS
*grants* browser permission; the Origin guard *rejects* spoofed origins —
both run). Answers `OPTIONS` preflight (`204` with `Allow-Origin`,
`Allow-Methods`, `Allow-Headers: Authorization, Content-Type,
Mcp-Session-Id`, `Max-Age`); exposes `Mcp-Session-Id` on actual
responses; `Access-Control-Allow-Credentials: false` (no cookies);
`Vary: Origin` when echoing. Server-to-server callers (no `Origin`
header) are unaffected. No new config. Built test-first. Docs:
`docs/RUNBOOK.md` "CORS (cross-origin browser access)" section.

Phase 9.6: Helm chart production polish. Chart bumped from `0.1.0`
to `0.2.0`. Hardened pod + container `securityContext`
(`runAsNonRoot`, distroless UID/GID 65532, `readOnlyRootFilesystem`,
all capabilities dropped, `seccompProfile: RuntimeDefault`); added
starter resource defaults (`100m/128Mi` request, `500m/256Mi`
limit, documented as starter values to be re-sized in Phase 10);
default `replicaCount: 2`; new optional templates for
PodDisruptionBudget (gated by `replicaCount > 1`), NetworkPolicy
(narrow egress + scoped MCP ingress), and Ingress (off by default,
cert-manager + nginx worked example in values.yaml). New chart
README at `deploy/helm/nvnm-mcp-server/README.md` covering values,
mainnet-vs-testnet, and gotchas. `helm lint` clean; `helm template`
renders 4 objects at defaults and 8 with all features enabled.
Sequencing step 6 of Phase 9 (OSS Readiness); no runtime behavior
change to the server binary.

Phase 9.9 (Makefile drift cleanup): the `run-local` target no longer
embeds chain values; it sources `.env` (failing loud if absent) and
runs `bin/nvnm-mcp-server --transport http`, so the operator's `.env`
is the single source of truth (no more stale retired-testnet `58887`
in the Makefile). Curl-probe targets (`healthz`, `readyz`, `metrics`)
now read `METRICS_ADDR` with a default of `:9190` matching
`.env.example` (was hardcoded `:9090`); they also switched from
`curl -s` to `curl -sSf` so HTTP errors fail non-zero. The four
broken per-tool probe targets (`mcp-init`, `mcp-chain-id`,
`mcp-registries`, `mcp-anchor-info`) were removed and replaced by a
single parameterized `make mcp-probe TOOL=<name> ARGS='<json>'` that
performs the full `initialize` -> `Mcp-Session-Id` capture ->
`notifications/initialized` -> `tools/call` handshake inline against
`MCP_HTTP_ADDR` (default `:8180`); pretty-prints with `jq` when
available. New `make mcp-probe-help` prints example usages. Help
text in `make help` updated accordingly. Makefile only; no behavior
change in the server.

Phase 9.12: mainnet cutover playbook landed at `docs/MAINNET_CUTOVER.md`.
Documents the testnet → mainnet config diff (`NVNM_EVM_RPC_URL`,
`NVNM_CHAIN_ID`, `NVNM_CHAIN_ENVIRONMENT`), validation sequence,
rollback path, and the open precompile-pagination question parked for
Phase 10 staging. Doc only; execution is Phase 10. Sequencing step 12
of Phase 9 (OSS Readiness); no behavior change.

Phase 9.3: per-file SPDX license headers added to every .go file
under `cmd/` and `internal/` (100 files). Mechanical bulk rewrite
recorded in `.git-blame-ignore-revs`; CI lint enforces the header on
future additions. Sequencing step 3 of Phase 9 (OSS Readiness); no
behavior change.

Phase 9.1: OSS foundation documents shipped (LICENSE, NOTICE,
CODE_OF_CONDUCT, CONTRIBUTING, SECURITY). Sequencing step 1 of Phase 9
(OSS Readiness); no behavior change.

Phase 9 prep (PR #23): surface a server-level `instructions` string
in the MCP initialize response so first-contact agents receive the
lobby pointer and the privacy-by-design caveat at session start, even
if their client compresses or omits tool descriptions.

Dependency bumps (2026-05-18): three workflow / base-image bumps
landed via Dependabot (golang 1.26.2 -> 1.26.3 alpine,
actions/download-artifact v7 -> v8, softprops/action-gh-release v2
-> v3). Plus a manual go-sdk bump 1.5.0 -> 1.6.0 (this PR) after
Dependabot's auto-rebase repeatedly failed on stale vendor/ state.

Phase 8.9: hard cut from the legacy `INVENIAM_*` env-var prefix to
`NVNM_*` and matching server-identity rename. Single coordinated
BREAKING change.

### Changed

#### Phase 9.6: Helm chart production polish

- `deploy/helm/nvnm-mcp-server/Chart.yaml`: chart `version` bumped
  from `0.1.0` to `0.2.0` (semver-meaningful chart change:
  added templates, new values keys, hardened defaults). `appVersion`
  left at `0.5.0` to match `values.image.tag`; Phase 10 will retag
  against the canonical app version in
  [`internal/version/version.go`](internal/version/version.go) at
  the next multi-arch release.
- `deploy/helm/nvnm-mcp-server/values.yaml`: structural rewrite
  with section-level comments explaining intent and override
  guidance. Notable defaults:
  - `replicaCount: 2` (minimum redundancy during voluntary
    disruptions; one pod cannot survive a node drain).
  - `resources.requests: {cpu: 100m, memory: 128Mi}` and
    `resources.limits: {cpu: 500m, memory: 256Mi}`. Documented as
    *starter* values aimed at staging; real capacity planning is
    Phase 10. Override per-environment.
  - `podDisruptionBudget.enabled: true` (with the rendering
    double-gated by `replicaCount > 1` -- a one-pod deployment
    cannot meaningfully satisfy `minAvailable=1`).
  - `networkPolicy.enabled: false` (off because not every CNI
    enforces NetworkPolicy; flip on for Calico / Cilium / etc.).
    Egress pre-populated for HTTPS (EVM RPC + FusionAuth JWKS),
    OTLP gRPC (4317), and DNS.
  - `ingress.enabled: false` with a worked cert-manager +
    nginx-ingress example commented in-file.
  - Pod- and container-level `securityContext` blocks expanded to
    cover `runAsNonRoot: true`, `runAsUser/Group: 65532`,
    `fsGroup: 65532`, `allowPrivilegeEscalation: false`,
    `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`,
    and `seccompProfile.type: RuntimeDefault`. UID 65532 matches
    the distroless `nonroot` convention used by
    `gcr.io/distroless/static-debian12` (see [Dockerfile](Dockerfile)).
- `deploy/helm/nvnm-mcp-server/templates/deployment.yaml`: pod-
  level `securityContext` now renders the full block via `toYaml`
  so additions in `values.yaml` (notably `fsGroup` and
  `seccompProfile`) flow through without template edits.

Validation: `helm lint` clean (only the informational "icon is
recommended" hint); `helm template` smoke-tested in two modes
(default-values render produces 4 objects: ConfigMap, Service,
Deployment, PDB; full-feature render with NetworkPolicy + Ingress
+ HPA + ServiceMonitor enabled produces 8). No runtime behavior
change to the server binary. New templates (PDB, NetworkPolicy,
Ingress) are catalogued under `### Added` below.

#### Phase 9.11: README polish for OSS audience

- Added a one-paragraph elevator above the existing first lines: what
  the server is, who it is for, and why an unfamiliar reader should
  care. Existing intro paragraph preserved underneath.
- Added a status-badge row at the top: CI status (GitHub Actions on
  `main`), license (Apache 2.0), latest release (shields.io GitHub
  release tag), Cosign-signed (release pipeline).
- Added an ASCII "Request Flow" diagram of the HTTP middleware chain
  (`originGuard` -> `failGuarded` -> `limitRequestBody` ->
  `AuthMiddleware` -> `rateLimitMiddleware` -> MCP SDK -> tool handler
  -> EVM client). Sourced verbatim from
  [`internal/mcp/server.go`](internal/mcp/server.go).
- Added a "Documentation" link tree pointing at the OSS foundation
  files (`LICENSE`, `NOTICE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `SECURITY.md`, `CHANGELOG.md`) and the deeper technical references
  (`docs/DESIGN.md`, `docs/RUNBOOK.md`, `docs/SECURITY_AUDIT.md`,
  `docs/DATA_HANDLING.md`, `docs/KEY_CUSTODY_THREAT_MODEL.md`,
  `docs/TOOL_REFERENCE.md`, `docs/IMPLEMENTATION_PLAN.md`).
- Added a "What this server is not" scope-statement section that
  mirrors `CLAUDE.md`'s private list (not a chain node, not a wallet,
  not a custodian, not an orchestrator), adapted to public-audience
  wording.
- Drive-by: flipped the License footer from the stale "Proprietary.
  All rights reserved." to Apache 2.0 with a pointer to the LICENSE
  file shipped by Phase 9.1.

No behavior change. Status paragraph, tools listing, configuration
env-var tables, and `docs/` structure listing left untouched per
Phase 9.11 scope.

#### Bump `github.com/modelcontextprotocol/go-sdk` 1.5.0 -> 1.6.0

- Direct dep `github.com/modelcontextprotocol/go-sdk` upgraded from
  1.5.0 to 1.6.0. Transitive: `github.com/google/jsonschema-go`
  0.4.2 -> 0.4.3.
- `vendor/` regenerated; 91 files changed (-1289 net lines as the
  vendor tree contracted around upstream cleanup).
- Manually applied because Dependabot's PR #19 auto-update repeatedly
  failed at the dependency-resolution level ("Dependabot failed to
  update your dependencies"). #19 is closed in favor of this PR.

Two upstream behavior changes in 1.6.0 were reviewed against this
codebase before merge:

- **Default cross-origin protection moved from on to off** in the
  SDK. Verified non-applicable: our own `originGuard` middleware sits
  at the *outermost* position in the HTTP handler chain (see
  [`internal/mcp/server.go:183`](internal/mcp/server.go#L183)),
  before the SDK ever sees a request. The SDK-level default change
  is independent of our enforcement.
- **`SetError` no longer overwrites `CallToolResult.Content`**.
  Verified non-applicable: `grep -rn "SetError\b" --include='*.go'
  cmd/ internal/` returns zero matches. We do not call `SetError`
  anywhere.

### Added

#### Phase 9.6: New Helm templates

- `deploy/helm/nvnm-mcp-server/templates/poddisruptionbudget.yaml` --
  optional PDB at `minAvailable: 1`. Gated by
  `podDisruptionBudget.enabled` AND `replicaCount > 1` so the
  template does not render an undrainable single-pod PDB by
  default.
- `deploy/helm/nvnm-mcp-server/templates/networkpolicy.yaml` --
  optional `networking.k8s.io/v1 NetworkPolicy`. Ingress opens the
  metrics port (9090) for in-cluster scrapers + kubelet probes and
  scopes the MCP port (8080) to peers listed in
  `networkPolicy.ingressFrom`. Egress is narrowed to HTTPS, OTLP
  gRPC, and DNS by default; override `networkPolicy.egressPorts`
  for tighter rules. The admin REST listener (default loopback) is
  intentionally omitted; the inline comment points operators at
  the example admin rule in
  [`deploy/k8s/networkpolicy.yaml`](deploy/k8s/networkpolicy.yaml).
- `deploy/helm/nvnm-mcp-server/templates/ingress.yaml` -- optional
  `networking.k8s.io/v1 Ingress`. Off by default; the chart does
  not presuppose an ingress controller. Worked example in the
  `values.yaml` comments uses cert-manager + nginx.

#### Mainnet cutover playbook (Phase 9.12)

- `docs/MAINNET_CUTOVER.md` -- new operator-facing playbook for moving a
  Helm/k8s deployment from testnet (`nvnm-testnet-1` / `787111`) to mainnet
  (`nvnm-1` / `1611`). Five sections: preconditions (RPC reachable,
  precompile present, FusionAuth if used, DNS, legacy `INVENIAM_*`
  hygiene), config changes (the three pinned env vars + ConfigMap and Helm
  diffs), validation sequence (pre-cutover sandbox + post-cutover
  production probes against `nvnm_overview`, `wallet_status`, `anchor_info`,
  `readyz`, and `evm.rpc.errors`), rollback (revert + redeploy; no
  on-chain unwind needed), and the open question about mainnet precompile
  pagination parked for Phase 10 staging.
- `README.md`: `docs/` listing updated to include `MAINNET_CUTOVER.md`.
- `docs/IMPLEMENTATION_PLAN.md` § 9.12: marked DONE.

#### Per-file SPDX license headers (Phase 9.3)

- Every `.go` file under `cmd/` and `internal/` now carries a
  two-line SPDX header (`SPDX-License-Identifier: Apache-2.0`
  + copyright). 100 files; `vendor/` excluded.
- `scripts/add_license_headers.sh` -- idempotent prepend; safe to
  re-run.
- `scripts/check_license_headers.sh` -- CI guard invoked from
  `.github/workflows/ci.yml`'s new "License headers" step; fails
  the build if any `.go` file under `cmd/` or `internal/` is
  missing the header.
- `.git-blame-ignore-revs` -- created at repo root with the
  rewrite commit's full hash. GitHub's blame view honors this
  automatically; local users opt in via `git config
  blame.ignoreRevsFile .git-blame-ignore-revs` (documented in
  `CONTRIBUTING.md` § 5).

#### OSS foundation documents (Phase 9.1)

- `LICENSE` -- standard Apache 2.0 text (canonical SHA-256
  `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`,
  no trailing whitespace).
- `NOTICE` -- minimal Apache attribution declaring Inveniam Capital
  Partners as the original copyright holder.
- `CODE_OF_CONDUCT.md` -- Contributor Covenant 2.1, verbatim.
  Enforcement contact reserved with placeholder
  `<EMAIL_TBD:conduct@nvnmchain.io>` until the alias is provisioned.
- `CONTRIBUTING.md` -- dev setup, build & test, test layers,
  commit/PR norms, DCO sign-off requirement, security-disclosure
  policy, and vendor-directory rules. 8 sections per
  `docs/PHASE_9_DESIGN.md` § 3.2. Maintainer contact reserved with
  placeholder `<EMAIL_TBD:maintainers@nvnmchain.io>`.
- `SECURITY.md` -- private-disclosure path (GitHub Security Advisories
  primary; `<EMAIL_TBD:security@nvnmchain.io>` fallback). Enumerates
  deliberate hardening invariants so researchers don't report design
  properties as bugs. Response SLO: 3-day acknowledgement, 7-day
  initial severity assessment, 90-day coordinated disclosure window.
  Explicit "no monetary bug bounty" per Phase 9 decision D4.
- `.env.example` -- starter template covering required chain config,
  HTTP transport, both auth providers, write-tool gating, integration-
  test credentials, and observability. All sensitive fields are
  `PLACEHOLDER`; `.env` itself is gitignored.

All mail-alias references use the disambiguating placeholder form
`<EMAIL_TBD:foo@nvnmchain.io>` so eventual substitution is mechanical
(`sed -i 's/<EMAIL_TBD:foo@nvnmchain.io>/foo@nvnmchain.io/g'`).
Pre-merge grep for the literal substring `EMAIL_TBD` still catches
every occurrence and is a Phase 9 exit criterion before the public
repo flip (Phase 9.15).

#### MCP initialize-response `instructions` string (PR #23)

- `internal/mcp/server.go`: `NewServer` now passes a populated
  `mcp.ServerOptions{Instructions: ...}` to the SDK constructor
  (previously `nil`). The SDK propagates the string into the
  `initialize` response per the MCP spec field
  `InitializeResult.instructions`; clients are expected to treat it
  like a system-prompt hint the model sees before any tool
  description is processed.
- Content: a three-sentence orientation that names the server, states
  the no-events privacy property, and points first-time agents at
  `nvnm_overview` for the canonical six-step journey. Kept terse on
  purpose -- the richer chain summary, prereqs, and journey still
  live in the `nvnm_overview` tool response; the instructions string
  points at that tool rather than duplicating it. Future changes to
  the chain summary or journey only need to update one place
  (`tools_overview.go`).
- Why: defense in depth for the lobby-tool pattern. The existing
  design relies on the agent noticing "Call this first if you have
  never used this server before" inside the `nvnm_overview` tool
  description; that works in clients that surface full descriptions
  to the model but fails silently in clients that compress them or
  feed tool names only. The instructions field lands at the protocol
  level and is much more likely to be read before the agent picks a
  tool. Same reasoning that motivated repeating the privacy caveat
  in `funded_active` wizard messages -- instructions is just the
  highest-leverage place to repeat it.
- Test: `TestE2E_Initialize_IncludesInstructions` asserts the field
  is non-empty and contains both `nvnm_overview` and `emits no
  events`. Wording-stable (substring check, not full-string match)
  so future copy edits do not break the test.

### Changed (BREAKING)

#### Env var prefix: `INVENIAM_*` -> `NVNM_*` (hard cut, no alias)

- All chain/RPC config keys renamed. The three legacy keys
  (`INVENIAM_EVM_RPC_URL`, `INVENIAM_EVM_ARCHIVE_RPC_URL`,
  `INVENIAM_CHAIN_ID`) are no longer read. New names per
  `docs/RUNBOOK.md#env-var-migration`:
  `NVNM_EVM_RPC_URL`, `NVNM_EVM_ARCHIVE_RPC_URL`, `NVNM_CHAIN_ID`.
- `Config.Load` runs a pre-validation pass that scans `os.Environ()`
  for any of the three legacy keys. If **any** are present the server
  exits immediately with `ErrLegacyEnvVars` and a pointer to the
  migration runbook. **The check fires even when the matching
  `NVNM_*` is also set** -- dual-populated config is the silent-drift
  trap fail-loud exists to catch. An operator who thinks they
  migrated but left a stale `INVENIAM_*` in a ConfigMap hears about
  it on the next deploy, not when someone later unsets `NVNM_*` and
  the legacy value silently takes over. The strict policy was
  chosen 2026-05-13 over the original "only fail if `NVNM_*` is
  unset" design wording. See `CLAUDE.md` "Migration hygiene principle"
  for the broader rule this case follows.
- Test: `TestLoad_RejectsLegacyEnvVars` (table-driven across all
  three keys, with valid `NVNM_*` also set) asserts the strict
  policy.

#### Server identity rename

- MCP `serverName` constant: `inveniam-evm` -> `nvnm-chain`. Visible
  in the `initialize` response and any client-side server-tab label.
- `OTEL_SERVICE_NAME` default: `inveniam-mcp-server` -> `nvnm-mcp-server`.
- Internal OTel `Tracer` and `Meter` names: `inveniam-mcp-server` ->
  `nvnm-mcp-server`. Dashboards that filter by `service.name`,
  `tracer`, or `meter` need their queries updated; metrics keep
  flowing, just under different labels.
- Helm chart directory: `deploy/helm/inveniam-mcp-server/` ->
  `deploy/helm/nvnm-mcp-server/`. `Chart.yaml` `name` field +
  every template-helper include updated to match. (The image
  repository in `values.yaml` was carried in this Phase 8.9 commit
  as a deferred item and renamed in 8.13 below as part of the
  atomic binary + Docker artifact rename.)
- Kubernetes ConfigMap (`deploy/k8s/configmap.yaml`) and Helm
  `values.yaml` migrated to `NVNM_*` keys; ConfigMap chain ID stays
  at `787111` (current testnet, `nvnm-testnet-1`).
- `Makefile` `run-local`, `docker-run`, and `docker-smoke` targets
  updated to set `NVNM_*` env vars.

#### Binary + Docker artifact identity rename (Phase 8.13)

- `cmd/inveniam-mcp-server/` -> `cmd/nvnm-mcp-server/`. The Go
  module path (`github.com/inveniam/nvnm-mcp-server`) already
  matched the new name, so no import-path edits were needed.
- Binary name: `Makefile` `BINARY_NAME` / `CMD_DIR` / `DOCKER_IMAGE`,
  `Dockerfile` build output + `ENTRYPOINT`, and CI build paths now
  produce `nvnm-mcp-server`. Release artifacts published from
  `.github/workflows/release.yml` use the new name template
  (`nvnm-mcp-server-${TAG}-<os>-<arch>`), with matching cosign
  verification instructions in the release-notes body.
- Published Docker image path: Helm `values.yaml` `image.repository`
  is now `ghcr.io/inveniamcapital/nvnm-mcp-server`. The first
  release tag pushed after this commit publishes to the new path;
  the old `inveniamcapital/inveniam-mcp-server` image stays in
  ghcr but receives no further updates. Operators pinning to the
  old image must either flip `image.repository` (Helm) or update
  the `image:` field in their K8s `Deployment` manifest.
- K8s manifests (`deploy/k8s/*.yaml`): every
  `app.kubernetes.io/name` label, container name, and resource
  `metadata.name` (Deployment / Service / HPA / ServiceMonitor /
  NetworkPolicy / Namespace label) renamed; image reference flipped
  to the new ghcr path; ConfigMap and Secret references renamed
  (`inveniam-mcp-server-config` -> `nvnm-mcp-server-config`,
  `inveniam-mcp-server-keys` -> `nvnm-mcp-server-keys`,
  `inveniam-mcp-server-secret` -> `nvnm-mcp-server-secret`).
- Prometheus alerts (`deploy/prometheus/alerts.yaml`): alert group
  name, every `app:` label, the scrape job filter
  (`up{job="..."} == 0`), and the descriptive prose all renamed.
- Grafana dashboard (`deploy/grafana/dashboard.json`): `title` and
  `uid` updated. **Operator action:** the dashboard `uid` change
  breaks existing direct URLs (`/d/inveniam-mcp-server/...`) --
  re-import the dashboard (or update the panel `uid` in your
  provisioning files) to pick up the new identifier.
- Internal: `internal/evm/tracing.go` `evmTracerName` constant;
  startup log line in `cmd/nvnm-mcp-server/main.go`.

### Migration

**Env vars (8.9).** Operators must rename `INVENIAM_*` to `NVNM_*`
in every layer that sets chain config -- ConfigMaps, Helm overlays,
`.env` files, systemd units, Compose files, Terraform, shell
wrappers. **Don't keep the old key alongside the new one** -- the
server refuses to start when it sees both. Migration table and
worked example in `docs/RUNBOOK.md#env-var-migration`.

**Binary + Docker image (8.13).** No automatic detection, just
path changes:

- Binary on PATH: `inveniam-mcp-server` -> `nvnm-mcp-server`
  (wrapper scripts, systemd `ExecStart`, MCP client launchers,
  CI invocations).
- Docker image: `ghcr.io/inveniamcapital/inveniam-mcp-server:*` ->
  `ghcr.io/inveniamcapital/nvnm-mcp-server:*`. The old path stops
  receiving updates after this release; pin by digest if you need
  the pre-rename image for rollback testing.
- K8s resources: if you applied the previous `deploy/k8s/*.yaml`
  manifests, the renamed `metadata.name` fields mean a
  `kubectl apply -k deploy/k8s/` will create new resources rather
  than mutating the old ones. Plan a deliberate cutover (parallel
  deploy + traffic shift, or scheduled downtime + delete + apply).
- Grafana: re-import or update provisioning to pick up the new
  dashboard `uid` (`nvnm-mcp-server`); direct `/d/inveniam-mcp-server/`
  URLs will 404.

Phase 9.16 (part 1 — FusionAuth client_id privacy): the FusionAuth JWT
`sub` is no longer logged. It is now hashed into `client_id` via a keyed
HMAC-SHA256 (`MCP_CLIENT_ID_HMAC_KEY`), so the logged identifier is stable
for audit correlation but not reversible to a real-world identity without
the server-held key; and the former DEBUG `subject` log line was removed
entirely. **Breaking for FusionAuth deployments:** `MCP_CLIENT_ID_HMAC_KEY`
is now REQUIRED when `AUTH_PROVIDER=fusionauth` — startup fails loud if
unset (at both config validation and validator construction). `client_id`
values change from the raw `sub` to its HMAC, so historical log
correlation across this upgrade is broken (acceptable). apikey deployments
are unaffected. Implements privacy-policy decisions §2.1 D4/D9. (Remaining
9.16 work — the keyless-read middleware split — lands separately.)

---

## [1.0.0-rc.2] -- 2026-05-13

Phase 8.1-8.8 ship: tool annotations + `next_actions` envelope across
all tools, EIP-1559 default, Origin-header validation, API-key hashing
migration, five new onboarding tools, plus the defiweb/go-eth swap
and K8s Secret pattern cleanup.

### Added

#### MCP tool surface (16 -> 21 tools)

- **Five onboarding tools (Phase 8.8):**
  - `nvnm_overview` (closed-world read) -- static lobby tool. Returns
    chain identity (name, env, ID, precompile, explorer/docs/bridge
    URLs, env-aware native/wrapped token naming), a 2-3 sentence
    "what is NVNM Chain" blurb that includes the privacy-by-design
    property, a 6-step canonical agent journey, and `next_actions`
    pointing at `nvnm_setup_wizard`. No chain calls.
  - `wallet_status` (open-world read) -- one-shot snapshot of an EVM
    address. Returns balance (wei + env-aware human form in
    `wmmUSD`/`wmantraUSD`), pending nonce, `has_sent_tx`, and one of
    three honest status values: `unfunded`, `funded_unused`,
    `funded_active`. `funded_active` means "has sent any tx," NOT
    "has anchored" -- the chain emits no events by design.
  - `nvnm_setup_wizard` (open-world read) -- four-state prose-guided
    flow: `needs_wallet` (samples for Python/JS/Go that store keys
    via `keyring` / mode-0o600 `.env` / `os.WriteFile` mode 0o600,
    never print them); `unfunded` (bridge instructions);
    `funded_unused` (optional verify_hash + verify_signature
    challenges); `funded_active` (usage patterns + anchor-prepare
    pointers, with explicit "any tx, not anchored" caveat).
  - `nvnm_setup_verify_hash` + `nvnm_setup_verify_signature` (both
    closed-world read, pure compute) -- stateless verification
    helpers. Challenge is
    `sha256(lower(address) + ":" + protocol-version-tag)` so the
    server can recompute the expected value from the address alone
    (no per-call state, no time dependence). Signature path uses
    EIP-191 personal_sign via defiweb's `ECRecoverer.RecoverMessage`.
- A unit test asserts wizard sample code uses an allowlisted
  safe-storage primitive per language; if a future contributor
  changes a sample to print the key the test fails.

#### MCP `ToolAnnotations` on every tool (Phase 8.2)

- Three annotation constructors in `internal/mcp/annotations.go`
  (`newOpenWorldReadOnly`, `newClosedWorldReadOnly`,
  `newDestructiveWriteTool`) return a fresh `*mcp.ToolAnnotations`
  per call -- no shared singleton pointers (PR #20 Q4).
- All 21 tools carry explicit `Title`, `Description`, and
  `Annotations` with an explicit `OpenWorldHint`. `evm_send_raw_-`
  `transaction` locked in as `DestructiveHint=true,`
  `OpenWorldHint=true`. Regression tests prevent silent relaxation.

#### `next_actions` envelope on every tool (Phase 8.3)

- Per-tool hint builders in `internal/mcp/next_actions.go`. Most
  return static hints; data-dependent ones branch on receipt status,
  bytecode presence, empty registries, and (for
  `evm_send_raw_transaction`) echo the tx hash into the receipt-poll
  hint so the agent has a copy-pasteable next call.
- Envelope structs in `internal/mcp/envelopes.go` embed the
  underlying response types and add `NextActions []NextAction`.
  JSON shape stays backwards-compatible via field promotion.
- AST reachability test parses every non-test `.go` file in the
  package, collects every `Tool:` literal that appears inside a
  `NextAction` composite literal, and asserts each name is in the
  registered tool set. Catches typos and stale references in every
  branch of every builder.

#### EIP-1559 prepare-tools (Phase 8.4)

- `anchor_prepare_add_registry`, `anchor_prepare_add_record`, and
  `anchor_prepare_grant_role` now build type-2 transactions by
  default. `MaxFeePerGas = 2 * SuggestGasPrice` (2x headroom against
  baseFee inflation), `MaxPriorityFeePerGas = SuggestGasTipCap` with
  a 1-gwei fallback when the RPC returns zero or errors. `GasPrice`
  dual-populated (`= MaxFeePerGas`) so legacy-only signers still
  have a usable value.
- `UnsignedTransaction` gains `Type`, `MaxFeePerGas`, and
  `MaxPriorityFeePerGas` (all `omitempty` -- type-0 responses
  preserve the legacy JSON shape exactly). `WalletTransactionRequest`
  gains the same fee fields; `GasPrice` becomes `omitempty` so
  MetaMask et al. prefer EIP-1559 fields when present.
- `prefer_legacy_tx` opt-out parameter on each prepare tool flips
  back to the type-0 builder.
- `Client.SuggestGasTipCap(ctx)` added to the EVM client interface
  (base, resilient, and tracing wrappers).
- New golden fixture `unsigned_transaction_eip1559.golden.json`;
  testnet integration round-trips for both type-2 and type-0
  signed-and-broadcast paths.

#### Origin-header validation (Phase 8.5)

- `internal/mcp/origin.go` -- `OriginAllowlist`, `originGuard`
  middleware. DNS-rebinding defense per the MCP specification.
  Requests with an `Origin` header must match the allowlist or get
  403; requests without an `Origin` header (server-to-server, CLI,
  curl) pass through unchanged.
- Origin guard installed at the outermost middleware position
  (before auth, body limit, rate limiter) so rejection
  short-circuits before any expensive work.
- Default allowlist covers both `http://` and `https://` for
  `localhost`, `127.0.0.1`, and `[::1]`. Loopback hosts accept any
  port; non-loopback entries require exact-match including port to
  defeat patterns like `http://localhost.attacker.tld`.
- `NVNM_ALLOWED_ORIGINS` env var (comma-separated) overrides the
  default. Startup log line surfaces the resolved allowlist.

#### Foundation types (Phase 8.1)

- `internal/mcp/types.go` -- shared `NextAction` type embedded in
  tool responses.
- `internal/mcp/runtime.go` -- `RuntimeInfo` + `RuntimeInfoFromConfig`
  bundle (chain env, anchor address, explorer/docs/bridge URLs)
  consumed by the onboarding tools.
- `internal/config/environment.go` -- `ChainEnvironment` enum
  (`testnet`/`mainnet`), `TokenNaming`, `NamingFor(env)`, and
  `InferEnvironmentFromChainID`.

#### Pre-red-team security hardening

- Pre-auth IP failure-rate limiter
  (`internal/mcp/failrate.go`). Outermost middleware after the
  origin check; `AuthMiddleware` calls `Penalize` on every 401, so
  credential stuffing now hits a 429 instead of unlimited attempts.
  Trust-X-Forwarded-For is opt-in via `NVNM_TRUST_PROXY_HEADERS`.
- Per-client rate-limiter map is bounded via LRU eviction and a TTL
  janitor; same pattern applied to the new IP failure limiter.
- API-key store writes are atomic (`tmp + fsync + rename`); the
  previous file remains intact if any step fails.
- Admin server hashes both sides of the bearer compare with SHA-256
  before `subtle.ConstantTimeCompare`, so the length-mismatch
  shortcut cannot probe the admin key's length. All bearer failures
  now return 401 per RFC 7235 (previously 403).
- Approval prompt decodes the recovered signer address and the
  first 4 bytes of calldata (method selector), shows wei with
  thousand separators and a 6-decimal ETH approximation, and renders
  the chain ID with a human label ("testnet"/"mainnet").
- All five write-tool audit lines emit a structured `slog.Group`
  with stable `tool` / `phase` / `client_id` keys so SIEM rules
  don't string-match on the message body.
- `parsehex` seed corpus added for fuzz testing.

#### Documentation

- `docs/DESIGN.md` § 8 Deployment Topology gains a "Multi-chain
  (testnet + mainnet)" subsection: two instances, one per chain, NOT
  per-session selection within a single instance. Records the six
  reasons (blast-radius isolation, audit-trail clarity, per-chain
  RBAC, per-tier ops, existing startup-env config model, small
  agent-UX cost) plus a "revisit triggers" list.
- `docs/SECURITY_AUDIT.md` gains the "Update 2026-05-12: Fresh
  pre-red-team review and remediation" and "Update 2026-05-13:
  Phase 8.6 and 8.7 (hashed-at-rest, constant-time auth)"
  sections covering the pre-red-team remediation log and the
  8.6/8.7 storage + validator design.
- `docs/SECURITY_CONSUMER_GUIDANCE.md` (new) describes the two
  threats the server deliberately does NOT mitigate at its boundary
  -- indirect prompt injection via on-chain string fields and
  approval-substitution via swapped signed-tx bytes -- and what
  consuming agents should do.
- `docs/RUNBOOK.md` § 9 documents the Phase 8.6 keys-file migration
  upgrade procedure (before/during/after signals, flock multi-process
  safety, rollback via `.pre-migration` restore).
- `docs/LICENSE_EXCEPTIONS.md` (new) tracks documented license
  exceptions.
- `CLAUDE.md` (new) project-specific session context: chain-ID
  history, "Inveniam Chain != MANTRA dukong" disambiguation table,
  multi-chain deployment model, tool surface, test layout.

### Changed

#### Tool-surface internals

- **Breaking (Go API):** `NewServer` signature refactored to take
  `*config.Config` instead of individual scalars (`evmClient,`
  `anchorClient, enableWrite, writeApproval, chainEnvironment,`
  `middleware, logger` -> `evmClient, anchorClient, cfg, middleware,`
  `logger`). The onboarding tools need `ChainID`, `AnchorAddress`,
  `ExplorerURL`, `DocsURL`, and `BridgeURL` from cfg; callers
  outside `cmd/inveniam-mcp-server/main.go` must update.

#### EVM client

- **Replaced go-ethereum with `github.com/defiweb/go-eth` v0.7.0
  (MIT).** Removes a GPL-3.0 / LGPL-3.0 dependency under the
  project's proprietary commercial license policy and shrinks the
  dep surface significantly. A build-tagged differential test
  imported both libraries and asserted byte-for-byte ABI calldata
  equality across 13 cases (addRegistry / addRecord / grantRole)
  before the go-ethereum import was removed.
- Surface changes: `common.Address`/`Hash` -> defitypes equivalents
  (new `internal/evm/addrhex.go` preserves EIP-55 output);
  `types.Transaction` -> `defitypes.Transaction` fluent builder +
  `defiwallet.PrivateKey.SignTransaction` +
  `deficrypto.ECRecoverer.RecoverTransaction`; `ethclient.Client`
  -> `rpc.Client` + `transport.NewHTTP`; `accounts/abi.ABI` ->
  `defiabi.Contract` with `abi:"..."` field tags;
  `ethereum.CallMsg`/`FilterQuery` -> `defitypes.Call` /
  `defitypes.FilterLogsQuery`.
- Vendored (~32 MB under `vendor/`); CI uses `-mod=vendor`.
  pre-commit excludes `vendor/` from Go fmt/vet/imports/lint hooks.
- License allowlist tightened to permissive-only (`MIT`, `BSD-2`,
  `BSD-3`, `ISC`, `Apache-2.0`, `MPL-2.0`, etc.). GPL-3.0 and
  LGPL-3.0 removed.

#### Resilient client

- Recognizes the Cosmos-EVM `eth_gasPrice` -> "failed to get receipts
  from comet block" race as transient and retries it. Matched via a
  named constant so a future upstream wording change is caught by a
  unit test rather than by flaky CI.
- Integration test helpers now wire `evm.NewResilientClient` over
  the bare `evm.NewClient` (production parity); receipt-poll budget
  bumped from 30s to 60s to cover observed worst-case latency.

#### K8s manifests

- New `deploy/k8s/secret.yaml.example` demonstrates the Secret
  pattern: one Secret for `INVENIAM_EVM_RPC_URL` / `MCP_API_KEY` /
  `ADMIN_API_KEY` / FusionAuth IDs (`envFrom secretRef`), a second
  Secret for the `MCP_API_KEYS_FILE` JSON payload (mounted as a
  read-only volume, `defaultMode=256`). The ConfigMap stops carrying
  secret-shaped fields.
- `deployment.yaml` pulls both `configMapRef` and `secretRef`;
  optional flags let FusionAuth-only deploys skip the keys Secret.
- `networkpolicy.yaml` documents why `:8081` is intentionally NOT in
  the ingress list (admin server binds to loopback by default;
  operators who flip it must add a narrow podSelector + namespace-
  Selector rule).
- `configmap.yaml`: chain ID corrected from `58887` to `787111`
  (current Inveniam testnet); sensitive fields removed;
  `NVNM_ALLOWED_ORIGINS` and `NVNM_TRUST_PROXY_HEADERS` surfaced as
  commented examples.
- `.gitignore` excludes `deploy/k8s/secret.yaml`.

#### Build / toolchain

- Go toolchain bumped to 1.26.3 (govulncheck). `GOTOOLCHAIN` pinned
  in the Dockerfile build stage to match `go.mod` -- reproducible
  builds.
- `golang.org/x/sys` promoted from indirect to direct (used for
  `unix.Flock` in the keys-file writer).

### Security

#### API-key hashing migration (Phase 8.6, IRREVERSIBLE)

- **Storage migrated from raw bearer tokens to sha256 at rest.**
  `KeyEntry` gains `KeyHash` (sha256 hex) and `KeyPrefix`; raw `Key`
  retained as a load-only legacy field with `omitempty`, cleared
  after migration. The pre-8.6 `SECURITY_AUDIT.md` claimed "hashed
  at rest" but the code did not match; this release makes the
  claim accurate.
- `NewKeyEntry(id, rawKey, writeApproval, roles)` is the sole
  production constructor (hashes once, captures prefix, never
  retains raw key). Direct `KeyEntry` literals with `Key:` set are
  confined to migration helpers and the migration regression test.
- `KeyStore.byHash` map replaces `byKey`. `Lookup(rawKey)` hashes
  before probe.
- `SaveKeysFile` adds `flock(LOCK_EX|LOCK_NB)` on top of the atomic
  `tmp + fsync + rename`. `LoadKeysFile` falls back to `<path>.tmp`
  on parse failure for interrupted-write recovery.
- **`NewManagedKeyStore` writes a one-shot `<path>.pre-migration`
  backup BEFORE any mutation** (never overwritten on subsequent
  migrations), normalizes in-memory entries, opportunistically
  re-saves (INFO on success, WARN-and-continue on save failure).
  See `docs/RUNBOOK.md` § 9 for the operator upgrade procedure and
  rollback path.
- `internal/auth.HashKey(rawKey)` shared between storage migration
  and validator compare so both sides cannot drift.

#### Constant-time validator on hash bytes (Phase 8.7)

- `Validate` hashes the input, looks up by hash, then verifies with
  `subtle.ConstantTimeCompare` on fixed-length sha256 hex digests.
  The previous compare against raw `entry.Key` was a placebo (the
  map probe used the same raw bytes); the new compare is genuine
  defense-in-depth.
- **Miss path burns a placeholder `ConstantTimeCompare` to flatten
  hit/miss timing.**
- `KeyResult.Key` removed; `KeyResult.KeyHash` added. Raw key never
  exposed across the package boundary.

#### Other security changes

- **Breaking:** HTTP transport fails closed when no auth validator
  can be built. Previously logged WARN and ran unauthenticated; now
  returns `config.ErrHTTPAuthRequired` and refuses to start.
- **Breaking:** Admin REST API now binds to `127.0.0.1:8081` by
  default. The admin key is the master key; cluster-wide exposure
  was a privilege-escalation foot-gun. Operators who need
  cross-pod access must flip the bind explicitly AND add a narrow
  NetworkPolicy rule.
- **Breaking:** `OTLP_INSECURE` default flipped. Operators
  exporting OTLP over plaintext must now opt in explicitly. See
  `docs/SECURITY_AUDIT.md` "Update 2026-05-12: Fresh pre-red-team
  review and remediation".
- **Breaking:** `NVNM_CHAIN_ENVIRONMENT` is required when the
  configured chain ID is not one of the recognized testnet/mainnet
  IDs. Private forks must set it explicitly; recognized IDs still
  infer the environment.

### Fixed

- Approval prompt previously rendered an opaque hex chain ID; now
  threads a human label ("testnet"/"mainnet") through `NewServer`.
- Telemetry middleware comment corrected: errors ARE recorded in
  OpenTelemetry span events; only the response to the client is
  sanitized via `apperrors.SafeForClient`.
- Pre-existing `govet` shadow declarations of the package-level
  `ctx` in several test files (`approval_test.go`,
  `ratelimit_test.go`, `rbac_test.go`) renamed to `tCtx` / `authCtx`.
- `gosec` G115 on the `int(f.Fd())` syscall cast in
  `internal/mcp/keys.go` -- suppressed for the CI lint version
  (golangci-lint v2.11.4) while local v2.12 does not flag it.
  Documented divergence; matches the prior pattern.

### Removed

- `github.com/ethereum/go-ethereum` and all its transitive
  dependencies. See the **Changed** section above for the
  defiweb/go-eth swap.
- `KeyResult.Key` (raw bearer token) -- replaced by
  `KeyResult.KeyHash`.
- Raw-key fallback in `summarize()` -- `KeyPrefix` is read directly.

---

## [1.0.0-rc.1] -- 2026-04-28

First release candidate. Phases 0-7 complete; full pre-red-team security audit
performed and all High/Critical findings remediated.

### Added

#### MCP tool surface (16 tools)

- **EVM reads (8):** `evm_get_chain_id`, `evm_get_block`, `evm_get_transaction`,
  `evm_get_transaction_receipt`, `evm_get_balance`, `evm_get_code`,
  `evm_get_logs`, `evm_call_contract`
- **Anchor reads (4):** `anchor_info`, `anchor_get_registry`,
  `anchor_get_registries`, `anchor_get_records`
- **Anchor writes (3):** `anchor_prepare_add_registry`,
  `anchor_prepare_add_record`, `anchor_prepare_grant_role`
- **Broadcast (1):** `evm_send_raw_transaction`

All tool inputs validated at the MCP boundary. All outputs normalized into
typed JSON with `snake_case` field names.

#### Write architecture (prepare-sign-submit)

- Server constructs complete unsigned transactions but **never holds private
  keys**.
- Each `anchor_prepare_*` tool returns both:
  - `raw_tx` (RLP-encoded) for local/headless signers (HSM, Vault, CLI)
  - `wallet_tx_request` (EIP-1193 hex-quantity payload) for MetaMask /
    browser wallets
- Human-in-the-loop write approval via MCP elicitation, configurable
  per-client (`required` or `auto`) and globally (`WRITE_APPROVAL_DEFAULT`).
- See `docs/METAMASK_GUIDE.md` for the browser-wallet walkthrough.

#### Authentication and authorization

- **Two auth providers,** selected by `AUTH_PROVIDER`:
  - `apikey` (default) -- self-managed Bearer keys with per-client identity,
    backed by a JSON key store with hot-reload.
  - `fusionauth` -- OAuth/JWT validation via JWKS; `automation` role maps
    to auto-approval.
- **Per-tool RBAC.** Roles (`reader` / `writer` / `admin` / `automation`)
  gate every tool handler. Backward compatible: when no roles are present,
  no enforcement.
- **Per-client rate limiting.** Token-bucket via `MCP_RATE_LIMIT` (default
  60 req/s) and `MCP_RATE_BURST` (default 10). Returns HTTP `429` when
  exceeded.
- **Admin REST API** on a separate port (`:8081`, requires `ADMIN_API_KEY`)
  for runtime key CRUD without server restarts. Constant-time token
  comparison, audit-logged mutations, raw key shown once on creation.

#### Resilience and operations

- Retry with exponential backoff for transient RPC errors (`RPC_MAX_RETRIES`,
  `RPC_INITIAL_BACKOFF`, `RPC_MAX_BACKOFF`). `eth_sendRawTransaction`
  excluded for idempotency.
- Token-bucket rate limit on upstream RPC (`RPC_RATE_LIMIT`,
  `RPC_RATE_BURST`).
- Circuit breaker on upstream RPC (`CIRCUIT_BREAKER_THRESHOLD`,
  `CIRCUIT_BREAKER_TIMEOUT`).
- Per-tool request timeouts via context.
- Graceful shutdown on `SIGINT` / `SIGTERM` with telemetry flush.

#### Observability

- OpenTelemetry traces and metrics on every MCP tool call and upstream
  RPC call.
- Configurable trace sampling (`OTEL_TRACE_SAMPLE_RATIO`) using
  `ParentBased(TraceIDRatioBased(...))`.
- Prometheus `/metrics` endpoint on the dedicated metrics port.
- Health check endpoints: `/healthz` (liveness), `/readyz` (readiness with
  EVM RPC + ABI checks).
- Structured `slog` logging with redaction (addresses, URLs, tx data,
  private keys).
- Per-client identity (`client_id`) on every span and audit log entry.

#### Deployment artifacts

- Dockerfile with digest-pinned base images (`golang:1.26.2-alpine` and
  `gcr.io/distroless/static-debian12`), `ARG TARGETARCH` for cross-platform
  builds, runs as UID 65532 nonroot, read-only filesystem, all caps dropped.
- Kubernetes manifests in `deploy/k8s/`: Namespace, Deployment, Service,
  ServiceMonitor, HPA, ConfigMap, NetworkPolicy, Kustomization.
- Helm chart in `deploy/helm/inveniam-mcp-server/` with security context
  parity.
- Grafana dashboard JSON (`deploy/grafana/dashboard.json`).
- Prometheus alerting rules (`deploy/prometheus/alerts.yaml`) with
  `runbook_url` annotations pointing to `docs/RUNBOOK.md`.

#### Security and supply chain

- **Pre-red-team security audit** performed (`docs/SECURITY_AUDIT.md`):
  18 findings; 17 remediated (all High/Critical), 1 backlog item (CORS,
  Low priority).
- `gosec` and 17+ `golangci-lint` linters in CI.
- `govulncheck` runs in CI; no known vulnerabilities.
- `go-licenses` check on every push/PR with explicit allowed-licenses list.
- SBOM (CycloneDX JSON) generated by `anchore/sbom-action` on every push to
  `main`.
- Cosign keyless signing of compiled binary on every push to `main` via
  Sigstore OIDC.
- `detect-secrets` pre-commit hook with project baseline.
- Dependabot configured for `gomod`, `docker`, and `github-actions`.

#### Testing

- 271 automated tests across 30 test files in 8 packages.
- Layers: unit tests with mocks, golden tests for response-shape stability,
  integration tests against the live Inveniam testnet
  (`//go:build integration`), MCP HTTP end-to-end tests through the
  official MCP SDK, k6 load tests, Docker smoke test.
- Standard library `testing` only -- no third-party test frameworks.
- E2E coverage of approval flows (auto / required / declined / canceled /
  no-elicitation), API key auth, FusionAuth JWT validation, per-client
  approval overrides, admin API, RBAC enforcement, rate limiting.

#### Documentation

- `README.md` -- overview, configuration, tool catalog, deployment.
- `docs/DESIGN.md` -- architecture, package responsibilities, write flow,
  observability, security.
- `docs/IMPLEMENTATION_PLAN.md` -- phased plan with completion status.
- `docs/SECURITY_AUDIT.md` -- threat model and remediation log.
- `docs/RUNBOOK.md` -- operational runbook with alert response procedures.
- `docs/TOOL_REFERENCE.md` -- complete schema reference for all 16 tools.
- `docs/METAMASK_GUIDE.md` -- browser-wallet quick start.
- `docs/TESTING.md` -- testing strategy and latest results.
- `docs/OVERVIEW.md` -- capabilities overview.
- `docs/standards/CODING_STANDARDS.md` -- contributor coding standards.
- `.cursor/rules/` -- IDE rules for AI-assisted development.

### Tech stack

- Go 1.26.2 (`CGO_ENABLED=0`)
- MCP Go SDK v1.5.0 (`github.com/modelcontextprotocol/go-sdk`)
- go-ethereum v1.17.2 (`github.com/ethereum/go-ethereum`)
- OpenTelemetry SDK v1.43.0
- Resilience: `cenkalti/backoff/v5`, `sony/gobreaker/v2`,
  `golang.org/x/time/rate`
- Auth: `MicahParks/keyfunc/v3`, `golang-jwt/jwt/v5`

### Target chain

- NVNM Chain (Inveniam L2), Chain ID `58887` (`0xe607`)
- MANTRA-secured consumer chain via Interchain Security
- Native currency: mUSD
- Anchor precompile: `0x0000000000000000000000000000000000000A00`

### Known limitations

- Multi-arch Docker image is **not** published to any registry yet
  (Dockerfile is buildx-ready; needs registry decision -- see
  `docs/IMPLEMENTATION_PLAN.md` backlog).
- CORS middleware not implemented (Low priority; only relevant for
  browser-based MCP clients without a reverse proxy in front).
- k6 load test script does not currently send `Authorization` headers; the
  server must be run with no keys configured for load testing, or the
  script must be extended.
- Self-serve API key request workflow is on the backlog (Medium priority).

[Unreleased]: https://github.com/NVNM-Chain/nvnm-mcp-server/compare/v1.0.0-rc10...HEAD
[1.0.0-rc10]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc10
[1.0.0-rc9]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc9
[1.0.0-rc8]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc8
[1.0.0-rc7]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc7
[1.0.0-rc6]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc6
[1.0.0-rc.5]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc5
[1.0.0-rc.3]: https://github.com/NVNM-Chain/nvnm-mcp-server/releases/tag/v1.0.0-rc.3
[1.0.0-rc.2]: https://github.com/inveniamcapital/NVNM_MCP_Server/releases/tag/v1.0.0-rc.2
[1.0.0-rc.1]: https://github.com/inveniamcapital/NVNM_MCP_Server/releases/tag/v1.0.0-rc.1
