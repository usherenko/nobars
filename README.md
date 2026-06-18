# NoBars

> *"No towers. No bars. Still connected."*
> A people-powered offline mesh messenger where nearby phones pass encrypted messages with no cell service — wrapped in a meme coin (**$BAR0** on Solana) that pays you to be infrastructure.

**This repo is a design pass, not code.** Implementation comes after the design below is locked.

---

## The one-sentence thesis

**NoBars is a meme coin with a working product as its moat.** The mesh is what makes the meme credible; the meme is what makes the mesh spread; the token is what makes people show up and relay *before* they personally need a message delivered. Win the festival, then extend the same incentive layer outward.

## The one rule everything obeys

**The blockchain is never on the message path.** Messages hop phone-to-phone, end-to-end encrypted, store-and-forward, in milliseconds, with zero internet. Solana only ever settles *value, identity, and trust* — asynchronously, in batches, when connectivity returns. Any proposal that puts message content, per-hop routing, or live delivery on-chain is wrong by construction.

---

## Design deliverables (read in this order)

| # | Doc | What it locks |
|---|-----|---------------|
| 1 | [docs/DECISIONS.md](docs/DECISIONS.md) | The §10 open decisions resolved + the differentiation thesis. **Start here.** |
| 2 | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | The 4 layers and the exact on-chain / off-chain boundary. |
| 3 | [docs/PRD.md](docs/PRD.md) | The festival MVP — what ships, what's explicitly out. |
| 4 | [docs/PROOF-OF-RELAY.md](docs/PROOF-OF-RELAY.md) | The crux: threat model + reward function + settlement batching. |
| 5 | [docs/TOKEN.md](docs/TOKEN.md) | $BAR0 as a meme coin: supply, emissions, sinks, subsidy→demand metric. |
| 6 | [docs/UX.md](docs/UX.md) | Onboarding + the 5 core screens + the bars-fill identity system. |
| 7 | [docs/RISKS.md](docs/RISKS.md) | Risk register, each with a concrete design mitigation. |
| 8 | [docs/UI-ASCII.md](docs/UI-ASCII.md) | ASCII wireframes of the 5 screens + the off-chain↔Solana boundary. |

## ▶ Interactive demo

[`demo/index.html`](demo/index.html) — a self-contained, terminal-aesthetic **mesh + Solana simulator**. Open it in any browser (no build, no internet):

- watch **bars fill from the crowd**, send messages that flood **hop-by-hop** across the ASCII mesh;
- earn **$BAR0** for relaying — with live **anti-farming** (try the pocket-farm and lazy-relay buttons; both earn ≈0);
- see the boundary in action: **off-chain receipts batch → one Solana settlement tx → claimable $BAR0**.

```
open demo/index.html        # macOS:  open demo/index.html
```

## Status

Design pass v0 + interactive demo. No production code yet. Ticker: **$BAR0** (domain: bar0). The launch model in [TOKEN.md](docs/TOKEN.md) (fair-launch vs presale, degree of "meme") is the one decision still flagged for the owner to confirm.
