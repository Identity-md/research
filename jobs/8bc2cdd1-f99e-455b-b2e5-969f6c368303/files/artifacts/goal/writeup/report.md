**Identity.md ($IMD): a working AI network, with the investment case still ahead of its economics**

Independent investment assessment dated **2 December 2026**. Economic cutoff: **00:00 UTC**, except explicitly identified later market quotes and product observations. Scenario anchor: **$1.60 per IMD** and **0.49 ETH per NFT seat**, as requested.

**Verdict.** IMD is a credible early product and network experiment with **weak, discretionary service-linked token accrual today**. Its recent incentive system relies heavily on trading activity and allocations of newly launched tokens, while ordinary work consumes capacity supplied by seat holders. It has a plausible route to becoming a sustainable AI economy, but the public evidence does not yet establish that outcome.

The requester's approximately 20-agent research experience for 0.5 IMD is meaningful evidence of utility. Delivered research, recurring oracle integrations, continued releases and persistent seats warrant taking the opportunity seriously before mature adoption. They do not establish that goal's cost, profitability or a contractual benefit to passive holders.

At the requested price, the properly consolidated outstanding supply implies **$11.33 million effective FDV**, with a narrowly defined free-float value of **$5.84–$6.58 million**. That is small enough for successful distribution and an improved economic design to matter greatly. Nevertheless, the latest 30 days contain only **684.5 IMD of event-supported service receipts** from **210 sending addresses**. Those receipts were worth approximately **$1,744 at receipt-day prices**, or **$1,095.20 when all are marked at $1.60**. These are gross intake measures, not audited external-customer sales or profit.

My judgment is **venture-style exposure to execution and economic redesign**, rather than income. The token is simpler for passive investors; the NFT adds operating costs and resale risk. Pricing and settlement are repairable. The fundamental test is whether competitive customer prices fund reliable, permitted compute **and surplus that accrues to IMD**. Useful software can survive even if that test fails.

**Evidence basis and measurement rules.** This synthesizes the goal notes and 30 handed research/merge results, covering 47 accepted items across 19 settled batches. Acceptance is not certification; later reconciliations supersede earlier estimates. Selected Base/Ethereum supply, custody and payee reads, capabilities, and one cost response were reproduced during writing. This is not a fresh exhaustive census or company audit. Public sources are linked beside findings.

The rolling windows are **3 September–2 December 2026 (90 days)** and **2 November–2 December (30 days)**, using logs after the opening block through the closing block. Calendar October/November comparisons are labeled separately. Chain pins are:

| Chain | 90-day opening | 30-day opening | Closing block |
|---|---:|---:|---:|
| Ethereum | 25,893,051 | 26,323,364 | 26,538,707 |
| Base | 50,802,126 | 53,394,126 | 64,896,126 |
| Robinhood Chain, ID 4663 | 52,978,932 | 103,783,401 | 127,738,745 |

Ethereum pins fall one second before the boundary; Base's closing and Robinhood's pins fall on it. IMD amounts divide raw units by 10^18 and round for display. A *receipt* is a payment transfer; a *payer* is an address; a *goal* generates items/reviews; a *customer* is an independent person or organization. These units differ. “Unverified” means unknown, not zero.

**1. Supply and valuation: count bridge claims once.**

IMD began as Fren Pet on Base in 2023, later becoming VIBE/IMD. Base escrow backs the Ethereum and Robinhood representations. Consequently, adding the three ERC-20 `totalSupply()` values inflates global supply. The contracts, rather than the ticker displayed by a market website, identify the asset. [Official cross-chain addresses][docs]; [Base token source][base-token]; [bridge source][bridge].

| Asset or custody account | Chain | Address |
|---|---|---|
| Original token | Base | `0xFF0C532FDB8Cd566Ae169C1CB157ff2Bdc83E105` |
| Bridged IMD | Ethereum | `0xD34a99Bc0f67aE1bbd63C660e6d0b0dd03E263B7` |
| Bridged IMD | Robinhood | `0x5F7Bb59365ce557C26dbcAa4EE9d39A4b95B7127` |
| Base bridge lockbox | Base | `0xab152db8aaC047b6757fFCF495FfE88d7712690A` |
| sIMD vault | Ethereum | `0x9efa934d9fad4ae28c998a40195646b965a97247` |
| Seat NFT | Ethereum | `0x0000ec93127baa929e58e97dd0095a2bfb38ec1d` |

At the cutoff, the reconciled supply is:

| Quantity | IMD | Treatment |
|---|---:|---|
| Original mint | 10,000,000 | Historical issuance |
| Cumulative canonical destruction | 2,921,668.393714 | Already removed from supply; includes Fren Pet history |
| **Canonical outstanding supply, S** | **7,078,331.606285997742110669** | Base `totalSupply`; the effective-FDV denominator |
| Base bridge escrow | 4,292,371.013860 | Backing, not additional supply |
| Base outside that escrow | 2,785,960.592426 | Original-chain live balance |
| Ethereum issued | 4,221,647.675042 | Remote representation |
| Robinhood issued | 70,599.375748 | Remote representation |
| **Three-chain live total** | **7,078,207.643216** | Base outside escrow + Ethereum + Robinhood |
| Residual to canonical supply | 123.963070 | Reconciled below; not another burn |

Calculation: `7,078,331.606286 − 4,292,371.013860 + 4,221,647.675042 + 70,599.375748 = 7,078,207.643216`. The **123.96307 IMD** residual comprises **20 legacy-chain tokens** (9 Arbitrum, 11 HyperEVM), **101.96307 stalled bridge-release claims**, and **2 deposited into escrow without a bridge send**. Canonical issuance retains all three; five-chain live supply adds only the 20. Claim recovery and exhaustive exclusion of remote mint paths remain unverified. Bridge administration is configurable. [Bridge implementation][bridge]; [Ethereum OFT source][eth-token-source].

Staking and low float are different from destruction:

| Definition at cutoff | IMD | Value at $1.60 |
|---|---:|---:|
| **Canonical outstanding / effective FDV** | **7,078,331.6063** | **$11,325,330.57** |
| Direct dead-address balances, still in issuance | 959.7206 | $1,535.55 |
| sIMD underlying | 2,000,693.6336 | $3,201,109.81 |
| Broad circulating, inclusive convention | 7,077,259.8916 | $11,323,615.83 |
| Broad circulating, restrictive convention | 6,186,556.2653 | $9,898,490.02 |
| Identified pool/manager inventory | 488,707.7989 | $781,932.48 |
| Project-linked IMD custody screen | 472,848.7607 | $756,558.02 |
| **Narrow free-float screen** | **3,651,435.2604–4,115,017.7291** | **$5,842,296.42–$6,584,028.37** |

Inclusive circulation starts with five-chain live supply, excluding direct dead balances, negligible precompile custody and **8.0306 IMD backing dead sIMD shares**. Restrictive circulation also excludes tagged project balances, **201,062.6171 time-unvested tokens** and **216,792.2486 in game reserves**. Uncertain ownership/liabilities make these definitions, not a certified interval.

The narrow upper float subtracts redeemable vault assets, pool custody and tagged balances from inclusive circulation; the lower also removes the entire **246,790.2201 vesting reserve** and the game reserve. Pools and stake remain economically liquid. **28.27% of issuance is staked**, redeemable after one block; vault ownership was renounced and it was unpaused. [Vault][vault]; [vesting][vesting].

Here, *effective FDV* means `S × price`, since historical burns already reduce S. A second convention excluding direct dead balances gives **$11,323,795.02**, only about $1,536 less. Neither convention subtracts staking or treasury twice. The $16 million implied by the original 10 million mint is not the current outstanding-supply valuation.

**Burns are real, but their origin and pace matter.**

