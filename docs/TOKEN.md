# $BARS — Token Design (meme coin, real product)

> Reframe per [DECISIONS §0](DECISIONS.md): the brief said "not a meme." The owner overrode it. **$BARS is a meme coin.** The product is the moat that makes the meme credible; the token is the distribution game and the flex. Tokenomics therefore flip from the brief's VC cap table toward **fair-launch, community-heavy, locked-LP.**

---

## ⚑ DECISION FLAGGED FOR OWNER

The **launch model** is the one thing not decided for you. Two axes:

**Axis A — distribution:**
| Option | What it signals | Risk |
|---|---|---|
| **Fair launch** (recommended) — LP on a launchpad/Raydium, no presale or tiny, locked/burned LP | "no insider dump, no rug" — maximum meme credibility | less upfront capital for dev/festival ops |
| **Presale / IDO** — raise first, then list | capital to fund the real product + festival activation | reads as VC-coded; rug-perception; reg surface |

**Axis B — how "hard meme":**
| Option | Posture |
|---|---|
| **Useful meme** (recommended) — lead with the meme, but the working product + proof-of-relay are real and front-and-center | best of both; the product *is* the differentiator |
| **Hard meme** — product is lore/marketing, token is the point | fastest pump, no moat, dies like every other dog coin |

**My recommendation: Fair launch + Useful meme.** It's the only combination consistent with "working product as moat." Everything below assumes it. **Tell me if you want presale and/or harder-meme and I'll rework supply, vesting, and the differentiation thesis.**

---

## 1. Why the token exists (meme edition)

Not "utility justifies the token." The honest version:
- **Distribution & community** — the token is how a crowd becomes a movement. "Mine $BARS by relaying at the festival" is the on-ramp.
- **The flex** — earning $BARS for being infrastructure is screenshottable status. Every earnings card is an ad (see UX.md).
- **Bootstrap incentive** — emissions get people to run the app *before* they personally need it, solving cold-start that kills free messengers.
- **Sinks give it a flywheel** — priority/premium spending burns $BARS, tying real usage to scarcity. This is "meme utility": the utility's job is to feed the price/scarcity narrative, not to fund operations.

## 2. Utility / sinks (where $BARS gets *spent and burned*)

| Sink | Mechanic | Burn? |
|---|---|---|
| **Priority routing** | basic messaging free/near-free; pay $BARS to jump the queue for urgent delivery | partial burn |
| **Premium features** | bigger payloads, broadcast/group channels, encrypted broadcast, temporary "pop-up" mesh rooms, location-based rooms | partial burn |
| **Provisioning** | register hardware nodes, activate relays, buy bandwidth credits; **node/device IDs as cNFTs** | fee → treasury + burn |
| **Staking** | operators stake to run trusted relays; slashable | locked, not burned |
| **Governance** | vote on public-relay funding, sponsor coverage in specific zones | — |

Design intent: **emissions flow out to relays; sinks pull $BARS back and burn part.** The ratio of those two is the health metric (§5).

## 3. Supply

**Fixed supply: 1,000,000,000 $BARS** (a clean round meme number; no inflation beyond the fixed emission schedule).

**Allocation — meme/fair-launch model (replaces brief §4 VC table):**

| Bucket | % | Rationale vs brief |
|---|---|---|
| **Relay rewards / proof-of-relay emissions** | **40%** | up from 30% — the "mine by relaying" engine *is* the distribution; this is the meme's lifeblood |
| **Liquidity (fair-launch LP, locked/burned LP tokens)** | **25%** | up from 10% — meme coins need deep LP + a *provable* locked-LP "no rug" signal |
| **Community treasury / airdrops / festival drops** | **15%** | governance-controlled; funds activations, zone sponsorship, memetic campaigns |
| **Ecosystem, bug bounties, device subsidies** | **10%** | seeds operators + security |
| **Team & contributors (long cliff, transparently vested)** | **5%** | *down from 15%* — small + visibly locked is the credibility signal that separates this from a cash-grab |
| **Emergency / disaster network fund** | **5%** | unchanged from brief |

Notes:
- **No large insider unlock.** Team at 5% with a long cliff + public vesting contract. This is deliberate meme hygiene — the #1 meme-coin death is "insiders dumped."
- **LP locked or LP tokens burned at launch**, publicly verifiable. "Can't rug" is a marketing asset.
- No private presale in the recommended model (see flag). If a raise is needed, it comes from the **liquidity/treasury** buckets transparently, not a hidden allocation.

## 4. Emissions curve

**Declining, like infrastructure mining.** Early epochs subsidize deployment, coverage, testing, bug bounties, and the festival land-grab; later epochs taper toward demand-driven.

```
EMISSION(e) = E0 × decay^e        (per-epoch relay emission, geometric/halving-style decay)

  • E0 sized so the FIRST festivals are lucratively over-subsidized (land-grab)
  • halving-style steps tied to network milestones, not just time (see §5 trigger)
  • hard cap: cumulative emissions ≤ 40% of supply (the relay-rewards bucket)
  • per-epoch emission split across zones by geo-usefulness (PROOF-OF-RELAY §3)
```

Early = subsidy bootstraps the network. Late = rewards shift to *actual routing demand, paid priority, sponsorships, premium*. The whole game is **surviving the transition from subsidy-driven to demand-driven** without the network (or the meme) collapsing when emissions taper.

## 5. The subsidy → demand transition metric (named, per brief)

> **Relay Demand Ratio (RDR)** = `(BARS spent on priority/premium + BARS burned via sinks) ÷ (BARS emitted as relay rewards)`, measured per epoch.

- **RDR ≪ 1** → fully subsidy-driven (expected early; emissions are buying the network).
- **RDR trending toward 1** → real demand is starting to fund the rewards.
- **RDR sustainably > 1** → the network pays for itself; **taper emissions toward the demand-driven floor.**

The emission halvings are gated on RDR (and a DAU/active-relay floor), not a pure clock — so we don't cut subsidy before demand exists, and don't keep subsidizing a network that's already self-sustaining. RDR is the single number the treasury/governance watches to time the transition.

## 6. Anti-farming (ties to PROOF-OF-RELAY)

Rewards key on **unique pairs, signed receipts, geographic diversity, stake-weighted reputation, randomized challenges, witness attestation, community-verified zones — never raw activity.** The festival is the densest, easiest place to farm, so this ships in the MVP, not later. Full mechanics in [PROOF-OF-RELAY.md](PROOF-OF-RELAY.md). Token-level backstops: `CAP_share` per node/zone per epoch, concave+capped stake weight, per-pair/per-device caps.

## 7. Meme hygiene & legal posture (non-negotiable)

- **Not an investment, not a security, for entertainment/utility within the app.** Standard meme-coin disclaimers; no profit promises.
- **No life-safety implication, ever** — a meme that hints it'll save your life when it can't is both a legal and ethical failure (RISKS R-SAFETY, R-LEGAL).
- **Locked/burned LP, public vesting, no hidden allocations** — the anti-rug posture is itself the brand.
- Regional securities/consumer-protection exposure flagged in RISKS.md before any public sale.

## 8. Open token decisions

- Launch model (the flag above) — **owner to confirm.**
- Exact `E0`, decay rate, epoch length — sized once the target festival's scale is known.
- cNFT collection design for node/device IDs — implementation phase.
- Whether priority/premium fees burn vs treasury-split — tune via governance post-launch.
