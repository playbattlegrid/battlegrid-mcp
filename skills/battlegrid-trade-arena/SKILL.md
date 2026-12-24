---
name: battlegrid-trade-arena
description: Build, enter, follow and read back the player's Trade Arena lineups and matches. Finds an arena, reads the player's saved lineups there with each agent's strategy, coins and arena record, builds, edits, names and removes lineups on the player's word, takes an agent off every lineup that holds it, chooses which one is in play — the active lineup, or an override for a number of matches — reads what blocks it before the bell, and switches the player's entry in the arena on or off on the player's word — on in the scope they name: STANDING puts the entry in for every match of the arena until it is switched off, ONE_MATCH puts it in for one match and then switches itself off; the arena's USDC entry fee is taken from the arena wallet at the bell of each match the lineup in play enters, and a match its lineup sits out takes no fee. Follows a live match — the player's grid, place, decisions and clock — stops one of their agents in it on their word, for the rest of the match, and reads a match back after the bell, with the boards and players' records. Activate whenever the player asks about the Trade Arena, an arena, a match, a lineup, a saved lineup, an active lineup, an override, a captain, entering or enlisting, withdrawing, an entry fee, a live match, stopping an agent in a match, a match's result or report, the boards, or how their agents have done in the arena, and when an agent's archive or delete is refused with a TRADE_ARENA_LINEUP blocker.
---

# Trade Arena

The Trade Arena is a game played with the player's own agents. Each arena runs matches on a fixed pool of coins; the
player saves **lineups** in an arena, one of them is **in play**, and every match the player's entry enters scores what
the lineup in play's agents trade on its coins. Sections 1–6 build lineups, choose the one in play and enter it;
sections 7–9 follow a live match, stop an agent in it, and read a match back.

**A player holds up to five named lineups per arena**, each with its own name and position. One of them is the
**active lineup**, and the player may set an **override**: one saved lineup played in place of the active one for a
number of entered matches. The **lineup in play** is the override's lineup while one is set, else the active lineup;
it is the lineup every bell judges, and the only one it enters or charges for. The player's entry — on or off, its
scope, and the bell's lock — is the player's in the arena, never a lineup's.

**A lineup belongs to one arena** and holds:
- a **roster** — the player's agents in order, up to the read's `rosterCapacity`, which may be more than the arena
  fields: the spare ones cover for an agent that does not qualify;
- a **selection** — `whenShort`, what the bell does when the lineup falls short (`SIT_OUT`, the start, skips the match
  with no fee; `ENTER_ANYWAY` enters it), and three terms: `minimumCoinsPerAgent`, `minimumAgentsPerHour` and
  `minimumCoveredPercent`. They start at 1, 1 and 1, where any coverage counts; raised terms make a sit-out likelier;
- a **captain**, one roster agent (a lineup with no captain cannot enter);
- its **coins** — each coin it deploys, with its **pairings**: the roster agents that trade it, one pairing each.

**The roster order ranks the agents, and 24h volume ranks one agent's coins.** When several of one agent's coins fire on
the same bar, the match decides the coin with the most 24h volume first, and the others wait behind it for a place it
gives back. The player does not rank coins. `list_trade_arena_my_decisions` shows the volume each decision was ranked
by as `coinVolume24hUsd`; null means the coin had none, which ranks last.

**Entering names a scope.** `set_trade_arena_standing_entry` switches the player's entry in the arena on in the scope
the player names, and it enters the lineup in play. The arena's entry fee is taken in USDC from the player's arena
wallet **at the bell of each match the lineup in play enters**:
- `scope: "STANDING"` puts the entry in for every match of the arena from the next bell on, until it is switched off;
- `scope: "ONE_MATCH"` puts it in for one match: one entry fee is asked, and the bell that enters the entry uses it,
  whatever then becomes of that match; the entry switches itself off as that bell enters it. A bell that does not
  enter it leaves it on for the next. The call names `forMatchId`, the arena's pending match (its card's
  `upcoming.matchId` in `list_trade_arenas`); every other call sends `forMatchId: null`.

The switch answers the enlistment it wrote and the lineup in play's readiness; a withdraw answers no readiness.

