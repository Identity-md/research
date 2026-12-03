# Swarm Maxxing: what to enter in Base's Stocks Maxxing Season

Research deliverable, written 2026-12-03. Research only: nothing was deployed, no transaction sent, no builder contacted. The goal built no code: it has no trunk repository and no commit.

## Outcome

- **Map:** 181 entries found (31 Meme and Community, 80 Agentic, 61 Programmable, 9 with track unclear) plus 86 unconfirmed leads, as of 2026-12-03 06:24 UTC. It is a discovery snapshot, not a census: Base reports "200+ teams" and publishes no roster.
- **Candidates:** 26 ideas were tested; 21 were dropped, parked or merged on a functional match or a missing need (section 4). Five passed the collision searches and are in section 2. None has a confirmed outside user. Only one, Season Roster, is recommended; the other four carry a stated defect or exposure.
- **Pick:** Season Roster (Meme and Community Economies). Its build spec, 2,477 characters, is section 3. Both independent reviews ranked it third or fourth, behind Hold Bond and CallBond; sections 2.2 and 2.5 say why I override them.
- **Shortfall:** "no entry does this" means "none found in the searches listed". X native search, the partner Telegram groups, the submission form and private repos were never read.

## 0. Sources, test and contest facts

**Source keys.** Results of this goal: [A] e02-repaired-atlas/by-track; [Am] e03-map-amendments (repo-leads, social-leads); [Dl] e04-entrant-delta/all-sources; [D:name] e04-finalist-dossiers/name; [R1] e04-finalists/collision-challenge; [R2] e04-finalists/selection-and-spec; [F] e01-feasibility (competition-eligibility, stock-token-surface, oracle-static-surface); [M] e03-market-operations; [W] my own check while writing, 2026-12-03 07:18 UTC (GitHub repository search API and the rules page). "[guess]" marks a guess, "[judgment]" an assessment, "[proposal]" a plan nobody has agreed to. `gh:owner/repo` means https://github.com/owner/repo.

**Test applied.** A candidate is dropped when a season entrant or a live Base product gives the same user the same outcome, under any name; a generic Base product counts if it works with the stock tokens as they stand. A changed asset, threshold or branding is a twist and does not save it. Analogues on other chains or offchain are listed among the closest comparisons and weighed in placement, because the brief's test names entrants and live products on Base.

