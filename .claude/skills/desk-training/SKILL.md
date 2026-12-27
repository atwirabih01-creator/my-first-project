---
name: desk-training
description: Train the 3-agent crypto desk (Atlas, Hawk, Sage) as a team on a $500 PAPER account - a daily study session with scored forecast calls, a review after every closed trade, and a weekly report card. Use for the daily study run, when a team trade closes, for the weekly review, or when the owner asks how the agents' training is going. PAPER ONLY.
---

# Desk training: Phase 1, the team learns together

Owner's decision (27 Oct 2026): before any real money, the three agents must be properly trained.
- **Phase 1 (now): team training.** Atlas, Hawk and Sage study the market and paper trade together
  on a **$500 paper account** (`python3 trading/account.py`).
- **Phase 2: individual work.** Only after Phase 1 graduates do the agents also work on their own.
- **Real money:** never without the owner's explicit OK, and only after the current goal (70 wins out of 100, profit after fees, drop of 10% or less)
  in CLAUDE.md is met.

Paper only. Never call any Co-Invest order or enable tool. Never invent a headline, number or source.

## Graduation from Phase 1 (checked by `account.py`)
- At least 50 closed team trades.
- Balance above $500.
- $1.20+ earned per $1 lost.
- Biggest drop of 10% or less.
- At least 60 scored forecast calls, with 60% or more right.

## The memory the team trains from
`trading/journal/lessons.md`: every agent reads it before every session, and every review adds to it.
Proven lessons, meaning ones confirmed 3 or more times, are copied into the relevant agent's file in
`.claude/agents/`, so they become part of that agent's skill.

## 1. Study session (every 4-hourly desk run; was daily until 30 Oct 2026)
Run it even when the scanner has no candidate. This is the practice that builds the skill.
1. **Atlas** reads `lessons.md`, then studies the market. Cover:
   - BTC and ETH trend, and money flows (ETF flows, stablecoins).
   - The meme coin sector and social buzz.
   - Funding rates, and the next 48h calendar.
   - Brief: market weather, three sourced, dated facts, and what would change the view.
2. **Hawk** reads `lessons.md` and Atlas's brief, then studies the real 4h and daily charts of BTC,
   ETH and the strongest-moving meme coin.
   - For each: direction for the next 24h, the key levels, and how sure he is.
   - If one chart has a real setup, he writes a full plan: entry, stop where the idea is wrong,
     small target, and hold time.
3. **Sage** reads `lessons.md`, both briefs and the gate (`journal/gate.json`).
   - Agrees or disagrees with each 24h direction.
   - Decides on any plan with the Step 3 checklist in `.claude/skills/trading-desk/SKILL.md`.
4. **Record:**
   - **Calls:** only where all three agree: `python3 calls.py add SYMBOL up|down 24 "reason"`.
     Make 2 or 3 calls a day; "no clear view" is allowed and is not recorded.
   - **Approved plans:** `python3 desk_journal.py add` or `limit`, as in the trading-desk skill.
   - **Session file:** `journal/YYYY-MM-DD-study.md`.

### Trial from 2 Nov 2026 (Sage's weekly card, 1 Nov): trigger calls
- **Writing triggers:** each session Hawk writes, per coin, one "up" and one "down" trigger in advance.
  A trigger is an hourly close outside the range.
- **Recording a call:** if a trigger has fired AND price is still beyond the level at the next session
  (a break that has already failed does not count; see the 1 Nov false break), record a 24h call in
  that direction at medium confidence. Use `calls.py add`, with "trigger" in the reason.
