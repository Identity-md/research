# IMD PICKS | UFC Riyadh, December 5, 2026

Pre-event report prepared 2026-11-29T18:50:02Z. ESPN lists all four competitions at **15:00 UTC**. The shared timestamp identifies the scheduled card window. Individual walkouts depend on bout order and preceding fights. [ESPN scoreboard](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205) · [UFC card](https://www.ufc.com/event/ufc-fight-night-december-05-2026)

| Bout | Primary winner prediction, low confidence | Highest assessed probability | Best estimated value among quoted prices | Wager |
|---|---|---|---|---|
| Mehemmedeli Osmanli vs Pavel Andrusca | Pavel Andrusca moneyline · 59.0% | Pavel Andrusca · 59.0% | Pavel Andrusca · BetVictor · +3.2% | No pick |
| Matthieu Letho Duclos vs Modestino Rodrigues | Matthieu Letho Duclos moneyline · 54.0% | Under 1.5 · 58.0% | Over 1.5 · DraftKings · +9.2% | No pick |
| Abdul Hussein vs Hecher Sosa | Abdul Hussein moneyline · 61.0% | Over 2.5 · 64.0% | Over 2.5 · DraftKings · +8.1% | No pick |
| Mateusz Rębecki vs Elves Brener | Mateusz Rębecki moneyline · 56.0% | Mateusz Rębecki and Over 1.5 · 56.0% | Under 1.5 · DraftKings · +25.4% | No pick |

A combined success probability is unavailable because the model has no verified joint distribution for the four outcomes. Same-card schedule changes and common model errors can affect more than one selection.

## Model and calibration

The winner model starts at even odds and uses a zero-centered matchup rubric. Signed scores describe the favored side’s comparative UFC/opponent evidence, repeatable tactical routes, and downside evidence, in that order. A unit is a modest advantage and a score of two is a clearer advantage. A negative term discounts a credible opponent path or a demonstrated weakness. The model transforms 0.15 times the sum through a logistic function. The inputs are Andrusca (1, 2, −0.5), Duclos (1, 1, −1), Hussein (2, 2, −1), and Rębecki (1, 2, −1.5). Coefficients are judgmental. Prices and third-party picks are excluded from the probability formula. The rubric has no archived forecast record. In a narrow historical check, when both fighters had an earlier qualifying bout in the ESPN sample and their previous outcomes differed, the last-win fighter won 6 of 9 subsequent bouts. That direction check is too small and coarse to establish calibration for these four probabilities. [ESPN historical data](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20260101-20261128&limit=100)

The totals model pools the observed division frequency with selected fighter timing comparables. It weights the division frequency as 12 observations and each fighter comparable as one, then applies a small documented matchup adjustment. The supplied bout thresholds match DraftKings’ elapsed-time rule. For the historical screen, I kept ESPN UFC cards with a three-round regulation field, an official final status, one marked winner, and a usable final clock. I excluded Contender Series cards from the division baseline and kept Rodrigues’ Holmes result only as a fighter comparable. This screen omits bouts with incomplete or inconsistent fields. [ESPN historical data](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20260101-20261128&limit=100) · [DraftKings MMA settlement](https://sportsbook.draftkings.com/help/sport-rules/mma)

| Division and total | Jan–Aug over count / sample | Smoothed training forecast | Sep–Nov over count / sample | Holdout Brier score |
|---|---:|---:|---:|---:|
| Bantamweight 2.5 | 23/36 | 63.2% | 6/13 | 0.277 |
| Middleweight 1.5 | 24/42 | 56.8% | 9/17 | 0.251 |
| Lightweight 1.5 | 22/43 | 51.1% | 8/17 | 0.251 |

Training forecasts use (over count + 1) / (sample + 2). The holdout scores the division baseline against subsequent results using mean squared probability error. An even 50% forecast scores 0.250, so this holdout offers little evidence of a stable baseline edge. The final totals pool both completed periods. The fighter adjustments have no out-of-sample calibration. The analogs are Wood–Andrusca for bout 1, Dias–Duclos and Holmes–Rodrigues for bout 2, Gibson–Hussein and Lacerda–Sosa for bout 3, and Duncan, Klein, Dawson and Prepolec for Rębecki plus Ribovics and Harrell for Brener for bout 4. Sensitivity ranges reflect matchup, sample and preparation uncertainty. They are judgmental and have no nominal coverage level. [ESPN historical data](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20260101-20261128&limit=100)

Primary predictions select the likelier fighter in each bout. The highest assessed probability can instead be a total. Estimated value uses the quoted price and equals probability × decimal odds − 1. Implied probability equals 1 / decimal odds. Probabilities are conditional on the market settling to a win or loss. DraftKings counts a draw as a push on the two-way winner and applies its no-contest and substitution rules. For the totals, exactly 7:30 or 12:30 is over at the applicable line. The JSON carries one coherent DraftKings pair per market for same-book comparisons. BetVictor moneylines shown in this report are secondary observations from the individual bout pages. [DraftKings market rules](https://sportsbook.draftkings.com/help/general-betting-rules/market-rules?intendedSiteExp=US-MA-SA) · [DraftKings MMA settlement](https://sportsbook.draftkings.com/help/sport-rules/mma)

## Scope and participation

A single assistant completed the UFC specialist, two fighter advocacy, statistical modeling, critical review and consensus passes for each bout. Separate agents were unavailable. The final consensus paragraphs record the disagreements between those passes.

The sources exposed complete sportsbook pairs for moneyline and one round total per bout. Reliable sportsbook quotes for exact round, KO/TKO, submission, decision, and goes-the-distance were unavailable in the checked displays, so those markets have no priced forecast. In particular, a 2.5-round over can cash on a late stoppage. The reports use an event-wide capture of public sources, with quote feed timestamps listed separately from access times. Prices are snapshots and availability can vary by jurisdiction.

The review used official fight accounts, scorecards, profiles and timing data. It did not score complete fight film or reconstruct regional opponent ratings. Current injuries, medical clearance, weight cuts, coaching changes, individual motivation, travel dates and acclimatization remain unverified. Rest figures measure time since the last documented appearance. They do not measure recovery or training load. The venue is listed in Riyadh, and weather was not modeled as a direct factor for arena bouts. No event results, weigh-ins or reporting after the research cutoff are included. [UFC card](https://www.ufc.com/event/ufc-fight-night-december-05-2026)

## 1. Mehemmedeli Osmanli vs Pavel Andrusca

**Primary prediction — Pavel Andrusca moneyline, 59.0%, low confidence.** Andrusca recovered from a knockdown and closed strongly against Nathaniel Wood. That is the best evidence here of winning minutes against established UFC opposition. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S9](https://jp.ufc.com/athlete/pavel-andrusca) · [S10](https://www.ufc.com/athlete/mahammadali-osmanli) · [S11](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-results)

**Verified record.** Andrusca beat Wood by unanimous decision in September on five days’ notice at featherweight, recovering from a second-round knockdown and controlling much of round three. UFC lists six knockouts and one submission in his nine wins. Osmanli submitted both of his documented TUF tournament opponents before losing the final to Ilimbek Akylbek by disqualification at 2:19 of round one. The official result takes precedence over the result badge on Osmanli’s profile, and conflicting published professional totals make his career win fraction unsuitable as an input. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S9](https://jp.ufc.com/athlete/pavel-andrusca) · [S10](https://www.ufc.com/athlete/mahammadali-osmanli) · [S11](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-results)

**The case for Mehemmedeli Osmanli.** Osmanli can use his roughly five-inch listed reach advantage to make entries costly and threaten front chokes or take the back if Andrusca shoots with poor posture. His varied submissions give him a path that does not require winning extended striking exchanges.

**The case for Pavel Andrusca.** Andrusca can mix the threat of power with selective takedowns, favoring clean top position over extended scrambles. His third round against Wood supports late pace and tactical adjustment. The knockdown he absorbed leaves a clear opening for a rangier striker.

**Critical review.** Wood tested resilience and output, but one fight at 145 lb gives little information about the return to 135 or about positional safety against a submission specialist. The Akylbek foul is evidence about one decision under pressure, with little value for estimating Osmanli’s normal durability or conditioning.

**Schedule and camp.** Osmanli and Andrusca have 70 and 91 days since those appearances. UFC lists Baku and Chisinau as their fighting bases and Zabit Samedov Fight Club and Barbarosa School on their profiles. The weight-class change matters more than any unverified travel or camp advantage. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S9](https://jp.ufc.com/athlete/pavel-andrusca) · [S10](https://www.ufc.com/athlete/mahammadali-osmanli) · [S11](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-results)

**Duration.** Wood–Andrusca reached 15:00. The Akylbek DQ is excluded from the timing analogs because its clock reflects a foul. Both finish profiles and Osmanli’s submission threat reduce the pooled estimate for reaching 12:30. The model uses a division frequency of 29/49 and a timing sample of 1/1. This gives 62.3% before a -7-percentage-point matchup adjustment. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S9](https://jp.ufc.com/athlete/pavel-andrusca) · [S10](https://www.ufc.com/athlete/mahammadali-osmanli) · [S11](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-results)

**Probabilities and value.** DraftKings reference snapshot 2026-11-28T19:45:00Z. BetVictor bout-page access 2026-11-29T18:46:00Z. [S7](https://linesmart.app/ufc/fights/pavel-andrusca-vs-mehemmedeli-osmanli-2026-12-05/) · [S12](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/events/2843185635)

| Market | Outcome | Estimate (sensitivity range) | Decimal price | Implied | EV |
|---|---|---:|---:|---:|---:|
| Two-way fight winner | Mehemmedeli Osmanli | 41.0% (25.0%–57.0%) | DraftKings 2.2000 | 45.5% | -9.8% |
| Two-way fight winner | Pavel Andrusca | 59.0% (43.0%–75.0%) | DraftKings 1.7042 | 58.7% | +0.5% |
| Total rounds 2.5 | Over 2.5 | 55.0% (36.0%–74.0%) | DraftKings 1.6250 | 61.5% | -10.6% |
| Total rounds 2.5 | Under 2.5 | 45.0% (26.0%–64.0%) | DraftKings 2.2400 | 44.6% | +0.8% |
| Two-way fight winner | Mehemmedeli Osmanli | 41.0% (25.0%–57.0%) | BetVictor 2.1000 | 47.6% | -13.9% |
| Two-way fight winner | Pavel Andrusca | 59.0% (43.0%–75.0%) | BetVictor 1.7500 | 57.1% | +3.2% |

**Final consensus and verdict.** The specialist pass favors Andrusca’s proven adjustment. Osmanli’s advocacy pass raises a plausible submission upset and the critical review disputes the transfer from featherweight. The estimate retains Andrusca as the likelier winner with a range that crosses 50%. The highest estimate across assessed markets is 59.0% for Pavel Andrusca. The best estimated value is Pavel Andrusca at BetVictor (+3.2% EV). Within the DraftKings snapshot, the highest EV is Under 2.5 (+0.8%). Both markets are **no-pick**. The plausible downside crosses break-even even for the highest-EV outcome.

**Correlation.** An Andrusca control decision supports over 2.5. An Osmanli submission can pair with the under, while either fighter can also finish early.

## 2. Matthieu Letho Duclos vs Modestino Rodrigues

**Primary prediction — Matthieu Letho Duclos moneyline, 54.0%, low confidence.** Duclos has a small moneyline edge because his counter left hook against Dias is directly relevant against Rodrigues’ early forward pressure. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S14](https://www.ufc.com/athlete/matthieu-letho-duclos) · [S15](https://www.ufc.com/athlete/modestino-rodrigues) · [S16](https://www.ufc.com/news/dana-whites-contender-series-season-10-week-4-results)

**Verified record.** Duclos stopped Luis Felipe Dias at 4:35 of round one in his UFC debut, his fifth consecutive win and fourth consecutive finish. The UFC recap describes a competitive opening before the counter landed. Rodrigues stopped returning Contender Series opponent Brandon Holmes in 15 seconds on September 1, his fifth straight knockout victory. UFC lists nine knockout wins for Duclos and nearly identical reaches for the two fighters. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S14](https://www.ufc.com/athlete/matthieu-letho-duclos) · [S15](https://www.ufc.com/athlete/modestino-rodrigues) · [S16](https://www.ufc.com/news/dana-whites-contender-series-season-10-week-4-results)

**The case for Matthieu Letho Duclos.** Duclos can give ground without staying on the fence and counter as Rodrigues closes distance. The Dias fight demonstrates that timing against a UFC opponent, with exchanges beforehand that also exposed Duclos to clean returns.

**The case for Modestino Rodrigues.** Rodrigues can deny the counter setup by feinting before entry and breaking off exchanges. His early power and comparable length give him a clear knockout path. His Contender Series appearance provides almost no evidence about how he adjusts if the first attack fails.

**Critical review.** Two highlight finishes reveal more about offensive opportunity than defensive reliability. The 15-second Holmes result cannot measure sustained pace or durability. Duclos’s UFC win provides a small competition-level edge, and the limited takedown footage leaves open a wrestling or clinch game from either side.

**Schedule and camp.** Duclos and Rodrigues are 91 and 95 days removed from their September results. UFC lists Arras and Fonte Boa, Amazonas, as their bases. The travel asymmetry could matter if acclimatization differs. Camp arrival and recovery are unverified, so the model applies no travel adjustment. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S14](https://www.ufc.com/athlete/matthieu-letho-duclos) · [S15](https://www.ufc.com/athlete/modestino-rodrigues) · [S16](https://www.ufc.com/news/dana-whites-contender-series-season-10-week-4-results)

**Duration.** Both selected bouts ended before 7:30. The division baseline tempers those observations, with a further small downward adjustment for a likely early striking contest. An early feeling-out period or mutual respect for power can still take the bout over. The model uses a division frequency of 33/59 and a timing sample of 0/2. This gives 47.9% before a -6-percentage-point matchup adjustment. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S8](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse) · [S14](https://www.ufc.com/athlete/matthieu-letho-duclos) · [S15](https://www.ufc.com/athlete/modestino-rodrigues) · [S16](https://www.ufc.com/news/dana-whites-contender-series-season-10-week-4-results)

**Probabilities and value.** DraftKings reference snapshot 2026-11-29T00:15:00Z. BetVictor bout-page access 2026-11-29T18:46:00Z. [S13](https://linesmart.app/ufc/fights/modestino-rodrigues-vs-matthieu-letho-duclos-2026-12-05/) · [S17](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/events/2843185636)

| Market | Outcome | Estimate (sensitivity range) | Decimal price | Implied | EV |
|---|---|---:|---:|---:|---:|
| Two-way fight winner | Matthieu Letho Duclos | 54.0% (37.0%–71.0%) | DraftKings 1.7692 | 56.5% | -4.5% |
| Two-way fight winner | Modestino Rodrigues | 46.0% (29.0%–63.0%) | DraftKings 2.1000 | 47.6% | -3.4% |
| Total rounds 1.5 | Over 1.5 | 42.0% (23.0%–61.0%) | DraftKings 2.6000 | 38.5% | +9.2% |
| Total rounds 1.5 | Under 1.5 | 58.0% (39.0%–77.0%) | DraftKings 1.4762 | 67.7% | -14.4% |
| Two-way fight winner | Matthieu Letho Duclos | 54.0% (37.0%–71.0%) | BetVictor 1.6667 | 60.0% | -10.0% |
| Two-way fight winner | Modestino Rodrigues | 46.0% (29.0%–63.0%) | BetVictor 2.2500 | 44.4% | +3.5% |

**Final consensus and verdict.** The Duclos case emphasizes his counter timing and UFC result. Rodrigues advocacy gives greater weight to first-exchange power. The reviewer’s limited-sample objection leaves only a small winner edge. The total model prefers under as more likely, while the over carries the higher estimated return at the quoted price. The highest estimate across assessed markets is 58.0% for Under 1.5. The best estimated value is Over 1.5 at DraftKings (+9.2% EV). Within the DraftKings snapshot, the highest EV is Over 1.5 (+9.2%). Both markets are **no-pick**. The plausible downside crosses break-even even for the highest-EV outcome.

**Correlation.** Either fighter by early KO and under 1.5 would share the same stoppage path. Surviving 7:30 can coexist with a later knockout.

## 3. Abdul Hussein vs Hecher Sosa

**Primary prediction — Abdul Hussein moneyline, 61.0%, low confidence.** Hussein is the likelier winner because his ability to turn control into a late submission provides a second route alongside winning rounds. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S19](https://www.ufc.com/index.php/news/ufc-abu-dhabi-official-scorecards) · [S20](https://www.ufc.com.br/index.php/news/ufc-abu-dhabi-prelim-results) · [S21](https://www.ufc.com/news/ufc-fight-night-emmett-vs-vallejos-official-scorecards) · [S22](https://www.ufc.com/news/week-6-results-scorecards-fight-recaps-contract-winners-interviews-dana-whites-contender-series-season-9) · [S23](https://as.com/masdeporte/la-pelea-del-espanol-hecher-sosa-se-atrasa-al-5-de-diciembre-f202610-n/)

**Verified record.** Hussein submitted UFC veteran Cody Gibson with an arm-triangle at 3:07 of round three on July 25 after a difficult opening. Sosa beat Luan Lacerda by unanimous decision on March 14 and previously controlled unbeaten Mackson Lee over three rounds on Contender Series. Both have credible grappling results against different levels and styles of opposition. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S19](https://www.ufc.com/index.php/news/ufc-abu-dhabi-official-scorecards) · [S20](https://www.ufc.com.br/index.php/news/ufc-abu-dhabi-prelim-results) · [S21](https://www.ufc.com/news/ufc-fight-night-emmett-vs-vallejos-official-scorecards) · [S22](https://www.ufc.com/news/week-6-results-scorecards-fight-recaps-contract-winners-interviews-dana-whites-contender-series-season-9) · [S23](https://as.com/masdeporte/la-pelea-del-espanol-hecher-sosa-se-atrasa-al-5-de-diciembre-f202610-n/)

**The case for Abdul Hussein.** Hussein can sustain pressure from top and progress into a submission after making Sosa defend repeated transitions. The Gibson result supports late output and recovery from initial trouble. It gives limited evidence on his striking defense against fresh opposition.

**The case for Hecher Sosa.** Sosa can win positional exchanges himself and score over three rounds, as he did against Lee. If he gets up quickly or lands the cleaner offense on separations, he can win minutes without submitting Hussein. His decision over Lacerda is better evidence of sustained defense than an unbeaten regional run would be.

**Critical review.** Hussein’s win over Gibson cannot establish repeatable dominance against a younger, more mobile grappler. Sosa can plausibly match or reverse early control. Sosa’s eight-plus-month gap from his last fight adds uncertainty in either direction because the reason and camp quality are unverified.

**Schedule and camp.** Hussein and Sosa have 133 and 266 days since those appearances. UFC lists Espoo and Arrecife as their bases. AS reported the matchup moved from November 28 to December 5. The revised date gives both an extra scheduled week, with individual itinerary and training loads unknown. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S19](https://www.ufc.com/index.php/news/ufc-abu-dhabi-official-scorecards) · [S20](https://www.ufc.com.br/index.php/news/ufc-abu-dhabi-prelim-results) · [S21](https://www.ufc.com/news/ufc-fight-night-emmett-vs-vallejos-official-scorecards) · [S22](https://www.ufc.com/news/week-6-results-scorecards-fight-recaps-contract-winners-interviews-dana-whites-contender-series-season-9) · [S23](https://as.com/masdeporte/la-pelea-del-espanol-hecher-sosa-se-atrasa-al-5-de-diciembre-f202610-n/)

**Duration.** Lacerda–Sosa went the distance, and Gibson–Hussein would have graded over 2.5 despite the submission. Competitive grappling can consume time, with a modest downward adjustment for the danger of a quick finish from a dominant position. The model uses a division frequency of 29/49 and a timing sample of 2/2. This gives 65.0% before a -1-percentage-point matchup adjustment. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S19](https://www.ufc.com/index.php/news/ufc-abu-dhabi-official-scorecards) · [S20](https://www.ufc.com.br/index.php/news/ufc-abu-dhabi-prelim-results) · [S21](https://www.ufc.com/news/ufc-fight-night-emmett-vs-vallejos-official-scorecards) · [S22](https://www.ufc.com/news/week-6-results-scorecards-fight-recaps-contract-winners-interviews-dana-whites-contender-series-season-9) · [S23](https://as.com/masdeporte/la-pelea-del-espanol-hecher-sosa-se-atrasa-al-5-de-diciembre-f202610-n/)

**Probabilities and value.** DraftKings reference snapshot 2026-11-29T03:15:00Z. BetVictor bout-page access 2026-11-29T18:46:00Z. [S18](https://linesmart.app/ufc/fights/abdul-hussein-vs-hecher-sosa-2026-12-05/) · [S24](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/events/2843182299)

| Market | Outcome | Estimate (sensitivity range) | Decimal price | Implied | EV |
|---|---|---:|---:|---:|---:|
| Two-way fight winner | Abdul Hussein | 61.0% (46.0%–76.0%) | DraftKings 1.5714 | 63.6% | -4.1% |
| Two-way fight winner | Hecher Sosa | 39.0% (24.0%–54.0%) | DraftKings 2.4500 | 40.8% | -4.4% |
| Total rounds 2.5 | Over 2.5 | 64.0% (47.0%–81.0%) | DraftKings 1.6897 | 59.2% | +8.1% |
| Total rounds 2.5 | Under 2.5 | 36.0% (19.0%–53.0%) | DraftKings 2.1400 | 46.7% | -23.0% |
| Two-way fight winner | Abdul Hussein | 61.0% (46.0%–76.0%) | BetVictor 1.5500 | 64.5% | -5.4% |
| Two-way fight winner | Hecher Sosa | 39.0% (24.0%–54.0%) | BetVictor 2.5000 | 40.0% | -2.5% |

**Final consensus and verdict.** The specialist favors Hussein’s transitions. The Sosa case and critical pass emphasize Sosa’s ability to win positional rounds, which reduces the winner margin. The timing model makes over 2.5 the highest-probability and best-EV assessed outcome here, with the low end below its break-even. The highest estimate across assessed markets is 64.0% for Over 2.5. The best estimated value is Over 2.5 at DraftKings (+8.1% EV). Within the DraftKings snapshot, the highest EV is Over 2.5 (+8.1%). Both markets are **no-pick**. The plausible downside crosses break-even even for the highest-EV outcome.

**Correlation.** A Sosa points win can align with the over. A Hussein submission is only an under if it occurs before 12:30, as the Gibson result illustrates.

## 4. Mateusz Rębecki vs Elves Brener

**Primary prediction — Mateusz Rębecki moneyline, 56.0%, low confidence.** Rębecki is the marginal moneyline preference because his pressure and striking differential give him more ways to win exchanges. Brener’s range and submission ability keep the fight close. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S26](https://www.ufc.com/athlete/mateusz-rebecki) · [S27](https://www.ufc.com/athlete/elves-brener?page=1) · [S28](https://www.ufc.com/news/ufc-belgrade-official-scorecards) · [S29](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-prelim-results) · [S30](https://www.ufc.com/news/ufc-328-chimaev-vs-strickland-results-highlights-prelims-winners-interviews-newark) · [S31](https://www.ufc.com/story/46632874-f86b-4840-ba25-d0dfd297b68f) · [S32](https://jp.ufc.com/news/official-judges-scorecards-ufc-fight-night-taira-vs-park-apex-las-vegas) · [S33](https://www.ufc.com/athlete/myktybek-orolbai)

**Verified record.** Rębecki stopped Kyle Prepolec in round one after losses to Grant Dawson, Ludovít Klein and Chris Duncan. Brener stopped Josiah Harrell in round one after losing a decision to Esteban Ribovics. The UFC profile figures favor Rębecki in significant-strike differential, and Brener’s profile lists 11 career submission wins. The event scorecards resolve inaccurate win flags on Rębecki’s profile for Dawson and Klein. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S26](https://www.ufc.com/athlete/mateusz-rebecki) · [S27](https://www.ufc.com/athlete/elves-brener?page=1) · [S28](https://www.ufc.com/news/ufc-belgrade-official-scorecards) · [S29](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-prelim-results) · [S30](https://www.ufc.com/news/ufc-328-chimaev-vs-strickland-results-highlights-prelims-winners-interviews-newark) · [S31](https://www.ufc.com/story/46632874-f86b-4840-ba25-d0dfd297b68f) · [S32](https://jp.ufc.com/news/official-judges-scorecards-ufc-fight-night-taira-vs-park-apex-las-vegas) · [S33](https://www.ufc.com/athlete/myktybek-orolbai)

**The case for Mateusz Rębecki.** Rębecki can close range behind compact punches and score with pressure, mixing in grappling when it offers clean top position. He dropped Dawson in round two and previously edged Myktybek Orolbai by split decision, showing he can win competitive minutes as well as finish.

**The case for Elves Brener.** Brener’s best route is to use his longer frame to intercept entries, exit laterally and punish repeated clinch or takedown attempts with scrambles. He has a submission threat if he takes the back. His stoppage of Harrell shows his standing power can also end the bout.

**Critical review.** A split win over Orolbai versus Brener’s decision loss to Orolbai is weak cross-opponent evidence from 2024. Dawson controlled Rębecki for stretches and finished him late, exposing a real back-defense route. The career strike differentials average different opponents and positions. Neither recent first-round win settles how pace and durability hold up here.

**Schedule and camp.** The rest windows are 126 days for Rębecki and 70 for Brener. Both had time for a camp, although the longer gap offers no verified recovery or sharpness advantage. UFC lists American Top Team for Rębecki. No verified comparative arrival dates, current camp changes or medical status informed the probability. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S26](https://www.ufc.com/athlete/mateusz-rebecki) · [S27](https://www.ufc.com/athlete/elves-brener?page=1) · [S28](https://www.ufc.com/news/ufc-belgrade-official-scorecards) · [S29](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-prelim-results) · [S30](https://www.ufc.com/news/ufc-328-chimaev-vs-strickland-results-highlights-prelims-winners-interviews-newark) · [S31](https://www.ufc.com/story/46632874-f86b-4840-ba25-d0dfd297b68f) · [S32](https://jp.ufc.com/news/official-judges-scorecards-ufc-fight-night-taira-vs-park-apex-las-vegas) · [S33](https://www.ufc.com/athlete/myktybek-orolbai)

**Duration.** Four of the six selected fights reached 7:30, even though both recent wins finished before the threshold. The division baseline gives meaningful weight to early endings and pulls the model to only a small over preference. The model uses a division frequency of 30/60 and a timing sample of 4/6. This gives 55.6% before a +0-percentage-point matchup adjustment. [S4](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [S26](https://www.ufc.com/athlete/mateusz-rebecki) · [S27](https://www.ufc.com/athlete/elves-brener?page=1) · [S28](https://www.ufc.com/news/ufc-belgrade-official-scorecards) · [S29](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-prelim-results) · [S30](https://www.ufc.com/news/ufc-328-chimaev-vs-strickland-results-highlights-prelims-winners-interviews-newark) · [S31](https://www.ufc.com/story/46632874-f86b-4840-ba25-d0dfd297b68f) · [S32](https://jp.ufc.com/news/official-judges-scorecards-ufc-fight-night-taira-vs-park-apex-las-vegas) · [S33](https://www.ufc.com/athlete/myktybek-orolbai)

**Probabilities and value.** DraftKings reference snapshot 2026-11-29T12:45:00Z. [S25](https://linesmart.app/ufc/fights/mateusz-rebecki-vs-elves-brener-2026-12-05/)

| Market | Outcome | Estimate (sensitivity range) | Decimal price | Implied | EV |
|---|---|---:|---:|---:|---:|
| Two-way fight winner | Mateusz Rębecki | 56.0% (42.0%–70.0%) | DraftKings 1.7407 | 57.4% | -2.5% |
| Two-way fight winner | Elves Brener | 44.0% (30.0%–58.0%) | DraftKings 2.1400 | 46.7% | -5.8% |
| Total rounds 1.5 | Over 1.5 | 56.0% (39.0%–73.0%) | DraftKings 1.4082 | 71.0% | -21.1% |
| Total rounds 1.5 | Under 1.5 | 44.0% (27.0%–61.0%) | DraftKings 2.8500 | 35.1% | +25.4% |

**Final consensus and verdict.** The specialist prefers Rębecki’s pressure and volume. Brener advocacy and the reviewer emphasize range, the Dawson loss and the weak common-opponent inference. Those objections keep the moneyline close. The under has the highest modeled EV at DraftKings, with a wide range that includes negative EV. The highest estimate across assessed markets is 56.0% for Mateusz Rębecki and Over 1.5. The best estimated value is Under 1.5 at DraftKings (+25.4% EV). Within the DraftKings snapshot, the highest EV is Under 1.5 (+25.4%). Both markets are **no-pick**. The plausible downside crosses break-even even for the highest-EV outcome.

**Correlation.** An early finish by either fighter supports under 1.5. A winner selection can also cash after 7:30, so it cannot substitute for the total.

## Sources and access times

Access times are UTC, recorded to the retrieval-session minute. Price observations use the feed’s own stated refresh time where available.

- S1 · 2026-11-29T18:45:00Z · [ESPN bout IDs and scheduled timestamps](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205)
- S2 · 2026-11-29T18:46:00Z · [ESPN historical UFC scoreboard and official results feed](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20260101-20261128&limit=100)
- S3 · 2026-11-29T18:45:00Z · [UFC Saudi Arabia official card](https://www.ufc.com/event/ufc-fight-night-december-05-2026)
- S4 · 2026-11-29T18:45:00Z · [UFC Riyadh announcement and listed fighting bases](https://www.ufc.com/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov)
- S5 · 2026-11-29T18:45:00Z · [DraftKings MMA settlement rules](https://sportsbook.draftkings.com/help/sport-rules/mma)
- S6 · 2026-11-29T18:46:00Z · [DraftKings two-way moneyline rules](https://sportsbook.draftkings.com/help/general-betting-rules/market-rules?intendedSiteExp=US-MA-SA)
- S7 · 2026-11-29T18:45:00Z · [LineSmart labeled DraftKings prices via ESPN](https://linesmart.app/ufc/fights/pavel-andrusca-vs-mehemmedeli-osmanli-2026-12-05/)
- S8 · 2026-11-29T18:45:00Z · [UFC Paris prelim results and fight accounts](https://www.ufc.com/index.php/news/ufc-paris-prelim-results-hooker-vs-parnasse)
- S9 · 2026-11-29T18:45:00Z · [UFC Andrusca fighter profile](https://jp.ufc.com/athlete/pavel-andrusca)
- S10 · 2026-11-29T18:45:00Z · [UFC Osmanli fighter profile](https://www.ufc.com/athlete/mahammadali-osmanli)
- S11 · 2026-11-29T18:46:00Z · [UFC official Akylbek–Osmanli result](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-results)
- S12 · 2026-11-29T18:46:00Z · [BetVictor bout moneyline](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/events/2843185635)
- S13 · 2026-11-29T18:45:00Z · [LineSmart labeled DraftKings prices via ESPN](https://linesmart.app/ufc/fights/modestino-rodrigues-vs-matthieu-letho-duclos-2026-12-05/)
- S14 · 2026-11-29T18:45:00Z · [UFC Duclos profile](https://www.ufc.com/athlete/matthieu-letho-duclos)
- S15 · 2026-11-29T18:46:00Z · [UFC Rodrigues profile](https://www.ufc.com/athlete/modestino-rodrigues)
- S16 · 2026-11-29T18:45:00Z · [UFC Contender Series Rodrigues–Holmes result](https://www.ufc.com/news/dana-whites-contender-series-season-10-week-4-results)
- S17 · 2026-11-29T18:46:00Z · [BetVictor bout moneyline](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/events/2843185636)
- S18 · 2026-11-29T18:45:00Z · [LineSmart labeled DraftKings prices via ESPN](https://linesmart.app/ufc/fights/abdul-hussein-vs-hecher-sosa-2026-12-05/)
- S19 · 2026-11-29T18:45:00Z · [UFC Abu Dhabi official Gibson–Hussein scorecard](https://www.ufc.com/index.php/news/ufc-abu-dhabi-official-scorecards)
- S20 · 2026-11-29T18:46:00Z · [UFC Abu Dhabi fight account](https://www.ufc.com.br/index.php/news/ufc-abu-dhabi-prelim-results)
- S21 · 2026-11-29T18:45:00Z · [UFC official Sosa–Lacerda scorecards](https://www.ufc.com/news/ufc-fight-night-emmett-vs-vallejos-official-scorecards)
- S22 · 2026-11-29T18:46:00Z · [UFC Sosa–Lee Contender Series result](https://www.ufc.com/news/week-6-results-scorecards-fight-recaps-contract-winners-interviews-dana-whites-contender-series-season-9)
- S23 · 2026-11-29T18:45:00Z · [AS reporting on the one-week rescheduling](https://as.com/masdeporte/la-pelea-del-espanol-hecher-sosa-se-atrasa-al-5-de-diciembre-f202610-n/)
- S24 · 2026-11-29T18:46:00Z · [BetVictor bout moneyline](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/events/2843182299)
- S25 · 2026-11-29T18:45:00Z · [LineSmart labeled DraftKings prices via ESPN](https://linesmart.app/ufc/fights/mateusz-rebecki-vs-elves-brener-2026-12-05/)
- S26 · 2026-11-29T18:45:00Z · [UFC Rębecki profile](https://www.ufc.com/athlete/mateusz-rebecki)
- S27 · 2026-11-29T18:45:00Z · [UFC Brener profile](https://www.ufc.com/athlete/elves-brener?page=1)
- S28 · 2026-11-29T18:45:00Z · [UFC official Belgrade scorecards](https://www.ufc.com/news/ufc-belgrade-official-scorecards)
- S29 · 2026-11-29T18:45:00Z · [UFC Brener–Harrell result](https://www.ufc.com/news/ufc-fight-night-rosas-jr-vs-barcelos-prelim-results)
- S30 · 2026-11-29T18:46:00Z · [UFC Dawson–Rębecki fight account](https://www.ufc.com/news/ufc-328-chimaev-vs-strickland-results-highlights-prelims-winners-interviews-newark)
- S31 · 2026-11-29T18:46:00Z · [UFC 321 official results](https://www.ufc.com/story/46632874-f86b-4840-ba25-d0dfd297b68f)
- S32 · 2026-11-29T18:45:00Z · [UFC Duncan and Ribovics official scorecards](https://jp.ufc.com/news/official-judges-scorecards-ufc-fight-night-taira-vs-park-apex-las-vegas)
- S33 · 2026-11-29T18:46:00Z · [UFC Orolbai profile and common-opponent results](https://www.ufc.com/athlete/myktybek-orolbai)
- S34 · 2026-11-29T18:46:00Z · [BetVictor posted Riyadh slate](https://www.betvictor.com/en-gb/sports/1327866/meetings/727389210/all)

Pre-fight estimates for information only. Prices may change, probability ranges are judgmental, and outcomes are uncertain.
