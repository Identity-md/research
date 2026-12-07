# IMD PICKS: what would most improve the accuracy of the #1 prediction

Research only. Nothing was published, bought, changed on the site or launched. Audit cutoff: **2026-12-07 00:23 UTC**. Every count is one row per game, at the earliest delivered forecast, with the original #1 exactly as issued. Sources are tagged like [audit] and listed in section 6. No code repository was built for this work.

## Answer in brief

1. **No tested change is shown to improve the #1 pick.** Every paired interval includes zero, and the latest period is almost empty (1 of 11 games settled at the cutoff).
2. **The lower-end ranking rule is already the current method.** Reports issued under briefs 8.1.0 (R25–R28, from 5 Dec) and 8.2.0 (R29–R32, from 6 Dec) state it as the reason for the #1. My replay of that rule matches the issued #1 on 33 of 35 current-brief games and on 11 of 11 games of the latest period. Recommending "rank by the lower end" would be recommending what is live. The pooled replay result (0.0 pp on 61 development games) compares the rule with *retired* policies: 60 of those 61 games predate it.
3. **Against the current method there is almost nothing to measure yet:** 21 settled games, on which the issued #1 won 15 (71.4%). Re-ranking the same menu changes 2–3 picks out of 35, so its ceiling is about one to two points of accuracy.
4. **What the current rule lacks is a real range.** On 15 of 30 current-brief menus every candidate carries the same ± band, so "highest lower end" is "highest point probability" under another name. Across all 78 menus with at least two candidates, the two rules chose differently only 6 times.
5. **One change to test first:** replace fixed bands with *logged scenario ranges* (section 5), in shadow, behind a cheap stop-early gate. It has no retrospective evidence. It is an untested idea, chosen because it is the only part of the rule that is not yet real, not because a gain was measured.
6. **Public record:** rendered at 03:46 UTC on 7 Dec, the Track Record page showed 33 wins and 10 losses (76.7%) on 179 counted cards, 24.0% of them verified (30–10 nine minutes earlier). This audit, per game and at the original #1, finds 58 wins and 24 losses (70.7%) with 85.4% verified, or 55–24 (69.6%) if three overtime wins are left ungraded.

## 1. Audit of the public Track Record

### 1.1 What the page itself showed

The page was rendered twice in a headless browser after the audit cutoff, with no wallet connected:

| Counter on https://imdpicks.com/#/record | 03:37:36 UTC | 03:46:04 UTC |
|---|---|---|
| Analyses delivered | 29 | 29 |
| Primary forecasts, pre-event | 179 | 179 |
| Wins / Losses / Voids | 30 / 10 / 0 | 33 / 10 / 0 |
| Pending | 19 | 16 |
| Needs verification | 120 | 120 |
| Results verified | 40/179 · 22.3% | 43/179 · 24.0% |
| Primary forecast accuracy | 75.0% · 30/40 | 76.7% · 33/43 (Wilson 95% 62.3–86.8) |
| Abstentions (no-pick verdicts) | 152 | 152 |

The second render also opened the page's detail panels. *Why picks need verification:* settlement rule not recognized 76, market or selection requires review 32, team or competitor could not be matched 12. *Advanced metrics:* "Primary forecasts won, pre-event 63/87 · 72.4%"; wagering results 6 wins and 3 losses with 152 abstentions; a hypothetical return of +2.67 units on 9 picks the page treats as price-recorded; a Brier score of 0.213 for most-probable winners.

How to read this:

- The page counts **cards, not games**: a game ordered in several reports is counted each time [index]. Its 179 cards compare with 116 games here.
- The counters move as games finish: three pending cards became wins in nine minutes. Both renders are after the cutoff (3 h 14 min and 3 h 23 min), so they are not the cutoff state, and roughly a third of the page's Ethereum RPC calls returned an error while loading, so a counter may be incomplete.
- The replay of the page's data route had predicted 165 countable cards [members]; the page shows 179. The difference of 14 is not reconciled. The page gives totals only, so its 33–10 cannot be matched card by card to the per-game audit below.
- **The public percentage rests on 43 of 179 cards.** 120 cards are unsettled because the page's own settlement logic does not recognise their rule, market or team. Its second figure, 63/87 = 72.4% per card, is close to the per-game rate found here.
- The page's +2.67 units on 9 picks is its own bookkeeping on recorded prices. This audit found no independently timed quote (section 2.6), so it is not treated as a measured return.

### 1.2 Per-game audit at the original #1

Inventory [index][members]: 32 orders, 29 delivered (R09 refused, R10 and R15 never completed), 226 slots, 202 delivered, **116 distinct games**, 86 repeat slots. 29 of 29 result hashes and 49 of 49 report files verify, and all 202 delivered slots were published before the start. For each game only the earliest delivered card counts. A later card never replaces it, and an alternative never replaces a losing #1 [policy].

