# Architecture

Four layers. The whole design rests on **where the line between off-chain and on-chain sits.** This doc draws that line precisely.

---

## The non-negotiable boundary

```
        OFF-CHAIN (real-time, private, offline-capable)        │   ON-CHAIN (async, public, needs connectivity)
                                                               │
  message content ────────────────────────────────────────────┼──  ✗ never
  per-hop routing decisions ──────────────────────────────────┼──  ✗ never
  live delivery / acks ───────────────────────────────────────┼──  ✗ never
  who-talks-to-whom (social graph) ───────────────────────────┼──  ✗ never
                                                               │
  signed delivery receipts (accumulate) ──────────────────────┼──▶ ✓ as a Merkle root per epoch/zone
  relay attestations / witness reports ───────────────────────┼──▶ ✓ aggregated, root only
  reputation scores ──────────────────────────────────────────┼──▶ ✓ checkpoint root per epoch
                                                               │
                                                               │    ✓ token transfers ($BAR0)
                                                               │    ✓ node/device registry (cNFT IDs)
                                                               │    ✓ staking + slashing
                                                               │    ✓ reward settlement (claims)
                                                               │    ✓ governance + treasury
```

**Rule:** if a feature must work in the 200ms it takes a packet to cross a campsite with no internet, it lives off-chain. If it's about *who did the work and who gets paid*, it settles on-chain later. The chain is the **incentive and identity layer**, never the transport.

---

## Layer 1 — App

The phone client. Everything the user sees.

- **Encrypted chat** — local rooms (geofenced/event channels), friend-to-friend DMs, broadcast announcements.
- **Peer/node radar** — live view of who/what is in range; drives the bars-fill animation (see UX.md).
- **Local store-and-forward** — outbound messages queue and ride any peer heading the right way; inbound messages for others are cached and re-emitted (TTL-bounded).
- **Silent wallet** — embedded, seedless; shows "points" → $BAR0 progressively.
- **BAR0 UX** — balance, earnings, spend on priority/premium.

**Identity split (critical):**
- **Messaging identity** = ephemeral pairwise keys (Noise/Signal-style double-ratchet sessions). Rotates. Not tied to the wallet.
- **Value/node identity** = the wallet keypair + (for operators) a device cNFT. Used only for receipts/rewards/staking.
- These two **must not be linkable** by an observer. Protest/censorship use cases depend on it. The receipt a relay collects proves *"a packet was delivered"* — it does **not** reveal sender/recipient content or social identity.

## Layer 2 — Mesh

Moves the bits. Radio-agnostic above the transport shim.

- **Transports (MVP):** BLE (universal) + Wi-Fi Aware/MultipeerConnectivity (opportunistic throughput when foregrounded). LoRa + routers are later phases that plug into the same packet model.
- **Packet model:** small, signed, encrypted frames with `{msg_id, ttl, hop_count, dedupe_key, ciphertext, routing_hints}`. No plaintext addresses; recipients identified by ephemeral pubkey tags only.
- **Forwarding:** epidemic / controlled-flooding with **TTL** decrement and **dedupe cache** (seen-set of `msg_id`s) so packets don't loop or amplify. Optional gossip backpressure at high density (festival) to avoid broadcast storms.
- **Store-and-forward:** if no next hop now, hold until a suitable peer appears or TTL expires. This is what makes "delayed but delivered" work across a sparse crowd.
- **Local channels:** rooms are derived keys; joining a room = having the room key (shared via QR/link/proximity), not a server lookup.

**The mesh layer emits one thing upward that the chain cares about:** *signed delivery receipts and relay events.* It does not know or care about tokens.

## Layer 3 — Proof

Turns mesh activity into **batchable, signed, sybil-resistant "proof of relay."** This is the hard layer; full design in [PROOF-OF-RELAY.md](PROOF-OF-RELAY.md). In the stack it:

- Collects **cryptographic delivery receipts** (recipient signs "got packet X").
- Runs **randomized challenge traffic** (indistinguishable from real packets) to catch lazy/fake relays.
- Gathers **witness attestations** (independent nodes confirm reachability + signal + rough location).
- Scores **unique sender/receiver pairs** and **geographic usefulness**, applies **anti-farming caps**.
- Aggregates everything per epoch/zone into a **Merkle root + payout set** handed to Layer 4.

Output contract to Layer 4: `(epoch, zone) → { merkle_root, aggregate_payouts[], slashing_events[], reputation_root }`.

## Layer 4 — Solana

Remembers who did the work and who gets paid. Programs/accounts (Anchor-style):

- **$BAR0 SPL token** — the meme coin. Mint authority governed (see TOKEN.md).
- **Node registry** — operators register relays; **device IDs as compressed NFTs (cNFTs)** for cheap issuance at scale.
- **Staking + slashing** — operators stake $BAR0; dishonest relay/uptime → slash. Skin in the game.
- **Reward settlement** — per (epoch, zone), program stores the Merkle root; nodes **claim** their leaf (pull-based, no gas for unclaimed). Compressed, batched.
- **Reputation checkpoints** — per-epoch reputation root anchored for audit/dispute.
- **Governance + treasury** — vote on coverage sponsorship, zone funding, parameter changes.

**Connectivity assumption:** Layer 4 only runs when a node/phone has internet. Nothing in Layers 1–3 blocks on it. A phone that never gets online still sends/receives messages forever; it just can't *claim* rewards until it syncs.

---

## End-to-end data flow (one message → eventual settlement)

```
1. Alice types a message in a festival room (no internet).
2. App encrypts to the room key; mesh wraps it in a signed frame (TTL=N).
3. Frame floods peer→peer, TTL-decrementing, dedupe-suppressed, store-and-forwarded.
4. Bob's phone receives it, decrypts, and signs a DELIVERY RECEIPT for the last hop.
5. Relays along the path collect receipts + witness attestations  → Proof Layer.
6. (interleaved) Challenge packets verify relays were honest; lazy relays earn nothing.
7. End of epoch: Proof Layer aggregates the zone's receipts → Merkle root + payout set.
8. A node with internet posts the root to Solana (one tx); honest relays CLAIM $BAR0.
9. Reputation root + any slashing settle in the same batch.

Message latency: milliseconds–seconds, fully offline.
Settlement latency: up to one epoch, requires connectivity. Decoupled by design.
```

## Hybrid-ready by construction

Because Layer 3 scores *receipts*, not radios, adding **LoRa nodes** (rural/SAR, short messages) or **routers** (neighborhood coverage) later is a Layer-2 transport addition plus a Layer-4 registry entry. The incentive layer doesn't change. The MVP is phone-only, but nothing in the token or proof logic assumes phones.

## What is explicitly NOT in this architecture

- No server in the message path. (Optional cloud is only a convenience mirror for receipts/sync when online — never required, never sees plaintext.)
- No on-chain message storage, no on-chain routing table, no on-chain presence.
- No linkage between messaging identity and wallet identity.
