# Proof-of-Relay (the crux)

> **North star:** *Mining bandwidth, not blocks.* A node earns because it genuinely carried someone's message somewhere it was needed — and that fact is **cheap to verify and expensive to fake.**

This is where the project is won or lost. Everything else has prior art; sybil-resistant proof-of-relay does not have a clean solved answer. The festival is also the **easiest place on earth to farm** (max device density), so the anti-farming design ships in the MVP.

**Design principle:** never reward *activity*. Reward **verified, unique, useful delivery** under skin-in-the-game.

---

## 1. Threat model

For each cheat: the attack, and the specific defense(s). Defense-in-depth — no single signal is trusted alone.

| # | Attack | How it works | Primary defense | Backstop |
|---|--------|--------------|-----------------|----------|
| T1 | **Pocket collusion** | Two phones I own relay to each other endlessly | **Unique sender/receiver pair** scoring — reward breadth, not volume; hard per-pair caps. Receipts between a small closed set are worthless. | Geo-entropy: same place, same devices → low usefulness |
| T2 | **Sybil swarm** | Spin up many fake identities/devices | **Stake-gated** earning above a floor + **device cNFT** registration cost + **witness diversity** requirement (need attestations from nodes you don't control) | Reputation must be *earned over epochs*; new IDs earn little |
| T3 | **GPS / location spoofing** | Claim coverage in a valuable underserved zone you're not in | **Witness triangulation** — independent nodes attest reachability + RSSI; location is a *consensus of witnesses*, not self-reported. RSSI/timing sanity checks. | Zone payouts capped; spoofing an empty zone yields few real deliveries anyway (nobody to deliver to) |
| T4 | **Replay** | Resubmit old/duplicate receipts | **Per-epoch nonces** + `msg_id` dedupe + receipts bound to (epoch, zone, msg_id, hop). Root accumulation rejects dupes. | Receipts expire with the epoch |
| T5 | **Lazy relay** | Advertise as a relay, accept packets, silently drop them, still claim | **Randomized challenge packets** indistinguishable from real traffic — you can't tell which need a verifiable delivery, so you must relay all honestly. Fail challenges → earn nothing. | Recipient receipts are required; no receipt, no reward for that delivery |
| T6 | **Forged receipts** | Relay fabricates "recipient got it" | Receipts are **signed by the recipient's key**; a relay can't forge another key's signature. | Recipient key must be a real, witnessed participant |
| T7 | **Witness collusion** | My witnesses are also mine, attest my lies | **Witness selection is randomized + stake-weighted + reputation-weighted**; require attestations from a diverse, non-self set. Colluding-witness rings get caught by challenge traffic they can't predict + cross-checking against honest witnesses. | Slashing of correlated witness rings detected over epochs |
| T8 | **Stake grinding / wash** | Cycle stake to maximize reward weight cheaply | **Reward weight saturates** in stake (concave, capped); stake mainly gates honesty + slashing, it does **not** linearly buy rewards. | Lock/unbond periods; slashing risk dominates grind upside |
| T9 | **Free-rider farming via challenge detection** | Detect challenge packets and only honest-relay those | Challenges are **cryptographically indistinguishable** from real packets (same size/format/timing, injected by hidden challengers). If you can't distinguish, you must be honest *everywhere*. | Challenger identities rotate and are stake-weighted |
| T10 | **Reward-claim front-running / theft** | Claim someone else's leaf | Claims require the **node's signature against its leaf** in the Merkle root; leaves are bound to the node's pubkey. | Pull-based, per-node |

**The core economic claim (must hold):** for every attack, **expected cost (stake at risk + registration + effort) > expected reward.** The reward function below is shaped to guarantee this at festival density.

---

## 2. Signals combined (defense in depth)

1. **Cryptographic delivery receipts** — recipient signs `H(msg_id, epoch, last_hop_pubkey)`. Unforgeable proof a packet arrived. *The atomic unit of reward.*
2. **Unique sender/receiver pairs** — breadth of service. The Nth delivery between the same pair is worth far less than the 1st (diminishing per-pair).
3. **Randomized challenge packets** — hidden challengers inject test traffic; passing requires honest relaying because you can't tell challenge from real.
4. **Third-party witness attestations** — independent nodes sign "I saw node X reachable at RSSI r near zone z." Reachability/location by consensus.
5. **Geographic diversity / entropy** — a delivery in an underserved cell is worth more than the 50th node at the same saturated stage. Usefulness ∝ marginal coverage.
6. **Stake-weighted reputation** — earned over epochs; gates honesty, weights trust, enables slashing.
7. **Community-verified coverage zones** — humans confirm a node genuinely serves a place (governance/treasury-sponsored zones). A slow, high-trust signal for the hybrid/rural future.

---

## 3. Reward function (sketch)

Per node *i*, per epoch *e*, per zone *z*:

```
reward_i = EMISSION(e) × share_i

share_i = clamp(  W_i / Σ_j W_j ,  0 ,  CAP_share )

W_i =  U_i                      # verified UNIQUE deliveries (receipts, de-duped by pair)
       × g(geo_i)               # geographic usefulness multiplier  (>1 underserved, →0 saturated)
       × r(rep_i)               # reputation multiplier, concave, earned over epochs
       × s(stake_i)             # stake multiplier, CONCAVE + CAPPED (anti-grind)
       × χ_i                    # challenge-pass rate  ∈ [0,1]  (fail challenges → W→0)

with anti-farming caps:
  U_i counts each (sender,recipient) pair with diminishing weight:  Σ_k  1 / (1 + k)   over k=0..deliveries-1
  per-pair hard cap, per-device hard cap, per-zone share cap (CAP_share)
  witness requirement: deliveries unattested by a DIVERSE witness set are discounted
```

Where:
- `EMISSION(e)` — the epoch's total relay emission from the schedule (declining; see TOKEN.md).
- `U_i` — **verified unique deliveries**, the heart. Diminishing returns per repeated pair kills pocket-collusion (T1).
- `g(geo_i)` — **geographic usefulness**. Marginal coverage value. Saturated festival stage → ~1 or below; underserved edge → >1. Computed from witness-consensus location + zone density.
- `r(rep_i)` — **reputation**, concave, accrued across epochs. New/sybil IDs (T2) start low and can't shortcut it.
- `s(stake_i)` — **stake**, concave and capped: stake gates honesty and enables slashing but does **not** linearly buy rewards (T8).
- `χ_i` — **challenge-pass rate**. Fail the hidden challenges (T5/T9) and your weight collapses to ~0 regardless of claimed volume.
- `CAP_share` — no single node/zone can capture more than a fixed fraction of an epoch's emission. Caps the upside of any farm.

**Why honest > cheating (expected value):**
- Pocket collusion (T1): per-pair diminishing + per-pair/device caps → first few deliveries pay pennies, then ~0. Two phones in a pocket can never reach meaningful `U_i`.
- Sybil swarm (T2): each fake ID needs stake + device registration + *earned* reputation + diverse witness attestations it can't self-supply. Cost scales with the swarm; reward doesn't.
- Lazy relay (T5): challenge traffic you can't identify means any dropping is sampled and punished to `χ→0`.
- Net: the only strategy that scales rewards is **carrying many different people's messages, in places that need it, honestly, with stake at risk.** That's the behavior we want.

---

## 4. Settlement & batching

Per [DECISIONS §10.5](DECISIONS.md): **hybrid — per-epoch batches, settled per-zone.**

```
Within an epoch, off-chain (no chain writes):
  • relays collect receipts + witness attestations
  • challengers inject + verify challenge traffic
  • an AGGREGATOR per zone (stake-weighted, rotating; multiple for redundancy)
    accumulates everything, dedupes, computes W_i and share_i

At epoch close, on-chain (one batched tx per zone):
  • aggregator posts:  (epoch, zone) → { merkle_root(payout_leaves), reputation_root, slashing_events }
  • payout_leaf_i = { node_pubkey_i, amount_i }
  • nodes CLAIM their leaf with a Merkle proof + signature  → pull-based
      → unclaimed leaves cost no gas; no dust spam
  • disputes: challenge a leaf against the published roots within a window → slashing if aggregator cheated
```

- **Compression:** payouts go out as a single Merkle root, not N transfers. cNFT-style compressed state keeps registry + claims cheap at festival scale (thousands of nodes).
- **Aggregator trust:** rotating, stake-weighted, redundant aggregators; their roots are disputable and they're slashable. They never see plaintext — they only handle signed receipts/attestations.
- **Why epoch+zone:** epoch bounds fraud to one window; zone localizes geo-scoring and keeps each settlement small. A festival is one (or few) hot zones settling daily.

---

## 5. What ships in the MVP vs later

| Signal / mechanism | MVP (v0) | Later |
|---|---|---|
| Signed delivery receipts | ✅ | |
| Unique-pair scoring + per-pair/device caps | ✅ | |
| Randomized challenge packets | ✅ (core anti-farm) | richer challenge taxonomy |
| Witness attestations | ✅ (basic, RSSI + proximity) | triangulation, formal location consensus |
| Geographic usefulness `g()` | ✅ (coarse zone density) | fine-grained marginal-coverage model |
| Stake + slashing | ✅ (operators) | dynamic stake curves |
| Reputation (off-chain scored, on-chain anchored) | ✅ | richer decay/recovery |
| Community-verified zones | ⛔ | hybrid/rural phase |
| Per-epoch, per-zone batched settlement | ✅ | multi-zone hybrid cadence |

**Red-team gate (MVP acceptance):** a deliberately-built 2-phone pocket farm and a deliberately-lazy relay must both earn ≈0. If they don't, the MVP is not done.
