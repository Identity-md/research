# IMD PICKS — UFC Riyadh, 14-event pre-event slip

**Research cut-off:** 2026-11-29T18:47:34Z. **Event:** UFC Fight Night: Adesanya vs Magomedov, Riyadh, 5 December 2026. The UFC announcement and event page confirm the card; ESPN’s pre-event feed supplied the 14 requested ESPN bout IDs, records, divisions and ANB Arena listing. The requester-supplied starts are retained in the deliverable because individual-bout listings can be reordered. The event is indoors, so weather is not a fight-condition input. [UFC event](https://www.ufc.com/event/ufc-fight-night-december-05-2026) · [UFC announcement](https://www.ufc.com/index.php/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov) · [ESPN feed](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100)

## Bottom line

The highest-probability selection is **Mario Pinto to win (72%)**, but 1.33 implies 75.2% and returns **−4.2% EV**: no pick. The largest estimated numerical value is **JunYong Park to win (44% at 2.55, +12.2% EV)**, but its low-confidence input quality means **no pick**. The two wager-qualified selections are **Shara Magomedov to win (45% at 2.35, +5.8% EV)** and **Gabriel Santos to win (46% at 2.34, +7.6% EV)**. They are small, medium-evidence positions—not guarantees.

No combined-slip probability is reported: fight outcomes are mechanically separate, but they share card-level cancellation, travel, weigh-in and source-freshness risks and there is no defensible fitted joint model. The two picks are not stake-size advice and should be treated as correlated only through those event-wide risks.

## Method, calibration and limitations

**Facts** below are explicitly identified and trace to the linked sources. **Model estimates** are my pre-price inferences, using an intentionally simple weighted prior: style/path compatibility 35%, recent opponent-adjusted form 25%, proven competition level 20%, physical/age/layoff 10%, and readiness/context 10%. Prices were used only *after* probabilities were set for implied probability and EV: `EV = p × decimal price − 1`; break-even is `1 / decimal`. Every market is a two-outcome conditional win market, so stated probabilities sum to 1.00.

The model was **not empirically calibrated against a pre-registered comparable-calls ledger**; none was available in this run, and claiming a backtest would be fabrication. Intervals are subjective uncertainty ranges, not validated confidence intervals. I checked official schedule/records, current card confirmation and accessible price/stat sources. I did **not** independently check live weigh-ins, social media, private camps, medical records, sparring, every opponent’s tape, last-minute travel, or post-cut health. No independently confirmed injury was found in the sources reviewed; that is absence of confirmation, not proof of health.

**Role process actually used:** one GPT-5 Codex session ran the seven labelled role passes in the JSON (UFC evidence specialist, model, advocates for both sides, two critical reviews, final consensus). They are transparent role-separated analyses, **not seven independent external agents**. That limitation matters most on the low-data fights.

## Fight-by-fight primary predictions

### 1. Israel Adesanya vs Shara Magomedov — Middleweight

**Primary prediction (highest probability): Israel Adesanya moneyline 55%** (range 46–64%), medium confidence; wagering verdict: **pick**. **Best estimated value:** Shara Magomedov (45%; 2.350 at UFC.com displayed odds). Observed market: Israel Adesanya 1.625 (61.5%; EV -10.6%) / Shara Magomedov 2.350 (42.6%; EV 5.8%).

**Fact:** Official UFC material confirms the five-round Riyadh headliner; ESPN’s pre-event feed lists 24–6–0 and 17–1–0.

**Inference / leading case:** Adesanya’s longer elite-level counter-striking sample and five-round experience favour his jab/exit game if he keeps the centre clear.

**Advocate’s countercase:** His recent skid and stoppage losses materially weaken durability confidence; Magomedov’s pressure, kicking variety and finishing upside make the younger striker live.

**Paths and uncertainty:** Adesanya by range management and decision; Magomedov by trapping exits, damaging exchanges, or a late attritional finish. Age/recent-form decline, five-round variance, and no verified current medical or weight-cut report.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.ufc.com/event/ufc-fight-night-december-05-2026) · [context](https://www.ufc.com/index.php/news/ufc-returns-to-saudi-arabia-middleweight-showdown-between-israel-adesanya-shara-magomedov)

### 2. Yaroslav Amosov vs Ian Machado Garry — Welterweight

**Primary prediction (highest probability): Ian Machado Garry moneyline 54%** (range 45–63%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Yaroslav Amosov (46%; 2.600 at UFC.com displayed odds). Observed market: Yaroslav Amosov 2.600 (38.5%; EV 19.6%) / Ian Machado Garry 1.526 (65.5%; EV -17.6%).

**Fact:** The official promotion preview identifies this as the co-main; the ESPN feed lists Amosov 30–1–0 and Garry 17–2–0.

**Inference / leading case:** Garry’s long-range striking, proven recent top-level schedule and post-title-fight defensive wrestling work are the clearest route to winning minutes.

**Advocate’s countercase:** Amosov’s chain wrestling, back takes and control are the stylistic lever; five rounds amplify even a small takedown edge.

**Paths and uncertainty:** Garry by distance decision; Amosov by repeated mat returns/control or submission. Five-round cardio is more valuable than the three-round samples; no independently verified camp, injury or travel information.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.ufc.com/event/ufc-fight-night-december-05-2026) · [context](https://www.ufc.com.br/news/10-exciting-doubleheader-close-out-2026)

### 3. Serghei Spivac vs Mario Pinto — Heavyweight

**Primary prediction (highest probability): Mario Pinto moneyline 72%** (range 63–80%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Serghei Spivac (28%; 3.750 at Caesars). Observed market: Serghei Spivac 3.750 (26.7%; EV 5.0%) / Mario Pinto 1.330 (75.2%; EV -4.2%).

**Fact:** The ESPN feed lists 18–7–0 versus 13–0–0. The comparison source records Pinto’s September Ryan Spann stoppage and Spivac’s August decision loss.

**Inference / leading case:** Pinto has size, cleaner recent striking output and a credible offensive-wrestling route against a declining recent Spivac sample.

**Advocate’s countercase:** Spivac is the far more experienced heavyweight and carries real submission/top-control danger if Pinto’s unbeaten regional/UFC ascent is overstated.

**Paths and uncertainty:** Pinto by patient striking or top control; Spivac by early takedown-to-submission. Heavyweight finishing variance; Pinto’s sample is small relative to the price. The apparent Spivac price edge is not bettable at this confidence.

**Additional reliable market (no-pick):** 1.5 rounds — over 70% at 1.532 (EV 7.2%); under 30% at 2.450 (EV -26.5%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://cageoracle.com/fights/serghei-spivac-vs-mario-pinto) · [context](https://www.lines.com/mma/fight/serghei-spivac-vs-mario-pinto-10917)

### 4. Levan Chokheli vs Islam Dulatov — Welterweight

**Primary prediction (highest probability): Islam Dulatov moneyline 63%** (range 53–72%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Islam Dulatov (63%; 1.541 at CageOracle). Observed market: Levan Chokheli 2.600 (38.5%; EV -3.8%) / Islam Dulatov 1.541 (64.9%; EV -2.9%).

**Fact:** ESPN confirms the 15–3–0 versus 12–1–0 pairing and weight class; a current UFC-stat report was available as a pre-event snapshot.

**Inference / leading case:** Dulatov’s height/length and offensive variety give him more ways to win at range and in transitions.

**Advocate’s countercase:** Chokheli’s fast starts and power create an early disruption path before Dulatov establishes rhythm.

**Paths and uncertainty:** Dulatov by distance/late control; Chokheli by early pressure finish. Limited comparable UFC sample and conflicting third-party venue/card metadata; no price edge clears uncertainty.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.ufc.com/event/ufc-fight-night-december-05-2026) · [context](https://www.fightingstats.com/reports/ufc-fn-adesanya-magomedov/chokheli-vs-dulatov.pdf)

### 5. Mairon Santos vs Akbar Abdullaev — Lightweight

**Primary prediction (highest probability): Akbar Abdullaev moneyline 70%** (range 60–79%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Mairon Santos (30%; 3.600 at DraftKings). Observed market: Mairon Santos 3.600 (27.8%; EV 8.0%) / Akbar Abdullaev 1.333 (75.0%; EV -6.7%).

**Fact:** The ESPN card lists 18–1–0 against 14–0–0. The pricing/stats snapshot identifies a three-round lightweight bout and Abdullaev’s promotional-debut context.

**Inference / leading case:** Abdullaev’s documented 13-KO/one-sub finish distribution points to pressure and early damage as his clearest win route.

**Advocate’s countercase:** Santos has the deeper record, reach and decision equity; an undefeated record is not treated as proof against UFC-level opposition.

**Paths and uncertainty:** Abdullaev by early/medium-distance stoppage; Santos by measured decision or late counter. Promotion/competition translation for Abdullaev and a 12-month Santos layoff in the snapshot. Positive arithmetic on Santos is not enough to overcome it.

**Additional reliable market (no-pick):** 2.5 rounds — over 38% at 2.450 (EV -6.9%); under 62% at 1.532 (EV -5.0%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.probetrics.com/ufc/games/1192237) · [context](https://www.ufc.com/event/ufc-fight-night-december-05-2026)

### 6. Ion Cutelaba vs Magomed Tuchalov — Light Heavyweight

**Primary prediction (highest probability): Magomed Tuchalov moneyline 61%** (range 50–71%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Ion Cutelaba (39%; 2.540 at DraftKings). Observed market: Ion Cutelaba 2.540 (39.4%; EV -0.9%) / Magomed Tuchalov 1.588 (63.0%; EV -3.1%).

**Fact:** ESPN lists Cutelaba 20–12–1 and Tuchalov 7–0–0; the current board records Tuchalov’s reach/height advantage and prices.

**Inference / leading case:** Tuchalov’s length, youth and patient top control can punish Cutelaba’s recurrent defensive openings.

**Advocate’s countercase:** Cutelaba’s veteran pace, left-sided power and submission threat give him the more proven chaos route.

**Paths and uncertainty:** Tuchalov by control/decision or late finish; Cutelaba by an early momentum swing. Tuchalov’s seven-fight record is too thin for a narrow model edge; volatile light-heavyweight exchanges.

**Additional reliable market (no-pick):** 1.5 rounds — over 61% at 1.714 (EV 4.6%); under 39% at 2.100 (EV -18.1%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://cageoracle.com/fights/magomed-tuchalov-vs-ion-cutelaba) · [context](https://linesmart.app/ufc/fights/magomed-tuchalov-vs-ion-cutelaba-2026-12-05/)

### 7. Bruno Silva vs Jafel Filho — Flyweight

**Primary prediction (highest probability): Jafel Filho moneyline 57%** (range 47–67%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Bruno Silva (43%; 2.260 at FanDuel). Observed market: Bruno Silva 2.260 (44.2%; EV -2.8%) / Jafel Filho 1.676 (59.7%; EV -4.5%).

**Fact:** ESPN lists 15–9–2 versus 17–5–0. The form/market snapshot records Silva on a five-fight skid and Filho’s submission-heavy win history.

**Inference / leading case:** Filho’s grappling/submission distribution is a direct answer if Silva’s long-range power entries leave his hips exposed.

**Advocate’s countercase:** Silva’s major height/reach and knockout history are meaningful if Filho cannot close safely.

**Paths and uncertainty:** Filho by takedown/submission; Silva by long-range KO/TKO. Silva’s 19-month listed layoff and weight-class data discrepancies across aggregators; no verified health update.

**Additional reliable market (no-pick):** 2.5 rounds — over 54% at 1.625 (EV -12.2%); under 46% at 2.240 (EV 3.0%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://wiseguyteam.com/ufc-odds/bruno-silva-vs-jafel-filho-2026-12-05) · [context](https://www.probetrics.com/ufc/games/1192235)

### 8. Uran Satybaldiev vs Ivan Gnizditskiy — Light Heavyweight

**Primary prediction (highest probability): Uran Satybaldiev moneyline 52%** (range 39–65%), low confidence; wagering verdict: **no-pick**. **Best estimated value:** Ivan Gnizditskiy (48%; 2.100 at GBets). Observed market: Uran Satybaldiev 1.820 (54.9%; EV -5.4%) / Ivan Gnizditskiy 2.100 (47.6%; EV 0.8%).

**Fact:** ESPN confirms 9–1–0 against 7–0–0. Available sources also flag a roughly 446-day Satybaldiev inactivity claim, but it was not independently verified.

**Inference / leading case:** Satybaldiev’s documented size and submission routes are the modest model advantage.

**Advocate’s countercase:** Gnizditskiy’s unbeaten momentum and fresher recent activity could make the layoff decisive.

**Paths and uncertainty:** Satybaldiev by length/top submission; Gnizditskiy by pace and early stoppage. Very thin public sample, unverified layoff detail, and no reliable opponent-quality adjustment. This is probability-only in substance.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://oddsbash.co.za/odds/ufc/ivan-gnizditskiy-vs-uran-satybaldiev/) · [context](https://kalshi.com/markets/kxufcfight/ufc-fight/kxufcfight-26dec05satgni)

### 9. JunYong Park vs Marco Tulio — Middleweight

**Primary prediction (highest probability): Marco Tulio moneyline 56%** (range 45–66%), low confidence; wagering verdict: **no-pick**. **Best estimated value:** JunYong Park (44%; 2.550 at Bookmaker). Observed market: JunYong Park 2.550 (39.2%; EV 12.2%) / Marco Tulio 1.592 (62.8%; EV -10.8%).

**Fact:** ESPN confirms the 19–7–0 versus 14–3–0 booking; the cited odds board carries the winner prices.

**Inference / leading case:** Tulio’s more recent offensive striking and power are why he is the most likely winner in the model.

**Advocate’s countercase:** Park’s veteran clinch/grappling pace and deeper UFC experience can turn this into a control-heavy upset.

**Paths and uncertainty:** Tulio by cleaner damage; Park by clinch, takedowns and decision. The best numerical edge (Park) depends on an unverified availability/weight-cut picture and a low-confidence style translation; not a wager.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.ufc.com/event/ufc-fight-night-december-05-2026) · [context](https://www.oddstrader.com/ufc/matchups/ivan-gnizditskiy-vs-uran-satybaldiev-2026-12-04-e4818501/odds/)

### 10. Mehemmedeli Osmanli vs Pavel Andrusca — Bantamweight

**Primary prediction (highest probability): Pavel Andrusca moneyline 55%** (range 44–66%), low confidence; wagering verdict: **no-pick**. **Best estimated value:** Mehemmedeli Osmanli (45%; 2.240 at BetOnline). Observed market: Mehemmedeli Osmanli 2.240 (44.6%; EV 0.8%) / Pavel Andrusca 1.690 (59.2%; EV -7.0%).

**Fact:** ESPN’s records are 13–2–0 and 9–0–0; the available matchup page reports Andrusca’s takedown edge but is a third-party data source.

**Inference / leading case:** Andrusca’s wrestling volume and unbeaten recent run give him the primary control path.

**Advocate’s countercase:** Osmanli’s longer reach and reported submission history make extended grappling dangerous for the favourite.

**Paths and uncertainty:** Andrusca by control decision; Osmanli by opportunistic submission/long-range counter. Limited elite-level tape/data, a young unbeaten fighter, and small arithmetic edge only.

**Additional reliable market (no-pick):** 2.5 rounds — over 62% at 1.667 (EV 3.4%); under 38% at 2.280 (EV -13.4%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://fightodds.io/fights/mehemmedeli-osmanli-vs-pavel-andrusca-83237/odds) · [context](https://www.bettysports.com/ufc/mehemmedeli-osmanli-vs-pavel-andrusca)

### 11. Matthieu Letho Duclos vs Modestino Rodrigues — Middleweight

**Primary prediction (highest probability): Matthieu Letho Duclos moneyline 57%** (range 40–72%), low confidence; wagering verdict: **probability-only**. **Best estimated value:** Matthieu Letho Duclos (unpriced; not a wager). Observed market: No reliable winner price observed; EV is not calculated..

**Fact:** ESPN supplies 11–3–0 versus 8–1–0. UFC’s Rodrigues profile confirms the matchup but its rendered record/debut fields conflict with ESPN, so they are not used as a performance statistic.

**Inference / leading case:** Duclos’ larger listed record is the only defensible modest prior advantage.

**Advocate’s countercase:** Rodrigues is young with a different data record across sources; there is no trustworthy comparative UFC sample.

**Paths and uncertainty:** Duclos by experience/decision; Rodrigues by athletic early finish. Conflicting published profile data, no reliable observed winner price, no independently checked tape, injuries, camps or weight-cut information.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.ufc.com/athlete/modestino-rodrigues) · [context](https://www.mmafighting.com/fight-card/520048/ufc-saudi-arabia-adesanya-vs-magomedov)

### 12. Abdul Hussein vs Hecher Sosa — Bantamweight

**Primary prediction (highest probability): Abdul Hussein moneyline 60%** (range 49–70%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Hecher Sosa (40%; 2.500 at DraftKings). Observed market: Abdul Hussein 1.571 (63.7%; EV -5.7%) / Hecher Sosa 2.500 (40.0%; EV 0.0%).

**Fact:** ESPN confirms 16–2–0 versus 15–1–0. The form source identifies Hussein’s submission-heavy finish profile and Sosa’s decision-heavy profile.

**Inference / leading case:** Hussein’s grappling/submission pressure is the more repeatable technical advantage if he can cross Sosa’s reach.

**Advocate’s countercase:** Sosa’s size, unbeaten momentum and decision volume give him a live anti-grappling route.

**Paths and uncertainty:** Hussein by takedown-to-submission; Sosa by keeping range and banking rounds. Both are on long winning runs; price is approximately fair after model uncertainty and there is no verified injury/weight-cut update.

**Additional reliable market (no-pick):** 2.5 rounds — over 58% at 1.690 (EV -2.0%); under 42% at 2.140 (EV -10.1%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://theoddsgap.com/odds/ufc/abdul-hussein-vs-enrique-hecher-sosa) · [context](https://www.probetrics.com/ufc/games/1192230)

### 13. Gabriel Santos vs Luke Riley — Featherweight

**Primary prediction (highest probability): Luke Riley moneyline 54%** (range 44–64%), medium confidence; wagering verdict: **pick**. **Best estimated value:** Gabriel Santos (46%; 2.340 at Bookmaker). Observed market: Gabriel Santos 2.340 (42.7%; EV 7.6%) / Luke Riley 1.606 (62.3%; EV -13.3%).

**Fact:** ESPN lists 12–2–0 and 14–0–0. The matchup source records Riley’s higher significant-strike rate; the price board was observed pre-event.

**Inference / leading case:** Riley’s 14–0 record, technical volume and recent clinch stoppage make him the slightly more likely winner.

**Advocate’s countercase:** Santos’ scramble/leg-kick and grappling-transition routes are exactly the kind of variance not captured by an unbeaten striking prospect’s record; this is a stylistic price, not a favourite bias.

**Paths and uncertainty:** Riley by disciplined range decision/late accumulation; Santos by forcing scrambles and stealing high-leverage grappling or counters. Riley’s top-level sample remains limited; this is a small positive-EV pick, not a conviction forecast.

**Additional reliable market (no-pick):** 2.5 rounds — over 48% at 1.870 (EV -10.2%); under 52% at 1.870 (EV -2.8%). Both outcomes are in the JSON; uncertainty exceeds the apparent edge.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://www.mmaindex.com/bouts/luke-riley-vs-gabriel-santos-26-12-05) · [context](https://www.oddstrader.com/ufc/matchups/gabriel-santos-vs-luke-riley-2026-12-04-e4818686/odds/)

### 14. Mateusz Rębecki vs Elves Brener — Lightweight

**Primary prediction (highest probability): Mateusz Rębecki moneyline 53%** (range 43–63%), medium confidence; wagering verdict: **no-pick**. **Best estimated value:** Elves Brener (47%; 2.160 at FanDuel). Observed market: Mateusz Rębecki 1.680 (59.5%; EV -11.0%) / Elves Brener 2.160 (46.3%; EV 1.5%).

**Fact:** ESPN confirms 21–5–0 versus 17–6–0. The multi-book board reports a close, moving moneyline.

**Inference / leading case:** Rębecki’s compact wrestling/top pressure and deeper experience create the small favourite edge.

**Advocate’s countercase:** Brener’s six-inch reach advantage, youth and improving decision/late-survival path can punish predictable entries.

**Paths and uncertainty:** Rębecki by takedown control/decision; Brener by distance damage or late volume. Close market, price movement and lightweight variance; Brener’s apparent 1.5% EV is smaller than model error.

**Additional markets:** no complete, reliable two-sided total/method/round/distance board was observed in this research window, so none is invented.

Sources: [record/card](https://site.api.espn.com/apis/site/v2/sports/mma/ufc/scoreboard?dates=20261205&limit=100) · [market/stats](https://cageoracle.com/fights/mateusz-rebecki-vs-elves-brener) · [context](https://www.rotowire.com/betting/mma/fight/elves-brener-vs-mateusz-rebecki-odds-2026-12-05-5797)

## Consensus disagreements

The model/advocate passes disagreed most sharply on (1) whether Adesanya’s technical history outweighs current durability versus Magomedov; (2) whether Garry’s range and recent elite exposure can consistently deny Amosov’s five-round wrestling; (3) how much to discount unbeaten prospects Pinto, Abdullaev, Tuchalov, Gnizditskiy, Andrusca and Riley for opponent-quality uncertainty; and (4) whether Park’s veteran grappling advantage can overcome Tulio’s damage edge. Critical review reduced confidence rather than resolving those disputes. It also rejected several positive-looking EV calculations (Spivac, Santos, Park, Gnizditskiy) as smaller than source/model error. 

## Source and price notes

Official sources are used for booking/records where available; price/stats aggregators are used only as observed market snapshots, never as the model prior. All URLs and access times are carried per-event in `report.json`. Price observations are from the cited pages at 2026-11-29T18:47:34Z; book rules and availability vary. The UFC card remains subject to change.