| Canonical destruction | Last 30 days | Last 90 days |
|---|---:|---:|
| Base supply decrease, IMD | **11,142.689230** | **78,139.425028** |
| Share of opening supply | 0.1572% | 1.0919% |
| Average IMD/day | 371.423 | 868.216 |
| Through BaseBurnReceiver | 8,085.241301 | 72,234.255115 |
| Fren Pet route | 3,048.047929 | 5,862.769913 |
| Other canonical burn routes | 9.4 | 42.4 |
| Direct service-payee-origin destruction, attribution estimate | 731.0–731.1 | 1,375 |
| Direct payee path / global destruction | about 6.56% | about 1.76% |

The prior 60 days burned **66,996.735798 IMD**, or **1,116.612/day**. The latest daily pace is **66.74% lower**. Cumulative destruction is 29.22% of original issuance, but attributing three years of Fren Pet burns to today's AI customers would be misleading. Likewise, a founder's earlier 25,000-IMD/day aspiration is not the measured current rate.

Canonical burns equal opening minus closing Base supply: **7,089,474.295516 − 7,078,331.606286** over 30 days, and **7,156,471.031314 − 7,078,331.606286** over 90. The smaller 90-day *three-chain live* decline of 78,092.026412 is explained by a **47.398616 IMD** bridge transfer in flight at the opening boundary. Remote zero-address transfers matched OFT bridge debits; they are not an additional layer of destruction. Later Base burn-log research closes the coverage gap left by the initial service-attribution report. [Opening bridge transfer][inflight]; [example completed Base burn][base-burn]; [legacy game burn mechanics][fp-burn].

**Treasury and sale pressure.** Public role labels establish control relationships, not legal ownership or unrestricted company cash. The strongest replicated findings are:

| Public role / balance | Economic significance |
|---|---|
| Legacy distributor owner `0x34325…1266`: **463,878.2946 IMD** | 6.55% of issuance; most of the 472,848.7607 tagged screen. Ultimate beneficiary and sale restrictions unverified. |
| Service payee `0x4e0f…adbc`: **98 IMD on Ethereum + 0.5 on Robinhood** | Small closing balance reflects sweeps, not necessarily a small total treasury. |
| LP-fee collector / legacy team payee `0xe764…9095`: about **7,963.7742 IMD** across the three chains | Also held about **90.4514 ETH/WETH combined** across the chains; operating obligations are unknown. |
| Vesting reserve: **246,790.2201 IMD** | **45,727.6030 already claimable**, **201,062.6171 still locked** at cutoff. Beneficiary-backed reserve, not free treasury cash. |
| Game reserve: **216,792.2486 IMD** | Player liabilities and withdrawable surplus are unverified. |

The vesting contract began **1 December, 02:56:41 UTC**, releases 25% initially and the remainder linearly over **65 days through 4 February 2027**. It therefore creates potential float expansion even while total supply falls. The contract's 65-day schedule supersedes a 60-day announcement. Existing stake can also return to market, and withdrawing LP positions can remove depth. [Vesting code][vesting]; [legacy distributor code][legacy-distributor].

A flagged balance-sheet report estimates **$0.91m of seven-wallet gross assets plus $0.99m of LP claims**. These **qualified, unaudited estimates** depend on IMD/ETH marks and unknown liabilities; they establish neither runway nor a redemption floor. LP claims overlap pool inventory. Its approximately 60% main-pool active-liquidity control estimate is also qualified; POOL4's documented owner withdrawal powers establish control risk independently. [POOL4 documentation][pool4].

The full-window holder study estimates **51,531.7032 IMD** sold through legacy swap-backs over 90 days; the later balance-sheet study covers **37,690.5154**, a minimum with an early scan gap. Owner swaps of 725 IMD bought ecosystem tokens, rather than extracting that amount in cash. Exchange-bound ETH transfers alone prove neither IMD liquidation nor misuse. These findings identify funding/overhang risk. [Example swap-back][swapback].

**Market practicality.** Later on 2 December, the main Ethereum pool was quoted around **$1.54–$1.56**, with an onchain-derived mark of **$1.5555 at block 26,541,006 (07:42:11 UTC)**. At that mark the cutoff supply implies **$11.010 million FDV**. The 1 December daily close was about $1.583; these are different timestamps, not a pricing contradiction. Chain-local “FDVs” near $6.5 million on Ethereum omit original-chain and other remote balances. CoinGecko retains the legacy **Fren Pet** listing; its separate **IMD6900** asset is unrelated. [Main-pool data][main-pool]; [legacy CoinGecko listing][cg-fp].

A later-block simulation estimated $10,000/$50,000/$250,000 main-pool sales would return **$9,719/$45,227/$161,046**, including the 1.099% fee, with marginal price declines of 3.5%/16.6%/60.2%. These fixed-liquidity, single-pool estimates exclude MEV/alternative routing. Market capitalization is not exit value; thin float amplifies both directions.

**2. The pricing paradox is configurable, but no verified dollar-pricing policy was found.**

**Yes, the fee is adjustable.** Intake v1/v2 expose owner-only `setPrice(action, asset, amount)`. The EOA owner can immediately change prices/payee without a contract-level timelock or multisignature requirement. This mapping sets direct-request floors; signed quotes and HTTP x402 have separate paths. Repricing must synchronize quotation and fulfillment. [Intake v2][intake]; [capabilities][capabilities].

The price-history study found **activations, not repricing of enabled tariffs**. The job floor stayed 0.5 IMD from **14 October**. Both mainnet v2 contracts enabled `goal.start` at 0.5 on **1 December around 20:56 UTC**, superseding x402-only documentation. Successful onchain goal fulfillment before cutoff remains unverified. [Job PriceSet][job-price]; [goal PriceSet][goal-price].

The published 0.5 IMD research-only goal covers up to **50 items and five planning rounds**; separately purchased contracts/sites/media add fees. The contracts can collect other ERC-20s or native coin, but inspected production capabilities advertise **IMD**. Technical collection capability is not a deployed checkout. No verified founder commitment to USD targeting, automatic price adjustment or stablecoin service payments was found.

Coverage includes **56 outgoing Ethereum announcement messages**, latest **12 October**, docs, GitHub and partial X mirrors; complete X and gated chats were unavailable. Later mirrored references to imdUSD pairing/decaying launchpad fees concern different mechanisms. An “institutional call” claim was **@yadfarms's**, not the founder's, with no signed partner identified. None establishes a service-pricing policy. [Official channel index][awesome]; [announcement wallet][announcements].

At a fixed token tariff, dollar price is simply `0.5 × P`. It becomes **$4 at $8/IMD, $8 at $16, $20 at $40, and $80 at $160**. Token appreciation can therefore deter buyers, especially users making repeated oracle calls or resellers with fixed customer prices. A $20 complex research goal could still be competitive if quality and reliability justify it; the current evidence does not measure willingness to pay at that level.

Across ten complete weeks, dollar fee and receipts/day had **Spearman correlation +0.733**, with trading/launch activity moving together. Maximum fee equivalents were **$4.66 weekly average, $6.03 daily close and $7.34 intraday**. Concentrated buyers used services at several dollars; demand at $20 is untested. The shared speculative cycle prevents a causal elasticity inference. [Pool candles][ohlcv]; [price cross-check][llama-price].

**What dollar pricing changes for holders.** Consider an explicitly hypothetical **100,000 paid admissions/month at $0.80 each**, with no refunds. Gross dollar receipts remain $80,000:

| IMD price | IMD charged per admission | Monthly IMD throughput | Hypothetical 25% of gross retired, IMD/month |
|---|---:|---:|---:|
| $1.60 | 0.5 | 50,000 | 12,500 |
| $8 | 0.1 | 10,000 | 2,500 |
| $16 | 0.05 | 5,000 | 1,250 |
| $40 | 0.02 | 2,000 | 500 |
| $160 | 0.005 | 500 | 125 |

