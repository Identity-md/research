# IMD PICKS · 14 pre-event football forecasts

Research cutoff 2026-12-02T02:47:27Z. Report generated 2026-12-02T03:06:29Z. Times are UTC. The slip covers eight Premier League and six LaLiga fixtures.

## Slip overview

| # | Event | Primary prediction (1X2) | Probability | Confidence | Wagering verdict |
|---:|---|---|---:|---|---|
| 1 | Arsenal at Brentford | Arsenal win | 43.3% | low | No pick |
| 2 | Everton at Aston Villa | Aston Villa win | 49.2% | medium | No pick |
| 3 | Manchester United at Newcastle United | Newcastle United win | 44.8% | low | No pick |
| 4 | Leeds United at Manchester City | Manchester City win | 55.7% | medium | No pick |
| 5 | Sunderland at Liverpool | Liverpool win | 57.2% | medium | Pick · Liverpool goals 1.5 · Under |
| 6 | Nottingham Forest at Hull City | Hull City win | 39.2% | low | Pick · Match result · Hull City win |
| 7 | Crystal Palace at Chelsea | Chelsea win | 55.8% | medium | No pick |
| 8 | Brighton & Hove Albion at AFC Bournemouth | AFC Bournemouth win | 42.8% | low | No pick |
| 9 | Real Madrid at Real Sociedad | Real Madrid win | 57.6% | medium | No pick |
| 10 | Atlético Madrid at Barcelona | Barcelona win | 62.7% | medium | No pick |
| 11 | Levante at Rayo Vallecano | Rayo Vallecano win | 49.7% | medium | No pick |
| 12 | Deportivo at Racing Santander | Racing Santander win | 44.8% | low | No pick |
| 13 | Celta Vigo at Barcelona | Barcelona win | 75.6% | medium | Pick · Barcelona -2.5 / Celta Vigo +2.5 · Celta Vigo +2.5 |
| 14 | Espanyol at Alavés | Alavés win | 46.0% | medium | No pick |

The primary prediction is the leading regulation 1X2 outcome for each fixture. Some other markets have higher hit probabilities. No combined hit probability was estimated. Shared competition factors and the two Barcelona fixtures require a joint model that this analysis does not fit.

## Method and review

- The central score model fits home and away league scoring baselines plus each club’s attack and defensive concession factors. It adjusts for opponent quality and shrinks team effects toward league average. The current-season signal is 65% xG and 35% actual goals, with a 100-day half-life. Matches from the preceding top-flight season enter as a 0.25-weighted goals prior. Current league samples contain 120 Premier League and 139 LaLiga fixtures, matched to ESPN by date, opponents and score. Prior samples contain 380 fixtures per league. Coventry–Ipswich on December 1 had no matched xG row and was left out. Newly promoted clubs have a league-average prior until current top-flight results supply evidence. Cup and European results enter the context review because opponent level and lineup incentives differ.
- Independent Poisson team scores price the full-time goal markets. League first-half shares split each team’s goal rate for half-result markets. Opponent-adjusted corner counts use a negative binomial distribution with match-level overdispersion. Player models use credited goals, shots on target, estimated minutes and team xG through the cutoff. Estimates blend recent starter and substitute roles conditional on action. Scorer samples smaller than three appearances or 120 minutes are excluded. There is no out-of-sample scorer calibration, so all player scores carry weak evidence.
- The two critical passes use different evidence. The first pits opponent-adjusted goals, xG and faster recent form against the primary forecast and considers shape, tempo and availability for both sides. The second challenges the assumed score distribution with a shared pace shock, low-score dependence, and a rolling historical comparison. Ranges span the applicable model variants, tactical rate stresses and additional guard bands. They are sensitivity ranges. A medium primary confidence grade requires a 14-point lead over the next 1X2 outcome and agreement on the winner across all modeled scenarios.
- A pick requires at least moderate evidence, a central chance of 30% or higher and EV above +3.5% at the lower end of the range. One pick per fixture at most, ranked by range-floor EV among eligible selections. Half-result, player and corners models remain weak evidence. The English BTTS and home -1.5 historical miss widened those market ranges. The threshold is a conservative reporting rule, with no staking or bankroll optimization.
- Quotes are DraftKings prices displayed by ESPN at the cited access times. Break-even is 1 ÷ decimal price. EV is model probability × decimal price − 1, expressed per unit at risk conditional on action for player bets. Displayed rounding may differ from calculations on full precision. Quotes had no influence on the goal or prop probability fits. The highest-raw-EV estimate is reported even when the evidence or downside test rules out a wager. Full market settlement and outcome IDs are in the JSON.
- The roles that actually ran were Premier League and LaLiga research, statistical market models, home and away advocacy, a form and availability critique, a score-dependence and calibration critique, and final synthesis. One assistant performed the research, advocacy and synthesis and ran the statistical checks in Python. Separate specialist and reviewer agents were unavailable, so the two critical passes have methodological independence only. Every fixture has an explicit synthesis of the disagreements.

## Historical calibration

Rolling historical simulation from this season, after at least 55 earlier matches in the league. Each forecast uses data before the match date and the previous season’s goals prior. The reference multiclass Brier score uses historical league home/draw/away frequencies available at each prediction date. Lower is better. These are probability checks on past calls, with market observations often overlapping for the same match. No historical odds or match outcomes from this slip were used.

### Premier League

Overall top 1X2 46.0% forecast, 48.4% realized (n=64). Multiclass Brier 0.618, versus 0.655 for the league-frequency reference.

- Top 1X2 at 0%–45%: 41.0% forecast, 40.6% realized (n=32).
- Top 1X2 at 45%–55%: 48.5% forecast, 53.8% realized (n=26).
- Top 1X2 at 55%–65%: 59.8% forecast, 50.0% realized (n=4).
- Top 1X2 at 65%–100%: 66.6% forecast, 100.0% realized (n=2).

- BTTS yes · 54.9% forecast, 45.3% realized (n=64).
- First-half 1X2 outcomes forecast at 40% or higher · 43.5% forecast, 41.0% realized (n=78).
- Over 2.5 match goals · 52.5% forecast, 45.3% realized (n=64).
- Over 3.5 match goals · 30.5% forecast, 34.4% realized (n=64).
- Over 4.5 match goals · 15.2% forecast, 12.5% realized (n=64).
- Home -1.5 goals · 21.8% forecast, 32.8% realized (n=64).
- Team totals (over 0.5 to 3.5 pooled) · 34.3% forecast, 34.0% realized (n=512).
- Corner totals (over 7.5 to 10.5 pooled) · 52.7% forecast, 60.2% realized (n=256).

### LaLiga

Overall top 1X2 49.6% forecast, 54.9% realized (n=82). Multiclass Brier 0.584, versus 0.669 for the league-frequency reference.

- Top 1X2 at 0%–45%: 40.6% forecast, 43.3% realized (n=30).
- Top 1X2 at 45%–55%: 48.7% forecast, 51.6% realized (n=31).
- Top 1X2 at 55%–65%: 60.3% forecast, 73.3% realized (n=15).
- Top 1X2 at 65%–100%: 72.3% forecast, 83.3% realized (n=6).

- BTTS yes · 54.0% forecast, 58.5% realized (n=82).
- First-half 1X2 outcomes forecast at 40% or higher · 44.6% forecast, 46.3% realized (n=67).
- Over 2.5 match goals · 53.1% forecast, 56.1% realized (n=82).
- Over 3.5 match goals · 31.6% forecast, 30.5% realized (n=82).
- Over 4.5 match goals · 16.3% forecast, 18.3% realized (n=82).
- Home -1.5 goals · 23.9% forecast, 17.1% realized (n=82).
- Team totals (over 0.5 to 3.5 pooled) · 34.6% forecast, 34.5% realized (n=656).
- Corner totals (over 7.5 to 10.5 pooled) · 55.1% forecast, 54.3% realized (n=328).

### Shared source access

- [DraftKings soccer rules](https://sportsbook.draftkings.com/help/sport-rules/soccer) (2026-12-02T02:59:49Z)
- [DraftKings settlement guide](https://support.draftkings.com/dk/en-us/how-are-soccer-bets-settled?id=kb_article_view&sysparm_article=KB0010834) (2026-12-02T02:59:49Z)
- [Current DraftKings house rules filed with the Massachusetts Gaming Commission](https://massgaming.com/wp-content/uploads/DraftKings-House-Rules-10.7.26.pdf#page=133) (2026-12-02T03:06:23Z)

<details>
<summary>League schedules used to construct and reconcile the training sets</summary>

- [Premier League · Brighton & Hove Albion 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/331/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Brentford 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/337/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · AFC Bournemouth 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/349/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · Leeds United 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/357/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · Arsenal 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/359/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Manchester United 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/360/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Newcastle United 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/361/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · Aston Villa 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/362/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Chelsea 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/363/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · Liverpool 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/364/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Sunderland 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/366/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · Tottenham Hotspur 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/367/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Everton 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/368/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · Fulham 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/370/schedule?season=2025) (2026-12-02T02:48:31Z)
- [Premier League · West Ham United 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/371/schedule?season=2025) (2026-12-02T02:51:19Z)
- [Premier League · Burnley 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/379/schedule?season=2025) (2026-12-02T02:51:19Z)
- [Premier League · Wolverhampton Wanderers 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/380/schedule?season=2025) (2026-12-02T02:51:19Z)
- [Premier League · Manchester City 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/382/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Crystal Palace 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/384/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Nottingham Forest 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/393/schedule?season=2025) (2026-12-02T02:48:32Z)
- [Premier League · Hull City 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/306/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Brighton & Hove Albion 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/331/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Brentford 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/337/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · AFC Bournemouth 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/349/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Leeds United 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/357/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Arsenal 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/359/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Manchester United 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/360/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Newcastle United 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/361/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Aston Villa 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/362/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Chelsea 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/363/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Liverpool 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/364/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Sunderland 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/366/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Tottenham Hotspur 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/367/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Everton 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/368/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Fulham 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/370/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Ipswich Town 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/373/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Manchester City 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/382/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Crystal Palace 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/384/schedule?season=2026) (2026-12-02T02:48:32Z)
- [Premier League · Coventry City 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/388/schedule?season=2026) (2026-12-02T02:48:31Z)
- [Premier League · Nottingham Forest 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/teams/393/schedule?season=2026) (2026-12-02T02:48:32Z)
- [LaLiga · Rayo Vallecano 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/101/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Villarreal 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/102/schedule?season=2025) (2026-12-02T02:48:32Z)
- [LaLiga · Atlético Madrid 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/1068/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Levante 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/1538/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Sevilla 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/243/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Real Betis 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/244/schedule?season=2025) (2026-12-02T02:48:34Z)
- [LaLiga · Getafe 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/2922/schedule?season=2025) (2026-12-02T02:48:34Z)
- [LaLiga · Elche 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/3751/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Barcelona 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/83/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Mallorca 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/84/schedule?season=2025) (2026-12-02T02:51:19Z)
- [LaLiga · Celta Vigo 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/85/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Real Madrid 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/86/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Espanyol 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/88/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Real Sociedad 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/89/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Real Oviedo 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/92/schedule?season=2025) (2026-12-02T02:51:19Z)
- [LaLiga · Athletic Club 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/93/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Valencia 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/94/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Alavés 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/96/schedule?season=2025) (2026-12-02T02:48:33Z)
- [LaLiga · Osasuna 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/97/schedule?season=2025) (2026-12-02T02:48:34Z)
- [LaLiga · Girona 2025–26](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/9812/schedule?season=2025) (2026-12-02T02:51:19Z)
- [LaLiga · Rayo Vallecano 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/101/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Villarreal 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/102/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Atlético Madrid 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/1068/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Levante 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/1538/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Sevilla 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/243/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Real Betis 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/244/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Getafe 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/2922/schedule?season=2026) (2026-12-02T02:48:34Z)
- [LaLiga · Elche 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/3751/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Barcelona 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/83/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Celta Vigo 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/85/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Real Madrid 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/86/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Racing Santander 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/87/schedule?season=2026) (2026-12-02T02:48:34Z)
- [LaLiga · Espanyol 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/88/schedule?season=2026) (2026-12-02T02:48:32Z)
- [LaLiga · Real Sociedad 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/89/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Deportivo 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/90/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Athletic Club 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/93/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Valencia 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/94/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Alavés 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/96/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Osasuna 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/97/schedule?season=2026) (2026-12-02T02:48:33Z)
- [LaLiga · Málaga 2026–27](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/teams/99/schedule?season=2026) (2026-12-02T02:48:32Z)

</details>

## 1. Arsenal at Brentford

Premier League · 02 Dec 20:15 UTC · Gtech Community Stadium · ESPN 401878750

**Primary prediction** · Match result (1X2), **Arsenal win at 43.3%**, low confidence (range 28.3%–51.4%). Arsenal’s stronger season-long chance suppression travels. Brentford face a step up from their two recent opponents and lose both senior centre-forward options.

**Most probable match winner** · Arsenal. The table below includes the draw.

**Highest probability among priced lines** · Brentford goals 2.5 · Under (89.2%, 1.065, EV -5.0%). **Best estimated value across priced lines** · Match result · Brentford win (30.3%, 3.750, EV +13.7%). Evidence moderate, range 21.7%–46.7%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Brentford beat Everton and Manchester United 4–0. Arsenal drew 2–2 with City and had a Champions League match in the same week. Keith Andrews ruled out Callum Wilson and confirmed Igor Thiago’s ban. The league reported that Mikel Arteta would serve a touchline ban and that Declan Rice’s availability was in doubt. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) [Source 3](https://www.premierleague.com/en/news/4777576/arsenal-njury-update-will-rice-will-play-against-brentford) [Source 4](https://www.brentfordfc.com/en/news/first-team-callum-wilson-injury-update-brentford-v-arsenal-premier-league-02-12-2026) [Source 5](https://www.premierleague.com/es/news/4777612/what-we-learned-from-the-weekends-matches)
- **Home case** · Brentford have extra recovery and can use direct play and dead balls to avoid playing through Arsenal’s midfield. Arsenal’s recent draws leave room for a home result.
- **Away case** · Arsenal’s stronger season-long chance suppression travels. Brentford face a step up from their two recent opponents and lose both senior centre-forward options.
- **Context and form challenge** · A current-season, faster-decay fit reverses the favorite. The two 4–0 wins are a real signal but less persuasive as a forecast against the best defense in this sample. Test a reduced Brentford attack with its striker absences and a separate stronger-home form case.
- **Score model challenge** · The shared-pace score stress gives Arsenal win 43.0%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 43.0% and hit 8/15. Small sample and probability-matched only.
- **Consensus** · Blended Arsenal win 43.3% / xG-led Arsenal win 44.1% / Goals-led Arsenal win 39.2% / Rapid current season Brentford win 43.2%. The alternative fits disagree about the leading result. Arsenal win is the leading 1X2 result at 43.3%. Arsenal’s stronger season-long chance suppression travels. Brentford face a step up from their two recent opponents and lose both senior centre-forward options. The alternative fits disagree about the leading result. The largest raw EV is Match result, Brentford win at +13.7%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Brentford | 12 MP, GF/GA 2.00/0.92, xG/xGA 1.64/1.45 | GF/GA 2.20/0.60, xG/xGA 1.60/1.43 | 46% possession, SoT for/against 3.9/4.5, corners for/against 4.2/5.0 | 101 hours from Premier League kickoff on 28 Nov 15:00 UTC. Prior eight days include 1 completed or scheduled matches, with away venues in Manchester, England. Next scheduled kickoff is 72 hours later (Premier League). |
| Arsenal | 12 MP, GF/GA 1.58/0.75, xG/xGA 1.63/0.87 | GF/GA 1.60/0.80, xG/xGA 1.52/0.97 | 60% possession, SoT for/against 4.8/2.8, corners for/against 5.4/4.2 | 76 hours from Premier League kickoff on 29 Nov 16:30 UTC. Prior eight days include 1 completed or scheduled matches, all at home. Next scheduled kickoff is 92 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 12 Feb 2026 Brentford 1–1 Arsenal. 03 Dec 2025 Arsenal 2–0 Brentford.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Brentford** (4-2-3-1) · Caoimhín Kelleher, Sepp van den Berg, Kristoffer Ajer, Keane Lewis-Potter, Michael Kayode, Mikkel Damsgaard, Vitaly Janelt, Mamadou Sangare, Callum Wilson (out), Jaidon Anthony, Dango Ouattara. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879226)
- **Arsenal** (4-2-3-1) · David Raya, Gabriel Magalhães, Ezri Konsa, Riccardo Calafiori, Jurriën Timber, Martin Ødegaard, Mikel Merino, Bruno Guimarães, Kai Havertz, Christos Tzolis, Noni Madueke. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878753)

**Weather** · 9°C near kickoff, 0.2 mm of precipitation and 26 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=51.49&longitude=-0.29&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Callum Wilson (reported unavailable) · Max Dowman (fewer than 120 observed minutes).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Brentford win | 30.3% (21.7%–46.7%) | 3.750 | 26.7% | +13.7% |
|  | Draw | 26.4% (20.6%–32.1%) | 3.600 | 27.8% | -5.1% |
|  | Arsenal win | 43.3% (28.3%–51.4%) | 2.000 | 50.0% | -13.4% |
| Match goals 2.5 | Over | 47.0% (35.5%–58.0%) | 1.800 | 55.6% | -15.4% |
|  | Under | 53.0% (42.0%–64.5%) | 2.000 | 50.0% | +6.0% |
| Brentford +0.5 / Arsenal -0.5 | Brentford +0.5 | 56.7% (48.6%–71.7%) | 1.800 | 55.6% | +2.0% |
|  | Arsenal -0.5 | 43.3% (28.3%–51.4%) | 1.909 | 52.4% | -17.3% |
| Both teams to score | Yes | 51.5% (36.8%–65.6%) | 1.667 | 60.0% | -14.2% |
|  | No | 48.5% (34.4%–63.2%) | 2.200 | 45.5% | +6.7% |
| First-half result | Brentford win | 28.0% (19.3%–41.5%) | 3.850 | 26.0% | +7.7% |
|  | Draw | 45.0% (37.1%–53.0%) | 2.250 | 44.4% | +1.1% |
|  | Arsenal win | 27.1% (17.0%–33.5%) | 2.500 | 40.0% | -32.3% |
| Second-half result | Brentford win | 23.4% (15.2%–36.8%) | 3.600 | 27.8% | -15.8% |
|  | Draw | 36.3% (29.4%–43.7%) | 2.450 | 40.8% | -11.1% |
|  | Arsenal win | 40.3% (27.9%–47.4%) | 2.300 | 43.5% | -7.3% |
| Brentford goals 0.5 | Over | 68.0% (57.7%–81.8%) | 1.372 | 72.9% | -6.7% |
|  | Under | 32.0% (18.2%–42.3%) | 2.790 | 35.8% | -10.7% |
| Brentford goals 1.5 | Over | 31.5% (20.9%–48.6%) | 2.790 | 35.8% | -12.0% |
|  | Under | 68.5% (51.4%–79.1%) | 1.370 | 73.0% | -6.2% |
| Brentford goals 2.5 | Over | 10.8% (3.6%–23.3%) | 6.750 | 14.8% | -27.3% |
|  | Under | 89.2% (76.7%–96.4%) | 1.065 | 93.9% | -5.0% |
| Arsenal goals 0.5 | Over | 75.7% (67.7%–83.0%) | 1.171 | 85.4% | -11.4% |
|  | Under | 24.3% (17.0%–32.3%) | 4.290 | 23.3% | +4.2% |
| Arsenal goals 1.5 | Over | 41.3% (31.9%–50.5%) | 1.877 | 53.3% | -22.4% |
|  | Under | 58.7% (49.5%–68.1%) | 1.800 | 55.6% | +5.6% |
| Arsenal goals 2.5 | Over | 17.0% (9.5%–24.8%) | 3.740 | 26.7% | -36.4% |
|  | Under | 83.0% (75.2%–90.5%) | 1.220 | 82.0% | +1.2% |
| Match corners 7.5 | Over | 70.7% (50.2%–87.6%) | 1.294 | 77.3% | -8.5% |
|  | Under | 29.3% (12.4%–49.8%) | 3.300 | 30.3% | -3.4% |
| Match corners 8.5 | Over | 59.1% (38.0%–78.2%) | 1.513 | 66.1% | -10.7% |
|  | Under | 40.9% (21.8%–62.0%) | 2.400 | 41.7% | -1.7% |
| Match corners 9.5 | Over | 47.1% (26.2%–67.3%) | 1.909 | 52.4% | -10.2% |
|  | Under | 52.9% (32.7%–73.8%) | 1.800 | 55.6% | -4.7% |
| Brentford corners 4.5 | Over | 47.2% (30.8%–63.0%) | 2.150 | 46.5% | +1.4% |
|  | Under | 52.8% (37.0%–69.2%) | 1.606 | 62.3% | -15.1% |
| Arsenal corners 5.5 | Over | 37.4% (21.2%–53.6%) | 2.100 | 47.6% | -21.5% |
|  | Under | 62.6% (46.4%–78.8%) | 1.667 | 60.0% | +4.3% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Kai Havertz — first goalscorer | Yes | 8.9% (2.8%–15.3%) | 8.000 | 12.5% | -29.2% |
|  | No (model complement) | 91.1% (84.7%–97.2%) | — | — | — |
| Kai Havertz — anytime scorer | Yes | 19.7% (7.8%–31.2%) | 3.250 | 30.8% | -36.1% |
|  | No (model complement) | 80.3% (68.8%–92.2%) | — | — | — |
| Kai Havertz — two or more goals | Yes | 2.2% (0.0%–7.2%) | 17.000 | 5.9% | -62.2% |
|  | No (model complement) | 97.8% (92.8%–100.0%) | — | — | — |
| Noni Madueke — first goalscorer | Yes | 7.5% (2.0%–13.1%) | 9.000 | 11.1% | -32.6% |
|  | No (model complement) | 92.5% (86.9%–98.0%) | — | — | — |
| Noni Madueke — anytime scorer | Yes | 17.5% (6.6%–27.4%) | 3.650 | 27.4% | -36.0% |
|  | No (model complement) | 82.5% (72.6%–93.4%) | — | — | — |
| Noni Madueke — two or more goals | Yes | 1.7% (0.0%–6.0%) | 21.000 | 4.8% | -63.8% |
|  | No (model complement) | 98.3% (94.0%–100.0%) | — | — | — |
| Kevin Schade — first goalscorer | Yes | 8.2% (2.4%–14.3%) | 9.500 | 10.5% | -22.1% |
|  | No (model complement) | 91.8% (85.7%–97.6%) | — | — | — |
| Kevin Schade — anytime scorer | Yes | 14.8% (4.6%–24.8%) | 3.850 | 26.0% | -43.1% |
|  | No (model complement) | 85.2% (75.2%–95.4%) | — | — | — |
| Kevin Schade — two or more goals | Yes | 1.3% (0.0%–5.4%) | 23.000 | 4.3% | -69.6% |
|  | No (model complement) | 98.7% (94.6%–100.0%) | — | — | — |
| Bruno Guimarães — first goalscorer | Yes | 6.7% (1.3%–12.4%) | 10.000 | 10.0% | -33.2% |
|  | No (model complement) | 93.3% (87.6%–98.7%) | — | — | — |
| Bruno Guimarães — anytime scorer | Yes | 13.2% (3.5%–23.5%) | 4.000 | 25.0% | -47.2% |
|  | No (model complement) | 86.8% (76.5%–96.5%) | — | — | — |
| Bruno Guimarães — two or more goals | Yes | 1.0% (0.0%–5.0%) | 26.000 | 3.8% | -73.3% |
|  | No (model complement) | 99.0% (95.0%–100.0%) | — | — | — |
| Jaidon Anthony — first goalscorer | Yes | 3.6% (0.0%–7.7%) | 11.000 | 9.1% | -60.7% |
|  | No (model complement) | 96.4% (92.3%–100.0%) | — | — | — |
| Jaidon Anthony — anytime scorer | Yes | 6.5% (0.6%–12.9%) | 4.400 | 22.7% | -71.4% |
|  | No (model complement) | 93.5% (87.1%–99.4%) | — | — | — |
| Jaidon Anthony — two or more goals | Yes | 0.3% (0.0%–3.1%) | 29.000 | 3.4% | -92.7% |
|  | No (model complement) | 99.7% (96.9%–100.0%) | — | — | — |
| Eberechi Eze — first goalscorer | Yes | 5.1% (0.2%–10.5%) | 12.000 | 8.3% | -38.8% |
|  | No (model complement) | 94.9% (89.5%–99.8%) | — | — | — |
| Eberechi Eze — anytime scorer | Yes | 7.8% (0.1%–17.0%) | 5.000 | 20.0% | -60.8% |
|  | No (model complement) | 92.2% (83.0%–99.9%) | — | — | — |
| Eberechi Eze — two or more goals | Yes | 0.4% (0.0%–3.7%) | 36.000 | 2.8% | -85.7% |
|  | No (model complement) | 99.6% (96.3%–100.0%) | — | — | — |
| Christos Tzolis — first goalscorer | Yes | 2.7% (0.0%–6.6%) | 12.000 | 8.3% | -67.5% |
|  | No (model complement) | 97.3% (93.4%–100.0%) | — | — | — |
| Christos Tzolis — anytime scorer | Yes | 5.7% (0.2%–12.0%) | 5.000 | 20.0% | -71.7% |
|  | No (model complement) | 94.3% (88.0%–99.8%) | — | — | — |
| Christos Tzolis — two or more goals | Yes | 0.2% (0.0%–3.0%) | 36.000 | 2.8% | -93.4% |
|  | No (model complement) | 99.8% (97.0%–100.0%) | — | — | — |
| Kai Havertz — score in both halves | Yes | 1.1% (0.0%–4.8%) | 29.000 | 3.4% | -68.6% |
|  | No (model complement) | 98.9% (95.2%–100.0%) | — | — | — |
| Kevin Schade — score in both halves | Yes | 0.6% (0.0%–3.8%) | 36.000 | 2.8% | -79.0% |
|  | No (model complement) | 99.4% (96.2%–100.0%) | — | — | — |
| Noni Madueke — score in both halves | Yes | 0.8% (0.0%–4.1%) | 36.000 | 2.8% | -71.5% |
|  | No (model complement) | 99.2% (95.9%–100.0%) | — | — | — |
| Bruno Guimarães — score in both halves | Yes | 0.5% (0.0%–3.6%) | 41.000 | 2.4% | -81.3% |
|  | No (model complement) | 99.5% (96.4%–100.0%) | — | — | — |
| Jaidon Anthony — score in both halves | Yes | 0.1% (0.0%–2.8%) | 46.000 | 2.2% | -94.6% |
|  | No (model complement) | 99.9% (97.2%–100.0%) | — | — | — |
| Mikel Merino — score in both halves | Yes | 0.0% (0.0%–2.6%) | 61.000 | 1.6% | -98.2% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Eberechi Eze — score in both halves | Yes | 0.1% (0.0%–2.9%) | 61.000 | 1.6% | -92.4% |
|  | No (model complement) | 99.9% (97.1%–100.0%) | — | — | — |
| Christos Tzolis — score in both halves | Yes | 0.1% (0.0%–2.7%) | 61.000 | 1.6% | -94.8% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Dango Ouattara — score in both halves | Yes | 0.1% (0.0%–2.7%) | 81.000 | 1.2% | -94.5% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Keane Lewis-Potter — score in both halves | Yes | 0.5% (0.0%–3.8%) | 91.000 | 1.1% | -50.4% |
|  | No (model complement) | 99.5% (96.2%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878750) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401878750) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=51.49&longitude=-0.29&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) (2026-12-02T02:59:49Z) · [Source 3](https://www.premierleague.com/en/news/4777576/arsenal-njury-update-will-rice-will-play-against-brentford) (2026-12-02T02:59:49Z) · [Source 4](https://www.brentfordfc.com/en/news/first-team-callum-wilson-injury-update-brentford-v-arsenal-premier-league-02-12-2026) (2026-12-02T02:59:48Z) · [Source 5](https://www.premierleague.com/es/news/4777612/what-we-learned-from-the-weekends-matches) (2026-12-02T02:59:49Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/337/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/337/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/359/schedule?season=2026) (2026-12-02T02:48:34Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/359/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878753](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878753) (2026-12-02T02:49:19Z)
- [ESPN box score 401878760](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878760) (2026-12-02T02:49:24Z)
- [ESPN box score 401878766](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878766) (2026-12-02T02:49:24Z)
- [ESPN box score 401878768](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878768) (2026-12-02T02:49:26Z)
- [ESPN box score 401878769](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878769) (2026-12-02T02:49:22Z)
- [ESPN box score 401878776](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878776) (2026-12-02T02:49:24Z)
- [ESPN box score 401878779](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878779) (2026-12-02T02:49:20Z)
- [ESPN box score 401879226](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879226) (2026-12-02T02:49:23Z)
- [ESPN box score 401879232](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879232) (2026-12-02T02:49:21Z)
- [ESPN box score 401879237](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879237) (2026-12-02T02:49:24Z)
- [ESPN box score 401879244](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879244) (2026-12-02T02:49:24Z)
- [ESPN box score 401879246](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879246) (2026-12-02T02:49:26Z)
- [ESPN box score 401879249](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879249) (2026-12-02T02:49:22Z)
- [ESPN box score 401879262](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879262) (2026-12-02T02:49:24Z)
- [ESPN box score 401879268](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879268) (2026-12-02T02:49:26Z)
- [ESPN box score 401879274](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879274) (2026-12-02T02:49:25Z)
- [ESPN box score 401879275](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879275) (2026-12-02T02:49:24Z)
- [ESPN box score 401879285](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879285) (2026-12-02T02:49:24Z)
- [ESPN box score 401879292](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879292) (2026-12-02T02:49:25Z)
- [ESPN box score 401879295](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879295) (2026-12-02T02:49:26Z)
- [ESPN box score 401879301](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879301) (2026-12-02T02:49:26Z)
- [ESPN box score 401879311](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879311) (2026-12-02T02:49:20Z)
- [ESPN box score 401879315](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879315) (2026-12-02T02:49:24Z)
- [ESPN box score 401879321](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879321) (2026-12-02T02:49:24Z)

</details>

## 2. Everton at Aston Villa

Premier League · 02 Dec 20:15 UTC · Villa Park · ESPN 401878751

**Primary prediction** · Match result (1X2), **Aston Villa win at 49.2%**, medium confidence (range 39.8%–57.6%). Villa’s territorial edge and Everton’s weakened central defense give Emery’s side routes to sustained pressure and the first goal at Villa Park.

**Most probable match winner** · Aston Villa. The table below includes the draw.

**Highest probability among priced lines** · Everton goals 2.5 · Under (90.1%, 1.078, EV -2.9%). **Best estimated value across priced lines** · Match corners 8.5 · Under (38.6%, 2.750, EV +6.3%). Evidence weak, range 19.7%–59.8%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Villa drew 2–2 at Ipswich after losing at Galatasaray. Everton drew 1–1 with Liverpool after the 4–0 loss at Brentford. Unai Emery ruled out Matteo Ruggeri and Amadou Onana. David Moyes ruled out Christian Nørgaard, and James Tarkowski remains suspended. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.avfc.co.uk/news/2026/december/01/prematch-team-news-for-everton-encounter/) [Source 3](https://www.evertonfc.com/news/2026/december/01/watch-moyes--press-conference--1-30pm-gmt----follow-live-blog/)
- **Home case** · Villa’s territorial edge and Everton’s weakened central defense give Emery’s side routes to sustained pressure and the first goal at Villa Park.
- **Away case** · Everton’s low-possession setup can keep the score close. Liverpool were unable to turn their derby into a win. Villa had a European trip last week and four straight league draws.
- **Context and form challenge** · A first goal changes the likely game script. Villa’s tendency to control territory and their run of draws are compatible with a home plurality below 50%. The claim of a recurring December boost adds little independent evidence.
- **Score model challenge** · The shared-pace score stress gives Aston Villa win 48.9%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 48.4% and hit 9/15. Small sample and probability-matched only.
- **Consensus** · Blended Aston Villa win 49.2% / xG-led Aston Villa win 50.7% / Goals-led Aston Villa win 48.5% / Rapid current season Aston Villa win 51.5%. The xG-led, goals-led and rapid-form fits keep the same leading result. Aston Villa win is the leading 1X2 result at 49.2%. Villa’s territorial edge and Everton’s weakened central defense give Emery’s side routes to sustained pressure and the first goal at Villa Park. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match corners 8.5, Under at +6.3%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Aston Villa | 12 MP, GF/GA 1.33/1.58, xG/xGA 1.41/1.64 | GF/GA 1.80/1.60, xG/xGA 1.71/1.69 | 50% possession, SoT for/against 4.0/4.8, corners for/against 4.0/4.8 | 99 hours from Premier League kickoff on 28 Nov 17:30 UTC. Prior eight days include 1 completed or scheduled matches, with away venues in Ipswich, England. Next scheduled kickoff is 67 hours later (Premier League). |
| Everton | 12 MP, GF/GA 1.08/1.25, xG/xGA 1.22/1.56 | GF/GA 1.00/1.60, xG/xGA 1.03/1.80 | 45% possession, SoT for/against 4.7/4.2, corners for/against 4.5/5.8 | 80 hours from Premier League kickoff on 29 Nov 12:00 UTC. Prior eight days include 1 completed or scheduled matches, all at home. Next scheduled kickoff is 90 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 18 Jan 2026 Aston Villa 0–1 Everton. 13 Sep 2025 Everton 0–0 Aston Villa.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Aston Villa** (4-2-3-1) · Zion Suzuki, Pau Torres, Victor Lindelöf, Ian Maatsen, Taylor Harwood-Bellis, John McGinn, João Gomes, Boubacar Kamara, Nicolas Jackson, Johan Manzambi, Alysson. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878752)
- **Everton** (4-2-3-1) · Jordan Pickford, Jarrad Branthwaite, Michael Keane, Vitaliy Mykolenko, Jake O'Brien, Kiernan Dewsbury-Hall, James Garner, Hayden Hackney, Thierno Barry, Jack Grealish, Tyler Dibling. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879229)

