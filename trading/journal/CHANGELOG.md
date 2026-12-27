# Desk changelog

- **21 Oct 2026 — session 1:**
  - Added D11–D14 on Sage's advice: smaller losses, small quick targets, time exits, early lock-in.
  - A "win" now means more than +0.10% after fees.
  - Rules updated to the owner's final target: 80 wins of 100, profit after fees, profit factor ≥ 1.2, biggest drop ≤ 10%. The old "average loss ≤ 1.5× average win" rule was retired.
- **21 Oct 2026 — session 2:** added waiting "enter if price reaches a zone" plans (`desk_journal.py limit`), filled automatically from real prices. Backtests show D11–D14 alone don't meet the bar on meme dips.
- **21 Oct 2026 — desk rebuild (owner said "go"):**
  - One locked goal.
  - Cheap 40-coin scanner every 4 hours; the agents meet only on candidates.
  - The gate blocks only known losers. Judgment is proven forward.
  - New version HWK records Hawk's exact plan.
- **21 Oct 2026 — fixes after the Reality Checker audit:**
  - Versions no longer share exit settings. The gate had tested every version with D14's trailing stop; it was rebuilt, and 59 of 224 combinations now pass, with a stricter $1.05 bar and no rounding.
  - Waiting plans with no setup now record all versions instead of none.
  - Each fill is saved straight away, so it can't be recorded twice.
  - One open idea per coin.
  - A fill's typical range is measured from bars finished before the fill.
  - In the fill hour only the stop counts.
  - Realistic fill price.
  - Hawk plans with the stop or target on the wrong side are rejected.
  - Each trade stores its own version settings.
  - The scanner uses the same agreement and tide rules as the backtests.
  - The pass test judges the same first 100 trades for every measure.
  - Known-answer tests matched hand calculations.
- **23 Oct 2026 — new strategy families (owner: "keep researching, find the skills"):**
  - Deep research: funding carry is the only family where a high win rate comes from the trade's structure; others rest on prediction.
  - **Funding carry** (buy spot, short futures, collect funding):
    - Design, 2023–25: 85–98% wins with tiny losses, mostly in 2023–24.
    - Sealed 2026 exam: only 1 trade (a win). Funding in 2026 is too low on Binance and Hyperliquid.
    - Verdict: works, but only while the market is "hot".
  - **Crash bounce:** coins crashing alone keep falling (67% wins, PF 0.81). Market-wide flushes bounce (84% wins, PF 1.68 in design).
  - **Market-flush bounce (causal test):**
    - Design: 242 trades, 84% wins, PF 1.39, biggest drop 4%.
    - Sealed 2026 exam: 47 trades, 70% wins, PF 0.72. 6 of 7 flushes won; on 22 Aug all 13 trades lost together. **Failed.**
- **23 Oct 2026 — carry becomes a live playbook:**
  - Reality Checker audit of carry: the maths is correct, with no look-ahead. Cautions:
    - The evidence comes from only 4–5 hot periods (2023–24).
    - Win rate drops to about 80% with realistic slippage.
    - Futures price spikes need spare margin.
    - Funding has been cold since early 2025.
  - "Background-rate" carry (enter at 8–10%/yr) wins only 35–79%: rejected.
  - C4 (12%/yr, hold 30 days): design 92% wins; sealed 2026 exam 2 of 2 wins (too few to count).
  - Live paper playbook: `carry_live.py`, versions C1–C4. Binance spot leg plus OKX or Hyperliquid futures leg. It runs inside the 4-hourly desk check, and agents meet on any carry candidate.
- **23 Oct 2026 — carry on all 377 Binance coins (funding-only screen):**
  - Design years: 82–93% wins, lower than on the 39 liquid coins.
  - 2026: 68–158 trades but only 44–60% wins. On small coins, hot funding bursts are short and often flip negative.
  - Decision: the live carry stays on the 39 liquid coins.

## 27 Oct 2026: history study and agent training (owner's 70% goal)
- **Data:** 1m/5m history for 40 coins (2024–Sep 2026) and futures positioning data (open interest, long/short ratios).
- **Raw setups (1m/5m/30m/1h):** many win 70–80%, but every one loses money after fees ($0.92–0.98 per $1 lost).
- **Selection model + monthly learning:** a 30m breakout result first looked like a pass (80% wins, $1.23).
  - An independent audit found a look-ahead bug in the account simulation.
  - With the bug fixed it loses ($0.92).
- **Blind history training for Atlas/Hawk/Sage:** 11 rounds, 562 cases.
  - Rounds 1–5 (rules tuned as they went): the team rule gave $1.88.
  - Confirmation rounds 6–11 (rule fixed in advance): 40 trades, 80% wins, $1.03. Break-even, not proven.
