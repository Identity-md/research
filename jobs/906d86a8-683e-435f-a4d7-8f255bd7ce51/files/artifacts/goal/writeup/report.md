# D.S.I: where hackathons and coding contests are announced

Report day 2026-12-05. Reference instant T = 2026-12-05T00:00:00Z for the 30-day window W = [2026-11-05, 2026-12-05); the open snapshot was taken at 2026-12-05T01:34:07Z. The goal ran 50 research items in 16 batches (18 on the named sources, 26 on hosts outside the list, 6 on the final measurement); it built no code, so there is no repository or commit to name. Every figure below is computed from the results handed to the write-up; a statement marked *(inference)* is a judgment, not an observation. Bare domains are https URLs.

**About this revision.** The earlier revision's data was not on the machine that wrote this one, so the edition table, benchmark and portfolios were rebuilt from the 30 handed results and from pages re-read on 2026-12-05 shortly before 04:28:05Z (the clock right after; the fetch tool logs no per-request time). Figures use the census union of 201 editions and are not comparable with earlier revisions' figures on a larger hand-joined universe.

## 1. Result in brief

- **Sources.** 87 sources (section 2): the 18 named ones (†) and 69 others, 32 of them listers met outside the frozen registry (°).
- **A daily portfolio the team can run.** Routes are classed by what their terms and the live checks allow (section 3). The 13 sources with a published feed, API or open licence and no restricting clause reach at most 150/201 (74.6%): 90 % is **not** reachable on cleared feeds alone. Adding the 35 sources whose pages answered and for which no restricting clause was found, **10 sources reach 181/201 (90.0%)** and all 48 reach 199/201 (99.0%). No terms-restricted, blocked or key-only source (Devpost, DoraHacks, Kaggle, Luma, Code4rena, CTFtime, Unstop) is in either.
- **30-day coverage.** Of 89 editions with a dated announcement in W and two independent aggregator listings, the frozen registry lists 87/89 (97.8%); without the rows dated only by a registry feed's own timestamp, 30/32 (93.8%); on issuer-dated rows only, 10/12 (83.3%), or 10/14 if two Innovate UK competitions found by the reviewer are counted as misses (section 4). Missed hosts: Pi Network, DCL Regenesis Labs / Decentraland, and Innovate UK in the sensitivity line.
- **Smallest set, historical.** Over all 87 sources 10 cover 181 of 201 (the 90 % target); over the frozen registry 11 (section 5).
- **Open snapshot.** 138 editions open with a restated window, 3 gated, 19 upcoming, 20 not rechecked, 1 closed; three rows added in this revision (section 6).
- **New hosts.** 151 organizer labels in section 6 and 65 more in section 7, each with a proof URL.

## 2. Source table

One row per source. † named in the brief; ° outside the registry frozen on 2026-12-05 before the benchmark was read. **U** = editions of the 201 in section 6 the source lists (a lower bound: only census edges). Field codes: T title, H host, K kind, S start, D submission deadline, J judging, P prize, M mode or location, E eligibility, G chain or ecosystem, AI rules on AI tools. Judging dates, age, KYC and AI-tool rules are rarely listing fields (Daily Warden and HackenProof detail pages show KYC); they sit on each contest's rules page. n.m. = not measured, n.l. = terms not located, n.p. = not profiled: missing measurements, not zeros. Date checked = date of the live check.

Class (first letter of the terms cell): **A** published feed, API, iCal or open licence that answered 200, and no restricting clause in the dossier or in this revision's reads; **B** HTML, embedded JSON or an undocumented JSON route that answered 200, no restricting clause found, terms unread or silent: read its terms or get a written yes before production *(inference: silence is not permission)*; **X** terms restrict automated access or reuse (quoted); **K** blocked, key-only, stale or no listing route; **S** a lister seen on single listings with no recurring route profiled.

