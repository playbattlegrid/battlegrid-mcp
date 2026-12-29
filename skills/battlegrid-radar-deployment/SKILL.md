---
name: battlegrid-radar-deployment
description: Deploy the player's agents to standing duty — Radar deployments, each one team's watch on one coin, that put every listed agent whose strategy's gates hold on duty and fire real trades at confirmed closes, including one agent onto several coins at once. Reads what is deployed now, stages a change into the player's draft, previews what it would actually resolve to, commits it only after the player has seen that preview, and un-deploys with the blast radius stated. Activate whenever the player wants an agent put on duty, wants to change or pause a deployment, asks what would fire right now or why nothing is firing, wants to stop a coin being traded automatically, or wants an agent taken off the radar — including when an archive or delete is refused for RADAR_DEPLOYED.
---

# Radar & Deployment

You are handing agents **standing authority**. A Radar policy lists a coin's agents in order, and puts
EVERY listed agent whose strategy's gates hold on duty at once — each agent's regime gate read at its
own regime timeframe, its schedule gate at the close of its own strategy bar — and fires real trades
at their confirmed closes with no further human action, at most one per deployment per pass, offered
in slot order.
Nobody is watching when it happens — which is why the player has to see what a policy resolves to
*before* it exists, not after.

**Deployments are the autonomous trading switches.** An agent has no trading mode of its own: it
trades a coin on its own only where a Radar policy puts it on duty, and an entry the player queues
needs no deployment.

**A Radar deployment is one team's watch on one coin.** Each team trades on its own wallet, so a coin
may be deployed once per team: Main's BTC and Swing's BTC are two deployments that sweep, fire, cool
down and hold positions independently — one position per team per coin. Every Radar tool names the
deployment with the coin's `coinTicker` **and** `teamId`; a `teamId` you omit addresses the player's **Main** team, so
on a coin deployed for another team always pass that team. `list_radar_deployments` rows carry each
deployment's `teamId` and `teamName`. The draft commit always names its team.

**A paper wallet is a team for Radar too.** Name its id from `get_account_state`'s `paperWallets` as `teamId` and
every Radar tool reads and writes that paper wallet's deployment; an agent on a paper wallet is deployed, listed and
withdrawn on it. `list_radar_deployments` reads one kind of wallets per call: with no `teamId` and no `accountKind` it
lists the player's wallets with money only; `accountKind: SIMULATED` lists every paper wallet's deployments, and a paper
wallet's id lists that one wallet's (a kind beside a `teamId` is refused). A question about every wallet takes one call
per kind: report the two answers apart and never sum them — each carries its own fleet summary and coin cap. The
player's paper wallets share one coin cap count, apart from their wallets'. A paper wallet's
deployment is scanned and fires as a wallet's does, and its trades are simulated on the wallet's account —
say so when you deploy one.

## The five failures this flow exists to prevent

1. **A write with no fresh preview.** *Cue: any `commit_radar_deployment_draft`,
   or `resume_radar_deployment`.* The preview is the only place the
   player sees which agents actually go on duty and why. → steps 2–3.
2. **A blind retry.** *Cue: a CONFLICT on a write.* Something moved under you — the stored policy,
   or the player's draft. Retrying overwrites an edit you never read. → step 3.
3. **Previewing one thing and writing another.** *Cue: the player adjusts a slot, its place or its
   bar after you previewed.* A preview vouches only for what it resolved. → step 2.
4. **A replacement that silently drops slots.** *Cue: a `SLOTS` axis staged over a deployed coin.* It is the COMPLETE ordered list: a slot you
   did not resend is deleted. → step 3.
5. **Answering "why isn't it firing?" by paging the journal.** *Cue: any question about why a
   deployed agent has been quiet — "is it working?", "it hasn't traded all day", "what's blocking
   it?".* `get_radar_activity_summary` now answers the whole question in one small call — which
   cause recurs, how often the pair qualified, and what just happened — so paging the journal for it
   tallies an aggregate the server already computed and re-derives a reading it already serves. The journal read is for ONE occurrence, or for more rows than the summary's ten.
   → step 5.

## Sequence

### 1. Resolve the target, then read current state

**Radar names a coin by the player's ticker, as `coinTicker`.** Pass the ticker or exchange symbol the
player said (`SOL`, `AAPL`, `kPEPE`), in any case; the server resolves it to the coin, so no coin-metadata
read is needed to find a radar coin. A coin the server cannot resolve is refused naming `coinTicker`: ask
the player which coin they mean. Every radar read serves the coin's `coinTicker` beside its `coinId`; pass
the `coinTicker` back. **Spell the coin the same way on every call of one flow** — above all on the draft
read and the commit, which the player's approval card pairs by that spelling: a commit spelled otherwise
still commits the draft, but its card shows no read to review.

