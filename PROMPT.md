# NoBars — Project Seed Prompt

> **Tagline:** *"No signal at the festival? Open NoBars."*
> **One-liner:** A people-powered offline messaging network where nearby phones (and optional relay nodes) pass encrypted messages with no cell service — and Solana settles the rewards, identity, and staking underneath.

This document is the **design brief** for NoBars. The product, protocol, and token economics are the deliverable right now — **not** code. Treat everything below as the contract for the first design pass. Implementation comes after the design is locked.

---

## 0. Read this first: the one decision everything hangs on

**The blockchain is never on the message path.** A message must hop phone-to-phone and deliver in milliseconds with no internet at all. You cannot wait for a Solana transaction to route a packet. So:

- **Messages** = off-chain, end-to-end encrypted, store-and-forward over the mesh.
- **Solana** = settles *value and trust* asynchronously, in batches, when connectivity returns: token transfers, node registration, staking, relay-reward payouts, reputation checkpoints, governance.

If any design proposal puts message content, per-hop routing, or live delivery on-chain, it's wrong. This is the single most common way "blockchain mesh" projects die. The chain is the incentive and identity layer, not the transport.

This is what "a Bluetooth blockchain" should actually mean: **Bluetooth/Wi-Fi carry the bits; the chain only remembers who did the work and who gets paid.**

---

## 1. Vision & wedge

### The category
NoBars is a **DePIN** (Decentralized Physical Infrastructure Network) for *local resilient messaging*. It is closest in spirit to **Helium** (which already runs on Solana, and whose proof-of-coverage design — and its failures — are our most important reference), combined with the UX of offline mesh messengers like **Bitchat, Briar, Berty, Bridgefy, and Meshtastic**.

### What we promise — and what we do not
- **We promise:** local, resilient, encrypted messaging when normal networks are *unavailable, overloaded, censored, or just absent*.
- **We do NOT promise:** a cellular replacement, or life-safety-grade reliability. Disaster features are "best-effort coordination," never "guaranteed SOS." Overpromising here is both a legal and an ethical failure.

### The wedge: festivals first
Start where the use case sells itself and the network physics actually work:

> **At a festival, phone density is high and cell coverage is terrible.** Density is exactly what makes phone-to-phone mesh viable — it sidesteps the cold-start coverage problem that kills rural/disaster-first launches.

The festival is the **demo, the growth loop, and the first real network** all at once. Expand outward only after this loop works: festivals → conferences (crypto-native, already have wallets) → outdoor/overland → rural/off-grid → emergency preparedness.

---

## 2. System architecture (design these four layers)

```
┌─────────────────────────────────────────────────────────────┐
│  APP LAYER      Encrypted chat, peer/node radar, local        │
│                 store-and-forward, silent wallet, BAR0 UX      │
├─────────────────────────────────────────────────────────────┤
│  MESH LAYER     BLE + Wi-Fi Direct/Aware (MVP);                │
│                 LoRa + routers (later). Packet forwarding,     │
│                 store-and-forward, local channels, TTL/dedupe  │
├─────────────────────────────────────────────────────────────┤
│  PROOF LAYER    Delivery receipts, relay attestations,         │
│                 uptime/coverage challenges, anti-spam scoring  │
│                 → produces signed, batchable "proof of relay"  │
├─────────────────────────────────────────────────────────────┤
│  SOLANA LAYER   SPL token (BAR0), node registry, staking,      │
│                 reward settlement, reputation checkpoints,      │
│                 governance, treasury, cNFT node/device IDs      │
└─────────────────────────────────────────────────────────────┘
        (optional) HARDWARE LAYER: plug-and-play relay nodes
        — ESP32/LoRa, Raspberry Pi, "event kits," "emergency kits"
```

**The hard layer is the Proof Layer.** That is where this project is won or lost. Everything else has prior art; sybil-resistant proof-of-relay does not have a clean, solved answer.

---

## 3. The crux: Proof-of-Relay design (do this most carefully)

Goal: pay nodes for **verified, useful, unique** message delivery — and make faking it more expensive than the reward.