- **Minimum margin at recording (from 30 Nov, Sage's card of 29 Nov):** record a trigger call only if,
  at recording time, price is at least 0.5% beyond the level (up: price at or above level × 1.005;
  down: price at or below level × 0.995). This applies to break-plus-retest calls too. A fired trigger
  that is still beyond the level but by less than 0.5% is not a call: write a "margin shadow" in
  triggers.json (start price and time, scored after 24h), mark the trigger used and refill it. Tag every
  call and shadow "news/release within 6h" when a scheduled major event, or a news-driven move of more
  than 4% in one hour, came in the 6h before the fire (count only, not a rule).
  - Check on Sun 6 Dec (done): the old test ("drop if passing calls are under 60% after 6") was met
    (5 of 9), but it tested overall call quality, not the filter; thin shadows were 0 of 2. Rule kept.
  - Test from 6 Dec (Sage's card of 6 Dec): keep the rule unless, after 6 or more margin shadows, the
    shadows are right as often as or more often than the calls that passed over the same weeks.
    Checked 13 Dec: shadows 0 of 4, calls 9 of 15; kept. Check again Sun 20 Dec.
    Checked 27 Dec (card 9): shadows 0 of 11, calls 34 of 57; kept. The rule is now standing.
  - Tag every call and shadow "news-backed" (a sourced, dated story for the move) or "no-news"
    (count only, from 6 Dec). If no-news calls are under 40% after 10 more, Sage proposes a rule on the
    next card.
    Split news-backed into "(coin/market news)" and "(macro only)" (from 13 Dec). Also note each call's
    distance from the 72h high (up) or low (down), count only.
  - Macro vetoes expire (card 7, 13 Dec): an Atlas veto or "news-backed" tag built on a scheduled macro
    event (FOMC, CPI, jobs, PCE) lasts 72h from the event. After that Atlas must renew it with a fresh,
    dated story or it lapses. Sage checks Atlas-veto shadows against calls on card 8 (20 Dec).
  - Near-extreme skip, 1-week trial (card 8, 20 Dec): if a fire is tagged "no-news" AND price is within
    1% of the 72h extreme in the call's direction, record it as a "near-extreme shadow" in
    triggers.json, not a call. Card 8 data: this group went 4/10 right; the other calls went 26/41 (63%).
    Sage re-checks on card 9 (27 Dec): keep the rule only if the shadows go 50% or worse.
- **Exceptions:** skip the call when Atlas gives a sourced, dated reason against it, or when a major
  scheduled event falls inside the 24h.
- **Trigger set:** frozen in `journal/triggers.json` (set "trial-1", 1 Nov).
  - Each trigger needs two consecutive 1h closes beyond its level.
  - `python3 triggers.py` (run by scan_run.sh) prints FIRED and `TRIGGERS_FIRED=<n>`.
  - Major events are only: the FOMC rate decision (the statement and press conference), CPI, the US jobs report and PCE. FOMC minutes, Fed speeches, PPI, ISM and all other releases are not major, whatever impact rating a calendar gives them (Sage, 17 Nov).
- **One open call per coin (Sage, 2 Nov):** if an opposite trigger fires while a call on that coin is still
  open, skip the call and mark the trigger used. Write a shadow result (start price and time) in
  triggers.json, so the 8 Nov review can still score it.
- **What counts as a reason against:** it must predict the direction over the next 24h. "Could go
  either way" events don't count (Sage, 2 Nov).
- **Refill triggers at once (from 16 Nov, Sage's card of 15 Nov):** when a trigger is used, or sits more
  than 2% from price, Hawk writes a new level for that coin and direction in the same session, just beyond
  the range edge (if the edge is more than 2% away, the edge wins). Use the 24h range of 1h candles, but
  if that edge is more than 4% from price, use the last 12h range instead. If the 12h edge is also more
  than 4% from price, use the last 6h range instead (from 23 Nov, Sage's card of 22 Nov); mark these
  levels "6h" in the note. Refill even while a call on that coin is open; a trigger that fires then is a
  shadow under the one-call-per-coin rule.
  - **Refill stability (card 9, 27 Dec; trial):** a trigger level is refilled only when (a) it was used,
    (b) price wicked through it without a fire, or (c) it sits more than 4% from price. A level 2-4% from
    price is kept. A refill uses the same edge order as now (24h, then 12h, then 6h), but the new level may
    never sit farther from price than the level it replaces, unless that level was used or wicked through.
    Every refill line in the study file names its reason: (a), (b) or (c). Check on card 10 (Sun 3 Jan):
    count back-and-forth moves (a level going back to a value it held in the past 24h) and levels kept
    "by judgement"; target zero of each. Drop if any back-and-forth or judgement override still happens,
    or if a BTC or ETH direction has no live trigger within 4% of price at 2 or more sessions.
  - Check on Sun 22 Nov (done, not met: up levels sat 4-10% away for 5 sessions after the 20 Nov flush).
  - Check on Sun 29 Nov (done, not met but improved: 3 sessions, 2 fixed by the next run, 1 missed
    refill; 6h levels 1 call, right). The 6h fallback is kept; the same check runs again on Sun 6 Dec:
    count sessions with a BTC or ETH direction more than 4% from a live trigger
    (target: none); tally calls and shadows from 6h levels separately (right vs wrong). If 6h-level
    calls and shadows are under 50% right after 4 or more, drop the 6h fallback.
  - Review on Sun 15 Nov (done): see journal/2026-11-15-week.md.
- **Review on Sun 8 Nov (done):** 3 calls, against a target of 8. The trial is kept; see
  journal/2026-11-08-week.md.
  - Target: 8 or more scored calls.
  - Drop the trial if trigger calls are right less than 50% of the time after 20 calls.

## 2. Review after every closed team trade (version HWK) or scored call
Within the next desk run, the team answers in 4 lines. Append the answers to `lessons.md`:
- What we expected and why.
- What actually happened, with the real numbers.
- Was it a good decision with an unlucky result, or a bad decision? Which agent's part failed: research,
  chart plan or final check?
- One concrete lesson, as a rule someone could follow next time.

## 3. Weekly report card (Sunday's 12:10 run)
Sage writes `journal/YYYY-MM-DD-week.md` with:
- Account balance and the trades of the week.
- Forecast-call hit rate.
- What each agent did well and badly.
- Which lessons were confirmed or proven wrong.
- One change to try next week.
Edit agent files or this skill when a lesson is proven, and log each change in `journal/CHANGELOG.md`.

## Reporting to the owner
Only when `account.py` prints `GRADUATED=yes`, when a desk version passes the 70/100 goal, or when
something truly blocks the work.
