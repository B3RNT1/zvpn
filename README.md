# zVPN — Working Draft Specification (v0.1)

![zVPN](assets/zvpn-banner.jpg)

> [!IMPORTANT]
> **Status & Transparency**
>
> - This repository holds a **v0.1 working specification / architecture draft for open review**.
> - It is **not production code**. There is no working client, no relay daemon, no audited binary, and no security review yet.
> - **Do not use this, or any early build based on it, with mainnet funds.**
> - Drafted by **B3RNT1** (`@B3RNT1` on GitHub). B3RNT1 is **not a developer**. He used AI tooling to help organize the architecture and specification so that real Rust, network and cryptography developers can **critique, refine, or build it in the open**.
> - This draft makes **no performance, benchmark, or audit claims**. Any numbers in it (pass lengths, for example) are illustrative placeholders for discussion.
> - Corrections, criticism and alternative designs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## What this is

A design proposal for **zVPN**, a decentralized WireGuard VPN paid with shielded ZKAS (starting with ZKAS). Independent relay operators run WireGuard tunnels, and users pay them directly in shielded ZKAS.

- **Zero consensus changes to ZKAS.** Payments use ordinary shielded ZKAS transactions. The VPN is a separate off-chain service layer.
- **Zero KYC and no accounts.** Access is bought as short-lived prepaid passes.
- **No separate VPN token.** Users pay in ZKAS itself.
- **Designed to integrate into ZKAS wallets**, while Phase 1 works with the official WireGuard apps that already exist on every major platform.

The full design, including how it compares to Nym and to centralized no-KYC VPNs such as Mullvad, and how the client-side apps and wallet integration would work, is in **[SPEC.md](SPEC.md)**.

## Core principles

| Principle | Commitment |
|---|---|
| ZKAS layer | Off-chain service layer only; no consensus or protocol changes |
| Payments | Shielded ZKAS only (ZKAS is Orchard-only and has no transparent pool) |
| Identity | No accounts, no email, no KYC |
| Token | No new VPN token |
| Tunnel | Standard WireGuard, so existing official clients work from day one |
| Risk bounding | Short-lived prepaid passes, so a dishonest relay can only waste one small pass |
| Honesty | Clear limits: a single-hop or 2-hop VPN is not a mixnet and is not anonymous against a global passive adversary |

## Repository map

| File | Purpose |
|---|---|
| [README.md](README.md) | This overview |
| [SPEC.md](SPEC.md) | Architecture specification (v0.1): problem and goals, positioning vs. Nym and Mullvad, architecture, shielded payment and metering model, client apps and wallet integration, relay node design, privacy threat model, post-quantum notes, roadmap, open questions, references |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to review, critique, or propose changes |
| [LICENSE-MIT](LICENSE-MIT) | MIT license |
| [LICENSE-APACHE](LICENSE-APACHE) | Apache License 2.0 |

## Licensing

This repository is dual-licensed under **MIT OR Apache-2.0**, at your option. It contains specification text only; there is no code yet.

## Related project

[B3RNT1/private-p2p-swap](https://github.com/B3RNT1/private-p2p-swap) is a separate v0.1 draft spec for a non-custodial P2P swap app. In a later phase, ZKAS-paid relays could optionally serve as a private transport for P2P apps like it.