Then read what exists:

- `get_radar_deployment` (one deployment: `coinTicker` and `teamId`) or `list_radar_deployments` (the fleet of one
  wallet kind, plus the platform `radarPaused` kill-switch — if that is set, say so up front: nothing will fire whatever you
  write). A `SCANNING` card whose reason is `ENTRIES_PAUSED` is the platform's **entry pause**: new
  entries are paused platform-wide while market data is missing across many coins. Say that up front
  too — the radar takes no new entry on any coin until it lifts, which it does by itself once the
  data is back, and nothing the player changes on a deployment clears it.
- **For Radar, also read the player's draft of the deployment** with `get_radar_deployment_draft`
  (`coinTicker` and `teamId`) — or `list_radar_deployment_drafts` when no deployment is named yet; each of
  its rows names its `teamId`, `coinId` and `coinTicker`. A row whose `coinTicker` is null is a draft of a
  coin removed from the catalog: it cannot be named here, and the player discards it from the radar
  landing. The player may be part-way through a
  change in their radar builder. **If a draft exists, say so** — what it holds, and when and from
  where it was last written — and propose against it rather than starting over beside it.

`get_regime_snapshot` / `get_regime_history` when a listed agent's regime gate is on.

If the question is *why did my radar agent not fire*, do not start from the journal — **go to step
5**, which reads state first and pattern second.

**In a conversation the radar builder hosts** — your context names the radar builder, a team and a coin's
ticker — the player's builder is open on that team's deployment of the coin whether or not a draft exists
yet. Stage every change into that deployment's draft, naming that `coinTicker` and that `teamId`; it lands
in their builder as a proposal. If your context says no ticker is listed for the coin, nothing can be
staged for it now: tell the player so. Their own Save
commits it; you may commit it yourself after the preview this flow requires, on their approval as
step 3 describes. The builder's state — its slots in order, and who is on duty now —
arrives as the turn's attached scope. An axis their form rewrote after your proposal is their answer:
propose it again only on their word.

### 2. Stage the change, then preview exactly what would be written

**Radar** — the change goes into the player's draft of the deployment, never straight to the policy.
Name the `coinTicker` and the `teamId` on every call below, spelled the same each time:

