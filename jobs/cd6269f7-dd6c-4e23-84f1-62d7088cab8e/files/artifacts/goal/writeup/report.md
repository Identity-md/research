# IMD PICKS — Master Sports Intelligence Protocol

Research/specification for later integration · 29 November 2026

IMD Swarm alone researches, predicts and generates content within existing budgets, with permitted free sources/no added customer fee. Seven deliverables cover20sports. No production/GitHub/website/contract/payment changes; V15 remains separate. Goal `trunk:null`: no built repository/commit.

**Specification complete; coverage/performance unproven.** No eligible matching Stake/BET99/bet365 pair was established. Free viewing≠commercial permission; gaps remain null/no paid fallback. Thresholds/models are proposals; worked predictions synthetic. Evidence:30 handed results+episode-4/5 errata, mostly checked2026-11-29 21:18–22:03UTC. Selected docs reopened; no new live/authenticated odds. Site could not reopen; locale inventory uses supplied observation.

## 1. Master research protocol

### 1.1 Admission, evidence and budget

1. Accept **1–14 distinct events**; slates also need **1–14 original legs**, counted before deduplication/relation analysis. Reject0/15 before retrieval. Resolve stable IDs, aliases, competition/season/division/gender, format/round, venue, UTC start/status. Names cannot distinguish doubleheaders/heats/maps.
2. Admit competitions individually: authoritative fixtures/results/rules, permitted source uses, compatible history and calibrated model at the requested horizon. Identity/start/rule uncertainty blocks numeric forecasts. Optional gaps may use a separately validated simpler model; retain failures/reasons.
3. Reserve QC in every actual allowance dimension. Proposed shares: intake/shared10%, equal event floors55%, adaptive20%, QC/localization10%, later verification5%. Keep5% within adaptive for changes. Fair rounds/earliest deadline; no deep dive until every floor. Actual adapter units/measured costs determine feasibility, never invented allowance. Exhaustion retains `budget_gap`; insufficient QC withholds publication.
4. Freeze pre-start evidence at `cutoff_utc`. Record publication, effective/measurement, first-seen, snapshot and retrieval times. Historical availability needs a pre-cutoff snapshot/immutable release; old article dates on revised pages are insufficient. Exclude later results/rankings/final lineups/closing odds/injury accounts.
5. Prefer organizer rules/results, official sheets, dated team/athlete/commission notices and original reporting; authority is field-specific. Label verified/projected/disputed/unknown; syndication counts once. Preserve counterevidence, unused findings and contradiction resolutions. Material unresolved conflict caps confidence low; unsupported unstable scenarios require abstention.
6. Apply all16 factors below. Fit sport baselines/validated features; evidence-weight scenarios or show sensitivity. Lock sporting probabilities, uncertainty, model/calibrator and joint method **before prices**. No provider prediction/bookmaker probability supplies the primary forecast.
7. Price primary/alternative contracts; retain each Stake/BET99/bet365 attempt. Validate provenance, clocks, rights, units, probabilities, payouts and locale parity. Required: `locked <= cutoff <= decision <= issued <= frozen < start`; recheck price eligibility at issue.
8. Material lineup/withdrawal/venue/weather/rule/format change creates a new cutoff/lock/joint analysis. Price-only revisions preserve sporting hashes. Supersede frozen reports; never overwrite. Append verified sporting labels/book grades separately and learn prospectively. Expansion/language switching makes zero calls.

Every factor needs a finding, gap or explicit N/A; measurements need value/unit/window/exposure/source/availability time.

| Factor | Required evidence |
|---|---|
| Momentum |Opponent-adjusted residual trend; streaks descriptive.|
| Recent form |Comparable recent versus longer baseline; recency/exposure.|
| H2H |Dates/format/venue/roster/coach continuity; avoid double-counting.|
| Opponent strength |Earlier-data ratings/field strength/home-neutral context.|
| Recruits |Eligibility/role/prior population; shrink sparse minutes/starts.|
| Chemistry |Shared lineups/partnerships/roles; no morale coefficient.|
| Lineups/entries |Confirmed/projected/unknown, release, bench/roles.|
| Missing stars |Injury/suspension/rest/ineligibility/unknown; count replacement once.|
| Rotation before majors |Forward schedule plus coach/deployment evidence.|
| Motivation |Table/aggregate/series/qualification and attributed statements.|
| Fatigue |Actual finish-to-start/workload; label scheduled-gap proxies.|
| Travel |Verified venues/distance/time zones/disruption; no guessed sleep.|
| Coaching |Dated appointments/system/role changes; separate hypotheses.|
| Tactics |Matchups/opportunity-normalized execution.|
| Weather |Venue, issue/valid time, units; indoor effects only evidenced.|
| Advanced statistics |Definitions/numerators/denominators/exposure/missingness.|

Proposed freshness: fixtures24h/1h inside a day; availability6h/30min inside six hours; announced XI10min; weather1h. Changes expire immediately; finalized results persist until correction. Stop optional work before QC/deadline; try one permitted alternate after a block. Cache by source/edition/competition/snapshot/permission; charge shared retrieval once, reuse across languages. `b02-workflow`, `b02-calibration-qc`, corrected crosswalk.

### 1.2 Forecast, confidence and alternatives

Primary means most probable supported outcome **within a declared exhaustive sporting partition**, with calibrated probability, confidence, short evidence explanation and target condition (e.g. regulation/normal completion). Preserve exact ties; stable ID only breaks display order. Do not optimize advertised percentage across overlapping markets.

Separate `most_probable`, `estimated_value`, `verdict:consider|no_bet`. Missing odds need not hide a supported forecast. Unsupported calibration=>headline selection/probability unavailable; raw estimate may appear as uncalibrated detail. Calibrated low-confidence primary remains visible/no-bet.

Confidence is reliability, not win probability. Low until a registered tier passes; medium requires compatible calibration/effective samples/drift/reliability/uncertainty and primary evidence; high additionally needs stronger local validation/resolved availability/scenario stability. Completeness cannot confer confidence. No tier is validated here. Alternatives need their own period/line/unit, evidence, calibrated probability and payout mapping; absent pace/roles/retirement/field evidence suppresses affected markets. Derive related markets from coherent common states. `b05-report-crosswalk`.

### 1.3 Identical-contract bookmaker comparison

`imd.comparison-policy/1.0.0-proposed`: age and intercheck spread **300s inclusive** at decision and issue; only documented tighter overrides (e.g. joint180s). Earlier longer limits withdrawn.

Identity includes event/version, period/family/metric/unit, exact line/selection, OT/SO/draw/push/half, retirement/abandonment/postponement, non-runner/deductions/dead heat, promotion and rules edition. Different payouts form separate groups. Different editions qualify only with identical contracts/common eligible audience; match currency/stake basis. Locale never establishes jurisdiction. Boosts/early-payout/exchanges need separate explicit products.

Keep source/observation/effective clocks separate. Effective time uses a coherent current open quote's source time, or observation **only for verified live uncached capture**. Indexed/archived/cached/unknown-cache displays cannot become fresh on retrieval. Require source<=observation<=decision; nonnegative age<=300 at decision **and issue**; eligible observation spread<=300 per batch. Bad order=`QUOTE_CLOCK_ORDER`; unknown unverified time=`freshness_unknown`. Recheck suspension/start/reschedule.

Comparison status: all access-failed=`inaccessible`; none otherwise eligible=`no_eligible_price`; one=`single_eligible` (no cross-book best); >=2 identical eligible=`comparable_multi`. Rank exact prices, retain ties, say “best among checked eligible books.” Keep failures/URLs/editions/times.

Raw odds→reduced exact rational gross D>1: decimal exact; fractional a/b→(a+b)/b; American +A→(A+100)/100, negative magnitude A→(A+100)/A. 4/7=11/7, display1.57. De-vig only a complete same-book/capture exhaustive panel: q=1/D, S=sum(q), margin=S−1, market p=q/S. Missing outcome=>all normalization null; never mix books. Market diagnostics never replace Swarm forecasts.

Map a complete **joint sporting/availability** distribution to win/half_win/push/half_loss/loss/void. Conditional-on-completion estimates need explicit conditioning and supported non-action probabilities/association for unconditional EV; do not assume independence. Unknown mapping/non-action/deductions=>null EV. Usual gross returns: D,(D+1)/2,1,1/2,0,1. Net/unit:
`pW(D−1)+pHW(D−1)/2−pHL/2−pL`.
Dead heats/deductions require scenario cash returns. Conservative EV minimizes over a validated coherent uncertainty set including availability; unrelated interval endpoints do not define one.