|#|Source|Kind · hosts|Machine route|Live check (UTC; 2026-12-05 unless dated)|Fields|Class and terms|Per year · open at T|U|
|-|-|-|-|-|-|-|-|-|
|1|Hackathon Tracker|multi-host calendar; reads Devfolio, Devpost, ETHGlobal, Hack Club, MLH, Unstop|RSS /feeds/new.xml (60 newest) + iCal /calendar.ics|01:06:03Z GET hackathontracker.com/feeds/new.xml →200 xml 18,899 B; /calendar.ics →200 280,159 B 196 VEVENT|T link D(day only, no zone) newly-listed date|A feeds published; “We only read pages that are public and that the site's robots rules allow” hackathontracker.com/sources/ (read 12-05); own Terms of Use page not read|yr n.m.; 401 open or upcoming (site, 12-05), 188 future deadlines in iCal|53|
|2|Devpost†|platform; ≥7 hosts|JSON devpost.com/api/hackathons (undocumented, no auth); pages 403|01:06:12Z GET api →200 json 9,491 B; 12-04 22:46:36Z GET /hackathons?status=open →403|T H themes P D(no zone) open_state; rules: E team AI|X “access, ‘scrape,’ ‘crawl’ or ‘spider’ the Site” info.devpost.com/legal/terms-of-service-1|yr n.m.; 28 AI-themed open (API 01:07:59Z)|41|
|3|AI Hackathon|AI hackathon index (aihackathon.app)|RSS /feed.xml + /hackathons.json|01:06:52Z GET aihackathon.app →200; feed 37 items|T platform sources[] D hand_checked|A RSS linked in footer; no terms page linked (home read 12-05)|yr n.m.; 37 open|37|
|4|AI Bounty Radar|AI contest index|JSON API + RSS|01:06:05Z GET aibountyradar.com/api/open.json →200 47 open; /rss.xml →200|T H K url platform D(ISO) last_verified|A API and RSS published; terms n.l.|yr n.m.; 47 open|35|
|5|Hackathon Radar|multi-host calendar|embedded JSON + JSON-LD|01:06:06Z GET hackathonradar.com →200 478,176 B|T H M dates P categories|B terms n.l.|640/yr claimed on page; 19 current web3 cards|31|
|6|Unstop°|platform, India; holdout|per-id public API unstop.com/api/public/competition/<id>; no listing route established|snapshot 01:26Z GET per-id API →200 (34 rows)|T H regn close(+05:30) P team|K listing blocked at intake; terms unread|n.m.|31|
|7|BuildJams|AI hackathon index; 11 upstreams incl. Devpost, Luma|JSON API /api/jams.json, RSS /feed.xml, iCal /calendar.ics|01:06:52Z GET jams.shippedby.app →200; feed 200 105 items; ics 200|T D(GMT) slug|A “A free JSON list of the events currently on BuildJams. No API key. The list is cached for 10 minutes.” jams.shippedby.app/api/|yr n.m.; 106 open|27|
|8|AgentDeadlines|agent-challenge index|embedded JSON; no RSS (/feed.xml 404)|01:06:06Z GET agentdeadlines.com →200 166 rows|T H platform D+zone url|B terms n.l.|166 rows (137 past); 29 upcoming|25|
|9|Techsnap|multi-host calendar, India-weighted|JSON feed|01:06:03Z GET techsnap.in/hackathons/feed.json →200 510,391 B count 367|T H S/end D M P E|A “CC BY 4.0: free to use with a link to techsnap.in/hackathons”|yr n.m.; 165 open of 367|24|
|10|HackList|multi-host calendar|HTML + embedded JSON|01:06:22Z GET hacklist.io →200 235 rows|T H category P D M|B no API, feed or terms statement on home (read 12-05)|yr n.m.; 94 active|22|
|11|DevSafar|multi-host mirror (Unstop, DoraHacks)|RSS /feed.xml (60 items)|01:06:05Z GET devsafar.app/feed.xml →200 31,556 B|T host D|B reuse is permission-dependent per its dossier|n.m.|21|
|12|Kaggle†|ML platform; 9 host labels|API with account token only|01:06:13Z GET kaggle.com/api/v1/competitions/list →401|via listers: T H D(UTC) P|X terms restrict crawling/scraping kaggle.com/terms; key needed|≥18/yr (sample floor); 9 open (inference)|15|
|13|ML Contests (mlcontests.com)°|ML contest index; holdout|embedded JSON|01:08:21Z GET mlcontests.com →200 417 rows|T url launched D platform sponsor|B terms n.l.|417 rows; 15 open|15|
|14|advance.to|opportunity index|RSS /feed.xml (60 items) + per-row .ics|01:06:52Z GET advance.to/find/competitions-worldwide →200; feed 200|T D added date|A feed published; terms n.l.|n.m.|11|
|15|Yat’s List°|event index; holdout|HTML|01:09:02Z GET yatslist.com/hackathons/ →200|n.p.|B terms n.l.|yr n.m.; 273 registering|11|
|16|Zindi°|ML platform; holdout|JSON api.zindi.africa/v1/competitions (undocumented)|01:06:14Z GET →200 total 528|T S/end(UTC) P|B terms n.l.|528 all-time; 9 open|10|
|17|Hack123|multi-host calendar|HTML + sitemap|01:06:22Z GET hack123.henryht.sh →200|T D(day) M P E tags|B terms n.l.|807 total; 183 registration open|10|
|18|RFPSear.ch|grants/RFP registry (Karma)|JSON REST, anonymous|01:06:22Z GET api.rfpsear.ch/v1/opportunities →200 192 listings|T H fundingType opensAt D G status|A “Sign-in and selected write and authenticated routes are rate-limited; public reading is not.” rfpsear.ch/terms|yr n.m.; 192 listings, all statuses|10|
|19|DevGrants Daily°|curated grants + hackathons; holdout|RSS devgrantsdaily.com/feed.xml; item pages /items/YYYY-MM-DD-slug/|01:10:14Z GET /feed.xml →200; /about/ and /archive/ read 12-05 (this revision)|T type funder amount D E official link: “Each entry is checked against the organizer's official page before it goes up.”|A RSS published; about page states nothing on reuse or automated access|archive: 419 closed items Sep 2026–Feb 2027 (Oct 166, Nov 178); open count n.m. (26 web3 grants page)|9|
|20|Condor Nest|LatAm calendar|HTML + embedded JSON|01:06:22Z GET condor-nest.lat →200 26 rows|T H K S/end D P/currency M E|B terms n.l.|yr n.m.; 21 open calls|9|
|21|MLH†|league roster; ≥24 hosts|HTML embedded JSON, sitemap, per-event iCal|01:06:12Z GET mlh.io/seasons/2027/events →200 249,994 B|T S end M region status link|B “Use the Service or Site commercially;” prohibited, automation clause unresolved mlh.io/terms|269 roster starts/season, ≥17 verified contests; 0 confirmed open|8|
|22|Hackoo|multi-host index|sitemap only|01:06:10Z GET hackooai.com/en/events →200 listing under maintenance|n.p.|K terms n.l.|n.m.|8|
|23|DoraHacks†|platform|HTML behind WAF; no API/RSS/iCal verified|12-04 23:18:26Z GET dorahacks.io/hackathon →405; 01:06:23Z →405|T dates M P status (indexed)|X “systematic retrieval of data or other content from the Website” dorahacks.io/terms|yr n.m.; ≥7 open candidates|8|
|24|Luma†|event platform; 46 organizer labels|HTML; per-calendar iCal api.lu.ma/ics/get; official API needs x-luma-api-key (200/min), own calendar only|12-04 23:12:21Z GET api.lu.ma/calendar/get-items →200 10 entries; global search 401; 01:06:23Z GET /discover →200|T H S(zone) M description; D in detail|X only “bona fide uses of the Service through our publicly supported interfaces” luma.com/terms (scope of undocumented JSON unresolved)|yr n.m.; ≥5 open in sampled calendars|8|
|26|Web3Voyager°|curated roundup and calendar|HTML/JSON-LD + embedded JSON|01:07:08Z GET web3voyager.com/blog/web3-hackathons-dec →200 Dec guide published Nov 25|n.p.|B terms n.l.|n.m.|7|
|27|HackOdds|multi-host mirror|HTML + embedded JSON|01:06:22Z GET hackodds-live.vercel.app/feeds →200 6 feeds; 166 board rows; 22|title, host, prize, mode, theme, close date,|B terms n.l.|n.m.|7|
|28|grants.watch|grants registry|HTML + public JSON /api/v2/opportunities|01:06:22Z GET grants.watch →200 914 programs, 362 funders; API 01:09:40Z →200|H T round selection open/close E geography|A “reuse it, with credit to grants.watch and a link.” grants.watch/data|yr n.m.; 98 crypto opportunities in API|7|
|29|HackRadar°|multi-host mirror|HTML|01:06:23Z GET hackradar.win/platforms/dorahacks →200 6 DoraHacks rows with cash|title, prize, event dates|B terms n.l.|n.m.|6|
|30|Dapping°|curated calendar; holdout|RSS dapp.ing/feed/all.xml|01:10:14Z GET feed →200; /hackathons 01:09:41Z →200 5 pages|n.p.|A feed published; terms n.l.|n.m.|6|
|31|Daily Warden|audit-contest index|embedded Next JSON|01:06:05Z GET dailywarden.com →200|T platform url S end|B terms n.l.|yr n.m.; 6 active or upcoming|6|
|32|CompeteHub|multi-host index|JSON embedded|01:06:11Z GET competehub.dev/en/competitions →200 embedded JSON with|n.p.|B terms n.l.|n.m.|5|
|33|ETHGlobal†|organizer; 1 host|HTML + sitemap, blocked; relay: ethereal.news/calendar.ics|01:06:23Z GET ethglobal.com/events →403; 00:21:59Z GET ethereal.news/calendar.ics →200|T S P J admission (pages)|K blocked; terms unread ethglobal.com/terms|18 archive editions; 4 editions for 2027 announced 11-07|5|
|34|ScopeBots°|curated calendar and roundup|HTML and JSON-LD|01:06:23Z GET scopebots.ai/hackathons/ →200 November guide and calendar|n.p.|K terms n.l.|n.m.|5|
|35|airdropSEA|multi-host calendar|HTML + embedded JSON|01:06:22Z GET deployr.airdropsea.com/hackathons →200 3 closing-soon competitions|title, host, kind, deadline/countdown, prize|B terms n.l.|n.m.|4|
|36|web3grant|grants calendar|RSS /feed.xml + iCal /deadlines/calendar.ics|01:06:22Z GET web3grant.com/deadlines →200; ics 01:07:08Z →200|T H amount/currency D E G|A feeds published; terms n.l.|yr n.m.; 5 calendar deadlines|4|
|37|Ethereal news°|Ethereum calendar; holdout|iCal ethereal.news/calendar.ics|00:21:59Z GET →200 81 VEVENT, 42 hackathon-tagged|T S link|A iCal published; terms n.l.|42 hackathon-tagged events in file|4|
|38|DevHunt|multi-host index|JSON-LD embedded|01:06:06Z GET devhunt.org/hackathons →200 Next.js page with JSON-LD|n.p.|B terms n.l.|n.m.|3|
|41|Devfolio†|platform; 128 host labels|undocumented POST api.devfolio.co/api/search/hackathons; per-edition iCal|12-04 23:12:08Z POST type=past →200 69,959 B total 1,782; 01:06:23Z GET /hackathons →200|T type S/end UTC+zone M team cap themes P|B no automation clause located devfolio.co/terms-of-use|281 annual candidates; 22 application-open, 0 confirmed open for submissions|2|
|42|HackathonFinder|multi-host index|JSON-LD embedded|01:06:07Z GET hackathonfinder.in →200 HTML cards with badges|n.p.|B terms n.l.|n.m.|2|
|43|Create With|multi-host index|sitemap only|01:06:09Z GET createwith.com/directory/events →200 events directory "updated|n.p.|B terms n.l.|n.m.|2|
|44|lablab.ai†|platform (now Starfield Labs)|HTML + sitemap; no REST/feed|00:32:34Z GET lablab.ai →301 starfieldlabs.ai; 01:06:13Z GET /ai-hackathons →200|T dates P|X “use automated means beyond the MCP server and the access you granted to an agent”|29 editions listed; 1 live, 1 upcoming|2|
|45|HackQuest|platform|HTML + embedded Next.js JSON|01:06:23Z GET hackquest.io/hackathons →200|T H P/currency M schedule(UTC) G|X “Engaging in automated scraping, data mining, or sybil account creation…” hackquest.io/terms-of-service (scope unresolved)|n.m.|2|
|46|Solana Compass|ecosystem news archive|HTML|01:06:23Z GET solanacompass.com/news →200 39 news pages; Perps and Long|headline, article date, host and schedule in|B terms n.l.|n.m.|2|
|48|BBRadar|multi-host index|none answered|01:06:05Z GET bbradar.io/contests →200 2 live contest/challenge rows|n.p.|B terms n.l.|n.m.|2|
|49|Bugku|multi-host index|none answered|01:06:05Z GET ctf.bugku.com/game/index.html →200 CTF event center returned|n.p.|B terms n.l.|n.m.|2|
|50|CTFdojo|multi-host index|none answered|01:06:05Z GET ctfdojo.com/events/ →200 upcoming/running CTF calendar|n.p.|B terms n.l.|n.m.|2|
|51|HACKTUALITES|multi-host index|WordPress JSON route advertised; pag|01:06:05Z GET hacktualites.com/evenements-ctf →200 current world CTF calendar|n.p.|B terms n.l.|n.m.|2|
|52|Hackathons Around the World|multi-host index|none found|01:06:06Z GET hackathons.fun →200 HTML with inline JS|n.p.|B terms n.l.|n.m.|1|
|53|London Hackathons|multi-host index|JSON-LD embedded|01:06:07Z GET londonhackathons.com →200 page states 47 upcoming|n.p.|B terms n.l.|n.m.|1|
|57|Encode Club†|organizer|undocumented PostgREST with the client anon key|00:37:00Z GET archive.encode.club/programmes →200; 01:06:23Z GET encode.club/hackathons →404|T type S/end checkpoints(UTC) zone M|B automation clause not located; archive robots excludes /api/|26 starts/yr; 2 open submission windows|1|
|59|Solana Foundation°|ecosystem contest platform|HTML|01:14:57Z GET hackathons.solana.com/hackathons →200 Perps live, 3 named future|title, host, dates, prizes, rules, format|B terms n.l.|n.m.|1|
|60|Superteam Earn|multi-host platform|HTML + embedded JSON|01:06:23Z GET earn.superteam.fun/ →200 Featured Long Tail; grants|title, host, deadline timestamp, prizes, eli|B terms n.l.|n.m.|1|
|61|Blockchain Lab|curated GitHub issue tracker|GitHub REST|01:06:22Z GET api.github.com/repos/Blockchains/hackathons/issues?state=all&per_page=100 →200|T link dates P M labels|A “Scraping does not refer to the collection of information through our API.” (GitHub acceptable use)|7 issues in Oct, 0 in W|1|
|62|Hack4Hack|multi-host and organizer|JSON and HTML shell|01:06:23Z GET hack4hack.com/web3-hackathons →200 SPA shell; 12 records in|title, host, registration, submission stages|B terms n.l.|n.m.|1|
|76|HackenProof†|security platform; 82 client labels|HTML/Nuxt SSR + sitemap, 10 per page|12-04 23:21:46Z GET hackenproof.com/audit-programs/ →200 total_items 105|T dates status P tags; detail: KYC, PoC, AI rules|X “You are not allowed to use the Content or any of its elements in any way not provided for in these Terms”|52 starts/yr; 1 active|1|
|77|Huntr|multi-host index|none found|01:06:14Z GET huntr.com/ →200 AI/ML bug-bounty platform|n.p.|K terms n.l.|n.m.|1|
|78|Sherlock†|audit platform; 1 coordinator|public classic JSON/archive/sitemap audits.sherlock.xyz/sitemap.xml; Engine behind sign-in|dossier check 12-05; public running filter showed 0|T protocol S D P; J where shown|B no automation clause located sherlock.xyz/terms-of-service|17/yr (10 classic); badge 1 active vs filter 0|1|
|79|Immunefi†|security platform; 43 hosts indexed|indexed archive/sitemaps; no contest API/feed verified|12-04 23:16:30Z GET radar.dimaverov.com/api/programs?platform=immunefi →200 (relay)|T status P; rules per project|X “Use any robot, spider, or other similar automatic device, process, or means to access the Website for any purpose” immunefi.com/terms-of-use/|≥8 starts/yr; 0 open, 1 scheduled|1|
|80|MOTFFA|multi-host index|none answered|01:06:05Z GET motffa.com/calendrier →200 current CTF calendar|n.p.|B terms n.l.|n.m.|1|
|81|ORBIT|multi-host index|none answered|01:06:05Z GET chyp.ai/events/ →200 current cyber-events calendar|n.p.|B terms n.l.|n.m.|1|
|82|Gitcoin†|campaign directory; 3 hosts|HTML; GitHub contents API; Discourse gov.gitcoin.co/latest.json|12-04 23:15:30Z GET api.github.com/repos/gitcoinco/gitcoin_co_30/contents/src/content/campaigns →200 7 files|T P(USD) dates(no zone) tags|X “data mining, robots, scraping, or similar data gathering or extraction methods” gitcoin.co/terms|1 competitive edition/yr; 0 open|0|
|83|Colosseum†|organizer; 1 host|SvelteKit embedded JSON + blog RSS|00:19:12Z GET colosseum.com/hackathon →200 139,825 B|season P tracks stage|B permission for routine collection unresolved|5/yr; Eternal rolling colosseum.com/eternal|0|
|84|Code4rena†|audit platform, closed; 14 sponsor labels|HTML + Next.js JSON code4rena.com/audits|12-04 22:46:13Z GET →200 354,989 B, 50 rows of 475|T sponsor type S end P; E, AI in rules|X §8(g) “access, search, scrape, crawl, or index the Services or any C4 Content by automated means”, except by written agreement or a designated public API; neither established (re-read 12-05) docs.code4rena.com/legal/terms-of-service|10 starts/yr; 0 open (closure notice code4rena.com, inference)|0|
|85|Cantina†|audit platform|HTML; scoped API needs manager-issued Bearer|00:19:56Z GET cantina.security →200; legacy intake 404|T company kind status|K “Cantina reserves all rights that are not expressly granted to you under these Terms.” cantina.security/terms-of-use|8/yr; 0 confirmed open|0|
|86|CodeHawks†|audit platform (Cyfrin); 32 labels|HTML/embedded JSON; relay: api.github.com/orgs/CodeHawks-Contests/repos|00:33:00Z GET codehawks.cyfrin.io →429; GitHub relay →200 39 repos|T H kind status P|K “Accounts registered by bots or any other automated methods are not permitted.” cyfrin.io/terms-and-conditions|≥6 judged starts/yr; 0 confirmed open|0|
|87|CTFtime†|CTF calendar; ≥4 hosts read|documented API ctftime.org/api/ + RSS|12-04 22:46:20Z GET api/v1/events →403; 01:06:05Z GET /event/list/ →403|T S end format M weight organizers; rules at host|K/X “This API is provided for data analysis and mobile applications only.” ctftime.org/api/|≥119 listings/yr (floor); ≥3 open (pilot, inference)|0|