**Weather** · 5°C near kickoff, 0.0 mm of precipitation and 20 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=52.51&longitude=-1.88&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Alejandro Garnacho (fewer than 120 observed minutes) · Assists (no verified quote on the ESPN DraftKings board) · Braiden Graham (fewer than three usable appearances for this club) · Brian Madjo (fewer than 120 observed minutes) · Tammy Abraham (fewer than 120 observed minutes).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Aston Villa win | 49.2% (39.8%–57.6%) | 1.952 | 51.2% | -3.9% |
|  | Draw | 24.8% (19.2%–30.5%) | 3.700 | 27.0% | -8.1% |
|  | Everton win | 26.0% (19.0%–34.2%) | 3.800 | 26.3% | -1.3% |
| Match goals 2.5 | Over | 50.7% (39.0%–61.8%) | 1.741 | 57.4% | -11.7% |
|  | Under | 49.3% (38.2%–61.0%) | 2.100 | 47.6% | +3.4% |
| Aston Villa -0.5 / Everton +0.5 | Aston Villa -0.5 | 49.2% (39.8%–57.6%) | 1.870 | 53.5% | -8.0% |
|  | Everton +0.5 | 50.8% (42.4%–60.2%) | 1.833 | 54.5% | -6.9% |
| Both teams to score | Yes | 53.3% (38.6%–67.3%) | 1.625 | 61.5% | -13.4% |
|  | No | 46.7% (32.7%–61.4%) | 2.250 | 44.4% | +5.2% |
| First-half result | Aston Villa win | 40.5% (32.1%–48.4%) | 2.450 | 40.8% | -0.8% |
|  | Draw | 41.5% (34.1%–49.4%) | 2.200 | 45.5% | -8.7% |
|  | Everton win | 18.0% (11.9%–24.8%) | 4.000 | 25.0% | -27.9% |
| Second-half result | Aston Villa win | 36.5% (27.9%–44.6%) | 2.200 | 45.5% | -19.6% |
|  | Draw | 36.0% (29.2%–43.4%) | 2.550 | 39.2% | -8.1% |
|  | Everton win | 27.4% (20.5%–35.3%) | 3.700 | 27.0% | +1.5% |
| Aston Villa goals 0.5 | Over | 80.0% (72.2%–87.0%) | 1.154 | 86.7% | -7.7% |
|  | Under | 20.0% (13.0%–27.8%) | 4.540 | 22.0% | -9.0% |
| Aston Villa goals 1.5 | Over | 47.7% (37.8%–57.2%) | 1.800 | 55.6% | -14.1% |
|  | Under | 52.3% (42.8%–62.2%) | 1.877 | 53.3% | -1.9% |
| Aston Villa goals 2.5 | Over | 21.8% (13.5%–30.4%) | 3.550 | 28.2% | -22.4% |
|  | Under | 78.2% (69.6%–86.5%) | 1.241 | 80.6% | -3.0% |
| Everton goals 0.5 | Over | 66.6% (58.4%–74.2%) | 1.345 | 74.4% | -10.4% |
|  | Under | 33.4% (25.8%–41.6%) | 2.910 | 34.4% | -2.9% |
| Everton goals 1.5 | Over | 30.0% (21.7%–38.3%) | 2.650 | 37.7% | -20.5% |
|  | Under | 70.0% (61.7%–78.3%) | 1.408 | 71.0% | -1.4% |
| Everton goals 2.5 | Over | 9.9% (3.9%–16.2%) | 6.240 | 16.0% | -38.2% |
|  | Under | 90.1% (83.8%–96.1%) | 1.078 | 92.8% | -2.9% |
| Match corners 8.5 | Over | 61.4% (40.2%–80.3%) | 1.400 | 71.4% | -14.1% |
|  | Under | 38.6% (19.7%–59.8%) | 2.750 | 36.4% | +6.3% |
| Match corners 9.5 | Over | 49.5% (28.4%–69.8%) | 1.667 | 60.0% | -17.5% |
|  | Under | 50.5% (30.2%–71.6%) | 2.100 | 47.6% | +6.1% |
| Match corners 10.5 | Over | 38.1% (18.0%–58.4%) | 2.150 | 46.5% | -18.0% |
|  | Under | 61.9% (41.6%–82.0%) | 1.625 | 61.5% | +0.6% |
| Aston Villa corners 5.5 | Over | 45.5% (28.2%–62.4%) | 1.769 | 56.5% | -19.5% |
|  | Under | 54.5% (37.6%–71.8%) | 1.909 | 52.4% | +4.1% |
| Everton corners 4.5 | Over | 42.0% (26.2%–57.6%) | 2.100 | 47.6% | -11.8% |
|  | Under | 58.0% (42.4%–73.8%) | 1.667 | 60.0% | -3.3% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Nicolas Jackson — first goalscorer | Yes | 16.1% (7.4%–25.5%) | 4.300 | 23.3% | -30.9% |
|  | No (model complement) | 83.9% (74.5%–92.6%) | — | — | — |
| Nicolas Jackson — anytime scorer | Yes | 33.2% (17.1%–48.1%) | 1.952 | 51.2% | -35.3% |
|  | No (model complement) | 66.8% (51.9%–82.9%) | — | — | — |
| Nicolas Jackson — two or more goals | Yes | 6.3% (0.0%–15.1%) | 6.000 | 16.7% | -61.9% |
|  | No (model complement) | 93.7% (84.9%–100.0%) | — | — | — |
| Thierno Barry — first goalscorer | Yes | 11.6% (4.5%–19.0%) | 6.500 | 15.4% | -24.9% |
|  | No (model complement) | 88.4% (81.0%–95.5%) | — | — | — |
| Thierno Barry — anytime scorer | Yes | 28.5% (13.6%–41.8%) | 2.650 | 37.7% | -24.5% |
|  | No (model complement) | 71.5% (58.2%–86.4%) | — | — | — |
| Thierno Barry — two or more goals | Yes | 4.6% (0.0%–11.5%) | 11.000 | 9.1% | -49.7% |
|  | No (model complement) | 95.4% (88.5%–100.0%) | — | — | — |
| Johan Manzambi — first goalscorer | Yes | 8.4% (2.6%–14.7%) | 9.000 | 11.1% | -24.2% |
|  | No (model complement) | 91.6% (85.3%–97.4%) | — | — | — |
| Johan Manzambi — anytime scorer | Yes | 17.2% (6.8%–28.7%) | 3.550 | 28.2% | -38.9% |
|  | No (model complement) | 82.8% (71.3%–93.2%) | — | — | — |
| Johan Manzambi — two or more goals | Yes | 1.6% (0.0%–6.4%) | 20.000 | 5.0% | -67.0% |
|  | No (model complement) | 98.4% (93.6%–100.0%) | — | — | — |
| Brennan Johnson — first goalscorer | Yes | 1.4% (0.0%–4.7%) | 10.500 | 9.5% | -85.2% |
|  | No (model complement) | 98.6% (95.3%–100.0%) | — | — | — |
| Brennan Johnson — anytime scorer | Yes | 1.8% (0.0%–6.3%) | 4.100 | 24.4% | -92.7% |
|  | No (model complement) | 98.2% (93.7%–100.0%) | — | — | — |
| Brennan Johnson — two or more goals | Yes | 0.0% (0.0%–2.6%) | 26.000 | 3.8% | -99.3% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Ross Barkley — first goalscorer | Yes | 4.0% (0.0%–8.5%) | 11.000 | 9.1% | -56.0% |
|  | No (model complement) | 96.0% (91.5%–100.0%) | — | — | — |
| Ross Barkley — anytime scorer | Yes | 4.0% (0.0%–10.8%) | 4.200 | 23.8% | -83.1% |
|  | No (model complement) | 96.0% (89.2%–100.0%) | — | — | — |
| Ross Barkley — two or more goals | Yes | 0.2% (0.0%–3.0%) | 26.000 | 3.8% | -96.1% |
|  | No (model complement) | 99.8% (97.0%–100.0%) | — | — | — |
| John McGinn — first goalscorer | Yes | 6.8% (1.6%–12.2%) | 11.000 | 9.1% | -25.7% |
|  | No (model complement) | 93.2% (87.8%–98.4%) | — | — | — |
| John McGinn — anytime scorer | Yes | 14.0% (4.7%–23.6%) | 4.400 | 22.7% | -38.4% |
|  | No (model complement) | 86.0% (76.4%–95.3%) | — | — | — |
| John McGinn — two or more goals | Yes | 1.1% (0.0%–5.0%) | 29.000 | 3.4% | -67.9% |
|  | No (model complement) | 98.9% (95.0%–100.0%) | — | — | — |
| Nicolas Jackson — score in both halves | Yes | 3.3% (0.0%–9.4%) | 10.500 | 9.5% | -65.2% |
|  | No (model complement) | 96.7% (90.6%–100.0%) | — | — | — |
| Thierno Barry — score in both halves | Yes | 2.3% (0.0%–7.1%) | 19.000 | 5.3% | -56.4% |
|  | No (model complement) | 97.7% (92.9%–100.0%) | — | — | — |
| Johan Manzambi — score in both halves | Yes | 0.8% (0.0%–4.5%) | 31.000 | 3.2% | -75.1% |
|  | No (model complement) | 99.2% (95.5%–100.0%) | — | — | — |
| Brennan Johnson — score in both halves | Yes | 0.0% (0.0%–2.5%) | 41.000 | 2.4% | -99.5% |
|  | No (model complement) | 100.0% (97.5%–100.0%) | — | — | — |
| Ross Barkley — score in both halves | Yes | 0.1% (0.0%–2.7%) | 46.000 | 2.2% | -97.2% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| John McGinn — score in both halves | Yes | 0.5% (0.0%–3.7%) | 51.000 | 2.0% | -73.2% |
|  | No (model complement) | 99.5% (96.3%–100.0%) | — | — | — |
| Ibrahim Mbaye — score in both halves | Yes | 0.0% (0.0%–2.5%) | 51.000 | 2.0% | -100.0% |
|  | No (model complement) | 100.0% (97.5%–100.0%) | — | — | — |
| George Hemmings — score in both halves | Yes | 0.1% (0.0%–2.7%) | 81.000 | 1.2% | -93.4% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878751) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401878751) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=52.51&longitude=-1.88&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.avfc.co.uk/news/2026/december/01/prematch-team-news-for-everton-encounter/) (2026-12-02T02:59:48Z) · [Source 3](https://www.evertonfc.com/news/2026/december/01/watch-moyes--press-conference--1-30pm-gmt----follow-live-blog/) (2026-12-02T02:59:48Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/362/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/362/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/368/schedule?season=2026) (2026-12-02T02:48:34Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/368/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878752](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878752) (2026-12-02T02:49:26Z)
- [ESPN box score 401878756](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878756) (2026-12-02T02:49:20Z)
- [ESPN box score 401878762](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878762) (2026-12-02T02:49:21Z)
- [ESPN box score 401878768](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878768) (2026-12-02T02:49:26Z)
- [ESPN box score 401878771](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878771) (2026-12-02T02:49:26Z)
- [ESPN box score 401878774](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878774) (2026-12-02T02:49:24Z)
- [ESPN box score 401878776](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878776) (2026-12-02T02:49:24Z)
- [ESPN box score 401878778](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878778) (2026-12-02T02:49:26Z)
- [ESPN box score 401878781](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878781) (2026-12-02T02:49:25Z)
- [ESPN box score 401879229](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879229) (2026-12-02T02:49:26Z)
- [ESPN box score 401879237](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879237) (2026-12-02T02:49:24Z)
- [ESPN box score 401879240](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879240) (2026-12-02T02:49:23Z)
- [ESPN box score 401879242](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879242) (2026-12-02T02:49:26Z)
- [ESPN box score 401879250](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879250) (2026-12-02T02:49:25Z)
- [ESPN box score 401879256](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879256) (2026-12-02T02:49:19Z)
- [ESPN box score 401879258](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879258) (2026-12-02T02:49:21Z)
- [ESPN box score 401879269](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879269) (2026-12-02T02:49:26Z)
- [ESPN box score 401879277](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879277) (2026-12-02T02:49:26Z)
- [ESPN box score 401879284](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879284) (2026-12-02T02:49:22Z)
- [ESPN box score 401879291](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879291) (2026-12-02T02:49:23Z)
- [ESPN box score 401879295](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879295) (2026-12-02T02:49:26Z)
- [ESPN box score 401879296](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879296) (2026-12-02T02:49:24Z)
- [ESPN box score 401879297](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879297) (2026-12-02T02:49:26Z)
- [ESPN box score 401879300](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879300) (2026-12-02T02:49:20Z)

</details>

## 3. Manchester United at Newcastle United

Premier League · 02 Dec 20:15 UTC · St. James' Park · ESPN 401879217

**Primary prediction** · Match result (1X2), **Newcastle United win at 44.8%**, low confidence (range 33.7%–58.6%). Newcastle can press the visitors’ depleted back line and use wide deliveries. Matthias Jaissle’s side can point to credible results against strong attacks.

**Most probable match winner** · Newcastle United. The table below includes the draw.

**Highest probability among priced lines** · Newcastle United goals 0.5 · Over (83.6%, 1.141, EV -4.6%). **Best estimated value across priced lines** · First-half result · Newcastle United win (40.0%, 2.750, EV +10.1%). Evidence weak, range 30.7%–51.2%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Newcastle won 1–0 at Brighton and drew 2–2 with Arsenal. Manchester United shipped four to both Liverpool and Brentford around a 2–2 European draw at Sporting. Harry Maguire is suspended, Noussair Mazraoui is ill and uncertain, and Newcastle ruled out Matias Fernandez-Pardo. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) [Source 3](https://www.manutd.com/en/news/team-news-newcastle-v-manchester-united-2-dec) [Source 4](https://www.newcastleunited.com/en/news/matthias-jaissles-team-news-update-fernandez-pardo-and-steur-latest-ahead-of-man-united-clash)
- **Home case** · Newcastle can press the visitors’ depleted back line and use wide deliveries. Matthias Jaissle’s side can point to credible results against strong attacks.
- **Away case** · United still create chances. Bryan Mbeumo and Matheus Cunha are options to freshen the attack, and an aggressive home press can leave space for them.
- **Context and form challenge** · United’s recent goals against include genuine chance deterioration and poor outcomes. Newcastle’s own low recent shot-on-target output makes a rout a weak extrapolation. Test United’s chance creation holding up and Newcastle without a finishing lift.
- **Score model challenge** · The shared-pace score stress gives Newcastle United win 44.6%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 44.9% and hit 9/15. Small sample and probability-matched only.
- **Consensus** · Blended Newcastle United win 44.8% / xG-led Newcastle United win 44.4% / Goals-led Newcastle United win 49.4% / Rapid current season Newcastle United win 55.1%. The xG-led, goals-led and rapid-form fits keep the same leading result. Newcastle United win is the leading 1X2 result at 44.8%. Newcastle can press the visitors’ depleted back line and use wide deliveries. Matthias Jaissle’s side can point to credible results against strong attacks. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is First-half result, Newcastle United win at +10.1%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Newcastle United | 12 MP, GF/GA 1.33/1.50, xG/xGA 1.20/1.63 | GF/GA 1.20/0.80, xG/xGA 1.25/1.53 | 48% possession, SoT for/against 3.2/5.2, corners for/against 4.5/4.8 | 78 hours from Premier League kickoff on 29 Nov 14:05 UTC. Prior eight days include 1 completed or scheduled matches, with away venues in Falmer, England. Next scheduled kickoff is 90 hours later (Premier League). |
| Manchester United | 12 MP, GF/GA 1.17/2.25, xG/xGA 1.70/2.05 | GF/GA 0.80/3.40, xG/xGA 1.80/2.96 | 53% possession, SoT for/against 5.4/5.4, corners for/against 6.1/4.8 | 101 hours from Premier League kickoff on 28 Nov 15:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Lisbon, Portugal. Next scheduled kickoff is 67 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 04 Mar 2026 Newcastle United 2–1 Manchester United. 26 Dec 2025 Manchester United 1–0 Newcastle United.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Newcastle United** (4-2-3-1) · Lukás Hornícek, Dan Burn, Malick Thiaw, Lewis Hall, Tino Livramento, Joe Willock, Jacob Ramsey, Lewis Miley, William Osula, Harvey Barnes, Anthony Elanga. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879231)
- **Manchester United** (4-2-3-1) · Senne Lammens, Harry Maguire (out), Leny Yoro, Lisandro Martínez, Diogo Dalot, Bruno Fernandes, Kobbie Mainoo, Youri Tielemans, Joshua Zirkzee, Patrick Dorgu, Amad Diallo. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879226)