Consider/value requires eligible exact offer, complete payout, validated medium/high confidence, **unrounded conservative EV>0**, plus any preregistered point floor (default null;20000ppm synthetic). Failed evaluated gates retain EV/not_value/no_bet; incomplete/ineligible inputs=>unknown/null EV/no_bet. Gate before final signed ppm rounding half away from zero. `b05-bookmaker-comparison`, crosswalk/episode-5 errata.

### 1.4 Mixed-sport joint probabilities

Retain ordered1–14 original legs/gaps; no substitute quotes or cross-book constructed offer. Distinguish duplicate/equivalent/nested/exclusive/overlapping relations. Policy: duplicate/equivalent=>unavailable/duplicate_leg; missing marginal=>point/bounds/interval null. Headline=`all_sporting_selections_occur`; conditional marginals need common coherent conditioning. Sporting intersection, all full wins, positive profit, no loss and exact-offer EV are distinct.

Allowed: one-leg identity; proven nesting/exclusion; validated joint scenarios reproducing locked marginals; validated chain P(A1)×P(A2 given A1)×…×P(An given all prior); registered **mutual** independence. Different sports/pairwise tests do not prove independence. Model shared teams/players/brackets/fields/rosters/weather/travel/calendar/settlement shocks without invented correlations.

Unknown dependence=>Fréchet `[max(0,sum(p)−(n−1)),min(p)]`, null point/statistical interval/no-bet. Valid two-leg positive-quadrant dependence can raise lower bound to pA*pB, not automatically for many legs. A⇒B gives P(A); exclusion gives sporting0, not slip EV. Appending a conjunction cannot exceed its **prefix**, but may exceed an unjustified independence product.

Combined value requires observed eligible exact operator/edition/product/original-leg offer and complete payouts. Constructed prices=>null EV. Enumerate divide-out/recompute/whole-slip-void/half rules; whole-slip void precedence can override losses. Unknown repricing=>null EV. Confidence capped by weakest leg **and joint validation**; singles calibration does not validate combinations. Bounds-only receives no value recommendation. `b05-joint-probability`, corrected crosswalk; §7 examples.

## 2. Verified free-source directory

### 2.1 Meaning of verification and the 140-cell coverage map

Audited routes, not universal live/commercial coverage. `D`=field read, `H`=historical, `DOC`=documentation, `X`=blocked/shell, `G`=gap. HTTP200/title is insufficient. Clocks are observation UTC **2026-11-29**; unknown publisher times null. Repeat field/freshness/rights checks.

F=fixtures,R=results,S=statistics,L=lineups/entries,I=injury/withdrawal,N=news,O=odds. IDs resolve below; O means all three book attempts (§2.3), **none an eligible comparison**. Historical squads≠target starters.

| Sport / sampled scope | F | R | S | L | I | N | O |
|---|---|---|---|---|---|---|---|
| Football / PL, UCL | FB1, FB2 | FB1, FB2 | FB5 H; current xG G | FB3 H | FB4 H; current G | FB4 | O |
| Basketball / NBA regular season | BA1 D | BA1 H | BA1 boxes; BA3 X | BA3 X: starters G | BA2 D | BA1 recap | O |
| Tennis / ATP, WTA singles | TE1 DOC/X | TE1 X: status G | TE2 D rating; points G | TE1 X: order G | TE1 G: dated notice needed | TE1 D headlines | O |
| Cricket / men's T20I; IPL history | CR1 D | CR2 H | CR3 H | CR2 H; target XI G | CR2 D; target refresh G | CR2 D | O |
| American football / NFL | AF1 D | AF1 H | AF1 H | G: official inactives | AF2 D | AF3 D keys; team news G | O |
| Baseball / MLB | BB1 D | BB1, BB2 H | BB2 H; BB3 DOC | BB1 X: order/probables null | BB1 D injury keys | BB1 D news keys | O |
| Hockey / NHL regular season | HK1 D | HK1 H | HK1 H; xG HK3 restricted | HK2 projected, other game | HK2 D | HK2 D | O |
| MMA / UFC | MM1 D then X | MM1 H: conflict retained | MM1 aggregates; rounds G | MM1 card; clearance G | G: current notice | MM1 D then X | O |
| Boxing / sanctioned pro bouts | BX1 D then X | BX3 DOC/X: G | BX3 shell: G | G: weigh-in/permit | G: dated notice | G: dated bout update | O |
| Motorsports / F1 GP | MO1 D | MO1 route; MO2 H | MO2 H; pace G | G: final entry/grid | G: withdrawal/penalty | MO1 cached context | O |
| Esports / CS2; LoL gated | ES1 H | ES1 H | ES2 H; permitted map data G | ES1 registered; match five G | G: dated team/admin notice | ES2 D patch | O |
| Rugby / men's Six Nations XVs | RU1 D | RU1 H | RU1 H: zero rows disputed | RU1: unannounced | G: union withdrawal notice | RU1 H | O |
| Volleyball / Italian SuperLega | VB1 D | VB1 H | VB1 H | VB1 past rotations; target G | VB2 D team notices | VB2 D | O |
| Golf / PGA TOUR stroke play | GO1 D | GO1 route | GO2 shell: G | GO1 D field | GO1 withdrawn flag; health G | G: dated event news | O |
| Handball / EHF CL Men sampled | HB1 D | HB2 H | HB2 H; pace/saves G | HB2 H; target sheet G | HB3 D; current status G | HB3 H/D | O |
| Horse racing / GB Flat turf | HR1 DOC | HR2 H; official row G | HR1 DOC; HR2 H | HR1 process; HR2 H | HR3 H; current clock G | HR3 H | O |
| Table tennis / WTT singles | TT1 D: zone G | TT2 X: G | TT2 X: G | TT1 D schedule | G: current notice | TT2 X: G | O |
| Badminton / BWF singles | BD1 DOC; BD2 secondary | BD2 H/empty | BD2 H; rally G | BD1 submitted; official draw G | BD3 delegation only | BD3 D | O |
| Darts / PDC leg play | DA1 D | DA1 H: status checks | DA1 H2H; legs G | DA1 D | G: absence reason | DA2 D | O |
| Snooker / WST knockout | SN1 D | SN2 H | SN2 frames; breaks shell | SN2 D draw | SN3 D notice; health G | SN1, SN3 | O |

### 2.2 Publisher routes, observations and access

Defaults: public unauthenticated viewing tested; **API support, quota, SLA, archive depth and automation/retention/training/commercial-display rights unknown unless documented**. Public JSON≠permission. Restricted/unknown-use sources are audit context, excluded until rights established.

