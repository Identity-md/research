# D.S.I wallet benchmark, 2026 to date: Ethereum mainnet and Base

**Period:** 2026-01-01T00:00:00Z (inclusive) to 2026-12-18T00:00:00Z (exclusive), 351 days. **Design:** 25 items per chain, 8 sample points per item, 200 points per chain on a fixed time grid. Point j of item n is the first block at or after the period start plus ((n − 1) + 25j) × 351/200 days, which is a step of 151,632 s. In that block the scan starts at transaction index (block number mod transaction count) and wraps until it finds the first sender that passes the exclusions.

This write-up merges the five merge results [M1]–[M5] (listed under Sources with their full SHA-256). It contains no address, transaction hash, ENS name or label of any sampled wallet. Every figure below is either quoted from a merge, with its tag, or computed here from the wallet rows the merges print. A figure computed here is marked as such and its method is given.

## 1. What the goal's dataset contains

The brief supplies these figures for the goal's `items` dataset. They are stated exactly as given:

- rows: **1190**
- total of `txs_sent`: **2286289447**
- total of `fees_eth`: **22.900461249698628095**
- total of `token_trades`: **23586**

I did not compute these totals. The `items` dataset itself was not one of this write-up's inputs: the inputs were the five merge texts. The row count fits the merges: 200 point rows per chain (400), plus 68 + 71 + 173 + 253 + 225 = 790 recorded skip rows ([M1] §Exclusions, [M2] input table, [M3] §2, [M4] §1, [M5] §8). The `txs_sent` total adds the over-5,000 counts on skip rows (single skipped senders reach 4,069,401 [M2] and 16,833,508 [M5] §4) to the wallet rows. Skip rows are capped at five per point and some repeat one sender (§5), so this total is an artefact of the recording. It is **not** a measure of wallet activity, and no figure below uses it.

**Why the per-chain distributions in §4 are bounds, not single values.** Two merges print only summaries, not rows: [M1] (Ethereum items 1–10, 80 wallets) and [M4] (Base items 6–15, 66 typed wallets). The other merges print every wallet row. The dataset holds the missing rows, but I could not read it, and the merges are the only material this step was given. So §4 pools every printed row with **everything the two summaries constrain**: the quantiles they state, their ranking convention, their means and maxima where given, and the natural limits of each signal. The result is one distribution per chain and weighting. Each percentile is the narrowest range consistent with all of that. Where a range has width zero, the figure is exact for the pooled sample. A requester with the dataset can collapse each range to a point by recomputing from rows; nothing here would change except the width of the ranges.

## 2. Coverage

| chain | points | wallets measured | points without a wallet | rows left out here | rows in §4 |
|---|---|---|---|---|---|
| Ethereum | 200 | 176: items 1–10 (80) [M1], 11–12 and 15–20 (64) [M2], 21–22 and 24–25 (32) [M3] | 24: eth-13 and eth-14 (16; eth-13's worker did not finish selection, eth-14's failed before any read [M2]), eth-23 (8, all signals null [M3]) | 1 (below) | 175: 95 printed rows + 80 summarised [M1] |
| Base | 200 | 170: items 1–5 (40) [M3], 6–15 (66, of which 3 have only wallet_type and txs_sent) [M4], 16–22 and 25 (64) [M5] | 30: base-12 (8, not run), base-06 (5, scan stopped at the skip cap, against the rule), base-14 j=7 (1, block exhausted: all 10 senders excluded, legitimately empty) [M4]; base-23 and base-24 (16, nothing measured) [M5] | 8 (base-02, below) | 162: 96 printed rows + 66 summarised [M4] |

**Rows left out of every figure here:**

