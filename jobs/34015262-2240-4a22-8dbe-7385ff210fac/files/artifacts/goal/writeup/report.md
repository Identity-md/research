# IMD PICKS | How to improve Swarm forecasts

**Research decision · 25 December 2026 UTC**

Keep Swarm unchanged. First make each selection traceable to an event, an information cutoff and an exact outcome. Then test how confirmed availability changes minutes, matchups and scoring opportunities. Ask the reviewer to name the fact that moved the estimate, the closest rival market and what could reverse the call.

- **No proven improvement over Swarm.** Public forecasts won 90/147 graded fixtures. Blending toward market prices changed 2/27 held-out estimates. Removing dated or inadequately timed quotes leaves six tests on one day and zero changes.
- **Easier outcomes can inflate accuracy.** Soccer market selection gained 10.70 percentage points of hits, 8.18 already implied by prices. The strongest separate experiment was Formula 1 points finishes against a grid-only benchmark.
- **Coverage is provisional.** The client exposed 58 sport identifiers across 93 categories. Sections 6–7 give rules for all 58. Only 22 have specialist profiles. The other 36 are named-event research paths. Server completeness is unknown.

All times UTC. Intervals are 95% unless stated. “pp” means percentage points. Negative loss differences favor the first method.

## 1. What to fix first

Ranks reflect expected impact and evidence for the diagnosis. No causal accuracy effect is established. Estimates assume existing exports and exclude waiting for outcomes.

|Rank and failure|Impact|Evidence|Cost / speed|First test|
|---|---|---|---|---|
|1. Event, time or contract mismatch|High|High|Low–medium, 1–3 days|Replay signed lines, periods, quote ages and changed starts. Quarantine wrong joins.|
|2. Duplicates and inconsistent grades|High|High for repeats, medium for grades|Low–medium, 1–3 days|Trace each slot to one first forecast and official grade. Retain revisions and failures.|
|3. Availability cited without a mechanism|High for roles and scoring|Medium|Medium, days|Compare starter/replacement scenarios with baseline and unchanged-roster controls.|
|4. Unchecked calibration and selection|High|High for arithmetic, medium for harm|Low for checks, weeks or seasons for validation|Fix the target, test calibration, then compare selectors on identical menus.|
|5. Missing picks, generic risk, weak alternatives|High for usefulness|High|Low, same day alongside capture|Check for a primary, distinct alternative or reason, local failure mode and sensible precision.|
|6. Shared evidence mistaken for independent votes|Medium|Medium|Low, 1–2 days|Trace common feeds. Compare blind vs shared review on seeded errors at equal cost.|
|7. Fragmented coverage|High in affected segments|High for listing gaps|Medium–high, days|Check paginated provider lists against official schedules. Prioritize gaps by actual request volume.|

## 2. What earlier work and reports show

### Seven prior studies

