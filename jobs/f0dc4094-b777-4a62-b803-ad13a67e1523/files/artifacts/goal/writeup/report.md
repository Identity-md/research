# DeFi protocol risk ranking: 50 protocols, one reviewer each

Evidence cutoff for every review: 2026-12-05 UTC.

## Result in brief

Fifty reviewers each assessed one of the 50 largest DeFi listings and scored it on one shared six-part rubric. All 50 reviews were accepted: dataset `defi-risk-pilot-e01` holds 5 rows and dataset `defi-risk-reviews-e02` holds 45 rows, one row per protocol. Every score below was recomputed from its six components and matches the reviewer's figure.

The ranking measures risk to an unlevered depositor's or LP's principal and ability to exit. Rank 1 is the highest risk.

- **Highest:** Binance staked ETH and KernelDAO (80, the only two in the critical band), Polymarket and Re (79), Fluid (77), then Grove Finance, Jito, Lista DAO, Uniswap and USDD (76).
- **Lowest:** Tornado Cash (35), ether.fi (42), PancakeSwap (43), Lido and Steakhouse Financial (46).
- **Bands:** 2 critical, 24 high, 23 elevated, 1 moderate, none in the lowest band. No band means safe.

Three things limit how literally the order can be read:

1. **A high score often means "not verified", not "known to be failing".** In 34 of the 50 rows at least one dimension is scored 4 only because the reviewer could not find the evidence. The table shows the range each such score would span if those unknowns turned out absent or critical. The ranges overlap widely, so the order between neighbours is not established. All 15 rows scoring 73 or more are low-confidence and carry imputed dimensions.
2. **The rows are not the same kind of thing.** The cohort mixes lending pools, exchanges, staking tokens, vault curators, exchange-issued staking products, a reinsurance token, a prediction market, a wallet tool and a privacy pool. A score describes the position named in the note, not the brand.
3. **The evidence is uneven.** Each protocol had one reviewer and no second opinion. Confidence is low for 31 rows and medium for 19; none is high. A reread of sources flagged 21 of the 49 results it checked, and no flag was cleared.

The defensible reading is therefore the bands, the documented open problems (section 5) and the reasons in each note, rather than exact positions.

## 1. What was done

- **Roster.** The first 50 rows displayed at https://defillama.com/protocols on 2026-12-05, in the default order of total value locked (TVL) and using that site's grouping of products, were frozen as the cohort. "TVL rank" in the table is that selection order; it is not a risk measure, and TVL was never used as evidence of safety. The roster was not refreshed afterwards.
- **Reviews.** Batch `defi-risk-pilot-e01` tested the brief on five protocols (Aave, Lido, Morpho, Ethena, Uniswap). Batch `defi-risk-reviews-e02` then covered the other 45 with the same brief, rubric and cutoff. Each item was one reviewer and one protocol, in a run capped at 45 minutes, working from public sources. These are bounded desk reviews, not security audits.
- **Checks.** Five merges of the second batch confirmed each result's hash, identity, cutoff, component bounds, arithmetic and band, and found no missing or failed item and no numeric correction. For this write-up the 50 rows were recomputed again and matched against the pilot results and the merge tables.
- **Not done.** The goal built no code, so there is no repository or commit to name. It opened no child jobs, asked no oracle questions and took no on-chain action. All 50 item slots went to first reviews, so nothing was replicated or re-run.

## 2. How the scores work

| Dimension | Question | Weight |
|---|---|---:|
| C contract | Can a code defect or upgrade drain or strand funds? | 5 |
| G control | Who can change, pause or seize, and with what delay? | 4 |
| E economic | Can the strategy, collateral or oracle lose principal? | 4 |
| L exit | Can the holder get out, how fast, at what discount? | 3 |
| D dependency | What custody, issuer, bridge or chain risk is inherited? | 3 |
| T transparency | Can an outsider verify the above? | 1 |

Each dimension is scored 0 to 5, higher is worse: 0 proven absent, 1 strongly mitigated, 2 bounded but material, 3 substantial and partly mitigated, 4 severe or weakly safeguarded, 5 ongoing failure or critical and unmitigated. Score = 5C + 4G + 4E + 3L + 3D + T, from 0 to 100. Bands: lower 0-19, moderate 20-39, elevated 40-59, high 60-79, critical 80-100.

- **Imputed dimensions.** A material unknown is scored 4 and marked provisional. The "Imputed" column lists those dimensions. An imputed 4 is a statement about missing evidence, not an observed severe condition.
- **Range.** For a row with imputed dimensions, the range is the score with those dimensions set to 0 and to 5, everything else fixed. It is a what-if, not a statistical interval. Rows with no imputed dimension show "-", which does not mean they have no gaps (section 6).
- **Confidence** is the reviewer's own label: high needed no material unknown and verified version coverage, and no reviewer claimed it.
- **Ranking.** Scores are sorted highest first. Equal scores share a rank and are listed alphabetically.
- Scores are ordinal judgments. They are not loss probabilities and say nothing about token prices.

## 3. The ranking

`*` after a name means the source reread flagged that result. "Result" names the evidence: `p/x` is item `defi-risk-pilot-e01/x`; `r/x, mN` is item `defi-risk-reviews-e02/x`, carried in `defi-risk-reviews-e02/merge-0N`.