- **base-02 (8 rows).** Its txs_sent and timing signals run to block 55381327 [M3] §3. I read that block on the public Base RPC (https://mainnet.base.org, `eth_getBlockByNumber`, 2026-12-19). Its timestamp is 1794266641, which is 2026-11-09T23:24:01Z. Block 71808122 has timestamp 1797552000, which is 2026-12-18T00:00:00Z. So base-02's window ends 38.0 days early: it covers about 313 of the 351 days, and its end balances are dated 9 November. Its rows cannot be weighted per wallet without txs_sent, so they are dropped entirely, not just for some signals. Earlier versions of this write-up kept them.
- **One Ethereum row from [M2].** On a later Etherscan recheck, one kept wallet showed an exchange-related classification [M2] §Explorer cross-check. Under the exclusion rule it should have been skipped and the scan continued, but the replacement sender was never measured. So the row is dropped and its point counts as unmeasured. Which point it is is not repeated here. [M2] reports that leaving it out changes only one of its own medians (as-sampled weekend share, 0.2637 → 0.2760).
- **Kept but flagged.** [M4]'s summary includes three base-06 candidates that have only txs_sent; base-06 itself says not to treat them as eligible [M4] §2. They cannot be removed from a summary. They appear only in the Base txs_sent row of §4 (3 of 162).

**Source re-check flags.** The machine that re-read the items' cited URLs flagged some as not holding. The counts are failed URLs per item, from the merges: eth-01 (1), eth-02 (11), eth-10 (1) [M1]; eth-11 (6), eth-13 (1), eth-16 (6), eth-18 (4) [M2]; eth-21 (9), eth-22 (1), eth-24 (8), eth-25 (8) [M3]; base-09 (20) [M4]; base-16 (1) [M5]. eth-13 appears both here and as "not run". Both are true: its worker cited one URL before it stopped, but it produced no measurement [M2] input table. No merge was told which URL failed. Of the 95 Ethereum rows printed here, 56 come from flagged items (11, 16, 18, 21, 22, 24, 25), and 24 of the 80 summarised in [M1] do (items 1, 2, 10). The values most exposed are those that rest on web pages: labels, protocol classifications and prices. Values read from RPC (nonces, code, balances) are not affected. §9 gives the Ethereum medians with the flagged items removed; [M4] §4 gives the Base medians without base-09.

## 3. Signal definitions

The brief's signal definitions reached every merge cut off inside the txs_sent definition ([M2] §Signal checks, [M3] §1, [M4] intro). So the definitions below are the ones the items applied, as the merges report them. **Where items differed, or the definition was never stated, the row says so, and the §4 figure for that signal is provisional to that extent.**

| signal | definition as applied | differences between items / what is unknown |
|---|---|---|
| txs_sent | Nonce at the first block at or after 2026-12-18T00:00:00Z minus nonce at the first block of 2026: Ethereum 24136053 → 26653509, Base 40218127 → 71808122 ([M4] intro quotes the brief; [M3] §5; [M5] §2) | Counts EIP-7702 authorization nonce bumps, which are not sends ([M3] §3.5, [M4] §3). base-18 and base-24 used the block before each boundary [M5] §3. The brief's convention drops sends in the period's first block and adds sends in the first block after it. One [M1] row therefore has txs_sent 0 although it sent in the period (see §8). [M2] found that for all 64 of its rows, the block-before convention gives the same value. |
| wallet_type | eoa (no code) or eip7702 (code is a 0xef0100 delegation) | Read at the sample block in most items, but at the closing boundary in base-13 [M4] §3. One [M2] row changed between the two [M2] §Signal checks. |
| first_tx_year | UTC year of the wallet's first nonce increment on that chain | [M2] confirmed this by nonce reads for its 64 rows. It does not see incoming-only history. |
| active_days | Distinct UTC days with at least one sent transaction | Bounded by 351 and by sends in every merge's range checks. |
| distinct_contracts | Distinct contracts the wallet called directly | base-11 counts direct recipients with code only. Code was checked at different blocks in different items ([M4] §3, [M5] §9). |
| fees_eth | Fees paid on the wallet's sent transactions, in ETH | On Base, base-19 adds the operator fee and base-22 adds it when present [M5] §9. 7702 items computed fees over actual sends [M4] §3. |
| token_trades | Swaps with a two-sided wallet flow | Router calls with a one-sided leg count 0 in some items and are counted in others ([M4] §3, [M5] §3), so this is a lower bound for router-heavy wallets. base-15 misses token→ETH sells [M4] §3. |
| nft_in, nft_out | ERC-721 and ERC-1155 units received and sent | Ethereum items count units in both directions for any sender, including unsolicited transfers and mints [M3] §3.8. On Base only base-09 (a flagged source), 13, 14, 15 and 21 measured them [M4] §3, [M5] §1. **Not comparable across chains.** ERC-1155 units are quantities, not items: one [M1] row has 2.65 × 10²⁰ units out [M1]. |
| bridged, defi | Flags set if any transaction matched a protocol list or heuristic | The lists differ by item. A false flag means "nothing matched", so both are lower bounds ([M2] §Signal checks, [M5] §7). |
| weekend_share | Share of sends on Saturday or Sunday, UTC | Shares rounded to 3–9 decimals depending on the item. |
| night_utc_share | Share of sends in "night" UTC hours | **The hour window is not stated in any merge** ([M2] §Signal checks says it is absent from the brief it received). Items may have used different windows. |
| trades_after_drop_share | Share of token trades made after an ETH price drop | For Base items 6–15: a daily close at or below 90% of the prior seven-close maximum opens a 72-hour window; 48 drop days in the period [M4] §3. **The trigger is not stated for the other items.** Defined only for wallets with trades. |
| major_start_usd, major_end_usd | USD value of ETH, WETH, USDC, USDT and DAI held at the block before each boundary (Ethereum 24136052 / 26653508, Base 40218126 / 71808121), priced with DefiLlama | Price time differs slightly by item [M4] §3. base-22 omits bridged USDbC [M5] §9. Other assets and positions are not counted ([M1] §Bias). |
| change_usd | major_end_usd − major_start_usd (computed here) | Inherits both. |

## 4. Distribution of every signal per chain

### 4.1 How to read the tables

- **As sampled:** each wallet row has weight 1. This is the population the rule draws: wallets weighted by how often they send.
- **Per wallet:** each row has weight 1/txs_sent. This approximates equal weight per wallet ([M4] §6, [M5] §7).
- **Quantiles:** each is the smallest value whose cumulative weight reaches p10, p25, p50, p75 or p90. This is the convention of all five merges.
- **Cell format: `bound [interval]`.**
  - The **bound** (for example `43–50`) is the range the pooled percentile must lie in. It uses the 95 or 96 printed rows exactly. For the summary-only slice it uses only what the summary fixes:
    - [M1]: n, nearest-rank Q1/median/Q3, the maximum and the mean as sampled; the median and mean per wallet. Mean constraints are applied as Markov-type limits.
    - [M4]: n and p10–p90 as sampled; p25–p75 per wallet.
    - The natural limits of each signal: txs_sent 1–5,000, with one known zero in [M1] and a maximum of 4,597 in [M4] §3; active_days 1–351; shares 0–1.
  - For the per-wallet weighting, the slice's total weight is itself bounded, and the bound covers that whole range:
    - [M1]: 79 / 5.614 = 14.07 over its 79 rows with positive txs_sent. Signals with fewer rows get a lower bound of 14.07 minus one for each row missing.
    - [M4]: 2.618–2.635, from the weight shares it gives in §6. Each signal is bounded by the rows it contains.
  - `open` means the summaries allow an unbounded value.
  - The **interval** is a 90% interval. In each of 400 replicates the printed rows were resampled **by item** (eight points per item, so clusters), and the bound was recomputed. The interval runs from the 5th percentile of the lower bounds to the 95th percentile of the upper bounds. It does not resample [M1] or [M4], whose rows are not available, so it understates their sampling noise.
- **rows with a value:** printed rows plus the summary slice's n, for that signal.
- **share of zeros:** the same bound logic.
- **Per-signal caveats from §3:** night_utc_share and trades_after_drop_share pool items whose window or trigger may differ. NFT counts are not comparable across chains. bridged, defi and token_trades are lower bounds.

### 4.2 Ethereum

#### Ethereum, as sampled (each wallet row weight 1)

| signal | rows with a value (row-level + summary slice) | share of zeros | p10 | p25 | p50 | p75 | p90 |
|---|---|---|---|---|---|---|---|
| txs_sent | 95 + 80 = 175 | 1% | 1–3 [1–5] | 5–6 [3–10] | 43–50 [29–72] | 426–434 [296–512] | 739–3292 [447–4157] |
| active_days | 95 + 69 = 164 | 0% | 1–2 [1–2] | 3 [2–6] | 12–13 [9–18] | 47 [38–55] | 75–266 [50–294] |
| distinct_contracts | 95 + 69 = 164 | 7–18% | 0–1 [0–1] | 1 [1] | 2 [1–4] | 5–10 [5–17] | 18–70 [11–78] |
| fees_eth | 95 + 69 = 164 | 0–10% | 0–4.2e-05 [0–0.000175] | 0.000175–0.000238 [4.2e-05–0.000396] | 0.00154–0.00257 [0.00103–0.00572] | 0.0104–0.0201 [0.0104–0.0406] | 0.0495–0.521 [0.0234–0.602] |
| token_trades | 94 + 63 = 157 | 59–68% | 0 [0] | 0 [0] | 0 [0] | 2–3 [1–7] | 11–86.1 [7–98.9] |
| nft_in | 95 + 64 = 159 | 80–89% | 0 [0] | 0 [0] | 0 [0] | 0 [0] | 1–27.9 [0–43.9] |
| nft_out | 95 + 64 = 159 | 85–94% | 0 [0] | 0 [0] | 0 [0] | 0 [0] | 0–1.7e+19 [0–1.7e+19] |
| weekend_share | 95 + 69 = 164 | 9–20% | 0–0.0102 [0–0.0308] | 0.0308–0.118 [0.0308–0.16] | 0.243 [0.229–0.283] | 0.366 [0.333–0.423] | 0.455–1 [0.366–1] |
| night_utc_share | 95 + 69 = 164 | 27–37% | 0 [0] | 0 [0–0.0238] | 0.14–0.201 [0.114–0.251] | 0.327–0.362 [0.289–0.448] | 0.5–1 [0.375–1] |
| trades_after_drop_share | 34 + 24 = 58 | 47–55% | 0 [0] | 0 [0] | 0–0.0833 [0–0.143] | 0.186–0.429 [0.167–0.5] | 0.688–1 [0.429–1] |
| major_start_usd | 95 + 72 = 167 | 44–54% | 0 [0] | 0 [0] | 0–0.00477 [0–0.00477] | 7.99–12.6 [1.13–42] | 221–6217 [30.1–6664] |
| major_end_usd | 95 + 72 = 167 | 8–18% | 0–0.000662 [0–0.00322] | 0.00276–0.00322 [0.000662–0.0153] | 0.0681–0.716 [0.0681–1.44] | 16.2–16.7 [5.06–35.6] | 70.1–15174 [19.5–22035] |
| first_tx_year | 95 + 68 = 163 | n/a | 2023 [2022–2024] | 2025 [2025] | 2026 [2025–2026] | 2026 [2026] | 2026 [2026] |


#### Ethereum, reweighted per wallet (weight 1/txs_sent)

| signal | rows with a value (row-level + summary slice) | share of zeros | p10 | p25 | p50 | p75 | p90 |
|---|---|---|---|---|---|---|---|
| txs_sent | 95 + 80 = 175 | 0% | 1 [1] | 1 [1] | 1–2 [1–3] | 2–12.9 [1–16.3] | 4–32 [3–40.6] |
| active_days | 95 + 69 = 164 | 0% | 1 [1] | 1 [1] | 1 [1–2] | 1–6.31 [1–8] | 2–14.5 [2–18] |
| distinct_contracts | 95 + 69 = 164 | 12–37% | 0 [0–1] | 0–1 [0–1] | 1 [1] | 1–3 [1–3.28] | 1–6.43 [1–7.84] |
| fees_eth | 95 + 69 = 164 | 0–25% | 0–4.18e-06 [0–2.11e-05] | 1.85e-06–2.11e-05 [0–2.11e-05] | 2.11e-05–2.3e-05 [1.02e-05–0.000185] | 2.3e-05–0.00158 [2.11e-05–0.00203] | 0.000186–0.00426 [6.57e-05–0.00498] |
| token_trades | 94 + 63 = 157 | 70–94% | 0 [0] | 0 [0] | 0 [0] | 0–1.2 [0–1.64] | 0–3.09 [0–4] |
| nft_in | 95 + 64 = 159 | 74–99% | 0 [0] | 0 [0] | 0 [0] | 0–1 [0–1] | 0–1 [0–1] |
| nft_out | 95 + 64 = 159 | 75–100% | 0 [0] | 0 [0] | 0 [0] | 0–77 [0–4.2e+16] | 0–8.6e+16 [0–1e+17] |
| weekend_share | 95 + 69 = 164 | 42–64% | 0 [0] | 0 [0] | 0–0.333 [0–0.5] | 0.333–1 [0.0485–1] | 1 [0.5–1] |
| night_utc_share | 95 + 69 = 164 | 54–73% | 0 [0] | 0 [0] | 0 [0–0.25] | 0.0419–0.572 [0–1] | 1 [0.364–1] |
| trades_after_drop_share | 34 + 24 = 58 | 52–77% | 0 [0] | 0 [0] | 0 [0–0.0909] | 0–0.845 [0–0.896] | 0.151–1 [0.142–1] |
| major_start_usd | 95 + 72 = 167 | 58–82% | 0 [0] | 0 [0] | 0 [0–0.45] | 0–424 [0–527] | 5.06–1119 [0.0063–1477] |
| major_end_usd | 95 + 72 = 167 | 12–37% | 0 [0–0.00322] | 0–0.00322 [0–0.00322] | 0.00322–0.0237 [0.00276–1.44] | 0.0237–733 [0.00322–894] | 2.85–1788 [0.571–2136] |
| first_tx_year | 95 + 68 = 163 | n/a | 2022 [2018–2025] | 2025 [2021–2026] | 2026 [2026] | 2026 [2026] | 2026 [2026] |


The Ethereum nft_out p90 upper bound (1.7 × 10¹⁹) comes from [M1]'s mean, which one ERC-1155 unit count dominates [M1]. It does not describe a typical wallet.

### 4.3 Base

#### Base, as sampled (each wallet row weight 1)

| signal | rows with a value (row-level + summary slice) | share of zeros | p10 | p25 | p50 | p75 | p90 |
|---|---|---|---|---|---|---|---|
| txs_sent | 96 + 66 = 162 | 0% | 5–10 [3–14] | 32–66 [14–90] | 250–321 [230–498] | 1086–1265 [1032–1529] | 2041–2173 [1669–2268] |
| active_days | 80 + 55 = 135 | 0% | 2 [1–3] | 7–14 [5–17] | 33–40 [24–41] | 94–108 [94–131] | 143–205 [131–330] |
| distinct_contracts | 79 + 50 = 129 | 2–5% | 1 [1] | 2–3 [2–3] | 10–12 [5–16] | 35–62 [27–101] | 105–180 [101–203] |
| fees_eth | 76 + 50 = 126 | 0–3% | 3.26e-06–3.8e-06 [1.01e-06–5.43e-06] | 3.11e-05–5.38e-05 [1.07e-05–9.39e-05] | 0.000298–0.00051 [0.000298–0.000664] | 0.00154–0.00277 [0.00148–0.00357] | 0.00624–0.00724 [0.00499–0.0399] |
| token_trades | 80 + 50 = 130 | 47–56% | 0 [0] | 0 [0] | 0–3 [0–16] | 49–115 [46–243] | 381–773 [249–1176] |
| nft_in | 8 + 31 = 39 | 56–74% | 0 [0] | 0 [0] | 0 [0] | 1 [1] | 4 [3–4] |
| nft_out | 8 + 31 = 39 | 92–100% | 0 [0] | 0 [0] | 0 [0] | 0 [0] | 0 [0] |
| weekend_share | 80 + 55 = 135 | 13–18% | 0 [0–0.002] | 0.147–0.174 [0.121–0.218] | 0.225–0.265 [0.225–0.27] | 0.289–0.305 [0.286–0.319] | 0.333–0.424 [0.333–0.667] |
| night_utc_share | 80 + 55 = 135 | 14–19% | 0 [0] | 0.0976–0.111 [0.0201–0.135] | 0.201–0.222 [0.2–0.246] | 0.316–0.361 [0.269–0.443] | 0.486–0.5 [0.479–0.667] |
| trades_after_drop_share | 44 + 25 = 69 | 23–30% | 0 [0] | 0–0.016 [0–0.0614] | 0.088–0.163 [0.0625–0.201] | 0.231–0.288 [0.202–0.345] | 0.434–0.496 [0.331–0.5] |
| major_start_usd | 88 + 63 = 151 | 55–65% | 0 [0] | 0 [0] | 0 [0] | 5.27 [0.85–11.1] | 87.7–111 [22.1–143] |
| major_end_usd | 88 + 63 = 151 | 7–11% | 0–7.2e-05 [0–8.88e-05] | 0.000294–0.000305 [7.2e-05–0.00122] | 0.06–0.104 [0.01–0.131] | 2.65–6.86 [0.706–8.03] | 24.1–41.9 [14.7–84.5] |
| first_tx_year | 88 + 63 = 151 | n/a | 2024 [2023–2024] | 2025 [2024–2025] | 2026 [2026] | 2026 [2026] | 2026 [2026] |


#### Base, reweighted per wallet (weight 1/txs_sent)

| signal | rows with a value (row-level + summary slice) | share of zeros | p10 | p25 | p50 | p75 | p90 |
|---|---|---|---|---|---|---|---|
| txs_sent | 96 + 66 = 162 | 0% | 1 [1] | 1 [1] | 1 [1–4] | 4–5 [3–6] | 7–29 [5–92] |
| active_days | 80 + 55 = 135 | 0% | 1 [1] | 1 [1] | 1 [1–3] | 3–4 [1–4] | 4–10 [4–351] |
| distinct_contracts | 79 + 50 = 129 | 26–34% | 0 [0–1] | 0 [0–1] | 1 [0–1] | 2–3 [1–3] | 3–6 [2–38] |
| fees_eth | 76 + 50 = 126 | 0–7% | 1.05e-07 [1.05e-07–6.55e-07] | 1.27e-07–3.89e-07 [1.05e-07–8.88e-07] | 6.77e-07–8.88e-07 [1.27e-07–2.32e-06] | 2.32e-06–3.05e-06 [1.01e-06–7.38e-06] | 7.38e-06–9.39e-05 [3.05e-06–2.08] |
| token_trades | 80 + 50 = 130 | 78–86% | 0 [0] | 0 [0] | 0 [0] | 0 [0–1] | 1–3 [0–100] |
| nft_in | 8 + 31 = 39 | 74–92% | 0 [0] | 0 [0] | 0 [0] | 0–4 [0–4] | 0–open [0–open] |
| nft_out | 8 + 31 = 39 | 74–92% | 0 [0] | 0 [0] | 0 [0] | 0–1 [0–1] | 0–open [0–open] |
| weekend_share | 80 + 55 = 135 | 52–60% | 0 [0] | 0 [0] | 0 [0–1] | 1 [0–1] | 1 [0.667–1] |
| night_utc_share | 80 + 55 = 135 | 47–54% | 0 [0] | 0 [0] | 0–0.2 [0–1] | 0.5–1 [0.2–1] | 1 [0.4–1] |
| trades_after_drop_share | 44 + 25 = 69 | 72–94% | 0 [0] | 0 [0] | 0 [0–0.125] | 0–0.088 [0–0.5] | 0–1 [0–1] |
| major_start_usd | 88 + 63 = 151 | 59–66% | 0 [0] | 0 [0] | 0 [0–0.01] | 0.00167–0.01 [0–0.85] | 0.85–0.98 [0.00167–7.79] |
| major_end_usd | 88 + 63 = 151 | 26–32% | 0 [0–2e-06] | 0 [0–0.01] | 0.000385–0.01 [0–0.07] | 0.06–0.106 [0.01–0.214] | 0.214 [0.032–2.65] |
| first_tx_year | 88 + 63 = 151 | n/a | 2024 [2024] | 2024 [2024–2026] | 2026 [2024–2026] | 2026 [2026] | 2026 [2026] |

### 4.4 Categorical signals, pooled per chain

These are exact as sampled, because every merge gives category counts. Per wallet, the ranges come from the bounded slice weights above. Intervals are 90%. As sampled, the Wilson interval is given, which is wider than the item bootstrap here. Per wallet, the interval is an item bootstrap of the printed rows.

| chain | category | as sampled: true / rows = share [90% Wilson] | per wallet: share [90% interval] |
|---|---|---|---|
| Ethereum | wallet_type = eip7702 | 18 / 175 = 10.3% [7–15%] | 3.7% [1.3–6.4%] |
| Ethereum | first_tx_year = 2026 | 88 / 163 = 54.0% [48–60%] | 69.2–72.0% [55.4–85.0%] |
| Ethereum | bridged = true | 39 / 148 = 26.4% [21–33%] | 3.5–6.9% [1.0–9.6%] |
| Ethereum | defi = true | 13 / 150 = 8.7% [6–13%] | 1.6–2.4% [0.1–6.0%] |
| Base | wallet_type = eip7702 | 25 / 162 = 15.4% [11–21%] | 5.2% [1.3–9.8%] |
| Base | first_tx_year = 2026 | 84 / 151 = 55.6% [49–62%] | 52.9–55.6% [36.5–75.0%] |
| Base | bridged = true | 29 / 121 = 24.0% [18–31%] | 1.9–2.0% [1.0–3.6%] |
| Base | defi = true | 35 / 119 = 29.4% [23–37%] | 5.8–6.1% [3.9–8.8%] |

Inputs:

- Slice counts:
  - [M1]: eip7702 6/80, first year 2026 31/68, bridged 16/63, defi 6/63. Per-wallet shares 1.95%, 65.35%, 10.32% and 0.83%.
  - [M4]: eip7702 9.1% of 66 (6), first year 2026 55.6% of 63 (35), bridged 26.1% of 46 (12), defi 21.7% of 46 (10). Per-wallet shares 2.8%, 96.6%, 3.7% and 10.2%.
- Printed rows: counted here.
- [M1]'s full first-year breakdown is in [M1] §Distributions.

### 4.5 Splits by first_tx_year and wallet_type

Splits need row-level values, so they use only the printed rows: 95 Ethereum, 96 Base. [M1] and [M4] give only category shares.

- **Cell format:** as-sampled median [90% item-bootstrap interval] / per-wallet median.
- Groups drawn from fewer than three items get no interval.
- The groups are small, from 12 to 83 rows. With per-wallet medians resting on a few light wallets, a difference between groups smaller than its intervals is not a finding.

| chain | group | rows | txs_sent | active_days | fees_eth | token_trades | major_end_usd |
|---|---|---|---|---|---|---|---|
| Ethereum | first_tx_year = 2025 | 25 | 269 [69, 512] / 2 | 40 [23, 53] / 1 | 0.0141 [0.0022, 0.0276] / 1.88e-05 | 0 [0, 0] / 0 | 0.814 [0.0523, 5.06] / 0.18 |
| Ethereum | first_tx_year = 2026 | 57 | 22 [10, 49] / 2 | 8 [5, 11] / 1 | 0.00089 [0.000396, 0.00257] / 1.98e-05 | 0 [0, 0] / 0 | 0.0517 [0.0104, 0.571] / 0.0153 |
| Ethereum | first_tx_year = before 2025 | 13 | 45 [6, 215] / 1 | 10 [2, 38] / 1 | 0.0047 [0.000583, 0.0364] / 0.000186 | 2 [1, 14] / 0 | 16.2 [0.0694, 206] / 11.3 |
| Ethereum | wallet_type = eip7702 | 12 | 236 [79, 271] / 3 | 22 [10, 50] / 2 | 0.0047 [0.00103, 0.0872] / 0.000185 | 4 [0, 16] / 2 | 0.431 [0.0313, 12.3] / 0.431 |
| Ethereum | wallet_type = eoa | 83 | 41 [14, 72] / 2 | 11 [7, 17] / 1 | 0.0022 [0.000848, 0.00572] / 2.3e-05 | 0 [0, 0] / 0 | 0.716 [0.0671, 0.923] / 0.0237 |
| Base | first_tx_year = 2025 | 18 | 459 [321, 1363] / 1 | 89 [41, 123] / 1 | 0.000375 [0.00029, 0.00338] / 6.55e-07 | 0 [0, 15] / 0 | 0.07 [0.00122, 2.63] / 0.106 |
| Base | first_tx_year = 2026 | 49 | 180 [74, 517] / 4 | 20 [14, 27] / 2 | 0.00051 [0.000148, 0.000739] / 1.01e-06 | 0 [0, 3] / 0 | 0.032 [0.000599, 0.131] / 0.032 |
| Base | first_tx_year = before 2025 | 21 | 230 [55, 1204] / 1 | 54 [23, 129] / 1 | 0.000823 [0.000203, 0.00277] / 1.27e-07 | 43 [10, 224] / 0 | 0.316 [0.000904, 20.2] / 0 |
| Base | wallet_type = eip7702 | 19 | 443 [157, 876] / 3 | 126 [24, 279] / 15 | 0.00154 [0.000375, 0.00258] / 0.000375 | 83 [16, 89] / 10 | 0.07 [0, 3.63] / 0 |
| Base | wallet_type = eoa | 77 | 280 [126, 459] / 1 | 27 [20, 35] / 1 | 0.00051 [0.000271, 0.000664] / 6.55e-07 | 0 [0, 10] / 0 | 0.0506 [0.01, 0.131] / 0.000202 |

Readings:

- On both chains, 2026-first wallets sent less than older wallets and were active on fewer days. Ethereum: median 22 against 269 sends for 2025-first wallets. The intervals do not overlap on Ethereum.
- On both chains, EIP-7702 wallets had higher activity and trade medians than EOAs. These rest on 12 Ethereum and 19 Base rows.

### 4.6 Change from major_start_usd to major_end_usd

change_usd = major_end_usd − major_start_usd, per wallet row. Only printed rows are used, because [M1] and [M4] give no joint start/end values: 95 Ethereum and 88 Base rows.

- **Share columns:** the share of weight with the change above zero / exactly zero / below zero.
- **Quantile cells:** value [90% item-bootstrap interval], in USD.

| chain | weighting | rows | up / zero / down | p10 | p25 | p50 | p75 | p90 |
|---|---|---|---|---|---|---|---|---|
| Ethereum | as sampled | 95 | 58% / 12% / 31% | -115 [-698, -30.1] | -1.18 [-8.79, 0] | 0.00273 [0, 0.0237] | 3.71 [0.875, 12.3] | 55.5 [22.8, 446] |
| Ethereum | per wallet | 95 | 46% / 20% / 33% | -2.21 [-26.1, -0.726] | -0.726 [-2.21, 0] | 0 [-0.726, 0.00469] | 0.0237 [0.00276, 0.923] | 1.44 [0.0517, 17] |
| Base | as sampled | 88 | 53% / 9% / 38% | -44 [-110, -33] | -2.73 [-10.8, -0.11] | 4.37e-05 [0, 0.00197] | 0.131 [0.00536, 0.217] | 2.65 [0.72, 8.03] |
| Base | per wallet | 88 | 35% / 21% / 43% | -0.744 [-7.79, -0.00167] | -0.01 [-0.744, 0] | 0 [-0.01, 0.0506] | 0.032 [0, 0.214] | 0.214 [0.000571, 0.214] |

The median wallet's basket barely moved. Its USD value is cents or less at both ends (§4.2, §4.3). The tails are wide in both directions. DefiLlama's ETH price fell from about 2,967 to 1,436 USD over the period [M4] §7, so an unchanged ETH balance shows as a loss.

## 5. Exclusions: skipped senders and why

**Recorded skip rows** (the dataset's 790), by chain and reason:

| chain | over 5,000 sent in period | exchange label | bridge-operator label | system transaction | contract code | MEV / market maker | recorded total |
|---|---|---|---|---|---|---|---|
| Ethereum | 182 (66 [M1] + 69 [M2] + 47 [M3]) | 13 (2 + 2 + 9) | 0 | 0 | 0 | 0 | 195 |
| Base | 587 (113 [M3] + 251 [M4] + 223 [M5]) | 0 | 2 (base-01 [M3]) | 6 (2 + 2 + 2) | 0 | 0 | 595 |

**The rows are not the whole count.** Items record at most five skips per point. The merges report more passed-over senders in the item notes:

- **Ethereum:** [M2] reports 18 senders beyond the cap and 4 within-point repeats. Its 71 rows reconcile to 85 sender encounters, or 81 distinct senders [M2] §Selection. [M1] reports one repeated sender (S08). [M1] and [M3] give no beyond-cap counts for Ethereum.
- **Base:**
  - base-01: 18 more [M3]
  - base-03: 118 passed positions against 32 rows [M3]
  - base-05: 31 skipped senders against 18 rows [M3]
  - items 6–15: about 670 more, base-06 not counted [M4] §1
  - items 16–25: 16 + 69 + 9 + 11 + 78 + about 209 + 27 = 419 more, with base-16 and base-24 giving no count [M5] §8
- **Reported Base total:** at least about 595 + 18 + 86 + 13 + 670 + 419 ≈ **1,800** passed positions or senders. Some items count positions, so one sender can appear more than once ([M4] §2, [M5] §3).
- **Recorded share:** only about a third of the excluded Base senders exist as rows. Ethereum is close to complete for [M2]; it is unknown for [M1] and [M3].
- **Not a row:** one further Base exclusion for an **exchange label** exists only in base-19's notes [M5] §8.
- **Not a recording gap:** base-06 stopped scanning at the cap, which is a breach of the sampling rule. Its 5 points are unmeasured (§2).

**What the exclusions say about the chains.** Most points pass several senders with more than 5,000 sends before reaching a wallet: on Base, many have 10⁴–10⁷ period sends [M5] §8. "Of 73 senders met, 64 were excluded by the 5,000 limit" (base-11, [M4] §5). Ordinary wallets are a minority of transaction positions, especially on Base.

**Label screen coverage.**

- **Ethereum:** labels were screened on Blockscout v2 and, where it answered, on Etherscan. Etherscan returned 403 in several items ([M2] §Explorer cross-check, [M3] §3.7). This produced the 13 label skips, about 7% against 176 selected wallets.
- **Base:** most items could not read labels. base.blockscout.com/api/v2 served a Cloudflare challenge, and BaseScan wanted a paid key ([M3] §3.6, [M4] §5, [M5] §3).
- **A keyless source was available on Base.** It is the Blockscout metadata service, the source goal 1's report cites for its Blockscout tags (its link references [bma]–[bmc]). I queried https://metadata.services.blockscout.com/api/v1/metadata with chainId=8453 on 2026-12-19 for a public Base system contract (not a sampled wallet). It returned HTTP 200 with that contract's name tag.
- **Who used it:** only base-17 and base-19 used this service, and base-19 excluded one exchange-tagged sender through it [M5] §3. base-01 screened Blockscout for two bridge-operator rows [M3].
- **Base items with no effective label screen:** base-03 to base-08, base-10, base-11, base-13, base-14, base-16, base-18, base-20, base-22, base-24 and base-25 ([M3] §3.6, [M4] §1, [M5] §3).
- **Partial screens:** base-02 reports a BaseScan-only screen [M3]. base-09's BaseScan check is flagged [M4] §4. base-15 used Blockscout public tags only [M4] §1. base-21 found no label in the pages it could read [M5] §3.
- **Expected effect:** Ethereum's rate suggests a few percent of the Base rows may be labelled service wallets with fewer than 5,000 sends. Rows carry no address, so this cannot be repaired from the dataset. It needs the points re-derived and screened.

## 6. Points that could not be measured

- **Ethereum:** 24 of 200 points have no wallet (eth-13, eth-14, eth-23). One more is excluded here (§2).
- **Base:** 30 of 200 have no wallet (base-06 ×5, base-12 ×8, base-14 ×1 empty, base-23 ×8, base-24 ×8). 8 more are excluded here (base-02).
- **Partial rows:** within the measured rows, coverage differs by signal. The "rows with a value" column in §4 gives it per signal. On Base:
  - Activity signals are missing for base-07 and base-16, and timing-only for base-20 ([M4] §1, [M5] §3).
  - NFT counts exist for 39 wallets.
  - trades_after_drop_share exists only for wallets with trades.
- **The gaps are not random:**
  - Whole items fall out, so the same grid slots are lost every cycle: eth-13, eth-14, eth-23, base-12, base-23, base-24.
  - base-06's lost points are the busiest blocks [M4] §7.

## 7. Biases of the sample

1. **Activity weighting.** A wallet's chance of selection grows with how many transactions it sends. As sampled, the tables describe transactions' senders, not wallets. The 1/txs_sent reweighting corrects this only approximately:
   - Inclusion is not exactly proportional to sends, because of block size, the wrap-around walk and the forward redirection past excluded senders ([M4] §6–7, [M5] §9).
   - The reweighted view rests on a few one- to five-send wallets. Among printed rows, one-send rows hold 42.5% of the per-wallet weight on Ethereum (6 rows) and 61.7% on Base (5 rows), computed here.
2. **Forward redirection.** After a run of excluded bots, the first eligible sender is taken. This favours wallets that transact next to high-volume senders in block order ([M4] §7, [M5] §9).
3. **The 5,000 cap.** It removes the heaviest senders by design. Among the rest, wallets with 1,500–5,000 sends that look automated passed every exclusion (base-11, base-14, base-18, base-22, base-25; [M4] §7, [M5] §9).
4. **Label coverage.** Labels were incomplete on Ethereum and mostly absent on Base (§5). On Base the sample of "ordinary" wallets contains an unknown share of unlabelled service wallets.
5. **Bundlers and 7702.** EIP-7702 wallets are kept by rule. Their txs_sent includes authorization nonces, so their per-wallet weight is slightly too low ([M3] §3.5, [M4] §3). Smart-account (ERC-4337) activity sent through bundlers is not seen at all: the bundler is the sender, and a bundler with more than 5,000 sends is skipped. Wallets that act only through bundlers are missing from the sample.
6. **Unpriced tokens.** The USD signals count only ETH, WETH, USDC, USDT and DAI. Other tokens, LP positions and NFTs are not counted, so zero means zero in the basket, not zero wealth ([M1] §Bias, [M5] §7).
7. **Late-year blocks on Base.** After block 53,556,128 (2026-11-05, 0.2-second blocks), sampled blocks hold few transactions [M5] §2 and §9. Each transaction in them carries more weight, and one late point was exhausted [M4] §2.
8. **Definitions differ by item** (§3). Pooled figures mix them.

## 8. Uncertainty

**Three sources of uncertainty, all shown in §4:**

1. The bound width, from the two summary-only slices.
2. Sampling noise of the printed rows, from the item-cluster bootstrap in the bracket.
3. The noise of the summarised slices. This is not resampled. [M4] §6 gives 90% bootstrap intervals for its own figures. [M5] §7 gives 95% intervals and [M2] gives leave-one-item-out ranges.

**Per-wallet figures are much less certain than as-sampled ones:**

- **One row's weight, as sampled:** one row is 1/175 (Ethereum) or 1/162 (Base) of the weight, about 0.6 percentile points. For signals with fewer rows it is more, for example 1.7 points for trades_after_drop_share on Ethereum (58 rows).
- **One row's weight, per wallet:**
  - Ethereum: the total weight is about 14.1 (printed rows) + 14.07 ([M1]) ≈ 28.2, so one one-send row is about **3.5 percentile points**.
  - Base: it is about 8.1 + 2.63 ≈ 10.7, so one one-send row is about **9.3 points**.
  - Among printed rows alone, the largest single row holds 7.1% of the weight on Ethereum and 12.3% on Base. The effective sample sizes are 23.4 and 11.8 (computed here).
  - Earlier versions said "1–1.5 points per row". That holds only as sampled.

**Measurement error:**

- Nonce, code and balance reads are exact at their blocks.
- The txs_sent convention (§3) shifts a count only when the wallet sent in a boundary block. The one known case is the [M1] row with txs_sent 0. That wallet sent in the period's first block, so under the period-correct convention it has txs_sent ≥ 1. [M1] left it out of its per-wallet weights. If it carried weight 1, the [M1] slice weight would be 15.07 instead of 14.07. It would add one weight-1 row at the bottom of the Ethereum per-wallet distribution, which can shift each per-wallet percentile by up to about 3.4 points of weight (1/29.2). That is within the per-wallet intervals of §4.2.
- USD values carry DefiLlama price-time differences ([M4] §3).
- bridged, defi, token_trades and trades_after_drop_share are lower bounds.

## 9. Sensitivity to items with failed source re-checks (Ethereum)

Medians of the printed Ethereum rows, all items against the five unflagged items only (12, 15, 17, 19, 20). Format: rows: as sampled / per wallet. Computed here.

| signal | all printed items | without flagged items |
|---|---|---|
| txs_sent | 95: 50 / 2 | 39: 50 / 2 |
| active_days | 95: 12 / 1 | 39: 13 / 1 |
| distinct_contracts | 95: 2 / 1 | 39: 2 / 1 |
| fees_eth | 95: 0.00291 / 2.3e-05 | 39: 0.00536 / 1.88e-05 |
| token_trades | 94: 0 / 0 | 38: 0 / 0 |
| weekend_share | 95: 0.25 / 0.333 | 39: 0.25 / 1 |
| night_utc_share | 95: 0.209 / 0 | 39: 0.18 / 0 |
| trades_after_drop_share | 34: 0.0833 / 0 | 16: 0.0833 / 0 |
| major_start_usd | 95: 0 / 0 | 39: 0 / 0 |
| major_end_usd | 95: 0.716 / 0.0237 | 39: 0.814 / 0.00505 |
base02 txs: [4427.0, 2786.0, 36.0, 1548.0, 847.0, 286.0, 471.0, 27.0]
eth with all rows median txs tx/w: 50 / 2 ; night 0.209
base with all rows median txs tx/w: 352 / 1 ; night 0.23


The as-sampled medians barely move. Per wallet, weekend share moves from 0.333 to 1 and major_end_usd from 0.0237 to 0.00505. Both rest on one or two light wallets, which shows how fragile per-wallet medians are rather than how much the sources matter. For Base, removing base-09 moves [M4]'s as-sampled txs_sent median from 250 to 377 and leaves every share within 3 points [M4] §4.

## 10. Placing one new wallet's 2026 against these figures

1. **Measure the wallet with the §3 definitions.**
   - Read txs_sent as a nonce difference, preferably at the block before each boundary: Ethereum 24136052 → 26653508, Base 40218126 → 71808121. If it sent in a boundary block, note the difference from the brief's convention.
   - Value the USD basket at those same blocks.
   - For night_utc_share and trades_after_drop_share, no single definition exists across the items. State the window and trigger you use, and treat that signal's percentile as approximate.
2. **Choose the reference.** "Compared with wallets" uses the per-wallet tables. "Compared with the senders of a random 2026 transaction" uses the as-sampled tables. Use the chain the wallet is on. NFT counts do not compare across chains.
3. **Read off the band.** Find where each value falls among p10–p90.
   - If the value sits inside a bound range, its percentile is uncertain by that range.
   - Widen by the interval in brackets.
   - Per wallet, one row is worth 3.5 (Ethereum) or 9.3 (Base) points, so report bands such as "between p50 and p75", not a single percentile.
   - Above p90 or below p10, say only "above p90" or "below p10".
4. **Add context.** Use the categorical shares (§4.4) and the matching split (§4.5): a wallet first active in 2026 is better compared with the 2026-first group. Report the caveats that apply: lower-bound flags, the USD basket, labels unscreened on Base.

**Example, as sampled on Ethereum.** A wallet with 120 sends in the period lies above the pooled p50 (43–50) and below the p75 (426–434). Its as-sampled band is p50–p75. Per wallet, 120 sends is above the per-wallet p90 upper bound of 32, so it is in the top 10% of wallets.

## 11. What a full-year 2026 benchmark would change

- **Period.** It adds 2026-12-18 to 2026-12-31: 14 days, 3.8% of the year (365 − 351 = 14). The grid step becomes 365/200 days and every sample point moves, so it is a new sample, not an extension. The end boundary becomes 2027-01-01T00:00:00Z. txs_sent, active_days, fees and end balances grow for active wallets; the per-wallet medians (1–2 sends) barely move.
- **Missing points.** Re-run the 62 unmeasured or excluded points: Ethereum 24 + 1 = 25, Base 30 − 1 empty + 8 base-02 = 37. Lift the per-point skip cap so every excluded sender is a row.
- **Labels.** Screen Base senders through the keyless Blockscout metadata service (§5).
- **Definitions.** Fix one written definition per signal before measuring: the night window, the drop trigger, NFT direction and sender rule, wallet_type timing, 7702 nonces, the USD basket.
- **Output.** Publish row-level data in every merge, so the per-chain percentiles in §4 become single values.

## 12. What could not be found

- **Exact pooled percentiles.** [M1] and [M4] print no rows, and the dataset was not an input here. §4 gives tight bounds instead.
- **change_usd and splits for those two slices,** for the same reason.
- **The night-hour window**, and the drop trigger outside Base items 6–15. They are not in any merge.
- **Which cited URLs failed re-checking.** No merge was told.
- **Label screens.** Most of Base had none (§5). Ethereum label coverage was partial.
- **Beyond-cap skip counts** for Ethereum items 1–10 and 21–25, and for base-02, base-04, base-16 and base-24.
- **Possible repeats.** Whether any wallet was sampled twice cannot be settled without the private sender lists. [M4] §2 and [M5] §4 each report one pair they could not rule out.

## Sources

- [M1] Merge 01, Ethereum items 1–10. `artifacts/goal/merges/01/result.md`, SHA-256 4e597f2fe855b7395bafdd52d8987f55fce8f230e176a188eb4a1c1dea8267f9
- [M2] Merge 02, Ethereum items 11–20. `artifacts/goal/merges/02/result.md`, SHA-256 fc9cff3a10d433949f572acbe22ec5fac0f4d6cc98e07082aca8e5dad134594f
- [M3] Merge 03, Ethereum items 21–25 and Base items 1–5. `artifacts/goal/merges/03/result.md`, SHA-256 c382189d0766713553bb975b5deb74eddadcf7a864a21ed2e9ed63ca69873dae
- [M4] Merge 04, Base items 6–15. `artifacts/goal/merges/04/result.md`, SHA-256 cbe19123ca8c4051c2c7b5fb0f6e06d2129555e319544733393983a931ed580f
- [M5] Merge 05, Base items 16–25. `artifacts/goal/merges/05/result.md`, SHA-256 f52712931dedc5b4aa52591ec9925f524f41326e8aa7034a04279cfddf95f688
- D.S.I goal 1, how exchange and service wallets are recognised, and the Blockscout metadata source: https://github.com/Identity-md/research/blob/24fd230f909a436eff88e26cf08d3cbab66d2d48/jobs/25f1ab7b-7591-4eb3-837b-a27d3728c4e1/files/artifacts/goal/writeup/report.md
- D.S.I goal 2, limits of free sources: https://github.com/Identity-md/research/blob/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md
- Base public RPC, https://mainnet.base.org, `eth_getBlockByNumber` for blocks 55381327 and 71808122, read 2026-12-19 for this write-up.
- Blockscout metadata service, https://metadata.services.blockscout.com/api/v1/metadata (chainId=8453), queried 2026-12-19 for this write-up.
- Blockscout v2 (https://eth.blockscout.com, https://base.blockscout.com) and DefiLlama (https://coins.llama.fi/) are the items' sources, as cited in the merges. They were not re-read here.
- Computed here: the pooled bounds and intervals in §4, the splits and change_usd in §4.5–4.6, the categorical pooling in §4.4, and the concentration and sensitivity figures in §7–9. The inputs are the wallet rows printed in [M2] §Submitted measurements, [M3] §9 and [M5] §5, and the summaries in [M1] §Distributions and [M4] §6.