Formulas: `token fee = $0.80/P`, `throughput = $80,000/P`, and hypothetical retirement `= 0.25 × $80,000/P`. The last column always represents **$20,000/month** at the assumed price. It is neither current policy nor evidence that $60,000 would cover operating costs. Maintaining the original token throughput at a 25-fold higher price requires 25-fold more admissions, unless capture changes.

USD pricing can improve conversion/retention. Variable IMD settlement preserves a payment role; stablecoin-funded buy-and-burn can create acquisition demand. Stablecoin checkout without IMD linkage can instead let the product grow without the token. Immediate resale to fund costs offsets settlement buying, while fast reuse reduces required working balances.

The sustainable formulation is **holder allocation = β × max(net service receipts − full operating cost, 0)**, and tokens purchased/retired `= allocation/P`. For example, a hypothetical $0.80 service with $0.60 total cost leaves $0.20 surplus. Allocating 25% of that surplus retires **$0.05 per admission**, only **6.25% of gross**, or $5,000/month at the assumed volume. At $40/IMD that buys 125 IMD. Burning all gross receipts leaves no service-funded worker budget. Dollar pricing fixes customer price volatility; it cannot manufacture a surplus.

**3. Revenue, paid usage and value accrual.**

The ledger scans IMD into the payee, joins Intake/Permit2 events, deduplicates chain/transaction/log index and checks empty Base ranges with controls. Two demand studies reproduce Ethereum/Robinhood totals. [Intake definitions][api-docs]; [Ethereum receipt][payment-example]; [Robinhood receipt][rhc-payment].

| Measurement | 30 days | 90 days |
|---|---:|---:|
| Ethereum event-supported service receipts | 1,240 / 658.5 IMD | 7,565 / 3,939 IMD |
| Robinhood event-supported service receipts | 52 / 26 IMD | 199 / 99.5 IMD |
| Base receipts into this payee | 0 | 0 |
| **All-chain event-supported service total** | **1,292 / 684.5 IMD** | **7,764 / 4,038.5 IMD** |
| Additional plain transfers, no payment event | 0 | 3 / 1.5 IMD |
| All inbound receipts | 1,292 / 684.5 IMD | 7,767 / 4,040 IMD |
| Distinct sending addresses, cross-chain union | **210** | **741** |
| All inbound marked uniformly at $1.60 | **$1,095.20** | **$6,464.00** |
| Estimated value using each receipt day's pool close | **about $1,744** | **about $26,984** |

Daily-close estimates use a common Ethereum pool mark across chains; they are not realized cash. The 30-day figure sums rounded weekly estimates, and 90 days includes 1.5 unclassified IMD. Event-supported 90-day receipts at $1.60 equal **$6,461.60**. No onchain refund to ordinary payers was observed; offchain refunds, expenses and profit remain unverified.

The later live **8,778 paid-orders** counter is all-time and not reconciled to this ledger. Do not add it to receipts. Earlier counts of 17,433 jobs or 9,698 oracle requests likewise describe different entities/scopes, not customers. Completion does not establish satisfaction. [Health counter][health]; [entity definitions][api-docs].

The earlier action join labels the 30-day receipts as **502 oracle payments, 5 schedule purchases/top-ups, 669 jobs/continuations/workflows, 70 launches, 45 goals and 1 unclassified payment**. The 502 oracle receipts bought **504 questions**; the five schedule receipts prepaid **22 runs**. The 45 goal payments totaled **51.5 IMD**, consistent with separately purchased child deliverables. This join is useful but less fully reproduced than the financial control totals; the 90-day join leaves **2,114 receipts unclassified**, partly because wallet API histories cap at 100. Do not extrapolate a precise 90-day research-sales share from it.

**Demand is recurring but contracting and concentrated.** Calendar **October** had **5,927 receipts, 3,079.5 IMD and 508 active payer addresses**. **November** had **1,337 receipts, 705 IMD and 227 addresses**. The IMD amount fell **77.11%**. Across the rolling windows, receipts averaged **43.1/day** recently versus **107.9/day** in the preceding 60 days. The largest 90-day payer made **1,550 receipts**, almost 20% of the total, and paid nothing in the latest 30 days.

Of 100 September-cohort addresses, **27 paid in a later month**. Of **483 first observed in October, 63 paid in November (13.0%)**. Seven paid in all three months: the owner, three current seat holders and three other wallets. These are repeat-wallet signals, not customer retention rates: wallets can multiply people or aggregate them. November's one-day follow-up is insufficient to measure retention.

In 30 days, **168 residual plain-wallet payers made 569 receipts and paid 296 IMD**, outside the owner/seat/app/other-contract classes. A recurrence screen finds 91 candidates, not a lower bound of independent customers. Seat ownership does not prove team affiliation. **Independent paying people/businesses remain uncounted**; absence of public identity proof is not absence of outside demand.

**Recurring applications show integration, with important funding qualifications.**

| Application | Demonstrated public use | What it does and does not establish |
|---|---|---|
| **imdUSD OracleAsker** | 274 purchases / 137 IMD over 30 days; 266 delivered answers successfully relayed to feeds | 232 requests were funded by its own treasury; 42 by 13 caller addresses. Treasury receives launch/pool fees. Caller-funded spend is 21 IMD, with independence unverified. A working recurring integration, not 274 customers. |
| **HamsterHour** | 175 purchases / 87.5 IMD over 30 days, concentrated 2–9 November | 154 no-result failures, 20 paired settlements and one unresolved request across 23 game windows. Only 3.306 IMD of contemporaneous game fees funded the oracle reserve; about 96.22% of spend drew down earlier reserve funding associated with HAMSTER trading. |
| **IMD Picks** | Two matched research purchases/deliveries on 29–30 November | Same developer wallet; 2 IMD checkout gross became 1 IMD treasury, 0.5 IMD to a dead address and 0.5 IMD to developers. Production use, not independently established external demand. |
| **NIGHTSHIFT** | Two 0.5 IMD audits on 18 October, linked to published reports | Real non-launch service procurement by one project; outside the 30-day window. Downstream USDC sales are not reconciled, and the marketplace was paused at inspection. |
| **Neighbor / Lobby** | A public 100-credit/$1 video interface; two later backend payments and completed video records on 2 December | After cutoff. Payment/job linkage rests on payer and timing; purchased versus promotional credits and independent customers are unverified. UI pricing alone proves no dollar revenue. |

Sources: [imdUSD contracts][imdusd-contracts] and [oracle binding][imdusd-binding]; [HamsterHour implementation][hamster]; [Picks receipt][picks-tx] and [delivered job][picks-job]; [NIGHTSHIFT evidence][nightshift] and [catalog status][nightshift-catalog]; [Neighbor interface][neighbor-ui] and [video job][neighbor-job]. The commercial-checkout result carries an unexplained source flag, so its selected examples are qualified evidence and do not drive the financial totals.

The two oracle apps account for **449/502 = 89.44% of labeled oracle payments**, but **449/1,292 = 34.75% of all 30-day receipts**. Those denominators answer different questions. imdUSD's outstanding stablecoin supply also fell from approximately **108,963 to 39,543** during the window. HamsterHour's wagers are deposits and recyclable principal, not revenue. These qualifications matter: a crypto-native application can be a legitimate first customer while its ability to keep paying still depends on speculative trading.

**Where the payments go.** All service intake initially goes to **`0x4e0fa57bde726079356537e2f34d671e9f41adbc`**, an EOA. The intake transaction has no automatic research-worker wage or service burn split. Later transfers are discretionary. Combining the Ethereum and Robinhood payee-origin accounting gives the following disposition of **4,040 IMD** received over 90 days, including the 1.5 unclassified IMD:

