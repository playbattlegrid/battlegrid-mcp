---
name: battlegrid-trade-arena
description: Build, inspect and enter the player's Trade Arena lineups. Finds an arena, reads the player's lineup with each agent's strategy, coins and arena record, builds or edits the lineup and saves it on the player's word, reads what blocks it before the bell, and switches its standing entry on or off on the player's word — switching on enters every match of the arena, and the arena's USDC entry fee is taken from the arena wallet at each match's bell until it is switched off. Activate whenever the player asks about the Trade Arena, an arena, a match, a lineup, a captain, entering or enlisting, withdrawing, an entry fee, or how their agents have done in the arena.
---

# Trade Arena

The Trade Arena is a game played with the player's own agents. Each arena runs matches on a fixed pool of coins; the
player fields a **lineup** in an arena, and every match the lineup enters scores what its agents trade on its coins.

**A lineup belongs to one arena** and holds:
- a **roster** — the player's agents in order, at most the arena's lineup size;
- a **captain**, one roster agent (a lineup with no captain cannot enter);
- its **coins** — each coin it deploys, with its **pairings**: a roster agent and that agent's conviction bar
  (`minConviction` from 0 to 1, or null for the agent's own);
- its **coin order** — every coin of the arena's pool, each once, ranked.

**Entering is a standing switch, not a ticket.** `set_trade_arena_standing_entry` with `enlisted: true` enters
**every** match of the arena from the next bell on, and the arena's entry fee is taken in USDC from the player's arena
wallet **at each match's bell** until the switch is off. Say this every time you offer to switch it on. There is no
one-match entry.

**The arena wallet is the player's to set up, on the BattleGrid Wallet page.** Its creation, its arena-payment consent
and its funds are set there and by no tool. When readiness names a wallet blocker, send the player there.

## 1. Find the arena

- `list_trade_arenas` lists the lobby: every arena shown to the player, each card with its `arenaId`, `entryFeeUsd`,
  `settings` (lineup size, captain trade count, budgets and risk limits), coin pool (`coinTickers`), match length,
  jackpot, host, and its upcoming and live matches — with the player's `callerLineupStatus` there (NOT_BUILT, DRAFT,
  ENLISTED or LOCKED_FOR_BELL) and their entry in the current match.
- `list_trade_arena_lineups` lists the player's own lineups, one row per arena: status, agent count, captain and current
  entry. It also lists a platform arena that is no longer active where the player still holds a lineup.
- Name arenas by their `displayName` and fee to the player; carry the `arenaId` into every other call.

## 2. Read the lineup and its agents

- `get_trade_arena_lineup({ arenaId })` is the lineup builder's read. `lineup` is null until the player builds one.
  Its `agents` carry each agent's status, captaincy, the coins it is paired on, and the strategy it runs
  (`strategyId`, `strategyName`, `strategyTimeframe`, `strategyRevision`, `strategyFitsMatch`). Beside the lineup: the
  arena's `pool` (each coin's `id` and `ticker`), the agents the player can add (`agentChoices`), and — while they hold
  no lineup — the teams whose Radar can create one (`radarTeamCopies`).
- `list_trade_arena_agent_records` gives each of the player's agents that has played a Trade Arena match its record: matches
  fielded and captained, trades and winning trades, accuracy, points, captured percent, arena P&L and its captain
  figures. Read it before suggesting who to field or captain.
- To go deeper on one agent: `get_strategy` with its `strategyId` for the strategy it runs; `get_agent_profile` and
  `get_agent_performance` for its trading record outside the arena; `list_agent_trades` for its trades;
  `get_agent_radar_holdings` for the Radar coins it holds before a copy.
- Report the figures as served. Never re-rank agents or recompute a record.

## 3. Build or edit the lineup — save only on the player's word

- **Show the whole lineup you will save** — the roster in order, the captain, every coin with its agents and bars, and
  the coin order — and save only on the player's explicit word. A save replaces the lineup whole.
- `save_trade_arena_lineup({ arenaId, agentIds, captainAgentId, coins, coinOrder, expectedRevision })`:
  - `coins` names each coin by `coinTicker`, with its `pairings` (one to the lineup size, each `{ agentId, minConviction }`);
  - `coinOrder` names every pool coin, each once, by ticker. The read's `coinOrder` holds coin ids: map each to its
    ticker through the read's `pool`;
  - `expectedRevision` is the `revision` the read returned, or null when the player holds no lineup there.
- To put one agent on the coins it holds on Radar:
  `copy_agent_radar_coins_to_trade_arena_lineup({ arenaId, agentId, expectedRevision })`. The agent joins the roster
  if it is new; its pairing on each copied coin is replaced. Radar itself is never changed.
- To create a lineup from one team's Radar, while the player holds none in the arena:
  `copy_radar_team_to_trade_arena_lineup({ arenaId, teamId })`, with a `teamId` the read listed in
  `radarTeamCopies`. A copy names no captain: offer to choose one and save.
- **Refusals.** A stale `expectedRevision` is a CONFLICT naming `expectedRevision` and `actualRevision`: read again, show
  the player what changed, and ask again — never retry with a bumped number. A lineup a match's bell holds is a CONFLICT:
  try once the match has started. A lineup that does not fit the arena is a VALIDATION_ERROR with the fit's reason: say
  it as served.

## 4. Check readiness before the bell

- `get_trade_arena_lineup_readiness({ arenaId })` names every `blocker` (the arena wallet missing, its consent not
  granted, its signer detached, not unified, the fee not covered, no active agent, no captain, a lineup that does not
  fit), the `warnings` that do not stop it entering, the six `checks` with their `headline`, the arena wallet's
  `walletBalanceUsd` against `entryFeeUsd`, and `canEnlist`.
- Show the player its checks in order. A wallet blocker is fixed on the Wallet page; a lineup blocker is fixed by a save.

## 5. Enlist or withdraw — on the player's word

- **Before switching on**, show the readiness checks, the fee, and that it is taken at **every** match's bell until the
  player switches it off. Switch on only on their explicit word:
  `set_trade_arena_standing_entry({ arenaId, enlisted: true })`.
- A refused switch-on is a CONFLICT whose `details.blocker` names readiness's first blocker: read readiness again and
  show it. An inactive arena and a locked lineup refuse it too.
- **Withdrawing** is `set_trade_arena_standing_entry({ arenaId, enlisted: false })`, also on the player's word. It
  takes effect from the next bell, works on an arena that is no longer active, and is refused only while a bell holds
  the lineup.
- The receipt's `enlistedAt` is the switch-on instant, null when off.
