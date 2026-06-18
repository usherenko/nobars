# Decisions — §10 Resolved + Differentiation Thesis

This is the spine. Every other doc inherits these. Each decision is stated with the reasoning, not picked silently.

---

## 0. The meme-coin reframe (overrides brief §4)

The original brief insisted **"the token must exist — not a meme."** The owner has overridden this: **$BAR0 is a meme coin.** That changes the *job* of the token, not the existence of the product:

- **Product's job:** make the meme credible and sticky. A mesh that visibly works with no signal is a self-selling demo and an infinitely screenshottable flex. Without a working product, this is just another dog coin.
- **Token's job:** community, virality, and a "mine $BAR0 by relaying at the festival" distribution game. **Not** fee revenue. Fees/sinks exist to give the meme a price flywheel, not to fund the company.
- **Consequence:** tokenomics flip from the brief's VC cap table toward **fair-launch, community-heavy, locked-LP** (see TOKEN.md). And every life-safety claim gets *more* conservative, not less — a meme must never imply guaranteed SOS.

---

## 6. Differentiation thesis (locked — brief §10.6)

> **Why incentivized relay wins over free mesh messengers (Bitchat, Briar, Bridgefy, Meshtastic):**
>
> Free mesh messengers die on **cold-start**. Nobody runs the app when nothing is happening, so it's empty in the exact moment you need it. Altruism doesn't seed a network; it only sustains one that already exists.
>
> NoBars solves cold-start with **money and memes** instead of altruism. The token turns *"leave your phone relaying at the festival"* into *"mine $BAR0 while you dance."* The meme turns the network into a **flex** — you weren't just a user, you were **infrastructure**, and you've got the bag and the bars-filled screenshot to prove it.
>
> The flywheel: **working product → shareable meme → relay incentive → denser network → better product.** The product makes the meme believable. The meme makes the product spread (every filled-bars screenshot is a free ad). The token makes people show up and relay before they personally need delivery. No free messenger has a meme's distribution engine or emissions' bootstrap incentive. **That triangle is the moat.**

One-paragraph version for the deck: *"Other mesh apps ask you to be a good Samaritan. NoBars pays you to be a cell tower, and makes it a flex. The app actually works with no signal — that's the demo. The token gets people to run it before they need it — that's the network. The meme gets every one of them to post about it — that's the growth. "Mining bandwidth, not blocks.""*

---

## The five remaining open decisions (brief §10.1–§10.5)

### §10.1 — MVP radio → **BLE-first; Wi-Fi opportunistic**

| | |
|---|---|
| **Decision** | MVP ships on **BLE** as the universal transport. **Wi-Fi Aware (Android) / MultipeerConnectivity (iOS)** is an *opportunistic throughput upgrade* negotiated over BLE when both peers are foregrounded — not required for a message to deliver. |
| **Why** | iOS background BLE is the #1 technical risk (see RISKS.md). Bitchat/Bridgefy live on BLE-only and still struggle with backgrounded relay. BLE-only is the honest floor that works on every device; Wi-Fi is a bonus, never a dependency. |
| **Consequence** | The Proof Layer is **radio-agnostic** — it scores *delivered receipts*, not which radio carried them. This keeps LoRa/router phases drop-in later (brief §6 hybrid-ready from day one). |
| **MVP scope** | Short messages (text, tiny payloads). No media over the mesh in v0. |

### §10.2 — Wallet model → **Seedless / embedded, day one**

| | |
|---|---|
| **Decision** | An **embedded wallet** is created silently in the background on first launch. The user sees **"points,"** never a seed phrase. Crypto surfaces progressively: earn → "these are real $BAR0" → claim → (optional) export to self-custody. |
| **Why** | It's a meme coin — viral, zero-friction onboarding is the entire game. First-message-in-30-seconds-with-no-internet beats a self-custody lecture. A 19-year-old at a festival will not write down 12 words. |
| **Consequence** | Self-custody is an **opt-in upgrade**, not the default. We must be explicit (legal + UX) that early balances are custodial-ish until exported. Wallet identity is for *value only* — never tied to messaging identity (see ARCHITECTURE.md, privacy). |
| **Provider** | Embedded-wallet SDK (e.g., Privy / Turnkey / Dynamic class). Selection deferred to implementation; design assumes "seedless, recoverable, exportable." |

### §10.3 — Reputation → **Off-chain scored, on-chain anchored**

| | |
|---|---|
| **Decision** | Reputation is computed **off-chain** from receipts/attestations. Solana stores only periodic **checkpoints** — a Merkle root (or compressed-state commitment) of the reputation set per epoch — plus slashing events. |
| **Why** | On-chain per-event reputation is too expensive and too gameable at write-time. Off-chain scoring is flexible and cheap; on-chain anchors make it auditable and tamper-evident, and give slashing teeth. |
| **Consequence** | The scoring algorithm can evolve without redeploying programs. Disputes are resolved against the anchored root. This is the standard DePIN pattern (oracle/aggregator posts roots). |

### §10.4 — Disaster scope for MVP → **Defer hard SOS; best-effort social beacon only**

| | |
|---|---|
| **Decision** | **No guaranteed SOS in MVP.** The only disaster-adjacent feature is an **opt-in, clearly-labeled, best-effort "I'm here / I'm safe" broadcast** framed as *social presence*, not safety. Hard SOS / emergency channels are deferred until reliability is independently proven. |
| **Why** | Safety + liability + meme-credibility. A meme coin that implies it'll save your life when it can't is both an ethical and a legal failure (brief §1, §7). Best-effort coordination is the ceiling we'll ever promise. |
| **Consequence** | Every disaster surface carries a persistent "best-effort, not a 911 replacement" disclaimer. Marketing is forbidden from implying guaranteed delivery. See RISKS.md (R-SAFETY). |

### §10.5 — Settlement cadence → **Hybrid: per-epoch batches, settled per-zone**

| | |
|---|---|
| **Decision** | Receipts accumulate off-chain and settle on a **fixed epoch** (e.g., daily), **batched by geographic zone**. One compressed settlement transaction per zone per epoch posts a Merkle root + aggregate payouts; nodes claim against it. |
| **Why** | Epoch gives a predictable rhythm and bounds fraud exposure to one epoch. Zone-batching localizes geo-diversity scoring and keeps each settlement small. Even at Solana's low fees, micro-rewards must never be settled one-receipt-at-a-time. |
| **Consequence** | Festival = one (or few) hot zones, daily settlement. Claims are pull-based (node claims its leaf), so unclaimed rewards don't cost gas. See PROOF-OF-RELAY.md §Settlement. |

---

## Decision summary table

| Decision | Choice | One-line why |
|---|---|---|
| Token nature | **Meme coin, real product** | Product = credibility/moat; token = distribution + flex |
| MVP radio | **BLE-first, Wi-Fi opportunistic** | iOS reality; radio-agnostic proof layer |
| Wallet | **Seedless/embedded day one** | Viral zero-friction onboarding |
| Reputation | **Off-chain scored, on-chain anchored** | Cheap, flexible, auditable, slashable |
| Disaster scope | **Defer SOS; best-effort beacon only** | Never imply life-safety |
| Settlement | **Per-epoch, per-zone batches** | Bounded fraud, localized geo-scoring, cheap |

## Still flagged for owner confirmation

The **launch model** — fair-launch vs presale, and how "hard meme" vs "useful meme" — is the only call I haven't made for you. It's parked at the top of [TOKEN.md](TOKEN.md) with a recommendation. Everything else above is decided; redirect any of it freely.
