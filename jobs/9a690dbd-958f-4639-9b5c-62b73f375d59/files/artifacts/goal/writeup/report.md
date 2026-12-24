# Improving prediction accuracy for IMD PICKS: an independent study of NHL, NBA, NFL and MLB forecasts

Written 2026-12-24 from 50 accepted research items in 22 batches, over five orchestration episodes. The goal built no code repository (trunk: none); all replay code is embedded in the results listed in section 4.

## 1. What the study found

**The short answer.** On 356 holdout games across four leagues, nothing tested beat a plain bookmaker consensus by a margin the data can distinguish from noise. That covers Elo ratings, tuned Elo, a fixed 80/20 market-Elo blend, development-fitted blends and intercepts, rest, travel, recent form, home advantage, and Kalshi and Polymarket prices. Injury, lineup, goalie and starting-pitcher adjustments could not be tested with verifiable timestamps and remain open. IMD's own past predictions could not be evaluated at all: no independently timestamped pre-event IMD forecast was found.

The practical recommendation follows from that: start from the market consensus at weight 1, give every other signal weight 0 until it earns a weight on prospectively logged data, and begin that logging now. The log is also the only way IMD's own record becomes verifiable.

**How strong the evidence is.** Every statement in this report carries one of five labels:

- **[R] Re-scored here.** I recomputed the figure for this report from the per-game rows in the handed results.
- **[A] Audited.** A separate audit item re-fetched public sources and checked it.
- **[I] Inherited.** One worker reported it; nobody re-checked it.
- **[H] Hypothesis or design choice.** Not a finding.
- **[N] Not established.** The study tried and could not show it.

**Main findings.**

