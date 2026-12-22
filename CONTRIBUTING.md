# Contributing

Thanks for taking a look at **zVPN**, a decentralized WireGuard VPN paid with shielded ZKAS (starting with ZKAS). This is a **v0.1 draft specification**, written to be reviewed in the open. The author, B3RNT1 (`@B3RNT1`), is not a developer, so expert review from network, Rust and cryptography developers matters a lot here.

## How to help

- **Open a GitHub Issue** to:
  - critique assumptions in [SPEC.md](SPEC.md),
  - flag security, privacy or cryptographic flaws,
  - point out mistakes, unclear wording, or missing constraints,
  - propose protocol or architecture improvements,
  - answer any item in [§10 Open Questions for Reviewers](SPEC.md#10-open-questions-for-reviewers) in [SPEC.md](SPEC.md).
- **Open a Pull Request** to suggest concrete edits to the specification.

Please keep discussion technical and specific. Citing sources (protocol specs, papers, library docs) is very helpful.

## Ground rules

- **No real funds.** Nothing here is ready for mainnet use. Please don't test with real keys or funds; use testnet setups if you experiment.
- **No secrets.** Never post private keys, seeds, viewing keys, WireGuard private keys, or credentials in issues or pull requests.
- **Stay handle-only.** Please refer to yourself and others by handle, and don't post anyone's personal information.
- **Be honest about limits.** Proposals should state what they protect against and what they don't. Please don't add benchmarks or performance claims that haven't been measured and can be reproduced.
- **Keep ZKAS unchanged.** The design goal is a separate off-chain service layer with zero ZKAS consensus changes.

## License of contributions

Unless you state otherwise, any contribution you intentionally submit for inclusion in this repository shall be dual-licensed under MIT OR Apache-2.0, without any additional terms or conditions.