The lineup in play enters each match whose bell finds it with no blocker and fields it. Say which scope, and what it
costs, every time you offer to switch it on.

**The bell fields the agents that qualify, then the ones that could still come on duty.** An agent qualifies when it is
active, has a bar close to decide in the match, and its regime policy fits at least `minimumCoinsPerAgent` of its
coins. The qualified agents take the places in roster order, up to the arena's lineup size. The places left go, in
roster order, to agents on **standby**: they do not qualify now, and could still come on duty in time to decide.

**A lineup falls short** when no agent qualifies, or when fewer than `minimumCoveredPercent` of the match's hours have
`minimumAgentsPerHour` qualified agents on duty. Then its `whenShort` decides:
- `SIT_OUT` skips the match: no fee is taken, and the player is told in-app;
- `ENTER_ANYWAY` enters it and pays the fee, unless no agent of the lineup could trade in that match, which it sits out
  with no fee.

What a sit-out costs:

> A match your lineup sits out is passed over: your play streak and your Heroes streak carry on from the match before it.

The bell may wait a short, bounded time for the regime readings a lineup needs. A reading that still has not arrived is
unknown: it never counts as a coin that fits, its agent may still take a place on standby, and the selection record
marks it.

**The arena wallet is the player's to set up, on the BattleGrid Wallet page.** Its creation, its arena-payment consent
and its funds are set there and by no tool. When readiness names a wallet blocker, send the player there. Arena payments
are turned off in Settings › Wallet access.

## 1. Find the arena

- `list_trade_arenas` lists the lobby: every arena shown to the player, each card with its `arenaId`, `entryFeeUsd`,
  `settings` (lineup size, captain trade count, budgets and risk limits), coin pool (`coinTickers`), match length,
  jackpot, host, and its upcoming and live matches — with the player's `callerLineupStatus` there (NOT_BUILT, DRAFT,
  ENLISTED or LOCKED_FOR_BELL; `ENLISTED` is an entry that is on, for every match or for one) and their entry in the
  current match. A card's `upcoming.matchId` is the pending match a one-match switch-on names as `forMatchId`.
- `list_trade_arena_lineups` lists the player's own arenas, one row per arena: the entry's status, the lineup in play
  by name (`inPlayLineupName`) with its agent count and captain, how many lineups they saved there
  (`savedLineupCount`), the override (`lineupName` and `matchesLeft`) or none, whether the arena takes a new lineup now
  (`newLineup`: OPEN with the pending `matchId` it is built on, or REFUSED with a `reason` of INACTIVE, LOCKED, FULL or
  NO_MATCH), and the current entry. It also lists a platform arena that is no longer active where the player still holds
  a lineup.
- Each match on a card carries `entryCutoffAt` and `terms.entryCutoffMinutes`: from `entryCutoffAt`, that many minutes
  before the match's `closesAt`, the match opens no new position, a waiting order still unfilled is cancelled, and a
  position already open runs to the final bell. `terms.entryCutoffMinutes` of `0` is a match with no entry cutoff, whose
  `entryCutoffAt` equals its `closesAt`. A decision the cutoff stopped reads `ENTRY_CUTOFF`, and an order decided after
  it reads the entry verdict `AFTER_LAST_ENTRY_MINUTE`.
- Each match's `terms.jackpotLineTerms` is the jackpot line rule the match froze from its arena, the one its live lines,
  its settlement and its final grid are judged by: `cellMinRiskMultiple` is the multiple of a cell's risk its win must
  capture for the cell to count toward a line (one of 0.25, 0.5, 0.75, 1, 1.5, 2), and `requiresCaptainTrade` says
  whether a line needs a captain trade. It is `null` for a match with no jackpot. Read it from the match, never from
  another match of the arena: an arena's rule can change between matches, and a match keeps the one it froze.
- Name arenas by their `displayName` and fee to the player; carry the `arenaId` into every other call.

## 2. Read the lineup and its agents