1. `stage_radar_deployment_draft` with `draftVersion` = the `version` you read (0 when there was
   no draft) and the draft's one axis, WHOLE: `SLOTS { slots }` — the complete ordered slot list, each
   slot exactly `{ agentId }`. The list's order is the coin's order: the first slot is
   place 1. Every listed agent whose strategy's gates hold is on duty, so the order decides only which
   agent is offered the deployment's one fire on a pass. An agent holds one slot in a deployment: a list naming an agent twice stages,
   and its commit is refused naming the agent. A Radar policy has **no timeframe**: each agent's regime
   gate is read at its own regime timeframe, which every slot reports as `agentRegimeTimeframe`
   (null while the agent's strategy cannot be read).
   Staging writes nothing live and shows the change in the player's builder as a proposal. A refusal
   naming the axis means the player changed it after your read: read again and propose against what
   they now have.
2. `get_radar_deployment_draft` — the draft as it now stands: its `draftVersion`, the
   `committedRevision` it would be published over (null for a team with no policy on the coin yet), the diff
   against the deployed policy, the `diagnostics` a commit would refuse, and the `impact` — who goes
   on duty, whether it trades once committed, and for a first deployment the coin cap
   (`admission.coinCapReached` true means the commit will be refused until a deployment is un-deployed;
   a coin deployed for two teams counts twice).
   Do not offer to commit a draft whose diagnostics carry an error: stage a fix.
   One error names an agent that is on as many coins as one agent can be on (below).
3. `preview_radar_resolution({ coinTicker, teamId, request: { kind: "DRAFT", draftVersion } })` at the version that
   read returned. It composes the draft over the deployed policy **exactly as the commit will write it**,
   and refuses a draft no longer at that version with `DRAFT_VERSION_MOVED`. Its
   `resolvesNow.dutyOutcomes` says, for each listed active agent, why it is or is not on duty
   (below).

**One agent can be on only so many coins at once.** The limit is a platform setting that applies on every plan,
apart from the plan's coin cap; an admin can change it, so read it where it is served —
`agentCoins.limit` on `preview_agent_radar_deploy`, or the refusal itself — and never quote a number from
memory. Paused coins count. An agent already past it keeps every coin it is on and trades them; it only cannot be
added to another. A save that adds no agent is never refused by it, so a reorder or taking an agent off
always works. To make room, take the agent off coins it no longer needs with `withdraw_agent_from_radar`,
or put a different agent on the new coin: ask the player which.

**One coin can hold only so many agents on a wallet.** This is a platform setting too, and an admin can change it. The
refusal states it — the draft read's `diagnostics`, a `REFUSED` coin of `preview_agent_radar_deploy`, or the commit — so
quote it from there and never from memory. The count is that wallet's deployment of the coin alone: the same coin on
another wallet has its own. A coin already past it keeps every agent and trades them; it only takes no new one until it is
below the limit. A save that adds no agent is never refused by it, so a reorder or taking agents off always works. To make
room, stage the coin's `SLOTS` with no more agents than the limit the refusal states, the new one counted: swapping one
agent for another is not enough on a coin past it. Ask the player which agents leave.

To try a slot set without touching the draft, preview `{ kind: "SLOTS", slots }` — it resolves
explicit slots and nothing can commit it.

**A Radar slot is an agent and its place in the order.** It carries no condition and no conviction bar.
When an agent is on duty is its strategy's: the strategy holds a regime policy and a schedule policy, each with
its own switch, authored on the strategy draft's `REGIME_POLICY` and `SCHEDULE_POLICY` axes. Pick the
construction from what the player asked for:

| The player wants the agent on duty… | Construction |
|---|---|
| always | list the agent in `SLOTS`; its strategy's regime policy and schedule policy are both off |
| only in named regimes | the regime policy of its strategy, on, listing those regimes |
| only in named hours and days | the schedule policy of its strategy, on, with a window listing those hours and days |
| in named regimes during named hours | both policies of its strategy, on |
| only when the others are out | a policy on its strategy that holds where the other agents' policies do not; no slot stands in for the others |

Say these whenever the player asks for one:

- **A policy is the strategy's, not the coin's.** It holds for every agent bound to the strategy, on every
  coin that lists one. Say so before a policy is changed for one coin's sake.
- **Every listed agent whose strategy's policies hold is on duty.** Nothing stands in when none is: the
  coin is idle with `OFF_DUTY`, or `COLD_REGIME` when an agent's regime policy is on and its
  reading has not landed.
- **The last slot in the order has no special standing.** It is on duty exactly as the first is, and is
  offered the fire after the agents ahead of it.
- **An agent whose strategy has both policies off trades the coin in every regime and at every hour.** A
  team holds one position per coin, so placed ahead in the order it can hold the coin's position ahead of
  the agents after it. A fire cooldown holds back only the agent that fired, never the agents after it.
  It still needs its own entry.
- **A close lost to another agent waits on the same bar.** While another agent's trade decision on the
  coin is running, a later agent whose close qualifies waits; if that decision ends without a trade
  inside the later agent's window, the later agent fires on that same bar. It reads `CLAIMED` only when
  its window runs out first.
- **One agent's coins on one bar are decided one at a time, the most 24h volume first.** The agent's other
  coins wait their turn, and at its turn a coin is asked its limits again: one the agent has no room for
  by then ends without a model call. A coin another agent's decision holds never holds the others up, and
  goes last if it comes free. A coin still waiting when the agent's next bar closes ends with
  `TURN_NOT_REACHED`; one past the agent's decisions for the hour ends with `HOURLY_FIRE_LIMIT_REACHED`.
  Neither costs a model call. Volume ranks one agent's coins only: which agent takes a coin is the order's.
- **A schedule is judged at the close of the agent's own strategy bar, in UTC.** An hour admits the bars
  of that timeframe that close in it. An agent joining duty decides nothing on the close it joins on, so
  the first close inside a window is not decided, and a daily strategy, which closes at 00:00 UTC only,
  is never on duty under a schedule that omits hour 0.

The `REGIME_POLICY` and `SCHEDULE_POLICY` axes, the market-hours presets that fill a schedule window and the
reading of how many of a strategy's bar closes a schedule lets an agent decide belong to the `strategy-authoring`
skill. This skill stages no policy: when the ask is a regime or an hours condition, tell the player the policy
is set on the agent's strategy and use `strategy-authoring` for it. A strategy revision that changes
either policy reaches the next resolve of every coin that lists one of its agents.

**Reading `resolvesNow.dutyOutcomes`.** One entry per listed ACTIVE agent, in slot order:
`{ agentId, duty: { regimePolicy, schedulePolicy, outcome: { regime, schedule } }, holds }`. `duty.regimePolicy`
and `duty.schedulePolicy` are the policies of the rule set the agent names, as judged. `outcome.regime` and
`outcome.schedule` say how each stood, and are null for a policy that is off, which is not judged. `holds` is the
judge's verdict — true exactly when every policy that is on is met — and is **not** whether the agent is on duty:
a paused deployment's policies can hold while no agent is on duty. Read on duty from `resolvesNow.onDuty`.
An agent that is not active has no entry, and neither has one whose `agentRegimeReadings` entry reads `UNREADABLE`: a
stored value of its strategy cannot be read, `axis` names the part, and it opens no trade until that part of the strategy
is saved again. Say so, and take the fix to `strategy-authoring`. Quote an outcome as served; never judge a policy yourself.

A strategy's `TRADING_SESSION` condition answers *which session is this bar in*, over fixed UTC windows;
a schedule policy answers *when may this agent trade* — the two are different questions, and a player
asking for one is not asking for the other.

When the ask maps to no single row, or a refusal rules out the construction the player asked for,
ask the player which construction they mean, naming the rows that fit — never stage one they did not
choose. Complete stage payloads are in `references/radar-stage-examples.md`.

**One agent onto several Radar coins** — when the player wants the same agent on more than one coin.
Never stage it coin by coin: one preview and one write cover every coin, on the team the agent trades
on (the preview names it; there is no `teamId` to pass).

1. `preview_agent_radar_deploy({ agentId, coinTickers })`, with `coinTickers` the coins by the player's tickers.
   One coin the server cannot resolve refuses the whole preview naming it. It writes nothing. Each coin
   is `PLACED` with its served `placement`, `priority` and `enabledAfterCommit`, or `REFUSED` with the
   reason a Save of that coin would give; `admission` is the plan's coin cap for the new coins, and
   `agentCoins` is the agent's own coin limit for every placed coin.
2. Read every coin's placement — never work it out yourself:
   - `FIRST_DEPLOYMENT`: a new, active deployment holding just this slot, at place 1;
   - `APPEND_SLOT`: the slot goes last, after the last place the coin holds. No existing slot changes.
   A coin that already lists the agent is refused, naming the place it holds: an agent holds one slot in
   a deployment. To change that slot's place, stage the coin's `SLOTS`.
3. State the batch as step 3 says, then one `deploy_agent_to_radar({ agentId, coins })`,
   on the player's approval.

The preview runs the **same resolver the live sweep runs**, so the preview is the real outcome, not
an estimate. It writes nothing and costs the player an LLM call — so previewing
repeatedly while iterating is free and correct.

Render the preview as a card and read it out: the coin's `section` and any typed idle
or blocked reason, then every row of `resolvesNow.onDuty` in the order served — each agent, its slot
and place in the order, its regime reading at its own `regimeTimeframe` with conviction, volatility and
warnings, its
qualification verdict and its close clock — then each listed agent that is off duty with the gate
outcome `dutyOutcomes` serves for it, and `readings`, one entry per on-duty agent in on-duty
order: what that agent reads on the coin right now (below). **Render `section` as the server sends it — never re-derive it, and never pick, rank or drop
rows yourself.** A non-null reason does not mean idle (`ON_DUTY_BUT_POSITION_BLOCKED` carries a reason
and is not idle), so deciding the headline yourself gets it wrong. `enabledAfterCommit` says whether
the policy will play once committed — a paused policy stays paused. A Radar preview simulates a running platform, so it never reports the kill switch or an
entry pause: those come from step 1's read.

**If anything changes after a preview, re-preview.** A preview never vouches for what it did not
resolve.

**A Radar preview refuses an agent the scan cannot read on the coin.** Every slot agent, on duty now
or not, must have every condition the radar acts on — its required conditions, the ones carrying a
verdict, its exit rules, and every condition they reference — readable by the radar scan on this
coin. When one is not, the preview itself is refused, and the draft read reports the same refusal in
its diagnostics: `CONDITION_UNREADABLE_BY_RADAR_SCAN`, whose `details.context.reachReason` says why
(`INSTRUMENT` — the market-data profile of the coin, or of a benchmark section's own instrument, carries
no such data, or the market-data service publishes no profile for it at all: the refusal names the kind
of data the profile lacks, or says there is none; `AGENT_TIMEFRAME` — the agent has no such rung;
`FEED` — the radar scan never reads that data for this agent). Read the player the refusal as served:
it names the agent, the condition, the column and the fixes — stop the radar acting on the condition,
make it read a column the radar scan has on that coin, or take the agent off the coin. A commit
re-checks the same rule, so a strategy edit landing after the preview can still refuse it.

**`readings` is each on-duty agent's requirements, read now.** A `READ` entry carries the agent's
`reading` — the same one `get_agent_coin_qualification` returns with `reading: true`, through the same
resolver:

- `reading.live` is the reading its qualification verdict was built from: the gates with their margins
  (`qualification`); every entry-lane condition — required, direction-setting, and the ones they
  reference — with its outcome and its clause values against their thresholds
  (`conditions.entries[]`); and the data it lacked
  (`missingData`). An `UNEVALUATED` entry is a condition this tick could not read, with its
  `reachReason`. A pair the scan can never read was refused above, so every such cause is one the next
  sweep can change — report it as the current reading, never as a reason the deployment will not
  work. `anchorBarStatus` says which bar the conditions read (`live` while it is still forming), and
  `scoredBarStart` names the bar the gates were read on. **A live reading decides
  nothing**: the radar decides at the close, on the closed bar, so say what it reads right now, never
  that it will fire.
- `reading.lastClose` is the one decision the agent's on-duty row names as its last close: `RECORDED`
  with that bar's close-decision record — the reading it was decided on, or why it was missed —
  `PENDING` while that record is still being written, or `NONE` when the pair remembers no decision.
  For the decisions before it, call `get_radar_close_decisions` (step 5). Name a close by the served
  `barCloseAt` — on a record's `bar`, on a `PENDING` close and on the on-duty row's
  `closeDecision.last` — and a `DEFERRED` row's bar being decided by `closeDecision.decidingBarStart`;
  never add a timeframe to `barStart`.
- `reading.sinceClose` is how the live reading moved since the deciding reading, computed by the
  server: the ATR reading's move (`UP`, `DOWN`, `UNCHANGED`), whether the required conditions, the
  trade levels, the condition verdict and the first failing gate changed, and each live condition
  against the deciding entry for its key (`ABSENT`, `NOT_READ`, `UNCHANGED`, `CHANGED`). It is `null` unless `lastClose` is `RECORDED`
  on a reading. Quote it; never compare the two readings yourself.

An `UNSCORABLE` entry is an on-duty agent the preview could not read on the coin, with
`coinDataStopped` when the coin's data explains why; it never fails the preview. `readings` is empty when
no agent is on duty.

There is no `conditionReach` list and no `blocksScanGate` flag (contract 74.0.0). A condition's reach
reason is its `UNEVALUATED` entry's `reachReason` in
`readings[].reading.live.reading.conditions.entries[]`, and whether the conditions hold the coin is the
reading's own conditions gate, `qualification.gates.requiredConditions` — never a verdict of your own.

### 3. State the preview, then commit on the player's approval

One statement that **references what the preview showed** — the agents it put on duty and
the reason — and **names what the change does to the stored policy**, read from step 1:

- every slot the change **removes** (by agent and place), because a draft's `SLOTS` and a preview's
  `slots` are each the whole set;
- a place that **changes** on a slot that survives;
- whether it will play once committed, from `enabledAfterCommit` — a commit never changes a pause.

Then make the call, **only on the player's approval**. A client that prompts the player to approve
tool calls collects it: call right after the statement and ask no separate confirming question — the
client asks the player, or applies the standing setting they chose, and the call runs only if
approved. A client that does not asks in its reply and waits for the player's word. Words typed while
an approval prompt is open are not approval: that call does not run, so answer what they said and
call again only when they ask. Every commit, resume, delete, withdraw and batch deploy below runs
under this rule:

- **Radar** → `commit_radar_deployment_draft({ coinTicker, teamId, draftVersion, expectedRevision })`, spelling the coin
  as the draft read did,
  naming exactly the `teamId`, `draftVersion` and `committedRevision` your draft read returned — the
  version your preview resolved. The axes it published leave the draft.
  `teamId` is **required** and never inferred: the commit writes that team's deployment of the coin
  and nothing else. For a deployed one, pass the `teamId` its `list_radar_deployments` (or
  `get_radar_deployment`) row carries. For a first deployment, choose one of the player's teams from
  `get_account_state.teams` (ask when there is more than one), stage and read the draft under it, and
  name it in the statement; a coin another team holds stays deployable for this one. Every slot
  agent must trade on that team. A platform agent trades on Main, so it fits only a Main deployment. A
  slot agent of another team is a VALIDATION_ERROR naming the agent and its team, which the draft read
  reports beforehand. A slot moves with its agent: when the player moves an agent to another team, each
  of its slots moves to that team's deployment of the coin, so re-read before you stage.
- **One agent onto several Radar coins** → the statement groups the coins by served placement and
  names every coin, with its place in the order and whether it will trade (a paused coin stays paused);
  on each `APPEND_SLOT` coin, that the agent is offered the fire after the agents ahead of it; every
  refused coin with its reason; and the `admission` and `agentCoins`. When `admission.fits` is false, do not
  offer the deploy: the player drops new coins and you preview again. When `agentCoins.fits` is false, the same,
  dropping any of the coins. On the player's approval, call
  `deploy_agent_to_radar({ agentId, coins })`, naming **only the PLACED
  coins**, each by the `coinTicker` its preview row served, with the `expectedPolicyId` and
  `expectedRevision` the preview returned (both null for a coin with no policy). A refusal whose `details.reason` is `RADAR_DEPLOY_REFUSED` wrote **nothing**:
  report each of `details.refusals`, then preview and state it again. Otherwise there is one outcome per
  coin; a `CONFLICT` outcome is a coin that changed after the check and is unchanged — name it and
  offer a fresh preview, never a blind retry.

**On `DRAFT_VERSION_MOVED` or a CONFLICT: re-read, re-preview, re-state.** In that order, and all
three. The draft or the deployment changed under you, so the state your preview resolved and the
radius you stated are both stale. A retry with a bumped number commits something the player was not
shown — the server refuses a version or revision you did not read, and the fresh call waits on its
own approval.

### 4. Pause, resume, discard, delete

**Pause a deployment** → `pause_radar_deployment({ coinTicker, teamId })`. No preview and no revision:
stopping never waits on a read. Another team's deployment of the coin keeps trading. The player's draft
keeps its content and is re-based onto the paused revision.
**Resume** → preview the deployed policy with `preview_radar_resolution({ coinTicker, teamId, request: { kind: "COMMITTED" } })`, tell the player which
agents will go on duty again, and on their approval
`resume_radar_deployment({ coinTicker, teamId, expectedPolicyId, expectedRevision })` naming the `policyId` and
`revision` that preview returned — so it re-arms the policy the player was shown, or nothing.

**Discard a draft** only when the player asks for it. Read it first and tell the player what it holds
and when and from where it was last written; then, on their approval,
`discard_radar_deployment_draft({ coinTicker, teamId, draftVersion })` at **the version you read**.
If the draft moved since, it is refused with `DRAFT_VERSION_MOVED` and nothing is removed — read it
again and show them.

**Deletes** — `delete_radar_deployment` removes the **entire** policy —
every slot — and revokes the standing authority. Un-deploying **also ends the player's
draft** of the deployment; another team's deployment of the coin, and its draft, stand. There is no preview here, and correctly so: there is no resolution
to preview once the policy is gone. The evidence is **the deployment's own read**, which supplies the
`expectedPolicyId` and `expectedRevision` the delete carries — a policy removed and redeployed since
your read is refused rather than removed.

State what stops, from that read: which agents were on duty (every row of `resolvesNow.onDuty`) or
eligible, what the policy was firing on, and that the slots are not recoverable — and delete only on
the player's approval.

**If the player wants to stop trading without losing the slots, that is not a delete** — it is
`pause_radar_deployment`. Offer that
whenever the ask sounds like "pause", "stop for now", or "take it off duty for a while".

**Take one agent off the radar** — when the player wants an agent off its coins, or the agent's
archive or delete is refused with a `RADAR_DEPLOYED` blocker. Never do it coin
by coin through stage, commit or delete: one read and one write cover every coin.

1. `get_agent_radar_holdings({ agentId })` — every deployment holding the agent, **paused ones
   included**: exactly what the archive refusal counts. Each holding also serves the agent's `place` in
   the coin's order and the order's `slotCount` (*2 of 4*): quote them, never a stored priority.
2. Show every holding — its coin, team, whether it is paused — with its served `effect`, never one you
   work out:
   - `UNDEPLOY`: the agent holds every slot, so the coin is un-deployed, and its unsaved draft ends;
   - `REMOVE_SLOTS`: the agent's slot goes, and every other slot stays at the place it holds. The coin
     is idle whenever none of the remaining agents' gates hold — say so.
3. Say that the player can leave coins out, and drop any they name.
4. One `withdraw_agent_from_radar({ agentId, holdings })` on the player's approval, naming each
   remaining holding as the read returned it: `teamId`, `coinTicker`, its `policyId` as `expectedPolicyId` and its `revision` as
   `expectedRevision`.

A refusal whose `details.reason` is `RADAR_WITHDRAW_REFUSED` wrote **nothing**: report each of
`details.refusals` — its coin and why — and do not call again without a fresh read, stated again.
Otherwise there is one outcome per holding. A `CONFLICT` outcome is a coin that changed after the check
and is unchanged: name it and offer to read the holdings again — never call the withdraw again
unprompted. After a refused archive, archive again only on the player's word.

### 5. "Why isn't it firing?" — state, then pattern, then the bar, then rows

Four reads, cheapest first. Stop as soon as the player's question is answered.

1. **`get_radar_deployment` → `resolvesNow`** for what is true **right now**: the coin's section and
   reason, and one `onDuty` row per agent — its blocked reason and since when, its qualification
   block, its cooldown, whether its edge is spent, its last fire and its close clock. A listed agent
   with no row is off duty: `dutyOutcomes` names the policy that is not met (step 2 of the deploy
   flow), and a coin on which no agent is on duty reads `OFF_DUTY`. A row whose last
   close reads `CLAIMED` qualified, but another agent held the coin until that close's window ran out — an agent
   ahead of it in the order took the same close, or another agent's trade decision on the coin was still running;
   its edge is preserved and it fires at a later close only if it still qualifies there. A `SCANNING`
   coin whose reason is `ENTRIES_PAUSED` is under the entry pause (step 1): its agents still decide and
   record every close, and a close that qualifies is held — its fire refused, its edge preserved,
   journaled and recorded as `EDGE_PRESERVED_ENTRIES_PAUSED` with `scanBlockReason` `ENTRIES_PAUSED` —
   so it fires at a later close only if that close qualifies on its own data after the pause lifts. A
   agent later in the order waits behind that fire on the same bar and then meets the pause itself the same way:
   no agent's fire became a trade. That is the whole answer while the pause lasts; never
   send the player to change an agent or a policy for it. Most "is it working?" questions end here.
   When the question is what ONE on-duty agent of a scanning coin needs to fire — which condition
   reads false, how far the ATR reading sits from its floor — drill into its row
   with `get_agent_coin_qualification({ agentId, coinTickers: [<the coin's ticker>], reading: true })`
   and read the verdict's `reading` as step 2 of the deploy flow describes it: `live` is what the
   agent reads now, and `lastClose` is the decision its row names as its last close, with the reading
   that bar was decided on.
2. **`get_radar_activity_summary`** for everything else about "why is it quiet", in ONE call. Pass
   `agentId` when the question is about one agent — "why isn't Hawk firing on SOL?" — with the `teamId`
   Hawk trades on, and the read is that agent's history on that team's deployment. Without it the read
   is the **coin feed**: the deployment's
   lifecycle, status changes, duty changes and fires, with no agent's gates, an empty `curveDigest`
   and no curve agent. An `agentId` the player cannot access is answered as not found. It carries
   three parts and they answer three different questions, each on its own scope:
   - `groups` — which cause recurs and how often, over the window the response names. Quote the
     counts with that window; never sum them across calls. On the coin feed a blocked status counts
     by its idle reason, never by an agent's gate; an agent's history counts its own gates.
   - `curveDigest` — with `agentId`, how often that agent qualified on this coin, over its own ring
     (named in `curveAgentName`): `qualifiedCount` of `sampleCount`, and the latest ATR% with how many
     samples read one. A pair that qualified on no sample is one whose strategy does not fit this
     coin as it trades now; the `groups` above name the gate that blocked it. Its `ringStartAt` /
     `ringEndAt` describe the ring, NOT the cause window above.
   - `recentEvents` — the last ten key events of the same scope, lean. Deliberately NOT bounded by the
     cause window, so a pair quiet for longer returns no groups beside populated older rows. That is
     correct, not a contradiction; each row carries its own `occurredAt`.

   With `agentId` the groups, the digest and the rows all describe that one agent. Two agents on duty
   are two reads, one per `agentId`. Joins and departures are journaled as `ON_DUTY_JOINED` /
   `ON_DUTY_LEFT`, one row per agent, in both the coin feed and that agent's history, and a lost coin
   as `EDGE_PRESERVED_COIN_CLAIMED`.
3. **`get_radar_close_decisions`** when the question is about ONE close — "why didn't the 14:00 bar
   fire?", "why did it fire there?", "what did it see at that close?". Every bar the close step
   decided has one record, whether a policy's agent or a manual request's watch decided it: its
   `outcome` (`FIRED`, `NOT_QUALIFIED`, `CLAIMED` or `MISSED`), the fire's `fireDisposition` as
   arbitration settled it, and the `evidence` the bar was decided on — the closed-bar reading's gates
   with their margins, every condition's outcome with its clause evidence, each condition the scan
   could not evaluate with its reach reason, and `missingData` — or, for a
   `MISSED` bar, the close step's own answer: the bar never settled, an input was not on its due bar,
   or the window passed. An `outcome` of `FIRED` says the bar qualified and its agent was offered the
   coin's fire; `fireDisposition` says what the fire came to — `FIRED` when a decision was enqueued,
   `EDGE_PRESERVED_ENTRIES_PAUSED` beside `scanBlockReason` `ENTRIES_PAUSED` when the entry pause
   refused it and nothing was traded. It is the only history of not-qualifying closes: the journal
   writes no row for one, and `resolvesNow` keeps only each agent's last decision — the one
   `reading.lastClose` (step 1) carries; this read holds every decision before it. Narrow with
   `agentId`. Each record carries its whole evidence, so keep `limit` small; page back by passing
   the response's `nextCursor` as `cursor`, and stop when `nextCursor` is null — that is the end of
   the history. A bar still
   waiting inside its window has no record yet (`resolvesNow` shows its `closeDecision.state` as
   `DEFERRED`), and records are kept 30 days.
4. **`get_radar_activity`** only for what steps 2 and 3 cannot do: more rows than its ten, a
   FIRES-only view, paging back through history, or ONE occurrence's full margins. Its scope is step
   2's: pass `agentId` for one agent's rows, and omit it for the coin feed, which carries no agent's
   gate crossings, verdict flips or regime changes. Rows are lean by default — pass `detail: 'FULL'`
   for the margin surface, and `includeCurve: true` only if something will actually plot the points;
   `includeCurve` requires `agentId`, and is refused without it. The curve covers the last 24 hours and
   stays continuous off duty: an `onDuty: false` point is a strategy bar that closed while the agent was
   off duty — its `atrPct` is over the bar's close (a sweep's is over the level anchor; equal at a bar's
   close; while the ATR warms up it is the insufficient-history cell `{ mark, needed, available }`), no sweep judged it, and the summary's `curveDigest` never counts it.