- **Adding positioning data:** $0.78 vs $0.72 without. Fails.
- **Limit-order entries:** $0.92. Fails.
- **Conclusion:** the 70% win rate is easy; profit after fees is not. On these coins and timeframes, chart and
  positioning information cannot separate winners from the big losers well enough. Live 30m desk NOT started
  (no proven edge). The 4-hourly desk and carry watch keep running.

## 28 Oct 2026: low-fee study (owner: "lower the fees")
- **Fee sets added** (base-tier published rates plus the same slippage):
  - Hyperliquid: 0.045% to enter at once, 0.015% for a waiting order.
  - MEXC app/web: 0.02% to enter at once, 0% for a waiting order. MEXC's API orders cost more: 0.01% / 0.05%.
- **Same monthly-learning procedure, May 2025–Sep 2026, $500 at 0.75% risk:**
  - 30m breakout with BTC trend: MEXC 74% wins, $1.04, $533, drop 17%. Hyperliquid $0.91.
  - 5m at MEXC: $0.91, drop 45%. A good 2026 but a crash in 2025.
  - 1h at MEXC: $0.85.
  - 1m at MEXC: 251 trades, 77% wins, $1.21 but balance $451, drop 13%.
- **Note:** for 1h, the account's occupancy check used a 30-minute bar, which is too short (optimistic).
  It failed anyway.
- **Conclusion:** lower fees help (30m goes from losing to about break-even) but nothing passes. Results
  swing between years, so there is no robust edge.

## 2026-11-01 · Weekly report card 1 (Sage) and the "trigger calls" trial
- **Week:** 1 call in 15 sessions (wrong); no new team trades; account $498.76.
  See `journal/2026-11-01-week.md`.
- **Trial from 2 Nov:** a pre-set range-break trigger can produce a medium-confidence 24h call, but only
  if price is still beyond the level when the call is recorded.
  - Added to desk-training/SKILL.md section 1.
  - Reviewed on 8 Nov.

## 2026-11-08 · Weekly report card 2 (Sage): the trigger trial is kept, with "refill triggers at once"
- **Week:**
  - 3 trigger calls, 1 right; 4 scored in total, 1 right.
  - Shadows (skipped calls): 3 of 4 would have been right.
  - No trades; account $498.76.
- **Trial target missed:** 3 calls against a target of 8. The drop rule has not been reached, so the
  trial is kept.
- **New:** Hawk refills a used trigger, or one more than 2% from price, in the same session
  (desk-training/SKILL.md). Reviewed 15 Nov.

## 15 Nov 2026 (Sage's weekly card 3, journal/2026-11-15-week.md)
- **Week:** 5 trigger calls scored, all right. They were all one market-wide down move, so honestly they count as 1–2 independent bets. The trial stands at 8 trigger calls scored, 6 right (75%); the drop rule is not reached (8 of 20 calls). No trades; account $498.76.
- **Trial check:** 5+ calls was met. "Always a live trigger" was not met: refills waited while calls were open, and up levels sat 8–22% away.
- **Changed (from 16 Nov):** the refill rule. The range edge wins when it is more than 2% away. A 12h range is used when the 24h edge is more than 4% from price. Refills happen even while a call is open (any trigger that fires then is a shadow). This is reviewed on 22 Nov (desk-training/SKILL.md).
- **Fixed:** the lessons.md "no retest" count is now 3/5.

## 17 Nov 2026
- **Clarified:** the major-event list (Sage). Only the FOMC rate decision, CPI, the jobs report and PCE count. FOMC minutes, Fed speeches, PPI, ISM and anything else do not, whatever a calendar's impact rating says (desk-training/SKILL.md).

## 22 Nov 2026 — weekly card 4 (Sage)
- desk-training SKILL.md: refill rule gets a 6h fallback when the 12h edge is also more than 4% from price. In force from 23 Nov; check on 29 Nov, and drop it if 6h-level calls and shadows are under 50% right after 4 or more.
- Rejected after review: the 0.3% margin rule and "no down call after a −3% day". The break-plus-retest tag is no longer called "proven".