### What NOT to reward
- Raw "packets relayed" (trivially farmed by two colluding phones in a pocket).
- Self-reported uptime (lie-able).
- Sheer node count in one spot (Helium's early sybil disaster — clusters of fake hotspots gaming proof-of-coverage).

### Signals to combine (defense in depth)
- **Cryptographic delivery receipts** — recipient signs "I received packet X," relay can't forge it.
- **Unique sender/receiver pairs** — reward breadth of service, not volume between two colluders.
- **Randomized challenge packets** — witness/challenger nodes inject test traffic; you can't know which packets are challenges, so you must relay honestly to pass.
- **Third-party witness nodes** — independent attestation that a node was reachable, with what signal strength, from where.
- **Geographic diversity / entropy** — coverage in an underserved cell is worth more than the 50th node at a saturated festival stage.
- **Stake-weighted reputation** — skin in the game; bad actors and dishonest uptime claims get slashed.
- **Community-verified coverage zones** — humans confirm a node genuinely serves a place.

### Design outputs required for this section
1. A **threat model**: enumerate the cheats (collusion, GPS spoofing, replay, lazy relay, witness collusion, stake-grinding) and the specific defense for each.
2. A **reward function** sketch: `reward = f(verified_unique_deliveries, geo_usefulness, reputation, stake)` with anti-farming caps. Show why honest > cheating in expected value.
3. A **batching/settlement scheme**: receipts accumulate off-chain, settle to Solana periodically (per epoch / per zone) so micro-rewards don't get eaten by anything — even at Solana's low fees, design for batched, compressed settlement.

> **North star for this layer:** *"Mining bandwidth, not blocks."* A node should earn because it genuinely carried someone's message somewhere it was needed — and that fact should be cheap to verify and expensive to fake.

---

## 4. Token design — BAR0 (SPL on Solana)

### Utility (why the token must exist — not a meme)
- **Priority routing** — basic low-bandwidth messaging is free/near-free; pay BAR0 for urgent/priority delivery.
- **Premium features** — larger transfers, group/broadcast channels, encrypted broadcast, temporary emergency networks, location-based mesh rooms.
- **Relay rewards** — nodes earn BAR0 for verified relay/coverage (the Proof Layer).
- **Staking** — node operators stake to run trusted relays; slashable for spam/dishonesty.
- **Governance** — vote on public relay funding, sponsor coverage in specific zones.
- **Provisioning** — register hardware nodes, activate relays, buy bandwidth credits; node licenses / device IDs as **compressed NFTs**.

### Supply (starting model — challenge it if you can do better)
Fixed supply: **1,000,000,000 BAR0**
- 30% node rewards
- 20% community treasury
- 15% ecosystem grants
- 15% team & contributors (vested)
- 10% liquidity
- 5% emergency/disaster network fund
- 5% early testers & device operators

### Emissions
Declining over time, like infrastructure mining. **Early** rewards bootstrap deployment, coverage, testing, bug bounties. **Later** rewards shift to actual routing, paid usage, sponsorships, and real network demand. Design the curve so the network can survive the transition from "subsidy-driven" to "demand-driven" — name the metric that triggers the shift.

### Anti-farming (ties directly to §3)
Reward *unique pairs, signed receipts, geographic diversity, stake-weighted reputation, randomized challenges, witness attestation, community-verified zones* — never raw activity. The festival (max device density) is also the easiest place to farm, so **the anti-farming design must ship in the MVP, not bolted on later.**

---

## 5. Product & UX design (this is the "design matters most" part)

### Brand identity
- **Name/metaphor:** the cell-signal **bars** icon, but the bars fill from *people and nodes around you*, not towers. "NoBars" → bars appear as the mesh strengthens. This is the entire visual hook — lean on it everywhere.
- **Aesthetic:** dark, cypherpunk-but-friendly. Not intimidating crypto. Approachable enough for a 19-year-old at a festival; credible enough for the privacy crowd.
- **Voice/slogans:** "No towers. No bars. Still connected." · "Mining bandwidth, not blocks." · "Turn every phone into infrastructure." · "Proof of connection."

### Onboarding (zero crypto knowledge required)
- Wallet is created **silently/seedlessly** in the background (embedded wallet). The user sees "points" / BAR0, not seed phrases, on day one.
- First screen to first message in under 30 seconds, **with no internet**.
- Crypto surfaces *progressively*: claim rewards, then "this is a real token," then staking/nodes for power users.

### Core screens (design these)
1. **Mesh radar / map** — who and what is in range right now; the bars-fill animation as peers appear.
2. **Chat** — local rooms, friend-to-friend DMs, broadcast announcements, emergency alerts.
3. **Wallet / BAR0** — balance, earnings, spend on priority/features. Reads as "points" until the user opts deeper.
4. **Node operator view** — for people running relays: coverage served, receipts, stake, rewards, reputation.
5. **(Disaster mode)** — "I'm safe" broadcast, local SOS channel, offline identity card, neighborhood alerts. Clearly labeled best-effort.

### Privacy as a design constraint (non-negotiable)
- Message identity must **not** be hard-tied to the public wallet — protests/censorship are core use cases. Use ephemeral pairwise keys (Noise/Signal-style ratchet) for sessions; the wallet is for *value*, not for *who you talk to*.
- Metadata minimization is a feature, not an afterthought.

---

## 6. Mesh model roadmap (hybrid is the end state)

| Model | Best for | MVP role | Hard part |
|---|---|---|---|
| **Phone-to-phone** (BLE / Wi-Fi Direct/Aware) | festivals, events, protests, campuses | **MVP — start here** | Mobile OS background-networking limits (esp. iOS) |
| **LoRa nodes** | rural, off-grid, search & rescue | Phase 2 | Very low bandwidth → short messages/alerts only |
| **Router-based** | neighborhood/community zones | Phase 2 | Hardware distribution & install |
| **Hybrid** | everything | End state | Orchestrating all three under one incentive layer |

The architecture must be **hybrid-ready from day one** even though the MVP is phone-only — the Proof Layer and token logic should not care which radio carried the packet.

---

## 7. Honest risks & constraints (design around these, don't hand-wave)

- **iOS background BLE is the #1 technical risk.** Backgrounded iOS severely limits peer discovery and relay. Research exactly what Bitchat/Briar/Bridgefy actually achieve on current iOS before promising relay-while-backgrounded. Design the UX around the real limits.
- **Sybil / fake-relay farming** — see §3. This is existential, not a detail.
- **Cold-start demand** — the network is useless empty. The festival wedge is the answer (density + acute pain), but the launch plan must seed a *specific* event, not "the world."
- **Radio-spectrum regulation** — LoRa duty cycles and band rules differ by region (EU vs US). Flag before any LoRa phase.
- **User-safety expectations** — never let marketing imply guaranteed delivery in life-or-death situations.
- **Prior art reality check** — Bitchat, Briar, Berty, Bridgefy, Meshtastic, goTenna, and Helium all exist. Our differentiation is the **incentive + identity layer that makes relaying worth it**, plus a sharper festival wedge. State clearly why incentivized relay beats the existing free/altruistic messengers.

---

## 8. Reference projects (study these before designing)
- **Helium** (on Solana) — proof-of-coverage, DePIN tokenomics, and its early sybil-gaming failures. Our most direct cautionary tale and template.
- **Bitchat** — BLE mesh messaging UX and iOS constraints.
- **Briar / Berty** — privacy-first P2P messaging, metadata minimization, offline-first.
- **Meshtastic / goTenna** — LoRa mesh in the field; real bandwidth and range limits.
- **Solana DePIN stack** — cNFTs for device IDs, low-fee batched micro-payments, embedded/seedless wallets.

---

## 9. What to produce in this design pass (deliverables, in order)

1. **PRD** — the festival MVP scoped tightly: what ships, what's explicitly out.
2. **Architecture design doc** — the 4 layers, with the off-chain/on-chain boundary drawn precisely (§0).
3. **Proof-of-Relay design + threat model** — §3, the centerpiece. Reward function + anti-farming + settlement batching.
4. **Token design doc** — BAR0 utility, supply, emission curve, the subsidy→demand transition metric.
5. **UX design** — onboarding flow + the 5 core screens (§5), wireframes, the bars-fill identity system.
6. **Risk register** — §7, each risk with a concrete design mitigation.
7. **Open decisions** — resolve §10 before any code.

> Implementation, SDK choice, and contracts come **after** these are reviewed. Design first.

---

## 10. Open design decisions to resolve (don't pick silently)
1. **MVP radio:** BLE-only, or BLE + Wi-Fi Aware/Direct? (Affects range, throughput, iOS behavior.)
2. **Wallet model:** seedless/embedded from the start, or progressive "claim later"? (Affects onboarding friction vs. self-custody story.)
3. **Reputation:** purely on-chain checkpoints, or off-chain scored with on-chain anchors? (Affects cost and gameability.)
4. **Disaster scope for MVP:** include best-effort "I'm safe" / SOS now, or defer until reliability is proven? (Safety/liability call.)
5. **Settlement cadence:** per-epoch, per-zone, or hybrid batching of relay receipts?
6. **Differentiation thesis:** in one paragraph, why does incentivized relay win over the existing free mesh messengers? Lock this before building.

---

## 11. North-star summary
Build the **off-grid messaging app people actually open at a festival**, with an honest, sybil-resistant incentive layer underneath that turns every phone and relay into paid infrastructure. Messages stay off-chain and private; Solana only ever settles value, identity, and trust. Win the festival, then extend the same incentive layer to LoRa, routers, rural, and emergencies.

*"When the internet goes down, the mesh stays up."*