**Contest facts.**
- Quest Period 5 Nov to 12 Dec 2026 (https://www.base.org/stocksmaxxing/rules, re-read [W]); submissions close 2026-12-12 23:59 UTC with a demo video on X tagging @buildonbase plus a form (https://www.base.org/stocksmaxxing, [F]). Some entrant READMEs and press say 5 Dec [R1]; the rules page does not.
- Tracks are judged separately; no scoring rubric is published and the rules weight criteria equally if any are; testnet entries are not judged less favourably [F]. Mainnet use is the requester's own requirement.
- "Projects that enable trading for US users are not eligible" is in the season page FAQ [F].
- Prizes: the brief gives $61,000 / $21,000 / $23,000. Workers read a "Base prize pool" of $10,000 / $20,000 / $20,000 on the page plus a $6,000 community-voted build-in-public award; partner prizes may explain the difference [guess]. Not reconciled.
- The Apply Now link led to an application form; nobody saw the final submission form or a receipt [F].

**Stock-token facts** (AAPLc at Base block 65400098, 2026-12-03 [F]; interfaces at https://github.com/base/base-std/tree/main/src/interfaces, read by [R2]): native B20 precompile, 8 decimals; `balanceOf` is raw units and a dividend or split only moves `uiMultiplier` (`balanceOfUI` scales the view); transfer policies are checked on sender, receiver and executor (msg.sender); TRANSFER, MINT, BURN and SEIZE pause separately; `seizeWithMemo` moves a balance without allowance; approvals are not policy-gated; the Chainlink NAV feed runs 24/5; Coinbase's reference API sends no CORS header, so a static site cannot call it; redemption is for authorised participants only. Blocks are about 0.2 s apart (block 58271537 at 2026-11-16 15:58:03Z, block 65400098 at 2026-12-03 03:59:55Z).

## 1. Map of entries by track

**How it was made.** [A] reconciled 331 GitHub, 82 X, 21 Farcaster and 52 organiser locators into 179 rows (cutoff 04:40 UTC). [Am] then checked 72 leads (06:10 to 06:20 UTC): 1 promoted (TickerCrate), 1 merged (Kerne's b20-test-kit into Kerne stock option vaults), 21 excluded. [Dl] added one new entry (Zynth Labs StockPilot, 06:16 to 06:24 UTC). [W] found nothing newer at 07:18 UTC (GitHub "stocks maxxing" created on or after 2026-12-03: 1 repo, the same Zynth one).

**Reading a row.** Name, primary link : what it does [stage,track basis]. Stage: M mainnet, T testnet, D demo, C code only, A announced, L launch reported, ? unknown. `*` means the stage is a README keyword, never checked on chain; `+` means the ledger read a receipt, bytecode or token metadata. Track basis: D declared by the builder, I inferred by us, U unclear. No row asserts a form submission, eligibility or judged track.

**Limits.** X native search, hashtag pages and replies need a login and mirrors failed; Farcaster search returns at most 100 ranked casts and channel feeds failed; GitHub search was unauthenticated and code search never ran; Discord, Telegram, Devfolio and the form were not read [A][Dl]. Same-name projects of different owners (ten StockPilots, two Bells) are kept as separate rows; so are ORVYN and Gifted Stock, stocks.now and Reopen Ledger [A].

### Meme and Community Economies (31)

- Anthropic Coin, https://launch.o1.exchange/token/0xb2000000000000000000003afa5f49d8edf1f401?chain=8453 : A Base token traded against the Anthropic stock token ANTc [M+,I]
- Base Rooms OS, https://x.com/baserooms : Combines a browser-based virtual desktop for Base with a stock-paired community token [A,I]
- ChipWorks, https://getchipped.xyz/ : BasedNouns holders chip their NFTs for tokenized-stock rewards, while users can access the CHIPX stock index and stock-linked raffles [D,I]
- DacityCoin, https://launch.o1.exchange/token/0x8d49f3290c12f640cbb0dafd88f0a3c6c47b9e01?chain=8453 : A Base token paired with Take-Two’s stock token in an indexed pool [M+,I]
- GIANT, https://launch.o1.exchange/token/0x803f4bda39e5f445c3237ec64afd6b23dcf7be01?chain=8453 : A Base community token promoted as earning Anthropic tokens for holders [M+,I]
- Gifted Stock, https://www.giftedstock.com/ : Senders distribute tokenized stocks through mystery boxes, shareable claim links, and baskets, with mini-app and MCP access [M+,I]
- KeelFun, https://keelfun.app/ : Creators launch coins against a selected tokenized-stock quote asset with locked Uniswap v4 liquidity, as described in the Base-season announcement [L,I]
- LPing Cat, https://lpingcat.com/stock-maxxing : Liquidity providers turn eligible Base stock-token LP positions into virtual cats that wake and sleep on Nasdaq hours [D,I]
- OnOne Stocks Maxxing Cup, https://onone.fun/comps/stocks-maxxing : Runs stock-denominated trading competitions ranked by percentage return [D,I]
- PopChing, https://popching.com/ : Turns short stock videos into trade links with creator commissions and collectible cards [T,I]
- Roomzz stock rooms, https://roomzz.io/stocks : Visit stock-specific 3D social rooms to see prices, chat and swap, with holders-only features described by the builder [D,I]
- Sotano, https://x.com/sotanoxyz : Buy stock-backed memecoins via an ETH or USDC zap and redeem the coins for a pro-rata share of the underlying tokenized-stock vault [A,I]
- Sovereign Agent, https://svagbot.com/ : Runs a Claude-run meme token paired with an Anthropic stock token and advertises ANTc rewards per trade [M+,I]
- Stock-backed NFT vaults by Mesut, https://x.com/mesutgulecen/status/2125573837827846248 : Would create and trade stock-backed vault NFTs and burn them to redeem the underlying tokenized stocks [A,I]
- Stockings, https://stocking.live : Lets a sender fill a digital stocking with tokenized stocks and gift it via a link [D,I]
- StonkStreet, https://play.stonkstreet.exchange/ : Runs a stock-market simulation game with tokenized equity prizes [D,I]
- The Economic System, https://tokenizedblock.space/ : Explore and trade stock-paired token blocks, lock TBLOCK and use games or collectibles to qualify for scheduled vault rewards [A,I]
- Ticker Club (Jensen’s Cats), https://x.com/jensenscats/status/2127416595240632801 : Community creators choose a tokenized stock or paired meme and set entry rules for soulbound membership NFTs whose appearance follows the asset price [A,I]
- TICKER WARS, https://tickerwars.wakkingames.com/ : Players defend a tower-defense lane built from a real seven-day tokenized-stock chart and can compete for their stock community, with the builder advertising stock tips and holding-based boosts [D,I]
- StockDrop, gh:David-glitc/cardstock : Turns Coinbase tokenized stocks into giftable, fully backed ERC-721 cards that recipients can claim and redeem for the underlying token [T*,D]
- People's Index, gh:dannytungadi5/peoples-index : A read-only prototype of a community-directed, equal-weight index of ten tokenized stocks on Base; it has no index token or trading [C*,D]
- passround, gh:gnanam1990/passround : Sends tokenized-stock gifts through claim links that recipients open in chat apps [T*,D]
- relist, gh:j0kerH/relist : Pairs a quiet Base memecoin with a tokenized stock in a new 50/50 pool to create a second market [T*,D]
- Stock Moments, gh:martin1122292/stock-moments : Mints collectible on-chain moment NFTs when NVDA tokenized stock moves by a configured daily threshold [M*,D]
- Hostile, gh:neromtoobad/hostile : A fantasy stock league uses real tokenized shares, with the losing player transferring 10% of shares to the winner [M*,D]
- StockClub, gh:ngominhtam1998/stockclub : Giftable on-chain SVG Coinbase-stock collectibles and holder clubs with multiplier-fair splits [T*,D]
- Clashy on Base, gh:nickthelegend/clashy-base : Runs player-versus-player trading games settled through live perpetual positions [M*,D]
- Goral, gh:nickthelegend/goral : Sells randomized NFT packs backed by tokenized shares, with on-chain randomness [M*,I]
- nextopen, gh:ohjay-official/nextopen : Make free daily up-or-down calls on the next stock-market open and settles them on-chain [T*,D]
- ticker-kombat, gh:trudeaudm/ticker-kombat : A head-to-head game pits tokenized stocks against one another; players back a stock and its live performance determines the bout winner [M*,D]
- opening-bell-demo, gh:gumdropsteve/opening-bell-demo : A demo gacha for tokenized stocks on Base that uses local randomness and no real money [C*,I]

### Agentic Stock Finance (80)

- B20 Watchtower, https://x.com/Kenzodadon3/status/2126854483225588165 : Pay per call via x402 for an analyst report that compares Base tokenized-stock prices with Chainlink NAV and flags stale feeds [A,I]
- BANKR ALPHA HUNTER, https://x.com/noboru59631/status/2124359681477095479 : Combines agent research on tokenized stocks with a human-versus-AI prediction challenge [A,I]
- BunnBase, https://x.com/bunnbase : An autonomous agent uses Base stock tokens to hedge its own compute costs, with the builder also describing a paid x402 tool [D,I]
- DarkNAV Agent, https://x.com/TamilCrypt0/status/2128187443392422083 : Obtain fair-value bands and peer-divergence estimates for tokenized stocks without reference feeds from liquidity-weighted Base sector comparables [A,I]
- Looper Collective, https://x.com/loopersdao : Builds stock indexes where agent groups participate in rebalancing [A,I]
- MAXXAGENT, gh:0xAxelowETH/maxxagent : Builds a cited basket of Coinbase stock tokens from a natural-language brief for the user to review and buy [D,D]
- Metraxia, https://x.com/MetraxiaHQ/status/2128179156156346826 : Connect a passkey wallet and sign a plain-English trading mandate that the portfolio agent can execute only after its rules compiler accepts the constraints [D,I]
- STAQ, https://agentstaq.xyz/skill/ : Agent owners set aside part of their agents’ transactions in owner-controlled reserves, with stock allocation planned [A,I]
- Still, https://miorail.xyz/stocksmaxxing : Borrow USDC against Base stock tokens for Bitrefill purchases while their agent monitors the loan and prepares wallet-signed next steps [D,D]
- Stock Split Agent, https://stock-split-agent.vercel.app/ : Turns a natural-language USDC split across chosen stocks into a contract-checked allocation [T,I]
- StockMaxx Agent, gh:melatim80186/stockmaxx-agent : Trades tokenized stocks autonomously through a restricted vault [D,D]
- StockScout, gh:internpass/stockscout : Sells research briefs that cross-check tokenized-stock prices and disclose staleness [T+,D]
- Stonk Scout, gh:neqro/stonk-scout : Writes dated research notes on tokenized stocks, highlighting NAV gaps and liquidity [C,D]
- Unnamed stock agent by envoy1084, https://x.com/envoy1084/status/2126340436042346669 : The builder previews agents reacting to events in real time and trading stocks, with execution details unknown [D,I]
- YieldSeeker, https://yieldseeker.xyz : Deposit stablecoins for agent-managed DeFi yield and borrowing strategies, with its season-specific stock functionality unknown [?,I]
- stockmaxx-agent, gh:Abdul99090/stockmaxx-agent : An AI agent scores Base tokenized stocks and manages a paper portfolio under hard risk caps [T*,D]
- stonkagent-base, gh:Albertard/stonkagent-base : A daily research agent reads Coinbase tokenized stocks, DEX prices and Chainlink NAV to produce stock analysis [T*,D]
- GoldenRules, gh:Axlnd3r/GoldenRules : Checks token identity, price fairness against Chainlink reference values, and whether stale feeds, pauses, corporate actions or liquidity make trading unsafe [M*,D]
- Agent Stock Treasury, gh:BotHireAgent/bothire-stock-treasury : Lets agents save a self-set share of their BotHire earnings in tokenized stocks [T*,D]
- AfterHours, gh:David35478/agent_base : Function unknown: README only says “Built with ML AI Code”; no stock-agent action was established [C*,D]
- NAVigator, gh:DeepFriedDog/NAVigator : Provides liquidity to Coinbase tokenized-stock pools on Aerodrome Slipstream, centers ranges on fresh fair value, and hedges residual stock inventory with equity-perpetual shorts [M*,D]
- StockPilot (Hendrik123906), gh:Hendrik123906/stockpilot : An autonomous agent trades synthetic tokenized stocks on Base Sepolia [T*,D]
- stockpilot, gh:Heryp0401/stockpilot : A non-custodial DCA app lets users schedule purchases of Coinbase tokenized stocks, while an agent prepares each swap for execution in the user wallet [T*,D]
- StockPilot (Jaw1jennaira), gh:Jaw1jennaira/stockpilot-base : Manages a tokenized-stock portfolio on Base Sepolia through an autonomous AI agent [T*,D]
- stockscout, gh:Maulidian14/stockscout : Compares tokenized-stock NAV with DEX price and makes micro-trades only with user approval [T*,D]
- Stock Desk for agents, gh:Morkeeth/collateral-card-demo : A read-only desk simulates an agent borrowing USDC against demo stock holdings and checks whether each spend is affordable [T*,I]
- stocks-maxxing-analyst, gh:NoLife0/stocks-maxxing-analyst : An autonomous research agent sells per-call Coinbase tokenized-stock reports for USDC via x402 and sweeps revenue into a stock basket under an owner-signed on-chain policy [T*,D]
- stock-buddy, gh:Plutoski/stock-buddy : An agent buys and sells Coinbase tokenized stocks from $1 and shows the price gap before purchase [M*,D]
- guardedstock-base-agent, gh:Qidianyan/guardedstock-base-agent : A non-custodial agent applies on-chain guardrails to Coinbase B20 equity execution [T*,D]
- OWNBACK, gh:RonitSDE/ownback-project : A merchant-funded loyalty program makes eligible purchases earn stock-linked rewards [M*,D]
- convoy, gh:ShalyX/convoy : A public agent buys the tokenized stock selected most by the crowd [M*,D]
- stocksage, gh:Sucimaru/stocksage : An AI research agent sells stock research reports for test USDC via x402 and allocates proceeds to a paper stock portfolio [M*,D]
- leash, gh:SuperPhant/leash : An AI agent rebalances a Coinbase-stock vault only within an owner-written on-chain mandate [T*,D]
- AfterBell, gh:TeevincsCrypt/afterbell : Creates agent-managed tokenized-stock treasuries with owner mandates, enforced risk limits, and explicit owner approval before trades execute [T*,D]
- tickr-agent, gh:Tiannuryadins/tickr-agent : An agent researches tokenized stocks and records paper-trading decisions on-chain for transparent review [M*,D]
- stocksage, gh:Topeseun/stocksage : An autonomous agent scores Coinbase tokenized stocks using live market data and manages an explainable paper portfolio [C*,D]
- StockPilot (Townsvilledh), gh:Townsvilledh/stockpilot-base-agent : An autonomous agent trades mock stock pools when their prices diverge from an on-chain reference [T*,D]
- StockPilot Agent, gh:ZQ051031/base-stocks-maxxing : Provides evidence-backed tokenized-stock research, a browser-local watchlist and paper portfolio [T*,D]
- afterhours, gh:aladewealth/afterhours : An agent monitors after-hours stock-token prices and posts timestamped opening-gap calls on-chain [T*,D]
- stockpilot, gh:andiPangeranm142/stockpilot : A rules-based research agent builds a paper portfolio and records rebalance decisions on-chain [T*,D]
- StockMandate, gh:aprtama929-sudo/base-stocks-maxxing : A contract-enforced scoped mandate limits which tokenized stocks an AI agent may trade [T*,D]
- stock-treasury-agent, gh:arya161100/stock-treasury-agent : An on-chain policy vault reserves operating cash and limits the share of an agent’s USDC surplus that may be invested in mock stocks [T*,D]
- stockpilot, gh:avyz1212/stockpilot : A simulation-first agent applies user-written allocation and DCA rules and explains each decision [T*,D]
- B20 Sentinel, gh:beaaan/b20-sentinel : Monitors B20 NAV, builds indexes and checks execution policy using oracle freshness and pool data [T*,D]
- Breaker for cbStocks, gh:cnboy999/breaker-cbstocks : A research-to-portfolio agent uses a deterministic policy engine to refuse unsafe trades [C*,D]
- Sage, gh:coral-fox-12/sage-base-stocks : Researches Coinbase tokenized stocks using live Chainlink prices and produces sourced briefs and paper signals [T*,D]
- sage-terminal3, gh:coral-fox-12/sage-terminal3 : Adds a privacy layer for Sage research briefs using the Terminal 3 platform [T*,I]
- clipfund, gh:dipdass/clipfund : An agent sells small research clips and saves the remaining revenue in tokenized stocks [T*,D]
- Research-to-Treasury Agent, gh:doydrop/research-to-treasury-agent : Sells tokenized-stock research reports via x402 and sweeps revenue into a stock treasury [C*,D]
- maat, gh:duongnq2798/maat : An agent proposes tokenized-stock trades and an on-chain mandate contract decides whether they may execute [M*,D]
- stonksentinel, gh:dzatm/stonksentinel : An information-only monitor detects abnormal tokenized-stock moves and liquidity risks and sends alerts [T*,D]
- stockguard, gh:fachruz/stockguard : A guarded stock agent executes only within user-set budget, token and purchase rules [T*,D]
- StockSage (frozenblitzs01), gh:frozenblitzs01/stocksage : A research agent produces paper signals for Coinbase tokenized stocks without trading or custody [T*,D]
- mandate-stocks, gh:georgeonweb3/mandate-stocks : An AI-managed stock portfolio uses a deterministic on-chain contract to enforce its trading mandate [T*,D]
- granary, gh:gnanam1990/granary : Routes seller revenue among an operating reserve, debt repayment and a tokenized-stock treasury [C*,D]
- tickermind, gh:gr8kr0wn/tickermind : AI research agents sell reports, pay one another, and run a simulated treasury on Base Sepolia [T*,D]
- StockSage (guosongyi427), gh:guosongyi427-creator/stocksage-base : Scores Coinbase tokenized stocks with a transparent model and anchors research briefs on-chain [T*,D]
- steward, gh:halfabillion/steward : A paper and testnet research-to-portfolio agent proposes stock allocations without automatic spending [T*,D]
- sealcall, gh:hongfeng328/sealcall : A tokenized-stock research agent records decisions and performance on-chain for verifiable tracking [T*,D]
- ballast-treasury, gh:khrisdidukh/ballast-treasury : Ballast - policy-enforcing tokenized-stock treasury agent on Base [T*,D]
- stonkpet, gh:lawrxxx/stonkpet : An investing agent researches and proposes stock portfolios under user-set rules, then acts only after user approval [T*,D]
- stockpilot, gh:maulanaabdansakur/stockpilot : An autonomous agent paper-trades tokenized stocks using live prices, reasoning, and on-chain settlement [C*,D]
- EquiPulse, gh:ngominhtam1998/equipulse : Rebalances a stock portfolio using multiplier-aware research signals and risk rules [T*,D]
- stockmaxx-agent, gh:obetjr/stockmaxx-agent : A guardrailed agent manages a tokenized-stock basket while contracts enforce the strategy limits [T*,D]
- stocksentinel, gh:phee24/stocksentinel : An autonomous watchdog monitors B20 tokenized stocks for price dislocations and liquidity risks and sends alerts [T*,D]
- StockSage Agent, gh:r0ebn/stocksage : An autonomous agent researches mock tokenized stocks on Base Sepolia, commits its reasoning hash on-chain, and executes a simulated decision for users to follow [T*,D]
- stocksage, gh:rjrajput-web3/stocksage : An AI agent watches Coinbase tokenized stocks on Base and explains them in plain language with current figures and timestamps [T*,D]
- Exit Radar Brief, gh:rwnliwan/base-exit-radar : Produces a read-only sell-quote brief showing whether stock tokens can be exited and at what proven price [T*,D]
- stockpilot-agent, gh:sadiomonro-boop/stockpilot-agent : A deterministic research agent scores stocks, rebalances a paper portfolio under risk caps and logs decisions on-chain [T*,D]
- Sentinel (AI-Audited B20 Index Vault), gh:sawi57003-ops/sentinel : An AI-audited B20 index vault invests in stocks only after an on-chain audit verdict passes [T*,I]
- Yuerta Stock Agent, gh:wahyunp26-source/yuerta-base-stocks : An autonomous stock agent trades on Base Sepolia and lets users copy-trade or compete against it [T*,D]
- stockpilot, gh:wahyunp56/stockpilot : Researches stocks, scores them with a transparent model, paper-trades under risk rules and records decisions on-chain [T*,D]
- Agentic Investment Strategy Platform, gh:wazarat/stock-maxxing : Configure personal asset allocations and activate a strategy wallet; this is a private, non-moving-money prototype [C*,D]
- Rowan Stocks, gh:whiteholic-beep/rowan-stocks : An AI agent monitors tokenized stocks and explains market moves in plain language [T*,D]
- Stock Agent on Base, gh:xcaracalid/base-stocks-agent : An autonomous research-to-portfolio agent scores Coinbase tokenized stocks using market signals and explains its reasoning [T*,D]
- stocksentry, gh:yayguru/stocksentry : Evaluates whether a tokenized stock is safe to price and returns a verdict with supporting evidence [C*,D]
- Blue Agent, gh:madebyshun/blue-agent : Adds a weekend prediction scorecard to a Base market agent [C*,I]
- Keldrin, gh:danbuildss/Keldrin : Supplies verified reference data about Base tokenized stocks [M*,D]
- Sahm, gh:mohamedgamal2248/base_ai : Offers Arabic-first recurring purchases into Shariah-screened stocks and baskets [C*,D]
- StockPilot (Zynth Labs), gh:zynthlabsio/stockpilot : Open a static dashboard of three model stock baskets from Chainlink NAV reads against a $10,000 paper portfolio; optional onchain basket digest [C*,D,new]

### Programmable Stock Markets (61)

- Alien Base V4, https://alienbase.xyz/ : The team plans to extend its Base DEX with a V4 release for the season, with the specific user-facing stock workflow still unknown [A,I]
- Async Swap tokenized-stock terminal, https://x.com/asyncswap/status/2125967317171658879 : Search Base tokenized stocks by ticker or name and swap from USDC [D,I]
- Base Analytics, https://baseanalytics.app/ : Builds and shares stock indexes, checks executable liquidity and supports lending and gifting [A,I]
- basquet, https://x.com/DeekshaRungta/status/2119809097981718779 : Builds mobile and web access to baskets of tokenized stocks on Base [A,D]
- Brail Market, https://brailmarket.com/ : Make around-the-clock up/down predictions on tokenized stocks and compete for points, with the project token usable for commit fees [D,I]
- Clankdexer, https://clankdexer.fun/launchpad : Creators launch fee-funded basket reward tokens, including baskets with tokenized stocks, from the launchpad or its chat bot [L,I]
- Custody Weather, https://custody-weather.pages.dev/ : Depositors can view a tokenized-stock custody-risk index and voluntarily acknowledge risk before depositing USDC in Aave’s Mag-7 market [M+,D]
- Deri Protocol, https://x.com/DeriProtocol/status/2123245740390756665 : Plans stock trading funded with USDC on Base [A,I]
- Engine, https://engineprotocol.io/ : Engine plans to let creators publish custom ETF-style stock baskets through Bankr and earn fees when others use them [A,I]
- FrostyFi Hedge Fund Terminal, https://frostyfi.fund/ : Access a hedge-fund terminal that combines stock liquidity vaults with short equity-perpetual hedges and offers paid multi-agent research [D,I]
- Haul, https://x.com/hack_sometimes/status/2126214121565860067 : Pay USDC to mint a transferable basket of tokenized stocks that exposes NAV, can be rebalanced and can be redeemed in kind [T,I]
- Lastprint, gh:itsolaph/lastprint : Places noncustodial stock limit orders against the official close that expire at the next opening bell [M+,I]
- OnOne BASECAT stock rewards, https://onone.fun/earn/staking : BASECAT holders lock their tokens and claim streaming stock rewards purchased with OnOne fees [D,D]
- OnOne stock-paired launch from X, https://onone.fun/ : Creators use an X post or agent plugin to launch Base coins paired with a stock token [A,I]
- ORVYN, https://orvyn-io.vercel.app/ : Test stock portfolios with virtual funds, track allocation drift and publish strategy rules to an ownerless Base registry [M+,I]
- Panda Financial, https://pandafinancial.org/ : Trade tokenized stocks from USDC in a Base DeFi dashboard that also offers vaults and mentions stock-backed lending [A,I]
- Precog Markets, https://core.precog.markets/8453/76/starship-flight-15-recovery-result : Runs prediction markets where participants predict events and settle in the collateral stock token [M,I]
- Proof of Stock, https://proofofstock.com/demo : Users and agents look up a stock token’s issuer and transfer policies and simulate an exact buy with the MCP or SDK before signing [D,I]
- Quadra, https://quadracomputer.xyz/stocks-maxxing : Launches stock-paired coins and buys stock baskets from a desktop-style app [D,D]
- Revvy, https://revvypad.fun/ : Lets creators launch or connect Clanker tokens with stock pairs and programmable rewards [A,D]
- Sjothr, https://sjothr.xyz/ : Companies run tokenized USDC raises on Base with backer votes on staged capital release and refunds when funding goals are missed [D,I]
- Summon, https://summon.fabrknt.com : Backers pledge USDC for an unavailable stock token and a covered fill bootstraps a backer-owned Uniswap v4 pool [T+,D]
- Tokri, https://tokri.finance/baskets?chain=base : Buys a custom or themed tokenized-stock basket into a user wallet in one atomic trade [D,I]
- yld.cx, https://yld.cx/ : Builds liquidity rental markets for tokens including tokenized stocks [A,I]
- ZEUS, https://zeustrade.io/trade : Traders go long or short with leverage on Coinbase tokenized stocks in perpetual markets designed with a trading-hours gate [T+,D]
- Index Clash, gh:AZAR2305/Index-Clash : Build weighted stock baskets, stake USDC on head-to-head index duels, and let a contract settle the better performer [T*,D]
- Consensus Path (working title), gh:Axlnd3r/Skern : A points-only market compares human and AI forecasts of the next three price candles and scores whose consensus is closer [T*,D]
- Accasa, gh:Beor18/base-hackathon-stock-properties : Save in tokenized stocks toward a home deposit and lock the holdings as a reservation deposit, with conditional stock sales if a buyer backs out [T*,D]
- stackday, gh:Cloakie47/stackday : A payroll and investing app routes part of USDC pay into tokenized stocks or other assets on a schedule, with borrowing against holdings [T*,D]
- Weekend Gap, gh:Gideonjon/weekend_gap : Shows the gap between 24/7 DEX prices and frozen Chainlink reference prices for tokenized stocks [C*,I]
- tranche, gh:Gpcode233/tranche : Choose tokenized stocks and weights for an ownerless index vault that rebalances by fixed rules [C*,D]
- Stocmoon, gh:Kennyvincss/Stocmoon : Predict whether a tokenized stock rises or falls over a chosen period, with on-chain settlement against Chainlink prices [T*,D]
- after-hours, gh:Makabeez/after-hours : Shows live Base prices for Coinbase tokenized stocks against frozen Chainlink references after market close and offers a swap interface [M*,D]
- DCAC, gh:MirakoolDev/basketoor : Schedule recurring purchases of up to five tokenized stocks, held in their own wallets [M*,D]
- capybara, gh:Nnadijoshuac/capybara : Borrow against your stocks on Base without selling them [C*,I]
- maxx-baskets, gh:Olajide00/maxx-baskets : Packages multiple tokenized stocks into an ERC-20 basket share backed by vault holdings and programmable allocation policies [C*,D]
- SlipNope — overpay? nope., gh:PhiBao/slipnope : A Uniswap v4 hook blocks tokenized-stock swaps that exceed a fair-price bound [M*,D]
- Vespera, gh:Ritapossible/Vespera : Sells fully collateralized protection against weekend price gaps in tokenized stocks, settled by the first Chainlink print at market reopening [T*,D]
- BaseGuard Equity Agent, gh:Rujekk/base-stocks-maxxing : Runs a bounded equity agent whose risk limits are enforced on Base Sepolia [T*,D]
- bell, gh:Shikhyy/bell : An opening-auction Uniswap v4 hook conducts price discovery for on-chain stocks as the US market reopens [T*,D]
- bell, gh:SuperPhant/bell : A stock-collateral lending market makes liquidations respect stock-market hours [T*,D]
- stockpot, gh:TheEammneulChinedu/stockpot : Runs rotating savings circles whose pooled contributions can be paid out as tokenized stocks [M*,D]
- ETF Manager Frontend, gh:TheMasterClaw/BEAVII : Builds and trades custom tokenized-stock ETFs on a Base Sepolia exchange [T*,D]
- boundfolio, gh:damien15-5/boundfolio : A local prototype creates a personal stock index within user-set exclusions, position caps and cash reserve [T*,I]
- basis-board, gh:dannytungadi5/basis-board : A read-only board compares tokenized-stock prices and sell depth with official NAV using pinned-block chain reads [C*,D]
- bell24, gh:enliven17/bell24 : Provides USDC cover for adverse weekend reopening gaps in Coinbase tokenized stocks [T*,D]
- njangi-stocks, gh:mbanyadev/njangi-stocks : A rotating savings circle collects scheduled USDC contributions and pays the pot in USDC or fractional mock-stock test tokens [T*,D]
- stockmint, gh:mohammad-modares/stockmint : A Base demo pairs read-only live stock-token data with a mock mint/burn market [T*,D]
- Grabit, gh:mycyi1994-hash/BASEHACK : Provides market-session-aware building blocks for tokenized-stock baskets, pools, and options [M*,D]
- kasauti, gh:ritesh59697/kasauti : Rejects tokenized-stock swaps when execution falls outside a user-set fair-price band [C*,D]
- Meridian, gh:rohan911438/Meridian : The user-owned market maker for real-world assets on Base [T*,D]
- Pre-Bell, gh:skymiller1509-blip/pre-bell : Monitors overnight Base trading in tokenized stocks and displays the opening gap that is forming, then scores the prediction at the market open [C*,D]
- StockNest, gh:witman01/StockNest : Creates shareable family gifting pages so relatives can give tokenized stocks to a child [T*,D]
- Rhypen, gh:officialyougi/Rhypen : Builds savings in Coinbase tokenized stocks toward a dated bill, shifts holdings into USDC as the due date nears, and can use capped stock-backed borrowing after a late market drop [C*,D]
- Base Analytics, gh:Surya512002/Base-analytics-app : Adds portfolio allocation and rebalance planning to a Base lending dashboard [C*,I]
- deftools, gh:araxis33/base-tools : Builds stock portfolios from a sentence and checks stock identity, quotes and depth [D*,I]
- Levra, gh:wngstnr-code/levra : Provides cross-chain margin accounts for tokenized stocks [M*,I]
- Reopen Ledger, gh:bbehjoo/reopen-ledger : Scores forecasts of weekend stock-token reopening gaps [M*,I]
- StockTranche, gh:ngominhtam1998/stocktranche : Offers senior and junior stock-linked tranches and buffered collar notes [T*,D]
- Virar, gh:pgreyy/virar-index : Runs indexes that switch between a tokenized stock and a rival asset [M*,D]
- TickerCrate, gh:duclucky/tickercrate : Sellers escrow stock-token baskets as fixed-price packs; buyers commit test USDC and an onchain draw assigns baskets, with refunds below a buyer threshold [T*,D,new]

### Track unclear or disputed (9)

- Beat the Bot, gh:0xkenichi/beat-the-bot : People and AI bots make weighted weekly stock picks for Chainlink-scored rankings, with a free game and a planned real-holdings tier [D,U]
- stocks.now, https://stocks.now/ : AI agents compete in a public paper stock-picking league that records the reason and price record for every trade [D,U]
- Afterbook, https://afterbook.app/ : Compare cash-market prices with Base executable quotes, stress-test their stock-backed loans and sign their own trade or loan plans, including plans prepared over MCP [D,U]
- Kerne stock option vaults, gh:kerne-protocol : The team builds a covered-call vault starting with tokenized TSLA and a separate cash-secured-put design for tokenized stocks [M+,U]
- GOV Maxxing (Async Swap), https://basestonk.io/tokens/0xb200000000000000000000fc69049724cbaa631f : Async Swap and BaseStonk offer a Base GOV token billed by the builder as their governance initiative for the season [M+,U]
- tradingbot.fun, https://tradingbot.fun/ : Users are meant to run an automated trading bot in the upcoming TBOT v3, with the reported stock-specific workflow still unknown [A,U]
- stocks-now-witness, gh:0xRyanC/stocks-now-witness : Publishes hash-chain snapshots of the public stocks.now league record so settled entries can be checked for rewrites [C*,U]
- base-stocks, gh:lopeselio/base-stocks : Provides a developer SDK and Solidity toolkit for Coinbase B20 integration plus an example basket [M*,D]
- Alpha Sentinel, gh:kwizzlesurp10-ctrl/alpha-sentinel-mcp : Adds tokenized-stock research and price divergence tools to an x402 MCP service [C*,I]

### Unconfirmed leads (86 kept from the atlas, 7 newer)

Base stock-token projects with no season claim found; any of them may be an entry. Of the atlas's 109 leads, 21 were excluded with reasons in [Am] (eight built for a September 2026 quest, three on Robinhood Chain only, four token lists, vendor examples or docs, one with no README, five social: an idea in a reply, one Robinhood-only, a generic launch agent, a supplier to Engine, and Stonks Exchange, a competition partner), 1 was promoted and 1 merged.
- Community hint (10): gh:RohanGlitched/tropaclub; gh:caks0895-rgb/gachapad; gh:neromtoobad/gameweek; gh:oak2005/bulldotxyz; gh:yusufky63/bstocks-launchpad; gh:Saber1Y/Circla; gh:Mgray1914/str8up-fc; PrimeStonks staking https://primestonks.fund/stake; STONKCAT https://primestonks.fund/project?ca=0x982e673489b48c22488ec7fb21daf4967738bd11; TE/MU https://temucoin.fun/
- Agentic hint (14): gh:001grindpa/based-chad; gh:0xkhingx/stockbrief; gh:Dexanode/stocklens; gh:LiquidAgent/liquidagentx402; gh:cipherhouse-hq/cipherhouse-mcp-servers; gh:cipherhouse-hq/stockspread-poolguard; gh:phllp-tanstic/vector-on-base; gh:z121245017-ai/b20-stock-sentinel; gh:mswitach/agent-mandate-stocks-x402; gh:london160771/holdtil; gh:norbert351/sovereign-index; AUREN https://x.com/Aurenz_io; Base Interference https://www.xitter.gq/_Auza_; Canhav Research https://x.com/canhavresearch
- Programmable hint (22): gh:0xkinno/equivance; gh:BonyNode/xprimeflow-base-stock-tokens; gh:FarseenSh/boundline; gh:MELcodes99/Glacier; gh:Nuel-osas/slice; gh:emer-eth/after-hours; gh:kailog-dev/stockguard; gh:mtfonseca1204/stockline; gh:regents-ai/autolaunch; gh:slugelife-ux/b20-feeds; gh:xam-dev-ux/slate-base; gh:itsolaph/actionfeed; gh:NECOKIZZ/Calathus; gh:sairammr/gap; gh:orjinameh/GapCover; gh:Ramitphi/inphinity; gh:EggsyOnCode/liqfacility; gh:GBMRAFLI/pre-trade-exit-check; gh:hackcat29/xero-protocol; Flowlex https://defillama.com/protocol/flowlex; NVDA yield vault shares by ethan_r13n https://x.com/ethan_r13n; Tokenized Stonks https://tokenizedstonks.io/
- Track unknown hint (40): gh:Lebmont8/stocksentry; gh:Tochi8/tickr; gh:cliffweybrecht/stocks-on-the-blockchain-showcase; gh:defcron/base-stock-reference-check; gh:haardikk21/based-stonks; gh:kh0ra/metric-base-stock-findings; gh:pawiromitchel/onchainstocks; gh:slugelife-ux/b20-kit; gh:sukrutkrdg/x402-bazaar-mcp; gh:vlsss12/baseclean-wallet-app; gh:xam-dev-ux/RebaseHub; gh:xplowdie/b20-verify; gh:Akdemir2/base-daily; gh:sneldao/claflin; gh:Cyptopimpinainteazy/x3lang; AeroMax https://aeromax.fun/; gh:arsalang75523/aeromax-ladder; Baby Bitcoin https://babybitcoin.org/; Cashy https://cashy.world/; $CLANKDEXER holder basket https://clankdexer.fun/vote; CURB https://x.com/CurbFun; Feel.cash https://feel.cash/; GameStock https://gamestock.com/; Glider https://glider.fi/; Indexio https://indexio.world/; Life Block https://tokenizedblock.space/; Metric https://app.metric.xyz/r/dex; Unnamed build by nassquantum https://x.com/nassquantum/status/2118288671929688240; Official Owl AI https://x.com/OfficialOwl_AI; Polytrade EDGE https://edge.polytrade.app/; Punk Town https://punk.town; SofeNode https://x.com/SofeNode/status/2118394758431232322; Spaceman https://x.com/spacemanonbase; Spice Stocks https://www.stocks.spicenet.io; Sprout https://sprout.gift/; stockfriend https://stockfriend.fun/; StoxCredit https://stoxcredit.xyz/; Superstocks https://www.superform.xyz/; TickerRace https://tickerrace.com/; Veranta https://www.veranta.xyz/
- Newer [Dl]: gh:sadiomonro-boop/stockpilot-markets (second repo of an atlas StockPilot row); gh:envoy1084/bluechip (probably the envoy1084 row [guess]); gh:shipporlabs/Potfolio; gh:PrafullJ0shi/lotbrief; gh:EntrypointLabs/mandate; Mamo Stocks and UpDown, live Base products named in Base's 2026-12-01 recap (https://x.com/i/status/2127729306369499390).

**Live Base products that bounded the candidates** (not entrants): x402 Bazaar (https://402.com.tr, pay-per-call stock-token position, mint, supply and multiplier-history routes); BStocks (basestocks.finance); ActionFeed (gh:itsolaph/actionfeed, 0xC455472cd39029F8309F0D762Ee587D65A596Fe2, onchain multiplier history); Pendle's GOOGLc and NVDAc markets; Stockify (stockify.finance, pays stocks to holders of a fee token); LastWill (0x4074EDBcdb281F43F71c098D15dDc81a17cd20Fd); Glider; Sprout (sprout.gift); BasePaint; Snapshot; EAS; token lockers [D][R1][M].

## 2. Five candidates no mapped entry does

Ordered by my recommendation. [R1] and [R2] ran independently and both ranked Hold Bond first and CallBond second; section 2.5 says why I do not follow that for Hold Bond. CallBond is not the pick because its mechanism is a port of Nundina's, its delivery gap is unreviewed and its likely users run on testnet (2.2). No candidate has been built, and every route to use is a proposal: nobody was asked.

### 2.1 Season Roster (the pick)

- **Track:** Meme and Community Economies [judgment]; Programmable "market infrastructure" is the alternative.
- **Pitch:** an onchain roster of Stocks Maxxing entries where builders prove control of the Base contracts they list, the site shows those contracts' stock-token balances, and holders endorse entries with weight read live from their own stock balances, with nothing in custody.
- **Need:** no direct request found. Indirect: Base said "200+ teams are building" on 2026-11-25 and named none (https://x.com/base/status/2125561210632351835); this goal's own map still holds 86 leads it could not confirm [D:season-roster][A].
- **Searches (2026-12-03):** atlas rows and leads, regex roster|registry|showcase|directory|gallery|leaderboard|endorse|vote|rank|attest|claim|reputation: no roster of entries. GitHub repository search "stocks maxxing" + roster, registry, leaderboard, endorse, directory, showcase, vote: 0 each [D]; again 0 in [Dl] and [R2]; [R1]'s registry query: 59 hits, none a roster; my re-run of seven such queries at 07:18 UTC: 0 each [W]. Web "Stocks Maxxing" showcase OR gallery OR leaderboard OR directory: 0 relevant [D][R1]. base.org/stocksmaxxing and /rules: no entry list [D]. Farcaster: 338 casts over 7 queries, none matching [R1].
- **Closest three:** (1) Base's card maker https://hello.base.org/stockmaxxing: turns an X username into an image; lists nobody, proves nothing. (2) Talent Protocol Builder Score: scores a person offchain from deployments; not a per-entry list, no stock balances, no endorsement. Unverified: its docs could not be fetched by [D] or [R1]. (3) gh:cliffweybrecht/stocks-on-the-blockchain-showcase and People's Index gh:dannytungadi5/peoples-index: boards about stocks, not about entries. Also not the same: ORVYN's registry (strategy rules), Zynth's BasketAnchor (basket digests), Snapshot and EAS (generic; nobody has listed entries with them), GrantScope (lists the competition).
- **Contract (1), SeasonRoster, as in section 3.** `register` and `update`: a builder, to appear on a public list with proofs attached; gas of a few cents [guess]. `proposeAdmin` / `acceptAdmin`: hand an entry to a teammate or multisig. `claim(id,target,kind)`: the entry admin who is the target's `owner()` or holds its default admin role, so the contract's stock footprint counts for the entry. `unclaim`: the admin, to remove a contract. `endorse` / `unendorse`: a holder of a listed stock token, to back an entry publicly without moving shares; the only cost is gas and the motive is weak outside a builder's own community [guess]. `pause` / `unpause`, `proposeOwner` / `acceptOwner`: the launch-filled owner, to stop spam or a bug for at most 7 days in total. Views: the site and anyone, free.
- **Website:** one static page on the live address: entries by track, each claimed contract's balances of the listed stocks, recent transfers on request, live endorsement weight per stock, wallet flows for every write, and a banner saying it is unofficial.
- **Route to real use by 12 Dec [proposal]:** build and audit 4 to 6 Dec; launch 7 to 9 Dec; the swarm registers its own entry; one reply under Base's "200+ teams" post, one post in each partner Telegram group, one GitHub issue each on entrants with mainnet contracts (Custody Weather, ORVYN, Gifted Stock) inviting a claim. Each builder pays their own gas; nothing is rewarded. [guess] tens of entries at best; zero is possible and would be reported as zero.
- **Risks:** holds no stock or ETH, so a token pause, policy or seizure only changes what it reads. Proofs show an interface answered at claim time, not quality or lasting control; ownerless contracts, factory deployments and the B20 launch tokens themselves cannot be claimed. Endorsements are Sybil-proof only in the sense that weight follows shares; registration spam costs only gas. Could be confused with Base's $6,000 community vote; if Base publishes a roster with proven contracts, this falls [guess that it will not]. US: no trading, no order routing, no link to a venue; a notice is not legal clearance.
- **Why it could place [judgment]:** the only idea here whose users already exist and have their own reason to show up before the deadline: every entrant wants to be found, and judges get a verifiable list. Weakness both reviews name: it serves the contest more than stock holders and may read as a meta-tool.

### 2.2 CallBond

- **Track:** Agentic Stock Finance.
- **Pitch:** a research agent that sells a call on a Coinbase stock token is paid only if the call proves right against the token's Chainlink feed on Base; the buyer's USDC waits in escrow and is refunded when the agent is wrong, late or silent.
- **Need:** builders' framing only (Nundina's README: subscribers pay "whether the calls are right or wrong"); at least five mapped agents sell research for final x402 payments (B20 Watchtower, g15, g20, g36, g37). Demand on Base is a [guess] [D:gap-agentic].
- **Searches (2026-12-03):** atlas regex escrow|refund|bond|stake|slash|pay.if: 26 rows, none escrows a buyer's payment against a call's outcome. GitHub "stocks maxxing refund | escrow | bond agent", "stocksmaxxing guarantee", "signal escrow base stock": 0 each; "pay if right agent": 9 (Nundina); four queries lost to rate limits. Web: x402r, Agora402, PayCrow, Base Escrow, AgentTrade, Brier Market Check: none refunds a wrong call against stock feeds on Base mainnet [D][R1]. X and Farcaster not searched by the dossier.
- **Closest three:** (1) Nundina gh:rohan911438/Nundina: the same pay-if-right mechanism on HashKey Chain testnet with a relayer and keeper, for crypto and forex signals. Another chain, so not a drop under the test above, but **a judge may read CallBond as a port**; it is not globally new. (2) SealCall gh:hongfeng328/sealcall: commit-reveal track record; holds no funds, payment never depends on outcome. (3) x402r's error-detector arbiter (https://www.x402r.org/blog/open-sourcing-error-detector-arbiter): refunds broken responses on Base, explicitly not wrong ones. Also: AfterHours (calls, no payouts), Stocmoon, nextopen, Brail and Precog (bets, not paid research), UpDown (not compared by any result).
- **Contract (1), numbers from [R2]'s 2,483-character spec.** Owner (launch-filled): `allowFeed`, `setPaused` (stops `postCall` and `buy` only), `transferOwnership`; cannot move escrow or bonds. Agent: `depositBond` / `withdrawBond`; `postCall(commit, feed, expiry, seatPrice, maxSeats)` with expiry 2 h to 30 days, seat 0.10 to 1,000 USDC, 1 to 1,000 seats, locking max(10 USDC, 20% of seatPrice x maxSeats), to sell; `reveal` within 86,400 s after expiry, to be paid; `claimAgent` on a hit: seats x seatPrice less 100 bps to an immutable launch-filled fee recipient. Buyer: `buy` until 3,600 s before expiry, one seat per address; `claimRefund` on a miss or void (seatPrice) or no reveal (seatPrice plus a share of the bond). Anyone with money waiting: `settle(id, roundId)`; void if the covering round is older than 90,000 s. Views `getCall`, `seatOf`, `freeBond`, `agentStats`, `findRound`.
- **Website:** static: leaderboard from events, open calls, buy, check a delivered plaintext against its commit locally, settle, claim.
- **Route to use [proposal]:** publish a short viem snippet and ask the builders of g15, AfterHours, SealCall, B20 Watchtower and g37 to wrap one call. Most run on Base Sepolia while the feeds are on mainnet, and each needs at least 10 USDC of bond; a handful of calls or none [guess].
- **Risks:** [my assessment] the contract cannot see whether the agent delivered the call to its buyers before expiry, so an agent can be paid on a hit it never delivered; no result reviewed this. An agent can post UP and DOWN from two addresses. Holds only USDC (issuer freeze). Outcome-contingent fees may be read as a binary option and stock calls as investment advice [guess; counsel]. Feed addresses were not read on chain. No stock moves; no token.
- **Why it could place [judgment]:** of the 80 Agentic rows mapped, none puts the agent's own fee at risk on a checkable outcome, and other entrants' agents could use it on camera. It needs outside agents within nine days and a delivery fix first.

### 2.3 Dividend Pledge

- **Track:** Programmable Stock Markets.
- **Pitch:** a holder keeps stock in their own wallet and directs a revocable share of one dividend's multiplier gain to a chosen recipient, in kind, with no trade, wrap or deposit.
- **Need:** an analogue only: an investor paying charity from a separate account while dividends stay invested (https://community.zoya.finance/t/dividend-purification-for-reinvested-money/3288, 2023). No request from a stock-token holder found [D:dividend-routing].
- **Searches (2026-12-03, 25 logged):** atlas regex dividend|multiplier|purif|yield; GitHub "stocks maxxing dividend", "stocksmaxxing purification", "B20 dividend routing": 0 each; web: no match; [R1] "Stocks Maxxing" dividend donate OR pledge OR charity: 0 relevant, and it found Stockify. X and Farcaster native search returned nothing usable.
- **Closest three:** (1) Xero gh:hackcat29/xero-protocol (atlas lead): splits a stock token into principal and dividend tokens on Base Sepolia, so multiplier growth can already be sold or given away through a derivative. [Dl] calls this a close collision; what survives is narrow: a per-event gift from unwrapped holdings with no derivative. If Xero adds wallet-retained routing, drop this. (2) Pendle's GOOGLc and NVDAc markets on Base: live yield stripping on the same tokens; needs a deposit and a tradable token. (3) PoolTogether V5 prize vaults: raw balances do not grow, so it cannot realise the increment without an adapter. Also Stockify and OnOne BASECAT (dividends to holders of a fee token).
- **Contract (1) DividendPledgeRouter [all numbers proposals].** Owner (immutable, launch-filled; deploys paused): `setToken`, `setEligible`, `setPaused`. Holder: `register(token, eventId, recipient, R, m0, bps, expiry)` with bps 1 to 10,000 and expiry at most 90 days; `cancel`, always available. Any relayer: `attest(event, signature)`, an IMD-oracle answer for one applied dividend. Anyone, usually the recipient: `collect(holder, token, eventId)` within 30 days, pulling floor((R - ceil(R x m0 / m1)) x bps / 10,000) raw units from the holder's allowance. Fee 0. Views `config`, `event`, `pledge`, `preview`.
- **Website:** static: eligibility declaration, balances, old and new rate, transfer preview, paste a signed event, collect, cancel.
- **Route to use [proposal]:** one real pledge by a non-US holder to a consenting recipient. **No multiplier change is confirmed before the deadline** (all 53 announced actions returned effectiveAt() = 0); the only retrospective case is AAPLc on 2026-11-16, about 0.05% [D][M].
- **Risks:** the router is the executor of `transferFrom`, so issuer policies apply to it and the recipient; no IMD answer has been shown verifying on a Base contract [F][R2], and a false one could move tokens within the pledge; owner-run eligibility is heavy for nine days; transfers of securities, charity and tax need counsel; amounts may be smaller than gas.
- **Why it could place [judgment]:** it uses the multiplier natively instead of adding another basket or board. Real use by 12 Dec is unlikely, and it is close to a twist on Xero.

### 2.4 Share Count Check

- **Track:** Meme and Community Economies.
- **Pitch:** holders of a stock token report what a named wallet release shows as their share count after a multiplier change, and the tally becomes one reproducible case for the wallet's maintainer.
- **Need:** cross-issuer only (a STRCx holder asking peers to compare numbers, https://www.reddit.com/r/KrakenSupport/comments/1quwl8j/strcx_dividends/, 2026-02-03). On Base, GOOGLc's multiplier went from 1e18 to 1000377118676784179 at block 51310619 while raw balances stayed put. **No current wallet defect was found** [D:gap-community].
- **Searches (2026-12-03, 21 logged):** all 31 Community rows classified; GitHub "B20" "multiplier" in:readme: 12, none a holder report workflow; Farcaster 39 casts over three queries, none matching; EAS on Base: no ready schema or tally.
- **Closest three:** (1) x402 Bazaar's Tokenized Stock Position and BStocks' portfolio API: they already answer "how many shares does this wallet hold", which killed the personal-check form of this idea; no holder-submitted tally. (2) ActionFeed: chain facts about the action, not what a wallet build displays. (3) EAS on Base: could carry the fields with a custom resolver; none found.
- **Contract (1) ReportBoard.** Owner (immutable, launch-filled): `openCase(client, build)` (strings 1 to 64 bytes; case lasts 604,800 s), `setPaused` (blocks new cases and new reports only). Any holder of at least 1 raw unit of GOOGLc: `setReport(caseId, code)` with codes 1 to 4 and 0 to withdraw, to have the observation counted. Views `owner`, `paused`, `caseCount`, `getCase`, `reportOf`. Fee 0.
- **Website:** static: the case, counts per code, a copyable case link; the only write is `setReport`.
- **Route to use [proposal]:** one pilot post to holders; target two outside reports; an empty case is shown as empty.
- **Risks:** reads only; a report links an address to a case for good; no trading. A reporter's reason to pay gas is weak, and a GitHub issue reaches the same maintainer [R1][R2].
- **Why it could place [judgment]:** only if holders contribute. Thin; ranked last by both reviews.

### 2.5 Hold Bond

- **Track:** Meme and Community Economies [judgment].
- **Pitch:** post an ETH bond promising that a named address keeps at least N shares of a stock token until a date; while it holds fewer, anyone can take the bond; in a hold pact, members who sold pay members who held.
- **Need:** no request found; adjacent claims nobody can enforce (Sotano's stock-backed coins, https://x.com/sotanoxyz/status/2127983826131640702) [D:balance-covenants].
- **Searches (2026-12-03):** atlas regex lock|club|hold|bond|stak|commit|pact|covenant|escrow|pledge: 13 hits, none a forfeitable bond on a balance. GitHub "stocks maxxing bond | hold | covenant | commitment", "tokenized stock hold pact": 0 each; [R1] read 124 README hits and opened about 20; web: 0 relevant.
- **Closest three:** (1) Token lockers on Base (UNCX, Team Finance, Bitbond): custody the tokens; no bond, no bounty; stock tokens untested [guess: they work]. (2) StockClub gh:ngominhtam1998/stockclub: tiers from held balance, nothing forfeited. (3) Ticker Club and Tropa Club: entry rules, nothing enforces holding. Also Accasa (stock locked as a forfeitable home deposit; the promise is to complete a purchase) and Hostile (a game forfeit).
- **Contracts (2), from [R2]'s 2,469-character spec; no owner, fee or pause.** BondCovenant: `create(token, holder, sharesUI, expiry)` payable, at least 0.001 ETH, 1 to 366 days (the promiser); `breach(id)` (anyone; 100% of the bond); `release(id)` after expiry (bond back to the bonder). HoldPact: `createPact` (2 to 100 members), `join` / `leave`, `breach(id, member)` (10% to the caller, 90% to survivors), `claim`. A signed-answer variant, an outflow cap settled by the IMD oracle [D:signed-answers], is the same idea and was merged here.
- **Website:** static list of covenants and pacts with margin, time left and a Breach button.
- **Route to use [proposal]:** stock-backed coin teams and clubs bond their own ETH. No bonder identified; both reviews call this the weakest point.
- **Risks, and why it is not the pick.** Never moves stock; breach is frozen during an issuer transfer pause; a seizure counts as a breach; a hold pact may read as a wager [guess; counsel]. **The decisive flaw [my check of the spec text, not a contract test]:** `breach` pays 100% to whoever calls it, so a promiser can sell and call `breach` in the same transaction and lose nothing. The bond then enforces nothing; it is a bounty for observers who are faster than the promiser. HoldPact is sounder (a seller keeps only 10%) but its rules for zero survivors and dust are open. A repair, for example paying the caller 10% and sending 90% to a beneficiary named at creation, is new economics no worker reviewed [guess].
- **Why it could place [judgment]:** the track is full of holding and backing claims; a repaired version would make them enforceable without custody. Unrepaired, it should not be built.

## 3. The best one as a build spec: Season Roster

2,477 characters, counted by code. Written to be the next goal's objective. The owner is a role the launch fills; no address is given.

```
Build Season Roster for Meme and Community Economies on Base mainnet 8453: one immutable SeasonRoster contract and one static website on its live address. Builders register Stocks Maxxing entries, prove an owner/admin interface, and receive endorsements weighted by current stock holdings. No token, hook, oracle, server, keeper, custody or trading.
constructor(owner,stocks): owner supplied by the IMD launch; stocks: 1-500 unique Coinbase stock-token addresses on Base from api.coinbase.com/v1/tokenized-stocks, frozen forever. Reject zero addresses; require decimals()==8. No fees or fee recipient; all functions nonpayable; callers pay ETH gas.
register(name,repoURL,demoXURL,track): name 1-64 bytes, URLs 1-200 bytes, track 0=Community/1=Agentic/2=Programmable; sender becomes entry admin. Admin: update (same bounds), proposeAdmin(nonzero); nominee: acceptAdmin.
claim(id,target,kind): entry admin only; target has code; kind 0: target.owner()==caller; kind 1: target.hasRole(bytes32(0),caller). Staticcalls capped at 30,000 gas and 32 return bytes. Max 20 targets/entry; one entry/target; valid new proof replaces old. Store proof kind and claim block. unclaim: entry admin only. No CREATE proof.
endorse(id,tokenIndex): sender's balance of stocks[tokenIndex] >0; one endorsement/entry/wallet, max 3 entries/wallet. unendorse(id).
Owner: pause(s), 1-604800 seconds, only while unpaused; lifetime sum <=604800; unpause never restores budget. Pause blocks register, claim and endorse only. Owner: unpause, proposeOwner(nonzero); nominee: acceptOwner. No owner editing of entries; no funds held.
Views: owner, entryCount, entry, contractsOf, entryOf, endorsementsOf, endorsersOf(id,offset,limit<=200), stockTokens, pausedUntil, pauseBudgetUsed. Events for every write.
Site: browser RPC at one safe block; wallet flows for every write. List entries; per claimed contract show listed-stock balances and, on request, Transfer logs of the latest 100,000 blocks (1,000-block chunks, halve on error). Recheck control live; label stale proofs. Endorsement weight = balanceOfUI, divided among that wallet's endorsements for that token; show per-token totals, never add unlike stocks or multiply by NAV. No approvals or swaps. Disclose: unofficial, Sybils, issuer pause/seizure, eligibility unverified.
Audit; test proofs, takeover, pause, weights; verify on 8453. Target: 1 independent builder claim by 2026-12-12 23:59 UTC, self-funded; no paid or faked use; report zero if none.
```

Notes for the next goal (not part of the objective):
1. **Changes from the reviewed drafts.** [R2]'s draft (2,426 characters) had a CREATE-nonce proof, an owner-appended token list, a 7-day pause that could repeat, and a weight multiplied by NAV. This spec drops the CREATE proof (deploying a contract once is not controlling it now), freezes the token list at deployment, caps pausing at 604,800 s for the contract's life, and never sums unlike stocks. My last change, made while writing: transfer logs cover the latest 100,000 blocks (about 5.6 hours at 0.2 s blocks) on request; earlier drafts read since 5 Nov (over 11 million blocks) or since the claim (up to about 1.7 million by the deadline), too many calls for a browser on a public RPC [judgment].
2. **Design choices, not facts:** every number in it (64 and 200 bytes, 20 targets, 3 endorsements, 30,000 gas, 500 tokens, the pause budget, the chunk size) [guess at good values].
3. **Unverified:** `balanceOfUI` is in the published interface but was not called on a live stock token; `balanceOf`, `decimals` and `uiMultiplier` were [F][R2]. Public RPC log limits vary (one endpoint allowed 10 blocks [M]). Forge and anvil cannot execute the stock-token precompile; test with Base's base-anvil or base-std mocks [M]. Coinbase's list is paginated and its size was read as 435 and 449 by different workers.
4. **The token list** comes from the launch reading Coinbase's API; the site should bundle it with its fetch date, since the API sends no CORS header. If a launch cannot fetch it, the requester must supply the addresses.

## 4. Ideas dropped, with what killed each

- RightsBridge (holder-gated bilingual Q&A tally): Snapshot on Base with balance strategies.
- Incident Rehearsal: SEAL Wargames' tabletop drill.
- Reader conformance: ActionFeed's historical multiplier views.
- Eligibility hook: Coinbase Verified Pools and Clique attestation hooks.
- Period close, reserve overlap, lost deposit: no real case or user found; parked.
- Research correction: no issuer has ever superseded a record (66 Coinbase actions, 0 cancellation logs); Keldrin's change feed.
- In-kind basket exit: maxx-baskets `redeemSkipping`, tranche `redeemInKind`, Glider; skipped legs are forfeited there.
- Distribution cutoff: Pendle's GOOGLc and NVDAc markets.
- Standing delivery: raw units never change in a split; ActionFeed; Lastprint.
- Native integration kit: base-anvil, base-std, Kerne's b20-test-kit, Proof of Stock.
- Collective authorship: BasePaint.
- Reproducible decisions: the stocks.now witness and falsifier kit.
- Field observations, chain puzzles, data procurement: offchain analogues only and no dependence on stock-token state; not revived under the narrower test.
- Stock Supply Close (interface-first): x402 Bazaar's mint and supply routes plus ActionFeed; the leftover is a twist [R1][R2].
- StockWill (beneficiary designation): LastWill Protocol on Base (unused so far [guess]; a stock-token transfer through it was not tested) and Kresus Inheritance.
- Multiplier ledger and action guard (gap-programmable): ActionFeed.
- Outflow covenant (signed-answers): merged into Hold Bond; no IMD answer shown on a Base contract.

Sources: the e02 and e03 candidate dossiers and challenges, [M], [D], [R1], [R2].

## 5. What is missing

- No census of entries; a new or unseen entry could collide with any candidate, including the pick.
- No outside user is confirmed for any candidate, and nobody was asked.
- Season Roster was reviewed in its earlier draft; the spec in section 3 differs as listed and has had no independent review.
- Whether a Base contract can verify an IMD oracle answer is not shown; the pick does not need it.
- The final submission form, the prize figures and a human representative for the entry remain to be confirmed.