| Risk rank | Protocol | TVL rank | C | G | E | L | D | T | Score | Band | Confidence | Imputed | Range | Result |
|---:|---|---:|:-:|:-:|:-:|:-:|:-:|:-:|---:|---|---|---|---|---|
| 1 | Binance staked ETH* | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 80 | critical | low | C,E,D | 32-92 | r/binance-staked-eth, m1 |
| 1 | KernelDAO* | 43 | 4 | 4 | 4 | 4 | 4 | 4 | 80 | critical | low | C,G,E,L | 16-96 | r/kerneldao, m4 |
| 3 | Polymarket* | 50 | 4 | 4 | 4 | 4 | 4 | 3 | 79 | high | low | C,G,E | 27-92 | r/polymarket, m5 |
| 3 | Re* | 42 | 4 | 4 | 4 | 4 | 4 | 3 | 79 | high | low | C,E | 43-88 | r/re, m4 |
| 5 | Fluid* | 28 | 4 | 4 | 4 | 3 | 4 | 4 | 77 | high | low | C,G,E,D,T | 9-94 | r/fluid, m3 |
| 6 | Grove Finance | 25 | 4 | 4 | 4 | 4 | 3 | 3 | 76 | high | low | C,G,E,L | 12-92 | r/grove-finance, m2 |
| 6 | Jito* | 36 | 4 | 4 | 4 | 4 | 3 | 3 | 76 | high | low | C,G,E,L | 12-92 | r/jito, m4 |
| 6 | Lista DAO* | 29 | 4 | 4 | 4 | 4 | 3 | 3 | 76 | high | low | C,G,E,L | 12-92 | r/lista-dao, m3 |
| 6 | Uniswap* | 12 | 4 | 4 | 3 | 4 | 4 | 4 | 76 | high | low | C,G,L,D,T | 12-92 | p/uniswap |
| 6 | USDD* | 27 | 3 | 5 | 4 | 3 | 4 | 4 | 76 | high | low | G,E,T | 36-81 | r/usdd, m3 |
| 11 | Convex Finance* | 49 | 4 | 4 | 3 | 4 | 4 | 3 | 75 | high | low | C,G | 39-84 | r/convex-finance, m5 |
| 11 | SUN* | 46 | 4 | 4 | 3 | 4 | 4 | 3 | 75 | high | low | C,G,L,D | 15-90 | r/sun, m5 |
| 13 | Concrete | 26 | 4 | 4 | 4 | 3 | 3 | 4 | 74 | high | low | C,E | 38-83 | r/concrete, m3 |
| 14 | Morpho | 3 | 4 | 4 | 3 | 4 | 3 | 4 | 73 | high | low | C,G,L,T | 21-86 | p/morpho |
| 14 | Rocketswap Anubis* | 44 | 4 | 4 | 3 | 3 | 4 | 4 | 73 | high | low | C,G,D | 25-85 | r/rocketswap-anubis, m4 |
| 16 | Jupiter* | 17 | 4 | 4 | 3 | 3 | 4 | 3 | 72 | high | low | C,G,D | 24-84 | r/jupiter, m2 |
| 17 | Venus* | 31 | 4 | 3 | 3 | 4 | 4 | 2 | 70 | high | low | C,D | 38-78 | r/venus, m3 |
| 18 | Huma | 47 | 4 | 4 | 3 | 3 | 3 | 3 | 69 | high | low | C,G | 33-78 | r/huma, m5 |
| 18 | JustLend* | 6 | 4 | 4 | 3 | 3 | 3 | 3 | 69 | high | medium | C | 49-74 | r/justlend, m1 |
| 18 | Sentora | 11 | 4 | 4 | 3 | 3 | 3 | 3 | 69 | high | low | C,G | 33-78 | r/sentora, m1 |
| 21 | Rocket Pool* | 32 | 4 | 3 | 3 | 4 | 3 | 2 | 67 | high | medium | C | 47-72 | r/rocket-pool, m3 |
| 22 | Hyperliquid | 14 | 4 | 3 | 3 | 3 | 3 | 4 | 66 | high | low | C,T | 42-72 | r/hyperliquid, m1 |
| 23 | EigenCloud (EigenLayer)* | 9 | 3 | 3 | 4 | 3 | 3 | 4 | 65 | high | medium | T | 61-66 | r/eigencloud, m1 |
| 23 | Falcon Finance | 18 | 2 | 4 | 4 | 3 | 4 | 2 | 65 | high | medium | G | 49-69 | r/falcon-finance, m2 |
| 23 | Upshift* | 37 | 2 | 3 | 4 | 4 | 4 | 3 | 65 | high | low | E,L,D | 25-75 | r/upshift, m4 |
| 26 | Curve Finance* | 23 | 4 | 2 | 3 | 2 | 4 | 2 | 60 | high | low | C,D | 28-68 | r/curve-finance, m2 |
| 27 | Maple Finance | 16 | 2 | 4 | 3 | 3 | 3 | 3 | 59 | elevated | low | G | 43-63 | r/maple-finance, m2 |
| 28 | Gauntlet | 19 | 2 | 3 | 3 | 4 | 3 | 3 | 58 | elevated | low | L | 46-61 | r/gauntlet, m2 |
| 28 | Sanctum | 24 | 4 | 3 | 2 | 2 | 3 | 3 | 58 | elevated | low | C | 38-63 | r/sanctum, m2 |
| 30 | Binance Staked SOL | 38 | 2 | 4 | 2 | 3 | 3 | 4 | 56 | elevated | low | G,T | 36-61 | r/binance-staked-sol, m4 |
| 31 | Sky | 7 | 2 | 3 | 4 | 2 | 3 | 2 | 55 | elevated | low | E | 39-59 | r/sky, m1 |
| 31 | Veda | 20 | 2 | 4 | 3 | 2 | 3 | 2 | 55 | elevated | medium | G | 39-59 | r/veda, m2 |
| 33 | Ethena | 5 | 2 | 3 | 3 | 3 | 3 | 2 | 54 | elevated | medium | none | - | p/ethena |
| 33 | Raydium | 33 | 4 | 3 | 2 | 2 | 2 | 2 | 54 | elevated | medium | C | 34-59 | r/raydium, m3 |
| 33 | StakeWise V3 | 40 | 2 | 3 | 3 | 3 | 3 | 2 | 54 | elevated | medium | G | 42-62 | r/stakewise-v3, m4 |
| 36 | Aave | 1 | 2 | 3 | 3 | 3 | 3 | 1 | 53 | elevated | medium | none | - | p/aave |
| 37 | Kamino | 21 | 2 | 3 | 3 | 2 | 3 | 2 | 51 | elevated | medium | none | - | r/kamino, m2 |
| 37 | Kinetiq | 35 | 2 | 4 | 2 | 2 | 3 | 2 | 51 | elevated | medium | none | - | r/kinetiq, m3 |
| 37 | Nonce Capital | 45 | 2 | 3 | 3 | 2 | 3 | 2 | 51 | elevated | low | none | - | r/nonce-capital, m4 |
| 40 | Tydro | 39 | 2 | 3 | 2 | 3 | 3 | 2 | 50 | elevated | low | none | - | r/tydro, m4 |
| 41 | DeFi Saver | 34 | 3 | 3 | 2 | 1 | 3 | 2 | 49 | elevated | medium | none | - | r/defi-saver, m3 |
| 42 | Compound Finance | 22 | 2 | 3 | 2 | 2 | 3 | 2 | 47 | elevated | low | none | - | r/compound-finance, m2 |
| 42 | Liquid Collective | 48 | 2 | 3 | 2 | 3 | 2 | 2 | 47 | elevated | medium | none | - | r/liquid-collective, m5 |
| 42 | Pendle | 30 | 2 | 3 | 2 | 2 | 3 | 2 | 47 | elevated | medium | none | - | r/pendle, m3 |
| 42 | Spark | 8 | 2 | 3 | 2 | 2 | 3 | 2 | 47 | elevated | medium | none | - | r/spark, m1 |
| 46 | Lido* | 2 | 2 | 3 | 2 | 2 | 3 | 1 | 46 | elevated | medium | none | - | p/lido |
| 46 | Steakhouse Financial* | 13 | 2 | 2 | 3 | 2 | 3 | 1 | 46 | elevated | medium | none | - | r/steakhouse-financial, m1 |
| 48 | PancakeSwap | 15 | 2 | 2 | 2 | 2 | 3 | 2 | 43 | elevated | low | none | - | r/pancakeswap, m1 |
| 49 | ether.fi | 10 | 2 | 2 | 2 | 2 | 3 | 1 | 42 | elevated | medium | none | - | r/ether-fi, m1 |
| 50 | Tornado Cash | 41 | 1 | 3 | 1 | 2 | 2 | 2 | 35 | moderate | medium | none | - | r/tornado-cash, m4 |