**Weather** · 4°C near kickoff, 0.0 mm of precipitation and 16 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=54.98&longitude=-1.62&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Marcus Rashford (reported unavailable).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Newcastle United win | 44.8% (33.7%–58.6%) | 2.350 | 42.6% | +5.2% |
|  | Draw | 22.7% (17.4%–28.0%) | 3.850 | 26.0% | -12.6% |
|  | Manchester United win | 32.5% (20.3%–43.2%) | 2.800 | 35.7% | -9.0% |
| Match goals 3.5 | Over | 42.4% (30.0%–54.5%) | 2.150 | 46.5% | -8.8% |
|  | Under | 57.6% (45.5%–70.0%) | 1.690 | 59.2% | -2.7% |
| Newcastle United -0.5 / Manchester United +0.5 | Newcastle United -0.5 | 44.8% (33.7%–58.6%) | 2.200 | 45.5% | -1.5% |
|  | Manchester United +0.5 | 55.2% (41.4%–66.3%) | 1.588 | 63.0% | -12.3% |
| Both teams to score | Yes | 65.2% (50.3%–79.2%) | 1.408 | 71.0% | -8.2% |
|  | No | 34.8% (20.8%–49.7%) | 2.900 | 34.5% | +0.9% |
| First-half result | Newcastle United win | 40.0% (30.7%–51.2%) | 2.750 | 36.4% | +10.1% |
|  | Draw | 37.4% (30.3%–45.0%) | 2.400 | 41.7% | -10.3% |
|  | Manchester United win | 22.6% (13.4%–30.9%) | 3.050 | 32.8% | -31.1% |
| Second-half result | Newcastle United win | 34.1% (24.4%–46.0%) | 2.500 | 40.0% | -14.7% |
|  | Draw | 31.8% (25.3%–38.8%) | 2.750 | 36.4% | -12.6% |
|  | Manchester United win | 34.1% (22.8%–43.9%) | 2.850 | 35.1% | -2.8% |
| Newcastle United goals 0.5 | Over | 83.6% (76.1%–91.0%) | 1.141 | 87.7% | -4.6% |
|  | Under | 16.4% (9.0%–23.9%) | 4.740 | 21.1% | -22.2% |
| Newcastle United goals 1.5 | Over | 53.9% (43.7%–65.0%) | 1.741 | 57.4% | -6.1% |
|  | Under | 46.1% (35.0%–56.3%) | 1.952 | 51.2% | -10.0% |
| Newcastle United goals 2.5 | Over | 27.1% (17.9%–37.9%) | 3.310 | 30.2% | -10.2% |
|  | Under | 72.9% (62.1%–82.1%) | 1.273 | 78.5% | -7.2% |
| Manchester United goals 0.5 | Over | 78.0% (69.5%–85.2%) | 1.180 | 84.8% | -8.0% |
|  | Under | 22.0% (14.8%–30.5%) | 4.170 | 24.0% | -8.2% |
| Manchester United goals 1.5 | Over | 44.7% (34.1%–54.0%) | 1.909 | 52.4% | -14.7% |
|  | Under | 55.3% (46.0%–65.9%) | 1.769 | 56.5% | -2.1% |
| Manchester United goals 2.5 | Over | 19.5% (11.0%–27.7%) | 3.880 | 25.8% | -24.5% |
|  | Under | 80.5% (72.3%–89.0%) | 1.206 | 82.9% | -2.9% |
| Match corners 8.5 | Over | 65.7% (44.3%–84.1%) | 1.345 | 74.4% | -11.6% |
|  | Under | 34.3% (15.9%–55.7%) | 3.000 | 33.3% | +2.9% |
| Match corners 9.5 | Over | 54.2% (32.8%–74.4%) | 1.588 | 63.0% | -13.9% |
|  | Under | 45.8% (25.6%–67.2%) | 2.200 | 45.5% | +0.8% |
| Match corners 10.5 | Over | 42.8% (21.8%–63.5%) | 2.000 | 50.0% | -14.4% |
|  | Under | 57.2% (36.5%–78.2%) | 1.714 | 58.3% | -1.9% |
| Newcastle United corners 5.5 | Over | 39.1% (22.7%–55.5%) | 1.952 | 51.2% | -23.6% |
|  | Under | 60.9% (44.5%–77.3%) | 1.741 | 57.4% | +6.0% |
| Manchester United corners 4.5 | Over | 56.0% (38.8%–72.0%) | 1.741 | 57.4% | -2.5% |
|  | Under | 44.0% (28.0%–61.2%) | 1.952 | 51.2% | -14.1% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Yoane Wissa — first goalscorer | Yes | 6.5% (1.5%–11.7%) | 7.500 | 13.3% | -51.2% |
|  | No (model complement) | 93.5% (88.3%–98.5%) | — | — | — |
| Yoane Wissa — anytime scorer | Yes | 11.3% (2.8%–20.6%) | 2.900 | 34.5% | -67.3% |
|  | No (model complement) | 88.7% (79.4%–97.2%) | — | — | — |
| Yoane Wissa — two or more goals | Yes | 0.9% (0.0%–4.6%) | 13.000 | 7.7% | -87.7% |
|  | No (model complement) | 99.1% (95.4%–100.0%) | — | — | — |
| William Osula — first goalscorer | Yes | 5.4% (0.9%–10.3%) | 7.500 | 13.3% | -59.2% |
|  | No (model complement) | 94.6% (89.7%–99.1%) | — | — | — |
| William Osula — anytime scorer | Yes | 12.6% (4.1%–21.6%) | 2.850 | 35.1% | -64.0% |
|  | No (model complement) | 87.4% (78.4%–95.9%) | — | — | — |
| William Osula — two or more goals | Yes | 0.9% (0.0%–4.6%) | 12.000 | 8.3% | -88.8% |
|  | No (model complement) | 99.1% (95.4%–100.0%) | — | — | — |
| Harvey Barnes — first goalscorer | Yes | 12.3% (5.3%–19.8%) | 8.000 | 12.5% | -1.3% |
|  | No (model complement) | 87.7% (80.2%–94.7%) | — | — | — |
| Harvey Barnes — anytime scorer | Yes | 32.1% (16.6%–44.8%) | 3.000 | 33.3% | -3.8% |
|  | No (model complement) | 67.9% (55.2%–83.4%) | — | — | — |
| Harvey Barnes — two or more goals | Yes | 5.8% (0.0%–13.0%) | 14.000 | 7.1% | -18.7% |
|  | No (model complement) | 94.2% (87.0%–100.0%) | — | — | — |
| Bruno Fernandes — first goalscorer | Yes | 7.0% (1.9%–12.3%) | 8.000 | 12.5% | -43.8% |
|  | No (model complement) | 93.0% (87.7%–98.1%) | — | — | — |
| Bruno Fernandes — anytime scorer | Yes | 22.8% (10.4%–32.9%) | 3.000 | 33.3% | -31.6% |
|  | No (model complement) | 77.2% (67.1%–89.6%) | — | — | — |
| Bruno Fernandes — two or more goals | Yes | 2.8% (0.0%–7.7%) | 14.000 | 7.1% | -60.5% |
|  | No (model complement) | 97.2% (92.3%–100.0%) | — | — | — |
| Bryan Mbeumo — first goalscorer | Yes | 7.2% (1.8%–12.9%) | 8.000 | 12.5% | -42.2% |
|  | No (model complement) | 92.8% (87.1%–98.2%) | — | — | — |
| Bryan Mbeumo — anytime scorer | Yes | 20.8% (8.4%–31.6%) | 2.950 | 33.9% | -38.5% |
|  | No (model complement) | 79.2% (68.4%–91.6%) | — | — | — |
| Bryan Mbeumo — two or more goals | Yes | 2.6% (0.0%–7.6%) | 14.000 | 7.1% | -63.3% |
|  | No (model complement) | 97.4% (92.4%–100.0%) | — | — | — |
| Anthony Elanga — first goalscorer | Yes | 11.4% (4.6%–18.7%) | 9.500 | 10.5% | +8.1% |
|  | No (model complement) | 88.6% (81.3%–95.4%) | — | — | — |
| Anthony Elanga — anytime scorer | Yes | 20.6% (8.2%–34.3%) | 3.600 | 27.8% | -25.7% |
|  | No (model complement) | 79.4% (65.7%–91.8%) | — | — | — |
| Anthony Elanga — two or more goals | Yes | 3.0% (0.0%–9.2%) | 20.000 | 5.0% | -39.7% |
|  | No (model complement) | 97.0% (90.8%–100.0%) | — | — | — |
| Joshua Zirkzee — first goalscorer | Yes | 6.6% (0.9%–12.6%) | 10.000 | 10.0% | -34.1% |
|  | No (model complement) | 93.4% (87.4%–99.1%) | — | — | — |
| Joshua Zirkzee — anytime scorer | Yes | 9.2% (0.0%–20.6%) | 3.600 | 27.8% | -67.0% |
|  | No (model complement) | 90.8% (79.4%–100.0%) | — | — | — |
| Joshua Zirkzee — two or more goals | Yes | 0.6% (0.0%–4.5%) | 20.000 | 5.0% | -87.9% |
|  | No (model complement) | 99.4% (95.5%–100.0%) | — | — | — |
| Yoane Wissa — score in both halves | Yes | 0.4% (0.0%–3.5%) | 21.000 | 4.8% | -90.6% |
|  | No (model complement) | 99.6% (96.5%–100.0%) | — | — | — |
| William Osula — score in both halves | Yes | 0.5% (0.0%–3.5%) | 21.000 | 4.8% | -90.5% |
|  | No (model complement) | 99.5% (96.5%–100.0%) | — | — | — |
| Harvey Barnes — score in both halves | Yes | 3.1% (0.0%–8.2%) | 23.000 | 4.3% | -29.0% |
|  | No (model complement) | 96.9% (91.8%–100.0%) | — | — | — |
| Bryan Mbeumo — score in both halves | Yes | 1.2% (0.0%–4.9%) | 23.000 | 4.3% | -73.0% |
|  | No (model complement) | 98.8% (95.1%–100.0%) | — | — | — |
| Bruno Fernandes — score in both halves | Yes | 1.4% (0.0%–5.1%) | 26.000 | 3.8% | -64.3% |
|  | No (model complement) | 98.6% (94.9%–100.0%) | — | — | — |
| Anthony Elanga — score in both halves | Yes | 1.4% (0.0%–5.9%) | 31.000 | 3.2% | -56.0% |
|  | No (model complement) | 98.6% (94.1%–100.0%) | — | — | — |
| Matheus Cunha — score in both halves | Yes | 0.2% (0.0%–3.0%) | 36.000 | 2.8% | -92.2% |
|  | No (model complement) | 99.8% (97.0%–100.0%) | — | — | — |
| Joshua Zirkzee — score in both halves | Yes | 0.1% (0.0%–3.0%) | 36.000 | 2.8% | -95.5% |
|  | No (model complement) | 99.9% (97.0%–100.0%) | — | — | — |
| Joe Willock — score in both halves | Yes | 0.8% (0.0%–4.5%) | 46.000 | 2.2% | -65.4% |
|  | No (model complement) | 99.2% (95.5%–100.0%) | — | — | — |
| Amad Diallo — score in both halves | Yes | 0.2% (0.0%–3.0%) | 46.000 | 2.2% | -92.5% |
|  | No (model complement) | 99.8% (97.0%–100.0%) | — | — | — |
| Jacob Murphy — score in both halves | Yes | 0.3% (0.0%–3.1%) | 51.000 | 2.0% | -86.4% |
|  | No (model complement) | 99.7% (96.9%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879217) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401879217) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=54.98&longitude=-1.62&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) (2026-12-02T02:59:49Z) · [Source 3](https://www.manutd.com/en/news/team-news-newcastle-v-manchester-united-2-dec) (2026-12-02T02:59:49Z) · [Source 4](https://www.newcastleunited.com/en/news/matthias-jaissles-team-news-update-fernandez-pardo-and-steur-latest-ahead-of-man-united-clash) (2026-12-02T02:59:49Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/361/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/361/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/360/schedule?season=2026) (2026-12-02T02:48:34Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/360/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878755](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878755) (2026-12-02T02:49:23Z)
- [ESPN box score 401878762](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878762) (2026-12-02T02:49:21Z)
- [ESPN box score 401878773](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878773) (2026-12-02T02:49:23Z)
- [ESPN box score 401878777](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878777) (2026-12-02T02:49:23Z)
- [ESPN box score 401879226](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879226) (2026-12-02T02:49:23Z)
- [ESPN box score 401879231](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879231) (2026-12-02T02:49:20Z)
- [ESPN box score 401879232](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879232) (2026-12-02T02:49:21Z)
- [ESPN box score 401879240](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879240) (2026-12-02T02:49:23Z)
- [ESPN box score 401879241](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879241) (2026-12-02T02:49:21Z)
- [ESPN box score 401879248](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879248) (2026-12-02T02:49:23Z)
- [ESPN box score 401879252](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879252) (2026-12-02T02:49:23Z)
- [ESPN box score 401879254](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879254) (2026-12-02T02:49:20Z)
- [ESPN box score 401879258](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879258) (2026-12-02T02:49:21Z)
- [ESPN box score 401879260](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879260) (2026-12-02T02:49:23Z)
- [ESPN box score 401879267](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879267) (2026-12-02T02:49:21Z)
- [ESPN box score 401879271](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879271) (2026-12-02T02:49:21Z)
- [ESPN box score 401879278](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879278) (2026-12-02T02:49:19Z)
- [ESPN box score 401879280](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879280) (2026-12-02T02:49:21Z)
- [ESPN box score 401879286](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879286) (2026-12-02T02:49:21Z)
- [ESPN box score 401879291](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879291) (2026-12-02T02:49:23Z)
- [ESPN box score 401879293](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879293) (2026-12-02T02:49:23Z)
- [ESPN box score 401879312](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879312) (2026-12-02T02:49:21Z)
- [ESPN box score 401879319](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879319) (2026-12-02T02:49:21Z)
- [ESPN box score 401879322](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879322) (2026-12-02T02:49:23Z)

</details>

## 4. Leeds United at Manchester City

Premier League · 02 Dec 19:30 UTC · Etihad Stadium · ESPN 401879218

**Primary prediction** · Match result (1X2), **Manchester City win at 55.7%**, medium confidence (range 36.2%–63.4%). City’s possession and home attack should keep Leeds defending longer than usual, and City’s strong season-long shot profile supports a home win.

**Most probable match winner** · Manchester City. The table below includes the draw.

**Highest probability among priced lines** · Leeds United goals 2.5 · Under (91.1%, 1.054, EV -4.0%). **Best estimated value across priced lines** · Manchester City corners 6.5 · Under (73.6%, 1.645, EV +21.1%). Evidence weak, range 58.3%–88.3%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Enzo Maresca’s City drew with Arsenal after playing Napoli. Daniel Farke’s Leeds beat Coventry 3–0, Chelsea 4–1 and Spurs 1–0 in their last three league games. City won both league meetings last season by one goal. Daniel Farke confirmed Jayden Bogle is suspended and named Joe Rodon as one possible replacement. Doku went off in the Arsenal match, and his status against Leeds remained unverified in the sources used here. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) [Source 3](https://www.leedsunited.com/en/news/no-fresh-concerns-says-farke-as-squad-prepares-for-manchester-city-without-suspended-man)
- **Home case** · City’s possession and home attack should keep Leeds defending longer than usual, and City’s strong season-long shot profile supports a home win.
- **Away case** · Leeds have the recovery advantage and can attack vacated space quickly. Recent chance prevention backs up their results, and their wins include credible top-flight opponents.
- **Context and form challenge** · The fast-decay fit nearly removes City’s advantage. City’s last-five actual goals lag their xG but their overall attack is still stronger. A lead for Leeds would materially shift the pace and corners script.
- **Score model challenge** · The shared-pace score stress gives Manchester City win 55.3%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 53.9% and hit 8/13. Small sample and probability-matched only.
- **Consensus** · Blended Manchester City win 55.7% / xG-led Manchester City win 52.6% / Goals-led Manchester City win 55.0% / Rapid current season Manchester City win 39.7%. The xG-led, goals-led and rapid-form fits keep the same leading result. Manchester City win is the leading 1X2 result at 55.7%. City’s possession and home attack should keep Leeds defending longer than usual, and City’s strong season-long shot profile supports a home win. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Manchester City corners 6.5, Under at +21.1%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Manchester City | 12 MP, GF/GA 2.00/1.33, xG/xGA 1.95/1.26 | GF/GA 1.00/1.80, xG/xGA 1.59/1.07 | 63% possession, SoT for/against 5.2/4.0, corners for/against 6.0/4.2 | 75 hours from Premier League kickoff on 29 Nov 16:30 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in London, England. Next scheduled kickoff is 72 hours later (Premier League). |
| Leeds United | 12 MP, GF/GA 1.42/0.75, xG/xGA 1.56/1.14 | GF/GA 1.60/0.60, xG/xGA 1.80/0.81 | 48% possession, SoT for/against 4.2/4.1, corners for/against 4.5/3.9 | 100 hours from Premier League kickoff on 28 Nov 15:00 UTC. Prior eight days include 1 completed or scheduled matches, all at home. Next scheduled kickoff is 68 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 28 Feb 2026 Leeds United 0–1 Manchester City. 29 Nov 2025 Manchester City 3–2 Leeds United.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Manchester City** (4-2-3-1) · Gianluigi Donnarumma, Marc Guéhi, Abdukodir Khusanov, Josko Gvardiol, Matheus Nunes, Enzo Fernández, Elliot Anderson, Ayyoub Bouaddi, Erling Haaland, Jérémy Doku, Iliman Ndiaye. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878753)
- **Leeds United** (3-4-2-1) · James Trafford, Nico Elvedi, Tarik Muharemovic, James Justin, Ao Tanaka, Ethan Ampadu, Gabriel Gudmundsson, Jayden Bogle (out), Dominic Calvert-Lewin, Noah Okafor, Sean Longstaff. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879227)

**Weather** · 5°C near kickoff, 0.0 mm of precipitation and 9 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=53.48&longitude=-2.2&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Daniel James (fewer than 120 observed minutes) · Floyd Samba (fewer than three usable appearances for this club) · Ryan McAidoo (fewer than 120 observed minutes).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Manchester City win | 55.7% (36.2%–63.4%) | 1.645 | 60.8% | -8.4% |
|  | Draw | 22.8% (17.4%–28.6%) | 4.200 | 23.8% | -4.1% |
|  | Leeds United win | 21.5% (15.0%–38.6%) | 4.900 | 20.4% | +5.4% |
| Match goals 2.5 | Over | 54.9% (43.0%–66.0%) | 1.625 | 61.5% | -10.8% |
|  | Under | 45.1% (34.0%–57.0%) | 2.300 | 43.5% | +3.7% |
| Manchester City -0.5 / Leeds United +0.5 | Manchester City -0.5 | 55.7% (36.2%–63.4%) | 1.588 | 63.0% | -11.6% |
|  | Leeds United +0.5 | 44.3% (36.6%–63.8%) | 2.200 | 45.5% | -2.5% |
| Both teams to score | Yes | 54.5% (39.9%–68.5%) | 1.645 | 60.8% | -10.3% |
|  | No | 45.5% (31.5%–60.1%) | 2.250 | 44.4% | +2.3% |
| First-half result | Manchester City win | 45.2% (30.6%–52.4%) | 2.100 | 47.6% | -5.0% |
|  | Draw | 38.9% (31.6%–46.8%) | 2.400 | 41.7% | -6.5% |
|  | Leeds United win | 15.8% (9.7%–27.6%) | 4.600 | 21.7% | -27.2% |
| Second-half result | Manchester City win | 41.4% (25.7%–49.0%) | 1.952 | 51.2% | -19.1% |
|  | Draw | 34.4% (27.6%–41.7%) | 2.700 | 37.0% | -7.1% |
|  | Leeds United win | 24.2% (17.2%–39.3%) | 4.400 | 22.7% | +6.3% |
| Manchester City goals 0.5 | Over | 84.0% (73.3%–90.6%) | 1.096 | 91.2% | -8.0% |
|  | Under | 16.0% (9.4%–26.7%) | 5.730 | 17.5% | -8.1% |
| Manchester City goals 1.5 | Over | 54.6% (39.4%–64.2%) | 1.571 | 63.6% | -14.2% |
|  | Under | 45.4% (35.8%–60.6%) | 2.210 | 45.2% | +0.3% |
| Manchester City goals 2.5 | Over | 27.7% (14.6%–37.2%) | 2.780 | 36.0% | -22.9% |
|  | Under | 72.3% (62.8%–85.4%) | 1.373 | 72.8% | -0.8% |
| Leeds United goals 0.5 | Over | 65.0% (56.8%–77.8%) | 1.422 | 70.3% | -7.6% |
|  | Under | 35.0% (22.2%–43.2%) | 2.600 | 38.5% | -8.9% |
| Leeds United goals 1.5 | Over | 28.2% (20.1%–42.9%) | 3.000 | 33.3% | -15.4% |
|  | Under | 71.8% (57.1%–79.9%) | 1.326 | 75.4% | -4.8% |
| Leeds United goals 2.5 | Over | 8.9% (3.2%–19.2%) | 7.200 | 13.9% | -35.6% |
|  | Under | 91.1% (80.8%–96.8%) | 1.054 | 94.8% | -4.0% |
| Match corners 7.5 | Over | 68.5% (47.9%–85.7%) | 1.256 | 79.6% | -14.0% |
|  | Under | 31.5% (14.3%–52.1%) | 3.550 | 28.2% | +11.9% |
| Match corners 8.5 | Over | 56.5% (35.7%–75.9%) | 1.455 | 68.8% | -17.9% |
|  | Under | 43.5% (24.1%–64.3%) | 2.550 | 39.2% | +11.0% |
| Match corners 9.5 | Over | 44.4% (23.9%–64.6%) | 1.741 | 57.4% | -22.7% |
|  | Under | 55.6% (35.4%–76.1%) | 1.952 | 51.2% | +8.6% |
| Manchester City corners 6.5 | Over | 26.4% (11.7%–41.7%) | 2.100 | 47.6% | -44.6% |
|  | Under | 73.6% (58.3%–88.3%) | 1.645 | 60.8% | +21.1% |
| Leeds United corners 3.5 | Over | 58.3% (42.1%–73.0%) | 1.909 | 52.4% | +11.2% |
|  | Under | 41.7% (27.0%–57.9%) | 1.800 | 55.6% | -24.9% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Dominic Calvert-Lewin — first goalscorer | Yes | 7.4% (2.0%–13.0%) | 8.000 | 12.5% | -41.0% |
|  | No (model complement) | 92.6% (87.0%–98.0%) | — | — | — |
| Dominic Calvert-Lewin — anytime scorer | Yes | 20.6% (8.9%–31.5%) | 3.200 | 31.2% | -34.0% |
|  | No (model complement) | 79.4% (68.5%–91.1%) | — | — | — |
| Dominic Calvert-Lewin — two or more goals | Yes | 2.3% (0.0%–7.2%) | 15.000 | 6.7% | -65.4% |
|  | No (model complement) | 97.7% (92.8%–100.0%) | — | — | — |
| Phil Foden — first goalscorer | Yes | 4.3% (0.0%–8.9%) | 10.000 | 10.0% | -56.9% |
|  | No (model complement) | 95.7% (91.1%–100.0%) | — | — | — |
| Phil Foden — anytime scorer | Yes | 6.5% (0.1%–14.1%) | 3.800 | 26.3% | -75.1% |
|  | No (model complement) | 93.5% (85.9%–99.9%) | — | — | — |
| Phil Foden — two or more goals | Yes | 0.3% (0.0%–3.4%) | 21.000 | 4.8% | -93.4% |
|  | No (model complement) | 99.7% (96.6%–100.0%) | — | — | — |
| Lukas Nmecha — first goalscorer | Yes | 1.6% (0.0%–5.1%) | 10.000 | 10.0% | -84.0% |
|  | No (model complement) | 98.4% (94.9%–100.0%) | — | — | — |
| Lukas Nmecha — anytime scorer | Yes | 1.9% (0.0%–6.8%) | 4.000 | 25.0% | -92.4% |
|  | No (model complement) | 98.1% (93.2%–100.0%) | — | — | — |
| Lukas Nmecha — two or more goals | Yes | 0.0% (0.0%–2.6%) | 23.000 | 4.3% | -99.3% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Noah Okafor — first goalscorer | Yes | 6.3% (1.1%–11.9%) | 10.000 | 10.0% | -37.3% |
|  | No (model complement) | 93.7% (88.1%–98.9%) | — | — | — |
| Noah Okafor — anytime scorer | Yes | 12.7% (3.2%–24.3%) | 3.850 | 26.0% | -51.2% |
|  | No (model complement) | 87.3% (75.7%–96.8%) | — | — | — |
| Noah Okafor — two or more goals | Yes | 0.9% (0.0%–5.3%) | 21.000 | 4.8% | -80.1% |
|  | No (model complement) | 99.1% (94.7%–100.0%) | — | — | — |
| Iliman Ndiaye — first goalscorer | Yes | 2.4% (0.0%–6.0%) | 10.500 | 9.5% | -74.4% |
|  | No (model complement) | 97.6% (94.0%–100.0%) | — | — | — |
| Iliman Ndiaye — anytime scorer | Yes | 5.9% (0.7%–11.7%) | 4.000 | 25.0% | -76.3% |
|  | No (model complement) | 94.1% (88.3%–99.3%) | — | — | — |
| Iliman Ndiaye — two or more goals | Yes | 0.2% (0.0%–2.9%) | 23.000 | 4.3% | -95.8% |
|  | No (model complement) | 99.8% (97.1%–100.0%) | — | — | — |
| Harry Wilson — first goalscorer | Yes | 1.4% (0.0%–4.5%) | 17.000 | 5.9% | -76.9% |
|  | No (model complement) | 98.6% (95.5%–100.0%) | — | — | — |
| Harry Wilson — anytime scorer | Yes | 2.2% (0.0%–6.6%) | 6.500 | 15.4% | -85.9% |
|  | No (model complement) | 97.8% (93.4%–100.0%) | — | — | — |
| Harry Wilson — two or more goals | Yes | 0.0% (0.0%–2.6%) | 56.000 | 1.8% | -98.2% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Dominic Calvert-Lewin — score in both halves | Yes | 1.1% (0.0%–4.8%) | 26.000 | 3.8% | -70.4% |
|  | No (model complement) | 98.9% (95.2%–100.0%) | — | — | — |
| Phil Foden — score in both halves | Yes | 0.1% (0.0%–2.8%) | 36.000 | 2.8% | -95.4% |
|  | No (model complement) | 99.9% (97.2%–100.0%) | — | — | — |
| Lukas Nmecha — score in both halves | Yes | 0.0% (0.0%–2.5%) | 36.000 | 2.8% | -99.6% |
|  | No (model complement) | 100.0% (97.5%–100.0%) | — | — | — |
| Noah Okafor — score in both halves | Yes | 0.5% (0.0%–3.8%) | 36.000 | 2.8% | -83.5% |
|  | No (model complement) | 99.5% (96.2%–100.0%) | — | — | — |
| Iliman Ndiaye — score in both halves | Yes | 0.1% (0.0%–2.7%) | 41.000 | 2.4% | -96.4% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Elliot Anderson — score in both halves | Yes | 0.2% (0.0%–2.9%) | 91.000 | 1.1% | -79.1% |
|  | No (model complement) | 99.8% (97.1%–100.0%) | — | — | — |
| Sean Longstaff — score in both halves | Yes | 0.4% (0.0%–3.3%) | 91.000 | 1.1% | -64.5% |
|  | No (model complement) | 99.6% (96.7%–100.0%) | — | — | — |
| Harry Wilson — score in both halves | Yes | 0.0% (0.0%–2.5%) | 91.000 | 1.1% | -98.9% |
|  | No (model complement) | 100.0% (97.5%–100.0%) | — | — | — |
| Anton Stach — score in both halves | Yes | 0.1% (0.0%–2.7%) | 111.000 | 0.9% | -89.6% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879218) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401879218) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=53.48&longitude=-2.2&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) (2026-12-02T02:59:49Z) · [Source 3](https://www.leedsunited.com/en/news/no-fresh-concerns-says-farke-as-squad-prepares-for-manchester-city-without-suspended-man) (2026-12-02T03:06:23Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/382/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/382/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/357/schedule?season=2026) (2026-12-02T02:48:34Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/357/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878753](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878753) (2026-12-02T02:49:19Z)
- [ESPN box score 401878757](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878757) (2026-12-02T02:49:19Z)
- [ESPN box score 401878758](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878758) (2026-12-02T02:49:27Z)
- [ESPN box score 401878764](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878764) (2026-12-02T02:49:20Z)
- [ESPN box score 401879227](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879227) (2026-12-02T02:49:26Z)
- [ESPN box score 401879233](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879233) (2026-12-02T02:49:19Z)
- [ESPN box score 401879236](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879236) (2026-12-02T02:49:26Z)
- [ESPN box score 401879245](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879245) (2026-12-02T02:49:19Z)
- [ESPN box score 401879251](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879251) (2026-12-02T02:49:24Z)
- [ESPN box score 401879256](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879256) (2026-12-02T02:49:19Z)
- [ESPN box score 401879259](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879259) (2026-12-02T02:49:19Z)
- [ESPN box score 401879260](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879260) (2026-12-02T02:49:23Z)
- [ESPN box score 401879264](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879264) (2026-12-02T02:49:19Z)
- [ESPN box score 401879268](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879268) (2026-12-02T02:49:26Z)
- [ESPN box score 401879272](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879272) (2026-12-02T02:49:19Z)
- [ESPN box score 401879273](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879273) (2026-12-02T02:49:20Z)
- [ESPN box score 401879278](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879278) (2026-12-02T02:49:19Z)
- [ESPN box score 401879280](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879280) (2026-12-02T02:49:21Z)
- [ESPN box score 401879287](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879287) (2026-12-02T02:49:19Z)
- [ESPN box score 401879290](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879290) (2026-12-02T02:49:25Z)
- [ESPN box score 401879294](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879294) (2026-12-02T02:49:19Z)
- [ESPN box score 401879298](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879298) (2026-12-02T02:49:22Z)
- [ESPN box score 401879315](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879315) (2026-12-02T02:49:24Z)
- [ESPN box score 401879320](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879320) (2026-12-02T02:49:19Z)

</details>

## 5. Sunderland at Liverpool

Premier League · 02 Dec 19:30 UTC · Anfield · ESPN 401879219

**Primary prediction** · Match result (1X2), **Liverpool win at 57.2%**, medium confidence (range 45.8%–67.3%). Liverpool’s home pressure and higher chance and corner volume can keep Sunderland pinned. Sunderland’s recent low attacking output increases the home clean-sheet path.

**Most probable match winner** · Liverpool. The table below includes the draw.

**Highest probability among priced lines** · Liverpool goals 0.5 · Over (83.2%, 1.045, EV -13.0%). **Best estimated value across priced lines** · Match result · Sunderland win (19.7%, 10.000, EV +96.5%). Evidence moderate, range 11.8%–28.8%.

**Wagering verdict** · Pick Liverpool goals 1.5 · Under (46.8%, 2.820, EV +32.0%). Range-floor EV +4.9%. Comparable historical forecasts for this contract averaged 47.3% and hit 6/15. Matches are probability-matched within the same league.

### Match evidence and matchup

- **Reported facts** · Liverpool drew 1–1 at Everton after a 3–0 Champions League win at Club Brugge. Sunderland lost 2–0 to Spurs after an early red card and a Thursday Europa League tie. Liverpool reported Cody Gakpo and Ryan Gravenberch out, with Sunderland missing Brian Brobbey, Granit Xhaka and Enzo Le Fée. Thomas Meunier faced a ban pending any appeal, and Kevin Danso is eligible again. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.liverpoolfc.com/news/press-conference-andoni-iraola-liverpool-sunderland-busy-december-transfers) [Source 3](https://www.liverpoolfc.com/news/liverpool-sunderland-team-news-premier-league)
- **Home case** · Liverpool’s home pressure and higher chance and corner volume can keep Sunderland pinned. Sunderland’s recent low attacking output increases the home clean-sheet path.
- **Away case** · Sunderland held Villa to 0–0 away and beat Chelsea 1–0. A compact block under Régis Le Bris can keep a single-goal match live. Discount the Spurs result as a guide to 11-v-11 play.
- **Context and form challenge** · Iraola’s congestion comments and midfield absences matter. The recorded price asks much more of Liverpool than the match evidence does. Sunderland’s weak finishing could persist or regress, so even a large arithmetic longshot edge is model-sensitive.
- **Score model challenge** · The shared-pace score stress gives Liverpool win 56.9%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 55.9% and hit 4/9. Small sample and probability-matched only.
- **Consensus** · Blended Liverpool win 57.2% / xG-led Liverpool win 56.0% / Goals-led Liverpool win 60.4% / Rapid current season Liverpool win 57.6%. The xG-led, goals-led and rapid-form fits keep the same leading result. Liverpool win is the leading 1X2 result at 57.2%. Liverpool’s home pressure and higher chance and corner volume can keep Sunderland pinned. Sunderland’s recent low attacking output increases the home clean-sheet path. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match result, Sunderland win at +96.5%. The single wagering pick is Under (Liverpool goals 1.5), with scenario-floor EV +4.9%.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Liverpool | 12 MP, GF/GA 1.58/0.92, xG/xGA 1.81/1.21 | GF/GA 2.00/0.60, xG/xGA 2.17/1.25 | 55% possession, SoT for/against 5.1/3.5, corners for/against 6.3/4.2 | 80 hours from Premier League kickoff on 29 Nov 12:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Brugge, Belgium, Liverpool, England. Next scheduled kickoff is 65 hours later (Premier League). |
| Sunderland | 12 MP, GF/GA 0.67/1.58, xG/xGA 1.38/1.57 | GF/GA 0.40/1.00, xG/xGA 1.20/0.91 | 44% possession, SoT for/against 3.2/4.1, corners for/against 3.6/4.3 | 77 hours from Premier League kickoff on 29 Nov 14:05 UTC. Prior eight days include 2 completed or scheduled matches, all at home. Next scheduled kickoff is 90 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 11 Feb 2026 Sunderland 0–1 Liverpool. 03 Dec 2025 Liverpool 1–1 Sunderland.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Liverpool** (4-2-3-1) · Alisson Becker, Virgil van Dijk, Jérémy Jacquet, Milos Kerkez, Jeremie Frimpong, Florian Wirtz, Alexis Mac Allister, Dominik Szoboszlai, Alexander Isak, Bradley Barcola, Rio Ngumoha. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879229)
- **Sunderland** (4-2-3-1) · Robin Roefs, Luke O'Nien, Nordi Mukiele, Reinildo Mandava, Thomas Meunier, Enzo Le Fée (out), Noah Sadiki, Jules Ahoka, Wilson Isidor, Chemsdine Talbi, Trai Hume. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879224)