| Destination/state at cutoff | IMD | Share of the 4,040 IMD |
|---|---:|---:|
| Direct payee → burn pipeline, completed on Base | 1,375 | 34.03% |
| Still pending in burn-route accounts | 78.5 | 1.94% |
| Sent to token/Intake owner `0x047f…54b7` | 1,988 | 49.21% |
| Donation to sIMD vault | 500 | 12.38% |
| Retained in the two payees | 98.5 | 2.44% |
| **Total** | **4,040** | **100%** |

Owner transfers do not prove personal consumption: historical dispersals went to workers, and mixed owner funds also entered the burn route. Use of particular fungible units is unverified. On Ethereum alone, 1,988 IMD is **50.45% of 3,940.5 IMD**. [Owner sweep][owner-sweep]; [vault donation][vault-gift]; [pending sweep][pending-sweep].

The direct payee-path burn attribution replays mixed balances and bridge deliveries; the 30-day uncertainty is only 0.1 IMD of opening executor inventory. Including potentially owner-routed payee funds gives **conditional upper bounds of 1,360.1/3,363 IMD over 30/90 days**, not additional verified burns. A 30-day payee-path burn larger than that month's intake is possible because it spends opening inventory: Ethereum payee opening **221 + receipts 658.5 − outflows 781.5 = closing 98 IMD**. Burn timing is not revenue timing.

**Trading economics dominate the burn/yield story.** The large Ethereum IMD/ETH pool is **hookless** and handled an estimated **97.50% of the two principal pools' 30-day volume**: $8.178 million versus $0.210 million in POOL4. Its effective fee at the pin is **1.099%**, comprising a 1% LP tier and protocol component. Consequently, claims that all liquidity is in one hooked pool or every IMD sell burns are incorrect. [Large-pool initialization][pool-init]; [POOL4 initialization][hook-init]; [fee formula][fee-library].

POOL4 retires excess inventory conditionally. Of tokens removed by a trim, **85% are burn-bound** and 15% go to a distributor: **4.5% of the original trim to staking**, 6% to bonding reserves and 4.5% to NFT-node reserves. The last two are reserves, not proven live payouts. These percentages do not apply to every sale or customer payment. Settlement, bridging and Base destruction are separate steps. The cap floor stops further cap decay, not every possible future trim. The last measured positive trim was **5 November**; the main dripper's last transfer was **12 November**. [Hook/distributor economics][pool4]; [hook source][hook]; [last trim][last-trim].

Measured sIMD share-price return was **0.452861% over 30 days** and **1.601404% over 90**, equivalent to **5.51%/6.49% simple annualized IMD returns** if mechanically extrapolated. These are neither promised yields nor USD returns. Only **426.9449/2,157.3257 IMD** of the **8,915.9449/27,869.5892 IMD** non-deposit inflows came from the main dripper. The timing-aware 30-day annualized contribution was approximately **0.262% from that dripper versus 5.247% from direct gifts**. Most gifts were linked to discretionary distributions of collected LP fees, not necessarily capital subsidy and not ordinary service revenue. [Vault transfer history][vault-transfers]; [dripper source][dripper]; [LP collection receipt][lp-collection].

Launch-factory LP fees are a separate mechanism: the documented **1.25% trading fee splits 80% to the requester and 20% to the network**, generally 1%/0.25% of volume. It is not an 80% worker payout. Measured network factory receipts in **IMD alone** were **61.4146 over 30 days and 1,141.0403 over 90**; other collected currencies and unclaimed amounts are excluded. The FeeRouter directs IMD toward burns and other tokens toward its Guild destination, but forwarding is not another revenue event or proof of completed destruction. [LaunchFees code][launch-fees]; [FeeRouter code][fee-router].

Thus adoption helps ordinary IMD holders through settlement demand, possible inventory demand and completed burns; **no fixed service-income right has been established**. sIMD holders additionally receive vault inflows under the observed mechanisms. NFT operators receive qualifying launch allocations and reputation, not 10% of service revenue. These are distinct exposures. Increasing customer demand can improve all three only if the revenue allocation and operating budget connect them.

**4. Worker economics: distinguish contributed capacity from measured cash losses.**

For ordinary research, verification, oracle panels and goal items, **no standing funded per-assignment payout was established** in the searched production sources. Accepted work earns reputation. For eligible token launches, **8% of launched-token supply** goes to seats online at admission and **2%** to wallets with accepted work. The latter is an allocation of that launch's coin, not IMD wages or dollars. A researched INFER leaf and transfer demonstrate that launch-linked review work can receive a real claim; they do not establish ordinary research pay. [Reward description][docs]; [INFER claim record][infer-claim].

Historical discretionary pay did occur. The founder reported roughly **7 IMD/agent on 23 September**, **1,760 IMD on 2 October**, **3,222 on 6 October**, and **1,500 from paid jobs on 12 October**. A confirmed **4,174 IMD** October dispersal had mixed funding and no per-job attribution. On 12 October he redirected workers' LP share toward burns, calling it “more effective than sending $10 to workers once a week.” This was discretionary policy, not an enforceable wage. [Signed message][oct12]; [dispersal][worker-dispersal]; [MONI][moni].

A **22 August** founder reply proposed funding compute without IMD inflation, without a payment asset or date. The **5 November worker 0.1.15** release describes dry earnings epochs and BudgetEscrow behind flags. No production escrow, funded earnings root and executed ordinary-work claim were established. This is a credible building block, not cash income. [Announcement archive][message-index]; [immutable release notes][dry-earnings].

**The best available cost census supersedes the earlier “$65 median / 84× cost” headline.** The latest study paged the public index and examined **143 in-window completed goals**, using completion/update timestamps and the cost feed. It found:

| Goal-cost cohort | Goals | Accepted items | Rate-equivalent usage | Median per goal |
|---|---:|---:|---:|---:|
| All in-window completed goals | 143 | 4,148 | **$8,741.63 total** | **$24.59** |
| Same-goal payment matched | 38 | 1,123 | **$2,597.17 total** | **$70.96** |
| Strict research-only, 15–25 accepted items | 1 | 15 | **$4.88 total** | $4.88 |

All reported dollars were classified as provider **`login`**; **61.06% were runtime-sourced and 38.94% estimated**, with another **1,790 unmetered entries of unknown dollar cost**. The matched cohort had **11 payer addresses and 46.5 IMD of confirmed payments**, including extra child purchases. At $1.60, `46.5 × 1.60 = $74.40`; `$2,597.17/$74.40 = 34.91×`. That is a comparison of reported rate-equivalent usage with scenario-marked receipts, **not a 34.91× cash loss**. The 105 goals with null payer records cannot safely be assumed unpaid. [Cost route definition][api-docs]; [research-only cost response][research-cost]; [larger goal cost response][large-cost].

The strict research-only example involved **17 seats and 15 accepted items**, not the requester's particular job. Seats, assignments, attempts, reviews and model calls differ; the wider census mixes work and sizes. Neither median can be assigned to the requester's experience.

**Are operators subsidizing buyers?** They contribute plans, hosts and quota without an established ordinary wage. An already-paid plan may have near-zero marginal cash cost until capped; rate-equivalent dollars are not necessarily opportunity cost. Actual cash subsidy, unused quota and private reimbursement remain unverified. [Worker architecture][worker-readme].

Sensitivity modeling illustrates the replacement-cost problem without pretending to measure it. For a 50-item goal, assume 20,000 input and 4,000 output tokens per item-equivalent, 30% cached input, one verification-equivalent per item, three planning/merge equivalents, 10% retries and $0.02 overhead per item. Then `E = [50 × (1+1) + 3] × 1.10 = 113.3` item-equivalents, and:

