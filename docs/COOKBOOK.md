# Cookbook: DevKit or `stellar-cli`?

`stellar-cli` is the official toolchain: it builds, deploys, installs, and
invokes contracts, and manages keys. DevKit does none of that. It is for the
other half of the work — looking at data, and making that look reproducible.

Rule of thumb: **if the answer changes something on chain, use
`stellar-cli`. If the answer is a file you want to read, diff, or attach to
a review, DevKit is usually shorter.**

| Task | Use | Why |
| ---- | --- | ---- |
| Build, deploy, install, invoke a contract | `stellar contract …` | Only `stellar-cli` can sign and submit. |
| Manage identities and keys | `stellar keys …` | DevKit never holds a secret key. |
| Decode an `ScVal`, `TransactionEnvelope`, or `ContractEvent` you already have | `stellar-foundry scval` / `envelope` / `event` | Offline, exact decimal strings for i128/u64, stable JSON you can diff. |
| Identify an address or key prefix | `stellar-foundry strkey` | Says *what* it is before you paste it into a command. |
| Inspect a WASM you built or downloaded | `stellar-foundry inspect-wasm` | Never executes the module; reports sections, imports, spec entries as JSON. |
| Get a machine-readable structural report for CI | `stellar-foundry analyze-wasm --format sarif` | Uploadable to GitHub code scanning. `stellar contract inspect` prints tables for humans. |
| Check that an RPC URL respects your security policy | `stellar-foundry endpoint <url>` | Rejects credentials in the URL, non-public hosts, and plain `http` outside loopback, before any request. |
| Check whether an RPC endpoint is alive | `stellar-foundry rpc-health <url>` | One typed JSON result instead of a raw JSON-RPC body. |
| Reproduce a bug report without a node | DevKit fixtures + `--format json` | The decode and inspect paths are offline and deterministic. |

## Examples

### Decode before you deploy

```bash
stellar contract build
stellar-foundry inspect-wasm target/wasm32v1-none/release/my_contract.wasm
```

If `has_contract_spec` is `false`, the artifact has no `contractspecv0`
section, so tooling that reads typed interfaces will show nothing. That is
worth catching before a deploy, not after.

### Turn a failing test into a fixture

Capture the value once:

```bash
stellar contract invoke --id CDLZ… -- get_balance --account GDQP… | tee balance.txt
stellar-foundry scval --format json "$(cat balance.txt)" > tests/fixtures/balance.json
```

From then on the test reads `tests/fixtures/balance.json` and never touches
the network.

### Gate a pipeline on artifact shape

```bash
stellar-foundry analyze-wasm --format sarif target/wasm32v1-none/release/my_contract.wasm \
  > artifact.sarif
```

Upload `artifact.sarif` with `github/codeql-action/upload-sarif`. Exit code is
`0` for a completed analysis — the SARIF is data, not a gate; check the rules
you care about in the workflow if you want one.

### Validate an operator-supplied endpoint

```bash
stellar-foundry endpoint https://rpc.example.com
```

Refuses URLs with embedded credentials, non-public address literals, and
plain `http` on non-loopback hosts. Same rule the HTTP transport applies, so
a URL that passes here is a URL DevKit will actually call.

## What DevKit deliberately does not do

- Build or deploy contracts, hold keys, or sign anything.
- Replace `stellar-cli`'s contract-inspect tables for a human reading a
  terminal — those are fine as they are.
- Talk to the network implicitly. Only `rpc-health` opens a socket, and only
  to the endpoint you pass.
