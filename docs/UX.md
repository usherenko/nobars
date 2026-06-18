# UX Design

The brand *is* the product hook. Lean on it everywhere.

---

## Brand identity

- **The metaphor:** the cell-signal **bars** icon — but the bars fill from **people and nodes around you, not towers.** "NoBars" → bars appear as the mesh strengthens. This is the entire visual system; it's also the meme.
- **Aesthetic:** dark, cypherpunk-but-friendly. Not intimidating crypto. Approachable for a 19-year-old at a festival; credible to the privacy crowd.
- **Voice / slogans:** "No towers. No bars. Still connected." · "Mining bandwidth, not blocks." · "Turn every phone into infrastructure." · "Proof of connection." · "You were the cell tower."

### The bars-fill system (the signature interaction)
A live signal-bars meter that fills based on **mesh strength around you** — in-range peer count, path diversity, and delivery success — *not* cellular signal. Empty bars when alone; bars climb as the crowd thickens. It appears on the radar, in the status bar, in the earnings card, and in the app icon's spirit. **Every filled-bars screenshot is a free ad** — design it to be screenshot-bait.

---

## Onboarding (zero crypto knowledge, < 30s, fully offline)

```
Launch ──▶ "Turn on Bluetooth & Wi-Fi to find people nearby"  (one tap)
       ──▶ pick a handle + emoji  (no email, no phone, no seed)
       ──▶ [silent: embedded seedless wallet created in background]
       ──▶ Mesh radar appears, bars start filling as peers show up
       ──▶ First message sendable immediately — no internet required
```

- **Wallet is invisible at first.** User sees **"points,"** never a seed phrase.
- **Crypto surfaces progressively:**
  1. *Day one:* you have "points" for relaying.
  2. *Later:* "these points are real $BARS — claim them."
  3. *Power user:* staking, node operation, export to self-custody.
- Self-custody is an **opt-in upgrade**, clearly explained when the user crosses a balance worth securing.

---

## The 5 core screens

### 1. Mesh radar / map — *the home screen*
- Live view of who and what is in range **right now**: people, named rooms, any relay nodes.
- The **bars-fill animation** as peers appear — the emotional core ("the network is the crowd").
- Tap a peer → DM; tap a room → join.
- Coarse relative positioning (proximity rings / RSSI), **never precise location** of others (privacy).

### 2. Chat
- **Local rooms** (event-wide + sub-rooms by stage/camp/crew), **friend-to-friend DMs**, **broadcast announcements**.
- Per-message delivery state: *queued → relayed → delivered* (honest about store-and-forward latency).
- A subtle "carried by N relays" hint on delivered messages — reinforces the mesh story without leaking the path.
- Join a room via QR / link / proximity.

### 3. Wallet / $BARS
- Reads as **"points"** until the user opts deeper. Balance, **earnings** ("you relayed N messages for M people → X $BARS"), spend on priority/premium.
- The **"I was infrastructure" earnings card** — a shareable, screenshot-optimized summary (bars filled, messages carried, people served, $BARS earned). The meme loop lives here.
- Progressive reveal of "this is a real token" → claim → export.

### 4. Node operator view (power users)
- For people running relays: **coverage served, receipts, stake, rewards, reputation.**
- Register device (cNFT), stake $BARS, watch challenge-pass rate + reputation trend.
- Honest dashboard: shows *verified unique deliveries*, not raw packet counts (mirrors the reward function).

### 5. Disaster mode (best-effort, clearly labeled)
- **Opt-in only.** Single feature in MVP: a best-effort **"I'm here / I'm safe" social beacon** within a room.
- **Persistent disclaimer:** *"Best-effort only. NoBars is not a 911 replacement and does not guarantee delivery."*
- Offline identity card. Hard SOS / emergency channels **deferred** until reliability is proven (DECISIONS §10.4). Marketing forbidden from implying guaranteed delivery.

---

## Privacy as a design constraint (non-negotiable)

- **Messaging identity ≠ wallet identity.** Ephemeral pairwise keys (Noise/Signal-style ratchet) for sessions; the wallet is for *value*, never for *who you talk to*. An observer must not be able to link them. (Protest/censorship are core use cases.)
- **Metadata minimization is a feature.** No precise locations of others, no social-graph leakage, no plaintext addresses on the wire (ARCHITECTURE.md).
- Rooms are derived keys held locally — no server knows who's in a room.

---

## The meme loop (growth engine, designed-in)

```
open app at festival ──▶ bars fill from the crowd ──▶ message your friends offline
        ──▶ earn $BARS for relaying ──▶ "I was infrastructure" card
        ──▶ screenshot/post ──▶ friends download ──▶ denser mesh ──▶ better bars ──▶ repeat
```

Every screen is built to feed this loop: the bars are screenshot-bait, the earnings card is share-bait, and "you were the cell tower" is the caption that writes itself.