**Weather** · 5°C near kickoff, 0.0 mm of precipitation and 12 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=53.43&longitude=-2.96&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Brian Brobbey (reported unavailable) · Cody Gakpo (reported unavailable) · Federico Chiesa (fewer than three usable appearances for this club) · Jayden Danns (fewer than three usable appearances for this club).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Liverpool win | 57.2% (45.8%–67.3%) | 1.294 | 77.3% | -26.0% |
|  | Draw | 23.1% (17.4%–28.9%) | 5.750 | 17.4% | +33.1% |
|  | Sunderland win | 19.7% (11.8%–28.8%) | 10.000 | 10.0% | +96.5% |
| Match goals 2.5 | Over | 51.2% (39.4%–62.3%) | 1.606 | 62.3% | -17.8% |
|  | Under | 48.8% (37.7%–60.6%) | 2.350 | 42.6% | +14.7% |
| Liverpool -1.5 / Sunderland +1.5 | Liverpool -1.5 | 32.5% (16.3%–48.1%) | 1.800 | 55.6% | -41.5% |
|  | Sunderland +1.5 | 67.5% (51.9%–83.7%) | 1.909 | 52.4% | +28.8% |
| Both teams to score | Yes | 50.7% (36.0%–64.6%) | 2.000 | 50.0% | +1.4% |
|  | No | 49.3% (35.4%–64.0%) | 1.769 | 56.5% | -12.8% |
| First-half result | Liverpool win | 45.5% (35.6%–54.6%) | 1.690 | 59.2% | -23.1% |
|  | Draw | 39.9% (32.5%–47.9%) | 2.600 | 38.5% | +3.9% |
|  | Sunderland win | 14.5% (7.7%–21.8%) | 8.000 | 12.5% | +16.3% |
| Second-half result | Liverpool win | 42.3% (32.0%–51.9%) | 1.541 | 64.9% | -34.8% |
|  | Draw | 35.5% (28.5%–42.9%) | 3.050 | 32.8% | +8.1% |
|  | Sunderland win | 22.2% (14.2%–31.0%) | 7.000 | 14.3% | +55.5% |
| Liverpool goals 0.5 | Over | 83.2% (75.3%–89.9%) | 1.045 | 95.7% | -13.0% |
|  | Under | 16.8% (10.1%–24.7%) | 7.600 | 13.2% | +27.9% |
| Liverpool goals 1.5 | Over | 53.2% (42.4%–62.8%) | 1.365 | 73.3% | -27.4% |
|  | Under ★ | 46.8% (37.2%–57.6%) | 2.820 | 35.5% | +32.0% |
| Liverpool goals 2.5 | Over | 26.5% (16.9%–35.7%) | 2.140 | 46.7% | -43.4% |
|  | Under | 73.5% (64.3%–83.1%) | 1.610 | 62.1% | +18.4% |
| Sunderland goals 0.5 | Over | 61.0% (50.2%–68.6%) | 1.813 | 55.2% | +10.5% |
|  | Under | 39.0% (31.4%–49.8%) | 1.870 | 53.5% | -27.0% |
| Sunderland goals 1.5 | Over | 24.2% (14.6%–31.9%) | 4.860 | 20.6% | +17.8% |
|  | Under | 75.8% (68.1%–85.4%) | 1.133 | 88.2% | -14.1% |
| Match corners 8.5 | Over | 60.2% (39.1%–79.2%) | 1.377 | 72.6% | -17.1% |
|  | Under | 39.8% (20.8%–60.9%) | 2.850 | 35.1% | +13.6% |
| Match corners 9.5 | Over | 48.2% (27.2%–68.5%) | 1.625 | 61.5% | -21.7% |
|  | Under | 51.8% (31.5%–72.8%) | 2.150 | 46.5% | +11.3% |
| Match corners 10.5 | Over | 36.9% (17.1%–57.0%) | 2.000 | 50.0% | -26.2% |
|  | Under | 63.1% (43.0%–82.9%) | 1.714 | 58.3% | +8.2% |
| Liverpool corners 6.5 | Over | 39.7% (22.2%–57.1%) | 1.800 | 55.6% | -28.6% |
|  | Under | 60.3% (42.9%–77.8%) | 1.909 | 52.4% | +15.1% |
| Sunderland corners 3.5 | Over | 47.2% (32.0%–61.9%) | 2.100 | 47.6% | -0.9% |
|  | Under | 52.8% (38.1%–68.0%) | 1.645 | 60.8% | -13.1% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Alexander Isak — first goalscorer | Yes | 16.9% (8.0%–26.4%) | 3.650 | 27.4% | -38.5% |
|  | No (model complement) | 83.1% (73.6%–92.0%) | — | — | — |
| Alexander Isak — anytime scorer | Yes | 35.7% (18.9%–50.4%) | 1.714 | 58.3% | -38.8% |
|  | No (model complement) | 64.3% (49.6%–81.1%) | — | — | — |
| Alexander Isak — two or more goals | Yes | 7.4% (0.0%–16.5%) | 4.400 | 22.7% | -67.6% |
|  | No (model complement) | 92.6% (83.5%–100.0%) | — | — | — |
| Lewis Koumas — first goalscorer | Yes | 4.7% (0.2%–9.9%) | 5.250 | 19.0% | -75.4% |
|  | No (model complement) | 95.3% (90.1%–99.8%) | — | — | — |
| Lewis Koumas — anytime scorer | Yes | 3.2% (0.0%–11.0%) | 2.200 | 45.5% | -93.0% |
|  | No (model complement) | 96.8% (89.0%–100.0%) | — | — | — |
| Lewis Koumas — two or more goals | Yes | 0.1% (0.0%–3.0%) | 7.500 | 13.3% | -98.9% |
|  | No (model complement) | 99.9% (97.0%–100.0%) | — | — | — |
| Bradley Barcola — first goalscorer | Yes | 1.7% (0.0%–5.0%) | 8.500 | 11.8% | -85.5% |
|  | No (model complement) | 98.3% (95.0%–100.0%) | — | — | — |
| Bradley Barcola — anytime scorer | Yes | 4.0% (0.0%–8.7%) | 3.350 | 29.9% | -86.7% |
|  | No (model complement) | 96.0% (91.3%–100.0%) | — | — | — |
| Bradley Barcola — two or more goals | Yes | 0.1% (0.0%–2.7%) | 17.000 | 5.9% | -98.6% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Víctor Muñoz — first goalscorer | Yes | 12.9% (5.2%–21.2%) | 8.500 | 11.8% | +9.8% |
|  | No (model complement) | 87.1% (78.8%–94.8%) | — | — | — |
| Víctor Muñoz — anytime scorer | Yes | 15.6% (3.7%–29.2%) | 3.250 | 30.8% | -49.4% |
|  | No (model complement) | 84.4% (70.8%–96.3%) | — | — | — |
| Víctor Muñoz — two or more goals | Yes | 2.0% (0.0%–7.4%) | 16.000 | 6.2% | -68.2% |
|  | No (model complement) | 98.0% (92.6%–100.0%) | — | — | — |
| Florian Wirtz — first goalscorer | Yes | 6.6% (1.6%–11.9%) | 9.500 | 10.5% | -37.1% |
|  | No (model complement) | 93.4% (88.1%–98.4%) | — | — | — |
| Florian Wirtz — anytime scorer | Yes | 15.6% (6.3%–24.8%) | 3.550 | 28.2% | -44.4% |
|  | No (model complement) | 84.4% (75.2%–93.7%) | — | — | — |
| Florian Wirtz — two or more goals | Yes | 1.3% (0.0%–5.2%) | 19.000 | 5.3% | -75.0% |
|  | No (model complement) | 98.7% (94.8%–100.0%) | — | — | — |
| Alexander Isak — score in both halves | Yes | 3.9% (0.0%–10.2%) | 7.500 | 13.3% | -70.5% |
|  | No (model complement) | 96.1% (89.8%–100.0%) | — | — | — |
| Lewis Koumas — score in both halves | Yes | 0.1% (0.0%–2.7%) | 13.000 | 7.7% | -99.2% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Víctor Muñoz — score in both halves | Yes | 0.9% (0.0%–4.5%) | 29.000 | 3.4% | -74.0% |
|  | No (model complement) | 99.1% (95.5%–100.0%) | — | — | — |
| Florian Wirtz — score in both halves | Yes | 0.7% (0.0%–3.9%) | 31.000 | 3.2% | -79.4% |
|  | No (model complement) | 99.3% (96.1%–100.0%) | — | — | — |
| Bradley Barcola — score in both halves | Yes | 0.0% (0.0%–2.6%) | 31.000 | 3.2% | -98.8% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Rio Ngumoha — score in both halves | Yes | 0.1% (0.0%–2.9%) | 36.000 | 2.8% | -95.8% |
|  | No (model complement) | 99.9% (97.1%–100.0%) | — | — | — |
| Dominik Szoboszlai — score in both halves | Yes | 1.2% (0.0%–4.8%) | 46.000 | 2.2% | -46.8% |
|  | No (model complement) | 98.8% (95.2%–100.0%) | — | — | — |
| Wilson Isidor — score in both halves | Yes | 0.1% (0.0%–2.8%) | 51.000 | 2.0% | -93.5% |
|  | No (model complement) | 99.9% (97.2%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879219) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401879219) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=53.43&longitude=-2.96&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.liverpoolfc.com/news/press-conference-andoni-iraola-liverpool-sunderland-busy-december-transfers) (2026-12-02T02:59:49Z) · [Source 3](https://www.liverpoolfc.com/news/liverpool-sunderland-team-news-premier-league) (2026-12-02T02:59:49Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/364/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/364/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/366/schedule?season=2026) (2026-12-02T02:48:34Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/366/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878755](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878755) (2026-12-02T02:49:23Z)
- [ESPN box score 401878756](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878756) (2026-12-02T02:49:20Z)
- [ESPN box score 401878764](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878764) (2026-12-02T02:49:20Z)
- [ESPN box score 401878765](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878765) (2026-12-02T02:49:25Z)
- [ESPN box score 401878772](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878772) (2026-12-02T02:49:20Z)
- [ESPN box score 401878779](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878779) (2026-12-02T02:49:20Z)
- [ESPN box score 401879224](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879224) (2026-12-02T02:49:20Z)
- [ESPN box score 401879229](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879229) (2026-12-02T02:49:26Z)
- [ESPN box score 401879239](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879239) (2026-12-02T02:49:20Z)
- [ESPN box score 401879243](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879243) (2026-12-02T02:49:20Z)
- [ESPN box score 401879246](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879246) (2026-12-02T02:49:26Z)
- [ESPN box score 401879247](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879247) (2026-12-02T02:49:20Z)
- [ESPN box score 401879262](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879262) (2026-12-02T02:49:24Z)
- [ESPN box score 401879264](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879264) (2026-12-02T02:49:19Z)
- [ESPN box score 401879272](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879272) (2026-12-02T02:49:19Z)
- [ESPN box score 401879276](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879276) (2026-12-02T02:49:24Z)
- [ESPN box score 401879279](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879279) (2026-12-02T02:49:25Z)
- [ESPN box score 401879288](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879288) (2026-12-02T02:49:26Z)
- [ESPN box score 401879299](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879299) (2026-12-02T02:49:20Z)
- [ESPN box score 401879311](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879311) (2026-12-02T02:49:20Z)
- [ESPN box score 401879313](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879313) (2026-12-02T02:49:20Z)
- [ESPN box score 401879314](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879314) (2026-12-02T02:49:22Z)
- [ESPN box score 401879319](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879319) (2026-12-02T02:49:21Z)

</details>

## 6. Nottingham Forest at Hull City

Premier League · 02 Dec 19:30 UTC · The MKM Stadium · ESPN 401879220

**Primary prediction** · Match result (1X2), **Hull City win at 39.2%**, low confidence (range 29.5%–53.3%). Hull can cede the ball and use McBurnie as a direct outlet. If Forest have to break a set defense, the venue and Hull’s set-play or transition opportunities matter.

**Most probable match winner** · Hull City. The table below includes the draw.

**Highest probability among priced lines** · Nottingham Forest goals 2.5 · Under (88.2%, 1.202, EV +6.0%). **Best estimated value across priced lines** · Match result · Hull City win (39.2%, 3.900, EV +52.9%). Evidence moderate, range 29.5%–53.3%.

**Wagering verdict** · Pick Match result · Hull City win (39.2%, 3.900, EV +52.9%). Range-floor EV +15.1%. Comparable historical forecasts for this contract averaged 39.5% and hit 4/15. Matches are probability-matched within the same league.

### Match evidence and matchup

- **Reported facts** · Hull beat Brighton 2–0 and Palace 3–2 and have two wins and four draws at home. Forest beat Chelsea 3–2 after losing 2–0 at Bournemouth. Forest’s preview lists Savona and Domínguez out and reports that Lewis Coyle can return. Hull have several midfield and defensive absences. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) [Source 3](https://www.premierleague.com/en/news/4669660/202526-premier-league-line-up-confirmed) [Source 4](https://www.nottinghamforest.co.uk/news/2026/december/01/forest-preview---to-hull-and-back/)
- **Home case** · Hull can cede the ball and use McBurnie as a direct outlet. If Forest have to break a set defense, the venue and Hull’s set-play or transition opportunities matter.
- **Away case** · Glasner’s Forest have the better chance creation and prevention profiles, more recovery time and a credible route through Gibbs-White and Igor Jesus. Hull’s actual goals against flatter their chance prevention.
- **Context and form challenge** · The xG-led fit prefers Forest and the goals-led fit prefers Hull by a clear margin. Hull’s pre-promotion competition level and lack of a top-flight prior widen that disagreement. A home unbeaten record comprises more draws than wins.
- **Score model challenge** · The shared-pace score stress gives Hull City win 39.0%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 39.5% and hit 3/15. Small sample and probability-matched only.
- **Consensus** · Blended Hull City win 39.2% / xG-led Nottingham Forest win 40.6% / Goals-led Hull City win 49.8% / Rapid current season Hull City win 41.4%. The alternative fits disagree about the leading result. Hull City win is the leading 1X2 result at 39.2%. Hull can cede the ball and use McBurnie as a direct outlet. If Forest have to break a set defense, the venue and Hull’s set-play or transition opportunities matter. The alternative fits disagree about the leading result. The largest raw EV is Match result, Hull City win at +52.9%. The single wagering pick is Hull City win (Match result), with scenario-floor EV +15.1%.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Hull City | 12 MP, GF/GA 1.33/1.08, xG/xGA 1.05/1.49 | GF/GA 1.60/1.20, xG/xGA 1.16/1.49 | 33% possession, SoT for/against 3.4/5.4, corners for/against 4.1/5.9 | 77 hours from Premier League kickoff on 29 Nov 14:05 UTC. Prior eight days include 1 completed or scheduled matches, with away venues in London, England. Next scheduled kickoff is 68 hours later (Premier League). |
| Nottingham Forest | 12 MP, GF/GA 1.00/1.42, xG/xGA 1.59/1.26 | GF/GA 1.40/1.60, xG/xGA 1.52/1.35 | 45% possession, SoT for/against 3.7/3.4, corners for/against 4.2/4.3 | 120 hours from Premier League kickoff on 27 Nov 20:00 UTC. Prior eight days include 1 completed or scheduled matches, all at home. Next scheduled kickoff is 70 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Hull City** (5-4-1) · Konstantinos Tzolakis, John Egan, Nobel Mendy, Semi Ajayi, Elliot Stroud, Brooke Norton-Cuffy, Regan Slater, Lucas Gourna-Douath, Sorba Thomas, Mohamed Belloumi, Oliver McBurnie. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879230)
- **Nottingham Forest** (3-4-2-1) · Matz Sels, Nikola Milenkovic, Murillo, Jair Cunha, Xaver Schlager, James McAtee, Neco Williams, Daniel Muñoz, Liam Delap, Morgan Gibbs-White, Igor Jesus. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879225)

**Weather** · 5°C near kickoff, 0.0 mm of precipitation and 17 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=53.75&longitude=-0.37&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Arnaud Kalimuendo (fewer than 120 observed minutes) · Assists (no verified quote on the ESPN DraftKings board) · Callum Hudson-Odoi (fewer than 120 observed minutes) · Ilyas Ansah (fewer than three usable appearances for this club) · Robinio Vaz (fewer than 120 observed minutes).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Hull City win ★ | 39.2% (29.5%–53.3%) | 3.900 | 25.6% | +52.9% |
|  | Draw | 27.0% (21.2%–32.8%) | 3.600 | 27.8% | -2.9% |
|  | Nottingham Forest win | 33.8% (20.5%–44.1%) | 1.952 | 51.2% | -34.0% |
| Match goals 2.5 | Over | 45.5% (34.1%–56.4%) | 1.952 | 51.2% | -11.2% |
|  | Under | 54.5% (43.6%–65.9%) | 1.870 | 53.5% | +1.9% |
| Hull City +0.5 / Nottingham Forest -0.5 | Hull City +0.5 | 66.2% (55.9%–79.5%) | 1.833 | 54.5% | +21.4% |
|  | Nottingham Forest -0.5 | 33.8% (20.5%–44.1%) | 1.870 | 53.5% | -36.8% |
| Both teams to score | Yes | 50.7% (36.0%–64.9%) | 1.769 | 56.5% | -10.3% |
|  | No | 49.3% (35.1%–64.0%) | 2.000 | 50.0% | -1.4% |
| First-half result | Hull City win | 33.4% (25.2%–44.1%) | 4.100 | 24.4% | +36.9% |
|  | Draw | 44.8% (37.3%–52.8%) | 2.200 | 45.5% | -1.5% |
|  | Nottingham Forest win | 21.8% (12.1%–30.0%) | 2.450 | 40.8% | -46.5% |
| Second-half result | Hull City win | 29.3% (20.8%–41.0%) | 3.850 | 26.0% | +12.8% |
|  | Draw | 37.7% (30.8%–45.1%) | 2.400 | 41.7% | -9.5% |
|  | Nottingham Forest win | 33.0% (20.7%–42.7%) | 2.300 | 43.5% | -24.2% |
| Hull City goals 0.5 | Over | 72.9% (64.8%–81.0%) | 1.424 | 70.2% | +3.7% |
|  | Under | 27.1% (19.0%–35.2%) | 2.600 | 38.5% | -29.4% |
| Hull City goals 1.5 | Over | 37.5% (28.3%–47.5%) | 3.020 | 33.1% | +13.1% |
|  | Under | 62.5% (52.5%–71.7%) | 1.322 | 75.7% | -17.4% |
| Hull City goals 2.5 | Over | 14.4% (7.4%–22.4%) | 7.400 | 13.5% | +6.4% |
|  | Under | 85.6% (77.6%–92.6%) | 1.050 | 95.2% | -10.1% |
| Nottingham Forest goals 0.5 | Over | 69.6% (57.8%–78.1%) | 1.184 | 84.4% | -17.6% |
|  | Under | 30.4% (21.9%–42.2%) | 4.120 | 24.3% | +25.3% |
| Nottingham Forest goals 1.5 | Over | 33.4% (21.0%–43.3%) | 1.943 | 51.5% | -35.1% |
|  | Under | 66.6% (56.7%–79.0%) | 1.746 | 57.3% | +16.3% |
| Nottingham Forest goals 2.5 | Over | 11.8% (3.6%–19.4%) | 3.910 | 25.6% | -53.7% |
|  | Under | 88.2% (80.6%–96.4%) | 1.202 | 83.2% | +6.0% |
| Match corners 7.5 | Over | 67.0% (46.3%–84.5%) | 1.294 | 77.3% | -13.4% |
|  | Under | 33.0% (15.5%–53.7%) | 3.250 | 30.8% | +7.4% |
| Match corners 8.5 | Over | 54.8% (34.1%–74.2%) | 1.526 | 65.5% | -16.4% |
|  | Under | 45.2% (25.8%–65.9%) | 2.350 | 42.6% | +6.3% |
| Match corners 9.5 | Over | 42.6% (22.4%–62.7%) | 1.870 | 53.5% | -20.3% |
|  | Under | 57.4% (37.3%–77.6%) | 1.833 | 54.5% | +5.2% |
| Hull City corners 4.5 | Over | 43.2% (27.3%–58.9%) | 2.200 | 45.5% | -4.9% |
|  | Under | 56.8% (41.1%–72.7%) | 1.588 | 63.0% | -9.9% |
| Nottingham Forest corners 5.5 | Over | 34.8% (19.1%–50.7%) | 2.000 | 50.0% | -30.3% |
|  | Under | 65.2% (49.3%–80.9%) | 1.714 | 58.3% | +11.7% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Liam Delap — first goalscorer | Yes | 6.0% (1.1%–11.2%) | 6.000 | 16.7% | -63.8% |
|  | No (model complement) | 94.0% (88.8%–98.9%) | — | — | — |
| Liam Delap — anytime scorer | Yes | 14.5% (5.2%–23.6%) | 2.800 | 35.7% | -59.3% |
|  | No (model complement) | 85.5% (76.4%–94.8%) | — | — | — |
| Liam Delap — two or more goals | Yes | 1.1% (0.0%–4.9%) | 12.000 | 8.3% | -86.2% |
|  | No (model complement) | 98.9% (95.1%–100.0%) | — | — | — |
| Chris Wood — first goalscorer | Yes | 1.8% (0.0%–6.2%) | 7.000 | 14.3% | -87.7% |
|  | No (model complement) | 98.2% (93.8%–100.0%) | — | — | — |
| Chris Wood — anytime scorer | Yes | 2.1% (0.0%–7.8%) | 3.100 | 32.3% | -93.5% |
|  | No (model complement) | 97.9% (92.2%–100.0%) | — | — | — |
| Chris Wood — two or more goals | Yes | 0.0% (0.0%–2.7%) | 15.000 | 6.7% | -99.6% |
|  | No (model complement) | 100.0% (97.3%–100.0%) | — | — | — |
| Oliver McBurnie — first goalscorer | Yes | 13.8% (6.1%–21.9%) | 7.500 | 13.3% | +3.6% |
|  | No (model complement) | 86.2% (78.1%–93.9%) | — | — | — |
| Oliver McBurnie — anytime scorer | Yes | 29.1% (14.7%–41.4%) | 3.200 | 31.2% | -6.7% |
|  | No (model complement) | 70.9% (58.6%–85.3%) | — | — | — |
| Oliver McBurnie — two or more goals | Yes | 4.7% (0.0%–11.3%) | 16.000 | 6.2% | -24.2% |
|  | No (model complement) | 95.3% (88.7%–100.0%) | — | — | — |
| Morgan Gibbs-White — first goalscorer | Yes | 5.5% (0.9%–10.2%) | 7.500 | 13.3% | -58.8% |
|  | No (model complement) | 94.5% (89.8%–99.1%) | — | — | — |
| Morgan Gibbs-White — anytime scorer | Yes | 14.5% (5.5%–22.2%) | 3.300 | 30.3% | -52.1% |
|  | No (model complement) | 85.5% (77.8%–94.5%) | — | — | — |
| Morgan Gibbs-White — two or more goals | Yes | 1.1% (0.0%–4.6%) | 17.000 | 5.9% | -81.2% |
|  | No (model complement) | 98.9% (95.4%–100.0%) | — | — | — |
| Dan Ndoye — first goalscorer | Yes | 4.3% (0.0%–9.2%) | 8.500 | 11.8% | -63.5% |
|  | No (model complement) | 95.7% (90.8%–100.0%) | — | — | — |
| Dan Ndoye — anytime scorer | Yes | 7.6% (0.7%–16.2%) | 3.700 | 27.0% | -72.0% |
|  | No (model complement) | 92.4% (83.8%–99.3%) | — | — | — |
| Dan Ndoye — two or more goals | Yes | 0.3% (0.0%–3.6%) | 21.000 | 4.8% | -93.1% |
|  | No (model complement) | 99.7% (96.4%–100.0%) | — | — | — |
| Liam Delap — score in both halves | Yes | 0.6% (0.0%–3.7%) | 21.000 | 4.8% | -88.3% |
|  | No (model complement) | 99.4% (96.3%–100.0%) | — | — | — |
| Oliver McBurnie — score in both halves | Yes | 2.5% (0.0%–7.3%) | 26.000 | 3.8% | -34.9% |
|  | No (model complement) | 97.5% (92.7%–100.0%) | — | — | — |
| Chris Wood — score in both halves | Yes | 0.0% (0.0%–2.5%) | 26.000 | 3.8% | -100.0% |
|  | No (model complement) | 100.0% (97.5%–100.0%) | — | — | — |
| Morgan Gibbs-White — score in both halves | Yes | 0.5% (0.0%–3.5%) | 29.000 | 3.4% | -84.6% |
|  | No (model complement) | 99.5% (96.5%–100.0%) | — | — | — |
| Dan Ndoye — score in both halves | Yes | 0.1% (0.0%–3.0%) | 36.000 | 2.8% | -94.9% |
|  | No (model complement) | 99.9% (97.0%–100.0%) | — | — | — |
| Mohamed Belloumi — score in both halves | Yes | 1.4% (0.0%–5.4%) | 51.000 | 2.0% | -27.9% |
|  | No (model complement) | 98.6% (94.6%–100.0%) | — | — | — |
| Sorba Thomas — score in both halves | Yes | 0.2% (0.0%–3.2%) | 81.000 | 1.2% | -80.4% |
|  | No (model complement) | 99.8% (96.8%–100.0%) | — | — | — |
| James McAtee — score in both halves | Yes | 0.1% (0.0%–2.7%) | 121.000 | 0.8% | -91.6% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879220) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401879220) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=53.75&longitude=-0.37&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) (2026-12-02T02:59:49Z) · [Source 3](https://www.premierleague.com/en/news/4669660/202526-premier-league-line-up-confirmed) (2026-12-02T02:59:49Z) · [Source 4](https://www.nottinghamforest.co.uk/news/2026/december/01/forest-preview---to-hull-and-back/) (2026-12-02T02:59:49Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/306/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/306/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/393/schedule?season=2026) (2026-12-02T02:48:34Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/393/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878757](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878757) (2026-12-02T02:49:19Z)
- [ESPN box score 401878760](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878760) (2026-12-02T02:49:24Z)
- [ESPN box score 401878763](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878763) (2026-12-02T02:49:24Z)
- [ESPN box score 401878766](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878766) (2026-12-02T02:49:24Z)
- [ESPN box score 401878769](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878769) (2026-12-02T02:49:22Z)
- [ESPN box score 401878770](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878770) (2026-12-02T02:49:24Z)
- [ESPN box score 401878774](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878774) (2026-12-02T02:49:24Z)
- [ESPN box score 401878780](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878780) (2026-12-02T02:49:22Z)
- [ESPN box score 401878781](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878781) (2026-12-02T02:49:25Z)
- [ESPN box score 401879225](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879225) (2026-12-02T02:49:22Z)
- [ESPN box score 401879230](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879230) (2026-12-02T02:49:20Z)
- [ESPN box score 401879234](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879234) (2026-12-02T02:49:24Z)
- [ESPN box score 401879238](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879238) (2026-12-02T02:49:22Z)
- [ESPN box score 401879249](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879249) (2026-12-02T02:49:22Z)
- [ESPN box score 401879253](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879253) (2026-12-02T02:49:22Z)
- [ESPN box score 401879266](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879266) (2026-12-02T02:49:20Z)
- [ESPN box score 401879270](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879270) (2026-12-02T02:49:22Z)
- [ESPN box score 401879271](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879271) (2026-12-02T02:49:21Z)
- [ESPN box score 401879283](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879283) (2026-12-02T02:49:25Z)
- [ESPN box score 401879284](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879284) (2026-12-02T02:49:22Z)
- [ESPN box score 401879298](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879298) (2026-12-02T02:49:22Z)
- [ESPN box score 401879314](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879314) (2026-12-02T02:49:22Z)
- [ESPN box score 401879316](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879316) (2026-12-02T02:49:25Z)
- [ESPN box score 401879322](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879322) (2026-12-02T02:49:23Z)

</details>

## 7. Crystal Palace at Chelsea

Premier League · 02 Dec 19:30 UTC · Stamford Bridge · ESPN 401879222

**Primary prediction** · Match result (1X2), **Chelsea win at 55.8%**, medium confidence (range 42.8%–65.2%). Chelsea’s home territory and Palace’s high chances conceded give Xabi Alonso’s side repeated opportunities. The visitors have a shorter recovery window, even though their London trip is short.

**Most probable match winner** · Chelsea. The table below includes the draw.

**Highest probability among priced lines** · Crystal Palace goals 2.5 · Under (87.9%, 1.068, EV -6.1%). **Best estimated value across priced lines** · Jordan Henderson — score in both halves · Yes (2.8%, 111.000, EV +206.2%). Evidence weak, range 0.0%–8.0%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Chelsea lost at Forest after the 4–1 defeat at Leeds. Palace lost 3–2 to Hull after beating Real Sociedad 2–1 in Europe. Chelsea confirmed João Pedro and Reece James remain out, with Maxence Lacroix, Jorrel Hato, Aaron Anselmino and Jamie Gittens also unavailable. Frank said Takehiro Tomiyasu was nearing a return. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) [Source 3](https://www.cpfc.co.uk/news/match-previews/) [Source 4](https://www.chelseafc.com/en/news/article/xabi-alonso-confirms-chelsea-team-news-for-crystal-palace?ssoc=1)
- **Home case** · Chelsea’s home territory and Palace’s high chances conceded give Xabi Alonso’s side repeated opportunities. The visitors have a shorter recovery window, even though their London trip is short.
- **Away case** · Thomas Frank can let Chelsea have the ball and attack on transition. Chelsea had no league wins in their first four matches with at least 60% possession, a small but tactically relevant sample.
- **Context and form challenge** · Downweight Chelsea’s scoring above xG and account for its absences. Palace’s coaching change puts a limit on the predictive usefulness of old aggregates. Frank’s previous Stamford Bridge record came with Brentford.
- **Score model challenge** · The shared-pace score stress gives Chelsea win 55.5%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 53.9% and hit 8/13. Small sample and probability-matched only.
- **Consensus** · Blended Chelsea win 55.8% / xG-led Chelsea win 51.7% / Goals-led Chelsea win 61.7% / Rapid current season Chelsea win 52.2%. The xG-led, goals-led and rapid-form fits keep the same leading result. Chelsea win is the leading 1X2 result at 55.8%. Chelsea’s home territory and Palace’s high chances conceded give Xabi Alonso’s side repeated opportunities. The visitors have a shorter recovery window, even though their London trip is short. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Jordan Henderson — score in both halves, Yes at +206.2%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Chelsea | 12 MP, GF/GA 1.83/1.92, xG/xGA 1.27/1.59 | GF/GA 1.00/2.00, xG/xGA 1.19/1.70 | 52% possession, SoT for/against 5.2/5.6, corners for/against 5.0/4.7 | 120 hours from Premier League kickoff on 27 Nov 20:00 UTC. Prior eight days include 1 completed or scheduled matches, with away venues in Nottingham, England. Next scheduled kickoff is 65 hours later (Premier League). |
| Crystal Palace | 12 MP, GF/GA 1.17/2.50, xG/xGA 1.39/2.10 | GF/GA 1.00/2.60, xG/xGA 1.44/2.08 | 46% possession, SoT for/against 3.9/6.2, corners for/against 3.7/6.6 | 77 hours from Premier League kickoff on 29 Nov 14:05 UTC. Prior eight days include 2 completed or scheduled matches, all at home. Next scheduled kickoff is 68 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 25 Jan 2026 Crystal Palace 1–3 Chelsea. 17 Aug 2025 Chelsea 0–0 Crystal Palace.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Chelsea** (4-2-3-1) · Emiliano Martínez, Moisés Caicedo, Wesley Fofana, Pep Chavarría, Josh Acheampong, Cole Palmer, Jordan Henderson, Romeo Lavia, Danny Welbeck, Morgan Rogers, Pedro Neto. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879225)
- **Crystal Palace** (4-2-3-1) · Dean Henderson, Chris Richards, Axel Disasi, Tyrick Mitchell, Óscar Mingueza, Daichi Kamada, Adam Wharton, Jefferson Lerma, Jørgen Strand Larsen, Evann Guessand, Dwight McNeil. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879230)