1. **Sample.** 704 unique completed games have a bookmaker moneyline observed before the game and an official final: 348 development, 356 holdout [R][A]. By league, development/holdout: NFL 59/62, NHL 97/103, NBA 98/98, MLB 94/93. The observations are *lagged* (last updated 0-60 minutes before the cutoff, by the publisher's clock), not proven live quotes at the cutoff. Section 5 states exactly how far the "at least 100 events" requirement is met.
2. **Market consensus is the benchmark to beat, and nothing beat it.** Holdout Brier score of the consensus: NFL 0.2260, NHL 0.2464, NBA 0.2299, MLB 0.2553 [R]. A coin flip scores 0.2500. The 80/20 market-Elo blend differed from consensus by -0.0051 (NFL), +0.0009 (NHL), +0.0033 (NBA), +0.0009 (MLB); negative favours the blend. The intervals cross zero in three leagues and show the blend *worse* in NBA [I, rows R].
3. **Fitted weights did not carry over.** In MLB the development fit put all weight on Elo and was 0.0083 better in development, then 0.0060 worse in holdout. In NBA the fitted blend was worse than consensus in holdout with an interval excluding zero [I, rows R].
4. **Exchanges add nothing measurable.** Kalshi and Polymarket last-trade prices were available on all 356 holdout games. Every paired difference from consensus crosses zero in every league [I, rows R].
5. **A separate 2022 NFL benchmark** (FiveThirtyEight forecasts, 76 holdout games) shows a published sport-specific model beating a coin flip, the home rate and plain Elo. Its archive pages could not be re-fetched, so the forecast values are inherited, and it has no market comparison [R arithmetic, I values, N provenance].
6. **Selection.** A simple "highest consensus probability" rule issued 293 primary picks on 356 holdout games and won 183 (62.5%) against a stated mean probability of 66.6%. Recalibrating made the scores worse. Only 16 alternatives were issued, all NHL totals, 8 won [R counts, I rows].
7. **IMD's own record.** 0 of 32 fixed games had an independently verifiable pre-event IMD probability [I]. No accuracy statement about IMD PICKS is possible in either direction.
8. **The strict test the study first registered is not estimable.** It required two-sided quotes proven live at the cutoff, order books for the exchanges, and 20 time blocks of 28 days. No public source supplies these for any league [I]. Everything scored here is a separately declared, weaker "lag" tier, and every interval is descriptive.

Nothing in this report estimates returns, edge or profit. No bets or transactions were placed, no credentials requested, no private customer reports accessed, and the website was not touched.

## 2. Methodology

### 2.1 Design

**Unit and target.** One official regular-season game. The outcome is "home team wins the full game", including overtime, shootout or extra innings. Ties and voids are counted and excluded from two-way scoring.

**Cutoff.** T = scheduled start minus 60 minutes, UTC. Every comparison uses the same game, the same side and the same T.

**Samples fixed by calendar, never by outcome.** Windows are inclusive America/New_York dates. Every scheduled game in a window is in the denominator; no game was selected or replaced.

| League | Development | Holdout | Note |
|---|---|---|---|
| NFL | 2025-11-06 to 12-03 | 2025-12-04 to 12-31 | as first planned |
| NHL | 2026-11-03 to 11-16 | 2026-11-17 to 11-30 | one season later than planned |
| NBA | 2026-11-03 to 11-16 | 2026-11-17 to 11-30 | one season later than planned |
| MLB | 2026-08-03 to 08-09 | 2026-08-10 to 08-16 | planned May 2026; moved to August |

The NHL, NBA and MLB windows moved because the only reproducible odds source has no file for the first-planned dates. The move was decided from source coverage alone, before any outcome in those windows was read. It is a source-level selection and is disclosed as such. The first-planned 2025-26 NHL/NBA and May 2026 MLB windows remain "not estimable".

**Three evidence tiers, never pooled.**

- *Strict* (registered as specification E02.1, `e02-analysis-lock/paired-test`): atomic two-sided quotes proven active at T, verified equivalent settlement terms, 20 blocks of 28 days for a confirmatory interval, at least 200 games for a signal fit. **Not estimable in any league.**
- *Lag cohort L1* (declared before collection): the last commit of a public odds repository at or before T, with each book's `last_update` 0-3600 seconds before T. Books fixed in advance: DraftKings, FanDuel, BetMGM. At least two required.
- *Archive* (a different era and clock): FiveThirtyEight's 2022 NFL forecasts as captured by the Internet Archive before each game.

**Forecasts compared on identical games.**

| Code | Forecast |
|---|---|
| M | Market consensus: median across books of the home no-vig probability (home implied / (home implied + away implied)) |
| C | Constant 0.5 |
| R | Prior-season home win rate |
| E | Elo: start 1500, K 20, no home bonus, scale 400. Newly simulated, forward-only |
| E2 | Elo with K and home bonus chosen on earlier data (the prior season; the NFL scorer used its development panel) from K in {10, 20, 40}, bonus in {0, 35, 70} |
| B | 0.8 M + 0.2 E, fixed in advance as a hypothesis |
| W | w M + (1 - w) E2, with w fitted on development only |
| I | M shifted by a logit intercept fitted on development only |
| K, P | Kalshi last trade and Polymarket last fill within 3600 s before T |
| F | FiveThirtyEight published home win percentage (archive tier only) |

**Scores.** Brier score, the mean of (p - y)^2. Natural log loss with p clipped to [1e-6, 1 - 1e-6]. Calibration in ten fixed bins. Lower is better for both scores. Paired differences are forecast minus M on the same games. Intervals are 95% percentile intervals from 5,000 resamples of whole calendar dates, seed 620241.

**Signal diagnostic.** For Elo gap, rest difference, travel distance and recent form, S = sum z (y - M) / sqrt(sum z^2 M (1 - M)), where z is the signal standardized on development data. S measures whether the signal lines up with what the market missed. It is fit-free, ignores date clustering and is not a significance test.

### 2.2 Controls against hindsight, leakage, selection and overfitting

| Risk | Control applied | Where it fell short |
|---|---|---|
| Hindsight in prices | Only the last commit at or before T; quote age 0-3600 s; 0 rows with a commit after T or an update after its commit [A] | Publisher clocks, not independent ones. Public availability by T is independently witnessed for 1 row and claimed for 9 more |
| Leaked settlement prices | Polymarket `prices-history` is never used: it stamps the settlement payout before T on resolved markets [I] | - |
| Outcome leakage into models | Elo updated only with games whose scheduled start was at least 6 hours before T; W, I and scaling fitted on development only; holdout scored once | The 6-hour rule is a proxy for when a result became public |
| Freeze before holdout | Each scorer hashed its code and parameters before scoring | Freeze times are self-reported. The NFL scorer saw one holdout outcome before freezing and failed its own gate (section 6.1) |
| Selection bias | Calendar windows; full schedule denominator; league calendars reconcile to the ledgers in all 8 panels with 0 discrepancies [A] | Window shift by source availability (above). Schedules are retrospective: earlier schedule versions are not preserved |
| Overfitting | One chronological split per league; fixed grids; fixed blend; no retuning after holdout | 7-14 dates per panel. Many comparisons, no multiplicity correction |
| Reconstruction | No missing forecast was rebuilt. Elo is labelled a new simulation everywhere. Missing archive weeks stay missing | - |

## 3. Verified sources

Public endpoints named by the results. "Checked here" means I fetched it on 2026-12-24 for this report.

| Source | Used for | Verification |
|---|---|---|
| `https://raw.githubusercontent.com/kevbowl/odds-fetcher/{commit}/odds/{sport}.json` (The Odds API format, 11-13 books) | L1 bookmaker prices | [A] 12 fixed snapshots match immutable Git blobs; all 93 MLB holdout moneylines match 63 raw commits. Checked here: 2 snapshots (commits `38524fbe...` mlb, `a585d553...` nba) return bytes whose SHA-256 equal the audit's |
| `https://data.gharchive.org/{YYYY-MM-DD-H}.json.gz` | Independent witness that a commit was public | [A] 3 PushEvents re-checked: 1 at or before T, 2 after T but before the scheduled start |
| `https://api-web.nhle.com/v1/schedule/{date}`; `https://www.nba.com/games?date={date}`; `https://www.nfl.com/schedules/2025/by-week/week-{n}`; `https://statsapi.mlb.com/api/v1/schedule?sportId=1&season=2026` | Official calendars and finals | [A] All 8 panel denominators equal the ledgers; 0 ID, time, orientation or final-score discrepancies. The MLB date-range URL returned HTTP 406; the season endpoint was used |
| `https://www.nflgsis.com/2022/Reg/{week}/{gsis_id}/Gamebook.pdf` | 2022 NFL official finals | [A] 140/140 gamebooks fetched and fingerprinted. Checked here: gamebook 58838 matches its fingerprint |
| `https://raw.githubusercontent.com/nflverse/nfldata/ff7c3bf263ccaad8b00a767d904aff4dba0a2529/data/games.csv` | NFL result history for Elo | [A] and checked here: SHA-256 `32dca189...9cb4` matches |
| `https://web.archive.org/web/{A}id_/https://projects.fivethirtyeight.com/2022-nfl-predictions/` | FiveThirtyEight forecasts as captured | [N] 38 requests in the audit: 20 HTTP 429, 18 connection failures. Checked here: HTTP 429 again |
| `https://api.elections.kalshi.com/trade-api/v2/` (historical trades); `https://assets.kalshi.com/contract_terms/...` | Kalshi last trades and rules | [I] |
| `https://gamma-api.polymarket.com/events`; `https://data-api.polymarket.com/v2/trades` | Polymarket markets and fills | [I] Ten fills per slice checked against Polygon block times |
| NHL club schedules `https://api-web.nhle.com/v1/club-schedule-season/{team}/{season}`; MLB Stats API 2025-2026 schedules; NBA game pages | Elo histories for NHL, MLB, NBA | [I] |

Method references cited by the design items (worker-cited, not re-read here): Gneiting and Raftery on proper scoring rules; Kunsch and Buhlmann on block resampling; Dimitriadis et al. and Van Calster et al. on calibration; Hyndman and Athanasopoulos on time-series cross-validation; Holm on multiple testing; Clarke, Kovalchik and Ingram on removing bookmaker margin. Links are in `e04-implementation-roadmap/research-to-product`.

**Source flags.** The plane re-read each result's cited sources and flagged some as unreadable or not containing the quoted passage, without giving reasons. Flagged results used here: `e04-l1-evidence-audit/bookmaker-panels`, `e04-implementation-roadmap/research-to-product`, `e03-book-panel/{nhl-test, mlb-test}`, `e03-league-score/mlb`, `e02-nfl-panel/test-w14-18`, `imd-provenance/public-records`. Their claims are cited as worker-reported unless marked [R] or [A].

## 4. Dataset references and how to replay

Every result is at `artifacts/goal/batches/<batch>/items/<item>/result.json` (or `.md`); the two merges are at `artifacts/goal/roots/1/0{1,2}/result.md`. All 29 files matched these SHA-256 values when I read them.

| Result | SHA-256 | Holds |
|---|---|---|
| `e03-book-panel/nfl-dev` | `27c04cd2d6ea3f8693660edb49d57ff054b5f154f717d03765e97c8e45b7747c` | L1 quotes, ledger, finals |
| `e03-book-panel/nfl-test` | `b5d73274b45e284e31c9b5f0afa5dc5eef0c80e9eddf89e9432bd56282297255` | same |
| `e03-book-panel/nhl-dev` | `f140ec0e2e09f5782e73cf36f6c68ff657ea7e6746721fb213e78c352a2f549d` | same |
| `e03-book-panel/nhl-test` | `5069cdf760cdc413456430068e50268c3e84b13a1446a0e804d2a13a0308ecfa` | same |
| `e03-book-panel/nba-dev` | `3f4f6b556cebe5b26f5d674a4f29964fd375aab92c7df8b5e026704c28cacf90` | same |
| `e03-book-panel/nba-test` | `7f86e95671a61ab819e173da60018d735055edb0ed9896849d38d823ca5a8ad2` | same |
| `e03-book-panel/mlb-dev` | `df42daafb59e33bcd315870984e01b3eea5a66226d5d45da98ae650f0ec38a8f` | same |
| `e03-book-panel/mlb-test` | `8d90aa3fc82990d1fa6d424634fadbb389d42aaf731ca2334d15cd12d8d404ba` | same; spreads and totals null (extraction failure) |
| `e03-exchange-panel/nfl-test` | `44161de5b43420154622b185cb9a932ed610c2296fd44b9682e356b729da619a` | Kalshi and Polymarket last executions, rules |
| `e03-exchange-panel/nhl-test` | `c148b420199851f9cdac24ab19f02637442049ac3e2217eb4e5068e9f7283905` | same |
| `e03-exchange-panel/nba-test` | `31bf6e38f5ed058813bfb15b93ced56bcb7736cb53d11ef74a27711750e6312f` | same |
| `e03-exchange-panel/mlb-test` | `1a5c4a8c78b332cef67ee9de3a0f7b8ffc19b23ef29dc456ba3a1720643d8270` | same |
| `e03-league-score/nfl` | `687d375ee862045a4087e2cd804741008d7f049a8edf5f8c1b04e8e764ceacf7` | scores, per-game rows; gate failed |
| `e03-league-score/nhl` | `0c6864f04d264711881f50f8cc1634254f7899ebbf74e21d2d1f18c59c94d1cf` | scores, per-game rows, scorer code |
| `e03-league-score/nba` | `65e3cf3914abb8a095f629f2a179268eb270e152ad63a21ed2a72c40db6d0806` | same |
| `e03-league-score/mlb` | `393e62024ffc1bb1142f00625cccd6b7b39940d185ef4258e50acdc528aab193` | same |
| `e03-exchange-score/exchanges` | `b19c433471588df5aa7fffe6e5e528a02d4a177492e7a3fce412cbe790e39b3e` | 356 rows [id, league, M, K, P, y], code |
| `e03-selection-eval/primary-alternative` | `90992dce365cee24285b2f0614885b2aa368819e607ea3d2ad2d1063d87ed198` | 356 selection events, tables, code |
| `e03-nfl-archive-score/nfl-2022` | `087a3fadc7dcbbe4ba7d3075d1bb6704a4ce93b26d0d5d4109716c514a3f67a3` | 2022 archive scores |
| `e04-l1-evidence-audit/bookmaker-panels` | `072cbf7c6243309f5fe10e6bd4dbca327387bd893a8c95a588f7921d054df7f3` | 704 normalized rows, repaired MLB extraction, replay code |
| `e04-archive-evidence-audit/nfl-2022` | `cf5bafe7f3358d11ac13f59225c1d387995d380da95572b0c5572c592dbf7287` | 141 archive rows, 140 gamebook fingerprints, replay code |
| `e04-implementation-roadmap/research-to-product` | `9838f1a189f3c886655ce4595162ccaa0821313b142996549bf1cb8f9e2d3b1e` | roadmap, selection audit |
| `e02-analysis-lock/paired-test` | `c5bd18fd0cd1e0a39e11d069e6ba76c89c360e3e1e9e3d535ed9a162cbfe2d69` | frozen specification E02.1 |
| `e02-selection-rule/primary-alternative` | `101b4328726eb3e8f549f3c16643e34745b30e9e47a78c76c4846f968285c1e8` | prospective selection protocol |
| `e02-nfl-panel/dev-w01-04` | `389075bc30d6de054dd28025c4a7ea0438dec79f864f4d9acaac73401cd954ed` | 2022 NFL weeks 1-4 forecasts |
| `e02-nfl-panel/test-w14-18` | `773a8dd29e88cbef202fed89b9be17ee932e4aab85cc04eed5e7cc8e8f0d5e64` | 2022 NFL weeks 14-18 forecasts |
| `imd-provenance/public-records` | `b16b61cf50ad5ad7cd7a37fc869b5f557e8c125b15abbea1557a551d5bfdda4e` | IMD provenance search |
| root merge 1-01 | `b3e58f7af6341691736b72612a95194ab7ee55e82c6f5decd725aff518bfabea` | merge of 25 pilot and audit results |
| root merge 1-02 | `7bff9a0b9f48ef492c8e0418bee1192df64edc170f74d96ffbafd5563c3735da` | merge of later results |

**Replay, offline.**

- *Bookmaker panels.* `e04-l1-evidence-audit/bookmaker-panels` holds `normalizedInputRows` (zlib+base64 JSON, 704 rows: panel, official ID, date, T, scores, three books' [away odds, home odds, age]) and `replayPython3`, a standard-library script that prints n, Brier, log loss, calibration bins and date-bootstrap intervals for all eight panels.
- *League scorers.* Each `e03-league-score/*` result carries its `games` rows (official ID, M, E, E2, B, W, I, y). All four also embed their scorer source (`code.source`).
- *Exchanges and selection.* `e03-exchange-score/exchanges` and `e03-selection-eval/primary-alternative` each embed their rows and Python source.
- *Archive.* `e04-archive-evidence-audit/nfl-2022` holds `rows`, an encoded 543-game history and `replay`, which re-simulates Elo and rescores every table.

**What I re-scored for this report** (all matched the reported values to five decimals or better): the eight L1 panels from the 704 audit rows; M, E, E2, B, W and I for each league's holdout from the scorers' per-game rows; M, K and P by league from the 356 exchange rows; F, E and E2 for both archive phases; and the selection counts from the 356 event rows.

## 5. The "at least 100 completed events" requirement

| Cohort | Completed events with a pre-event-dated observation and official final | Holdout | Status |
|---|---|---|---|
| L1 lag cohort, 4 leagues | 704 | 356 | **Met at lag tier** [R][A]. Per-sport holdout reaches 100 only in NHL (103); NBA 98, MLB 93, NFL 62 |
| Strict (quotes proven live at T) | 0 | 0 | **Not met** [N] |
| L1 rows with public availability by T independently witnessed | 1 re-checked, 9 more claimed | - | Far short [A] |
| NFL 2022 FiveThirtyEight archive | 139 binary pairs claimed (63 dev, 76 holdout) | 76 | **Not met as verified**: finals 140/140 verified, forecast bodies 0 verified [A] |
| IMD PICKS own forecasts | 0 of 32 searched | 0 | **Not met** [I] |

In plain terms: there are more than 100 completed events with reproducible, pre-event-dated bookmaker observations and official outcomes, and the dating rests on the publisher's commit clock and immutable Git history. There are not 100 events at the strict standard, and there are none for IMD's own forecasts.

Evidence behind the 704 L1 rows [A]: witness codes are 1 re-checked at-or-before-T push, 9 inherited at-or-before-T claims, 2 re-checked and 8 inherited pushes after T but before the start, 62 rows at sampled cutoffs where no qualifying push was found, and 622 rows never sampled. All NHL, NBA and NFL holdout rows rest on the publisher clock alone. Quote ages at T: NFL 14-1919 s, NHL 271-421 s, NBA 270-440 s, MLB 95-455 s. Eleven NFL development games and seven NBA holdout games have two books; all others have three.

## 6. Benchmark results by sport

### 6.1 Bookmaker consensus and statistical models, L1 holdout

Brier / log loss. The bracket is the date-bootstrap 95% interval of M's Brier score. M is [R]; other forecasts are [I] with per-game rows re-scored [R].

| | NFL | NHL | NBA | MLB |
|---|---|---|---|---|
| Games, dates | 62, 14 | 103, 12 | 98, 13 | 93, 7 |
| Coverage of schedule | 62/62 | 103/103 | 98/98 | 93/93 |
| Home win rate | 0.452 | 0.485 | 0.510 | 0.484 |
| Consensus favourite won | 0.581 | 0.573 | 0.592 | 0.484 |
| **M consensus** | **.22599 / .63498** [.1966, .2599] | **.24641 / .68648** [.2270, .2625] | **.22991 / .65131** [.2083, .2527] | **.25530 / .70352** [.2421, .2684] |
| C constant | .25000 / .69315 | .25000 / .69315 | .25000 / .69315 | .25000 / .69315 |
| R home rate | .25426 / .70168 | .25113 / .69541 | .25185 / .69687 | .25321 / .69958 |
| E Elo | .22637 / .64538 | .25534 / .70615 | .25833 / .72198 | .26520 / .72413 |
| E2 tuned Elo | .21864 / .62789 | .25085 / .69548 | .25879 / .73577 | .26131 / .71633 |
| B 0.8M + 0.2E | .22093 / .62705 | .24736 / .68831 | .23320 / .65903 | .25624 / .70543 |
| W fitted blend | .22273 / .62874 | .24641 / .68648 | .23777 / .67028 | .26131 / .71633 |
| I fitted intercept | .22934 / .64264 | .24444 / .68361 | .23262 / .65642 | .25814 / .70935 |

Paired Brier difference, forecast minus M, with 95% date-bootstrap interval. Negative favours the forecast.

| | NFL (quarantined) | NHL | NBA | MLB |
|---|---|---|---|---|
| C | +.0240 [-.0129, +.0527] | +.0036 [-.0127, +.0234] | +.0201 [-.0027, +.0417] | -.0053 [-.0182, +.0090] |
| R | +.0283 [-.0069, +.0515] | +.0047 [-.0095, +.0226] | +.0219 [+.0003, +.0427] | -.0021 [-.0129, +.0096] |
| E | +.0004 [-.0303, +.0288] | +.0089 [-.0076, +.0217] | +.0284 [+.0141, +.0420] | +.0099 [+.0029, +.0176] |
| E2 | -.0074 [-.0333, +.0154] | +.0044 [-.0095, +.0168] | +.0289 [+.0185, +.0390] | +.0060 [-.0044, +.0173] |
| B | -.0051 [-.0110, +.0003] | +.0009 [-.0025, +.0036] | +.0033 [+.0007, +.0058] | +.0009 [-.0004, +.0024] |
| W | -.0033 [-.0063, -.0008] | 0 (fitted weight on M = 1) | +.0079 [+.0038, +.0117] | +.0060 [-.0044, +.0173] |
| I | +.0033 [-.0023, +.0069] | -.0020 [-.0160, +.0120] | +.0027 [-.0019, +.0070] | +.0028 [-.0048, +.0107] |

Fitted values [I]: market weight w in W was 0.897 (NFL), 1 (NHL), 0.601 (NBA), 0 (MLB). Intercept in I was +0.099, -0.359, +0.097, +0.124 logits. E2 chose K/bonus of 40/35, 10/0, 40/35, 10/35.

**Reading by sport.**

- **NFL.** Point estimates favour adding Elo to the market (E2, B and W all score lower than M), and W's Brier interval excludes zero. **These NFL model results are quarantined.** The NFL scorer's own gate is `fail`: one holdout outcome was displayed before the code was frozen. A read of its embedded code during orchestration found three further defects: its Elo history was built from 2024 plus the panel games only (omitting 2025 games before the window), a time-zone error was swallowed by a broad exception handler, and its intercept was fitted on Brier, not likelihood. Its own prose also says no source was submitted, although source is embedded. Only M is reproduced; a repaired model could no longer count as a clean holdout. The NFL pattern is a hypothesis to test on fresh data and no more [I, N].
- **NHL.** No forecast is distinguishable from M. The market is barely better than a coin flip in this window (0.2464 against 0.2500, interval crossing 0.25). The development intercept (-0.359 logits, reflecting 43 home wins in 97 development games) scored slightly better in holdout, inconclusively.
- **NBA.** M is the lowest of the eight forecasts. Plain and tuned Elo, the fixed blend and the fitted blend are all worse than M with intervals excluding zero. This is the clearest result in the study, and it runs against adding Elo.
- **MLB.** In this one week favourites won 48.4% and M (0.2553) scored worse than a coin flip, inconclusively (C minus M -0.0053, interval crossing zero). Plain Elo was worse than M with an interval excluding zero.

**Development against holdout.** The same contrasts in development show how unstable two-week windows are [I, M values R].

| | NFL | NHL | NBA | MLB |
|---|---|---|---|---|
| M Brier, development | .20308 (n 59) | .22924 (n 97) | .18138 (n 98) | .24809 (n 94) |
| M Brier, holdout | .22599 | .24641 | .22991 | .25530 |
| B minus M, development | +.0015 [-.0090, +.0076] | +.0005 [-.0022, +.0036] | -.0013 [-.0057, +.0031] | -.0020 [-.0037, -.0001] |
| B minus M, holdout | -.0051 | +.0009 | +.0033 | +.0009 |

MLB is the cautionary case: the blend's development interval excluded zero in its favour, and the sign reversed in holdout. The NBA consensus moved from 0.181 to 0.230 between adjacent fortnights. Differences of a few thousandths between forecasts are far inside that week-to-week movement.

### 6.2 Calibration of the consensus, L1 holdout

Each cell is games / mean M / observed home win rate [R]. Bins outside 0.1-0.9 held at most one game.

| M bin | NFL | NHL | NBA | MLB |
|---|---|---|---|---|
| 0.1-0.2 | 3 / .14 / .00 | - | 3 / .17 / .67 | - |
| 0.2-0.3 | 8 / .23 / .25 | 1 / .27 / 1.00 | 11 / .25 / .27 | - |
| 0.3-0.4 | 6 / .35 / .50 | 7 / .36 / .43 | 9 / .37 / .33 | 6 / .37 / .50 |
| 0.4-0.5 | 13 / .44 / .46 | 21 / .46 / .29 | 16 / .45 / .50 | 33 / .45 / .48 |
| 0.5-0.6 | 7 / .55 / .29 | 52 / .55 / .48 | 13 / .55 / .23 | 38 / .54 / .45 |
| 0.6-0.7 | 9 / .64 / .44 | 19 / .65 / .74 | 19 / .64 / .53 | 14 / .63 / .50 |
| 0.7-0.8 | 10 / .73 / .50 | 3 / .72 / .33 | 16 / .74 / .69 | 2 / .71 / 1.00 |
| 0.8-0.9 | 6 / .87 / 1.00 | - | 10 / .83 / .90 | - |

No bin has enough games to support a calibration claim. The largest (NHL 0.5-0.6, 52 games) has a binomial standard error near 7 points. Observed rates below the stated probability in the 0.5-0.8 bins of NFL and NBA match the selection result in section 9: favourites underperformed their prices in these particular weeks. On this sample that is noise-compatible and not evidence of market miscalibration.

### 6.3 Signals beyond the market

S statistic, development then holdout [I]. A signal with real incremental value should show the same sign and a large magnitude in both phases.

| Signal | NHL | NBA | MLB | NFL (quarantined) |
|---|---|---|---|---|
| Elo gap (opponent strength) | -1.79, -0.77 | +1.57, -1.35 | +1.68, -0.15 | +0.20, +1.76 |
| Rest difference | +1.21, +0.06 | -0.55, -0.56 | +1.54, +1.72 | -0.24 (n 41), -2.80 |
| Travel distance | -0.40, +1.35 | +1.04, +0.84 | +0.66, +0.32 | unavailable |
| Recent form (margin, last 10) | -0.30, -0.69 | +0.71, -0.09 | +0.73, -1.50 | unavailable |
| Home residual, mean (y - M) | -.085, -.051 | +.020, -.042 | +.030, -.032 | +.028, -.067 |

No signal reaches |S| of 2 in both phases in any league. The Elo gap flips sign in NBA, vanishes in MLB and is negative in both NHL phases, where it argues against leaning toward Elo. Form is small or changes sign in every league. Two signals keep their sign at moderate size: MLB rest (+1.5, +1.7) and NBA travel (+1.0, +0.8). They are leads for a prospective test and nothing more: S is not cluster-adjusted, more than two dozen signal-league-phase cells were examined, and travel is a great-circle proxy between venues. The home residual is negative in all four holdouts (home teams won less often than M implied); with 7-14 dates each this too is within noise.

**Not tested at all** [N]: injury reports, confirmed lineups, starting goalies, starting pitchers and quarterback changes. The study did not collect these inputs: its last items went to integrity audits of the results above instead of an injury experiment, and hindsight lineups were never substituted. An official timestamped source exists for a prospective test (the NBA injury report is issued with date and hour) and is the first ablation recommended in section 12.

### 6.4 Kalshi and Polymarket, L1 holdout

Both venues had a trade within 3600 s before T on all 356 holdout games [I]. These are past executions, not standing quotes. Brier scores [R]:

| | n | M | Kalshi | Polymarket | K minus M | P minus M |
|---|---|---|---|---|---|---|
| NFL | 62 | .22599 | .22764 | .22510 | +.0016 [-.0023, +.0042] | -.0009 [-.0041, +.0009] |
| NHL | 103 | .24641 | .24661 | .24701 | +.0002 [-.0014, +.0021] | +.0006 [-.0013, +.0025] |
| NBA | 98 | .22991 | .23157 | .22958 | +.0017 [-.0008, +.0041] | -.0003 [-.0025, +.0021] |
| MLB | 93 | .25530 | .25582 | .25405 | +.0005 [-.0020, +.0031] | -.0012 [-.0030, +.0005] |
| Mixed-era pool | 356 | .24063 | .24157 | .24024 | +.0009 [-.0003, +.0023] | -.0004 [-.0014, +.0006] |

Every interval crosses zero. Kalshi's point score is higher than M in all four leagues; Polymarket's is lower in three. Equal-weight blends of M with either venue also cross zero everywhere. Under freshness filters (trade within 300 s) or activity filters (10 or more trades in the hour), coverage drops to 49-99% and the only intervals that exclude zero show *worse* scores (Kalshi and one Kalshi blend in the filtered pool, and two NHL blends). Mean absolute gap to M is under 0.01 for both venues. Mean age of the last execution before T: Kalshi 12-77 s, Polymarket 66-419 s by league. The pooled row mixes seasons and is descriptive only.

Conclusion: neither venue earns a weight. Whether fresh two-sided exchange quotes add information to stale bookmaker prices is untested [H].

### 6.5 NFL 2022: a published sport-specific model (archive tier, separate era)

FiveThirtyEight's pre-game home win percentages as captured by the Internet Archive, against Elo re-simulated for this study. Never pooled with L1, and never IMD's forecasts.

| | Development, weeks 1-4 | Holdout, weeks 14-18 |
|---|---|---|
| Scheduled games in phase | 123 | 149 |
| Binary pairs scored | 63 (coverage 63/123) | 76 (coverage 76/149) |
| F FiveThirtyEight | .25091 / .69424 | .20627 / .59150 |
| C constant | .25000 / .69315 | .25000 / .69315 |
| R home rate | .24949 / .69212 | .24767 / .68848 |
| E Elo K20 | .24562 / .68467 | .23260 / .65683 |
| E2 Elo K40 | .25122 / .69856 | .22844 / .64683 |
| (F + E2) / 2 | .24739 / .68875 | .21361 / .61199 |

Holdout paired Brier, method minus F (positive favours F): C +.0437 [+.0191, +.0717]; R +.0414 [+.0186, +.0688]; E +.0263 [+.0020, +.0468]; E2 +.0222 [-.0032, +.0390]. In development F was no better than a coin flip and every interval crosses zero.

What this supports, and what it does not:

- [R] The arithmetic reproduces from the supplied rows for F, E and E2 in both phases.
- [A] All 140 official finals were verified against NFL gamebooks. The tie (IND-HOU 20-20) and the void (BUF-CIN, week 17) are excluded.
- [N] **No forecast value was independently re-fetched.** All 38 of the audit's requests to the Internet Archive failed (20 HTTP 429, 18 connection errors), as did one more made for this report (HTTP 429). The audit therefore counts 0 verified pairs; that is a lower bound on what was demonstrated, not evidence the forecasts did not exist.
- [A] Flags: DEN-LA and TB-ARI carry a capture time that does not match their archived body; HOU-TEN's kickoff was moved an hour. Dropping all three leaves holdout F at .20205 (n 73), so the picture does not change.
- [N] Weeks 5-13 (131 games) are missing because archive access failed. Which FiveThirtyEight variant (with or without its quarterback adjustment) the pages showed is unverified, so the result cannot isolate a quarterback or injury effect.
- [N] There is no market price on these rows. This benchmark says a sport-specific model can clearly beat naive baselines late in a season. It says nothing about beating the market.

### 6.6 Original IMD PICKS predictions

`imd-provenance/public-records` fixed 32 games in advance (the first eight per league from 2025-11-03 for NHL and NBA, 2025-11-06 for NFL and 2026-05-04 for MLB) and searched public sources for an IMD forecast that was independently timestamped before play, published by T and numerical. It found none: 0 of 32 [I].

This is a bounded-search limitation. It is not evidence that IMD made no predictions, and it is not evidence about their quality. The Internet Archive index was rate-limited during the search, so the archive was unsearched, not shown to be empty. The worker's statement about when the site was first deployed was source-flagged and is not repeated here as a finding. No private customer report was requested or accessed. **No comparison with original IMD predictions is made anywhere in this report.**

## 7. Which signals add value beyond market consensus

| Signal the goal named | Tested? | Result on holdout | Status |
|---|---|---|---|
| Bookmaker consensus | Yes, 4 leagues | The benchmark; best or statistically tied in every clean league | Verified at lag tier |
| Elo ratings | Yes, 4 leagues | Worse than M in NBA and MLB with intervals excluding zero; inconclusive in NHL; NFL quarantined | No incremental value shown |
| Statistical baselines (constant, home rate) | Yes | Never better than M beyond noise | No value |
| Blend of market and Elo | Yes, fixed and fitted | Worse in NBA; inconclusive elsewhere; fitted weights unstable | Not validated |
| Sport-specific model | 2022 NFL only, no market pairing | Beats naive baselines in holdout | Promising; incremental value over market untested |
| Home advantage | Yes, as a residual and as Elo bonus | Residual signs unstable | No value shown |
| Rest | Yes, 4 leagues | MLB consistent at moderate size; others not | Lead only |
| Travel | Yes, 3 leagues (proxy) | NBA consistent at small size | Lead only |
| Recent form, opponent-adjusted | Margin proxy only, 3 leagues | Signs unstable | No value shown; true opponent adjustment untested |
| Injuries and lineups | No | - | Untested |
| Kalshi, Polymarket | Yes, 356 games | All intervals cross zero | No incremental value shown |

"No value shown" means the study could not detect value with 62-103 games per league. It does not mean the value is zero. A true Brier improvement of 0.002 would be invisible here.

## 8. Missing data and inconsistent settlement rules

**Missing data.**

- Strict quotes at T: none in any league from any public source found. Historical odds from The Odds API are paid and were not purchased.
- First-planned windows (NHL/NBA November 2025, MLB May 2026): no reproducible odds file exists for them.
- MLB holdout spreads and totals: recorded as null by the collector although 273 spread pairs and 279 total pairs exist in the raw snapshots [A]. This was an extraction failure. The audit supplies a repaired extraction, ungraded; the selection evaluation was not re-run with it.
- The MLB holdout collector's prose says 103 games; its rows, the scorer and the official calendar all say 93 [A]. Forty-seven of its rows listed odds in name-sorted order; normalizing them left the scores unchanged [A].
- NFL 2022 weeks 5-13 forecasts (131 games) and all NBA 2022 forecast bodies: Internet Archive rate limits. NBA 2022 fixtures and finals were verified (108, 114, 103 and 119 by slice) but no forecast could be paired.
- Schedule versions: all calendars are as they read today. A game moved before play is not always visible (NHL 2026020346 lists two start times across sources; one MLB game on 2026-08-13 likewise).
- NBA Elo history: 15 official end timestamps were missing and the 6-hour proxy was used.

**Settlement rules that differ** [I unless marked].

| Topic | What differs |
|---|---|
| NFL ties | Kalshi pays 0.50 a side. Polymarket pays 50-50 on a tie or an unreplayed cancellation. Sportsbooks differ between push and void. Official data scores a tie as neither side winning |
| Postponement | Kalshi NFL terms say "two weeks" in one rule file and "48 hours" in a later one; the file in force for the panel dates was not recovered. Kalshi NHL, NBA and MLB: fair-price settlement if not started within 48 hours |
| Polymarket NHL | Terms change inside the holdout panel: the first 53 games wait for completion; the last 50 use a two-calendar-day deadline and 50-50 otherwise |
| Overtime | Included by Kalshi and by Polymarket for NHL and NBA. Polymarket NFL text does not state it; the three overtime games settled with the winner |
| MLB | Listed-pitcher, shortened-game and suspended-game rules of the three sportsbooks were not retrieved. An official win need not match a book's grading after a pitcher change |
| Sportsbooks generally | Settlement terms and whether the three books price independently were never verified [N] |

Across the 356 holdout games there were 0 realized settlement mismatches, fractional payouts or voids on either exchange. That is because no tie or cancellation occurred, not because the terms agree.

## 9. Selecting a primary prediction and one alternative

### 9.1 What was tested

A reduced, exploratory rule was run once on the L1 panels (`e03-selection-eval`), re-audited by `e04-implementation-roadmap`, and recounted here from the 356 event rows.

*Rule.* For each game take the three books' moneyline, spread and total at T. A family is eligible if at least two books quote it and all quoted lines agree. q is the median no-vig probability of a side. The primary is the side with the highest q if q is at least 0.55. The alternative is the highest q of at least 0.52 from the other family group (totals on one side; moneyline and spread on the other). Moneyline is never paired with spread. p is q passed through a logistic calibration fitted on development.

*Holdout results.*

| | Primaries / games | Won-lost | Hit rate | Mean q | Hit rate minus q, 95% interval | Brier with q, then with p |
|---|---|---|---|---|---|---|
| NHL | 101 / 103 | 72-29 | 71.3% | 65.9% | +5.3 pp [-4.5, +13.7] | .2105, .2124 |
| NBA | 84 / 98 | 53-31 | 63.1% | 69.4% | -6.3 pp [-12.9, +1.6] | .2254, .2333 |
| NFL | 54 / 62 | 33-21 | 61.1% | 70.0% | -8.9 pp [-17.3, -1.2] | .2214, .2234 |
| MLB | 54 / 93 | 25-29 | 46.3% | 59.9% | -13.6 pp [-26.2, -3.3] | .2588, .2524 |
| All | 293 / 356 | 183-110 | 62.5% | 66.6% | -4.1 pp [-9.3, +0.7] | .2257, .2278 |

- Primaries were 217 moneylines and 76 spreads; all 76 spreads were NHL.
- **Alternatives:** 16 issued, all NHL totals, 8 won and 8 lost. Of the 16 pairs, 4 both won, 11 split and 1 both lost, against 5.6 / 7.8 / 2.6 expected if the two were independent.
- **Line agreement is a real constraint.** Among 263 non-MLB holdout games, books disagreed on the spread in 47 (18%) and on the total in 125 (48%). MLB had no eligible spread or total because of the extraction failure in section 8.
- **Calibration after selection.** The calibrated p claimed 67.7% on average against a 62.5% hit rate; its gap interval [-10.2, -0.5] pp excludes zero. Calibration made the pooled primary scores worse.

*What this shows.* The rule contains no model: it picks favourites, including teams receiving a handicap. In three of four leagues the selected favourites won less often than their prices implied, and the calibration step increased stated confidence when it should not have. Selected picks scoring better than all candidates (Brier 0.0151 lower) reflects easier games, not added information. No conclusion about diversification follows from 16 pairs in one league over seven dates. This was not the registered selection protocol, whose cells need 250 decisions over multi-year blocks; the largest calibration fit here had 98 distinct games.

### 9.2 Recommended selection policy [H]

Drawn from the prospective protocol in `e02-selection-rule` and the audit in `e04-implementation-roadmap`. None of it is validated.

1. **Eligibility before ranking.** Only the main moneyline, spread and total for the full game, with the exact line, period and settlement rule recorded, at least two fresh book quotes, and agreement on the line. If lines disagree, that family abstains.
2. **Rank on a conservative probability.** Use the probability of winning conditional on a decisive result, p_D = P(win) / (P(win) + P(loss)), and rank by a lower bound on it, not the point estimate. Until a calibrated model exists, the ranking input is M and the pick is labelled as a market reference.
3. **Primary.** The highest lower bound, if it clears a registered floor. Otherwise no pick.
4. **At most one alternative, and off at launch.** Side plus total only. Never moneyline with spread, never opposite sides, never nested lines. It needs its own calibration evidence and a joint record of both-won, split and both-lost outcomes. Proposed gate: at least 100 jointly graded events over 20 time blocks before it is shown.
5. **Abstain openly.** Stale or missing quotes, disagreeing lines, unverified rules or an unsupported market produce "no pick", recorded with the reason and counted in coverage.
6. **Evaluate after selection.** Calibration is checked on the picks actually issued, by sport, market family and role. An all-candidates check is uninformative: both sides of every game average to 50% by construction.
7. **Never present the alternative as confirmation or as a hedge.** Both picks rest on one final score and can both lose.

## 10. Proposed model weights

**Validated weights: none, in any sport.** The table is a policy default.

| Component | Proposed weight, all four sports | Basis |
|---|---|---|
| Bookmaker consensus M (median no-vig across a fixed book list) | 1 | Best or tied in every clean holdout [R] |
| Elo, tuned Elo | 0 | Worse than M in NBA and MLB; inconclusive in NHL |
| Sport-specific model | 0 for now | Not paired against a market here |
| Injury and lineup adjustment | 0 for now | Untested |
| Recent form, rest, travel, home adjustment | 0 | No stable signal |
| Kalshi, Polymarket | 0 | All intervals cross zero |
| Calibration map | identity | Fitted maps made holdout scores worse |

The 0.8 / 0.2 market-Elo blend remains an unvalidated hypothesis: against it in NBA, inconclusive in NHL and MLB, favourable but quarantined in NFL. A component's weight should move off zero only through the gate in section 12, sport by sport.

One caveat on the default itself. "Weight 1 on M" means IMD's published probability would equal the margin-free market price, which a user could work out from any sportsbook screen. What IMD can add at this stage is presentation and accountability: honest probabilities, abstention, and a public, verifiable track record. Predictive value over the market must be demonstrated before it is claimed.

## 11. Calibration strategy and communicating uncertainty

### 11.1 Calibration [H]

1. **Start at identity.** Show M unmodified. The study's only calibration fits (a logit intercept per league; a logistic slope per league and market family) did not improve holdout scores and in the selection test worsened them.
2. **When data allow, shrink toward identity.** Fit logit(p_cal) = a + b logit(p) with a penalty pulling (a, b) toward (0, 1), on one side per game (home, or over). Fitting both complementary sides counts every game twice.
3. **Fit forward only.** Expanding chronological folds; each forecast calibrated only with labels available before it. Lock before the holdout block.
4. **Check after selection, by role.** Reliability of primaries and alternatives separately, by sport and market family, in bands with their counts.
5. **Minimum support.** No band is published with fewer than a registered number of distinct games (the design items propose 100 graded events and 20 time blocks per release cell). Unsupported cells stay at identity or abstain.
6. **Three-way markets** need a multinomial map, with probabilities checked to sum to 1.

### 11.2 How to communicate uncertainty to users [H]

- **Say what the number is.** Until a model is validated, the probability is a market reference: "what bookmaker prices imply after removing the margin", with the cutoff time shown.
- **Show probabilities, not confidence words.** Round to whole percent. Never "lock", "sure thing" or "guaranteed".
- **Show the track record next to the estimate, with counts.** For example, with illustrative numbers: "Picks we rated 60-70% in NHL have won 64 of 101 (63%) since launch." Withhold a band until it has enough games, and say so.
- **Say plainly that a pick can lose.** A 65% pick loses about one time in three.
- **Describe the alternative as another outcome on the same game.** "The two results can move together."
- **Make abstention visible.** "No pick at this cutoff: the available lines did not agree."
- **Separate pushes, voids and abstentions** from wins and losses in every record shown.
- **No return, profit or edge language anywhere.** This study measured none.

Suggested copy, to be filled only from the audited record:

> Market reference as of [time, zone]: [side, market, exact line]. Bookmaker prices imply about [NN]% once the bookmaker margin is removed. Our own track record for this market is still too short to report.

> Primary forecast: [side, market, exact line]. Estimated chance [NN]%. Forecasts like this one have won [W] of [N] ([PP]%) over [dates]. This pick can lose.

> Alternative: [side, market, exact line]. Another outcome on the same game; it is not independent of the primary.

## 12. Implementation roadmap for IMD PICKS

From `e04-implementation-roadmap/research-to-product`. All gates are proposed policy [H]. Nothing here requires or authorizes a change to the live site; phases 0-2 run in shadow.

**Phase 0 (about two weeks): data contract and rules.**
- Record types: event with schedule version; opportunity (event, horizon, cutoff); contract with rule version (market family, period, signed line, overtime, tie, push, void, postponement, listed-pitcher terms); observation (source, source time, receipt time, raw hash); forecast and decision; grade with evidence.
- A rules registry per source, so settlement differences such as those in section 8 are explicit.
- A fixture pack of awkward cases: moved starts, doubleheaders, ties, shootouts, extra innings, integer-line pushes, abandoned games, corrections.
- Acceptance: an independent replay of the fixture pack reproduces the same IDs, lines and grades.

**Phase 1 (weeks 2-6): shadow capture. This is the highest-value step.**
- Capture two-sided quotes from a fixed list of books at T with IMD's own receipt time, append-only.
- **Publish a hash of every IMD forecast before play to an independent timestamp** (a public commit, a timestamping service or a public archive). This fixes the gap in section 6.6: from the first day, IMD's record becomes verifiable by anyone.
- Capture exchange order books (bid, ask, depth) where public feeds permit, kept separate from trades.
- Capture official injury reports, projected lineups, goalies and probable pitchers with their publication times.
- Reconcile every scheduled game to an official final; keep a missingness ledger.
- Acceptance: a seven-day capture-and-replay drill; target 100 strict completed events for the first scored report, or publish what was attained and why.

**Phase 2 (weeks 6-12): frozen challengers and paired ablations.**
- Test each addition as an offset on the market: logit(p) = logit(M) + beta x, with beta shrunk toward zero, one feature block at a time, then drop-one from any blend.
- Suggested order, by where pre-game information is richest: NHL (starting goalie; goal-rate model with an overtime layer), NBA (availability from the official injury report; possessions and efficiency), NFL (quarterback changes; drive-level model), MLB (starter, bullpen workload, batting order).
- Leads from this study to register as specific hypotheses: MLB rest, NBA travel, NFL market-Elo blend.
- Exchanges: test M plus an exchange residual on strictly aligned two-sided quotes.
- Acceptance: shifting any feature's availability past T removes it from the forecast; adding a later event cannot change an earlier prediction.

**Phase 3: gated release, one sport and market at a time.**
- Proposed gate per cell: at least 100 distinct graded holdout events, both outcomes present, at least 20 time blocks; block-bootstrap upper bounds of the paired Brier and log-loss differences below a pre-registered margin against M; the same direction in a later confirmation block; no material loss of coverage; Holm correction across the sports and candidates tested.
- For calibration of a selected role: the clustered 95% interval of (hit rate minus stated probability) within plus or minus 10 points.
- Until a cell passes, it shows the market reference or abstains. `validated_weights` stays null.
- Monitoring: timing, freshness, book quorum, grading and coverage continuously; paired scores and reliability at fixed reviews. A leaked result, bad timestamp or failed replay stops the affected scope. Two consecutive reviews outside budget roll back to M.

At the pace seen in these panels, a league supplies about 100 games in one week (MLB), two weeks (NHL, NBA) or six to seven weeks (NFL). The 20-block requirement is the binding one. By my arithmetic, 20 blocks of 28 days is about 80 weeks of play: roughly three regular seasons in NHL, NBA or MLB and four to five in the NFL. A shorter block length would have to be justified and registered in advance.

## 13. Applying this to UFC, football, tennis and other sports

No data from these sports was collected. Everything here is a design hypothesis [H].

What transfers unchanged: the cutoff rule, the fixed calendar denominator, market consensus as the default and benchmark, paired proper scores, forward-only fitting, abstention, pre-play hashing of forecasts, and release gates per sport and market.

What must change:

- **UFC.** Use commission bout IDs and scheduled rounds. Opponent substitutions and card changes create new opportunities, not edits. Draws, no-contests and overturned results are explicit states. Method and round markets need their own rules. Fighters compete rarely, so ratings need wider uncertainty and fewer events arrive per month; release gates will take longer to reach.
- **Association football.** The regulation result is three-way (home, draw, away): use a coherent three-outcome probability and multiclass Brier and log loss. Elo's expected score is not a win probability when draws exist. Extra time and penalties belong to separate "to advance" contracts. Goal-count models with an explicit draw probability are the natural first challenger.
- **Tennis.** Record surface, round, best-of-three or best-of-five and the deciding tie-break format. Retirements, walkovers and defaults settle differently across books and must be explicit. Surface-adjusted ratings and a point-to-match model are the natural challengers. Home advantage, rest and travel are not directly applicable.
- **Any sport.** Expect the market to be hard to beat where it is liquid. Look for value where pre-game information arrives late and is public with a timestamp (goalies, lineups, withdrawals), and test it as an offset on the market.

## 14. Limitations

1. **Lag, not strict.** Every L1 price is an observation up to 60 minutes old at T, dated by the publisher's clock. Public availability by T is independently witnessed for one row.
2. **Short windows.** 7-14 dates per panel. Adjacent fortnights differ by more than any model-versus-market contrast. "Inconclusive" is the expected honest result and is what most contrasts returned.
3. **Descriptive intervals.** Resampling whole dates does not repair timing, selection or dependence across dates. No multiplicity correction was applied to roughly a hundred reported contrasts; the handful of intervals that exclude zero should be read with that in mind.
4. **Shifted windows.** NHL, NBA and MLB windows are not the first-planned ones. The four leagues come from different months and seasons; no cross-league ranking is valid.
5. **One odds source, three books.** A single hobbyist repository. Whether the three books price independently is unverified, so M is an observed-price reference and not a proven independent consensus.
6. **NFL model results quarantined** (section 6.1). NHL, NBA and MLB scorers recorded their own freeze times, with no external witness.
7. **Elo is a new simulation** with a 6-hour result-availability proxy. The NBA version gives the home bonus at neutral sites and uses postseason and Cup games in signal histories.
8. **Exchanges are last executions**, not quotes; trade sizes and activity units differ by venue.
9. **Archive benchmark unverified at source** and missing weeks 5-13.
10. **Untested:** injuries, lineups, goalies, starters, opponent-adjusted form proper, sport-specific models against a market, totals and spreads as forecast targets, and any sport outside the four.
11. **IMD's own forecasts: unverified.** Nothing here measures IMD PICKS' past or present accuracy.
12. **Worker reports.** Acceptance of an item by the plane is not scientific validation. Seven results used here carry source flags (section 3).

## 15. Verified findings and hypotheses, side by side

**Verified** (re-scored here or independently audited):

- 704 unique completed games with lagged pre-event bookmaker moneylines and official finals; calendars reconcile; 0 ties.
- Consensus Brier and log loss for all eight panels (section 6.1).
- Per-game rows reproduce every holdout score reported for E, E2, B, W, I, Kalshi and Polymarket.
- 2022 NFL: 140 official finals; score arithmetic for F, E and E2.
- Selection counts: 293 primaries, 183-110; 16 alternatives, 8-8.
- MLB holdout is 93 games; its spread and total nulls were an extraction failure.
- Every attempted re-fetch of an archived forecast page failed (39 requests).

**Reported by one worker, not re-checked:** price rows outside the audited samples; publisher clocks; most push-witness claims; exchange fills and rule texts; Elo simulations; signal statistics; 2022 forecast values; the IMD provenance search.

**Hypotheses:** every weight; the 0.8 / 0.2 blend; MLB rest and NBA travel as leads; the NFL market-Elo pattern; that injury and lineup information adds value beyond the market; the selection policy, calibration scheme, release gates and user copy; every recommendation for UFC, football and tennis.

**Not established:** any strict at-T benchmark; any IMD forecast or accuracy; incremental value of any signal over market consensus; validated weights; calibrated selected-pick probabilities; benefit from an alternative pick; settlement equivalence across venues; any return, edge or profit.
