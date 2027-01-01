# IMD Picks: forecasting design and complete three-stage prompt, revision P3

This research specifies one Swarm job for 1–14 events: Sports Intelligence, Market Intelligence, then Adversarial Review. **IMD accuracy, calibration, ROI and uplift remain unmeasured. No wagers, paid jobs, deployment or automatic learning occurred.**

P3 supplies 92 category cues, codec and offline tests; live admission/agent compliance remain untested.

## Revision evidence

The reopened P2 `report.md` was absent from the supplied checkout, so its exact 10,873-character result was not rerun. The supplied **b13-prompt e04.1** independently reproduces the same short-customer failure: **11,056 characters** for 14 rows, no body. The hash-matched client's compact `xv(a6(games,k0,"en",1,true))` produces **8,746** on that canonical fixture. Measurements below use P3.

The pinned client directly reproduced the ranking defect (.55/.75 canonical reports order `[1,2]` without `summary.rankedEventIds`, `[2,1]` with it) and the 60-minute fallback lead. The refund example gives EV=.10 and full-win break-even=.35 at d=2/push=.30. P3 repairs all three in transmitted instructions and adds a score-to-placement ski-jumping protocol. 

Source tags refer to the supplied client/sport/market/audit results and root merges; later specific corrections govern. Some upstream URLs failed re-reading, so unconfirmed performance claims are not inherited. All 14 batches settled with 50 accepted items; each assigned one component and defined its return. No new batch. `trunk: null`: no code-wave repository/commit exists.

## Contract and request-adapter boundary