**Weather** · 9°C near kickoff, 0.2 mm of precipitation and 27 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=51.48&longitude=-0.19&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Chelsea win | 55.8% (42.8%–65.2%) | 1.588 | 63.0% | -11.4% |
|  | Draw | 21.6% (15.8%–27.1%) | 4.500 | 22.2% | -2.8% |
|  | Crystal Palace win | 22.6% (15.5%–33.7%) | 5.250 | 19.0% | +18.7% |
| Match goals 3.5 | Over | 39.6% (27.6%–51.5%) | 2.200 | 45.5% | -12.8% |
|  | Under | 60.4% (48.5%–72.4%) | 1.667 | 60.0% | +0.6% |
| Chelsea -0.5 / Crystal Palace +0.5 | Chelsea -0.5 | 55.8% (42.8%–65.2%) | 1.526 | 65.5% | -14.8% |
|  | Crystal Palace +0.5 | 44.2% (34.8%–57.2%) | 2.350 | 42.6% | +3.9% |
| Both teams to score | Yes | 60.4% (45.7%–74.5%) | 1.571 | 63.6% | -5.1% |
|  | No | 39.6% (25.5%–54.3%) | 2.400 | 41.7% | -4.9% |
| First-half result | Chelsea win | 46.5% (35.7%–55.8%) | 2.000 | 50.0% | -6.9% |
|  | Draw | 36.5% (29.0%–44.3%) | 2.550 | 39.2% | -6.8% |
|  | Crystal Palace win | 16.9% (10.6%–25.3%) | 4.800 | 20.8% | -18.8% |
| Second-half result | Chelsea win | 41.9% (30.5%–51.1%) | 1.800 | 55.6% | -24.6% |
|  | Draw | 32.3% (25.7%–39.4%) | 2.900 | 34.5% | -6.3% |
|  | Crystal Palace win | 25.8% (18.5%–36.1%) | 4.500 | 22.2% | +16.1% |
| Chelsea goals 0.5 | Over | 86.4% (78.5%–93.4%) | 1.066 | 93.8% | -7.9% |
|  | Under | 13.6% (6.6%–21.5%) | 6.700 | 14.9% | -8.9% |
| Chelsea goals 1.5 | Over | 59.3% (47.7%–70.3%) | 1.442 | 69.3% | -14.5% |
|  | Under | 40.7% (29.7%–52.3%) | 2.530 | 39.5% | +3.1% |
| Chelsea goals 2.5 | Over | 32.2% (21.2%–43.8%) | 2.360 | 42.4% | -24.0% |
|  | Under | 67.8% (56.2%–78.8%) | 1.505 | 66.4% | +2.1% |
| Crystal Palace goals 0.5 | Over | 69.9% (61.7%–79.4%) | 1.388 | 72.1% | -3.0% |
|  | Under | 30.1% (20.6%–38.3%) | 2.730 | 36.6% | -17.8% |
| Crystal Palace goals 1.5 | Over | 33.8% (25.0%–45.1%) | 2.780 | 36.0% | -6.2% |
|  | Under | 66.2% (54.9%–75.0%) | 1.375 | 72.8% | -8.9% |
| Crystal Palace goals 2.5 | Over | 12.1% (5.6%–20.7%) | 6.640 | 15.1% | -19.9% |
|  | Under | 87.9% (79.3%–94.4%) | 1.068 | 93.7% | -6.1% |
| Match corners 8.5 | Over | 66.1% (44.7%–84.4%) | 1.385 | 72.2% | -8.5% |
|  | Under | 33.9% (15.6%–55.3%) | 2.800 | 35.7% | -5.0% |
| Match corners 9.5 | Over | 54.6% (33.1%–74.8%) | 1.645 | 60.8% | -10.2% |
|  | Under | 45.4% (25.2%–66.9%) | 2.100 | 47.6% | -4.6% |
| Match corners 10.5 | Over | 43.2% (22.2%–64.0%) | 2.000 | 50.0% | -13.6% |
|  | Under | 56.8% (36.0%–77.8%) | 1.714 | 58.3% | -2.6% |
| Chelsea corners 6.5 | Over | 44.6% (26.5%–62.4%) | 1.870 | 53.5% | -16.6% |
|  | Under | 55.4% (37.6%–73.5%) | 1.833 | 54.5% | +1.6% |
| Crystal Palace corners 3.5 | Over | 51.8% (36.1%–66.6%) | 1.909 | 52.4% | -1.2% |
|  | Under | 48.2% (33.4%–63.9%) | 1.800 | 55.6% | -13.2% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Danny Welbeck — first goalscorer | Yes | 3.2% (0.0%–7.5%) | 5.750 | 17.4% | -81.4% |
|  | No (model complement) | 96.8% (92.5%–100.0%) | — | — | — |
| Danny Welbeck — anytime scorer | Yes | 3.4% (0.0%–9.8%) | 2.350 | 42.6% | -92.1% |
|  | No (model complement) | 96.6% (90.2%–100.0%) | — | — | — |
| Danny Welbeck — two or more goals | Yes | 0.1% (0.0%–2.8%) | 8.500 | 11.8% | -99.2% |
|  | No (model complement) | 99.9% (97.2%–100.0%) | — | — | — |
| Morgan Rogers — first goalscorer | Yes | 15.1% (7.1%–23.7%) | 6.500 | 15.4% | -1.6% |
|  | No (model complement) | 84.9% (76.3%–92.9%) | — | — | — |
| Morgan Rogers — anytime scorer | Yes | 37.3% (20.1%–50.8%) | 2.600 | 38.5% | -3.1% |
|  | No (model complement) | 62.7% (49.2%–79.9%) | — | — | — |
| Morgan Rogers — two or more goals | Yes | 8.0% (0.3%–16.7%) | 10.500 | 9.5% | -15.8% |
|  | No (model complement) | 92.0% (83.3%–99.7%) | — | — | — |
| Cole Palmer — first goalscorer | Yes | 10.8% (4.3%–17.7%) | 7.500 | 13.3% | -18.8% |
|  | No (model complement) | 89.2% (82.3%–95.7%) | — | — | — |
| Cole Palmer — anytime scorer | Yes | 28.3% (14.2%–40.1%) | 2.850 | 35.1% | -19.5% |
|  | No (model complement) | 71.7% (59.9%–85.8%) | — | — | — |
| Cole Palmer — two or more goals | Yes | 4.4% (0.0%–10.7%) | 13.000 | 7.7% | -42.3% |
|  | No (model complement) | 95.6% (89.3%–100.0%) | — | — | — |
| Jean-Philippe Mateta — first goalscorer | Yes | 2.0% (0.0%–5.9%) | 8.000 | 12.5% | -84.0% |
|  | No (model complement) | 98.0% (94.1%–100.0%) | — | — | — |
| Jean-Philippe Mateta — anytime scorer | Yes | 4.3% (0.0%–10.6%) | 2.950 | 33.9% | -87.3% |
|  | No (model complement) | 95.7% (89.4%–100.0%) | — | — | — |
| Jean-Philippe Mateta — two or more goals | Yes | 0.1% (0.0%–2.9%) | 14.000 | 7.1% | -98.3% |
|  | No (model complement) | 99.9% (97.1%–100.0%) | — | — | — |
| Pedro Neto — first goalscorer | Yes | 14.0% (6.2%–22.4%) | 9.000 | 11.1% | +26.3% |
|  | No (model complement) | 86.0% (77.6%–93.8%) | — | — | — |
| Pedro Neto — anytime scorer | Yes | 29.8% (14.0%–44.3%) | 3.350 | 29.9% | -0.3% |
|  | No (model complement) | 70.2% (55.7%–86.0%) | — | — | — |
| Pedro Neto — two or more goals | Yes | 5.5% (0.0%–13.4%) | 17.000 | 5.9% | -6.6% |
|  | No (model complement) | 94.5% (86.6%–100.0%) | — | — | — |
| Geovany Quenda — first goalscorer | Yes | 5.0% (0.5%–9.9%) | 9.500 | 10.5% | -52.2% |
|  | No (model complement) | 95.0% (90.1%–99.5%) | — | — | — |
| Geovany Quenda — anytime scorer | Yes | 4.5% (0.0%–12.5%) | 3.450 | 29.0% | -84.6% |
|  | No (model complement) | 95.5% (87.5%–100.0%) | — | — | — |
| Geovany Quenda — two or more goals | Yes | 0.2% (0.0%–3.2%) | 18.000 | 5.6% | -96.3% |
|  | No (model complement) | 99.8% (96.8%–100.0%) | — | — | — |
| Eddie Nketiah — first goalscorer | Yes | 4.0% (0.0%–9.1%) | 9.500 | 10.5% | -62.0% |
|  | No (model complement) | 96.0% (90.9%–100.0%) | — | — | — |
| Eddie Nketiah — anytime scorer | Yes | 5.4% (0.0%–14.2%) | 3.550 | 28.2% | -80.9% |
|  | No (model complement) | 94.6% (85.8%–100.0%) | — | — | — |
| Eddie Nketiah — two or more goals | Yes | 0.2% (0.0%–3.3%) | 20.000 | 5.0% | -96.3% |
|  | No (model complement) | 99.8% (96.7%–100.0%) | — | — | — |
| Evann Guessand — first goalscorer | Yes | 2.6% (0.0%–6.3%) | 19.000 | 5.3% | -51.5% |
|  | No (model complement) | 97.4% (93.7%–100.0%) | — | — | — |
| Evann Guessand — anytime scorer | Yes | 4.5% (0.0%–10.8%) | 6.500 | 15.4% | -70.8% |
|  | No (model complement) | 95.5% (89.2%–100.0%) | — | — | — |
| Evann Guessand — two or more goals | Yes | 0.1% (0.0%–2.9%) | 56.000 | 1.8% | -92.1% |
|  | No (model complement) | 99.9% (97.1%–100.0%) | — | — | — |
| Danny Welbeck — score in both halves | Yes | 0.0% (0.0%–2.6%) | 15.000 | 6.7% | -99.7% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Morgan Rogers — score in both halves | Yes | 4.3% (0.0%–10.4%) | 18.000 | 5.6% | -22.3% |
|  | No (model complement) | 95.7% (89.6%–100.0%) | — | — | — |
| Cole Palmer — score in both halves | Yes | 2.3% (0.0%–6.9%) | 23.000 | 4.3% | -46.2% |
|  | No (model complement) | 97.7% (93.1%–100.0%) | — | — | — |
| Jean-Philippe Mateta — score in both halves | Yes | 0.0% (0.0%–2.7%) | 23.000 | 4.3% | -98.9% |
|  | No (model complement) | 100.0% (97.3%–100.0%) | — | — | — |
| Geovany Quenda — score in both halves | Yes | 0.1% (0.0%–2.7%) | 31.000 | 3.2% | -97.4% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Pedro Neto — score in both halves | Yes | 2.8% (0.0%–8.2%) | 31.000 | 3.2% | -12.4% |
|  | No (model complement) | 97.2% (91.8%–100.0%) | — | — | — |
| Eddie Nketiah — score in both halves | Yes | 0.0% (0.0%–2.6%) | 36.000 | 2.8% | -99.0% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Evann Guessand — score in both halves | Yes | 0.1% (0.0%–2.6%) | 91.000 | 1.1% | -95.1% |
|  | No (model complement) | 99.9% (97.4%–100.0%) | — | — | — |
| Jordan Henderson — score in both halves | Yes | 2.8% (0.0%–8.0%) | 111.000 | 0.9% | +206.2% |
|  | No (model complement) | 97.2% (92.0%–100.0%) | — | — | — |
| Dwight McNeil — score in both halves | Yes | 0.0% (0.0%–2.6%) | 111.000 | 0.9% | -97.5% |
|  | No (model complement) | 100.0% (97.4%–100.0%) | — | — | — |
| Daichi Kamada — score in both halves | Yes | 0.2% (0.0%–2.9%) | 131.000 | 0.8% | -77.7% |
|  | No (model complement) | 99.8% (97.1%–100.0%) | — | — | — |
| Romeo Lavia — score in both halves | Yes | 0.5% (0.0%–3.6%) | 181.000 | 0.6% | -7.7% |
|  | No (model complement) | 99.5% (96.4%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879222) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401879222) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=51.48&longitude=-0.19&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) (2026-12-02T02:59:49Z) · [Source 3](https://www.cpfc.co.uk/news/match-previews/) (2026-12-02T03:06:24Z) · [Source 4](https://www.chelseafc.com/en/news/article/xabi-alonso-confirms-chelsea-team-news-for-crystal-palace?ssoc=1) (2026-12-02T02:59:48Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/363/schedule?season=2026) (2026-12-02T02:48:34Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/363/schedule?season=2026&fixture=true) (2026-12-02T02:48:34Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/384/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/384/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878761](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878761) (2026-12-02T02:49:20Z)
- [ESPN box score 401878767](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878767) (2026-12-02T02:49:25Z)
- [ESPN box score 401878771](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878771) (2026-12-02T02:49:26Z)
- [ESPN box score 401878775](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878775) (2026-12-02T02:49:24Z)
- [ESPN box score 401879225](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879225) (2026-12-02T02:49:22Z)
- [ESPN box score 401879230](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879230) (2026-12-02T02:49:20Z)
- [ESPN box score 401879235](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879235) (2026-12-02T02:49:20Z)
- [ESPN box score 401879236](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879236) (2026-12-02T02:49:26Z)
- [ESPN box score 401879239](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879239) (2026-12-02T02:49:20Z)
- [ESPN box score 401879243](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879243) (2026-12-02T02:49:20Z)
- [ESPN box score 401879248](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879248) (2026-12-02T02:49:23Z)
- [ESPN box score 401879254](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879254) (2026-12-02T02:49:20Z)
- [ESPN box score 401879261](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879261) (2026-12-02T02:49:20Z)
- [ESPN box score 401879266](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879266) (2026-12-02T02:49:20Z)
- [ESPN box score 401879273](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879273) (2026-12-02T02:49:20Z)
- [ESPN box score 401879275](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879275) (2026-12-02T02:49:24Z)
- [ESPN box score 401879281](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879281) (2026-12-02T02:49:21Z)
- [ESPN box score 401879283](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879283) (2026-12-02T02:49:25Z)
- [ESPN box score 401879289](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879289) (2026-12-02T02:49:20Z)
- [ESPN box score 401879292](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879292) (2026-12-02T02:49:25Z)
- [ESPN box score 401879294](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879294) (2026-12-02T02:49:19Z)
- [ESPN box score 401879300](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879300) (2026-12-02T02:49:20Z)
- [ESPN box score 401879317](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879317) (2026-12-02T02:49:25Z)
- [ESPN box score 401879318](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879318) (2026-12-02T02:49:25Z)

</details>

## 8. Brighton & Hove Albion at AFC Bournemouth

Premier League · 02 Dec 20:15 UTC · Vitality Stadium · ESPN 401879223

**Primary prediction** · Match result (1X2), **AFC Bournemouth win at 42.8%**, low confidence (range 33.2%–51.2%). Bournemouth can force turnovers and attack Brighton before its shape resets. Its recent xG keeps the case credible after adjusting for finishing regression.

**Most probable match winner** · AFC Bournemouth. The table below includes the draw.

**Highest probability among priced lines** · Brighton & Hove Albion goals 2.5 · Under (84.7%, 1.112, EV -5.8%). **Best estimated value across priced lines** · Match corners 7.5 · Under (35.5%, 3.450, EV +22.5%). Evidence weak, range 17.6%–56.1%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Marco Rose’s Bournemouth entered on an 11-match winning run across competitions, most recently winning at Fulham and Celta. Justin Kluivert scored the winner at Fulham then received a second yellow, costing Bournemouth an attacking bench option. Brighton lost to Hull and Newcastle between European fixtures. Fabian Hürzeler confirmed Lewis Dunk out and reported ankle issues for Mats Wieffer and Luka Vušković. [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) [Source 3](https://www.afcb.co.uk/news/2026/november/29/match-report-v-fulham/) [Source 4](https://www.brightonandhovealbion.com/media-article/bournemouth-team-news-dunk-misses-out) [Source 5](https://www.brightonandhovealbion.com/media-article/every-word-from-fabian-hurzelers-pre-bournemouth-press-conference)
- **Home case** · Bournemouth can force turnovers and attack Brighton before its shape resets. Its recent xG keeps the case credible after adjusting for finishing regression.
- **Away case** · Brighton’s recent scoring decline is sharper than its chance-production decline. Their season shot creation and passing can beat the press, while Bournemouth also bring European minutes from last Thursday.
- **Context and form challenge** · The headline run spans different competitions and opponent levels. Both models backed by results and xG give Bournemouth a plurality, but under a goals-only weighting it is nearly even with Brighton. Avoid treating Brighton’s calendar-month pattern as causal.
- **Score model challenge** · The shared-pace score stress gives AFC Bournemouth win 42.5%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 42.3% and hit 7/15. Small sample and probability-matched only.
- **Consensus** · Blended AFC Bournemouth win 42.8% / xG-led AFC Bournemouth win 46.0% / Goals-led AFC Bournemouth win 38.8% / Rapid current season AFC Bournemouth win 47.1%. The xG-led, goals-led and rapid-form fits keep the same leading result. AFC Bournemouth win is the leading 1X2 result at 42.8%. Bournemouth can force turnovers and attack Brighton before its shape resets. Its recent xG keeps the case credible after adjusting for finishing regression. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match corners 7.5, Under at +22.5%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| AFC Bournemouth | 12 MP, GF/GA 1.67/1.25, xG/xGA 1.89/1.25 | GF/GA 2.20/0.40, xG/xGA 2.08/1.35 | 48% possession, SoT for/against 5.2/3.2, corners for/against 4.7/3.8 | 78 hours from Premier League kickoff on 29 Nov 14:05 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Vigo, Spain, London, England. Next scheduled kickoff is 67 hours later (Premier League). |
| Brighton & Hove Albion | 12 MP, GF/GA 2.17/0.83, xG/xGA 1.94/1.37 | GF/GA 0.60/1.00, xG/xGA 1.68/1.25 | 61% possession, SoT for/against 5.7/3.3, corners for/against 4.8/4.8 | 78 hours from Premier League kickoff on 29 Nov 14:05 UTC. Prior eight days include 2 completed or scheduled matches, all at home. Next scheduled kickoff is 69 hours later (Premier League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 19 Jan 2026 Brighton & Hove Albion 1–1 AFC Bournemouth. 13 Sep 2025 AFC Bournemouth 2–1 Brighton & Hove Albion.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **AFC Bournemouth** (4-2-3-1) · Djordje Petrovic, António Silva, James Hill, Adrien Truffert, Adam Smith, Junior Kroupi, Ryan Christie, Tyler Adams, Evanilson, Marcus Tavernier, Rayan. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879228)
- **Brighton & Hove Albion** (4-2-3-1) · Bart Verbruggen, Michael Svoboda, Luka Vuskovic, Olivier Boscagli, Ferdi Kadioglu, Yasin Ayari, Chema Andrés, Pascal Gross, Georginio Rutter, Maxim De Cuyper, Diego Gómez. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879231)

**Weather** · 9°C near kickoff, 0.8 mm of precipitation and 34 km/h gusts in the kickoff-hour forecast. Wet or gusty conditions could make aerial and set-piece play less predictable. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=50.74&longitude=-1.84&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Amine Adli (fewer than 120 observed minutes) · Assists (no verified quote on the ESPN DraftKings board) · David Brooks (fewer than 120 observed minutes) · Femi Azeez (fewer than three usable appearances for this club) · Promise David (fewer than three usable appearances for this club) · Stefanos Tzimas (reported unavailable) · Yankuba Minteh (fewer than 120 observed minutes).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | AFC Bournemouth win | 42.8% (33.2%–51.2%) | 2.150 | 46.5% | -8.0% |
|  | Draw | 24.5% (19.0%–30.1%) | 3.600 | 27.8% | -11.7% |
|  | Brighton & Hove Albion win | 32.7% (25.2%–41.9%) | 3.300 | 30.3% | +7.9% |
| Match goals 2.5 | Over | 55.8% (43.8%–66.9%) | 1.667 | 60.0% | -7.0% |
|  | Under | 44.2% (33.1%–56.2%) | 2.200 | 45.5% | -2.7% |
| AFC Bournemouth -0.5 / Brighton & Hove Albion +0.5 | AFC Bournemouth -0.5 | 42.8% (33.2%–51.2%) | 2.050 | 48.8% | -12.3% |
|  | Brighton & Hove Albion +0.5 | 57.2% (48.8%–66.8%) | 1.690 | 59.2% | -3.3% |
| Both teams to score | Yes | 58.6% (43.7%–72.7%) | 1.556 | 64.3% | -8.9% |
|  | No | 41.4% (27.3%–56.3%) | 2.400 | 41.7% | -0.6% |
| First-half result | AFC Bournemouth win | 37.3% (28.9%–45.2%) | 2.600 | 38.5% | -2.9% |
|  | Draw | 40.6% (33.3%–48.4%) | 2.250 | 44.4% | -8.7% |
|  | Brighton & Hove Albion win | 22.1% (15.6%–29.5%) | 3.550 | 28.2% | -21.6% |
| Second-half result | AFC Bournemouth win | 32.3% (23.7%–40.3%) | 2.400 | 41.7% | -22.5% |
|  | Draw | 34.4% (27.7%–41.6%) | 2.500 | 40.0% | -14.0% |
|  | Brighton & Hove Albion win | 33.3% (26.0%–41.9%) | 3.300 | 30.3% | +9.9% |
| AFC Bournemouth goals 0.5 | Over | 79.2% (71.4%–86.3%) | 1.156 | 86.5% | -8.4% |
|  | Under | 20.8% (13.7%–28.6%) | 4.470 | 22.4% | -7.1% |
| AFC Bournemouth goals 1.5 | Over | 46.6% (36.7%–56.0%) | 1.833 | 54.5% | -14.6% |
|  | Under | 53.4% (44.0%–63.3%) | 1.840 | 54.3% | -1.7% |
| AFC Bournemouth goals 2.5 | Over | 20.9% (12.7%–29.4%) | 3.630 | 27.5% | -24.0% |
|  | Under | 79.1% (70.6%–87.3%) | 1.232 | 81.2% | -2.6% |
| Brighton & Hove Albion goals 0.5 | Over | 73.9% (65.9%–81.3%) | 1.273 | 78.5% | -5.9% |
|  | Under | 26.1% (18.7%–34.1%) | 3.310 | 30.2% | -13.8% |
| Brighton & Hove Albion goals 1.5 | Over | 38.9% (29.6%–47.9%) | 2.330 | 42.9% | -9.4% |
|  | Under | 61.1% (52.1%–70.4%) | 1.515 | 66.0% | -7.4% |
| Brighton & Hove Albion goals 2.5 | Over | 15.3% (8.2%–22.8%) | 5.300 | 18.9% | -18.7% |
|  | Under | 84.7% (77.2%–91.8%) | 1.112 | 89.9% | -5.8% |
| Match corners 7.5 | Over | 64.5% (43.9%–82.4%) | 1.270 | 78.7% | -18.1% |
|  | Under | 35.5% (17.6%–56.1%) | 3.450 | 29.0% | +22.5% |
| Match corners 8.5 | Over | 52.0% (31.5%–71.6%) | 1.476 | 67.7% | -23.2% |
|  | Under | 48.0% (28.4%–68.5%) | 2.500 | 40.0% | +19.9% |
| Match corners 9.5 | Over | 39.9% (20.1%–59.7%) | 1.769 | 56.5% | -29.4% |
|  | Under | 60.1% (40.3%–79.9%) | 1.909 | 52.4% | +14.7% |
| AFC Bournemouth corners 4.5 | Over | 57.6% (40.3%–73.5%) | 1.667 | 60.0% | -4.0% |
|  | Under | 42.4% (26.5%–59.7%) | 2.100 | 47.6% | -10.9% |
| Brighton & Hove Albion corners 4.5 | Over | 32.3% (18.0%–46.7%) | 1.952 | 51.2% | -37.0% |
|  | Under | 67.7% (53.3%–82.0%) | 1.769 | 56.5% | +19.8% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Marcus Tavernier — first goalscorer | Yes | 12.7% (5.4%–20.5%) | 7.500 | 13.3% | -4.7% |
|  | No (model complement) | 87.3% (79.5%–94.6%) | — | — | — |
| Marcus Tavernier — anytime scorer | Yes | 29.5% (14.9%–42.5%) | 3.100 | 32.3% | -8.5% |
|  | No (model complement) | 70.5% (57.5%–85.1%) | — | — | — |
| Marcus Tavernier — two or more goals | Yes | 4.9% (0.0%–11.8%) | 15.000 | 6.7% | -26.7% |
|  | No (model complement) | 95.1% (88.2%–100.0%) | — | — | — |
| Charalambos Kostoulas — first goalscorer | Yes | 6.7% (1.4%–12.3%) | 8.000 | 12.5% | -46.4% |
|  | No (model complement) | 93.3% (87.7%–98.6%) | — | — | — |
| Charalambos Kostoulas — anytime scorer | Yes | 14.2% (3.9%–25.5%) | 3.150 | 31.7% | -55.1% |
|  | No (model complement) | 85.8% (74.5%–96.1%) | — | — | — |
| Charalambos Kostoulas — two or more goals | Yes | 1.2% (0.0%–5.6%) | 15.000 | 6.7% | -81.6% |
|  | No (model complement) | 98.8% (94.4%–100.0%) | — | — | — |
| Georginio Rutter — first goalscorer | Yes | 3.3% (0.0%–7.4%) | 8.500 | 11.8% | -71.5% |
|  | No (model complement) | 96.7% (92.6%–100.0%) | — | — | — |
| Georginio Rutter — anytime scorer | Yes | 5.0% (0.0%–11.6%) | 3.500 | 28.6% | -82.4% |
|  | No (model complement) | 95.0% (88.4%–100.0%) | — | — | — |
| Georginio Rutter — two or more goals | Yes | 0.2% (0.0%–3.1%) | 19.000 | 5.3% | -95.7% |
|  | No (model complement) | 99.8% (96.9%–100.0%) | — | — | — |
| Jack Hinshelwood — first goalscorer | Yes | 10.0% (2.0%–18.3%) | 11.000 | 9.1% | +9.7% |
|  | No (model complement) | 90.0% (81.7%–98.0%) | — | — | — |
| Jack Hinshelwood — anytime scorer | Yes | 13.0% (0.1%–27.6%) | 4.400 | 22.7% | -42.8% |
|  | No (model complement) | 87.0% (72.4%–99.9%) | — | — | — |
| Jack Hinshelwood — two or more goals | Yes | 1.1% (0.0%–6.2%) | 29.000 | 3.4% | -68.4% |
|  | No (model complement) | 98.9% (93.8%–100.0%) | — | — | — |
| Marcus Tavernier — score in both halves | Yes | 2.6% (0.0%–7.6%) | 26.000 | 3.8% | -33.0% |
|  | No (model complement) | 97.4% (92.4%–100.0%) | — | — | — |
| Charalambos Kostoulas — score in both halves | Yes | 0.6% (0.0%–3.8%) | 26.000 | 3.8% | -85.3% |
|  | No (model complement) | 99.4% (96.2%–100.0%) | — | — | — |
| Georginio Rutter — score in both halves | Yes | 0.1% (0.0%–2.7%) | 31.000 | 3.2% | -96.8% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |
| Jack Hinshelwood — score in both halves | Yes | 0.2% (0.0%–3.3%) | 46.000 | 2.2% | -92.5% |
|  | No (model complement) | 99.8% (96.7%–100.0%) | — | — | — |
| Pascal Gross — score in both halves | Yes | 0.7% (0.0%–3.8%) | 61.000 | 1.6% | -60.0% |
|  | No (model complement) | 99.3% (96.2%–100.0%) | — | — | — |
| Yasin Ayari — score in both halves | Yes | 0.6% (0.0%–3.9%) | 61.000 | 1.6% | -61.1% |
|  | No (model complement) | 99.4% (96.1%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879223) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401879223) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/E0.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=50.74&longitude=-1.84&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.premierleague.com/en/news/4675097/all-380-fixtures-for-season-2026-27) (2026-12-02T02:59:49Z) · [Source 2](https://www.premierleague.com/en/news/4777333/ten-key-questions-for-matchweek-13-fixtures-in-2026-27-premier-league-season) (2026-12-02T02:59:49Z) · [Source 3](https://www.afcb.co.uk/news/2026/november/29/match-report-v-fulham/) (2026-12-02T03:06:24Z) · [Source 4](https://www.brightonandhovealbion.com/media-article/bournemouth-team-news-dunk-misses-out) (2026-12-02T02:59:49Z) · [Source 5](https://www.brightonandhovealbion.com/media-article/every-word-from-fabian-hurzelers-pre-bournemouth-press-conference) (2026-12-02T02:59:49Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/349/schedule?season=2026) (2026-12-02T02:48:35Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/349/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/331/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/331/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401878759](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878759) (2026-12-02T02:49:24Z)
- [ESPN box score 401878765](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878765) (2026-12-02T02:49:25Z)
- [ESPN box score 401878772](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878772) (2026-12-02T02:49:20Z)
- [ESPN box score 401878775](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401878775) (2026-12-02T02:49:24Z)
- [ESPN box score 401879228](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879228) (2026-12-02T02:49:24Z)
- [ESPN box score 401879231](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879231) (2026-12-02T02:49:20Z)
- [ESPN box score 401879234](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879234) (2026-12-02T02:49:24Z)
- [ESPN box score 401879238](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879238) (2026-12-02T02:49:22Z)
- [ESPN box score 401879244](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879244) (2026-12-02T02:49:24Z)
- [ESPN box score 401879245](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879245) (2026-12-02T02:49:19Z)
- [ESPN box score 401879251](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879251) (2026-12-02T02:49:24Z)
- [ESPN box score 401879252](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879252) (2026-12-02T02:49:23Z)
- [ESPN box score 401879261](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879261) (2026-12-02T02:49:20Z)
- [ESPN box score 401879263](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879263) (2026-12-02T02:49:20Z)
- [ESPN box score 401879274](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879274) (2026-12-02T02:49:25Z)
- [ESPN box score 401879276](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879276) (2026-12-02T02:49:24Z)
- [ESPN box score 401879282](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879282) (2026-12-02T02:49:25Z)
- [ESPN box score 401879285](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879285) (2026-12-02T02:49:24Z)
- [ESPN box score 401879286](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879286) (2026-12-02T02:49:21Z)
- [ESPN box score 401879290](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879290) (2026-12-02T02:49:25Z)
- [ESPN box score 401879296](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879296) (2026-12-02T02:49:24Z)
- [ESPN box score 401879297](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879297) (2026-12-02T02:49:26Z)
- [ESPN box score 401879317](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879317) (2026-12-02T02:49:25Z)
- [ESPN box score 401879320](https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879320) (2026-12-02T02:49:19Z)

</details>

## 9. Real Madrid at Real Sociedad

LaLiga · 02 Dec 18:00 UTC · Reale Arena · ESPN 401882698

**Primary prediction** · Match result (1X2), **Real Madrid win at 57.6%**, medium confidence (range 47.1%–67.5%). Mourinho’s side has the clearest attack-versus-defense edge. Madrid create more and prevent higher-quality chances, and Sociedad have a shorter recovery window following their European trip.

**Most probable match winner** · Real Madrid. The table below includes the draw.

**Highest probability among priced lines** · Real Madrid goals 0.5 · Over (88.8%, 1.020, EV -9.4%). **Best estimated value across priced lines** · Match result · Real Sociedad win (22.2%, 6.500, EV +44.1%). Evidence moderate, range 13.8%–31.2%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Real Madrid lost 2–1 at home to Alavés after winning 5–1 at PSV. Sociedad lost 4–2 to Sevilla and 3–2 at Racing with a Palace trip in between. Madrid confirmed its arrival in San Sebastián on December 1 after a one-hour flight. Pellegrino Matarazzo released a match squad after closed training, and Madrid included Courtois, Mbappé and Vinícius Júnior in their traveling squad. [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-23) [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) [Source 3](https://www.realmadrid.com/es-ES/noticias/futbol/primer-equipo/convocatorias/convocatoria-del-real-madrid-ante-la-real-sociedad-01-12-2026) [Source 4](https://www.realmadrid.com/es-ES/noticias/futbol/primer-equipo/actualidad/el-real-madrid-ya-esta-en-san-sebastian-01-12-2026) [Source 5](https://www.realsociedad.eus/es/noticias/detalle/la-lista-para-recibir-al-real-madrid-6) [Source 6](https://www.realmadrid.com/es-ES/noticias/futbol/primer-equipo/ruedas-de-prensa/rueda-de-prensa-de-mourinho-pre-real-sociedad-real-madrid-j23-liga-01-12-2026)
- **Home case** · Sociedad’s recent chance creation remains substantial and they generate corners. Home support and a respectable front-foot spell can create a high-variance game, as Alavés showed Madrid can be beaten.
- **Away case** · Mourinho’s side has the clearest attack-versus-defense edge. Madrid create more and prevent higher-quality chances, and Sociedad have a shorter recovery window following their European trip.
- **Context and form challenge** · Alavés’ result warns against treating Madrid as a lock. Sociedad’s xG attack has improved even as results deteriorated, so use both sides’ chance data before judging the handicap or total.
- **Score model challenge** · The shared-pace score stress gives Real Madrid win 57.3%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 56.6% and hit 11/15. Small sample and probability-matched only.
- **Consensus** · Blended Real Madrid win 57.6% / xG-led Real Madrid win 57.5% / Goals-led Real Madrid win 58.8% / Rapid current season Real Madrid win 55.6%. The xG-led, goals-led and rapid-form fits keep the same leading result. Real Madrid win is the leading 1X2 result at 57.6%. Mourinho’s side has the clearest attack-versus-defense edge. Madrid create more and prevent higher-quality chances, and Sociedad have a shorter recovery window following their European trip. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match result, Real Sociedad win at +44.1%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Real Sociedad | 14 MP, GF/GA 1.79/1.93, xG/xGA 1.57/1.73 | GF/GA 1.60/2.00, xG/xGA 2.00/1.85 | 53% possession, SoT for/against 5.4/5.6, corners for/against 6.9/4.9 | 70 hours from LALIGA kickoff on 29 Nov 20:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in London, England. Next scheduled kickoff is 72 hours later (LALIGA). |
| Real Madrid | 14 MP, GF/GA 2.43/0.93, xG/xGA 2.52/1.00 | GF/GA 2.20/0.80, xG/xGA 2.67/1.02 | 55% possession, SoT for/against 7.3/3.9, corners for/against 6.9/3.6 | 94 hours from LALIGA kickoff on 28 Nov 20:00 UTC. Prior eight days include 2 completed or scheduled matches, all at home. Next scheduled kickoff is 93 hours later (LALIGA). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 26 Aug 2026 Real Madrid 4–1 Real Sociedad. 14 Feb 2026 Real Madrid 4–1 Real Sociedad.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Real Sociedad** (4-2-3-1) · Álex Remiro, Mamadou Sarr, Jon Martín, Sergio Gómez, Jon Aramburu, Luka Sucic, Carlos Soler, Jon Gorrotxategi, Orri Óskarsson, Gonçalo Guedes, Takefusa Kubo. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882788)
- **Real Madrid** (4-2-3-1) · Thibaut Courtois, Dean Huijsen, Ibrahima Konaté, Marc Cucurella, Federico Valverde, Jude Bellingham, Aurélien Tchouaméni, Arda Güler, Kylian Mbappé, Vinícius Júnior, Brahim Díaz. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882789)

