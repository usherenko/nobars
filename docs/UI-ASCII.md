# UI — ASCII Wireframes

Low-fi mockups of the 5 core screens (UX.md) + the off-chain/on-chain boundary. Dark cypherpunk-but-friendly; the **bars fill from people, not towers**. An interactive version of the radar + Solana settlement lives in [`/demo/index.html`](../demo/index.html) — open it in a browser.

```
        ▁▃▅▇  N o B a r s  ▇▅▃▁      $BAR0 · bar0
        no towers · no bars · still connected
```

---

## 0. The boundary (the whole architecture in one picture)

Messages never touch the chain. Solana only settles receipts → $BAR0.

```
   OFF-CHAIN  ·  the mesh (ms latency, no internet)   │   ON-CHAIN · Solana (async, batched)
   ────────────────────────────────────────────────  │  ──────────────────────────────────
                                                      │
     @you ──*── ◉ ──*── ◉ ──*── ◉ recipient          │      ┌─────────────────────────┐
       │  encrypted, store-and-forward, TTL/dedupe    │      │  epoch #007 · MAINSTAGE │
       │                                              │      │  pending receipts: 23   │
     each honest hop mints a SIGNED RECEIPT ……………………………▶│  merkle root 0x9f3a..e1  │
       (recipient signs "I got packet X")             │      │        │ batch (1 tx)    │
                                                      │      │        ▼                │
     challenge packets (indistinguishable) catch      │      │  23 payouts settled     │
     lazy relays → earn 0, rep slashed                │      │  $BAR0 → claimable      │
                                                      │      └─────────────────────────┘
   message latency: ms, fully offline   ───────────── │ ──── settlement latency: 1 epoch, needs net
```

---

## 1. Onboarding  ·  first message < 30s, no internet, no seed phrase

```
┌──────────────────────────────────┐     ┌──────────────────────────────────┐
│  ▁▃▅▇ NoBars                     │     │  pick a handle                    │
│                                  │     │                                   │
│  turn on Bluetooth & Wi-Fi to    │     │   ┌────────────────────────────┐  │
│  find people nearby.             │ ──▶ │   │ raver_                     │  │
│                                  │     │   └────────────────────────────┘  │
│   ░░░░░  scanning the crowd…     │     │   pick an emoji:  🛰  🔥  👽  🌙   │
│                                  │     │                                   │
│        [  turn on  ]             │     │   no email · no phone · no seed   │
│                                  │     │        [  enter the mesh  ]       │
└──────────────────────────────────┘     └──────────────────────────────────┘
       (a $BAR0 wallet is created silently in the background — you'll see "points")
```

---

## 2. Mesh radar  ·  the home screen  ·  bars fill from the crowd

```
┌──────────────────────────────────────────────┐
│  ◂ MAINSTAGE        SIGNAL ▇▇▇▇░  (4/5)  ⚙   │
│  ┌────────────────────────────────────────┐  │
│  │            o          ·◉·                │  │   @  = you
│  │        ·    ·    ·   *                   │  │   ◉  = in range
│  │   ◉·······@·······◉·····*·····◉          │  │   o  = far peer
│  │        *    ·         ·     ·            │  │   *  = a message
│  │            ◉      o        ·             │  │        hopping now
│  └────────────────────────────────────────┘  │
│   12 phones near you — not a single tower     │
│   earned today  4.20 $BAR0   ·  served 11     │
│  ┌──────────┬──────────┬──────────┬───────┐  │
│  │  radar▣  │   chat   │  wallet  │  node │  │
│  └──────────┴──────────┴──────────┴───────┘  │
└──────────────────────────────────────────────┘
```

---

## 3. Chat  ·  rooms + DMs, honest about store-and-forward

```
┌──────────────────────────────────────────────┐
│  ◂ # mainstage-crew            14 here  ▣     │
│ ────────────────────────────────────────────  │
│  zara   meet at the food trucks?              │
│           ↳ carried by 3 relays · delivered   │
│                                               │
│  you     omw, signal's dead lol     queued…   │
│  you     omw, signal's dead lol     ✓ relayed │
│                                               │
│  ◍ broadcast · "lost phone near stage B"      │
│ ────────────────────────────────────────────  │
│  [ type a message ……………………………… ]   ➤         │
│   delivered over the mesh · no internet used  │
└──────────────────────────────────────────────┘
```

---

## 4. Wallet / $BAR0  ·  reads as "points", the share-card lives here

```
┌──────────────────────────────────┐     ╔══════════════════════════════════╗
│  ◂ your $BAR0            ▣        │     ║       I  WAS  INFRASTRUCTURE      ║
│                                  │     ║                                  ║
│   balance      12.40             │     ║    signal  ▇▇▇▇░  (4/5)          ║
│   claimable     4.20  [ claim ]  │ ──▶ ║    messages carried     142      ║
│   pending       0.85  off-chain  │     ║    people served         63      ║
│                                  │     ║    $BAR0 earned       17.45      ║
│   ▸ spend on priority delivery   │     ║                                  ║
│   ▸ pop-up room (premium)        │     ║     "you were the cell tower"    ║
│   ▸ export to self-custody       │     ║       NoBars · $BAR0 · bar0      ║
│   ─────────────────────────────  │     ╚══════════════════════════════════╝
│   these are real tokens. learn ▸ │        [  share this  ]   ← the meme loop
└──────────────────────────────────┘
```

---

## 5. Node operator  ·  shows verified deliveries, not raw packets

```
┌──────────────────────────────────────────────┐
│  ◂ node · cNFT #0421                  ▣       │
│  zone MAINSTAGE        rep ▇▇▇▇░   stake 50   │
│ ────────────────────────────────────────────  │
│  verified unique deliveries     1,284         │
│  people served                    412         │
│  challenge-pass rate            99.2 %  ✓      │
│  geo-usefulness  ×1.3  (underserved edge)     │
│ ────────────────────────────────────────────  │
│  epoch #007  ▕▓▓▓▓▓▓░░░░▏  settling in 41s    │
│  this epoch → 38 receipts → 6.10 $BAR0        │
│     │ batch (merkle 0x9f3a..) → 1 Solana tx   │
│     ▼                                         │
│  claimable  18.90 $BAR0   [ claim ]           │
└──────────────────────────────────────────────┘
```

---

## 6. Disaster beacon  ·  opt-in, best-effort, NEVER implies safety

```
┌──────────────────────────────────────────────┐
│  ◂ presence beacon                    ▣       │
│ ────────────────────────────────────────────  │
│  ⚠  BEST-EFFORT ONLY. NoBars is not a 911     │
│     replacement and does NOT guarantee        │
│     delivery. This is social presence.        │
│ ────────────────────────────────────────────  │
│      [  ◉  I'm here / I'm safe  ]             │
│                                               │
│   broadcasts to people in mesh range only.    │
│   seen by 7 nearby · 0 guaranteed.            │
│                                               │
│   ▸ offline identity card                     │
└──────────────────────────────────────────────┘
```

---

### Legend
`@` you · `◉` peer in range · `o` far peer · `x` lazy/dropping relay · `*` message in flight · `?` challenge packet · `$` farm-traffic · `·` mesh link · `▇/░` signal & reputation bars.