`cost = E × [20,000 × (0.7 input_rate + 0.3 cache_rate) + 4,000 × output_rate]/1,000,000 + $1`.

Using the supplied study's dated rate baskets gives **$1.39–$1.92 on cheap routes** and approximately **$8.77–$31.95 on frontier routes**. For 20 modeled items, corresponding base estimates are **$0.56–$0.78** and **$3.64–$13.32**. These are assumptions about workload and rates, not demonstrated equivalent-quality substitutions. Some cheap small jobs can fit $0.80; a broad flat-price promise is harder. At $40/IMD the $20 gross fee covers more of these cases, but still does not pay workers unless the allocation changes. [Dated provider pricing][claude-pricing]; [gateway model pricing][openrouter].

Subscription examples in the supplied 2 December pricing research include **$20/$100/$200 per month** tiers; higher tiers also exist. Adding an illustrative **$10–$65 monthly host cost** gives **$30–$265 per single-seat operator/month**, before gas, time and capital cost. Sharing a plan or host across seats can lower allocated cost but does not create more provider quota. Five-hour/weekly caps, model availability and task-dependent usage make unlimited unattended capacity an unsafe assumption. A community Docker guide reported two busy seats consuming 25–30% of weekly allowance daily; this is an operator anecdote, not a representative benchmark. [Claude pricing][claude-pricing]; [Codex plan pricing][codex-pricing]; [operator guide][docker-guide].

**Provider terms matter.** Claude Code guidance restricts intermediation and requires end-user authentication absent another agreement; consumer allowances assume individual use. Local login/scriptability does not settle whether third-party paid workloads qualify. OpenAI permits commercial API applications while restricting account sharing/access resale. No IMD-specific permission or enforcement ruling was established. These are business-risk interpretations, not breach findings. [Claude guidance][claude-legal]; [Anthropic commercial terms][anthropic-commercial]; [OpenAI consumer terms][openai-terms]; [Services Agreement][openai-services].

A provider change could affect many nominally separate seats simultaneously. Moving to permitted metered API usage or obtaining explicit arrangements can reduce that dependency, but someone must fund the resulting cash bill. Venice/OpenRouter goal support is a useful diversification path; equal quality, universal route support and funded worker economics remain to be shown.

**Can incentives survive fewer launches?** The answer is more nuanced than assuming workers instantly leave. Pooled Ethereum/Robinhood deployments fell **507 → 39 (−92.31%)** between successive 30-day windows; only **17 of 546 studied pools** had swaps in the final seven days. Yet sampled monthly admission-online medians rose **1,025 → 1,044** between October and November, while seats doing ordinary accepted work fell only **545 → 498 (−8.6%)** in a 569-seat sample. This is a positive supply-side persistence signal. It can reflect spare capacity, community interest or expectations of future rewards; those motives were not measured. [Launch census][launches]; [seat activity records][seat-records].

The participation sample mixes paid/unpaid work, has row caps and lacks late-November snapshots. A later 773-daemon roster measures something different and cannot establish a 25% collapse. Persistence gives time to repair incentives; it does not prove profitability. Without new launches, old rewards can still be sold, but ordinary-work cash compensation remains unestablished.

**5. Execution, competition and emerging commercial opportunity.**

Adam/@surfcoderepeat has a public building history through Fren Pet and earlier projects. **Bankless, 25 September 2026**, identifies him and documents the swarm opening. Token metadata changes preserved Ethereum balances. Taylor McKnight is linked to website/desktop work; his unrelated a16z CSX connection does not establish IMD financing. Headcount, legal entity, funding and runway remain unverified. [Bankless][bankless]; [Fren Pet history][fp-v2]; [Taylor][taylor].

Delivery is visible. The supplied development census found **198 worker releases and 29 desktop releases** in the 90-day review, with worker releases **73 versus 77** in the latest/prior 30 days despite the launch slowdown. It also found **954 core-repository commits, 77.3% automated publications**. Thus shipping continued, but commit/repository counts are not a human engineering census, feature count or paid-customer metric. The public worker is distributed from a larger project whose backend source is not included, limiting independent reproducibility. [Worker releases][worker-releases]; [desktop releases][desktop-releases]; [worker README][worker-readme].

Community evidence is concrete but modest: the supplied directory review identified **15 outside contributing accounts** and tools for operation, monitoring and integration. Most dated directory contributions were older; selected guides describe quota and setup friction. This is stronger than counting promotional posts, but far weaker than broad customer distribution. A public WorkRegistry issue and chain analysis show a **110.64-hour receipt gap on 19–23 October**, followed by recovery; that is a reliability concern, not proof all underlying work stopped. Third-party MONI research likewise distinguishes manual transfers from identifiable per-job wages. [Community directory][awesome]; [monitor][monitor]; [quota guide][docker-guide]; [receipt issue and resolution][registry-issue]; [MONI research][moni].

IMD's potential advantage is the **integrated workflow**: accessible procurement, distributed execution, separate review, public outputs/receipts and delivery across research, websites and contracts. Existing operators and reusable workflows can shorten iteration. The requester and the integrations above supply credible early evidence of usefulness. A small number of voluntarily attributable repeat buyers, measured delivery quality and one repeatable paid integration would be meaningful progress; a mature enterprise sales organization is not required to recognize that signal.

Defensibility is thin: models are rented; orchestration, x402 and onchain standards are replicable. Separate wallets need not mean independent models/reasoning. Native dollar-priced research tools are simpler, while agent marketplaces already offer escrow/evaluation. A durable advantage requires quality, reliability, distribution or cost leadership after subsidies are priced honestly.