**Weather** · 11°C near kickoff, 0.0 mm of precipitation and 13 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=43.3&longitude=-1.97&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Arsen Zakharyan (fewer than 120 observed minutes) · Assists (no verified quote on the ESPN DraftKings board) · Gorka Carrera (fewer than three usable appearances for this club) · Thiago Pitarch (fewer than three usable appearances for this club).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Real Sociedad win | 22.2% (13.8%–31.2%) | 6.500 | 15.4% | +44.1% |
|  | Draw | 20.3% (15.2%–25.6%) | 5.500 | 18.2% | +11.4% |
|  | Real Madrid win | 57.6% (47.1%–67.5%) | 1.400 | 71.4% | -19.4% |
| Match goals 3.5 | Over | 46.3% (33.5%–58.5%) | 1.741 | 57.4% | -19.5% |
|  | Under | 53.7% (41.5%–66.5%) | 2.100 | 47.6% | +12.8% |
| Real Sociedad +1.5 / Real Madrid -1.5 | Real Sociedad +1.5 | 64.3% (54.6%–74.2%) | 1.769 | 56.5% | +13.8% |
|  | Real Madrid -1.5 | 35.7% (25.8%–45.4%) | 1.952 | 51.2% | -30.4% |
| Both teams to score | Yes | 64.7% (54.9%–73.7%) | 1.444 | 69.2% | -6.5% |
|  | No | 35.3% (26.3%–45.1%) | 2.750 | 36.4% | -3.0% |
| First-half result | Real Sociedad win | 19.2% (11.6%–27.0%) | 4.900 | 20.4% | -5.8% |
|  | Draw | 34.1% (27.2%–41.6%) | 3.100 | 32.3% | +5.8% |
|  | Real Madrid win | 46.6% (37.6%–55.3%) | 1.741 | 57.4% | -18.8% |
| Second-half result | Real Sociedad win | 24.0% (15.6%–32.6%) | 4.900 | 20.4% | +17.6% |
|  | Draw | 30.7% (24.1%–37.7%) | 3.250 | 30.8% | -0.4% |
|  | Real Madrid win | 45.3% (35.8%–54.6%) | 1.645 | 60.8% | -25.4% |
| Real Sociedad goals 0.5 | Over | 72.9% (64.8%–80.3%) | 1.345 | 74.4% | -2.0% |
|  | Under | 27.1% (19.7%–35.2%) | 2.910 | 34.4% | -21.1% |
| Real Sociedad goals 1.5 | Over | 37.5% (28.4%–46.4%) | 2.580 | 38.8% | -3.3% |
|  | Under | 62.5% (53.6%–71.6%) | 1.429 | 70.0% | -10.7% |
| Real Sociedad goals 2.5 | Over | 14.4% (7.5%–21.7%) | 5.970 | 16.8% | -14.0% |
|  | Under | 85.6% (78.3%–92.5%) | 1.088 | 91.9% | -6.9% |
| Real Madrid goals 0.5 | Over | 88.8% (82.0%–94.9%) | 1.020 | 98.1% | -9.4% |
|  | Under | 11.2% (5.1%–18.0%) | 9.400 | 10.6% | +5.0% |
| Real Madrid goals 1.5 | Over | 64.3% (53.9%–73.8%) | 1.244 | 80.4% | -20.0% |
|  | Under | 35.7% (26.2%–46.1%) | 3.530 | 28.3% | +25.9% |
| Real Madrid goals 2.5 | Over | 37.5% (26.9%–47.9%) | 1.813 | 55.2% | -32.0% |
|  | Under | 62.5% (52.1%–73.1%) | 1.870 | 53.5% | +16.8% |
| Match corners 8.5 | Over | 74.1% (53.0%–90.7%) | 1.323 | 75.6% | -2.0% |
|  | Under | 25.9% (9.3%–47.0%) | 3.100 | 32.3% | -19.8% |
| Match corners 9.5 | Over | 63.8% (41.8%–83.1%) | 1.556 | 64.3% | -0.8% |
|  | Under | 36.2% (16.9%–58.2%) | 2.300 | 43.5% | -16.7% |
| Match corners 10.5 | Over | 52.8% (30.7%–73.7%) | 1.952 | 51.2% | +3.1% |
|  | Under | 47.2% (26.3%–69.3%) | 1.769 | 56.5% | -16.5% |
| Real Sociedad corners 4.5 | Over | 64.3% (46.7%–79.8%) | 2.100 | 47.6% | +35.1% |
|  | Under | 35.7% (20.2%–53.3%) | 1.667 | 60.0% | -40.5% |
| Real Madrid corners 5.5 | Over | 45.2% (28.0%–62.0%) | 1.645 | 60.8% | -25.6% |
|  | Under | 54.8% (38.0%–72.0%) | 2.100 | 47.6% | +15.1% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Jude Bellingham — first goalscorer | Yes | 9.0% (3.2%–15.2%) | 8.500 | 11.8% | -23.4% |
|  | No (model complement) | 91.0% (84.8%–96.8%) | — | — | — |
| Jude Bellingham — anytime scorer | Yes | 25.0% (11.9%–36.8%) | 2.850 | 35.1% | -28.7% |
|  | No (model complement) | 75.0% (63.2%–88.1%) | — | — | — |
| Jude Bellingham — two or more goals | Yes | 3.6% (0.0%–9.3%) | 12.000 | 8.3% | -57.4% |
|  | No (model complement) | 96.4% (90.7%–100.0%) | — | — | — |
| Yan Diomande — first goalscorer | Yes | 6.1% (1.3%–11.2%) | 10.000 | 10.0% | -38.7% |
|  | No (model complement) | 93.9% (88.8%–98.7%) | — | — | — |
| Yan Diomande — anytime scorer | Yes | 14.8% (4.8%–24.8%) | 3.200 | 31.2% | -52.7% |
|  | No (model complement) | 85.2% (75.2%–95.2%) | — | — | — |
| Yan Diomande — two or more goals | Yes | 1.3% (0.0%–5.4%) | 16.000 | 6.2% | -79.2% |
|  | No (model complement) | 98.7% (94.6%–100.0%) | — | — | — |
| Luka Sucic — first goalscorer | Yes | 7.7% (2.3%–13.4%) | 12.000 | 8.3% | -7.3% |
|  | No (model complement) | 92.3% (86.6%–97.7%) | — | — | — |
| Luka Sucic — anytime scorer | Yes | 23.1% (10.4%–34.8%) | 3.850 | 26.0% | -10.9% |
|  | No (model complement) | 76.9% (65.2%–89.6%) | — | — | — |
| Luka Sucic — two or more goals | Yes | 3.0% (0.0%–8.4%) | 23.000 | 4.3% | -30.9% |
|  | No (model complement) | 97.0% (91.6%–100.0%) | — | — | — |
| Mikel Oyarzabal — first goalscorer | Yes | 6.4% (1.4%–11.6%) | 12.000 | 8.3% | -23.2% |
|  | No (model complement) | 93.6% (88.4%–98.6%) | — | — | — |
| Mikel Oyarzabal — anytime scorer | Yes | 17.8% (6.5%–28.4%) | 3.700 | 27.0% | -34.2% |
|  | No (model complement) | 82.2% (71.6%–93.5%) | — | — | — |
| Mikel Oyarzabal — two or more goals | Yes | 1.8% (0.0%–6.3%) | 21.000 | 4.8% | -62.1% |
|  | No (model complement) | 98.2% (93.7%–100.0%) | — | — | — |
| Gonçalo Guedes — first goalscorer | Yes | 6.0% (1.2%–11.1%) | 15.000 | 6.7% | -9.5% |
|  | No (model complement) | 94.0% (88.9%–98.8%) | — | — | — |
| Gonçalo Guedes — anytime scorer | Yes | 15.2% (4.9%–25.3%) | 4.700 | 21.3% | -28.6% |
|  | No (model complement) | 84.8% (74.7%–95.1%) | — | — | — |
| Gonçalo Guedes — two or more goals | Yes | 1.4% (0.0%–5.6%) | 31.000 | 3.2% | -55.5% |
|  | No (model complement) | 98.6% (94.4%–100.0%) | — | — | — |
| Job Ochieng — first goalscorer | Yes | 4.9% (0.3%–9.8%) | 18.000 | 5.6% | -11.1% |
|  | No (model complement) | 95.1% (90.2%–99.7%) | — | — | — |
| Job Ochieng — anytime scorer | Yes | 6.3% (0.0%–15.3%) | 5.500 | 18.2% | -65.2% |
|  | No (model complement) | 93.7% (84.7%–100.0%) | — | — | — |
| Job Ochieng — two or more goals | Yes | 0.4% (0.0%–3.6%) | 41.000 | 2.4% | -85.4% |
|  | No (model complement) | 99.6% (96.4%–100.0%) | — | — | — |
| Jude Bellingham — score in both halves | Yes | 1.8% (0.0%–6.1%) | 21.000 | 4.8% | -61.2% |
|  | No (model complement) | 98.2% (93.9%–100.0%) | — | — | — |
| Yan Diomande — score in both halves | Yes | 0.6% (0.0%–3.9%) | 26.000 | 3.8% | -84.5% |
|  | No (model complement) | 99.4% (96.1%–100.0%) | — | — | — |
| Luka Sucic — score in both halves | Yes | 1.5% (0.0%–5.5%) | 36.000 | 2.8% | -45.4% |
|  | No (model complement) | 98.5% (94.5%–100.0%) | — | — | — |
| Mikel Oyarzabal — score in both halves | Yes | 0.8% (0.0%–4.3%) | 36.000 | 2.8% | -70.8% |
|  | No (model complement) | 99.2% (95.7%–100.0%) | — | — | — |
| Gonçalo Guedes — score in both halves | Yes | 0.7% (0.0%–3.9%) | 56.000 | 1.8% | -62.0% |
|  | No (model complement) | 99.3% (96.1%–100.0%) | — | — | — |
| Job Ochieng — score in both halves | Yes | 0.1% (0.0%–2.8%) | 71.000 | 1.4% | -90.8% |
|  | No (model complement) | 99.9% (97.2%–100.0%) | — | — | — |
| Takefusa Kubo — score in both halves | Yes | 0.1% (0.0%–2.8%) | 101.000 | 1.0% | -88.7% |
|  | No (model complement) | 99.9% (97.2%–100.0%) | — | — | — |
| Carlos Soler — score in both halves | Yes | 0.2% (0.0%–2.9%) | 121.000 | 0.8% | -80.4% |
|  | No (model complement) | 99.8% (97.1%–100.0%) | — | — | — |
| Denzel Dumfries — score in both halves | Yes | 0.1% (0.0%–2.7%) | 131.000 | 0.8% | -88.3% |
|  | No (model complement) | 99.9% (97.3%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882698) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401882698) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=43.3&longitude=-1.97&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-23) (2026-12-02T02:59:49Z) · [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) (2026-12-02T02:59:48Z) · [Source 3](https://www.realmadrid.com/es-ES/noticias/futbol/primer-equipo/convocatorias/convocatoria-del-real-madrid-ante-la-real-sociedad-01-12-2026) (2026-12-02T02:59:50Z) · [Source 4](https://www.realmadrid.com/es-ES/noticias/futbol/primer-equipo/actualidad/el-real-madrid-ya-esta-en-san-sebastian-01-12-2026) (2026-12-02T02:59:50Z) · [Source 5](https://www.realsociedad.eus/es/noticias/detalle/la-lista-para-recibir-al-real-madrid-6) (2026-12-02T02:59:50Z) · [Source 6](https://www.realmadrid.com/es-ES/noticias/futbol/primer-equipo/ruedas-de-prensa/rueda-de-prensa-de-mourinho-pre-real-sociedad-real-madrid-j23-liga-01-12-2026) (2026-12-02T02:59:50Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/89/schedule?season=2026) (2026-12-02T02:48:35Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/89/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/86/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/86/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401882788](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882788) (2026-12-02T02:49:25Z)
- [ESPN box score 401882789](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882789) (2026-12-02T02:49:19Z)
- [ESPN box score 401882798](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882798) (2026-12-02T02:49:19Z)
- [ESPN box score 401882800](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882800) (2026-12-02T02:49:23Z)
- [ESPN box score 401882808](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882808) (2026-12-02T02:49:19Z)
- [ESPN box score 401882810](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882810) (2026-12-02T02:49:26Z)
- [ESPN box score 401882819](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882819) (2026-12-02T02:49:20Z)
- [ESPN box score 401882826](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882826) (2026-12-02T02:49:26Z)
- [ESPN box score 401882829](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882829) (2026-12-02T02:49:22Z)
- [ESPN box score 401882832](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882832) (2026-12-02T02:49:19Z)
- [ESPN box score 401882839](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882839) (2026-12-02T02:49:20Z)
- [ESPN box score 401882841](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882841) (2026-12-02T02:49:26Z)
- [ESPN box score 401882847](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882847) (2026-12-02T02:49:26Z)
- [ESPN box score 401882848](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882848) (2026-12-02T02:49:19Z)
- [ESPN box score 401882858](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882858) (2026-12-02T02:49:25Z)
- [ESPN box score 401882865](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882865) (2026-12-02T02:49:20Z)
- [ESPN box score 401882867](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882867) (2026-12-02T02:49:23Z)
- [ESPN box score 401882872](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882872) (2026-12-02T02:49:20Z)
- [ESPN box score 401882879](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882879) (2026-12-02T02:49:26Z)
- [ESPN box score 401882880](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882880) (2026-12-02T02:49:20Z)
- [ESPN box score 401882893](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882893) (2026-12-02T02:49:21Z)
- [ESPN box score 401882894](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882894) (2026-12-02T02:49:18Z)
- [ESPN box score 401882898](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882898) (2026-12-02T02:49:22Z)
- [ESPN box score 401882899](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882899) (2026-12-02T02:49:20Z)
- [ESPN box score 401882912](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882912) (2026-12-02T02:49:20Z)
- [ESPN box score 401882914](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882914) (2026-12-02T02:49:19Z)
- [ESPN box score 401882919](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882919) (2026-12-02T02:49:20Z)

</details>

## 10. Atlético Madrid at Barcelona

LaLiga · 02 Dec 20:30 UTC · Spotify Camp Nou · ESPN 401882700

**Primary prediction** · Match result (1X2), **Barcelona win at 62.7%**, medium confidence (range 47.3%–71.2%). Flick’s home territorial pressure and shot volume give Barcelona a clear scoring advantage across the league. The November away meeting provides a relevant matchup example.

**Most probable match winner** · Barcelona. The table below includes the draw.

**Highest probability among priced lines** · Barcelona goals 0.5 · Over (90.8%, 1.018, EV -7.6%). **Best estimated value across priced lines** · Match corners 7.5 · Under (39.6%, 3.350, EV +32.6%). Evidence weak, range 21.2%–59.9%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Barcelona won 5–1 at Deportivo and beat Atlético 2–1 away on November 8. The club table shows 39 points and 56 goals in 14 league matches, five points ahead of Atlético. Atlético won 3–2 at Elche and 3–0 at Getafe. Barcelona reported Frenkie de Jong’s calf injury and Balde’s return to group work. Both clubs played in Europe on November 25. [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-23) [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) [Source 3](https://www.fcbarcelona.com/en/news/4615401/december-with-three-competitions-in-play) [Source 4](https://www.fcbarcelona.com/en/noticies/) [Source 5](https://www.fcbarcelona.com/en/futbol/primer-equip/clasificacion) [Source 6](https://www.atleticodemadrid.com/prepartidos/fc-barcelona-atletico-de-madrid-07-02-2027-21-51)
- **Home case** · Flick’s home territorial pressure and shot volume give Barcelona a clear scoring advantage across the league. The November away meeting provides a relevant matchup example.
- **Away case** · Simeone’s Atlético can survive stretches without the ball and use vertical attacks or set plays against Barcelona’s high line. Their season chance prevention makes them a stronger opponent than Deportivo.
- **Context and form challenge** · Barcelona’s last-five xG is below its season pace and the open-game assumption can overstate early scoring. Use Atletico’s recent defensive strength and Barcelona’s midfield availability in the stress cases.
- **Score model challenge** · The shared-pace score stress gives Barcelona win 62.4%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 61.9% and hit 12/15. Small sample and probability-matched only.
- **Consensus** · Blended Barcelona win 62.7% / xG-led Barcelona win 60.4% / Goals-led Barcelona win 62.8% / Rapid current season Barcelona win 50.8%. The xG-led, goals-led and rapid-form fits keep the same leading result. Barcelona win is the leading 1X2 result at 62.7%. Flick’s home territorial pressure and shot volume give Barcelona a clear scoring advantage across the league. The November away meeting provides a relevant matchup example. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match corners 7.5, Under at +32.6%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Barcelona | 14 MP, GF/GA 4.00/1.14, xG/xGA 3.22/1.06 | GF/GA 3.40/1.40, xG/xGA 2.45/1.18 | 70% possession, SoT for/against 8.1/3.4, corners for/against 6.8/2.8 | 77 hours from LALIGA kickoff on 29 Nov 15:15 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Baku, Azerbaijan, La Coruña, Spain. Next scheduled kickoff is 72 hours later (LALIGA). |
| Atlético Madrid | 14 MP, GF/GA 2.07/0.86, xG/xGA 1.84/1.06 | GF/GA 2.00/0.80, xG/xGA 2.05/1.20 | 57% possession, SoT for/against 6.1/3.4, corners for/against 5.4/3.1 | 99 hours from LALIGA kickoff on 28 Nov 17:30 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Elche, Spain. Next scheduled kickoff is 96 hours later (LALIGA). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 08 Nov 2026 Atlético Madrid 1–2 Barcelona. 04 Apr 2026 Atlético Madrid 1–2 Barcelona.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Barcelona** (4-3-3) · Joan García, Gerard Martín, Pau Cubarsí, João Cancelo, Eric García, Frenkie de Jong (out), Pedri, Dani Olmo, Raphinha, Anthony Gordon, Lamine Yamal. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882794)
- **Atlético Madrid** (4-4-2) · Jan Oblak, Dávid Hancko, Marc Pubill, Alejandro Grimaldo, Marcos Llorente, Morten Hjulmand, Pablo Barrios, Álex Baena, Giuliano Simeone, Lee Kang-In, Julián Álvarez. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882793)

