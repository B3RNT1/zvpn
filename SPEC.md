# zVPN — Architecture Specification (v0.1)

**zVPN** is a decentralized WireGuard VPN paid with shielded ZKAS (starting with ZKAS).

> **Status: v0.1 working specification / architecture draft for open review.**
> This is not production code. There is no working client, relay daemon, audited binary, or security review yet. **Do not use this, or any early build based on it, with mainnet funds.**
>
> Drafted by B3RNT1 (`@B3RNT1` on GitHub). B3RNT1 is not a developer. He used AI tooling to help organize this architecture and specification so that real Rust, network and cryptography developers can critique, refine, or build it in the open.
>
> This draft contains no benchmarks, performance figures, or audit claims. Durations and sizes used as examples are placeholders for discussion.
>
> Draft date: Dec 21, 2026.

## Contents

1. [Problem and Goals](#1-problem-and-goals)
2. [Positioning vs. Existing Solutions](#2-positioning-vs-existing-solutions)
3. [Architecture Overview](#3-architecture-overview)
4. [Shielded Payment, Metering and Anti-Correlation Model](#4-shielded-payment-metering-and-anti-correlation-model)
5. [Client-Side Applications and ZKAS Wallet Integration](#5-client-side-applications-and-zkas-wallet-integration)
6. [Relay Node Operator Architecture](#6-relay-node-operator-architecture)
7. [Privacy Threat Model and Honest Limitations](#7-privacy-threat-model-and-honest-limitations)
8. [Post-Quantum Security Notes](#8-post-quantum-security-notes)
9. [Phased Roadmap](#9-phased-roadmap)
10. [Open Questions for Reviewers](#10-open-questions-for-reviewers)
11. [References](#11-references)

---

## 1. Problem and Goals

Most commercial VPNs are paid through centralized billing: a credit card, PayPal, or an account tied to an email address. Even when a provider promises "no logs", the payment itself can link a real-world identity to the service, and the user has to trust a single company with both billing data and traffic.

Crypto-paid VPNs exist, but many of them:

- require buying and holding a **separate VPN token**, adding a step and an extra asset to manage;
- rely on **mixnets** that add latency and overhead that are fine for some uses but heavy for everyday browsing, streaming, or gaming; or
- still route sign-ups through accounts or centralized payment processors.

ZKAS is a shielded-by-default chain: it is **Orchard-only**, with no transparent pool. That makes it a natural payment rail for a privacy service, if payment can be kept unlinkable from usage.

**Goals of this design:**

- **Fast everyday tunnels** using standard WireGuard.
- **Zero KYC and no accounts.**
- **Native shielded ZKAS payments**, made straight from the user's ZKAS wallet, with **no separate VPN token**.
- **Non-custodial:** keys stay on the user's device and with each relay operator.
- **A separate off-chain service layer**, with **zero changes to ZKAS consensus**.
- **Honest privacy claims**, clearly separating what a single-hop VPN, a 2-hop VPN, and a mixnet each protect against.

This is a design document. Nothing in it has been implemented or reviewed yet.

## 2. Positioning vs. Existing Solutions

This v0.1 design **does not try to out-mixnet Nym**. NymVPN offers two modes: a **Fast mode**, a decentralized **2-hop WireGuard** tunnel built for everyday speed, and an **Anonymous mode** that routes through a **5-hop mixnet** with cover traffic for metadata resistance against strong adversaries, at the cost of added latency. Access is authenticated with **zk-nym anonymous credentials**, which separate payment from usage; users can buy a subscription through fiat or crypto checkout (including `NYM`), and payments are converted to `NYM` and issued as credentials on Nym's own network (the Nyx blockchain). Nym is a mature, production network with a different scope. The narrower distinction proposed here is that zVPN would not rely on a separate token or network ecosystem, and would let ZKAS holders pay relays directly in shielded ZKAS from a ZKAS wallet.

The niche proposed here is narrower:

- **WireGuard speed** for everyday use;
- **shielded ZKAS payments** straight out of the user's ZKAS wallet, with no new token and no KYC;
- **independent relay operators** instead of one company;
- optionally, in a later phase, acting as a **private relay transport for P2P apps** such as [B3RNT1/private-p2p-swap](https://github.com/B3RNT1/private-p2p-swap).

| | Centralized no-KYC VPN (e.g. Mullvad) | NymVPN | zVPN (this draft) |
|---|---|---|---|
| Operator model | One company runs or contracts all servers | Decentralized network of node operators (mixnet plus entry/exit gateways) | Independent relay operators; no central operator |
| Payment | Cash, card, crypto, gift options; randomly generated account number, no email required | Fiat or crypto checkout (including `NYM`); payments are converted to `NYM` and issued as zk-nym anonymous credentials | Shielded ZKAS directly from a ZKAS wallet; no new token |
| Separate token / network ecosystem | No | Yes (`NYM` token and the Nyx blockchain back the credentials) | No |
| Tunnel / network type | WireGuard (and OpenVPN historically) | Fast mode: decentralized 2-hop WireGuard; Anonymous mode: 5-hop mixnet with cover traffic | WireGuard, single-hop or optional 2-hop |
| Metadata resistance | Depends on provider's no-log practices | Fast mode: split-knowledge 2-hop; Anonymous mode: designed against network-level metadata analysis | Hides client IP from destinations (and, in 2-hop mode, splits client IP and destination between two relays); **not** resistant to a global passive observer |
| Latency profile | Typically low | Fast mode: close to a mainstream VPN; Anonymous mode: higher, by design of mixing and cover traffic | Expected to be close to ordinary WireGuard; **not measured** |
| Maturity | Production service | Production network | **Draft spec only** |

Notes on fairness: Mullvad is widely regarded as one of the more privacy-respecting centralized VPNs, including accepting cash by mail. Its central trust point is the provider itself. Nothing here claims Mullvad or Nym is insecure; the comparison is about trust model, payment rail, and latency trade-offs.

## 3. Architecture Overview

The VPN data plane (WireGuard tunnels) is strictly separate from ZKAS L1, which is used only for shielded payments.

```text
  ┌───────────────────────────┐         shielded ZKAS payment          ┌──────────────────────────┐
  │ Client                    │ ─────────────────────────────────────▶ │ ZKAS L1 (Orchard-only)   │
  │  ZKAS wallet (payment)    │         (encrypted memo / voucher)     │  shielded payments only  │
  │  WireGuard app (Phase 1)  │                                        │  no transparent pool     │
  │  or embedded userspace    │                                        └────────────┬─────────────┘
  │  WireGuard (Phase 2)      │                                                     │ light-wallet sync /
  └─────────────┬─────────────┘                                                     │ viewing key
                │ WireGuard tunnel (off-chain data plane)                           ▼
                ▼                                                      ┌──────────────────────────┐
  ┌───────────────────────────┐        pass lookup / activation        │ Relay Node Daemon (Rust) │
  │ Entry relay               │ ◀───────────────────────────────────── │  WireGuard (kernel or    │
  │ (and optional exit relay  │                                        │  userspace) + payment    │
  │  in 2-hop mode)           │                                        │  watcher + in-memory     │
  └─────────────┬─────────────┘                                        │  peer table              │
                │                                                      └──────────────────────────┘
                ▼
        Internet destination

  ┌───────────────────────────────────────────────────────────────────┐
  │ Node Directory / Discovery: signed node descriptors               │
  │ (endpoint, region, pricing, public key, features), via P2P gossip │
  │ or mirrored signed lists                                          │
  └───────────────────────────────────────────────────────────────────┘
```

**Three components:**

1. **Client / ZKAS wallet integration.** Pays for a pass in shielded ZKAS and configures a WireGuard tunnel. See [§5](#5-client-side-applications-and-zkas-wallet-integration).
2. **Relay Node Daemon.** A Rust daemon that watches for shielded payments and provisions short-lived WireGuard peers. See [§6](#6-relay-node-operator-architecture).
3. **Decentralized Node Directory / Discovery.** Lets clients find relays without a central gatekeeper. See [§6](#6-relay-node-operator-architecture).

### 3.1 Modular payment adapter

To keep the tunnel layer independent of how payments work on ZKAS, payments are isolated behind a payment adapter. The sketch below is **illustrative pseudocode, not a committed API**:

```rust
// Illustrative only. Names, types and error handling are placeholders.
trait PaymentAdapter {
    /// Create a payment request for a pass (amount, expiry, blinded commitment).
    fn create_pass_request(&self, pass: PassSpec) -> Result<PaymentRequest>;

    /// Check whether a payment matching a request has been observed and confirmed.
    fn check_payment(&self, request: &PaymentRequest) -> Result<PaymentStatus>;

    /// Read any blinded token / session commitment carried in the encrypted memo.
    fn read_commitment(&self, payment: &ObservedPayment) -> Result<Option<Commitment>>;
}
```

A `ZkasShieldedAdapter` would implement this for ZKAS today. If ZKAS later changes its on-chain cryptography, for example by moving to a hash-only post-quantum scheme such as the one described in its Obsidian preprint (Dec 2026), only the adapter should need to change. See [§8](#8-post-quantum-security-notes).

## 4. Shielded Payment, Metering and Anti-Correlation Model

### 4.1 Prepaid passes, no accounts

Sessions work without accounts or KYC by using **short-lived prepaid passes**, for example:

- a **time-metered** pass (such as 1 hour or 24 hours), or
- a **bandwidth-metered** pass (such as a fixed number of GB).

The client pays for a pass with a shielded ZKAS transaction. Because a pass is small and short-lived, the economic damage if a dishonest relay drops a session or delivers poor service is **bounded to that one pass**. This deliberately avoids fragile on-chain bandwidth-proof or payment-channel schemes in v1.

Open design points: how many confirmations a relay waits for before activating a pass, and how pass prices are quoted given ZKAS price movement.

### 4.2 Anti-correlation options for open review

The main privacy risk beyond the tunnel itself is linking a **payment** to a **tunnel session**. Candidate approaches, none chosen yet:

1. **Ephemeral per-session WireGuard keypairs.** The client generates a new WireGuard keypair for each pass, so sessions are not linked by a long-lived tunnel key.
2. **Shielded encrypted memo with a blinded token or session commitment.** ZKAS shielded outputs carry encrypted memos. The client could put a blinded token or a commitment to its ephemeral public key in the memo, so the relay can activate the right pass without anyone on-chain learning who paid. This hides the payer **on-chain** (which Orchard already does for shielded payments) and avoids static accounts, but it does **not** hide the link from the relay: the relay still sees which specific payment unlocked which public key or session, and can correlate them by content and timing.
3. **Blind-signature (Chaumian) vouchers, or Privacy Pass / zk-nym-style anonymous credentials.** The relay blind-signs a voucher when it sees payment; the client later redeems the unblinded voucher to activate a tunnel. If done correctly, the relay cannot link the redemption to the payment. This is the option that would give actual **relay-side unlinkability** between a payment and the session it paid for. Blind signing also needs a **return channel** so the relay can deliver the blind signature back to the client, for example an off-chain API reached over Tor, or a return shielded transaction carrying the blind signature in its encrypted memo.
4. **Zero-log, in-memory peer tables.** Relays keep active peers only in memory and purge them on expiry, so there is no stored record linking sessions over time.

Each option has trade-offs in complexity, wallet support (for example, whether a wallet lets the user set a memo), and how well it actually prevents correlation through timing. Reviewers are asked to compare them in [§10](#10-open-questions-for-reviewers).

### 4.3 ZKAS constraints

ZKAS is **Orchard-only**: it has **no transparent pool** and no script opcodes such as `OP_CLTV`. Consequences for this design:

- Payments are shielded transactions; there is no transparent address fallback.
- There are no on-chain scripted escrows or timelocks. Refunds for unused or failed passes, if offered at all, would have to be handled off-chain by relay policy, which is itself a trust and abuse question.
- Any pass logic lives in the client and relay software, not on-chain.
- In **2-hop mode**, the client pays the entry relay and the exit relay **separately**, with two independent shielded ZKAS payments, one for each of the nested WireGuard tunnels, so neither relay sees the other's payment.

## 5. Client-Side Applications and ZKAS Wallet Integration

### 5.1 Phase 1: zero custom VPN drivers

The first phase should **not** build custom operating-system VPN drivers. Instead it relies on the **standard official WireGuard apps**, which already exist for Android, iOS, Linux, macOS and Windows.

The missing piece is payment and configuration. In Phase 1 this is a **lightweight Rust CLI** that pays a chosen relay in shielded ZKAS. A minimal **"Buy VPN Pass"** flow inside a ZKAS wallet, still exporting a config for the official app, can follow once the wallet integration surface is settled (Phase 2).

The CLI returns a standard WireGuard `.conf` file or QR code, which the user imports into the official WireGuard app. No new tunnel software is needed on the client.

### 5.2 Phase 2: embedded native client

Later, an optional userspace WireGuard implementation in Rust could be embedded directly in a cross-platform Rust app or a ZKAS wallet plugin. Cloudflare's `boringtun` is one example, but it has been largely in maintenance mode, and actively maintained forks and alternatives exist, such as Mullvad's `gotatun` (a BoringTun fork). The embedded client could offer:

- one-tap connect;
- automatic rotation between relays;
- seamless pass renewal.

Platform rules matter here: on mobile, embedded tunnels must use the platform VPN APIs, and app-store policies may affect distribution.

Rosenpass-style post-quantum pre-shared keys (see [§8.1](#81-tunnel-layer)) also belong to this phase, since both the client and the relay must run the PSK exchange. 2-hop nested tunnels and blind-signed vouchers are left to Phase 3 (see [§9](#9-phased-roadmap)).

### 5.3 Wallet integration surface

For wallet integration to stay small, the wallet would ideally only need to:

- send a shielded ZKAS payment to a relay's address with a specified encrypted memo;
- optionally show relay pricing and pass status.

Everything tunnel-specific (key generation, config files, connection state) can live outside the wallet in Phase 1. The exact integration surface is an open question for reviewers and wallet developers.

## 6. Relay Node Operator Architecture

### 6.1 Relay daemon

A lightweight Rust daemon that:

- wraps **kernel WireGuard** or a userspace WireGuard implementation (for example `boringtun` or a maintained fork such as `gotatun`);
- watches for **incoming shielded ZKAS payments** using light-wallet sync and a viewing key, so the daemon does not need spending keys online;
- verifies the pass request (memo commitment or voucher);
- **provisions ephemeral WireGuard peers in memory only**;
- enforces **pass expiry and quota**, removing peers when a pass ends;
- avoids logging user IP addresses, tunnel keys tied to payments, or browsing traffic.

Operators would still control their own host logging (for example, system or firewall logs), so "no logs" is a policy and configuration claim that should be documented, not assumed.

### 6.2 Node discovery and directory

Relays publish **signed node descriptors** containing, for example: endpoint, region, pricing per pass type, public key, and supported features (single-hop, exit, 2-hop entry, PQ PSK support).

Descriptors could be distributed by:

- **P2P gossip** between relays and clients, or
- **mirrored static, signed lists** hosted in several places.

**Honest note on Sybil and reputation:** without a central gatekeeper, anyone can list many fake relays, including relays run to observe users. Reputation systems (uptime, user reports, stake, or third-party audits) each have weaknesses and can themselves leak information. A workable, privacy-preserving discovery and reputation design is an open question.

## 7. Privacy Threat Model and Honest Limitations

| Mode / topic | What it protects | What it does not protect |
|---|---|---|
| **Single-hop** (entry = exit) | Hides the client's traffic contents from the local network and ISP; destinations see the relay's IP instead of the client's IP | The relay sees the **client IP** and the **destination IPs** (and SNI or DNS where visible). It does not see TLS contents. User identity and payment can be hidden if a blinded voucher scheme works, but timing can still correlate payment and session |
| **2-hop (entry + exit)** | Entry relay sees the client IP and the exit relay, but not the destination; exit relay sees the destination, but not the client IP. The client pays each relay separately (two independent shielded ZKAS payments), so neither relay sees the other's payment | Still vulnerable to **traffic correlation** by an observer who can watch both entry and exit (or the whole network), unlike a mixnet such as Nym's Anonymous mode. Adds latency and depends on the two relays not colluding |
| **Payment unlinkability** | Shielded ZKAS hides sender, receiver and amount on-chain | Timing of payment vs. tunnel activation, network-level observation of the payment broadcast, and relay-side logs can still correlate events |
| **Global passive adversary** | Not a design goal | A nation-state-level observer recording traffic across the network is out of scope for v1 |

### 7.1 Exit node legal and abuse reality

Running a **public exit node** carries real legal, DMCA and abuse risk for operators, because traffic to destinations appears to come from the exit node's IP. Considerations:

- **Exit policies:** filtering outbound ports or destinations to reduce abuse.
- **Residential vs. VPS operators:** home connections may expose individuals to complaints or ISP action; VPS providers have their own acceptable-use policies.
- **Entry-only relays** (which forward to an exit relay and never touch destination traffic directly) are lower risk and may attract more operators.

Legal exposure varies by jurisdiction, and this draft gives no legal advice.

### 7.2 Non-goals

- Not a replacement for Tor or Nym against nation-state or global passive adversaries in v1.
- Not a guarantee of anonymity if the user logs into identifying accounts over the tunnel.
- Not a change to the ZKAS protocol.

## 8. Post-Quantum Security Notes

### 8.1 Tunnel layer

WireGuard's handshake, `Noise_IKpsk2`, natively supports a **256-bit pre-shared key (PSK)**. A hybrid post-quantum key exchange can therefore be layered on top by deriving and rotating that PSK, for example with **Rosenpass** (which natively combines two post-quantum key exchange methods, **Classic McEliece** and **Kyber/ML-KEM**), **without modifying the WireGuard protocol** itself.

Both sides would need to run the PSK-exchange tool, so this is a later-phase feature and optional per relay.

### 8.2 Release signing and local keystore

Candidate standards and pure-Rust libraries, listed as candidates only:

- local keystore encryption: `argon2` for key derivation with `chacha20poly1305` or `aes-gcm` for authenticated encryption;
- release signing and checksums: `minisign`, including post-quantum signature options such as SLH-DSA where supported.

No versions are pinned in this draft; choices should be made and verified by implementers.

### 8.3 On-chain layer

ZKAS currently uses Orchard with Halo 2 proofs. In Dec 2026, ZKAS published an **Obsidian** preprint describing a hash-only post-quantum design. If ZKAS ever migrated its on-chain cryptography, payment formats and wallet APIs could change. If ZKAS ever adopted Obsidian's hash-only model, which replaces reusable public addresses with single-use secret codes, relays could no longer publish a static ZKAS address in their node descriptors, so payment discovery would have to change too. That is another concrete reason to keep payments behind the `PaymentAdapter` described in [§3.1](#31-modular-payment-adapter), which keeps the VPN tunnel layer insulated from such L1 changes.

## 9. Phased Roadmap

| Phase | Scope |
|---|---|
| **Phase 0** | Open spec review; align on the ZKAS wallet integration surface and payment memo/voucher approach |
| **Phase 1** | Testnet CLI plus a single-hop shielded-payment pass prototype that outputs a standard WireGuard `.conf` / QR code for the official WireGuard apps |
| **Phase 2** | ZKAS wallet integration and an embedded userspace WireGuard client (for example `boringtun` or `gotatun`), plus optional Rosenpass-style PQ PSK |
| **Phase 3** | Optional 2-hop nested tunnels, blind-signed vouchers, decentralized node discovery, and an optional transport bridge for [private-p2p-swap](https://github.com/B3RNT1/private-p2p-swap) |

Each phase should be gated on review. No phase is ready for mainnet funds until there is working code and an independent security review.

## 10. Open Questions for Reviewers

- [ ] **Blinded vouchers / unlinkable payment:** Which approach in [§4.2](#42-anti-correlation-options-for-open-review) best separates payment from tunnel activation, and can ZKAS wallets set the encrypted memo needed for it?
- [ ] **Node discovery and anti-Sybil reputation:** How should clients find relays, and how can reputation work without a central gatekeeper or new privacy leaks?
- [ ] **ZKAS wallet integration surface:** What is the smallest wallet API or plugin surface needed for a "Buy VPN Pass" flow?
- [ ] **Metered micro-pass UX vs. confirmation latency:** How many confirmations should a relay require, and how does that affect buying a short pass?
- [ ] **Exit-node abuse mitigation:** What exit policies, operator guidance, or entry-only defaults reduce legal and abuse risk?
- [ ] **Refunds without on-chain timelocks:** Should relays offer refunds for unused passes, and how, given ZKAS has no script opcodes?
- [ ] **Logging policy:** How can a relay's no-log claim be made checkable (for example, reproducible builds or independent audits)?

## 11. References

- ZKAS: <https://zkas.info>
- Nym: <https://nym.com/>
- Mullvad: <https://mullvad.net/>
- WireGuard whitepaper: <https://www.wireguard.com/papers/wireguard.pdf>
- Rosenpass: <https://rosenpass.eu/>
- `boringtun`: <https://github.com/cloudflare/boringtun>
- Private P2P Swap (related v0.1 draft): <https://github.com/B3RNT1/private-p2p-swap>
- NIST FIPS 203 (ML-KEM), FIPS 205 (SLH-DSA)