| Source IDs | Publisher links and observed fields | UTC check; limits |
|---|---|---|
| FB1–2 | [PL fixtures](https://www.premierleague.com/en/news/4324719/202526-premier-league-fixture-schedule-released), [UEFA schedule/results](https://www.uefa.com/uefachampionsleague/news/02a8-2174c9e9019d-f909a77bd77a-1000--2026-27-champions-league-all-the-league-phase-fixtures-a/) |21:21:13; dated fixtures/scores, not xG. PL/UEFA commercial/systematic collection restricted.|
| FB3–5 | [Club XI](https://lfcbeta.liverpoolfc.com/ja/news/confirmed-liverpool-line-v-afc-bournemouth-4), [team news](https://www.liverpoolfc.com/news/liverpool-v-bournemouth-team-news-1?amp=1), [StatsBomb archive](https://github.com/hudl/open-data), [CSV policy/data](https://football-data.co.uk/data.php) |21:21–23; XI published2025-08-15 17:44:35Z; news2025-08-14 13:05Z. Historical, not current. Club/StatsBomb commercial reuse restricted; CSV excludes commercial/automated training. No current xG feed.|
| BA1–3 | [NBA game/box route](https://www.nba.com/magic/game/0022600306-magic-vs-pistons-detroit-mi-11-29-2026), [injury PDF](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-11-29_04_00PM.pdf), [lineups](https://www.nba.com/players/todays-lineups) |21:58:13–20; schedule/past boxes; target starter/advanced values absent. PDF not reparsed on recheck. [NBA terms§9](https://www.nba.com/termsofuse): statistics gambling/commercial-use restrictions.|
| TE1–2 | [WTA](https://www.wtatennis.com/tournaments), [ATP scores](https://www.atptour.com/en/scores/current), [surface Elo](https://www.tennisabstract.com/reports/atp_elo_ratings.html) |21:20:54–24:50; ATP403, WTA score shell, headline/calendar only; Elo updateNov23, reuse unknown. [Tennis-data](http://www.tennis-data.co.uk/alldata.php) private-use only; old file counts unverified.|
| CR1–2 | [ICC270246](https://www.icc-cricket.com/matches/270246/australia-vs-england), [CA:40184](https://www.cricket.com.au/matches/CA:40184), [prior toss/XIs](https://www.cricket.com.au/news/4616081/toss-teams-news-australia-england-fourth-t20-international-scg-xi-spencer-johnson-injury-return-edwards-shaw) |21:58:14–22:00:15; target identity/start agreed, target XI unknown. Prior toss revision08:11Z before scheduled08:15Z. Old squad projection includes planned departures; cannot reuse unchanged. ICC stale Scheduled status not final result.|
| CR3 | [Cricsheet ZIPs](https://cricsheet.org/downloads/), [license](https://cricsheet.org/licensing/): samples1528706/1557572 T20I and1535465 IPL; toss/players/balls/outcomes |21:58–22:00; no key, archive lag, not live. Most data ODC-By; XML CC BY4.0; attribution/notices. First public upload times unknown.|
| AF1–3 | [nflverse releases](https://github.com/nflverse/nflverse-data), [NFL injury report](https://www.nfl.com/injuries/league/2026/reg12), [ESPN summary](https://site.api.espn.com/apis/site/v2/sports/football/nfl/summary?event=401873094) |21:58:21–23; schedule/results/injury keys. nflverse bulk CC BY4.0/no registration, quota unknown; verify upstream rights. NFL commercial harvesting restricted; ESPN undocumented, reuse unknown. Inactives G.|
| BB1–3 | [MLB schedule JSON](https://statsapi.mlb.com/api/v1/schedule?sportId=1&date=2026-10-24), [ESPN summary](https://site.api.espn.com/apis/site/v2/sports/baseball/mlb/summary?event=401893779), [Retrosheet](https://www.retrosheet.org/game.htm), [Statcast definitions](https://baseballsavant.mlb.com/csv-docs) |21:58:27–29; MLB406→200, order/probables null. [MLB terms](http://gdx.mlb.com/components/copyright.txt) restrict bulk/commercial. [Retrosheet](https://www.retrosheet.org/notice.txt) permits commercial with prominent required credit; historical.|
| HK1–3 | [NHL game JSON](https://api-web.nhle.com/v1/gamecenter/2026020434/landing), [box](https://api-web.nhle.com/v1/gamecenter/2026020418/boxscore), [injury report](https://www.nhl.com/blackhawks/team/injury-report), [MoneyPuck](https://moneypuck.com/data.htm) |21:58:32–34; injuryNov27, lines for other game; target goalie G. NHL no-key JSON undocumented; scraping restricted. MoneyPuck noncommercial/ad-hoc journalism only absent permission.|
| MM1 | [UFC event](https://www.ufc.com/event/ufc-fight-night-december-05-2026), [UFCStats](https://ufcstats.com/fighter-details/1338e2c7480bdf9e) |21:21–23; recheck21:57 blocked. Earlier card/news/profile aggregates, no round feed; profile labels conflict with official result narratives. UFC automated/commercial reuse restricted. Clearance/withdrawal G.|
| BX1–3 | [PBC schedule](https://www.premierboxingchampions.com/events/schedule), [BoxRec access](https://boxrec.com/en/support), [CompuBox](https://app2.compuboxdata.com/) |21:57; PBC/BoxRec403, CompuBox timeout→shell. Results/stats/permit/weigh-in/news absent; BoxRec account/paid limits, free API unverified. Other-state permit invalid.|
| MO1–2 | [F1 event](https://www.formula1.com/en/racing/2026/united-arab-emirates), [FIA documents](https://www.fia.com/events/fia-formula-one-world-championship/season-2026/2026-fia-formula-one-world-championship), [Jolpica results](https://api.jolpi.ca/ergast/f1/2026/results.json) |21:57; entry/grid/pace G, results incompletely parsed; [terms](https://github.com/jolpica/jolpica-f1/blob/main/TERMS.md) CC BY-NC-SA, commercial gate.|
| ES1–2 | [ESL format](https://eslfaceitgroup.com/press/everything-you-need-to-know-ahead-of-intel-extreme-masters-cologne-2025/), [roster deadline](https://pro.eslgaming.com/tour/2025/06/intel-extreme-masters-cologne-2025-team-invites/), [Steam news](https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=730&count=300&maxlength=300&feeds=steam_community_announcements) |21:24–29; historical CS2, final build/veto G. Steam no-key news≠stats. Permitted pro stats G; HLTV mining/commercial restricted, later H2H excluded.|
| RU1 | [Six Nations fixture](https://www.sixnationsrugby.com/en/m6n/fixtures/202700/ireland-v-england-05022027-2010/build-up), [prior result](https://www.sixnationsrugby.com/en/m6n/fixtures/202600/england-v-ireland-21022026-1410/result) |21:58:35–40; linked lineup unannounced, stats zeros unreconciled; current withdrawals G. No documented API/reuse grant.|
| VB1–2 | [LegaVolley calendar](https://ww2.legavolley.it/Calendario.asp?refCampionato=354), [box](https://ww2.legavolley.it/TabellinoGara.asp?IdGara=40321), [Milano notice](https://www.powervolleymilano.it/news/2026/allianz-milano-e-derby-con-monza-falasca-servira-la-nostra-migliore-pallavolo) |21:28–32/recheck21:58; past rotations/stats, starters G. Club/box entry-set conflict=>null; reuse unknown.|
| GO1–2 | [PGA field](https://www.pgatour.com/tournaments/2026/hero-world-challenge/R2026478/field), [statistics](https://www.pgatour.com/stats) |21:57–58;20 withdrawn:false, stats shell. Overview carried from card, not freshly field-verified. Terms404; rights unknown. Paid Data Golf excluded.|
| HB1–3 | [EHF match](https://old.eurohandball.com/ec/cl/men/2026-27/match/3/031), [prior report](https://statistics.eurohandball.com/reports/?m=202711020103027), [club absence](https://www.scm-handball.de/scm-news/sc-magdeburg-vorerst-ohne-antonio-serradilla/) |21:57–59; schedule/PDF agree; absenceNov10,current G. Past goals/sanctions/7m, keeper/possession G. API/rights unknown.|
| HR1–3 | [BHA fixtures](https://www.britishhorseracing.com/racing/fixtures/full-year/), [ratings](https://www.britishhorseracing.com/regulation/official-ratings/ratings-database/), [Ascot card](https://www.sportinglife.com/racing/racecards/2025-06-17/royal-ascot/racecard/855903/ascot-stakes-heritage-handicap), [going notice](https://www.britishhorseracing.com/press_releases/going-report-update-issues-on-racing-admin/) |21:23–30; retrospective card, pre-off field/going G. BHA/Sporting Life commercial automation/reuse restricted. Free API unverified.|
| TT1–2 | [WTT schedule JSON](https://wtt-web-frontdoor-cthahjeqhbh6aqe3.a01.azurefd.net/websitecacheddata/3269/schedule/schedule_filtered.json), [ITTF results](https://results.ittf.link/index.php/event-results?eventid=3269) |21:58; participants seen, timezone/format G; ITTF login/free registration. WTT shell; JSON quota/rights, H2H/health G.|
| BD1–3 | [BWF prospectus](https://extranet.bwf.sport/docs/events/5254/docs/Guwahati%20Masters%20India%20Super%20100%202026_Final.pdf), [PBSI results](https://pbsi.id/kejuaraan/2026/3393-guwahati-masters-2026/hasil/), [Japan notice](https://www.badminton.or.jp/news/detail/2321) |21:29–32/recheck21:58; official match blocked, no results yet. Entry PDF/secondary draw≠final draw. Delegation withdrawal≠target-player health; rally data G.|
| DA1–2 | [PDC fixture](https://fixtures.darts.web.gc.pdcservices.co.uk/v2/518170), [DartConnect](https://tv.dartconnect.com/event/pdcpc26e34/matches) |21:58; scheduled fixture/premature winner conflict; legs/stats empty. No-key undocumented JSON; PDC commercial storage restricted; health G.|
| SN1–3 | [WST fixtures](https://www.wst.tv/news/2025/september/08/fixtures/), [snooker.org event](https://www.snooker.org/res/index.asp?event=2561), [WPBSA notice](https://www.wpbsa.com/wpbsa-statement-liu-wenwei/) |21:58; draw/frames, breaks shell; suspension≠health. [API](https://api.snooker.org/) needs approved X-Requested-By; free noncommercial/attribution, commercial permission unresolved, quota unknown.|

`b09-index`:203 observations=130seen(including shells)+3changed+47blocked+1missing+1not rechecked+21card-only, not203 providers. Its14-sport matrix is extended here. Unhanded supplement is known only through goal notes; golf SRC-WIKI/SRC-PGAT-TOS and darts G-MED have null URL/time.

### 2.3 Odds audits and optional free APIs

| Book/edition | Direct URLs; observation UTC | Result |
|---|---|---|
| Stake international | [Sports](https://stake.com/sports), [rules](https://stake.com/policies/sportsbook),21:57:31 |403; other checks451. Free API/history unverified.|
| BET99 Ontario | [Sportsbook](https://on.bet99.ca/en/sportsbook), [rules](https://on.bet99.ca/en/documents/sports-betting-rules),21:57:32 |403/location restriction. Other editions cannot substitute.|
| bet365/regional help | [Sportsbook](https://www.bet365.com/), [rules](https://help.bet365.com/s/en/sportsrules),21:57:33 |403/challenge. Redirects/editorial hubs do not verify a live coupon.|

Earlier indexed/historical displays were **ineligible**, source quote times null: Chelsea–Palace20:55:39–20:56:25, Stake1.52/4.50/5 versus bet3654/7,10/3,15/4; postponement48h versus5days mismatched. Espanyol21:21–24 mixed Full Time/1UP/2UP; Detroit21:33, golf21:30, snooker~21:33, handball21:57–58 had incomplete/unverified Stake panels. Cricket21:58–22:00 contradicted2.05/1.75 versus1.90/1.85. BET99 absent. None supports price/value; details originate in cards/`b05-bookmaker-comparison`.

Attempt each requested event/market/book; retain URL/gap,edition,label,clocks,rights/rules/reason. Regional/time-specific failures≠global unavailability. Snippets/CSV cannot fill live prices.

| Route | Free access, limitations and required admission |
|---|---|
| [football-data.org](https://www.football-data.org/pricing) |Registered key,10calls/min, listed competitions' delayed scores/fixtures/tables. Free depth/delay unspecified; live/XI/odds paid and excluded. Verify retention/display policy.|
| [Cricket Database plans](https://cricketdatabase.com/documentation/guides/plans) |Signed-in key; Match/Matches/Scorecard last30days, delivery sample;10/min,50/day; no free live/H2H. [Terms](https://cricketdatabase.com/terms) restrict bulk redistribution/scraping; no authenticated test.|
| [Badminton API](https://badmintonapi.com/documentation) |Google sign-in/free key,10/min,50/day in audit; free subset only, live/odds/archive paid. [Terms](https://badmintonapi.com/terms) restrict resale/bulk reconstruction. Recheck endpoints; use factual data, not provider predictions.|
| [The Odds API](https://the-odds-api.com/) |Free key,500credits/month, not necessarily one credit/call. [Book list](https://the-odds-api.com/sports-odds-data/bookmaker-apis.html): BET99 Ontario and bet365 AU paid-only; latter AFL/NRL, Stake absent. Other free books optional, coverage untested; feed resale restricted. Not a free solution for all three.|
| [NWS](https://www.weather.gov/documentation/services-web-api) |No key currently; application User-Agent, US coverage, free any purpose; rate limit unpublished. Forecast issue/valid times required; not a historical forecast archive.|
| [Met Office Global Spot](https://datahub.metoffice.gov.uk/pricing/site-specific) |Registration/subscription/key,360calls/day. [FAQ/license](https://datahub.metoffice.gov.uk/support/faqs) conditional application/commercial use and attribution. No authenticated archive tested; weather≠official going.|
| [Met Éireann](https://data.gov.ie/dataset/met-eireann-forecast-api) |No-key Ireland forecast; attribution/public-display conditions; quota unknown.|
| [Open-Meteo](https://open-meteo.com/en/terms) |Free endpoint noncommercial only; below10000/day,5000/hour,600/min. Excluded from production despite permissive data license.|
| [Riot policy](https://developer.riotgames.com/policies/general) |Registered approved products/keys; betting functionality prohibited. Personal/Tournament APIs are not a permitted professional betting-data solution.|

Docs confirm stated limits, not successful authorized calls; recheck each operation’s rights.

Unadmitted leads: EuroLeague/WNBA,NCAA/CFL,NPB/KBO,KHL/SHL,NRL/Super League,PFL/ONE,MotoGP/NASCAR/IndyCar,DPWT/LPGA,Dota2/Valorant/LoL,other racing jurisdictions. Require field coverage/rights/rules/local calibration; never infer women’s/lower-tier coverage.

## 3. Specialized Swarm instructions — all 20 sports

Each card inherits **all16 factors** in §1.1; supply measurement/window/unit/source or gap/N/A. Windows/models need validation. Indoor weather means evidenced disruption; singles chemistry/rotation is N/A unless a stated team/partnership analogue applies. Major-event scheduling, motivation, coach changes and travel still require findings. Markets below are candidates. Source IDs resolve in §2.

**01 · Football.** PL/UCL men: last5 results/12 comparable games against longer opponent/venue-adjusted strength; H2H<=3/24months with roster/coach continuity. Measure non-penalty/set-piece/red-card effects, shared minutes/recruits, replacement roles, press/transitions,7/14-day load, major rotation, table/aggregate incentives and pitch/weather. Shrunk regulation Poisson; validated xG/dependence challenger, omitted score mass<10⁻⁶. Primary90-minute1X2; alternative O/U2.5. Qualification needs separate aggregate/extra-time/shootout rules. Current xG/XI rights gap. FB1–5; `b04-football`.

**02 · Basketball.** NBA regular season; other cohorts separate. Last5/10 versus season opponent-adjusted efficiency/100possessions, pace/48,four factors; H2H continuity. Trades/chemistry via shared possessions/roles. Confirm injuries/starters,240 regulation team-minutes plus OT, star-minute scenarios, bench, back-to-back/3-in-4, travel, schemes, rest/standings. Margin baseline→correlated possessions×efficiency simulation with OT. Primary winner incl.OT; alternative exact total incl.OT. Unstable minutes/missing validated pace suppress affected markets. BA1–3; `b03-basketball`.

**03 · Tennis.** ATP/WTA separately; surface, indoor, best-of/deciding-set rules. Last10 comparable matches/52weeks, serve/return exposure,72h sets/time/retirements; H2H context. Verify draw/order/fitness; coach/equipment changes, pre-major skipping, travel and heat/wind. Internally fitted surface-Elo→point/game/set recursion with permitted logs and format validation. Primary winner; alternatives sets/games with separate calibration/retirement contracts. Unknown fitness remains unknown; no fixed injury nudges, odds blending or residual-quantile probability bands. TE1–2; `b04-tennis`.

**04 · Cricket.** Separate formats/leagues/genders. Last10/12months: opponent/venue-adjusted phase runs/wickets per legal ball, H2H. Track XI/role/recruit continuity, replacements,7/14-day bowling load, travel, allocation, incentives/rotation, pitch/dew/rain. Pre-toss scenarios; confirmed toss/XI creates new pre-first-ball version; eligible substitute≠actual Impact Player. 19.3=117legal balls; exclude Super Overs from regulation. Elo+tie/no-result→innings simulation. Primary official winner under exact Super Over/DLS rules; alternative phase/innings totals. Tests require draw/time model. CR1–3; `b11-cricket`.

**05 · American football.** NFL: regular/postseason OT/ties separate. Last5/season opponent-adjusted EPA/play, success/explosives/turnovers/special teams; H2H continuity. Verify QB/OL/inactives, snaps, recruit/role continuity, play-caller/matchups, short-week workload/travel, seed rest, wind/roof. Doubtful≠Out. Independent strength/possession model with win/tie/loss. Primary full-game moneyline; alternative total with exact OT/tie grading. Reject supplied closing-spread anchor, fractional tie labels, fixed bonuses and ESPN predictor as primary/calibration truth. AF1–3; `b03-american-football`+errata.

**06 · Baseball.** MLB: confirm game number, innings and regular/postseason extras. Last14days versus season/3-year opponent/park-adjusted rates; sparse batter-pitcher H2H contextual. Verify starter/opener/bulk, order/handedness, callups, role/battery continuity. Starter rest/pitches, bullpen1/3/5-day load, hook/platoons, travel/clinch rotation, roof/wind. Rating/log5→overdispersed inning-run simulation with lineup/starter/bullpen states. Primary action moneyline; alternative F5 under tie/listed-pitcher rules. Doubleheaders share bullpen/weather; shortened-game/automatic-runner rules differ. BB1–3; `b03-baseball`.

**07 · Hockey.** NHL regular: last5/10/season adjusted5v5 attempts/xG per60; exclude empty-net/OT, separate special teams. H2H continuity; confirm goalie, lines/pairs/PP1 TOI, recruits/shared minutes/replacements. Back-to-back/3-in-4, travel, clinch rest, system matchup. Regulation score model+conditional OT/SO; manpower/goalie/shared-tempo challenger. Primary full-game winner; alternative60-minute1X2. P(home full)=P(lead60)+P(tie60)P(home tiebreak given tie). Goalie scenarios reversing leader suppress fragile picks. HK1–3; `b03-hockey`.

**08 · MMA.** Exact opponent/division/rounds, weigh-in/local clearance; card start≠bout start. Last3–5/career opponent-adjusted rates/minutes; H2H style, camp/coach/replacement preparation, layoff/load/travel/withdrawal/title stakes. Grappling/control definitions and censoring matter; no medical speculation. Rating baseline including draw/NC→round/finish hazards. Primary winner under draw/NC contract; alternative rounds total (2.5×5min=12:30). Changed rounds invalidate. Verify local adoption of [ABC rules](https://www.abcboxing.com/wp-content/uploads/2026/08/Unified-Rules-of-MMA-8.2026.pdf). MM1; `b03-mma`.

**09 · Boxing.** Commission/opponent/weight/rounds/weigh-in/permit mandatory; clearance missing in sample. Last5–8/opponent prior: rounds/knockdowns/stoppages; separate technical decision/draw,DQ,NC. Punch counts≠judging. H2H/style/reach, trainer/camp/opponent changes, preparation, layoff/travel/fitness/title schedule. Division/round-specific multinomial rating→round survival. Primary three-way winner or explicit two-way draw contract; alternatives rounds/goes-distance. Unknown rounds/technical-result clauses suppress. BX1–3; `b03-boxing`.

**10 · Motorsports.** F1 GP; sprint/qualifying/other series separate. Final entries/grid/penalties; DNS≠DNF≠classified. Last5weekends/season,5–10 teammate comparisons, comparable clean pace/circuit. Driver/engineer continuity, upgrades/components, pit execution, substitutions, travel, championship/team orders, tyres/weather/safety cars. Flag traffic/yellow/damage/fuel/tyre/in-out laps. Grid/pace baseline→correlated whole-race simulation. Primary winner; alternative H2H under exact DNS/DNF/DQ/classification timing. Missing grid/pace blocks numeric forecast. MO1–2; `b03-motorsports`.

**11 · Esports.** Title/build/competition separate; CS2 LAN sampled. Up to30maps/90days,last5series: opponent/roster/build-adjusted form/H2H. Confirm five/stand-ins,recruit shared maps,coach/IGL,Major rotation;72h rounds/maps/OT,travel,bracket,LAN/server,patch/pool/side/veto. Later veto/build evidence cannot enter replay. Map ratings→BO3/BO5 paths with shared effects. Primary series winner; alternative Map1 only with order evidence. LoL requires starters/patch/side/Fearless draft/roles and permitted logs; Riot APIs do not solve betting access. ES1–2; `b04-esports`.

**12 · Rugby.** Men's union XVs; other codes separate. Last5/2seasons: adjusted points/80,scrum/lineout retention,penalties/cards,kicking/territory/22 conversion; H2H<=3/36months. Confirm XV/bench,kicker/halves/props/caller,recruits/shared units.14/28-day club/country minutes,travel/major rotation,bonus/qualification,coach tactics,wind/rain. Joint regulation scores→dependent try/conversion/set-piece model. Primary80-minute1X2; alternative half-point total. No cross-code golden-point assumptions; unannounced XV/unexplained zeros remain gaps. RU1; `b03-rugby`.

**13 · Volleyball.** SuperLega BO5; Golden Set separate. Last5/30days versus season adjusted set/point strength; H2H setter/libero/hitter continuity. Confirm six/rotation/libero; recruit shared rallies,absences,7/14-day sets/minutes,travel,major rotation,serve/block tactics,qualification. SO%=receiving wins/receiving rallies; BP%=serving wins/serving rallies, not independent complements. Elo→legal25/15 win-by-two simulation. Primary winner=sum3–0/3–1/3–2; alternative−1.5sets=sum3–0/3–1. Winner-only history cannot price sets. Entry-set conflict retained. VB1–2; `b03-volleyball`.

**14 · Golf.** PGA stroke play; field/cut/playoff/shortening rules. Last50rounds/longer shrunk skill: field-adjusted strokes gained/course fit. H2H informs skill; shared wave/weather/course dependence remains. Verify withdrawals/health,caddie/coach/equipment continuity,rounds/travel/tee rest,qualification/pre-major schedule. Whole-field correlated simulation with cut/playoff. Primary outright; alternatives two-ball/top-k with ties/dead heats. k-player playoff≠50/50 each;1/k only symmetry test. Enumerate joint cash returns, never p×unconditional deduction expectation. GO1–2; `b03-golf`+errata.

**15 · Handball.** EHF CL Men; other cohorts separate. Last8regulation games/trend,opponent attack/defence. Sheet≠starters; keeper/playmaker/pivot/central defence,recruit/shared backcourt,14-day load/travel,finals rotation,table/carry-over,6–0/5–1/7v6 tactics. Attacks/60,goals/turnovers per attack,shot zones,7m,saves/eligible shots; shots≠possessions. Paired scores→validated pace/keeper/manpower model. Primary60-minute1X2; alternative total. Advancement separate: specified CL two-leg ties use points/aggregate then penalties; Finals supplement unverified. HB1–3; `b10-handball`.

**16 · Horse racing.** GB Flat turf declarations: class/trip/rail/going,field version,draw≠cloth,weight/claim,rider/equipment/reserves/scratches. Last6/365days by class/opponent/trip/ground/pace; deduplicate shared-race H2H. Trainer/stable/jockey continuity,30/60-day load/travel/health,prep targets/tactics; weather≠going. Exclude target SP/later ratings/sectionals. Uniform→conditional-logit/Plackett–Luce field model. Primary fixed win; place/each-way needs exact places/fraction/Rule4/dead heat/void. Two-unit uncomplicated each-way (place includes win): EV=pWinD+pPlace[1+f(D−1)]−2; otherwise enumerate. HR1–3; `b04-horse-racing`.

**17 · Table tennis.** WTT singles: timezone/stage/best-of; zero max-games unknown. Last10/longer opponent rating,game/point shares,style/handedness H2H. Confirm entries/withdrawals,newcomer/coach/equipment,major skipping; singles+doubles24/72h load,actual rest/travel. Serve/receive needs logs. Elo/game strength→exact-format recursion with shared effects. Primary winner; alternative over3.5games only for confirmed BO5/calibrated counts. Walkover advancement≠played win; retirement censored for performance, separately graded. TT1–2; `b03-table-tennis`.

**18 · Badminton.** BWF singles; doubles separate partner/role model. Final draw/order/scoring/withdrawals≠entries. Last10/60days versus365days adjusted game/point history; comparable H2H. Debut/coach/federation changes,qualification/major skipping,24/72h+7-day cross-discipline load/rest/travel; airflow/shuttle only if sourced. Rally/serve metrics need logs. Discipline Elo→scoring-regime game model. Primary winner; alternative Game1 under retirement/already-determined rules. Future national3×15 notice cannot override actual event rules. BD1–3; `b03-badminton`.

**19 · Darts.** PDC leg play; stage/floor/sets/first throw explicit. Recent legs/longer adjusted hold/break/first-nine,H2H; checkout per dart at double. Card/equipment/coach changes,withdrawal/major skipping,24/72h legs/rest/travel,seeding stakes; tactical routes/busts need logs. Bradley–Terry→alternating-throw recursion. Unknown first throw: both scenarios;50/50 mixture needs evidence. Primary winner; alternative±1.5legs, never sets. Empty leg tables cannot yield averages/180 props; premature winner quarantined. DA1–2; `b03-darts`.

**20 · Snooker.** WST knockout race-to/session; other formats separate. Last10/90days/longer adjusted frame strength,H2H24months. Separate played/awarded/conceded frames,re-racks/walkovers. Card/wildcard,coach/cue,replacement/withdrawal,major preparation,72h/7-day frames/table time,session rest/travel,qualification,safety/scoring tactics. Breaks/100frames and scoring visits require denominators. Bradley–Terry recursion+shared match/session effects. Primary winner; alternative frame handicap:first-to6,−2.5covers6–0..6–3. Winner calibration≠margin validation. SN1–3; `b03-snooker`.

## 4. Compact production Swarm request templates

Adapter-independent contracts, not an SDK. Serialize structured JSON; evidence is data. Actual IDs/allowance/permissions required; unresolved tokens reject.

Nine typed inputs:

```text
Request = {
 mode: single|slate|refresh|review, request_id: unique string,
 events: EventInput[1..14], legs: LegInput[0..14], cutoff_utc: UTC,
 locale: configured BCP47, jurisdiction: D<string>,
 budget: {allowance_ref, dimensions:[{unit,available,minimum,qc}],
          deadline_utc,review_reserve_ref:D<ID>},
 context: {policy_id,dictionary_id,evidence_refs[],market_requests[],
           permitted_source_ids[],prior_ref:D<ID>,trigger:D<Trigger>,
           settlement_refs[],model_registry_ref,locale_catalog_version}
}
EventInput={id,sport,competition,format,participant_ids[],start_utc:D<UTC>,
            provider_aliases[],fixture_source_ref:D<ID>}
LegInput={event_id,market_request_id,selection_predicate:D<string>,original_index}
Trigger={kind:price|lineup|withdrawal|weather|venue|rules|format,observed_utc,
         affected_event_ids[],evidence_refs[]}
```

Budget units finite/nonnegative, costs measured; missing allowance/registry=>missing_required_input. Single:1event,0legs,joint=null; slate:1–14original legs. Refresh/review require immutable prior; unverified settlement=>pending. Unknown jurisdiction blocks eligible value.

```text
COMMON HEADER
Use IMD Swarm, permitted free sources and existing allowance/no added fee.
Apply imd.forecast-report/1.1.0, imd.field-dictionary/1.1.0-proposed,
imd.comparison-policy/1.0.0-proposed. Reserve QC. Retain events,16 factors,
counterevidence, clocks, rights/gaps. Lock sporting/uncertainty/dependency
before pricing; no invented data/provider predictions. Return validated
Report or typed rejection; translate prose from the same numeric core.

SINGLE
Resolve identity/rules/start and cutoff-valid evidence. Apply sport card,
lock primary/abstention and alternatives. Attempt Stake/BET99/bet365; compare
exact contracts/evaluate value. Return joint=null and nine closed panels.

SLATE
Validate counts; fair event floors/shared retrieval. Retain ordered legs/gaps
and predicate relations. Lock marginals/joint method:validated scenarios,
all-prior conditioning,mutual independence,proof or bounds. Value only an
observed exact offer with complete payouts.

REFRESH
Read prior/trigger, enforce start guard. Sporting change=>new cutoff/lock,
superseding revision and affected joint analysis. Price-only=>same sporting
hashes, new pricing/verdict revision, no expired critical evidence. Preserve
old core/delta findings; rerun QC/localization.

REVIEW
Verify sporting truth/book grades separately; append versions,score original
probabilities including no-bets once. Use original-cutoff evidence to classify
process/data,later information,model,surprise or unknown. Return Review with
scores/counts/sources/returns and falsifiable repairs for later folds.
```

Underfunded=>budget_gap; QC cannot fit=>withhold. Transport/meter remain integration gates. Basis: workflow,crosswalk,episode-5 repairs.

## 5. Structured report schema and languages

Proposed `imd.forecast-report/1.1.0`, dictionary `imd.field-dictionary/1.1.0-proposed`, superseding1.0.0. ID unique/resolving; UTC RFC3339; SHA lowercase SHA-256; P integer0..1e6; Int safe integer. `D<T>={value:T,why:null}|{value:null,why:ReasonCode}`. Fields required; unknown uses D, never zero. Extensions versioned; numeric conclusions cannot be prose-only.

```text
Sport = football|basketball|tennis|cricket|american_football|baseball|hockey|
 mma|boxing|motorsports|esports|rugby|volleyball|golf|handball|horse_racing|
 table_tennis|badminton|darts|snooker
Report={core:Core,core_sha256:SHA,views:View[]}
Core={schema_version,dictionary_version,mode:production|synthetic,
 id,revision:Int,supersedes:D<ID>,engine:"IMD Swarm",
 cutoff_utc,issued_utc,frozen_utc,policy:{id,overrides_applied[]},
 budget:{allowance_ref,state,used_by_dimension,gaps[]},
 pricing:{decision_utc,locks[{market_id,sporting_sha256,locked_utc}],
          batches[{id,quote_ids[],spread_s,status}]},
 events[],markets[],quotes[],contracts[],sources[],findings[],reasoning[],
 contradictions[],calibrations[],uncertainties[],joint:Joint|null,texts[]}
Event={id,sport,competition,format,participants[{id,label_text_id,role}],
 aliases[{provider,id}],start_utc:D<UTC>,venue:D<string>,status,
 evidence_strength:weak|moderate|strong|unknown,decision:Decision,panels:Panels}
Decision={forecast_status:ready|partial|abstain,
 primary_market_id:D<ID>,primary_selection_id:D<ID>,most_probable_ids[],
 probability_ppm:D<P>,confidence:unavailable|low|medium|high,
 confidence_policy_ref,short_reason_text_id,value:Value,
 verdict:consider|no_bet,no_bet_reasons[]}
Market={id,event_id,family,period,metric,unit,line:D<string>,sporting:Sporting,
 selections[{id,subject_ids[],class_ids[],label_text_id}]}
Sporting={state:calibrated|uncalibrated|unavailable,target_id,conditioning:D<string>,
 locked_utc,sha256,model_ref,calibration_id:D<ID>,uncertainty_ref:D<ID>,
 classes[{id,raw_ppm:D<P>,calibrated_ppm:D<P>,interval:D<Interval>}]}
Interval={low_ppm:P,high_ppm:P,level_ppm:P,method_ref:ID}
Value={state:estimated_value|not_value|unknown,selection_id:D<ID>,quote_id:D<ID>,
 ev_point_ppm:D<Int>,ev_conservative_ppm:D<Int>,
 ev_interval_ppm:D<{low:Int,high:Int}>,min_point_ev_ppm:D<Int>,failed_gates[]}
Quote={id,book:stake|bet99|bet365|other,other_name:D<string>,event_id,market_id,
 selection_id,contract_id:D<ID>,batch_id,edition:D<string>,jurisdiction:D<string>,
 audience_eligible:yes|no|unknown,attempted_url:D<string>,http_status:D<Int>,
 raw_label:D<string>,price:D<{raw:{format,text},exact:{num:Int,den:Int},
 display_decimal:string,display_dp:Int}>,source_quote_utc:D<UTC>,observed_utc,
 effective_utc:D<UTC>,live_verified:boolean,cache_status,rights_ref,
 row_state,eligibility,reasons[],source_ids[]}
Contract={id,selection_id,quote_id,normalized_key,rules_source_ids[],
 rules_sha256:D<SHA>,payout_rule_ref:D<ID>,availability_joint_ref:D<ID>,
 p_no_action_ppm:D<P>,settlement_ppm:D<{win:P,half_win:P,push:P,half_loss:P,
 loss:P,void:P}>,state_returns:D<[{state,probability_ppm:P,gross_num:Int,gross_den:Int}]>}
Joint={target:"all_sporting_selections_occur",
 legs[{event_id,selection_id:D<ID>,contract_id:D<ID>,marginal_ppm:D<P>}],
 relations[{kind,indices[],proof_ref}],state:single|modeled|bounds_only|unavailable,
 method:identity|logical_proof|validated_scenarios|all_prior_conditioning|
 mutual_independence|bounds|none,method_ref:D<ID>,p_ppm:D<P>,
 bounds:D<{low_ppm:P,high_ppm:P,basis}>,interval:D<Interval>,
 p_full_win_ppm:D<P>,p_positive_profit_ppm:D<P>,p_no_loss_ppm:D<P>,confidence,
 offer:D<{quote_id,product,legset_sha256,payout_ref,er_ppm:D<Int>,
 er_conservative_ppm:D<Int>}>,verdict:consider|no_bet,reasons[]}
```

Supporting record fields:

| Record | Required contents |
|---|---|
| Source |id,publisher,url/original_url:D<string>,kind,qualification,locator,subject_ids, source_language; publication/effective/first_seen/snapshot/retrieval clocks (unknown D<UTC>); content hash/snapshot ref:D; access/cache state; independent view/automation/retention/training/commercial-display rights with terms URL/check time/attribution. No credentials.|
| Finding |id,event/selection IDs,factor,claim text ID,status,stance,sources,metrics(key,D<value>,unit,window,exposure),effective time,used flag,unused/gap reason,reciprocal contradicts IDs. Verified needs field evidence.|
| Reasoning |id,event/selection IDs,conclusion text,findings,assumptions,effect; auditable rationale/calculations, not private model deliberation.|
| Contradiction |id,>=2finding IDs,status resolved/unresolved/modeled,resolved_by:D<ID>,reasoning_id,material flag.|
| Calibration |id,model/calibrator refs,stratum,train/calibration/test windows,group/class counts,coverage,drift,artifacts,scores(metric,scale,value_micro:D<Int>,infinite:boolean). Binary Brier<=1e6,multiclass<=2e6,log loss micro-nats.|
| Uncertainty |id,targets,method,validation ref,level,scenario/parameter ref,seed,simulation count,Monte Carlo error,assumptions; unsupported fields D. Sensitivity range has no statistical confidence level.|
| Text/View |TextNode=id,template,bindings(token,core pointer,format:percent1/decimal/integer/utc/text_ref). View=locale,core hash,catalog/pack versions,state complete/partial/withheld,rendered locale,nodes,missing IDs.|
| Review |id,prior report/hash,evaluation as-of,verified sporting labels,operator grades,result sources,scores/counts/exclusions,returns,errors,prospective changes; prior unchanged.|

Panels are exactly `alternatives,bookmaker_quotes,momentum,h2h,lineups_entries,risks,complete_reasoning,sources,other_findings`. Each=`{state:available|partial|unavailable|not_applicable,why:D<string>,collapsed:true,refs:[{kind,id}]}`; kinds selection/quote/finding/reasoning/source/contradiction. Require reachable/event-scoped records, resolving refs, gap/unused reasons and material-conflict confidence cap. Validate traversal with visited IDs: reciprocal contradictions are allowed; cyclic text bindings are not. Graph failure blocks publication.

Eligibility: eligible/stale/freshness_unknown/outside_window/settlement_mismatch/access_unavailable/rules_unknown/rights_unknown/rights_prohibited/jurisdiction_mismatch/missing_market/suspended. Historical displays never eligible. `er_ppm`=net. Available vectors sum1e6; selection=sum(classes); headline binding exact. Quantize once with deterministic residual allocation; bad incoming sums reject. Proof bounds≠intervals; synthetic cannot publish as real; unknown rules have no fake hash.

[JCS/RFC8785](https://www.rfc-editor.org/rfc/rfc8785.txt): sporting hash excludes itself; pricing binds each market hash; core hash excludes views/external hash. Copy fixes bump pack only; analytical/price changes create revision+1/new ID/supersedes. Preserve lawful originals. Legacy profit probability/source clocks cannot be reinterpreted as sporting probability/quote time.

Headline:event/market,primary,calibrated%,confidence,<=40-word reason,as-of,consider/no-bet. Unavailable=>reason,not0/50%. Material risk above fold; full findings collapsed/exportable. Keyboard/focus/expanded behavior follows [W3C disclosures](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/).

Supplied [site](https://imdpicks.com/)/[selector](https://imdpicks.com/assets/index-GI_zC3mX.js) observation2026-11-29: en,fr,es,ru,ja,zh,pt,it,th,en-NG,pcm. Add hi/hi-IN; Hindi absent. Reconcile live configuration/native review; unknown locale=>labeled English. pcm needs its own catalog.

Translate labels/explanations only. Preserve IDs/contracts/odds/rationals/times/ppm/intervals/EV/confidence/verdict and source-language originals; preserve negation/uncertainty. Bind numbers, never retype. Cache `(id,revision,core_sha256,locale,catalog_version,report_pack_version)`. Critical copy missing=>complete labeled English view or withhold locale; optional missing segment may be reviewed English tagged lang=en. Switching/expanding makes zero calls.

Synthetic bound copy, p=600000, confidence low, no_bet, selection A: English “A to win. Probability:60.0%. Confidence:Low. No bet:uncertainty too high.” Hindi “A की जीत। संभावना:60.0%। भरोसे का स्तर:कम। दाँव न लगाएँ:अनिश्चितता बहुत अधिक है।” Native review pending. Same core supplies both;605500=>60.6%,−57500=>−5.8%, ties away from zero. “Injury unconfirmed” must mean neither injured nor healthy.

## 6. Historical calibration and verified-error learning

Freeze all candidate events/markets/horizons before outcomes, including abstentions, evidence vintages/rights/gaps, probabilities, prompt/parser/model/calibrator versions, locks and quotes/rules. Availability needs public-time proof. Sporting truth and book grades differ: void need not erase a scoreable outcome; draw is a class, not binary0.5. Retain retired/walkover/no-result/pending/disputed labels; append corrections/evaluation versions.

Pre-register universe, features, groups, windows, baselines, weights, calibrator and gates. Group all event snapshots/markets and shared-label series/race weekends/outrights/constituents/shared-leg combinations. Purge crossing label intervals. Proposed chronological365-day train/90-day calibration/30-day untouched test; embargo max(48h,H+L), with forecast-to-resolution H and verification lag L estimated from earlier data. Unknown bounds disable fit; longer sparse-sport windows must be chosen before outcomes. Fit preprocessing/ratings/tuning only on inner training folds, calibrator only on calibration; freeze before nonoverlapping tests. [Time splits](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html), [leakage](https://scikit-learn.org/stable/common_pitfalls.html).

Baselines:uniform,training-frequency,raw Swarm,incumbent,independent sport model. Eligible same-time de-vigged panels are matched-coverage diagnostics; closing odds only later-information diagnostics. Today's AI may know past results: “ignore outcomes” cannot establish clean replay. Reconstructed studies need vintage artifacts; promotion rests on prospective frozen predictions.

Binary Brier=mean((p−y)^2),0–1; multiclass=mean(sum_k(p_k−y_k)^2),0–2; log loss=−mean(ln p_true). Predeclared m markets/event/family get weight1/m, never outcome/stake weights. Realized p0=>infinite exact loss, serialize null+infinite:true; clipped diagnostics separately disclose epsilon/rows. [Brier](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.brier_score_loss.html), [log loss](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.log_loss.html).

Report reliability bins (including empty),mean p,frequency,groups,prevalence/sharpness,paired baseline losses,uncertainty and coverage. Slice sport/market/settlement/horizon,competition/gender/format,confidence,p-quality,source/lineup quality,version/verdict. Count candidate/probability/recommendation/label/scoreable/matched-book coverage and pending/void/exclusions. Score probability-bearing no-bets; never impute abstention p. Sparse verified labels permit descriptive scores/counts, not calibration/interval/tier claims.

Start regularized logistic/temperature calibration; select family during earlier development. [Temperature scaling](https://proceedings.mlr.press/v70/guo17a.html) is not sports validation. Candidate minimum500groups/50per class is unvalidated. Sparse fallback only a validated compatible same-sport parent; cross-sport pooling off. Otherwise raw detail/calibrated-null.

Resample whole related event/series/meeting/calendar blocks, merge overlaps. Proposed seed17,1000bootstrap replicates,95%limits; <20independent groups or unresolved dependence=>uncertainty null. Wilson bin intervals≠individual probability intervals. Separate outcome randomness,parameter uncertainty,scenario sensitivity,Monte Carlo error and logical bounds; validate coverage prospectively, no fixed bands/residual quantiles.

Review wins/losses against original-cutoff evidence: ordinary surprise, proven data/timing/rule/calculation error, later information, repeated model weakness or unknown. Preserve originals; test falsifiable fixes on later folds. Losing favorite≠defect. Proposed promotion:one challenger/scope,two untouched30-day blocks,>=500resolved groups/50per class; log-loss gain>=.01nats with paired95%upper difference<0, Brier degradation<=.005,coverage decline<=5pp,no integrity/infinite-loss failure, preregistered slice limits. Validate these thresholds; insufficient evidence retains incumbent/no-bet. Proven leakage/mapping/provenance failure immediately suspends affected output; performance rollback needs contemporaneous reference forecasts/predeclared evidence.

Batch scoring/verification within allowance; sample wins and high-loss reviews. Missing archives/rights/vintages/artifacts/budget remain gaps. `b02-calibration-qc`, crosswalk/episode-5 errata; no measured skill/profit claimed.

## 7. Integration and acceptance-test checklist

Test specification, not live integration results. All numbers/participants/books here are **synthetic**. S1: single event A–B; 2030-01-01 start18:00Z, lock/cutoff12:00; classes k1/k2=600000/400000, selections sA/sB; no-action zero stipulated only for this test. D=4/7+1=11/7, confidence low, adverse pA=.4, point floor null, joint=null. Source12:00, observed12:00:05, decision12:04:59, issue12:05, freeze12:05:01. Separate verified-live variant: source unknown, observed12:00:05, decision12:00:20, issue12:00:30 (ages15/25s). One-leg slate is a distinct fixture.

| Test | Expected result |
|---|---|
| A01 Admission |1/14 events and slate legs accepted;0/15 reject before retrieval, even if duplicates. Duplicate/equivalent legs retained, joint unavailable/duplicate_leg.|
| A02 Locks |S1 sums1e6; changed class/hash/pricing binding rejects. Material changes revise locks; price-only preserves them. Issue>=start rejects. Originals immutable.|
| A03 Clocks |Age299/300s passes,301 fails at decision or issue; spread300 passes/301 fails. Unknown unverified source time=>freshness_unknown; future/order error=>QUOTE_CLOCK_ORDER. Joint180 override rejects181.|
| A04 Rational EV |S1 point **−57143 ppm**, adverse **−371429**; p=.8 gives **257143**. Treating rounded1571429/1e6 as exact11/7 rejects.|
| A05 Comparison |Complete payout W=.46,HL=.26,V=.02,L=.26; adverse W=.43,L=.29. D1.95: EV/conservative **47000/−11500**; D2.05: **93000/31500**. With matching eligible rows/validated medium confidence: comparable_multi,2.05 best/consider. Remove first=>single_eligible/no cross-book best. Cached2.20 excluded; low confidence retains EV/no_bet.|
| A06 Payout |DNB W=.54,L=.36,push=.10,D1.72=>**28800**; adverse W=.527,L=.373=>**6440**. Point floor30000 fails/20000 passes other gates. Unknown non-action=>null EV. Home−.25,D1.90,H/draw/A=.50/.25/.25=>**75000**.|
| A07 Bounds |.600/.592 unknown dependence=>**[192000,592000]**, point/interval null. Fourteen .95=>**[300000,950000]**. Missing marginal=>all joint numerics null. Two .5 with PQD=>[250000,500000], no point/many-leg extrapolation.|
| A08 Logic |Exclusion=>0 sporting intersection, no inferred EV. Nested .35 inside .60=>.35. Registered .6×.5 independence=>.30. Conditional P(B given A)=.4=>.24; .72 with marginal .592=>.432, greater than product .3552 but below prefix .6.|
| A09 Dependence |Fair independent bits A/B,C=[A=B]: pairs independent but intersection=.25, not.125; C=[A!=B] gives0. Pairwise-only certification fails. Fourteen independent .9=>.22876792454961=>**228768 ppm**.|
| A10 Joint payout |L1 W/V/L=.50/.10/.40,D1.8; L2=.55/.05/.40,D1.6; observed exact offer2.88, void divide-out. Gross/probability:2.88/.275,1.8/.025,1.6/.055,1/.005,0/.640. Full-win **275000**, profit **355000**, no-loss **360000**, EV **−70000**. Unknown repricing/constructed offer=>null EV. Whole-slip-void rule with one void+one loss=>gross1, not0.|
| A11 PQD value |.600/.592,offer2.60: lower.3552 gives EV−.07648, upper.592 gives+.5392; no certified value.|
| A12 Evidence |New confirmed Out supersedes projection; retain both. No later XI/toss/veto/rating/odds features. Unknown/prohibited rights excluded; revocation preserves only lawful metadata.|
| A13 Scoring |S1 loss: Brier**360000**, log loss**916291 micro-nats**. p=.7/.2/.6,y=0/0/1: Brier.23/log loss.6459806598. [.5,.3,.2],second class wins: .78/1.2039728043. Sparse scores descriptive; realized p0=>infinite exact loss.|
| A14 Budget |Allowance8/minimum5/QC2: research6 sufficient. Allowance3: research1 insufficient, retain budget_gap/no_bet. QC cannot fit=>withhold. Shared scoped retrieval charged once; repeat14events with actual measured costs.|
| A15 UI/graph |Supported low-confidence headline+no_bet; nine closed panels, complete reachable records/reciprocal contradictions. Dangling/cross-event refs block report. Expansion/locale switch: zero calls; keyboard/ARIA verified later.|
| A16 Locales |11 existing+Hindi retain core/hash/IDs/600000/11/7/1.57/verdict. Critical missing copy=>labeled complete English or withheld; optional fallback tagged. Copy fix changes pack only;605500=>60.6%,−57500=>−5.8%. Preserve source language/negation.|
| A17 Sources |All140 cells resolve or explicit gap. DOC/shell/history cannot become live D. Test absent key, quota,403/451, edition, stale cache, schema change; no paid fallback.|
| A18 Sport mutations |Football qualification; basketball OT/minutes; tennis retirement; cricket toss/19.3; NFL tie/doubtful; MLB doubleheader/extras; NHL goalie/60min; MMA rounds; boxing NC; F1 DQ; esports patch/veto; rugby code; volleyball Golden Set; golf dead heat; handball aggregate; racing scratch; WTT timezone; badminton scoring; darts legs/sets; snooker concession. Mismatch blocks affected market.|

Upstream `b07-integration-tests` corrections: IT13 uses prefix; IT19 two eligible rows=multi; IT20 separates missing freshness/order; IT22 keeps calibrated low-confidence primary+no-bet; IT34 allows sparse descriptive scores, not unsupported calibration; IT38 graph failure blocks publication. Earlier S1 identities/clocks are superseded.

Release checklist: bind actual allowances/meters; establish permitted collection/retention/training/display per competition; verify current exact rules/quotes or gap handling; run prospective calibration/confidence validation; retain replayable artifacts; test every configured locale/native copy, graph and accessible UI/no-call behavior. V15 integration remains separate. These are future gates, not completed deployment checks.

## Provenance and completion record

Master=`b02-workflow`; calibration=`b02-calibration-qc`; schema=`b02-report-schema` corrected by `b05-report-crosswalk`; pricing/joint=`b05-bookmaker-comparison`,`b05-joint-probability`; directory=`b09-index`+corrected cards; tests=`b07-integration-tests`. Sport input IDs appear in §3. Earlier `root-1-01/02` summaries yield to episode-4/5 errata. Supplement/request-render findings not handed individually come from goal notes. No acceptance flag proves rights or accuracy.

Goal:49 accepted items/15batches; brief excerpts assign one card/section/audit per item with required result. No new batches. Completion JSON is embedded under the report-only output rule:

```json
{"notes":"Completed the seven-part research specification for twenty sports. Apply recorded errata; permissions, live coverage, calibration, adapter and UI evidence remain release gates. No new batches or production actions.","finish":true}
```

Local checks: size/scope/structure,citations,completion JSON,synthetic arithmetic; no certification of rights/live freshness/skill/implementation.