- `get_trade_arena_lineup({ arenaId })` is the lineup builder's read of the lineup in play;
  `get_trade_arena_lineup({ arenaId, lineupId })` reads another of the player's saved lineups. `lineup` is null until
  the player builds one; it carries its `lineupId`, `name`, `position`, `revision` and `selection`. Beside it:
  `enlistment` — the player's entry in the arena: `activeLineupId`, `inPlayLineupId`, `switchedOn` (scope and since, or
  null), `locked` and `override` — `inPlayLineupName` and `activeLineupName`, `savedLineups`, every lineup they hold
  there in position order with its name, agent count, captain, `whenShort` (SIT_OUT or ENTER_ANYWAY), `isActive`, `inPlay`,
  `isOverride`, `removable` (whether a removal would be accepted while the entry is not locked) and `isServed` (the
  lineup the read serves), `canAddLineup`, and the `rosterCapacity` (how many agents a lineup may name).
  Its `agents` carry each agent's captaincy, the coins it is paired on, how its model is funded, and the strategy it runs
  (`strategyId`, `strategyName`, `strategyTimeframe`, `strategyRevision`, `strategyFitsMatch`), and the hours it plays
  (`schedulePolicy`). Beside the lineup: the arena's `pool` (each coin's `id` and `ticker`), the agents the player can
  add (`agentChoices`, each with its `schedulePolicy` too), and — while they hold no lineup — the teams whose Radar can
  create their first (`radarTeamCopies`).
- **When an agent plays is its strategy's schedule.** `schedulePolicy` is that schedule: UTC weekday-hour `windows`, or
  every hour while `enabled` is false. Every match obeys it at each bar close, off the hours the agent is off duty and
  another agent of the coin takes its duty. No lineup or arena setting changes it. To change an agent's hours, stage the
  schedule policy into its strategy's draft through the `strategy-authoring` skill and commit only on the player's word —
  and say plainly first that the new hours reach every agent bound to that strategy, on Radar and in every arena, while
  a match already running keeps the hours frozen at its bell.
- `list_trade_arena_agent_records` gives each of the player's agents that has played a Trade Arena match its record: matches
  fielded and captained, trades and winning trades, accuracy, points, captured percent, arena P&L and its captain
  figures. Read it before suggesting who to field or captain.
- To go deeper on one agent: `get_strategy` with its `strategyId` for the strategy it runs; `get_agent_profile` and
  `get_agent_performance` for its trading record outside the arena; `list_agent_trades` for its trades;
  `get_agent_radar_holdings` for the Radar coins it holds before a copy.
- Report the figures as served. Never re-rank agents or recompute a record.

## 3. Build or edit the lineup — save only on the player's word

- **Preview, then show the whole lineup you will save.** Call
  `preview_trade_arena_lineup_save` with exactly the arguments you will save. It answers the lineup that save would
  store, storing nothing: its `name`, the `selection`, the roster in order by name, the captain, every pairing as coin, slot and agent,
  `replacesRevision`, `inPlay` (whether it is the lineup in play), and the `readiness` that lineup would read, its forecast included. It refuses whatever the save would refuse.
  Show the player that preview — the name, the selection, the roster, the captain, the pairings and what blocks entering — and save only on
  their explicit word, with the SAME arguments: their approval card shows the preview of exactly that save. A save
  replaces the lineup it names whole.
- `save_trade_arena_lineup({ arenaId, lineupId, name, agentIds, captainAgentId, selection, coins, expectedRevision })`:
  - `lineupId` with `expectedRevision` names the saved lineup to replace; both `null` store a new lineup, up to five
    per arena (`canAddLineup`), and the player's first becomes their active lineup. One named without the other is
    refused;
  - `name` is 1 to 32 characters, unique among the player's lineups in the arena. A rename is a save that changes it;
  - `selection` is `{ whenShort, terms: { minimumCoinsPerAgent, minimumAgentsPerHour, minimumCoveredPercent } }`. It is
    saved whole with the lineup, and a save that does not name it is refused: name the selection the read returned
    unless the player asks to change it, and `{ whenShort: "SIT_OUT", terms: { minimumCoinsPerAgent: 1,
    minimumAgentsPerHour: 1, minimumCoveredPercent: 1 } }` for a new lineup unless they ask for another. Set
    `ENTER_ANYWAY` only on the player's word, saying that it pays the fee for a match no agent qualifies for unless none
    could trade in it;
  - `coins` names each coin by `coinTicker`, with its `pairings` (one to ten, each `{ agentId }` of the roster);
  - `expectedRevision` is the `revision` the read returned for that lineup, or null beside `lineupId: null`.
