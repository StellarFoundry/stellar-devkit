---
layout: default
title: StellarFoundry DevKit
---

# StellarFoundry DevKit

Developer infrastructure for the Stellar and Soroban ecosystem: decode XDR
and SCVal, inspect WASM artifacts, validate RPC endpoints, and keep captured
fixtures reproducible — one binary, no network unless you ask for it.

DevKit is a workflow layer over official tooling. It does not reimplement
XDR, strkey, or the Stellar RPC; it makes the day-to-day inspection work
scriptable and its output stable enough to diff.

## What works today

`0.1.0` is an early release. Everything listed below is implemented,
tested, and documented; nothing else is claimed.

| Area | Commands |
| ---- | -------- |
| Decode | `scval`, `envelope`, `event` |
| Identify | `strkey` |
| Inspect | `inspect-wasm`, `analyze-wasm` (terminal, JSON, SARIF 2.1.0) |
| Validate | `endpoint` (SSRF policy), `rpc-health` |
| Operate | `doctor`, `version` |

The decode and inspection paths run fully offline. `rpc-health` is the only
command that makes a network call, and only against the endpoint you pass.

## Install

Prebuilt Linux, macOS, and Windows binaries are attached to each
[release](https://github.com/StellarFoundry/stellar-devkit/releases).

From source, with Rust 1.91 or newer:

```bash
cargo install --path crates/devkit-cli
```

The crate names are reserved for publication; `cargo install devkit-cli`
works once the crate is published on crates.io.

## Quickstart

```text
$ stellar-foundry scval --format json AAAAAwAAACo=
{"kind":"scval","value":{"u32":42}}

$ stellar-foundry strkey GDQP2KPQGKIHYJGXNUIYOMHARUARCA7DJT5FO2FFOOKY3B2WSQHG4W37
{
  "kind": "account",
  "value": "GDQP2KPQGKIHYJGXNUIYOMHARUARCA7DJT5FO2FFOOKY3B2WSQHG4W37"
}

$ stellar-foundry doctor
{ "capabilities": [ ... ], "network_access": "explicit only (rpc-health command)" }
```

Run the full reproducible tour, including a real testnet transaction and a
SARIF report:

```bash
bash demo/run-demo.sh          # or: pwsh demo/run-demo.ps1
```

See [DEMO.md](DEMO.md) for the recorded output and
[COOKBOOK.md](COOKBOOK.md) for when DevKit is the right tool and when
`stellar-cli` is.

## Documentation

- [Getting started](GETTING_STARTED.md)
- [CLI reference](CLI.md)
- [Demo transcript](DEMO.md)
- [Cookbook: DevKit or stellar-cli?](COOKBOOK.md)
- [Configuration](CONFIGURATION.md)
- [Architecture](ARCHITECTURE.md)
- [Network security](NETWORK_SECURITY.md)
- [Testing](TESTING.md)
- [Project status](PROJECT_STATUS.md)
- [Why DevKit](WHY_DEVKIT.md)

## Status

Early, `0.1.0`. The implementation described here is merged on `main`, CI
runs format, clippy, MSRV, and tests on Linux, macOS, and Windows, and a
RustSec audit runs on every lockfile change and weekly. See
[PROJECT_STATUS.md](PROJECT_STATUS.md) for exactly what works today.

## License

Apache-2.0. See [LICENSE](https://github.com/StellarFoundry/stellar-devkit/blob/main/LICENSE).