[b02-audit](https://api.imd.fun/artifacts/c779dbdc135ad99582bb6504e09d07e115e81b1832c58372217e50e6370f154c), 2026. Published results overlap and use different targets and scales. Adoption unverified.

|Study|What it tested and found|Implication|
|---|---|---|
|[S01](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/9a690dbd-958f-4639-9b5c-62b73f375d59/files/artifacts/goal/writeup/report.md) · Dec 24|348 development and 356 holdout games. Consensus binary Brier for NFL 62, NHL 103, NBA 98 and MLB 93 was .2260, .2464, .2299 and .2553 respectively. No reliable improvement over consensus. NBA 80% market blend worsened Brier by .0033 [.0007, .0058].|Use lagged consensus as a control. Only 7–14 dates per league. NFL outcome exposure was quarantined. None of 32 IMD rows passed independent provenance checks.|
|[S02](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/985fec7c-9c79-4faa-8462-1647f676e1cc/files/artifacts/goal/writeup/report.md) · Dec 22|Two-day-ahead EPL, 42 fixtures including a nested slate. Market/hybrid vector Brier .55485/.55570. On a separate 194, hybrid minus market −.00015 [−.00485, .00446].|The gated version reproduced the market. Overlapping validation and unavailable execution prices limit claims.|
|[S03](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/0625dfe6-d65a-45b9-9728-44996542c3ff/files/artifacts/goal/writeup/report.md) · Dec 22|Brief 8.4.0 audit and EPL 760/380/380 split. Rolling Poisson on the reserved set beat frequency by .0587 Brier but differed from static Poisson by −.0137 [−.0393, .0150].|The reserve had been inspected, availability assumed two days later. No native comparison. Recheck line-insensitive joins and version hashes.|
|[S04](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/61ee9637-5e19-4add-a337-dbfa5d72bb0f/files/artifacts/goal/writeup/report.md) · Dec 22|Market benchmarks beat price-free alternatives in NFL, NBA, NHL, UFC, ATP and EPL tests. Soccer menu hits 62.9% vs 54.7% across 5,253 games, largely at shorter prices. Return difference included zero.|Separate prediction quality from target choice. Quote timing and ATP data quality remain limitations.|
|[S05](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/618fbe3f-17ac-4c1d-8b59-c81b0c8a3374/files/artifacts/goal/writeup/report.md) · Dec 7|116 games, 101 menus, 84 settled. In the current subset the lowest-scenario rerank already agreed on 33/35 picks. Hit difference +4.8 pp [−11.4, 22.7] on 21 settled.|15/30 menus had identical bands. Only one of 11 latest games had settled. Reconcile cards and manual grades first.|
|[S06](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/9a26a795-0f30-4649-bd66-ab0f7e7c8c63/files/artifacts/goal/writeup/report.md) · Dec 5|26 orders, 197 slots, 97 events. 120 scored rows from 65 events hit 70%, Brier .2163, log loss .6251. In 83 rows/56 events IMD .2109 vs book .2114, paired Brier −.0005 [−.0113, .0112]. Hypothetical 109-row ROI +8.6% [−9.0%, 25.7%].|40 slots lacked readable primaries. Repeats, mixed briefs, reported value-sign conflict, missing JSON and timing questions prevent a profit claim or a trend comparison.|
|[S07](https://raw.githubusercontent.com/Identity-md/research/85291c8f14416d701428d73e46b7e439697d7940/jobs/cd6269f7-dd6c-4e23-84f1-62d7088cab8e/files/artifacts/goal/writeup/report.md) · Nov 29|20 sport profiles, source and learning specifications, synthetic checks. No eligible matched bookmaker pair or accuracy trial.|Reuse the evidence discipline. Test every proposed weighting rule.|

### How Swarm appears to work

At 15:18 on Dec 25 the audit froze the newest 12 qualifying requests in the [public index](https://api.imd.fun/jobs?limit=500) before opening reports. Dec 7–24 orders covered 126 slots (63 NHL, 28 NBA, 19 soccer, 9 NFL, 6 MMA, 1 boxing) with at least eight repeats. They overlap the wider audit below.

Publicly, orders name events and starts, researchers gather evidence, reviewers recompute, blend or rerank scenarios, then issue choices and grading terms. Some settlement is manual. Internal handoffs, customer receipts, UI/PDF parity and any production learning remain unverified.

- [R01](https://api.imd.fun/artifacts/fcd421832bef13ad9626fc834945f1ae869305a63059cf79a8219180e86be5d3) distinguished practice from active status but lacked a boxing pick. [R02](https://api.imd.fun/artifacts/a1db8c5fb01dc442aea6fab554e49aec5aec452ce08c73251b0501030655d797) tested empty-net scoring across a varied menu. [R03](https://api.imd.fun/artifacts/d78201a988b93c0192f3ea96e6bf692539a4bde1fc1df46b6df7cd0babbc143d) offered 14 moneylines with opposite alternatives. Its 94.6% San Antonio forecast ignored cited absences yet won. This shows process risk.
- [R04](https://api.imd.fun/artifacts/6916bed8874abcc2f207fcf076775e6624a1156462fcc43bdfc7557dc43e9177) omitted personnel from a 50/50 blend. [R05](https://api.imd.fun/artifacts/b57f8ac4f7c61285ac6827c44cefbb8bb651bd7e3b6498f81c797d55eb8672a4) dated rest, availability and weather but had only 15/28 historical price pairs. [R06](https://api.imd.fun/artifacts/006347b7b621a8e21fd4106c8edd6986610d80c5fcfe48412b73d70a5111e2dc) used venue expected goals (xG) and projected lineups as counterevidence.
- [R07](https://api.imd.fun/artifacts/408f9851f3e06202b3642842bc2834a2b4e0f0be445f9d83ce7dfb3d6efbb102) printed six decimals despite missing pace and disputed starts. [R08](https://api.imd.fun/artifacts/fd3fbbdb1766282575017b5e7e66044a419d79f9f1f942b929062f46a34b498a) reported access at 22:38 after a 22:32 handoff. [R09](https://api.imd.fun/artifacts/135e40d49f590f609f858619c4e4bb9009d0fe5c790d02afb2da76da2d1dc9d2) used distinct models but repeated one risk headline 12 times.
- [R10](https://api.imd.fun/artifacts/41e0a6d72b45eac10cda3c0a713ccb816db0d1ad9c15f8d7e37a6199b5809fcd) used five Champions League games without domestic strength or confirmed starters. [R11](https://api.imd.fun/artifacts/e46577e0aaa2b09b3c7c3a199c304408b87dce8261fe5b213f9eb65234ba18b6) cited a prior fixture’s goalie. [R12](https://api.imd.fun/artifacts/b0a376ca94ca13dff173334d064f6c7ad64dac593d159ffc161e954bc19c793d) labeled four conditional bets despite unresolved execution. R01–11 withheld endorsements.

**Why R04’s conservative value test fails on a positive-margin binary board.** The minimum scenario included the margin-free market share. With decimal price d and reciprocal sum Q > 1, the lower probability cannot exceed 1/(dQ). Conservative binary expected net return is therefore at most 1/Q − 1, negative. Derive downside from independent sporting scenarios and benchmark against the market separately.

### Defect screens across 21 public jobs

[b10-dec05-08](https://api.imd.fun/artifacts/b514f8219a45d8a10556fe0a36ac878960f828e77ec14ba3731f4a07735163e9) examined 79 slots in 11 jobs and [b10-dec08-24](https://api.imd.fun/artifacts/715fca1140f6727e7caa7b61f7eab4f3fc1560320d668c62d893a9b95c51f5bc) examined 103 in 10. Repeats count because the unit here is the rendered slot. Procedures differ. Read columns separately.

|Check|Dec 5–8|Dec 8–24|Interpretation|
|---|---:|---:|---|
|Excess precision|15/79|36/103|Forecast cells vs primary or interval endpoints. Retain raw estimates internally.|
|Availability doubt without central adjustment|14/79|46/103|Explicit omission vs broader single-reader inference, with 47 later undecidable.|
|Repeated sentence|58/79|99/103|Markdown risks/reasons vs normalized bundle text, four or more words. Legitimate warnings included.|
|Missing or unresolved choice|0/79|1/103|Early links resolved. Later ec7a4257 slot 9 lacked both picks.|
|Incomplete price, book or observation time|33/79|12/103|Early includes three windows without exact times. Later missing primary counted separately.|
|Known fetch or creation after listed start|0/79|0/103|Three earlier slots had incomplete fetch clocks. Delivery order needs a separate test.|
|Within 1 pp of adjusted market|3/49|14/87|Comparable subset only. Double-chance methods differed. Proximity cannot establish copying.|

Slot 1 of f3e37563 gave a goalie warning for Brooklyn–Chicago basketball. Move shared caveats to a slate note and check sport relevance. Five early BET labels included Washington–Vancouver twice. No later labels appeared. Execution is unknown.

## 3. How well did the public forecasts do?

**Provisional baseline.** b03-datasets found no complete pre-start ledger. The six e03-swarm-ledger slices later recovered report-stamped selections. b08-score evaluated them at 17:03:45 on Dec 25. b12-pairs reconciled 21 manifests and hashed bundles. Exact production version and population remain unknown.

### From 182 slots to 147 scored fixtures

|Step|Count and treatment|
|---|---|
|Original slots|182 = 102 won + 70 lost + 8 pending + 1 UFC no contest ungraded + 1 boxing no pick. No recorded pushes. Forecast-only selections count.|
|Identity|158 literal IDs resolve to 157 fixtures. Dallas at Seattle, ESPN 401873108, carried both NFL and football prefixes. Check participants and start before merging.|
|Repetitions|22 fixtures repeated. Remove 25 later slots. Eleven kept side, line and market. Eight of those moved by at least 1 pp. Preserve every version.|
|Scored|90 won + 57 lost. First graded and first created give the same totals here. Never backfill an excluded first quote.|
|Alternative|87/145 earliest graded alternatives won, 60.0% [51.9%, 67.6%], mean p 55.6%, Brier .2395, log .6722. All 14 under 50% were opposing R03 selections. Two overtime settlements remained unclear.|

**Primary hit rate 61.22%** (Wilson 53.16–68.72%). Mean stated probability 67.15%. Forecast minus outcome +5.92 pp [−3.01, 13.88]. Binary Brier .2340 [.2034, .2602], log loss .6613. Brier minus always .5 was −.0160 [−.0466, .0102]. These are mixed outcomes. The calibration gap merits investigation but its interval includes zero. The score intervals use 2,000 resamples of 13 UTC event dates. Wilson intervals ignore clustering.

|Slice|Wins / n|Mean p|Brier|Log loss|
|---|---:|---:|---:|---:|
|NHL|48/75|66.9%|.2250|.6442|
|NBA|16/32|66.8%|.2683|.7289|
|Soccer|13/18|71.0%|.2224|.6408|
|NFL|7/16|64.3%|.2693|.7322|
|MMA|6/6|68.0%|.1047|.3881|
|Winner / moneyline|28/52|66.7%|.2557|.7056|
|Puck line|19/28|70.6%|.2229|.6408|
|Game total|11/25|63.9%|.2742|.7426|
|Team total|14/16|69.0%|.1479|.4779|
|Point spread|4/8|58.4%|.2476|.6880|
|Double chance|2/5|72.0%|.3605|.9473|
|Fight distance|5/5|68.6%|.1011|.3796|
|Soccer three-way selection|2/3|66.0%|.3051|.8328|
|Both teams score|3/3|72.7%|.0779|.3221|
|Goal handicap|2/2|68.2%|.1023|.3842|

Both breakdowns score the same events as pick vs rest. Different base rates preclude ranking markets by hits. Six MMA wins give a Wilson lower bound of only 61%.

|Primary probability, lower inclusive|n|Mean p|Observed hit rate [Wilson]|
|---|---:|---:|---|
|Below 50%|0|—|—|
|50 to under 60%|23|56.6%|43.5% [25.6%, 63.2%]|
|60 to under 70%|74|64.7%|63.5% [52.1%, 73.6%]|
|70 to under 80%|39|73.4%|64.1% [48.4%, 77.3%]|
|80% and above|11|83.3%|72.7% [43.4%, 90.3%]|

**Grade quality.** Dec 5, Dec 6–7 and Dec 21–24 ledger sources were flagged. b08 found agreement on 15 samples and 25 extra [NHL finals](https://api-web.nhle.com/v1/score/2026-12-06), but three NBA checks relied on summaries. Of 117 links b12 reached 60 directly and recovered 55 ESPN headers elsewhere. Two UFC links stayed inaccessible. Matching IDs cannot certify grades.

### Three different price comparisons

**Broad diagnostic · b08-score.** Of 147, 108 had a recorded comparator over 11 dates. These hit 59/108 versus 31/39 without a comparator, with different market mixes. Swarm vs bookmaker Brier .2559 vs .2468, paired difference +.0090 [.0001, .0219]. In 58/200 alternate random seeds the interval included zero. Log losses .7083 vs .6907, difference +.0176 [−.0027, .0452]. b08 doubled two overlapping double-chance shares to target total mass two. Omitting all five double chances gives a cleaner sensitivity, n=103, Brier gap +.0085 [.0005, .0213]. Time, push and settlement mismatches limit both comparisons.

**Contract audit · b12-pairs.** Of 136 ledger comparators 128 had a win/loss. Only 58 slots across 53 fixtures had a compatible reported board, mutually exclusive sides and usable timing and settlement. Of 124 exclusions the first failure was uncertain settlement 51, missing prices 31, push risk 18, creation after reported delivery 17, missing fetch 3, overlapping outcomes 3, no pick 1. Start conflicts overlap other failures. The 17 chronology conflicts span 09f1c2d9, f3e37563 and 6a2394e6. For the last, delivery at 22:42:58.880 preceded creation at 22:44 on Dec 9. All creations preceded start. Clarify clock definitions.

**Chronological test · b13-pairs.** Deduplicate first. This leaves 43 strict pairs split by report creation at **Dec 15, 2026 00:00**. Train on 16 earlier records with starts before Dec 14 and no flagged disputed grades. That one-day buffer substitutes for missing settlement clocks and cannot prove label availability. Test on 27 created from Dec 15 with graded pre-start forecasts. Outcomes were visible when the experiment was designed. This is a retrospective test with held-out dates.

For each sport × market family × period let p be Swarm, q the margin-free share for its exact selection, y the win indicator and x = q − p. Fit only on training observations, with penalty .10 chosen for sparse groups.

`w = clip(Σ x(y−p) / (.10 + Σ x²), 0, 1)` and `challenger = p + w(q−p)`. Unseen groups get w = 0. Full-game overtime, hockey shootouts and regulation stay separate. This changes probabilities only.

|Method on the same 27 selections|Mean forecast|Hits|Brier|Log loss|
|---|---:|---:|---:|---:|
|Swarm|66.60%|17/27|.232458|.660509|
|Challenger|66.37%|17/27|.229987|.655497|
|Reported market q|62.14%|17/27|.229090|.651146|

Hits are fixed by design. Breakdown by market gives NHL handicaps 12/16 and winners 2/4, NBA handicaps 1/1, totals 2/4 and winners 0/1, NFL handicap 0/1. There were only four date blocks, Dec 16, 18, 20 and 23.

|Challenger minus reference|Δ Brier [paired interval]|Δ log loss [paired interval]|
|---|---:|---:|
|Swarm|−.002471 [−.015447, 0]|−.005012 [−.031249, 0]|
|Market q|+.000897 [−.006451, .010340]|+.004351 [−.012908, .026429]|

**Independent arithmetic check.** I recomputed all 58 board shares, refit the strict weights on first occurrences and reproduced the paired intervals (20,000 UTC start-date resamples, fixed weights, seed 20261225). Only Chicago +3.5 at Buffalo (57.4% to 52.0%) and Golden State over Dallas (60.8% to 60.2%) changed. Both lost. Both carried flag C for a dated price source. Weights came from one NFL spread and three NBA winner training rows.

- Removing C and Y (explicit missing native quote times) leaves 31 slots across 27 fixtures before choosing first reports. Deduplicating first, applying these exclusions and refitting gives 14 train and **six NHL tests, all Dec 16**. Zero changes, 5/6 hits, both Briers .1691 vs q .1679. One date cannot support a date interval. This added sensitivity is exploratory.
- b13’s weaker ledger-price variant retained compatibility checks, 17 train/27 test. Differences vs Swarm were −.002545 [−.015611, 0] Brier and −.005165 [−.031593, 0] log loss.

“Strict” checks reported terms. Execution is unverified. **Executable ROI and closing-line value (CLV) are unavailable.** Neither side shows a reliable edge.

## 4. What the historical experiments support

These e02-pilots (b06) lack paired Swarm picks. We use e03-pilot-audit (b09) corrections. Original intervals use 2,000 whole-week resamples, seed 20261225. Reproducing archived files cannot establish historical availability.

### Soccer · keep the market control and isolate selection

**b06-soccer-forecast.** [Football-Data](https://www.football-data.co.uk/data.php) and its [column definitions](https://www.football-data.co.uk/notes.txt), 36 files across E0, E1, SC0, B1, P1, SP1, D1, I1 and F1. Train 9,449 matches in 2023/24–2025/26. Test 1,388 results July 31–Dec 22, 2026, 19 weeks. No detected duplicate division/date/ordered-team keys. The goals model used league venue rates and shrunk attack and defence over the last 20 same-division games at least two calendar days old. The xG variant lacked long histories. Neither fully adjusts prior opponents or lineups.

|Three-way result|n|Accuracy|Summed Brier|Log loss|Δ Brier vs pre-close market|
|---|---:|---:|---:|---:|---|
|Normalized average H/D/A|1,388|53.03%|.5770|.9712|Reference|
|League frequencies|1,388|44.38%|.6470|1.0694|+.0699 [.0550, .0836]|
|Rolling Poisson goals|1,388|50.72%|.6023|1.0073|+.0253 [.0183, .0322]|
|Rolling xG|1,302|49.62%|.6077|1.0150|+.0314 [.0210, .0421] on common rows|
|80% market, 20% goals|1,388|53.31%|.5793|.9747|+.0022 [.0008, .0037]|
|Equal blend|1,388|52.23%|.5853|.9835|+.0082 [.0047, .0118]|
|Closing reference|1,388|53.17%|.5745|.9670|−.0026 [−.0047, −.0002]|

Neither blend reliably improved accuracy. The close reduced log loss by .0042 [.0008, .0075]. Reserve it for evaluation. b03’s 380-row EPL check found selected pre-close and closing fields but no native quote clocks.

**b06-soccer-menu and b09-soccer-menu.** Same files and test events. Two archive seasons for checks, 2025/26 development, fixed rules with no fitted parameters. Compare A, highest adjusted 1X2 probability, to B, highest across 1X2, over/under 2.5 and both Asian handicap sides. Normalize each board first. B chose 352 identical 1X2 picks, 847 totals and 189 handicaps. Split quarter lines equally. Half wins count positive, full pushes drop out of hits. Scores weight both methods by B’s decided stake.

- 867 wins, 16 half wins, 14 pushes, 4 half losses, 487 losses. On 1,374 nonpush games B hit 883 vs 736 for A, **+10.70 pp [7.48, 14.06]**. On 1,364 decided units paired binary Brier fell .00609 [.00218, .01070] and log loss .01267 [.00456, .02228]. These comparisons survive the audit’s Holm adjustment across ten contrasts.
- B exceeded its own price proxy by 4.09 pp [2.09, 6.16], but changed the target. Prices implied +8.18 pp, leaving +2.52 pp [−.66, 5.81] unexplained. **No proven extra skill.** Hypothetical B returns at average prices −.55% [−3.79%, 2.88%] and best prices +2.24% [−1.11%, 5.79%] lack execution evidence. Neither comparison establishes profit.
- Requiring decimal price ≥1.50 worsened Brier by .01245 [.00724, .01716]. The apparent accuracy gain was unstable. Requiring p ≥65% retained only 311/1,388. Keep forecast coverage fixed.

### Tennis · test court effects as an adjustment

**b06-tennis-surface and b09-tennis-surface.** [TML archive](https://github.com/Tennismylife/TML-Database) with a [later 2026 file](https://stats.tennismylife.org/data/2026.csv). Train 15,138 in 2019–24, choose Elo K=24 on training loss, release updates after 28 days, quarantine cross-year overlap. Test 5,415 ranked completed ATP matches in 2025–26 over 83 weeks. Removed one test duplicate, 167 retirements, 42 walkovers, one other score and 80 absent or tied ranks. Completion is partly known only afterward. Dates approximate tournament starts and some ranking histories changed.

Overall Elo accuracy/Brier/log were 63.40%/.22086/.63143. Equal overall and surface probabilities gave 64.10%/.21954/.62791, Δ Brier −.00133 [−.00296, .00024]. Surface alone worsened Brier .00308 [.00004, .00611]. Rank alone had 3,502 hits but fixed confidence worsened Brier .00771 [.00267, .01282]. On clay, n=1,553, blend Δ −.00414 [−.00793, −.00033] failed Holm across 15 tests and both annual intervals included zero. In the blend’s ≥90% bin mean p was 93.2%, with 106/116 hits. Retain overall Elo as control. No WTA or price inference.

### T20 · keep pre-toss and post-toss models separate

**b06-cricket-t20.** [Cricsheet IPL](https://cricsheet.org/downloads/ipl_json.zip) and [BBL](https://cricsheet.org/downloads/bbl_json.zip), two unusable dates removed. Train 1,576 through 2023, test 335 from 2024, six test no-results omitted. Freeze through the previous day. Team Elo K=20 with 2% pull to 1500 after each result. On 252 training validation games the selected venue chase coefficient was zero.

Ordinary-game accuracy/Brier/log loss for IPL n=211 were 47.87%/.2549/.7033. BBL n=108, 60.19%/.2486/.6908. Against p=.5, Brier differences span [−.0025, .0127] and [−.0170, .0150]. BBL accuracy gained 10.19 pp [2.78, 17.96] against half-credit ties. Across 215/114 scored IPL/BBL contests, chasing sides won 54.9%/63.2%, yet predicting a certain chase win gave ordinary-game Brier .445/.352. Rain-adjusted and Super Over samples are tiny. The first-listed team never chased in these ordinary tests. Use neutral IDs pre-toss. The BBL first-team 60–70% Elo bin hit just 3/12 (mean p 63.7%).

### Formula 1 · test scoring points first

**b06-f1-grid and b09-f1-grid.** [Jolpica](https://api.jolpi.ca/ergast/f1/) results, qualifying and sprints. Train on 190 eligible races in 2014–23. Test 67 in 2024–26, 1,381 driver rows clustered by race. For positive Grand Prix points use smoothed grid-slot rate (successes + .5)/(entries + 1). Multiply its odds by exp[2(driver − .2) + 3(constructor − .2) + .5] using trailing five starts’ points/25 and constructor per-car form, .2 for missing history. Parameters selected on training loss.

**Brier .154366 → .142195**, Δ −.012171 [−.019581, −.005012], better in 46/67 races, survived Holm over 11 comparisons. Accuracy 80.23%, Δ +.72 pp [−.58, 2.09]. Log loss .46495, Δ −.01617 [−.04323, .01254]. Annual Brier differences −.01898, −.00131 and −.01545. The 2025 interval includes zero. In the ≥80% bin mean p was 94.6%, observed 404/454 (89.0%). Check the upper tail before use. Winner log loss failed correction. Podium and sprint-weekend differences remain inconclusive.

Recorded grids may reflect later changes. Excluding four test races on qualifying vs classified field depends on post-start data. Reinstating classified fields gave 71 races, 1,464 rows, Δ −.01174 [−.01868, −.00522], still an archive test. Freeze actual starters before lights out and compare grid, driver alone, constructor alone and combined form. Their incremental benefits remain uncertain.

## 5. How to make one forecast for one event

**Proposal from the three b04 methods.** Standardize the evidence record. Choose the mechanism, horizon, weights and market for the individual contest.

### Build the evidence

1. **Identify the event.** Match competition, season, stage, official occurrence ID, participants, surface, venue, leg, time zone and start history. Check aliases, doubleheaders and postponements. Deadline D is the then-scheduled start minus a registered lead. Save actual start separately. Pre- and post-lineup are different horizons.
2. **Date each fact.** Store URL, root provider, extracted value, units, revision hash and publication, observation, receipt and usable times. Prefer the governing body for rules/results, league or team for status, venue forecast for conditions and book for terms. Practice cannot confirm a starter. Count syndication once. Preserve conflicts, branch on material possibilities and lower confidence.
3. **Adjust for opponents.** Estimate longer-run ability in comparable competition. Measure recent form as per-opportunity residuals against prior expectations given opponent, venue and role. Shrink the average by effective exposure divided by exposure plus fitted prior strength. Tune decay and shrinkage in earlier folds. Revisit after promotion, roster or partner change. Avoid counting a result, margin and derivative rating three times.
4. **Explain the effect.** Redistribute missing minutes, usage or phases to named substitutes. A goalie change affects conversion. A closed roof removes wind exposure. Check recovery, workload, travel and time zones. Infer tactics from deployments and motivation from standings incentives plus behavior. Map news to the affected input. Record whether conditioned, stressed only or omitted and why.
5. **Simulate outcomes.** Fit score pairs, possessions, service games, finish order or other sport-specific paths. Test plausible roster, pace and weather states. Use earlier evidence for mixture weights or give a conditional base and scenario range without statistical coverage claims. Regrade all candidates on common paths and show what changes the leader.

### Choose the market

Freeze the menu and tie rule. Check winner including draw, signed handicap, total, team markets, player props and specialist endpoints. Log exclusions. Spreads need margin tails, totals need pace and conversion, props need role, opportunity and stat authority. Bind period, overtime, shootout, participation, retirement, abandonment, ties and corrections. If ticket terms are ambiguous forecast the official sporting outcome.

**Risk.** Store full win, half win, push, half loss, full loss and void masses summing to one or exact payout states. Split quarter lines equally. Display full-win probability and, for partial wins, any-positive chance. Risk % = 100 × chance of negative settlement including partial loss, or of forecast failure for unpriced outcomes. Refunds are separate. Condition on valid results when void mass is unknown. Tolerance is a separate preset loss-risk ceiling.

**Price.** Save independent model p, raw implied 1/d, adjusted q, blend weight and final estimate separately. Normalize reciprocals on a simultaneous exhaustive exclusive board at one book. Stress with a [power adjustment](https://www.sciencepg.com/article/10.11648/j.ajss.20170506.12), choosing k so Σ(1/d)ᵏ = 1. Derive double chance from 1X2 components. Compare refundable lines on p(win)/(p(win)+p(loss)). Compare opener to latest only at identical book, line, side and period. Separate threshold changes. No earlier snapshot means unknown movement. Avoid counting news already in a blended price twice.

[R05](https://api.imd.fun/artifacts/b57f8ac4f7c61285ac6827c44cefbb8bb651bd7e3b6498f81c797d55eb8672a4) slot 1 illustrates the distinction. Florida +1.5 at Boston including OT/shootout, [DraftKings via Action](https://www.actionnetwork.com/nhl/florida-panthers-vs-boston-bruins-prediction-picks-odds-nhl-tuesday-december-15), Dec 15 20:40:19, reported prices 1.350877 and 3.30. Raw implied 74.0%, adjusted 71.0%, Swarm 68.6%. Execution unknown.

**Ranking.** Expected net per unit = p(full win) × (d−1) − p(full loss) + Σ(partial probability × signed payoff) − costs. Group substitutes by shared driver and joint loss. Require verified access, terms, costs, independent evidence, at least medium confidence, risk inside the preset cap and positive edge under both adjustments. Replay the full search in earlier folds. Rank by worst scenario’s tenth percentile net expectation across refits above a preset error buffer, then lower risk, tighter range, local calibration and stable ID. Without reliable uncertainty suppress value.

**Always give the best defensible prognosis.** Without value, rank by evidence, scenario stability and relevant validation. Prefer the modal core outcome if targets are incomparable. Avoid extreme lines chosen for easy hits. Give one distinct alternative that can survive primary failure, disclosing shared risk. Exclude mechanical opposites and nested outcomes or explain why none qualifies.

With sparse data use a compatible earlier prior with n, then a verified board labeled market proxy. Assume parity only under defensible symmetry. Preserve a supported qualitative lean when numbers lack a basis. Unresolved identity is an input failure. Preserve any existing verified prognosis and count missing shadow coverage.

**Reader output.** Name event, cutoff, primary and terms, alternative or rejection, rounded estimate and basis, confidence and calibration sample, risk and refunds, decisive evidence, reversal trigger, price/value status and dated links. High requires local reliability, fresh inputs, narrow uncertainty and stable choice. Medium needs local checks with bounded gaps. Untested, transferred or conflicting estimates are low even for a favorite. Keep raw values for scoring. Specialist percentage caps are unvalidated.

## 6. Specialist routes for 22 listed sports

**Observed scope, proposed rules.** Following b01’s source flag, b14 rechecked the [site](https://imdpicks.com/) and [client](https://imdpicks.com/assets/index-C1XQfuzv.js) by Dec 25 17:20:01. Seven advertised sports are a subset of 12 ESPN routes, seven worker routes, two calendars and manual racing. The [worker schedule](https://imd-picks-settlement.shytoshisotama.workers.dev/schedule) at 17:15:22 returned 44 records across four sports. Seven statuses were partial amid rate limits. Only six volleyball and two snooker records carried OK labels. Browser routes are separate. Empty feeds are inconclusive. Spreads, totals and props need manual grading per client.

Use the full e02-sport-rules merges below where b11-matrix was truncated. Test the leading mechanism within league, rules era and market. † marks a source-check flag. b14 confirmed only narrow claims.

### Team and court sports · [b05-merge-01](https://api.imd.fun/artifacts/8e52ba41248433e1861b178542dededa371061485463e84acf634feaf65cf353)

|Sport and scope|Evidence to weight and market decision|
|---|---|
|Association football †|Build a regulation score grid from opponent-adjusted chance creation and suppression, set pieces, press vs buildup and confirmed XI. Use 1X2, draw protection when draw mass matters, team totals for asymmetric attack and both-teams-to-score only with two credible attacks. Shots require starter minutes. Separate [90 minutes plus stoppage](https://www.theifab.com/laws/latest/the-duration-of-the-match/) from advancement.|
|Basketball · NBA, selected NCAA men and women|Reallocate missing usage and minutes before estimating per-100 efficiency, pace, rim/three mix and rebounds. NBA [48 clock minutes](https://official.nba.com/rule-no-5-scoring-and-timing/) × [five players](https://official.nba.com/rule-no-3-players-substitutes-and-coaches/) gives 240 player-minutes per team. Each overtime adds 25. Stress bench clearance for spreads, late fouls for totals and role for props. Fit college divisions separately for clock, depth and neutral sites.|
|American football † · NFL, selected NCAA|QB mobility and line vs pressure change drive efficiency. Model rest, wind on exposed kicks and passes, pace and score-dependent runs. Compare key spread margins to winner, totals to expected drives, receptions to routes. Verify college opt-outs and distinct overtime rules.|
|Ice hockey · NHL|Combine confirmed goalie and five-on-five chances per hour with skater roles, special teams and rest. Simulate late pulls before puck lines or totals. Use shots only with ice-time evidence. Separate 60-minute draw, regular OT/shootout and playoff OT. KHL appears in the menu only.|
|Baseball · MLB|Model starter pitch mix vs handed order, opener/bulk plan, leash and bullpen rest. Use first five innings if relief uncertainty dominates, full game for depth, run line for supported tails. Adjust totals for park, roof and wind. Check strikeout volume, listed pitchers and extra innings.|
|Tennis · ATP and WTA|Estimate surface hold and return against comparable opponents, fatigue including doubles, fitness and tiebreak format. Derive sets and game totals jointly. Prefer winner when duration is fragile. Aces need serve volume. Split tours, singles/pairs, retirement and walkover rules.|

Soccer needs league-specific checks. Shrink promoted teams’ ratings in the Premier League. Test EFL Championship congestion, Scottish Premiership splits and Belgian Pro League stages. Examine favorite team totals in the Primeira Liga, low-block creation in LaLiga, transition defense in Bundesliga, draw sensitivity in Serie A and rotation in Ligue 1 **only when matchup data support them**. For MLS check travel, altitude, turf and playoffs. Align domestic strength across Champions League entrants, check Europa League rotation and aggregate scores, and model World Cup group permutations, neutral sites and knockout rules separately.

### Bouts, fields and outdoor contests · [b05-merge-02](https://api.imd.fun/artifacts/250620c8babd8fee85b529205dedb1e793ebdb9f590ccfe11efbe689b74575d6)

|Sport and scope|Evidence to weight and market decision|
|---|---|
|MMA · UFC|Match entries and control to defensive wrestling and submission exposure. Adjust strikes by opponent, division, camp and rounds reached. Compare win with finish hazards and distance only after weigh-in, replacement, scheduled rounds and no-contest rules.|
|Boxing · one partial listing|Class and sustained rounds at contract weight precede power vs durability and jab vs inside access. Compare outright with distance or method. Verify draw, technical decisions, commission, scales and bout time separately from broadcast.|
|Cricket † · BBL and IPL|Rebuild batting order and phase bowling from XI, designated or impact roles, venue boundaries and pitch. Use toss only when known. Model shortened overs, dew and official rain result. Compare winner to innings runs and batter milestones by expected balls. Separate ties and Super Overs.|
|Rugby union † · seasonal Six Nations|Start with XV, front-row cover and bench. Test scrum, lineout, territory, cards and kicker range in wind. Compare [regulation](https://passport.world.rugby/laws-of-the-game/laws-by-number/5-time/) three-way with handicap, tries and totals. Distinguish bonus incentives from extra time.|
|Golf † · PGA, LPGA, DP World, Champions, Korn Ferry|Model strokes relative to this field by distance, approach and green demands. Simulate tee-wave weather, cut, withdrawals and ties jointly. Compare placement and matchup to outright. Use partner data for scramble formats.|
|Motorsports † · formula-1|Final grid after penalties plus recent pace, compound degradation, pit loss, retirement and wet crossover. Prefer points research first. Compare podium, head-to-head and winner under classification rules. Validate motorcycle-racing on rider/bike and tyre pace, stock-car-racing on pack and caution risk separately.|

### Indoor and digital competition · [b05-merge-03](https://api.imd.fun/artifacts/930f474c6de6dcca9f5e6add1f9a2958af403d2a702943c9b640f8a2a56e928f)

|Sport and scope|Evidence to weight and market decision|
|---|---|
|Darts † · PDC/WDF, two round-day records|First-nine scoring and doubles by stage/floor, throw order and set vs leg format. Prefer winner over margins when the opener is unknown. Project legs and per-leg rates before 180s.|
|Snooker · World Snooker Tour/Q Tour|Estimate opponent-adjusted frame conversion, safety and break rate. Simulate race length, sessions, group carry-over and fatigue. Compare frame spread and total to winner. Centuries need enough expected frames.|
|Handball · EHF European League/HBL, partial list empty|Weight shot zones vs keeper, pace, suspensions and bench depth. Separate regulation draw from qualification. Stress seven-on-six empty nets for spreads, seven-metre duties for scorer props.|
|Volleyball † · NCAA women plus observed pro listings|Start with setter/libero and serve-receive by rotation. Match attack efficiency to opposing blocks. Compare win to set handicap, model deuce and set count for point totals. Separate PlusLiga, German Bundesliga, French Ligue A, Korean leagues, CEV and Russian Super League.|
|Esports · inactive automatic route|Confirm patch, roster, substitutions, LAN/travel and series format. CS2 and Valorant need map veto and side economy, League of Legends and Dota 2 need draft and side. Match before map spread when veto is open. Check forfeits and restarts.|
|Table tennis † · partial list empty|For team ties simulate rubber order and doubles. For singles weight serve/receive vs grip, pips and workload. Check [game scoring](https://www.usatt.org/officials/basic-rules-of-table-tennis) and win-by-two before point totals. Avoid margins without lineups.|

Other esports menu labels have no confirmed automatic route. Separate cs2-duels, dota-2-duels and csgo-wingman from full squads. Test draft/patch for arena-of-valor, king-of-glory, mobile-legends and wild-rift. Check map/mode and roles for call-of-duty, rainbow-six, crossfire, halo and overwatch. Use faction/map interaction for starcraft-2, warcraft-3 and age-of-empires. For apex-legends require lobby and placement scoring, for rocket-league series length and overtime. Verify the specific title before transferring any rates.

### Selected calendars and manual racing · [b05-merge-04](https://api.imd.fun/artifacts/a89ac9765be6b06b56b373850617d540c8ac7b2c8538bc8274f88358b4dd103b)

|Sport and scope|Evidence to weight and market decision|
|---|---|
|Badminton † · BWF World Tour, partial list empty|Exact discipline and pair continuity, front-court pressure, rally load and drift. Compare winner with game margin or points only after verifying event scoring and extension cap. A [transition notice](https://www.badminton.org.au/newsevents/bwf-15-point-scoring-system-adopted-by-badminton-australia/) cannot establish every 2027 format.|
|Floorball · Finnish F-liiga [men](https://imdpicks.com/api/fixtures/20371) and [women](https://imdpicks.com/api/fixtures/20372), four records per partial list|Separate divisions. Shrink goal difference for repeated opponents and blowouts. Stress goalie, lines, power plays and pulls. Compare outright including OT/shots to first-period totals if late tactics dominate.|
|Water polo · Italian [A2 North](https://imdpicks.com/api/fixtures/190921), empty snapshot|Model possessions, keeper, centre defense, exclusions and man-up conversion. Compare regulation to total only with pool and clock confirmed. Scorer needs penalty duties.|
|Horse racing · manual|Rebuild the active field after scratches. Compare class, going, trip, weight, pace contention and jumping or stall draw where applicable. Compare win, place and matchup. Price each-way legs separately with deductions, place terms and dead heats.|

## 7. The other 36 public identifiers

**b14-matrix, beyond_matrix.** Named-event research only. No automatic feed, verified league inventory, specialist validation or forecast sample established. These proposals need official entries, rules, dated results and a separate chronological control. Start at low confidence.

|Identifier|What to test first and when to change target|
|---|---|
|alpine-skiing|Match discipline, course and start-order snow. Prefer paired finish to win when course risk dominates. Check non-finishes.|
|athletics|Use discipline-specific marks, wind and heat recovery. Test qualification separately from final place.|
|aussie-rules|Adjust inside-50 conversion for opponent pressure and ground shape. Compare margin with total in wind.|
|bandy|Model ice conditions, keeper and corner conversion. Separate regulation win from goals in adverse weather.|
|beach-soccer|Use sand-specific shot rates and keeper attacks. Check period and extra-time terms before totals.|
|beach-volleyball|Pair side-out under wind and targeted receiver load. Prefer match to point margin when conditions change.|
|biathlon|Combine ski pace and shooting under range wind. Simulate penalties and pursuit gaps before podium.|
|bowls|Check singles or team, surface speed and ends. Prefer winner to shot margin without end-level records.|
|cross-country|Match ski technique, course, mass vs interval start and waxing conditions. Compare matchup to place.|
|cycling|Separate stage from overall. Test gradient, team duties, crosswinds and sprint field before rider matchups.|
|field-hockey|Compare circle entries and penalty corners vs keeper. Separate regulation draw from shootout advancement.|
|futsal|Use rotation, accumulated fouls and flying keeper. Stress late goals before a total or spread.|
|gaelic-football|Version scoring rules. Model shot locations and kick-out retention before points margin.|
|gaelic-hurling|Weight puck-out contests and free-taking in wind. Compare win to total after confirming taker.|
|kabaddi|Estimate raid success vs tackle unit and all-out cycles. Require starting raider for points props.|
|lacrosse|Separate box and field, faceoffs and keeper saves. Compare possessions-based total with winner.|
|netball|Model centre-pass conversion, turnovers and shooter pairing. Check competition scoring zones before spread.|
|rugby-sevens|Use same-day minutes, recovery and restart control. Simulate pool incentives separately from knockout win.|
|ski-jumping|Weight hill-specific performance, wind, gate and qualification order. Prefer paired place if full field uncertain.|
|squash|Use rally load and court conditions by round. Compare match to games only after scoring format check.|
|wrestling|Separate style and weight. Test takedown and exposure differential. Require fall rules for margin.|
|greyhound-racing|Use trap, break and first-bend crowding. Rebuild win/place after reserves.|
|harness-racing|Match gait, draw, start type and break risk. Compare paired finish to outright with disqualification terms.|
|chess|Condition rating on time control, color and draw rates. Model classical result separately from tiebreak winner.|
|padel|Rate exact pair, court speed and lob defense. Prefer match over games if pairing is new.|
|pickleball|Separate singles and doubles. Use serve rotation and scoring system before point handicap.|
|kickboxing|Check permitted techniques, round length and knockdown rules. Test decision path against stoppage.|
|muay-thai|Check clinch and scoring rules, pace and weight. Avoid method if judging format changes.|
|judo|Model grip matchup, penalties and golden score. Compare advancement with outright bout result under event rules.|
|swimming|Match stroke, distance, pool length, turns and heat recovery. Check relay order before placement.|
|curling|Estimate hammer conversion, steals and ice speed. Stress blank and conceded ends before totals.|
|speed-skating|Separate short/long track. Use draw, splits, pack and disqualification risk for heat vs final.|
|sports-esports|Verify human handles and game build. Test mode-specific outcomes for fifa, nba2k, ecricket, enhl and madden. Exclude physical team injuries.|
|simulated-sports|Separate fifa-bots, nba2k-bots, simulated-reality, soccer-srl, tennis-srl and cricket-srl by generator/version. Test drift against earlier frequencies. Require auditable independent results before assigning an edge.|
|specials|Define the exact question, deadline and authoritative resolution. Compare documented base rates only on matching definitions.|
|other-sports|Resolve the discipline, scoring unit, opponents and result authority first. Use that competition’s core endpoint until a specialist can justify derivatives.|

## 8. Worked decisions at the research cutoff

**Illustrations only.** All examples have **low, uncalibrated confidence**, no verified executable price, movement, value or stake tolerance. None was graded here. Data times are Dec 25, 2026 UTC unless specified. December events are in 2026, January in 2027. Win/loss ranges are conditional judgments or scenarios on valid results. Voids unknown. Each row cites the corresponding §6 module’s case and source list plus any inline links. † retains the source warning. No hindsight revisions.

### Three decisions that turn on different evidence

**Miami Heat at Boston Celtics · Dec 25 19:30 · as of 16:19:47.** [NBA fixture](https://www.nba.com/game/mia-vs-bos-0022600011), [availability report](https://official.nba.com/nba-injury-report-2026-27-season/) and [Boston workload](https://www.nba.com/game/por-vs-bos-0022600426/box-score). **Boston including overtime, 55–65%, loss 35–45%.** Season records imply about 58% by relative win odds. The historical home price band suggested 64%, so this is partly market-informed. Miami travels, but Boston played overtime. Williams was already inactive, so subtracting his minutes again would overstate the change. Wiggins’ availability leaves workload uncertain. No supported alternative. Covering −6.5 requires separation despite fatigue. Pace and roles are too uncertain for totals and props. Price stale.

**Hull vs Liverpool † · Dec 26 17:30 · as of 16:18:08.** [League schedule](https://www.premierleague.com/en/news/4675097), [league results and xG](https://www.football-data.co.uk/mmz4281/2627/E0.csv), [opposition preview](https://www.liverpoolfc.com/news/the-opposition-lowdown-hull-city). **Hull +1 Asian, regulation, full win 50–55%, push 21–23%, loss 23–27%.** Independent Poisson means for Hull/Liverpool using season, venue and opponent-adjusted chances through Dec 21 were 1.18/1.67, 1.37/1.68 and 1.12/1.67. Recomputing the first grid gives approximately 51% for Hull win or draw, 23% one-goal defeat and 26% heavier defeat. Use one grid at a time. **Alternative, both to score, yes, 55–61%.** It can win on a 1–3 loss but needs Hull finishing. The refund makes +1 less exposed despite a lower full-win chance. Check the XI and reported McBurnie absence. Pressure, finishing regression and market disagreement could overturn this lean. The dated board is insufficient for a value claim.

**Sydney Sixers vs Brisbane Heat † · SCG, Dec 26 07:05 · as of 17:15:35.** [b15-cricket](https://api.imd.fun/artifacts/0ed30fda476975b6ed9ebf4317949345687248c8daa48e05503962e95db50b81) cites the [BBL 16 schedule](https://www.cricket.com.au/matches/series/CA%3A4691/kfc-bbl-16) and [preview](https://www.cricket.com.au/news/4627870/sydney-sixers-v-brisbane-heat-big-bash-league-bbl16-match-preview-venue-team-news-how-to-watch-broadcast-get-tickets). This input itself was source-flagged. Treat its facts as tentative. CA:40730 replaces the stale Sixers–Stars case from 2025.

**Sixers 54%, loss 46% given an official winner**, including a rain-adjusted or Super Over decision. Unresolved tie and no-result mass unknown. The case starts even, adds 4 pp for the latest meeting, 2 for older meetings, 1 for venue and 1 for possible role losses, then removes 4 for opponent-adjusted recent form. Two nonshared matches each are thin evidence. Removing head-to-head effects gives 48%, reversing the pick. Early Heat pace against the top order and shortened overs are key risks. Recheck XI and designated roles at the bat flip. No automatic toss adjustment. The best conditional alternative, Philippe 20+ runs, requires a top-three role and full innings opportunity. The 8/15 historical proxy mixes roles and overs, so withhold that prop pending confirmation.

### Other pre-event examples

|Event and data time|Primary · win / loss|Why this market, alternative and failure mode|
|---|---|---|
|[Kempton King George](https://www.sportinglife.com/racing/racecards/2026-12-26/kempton/racecard/951356/ladbrokes-king-george-vi-chase-grade-1-gbb-race) Dec 26 14:30 · 16:31:46|Kitzbuhel win 27–29% / 71–73% excluding ties|**Market proxy only**, three separately normalized books. Stamina and course record support the leader. The racecard prefers Lulamba, the alternative if Jagwar forces the pace. Trip, jumping and going reports are risks.|
|[Tampa at Florida](https://api-web.nhle.com/v1/standings/2026-12-25) Dec 26 23:00 · 16:17:34|Panthers incl OT/shootout 50–60% / 40–50%|Home 10/15 and Tampa road 9/18. Adding ten wins and ten losses per split and averaging home wins with road losses gives 54%. No margin or regulation alternative without goalie, power-play and tie estimates.|
|[FUT vs Eternal Fire](https://www.vlr.gg/802310/fut-esports-vs-eternal-fire-tesfed-turkish-cup-2026-main-event-gf) Dec 27 11:00 · 16:32:16|FUT Valorant series 60–65% / 35–40%|Market-led, supported by a 2–1 win but Bind went 16–14. No map margin or total without veto and final five. Patch or substitution can change the matchup.|
|[Classic vs TPS](https://fliiga.com/ottelut/miehet/classic-tps-27-12-2026/) Dec 27 15:00 · 16:29:38|Classic incl OT/shots 65–80% / 20–35%|Goal differential +100 in 12 vs −31 in 16. Pooled favorite proxy (39/50 before smoothing). Individual uncertainty unknown. Layoff and goalie risk. Regulation win is nested. No alternative. Venue unconfirmed.|
|[Chargers at Miami](https://www.nfl.com/games/chargers-at-dolphins-2026-reg-16) † Dec 27 18:00 · 16:18:36|Miami +4.5 incl OT 50–60% / 40–50%|Adjusted margins −7.4 vs −8.9 suggest a smaller gap. Chargers’ extra rest and Miami line uncertainty matter. Recorded analogous lines went only 12–15–1 in the later sample. No outright, weather total or role prop supported.|
|Littler vs Williams † Dec 27, exact start unknown · 16:34:06|Littler 75–80% / 20–25%|External projection near 77%, stronger scoring case than a sweep. Williams’ doubles threaten it. Most 180s is conditional on leg volume and tie rules, withheld.|
|[Ioka vs Gaballo](https://jbc.or.jp/match/) Dec 31, bell unknown · 16:25:42|Ioka three-way 50–60% / 40–50%, draw loses|Long-bout experience vs short wins. A stoppage also wins. Alternative, goes the distance, could survive a Gaballo decision but loses on power or early technical ruling. Scales and judges unknown.|
|[Prizmic vs Shevchenko](https://www.unitedcup.com/en/scores/schedule?day=1) Jan 1 02:00 · 16:24:51|Prizmic completed match 55–60% / 40–45%|Hard-court return games 27.3% vs 21.7% with small, uneven fields. Nomination, fitness and breakers uncertain. Taking a set overlaps the primary. No separate duration case.|
|[Snooker Group 2](https://championshipleaguesnooker.co.uk/invitational/2027-championship-league-snooker-invitational/group-2/) Jan 2–3, order unknown · 16:29|Vafaei top four 60–70% / 30–40%|Four of seven qualify, Group 1 wins 4/6 support a small increase. New entrants and short races threaten it. Winning the group requires two further wins and is nested.|
|[Dortmund vs Saarbrücken](https://www.ttbl.de/bundesliga/gameschedule/2026-2027/11/all) † Jan 3 10:00 · 16:36|Saarbrücken team tie 55–60% / 40–45%|Records 7–4 vs 6–5 imply 48/83 after add-one smoothing and relative win odds. No margin alternative without order, doubles and opponent adjustment.|

### Archived demonstrations only

Reconstructed after the events and excluded from tests. No distinct alternative passed. Date-only cutoffs indicate missing clocks.

|Event · reconstructed cutoff|Original lean · win / loss|Limit on interpretation|
|---|---|---|
|World Series G5 Brewers at Rays · Oct 28 23:37|Milwaukee incl extras 50–55% / 45–50%|Neutral season records favor Milwaukee. Heavy relief use and uncertain starter duration undermine margins and first-five totals. The linked feed query is later than cutoff.|
|UFC 335 Oliveira–Lopes · Dec 12 21:59|Oliveira decisive 55–60% / 40–45%|Stale market anchor. Wrestling or submission can win at different durations. Counter power and scrambles undermine timing.|
|France–Ireland † · Feb 3|France regulation 55–60% / 40–45%|Home XV lean. Exclude Feb 4 front-row news. Draw and kicking risk, no preserved line.|
|PNC scramble † · Dec 18 00:00|Team Langer top ten incl ties 50–60% / 40–50% outside|Course history vs unknown partner form over 36 holes. No matchup basis. Cash loss unknown.|
|Abu Dhabi GP † · Dec 4|Verstappen win 34–40% / 60–66%|Recent wins support direction. Unconfirmed grid and incidents undermine podium or matchup inference.|
|Stuttgart–Balingen · Dec 21|Stuttgart 60 min 55–65% / 35–45%|Better table position, but narrow opponent losses and keeper uncertainty weaken margin. Draw loses.|
|Pitt–Louisville † · Dec 19 23:59|Pitt win 60–65% / 35–40%|Hitting and prior sweep vs neutral site and changing rotation. No reliable set margin.|
|Hangzhou mixed doubles † · Dec 13 01:10|Feng/Huang over Gicquel/Delrue 55–60% / 40–45%|Four straight-game wins vs strong French semifinal. Conflicting stage labels, no sweep estimate. Listing order carries no weight.|
|Monza–Piacenza · Dec 13 17:58|Piacenza regulation 45–60% / 40–55%|Man-down defense vs Monza home return. Thin data, keeper and draw risk. No scorer line. Federation recheck failed.|

## 9. A small learning loop with a stop switch

**Proposals only.** Any integration, including shadow operation, requires separate approval. No change to site, customer reports, payments, pricing, models or schedules. No paid jobs, bets or deployments.

### First, make the record trustworthy

1. **Offline replay.** Data lead reconciles a redacted registry, ordered slots including failures, version boundaries, source rights, publication receipts, actual starts, official corrections and price clocks. These, full closing boards, live costs and latency are missing. Test reversed sides, stale odds, whole/quarter lines, changed venue, scratches, overtime, ties, retries and duplicate requests. Preserve rejected records with reasons.
2. **Capture without waiting.** Mirror an authorized event log into a bounded queue without waiting for acknowledgment. Append every revision with fixture and contract keys, raw evidence and hashes, all candidate probabilities, omissions, choice, explanations, code/model/prompt versions and trusted seal. Require usable inputs ≤ cutoff ≤ creation ≤ seal ≤ D before verified actual start, with publication by D. Score the first issued forecast per occurrence at the registered horizon, breaking ties by receipt sequence. Keep updates in a separate study. Late or missing receipts count against coverage.
3. **Limit expense.** Share one evidence fetch per source and revision. Use age from original observation, initially 60 seconds for prices, five minutes for availability, 30 minutes for weather and one day or next game for ratings. Tighten by sport and invalidate on material changes. Background reads time out at two seconds with at most two retries respecting rate limits and deadline. Shed optional work at 80% queue capacity. Failure leaves Swarm untouched.
4. **Settle and reconcile.** Match official final, period, score and stat authority. Record book grading separately. Recheck pending results after six and 24 hours, then escalate unresolved grades. Append corrections with source, UTC, reviewer, old/new hash and reason. Keep original and restated scores. Deduplicate by stage, occurrence, revision and processor version. Quarantine changed payloads on the same key. Replay from the affected checkpoint.
5. **Review wins too.** Inspect evidence blind to outcome, then adjudicate. Audit all exceptions and a seeded sample of both wins and losses. Tag identity/time, settlement, stale source, unmodeled role, matchup, pace, calibration, shared evidence, selection, variance or unknown. Log evidence, severity and proposed fix. A loss alone diagnoses nothing.

### Then test one change

**First proposed shadow trial.** Enroll every NBA game at a fixed pre-tip lead. Predict the home win including overtime. Compare frozen Swarm with the same inputs plus a single minutes redistribution rule. On confirmed absences allocate vacated minutes by earlier substitute shares under a 240-minute budget, then recompute usage, possessions and scoring. Exclude absences already in the baseline from the adjustment. Retain unchanged cases, measure missing starters and separately report games where the prediction moved. Test NHL goalie confirmation in its own cohort. Both stay outside delivery.

Weekly, by sport × competition × market × period × horizon × version, investigate three like errors in each of two disjoint 50-event batches. Review missingness up 10 pp or Brier up .02 twice against the prior 300. For calibration require two disjoint batches of 100 with same-sign mean p−outcome beyond 5 pp and block intervals excluding zero. Inspect slope and bins. Try a binary logit offset or a multiclass temperature on earlier held-out predictions. Shrink toward compatible same-sport parent estimates. Skip local fits below 100 or 20 per class. Keep the original if transfer fails.

**Freeze the trial.** Register all fixtures, deadlines, candidate menus, exclusions, primary endpoints, code hashes, ties and comparisons. Use [rolling origins](https://otexts.com/fpp3/toolbox.html#sec-tscv), for example 24 months train, next three [calibrate](https://scikit-learn.org/stable/modules/calibration.html), next month evaluate. Tune within earlier folds only. Require labels final and usable strictly before each boundary minus a pre-set reporting lag. Keep related markets, reschedules and shared series targets together. Lock one fresh terminal period and analyze once after settlement. No backfilled news, later lineups, realized weather, closing features or test-driven changes.

**Measure separately.** Compare unchanged Swarm, one challenger, simple sport control and synchronous q on identical outcomes. Score each fixture once. Report eligible, sealed, decided, matched, priced and closed counts, missing reasons and fallback share. Test selection separately on identical menus. Report top-choice accuracy, binary mean (p−y)² or summed multiclass squared error, natural negative log of realized probability with a fixed floor, and reliability by decile with n, mean p, observed frequency and weighted absolute gap. Resample paired calendar blocks preserving cards, races and tournaments. Vary block length and seed. Hold if missing outcomes could reverse the conclusion.

For verified one-unit access only, ROI = 100 × net units after costs / nonvoid settled stakes including pushes. CLV = 100 × (entry decimal / final open pre-start decimal − 1), stake weighted, same book, line, side and terms. Report matched share, costs and block intervals. Never substitute a changed line or infer profit from CLV.

### Criteria for review, never automatic release

- **Integrity** — every identifiable event retains a primary and supported alternative or reason. Zero unsupported prices, future inputs, duplicate grades or unexplained material status omissions.
- **Operations** — compare 14 peak-inclusive days against disabled control. Require ≥99% timely seals, ≥98% graded within 24 hours of official availability, added p95 ≤10 ms and p99 ≤25 ms, zero attributable missed deliveries and mean extra cost ≤$0.005 per enrolled event. Costs remain unmeasured.
- **Forecasts** — start high-volume planning at 500 pairs over 20 weeks per segment. Simulate block variance and attrition for ≥90% power at a meaningful improvement. Sparse sports need a separate precision plan. Require Δ Brier ≤−.005 against Swarm with adjusted upper 95% bound below zero, upper log-loss deterioration ≤.01, calibration and accuracy degradation bounded by 1 pp, no coverage loss and stable results across windows. Apply [Holm correction](https://www.stat.ethz.ch/R-manual/R-devel/library/stats/html/p.adjust.html) across registered tests. Require upper Δ Brier <0 vs simple control and <+.003 vs matched q. Claim a market gain only below zero. Missing benchmarks prevent certification.
- **Recovery** — on integrity, delivery or budget breach disable the observer, restore the pinned version and checkpoint, replay idempotently and reconcile counts and hashes. Rehearse before expansion. Record actor, UTC, approvals, reason and rollback target in an append-only log. No tested change qualifies for release.

## Evidence register

Research snapshots dated Dec 25, 2026. [root-1-01](https://api.imd.fun/artifacts/a66b05a000c180382c75a9e1a07afb6234be3faf06550f62b6a7b38440088314) indexes b01-catalogue through the three b09 replications, including b04-event-framework, b04-validation-protocol and b04-learning-loop. [root-1-02](https://api.imd.fun/artifacts/943c96f64d8745f49c32d891aa46ef47ff4b8ce663f877560ac9177ed98f4c5d) indexes b10–15. Use underlying records for counts and the later audit for scope.

For reproduction see [e03-swarm-score/score](https://api.imd.fun/artifacts/facd2f95752824f080233993774639fadfc30df85987020b0c74e95ffd447279), [e04-swarm-cohort/pairs](https://api.imd.fun/artifacts/a2df84206f9fd0898869fe232c58f8203059d11085ff1ad624ec71266b9e13df) for the 21 job IDs, board prices and grade flags, [e04-swarm-test/pairs](https://api.imd.fun/artifacts/d82dbce24b4d018625be7e0db5ac7cb47e18a92c4602228eac5f7f5729c909cb) for the chronological fit and [e04-coverage-audit/matrix](https://api.imd.fun/artifacts/6d5bb13fa04227339452b16ec9b3eab62b5bcccceb6cc66c068d98bbecd46e3f) for the public registry and rule corrections. Future access is unverified.