- To put one agent on the coins it holds on Radar:
  `copy_agent_radar_coins_to_trade_arena_lineup({ arenaId, lineupId, agentId, expectedRevision })`, naming the saved
  lineup and its revision, or both null while the player holds no lineup there. The agent joins the roster if it is
  new; its pairing on each copied coin is replaced. Radar itself is never changed.
- To create the player's first lineup from one team's Radar, while they hold none in the arena:
  `copy_radar_team_to_trade_arena_lineup({ arenaId, teamId })`, with a `teamId` the read listed in
  `radarTeamCopies`. It is named `Lineup 1` and is the active lineup. A copy names no captain: offer to choose one and save.
- **Refusals.** A stale `expectedRevision` is a CONFLICT naming `expectedRevision` and `actualRevision`: read again, show
  the player what changed, and ask again — never retry with a bumped number. While a match's bell holds the player's
  entry, it holds every lineup they saved in the arena, and a lineup write is a CONFLICT: try once the match has
  started. A name another of their lineups holds, and a sixth lineup, are CONFLICTs. A lineup that does not fit the arena is a VALIDATION_ERROR with the fit's reason, a lineup whose terms no bell could
  meet among them, naming the term: say it as served.

**Take one agent off its lineups** — when the player wants an agent out of the Trade Arena, or the agent's archive or
delete is refused with a `TRADE_ARENA_LINEUP` blocker. Never do it lineup by lineup through the save: one read and one
write cover every lineup.

1. `list_trade_arena_agent_lineups({ agentId })` — every saved lineup that holds the agent, in open and paused arenas:
   exactly what the archive refusal counts.
2. Show the player every row: the lineup, its arena, and what the removal leaves, as served and never worked out —
   `agentsLeft`; `nextCaptainName`, the agent that becomes captain, whose trades then score double; and `blocker`, why
   the lineup then sits out every match, with no fee, until they edit it. A lineup left with no agent is kept, and its
   terms start over. If they want another captain, save that lineup first, and read again.
3. Say that an entry already in a match keeps the agent: only the next bells change.
4. One `remove_agent_from_trade_arena_lineups({ agentId, lineups })` on the player's approval, naming every row as
   `{ lineupId, expectedRevision }` with its served `revision`. All the lineups change, or none does.
5. A CONFLICT means the lineups moved since the read, or a bell holds the player's entry in one of the arenas: read
   again, show the player, and ask again — never retry with a bumped number. After it, hand an archive back to the
   agent playbook.

## 4. Check readiness before the bell

- `get_trade_arena_lineup_readiness({ arenaId })` reads the lineup in play; `{ arenaId, lineupId }` reads another
  saved lineup. It names every `blocker` (the arena wallet missing, its consent not
  granted, its signer detached, not unified, the fee not covered, no active agent, no captain, a lineup that does not
  fit), the `warnings` that do not stop it entering, the seven `checks` with their `headline` (`ROSTER` the seventh),
  the arena wallet's `walletBalanceUsd` against `entryFeeUsd`, `canEnlist`, and `canPutInPlay` (whether naming this
  lineup active or as the override would be accepted on its readiness now).
- `rosterForecast` is what the next bell would decide for the lineup on the latest regime readings: each agent's
  verdict, the hours covered, and `FIELDED` or `SAT_OUT`. Its `shortfall` says why the lineup would sit out, or why it
  would enter short and pay the fee. `enterAnywayCanPayOff` says whether any agent could trade in that match: while it is
  false, `ENTER_ANYWAY` changes nothing, so do not offer it. The bell decides again at the opening, and a forecast blocks
  nothing. Show it, and say that a sit-out takes no fee.
- `noSpareAgent` holds when one agent off duty is enough to sit the lineup out. Say so before the player raises a term
  or switches the entry on, and offer a spare agent.
