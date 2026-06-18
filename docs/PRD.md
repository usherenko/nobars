# PRD — Festival MVP

**Goal of the MVP:** the off-grid messaging app people actually *open at a festival*, with a sybil-resistant relay-reward layer that ships **in** the MVP (not bolted on later), and a meme that makes them post about it.

**Success in one sentence:** at one real festival, with cell coverage saturated, hundreds of strangers send each other messages over the mesh and watch their bars fill — and enough of them screenshot it that the next event seeds itself.

---

## Target launch context

- **Wedge:** a single, specific, high-density event. Phone density is what makes phone-to-phone mesh physically work and sidesteps cold-start. The launch plan seeds *one named festival*, not "the world."
- **Audience:** festival-goers (zero crypto knowledge assumed) + a crypto-native seed crowd who already get the meme.
- **Why now/here:** dense crowd + terrible cell = acute, obvious pain + the exact physics the mesh needs.

---

## In scope (v0)

### Messaging
- **Local rooms / channels** — event-wide and sub-rooms (by stage, camp, crew). Join via QR / link / proximity. Room = shared derived key, no server.
- **Friend-to-friend DMs** — pair by QR/proximity; ephemeral pairwise ratchet (Noise/Signal-style).
- **Broadcast announcements** — one-to-many within a room (e.g., "lost phone at Stage B").
- **Store-and-forward** — messages deliver even when the recipient isn't in range *now*, as long as a path appears before TTL.
- **Short text + tiny payloads only.** No photos/voice/video over the mesh in v0.

### Mesh
- **BLE transport** (universal) + **opportunistic Wi-Fi** throughput upgrade when both peers foregrounded.
- TTL + dedupe + controlled flooding; gossip backpressure at high density.
- Peer/node **radar** with live in-range view.

### Token & rewards (must ship in MVP — anti-farming is not deferrable)
- **Embedded seedless wallet**, "points" framing.
- **Proof-of-Relay v0** — signed delivery receipts + randomized challenge packets + witness attestations + unique-pair scoring + anti-farming caps (see PROOF-OF-RELAY.md). Even the MVP must resist the festival being the easiest place on earth to farm.
- **Per-epoch, per-zone settlement** to Solana; pull-based claims.
- **Earn view** — "you relayed N messages for M people → X $BARS."

### Identity
- Embedded wallet (value identity) + cNFT for opt-in node operators.
- Ephemeral messaging identity, unlinkable to wallet.

### Brand / meme
- The **bars-fill identity system** front-and-center (UX.md): bars fill from *people*, not towers.
- Shareable "I was infrastructure" earnings card / screenshot.

---

## Explicitly OUT of scope (v0)

| Out | Why | When |
|---|---|---|
| LoRa nodes | rural/SAR phase; needs hardware + spectrum work | Phase 2 |
| Router/neighborhood nodes | hardware distribution | Phase 2 |
| Media (photo/voice/video) over mesh | bandwidth; BLE can't | Later, on Wi-Fi/router paths |
| **Guaranteed SOS / emergency channels** | safety + liability; never promise life-safety | Deferred until reliability proven |
| Cross-internet bridging / global delivery | dilutes the offline wedge | Later |
| On-chain governance UI | power-user surface | Post-MVP |
| Self-custody-first onboarding | friction kills virality | Opt-in upgrade only |
| Fiat on-ramp / DEX in-app | reg surface; out of MVP | Later |

Only disaster-adjacent feature allowed in v0: an **opt-in, best-effort, clearly-labeled "I'm here / I'm safe" social beacon** (not safety-grade, persistent disclaimer). See DECISIONS §10.4.

---

## Core user stories

1. *As a festival-goer with no signal,* I open NoBars and within 30 seconds I'm messaging my crew over the mesh — no signup, no seed phrase, no internet.
2. *As a user,* I watch my bars fill as more people around me join, and I get that the network is *the crowd*.
3. *As someone who left the app running,* I find out I earned $BARS for carrying other people's messages — and I screenshot the "I was infrastructure" card.
4. *As a node operator (power user),* I register my phone/relay, stake $BARS, and see coverage served + receipts + rewards + reputation.
5. *As a skeptic,* I can't farm meaningful rewards by putting two phones in my pocket — the anti-farming design stops me.

---

## MVP acceptance criteria

- [ ] First-launch → first message **< 30s, fully offline**, no seed phrase shown.
- [ ] A message delivers across **≥ 3 hops** with all relays offline from the internet.
- [ ] Store-and-forward delivers to a recipient who was **out of range at send time** but reachable before TTL.
- [ ] Bars-fill radar reflects real in-range peer count.
- [ ] Relaying produces **signed receipts**; a colluding 2-phone setup earns **≈0** after anti-farming caps (verified in a red-team test).
- [ ] Challenge packets catch a deliberately-lazy relay (drops traffic) → it earns nothing.
- [ ] Epoch settles a zone's rewards to Solana in **one batched tx**; honest relays can **claim**.
- [ ] Every disaster-adjacent surface shows the **best-effort disclaimer**.
- [ ] An "I was infrastructure" earnings card is **shareable** (the meme loop).

## Non-goals / promises we will NOT make

- Not a cellular replacement.
- Not life-safety-grade. No guaranteed delivery, ever, least of all in emergencies.
- Not a global messenger. Local resilience only.

## Open MVP questions (resolve before build, not in this doc)

- Exact target festival (date/size/location) — sharpens density math + zone definitions.
- App stack (React Native vs native) — affects how much iOS background BLE we can squeeze.
- Embedded-wallet vendor.
- Launch token model (see TOKEN.md flag).