## 29 Nov 2026 — weekly card 5 (Sage, journal/2026-11-29-week.md)
- **Week:** no trades (account $493.77); 7 calls scored, 3 right; all calls 24 scored, 15 right (62.5%); trigger calls 23 scored, 15 right.
- **Changed (from 30 Nov):** desk-training SKILL.md section 1 — a trigger call needs price at least 0.5% beyond the level at recording time. A thin fire becomes a "margin shadow" (scored after 24h). Evidence: margin 0.5%+ calls 10/12 right, under 0.5% 5/11. Every call and shadow is also tagged "news/release within 6h" (count only). Checked on 6 Dec, with drop conditions written in SKILL.md.
- **Rejected:** candidate rule (b) "no call within 6h of a >4% hour" (it would have skipped the 27 Nov PEPE winner); narrowed (b) "news or scheduled event only" is kept as a tag (0/4 from two events, mostly covered by the margin rule); closing a call early on a CLEAR opposite fire (1 case).
- **Kept:** the 6h refill fallback (4% check not met but improved, 3 sessions against 5; 6h levels 1 call, right). Re-checked 6 Dec.
- (leader, 29 Nov) desk-training SKILL.md: the real-money line now says the current goal is 70/100, matching CLAUDE.md (it still said 80). The trial counts in the 27 and 28 Nov notes are corrected per Sage.

## 6 Dec 2026 — Sage's card 6 (journal/2026-12-06-week.md)
- **Week:** no trades (account $493.77); 10 calls scored, 6 right; all calls 34 scored, 20 right (59%).
- **Changed:** desk-training SKILL.md section 1 — the margin rule's drop test is replaced (the 29 Nov test was met, 5 of 9 passing calls, but it measured overall call quality; thin shadows were 0 of 2, so the rule is kept). New test: keep unless margin shadows are right as often as the passing calls after 6+ shadows. Every call and shadow is now tagged "news-backed" or "no-news" (count only; evidence so far news-backed 7/9, no-news up moves 1/9).
- **Rejected:** the draft "too extended" rule (it would have skipped two right crash calls and saved none).
- **Kept:** the event-skip rule (1 case against, 4 for); the 6h refill fallback (no 6h-level calls scored this week; re-check 13 Dec); one call per coin (opposite shadows 3 of 5 right).

## 13 Dec 2026 — Sage's card 7 (journal/2026-12-13-week.md)
- **Week:** no trades (account $493.77); 6 calls scored, 4 right; all calls 40 scored, 24 right (60%).
- **Changed:** desk-training SKILL.md section 1:
  - A macro veto or macro "news-backed" tag expires 72h after its event, unless Atlas renews it with fresh dated news.
  - The news tag is split into coin/market and macro-only.
  - The distance from the 72h extreme is noted on every call.
- **Rejected:** the "late-move" rule as worded. Calls within 2% of the 72h extreme were 4/10, but the two calls that inspired it were outside the zone, and the rule would have blocked 4 right crash calls.
- **Kept:**
  - The margin rule: shadows 0/4 vs calls 9/15.
  - The 6h fallback: 2/2.
  - The event skip: shadows 2 saved, 2 missed. Idea to test: skip only against the prevailing drift.

## 2026-12-20 — Card 8 (Sage)
- **Added (1-week trial):** the near-extreme skip. A trigger fire tagged no-news and within 1% of the 72h extreme becomes a "near-extreme shadow", not a call. Card 8 data: the group went 4/10, against 26/41 (63%) for the other calls. Re-checked on card 9 (27 Dec); kept only if the shadows go 50% or worse.
- **Kept:**
  - The margin rule (shadows 0/6).
  - The 72h macro-veto expiry (veto shadows 2/2 saved).
  - The 4-hourly checks (between-run fires 1/4).
- **To do (leader):**
  - The scanner's "dip" label fires on post-spike coins (about 16 times in 3 days). Add a separate "spike-fade" setup with its own backtest, using Hawk's retest-and-fail entry.
  - check_setup uses the meme peer set for non-meme coins. Fix this alongside the scanner change.
- **Still open:**
  - The D08 peer-count mismatch.
  - The December jobs report date (Atlas, before 1 Jan).

## 27 Dec 2026 — Sage's card 9 (journal/2026-12-27-week.md)
- **Week:** no trades (account $493.77); 6 calls scored, 4 right; all calls 57 scored, 34 right (59.6%).
- **Changed (trial, from 27 Dec 16:10 run):** desk-training SKILL.md, refill rule. Levels are refilled only when (a) used, (b) wicked through, or (c) more than 4% from price; a refill may not move a level farther from price unless it was used or wicked through; each refill names its reason. Check on card 10 (3 Jan), with a drop condition in SKILL.md.
- **Kept:**
  - Margin rule: shadows 0/11 against calls 34/57; now standing.
  - Event skip: 3/3 PCE shadows saved.
  - One call per coin: the opposite PEPE shadow lost.
  - Near-extreme trial: kept with no data until 3 Jan. The two near-extreme fires on 25 Dec were caught first by the margin rule.
- **To do (leader, carried from card 8):** spike-fade setup and check_setup peer-set fix; D08 peer-count mismatch.
- **Done:** December jobs report date confirmed as 8 Jan 13:30 UTC (BLS).