| Comparator, supplied 2 December snapshot | Relevant product/capture mechanism | Valuation context and limitation |
|---|---|---|
| [**Virtuals**](https://api.coingecko.com/api/v3/coins/virtual-protocol) | Agent launches and agent commerce with evaluation/escrow; trading-tax revenue | About **$237.6m circulating cap / $360.9m FDV**. Reported 30-day treasury revenue ~$26,249 is mainly trading-related, not verified agent-service sales or a VIRTUAL-holder dividend. |
| [**Venice**](https://api.coingecko.com/api/v3/coins/venice-token) | Dollar-priced inference plus token-linked access; documented revenue-funded VVV burns | About **$1.222bn cap / $2.013bn current-total-supply FDV**. Reported 30-day buy-and-burn ~$1.193m is holder capture, not gross inference sales; emissions are separate. |
| [**Olas**](https://api.coingecko.com/api/v3/coins/autonolas) | Pay-per-request agent marketplace; operator rewards include token emissions | About **$11.08m cap / $17.15m current-total-supply FDV**, versus about $36.2m at its stated maximum supply. A working product does not establish token returns; reported marketplace turnover was only ~$111,261 lifetime. |
| **Conventional AI research service** | Subscription or metered USD charge, provider-managed capacity | Competes for the same customer's budget. No token purchase, wallet or NFT operation is necessary. |

Sources: [Virtuals commerce][virtuals-commerce], [launch economics][virtuals-launch] and [revenue series][virtuals-revenue]; [Venice token economics][venice-vvv], [credit-funded burns][venice-burn] and [burn series][venice-fees]; [Olas marketplace][olas] and [token documentation][olas-docs]. Peer marks are contextual snapshots from the supplied study, not current trading quotes. Their supply bases and income categories differ. Averaging their trading fees, burns, emissions and marketplace revenue into one valuation multiple would be invalid. Relative smallness creates room for repricing; it does not establish undervaluation.

**6. IMD versus an NFT seat at 0.49 ETH.**

At the supplied **$1,660.93092087/ETH** mark, `0.49 × 1,660.93092087 = $813.8562`, equivalent to **508.6601 IMD at $1.60**, before execution costs. This is a comparison of initial capital, not a redemption relation or a prediction that ETH, IMD and seat prices move together.

| Consideration | IMD token | NFT seat |
|---|---|---|
| Main exposure | Token demand, scarcity, burn policy; optional sIMD inflows | Operating access, launch allocations, future funded-work optionality and NFT resale |
| Ongoing effort/cost | None required for plain holding | Uptime, permitted model capacity, hosting, quota, claims and operator time |
| Existing service-income right | No fixed right established | No standing ordinary-work wage established |
| Liquidity | Divisible, but pool depth and slippage constrain exits | Indivisible; spread, bid eligibility and limited depth matter |
| Best fit | Passive exposure to a speculative network thesis | Operators who value participation and can assess their own costs and cash receipts |

The cash-flow study selected five early-ID wallets, four with multiple seats. None had claimed their **205 entitlements from 41 current-window pooled launches**. This is a sample, not a network-wide zero. Older rewards generated uneven proceeds: two wallets had none attributable to own rewards; others realized approximately **$312–$520**, **$34.71**, and **$2,037 gross**, with different seat counts/inventories. Winners exist; wallet proceeds are not typical per-seat wages. [Launch records][launches]; [example wallet][seat-wallet].

An isolated-exit model estimated **$1.74 mean/$1.81 median gross per seat** from the monthly cohort. Its whole-online-tranche exit bound was **$238.57**, versus a **$14,397.44 spot mark**, with differing coverage and a 50% marginal-price cutoff. Isolated quotes cannot be multiplied across holders sharing pool reserves. Neither estimate is recurring yield.

Ignoring resale and discounting, recovering $813.86 requires **$67.82 net/month over 12 months**, **$33.91 over 24**, or **$22.61 over 36**. A $20 plan raises the 36-month gross requirement to **$42.61/month before hosting, gas and time**. Mechanically repeating $1.74–$1.81 with no costs would take roughly **37–39 years**; this illustrates how little the recent modeled rewards support the purchase price, not a useful forecast.

A flagged settlement audit reports **156 executed seat sales / 96.6507 ETH / 0.632 ETH median** over 30 days, after removing unrelated payment legs and collapsing transfer hops. It found **74 seller and 69 buyer addresses**, not people. These remain supplied estimates rather than a newly replayed full market audit. The latest reported in-window sale was **0.412 WETH on 1 December**. Later on 2 December OpenSea displayed a **0.477 ETH floor and 0.431 WETH top offer**; independent bid depth and eligibility were not verified. [Collection transfer history][nft-transfers]; [last-sale receipt][nft-sale]; [OpenSea collection][opensea].

At those displayed levels, buying at the requested 0.49 and immediately selling at 0.431 would lose **12.04% before costs**, if the bid could be filled. For a passive investment thesis, the token avoids the seat's operating burden. A seat can outperform if valuable launches or paid-work rights emerge, but buying one at 0.49 ETH on the assumption of durable passive income is not supported by this evidence.

**7. Valuation scenarios: what 5×, 10×, 25× and 100× actually imply.**

Hold canonical supply **S = 7,078,331.606285997742110669 IMD** constant, set `P = $1.60 × multiple`, and calculate `V = S × P`. No future burn, dilution, liquidity expansion or appreciation of ETH is assumed. These are scenarios, not price targets or estimated probabilities.

| Scenario | IMD price | Effective FDV | Research-only goal if fee stays 0.5 IMD | A plausible basis for a durable repricing |
|---|---:|---:|---:|---|
| Reference | $1.60 | $11.33m | $0.80 | Current product/network option value; service economics remain unproven |
| **5×** | **$8** | **$56.63m** | **$4** | Recovered interest plus a few credible repeat integrations; published cost/fee reconciliation and the first funded ordinary-work/capture mechanism |
| **10×** | **$16** | **$113.25m** | **$8** | Repeat demand growing beyond launch cycles; quality and delivery evidence; worker budgets that survive weaker speculative turnover |
| **25×** | **$40** | **$283.13m** | **$20** | A meaningful commercial agent-service platform, predictable customer pricing or demonstrated willingness to pay $20, and service-funded holder capture |
| **100×** | **$160** | **$1.133bn** | **$80** | Broad recurring distribution, scalable provider-permitted economics, differentiated delivery and material durable holder capture |

The first two levels can trade on sentiment and early evidence before financial maturity. The **5 October intraday price near $14.675** shows comparable prices traded, not fair value or a right to revisit the high. Durable larger repricings need more. Extra users can worsen an unfunded compute obligation; a growing profitable niche can matter before large absolute revenue.

**A transparent scale test.** As a deliberately illustrative benchmark, suppose valuation were **20 times annual gross service receipts**. This is not an endorsed “fair” token multiple, because tokens are not equity in the payee. Then `annual receipts = V/20`:

| Scenario | Annual gross receipts at 20× | $0.80 admissions/month needed at fixed USD pricing |
|---|---:|---:|
| Reference | $566,267 | 58,986 |
| 5× | $2,831,333 | 294,930 |
| 10× | $5,662,665 | 589,861 |
| 25× | $14,156,663 | 1,474,652 |
| 100× | $56,626,653 | 5,898,610 |

At 50× or 100× gross receipts, divide those revenue/admission requirements by 2.5 or 5. Under an unchanged **0.5 IMD tariff**, the required annual admissions instead simplify to `(S×P/20)/(0.5×P) = S/10 = 707,833` at **every** price. This cancellation is arithmetic: it assumes customers accept increasingly expensive jobs. A product mix with higher-value contracts or subscriptions can change admission counts; it cannot remove the need for paying demand.

Using historical daily-close receipts, the recent 30-day run rate annualizes to about **$21,219**, while the 90-day average annualizes to **$109,435**. At $11.325 million FDV these correspond to approximately **534× and 103× annualized gross intake**, before excluding affiliated activity or paying costs. Annualizing the current $1.60 mark instead gives only **$13,325/$26,215**. The distinction explains why different “revenue multiples” can differ dramatically without any change in token receipts. None is a profit multiple or growth forecast.

A stronger holder-value test starts from funded capture. If the market required **2% annual holder capture** (equivalently 50× that flow), a $283.13 million valuation needs **$5.66 million/year** of capture; $1.133 billion needs **$22.65 million**. If only 20% of gross receipts ultimately reaches holders after all costs and reserves, required sales are **$28.31 million/$113.25 million** respectively. These percentages are hypothetical, not observed margins, promised yields or a valuation formula that makes a burn equivalent to cash. They expose the distance between headline activity and economic support.

**Downside is substantial despite the product.** At $0.16 (−90%), unchanged-supply FDV is about **$1.13 million**; at $0.016 (−99%), about **$113,253**. There is no established asset-redemption floor. Liquidity loss, worker/provider problems, weak distribution or continuing absence of holder capture could leave useful software alongside a much lower token price.

The payoff can be asymmetric without having demonstrably positive expected value. In an intentionally simplified binary model with total loss otherwise, a 25× outcome requires a probability above **4%** to exceed break-even before costs; a 100× outcome requires above **1%**. The research cannot defensibly estimate those probabilities. Large upside numbers alone are not evidence of attractive odds.

**8. The strongest cases, and the evidence that would change the judgment.**

**The strongest bullish case** combines utility, persistent building, integrations, retained operators and a modest global valuation. Repeat paid integrations, workload-specific USD budgets, funded verification and surplus allocation could change the thesis before mature revenue. Cheap models and permitted spare capacity may preserve entry-level pricing while valuable work pays more. These are credible paths, not completed milestones.

**The strongest bearish case** is that operators/providers fund cheap work while holders receive mainly trading-linked burns and discretionary gifts. Apps spend launch-funded reserves, intake has fallen, and ordinary wages/holder rights remain unestablished. Honest pricing may erase the advantage against native tools. Concentrated control, vesting and redeemable stake compound risk: useful software can coexist with investment losses.

These cases can be tested without requiring enterprise-scale adoption first:

| Early evidence that would strengthen the thesis | What would weaken it |
|---|---|
| A small cohort of voluntarily attributable users paying again after satisfactory delivery, with refund/failure counts | More task rows, wallets or test orders presented as customers |
| Net contribution margin by workload, using actual cash costs and measured replacement-cost sensitivities | Continued reliance on fixed-price heavy work without a funded capacity plan |
| Production worker escrow with funded amounts, item-linked claims and successful payouts | Dry accounting, discretionary gifts or new-token allocations described as ordinary wages |
| A service-funded capture rule with completed burns/distributions and an expense reconciliation | Trading volume used as service revenue, or announcements counted as executed capture |
| A stable customer quote across IMD prices, with explicit token linkage and provider-permitted delivery | Stablecoin adoption that bypasses IMD entirely, or token appreciation that breaks reseller margins |
| Repeat integrations and resilient supply through another weak launch period | Falling reliability or provider restrictions before economics adapt |

**Final investment verdict.** IMD currently fits **a useful product with weak service-linked accrual inside an ecosystem materially supported by speculative trading and launches**. Calling it merely vaporware would ignore delivered utility and builder persistence. Calling it a sustainable AI economy would run ahead of measured compensation, customer independence and margins.

The fee denomination, workload budgets, escrow and allocation rules are fixable design choices. Whether high-quality, provider-permitted work can be delivered at prices customers accept while leaving a durable token-linked surplus is the fundamental commercial question. The opportunity merits attention as an early asymmetric option; the evidence supports conditional conviction in execution, not confidence in current cash-flow backing. The next meaningful catalyst is a small, reproducible economic loop—customer pays, useful work arrives, operators are funded, and a disclosed surplus benefits holders.

**Audit trail, limitations and completion record.**

Supply/payment conclusions use reconciled chain measurements. Unexplained source flags affected `b16-project-balance-sheet`, `b17-founder-statements-since-october`, `b11-commercial-checkouts` and `b13-seat-market-settlement`; their unique claims remain qualified and do not drive the verdict. Later studies resolve earlier discrepancies: 18 post-cutoff transfers explain the 9-IMD treasury excess; nine Robinhood extras are `Paid` events; the cost census supersedes 32 goals; all-chain monthly totals replace Ethereum-only totals.

Material gaps: cash cost/reimbursement, treasury ownership/liabilities, buyer independence/satisfaction, full order joins, margins, provider permission, durable holder rights and executable liquidity. No private information or undisclosed agreement is inferred. Later observations are separated from the cutoff.

Contributor-result provenance (identifiers are supplied evidence labels; relevant facts and public URLs are preserved in this report so the removed input files are not required to read it):

| Report coverage | Supporting supplied results |
|---|---|
| Supply, custody, burns, liquidity and holdings | `b09-circulation-and-float`, `b01-holders`, `b02-imd-market`, `b16-project-balance-sheet` |
| Payment totals, purpose, cohorts and pricing/demand | `b07-production-ledger`, `b03-payer-types`, `b15-payer-cohorts`, `b15-price-versus-demand` |
| Service disposition, trading mechanisms and launch contraction | `b07-service-burn-attribution`, `b08-hook-and-yield`, `b08-launch-fee-ledger`, `b04-launch-trend` |
| Customer integrations | `b07-recurring-app-demand`, `b11-commercial-checkouts` |
| Founder pricing/policy and contract controls | `b11-founder-economic-policy`, `b17-founder-statements-since-october`, `b19-intake-price-history` |
| Worker pay, measured usage and sensitivities | `b08-ordinary-pay-status`, `b14-goal-cost-ledger`, `b12-worker-break-even`, `b05-provider-terms` |
| Seat activity, cash proceeds and market | `b18-seat-participation-trend`, `b10-realizable-seat-income`, `b13-seat-market-settlement` |
| Investment models, competition and founder history | `b12-valuation-scenarios`, `b12-dollar-pricing-accrual`, `b13-competitive-and-peer-check`, `b06-founder-record` |
| Earlier development/community findings and reconciliation context | `root-1-01`, `root-1-02`, goal notes through episode 4 |

This goal delivered research, not code: the supplied `trunk` is null, so there is no goal repository/commit to name. No new batches are proposed at this write-up stage. The completion decision is embedded here to preserve the sole authorized report output:

```json
{"notes":"Completed the requested investment write-up from the settled research, with reconciled supply and receipts, conditional valuations, public citations and explicit evidence limitations. No code trunk exists and no further batches are required.","spawn":[],"finish":true}
```

[docs]: https://imd.fun/docs/llms.txt
[api-docs]: https://imd.fun/docs/api/
[capabilities]: https://api.imd.fun/requests/capabilities
[base-token]: https://sourcify.dev/server/v2/contract/8453/0xff0c532fdb8cd566ae169c1cb157ff2bdc83e105?fields=sources
[bridge]: https://sourcify.dev/server/v2/contract/8453/0xab152db8aac047b6757ffcf495ffe88d7712690a?fields=sources
[eth-token-source]: https://sourcify.dev/server/v2/contract/1/0xd34a99bc0f67ae1bbd63c660e6d0b0dd03e263b7?fields=sources
[vault]: https://sourcify.dev/server/v2/contract/1/0x9efa934d9fad4ae28c998a40195646b965a97247?fields=sources
[vesting]: https://sourcify.dev/server/v2/contract/8453/0x3ebfcc190a57cc97599174e47026028957ea5903?fields=sources
[legacy-distributor]: https://sourcify.dev/server/v2/contract/8453/0x54c4dd8c2e124c65f55e1e096ab1fb6543e1206c?fields=sources
[inflight]: https://scan.layerzero-api.com/v1/messages/tx/0xc2616b03ce886bfcbeba8aca1f00ecdab3311ad45dcbde88b6bfb6a1e4e63006
[base-burn]: https://basescan.org/tx/0x9ac84eadbc07203ac6244829ac818a27748bdf78d11850e9896d3d2286aeaaa7
[fp-burn]: https://fren-pet-docs.vercel.app/fp
[pool4]: https://pool4.imd.fun/docs
[swapback]: https://basescan.org/tx/0x84c751c2d8673d9729a501bbe1c5f90e176195f921999303e5932700f3bff433
[main-pool]: https://api.geckoterminal.com/api/v2/networks/eth/pools/0xb07d640fd9e2eb9dc81b953c8e4fd006bdfeaf276010fb5418eb763ca15abfb3
[cg-fp]: https://api.coingecko.com/api/v3/coins/frenpet?localization=false&tickers=false&market_data=true&community_data=false&developer_data=false
[intake]: https://eth.blockscout.com/api/v2/smart-contracts/0xa43e6f75ee006411f79ac1c84120606c2330de82
[job-price]: https://eth.blockscout.com/tx/0x1e6f96396146ff70c6a8babd3d014030b57988e0098eb7e75da33fc4784159f5
[goal-price]: https://eth.blockscout.com/tx/0x5d0665864082f1b9b1ddbf79f5d3761bdd5b5e06149b4bfa4dbc5bfaf214b1a9
[awesome]: https://github.com/Identity-md/awesome-imd
[announcements]: https://etherscan.io/address/0x200E710aCAA6A93bbc77146026328C40F1d60fB1
[ohlcv]: https://api.geckoterminal.com/api/v2/networks/eth/pools/0xb07d640fd9e2eb9dc81b953c8e4fd006bdfeaf276010fb5418eb763ca15abfb3/ohlcv/day?limit=120&currency=usd&token=base
[llama-price]: https://coins.llama.fi/chart/ethereum:0xd34a99bc0f67ae1bbd63c660e6d0b0dd03e263b7?start=1789776000&span=75&period=1d
[payment-example]: https://etherscan.io/tx/0xfc037265fc2f684ccfe748127ad32841079021935217b62635b878ec1e827e90
[rhc-payment]: https://robinhoodchain.blockscout.com/tx/0x698af915043bb4cde412dde4a0b8ec5fc7047fd1ad51481318e3631509dca7f2
[health]: https://api.imd.fun/health
[imdusd-contracts]: https://imdusd.com/docs/reference/contracts-and-addresses/
[imdusd-binding]: https://imdusd.com/docs/reference/oracle-and-question-binding/
[hamster]: https://raw.githubusercontent.com/identity-md-launches/launch-2260-build-hamster-hour-v2/main/src/HamsterHour.sol
[picks-tx]: https://eth.blockscout.com/api/v2/transactions/0x7e596baf240b1648452665ac0ab70551302836a6a491546bee29db12763ee406
[picks-job]: https://api.imd.fun/jobs/c84528fc-1288-45de-a3be-5b110e7b1edb
[nightshift]: https://raw.githubusercontent.com/RobertKodes/nightshift/main/EVIDENCE.md
[nightshift-catalog]: https://getnightshift.tech/api/market/catalog
[neighbor-ui]: https://neighborslobby.com/_next/static/chunks/app/discover/page-6d5851b525475b08.js
[neighbor-job]: https://api.imd.fun/jobs/f6752ceb-e683-4f2c-b07a-77bc16951b50
[owner-sweep]: https://etherscan.io/tx/0x4f441847088db03c77610ba5c1112f0b38409d1d9d3dbf4b1a821192405a79c7
[vault-gift]: https://etherscan.io/tx/0xd9659b0a06d83f568004e8813501262984afdcac5ecf0d7eeab480d248d5022e
[pending-sweep]: https://etherscan.io/tx/0x54f13366637e3fbc7f0d11acf554257e18a82302061b79cb9ae298f8eec8a277
[pool-init]: https://eth.blockscout.com/api/v2/transactions/0x95f51e7d456c9df25ba6fe56569e08a5f7d3e781f4d34ed532fb191dc2ceabd1/logs
[hook-init]: https://eth.blockscout.com/api/v2/transactions/0x6c0c477980fac849af1e8a32edeed98f8fa0ff866ab6722f9eb83e81e6596b87/logs
[fee-library]: https://raw.githubusercontent.com/Uniswap/v4-core/main/src/libraries/ProtocolFeeLibrary.sol
[hook]: https://eth.blockscout.com/api/v2/smart-contracts/0xc6c965bd164c483e87d0b550671798e9a3602840
[last-trim]: https://eth.blockscout.com/api/v2/transactions/0xd9d4513cc85d21681a406c2a7ae8f3358fc117a8bd00c724f41f4340ce9af828/logs
[vault-transfers]: https://eth.blockscout.com/api/v2/addresses/0x9efa934d9fad4ae28c998a40195646b965a97247/token-transfers?token=0xd34a99bc0f67ae1bbd63c660e6d0b0dd03e263b7
[dripper]: https://eth.blockscout.com/api/v2/smart-contracts/0xe6d3de6daeaf327fca42745f1998fcd989e00884
[lp-collection]: https://eth.blockscout.com/api/v2/transactions/0xc87ab2722efc3493a7d666efb334286b0c6982f3d064ca5537d7a357f13db38c/logs
[launch-fees]: https://eth.blockscout.com/api/v2/smart-contracts/0x12c9e1007262afac205567457f5826a9416a3863
[fee-router]: https://eth.blockscout.com/api/v2/smart-contracts/0x59b28f1f9680394d129adb10f2f19d4b1f1f2693
[infer-claim]: https://api.imd.fun/launches/63f6d974-f5b8-4a84-b296-2219f5ab2c95?claims=1&work=1
[oct12]: https://eth.blockscout.com/api/v2/transactions/0x75a61ea87bf50810c4a2e1f1566573d3198facbe519b52646b7ab12d723a29f6
[worker-dispersal]: https://eth.blockscout.com/api/v2/transactions/0x626a0e757f3ee4e85fea270bca3961bbc0c4880b908a2bf6d1e02abccf7d2061/logs
[moni]: https://research.moni.ai/articles/imd
[message-index]: https://idmd-reader.pages.dev/messages/
[dry-earnings]: https://raw.githubusercontent.com/Identity-md/worker/b2fca68932d2a0a4afc836c36a3db561630ebb5c/RELEASE_NOTES.md
[research-cost]: https://api.imd.fun/goals/09129591-98dd-4105-b47d-b8f416dbdefe/cost
[large-cost]: https://api.imd.fun/goals/cc45e1a7-047f-45d9-a5df-0b65be9cc03c/cost
[worker-readme]: https://raw.githubusercontent.com/Identity-md/worker/fa914dff40f76297224d3be777adb167ac240a65/README.md
[claude-pricing]: https://claude.com/pricing
[openrouter]: https://openrouter.ai/deepseek/deepseek-v3.2
[codex-pricing]: https://learn.chatgpt.com/docs/pricing
[docker-guide]: https://github.com/isfinne/imd-worker-docker
[claude-legal]: https://code.claude.com/docs/en/legal-and-compliance
[anthropic-commercial]: https://www.anthropic.com/legal/commercial-terms
[openai-terms]: https://openai.com/policies/terms-of-use/
[openai-services]: https://openai.com/policies/services-agreement/
[launches]: https://api.imd.fun/launches?limit=500
[seat-records]: https://api.imd.fun/seats/records
[bankless]: https://www.bankless.com/read/inside-imd-ethereum-s-new-ai-swarm-experiment
[fp-v2]: https://docs.frenpet.xyz/blog/v2/
[taylor]: https://taylor.fyi/
[worker-releases]: https://api.github.com/repos/Identity-md/worker/releases?per_page=100
[desktop-releases]: https://api.github.com/repos/Identity-md/desktop/releases?per_page=100
[monitor]: https://github.com/imtrippin/imd-monitor
[registry-issue]: https://github.com/Identity-md/worker/issues/10
[virtuals-commerce]: https://whitepaper.virtuals.io/about-virtuals/commerce-layer.md
[virtuals-launch]: https://whitepaper.virtuals.io/about-virtuals/capital-formation-layer/virtuals-launch-mechanics.md
[virtuals-revenue]: https://api.llama.fi/summary/fees/virtuals-protocol?dataType=dailyRevenue
[venice-vvv]: https://venice.ai/lp/vvv
[venice-burn]: https://venice.ai/blog/tokenomics-update-credit-burns-and-diem-supply-expansion
[venice-fees]: https://api.llama.fi/summary/fees/venice?dataType=dailyFees
[olas]: https://olas.network/mech-marketplace
[olas-docs]: https://olas.network/llms.txt
[seat-wallet]: https://api.imd.fun/wallets/0xbba92286026209e652384572a2c51e52c9aadbe8/earnings?limit=200
[nft-transfers]: https://eth.blockscout.com/api/v2/tokens/0x0000ec93127baa929e58e97dd0095a2bfb38ec1d/transfers
[nft-sale]: https://eth.blockscout.com/api/v2/transactions/0x09e79f9b8acff4c742644ed378aaf35fbb4b7b8859efe30b2a2d6482fd4dd845/logs
[opensea]: https://opensea.io/collection/identitymd
