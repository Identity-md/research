# Deposit risk across 50 leading DeFi products

**Aave V3 and Polymarket International tied for first at 80/100 in the submitted reviews. Both critical ratings are conditional.** Aave’s reviewer treated reserve deficits as unresolved principal loss. Polymarket’s reviewer carried an October refund gap forward to December. The available evidence leaves both judgments open.

**CIAN Yield Layer had the highest weighted score, 76**, followed by Binance Staked SOL at 74. Hyperliquid Earn and Venus Core Pool tied at 73. CIAN combines upgrade authority, leverage and withdrawals that need operator action. All four assessments have low confidence. At the other end, **Uniswap V3 scored 22**. Its review has incomplete citations and weak evidence for several low grades.

The reviews assess the risk of losing principal or being unable to withdraw for a prolonged period. The evidence cutoff was **2026-12-18T20:41:30Z**. Ordinary price changes in the underlying token are excluded. A penalty, a bad liquidation, a failed redemption or loss of backing can still count. Scores compare the products and versions reviewed. They do not estimate the probability or size of a loss.

## Ranking from highest to lowest risk

**Score** is the number the reviewer submitted. **Rank** orders those scores. **W** is the [weighted sum](#how-the-scores-work) of the same six grades, with Defi Saver’s addition corrected and no minimum score imposed on [the two disputed cases](#what-changes-the-ranking). **W rank** orders those sums. Each rank is one plus the number of products scoring higher in that column. Ties share a place and appear in ascending order by family key.

Read the six grades from left to right as **C** smart contracts, **G** governance and custody, **E** economics, pricing and credit, **L** liquidity and exits, **D** external dependencies, **O** operations. Higher is worse. A **4i** counts as 4 and marks a grade explicitly assigned for missing evidence. **!** marks a source-check flag.

**At least 36 reviews are provisional** because confidence was low, a source check raised a flag, or both. Select a product to see its scope, protections and [evidence gaps](#evidence-limits).

| Rank | Product | Score | Band | W rank | W | C/G/E/L/D/O | Confidence | Main concern |
|---:|---|---:|---|---:|---:|:---:|---|---|
| 1 | [Aave V3](#aave-v3) | 80 | Critical | 36 | 53 | 2/2/4/3/3/2 | Medium ! | WETH deficits |
| 1 | [Polymarket International](#polymarket-international) | 80 | Critical | 5 | 72 | 3/4/4/3/4/5 | Low ! | Session compromise |
| 3 | [CIAN Yield Layer](#cian-yield-layer) | 76 | High | 1 | 76 | 4/4/3/4/4/4 | Low ! | Operator-dependent exits |
| 4 | [Binance Staked SOL](#binance-staked-sol) | 74 | High | 2 | 74 | 4i/4/3/4/3/4 | Low ! | Custody and exit quotas |
| 5 | [Hyperliquid Earn](#hyperliquid-earn) | 73 | High | 3 | 73 | 4i/4i/3/4/3/3 | Low | Shared loan reserves |
| 5 | [Venus Core Pool](#venus-core-pool) | 73 | High | 3 | 73 | 4/3/4/4/3/3 | Low | Collateral accounting |
| 7 | [Falcon Finance](#falcon-finance) | 71 | High | 6 | 71 | 3/4/4/4/3/3 | Low | Thin USDf liquidity |
| 7 | [Huma](#huma) | 71 | High | 6 | 71 | 3/4i/4/4/3/3 | Low ! | Trade credit recovery |
| 9 | [Ethena USDe](#ethena-usde) | 70 | High | 8 | 70 | 3/4/4/3/4/3 | Low ! | Credit and hedge losses |
| 10 | [Compound V3](#compound-v3) | 69 | High | 9 | 69 | 3/4/3/4/4/3 | Medium ! | Stale collateral prices |
| 10 | [Concrete](#concrete) | 69 | High | 9 | 69 | 3/3/4/4/4/3 | Low ! | Valuation and queue limits |
| 10 | [Upshift](#upshift) | 69 | High | 9 | 69 | 3/4/3/4/4/3 | Low ! | Operator recall delays |
| 10 | [USDD](#usdd) | 69 | High | 9 | 69 | 3/4i/4i/3/3/4i | Low ! | Reserve and control gaps |
| 14 | [Lista Lending](#lista-lending) | 68 | High | 13 | 68 | 3/4/4/3/3/3 | Low | Pause and write-off powers |
| 15 | [Bittensor dTAO](#bittensor-dtao) | 67 | High | 14 | 67 | 3/4/3/4/3/3 | Low | Subnet exit depth |
| 15 | [Kelp](#kelp) | 67 | High | 14 | 67 | 3/3/3/4/5/3 | Low | Bridge failure |
| 15 | [mETH Protocol](#meth-protocol) | 67 | High | 14 | 67 | 3/4/3/4/3/3 | Medium | Upgrade and buffer risk |
| 18 | [Coinbase Wrapped Staked ETH](#coinbase-wrapped-staked-eth) | 66 | High | 17 | 66 | 3/4/3/3/4/3 | Low | Custodian access |
| 18 | [Fluid Lending](#fluid-lending) | 66 | High | 17 | 66 | 3/3/4/3/4/3 | Low | Shared collateral losses |
| 20 | [Grove Finance](#grove-finance) | 65 | High | 19 | 65 | 3/3/3/4/4/3 | Low | Issuer settlement |
| 21 | [Binance staked ETH](#binance-staked-eth) | 64 | High | 20 | 64 | 3/4/3/3/3/3 | Medium ! | Operator custody |
| 21 | [StakeWise V3](#stakewise-v3) | 64 | High | 20 | 64 | 3/4/3/3/3/3 | Medium ! | Leverage and vault control |
| 23 | [Jupiter Lend](#jupiter-lend) | 63 | High | 22 | 63 | 3/3/3/4/3/3 | Medium | Cash exhaustion |
| 24 | [Curve DEX](#curve-dex) | 62 | High | 23 | 62 | 4/2/3/3/3/3 | Low | Compiler and pool risk |
| 25 | [Convex Finance](#convex-finance) | 61 | High | 25 | 61 | 3/3/2/4/4/3 | Low ! | One-way conversions |
| 25 | [M0](#m0) | 61 | High | 25 | 61 | 2/3/4/4/3/3 | Low | Off-chain backing |
| 25 | [Tydro](#tydro) | 61 | High | 25 | 61 | 3/3/3/3/4/2 | Medium | Common price feeds |
| 28 | [Defi Saver Asset Management](#defi-saver-asset-management) | 60 | High | 23 | 62 | 3/3/3/3/4i/3 | Low | Automation upgrades |
| 28 | [Kinetiq kHYPE](#kinetiq-khype) | 60 | High | 28 | 60 | 3/4/2/3/3/3 | Medium | Queued unstaking |
| 28 | [Rocket Pool](#rocket-pool) | 60 | High | 28 | 60 | 3/3/3/3/3/3 | Low | Losses beyond bonds |
| 31 | [Liquid Collective](#liquid-collective) | 59 | Elevated | 30 | 59 | 3/4/2/3/3/2 | Medium | Shared upgrade signers |
| 32 | [Veda](#veda) | 57 | Elevated | 31 | 57 | 2/4i/3/3/3/2 | Low | Vault permissions |
| 33 | [Tornado Cash](#tornado-cash) | 56 | Elevated | 32 | 56 | 4/3/1/2/3/4 | Low ! | Proof and note security |
| 34 | [JustLend sTRX](#justlend-strx) | 55 | Elevated | 33 | 55 | 3/4/2/2/2/3 | Medium | Proxy administration |
| 35 | [Jito Liquid Staking](#jito-liquid-staking) | 54 | Elevated | 34 | 54 | 3/3/2/3/2/3 | Low ! | Epoch delay |
| 35 | [Re](#re) | 54 | Elevated | 34 | 54 | 2/3/3/3/3/3 | Medium | Underwriting losses |
| 37 | [Maple](#maple) | 53 | Elevated | 36 | 53 | 2/3/3/3/3/2 | Medium | Borrower default |
| 37 | [Raydium AMM](#raydium-amm) | 53 | Elevated | 36 | 53 | 3/3/2/2/3/3 | Low | Shared upgrade authority |
| 39 | [RocketSwap Anubis V2](#rocketswap-anubis-v2) | 52 | Elevated | 39 | 52 | 3/2/2/2/4i/4i | Low ! | Frozen token transfers |
| 40 | [Morpho Blue](#morpho-blue) | 51 | Elevated | 40 | 51 | 2/2/3/3/3/4i | Low | Market oracle choice |
| 41 | [Sky Lending](#sky-lending) | 50 | Elevated | 41 | 50 | 2/3/3/2/3/2 | Medium | Governance and USDC |
| 42 | [Pendle V2](#pendle-v2) | 49 | Elevated | 42 | 49 | 2/3/2/3/3/2 | Medium | Wrapper backing |
| 43 | [EigenCloud](#eigencloud) | 47 | Elevated | 43 | 47 | 2/3/2/3/2/2 | Medium | Slashing during exit |
| 44 | [PancakeSwap AMM](#pancakeswap-amm) | 46 | Elevated | 44 | 46 | 2/3/2/2/3/2 | Medium ! | Pool-specific hooks |
| 44 | [Sanctum Validator LSTs](#sanctum-validator-lsts) | 46 | Elevated | 44 | 46 | 3/3/1/2/2/2 | Low | Shared staking program |
| 46 | [Kamino Lend](#kamino-lend) | 42 | Elevated | 46 | 42 | 2/2/3/2/1/2 | Medium ! | Liquidation pricing |
| 47 | [Lido Liquid Staking](#lido-liquid-staking) | 37 | Moderate | 47 | 37 | 2/2/2/2/1/1 | Medium | Oracle reporting |
| 48 | [ether.fi Stake](#etherfi-stake) | 36 | Moderate | 48 | 36 | 2/2/1/2/2/2 | Medium | Validator queue |
| 48 | [SparkLend](#sparklend) | 36 | Moderate | 48 | 36 | 2/2/2/1/2/1 | Medium | Stablecoin liquidity |
| 50 | [Uniswap V3](#uniswap-v3) | 22 | Moderate | 50 | 22 | 1/1/1/1/2/1 | Medium ! | Approvals and pool assets |

## What changes the ranking

The rubric sets a minimum score of 80 when evidence shows unresolved principal loss, insolvency or an emergency withdrawal halt. **Only the Aave and Polymarket reviewers invoked it.** Neither review establishes insolvency or an ongoing emergency halt. The evidence for outstanding user losses differs substantially.

**Aave V3 moves from joint first to joint 36th without the floor.** The [17 December governance proposal](https://governance.aave.com/t/direct-to-aip-closing-the-weth-deficit-on-aave-v3-ethereum-core/26798) reports funding to cover a deficit of 52,964 wrapped ether (WETH) on Ethereum Core. Settlement still required execution. Arbitrum’s separate 29,835 WETH deficit depended on court proceedings. Restoring the backing of Kelp’s rsETH left both lending deficits to be settled separately. The review identified a gap against supplier claims but established no realized supplier loss. Resolving the flag requires settlement records for each market and evidence of any impairment to withdrawals at cutoff. See `e001-defi-pilot/aave` S5 and `e002-defi-reviews/merge-07` item-kelp-dao S8.

**Polymarket International moves from joint first to fifth.** The [30 October postmortem](https://status.polymarket.com/cmvvek1i90eme14ruga1z6tuj) describes theft through active sessions on 29 October. Trading resumed. The company reported full refunds for 95% of affected wallets at the time, including goodwill payments. [DebugBear’s account](https://www.debugbear.com/docs/october-2026-security-incident) corroborates a vendor compromise. The merge could not read the separate post used for a precise pending-wallet count. A percentage of wallets including goodwill payments cannot establish unpaid principal in December. A dated reconciliation of stolen funds and actual refunds would resolve this question. See `e002-defi-reviews/merge-09` item-polymarket S14–S17.

**Defi Saver stays high.** Its review reported 60 for both the weighted sum and final score. The grades give `18 + 12 + 12 + 9 + 8 + 3 = 62`. Correcting that sum alone ties it with Curve at rank 24. With both floors removed they tie at 23. The reviewer called governance, economics and liquidity unsupported while giving each 3 with some rationale. Assigning 4 to all three would give 73. That is a sensitivity test only. Neither column changes the agent’s grades. See `e002-defi-reviews/merge-07` item-defi-saver.

## How to interpret close scores

- **Equal totals can hide different risks.** At 73, Hyperliquid Earn has two grades driven by missing evidence about code and governance. Venus has a documented collateral-accounting incident and a reported repayment. The next useful checks differ. For Hyperliquid they are release and change controls. For Venus they are executed withdrawal restarts and remaining creditor claims.
- **Follow the claim through each layer.** Kelp’s bridge problem reached Aave through collateral. A vault using Aave or a staking product using a lending buffer can depend on the same liquidity as a direct supplier. Counting names overstates diversification. For Curve and Convex, trace both the underlying pool and the wrapper’s route back to cash.
- **How a user exits matters.** A staking receipt may have both a slow native redemption and a faster sale at a discount. A seller of a one-way wrapper may have only the market. For a lender, even sound collateral does little for an immediate withdrawal when every unit of cash is on loan.
- **Read the grades as well as the total.** Operations carries only one point per grade. Polymarket retains its 5 for operations even without the floor. Tornado Cash’s elevated total also warrants reading alongside the specific proof-system warning in its review.

## Selection, scoring and evidence

The job record lists 50 workers and 50 single-product assignments. The final batch records show one accepted review per distinct family key, with no failed or missing assignments. They do not disclose individual reviewer identities, so distinct authorship cannot be independently verified. The two research datasets are `e001-defi-pilot` (5 rows) and `e002-defi-reviews` (45 rows). The nine accepted merges preserve the second batch’s reviews and add no new scores.

### What qualified as a top product

The first selection note records the [DefiLlama protocols feed](https://api.llama.fi/protocols) at 2026-12-18T20:41:29.737926+00:00. The selector kept positive numeric core total value locked (TVL), excluding Bridge, CEX, Canonical Bridge, Risk Curators and Staking Pool. It sorted by descending TVL and then ascending slug, retained the largest product per `parentProtocol` after stripping `parent#` (otherwise the slug), and took the first 50. See [DefiLlama’s TVL definitions](https://docs.llama.fi/analysts/data-definitions).

The resulting size rank belongs to one product per family key. Custodial staking and real-world asset products remained eligible, and separate products can share an operator. The two Binance tokens have separate keys. TVL carries no scoring weight. Overlapping assets make addition misleading. The feed changes over time. The recorded response SHA-256 is `f5a18781f51af803daffbb8f51426213fdf82ede467faeb300afce3c383647bd`. The frozen roster in the selection note supplies the reference for matching reviews.

### How the scores work

Under `defi-risk-v1`, **W = 6C + 4G + 4E + 3L + 2D + O**. Each grade runs from 0 to 5. A 0 requires negligible exposure supported by evidence, 1 means low exposure with strong controls, 2 moderate, 3 elevated, 4 high or unsupported and 5 demonstrated critical. Unsupported grades take 4 and low confidence. The final score equals W unless a qualifying event raises it to at least 80. One step in the contract grade moves W by six points. A one-point separation in this ranking deserves little weight.

The following counts are calculated from the individual reviews and the two ranking columns.

| Risk band | Score range | Submitted | Recomputed without floors |
|---|---:|---:|---:|
| Critical | 80–100 | 2 | 0 |
| High | 60–79 | 28 | 29 |
| Elevated | 40–59 | 16 | 17 |
| Moderate | 20–39 | 4 | 4 |
| Low | 0–19 | 0 | 0 |

### Evidence limits

- **Confidence concerns evidence quality.** Reviewers gave 21 medium and 29 low ratings. None claimed high confidence. Medium allows limited gaps. Low signals major gaps or imputation. Source checks flagged 4 pilot reviews and 15 later reviews. With 12 also low-confidence, at least 36 reviews are provisional. The other 14 are medium and unflagged, with no guarantee of full validation. A flag applies to the review. The batch records do not identify the particular links at issue.
- **Timing matters.** Of 50 retrieval timestamps, 48 follow the cutoff. Maple’s midnight entry and Falcon’s 20:00 UTC entry also warrant caution. Dated documents can support historical events. Mutable pages, later balances, draft audits and proposed votes alone cannot establish the implementation, liquidity or remedy in force at cutoff.
- **Checks have different limits.** The ranking was rebuilt from all five original pilot results and all nine merges. The 14 input digests matched. Product identities, selection ranks and TVLs matched the frozen roster. All reported bands fit the submitted scores and 49 weighted sums matched. Source spot checks included the two critical cases. Complete verification of underlying claims, contract audits, historical state and executable withdrawals was outside this synthesis. Some links could not be reopened.
- **Missing evidence affects both ends.** Explicit imputation raises some scores, while optimistic assumptions can lower others. For example, the SparkLend and Uniswap V3 reviews give low grades despite material gaps. An audit list does not show that a fix reached a particular deployment. An empty incident list cannot rule out losses.

## Product reviews and sources

These notes follow the table order. Each reports the reviewer’s assessment with material qualifications from the merge and reconciliation notes. **Size rank** refers to the frozen selection. The result identifier names the pilot item or the merge and its original item. **S** numbers are local to that item. Links reproduce selected source references from the reviews. Kamino and Uniswap supplied incomplete references without URL lists, so those notes cite the items directly.

### Aave V3

**V3 lending pools across chains, especially Ethereum Core and Arbitrum, reported v3.8.** Unbacked rsETH entered as collateral and left WETH shortfalls. A freeze can limit new borrowing while old loans keep cash tied up. Governance delays, guardians and Umbrella offer partial protection. Coverage depends on the asset and network. The review matched audits through v3.7 only. The two recovery paths require separate evidence.

Size rank 2 · `e001-defi-pilot/aave` · [Deficit proposal S5](https://governance.aave.com/t/direct-to-aip-closing-the-weth-deficit-on-aave-v3-ethereum-core/26798) · [Umbrella coverage S10](https://aave.com/docs/aave-v3/umbrella) · [Release history S3](https://raw.githubusercontent.com/aave-dao/aave-v3-origin/main/README.md)

### Polymarket International

**International markets on Polygon, legacy conditional tokens and the Protocol V2 rollout.** A vendor script exploited active sessions to move funds. Trading resumed after the operator removed the script and reset sessions. For open positions, a thin order book or disputed outcome can still delay recovery. Market resolution and pUSD depend on privileged roles. Signer thresholds and audit coverage of the latest rollout remain unclear. Correctly settled losing bets are excluded.

Size rank 47 · `e002-defi-reviews/merge-09 / item-polymarket` · [Incident report S14](https://status.polymarket.com/cmvvek1i90eme14ruga1z6tuj) · [Vendor account S17](https://www.debugbear.com/docs/october-2026-security-incident) · [Oracle roles S12](https://raw.githubusercontent.com/Polymarket/polymarket-v2-external/741f8bbe88c3f29a1c55d1248a3dd411f622f111/docs/oracle.md)

### CIAN Yield Layer

**Yield Layer vaults across chains, including Ethereum stETH and ezETH v1, rsETH v2 and partner channels.** Leverage links the vaults to lenders and staking issuers. Operators process withdrawal batches manually. Multisignature approval limits single-key risk, but the reviewer found a shared upgrade and ownership path. The cited core audit excluded strategies. The reviewer reports that the stETH vault rejected a valuation call because its price was stale at Ethereum block 26659689. The links show the code. They do not preserve the response at that block. Neither the duration of blocked redemptions nor a blanket emergency halt is established.

Size rank 50 · `e002-defi-reviews/merge-09 / item-cian-protocol` · [Withdrawal policy S11](https://docs.cian.app/security-and-risk/risk-warning.md) · [Implementation S15](https://etherscan.io/address/0xA1Dc0B6A02AB091580DC57bDd5Fe8a9E577E0842#code) · [Core audit S4](https://raw.githubusercontent.com/Ackee-Blockchain/public-audit-reports/master/2025/ackee-blockchain-cian-yield-layer-report.pdf)

### Binance Staked SOL

**Native BNSOL on Solana, unleveraged exchange and personal-wallet holders.** The staking terms allow commingling. Quotas can leave a holder waiting or selling below redemption value. A transferable token offers an alternative sale route, though the reviewer could not match the deployed program to upstream audits or independently reconcile backing. Exchange disruptions alone do not establish a BNSOL pool breach. The merge reports 10 of 13 source rechecks failed.

Size rank 35 · `e002-defi-reviews/merge-06 / item-binance-staked-sol` · [Staking terms S3](https://bin.bnbstatic.com/static/cms/cg08ou2ak0tn7mcplvfg/file/1319d2c86afa2701fe73abdcb1751bcd4d6a6387f6245ab4f9bfeb151b18e5de.pdf) · [BNSOL launch S2](https://www.binance.com/en/support/announcement/detail/de5969a9c20f42088fcf039101370e15)

### Hyperliquid Earn

**HyperCore native Earn on Hyperliquid L1, manual and portfolio-margin accounts.** Both account types draw on the same reserves. At full utilization a supplier may have to wait for repayment or new deposits. Caps, collateral discounts and higher rates discourage exhaustion. Missing deployment and change-control evidence drives the two imputed grades. The review could not establish who absorbs residual losses.

Size rank 12 · `e002-defi-reviews/merge-02 / item-hyperliquid` · [Margin FAQ S4](https://hyperliquid.gitbook.io/hyperliquid-docs/support/faq/portfolio-margin.md) · [Portfolio rules S2](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/portfolio-margin.md) · [Borrowing rules S3](https://hyperliquid.gitbook.io/hyperliquid-docs/support/faq/manual-borrows.md)

### Venus Core Pool

**Core lending on BNB Chain and seven other networks with different controller designs.** A vTHE accounting failure allowed excess borrowing. Venus reports a patch and debt repayment, and announced a withdrawal restart. Execution of that restart and final recovery for separate ZKsync wUSDM claims remain unverified. Price checks and permission limits reduce exposure where configured. Thin cash reserves can still strand suppliers during wind-downs.

Size rank 24 · `e002-defi-reviews/merge-04 / item-venus-finance` · [THE postmortem S2](https://community.venus.io/t/the-market-incident-post-mortem/5712) · [Recovery update S3](https://community.venus.io/t/2026-week-19-vip-may-prime-allocation/5777) · [ZKsync proposal S12](https://community.venus.io/t/proposal-second-phase-of-wusdm-liquidity-restoration-on-venus-zksync/5155)

### Falcon Finance

**Ethereum USDf and staked sUSDf, including related FF code.** The July 2025 loss of parity illustrates how little liquidity can be available for a fast exit. Funding costs and trading counterparties can erode hedged reserves. The issuer lists contract audits and describes overcollateralization. The review could not establish full reserve composition, custody powers or deployed audit coverage. The dependency score partly relies on indirect reporting.

Size rank 13 · `e002-defi-reviews/merge-03 / item-falcon-finance` · [Depeg coverage S3](https://cointelegraph.com/news/falcon-usd-stablecoin-depegs-liquidity-collateral-concerns) · [Audit index S2](https://docs.falcon.finance/resources/audits)

### Huma

**Huma 2.0 permissionless USDC deposits and PST or mPST on Solana, including bridged claims.** Payment firms and trade assets must generate repayments. Lockups and withdrawal caps can bind even before a borrower defaults. Short credits and reported safeguards reduce the intended exposure. A secondary sale needs liquidity. The review could not verify creditor priority, reserves or upgrade delays. A chain holding reserves need not host a retail pool.

Size rank 42 · `e002-defi-reviews/merge-08 / item-huma` · [Financing model S10](https://blog.huma.finance/huma-built-payfi.-now-institutions-build-on-huma?hs_amp=true) · [Redemption rules S3](https://docs.huma.finance/products/huma-2.0/redemption.md) · [Incremental review S8](https://raw.githubusercontent.com/sec3-service/reports/master/reports/sec3_huma_permissionless_incremental_20260512.pdf)

### Ethena USDe

**Ethereum USDe, sUSDe and Mint/Redeem V2, with added bridge risk elsewhere.** A hedge can offset price moves while a borrower defaults or an exchange fails to settle gains. Multiple venues, off-exchange custody and mint limits reduce concentration. Restricted redemption can force a discounted sale. The review found conflicting delay rules, could not read the November attestation and could not verify the production controls or reserve mix.

Size rank 5 · `e001-defi-pilot/ethena` · [Exchange exposure S9](https://docs.ethena.fi/protocol-overview/risks/exchange-failure-risk) · [November update S10](https://gov.ethenafoundation.com/t/ethenas-november-2026-governance-update/893) · [Timelock review S14](https://guardian.security/portfolio/ethena/timelockcontroller-2025-05-26/)

### Compound V3

**Comet V3 base deposits and collateral on Ethereum and other chains, with a Mantle USDe sample.** Overvalued collateral can leave reserves holding assets they cannot sell. Even solvent markets need spare base tokens to pay suppliers. Separate borrow and liquidation thresholds create a buffer. Guardian restrictions can interfere with repayment during liquidation. The review reports a cleared pause flag in one Mantle market. That observation cannot establish successful exits across markets or individual reimbursement after the deUSD disruption.

Size rank 18 · `e002-defi-reviews/merge-03 / item-compound-finance` · [Liquidation design S4](https://docs.compound.xyz/liquidation/) · [Incident record S10](https://www.comp.xyz/t/8071.json) · [Liquidity discussion S16](https://www.comp.xyz/t/8272.json)

### Concrete

**Earn V1 and V2 ct-shares including AssetCX, with an Ethereum weETH sample.** An operator’s reported asset values may exceed what a sale would raise. Stale valuations or a delay in releasing custody assets can leave a capped queue rolling into another period. Approved migration paths and funds set aside for processed claims offer protection. The review could not generalize one vault’s controls or reconcile its underlying positions across the product.

Size rank 21 · `e002-defi-reviews/merge-04 / item-concrete` · [Vault design S4](https://raw.githubusercontent.com/Blueprint-Finance/concrete-docs/e6d88967f044203a4cad6fad29bd19044133b0d6/src/03-Developers/architecture-core-concepts.md) · [Withdrawal rules S5](https://raw.githubusercontent.com/Blueprint-Finance/concrete-docs/e6d88967f044203a4cad6fad29bd19044133b0d6/src/02-Using-Concrete-Vaults/withdraw.md) · [Sample contract S16](https://etherscan.io/address/0xc8ea269d4dba296f7fbba812905c1b2efe5dbe1c)

### Upshift

**EVM single-asset, multi-asset and atomic vaults, plus Solana and Stellar vaults.** Redemptions may have to wait for an operator to recall funds from subaccounts. Listed controls include approved strategies and limits on valuation changes, but the EVM owner has sensitive upgrade or transfer powers without a universal delay. The review could not confirm resolution of reported pauses, remaining shortfalls or liquid buffers by vault.

Size rank 29 · `e002-defi-reviews/merge-05 / item-upshift` · [Risk controls S3](https://docs.upshift.finance/vault-architecture/risk-controls) · [Vault audit S5](https://docs.upshift.finance/audits/hacken-2025-09.pdf)

### USDD

**V2 collateral vaults, peg conversion and migration on TRON, Ethereum and BNB Chain.** Auctions and peg conversion can help maintain parity if collateral is saleable. Capacity across networks, reserve custody and effective emergency control remain uncertain. A code review cannot establish solvency. Seven of nine sources failed rechecks, with no individual failures identified. The links follow the source index by topic. The dependency grade of 3 has partial support despite broader uncertainty in the item’s description. The score largely reflects missing evidence.

Size rank 19 · `e002-defi-reviews/merge-03 / item-usdd` · [V2 audit S3](https://usdd.io/USDD-V2-audit-report.pdf) · [Governance description S8](https://docs.usdd.io/governance/overview) · [Secondary account S9](https://protos.com/usdds-tron-dao-reserve-shuts-down-its-dao/)

### Lista Lending

**Moolah lending and vaults on BNB Smart Chain, Ethereum and Robinhood Chain, plus related credit exposure.** A core pause can block both repayment and exit. Delayed liquidation or concentrated allocations can pass losses to suppliers. Credit write-offs affect current shareholders. Caps limit allocations, and a queue can try other markets for cash. Actual allocations, pause state, remaining credit and upgrade safeguards were unverified.

Size rank 30 · `e002-defi-reviews/merge-05 / item-lista-dao` · [Core code S14](https://raw.githubusercontent.com/lista-dao/moolah/a43f8e62523849802bdf3c2f4795324ad92b142e/src/moolah/Moolah.sol) · [Vault code S15](https://raw.githubusercontent.com/lista-dao/moolah/a43f8e62523849802bdf3c2f4795324ad92b142e/src/moolah-vault/MoolahVault.sol) · [Credit losses S10](https://docs.bsc.lista.org/for-developer/credit-loans/bad-debt-handling.md)

### Bittensor dTAO

**Native TAO and alpha pools on Bittensor, excluding root and external wrappers.** An exit consumes the subnet’s own TAO reserves. A limit on the sale price can leave the order unfilled, while a large unrestricted sale may clear poorly. Owner authorization by coldkey, optional partial execution and encrypted submission help. Depth, effective upgrade control and settlement of legacy liquidity positions remain unknown.

Size rank 48 · `e002-defi-reviews/merge-09 / item-bittensor-dtao` · [Pool mechanics S2](https://www.bittensor.com/llms.mdx/docs/concepts/staking-pools/content.md) · [Staking guide S3](https://www.bittensor.com/llms.mdx/docs/guides/staking/content.md)

### Kelp

**Ethereum rsETH deposits and claims returning from other networks.** A failed cross-chain message check can create claims without backing, as the April incident illustrated. Transfer limits and delayed upgrades reduce exposure where implemented. The Aave proposal reports backing restored in May. It leaves open the status of each exit route, queue and emergency bypass. A repeat rescue cannot be assumed.

Size rank 38 · `e002-defi-reviews/merge-07 / item-kelp-dao` · [Bridge design S7](https://kerneldao.gitbook.io/kernel/getting-started/kelp/security/cross-chain-architecture.md) · [Recovery account S8](https://governance.aave.com/t/direct-to-aip-closing-the-weth-deficit-on-aave-v3-ethereum-core/26798)

### mETH Protocol

**Ethereum mETH v1 staking with an Aave buffer, plus the Mantle bridge, excluding cmETH.** A liquid buffer can avoid validator exits, yet high utilization at Aave can make that buffer hard to draw. Oracle checks and multiple operators help limit mispricing and validator risk. A council upgrade could arrive before holders can exit. The review could not confirm enforced delays, buffer settings or the deployment of an accounting fix.

Size rank 43 · `e002-defi-reviews/merge-08 / item-meth-protocol` · [Custody S5](https://docs.mantle.xyz/meth/concepts/risk-management/custody.md) · [Upgrade policy S7](https://docs.mantle.xyz/meth/concepts/risk-management/upgradability-and-timelock.md) · [Unstaking S9](https://docs.mantle.xyz/meth/concepts/other/meth-unstake-lifecycle.md) · [Accounting review S13](https://raw.githubusercontent.com/mixbytes/audits_public/master/Mantle%20Network/mETH%20x%20Aave%20Integration/README.md)

### Coinbase Wrapped Staked ETH

**Unleveraged cbETH on Ethereum, StakedTokenV1 and the Base bridge.** Underlying redemption depends on Coinbase access. Even a transferable claim can trade below backing or encounter a transfer restriction. The sampled agreement includes conditional slashing protection. Its regional terms cannot be generalized to all holders. Liability coverage, active limits and actual exit depth remain unclear.

Size rank 46 · `e002-defi-reviews/merge-09 / item-coinbase-wrapped-staked-eth` · [Regional terms S2](https://assets.ctfassets.net/o10es7wu5gm1/7Kncp2PKjv3LXCYrkPiDMG/cf87fcef1e0b392e5a486f797b26cb9a/Coinbase_Payments_Ltd__User_Agreement_FINAL_2026-07-09.pdf) · [Token implementation S7](https://sourcify.dev/server/v2/contract/1/0x31724cA0C982A31fbb5C57f4217AB585271fc9a5?fields=all)

### Fluid Lending

**ERC-4626 lending receipts across five EVM networks and distinct Sui reserves.** Collateral failure can leave suppliers short before liquidators act. Shared liquidity spreads exposure across applications. Withdrawal limits can slow a run while delaying individual exits. Fluid reports DAO support in the Resolv incident. The reviewer could not reconcile payments to suppliers, establish comparable controls on Sui or assume future DAO coverage.

Size rank 32 · `e002-defi-reviews/merge-06 / item-fluid` · [Recovery account S2](https://fluid.io/blog/general-fluid-h1-2026-recap) · [Liquidity architecture S6](https://raw.githubusercontent.com/Instadapp/fluid-contracts-public/404d73f91e6806f881f8dabeb30494f93f9e99b7/docs/docs.md)

### Grove Finance

**Sky funds allocated through Grove’s Ethereum hub and routes including Avalanche, Base, Plume and Robinhood Chain.** Sky users have indirect exposure. An unlimited right to request a recall says little about how fast a real-world asset issuer will pay. Recipient restrictions, rate limits and revocable relayer permissions constrain routine transfers. Controller changes, actual route funding, issuer reserves and legal priority remain material unknowns.

Size rank 16 · `e002-defi-reviews/merge-03 / item-grove-finance` · [Allocator design S4](https://docs.grove.finance/grove-allocator) · [Cross-chain change S9](https://raw.githubusercontent.com/grove-labs/grove-spells/main/archive/20260716/20260716.md)

### Binance staked ETH

**Ethereum WBETH WrapTokenV3ETH and UnwrapTokenV1ETH, plus BNB Smart Chain WBETH.** An operator forwards deposits to a Binance-controlled recipient. The on-chain withdrawal path and mint limits constrain parts of the process. They leave custody and oracle replacement powers with the operator and administrators. The cited V1 audit predates this implementation. The review relied on press accounts for compensation after the 2025 trading disruption. A token contract’s own ETH balance cannot establish total backing or a shortfall.

Size rank 4 · `e002-defi-reviews/merge-01 / item-binance-staked-eth` · [Proxy S5](https://eth.blockscout.com/api/v2/addresses/0xa2E3356610840701BDf5611a53974510Ae27E2e1) · [Implementation S6](https://eth.blockscout.com/api/v2/smart-contracts/0x9E021c9607bD3ADB7424D3b25a2D35763ff180BB) · [Earlier audit S3](https://raw.githubusercontent.com/peckshield/publications/master/audit_reports/PeckShield-Audit-Report-wBETH-v1.0.pdf) · [Compensation coverage S12](https://decrypt.co/344026/binance-reimburses-283m-after-market-crash-and-asset-depegging-issues)

### StakeWise V3

**V3 Ethereum and Gnosis vaults, osETH and osGNO, optional MetaVault and Boost.** Slashing can erode collateral. Boost borrowers also face liquidation if financing costs outpace rewards. Vault isolation, excess collateral and oracle quorum checks limit some losses. The review could not establish upgrade settings or redemption queues for each vault. Basic staking avoids the added Boost debt exposure.

Size rank 34 · `e002-defi-reviews/merge-06 / item-stakewise` · [Vault design S3](https://docs.stakewise.io/docs/vaults/technical-architecture) · [Boost S9](https://docs.stakewise.io/docs/vaults/boost)

### Jupiter Lend

**Solana Lend Earn, Borrow, Multiply and v2 Smart Vaults, main and Ethena deployments.** Shared liquidity links Earn suppliers to collateral and liquidation outcomes. Reporting on the October USDC squeeze describes withdrawals later reopening. Ceilings and oracle checks limit risk, but neither the reported restart nor core code reviews establish cash depth or full coverage of the automated market maker in Smart Vaults.

Size rank 20 · `e002-defi-reviews/merge-04 / item-jupiter` · [Withdrawal queue S15](https://solanacompass.com/news/jupiter-lend-withdrawals-queue-in-liquidity-crunch-as-kamino-pauses-solbtc-borrowing-after-binance-hack) · [Reopening report S16](https://solanacompass.com/news/jupiter-lend-usdc-withdrawals-return-as-kamino-resumes-solbtc-borrowing) · [Oracle design S7](https://raw.githubusercontent.com/jup-ag/docs/585d6e91fda0100512156f67f62c5edb5ebc5ecd/lend/oracles.mdx)

### Curve DEX

**Legacy and next-generation DEX pools on Ethereum and other networks, including staked liquidity positions.** A shared compiler defect affected multiple legacy pools in 2023. A pool can also accumulate a failing asset as traders remove the good one. Proportional exits and reported fixes in StableSwapNG help within their scope. Neither that review nor a compensation vote proves coverage of every pool or payment of every claim.

Size rank 22 · `e002-defi-reviews/merge-04 / item-curve-finance` · [Compensation coverage S10](https://www.tradingview.com/news/cointelegraph%3A58627b85d094b%3A0-curve-finance-to-disburse-49m-in-compensation-to-hack-victims/) · [Withdrawals S4](https://docs.curve.finance/user/dex/guides/withdraw.md) · [StableSwapNG audit S9](https://raw.githubusercontent.com/mixbytes/audits_public/master/Curve%20Finance/StableSwapNG/README.md)

### Convex Finance

**Ethereum Curve Booster, staking and lockers, plus sidechains and locked-token wrappers.** Converting CRV to cvxCRV gives up direct conversion back. Sellers need buyers. Separately, a failed reward token can obstruct withdrawal from the staking wrapper. Shutdown rules and multiple signers constrain administrators. Live wrapper fixes, liquidity and the underlying Curve pools all matter to recovery.

Size rank 44 · `e002-defi-reviews/merge-08 / item-convex-finance` · [Conversion mechanics S5](https://docs.convexfinance.com/convexfinance/general-information/why-convex/understanding-cvxcrv.md) · [Wrapper audit S11](https://raw.githubusercontent.com/convex-eth/platform/main/audit/convex-cvxcrv-staking-wrapper.pdf)

### M0

**Ethereum core $M issuance for holders and approved earners, excluding separate wrapper and bridge scores.** A minter can burn tokens to settle debt. An ordinary holder still needs a minter or market to obtain fiat. Delayed minting, attestations, collateral caps and freezes limit issuance risk. The review could not verify reserve assets, legal claims, validator quorum or liquidity for a stressed sale.

Size rank 45 · `e002-defi-reviews/merge-08 / item-m0` · [Participant roles S2](https://docs.m0.org/protocol/roles) · [Mint and burn rules S3](https://docs.m0.org/protocol/minting-burning)

### Tydro

**Ink core lending, from pooled v1 to reported Aave v3.7-based v2, excluding a separate Bitwise rating.** A stalled feed can interrupt multiple markets. Collateral pricing can miss impairment of the backing asset. Isolated pairs and collateral margins reduce spillover, though clusters still share assets. Accounts of the May response differ on dates. The review used the 2026 accounts. Actual migration, feed settings and market cash remain uncertain.

Size rank 28 · `e002-defi-reviews/merge-05 / item-tydro` · [Partner account S12](https://www.credora.network/blog/posts/credora-brings-defi-risk-ratings-to-tydro-v2/) · [Feed provider S13](https://www.redstone.finance/blog/redstone-powering-tydro-from-emergency-deployment-on-ink-to-an-official-data-layer) · [Isolated markets S18](https://docs.tydro.com/ii.-core-concepts/markets/isolated-markets.md)

### Defi Saver Asset Management

**Asset Management via DSProxy or v3.1 Safe support on Ethereum, Base, Optimism and Arbitrum.** Assets remain in user accounts, but delegated actions and automation can change. A delayed price feed or stalled sequencer may defeat protection just when a lending position needs it. Registry delays and split signing roles help if enforced. The audit covered a code change only. Current settings and stressed exits remain unclear. The item cites a missing S6.

Size rank 39 · `e002-defi-reviews/merge-07 / item-defi-saver` · [Admin access S2](https://docs.defisaver.com/protocol/security-and-audits/admin-access-control) · [v3.1 review S3](https://dedaub.com/audits/defi-saver/defi-saver-v3-1-delta-feb-22-2024/)

### Kinetiq kHYPE

**HyperEVM kHYPE over pooled HYPE delegated on HyperCore, with separate Elysium bridge exposure.** If fast liquidity runs out, native redemption can bypass a thin market but takes time. An upgrade could take effect during the wait. Multiple signatures and validator rebalancing reduce single-party risk. The main control assessment dates to September. Signer independence, live exit capacity and deployment of reviewed code remain unverified.

Size rank 31 · `e002-defi-reviews/merge-06 / item-kinetiq` · [Redemption S2](https://kinetiq.xyz/docs/khype.md) · [Risk review S4](https://raw.githubusercontent.com/yearn/risk-score/master/reports/report/kinetiq-khype.md)

### Rocket Pool

**Ethereum rETH through Saturn 1 v1.4 megapools and older minipools, plus bridged holdings.** Operator bonds absorb some validator losses. Correlated penalties can exceed them and depleted liquid ETH can push redemptions into a queue. Withdrawal priority and governance delay rules help. The pool mix and live settings are uncertain. The reviewer relied on summaries for audit findings.

Size rank 26 · `e002-defi-reviews/merge-05 / item-rocket-pool` · [Staking model S2](https://docs.rocketpool.net/liquid-staking/overview.html) · [Saturn 1 changes S3](https://docs.rocketpool.net/upgrades/saturn-1/whats-new.md)

### Liquid Collective

**Ethereum River LsETH v1.2.1 to reported v1.3.0, with distinct Base, Linea and Zircuit risks.** Overlapping signers could change pool logic before an exit completes. Pauses can contain oracle failures at the cost of access. A first-in, first-out queue, buffer management and partial slashing cover reduce some exposure. Live signer independence, buffer size and actual coverage were unverified.

Size rank 40 · `e002-defi-reviews/merge-07 / item-liquid-collective` · [Control assessment S6](https://www.coindaro.com/projects/liquid-collective-lseth/) · [Proxy code S16](https://raw.githubusercontent.com/liquid-collective/liquid-collective-protocol/main/contracts/src/TUPProxy.sol) · [Withdrawal design S8](https://liquidcollective.io/eth-withdrawals-live/)

### Veda

**BoringVault infrastructure across chains, including the design used by ether.fi Liquid and Lombard.** A cryptographic allowlist constrains strategy actions. The reviewer could not verify who can replace that list or how long a change takes. When a vault exhausts its instant buffer, users depend on third parties willing to fill queued requests, potentially at a discount. Each curator’s portfolio requires separate analysis.

Size rank 14 · `e002-defi-reviews/merge-03 / item-veda` · [Security controls S3](https://docs.veda.tech/security-and-risk-controls/smart-contract-security.md) · [Vault components S4](https://docs.veda.tech/architecture-and-flow-of-funds/core-components.md)

### Tornado Cash

**Classic fixed-size notes on Ethereum and other networks, excluding Nova and governance staking.** A lost secret can strand a deposit and a copied note can let someone else collect. Direct withdrawal avoids a mandatory intermediary. The Ethereum Foundation’s December warning about BN254 raises a separate concern about the proof system itself. The review established neither a false redemption nor a current halt. The review could not establish verifier versions and repair powers for every pool.

Size rank 41 · `e002-defi-reviews/merge-08 / item-tornado-cash` · [Foundation warning S18](https://blog.ethereum.org/en/2026/12/06/bn254-security-warning) · [Note handling S10](https://raw.githubusercontent.com/tornadocash/docs/b91f1a469ff7c7094e535fd41c4586d1080869c4/tornado-cash-classic/deposit-withdraw.md) · [Core documentation S13](https://raw.githubusercontent.com/tornadocash/tornado-core/1ef6a263ac6a0e476d063fcb269a9df65a1bd56a/README.md)

### JustLend sTRX

**TRON sTRX staking via STRXProxy and STRXG2, including Energy Rental dependencies.** Native staking and a contract exchange rate limit dependence on outside prices. A 14-day unbonding period limits rapid exits. Later account reads suggested concentrated administration. The cited audit covers STRXG1. The reviewer could confirm neither unilateral upgrade power in G2 nor whether the lending markets’ delay protects sTRX.

Size rank 9 · `e002-defi-reviews/merge-02 / item-justlend` · [Staking terms S2](https://docs.justlend.org/getting_started/concepts/staked_trx/) · [Earlier audit S4](https://justlend.org/docs/justlend_strx_audit_en.pdf) · [Deployment list S5](https://docs.justlend.org/developers/deployed_contracts/)

### Jito Liquid Staking

**Solana JitoSOL staking and redemption, excluding restaking.** A holder can withdraw stake directly and then deactivate it. Waiting for the epoch boundary avoids relying on an immediate market sale at a discount. Validator selection is delegated to StakeNet. The reviewer could not retrieve the audit reports or confirm the deployed program, committee threshold or upgrade delay.

Size rank 33 · `e002-defi-reviews/merge-06 / item-jito` · [Unstaking S4](https://www.jito.network/docs/jitosol/get-started/unstaking-jitosol-flow/unstaking-overview/) · [FAQ S5](https://www.jito.network/docs/jitosol/faqs/general-faqs/) · [Program index S2](https://www.jito.network/docs/jitosol/jitosol-liquid-staking/security/deployed-programs/)

### Re

**Cover Re exposure via senior reUSD and mezzanine reUSDe, mainly Ethereum, with other token deployments.** Junior capital absorbs losses first, followed by reUSDe and then reUSD. This ordering cushions the senior token but cannot eliminate claims risk. Holders have indirect exposure through notes. Access also depends on custody and redemption terms. The review did not verify current cover, administrative settings or the deployed code against the ShareTokenV1_1 audit.

Size rank 49 · `e002-defi-reviews/merge-09 / item-re` · [Risk disclosures S5](https://docs.re.xyz/products/risks.md) · [Loss order S6](https://docs.re.xyz/capital-stack-and-loss-waterfall/loss-waterfall-order.md) · [Redemption terms S4](https://docs.re.xyz/minting-and-redemptions/redemptions.md)

### Maple

**Ethereum Maple V2 and Syrup credit pools, limited assessment elsewhere.** Loan screening can miss borrower distress, as the historical Orthogonal episode illustrates. Fixed maturities can also delay redemptions. Delegate oversight, pool cover where available and contract reviews address different risks. The review could not establish current underwriting or exit capacity. Reported outstanding liabilities cannot establish realized loss percentages.

Size rank 11 · `e002-defi-reviews/merge-01 / item-maple-finance` · [Default coverage S4](https://decrypt.co/116466/maple-finance-cuts-off-orthogonal-trading) · [Security index S3](https://docs.maple.finance/technical-resources/security/security)

### Raydium AMM

**Solana AMM v4, constant-product and concentrated pools, plus Stable where active.** A shared authority can change several programs. A token freeze can trap both sides of a withdrawal. Multisignature controls, documented upgrade delays and direct pool redemption help, though some administrative changes can be immediate. The review lacked a runtime match, a confirmed pool mix and evidence of complete recovery from the earlier v4 incident.

Size rank 27 · `e002-defi-reviews/merge-05 / item-raydium` · [Admin rights S4](https://docs.raydium.io/security/admin-and-multisig.md) · [Token risk S6](https://docs.raydium.io/security/oracle-and-token-risks.md)

### RocketSwap Anubis V2

**Anubis mainnet V2 liquidity positions, excluding V3, automation and Base.** The reviewed pair code pays both assets proportionally without a protocol queue. One frozen token can cause the whole redemption to fail. A reentrancy lock protects execution, while issuer backing and network availability remain uncertain. The cited audit names BSC, leaving the match to Anubis unresolved. Missing dependency and operating evidence drives both 4s.

Size rank 36 · `e002-defi-reviews/merge-07 / item-rocketswap-anubis` · [Factory and pair code S6](https://browser.anubispace.org/api/v2/smart-contracts/0xaf6F4e641C86A25518509BC840051A8652Af598A) · [V2 report S4](https://raw.githubusercontent.com/rocketswap-org/contracts/main/CertiK-REP-Rocket-Swap__final-20260420T074735Z.pdf) · [Network design S8](https://anubis-network.gitbook.io/anubis-network/consensus-mechanism.md)

### Morpho Blue

**Blue variable-rate markets on Ethereum, Base and other EVM chains, directly or inside vaults.** Isolation contains a bad loan within its market. It cannot protect suppliers there from a bad price, failed liquidation or all available funds being lent out. An immutable core limits unilateral changes and makes repair harder. The review could not verify operational response, individual market settings or deployment equivalence.

Size rank 3 · `e002-defi-reviews/merge-01 / item-morpho` · [Market risks S2](https://docs.morpho.org/learn/resources/risks/) · [Core architecture S5](https://docs.morpho.org/learn/concepts/blue/)

### Sky Lending

**Ethereum Sky Lending, including Maker collateral vaults, LitePSM and LockStake.** USDC restrictions could impair a major conversion route. Governance delays and auction limits provide time or bound exposure, though some roles can act faster. The reviewer flagged an unexplained balance in the debt settlement account. Comparing total protocol debt with a narrower TVL measure cannot resolve it. The discrepancy warrants reconciliation before drawing any solvency conclusion.

Size rank 6 · `e002-defi-reviews/merge-02 / item-maker` · [Security mechanisms S2](https://developers.skyeco.com/security/security-measures/security-mechanisms/) · [Governance delay S4](https://developers.skyeco.com/protocol/governance/pause/) · [LitePSM S5](https://developers.skyeco.com/protocol/liquidity/litepsm/)

### Pendle V2

**V2 standardized yield wrappers, principal and yield tokens, trading pools and routers across chains.** An immutable market can still depend on an upgradeable wrapper for its backing. A failure there affects principal, yield and liquidity claims together. Rate limits can contain an outflow while delaying redemption. The review could not establish live administrative delays or read full audit findings. Penpie’s loss involved a separate product.

Size rank 37 · `e002-defi-reviews/merge-07 / item-pendle` · [Wrapper design S9](https://docs.pendle.finance/pendle-v2/ProtocolMechanics/YieldTokenization/SY) · [Exit limits S2](https://docs.pendle.finance/pendle-v2/ProtocolMechanics/RateLimiter)

### EigenCloud

**Ethereum EigenLayer restaking core, documented v1.13.1, including duration vaults.** Queued stake can still be penalized. The documented minimum wait of 14 days exceeds the ordinary 10-day upgrade delay. Locked vaults and validator exits can extend it. Allocation limits bound exposure to each operator set. The newest release tag the reviewer found was v1.13.0. Live delays, emergency powers, v1.13.1 audit coverage and realized slashing losses remain unverified.

Size rank 7 · `e002-defi-reviews/merge-01 / item-eigencloud` · [Withdrawal mechanics S4](https://raw.githubusercontent.com/Layr-Labs/eigenlayer-contracts/main/docs/core/DelegationManager.md) · [Governance design S3](https://docs.eigenfoundation.org/protocol-governance/technical-architecture) · [Allocation rules S5](https://raw.githubusercontent.com/Layr-Labs/eigenlayer-contracts/main/docs/core/AllocationManager.md) · [Release documentation S2](https://raw.githubusercontent.com/Layr-Labs/eigenlayer-contracts/main/README.md)

### PancakeSwap AMM

**V2, V3, StableSwap and Infinity liquidity, mainly BNB Smart Chain, with separate Aptos code.** An Infinity hook adds external code chosen for that pool. A problematic hook can change what a liquidity provider gets back. The V3 factory functions reviewed govern fees and pool settings. That narrower scope cannot be generalized to Infinity. Owner identity, pause rights and audit findings remain uncertain.

Size rank 17 · `e002-defi-reviews/merge-01 / item-pancakeswap` · [Hook design S4](https://docs.pancake.xyz/trade/pancake-infinity/hooks) · [V3 factory S6](https://raw.githubusercontent.com/pancakeswap/pancake-v3-contracts/main/projects/v3-core/contracts/PancakeV3Factory.sol)

### Sanctum Validator LSTs

**Solana single-validator and multi-validator stake pools, source snapshots labeled 1.0.0.** Common code can spread an accounting error across pools. Stale epoch data can delay both forms of redemption. A native stake withdrawal can bypass scarce liquid SOL if pool processing works, at the cost of a cooldown. The review lacked deployed program matches, manager settings and live reserve access checks.

Size rank 25 · `e002-defi-reviews/merge-04 / item-sanctum` · [Withdrawal protections S3](https://sanctum.so/blog/how-lsts-protect-your-sol) · [Processor snapshot S12](https://raw.githubusercontent.com/igneous-labs/sanctum-spl-stake-pool/81f7e922a4cad340da8347a2ef244445d0cc3e26/stake-pool/program/src/processor.rs)

### Kamino Lend

**Solana Lend main market and isolated reserves.** The reviewer cites a third-party claim that liquidation checks can accept a brief price move that borrowing checks would filter out. A pool can avoid bad debt while individual borrowers lose funds to premature liquidation. Reported verification work and a multisignature delay help. Cached evidence leaves the alleged losses, remediation, live reserve settings and low dependency grade unresolved.

Size rank 23 · `e001-defi-pilot/kamino-finance` · kbrandwijk liquidation analysis on dev.to S3 · Kamino security docs via cache S1 · Blockworks filing via cache S5

### Lido Liquid Staking

**Ethereum stETH and wstETH, Staking Router v3 and shared V3 stVault exposure.** The July accounting incident shows how several oracle operators can agree on a wrong result when they share software. Matching reports, sanity checks and bounded emergency stops reduce exposure. Users can still wait on validator exits. The review relied on an audit index and could not verify deployed veto parameters or stVault limits.

Size rank 1 · `e001-defi-pilot/lido` · [July disclosure S10](https://research.lido.fi/t/security-disclosure-25-7-2026-minor-underreporting-of-total-protocol-cl-side-balances-in-accounting-oracle-report/11756) · [Oracle design S8](https://docs.lido.fi/holders/lido-oracle) · [Withdrawal queue S7](https://docs.lido.fi/contracts/withdrawal-queue-erc721)

### ether.fi Stake

**Ethereum eETH and weETH staking after the reported July and August changes, plus bridge exposure for remote holders.** The core receipt avoids a borrower liquidation cycle. Exits still require validator capacity and oracle reports. A delayed upgrade path limits ordinary changes, but operating roles can pause withdrawals quickly. The November pause reportedly ended. Stress results come from the operator, and the latest audit drafts leave deployment and fixes uncertain.

Size rank 8 · `e002-defi-reviews/merge-02 / item-ether-fi` · [Stress report S9](https://etherfi.gitbook.io/etherfi/security/security-and-risks/stress-testing.md) · [Role controls S2](https://etherfi.gitbook.io/etherfi/security/security-and-risks/multisigs-and-controls.md) · [November incident S11](https://etherfi.gitbook.io/etherfi/security/security-and-risks/incident-management/nov-5-incident-eigenlayer-avs-slashing-precautionary-pause.md)

### SparkLend

**SparkLend on Ethereum, with the Gnosis listing unverified.** The Aave V3 base and multiple feed providers offer some protection. Sky governance, custom modules and stablecoin funding add dependencies. The review’s audit references conflict. It gives little evidence about spare cash or incident response for the two grades of 1. Size alone cannot support those grades.

Size rank 10 · `e002-defi-reviews/merge-02 / item-spark` · [Product documentation S2](https://docs.spark.fi/) · [Audit scope S4](https://docs.spark.finance/dev/security/security-and-audits)

### Uniswap V3

**V3 pools, factory and position manager on Ethereum and other EVM chains, excluding V2 and V4.** The low score rests on reported immutable pool logic, earlier reviews and limited admin powers. The item relies on secondary control evidence and an uncertain network list. Malicious approvals can still cost a provider the position. A V4 bounty cannot substantiate V3 coverage. Reported oracle losses at other protocols do not establish losses for V3 liquidity providers. Pool-specific exit risks remain underexplored.

Size rank 15 · `e001-defi-pilot/uniswap` · Trail of Bits V3 listing S2 · The Block and CryptoSlate phishing coverage S5 · Aragon governance summary S6