**Neither of the first two substitutes for the other, and the reason is structural.** The journal is
a TRANSITION log, not a state log: a gate that has blocked continuously without crossing again
inside the window produces no group in the rollup at all. It shows up in `resolvesNow` and nowhere
else. So an empty or quiet rollup NEVER means "nothing is blocking it" — check step 1 before saying
anything of the sort.

Three negatives, all checkable:

- **Never page journal rows in order to count causes yourself.** The counts are served. Re-deriving
  them spends the player's op budget on work the server already did and floods the transcript.
- **Never sum counts across pages, and never report a windowed count as a lifetime one.** The
  rollup's counts span every matching row inside `windowStartAt`–`windowEndAt` — quote them with
  that window ("41 times in the last 7 days"), never as a total.
- **Never explain one close from the live verdict or the journal.** A not-qualifying close writes no
  journal row, and the live reading is not the reading the close was decided on — at the same moment
  the two can sit on opposite sides of a gate. Read the bar's record — `reading.lastClose` for the
  last decision a row names, `get_radar_close_decisions` for any other — and quote it as stored;
  never recompute it.

## Preview-before-commit: your discipline, fenced by the server

The preview card and the statement before the call are yours to show, every time, and the call runs
only on the player's approval. What the server
enforces is the fence under them: a commit names the draft version and committed revision its read
returned, and a resume or a delete names the deployment and revision it read. A draft that moved after
your preview is refused with `DRAFT_VERSION_MOVED`; a deployment whose revision moved, or that was
withdrawn and redeployed, is refused as a CONFLICT. So a commit never publishes a draft version your
preview did not resolve — provided you previewed the version you commit.

## When a write's outcome is unknown

An interrupted or timed-out commit, pause, resume or delete may have landed. **Read the
deployment first** (`get_radar_deployment`) and report what is actually
stored. A committed change is a success to report, not a call to repeat. Never blind-retry a write
whose outcome you did not see.

## Reporting discipline

- Report the preview's fields exactly as served — the section, the reason, the verdicts. Never
  recompute or soften them.
- A tool that fails is reported as failed, naming what could not be checked.
- Be concise. Everything written here trades without asking again.
