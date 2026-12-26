# BotArena — a replayable duel arena for autonomous bots

A complete, offline browser app in which autonomous bot strategies compete in
sealed-bid delivery-order duels. Watch a duel live, replay a loss order by
order, run a round-robin leaderboard, and compare two versions of your own bot
on identical tasks. No network requests, no build step, no accounts — points
only.

## How to open the app

Serve the `game/` folder with any static HTTP server and open it in desktop
Chrome, for example from this repository root:

```sh
node serve.ts        # serves game/ locally; open the printed address
```

`game/index.html` is a single self-contained file (markup, styles and the duel
engine); it also opens directly from disk. Everything runs locally and
deterministically.

## The duel rules (exactly as implemented)

- A duel has **exactly 30 delivery orders**. Each order needs **1–5 capacity
  units** and pays at most a **price ceiling of 8–28 points**.
- Each bot starts **each playing** with **24 capacity units**.
- On every order both bots see the order size, the price ceiling and their own
  remaining capacity. Each submits one hidden integer bid, or passes.
- A bid is valid only if it is **above the bot's cost (3 points per capacity
  unit)**, **not above the price ceiling**, and the bot has enough capacity.
- The **lowest valid bid wins**; the winner spends the capacity and earns
  **its own bid minus its cost**. On equal bids, **Seat A has fixed priority**
  (shown on screen). If no valid bid is made, the order goes to nobody.
- The same 30-order sequence is **played twice with the seats swapped**
  (capacity resets to 24 for the second playing). The higher total score wins
  the duel; equal totals are a draw.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play, pause, step
   forward and back through all 60 orders with both bids, the winner, capacity
   left and running score visible.
2. **Replay** — open any finished duel from its seed, step through every order
   (slider, prev/next), and read why each order was won or lost. The seed and
   the short FNV-1a hash of the duel log are shown large; a button re-runs the
   duel and verifies the log byte for byte.
3. **Leaderboard** — round-robin of all built-in bots, each pair in both seat
   orders, with wins, draws, losses, league points (3 per win, 1 per draw)
   and average score.
4. **Version comparison** — run bot version X and version Y against the same
   three opponents on the same seeds; see the score difference per opponent
   and the list of orders where the result changed.
5. **Developer page** — the bot interface, a parameter-based bot builder, and
   JSON export/import of a full duel log (imports are hash-checked).

Built-in deterministic bots: **Sprint** (bids low to win volume), **Marge**
(bids for margin), **Taktik** (adapts to remaining capacity and orders left),
**Zufall-fix** (seeded pseudo-random) and **Guardian** (small, rich orders
only). Versioned variants (Taktik/Sprint/Marge v1 and v2) ship for the
comparison screen.

## Determinism

The same seed and the same two bots always produce exactly the same duel log:
order generation and every bot derive randomness from the seed (mulberry32),
never from the clock. The seed and a short hash of the duel log are shown on
the Arena and Replay screens, and in screenshots 1 and 2.

## Bot interface

A bot is a JavaScript function or module with one method. It receives the
visible state and returns a bid or pass:

```js
const myBot = {
  id: "my-bot", name: "My Bot",
  bid(state) {
    // state = { seed, playing (1|2), orderIndex (0..29), ordersLeft,
    //           size (1..5), ceiling (8..28), cost (= 3 * size),
    //           capacityLeft, seat ("A"|"B") }
    if (state.capacityLeft < state.size) return null; // pass
    const bid = state.cost + 2;                       // integer points
    return bid <= state.ceiling ? bid : null;         // above cost,
  }                                                   // at/below ceiling
};
```

### How to add a bot

- **In the app:** Developer page → set name, margin share, max order size and
  capacity reserve → "Add bot to roster". It immediately appears in Arena,
  Replay and the Leaderboard.
- **In code:** add an object like `myBot` above to `BOT_ROSTER` in
  `game/index.html` (beside Sprint/Marge/Taktik/Zufall-fix/Guardian). For a
  versioned variant, add it to `BOT_VERSIONS` with a `base` naming the
  built-in it derives from. Keep it deterministic: derive any randomness from
  `state.seed`, as Zufall-fix does.

## Duel-log JSON export and import

Developer page → "Export current duel log (JSON)" downloads (and shows) the
full log: seed, both bots, the rules, the 30-order sequence, all 60 entries
(bids, winner, reason, capacity and score after each order), totals, orders
won, winner and the log hash. Paste a log back and "Import log → Replay"
recomputes its FNV-1a hash and refuses the import if it does not match.

## Repository layout

- `game/index.html` — the whole app (engine + five screens), offline.
- `screenshots/` — 1-arena, 2-replay, 3-leaderboard, 4-compare (real captures;
  seed and log hash readable in 1 and 2).
- `main.ts` — Node 22 entrypoint: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `buildDossier` from
  `vendor/makefun-game.ts` (vendored unchanged from the kit).
- `serve.ts` — tiny local static server for `game/` (development convenience).
- `shots.json` — the screenshot states (`?shot=…&seed=arena-42`).

Local check of the entrypoint: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## License

MIT — see `LICENSE`. No third-party libraries are used; the only vendored file
is make.fun's own `vendor/makefun-game.ts` from the competition kit.
