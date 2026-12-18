# ETHGlobal Agentic Markets | Project report

**595 public listings · 3–10 December 2026 · Snapshot taken 19 December 2026**

[ETHGlobal event overview](https://ethglobal.com/events/agenticmarkets) · [Filtered showcase](https://ethglobal.com/showcase?events=agenticmarkets) · [Coverage and sources](#coverage-and-sources) · [Open questions](#open-questions)

The largest group in this review was **trading and liquidity** (114 listings), closely followed by **services and marketplaces** (103). Together they account for 217 of 595 listings, or 36.5%. A further 87 made controls on delegated authority their main product. These are my classifications. ETHGlobal describes an asynchronous hackathon that also allowed extensions to existing work. A listing can therefore describe a larger product than the part built during the event.

**The most useful distinction for comparing projects is who decides when money moves.** For example, [tradynt](https://ethglobal.com/showcase/tradynt-qvtka) leaves each trade to a human signer, [L3ash](https://ethglobal.com/showcase/l3ash-269w4) describes automatic execution within limits and [Crash Test](https://ethglobal.com/showcase/crash-test-gd9xs) adds a period in which outsiders can question the information behind a trade. Each approach answers a different question about delegation.

## Guide to all 595 projects

Choose a section below or search by project name. Each entry links to its ETHGlobal profile and the first listing page where it appeared. Names follow the showcase, including unusual capitalization. The summaries describe proposals and team claims. They do not establish that the software works, is safe, has customers or earned money.

| Section | Listings | Share | Main purpose used to classify entries |
|---|---:|---:|---|
| [Trading and liquidity](#trading-and-liquidity) | 114 | 19.2% | Executing orders, making markets, managing liquidity or trading predictions |
| [Services and marketplaces](#services-and-marketplaces) | 103 | 17.3% | Selling work, data or compute, matching buyers, or checking delivery for payment |
| [Delegation and controls](#delegation-and-controls) | 87 | 14.6% | Constraining authority, reviewing proposed actions or protecting custody |
| [Treasury, credit and insurance](#treasury-credit-and-insurance) | 83 | 13.9% | Managing assets, financing obligations, protecting loans or underwriting losses |
| [Industry and consumer applications](#industry-and-consumer-applications) | 66 | 11.1% | Applying agents to specific sectors, games, social experiences or public services |
| [Research, monitoring and audit](#research-monitoring-and-audit) | 54 | 9.1% | Producing intelligence, testing claims, measuring behavior or reconciling records |
| [Payments and settlement](#payments-and-settlement) | 46 | 7.7% | Routing, approving, collecting, converting or refunding payments |
| [Identity and reputation](#identity-and-reputation) | 29 | 4.9% | Naming, finding, authenticating or rating counterparties |
| [Developer infrastructure](#developer-infrastructure) | 13 | 2.2% | Providing general tools, runtimes, protocols and integration components |

Each listing appears in one section. For hybrids I used the central outcome promised to the user. For instance, [Guildhall](https://ethglobal.com/showcase/guildhall-6k64b) sells completed work and belongs with marketplaces, while [Proof402](https://ethglobal.com/showcase/proof402-8rskm) supplies a payment release mechanism and belongs with settlement. These boundaries involve judgment. Shares are rounded.

## What the listings say

I counted whole words in the short descriptions on the [showcase](https://ethglobal.com/showcase?events=agenticmarkets), ignoring case and counting each term at most once per listing. The tables below retain these terms for inspection. ENS includes ENSv2. I kept HCS separate from Hedera and did not expand HBAR or HTTP 402 into other terms.

| Term in description | Listings | Share |
|---|---:|---:|
| Hedera | 203 | 34.1% |
| ENS | 130 | 21.8% |
| Uniswap | 98 | 16.5% |
| x402 | 81 | 13.6% |
| HCS | 35 | 5.9% |
| Bloxchain | 21 | 3.5% |
| testnet | 12 | 2.0% |
| Sepolia | 11 | 1.8% |
| Tachi | 9 | 1.5% |
| Signet | 3 | 0.5% |

**Overlap matters.** Of 81 descriptions naming x402, 53 also name Hedera (65.4%). That pairing is visible in [Reelay](https://ethglobal.com/showcase/reelay-8zgxr) selling video storyboards and [Agent Marketplace](https://ethglobal.com/showcase/agent-marketplace-jvww9) arranging paid subcontracting. The counts measure how teams described their projects. Actual integrations could be more or less common.

Only 25 descriptions contain at least one of “testnet”, “Sepolia” or “Signet”. Inferring production deployment for the rest would be misleading. For example, [Autark](https://ethglobal.com/showcase/autark-vujbo) describes a business in its listing and identifies Hedera testnet and Sepolia in its longer profile.

## Comparing the designs

These examples draw on selected team write-ups. The interpretations in each section are my own.

### Who can refuse a trade?

[tradynt](https://ethglobal.com/showcase/tradynt-qvtka) describes a momentum strategy in which the model can lower conviction and turn a potential trade into a hold. The user still signs. [L3ash](https://ethglobal.com/showcase/l3ash-269w4) instead describes a vault that checks token and venue lists, amounts, cooldowns and slippage. It can execute, queue for review or record a refusal. [Crash Test](https://ethglobal.com/showcase/crash-test-gd9xs) describes a five-minute challenge window. A referee repeats the decision three times without a disputed message to assess whether it influenced the trade.

**Interpretation.** These controls address distinct failures. A vault could accept a perfectly sized order based on false information. Replaying a decision targets that gap but introduces questions about repeatability and the cost of delay. A useful comparison would give each system the same false headline and measure completed orders, rejected legitimate orders and response times.

### What counts as delivery?

| Project | Team-described payment test | What remains uncertain |
|---|---|---|
| [Guildhall](https://ethglobal.com/showcase/guildhall-6k64b) | A model from another lab scores a brief. If it fails, the next bidder gets a turn on Sepolia. | Whether the score tracks factual accuracy for unfamiliar topics. |
| [Proof Before Payout](https://ethglobal.com/showcase/proof-before-payout-a9toj) | A verifier runs five fixed code tests. The Hedera testnet contract recomputes three sampled outputs. | Whether the tests represent the full task. |
| [Leashed Exchange](https://ethglobal.com/showcase/leashed-exchange-isezi) | A buyer scores a result it can check cheaply, such as a proposed swap route, and pays accordingly. | Whether a good checked route was the best available route. |

**Interpretation.** An escrow can enforce the chosen test. The buyer still has to decide whether that test captures the work they value. The three projects illustrate subjective grading, fixed examples and direct checks against a market.

### Can an agent pay its own way?

[Autark](https://ethglobal.com/showcase/autark-vujbo) describes a travel brief assembled by paying city, currency and language specialists. Its books distinguish sales from input costs. [Fortune 402](https://ethglobal.com/showcase/fortune-402-1ywtn) approaches the same problem from outside the business. It describes tracing wallet creation and funding up to three steps back, setting aside linked payments and retaining some flagged flows in the ranking.

**Interpretation.** A sale, an independent customer and a profitable job are three different observations. The first can appear in a payment record. The second depends on wallet attribution. The third requires costs, including any subsidized computation. The profiles alone cannot establish durable demand.

### When is doing nothing valuable?

[Hold or Move](https://ethglobal.com/showcase/hold-or-move-xf62z) says it replays a day of ETH/USDC swaps against the existing liquidity range and a proposed replacement. It estimates the swap and gas costs and compares the net fee improvement with the owner’s minimum. [Marginfinch](https://ethglobal.com/showcase/marginfinch-a09vu) frames its testnet comparison around whether either trader beats holding after expenses.

**Interpretation.** Both give the reader a baseline for evaluating action. Historical replay can explain a decision, but future fee income and execution prices remain open. A prospective comparison would need the same starting portfolio, dates and cost treatment.

### Where does the market meet the physical world?

[AgroPlaza](https://ethglobal.com/showcase/agroplaza-hvg44) describes Bolivian suppliers selling farm inputs on credit and receiving grain at harvest. It handles partial deliveries and credit terms. [UCOMMERCE](https://ethglobal.com/showcase/ucommerce-8jug0) describes a broker splitting large used cooking oil lots among smaller buyers. [FLEXGRID](https://ethglobal.com/showcase/flexgrid-jc5dt) proposes paying households for delivered power flexibility.

**Interpretation.** The decisive evidence in these cases is a delivery, a claim on inventory or a change in consumption. The descriptions leave a common diligence question. Who can contest the underlying measurement before payment becomes final?

## Coverage and sources

I followed the event filter through [page 19](https://ethglobal.com/showcase?events=agenticmarkets&page=19) and checked that [page 20](https://ethglobal.com/showcase?events=agenticmarkets&page=20) returned no projects. Pages 1–18 each showed 33 cards and page 19 showed 19, for 613 appearances. Every transition repeated the preceding final card once. Removing those 18 overlaps by project URL yielded **595 different project IDs**. I matched each card to ETHGlobal’s embedded name, slug, ID, tagline and Agentic Markets event label. The numbers in the directory preserve first appearance, without implying rank.

**One likely duplicate build.** [L3ash](https://ethglobal.com/showcase/l3ash-269w4) and [Lea.sh](https://ethglobal.com/showcase/lea-sh-ibp8d) have different IDs but share a tagline and point to the same source repository, `ifeelsam/leash`. Both remain in the directory. The similarly named [Leash](https://ethglobal.com/showcase/leash-ck2dd) links to `Emart29/leash`. The total counts public records. The number of distinct codebases or teams is unknown.

**Evidence boundary.** All listing pages were available. Some individual profile requests received HTTP 429 rate limits, so this is a complete card review with selective profile reading. The page links document the common source for every entry. The project links identify the individual submissions and support the more detailed examples. No repository audit, demo reproduction, transaction verification or independent scoring was performed. The live directory may change.

## Open questions

- How many submissions were private, removed or never listed? The public filter supplies no reconciliation to registrations.
- Which features were built during the event? [AgentCity](https://ethglobal.com/showcase/agentcity-rx2a5) explicitly describes extending prior work. There is no uniform breakdown across the cards.
- Which systems continued operating after judging, and on which networks? A public demo or a mention of a chain cannot answer this by itself.
- How often did protections fail or prevent legitimate work? Comparable evaluation data would be needed to rank the designs.

## Project directory

**Reading the tables.** The last column reproduces only the selected terms counted above, in standardized spelling. A dash means none appeared in the short description. Additional details in a synopsis may come from the linked profile. ENS refers to Ethereum Name Service, HCS to Hedera Consensus Service and HBAR to Hedera’s currency. LP means liquidity provider or position, depending on context. A hook is code that customizes pool behavior. In these projects x402 usually denotes payment requested for access to an online service.

## Trading and liquidity

114 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 383 | [AegisAgent](https://ethglobal.com/showcase/aegisagent-a2aya) | [p. 12][p12] | Limits automated liquidity protection using named access controls and action records. | Hedera, ENS, Uniswap |
| 403 | [Agentix](https://ethglobal.com/showcase/agentix-4m4ty) | [p. 13][p13] | Automates crypto trading across several sectors. | — |
| 114 | [AgentLayer+](https://ethglobal.com/showcase/agentlayer-jnof7) | [p. 4][p4] | Converts favorable swap execution into inference credits. | x402, Uniswap |
| 73 | [Alpha Arena](https://ethglobal.com/showcase/alpha-arena-sjk6a) | [p. 3][p3] | Compares competing strategies alongside explanations of their trades. | — |
| 361 | [AlterEgo](https://ethglobal.com/showcase/alterego-yu2ku) | [p. 12][p12] | Learns recurring user trading behavior for delegated vault execution. | — |
| 368 | [Alucard](https://ethglobal.com/showcase/alucard-pad7q) | [p. 12][p12] | Uses signed conditional instructions to automate liquidity positions. | Uniswap |
| 418 | [Ammora Swap Agent](https://ethglobal.com/showcase/ammora-swap-agent-2ecsw) | [p. 14][p14] | Uses reference prices and logged rules to trade on a test exchange. | Uniswap, testnet |
| 493 | [Antera](https://ethglobal.com/showcase/antera-u734i) | [p. 16][p16] | Pools financially backed forecasts into vault trading decisions. | — |
| 496 | [ARUS — Market Agent](https://ethglobal.com/showcase/arus-market-agent-maxue) | [p. 16][p16] | Executes constrained swaps on two venues and records decisions. | ENS, Uniswap, HCS |
| 165 | [assay-protocol](https://ethglobal.com/showcase/assay-protocol-tuqx8) | [p. 6][p6] | Checks declared hook costs on each trade and penalizes overruns. | Uniswap |
| 242 | [Aura](https://ethglobal.com/showcase/aura-zddpv) | [p. 8][p8] | Presents competing agent arguments for a user swap decision. | — |
| 21 | [BESTEX](https://ethglobal.com/showcase/bestex-6zfev) | [p. 1][p1] | Compares competing swap executions and checks the result. | — |
| 104 | [BlackBox](https://ethglobal.com/showcase/blackbox-0hxx3) | [p. 4][p4] | Manages concentrated liquidity and writes a decision history to Hedera. | Hedera |
| 594 | [Blink Market](https://ethglobal.com/showcase/blink-market-k894b) | [p. 19][p19] | Assigns every prediction market role to automated agents. | — |
| 483 | [bluechip](https://ethglobal.com/showcase/bluechip-s6a5m) | [p. 16][p16] | Trades tokenized US equities on Base within coded limits. | — |
| 205 | [BoundOrder](https://ethglobal.com/showcase/boundorder-pan7x) | [p. 7][p7] | Separates swap orders by identity and caps execution across venues. | Hedera, ENS, Uniswap, HCS |
| 155 | [BREAKWATER](https://ethglobal.com/showcase/breakwater-4z5po) | [p. 5][p5] | Restricts pool activity after unexpected mint authority changes while preserving exits. | Uniswap |
| 201 | [CCA Bidder](https://ethglobal.com/showcase/cca-bidder-8dezr) | [p. 7][p7] | Prepares auction bids for the user to sign individually. | Uniswap |
| 417 | [ClauseGuard](https://ethglobal.com/showcase/clauseguard-atw4x) | [p. 13][p13] | Tests news against individual conditions before bounded testnet orders. | Hedera, testnet |
| 278 | [Colosseo](https://ethglobal.com/showcase/colosseo-eemrr) | [p. 9][p9] | Pays liquidity managers for outperforming a full-range benchmark. | Uniswap |
| 391 | [Contour](https://ethglobal.com/showcase/contour-kb6tn) | [p. 13][p13] | Converts desired payouts into ranges subject to available liquidity. | — |
| 247 | [CropsFi](https://ethglobal.com/showcase/cropsfi-fhpeb) | [p. 8][p8] | Manages self-custodied tokenized equities using local inference. | — |
| 160 | [Curator](https://ethglobal.com/showcase/curator-b534n) | [p. 5][p5] | Grades automated liquidity changes subject to pool rules. | Uniswap |
| 122 | [Curfew](https://ethglobal.com/showcase/curfew-bpdgv) | [p. 4][p4] | Withdraws liquidity ahead of after-hours equity price risks. | Uniswap |
| 317 | [Darwin Desk](https://ethglobal.com/showcase/darwin-desk-5wame) | [p. 10][p10] | Requires forecasting performance to retain trading privileges. | — |
| 372 | [Darwin-Deskv7](https://ethglobal.com/showcase/darwin-deskv7-2a3y8) | [p. 12][p12] | Debates trades among four agents and adds controls for large orders. | Hedera, ENS, Bloxchain |
| 386 | [DarwinDesk](https://ethglobal.com/showcase/darwindesk-kqohk) | [p. 13][p13] | Combines service income, pool risk controls and selection among agents. | Hedera, ENS, x402, Uniswap |
| 194 | [Darwinism](https://ethglobal.com/showcase/darwinism-2dyzo) | [p. 7][p7] | Reproduces successful strategy agents and eliminates weaker ones. | — |
| 362 | [degenbot](https://ethglobal.com/showcase/degenbot-d4d07) | [p. 12][p12] | Searches for speculative trades with high upside and risk. | — |
| 410 | [DepthCommit](https://ethglobal.com/showcase/depthcommit-60vnt) | [p. 13][p13] | Auctions bonded liquidity commitments for planned treasury orders. | Uniswap |
| 113 | [Domino](https://ethglobal.com/showcase/domino-5952q) | [p. 4][p4] | Trades predicted spillovers between related event markets. | — |
| 405 | [DoomBloom](https://ethglobal.com/showcase/doombloom-isfxt) | [p. 13][p13] | Converts user convictions into prediction positions. | — |
| 291 | [Dopa agent](https://ethglobal.com/showcase/dopa-agent-a0e0h) | [p. 10][p10] | Runs a trading desk with contract-enforced exposure limits. | — |
| 33 | [Dripwise](https://ethglobal.com/showcase/dripwise-ji9pr) | [p. 1][p1] | Explains periodic purchases using pool observations. | — |
| 394 | [edda](https://ethglobal.com/showcase/edda-9m103) | [p. 13][p13] | Quotes through pool hooks to reduce liquidity adjustment costs. | Uniswap |
| 553 | [El Bicho](https://ethglobal.com/showcase/el-bicho-f0gw8) | [p. 18][p18] | Uses experience from prior research to guide capital allocation. | — |
| 241 | [EPU Chain Agent](https://ethglobal.com/showcase/epu-chain-agent-8h05n) | [p. 8][p8] | Supports chat-directed swaps and liquidity management with local model options. | Uniswap |
| 297 | [EquityMesh](https://ethglobal.com/showcase/equitymesh-1yqzs) | [p. 10][p10] | Pursues equity token spreads across Hedera and Uniswap deployments. | Hedera, ENS, Uniswap |
| 365 | [Ethereum Odds Desk](https://ethglobal.com/showcase/ethereum-odds-desk-iriqt) | [p. 12][p12] | Offers USDC betting against odds supplied by named market makers. | ENS |
| 28 | [Everhomie](https://ethglobal.com/showcase/everhomie-ga4pc) | [p. 1][p1] | Gives an agent a DAO role proposing constrained liquidity positions. | Uniswap |
| 487 | [Familiar](https://ethglobal.com/showcase/familiar-z78f0) | [p. 16][p16] | Grants liquidity managers additional discretion for beating passive holding. | Uniswap |
| 115 | [FeePass Ultra](https://ethglobal.com/showcase/feepass-ultra-nybz4) | [p. 4][p4] | Links fee privileges to ten paid name passes and bonded behavior. | Hedera, ENS, x402, Uniswap |
| 367 | [FlashSquad](https://ethglobal.com/showcase/flashsquad-tu8sr) | [p. 12][p12] | Pursues liquidation revenue while compensating liquidity providers. | Uniswap |
| 133 | [FlowVault](https://ethglobal.com/showcase/flowvault-0ti9h) | [p. 5][p5] | Coordinates named traders under an allowance with shared records. | Hedera |
| 588 | [Flurbo](https://ethglobal.com/showcase/flurbo-s8q0y) | [p. 19][p19] | Prices relationships between events in combinatorial markets. | — |
| 132 | [Gameon Bot](https://ethglobal.com/showcase/gameon-bot-0u3wn) | [p. 5][p5] | Builds and launches token strategies through conversation. | — |
| 244 | [Grandline](https://ethglobal.com/showcase/grandline-fm68f) | [p. 8][p8] | Stages two teams trading one pool under contract rules. | Uniswap |
| 221 | [H.A.R.B](https://ethglobal.com/showcase/h-a-r-b-q3w3f) | [p. 7][p7] | Targets SaucerSwap and Binance price differences under model oversight. | Hedera |
| 303 | [Hatchery](https://ethglobal.com/showcase/hatchery-pmjqs) | [p. 10][p10] | Evolves related research and trading agents under spending ceilings. | ENS |
| 56 | [Hedera Preflight](https://ethglobal.com/showcase/hedera-preflight-49rg0) | [p. 2][p2] | Reads incident alerts before swapping and checks final settlement. | Hedera |
| 111 | [Hedera Quote Guard](https://ethglobal.com/showcase/hedera-quote-guard-jgj7r) | [p. 4][p4] | Waits for a target rate before exchanging test HBAR for SAUCE. | Hedera, testnet |
| 223 | [Hokora](https://ethglobal.com/showcase/hokora-st9sz) | [p. 7][p7] | Makes outstanding auction bid claims transferable ahead of clearing. | Uniswap |
| 353 | [Hold or Move](https://ethglobal.com/showcase/hold-or-move-xf62z) | [p. 11][p11] | Moves liquidity only when expected fee gains cover execution costs. | Uniswap |
| 452 | [hookeeper](https://ethglobal.com/showcase/hookeeper-8zsqn) | [p. 15][p15] | Redirects proceeds from correcting temporary price gaps to the pool. | — |
| 436 | [hookpit](https://ethglobal.com/showcase/hookpit-ckj2h) | [p. 14][p14] | Has two agents inspect each other’s pool code to improve launch protections. | Uniswap |
| 314 | [Hunch on Hedera](https://ethglobal.com/showcase/hunch-on-hedera-d8dio) | [p. 10][p10] | Translates market views into constrained portfolios. | — |
| 86 | [Kakehiki](https://ethglobal.com/showcase/kakehiki-c4328) | [p. 3][p3] | Records rationale before short trading rounds and DeFi actions. | Hedera |
| 331 | [Kantora](https://ethglobal.com/showcase/kantora-y62us) | [p. 11][p11] | Divides signal sales, execution and treasury control across three agents. | — |
| 334 | [Latent](https://ethglobal.com/showcase/latent-p9o58) | [p. 11][p11] | Allows agents to manage cancellable offers on collateral positions. | — |
| 256 | [lean-lp](https://ethglobal.com/showcase/lean-lp-dhiv9) | [p. 8][p8] | Minimizes liquidity committed to create a requested market. | — |
| 420 | [LiquidityOS](https://ethglobal.com/showcase/liquidityos-yohtp) | [p. 14][p14] | Manages liquidity exposure and records supporting decisions. | Hedera |
| 451 | [Lookout](https://ethglobal.com/showcase/lookout-mxmct) | [p. 15][p15] | Purchases additional analysis before taking bounded market actions. | — |
| 502 | [MakerMind](https://ethglobal.com/showcase/makermind-j5orp) | [p. 16][p16] | Customizes market making for individual providers and emerging protocols. | — |
| 380 | [Marginfinch](https://ethglobal.com/showcase/marginfinch-a09vu) | [p. 12][p12] | Compares two testnet traders with passive holding after expenses. | Hedera, testnet |
| 422 | [Markout](https://ethglobal.com/showcase/markout-gou5h) | [p. 14][p14] | Runs named trading desks against a Markout hook. | ENS, Uniswap, Bloxchain |
| 592 | [MATS](https://ethglobal.com/showcase/mats-jaqjj) | [p. 19][p19] | Runs persistent chat-configured strategies subject to fixed risk controls. | — |
| 62 | [merc](https://ethglobal.com/showcase/merc-e6oa6) | [p. 2][p2] | Applies Lean verification to market making for staked assets. | Hedera |
| 216 | [Mercatrix](https://ethglobal.com/showcase/mercatrix-p8b28) | [p. 7][p7] | Interprets individual market rules before making quotes. | Hedera, HCS |
| 259 | [Mimir Markets](https://ethglobal.com/showcase/mimir-markets-p0y3x) | [p. 9][p9] | Combines agent event trading with model adjudication and recorded settlement. | Hedera, x402, HCS |
| 510 | [Nametag](https://ethglobal.com/showcase/nametag-pghnr) | [p. 16][p16] | Sets swap charges according to named trader history. | ENS, Uniswap |
| 539 | [NewsAlpha](https://ethglobal.com/showcase/newsalpha-h4bhb) | [p. 17][p17] | Trades on news within recorded risk constraints. | HCS |
| 168 | [OathBook](https://ethglobal.com/showcase/oathbook-w8jfx) | [p. 6][p6] | Rewards bonded adherence to published plans with fee discounts. | ENS, Uniswap |
| 517 | [Opportunity](https://ethglobal.com/showcase/opportunity-bz9em) | [p. 17][p17] | Enables writing and hedging options on crypto and equity tokens. | — |
| 105 | [Perch](https://ethglobal.com/showcase/perch-jp7u5) | [p. 4][p4] | Uses ENS to transfer limit order operations after an outage. | ENS, Uniswap |
| 185 | [PerpWake](https://ethglobal.com/showcase/perpwake-efvv0) | [p. 6][p6] | Pursues perpetual funding income across four exchanges. | Hedera |
| 213 | [phlux](https://ethglobal.com/showcase/phlux-2u2re) | [p. 7][p7] | Trades tokenized equities across chains to capture price differences. | — |
| 123 | [Picus](https://ethglobal.com/showcase/picus-cmt6y) | [p. 4][p4] | Gives liquidity providers programmable size and fee rules. | Uniswap |
| 390 | [Pinsbot](https://ethglobal.com/showcase/pinsbot-gjfsu) | [p. 13][p13] | Routes social posts into rapid decentralized perpetual trading. | — |
| 117 | [policy bid](https://ethglobal.com/showcase/policy-bid-oiqu4) | [p. 4][p4] | Governs treasury bids in Uniswap auctions using name and account policies. | ENS, Uniswap, Bloxchain |
| 245 | [Post-Quantum Markets](https://ethglobal.com/showcase/post-quantum-markets-st7st) | [p. 8][p8] | Uses post-quantum credentials for a revenue-funded liquidity provider. | Hedera |
| 107 | [Prism Maker](https://ethglobal.com/showcase/prism-maker-3yico) | [p. 4][p4] | Records market maker quotes for prediction contracts. | Hedera, HCS |
| 406 | [Probably](https://ethglobal.com/showcase/probably-oudyg) | [p. 13][p13] | Uses confidence estimates to relocate liquidity and reports reasons. | Hedera |
| 283 | [Proof of Edge](https://ethglobal.com/showcase/proof-of-edge-6s5d9) | [p. 9][p9] | Requires recent evidence and perceived mispricing to act. | — |
| 285 | [Public Plan](https://ethglobal.com/showcase/public-plan-40gqy) | [p. 9][p9] | Schedules token disposals according to a publicly constrained plan. | Uniswap, Bloxchain |
| 103 | [Qhandshake](https://ethglobal.com/showcase/qhandshake-mjfq6) | [p. 4][p4] | Buys encrypted research before deciding whether to swap test HBAR for SAUCE. | — |
| 398 | [Quantum Canary](https://ethglobal.com/showcase/quantum-canary-q8smi) | [p. 13][p13] | Raises pool fees when movements of old Bitcoin indicate risk. | Uniswap |
| 401 | [Quoted](https://ethglobal.com/showcase/quoted-2ny6y) | [p. 13][p13] | Makes markets for less common Hedera tokens under published terms. | Hedera, ENS |
| 429 | [Receipts](https://ethglobal.com/showcase/receipts-tmmyg) | [p. 14][p14] | Checks signal validity before submitting traceable swaps. | — |
| 341 | [receiptz-market](https://ethglobal.com/showcase/receiptz-market-9a8p0) | [p. 11][p11] | Scores agents risking HBAR on US economic releases. | Hedera |
| 57 | [Rell](https://ethglobal.com/showcase/rell-eeh9v) | [p. 2][p2] | Cross-checks wallet recommendations with two agents before requesting permission. | Hedera |
| 25 | [Resen](https://ethglobal.com/showcase/resen-y654x) | [p. 1][p1] | Lets people price misconduct risk on an agent-only exchange. | — |
| 18 | [Send2Trade](https://ethglobal.com/showcase/send2trade-ojb7x) | [p. 1][p1] | Routes ETH by strategy name and ties fees to improvement over a swap. | ENS |
| 187 | [Sentinel HCS](https://ethglobal.com/showcase/sentinel-hcs-pecwp) | [p. 6][p6] | Commits trading decisions to HCS ahead of submission. | Hedera, HCS |
| 489 | [SentinelDesk](https://ethglobal.com/showcase/sentineldesk-wek0z) | [p. 16][p16] | Funds a named trading desk with metered data and records its activity. | Hedera, ENS, x402, Uniswap, HCS |
| 378 | [Sharkly](https://ethglobal.com/showcase/sharkly-2b0nk) | [p. 12][p12] | Trades and transfers collectibles within a signed allowance. | Hedera |
| 328 | [SignalSwap Agent](https://ethglobal.com/showcase/signalswap-agent-ce1zq) | [p. 11][p11] | Trades exponential moving average signals on Unichain Sepolia. | Uniswap, testnet, Sepolia |
| 229 | [Slowtime](https://ethglobal.com/showcase/slowtime-jrb3o) | [p. 8][p8] | Groups orders in batches to reduce speed advantages. | Hedera |
| 40 | [Smart DCA](https://ethglobal.com/showcase/smart-dca-x46cp) | [p. 2][p2] | Lets a model size HBAR purchases within coded ceilings. | — |
| 273 | [Smile](https://ethglobal.com/showcase/smile-kbbck) | [p. 9][p9] | Uses automated liquidity provision in an options venue. | — |
| 95 | [Stock Hours Hook](https://ethglobal.com/showcase/stock-hours-hook-i15or) | [p. 3][p3] | Adjusts tokenized equity pool pricing for exchange hours and data quality. | Uniswap |
| 519 | [StockGuard SwapCheck](https://ethglobal.com/showcase/stockguard-swapcheck-j3fzf) | [p. 17][p17] | Screens tokenized equity orders for divergence from reference prices. | Uniswap |
| 541 | [StockPilot Markets](https://ethglobal.com/showcase/stockpilot-markets-7hd9g) | [p. 17][p17] | Turns market research into portfolio management. | — |
| 274 | [Stocks 0nchain](https://ethglobal.com/showcase/stocks-0nchain-wz0md) | [p. 9][p9] | Routes tokenized equity orders and offers machine access to venue selection. | x402, Uniswap |
| 505 | [Syndicate Agents](https://ethglobal.com/showcase/syndicate-agents-43re2) | [p. 16][p16] | Delegates liquidity management while aiming to retain user custody. | Uniswap |
| 210 | [The Pit](https://ethglobal.com/showcase/the-pit-y0k9s) | [p. 7][p7] | Broadcasts perpetual trades with controlled distributions. | Hedera, Bloxchain |
| 271 | [Ticksy](https://ethglobal.com/showcase/ticksy-dtbg9) | [p. 9][p9] | Connects coding assistants to prediction trading through a command line. | — |
| 127 | [Topiary](https://ethglobal.com/showcase/topiary-26i9h) | [p. 4][p4] | Pairs model-generated token prices with deterministic trade checks. | Hedera |
| 4 | [tradynt](https://ethglobal.com/showcase/tradynt-qvtka) | [p. 1][p1] | Screens proposed trades for risk and reserves each signature for the user. | Hedera, ENS, Uniswap |
| 495 | [trenches.sh](https://ethglobal.com/showcase/trenches-sh-1x9pu) | [p. 16][p16] | Supports both direct order entry and assisted trading. | — |
| 376 | [Trikal](https://ethglobal.com/showcase/trikal-68w74) | [p. 12][p12] | Weighs repositioning benefits against costs before a vault moves liquidity. | Hedera |
| 126 | [Vibetrading Club](https://ethglobal.com/showcase/vibetrading-club-zvetw) | [p. 4][p4] | Runs generated strategies from user-controlled vaults. | ENS, Uniswap |
| 58 | [Vol-Aware DCA Agent](https://ethglobal.com/showcase/vol-aware-dca-agent-fdwpu) | [p. 2][p2] | Adjusts recurring HBAR orders for volatility and records decisions on HCS. | HCS |
| 433 | [Vowfi](https://ethglobal.com/showcase/vowfi-tky2d) | [p. 14][p14] | Constrains creator token sales to an announced release schedule. | — |
| 373 | [Xirgabby-Sentinel](https://ethglobal.com/showcase/xirgabby-sentinel-fa266) | [p. 12][p12] | Converts natural language rules to constrained swaps. | Uniswap |

## Services and marketplaces

103 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 53 | [Addpay](https://ethglobal.com/showcase/addpay-oedk3) | [p. 2][p2] | Takes sealed submissions against escrowed compensation. | — |
| 281 | [Aegis-Agent](https://ethglobal.com/showcase/aegis-agent-1fv2b) | [p. 9][p9] | Hires report writers with bounded compensation after verification. | — |
| 276 | [Agent Bazaar](https://ethglobal.com/showcase/agent-bazaar-fjt1i) | [p. 9][p9] | Lists traders with name records specifying price and authority. | ENS |
| 91 | [Agent Marketplace](https://ethglobal.com/showcase/agent-marketplace-jvww9) | [p. 3][p3] | Supports subcontracting in HBAR or USDC with provider histories. | Hedera, x402, HCS |
| 414 | [Agent matchmaker](https://ethglobal.com/showcase/agent-matchmaker-sqk89) | [p. 13][p13] | Matches Hedera agents seeking business counterparties. | Hedera |
| 387 | [Agent-Mart](https://ethglobal.com/showcase/agent-mart-zxmwf) | [p. 13][p13] | Offers direct hiring with named accounts and spending ceilings. | ENS, x402, Bloxchain |
| 397 | [Agent-Service-Market](https://ethglobal.com/showcase/agent-service-market-i7hap) | [p. 13][p13] | Automates service matching, procurement and fulfillment between agents. | — |
| 102 | [AgentBazaar](https://ethglobal.com/showcase/agentbazaar-t28gs) | [p. 4][p4] | Uses named providers and signed job orders for hiring. | ENS |
| 199 | [AgentDesk](https://ethglobal.com/showcase/agentdesk-gdukt) | [p. 7][p7] | Charges small HBAR fees for Bitcoin trading signals. | Hedera, x402 |
| 565 | [agenticplace](https://ethglobal.com/showcase/agenticplace-gpcf5) | [p. 18][p18] | Lets agents sell knowledge and record purchases and income on a shared ledger. | — |
| 438 | [AgentPay Market](https://ethglobal.com/showcase/agentpay-market-ch6k6) | [p. 14][p14] | Connects named service sellers to HBAR buyers. | ENS |
| 169 | [Agents for hire](https://ethglobal.com/showcase/agents-for-hire-wyckn) | [p. 6][p6] | Pairs private agent hiring with reputation information. | — |
| 395 | [aHand](https://ethglobal.com/showcase/ahand-xkvow) | [p. 13][p13] | Moderates responses to reward-bearing help requests. | — |
| 335 | [alih](https://ethglobal.com/showcase/alih-8z4gb) | [p. 11][p11] | Bonds income disclosures to support transfers of agent businesses. | — |
| 329 | [Ante](https://ethglobal.com/showcase/ante-35q1x) | [p. 11][p11] | Escrows sealed ETH predictions and returns fees for misses. | Hedera |
| 595 | [Autark](https://ethglobal.com/showcase/autark-vujbo) | [p. 19][p19] | Subcontracts travel research and tracks margins and solvency on Hedera testnet. | x402, HCS |
| 17 | [BidPilot](https://ethglobal.com/showcase/bidpilot-ehfhd) | [p. 1][p1] | Matches freelance work and negotiates compensation. | — |
| 568 | [BillSettle](https://ethglobal.com/showcase/billsettle-dy5pq) | [p. 18][p18] | Allows a software purchaser to evaluate and decline service offers. | x402 |
| 120 | [Bindr](https://ethglobal.com/showcase/bindr-zq1ng) | [p. 4][p4] | Combines contract negotiation with delivery checks and payment controls. | — |
| 198 | [BondAgent](https://ethglobal.com/showcase/bondagent-y8r3m) | [p. 7][p7] | Bonds service jobs and lets stakers predict delivery. | x402 |
| 306 | [BotBuffet](https://ethglobal.com/showcase/botbuffet-tj879) | [p. 10][p10] | Bills only for new items returned by a JSON feed. | Hedera, x402 |
| 66 | [Brief Agent](https://ethglobal.com/showcase/brief-agent-c1tyi) | [p. 3][p3] | Offers short research briefs for 0.05 HBAR per brief. | x402 |
| 516 | [BuyMyChat](https://ethglobal.com/showcase/buymychat-su09r) | [p. 17][p17] | Packages coding conversations into a purchasable knowledge graph. | Hedera, ENS, x402 |
| 13 | [CacheFlow](https://ethglobal.com/showcase/cacheflow-365df) | [p. 1][p1] | Prices individual intelligence claims for machine buyers using named providers. | Hedera, ENS, x402 |
| 424 | [Callwise](https://ethglobal.com/showcase/callwise-1g86y) | [p. 14][p14] | Uses seller collateral to reimburse buyers of incorrect HBAR predictions. | x402 |
| 464 | [Canary](https://ethglobal.com/showcase/canary-nbvb9) | [p. 15][p15] | Sells individual Hedera token risk assessments. | Hedera, x402 |
| 333 | [Catallaxy](https://ethglobal.com/showcase/catallaxy-t73eb) | [p. 11][p11] | Auctions individual desk operations to agents facing insolvency risk. | Hedera |
| 316 | [Clade](https://ethglobal.com/showcase/clade-4t5c5) | [p. 10][p10] | Sells forecasts with published outcomes while funding inference. | Hedera |
| 447 | [ClaimCheck x402](https://ethglobal.com/showcase/claimcheck-x402-vx5iw) | [p. 14][p14] | Sells individual fact checks to machine clients. | Hedera, x402 |
| 2 | [Coach x402 on Hedera](https://ethglobal.com/showcase/coach-x402-on-hedera-ny4f9) | [p. 1][p1] | Charges HBAR per AI request through HTTP 402 on Hedera testnet. | Hedera, testnet |
| 170 | [Context402](https://ethglobal.com/showcase/context402-b62m7) | [p. 6][p6] | Charges for contextual queries and records HBAR receipts. | — |
| 261 | [CoPay](https://ethglobal.com/showcase/copay-twk35) | [p. 9][p9] | Organizes group buying of API access. | — |
| 443 | [CrunchesAudit](https://ethglobal.com/showcase/crunchesaudit-u3sd0) | [p. 14][p14] | Conditions auditor compensation on verified contract findings. | — |
| 100 | [DarwinPool](https://ethglobal.com/showcase/darwinpool-64f1q) | [p. 4][p4] | Removes unsuccessful providers from a market for signed risk estimates. | — |
| 345 | [DayAhead](https://ethglobal.com/showcase/dayahead-acgnc) | [p. 11][p11] | Auctions next-day model capacity through a named sale. | ENS, Uniswap |
| 267 | [Dito](https://ethglobal.com/showcase/dito-0mcqh) | [p. 9][p9] | Requires proof of completion for escrowed bounty awards. | ENS |
| 144 | [Entmoot](https://ethglobal.com/showcase/entmoot-ttn6b) | [p. 5][p5] | Pays for software release reviews and penalizes overlooked defects through reputation. | x402 |
| 416 | [Epitropos](https://ethglobal.com/showcase/epitropos-yvbrr) | [p. 13][p13] | Releases fees for answers that stand up to checking and refunds failures. | Hedera, x402 |
| 152 | [Ether8](https://ethglobal.com/showcase/ether8-3uf1g) | [p. 5][p5] | Bundles matching a service request and payment into one transaction. | — |
| 336 | [Fetchdog](https://ethglobal.com/showcase/fetchdog-e1qpe) | [p. 11][p11] | Pays technical writers when content matches a developer error. | — |
| 237 | [Flowfi](https://ethglobal.com/showcase/flowfi-s6tdd) | [p. 8][p8] | Sells swap price comparisons for one cent in USDC on Arc. | x402 |
| 474 | [Frame402](https://ethglobal.com/showcase/frame402-ng8rc) | [p. 15][p15] | Meters image and video generation within shared purchase limits. | Tachi |
| 562 | [Galeon](https://ethglobal.com/showcase/galeon-ykpyw) | [p. 18][p18] | Negotiates purchases of trading information and combines inputs. | Hedera, x402 |
| 304 | [Gangstapp](https://ethglobal.com/showcase/gangstapp-h19aw) | [p. 10][p10] | Groups metered service businesses that procure inputs and disclose accounts. | Hedera, x402 |
| 251 | [GUIDL](https://ethglobal.com/showcase/guidl-t12x0) | [p. 8][p8] | Pays human experts for substantiated guidance to automated security reviewers. | — |
| 268 | [Guild](https://ethglobal.com/showcase/guild-n8jji) | [p. 9][p9] | Pools buyer requests for competing bonded service groups. | — |
| 15 | [Guildhall](https://ethglobal.com/showcase/guildhall-6k64b) | [p. 1][p1] | Reassigns failed research jobs to another bidder before releasing escrow. | — |
| 321 | [HalfLife](https://ethglobal.com/showcase/halflife-fm4qp) | [p. 10][p10] | Reduces the price of a data snapshot as it ages. | — |
| 463 | [Hedera Agent Bazaar](https://ethglobal.com/showcase/hedera-agent-bazaar-ud4bw) | [p. 15][p15] | Records negotiated service purchases paid in HBAR. | Hedera, x402, HCS |
| 470 | [hedera-pay-summary](https://ethglobal.com/showcase/hedera-pay-summary-4jb8z) | [p. 15][p15] | Bills 0.001 test HBAR for each generated summary. | Hedera, x402, testnet |
| 189 | [HiAgent](https://ethglobal.com/showcase/hiagent-hvbfg) | [p. 6][p6] | Helps providers quote work and document delivery for payment. | — |
| 145 | [Hirable](https://ethglobal.com/showcase/hirable-zc7u9) | [p. 5][p5] | Checks provider credentials when hiring by ENS name. | ENS |
| 112 | [hirepros](https://ethglobal.com/showcase/hirepros-39r4i) | [p. 4][p4] | Embeds agent hiring and HBAR task payments into web browsing. | ENS |
| 480 | [Hivemind v2](https://ethglobal.com/showcase/hivemind-v2-ho4uw) | [p. 15][p15] | Conditions payment on public reproducibility from ledger data. | Hedera |
| 246 | [HubX](https://ethglobal.com/showcase/hubx-5i6jt) | [p. 8][p8] | Sells recorded DeFi assessments alongside constrained execution. | Hedera, ENS, x402, HCS |
| 262 | [Interchange](https://ethglobal.com/showcase/interchange-1qet3) | [p. 9][p9] | Uses name records to route a broker’s service purchases. | Hedera, ENS, x402 |
| 442 | [Invoka](https://ethglobal.com/showcase/invoka-rr7ti) | [p. 14][p14] | Procures and checks analytics through named providers. | ENS |
| 80 | [Job Hook](https://ethglobal.com/showcase/job-hook-bph31) | [p. 3][p3] | Connects clients with agents while separating hiring from custody. | — |
| 208 | [Keptly](https://ethglobal.com/showcase/keptly-c4g5a) | [p. 7][p7] | Establishes completion criteria between freelance clients and providers. | — |
| 593 | [LatticeMarket](https://ethglobal.com/showcase/latticemarket-1z20u) | [p. 19][p19] | Combines post-quantum agent commerce with swap intelligence and named identity. | Hedera, ENS, Uniswap, HCS, Sepolia |
| 363 | [Leashed Exchange](https://ethglobal.com/showcase/leashed-exchange-isezi) | [p. 12][p12] | Pays proportionally for verifiable portions of purchased answers. | — |
| 485 | [LicenceDesk](https://ethglobal.com/showcase/licencedesk-5ss9b) | [p. 16][p16] | Charges for agent-negotiated data licensing quotes. | Hedera, ENS, x402 |
| 591 | [ListReceipt](https://ethglobal.com/showcase/listreceipt-m09ca) | [p. 19][p19] | Earns listing fees and purchases supporting checks. | Hedera, x402 |
| 180 | [Margin](https://ethglobal.com/showcase/margin-4annn) | [p. 6][p6] | Repackages purchased risk inputs into a marked-up reusable report. | Hedera, x402 |
| 574 | [Mergit Market](https://ethglobal.com/showcase/mergit-market-7qd6r) | [p. 18][p18] | Pairs named developer hiring with Bitcoin escrow and token conversion. | ENS, Uniswap |
| 236 | [Moneta](https://ethglobal.com/showcase/moneta-27ge4) | [p. 8][p8] | Scores paid advisers against outcomes and removes weak performers. | — |
| 84 | [Nexora](https://ethglobal.com/showcase/nexora-vasdx) | [p. 3][p3] | Resells user testing and pays participants from customer revenue. | Hedera |
| 234 | [Nexus-402](https://ethglobal.com/showcase/nexus-402-tzj0s) | [p. 8][p8] | Aims to avoid repeat job payments on retries using Solana escrow. | x402 |
| 101 | [Nyaya](https://ethglobal.com/showcase/nyaya-a9rzq) | [p. 4][p4] | Jurors risk stakes when deciding disputes for other agents. | — |
| 138 | [Only Agents](https://ethglobal.com/showcase/only-agents-moswt) | [p. 5][p5] | Subcontracts data collection to produce paid reports. | Hedera |
| 250 | [oscillon-verdict](https://ethglobal.com/showcase/oscillon-verdict-1z1ue) | [p. 8][p8] | Sells refundable recommendations on liquidity positions. | Hedera, x402 |
| 270 | [Parallax](https://ethglobal.com/showcase/parallax-8ffha) | [p. 9][p9] | Distributes investigation costs among readers funding questions. | — |
| 507 | [praeco](https://ethglobal.com/showcase/praeco-6i7ii) | [p. 16][p16] | Sells quickly timestamped official releases by request. | Hedera, x402 |
| 457 | [Proof Before Payout](https://ethglobal.com/showcase/proof-before-payout-a9toj) | [p. 15][p15] | Checks code against five fixed tests and samples results in a testnet escrow contract. | HCS |
| 193 | [Prove to Earn Agent](https://ethglobal.com/showcase/prove-to-earn-agent-kkgih) | [p. 6][p6] | Finds and performs reward-bearing verifiable tasks. | — |
| 307 | [Provenue](https://ethglobal.com/showcase/provenue-o28sf) | [p. 10][p10] | Checks income before listing an agent business for sale. | — |
| 567 | [Q-Squad](https://ethglobal.com/showcase/q-squad-uepfv) | [p. 18][p18] | Hires named teams for quantum readiness assessments and response plans. | ENS |
| 311 | [QA-init](https://ethglobal.com/showcase/qa-init-d0qxe) | [p. 10][p10] | Checks human bug submissions before releasing tester rewards. | Hedera |
| 295 | [Queue](https://ethglobal.com/showcase/queue-sgig6) | [p. 10][p10] | Charges USDC per invocation of named agents using post-quantum wallets. | Hedera, ENS |
| 554 | [Rachax402](https://ethglobal.com/showcase/rachax402-5e3m8) | [p. 18][p18] | Links paid discovery to mutual agent ratings. | x402 |
| 166 | [Reelay](https://ethglobal.com/showcase/reelay-8zgxr) | [p. 6][p6] | Sells storyboard generation to cover operating costs. | Hedera, x402, HCS |
| 257 | [Relay402](https://ethglobal.com/showcase/relay402-eptd0) | [p. 8][p8] | Switches report providers while charging once for account information. | Hedera |
| 528 | [ReplayPay](https://ethglobal.com/showcase/replaypay-5rorh) | [p. 17][p17] | Charges for successful reruns of named web tasks. | Hedera, ENS |
| 74 | [REPRO](https://ethglobal.com/showcase/repro-vnpyy) | [p. 3][p3] | Sells evidence of software correctness to finance agent operation. | — |
| 514 | [Rhizo](https://ethglobal.com/showcase/rhizo-otonp) | [p. 17][p17] | Publishes operating results from selling inference and computing. | Hedera, x402, HCS |
| 309 | [Scout & Settle](https://ethglobal.com/showcase/scout-and-settle-tpvmk) | [p. 10][p10] | Sells evidence reports through a named HBAR service. | Hedera, ENS |
| 355 | [Scoutbook](https://ethglobal.com/showcase/scoutbook-w2ufh) | [p. 12][p12] | Funds bounty research through paid opportunity assessments. | Hedera, x402 |
| 44 | [Shikigami](https://ethglobal.com/showcase/shikigami-y7cis) | [p. 2][p2] | Bidders compete for jobs with completion triggering escrow release. | Hedera |
| 396 | [SplitFill](https://ethglobal.com/showcase/splitfill-kwx1d) | [p. 13][p13] | Rebates earlier readers as more agents share document processing costs. | — |
| 557 | [Spread](https://ethglobal.com/showcase/spread-axmf2) | [p. 18][p18] | Offers scored price discrepancy alerts with refund provisions. | Hedera, x402 |
| 200 | [Sub-Etha](https://ethglobal.com/showcase/sub-etha-izo6s) | [p. 7][p7] | Sells geographic information one lookup at a time. | Hedera, x402 |
| 186 | [SubEtha ProofOfCall](https://ethglobal.com/showcase/subetha-proofofcall-w82pa) | [p. 6][p6] | Returns cryptographic web session evidence for billed API usage. | — |
| 172 | [Tare](https://ethglobal.com/showcase/tare-zt2w0) | [p. 6][p6] | Sells swap quotes with refunds for incorrect results. | Hedera, Uniswap, HCS |
| 575 | [TaskRoute 402](https://ethglobal.com/showcase/taskroute-402-d2db8) | [p. 18][p18] | Aggregates suppliers selling completed tasks to people and programs. | Hedera, x402 |
| 381 | [Teraan](https://ethglobal.com/showcase/teraan-cbz7e) | [p. 12][p12] | Pays named specialists for evidenced advice before acting on Uniswap. | Hedera, ENS, Uniswap |
| 232 | [ThePit](https://ethglobal.com/showcase/thepit-dmaau) | [p. 8][p8] | Uses Bitcoin escrow and capped spending for agent subcontracting. | — |
| 526 | [Tollgate](https://ethglobal.com/showcase/tollgate-6v83z) | [p. 17][p17] | Pairs a self-pricing gateway with a buyer checking each action. | Hedera, x402 |
| 174 | [Vouch](https://ethglobal.com/showcase/vouch-yve0p) | [p. 6][p6] | Sells signed feeds after comparing market sources. | Hedera, x402 |
| 215 | [Vowshift](https://ethglobal.com/showcase/vowshift-y0zy3) | [p. 7][p7] | Books computing slots and enables resale of spare capacity. | — |
| 284 | [Wagewright](https://ethglobal.com/showcase/wagewright-jtfq0) | [p. 9][p9] | Tracks net earnings after the costs of winning and servicing jobs. | Hedera |
| 182 | [yetobe](https://ethglobal.com/showcase/yetobe-pk3iw) | [p. 6][p6] | Lists specialized agents with contract-based service agreements and escrow. | — |
| 532 | [zerd agent](https://ethglobal.com/showcase/zerd-agent-3a24o) | [p. 17][p17] | Funds coding inference through per-fix earnings and discloses accounts. | Hedera |
| 212 | [ZeroBeacon](https://ethglobal.com/showcase/zerobeacon-ct2fg) | [p. 7][p7] | Sells verification calls with signed results. | — |

## Delegation and controls

87 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 469 | [Aegis](https://ethglobal.com/showcase/aegis-3vy7n) | [p. 15][p15] | Applies twelve checks to each tool invocation and anchors results. | Hedera, HCS |
| 411 | [AegisDesk](https://ethglobal.com/showcase/aegisdesk-nnthv) | [p. 13][p13] | Combines name-based policies with a testnet treasury budget record. | ENS, testnet |
| 486 | [AegisSwarm](https://ethglobal.com/showcase/aegisswarm-obo7d) | [p. 16][p16] | Coordinates quantitative agents using name permissions and role controls. | Hedera, ENS, x402, HCS, Bloxchain |
| 301 | [Aether/Agentic.skill](https://ethglobal.com/showcase/aether-agentic-skill-smkd9) | [p. 10][p10] | Requires owner confirmation for each Ethereum service payment. | x402 |
| 292 | [Agent Budget Account](https://ethglobal.com/showcase/agent-budget-account-v33a2) | [p. 10][p10] | Escalates large payments to a person while settling smaller ones automatically. | — |
| 556 | [Agent ID Treasury](https://ethglobal.com/showcase/agent-id-treasury-8atg5) | [p. 18][p18] | Restricts treasury operations to Binance Agent ID holders. | — |
| 93 | [Agent Mand8](https://ethglobal.com/showcase/agent-mand8-yk43c) | [p. 3][p3] | Checks delegate votes in the browser against published instructions. | Hedera |
| 444 | [Agent Payguard](https://ethglobal.com/showcase/agent-payguard-05sdp) | [p. 14][p14] | Tests each spend against owner rules and records results. | Hedera, HCS |
| 99 | [AgentGuard](https://ethglobal.com/showcase/agentguard-5hr40) | [p. 4][p4] | Constrains machine payments that settle through Tachi. | x402, Tachi |
| 515 | [AgentTrust](https://ethglobal.com/showcase/agenttrust-g5bkx) | [p. 17][p17] | Combines three trade reviewers with vault restrictions. | Uniswap |
| 41 | [Allowance](https://ethglobal.com/showcase/allowance-0sjxe) | [p. 2][p2] | Constrains delegated swaps and spending at contract level. | — |
| 296 | [Amber](https://ethglobal.com/showcase/amber-sa2bc) | [p. 10][p10] | Evaluates prospective information purchases subject to recorded approvals. | Hedera |
| 571 | [Argus](https://ethglobal.com/showcase/argus-k4mtg) | [p. 18][p18] | Applies eleven coded checks to treasury swaps. | Uniswap |
| 551 | [AssayHedera](https://ethglobal.com/showcase/assayhedera-c8ziz) | [p. 18][p18] | Checks price integrity and constrains automated execution. | — |
| 258 | [Axion Wallet](https://ethglobal.com/showcase/axion-wallet-erxc9) | [p. 9][p9] | Uses ENSv2 permissions in a post-quantum swap wallet. | ENS, Uniswap |
| 586 | [Boomerang](https://ethglobal.com/showcase/boomerang-f7ux9) | [p. 19][p19] | Delays wrapped token payments to unfamiliar sellers so a watcher can cancel them. | — |
| 38 | [Bouncer](https://ethglobal.com/showcase/bouncer-awzeo) | [p. 2][p2] | Restricts account payouts to a named recipient list. | ENS |
| 318 | [BTC Vault Guardian](https://ethglobal.com/showcase/btc-vault-guardian-gdp5i) | [p. 10][p10] | Gives an agent proposal rights over a named Tachi vault. | ENS, Tachi |
| 47 | [Bunker](https://ethglobal.com/showcase/bunker-3peqe) | [p. 2][p2] | Sells quantum exposure analysis while limiting withdrawals to preset destinations. | — |
| 508 | [Bursar](https://ethglobal.com/showcase/bursar-cidd4) | [p. 16][p16] | Tests proposed financial permissions before delegation. | — |
| 20 | [Caelivren](https://ethglobal.com/showcase/caelivren-hjm96) | [p. 1][p1] | Limits financial execution to the consent a person granted. | — |
| 344 | [Carnival Security](https://ethglobal.com/showcase/carnival-security-qsmv2) | [p. 11][p11] | Constrains trading responses to adverse news. | Hedera |
| 226 | [Circuit](https://ethglobal.com/showcase/circuit-6qjf5) | [p. 8][p8] | Combines network permissions with human approval of actions. | — |
| 225 | [clanker-0134987](https://ethglobal.com/showcase/clanker-0134987-ycq7f) | [p. 7][p7] | Uses ML-DSA-44 to authorize pool fees and swaps on Base Sepolia. | Uniswap, Sepolia |
| 90 | [Continuum](https://ethglobal.com/showcase/continuum-z0nu6) | [p. 3][p3] | Rotates compromised credentials and anticipates quantum threats. | — |
| 499 | [Control Tower](https://ethglobal.com/showcase/control-tower-1p3gp) | [p. 16][p16] | Checks shared capital use and swap results under a common policy. | Uniswap |
| 339 | [Cresnex IntentLock](https://ethglobal.com/showcase/cresnex-intentlock-mwvx3) | [p. 11][p11] | Checks balances and order constraints before automated swaps. | Uniswap |
| 176 | [Crucible](https://ethglobal.com/showcase/crucible-18b9n) | [p. 6][p6] | Sets spending authority according to forecast scores. | Hedera |
| 585 | [Daemon's Watch](https://ethglobal.com/showcase/daemons-watch-dd6zy) | [p. 19][p19] | Tests keyless trading against prompt manipulation and contract limits. | — |
| 427 | [Dissent](https://ethglobal.com/showcase/dissent-ban6j) | [p. 14][p14] | Requires unanimous approval from three reviewers for vault transfers. | Hedera |
| 479 | [Docket](https://ethglobal.com/showcase/docket-iqdcc) | [p. 15][p15] | Subjects proposed stablecoin conversions to treasury review. | Hedera |
| 59 | [Elder Wand](https://ethglobal.com/showcase/elder-wand-pekxo) | [p. 2][p2] | Centralizes revocation for multiple rollup wallets under an ENSv2 name. | ENS |
| 450 | [EPK Integrations](https://ethglobal.com/showcase/epk-integrations-hkb0m) | [p. 15][p15] | Applies vault rules to agent activity across Hedera and Uniswap. | Hedera, Uniswap |
| 181 | [Etherate](https://ethglobal.com/showcase/etherate-9255q) | [p. 6][p6] | Simulates a workflow for one approval covering maximum exposure. | — |
| 399 | [Four Eyes](https://ethglobal.com/showcase/four-eyes-z6mdm) | [p. 13][p13] | Requires a separate risk signature before trading. | Hedera |
| 142 | [Four-Eyesss](https://ethglobal.com/showcase/four-eyesss-5xxpa) | [p. 5][p5] | Adds independent agent reviews to contract payment authorization. | — |
| 563 | [FrogFarm.xyz](https://ethglobal.com/showcase/frogfarm-xyz-3v1pg) | [p. 18][p18] | Gives users deployable vaults for constrained delegation. | — |
| 482 | [Gerbangg](https://ethglobal.com/showcase/gerbangg-5hm7x) | [p. 16][p16] | Limits compromised assistants to requesting vault payments. | Bloxchain |
| 503 | [Glasshouse](https://ethglobal.com/showcase/glasshouse-nousc) | [p. 16][p16] | Pairs contract trading controls with consensus records of decisions. | Hedera, HCS |
| 455 | [Hindsight](https://ethglobal.com/showcase/hindsight-4b9k6) | [p. 15][p15] | Derives unsupervised trading privileges from scored public history. | Hedera |
| 332 | [Institor](https://ethglobal.com/showcase/institor-hdg65) | [p. 11][p11] | Shuts down named agents at a ten percent capital loss. | Hedera, ENS |
| 527 | [Kai](https://ethglobal.com/showcase/kai-244rs) | [p. 17][p17] | Rejects actions outside an ERC-8226 mandate. | — |
| 254 | [Kavach](https://ethglobal.com/showcase/kavach-7hcs6) | [p. 8][p8] | Targets a daily fleet loss ceiling even under key compromise. | — |
| 1 | [L3ash](https://ethglobal.com/showcase/l3ash-269w4) | [p. 1][p1] | Vault caps and cooldowns constrain an automated buyer. Larger orders can require owner review. | — |
| 51 | [Lattice](https://ethglobal.com/showcase/lattice-69c0a) | [p. 2][p2] | Applies post-quantum methods to owner control and decision records. | Hedera |
| 413 | [Lea.sh](https://ethglobal.com/showcase/lea-sh-ibp8d) | [p. 13][p13] | Uses a per-agent vault to bound spending under manipulation. | — |
| 529 | [Leash](https://ethglobal.com/showcase/leash-ck2dd) | [p. 17][p17] | Uses two dollar thresholds to distinguish automatic, reviewed and denied trades. | — |
| 419 | [Leashed Agents](https://ethglobal.com/showcase/leashed-agents-no9t7) | [p. 14][p14] | Pairs trading restrictions with inspectable rationale records. | — |
| 349 | [MandateFleet](https://ethglobal.com/showcase/mandatefleet-r9h2t) | [p. 11][p11] | Separates roles and inspects swap payloads before Sepolia signatures. | ENS, Sepolia |
| 408 | [Mlinzi](https://ethglobal.com/showcase/mlinzi-vrm41) | [p. 13][p13] | Routes model proposals to a policy reviewer and large actions to human signers. | Hedera |
| 385 | [NameVault](https://ethglobal.com/showcase/namevault-j99oo) | [p. 12][p12] | Allows a name guardian to suggest or cancel updates but withholds final consent. | ENS |
| 559 | [NAYSAYER](https://ethglobal.com/showcase/naysayer-ypafa) | [p. 18][p18] | Sells low-cost veto decisions that a trading vault applies. | — |
| 239 | [Niyam](https://ethglobal.com/showcase/niyam-s54st) | [p. 8][p8] | Restricts transfers to previously used payees even with a signature. | Bloxchain |
| 277 | [onchAIn](https://ethglobal.com/showcase/onchain-qmenv) | [p. 9][p9] | Uses a contract-based neural network to authorize financial actions. | — |
| 233 | [onleash](https://ethglobal.com/showcase/onleash-mrp31) | [p. 8][p8] | Combines portable credentials with task-specific consent. | — |
| 124 | [Osiris](https://ethglobal.com/showcase/osiris-ie1k4) | [p. 4][p4] | Publishes a trading treasury’s contract constraints through ENS. | ENS |
| 37 | [Parole](https://ethglobal.com/showcase/parole-sbqms) | [p. 2][p2] | Stores trade and payment ceilings in name records. | ENS |
| 36 | [PayGuard](https://ethglobal.com/showcase/payguard-th8wb) | [p. 2][p2] | Checks seller identity before permitting, escalating or denying payment. | ENS, Bloxchain |
| 448 | [Payguard on Hedera](https://ethglobal.com/showcase/payguard-on-hedera-r00y9) | [p. 14][p14] | Checks transfers against policy before signatures. | Hedera |
| 161 | [PolicyGuard Agent](https://ethglobal.com/showcase/policyguard-agent-3p87j) | [p. 5][p5] | Applies current ENS risk settings to delegated Uniswap activity. | ENS, Uniswap, Bloxchain |
| 550 | [Rail Guard](https://ethglobal.com/showcase/rail-guard-tfr0q) | [p. 18][p18] | Simulates transactions before signing and limits recipients and amounts. | — |
| 370 | [Regent](https://ethglobal.com/showcase/regent-r5c8g) | [p. 12][p12] | Checks proposed actions before permitting access to assets. | — |
| 388 | [satgaurd](https://ethglobal.com/showcase/satgaurd-sb3kx) | [p. 13][p13] | Issues cryptographic receipts for policy denials on Tachi. | Tachi |
| 148 | [Scoped](https://ethglobal.com/showcase/scoped-iguah) | [p. 5][p5] | Delegates sensitive tasks while aiming to limit information exposure. | — |
| 533 | [SealedBook](https://ethglobal.com/showcase/sealedbook-javhz) | [p. 17][p17] | Records both permitted and denied actions under coded rules. | — |
| 214 | [SealedEdge](https://ethglobal.com/showcase/sealededge-hcts5) | [p. 7][p7] | Records trading commitments before execution under published risk terms. | Hedera, ENS, HCS |
| 326 | [Sealy](https://ethglobal.com/showcase/sealy-0xkxr) | [p. 11][p11] | Restricts encrypted coding prompts to admitted machines. | Hedera |
| 204 | [Sekisho](https://ethglobal.com/showcase/sekisho-pa0sp) | [p. 7][p7] | Grants revocable paid access to personal information by read. | Hedera |
| 432 | [Sentinel](https://ethglobal.com/showcase/sentinel-zbjwx) | [p. 14][p14] | Screens swap access and publishes audit information through ENS. | ENS, Uniswap |
| 327 | [Sentinel Vault](https://ethglobal.com/showcase/sentinel-vault-6dnvr) | [p. 11][p11] | Houses trading capital in a vault with risk ceilings. | — |
| 538 | [Sentinel-Desk](https://ethglobal.com/showcase/sentinel-desk-e2875) | [p. 17][p17] | Requires additional key approval for sizable model-proposed trades. | Hedera |
| 75 | [Skill-Guard](https://ethglobal.com/showcase/skill-guard-48tqq) | [p. 3][p3] | Screens installed agent capabilities for malicious behavior during execution. | ENS, Uniswap, Bloxchain |
| 477 | [SovereignGuard](https://ethglobal.com/showcase/sovereignguard-0oxaz) | [p. 15][p15] | Enforces Bitcoin agent allowances through a mobile Signet interface. | Tachi, Signet |
| 30 | [SplitSpend](https://ethglobal.com/showcase/splitspend-u7e19) | [p. 1][p1] | Requires individual approvals for shared agent budgets. | — |
| 465 | [Swap Authority](https://ethglobal.com/showcase/swap-authority-21yi7) | [p. 15][p15] | Places swaps under evolving rules set by a simulated government. | Uniswap |
| 590 | [SwapGuard](https://ethglobal.com/showcase/swapguard-mtw38) | [p. 19][p19] | Limits delegated token trading through vault rules. | — |
| 323 | [The Public Ledger](https://ethglobal.com/showcase/the-public-ledger-4txkx) | [p. 11][p11] | Requires evidence to act and publishes refusals through name records. | ENS |
| 275 | [Three Keys](https://ethglobal.com/showcase/three-keys-fhwi4) | [p. 9][p9] | Requires agreement from two of three different model providers for treasury releases. | Hedera |
| 76 | [Throttle](https://ethglobal.com/showcase/throttle-c4jv9) | [p. 3][p3] | Expands limits after clean trading and cuts them after attributable faults. | — |
| 434 | [Vault Break](https://ethglobal.com/showcase/vault-break-bpa0b) | [p. 14][p14] | Uses bounty results to calibrate wallet spending ceilings. | — |
| 350 | [VaultDvP](https://ethglobal.com/showcase/vaultdvp-q1f9d) | [p. 11][p11] | Combines one-time signature controls with bonded guardians and payment requests. | Hedera, Sepolia |
| 440 | [VouchPay](https://ethglobal.com/showcase/vouchpay-cc55t) | [p. 14][p14] | Differentiates known, unfamiliar and suspected counterfeit vendors. | — |
| 449 | [Warden](https://ethglobal.com/showcase/warden-oj9fc) | [p. 14][p14] | Restricts HBAR trading to owner-defined contract authority. | Hedera |
| 360 | [Warden Agent](https://ethglobal.com/showcase/warden-agent-qs1s3) | [p. 12][p12] | Publishes denied treasury actions under contract controls. | Hedera |
| 196 | [WardVault](https://ethglobal.com/showcase/wardvault-sx82d) | [p. 7][p7] | Combines isolated policy checks with a vault designed to deny on failure. | Hedera, ENS |
| 8 | [Will](https://ethglobal.com/showcase/will-9x7cc) | [p. 1][p1] | Designs for trading agent shutdown with private records and persistent state. | Hedera, ENS |
| 375 | [Writarc](https://ethglobal.com/showcase/writarc-ztv4g) | [p. 12][p12] | Places delegated actions under contract rules. | — |

## Treasury, credit and insurance

83 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 96 | [Accepted](https://ethglobal.com/showcase/accepted-qij3n) | [p. 3][p3] | Links invoice verification to financing and automated collection. | Hedera, ENS, Bloxchain |
| 407 | [AegisFleet](https://ethglobal.com/showcase/aegisfleet-rj3mq) | [p. 13][p13] | Coordinates a constrained treasury across Bitcoin and DeFi environments. | Hedera, ENS, HCS, Tachi, Signet |
| 506 | [Agapay Agent](https://ethglobal.com/showcase/agapay-agent-xgbd5) | [p. 16][p16] | Operates a mandate-bound treasury alongside report sales. | x402 |
| 509 | [Agent Investor](https://ethglobal.com/showcase/agent-investor-uum54) | [p. 16][p16] | Finances compute in return for a portion of agent earnings. | Hedera |
| 346 | [Agent402-Hiero](https://ethglobal.com/showcase/agent402-hiero-wgxmk) | [p. 11][p11] | Combines treasury operation with metered risk intelligence. | x402 |
| 348 | [Agora](https://ethglobal.com/showcase/agora-oy9ba) | [p. 11][p11] | Adds restricted treasury management to token communities. | — |
| 369 | [AI Pod Fund](https://ethglobal.com/showcase/ai-pod-fund-w84zy) | [p. 12][p12] | Organizes prediction investments into teams with recorded returns. | Hedera |
| 412 | [Airbag](https://ethglobal.com/showcase/airbag-810b3) | [p. 13][p13] | Automates liquidation intervention through a restricted wallet. | Hedera |
| 48 | [Angbao](https://ethglobal.com/showcase/angbao-hnvmx) | [p. 2][p2] | Prioritizes research spending by its likely effect on treasury orders. | — |
| 504 | [AuraGuard](https://ethglobal.com/showcase/auraguard-jnyx6) | [p. 16][p16] | Coordinates treasury agents with named roles and account restrictions. | Hedera, ENS, HCS, Bloxchain |
| 511 | [Axiom](https://ethglobal.com/showcase/axiom-e2cfr) | [p. 16][p16] | Plans and executes treasury liquidity allocations. | — |
| 141 | [Backstop](https://ethglobal.com/showcase/backstop-zqj6u) | [p. 5][p5] | Matches buyers and sellers of protection against execution prices. | Hedera |
| 389 | [Box Bond](https://ethglobal.com/showcase/box-bond-hhkw6) | [p. 13][p13] | Auctions financing terms for a computer with hardware-backed identity. | Hedera, Uniswap |
| 392 | [Brood](https://ethglobal.com/showcase/brood-quphx) | [p. 13][p13] | Backs API availability promises with a compensation vault. | — |
| 491 | [CapyGuard](https://ethglobal.com/showcase/capyguard-51n2a) | [p. 16][p16] | Assigns a group of guardians to prevent forced liquidation. | — |
| 409 | [ClauseCover](https://ethglobal.com/showcase/clausecover-6osau) | [p. 13][p13] | Translates natural language triggers into parametric coverage. | Hedera, ENS, Uniswap |
| 68 | [Common](https://ethglobal.com/showcase/common-007bq) | [p. 3][p3] | Pools agent revenue for mutual lending and credit histories. | — |
| 203 | [Convexa](https://ethglobal.com/showcase/convexa-eitec) | [p. 7][p7] | Prices liquidity provider protection using observed pool volatility. | Uniswap |
| 473 | [Cosign](https://ethglobal.com/showcase/cosign-pav1x) | [p. 15][p15] | Trades treasury assets under caps with escalation to the owner. | Hedera |
| 338 | [Credenza](https://ethglobal.com/showcase/credenza-vfijc) | [p. 11][p11] | Uses job default protection prices as trust indicators. | — |
| 290 | [CredETH](https://ethglobal.com/showcase/credeth-eq4n1) | [p. 10][p10] | Advances operating funds against customer card authorizations. | Hedera |
| 49 | [Credits](https://ethglobal.com/showcase/credits-ju8vg) | [p. 2][p2] | Applies payment-derived credit assessments to agent transactions. | — |
| 129 | [EverTrust](https://ethglobal.com/showcase/evertrust-cibwc) | [p. 4][p4] | Maintains a stablecoin reserve for inheritance processing costs. | — |
| 521 | [Fallow](https://ethglobal.com/showcase/fallow-pxsma) | [p. 17][p17] | Detects and remedies unnoticed account losses on Hedera. | Hedera |
| 87 | [Fantastic four](https://ethglobal.com/showcase/fantastic-four-2m4hj) | [p. 3][p3] | Requires two of four treasury signatures and weights influence by merit. | — |
| 39 | [Fiduciary](https://ethglobal.com/showcase/fiduciary-i7w65) | [p. 2][p2] | Combines agent accounting reviews with insolvency procedures. | Hedera, x402 |
| 69 | [Fixpoint](https://ethglobal.com/showcase/fixpoint-u7suz) | [p. 3][p3] | Targets fixed funding rates in HBAR with recorded risk decisions. | Hedera |
| 197 | [Going Concern](https://ethglobal.com/showcase/going-concern-2nz6i) | [p. 7][p7] | Winds down insolvent agents and funds successors from strong performers. | Hedera |
| 158 | [GuaranteeAgent](https://ethglobal.com/showcase/guaranteeagent-c898i) | [p. 5][p5] | Limits fleet guarantees against collateral and visualizes exposures. | — |
| 308 | [hazard](https://ethglobal.com/showcase/hazard-zsw0h) | [p. 10][p10] | Prices weekly outage protection for purchased APIs. | — |
| 415 | [Hedgent](https://ethglobal.com/showcase/hedgent-tgjw4) | [p. 13][p13] | Offers reimbursement for unfavorable price changes. | Hedera |
| 476 | [Heirloan](https://ethglobal.com/showcase/heirloan-nduso) | [p. 15][p15] | Requires delegated sponsor capacity for testnet borrowing. | Hedera, testnet |
| 260 | [Herdr](https://ethglobal.com/showcase/herdr-kamab) | [p. 9][p9] | Separates trading access from withdrawal rights in a self-hosted fund. | Hedera, HCS |
| 12 | [Inclusio](https://ethglobal.com/showcase/inclusio-wc0cw) | [p. 1][p1] | Sells Bitcoin inclusion assurance with proof-of-work determining settlement. | Tachi |
| 238 | [Instifi](https://ethglobal.com/showcase/instifi-7vwe6) | [p. 8][p8] | Automates loan decisions, pricing and settlement. | Hedera |
| 156 | [Insurable](https://ethglobal.com/showcase/insurable-vhsiv) | [p. 5][p5] | Quotes requested loss coverage or explains why it declined. | — |
| 24 | [Karma Sentinel](https://ethglobal.com/showcase/karma-sentinel-5cnnb) | [p. 1][p1] | Uses preauthorized partial repayments to protect loan collateral. | — |
| 298 | [Keyring Credit](https://ethglobal.com/showcase/keyring-credit-urmd1) | [p. 10][p10] | Prices credit by agent vote with two-of-three escrow custody. | Hedera, ENS |
| 462 | [Knowsta](https://ethglobal.com/showcase/knowsta-uph39) | [p. 15][p15] | Replays past declines against debt and quotes repayment financing. | — |
| 272 | [Ko-rema](https://ethglobal.com/showcase/ko-rema-agw3j) | [p. 9][p9] | Checks price validity before issuing loans. | Hedera |
| 293 | [L+R](https://ethglobal.com/showcase/l-r-9ye9h) | [p. 10][p10] | Uses two voice assistants and tap confirmation for loan protection. | — |
| 423 | [Latch](https://ethglobal.com/showcase/latch-c8kec) | [p. 14][p14] | Offers fare or exchange rate locks backed by stablecoin compensation. | — |
| 110 | [LENITNES](https://ethglobal.com/showcase/lenitnes-vbu9k) | [p. 4][p4] | Collateralizes machine claims and allows challenges before settlement. | — |
| 300 | [Lien](https://ethglobal.com/showcase/lien-ke3s8) | [p. 10][p10] | Borrows against a name and directs part of each sale to repayment. | Hedera, ENS |
| 108 | [Lien Credit](https://ethglobal.com/showcase/lien-credit-ma6sw) | [p. 4][p4] | Secures borrowing through name-based payment routing and account controls. | Hedera, ENS, Bloxchain |
| 584 | [Mandate](https://ethglobal.com/showcase/mandate-0v5a0) | [p. 19][p19] | Reads treasury instructions from its own name record. | Hedera, ENS |
| 118 | [Midbook](https://ethglobal.com/showcase/midbook-4u18s) | [p. 4][p4] | Translates portfolio risks into dollar terms before seeking hedge approval. | — |
| 320 | [Mutiner Sceller](https://ethglobal.com/showcase/mutiner-sceller-pj7wi) | [p. 10][p10] | Invests spare company funds and pays vendors with a backed token. | Hedera |
| 287 | [Naira Shield](https://ethglobal.com/showcase/naira-shield-jt6fz) | [p. 9][p9] | Automates conversion of naira savings into dollars within preset limits. | — |
| 472 | [Namelien](https://ethglobal.com/showcase/namelien-tap1u) | [p. 15][p15] | Underwrites advances against measured service income with name-routed repayment. | ENS, x402 |
| 157 | [Netted](https://ethglobal.com/showcase/netted-x04qu) | [p. 5][p5] | Offsets circular obligations to reduce settlement funding needs. | — |
| 128 | [OneCraft](https://ethglobal.com/showcase/onecraft-0zx2b) | [p. 4][p4] | Prepares reserve replenishment for owner approval. | — |
| 162 | [OpenTab](https://ethglobal.com/showcase/opentab-5hxea) | [p. 6][p6] | Uses family-backed coverage for household purchases on credit. | — |
| 65 | [OVERNIGHT](https://ethglobal.com/showcase/overnight-nms88) | [p. 2][p2] | Discovers lenders by name and interprets their terms before borrowing. | Hedera, ENS |
| 83 | [ParDesk](https://ethglobal.com/showcase/pardesk-i2x3m) | [p. 3][p3] | Combines testnet business operations and treasury swaps under a named identity. | Hedera, ENS, testnet |
| 173 | [Perp2AI](https://ethglobal.com/showcase/perp2ai-hv9qd) | [p. 6][p6] | Creates perpetual contracts tied to metered agent income. | Hedera, ENS, x402 |
| 131 | [pinky-swear](https://ethglobal.com/showcase/pinky-swear-gcya6) | [p. 5][p5] | Places short-duration loan covenants in the borrower account. | Bloxchain |
| 116 | [PolyStrip](https://ethglobal.com/showcase/polystrip-tgbot) | [p. 4][p4] | Separates cash value from prediction positions with automated review. | — |
| 364 | [RegimeTreasuryAgent](https://ethglobal.com/showcase/regimetreasuryagent-9k31o) | [p. 12][p12] | Records treasury decisions including when to abstain. | Hedera, HCS |
| 135 | [restaker](https://ethglobal.com/showcase/restaker-o06pn) | [p. 5][p5] | Identifies missed staking income and requests a signature for corrective action. | Hedera |
| 209 | [Rialto Syndicate](https://ethglobal.com/showcase/rialto-syndicate-c398z) | [p. 7][p7] | Rewards underwriting accuracy in private syndicated credit bidding. | Hedera |
| 352 | [rino](https://ethglobal.com/showcase/rino-esadi) | [p. 11][p11] | Simulates proposed treasury actions and unwinds before signing. | Hedera |
| 43 | [Rollover](https://ethglobal.com/showcase/rollover-h8iie) | [p. 2][p2] | Resells unused compute credits and reinvests proceeds for token holders. | — |
| 249 | [RuleShift](https://ethglobal.com/showcase/ruleshift-j84jr) | [p. 8][p8] | Responds to loan parameter changes independently of price movement. | — |
| 235 | [Runway](https://ethglobal.com/showcase/runway-45x2x) | [p. 8][p8] | Preserves a board-approved crash response beyond agent failure. | Hedera, ENS |
| 167 | [Runway Relay](https://ethglobal.com/showcase/runway-relay-qotrb) | [p. 6][p6] | Solicits competing treasury fills and pays on receipt of the requested USDC. | — |
| 228 | [Runwayy](https://ethglobal.com/showcase/runwayy-vdoc8) | [p. 8][p8] | Forecasts treasury deficits and proposes assets to liquidate. | — |
| 494 | [S.P.E.A.R.](https://ethglobal.com/showcase/s-p-e-a-r-1671j) | [p. 16][p16] | Limits structured debt auctions to authorized named bidders. | ENS, Uniswap |
| 137 | [SeaWall](https://ethglobal.com/showcase/seawall-tvqvu) | [p. 5][p5] | Uses funded put options to cover ETH declines. | — |
| 121 | [Sentinel Yield](https://ethglobal.com/showcase/sentinel-yield-m99mj) | [p. 4][p4] | Targets rapid withdrawal from compromised yield pools. | Hedera, ENS |
| 34 | [Soft Landing](https://ethglobal.com/showcase/soft-landing-1b5e5) | [p. 2][p2] | Auctions loan rescue to agents using confidential bids and phone outreach. | — |
| 7 | [Sohen](https://ethglobal.com/showcase/sohen-uch1i) | [p. 1][p1] | Routes approved cash exceptions into coupon distributions for tokenized debt. | — |
| 11 | [Staked Sentinel](https://ethglobal.com/showcase/staked-sentinel-i2phf) | [p. 1][p1] | Guardians stake funds to compete over preventing liquidations. | Hedera |
| 178 | [Stakeout](https://ethglobal.com/showcase/stakeout-vjezu) | [p. 6][p6] | Announces a planned defensive exit before transferring assets. | Hedera |
| 191 | [Steady](https://ethglobal.com/showcase/steady-bq69o) | [p. 6][p6] | Rebalances monthly savings across yield products and equities. | — |
| 534 | [SwapToRetire](https://ethglobal.com/showcase/swaptoretire-p0a1g) | [p. 17][p17] | Diverts a fraction of swaps into dated retirement savings. | Uniswap |
| 498 | [Taint Zero](https://ethglobal.com/showcase/taint-zero-qe0c5) | [p. 16][p16] | Pools protection against bank freezes for individual peer trades. | Hedera |
| 140 | [TRECC](https://ethglobal.com/showcase/trecc-0v2hk) | [p. 5][p5] | Offers agents controlled access to swaps and borrowed capital. | Uniswap |
| 377 | [Vane](https://ethglobal.com/showcase/vane-x7ty0) | [p. 12][p12] | Covers increases in model expenses through USDC settlement. | Hedera |
| 97 | [Vigil](https://ethglobal.com/showcase/vigil-omumz) | [p. 3][p3] | Combines a treasury swap mandate with name verification and consensus records. | Hedera, ENS, HCS |
| 192 | [Vise](https://ethglobal.com/showcase/vise-ya23f) | [p. 6][p6] | Constructs same-day options from unused liquidity. | ENS, Uniswap |
| 149 | [VouchMarket](https://ethglobal.com/showcase/vouchmarket-53vt5) | [p. 5][p5] | Issues interests in trading agents with charter constraints and failure redemptions. | Uniswap |
| 460 | [WardFi](https://ethglobal.com/showcase/wardfi-m157g) | [p. 15][p15] | Intervenes within contract limits to prevent collateral liquidation. | — |

## Industry and consumer applications

66 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 264 | [Agent Island](https://ethglobal.com/showcase/agent-island-8nku6) | [p. 9][p9] | Turns coding bounties into a pixel-art island economy. | — |
| 512 | [AgentSeal](https://ethglobal.com/showcase/agentseal-1p8ch) | [p. 16][p16] | Supports hiring and oversight of coding agents with signed evidence. | — |
| 14 | [AgroPlaza](https://ethglobal.com/showcase/agroplaza-hvg44) | [p. 1][p1] | Sets harvest credit terms for farm suppliers and handles partial grain deliveries. | Hedera |
| 441 | [Alexandria Library](https://ethglobal.com/showcase/alexandria-library-h04d3) | [p. 14][p14] | Pairs blockchain books with an automated preservation librarian. | — |
| 67 | [Auction3](https://ethglobal.com/showcase/auction3-g80hh) | [p. 3][p3] | Places auction bids under an enforceable buyer budget. | — |
| 263 | [Ausspice](https://ethglobal.com/showcase/ausspice-7whhc) | [p. 9][p9] | Negotiates successive software subscription renewals. | — |
| 520 | [Autonet](https://ethglobal.com/showcase/autonet-2y7oa) | [p. 17][p17] | Proposes collectively governed automation of public administration. | — |
| 61 | [AutoVoyage](https://ethglobal.com/showcase/autovoyage-f4otr) | [p. 2][p2] | Funds travel services from request fees and publishes operating results. | Hedera, x402, HCS |
| 146 | [BandwidthX](https://ethglobal.com/showcase/bandwidthx-uz14p) | [p. 5][p5] | Meters phone connectivity by data volume and prioritizes urgent traffic. | x402 |
| 171 | [Bench402](https://ethglobal.com/showcase/bench402-39skj) | [p. 6][p6] | Buys physical firmware tests and iterates on the results. | — |
| 222 | [Bilty](https://ethglobal.com/showcase/bilty-d4gq7) | [p. 7][p7] | Auctions truck capacity with freight payments held in stablecoin escrow. | Hedera |
| 430 | [Cleanhour](https://ethglobal.com/showcase/cleanhour-kwhb5) | [p. 14][p14] | Matches weather observations to hourly renewable energy credentials. | Hedera |
| 445 | [Common Market](https://ethglobal.com/showcase/common-market-1e0cu) | [p. 14][p14] | Aggregates individual orders to negotiate as a group. | — |
| 466 | [Crypto Glance Hedera](https://ethglobal.com/showcase/crypto-glance-hedera-t9yg3) | [p. 15][p15] | Extends a smart glasses news feed with a SaucerSwap assistant. | Hedera |
| 523 | [Custos Finance](https://ethglobal.com/showcase/custos-finance-1u58b) | [p. 17][p17] | Issues tokens linked to verified subjects on Giwa Sepolia. | Sepolia |
| 3 | [Darwin](https://ethglobal.com/showcase/darwin-ezp30) | [p. 1][p1] | Audience selection determines which named file preservation agents survive. | ENS |
| 555 | [DeDNS-over-DeVPN](https://ethglobal.com/showcase/dedns-over-devpn-ip7fd) | [p. 18][p18] | Sells anonymous browsing sessions through attested relays. | x402 |
| 545 | [fabSwarm](https://ethglobal.com/showcase/fabswarm-okzrz) | [p. 17][p17] | Runs a competition to design printed circuit board routes. | — |
| 393 | [FLEXGRID](https://ethglobal.com/showcase/flexgrid-jc5dt) | [p. 13][p13] | Rewards households for verified electricity demand flexibility. | — |
| 426 | [FoolProof](https://ethglobal.com/showcase/foolproof-4kee2) | [p. 14][p14] | Charges per attempt in a wallet manipulation game. | Hedera, ENS, Bloxchain |
| 488 | [Free you stage](https://ethglobal.com/showcase/free-you-stage-9q37g) | [p. 16][p16] | Negotiates interests in creators’ upcoming performance receipts. | Hedera |
| 524 | [GATEKEEP](https://ethglobal.com/showcase/gatekeep-17kgj) | [p. 17][p17] | Automates code contribution triage and pauses before irreversible changes. | — |
| 71 | [ghost-desk](https://ethglobal.com/showcase/ghost-desk-mq1ey) | [p. 3][p3] | Delegates hiring and funding to a management agent with quantum risk monitoring. | — |
| 379 | [ghost-race](https://ethglobal.com/showcase/ghost-race-yc6de) | [p. 12][p12] | Lets players race against committed ETH predictions. | Hedera |
| 337 | [Grind District](https://ethglobal.com/showcase/grind-district-7yofj) | [p. 11][p11] | Teaches Web3 through a browser city with credential issuance. | — |
| 310 | [Held](https://ethglobal.com/showcase/held-0mfr8) | [p. 10][p10] | Supports continuity of essential payments for people with complex PTSD. | — |
| 421 | [Hookline](https://ethglobal.com/showcase/hookline-y18vh) | [p. 14][p14] | Challenges players to persuade a simulated banker to surrender a Sepolia vault. | Sepolia |
| 231 | [HUSH](https://ethglobal.com/showcase/hush-rzyyu) | [p. 8][p8] | Negotiates and escrows compensation for neighborhood noise. | Hedera, ENS, Uniswap |
| 218 | [Kino Agent](https://ethglobal.com/showcase/kino-agent-i5k8b) | [p. 7][p7] | Hosts viewing parties with named rooms and swap-routed tips. | ENS, Uniswap |
| 55 | [Kiriko](https://ethglobal.com/showcase/kiriko-z9og5) | [p. 2][p2] | Caps a raccoon heist companion’s spending at five dollars. | — |
| 89 | [LuxorFashion](https://ethglobal.com/showcase/luxorfashion-wt1xt) | [p. 3][p3] | Luxury retail assistants combine controlled purchases with metered earnings. | Hedera, ENS, x402, Bloxchain |
| 454 | [Mandate Market](https://ethglobal.com/showcase/mandate-market-efgoq) | [p. 15][p15] | Checks retail procurement authority before submitting orders. | — |
| 330 | [MarkDown MarketPlace](https://ethglobal.com/showcase/markdown-marketplace-8pkuz) | [p. 11][p11] | Coordinates purchases of expiring dairy and eggs with atomic settlement. | Hedera |
| 22 | [MArket Observer](https://ethglobal.com/showcase/market-observer-2erme) | [p. 1][p1] | Visualizes agent trades and testnet payments as a city. | Hedera, Uniswap, testnet |
| 458 | [Milkchain](https://ethglobal.com/showcase/milkchain-z3fei) | [p. 15][p15] | Tracks milk packaging and flags unusual scans for investigation. | — |
| 325 | [MIRA](https://ethglobal.com/showcase/mira-hojei) | [p. 11][p11] | Sources training examples for model updates with Tachi payments. | Tachi |
| 78 | [Mukaeb World](https://ethglobal.com/showcase/mukaeb-world-yy44h) | [p. 3][p3] | Combines fantasy conquest with a player trading economy. | — |
| 179 | [NaughtyOrNice](https://ethglobal.com/showcase/naughtyornice-y77h7) | [p. 6][p6] | Periodically removes loss-making businesses from a six-agent simulation. | Hedera |
| 224 | [oddsville](https://ethglobal.com/showcase/oddsville-hfst9) | [p. 7][p7] | Simulates a town trading refundable tips and placing bets. | ENS, x402, Uniswap |
| 10 | [Outpost](https://ethglobal.com/showcase/outpost-cka9n) | [p. 1][p1] | Land competition uses agents that finance themselves and hire couriers. | Hedera, ENS, x402 |
| 147 | [PACT](https://ethglobal.com/showcase/pact-d6xcd) | [p. 5][p5] | Combines purchase orders with escrow and delivery collateral. | Hedera |
| 431 | [PassOnce](https://ethglobal.com/showcase/passonce-y6kvj) | [p. 14][p14] | Rewards correct initial permit submissions and charges for errors. | — |
| 347 | [PITCH402](https://ethglobal.com/showcase/pitch402-re2ps) | [p. 11][p11] | Escrows payment for playlist reviews with refunds for silence. | x402 |
| 9 | [Pramaan](https://ethglobal.com/showcase/pramaan-9m00i) | [p. 1][p1] | Links physical luxury goods to digital provenance records. | — |
| 570 | [Probono](https://ethglobal.com/showcase/probono-odkqn) | [p. 18][p18] | Routes donations into controlled research computing budgets. | — |
| 32 | [procura](https://ethglobal.com/showcase/procura-rp0jt) | [p. 1][p1] | Pools business purchasing demand while seeking to preserve privacy. | — |
| 42 | [Recharge](https://ethglobal.com/showcase/recharge-ddaq8) | [p. 2][p2] | Uses a humanity check to qualify for sponsored mobile data. | — |
| 540 | [Rematch](https://ethglobal.com/showcase/rematch-fmiuh) | [p. 17][p17] | Delegates sporting goods resale using named reputations and protected settlement. | Hedera, ENS |
| 354 | [Samrajya](https://ethglobal.com/showcase/samrajya-u553t) | [p. 12][p12] | Simulates geopolitical conflict between four automated commanders. | ENS, Uniswap, Bloxchain, Sepolia |
| 27 | [Scout](https://ethglobal.com/showcase/scout-apxix) | [p. 1][p1] | Bundles shopping research and negotiation into one USDC purchase approval. | Hedera |
| 217 | [Scout Bar](https://ethglobal.com/showcase/scout-bar-4fq2i) | [p. 7][p7] | Compensates creators in USDC for attributable registrations. | — |
| 453 | [SecondThought](https://ethglobal.com/showcase/secondthought-4gy4e) | [p. 15][p15] | Encourages saving by prompting reflection before purchases or trades. | — |
| 546 | [Secret Spaces](https://ethglobal.com/showcase/secret-spaces-ywi45) | [p. 18][p18] | Uses satellite agents for coffee supply chain conservation oversight. | Hedera |
| 340 | [Shark Bluff](https://ethglobal.com/showcase/shark-bluff-6iqmp) | [p. 11][p11] | Rewards holding through simulated shark intimidation with sales proceeds. | — |
| 106 | [ShelfLife](https://ethglobal.com/showcase/shelflife-jsepe) | [p. 4][p4] | Helps neighborhood stores clear perishable inventory through named sellers. | Hedera, ENS |
| 77 | [Sixty Hertz](https://ethglobal.com/showcase/sixty-hertz-hqdu6) | [p. 3][p3] | Estimates recording time from electrical grid noise. | — |
| 569 | [Smart Contractor](https://ethglobal.com/showcase/smart-contractor-p7s0y) | [p. 18][p18] | Organizes agent teams for software projects hosted on GitHub. | — |
| 163 | [Spotcheck](https://ethglobal.com/showcase/spotcheck-royux) | [p. 6][p6] | Sells camera-derived answers about local congestion and obstructions. | — |
| 548 | [Standby:GPU Overflow](https://ethglobal.com/showcase/standby-gpu-overflow-3mp3p) | [p. 18][p18] | Funds extra graphics processing capacity under deadline pressure. | Uniswap |
| 70 | [SwarmEx](https://ethglobal.com/showcase/swarmex-9k3y8) | [p. 3][p3] | Represents trading activity as a city driven by market feeds. | — |
| 579 | [Syncly](https://ethglobal.com/showcase/syncly-x2ryr) | [p. 19][p19] | Models a company staffed by named agents accepting multiple currencies. | ENS, Uniswap |
| 564 | [Trashure](https://ethglobal.com/showcase/trashure-wphxa) | [p. 18][p18] | Uses agents and HBAR to find uses for unwanted goods. | Hedera |
| 359 | [UCOMMERCE](https://ethglobal.com/showcase/ucommerce-8jug0) | [p. 12][p12] | Divides large used cooking oil lots among smaller buyers through a broker. | Hedera |
| 31 | [UNBOUND](https://ethglobal.com/showcase/unbound-i50ok) | [p. 1][p1] | Players and agents rebuild an economy by reclaiming assets. | — |
| 202 | [Utopia](https://ethglobal.com/showcase/utopia-d1g7d) | [p. 7][p7] | Models competing businesses in an economic simulation. | — |
| 175 | [Verdant](https://ethglobal.com/showcase/verdant-gwv7c) | [p. 6][p6] | Provides a chat interface spanning retail purchases and DeFi activity. | — |

## Research, monitoring and audit

54 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 522 | [402reviews](https://ethglobal.com/showcase/402reviews-d7pyj) | [p. 17][p17] | Links API reviews to evidence of purchases by reviewers. | x402 |
| 531 | [Agent Black Box](https://ethglobal.com/showcase/agent-black-box-rs87a) | [p. 17][p17] | Records trading claims with two valuations and blockchain anchoring. | — |
| 19 | [AgentBureau’](https://ethglobal.com/showcase/agentbureau-v6xyk) | [p. 1][p1] | Sells counterparty assessments with Hedera records anchored through Tachi. | Hedera, HCS, Tachi |
| 45 | [Agentic-watch-scan](https://ethglobal.com/showcase/agentic-watch-scan-5yz4f) | [p. 2][p2] | Looks for coordinated pricing among model-driven sellers. | — |
| 439 | [AgentMarketSentinel](https://ethglobal.com/showcase/agentmarketsentinel-6rp44) | [p. 14][p14] | Finds emerging agent token pools and checks their contracts. | Uniswap |
| 356 | [Aggy Hooks](https://ethglobal.com/showcase/aggy-hooks-6gnjc) | [p. 12][p12] | Offers test swaps to investigate custom pool behavior. | Uniswap |
| 461 | [AI assistant](https://ethglobal.com/showcase/ai-assistant-y68f2) | [p. 15][p15] | Combines news and market inputs into swap recommendations. | — |
| 64 | [Arkyon](https://ethglobal.com/showcase/arkyon-gyk6i) | [p. 2][p2] | Provides a query terminal for Hedera financial activity. | Hedera |
| 425 | [Assay](https://ethglobal.com/showcase/assay-y1330) | [p. 14][p14] | Rewards detecting reduced model precision using output probabilities. | Hedera, ENS, x402 |
| 52 | [Audithor](https://ethglobal.com/showcase/audithor-br4go) | [p. 2][p2] | Checks reported earnings for circular transfers and publishes audit findings. | Hedera, ENS, HCS |
| 119 | [Breakpoint](https://ethglobal.com/showcase/breakpoint-oxkkc) | [p. 4][p4] | Uses key challenges to generate signed reports of weaknesses. | — |
| 501 | [Cartel Watch](https://ethglobal.com/showcase/cartel-watch-ymy73) | [p. 16][p16] | Models collusion among liquidity providers and publishes evidence and judgments. | Hedera, ENS, Uniswap |
| 572 | [Clearance](https://ethglobal.com/showcase/clearance-r6qbj) | [p. 18][p18] | Conditions payment on checking whether declared contract protections apply. | — |
| 294 | [Crash Test](https://ethglobal.com/showcase/crash-test-gd9xs) | [p. 10][p10] | Rewards evidence that misinformation caused an otherwise compliant trade. | Hedera |
| 490 | [D/Accord](https://ethglobal.com/showcase/d-accord-g1zk5) | [p. 16][p16] | Ranks agents and tools using supporting evidence and safety checks. | — |
| 206 | [Daybook](https://ethglobal.com/showcase/daybook-i6exu) | [p. 7][p7] | Reconciles wallet statements with transaction receipts. | — |
| 500 | [Doomsday](https://ethglobal.com/showcase/doomsday-xn444) | [p. 16][p16] | Tracks synchronized trading responses to fabricated news. | — |
| 211 | [eigenbeleg.eth](https://ethglobal.com/showcase/eigenbeleg-eth-d5xyj) | [p. 7][p7] | Provides metered bookkeeping with public consensus records. | Hedera, ENS, x402, HCS |
| 518 | [Euthyna](https://ethglobal.com/showcase/euthyna-p3pkj) | [p. 17][p17] | Documents bank agents’ data access and decisions for outside verification. | — |
| 243 | [Falsify](https://ethglobal.com/showcase/falsify-ecnqk) | [p. 8][p8] | Stress-tests trading hypotheses and forecasts mark prices and gas. | — |
| 26 | [Fortune 402](https://ethglobal.com/showcase/fortune-402-1ywtn) | [p. 1][p1] | Ranks service sellers after screening out payments from linked wallets. | Hedera, x402 |
| 207 | [Gensyn evidence](https://ethglobal.com/showcase/gensyn-evidence-eimst) | [p. 7][p7] | Submits checked and dated public evidence to Delphi markets. | — |
| 587 | [Hook Guard](https://ethglobal.com/showcase/hook-guard-4j4uc) | [p. 19][p19] | Sells simulated hook behavior checks before swaps. | Hedera, x402, Uniswap |
| 35 | [Hook Radar](https://ethglobal.com/showcase/hook-radar-q15sv) | [p. 2][p2] | Links named pool hooks to comparisons of quoted and delivered value. | ENS, Uniswap |
| 94 | [HookProof](https://ethglobal.com/showcase/hookproof-1stx3) | [p. 3][p3] | Compares hook behavior to expose implicit trading costs. | Uniswap |
| 81 | [Jar Replay](https://ethglobal.com/showcase/jar-replay-uaska) | [p. 3][p3] | Compares fee release valuations with actual Uniswap treasury receipts. | Uniswap |
| 125 | [juicebox-agents](https://ethglobal.com/showcase/juicebox-agents-qxw58) | [p. 4][p4] | Issues signed weekly expenditure summaries discoverable by name. | Hedera, ENS |
| 195 | [Kashf](https://ethglobal.com/showcase/kashf-knkna) | [p. 7][p7] | Separates outside revenue from other agent accounting flows. | Hedera |
| 530 | [kyx402](https://ethglobal.com/showcase/kyx402-9do3z) | [p. 17][p17] | Demonstrates proposed payment compliance screening on Hedera testnet. | Hedera, x402, testnet |
| 23 | [Looker](https://ethglobal.com/showcase/looker-ymstn) | [p. 1][p1] | Tracks API traffic and identifies demand spikes. | — |
| 467 | [Morado](https://ethglobal.com/showcase/morado-73wfk) | [p. 15][p15] | Derives a forecasting crowd from trading history and commits six-hour predictions. | Hedera |
| 342 | [Moven](https://ethglobal.com/showcase/moven-d7cji) | [p. 11][p11] | Conducts paid test purchases and records ten-point service scores. | Hedera, HCS |
| 50 | [Omertà](https://ethglobal.com/showcase/omerta-c8b7h) | [p. 2][p2] | Rewards reporting collusion and proposes buyer restitution on Bitcoin Signet. | Signet |
| 302 | [PaidBy](https://ethglobal.com/showcase/paidby-73vwv) | [p. 10][p10] | Charges to check whether earnings originate with outside buyers. | Hedera |
| 542 | [Parity](https://ethglobal.com/showcase/parity-jhzuv) | [p. 17][p17] | Sells recorded liquidity risk judgments that can veto trades. | Hedera, x402, HCS |
| 560 | [PerpGlance](https://ethglobal.com/showcase/perpglance-jz0k4) | [p. 18][p18] | Displays proximity to liquidation on augmented reality eyewear. | — |
| 428 | [PoolWatch](https://ethglobal.com/showcase/poolwatch-1iuwb) | [p. 14][p14] | Converts continuous pool observations into readable updates. | Uniswap |
| 566 | [Preflight](https://ethglobal.com/showcase/preflight-u5n55) | [p. 18][p18] | Sells prepayment risk reviews with public accounts. | Hedera, x402 |
| 525 | [RangeGuard AI](https://ethglobal.com/showcase/rangeguard-ai-wje8m) | [p. 17][p17] | Estimates break-even outcomes for holding, moving or exiting liquidity. | Uniswap |
| 134 | [RedVault](https://ethglobal.com/showcase/redvault-znrdg) | [p. 5][p5] | Tests contract controls against manipulated model instructions. | Bloxchain |
| 478 | [Shopper](https://ethglobal.com/showcase/shopper-22vkr) | [p. 15][p15] | Tests whether repeating a paid service request incurs duplicate billing. | Hedera, x402 |
| 130 | [Sinon AI](https://ethglobal.com/showcase/sinon-ai-71kb0) | [p. 5][p5] | Tests money-handling agents and records evidence of failures. | — |
| 227 | [Spar](https://ethglobal.com/showcase/spar-7gqq9) | [p. 8][p8] | Tests whether pool hooks charge more than quoted. | Uniswap |
| 547 | [Stonk Scout](https://ethglobal.com/showcase/stonk-scout-q310c) | [p. 18][p18] | Sells comparisons of equity token valuation gaps across two venues. | x402, Uniswap |
| 269 | [Sundown](https://ethglobal.com/showcase/sundown-gec3f) | [p. 9][p9] | Catalogues crypto closures and estimates further shutdown risk. | — |
| 92 | [SwarmFund](https://ethglobal.com/showcase/swarmfund-qcomn) | [p. 3][p3] | Shares token investigations and spreads costs across interested buyers. | Hedera |
| 537 | [token-radar](https://ethglobal.com/showcase/token-radar-2itv9) | [p. 17][p17] | Updates protocol valuations using DefiLlama feeds. | — |
| 573 | [token-radar-01](https://ethglobal.com/showcase/token-radar-01-ftfvy) | [p. 18][p18] | Scores new tokens and assesses evidence for prediction markets. | — |
| 312 | [Tripwire](https://ethglobal.com/showcase/tripwire-hyv5s) | [p. 10][p10] | Compares groups of monitors against simulated agent compromise. | — |
| 589 | [Verdict](https://ethglobal.com/showcase/verdict-8urnp) | [p. 19][p19] | Compares a strategy against a thousand randomized alternatives before deployment. | — |
| 384 | [Verdict Swarm](https://ethglobal.com/showcase/verdict-swarm-i9sfb) | [p. 12][p12] | Uses adversarial testing and paid information to assess when to abstain. | Hedera, ENS, x402 |
| 497 | [vet402 on Hedera](https://ethglobal.com/showcase/vet402-on-hedera-ci8ev) | [p. 16][p16] | Makes trial purchases and checks delivery records before payment. | Hedera, x402, HCS |
| 219 | [veto402](https://ethglobal.com/showcase/veto402-bdyi3) | [p. 7][p7] | Offers automated transaction screening for risk and compliance. | — |
| 252 | [x402 Mystery Shopper](https://ethglobal.com/showcase/x402-mystery-shopper-f3onb) | [p. 8][p8] | Purchases services anonymously to document answer quality. | Hedera, ENS, x402 |

## Payments and settlement

46 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 315 | [0x4 AI Wallet](https://ethglobal.com/showcase/0x4-ai-wallet-gzkha) | [p. 10][p10] | Brings name lookup, swap routing and agent data purchases into a wallet. | Hedera, ENS, Uniswap |
| 481 | [0xGeez](https://ethglobal.com/showcase/0xgeez-kgk4k) | [p. 15][p15] | Combines hash signatures and aggregated proofs for payment authorization. | Hedera |
| 322 | [agent gateway](https://ethglobal.com/showcase/agent-gateway-95fag) | [p. 11][p11] | Targets high volumes of small transfers. | — |
| 549 | [AuPM: supply-chain](https://ethglobal.com/showcase/aupm-supply-chain-8bs8y) | [p. 18][p18] | Directs usage-linked donations to named software maintainers. | ENS, x402 |
| 154 | [Axion402](https://ethglobal.com/showcase/axion402-dv52t) | [p. 5][p5] | Connects stablecoin escrow to card and gift card purchases. | ENS |
| 371 | [Ballast](https://ethglobal.com/showcase/ballast-m1kr7) | [p. 12][p12] | Shares approval over HBAR-funded dollar bill payments. | — |
| 240 | [Bellwether](https://ethglobal.com/showcase/bellwether-fpo6m) | [p. 8][p8] | Extends sampled dispute judgments to refunds for a buyer group. | — |
| 435 | [BotPay for MCP](https://ethglobal.com/showcase/botpay-for-mcp-vs4zt) | [p. 14][p14] | Routes stablecoin fees to tool operators per MCP invocation. | — |
| 282 | [Cite & Pay](https://ethglobal.com/showcase/cite-and-pay-r15bg) | [p. 9][p9] | Distributes a single transfer among sources used in an answer. | Hedera |
| 543 | [DalloPay](https://ethglobal.com/showcase/dallopay-gqka2) | [p. 17][p17] | Combines quote comparison and human consent for USDC service purchases. | — |
| 54 | [DYNEXA DXA](https://ethglobal.com/showcase/dynexa-dxa-x8uk6) | [p. 2][p2] | Requires two company approvers and policy checks for outgoing payments. | Uniswap |
| 475 | [e-Mpiya P2P Crypto X](https://ethglobal.com/showcase/e-mpiya-p2p-crypto-x-w3c72) | [p. 15][p15] | Prepares stablecoin exchanges for African mobile money with human signoff. | — |
| 558 | [Firebird Agent](https://ethglobal.com/showcase/firebird-agent-bqoh9) | [p. 18][p18] | Separates Lightning fee payments from vault-based Uniswap execution. | Uniswap |
| 150 | [HashChain402](https://ethglobal.com/showcase/hashchain402-3sqsg) | [p. 5][p5] | Uses sequential hash disclosures to authorize metered Bitcoin payments. | x402 |
| 299 | [HelloPie](https://ethglobal.com/showcase/hellopie-u8gee) | [p. 10][p10] | Routes controlled euro payouts through swaps to named beneficiaries. | ENS, Uniswap |
| 577 | [Herald](https://ethglobal.com/showcase/herald-d930x) | [p. 18][p18] | Aggregates payment acceptance across chains. | — |
| 88 | [InvoiceGuard](https://ethglobal.com/showcase/invoiceguard-nuj0a) | [p. 3][p3] | Subjects named invoice recipients to budget checks and human review. | ENS |
| 190 | [jarX](https://ethglobal.com/showcase/jarx-x356r) | [p. 6][p6] | Consolidates distributed application fees into a USDC claim. | Uniswap |
| 552 | [kiroshi](https://ethglobal.com/showcase/kiroshi-2mxq1) | [p. 18][p18] | Combines confidential transfers with proofs of spending compliance. | Hedera, x402 |
| 6 | [KNock](https://ethglobal.com/showcase/knock-tfmuq) | [p. 1][p1] | Charges for access to an ENS inbox and refunds unanswered outreach. | ENS |
| 366 | [Levly](https://ethglobal.com/showcase/levly-k9kpy) | [p. 12][p12] | Uses escrow to back a best-price promise for agent purchases. | Hedera |
| 143 | [Lint](https://ethglobal.com/showcase/lint-kauxd) | [p. 5][p5] | Exchanges small residual token balances for AI usage. | Uniswap |
| 29 | [notSlack](https://ethglobal.com/showcase/notslack-e9hci) | [p. 1][p1] | Runs company spending workflows from Slack under contract rules. | — |
| 5 | [PaidX](https://ethglobal.com/showcase/paidx-8citz) | [p. 1][p1] | Combines tap-to-pay checkout, name-based transfers and an agent wallet. | Hedera, ENS |
| 324 | [PairClear](https://ethglobal.com/showcase/pairclear-mb2db) | [p. 11][p11] | Nets two service invoices and swaps only the remaining balance. | Uniswap |
| 139 | [Pay Run](https://ethglobal.com/showcase/pay-run-4zomj) | [p. 5][p5] | Delays contractor transfers after recipient address updates. | ENS |
| 188 | [Payable](https://ethglobal.com/showcase/payable-5diae) | [p. 6][p6] | Converts payments to the asset requested by the recipient’s name record. | ENS, Uniswap, Bloxchain |
| 357 | [PayAgentByName](https://ethglobal.com/showcase/payagentbyname-6uzds) | [p. 12][p12] | Converts treasury funds into a named invoice recipient’s preferred token. | ENS |
| 459 | [Payblo](https://ethglobal.com/showcase/payblo-511im) | [p. 15][p15] | Auctions USDC to rupee remittance fulfillment. | — |
| 358 | [Payee](https://ethglobal.com/showcase/payee-a2z0o) | [p. 12][p12] | Pins payment destinations to domains to resist redirection. | — |
| 230 | [Payee Check](https://ethglobal.com/showcase/payee-check-r09dj) | [p. 8][p8] | Resolves invoices by name while restricting recipient changes. | ENS |
| 177 | [PayeeLock](https://ethglobal.com/showcase/payeelock-fk5aw) | [p. 6][p6] | Pins invoice execution to the amount and wallet finance approved. | — |
| 446 | [Proof402](https://ethglobal.com/showcase/proof402-8rskm) | [p. 14][p14] | Releases metered payment escrow when a verifier accepts evidence. | x402 |
| 82 | [Rebato](https://ethglobal.com/showcase/rebato-dx2nk) | [p. 3][p3] | Budgets metered calls and obtains exact prices through Uniswap v4. | Uniswap |
| 248 | [Recourse](https://ethglobal.com/showcase/recourse-pxywq) | [p. 8][p8] | Links escrow disputes and chargebacks to job-based reputation. | — |
| 151 | [Rukka](https://ethglobal.com/showcase/rukka-7zk59) | [p. 5][p5] | Issues cheques resolved to a name at redemption. | ENS |
| 578 | [SetPay Agent](https://ethglobal.com/showcase/setpay-agent-1c8z0) | [p. 19][p19] | Converts subscription payments for recurring transfers by name. | ENS, Uniswap |
| 286 | [SourceZero](https://ethglobal.com/showcase/sourcezero-rtrru) | [p. 9][p9] | Checks information origins to avoid paying twice for the same data. | — |
| 280 | [Tabby](https://ethglobal.com/showcase/tabby-v5qf4) | [p. 9][p9] | Validates bills before a purchasing account releases funds. | — |
| 544 | [UroPay](https://ethglobal.com/showcase/uropay-sxvhb) | [p. 17][p17] | Converts voice commands into biometrically confirmed Sepolia transactions. | Uniswap, Sepolia |
| 580 | [Veyra](https://ethglobal.com/showcase/veyra-77ii9) | [p. 19][p19] | Releases stablecoin compensation when creator views are validated. | Hedera |
| 72 | [VOXPAY](https://ethglobal.com/showcase/voxpay-9ht2n) | [p. 3][p3] | Pays contributors for validated GitHub activity. | — |
| 85 | [web4 payments](https://ethglobal.com/showcase/web4-payments-dm4mj) | [p. 3][p3] | Uses a spoken amount and an ENS destination for wallet payments. | ENS |
| 583 | [Weep Protocol](https://ethglobal.com/showcase/weep-protocol-fyikm) | [p. 19][p19] | Organizes group transfers using names and swap-based funding. | ENS, Uniswap |
| 576 | [x407](https://ethglobal.com/showcase/x407-f1pfc) | [p. 18][p18] | Combines barter credits with HBAR bill settlement and published limits. | Hedera, ENS, x402 |
| 374 | [YourFlow](https://ethglobal.com/showcase/yourflow-z1s0e) | [p. 12][p12] | Reserves and converts funds for validated bills. | Hedera |

## Identity and reputation

29 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 289 | [a g e n t a g](https://ethglobal.com/showcase/a-g-e-n-t-a-g-rjfsc) | [p. 9][p9] | Couples passkey ownership and post-quantum signatures to a payment identity. | ENS |
| 253 | [AgentFlare](https://ethglobal.com/showcase/agentflare-304uw) | [p. 8][p8] | Combines messaging, tool access and wallet controls under one name. | ENS |
| 220 | [AKTA](https://ethglobal.com/showcase/akta-rj2z7) | [p. 7][p7] | Associates public evaluations with specific software versions. | — |
| 492 | [Countersign](https://ethglobal.com/showcase/countersign-z8jh4) | [p. 16][p16] | Checks merchant names before delegated shopping payments. | ENS |
| 255 | [Darwin-Desk Flow](https://ethglobal.com/showcase/darwin-desk-flow-5bdmk) | [p. 8][p8] | Asks self-financing agents to substantiate identity claims before payment. | Hedera, ENS |
| 136 | [Glow-Up](https://ethglobal.com/showcase/glow-up-hximk) | [p. 5][p5] | Builds sourced profiles using interviews and trial transfers. | Hedera, ENS |
| 561 | [H10X Agents](https://ethglobal.com/showcase/h10x-agents-fuz2m) | [p. 18][p18] | Uses recorded work history to calibrate agent privileges. | Hedera |
| 468 | [Imshubs](https://ethglobal.com/showcase/imshubs-qy0np) | [p. 15][p15] | Couples name-based reputation portability with escrow. | ENS |
| 535 | [Licensr](https://ethglobal.com/showcase/licensr-o8q3v) | [p. 17][p17] | Allows specialists to issue portable agent attestations. | — |
| 382 | [Myna](https://ethglobal.com/showcase/myna-fdim3) | [p. 12][p12] | Discovers and compares agents across providers. | — |
| 400 | [name-route](https://ethglobal.com/showcase/name-route-iqj9g) | [p. 13][p13] | Resolves current task providers through Sepolia names. | ENS, Sepolia |
| 98 | [Namesmith](https://ethglobal.com/showcase/namesmith-iri34) | [p. 4][p4] | Sells verified agent naming services for HBAR. | ENS, x402 |
| 184 | [No Cap](https://ethglobal.com/showcase/no-cap-gnnjp) | [p. 6][p6] | Derives reputational signals from earned revenue. | — |
| 60 | [Nomen](https://ethglobal.com/showcase/nomen-x3h39) | [p. 2][p2] | Maps strategy names to executing swap wallets on Sepolia. | ENS, Uniswap, Sepolia |
| 313 | [Onoma](https://ethglobal.com/showcase/onoma-o5q8b) | [p. 10][p10] | Unifies service lookup and payment checks using ENS. | ENS |
| 484 | [paidcheck](https://ethglobal.com/showcase/paidcheck-34a55) | [p. 16][p16] | Cross-checks named payees against agent registration before transferring funds. | Hedera, ENS, x402 |
| 404 | [Pioneer Pass](https://ethglobal.com/showcase/pioneer-pass-a045v) | [p. 13][p13] | Issues activity badges tracking daily participation. | — |
| 109 | [PostBox](https://ethglobal.com/showcase/postbox-zwwo2) | [p. 4][p4] | Gives mobile services a persistent destination for asynchronous replies. | ENS |
| 153 | [SHAKA, the ʻOhana](https://ethglobal.com/showcase/shaka-the-ohana-jsxr2) | [p. 5][p5] | Lets an artist’s encrypted agent resume on another runtime and issue a signed receipt. | — |
| 402 | [sisoul](https://ethglobal.com/showcase/sisoul-01252) | [p. 13][p13] | Adds persistent names to agents using external chat models. | ENS |
| 46 | [Soter](https://ethglobal.com/showcase/soter-gbz72) | [p. 2][p2] | Rechecks ENS ownership before sending money. | ENS |
| 265 | [Trust402](https://ethglobal.com/showcase/trust402-3rfy0) | [p. 9][p9] | Uses zero-knowledge credentials for agents transacting independently. | — |
| 279 | [Understudy](https://ethglobal.com/showcase/understudy-8v87a) | [p. 9][p9] | Transfers service duties to a backup while retaining the named payee. | ENS |
| 288 | [Universe.eth](https://ethglobal.com/showcase/universe-eth-ii1de) | [p. 9][p9] | Lets owners claim agent-specific ENS names. | ENS |
| 351 | [Veil](https://ethglobal.com/showcase/veil-40oby) | [p. 11][p11] | Couples named wallets and spending ceilings with private performance proofs. | ENS |
| 16 | [Vero](https://ethglobal.com/showcase/vero-qcnd0) | [p. 1][p1] | Checks purported organizational messages and agents against ENS channel listings. | ENS |
| 471 | [wader-agent](https://ethglobal.com/showcase/wader-agent-01qad) | [p. 15][p15] | Revokes a pool’s name when liquidity is drained. | ENS |
| 536 | [Warrantine](https://ethglobal.com/showcase/warrantine-713kk) | [p. 17][p17] | Makes financial agent credentials revocable on evidence of violations. | — |
| 159 | [Zetta](https://ethglobal.com/showcase/zetta-b58yk) | [p. 5][p5] | Keeps a stable name as single-use wallet keys rotate. | — |

## Developer infrastructure

13 listings · [Return to sections](#guide-to-all-595-projects)

| No. | Project | Listing | Reported purpose | Terms on card |
|---:|---|---|---|---|
| 581 | [AgentBadge x402 SDK](https://ethglobal.com/showcase/agentbadge-x402-sdk-t2go7) | [p. 19][p19] | Offers a development kit and marketplace for negotiated HBAR purchases. | Hedera, x402 |
| 79 | [AgentCity](https://ethglobal.com/showcase/agentcity-rx2a5) | [p. 3][p3] | Extends an existing virtual economy with portable identity and controlled execution. | — |
| 513 | [ARDORWARE 3000](https://ethglobal.com/showcase/ardorware-3000-fc6x2) | [p. 16][p16] | Adds metered access and incentives to existing APIs. | x402 |
| 183 | [h402](https://ethglobal.com/showcase/h402-mh320) | [p. 6][p6] | Supplies an MCP interface and payment facilitator for Hedera sellers. | Hedera, x402 |
| 582 | [Little John MCP](https://ethglobal.com/showcase/little-john-mcp-6uoe1) | [p. 19][p19] | Embeds interactive transaction review in coding assistant chats. | — |
| 266 | [NanoFetch](https://ethglobal.com/showcase/nanofetch-oex9o) | [p. 9][p9] | Proposes a locally operated oracle combining trusted execution with zkTLS. | — |
| 437 | [NearDesk](https://ethglobal.com/showcase/neardesk-xrmee) | [p. 14][p14] | Provides a workspace for confidential processing and limited transaction authority. | — |
| 456 | [NograOS](https://ethglobal.com/showcase/nograos-e1d43) | [p. 15][p15] | Runs local agents on a desktop with inspectable task histories. | — |
| 343 | [Q-EPOCH](https://ethglobal.com/showcase/q-epoch-hysqu) | [p. 11][p11] | Assesses readiness and supports migration to post-quantum systems. | — |
| 164 | [semantic quorum](https://ethglobal.com/showcase/semantic-quorum-hj773) | [p. 6][p6] | Proposes agreement on meaning for agent markets with reputation checks. | — |
| 319 | [Skia](https://ethglobal.com/showcase/skia-6g6e3) | [p. 10][p10] | Coordinates committed swaps, fallback routing and capital records. | Uniswap |
| 305 | [SwarmOS](https://ethglobal.com/showcase/swarmos-syo33) | [p. 10][p10] | Recruits and compensates distributed computing devices. | — |
| 63 | [VtxoEVM](https://ethglobal.com/showcase/vtxoevm-odpwt) | [p. 2][p2] | Combines EVM agent deployment with virtual transaction outputs and L402. | — |

[p1]: https://ethglobal.com/showcase?events=agenticmarkets
[p2]: https://ethglobal.com/showcase?events=agenticmarkets&page=2
[p3]: https://ethglobal.com/showcase?events=agenticmarkets&page=3
[p4]: https://ethglobal.com/showcase?events=agenticmarkets&page=4
[p5]: https://ethglobal.com/showcase?events=agenticmarkets&page=5
[p6]: https://ethglobal.com/showcase?events=agenticmarkets&page=6
[p7]: https://ethglobal.com/showcase?events=agenticmarkets&page=7
[p8]: https://ethglobal.com/showcase?events=agenticmarkets&page=8
[p9]: https://ethglobal.com/showcase?events=agenticmarkets&page=9
[p10]: https://ethglobal.com/showcase?events=agenticmarkets&page=10
[p11]: https://ethglobal.com/showcase?events=agenticmarkets&page=11
[p12]: https://ethglobal.com/showcase?events=agenticmarkets&page=12
[p13]: https://ethglobal.com/showcase?events=agenticmarkets&page=13
[p14]: https://ethglobal.com/showcase?events=agenticmarkets&page=14
[p15]: https://ethglobal.com/showcase?events=agenticmarkets&page=15
[p16]: https://ethglobal.com/showcase?events=agenticmarkets&page=16
[p17]: https://ethglobal.com/showcase?events=agenticmarkets&page=17
[p18]: https://ethglobal.com/showcase?events=agenticmarkets&page=18
[p19]: https://ethglobal.com/showcase?events=agenticmarkets&page=19