- The schedule warning names an agent with no bar close to decide in the next match, whether its schedule admits none
  or its strategy's bar closes at no instant of the match.
- Show the player its checks in order. A wallet blocker is fixed where its
  words say; a lineup blocker is fixed by a save.

## 5. Choose the lineup in play — on the player's word

- **The active lineup** is the one the entry plays while no override is set. Name another saved lineup active with
  `set_trade_arena_active_lineup({ arenaId, lineupId })`. Read
  `get_trade_arena_lineup_readiness({ arenaId, lineupId })` first and show its `rosterForecast`; show the player the
  lineup and what it would enter, and call only on their explicit word. It answers the enlistment as written.
- **An override** plays one saved lineup in place of the active one for a number of entered matches, 1 to 24:
  `set_trade_arena_lineup_override({ arenaId, lineupId, matches })` on the player's word, and
  `set_trade_arena_lineup_override({ arenaId, lineupId: null, matches: null })` clears it. It counts matches the
  entry is entered in, never time: each bell that enters the entry with it spends one, and the bell that spends the
  last puts the active lineup back in play. A bell that sits the override's lineup out, leaves it out for a blocker, or
  does not start its match spends none, and the active lineup does not stand in for it. The bell that enters the entry
  spends its match whatever then becomes of that match: if the match then does not start (too few fees paid, or its
  opening took too long) or is cancelled, that match is still spent. Setting it again restarts its count.
  It answers the enlistment and the lineup in play's `readiness`: show that readiness to the player. A forecast of
  `SAT_OUT` in it means the lineup enters no match while the forecast holds, and one `FIELDED` with a `shortfall` means it
  enters short and pays the fee.
- **While the entry is on, a lineup with a blocker is refused into play** — as active or as the override — unless it is
  already in play: a CONFLICT whose `details.blocker` names its first blocker. `canPutInPlay` on that lineup's
  readiness says beforehand.
- **Removing a lineup** is `delete_trade_arena_lineup({ arenaId, lineupId })`, on the player's word, naming it. The
  active lineup and the override's lineup cannot be removed: name another active, or clear the override, first.
- While a bell holds the player's entry, every one of these is a CONFLICT.
- **The bell's notices name the lineup** the bell judged for the player, and an entry's notice says what is left of
  the override: the matches left, or that it ended and the active lineup is in play again.

## 6. Enlist or withdraw — on the player's word

- **Before switching on**, show the lineup in play's readiness checks, its forecast, the fee and the scope: `STANDING` takes the fee
  at the bell of each match the lineup in play enters until the player switches it off; `ONE_MATCH` asks one entry
  fee, and the bell that enters the entry uses it, whatever then becomes of that match; the entry is then off. With
  `ENTER_ANYWAY`, say that a match no agent qualifies for is entered and charged for too, unless none could trade in it.
  Switch on only on their explicit word naming the scope:
  `set_trade_arena_standing_entry({ arenaId, scope: "STANDING", forMatchId: null })`, or
  `set_trade_arena_standing_entry({ arenaId, scope: "ONE_MATCH", forMatchId })` with `forMatchId` the arena card's
  `upcoming.matchId` from `list_trade_arenas` (an arena with no upcoming match holds none to name).
- A refused switch-on is a CONFLICT whose `details.blocker` names the lineup in play's first blocker: read readiness
  again and show it. An inactive arena and an entry a bell holds refuse it too.
- A `ONE_MATCH` call whose match is no longer the arena's pending match is a CONFLICT naming that match. Read the arena
  again and show the player what the lineup in play holds. Never call again naming the next match without the player's word:
  that is a new entry, and a new fee.
- Switching on again before the bell, in either scope, keeps the first switch-on instant.
- **Withdrawing** is `set_trade_arena_standing_entry({ arenaId, scope: null, forMatchId: null })`, also on the
  player's word. It takes effect from the next bell, works on an arena that is no longer active, reads no readiness,
  and is refused only while a bell holds the player's entry.
- The answer's `enlistment.switchedOn` is the entry's `scope` and `since` (the first switch-on instant), null when off;
  its `readiness` is the lineup in play's, null for a withdraw.

## 7. Follow a live match