Two cohorts are reported, because the page cannot display 20 of the 116 games (15 have no #1 in the original report; 5 R06 cards name a #1 that the page's Markdown parser does not surface) [members][audit]:

| Cohort (earliest card per game) | Games | W | L | Push | Void | Pending | Unverified | No #1 issued | W/(W+L) | Wilson 95% | Share verified |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Displayable on the page, overtime wins counted | 96 | 58 | 24 | 0 | 0 | 14 | 0 | 0 | **58/82 = 70.73%** | 60.1–79.5 | **82/96 = 85.42%** |
| Same, overtime wins left ungraded (strict) | 96 | 55 | 24 | 0 | 0 | 14 | 3 | 0 | 55/79 = 69.62% | 58.8–78.7 | 79/96 = 82.29% |
| All delivered games, overtime wins counted | 116 | 62 | 25 | 0 | 0 | 14 | 0 | 15 | 62/87 = 71.26% | 61.0–79.7 | 87/116 = 75.00% |
| Same, strict | 116 | 59 | 25 | 0 | 0 | 14 | 3 | 15 | 59/84 = 70.24% | 59.8–79.0 | 84/116 = 72.41% |

Sources: [audit] and [paired] agree on every grade. Share verified = (W + L + push + void) / games.

**The three overtime games.** R05#1 Boston (p 0.747), R24#10 Colorado (0.59) and R24#11 Carolina (0.76) each won 4–3 in overtime [scores-hockey]. The graders marked them unverified because the reports do not say how the cited bookmaker settles overtime. The forecasts themselves are two-way: R05 lists Vancouver 25.3% and Boston 74.7% with no draw [R05], and R24 gives two moneyline outcomes for a "full game" (0.59 and 0.41) [R24j]. A two-outcome probability that sums to one is a forecast of who wins the game, so I count them as wins and show the strict reading beside it. R24's own note "overtime treatment not verified" is why the strict row stays in the table. In the method comparisons of section 2 these rows stay ungraded, as locked; all arms hold the same pick there, so no paired difference depends on them.

**Not counted, and why.** *No #1 issued (15):* the 14 bouts of UFC report R01, which gives win estimates but never names a primary, and R02 Manchester City–Arsenal, an explicit no-pick. They have no selection to grade and are never filled from an alternative or a favourite. Two R01 bouts were cancelled; with no #1 they create no void. *Pending (14):* not final at the cutoff: 8 NFL/NBA, 5 NHL, 1 UFC bout on 12 Dec. Five of them finished after the cutoff (2 W, 3 L); those results are in no figure here.

**By sport (116 games, strict grades)** [paired]:

| Sport | Games | W | L | Pending | Unverified | No #1 | W/(W+L) | Verified |
|---|---|---|---|---|---|---|---|---|
| Soccer | 36 | 23 | 12 | 0 | 0 | 1 | 65.7% | 97.2% |
| NHL | 36 | 20 | 8 | 5 | 3 | 0 | 71.4% | 77.8% |
| NFL | 15 | 7 | 4 | 4 | 0 | 0 | 63.6% | 73.3% |
| NBA | 9 | 5 | 0 | 4 | 0 | 0 | 100% | 55.6% |
| UFC | 16 | 1 | 0 | 1 | 0 | 14 | 100% | 6.3% |
| WTA | 4 | 3 | 1 | 0 | 0 | 0 | 75% | 100% |

By market [paired]: moneyline/1X2 41–20 (67.2%), spread 6–1, total 6–2, team total 4–0, other 2–2. By report format [audit]: report.json 39–18 (68.4%), Markdown-only 20–7 (74.1%).

### 1.3 How missing results could bias the rate

- **Direction unknown.** Completed-game accuracy is biased only if unsettled games differ from settled ones. They do differ in kind: UFC is 1/16 verified against soccer 35/36, and every pending game is a late NFL, NBA or NHL start or a future bout. I do not infer a direction from the stated probabilities of the missing games (mean 0.67), because a stated probability is not an outcome.
- **Bounds.** Displayable cohort, 14 pending all lost or all won: 58/96 = 60.4% to 72/96 = 75.0%. Strict reading with the three overtime games as losses: 55/82 = 67.1%.
- **The page's own gap is far larger.** 120 of its 179 cards await verification, and its 76.7% rests on 43 cards. The other cards are unsettled for the reasons the page lists (settlement rule not recognized 76, market or selection needing review 32, team not matched 12), so the public figure describes only the cards its settlement logic can handle, not the #1 picks as a whole. If those win more or less often than the rest, the figure is biased in that direction.
- **Repeats.** Counting every card over-weights games ordered several times. The earlier study's 120 graded rows sat on 65 games.
- **Displayed #1 is not always the issued #1.** On 15 of the 23 earliest Markdown cards the page's parser shows a different rank-1 than the report's stated primary, and 8 R11 cards show a blank "No (model complement)" entry at p 0.84–0.97 that cannot be graded [md-replay][audit]. Example R11#12: the issued #1, Racing Santander to win (p 0.448), lost 1–2; the page shows "corners over 8.5" (p 0.851), which happened (18 corners). A replayed tally of what the page *displays* on the 96 earliest cards gives 53–19 with 14 pending and 10 not gradable. That is a reconstruction of display logic, not a page count, and not the record of the issued picks. Reports with report.json (R13 onward) show the declared primary.

Source reliability: when their own machines re-read them, the soccer score sources (7 of 7), 14 NFL/NBA sources and one tennis source did not all hold [scores-soccer][scores-nfl-nba][scores-mma-tennis]. A later independent re-fetch agreed on venue and score for 21 soccer games [form-soccer]. Tennis rests on one site. NHL grades use the league's own score feed plus a second source for all 36 games.

### 1.4 The earlier Swarm study (job 9a26a795)

It is accessible and was re-derived [old-denoms][old-comps].

| Its claim | Verdict |
|---|---|
| 26 orders, 197 slots, 97 events at 2026-12-05 21:07 UTC | Reproduced. Six later orders (R27–R32) add 19 games. |
| 84 W, 36 L, 1 push, 29 pending, 47 ungradeable; 70.0% | Arithmetic reproduced, but it counts **slots**: the 120 graded rows sit on 65 games (55 repeats). One quarter-line half-win is scored as a full win. |
| "46/65" per-game figure | Uses the earliest *readable* primary, which swaps in a later card when the first has none. Under this goal's rule the figure at its cutoff is 33/46 = 71.7%, with 47.4% verified. |
| 70–80% picks won 13/19 | Slot level; 8/9 per game. Too few to judge. |
| Book comparison on 83 rows (Brier 0.2109 vs 0.2114); +9.41 units on 109 rows | Arithmetic only. 30 of 83 rows lack an in-window odds time; no quote time is independently verified; returns include no-bet rows. |
| Five proposed changes | None was tested ("validation: not run"). **Proposal 5, rank markets by the lower end of the range, has since gone live in briefs 8.1.0 and 8.2.0** (section 2.1), still without validation. |

## 2. Changes tested against the current method

### 2.1 What "the current method" is

The 101 games with a #1 were issued under five successive policies. The brief version is the `briefVersion` field of each report.json; the reason is `reports[i].primary.why`.

| Policy (reports) | Games with a #1 | How the #1 was chosen, in the report's words |
|---|---|---|
| Markdown-only (R01–R11) | 28 | Analyst's lead market; several 1X2 picks below 50% |
| Brief 7.3.0 (R13–R14) | 4 | Author's judgment of the most robust market |
| Brief 8.0.0 (R17–R24) | 34 | Most likely or best-evidenced outcome, by judgment (R17: "Most-likely full-game outcome with the strongest evidence"); R24: "Tier applies the point-probability and quote thresholds mechanically" [R24j] |
| Brief 8.1.0 (R25–R28) | 24 | "highest lower bound of full-win probability among the checked core markets" [R26j]: 20 of 21 slots in R26–R28 (R25 has unpriced team totals and other wording) |
| Brief 8.2.0 (R29–R32) | 11 | "Highest lower-bound full-win probability … among the supported common-market candidates" [R29j]: 13 of 13 slots in R29, R31, R32 |

R30 is a Markdown-only card issued on 6 Dec and is placed with 8.2.0 by date. **So the current method already ranks by the lower end.** Any honest test has to compare against R25–R32, not against the pool of all reports.

### 2.2 The replay, by policy

Arms, fixed before any withheld result was opened [locks]: **A** = the issued #1. **C** = highest stated point probability. **B** = highest stated lower end. C and B choose from the same menu: moneyline/1X2, main spread, main total, each with a stated range; probabilities conditional on a decision; quarter lines excluded; A kept when it is not on the menu or fewer than two candidates qualify; within 0.005 of the top, A is kept. The favourite and bookmaker probabilities are benchmarks, not changes. A third change slot was left unused (section 3).

Selections and settled results at the cutoff, split by policy (computed from the lock files [locks] and the graded ledger [paired]):

| Policy | Games with #1 | B ≠ A | C ≠ A | Settled | A wins | B wins | C wins | B-only / A-only wins |
|---|---|---|---|---|---|---|---|---|
| Markdown-only | 28 | 14 | 12 | 27 | 20 | 20 | 21 | 4 / 4 |
| 7.3.0 | 4 | 1 | 1 | 4 | 3 | 4 | 4 | 1 / 0 |
| 8.0.0 | 34 | 7 | 6 | 32 | 21 | 21 | 21 | 2 / 2 |
| **Older policies together** | **66** | **22 (33%)** | **19** | **63** | **44** | **45** | **46** | **7 / 6** |
| 8.1.0 | 24 | 2 | 2 | 20 | 15 | 16 | 16 | 1 / 0 |
| 8.2.0 | 11 | 0 | 1 | 1 | 0 | 0 | 1 | 0 / 0 |
| **Current method (8.1.0 + 8.2.0)** | **35** | **2 (5.7%)** | **3 (8.6%)** | **21** | **15 (71.4%)** | **16** | **17** | **1 / 0** |
| All | 101 | 24 | 22 | 84 | 59 | 61 | 63 | 8 / 6 |

Reading it:

- **Against retired policies** (63 settled): applying the lower-end rule would have changed a third of the picks and gained one net win, +1.6 pp (95% interval −10.4 to +13.7). This is what the pooled figures below mostly measure.
- **Against the current method** (21 settled): B differs in outcome on one game (R26#9): +4.8 pp, 95% interval −11.4 to +22.7, exact McNemar p = 1.0. C differs on two (R26#9, R29#1): +9.5 pp, −7.4 to +28.9, p = 0.5. **Nothing is established.**
- The two games where my replay of B departs from the issued #1 under brief 8.1.0 are not rule differences. In R26#9 the report notes the Eagles' lower bound is "within 1.3 points of Over 37.5" and prefers the Eagles on quarterback news; my tie band is 0.5 points. In R27#3 the report ranks "meaningful priced outcomes" and names Under 3.5, although its own 1X2 table gives Milan p 0.76 with lower end 0.70; it does not say why Milan was left out [R27j].

### 2.3 Chronological comparison as locked

Split fixed in advance at 2026-12-06 00:00 UTC. *Development*: forecast and result both before the split (77 games, 61 settled pairs). *E*: forecast before, result after (28 games, 22 settled). *F*, the latest period: forecast on or after the split (11 games, 1 settled). E and F were locked blind and graded once [locks][paired]. Intervals are Tango 95% for paired differences; p is exact McNemar.

| Comparison | Set | n | New-only / current-only wins | Hit new vs current | Change | 95% interval | p |
|---|---|---|---|---|---|---|---|
| B − A | Development | 61 | 6 / 6 | 72.1 vs 72.1 | 0.0 pp | −12.0 to +12.0 | 1.0 |
| C − A | Development | 61 | 6 / 5 | 73.8 vs 72.1 | +1.6 pp | −9.9 to +13.3 | 1.0 |
| B − C | Development | 61 | 0 / 1 | 72.1 vs 73.8 | −1.6 pp | −8.7 to +4.4 | 1.0 |
| Favourite − A | Development | 42 | 0 / 4 | 64.3 vs 73.8 | −9.5 pp | −22.1 to −0.4 | 0.125 |
| B − A | E + F | 23 | 2 / 0 | 73.9 vs 65.2 | +8.7 pp | −6.9 to +26.8 | 0.5 |
| C − A | E + F | 23 | 3 / 0 | 78.3 vs 65.2 | +13.0 pp | −3.1 to +32.1 | 0.25 |
| B − C | E + F | 23 | 0 / 1 | 73.9 vs 78.3 | −4.3 pp | −21.0 to +10.6 | 1.0 |
| Favourite − A | E + F | 20 | 2 / 3 | 55.0 vs 60.0 | −5.0 pp | −29.2 to +19.5 | 1.0 |

- **The development rows are not a test of the current method.** 60 of the 61 pairs come from Markdown-era, 7.3.0 or 8.0.0 reports; the one 8.1.0 pair (R25#2) is a fallback where B equals A by rule.
- **The latest period F alone:** 11 games, 1 settled (R29#1): A and B lost, C won. Ten were pending. B equals the issued #1 on all 11. The final-period comparison is therefore empty, which is why section 4 designs a prospective test.
- E + F is one kickoff day, so tests that allow for games sharing a day carry no information here. An earlier 50-pair pass (+6.0 pp for both B and C) [dev-paired] is superseded: it lacked the menus of ten development games, which were later recovered [locks].

### 2.4 Does the lower end add anything over the point probability?

The inputs left this question almost nothing to work with, and the pooled B − C rows above should not be read as a test of the idea.

- **B and C chose differently on only 6 of the 78 games** that have two or more qualifying candidates: R11#4, R11#10, R11#11, R11#12, R23#3, R29#1. On those six, C won 5 and B won 3; the two games that differ in outcome (R11#4, R29#1) both went to C. Six games cannot support a conclusion either way.
- **Many ranges are one fixed band.** On 18 of the 78 games every candidate has the same distance from p to its lower end, so B equals C by construction. That is 15 of the 30 current-brief games (all twelve NFL games of R26 use one band per game, ±0.15 to ±0.22; two R27 soccer games use ±0.06; one R25 game ±0.10), against 3 of 48 in older reports. Under 8.2.0 the bands do vary (0 of 9 are uniform).
- The stated ranges are the authors' sensitivity bands. None is validated as a realistic range, and none was built from logged model refits. I did not substitute an invented range: that would have been a hindsight construction.

**Conclusion for the goal's question:** whether ranking by the lower end of a *realistic* range improves the choice is **untested**, because no realistic range exists in the record. With the stated bands it is indistinguishable from ranking by p.

### 2.5 Cases where the #1 would change

| Game | Issued #1 | Alternative rule's pick | Why it changes | Result |
|---|---|---|---|---|
| R26#9 Philadelphia at Arizona (8.1.0) | Eagles to win, p 0.599, lower 0.419 | B and C: Over 37.5, p 0.612, lower 0.432 | Every candidate has the same ±0.18 band, so the lower end only repeats the point order; the report overrode a 1.3-point gap on quarterback news | Eagles lost 38–39; Over won |
| R29#1 Pittsburgh v San Jose (8.2.0) | Over 5.5, p 0.60, lower 0.52 | C: San Jose +1.5, p 0.65, lower 0.515 | San Jose has the higher p but a wider band; the lower end keeps the Over by 0.005 | Over lost; San Jose +1.5 won |
| R23#3 Arsenal v Tottenham (8.0.0) | Under 2.5, p 0.528, lower 0.447 | B: Tottenham +0.5, p 0.504, lower 0.464 | The clearest lower-end case: a narrower band beats a higher p. Prices were alike (0.505 vs 0.500) | Both won |
| R27#3 Parma at AC Milan (8.1.0) | Under 3.5, p 0.593, lower 0.533 | B and C: Milan to win, p 0.76, lower 0.70 | The report's "meaningful priced outcomes" did not include the favourite; no reason given | Both won |
| R05#2 Ottawa at Nashville (Markdown) | Under 6.5, p 0.569, lower 0.503 | B and C: Nashville +1.5, p 0.738, lower 0.636 | Older reports led with the analyst's market, not the most likely one | Both won |

### 2.6 Comparable odds, the favourite and bookmaker probabilities

**No independently timed quote exists for any of the 116 games** [quotes]. The prices in the reports are the reports' own transcriptions. Their hash proves they were written before the start, not when the book showed them. So: **returns are untested (N = 0)**, and no price is shown in this report. The figures below use those report-stated prices, where one book quoted every outcome of a market together (84 of 116 games), as a proxy only.

- **Favourite baseline** (the side with the highest margin-free probability, each outcome's 1/odds divided by the sum over all outcomes): 27/42 against A's 31/42 in development, 11/20 against 12/20 in E + F. It never beat the issued #1.
- **Margin-free bookmaker probabilities** on A's moneyline/1X2 games: the book's Brier score was slightly better than A's stated p: 0.1963 vs 0.2088 (development, n = 34) and 0.1983 vs 0.2061 (E + F, n = 12). No interval was computed; the sign agrees in both periods.
- **Comparable prices.** Keeping only pairs whose margin-free probabilities are within 0.05 of each other: B − A = −6.5 pp on 31 development pairs (−22.5 to +8.4) and 0 on 16 E + F pairs, where one pick switched. Most switches go to +0.5/+1.5 handicaps or alternative totals at shorter prices, so the unmatched gains cannot be read as skill. Of the three current-brief switches, only R29#1 is price-comparable (0.634 vs 0.645).
- **Coverage** is identical by design: every arm names a pick on the same games.

## 3. Signals available before the forecast

Each signal was tested alone against a fixed base on games it could be joined to with values dated before the forecast. **None shows a measured gain on IMD games.**

| Sport and signal | Free source and reuse | Result | Label |
|---|---|---|---|
| Soccer, opponent-adjusted form | OpenFootball results (CC0) | History: +4.7 pp over a home-advantage-only model, n = 1,606 (95% +2.2 to +7.2). On IMD games: 11 of 21 joins had home and away reversed and were excluded, not repaired. Valid n = 10: A 6, base 4, form 5 wins; form − A = −10 pp (−28.6 to +8.6). Inputs were 73–76 days old [form-soccer][sig-soccer] | Measured on history; inconclusive on IMD |
| Soccer, xG | No free reusable source with publication times for these leagues (MLS only) [avail-soccer] | 0 of 36 covered | Untested |
| Soccer, confirmed line-ups | Published about an hour before kickoff; IMD researches 1–4 days ahead | 0 of 36 | Untested |
| NHL, opponent-adjusted form | Wikipedia season pages (CC BY-SA) | n = 7 after removing one overtime game: A, base and form each 5 wins [sig-hockey]. No pinned page revisions | Measured, no difference |
| NHL, shot quality and starting goalie | MoneyPuck is non-commercial; goalie confirmations come hours before the game with no reusable archive | 0 of 25 | Untested |
| NFL, opponent-adjusted form | nflverse-data (CC BY 4.0; the underlying schedule file has no licence) | Same side as IMD on all 14 applicable picks; 2 settled in development. History: +7.6 to +14.3 pp over home-only [sig-nfl] (two of its sources did not re-verify) | No pick changes |
| NBA, form | Archived ratings (CC BY 4.0) and Wikipedia | n = 3: form 2, A 3. The one changed pick lost [sig-nba] | Inconclusive |
| NBA, pace and expected minutes | No reuse-cleared feed; the league injury report bars reuse | 0 of 9 | Untested |
| UFC, styles and opponent quality | Wikipedia/Wikidata; fight-stat scrapes have unclear data rights | 14 of 16 bouts have no #1 to test; boxing has 0 games [sig-combat] | Untested |
| Tennis, surface serve and return | Free samples incomplete | 0 of 4 WTA matches with full features [sig-tennis-cricket] | Untested |
| Cricket, format and pitch | Cricsheet (ODC-BY) | 0 cricket games in the record | Untested |

The sports with enough games to matter are soccer and NHL (36 each). Soccer form has the best free licence but a stale feed; it is the second candidate after the test in section 5. Line-ups, goalies and minutes cannot be back-tested honestly: using who actually started would be using information the forecast did not have.

## 4. Chronology, calibration and what the sample allows

- **Sample:** 84 settled games in total; 61 in development; 22 in E; 1 in the latest period; 21 under the current method.
- **How often did 70% picks win?** Issued picks stated between 0.65 and 0.75 won **18 of 23 = 78.3%** at a mean stated 0.685 (Wilson 58.1–90.3): 13/16 in development, 5/7 in E + F [paired]. Counting the overtime games adds one win to this band (19/24).

| Stated p of the issued #1 | Settled | Wins | Rate |
|---|---|---|---|
| below 0.50 | 8 | 3 | 37.5% |
| 0.50–0.55 | 5 | 2 | 40.0% |
| 0.55–0.65 | 42 | 31 | 73.8% |
| 0.65–0.75 | 23 | 18 | 78.3% |
| 0.75–0.85 | 6 | 5 | 83.3% |

  All eight picks below 0.50 are Markdown-era 1X2 picks; the current rule no longer issues them. Bins are too small to call the method calibrated or not. Brier of the stated p: A 0.1957, C 0.1963, B 0.1983 (development); 0.2133, 0.1838, 0.1951 (E + F). The lower end is never scored as a probability.
- **Returns:** not assessed. No verified odds.
- **Measured:** the audit counts; the paired replays (all inconclusive); calibration bins; the favourite and bookmaker proxies on report-stated prices; form on history.
- **Untested:** the current method against any change on an adequate sample; a realistic range; returns and price-matched skill; every signal other than form; form on the latest period.

### Prospective side-by-side test (designed, not started)

The record cannot settle the question, so the test is fixed here before any game it would use.

**Arms, per game, logged in report.json before publication.** A: the issued #1 under the current brief (published as today). R: the same lower-end rule, with each candidate's range taken from logged scenarios (section 5). C: highest point probability, logged as a diagnostic that separates the effect of the range from the effect of the menu. Only A is shown to the public.

**Stage 0: is there anything to test? (150 registered games, about two weeks at the recent 13 games a day; no results needed.)** Measure how often R names a different #1 than A, the share of menus whose ranges are not one uniform band, and the run time. **Stop and drop the change** if R differs from A on fewer than 15% of games, or if fewer than 90% of multi-candidate menus have candidate-specific ranges, or if fewer than 95% of runs finish within 60 minutes. The 15% line is set from this record: under the current briefs, re-ranking changed 2 of 35 picks (5.7%) and 1 of 21 results (4.8%), and at that rate a change can move accuracy by about one point and no feasible trial can detect it.

**Stage 1: accuracy (only if Stage 0 passes).** Fixed sample, set once from the Stage 0 disagreement rate d and never revised: N = 120 / (0.58 × d) registered games, rounded up to the next hundred. The factor 0.58 is the share of changed picks that changed a result in the replay (14 of 24). 120 result-changing pairs give about 89% power if the new arm wins 65% of them. At the 15% gate that is 1,400 games, about 108 days at the recent pace; more disagreement needs fewer. One readout, 21 days after the last start, no interim looks.

| If results differ on this share of games | Games needed for 120 such pairs | Pairs in 800 games | Power at 800 games | Accuracy gain if the new arm wins 65% of them |
|---|---|---|---|---|
| 4.8% (current method, this record) | 2,500 | 38 | 0.40 | +1.4 pp |
| 7.5% | 1,600 | 60 | 0.56 | +2.3 pp |
| 10% | 1,200 | 80 | 0.72 | +3.0 pp |
| 15% | 800 | 120 | 0.89 | +4.5 pp |

**Adopt R only if all hold at the readout:** the lower 95% bound of R − A is above zero after allowing for games that share a run; exact McNemar p < 0.05; the stated-p Brier score of R is not worse than A's by more than 0.01; the share verified does not fall by more than 5 points; at least 98% of games have both arms logged before the start; at least 95% of runs finished within 60 minutes; and the price check below passes.

**Price check without verified quotes.** Adoption does not depend on independently timed odds, because no free source supplies them (section 5). Both arms choose from one menu priced in one snapshot inside the same run, so the *relative* price of the two picks is known even when the exact quote time is not. Record that snapshot's margin-free probability for each arm's pick wherever one book quotes every outcome together (72% of games in this record; require at least 70%). R passes if its picks are not shorter-priced than A's by more than 0.03 on average, and if R − A is not negative among pairs priced within 0.05 of each other. This shows the gain is not bought with shorter prices. It supports no claim about returns, which stay untested, and no price is displayed on its strength.

**Drop** if Stage 0 fails, if the upper 95% bound of R − A is below +1 pp, or if a safeguard fails because of the change. **Otherwise inconclusive:** keep the current method.

## 5. Recommendation: one change to test first

**Give every candidate a logged scenario range, and keep the current lower-end rule.** For each of moneyline/1X2, main spread and main total, compute the win probability under a fixed, named set of at least five scenarios frozen per sport before the test: the base model; a short form window; a season-long window; home advantage moved against the pick by its standard error; the pick's most doubtful listed starter, goalie or quarterback out. The lower end is the lowest scenario value, the upper end the highest, and the table is written into report.json before publication. A candidate without the full table has no range and cannot be ranked.

Why this and not something else:

- The ranking rule itself is live and cannot be "tested first". Its range input is the part that is still a placeholder on half the current menus (section 2.4), and it is the element the goal's own question depends on.
- Re-ranking alone (C) has a ceiling of one to two points under the current method. The favourite baseline was worse than the issued #1. No signal showed a gain on IMD games.
- **It is unproven.** There is no retrospective evidence for it, because the replay could only use the stated bands. Stage 0 exists so that two weeks of shadow logging, with no outcomes, decides whether a full trial is worth running. If it fails, test soccer opponent-adjusted form next, once a current CC0 or CC BY results feed is found.

Two record-keeping fixes need no test and remove most unverifiable rows: name exactly one #1 on every game (15 games had none), and state the settlement scope in words ("including overtime", "90 minutes plus stoppage"), which would have settled the three overtime games. Changing the site's Markdown parser is outside this research.

**Free sources, update frequency and use**

| Need | Source | Refresh | Reuse and limits |
|---|---|---|---|
| Arms, ranges, scenario tables, lock times | IMD's own hashed reports and on-chain completion log | Every run | Own data; the hash proves "before start" |
| Results | Official league result pages, with a second source | Daily, with links | Facts; cite, do not copy pages. Tennis had a single source |
| Form inputs for scenarios and soccer | OpenFootball (CC0); Wikipedia season pages (CC BY-SA, pin the revision id); nflverse-data (CC BY 4.0) | Each run; skip when the latest result is more than 10 days old | OpenFootball was 73–76 days stale in this record |
| Relative price of the two arms | The DraftKings line as published by ESPN, which the reports already read and the site already displays as no-vig percentages | One snapshot per run, stored with its fetch time inside the hashed report | Internal comparison only; not republished; quote time not independently verified |
| Independently timed odds, returns | **None found.** 196 archive look-ups found no usable pre-start capture (96 failed and remain unchecked) [quotes] | — | Returns stay untested; prices stay off the page |
| Not usable | MoneyPuck (non-commercial), NBA injury report and line-up feeds (reuse barred), fight-stat scrapes (data rights unclear) | — | Free to view is not permission to reuse |

## 6. Sources and what is missing

Results of this goal (each is `https://api.imd.fun/artifacts/` followed by the hash): [audit] 53c069e80202ecd0c60223b3aeb09233bf907b618b2c06c0e18d19851f59c1df · [members] c346c4ef35f77831d7f4a49d1626d10fe0cecc14f83c84f20939f2a08c194647 · [paired] f89bd89fbd2ee08e7efdc57022da78800a557cb034b383e1c3d3df6fb9c3e2b6 · [locks] 0af4f1869298a408d36ef392e68c2d01ee55902bd302eb3e55f7a97b5e876700, 6bedcbd1dfd59ac8894c6e954e4e98d5964583ccbfe97924d119df21d326e159, f01c6bd474c65526b4c752a773d38a92471d7df2ef7132e6c08f28ccfb8e6cf4, 39a34a2edf6fbedc0ac17f176d355ba875bedbc8d2ab71e3fa284c747fd6fbd1, c5838477e304caa0fa278ae1e8e2b7a6bc3d846d98ec89805fee4b7596b749aa · [scores-soccer] ba5a8f462f6858de0bda36c03011e6ad97f7dd6c26d205aac1b8eb9f6cc1d997 · [scores-hockey] 41d22e725c86e2ed97fa9ff59cff750223b58feb56fcd2a56e267fb14d47477a · [scores-nfl-nba] ddd4e2ad4db062453d6d94508fc318a6bbf2e7497d73a5ddb54e8f02f3f0d811 · [scores-mma-tennis] 78862bfbb7d8c3556fe377df2ec809c52cf3e0b4de885358fc95ff29eb6dd7c8 · [dev-paired] ca06a59b8542b319a91c102a8afc91d76ebfd277c87a981c36245b0055166905 · [policy] c9bccea4cb58bc9ec88523335b2bc5a0257bb001e3032ffaac5c411958c8777d · [index] a0a3e9a07dabb51fd871e3add7735d1cb858b84f61e4e6419dafe6811b75bfaf · [quotes] 7c572e5128f7d98e441ab0c1e3f2916ea07a620af98eac0388b0419260f8e896 · [design] 6103600771ed1fd3e8926f9f6c5be067cb7a965101ef344becdef08f79f3a1a5 · [md-replay] 36a6bf0c0a1f7ddd69d11cc1b43c5090f6766ddef7b157cc38c5a7279bc2cf01 · [form-soccer] 978ae22d0cd311d2867a1cec405e22589835b0e0cd27bb7180cb8e6db9ac6526 · [sig-soccer] 55418231b0474c0735e70fca2280579895127e54d374e56de7532f6fd469a752 · [sig-hockey] f42e4567b13a4818999636900afd409f087251284ae47ff30f5c631dec904930 · [sig-nfl] 107441a4e0e82bff19be653273dc123064f71ff78ef6d36b17a5e4f2284afbca · [sig-nba] 8259520cb6355d2d18c11fc98fd1d05209f8bc3e2a599988db9f12a0e20244b5 · [sig-combat] b30f224c4c6729aca4cf7566eec0132099daf108e2b53b14839543bd71310b4a · [sig-tennis-cricket] 80a5a0ebe42d6ea7dbc75427a626b9efb0a8b03b053368d262032b0972f8b572 · [old-denoms] 51cfecab7e749c399a0dcac14702efa7ca96430e647f8c6c2b8ab1611ef56fc5 · [old-comps] 9441f26c1ffae965eb1d4247a8c6020d7966f002c4069a6b76f32672c42f315b · [avail-soccer] 3b726a197dfc283eefe68e55430473cdda13181ab985e8c4c8032977816e6e71.

Original IMD reports (same address form): [R05] ce596c4e5d8c86d95b5e0141489c9a5470b86726bfb78c37baeca0ade159943d · [R24j] e4f2bc24bbcc305e0d4d9526346f09ae57a24db8ad7e23ff7d036ef3dd2a8ecd · [R26j] a88b063410b876e3409dac1ff6bb511da0660c331b0a3f351223b35b6a13cf09 · [R27j] 2b6b93c65061736512cf24873991e2286fa460d09b14f6301555ba8cabc822b8 · [R29j] b5a7e51d8ddda59a0e2db740d768f0d2e8bde6373fa87780f3aedf4d96a888b6. Every other report is linked by hash in [locks]. Track Record page: https://imdpicks.com/#/record. Earlier study: https://explorer.imd.fun/jobs/9a26a795-0f30-4649-bd66-ab0f7e7c8c63. The trial statistics (Tango interval, exact McNemar, run-level adjustment) follow [design].

**What is missing.** A per-card reconciliation of the page's 179 cards and a capture of the page at the cutoff itself; any independently timed quote; a realistic range in any issued report; enough settled games under the current method; a current free soccer results feed; official results for tennis. The brief-version split in section 2 was computed for this report from the public report.json files and the lock files, and the page counters were read twice by one party; neither has been repeated by a second party.

## 7. Ledger: the earliest original #1 for each of the 116 games

Rule = policy the report was issued under (MD = Markdown-only; 8.2* = R30, Markdown card dated in the 8.2.0 window). Research UTC is month-day and time in 2026 with its basis: PR printed research time, EC explicit evidence cutoff, PP publication time used because the printed time is missing or later than publication. Grade at the cutoff: W, L, pend, U (OT win) = won in overtime and ungraded under the strict reading, UMP = no #1 issued. TR: E = displayable on the Track Record, X = not displayable. Prices are omitted: no quote time is verified. Long text is cut with "…"; full wording, ranges, verdicts and source locators are in [audit] and [policy] (40 rows there carry paraphrased fields, marked "^").

| Card | Rule | Sport | Game | Research UTC | Original #1 | p | Market | Line | Period | Grade | TR |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R02#1 | MD | Soc | Manchester City at Arsen… | 11-29 14:51 PR | — | — | — | — | 90 minutes… | UMP | X |
| R06#6 | MD | NBA | Memphis Grizzlies v Los… | 11-29 19:47 PR | Los Angeles Lakers to w… | 0.57 | moneyline | — | full game | W | X |
| R06#7 | MD | NBA | San Antonio Spurs v Bost… | 11-29 19:47 PR | San Antonio Spurs | 0.62 | moneyline | — | — | W | X |
| R06#5 | MD | NFL | Los Angeles Chargers v N… | 11-29 19:47 PR | New England Patriots | 0.56 | moneyline | — | — | W | X |
| R06#4 | MD | NFL | Arizona Cardinals v Wash… | 11-29 19:47 PR | Washington Commanders t… | 0.62 | moneyline | — | full game | W | X |
| R05#1 | MD | NHL | Vancouver Canucks at Bos… | 11-29 18:56 PR | Boston Bruins | 0.747 | moneyline | — | — | U (OT win) | E |
| R08#2 | MD | WTA | Valentina Ryser v Elena… | 11-30 01:20 PP | Elena Pridankina | 0.61 | Match winner | — | full match | W | E |
| R08#4 | MD | WTA | Jenny Lim vs Sarah Iliev | 11-30 01:20 PP | Jenny Lim | 0.57 | Match winner | — | full match | L | E |
| R08#3 | MD | WTA | Zhang Shuai v Darya Asta… | 11-30 01:20 PP | Zhang Shuai | 0.70 | Match winner | — | full match | W | E |
| R08#1 | MD | WTA | Lisa Pigato vs Anna-Lena… | 11-30 01:20 PP | Lisa Pigato | 0.66 | match winner… | — | full match | W | E |
| R05#2 | MD | NHL | Nashville Predators v Ot… | 11-29 18:56 PR | Under 6.5 | 0.569 | Total 6.5 | 6.5 | full game (… | W | E |
| R05#3 | MD | NHL | New York Rangers v Carol… | 11-29 18:56 EC | Carolina Hurricanes | 0.717 | Moneyline | — | Full game (… | W | E |
| R07#3 | MD | NHL | Pittsbur… v Columbus Blu… | 11-29 22:59 PR | Columbus Blue Jackets | 0.739 | puck line | +1.5 | full game (… | W | E |
| R06#3 | MD | NHL | Chicago Blackhawks v Win… | 11-29 19:47 PR | Winnipeg Jets to win | 0.70 | moneyline | — | full game | L | X |
| R05#4 | MD | NHL | Montreal Canadiens at Ut… | 11-29 18:56 PR | Montreal Canadiens | 0.747 | puck line (s… | +1.5 | — | W | E |
| R11#9 | MD | Soc | Real Madrid at Real Soci… | 12-02 02:47 PR | Real Madrid | 0.576 | Match result… | — | 90 min + st… | W | E |
| R11#4 | MD | Soc | Leeds United at Manchest… | 12-02 02:47 PR | Manchester City | 0.557 | Match result… | — | 90 min + st… | W | E |
| R11#5 | MD | Soc | Sunderland v Liverpool | 12-02 02:47 EC | Liverpool win | 0.572 | 1x2 | — | full time | W | E |
| R11#6 | MD | Soc | Nottingham Forest at Hul… | 12-02 02:47 PR | Hull City | 0.392 | 1X2 match re… | — | regulation… | L | E |
| R11#7 | MD | Soc | Crystal Palace v Chelsea | 12-02 02:47 EC | Chelsea win | 0.558 | Match result | — | regulation | W | E |
| R11#1 | MD | Soc | Arsenal v Brentford | 12-02 02:47 EC | Arsenal win | 0.433 | Match result | — | regulation | L | E |
| R11#2 | MD | Soc | Everton v Aston Villa | 12-02 02:47 EC | Aston Villa win | 0.492 | Match result… | — | Regulation,… | W | E |
| R11#3 | MD | Soc | Newcastle United v Manch… | 12-02 02:47 EC | Newcastle United win | 0.448 | Match result… | — | Regulation,… | W | E |
| R11#8 | MD | Soc | AFC Bournemouth v Bright… | 12-02 02:47 EC | AFC Bournemouth win | 0.428 | Match result… | — | Regulation,… | L | E |
| R11#10 | MD | Soc | Atlético Madrid v Barcel… | 12-02 02:47 EC | Barcelona win | 0.627 | 1x2 | — | full time | W | E |
| R14#1 | 7.3 | NHL | Montreal Canadiens v Tam… | 12-02 22:26 EC | Under 6.5 | 0.66 | Game total | 6.5 | Full game i… | W | E |
| R14#2 | 7.3 | NHL | St. Louis Blues v Pittsb… | 12-02 22:26 EC | St. Louis Blues | 0.6 | Two-way mone… | — | Full game i… | L | E |
| R14#3 | 7.3 | NHL | Winnipeg Jets at Utah Ma… | 12-02 22:36 PR | Utah Mammoth +1.5 | 0.76 | Alternate pu… | +1.5 | Full game i… | W | E |
| R17#1 | 8.0 | NHL | Toronto Maple Leafs v Fl… | 12-03 03:09 PR | Florida Panthers | 0.6 | moneyline | — | full game i… | W | E |
| R17#2 | 8.0 | NHL | Ottawa Senators v New Je… | 12-03 03:09 PR | Ottawa Senators | 0.56 | moneyline | — | full game i… | L | E |
| R17#3 | 8.0 | NHL | Detroit Red Wings v Colo… | 12-03 03:09 PR | Colorado Avalanche | 0.59 | Moneyline (i… | — | full game i… | W | E |
| R18#1 | 8.0 | NHL | San Jose Sharks v New Yo… | 12-03 03:15 PP | New York Rangers | 0.6 | NHL moneyline | — | FG | W | E |
| R18#3 | 8.0 | NHL | Carolina Hurricanes v Co… | 12-03 03:15 PP | Carolina Hurricanes | 0.78 | moneyline | — | full game | L | E |
| R18#2 | 8.0 | NHL | Philadelphi… v New York… | 12-03 03:15 PP | New York Islanders | 0.56 | New York Isl… | — | FG | W | E |
| R18#4 | 8.0 | NHL | Nashville Predators v Ch… | 12-03 03:15 PP | Nashville Predators | 0.65 | moneyline | — | FG | W | E |
| R18#5 | 8.0 | NHL | Buffalo Sabres v Calgary… | 12-03 03:15 PP | Buffalo Sabres | 0.57 | Buffalo Sabr… | — | FG | W | E |
| R18#6 | 8.0 | NHL | Edmonton Oilers v Washin… | 12-03 03:15 PP | Edmonton Oilers | 0.57 | NHL moneyline | — | FG | W | E |
| R18#7 | 8.0 | NHL | Dallas Stars at Seattle… | 12-03 03:15 PP | Dallas Stars | 0.68 | Dallas Stars | — | FG | L | E |
| R18#8 | 8.0 | NHL | Vegas Golden Knights v U… | 12-03 03:15 PP | Vegas Golden Knights | 0.66 | moneyline | — | full game | W | E |
| R18#9 | 8.0 | NHL | Los Angeles Kings v Minn… | 12-03 03:15 PP | Minnesota Wild | 0.62 | moneyline | — | FG | W | E |
| R21#1 | 8.0 | Soc | SC Paderborn 07 v Bayern… | 12-04 12:57 PP | Bayern Munich | 0.81 | 1x2 | — | FT (90 min… | W | E |
| R21#2 | 8.0 | Soc | AS Roma v Bologna | 12-04 12:57 PP | AS Roma | 0.56 | 1x2 | — | FT (90 min… | L | E |
| R21#3 | 8.0 | Soc | Paris Saint-Germain at T… | 12-04 12:57 PP | Paris Saint-Germain | 0.66 | Match result | — | FT (90 min… | W | E |
| R11#14 | MD | Soc | Espanyol at Alavés | 12-02 02:47 PR | Alavés | 0.46 | 1X2 match re… | — | regulation… | L | E |
| R22#3 | 8.0 | NBA | Dallas Mavericks v San A… | 12-04 13:50 EC | San Antonio Spurs | 0.71 | Moneyline | — | full-game-i… | W | E |
| R22#5 | 8.0 | Soc | Liverpool at Chelsea | 12-04 13:58 PR | Yes | 0.63 | Both teams t… | — | 90-minutes-… | L | E |
| R11#12 | MD | Soc | Deportivo v Racing Santa… | 12-02 02:47 EC | Racing Santander win | 0.448 | Match result… | — | Regulation,… | L | E |
| R22#1 | 8.0 | Soc | Mainz at RB Leipzig | 12-04 13:58 PR | Over 2.5 | 0.72 | Total goals | over… | 90-minutes-… | W | E |
| R01#10 | MD | UFC | Mehemmedeli Osmanli v Pa… | 11-28 03:07 PP | — | — | two-way figh… | — | bout | UMP | X |
| R01#11 | MD | UFC | Matthieu Letho Duclos v… | 11-28 03:07 PP | — | — | two-way figh… | — | full bout | UMP | X |
| R01#12 | MD | UFC | Abdul Hussein v Hecher S… | 11-28 03:07 PP | — | — | two-way figh… | — | Full bout | UMP | X |
| R01#14 | MD | UFC | Mateusz Rebecki v Elves… | 11-28 03:07 PP | — | — | two-way figh… | — | — | UMP | X |
| R01#7 | MD | UFC | Bruno Silva v Jafel Filho | 11-28 03:07 PP | — | — | two-way figh… | — | Full bout | UMP | X |
| R01#8 | MD | UFC | Uran Satybaldiev v Ivan… | 11-28 03:07 PP | — | — | two-way figh… | — | bout | UMP | X |
| R01#9 | MD | UFC | JunYong Park v Marco Tul… | 11-28 03:07 PP | — | — | two-way figh… | — | Bout | UMP | X |
| R13#14 | 7.3 | UFC | Robert Bryczek v Anvarbe… | 12-02 18:24 PR | Anvarbek Daniyalbekov | 0.66 | moneyline | — | Bout | W | E |
| R22#4 | 8.0 | Soc | Coventry City at Manches… | 12-04 13:58 PR | Yes | 0.64 | both-teams-t… | — | 90-minutes-… | W | E |
| R22#6 | 8.0 | Soc | Crystal Palace at Aston… | 12-04 13:58 PR | Aston Villa | 0.54 | three-way-re… | — | 90-minutes-… | L | E |
| R23#10 | 8.0 | Soc | AFC Bournemouth v Hull C… | 12-04 20:52 PR | AFC Bournemouth | 0.657 | Match result… | — | full time (… | L | E |
| R23#5 | 8.0 | Soc | Leeds United v Ipswich T… | 12-04 20:52 PR | Leeds United | 0.641 | Match result… | — | full time (… | W | E |
| R11#11 | MD | Soc | Levante v Rayo Vallecano | 12-02 02:47 EC | Rayo Vallecano win | 0.497 | Match result | — | regulation | W | E |
| R22#2 | 8.0 | Soc | Internazionale v Frosino… | 12-04 13:50 EC | Over 2.5 | 0.73 | Total goals | 2.5 | 90-minutes-… | W | E |
| R23#1 | 8.0 | Soc | Nottingham Forest v Brig… | 12-04 20:52 PR | Nottingham Forest +0.5 | 0.593 | handicap | +0.5 | full time (… | W | E |
| R23#11 | 8.0 | Soc | Real Sociedad at Villarr… | 12-04 20:52 PR | Villarreal | 0.539 | match-result | — | full time (… | W | E |
| R01#1 | MD | UFC | Israel Adesanya v Shara… | 11-28 03:07 PP | — | — | two-way figh… | — | full bout | UMP | X |
| R01#13 | MD | UFC | Gabriel Santos vs Luke R… | 11-28 03:07 PP | — | — | two-way figh… | — | bout | UMP | X |
| R01#2 | MD | UFC | Yaroslav Amosov v Ian Ma… | 11-28 03:07 PP | — | — | two-way figh… | — | Full bout | UMP | X |
| R01#3 | MD | UFC | Serghei Spivac vs Mario… | 11-28 03:07 PP | — | — | two-way figh… | — | bout (fight… | UMP | X |
| R01#4 | MD | UFC | Levan Chokheli v Islam D… | 11-28 03:07 PP | — | — | two-way figh… | — | Bout | UMP | X |
| R01#5 | MD | UFC | Mairon Santos vs Akbar A… | 11-28 03:07 PP | — | — | two-way figh… | — | bout | UMP | X |
| R01#6 | MD | UFC | Ion Cutelaba v Magomed T… | 11-28 03:07 PP | — | — | two-way figh… | — | full bout | UMP | X |
| R24#7 | 8.0 | NHL | Montreal Canadiens v Flo… | 12-05 03:35 PR | Florida Panthers | 0.55 | Game moneyli… | — | full game | L | E |
| R24#8 | 8.0 | NHL | Nashville Predators v Co… | 12-05 03:29 EC | Nashville Predators | 0.59 | Game moneyli… | — | full game | L | E |
| R11#13 | MD | Soc | Celta Vigo at Barcelona | 12-02 02:47 PR | Barcelona | 0.756 | Match result… | — | 90 min + st… | W | E |
| R23#8 | 8.0 | Soc | Manchester City v Brentf… | 12-04 20:52 PR | BTTS Yes | 0.632 | btts | — | full time (… | W | E |
| R24#9 | 8.0 | NHL | Pittsburgh P… v New Jers… | 12-05 03:35 PR | New Jersey Devils | 0.64 | Game moneyli… | — | full game | W | E |
| R25#2 | 8.1 | NHL | Calgary Flames v Washing… | 12-05 18:55 PR | Capitals over 2.5 | 0.61 | team-total | 2.5 | full-game | W | E |
| R24#10 | 8.0 | NHL | New York Rangers v Color… | 12-05 03:35 PR | Colorado Avalanche | 0.59 | Game moneyli… | — | full game | U (OT win) | E |
| R24#11 | 8.0 | NHL | Carolina Hurricanes v To… | 12-05 03:29 EC | Carolina Hurricanes | 0.76 | Game moneyli… | — | full game | U (OT win) | E |
| R25#3 | 8.1 | NHL | Ottawa Senators v Tampa… | 12-05 18:55 PR | Lightning under 3.5 | 0.64 | team-total | 3.5 | full-game | W | E |
| R25#6 | 8.1 | NHL | Vegas Golden Kni… v Winn… | 12-05 18:55 PR | Golden Knights over 2.5 | 0.67 | Golden Knigh… | over… | full-game | W | E |
| R28#1 | 8.1 | NBA | Boston Celtics v Detroit… | 12-05 22:05 EC | BOS win | 0.626 | Moneyline | — | Full game i… | W | E |
| R25#7 | 8.1 | NHL | Minnesota Wild v Philade… | 12-05 18:55 PR | Flyers under 3.5 | 0.75 | team-total | 3.5 | full-game | W | E |
| R28#2 | 8.1 | NBA | Portland Tra… v Memphis… | 12-05 22:05 PR | MEM +3.5 | 0.579 | Spread | +3.5 | Full game i… | W | E |
| R23#2 | 8.0 | Soc | Sunderland at Newcastle… | 12-04 20:52 PR | Newcastle United | 0.532 | match-result | — | full time (… | L | E |
| R23#6 | 8.0 | Soc | Fulham v Everton | 12-04 20:52 EC | Under 2.5 | 0.542 | Total goals… | 2.5 | full time (… | L | E |
| R27#2 | 8.1 | Soc | Borussia Dortmund v Scha… | 12-05 22:00 PP | Borussia Dortmund | 0.571 | Match result… | — | regulation… | W | E |
| R27#6 | 8.1 | Soc | Real Madrid v Athletic C… | 12-05 22:00 PP | Athletic Club +1.5 | 0.651 | handicap | +1.5 | regulation… | W | E |
| R23#3 | 8.0 | Soc | Arsenal v Tottenham Hots… | 12-04 20:52 PR | Under 2.5 | 0.528 | total-goals | 2.5 | full time (… | W | E |
| R27#1 | 8.1 | Soc | SV Elversberg v VfB Stut… | 12-05 22:00 PP | Draw or VfB Stuttgart | 0.689 | Double chance | — | regulation… | L | E |
| R27#4 | 8.1 | Soc | Juventus v Udinese | 12-05 22:00 PP | Juventus | 0.635 | Match result… | — | regulation… | W | E |
| R26#1 | 8.1 | NFL | New York Giants v San Fr… | 12-05 19:47 PR | SF 49ers | 0.6618 | Moneyline | — | full game i… | W | E |
| R26#2 | 8.1 | NFL | Cleveland Browns v Cinci… | 12-05 19:47 EC | CIN Bengals | 0.6815 | Moneyline | — | full game i… | L | E |
| R26#3 | 8.1 | NFL | Detroit Lions at Atlanta… | 12-05 19:47 PR | DET Lions | 0.6828 | Moneyline | — | full game i… | W | E |
| R26#4 | 8.1 | NFL | New Orleans Saints v Gre… | 12-05 19:47 PR | GB Packers | 0.622 | moneyline | — | full game i… | W | E |
| R26#5 | 8.1 | NFL | Chicago Bears v Jacksonv… | 12-05 19:47 PR | JAX Jaguars +3 | 0.5614 | spread | 3.0 | full game i… | L | E |
| R26#6 | 8.1 | NFL | Tampa Bay Buccaneers v L… | 12-05 19:47 PR | TB Buccaneers | 0.6686 | Moneyline | — | full game i… | W | E |
| R26#7 | 8.1 | NFL | Tennessee Titans v Washi… | 12-05 19:47 EC | WAS Commanders | 0.6178 | Moneyline | — | full game i… | L | E |
| R27#3 | 8.1 | Soc | Parma at AC Milan | 12-05 22:00 PP | Under 3.5 | 0.593 | total | 3.5 | regulation… | W | E |
| R29#1 | 8.2 | NHL | Pittsburgh Penguins v Sa… | 12-06 03:47 PR | Over 5.5 | 0.6 | total | 5.5 | full-game-i… | L | E |
| R26#8 | 8.1 | NFL | Miami Dolphins at Denver… | 12-05 19:47 PR | DEN Broncos | 0.754 | Moneyline | — | full game i… | W | E |
| R26#9 | 8.1 | NFL | Arizona Cardinals v Phil… | 12-05 19:47 PR | PHI Eagles | 0.599 | moneyline | — | full game i… | L | E |
| R26#10 | 8.1 | NFL | New England Patriots v B… | 12-05 19:47 PR | BUF Bills | 0.7037 | moneyline | — | full game i… | pend | E |
| R26#11 | 8.1 | NFL | Minnesota Vikings v Caro… | 12-05 19:47 PR | MIN Vikings | 0.6347 | Moneyline | — | full game i… | pend | E |
| R29#2 | 8.2 | NHL | St. Louis Blues v Nashvi… | 12-06 03:39 EC | NSH +1.5 | 0.650… | Puck line | +1.5 | full-game-i… | pend | E |
| R31#2 | 8.2 | NBA | Cleveland Cavaliers v Or… | 12-06 21:53 PR | Cleveland wins | 0.58 | moneyline | — | full-game | pend | E |
| R31#3 | 8.2 | NBA | New York Knicks v Washin… | 12-06 21:53 PR | New York wins | 0.73 | Two-way mone… | — | full-game | pend | E |
| R28#3 | 8.1 | NBA | Oklahoma City Thunder v… | 12-05 22:05 EC | OKC +2.5 | 0.54 | Spread | +2.5 | Full game i… | pend | E |
| R29#3 | 8.2 | NHL | Montreal Canadiens v Ott… | 12-06 03:39 EC | OTT +1.5 | 0.738… | Puck line | +1.5 | full-game-i… | pend | E |
| R29#4 | 8.2 | NHL | Chicago Blackh… v Edmont… | 12-06 03:47 PR | EDM ML | 0.68 | Moneyline | — | full-game-i… | pend | E |
| R29#5 | 8.2 | NHL | Winnipeg Jets v Anaheim… | 12-06 03:39 EC | Over 5.5 | 0.693… | total | 5.5 | full-game-i… | pend | E |
| R29#6 | 8.2 | NHL | Buffalo Sabres at Seattl… | 12-06 03:47 PR | SEA +1.5 | 0.7329 | puck-line | 1.5 | full-game-i… | pend | E |
| R26#12 | 8.1 | NFL | Pittsburgh Steelers v Ho… | 12-05 19:47 EC | Over 36.5 | 0.612 | Total | 36.5 | full game i… | pend | E |
| R32#4 | 8.2 | NBA | Sacramento Kings at Denv… | 12-06 23:25 PR | Denver | 0.82 | Moneyline | — | full game | pend | E |
| R30#7 | 8.2* | NFL | Dallas Cowboys at Seattl… | 12-06 21:09 PR | Dallas +6.5 | 0.62 | Point spread | +6.5 | Full game | pend | E |
| R32#1 | 8.2 | UFC | Chris Padilla vs Chase H… | 12-06 23:25 PR | Does not go distance | 0.6 | distance | — | scheduled b… | pend | E |

## 8. Instructions for the existing Swarm agents (1–14 events, 60-minute target)

1. **0–5 min, register.** List the events, remove duplicates, record each start time and the settlement scope in words (overtime included or not; 90 minutes plus stoppage; full bout). Freeze the list.
2. **5–35 min, research in parallel, one agent per event.** Use only facts dated before now and note each source's time. For moneyline/1X2, main spread and main total, give the win probability and its scenario table (section 5). With 10–14 events, build the table for the two most likely candidates per game only.
3. **35–45 min, lock.** Name **one primary pick**, labelled "Primary prediction", by the current rule: highest lower end among supported candidates; within half a point, the higher probability. Name **one supported alternative** from a different market, or write "no supported alternative" if none has evidence. Write **exactly two sentences of reasoning** per game: why this pick, and the main way it fails. Never leave a game without a primary; a no-bet verdict still carries a forecast. Log the shadow arms (R and C) in report.json only.
4. **45–55 min, verify.** Check every source time is before the lock. **Show a price only if its quote time can be verified. If it cannot, omit the price and keep the pick, its probability and range visible on the web and in the PDF.** Do not use line-ups, goalies or injury news announced after the research time.
5. **55–60 min, parity and publish.** Web and PDF show the same primary, alternative, probability and two sentences. Publish before the earliest start. Never replace a primary afterwards, and never grade an alternative in its place.