**Weather** · 10°C near kickoff, 0.0 mm of precipitation and 13 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=41.38&longitude=2.12&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Hamza Abdelkarim (fewer than three usable appearances for this club).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Barcelona win | 62.7% (47.3%–71.2%) | 1.400 | 71.4% | -12.3% |
|  | Draw | 18.7% (13.5%–24.8%) | 5.750 | 17.4% | +7.5% |
|  | Atlético Madrid win | 18.6% (11.8%–31.6%) | 6.500 | 15.4% | +21.1% |
| Match goals 3.5 | Over | 49.1% (36.1%–61.4%) | 1.690 | 59.2% | -17.1% |
|  | Under | 50.9% (38.6%–63.9%) | 2.150 | 46.5% | +9.5% |
| Barcelona -1.5 / Atlético Madrid +1.5 | Barcelona -1.5 | 41.0% (26.4%–50.0%) | 1.909 | 52.4% | -21.8% |
|  | Atlético Madrid +1.5 | 59.0% (50.0%–73.6%) | 1.800 | 55.6% | +6.3% |
| Both teams to score | Yes | 64.6% (54.9%–73.5%) | 1.435 | 69.7% | -7.3% |
|  | No | 35.4% (26.5%–45.1%) | 2.800 | 35.7% | -0.9% |
| First-half result | Barcelona win | 44.5% (32.4%–52.6%) | 1.690 | 59.2% | -24.7% |
|  | Draw | 34.5% (27.4%–42.1%) | 3.000 | 33.3% | +3.4% |
|  | Atlético Madrid win | 21.0% (14.2%–32.1%) | 5.250 | 19.0% | +10.3% |
| Second-half result | Barcelona win | 54.6% (41.2%–63.0%) | 1.625 | 61.5% | -11.4% |
|  | Draw | 27.7% (21.1%–34.8%) | 3.250 | 30.8% | -10.0% |
|  | Atlético Madrid win | 17.8% (10.9%–29.0%) | 5.000 | 20.0% | -11.2% |
| Barcelona goals 0.5 | Over | 90.8% (83.6%–96.6%) | 1.018 | 98.2% | -7.6% |
|  | Under | 9.2% (3.4%–16.4%) | 9.500 | 10.5% | -12.5% |
| Barcelona goals 1.5 | Over | 68.8% (57.3%–78.1%) | 1.229 | 81.3% | -15.4% |
|  | Under | 31.2% (21.9%–42.7%) | 3.650 | 27.4% | +13.8% |
| Barcelona goals 2.5 | Over | 42.6% (30.2%–53.4%) | 1.769 | 56.5% | -24.6% |
|  | Under | 57.4% (46.6%–69.8%) | 1.917 | 52.2% | +10.0% |
| Atlético Madrid goals 0.5 | Over | 71.2% (63.0%–81.6%) | 1.333 | 75.0% | -5.1% |
|  | Under | 28.8% (18.4%–37.0%) | 2.960 | 33.8% | -14.7% |
| Atlético Madrid goals 1.5 | Over | 35.3% (26.4%–48.3%) | 2.560 | 39.1% | -9.6% |
|  | Under | 64.7% (51.7%–73.6%) | 1.435 | 69.7% | -7.2% |
| Atlético Madrid goals 2.5 | Over | 13.0% (6.3%–23.1%) | 5.880 | 17.0% | -23.5% |
|  | Under | 87.0% (76.9%–93.7%) | 1.091 | 91.7% | -5.1% |
| Match corners 7.5 | Over | 60.4% (40.1%–78.8%) | 1.278 | 78.3% | -22.8% |
|  | Under | 39.6% (21.2%–59.9%) | 3.350 | 29.9% | +32.6% |
| Match corners 8.5 | Over | 47.6% (27.5%–67.2%) | 1.500 | 66.7% | -28.5% |
|  | Under | 52.4% (32.8%–72.5%) | 2.450 | 40.8% | +28.3% |
| Match corners 9.5 | Over | 35.6% (16.7%–54.9%) | 1.833 | 54.5% | -34.6% |
|  | Under | 64.4% (45.1%–83.3%) | 1.870 | 53.5% | +20.3% |
| Barcelona corners 5.5 | Over | 41.9% (25.1%–58.6%) | 1.690 | 59.2% | -29.2% |
|  | Under | 58.1% (41.4%–74.9%) | 2.050 | 48.8% | +19.1% |
| Atlético Madrid corners 3.5 | Over | 42.3% (27.7%–56.7%) | 1.741 | 57.4% | -26.3% |
|  | Under | 57.7% (43.3%–72.3%) | 1.952 | 51.2% | +12.6% |

<details>
<summary>Priced goalscorer contracts and model complements</summary>

Each row pair describes a single named-player contract conditional on action. The no outcome is a model complement. Only yes was quoted. First-scorer contracts have player-specific void timing, so their probabilities cannot be added across players. Appearance samples and exact rules are in the JSON.

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Raphinha — first goalscorer | Yes | 22.2% (11.4%–34.0%) | 3.800 | 26.3% | -15.6% |
|  | No (model complement) | 77.8% (66.0%–88.6%) | — | — | — |
| Raphinha — anytime scorer | Yes | 50.8% (28.2%–68.5%) | 1.541 | 64.9% | -21.8% |
|  | No (model complement) | 49.2% (31.5%–71.8%) | — | — | — |
| Raphinha — two or more goals | Yes | 16.9% (3.5%–32.7%) | 3.500 | 28.6% | -40.8% |
|  | No (model complement) | 83.1% (67.3%–96.5%) | — | — | — |
| Lamine Yamal — first goalscorer | Yes | 13.5% (6.0%–21.5%) | 6.500 | 15.4% | -12.3% |
|  | No (model complement) | 86.5% (78.5%–94.0%) | — | — | — |
| Lamine Yamal — anytime scorer | Yes | 38.1% (20.1%–53.0%) | 2.300 | 43.5% | -12.5% |
|  | No (model complement) | 61.9% (47.0%–79.9%) | — | — | — |
| Lamine Yamal — two or more goals | Yes | 8.5% (0.3%–18.2%) | 8.000 | 12.5% | -32.0% |
|  | No (model complement) | 91.5% (81.8%–99.7%) | — | — | — |
| Gabriel Jesus — first goalscorer | Yes | 13.2% (5.5%–21.6%) | 7.000 | 14.3% | -7.5% |
|  | No (model complement) | 86.8% (78.4%–94.5%) | — | — | — |
| Gabriel Jesus — anytime scorer | Yes | 17.4% (4.3%–34.1%) | 2.350 | 42.6% | -59.0% |
|  | No (model complement) | 82.6% (65.9%–95.7%) | — | — | — |
| Gabriel Jesus — two or more goals | Yes | 2.8% (0.0%–9.8%) | 8.500 | 11.8% | -75.8% |
|  | No (model complement) | 97.2% (90.2%–100.0%) | — | — | — |
| Dani Olmo — first goalscorer | Yes | 6.2% (1.1%–11.7%) | 9.000 | 11.1% | -43.9% |
|  | No (model complement) | 93.8% (88.3%–98.9%) | — | — | — |
| Dani Olmo — anytime scorer | Yes | 10.9% (1.1%–22.0%) | 2.850 | 35.1% | -69.1% |
|  | No (model complement) | 89.1% (78.0%–98.9%) | — | — | — |
| Dani Olmo — two or more goals | Yes | 0.8% (0.0%–4.7%) | 13.000 | 7.7% | -90.1% |
|  | No (model complement) | 99.2% (95.3%–100.0%) | — | — | — |
| Karim Adeyemi — first goalscorer | Yes | 5.7% (0.9%–10.7%) | 10.000 | 10.0% | -43.2% |
|  | No (model complement) | 94.3% (89.3%–99.1%) | — | — | — |
| Karim Adeyemi — anytime scorer | Yes | 8.4% (1.1%–18.0%) | 3.250 | 30.8% | -72.6% |
|  | No (model complement) | 91.6% (82.0%–98.9%) | — | — | — |
| Karim Adeyemi — two or more goals | Yes | 0.6% (0.0%–4.2%) | 16.000 | 6.2% | -89.6% |
|  | No (model complement) | 99.4% (95.8%–100.0%) | — | — | — |
| Anthony Gordon — first goalscorer | Yes | 7.2% (1.9%–12.8%) | 10.500 | 9.5% | -24.5% |
|  | No (model complement) | 92.8% (87.2%–98.1%) | — | — | — |
| Anthony Gordon — anytime scorer | Yes | 16.8% (5.4%–28.8%) | 3.350 | 29.9% | -43.9% |
|  | No (model complement) | 83.2% (71.2%–94.6%) | — | — | — |
| Anthony Gordon — two or more goals | Yes | 1.8% (0.0%–6.7%) | 17.000 | 5.9% | -69.9% |
|  | No (model complement) | 98.2% (93.3%–100.0%) | — | — | — |
| Álex Baena — first goalscorer | Yes | 8.2% (2.5%–14.4%) | 12.000 | 8.3% | -1.2% |
|  | No (model complement) | 91.8% (85.6%–97.5%) | — | — | — |
| Álex Baena — anytime scorer | Yes | 19.2% (7.2%–32.2%) | 3.850 | 26.0% | -26.1% |
|  | No (model complement) | 80.8% (67.8%–92.8%) | — | — | — |
| Álex Baena — two or more goals | Yes | 2.1% (0.0%–7.6%) | 23.000 | 4.3% | -51.5% |
|  | No (model complement) | 97.9% (92.4%–100.0%) | — | — | — |
| Raphinha — score in both halves | Yes | 9.2% (0.5%–19.8%) | 5.750 | 17.4% | -46.8% |
|  | No (model complement) | 90.8% (80.2%–99.5%) | — | — | — |
| Lamine Yamal — score in both halves | Yes | 4.5% (0.0%–11.1%) | 14.000 | 7.1% | -37.2% |
|  | No (model complement) | 95.5% (88.9%–100.0%) | — | — | — |
| Gabriel Jesus — score in both halves | Yes | 1.3% (0.0%–5.3%) | 15.000 | 6.7% | -80.8% |
|  | No (model complement) | 98.7% (94.7%–100.0%) | — | — | — |
| Dani Olmo — score in both halves | Yes | 0.3% (0.0%–3.3%) | 23.000 | 4.3% | -93.6% |
|  | No (model complement) | 99.7% (96.7%–100.0%) | — | — | — |
| Karim Adeyemi — score in both halves | Yes | 0.3% (0.0%–3.2%) | 26.000 | 3.8% | -92.2% |
|  | No (model complement) | 99.7% (96.8%–100.0%) | — | — | — |
| Anthony Gordon — score in both halves | Yes | 0.9% (0.0%–4.4%) | 29.000 | 3.4% | -75.2% |
|  | No (model complement) | 99.1% (95.6%–100.0%) | — | — | — |
| Álex Baena — score in both halves | Yes | 0.9% (0.0%–5.0%) | 36.000 | 2.8% | -66.1% |
|  | No (model complement) | 99.1% (95.0%–100.0%) | — | — | — |
| Jonathan David — score in both halves | Yes | 0.4% (0.0%–3.7%) | 36.000 | 2.8% | -84.5% |
|  | No (model complement) | 99.6% (96.3%–100.0%) | — | — | — |
| Julián Álvarez — score in both halves | Yes | 0.6% (0.0%–3.9%) | 41.000 | 2.4% | -75.6% |
|  | No (model complement) | 99.4% (96.1%–100.0%) | — | — | — |
| Giuliano Simeone — score in both halves | Yes | 0.5% (0.0%–3.6%) | 66.000 | 1.5% | -64.8% |
|  | No (model complement) | 99.5% (96.4%–100.0%) | — | — | — |
| Alejandro Grimaldo — score in both halves | Yes | 1.1% (0.0%–4.7%) | 81.000 | 1.2% | -6.9% |
|  | No (model complement) | 98.9% (95.3%–100.0%) | — | — | — |

</details>

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882700) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401882700) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=41.38&longitude=2.12&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-23) (2026-12-02T02:59:49Z) · [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) (2026-12-02T02:59:48Z) · [Source 3](https://www.fcbarcelona.com/en/news/4615401/december-with-three-competitions-in-play) (2026-12-02T02:59:48Z) · [Source 4](https://www.fcbarcelona.com/en/noticies/) (2026-12-02T02:59:48Z) · [Source 5](https://www.fcbarcelona.com/en/futbol/primer-equip/clasificacion) (2026-12-02T03:06:23Z) · [Source 6](https://www.atleticodemadrid.com/prepartidos/fc-barcelona-atletico-de-madrid-07-02-2027-21-51) (2026-12-02T02:59:49Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/83/schedule?season=2026) (2026-12-02T02:48:35Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/83/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/1068/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/1068/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401882793](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882793) (2026-12-02T02:49:21Z)
- [ESPN box score 401882794](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882794) (2026-12-02T02:49:27Z)
- [ESPN box score 401882803](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882803) (2026-12-02T02:49:25Z)
- [ESPN box score 401882804](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882804) (2026-12-02T02:49:19Z)
- [ESPN box score 401882816](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882816) (2026-12-02T02:49:27Z)
- [ESPN box score 401882820](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882820) (2026-12-02T02:49:22Z)
- [ESPN box score 401882822](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882822) (2026-12-02T02:49:22Z)
- [ESPN box score 401882832](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882832) (2026-12-02T02:49:19Z)
- [ESPN box score 401882834](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882834) (2026-12-02T02:49:27Z)
- [ESPN box score 401882843](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882843) (2026-12-02T02:49:21Z)
- [ESPN box score 401882846](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882846) (2026-12-02T02:49:18Z)
- [ESPN box score 401882853](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882853) (2026-12-02T02:49:25Z)
- [ESPN box score 401882856](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882856) (2026-12-02T02:49:22Z)
- [ESPN box score 401882859](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882859) (2026-12-02T02:49:26Z)
- [ESPN box score 401882865](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882865) (2026-12-02T02:49:20Z)
- [ESPN box score 401882871](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882871) (2026-12-02T02:49:23Z)
- [ESPN box score 401882875](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882875) (2026-12-02T02:49:24Z)
- [ESPN box score 401882879](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882879) (2026-12-02T02:49:26Z)
- [ESPN box score 401882883](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882883) (2026-12-02T02:49:23Z)
- [ESPN box score 401882888](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882888) (2026-12-02T02:49:25Z)
- [ESPN box score 401882895](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882895) (2026-12-02T02:49:27Z)
- [ESPN box score 401882897](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882897) (2026-12-02T02:49:26Z)
- [ESPN box score 401882903](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882903) (2026-12-02T02:49:26Z)
- [ESPN box score 401882913](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882913) (2026-12-02T02:49:21Z)
- [ESPN box score 401882915](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882915) (2026-12-02T02:49:19Z)
- [ESPN box score 401882921](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882921) (2026-12-02T02:49:27Z)
- [ESPN box score 401882925](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882925) (2026-12-02T02:49:27Z)

</details>

## 11. Levante at Rayo Vallecano

LaLiga · 05 Dec 15:15 UTC · Estadio de Vallecas · ESPN 401882779

**Primary prediction** · Match result (1X2), **Rayo Vallecano win at 49.7%**, medium confidence (range 39.3%–58.7%). Rayo can win territory and create a few high-quality openings, as against Betis. Levante have conceded more chances across the season and come off a midweek trip.

**Most probable match winner** · Rayo Vallecano. The table below includes the draw.

**Highest probability among priced lines** · Levante goals 2.5 · Under (91.3%, 1.048, EV -4.3%). **Best estimated value across priced lines** · Match result · Levante win (25.0%, 4.400, EV +10.2%). Evidence moderate, range 17.4%–34.2%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Beñat San José’s Rayo beat Betis 1–0 away after losing 1–0 to Valencia. Levante lost 3–1 to Racing and then lost 2–0 to lower-tier Antequera in a rotated Copa lineup. Rayo have the longer turnaround. [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) [Source 3](https://www.rayovallecano.es/partidos/temporada-2026-2027-laliga-ea-sports-14-real-betis-vs-rayo-vallecano-3057) [Source 4](https://www.levanteud.com/noticias/el-levante-ud-cae-eliminado-de-la-copa-del-rey-ante-el-antequera-cf)
- **Home case** · Rayo can win territory and create a few high-quality openings, as against Betis. Levante have conceded more chances across the season and come off a midweek trip.
- **Away case** · Rayo’s recent scoring is limited. Levante can keep the match close and use direct breaks, with its rotated cup side making the cup score a poor measure of first-choice strength.
- **Context and form challenge** · Venue and recovery point the same way, but the recent-only model shrinks Rayo’s edge. Against compact opponents, a single goal or a draw is a plausible outcome. Weekend availability for either side was not confirmed.
- **Score model challenge** · The shared-pace score stress gives Rayo Vallecano win 49.4%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 49.2% and hit 6/15. Small sample and probability-matched only.
- **Consensus** · Blended Rayo Vallecano win 49.7% / xG-led Rayo Vallecano win 51.0% / Goals-led Rayo Vallecano win 47.4% / Rapid current season Rayo Vallecano win 45.1%. The xG-led, goals-led and rapid-form fits keep the same leading result. Rayo Vallecano win is the leading 1X2 result at 49.7%. Rayo can win territory and create a few high-quality openings, as against Betis. Levante have conceded more chances across the season and come off a midweek trip. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match result, Levante win at +10.2%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Rayo Vallecano | 13 MP, GF/GA 1.23/1.69, xG/xGA 1.29/1.53 | GF/GA 0.80/1.00, xG/xGA 1.14/1.38 | 52% possession, SoT for/against 4.8/4.8, corners for/against 5.2/6.0 | 170 hours from LALIGA kickoff on 28 Nov 13:00 UTC. Prior eight days include 1 completed or scheduled matches, with away venues in Sevilla, Spain. Next scheduled kickoff is 100 hours later (LALIGA). |
| Levante | 14 MP, GF/GA 1.29/1.79, xG/xGA 1.24/1.88 | GF/GA 0.60/1.60, xG/xGA 0.87/1.64 | 44% possession, SoT for/against 3.7/5.4, corners for/against 3.9/4.7 | 93 hours from Copa del Rey kickoff on 01 Dec 18:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Antequera, Spain. Next scheduled kickoff is 166 hours later (LALIGA). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 16 Mar 2026 Rayo Vallecano 1–1 Levante. 19 Oct 2025 Levante 0–3 Rayo Vallecano.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Rayo Vallecano** (4-2-3-1) · Emil Audero, Pathé Ciss, Florian Lejeune, Adrià Pedrosa, Andrei Ratiu, Isi Palazón, Unai López, Gnangoro Bouare Samake, Sergio Camello, Álvaro García, Jorge de Frutos. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882796)
- **Levante** (4-3-3) · Mathew Ryan, Adrián de la Fuente, Aïssa Mandi, Marc Santos Gavilán, Nacho Pérez, Orio Rey, Jon Ander Olasagasti, Dani Requena, Iván Romero, Thiago Fernández, Víctor García. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882791)

**Weather** · 12°C near kickoff, 0.0 mm of precipitation and 14 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=40.39&longitude=-3.66&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Goalscorers (no quote on the ESPN DraftKings board).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Rayo Vallecano win | 49.7% (39.3%–58.7%) | 1.741 | 57.4% | -13.5% |
|  | Draw | 25.3% (19.6%–30.9%) | 3.850 | 26.0% | -2.7% |
|  | Levante win | 25.0% (17.4%–34.2%) | 4.400 | 22.7% | +10.2% |
| Match goals 2.5 | Over | 48.2% (36.7%–59.3%) | 1.714 | 58.3% | -17.3% |
|  | Under | 51.8% (40.7%–63.3%) | 2.100 | 47.6% | +8.7% |
| Rayo Vallecano -0.5 / Levante +0.5 | Rayo Vallecano -0.5 | 49.7% (39.3%–58.7%) | 1.690 | 59.2% | -16.1% |
|  | Levante +0.5 | 50.3% (41.3%–60.7%) | 2.000 | 50.0% | +0.6% |
| Both teams to score | Yes | 51.0% (41.2%–60.3%) | 1.645 | 60.8% | -16.0% |
|  | No | 49.0% (39.7%–58.8%) | 2.150 | 46.5% | +5.3% |
| First-half result | Rayo Vallecano win | 34.0% (25.3%–41.9%) | 2.250 | 44.4% | -23.6% |
|  | Draw | 43.0% (35.6%–50.9%) | 2.300 | 43.5% | -1.1% |
|  | Levante win | 23.0% (16.0%–30.9%) | 4.300 | 23.3% | -0.9% |
| Second-half result | Rayo Vallecano win | 42.5% (33.0%–51.0%) | 2.100 | 47.6% | -10.7% |
|  | Draw | 36.3% (29.3%–43.8%) | 2.500 | 40.0% | -9.2% |
|  | Levante win | 21.2% (14.0%–29.4%) | 3.900 | 25.6% | -17.4% |
| Rayo Vallecano goals 0.5 | Over | 79.1% (71.3%–86.2%) | 1.118 | 89.5% | -11.5% |
|  | Under | 20.9% (13.8%–28.7%) | 4.890 | 20.4% | +2.0% |
| Rayo Vallecano goals 1.5 | Over | 46.5% (36.6%–55.9%) | 1.680 | 59.5% | -21.9% |
|  | Under | 53.5% (44.1%–63.4%) | 1.980 | 50.5% | +6.0% |
| Rayo Vallecano goals 2.5 | Over | 20.8% (12.7%–29.3%) | 3.150 | 31.7% | -34.4% |
|  | Under | 79.2% (70.7%–87.3%) | 1.280 | 78.1% | +1.3% |
| Levante goals 0.5 | Over | 64.5% (56.3%–72.1%) | 1.403 | 71.3% | -9.5% |
|  | Under | 35.5% (27.9%–43.7%) | 2.580 | 38.8% | -8.4% |
| Levante goals 1.5 | Over | 27.7% (19.7%–35.8%) | 2.890 | 34.6% | -19.9% |
|  | Under | 72.3% (64.2%–80.3%) | 1.327 | 75.4% | -4.1% |
| Levante goals 2.5 | Over | 8.7% (3.0%–14.7%) | 6.870 | 14.6% | -40.3% |
|  | Under | 91.3% (85.3%–97.0%) | 1.048 | 95.5% | -4.3% |
| Match corners 8.5 | Over | 62.3% (41.1%–81.1%) | 1.364 | 73.3% | -15.0% |
|  | Under | 37.7% (18.9%–58.9%) | 2.800 | 35.7% | +5.5% |
| Match corners 9.5 | Over | 50.5% (29.3%–70.8%) | 1.625 | 61.5% | -17.9% |
|  | Under | 49.5% (29.2%–70.7%) | 2.100 | 47.6% | +3.9% |
| Match corners 10.5 | Over | 39.1% (18.8%–59.5%) | 2.000 | 50.0% | -21.8% |
|  | Under | 60.9% (40.5%–81.2%) | 1.690 | 59.2% | +2.9% |
| Rayo Vallecano corners 5.5 | Over | 46.3% (29.0%–63.2%) | 1.645 | 60.8% | -23.8% |
|  | Under | 53.7% (36.8%–71.0%) | 2.050 | 48.8% | +10.0% |
| Levante corners 3.5 | Over | 61.3% (45.0%–75.9%) | 1.625 | 61.5% | -0.4% |
|  | Under | 38.7% (24.1%–55.0%) | 2.100 | 47.6% | -18.7% |

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882779) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401882779) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=40.39&longitude=-3.66&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) (2026-12-02T02:59:49Z) · [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) (2026-12-02T02:59:48Z) · [Source 3](https://www.rayovallecano.es/partidos/temporada-2026-2027-laliga-ea-sports-14-real-betis-vs-rayo-vallecano-3057) (2026-12-02T02:59:49Z) · [Source 4](https://www.levanteud.com/noticias/el-levante-ud-cae-eliminado-de-la-copa-del-rey-ante-el-antequera-cf) (2026-12-02T02:59:50Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/101/schedule?season=2026) (2026-12-02T02:48:35Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/101/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/1538/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/1538/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401882791](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882791) (2026-12-02T02:49:22Z)
- [ESPN box score 401882796](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882796) (2026-12-02T02:49:18Z)
- [ESPN box score 401882799](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882799) (2026-12-02T02:49:25Z)
- [ESPN box score 401882802](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882802) (2026-12-02T02:49:21Z)
- [ESPN box score 401882810](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882810) (2026-12-02T02:49:26Z)
- [ESPN box score 401882815](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882815) (2026-12-02T02:49:22Z)
- [ESPN box score 401882818](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882818) (2026-12-02T02:49:23Z)
- [ESPN box score 401882820](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882820) (2026-12-02T02:49:22Z)
- [ESPN box score 401882829](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882829) (2026-12-02T02:49:22Z)
- [ESPN box score 401882830](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882830) (2026-12-02T02:49:21Z)

</details>

## 12. Deportivo at Racing Santander

LaLiga · 05 Dec 13:00 UTC · El Sardineros · ESPN 401882780

**Primary prediction** · Match result (1X2), **Racing Santander win at 44.8%**, low confidence (range 33.2%–55.0%). Racing’s higher recent attacking output, a day more recovery from the cup and El Sardinero favor José Alberto’s side. Yassine Zabiri offers a focal point in a relatively open attack.

**Most probable match winner** · Racing Santander. The table below includes the draw.

**Highest probability among priced lines** · Match corners 8.5 · Over (85.1%, 1.278, EV +8.7%). **Best estimated value across priced lines** · Match corners 10.5 · Over (68.4%, 1.769, EV +21.1%). Evidence weak, range 45.6%–87.4%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Both clubs came up from the Segunda. Racing beat Levante 3–1 and Sociedad 3–2 in LaLiga before losing 3–1 at fourth-tier Reus. Deportivo lost 5–1 to Barcelona and 3–1 to Alavés and were due to face Portugalete on December 2. Racing’s pre-cup report lists Mantilla, Andrés and Maguette injured. [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) [Source 3](https://www.laliga.com/noticias/quienes-juegan-el-play-off-de-ascenso) [Source 4](https://www.realracingclub.es/noticias/el-racing-prepara-su-visita-copera-a-reus) [Source 5](https://www.realracingclub.es/noticias/tropiezo-copero-en-reus-3-1) [Source 6](https://www.rcdeportivo.es/gl/calendario-depor)
- **Home case** · Racing’s higher recent attacking output, a day more recovery from the cup and El Sardinero favor José Alberto’s side. Yassine Zabiri offers a focal point in a relatively open attack.
- **Away case** · Deportivo’s 5–1 came against the league’s strongest attack. Racing’s chance concessions and high corners allowed give Deportivo a path to score repeatedly without sustained possession.
- **Context and form challenge** · Separate cup lineup effects from league strength. Two promoted clubs have no previous-division input in the top-tier fit, Racing have an unstable defensive sample, and Deportivo’s cup minutes were still unknown.
- **Score model challenge** · The shared-pace score stress gives Racing Santander win 44.6%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 45.3% and hit 10/15. Small sample and probability-matched only.
- **Consensus** · Blended Racing Santander win 44.8% / xG-led Racing Santander win 43.1% / Goals-led Racing Santander win 47.5% / Rapid current season Racing Santander win 43.7%. The xG-led, goals-led and rapid-form fits keep the same leading result. Racing Santander win is the leading 1X2 result at 44.8%. Racing’s higher recent attacking output, a day more recovery from the cup and El Sardinero favor José Alberto’s side. Yassine Zabiri offers a focal point in a relatively open attack. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match corners 10.5, Over at +21.1%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Racing Santander | 14 MP, GF/GA 1.64/2.36, xG/xGA 1.57/2.27 | GF/GA 2.00/1.60, xG/xGA 2.08/2.19 | 49% possession, SoT for/against 5.2/6.1, corners for/against 5.0/8.1 | 91 hours from Copa del Rey kickoff on 01 Dec 18:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Manises, Spain, Reus, Spain. Next scheduled kickoff is 175 hours later (LALIGA). |
| Deportivo | 14 MP, GF/GA 1.21/1.57, xG/xGA 1.13/1.43 | GF/GA 0.80/2.00, xG/xGA 1.18/1.90 | 47% possession, SoT for/against 4.2/4.9, corners for/against 5.0/5.6 | 67 hours from scheduled Copa del Rey kickoff on 02 Dec 18:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Portugalete, Spain. Next scheduled kickoff is 194 hours later (LALIGA). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Racing Santander** (4-2-3-1) · Julen Agirrezabala, Jeanuël Belocian, Pedro Felipe , Jorge Salinas, Pablo Ramon, Iván Martín, Matteo Prati, Sergio Canales, Yassir Zabiri, Iñigo Vicente, Iker Luque. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882791)
- **Deportivo** (4-4-2) · Leo Román, José María Giménez, Miguel Loureiro, Giacomo Quagliata, Adrià Altimira, Marc Casadó, Lorenzo Amatucci, Yeremay Hernández, David Mella, Pierre-Emerick Aubameyang, Bil Nsongo. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882794)