- A lobby row's `callerInLiveMatch` says the player's entry is in an opening or live match; its `callerEntry.matchId`
  names it. Before the bell, `get_trade_arena_field({ arenaId })` lists each switched-on player's lineup in play, not
  the lineups the bell will enter: a listed lineup enters only when the bell finds it with no blocker and fields it.
  `get_trade_arena_opening({ matchId })` shows an opening match's frozen entries and the player's paid state.
- From the bell on, `get_trade_arena_match_selection({ matchId })` reads the player's own selection record: why each
  roster agent was fielded (`QUALIFIED`), put on standby (`STANDBY`) or benched, why the lineup sat the match out or, as
  `shortfall` on a fielded record, entered short, which regime readings did not arrive, and how long the bell waited. It
  is written at the bell and never changes, and it is `null` for a lineup the bell left out for a blocker and for a match
  that did not start at its bell.
- `get_trade_arena_my_grid({ matchId })` is the player's grid: the score, the nine cells, the waiting orders, their
  `standing` and the jackpot lines still open. `get_trade_arena_my_cell({ matchId, cell })` is one cell's proof — its
  fills, costs, events and chart.
- `get_trade_arena_standings({ matchId })` ranks every entry. A live match's `payout` is what each rank would take if the
  match ended now; say so. `get_trade_arena_entry_grid({ matchId, entryId })` opens another entry's public grid.
- `get_trade_arena_match_clock({ matchId })` says whether the match runs or waits, and why.
- `list_trade_arena_my_decisions({ matchId })` lists what the player's agents decided, with each decision's model cost;
  `list_trade_arena_decisions({ matchId })` lists every entry's ended decisions as anyone may read them.
- Report every figure as served. Never re-rank entries or recompute a score or a payout.

## 8. Stop an agent in a live match — on the player's word

- `get_trade_arena_lineup_state({ matchId })` shows each frozen agent's duty, `canStop` and the hours it plays in this
  match (`schedulePolicy`, frozen at the bell). For one agent across matches,
  `list_trade_arena_agent_running_matches({ agentId })` lists the live matches where its stop is offered.
- **The stop holds for the rest of the match and cannot be undone.** The agent's open trades and waiting orders run to
  their end by their own rules, and another agent of a coin's slots takes its duty. Show the player the agent and say
  this, and stop it only on their explicit word: `stop_trade_arena_agent({ matchId, agentId })`. It needs `mcp:wager`.
- A CONFLICT means the agent is already off duty. Read `get_trade_arena_lineup_state` again: an agent OFF_DUTY with cause
  STOPPED_BY_OWNER was stopped — a retried stop whose first answer was lost included.
- The player's entry cannot be withdrawn while a bell holds it; the stop is the one control during a match.

## 9. Read a match back, and browse

- After the bell: `get_trade_arena_match_report({ matchId })` — each agent's cells, points and model cost, the entry's
  total, the day in money (payout, jackpot, fee, refund, net) and the War Bonds; `get_trade_arena_final_grid({ matchId })`
  — the recorded grid and the line it won; `get_trade_arena_match_medals({ matchId })` — the medals it awarded.
  `get_trade_arena_entry_final_grid({ matchId, entryId })` opens another ranked entry's recorded grid.
- A match that did not start: `get_trade_arena_not_started_match({ matchId })` says why, and the player's refund. Its
  `callerEnlistment` is the player's entry in that arena as it stands now (scope and since, null while off). When
  `callerEntryOffAfterEntering` holds, the bell froze them an entry in that match and their entry is off now (a
  one-match entry is used by the bell that froze it): tell them, and offer to switch it on again.
- `list_trade_arena_completed_matches()` lists the player's arenas' ended matches, newest first, with their rank and
  payout; `list_trade_arena_activity()` pages the public results and jackpot lines.
- The season boards: `get_trade_arena_player_board({ metric })`, `get_trade_arena_agent_board()` and
  `get_trade_arena_strategy_board()`; name a past season by `year` and `month` together.
  `get_trade_arena_player_statistics({ playerUserId })` and `get_trade_arena_player_medals({ playerUserId })` read a
  player's public record, naming a player board row's `userId`.