## 4. Notes on each protocol

Each note gives the position reviewed, what drives the score, dated events with who bore the loss and where recovery stands, and links to the most load-bearing public sources. Source IDs are local to each review. Every statement is the reviewer's or the merge's reading of its sources at the cutoff, not an independent finding of this write-up.

### Critical band (80-100)

**1. Binance staked ETH (80).** WBETH and legacy BETH holders on Ethereum and BNB Chain, on Binance or self-custodied. All six dimensions are 4: Binance custody and pooled backing, a reported single proxy admin that can replace token and queue logic at once, a Binance-set conversion rate, a deployed V3 without a matched audit, and no reconciliation of staking liabilities against validator assets. On 2026-10-29 Binance custody reportedly lost about 29,934 WBETH. Withdrawals reopened on 2026-11-03 and Binance reported the assets replenished by 2026-11-13, but recovery of the stolen assets was still open at the 2026-12-01 update. Reopening, replenishment and recovery are separate claims, and only the first two are reported done. No continuing general freeze or insolvency was found. [S15](https://www.binance.com/en/square/post/384238439807350) [S17](https://bitquery.io/investigations/binance-hack) [S18](https://www.binance.info/en/blog/community/2389609752772696140) Source flag: 9 of its sources failed reread.

**1. KernelDAO (80).** Kelp rsETH on Ethereum and L2s, the Gain vaults agETH and hgETH, and the claims-only Kernel product on BNB Chain. On 2026-04-18 the legacy bridge escrow lost 116,500 rsETH (about $292-293m), which left bridged holders temporarily underbacked. Withdrawals reopened on 05-14 and backing was reported restored by 05-26, with no lasting rsETH haircut found, so this 80 does not describe an ongoing insolvency. What remains: hgETH's conversion rate fell from 1.0368 rsETH (04-27) to 0.9981 (09-09) with the cause and realized losses unknown; holders on routes retired in June and October face conditional quarterly claims with a 2027-06-15 deadline; exits take roughly 15 to 21 days; the BNB Chain product is withdrawals-only. Four of six dimensions are imputed. [S10](https://governance.aave.com/t/aave-labs-180-day-report/26342) [S12](https://blogs.kerneldao.com/blog/recovering-rseth-from-sunset-networks) [S18](https://curation.yearn.fi/report/kerneldao-hgeth/) Source flag: 5 of its sources failed reread.

### High band (60-79)

**3. Polymarket (79).** Funded Polygon wallets holding pUSD or outcome tokens, order-book makers, and idle Perps collateral; there is no standard LP. The venue controls matching and relaying, collateral and wallet contracts are upgradable with owners and delays unverified, and payouts depend on resolution (a 2025-03-25 market settled Yes after UMA voting despite no announced agreement [PM20](https://finance.yahoo.com/news/polymarket-uma-communities-lock-horns-120148300.html)). On 2026-10-29 active wallet sessions were abused: about $2.7m was stolen, and the official 10-30 update reports about $1.2m of further compensation and 95% of affected wallets fully refunded, with 37 of 726 still under verification on 11-01. A 2026-06-25 vendor incident (an estimated $3m) has refunds pledged but not verified complete. No continuing exploit or product-wide freeze at the cutoff. [PM15](https://status.polymarket.com/cmvvek1i90eme14ruga1z6tuj) [PM16](https://thehackernews.com/2026/11/hackers-steal-about-27-million-from.html) [PM19](https://www.techradar.com/pro/security/prediction-market-giant-polymarket-hit-by-cyberattack-with-company-confirming-user-funds-stolen-here-is-what-we-know) Source flag: 3 of its sources failed reread.

**3. Re (79).** Eligible holders of senior reUSD and mezzanine reUSDe, tokenised claims on reinsurance capital. Exits are KYC-gated and capped (the review reports 20% aggregate daily and 10% per-wallet caps), and reUSDe pays in quarterly windows that can fill pro rata. Recourse runs through unsecured notes and segregated portfolios, and the October 2025 agreed-upon-procedures report excludes token backing and redeemability [S10](https://storage.googleapis.com/foundation-files/AUP-Report-2025.pdf). reUSD was paused on 2026-10-29 and reopened on 10-30 [S13](https://eth.blockscout.com/api/v2/transactions/0x43a72888c7787ae2567642095d88c1ae48a1c51936987501522f3415bff6f7cd/logs) [S14](https://eth.blockscout.com/api/v2/transactions/0x2f484242a13671d45bbe14883194864a0662d2c833983e821ece4823a97921c5/logs); the October reUSDe window was finalized on 11-16. No unresolved core loss or freeze was found. The roughly $36.4m of PT-reUSD liquidations on 2026-08-25 fell on leveraged borrowers downstream, outside the scored claim. Source flag: 7 of its sources failed reread.

**5. Fluid (77).** Lending fTokens, DEX smart-collateral positions, the Lite vaults and a Sui market; products on a chain share one Liquidity Layer. Five dimensions are imputed, giving the widest range in the table. The Resolv USR depeg of 2026-03-22 left about $21m of bad debt; the $19.3m residual was allocated to Resolv, the treasury and the team on 05-11 and lenders were reported whole, but DEX LPs bore inventory losses with only 50% coverage promised and no payout ledger verified [S9](https://gov.fluid.io/t/post-mortem-treasury-actions-and-forward-strategy-following-resolv-incident/1774). Open at the cutoff: a Smart Debt pricing defect has kept DEX v1 swaps paused since 2026-11-26, and the fix (IGP-144) was still queued on 12-05; withdrawals stayed open and Fluid reported no principal loss [S11](https://fluid.io/gov/proposals/144) [S19](https://www.coindaro.com/fluid-dex-swaps-paused-mythos-security-review/). Source flag: 3 of its sources failed reread.

**6. Grove Finance (76).** Sky's credit allocator. The core position is Sky's own USDS credit line; retail exposure is indirect through Sky sUSDS and a Sky farm, or direct through one Morpho vault on Base, and those claims bear losses differently. Four dimensions are imputed: live facets and spoke builds are not matched to audits, the $500m Galaxy warehouse facility is committed capacity with the drawn balance and loan tape unverified [S9](https://grove.finance/blog/grove-and-galaxy-digital-announce-usd500-million-warehouse-lending-facility), and the real-world-asset holdings exit on issuer calendars from daily to quarterly. No exploit, insolvency or freeze was found in coverage to 2026-11-30 [S4](https://www.coindaro.com/projects/grove-finance-sky-credit-allocator/).

**6. Jito (76).** JitoSOL together with restaking vault tokens (VRTs), scored as one row. Plain JitoSOL has no direct penalty exposure to the restaked services; the VRTs add dilution, upstream token risk and an exit that needs a ticket, two epochs and a burn. The four imputed dimensions come from unmatched audit coverage of the live programs, unknown vault controller quorum and untested VRT claimability. On 2026-10-26 a staking-provider key compromise reportedly took about 1,343 SOL-equivalent from operators; the trace found delegated principal untouched, and recovery is unverified [S16](https://www.bitquery.io/investigations/solflare-validator-hack). No critical pool or VRT flag was found [S03](https://proofofaudits.com/explorer/solana/protocols/jito-stake-pool). Source flag: 5 of its sources failed reread.

**6. Lista DAO (76).** slisBNB, lisUSD, Moolah lending vaults and StableSwap LPs on BNB Chain and Ethereum. Open items: the Re7 USD1 vault after the USDX collateral failure of 2025-11-06 (forced liquidation recovered over 2.9m USD1 and a pro-rata 481,801.15 USD1 claim went live on 2025-11-21, full recovery unverified [S13](https://blog.lista.org/the-re7-vault-forced-liquidation-a-recap-and-moving-forward)); recovery of the MEV Capital USDT/sUSDX exposure unverified; one Resolv-linked loan of about $26k outstanding at 2026-03-27 [S20](https://panews.io/articles/019d2caf-d98a-75eb-96bd-be40edd749ed). Pauses of staking and lending on 2026-11-30 were reversed on 12-01 with the cause undisclosed. The outcome of the legacy CDP sunset rests on a single mirrored post. Source flag: 4 of its sources failed reread.

**6. Uniswap (76).** Canonical v2, v3 and v4 LPs, representative v4 hooks and the DAO-owned Earn vaults, scored together. The review found no exploit, insolvency or freeze in the canonical AMMs or Earn; the Cork (2025-05-28) and Bunni (2025-09-02) losses were in third-party hook integrations. The 76 is driven by missing evidence: five dimensions are imputed because bytecode-to-audit reconciliation, a hook inventory, Earn vault state and per-chain admin attestation were not verified. A plain v2 or v3 position is a narrower exposure than this row describes. The Earn vault roles rest on an executed governance record [S10](https://gov.uniswap.org/t/executed-temp-check-rotate-sentinel-addresses-on-the-duni-owned-uniswap-earn-vaults/26281); a November proposal to change the v4 fee system is not shown to have executed [S9](https://gov.uniswap.org/t/temp-check-upgrade-the-v4-protocol-fee-system/26348). Source flag: the failed sources were not identified, and two spot checks at orchestration did not clear it.

**6. USDD (76).** USDD v2 holders and sUSDD savers on TRON, Ethereum and BNB Chain. Control is the only 5 in the cohort: a 2025-01-24 audit states that the admin multisig is fully trusted, can access user funds and could act with zero delay [S6](https://reports.chainsecurity.com/DecentralizedUSD/ChainSecurity_DecentralizedUSD_USDDV2_Audit.pdf). That is a statement as of the audit, not proof of the control state at the cutoff, and current signers and thresholds are undisclosed. There is no accounting-firm reserve attestation, and exit at par is limited by the peg module's available balance. No unresolved flag at the cutoff; the legacy peg breaks of 2022 and 2023 recovered, but sellers during the discount realized losses. With 5 of 14 sources failing reread, the control and economic scores are less firmly evidenced than they look. Source flag: 5 of its sources failed reread.

**11. Convex Finance (75).** Holders of Convex receipts over Curve, Frax, f(x) and Prisma positions. Most risk is inherited: a receipt can return its full units while the Curve pool or lending vault beneath it is impaired. Open at the cutoff: the Curve CRV-long lending market's bad debt of 2025-10-10. The review's chain read on 2026-12-05 showed the Convex pool for it closed to deposits, with about 2,167 crvUSD withdrawable against roughly 3.61m shares, alongside an active recovery pool [CV18](https://news.curve.finance/curve-monthly-recap-may-june-2026/). A 3-of-5 Safe controls the core; vlCVX locks for 16 epochs; Prisma is winding down. No Convex-native exploit or platform-wide freeze was found [CV11](https://app.blockworks.com/projects/convex-finance-2/disclosures). Source flag: 5 of its sources failed reread.

**11. SUN (75).** SunSwap V1 to V4 and SunCurve LPs, farms, veSUN escrow, SunPump buyers and SunX balances on TRON. The old JustSwap audit does not cover the live V2 to V4 pools, and SunX custody rests on a vault and MPC signers with no verifiable liabilities ledger. The USDJ shutdown of 2025-11-17 left holders, including LPs holding that inventory, with roughly 1.5532 TRX per USDJ (about $0.45 then) and a 1:1 USDT route for eligible pre-shutdown holders; eligibility and payout completion are unverified [SU8](https://support.just.network/hc/en-us/articles/52719795613465-Updates-on-Handling-of-Funds-Not-Timely-Returned-Following-USDJ-System-Shutdown). The legacy farm's self-service deadline of 2025-12-20 has passed and later principal access is unresolved [SU7](https://sunio.zendesk.com/hc/en-us/articles/52543290860825-Announcement-on-the-Withdrawal-of-Assets-from-SUN-io-Liquidity-Mining-Pools). No ongoing exploit or principal-wide freeze was found. Source flag: 6 of its sources failed reread.

**13. Concrete (74).** Earn V2 vaults; the main position is ctDeltaWeETH, about $420m of about $800m. The source is private, no verified bytecode was found, and the main vault's strategy is undocumented [S2](https://docs.concrete.xyz/Developers/architecture-core-concepts/). The review's own chain read (no URL) found a 1-of-2 Safe owning the vault and no timelock in the docs. Exits are epoch-queued. No loss is confirmed. Watch item: protocol TVL fell about 21% between 2026-12-03 and 12-05 with the share price unchanged and no cause evidenced [S7](https://api.llama.fi/protocol/concrete).

**14. Morpho (73).** Lenders in Morpho Blue markets, MetaMorpho and V2 vaults, and fixed-term Midnight. No core exploit or protocol-wide freeze was found; impairment is market-local. By 2026-09-22 lenders in the Ethereum sdeUSD/USDC market could not withdraw and some exposed vaults had written the position off [S17](https://www.bitquery.io/investigations/morpho-zombie-markets), and restitution for lenders exposed to Resolv's wstUSR (2026-03-22) is unverified. Four dimensions are imputed. A lender's outcome depends on the market or vault chosen, which is why the curator rows built on Morpho (Sentora, Steakhouse, Gauntlet) score differently from this one.

**14. Rocketswap Anubis (73).** V2 and V3 spot LPs on the Anubis chain (6714); the Base RocketSwap deployment and AnubisDAO are excluded. The V3 position manager differs from the upstream release and its source and audit are unknown; both controller addresses had no code in the review's reads; and the DAI and USDT that dominate tracked reserves are bridged tokens whose backing is unverified [S02](https://api.llama.fi/protocol/rocketswap-anubis). Two sampled exits on 2026-12-05 succeeded, which is narrow evidence [S16](https://browser.anubispace.org/api/v2/transactions/0x9851f0986465baa9446f719cf9ddc6941349fa27cd80753ee62ee88126b73e9f/logs). No loss was found on this deployment. Source flag: 1 of its sources failed reread.

**16. Jupiter (72).** JLP basket LPs, Lend Earn suppliers, jupSOL and JupUSD holders on Solana. The imputed dimensions reflect deployed program versions that drift from the audited snapshots [S08](https://proofofaudits.com/explorer/solana/protocols/jupiter-lend), control settings known only from dated snapshots, and JupUSD reserves that depend on an Ethena-operated asset. On 2026-10-29 a $44m USDC withdrawal used 99.94% of Lend's spare liquidity, leaving $88.89 against $416.1m owed on 10-30 [S12](https://bitquery.io/investigations/jupiter-lend-usdc-liquidity-crunch); some capacity had returned by 10-31 [S13](https://solanacompass.com/news/jupiter-lend-usdc-withdrawals-return-as-kamino-resumes-solbtc-borrowing). Capacity at the cutoff and any principal haircut are not established. The roughly $159m of JLP stolen on 2026-04-01 was taken from Drift's custody and fell on Drift users. Source flag: 6 of its sources failed reread.

**17. Venus (70).** vToken suppliers on BNB Chain and other chains, including the Fluid-based Flux markets. No protocol-wide insolvency or freeze, but four market-level items were open in the review's own reads at the cutoff: the ZKsync wUSDM market cash-blocked since the 2025-02-27 exploit with about 925,141 wUSDM of recorded bad debt; a matured PT-USDe market on BNB Chain and the legacy Ethereum rsETH market with redemption paused and shares outstanding; and bad debt in at least ten legacy isolated-pool markets [S01](https://docs-v4.venus.io/deployed-contracts/markets). Resolved: the 2026-03-15 THE incident (about $2.15m of bad debt) was covered on 03-30 [S16](https://api.venus.io/governance/proposals/604). BNB Chain USDC and FDUSD reached 100% utilization in November [S19](https://community.venus.io/t/allez-labs-risk-update-november-2026-drawdown/6029). The $31.6m Flux repayment figure rests on one news mirror. Source flag: 3 of its sources failed reread.

**18. Huma (69).** PST and mPST holders of Huma 2.0 on Solana, funding payment receivables originated by the affiliated firm Arf. Owner keys can upgrade and pause with signer thresholds unverified; credit is concentrated in one originator; and the zero-default record and roughly 2% first-loss cover rest on disclosure without a verified loan tape. The deprecated V1 pools on Polygon lost about $101,400 on 2026-05-11; Huma reported V2 unaffected and recovery is not established [HU15](https://crypto.news/huma-finance-legacy-v1-contract-on-polygon-exploited-for-101400-usdc/). No current default, impairment or exit freeze was found.

**18. JustLend (69).** jToken, Moolah V2 and sTRX holders on TRON. The July 2026 V1 Comptroller, the current staking contract and Moolah lack matching reviews, and one address is reported as admin of the staking and rental proxies. The DAO used reserves to clear a 626,872.62 USDCOLD borrower shortfall, cleared per the 2026-04-14 notice [S13](https://support.justlend.org/hc/en-us/articles/56951138448025-Announcement-on-JustLend-DAO-s-Repayments-of-USDCOLD-Market-s-Bad-Debts); USD1 and wstUSDT markets stopped taking new positions on 2026-11-23; legacy USDJ routes remain conditional. No outstanding exploit, insolvency or confirmed freeze. Theft proceeds from the Binance incident were traced into a JustLend market, which is not evidence of a JustLend loss. Source flag: 5 of its sources failed reread.

**18. Sentora (69).** A curator: Morpho V2 vaults for PYUSD and RLUSD, Kamino vaults, an Aave V4 hub, Kraken Earn vaults on Veda and Upshift vaults. The main PYUSD and RLUSD vaults show 1-of-1 owner and curator Safes with three-day delays on increases [S02](https://app.morpho.org/ethereum/vault/0xb576765fB15505433aF24FEe2c0325895C559FB2/paypal-usd-main). An independent snapshot of 2026-11-29 shows about 2% of the PRIME vault available against about 93% idle in the vault co-curated with Spark, so exit capacity depends heavily on the vault [S01](https://www.coindaro.com/projects/sentora-defi-vault-curator/). After the Binance theft Sentora reported one liquidation of about $35k, no bad debt and redemptions met on 10-30 [S16](https://sentora.com/market-events/market-incident-report-binance-hot-wallet-exploit).

**21. Rocket Pool (67).** rETH holders under the Saturn 1 release. Contract risk is imputed: the Saturn review found 2 critical and 4 high findings, all marked fixed [S4](https://cdn.cantina.xyz/reports/cantina_rocketpool_jun2025.pdf), and a later reviewer recommended another full review. Exit is 4 because burning rETH needs available ETH with no holder queue, and one independent read on 2026-11-25 found virtually no burn collateral [S10](https://btb.finance/agents/protocols/rocket-pool). That read is a single source, and selling on the market remains possible. No critical flag for the scored products. Source flag: 3 of its sources failed reread.

**22. Hyperliquid (66).** Idle USDC balances and shares of the HLP vault on HyperCore; there is no standard LP. The core engine has no current audit mapping, and an independent estimate puts 47.5% of stake with five Foundation validators. HLP bore about $4m on 2025-03-12 and about $4.9m of bad debt on 2025-11-12, and the 2025-03-26 JELLY position was settled by validator decision [S8](https://neutralis.finance/insights/is-hyperliquid-safe) [S10](https://app.blockworks.com/projects/hyperliquid/disclosures). No flag was outstanding in the latest cited evidence; exits at the cutoff were not tested.

**23. EigenCloud (EigenLayer) (65).** Direct restakers on EigenLayer core, Ethereum. A fault or a discretionary decision by a restaked service can slash up to 100% of the stake allocated to it; a normal exit takes about 14 days; a 9-of-13 Safe can upgrade immediately. A redistribution reported from 2026-03-29 (EigenYields) diverted delegated stETH; two early exits were later traced receiving stETH on 05-27, and settlement for the whole cohort is unknown [S12](https://forum.eigenlayer.xyz/t/eigenyields-yield-avs-slashed-250m-on-march-29-2026-delegator-funds-redirected-to-vaults-via-redistributable-slashing/14799). No core exploit, insolvency or freeze is outstanding. One imputed dimension gives the narrowest range in the table. Source flag: 2 of its sources failed reread.

**23. Falcon Finance (65).** USDf and staked sUSDf holders on Ethereum. Off-chain operators manage reserves and hedges, and role holders, custody signers and delays were not verified; direct redemption is reported as limited to whitelisted users with a seven-day cooldown [S1](https://docs.falcon.finance/mechanism/redemptions). USDf traded near $0.94 in July 2025 and reportedly recovered. The evidence base is thin: six sources, two of them search results the reviewer did not open [S2](https://docs.falcon.finance/resources/audits).

**23. Upshift (65).** Holders of vault receipts on EVM chains, Solana and Stellar. The owner Safe can pause and sweep idle vault assets immediately, and the EVM proxy admin is an untimelocked 4-of-6 [S01](https://docs.upshift.finance/vault-architecture/risk-controls). Two episodes are unsettled: in March 2026 several vaults had Resolv-related exposure with withdrawals unprocessed and no verified final repayment or haircut, and on 2026-04-18 Kelp-related vaults were frozen [S08](https://www.coindaro.com/projects/upshift-yield-vaults/). Settlement product by product remains open, and the March account rests on repost archives. Source flag: 6 of its sources failed reread.

**26. Curve Finance (60).** Ethereum LPs in the StableSwap and CryptoSwap pool families. Two LP losses are documented: the July 2023 compiler failure in four legacy pools, later compensated through a CRV vesting allocation whose dollar value is uncertain [S11](https://hackmd.io/@LlamaRisk/BJzSKHNjn); and the DUSD/USDC pool on 2026-01-20, about $4.2m of direct loss caused by an external protocol's accounting, with refunds made and full recovery unverified [S2](https://makinafi.substack.com/p/post-mortem-january-20th-2026-incident). The 2026-11-10 burner incident cost the DAO about $38,200 in fees, not LP funds [S10](https://github.com/curvefi/security-incident-reports/blob/main/disclosures/2026-11-10.md). No protocol-wide withdrawal halt was found. Source flag: 2 of its sources failed reread.

### Elevated band (40-59)

**27. Maple Finance (59).** syrupUSDC and syrupUSDT holders. A Security Admin can upgrade named components without delay, and the November 2026 release removed Pool Delegate Cover [S8](https://docs.maple.finance/technical-resources/releases/november-2026-release-deployment-and-upgrade.md). Withdrawal queues slowed in October (median waits of 45 and 79 hours, one request 19 days) and improved from 11-10 [S9](https://bitquery.io/investigations/maple-finance-syrupusdc-loans). On 12-05 the product page showed $123.4m immediately available against $598.9m of deposits [S10](https://maple.finance/transparency/products/syrupusdc). No unresolved exploit, insolvency or freeze.

**28. Gauntlet (58).** A curator of Morpho vaults. Principal impairment is documented: the USDC Core and Frontier vaults took bad debt from Resolv USR on 2026-03-22. A deal announced on 06-03 set 4,379,827 USDC of restitution and defers claims for vaults that are still liquid, so it is partly unresolved [S2](https://www.credora.network/blog/posts/morpho-vault-risk-rated-vs-unrated-vaults-during-the-resolv-exploit/) [S4](https://www.bitget.com/asia/amp/news/detail/12560605443387). On 2026-11-05 V1 supply queues were closed after a client vulnerability; withdrawals stayed conditional on market cash and reopening was not confirmed at the cutoff [S6](https://www.kucoin.com/news/flash/gauntlet-pauses-v1-vaults-deposits-amid-op-reth-vulnerability). The Prime vaults had no USR exposure in the cited review.

**28. Sanctum (58).** The INF LP token and Sanctum-issued staking tokens on Solana. Contract risk is imputed because the April controller and November stake-pool builds were not matched to audits; the review says confirmed coverage would give 48. On 2025-10-10 the unstaked SOL buffer ran out and an emergency unstaking of about 300k SOL restored liquidity, with no holder loss documented [S7](https://sanctum.so/blog/october-10-debrief-inf-stabilizes-lst).

**30. Binance Staked SOL (56).** BNSOL holders, on-chain or on Binance. This is the thinnest evidence in the cohort: two sources in the review and one product FAQ added at merge [S03](https://www.binance.com/en/earn-faq/light/sol-staking/faq). Pool keys, quorum and upgrade authority were not identified, and there is no incident history or exit test. It is a separate product from Binance staked ETH with its own backing, and the review found no BNSOL incident within that narrow evidence.

**31. Sky (55).** sUSDS, USDS and DAI holders on Ethereum. The economic dimension is imputed because the backing mix and surplus at the cutoff were not verified. No in-scope loss or impairment was found, on a set of nine mostly first-party sources [S2](https://developers.sky.money/protocol/tokens/susds/). Spark and Grove sit downstream of Sky's balance sheet.

**31. Veda (55).** BoringVault share holders. Control is imputed: deployment-specific authorities, signer thresholds and delays were not verified. No in-scope loss was found in limited coverage of five sources [S2](https://docs.veda.tech/security-and-risk-controls/smart-contract-security). Veda underlies ether.fi Liquid, the Kraken vaults curated by Sentora, and Nonce Capital.

**33. Ethena (54).** USDe and sUSDe holders. Direct redemption is open only to whitelisted counterparties; other holders exit through the sUSDe cooldown and secondary markets, and backing sits with off-chain custodians and venues. No unresolved exploit, insolvency or freeze. The Q3 update reports backing of 101.43% and a reserve fund of $62.57m [S11](https://gov.ethenafoundation.com/t/ethena-s-july-september-2026-governance-update/857); the October update reports about $8.8m of exposure to the Binance incident as covered [S12](https://gov.ethenafoundation.com/t/ethena-s-october-2026-governance-update/879). The timelock and multisig setup was not verified on-chain.

**33. Raydium (54).** AMM v4, CPMM and CLMM LPs on Solana. Contract risk is imputed: no audit is listed for the 2026 redeploys, and two critical bugs were caught by whitehats and fixed in 2024 and 2025. A 3-of-5 treasury multisig without a timelock can disable withdrawals per pool [S1](https://docs.raydium.io/security/admin-and-multisig.md). The legacy AMM v3, outside the scored scope, was drained of about $1.34m on 2026-06-10; a full refund was pledged and completion is not evidenced [S14](https://crypto.news/raydium-promises-full-refund-after-1-3m-solana-pool-exploit/). The review says closing the audit gap would give 49.

**33. StakeWise V3 (54).** V3 vault depositors and osETH or osGNO holders. Claims take about 15 hours, longer during validator churn. The Balancer V2 exploit of 2025-11-03 hit external LPs; the review reports about $21m rescued and Balancer governance about $19.7m, and neither establishes full repayment [S05](https://forum.balancer.fi/t/bip-892-distribution-of-rescued-funds-from-balancer-v2-november-3rd-2025-attacks/6883). The accepted review carried no structured source list; the merge supplied primary links.

**36. Aave (53).** V3 and V4 suppliers. The Kelp rsETH exploit of 2026-04-18 let an attacker borrow against 89,567 unbacked rsETH; the shortfall was funded by a coalition and backing was reported restored by 2026-05-26 [S10](https://governance.aave.com/t/aave-labs-180-day-report/26342). Oracle misliquidations in March 2026 were refunded [S12](https://governance.aave.com/t/direct-to-aip-wsteth-capo-oracle-incident-user-reimbursement/24275). Ongoing at the cutoff: USDC and USDT loan-to-value has been 0 on V3 Ethereum Core since 2026-10-29, which restricts borrowing against them and does not block withdrawals [S13](https://governance.aave.com/t/binance-hot-wallet-exploit-aaves-response/25954). Stablecoin reserves reached 92-100% utilization after that freeze. Per-deployment audit coverage was not verified, yet contract risk is 2 and unmarked.

**37. Kamino (51).** Lend suppliers, Earn vault holders and liquidity-vault LPs on Solana. The review's decode shows a multisig with threshold five and a 24-hour delay. Liquidations of about $19.4m in February 2026 ended without bad debt per Kamino [S8](https://gov.kamino.finance/t/kamino-risk-event-analysis-feb-5-6-2026/868), and the April response to Kelp restricted new exposure while keeping withdrawals open [S9](https://gov.kamino.finance/t/kamino-lend-monthly-risk-insights-april-2026/878). No unresolved flag.

**37. Kinetiq (51).** kHYPE holders on Hyperliquid. A 4-of-8 Safe with no timelock owns every admin role, and the Hyper Foundation holds 48.13% of stake [S8](https://curation.yearn.fi/report/kinetiq-khype/). The live implementation (2026-04-07) postdates the last core audit, yet contract risk is 2 and unmarked; with a 4 the score would be 61 (high). The governance and backing figures are about three months old (2026-09-07).

**37. Nonce Capital (51).** Curator of the ether.fi Liquid vaults on Veda, plus Midas products. It inherits Veda, ether.fi, an Aave V3 leverage loop and Midas credit. In the April Kelp shock the vault paused on 04-18 and reopened on 04-20, and the curator reported no NAV loss [S03](https://nonce-capital.xyz/blog/april-18-kelp-rseth/). The 2026-09-11 exploit of a legacy queue contract took about $40,000 plus about 2,257 sETHFI from wallets with stale approvals; reimbursement is pending and not verified complete [S05](https://etherfi.gitbook.io/etherfi/security/security-and-risks/incident-management/sep-11-incident-legacy-atomicqueue-exploit).

**40. Tydro (50).** Suppliers in an Aave V3 deployment on Ink. Governance signers, thresholds and delay are unverified although nothing is marked provisional; the review says an immaterial upgrade delay would give 54. Impairment of Kraken's kBTC custody could become bad debt for USDC suppliers. No loss was reported; the sources are first-party docs and one TVL feed [S02](https://docs.tydro.com/ii.-core-concepts/protocol-governance.md).

**41. DeFi Saver (49).** A non-custodial management tool: the funded position is the user's own smart wallet, so exit risk is 1 and most risk is inherited from the protocols the wallet uses. The audit list ends in June 2024 while newer executors are live [S8](https://docs.defisaver.com/protocol/security-and-audits). Two historical bugs (2020, 2021) ended with funds returned [S9](https://blog.defisaver.com/disclosing-a-recently-discovered-exchange-vulnerability/). This is not a pooled-deposit protocol, so its score does not compare like for like with the rest.

**42. Compound Finance (47).** Base-asset suppliers in Compound III. Governance acts through a timelock, and a Pause Guardian multisig can halt withdrawals [gov](https://docs.compound.finance/governance/). No unresolved supplier exploit, insolvency or freeze. The evidence is four first-party documentation pages and a TVL feed, hence low confidence.

**42. Liquid Collective (47).** LsETH holders who enter through allowlisted platforms. Admin Safes are 4-of-7 and no deployed timelock was established. The review read version 1.3.0 live while the docs list 1.2.1, and did not tie the bytecode to the audited commit, yet nothing is marked provisional. The 2024-01-30 validator-exit incident ended with no ETH loss and missed rewards reimbursed [LC12](https://liquidcollective.io/diligence/incident-update-jan-30). Holders outside the allowlist depend on thin secondary liquidity.

**42. Pendle (47).** Holders of principal and yield tokens and LPs in Pendle V2. A 3-of-5 Safe owns the proxy admin without delay, per the review's read. The rsETH markets were paused on 2026-04-18; Kelp reported rsETH restored on 05-26 [S17](https://cointelegraph.com/news/kelpdao-says-rseth-restored-5-weeks-after-protocol-hack), but Pendle's reopening date and any haircut to holders were not found. The 2024 Penpie loss was a third party's.

**42. Spark (47).** SparkLend suppliers, Savings V2 vault holders and the Spark Liquidity Layer. Sky governance controls upgrades and parameters. No critical flag. Watch item: coverage on 2026-12-02 of a $408m repayment to Sky amid USDS outflows, with no supplier loss established [R13](https://www.tokenpost.com/news/technology/67389).

**46. Lido (46).** stETH and wstETH on Ethereum. No critical flag: cited audit findings are marked fixed [LA](https://docs.lido.fi/security/audits/), and slashing incidents were covered by operators. In the 2026 operator incident the initial penalty was under 0.047 ETH; the final update of 04-22 reports 0.7973122 ETH including missed profit, covered by the operator bond and voluntary compensation [LI](https://research.lido.fi/t/incident-minor-csm-operator-slashing/11281). Gaps: emergency-pause committee parameters and bridged wstETH. Source flag: the failed sources were not identified, and two spot checks at orchestration did not clear it.

**46. Steakhouse Financial (46).** Curator of Morpho and Kamino vaults distributed through Coinbase and Robinhood. On 2026-11-19 liquidity in the Base USDC vault reportedly fell to $34m after $326m of outflows and recovered overnight without bad debt [S15](https://kitchen.steakhouse.financial/p/defi-markets-update-2026-11-24). Most of the no-bad-debt evidence is Steakhouse's own. Source flag: 1 of its sources failed reread.

**48. PancakeSwap (43).** LPs in v2, v3, StableSwap and Infinity pools. No core LP exploit was found, on six sources that are mostly code and an audit index [S1](https://docs.pancakeswap.finance/readme/audits). Actual multisigs, delays and deployed commits were not verified, hence low confidence despite the low score.

**49. ether.fi (42).** eETH and weETH holders and Liquid vault shares. In the April-May 2026 stress 542,792 ETH was redeemed with a median wait of 4.9 days and a longest of 16.7 [S4](https://etherfi.gitbook.io/etherfi/security/security-and-risks/stress-testing.md). The 2026-09-11 exploit of a legacy queue contract hit wallets with stale approvals; reimbursement was promised and completion is unverified [S6](https://etherfi.gitbook.io/etherfi/security/security-and-risks/incident-management/sep-11-incident-legacy-atomicqueue-exploit.md). The review's notes call control uncertain although the row marks nothing provisional.

### Moderate band (20-39)

**50. Tornado Cash (35).** A depositor holding the secret note for a fixed-denomination Classic pool. The lowest score reflects a narrow scope: immutable pools with no operator in the sampled contracts, no strategy and no oracle. It is not a safety endorsement. A lost or leaked note is a permanent loss; the front-end leak that began around 2024-01-01 remains a watch item for affected unspent notes [S08](https://cryptoslate.com/tornado-cash-website-discord-offline-after-community-finds-malicious-code-in-protocols-backend/); the 2023 governance capture was reversed [S04](https://rekt.news/tornado-gov-rekt); token pools carry issuer-freeze risk; and sampled pool balances do not reconcile every depositor's claim.

## 5. Events and exposures shared across rows

The rows are not independent. One failure can move several of them, so the ranking should not be read as 50 separate bets.

**Events that reached several protocols** (status as the reviews report it):

- **Binance custody theft, 2026-10-29.** Binance staked ETH: recovery of stolen assets open. Aave: markets frozen, then stablecoin loan-to-value left at 0 on one deployment. Ethena: about $8.8m of exposure to a late-October Binance security incident, reported covered. Sentora: redemption stress met, no loss reported. JustLend: proceeds traced into a market, no loss established.
- **Kelp rsETH bridge exploit, 2026-04-18.** KernelDAO: backing reported restored by 05-26; route access and hgETH value still flagged. Aave: shortfall reported restored. Upshift: vault freezes, settlement open. Pendle: rsETH markets paused, reopening not found. Fluid: rsETH markets frozen, final reopening unverified. ether.fi and Nonce Capital: pauses of one to two days. Kamino: new exposure restricted, withdrawals kept open.
- **Resolv USR depeg, 2026-03-22.** Fluid: about $21m of bad debt, lenders reported whole, LP recovery open. Gauntlet: vault bad debt, restitution partial. Lista DAO: most repaid, one small loan open. Morpho and Upshift: recovery for exposed lenders and vaults unverified. Venus: Flux repayments reported.
- **USDJ shutdown, 2025-11-17.** SUN and JustLend: holders and LPs left with marked-down inventory; payout completion unverified.
- **Legacy AtomicQueue exploit (a Veda queue contract used by ether.fi Liquid), 2026-09-11.** ether.fi and Nonce Capital: losses in wallets with stale approvals, reimbursement not verified complete.

**Open or unverified at the cutoff, regardless of score:** Binance staked ETH (asset recovery), KernelDAO (retired-route claims, hgETH decline), Fluid (swaps paused; LP recovery), Lista DAO (three vault or loan recoveries), Venus (four market-level impairments), Morpho (one impaired market), Convex Finance (inherited Curve bad debt), Gauntlet (restitution), Upshift (vault settlements), SUN (USDJ and legacy farm), Curve Finance (DUSD pool recovery), Polymarket (final refunds), EigenCloud (redistribution cohort), Pendle (rsETH reopening), Aave (stablecoin collateral restriction), Concrete (unexplained TVL drop), Rocket Pool (burn liquidity).

**Shared foundations:**

- **Morpho** underlies Sentora, Steakhouse Financial, Gauntlet, Grove Finance, parts of Spark and Veda, the Uniswap Earn vaults and some USDD reserves.
- **Sky** funds Spark and Grove Finance and holds part of Maple's syrupUSDC.
- **Binance** stands behind both Binance staking rows and some PancakeSwap pool assets.
- **TRON** carries JustLend, USDD and SUN. **Solana** carries Jupiter, Kamino, Sanctum, Raydium, Huma, Jito and Binance Staked SOL.
- **Veda** vaults underlie ether.fi Liquid, Nonce Capital and Sentora's Kraken vaults. **Hyperliquid** underlies Kinetiq. **Curve** underlies Convex. **Fluid** underlies Venus Flux. **Ethena** assets back Pendle markets and Jupiter's JupUSD routes.
- Circle's USDC and Ethereum staking recur across most rows.

Because products overlap this way, the TVL figures the reviews recorded count some assets more than once, carry different dates and scopes, and are missing for several rows. They are not summed or reported here.

## 6. Limits on comparing rows

- **Unknowns were scored unevenly.** Many reviewers imputed a 4 where deployed code could not be matched to an audit. Others, facing the same gap, gave 2 or 3 and marked nothing: Aave, Kinetiq, DeFi Saver, Liquid Collective, ether.fi, Pendle and Tydro are examples. The merges and reviewers state these sensitivities: Kinetiq would be 61 (high) with contract risk at 4; Tydro 54 with control at 4; Raydium 49 and Sanctum 48 if their audit gaps were closed. Original scores are kept; nothing was rescored, because doing so without new evidence would replace the reviewers' judgment with this write-up's.
- **Ranges overlap.** Of the 34 rows with imputed dimensions, 25 have a lower bound under 40 and 15 span from under 40 to 80 or more. USDD's range uses its actual marked values (control 5), and StakeWise's its marked control 3.
- **The two 80s differ.** Binance staked ETH is a centralized custody product with a theft whose asset recovery was still open. KernelDAO is a restaking product whose bridge loss was reported restored, scored high on remaining access problems and four imputed dimensions.
- **The lowest score is scope-dependent.** Tornado Cash's 35 describes a note-holder in immutable pools: it is the lowest reported score for that narrow position, not a judgment that using it is safe. DeFi Saver's 49 describes a self-custody tool whose risk is mostly inherited.
- **One row can cover several positions.** Uniswap, Jito, Fluid, Grove Finance, Polymarket and the curators each bundle positions with different risks under one score.
- **Source flags.** The reread flagged 2 of 5 pilot results and 19 of 44 checked in the second batch. It did not say which source or passage failed, so no flag could be traced or cleared; a page loading again shows availability only. Flagged rows keep their scores and their `*`. The merges name the claims most exposed: the size and timeline of the Binance theft, USDD's control and economic scores, Rocket Pool's exit score (one source), Venus's Flux repayment figure and Fluid's per-chain isolation claim.
- **Citation repairs.** Merges remapped source IDs for Spark, PancakeSwap, ether.fi, Huma, Pendle and Upshift, inferred Concrete's (two IDs unresolved), reconstructed Curve's links and supplied links for StakeWise. Links in this report follow the merges' registers.
- **Timing.** Events after the cutoff are excluded. Several load-bearing readings are older: Kinetiq's governance data (2026-09-07), Rocket Pool's burn liquidity (2026-11-25) and Venus's market checkpoint (2026-08-27).

## 7. What is missing

- A second, independent review of any protocol; with one reviewer each, a reviewer's strictness cannot be separated from the protocol's risk.
- A harmonized treatment of unknowns across all 50 rows, which would need the missing evidence rather than a rule.
- The identity of the failed sources behind the 21 flags.
- Verification of the open recoveries and reimbursements listed in section 5.
- Position-level scores for the multi-product rows.
- Comparable, deduplicated TVL at one timestamp.

Review coverage is 50 of 50; evidence coverage within the reviews is incomplete in the ways stated.

## 8. Results this report rests on

- `defi-risk-pilot-e01`: items `aave`, `lido`, `morpho`, `ethena`, `uniswap` (5 accepted; 5 dataset rows).
- `defi-risk-reviews-e02`: 45 accepted items (45 dataset rows), read through `merge-01` (TVL ranks 4, 6-11, 13-15), `merge-02` (16-25), `merge-03` (26-35), `merge-04` (36-45) and `merge-05` (46-50). Items `jito`, `upshift`, `re`, `kerneldao` and `rocketswap-anubis` were also read directly and agree with `merge-04`.
- Orchestration notes from the four episodes, for the frozen roster, the rubric and the Lido and Uniswap source spot checks.
