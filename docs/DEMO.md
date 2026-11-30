# Demo transcript

Recorded on 2026-11-30 with `stellar-foundry 0.1.0` built from `main`
(`63f6546`), on Windows, using the captured fixtures in `demo/fixtures/`.
Every block below is copied from a real run; nothing is illustrative.

Reproduce it yourself:

```bash
bash demo/run-demo.sh
```

```powershell
pwsh demo/run-demo.ps1
```

Add `SKIP_NETWORK=1` (`$env:SKIP_NETWORK = "1"` on Windows) to stay offline.

## 1. Tool identity

```text
$ stellar-foundry version
stellar-foundry 0.1.0
```

## 2. Decode an SCVal from a testnet event

Input: `demo/fixtures/testnet-scval.xdr` — the value from a `getEvents`
response for contract `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC`
(tx `1c3d38c1…b4538`, ledger 5434564).

```text
$ stellar-foundry scval --format json AAAA…(the fixture value)
{"kind":"scval","value":{"i128":"100"}}
```

The i128 stays an exact decimal string — no float rounding.

## 3. Decode a testnet payment envelope

Input: `demo/fixtures/testnet-envelope.xdr` — ledger 5434653, tx
`ff4ec67e…c9d97`.

```text
$ stellar-foundry envelope --format json <fixture>
{"kind":"transaction_envelope","value":{"tx":{"signatures":[{"hint":"d16fed60","signature":"14007ffc…b906"}],"tx":{"cond":"none","ext":"v0","fee":100,"memo":{"hash":"4b024ca2…2b5a"},"operations":[{"body":{"payment":{"amount":"1","asset":"native","destination":"GD64X2WOT23F3INTH3IXP4B4YGEPGPW6ZGXWQSGTFNQPUCGRN7WWAKQS"}},"source_account":null}],"seq_num":"1105039250759076","source_account":"GD64X2WOT23F3INTH3IXP4B4YGEPGPW6ZGXWQSGTFNQPUCGRN7WWAKQS"}}}}
```

Sequence numbers and amounts are strings for the same reason as above.

## 4. Inspect a WASM module

Input: `demo/fixtures/minimal.wasm` — an 8-byte module (`\0asm` + version 1).

```text
$ stellar-foundry inspect-wasm demo/fixtures/minimal.wasm
{
  "contract_spec_bytes": 0,
  "contract_spec_entries": [],
  "custom_sections": [],
  "exports": [],
  "has_contract_spec": false,
  "imports": [],
  "wasm_bytes": 8
}
```

## 5. Structural analysis as SARIF

```text
$ stellar-foundry analyze-wasm --format sarif demo/fixtures/minimal.wasm
{"$schema":"https://json.schemastore.org/sarif-2.1.0.json","runs":[{"results":[{"level":"warning","locations":[{"physicalLocation":{"artifactLocation":{"uri":"demo/fixtures/minimal.wasm"}}}],"message":{"text":"No contractspecv0 custom section was found; callers may not be able to inspect typed contract interfaces from this artifact."},"properties":{"evidence":"custom_sections=","title":"Soroban contract specification is absent"},"ruleId":"DEVKIT-WASM-001"}], …}],"version":"2.1.0"}
```

The rules are structural observations about the artifact, not vulnerability
findings: `DEVKIT-WASM-001` (missing contract spec), `DEVKIT-WASM-002`
(non-standard import), `DEVKIT-WASM-003` (large artifact). The report can be
uploaded to GitHub code scanning as-is.

## 6. RPC health (the only networked step)

```text
$ stellar-foundry rpc-health https://soroban-testnet.stellar.org
{
  "latestLedger": 6004004,
  "ledgerRetentionWindow": 120960,
  "oldestLedger": 5883045,
  "status": "healthy"
}
```

Skipped when `SKIP_NETWORK=1`. Ledger numbers move; treat them as a
snapshot of when the transcript was recorded.

## Fixture provenance

| File | Source |
| ---- | ------ |
| `testnet-envelope.xdr` | Soroban testnet ledger 5434653, tx `ff4ec67e7123f35ba33a899195b035691f4fdc4a52a740a66b9710c0ddac9d97`, captured 2026-10-28 |
| `testnet-scval.xdr` | `getEvents` value, contract `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC`, tx `1c3d38c13a4508499bc8926a1012fb46f7bdd05e79b2b6e32c76b254ae3b4538`, ledger 5434564, i128 `100` |
| `minimal.wasm` | Minimal valid 8-byte WASM module (`\0asm` + version 1) |

These are captured inputs, not live calls. Re-capture them if the testnet
history window no longer contains those ledgers.
