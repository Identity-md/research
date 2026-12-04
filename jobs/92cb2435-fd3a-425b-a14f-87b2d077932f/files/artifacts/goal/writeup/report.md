# imdUSD v2 day 1 — goal audit report (write-up of merges 01-05)

Commit audited: `ff1c192b3798542997f600091f2dc73ff05e4c40`, https://github.com/imdusd/imdusd-v2-audit . This report copies the five merge results (`.imd/reads/artifacts/merge-01` … `merge-05`); it runs no test and adds no finding of its own.

**Counts:** 0 high, 3 medium, 33 low, 14 info = **50** findings after deduplication. Before dedup the merges list 51 entries (3 medium, 33 low, 15 info, merge-03 #1/#1b already one); GPA-1 (low, merge-05) and HPL-F2 (info, merge-03) are one root cause and are counted once, at low, so info drops from 15 to 14.

**Limit of the inputs — read before relying on a finding.** The goal requires a failing Foundry test per finding. This write-up received only the five merge files; the item results they cite are not in its inputs (`.imd/reads/` holds only `artifacts/merge-01..05`), and `https://api.imd.fun/jobs/` answered `{"error":"invalid_job_id"}` without a job id, so the full texts could not be fetched. What each merge itself contains:

| merge | findings | test source in the merge | other cuts made by the merge itself |
|---|---|---|---|
| merge-01 | 12 | every source stops after 200 chars at `[…truncated, full text in item result]`; BFB-2's source is `see BFB-3-model below`, a model that is not in merge-01 | the same marker ends some claim/sequence/expected/actual/fix/result fields and many claims, holds and not-run rows |
| merge-02 | 4 | complete | claims/holds evidence cut at `…[cut]` |
| merge-03 | 11 (10 after #1/#1b) | each source stops after ~500 chars at `[…]`; HEFL-1/HEFL-2 never compiled or run (unverified) | some fields and many claims/holds rows end in `[…]` |
| merge-04 | 8 | complete | none in findings |
| merge-05 | 16 | **absent**: each finding says `Test source: N chars, kept verbatim in the item result … omitted here because of the 64 KB limit` | Sequence/Expected/Actual/Fix/Reachable lines cut at 220 chars and Result at 300, ending in a bare `…`; claims/holds/not-run rows also end in `…` |

Every one of those cuts is in the input file as received (checked by grep against the files with the SHA-256 given in the brief); **in §2 this write-up cuts nothing except: the non-runnable test fragments of merge-01/merge-03 are replaced by a marked one-line note, and merge-05's 16 'Test source … omitted' lines are shortened (marked); in §3-§5 rows longer than a stated length are cut by this write-up and end in `⟨cut⟩`, a mark distinct from the merges' own**. Consequently: **12 findings can be re-run from this report** (merge-02: peg-toll-hook-F1, SEL-1, SDC-1, SRBG-1; merge-04: BIA-F1, BIA-F2, hold-drop F1, SMF-1, SOS-1, lzpaths F1, lzpaths F2, SMF-2). **38 findings cannot**: their merges state that a test RAN (except HEFL-1/HEFL-2, unverified), but neither the test source nor, for merge-05, the full sequence and fix is in any input. Among them are 2 of the 3 medium findings, **SL-1 and GLP-1: their severity and "RAN" status are the item's, as reported by merge-05, and are unverified by this report.** The last column of the table says which case each finding is in.

## 1. Findings, ranked and deduplicated

Titles and reachability are cut at 72 / 35 characters by this table (`⟨cut⟩`); the full text and the files of each finding are in its §2 entry. "test source here": full = complete test in §2; no = not in any input (see above).

| rank | sev | id (item) — title | reachable at deploy (merge summary) | §2 entry | test source here |
|---|---|---|---|---|---|
| 1 | medium | BIA-F1 (bridge-incident-acts) — A stranger's lzReceive, or a DVN verify, ⟨cut⟩ | yes, on every open path with compro ⟨cut⟩ | merge-04 #1 | full |
| 2 | medium | SL-1 (stock-liquidator) — Under F7 (two consecutive wrong rounds price a ⟨cut⟩ | true | merge-05 #1 | no |
| 3 | medium | GLP-1 (gov-live-positions) — A SET_RISK that raises skew, applied by any ⟨cut⟩ | yes: needs one rule-abiding SET_RIS ⟨cut⟩ | merge-05 #2 | no |
| 4 | low | brake-exotic-margin / brake-exotic-margin-F1 — Core borrow mints its own ⟨cut⟩ | yes once C1 opens core lines and an ⟨cut⟩ | merge-01 #1 | no |
| 5 | low | brake-fee-base / BFB-1 — Third gas-only round trip: the Morpho allocator ⟨cut⟩ | true | merge-01 #2 | no |
| 6 | low | core-ledger-positions / CLP-1 — An operator holding SET_RATE alone keeps ⟨cut⟩ | true | merge-01 #3 | no |
| 7 | low | core-yield-harvest / F1 — Base wstETH yield leg: a wrong Chainlink rate  ⟨cut⟩ | true | merge-01 #4 | no |
| 8 | low | core-backstop-sleeve / CBS-1 — Treasury's timelocked payout spends the b ⟨cut⟩ | yes: from the first imdUSD payout p ⟨cut⟩ | merge-01 #5 | no |
| 9 | low | core-pricer-feeds / F1 — ProductFeed.latestValue panics (arithmetic over ⟨cut⟩ | yes in code (WBTC type on Ethereum, ⟨cut⟩ | merge-01 #6 | no |
| 10 | low | hub-reserve-low-water / F1 — reserveLow falls by GROSS outflow: a spoke' ⟨cut⟩ | Needs a spoke whose code can report ⟨cut⟩ | merge-01 #7 | no |
| 11 | low | peg-toll-hook-F1 (peg-toll-hook) — Splitting a sell at the -1% wall pays ⟨cut⟩ | yes | merge-02 #1 | full |
| 12 | low | SEL-1 (stable-exits-liquidity) — `quoteRedeem` promises 1 wei more than  ⟨cut⟩ | yes | merge-02 #2 | full |
| 13 | low | SDC-1 (stable-deposits-caps) — `rebalance`'s vault guard is skipped whil ⟨cut⟩ | no | merge-02 #3 | full |
| 14 | low | HPL-F1 (house-pricer-liquidation) + F1 (house-swarmfeed) same root cause ⟨cut⟩ (= F1 house-swarmfeed, merge-03 #1b: one finding) | true | merge-03 #1 | no |
| 15 | low | F2 (house-swarmfeed) — P2 (honest price re-accepted within two epochs af ⟨cut⟩ | true | merge-03 #2 | no |
| 16 | low | F2 (house-proven-pool-feeds) — P2 as framed does not hold: honestly atte ⟨cut⟩ | true | merge-03 #3 | no |
| 17 | low | HS-1 (house-seats) — Auction clock counts a SeatFeed==0 stretch that sta ⟨cut⟩ | true | merge-03 #4 | no |
| 18 | low | HS-2 (house-seats) — SeatFeed fall cap is bypassed after an unpoked rise ⟨cut⟩ | true | merge-03 #5 | no |
| 19 | low | HEFL-1 (house-edge-first-loss) — Any landed report of a type with bad de ⟨cut⟩ **unverified: test written, never compiled or run (merge-03)** | true | merge-03 #6 | no |
| 20 | low | HEFL-2 (house-edge-first-loss) — A FirstLossOwed wait on a priced held t ⟨cut⟩ **unverified: test written, never compiled or run (merge-03)** | true | merge-03 #7 | no |
| 21 | low | F1 (house-proven-pool-feeds) — One signed future-dated window locks a re ⟨cut⟩ | false | merge-03 #8 | no |
| 22 | low | HS-3 (house-seats) — A reward the seat's account earned under the borrow ⟨cut⟩ | false | merge-03 #9 | no |
| 23 | low | BIA-F2 (bridge-incident-acts) — RESET_BREAKER / UNVOID re-proposals in a ⟨cut⟩ | yes, once the Safe uses the re-prop ⟨cut⟩ | merge-04 #2 | full |
| 24 | low | F1 (bridge-hold-drop) — The FR2 fix covers only NIL: a DROP over a hold  ⟨cut⟩ | yes | merge-04 #3 | full |
| 25 | low | SMF-1 (stock-multiplier-freeze) — The step base moves after STEP_SETTLE  ⟨cut⟩ | yes, needs a 24-49 h feed stall | merge-04 #4 | full |
| 26 | low | SOS-1 (stock-oracle-s-session) — SESSION_ROUNDS markets (CRCL, MSTR) hav ⟨cut⟩ | yes, at the configured `sessionRoun ⟨cut⟩ | merge-04 #5 | full |
| 27 | low | F1 (bridge-lzpaths-config) — A second path builder (house DeployConfig)  ⟨cut⟩ | script route only, through the Safe | merge-04 #6 | full |
| 28 | low | F1 (stock-calendar) — openTime double-counts the overlap when the offset ⟨cut⟩ | no: needs a SET_OFFSETS (Safe, 48 h ⟨cut⟩ | merge-05 #3 | no |
| 29 | low | GPA-1 (gov-propose-apply) — House SET_DEPTH (kind 16) accepts any uint25 ⟨cut⟩ **= HPL-F2 (house-pricer-liquidation, merge-03 #10, info there): one finding, counted once at low.** | Only on a house deployed without Im ⟨cut⟩ | merge-05 #4 | no |
| 30 | low | GIA-1 (gov-instant-acts) — Parameters.lowerCap (core and house) reverts  ⟨cut⟩ | yes: every type with a live feed. M ⟨cut⟩ | merge-05 #5 | no |
| 31 | low | GIA-2 (gov-instant-acts) — Before seal, the deployer key (wirer) re-open ⟨cut⟩ | only in the deploy window between t ⟨cut⟩ | merge-05 #6 | no |
| 32 | low | GLP-2 (gov-live-positions) — A yieldFee raise is retroactive on unharves ⟨cut⟩ | yes on any type with a yieldRate, a ⟨cut⟩ | merge-05 #7 | no |
| 33 | low | GLP-3 (gov-live-positions) — The liquidator's only guard (minSeized) bin ⟨cut⟩ | (a) yes after a rule-abiding SET_RI ⟨cut⟩ | merge-05 #8 | no |
| 34 | low | GLP-4 (gov-live-positions) — MorphoLender APPROVE has no order-independe ⟨cut⟩ | yes on 4663 after the first APPROVE ⟨cut⟩ | merge-05 #9 | no |
| 35 | low | GLP-5 (gov-live-positions) — MarketCalendar2 SET_OFFSETS: the same matur ⟨cut⟩ | needs a wrong offset entry first (a ⟨cut⟩ | merge-05 #10 | no |
| 36 | low | GLP-6 (gov-live-positions) — House SET_MAX_LULL lowered: a marked NHI po ⟨cut⟩ | no: the staged house sets maxLull 0 ⟨cut⟩ | merge-05 #11 | no |
| 37 | info | hub-reserve-low-water / F2 — C2 / README:608-609 wording: a spoke's own  ⟨cut⟩ | Yes with a spoke that has room (res ⟨cut⟩ | merge-01 #8 | no |
| 38 | info | brake-fee-base / BFB-2 — A record of 0 reads as none not only at launch: ⟨cut⟩ | true | merge-01 #9 | no |
| 39 | info | core-redeemer / core-redeemer-F1 — An issuer pause of the collateral tok ⟨cut⟩ | true | merge-01 #10 | no |
| 40 | info | core-yield-harvest / F2 — Whether anyone harvests first changes a redemp ⟨cut⟩ | true | merge-01 #11 | no |
| 41 | info | core-backstop-sleeve / CBS-2 — Dust rule reads a stale lastHigh: a re-pr ⟨cut⟩ | yes (any sleeve holding) | merge-01 #12 | no |
| 42 | info | SRBG-1 (stable-relist-band-gov) — `SET_BAND` to a new feed drops the old ⟨cut⟩ | no | merge-02 #4 | full |
| 43 | info | F3 (house-proven-pool-feeds) — FeedTraits.attesterFree treats 'answers n ⟨cut⟩ | false | merge-03 #11 | no |
| 44 | info | F2 (bridge-lzpaths-config) — `BridgeBatch._checkPath` does not check lim ⟨cut⟩ | no (defense in depth) | merge-04 #7 | full |
| 45 | info | SMF-2 (stock-multiplier-freeze) — `sync()` overflows on a multiplier mor ⟨cut⟩ | issuer-only | merge-04 #8 | full |
| 46 | info | F2 (stock-calendar) — Sheet P3 does not describe the code: openTime retu ⟨cut⟩ | yes, by design. Effect fail-closed: ⟨cut⟩ | merge-05 #12 | no |
| 47 | info | GTP-1 (gov-timelock-pending) — ImdBridge BATCH: every item is validated  ⟨cut⟩ | true | merge-05 #13 | no |
| 48 | info | GTP-2 (gov-timelock-pending) — C3 does not describe the code: a tighten  ⟨cut⟩ | true | merge-05 #14 | no |
| 49 | info | GLP-7 (gov-live-positions) — Core rateFloor raise does not reach open po ⟨cut⟩ | yes after a SET_RISK raising rateFl ⟨cut⟩ | merge-05 #15 | no |
| 50 | info | TA-1 (token-authorizations) — A per-id PermitOperator signature is not b ⟨cut⟩ | true | merge-05 #16 | no |

Mechanisms by merge: merge-01 hub, brake, core Ledgers, pricer, backstop sleeve; merge-02 stable module, peg hook, savings, house-ledger spoke; merge-03 house feeds, seats, fixed loans; merge-04 bridge and stock oracle; merge-05 stock calendar/liquidator, Morpho lender, governance, tokens, deployer. Each finding's item is named in its §2 entry.

## 2. Findings in detail (copied whole from each merge, headings demoted one level)

### 2.1 From merge-01

> Test source in this merge: cut at 200 chars in merge-01 (not re-runnable).

#### 1. [low] brake-exotic-margin-F1 — Core borrow mints its own upfront fee (and in-cooldown premium) to the Treasury BEFORE _checkBrake, so the fee counts as Treasury cover of core bad debt and a braked system lends


- **found by:** brake-exotic-margin
- **property:** P1
- **claim:** P1: new core debt reverts while max(0, core bad debt - Treasury imdUSD) + max(0, hub.unbacked() - min(m, hub.exoticUnbacked())) > unbackedBrake x feeBase(). Ledger._adjust calls _mintInterest(ilk, fee) (Treasury share minted to the Treasury, LedgerBase.sol:296-299) at Ledger.sol: […truncated, full text in item result]
- **sequence:** 1) Core bad debt stands so that the brake reading exceeds unbackedBrake x feeBase() by `over` (any liquidation shortfall; the test writes totalBadDebt = Treasury imdUSD + allowed + over). 2) A small borrow (fee < over) reverts Braked. 3) Any stranger opens/tops up a position whose upfront fee x (1 - savings share) > over (here 120,000 imdUSD at 5%: fee ~115 imdUSD): the fee is minted to the Treasury first, the reading falls under `allowed`, the borrow passes. Fuzzed over `over` in (small fee, big fee): 500/500 runs […truncated, full text in item result]
- **expected:** Braked(u, allowed): the brake is judged on the state before the borrow (as setRate does), so no new core debt while the pre-borrow reading exceeds the limit.
- **actual:** The borrow succeeds: Ledger.open returns, new debt 120,000 + fee minted while the pre-transaction reading was over the brake by up to the borrow's own fee share. The cover is imdUSD backed only by the same new debt; the bypass scales with the borrow (about 0.096% of the amount at a 5% average rate, 7-day RATE_COOLDOWN) and is bounded by the type's line and the borrower's collateral.
- **reachableAtDeploy:** yes once C1 opens core lines and any core bad debt stands (no governance action needed; the savings split only shrinks the Treasury share)
- **fix:** In Ledger._adjust call _checkBrake() before the fee/premium _mintInterest calls (e.g. at the top of the dDebt > 0 branch), or read the Treasury balance before the mints and pass it in, as LedgerSettlement.setRate already orders it.
- **files:** src/Ledger.sol:229, src/Ledger.sol:234, src/Ledger.sol:261, src/Ledger.sol:271, src/LedgerBase.sol:296, src/LedgerBase.sol:326, src/LedgerSettlement.sol:243
- **test ran:** yes: forge test --use solar --match-path test/scratch/BrakeExotic.t.sol --fuzz-runs 500
- **test result:** [FAIL: P1: new core debt while braked; counterexample: args=[57600]] testFuzz_F1_feeMintedBeforeBrakeLiftsIt(uint256) (runs: 0); [PASS] test_F1_control_excessPastFeeBrakes() (an excess larger than the fee still brakes the same borrow); with the assertion inverted the same test passed 500/500 runs.

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 2. [low] BFB-1 — Third gas-only round trip: the Morpho allocator's withdraw (hub.burn) then supply (hub.mint) lowers feeBase by the amount for 1-2 h; README:620 names only the Migrator and the bridge


- **found by:** brake-fee-base
- **property:** P1/P3 cost bound of C2 (fee-free round trips bounded as README:620-631 states)
- **claim:** C2, C3
- **sequence:** Chain 4663. Lender row 0 has principal P (100k) supplied >2 buckets ago. tx1 (allocator hot key): lender.withdraw(0,x) -> _exit -> hub.burn(x). tx2 (same or next block): lender.supply(0,x) -> hub.mint(x). Supply returns to its old value, the allocator pays nothing (no fee on either leg; Morpho interest for one block only), but _noteStart recorded tx2's start supply S-x, so feeBase() = S-x for the rest of the bucket and the next; repeatable every bucket to hold it down indefinitely, bounded by Σ row principal and ea […truncated, full text in item result]
- **expected:** README:626 (quoted: 'repay is free) or the stable module's exit and mint fees, and GAS ONLY through two fee-free routes: the Migrator (`toV1` then') lists the only gas-only routes: Migrator (<= outstanding) and a feeBps-0 bridge path. Any other round trip costs an upfront fee or  […truncated, full text in item result]
- **actual:** feeBase falls from 750,003e18 to 651,003e18 after a 99,000e18 allocator round trip with the allocator's balance and the row's principal unchanged: the core brake (allowed = unbackedBrake x feeBase) trips on a ~13% smaller base and every redemption's fee ramp / base-rate rise divides by the smaller figure (redeemers pay more) for 1-2 h, at gas cost, by an actor the threat model lists (the Morpho allocator) and not covered by README:620.
- **reachableAtDeploy:** true
- **fix:** Either state the lender as a third gas-only route in README:620 with its bound (Σ lender caps x idle), or make lender supply/withdraw not cheap to cycle: e.g. refuse a supply on a row in the same FEE_BASE_WINDOW bucket as its last withdraw (and vice versa), or have the hub count  […truncated, full text in item result]
- **files:** src/morpho/MorphoLender.sol:151, src/morpho/MorphoLender.sol:158, src/morpho/MorphoLender.sol:166, src/morpho/MorphoLender.sol:415, src/ImdUSD.sol:255, src/ImdUSD.sol:216, src/LedgerBase.sol:348, src/Redeemer.sol:141, README.md:626
- **test ran:** forge test --use solar --match-path test/scratch/LenderRoundTrip.t.sol (uses the repo's test/utils/LenderBase.sol: real ImdUSD + MinterHub + MorphoLender + Morpho)
- **test result:** [FAIL: C2: feeBase lowered by a fee-free allocator round trip: 651003000000000000000000 != 750003000000000000000000; counterexample: x = 99000e18] (also failed for every other x tried, e.g. 1673.0e18 -> 748328990849846855406646 != 750003000000000000000000)

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 3. [low] CLP-1 — An operator holding SET_RATE alone keeps a charged change's top-up premium alive indefinitely: a same-rate setRate inside the cooldown keeps premiumRate and restarts the clock, so the owner's borrows weeks later still pay RATE_COOLDOWN at the pre-change rate


- **found by:** core-ledger-positions
- **property:** P4 (premium only inside a charged change's cooldown); C5 (SET_RATE alone can never add debt)
- **claim:** C5 / README:1249 worse than written
- **sequence:** 1) owner opens 10,000 at 30%; 2) +1 day owner setRate 2% (charged at 30%, premiumRate = 30%); 3) owner grants op SET_RATE only (mask 4); 4) every 6 days op calls setRate(id, 2%) (newRate == oldRate: allowed for an operator, no premium, line 253 skipped, line 254 skipped because inCooldown, line 255 restarts lastRateChange); 5) day 19 (the charged change's cooldown ended on day 8) owner borrows 10,000.
- **expected:** P4: the premium is owed only inside the charged change's cooldown; after day 8 a top-up pays the upfront fee only. README:1249 says an operator's change restarts the cooldown and 'the owner's next change then pays the premium'.
- **actual:** The top-up pays 57.534246575342465754 imdUSD extra (7 days at 30% on 10,000), minted as interest. As long as the operator repeats the same-rate call within each 7 days, every owner borrow pays the premium at the ORIGINAL pre-change rate (up to MAX_RATE: 1.92% of each borrow), not only the owner's next rate change. RateManager itself cannot do this (it skips r == p.rate, src/managers/RateManager.sol:202), so it is a raw operator grant (any manager contract or key given SET_RATE).
- **reachableAtDeploy:** true
- **fix:** In LedgerSettlement.setRate, return early (no state change) when newRate == oldRate, or only restart lastRateChange on an actual change; at least do not let a non-owner's same-rate call extend a premium window (e.g. require msg.sender == owner when newRate == oldRate && inCooldow […truncated, full text in item result]
- **files:** src/LedgerSettlement.sol:232, src/LedgerSettlement.sol:253, src/LedgerSettlement.sol:254, src/LedgerSettlement.sol:255, src/Ledger.sol:256, src/Ledger.sol:257
- **test ran:** forge 1.9.0 --use solar --match-path test/scratch/CoreLedgerPositions.t.sol --fuzz-runs 2000
- **test result:** [FAIL: P4: premium only inside the charged change's cooldown: 57534246575342465754 != 0] test_operatorSameRateExtendsTopUpPremium() (gas: 1868364). Same run: [PASS] testFuzz_C2_touchLoopsNoGain (runs: 2000), [PASS] testFuzz_P1_randomSequence (runs: 2000), [PASS] testFuzz_P3_premiumExactAndOwnerOnly  […truncated, full text in item result]

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 4. [low] F1 — Base wstETH yield leg: a wrong Chainlink rate answer (negative read as uint256, or any spike) is read as the capped ceiling, and a stranger's harvest takes principal up to all the headroom accrued since the last poke


- **found by:** core-yield-harvest
- **property:** P1 (a harvest takes only shares that are yield since the mark); C3 (every leg takes a fall in full)
- **claim:** C3, C2
- **sequence:** Base config: WSTETH yieldRate = spot = RateFeed(CL_WSTETH_RATE, latestAnswer(), cap 0.1%/day) x ETH/USD, median = market leg (DeployConfig.sol:793,802). (1) Alice opens 10 wstETH / 10,000 debt; mark = R0 = 1.25. (2) Nobody pokes for 30 days; the real rate rises 0.3% (about 3.65%/yr). (3) The rate proxy answers -1 (liveRate decodes int256 as uint256 = 2^256-1, RateFeed.sol:63) or any value above the real rate. rate() = min(live, ceiling) = the ceiling R0 x 1.03 (RateFeed.sol:73-76), not 0 and not a fall. (4) The med […truncated, full text in item result]
- **expected:** taken <= C x (real - mark)/real = 0.0299 wstETH (only yield since the mark; a negative answer reads as dead/unpriced like a reverting source)
- **actual:** taken = 0.2913 wstETH (9.7x the real yield): 0.2614 wstETH of principal moved to the Treasury, credited at (1 - yieldFee) of its market value. The borrower loses yieldFee x that principal (0.026 wstETH per 10 wstETH at 30 days unpoked; up to the 5% skew-agree range or more past it, since the market leg keeps it priced) if they exit before the real rate reaches the inflated mark; if they stay, their real yield is withheld until it does. The fuzz over 1-40 unpoked days and any negative or spiking answer fails on ever […truncated, full text in item result]
- **reachableAtDeploy:** true
- **fix:** For a Chainlink rate source decode int256 and return ok=false on answer <= 0 (and read latestRoundData with a max age); for the harvest on Base use min(RateFeed.rate(), market-implied rate) or skip the harvest unless q.agree; do not let poke() raise highRate from a reading the ma […truncated, full text in item result]
- **files:** src/feeds/RateFeed.sol:63, src/feeds/RateFeed.sol:73, src/feeds/RateFeed.sol:75, src/feeds/RateFeed.sol:89, script/DeployConfig.sol:793, script/DeployConfig.sol:802, src/LedgerBase.sol:386, src/LedgerBase.sol:394, src/Ledger.sol:157
- **test ran:** forge test --use solar --match-path test/scratch/YieldHarvest.t.sol (forge 1.9.0, Solar 0.8.38; file placed at test/scratch/ of the audit repo at ff1c192) --fuzz-runs 1000 -vv
- **test result:** [FAIL: P1/C3: a negative answer harvests principal: 291262135920520312 > 29910269192422732] test_C3_negativeAnswerReadsAsCeiling() (logs: taken 291262135920520312, realYield 29910269192422731)
[FAIL: P1: harvest took only yield since the mark: 224828934504947306 > 22947221390801158; counterexample:  […truncated, full text in item result]

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 5. [low] CBS-1 — Treasury's timelocked payout spends the bad-debt cover and the notes' face: no guard, applied by anyone at a moment of their choosing


- **found by:** core-backstop-sleeve
- **property:** P2 / C5 (cover keeps first call on the Treasury's imdUSD; notes' face is kept)
- **claim:** C5 (one invariant over every route that spends Treasury imdUSD) and the Treasury NatSpec 'nothing here is earmarked for notes, so bad-debt cover keeps first call on the balance' (Treasury.sol:44-45)
- **sequence:** 1) Safe proposes the routine payout (imdUSD, to, X) with no bad debt booked. 2) 48h pass (the proposal stays applicable 14 days). 3) A liquidation books core bad debt (its in-tx cover found too little, or the builder orders the apply in front of it in the same block). 4) Any account calls Treasury.applyPending(): _apply sends X imdUSD (Treasury.sol:192) though totalBadDebt != 0 and though it leaves the balance below FeeNotes.outstanding(). retireReserve and payNote both revert BadDebtOutstanding in the same state;  […truncated, full text in item result]
- **expected:** applyPending of an imdUSD payout reverts while ledger.totalBadDebt() != 0 (and keeps outstanding notes' face), like retireReserve (:120-123) and payNote (:172)
- **actual:** payout succeeds: [FAIL: next call did not revert as expected; counterexample: args=[315673, 658232834895533319519108640]] — the whole imdUSD balance left with bad debt booked and all of it owed as notes' face
- **reachableAtDeploy:** yes: from the first imdUSD payout proposal after Treasury.wire; not a new Safe power but a stranger-chosen moment (14-day window) that bypasses the guards the other two routes enforce; the Safe can only cancel ahead of it
- **fix:** In Treasury._apply, when asset == address(token): revert BadDebtOutstanding if ledger.totalBadDebt() != 0, and cap/revert so the balance after stays >= INoteBook(notes).outstanding(). Better: route retireReserve, payNote and the imdUSD payout through one internal _spend(amount, i […truncated, full text in item result]
- **files:** src/Treasury.sol:187, src/Treasury.sol:192, src/Treasury.sol:119, src/Treasury.sol:170, src/Governed.sol:69, src/Governed.sol:14
- **merge note:** Ran on forge 1.8.3 with pragma-0.8.30 copies and mocks (not the real Ledger/Liquidator); failure follows from the cited Treasury._apply code, kept as verified-with-mocks.
- **test ran:** forge test --match-path test/TreasurySpend.t.sol (forge 1.8.3, solc 0.8.30 copy; 512 fuzz runs)
- **test result:** testFuzz_C5_payoutSpendsCoverWhileBadDebtBooked: FAIL: next call did not revert as expected; counterexample args=[315673, 658232834895533319519108640]. Same suite: testFuzz_P2_retireReserveBound PASS (512 runs), testFuzz_C2_strangerCannotRetire PASS (512 runs).

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 6. [low] F1 — ProductFeed.latestValue panics (arithmetic overflow) on two legs that ChainlinkFeed reads as valid prices; isStale() stays false, so the revert reaches consumers with no try/catch


- **found by:** core-pricer-feeds
- **property:** P1 / C2 / C3: a leg either prices or reads unpriced (0); ChainlinkFeed's own doc says the sanity cap exists so that an absurd answer 'reads as zero (unpriced) instead of panicking'
- **claim:** C2/C3
- **sequence:** WBTC type (Ethereum): median = ProductFeed(BTC/USD cl 8 dec, WBTC/BTC cl 18-dec value). BTC/USD answers 1e26 (= the 1e18-USD sanity cap, passes) and WBTC/BTC answers 1e32 (cap 1e36, passes). Each ChainlinkFeed returns a fresh nonzero value (1e46 and 1e32); va*vb = 1e78 > 2^256 so ProductFeed.latestValue reverts with Panic(0x11). Same shape for Base WSTETH median (market x ETH/USD) only at far larger answers.
- **expected:** (0,0) unpriced like every other garbage case, or the ChainlinkFeed cap sized so that products cannot overflow
- **actual:** ProductFeed.latestValue reverts while isStale() returns false. Pricer.quote reverts. LedgerBase._quote, PricerOracle and Liquidator:198 catch it (unpriced, fails closed), but Redeemer:114, Ledger:476 and Liquidator:228 call pricer.quote without try, so those acts revert instead of reading unpriced. Repay/deposit use _quote (try/catch) and are not blocked. Needs a Chainlink answer around 1e31+ on a ratio feed, i.e. garbage that a broken aggregator must produce; impact is a revert on a path that is already refused fo […truncated, full text in item result]
- **reachableAtDeploy:** yes in code (WBTC type on Ethereum, Base WSTETH median); requires an absurd Chainlink answer
- **fix:** in ProductFeed use Math.mulDiv(va,vb,1e18) in a try, or return (0,0) when va > type(uint256).max / vb; or lower MAX_PER_TOKEN so that two legs cannot overflow
- **files:** src/feeds/ProductFeed.sol:28, src/feeds/ChainlinkFeed.sol:55, src/Redeemer.sol:114, src/Ledger.sol:476, src/Liquidator.sol:228, src/LedgerSettlement.sol:73, src/LedgerSettlement.sol:118
- **merge note:** The test is written as an expected-panic test and PASSES (panic observed, isStale()==false); i.e. the defect reproduced. Built with solc 0.8.28 copies (solar unavailable). Needs an absurd Chainlink answer (passes the sanity caps).
- **test ran:** yes, scratch project, forge 1.9.0, solc 0.8.28
- **test result:** [PASS] test_productOverflowPanics() (vb>0, vr>0, p.latestValue() reverts, p.isStale()==false)

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 7. [low] F1 — reserveLow falls by GROSS outflow: a spoke's reportLoss->restore round trip leaves the reserve unchanged but lowers the mark by x each time, so one unfrozen spoke zeroes it in one transaction and locks RELEASE_RESERVE / SET_EXOTIC_CAP at no cost


- **found by:** hub-reserve-low-water
- **property:** P1 (judged at apply on the LOWEST reserve since it was proposed)
- **claim:** C1 (the mark is stale-LOW, not the lowest reserve); README:607-611 'a matured apply may revert after a cover (re-propose)' is worse than written: re-proposing does not help because the spoke repeats the free round trip in every window
- **sequence:** Reserve R=100k (paid). Row 0 (non-exotic, unfrozen) has outstanding x. Safe proposes RELEASE_RESERVE(amt <= R-x) -> reserveLow=R. In one tx the spoke loops k=(R-amt)/x+1 times: reportLoss(x) [reserve burns x, _fell(x)], restore(x) [covered x minted back into the reserve: inflow, never counted]. End state: reserve R, totalCovered 0, used_0 x (nothing changed) but reserveLow = R-k*x < amt. After 48 h anyone's applyPending(0x03) reverts BadConfig; same for SET_EXOTIC_CAP. Repeat before every re-propose.
- **expected:** The reserve never stood below R-x >= amt since the propose, so RELEASE_RESERVE(amt) applies (control test with no round trips applies).
- **actual:** applyPending(0x03) reverts BadConfig(): reserveLow = R - k*x while reserve() = R. The reserve-to-Treasury release and every exotic-cap raise are blocked for as long as the spoke keeps doing it (gas only); the Safe's only cure is freeze(row) (restore then mints nothing back, MinterHub.sol:224), after which each report burns real reserve bounded by outstanding.
- **reachableAtDeploy:** Needs a spoke whose code can reportLoss and restore at will (a hostile spoke, in the threat model). Shipped spokes do not loop it for a stranger: StableModule.reportLoss is onlyGovernor (src/peg/StableModule.sol:406), poke reports only a real shortfall and restores only owned val […truncated, full text in item result]
- **fix:** Net the round trip: keep coverSince (sum of _coverFromReserve burns since the first reserve-kind propose, reset in _proposed, per row) and in restore, while a reserve kind is pending, raise reserveLow by min(fc, coverSince_s) and lower coverSince_s by it, so a report->restore tha […truncated, full text in item result]
- **files:** src/hub/MinterHub.sol:197, src/hub/MinterHub.sol:213, src/hub/MinterHub.sol:232, src/hub/MinterHub.sol:422, src/hub/MinterHub.sol:645, src/hub/MinterHub.sol:653
- **merge note:** Needs a hostile spoke (in threat model); shipped spokes do not loop reportLoss/restore.
- **test ran:** forge test --use solar --match-path test/scratch/HubLowWater.t.sol (fuzz 256 runs, cache cleared, FOUNDRY_FUZZ_SEED=7)
- **test result:** [FAIL: BadConfig(); counterexample: args=[11574074074074 [1.157e13], 700000000000000000 [7e17]]] testFuzz_P1_roundTripsZeroTheMark(uint256,uint256); [PASS] testFuzz_P1_roundTrip_control(uint256,uint256) (runs: 256); [PASS] test_P1_freezeEndsFreeRoundTrips()

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 8. [info] F2 — C2 / README:608-609 wording: a spoke's own mint parked before the propose lifts the exotic CEILING by room x reserveMultiple (3x at the deploy config), not 'bounded by the spoke's room'


- **found by:** hub-reserve-low-water
- **property:** P1
- **claim:** C2
- **sequence:** Spoke (room x) mints x to itself, payReserve(x); Safe proposes SET_EXOTIC_CAP(floor+(R+x)*3); apply after 48 h; spoke reportLoss(x) burns its park (covered_s x stays on its row).
- **expected:** README:608-609: 'A spoke's OWN mint ... still lifts the exotic ceiling, bounded by the spoke's room' -> lift <= x.
- **actual:** exoticCap - (floor + reserve*3) = 3x (599997e18 > 199999e18 in the counterexample). In reserve units the lift is <= room (testFuzz_C2_parkedBeforeProposeBoundedByRoom passes); the exotic cap rises by reserveMultiple times that. Needs the Safe to propose the raise on the visible parked reserve.
- **reachableAtDeploy:** Yes with a spoke that has room (reserveMultiple 3, script/DeployConfig.sol:218); hostile spoke + Safe propose.
- **fix:** State the bound as room x reserveMultiple in the exotic cap (README:607 and the C2 wording), or count only paidIn/repayReserve (not a spoke's park) toward the ceiling.
- **files:** src/hub/MinterHub.sol:445, src/hub/MinterHub.sol:670, script/DeployConfig.sol:218, README.md:608
- **test ran:** same run as F1
- **test result:** [FAIL: exotic ceiling lifted past the spoke's room: 599997000034722222222225 > 199999000011574074074075; counterexample: args=[11574074074074 [1.157e13]]] testFuzz_C2_ceilingLiftAtMostRoom(uint256); [PASS] testFuzz_C2_parkedBeforeProposeBoundedByRoom(uint256) (runs: 256)

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 9. [info] BFB-2 — A record of 0 reads as none not only at launch: whenever the supply at a minting/burning tx start is 0 again, a fresh mint counts in feeBase at once


- **found by:** brake-fee-base
- **property:** P1 Down (outside the record-0 window, supply minted in the current bucket never counts before it stood across a bucket boundary)
- **claim:** C4
- **sequence:** Spoke chain (Base / 4663) long after launch, supply S held by bridgers/borrowers. tx1: the last units leave (bridge send / repay) -> supply 0. tx2 same bucket: a mint of M (bridge claim, hub spoke, borrow). _noteStart records low 0, feeBase() reads m == 0 as 'no record' and returns circulating() = M.
- **expected:** README:630 limits it to 'for the first 1-2 h of each chain's launch (Base and Robinhood Chain: from the first bridge claim)'; P1: M must not count before it stood across a bucket edge (figure 0 -> brake allowed 0, fee at cap).
- **actual:** feeBase() = 1,000,000e18 in the same bucket as the mint, 5 h after launch.
- **reachableAtDeploy:** true
- **fix:** Store at+1 in the record (0 stays 'no record', a true 0 low is kept) or add a 'recorded' bit; or document that the window reopens whenever the chain's supply returns to 0.
- **files:** src/ImdUSD.sol:225, src/ImdUSD.sol:255, README.md:629-631
- **test ran:** forge test --use solar --match-path test/scratch/FeeBaseModel.t.sol
- **test result:** [FAIL: P1: 1,000,000 minted this bucket counts at once: 1000000000000000000000000 != 0] test_C4_zeroRecordRecursAfterLaunch() (gas: 273293)

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 126 characters, cut by the merge, not runnable⟩`
</details>

#### 10. [info] core-redeemer-F1 — An issuer pause of the collateral token makes redeem revert with the token's error, not NothingRedeemed/NotRedeemable, so P3's closed list of reverts does not hold


- **found by:** core-redeemer
- **property:** P3
- **claim:** P3: for a caller whose maxFee and minCollateralOut fit it reverts otherwise only when no visited position can pay (NothingRedeemed) or the type is not redeemable (NotRedeemable)
- **sequence:** 1) A borrower opens a healthy position on a redeemable, priced type. 2) The collateral's issuer pauses transfers (the threat model lists issuers that pause). 3) A holder calls redeem(ilk, amt, maxFee=1e18, maxPositions=10, minOut=0).
- **expected:** Under P3 as written, the redemption either fills or reverts with NothingRedeemed or NotRedeemable.
- **actual:** redeemPosition sends the redeemer's collateral with a plain Join(c.join).exit(to, collateralOut) (LedgerSettlement.sol:97). Only the Treasury's share is wrapped in try/catch (_toTreasury). The token's revert ('paused') unwinds the whole redemption. Test result: [FAIL: P3: other revert] at the first fuzz input. No money is lost: positions, fee and base rate are unchanged. But the type's peg floor is closed for as long as the pause lasts, and the property's list of reverts is incomplete. A redeemer the issuer blockli […truncated, full text in item result]
- **reachableAtDeploy:** true
- **fix:** Either state the issuer-pause or blocklist revert in P3 and the README known issues, or make the payout non-blocking: try the exit, and on failure skip the position (taken = 0) so that NothingRedeemed is the revert.
- **files:** src/LedgerSettlement.sol:97, src/Redeemer.sol:123, src/Redeemer.sol:128
- **test ran:** true
- **test result:** forge test --use solar --match-path test/scratch/RedeemPause.t.sol: [FAIL: P3: other revert; counterexample: args=[210994037]] testFuzz_issuerPauseRevertsRedemption(uint256) (runs: 0). Suite result: FAILED. 0 passed; 1 failed

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 11. [info] F2 — Whether anyone harvests first changes a redemption's outcome: a position whose pending yield pays all its debt stays first in the redemption list and uses up one of maxPositions, so the redemption fills less or reverts NothingRedeemed


- **found by:** core-yield-harvest
- **property:** P3 (redemption acts on the harvested state, so whether anyone harvests first changes no outcome)
- **claim:** P3
- **sequence:** A opens 4,000 / 1,000 debt at 1% (first in the list), B 4,000 / 3,000 at 5%. The share rate rises to 1.5: A's pending yield (1,200 credit) pays all of A's debt. Branch 1: anyone harvests A first (Ledger.harvest relists A out), then redeem(R, 500, maxFee, maxPositions=1) fills 500 from B. Branch 2 (same state, no harvest in front): the Redeemer visits A, redeemPosition's own harvest pays A to zero, skip, taken 0, loop ends at maxPositions; NothingRedeemed.
- **expected:** same redemption in both branches
- **actual:** branch 1 redeems 500e18, branch 2 reverts (0 redeemed). No funds lost: the redeemer's transaction reverts or fills less; with a larger maxPositions the fill is the same. Severity info.
- **reachableAtDeploy:** true
- **fix:** In Redeemer.redeem, do not count positions that redeemPosition skipped because its harvest left no debt against maxPositions (or keep visiting while taken == 0 and debt == 0), or document P3 as holding for the amounts only.
- **files:** src/Redeemer.sol:121, src/Redeemer.sol:123, src/LedgerSettlement.sol:74, src/LedgerSettlement.sol:76, src/Ledger.sol:171
- **test ran:** forge test --use solar --match-path test/scratch/YieldHarvest.t.sol (forge 1.9.0, Solar 0.8.38; file placed at test/scratch/ of the audit repo at ff1c192)
- **test result:** [FAIL: P3: whether anyone harvests first changes no outcome: 0 != 500000000000000000000] test_P3_harvestInFrontChangesRedemption() (gas: 1753292)

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

#### 12. [info] CBS-2 — Dust rule reads a stale lastHigh: a re-priced holding whose feed dies counts as 0 and a converting bucket takes part of it


- **found by:** core-backstop-sleeve
- **property:** P1 (no conversion moves nav in its own favour)
- **claim:** Backstop NatSpec: 'a holding worth under DUST_VALUE at its last good high price counts as 0' (Backstop.sol:24); lastHigh is refreshed only in closeBid (:493) and in _convert after a bucket has matured (:575-580), so it can be arbitrarily old when the feed dies
- **sequence:** Holder H 1000 converted; a bid buys 9 WETH-like at 1 (lastHigh=1, 9 < 10 dust). Token re-prices to 3 (27 held) while no bucket matures; A deposits 1000; feed stalls (ok=false, high=0); A's bucket converts at nav that counts the 27 as 0; A exits in kind.
- **expected:** A leaves with <= 1000 of value at market
- **actual:** A leaves with 999.99 imdUSD + 4.52 tokens = 1013.56 at price 3 (13.56 taken from H). Bound: about DUST_VALUE x (price now / lastHigh) x the converter's share; small for blue tokens.
- **reachableAtDeploy:** yes (any sleeve holding)
- **fix:** Refresh lastHigh on every good read reached by a conversion step (e.g. in _clearRetired's loop or before _convert's early return), or apply the dust rule only to a lastHigh younger than a bound.
- **files:** src/backstop/Backstop.sol:301, src/backstop/Backstop.sol:575, src/backstop/Backstop.sol:493
- **merge note:** Ran on forge 1.8.3 with pragma-0.8.30 copies and mocks (not the real Ledger/Liquidator); failure follows from the cited Treasury._apply code, kept as verified-with-mocks.
- **test ran:** forge test --match-test test_dustRuleStaleLastHigh -vv (forge 1.8.3, solc 0.8.30 copy)
- **test result:** FAIL: converter took value from the holders: 1013561024610748367652 > 1000000000000000000000; logs: A weth out 4520341536916122551, A usd out 999999999999999999999

<details><summary>test source</summary>

`⟨test fragment dropped by this write-up: merge-01 holds only its first 255 characters, cut by the merge, not runnable⟩`
</details>

### 2.2 From merge-02

> Test source in this merge: full.

(The merge's own summary table is omitted here: §1 replaces it.)
**Dedup:** none of the four shares a root cause. Related observations that are not separate findings:
- stable-refusal-halt (P2, untested info) says `poke` halts on any one-block read dip. stable-deposits-caps C4 and stable-relist-band-gov C2 tie this to the known README:867 line: "A one-block dip of a listed vault (latent): anyone's `poke` at such a dip books a hub loss and halts the leg for 48 h or more ... sUSDS (the only day-1 vault) cannot dip". So it is covered as written, not a finding.
- stable-relist-band-gov C2 notes that `SET_YIELD`'s apply does not check what `withdraw(all)` paid (StableModule.sol:981). The next `poke` books the loss and halts, which is the same end state as `_pull`. Not reachable at deploy (sUSDS), not asserted as a finding. It is adjacent to SDC-1(b) (same `SET_YIELD` apply route, :984 sets `booked = 0`), but the root cause differs.

---

#### 1. peg-toll-hook-F1 (low, reachable at deploy)


- **Property / claim:** P1 / C2 (peg-toll-hook sheet)
- **Files:** `src/peg/PegHook.sol:130`, `:142`, `:199`, `:205`, `README.md:1064`
- **Known-issue line relied on and exceeded (README.md:1064-1065 at the commit):** "a push split into pieces pays about a third of the toll"
- **Sequence:** The pool is at $1 and a seller wants to push it to -1.05%. One exact-in sale ending at -1.05% is tolled at 5.75% (the wall) on its whole output: 5,930.07 USDC. The same sale split into 48 slices (or any 20..100) in one block/tx pays 846.18 USDC, which is 14.26% of the single-swap toll. Each slice is tolled at the curve where it ends. Two swaps (-0.99% then -1.05%) pay 30.2%.
- **Expected:** a split pays about a third of the toll or more.
- **Actual:** at the -1% wall the curve steps from 1.5% to 5% (`PegHook.sol:199-205`, confirmed by the merger). `afterSwap` tolls at the END price (`:135-136`), so a split avoids almost all of the wall. The stable module (sink) receives ~1/7 of the toll the curve prices. At -2% the split pays 33.95%, as README states.
- **Fix (item's):** price the toll along the path, i.e. the integral of the curve between start and end price (start sqrtPrice from beforeSwap or transient storage), or charge the part beyond the wall from max(start, end) deviation. Otherwise amend README:1064.
- **Test (ran):** `forge test --match-path test/scratch/Toll.t.sol --match-test 'splitAtWall|F1' -vv (forge 1.8.3, solc 0.8.38)`
- **Result:** FAIL both orders. testFuzz_C2_splitAtWall: 'a split pays under a third of the toll: 2538552684 < 5930071304; args=[10, 48]' logs single 5930071304, split 846184228, split/single 1426 bps. test_F1_twoSwapsJumpTheWall: '5367785430 < 5930071304' two/one 3017 bps. test_C2_splitAtCap PASS (3395 bps).

```solidity
// test/scratch/Toll.t.sol (excerpt). Base: TollScratch is PegSystem (test/utils/PegSystem.sol): a real v4 PoolManager, the PegHook at a mined
// CREATE2 address, the pool opened at $1 with 2e19 liquidity over +/-1000 ticks, sink = a real StableModule (one USDC leg); run for both token
// orders (TollScratch0: quote 0xFFfF..; TollScratch1: quote 0x..1001). setUp copies PegHook.t.sol's (MockERC20 etched instead of deployCodeTo,
// which forge 1.8.3 refused: 'multiple matching artifacts'). _moveTo(t) = one exact-in swap to `t` ticks from the peg.
    /// C2: a sell from $1 to just past the -1% wall, one swap vs `n` pieces. README:1064 says a split pays about a third.
    function testFuzz_C2_splitAtWall(uint8 endT, uint8 n) public {
        int24 end_ = -int24(uint24(bound(endT, 101, 105)));
        uint256 pieces = bound(n, 20, 100);
        uint256 snap = vm.snapshotState();
        _moveTo(end_);
        uint256 single = _tolls();
        vm.revertToState(snap);
        for (uint256 i = 1; i <= pieces; ++i) {
            int24 t = int24(int256(i)) * end_ / int24(int256(pieces));
            _moveTo(t);
        }
        _moveTo(end_);
        uint256 split = _tolls();
        emit log_named_uint("single toll (USDC units)", single);
        emit log_named_uint("split toll  (USDC units)", split);
        emit log_named_uint("split / single (bps)", split * 10_000 / single);
        assertGe(split * 3, single, "a split pays under a third of the toll");
    }
    /// Finding: two swaps in one block, stop just inside the -1% wall, then step over it.
    function test_F1_twoSwapsJumpTheWall() public {
        uint256 snap = vm.snapshotState();
        _moveTo(-105); // one sale, $1 -> -1.05%
        uint256 single = _claims(_quoteCur());
        vm.revertToState(snap);
        _moveTo(-99); // same sale in two: $1 -> -0.99% (soft leg, <1.5%) ...
        _moveTo(-105); // ... then -0.99% -> -1.05% (the wall, on the small rest only)
        uint256 split = _claims(_quoteCur());
        emit log_named_uint("one swap toll (USDC units)", single);
        emit log_named_uint("two swaps toll (USDC units)", split);
        emit log_named_uint("two / one (bps)", split * 10_000 / single);
        assertGe(split * 3, single, "README:1064 'about a third' broken");
    }
```

#### 2. SEL-1 (low, reachable at deploy)


- **Property / claim:** P4 ("quoteRedeem and maxRedeem promise exactly what redeem pays in the same state") / C3
- **Files:** `src/peg/StableModule.sol:243-253`, `:265`, `:472-479`, `:719-728`, `src/peg/ERC4626Adapter.sol:39-48`
- **Sequence:** The USDS leg has 30k of its 40k in a vault whose share rate is not 1 (as sUSDS's is not). In one block, anyone calls `quoteRedeem(usds, amt)` with amt > idle and gets q. Then `redeem(usds, amt, minOut=q, to)` runs: it pulls `need` (`:248`) and re-snaps (`:249`). The withdraw burned ceil(need) shares, so liquid and reserve read 1 unit lower. `liquidWad` (`:253`) is lower, the fee is higher, and `out = q - 1`.
- **Actual:** quote 30041857544185449053999, redeem paid 30041857544185449053998; with `minOut = quote` the exit reverts `Slippage(q-1)`. `maxRedeem` stays executable (testFuzz_P4_maxRedeemAnyRate, 256 runs). The 1-unit loss is borne by the exiter, not the leg. The practical harm is that a quote used as `minOut` reverts.
- **Fix (item's):** after a successful pull, price the exit on the pre-pull `liquidWad` and keep only the caps on the post-pull snapshot. Or subtract one unit of vault liquid in `_exitState` when amountIn/scale > idle and document the quote as a lower bound.
- **Test (ran):** `forge test --offline --match-path test/unit/ItemSEL.t.sol --match-test P4 -vv (forge 1.8.3, solc 0.8.38, via_ir)`
- **Result:** [FAIL: redeem pays the quote: 30041857544185449053998 != 30041857544185449053999; counterexample: args=[8181]] testFuzz_P4_quoteEqRedeem_pull(uint256). [PASS] test_P4_quoteAsMinOutReverts() logs: amountIn 30090000000000000008180, quote 30041857544185449053999, redeem out 30041857544185449053998, liquid lost to the pull's rounding 1, reserve lost to the pull's rounding 1; expectRevert Slippage(q-1) with minOut = quote holds.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import {StableBase, StableViews} from "../utils/StableKit.sol";
import {StableModule} from "../../src/peg/StableModule.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract ItemSELTest is StableBase {
    using StableViews for StableModule;

    function setUp() public {
        _setUpStable();
        _mint(alice, address(usds), 40_000e18);
        _mint(alice, address(usdc), 40_000e6);
        // a share rate that is not 1 (sUSDS-like): withdraw burns ceil shares, previewRedeem floors
        vault.accrue(31_415_926_535_897_932_384_626);
        mod.rebalance(address(usds)); // 30k into the vault
        _pass(1 days);
    }

    function testFuzz_P4_quoteEqRedeem_pull(uint256 amt) public {
        uint256 idle = usds.balanceOf(address(mod));
        amt = bound(amt, idle + 1, mod.maxRedeem(address(usds)));
        (uint256 q,) = mod.quoteRedeem(address(usds), amt);
        vm.prank(alice);
        try mod.redeem(address(usds), amt, 0, alice) returns (uint256 out) {
            assertEq(out, q, "redeem pays the quote");
        } catch {
            assertEq(q, 0, "quoted an exit redeem refuses");
        }
    }

    function test_P4_quoteAsMinOutReverts() public {
        uint256 idle = usds.balanceOf(address(mod));
        uint256 amt = bound(8181, idle + 1, mod.maxRedeem(address(usds)));
        (uint256 q,) = mod.quoteRedeem(address(usds), amt);
        uint256 l0 = mod.liquid(address(usds));
        uint256 r0 = mod.reserve(address(usds));
        uint256 s0 = vm.snapshotState();
        vm.prank(alice);
        uint256 out = mod.redeem(address(usds), amt, 0, alice);
        emit log_named_uint("amountIn", amt);
        emit log_named_uint("quote", q);
        emit log_named_uint("redeem out", out);
        vm.revertToState(s0);
        // what the pull leaves: liquid and reserve after pulling the exit's need, before pricing
        vm.prank(address(mod));
        adapter.withdraw(amt - idle, address(mod));
        emit log_named_uint("liquid lost to the pull's rounding", l0 - mod.liquid(address(usds)) - 0);
        emit log_named_uint("reserve lost to the pull's rounding", r0 - mod.reserve(address(usds)));
        vm.revertToState(s0);
        vm.prank(alice);
        vm.expectRevert(abi.encodeWithSelector(StableModule.Slippage.selector, q - 1));
        mod.redeem(address(usds), amt, q, alice);
    }
}
```

#### 3. SDC-1 (low, not reachable at deploy)


- **Property / claim:** P1 ("no call moves reserve into a halted leg's vault or one reading short / that cannot pay") / C2 ("rebalance guards the vault, not only the leg")
- **Files:** `src/peg/StableModule.sol:347`, `:593`, `:705`, `:984`
- **Mechanism (confirmed by the merger in code):** `_snap` reads the adapter only `if (b != 0)` (`:593`). `_sound` requires `s.vault == 0 || s.vaultLiquid != 0` (`:705`), which is vacuously true while nothing is booked. `(l.booked - s.vault) * 1e6 > l.booked` is `0 > 0`. So the guard at `:347` passes. `SET_YIELD`'s apply sets `(l.adapter, l.booked) = (a, 0)` (`:984`).
- **README line relied on (README.md:660-661):** "it never deposits into a vault that holds part of the reserve and releases nothing now". That covers only a vault that holds part of the reserve. A vault holding none (booked 0), or one releasing 1 wei, is not covered.
- **Sequence:** (a) A leg has `booked == 0` (every leg opens at seed 0, or after `SET_YIELD`'s apply, or after booked is emptied), and its vault accepts deposits but releases nothing. Anyone mints, then anyone calls `rebalance`: 30,000 of 40,000 goes into the vault, `liquid()` is 0, and `maxRedeem` falls to 10,042e18 of 40,000 minted, so 75% of the leg's reserve is locked until the vault pays. (b) The Safe's `SET_YIELD` to successor B matures. B stops paying during the 48 h. In one block a stranger calls `applyPending(SET_YIELD|1)` and then `rebalance`: 30,000 goes into B. (c) With booked > 0, a vault releasing 1 wei passes the guard: booked goes from 30,000 to 36,750.
- **reachableAtDeploy:** false. Day 1 lists only sUSDS (USDS leg), whose withdraw does not queue. It is reachable for any vault `SET_YIELD` lists later, by any account ordering apply + rebalance.
- **Fix (item's):** after the deposit, re-snap and require the vault to release what was put in (e.g. `if (s.vaultLiquid < dep) revert Impaired();`), so the guard reads the vault even when booked == 0.
- **Test (ran):** `forge test --match-path test/scratch/SdcDet.t.sol --match-test C2 --fuzz-runs 1000 -vv`
- **Result:** [FAIL: P1/C2: reserve moved into a vault that cannot pay] test_C2_firstDepositIntoVaultThatCannotPay() logs: deposited into a vault releasing 0: 30000e18, adapter.liquid(): 0, idle left: 10000e18, maxRedeem now: 10042e18 | [FAIL: P1/C2: reserve moved into a successor vault that cannot pay] test_C2_maturedSuccessorAppliedThenDepositInSameBlock() logs: deposited into successor releasing 0: 30000e18, successor liquid(): 0 | [FAIL: deposit into a vault releasing 1 wei] test_C2_vaultReleasingOneWeiTakesMore() logs: booked before 30000e18, booked after 36750e18 | [FAIL: deposit into a vault that cannot pay it back: 4145380716279525367043 < 17467773922824880238718] testFuzz_C2_depositLeavesVaultAblePay (runs: 1)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IERC4626} from "@openzeppelin/contracts/interfaces/IERC4626.sol";
import {StableBase, StableViews, TroubleVault} from "../utils/StableKit.sol";
import {StableModule} from "../../src/peg/StableModule.sol";
import {ERC4626Adapter} from "../../src/peg/ERC4626Adapter.sol";

contract SdcDet is StableBase {
    using StableViews for StableModule;

    function setUp() public {
        _setUpStable();
    }

    /// C2 / P1: with nothing booked the vault is never read, so rebalance deposits into a vault that releases nothing.
    function test_C2_firstDepositIntoVaultThatCannotPay() public {
        vault.setGate(0); // the vault accepts deposits but releases nothing now (maxWithdraw 0)
        _mint(alice, address(usds), 40_000e18);
        assertEq(mod.leg(1).booked, 0);
        vm.prank(stranger);
        try mod.rebalance(address(usds)) returns (uint256 inVault) {
            emit log_named_uint("deposited into a vault releasing 0", inVault);
            emit log_named_uint("adapter.liquid()", adapter.liquid());
            emit log_named_uint("idle left", usds.balanceOf(address(mod)));
            emit log_named_uint("maxRedeem now", mod.maxRedeem(address(usds)));
            assertFalse(mod.mintOpen(address(usds)), "minting closed by the deposit");
            revert("P1/C2: reserve moved into a vault that cannot pay");
        } catch (bytes memory e) {
            assertEq(bytes4(e), StableModule.Impaired.selector);
        }
    }

    /// The same through a matured SET_YIELD applied by anyone, then anyone's rebalance, in one block.
    function test_C2_maturedSuccessorAppliedThenDepositInSameBlock() public {
        TroubleVault v2 = new TroubleVault(IERC20(address(usds)));
        usds.mint(address(this), 100_000_000e18);
        usds.approve(address(v2), type(uint256).max);
        v2.deposit(100_000_000e18, address(0xbeef));
        ERC4626Adapter b = new ERC4626Adapter(address(mod), IERC4626(address(v2)));
        _mint(alice, address(usds), 40_000e18);
        mod.rebalance(address(usds));
        _propose(abi.encode(uint8(SET_YIELD | 1), address(b), uint16(7_500), uint16(2_500), uint128(10_000e18), uint16(2_000)));
        _pass(48 hours);
        v2.setGate(0); // the successor stops paying during the 48 h
        vm.startPrank(stranger);
        mod.applyPending(SET_YIELD | 1);
        try mod.rebalance(address(usds)) returns (uint256 inVault) {
            vm.stopPrank();
            emit log_named_uint("deposited into successor releasing 0", inVault);
            emit log_named_uint("successor liquid()", b.liquid());
            revert("P1/C2: reserve moved into a successor vault that cannot pay");
        } catch (bytes memory e) {
            vm.stopPrank();
            assertEq(bytes4(e), StableModule.Impaired.selector);
        }
    }

    /// C2 as written: a vault that releases 1 wei counts as releasing.
    function test_C2_vaultReleasingOneWeiTakesMore() public {
        _mint(alice, address(usds), 40_000e18);
        mod.rebalance(address(usds));
        vault.setGate(1);
        _pass(1 days);
        _mint(bob, address(usds), 9_000e18);
        uint256 b0 = mod.leg(1).booked;
        try mod.rebalance(address(usds)) {
            emit log_named_uint("booked before", b0);
            emit log_named_uint("booked after", mod.leg(1).booked);
            revert("deposit into a vault releasing 1 wei");
        } catch (bytes memory e) {
            assertEq(bytes4(e), StableModule.Impaired.selector);
        }
    }

    /// C2 fuzzed: any first mint, any gate, any delay, any caller: a deposit must leave the vault able to pay it.
    function testFuzz_C2_depositLeavesVaultAblePay(uint256 amt, uint256 gate, uint256 dt, uint256 who) public {
        amt = bound(amt, 14_000e18, 50_000e18);
        gate = bound(gate, 0, 50_000e18);
        address w = [alice, bob, carol, stranger][who % 4];
        vault.setGate(gate);
        _mint(alice, address(usds), amt);
        _pass(bound(dt, 0, 3 days));
        vm.prank(w);
        try mod.rebalance(address(usds)) returns (uint256 inVault) {
            assertGe(adapter.liquid(), inVault, "deposit into a vault that cannot pay it back");
        } catch {}
    }

}
```

#### 4. SRBG-1 (info, not reachable at deploy)


- **Property / claim:** P3, P4 / C1 (a third route that opens minting), C3
- **Files:** `src/peg/StableModule.sol:988`, `:991`, `:627`, `:633`, `:690`
- **Mechanism (confirmed by the merger in code):** the class-4 (`SET_BAND`) apply at `:988-993` writes only `feed, maxAge, bandBps, reopenDelay, feedDec`. It touches neither `bandClosed` nor `goodSince`, so `_price` then walks only the new feed's rounds.
- **Sequence:** (1) The Safe proposes `SET_BAND|1` to a new feed nf (48 h). (2) The leg's current feed prints 0 (or 0.97), then 1.00 an hour later. Nobody pokes, so `bandClosed` stays false and `mint` reverts `OutOfBand` because the walk still sees the 0 round. (3) Anyone applies `SET_BAND|1`: `mintOpen` becomes true in that block, 1 h after the 0 round, with `reopenDelay` 6 h.
- **Bound (item's):** money is at risk only if the new feed does not show the same event, minting at min($1, new answer) up to the daily bucket. A poke before the apply closes the band, and `SET_BAND` keeps it closed (C3 holds).
- **Fix (item's):** when the feed changes in `SET_BAND`'s apply, set `(bandClosed, goodSince) = (true, 0)`, or require the old feed's walk to pass at apply.
- **Test (ran):** `true` (item's run line, from its forge field: `forge test --offline --match-path test/scratch/RelistBandGov.t.sol`, forge 1.8.3, solc 0.8.38 via_ir)
- **Result:** [FAIL: P3: a <=0 round 1 h ago (delay 6 h) no longer holds minting] test_P3_setBandToANewFeedDropsTheOldFeedsZeroRound() (gas: 1142726). Same route with an out-of-band 0.97 old round: test_C1_otherRoutesOpenMinting asserts mintOpen true after the apply [PASS].

```solidity
// test/scratch/RelistBandGov.t.sol, contract RelistBandGovTest is StableBase (test/utils/StableKit.sol), setUp(){ _setUpStable(); USDS = address(usds); }
    /// minting in the same block: the old feed's history is no longer read and nothing recorded it.
    function test_P3_setBandToANewFeedDropsTheOldFeedsZeroRound() public {
        MockLiveAggregator nf = new MockLiveAggregator(8, 1e8);
        _propose(abi.encode(SET_BAND | 1, address(nf), uint32(25 hours), uint16(100), uint32(6 hours), bytes4(0)));
        _pass(40 hours);
        nf.push(1e8);
        usdsFeed.push(1e8);
        _pass(7 hours);
        usdsFeed.push(0); // the leg's feed answers 0
        _pass(1 hours);
        usdsFeed.push(1e8);
        assertFalse(mod.mintOpen(USDS), "held on the old feed");
        vm.prank(stranger);
        mod.applyPending(SET_BAND | 1);
        assertFalse(mod.mintOpen(USDS), "P3: a <=0 round 1 h ago (delay 6 h) no longer holds minting");
    }
```

---

### 2.3 From merge-03

> Test source in this merge: cut at ~500 chars in merge-03 (not re-runnable).

#### 1. [low] HPL-F1: NHI leaf (mat) moves two caps in one direction inside one maxAge: 0.85 -> 0.5667, mat 1.7 -> 2.0 between reads 86,399 s apart


- **item:** house-pricer-liquidation  **severity:** low  **reachableAtDeploy:** true  **status:** test ran
- **property / claim:** P4 (and the SwarmNhiFeed's own 'ONE CAP PER WINDOW OF TIME, NOT PER EPOCH' rule, src/house/feeds/SwarmFeeds.sol:97-100) / C3
- **files:** `src/house/feeds/SwarmFeed.sol:584`, `src/house/feeds/SwarmFeed.sol:739`, `src/house/feeds/SwarmFeed.sol:740`, `src/house/feeds/SwarmFeeds.sol:97`, `src/house/Pricer.sol:93`
- **sequence:** NHI held at v0=0.590278 for >1 day. T: attest 1e24 -> epoch E1 opens, stored v0*1.2, _movedAt=T. T+1d (exactly maxAge after the move, so _carryNow()=0 at SwarmFeed.sol:584 because it uses >=): attest 1e24 -> E2 opens at v0*1.2, no carry, stored v0*1.44=0.8500003 (mat 1.7). T+1d+2: attest 1 -> inside E2 the range rule lets it fall to hi*0.8=0.68. T+2d: attest 1 -> E3 opens at 0.68 with carry = E2's anchor v0*1.2=0.7083, lower edge max(0.68*0.8, 0.7083*0.8)=0.5667 (mat 2.0). The value 0.85 was held at T+1d+1; 0.5667  […]
- **expected:** Per SwarmFeeds.sol:97 'ONE CAP PER WINDOW OF TIME': any two NHI values held less than maxAge apart are within one cap (20%) of each other, so mat moves at most one cap's worth inside a day.
- **actual:** Two values held 86,399 s apart differ by -33.3% (and +44% upward). The code bounds each window to one cap around SOME earlier value X (spread X*0.8..X*1.2), i.e. two caps pairwise, and the carry is skipped for an epoch opened exactly maxAge after the last move (>= at SwarmFeed.sol:584). Who can do it: the swarm attester key (or a wrong majority) signing within each per-epoch cap; README:1186 bounds a wrong NHI 'by its feed's per-epoch cap and lif […]
- **fix (item's proposal):** Bound against the whole previous window, not one anchor: keep the min and max of values held in the last maxAge (or the previous epoch's range) and clamp a new value into [max_prev*(1-c), min_prev*(1+c)]; and make the carry condition `block.timestamp - _movedAt <= maxAge` (include the edge). Or state the true bound ((1-c)^2 down / (1+c)^2 up per window of maxAge) in SwarmFeeds.sol:97 and the W5 te […]
- **test ran:** true
- **result:** [FAIL: moved more than one cap inside one maxAge: 566666880000000000 < 680000256000000000] test_F1_twoCapsDownInsideMaxAge() (gas: 669982) -- both mat asserts (1.7e18 then 2e18) passed before it. [FAIL: two values < maxAge apart more than one cap apart: 576000000000320002 < 663552000000368640; counterexample: args=[500000, 15866]] testFuzz_P4_pairwiseWithinOneCapUnderMaxAge.

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

##### 1b. Same root cause, from house-swarmfeed: F1: One attestation (and one second) can put the feed two caps from a value a consumer held: no per-window bound on the price/spot/seat/depth leaves


- **item:** house-swarmfeed  **severity:** low  **reachableAtDeploy:** true  **status:** test ran
- **property / claim:** P1 (measured from any value held in the window) and P3 (never two caps from what it held while every step is within the cap of its reference) / P1,P3
- **files:** `src/house/feeds/SwarmFeed.sol:583-587`, `src/house/feeds/SwarmFeed.sol:597-608`, `src/house/feeds/SwarmFeed.sol:723-757`, `src/house/feeds/SwarmFeeds.sol:83-107`
- **sequence:** c=2000, maxAge=3600. t0: first value 1.0 (epoch 1 opens, anchor 1.0). t0+maxAge-1: target 1.2 -> stored 1.2 (in cap). t0+maxAge: epoch 2 opens anchored at stored 1.2, target 3.0 -> stored 1.44. A consumer that held 1.0 one second earlier reads 1.44 (+44%). After a >=maxAge+1h silence on a leaf with the 2x stale base (spot, seat legs, depth; the price and NHI leaves override _staleMultiple to 1): 1.0 -> 1.4 (wide step) -> 1.68 (same epoch, one cap from anchor) -> 2.016 at the next epoch's first second = +101.6% with […]
- **expected:** <= 1.2 x held (one cap) for every single attestation relative to any value held in the preceding window
- **actual:** 1.44e18 from 1.0e18 held 1 s earlier; 2.016e18 after a silence. The code comment (SwarmFeed.sol:61-65) states this bound as (1+c)^2-1 / (1+2c)(1+c)^2-1, so it is written, but it is not in README known issues and contradicts the sheet's P1/P3 wording.
- **fix (item's proposal):** Carry the previous anchor on every leaf (_carriesAnchor true, as NHI), or replace epochs with a time-based slew bucket (see C4). Otherwise change P1/P3 to the (1+c)^2 statement and size consumer margins on it.
- **test ran:** RAN locally (no fork), forge 1.8.3 (no --use solar); solc 0.8.38 from local svm, via_ir off, mini project (feeds only); harness H/H1 call internal _accept(target, now) = submitAttestation after the checks; relayer=self
- **result:** [FAIL: P3: value two caps from one held 1 second earlier: 1440000000000000000 > 1200000000000000000] test_P3_twoCapsAcrossEpochBoundary; [FAIL: value two caps+ from held within one lifetime: 2016000000000000000 > 1200000000000000000] test_P3_afterSilence

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 2. [low] F2: P2 (honest price re-accepted within two epochs after any push sequence) fails: a relayer landing first in each epoch slows an honest reversal to 0.96x per epoch


- **item:** house-swarmfeed  **severity:** low  **reachableAtDeploy:** true  **status:** test ran
- **property / claim:** P2 / P2
- **files:** `src/house/feeds/SwarmFeed.sol:559-567`, `src/house/feeds/SwarmFeed.sol:753-755`
- **sequence:** Stored 1.0, honest level 0.5, c=20%. Each epoch (spaced maxAge): first relay is a target 5.0 (a pushed level, attested honestly, or any in-cap attester value) -> stored +20%; then the honest 0.5 relays, but _clampRange floors it at high x (1-c) = 1.2 x 0.8 = 0.96 x anchor. Net 0.96x per epoch. After 4 epochs stored = 0.849 (honest-only reaches 0.41 < 0.5 in 4); about 17 epochs are needed to reach 0.5.
- **expected:** honest 0.5 reached (or the stored value within one cap of it) in a bounded, short number of epochs; no sequence of earlier attestations can slow it
- **actual:** 0.849346e18 after 4 epochs. The residual is written in SwarmFeed.sol:83-89 (0.96x per epoch) but is not in the README and contradicts the sheet's P2 and the in-code P2 ('no lock-out: no sequence of earlier attestations can ... move the value away from its target').
- **fix (item's proposal):** Drop the range clamp (it is what gives a first relayer the lever) and rely on the carry/slew bucket in C4; or let a later attestation with a higher issuedAt/toBlock re-clamp from the epoch anchor only when it is in the direction of the last target.
- **test ran:** RAN locally, forge 1.8.3 (no --use solar); solc 0.8.38 from local svm, via_ir off, mini project (feeds only); harness H/H1 call internal _accept(target, now) = submitAttestation after the checks; relayer=self
- **result:** [FAIL: P2: honest price not reached in 2-4 epochs: 849346560000000000 > 600000000000000000] test_P2_firstRelayerSlowsHonest()

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 3. [low] F2: P2 as framed does not hold: honestly attested pushed reads + one pushed proof put sIMD low at 0.64 x market, not within skew (5%)


- **item:** house-proven-pool-feeds  **severity:** low  **reachableAtDeploy:** true  **status:** test ran
- **property / claim:** P2 / C2
- **files:** `src/house/Pricer.sol:75`, `src/house/Pricer.sol:115`, `src/house/Pricer.sol:116`, `script/house/DeployConfig.sol:659`, `script/house/DeployConfig.sol:480`, `README.md:1525`
- **sequence:** Same epoch, no key: (1) the median leaf holds the market M0 (epoch anchor). (2) An honest panel attests a window of pushed pool reads at P < 0.8 M0: the leaf stores clamp(P) = 0.8 M0, attested() = P, converged() false. (3) One pushed proof puts the proven spot at P. Pricer: legs disagree, spot proven, so the twin rule runs: low = max(P, min(m, max(att, m(1-TWIN_STEP)))) = 0.8 x 0.8 M0.
- **expected:** Sheet P2: a wrong median cannot push low below the market by more than skew (sIMD skew 0.05e18, DeployConfig:659), by any coalition of honestly attested pushed reads + one pushed proof, no key.
- **actual:** low / market = 0.640000 for every pushed price in [1%, 64%] of M0 (fuzz, 2000 runs). The bound in code is (1 - TWIN_STEP)^2 = 0.64 at the first delivery (TWIN_STEP 0.2e18, Pricer:75; the clamped median itself moves one cap). It is documented in README:1525 ('Honest attestations of PUSHED pool reads plus one pushed proof, with no key, move `low` one allowance below the stored median at once'), a known-issue line the sheet does NOT name (it names R […]
- **fix (item's proposal):** Either restate P2 as 'low >= held median x (1 - c)^2 per epoch' (what the code and README:1525 give), or, to meet skew, set TWIN_STEP = skew (the twin then leads the median by at most skew under the stored value, and by (1-c)(1-skew) under the held one).
- **test ran:** RAN: forge 1.8.3, solc 0.8.26 via_ir, scratch copy (see forge field), fuzz runs 2000
- **result:** [FAIL: P2: low pushed below market by more than skew: 7680000000000000000 < 11400000000000000000; counterexample: args=[5000000000000000000000]] testFuzz_P2_lowBelowMarketBySkew(uint256); log: low / market: 0.640000000000000000

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 4. [low] HS-1: Auction clock counts a SeatFeed==0 stretch that starts and ends between two ticks inside the old median window as priced time: the sale reaches its 70% floor while no take could settle


- **item:** house-seats  **severity:** low  **reachableAtDeploy:** true  **status:** test ran
- **property / claim:** P2 / P2 (README:1313 'also stopped while SeatFeed reads 0')
- **files:** `src/house/seats/SeatJoin.sol:496`, `src/house/seats/SeatJoin.sol:501`, `src/house/seats/SeatJoin.sol:512`, `src/house/seats/SeatJoin.sol:526`, `src/house/feeds/SeatFeed.sol:144`, `src/house/feeds/SeatFeed.sol:285`
- **sequence:** Auction opens at T0 (figure 1). T0+1h: a median attestation with figure 0 lands and is poked (1->0 passes the 20% cap): SeatFeed reads 0, Pricer.priced=false, Liquidator.settle reverts NotPriced. Nobody ticks. T0+6h: an attestation with figure 1 (0->1 passes the +25%+1 cap) lands. _elapsed: v!=0 now, zeroAtTick false, opened(T0+6h) <= attestedAt+26h, so [lastTick, now) is counted whole. A taker relays/waits for the lifting attestation and takes at the floor in the same block.
- **expected:** elapsed <= priced seconds (3600 s); price > 0.7 x start
- **actual:** elapsed 21600 s; price 2100e18 = 70% floor of 3000e18 after only 1 h in which a take could settle
- **fix (item's proposal):** Slow-never-fast for zeros: when a newer median attestation landed since lastTick (newAt != a.attestedAt), count priced time only from `opened` (the newest arrival) on, not from lastTick through the old window; or have the median leaf's accept path call a SeatFeed/SeatJoin checkpoint so every 0/non-0 transition is recorded on chain. README:1313 should state the residual (today only the SeatJoin Nat […]
- **test ran:** forge 1.8.3 (cae51ad), solc 0.8.38 binary (binaries.soliditylang.org) via --use; forge test --use solc-0.8.38 --match-path test/scratch/<file> --match-contract HouseSeats --fuzz-runs 512
- **result:** [FAIL: the clock counted the zero stretch as priced time: 21600 > 3600; args=[zeroAt->1, zeroLen->5]] testFuzz_zeroStretchBetweenTicksCounted. Logs: priced seconds (truth): 3600; elapsed counted: 21600; price (start 3000e18): 2100000000000000000000

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 5. [low] HS-2: SeatFeed fall cap is bypassed after an unpoked rise: the next attestation is capped against the older recorded value, so the accepted median can fall 50% (bounded only by the leaf's own cap) in one new attestation


- **item:** house-seats  **severity:** low  **reachableAtDeploy:** true  **status:** test ran
- **property / claim:** C3 / C3; SeatFeed NatSpec :57-58 'so an unpoked fall is capped harder (the leg falls slower), never looser'
- **files:** `src/house/feeds/SeatFeed.sol:134`, `src/house/feeds/SeatFeed.sol:138`, `src/house/feeds/SeatFeed.sol:179`, `src/house/seats/SeatJoin.sol:410`
- **sequence:** Recorded state raw=base=1e18. Block n: attestation A1=2e18 (honest rally or wash pump within the leaf cap) is relayed; acceptedMedian=2e18 (rises pass 1:1), positions are valued/opened at it. Block n+1, ordered by a builder ahead of the keeper's poke: A2=1e18 relayed. acceptedMedian = _capped(A2, _capped(c.raw=1e18, c.base)) = 1e18.
- **expected:** >= 0.8 x 2e18 = 1.6e18 (20% per new attestation)
- **actual:** 1e18 (-50% in one new attestation); liquidations and the auction start (medianUsd) read it
- **fix (item's proposal):** Record every attestation atomically: the seat median leaf's accept path calls SeatFeed.poke() (or SeatFeed stores the live accepted value whenever it is read in a state-changing path: Liquidator/Ledger/SeatJoin.open), or cap against max(capped(c.raw,c.base), the live accepted value at the time the newer attestation replaced it) by having the leaf expose the previous value.
- **test ran:** forge 1.8.3 (cae51ad), solc 0.8.38 binary (binaries.soliditylang.org) via --use; forge test --use solc-0.8.38 --match-path test/scratch/<file> --match-contract HouseSeats --fuzz-runs 512
- **result:** [FAIL: accepted median fell more than 20% in one new attestation: 1000000000000000000 < 1600000000000000000] test_unpokedRiseThenFallBypassesCap() (gas: 124983). Logs: accepted after A1: 2e18; accepted after A2: 1e18

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 6. [low] HEFL-1: Any landed report of a type with bad debt (including the liquidation's own same-tx report, when no FirstLossOwed wait ever happened) moves the global owedEndedAt and revives every lapsed withdrawal request for CLAIM_WINDOW


- **item:** house-edge-first-loss  **severity:** low  **reachableAtDeploy:** true  **status:** UNVERIFIED (test not run)
- **property / claim:** P3 (claim-window gate of the first-loss wait); C3 / C3: 'A zero-loss report no longer extends a claim window: find another call that does.' Found: Liquidator.bite/settle -> _cover -> Ledger.reportLoss -> Treasury.coverBadDebt -> Backstop.coverBadDebt with bad != 0.
- **files:** `src/house/backstop/Backstop.sol:638`, `src/house/backstop/Backstop.sol:517`, `src/house/backstop/Backstop.sol:518`, `src/house/Liquidator.sol:216`, `src/house/Ledger.sol:402`
- **sequence:** 1) carol requests withdraw of all shares; 2) she lets it lapse (at+QUEUE+CLAIM_WINDOW passes; withdraw reverts Expired); 3) any edge-type liquidation that books bad debt (any size, any type of the sleeve) reports in the same tx: Backstop.coverBadDebt reads bad != 0 on entry and sets owedEndedAt = now although owedBadDebt() was never non-zero at any block; 4) withdraw: ended >= r.at+QUEUE and ended+CLAIM_WINDOW > end, so end = now+2d: carol exits with no new 7-day queue. owedEndedAt is one global slot, so one report […]
- **expected:** Per the FR1 comment at Backstop.sol:634-637 ('a zero-loss report ... ended no wait, so it never extends a matured request's window or revives a lapsed one') and README:729 ('a request that matured during the wait stays claimable for 2 days after the report lands'): only a request that was blocked by a real FirstLossOwed wait gets a window from the  […]
- **actual:** The gate is 'this type had bad debt booked on entry', not 'a wait happened'. A report that lands in the very transaction that booked the loss ended no wait, yet revives lapsed requests (weeks old) for 2 days: a standing option for lapsed requesters to skip the 7-day queue after any bad-debt liquidation, i.e. exactly when the next loss is likeliest.
- **fix (item's proposal):** Record when a wait began: e.g. in Backstop.withdraw, on FirstLossOwed revert is not storable, so instead store waitStartedAt = block.timestamp the first time owedBadDebt() != 0 is observed by a liquidation that could not report (Liquidator: when the try reportLoss fails, call backstop.noteWait()), and in withdraw extend only if waitStartedAt != 0 && ended >= waitStartedAt && r.at + QUEUE + CLAIM_W […]
- **test ran:** false
- **result:** NOT RUN: forge 1.8.3 (cae51ad) on this machine is older than 1.9 (no --use solar); foundry.toml and every source pin solc 0.8.38, not installed (only 0.8.26-0.8.30). Reasoned from code per the brief. Expected by reading: assertFalse fails (withdraw succeeds) because Backstop.sol:638 sets owedEndedAt inside the liquidation's own report and Backstop.sol:518 extends end to owedEndedAt+2d.

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 7. [low] HEFL-2: A FirstLossOwed wait on a priced held token turns into a permanent skip once its median (or NHI) leg goes stale: the in-kind first loss passes to the Treasury and the hub for good


- **item:** house-edge-first-loss  **severity:** low  **reachableAtDeploy:** true  **status:** UNVERIFIED (test not run)
- **property / claim:** P1 / C1: show pusher + prover (or a report held until a leg is stale) reach the skip.
- **files:** `src/house/backstop/Backstop.sol:662`, `src/house/backstop/Backstop.sol:663`, `src/house/backstop/PricerOracle.sol:55`, `src/house/Pricer.sol:87`, `src/house/Pricer.sol:92`, `src/house/Pricer.sol:96`
- **sequence:** 1) edge-type liquidation books bad debt while a pool pusher + prover holds a proven spot one leg above median*(1+skew): PricerOracle.priceOf -> (low!=0, ok=false), the in-kind loop reverts FirstLossOwed, Treasury reverts EdgeCoverFailed, Liquidator's try swallows it: bad debt stays booked (README:729, as written); 2) the stranger re-pushes to keep the legs apart (README: 'at the manipulation cost each time'); 3) the median leg (ProductFeed of swarm IMD/ETH x Chainlink ETH/USD for sIMD) or the NHI leg turns stale (C […]
- **expected:** README:729: for a token whose type is priced 'the first loss is paid or waits, never skipped'; P1: 'never skipped while a HELD token's type is priced'.
- **actual:** The wait does not keep the obligation: it only defers the moment the price is read. Whoever can hold the wait until a leg stalls converts it into the skip README:738 allows only for tokens 'with no price'. Worse than written: neither README:729 nor README:738 says a priced-and-refused token can be made skippable by holding the wait across a feed stall.
- **fix (item's proposal):** Make the obligation survive the read: when the in-kind leg cannot pay (refused OR stale/unpriced while the type is configured), record owedInKind += rest instead of skipping or reverting, keep withdrawals/conversions locked on owedInKind != 0, and let anyone settle it later at a good price (see C6). At minimum: treat low==0 from a configured, non-retired type like a refusal (revert FirstLossOwed)  […]
- **test ran:** false
- **result:** NOT RUN: forge 1.8.3 (cae51ad) on this machine is older than 1.9 (no --use solar); foundry.toml and every source pin solc 0.8.38, not installed (only 0.8.26-0.8.30). Reasoned from code per the brief. Expected by reading: assertLt fails (coll unchanged) since Backstop.sol:663 continues on low==0 and Ledger._report clears the bad debt.

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 8. [low] F1: One signed future-dated window locks a remote leaf out of honest windows for up to days: the wave-3 cap limits clockBlock but lastToBlock takes the uncapped toBlock


- **item:** house-proven-pool-feeds  **severity:** low  **reachableAtDeploy:** false  **status:** test ran
- **property / claim:** P3 / C4
- **files:** `src/house/feeds/SwarmFeed.sol:437`, `src/house/feeds/SwarmFeed.sol:452`, `src/house/feeds/SwarmFeed.sol:474`, `src/house/feeds/SwarmFeed.sol:488`, `README.md:1355`
- **sequence:** Remote leaf (data chain 1, consumer chain with no block clock, e.g. Base 8453). First value relayed by the deployer at (b0,t0). After the feed has run N days, the attester key signs ONE window with toBlock = most = originBlock + (issuedAt-originAt)/12 + PARENT_SLACK (accepted: _tickClock:474 only refuses toBlock > most). Line 488 caps clockBlock at projected+300, but line 452 stores lastToBlock = toBlock; every honest window with toBlock <= lastToBlock reverts WindowNotAdvancing (:437) until the real Ethereum head  […]
- **expected:** P3: a remote clock never outruns the head; the wave-3 note (SwarmFeed.sol:484-487) says one window moves the clock at most PARENT_SLACK past the projection, so honest windows keep landing. README:1355 states only 'k validly signed, future-dated windows can still step a remote feed's clock k x PARENT_SLACK (bounded by the slow projection's most)'.
- **actual:** The clock is capped (assert holds) but the window order is not: with 1% of slots missed, honest windows are refused for 4,800 s at a 1-day-old feed (> maxAge 1 h, the leaf goes stale) and 322,200 s (~3.7 days) at 365 days. That is one window, not k, and a lock-out that grows with the feed's age, so it is worse than README:1355 says. The leaf reads stale for that long, so a type priced by it is unpriced: no liquidation, no borrowing.
- **fix (item's proposal):** Cap the window order the same way as the clock: refuse toBlock > projectedHead(issuedAt) + PARENT_SLACK once clockAt != 0 (instead of the origin bound), or store lastToBlock = min(toBlock, clockBlock) and compare honest windows against that.
- **test ran:** RAN: forge 1.8.3, solc 0.8.26 via_ir, scratch copy (see forge field), fuzz runs 2000
- **result:** [FAIL: remote leaf locked out past maxAge by one future-dated window: 48300 > 3600] testFuzz_P3_remoteFutureWindowLocksOut(uint256) (first run; the age was not logged then). A later fuzz run shrank to feed age (days): 1 with honest windows refused for (s): 4800. [FAIL: remote leaf locked out past maxAge by one future-dated window: 322200 > 3600] test_P3_age365() (feed age (days): 365, honest windows refused for (s): 322200). The asserts 'clock capped (wave-3 fix holds)' and 'lastToBlock is NOT capped' passed before the failure.

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 9. [low] HS-3: A reward the seat's account earned under the borrower but not yet claimed reaches the auction buyer: take, re-deposit the same tokenId (same deterministic account), claim; credited to the buyer


- **item:** house-seats  **severity:** low  **reachableAtDeploy:** false  **status:** test ran
- **property / claim:** C4/P3 / C4
- **files:** `src/house/seats/SeatJoin.sol:566`, `src/house/seats/SeatJoin.sol:288`, `src/house/seats/SeatJoin.sol:313`, `src/house/seats/SeatJoin.sol:689`, `src/house/seats/SeatAccount.sol:186`
- **sequence:** Claim rule for the distributor set (SET_SEAT_CLAIM). alice pledges seat 1; the distributor owes 100 IMD to accountOf(1). Position unhealthy, liquidate opens the auction. bob in one bundle: take (NFT to bob, holderOf deleted, lastHolder=alice), deposit(1) (same Clones address, holderOf=bob), SeatAccount.claim(dist, claim(acct,IMD,100), [IMD]) -> onRewards credits holderOf=bob. Same with takeFloor (Treasury becomes holder) and the Treasury's later transfer.
- **expected:** owed[1][IMD][alice] == 100e18 (earned during her tenure)
- **actual:** owed[1][IMD][alice] == 0; owed[1][IMD][bob] == 100e18
- **fix (item's proposal):** Make the buyer unable to inherit pre-sale arrivals: on deposit of a tokenId whose account already exists, keep crediting lastHolder for a claim window (e.g. arrivals reported before the new holder's first `sync` after `depositedAt + window`), or key accounts by (tokenId, custody epoch) so a re-deposit gets a fresh account; and document it in README Known issues (today only the SeatJoin NatSpec :68 […]
- **test ran:** forge 1.8.3 (cae51ad), solc 0.8.38 binary (binaries.soliditylang.org) via --use; forge test --use solc-0.8.38 --match-path test/scratch/<file> --match-contract HouseSeats --fuzz-runs 512
- **result:** [FAIL: the pending claim reached the buyer: 0 != 100000000000000000000] test_C4_pendingClaimReachesBuyer() (gas: 4378130). Logs: owed to bob (buyer): 100e18; owed to alice (earner): 0

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 10. [info] HPL-F2: setGenesisDepthRule bounds otherLines but not the posted depth: with no ImdDepth a large depth makes depthLine()/depthRule() panic, so risk(depthIlk), lowerLine/lowerDepthLine/lowerDepthK revert until postLowerDepth


- **item:** house-pricer-liquidation  **severity:** info  **reachableAtDeploy:** false  **status:** test ran
- **property / claim:** P2 / C2 / C2
- **files:** `src/house/Parameters.sol:99`, `src/house/Parameters.sol:100`, `src/house/ParametersBase.sol:477`, `src/house/ParametersBase.sol:480`, `src/house/ParametersRules.sol:317`
- **sequence:** Deployer (an attacker until sealed) calls setGenesisDepthRule(SIMD, k=1e18, depth=2**200, 0, 0) before setGenesisImdDepth (or on a chain with no ImdDepth). depthIMD() returns depthCap; room = depthK * depthIMD() overflows -> Panic in depthLine(), depthRule(), Parameters.risk(SIMD) (every line check), and in _flagDepth inside lowerLine(SIMD,..)/lowerDepthLine/lowerDepthK. The same unbounded value can arrive by SET_DEPTH (validate only decodes it, ParametersRules.sol:317 stores any value; then its own _flagDepth pani […]
- **expected:** The FR5 comment at Parameters.sol:97-98 says a wrong genesis value cannot make depthLine() and the applies panic.
- **actual:** otherLines is bounded, depth is not; depthLine() panics (test). Only borrowing on the depth type and the instant lowers fail (no funds move; liquidation reads storedRisk). The governor's postLowerDepth restores it at once. In the shipped house order (_stageDepth before setGenesisDepthRule, StageHouse.sol:105-107) depthIMD = min(measured, cap), so not reachable with the shipped script.
- **fix (item's proposal):** In setGenesisDepthRule and SET_DEPTH validate depth <= type(uint128).max (as otherLines).
- **test ran:** true
- **result:** [PASS] test_C2_genesisDepthUnbounded() (gas: 346481): the OutOfBounds on otherLines=2^128, then the depthLine()/risk()/lowerLine panics, then recovery by postLowerDepth, all as asserted.

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

#### 11. [info] F3: FeedTraits.attesterFree treats 'answers no converged()' as attester-free, but the core composites src/feeds/ProductFeed.sol and src/feeds/RateFeed.sol answer no trait: a house ProductFeed over a core composite of a swarm leaf reads proven and converged


- **item:** house-proven-pool-feeds  **severity:** info  **reachableAtDeploy:** false  **status:** test ran
- **property / claim:** P1 / C1
- **files:** `src/house/feeds/FeedTraits.sol:59`, `src/house/feeds/ProductFeed.sol:46`, `src/house/feeds/RateFeed.sol:116`, `src/feeds/ProductFeed.sol:10`, `src/feeds/RateFeed.sol:1`
- **sequence:** Graph: house ProductFeed(ProvenPoolPrice, core ProductFeed(SwarmPriceFeed, ETH/USD)). The swarm leaf is clamped (converged false). attesterFree(core ProductFeed) = !answered(converged) = true, so house ProductFeed.proven() = true and converged() = true.
- **expected:** P1: a composite reports proven only with an attester-free other input, on every implementation. FeedTraits.sol's own note: 'every swarm leaf answers it, and so does every composite, whatever is below it'.
- **actual:** proven() returns true with a clamped attester in the other input (W4 C5 class, here via a non-trait composite). Not reachable at deploy: the house graph builds only src/house/feeds composites (StageFeeds.sol:6-9), DeployBase._attesterFreeAtDeploy mirrors the rule, and the core is Chainlink-only on day 1 (README Day 1). It needs a Safe re-point of a house spot to such a graph; Parameters/ParametersRules do not check traits at re-point (grep proven […]
- **fix (item's proposal):** Make attester-freedom a positive trait: attesterFree(f) = proven(f) || f answers attesterFree() == true (Chainlink, LivePoolPrice, ProvenPoolPrice, the vault adapters), default NOT free; or give src/feeds composites converged()/proven() pass-throughs.
- **test ran:** RAN: forge 1.8.3, solc 0.8.26 via_ir, scratch copy (see forge field), fuzz runs 2000
- **result:** [FAIL: P1: proven with an attester (clamped swarm leaf) in the other input] test_P1_coreCompositeHidesAttester() (gas: 4052797)

`⟨test fragment dropped by this write-up: merge-03 holds only its first 570 characters, cut by the merge, not runnable⟩`

### 2.4 From merge-04

> Test source in this merge: full.

(The merge's own summary table is omitted here: §1 replaces it.)
The rest of this section copies each finding from its item result.

#### 1. BIA-F1 (medium): an endpoint act in the Safe's incident batch can be reverted by a stranger

- **Item:** bridge-incident-acts.
- **Property:** P1.
- **Claim:** C1 ("No other") is refuted.
- **Files:**
  - `src/bridge/ImdBridge.sol:981-1001`, `:986`, `:994`, `:996`, `:999`, `:693-697`
  - `src/Governed.sol:44-50`
- **Sequence:**
  1. Compromised DVNs verify forged packets A (nonce n) and B (n+1) on the 4663 path from Ethereum.
  2. The Safe signs a MultiSend [pause(HOME), propose(ENDPOINT_NILIFY(HOME, peer, n, hash(A)))]. The propose is valid when signed.
  3. Before the batch lands, anyone executes A through EndpointV2.lzReceive. This is permissionless, and the path is still open. Executing A clears the stored hash, so `cur != h` and `_check` reverts InfeasibleEndpointAct at :994.
     - The DVNs can get the same revert by verifying another payload over nonce n.
     - For ENDPOINT_SKIP(next), they verify at `next`: inboundNonce moves and :986 reverts.
     - BURN fails the same way at :994/:999.
  4. The whole MultiSend reverts, so the path stays open.
  5. The forger executes B and every other verified forged packet. These mint at once within the instant allowance (fuzz: 3,000 imdUSD each). The rest queue until the Safe re-signs a batch without the endpoint act.
- **Expected:** the batch lands whatever a stranger ran first (P1). An infeasible endpoint act should be a no-op, as hold, cancelClaim, cancel, RELEASE(0), UNCANCEL and UNPAUSE already are.
- **Actual:** `testFuzz_P1_endpointActBatchLands` fails for both routes (execute and DVN verify) and for SKIP. The batch returns false and `paused(HOME)` stays false. Control: with no stranger in front, both batches land (`test_control_noStranger` PASS).
- **Fix:**
  - In `_check`, stop rejecting ENDPOINT_SKIP/NILIFY/BURN on endpoint state (`cur != h`, the lazy and inbound nonces) at propose.
  - In `_apply`, re-read that state and make an infeasible item a no-op: skip the endpoint call, but for NILIFY/BURN still set `voided[h] = true`, which can only tighten.
  - Keep the PathOpen checks: the batch's own pause satisfies them.
- **Merge check:** `:994 if (cur != h) revert InfeasibleEndpointAct();` and `:986` (nonce vs `inboundNonce + 1`) are present at the commit. `Governed.propose` runs `_validate` (`Governed.sol:46`).
- **Test:** ran with forge 1.8.3 `--use solar`, fuzz runs 1000. Result: `[FAIL: P1: incident batch reverted by a stranger; args=[75, true]] testFuzz_P1_endpointActBatchLands(uint8,bool) (runs: 0, μ: 0, ~: 0) | [FAIL: P1: incident batch reverted by a stranger; args=[9, false]] testFuzz_P1_endpointActBatchLands(uint8,bool) (runs: 0, μ: 0, ~: 0) | [FAIL: P1: incident batch reverted by a stranger] test_skipVariantFails() (gas: 674445) | [PASS] test_control_noStranger() (gas: 811524) | [PASS] testFuzz_F1_nilifyBatchRevertedByStranger(uint8) (runs: 1000, μ: 1051823, ~: 1070676) (the loss test asserts the defect: B mints at once after the reverted batch)`

```solidity
// test/scratch/BIAProp.t.sol (imports: ../utils/W5Bridge.sol = repo harness: MockLzEndpoint with EndpointV2 channel rules, two ImdBridges, both paths open at launch values C 10,000/day, D 12 h, B 100,000)
/// Safe MultiSend stand-in (etched at the governor address): all calls or none.
contract Batcher {
    function exec(address t, bytes[] calldata calls) external {
        for (uint256 i; i < calls.length; ++i) {
            (bool ok, bytes memory r) = t.call(calls[i]);
            if (!ok) assembly { revert(add(r, 32), mload(r)) }
        }
    }
}

/// P1: no stranger's transaction makes the Safe's incident batch revert.
contract BIAPropTest is W5Bridge {
    function setUp() public {
        _setUpW5();
        vm.etch(safe, address(new Batcher()).code); // Safe MultiSend: all or nothing
    }

    function _run(bytes[] memory c) internal returns (bool ok) {
        (ok,) = safe.call(abi.encodeCall(Batcher.exec, (address(rh), c)));
    }

    function _p(bytes memory payload) internal pure returns (bytes memory) {
        return abi.encodeWithSignature("propose(bytes)", payload);
    }

    /// [pause, propose(ENDPOINT_NILIFY(n,h))] / [pause, propose(ENDPOINT_SKIP(next))]; stranger in front:
    /// who 0 executes the forged packet (lzReceive), 1 compromised DVNs verify over its nonce.
    function testFuzz_P1_endpointActBatchLands(uint8 who, bool skip) public {
        who = uint8(bound(who, 0, 1));
        bytes32 snd = _b32(address(home));
        uint64 next = rhEp.inboundNonce(address(rh), HOME, snd) + 1;
        uint256 a = _forge(3_000e18);
        bytes memory act = skip ? abi.encode(uint8(8), HOME, snd, next + 1) : abi.encode(uint8(9), HOME, snd, next, homeEp.payloadHashOf(a));
        if (skip) homeEp.forgeAt(RH, _b32(address(rh)), snd, _msg(attacker, 50e18), next + 1); // DVNs verify the skipped nonce
        else if (who == 0) homeEp.deliver(a);
        else homeEp.forgeAt(RH, _b32(address(rh)), snd, _msg(attacker, 50e18), next);
        bytes[] memory c = new bytes[](2);
        (c[0], c[1]) = (abi.encodeCall(rh.pause, (HOME)), _p(act));
        assertTrue(_run(c), "P1: incident batch reverted by a stranger");
        assertTrue(rh.paused(HOME));
    }
    function test_skipVariantFails() public {
        testFuzz_P1_endpointActBatchLands(0, true);
    }
    function test_control_noStranger() public {
        bytes32 snd = _b32(address(home));
        uint64 next = rhEp.inboundNonce(address(rh), HOME, snd) + 1;
        uint256 a = _forge(3_000e18);
        bytes[] memory c = new bytes[](2);
        (c[0], c[1]) = (abi.encodeCall(rh.pause, (HOME)), _p(abi.encode(uint8(9), HOME, snd, next, homeEp.payloadHashOf(a))));
        assertTrue(_run(c));
        vm.prank(safe);
        rh.cancel();
        (c[0], c[1]) = (abi.encodeCall(rh.pause, (HOME)), _p(abi.encode(uint8(8), HOME, snd, next + 1)));
        assertTrue(_run(c));
    }
}
// loss (test/scratch/BIA.t.sol, same setUp + helpers _safeBatch/_c2):
    /// Incident batch [pause, propose(ENDPOINT_NILIFY(n, h))] for a verified forged packet A, while forged B waits.
    /// mode 0: nobody in front (control); 1: anyone executes A in front; 2: the DVNs verify another payload over A's nonce.
    function testFuzz_F1_nilifyBatchRevertedByStranger(uint8 mode) public {
        mode = uint8(bound(mode, 0, 2));
        uint256 a = _forge(3_000e18);
        uint256 b = _forge(3_000e18);
        (uint64 na, bytes32 snd) = _origin(a);
        bytes memory nil = abi.encode(uint8(9), HOME, snd, na, homeEp.payloadHashOf(a));
        if (mode == 1) assertTrue(homeEp.deliver(a));
        if (mode == 2) homeEp.forgeAt(RH, _b32(address(rh)), snd, _msg(attacker, 50e18), na);
        bool ok = _safeBatch(_c2(abi.encodeCall(rh.pause, (HOME)), abi.encodeWithSignature("propose(bytes)", nil)));
        if (mode == 0) {
            assertTrue(ok);
            assertFalse(homeEp.deliver(b), "B refused on the paused path");
            return;
        }
        // the stranger's transaction reverted the Safe's pause with the proposal
        assertFalse(ok, "batch landed");
        assertFalse(rh.paused(HOME), "path still open");
        uint256 before = rhTok.balanceOf(attacker);
        assertTrue(homeEp.deliver(b));
        assertGt(rhTok.balanceOf(attacker), before, "forged B minted at once after the reverted incident batch");
    }
```

#### 2. BIA-F2 (low): a stranger applying the matured original reverts the Safe's re-proposal batch

- **Item:** bridge-incident-acts.
- **Property:** P1.
- **Claim:** C2 is confirmed.
- **Files:** `src/bridge/ImdBridge.sol:1003-1005`, `:1018-1025`; `src/Governed.sol:69-80`; `README.md:773`.
- **Sequence, RESET_BREAKER:**
  1. A forged queue larger than B trips the path (trip 1).
  2. The Safe pauses, cancels the claim and proposes BATCH[RESET_BREAKER(HOME,1), UNPAUSE(HOME)].
  3. At any second of [eta, eta+14 d], the Safe sends [pause(HOME), cancel(), propose(same)] to re-propose it.
  4. A stranger runs applyPending first: `tripped` becomes false and the path is unpaused.
  5. Inside the Safe's batch, pause succeeds and cancel is a no-op, but propose reverts BadPayload at :1022 (`!b.tripped`).
  6. The MultiSend reverts, so the path stays open.
  7. One day later, the forged stockpile verified while the path was closed mints at once (the instant allowance has refilled).
- **Sequence, UNVOID:**
  1. A stranger applies the matured UNVOID(h1).
  2. The Safe's batch [voidPayload(h2), cancel(), propose(UNVOID(h1))] then reverts at :1005.
  3. voidPayload(h2) is reverted with it, and the forged h2 mints 5,000 at once.
- **Expected:** the Safe's batch lands (P1). README:773 says: "Re-proposals inside an incident batch (wave-7 judge L3, L4, fixed in this snapshot): UNCANCEL of any existing claim and UNPAUSE of an open path are accepted and apply as no-ops." It names only UNCANCEL and UNPAUSE.
- **Actual:**
  - `testFuzz_P1_resetReproposalLands` fails at every fuzzed apply time in the 14-day window.
  - The loss tests, which assert the defect, pass: the forged stockpile and h2 mint at once.
- **Fix:**
  - UNVOID: accept a hash that is not voided, and make the apply a no-op when `!voided[h]`.
  - RESET_BREAKER: at propose, require only `trip == b.trips` and a paused path, not `tripped`. At apply, keep the staleness check and make the item a no-op when `!tripped`.
  - ENDPOINT_*: as in BIA-F1.
- **Merge check:** `:1005 if (!voided[h]) revert BadPayload();` and `:1022 if (!b.tripped || trip != b.trips) revert BadPayload();` are present. README:773's wording is as quoted.
- **Test:** ran with forge 1.8.3 `--use solar`, fuzz runs 1000. Result: `[FAIL: P1: incident batch reverted by a stranger; args=[16715 [1.671e4]]] testFuzz_P1_resetReproposalLands(uint256) (runs: 0, μ: 0, ~: 0) | [FAIL: P1: incident batch reverted by a stranger; args=[1715537630745238222 [1.715e18]]] testFuzz_P1_resetReproposalLands(uint256) (runs: 0, μ: 0, ~: 0) | [PASS] testFuzz_F2_resetBreakerReproposal(uint256,bool) (runs: 1000, μ: 1510420, ~: 1371116) | [PASS] test_F2_unvoidReproposal() (gas: 1144463)`

```solidity
// test/scratch/BIAProp.t.sol (imports: ../utils/W5Bridge.sol = repo harness: MockLzEndpoint with EndpointV2 channel rules, two ImdBridges, both paths open at launch values C 10,000/day, D 12 h, B 100,000)
// same contract BIAPropTest as F1
    /// [pause, cancel, propose(BATCH[RESET_BREAKER(1), UNPAUSE])] after anyone applies the matured original in front.
    function testFuzz_P1_resetReproposalLands(uint256 late) public {
        (uint256 i,) = _forgeRun(B + 1e18);
        vm.startPrank(safe);
        rh.pause(HOME);
        rh.cancelClaim(HOME, _claimKey(homeEp, i));
        bytes memory reset = _b(abi.encode(uint8(14), HOME, uint256(1)), abi.encode(uint8(5), HOME));
        rh.propose(reset);
        vm.stopPrank();
        _warp(48 hours + bound(late, 0, 14 days));
        rh.applyPending(); // stranger
        bytes[] memory c = new bytes[](3);
        (c[0], c[1], c[2]) = (abi.encodeCall(rh.pause, (HOME)), abi.encodeWithSignature("cancel()"), _p(reset));
        assertTrue(_run(c), "P1: incident batch reverted by a stranger");
    }
// loss (test/scratch/BIA.t.sol):
    /// RESET_BREAKER: tripped + paused path, BATCH[RESET_BREAKER(1), UNPAUSE] matured. The Safe re-proposes it inside
    /// [pause, cancel, propose(same)]; a stranger applies the original in front at a chosen second of the 14-day window.
    function testFuzz_F2_resetBreakerReproposal(uint256 late, bool front) public {
        (uint256 i,) = _forgeRun(B + 1e18); // queues past B: trips (trip 1)
        assertTrue(_tripped());
        vm.startPrank(safe);
        rh.pause(HOME);
        rh.cancelClaim(HOME, _claimKey(homeEp, i));
        vm.stopPrank();
        bytes memory reset = _b(abi.encode(uint8(14), HOME, uint256(1)), abi.encode(uint8(5), HOME));
        vm.prank(safe);
        rh.propose(reset);
        _warp(48 hours + bound(late, 0, 14 days));
        uint256 stock = _forge(9_000e18); // forged stockpile verified while closed
        if (front) rh.applyPending(); // stranger
        bytes[] memory c = _c3(
            abi.encodeCall(rh.pause, (HOME)), abi.encodeWithSignature("cancel()"), abi.encodeWithSignature("propose(bytes)", reset)
        );
        bool ok = _safeBatch(c);
        if (!front) {
            assertTrue(ok);
            return;
        }
        assertFalse(ok, "batch landed");
        assertFalse(rh.paused(HOME), "path open: the Safe's pause was reverted");
        _warp(1 days); // until the Safe re-signs: the allowance (empty at the reopening) refills
        uint256 before = rhTok.balanceOf(attacker);
        assertTrue(homeEp.deliver(stock));
        assertGt(rhTok.balanceOf(attacker), before, "forged stockpile minted at once");
    }
    /// UNVOID: [voidPayload(h2), cancel, propose(UNVOID(h1))]; a stranger applies the matured UNVOID(h1) in front.
    function test_F2_unvoidReproposal() public {
        uint256 p1 = _forge(5_000e18);
        bytes32 h1 = homeEp.payloadHashOf(p1);
        vm.prank(safe);
        rh.voidPayload(h1);
        vm.prank(safe);
        rh.propose(abi.encode(uint8(11), h1));
        _warp(48 hours);
        uint256 p2 = _forge(5_000e18);
        bytes32 h2 = homeEp.payloadHashOf(p2);
        rh.applyPending(); // stranger
        bool ok = _safeBatch(
            _c3(
                abi.encodeCall(rh.voidPayload, (h2)),
                abi.encodeWithSignature("cancel()"),
                abi.encodeWithSignature("propose(bytes)", abi.encode(uint8(11), h1))
            )
        );
        assertFalse(ok, "batch landed");
        assertFalse(rh.voided(h2), "the Safe's void was reverted");
        assertTrue(homeEp.deliver(p2));
        assertEq(rhTok.balanceOf(attacker), 5_000e18, "voided-to-be payload minted at once");
    }
```

#### 3. hold-drop F1 (low): a DROP over a hold bound to a non-NIL junk hash lets the dropped replay run

- **Item:** bridge-hold-drop.
- **Property:** P1 / C4, the rule at `ImdBridge.sol:1194-1197`: "a DROP never loosens a nonce".
- **Claim:** refutes C4. The item also says this refutes earlier submission 439d66ba (L5).
- **Files:** `src/bridge/ImdBridge.sol:1198-1201`, `:702-716`, `:565`, `:583`.
- **Sequence:**
  1. Compromised DVNs verify a replay P of the honest twin's payload (nonce A) at nonce B.
  2. In the same block, ahead of the Safe's batch, they re-verify B with a hash X that has no payload. X can be any value except 0 and NIL.
  3. The Safe's [hold(B), pause, propose(RELEASE B,0)] lands. The hold binds X as (X, now+72h).
  4. The DVNs re-verify P at B.
  5. After 48 h, anyone applies the DROP. It writes (X, 2), which refuses only X.
  6. After UNPAUSE, anyone executes P at B, and it queues as a claim.
  7. With X = bytes32(1), the record becomes (1, 2).
- **Expected:** B stays closed to P, as it does for a NIL front-run (record (1, 1)).
- **Actual:**
  - The record is (X, 2) and the dropped replay P queues a claim.
  - The Safe must cancel it within D (12 h), or the honest amount mints twice.
  - Nothing mints at once, so P1's "never mints at once" holds.
- **Fix:** on a DROP, close any held record: `r.until != 0 ? (bytes32(uint256(1)), uint64(1)) : (r.payloadHash, uint64(2))`. Alternatively, make the DROP name the hash it drops.
- **Merge check:** the expression at `:1199-1201` closes the nonce only when `r.until < 3 || r.payloadHash == NIL_PAYLOAD_HASH`. A live hold on any other hash becomes `(r.payloadHash, 2)`, and `:565` then refuses only that hash.
- **Test:** ran with forge 1.9.0: `forge test --use solar --match-path test/scratch/JunkDrop.t.sol -vv`, using the mock EndpointV2 from `test/unit/AuditW6JudgeBridgeDrop.t.sol`. Result: `[PASS] test_nilFront_dropCloses() (record 0x..01, until 1); [FAIL: junk-bound hold + DROP: the dropped replay ran at the nonce] test_junkFront_dropLetsTheReplayRun() (record hash 0x506004dae8099db678fa461e805e2c0489f8b2aad268d64587778b3c15b2c6f0, until 2); [FAIL: hash-1-bound hold + DROP: the dropped replay ran at the nonce] test_oneFront_dropLetsTheReplayRun() (record 0x..01, until 2). 1 passed, 2 failed.`
- **Not run:** the real EndpointV2. The item checked by reading LayerZero's source that it allows re-verifying an unexecuted nonce.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import "forge-std/Test.sol";
import {W6B1EpMock, W6B1TokMock, W6B1Lib, W6B1SafeMock, W6B1CfgParam, W6B1Org} from "../unit/AuditW6JudgeBridgeDrop.t.sol";
import {ImdBridge, IMintableBurnable, UlnConfig} from "../../src/bridge/ImdBridge.sol";
import {ILayerZeroEndpointV2} from "layerzero-v2/protocol/interfaces/ILayerZeroEndpointV2.sol";

/// DVNs store a hash with no payload (not NIL) over their waiting replay in front of the Safe's [hold, pause, propose(DROP)],
/// and the replay back behind it: the DROP writes (junk, 2) and the replay runs at the dropped nonce. NIL (FR2) is closed.
contract JunkDropTest is Test {
    uint32 constant BASE = 30184;
    uint64 constant B = 7;
    bytes32 peer = bytes32(uint256(0xBEEF));
    W6B1EpMock ep;
    W6B1TokMock tok;
    ImdBridge br;
    W6B1SafeMock safe;
    bytes32 guid = keccak256("honest twin guid at nonce 5");
    bytes message = abi.encodePacked(bytes32(uint256(uint160(address(0xA11CE)))), uint64(100e6));

    function setUp() public {
        vm.warp(20_000 days);
        ep = new W6B1EpMock();
        tok = new W6B1TokMock();
        safe = new W6B1SafeMock();
        br = new ImdBridge(ILayerZeroEndpointV2(address(ep)), IMintableBurnable(address(tok)), address(safe), address(0x7EA));
        tok.setBridge(address(br));
        (address sl, address rl) = (address(new W6B1Lib()), address(new W6B1Lib()));
        address[] memory d = new address[](3);
        (d[0], d[1], d[2]) = (address(1), address(2), address(3));
        W6B1CfgParam[] memory sp = new W6B1CfgParam[](1);
        sp[0] = W6B1CfgParam(BASE, 2, abi.encode(UlnConfig(15, 3, 255, 0, d, new address[](0))));
        W6B1CfgParam[] memory rp = new W6B1CfgParam[](1);
        rp[0] = W6B1CfgParam(BASE, 2, abi.encode(UlnConfig(9000, 3, 255, 0, d, new address[](0))));
        bytes[] memory it = new bytes[](5);
        it[0] = abi.encode(uint8(1), BASE, peer, uint256(50_000e18), uint256(4 days), uint256(50_000e18), uint256(4 days), bytes(""));
        it[1] = abi.encode(uint8(3), BASE, sl);
        it[2] = abi.encode(uint8(4), BASE, rl, uint256(0));
        it[3] = abi.encode(uint8(2), sl, sp);
        it[4] = abi.encode(uint8(2), rl, rp);
        vm.prank(address(safe));
        br.propose(abi.encode(uint8(6), it));
        vm.warp(vm.getBlockTimestamp() + 48 hours);
        br.applyPending();
    }

    function _run(bytes32 front) internal returns (bool ran) {
        bytes32 replay = keccak256(abi.encodePacked(guid, message));
        ep.verify(B, replay); // a replay of the honest twin's payload at nonce B
        ep.verify(B, front); // compromised DVNs, same block, in front of the Safe's batch
        bytes[] memory c = new bytes[](3);
        c[0] = abi.encodeWithSignature("hold(uint32,uint64)", BASE, B);
        c[1] = abi.encodeWithSignature("pause(uint32)", BASE);
        c[2] = abi.encodeWithSignature("propose(bytes)", abi.encode(uint8(12), BASE, peer, B, bytes32(0)));
        safe.multiSend(address(br), c); // the documented [hold, pause, propose(DROP)]
        ep.verify(B, replay); // the replay back behind the hold
        vm.warp(vm.getBlockTimestamp() + 48 hours);
        vm.prank(address(0x5157));
        br.applyPending(); // anyone applies the DROP
        (bytes32 h, uint64 u) = br.holds(BASE, peer, B);
        emit log_named_bytes32("record hash", h);
        emit log_named_uint("record until", u);
        vm.prank(address(safe));
        br.propose(abi.encode(uint8(5), BASE)); // UNPAUSE
        vm.warp(vm.getBlockTimestamp() + 48 hours);
        br.applyPending();
        vm.prank(address(0xF00D));
        try ep.lzReceive(address(br), W6B1Org(BASE, peer, B), guid, message) { ran = true; } catch {}
    }

    function test_nilFront_dropCloses() public {
        assertFalse(_run(bytes32(type(uint256).max)), "NIL");
    }

    function test_junkFront_dropLetsTheReplayRun() public {
        assertFalse(_run(keccak256("no preimage")), "junk-bound hold + DROP: the dropped replay ran at the nonce");
    }

    function test_oneFront_dropLetsTheReplayRun() public {
        assertFalse(_run(bytes32(uint256(1))), "hash-1-bound hold + DROP: the dropped replay ran at the nonce");
    }
}
```

#### 4. SMF-1 (low): under a stalled feed, chained small multiplier steps misprice by up to ~3x SMALL_STEP

- **Item:** stock-multiplier-freeze.
- **Property:** P2.
- **Claim:** the NatSpec at `StockOracle.sol:73-76`: "by then it has printed under the change".
- **Files:** `src/stocks/StockOracle.sol:253`, `:85`, `:87`, `:214`, `:262`.
- **Sequence:**
  1. Mon 09:32: the feed prints P, then stalls.
  2. Mon 09:40: the multiplier steps +1% and `sync()` releases it.
  3. Tue 09:41: another +1% step; the base moves (`openTime >= STEP_SETTLE`) and the step is released.
  4. Wed 09:42: another +1% step, released the same way.
  5. `price()` still returns P, because the answer is 48 h 10 min old, under MAX_AGE (49 h). The token is worth P x 1.0303.
- **Expected:** the price is within SMALL_STEP (1%) of the value, or Frozen.
- **Actual:**
  - Three steps: the price is 2.9% under the value.
  - Fuzz counterexample: 1.76% after two steps.
  - Bounded at 3 steps; never split-sized.
- **Fix:** move the base only once the feed has printed both priced legs after `syncedAt` (t1 > syncedAt), or set STEP_SETTLE >= MAX_AGE + one heartbeat.
- **Merge check:** `:253` moves `baseMultiplier` on `calendar.openTime(syncedAt, now) >= STEP_SETTLE` alone. MAX_AGE = 49 h (`:85`) and STEP_SETTLE = 24 h (`:87`).
- **Test:** ran with `forge test --use solar --match-path test/scratch/MultFreeze.t.sol` (fuzz 2000), forge 1.9.0. Result: `[FAIL: P2: price within SMALL_STEP of the value: 17550270640344108 > 10000000000000000; counterexample: args=[8890937385923030 [8.89e15], 33445492662212280090674059326658851473 [3.344e37]]] testFuzz_F1_stalledFeed_stepChainMispricesPastSmallStep(uint256,uint256) (runs: 0) | [FAIL: P2: price within SMALL_STEP of the value: 29409852072355555 > 10000000000000000] test_F1_threeStepsInsideMaxAge() (gas: 438635)`

```solidity
// test/scratch/MultFreeze.t.sol (contract MultFreezeTest is StockOracleBase; setUp: _deploy(); _print(monOpen + 1 minutes, P); _print(monOpen + 2 minutes, P);)
// helpers: _schedule(m, lead) = token.scheduleMultiplier(m, now + lead); _stepOf(a, b) = ceil(|a - b| * 1e18 / b)
    // ---------------------------------------------------------------- FINDING 1 (P2): stale leg + STEP_SETTLE < MAX_AGE
    /// The feed stalls (prints nothing, still inside MAX_AGE = 49 h). Two small steps, each recorded after STEP_SETTLE (24 h
    /// open-market time) of the one before, move the base without the feed ever printing under them: the priced answer is
    /// still the one printed under the multiplier before both, so the price is off by s1 + s2 > SMALL_STEP.
    function testFuzz_F1_stalledFeed_stepChainMispricesPastSmallStep(uint256 s1, uint256 s2) public {
        s1 = bound(s1, 0.006e18, 0.01e18);
        s2 = bound(s2, 0.006e18, 0.01e18);
        _at(monOpen + 10 minutes);
        uint256 m1 = 1e18 + s1;
        _schedule(m1, 0);
        vm.prank(stranger);
        o.sync();
        assertFalse(o.pendingRelease());
        _at(tueOpen + 11 minutes); // 24 h 1 min of open-market time after the first sync; no round since monOpen + 2 min
        uint256 m2 = m1 * (1e18 + s2) / 1e18;
        _schedule(m2, 0);
        vm.prank(stranger);
        o.sync();
        assertFalse(o.pendingRelease(), "second small step released");
        assertEq(o.baseMultiplier(), m1);
        uint256 v = _priced(o); // the answer printed under 1e18, 24 h old (< MAX_AGE)
        uint256 truth = uint256(P) * m2 / 1e18;
        assertLe(_stepOf(v, truth), o.SMALL_STEP(), "P2: price within SMALL_STEP of the value");
    }

    /// Three steps of 1% inside one MAX_AGE: about 3% off.
    function test_F1_threeStepsInsideMaxAge() public {
        uint256 m = 1e18;
        uint256[3] memory at = [monOpen + 10 minutes, tueOpen + 11 minutes, wedStart + 13 hours + 30 minutes + 12 minutes];
        for (uint256 i; i < 3; ++i) {
            _at(at[i]);
            m = m * 1.01e18 / 1e18;
            _schedule(m, 0);
            o.sync();
            assertFalse(o.pendingRelease());
        }
        uint256 v = _priced(o);
        uint256 truth = uint256(P) * m / 1e18;
        emit log_named_uint("price (feed units)", v);
        emit log_named_uint("value (feed units)", truth);
        assertLe(_stepOf(v, truth), o.SMALL_STEP(), "P2: price within SMALL_STEP of the value");
    }
```

#### 5. SOS-1 (low): SESSION_ROUNDS markets (CRCL, MSTR) have no heartbeat bound after a gap past JUMP

- **Item:** stock-oracle-s-session.
- **Property:** F4 / README:809-810: "on a flat tape after the move, liquidations wait up to the 24 h heartbeat of open-market time".
- **Claim:** F4 is refuted for SESSION_ROUNDS on.
- **Files:** `src/stocks/StockOracle.sol:222`, `:49-51`; `README.md:809`; `script/DeployConfig.sol:898-899`, `:912-913`.
- **Sequence:**
  1. Friday's close prints 100, 100.
  2. Mon 09:31: an -11% round arrives, past JUMP.
  3. After that, the feed prints only its heartbeat, one round per session, each -0.4%, under the deviation threshold.
  4. Every `price()` reverts NotYet, because t1 is before today's open (`:222`).
  5. The answer goes 100 -> 89 -> 62.05 over 90 sessions and never prices.
  6. The SESSION_ROUNDS-off oracle on the same feed prices on Tuesday.
- **Expected:** the market prices within one heartbeat after the gap.
- **Actual:**
  - The market stays unpriced, with no borrowing and no liquidation and no time bound. It is not Stale.
  - Lender bad debt is possible, capped by the market cap and the hub row.
  - For CRCL/MSTR at LLTV 38.5%, the loss line is ~56%.
  - On those volatile names a quiet tape is unlikely.
- **Fix:** fall back to the SESSION_ROUNDS-off rule once the latest round is an old session round (bound the wait), or correct F4 and README:809.
- **Merge check:** `:222 if (SESSION_ROUNDS && t1 < open) revert NotYet();` is present. CRCL and MSTR are `true` at `DeployConfig.sol:912-913`, a PLACEHOLDER list. The property fails at the configured value.
- **Test:** ran with forge 1.9.0: `test --use solar --match-path test/scratch/SessionAudit.t.sol --match-test test_F4_sessionRoundsGapNeverPrices -vv`. Result: `[FAIL: F4: oS (SESSION_ROUNDS on) unpriced for 90 sessions while the answer fell 30% past the gap] test_F4_sessionRoundsGapNeverPrices() (gas: 41086395). Logs: o (SESSION_ROUNDS off) first priced day offset: 4 (Tue); last answer (1e8), was 100e8 pre-gap: 6204838213`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import {StockOracleBase} from "../utils/StockOracleBase.sol";
import {StockOracle} from "../../src/stocks/StockOracle.sol";
import {Pulse} from "../../src/Pulse.sol";

contract SessionAudit is StockOracleBase {
    Pulse internal pulse;
    StockOracle internal oP; // SESSION_ROUNDS off, with the 4663 Pulse (gap 15 min, grace 1 h: DeployConfig.sol:597)

    function setUp() public {
        _deploy();
        pulse = new Pulse(15 minutes, 1 hours);
        StockOracle.Config memory c = _cfg(false);
        c.pulse = address(pulse);
        oP = new StockOracle(c);
    }

    function _open(uint256 day) internal view returns (uint256 op, uint256 cl) {
        (, uint64 a, uint64 b,) = cal.windowOf(day);
        return (a, b);
    }

    // ---- F4 worse than written: SESSION_ROUNDS on + a gap + a slow tape never prices (no 24 h bound)
    function test_F4_sessionRoundsGapNeverPrices() public {
        _print(friClose - 2 minutes, P);
        _print(friClose - 1 minutes, P);
        int256 a = 89e8; // a -11% gap at Monday's open: past JUMP
        uint256 day = FRI + 3;
        uint256 firstO;
        bool sPriced;
        uint256 rounds;
        for (; rounds < 90; ++day) {
            if (!cal.isTradingDay(day)) continue;
            (uint256 op, uint256 cl) = _open(day);
            _print(op + 1 minutes, a); // one round per session: the 24 h heartbeat (each step < 0.5%: no deviation round)
            for (uint256 k; k < 3; ++k) {
                _at(op + 2 hours + k * 1 hours);
                (bool okO,,) = _try(o);
                if (okO && firstO == 0) firstO = day;
                (bool okS,,) = _try(oS);
                if (okS) sPriced = true;
            }
            _at(cl - 1);
            a = a * 996 / 1000;
            ++rounds;
        }
        emit log_named_uint("o (SESSION_ROUNDS off) first priced day offset", firstO - FRI);
        emit log_named_uint("last answer (1e8), was 100e8 pre-gap", uint256(a));
        assertTrue(firstO != 0, "o prices after one heartbeat");
        assertTrue(sPriced, "F4: oS (SESSION_ROUNDS on) unpriced for 90 sessions while the answer fell 30% past the gap");
    }
}
```

#### 6. lzpaths F1 (low): the house path builder opens the 4663 path off-spec, and the contract accepts it

- **Item:** bridge-lzpaths-config.
- **Property:** P1 (4663 -> Ethereum needs 18,000 confirmations; there is one source of path numbers).
- **Claim:** README:1107-1108 says "the real figures (9,000 / 18,000) are only in `script/LzPaths.sol`". This is false at the commit.
- **Files:**
  - `script/house/DeployConfig.sol:1066`, `:865`, `:1131`, `:1137`, `:1153`, `:1232`
  - `script/house/DeployMainnetBridge.s.sol:11`
  - `src/bridge/ImdBridge.sol:324`, `:1058`
  - `script/LzPaths.sol:152`
- **Sequence:**
  1. The Safe proposes `RobinhoodConfig.launchBatchMainnet(robinhoodPathOnMainnet(peer))`, as `DeployMainnetBridge.s.sol:11` documents.
  2. `_validate` passes, because 20 >= MIN_CONFIRMATIONS_FROM_OTHER.
  3. After 48 h, anyone applies it.
  4. Ethereum's receive ULN for eid 30416 is now 20 confirmations, with a 1-day window, an instant cap of 5,000 and a breaker of 50,000. At those values, in-limit traffic can trip the path: L x (1+4d/W) = 250,000 > 50,000.
- **Expected:** 18,000 confirmations, LzPaths' 4-day window, 10,000 / 100,000.
- **Actual:** 20 confirmations and an 86,400 s window, applied without a revert.
- **Fix:** delete RobinhoodConfig's path builders and point `DeployMainnetBridge.s.sol:11` to LzPaths / BridgeBatch, or set per-source-eid confirmation floors in ImdBridge.
- **Related, from other items:**
  - lzpaths C3 notes that `test/golden/GoldenRobinhoodPath.sol` is the same stale builder.
  - supply-isolation C2 notes that README:783 names `LZ_RECEIVE_GAS`, the house config's constant (`script/house/DeployConfig.sol:1217`), while the day-1 constant is `LzPaths RECEIVE_GAS` (same 250,000).
- **Test:** ran with forge 1.9.0: `forge test --use solar --match-path test/scratch/LzCfg.t.sol -vv`. Result: `[FAIL: P1: 4663 -> Ethereum must be 18,000 confirmations: 20 != 18000] test_houseBuilderOpens4663PathOffSpec() (gas: 8577634)`

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import {Test} from "forge-std/Test.sol";
import {SetConfigParam} from "layerzero-v2/protocol/interfaces/IMessageLibManager.sol";
import {MessagingParams, MessagingReceipt, MessagingFee} from "layerzero-v2/protocol/interfaces/ILayerZeroEndpointV2.sol";
import {SendParam} from "layerzero-v2/oft/interfaces/IOFT.sol";
import {ImdBridge, IMintableBurnable} from "../../src/bridge/ImdBridge.sol";
import {ILayerZeroEndpointV2} from "layerzero-v2/protocol/interfaces/ILayerZeroEndpointV2.sol";
import {LzChains, LzPaths} from "../../script/LzPaths.sol";
import {RobinhoodConfig as HouseRH} from "../../script/house/DeployConfig.sol";

contract Lib {
    function messageLibType() external pure returns (uint8) { return 2; }
}

contract Tok {
    function mint(address, uint256) external pure returns (bool) { return true; }
    function burn(address, uint256) external pure returns (bool) { return true; }
}

/// Records every config the bridge writes and checks it against ULN302 semantics + the floors (a violation is sticky).
contract RecEp {
    uint32 public eid;
    mapping(address => bool) public isSendLib;
    mapping(address => bool) public isLib;
    mapping(address => mapping(address => mapping(uint32 => mapping(uint32 => bytes)))) public cfg;
    mapping(address => mapping(uint32 => address)) public sendLib;
    mapping(address => mapping(uint32 => address)) public recvLib;
    bool public violated;
    bytes public lastOptions;

    constructor(uint32 e) { eid = e; }
    function addLib(address l, bool s) external { isLib[l] = true; isSendLib[l] = s; }

    function setConfig(address oapp, address lib, SetConfigParam[] calldata p) external {
        require(msg.sender == oapp && isLib[lib], "auth/lib");
        for (uint256 i; i < p.length; ++i) {
            if (p[i].configType == 2) {
                LzPaths.UlnConfig memory u = abi.decode(p[i].config, (LzPaths.UlnConfig));
                uint64 floor_ = (isSendLib[lib] ? eid : p[i].eid) == 30101 ? 15 : 20;
                if (u.requiredDVNCount < 3 || u.requiredDVNCount == 255 || u.requiredDVNs.length != u.requiredDVNCount
                    || u.confirmations < floor_ || u.optionalDVNCount == 0) violated = true;
            } else {
                require(isSendLib[lib] && p[i].configType == 1, "type"); // ReceiveUln302 has no executor config
            }
            cfg[oapp][lib][p[i].eid][p[i].configType] = p[i].config;
        }
    }
    function setSendLibrary(address oapp, uint32 e, address lib) external {
        require(msg.sender == oapp && isSendLib[lib] && sendLib[oapp][e] != lib, "send lib");
        sendLib[oapp][e] = lib;
    }
    function setReceiveLibrary(address oapp, uint32 e, address lib, uint256) external {
        require(msg.sender == oapp && isLib[lib] && !isSendLib[lib] && recvLib[oapp][e] != lib, "recv lib");
        recvLib[oapp][e] = lib;
    }
    function send(MessagingParams calldata p, address) external payable returns (MessagingReceipt memory r) {
        lastOptions = p.options;
        r.nonce = 1;
    }
}

contract LzCfgTest is Test {
    uint32 constant ETH = 30101;
    uint32 constant RH = 30416;
    bytes32 constant PEER = bytes32(uint256(0xbeef));

    function _bridge(uint32 local) internal returns (RecEp ep, ImdBridge b) {
        ep = new RecEp(local);
        b = new ImdBridge(ILayerZeroEndpointV2(address(ep)), IMintableBurnable(address(new Tok())), address(this), address(1));
    }

    function _etchLib(RecEp ep, address a, bool s) internal {
        vm.etch(a, address(new Lib()).code);
        ep.addLib(a, s);
    }

    function _apply(ImdBridge b, bytes memory payload) internal {
        b.propose(payload);
        vm.warp(b.pendingEta());
        vm.prank(address(0xdead));
        b.applyPending();
    }

    // ---- F1: the second writer (script/house/DeployConfig.sol RobinhoodConfig.launchBatchMainnet, named by
    // script/house/DeployMainnetBridge.s.sol:11) opens Ethereum's 4663 path at 20 confirmations and a 1-day window.
    function test_houseBuilderOpens4663PathOffSpec() public {
        (RecEp ep, ImdBridge b) = _bridge(ETH);
        LzChains.Chain memory e = LzChains.ethereum();
        _etchLib(ep, e.sendUln, true);
        _etchLib(ep, e.receiveUln, false);
        _apply(b, HouseRH.launchBatchMainnet(HouseRH.robinhoodPathOnMainnet(PEER)));
        assertEq(b.peers(RH), PEER, "path set");
        assertTrue(b.configured(b.receiveLibrary(RH), RH), "configured: send/lzReceive accept the path");
        LzPaths.UlnConfig memory u = abi.decode(ep.cfg(address(b), e.receiveUln, RH, 2), (LzPaths.UlnConfig));
        (, uint32 window,,) = b.inbound(RH);
        emit log_named_uint("confirmations from 4663 accepted by Ethereum", u.confirmations);
        emit log_named_uint("inbound window (s)", window);
        assertEq(u.confirmations, LzChains.ROBINHOOD_CONFIRMATIONS, "P1: 4663 -> Ethereum must be 18,000 confirmations");
        assertEq(uint256(window), LzPaths.LIMIT_WINDOW, "P1/LzPaths: 4-day window");
    }

}
```

#### 7. lzpaths F2 (info): `BridgeBatch._checkPath` does not check what the batch writes

- **Item:** bridge-lzpaths-config.
- **Property:** P2.
- **Claim:** C1.
- **Files:** `script/launch/BridgeBatch.s.sol:443`, `:445`, `:446`, `:448`, `:413`.
- **Sequence:** an Ethereum<-4663 BATCH with limits of 5 x LIMIT and 20 confirmations is evaluated with the copied `_checkPath` + `_delayIs`.
- **Expected:** the check refuses it.
- **Actual:** the check accepts it.
- **Not reachable at deploy:** `path()` builds the batch from `LzPaths.batchItems` itself (`:413-414`).
- **Fix:** compare the limits, libraries and `endpoint.getConfig` to LzPaths.
- **Test:** ran with the same command as F1. Result: `[FAIL: _checkPath accepts limit 250,000 and 20 confirmations from 4663] test_checkPathPassesOffSpecPath() (gas: 8659471)`

```solidity
// harness (imports, Lib, Tok, RecEp, _bridge, _etchLib, _apply) as in F1
    /// C1 / P2: BridgeBatch._checkPath's predicates (script/launch/BridgeBatch.s.sol:443-451, _delayIs :471-476), copied
    /// verbatim, accept a path whose limits are 5x the launch values and whose receive ULN from 4663 has 20 confirmations.
    function _checkPathAccepts(ImdBridge b, uint32 eid, uint256 chainId, bytes32 peer32) internal view returns (bool) {
        if (b.peers(eid) != peer32) return false;
        if (b.sendLibrary(eid) == address(0) || b.receiveLibrary(eid) == address(0)) return false;
        if (!b.configured(b.sendLibrary(eid), eid) || !b.configured(b.receiveLibrary(eid), eid)) return false;
        if (keccak256(b.enforcedOptions(eid)) != keccak256(LzPaths.enforcedOptions(chainId))) return false;
        if (b.availableOut(eid) == 0 || b.availableIn(eid) == 0) return false;
        if (!b.paused(eid)) return false;
        LzPaths.Link memory l = LzPaths.link(LzChains.ETHEREUM, chainId);
        (,, uint64 capSD) = b.instantIn(eid);
        (,,, uint64 breakerSD, uint32 delay,,) = b.breakers(eid);
        return uint256(capSD) * 1e12 == l.instantCap && delay == l.claimDelay && uint256(breakerSD) * 1e12 == l.queueBreaker;
    }

    function test_checkPathPassesOffSpecPath() public {
        (RecEp ep, ImdBridge b) = _bridge(ETH);
        LzChains.Chain memory e = LzChains.ethereum();
        _etchLib(ep, e.sendUln, true);
        _etchLib(ep, e.receiveUln, false);
        bytes[] memory items = LzPaths.batchItems(LzChains.ETHEREUM, LzChains.ROBINHOOD, LzPaths.setPath(LzChains.ETHEREUM, LzChains.ROBINHOOD, PEER));
        items[0] = abi.encode(uint8(1), RH, PEER, 5 * LzPaths.LIMIT, 4 days, 5 * LzPaths.LIMIT, 4 days, LzPaths.enforcedOptions(LzChains.ROBINHOOD));
        address[] memory d = LzPaths.sortedDvns(e);
        SetConfigParam[] memory rp = new SetConfigParam[](1);
        rp[0] = SetConfigParam(RH, 2, abi.encode(LzPaths.UlnConfig(20, 3, 255, 0, d, new address[](0))));
        items[5] = abi.encode(uint8(2), e.receiveUln, rp);
        b.pause(RH);
        _apply(b, abi.encode(uint8(6), items));
        assertFalse(_checkPathAccepts(b, RH, LzChains.ROBINHOOD, PEER), "_checkPath accepts limit 250,000 and 20 confirmations from 4663");
    }
```

#### 8. SMF-2 (info): `sync()` reverts on overflow, so the market stays frozen with no Safe exit

- **Item:** stock-multiplier-freeze.
- **Property:** P3.
- **Claim:** the comment at `StockOracle.sol:257-261`: "never a revert".
- **Files:** `src/stocks/StockOracle.sol:259-261`, `:274`, `:233`.
- **Sequence:**
  1. The issuer sets `uiMultiplier = 2^256/1e17`.
  2. `sync()` panics with 0x11.
  3. `proposeForce` reverts NotPending, so no forced release is possible.
- **Expected:** a pending freeze that the Safe can release.
- **Actual:** there is no exit until the issuer changes the multiplier again. Only an issuer can cause this, and an issuer can freeze the market anyway, hence info.
- **Fix:** compute the step saturating, or with `Math.mulDiv` rounding up.
- **Merge check:** `(current - base) * WAD` is checked arithmetic at `:261`.
- **Test:** ran with `forge test --use solar --match-path test/scratch/MultFreeze.t.sol`, forge 1.9.0. Result: `[FAIL: P3: sync never reverts] test_F2_syncRevertsOnHugeMultiplier_noExit() (gas: 186629)`

```solidity
// test/scratch/MultFreeze.t.sol (contract MultFreezeTest is StockOracleBase; setUp: _deploy(); _print(monOpen + 1 minutes, P); _print(monOpen + 2 minutes, P);)
// helpers: _schedule(m, lead) = token.scheduleMultiplier(m, now + lead); _stepOf(a, b) = ceil(|a - b| * 1e18 / b)
    // ---------------------------------------------------------------- FINDING 2 (P3): sync reverts on overflow
    function test_F2_syncRevertsOnHugeMultiplier_noExit() public {
        _at(monOpen + 10 minutes);
        _schedule(type(uint256).max / 1e17, 0); // issuer writes a garbage multiplier
        assertTrue(o.frozen());
        (bool ok,) = address(o).call(abi.encodeCall(StockOracle.sync, ()));
        vm.prank(governor);
        (bool okP,) = address(o).call(abi.encodeCall(StockOracle.proposeForce, ()));
        assertFalse(okP, "no forced release: NotPending");
        assertTrue(ok, "P3: sync never reverts");
    }
```

### 2.5 From merge-05

> Test source in this merge: absent from merge-05 (not re-runnable).

#### 1. [medium] SL-1 — Under F7 (two consecutive wrong rounds price any level) the backstop, following its own keeper rule, pays the float far above market; README bounds the F7 loss only at the lender's market cap and row, the float's loss is outside that bound

- **Item:** stock-liquidator
- **Property:** P1 Our backstop never spends the float above market
- **Claim:** C3
- **Files:** `src/morpho/StockLiquidator.sol:18`, `src/morpho/StockLiquidator.sol:20`, `src/morpho/StockLiquidator.sol:86`, `src/stocks/StockOracle.sol:55`, `README.md:814`, `README.md:835`
- **Sequence:** 1) Chainlink prints two consecutive wrong-high rounds within JUMP of each other (F7: 'two consecutive rounds within JUMP of each other price ANY level from MIN_ANSWER to MAX_ANSWER'); oracle prices P_w = 3 x market. 2) A…
- **Expected:** The float never pays above market (P1, StockLiquidator.sol:21 'so the float never pays above market'); at worst bounded as README:814 states for F7 (lender bad debt bounded by the market's cap and the lender's hub row).
- **Actual:** The float paid 18637500000000000002331 for collateral worth 7000000000000000000000 at market: a loss of ~11,637 imdUSD of float, in addition to the lender's F7 bad debt. The maxRepaid/seizedAssets cap (StockLiquidator.so…
- **Reachable at deploy:** true
- **Fix:** Bound the backstop's price by a second source on-chain: liquidate takes a maxPrice that the contract checks against an independent reference (e.g. a second feed or a stored reference with a deviation band) and refuses wh…
- **Test ran:** true
- **Result:** forge 1.8.3 (cae51ad, no --use solar in this version), solc 0.8.38 via_ir, `forge test --match-path test/sl/SLGoal.t.sol --offline -vv` on the repo's LenderBase rig (real ImdUSD, MinterHub, MorphoLender, StockLiquidator; MockMorpho with Morpho Blue's liquidation math; MockStockOracle as the latest a…

- **Test source:** ⟨not in merge-05 (12138 chars in the item result); line shortened by this write-up⟩

#### 2. [medium] GLP-1 — A SET_RISK that raises skew, applied by anyone, makes healthy open positions liquidatable in the applying block: skew is read live, makes no risk version and gets no RISK_GRACE (core and house)

- **Item:** gov-live-positions
- **Property:** P1; the Parameters guarantee quoted in src/ParametersBase.sol:213-214 ('any other change binds RISK_GRACE later, so open positions are never made liquidatable by a governance change without a week to repair')
- **Claim:** C1
- **Files:** `src/Pricer.sol:66`, `src/Pricer.sol:67-71`, `src/ParametersRules.sol:153-154`, `src/ParametersBase.sol:213`, `src/house/Pricer.sol:103`, `script/DeployConfig.sol:786`
- **Sequence:** Two-leg type (median != spot; day 1: wstETH, median = market leg, spot = rate leg), skew 5%. 1) Safe proposes SET_RISK(ilk) with only skew raised (any value up to MAX_SKEW 25%; rule-abiding, mat and chop unchanged so Par…
- **Expected:** A governed change never makes an open position liquidatable in the block it lands; a harsher liquidation rule binds open positions only after RISK_GRACE (7 days), as mat and chop do.
- **Actual:** Position at 148% (mat 140%), median unchanged at 2000, spot 1700: liquidate reverts before the apply; after applyPending in the same block it repays 13,516.65 and seizes 8.746 ETH (penalty 1,351.66 USD). riskVersion unch…
- **Reachable at deploy:** yes: needs one rule-abiding SET_RISK by the Safe (48 h) on a two-leg type; genesis skew is 0.05e18 (script/DeployConfig.sol:336) and MAX_SKEW is 0.25e18
- **Fix:** Treat a skew RAISE as a harsher liquidation rule: keep skew in LiqRisk (versioned with mat/chop, bindAt = now + RISK_GRACE for a raise, at once for a lower) and let liquidation health read the position's bound skew; or l…
- **Test ran:** forge test --use solar --match-path test/scratch/GovLiveCore.t.sol -vv (forge 1.10.1, commit ff1c192)
- **Result:** [FAIL: P1: a governed change made an open position liquidatable in the applying block; counterexample: args=[0, 0]] testFuzz_F1_skewRaise_noGrace(uint64,uint256) (runs: 0) | [FAIL: P1: liquidated in the block of the apply, median unchanged, no grace: 8746065953219343658 != 0] test_F1_skewRaise_apply…

- **Test source:** ⟨not in merge-05 (4755 chars in the item result); line shortened by this write-up⟩

#### 3. [low] F1 — openTime double-counts the overlap when the offset table steps 5 h -> 4 h between two adjacent trading days: openTime(a,b) > b - a

- **Item:** stock-calendar
- **Property:** P3
- **Claim:** P3 openTime never exceeds b - a
- **Files:** `src/stocks/MarketCalendar2.sol:136`, `src/stocks/MarketCalendar2.sol:142-151`, `src/stocks/MarketCalendar2.sol:266-275`, `src/stocks/MarketCalendar2.sol:96-98`
- **Sequence:** Winter (computed 5 h). Safe proposes SET_OFFSETS [(Tue 2026-12-08 << 32) | 14400] (any fromDay is accepted, a mid-week one included); 48 h later a stranger applies it. Monday's window (5 h) is [Tue 01:00 UTC - 24h, Tue 0…
- **Expected:** openTime(a,b) <= b - a (each second counted once)
- **Actual:** 7200 > 3600
- **Reachable at deploy:** no: needs a SET_OFFSETS (Safe, 48 h) whose fromDay is a Tue-Fri at a 5 h -> 4 h step. Money effect bounded: StockOracle.price Stale check (:214) fails closed 1 h sooner; StockOracle.sync STEP_SETTLE (:253) advances baseMultiplier up to 1 h of open time early per step boundary. No price moves.
- **Fix:** In _validate(SET_OFFSETS) refuse an entry whose fromDay is not a Saturday/Sunday/Monday-after-weekend boundary (require (fromDay+4)%7 in {0,1,6}, i.e. the step falls inside a weekend), or in openTime clip each day's wind…
- **Test ran:** forge 1.9.0 --use solar, test/scratch/Cal.t.sol (StockOracleBase), --fuzz-runs 5000
- **Result:** [FAIL: openTime(a, b) <= b - a: 7200 > 3600] test_P3_offsetStepDoubleCounts() (gas: 296625)

- **Test source:** ⟨not in merge-05 (1632 chars in the item result); line shortened by this write-up⟩

#### 4. [low] GPA-1 — House SET_DEPTH (kind 16) accepts any uint256 at propose; its _apply overflows in depthRule() (depthK x depthIMD) on a house without ImdDepth: accepted at propose, Panic 0x11 at apply (alone and in a BATCH). The same unbounded value is accepted from the deployer at genesis and makes risk(depthIlk) / depthLine() panic.

- **Item:** gov-propose-apply
- **Property:** P3 (no arithmetic over payload fields in any _apply overflows for a value _validate accepts); P1 (a payload passing propose applies, alone and in a BATCH)
- **Claim:** C1 (find another propose-accepted / apply-dead payload beyond the 2 RETIRE_SLEEVE_TOKEN rows and house SET_OTHER_IMD)
- **Files:** `src/house/ParametersRules.sol:65`, `src/house/ParametersRules.sol:66`, `src/house/ParametersRules.sol:314`, `src/house/ParametersRules.sol:317`, `src/house/ParametersRules.sol:319`, `src/house/ParametersBase.sol:461`, `src/house/ParametersBase.sol:467`, `src/house/ParametersBase.sol:480`, `src/house/ParametersBase.sol:488`, `src/house/Parameters.sol:93`, `src/house/Parameters.sol:99`, `src/house/Parameters.sol:323`, `src/house/Ledger.sol:290`, `src/house/earn/LoopVault.sol:341`, `src/house/Parameters.sol:406`
- **Sequence:** (a) House Parameters with depthIlk set and no ImdDepth (StageHouse/StageGenesis run _stageDepth only when cfg.depth.enabled; then depthIMD() returns the posted depthCap). Safe proposes SET_DEPTH(depth) with depth > type(…
- **Expected:** Every SET_DEPTH value _validate accepts applies (or is refused at propose); setGenesisDepthRule refuses a depth that makes depthRule()/depthLine() overflow.
- **Actual:** testFuzz_setDepthAppliesForEveryAcceptedValue fails with panic 0x11 (counterexample depth=8.387e61, batch=true); test_setDepthMaxPassesProposeDiesAtApply, test_depthK0ThenHugeDepthBlocksKRaise, test_genesisDepthUnbounded…
- **Reachable at deploy:** Only on a house deployed without ImdDepth (cfg.depth.enabled false; script/house/DeployConfig.sol:1340 copies it from the chain config). With ImdDepth, depthIMD() = min(measured, depthCap) and no overflow occurs. Needs a Safe proposal of an absurd value (>1e59) or the deployer before seal; no funds move; the governor repairs (b)/(c) instantly with postLowerDepth. Severity low (governance liveness / temporary DoS of the depth type's borrow and LoopVault paths in (c)).
- **Fix:** Bound depth at propose and at genesis like otherLines: in ParametersRules SET_DEPTH and setGenesisDepthRule refuse depth > type(uint128).max (depthK <= 1e18 then cannot overflow). Generally: make checkBatch / a single-pr…
- **Test ran:** forge 1.8.5, solc 0.8.26 on pragma-rewritten copy of ff1c192 (see forge field): forge test --match-path t/House.t.sol (fuzz runs 512)
- **Result:** [FAIL: panic: arithmetic underflow or overflow (0x11); counterexample: args=[83874635335900888156104634742579942706925873704699623142277783 [8.387e61], true]] testFuzz_setDepthAppliesForEveryAcceptedValue(uint256,bool); [PASS] test_setDepthMaxPassesProposeDiesAtApply (gas: 311437); [PASS] test_depth…

- **Test source:** ⟨not in merge-05 (5040 chars in the item result); line shortened by this write-up⟩

#### 5. [low] GIA-1 — Parameters.lowerCap (core and house) reverts OutOfBounds whenever the live low price is above 100x the cap the Safe asks: a Chainlink spike blocks the instant cap at the true price, and the pending SET_CAP raise it would have dropped survives and can be applied by anyone

- **Item:** gov-instant-acts
- **Property:** P1 (lands at once in any state; no outsider's action makes it revert) and P2 (drops its kind's pending loosening)
- **Claim:** C1 (instant act under oracle spike), C4
- **Files:** `src/Parameters.sol:137`, `src/Parameters.sol:139`, `src/Parameters.sol:140`, `src/house/Parameters.sol:195`, `src/house/Parameters.sol:197`, `src/ParametersBase.sol:312`, `src/ParametersBase.sol:316`
- **Sequence:** 1) The Safe has a cap of 3,000 on ETH and a pending SET_CAP(ETH, 3,500). 2) The ETH median feed (in the threat model: a Chainlink spike) prints more than 100x the true 2,000. _liveLow returns the median: it falls back to…
- **Expected:** lowerCap(ETH, x) lands at min(cap, x) and drops the pending SET_CAP of ETH in any oracle state. A cap is a ceiling, so a low cap is always the safe direction.
- **Actual:** It reverts for every x < liveLow/100. At a k-fold spike (k > 100) the Safe can only cap at liveLow/100 = (k/100) x the true price or more. The pending raise is not dropped. The fuzz test with spike factors 101..1e6 shows…
- **Reachable at deploy:** yes: every type with a live feed. Mitigation available to the Safe: lowerLine(ilk, 0) still lands (it reads no price) and stops new draws, so the loss is bounded to a cap the Safe cannot set, not to unbounded minting. Hence low.
- **Fix:** Run _cancelPending(SET_CAP, ilk) first, and make the unit-error guard independent of the live price, e.g. refuse only cap_ == 0 or compare against a stored reference (the cap or the price at the last SET_CAP/genesis), or…
- **Test ran:** forge 1.9.0 + solar 0.3.0-dev (Solidity 0.8.38), forge test --use <solar> --match-path test/scratch/<file> --fuzz-runs 256, local (no fork); file InstantActs.t.sol + InstantActs2.t.sol
- **Result:** [PASS] ScratchParamsSpike.testFuzz_lowerCapRevertsUnderASpike(uint256) (runs: 256) shows the revert and the surviving raise for every spike factor 101..1e6. [FAIL: OutOfBounds(); counterexample: args=[340282366920938463463374607431768211455]] ScratchParamsSpikeProperty.testFuzz_P1_lowerCapLandsInAny…

- **Test source:** ⟨not in merge-05 (2440 chars in the item result); line shortened by this write-up⟩

#### 6. [low] GIA-2 — Before seal, the deployer key (wirer) re-opens the Safe's instant lowers with the genesis setters: setGenesisCap (including 0 = no ceiling) and setGenesisExoticMargin overwrite a lowerCap / lowerExoticMargin at once, without a 48 h proposal

- **Item:** gov-instant-acts
- **Property:** P2 (nothing re-opens what an instant act closed except a new 48 h proposal), against 'the deployer until sealed'
- **Claim:** C4
- **Files:** `src/Parameters.sol:85`, `src/Parameters.sol:94`, `src/Parameters.sol:137`, `src/Parameters.sol:165`, `src/house/Parameters.sol:125`, `src/house/Parameters.sol:82`, `src/house/Parameters.sol:93`, `script/deploy/StageGenesis.sol:79`
- **Sequence:** Stages 1-3 add the genesis types and caps. The Parameters governor is the Safe, and its instant acts are live before seal. The Safe calls lowerCap(ETH, x) and lowerExoticMargin(m). In the same block, or in any block befo…
- **Expected:** The Safe's lower stands until a 48 h proposal raises it, or the genesis setters cannot raise a value the Safe lowered.
- **Actual:** The cap is removed (cap 0 = none) and the margin is raised to its maximum after the Safe lowered them, with no proposal. The house setters setGenesisCap, setGenesisDepthRule and setGenesisChainLine have the same pattern …
- **Reachable at deploy:** only in the deploy window between the first genesis setter and seal(). The wirer is a one-shot key in the threat model ('the deployer until sealed').
- **Fix:** Have every genesis setter only lower what an instant act already lowered: take min with the current value once the governor has acted, or keep a per-field flag set by the instant act. Or refuse instant acts before seal, …
- **Test ran:** forge 1.9.0 + solar 0.3.0-dev (Solidity 0.8.38), forge test --use <solar> --match-path test/scratch/<file> --fuzz-runs 256, local (no fork); file InstantActs3.t.sol
- **Result:** [FAIL: cap re-opened: 115792089237316195423570985008687907853269984665640564039457584007913129639935 > 999980000944728738879523; counterexample: args=[944728738879522, 1157...9932]] ScratchDeployerUndo.testFuzz_P2_wirerUndoesInstantLowersBeforeSeal(uint256,uint256) (runs: 0)

- **Test source:** ⟨not in merge-05 (1332 chars in the item result); line shortened by this write-up⟩

#### 7. [low] GLP-2 — A yieldFee raise is retroactive on unharvested yield and can make a healthy position liquidatable in the applying block

- **Item:** gov-live-positions
- **Property:** P1; same RISK_GRACE guarantee (src/ParametersBase.sol:213)
- **Claim:** C1
- **Files:** `src/LedgerBase.sol:394`, `src/LedgerBase.sol:446`, `src/ParametersRules.sol:154`
- **Sequence:** Yield type, yieldFee 0, a position with unharvested yield (share rate above its yieldMark). Safe's SET_RISK raises yieldFee (<= 25%); it matures. Health is judged on the state after the pending harvest, at the fee in for…
- **Expected:** Yield earned before the apply is charged the fee in force when it was earned (the apply harvests / snapshots first), and no apply flips an open position to liquidatable.
- **Actual:** Fuzz over the collateral price: first counterexample at price 92.946 (position opened at 100, rate +20% unharvested): healthy before applyPending, unhealthy after, same block, same feeds.
- **Reachable at deploy:** yes on any type with a yieldRate, after one rule-abiding SET_RISK; bounded by 25% of the unharvested yield (anyone can harvest a position before the apply, which removes it)
- **Fix:** Version yieldFee with the liquidation risk (a raise binds after RISK_GRACE), or stamp the fee per position at each harvest so a new fee applies only to yield after the first harvest that follows the apply.
- **Test ran:** forge test --use solar --match-path test/scratch/GovLiveCore.t.sol -vv (forge 1.10.1, commit ff1c192)
- **Result:** [FAIL: P1: yieldFee raise made an open position liquidatable in the applying block; counterexample: args=[1032139217719657317987458100644941049]] testFuzz_F3_yieldFee_retroactive(uint256) (runs: 0) Logs: Bound result 92946172531936154760

- **Test source:** ⟨not in merge-05 (740 chars in the item result); line shortened by this write-up⟩

#### 8. [low] GLP-3 — The liquidator's only guard (minSeized) binds neither what it receives nor what it pays: a matured cut/chip or SET_TARGET change applied in front passes the guard

- **Item:** gov-live-positions
- **Property:** P1 (applied in front of any liquidator act); README.md:1180 states the guard only for a price update
- **Claim:** C1
- **Files:** `src/Liquidator.sol:150`, `src/LedgerSettlement.sol:156-157`, `src/LedgerSettlement.sol:136`, `src/ParametersRules.sol:154`, `src/ParametersRules.sol:179`
- **Sequence:** (a) SET_RISK raising cut (cut + chip <= 1e18) matures. A keeper quotes liquidate(id) and sends liquidate(id, minSeized = quoted seized). A stranger (or the block builder) puts applyPending(1) in front: seized is unchange…
- **Expected:** A liquidation executes as quoted or reverts: the caller can bound its payout and its repay; the borrower's liquidation size does not change inside the block of the liquidation.
- **Actual:** (a) quoted payout 8.0869 ETH, actual 7.9328 ETH at cut 0.5 -> 0.70, guard passed (fuzz over cut 0.55-0.9 fails on run 0). (b) quoted repay 4,239.46 / seized 3.355, actual repay 10,012.33 / seized 7.923.
- **Reachable at deploy:** (a) yes after a rule-abiding SET_RISK; (b) only once a target buffer is set (no setGenesisTarget call in script/: day-1 buffers are 0, so it needs a SET_TARGET first)
- **Fix:** liquidate/bite(id, minSeized, minPayout, maxRepay) checked against what the Ledger returns (seized - toTreasury - toMarker and repaid); version cut/chip/targetBuffer with mat/chop if the borrower side should also keep th…
- **Test ran:** forge test --use solar --match-path test/scratch/GovLiveCore.t.sol -vv (forge 1.10.1, commit ff1c192)
- **Result:** [FAIL: P1: guard passed, payer received less than quoted: 7932847181233593788 < 8086883049208250935; counterexample: args=[481304084]] testFuzz_F2_cutRaise_guardPasses(uint64) (runs: 0) | [FAIL: P1: the liquidation the keeper quoted is not the one he paid; the borrower pays chop on all debt: 1001233…

- **Test source:** ⟨not in merge-05 (2279 chars in the item result); line shortened by this write-up⟩

#### 9. [low] GLP-4 — MorphoLender APPROVE has no order-independent stop: applied by a stranger in front of the Safe's cancel, the market is listed for life and the allocator can lend into it at once

- **Item:** gov-live-positions
- **Property:** P1 (applied in front of any Safe act); the class fixed elsewhere by 'the lower always lands' (GovernedByKind.sol:74-76 comment)
- **Claim:** C1
- **Files:** `src/morpho/MorphoLender.sol:318-319`, `src/morpho/MorphoLender.sol:241-248`, `src/morpho/MorphoLender.sol:336`, `src/GovernedByKind.sol:83-85`
- **Sequence:** APPROVE(market, cap) is pending and matured; the Safe learns the market must not go live (wrong oracle, wrong LLTV) and sends cancel(APPROVE). A stranger (or the allocator, an adversary in the threat model) applies first…
- **Expected:** One Safe transaction leaves a withdrawn market unlendable whichever side of a stranger's applyPending it lands on.
- **Actual:** strangerFirst = true: marketCount 4 after the Safe's cancel; allocator's supply(3, 100,000e18) succeeds. strangerFirst = false: lowerCap(3, 0) reverts.
- **Reachable at deploy:** yes on 4663 after the first APPROVE proposal; loss bounded by the proposed cap and the lender's hub row
- **Fix:** An instant `refuse(Id id)` (onlyGovernor) that never reverts: _clear(APPROVE) if the pending payload names id, else if indexOf[id] != 0 set that row's cap to 0 (and clear its RAISE_CAP); or make lowerCap take the market …
- **Test ran:** forge test --use solar --match-path test/scratch/GovLiveLender.t.sol -vv
- **Result:** [PASS] testFuzz_H2_lowerWins(uint128,uint128,bool,uint128) (runs: 256) | [FAIL: next call did not revert as expected] test_F5_allocatorLendsIntoCancelledMarket() | [FAIL: P1: the market the Safe cancelled is listed for life: 4 != 3; counterexample: args=[true]] test_F5_approve_noOrderIndependentStop…

- **Test source:** ⟨not in merge-05 (1770 chars in the item result); line shortened by this write-up⟩

#### 10. [low] GLP-5 — MarketCalendar2 SET_OFFSETS: the same matured proposal gives a different table depending on the UTC day it is applied; an entry it was written to replace becomes permanent at its fromDay

- **Item:** gov-live-positions
- **Property:** P1 (applied by anyone at any moment)
- **Claim:** C1
- **Files:** `src/stocks/MarketCalendar2.sol:288-290`, `src/stocks/MarketCalendar2.sol:298-301`, `src/stocks/MarketCalendar2.sol:268`
- **Sequence:** The table holds a wrong future entry (T+5: 5 h, a week before DST really ends). The Safe proposes the correction at once (the new future part: [T+12: computed rule]); it matures on day T+4 14:00 UTC. Applied before T+5 0…
- **Expected:** A proposal applies to the same result at any moment of its 14-day window, or reverts when the state it was validated against is gone.
- **Actual:** offsetOf(T+7) = 14400 when applied at the ETA, 18000 when applied later (first fuzz counterexample), and session(Mon 2026-10-26 16:30 New York) = REGULAR.
- **Reachable at deploy:** needs a wrong offset entry first (a Safe mistake inside its rules) and an apply that slips past the entry's fromDay
- **Fix:** Bind the payload to the table it replaces: carry the expected kept count (or the hash of the kept entries) in SET_OFFSETS and revert at apply if `_kept(today)` differs; the Safe then re-proposes knowingly.
- **Test ran:** forge test --use solar --match-path test/scratch/GovLiveCal.t.sol -vv
- **Result:** [FAIL: P1: the same proposal, applied later, leaves the wrong offset in force for good: 18000 != 14400; counterexample: args=[115792089237316195423570985008687907853269984665640564039457584007913129639933]] testFuzz_F6_offsetsApplyDate(uint256) (runs: 0) Logs: session kind at 16:30 New York, after t…

- **Test source:** ⟨not in merge-05 (2114 chars in the item result); line shortened by this write-up⟩

#### 11. [low] GLP-6 — House SET_MAX_LULL lowered: a marked NHI position loses the grace it was given at the mark, in the applying block

- **Item:** gov-live-positions
- **Property:** P1
- **Claim:** C1
- **Files:** `src/house/Liquidator.sol:143-144`, `src/house/Liquidator.sol:119`, `src/house/Pricer.sol:94`, `src/house/ParametersRules.sol:305`
- **Sequence:** NHI-linked type, maxLull 6 h. A position is barked: graces[id].end = now + 6 h and bite reverts InGrace. A matured SET_MAX_LULL(0) is applied by the keeper, who bites in the same block: `until = min(graces[id].end, m.at …
- **Expected:** A grace given at the mark runs to the end stored with the mark; a lower maxLull applies to later marks.
- **Actual:** bite reverts InGrace before the apply and succeeds after it in the same block, 6 h early: repaid 20,024.66, seized 8,009.87 sIMD (chop 20%).
- **Reachable at deploy:** no: the staged house sets maxLull 0 (script/house/deploy/StageTypes.sol:71) and stages no NHI type; it needs SET_MAX_LULL up and an ADD_ILK with an nhi feed first
- **Fix:** `until = graces[id].end` for a mark made before the change (store the lull in force at the mark; a lower maxLull never shortens a running grace).
- **Test ran:** forge test --use solar --match-path test/house/scratch/GovLiveHouse.t.sol -vv
- **Result:** [FAIL: P1: a governed change made an open house position liquidatable in the applying block; counterexample: args=[0, 0]] testFuzz_F1h_skewRaise_noGrace(uint64,uint256) (runs: 0) | [FAIL: P1: bitten in the block of the apply, 6 h before the grace given at the mark ends: 8009865115406267592419 != 0] …

- **Test source:** ⟨not in merge-05 (4137 chars in the item result); line shortened by this write-up⟩

#### 12. [info] F2 — Sheet P3 does not describe the code: openTime returns type(uint256).max for a span over MAX_SPAN (14 days), which exceeds b - a

- **Item:** stock-calendar
- **Property:** P3
- **Claim:** P3 openTime never exceeds b - a
- **Files:** `src/stocks/MarketCalendar2.sol:54-55`, `src/stocks/MarketCalendar2.sol:138`
- **Sequence:** openTime(a, a + 14 days + 1) for any a.
- **Expected:** <= 1209601 per the sheet
- **Actual:** type(uint256).max (documented at :54 'a longer one reads as type(uint256).max')
- **Reachable at deploy:** yes, by design. Effect fail-closed: StockOracle.price treats it as Stale (:214) and sync rolls the step base (:253) only after >14 days wall time, which is >= STEP_SETTLE open time anyway unless a >14-day closure. No money effect found; the property text should read 'never exceeds b - a, or is max when b - a > MAX_SPAN'.
- **Fix:** Amend P3 (or cap at b - a instead of max; callers compare against MAX_AGE/STEP_SETTLE which are below 14 days, so returning b - a would be equivalent for them).
- **Test ran:** forge 1.9.0 --use solar, test/scratch/Cal.t.sol (StockOracleBase), --fuzz-runs 5000
- **Result:** [FAIL: openTime(a, b) <= b - a: 115792089237316195423570985008687907853269984665640564039457584007913129639935 > 1209601] test_P3_maxSpanCliff() (gas: 10486)

- **Test source:** ⟨not in merge-05 (1004 chars in the item result); line shortened by this write-up⟩

#### 13. [info] GTP-1 — ImdBridge BATCH: every item is validated against the state before the batch, then the items are applied one by one, so a BATCH that passes propose and the apply-time re-validation can revert in _apply

- **Item:** gov-timelock-pending
- **Property:** P1 (a payload passing propose applies, alone and in a BATCH)
- **Claim:** C1
- **Files:** `src/bridge/ImdBridge.sol:899`, `src/bridge/ImdBridge.sol:916`, `src/bridge/ImdBridge.sol:981`, `src/bridge/ImdBridge.sol:1130`, `src/bridge/ImdBridge.sol:1173`
- **Sequence:** Safe pause(HOME); propose BATCH[ENDPOINT_SKIP(HOME,s,1), ENDPOINT_SKIP(HOME,s,1)]. _validate checks each item with _check(items[i], items) against the endpoint's state before the batch, so nonce 1 == inboundNonce+1 passe…
- **Expected:** A BATCH that passes _validate at propose and again at apply applies. Otherwise _validate should refuse it: the items should be checked in sequence, or duplicate endpoint acts refused as SET_PATH/library duplicates are (I…
- **Actual:** applyPending() reverts LZ_InvalidNonce(1) in the second item. No money moves. The endpoint clean-up for a paused path is delayed by at least one more 48 h proposal, and the path stays paused that long (it holds honest in…
- **Reachable at deploy:** true
- **Fix:** In ImdBridge._validate, refuse two items of kind ENDPOINT_SKIP/NILIFY/BURN with the same (eid, sender, nonce), as is already done for SET_PATH and library pins. Alternatively, validate a BATCH by simulating its items in …
- **Test ran:** true
- **Result:** [FAIL: LZ_InvalidNonce(1)] test_C1_batchPassesProposeFailsAtApply() (gas: 635066); trace: MockLzEndpoint.skip <- ImdBridge.applyPending. [PASS] test_C1_control_singleSkipApplies() (gas: 299726). MockLzEndpoint.skip has the EndpointV2 rule n == inboundNonce+1.

- **Test source:** ⟨not in merge-05 (851 chars in the item result); line shortened by this write-up⟩

#### 14. [info] GTP-2 — C3 does not describe the code: a tighten failing a multi-path SET_DELAY is not the only liveness loss of the one-slot contracts. pause(eid) and closeDay(day) drop a whole multi-item proposal, including items for other paths and days

- **Item:** gov-timelock-pending
- **Property:** P2 / C3
- **Claim:** C3
- **Files:** `src/bridge/ImdBridge.sol:694`, `src/bridge/ImdBridge.sol:751`, `src/stocks/MarketCalendar2.sol:233`, `src/stocks/MarketCalendar2.sol:242`
- **Sequence:** (a) The bridge has BATCH[SET_FEE(30184,5), UNPAUSE(HOME)] pending. The Safe calls pause(HOME), and _drop(UNPAUSE, HOME) cancels the whole BATCH, so path 30184's change is lost. voidPayload(h) and cancelClaim(eid) drop a …
- **Expected:** Per C3, only a tighten fails a queued multi-path change. README:1104 covers only that case: '- One pending proposal slot is shared by every path (a `tighten` fails a multi-path `SET_DELAY` BATCH).'
- **Actual:** applyPending reverts NothingPending: the other path's fee and the other day's status are never applied. This is liveness only. The drops are the intended conservative side, and they are documented in code comments, not i…
- **Reachable at deploy:** true
- **Fix:** Document these routes in the README known issues, or drop only the matching item. The latter is not possible with one slot, so the doc fix is enough.
- **Test ran:** true
- **Result:** [FAIL: NothingPending()] test_C3_closeDayDropsOtherDays() (gas: 1852307); [FAIL: NothingPending()] test_C3_pauseDropsOtherPathsChange() (gas: 534374)

- **Test source:** ⟨not in merge-05 (1853 chars in the item result); line shortened by this write-up⟩

#### 15. [info] GLP-7 — Core rateFloor raise does not reach open positions: they keep borrowing new debt below the floor (the core has no `lift`, the house has)

- **Item:** gov-live-positions
- **Property:** P1 (rateFloor: 'lowest borrower-set annual rate', src/ParametersBase.sol:62)
- **Claim:** C1
- **Files:** `src/Ledger.sol:238-239`, `src/house/LedgerSettlement.sol:57`
- **Sequence:** Position opened at 1% under floor 1%. SET_RISK raises rateFloor to 20%. A newcomer at 1% is refused (RateOutOfRange); the old position draws 400,000 more at 1%: the floor is checked only `if (!hadDebt)`. Sub-floor positi…
- **Expected:** No new debt is issued below the floor in force (or a permissionless lift as in the house).
- **Actual:** adjust(+400,000e18) at 1% succeeds under a 20% floor.
- **Reachable at deploy:** yes after a SET_RISK raising rateFloor
- **Fix:** In `_adjust`, when dDebt > 0 and the position's rate is below the floor, move it to the floor (the house's `lift` rule), or port `lift` to the core.
- **Test ran:** forge test --use solar --match-path test/scratch/GovLiveCore.t.sol -vv (forge 1.10.1, commit ff1c192)
- **Result:** [FAIL: next call did not revert as expected] test_F4_rateFloor_topUpBelowFloor()

- **Test source:** ⟨not in merge-05 (800 chars in the item result); line shortened by this write-up⟩

#### 16. [info] TA-1 — A per-id PermitOperator signature is not bound to the transfer epoch: a pre-sale signature revives when the position comes back, unlike an approveOperator grant

- **Item:** token-authorizations
- **Property:** P3 / C6
- **Claim:** C6: 'A transfer of the NFT ends every per-id grant (epochOf): show a grant or a signature from an earlier owner that still acts after a transfer'. NatSpec src/PositionNFT.sol:27: 'a grant never comes back when a position returns to an earlier owner'.
- **Files:** `src/PositionNFT.sol:52`, `src/PositionNFT.sol:168-174`, `src/PositionNFT.sol:213-221`, `src/PositionNFT.sol:236-243`, `src/PositionNFT.sol:145-158`, `src/house/PositionNFT.sol:52 (byte-identical file)`
- **Sequence:** 1) alice owns id X and signs PermitOperator(X, op, WITHDRAW_ANY, nonce n, long deadline), not yet submitted; she also grants it with approveOperator. 2) alice sells X to bob (epochOf[X]++). Both are dead while bob owns X…
- **Expected:** Per-id grants, given directly or by signature, end at a transfer and do not come back when the position returns (src/PositionNFT.sol:27).
- **Actual:** The direct grant lapses, but the signed grant and BorrowFor do not: they bind (owner, id, nonce, deadline) only, so they work again whenever the signer owns the id again and nonces[owner] is still n. The signature is sti…
- **Reachable at deploy:** true
- **Fix:** For id != 0, add epochOf[id] to the PermitOperator and BorrowFor structs (e.g. 'uint256 epoch' read at verify time), or document that signatures outlive a sale and must be cancelled with bumpNonce before selling.
- **Test ran:** forge 1.9.0 has no `--use solar` (answers: `solc` "solar" does not exist) and solc 0.8.38 is not installed; ran with the installed solc 0.8.28 (via_ir, cancun) on a local copy where only `pragma solidity 0.8.38` was relaxed to ^0.8.24. No source line changed.
- **Result:** [FAIL: pre-sale per-id PermitOperator revived after a transfer: 32 != 0] test_core() (gas: 2657841)
[FAIL: pre-sale per-id PermitOperator revived after a transfer: 32 != 0] test_house() (gas: 2657914)
Suite result: FAILED. 0 passed; 2 failed. The full-system version (TokenAuth.t.sol test_C6_permitOp…

- **Test source:** ⟨not in merge-05 (2039 chars in the item result); line shortened by this write-up⟩

## 3. Refuted and not-checked claims (every claim row whose result is not "holds")

A "refuted" row is sometimes a defect (tied to a finding id in its evidence) and sometimes a failed sheet statement; a row without a finding id is not counted in §1. Rows are verbatim up to `⟨cut⟩` (this write-up, at 95 characters); other cuts are the merge's own.

### merge-01 (58 claim rows, 9 not "holds")

| item | claim | result | evidence |
|---|---|---|---|
| hub-reserve-low-water | C2 | **refuted** | In reserve units it holds: a park from before the  ⟨cut⟩ |
| brake-fee-base | C2 | **refuted** | A cheaper grief than 'one upfront fee or module fees' exi ⟨cut⟩ |
| brake-fee-base | C4 | **refuted** | Not only the first 1-2 h of a chain: any time the supply  ⟨cut⟩ |
| brake-exotic-margin | P1-doc | **refuted** | README:21 says the limit is `unbackedBrake x cir ⟨cut⟩ |
| core-ledger-positions | C5 | **refuted** | setRate itself holds (NotOwner at LedgerSettlement ⟨cut⟩ |
| core-yield-harvest | C3 | **refuted** | F1: on the Base leg a negative answer is read as 2^25 ⟨cut⟩ |
| core-yield-harvest | C6 | **refuted** | test/invariant/Invariants.t.sol harvest handler (line ⟨cut⟩ |
| core-liquidation | C4 | **refuted** | A builder/sequencer cannot seize earlier by delaying th ⟨cut⟩ |
| core-backstop-sleeve | C5 | **refuted** | Invariant: while ledger.totalBadDebt() != 0, Treasu ⟨cut⟩ |

### merge-02 (51 claim rows, 9 not "holds")

| item | claim | result | evidence (item's words) |
|---|---|---|---|
| stable-refusal-halt (code) | C4 | **not-checked** | [fork]/[data] NOT RUN (no fork run; no fo ⟨cut⟩ |
| stable-gas-starvation (code) | C2 | **not-checked** | [fork] NOT RUN: no mainnet RPC used; fo ⟨cut⟩ |
| stable-exits-liquidity | C3 | **refuted** | A state exists (finding SEL-1): any successful pu ⟨cut⟩ |
| stable-exits-liquidity | C4 | **not-checked** | [fork] NOT RUN: no fork RPC used in this run  ⟨cut⟩ |
| stable-deposits-caps | C2 | **refuted** | Finding SDC-1: the guard at :347 reads the vault on ⟨cut⟩ |
| stable-relist-band-gov | C1 | **refuted** | The flags halted / bandClosed are cleared only by ⟨cut⟩ |
| stable-relist-band-gov | C4 | **not-checked** | [data] NOT RUN: no archive RPC used in this r ⟨cut⟩ |
| peg-toll-hook | C2 | **refuted** | Split: see F1 (14.26% of the toll at -1.05%, 30% with two  ⟨cut⟩ |
| house-ledger-spoke | C4 | **not-checked** | [fork] NOT RUN (needs the renounced StakedIMD at  ⟨cut⟩ |

### merge-03 (49 claim rows, 12 not "holds")

| item | claim | result | evidence (copied, cut short) |
|---|---|---|---|
| house-edge-first-loss | C3 | **refuted** | The zero-loss case is fixed (Backstop.sol:638 `if  ⟨cut⟩ |
| house-pricer-liquidation | C2 | **refuted** | otherLines bound matches SET_OTHER_IMD (Paramet ⟨cut⟩ |
| house-pricer-liquidation | C3 | **refuted** | Two steps between one consumer's reads < maxAge ⟨cut⟩ |
| house-pricer-liquidation | C6 | **not-checked** | Proposed invariant (not run as an invariant ⟨cut⟩ |
| house-swarmfeed | C1 | **refuted** | No way-back exists at this commit: grep for _returnAncho ⟨cut⟩ |
| house-swarmfeed | C3 | **refuted** | Incomplete as written: the gate (SwarmFeed.sol:494) is o ⟨cut⟩ |
| house-swarmfeed | C4 | **refuted** | ONE INVARIANT: for every pair of times s<t with t-s <= m ⟨cut⟩ |
| house-proven-pool-feeds | C1 | **refuted** | FeedTraits users in src/: Pricer.sol (:105,:108, ⟨cut⟩ |
| house-proven-pool-feeds | C2 | **refuted** | Twin rule runs only for a spot with the proven t ⟨cut⟩ |
| house-proven-pool-feeds | C4 | **refuted** | No day-1 house leaf reaches _tickClock: HouseCon ⟨cut⟩ |
| house-seats | C3 | **refuted** | Holds when every attestation is poked (testFuzz_fallCapPoked ⟨cut⟩ |
| house-seats | C4 | **refuted** | HS-3: take + re-deposit + claim credits the buyer. Without a ⟨cut⟩ |

### merge-04 (50 claim rows, 10 not "holds")

| Item | Claim | Result | Evidence (short; full text in the item file) |
|---|---|---|---|
| bridge-limiter | P1-bound-text | refuted | See above (info). |
| bridge-hold-drop | C4 | **refuted** | F1 (junk/1-bound hold). |
| bridge-incident-acts | C1 | **refuted** | BIA-F1, BIA-F2; the named-RELEASE case is tested (` ⟨cut⟩ |
| bridge-incident-acts | C2 | holds (confirmed defect) | BIA-F2. The ENDPOINT_* re-proposal var ⟨cut⟩ |
| bridge-incident-acts | C4 | **refuted** | INV-SAFE fails (BIA-F1/F2). Proposed design: statel ⟨cut⟩ |
| bridge-supply-isolation | C2 | not-checked | [fork] NOT RUN (public RPC refused archive state ⟨cut⟩ |
| stock-oracle-s-session | F4 | **refuted** | SOS-1 (holds with SESSION_ROUNDS off). |
| stock-oracle-s-session | C2 | not-checked | [data] NOT RUN. |
| stock-oracle-s-session | FILES-StageChain | **refuted** | See above. |
| stock-multiplier-freeze | C5 | **refuted** | Invariants (I)+(II) are not sufficient; the base ⟨cut⟩ |

### merge-05 (50 claim rows, 14 not "holds")

| item | claim | result | evidence |
|---|---|---|---|
| stock-liquidator | C3 | refuted | F1 (one wrong LOW round): price = min(a0,a1) <= latest answ ⟨cut⟩ |
| gov-propose-apply | C1 | refuted | Another short row exists: house SET_DEPTH (GPA-1), accepte ⟨cut⟩ |
| gov-propose-apply | C2 | refuted | Same kind twice in a BATCH is NOT refused: _kindsOf only ORs bits (ParametersBase.sol:265, house :365) and _validate has no duplic… |
| gov-timelock-pending | C1 | refuted | Fuzzed propose->apply (256 runs each, apply by a strang ⟨cut⟩ |
| gov-timelock-pending | C3 | refuted | The one-slot contracts are ImdBridge.sol:177, MarketCal ⟨cut⟩ |
| gov-timelock-pending | C5 | refuted | No setGenesis* function exists in any family-2 file (Go ⟨cut⟩ |
| gov-instant-acts | C1 | refuted | Instant acts in src/ and the state they read. MinterHub: lo ⟨cut⟩ |
| gov-instant-acts | C2 | refuted | Wording: MorphoLender has no cancelForce. cancelForce is sr ⟨cut⟩ |
| gov-instant-acts | C4 | refuted | ONE invariant for every route. For each instant act A that  ⟨cut⟩ |
| gov-live-positions | C1 | refuted | P1 does not hold. The next sites after the ones the sheet ⟨cut⟩ |
| gov-live-positions | C3 | refuted | No contract here has one invariant that covers every kind ⟨cut⟩ |
| token-authorizations | C6 | refuted | Mostly holds. testFuzz_P3_rightsExact (256 runs, random ⟨cut⟩ |
| x-supply-identity | C4 | refuted | The hub's counters move by exactly the token amount of eac ⟨cut⟩ |
| x-deployer-oneshot | C4 | refuted | True for script/deploy/* (core: only reads are chain/code ⟨cut⟩ |

### merge-04 notes with no failing test (verbatim)
| Item | Id | What | Status |
|---|---|---|---|
| bridge-limiter | P1-bound-text | The bound stated in the sheet's P1 and at `ImdBridge.sol:1276-1281` (L_old + max rate x 4 d <= B) is false for a lower that raises the rate. Example: 63,636/7 d -> 1,030/1 h gives 162,516 > 100,000 (`test_statedBoundForALowerExceedsB` PASS). No trip results, because a lower forces a >= 96 h pause (`test_P1_tightestLowerDoesNotTrip` PASS). | refuted; info; no failing test |
| stock-oracle-s-session | FILES-StageChain | `script/deploy/StageChain.sol:63` passes the pulse, but `_stageStocks` (`:40`) has no caller in `script/`. The `script/launch/Plan.s.sol` named at `StageChain.sol:20` is not in the tree, so the pulse each 4663 oracle gets cannot be checked end to end. The merge confirmed both facts. MorphoLender APPROVE does not check pulse (README:834). | refuted (sheet route does not exist); unverified |
| bridge-incident-acts | C1 sub-case | `propose(SET_DELAY shorter)` (`:1035`) and `propose(SET_PATH lowering inLimit)` (`:936`), in a batch that relies on a still-paused path without its own pause(), revert after a stranger applies a matured UNPAUSE. "Read from the code, not tested." | unverified |
| bridge-instant-allowance | C3 note | README:1563 "UNPAUSE is refused on an open path (`PathOpen`)" is stale: the code accepts it as a no-op (`:1042-1044`, `:1226`). `BridgeBatch.s.sol:128` "full windows" wording contradicts README:752. Some NatSpec is misplaced (`:627`/`:635`, `:821-823`/`:833`). | documentation only |

**Write-up note on gov-propose-apply C2 (merge-05 row above).** The sheet claim is "C2 A BATCH containing the same kind twice, or a retired kind nested, is refused"; merge-05 records it as refuted ("Same kind twice in a BATCH is NOT refused: _kindsOf only ORs bits (ParametersBase.sol:265…") but gives it no finding id, severity, money effect or test. The rest of that evidence is cut in merge-05. This report therefore cannot say whether a duplicate kind costs money, and does not count it as a finding; it is an open item for the requester.

## 4. Properties that hold, with what was tried

Copied from each merge. A row tagged **[partial — finding X]** names a property that a §2 finding breaks for the item: the merge lists it as holding only in the scope of what was tried, not in full. Each row keeps item and property id; the property's wording (in the sheet) is dropped by this write-up where marked †, and the "tried" text is cut after 40 characters at ✂; other cut marks are the merge's own.

### merge-01

- **hub-reserve-low-water P1**† no reserve kind applies on imdUSD parked✂ **[partial — finding F1]**
- **hub-reserve-low-water P2**†  Invariant flags 1 (any reserve rise che✂
- **hub-rows-frozen-loss P1**†  mint checks all three on the hub's own ✂
- **hub-rows-frozen-loss P2**†  burn (src/hub/MinterHub.sol:185-193) re✂
- **hub-rows-frozen-loss P3**†  UNFREEZE is the only writer of frozen=f✂
- **hub-rows-frozen-loss P4**†  _coverFromReserve src/hub/MinterHub.sol✂
- **hub-rows-frozen-loss — Callers and readers of the row state (src/ and script/):**  Writers: only MinterHub. Spoke callers:✂
- **brake-fee-base P1**†  Model fuzz above (3000 runs): minted su✂ **[partial — finding BFB-1/BFB-2]**
- **brake-fee-base P2**†  Model fuzz kinds burnMint / mintBurn / ✂
- **brake-fee-base P3**†  testFuzz_P3_brakeExactAndRepayDepositLi✂
- **brake-exotic-margin P1**†  Holds for the hub term and for the char✂
- **brake-exotic-margin P2**†  testFuzz_P2_C2_sequences: 500 runs x 24✂
- **brake-exotic-margin P3**†  Margin fuzzed over the whole rule range✂
- **core-redeemer P1**†  Walk model (both walk tests): out*payou✂
- **core-redeemer P2**†  testFuzz_feeBaseNotDiluted (1000 runs):✂
- **core-redeemer P3**†  testFuzz_pulseGrace (1000 runs; silence✂ **[partial — finding core-redeemer-F1]**
- **core-redeemer P4**†  Walk model with random prices (80-120%)✂
- **core-ledger-positions P1**†  testFuzz_P1_randomSequence, 2000 runs x✂
- **core-ledger-positions P2**†  test_P2_exitUnderEveryStop: cap far bel✂
- **core-ledger-positions P3**†  testFuzz_P3_premiumExactAndOwnerOnly 20✂
- **core-ledger-positions P4**†  Upfront fee on every dDebt>0 (Ledger.so✂ **[partial — finding CLP-1]**
- **core-ledger-positions P5**†  AuditD1Layout PASS; forge inspect stora✂
- **core-yield-harvest P1**†  Holds for ERC-4626 and stEthPerToken le✂ **[partial — finding F1]**
- **core-yield-harvest P2**†  C5 fuzz (unpriced skip, repay to zero, ✂
- **core-yield-harvest P3**†  Liquidation and health view: _liqView/_✂ **[partial — finding F2]**
- **core-yield-harvest P4**†  testFuzz_P4_reserveBackedFallsOnlyByOwn✂
- **core-liquidation P1**†  C1/C3 sweep (3963 gas limits, 211-gas s✂
- **core-liquidation P2**†  Settles whole: any revert inside standi✂
- **core-liquidation P3**† only a poke ending a gap > gap opens a g✂
- **core-liquidation P4**† a refused cut or marker fallback is held✂
- **core-backstop-sleeve P1**†  invariant_P1_noActionMovesPpsInItsFavou✂ **[partial — finding CBS-2]**
- **core-backstop-sleeve P2**†  testFuzz_P2_retireReserveBound (512 run✂ **[partial — finding CBS-1]**
- **core-backstop-sleeve P3**†  testFuzz_P3_unpricedFailsClosed (512 ru✂
- **core-backstop-sleeve P4**†  testFuzz_P3_P4_bidBelowLowReverts: a re✂
- **core-pricer-feeds P1**†  testFuzz_chainlink; testFuzz_pricer wit✂ **[partial — finding F1]**
- **core-pricer-feeds P2**†  testFuzz_rate: random live-rate paths (✂
- **core-pricer-feeds P3**†  testFuzz_pricer: borrow <= low <= min(m✂

### merge-02

### core-loss-settlement (code reading only, no test)
- **P1**†  Code read of LedgerSettlement.liquidate✂
- **P2**†  Ledger.cover burns msg.sender's imdUSD ✂
- **P3**†  Enumerated Treasury exits: coverBadDebt✂
- **P4**†  _toTreasury keeps refused amount in the✂
### core-savings-migrator
- **P1**†  Repo suite test/unit/Savings.t.sol (PAS✂
- **P2**† toV2 mints only through hub.mint inside ✂
- **P3**†  ERC4626's _decimalsOffset()=6 (src/Savi✂
- **P4**† a v1 depeg reaches the hub only via the ✂
### x-event-records (code reading only, no test)
- **P1**†  Code reading of every writer/reader lis✂
### stable-refusal-halt (code reading only, no test)
- **P1**†  Code review only (forge 1.8.3, no test ✂
- **P2**†  Code review only: issuer pause -> probe✂
### stable-gas-starvation (code reading only, no test)
- **P1**†  Code reading of every _pull caller (red✂
- **P2**†  _view uses staticcall(VIEW_GAS,...) (61✂
### stable-exits-liquidity
- **P1**†  testFuzz_P1_stuckVaultIdleServes (256 r✂
- **P2**†  testFuzz_P2_noExtraction (256 runs x 8 ✂
- **P3**†  testFuzz_P3_slices (256 runs, 6-decimal✂
- **P4**†  Fails by 1 wei on pull exits (SEL-1). H✂
- **Writers/readers of the state the properties name:**  Writers of minted/booked/yieldBps/idle ✂
### stable-deposits-caps
- **P1**†  Only rebalance :350-351 moves idle into✂ **[partial — finding SDC-1]**
- **P2**†  test_P2_lowerCapsStopsBoth: lowerCaps t✂
- **P3**†  Fuzz asserts after each poke: hub.usedO✂
- **P4**†  test_C5_borrowedCaps computes LaunchPeg✂
### stable-relist-band-gov
- **P1**†  testFuzz_P1_relistOrderings (256 runs x✂
- **P2**†  test_P2_nothingReentersDuringSetYieldAp✂
- **P3**†  testFuzz_P3_nonPositiveRoundHolds (256 ✂ **[partial — finding SRBG-1]**
- **P4**†  Same fuzzes with every kind applied in ✂ **[partial — finding SRBG-1]**
### peg-toll-hook
- **P2**†  testFuzz_C3_sweepWhole (fuzzed excursio✂
- **P3**†  testFuzz_C5_onePool; constructor requir✂
- **P4**†  testFuzz_P4_notes and testFuzz_meter (2✂
- **P1**†  test_C1_edges, testFuzz_C2_towardAndExa✂
### house-ledger-spoke
- **P1**†  testFuzz_P1_P4_orderings: 1000 runs x 2✂
- **P2**† repay+withdraw, liquidation, cover need ✂
- **P3**†  test_P3_retiredAndNotHouseKindsRefusedA✂
- **P4**†  _checkBrake (src/house/LedgerBase.sol:3✂
- **P5**†  testFuzz_P5_liftAddsNoDebtChangesNoHeal✂

### merge-03

- **house-edge-first-loss P1**† Read Liquidator._cover (Liquidator.sol:2✂
- **house-edge-first-loss P1**† Fails: HEFL-2 (wait -> stale leg -> skip✂
- **house-edge-first-loss P2**† grep badDebt writers in src/house: decre✂
- **house-edge-first-loss P2**† In kind is after `if (!ledger.reporting(✂
- **house-edge-first-loss P3**† withdraw reverts FirstLossOwed on owedBa✂
- **house-backstop-sleeve P1**† testFuzz_P1_donation (1000 runs): attack✂
- **house-backstop-sleeve P2**† Read every one of the 8 reads: nav retur✂
- **house-backstop-sleeve P3**† Liquidator.bite runs open/room/liquidate✂
- **house-pricer-liquidation P1**† testFuzz_P1_conservativeLegs (256 runs o✂
- **house-pricer-liquidation P2**† Code review only (no v4 pool harness in ✂
- **house-pricer-liquidation P3**† testFuzz_P3_markAndSeize (256 runs, pric✂
- **house-pricer-liquidation P4**† Per epoch from the value held: holds (ea✂
- **house-swarmfeed P4**† 256-run fuzz over fromBlock/toBlock/span✂
- **house-swarmfeed P1**† 256-run fuzz, 6 steps with random dt in ✂
- **house-swarmfeed**, No lock-out of acceptance / honest liveness without an adversary:  Same fuzz: after any 6-step history the ✂
- **house-swarmfeed**, Writers/readers of the memory state:  Writers: _follow/_accept only (state: _v✂
- **house-proven-pool-feeds P3**† Ran the commit's own ProvenPoolPrice sui✂
- **house-proven-pool-feeds P3**† Code: a remote leaf with no block clock ✂
- **house-proven-pool-feeds P1**† Deployed sIMD spot is proven only throug✂
- **house-seats P1**† test_P1_strangerRoutesRefused (PASS): st✂
- **house-seats P2**† Finding HS-1. Otherwise existing AuditW1✂
- **house-seats P3**† Holds against a hostile/denylisted calle✂
- **house-seats P4**† testFuzz_P4_starvedCollectKeepsCredit (5✂
- **fixed-extensions P1**† Code: src/spokes/FixedLoans.sol:342-347 ✂
- **fixed-extensions P2**† repay src/spokes/FixedLoans.sol:276-299 ✂
- **fixed-extensions P3**† src/spokes/FixedLoans.sol:318 window = _✂
- **fixed-affirm-config P1**† forge 1.9.0 --use solar, test/scratch/Fi✂
- **fixed-affirm-config P2**† forge 1.9.0 --use solar, test/scratch/Fi✂
- **fixed-affirm-config P3**† forge 1.9.0 --use solar, test/scratch/Fi✂
- **fixed-limits-fees P1**† invariant_bucket_surge_price_fee (500 ru✂
- **fixed-limits-fees P1**† Same walk/invariant: per affirm period, ✂
- **fixed-limits-fees P1**† _checkTerms refuses feeBps == 0 (:736) a✂
- **fixed-limits-fees P2**† testFuzz_noLoopGain (3000 runs): open (s✂
- **fixed-limits-fees P3/P1**† The walk and invariant apply matured SET✂
- **fixed-forfeit-take P1**† Code: _quoteTake (src/spokes/FixedLoans.✂
- **fixed-forfeit-take P2**† Code: src/spokes/FixedLoans.sol:367 (str✂
- **fixed-forfeit-take P3**† Code: _lotPrice reads only lotDebt, floo✂
- **fixed-forfeit-take P4**† Writers (src/ and script/ grep: only Fix✂

### merge-04

**bridge-limiter**
- **P1**† `testFuzz_P1P2` (256), `testFuzz_countLo✂
- **P2**† all state is keyed by eid, and `testFuzz✂
**bridge-instant-allowance**
- **P1**†  `testFuzz_P1_instantWithinRate`, 3,000 ✂
- **P2**†  `testFuzz_P2_ruleA`, <= 15,000 per path✂
**bridge-hold-drop**
- **P1**†  the 16 x 7 table, 10,000 x 24-act seque✂
- **P2**†  grep of every writer: `hold :713` and R✂
**bridge-incident-acts**
- **P2**†  counters reachable only by the governor✂
- **P3**†  `testFuzz_P3_tightenAfterStrangerApply`✂
- **P1**†  read every revert path. Only the propos✂
**bridge-delay-timing**
- **P1**†  every writer of the claim state was rev✂
- **P2**†  loss <= C x (1 + D/1 day); I1/I2; `test✂
- **P3**†  stranger applies at random moments and ✂
**bridge-supply-isolation**
- **P1**† `testFuzz_noAction72h`, `testFuzz_honest✂
- **P2**† `testFuzz_honestRoundTrip`.
- **P3**† `testFuzz_minterSet`.
**bridge-lzpaths-config**
- **P1**† `test_lzPathsBatchAppliesAsSpecified` an✂
- **P2**†  dropped-item batches are refused; CfgIn✂
- **P3**†  `testFuzz_enforcedOptionsAlwaysLead`, 5✂
**stock-oracle-s-price**
- **P1**†  C3 differential, C1 edges, F1/F2 fuzz.
- **P2**†  `test_P2_configuredMarkets`, all 9 tick✂
- **P3**† `testFuzz_P3_scale`.
- **Writers and readers:**  no route found that bypasses the rule.
**stock-oracle-s-session**
- **P1**†  `testFuzz_P1_pricedOnlyInSession`, `tes✂
- **P2**†  `testFuzz_P2_issuer`. Not covered: a re✂
- **P3**†  code read of Morpho Blue.
- **P4**†  `testFuzz_P4_grace`.
**stock-multiplier-freeze**
- **P1**†  random orderings, 2000 x 40.
- **P3**†  holds except for SMF-2. **[partial — finding SMF-2]**
- **Writers and readers:**  all inside StockOracle.
- P2 fails (SMF-1).

### merge-05

- **stock-calendar P1**†  test_P1_seedMatchesNyse over all 767 da✂
- **stock-calendar P2**†  test_C2_closeDayEdge (EDT/EST second ed✂
- **stock-calendar P3**†  testFuzz_P3_openTimeComputed 5000 runs ✂
- **morpho-lender P1**†  existing test_L1_capBoundsEverySupply, ✂
- **morpho-lender P2**†  existing test_L3_pullByAnyone_inEveryHu✂
- **morpho-lender P3**†  existing test_L4_reserveCoveredLoss_res✂
- **morpho-lender P4**†  existing test_L2_approveRefusesEveryBad✂
- **stock-liquidator P1**† maxRepaid/seizedAssets caps the price; S✂ **[partial — finding SL-1]**
- **stock-liquidator P2**†  invariant asserts allowance 0 and exact✂
- **stock-liquidator P3**†  testFuzz_C4 (any caller), invariant tak✂
- **stock-liquidator — SettleGasShort (same-transaction report):**  code reasoning: settle gets 63/64 of g;✂
- **gov-propose-apply P1**†  Core: abi.decode tuples identical in _v✂ **[partial — finding GPA-1]**
- **gov-propose-apply P2**†  Core: testFuzz_retiredKindsRefused, eve✂
- **gov-propose-apply P3**†  Core: SET_CHAIN_LINE uint128 cast after✂ **[partial — finding GPA-1]**
- **gov-timelock-pending P1**† StableModule, FixedLoans, MorphoLender; ✂ **[partial — finding GTP-1]**
- **gov-timelock-pending P2**†  Same-block races with a matured looseni✂
- **gov-timelock-pending P3**†  testFuzz_P3_expiryAndCancel (FixedLoans✂
- **gov-instant-acts P1**†  Fuzz over subsets of matured proposals ✂ **[partial — finding GIA-1]**
- **gov-instant-acts P2**†  After each act, every slot a stranger a✂
- **gov-instant-acts P3**†  Loops reached by an instant act: hub _c✂
- **gov-live-positions P1**†  testFuzz_H1_versionedGrace, 256 runs PA✂ **[partial — finding GLP-1..GLP-7]**
- **gov-live-positions P1/C2**†  testFuzz_C2_differentFieldCommutes, 256✂ **[partial — finding GLP-1..GLP-7]**
- **gov-live-positions P1**†  testFuzz_H2_lowerWins, 256 runs PASS (s✂ **[partial — finding GLP-1..GLP-7]**
- **gov-live-positions P1**†  testFuzz_H3_applyNeverMovesToday, 256 r✂ **[partial — finding GLP-1..GLP-7]**
- **gov-live-positions P1**†  Read, not fuzzed beyond H1: liquidation✂ **[partial — finding GLP-1..GLP-7]**
- **token-authorizations P1**†  C1-C5 tests above (fuzzed nonces, value✂
- **token-authorizations P2**†  testFuzz_P2_flash (256 runs) with a bor✂
- **token-authorizations P3**†  testFuzz_P3_rightsExact: an operator's ✂ **[partial — finding TA-1]**
- **x-supply-identity P1**†  Exact equality, after accrue, over: Hub✂
- **x-supply-identity P2**†  Scratch fuzz asserts, around every flas✂
- **x-supply-identity P3**†  Complete grep of mint call sites (C1); ✂
- **x-deployer-oneshot P1**†  fuzzed callers after the full core wire✂
- **x-deployer-oneshot P2**†  core stages script/deploy/*: addresses ✂
- **x-deployer-oneshot P3**†  see C3: every Parameters.setGenesis* ag✂

## 5. NOT RUN, not checked, and missing (verbatim)

### merge-01
- hub-reserve-low-water: No [fork]/[data] claims in this sheet: NOT RUN (no RPC used) ⟨cut⟩
- hub-reserve-low-water: Bridge forged inbound to the hub under compromised DVNs (C3  ⟨cut⟩
- hub-reserve-low-water: Deployer powers: MinterHub has no owner, wirer or seal (Mint ⟨cut⟩
- hub-rows-frozen-loss: The sheet has no [fork] or [data] claims, so no RPC was used: ⟨cut⟩
- hub-rows-frozen-loss: solc 0.8.38 is not installed and `--use solar` is refused by  ⟨cut⟩
- brake-fee-base: [fork]/[data]: none in this sheet; NOT RUN
- brake-fee-base: Bridge round trip re-run (relied on repo test AuditW7JudgeBridgeFee ⟨cut⟩
- brake-fee-base: Stable-module round-trip cost at governed fee values (feeMin / mint ⟨cut⟩
- brake-fee-base: Liquidation and redemption under the brake were checked by code rea ⟨cut⟩
- brake-exotic-margin: No [fork]/[data] claim in this sheet; no fork test was RUN (NO ⟨cut⟩
- brake-exotic-margin: Real FixedLoans/MorphoLender/house spokes were not wired into  ⟨cut⟩
- core-redeemer: C1 [data]: the Chainlink round replay (Ethereum block 26552986) was  ⟨cut⟩
- core-redeemer: Fork tests: none needed for this item; all tests are local (test/uti ⟨cut⟩
- core-ledger-positions: No [fork]/[data] claims in this sheet: NOT RUN (none needed) ⟨cut⟩
- core-ledger-positions: Liquidation and yield-type (harvest) routes were read, not f ⟨cut⟩
- core-ledger-positions: Brake via a real hub loss: read only.
- core-yield-harvest: [fork]/[data]: no fork claims in this sheet; no RPC read. NOT R ⟨cut⟩
- core-liquidation: No [fork]/[data] claims in this sheet; no fork test run (no RPC u ⟨cut⟩
- core-liquidation: Pulse integration on a Base/4663 deploy script config not run; Pu ⟨cut⟩
- core-liquidation: 10-token sleeve and heavy proxied-feed gas sweeps not built; C1's ⟨cut⟩
- core-liquidation: Redemption with Treasury blocklisted not re-run (repo test AuditS ⟨cut⟩
- core-liquidation: Integration helper shared by the tests: // SPDX-License-Identifie ⟨cut⟩
- core-backstop-sleeve: forge 1.9 --use solar with solc 0.8.38: NOT RUN (forge 1.8.3  ⟨cut⟩
- core-backstop-sleeve: Full-system tests with the real Ledger/LedgerSettlement/Liqui ⟨cut⟩
- core-backstop-sleeve: No [fork]/[data] claims in this sheet: none run.
- core-pricer-feeds: [fork] 4663 feeds (CL_ETH_USD 0x78F3.., CL_USDG_USD 0x61B7..) an ⟨cut⟩
- core-pricer-feeds: [fork] rate and product leg reads at head; round-history gap che ⟨cut⟩
- core-pricer-feeds: solc 0.8.38 build and --use solar: not available (copy-compiled  ⟨cut⟩
- core-pricer-feeds: src/house/Pricer.sol and src/house/LedgerBase.sol (the IMD house ⟨cut⟩
- core-pricer-feeds: PricerOracle seal / setIlk ordering read but not fuzzed (setIlk  ⟨cut⟩

Toolchain caveats from the items: core-backstop-sleeve and core-liquidation ran forge ⟨cut⟩

### merge-02
- core-loss-settlement: All Foundry tests: local forge is 1.8.3 (<1.9 required by bri ⟨cut⟩
- core-loss-settlement: No [fork]/[data] claims in sheet: NOT RUN
- core-loss-settlement: Earlier submissions 5937da4b..., d9aa6add... not fetched
- core-savings-migrator: No [fork] claim applies to this item's FILES; all checks wer ⟨cut⟩
- x-event-records: All Foundry tests: forge 1.8.3 installed, brief requires 1.9+
- x-event-records: [fork]/[data] claims: NOT RUN
- stable-refusal-halt: All Foundry tests: forge 1.8.3 installed, brief requires 1.9+  ⟨cut⟩
- stable-refusal-halt: C4 fork checks (sUSDS lock/hold, USDC/USDS/USDG 0-amount self- ⟨cut⟩
- stable-gas-starvation: C2 fork measurement (no RPC)
- stable-gas-starvation: all Foundry tests: installed forge 1.8.3 lacks --use solar ( ⟨cut⟩
- stable-exits-liquidity: C4 [fork]: USDG (4663 ~128,334,220) and Base USDC (~65,212, ⟨cut⟩
- stable-exits-liquidity: Invariant (stateful) campaigns: property tests here are sta ⟨cut⟩
- stable-deposits-caps: [fork] sUSDS cannot dip (C4): NOT RUN (no RPC used); reasoned ⟨cut⟩
- stable-deposits-caps: forge --use solar: forge 1.8.3 has no solar; compiled with so ⟨cut⟩
- stable-deposits-caps: Off-chain keeper code (not in the commit): bound reasoned fro ⟨cut⟩
- stable-relist-band-gov: C4 [data]: the four stable feeds' round histories (no archi ⟨cut⟩
- stable-relist-band-gov: --use solar (forge 1.8.3 has no solar; compiled with solc 0 ⟨cut⟩
- peg-toll-hook: No [fork]/[data] claims in this sheet; no fork run (NOT RUN). forge  ⟨cut⟩
- house-ledger-spoke: C4 [fork]: sIMD one-block hold on a mainnet fork (StakedIMD 0x9 ⟨cut⟩
- house-ledger-spoke: Earlier submissions ad4f75ab-8d61-4951-bc65-214951e52ac1 and 4d ⟨cut⟩
- house-ledger-spoke: forge 1.9 --use solar: not available (forge 1.8.3 installed); t ⟨cut⟩

### merge-03
- **house-edge-first-loss:** Every Foundry test: forge 1.8.3 (< 1.9, no --use solar)  ⟨cut⟩
- **house-edge-first-loss:** No [fork] or [data] claim in this sheet; none run
- **house-backstop-sleeve:** [fork] none claimed: NOT RUN (no fork, no RPC).
- **house-backstop-sleeve:** Real Ledger/Pricer/Treasury integration tests: NOT RUN ( ⟨cut⟩
- **house-backstop-sleeve:** Invariant (stateful) suite: NOT RUN; fuzz only, 1000 run ⟨cut⟩
- **house-backstop-sleeve:** forge --use solar: NOT RUN (forge 1.8.3).
- **house-pricer-liquidation:** [fork] none of the claims are [fork]/[data]; no fork  ⟨cut⟩
- **house-pricer-liquidation:** Economic cost of C1's pool push across an epoch (no p ⟨cut⟩
- **house-pricer-liquidation:** DepthSampler/ImdDepth JIT tests on a v4 pool (P2 by c ⟨cut⟩
- **house-pricer-liquidation:** Invariant campaign for C6
- **house-pricer-liquidation:** Earlier submissions (ad4f75ab-..., 4d56c477-...) were ⟨cut⟩
- **house-swarmfeed:** [fork] first-value / block-clock behaviour on Robinhood Chain  ⟨cut⟩
- **house-swarmfeed:** Consumers (Pricer twin rule, seat auction) not tested; F1/F2 i ⟨cut⟩
- **house-swarmfeed:** Full-repo build with via_ir and --use solar: NOT RUN (forge 1. ⟨cut⟩
- **house-proven-pool-feeds:** [fork]/[data]: no fork claims in this sheet; no mainne ⟨cut⟩
- **house-proven-pool-feeds:** forge --use solar and solc 0.8.38: not available (forg ⟨cut⟩
- **house-proven-pool-feeds:** Invariant (stateful) campaign over Pricer + leaves: no ⟨cut⟩
- **house-seats:** No [fork]/[data] claims in this sheet: none run (NOT RUN, no RPC u ⟨cut⟩
- **house-seats:** Live-config values (median leaf maxAge, relay cadence, the keeper' ⟨cut⟩
- **fixed-extensions:** No [fork] or [data] claims in this sheet: nothing run against ⟨cut⟩
- **fixed-extensions:** The real MinterHub/sIMD were replaced by a stand-in hub with  ⟨cut⟩
- **fixed-affirm-config:** No [fork] or [data] claims in the sheet: nothing run again ⟨cut⟩
- **fixed-affirm-config:** Mutation sanity run (deleting affirmedAt = 0 in _apply) NO ⟨cut⟩
- **fixed-limits-fees:** No [fork] claim in this sheet; C4 is [data] and RAN against  ⟨cut⟩
- **fixed-forfeit-take:** No [fork]/[data] claims in this sheet: none RUN.
- **fixed-forfeit-take:** Not run under solc 0.8.38 or `--use solar` (forge 1.8.3 her ⟨cut⟩
- **fixed-forfeit-take:** Earlier findings fetched from api.imd.fun/jobs/{157d860f-dc ⟨cut⟩

### merge-04
- **bridge-limiter:** no [fork]/[data] claims; mock endpoint; `test/unit/LzPaths.t.so ⟨cut⟩
- **bridge-instant-allowance:** no [fork]/[data] claims; value routes for forged imdU ⟨cut⟩
- **bridge-hold-drop:** real EndpointV2 not run (mock; LayerZero source read).
- **bridge-incident-acts:** no [fork]/[data] claims; ENDPOINT_* re-proposal and the S ⟨cut⟩
- **bridge-delay-timing:** no [fork]/[data] claims; earlier submissions dc9419af and  ⟨cut⟩
- **bridge-supply-isolation:**
  - C2 [fork] (AuditW4BridgeEndpoint at mainnet 26,418,627): NOT RUN, because the pub ⟨cut⟩
  - Real EndpointV2 gas overhead not measured.
  - Endpoint addresses not matched to LayerZero's published list.
  - Built at solc 0.8.34, not 0.8.38.
- **bridge-lzpaths-config:** fork gas tests (`test_fork_lzReceiveGasRealImdUsd`, `Bas ⟨cut⟩
- **stock-oracle-s-price:** [fork] token/feed decimals and live rounds on 4663: NOT R ⟨cut⟩
- **stock-oracle-s-session:** C2 [data] NOT RUN; [fork] NOT RUN; Morpho integration f ⟨cut⟩
- **stock-multiplier-freeze:** [fork]/[data] (whether 4663 feeds print within 24 h of ⟨cut⟩
- **This merge:** no test was re-run; the cited code lines were read at the commit.

### merge-05
- **stock-calendar:** No [fork] claim in this sheet; no RPC used. C4 compared against ⟨cut⟩
- **morpho-lender:** [fork] test/fork/MorphoLender.fork.t.sol (checks MorphoMath's ac ⟨cut⟩
- **morpho-lender:** A dedicated gas-griefing test for StockLiquidator's SettleGasSho ⟨cut⟩
- **stock-liquidator:** No [fork] or [data] claim in this sheet: NOT RUN (no fork). R ⟨cut⟩
- **stock-liquidator:** forge 1.9 / --use solar unavailable (forge 1.8.3).
- **gov-propose-apply:** No [fork]/[data] claims in this sheet: none RAN, none needed ⟨cut⟩
- **gov-propose-apply:** forge 1.9 / --use solar / solc 0.8.38 runs NOT RUN (not inst ⟨cut⟩
- **gov-propose-apply:** Ledger/LedgerSettlement layout and repo test/unit/AuditD1Lay ⟨cut⟩
- **gov-propose-apply:** Backstop, FeeNotes, SeatJoin, ImdDepth, ImdUSD.setBridge app ⟨cut⟩
- **gov-propose-apply:** Earlier submissions (api.imd.fun) NOT fetched; ids 5937da4b- ⟨cut⟩
- **gov-timelock-pending:** [fork]/[data]: none in this sheet; no RPC used
- **gov-timelock-pending:** duplicate ENDPOINT_NILIFY/BURN items in a BATCH (reasoned ⟨cut⟩
- **gov-timelock-pending:** StableModule ADD_LEG/SET_YIELD/REOPEN fuzzed apply (read  ⟨cut⟩
- **gov-timelock-pending:** MorphoLender APPROVE fuzz (covered only by LenderBase set ⟨cut⟩
- **gov-timelock-pending:** src/Parameters.sol setGenesis* bounds (family 1)
- **gov-timelock-pending:** Treasury.sol governance kinds (named as one-slot only)
- **gov-instant-acts:** [fork]/[data]: none in this sheet; no fork tests RAN (no RPC  ⟨cut⟩
- **gov-instant-acts:** house Allocator instant acts and house MarketCalendar.closeDa ⟨cut⟩
- **gov-instant-acts:** Bridge instant acts: reviewed from the code only; earlier sub ⟨cut⟩
- **gov-instant-acts:** house setGenesisDepthRule/ChainLine vs lowerDepthK/postLowerD ⟨cut⟩
- **gov-live-positions:** No [fork] / [data] claim in this sheet; nothing was run on  ⟨cut⟩
- **gov-live-positions:** The machine's forge was 1.8.3 (no solar, no solc 0.8.38): f ⟨cut⟩
- **gov-live-positions:** Stateful invariant campaigns were not written; the tests ar ⟨cut⟩
- **gov-live-positions:** Not tested, read only: SET_SAVINGS_SHARE (step-bounded; int ⟨cut⟩
- **gov-live-positions:** Earlier submissions (api.imd.fun/jobs/<id>/submissions) wer ⟨cut⟩
- **gov-live-positions:** Test sources are pasted with indentation reduced to one spa ⟨cut⟩
- **token-authorizations:** No [fork]/[data] claims in this sheet; no fork run (NOT R ⟨cut⟩
- **token-authorizations:** solc 0.8.38 / solar: NOT RUN (unavailable); results come  ⟨cut⟩
- **token-authorizations:** House Ledger end-to-end operator/openFor fuzz: NOT RUN (c ⟨cut⟩
- **token-authorizations:** Full-system scratch suite TokenAuth.t.sol (10 tests: 9 PA ⟨cut⟩
- **x-supply-identity:** Fetching earlier findings from https://api.imd.fun/jobs/<id> ⟨cut⟩
- **x-supply-identity:** No [fork]/[data] claim in this sheet; no RPC used.
- **x-supply-identity:** Real StableModule / FixedLoans / MorphoLender / house Ledger ⟨cut⟩
- **x-supply-identity:** test/invariant/Invariants.t.sol invariant_supplyEquation not ⟨cut⟩
- **x-deployer-oneshot:** [fork] Deploy.t.sol / Robinhood.t.sol / Mainnet.t.sol rehea ⟨cut⟩
- **x-deployer-oneshot:** house PegHook CREATE2 front-run at the house variant: NOT R ⟨cut⟩
- **x-deployer-oneshot:** full Deploy script end to end with the stage ordering fuzze ⟨cut⟩

### merge-05 missing
- None. All 10 item results were present and parsed.
- No item fetched earlier submissions from api.imd.fun. Several items say so explicitly, and this merge did not fetch them either.
- No [fork] claim was RAN against an RPC in any item.
- stock-calendar C4 [data] RAN offline against rule-derived NYSE and IANA data, not against the nyse.com PDF.

### Not available to this write-up
- The item results (`item-*`) behind all five merges: full test sources of the 38 findings listed in the intro, and the uncut fields and rows. Not in the inputs; not fetched.
- Fork / data claims: those NOT RUN are as each merge states above and in §3's not-checked rows; this write-up ran none.