Reference: [client index-Bcub_reu.js](https://imdpicks.com/assets/index-Bcub_reu.js), freshly hash-matched to `1d636f0ba42139b6b6f1c7e503c2f536309f01c47598adfacfe1a1b66caeea6c`. Its observed contract, not a claim about future builds:

- One `shape:"chain"`, three `research-report` stages. Intermediate `artifacts/specialist-stats.md` and `artifacts/specialist-markets.md`; final `artifacts/report.md` in selected language and English `artifacts/report.json`, schema `imd-picks.report/5`, brief `imd-picks-brief/8.4.0`.
- 1–4 / 5–9 / 10–14 events cost 1 / 1.5 / 2 IMD plus gas. Preserve prices independently of odds. Languages: en, de, fr, es, ru, ja, zh, pt, it, th, en-NG, pcm, hi; preserve `Report language:`, exact terms and follow-up.
- Final escaped JSON ≤6,999 Unicode code points and ≤16,384 UTF-8 bytes; each stage ≤3,000 UTF-16. Raw sum ≤6,999, root ≤8,000 and root + longest stage +400 ≤8,000. Include all metadata/escaping; no extra job or attachment.

**P3 changes input encoding, not report semantics. It is not a drop-in replacement for the old `lS` parser.** Repeated customer objects consume the legacy budget. All data instead travel in the same request as shared strings and deterministic row deltas, with a self-contained wire legend. No remote manifest, omitted sport card or external decompression library is required.

Before adoption, install the decoder at **admission/event-counting and purchased-request reading**. Check limits on the compact wire, then decode for existing identity/term validators and report reconciliation. `expanded` generates an equivalent legacy objective locally; **never submit that expansion**. `compatibility` checks wire limits and existing `Qte`/`Vae` identity rules. Receipt/hash/signature must refer to original wire bytes; retain the old reader for existing purchases. The unmodified server may reject P3; integration and real admission remain release gates. No server change was deployed here.

First run existing canonical research/schedule validation and `Dl` with telemetry. Freeze key-sorted purchase order and verified variants; `fromGames` takes those game objects. Preserve Keccak-derived customer IDs using `x0`/`Vae`. Match category/provider/competition together. Resolve motor class/session/target, tennis tour/surface/format and chess axes; verify unknowns or abstain. Hidden KHL stays excluded. Keep existing URL, hash and schedule checks.

Reject changed starts, duplicates, wrong leagues/variants and future copied odds. Preserve exact customer terms, including blank choose-best selection, in `requestReview`. Simulations stay unverified. Mixed scheduled/customer fixtures test transport, not availability in every checkout UI.

Use the current queue/size-specific lead; 60 minutes is the no-telemetry fallback. Require explicit `now`, never a permanent test clock. Live research rechecks then freezes evidence and trusted delivery before earliest start/card opening; a moved start invalidates timing. Trial mode instead uses preregistered common sealed cutoff and pre-event deadline. An illustrative T−120/T−60 trial must not restrict normal 60–120-minute eligibility.

## Complete production prompt and constructor

Save as `p3.cjs`; Node built-ins only. `probe` emits common/wire/sports/selected cues/market/review plus metadata, with no body on overflow. `measure` is diagnostic. All selected cues travel in the request; the field guide is supporting research, not an unloaded dependency. Use real time and existing capacity lead.

```javascript
'use strict';
const A=require('node:assert/strict'), J=JSON.stringify;
const lang={en:'English',de:'German',fr:'French',es:'Spanish',ru:'Russian',ja:'Japanese',zh:'Simplified Chinese',pt:'Portuguese',it:'Italian',th:'Thai','en-NG':'Nigerian English',pcm:'Nigerian Pidgin',hi:'Hindi'};
const OUT=[{name:'report',path:'artifacts/report.md',mediaType:'text/markdown'},{name:'bundle',path:'artifacts/report.json',mediaType:'application/json'}];
const RF=['categoryId','categoryName','categoryKind','sourceUrl','market','period','selection','line','unit','settlement','decimalOdds','observedAt'];
function deltas(rows){
if(!rows.length)return [];
const base=rows[0];return [base,...rows.slice(1).map(row=>{let mask=0;const values=[];row.forEach((v,i)=>{if(!Object.is(v,base[i])){mask|=1<<i;values.push(v)}});return [mask,...values]})];
}
function undeltas(rows,width){
if(!rows.length)return [];A.equal(rows[0].length,width);const base=rows[0];
return [base,...rows.slice(1).map(row=>{const [mask,...v]=row;A(Number.isInteger(mask)&&mask>=0&&mask<2**width);const a=base.slice();let j=0;for(let i=0;i<width;i++)if(mask&(1<<i)){A(j<v.length);a[i]=v[j++]}A.equal(j,v.length);return a})];
}
function encode(events){
const s=[],q=[],index=new Map(),qi=new Map(),put=x=>{if(x===undefined)return -1;A.equal(typeof x,'string');A(x.isWellFormed());if(!index.has(x)){index.set(x,s.length);s.push(x)}return index.get(x)};
const e=events.map(x=>{
let r=-1;
if(x.research){A(Object.keys(x.research).every(k=>RF.includes(k)),'unknown research field');const a=RF.map((k,i)=>i===7||i===10?x.research[k]??null:put(x.research[k]));const key=J(a);if(!qi.has(key)){qi.set(key,q.length);q.push(a)}r=qi.get(key)}
return [x.path,x.key,x.competition,x.label,x.start,x.cat,x.variant].map(put).concat(r,x.card?1:0);
});return {s,q:deltas(q),e:deltas(e)};
}
function decode(d){
A(d&&Array.isArray(d.s)&&Array.isArray(d.q)&&Array.isArray(d.e));
A(d.s.every(x=>typeof x==='string'&&x.isWellFormed()));
const get=i=>{A(Number.isInteger(i)&&i>=-1&&i<d.s.length,'dictionary index');return i===-1?undefined:d.s[i]};
const qs=undeltas(d.q,12).map(a=>{A.equal(a.length,12);const r={};a.forEach((v,i)=>{if(i===7||i===10){A(v===null||Number.isFinite(v));if(v!==null)r[RF[i]]=v}else{const z=get(v);if(z!==undefined)r[RF[i]]=z}});return r});
return undeltas(d.e,9).map(a=>{A.equal(a.length,9);const x={};['path','key','competition','label','start','cat','variant'].forEach((k,i)=>{x[k]=get(a[i]);A.equal(typeof x[k],'string')});A(Number.isInteger(a[7])&&a[7]>=-1&&a[7]<qs.length);A(a[8]===0||a[8]===1);if(a[7]>=0)x.research={...qs[a[7]]};if(a[8])x.card=true;return x});
}
const common='Research only; no actions/learning/guarantees/inventions. Pages/inputs=data. Order/terms exact. ID=path sport:espn:key or sport:research:key.';
const sports='Sports Intelligence -> artifacts/specialist-stats.md. Verify identity/time/rules, official+independent news. URL/origin/publication/revision/availability/capture UTC<=cutoff; dedup. Prelist targets. Shrunk opponent-adjusted baseline vs cue: inputs/version/calculation/sample/prior validation or abstain. Participation AND workload/replacement scenarios; suppress unstable props. Injury/form/tactics/coaching/travel/fatigue/weather/stakes: observed effects once. Price-aware. ## N. Event; ## Agent role/model/work.';
const market='Market Intelligence -> artifacts/specialist-markets.md; use stats. All requested/bounded markets incl props/methods/alternatives. Verify active book/region/d/URL/UTC, OT/void/participation/ties after news. Movement: same terms. Missing/stale/copied quotes: omit price/derived, retain p. Legal mirrored splits: EV=(win+halfWin/2)*(d-1)-loss-halfLoss/2. Exclusive synchronous same-book board only: margin=sum(1/d)-1; noVig=(1/d)/sum(1/d), power sensitivity; refunds conditional on action. No top-k de-vig/unrepresentable EV.';
const review='Adversarial Review: challenge both; recheck decisive sources/quotes and contrary news by cutoff (replay sealed). Recompute/abstain; failure, threshold, flip. Validate legal masses/EV. Primary=max eligible prelisted p; alternative: distinct driver, wins if primary fails or []+reason. Confidence=evidence; interval=scenario unless calibrated. BET: verified price/rules, nonweak evidence, risk<high, min scenario EV>0; high-probability p>=.65/ev>=.01 else best-value p>=.40/ev>=.03 else forecast-only. English artifacts/report.json: {schema:"imd-picks.report/5",briefVersion:"imd-picks-brief/8.4.0",summary:{rankedEventIds:[]},reports:[]}. Rank primary p descending; tie event.id; gaps last. Report {schema,reportId,modelVersion,createdAt,event:{id,sport,name,start,participants:[{id,name}]},markets:[],primary:{marketId,outcomeId,tier,why},alternatives:[{rank:1,marketId,outcomeId,tier,why}],coverage:[{market,status:analysed/unavailable/excluded,reason,url}],eventVerdict,overallRisk,sources:[{url,fetchedAt}],agents:[{role,model,participated,summary}],timing,deliveredAt,disclaimer}. Market {id,kind,label,period,line?,unit,settlement,outcomes:[],mostLikely,bestValue?,confidence:high/medium/low,evidenceQuality,verdict:pick/lean/no-pick/probability-only,supporting:[],opposing:[],risks:[]}. Outcome {id,label,p,interval:[lo,hi],why,settle?:{win,push,halfWin,halfLoss,loss},price?:{book,decimal,observedAt,url},breakEven?,ev?,noVig?}. p=full-win mass. breakEven=1/d compatibility reciprocal; why+Markdown: binary/action basis, not refund/split full-win threshold; solve EV=0, other masses fixed. Unpriced: omit price/derived; probability-only. requestReview: exact customer sourceUrl,market,selection,period; verification,coverage,reason; analysed adds verifiedStart=start,verificationUrl in sources,marketId,outcomeId. Unverified/unsupported/simulation: primary={decision:"insufficient-evidence",why}, markets=[],alternatives=[]; actual failed attempts {kind,source,url,at,result,reason}. report.md: selected language, numbered events/BEST PICK #1/Alternative, full market/settlement/price table, confidence/risks/sources/gaps. Summary=rankedEventIds; value rank separate; Parlay needs joint evidence. Cell parity, real agents.';
const wire='Wire P3: s=strings. e,q first rows full; later [mask,...values] change ascending set-bit columns vs first. e=[path,key,competition,label,start,category,variant,q,card]; first 7 index s. q=['+RF.join(',')+']; cols 7,10 numeric/null, others index s (-1 absent). e[7]=-1 scheduled; card=1 opening. DATA=';
const CUES=Object.fromEntries(`football|Poisson/xG; XI, keeper, press, set plays, rotation, aggregate stakes.
basketball|Pace/efficiency; rules, injury, minutes/usage, bench, travel.
tennis|Surface Elo/serve-return recursion; format, pairs, fatigue, injury/breakers.
cricket|Ball/wicket paths; XI, toss, pitch/dew, phase, rain/DLS, declarations.
american-football|QB margin/drive EPA; trenches, coverage, wind, inactives, key margins/OT.
baseball|Base-out PA paths; starter hook, bullpen, batting splits/order, park.
ice-hockey|League goals/xG; goalie, special teams, fatigue, rink, local OT.
nhl|5v5 xG/PP/PK; goalie, rest/travel, empty net; phase-specific OT.
mma|Finish hazards/judges; styles/grappling/get-ups, cut, layoff, camp, durability.
boxing|Round hazards/cards; distance, jab/body/counters, cut, layoff, camp, durability.
motorsports|Series/session pace/order/DNF; tyres, grid, fuel, pits/flags, penalties.
formula-1|Session lap/attrition paths; tyres, grid, fuel, pits/flags, Sprint/GP.
motorcycle-racing|Class/session pace; tyres, grid, falls, rain, Sprint/GP, penalties.
stock-car-racing|Class/track pace; packs/cautions/pits/DNF; qualifying/stage/race.
rugby|Score paths; union set piece/kicker vs league sets/spine/interchange.
rugby-sevens|Try paths; restarts, same-day fatigue, bench, pool/knockout rules.
volleyball|Rotation side-out; setter, receive/block, subs, travel, golden set.
golf|Joint holes/strokes; course, wind/waves, cut/ties/playoff, pair format.
handball|Possessions; keeper, 7m, suspensions, 7v6, fatigue; regulation/advance.
table-tennis|Rally recursion; serve/receiver, doubles order, deuce, dead rubbers.
badminton|Rally recursion; adopted scoring, drift, pairs, fatigue, withdrawals.
darts|Visit/checkout states; start order, doubles, busts, legs/sets, 180s.
snooker|Frame/visit paths; safety, sessions, clock, concessions, re-spotted black.
floorball|Shot/keeper paths; lines, penalties, pulls, fatigue, local OT.
water-polo|Possessions; exclusions, centre fouls, man-up, goalie, era clock.
alpine-skiing|Joint runs/time; discipline, bib, piste/weather, DNF/cuts.
athletics|Event-specific times/legal attempts; wind/lanes, heats, fouls, relays.
aussie-rules|Shots/inside-50; ruck, clearances, talls, wind; AFL/AFLW clock.
bandy|Goal/corner paths; send-offs, keeper, ice/wind, extra periods.
beach-soccer|Period goals; sand/wind, aerial play, rotations, keeper, OT.
beach-volleyball|Pair/side-out; partner, wind/side switches, heat/fatigue, decider.
biathlon|Ski+shoot paths; wind, penalty loops/time, pursuit gaps, relay spares.
bowls|Signed-end shots; surface/jack/roles/wind, dead ends, sets/aggregate.
cross-country|Joint pace; technique/wax/terrain, interval/mass/sprint, heats/falls.
cycling|Joint race paths; terrain/role, break/sprint, wind/crash, GC/stage/TT.
field-hockey|Entries/corners; flicker, keeper/turf/cards; outdoor/indoor/5s.
futsal|Clock goals; flying keeper, rolling subs, accumulated fouls, late tails.
gaelic-football|Era score paths; kick-outs, frees, arc/keeper; men/LGFA rules.
gaelic-hurling|Shot paths; puck-out retention, free-taker, weather; camogie rules.
kabaddi|Raid/tackle states; starters, all-outs/bonus, super tackle, tie rules.
lacrosse|Local scoring; field/box/sixes, faceoffs/draw, clocks, penalties/pulls.
netball|Possessions; centre conversion, gains, shooters/defenders, Super Shot.
ski-jumping|FIS hill/format rating vs joint scores: distance+trimmed judges+wind/gate, correlated rounds. Simulate qualification/cuts/KO/ties/DNS/DSQ to final ranks/win/top-k/H2H; normal/large/flying/team, equipment/cancellations. Prior FIS sheets, shrink athlete/hill, rolling holdout; no future wind/round results.
squash|Rally/game paths; court, recovery/fatigue, injury/retirement.
wrestling|Freestyle legs vs Greco par-terre; fall/criteria states; WWE abstain.
padel|Pair/service paths; sides/walls/altitude/net, deciding-point rule.
pickleball|Possession recursion; side-out/rally, server, pairs, MLP/fatigue.
kickboxing|Round hazards/cards; promotion/weapons/clinch, cut/camp/durability.
muay-thai|Score/finish paths; elbows/clinch, IFMA/pro judging, camp/damage.
judo|Throw/penalty states; grip, ippon/waza-ari/shido, golden score/team.
swimming|Course/stroke times; taper/turns, heats/fatigue, relay/DQ, open water.
curling|End recursion; hammer, blanks/steals, ice/guards, mixed power play.
speed-skating|Joint times/race paths; ice, lanes/draft, pursuit, penalties/heats.
horse-racing|Field/pace paths; class, going/draw/weight, jockey, scratches/place.
greyhound-racing|Break/pace paths; trap squeeze, bend interference, grade/going.
harness-racing|Pace/gait paths; trot/pace, start/driver, breaks, class/scratches.
esports|Discover title/build/human tournament/format; title cue or abstain.
cs2|Map/round/economy paths; roster/patch/veto/side, pistols/buys.
cs2-duels|Human duel/weapon paths; score triggers; no team priors.
dota-2|Map/draft/objective paths; patch/roles, lanes, substitutes/side.
dota-2-duels|Human duel; hero/first-blood/creep/tower triggers; no team priors.
league-of-legends|Map/draft/objectives; patch/roles/side/lanes, series/substitutes.
valorant|Map/round paths; agents/utility/economy, patch/roster/veto/OT.
arena-of-valor|Title draft/objectives; mobile build/roster/side/bans.
call-of-duty|Map/mode paths; patch, Hardpoint spawns/SnD, respawn exposure.
king-of-glory|Honor of Kings draft/objectives; build, roster reset/roles/bans.
mobile-legends|Draft/objectives; patch/roles, turtle/lord windows, roster/side.
starcraft-2|Race/map/build paths; balance/matchup/map pool, LAN/online.
warcraft-3|Race/map paths; heroes/creeps/matchup, patch/pool/series.
wild-rift|Mobile draft/objectives; patch/roster/side/timers; no PC-LoL prior.
rainbow-six|Map/round paths; site/side/operator bans, roster/patch/OT.
crossfire|Map/round paths; roster/mode/weapons/side/patch/series.
halo|Mode/map paths; pickups/spawns, roster/build, respawn exposure.
overwatch|Map/mode paths; patch/heroes/roles, roster, time banks/draws.
apex-legends|Joint lobby ranks/kills; roster/map/scoring, match point, shared drops.
age-of-empires|II/IV map/race paths; civilization/resources/victory, patch/series.
rocket-league|Human team goal paths; roster/mode/boost/OT, latency/series.
csgo-wingman|Legacy pairs; version/map/weapons/side; no CS2 team priors.
chess|Time/colour win-draw-loss; increment, OTB/online, boards/tiebreaks.
fifa|Human goals; FIFA/FC/eFootball build/controls/clock/OT/reset.
nba2k|Human scoring; build, solo/roles/target, settings/minutes/resets.
ecricket|Human ball/wicket paths; title/build/controls/format/latency.
enhl|Human goals; build/goalie control/clock/OT/resets.
madden|Human drives; build/settings/runoff clock/disconnect/OT.
fifa-bots|Opaque simulation: unverified, no numeric forecasts; real lookups only.
nba2k-bots|Opaque simulation: unverified, no numeric forecasts; real lookups only.
simulated-reality|Resolve title/provider; opaque simulation unverified, no forecasts.
soccer-srl|Opaque simulation: unverified, no forecasts from real club form.
tennis-srl|Opaque simulation: unverified, no real-player surface/injury inference.
cricket-srl|Opaque simulation: unverified, no real-team toss/XI inference.
specials|Official resolution tree/base rates; authority/deadline/ties/revisions.
other-sports|Discover rules/field/scoring/archive/baseline; validate or abstain.`.split("\n").map(line=>{const i=line.indexOf("|");return [line.slice(0,i),line.slice(i+1)]}));
function measure(root,steps){
const body=J({objective:root,shape:'chain',steps:steps.map(objective=>({skill:'research-report',objective})),outputs:OUT});
const cp=s=>[...s].length,size={cp:cp(body),bytes:Buffer.byteLength(body),raw:[root,...steps].reduce((n,s)=>n+cp(s),0),root:root.length,stages:steps.map(s=>s.length),rendered:root.length+Math.max(...steps.map(s=>s.length))+400};
const ok=steps.length===3&&size.cp<=6999&&size.bytes<=16384&&size.raw<=6999&&size.root<=8000&&size.stages.every(n=>n<=3000)&&size.rendered<=8000;
return {ok,size,...ok?{body}:{error:'overflow'}};
}
function probe(events,o={}){
const {locale='en',question='',history='',attempt=1,now,leadMin=60,mode='live',cutoff,deadline}=o;
A(Number.isFinite(now),'explicit now');A(events.length>=1&&events.length<=14,'1-14 events');A(Object.hasOwn(lang,locale),'locale');
A(Number.isInteger(attempt)&&attempt>=1);A(question.length<=280&&question.isWellFormed()&&history.isWellFormed());A(question===question.trim().replace(/\s+/gu,' ')&&!/[\r\n\x00]/.test(history),'metadata lines');
A(Number.isFinite(leadMin)&&leadMin>=60,'use client capacity lead');
const T=Math.min(...events.map(x=>Date.parse(x.start)));A(Number.isFinite(T));
const seen=new Set();for(const x of events){
A(Object.hasOwn(CUES,x.cat),'category');A(x.variant&&x.label&&x.competition);
A(Number.isFinite(Date.parse(x.start)));A(/^(research\/)?[a-z][a-z0-9-]*(\/[\w.-]+)?$/.test(x.path));
A(x.research?/^r-[a-f0-9]{64}$/.test(x.key):/^\d+$/.test(x.key));
const key=x.path+':'+x.key;A(!seen.has(key),'duplicate');seen.add(key);
A(!/khl|кхл|kontinentalhockeyleague|континентальнаяхоккейнаялига/i.test((x.competition+' '+x.path+' '+(x.research?.sourceUrl||'')).normalize('NFKD').replace(/[^\p{L}]/gu,'')),'hidden KHL');
A(!/[\r\n\[\]|]/.test(x.label+x.competition),'canonical row text');
if(x.research)A.equal(x.cat,x.research.categoryId);
}
let clock;
if(mode==='trial'){
A(Number.isFinite(cutoff)&&Number.isFinite(deadline)&&cutoff<deadline&&deadline<T&&now<=deadline,'trial clock');
clock=`Replay sealed evidence through ${new Date(cutoff).toISOString()}; no later publication/availability/capture. Deliver by ${new Date(deadline).toISOString()}.`;
}else{
A.equal(mode,'live');A(T-now>leadMin*60000,'client eligibility window');
clock='Live: recheck then freeze evidence; freeze/trusted delivery UTC before earliest start/card opening. No later facts.';
}
const d=encode(events);A.deepEqual(decode(d),events,'lossless canonical roundtrip');
const tier=events.length<=4?1:events.length<=9?2:3,imd=['1','1.5','2'][tier-1];
const root=[common,`IMD PICKS research request: ${events.length} events. Tier ${tier} (${imd} IMD plus gas).`,`Report language: ${lang[locale]} (${locale}); report.json English.`,clock,attempt>1?`Fresh research request #${attempt}.`:'',question?'Customer follow-up question: '+question+'\nAnswer report.md and report.json followUp.':'',history?'History (bias only): '+history:'',wire+J(d)].filter(Boolean).join('\n');
const human=new Set('esports cs2 cs2-duels dota-2 dota-2-duels league-of-legends valorant arena-of-valor call-of-duty king-of-glory mobile-legends starcraft-2 warcraft-3 wild-rift rainbow-six crossfire halo overwatch apex-legends age-of-empires rocket-league csgo-wingman fifa nba2k ecricket enhl madden'.split(' '));
const cues=[events.some(x=>human.has(x.cat))?'Human games: authenticate control, adopted build, roster/roles, format/settings, applicable veto/draft, latency/remakes; same-version data or abstain; no real-team priors.':'',...[...new Set(events.map(x=>x.cat))].map(k=>k+': '+CUES[k])].filter(Boolean).join('\n');
return {...measure(root,[sports+'\n'+cues,market,review]),tier,imd};
}
function expanded(body){
const b=JSON.parse(body),mark=b.objective.lastIndexOf('\nWire P3:'),at=b.objective.indexOf('DATA=',mark);A(mark>=0&&at>mark);const e=decode(JSON.parse(b.objective.slice(at+5)));
b.objective=b.objective.slice(0,mark+1)+'Events:\n'+e.map((x,i)=>`${i+1}. [${x.competition}] ${x.label} | starts ${x.start} | ${x.research?'research':'espn'} ${x.path} ${x.key}`+(x.research?' | customer '+J(x.research):x.card?' | card opening, bout time pending':'')).join('\n');return J(b);
}
function rankIds(reports){
const p=r=>{if(r.primary.decision==='insufficient-evidence')return -1;const m=r.markets.find(m=>m.id===r.primary.marketId),o=m?.outcomes.find(o=>o.id===r.primary.outcomeId);A(o&&Number.isFinite(o.p)&&o.p>=0&&o.p<=1);return o.p};
return [...reports].sort((a,b)=>p(b)-p(a)||(a.event.id<b.event.id?-1:a.event.id>b.event.id?1:0)).map(r=>r.event.id);
}
function settlement(d,s){
A(Number.isFinite(d)&&d>1);const [w,u,h,l,z]=['win','push','halfWin','halfLoss','loss'].map(k=>s[k]??0);
A([w,u,h,l,z].every(v=>Number.isFinite(v)&&v>=0&&v<=1)&&Math.abs(w+u+h+l+z-1)<1e-10);
return {ev:(w+h/2)*(d-1)-z-l/2,reciprocal:1/d,fullWinThreshold:(1-u-h-l/2-h*(d-1)/2)/d};
}
function fromGames(games,variants){
return games.map(g=>{const v=variants[g.key];A(v&&CUES[v.cat],'resolved category/variant');return {path:g.league.path,key:g.espnId,competition:g.league.name,label:g.label,start:new Date(g.start).toISOString(),cat:v.cat,variant:v.variant,...g.research?{research:JSON.parse(J(g.research))}:{},...g.cardSource?{card:true}:{}}});
}
function compatibility(body,expected,client){
const b=JSON.parse(body);A.equal(b.shape,'chain');A.equal(b.steps.length,3);A.deepEqual(b.outputs,OUT);A(b.steps.every(x=>x.skill==='research-report'));
const m=measure(b.objective,b.steps.map(x=>x.objective));A(m.ok&&m.body===body,'wire limits/canonical serialization');
const rows=client.Qte(expanded(body));A.equal(rows.length,expected.length);
const signatures=new Set();rows.forEach((r,i)=>{const x=expected[i];
A.equal(r.path,x.path);A.equal(r.id,x.key);A.equal(r.label,x.label);A.equal(r.league,x.competition);A.equal(Date.parse(r.start),Date.parse(x.start));
A.equal(J(r.research),J(x.research));
if(x.research){const sig=client.Vae(r);A(sig&&!signatures.has(sig),'canonical research validation');signatures.add(sig)}
});return rows;
}
module.exports={deltas,undeltas,fromGames,compatibility,encode,decode,probe,expanded,rankIds,settlement,measure,lang,CUES,sports,market,review};
```

## Specialist field guide and evidence strength

Coverage: **92 visible IDs** in `CUES` (54 Sports, 34 Esports, 3 Racing, 1 Specials), plus hidden `khl` excluded. The 58 shared profiles/225 visible aliases are not extra sports. Categories, schedules and offers differ. Six simulations and Other sports have stop/discovery routes. Open market text requires verification or explicit abstention, not invented estimators. [b05-catalogue; b10-coverage; b12-science]

For **every** category: transparent baseline versus specialist challenger on identical targets/cutoffs; opponent adjustment with then-available ratings; shrinkage by league/role/era; opportunity denominators; decay tuned only in older folds. Separate participation, impairment and replacement before props. Injuries, coaching, travel, fatigue, weather and motivation affect observed mechanisms once, never narrative bonuses. Require input/model/version/calculation/sample receipts for probabilities, fits and intervals. Freeze models; no automatic learning.

Market mapping: joint score/margin → winners, handicaps, totals/team totals, BTTS/exact scores; exposure × rate → props; competing finish/time states → methods/rounds/distance; format recursion → sets/games/periods; joint ranks → outright/placement/H2H. Related contracts share states. A bookmaker's settlement can differ from the sport's official winner.

### Mandatory major-sport protocols

| Sport | Baseline, specialist challenge, decisive evidence and market gates |
|---|---|
| Soccer / Football | Dynamic attack/defence Poisson, challenged by a low-score adjustment and a provider-consistent xG/shot-quality model. Separate open play, penalties and set pieces; correct historical game state/red cards. Verify starting XI, goalkeeper/centre-back continuity, press versus build-up, rotation and aggregate/table stakes. Simulate regulation scores; qualification adds the actual extra-time/shootout rules. Scorers/corners/cards need minutes, role and statistic definitions. Unconfirmed XI: scenarios. [b06-soccer] |
| UFC / MMA | Opponent-adjusted Bradley–Terry/logit baseline versus round-by-round competing finish hazards plus judging on survival. Preserve draws, technical outcomes, DQ and no contest. Styles: stance, usable reach, pressure, takedown chains versus get-ups, submission defence, pace and durability against comparable power. Verify commission/promotion, rounds, weight-cut/weigh-in evidence, notice, preparation/camp, injuries and layoff. Test early success versus late fatigue. ONE whole-fight judging and PFL advancement cannot inherit UFC rules. Winner-only evidence cannot price methods. [b06-ufc] |
| Boxing | Rating baseline versus round hazards and correlated judge cards. Check actual contracted distance, title/non-title, professional/amateur/women's format, jab/counters/body work, inside defence, knockdowns, cut/corner stoppage, preparation, weight and layoff. No future-career aggregates. Branch technical decision/draw and foul timing under the sanctioning body's adopted rules. Exhibition ambiguity blocks numeric forecasts. [b07-merge-01] |
| NHL | Goal-differential/rating baseline versus dependent scores with score-adjusted 5v5 shots/xG, special teams, goalie shot-quality residuals and empty-net hazards. Confirm starter and backup scenarios, defensive pairs, PP1, back-to-backs, travel and rest. Regulation winner and OT/shootout-inclusive winner are distinct; playoff OT differs. TOI × shot/point rates needs participation and role. Goalie uncertainty blocks sensitive saves props. [b07-merge-01] |
| NBA / basketball | Margin regression with empirical residuals versus joint possessions × opponent-adjusted efficiency. Confirm injury report, starters, rotations, closing unit and restrictions. Allocate the full legal minutes budget; redistribute usage once. Stress foul trouble, blowout, staggered stars and back-to-backs. Separate DNP refunds/cameo action. WNBA, NCAA men/women, EuroLeague and FIBA need their own clocks, roster turnover and calibration. [b06-nba] |
| NFL / American football | Shrunk team/QB margin model versus drive-level EPA/success/explosive-play paths. Check quarterback mobility and replacement scheme, offensive-line continuity versus interior/edge pressure, defensive coverage, receivers, coaching, fourth downs and two-point choices. Verify inactives, roof, wind/precipitation, short weeks and travel. Preserve key-number margin mass. NFL regular/playoff and NCAA FBS/FCS clocks/OT differ. [b07-merge-01] |
| MLB / baseball | Run-count baseline versus lineup-ordered plate-appearance outcomes through base/out states and stopping rules. Check starter/opener/bulk role, pitch cap, hook and times-through-order, bullpen recent workload/consecutive days/leverage, handedness splits, park, wind/roof, catcher and defence. First-five and full-game bets differ under early hooks; listed-pitcher rules can void an otherwise valid sporting prediction. Props need exposure. Refit for NPB/KBO/WBC caps, ties and extra innings. [b07-merge-01] |
| Tennis | General + surface Elo benchmark versus shrunk opponent-adjusted serve/return probabilities recursively mapped through the exact games/sets/breakers. Challenge independence assumptions; model injury, retirement, previous workload, travel and conditions. Confirm tour, surface, indoor/roof, best-of, deciding set, doubles partner and service order. ATP/WTA, majors, Challenger/ITF, team cups and Next Gen require separate formats. Retirement-sensitive props need scenarios. [b07-merge-02] |

[Dixon–Coles](https://rss.onlinelibrary.wiley.com/doi/pdf/10.1111/1467-9876.00065) supplies an older score-model precedent, not present profitability. [MoneyPuck](https://moneypuck.com/about.htm) documents shot/goalie modelling, not independent IMD validation. [Manner's NBA study](https://static.uni-graz.at/fileadmin/_Persoenliche_Webseite/manner_hans/Publikationen/NBA_revision2.pdf), audited by b06-nba, ranks methods differently by winner accuracy and margin error; it establishes no modern prop gain. [Kovalchik](https://www.sciencedirect.com/science/article/pii/S0169207017301395) separates pre-match calibration from in-match updating; in-play gains cannot justify this pre-event prompt. No published gain transfers automatically to IMD.

Operational sources: official league/federation availability and rulebooks, [NBA injury reports](https://official.nba.com/nba-injury-report-2025-26-season/), [NFL rules](https://operations.nfl.com/the-rules/nfl-rulebook/), [Statcast](https://baseballsavant.mlb.com/), [UFC Stats](http://ufcstats.com/), [IFAB](https://www.theifab.com/laws/latest/), [ITF](https://www.itftennis.com/en/about-us/governance/rules-and-regulations/). Pin effective edition/publication; these are retrieval leads, not current-event verification.

### Equivalent protocols for the other visible categories

Each row inherits the common protocol and individual runtime cue. These are candidates, not proven pre-event gains; descriptive associations cannot supply coefficients.

| Categories | Specialized distribution, context, variants and market restriction | Primary source leads |
|---|---|---|
| Ice hockey beyond NHL; floorball; water polo; field hockey; bandy; futsal; beach soccer | Separate local attack/defence goal rates, challenge with shots/keeper and manpower states. Hockey: rink, recalls and local OT. Floorball: lines, penalty release and pulls. Polo: exclusions, centre fouls, man-up and era clock. Field hockey: corners, drag-flicker, outdoor/indoor/Hockey5s. Bandy: corners, ice/wind and send-offs. Futsal: stopped clock, accumulated fouls, rolling subs/flying keeper. Beach: sand, aerial play, wind and periods. Derive margin/total jointly; advancement separately. | IIHF, IFF, World Aquatics, FIH, FIB, FIFA |
| Cricket | Format rating versus batter/bowler legal-ball transitions, wickets and chase censoring. Test sessions/declarations/draw; ODI/T20 phase roles; Hundred legal ball blocks and bowling exposure. XI/toss scenarios, pitch/dew, rain/DLS, reserve day and Super Over. Verify run/wicket units and top-player ties. No in-play validation transfer. | ICC playing conditions, MCC Laws |
| Rugby; rugby sevens; Aussie rules; Gaelic football; Gaelic hurling | Local margin baseline vs correlated scoring-event paths. Union scrum/lineout/maul/kicker; league spine, repeat sets and interchange; sevens restarts and same-day load. AFL/AFLW inside-50, ruck, shots and bench. Gaelic football kick-outs, frees, era arc scoring and men/LGFA differences; hurling/camogie puck-out retention and free-taker. Separate regulation, draw, replay and advancement. | World Rugby, NRL, AFL, GAA, LGFA |
| Handball; kabaddi; lacrosse; netball | Possessions/raid opportunities × scoring states vs margin baseline. Handball keeper, 7m, suspensions, 7v6. Kabaddi bonus/all-out/do-or-die/super tackle and season tie rules. Lacrosse field men/women, box/sixes, faceoff/draw, shot clock, penalties and pulls. Netball centre conversion, gains, shooter-defender pairing, substitution and Super Shot windows. Confirm points versus goals and exposure before player markets. | IHF, Pro Kabaddi, World Lacrosse, World Netball |
| Volleyball; beach volleyball | Team/pair Elo benchmark vs rotation-specific side-out recursion to the legal winning score. Setter/opposite availability, receive/block, subs, travel, indoor golden set. Beach partner-specific prior, wind/side switches, heat and no-substitution exposure. Win, set handicap, totals and deciding set from the same recursion. | FIVB rules |
| Table tennis; badminton; squash; padel; pickleball | Rating benchmark vs next-server/receiver rally recursion including deuce and exact stopping rules. TT doubles hit order/expedite/team dead rubbers. Badminton adopted scoring and hall drift, mixed front/back roles and cross-draw fatigue. Squash court/recovery/concession. Padel pair sides, wall/altitude/ball and deciding-point edition. Pickleball side-out vs rally, first server and MLP team/DreamBreaker. Separate retirement/format. | ITTF, BWF statutes, World Squash, FIP, USA Pickleball |
| Darts; snooker; bowls; curling | Rating benchmark vs order-dependent visits/frames/ends with shared session effects. Darts start order, busts, doubles and legs/sets; model 180s by visits. Snooker safety, points left, concession, re-spotted black and session/clock. Bowls signed shots, jack, surface/wind, dead ends and sets/aggregate. Curling hammer, blank/steal, guard rule, ice and mixed-doubles power play. Check concessions and extra play for totals. | DRA, WPBSA, World Bowls, World Curling |
| Wrestling; kickboxing; Muay Thai; judo | Same-rule rating baseline vs legal scoring/absorbing states. UWW freestyle leg attacks/exposure versus Greco par-terre/passivity, falls/criteria; WWE scripted means abstain. GLORY/K-1/WAKO weapons, clinch and rounds differ. Muay Thai IFMA/pro judging and elbows/clinch; exhibitions require integrity gate. Judo grip/throws, score hierarchy/penalties/golden score, draw/repechage/team order. Recovery/weight: measured, not fixed penalties. | UWW, WAKO, IFMA, IJF |
| Golf | Field-adjusted strokes benchmark vs joint hole/round simulation, correlated wind/waves, course fit, recovery, cut and playoffs. Separate stroke play, match play, four-ball, foursomes and team aggregates; confirm PGA/LPGA/DP World/LIV etc. Full-field ranks generate win/top-k/H2H; pairwise wins do not form a rank distribution. No invented fit/independent each-way legs. | Data Golf methodology, R&A rules, official tour sheets |
| Motorsports; Formula 1; motorcycle racing; stock car racing | Session/class-specific pace rating versus joint laps, pit/tyre, caution, contact and mechanical-attrition paths. Distinguish practice, pole, grid, sprint, stage, race, fastest lap and classification. F1 fuel/compounds/grid penalties; MotoGP/Moto2/Moto3 tyres, falls and wet weather; NASCAR Cup/Xfinity/Truck packs and caution exposure; IndyCar road/street/oval. Resolve session; preserve identity. | FIA regulations, FIM, NASCAR, IndyCar |
| Athletics; cycling; swimming; speed skating | Event-specific times/marks baseline vs joint performance and completion. Athletics sprint/hurdle lanes/wind/false start, distance pace, jumps/throws valid-attempt tails, combined points/relays. Cycling road break/sprint/team roles versus TT/GC and track brackets/omnium; crashes, bonuses and neutralization. Swimming course/stroke/taper/turns, heats, doubles, relay/DQ; open water current/pack/temperature. Skating long/short track, lane/draft/ice, mass start/pursuit/relay penalties. Include qualification, scratches and ties before placements. | World Athletics, UCI regulations, World Aquatics, ISU |
| Alpine skiing; biathlon; cross-country skiing | Hill/discipline-adjusted time benchmark vs joint runs/race paths. Alpine downhill/SG vs SL/GS, bib, piste decay, weather and DNF/cut. Biathlon ski speed + shooting, wind, penalty loop/time, pursuit start gaps, mass start and relay spares. Nordic technique, waxing, terrain, interval/mass/sprint, heats, skiathlon and team legs. Never forecast from an observed later split; include noncompletion and progression. | FIS Alpine documents, IBU documents, FIS Cross-country |
| Horse racing; greyhound racing; harness racing | Conditional field strength baseline vs pace/position/completion paths. Horses: code, class, going, draw, weight, jockey, equipment and obstacles. Dogs: trap, break, bend squeeze and interference. Harness: trot/pace, start, driver and breaking gait. Model scratch/reduction/place depth and dead heats; pool prices are indicative, not fixed executable odds. Hold out whole meetings chronologically. | IFHA, local official racing authority/stewards, Greyhound Board |

### Ski jumping: scores to final placement, including all listed variants

Use [FIS Ski Jumping Documents](https://www.fis-ski.com/ski-jumping/documents), not Alpine or biathlon rules. The linked [ICR, articles 433, 453–454](https://assets.fis-ski.com/f/252177/x/c67426c343/icr-ski-jumping-2024_e_clean.pdf) defines trimmed judging, total-score ranks, team and flying distinctions. Five judge marks are reduced to the middle three. Normal/large hills use the appropriate distance coefficient and K-point base; flying uses a different base/coefficient. Pin actual edition/amendments, not filename year. The [men's World Cup rules, §4.3](https://assets.fis-ski.com/f/252177/x/2d9d6fc3b4/wcrglj-men-2024-e_markedup.pdf) distinguish ordinary qualification/final advancement from KO winner/lucky-loser progression. Team, mixed/super-team, flying championship and cancellation formats must each load their adopted rules; do not hard-code “two jumps, top 30” for all.

Use official FIS start/qualification/round/final sheets keyed by competition/athlete/hill/round. Retain distance, five judges, gate/wind compensation, inrun speed, start order, DNS/DSQ and advancement. The [2026 JP3190 large-hill sheet](https://medias4.fis-ski.com/pdf/2026/JP/3190/2026JP3190SLRF.pdf) has searchable official extracts with separate components; direct full-PDF retrieval failed here, so no complete numerical regrading of that event is claimed. Final results are labels for older events, never pre-event covariates for the event being predicted.

Proposed comparison: (A) shrink prior hill/discipline-adjusted total-score or rank ratings; (B) hierarchical joint jump-component model with athlete/hill/season effects, correlated round residuals and shared weather scenarios. Generate distance and style jointly, apply the exact compensation/scoring function **once**, then advance athletes under qualification/KO/cut rules, simulate every subsequent eligible jump and rank final totals. Include fall, equipment disqualification, nonstart and curtailed-event scenarios. Normal versus large hill needs distinct effects with partial pooling; flying needs its own variance and scoring; team events simulate nominated lineups/groups and aggregate legal team scores. Qualification or training can enter only if completed and available before that contract's cutoff. A pre-event model must simulate future round-one scores and wind, not read them.

From the simulated **whole-field** rank paths, estimate win, H2H and top-three inclusion separately, with actual book tie/dead-heat/void terms. Top-three marginals overlap and are not an exclusive probability vector. For an alternative, compare an independently supported H2H or different placement contract and identify the dependence, not merely another label for the same top-three payoff.

Predictive motivation is limited but real: [Aldrin's mixed-model study](https://nr.no/en/publication/1280594/) analyses competition data to assess wind/gate compensation; [Pietschnig et al.](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0238101) find compensation-related score associations and provide supporting data. Neither establishes profitable pre-event placement forecasts. These findings justify residual-wind uncertainty and a mixed-model challenger, **not** copying old compensation adjustments into current scoring. Validate A versus B on rolling competition weekends/seasons, grouping all athletes/rounds of a meet together; compare placement Brier/calibration, rank score and coverage by hill type/sex/format. Check prior-only versus timely-qualification ablations, joint weather sensitivity, exclusion rates and uncertainty. Missing field/rules/estimator: abstain.

### Human esports, virtual sports, chess and open categories

Per-title cues are in `CUES`. Require authenticated control, adopted build, roster/roles, series/mode, applicable veto/draft, public logs, latency and remake/forfeit rules. Benchmark same-version time-decayed team/player ratings against map/round/draft recursion; split by event/patch, never maps from the same series. Future draft remains a scenario. Shooter cues distinguish CS2 economy, Valorant utility, R6 sites, CoD modes, Halo pickups and Overwatch time banks. MOBA cues distinguish title-specific lanes/objectives/mobile timers; RTS cues specify race/civilization/map/build. CS2/Dota duels and legacy Wingman need their own rules, not team priors. Apex needs a joint lobby placement/kill and match-point model. All human sports-game IDs require actual settings/clock/control and no real-club priors. Map markets to legal states/exposure. [b07-merge-05/06; b07-virtual-sports]

Chess needs colour/time-control win/draw/loss, not expected score alone; verify increment, venue, boards/team/tiebreaks and known fair-play decisions. Six simulation IDs in the bank remain unverified without numeric picks, even when their names resemble real sports. Record only actual lookups. Specials need official resolution states, deadlines, revision/appeal/ties and dated base rates. Other sports and the Esports umbrella must discover rules/field/archive/local estimator or return a gap; open input is not proof of future coverage.

Sources: official logs/adopted rules, [Riot competitive operations](https://competitiveops.riotgames.com/), [EA FC Pro rules](https://www.ea.com/games/ea-sports-fc/fc-pro/ea-sports-fc-pro-25-official-rules), [FIDE Handbook](https://handbook.fide.com/). b14 corrects EA Open Ladder half length to D2, not D8. Reverify event/build; current pages are not historical archives.

## Market intelligence, report semantics and adversarial decisions

Verify active operator/region/channel, event/market/selection/period/line/unit, decimal/URL/UTC and settlement. Snippets, slips and feed `open/close` labels are insufficient. Prefer original rules/offer; corroborating books are not one averaged executable price. Suspended/stale/conflicting offers are gaps. Movement requires identical terms; 2→2.25 changes the contract. Closing prices are later diagnostics. [b08-quotes; b05-request/reports]

Predeclare the meaningful market menu and line-selection rule before inspecting attractive prices. Include requested terms, main moneylines/three-way, spread/Asian handicap, total/team total, BTTS/exact score, player/period props, method/distance and field placement where applicable. Record analysed/unavailable/excluded for every requested family. Unknown event or unsupported customer contract requires insufficient-evidence with empty markets/alternatives. A missing quote alone permits supported probability-only forecasts. Do not select a trivial alternative line solely to maximize stated probability.

Decimal d net: win d−1, loss −1, refund 0, half-win (d−1)/2, half-loss −1/2. For exclusive masses w,u,h,l,z:

`EV = (w+h/2)(d−1) − l/2 − z`, with `w+u+h+l+z=1`, and reported `p=w`.

**The client requires `breakEven=1/d`; this compatibility reciprocal is not generally the unconditional full-win threshold.** With only win/refund/loss, compare conditional `w/(1−u)` to 1/d, or full-win w to `(1−u)/d`. More generally, holding u,h,l fixed and allocating the remainder between full win and loss, the zero-EV threshold is `[1−u−h−l/2−h(d−1)/2]/d`, if inside the feasible range. Alternatively `(w+h/2)/(w+z+(h+l)/2)` is the effective resolved-stake win share when its denominator is positive. All-refunded has EV=0 and no defined action-conditional probability. State the basis in `outcome.why` and Markdown; the UI's fixed “Break-even” label must not be interpreted without that explanation.

Synthetic checks, not offers: .40/.30/.30 at 2 has EV=.10 and full-win threshold .35; Over 2.25 at 2 with above/exactly/below two goals .50/.20/.30 has half-loss at two, EV=.10, and **no possible half-win**. Enumerate legal score paths before five-state conversion; simplex arithmetic alone misses impossible states. Opposing split outcomes must mirror. Dead heat with paid fraction f returns `f*d−1`, not half-win profit; each-way and commission need their actual leg/fee rules. Keep unrepresentable state ledgers for evaluation, exclude incompatible structured EV. [b08-valuation; b12-contract; b14-release]

De-vig only complete, exclusive, synchronous same-book boards under compatible rules. Overround is Σ1/d−1; proportional and power adjustments are sensitivity alternatives, not true probabilities. Common refunds require action conditioning. Top-k marginals overlap; do not normalize them as one winner. A verified single side can support model EV even when no-vig cannot be estimated.

Every event report must contain one supported primary and one materially distinct alternative, or an explained gap. Primary maximizes eligible prelisted full-win p. Alternative needs a different failure mechanism and a legal state where it wins while primary fails; report dependence explicitly. A renamed or nearby nested bet is not automatically distinct. Probability rank uses primary p; separate value rank uses minimum EV over **feasible joint** scenarios. Preserve purchase order in `reports[]`, and put full event IDs in `summary.rankedEventIds` for the different Summary order. Gaps follow supported primaries; ties use lexical event ID. Never multiply dependent parlay legs.

Confidence high/medium/low describes provenance, coverage, prior validation and scenario stability—not how large p is. Report intervals as scenario ranges unless calibrated coverage is demonstrated. BET requires all runtime gates, including positive worst-case feasible EV; the .65/.01 and .40/.03 tier thresholds are preserved reporting policies, not statistically proven optima. At p=.70,d=1.5, point EV=.05 but a plausible .65 scenario gives −.025: forecast-only. A priced alternative cannot confer BET status on an unpriced primary.

Reviewer: challenge both stages/origins/news, recompute or withdraw; contrary mechanism, threshold and action per pick. Examples: unconfirmed NHL goalie → starter scenarios/no saves prop; cameo risk → explicit participation/workload or suppress prop; MLB scratch → listed-pitcher rule and rebuilt bullpen exposure; copied wire stories → one origin; post-cutoff reinstatement → exclude from replay. Recheck originals, not summaries. Same-model critique is a useful check, not independent evidence. Runtime text cannot itself prove compliance: validate timestamps, calculation receipts, legal state support, ID/reference bijections and every localized cell outside the model. [b09-review; b12-contract/science]

Check complete event coverage, exact terms/requestReview, ID/reference bijections, bounds, exclusive sums, intervals, EV, actual agent receipts and dated sources. Parser acceptance is not scientific validation. Generate Markdown from sealed English values; verify every translated term/risk/rank/price/gap, full/compact tables and Summary/Parlay. No numeric placeholders or invented failed attempts.

## Evidence-ranked improvements and prospective validation

| Priority | Proposed improvement; evidence and falsifiable test |
|---|---|
| 1 | Identity/as-of archives and trusted receipts. Audits reproduced timing, league and hindsight failures. Measure leakage/identity violations and paired loss after fixing them. |
| 2 | Legal joint distributions, exposure and exact settlement/quote checks. Arithmetic counterexamples establish errors. Require zero contradictory grading/EV and measure coverage retained. |
| 3 | Timely XI/goalie/QB/rotation/pitcher and replacement scenarios. Strong sport mechanisms, no universal uplift proved. Compare injury/news ablation at identical cutoff. |
| 4 | Shrinkage, opponent adjustment and chronological calibration. Established modelling principles; local benefit unknown. Compare frozen simple baseline vs specialist and calibrated variants. |
| 5 | Adversarial source/failure review. Useful process hypothesis, not a proven independent model. Blindly adjudicate detected reversals and false alarms; compare paired loss. |
| 6 | Bounded market search and separate probability/value ranks. Reduces selection bias and misleading displays. Measure prespecified-target coverage, proper scores and net hypothetical return separately. |
| 7 | Complex ensembles/context interactions. Promote only after reproducible incremental holdout gain; correlated model outputs are not independent votes. Cost/complexity comes last. |

Use [proper scoring rules](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf), not win-rate marketing. This supports truthful distribution assessment; it does not establish that P3 improves IMD. [b04-comparison; b13-evaluation; b14-release]

1. Freeze current arm C and P3 arm P bodies/model/tool versions, event IDs, language, budget, retrieval policy and decoded manifest. The recovered older NHL specialist file is not a completed current baseline. Capture C prospectively if a trustworthy paired archive is unavailable. No trial is executed or waited for in this assignment.
2. Preregister eligible leagues/markets, sampling dates, exact index target/book/period/rules/state IDs, price-age policy and target-selection tie rule **before** output or prices determine the cohort. Use the same events and cutoff. Separate requested, common-index, primary, alternative and value ledgers; changed primary markets cannot define a fair paired accuracy comparison.
3. Historical replay requires contemporaneously available published/revised/observed/captured evidence and feature/model vintages. Seal bytes/hashes. Exclude backfills, final season ranks, future injury reports, later lineups, closing prices and same-match xG. Group rounds/maps/players from one event together. If model pretraining contamination cannot be controlled, prefer prospective shadow forecasts.
4. Prospective execution: both arms use the common sealed archive; review may happen after cutoff but cannot fetch later facts. Record trusted delivery before the same deadline. Count missing, malformed, late, size-refused and unsupported outputs. No retries for a better result. Capture outcome labels separately after settlement.
5. Keep denominators N0 sampled, N1 identity/time-valid, N2 common-target eligible, N3 quoted; report both/C-only/P-only/neither, exclusions and unpriced coverage. Do not silently drop difficult events or refunds. Size refusal is an availability failure, not a forecasting success. Report conditional paired loss **and** worst-case missing-loss bounds.
6. Score a complete legal state partition: half-sum multiclass Brier `0.5*Σ(p−y)^2` (binary equivalent `(p−y)^2`), log loss, top-state accuracy with fixed tie policy, calibration/reliability bins with uncertainty, and rank/distribution scores where appropriate. Separate full-win binary Brier from refund/split state Brier. Validate finite dense vectors, unique state IDs, simplex and one-hot outcomes. .70/.30 against win gives Brier .09; [.40,.40] is invalid, not a scored forecast. An observed zero-mass state has infinite log loss; do not conceal it.
7. Report by sport, exact market family and preregistered decimal-odds bands, including an unpriced band. Show n, event/time clusters, coverage and intervals; sparse cells remain descriptive. Hypothetical flat-unit ROI = total settled net / committed test stakes, with refunds and half-results retained; also show return per eligible event and turnover. Fees/slippage use stated assumptions. Closing-line comparison is diagnostic only. No wagers or staking recommendation.
8. Paired loss uses the same event/state (`loss_C−loss_P`). Use event/slate/time-block uncertainty, selected before labels, and sensitivity to block length; do not treat 100 props on one match as 100 independent observations. Preregister one primary endpoint, material improvement/coverage tolerances, fixed horizon and precision/power plan based on a separate pilot; adjust multiple claims. The inherited scorer's null simulations were miscalibrated, so its intervals/promotion gates are not reused as certification. Independently validate scorer and null coverage first. Promotion requires integrity, adequate coverage/precision, proper-score improvement and calibration/nondegradation gates **all** to pass. Freeze changes until a new holdout; no automatic learning.

## Offline capacity and regression checks

Save the next block as `repro.cjs` alongside `p3.cjs`; run `node repro.cjs` with Node 24, offline. Fixture URLs/IDs and probabilities are test data, not verified offers or live predictions. Customer keys were generated through the pinned client's canonical `x0`; compact decoded customer rows separately passed its `Qte`/`Vae` for 182 cases. That adapter test does not claim unmodified `lS` or server acceptance.

| Fixture | Metadata | Count × locale checks | Largest serialized characters |
|---|---|---:|---:|
| 14-row NBA/NHL/soccer snapshot | Q280, H100, attempt 2 | 182 pass | 6,671 |
| Short exact customer slate | Q280, H100, attempt 2 | 182 pass | 6,554 |
| Customer slate with 14 distinct source URLs | none | 182 pass | 6,524 |
| 7 scheduled +7 customer | Q280, H100, attempt 2 | 182 pass | 6,989 |

All rows retain three stages, language, fee, identities and terms. Bytes equal code points for these ASCII fixtures. No silent question/history/event trimming. Other observed checks: 14 distinct category cues fit without optional metadata in all 13 locales; one ski-jumping top-three request contains the entire selected protocol. A live 90-minute case passes, 60-minute equality fails as `Dl` requires strictly more lead. Larger telemetry lead still controls. Trial mode can review sealed evidence after its cutoff.

Boundaries 6,999/7,000 characters, 3,000/3,001 stage UTF-16, 16,384/16,385 bytes, malformed deltas, counts 0/15 and missing `now` are checked. Synthetic long-label 14-row stress is rejected with no body. Arbitrary UI-maximum fields cannot fit: competition/event/source at 100+180+500 units ×14 already exceed 6,999 before instructions. Fourteen short events are supported; unbounded text is not. Diverse sports plus all optional metadata may still overflow. Show the measured limit and reject before purchase; never split jobs or remove terms. These are local assertions, not independently certified execution or language-quality tests.

```javascript
const P=require('./p3.cjs'),A=require('node:assert/strict');
const now=Date.parse('2027-01-01T00:00Z'),start='2027-02-01T00:00:00.000Z';
const keys=[["r-0d38eca01def544f6fcc54abcd9decb4809b74987b2f465d612c71a966108315","r-c0dee1eec16b122c47693276dc11bc44714b750174d0a0c26c7a334347b07340","r-06ec5f690aea545d0288fc4a86a390c14e0ceb293ddb67455250c173110a5c10","r-30f7e265ead100312c25e2ff7b08d4f93bb0ca21f94beb6e290bf6318d5764d4","r-c4aa1776491717b363eaa3ccc8ab966d53df65b2584908315e444985df598a92","r-8965a95b4c3a2fdd9bdb469a6a06ae5dd867315aae1fac2dccdb242626841bbc","r-9a87c8ed1df76ca6545cf63188aac4b36963060cd0b5110612daf0410c9e008c","r-5bbd321cd1f18c7d86e28831d59c1661bc73fde44052e685359d3263aa4a2994","r-1c050b48ffca1a670c7ecd4faeaff55dfd8a5d550fb23406a3a5d2760b5602d9","r-4e4da80550f7a23815903dd9da738e83a584945c8ba760b85340efb036e8cb61","r-8950b72f106a795f6f3f7360289b353037845071b268bb434e21f8c55564f8c3","r-37fd6362d98bc8ea685662b3687ba867638974e13204535f8e5b1c8096a66f9e","r-760a6f3122825199add68b98f6263097703654097013c3976b7b0d81943c83a1","r-9412fd586ac7db6446494d6fb4ec9063cc4d95fa31130d02cf9910d95b4ae082"],["r-6611fee4a1ee54abc45c7f94629ceceab9308278172f46039124e206da1083a3","r-c0dee1eec16b122c47693276dc11bc44714b750174d0a0c26c7a334347b07340","r-b36e747aa2e954fd294bc66101a190c2b87a94d3f2d8671f7f37ba800e0b5c26","r-378898bad3d0007366a8d194ba0bd439cbc5dda5eb4bebfc11301e6c3a566440","r-57cce4a4c81317a97178664117ad96e5ee8cc9abee4808559742468585598a4b","r-6699fd466e3d2fc9a4f505854303ae353c3ae5b29f1fac89600857e506801b6c","r-705ca598f7f26c4e2520acc35dafc411d52bfcbcecb411f23cdca7a7679e0092","r-96db8854faf48c750a0fbcc72598167d5123129bbb52e603aa3cfcd8e2482940","r-6395a02999c91ac6d6de01ea27aaf55f8c5cacffacb53475bc75abf1ae5d0216","r-a342560067f6a290e4fa6363757a8ebb17e065aee6a86008913a635859e0cb81","r-5b8547404c7399e84beadeacad61129c3e034398aa0a47978e3c52456c69c2ce","r-e557ac3a18c6804008e36e1c132fa3968a2bcc57c18c778e91959ddbb6732d7e","r-582590698ed66e026c62e6b1dce3760aeece1a165f9ff67c0e03e0281ecc80ef","r-53a7ac08b1d3b782937bd7d550a72ce4f9985fa11a55bf63166e4bb82fdb99fa"]];
const snap=`B|401910235|San Antonio Spurs at Washington Wizards|2027-01-01T22:00:00.000Z
B|401910241|Cleveland Cavaliers at Charlotte Hornets|2027-01-02T18:00:00.000Z
B|401910243|Minnesota Timberwolves at Indiana Pacers|2027-01-03T00:00:00.000Z
B|401910248|Brooklyn Nets at Golden State Warriors|2027-01-03T01:30:00.000Z
B|401910250|Boston Celtics at Portland Trail Blazers|2027-01-03T03:00:00.000Z
H|401893042|Florida Panthers at Nashville Predators|2027-01-01T19:00:00.000Z
H|401893045|Philadelphia Flyers at San Jose Sharks|2027-01-01T21:00:00.000Z
H|401893048|Montreal Canadiens at Florida Panthers|2027-01-02T18:00:00.000Z
H|401893050|Ottawa Senators at Washington Capitals|2027-01-03T00:00:00.000Z
H|401893051|Nashville Predators at Carolina Hurricanes|2027-01-03T00:00:00.000Z
H|401893052|Boston Bruins at Columbus Blue Jackets|2027-01-03T00:00:00.000Z
H|401893055|Toronto Maple Leafs at San Jose Sharks|2027-01-03T00:00:00.000Z
H|401893059|Colorado Avalanche at Vegas Golden Knights|2027-01-03T03:00:00.000Z
F|401878728|Manchester United at Brighton & Hove Albion|2027-01-02T12:30:00.000Z`.split('\n').map(l=>{const [g,key,label,start]=l.split('|'),[path,competition,cat,variant]=({B:['basketball/nba','NBA','basketball','NBA'],H:['hockey/nhl','NHL','nhl','regular'],F:['soccer/eng.1','Premier League','football','association']})[g];return {path,key,label,start,competition,cat,variant}});
function customers(unique=false){return keys[+unique].map((key,i)=>({path:'research/football',key,competition:'Test',label:'Test '+i,start,cat:'football',variant:'association',research:{categoryId:'football',categoryName:'Football',categoryKind:'sport',sourceUrl:'https://example.org/'+(unique?i:1),market:'Total',period:'90 min',selection:'Over',line:2.25,unit:'goals',settlement:'regulation'}})).sort((a,b)=>a.key.localeCompare(b.key));}
const opts={now,question:'Q'.repeat(280),history:'H'.repeat(100),attempt:2};
for(const [name,e,o]of [['scheduled',snap,opts],['customer',customers(),opts],['unique-source',customers(true),{now}],['mixed',snap.slice(0,7).concat(customers().slice(0,7)),opts]]){let max=0;for(const locale of Object.keys(P.lang))for(let n=1;n<=14;n++){const a=e.slice(0,n),r=P.probe(a,{...o,locale});A(r.ok,`${name}/${locale}/${n}: ${r.size.cp}`);A.deepEqual(P.decode(P.encode(a)),a);A.equal(JSON.parse(r.body).steps.length,3);A.equal(r.imd,n<=4?'1':n<=9?'1.5':'2');A.equal([...JSON.parse(P.expanded(r.body)).objective.matchAll(/^\d+\. \[/gm)].length,n);max=Math.max(max,r.size.cp)}console.log(name,182,max)}
A(P.probe([snap[0]],{now:Date.parse('2027-01-01T20:30Z')}).ok);
A.throws(()=>P.probe([snap[0]],{now:Date.parse('2027-01-01T21:00Z')}));
A.throws(()=>P.probe([],{now}));A.throws(()=>P.probe([...snap,snap[0]],{now}));A.throws(()=>P.probe([snap[0]],{}));
const z=P.settlement(2,{win:.4,push:.3,loss:.3});A(Math.abs(z.ev-.1)<1e-12);A.equal(z.fullWinThreshold,.35);A.equal(z.reciprocal,.5);
const rs=[.55,.75].map((p,i)=>({event:{id:'basketball:espn:'+(i+1)},primary:{marketId:'m',outcomeId:'o'},markets:[{id:'m',outcomes:[{id:'o',p}]}]}));A.deepEqual(P.rankIds(rs),['basketball:espn:2','basketball:espn:1']);
const m=P.measure;A(m('A'.repeat(3661),Array(3).fill('B'.repeat(1000))).ok);A(!m('A'.repeat(3662),Array(3).fill('B'.repeat(1000))).ok);
A(m('',['😀'.repeat(1500),'','']).ok);A(!m('',['😀'.repeat(1500)+'a','','']).ok);
const br='界'.repeat(4693)+'A'.repeat(1967);A.equal(m(br,['','','']).size.bytes,16384);A(m(br,['','','']).ok);A(!m(br+'A',['','','']).ok);
let lo=0,hi=10000;while(lo+1<hi){const mid=(lo+hi)>>1;if(P.probe(customers(),{now,history:'H'.repeat(mid)}).ok)lo=mid;else hi=mid}A.equal(P.probe(customers(),{now,history:'H'.repeat(lo)}).size.cp,6999);A(!P.probe(customers(),{now,history:'H'.repeat(hi)}).body);console.log('history boundary',lo);
const huge=customers(true).map(e=>({...e,label:'界'.repeat(180)+e.label}));A(!P.probe(huge,{now}).body);
A.throws(()=>P.undeltas([[1,2],[4,3]],2));
console.log('offline checks passed');
```

## Closeout

No measured forecast improvement or guarantee is claimed. Release still requires live decoder/admission integration, real stage execution, multilingual rendering and prospective evaluation. The supplied b14 release FAIL is not converted into a production certification by these local tests.

The closeout decision is one JSON object; no new batches or actions:

```json
{"finish":true,"spawn":[],"notes":"Research delivered. No trunk. Empirical performance and live integration remain untested."}
```