**Weather** · 14°C near kickoff, 0.2 mm of precipitation and 35 km/h gusts in the kickoff-hour forecast. Wet or gusty conditions could make aerial and set-piece play less predictable. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=43.48&longitude=-3.79&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Goalscorers (no quote on the ESPN DraftKings board).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Racing Santander win | 44.8% (33.2%–55.0%) | 2.300 | 43.5% | +3.0% |
|  | Draw | 22.3% (17.1%–27.6%) | 3.700 | 27.0% | -17.3% |
|  | Deportivo win | 32.9% (23.6%–44.0%) | 2.850 | 35.1% | -6.3% |
| Match goals 3.5 | Over | 44.6% (32.0%–56.7%) | 2.200 | 45.5% | -2.0% |
|  | Under | 55.4% (43.3%–68.0%) | 1.645 | 60.8% | -8.8% |
| Racing Santander -0.5 / Deportivo +0.5 | Racing Santander -0.5 | 44.8% (33.2%–55.0%) | 2.150 | 46.5% | -3.7% |
|  | Deportivo +0.5 | 55.2% (45.0%–66.8%) | 1.588 | 63.0% | -12.3% |
| Both teams to score | Yes | 66.7% (56.6%–75.8%) | 1.392 | 71.8% | -7.2% |
|  | No | 33.3% (24.2%–43.4%) | 2.850 | 35.1% | -5.1% |
| First-half result | Racing Santander win | 32.9% (23.5%–41.5%) | 2.700 | 37.0% | -11.2% |
|  | Draw | 36.6% (29.7%–44.1%) | 2.400 | 41.7% | -12.1% |
|  | Deportivo win | 30.5% (22.4%–39.7%) | 3.050 | 32.8% | -7.0% |
| Second-half result | Racing Santander win | 40.9% (30.5%–50.3%) | 2.500 | 40.0% | +2.3% |
|  | Draw | 31.4% (24.8%–38.4%) | 2.700 | 37.0% | -15.3% |
|  | Deportivo win | 27.7% (19.4%–37.4%) | 2.800 | 35.7% | -22.4% |
| Racing Santander goals 0.5 | Over | 84.3% (76.9%–91.0%) | 1.128 | 88.6% | -4.9% |
|  | Under | 15.7% (9.0%–23.1%) | 4.700 | 21.3% | -26.3% |
| Racing Santander goals 1.5 | Over | 55.3% (45.0%–64.9%) | 1.725 | 58.0% | -4.7% |
|  | Under | 44.7% (35.1%–55.0%) | 1.917 | 52.2% | -14.3% |
| Racing Santander goals 2.5 | Over | 28.4% (19.0%–37.9%) | 3.290 | 30.4% | -6.7% |
|  | Under | 71.6% (62.1%–81.0%) | 1.258 | 79.5% | -9.9% |
| Deportivo goals 0.5 | Over | 79.1% (71.3%–86.2%) | 1.174 | 85.2% | -7.1% |
|  | Under | 20.9% (13.8%–28.7%) | 4.040 | 24.8% | -15.5% |
| Deportivo goals 1.5 | Over | 46.4% (36.5%–55.8%) | 1.909 | 52.4% | -11.5% |
|  | Under | 53.6% (44.2%–63.5%) | 1.735 | 57.6% | -6.9% |
| Deportivo goals 2.5 | Over | 20.8% (12.6%–29.2%) | 3.870 | 25.8% | -19.7% |
|  | Under | 79.2% (70.8%–87.4%) | 1.190 | 84.1% | -5.7% |
| Match corners 8.5 | Over | 85.1% (66.0%–98.1%) | 1.278 | 78.3% | +8.7% |
|  | Under | 14.9% (1.9%–34.0%) | 3.250 | 30.8% | -51.6% |
| Match corners 9.5 | Over | 77.5% (56.0%–93.6%) | 1.476 | 67.7% | +14.4% |
|  | Under | 22.5% (6.4%–44.0%) | 2.400 | 41.7% | -45.9% |
| Match corners 10.5 | Over | 68.4% (45.6%–87.4%) | 1.769 | 56.5% | +21.1% |
|  | Under | 31.6% (12.6%–54.4%) | 1.870 | 53.5% | -41.0% |
| Racing Santander corners 5.5 | Over | 60.1% (41.5%–76.9%) | 1.833 | 54.5% | +10.2% |
|  | Under | 39.9% (23.1%–58.5%) | 1.800 | 55.6% | -28.2% |
| Deportivo corners 4.5 | Over | 72.5% (55.1%–86.9%) | 1.667 | 60.0% | +20.9% |
|  | Under | 27.5% (13.1%–44.9%) | 2.050 | 48.8% | -43.7% |

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882780) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401882780) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=43.48&longitude=-3.79&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) (2026-12-02T02:59:49Z) · [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) (2026-12-02T02:59:48Z) · [Source 3](https://www.laliga.com/noticias/quienes-juegan-el-play-off-de-ascenso) (2026-12-02T02:59:49Z) · [Source 4](https://www.realracingclub.es/noticias/el-racing-prepara-su-visita-copera-a-reus) (2026-12-02T02:59:50Z) · [Source 5](https://www.realracingclub.es/noticias/tropiezo-copero-en-reus-3-1) (2026-12-02T02:59:50Z) · [Source 6](https://www.rcdeportivo.es/gl/calendario-depor) (2026-12-02T02:59:50Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/87/schedule?season=2026) (2026-12-02T02:48:35Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/87/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/90/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/90/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401882791](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882791) (2026-12-02T02:49:22Z)
- [ESPN box score 401882794](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882794) (2026-12-02T02:49:27Z)
- [ESPN box score 401882800](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882800) (2026-12-02T02:49:23Z)
- [ESPN box score 401882806](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882806) (2026-12-02T02:49:22Z)
- [ESPN box score 401882812](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882812) (2026-12-02T02:49:23Z)
- [ESPN box score 401882813](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882813) (2026-12-02T02:49:21Z)
- [ESPN box score 401882819](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882819) (2026-12-02T02:49:20Z)
- [ESPN box score 401882824](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882824) (2026-12-02T02:49:24Z)
- [ESPN box score 401882831](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882831) (2026-12-02T02:49:22Z)
- [ESPN box score 401882834](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882834) (2026-12-02T02:49:27Z)

</details>

## 13. Celta Vigo at Barcelona

LaLiga · 05 Dec 20:00 UTC · Spotify Camp Nou · ESPN 401882783

**Primary prediction** · Match result (1X2), **Barcelona win at 75.6%**, medium confidence (range 61.9%–83.3%). Barcelona’s league attack has a large sustained edge in xG, shot volume and possession. They avoid travel between the Atlético and Celta games.

**Most probable match winner** · Barcelona. The table below includes the draw.

**Highest probability among priced lines** · Celta Vigo goals 1.5 · Under (77.7%, 1.161, EV -9.8%). **Best estimated value across priced lines** · Match result · Draw (14.6%, 10.500, EV +53.3%). Evidence moderate, range 9.2%–22.4%.

**Wagering verdict** · Pick Barcelona -2.5 / Celta Vigo +2.5 · Celta Vigo +2.5 (66.2%, 1.870, EV +23.8%). Range-floor EV +7.3%. Insufficient evidence for a wager-level historical comparison (4 same-market forecasts within seven points).

### Match evidence and matchup

- **Reported facts** · Barcelona follow Atlético with Celta and then Manchester City, all at home. Celta lost 2–1 each to Madrid, Bournemouth and Villarreal, and had a Copa tie scheduled at Arosa before the trip. Celta named a 24-player cup squad and reported Miguel Román and Hugo González injured for that tie. [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) [Source 3](https://www.fcbarcelona.com/en/news/4615401/december-with-three-competitions-in-play) [Source 4](https://www.fcbarcelona.com/en/noticies/) [Source 5](https://rccelta.es/equipo/actualidad/convocatoria-del-celta-para-la-cita-copera-ante-el-arosa-sc/)
- **Home case** · Barcelona’s league attack has a large sustained edge in xG, shot volume and possession. They avoid travel between the Atlético and Celta games.
- **Away case** · Celta have lost narrowly to strong opponents and can exploit an altered Barcelona press. Giráldez can distribute Copa minutes, while Barcelona have high-priority matches on both sides of this fixture.
- **Context and form challenge** · Both December 2 lineups and results were still future information. A Barcelona win can coexist with a narrow score and a failed -2.5 handicap. The side’s actual scoring above xG and heavy schedule make an extreme win probability fragile.
- **Score model challenge** · The shared-pace score stress gives Barcelona win 75.1%. Low-score dependence and venue-specific scenarios feed the ranges. Insufficient comparable high/low-confidence calls for event-level calibration (4 within 7 percentage points).
- **Consensus** · Blended Barcelona win 75.6% / xG-led Barcelona win 73.8% / Goals-led Barcelona win 77.1% / Rapid current season Barcelona win 66.7%. The xG-led, goals-led and rapid-form fits keep the same leading result. Barcelona win is the leading 1X2 result at 75.6%. Barcelona’s league attack has a large sustained edge in xG, shot volume and possession. They avoid travel between the Atlético and Celta games. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Match result, Draw at +53.3%. The single wagering pick is Celta Vigo +2.5 (Barcelona -2.5 / Celta Vigo +2.5), with scenario-floor EV +7.3%.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Barcelona | 14 MP, GF/GA 4.00/1.14, xG/xGA 3.22/1.06 | GF/GA 3.40/1.40, xG/xGA 2.45/1.18 | 70% possession, SoT for/against 8.1/3.4, corners for/against 6.8/2.8 | 72 hours from scheduled LALIGA kickoff on 02 Dec 20:30 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in La Coruña, Spain. Next scheduled kickoff is 72 hours later (UEFA Champions League). |
| Celta Vigo | 14 MP, GF/GA 0.86/1.00, xG/xGA 1.13/1.28 | GF/GA 0.40/1.40, xG/xGA 1.54/1.47 | 49% possession, SoT for/against 3.4/4.1, corners for/against 3.1/4.4 | 72 hours from scheduled Copa del Rey kickoff on 02 Dec 20:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Villagarcía de Arosa, Spain. Next scheduled kickoff is 118 hours later (UEFA Europa League). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 22 Apr 2026 Barcelona 1–0 Celta Vigo. 09 Nov 2025 Celta Vigo 2–4 Barcelona.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Barcelona** (4-3-3) · Joan García, Gerard Martín, Pau Cubarsí, João Cancelo, Eric García, Frenkie de Jong (out), Pedri, Dani Olmo, Raphinha, Anthony Gordon, Lamine Yamal. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882794)
- **Celta Vigo** (3-4-3) · Andrei Radu, Sebastián Cáceres, Marcos Alonso, Álvaro Núñez, Andrés Antañón, Ilaix Moriba, Javi Galán, Javi Rueda, Ferran Jutglà, Williot Swedberg, Hugo Álvarez. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882795)

**Weather** · 8°C near kickoff, 0.0 mm of precipitation and 13 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=41.38&longitude=2.12&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Corners (no quote on the ESPN DraftKings board) · Goalscorers (no quote on the ESPN DraftKings board).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Barcelona win | 75.6% (61.9%–83.3%) | 1.125 | 88.9% | -15.0% |
|  | Draw | 14.6% (9.2%–22.4%) | 10.500 | 9.5% | +53.3% |
|  | Celta Vigo win | 9.8% (4.1%–19.2%) | 14.000 | 7.1% | +37.4% |
| Match goals 4.5 | Over | 29.1% (17.7%–41.0%) | 2.200 | 45.5% | -35.9% |
|  | Under | 70.9% (59.0%–82.3%) | 1.645 | 60.8% | +16.6% |
| Barcelona -2.5 / Celta Vigo +2.5 | Barcelona -2.5 | 33.8% (19.6%–42.6%) | 1.800 | 55.6% | -39.2% |
|  | Celta Vigo +2.5 ★ | 66.2% (57.4%–80.4%) | 1.870 | 53.5% | +23.8% |
| Both teams to score | Yes | 54.9% (45.7%–63.5%) | 1.769 | 56.5% | -2.9% |
|  | No | 45.1% (36.5%–54.3%) | 2.000 | 50.0% | -9.8% |
| First-half result | Barcelona win | 53.8% (41.3%–61.8%) | 1.351 | 74.0% | -27.4% |
|  | Draw | 32.6% (25.2%–40.7%) | 3.500 | 28.6% | +14.2% |
|  | Celta Vigo win | 13.6% (7.2%–22.6%) | 11.000 | 9.1% | +49.8% |
| Second-half result | Barcelona win | 64.7% (51.6%–72.9%) | 1.278 | 78.3% | -17.3% |
|  | Draw | 24.5% (17.6%–33.2%) | 4.100 | 24.4% | +0.4% |
|  | Celta Vigo win | 10.8% (4.5%–19.7%) | 9.500 | 10.5% | +2.7% |
| Barcelona goals 1.5 | Over | 75.1% (62.7%–83.9%) | 1.101 | 90.8% | -17.3% |
|  | Under | 24.9% (16.1%–37.3%) | 5.240 | 19.1% | +30.3% |
| Barcelona goals 2.5 | Over | 50.6% (36.0%–61.7%) | 1.386 | 72.1% | -29.8% |
|  | Under | 49.4% (38.3%–64.0%) | 2.640 | 37.9% | +30.3% |
| Barcelona goals 3.5 | Over | 28.6% (15.9%–39.3%) | 1.980 | 50.5% | -43.4% |
|  | Under | 71.4% (60.7%–84.1%) | 1.680 | 59.5% | +20.0% |
| Celta Vigo goals 0.5 | Over | 58.8% (50.7%–69.4%) | 1.680 | 59.5% | -1.1% |
|  | Under | 41.2% (30.6%–49.3%) | 1.980 | 50.5% | -18.5% |
| Celta Vigo goals 1.5 | Over | 22.3% (14.9%–32.7%) | 4.180 | 23.9% | -6.8% |
|  | Under | 77.7% (67.3%–85.1%) | 1.161 | 86.1% | -9.8% |

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882783) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401882783) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=41.38&longitude=2.12&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) (2026-12-02T02:59:49Z) · [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) (2026-12-02T02:59:48Z) · [Source 3](https://www.fcbarcelona.com/en/news/4615401/december-with-three-competitions-in-play) (2026-12-02T02:59:48Z) · [Source 4](https://www.fcbarcelona.com/en/noticies/) (2026-12-02T02:59:48Z) · [Source 5](https://rccelta.es/equipo/actualidad/convocatoria-del-celta-para-la-cita-copera-ante-el-arosa-sc/) (2026-12-02T02:59:48Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/83/schedule?season=2026) (2026-12-02T02:48:35Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/83/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/85/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/85/schedule?season=2026&fixture=true) (2026-12-02T02:48:36Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401882794](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882794) (2026-12-02T02:49:27Z)
- [ESPN box score 401882795](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882795) (2026-12-02T02:49:19Z)
- [ESPN box score 401882798](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882798) (2026-12-02T02:49:19Z)
- [ESPN box score 401882804](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882804) (2026-12-02T02:49:19Z)
- [ESPN box score 401882815](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882815) (2026-12-02T02:49:22Z)
- [ESPN box score 401882816](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882816) (2026-12-02T02:49:27Z)
- [ESPN box score 401882818](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882818) (2026-12-02T02:49:23Z)
- [ESPN box score 401882822](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882822) (2026-12-02T02:49:22Z)
- [ESPN box score 401882832](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882832) (2026-12-02T02:49:19Z)
- [ESPN box score 401882833](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882833) (2026-12-02T02:49:18Z)

</details>

## 14. Espanyol at Alavés

LaLiga · 04 Dec 20:00 UTC · Mendizorrotza · ESPN 401882786

**Primary prediction** · Match result (1X2), **Alavés win at 46.0%**, medium confidence (range 35.3%–54.8%). Alavés can accept a lower share of possession and use direct attacks and second balls. The home side has produced more recent chances than Espanyol.

**Most probable match winner** · Alavés. The table below includes the draw.

**Highest probability among priced lines** · Espanyol goals 2.5 · Under (92.8%, 1.036, EV -3.9%). **Best estimated value across priced lines** · Espanyol corners 3.5 · Under (55.7%, 2.150, EV +19.9%). Evidence weak, range 41.2%–70.6%.

**Wagering verdict** · No pick. No moderate-evidence price held up at the required downside threshold.

### Match evidence and matchup

- **Reported facts** · Alavés beat Deportivo 3–1 and Real Madrid 2–1 before winning 2–0 away at Gimnástica de Torrelavega in the cup. Eder Sarabia’s Espanyol drew 0–0 with Getafe after a 1–0 away win at Athletic. The venue is Mendizorroza. [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) [Source 3](https://campaigns.rcdespanyol.com/es/noticia/convocatoria-para-el-espanyolgetafe/21108) [Source 4](https://deportivoalaves.com/es/noticias/la-gimnastica-de-torrelavega-segundo-rival-copero) [Source 5](https://www.rcdespanyol.com/es/noticia/entradas-para-el-deportivo-alaves-rcd-espanyol/21077)
- **Home case** · Alavés can accept a lower share of possession and use direct attacks and second balls. The home side has produced more recent chances than Espanyol.
- **Away case** · Espanyol’s defense has held up across recent league games and they have a day more recovery since their previous match. Their best path is a low-event match decided by one moment.
- **Context and form challenge** · Alavés’ result in Madrid is meaningful but its season-long xG differential is close to neutral. Very low Espanyol scoring has a small sample and their full availability was unverified, so avoid a large extrapolation.
- **Score model challenge** · The shared-pace score stress gives Alavés win 45.7%. Low-score dependence and venue-specific scenarios feed the ranges. Closest prior top 1X2 calls averaged 46.0% and hit 10/15. Small sample and probability-matched only.
- **Consensus** · Blended Alavés win 46.0% / xG-led Alavés win 47.4% / Goals-led Alavés win 44.0% / Rapid current season Alavés win 42.5%. The xG-led, goals-led and rapid-form fits keep the same leading result. Alavés win is the leading 1X2 result at 46.0%. Alavés can accept a lower share of possession and use direct attacks and second balls. The home side has produced more recent chances than Espanyol. The xG-led, goals-led and rapid-form fits keep the same leading result. The largest raw EV is Espanyol corners 3.5, Under at +19.9%. No price cleared the probability, evidence and downside thresholds together.

| Team | League sample | Last five league matches | Territory | Recovery and travel |
|---|---|---|---|---|
| Alavés | 14 MP, GF/GA 1.43/1.36, xG/xGA 1.36/1.34 | GF/GA 1.40/1.80, xG/xGA 1.55/1.56 | 40% possession, SoT for/against 4.4/4.4, corners for/against 4.1/5.1 | 72 hours from Copa del Rey kickoff on 01 Dec 20:00 UTC. Prior eight days include 2 completed or scheduled matches, with away venues in Madrid, Spain, Torrelavega, Spain. Next scheduled kickoff is 185 hours later (LALIGA). |
| Espanyol | 14 MP, GF/GA 1.00/1.00, xG/xGA 0.97/1.19 | GF/GA 0.60/0.40, xG/xGA 0.67/1.05 | 48% possession, SoT for/against 3.4/4.9, corners for/against 3.1/5.9 | 96 hours from LALIGA kickoff on 30 Nov 20:00 UTC. Prior eight days include 1 completed or scheduled matches, all at home. Next scheduled kickoff is 240 hours later (LALIGA). |

Rates are per match. GF/GA are actual goals for and against. xG/xGA are expected goals for and against. SoT denotes shots on target. Prior kickoff gaps are measured from kickoff to kickoff. Listed away venues do not establish travel itineraries.

**Recent league meetings** · 30 Jan 2026 Espanyol 1–2 Alavés. 02 Nov 2025 Alavés 2–1 Espanyol.

**Expected lineup baseline** · Projected from the last league XI and shape. Players marked out leave open positions. Late rotation remains uncertain.

- **Alavés** (5-3-2) · Antonio Sivera, Ville Koski, Jonny, Nahuel Tenaglia, Abde Rebbach, Ángel Pérez, Antonio Blanco, Denis Suárez, Pablo Ibáñez, Mariano Díaz, Toni Martínez. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882789)
- **Espanyol** (5-3-2) · Ángel Fortuño, Leandro Cabrera, Quilindschy Hartman, Omar El Hilali, Roger Hinojo, Alejandro Santiago, Pol Lozano, Bryan Zaragoza, Rafael Bauza, Javier Puado, Roberto Fernández. [Last XI](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882792)

**Weather** · 4°C near kickoff, 0.0 mm of precipitation and 8 km/h gusts in the kickoff-hour forecast. No separate weather coefficient was applied. [ECMWF forecast run](https://single-runs-api.open-meteo.com/v1/forecast?latitude=42.83&longitude=-2.69&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120)

**Coverage gaps** · Actual starting teams and minutes, full fitness for players outside the cited updates, training load and stadium pitch conditions remained unverified. Skipped priced players with too little usable appearance history or reported unavailability, and market families missing a verified quote. Assists (no verified quote on the ESPN DraftKings board) · Goalscorers (no quote on the ESPN DraftKings board).

### Priced team and match markets

| Market | Outcome | Model p (range) | DK decimal | Break-even | EV |
|---|---|---:|---:|---:|---:|
| Match result | Alavés win | 46.0% (35.3%–54.8%) | 2.000 | 50.0% | -8.1% |
|  | Draw | 27.6% (21.8%–33.4%) | 3.350 | 29.9% | -7.6% |
|  | Espanyol win | 26.5% (18.6%–35.9%) | 3.950 | 25.3% | +4.5% |
| Match goals 2.5 | Over | 40.6% (29.7%–51.3%) | 2.100 | 47.6% | -14.7% |
|  | Under | 59.4% (48.7%–70.3%) | 1.741 | 57.4% | +3.3% |
| Alavés -0.5 / Espanyol +0.5 | Alavés -0.5 | 46.0% (35.3%–54.8%) | 1.909 | 52.4% | -12.3% |
|  | Espanyol +0.5 | 54.0% (45.2%–64.7%) | 1.769 | 56.5% | -4.4% |
| Both teams to score | Yes | 45.6% (36.1%–54.8%) | 1.833 | 54.5% | -16.3% |
|  | No | 54.4% (45.2%–63.9%) | 1.952 | 51.2% | +6.1% |
| First-half result | Alavés win | 30.9% (22.1%–38.4%) | 2.600 | 38.5% | -19.7% |
|  | Draw | 46.1% (38.7%–54.0%) | 2.050 | 48.8% | -5.5% |
|  | Espanyol win | 23.0% (15.8%–30.9%) | 4.200 | 23.8% | -3.4% |
| Second-half result | Alavés win | 38.9% (29.1%–47.2%) | 2.400 | 41.7% | -6.6% |
|  | Draw | 39.4% (32.3%–47.1%) | 2.300 | 43.5% | -9.3% |
|  | Espanyol win | 21.6% (14.2%–29.9%) | 3.800 | 26.3% | -17.8% |
| Alavés goals 0.5 | Over | 74.2% (65.7%–81.5%) | 1.216 | 82.2% | -9.8% |
|  | Under | 25.8% (18.5%–34.3%) | 3.770 | 26.5% | -2.6% |
| Alavés goals 1.5 | Over | 39.2% (29.4%–48.3%) | 2.100 | 47.6% | -17.7% |
|  | Under | 60.8% (51.7%–70.6%) | 1.637 | 61.1% | -0.5% |
| Alavés goals 2.5 | Over | 15.5% (8.1%–23.0%) | 4.540 | 22.0% | -29.4% |
|  | Under | 84.5% (77.0%–91.9%) | 1.154 | 86.7% | -2.6% |
| Espanyol goals 0.5 | Over | 61.5% (53.4%–69.2%) | 1.459 | 68.6% | -10.2% |
|  | Under | 38.5% (30.8%–46.6%) | 2.490 | 40.2% | -4.2% |
| Espanyol goals 1.5 | Over | 24.8% (17.1%–32.5%) | 3.250 | 30.8% | -19.5% |
|  | Under | 75.2% (67.5%–82.9%) | 1.282 | 78.0% | -3.5% |
| Espanyol goals 2.5 | Over | 7.2% (1.8%–12.9%) | 8.200 | 12.2% | -40.7% |
|  | Under | 92.8% (87.1%–98.2%) | 1.036 | 96.6% | -3.9% |
| Match corners 7.5 | Over | 66.5% (45.9%–84.1%) | 1.278 | 78.3% | -15.1% |
|  | Under | 33.5% (15.9%–54.1%) | 3.400 | 29.4% | +14.0% |
| Match corners 8.5 | Over | 54.2% (33.6%–73.7%) | 1.488 | 67.2% | -19.3% |
|  | Under | 45.8% (26.3%–66.4%) | 2.450 | 40.8% | +12.2% |
| Match corners 9.5 | Over | 42.1% (21.9%–62.1%) | 1.800 | 55.6% | -24.2% |
|  | Under | 57.9% (37.9%–78.1%) | 1.909 | 52.4% | +10.5% |
| Alavés corners 5.5 | Over | 49.1% (31.5%–66.1%) | 1.909 | 52.4% | -6.2% |
|  | Under | 50.9% (33.9%–68.5%) | 1.800 | 55.6% | -8.4% |
| Espanyol corners 3.5 | Over | 44.3% (29.4%–58.8%) | 1.625 | 61.5% | -28.1% |
|  | Under | 55.7% (41.2%–70.6%) | 2.150 | 46.5% | +19.9% |

**Correlations** · 1X2 and matching ±0.5 goal handicaps can represent the same result or its complement. Totals, BTTS, handicaps, team totals and scorers reuse the scoreline. Match and team corner totals overlap and share game-state effects.

**Source access**

- [ESPN fixture, teams and 1X2, handicap and total quotes](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882786) (2026-12-02T02:47:53Z)
- [ESPN DraftKings props board](https://www.espn.com/soccer/odds/_/gameId/401882786) (2026-12-02T02:49:11Z)
- [Football-Data current league match statistics](https://www.football-data.co.uk/mmz4281/2627/SP1.csv) (2026-12-02T02:49:30Z)
- [Open-Meteo ECMWF archived forecast](https://single-runs-api.open-meteo.com/v1/forecast?latitude=42.83&longitude=-2.69&hourly=temperature_2m,precipitation,wind_gusts_10m&timezone=GMT&models=ecmwf_ifs&run=2026-12-01T12:00&forecast_hours=120) (2026-12-02T02:58:13Z)
- [Source 1](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-15) (2026-12-02T02:59:49Z) · [Source 2](https://www.laliga.com/en-GB/laliga-easports/results/2026-27/gameweek-14) (2026-12-02T02:59:48Z) · [Source 3](https://campaigns.rcdespanyol.com/es/noticia/convocatoria-para-el-espanyolgetafe/21108) (2026-12-02T03:06:24Z) · [Source 4](https://deportivoalaves.com/es/noticias/la-gimnastica-de-torrelavega-segundo-rival-copero) (2026-12-02T02:59:48Z) · [Source 5](https://www.rcdespanyol.com/es/noticia/entradas-para-el-deportivo-alaves-rcd-espanyol/21077) (2026-12-02T02:59:50Z)
- [Home results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/96/schedule?season=2026) (2026-12-02T02:48:36Z) · [Home calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/96/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z) · [Away results](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/88/schedule?season=2026) (2026-12-02T02:48:35Z) · [Away calendar](https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/88/schedule?season=2026&fixture=true) (2026-12-02T02:48:35Z)

<details>
<summary>Match-level box scores and lineup evidence</summary>

- [ESPN box score 401882789](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882789) (2026-12-02T02:49:19Z)
- [ESPN box score 401882792](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882792) (2026-12-02T02:49:21Z)
- [ESPN box score 401882805](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882805) (2026-12-02T02:49:21Z)
- [ESPN box score 401882806](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882806) (2026-12-02T02:49:22Z)
- [ESPN box score 401882809](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882809) (2026-12-02T02:49:22Z)
- [ESPN box score 401882813](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882813) (2026-12-02T02:49:21Z)
- [ESPN box score 401882817](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882817) (2026-12-02T02:49:19Z)
- [ESPN box score 401882822](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882822) (2026-12-02T02:49:22Z)
- [ESPN box score 401882831](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882831) (2026-12-02T02:49:22Z)
- [ESPN box score 401882836](https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882836) (2026-12-02T02:49:22Z)

</details>


_Pre-event probability research. All outcomes can lose. Expected value depends on the quoted price, settlement and the accuracy of the model. Prices are snapshots._