Seen in the census with no route profiled (class S, #, edges): 25 Eventbrite [7]; 39 ContestHunt [3]; 40 Guardian [3]; 47 Shane the Gamer [2]; 54 AINave [1]; 55 ConferenceGrid [1]; 56 Deal Hunter [1]; 58 Richie [1]; 63 Internshala [1]; 64 TheYcotes [1]; 65 Brave New Coin [1]; 66 TodakTodak [1]; 67 LOGIT [1]; 68 Solana Stream [1]; 69 Cardano Forum [1]; 70 getfund [1]; 71 Rifio [1]; 72 CryptoGamesGG [1]; 73 Elite City [1]; 74 itch.io [1]; 75 entr.win [1]. Sources that answered at the census but list none of the 201: Hackathon Hub, CraftStadium, hack0, Cerebral Valley, AI First Summits (iCal), AI Strategy Library, Andrés Ospina, ODEI, HackerTrip, Blockchain Data Center, TAIKAI, Smart Contracts Hacking, pwnsy, ARGUS (all 200); HackCommons (200; terms bar “自動化された手段による大量のアクセス、収集、アカウント作成”, hackcommons.com/terms); Tatum API 403, CoinLaunch 403, ShipBastion API 402. Registry sources profiled earlier, not re-requested at the census: NextKnock, Meet-IT, Chosen Navi, Hackathon Atlas, CodEyes, Hacko, jamlist, community.chain.tokyo, Kenbria, Find Events, Onward Scout, Potenue, HackerEarth, Hack2skill, SOLANA·HUB, CryptoNewsZ. Lineage: CTFdojo, MOTFFA and ORBIT repeat CTFtime; HackRadar crawls DoraHacks; HackOdds mirrors Devpost, HackList, Devfolio and DoraHacks; DevSafar imports Unstop and DoraHacks.

## 3. Daily intake by route eligibility

This section counts only routes the team may poll. Classes are per route, from the terms cells: 13 A, 35 B, 10 X, 8 K, 21 S. Code4rena is X: section 8(g) of docs.code4rena.com/legal/terms-of-service forbids automated access “except as expressly permitted in a separate written agreement with C4” “or via public APIs that C4 designates for that purpose”, and the results establish neither for code4rena.com/audits.

| Portfolio | Sources | Best reachable | Smallest set for 181 of 201 |
|-|-|-|-|
| A only (cleared feeds) | 13 | 150/201 (74.6%) with 10 feeds | not reachable |
| A + B | 48 | 199/201 (99.0%) with 18 sources | **10 sources, 181/201** |
| every source, any terms (historical) | 87 | 201/201 | 10 sources, 181/201 |
| frozen registry (historical) | 55 | 193/201 | 11 sources, 181/201 |

- **A only.** Hackathon Tracker +53 = 53 → AI Hackathon +36 = 89 → AI Bounty Radar +22 = 111 → RFPSear.ch +10 = 121 → BuildJams +10 = 131 → Techsnap +7 = 138 → DevGrants Daily +6 = 144 → grants.watch +2 = 146 → advance.to +2 = 148 → Dapping +2 = 150. Ten feeds give the ceiling of 150; the 51 editions left sit only on class B, X, K or S listers. The largest additions from outside class A: HackList +12, AgentDeadlines +12, Luma +7, DevSafar +7, Yat’s List +6, Hackathon Radar +6, Daily Warden +6, ML Contests (mlcontests.com) +5.
- **A + B, the usable 90 % portfolio.** Hackathon Tracker (1), AI Hackathon (3), AI Bounty Radar (4), Hackathon Radar (5), BuildJams (7), AgentDeadlines (8), HackList (10), ML Contests (mlcontests.com) (13), RFPSear.ch (18), Daily Warden (31): 181/201. Exact search found no set of nine. Five are class A (Hackathon Tracker, AI Hackathon, AI Bounty Radar, BuildJams, RFPSear.ch) and can be polled today; five are class B (Hackathon Radar, AgentDeadlines, HackList, ML Contests (mlcontests.com), Daily Warden) and each needs its terms read or a written yes first. Outside this set: rows #2, #7, #8, #19, #58, #73, #79, #101, #104, #110, #134, #143, #144, #153, #162, #189, #191, #196, #198, #199 of section 6.
- **Ladder for A + B.** Hackathon Tracker +53 = 53 → AI Hackathon +36 = 89 → AI Bounty Radar +22 = 111 → HackList +21 = 132 → AgentDeadlines +13 = 145 → BuildJams +9 = 154 → RFPSear.ch +8 = 162 → Hackathon Radar +8 = 170 → Daily Warden +6 = 176 → ML Contests (mlcontests.com) +5 = 181 → Zindi +3 = 184 → Yat’s List +3 = 187 → DevSafar +3 = 190 → Condor Nest +3 = 193 → grants.watch +2 = 195 → HACKTUALITES +2 = 197 → DevGrants Daily +1 = 198 → BBRadar +1 = 199. Two editions stay out: Ultimate AI Game Hackathon (lablab.ai alone, class X) and GAME OVER 2026 (no profiled lister).
- **What a permission would add.** Over A + B, no X or K source adds more than one edition; the Devpost, DoraHacks, Kaggle, Luma and Unstop editions already arrive through relays. *(Inference)* a relay that reads a restricted platform carries that platform's risk: if Devpost or Unstop shut it out, its rows vanish.
- **Limits.** The incidence is one sighting per pair at the census hour, not the day each listing first appeared; the day-one question is measured only in section 4. The search is the coverage result's branch-and-bound rerun on these lists; sections 2 and 6 hold every input.

## 4. Coverage of the last 30 days

Rule used here *(inference on independence)*: an edition counts when (i) a dated announcement falls in W and (ii) at least two aggregators list it, not counting the platform that hosts it (Devpost, Unstop, DoraHacks, Kaggle, Luma, Zindi, HackQuest, Eventbrite, itch.io and the like) nor declared mirrors (HackRadar, HackOdds; CTFdojo, MOTFFA and ORBIT count once). The date basis is in the *announced* column of section 6: **I** issuer page, post or forum topic; **L** the earliest dated listing found (an aggregator's createdAt or article date: a latest-possible date); **C** only the pubDate of a registry feed (Hackathon Tracker, DevSafar, AI Hackathon, advance.to), which makes the catch circular. `*` marks benchmark rows, `!` a registry miss. 88 census rows qualify (44 general, 15 AI, 29 web3, 0 security: CTFtime answered 403 and the audit calendars carry no added-on dates), plus Halo (E1).

| Benchmark | Rows | Frozen registry | 18 named only | Class A feeds | A + B |
|-|-|-|-|-|-|
| all dated rows | 89 | 87/89 (97.8%) | 40/89 | 76/89 | 88/89 |
| without circular C rows | 32 | 30/32 (93.8%) | 15/32 | 20/32 | 31/32 |
| issuer-dated (I) | 12 | 10/12 (83.3%) | 6/12 | 11/12 | 11/12 |
| issuer-dated with E2 and E3 as misses | 14 | 10/14 (71.4%) | 6/14 | 11/14 | 11/14 |
| strict rule of the coverage item | 11 | 10/11 (90.9%) | 6/11 | n.m. | n.m. |

- **Missed by the registry.** Pi Next Hackathon 2026 (Pi Network, minepi.com/pi-next/; listed by Dapping and DevGrants Daily, both outside the registry and class A) and GAME OVER 2026: The Final Boss Fight (DCL Regenesis Labs / Decentraland, itch.io/jam/game-over-2026; listed by itch.io, CryptoGamesGG, Elite City and Shane the Gamer). Neither host has a profiled channel of its own.
- **Missed by the 18 named sources** on non-circular rows (17 of 32): #51 Base / Coinbase Technologies; #115 Federation / HackQuest; #171 Arbitrum Foundation / HackQues; #28 Binance Wallet / BNB Smart Cha; #68 CoinGecko API / Superteam; #73 Hack4Hack; #35 Busan Metropolitan City / Busa; #52 alwaystrue / Input Output Glob; #110 Pi Network; #18 Rocket Pool GMC; #84 Shutter DAO 0x36; #100 Decentraland Foundation / DCL ; #189 DCL Regenesis Labs / Decentral; #64 DAO Community / VIT Chennai; #48 WebnD / IIT Bhubaneswar; #10 Revat Crypto Fund; Halo (E1).
- **Rows the reviewer asked about.** Build with CMC: API Hackathon round 2 is row #32: dated 2026-11-19 by HackList's createdAt (L); TodakTodak records a check of CoinMarketCap's own page at 2026-11-18 05:35 KST (todaktodak.app/opportunities/cfe1f8fe-e84d-44a6-8dc9-879da804fac5, read 12-05); caught by HackList, Hackathon Radar and DevSafar. Halo (White Circle, whitecircle.com/halo/competition) was absent from the census and is added as E1: HackList lists it (hacklist.io/hackathon/28e350c2-456e-448e-80f2-d7e39e45a2c0) and Data Licensing News wrote it up on 2026-11-26 (datalicensingnews.com/news/white-circle-halo-post-training-competition-1-5-million-compute-credits/), both read 12-05; it is caught, and counted as L because the organizer's 24 November post named by the reviewer was not re-read here. E2 and E3 are Innovate UK competitions whose own pages give “Publication date: 26 November 2026” and “25 November 2026” (URLs in section 6, read 12-05). No aggregator listing of them was established here, so rule (ii) keeps them out; the sensitivity line counts them as misses. Arbitrum Open House São Paulo is row #171 (I, caught through HackQuest and RFPSear.ch). Agentware, named in the review, is in none of the handed results.
- **Reading the figure.** 57 of the 88 census rows are class C: they are in the benchmark because a registry feed dated them, so the first line flatters the registry; quote the second and third. The four ETHGlobal 2027 editions come from one announcement of 2026-11-07; counted once, the issuer line is 7/9 *(inference)*. The benchmark covers the dated archives that answered, not the internet: 71 of 201 editions carry no announcement date at all, and the general lane's dated feeds reach back only to 2026-12-02.

## 5. Smallest set covering 90 % of what was found

U is the 201 deduplicated editions of the four census lanes (section 6, rows 1 to 201); the target is 181. Historical minimum over every source: **10**, sources 1, 2, 3, 4, 5, 8, 10, 13, 18, 31. Over the frozen registry: **11**, sources 1, 2, 3, 4, 5, 8, 10, 11, 14, 18, 31, the set the coverage item reported (it is not unique). Both contain Devpost, whose terms forbid scraping, so neither is a set to run; section 3 gives the one that is.

## 6. Editions: the open snapshot at 2026-12-05T01:34:07Z, listers and announcement basis

Plain text, one edition per line, `|`-separated; *listers* are source numbers of section 2. *status*: A platform API says open; P deadline restated on the official page; D page gives the date only; T date from the page, time from the census; G aggregator only; M month only; R registration closed, open to registered teams; E entry closed, open to existing entrants; U upcoming; C census value carried (page blocked at recheck); X closed; - not open at the census. *deadline* is UTC where the source gave a zone, a bare date where it did not (Devpost's API gives dates without zone, so 29 census clock values were dropped to dates); suffix r = registration close used as the deadline (Unstop API, *inference*), p = provisional, g = first-round gate. Country, age and KYC were not extracted; AI-tool rules were found on four pages only.

- **#20 X Layer TapeOut Accelerate**: the organizer page says “The provisional submission deadline is December 7, 2026, at 23:59 UTC.” and shows “Oct 16 2026 – Dec 7, 2026, 23:59 UTC” with a submission form (web3.okx.com/xlayer/build-x-series, re-read 12-05).
- **#73 ChainShift 2026**: “Registration: 15 Nov 2026 – 16 Dec 2026”, closing “on 16 Dec 2026 (11:59 pm IST)” = 2026-12-16T18:29Z; the round-1 idea goes in with registration; shortlisted teams submit the build “by 26 Dec, 11:59 pm IST” = 2026-12-26T18:29Z (hack4hack.com/hackathons/chainshift-2026-web3-hackathon-dbx6, re-read 12-05).
- ETHGlobal Agentic Markets is C with 2026-12-10T23:59Z from the AI lane; its details page gave 6 December 12:00 EST = 2026-12-06T17:00Z, the stronger evidence *(inference)*; both returned 403 at recheck (ethglobal.com/events/agenticmarkets). Zindi's Caribbean Voices closed in 2025 (X).
- E1 to E3 are outside U (added in this revision; E1 is open to admitted entrants only, applications closed 30 November).

```
n|title|host|kind|listers|announced|status|deadline|url
1|AI BuildFest 2026|Frontend Arena|AH|3|11-05C|R|2026-11-25T10:14Zr|unstop.com/hackathons/ai-buildfest-2026-frontend-arena-1774417
2|Stellar Codember: Buildathon S|Programa de Emba|H|20,24|11-11L|C|2026-12-05T04:59Z|stellar.mintedinpe.com/codember
3|Alipay Agent Emergence Awards |Alipay|AG|3,8|-|C|2026-12-05T16:00Z|emerge.alipay.com/
4|Reactive Omni Buildathon|Reactive Network|H|11,23,25,17,10,27,29,5|11-04I|P|2026-12-05T20:00Z|blog.reactive.network/reactive-omni-buildathon-last-push-before-the-finish-line/
5|Artificiathon 2026|Monta Vista|AH|7,2|-|A|2026-12-05|artificiathon-2026.devpost.com/
6|Softcom '27 Hackathon|-|H|2,1|12-04C|A|2026-12-05|softcom-27-hackathon.devpost.com/
7|2026 Qiangwang Challenge on Cy|-|CTF|49,50,51,80,81|-|P|2026-12-06T04:00Z|nest.pmlabs.com.cn/en/events/qiangwang-9/registration
8|Pointer Overflow CTF - 2026|-|CTF|49,50,51|-|P|2026-12-06T14:00Z|pointeroverflowctf.com/
9|Adaption Dataset Challenge|Hackyard Technol|AH|3|11-08C|A|2026-12-06T18:29Zr|unstop.com/hackathons/adaption-dataset-challenge-hackyard-technologies-pvt-limited-1799281
10|Tauras by Revat: Crypto Tradin|Revat Crypto Fun|H|39,5,9,6|11-25L*|A|2026-12-06T18:29Zr|unstop.com/hackathons/tauras-by-revat-crypto-trading-hackathon-prove-your-edge-then-trade-it-live-revat-crypto-fund-1820715
11|The Dawn of Superintelligence |Kaya AI|AH|7,2,22,14|11-16C*|A|2026-12-06|kaya-ai-grand-challenge.devpost.com/
12|Onlend|Onlend|AU|31,78|-|C|2026-12-07T00:00Z|
13|Zhihu Hackathon S3: Greater Ba|Zhihu (知乎)|AH|3|-|C|2026-12-07T02:00Z|modelscope.cn/events/421/%E6%AF%94%E8%B5%9B%E4%BB%8B%E7%BB%8D
14|Hack Infra Futuro 2026|Velum Labs & Uni|AH|8|-|C|2026-12-07T02:59Z|hackinfrafuturo.cl/
15|Agents Open for Business|Loops House / Ce|H|20,10,5,24|11-26L*|P|2026-12-07T09:00Z|loops.house/agents-open-for-business
16|Threat Intelligence & Threat M|Apart Research, |AH|4,3,32,43,22|-|P|2026-12-07T11:59Z|apartresearch.com/sprints/threat-intelligence-threat-modelling-2026
17|Webverse 2026|-|H|5,1,6|12-02C*|A|2026-12-07T18:29Zr|unstop.com/hackathons/webverse-vishwakarma-institute-of-technology-pune-1837898
18|Rocket Pool GMC Grant Applicat|Rocket Pool GMC|GR|19,10,28,36|11-08I*|P|2026-12-07T23:59Z|dao.rocketpool.net/t/round-43-gmc-call-for-grant-applications-deadline-is-december-7/4154/1
19|Rocket Pool GMC Retrospective |Rocket Pool GMC|GR|28|11-08I|P|2026-12-07T23:59Z|dao.rocketpool.net/t/round-43-gmc-call-for-retrospective-applications-deadline-is-december-7/4157
20|X Layer TapeOut Accelerate|X Layer / TapeOu|H|20,19,17,10,35,28|10-20L|P|2026-12-07T23:59Zp|web3.okx.com/xlayer/build-x-series
21|Deck the Pixels: Holiday Sweat|Google x Adobe|AH|4,7,2,14|11-30C*|A|2026-12-07|deckthepixels.devpost.com/
22|Learn AR with SPECS|Devpost|AH|4,7,2|-|A|2026-12-07|learn-specs.devpost.com/
23|Zyrelyx Global AI Hackathon|Zyrelyx|AH|3,7,2|11-25C*|A|2026-12-07|zyrelyx-global-ai-hackathon.devpost.com/
24|National Research & Cloud Inno|-|H|1,52,6|12-02C*|A|2026-12-08T12:22Zr|unstop.com/hackathons/cloud-innovation-challenge-jawaharlal-nehru-technological-university-jntuh-hyderabad-1652247
25|Perps and Prediction Markets|Solana Foundatio|H|61,20,19,10,46,26|10-03L|P|2026-12-08T21:00Z|hackathons.solana.com/hackathons/perps-and-prediction-markets
26|Econet E-Novate Hackathon 2026|Econet Wireless |H|7,32,2,5,1|12-02C*|A|2026-12-08|econet-e-novate-hackathon-2026.devpost.com/
27|Agents for Impact Hackathon|Google Cloud|AG|8|-|T|2026-12-09T07:59Z|cloud.google.com/resources/agents-for-impact-2026
28|Agent ID Hackathon|Binance Wallet /|H|10,15|11-18L*|C|2026-12-09T08:00Z|binance.com/en/square/post/389517582957261
29|RAAC Core|RAAC|BB|31,40|-|C|2026-12-09T15:00Z|defender.guardianaudits.com/contests/01a1a379-b7c1-72d9-8075-5318b386f2e4
30|Dunesday|-|H|1,6|12-04C|A|2026-12-09T18:30Zr|unstop.com/hackathons/dunesday-igdtuw-delhi-1843390
31|Genisys - World's Largest Agen|Malaviya Nationa|H|11,1,9,6|12-02C*|A|2026-12-09T18:30Zr|unstop.com/hackathons/genisys-esummit27-malaviya-national-institute-of-technology-mnit-jaipur-1833609
32|Build with CMC: API Hackathon |CoinMarketCap|H|11,23,25,10,5,15,70|11-19L*|P|2026-12-09T23:59Z|dorahacks.io/hackathon/coinmarketcap-api-202611/detail
33|Concordium Trusted Agents Hack|Concordium & Enc|AG|8,30,57,17,10,5,9,15,35|11-02I|P|2026-12-09T23:59Z|concordium.com/article/concordium-trusted-agents-hackathon-encode-club
34|Build Your First AI App|Yasir Insights|AH|7,2|-|A|2026-12-09|build-your-first-ai-app.devpost.com/
35|Busan Blockchain Hackathon 202|Busan Metropolit|H|10,67,68|11-30L*|T|2026-12-09|solanabusan.com/
36|ML Empowerment Build Challenge|ML Empowerment F|H|7,2,1|12-03C*|A|2026-12-09|ml-build-challenge-4.devpost.com/
37|Gemini AI Hackathon 2026|Anna University |H|1,9,6|12-03C*|A|2026-12-10T03:49Zr|unstop.com/hackathons/gemini-ai-hackathon-2026-anna-university-au-chennai-1841214
38|ETHGlobal Agentic Markets|ETHGlobal|AG|8,19,33,17,10,18,26|11-23L*|C|2026-12-10T23:59Z|ethglobal.com/events/agenticmarkets
39|AI OpenBuild|AI OpenBuild|AH|3,7,2|11-13C*|A|2026-12-10|ai-openbuild.devpost.com/
40|Code of Law: The Legal Tech Ha|UCL Data Science|H|2,5,1,53|12-03C*|A|2026-12-10|ucl-legal-tech-hackathon.devpost.com/
41|IBM AI Builders Challenge NA|IBM SkillsBuild|AG|8|-|T|2026-12-11T04:59Z|aibuilderschallenge-na.bemyapp.com/
42|Microsoft Agent-a-Thon|Microsoft|AG|8|-|C|2026-12-11T07:59Z|microsoft.com/en-us/events/local-events/microsoft-agent-a-thon
43|Aevum Builder Challenge #1|QDay|H|11,23,10,29,5,15|11-19L*|P|2026-12-11T08:00Z|qday.io/builder-challenge
44|XRPL Hackathon at Blockchain K|Kyoto University|H|5,24,26|11-25L*|P|2026-12-11T14:59Z|luma.com/l55q8bdw
45|Agent Arena Competition: Evide|Delphi, Gensyn|AG|3,54,55,56,11,23,25,10,29,5,15|11-14I*|P|2026-12-11T17:00Z|dorahacks.io/hackathon/delphi-agent-competition2/detail
46|AWS MSP AI Hackathon|AWS|AH|4,8,7,2,14|-|A|2026-12-11|aws-agentic-msp.devpost.com/
47|Relate by Neo4j Hackathon|Neo4j|AH|8,7,2|-|A|2026-12-11|relate.devpost.com/
48|Code Relay 5.0|WebnD / IIT Bhub|H|39,5,9,6|11-19L*|A|2026-12-12T18:29Zr|unstop.com/hackathons/code-relay-50-indian-institute-of-technology-iit-bhubaneswar-1810370
49|Protocol-03 National Level Hac|Code Variant|H|11,1,6|12-02C*|A|2026-12-12T18:29Zr|unstop.com/hackathons/protocol-03-code-variant-1836910
50|HackerRank Orchestrate|HackerRank|AH|8|-|P|2026-12-12T23:59Z|hackerrank.com/hackerrank-orchestrate-december26
51|Stocks Maxxing Season|Base / Coinbase |H|10,18,58|11-06L*|P|2026-12-12T23:59Z|base.org/stocksmaxxing
52|Cardano DevX Hackathon|alwaystrue / Inp|H|69,17,10,26,15|11-25L*|P|2026-12-13T18:00Z|alwaystrue.io/hackathon
53|DATAXSCAPE 2.0|-|H|5,1,6|12-02C*|A|2026-12-13T18:29Zr|unstop.com/hackathons/dataxscape-20-panimalar-engineering-college-pec-chennai-1834806
54|BENIN Fongbe Tonal ASR Challen|Zindi|ML|4,16|-|A|2026-12-13T22:00Z|zindi.africa/competitions/frugal-tonal-asr-challenge-for-fongbe
55|HOTOSM African Highway Segment|Zindi|ML|4,16|-|A|2026-12-13T22:55Z|zindi.africa/competitions/hotosm-african-highway-segmentation
56|Underwater Vessel Noise Challe|Zindi|ML|4,16|-|A|2026-12-13T23:55Z|zindi.africa/competitions/french-embassy-underwater-vessel-noise-challenge
57|Dis-Chem Product Data Enrichme|Zindi|ML|4,16|-|A|2026-12-13T23:59Z|zindi.africa/competitions/dischem-product-data-entichment-challenge
58|GenAI for Good Challenge: Citi|-|ML|16,14|11-30C|A|2026-12-14T04:59Z|zindi.africa/competitions/GenAI-for-Good-Challenge
59|Agent Attribution Hackathon|Apart Research|AG|4,3,8,22|-|P|2026-12-14T11:59Z|apartresearch.com/sprints/agent-attribution-2026
60|Starlight Arena - AI Red Teami|Parsewave AI|AH|3,13|11-24C*|A|2026-12-14T17:30Zr|unstop.com/hackathons/starlight-arena-ai-red-teaming-competition-starlight-arena-parsewave-ai-1824394
61|TechFiesta'27|-|H|1,6|12-04C|A|2026-12-14T18:30Zr|unstop.com/hackathons/techfiesta27-pune-institute-of-computer-technology-pict-pune-1842625
62|Zero-G Hacks — Free 72-Hour On|Zero-G Hacks|H|1,9,6|12-02C*|A|2026-12-14T18:30Zr|unstop.com/hackathons/zero-g-hacks-free-72-hour-online-3d-cad-slicer-hackathon-zero-g-hacks-1837449
63|Enveda CASMI 2026 - Molecule I|Enveda|ML|4,3,12,13|-|A|2026-12-14T23:59Z|kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra
64|Defy’27|DAO Community / |H|39,5,9,6|11-19L*|A|2026-12-15T18:29Zr|unstop.com/hackathons/defy27-vellore-institute-of-technology-vit-chennai-1806122
65|Odisha Energy Innovation Chall|PanIIT Alumni In|H|11,1,9,6|12-02C*|A|2026-12-15T18:29Zr|unstop.com/hackathons/odisha-energy-innovation-challenge-hackathon-2027-odisha-energy-innovation-challange-hackathon-2027-paniit-al-1836876
66|OfEd Agent Engineering Hackath|Ofpeople Foundat|H|1,9,6|12-03C*|A|2026-12-15T18:30Zr|unstop.com/hackathons/ofed-agent-engineering-hackathon-2026-data-evals-optimisation-build-and-measure-ai-agents-ofpeople-foundation-1840412
67|StakedHypeEscrow|Valantis|BB|31,40|-|C|2026-12-15T22:59Z|defender.guardianaudits.com/contests/01a0fc3b-0a53-72f6-9e8c-a55d073cc8a9
68|Long Tail: a CoinGecko API Hac|CoinGecko API / |H|20,17,10,46,59,60,26|11-25L*|P|2026-12-15T23:59Z|superteam.fun/earn/hackathon/long-tail
69|Dabao Open Hardware Hackathon|DaBao|H|17,10,24,71|10-25L|D|2026-12-15|luma.com/qivci0a6
70|QNX Global Hackathon|QNX|AH|4,7,2|-|A|2026-12-15|qnx.devpost.com/
71|Silicon Valley Buildathon|Silicon Hacks Te|AH|4,2|-|A|2026-12-15|silicon-valley-buildathon.devpost.com/
72|AlgoUtsav 2027|-|H|5,1,6|12-03C*|A|2026-12-16T05:08Zr|unstop.com/hackathons/algoutsav-2027-nit-rourkela-1798284
73|ChainShift 2026: Web3 Hackatho|Hack4Hack|H|62,63,64,15|11-30L*|P|2026-12-16T18:29Zg|hack4hack.com/hackathons/chainshift-2026-web3-hackathon-dbx6
74|The Frontier|-|H|1,6|12-04C|A|2026-12-16T18:30Zr|unstop.com/hackathons/the-frontier-frontend-arena-1842146
75|Smart Mobility Innovation Chal|-|H|5,1,6|12-02C*|A|2026-12-17T18:30Zr|unstop.com/hackathons/smart-mobility-innovation-challenge-2026-army-institute-of-technology-pune-1836830
76|Gnome Tavern Hackathon|Gno.land|H|32,19,11,23,25,17,10,27,29,5,9|11-23I*|P|2026-12-18T01:00Z|dorahacks.io/hackathon/gnome-tavern/detail
77|Show Me the Use Case: Fiber Ne|Nervos Community|H|10|11-26I|P|2026-12-18T23:59Z|talk.nervos.org/t/show-me-the-use-case-fiber-network-product-hackathon-announcement/11371
78|AI Agents for Founders Challen|HETIC|AG|4,3,8,7,2|-|A|2026-12-18|ai-agents-founders-hetic-26.devpost.com/
79|Cortensor Hackathon #5|Cortensor|H|23,25,27,29,15|-|P|2026-12-19T07:59Z|dorahacks.io/hackathon/2418/detail
80|Intmax V3|INTMAX|AU|31,79|-|P|2026-12-20T23:00Z|immunefi.com/audit-competition/audit-comp-intmax-v3
81|ROGII Wellbore curves recognit|ROGII|ML|3,12|-|A|2026-12-20T23:00Z|kaggle.com/competitions/rogii-2-wellbore-curve-tracing
82|Dark Factory Hackathon|BAND, Starfield |AH|3,8,22,44|-|P|2026-12-21T17:00Z|starfieldlabs.ai/ai-hackathons/dark-factory-hackathon
83|Arbiter Hacks V1|Arbiter|AH|7,2|-|A|2026-12-21|arbiter-hacks-v1.devpost.com/
84|Shutter DAO 0x36 Impact Pilot |Shutter DAO 0x36|GR|18,28,36|11-17I*|D|2026-12-21|shutternetwork.discourse.group/t/shutter-dao-0x36-impact-pilot-program-round-2-grant-guide-application-template/1051
85|Codegeist 2026|Atlassian|AH|4,3,8,7,2|-|A|2026-12-22|codegeist2026.devpost.com/
86|HackTheFuture Hackathon|BuildX|H|11,1,9,6|12-02C*|A|2026-12-23T07:30Zr|unstop.com/hackathons/hackthefuture-hackathon-buildx-1839918
87|EchoVerse 2026|-|H|5,1,6|12-04C*|A|2026-12-23T18:30Zr|unstop.com/hackathons/echoverse-2026-echo-engineers-1841591
88|Terminal 3 Build+Scale Agent M|Terminal 3|GR|3,32,23,25,27,29,15|11-17L*|P|2026-12-24T15:59Z|dorahacks.io/hackathon/t3-build-scale-grant/detail
89|Build Setu 2026: National Prot|Gyan Setu|H|1,9,6|12-02C*|A|2026-12-24T18:30Zr|unstop.com/hackathons/build-setu-2026-national-prototype-ai-hackathon-gyan-setu-1837448
90|FRONTIER//26|LoveHack|AH|7,2|-|A|2026-12-24|frontier26.devpost.com/
91|BeachHack Season 8|Christ College o|H|11,5,9|12-02C*|P|2026-12-25T18:29Z|devsafar.app/hackathon/51939965-0cac-420d-8d27-b32aca88c289
92|SLAY HACKS|cite & slayy|AH|7,2|-|A|2026-12-25|slayy-hacks.devpost.com/
93|PromptWars X AITH Kanpur|GDG on Campus Ru|H|11,1,6|12-02C*|A|2026-12-26T12:00Zr|unstop.com/hackathons/promptwars-x-aith-dr-ambedkar-institute-of-technology-for-divyangjan-1807596
94|GenHacks 2026|Shail & Sharaf|AH|4,7,2,22|-|A|2026-12-26|genhacks-open.devpost.com/
95|TSMC IT CareerHack 2027|TSMC|AH|8|-|C|2026-12-27T15:59Z|tsmc.com/static/english/careers/Careerhack/index.html
96|FrontierOR Challenge|FrontierOR, MIT |ML|8|-|P|2026-12-28T04:59Z|frontieror-challenge.com/
97|SKYVEX'26|Technocrats Inst|H|11,5,1,6|12-02C*|A|2026-12-28T18:30Zr|unstop.com/hackathons/skyvex26-technocrats-institute-of-technology-1839159
98|Clone Hackathon|haX baby|H|11,1,9,6|12-02C*|A|2026-12-29T18:30Zr|unstop.com/hackathons/clone-hackathon-hax-baby-1838869
99|DataCrunch Equity Market Neutr|Crunch Capital|ML|4,13|-|C|2026-12-31T23:59Z|hub.crunchdao.com/competitions/datacrunch-2
100|Decentraland Creator Fund Beta|Decentraland Fou|GR|10,47,28|11-11I*|D|2026-12-31|decentraland.org/blog/announcements/decentraland-creator-fund-rewards-for-indie-game-creators
101|SDF Academic Research Grants, |Stellar Developm|GR|19,28,36|10-01C|D|2026-12-31|research.stellar.org/research-grants
102|Protothon 2k26|-|H|5,1,6|12-03C*|A|2027-01-01T12:59Zr|unstop.com/hackathons/protothon-2k26-hindustan-institute-of-technology-and-science-hits-chennai-1814983
103|GRAB THE TECH X The Code Vibes|GRAB THE TECH|H|5,1,9,6|12-04C*|A|2027-01-01T18:29Zr|unstop.com/hackathons/grab-the-tech-hackathon-2026-27-grab-the-tech-1842145
104|Lockdown: Make the Agent Break|-|BB|48,77|-|P|2027-01-02T15:00Z|huntr.com/challenges/2IcSieNAjMSh0OAMoGhrbZ/v1/rules
105|Winter Data Science Hackathon|Gradient Learnin|H|11,1,9,6|12-02C*|A|2027-01-03T06:30Zr|unstop.com/hackathons/winter-data-science-hackathon-gradient-learnings-1839499
106|NOC Zero: Learn. Build. Fix.|-|H|5,1,6|12-02C*|A|2027-01-03T16:30Zr|unstop.com/hackathons/noc-zero-learn-build-fix-iit-madras-1836653
107|MedDroid-v9 Hackathon: Offline|MedDroid|ML|3,12|-|A|2027-01-03T23:59Z|kaggle.com/competitions/meddroid-v9-hackathon
108|AfriGuard Shared Task|tadesse|ML|4|-|C|2027-01-05T00:00Z|codabench.org/competitions/18627
109|Google - Agent Harness on Phys|Google LLC|ML|4,3,8,12,13,14|11-15C*|A|2027-01-05T23:59Z|kaggle.com/competitions/physical-engineerings-last-exam
110|Pi Next Hackathon 2026|Pi Network|H|30,19|11-19I*!|P|2027-01-06T07:59Z|minepi.com/pi-next/
111|NFL Big Data Bowl 2027|The National Foo|ML|4,12,13|-|A|2027-01-06T23:59Z|kaggle.com/competitions/nfl-big-data-bowl-2027
112|Pictet Hackathon 2027: Agentic|Tenity & Pictet|AG|8|-|P|2027-01-07T22:59Z|tenity.com/program/pictet-hackathon/
113|Agentic AI Hackathon 3.0|Devnovate & AWS |AG|8|-|C|2027-01-09T07:59Z|builder.aws.com/content/3JmucEOSZ51PQGX413wRKwij7UK/agentic-ai-hackathon-30-build-the-next-generation-of-ai-agents
114|Open Agentic Web Challenge|Cognizant|AG|4,3,8,7,2,22,14|11-13C*|A|2027-01-11|cognizant-agenticweb.devpost.com/
115|2026 Bittensor Global Hackatho|Federation / Hac|H|20,30,27,45,5|11-26L*|P|2027-01-12T15:59Z|hackquest.io/hackathons/2026-Bittensor-Global-Hackathon
116|Cloud9 x JetBrains: Sky's The |Cloud9 x JetBrai|AH|4,7,2|-|A|2027-01-12|cloud9.devpost.com/
117|TelcoRetrieve Challenge: Unloc|GSMA Open Telco |ML|4,16|-|A|2027-01-13T22:55Z|zindi.africa/competitions/telcoretrieve-challenge-unlocking-telco-knowledge
118|Name That LLM Kaggle Competiti|Google LLC (Kagg|ML|4,3,12,13|-|A|2027-01-14T23:59Z|kaggle.com/competitions/name-that-llm
119|Syntax Summit|Student Organiza|AH|7,2|-|A|2027-01-14|syntax-summit.devpost.com/
120|HackGround INDIA 2.0|TechHybr|H|11,5,1,9,6|12-02C*|A|2027-01-15T09:30Zr|unstop.com/hackathons/hackground-india-20-techhybr-1839990
121|Smart Buildings Competition|University of Wa|ML|4,3,12|-|E|2027-01-15T17:59Z|kaggle.com/competitions/neurips-2026-smart-buildings
122|Minefesto 2K27|-|H|41,1,9|12-03C*|P|2027-01-15T18:29Z|minefesto2k27.devfolio.co/
123|Code for Humanity|nill|AH|7,2|-|A|2027-01-15|code-for-humanity.devpost.com/
124|ContextCon: Remember Everythin|Yugabyte|AH|3,7|11-15C*|P|2027-01-17T17:30Z|hackerearth.com/challenges/hackathon/contextcon-remember-everything/
125|Where the Wild Features Are: L|Digital Promise |ML|4,14|11-30C*|P|2027-01-19T23:59Z|platform.k12-ai-infrastructure.org/competitions/4/literacy-speech-modeling/
126|SiClink Mouse Visual Reconstru|SiClink|ML|3,12|-|A|2027-01-20T10:00Z|kaggle.com/competitions/siclink-mouse-visual-reconstruction-bci-challenge
127|Google Quantum AI - Verifiable|Google Quantum A|ML|4,3,8,12,13|-|A|2027-01-20T23:59Z|kaggle.com/competitions/google-verifiable-quantum-circuit-compilation
128|Twilio Voice AI Hackathon|Twilio|H|4,3,7,32,2,1,22|12-01C*|A|2027-01-25|twilio.devpost.com/
129|HackNexus’27|KPR Institution |H|5,1,9,6|12-03C*|A|2027-01-26T18:30Zr|unstop.com/hackathons/hacknexus27-kpr-institution-of-engineering-and-technology-1825823
130|DATAFORGE // E-Summit'27|Indian Institute|H|11,5,6|12-02C*|A|2027-01-28T18:30Zr|unstop.com/hackathons/dataforge-e-summit-27-e-summit27-iit-roorkee-indian-institute-of-technology-roorkee-1832285
131|Santa 2026 - The Elf Calculato|Kaggle|ML|4,12,13|-|A|2027-01-28T23:59Z|kaggle.com/competitions/santa-2026
132|Agents & APIs Hackathon|Postman & Anthro|AG|8,24|-|P|2027-01-30T07:59Z|luma.com/anthropic-postman-SF-hackathon
133|Tripothon S1.5 Game Jam: Chapt|Tripo AI|AH|4|-|C|2027-01-31T15:59Z|itch.io/jam/tripo-game-jam-chapter-zero
134|Winter of Code Social 2026|winter of code|H|11,6|12-02C|A|2027-01-31T18:30Zr|unstop.com/hackathons/winter-of-code-social-2026-code-social-1841253
135|Create AI Agents Championship|Dubai Chamber of|AG|8|-|M|2027-01-31T19:59Z|dubaichamberdigital.com/en/create-ai-agents
136|HACKRISE'26|Mulearn MBCCET|AH|7,2|-|A|2027-01-31|hackrise-26.devpost.com/
137|Build with AI - Pico Space Pro|XR Bootcamp|AH|4,3,7,2,14|11-18C*|A|2027-02-01|pico-space-program.devpost.com/
138|HackOut! 2027|BranchOut! Verit|AH|4,2|-|A|2027-02-01|hackout-branchout.devpost.com/
139|AI Agents for RAN Challenge|ITU|ML|4,16,14|11-23C*|A|2027-02-05T22:00Z|zindi.africa/competitions/ai-agents-for-ran-challenge
140|WSDM Cup 2027: Agentic Search|ACM WSDM 2027|ML|8|-|P|2027-02-05T23:59Z|wsdm2027-cup.github.io/agenticsearch/
141|Aurelion 2.0 International AI |Karunya Institut|H|11,5,9|12-02C*|P|2027-02-09T18:30Z|devsafar.app/hackathon/ada89ed3-7247-4842-b10e-8a0ea8ad7d47
142|AGENTRA 2K26|Innovation Hacks|H|7,2,1|12-04C*|A|2027-02-12|agentra-2k26.devpost.com/
143|Green Rising Methane Innovatio|-|ML|16|-|A|2027-02-14T12:00Z|zindi.africa/competitions/green-rising-methane-innovation-challenge
144|AMD Global Physical AI Behavio|-|ML|16,14|11-30C|A|2027-02-14T23:59Z|zindi.africa/competitions/amd-global-physical-ai-safety-challenge
145|Low Cost Motor Imagery Decodin|UK BCI Consortiu|ML|3,12|12-02C|A|2027-02-19T00:00Z|kaggle.com/competitions/low-cost-motor-imagery-decoding-for-rehab-cross-subject
146|Low Cost Motor Imagery Decodin|UK BCI Consortiu|ML|3,12|12-02C|A|2027-02-19T00:00Z|kaggle.com/competitions/low-cost-motor-imagery-decoding-for-rehab
147|NASA Gateways to Blue Skies (G|NASA Aeronautics|AH|4|-|C|2027-02-23T04:59Z|blueskies.nianet.org/
148|JPYdf|JPYdf|BB|31,40|-|C|2027-02-25T22:30Z|defender.guardianaudits.com/contests/01a1e664-2bb5-7600-bb28-6f8fc3823453
149|Generalist Gaming Agent|GARC (Generalist|ML|4,3,8,12,13,14|11-30C*|A|2027-03-01T23:59Z|kaggle.com/competitions/generalist-gaming-agent
150|MYOCARDIA: Segment Myocarditis|MIRACL.ai (AP-HP|ML|13|-|P|2027-03-31T16:00Z|aphp-data-challenges.org/en/myocardia/
151|Squares in Squares Optimizatio|Kaggle|ML|4,12,13|-|A|2027-07-18T23:59Z|kaggle.com/competitions/squares-in-squares
152|Bitcoin Hyper L2 DualDefense A|-|AU|48,31,76|-|P|-|hackenproof.com/audit-programs/bitcoin-hyper-l2-dualdefense-audit
153|Decentralize AI Hackathon by H|HackerNoon|H|19,17,15,75|10-19L|P|-|decentralizeai.tech
154|Domain-Specific Question Answe|IEEE CIS|ML|13|-|C|-|codabench.org/competitions/17954/
155|HackCanton Season 4|NODERS / AppsFac|H|30,10|10-14L|P|-|appsfactory.cc/hackathons
156|NextGen STEM Hackathon|-|H|1,9|12-04C*|G|-|nextgenstem.xyz/
157|PhyRC 2027: Robot-Assisted Dre|Hello Robot|ML|13|-|C|-|codabench.org/competitions/18366/
158|Predict Cognitive Outcomes fro|Sage Bionetworks|ML|13|-|C|-|synapse.org/Synapse:syn68634259/wiki/633407
159|Prezenti Grants Season 3|Prezenti|GR|20,19,18,35,28,36|08-12I|P|-|forum.celo.org/t/prezenti-season-3-is-open-frontier-anchor-and-boost-grants-for-celo/13714
160|SERV Hackathon 02: Expansion R|OpenServ|H|10,27|12-02L|P|-|openserv.typeform.com/to/jPamvEJA
161|Hack4Service: AcessHack|-|H|2,1|12-04C|U|2026-12-18|hack4service-neurohack.devpost.com/
162|Ultimate AI Game Hackathon|Starfield Labs|AH|44|-|U|2026-12-21|starfieldlabs.ai/ai-hackathons
163|ForgeHacks December 2026|-|H|2,1,42|12-04C*|U|2026-12-27|forgehacks-december-2026.devpost.com/
164|Interloop AI Hackathon|Interloop Consul|H|2,1,42,9|12-04C*|U|2027-01-07|interloop-ai-hackathon.devpost.com/
165|MOROCCO DEV CHALLENGE 2027|-|H|2,1|12-02C|U|2027-01-08|morocco-dev-challenge-2027.devpost.com/
166|DragonHacks 2027: Fire and Ice|-|H|2,1|12-03C|U|2027-01-17|dragonhacks-2027.devpost.com/
167|FrostByte|-|H|2,1|12-03C|U|2027-01-17|frost-byte.devpost.com/
168|ETHGlobal Cannes 2027|ETHGlobal|H|33,37,18,34|11-07I*|U|2027-04-16T07:00Z|ethglobal.com/events/cannes2027
169|ETHGlobal New York 2027|ETHGlobal|H|33,37,18,34|11-07I*|U|2027-06-16T13:00Z|ethglobal.com/events/newyork2027
170|ETHGlobal Lisbon 2027|ETHGlobal|H|33,37,18,34|11-07I*|U|2027-10-16T08:00Z|ethglobal.com/events/lisbon2027
171|Arbitrum Open House São Paulo:|Arbitrum Foundat|H|30,27,45,18,34|11-25I*|U|-|hackquest.io/hackathons/Arbitrum-Open-House-Sao-Paulo-Online-Buildathon
172|Boilermake XIV|-|H|38,1,21|12-04C*|U|-|mlh.com/events/boilermake-xiv
173|DataHacks|-|H|1,21|12-02C*|U|-|mlh.com/events/datahacks-26
174|HackHive|-|H|1,21|12-04C*|U|-|mlh.com/events/hackhive-d1
175|Mac-a-Thon|-|H|1,21|12-04C*|U|-|mlh.com/events/mac-a-thon-06
176|McHacks 14|-|H|38,1,21|12-04C*|U|-|mlh.com/events/mchacks-14
177|QHacks|-|H|1,21|12-03C*|U|-|mlh.com/events/qhacks-9c-3317
178|SB Hacks XIII|-|H|1,21|12-02C*|U|-|mlh.com/events/sb-hacks-xiii
179|TechNova|-|H|38,5,1,21|12-02C*|U|-|mlh.com/events/technova-19
180|AI Arcade on KUB Chain|KUB Chain / AiRO|H|10,24,26|11-25L*|-|-|luma.com/zf933hjz
181|AI CodeStorm 2026|Proton Solutions|AH|3|12-04C|-|-|unstop.com/hackathons/ai-codestorm-2026-proton-solutions-1826401
182|Agentic AI Hackathon 2026|Proton Solutions|AG|3,22|12-01C*|-|-|unstop.com/hackathons/agentic-ai-hackathon-2026-proton-solutions-1828890
183|Build Speech Recognition Syste|UWI AI Innovatio|ML|13,16|-|X|-|zindi.africa/competitions/caribbean-voices-hackathon
184|ClimX: Extreme-aware climate m|Image and Signal|ML|3,12|11-17C|-|-|kaggle.com/competitions/climx-main-track
185|Creators AI Winter Challenge|-|H|2,1|12-02C|-|-|creators-ai-winter-challenge.devpost.com/
186|Dev Winter of Creativity|-|H|2,1|12-03C|-|-|devwoc.devpost.com/
187|ETHChiangmai & Longevity Hacka|ETHChiangmai|H|30,41,17,18,9,26,35|11-12L*|-|-|ethchiangmai.com/
188|ETHGlobal Tokyo 2027|ETHGlobal|H|33,37,18,34|11-07I*|-|-|ethglobal.com/events/tokyo2027
189|GAME OVER 2026: The Final Boss|DCL Regenesis La|H|72,73,47,74|11-11I*!|-|2026-11-30T23:59Z|itch.io/jam/game-over-2026
190|HSK Chain Horizon Hackathon · |HashKey Chain|H|3,65,43,11,23,25,5,24,9,66,15|11-22L*|-|2026-12-03T04:00Z|luma.com/mwn8lt3q
191|Inceptrix 3.0|Faculty of Engin|H|11|12-02C|-|-|devsafar.app/hackathon/9828fb08-c67e-4ad0-ac3a-0f53fd7ad38b
192|Infriqa Design. Build. Operate|Infriqa|AH|3|11-28C|-|-|unstop.com/hackathons/infriqa-design-build-operate-challenge-infriqa-1829467
193|LightHouse - Hackathon|Chandigarh Unive|AH|3|11-14C|-|-|unstop.com/hackathons/lighthouse-hackathon-chandigarh-university-cu-ajitgarh-punjab-1809486
194|National Hackathon 2026: AWS S|-|H|2,1|12-04C|-|-|aws-sbg-cui-sahiwal-hack-2026.devpost.com/
195|Project Jupyter|Army Institute o|AH|3|11-07C|-|-|unstop.com/hackathons/project-jupyter-solutions-2k27-army-institute-of-technology-pune-1799762
196|Road to DevFest Karachi 2026 -|GDG Kolachi|H|11|12-02C|-|-|devsafar.app/hackathon/8d98b083-2a58-49bb-a1e4-f143d7eaac4a
197|STEM2Connect AI Hackathon|-|H|2,1|12-04C|-|-|stem2connect-online-hackathon.devpost.com/
198|Team1 Avalanche Hackathon Chil|Team1 LatAm|H|20,24|11-25L|-|2026-11-30T20:30Z|hub.team1.network/events/chile-team1-avalanche-hackathon-de-la-prueba-de-concepto-al-e1mh
199|soonami Venturethon 11|soonami / KPMG|H|20|11-06L|-|-|soonami.io/
200|super{set} Hackathon: Making A|-|H|2,5,1|12-04C*|-|-|superset-reliable-enterprise.devpost.com/
201|绿联首届黑客松挑战赛 · AI NAS「Skills 生态共|绿联科技|AH|3|11-29C|-|-|hackertrip.space/hackathon/ht-ugreen-ai-nas-hackathon-2026-bff1d72b
E1|Halo Post-Training Competition|White Circle|ML|10,+Data Licensing News|11-26L*|E|2026-12-10T22:59Z|whitecircle.com/halo/competition
E2|Increasing energy efficiency of AI systems, strand one|Innovate UK (UKRI)|GR|-|11-26I|P|2027-01-20T11:00Z|ukri.org/opportunity/increasing-energy-efficiency-of-ai-systems-strand-one/
E3|AI hardware: Increasing Energy Efficiency strand 2|Innovate UK (UKRI)|GR|-|11-25I|P|2027-01-20T11:00Z|ukri.org/opportunity/ai-hardware-increasing-energy-efficiency-strand-2/
```

Listing-level volumes, not contest rows: Hackathon Tracker's iCal held 188 future deadline days, Techsnap 165 open, BuildJams 102 with a future cutoff (census, 01:06Z).

## 7. New hosts with proof

A host counts when it ran or announced a contest in the 12 months to T. Each row of section 6 with a host is such a proof (host, contest, URL, 151 distinct labels; a label taken from an aggregator is weaker than an organizer page). Further hosts from the discovery results, with proof URL and month-day of the dated evidence in 2026 (65 of 129; the rest, with longer URLs, stay in the two root merges for space); sponsors, judges and venues without a contest of their own are left out:

[Adaption](https://hackyard.org/events/adaption-labs) 2026 · [AI TECH SPACE LLC](https://hackbrasil.com/regulamento) 11-04 · [Amazon Web Services](https://aws-agentic-msp.devpost.com/rules) 11-02 · [App Team, NIT Hamirpur](https://hackonhills8.devfolio.co/) 10-31 · [Arf DAO](https://luma.com/blitz-kayseri-dec-2026) 11-30 · [Atrium Academy](https://atrium.academy/sponsors) 11-16 · [Ben Kim / local Codex Ambassador](https://hackatonmexico.com/) 11-07 · [Black Forest Labs](https://www.presseportal.de/pm/183946/6393188) 11-30 · [Causmic Club, GNDEC](https://hacknauts26.devfolio.co/) 11-14 · [Chainlink Foundation](https://chain.link/hackathon) 02-06 · [ClickHouse](https://luma.com/clickh-mistral-hack-paris) 11-20 · [Cloudflare](https://blog.cloudflare.com/php-ctf/) 10-27 · [Cognee](https://www.cognee.ai/newsroom/the-company-brain) 08-12 · [Eugenia School](https://luma.com/clickh-mistral-hack-paris) 11-20 · [Event Management Group of GCELT](https://devnexus2.devfolio.co/) 11-27 · [Federation (Opentensor)](https://federation.opentensor.ai/events) 11-27 · [FIEM ACM Student Chapter](https://hackspire26.devfolio.co/) 10-02 · [Flare](https://www.youtube.com/watch?v=61NipxBP8yI) 06-29 · [GENESIS, DSCE](https://hackman-x.devfolio.co/) 10-26 · [Grupo de Inteligencia Artificial PUCP](https://luma.com/rdg0awcq) 11-23 · [HCLTech](https://nandahack.media.mit.edu/) 06-13 · [Hult Prize at TIU](https://founders-house-kolkata.devfolio.co/) 11-08 · [huntr](https://huntr.com/challenges) 11-18 · [IEDC MACE](https://hackify-3.devfolio.co/) 10-09 · [IIIT Naya Raipur](https://hackasol-iiit-nr-2026.devfolio.co/) 11-22 · [Innogeeks, KIET](https://innohacks-4.devfolio.co/) 10-10 · [Internwell SLIET Club](https://internwell-hack.devfolio.co/) 10-08 · [ISTE SC MANIT](https://version-beta-9.devfolio.co/) 10-30 · [JIS College of Engineering](https://hacknex-season-2.devfolio.co/) 09-25 · [Junction](https://2026.hackjunction.com/) 11-13 · [Kiro / Amazon Web Services](https://kiroween.devpost.com/) 10-30 · [Lean In IGDTUW](https://lean-in-hacks-8.devfolio.co/) 11-19 · [Lexsi Labs](https://hackathon.lexsi.ai/) 11-01 · [LoveFromMimic](https://ctftime.org/event/3459) 10-31 · [MACE IoT Club](https://venture-26.devfolio.co/) 09-10 · [Makana SpA](https://hack.makana.cl/bases.html) 09-30 · [Meta](https://cerebralvalley.ai/e/meta-ai-developer-hackathon) 10-26 · [Mistral](https://luma.com/clickh-mistral-hack-paris) 11-20 · [Mistral AI](https://worldwide-hackathon.mistral.ai/) 02-28 · [MIT Media Lab NANDA](https://nandahack.media.mit.edu/) 06-13 · [Monad Foundation](https://luma.com/blitz-kayseri-dec-2026) 11-30 · [Nad.fun](https://moltiverse.dev/) 02-02 · [Nebius](https://nebiusglobalaihackathon.devpost.com/rules) 08-26 · [Next Tech Lab and FOSS](https://sudo-hacktober.devfolio.co/) 10-10 · [NLnet Foundation](https://nlnet.nl/CodeSupply/) 11-03 · [Open Source for AI](https://luma.com/holiday-hacks) 12-01 · [OpenAI](https://developers.openai.com/blog/build-week-winners) 08-25 · [pey](https://hackatonmexico.com/blog/que-es-hackaton-mexico) 10-20 · [Qdrant](https://www.cognee.ai/newsroom/the-company-brain) 08-12 · [QuantumRIT](https://qhack-india.devfolio.co/) 10-30 · [SDSLabs, IIT Roorkee](https://syntax-error-6.devfolio.co/) 10-23 · [SpaceXAI](https://hackatonmexico.com/blog/que-es-hackaton-mexico) 10-20 · [StackBlitz](https://bolt.new/builders-week/terms) 10-13 · [SuVa Developers](https://codefestthon.devfolio.co/) 11-21 · [TBD Genç](https://luma.com/blitz-antalya-dec-2026) 11-19 · [TechZap](https://hefty-hacks.devfolio.co/) 10-23 · [Tencent Cloud](https://tch.tencentcloud.com/) 2026 · [TGPF 2026](https://the-great-agent-hackathon.devfolio.co/) 09-25 · [tokens&](https://luma.com/financehack) 12-05 · [Vercel](https://community.vercel.com/hackathons/zero-to-agent) 04-24 · [WeMakeDevs](https://www.wemakedevs.org/hackathons/cnh) 11-09 · [Wispr Flow](https://www.wemakedevs.org/wispr) 10-16 · [x3CTF](https://x3c.tf/) 12-04 · [XRPL Commons](https://luma.com/xrpl-hackathon-nyc) 10-24 · [{Tech: Europe}](https://luma.com/bbh) 11-28

## 8. Discovery scope

- **Chains.** The roster dataset dsi-e01-chain-roster has 30 rows: the 30 largest chains and rollups by USD DeFi TVL (api.llama.fi/chains, 2026-12-04T22:46:45.230Z; TVL as the measure of largest is an *inference*): Ethereum, Solana, Tron, Base, Binance, Hyperliquid L1, Bitcoin, Ink, Arbitrum, Robinhood Chain, Monad, Optimism, Avalanche, Arc, Polygon, Plasma, X Layer, Sui, Anubis, Stellar, Stable, Near, Bittensor, Ripple, Flare, Pharos, Provenance, TON, Mantle, xDai. Builder, grant and event pages were read for all 30 in six items; Arc, Plasma, Anubis and Stable had no official URL in the roster, and no Hyperliquid contest was confirmed (hype.global/events/singapore-2026 returned 404).
- **AI labs and developer tools.** 36 candidates each were inventoried; hosts with a dated contest are in section 7. Aggregators and calendars: 37 general or AI and 50 web3 or security candidates were dispositioned; those that answered are in section 2.
- **Snowballing and announcements.** Sponsors, co-hosts and judges' organisations were traced for the pilot and network contests, not for every edition; the 90-day sweep covered Spanish, Portuguese, Japanese and Chinese channels.

## 9. What is missing

- No dated 30-day benchmark for general software before 2026-12-02 or for security; CTFtime, DoraHacks, ETHGlobal, CoinLaunch and Tatum were blocked at the census, and Kaggle and Luma lists need a key.
- Yearly volume and open inventory are unmeasured for most non-seed sources (n.m. in section 2); edges are lower bounds, since a source may list editions the census did not see on it.
- Class B rests on no restricting clause being found, class A on the feed being published; neither is a permission in writing.
- The plane flagged 17 items where a cited source did not hold on re-read, without naming the URL (pilots devpost and code4rena, ai-labs, the chain roster, immunefi, dorahacks, ranks 01-05, general-ai 01-13, the devpost trail, ethglobal, sherlock, lablab-ai, developer-tools, queued-directories, the AI and security census lanes, the snapshot). Their rows are reported observations.
