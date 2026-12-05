# imdUSD v2 goal audit 2 (619ffff): write-up of 16 merges

Code: https://github.com/imdusd/imdusd-v2-audit at 619ffff1b095732d5cb81692b61b02e5eeea7ae8 (audits `git diff ff1c192 619ffff` and where mechanisms meet; goal 1 = job 92cb2435-fd3a-425b-a14f-87b2d077932f). Sources: merge-01 to merge-16 results (sha256 in the task brief). Sections 1-5 are copied from the merges. Section 6 and the notes marked **Write-up note** are my own reading.

**Totals.** 43 findings: 0 high, 1 medium, 21 low, 21 info. 23 have a merge re-run that reproduced the item result ("verified"); 20 do not. Sheet-file checks I ran at 619ffff: README:715-717 (quoted under XRR-1) and the absence of `S1` in audit/goal2/bridge-acts.md.

**How to read this report.** Foundry sources are included in rank order (medium, then low) until a fixed source budget is used up. Findings past that point, and all info findings, give the test file and the item's result instead. Every finding field (files, sequence, expected, actual, fix, verify) is printed in full as the merge gives it. In Foundry sources, test functions whose names do not occur in the stated result (holds or control tests that ride in the same file) are removed, and each removal is listed beside its source. Everything else in each source is as the item gave it. Second sources for the same finding (otherTests, alsoTest, originalSource) are not reprinted: their recorded results are listed instead. Claim evidence and hold cells are long, so they are shortened at a sentence boundary, and every shortened cell ends with "†" (the rest is in the merge result). The merge result files themselves are not delivered with this report.

**Goal 1 cross-check.** This write-up did **not** compare the findings with goal 1's submissions (https://api.imd.fun/jobs/92cb2435-fd3a-425b-a14f-87b2d077932f/submissions). Ten merges list that comparison under NOT RUN (§5b). Any finding on a goal-1 fix (HEFL-1, CBS-1, SMF-1, GLP-7, SRBG-1, SDC-1) may therefore repeat an earlier submission.

**Deduplication across merges.** Each merge deduplicated its own items. Across merges, M14-1 (x-feeds-consumers) and merge-13 claim C1 (feed-guards) concern the same mechanism, and they disagree on reachability (see the note at M14-1). I found no other repeat across merges.

## 1. Ranked findings

Order: severity as the merge gives it at deploy configuration, then verified before unverified. "verified" means the merge re-ran the test and it reproduced (its verify field).

| # | id | severity | title | merge | lens / items | verified |
|---|---|---|---|---|---|---|
| 1 | SO-1 | medium | A multiplier change that returns to the recorded multiplier before any account can record it leaves the other-unit rounds pricing (syncedAt never moves) | 09 | ["stock-oracle-math (SOM-1, rated low)", "stock-oracle-order (SOO-1, medium)", "stock-oracle-econ (SOE-1, medium)"] | verified |
| 2 | LRC-1 | low | Before the seal, setGenesisTarget rewrites the buffer of the version open positions are bound to, in place: an open position's liquidation size changes at once with no new version and no grace | 01 | ["liq-record-core-math (LRC-M-1)", "liq-record-core-order (F1)", "liq-record-core-econ (LRC-E1)"] | verified |
| 3 | TGE-1 | low | The CBS-1 guard reads only booked bad debt: anyone applies the Safe's matured imdUSD payout (or redeems a matured note) in front of a liquidation that will book a loss, and the liquidation's own-tx cover finds the Treasury short | 03 | ["treasury-guard-econ"] | verified |
| 4 | M05-1 | low | A second, later first-loss wait cancels the claim window an earlier wait's report granted: a request held by both waits is Expired after the second report | 05 | ["HFLM-1 (shape a)", "HFLO-1", "HEFL-E1"] | verified |
| 5 | M05-2 | low | owedStartedAt merge rule forgets the start of a still-unbroken wait when a type reported mid-wait is re-booked and reported again (two edge types): a request held throughout is denied | 05 | ["HFLM-1 (shape b)", "HEFL-E2"] | verified |
| 6 | M05-3 | low | A wait ended by a cover outside Ledger.reportLoss gives no claim window: any account can end it that way and every request the wait held is Expired at once | 05 | ["HEFL-E3"] | verified |
| 7 | F2 | low | A keyless actor can make a tolled sell revert out of gas under EIP-7825's 2^24 cap at about 770 crossed initialized ticks, not the README's 'about 1,000'; the pool's own work over the same ticks fits | 06 | ["peg-toll-econ"] | verified |
| 8 | M08-F2 | low | RELEASE naming a payload is refused at propose on a never-held nonce: a stranger's execute reverts the Safe's [hold, pause, propose(RELEASE h)] and the pause with it | 08 | ["BAE-F2 (bridge-acts-econ only)"] | verified |
| 9 | SO-2 | low | MorphoLender APPROVE never reads the StockOracle's pulse: a 4663 stock market can be approved with an oracle that prices through the sequencer grace | 09 | ["stock-oracle-order (SOO-2)"] | verified |
| 10 | SFJ-1 | low | A second forced sale of the same seat inside the first borrower's SALE_CLAIM_WINDOW overwrites soldFrom: the first borrower's unreported reward goes to the first buyer | 10 | ["seat-feed-join-math (SFJ-M1)", "seat-feed-join-order (SFJ-O1)", "seat-feed-join-econ (SFJ-ECON-1)"] | verified |
| 11 | SFJ-2 | low | Figure fall bound rounds down: a small accepted figure falls more than 20% per new attestation (4 -> 3 = 25%, 1 -> 0 = 100%, type then prices 0) | 10 | ["seat-feed-join-math (SFJ-M2)"] | verified |
| 12 | M1 | low | lowerCap (core and house) reverts OutOfBounds when a stranger applies the matured SET_CAP raise in front of it; the Safe's halt is lost and borrowers draw at the raised cap | 12 | ["safe-instant-acts-order (F1)", "safe-instant-acts-econ (F1)"] | verified |
| 13 | M2 | low | House Allocator.lowerLimit / lowerSlippage revert when a stranger applies a matured SET_LIMIT / SET_SLIPPAGE in front; after lowerLimit reverts, the bucket keeps the applied (looser) slope | 12 | ["safe-instant-acts-order (F2, low)", "safe-instant-acts-econ (F2, info)"] | verified |
| 14 | M3 | low | A frozen row's reportLoss still burns the reserve and zeroes the low-water mark; freeze is not a cure for the mark-zeroing, restore just makes it permanent | 12 | ["safe-instant-acts-math (F1)"] | verified |
| 15 | FG-1 | low | Two or more signed future-dated windows on a remote leaf with no block clock lock honest windows out for days to weeks (WindowNotAdvancing, then WindowBehindClock); README:1615-1618 says such a window 'no longer locks later honest ones out' (known issue, worse than written) | 13 | ["feed-guards-order F1", "feed-guards-econ FGE-1"] | verified |
| 16 | FG-3 | low | A return from a rate dip is harvested as yield: a position that borrowed during a within-skew dip pays yieldFee on the whole recovery, far above cap x time since the last poke or harvest | 13 | ["feed-guards-order F2"] | verified |
| 17 | M14-1 | low | Core RateFeed.converged() over a rate source that reverts with data on unknown selectors makes the house Pricer quote revert (neither priced nor unpriced) | 14 | ["x-feeds-consumers"] | verified |
| 18 | XPMF-1 | low | Sweeping pending toll in front of one's own module exit lowers the exit fee (and sweeping behind one's own mint avoids a mint fee): the module's price depends on who orders the permissionless sweep | 15 | ["x-peg-module-floor"] | verified |
| 19 | LRH-1 | low | A matured ADD_SLEEVE_ILK(edge=true), which any account can apply, sets edgeIlk[ilk] without first accruing the type. The next accrual splits every bit of interest pending since the last one at edgePremium, sending it to the edge sleeve instead of the Treasury. Whoever orders the apply against an accrue picks the split. | 02 | ["liq-record-house-order (F1)", "liq-record-house-econ (LRH-E1)"] | unverified |
| 20 | SM-M1 | low | Under an issuer freeze, redeem pays out of the vault AFTER the P1 trim was computed on the pre-pull reserve, so the vault's withdraw rounding is paid by the leg and an exit opens R < minted | 07 | ["stable-module-math: SMM-1"] | unverified |
| 21 | M08-F1 | low | Any account's gas limit turns a matured ENDPOINT_SKIP into a silent no-op: the 400,000 ENDPOINT_GAS floor does not cover EndpointV2.skip's inboundNonce walk over a paused path's verified backlog | 08 | ["BAM-1 (bridge-acts-math)", "bridge-acts-order-F1 (bridge-acts-order)", "BAE-F1 (bridge-acts-econ)"] | unverified |
| 22 | XRR-1 | low | House borrow under a raised rate floor issues new debt below the floor (only a separate lift call moves it) | 16 | ["x-rights-record"] | unverified |
| 23 | LRC-2 | info | P2's 'what liquidationNeed reports is what liquidatePosition does' fails for an underwater position: the view reports the whole debt, the liquidation repays only the collateral's worth and books the rest as bad debt | 01 | ["liq-record-core-math (LRC-M-2)"] | verified |
| 24 | F1 | info | The early return at PegHook.sol:171 rounds the end rate to whole pips, so a swap that ends within a sub-pip sliver past ±0.25% pays nothing for that sliver. A split ending there pays more than one wei per swap less than a single swap (P1's stated bound), but nobody gains measurably | 06 | ["peg-toll-econ"] | verified |
| 25 | SO-3 | info | sync's saturation branch misclassifies small steps at large multipliers (step computed as max/1e18) | 09 | ["stock-oracle-math (SOM-2)", "stock-oracle-order (SOO-3)", "stock-oracle-econ (noted under C3 as info, claim kept † | verified |
| 26 | PSM-1 | info | BorrowFor NatSpec says the signed borrow keeps the position's rate; in the core a matured floor raise applied by any account makes the signed borrow move the owner's whole debt to the floor, and no signed field covers the rate | 11 | ["position-sigs-math (finding PSM-1)", "position-sigs-econ (same rule read as C3b, not-checked, judged covered by † | verified |
| 27 | FG-2 | info | P4's 'cap x time since the last poke' does not bound a harvest: highRate survives a fresh poke, so a harvest in the poke's block takes a past day's headroom | 13 | ["feed-guards-econ FGE-2"] | verified |
| 28 | LRH-2 | info | C4, second half: after a matured rate-floor raise, a stranger's apply and lift make a position liquidatable on day 3 of what P1 calls RISK_GRACE (mechanism known, README:715-717; the consequence is not in P1's exception) | 02 | ["liq-record-house-order (F2)"] | unverified |
| 29 | LRH-3 | info | C7: postLowerDepth writes any uint256 as the posted depth when no ceiling is posted and an ImdDepth measures (the one writer with no uint128 bound) | 02 | ["liq-record-house-order (F3)"] | unverified |
| 30 | LRH-4 | info | Liquidator.sol:298 is releaseEdgeMark, not tick, and reads the stored quote with no try: a type whose quote read reverts keeps its edge marks counted for good | 02 | ["liq-record-house-order (F4)"] | unverified |
| 31 | LRH-5 | info | Sheet statements that do not match the code (file:line) | 02 | ["liq-record-house-order (F5)"] | unverified |
| 32 | M05-4 | info | Sheet WRITERS AND READERS does not match the code: Ledger._report writes ilkState.badDebt; coll[t] writers misnamed | 05 | ["HFLO-2", "HEFL-E4"] | unverified |
| 33 | SM-O1 | info | Sweeping the peg toll in front of one's own exit buys a cheaper exit (bounded by t x (feeMax - feeMin)) | 07 | ["stable-module-order: SMO-1"] | unverified |
| 34 | SM-E1 | info | The sheet's writer list is not complete (C6) and two of its statements do not match the code | 07 | ["stable-module-econ: SM-ECON-1", "stable-module-order: SMO-2", "stable-module-math: C6 refuted (no finding id)"] | unverified |
| 35 | SM-E2 | info | SRBG-1: one poke after the reopen delay does not reopen the band; the closure runs from the first poke, not from the apply (worse than README:768-769 states) | 07 | ["stable-module-econ: SM-ECON-2"] | unverified |
| 36 | SM-E3 | info | SDC-1 (C1): a deposit that passes the check cannot be released one block later at a lending-type vault; minting on the leg then closes with no rebalance reverting | 07 | ["stable-module-econ: SM-ECON-3"] | unverified |
| 37 | SM-E4 | info | A same-block mint and exit uses up a leg's daily bucket: about 53 USDS closes the launch USDS leg's minting, and nothing states it for the module | 07 | ["stable-module-econ: SM-ECON-4"] | unverified |
| 38 | SO-4 | info | Sheet file:line does not match the code: NotYet is at StockOracle.sol:238, not :240; price spans :226-241, not :226-243 | 09 | ["stock-oracle-math (SOM-3)", "stock-oracle-order (SOO-4)", "stock-oracle-econ (SOE-2)"] | unverified |
| 39 | SFJ-3 | info | Sheet WRITERS AND READERS / line ranges do not match the code | 10 | ["seat-feed-join-math (SFJ-M3)", "seat-feed-join-econ (SFJ-ECON-2)"] | unverified |
| 40 | PSO-1 | info | Sheet WRITERS AND READERS omits RateManager (core and house) as a reader of epochOf; borrowFor's cited range stops before its Ledger call | 11 | ["position-sigs-order (finding PSO-1)", "position-sigs-econ (claim X1, not-checked: same omitted reader)", † | unverified |
| 41 | M14-2 | info | A governed number on the house liquidation path is missing from the sheet's list and from README: MinterHub reserveShareBps (class 4), read at once by liquidatePosition | 14 | ["x-gov-apply-readers"] | unverified |
| 42 | XRR-2 | info | Sheet WRITERS line: an operator holding SET_RATE does not reach the p.version write | 16 | ["x-rights-record"] | unverified |
| 43 | C3-claim-mismatch | info | Sheet claim C3 misdescribes closeBid's pricing: closeBid never reads lastHigh | 16 | ["x-liq-sleeve-loss"] | unverified |

## 2. Findings in full

### 1. SO-1 (medium): A multiplier change that returns to the recorded multiplier before any account can record it leaves the other-unit rounds pricing (syncedAt never moves)
- **Merge:** merge-09; verification: verified
- **property:** P1
- **claim:** C1
- **files:** ["README.md:1077-1080", "README.md:820-824", "src/stocks/StockOracle.sol:238", "src/stocks/StockOracle.sol:246-250", "src/stocks/StockOracle.sol:249", "src/stocks/StockOracle.sol:263-266", "src/stocks/StockOracle.sol:265", "src/stocks/StockOracle.sol:266", "src/stocks/StockOracle.sol:341-345", "src/stocks/StockOracle.sol:77-88"]
- **sequence:** Recorded multiplier 1x, rounds at P. (1) Issuer: 2x takes effect and, in the same block, the return to 1x is scheduled 20 min out (uiMultiplier 2x, newUIMultiplier 1x: never settled at 2x, so every sync reverts MultiplierPending and no account can record it). (2) The feed prints two rounds at 2P (the feed includes the multiplier). (3) The return to 1x takes effect: _settled() == (true, 1x) == seenMultiplier, so frozen() is false and sync() returns without writing syncedAt (still 0). (4) First transaction of that block (before the DON's next round): price() = min(2P, 2P) x SCALE. Same result without the chained schedule when 2x stays live and nobody syncs (fuzz found that one too: SoOrderInvReturnTest, shrunk to 9 calls).
- **expected:** Unpriced (Frozen or NotYet) until a round printed under the current multiplier: price <= P (P1; StockOracle.sol:82-88 'the latest answer is printed under the current multiplier').
- **actual:** price() returns 2P (20000000000 vs value 10000000000 in feed units): borrow at twice the collateral value is open until the feed prints a 1x round; then the 1x round is 50% from 2P and Jump keeps it unpriced, it does not undo borrows already made.
- **reachableAtDeploy:** true
- **fix:** Make an unrecorded change visible to price: e.g. let sync() record (syncedAt = now) whenever the multiplier is unsettled instead of reverting, and in price() refuse a latest round not after the token's last effective-change time (read from the token, or stored by any sync seen while unsettled); or compare the latest round's time with the issuer's effectiveAt when the token exposes it.
- **foundBy:** ["stock-oracle-math (SOM-1, rated low)", "stock-oracle-order (SOO-1, medium)", "stock-oracle-econ (SOE-1, medium)"]
- **severityNote:** math rated low (keeper's prompt sync closes it in †
- **verify:** {"ran": true, "result": "verified: all three tests FAIL as claimed: SOO-1 [FAIL: ...: 20000000000 > 10000000000] (gas 659273); †
- **test.ran:** true
- **test.result:** [FAIL: P1: price above the token's value under the current multiplier: 20000000000 > 10000000000] test_unrecordedReversal_pricesOtherUnitRounds() (gas: 659273). Logs: price (feed units): 20000000000; †

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import {StockOracleBase} from "../utils/StockOracleBase.sol";
import {StockOracle} from "../../src/stocks/StockOracle.sol";

/// stock-oracle-order F1: a multiplier change that is reverted before anyone can record it leaves the rounds printed in
/// the other unit pricing (t0 > syncedAt = 0), above the token's value under the current multiplier.
contract SoReversalTest is StockOracleBase {
    function setUp() public {
        _deploy();
    }

    function test_unrecordedReversal_pricesOtherUnitRounds() public {
        _print(monOpen + 1 minutes, P);
        _print(monOpen + 2 minutes, P);
        assertEq(_priced(o), uint256(P));
        // issuer: 2x takes effect now and, in the same block, the return to 1x is scheduled 20 min out
        _at(monOpen + 10 minutes);
        token.scheduleMultiplier(2e18, vm.getBlockTimestamp());
        token.scheduleMultiplier(1e18, vm.getBlockTimestamp() + 20 minutes);
        // no account can record the 2x: the multiplier is never settled at it
        vm.prank(stranger);
        vm.expectRevert(StockOracle.MultiplierPending.selector);
        o.sync();
        _unpriced(o, StockOracle.Frozen.selector);
        // the feed prints the 2x unit (it includes the multiplier)
        _print(monOpen + 12 minutes, 2 * P);
        _print(monOpen + 14 minutes, 2 * P);
        // the return to 1x takes effect; first transaction of the block, before the DON's next round
        _at(monOpen + 30 minutes);
        assertEq(token.uiMultiplier(), 1e18);
        vm.prank(stranger);
        o.sync(); // current == seenMultiplier: returns, records nothing
        assertEq(o.syncedAt(), 0);
        assertFalse(o.frozen());
        uint256 v = _priced(o);
        emit log_named_uint("price (feed units)", v);
        emit log_named_uint("value at the latest round under the current multiplier", uint256(P));
        assertLe(v, uint256(P), "P1: price above the token's value under the current multiplier");
    }
}
```
- **otherTests:** 2 other source(s) given in the merge are not reproduced here for size; their recorded results: {"SOE-1": null, "SOM-1": null}

### 2. LRC-1 (low): Before the seal, setGenesisTarget rewrites the buffer of the version open positions are bound to, in place: an open position's liquidation size changes at once with no new version and no grace
- **Merge:** merge-01; verification: verified
- **property:** P1 / C9
- **claim:** C9
- **files:** ["src/Ledger.sol:107", "src/LedgerBase.sol:505-525", "src/LedgerSettlement.sol:134-140", "src/Parameters.sol:111", "src/Parameters.sol:111-117", "src/Parameters.sol:111-118", "src/Parameters.sol:117", "src/Parameters.sol:261"]
- **sequence:** wirer adds ETH and setGenesisTarget(ETH, 0.2e18); before seal() a user opens 10 ETH / 14,000 imdUSD (Ledger.open has no seal gate) on version 0; the price falls to 1,900; the wirer calls setGenesisTarget(ETH, 0): version 0's buffer goes 0.2e18 -> 0 in place (riskVersion stays 0); seal(); a keeper liquidates.
- **expected:** An open position's bound record does not change without a new version, and a harsher liquidation size waits RISK_GRACE (the rule SET_TARGET follows, ParametersRules.sol:211-214).
- **actual:** bound buffer 2e17 -> 0 at once; liquidationNeed 6,842.96 -> 14,013.42 imdUSD (full close); the liquidation repaid 14,013.42 and seized 8.113 ETH instead of a partial ~3.96 ETH. The extra ~7,170 imdUSD repaid carries the 10% chop (~0.38 ETH more penalty). README:752-754 (GIA-2) names only the wirer undoing the governor's instant lowers; it does not cover rewriting a live position's liquidation record.
- **reachableAtDeploy:** yes, during the deploy window only: a position must be open between addIlk/wire and seal (anyone may open; Ledger.open does not read sealed_). Post-seal the setter reverts Sealed.
- **fix:** Have setGenesisTarget refuse once the type has any debt (ilkState(ilk).debt != 0), or gate Ledger.open/adjust on params.sealed(), or push a new version through _version instead of writing _versions[ilk][last].buffer.
- **foundBy:** ["liq-record-core-math (LRC-M-1)", "liq-record-core-order (F1)", "liq-record-core-econ (LRC-E1)"]
- **severityByItem:** {"math": "low", "order": "low", "econ": "low"}
- **verify:** {"ran": true, "result": "verified: all three item tests fail as claimed. M1: [FAIL: bound buffer rewritten in place: 0 != 200000000000000000] (need 6842958904109589041098 -> 14013424657534246575343, repaid †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: bound buffer rewritten in place: 0 != 200000000000000000] test_C9_preSealRewriteOfAnOpenPositionsBuffer() (gas: 652961); †

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {System} from "../utils/System.sol";
import {MockERC20, MockFeed} from "../utils/Mocks.sol";
import {ParametersBase} from "../../src/ParametersBase.sol";
import {Adjust} from "../../src/interfaces/IPositions.sol";

/// C9: before the seal a position can be open (the Ledger has no seal gate) and the wirer's setGenesisTarget rewrites the
/// buffer of the version that position is bound to, in place: its liquidation size changes at once, with no new version.
contract LiqGenesisTarget is System {
    bytes32 constant ETH = "ETH";
    MockERC20 weth;
    MockFeed med;
    address user = makeAddr("user");
    address keeper = makeAddr("keeper");
    uint256 id;

    function setUp() public {
        vm.warp(1_800_000_000);
        weth = new MockERC20("WETH", 18);
        med = new MockFeed(2000e18);
        med.setMaxAge(3650 days);
        MockERC20 ftok = new MockERC20("FND", 18);
        MockFeed ffeed = new MockFeed(1e18);
        ffeed.setMaxAge(3650 days);
        _deploySystem(IERC20(address(new MockERC20("imdUSDv1", 18))));
        _addIlk(ETH, address(weth), med, med, address(0), address(0), true, _risk(1.4e18, 10_000_000e18));
        _addIlk("FND", address(ftok), ffeed, ffeed, address(0), address(0), true, _risk(1.4e18, 100_000_000e18));
        params.setGenesisTarget(ETH, 0.2e18); // the plan's genesis buffer
        // NOT sealed yet: a user opens
        weth.mint(user, 10e18);
        vm.startPrank(user);
        weth.approve(address(ledger), type(uint256).max);
        ledger.open(ETH, 0, Adjust(int256(10e18), int256(14_000e18), 0.05e18, 0, 0, false, type(uint256).max, address(0)));
        vm.stopPrank();
        id = ledger.positionId(user, ETH, 0);
        ftok.mint(keeper, 100_000_000e18);
        vm.startPrank(keeper);
        ftok.approve(address(ledger), type(uint256).max);
        ledger.open("FND", 0, Adjust(int256(100_000_000e18), int256(5_000_000e18), 0.05e18, 0, 0, false, type(uint256).max, address(0)));
        vm.stopPrank();
    }

    function test_C9_preSealRewriteOfAnOpenPositionsBuffer() public {
        uint32 v = ledger.position(id).version;
        med.set(1_900e18); // 10e18 * 1900 = 19000 < 14000.x * 1.4: unhealthy
        uint256 needBefore = ledger.liquidationNeed(id, 1_900e18);
        ParametersBase.LiqRisk memory before = params.boundRisk(ETH, v);
        // the deployer (wirer), before seal: buffer 0 = close in full, no version pushed, no grace
        params.setGenesisTarget(ETH, 0);
        ParametersBase.LiqRisk memory afterR = params.boundRisk(ETH, v);
        uint256 needAfter = ledger.liquidationNeed(id, 1_900e18);
        emit log_named_uint("version before/after", params.riskVersion(ETH));
        emit log_named_uint("bound buffer before", before.buffer);
        emit log_named_uint("bound buffer after", afterR.buffer);
        emit log_named_uint("need before", needBefore);
        emit log_named_uint("need after", needAfter);
        params.seal();
        vm.prank(keeper);
        (uint256 repaid, uint256 seized,,) = liquidator.liquidate(id, 0, type(uint256).max);
        emit log_named_uint("repaid", repaid);
        emit log_named_uint("seized", seized);
        // P1/C9: an open position's bound record must not change with no new version
        assertEq(afterR.buffer, before.buffer, "bound buffer rewritten in place");
        assertEq(needAfter, needBefore, "liquidation size changed at once");
    }
}
```
- **otherTests:** 2 other source(s) given in the merge are not reproduced here for size; their recorded results: {"order F1": "[FAIL: bound buffer moved with no version and no grace: 0 != 200000000000000000] test_F1_preSealRewriteOfOpenPositionsBoundBuffer()", "econ LRC-E1 (merge added imports header and _pid import from test/utils/Pid.sol to compile)": "[FAIL: the open position's liquidation size changed at once: 10009589041095890410959 != 4230684931506849315070] test_C9_preSealRewriteChangesAnOpenPositionsBoundBuffer() (gas: 23563381)"}

### 3. TGE-1 (low): The CBS-1 guard reads only booked bad debt: anyone applies the Safe's matured imdUSD payout (or redeems a matured note) in front of a liquidation that will book a loss, and the liquidation's own-tx cover finds the Treasury short
- **Merge:** merge-03; verification: verified
- **property:** P1 (intent: 'cover keeps first call on this balance', src/Treasury.sol:194-196; the same reasoning that made retireReserve governor-only, src/Treasury.sol:124-125)
- **claim:** C5 / P1 ordering. P1 as literally written holds (no imdUSD leaves while bad debt is BOOKED), but its outcome depends on the order inside one block: applyPending is anyone's (src/Governed.sol:68-69) and the liquidation is anyone's (src/Liquidator.sol:192-193, 'Unguarded'), so a stranger can put the payout first, in the same transaction even. The retireReserve NatSpec names this exact shape ('a stranger could burn it one block before a liquidation booked bad debt and leave the hole to the brake') and closed it for retire only; the payout's guard (src/Treasury.sol:204,211-215; house src/house/Treasury.sol:223-227) has the same gap. Econ: cost is gas only; the payout goes to the Safe's chosen `to` (no theft), so the gain is a griefer's (brake/unbacked() raised until the Safe refunds) or a matured note holder's (O5: redeems at face ahead of a pending loss instead of waiting behind its cover). README:723-727 speaks only of booked bad debt.
- **files:** ["src/Treasury.sol:194-215", "src/Treasury.sol:121-131", "src/Governed.sol:68-75", "src/Liquidator.sol:183-193", "src/house/Treasury.sol:218-230", "src/peg/FeeNotes.sol:143-153", "src/LedgerBase.sol:221-225"]
- **sequence:** Treasury holds 600 imdUSD free (no notes outstanding); Safe's payout of 600 matured. Block N: a position is underwater (bad 500 once liquidated). Stranger: Treasury.applyPending() (600 leaves to the Safe's `to`), then Liquidator.liquidate -> bad debt 500 booked -> own-tx coverBadDebt burns 0.
- **expected:** Cover keeps first call: the liquidation-first order leaves 0 booked (100 left, payout refused NotesShort/BadDebtOutstanding).
- **actual:** 500e18 stays booked with an empty Treasury: unbacked() and the brake carry it until the Safe refunds; order chosen by any account at gas cost.
- **reachableAtDeploy:** true
- **fix:** Make imdUSD payouts governor-applied (as retireReserve), or leave a margin: refuse an imdUSD payout that would leave the Treasury below a governed cover reserve; or accept and add a README known-issue line for unbooked losses.
- **foundBy:** ["treasury-guard-econ"]
- **verify:** {"ran": true, "forge": "forge 1.9.0 --use solar, solc 0.8.38", "result": "verified: fails as claimed. †
- **disagreement:** treasury-guard-order ran the same ordering as its O1 †
- **test.ran:** true
- **test.result:** [FAIL: cover keeps first call on the Treasury's imdUSD in every order (P1 / Treasury.sol:194-196): 500000000000000000000 != 0] test_F1_strangerAppliesPayoutAheadOfLiquidation() (gas: 334078). Same suite: O1,O2,O3,O4,O5,O6 PASS (6 passed; 1 failed). †

_Source not reproduced (size; see the note at the top of this report)._

Merge reproduction source:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;
import {Test} from "forge-std/Test.sol";
import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {Treasury, ICoverable} from "src/Treasury.sol";
contract ETok is ERC20 { constructor() ERC20("imdUSD","imdUSD") {}
  function mint(address to,uint256 a) external {_mint(to,a);} function burn(address f,uint256 a) external {_burn(f,a);} }
/// cover/retire as src/Ledger.sol:364-379 (stand-in)
contract ELedger { ETok public token; uint256 public totalBadDebt; uint128 public bad; uint256 public reserveBacked = type(uint128).max;
  mapping(address=>uint256) public owedToTreasury;
  constructor(ETok t){token=t;}
  function book(uint128 b) external {bad+=b; totalBadDebt+=b;}
  function ilkState(bytes32) external view returns(uint128,uint128,uint256,uint64,uint128){return(0,0,0,0,bad);}
  function cover(bytes32,uint256 a) external { if(a>bad)a=bad; bad-=uint128(a); totalBadDebt-=a; token.burn(msg.sender,a);}
  function retire(uint256 a) external { reserveBacked-=a; token.burn(msg.sender,a);}
  function payOwed(address,address,uint256) external {}
}
contract TGE1 is Test {
  ETok usd; ELedger l; Treasury t; address GOV=address(0x5AFE); address TO=address(0xA11CE);
  function setUp() public { vm.warp(1_800_000_000); usd=new ETok(); l=new ELedger(usd);
    t=new Treasury(GOV, IERC20(address(usd)), address(this)); t.wire(ICoverable(address(l)));
    usd.mint(address(t),600e18); vm.prank(GOV); t.propose(abi.encode(address(usd),TO,uint256(600e18)));
    vm.warp(block.timestamp+48 hours+1); }
  function test_liqFirst() public { l.book(500e18); t.coverBadDebt("A"); assertEq(l.totalBadDebt(),0);
    vm.expectRevert(Treasury.BadDebtOutstanding.selector); vm.prank(address(0xBAD)); t.applyPending(); }
  function test_F1_strangerAppliesPayoutAheadOfLiquidation() public {
    vm.prank(address(0xBAD)); t.applyPending(); l.book(500e18); t.coverBadDebt("A");
    assertEq(l.totalBadDebt(),0,"cover keeps first call on the Treasury's imdUSD in every order (P1 / Treasury.sol:194-196)"); }
}
```

> **Write-up note:** In the merge reproduction source, the control `test_liqFirst` expects `BadDebtOutstanding`. The reviewer's run at 619ffff reverts with `NotesShort` instead, which also matches what the item source says for that order. So the control fails for a reason unrelated to the finding. Only `test_F1_strangerAppliesPayoutAheadOfLiquidation` is the finding, and it fails as stated (`500000000000000000000 != 0`).

### 4. M05-1 (low): A second, later first-loss wait cancels the claim window an earlier wait's report granted: a request held by both waits is Expired after the second report
- **Merge:** merge-05; verification: verified
- **foundBy:** ["HFLM-1 (shape a)", "HFLO-1", "HEFL-E1"]
- **property:** P2; README:983-985 ('a request that matured during the wait stays claimable for 2 days after the report lands ... only for requests that wait held, HEFL-1')
- **claim:** C2 (denial direction)
- **files:** ["src/house/backstop/Backstop.sol:521", "src/house/backstop/Backstop.sol:525", "src/house/backstop/Backstop.sol:648-653", "src/house/LedgerSettlement.sol:145", "src/house/LedgerSettlement.sol:223"]
- **sequence:** Real Ledger/Liquidator/Treasury/PricerOracle rig (test/house/utils/HouseRig.sol), one edge type (sIMD, deploy config). carol requests at T, matures at m=T+7d (own end m+2d). At m-1d a bad-debt liquidation books a loss whose report waits (held sIMD priced but refused: FirstLossOwed) = wait 1. At m+1.5d anyone calls ledger.reportLoss: owedEndedAt=m+1.5d, carol may claim until m+3.5d (control withdraw at m+2.5d succeeds). At m+2.5d a second liquidation books bad debt whose report waits (wait 2; carol held again, FirstLossOwed asserted). 12 s later anyone's reportLoss: Backstop.sol:650 sees owedEndedAt < since and sets owedStartedAt=m+2.5d; withdraw (:525) compares owedStartedAt with the request's ORIGINAL end m+2d, so no extension; at m+2.5d+24s withdraw reverts Expired. The order item reproduces it with wait 1 R+8d..R+12d and wait 2 of 1 h; the econ item with wait 2 of 12 s, 1 h after report 1.
- **expected:** withdraw succeeds: the request was claimable (by wait 1's extension) when wait 2 began, wait 2 held it, and report1 + CLAIM_WINDOW has not passed.
- **actual:** withdraw reverts Expired(); the depositor must requestWithdraw again (new 7-day QUEUE) while their shares keep bearing first loss. owedStartedAt/owedEndedAt are one global pair, so every request relying on wait 1's window loses it at once. Trigger cost (econ item): one bad-debt liquidation while the held token is refused (the pool-push cost README:981-982 already prices), or nothing in a genuine rally with liquidations in different blocks. Math model fuzz (unit rig): 400 runs x 14 steps = 5,600 probes, 112 wrong denials (108 of this shape), 0 wrong grants.
- **reachableAtDeploy:** true
- **fix:** Fold the waits in order rather than comparing owedStartedAt with the request's original end: keep a short ring (2-3 entries) of (start,end) waits, each relevant only for CLAIM_WINDOW after it ends, and in withdraw compute E=r.at+QUEUE+CLAIM_WINDOW; for each wait with end >= maturity and start < E, E=max(E,end+CLAIM_WINDOW). The order item warns: do NOT simply keep the old start when since < owedEndedAt + CLAIM_WINDOW, which would revive requests that lapsed between the waits (the HEFL-1 revival).
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), release tarball foundry_v1.9.0_linux_amd64.tar.gz sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99 (checked); †
- **test.file:** test/scratch/HeflRig.t.sol (from item math, HFLM-1)
- **test.ran:** RAN by item math (forge 1.9.0 --use solar)
- **test.result:** item math: [FAIL: Expired()] test_rig_disjointShortWaitErasesLiveExtension()

_Source not reproduced (size; see the note at the top of this report)._
- **otherTests:** 3 other source(s) given in the merge are not reproduced here for size; their recorded results: [null, null, null]

> **Write-up note:** An independent reviewer ran this source at 619ffff with forge 1.8.3 and the repository's pinned solc 0.8.38 (via_ir). There it stops early on the premise assertion (`1800993600 != 1801728000`), because `block.timestamp` is cached in `m` and read after later warps (via_ir may treat it differently). With `block.timestamp` replaced by `vm.getBlockTimestamp()` they got the stated `[FAIL: Expired()]`. The result above is from forge 1.9.0 `--use solar` (merge-05 toolchain, §5d). I did not re-run it.

### 5. M05-2 (low): owedStartedAt merge rule forgets the start of a still-unbroken wait when a type reported mid-wait is re-booked and reported again (two edge types): a request held throughout is denied
- **Merge:** merge-05; verification: verified
- **foundBy:** ["HFLM-1 (shape b)", "HEFL-E2"]
- **property:** P2
- **claim:** C2 (multi-type waits with different badSince)
- **files:** ["src/house/backstop/Backstop.sol:648-653", "src/house/backstop/Backstop.sol:525", "src/house/LedgerSettlement.sol:145"]
- **sequence:** Two live edge types A and B. Request matured (inside its own window). A booked (report waits): request held. B booked. A reported (B still owed, owedStartedAt = A's start). A re-booked (new badSince[A], rise from 0) and reported: :650 sees owedEndedAt < since and overwrites owedStartedAt with A's new badSince although owedBadDebt() never returned to 0. B reported: :651 lowers the start only to B's badSince, after the request's own end. withdraw reverts Expired. Without the re-booking of A (control in HEFL-E2's test) the same request is paid.
- **expected:** The request sat through one unbroken wait (owedBadDebt != 0 throughout) that began while it was claimable: it gets CLAIM_WINDOW after the last report.
- **actual:** Expired(); the request must re-queue 7 days.
- **reachableAtDeploy:** false
- **reachNote:** Needs two live edge types. †
- **fix:** Track the wait at sleeve level: record when owedBadDebt() rose from 0 and reset the start only when it returned to 0 (by report or cover); at minimum do not overwrite owedStartedAt at :650 while another live type still has bad debt. Combine with the ring of M05-1 for disjoint waits.
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), release tarball foundry_v1.9.0_linux_amd64.tar.gz sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99 (checked); †
- **test.file:** test/scratch/HeflMath.t.sol (from item math, HFLM-1; †
- **test.ran:** RAN by item math
- **test.result:** item math: [FAIL: Expired()] test_twoTypeChainLosesItsStart(); [FAIL: 112 != 0] test_modelSeeds(); testFuzz_model fails, args=[4769]

_Source not reproduced (size; see the note at the top of this report)._
- **otherTests:** 1 other source(s) given in the merge are not reproduced here for size; their recorded results: [null]

> **Write-up note:** The same toolchain caveat as M05-1 applies. Under forge 1.8.3 and solc 0.8.38 via_ir the reviewer got `1801036800 != 1801904400` on the premise `assertEq(e2.owedStartedAt(), mm + 1 days)`. After replacing `block.timestamp` with `vm.getBlockTimestamp()` it gave `[FAIL: Expired()]`. I did not re-run it.

### 6. M05-3 (low): A wait ended by a cover outside Ledger.reportLoss gives no claim window: any account can end it that way and every request the wait held is Expired at once
- **Merge:** merge-05; verification: verified
- **foundBy:** ["HEFL-E3"]
- **property:** P2 (denial direction); README:983-984
- **claim:** C2 (denied a window it should get); C1 step 'cover to 0'
- **files:** ["src/house/backstop/Backstop.sol:640", "src/house/backstop/Backstop.sol:613", "src/house/Ledger.sol:380-387", "src/house/Treasury.sol:139"]
- **sequence:** Request matured; bad debt booked, report waits (held sIMD refused): withdraw reverts FirstLossOwed; the request's own window lapses during the wait. (3a) Premium vests until the sleeve's room covers the loss; any account calls edge.coverBadDebt(SIMD) (permissionless, :613): Ledger.cover clears the debt and :640 'if (!ledger.reporting()) return covered;' returns before the owedEndedAt block. (3b) Or any account burns its own imdUSD with Ledger.cover(SIMD, bad) (Ledger.sol:380, no access control). owedBadDebt()==0, owedEndedAt never moved: withdraw reverts Expired. Control: the same state ended by ledger.reportLoss pays the request.
- **expected:** The wait locked the request while it was claimable; however the wait ends, the request keeps CLAIM_WINDOW after it (code comment Backstop.sol:519-520: 'the lock is the wait itself, not the wait + a new queue').
- **actual:** Expired() the moment the wait ends. Whoever acts first chooses: reportLoss (leavers get 2 days) or a cover (leavers re-queue 7 days, still bearing first loss). Cost: gas once the sleeve's vested imdUSD covers the loss (3a), else the residual loss at par (3b).
- **reachableAtDeploy:** true
- **disagreement:** The order item listed 'wait ended by a non-report cover (no †
- **fix:** Run the owedStartedAt/owedEndedAt write whenever a cover brings a live type's booked bad debt to 0 after an earlier block (in coverBadDebt before the :640 return); for a stranger's Ledger.cover record the clearing time in the Ledger (e.g. badClearedAt[ilk]) for withdraw to read.
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), release tarball foundry_v1.9.0_linux_amd64.tar.gz sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99 (checked); †
- **test.file:** test/scratch/HEFLHouse.t.sol (from item econ; †
- **test.ran:** RAN by item econ
- **test.result:** item econ: [FAIL: held by the wait, denied when a cover ended it: Expired] test_FB_waitEndedByCoverGivesNoWindow() (gas: 5372520); [FAIL: held by the wait, denied when a stranger's cover ended it: Expired] test_FB2_waitEndedByAnyonesCover() (gas: 4713068)

_Source not reproduced (size; see the note at the top of this report)._

### 7. F2 (low): A keyless actor can make a tolled sell revert out of gas under EIP-7825's 2^24 cap at about 770 crossed initialized ticks, not the README's 'about 1,000'; the pool's own work over the same ticks fits
- **Merge:** merge-06; verification: verified
- **property:** P4 ('afterSwap never reverts for a swap the pool accepts (gas, ...)'); known issue README:765-767 is worse than written
- **claim:** C4 refuted: about 800 one-tick positions (liquidity 1 each, any account) from -0.26% down. The tolled sell over them uses 17.35-17.55M gas, above 16,777,216. The same ticks crossed without the walk (the sweep back toward $1) use 13.0-13.4M. The hook adds about 5.2-5.5k gas per initialized tick (README says 7.3-7.5k), and v4's own crossing about 16k (warm). So the per-transaction limit for a tolled sell is about 770 initialized ticks. With 1000 one-tick positions the tolled sell used 21.7-21.9M.
- **files:** ["src/peg/PegHook.sol:203", "src/peg/PegHook.sol:211", "README.md:765", "README.md:766", "README.md:767"]
- **sequence:** Any account adds 800 one-tick positions [k,k+1] with liquidity 1 at every tick from -0.26% to -8.3% (no key; capital about 0; gas for 800 adds). A seller pushes the pool from -0.25% to -8.26% in one transaction (warm; second pass measured).
- **expected:** README:766-767: 'a single sell can still cross about 1,000 initialized ticks under EIP-7825's per-transaction cap'; P4: afterSwap never reverts for a swap the pool accepts
- **actual:** tolled sell 17,551,234 / 17,353,411 gas (> 16,777,216); the same ticks crossed without the walk 13,410,829 / 13,012,284 gas
- **reachableAtDeploy:** true
- **fix:** Restate README:765-767 with the measured limit (about 770 initialized ticks per tolled sell under 2^24), or bound the walk's gas (for example by tolling at the end rate past N crossed ticks, which would charge more, never less). Econ impact: no money moves. A dump of more than about 770 initialized ticks must be split, which P1 makes toll-neutral, so the cost is only the extra base gas. Swaps toward $1 never walk (:171) and are unaffected; a buy that overshoots past +0.25% from far below can set its price limit at the band.
- **items:** ["peg-toll-econ"]
- **verify:** {"ran": true, "result": "verified: FAIL in both token orders, tolled sell 17447924 / 17247632 gas >= 16777216; same ticks without the walk 13337566 (logged). The item reported 17551234 / 17353411; †
- **note:** Disagreement on C4: peg-toll-math said it holds, from a †
- **test.ran:** forge test --use solar --match-path test/scratch/Edge.t.sol †
- **test.result:** [FAIL: C4: the tolled sell is over EIP-7825's cap, the pool's own work is not: 17551234 >= 16777216] test_Edge_gas800() (Edge1Test); [FAIL: ... 17353411 >= 16777216] (Edge0Test). Logs: tolled sell over 800 initialized ticks 17551234 / 17353411; †

_Source not reproduced (size; see the note at the top of this report)._

### 8. M08-F2 (low): RELEASE naming a payload is refused at propose on a never-held nonce: a stranger's execute reverts the Safe's [hold, pause, propose(RELEASE h)] and the pause with it
- **Merge:** merge-08; verification: verified
- **foundBy:** ["BAE-F2 (bridge-acts-econ only)"]
- **property:** P1
- **claim:** C4
- **files:** ["src/bridge/ImdBridge.sol:1015-1021", "src/bridge/ImdBridge.sol:730-734"]
- **sequence:** DVNs store a forged packet at nonce n (over the honest one). The Safe sends [hold(n), pause(eid), propose(RELEASE(n, honest hash))] so only the honest payload may run at n. The forger executes the stored packet first (path still open): it mints/queues and the endpoint clears n. hold(n) is then a silent no-op (stored == 0, :734), RELEASE with h != 0 needs holds.until != 0 (:1021): BadPayload, the whole MultiSend reverts, pause included. The forger keeps minting on the open path until the Safe re-signs a batch without the RELEASE. DROP (h = 0) was made order-proof for exactly this front-run (wave-6 J1, :1018-1020); RELEASE naming a payload was not.
- **expected:** P1: no stranger can make a Safe incident batch revert at propose, for X in every act the batch carries.
- **actual:** Batch reverts (ok = false), path not paused, a further forged 3,000 imdUSD mints right after.
- **reachableAtDeploy:** true
- **fix:** Accept RELEASE(h != 0) on a never-held nonce at propose (as DROP) and make its apply a no-op when until == 0; or state in the runbook and README that RELEASE naming a payload is proposed only after the hold landed (never in the hold's batch). Econ: the forger gains the open-path window between the reverted batch and the Safe's next one, bounded by the instant cap and the inbound limit.
- **note:** Math and order reported P1/C4 holds (math: P1 not-checked) †
- **verify:** {"ran": "forge test --use <f19>/solar --no-dynamic-test-linking --match-path test/scratch/ActsEcon.t.sol --match-test test_P1 -vv", "result": "verified: [FAIL: P1: a stranger's execute reverted the Safe's [hold, pause, †
- **test.ran:** forge test --use solar --no-dynamic-test-linking †
- **test.result:** [FAIL: P1: a stranger's execute reverted the Safe's [hold, pause, propose(RELEASE h)]] test_P1_releaseNamedBatchRevertedByStrangerExecute() (gas: 1062211) Logs: batch landed false paused false minted after the Safe's reverted batch 3000000000000000000000

_Source not reproduced (size; see the note at the top of this report)._

### 9. SO-2 (low): MorphoLender APPROVE never reads the StockOracle's pulse: a 4663 stock market can be approved with an oracle that prices through the sequencer grace
- **Merge:** merge-09; verification: verified
- **property:** P4
- **claim:** P4 (outside the sequencer grace)
- **files:** ["src/morpho/MorphoLender.sol:20-28", "src/morpho/MorphoLender.sol:307-317", "src/stocks/StockOracle.sol:203", "src/stocks/StockOracle.sol:228", "script/deploy/StageChain.sol:63"]
- **sequence:** Safe proposes APPROVE for a Morpho market whose StockOracle was built with pulse = 0 (constructor accepts it, :203); after 48 h any account applies; _check reads VERSION, token, loanToken, morpho, governor, calendar, JUMP only. price() then never consults the chain's Pulse (:228), so borrow and liquidate price during a sequencer grace. Same gap for MIN_ANSWER (F7 floor) and SESSION_ROUNDS: APPROVE bounds neither.
- **expected:** APPROVE refuses a stock oracle whose pulse is not the chain's Pulse (P4 holds for every approvable market).
- **actual:** Approved (indexOf != 0) and price() = 100e8 x 1e28 with pulse() == address(0).
- **reachableAtDeploy:** false
- **fix:** Add pulse() (and MIN_ANSWER) to IStockOracleReads and require o.pulse() == an immutable chain Pulse given to MorphoLender (zero only where the chain has none).
- **foundBy:** ["stock-oracle-order (SOO-2)"]
- **verify:** {"ran": true, "result": "verified: [FAIL: P4: an approved 4663 stock oracle has no sequencer grace] test_P4_approveAcceptsOracleWithoutGrace() (gas: 5266443)", "forge": "1.9.0 (6056c5845d34205a83cf7108042adb137325c9df, †
- **test.ran:** true
- **test.result:** [FAIL: P4: an approved 4663 stock oracle has no sequencer grace] test_P4_approveAcceptsOracleWithoutGrace() (gas: 5266443)

_Source not reproduced (size; see the note at the top of this report)._

### 10. SFJ-1 (low): A second forced sale of the same seat inside the first borrower's SALE_CLAIM_WINDOW overwrites soldFrom: the first borrower's unreported reward goes to the first buyer
- **Merge:** merge-10; verification: verified
- **property:** P3 (sheet C6; README:791-792 HS-3)
- **claim:** C6: soldFrom is overwritten by a second forced sale within 2 days, and the first borrower loses a pending reward to the second borrower (the first buyer).
- **files:** ["src/house/seats/SeatJoin.sol:689", "src/house/seats/SeatJoin.sol:589", "src/house/seats/SeatJoin.sol:615", "src/house/seats/SeatJoin.sol:716-717"]
- **sequence:** (1) alice's seat 1 position is forced-sold by take; soldFrom[1]=(alice, now+2d). (2) The buyer bob re-deposits seat 1 and opens a position near its limit in the same block. (3) One hour later the median falls one in-cap step (attester key or market); the Liquidator opens an auction on bob's position and bob's second address takes it. _sold writes soldFrom[1]=(bob, now+2d), replacing alice's record unconditionally (SeatJoin.sol:689). (4) Still inside alice's window, anyone claims alice's pending 100 IMD at the distributor: onRewards credits bob (SeatJoin.sol:717).
- **expected:** owed[1][IMD][alice] == 100e18 (the reward was earned under alice and reported inside her window, P3 / README:791-792)
- **actual:** owed[1][IMD][alice] == 0 and owed[1][IMD][bob] == 100e18. Bob, with a second address as the taker, pays 111.87 imdUSD in total (liquidation penalty plus upfront fee on a $3,200 seat, 1,100 debt), so any pending reward above about $112 of the seat's makes the overwrite profitable. It needs bob's position to become liquidatable inside alice's window: bob borrows at the limit, so any in-cap fall of the median does it. An unrelated second forced sale inside the window has the same effect, with no attacker needed. README:791-792 states only that arrivals are the borrower's for the window after A forced sale. It does not mention that a later sale cuts that window short, so the outcome is worse than written.
- **reachableAtDeploy:** true
- **fix:** In _sold, keep an unexpired earlier record: if (soldFrom[tokenId].until > block.timestamp) keep the earlier holder (or store a short list or a per-holder until and credit the earliest unexpired borrower), e.g. `Sold memory s = soldFrom[tokenId]; if (s.until <= block.timestamp) soldFrom[tokenId] = Sold(owner, uint64(block.timestamp + SALE_CLAIM_WINDOW));`. Alternatively, refuse deposit of a seat whose soldFrom window is still open.
- **foundBy:** ["seat-feed-join-math (SFJ-M1)", "seat-feed-join-order (SFJ-O1)", "seat-feed-join-econ (SFJ-ECON-1)"]
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), --use solar 0.3.0-dev+commit.a2b44354 (from the v1.9.0 linux_amd64 release tarball; sha256 not pinned by the brief)", "result": "verified. †
- **note:** All three items give severity low. †
- **test.ran:** true
- **test.result:** [FAIL: P3: alice's reward reported inside her window left her: 0 != 100000000000000000000] test_C6_secondForcedSaleInsideWindowMovesBorrowersPendingRewardToFirstBuyer() (gas: 6421577). †

_Source not reproduced (size; see the note at the top of this report)._

### 11. SFJ-2 (low): Figure fall bound rounds down: a small accepted figure falls more than 20% per new attestation (4 -> 3 = 25%, 1 -> 0 = 100%, type then prices 0)
- **Merge:** merge-10; verification: verified
- **property:** SeatFeed NatSpec :46-47 'The FIGURE ... steps by the same rule, at most 20% down and 25% (+1 seat) up per new attestation' and acceptedFigure :153-155 ('moved at most 20% down'); outside sheet P1-P4, which bound only the median fall and the figure rise
- **claim:** none on the sheet (writer/reader grep of _cappedFigure)
- **files:** ["src/house/feeds/SeatFeed.sol:176", "src/house/feeds/SeatFeed.sol:46-47", "src/house/feeds/SeatFeed.sol:244"]
- **sequence:** Recorded figure 4 (1 ETH median, ETH 3000). One strictly newer attestation with figure 0 (any attestation; the figure is not under the leaf's epoch cap). acceptedFigure = floor(4 x 0.8) = 3; latestValue 120e18 -> 90e18 (-25%). From figure 1: floor(0.8) = 0, liquidity 0, latestValue 0 (type unpriced).
- **expected:** accepted figure >= 80% of the one before it (figure 4 -> at least 3.2, i.e. 4 if rounded toward the bound)
- **actual:** 4 -> 3 (25% fall), 1 -> 0 (100% fall); the value scales 1:1 with the figure below FULL_LIQUIDITY (100)
- **reachableAtDeploy:** yes while sales7d is small (fewer than 5 seats sold per week: any figure 1..4 steps more than 20%); the deviation is at most one seat per step, so the effect is bounded to small-depth seat types where liquidity is already <= 4%
- **fix:** Round the figure's lower bound up: lowest = (base * 8000 + 9999) / 10_000, or restate the bound as '20% rounded down to a whole seat' in the NatSpec and README:786-790.
- **foundBy:** ["seat-feed-join-math (SFJ-M2)"]
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), --use solar 0.3.0-dev+commit.a2b44354 (from the v1.9.0 linux_amd64 release tarball; †
- **test.ran:** true
- **test.result:** [FAIL: figure fell more than 20% in one new attestation: 30000 < 32000] test_figureFallsMoreThan20PctPerAttestation() Logs: figure 4 -> 3, value 120000000000000000000 -> 90000000000000000000; †

_Source not reproduced (size; see the note at the top of this report)._

### 12. M1 (low): lowerCap (core and house) reverts OutOfBounds when a stranger applies the matured SET_CAP raise in front of it; the Safe's halt is lost and borrowers draw at the raised cap
- **Merge:** merge-12; verification: verified
- **property:** P1 (and P2)
- **claim:** C4
- **files:** ["src/Parameters.sol:147", "src/Parameters.sol:136-140", "src/house/Parameters.sol:208", "src/ParametersRules.sol:99", "src/house/ParametersRules.sol:131", "src/Ledger.sol:326", "src/house/Ledger.sol:342"]
- **sequence:** Safe halts a type: lowerCap(ETH, 1e18) with no cap standing (lands; borrowing measured at $1). Safe proposes SET_CAP(ETH, 2000e18) to resume (valid: <= live low). 48 h later, an incident: the Safe sends lowerCap(ETH, 1e18) to keep the halt and drop the raise. Order A (Safe first): lands, raise dropped, borrowing stays shut. Order B: any account calls applyPending(21) earlier in the same block (cost: gas only); cap = 2000e18; the Safe's lowerCap(ETH, 1e18) now fails `cap_ < cur / 100` (1e18 < 20e18) and reverts with its whole batch; a borrower then draws 1,000 imdUSD against 1 WETH at the $2,000 borrow price.
- **expected:** P1: the instant act lands with the same state whichever side of a stranger's applyPending it falls (cap 1e18, no SET_CAP pending)
- **actual:** Order B: lowerCap reverts OutOfBounds; cap stays 2000e18; borrowing on the type is open until the Safe re-sends two lowers (lowerCap(ilk, >= new cap / 100) then the target). Who gains: every borrower of the type (and the stranger, who may be one) gets the raised borrow price for the window, for the gas of one applyPending. Known line README:749-751 states the 1/100 guard against the cap standing and that a too-low figure 'only tightens'; it does not state that the guard makes the Safe's lower revert in one order and leaves the raise in force, which is worse than written (the GIA-1 fix aimed exactly at 'the pending raise it would have dropped survived', Parameters.sol:143-145).
- **reachableAtDeploy:** true
- **fix:** Measure the unit guard against the figure the Safe saw, not the post-apply cap: e.g. lowerCap(ilk, cap_, ref) refusing only cap_ < min(cur, ref) / 100, or skip the guard when cap_ >= the cap standing before the last SET_CAP apply (record it at apply). Alternatively, the Safe's incident batch for a halted type is cancel(SET_CAP)-free: lowerCap(ilk, liveLow/100) then lowerCap(ilk, target).
- **items:** ["safe-instant-acts-order (F1)", "safe-instant-acts-econ (F1)"]
- **severityNote:** order: low; econ: low. Agreed: low.
- **orderSequence:** 1) Safe lowerCap(ETH,10e18) after an incident. †
- **orderActual:** Order A (act alone): cap 10e18 and the raise is dropped. †
- **orderFix:** In lowerCap, apply the 1/100 unit guard against the cap †
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df) --use solar (solar 0.3.0-dev+commit.a2b44354, Solidity 0.8.38), at 619ffff, --match-path test/scratch/<file>", "result": "verified. †
- **test.ran:** true
- **test.result:** econ: forge test --use solar --match-path test/scratch/SafeInstantEcon.t.sol: [PASS] test_F1_safeFirst_lands() (gas: 361410); [FAIL: OutOfBounds()] test_F1_strangerFirst_lowerCapReverts() (gas: 373833). †

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** Several item files are concatenated into this one block, and solc rejects it as a single file ('Multiple SPDX license identifiers'). Split it at each `// SPDX` line to build.

### 13. M2 (low): House Allocator.lowerLimit / lowerSlippage revert when a stranger applies a matured SET_LIMIT / SET_SLIPPAGE in front; after lowerLimit reverts, the bucket keeps the applied (looser) slope
- **Merge:** merge-12; verification: verified
- **property:** P1
- **claim:** C4
- **files:** ["src/house/peg/Allocator.sol:480", "src/house/peg/Allocator.sol:495", "src/house/peg/Allocator.sol:560", "src/house/peg/Allocator.sol:594", "src/house/peg/Allocator.sol:494-495", "src/house/peg/Allocator.sol:477-480", "script/house/deploy/StageGenesis.sol:147", "README.md:45-47"]
- **sequence:** 1) A pending SET_LIMIT reshapes a bucket from (max 100e18, slope 1e18) to (max 50e18, slope 5e18) and matures. SET_LIMIT validation (:560) only checks action != 0, so any shape is allowed. 2) In the incident block the Safe sends lowerLimit(action,target,80e18,0.1e18), meant to drop that proposal and tighten. Any account applies SET_LIMIT first. The new max is 50e18 < 80e18, so lowerLimit reverts BadPayload (:480). The same happens with lowerSlippage(80) after a stranger applies a matured SET_SLIPPAGE(50) (:495).
- **expected:** P1: an instant act lands on a valid input in both orders (min semantics, as in every other lower* act), and a pending raise never outlives it.
- **actual:** Order A: max 80e18, slope 0.1e18, and the proposal is dropped. Order B: the act reverts. The bucket stands at slope 5e18 (50x the Safe's figure) until the Safe re-sends with figures recomputed against the applied values. Any other act in the same Safe batch (removeTarget, ...) reverts with it. This sits outside the sheet's FILES list, which the brief's grep step covers. No README known issue names it.
- **reachableAtDeploy:** unresolved (order: true; econ: false; see severityNote)
- **fix:** Use min semantics: `maxAmount = min(maxAmount, l.maxAmount); slope = min(slope, l.slope)` (and `bps = min(bps, maxSlippageBps)`) instead of reverting, as Parameters._lowerLine and MinterHub.lowerCap do.
- **items:** ["safe-instant-acts-order (F2, low)", "safe-instant-acts-econ (F2, info)"]
- **severityNote:** Disagreement. order: low, reachableAtDeploy true †
- **econSequence:** Safe proposes SET_SLIPPAGE(30); 48 h; †
- **econActual:** reverts BadPayload (50 > 30); †
- **econFix:** if (bps >= maxSlippageBps) { _cancelPending(...); return; †
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df) --use solar (solar 0.3.0-dev+commit.a2b44354, Solidity 0.8.38), at 619ffff, --match-path test/scratch/<file>", "result": "verified. †
- **test.ran:** true
- **test.result:** order: [FAIL: P1: lowerLimit reverted after a stranger's apply] test_F2_lowerLimitRevertsAfterStrangersApply() (gas: 248841) A max: 80e18 A slope: 0.1e18 B max: 50e18 B slope: 5e18 / [FAIL: P1: lowerSlippage reverted after a stranger's apply] †

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** Two files are concatenated here. Split at each `// SPDX` line to build.

### 14. M3 (low): A frozen row's reportLoss still burns the reserve and zeroes the low-water mark; freeze is not a cure for the mark-zeroing, restore just makes it permanent
- **Merge:** merge-12; verification: verified
- **property:** P1/P2 (freeze) and README:736-741
- **claim:** C6
- **files:** ["src/hub/MinterHub.sol:207-220", "src/hub/MinterHub.sol:397-405", "src/hub/MinterHub.sol:629-666", "README.md:736-741"]
- **sequence:** reserve=20k (spoke paid in); RELEASE_RESERVE(1k) proposed -> reserveLow=20k; Safe freeze(row); the row's spoke calls reportLoss(20k): _coverFromReserve burns 20k reserve, _fell sets reserveLow=0; restore(20k) is frozen so mints nothing back; after 48h the matured RELEASE_RESERVE reverts at apply.
- **expected:** README:739-740 'The cure is the Safe's instant freeze(row)': after freeze the spoke can no longer lower the mark
- **actual:** reportLoss is never gated by frozen (P6), so a frozen misbehaving spoke with outstanding >= reserve zeroes reserveLow once per reserve refill; the reserve is not round-tripped but lost to covered_s until RELEASE_COVERED/repayReserve. Bounded by the row's outstanding; no imdUSD leaves the system, liveness of RELEASE_RESERVE/SET_EXOTIC_CAP only.
- **reachableAtDeploy:** yes, for any non-exotic row with outstanding; an exotic row is limited by the 'held' mark of non-exotic rows
- **fix:** state in README that freeze stops the round trip but not a first reportLoss; or have a frozen row's reportLoss cover from the reserve only after the Safe's release, or re-propose after the reserve refills.
- **items:** ["safe-instant-acts-math (F1)"]
- **severityNote:** math: low. order (C6 holds) and econ (C6 holds, note) see †
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df) --use solar (solar 0.3.0-dev+commit.a2b44354, Solidity 0.8.38), at 619ffff, --match-path test/scratch/<file>", "result": "verified as †
- **test.ran:** forge test --use .cache/solc/solc --match-path †
- **test.result:** [FAIL: C6: the mark survives the freeze: 0 <= 0] test_frozenSpokeStillZeroesMark() (the inverse assertion, mark==0 and apply reverts, passes)

```solidity
// ===== math F1: test/scratch/H.t.sol
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;
import {HubBase} from "test/utils/HubBase.sol";
contract HFreeze is HubBase {
    function setUp() public { _setUpHub(); }
    function test_frozenSpokeStillZeroesMark() public {
        mod.mint(address(mod), 50_000e18);
        mod.pay(20_000e18);                       // reserve = 20k
        _gov(abi.encode(hub.RELEASE_RESERVE(), uint256(1_000e18))); // sets the low-water mark at 20k
        assertEq(hub.reserveLow(), 20_000e18);
        vm.prank(governor); hub.freeze(0);        // the stated cure
        mod.report(20_000e18);                    // a frozen row's loss report is never blocked
        uint256 back = mod.restore(20_000e18);    // frozen: mints nothing back
        assertEq(back, 0);
        assertEq(hub.reserve(), 0, "reserve burned for good");
        assertGt(hub.reserveLow(), 0, "C6: the mark survives the freeze");
        _pass(48 hours);
        _apply(0x03);                              // matured RELEASE_RESERVE must still apply
    }
}
```

### 15. FG-1 (low): Two or more signed future-dated windows on a remote leaf with no block clock lock honest windows out for days to weeks (WindowNotAdvancing, then WindowBehindClock); README:1615-1618 says such a window 'no longer locks later honest ones out' (known issue, worse than written)
- **Merge:** merge-13; verification: verified
- **foundBy:** ["feed-guards-order F1", "feed-guards-econ FGE-1"]
- **property:** P3
- **claim:** C5 (clock side effect); README 'Remote clock' known issue, worse than written
- **files:** ["src/house/feeds/SwarmFeed.sol:450", "src/house/feeds/SwarmFeed.sol:462-474", "src/house/feeds/SwarmFeed.sol:492-512", "README.md:1615-1618"]
- **sequence:** Chain 8453 consumer, data chain 1 (no block clock), 1 h leaf, 30 days old, honest relays have the clock at the head. In ONE block, k requestIds over the same window dated at the origin bound are relayed (each needs the attester signature; relay is permissionless). Honest head advances at 99% of slots; an honest window is tried every 600 s. Econ variant (FGE-1): 365-day-old leaf, the attester key signs windows toBlock = clockBlock + 300 with one issuedAt, all relayed in ONE block; each is admitted (projectedHead(issuedAt) == clockBlock with no time elapsed) and moves the clock PARENT_SLACK further.
- **expected:** P3 / README:1615-1618: honest windows held back by at most about k x PARENT_SLACK blocks of honest progress (k=2: <= 7,872 s on a 600 s grid; one window <= ~4,236 s).
- **actual:** k=1: 4,200 s (within bound). k=2: 169,200 s (47 h), clock 600 blocks ahead. k=9: 1,219,800 s (14.1 days), 2,460 blocks ahead. Econ: 200 windows in one block, clock 4,455 blocks ahead, honest windows refused 2,346,000 s (~27 days). First refusal WindowNotAdvancing (0xfb7e8930), then WindowBehindClock (0xdb340b04): the lastToBlock cap (proven-pool F1) fixes only the first; the excess lead is recovered at the projection's drift (~2% of slots), not at honest block progress. The 1 h leaf reads stale throughout, so the house Pricer reads the type unpriced (no borrow, no liquidation) for the lockout. Both items: the README known issue understates this.
- **reachableAtDeploy:** false
- **reachNote:** Both items: not reachable at day 1. †
- **fix:** Bound the CUMULATIVE lead windows can give the clock over a projection they cannot move (e.g. cap next at projectedHead(issuedAt) + PARENT_SLACK measured from an anchor a same-issuedAt window cannot raise, or judge WindowBehindClock against that unpushed projection), keeping outage catch-up working; at minimum restate README:1615-1618 and the SwarmFeed comment (k >= 2 windows lock honest ones out for about (k-1) x 300 / 0.021 slots). Neither item implemented or tested a fix.
- **verify:** {"ran": "forge test --use solar --match-path 'test/scratch/*.t.sol' --gas-limit 1000000000000 -vv; †
- **test.ran:** forge 1.9.0 test --use solar --match-path †
- **test.result:** PASS test_one (k=1 refused 4200 s, ahead 300). FAIL test_two: 'two windows hold honest ones back past 2 x PARENT_SLACK of progress: 169200 > 7872' (ahead 600). FAIL test_nine: 1219800 > 33327 (ahead 2460).

_Source not reproduced (size; see the note at the top of this report)._
- **alsoTest:** 4 other source(s) given in the merge are not reproduced here for size; their recorded results: {"from": null, "sourceAsPorted": null, "originalRan": null, "originalResult": null}

### 16. FG-3 (low): A return from a rate dip is harvested as yield: a position that borrowed during a within-skew dip pays yieldFee on the whole recovery, far above cap x time since the last poke or harvest
- **Merge:** merge-13; verification: verified
- **foundBy:** ["feed-guards-order F2"]
- **property:** P4
- **claim:** P4 as worded (C6 area)
- **files:** ["src/feeds/RateFeed.sol:80-89", "src/LedgerBase.sol:389-418", "src/feeds/RateFeed.sol:40-43", "script/DeployConfig.sol:336", "script/DeployConfig.sol:802"]
- **sequence:** Base-wstETH-shaped rig (yieldFee 10%, skew 5%): rate answer reads 4% low (inside skew, so borrowing stays open); alice opens 10 shares and borrows 10,000; 12 s later the answer returns; any account calls harvest.
- **expected:** P4: about cap x 12 s: 1,388,888,888,875 wei of shares (0.0000014).
- **actual:** 400,000,000,000,000,000 wei taken (0.4 share, 4% of collateral); at the bound low worth 1,000e18, debt credit 900e18: the borrower loses 100e18 (0.4% of collateral). Bounded by yieldFee x dip x collateral; needs the borrower's own borrow (or their signed open relayed) while the source reads low. The Base source is a Chainlink answer, so a wrong-low spike is in the threat model; a real slash and recovery would be real appreciation.
- **reachableAtDeploy:** true
- **reachNote:** Base wstETH (DeployConfig.sol:802: yield rate †
- **fix:** Either restate P4 and the RateFeed NatSpec/README (the return to highRate is harvestable by positions marked below it), or set a position's first mark to max(rate(), highRate) so a return is never yield (trade-off: after a real loss nothing is harvested until the old high). Fix not tested.
- **verify:** {"ran": "forge test --use solar --match-path 'test/scratch/*.t.sol' --gas-limit 1000000000000 -vv; †
- **test.ran:** forge 1.9.0 test --use solar --match-path †
- **test.result:** FAIL 'P4: harvest took more than cap x time since the last harvest: 400000000000000000 > 1388888888876'; logs mark 1.2e18, taken 4e17, credit 9e20, worthAtLow 1e21.

_Source not reproduced (size; see the note at the top of this report)._

### 17. M14-1 (low): Core RateFeed.converged() over a rate source that reverts with data on unknown selectors makes the house Pricer quote revert (neither priced nor unpriced)
- **Merge:** merge-14; verification: verified
- **property:** P1
- **claim:** C1
- **files:** ["src/feeds/RateFeed.sol:124-126", "src/house/feeds/FeedTraits.sol:57-62", "src/house/Pricer.sol:129"]
- **sequence:** 1) core RateFeed over a vault whose fallback reverts with data (UnknownSelector). 2) The feed prices: latestValue > 0 (core Pricer reads no trait). 3) House Pricer.quoteAt, with the feed as median and spot, reaches FeedTraits.converged(median) -> RateFeed.converged() -> FeedTraits.converged(rateSource) -> TraitUnreadable. The whole quote reverts, so a house liquidation or the sleeve's first-loss pricing reverts.
- **expected:** Priced (the feed has a value) or unpriced; a trait read failing must not revert the quote.
- **actual:** quoteAt reverts TraitUnreadable(vault). A plain vault with no fallback prices normally (baseline test passes).
- **reachableAtDeploy:** Not established. It needs a rate source whose fallback reverts WITH data on unknown selectors (some proxies or guarded vaults). I did not check the deployed sources, so only the mechanism is shown. A source that reverts with empty data is fine.
- **fix:** In core RateFeed.converged() (and house composites) catch TraitUnreadable from a rate source and return false (not converged, which still prices); or read the rate source's trait only through a try/catch that treats any failure other than out-of-gas as 'absent'.
- **originalId:** x-feeds-consumers F1
- **items:** ["x-feeds-consumers"]
- **note:** Merge note: src/house/feeds/FeedTraits.sol:27-34 NatSpec †
- **verify:** {"ran": "forge test --use solar --match-path test/scratch/C1.t.sol -vvv, in .cache/audit at 619ffff", "result": "verified: [PASS] test_C1_baseline_plain_source_prices(); †
- **test.ran:** forge test --use solar --match-path test/scratch/C1.t.sol †
- **test.result:** [PASS] test_C1_baseline_plain_source_prices(); [FAIL: TraitUnreadable(0xF628...20a)] test_C1_core_composite_converged_reverts_house_quote()

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** Reachability cross-reference: merge-13 (feed-guards C1, §3) read every deployed rate input on forks (chain 1 block 26565736, Base block 66523787, chain 4663, listed in §5b). None answers `converged()` with revert data. So M14-1 needs a rate source that governance would have to add. Nothing deployed at day 1 triggers it, and I read it as info at deploy configuration. The merge's `low` is kept as copied.

### 18. XPMF-1 (low): Sweeping pending toll in front of one's own module exit lowers the exit fee (and sweeping behind one's own mint avoids a mint fee): the module's price depends on who orders the permissionless sweep
- **Merge:** merge-15; verification: verified
- **property:** P1/P2 (owned value is taken out only through the module's priced exit), sheet C2 and stable-module C5
- **claim:** C2
- **files:** ["src/peg/PegHook.sol:299", "src/peg/PegHook.sol:306", "src/peg/StableModule.sol:243", "src/peg/StableModule.sol:514", "src/peg/StableModule.sol:708", "src/peg/StableModule.sol:38"]
- **sequence:** Toll claims pending on the hook (4,823.84 USDC from a third party's push). Exiter calls PegHook.sweep (anyone, :299) so the USDC lands in the leg's idle, raising the liquid L that redeem prices on (:243), moving the exit along the falling fee curve f(l) (:514); then StableModule.redeem(15,000 imdUSD). Mint side: minting before the sweep reads a lower L, so a lower mint fee g(l) (:708).
- **expected:** An exit's price does not depend on whether the actor sweeps toll they did not pay first; the module says 'depositing first buys nothing: the deposit sits on the cheap end and its own exit pays for it' (StableModule.sol:38), and the toll is owned value with 'no way out except as the stable side of an exit'.
- **actual:** Same state, same exit of 15,000 imdUSD: 14,955.188049 USDC without the sweep, 14,966.691306 USDC with the sweep in front (+11.503257 USDC, 0.24% of the pending toll, taken from the fee the leg's owned value would have earned). Mint of 4,000 USDC: 3,996.48 imdUSD with no sweep in front, 3,996.000620 with it (the minter gains 0.479 by minting before anyone sweeps). Bound: at most (feeMax - feeMin) x pending toll per exit, 0.4% at deploy, up to MAX_EXIT_FEE 1% at a governance-settable curve. Not a loss to users; no README line states it (searched 'sweep', 'donat', 'owned value').
- **reachableAtDeploy:** true
- **fix:** Make the order fixed: have StableModule.mint and redeem pull the hook's pending claims before pricing (call PegHook.sweep for the leg's stable and imdUSD first), or price exits and mints on the liquid reserve excluding arrivals in the same block; otherwise state the effect and its bound in README 'Stable module and peg toll'.
- **items:** ["x-peg-module-floor"]
- **status:** verified
- **verify:** {"ran": "forge test --use solar --match-path test/scratch/XPegModuleFloor.t.sol --fuzz-runs 512 -vv, in a clone of imdusd/imdusd-v2-audit at 619ffff (codeload tarball, libs vendored), test file byte-identical to the †
- **mergeNotes:** ["Cited lines checked at 619ffff: src/peg/PegHook.sol:299 †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: C2: sweeping in front changed the exit: 14966691306 != 14955188049] test_C2_sweepInFrontOfExitPaysMore() (gas: 447759); logs: pending toll (USDC units) 4823836309 / exit out, no sweep 14955188049 / exit out, sweep in front 14966691306. †

_Source not reproduced (size; see the note at the top of this report)._

### 19. LRH-1 (low): A matured ADD_SLEEVE_ILK(edge=true), which any account can apply, sets edgeIlk[ilk] without first accruing the type. The next accrual splits every bit of interest pending since the last one at edgePremium, sending it to the edge sleeve instead of the Treasury. Whoever orders the apply against an accrue picks the split.
- **Merge:** merge-02; verification: unverified
- **items:** ["liq-record-house-order (F1)", "liq-record-house-econ (LRH-E1)"]
- **property:** P4
- **claim:** C5/C8 (a writer of edgeIlk that the sheet does not list)
- **files:** ["src/house/ParametersRules.sol:384-388", "src/house/LedgerBase.sol:325", "src/house/ParametersRules.sol:370-374", "script/house/DeployConfig.sol:536"]
- **sequence:** 1) A house type with debt (carol: ETH 1,000 WETH, 500,000 imdUSD at 10%) goes untouched for 30 days. 2) The Safe proposes ADD_SLEEVE_ILK(ETH, edge=true, ...). 3) 48h later a stranger calls applyPending(ADD_SLEEVE_ILK) without accruing first: edgeIlk[ETH] flips to true (ParametersRules.sol:384-388) and no accrual runs. 4) The next accrual (anyone, same block) splits all 32 days of interest at edgePremium (LedgerBase.sol:325 reads edgeIlk when it accrues, not when the interest was earned). | order item: A type with debt and no sleeve (ETH, 10,000,000 imdUSD at 10%). The Safe proposes ADD_SLEEVE_ILK(ETH, edge = true). The type is not touched for 10 days (27,449.80 imdUSD of interest not yet booked). Order 1: any account calls ledger.accrue(ETH), then any account applies. Order 2: any account applies first, then the type accrues.
- **expected:** As for SET_EDGE_PREMIUM (ParametersRules.sol:372 accrues every type before the write): interest that accrued while the type was not an edge type is booked to the Treasury in full, whoever applies and in whatever order. Order 1 books 0 to the edge sleeve.
- **actual:** econ: Edge sleeve booked 878.39 imdUSD (20% of 4,391.97 imdUSD of interest earned before the listing); the Treasury booked 3,513.57 instead of 4,391.97. If anyone accrues first, the edge books 0. So whoever orders the apply decides which side gets the gap. | order: Order 2 books 5,489.96 imdUSD (edgePremium 20% of the 27,449.80) to the edge sleeve (bookedEdge) instead of the Treasury. The apply sets edgeIlk[ilk] = true (ParametersRules.sol:385) with no accrue, and _mintInterest (LedgerBase.sol:325) splits the whole pending amount by the flag as it reads at the next accrual. Bound: edgePremium (at most 50%) x the type's interest since its last accrual; nothing is minted, the split between bookedEdge and bookedTreasury moves. An edge depositor applies first; anyone else can accrue first.
- **reachableAtDeploy:** The items disagree. Econ says yes, after one Safe-governed ADD_SLEEVE_ILK: deploy edgePremium is 0.2e18 (DeployConfig.sol:536, confirmed by this merge) and the apply is permissionless. Order says false. Merged: reachable after one governed act at deploy config. The bound is edgePremium (<=0.5) x the type's unaccrued interest. Value moves from Treasury to edge depositors and no user funds are lost, so the severity is low.
- **fix:** In the ADD_SLEEVE_ILK apply, call ILedgerAccrue(ledger).accrue(ilk) before edgeIlk[ilk] = true (the SET_EDGE_PREMIUM pattern).
- **verify:** {"ran": false, "result": "unverified: NOT RE-RUN by this merge. `forge test --use solar` at 619ffff stopped before compiling, with 'Encountered invalid compiler version in <every file>: No compiler version exists that †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: P4: interest accrued before the listing is split at the premium then in force (0 for a non-edge type): 878393694877087633702 != 0] test_F1_edgeListingRepricesInterestAccruedBeforeIt() (gas: 2095115). Logs: edge booked, accrued first: 0; †

_Source not reproduced (size; see the note at the top of this report)._
- **test.alsoFoundBy:** second item source not reproduced for size; result: forge test --use solar --match-path test/scratch/LrhFindings.t.sol -vv (file placed in the audit clone's test/scratch/; imports test/house/utils)
[FAIL: P4: interest accrued before the apply is split as it accrued: 5489960592981797710640 != 0] test_F1_addSleeveIlkEdge_orderIndependent() (gas: 37191966)
Logs:
  ETH interest pending at the apply: 27449.802964908988553200
  booked to the edge sleeve, accrue first: 0.000000000000000000
  booked to the edge sleeve, apply first: 5489.960592981797710640

> **Write-up note:** The source has no pragma or imports. Per the review it fails as stated (`878393694877087633702 != 0`) once a header importing test/house/utils/HouseRig.sol and forge-std console is added. The reviewer reproduced LRH-1 to LRH-4 and SM-M1 at 619ffff (forge 1.8.3, solc 0.8.38 via_ir), although the merges mark them unverified.

### 20. SM-M1 (low): Under an issuer freeze, redeem pays out of the vault AFTER the P1 trim was computed on the pre-pull reserve, so the vault's withdraw rounding is paid by the leg and an exit opens R < minted
- **Merge:** merge-07; verification: unverified
- original id: SMM-1; found by: stable-module-math: SMM-1
- property: P2 (rounding unit is the exiter's; R >= minted never opened by an exit) and P4 (idle + vault >= minted/scale never broken by redeem)
- claim: C3 (second half: the P1 trim skipped for the pull) - the frozen branch has no post-pull cap at all
- files: src/peg/StableModule.sol:236, src/peg/StableModule.sol:244, src/peg/StableModule.sol:270, src/peg/StableModule.sol:273-275, src/peg/StableModule.sol:287-288, src/peg/StableModule.sol:773-781, src/peg/StableModule.sol:611, src/peg/StableModule.sol:314
- reachableAtDeploy: false (Needs a vault on a leg with a freeze selector: README:938 says the only day-1 vault is sUSDS (USDS leg, no freeze selector), so a 48 h SET_YIELD for USDC/USDG must list a vault first; and P below the per-pull rounding (a 0-fee curve governance may set, or P ~ 0 after a reported loss). Size is dust per exit (<= one share's value), but each exit is free to repeat and the consequence (hub loss + leg halt) is larger than the dust.)
- deduplication / disagreement: Only the math item found †
- sequence: Leg with a freezable stable (freezeSelector isBlacklisted) and an ERC-4626 adapter whose share price is not 1 (withdraw burns ceil shares). Owned value P = R - minted small (here: curve set to 0/0/0, which _checkCurve allows; 5,000 wei toll). (1) mint 40k; (2) anyone rebalances 30k into the vault; (3) issuer blacklists the module; (4) any account redeems 20 times (1e18 + k*777): each exit is trimmed by _most on the pre-pull reserve (:274) and then paid by _pull(l, out, to) (:288), whose share rounding lowers min(assets, booked) by out + up to one share's value; (5) issuer unfreezes; any account pokes.
- expected: P2/P4: after every exit (idle + min(assets, booked)) * scale >= minted; poke reports nothing and the leg stays open.
- actual: R = 39979999999999999848951 < minted = 39979999999999999852370 (3,419 wei short after 20 exits); poke (:314) reports the shortfall to the hub as a loss and halts the leg (REOPEN, 48 h, which needs the row to owe nothing). In the unfrozen branch the trim reads the post-pull snapshot (:253, :274) and the same exits hold (SMSeq: 476 pulling exits, out == quote, P4 held).
- fix: In the frozen branch pull first into a measured path or re-snap after `_pull(l, out, to)` and require (s.idle + s.vault) * scale >= minted - burn (revert WouldShort), or trim `out` by the vault's rounding (e.g. _most on assets after previewWithdraw(out)), so the exiter carries the unit as in the unfrozen branch.
- verify: ran=false; NOT RE-RUN: git clone †
- item's recorded run (ran=true): Ran 2 tests for †
[FAIL: P2/P4: exits under a freeze left a shortfall that †
[FAIL: P2: an exit opened R < minted (vault rounding paid †
Logs:
reserve R: 39979999999999999848951
minted : 39979999999999999852370
Suite result: FAILED. 0 passed; 2 failed; 0 skipped

Test source (full, as the item gave it):

[source below]

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** The merge marks this unverified. An independent reviewer reports that it reproduces at 619ffff (forge 1.8.3, solc 0.8.38 via_ir) with the stated message and numbers. I did not re-run it.

### 21. M08-F1 (low): Any account's gas limit turns a matured ENDPOINT_SKIP into a silent no-op: the 400,000 ENDPOINT_GAS floor does not cover EndpointV2.skip's inboundNonce walk over a paused path's verified backlog
- **Merge:** merge-08; verification: unverified
- **foundBy:** ["BAM-1 (bridge-acts-math)", "bridge-acts-order-F1 (bridge-acts-order)", "BAE-F1 (bridge-acts-econ)"]
- **property:** P3 (third clause); README.md:797-798 'so a stranger cannot starve it into a no-op'
- **claim:** C1
- **files:** ["src/bridge/ImdBridge.sol:291", "src/bridge/ImdBridge.sol:1200", "src/bridge/ImdBridge.sol:1201", "src/bridge/ImdBridge.sol:1203", "src/bridge/ImdBridge.sol:1008", "src/bridge/ImdBridge.sol:574", "README.md:797-798", "LayerZero MessagingChannel.sol skip -> inboundNonce while-loop", "README.md:797", "README.md:798", "src/bridge/ImdBridge.sol:1190-1191", "src/bridge/ImdBridge.sol:1200-1203"]
- **sequence:** 1) Safe pauses the path (ENDPOINT_SKIP needs it paused, ImdBridge.sol:1008). 2) While paused, packets keep being verified but cannot execute (lzReceive reverts PathPaused, :574), so lazyInboundNonce stays and the verified backlog grows: here 220 honest packets verified on ReceiveUln302 by the path's own 3 DVNs (no compromise needed; a DVN set can add more). 3) Safe proposes ENDPOINT_SKIP(nonce 221 = inboundNonce+1). 4) At eta any account (or a builder ordering it first) calls applyPending() with gas limit 440,000: gasleft() >= 400,000 at :1200, the low-level call at :1201 gets ~63/64 of what is left, EndpointV2.skip runs out of gas inside inboundNonce's walk over 220 cold slots, ok=false, a SKIP emits nothing (:1203), the proposal is consumed and the slot freed. Repeatable on every re-proposal (48 h each).
- **expected:** The SKIP lands (EndpointV2 accepts it: the control apply with 10,000,000 gas sets lazyInboundNonce to 221) or the stranger's starved apply reverts and the proposal stays.
- **actual:** With a 440,000 gas limit applyPending succeeds, pendingEta = 0, lazyInboundNonce unchanged (nonce not skipped), no Voided event. | math: On a mainnet fork with the real EndpointV2 and K=200 (also K=160): the smallest gas at which applyPending succeeds is 435,000. It succeeds, pendingEta=0, lazyInboundNonce stays 0 (expected 201). With 3,000,000 gas the same proposal lands (control passes). With K=140 and K=120 the skip lands at 435k, so the threshold is between 140 and 160 nonces. NILIFY and BURN do not loop (one or two SLOADs) and void the hash locally anyway, so only SKIP is affected. | econ: RAN on a mainnet fork (block 26,418,627, real EndpointV2 0x1a44076050125825900e736c501f859c50fE728c, Ethereum mainnet archive RPC): with K = 200 the skip costs 543,104 gas; applyPending with 435,000 gas succeeds, pendingEta = 0, lazyInboundNonce stays 0 (not skipped). With 3,000,000 gas the same proposal skips (lazy = 201). Threshold about 145 verified nonces before the hole (~2.7k gas each).
- **reachableAtDeploy:** true
- **reachNote:** yes: any paused path with a backlog of about 150 or more †
- **fix:** Do not treat an out-of-gas failure as a refusal: after the call, revert InfeasibleEndpointAct when it failed with empty returndata (EndpointV2 refusals carry an LZ_* custom error) or when gasleft() <= gasBefore/64 (the EIP-150 tell), so only a real endpoint refusal is a no-op; or forward an explicit gas stipend sized to the backlog the Safe proposes against. | Alternatives from the other items: Tell out-of-gas apart from a refusal: `(bool ok, bytes memory ret) = address(endpoint).call(c); if (!ok && ret.length == 0) revert InfeasibleEndpointAct();`. EndpointV2 refusals return LZ_* custom errors (non-empty), and out-of-gas returns empty data. Alternatively, for SKIP re-check `nonce == endpoint.inboundNonce(..) + 1` after a failed call and revert if the endpoint would have accepted. Raising ENDPOINT_GAS alone does not bound the loop. | Do not turn an out-of-gas failure into a no-op: record g = gasleft() before the call and, if !ok && gasleft() <= g / 63 (the call used its whole allowance), revert InfeasibleEndpointAct so the proposal stays pending; or, for SKIP, compare nonce with endpoint.inboundNonce(this, eid, sender) + 1 in a plain (non-try) view call before the act. Econ: a griefer pays ~435k gas per attempt; the Safe pays 48 h per re-proposal and honest value behind the hole stays locked (workaround UNPAUSE to drain the backlog, re-pause, re-propose: >= 96 h more).
- **verify:** {"ran": "forge test --use <f19>/solar --no-dynamic-test-linking --match-path test/scratch/{C1SkipStarve,SkipGas,ActsEconFork}.t.sol --match-test test_C1 -vv, MAINNET_RPC_URL tried: ethereum-rpc.publicnode.com, †
- **test.chosen:** bridge-acts-order C1SkipStarve.t.sol (kept as strongest: †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: P3/C1: a stranger's gas limit turned an accepted ENDPOINT_SKIP into a silent no-op: 440000 != 0] test_C1_strangerStarvesSkipIntoNoOp() (block: 26418627) (gas: 60169559) Logs: starved apply gas limit (0 = none): 440000. †

_Source not reproduced (size; see the note at the top of this report)._
- **otherTests:** 2 other source(s) given in the merge are not reproduced here for size; their recorded results: ["K=200: [PASS] test_C1_control_skipLandsWithGas(); [FAIL: P3/C1: SKIP starved into a silent no-op: 0 != 201] test_C1_strangerStarvesSkip() (block: 26418627); logs: stranger gas 435000, lazyInboundNonce after 0. K=160: FAIL 0 != 161 at 435000. K=140 / K=120: PASS (lazy 141 / 121): threshold between 140 and 160 nonces.", "[FAIL: P3/C1: a stranger's gas choice turned the Safe's SKIP into a silent no-op: 435000 != 0] test_C1_skipStarvedByStrangerGas() (block: 26418627) (gas: 18233947)\nLogs:\n  EndpointV2.skip gas with backlog 200 543104\n  stranger gas that consumed the SKIP as a no-op 435000"]

> **Write-up note:** Fork run: the item ran this test on an Ethereum mainnet fork at **block 26,418,627** against the real EndpointV2 0x1a44076050125825900e736c501f859c50fE728c, through an "Ethereum mainnet archive RPC" (merge-08 does not name the RPC URL). That is RAN (block 26418627, RPC unnamed). The merge's re-run status is in the verify field above.

### 22. XRR-1 (low): House borrow under a raised rate floor issues new debt below the floor (only a separate lift call moves it)
- **Merge:** merge-16; verification: unverified
- **foundBy:** ["x-rights-record"]
- **property:** GLP-7 floor rule on a borrow / README:715-717
- **claim:** x-rights-record C4
- **files:** ["src/house/Ledger.sol:258-271", "src/Ledger.sol:242-249", "src/house/LedgerSettlement.sol:57-67", "README.md:715-717"]
- **sequence:** 1) house type ETH, position at 1% (floor 1%). 2) Governor proposes rateFloor 20%; after 48 h a stranger applies. 3) Nobody calls lift(id). 4) Owner or BORROW-only operator borrows 400,000 imdUSD: house _adjust checks the floor only when reopening (!hadDebt), so the whole position keeps accruing at 1% until some account calls lift(id).
- **expected:** rate >= 0.2e18 after the borrow (core twin GLP-7: new debt is never issued below the floor in force).
- **actual:** rate stays 0.01e18.
- **reachableAtDeploy:** yes after any governed rateFloor raise on a house type (48 h timelock, any account applies)
- **fix:** In src/house/Ledger.sol _adjust debt-increase branch when hadDebt: if (p.rate < r.rateFloor) { p.rate = r.rateFloor; emit RateSet(id, ilk, r.rateFloor, 0); } before _record; or call lift logic first; or correct README:715-717.
- **verify:** {"ran": false, "result": "unverified: not re-run (merge machine forge 1.8.3, no solar, full via_ir build reported >29 min). †
- **test.sourceNote:** As delivered by the item. †
- **test.ran:** true
- **test.result:** [FAIL: new debt issued below the floor in force: 10000000000000000 < 200000000000000000] test_house_borrowUnderRaisedFloorIssuesDebtBelowFloor() (gas: 332983)

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** Covered-by-KNOWN check (my own reading). audit/goal2/x-rights-record.md lists README:715-717 under KNOWN. At 619ffff that line reads: "**House `lift` is instant**: a raised rate floor (48 h timelock) moves house positions under it to the floor at once: faster interest from then on, no debt added and no health change at that moment. In the core only a borrow moves a position under the floor to it (no premium, the cooldown untouched)." The README says the house moves positions by `lift`. It does not say that a house borrow under the raised floor leaves the position below the floor until somebody calls `lift`. The merge states no worse-than-written consequence, such as how long debt stays below the floor when any account can call `lift`. On that basis I would treat this as **info**, as LRH-2 is, and I keep the merge's `low` only because sections 1-5 copy the merges. The source is a 9-line function. Its rig (test/scratch/XRightsRecordHouse.t.sol, the setUp) appears only as a comment, so the test cannot be built from this report. The merge did not re-run it.

### 23. LRC-2 (info): P2's 'what liquidationNeed reports is what liquidatePosition does' fails for an underwater position: the view reports the whole debt, the liquidation repays only the collateral's worth and books the rest as bad debt
- **Merge:** merge-01; verification: verified
- **property:** P2
- **claim:** P2 (sheet line 27) / Ledger.sol:454-456 natspec
- **files:** ["src/Ledger.sol:454-460", "src/LedgerBase.sol:515", "src/LedgerSettlement.sol:146-151", "src/Liquidator.sol:138", "src/Liquidator.sol:174"]
- **sequence:** ETH (buffer 0.2), 10 ETH / 14,000 imdUSD; price 1,300 (worth 13,000 < debt); read liquidationNeed(id, 1300e18); liquidate(id, 0, max) in the same block.
- **expected:** liquidationNeed == repaid (sheet P2).
- **actual:** liquidationNeed = 14,013.42 (the can't-cover branch returns debt, LedgerBase.sol:515); repaid = 13,000, bad = 1,013.42 (LedgerSettlement.sol:148-151). Effect: the standing-bid gate (Liquidator.sol:174, bidRoom >= need) asks for room for the whole debt, so a sleeve whose room covers the real repay is skipped and the caller path runs. Conservative; no balance is lost or mis-minted. In the campaign, need == repaid + bad on all 42 bad-debt liquidations, and need == repaid on every other one.
- **reachableAtDeploy:** yes (any position under 100% collateral at the bound low)
- **fix:** Restate P2 / the natspec as 'repaid + bad', or have liquidationNeed return min(debt, collateral*price/1e18) in the can't-cover branch so the standing-bid gate measures what the sleeve pays.
- **foundBy:** ["liq-record-core-math (LRC-M-2)"]
- **verify:** {"ran": true, "result": "verified: [FAIL: liquidationNeed is not what the liquidation repays: 13000000000000000000000 != 14013424657534246575343] logs liquidationNeed 14013424657534246575343, repaid †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: liquidationNeed is not what the liquidation repays: 13000000000000000000000 != 14013424657534246575343] test_P2_needVsRepaidUnderwater() (gas: 25819185); †

_Source not reproduced (size; see the note at the top of this report)._

### 24. F1 (info): The early return at PegHook.sol:171 rounds the end rate to whole pips, so a swap that ends within a sub-pip sliver past ±0.25% pays nothing for that sliver. A split ending there pays more than one wei per swap less than a single swap (P1's stated bound), but nobody gains measurably
- **Merge:** merge-06; verification: verified
- **property:** P1 (also P2 at the sub-pip level)
- **claim:** P1: 'pays what one swap over the same path pays, within one unit of rounding per swap'. The code does not keep this bound when a piece ends in the sliver where the FINE rate is positive but surchargeFor (rate/FINE, whole pips, :339-341) is 0.
- **files:** ["src/peg/PegHook.sol:171", "src/peg/PegHook.sol:339", "src/peg/PegHook.sol:340", "src/peg/PegHook.sol:353"]
- **sequence:** Pool at $1 with deep liquidity (fixture 2e19 + 2e21 over ±1000 ticks). Single: buy from $1 to +0.63%. Split: (1) buy to x, the highest price above +0.25% whose surchargeFor is 0 (the rate there is <1 pip but >0 in FINE units); `afterSwap` returns at :171 with toll 0 and moves lastSqrtPriceX96 to x. (2) buy from x to +0.63%: the walk starts at x, so the slice between +0.25% and x is never tolled.
- **expected:** split toll >= single toll - 2 wei (one per swap)
- **actual:** single 14644.529644023651555530 imdUSD, split 14644.529392467702467795 (gain 2.5156e14 wei = 0.00025 imdUSD, 1.7e-8 relative), both token orders. In the 1024-run fuzz, 204/225 of 1078 split comparisons exceeded one wei per swap, all below 1e-6 relative.
- **reachableAtDeploy:** true
- **fix:** At :171 test the FINE-unit rate (`_rate(stablePrice(end), stableIsToken0 == p.zeroForOne) == 0`) rather than the whole-pip `surchargeFor`. Otherwise restate P1/README:757-761 as 'within a sub-pip sliver per swap'. Econ impact: the most a swap can save is that sliver (about 5e-7 of price) times a rate under 1e-6, about $0.003 even at 100M of depth per 1%. That is far below the gas of the extra swap, so it gives no incentive to split.
- **items:** ["peg-toll-econ"]
- **verify:** {"ran": true, "result": "verified: FAIL in both token orders, 'P1: a split pays less than one swap by more than a wei per swap: 251555944777665 > 2' and '251555949087735 > 2' (identical to the item's numbers)", "forge": †
- **note:** Disagreement: peg-toll-math reported P1 and C5 as holding †
- **test.ran:** forge test --use solar --match-path test/scratch/Edge.t.sol †
- **test.result:** [FAIL: P1: a split pays less than one swap by more than a wei per swap: 251555949087735 > 2] test_Edge_splitAtBandEdgeBeatsOneWeiPerSwap() (Edge1Test, gas: 2140267); same in Edge0Test: 251555944777665 > 2. †

_Source not reproduced (size; see the note at the top of this report)._

### 25. SO-3 (info): sync's saturation branch misclassifies small steps at large multipliers (step computed as max/1e18)
- **Merge:** merge-09; verification: verified
- **property:** P2
- **claim:** C3
- **files:** ["src/stocks/StockOracle.sol:276-278"]
- **sequence:** token multiplier 1e70 at deploy -> issuer moves it to 1e70 + 5e67 (+0.5%) -> sync: diff (5e67) > (2^256-1 - base)/1e18 (~1.16e59) so step := type(uint256).max/1e18 -> pendingRelease = true.
- **expected:** A 0.5% step (<= SMALL_STEP 1%) is released by sync itself (NatSpec MULTIPLIER section).
- **actual:** The market freezes and waits for the Safe's 48 h forced release. The overflow guard tests diff x WAD instead of the ratio, so any step s (wad) saturates once base > ~1.16e77 / s (base > ~1.2e61 for 1%, > ~2.3e60 for the 5% SMALL_STEP cap). Fail-closed (liveness only); multipliers are 1e18-scale today, so unreachable with current issuers. Below 1e58 the step is exact (testFuzz_C3_stepExact, 1024 runs). The NatSpec at :273-274 states 'one too large to compute saturates' but no README known issue names the misclassification.
- **reachableAtDeploy:** no with today's 1e18-scale multipliers; only if an issuer uses a multiplier above ~2.3e60
- **fix:** Compute the step with a full-precision mulDiv rounding up (OpenZeppelin Math.mulDiv(diff, WAD, base, Ceil)) and saturate only when the result itself exceeds uint256, or compare diff * WAD <= SMALL_STEP * base via mulDiv without computing the step.
- **foundBy:** ["stock-oracle-math (SOM-2)", "stock-oracle-order (SOO-3)", "stock-oracle-econ (noted under C3 as info, claim kept 'holds')"]
- **verify:** {"ran": true, "result": "verified: SOM-2 [FAIL: 0.5% step <= SMALL_STEP 1% should be released by sync] (gas 1111670); †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: 0.5% step <= SMALL_STEP 1% should be released by sync] test_C3_saturationFreezesSmallStepAtLargeBase() (gas: 1111670)

_Source not reproduced (size; see the note at the top of this report)._
- **otherTests:** 1 other source(s) given in the merge are not reproduced here for size; their recorded results: {"SOO-3": null}

### 26. PSM-1 (info): BorrowFor NatSpec says the signed borrow keeps the position's rate; in the core a matured floor raise applied by any account makes the signed borrow move the owner's whole debt to the floor, and no signed field covers the rate
- **Merge:** merge-11; verification: verified
- **property:** P2
- **claim:** C3
- **files:** ["src/PositionNFT.sol:145-146", "src/PositionNFT.sol:149-163", "src/Ledger.sol:243-249", "README.md:135", "README.md:715-716"]
- **sequence:** 1) alice (position at 5%, floor 1%) signs BorrowFor(id, 100e18, to alice, maxUpfrontFee max, deadline +30d, epoch). 2) governor proposes SET_RISK rateFloor 20%; 48h pass. 3) a stranger applies the matured proposal (applyPending). 4) the stranger submits alice's BorrowFor in the same or a later block.
- **expected:** Per PositionNFT.sol:146 ('the borrow keeps the position's rate (it passes rate 0)') alice's rate stays 5%; the signature binds amount, to, fee bound, deadline, nonce and epoch only.
- **actual:** Ledger._adjust (src/Ledger.sol:246-248, GLP-7) sets p.rate = rateFloor: alice's whole debt (5,000 + 100 + fee) now accrues at 20% instead of 5%, a change no signed field states. This is the documented core borrow rule (README:135 'Core: a borrow on a position under the rate floor moves it to the floor.'), so it is info: the NatSpec of the signed route states the opposite, and an off-chain signer reading it cannot bound the rate. The house NFT has the same NatSpec but its Ledger lifts the position at apply (README:715 'House lift is instant'), so the same test passes on the house (rate already 20% before the borrow). The premium (Ledger.sol:268-277) is also outside maxUpfrontFee, but only the owner or a SET_RATE operator can create it.
- **reachableAtDeploy:** true
- **fix:** Correct the NatSpec at src/PositionNFT.sol:145-146 (and the house copy) to say a borrow on a position under the rate floor in force moves it to the floor (core), or add a signed maxRate field to BorrowFor checked against p.rate after the borrow.
- **items:** ["position-sigs-math (finding PSM-1)", "position-sigs-econ (same rule read as C3b, not-checked, judged covered by README:135)", "position-sigs-order (C3 evidence names the GLP-7 lift as stated behaviour)"]
- **dedupNote:** One root cause (unsigned rate + GLP-7 lift, †
- **verify:** {"ran": true, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), release tarball foundry_v1.9.0_linux_amd64.tar.gz sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99, --use solar †
- **test.ran:** true
- **test.result:** forge test --use solar --match-path test/scratch/SigsCore.t.sol: [FAIL: BorrowFor kept the position's rate (NatSpec PositionNFT.sol:146): 200000000000000000 != 50000000000000000] test_info_borrowForMovesRateToRaisedFloor() (gas: 1140092). †

_Source not reproduced (size; see the note at the top of this report)._

### 27. FG-2 (info): P4's 'cap x time since the last poke' does not bound a harvest: highRate survives a fresh poke, so a harvest in the poke's block takes a past day's headroom
- **Merge:** merge-13; verification: verified
- **foundBy:** ["feed-guards-econ FGE-2"]
- **property:** P4
- **claim:** C6
- **files:** ["src/feeds/RateFeed.sol:85", "src/feeds/RateFeed.sol:87", "src/feeds/RateFeed.sol:101", "src/LedgerBase.sol:416", "audit/goal2/feed-guards.md (P4)"]
- **sequence:** Base wstETH leg (RateFeed over Chainlink latestAnswer, CAP 0.1%/day, yieldFee 10%). Position opened at R0; 1 day unpoked; one wrong-high answer; ANY account pokes (checkpoint and highRate ratchet to the 1-day ceiling); the answer corrects; next block the keeper pokes (checkpoint = real, 0 s since poke); a second wrong-high answer lands in that block; a stranger harvests.
- **expected:** P4 as stated: take <= collateral x (allowed - mark)/allowed with allowed = checkpoint grown by cap x time since the last poke (= real here): 0.0009999 shares.
- **actual:** rate() reads highRate 1.25125e18 (> checkpoint 1.250125e18), 0.00999 shares taken: 10x the stated bound. The excess over the real rate is still at most ONE unpoked day's headroom (highRate is never more than one day's cap above a rate that only rises), and positions already marked at the spike are not re-harvested (mark is a high-water mark), so the README:747-748 magnitude holds; the timing in P4 (and the RateFeed NatSpec 'maxGrowthPerSecond x the time since it') does not: a daily poke does not reset the headroom for ~(cap - real growth)/real growth = ~12 days at the measured 2.7% APR.
- **reachableAtDeploy:** true
- **reachNote:** Wrong-high Chainlink answers are in the threat model (feed †
- **fix:** Restate P4/NatSpec as max(cap x time since the last poke, highRate - live) or let a poke at a lower rate also lower highRate toward the checkpoint for oracle-sourced feeds.
- **verify:** {"ran": "forge test --use solar --match-path test/scratch/OrderHarvest.t.sol --match-test test_P4_ --gas-limit 1000000000000 -vv; †
- **test.ran:** forge test --use solar --match-path †
- **test.result:** [FAIL: P4: harvest took headroom beyond cap x time since the last poke: 9990009989946117 > 999900009999000] Logs: rate read 1251249999999992000; checkpointRate 1250125000000000000; highRate 1251249999999992000

_Source not reproduced (size; see the note at the top of this report)._

### 28. LRH-2 (info): C4, second half: after a matured rate-floor raise, a stranger's apply and lift make a position liquidatable on day 3 of what P1 calls RISK_GRACE (mechanism known, README:715-717; the consequence is not in P1's exception)
- **Merge:** merge-02; verification: unverified
- **property:** P1
- **claim:** C4
- **files:** ["src/house/LedgerSettlement.sol:57", "src/house/LedgerSettlement.sol:59", "README.md:715"]
- **sequence:** carol: 10 WETH, 14,230 imdUSD at 1% (ratio 1.4055, mat 1.4), prices unchanged throughout. The Safe proposes SET_RISK with rateFloor 1% -> 50% (MAX_RATE_FLOOR), no other field. 48 h later a stranger applies and, in the same block, calls ledger.lift(carol's id). Nobody else acts.
- **expected:** P1 as written on the sheet: a matured governed change applied by any account never makes an open house position liquidatable before RISK_GRACE (its only exception is the NHI leaf). Without the apply the position is healthy for the whole week (asserted in the test).
- **actual:** No debt and no health change in the applying block (C4's first half holds; README:715-717 as written). The position then accrues at 50%: unhealthy on day 3 after the apply and liquidated in full (14,302.96 imdUSD repaid, 7.8666 WETH seized). Bound: (rateFloor - rate) x elapsed, at most about 0.94% of debt inside 7 days; a position within that of its line has no week to repair. The rate floor is unversioned by design (README:702-703) and README:715-717 says 'faster interest from then on'; reported because C4 asks for this order and P1's wording does not except it. In the P1 campaign's 120 runs that also moved the floor, 2 positions were worse off inside the grace this way.
- **reachableAtDeploy:** false
- **fix:** State the exception in P1 / README (a floor raise plus anyone's lift can liquidate inside RISK_GRACE, up to (MAX_RATE_FLOOR - rate) x 7 days of debt), or let lift move a position only RISK_GRACE after the floor was applied, or bound the step of a rateFloor raise.
- **items:** ["liq-record-house-order (F2)"]
- **verify:** {"ran": false, "result": "unverified: NOT RE-RUN by this merge. `forge test --use solar` at 619ffff stopped before compiling, with 'Encountered invalid compiler version in <every file>: No compiler version exists that †
- **test.ran:** true
- **test.result:** forge test --use solar --match-path test/scratch/LrhFindings.t.sol -vv (file placed in the audit clone's test/scratch/; †

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** The merge marks this unverified. An independent reviewer reports that it reproduces at 619ffff (forge 1.8.3, solc 0.8.38 via_ir) with the stated message and numbers. I did not re-run it.

### 29. LRH-3 (info): C7: postLowerDepth writes any uint256 as the posted depth when no ceiling is posted and an ImdDepth measures (the one writer with no uint128 bound)
- **Merge:** merge-02; verification: unverified
- **property:** P5
- **claim:** C7
- **files:** ["src/house/Parameters.sol:257", "src/house/Parameters.sol:261", "src/house/Parameters.sol:262", "src/house/ParametersBase.sol:492"]
- **sequence:** depthCap == 0 (genesis, or SET_DEPTH(0), which the sheet's :341-346 allows where an ImdDepth measures) and an ImdDepth set. The governor calls postLowerDepth(type(uint256).max): the no-op guard at :261 is false, :262 writes it.
- **expected:** C7 / GPA-1 as the sheet states it: every route that writes depth is bounded (uint128), so depthRule cannot overflow.
- **actual:** depthCap = 2^256 - 1. No overflow follows from it: depthIMD() is min(measured, posted) (ParametersBase.sol:492), so depthK x depth is then bounded by ImdDepth.depth() alone, as it already is with depthCap == 0; the test calls depthRule() and depthLine() after the write and they do not revert. A wording / completeness mismatch, not a loss. Not run: whether ImdDepth.depth() itself can exceed 2^256 / 1e18.
- **reachableAtDeploy:** false
- **fix:** Add `if (depth > type(uint128).max) revert OutOfBounds();` to postLowerDepth.
- **items:** ["liq-record-house-order (F3)"]
- **verify:** {"ran": false, "result": "unverified: NOT RE-RUN by this merge. `forge test --use solar` at 619ffff stopped before compiling, with 'Encountered invalid compiler version in <every file>: No compiler version exists that †
- **test.ran:** true
- **test.result:** forge test --use solar --match-path test/scratch/LrhFindings.t.sol -vv (file placed in the audit clone's test/scratch/; †

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** The merge marks this unverified. An independent reviewer reports that it reproduces at 619ffff (forge 1.8.3, solc 0.8.38 via_ir) with the stated message and numbers. I did not re-run it.

### 30. LRH-4 (info): Liquidator.sol:298 is releaseEdgeMark, not tick, and reads the stored quote with no try: a type whose quote read reverts keeps its edge marks counted for good
- **Merge:** merge-02; verification: unverified
- **property:** C8 (a listed reader that does not match the code)
- **claim:** C8
- **files:** ["src/house/Liquidator.sol:295", "src/house/Liquidator.sol:298", "src/house/Liquidator.sol:269", "src/house/LedgerBase.sol:544"]
- **sequence:** An edge-type position is marked (bark): its debt is added to edgeInAuction, which every edge type's capacity is net of (LedgerBase.sol:544). The type's feed read then reverts outright (mocked: latestValue reverts). tick(ilk) records the outage through its try (:269). 7 days + 1 s later anyone calls releaseEdgeMark(id), the function documented for 'one dead feed'.
- **expected:** The mark's debt stops counting against the edge capacity once the type has been unpriced past EDGE_MARK_MAX_UNPRICED (it does for a feed that reads stale: the control half of the test passes).
- **actual:** releaseEdgeMark reverts with the feed's own revert at :298 (`_tick(ilk, pricer.quote(ilk).priced)`, no try, unlike tick :269 and Ledger._quote); bite and clear refuse too, so 28,026.85 imdUSD stays in edgeInAuction. No money moves; edge borrowing room stays reduced. I found no day-1 feed whose read reverts outright (ChainlinkFeed, RateFeed and ProductFeed fail closed by returning 0), so this is not reachable at deploy; the sheet lists :298 as '`tick`, `priced` only'.
- **reachableAtDeploy:** false
- **fix:** Read the quote in releaseEdgeMark through the same try as tick (call tick(ilk)).
- **items:** ["liq-record-house-order (F4)"]
- **verify:** {"ran": false, "result": "unverified: NOT RE-RUN by this merge. `forge test --use solar` at 619ffff stopped before compiling, with 'Encountered invalid compiler version in <every file>: No compiler version exists that †
- **test.ran:** true
- **test.result:** forge test --use solar --match-path test/scratch/LrhFindings.t.sol -vv (file placed in the audit clone's test/scratch/; †

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** The merge marks this unverified. An independent reviewer reports that it reproduces at 619ffff (forge 1.8.3, solc 0.8.38 via_ir) with the stated message and numbers. I did not re-run it.

### 31. LRH-5 (info): Sheet statements that do not match the code (file:line)
- **Merge:** merge-02; verification: unverified
- **property:** WRITERS AND READERS
- **claim:** C8
- **files:** ["src/house/Liquidator.sol:298", "src/house/Pricer.sol:118", "src/house/Parameters.sol:141", "src/house/Parameters.sol:151", "src/house/ParametersRules.sol:385", "src/house/Parameters.sol:262", "src/house/ParametersRules.sol:342", "README.md:719"]
- **sequence:** Read each cited line at the commit.
- **expected:** The sheet's lists are complete and its labels match.
- **actual:** (1) Liquidator.sol:298 is in releaseEdgeMark (:295), not tick (:267), and is not `priced` only behind a try (F4). (2) The only reader of maxLull, Pricer.sol:118, is not listed (writers only). (3) edgePremium has a third writer, setGenesisBackstops (Parameters.sol:141, wirer, before seal). (4) _mintInterest also reads edgeIlk; its writers (Parameters.sol:151 at genesis, ParametersRules.sol:385) are not listed (F1). (5) depthCap's writer postLowerDepth (Parameters.sol:262) is named in C7 but is not bounded (F3). (6) ParametersRules.sol:342's comment says the posted ceiling takes 'any value' while :72 bounds it to uint128. (7) README:719-720 says a running grace ends at the end stored at the mark; Liquidator.sol:154 takes the min with the NHI schedule (P2 states it correctly). All other cited lines carry what the sheet says (a few ranges end one or two lines short: Liquidator.sol:236-249 settle ends :248, LedgerSettlement.sol:57-66 lift ends :67, Ledger.sol:557-567 ends :568).
- **reachableAtDeploy:** false
- **fix:** Correct the sheet's lists and the two comments.
- **items:** ["liq-record-house-order (F5)"]
- **verify:** {"ran": false, "result": "no test (sheet-mismatch list). Partly backed by LRH-1, LRH-3 and LRH-4. †
- **test.ran:** false
- **test.result:** No forced test: the brief asks for file:line on a statement that does not match the code. Items (1), (4), (5) have the failing tests of F4, F1, F3.

### 32. M05-4 (info): Sheet WRITERS AND READERS does not match the code: Ledger._report writes ilkState.badDebt; coll[t] writers misnamed
- **Merge:** merge-05; verification: unverified
- **foundBy:** ["HFLO-2", "HEFL-E4"]
- **property:** sheet 'WRITERS AND READERS' (audit/goal2/house-first-loss.md:18-19)
- **claim:** sheet statement
- **files:** ["src/house/Ledger.sol:430", "src/house/backstop/Backstop.sol:534", "src/house/backstop/Backstop.sol:606", "src/house/backstop/Backstop.sol:689", "src/house/backstop/Backstop.sol:745"]
- **sequence:** Sheet line 18 lists badDebt writers LedgerSettlement.sol:146, :224 and Ledger.sol:383; Ledger.sol:430 's.badDebt = 0;' (_report, end of every reportLoss) is missing (both items). Sheet line 19 says coll[t] is moved by 'closeBid, conversions, claim, the in-kind loop' (econ only): the merge's grep of Backstop.sol finds coll writes only at :534 (withdraw, 'coll[tokens[i]] -= collOut[i]'), :606 (closeBid), :689 (in-kind loop), :745 (sell, 'coll[token] -= amount'); conversions and claim do not write it.
- **expected:** The sheet names every writer.
- **actual:** One badDebt writer and two coll writers missing; two named that do not write. No property fails because of it (both items).
- **reachableAtDeploy:** n/a
- **fix:** Correct the sheet.
- **lineCorrection:** HEFL-E4 cited Backstop.sol:511 and :726 for the withdraw †
- **verify:** {"ran": false, "forge": "n/a", "result": "No test exists. Merge checked by grep at 619ffff: Ledger.sol:430 's.badDebt = 0;'; Backstop.sol coll writes at :534, :606, :689, :745 only."}
- **test.ran:** false
- **test.result:** sheet-vs-code mismatch; no test (none required for a sheet mismatch)

### 33. SM-O1 (info): Sweeping the peg toll in front of one's own exit buys a cheaper exit (bounded by t x (feeMax - feeMin))
- **Merge:** merge-07; verification: unverified
- original id: SMO-1; found by: stable-module-order: SMO-1
- property: none of P1-P4 fails; C5 (and the header's 'depositing first buys nothing' does not cover a toll, which the sweeper never pays)
- claim: C5
- files: src/peg/PegHook.sol:299, src/peg/StableModule.sol:243, src/peg/StableModule.sol:514, src/peg/StableModule.sol:37
- reachableAtDeploy: true
- deduplication / disagreement: Same behaviour the math †
- sequence: 1) the USDC leg's liquid reserve L is below target (20k < 25k). 2) An exiter (any account) calls PegHook.sweep (anyone, no cost but gas) so the pending toll t lands in the module's idle balance (no mint). 3) In the same block the exiter redeems x imdUSD: the exit is priced from L+t instead of L, on the cheaper part of f(l).
- expected: The toll is the leg's owned value; whoever triggers its arrival gets no better exit than without it (C5).
- actual: exit of 10,000 imdUSD: 9,974.088046 USDC without the sweep, 9,975.678753 USDC after sweeping 1,000 USDC of toll in front: +1.590707 USDC to the exiter, taken from the leg's fee income. Fuzz (512 runs) shows the gain is always <= t x (feeMax - feeMin) + 1 unit (0.4% of the swept toll at the launch curve) and never negative; R >= minted is unaffected.
- fix: None needed for P1-P4 (bounded, paid from owned value, not backing). Optionally state it beside the toll's known issues: the exit curve is path-independent for an actor's own deposits, not for third-party value (toll, donations) swept in front.
- verify: ran=false; NOT RE-RUN: git clone †
- item's recorded run (ran=true): forge test --use solar †

Test source (full, as the item gave it):

[source below]

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** The source here is two bare test functions as the item gave them, with no contract or setUp, so it does not build as pasted.

### 34. SM-E1 (info): The sheet's writer list is not complete (C6) and two of its statements do not match the code
- **Merge:** merge-07; verification: unverified
- original id: SM-ECON-1; †
- property: C6; WRITERS AND READERS
- claim: C6
- files: src/peg/StableModule.sol:329, src/peg/StableModule.sol:860, src/peg/StableModule.sol:846, src/peg/StableModule.sol:448, src/peg/StableModule.sol:991, src/peg/StableModule.sol:994, src/peg/StableModule.sol:288, src/peg/StableModule.sol:212, src/peg/PegHook.sol:309, audit/goal2/stable-module.md:17, audit/goal2/stable-module.md:18, audit/goal2/stable-module.md:19
- reachableAtDeploy: true
- deduplication / disagreement: One root cause: the sheet's †
- sequence: Read of the file against the sheet. (1) `minted` has two writers the sheet does not list: :329 `l.minted += uint128(hub.restore(own))` (poke, any account: value the leg owns becomes outstanding, up to the cap room and what the row owes) and :860 `l.minted -= uint128(moved)` (`_report`, reached by anyone's poke on a shortfall :314, by reportLoss :419 and abandonVault :437). The sheet names only mint (:221) and the burns (:285, :846); :846 is `_settle`'s burn of held imdUSD and writes no leg's `minted`. (2) Idle and the vault balance have routes the sheet does not list: `recover` :448 (any account: an abandoned adapter's vault balance to idle), the SET_YIELD apply :991 (the old vault's whole balance to idle), the frozen exit :288 (vault straight to the exiter, never through idle), and from outside the file any transfer to the module (PegHook.sol:309 `poolManager.take(currency, sink, amount)`, a donation) or vault shares sent to the adapter. (3) The sheet cites the SET_YIELD `booked` write at :993; :993 is a closing brace, the write is :994. (4) The sheet lists `_spendDaily` (:762) under 'Exits: ... caps'; its only caller is `mint` (:212). `redeem` reads no daily cap.
- expected: Sheet C6: every write of `booked`, `minted`, `idle` and the vault balance is listed.
- actual: Two `minted` writers, three idle/vault routes inside the file and the outside transfers are missing; one line number is off by one; one mint cap is listed as an exit cap. The `booked` list itself is complete (:356, :435, :779, :821, :994).
- fix: Add :329, :860, :448, :991, :288 and the outside transfers to the sheet; cite :994; move `_spendDaily` to the mint line.
- verify: ran=false; NOT RE-RUN: git clone †
- item's recorded run (ran=false): Statement-against-code †

Test source (full, as the item gave it):

[source below]

_Source not reproduced (size; see the note at the top of this report)._

### 35. SM-E2 (info): SRBG-1: one poke after the reopen delay does not reopen the band; the closure runs from the first poke, not from the apply (worse than README:768-769 states)
- **Merge:** merge-07; verification: unverified
- original id: SM-ECON-2; †
- property: P3
- claim: C4
- files: src/peg/StableModule.sol:303-309, src/peg/StableModule.sol:1003, README.md:768-769
- reachableAtDeploy: true
- deduplication / disagreement: Econ only. †
- sequence: The Safe proposes SET_BAND|1 to a new feed (25 h, 100 bps, 6 h: the launch band values). 48 h later any account applies it: `bandClosed = true, goodSince = 0` (:1003). The new feed stays in band. 6 h after the apply somebody pokes: that poke only sets `goodSince` (:305): the delay is counted from that poke, not from the apply. The band opens at the next poke at least reopenDelay later: apply + 12 h in the test.
- expected: README:768-769: a SET_BAND to a new feed closes the band 'until a poke after the reopen delay on that feed'.
- actual: Closed for (time from the apply to the first poke) + reopenDelay, and it takes two pokes. A keeper built to the README line (one poke after 6 h) leaves the leg's 1:1 mint shut twice as long; whoever applies the matured change (any account, up to 14 days after maturity) starts a closure whose clock nobody has started. Liveness of the mint side only: no imdUSD is mis-minted, exits are untouched. On 4663 and Base the module has one leg.
- fix: Either restate the README line (two pokes at least reopenDelay apart; poke in the apply's block), or let the class-4 apply start the clock itself when the new feed reads good at the apply (`goodSince = block.timestamp`), so the first poke after the delay reopens.
- verify: ran=false; NOT RE-RUN: git clone †
- item's recorded run (ran=true): [FAIL: a poke after the †

Test source (full, as the item gave it):

[source below]

_Source not reproduced (size; see the note at the top of this report)._

> **Write-up note:** The source imports `./StableEcon.t.sol`. That file is the item's scratch rig: it is not in the repository and merge-07 does not give it, so the test cannot be built from this report. merge-07 could not re-run anything (clone failed).

### 36. SM-E3 (info): SDC-1 (C1): a deposit that passes the check cannot be released one block later at a lending-type vault; minting on the leg then closes with no rebalance reverting
- **Merge:** merge-07; verification: unverified
- original id: SM-ECON-3; †
- property: P1
- claim: C1
- files: src/peg/StableModule.sol:362, src/peg/StableModule.sol:714-715, src/peg/StableModule.sol:707, README.md:770-771
- reachableAtDeploy: false
- deduplication / disagreement: Econ only. †
- sequence: SET_YIELD lists an ERC-4626 vault whose maxWithdraw is its cash (90% lent out). Any account applies it and calls rebalance in one block: 30,000 of 40,000 goes in and passes :362 (the deposit is the vault's own cash). Next block a borrower takes the vault's cash: `liquid()` = 0.
- expected: Sheet C1 asks for 'a vault that passes it and still cannot release the deposit in the next block'. README:770-771 states only that a drain in front 'can make one `rebalance` revert, not the leg'.
- actual: The check is point-in-time: the 30,000 cannot be released a block later. While the borrower holds the cash (his cost is the vault's borrow rate): mintOpen is false and mint reverts Impaired (`_sound`, :714-715), maxRedeem falls to 10,042 imdUSD (idle only, 0.42% average fee against 0.1% at the target), a 12,000 exit reverts. Nothing is halted, `booked` does not move, and minting reopens when cash returns (test_F3_consequence). P1 as worded ('release it now') holds. Not reachable at deploy: the only day-1 vault is sUSDS (README:938); that sUSDS's maxWithdraw cannot be taken by a third party is from reading, [fork] NOT RUN.
- fix: No on-chain cure (a later drain cannot be seen at deposit time). Add to the SET_YIELD listing rule: no vault whose withdrawals depend on third-party cash; and say in README:770-771 that a full drain behind a deposit closes the leg's minting while it lasts.
- verify: ran=false; NOT RE-RUN: git clone †
- item's recorded run (ran=true): [FAIL: passed SDC-1 one †

Test source (full, as the item gave it):

[source below]

_Source not reproduced (size; see the note at the top of this report)._

### 37. SM-E4 (info): A same-block mint and exit uses up a leg's daily bucket: about 53 USDS closes the launch USDS leg's minting, and nothing states it for the module
- **Merge:** merge-07; verification: unverified
- original id: SM-ECON-4; †
- property: the daily bucket (:760-766); not a sheet property
- claim: C6 (a reader the sheet lists under exits)
- files: src/peg/StableModule.sol:212, src/peg/StableModule.sol:762-766, src/peg/StableModule.sol:229-293, README.md:1351, script/DeployConfig.sol:233
- reachableAtDeploy: true
- deduplication / disagreement: Econ only. †
- sequence: Launch USDS leg values (cap 50,000, daily 12,500, fees 0.1% / 0.1-0.5%), empty leg. A stranger mints with 12,503 USDS and redeems all the imdUSD in the same block. The bucket is spent on the mint and an exit gives nothing back. One hour later (520.8 refilled) another account's mint of 1,000 USDS reverts OverDaily.
- expected: No stated bound is broken (`_spendDaily` caps mints per window by design). README states this cost-of-closing only for fixed loans (:1351: 'a stranger can use up the daily bucket and the surge limit for the fee'); for the stable module no line does.
- actual: Measured cost 52.871366259213541609 USDS on an empty leg (0.42% of the daily cap; about 0.2%, 25 USDS, once the reserve is above the target: from the fee curve, not measured), paid to the leg as fees. Repeating it as the bucket refills keeps the leg's mint shut for that much a day. The stranger gains nothing from the module itself; exits and the cap are untouched. Size is a PLACEHOLDER: the cost scales with dailyCap.
- fix: State it in README's stable module known issues (as :1351 does for fixed loans) and alert on a full bucket; if the ceiling must stay open, let an exit by the minter in the same block return its bucket share.
- verify: ran=false; NOT RE-RUN: git clone †
- item's recorded run (ran=true): [FAIL: OverDaily()] †

Test source (full, as the item gave it):

[source below]

Note: SM-E3 and SM-E4 tests are in the same file as SM-E2 †

_Source not reproduced (size; see the note at the top of this report)._

### 38. SO-4 (info): Sheet file:line does not match the code: NotYet is at StockOracle.sol:238, not :240; price spans :226-241, not :226-243
- **Merge:** merge-09; verification: unverified
- **property:** C2
- **claim:** C2 (':240'), WHAT CHANGED ('price (:226-243; NotYet at :240)')
- **files:** ["src/stocks/StockOracle.sol:238", "src/stocks/StockOracle.sol:240", "audit/goal2/stock-oracle.md"]
- **sequence:** Static read at 619ffff: line 238 is the NotYet revert, line 240 is 'return (a0 < a1 ? a0 : a1) * SCALE;'.
- **expected:** sheet cites :238
- **actual:** price() spans :226-241; the NotYet / SESSION_WAIT check is :238 (:240 is the `return min(a0,a1) x SCALE`); forceRelease ends :316; the SET_OFFSETS apply is :297-301 (:296 is the SET_DAYS apply loop). Content of the rules matches; only the locations are off.
- **reachableAtDeploy:** false
- **fix:** Correct the sheet's line numbers.
- **foundBy:** ["stock-oracle-math (SOM-3)", "stock-oracle-order (SOO-4)", "stock-oracle-econ (SOE-2)"]
- **verify:** {"ran": false, "result": "no test (file:line mismatch); not re-run", "forge": "1.9.0 (6056c5845d34205a83cf7108042adb137325c9df, release tarball sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99) †
- **test.ran:** false
- **test.result:** sed -n 238p shows the NotYet line; sed -n 240p shows the return

_Source not reproduced (size; see the note at the top of this report)._

### 39. SFJ-3 (info): Sheet WRITERS AND READERS / line ranges do not match the code
- **Merge:** merge-10; verification: unverified
- **foundBy:** ["seat-feed-join-math (SFJ-M3)", "seat-feed-join-econ (SFJ-ECON-2)"]
- **property:** sheet WRITERS AND READERS
- **claim:** sheet statements
- **files:** ["src/house/feeds/SeatFeed.sol:125", "src/house/feeds/SeatFeed.sol:143-151", "src/house/feeds/SeatFeed.sol:204-227", "src/house/feeds/SeatFeed.sol:321-323", "src/house/seats/SeatJoin.sol:645", "src/house/seats/SeatJoin.sol:727-736"]
- **actual:** math: cap is also written by the constructor (SeatFeed.sol:125, anchoring the live attestation, figureCeil from it); SeatJoin.reopen reads _feed().median().latestValue() at SeatJoin.sol:645 (missed reader); _record spans :204-227, acceptedMedian :143-151 (153-155 is acceptedFigure's NatSpec), _cappedFigure :175-179, collect :727-736. The constructor write and the reopen read were checked: the constructor stores base=raw=m so the recorded accepted value is m (P1 base case, covered by the fuzz start state); reopen reads only the time. || econ: converged() is `return FeedTraits.converged(median) && FeedTraits.converged(ethUsd);` (:322) and never reads cap. _record runs to :227 (the cap write is at :223-225). acceptedMedian ends at :151 (:153-155 are acceptedFigure's NatSpec). The sheet also leaves out readers of cap: medianUsd (:188-191, used for the auction start at SeatJoin.sol:420 and the ring in poke :294), liquidity/factor via acceptedFigure (:243-245, :284-286), which reach SeatSpotLeg.latestValue (:343), and the constructor writes cap (:125), not only _record.
- **fix:** Correct the sheet.
- **reachableAtDeploy:** n/a
- **verify:** {"ran": false, "forge": "forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), --use solar 0.3.0-dev+commit.a2b44354 (from the v1.9.0 linux_amd64 release tarball; †
- **test.ran:** false
- **test.result:** no test (code-reading mismatch)

### 40. PSO-1 (info): Sheet WRITERS AND READERS omits RateManager (core and house) as a reader of epochOf; borrowFor's cited range stops before its Ledger call
- **Merge:** merge-11; verification: unverified
- **property:** sheet accuracy (P1 readers)
- **claim:** Sheet: '`epochOf[id]` ... read by `idRights`, `rightsOf`, `_setRights`, and the three signed actions.' The code also reads it in RateManager.join/setLimits/_rate, which bind membership to the epoch at join; and borrowFor is cited as :149-160 while its body (owner read, hash, execute) runs to :163, the execute call at :162.
- **files:** ["src/managers/RateManager.sol:143", "src/managers/RateManager.sol:150", "src/managers/RateManager.sol:194", "src/house/managers/RateManager.sol:143", "src/house/managers/RateManager.sol:150", "src/house/managers/RateManager.sol:194", "src/PositionNFT.sol:149-163", "src/house/PositionNFT.sol:149-163"]
- **sequence:** Read only: grep -rn epochOf src/ lists RateManager.sol:30,143,150,194 (core and house, identical files) beside PositionNFT.
- **expected:** Readers list names every reader of epochOf in src/.
- **actual:** RateManager (core and house) reads epochOf at :143/:150/:194 and is not listed. Checked by reading: membership stores uint128(epochOf) at join and _rate skips (reason 1) when ownerOf or epochOf changed, so RateManager is consistent with P1 (a transfer away and back skips the member). That path was not fuzzed.
- **reachableAtDeploy:** true
- **fix:** Add RateManager (src/managers and src/house/managers :143,:150,:194) to the sheet's readers; cite borrowFor as :149-163.
- **items:** ["position-sigs-order (finding PSO-1)", "position-sigs-econ (claim X1, not-checked: same omitted reader)", "position-sigs-math (notRun note: \"Missed reader: src/managers/RateManager.sol:143,150,194\")"]
- **verify:** {"ran": true, "forge": "n/a (no Foundry test exists for this finding; checked by grep)", "result": "Unverified as a test: none exists (item test.ran false). The merge re-checked by reading at 619ffff. †
- **test.ran:** false
- **test.result:** n/a

_Source not reproduced (size; see the note at the top of this report)._

### 41. M14-2 (info): A governed number on the house liquidation path is missing from the sheet's list and from README: MinterHub reserveShareBps (class 4), read at once by liquidatePosition
- **Merge:** merge-14; verification: unverified
- **property:** P2
- **claim:** C1
- **files:** ["src/hub/MinterHub.sol:548-550", "src/hub/MinterHub.sol:350-353", "src/hub/MinterHub.sol:44", "src/house/LedgerSettlement.sol:159", "src/house/LedgerBase.sol:340-363", "audit/goal2/x-gov-apply-readers.md (WRITERS AND READERS)"]
- **sequence:** 1) The Safe proposes the hub's per-spoke reserve-share change (class 4, at most MAX_RESERVE_SHARE = 5000 bps). 2) After the timelock, any account applies it (MinterHub._apply, :548-550 writes s.reserveShareBps). 3) In the same or a later block, a house liquidation runs house/LedgerSettlement.sol:159 _collect(ilk, payer, repaid), which reads hub.reserveShare(this) live (house/LedgerBase.sol:351) and splits all interest booked so far (bookedTreasury, from before the change too) between the hub reserve and the Treasury.
- **expected:** P2: every governed number a liquidation reads is either versioned with RISK_GRACE or listed in README as read at once, with its effect bounded as written. C1: the sheet's list names every governed number on a liquidation path.
- **actual:** reserveShareBps is not versioned and not in the sheet's list. A grep of README.md for reserveShare, 'reserve share' and RESERVE_RULE at this commit finds nothing. The share is also applied retroactively to interest booked before the change, the way SET_SAVINGS_SHARE was before it was made to accrue first (src/ParametersRules.sol:192-194). The borrower's seizure, repay, penalty and health do not change. Only the reserve/Treasury split of the payment moves, between two protocol sinks.
- **reachableAtDeploy:** true
- **fix:** List reserveShareBps (hub class 4), the house ADD_SLEEVE_ILK edgeIlk flip (src/house/ParametersRules.sol:383-387, read at src/house/Liquidator.sol:125,174) and RETIRE_SLEEVE_TOKEN (Backstop nav -> bidRoom) as read at once in the sheet and README:696-720. Optionally settle (pay out) booked interest at the old share before applying a class-4 change.
- **originalId:** x-gov-apply-readers XGAR-1
- **items:** ["x-gov-apply-readers"]
- **verify:** {"ran": "no test to run: the item supplied none (test.ran=false, source empty). Code read at 619ffff instead.", "result": "unverified (no failing Foundry test exists, as the brief requires for a finding). †
- **test.ran:** false
- **test.result:** No forced test. The brief: a property, claim or file:line that does not match the code is itself a finding, reported refuted with file:line. The evidence is the code at the lines above, read at the commit.

### 42. XRR-2 (info): Sheet WRITERS line: an operator holding SET_RATE does not reach the p.version write
- **Merge:** merge-16; verification: unverified
- **foundBy:** ["x-rights-record"]
- **property:** sheet WRITERS AND READERS
- **claim:** sheet statement vs code
- **files:** ["src/LedgerSettlement.sol:235-250", "src/LedgerSettlement.sol:237", "src/house/LedgerSettlement.sol:258", "src/house/LedgerSettlement.sol:272", "src/Ledger.sol:255-262"]
- **sequence:** Operator with SET_RATE calls setRate: the only branch writing p.version (charged change) reverts NotOwner for non-owners; SET_RATE matters to version only with BORROW on a reopen.
- **expected:** Sheet: SET_RATE operator reaches p.version.
- **actual:** It cannot (SET_RATE alone). Documentation mismatch only; no money effect.
- **reachableAtDeploy:** n/a (documentation)
- **fix:** Sheet: 'an operator with RIGHT_BORROW / RIGHT_WITHDRAW (SET_RATE only with BORROW, on a reopen)'.
- **verify:** {"ran": false, "result": "unverified: documentation finding, supporting tests not re-run", "forge": "1.8.3 (not used)"}
- **test.ran:** true
- **test.result:** [PASS] test_C2_setRateOperatorOrderings() (gas: 3911693); [PASS] invariant_P1_P2() (runs: 256, calls: 10240, reverts: 0)

_Source not reproduced (size; see the note at the top of this report)._

### 43. C3-claim-mismatch (info): Sheet claim C3 misdescribes closeBid's pricing: closeBid never reads lastHigh
- **Merge:** merge-16; verification: unverified
- **foundBy:** ["x-liq-sleeve-loss"]
- **property:** P1/P2 (cross: liquidation x sleeve x house first loss)
- **claim:** C3
- **files:** ["src/house/backstop/Backstop.sol:600-603", "src/backstop/Backstop.sol:490-494"]
- **sequence:** n/a - static mismatch
- **expected:** C3: a closeBid priced on a stale lastHigh lets a depositor exit at a dust-zeroed value.
- **actual:** closeBid prices from a fresh oracle.priceOf(token) and reverts BadPrice if stale or undershooting; lastHigh is written after the check (house :603) and read only by nav()/coverBadDebt's dust threshold (CBS-2 residual, already README known issue per item).
- **reachableAtDeploy:** true
- **fix:** Documentation: sheet should cite nav()/coverBadDebt readers of lastHigh.
- **verify:** {"ran": false, "result": "unverified: no test exists; not re-run", "forge": "1.8.3 (not used)"}
- **test.ran:** false
- **test.result:** NOT RUN

_Source not reproduced (size; see the note at the top of this report)._

## 3. Refuted claims and sheet statements that did not match the code

"refuted" is the merges' word, and it has two meanings. (a) **defect shown**: the sheet's challenge succeeded and a finding carries it (the column names the finding). (b) **no finding**: no finding links to the claim. Here the merge refuted the sheet's statement, for example a "show a …" challenge that could not be met, as in all six of merge-13's refuted claims, or a premise that holds while its consequence does not. For (b) the evidence decides what was refuted. Rows in group (b) do not count as defects.

| merge | id | meaning | by item | evidence |
|---|---|---|---|---|
| 01 | C9 | (a) defect shown → LRC-1, LRC-1 | math: refuted / order: refuted / econ: refuted | math: LRC-M-1: before the seal an open position's bound buffer is † |
| 02 | C4 | (a) defect shown → LRH-2 |  | math: holds: testFuzz_C4_liftKeepsHealthAndDebt, 256 runs, fork-free: † |
| 02 | C7 | (a) defect shown → LRH-3 |  | math: holds: DepthMath.testFuzz_depthNeverPanics, 300 runs x 10 ops over † |
| 02 | C8 | (a) defect shown → LRH-1, LRH-4, LRH-4, LRH-5 |  | math: refuted: List incomplete (info, no money impact): † |
| 05 | C2 | (a) defect shown → M05-1, M05-2, M05-3 |  | All three items: refuted in the denial direction (M05-1, M05-2, M05-3; † |
| 06 | C4 | (a) defect shown → F2 | math: holds / order: holds / econ: refuted | math: New test test_C4_gasPerInitializedTickCrossed (planting 40 vs 200 † |
| 07 | C1 | (b) no finding | math: holds / order: holds / econ: refuted | merge-07 JSON gives no evidence per claim; see the SM findings and their "claim" lines. no evidence text in the merge |
| 07 | C3 | (b) no finding | math: refuted / order: holds / econ: holds | merge-07 JSON gives no evidence per claim; see the SM findings and their "claim" lines. no evidence text in the merge |
| 07 | C5 | (b) no finding | math: holds / order: refuted / econ: holds | merge-07 JSON gives no evidence per claim; see the SM findings and their "claim" lines. no evidence text in the merge |
| 07 | C6 | (b) no finding | math: refuted / order: refuted / econ: refuted | merge-07 JSON gives no evidence per claim; see the SM findings and their "claim" lines. no evidence text in the merge |
| 08 | P3 | (a) defect shown → M08-F1 | bridge-acts-math: refuted | bridge-acts-math: refuted Third clause refuted by BAM-1 (SKIP starved by † |
| 08 | C1 | (a) defect shown → M08-F1 | bridge-acts-math: refuted / bridge-acts-order: refuted / bridge-acts-econ: refuted | bridge-acts-math: refuted BAM-1: EndpointV2.skip -> inboundNonce() loops † |
| 08 | S1 | (b) no finding | bridge-acts-order: refuted | Write-up note: the id S1 does not occur in audit/goal2/bridge-acts.md at 619ffff (grep count 0). It is a merge label, not a sheet claim. bridge-acts-order: refuted Sheet line references drift from the code † |
| 08 | P1 | (a) defect shown → M08-F2 |  | Write-up note: merge-08 lists P1 twice, once as not-checked (§5a) and once as refuted. Neither entry has merge-level evidence. no evidence text in the merge |
| 09 | C1 | (a) defect shown → SO-1 | item-stock-oracle-math: refuted / item-stock-oracle-order: refuted / item-stock-oracle-econ: refuted | stock-oracle-math: SOM-1: issuer change B then back to A with no sync † |
| 09 | C3 | (a) defect shown → SO-3 | item-stock-oracle-math: refuted / item-stock-oracle-order: refuted / item-stock-oracle-econ: holds | stock-oracle-math: SOM-2: for base > ~1.16e77/step the step saturates and † |
| 10 | C6 | (a) defect shown → SFJ-1, SFJ-1 |  | math: refuted: SFJ-M1: † |
| 11 | C3 | (a) defect shown → PSM-1 |  | DISAGREEMENT; refuted beats holds. math: REFUTED by PSM-1 (info). † |
| 12 | P1 | (a) defect shown → M1, M2, M3 | math: not stated / order: refuted (F1, F2) / econ: not stated (holds entries cover parts) | refuted: M1 (core/house lowerCap), M2 (Allocator † |
| 12 | C4 | (a) defect shown → M1, M2 | math: not-checked / order: refuted / econ: refuted | refuted (M1, M2). Econ also: FixedLoans.affirm reverts ConfigChanged after † |
| 12 | C6 | (a) defect shown → M3 | math: refuted (F1) / order: holds / econ: holds | refuted (refuted beats holds), from math M3. † |
| 13 | C1 | (b) no finding | math: not-checked / order: refuted / econ: holds | No deployed input answers converged() with revert data or a non-word. † |
| 13 | C2 | (b) no finding | math: not-checked / order: refuted / econ: holds | Core: repay, deposit and harvest succeed with a reverting / unpriced leg † |
| 13 | C3 | (b) no finding | math: refuted (stable module band not-checked) / order: refuted / econ: not-checked | Every named consumer guards 0: src/backstop/PricerOracle.sol:48 ('if † |
| 13 | C4 | (b) no finding | math: refuted / order: refuted / econ: holds | math: test_C4_negativeAnswerReadsUnpriced / test_C4_int256MaxIsStillAPrice † |
| 13 | C5 | (a) defect shown → FG-1 | math: not-checked / order: refuted / econ: holds | The premise is TRUE: windows ARE accepted out of order and the same window † |
| 13 | C6 | (a) defect shown → FG-3, FG-2 | math: not-checked / order: refuted / econ: holds | No harvest takes more than yieldFee of one unpoked day's headroom: order † |
| 14 | x-supply-feebase:X1 (file:line not matching code, src/house/Ledger.sol:50-53, src/house/LedgerBase.sol:79-82) | (b) no finding |  | The house Ledger repeats the core NatSpec: 'interest ... † |
| 14 | x-gov-apply-readers:C1 | (b) no finding |  | Every _apply in src/ was checked. † |
| 14 | x-feeds-consumers:C1 | (b) no finding |  | Failing test F1: a house quote over a core composite reverts with † |
| 15 | x-peg-module-floor/C2 | (a) defect shown → XPMF-1, XPMF-1 |  | XPMF-1: an exiter gains 11.50 USDC on a 15,000 exit by sweeping 4,823.84 † |
| 16 | x-liq-sleeve-loss/C3 | (a) defect shown → C3-claim-mismatch |  | See C3-claim-mismatch (house Backstop.sol:600-603; † |

## 4. Properties that hold

### 4a. Holds (property, test, runs, reach, orderings)

merge-07 (stable module) reports **no holds rows**.

| merge | property | test | runs | reach | orderings |
|---|---|---|---|---|---|
| 01 | math P2 (every number from the bound † | test/scratch/LiqMathInv.t.sol † | invariant_math 256 runs x 80 calls † | 148 + 1542 bounded liquidations landed † | (6) a stranger applies a matured SET_RISK / † |
| 01 | math P3 (minPaid / maxRepaid on the † | test/scratch/LiqMathInv.t.sol † | 256 x 80 calls + 256 orderings runs | 251 + 3615 tight-bound reverts with no † | (6) a stranger applies a matured SET_RISK / † |
| 01 | math P4 (no-harsher binds at once; † | test/scratch/LiqMathInv.t.sol † | 256 x 80 calls | 167 versions pushed (20 bound at once, † | (6) a stranger applies a matured SET_RISK / † |
| 01 | math P5 (Join balance == Σ collateral + † | test/scratch/LiqMathInv.t.sol † | 256 x 80 calls + orderings | 41122 checks across liquidations † | (6) a stranger applies a matured SET_RISK / † |
| 01 | math P1 (an apply by any account never † | test/scratch/LiqMathInv.t.sol † | 256 x 80 + 256 orderings | 167 + 514 stranger applies, 0 flips. † | (6) a stranger applies a matured SET_RISK / † |
| 01 | order P1 (same-block part: an apply by † | scratch invariant † | 300 runs, depth 80 | 300 invariant runs x 80 calls (24000 † | (8) propose->timelock->stranger † |
| 01 | order P2 (healthy/liquidationNeed equal † | vP2==0 in invariant_all | 300 runs, depth 80 | 303 landed liquidations, 257 partial † | (8) propose->timelock->stranger † |
| 01 | order P3 (payer receives >= minPaid, † | vP3==0 in invariant_all (random and † | 300 runs, depth 80 | 303 landed, 481 reverted † | (8) propose->timelock->stranger † |
| 01 | order P4 (no-harsher change binds at † | vP4==0 in invariant_all (event-driven † | 300 runs, depth 80 | 1840 pushes: 1521 harsh, 32 soft while † | (8) propose->timelock->stranger † |
| 01 | order P5 (Join balance >= sum collateral † | vP5==0, checked after every liquidation † | 300 runs, depth 80 | 303 liquidations plus 1800+ standalone † | (8) propose->timelock->stranger † |
| 01 | order P6 (repayFor, addFor, harvest never † | vP6==0 in invariant_all (median feed † | 300 runs, depth 80 | 1601 unpriced touches | (8) propose->timelock->stranger † |
| 01 | econ P1 |  † | 256 fuzz + 320 census, 18 steps + prelude † | 513 applies by a stranger; † | (8) apply by a stranger, then liquidate in † |
| 01 | econ P2 |  † | 256 fuzz + 320 census | 530 stranger touches; † | (8) apply by a stranger, then liquidate in † |
| 01 | econ P3 |  † | 256 fuzz + 320 census | 293 bounded executions (218 after a front † | (5) apply by a stranger, then liquidate in † |
| 01 | econ P4 |  † | 256 fuzz + 320 census + 256 | 42 versions bound at once, 455 waited; † | (8) apply by a stranger, then liquidate in † |
| 01 | econ P5 |  † | 256 fuzz + 320 census | 13,172 conservation checks over 293 † | (8) apply by a stranger, then liquidate in † |
| 01 | econ P6 |  † | 256 fuzz + 320 census | 808 touches: 96 with the stored quote † | (5) skew lowering queued behind a pending † |
| 02 | liq-record-house-math P1 (via C1, C4, † | MathHouse2 C1/C4 fuzz + existing † | 256 each | C4 reached lift on a raised floor in † | (1) strangerapply in front, apply then lift, † |
| 02 | liq-record-house-math P2 | GraceMath.testFuzz_grace | 300 runs x 12 steps (REPORT_AT=200 sample) | at 200 runs: barked=211 inherited=8 † | (1) bark then NHI fall then SET_MAX_LULL † |
| 02 | liq-record-house-math P3 (settle auth by † | none new: read Liquidator.sol:236-250 † | 1 deterministic | n/a | (1) not fuzzed: holds is by code reading † |
| 02 | liq-record-house-math P4 | EdgeMath.testFuzz_edge | 300 runs x 16 steps (REPORT_AT=100 sample) | at 100 runs: accrue=257 lowered=171 † | (6) skip then accrue |
| 02 | liq-record-house-math P5 | DepthMath.testFuzz_depthNeverPanics | 300 runs x 10 ops | at 200 runs: accepted=941 applied=743 † | (1) propose any value; apply after 48h; † |
| 02 | liq-record-house-order P1 (every † | LrhGrace.t.sol test_P1_campaign / † | 600 seeded (480 asserted, 120 with a † | 1,358 applies by a stranger (685 left a † | (7) apply before / between / after other † |
| 02 | liq-record-house-order P2 | LrhLull.t.sol test_P2_campaign / † | 600 seeded + 256 forge fuzz runs, all † | 953 marks (19 inheriting an earlier end, † | (7) bark, apply, bite in one block and in † |
| 02 | liq-record-house-order P3 (caller path; † | LrhBounds.t.sol test_P3_campaign / † | 600 seeded + 256 fuzz; † | 209 executed inside the bounds, 255 † | (7) cut / chip raise applied in front |
| 02 | liq-record-house-order P4 † | LrhEdge.t.sol test_P4_campaign / † | 400 seeded + 256 fuzz, all passed | 1,120 applies by a stranger (526 with † | (6) apply first in its block vs behind accrue † |
| 02 | liq-record-house-order P5 (no ImdDepth; † | LrhBounds.t.sol † | 256 fuzz runs x 8 steps, passed | not counted per writer (seeded evenly † | (5) genesis at uint128 max then SET_DEPTH_K † |
| 02 | liq-record-house-order P6 (repay, † | Inside the P1 campaign: every touch is † | 600 seeded x 2 worlds + 256 fuzz, passed | 1,002 touches with the type unpriced or † | (5) touch before and after an apply in one † |
| 02 | liq-record-house-econ P1 | test/scratch/NhiGrace.t.sol † | 256 runs x 60 calls per suite; O5 256 runs | maxLull 6h suite: riskApplies 94 (87 † | (6) SET_MAX_LULL lowering applied by a † |
| 02 | liq-record-house-econ P2 | NhiGrace invariant + testFuzz_O1..O4 | 256 x 60 calls per suite; † | maxLull 6h suite: barks 152, bites 62, † | (6) SET_MAX_LULL lowering applied by a † |
| 02 | liq-record-house-econ P3 | NhiGrace invariant (bite and liquidate † | 256 x 60 calls per suite | 6h suite: paidTooLow 20, repaidTooHigh † | (6) SET_MAX_LULL lowering applied by a † |
| 02 | liq-record-house-econ P4 † | test/scratch/EdgeEcon.t.sol † | 256 runs x 40 calls | stranger applies 150 (100 with pending † | (6) borrow then apply in the same block |
| 02 | liq-record-house-econ P5 | test/scratch/DepthEcon.t.sol † | 256 | every run sets genesis k, depth, † | (5) genesis max values then read |
| 03 | math P1 | test/scratch/TG.t.sol † | FOUNDRY_INVARIANT_RUNS=512 † | 512 runs x depth 60 (30720 calls): RUNS † | (1) random sequences of † |
| 03 | math P2 | same invariant: after any successful † | FOUNDRY_INVARIANT_RUNS=512 † | 512 runs x depth 60 (30720 calls): RUNS † | (1) random sequences of † |
| 03 | math P3 | same invariant: non-imdUSD and † | FOUNDRY_INVARIANT_RUNS=512 † | 512 runs x depth 60 (30720 calls): RUNS † | (1) random sequences of † |
| 03 | order P1 | test/scratch/CoreOrder.t.sol (REAL † | core: invariant 256 runs x 64 calls + 256 † | core: 72 imdUSD applies, 376 redemptions † | (8) O1 matured imdUSD payout applied by a † |
| 03 | order P2 | test/scratch/CoreOrder.t.sol (REAL † | 256 invariant runs x 64 + 256 sequences x † | 9 imdUSD payouts landed, 50 refused † | (8) O1 matured imdUSD payout applied by a † |
| 03 | order P3 | test/scratch/CoreOrder.t.sol (REAL † | same runs, PASS | core: WETH and owed-Join payouts proposed † | (8) O1 matured imdUSD payout applied by a † |
| 03 | order P4 | test/scratch/DustOrder.t.sol and † | core 256 x 48 and house 256 x 48, PASS | core: 6080 conversion steps, 193 with the † | (5) re-price then step then death |
| 03 | econ P1 | test/scratch/TGEcon.t.sol † | 256 | Summed over 256 runs x depth 64 (16,384 † | (8) same block: liquidation+own cover -> † |
| 03 | econ P2 | test/scratch/TGEcon.t.sol † | 256 | imdUSD payouts landed 39, NotesShort † | (8) same block: liquidation+own cover -> † |
| 03 | econ P3 | test/scratch/TGEcon.t.sol † | 256 | core: WETH payouts while bad booked 37, † | (8) same block: liquidation+own cover -> † |
| 03 | econ P4 | test/scratch/TGEconDust.t.sol † | 512 | 3618 conversion steps, 1210 re-prices, † | (6) re-price then deposit |
| 04 | item-fee-base-brake-math P1 | test/scratch/FBInv.t.sol † | 256 runs x depth 40 (10240 calls, 6057 † | same block 1745; bucket edge 1696; † | (1) mint then burn across txs in one block; † |
| 04 | item-fee-base-brake-math P2 | test/scratch/FBInv.t.sol † | 256 x 40 | zero supply at tx start after launch † | (1) launch then full burn then mint in the † |
| 04 | item-fee-base-brake-math P3 | test/scratch/FBSys.t.sol † | 256 each | braked 156, passed 100 (all lifted only † | (1) o0 borrow alone (86); † |
| 04 | item-fee-base-brake-math P4 | test/scratch/FBSys.t.sol † | 256 | fresh core borrow in an earlier tx of the † | (1) borrow-then-redeem same block; † |
| 04 | item-fee-base-brake-order P1 † | test/scratch/Ord.t.sol † | 3000 | zero-supply record reached; † | (7) mint then mint same block |
| 04 | item-fee-base-brake-order P2 only the † | own fuzz plus GoalDFeeBase † | 3000 | supply 0 after launch reached (a zero † | (5) mint then mint same block |
| 04 | item-fee-base-brake-order P3 brake before † | GoalDBrakeExotic testFuzz_F1 (600 † | 600 | braked state reached by those tests † | (5) borrow with fee that would cover the † |
| 04 | item-fee-base-brake-order P4 redemption † | GoalDRedeemPause test_BFB2, † | 1 | single directed tests only, no fuzz of † | (2) feeBase 0 |
| 04 | item-fee-base-brake-econ P1 |  † | 512 fuzz + 300 seeded, 20 txs each over † | fresh mint held below circulating 1548; † | (11) several mints/burns as separate txs in † |
| 04 | item-fee-base-brake-econ P2 |  † | 512 + 300 | launch window opened once per run (812); † | (6) several mints/burns as separate txs in † |
| 04 | item-fee-base-brake-econ P3 |  † | 300 fuzz + 260 seeded, 12 txs each | 496 borrows + 152 setRates braked, 37 † | (9) stranger accrue(ETH) one tx in front of a † |
| 04 | item-fee-base-brake-econ P4 |  † | 300 + 300 fuzz + 260 seeded | 204 redemptions behind fresh supply in † | (5) fresh hub mint then redeem same block † |
| 05 | math P4 (in-kind rounding/units; † | test/scratch/HeflP4.t.sol test_p4Seeds | 300 seeded runs x 10 steps; † | in-kind paid 54; capped by the whole † | (6) standing bid then bad debt then report |
| 05 | econ P1, P2 (grant direction), P3, P4 † | test/scratch/HEFLModel.t.sol † | 300 | merge re-run of test_reach_allRoutes (130 † | (6) loss booked and reported in the same † |
| 05 | econ C5, P1 on the real house rig | test/scratch/HEFLHouse.t.sol † | 300 | bad debt booked and report reverting † | (6) held token refused, report later |
| 05 | order P1 | testFuzz_P2_neverGrantsBeyondModel + † | 300 x 3 seeds; 256 x 2 seeds | withdraw attempted after every action † | (6) liquidation books loss then report waits, † |
| 05 | order P2 (grant direction) | testFuzz_P2_neverGrantsBeyondModel / † | 300 x 3 seeds (0x5eed2, 0x777, default) + † | extended windows used 26, waits ended by † | (6) wait then report next block |
| 05 | order P3 | testFuzz_P3_skipOnlyRetiredOrDust / † | 512 x 2 seeds + 256-seed reach run | paid in kind 189, waited 126, skip † | (6) retire while unpriced then price returns † |
| 06 | math P1 path additivity (a push split any † | test/unit/GoalEPegToll.t.sol: † | 256 + 256 + 256 (fuzz suites) + 2 † | every fuzz run asserts single>0 (the † | (6) one swap vs up to 100 even pieces in the † |
| 06 | math P2 toll = integral of the stated † | Analytic derivation (see claim C2) plus † | 256 + 256 per token order (2 orders) = † | nonzero toll asserted in every run; † | (6) stableIsToken0=true and =false (two whole † |
| 06 | math P3 a move toward $1, or any slice † | test/unit/PegHook.t.sol: † | 256 † | testFuzz_P11 asserts the toll is taken † | (6) toward $1 from below |
| 06 | math P4 afterSwap never reverts for a † | All of the above fuzz suites completed † | 256*5 fuzz suites + several deterministic † | every fuzz/deterministic run completed a † | (5) the first swap right after † |
| 06 | order P1 (order aspect): path additivity † | test/scratch/PegTollOrder.t.sol: † | 256 fuzz runs x 2 token-order contracts † | each of the 5 interleave branches † | (1) (1) single swap straight to the end; † |
| 06 | order P3/P4 (order aspect): a move toward † | test/scratch/PegTollOrder.t.sol: † | 256 fuzz runs x 2 token-order contracts † | the toward-peg leg's surchargeFor(end)==0 † | (1) (1) push away then straight back to peg † |
| 06 | order Permission: only the PoolManager † | existing † | each re-run once per token-order contract † | all three onlyPoolManager-guarded entry † | (1) (1) direct call from an EOA (reverts, † |
| 06 | econ P2 | test/scratch/EconToll.t.sol † | 1024 per token order (2048 total), 3-7 † | test_Econ_reach over 320 seeded sequences † | (7) several swaps in one block (each router † |
| 06 | econ P3 | same fuzz: assert toll*1e6 <= † | 1024 per token order | test_Econ_reach over 320 seeded sequences † | (7) several swaps in one block (each router † |
| 08 | bridge-acts-math P2 / C4 | test/scratch/ActsMath.t.sol (W5Bridge † | 256 fuzz runs x 22 steps; † | DROP on held 73 (live/expired 44, ended † | (7) hold then DROP proposed |
| 08 | bridge-acts-math P4 / C5 | test/scratch/ActsMath.t.sol (W5Bridge † | 256 x 16 steps (B); 256 (B2) | 209 resets proposed, 0 refused on a † | (6) tripBreaker after the proposal |
| 08 | bridge-acts-math C9 (P5 slice) | test/scratch/ActsMath.t.sol (W5Bridge † | 256 | 203 reopenings with traffic on both † | (6) SET_PATH lower then UNPAUSE, stranger † |
| 08 | bridge-acts-math C2 | test/scratch/ActsMath.t.sol (W5Bridge † | 256 | 58 accepted and applied, 198 refused at † | (5) single item |
| 08 | bridge-acts-math C7 | test/scratch/ActsMath.t.sol (W5Bridge † | 256 | items mix UNPAUSE(HOME), UNPAUSE(other), † | (5) pause in the proposal's block |
| 08 | bridge-acts-order P1 | test/scratch/OrderFuzz.t.sol † | 256 fuzz runs + 256 seeds in the reach † | 2,430 Safe batches landed † | (6) stranger applies a matured proposal in † |
| 08 | bridge-acts-order P2 | test/scratch/OrderTargeted.t.sol † | 256 + 256 seeds | 226 closed held nonces, 30 never-held † | (6) front: last forgery stored |
| 08 | bridge-acts-order P4 | test/scratch/OrderTargeted.t.sol † | 256 + 256 seeds | 47 released (named == trip at proposal), † | (5) stranger apply in front, same block |
| 08 | bridge-acts-order P5 (slice: C9 † | test/scratch/OrderFuzz.t.sol † | 256 | 256 lowers applied and reopened | (5) traffic and pause in one block |
| 08 | bridge-acts-econ P1 (for X in DROP, † |  † | 2048 | Safe incident batches 27,374, 0 reverted; † | (7) stranger applies the matured proposal in † |
| 08 | bridge-acts-econ P2 |  † | 2048 | DROPs applied 1,004; † | (7) stranger applies the matured proposal in † |
| 08 | bridge-acts-econ P4 |  † | 2048 | resets applied 1,570; stale refused 280; † | (7) stranger applies the matured proposal in † |
| 08 | bridge-acts-econ P5 |  † | 2048 | max 4-UTC-day admitted 99,999 of 100,000 † | (7) stranger applies the matured proposal in † |
| 09 | stock-oracle-math P2 | test/scratch/SOMathFuzz.t.sol † | 1024 fuzz; invariant 256 runs x 80 calls † | saturation branch 290, forced release † | (8) several actions in one block (dt=0: 14147 † |
| 09 | stock-oracle-math P3 | test/scratch/SOMathFuzz.t.sol † | 512 + 512 + 256 | open time > 0 in 476 runs, overlapping † | (6) governance applied by a stranger at eta |
| 09 | stock-oracle-math P4 | test/scratch/SOMathInvariant.t.sol † | invariant 256 runs x depth 80; † | priced 1763, Closed 2238, Jump 429, Stale † | (8) several actions in one block (dt=0: 14147 † |
| 09 | stock-oracle-order P1 (every ordering of † | test/scratch/SoOrderInv.t.sol † | 256 | aggregated over 256 runs x 60 calls † | (7) round and sync in the same block, both † |
| 09 | stock-oracle-order P2 | test/scratch/SoOrderInv.t.sol † | 256 | aggregated over 256 runs x 60 calls † | (7) round and sync in the same block, both † |
| 09 | stock-oracle-order P3 | test/scratch/SoOrderInv.t.sol † | 256 | aggregated over 256 runs x 60 calls † | (7) round and sync in the same block, both † |
| 09 | stock-oracle-order P4 (the oracle's rule; † | test/scratch/SoOrderInv.t.sol † | 256 | aggregated over 256 runs x 60 calls † | (7) round and sync in the same block, both † |
| 09 | stock-oracle-econ P2 |  † | 256 | runs 256 x depth 250 = 64,000 calls, 0 † | (7) random interleavings of all handler † |
| 09 | stock-oracle-econ P3 |  † | 256 | runs 256 x depth 250 = 64,000 calls, 0 † | (7) random interleavings of all handler † |
| 09 | stock-oracle-econ P4 |  † | 256 | runs 256 x depth 250 = 64,000 calls, 0 † | (7) random interleavings of all handler † |
| 10 | math P1 | test/scratch/SeatFeedMath.t.sol † | 1000 fuzz runs x 48 steps; † | liveFallCapped 2345, liveRiseWaiting † | (8) newer rise unpoked then newer fall next † |
| 10 | math P2 | same runs; figureCeil checked against † | 1000 + 300 x 48 steps | figCeilBinding 4006, figLiveFallCapped † | (2) as P1 |
| 10 | math P4 | testFuzz_P4_nothingRecordedPricesZero | 1000 | every run: empty leaf at deploy, any † | (3) attest then read |
| 10 | math P3 (one forced sale per window) and † | test/scratch/SeatClaimMath.t.sol † | 256 fuzz + 260 seeded | inWindow 636, afterWindow 144, atBoundary † | (6) report in the take's block |
| 10 | order P1 | test/scratch/SeatFeedOrder.t.sol † | 256 invariant runs x depth 64 (16384 † | 256 seeded runs x 64 calls (test_reach): † | (6) newer attestation then poke (rise † |
| 10 | order P2 | same handler: every live and recorded † | 256 invariant runs x 64 + 256 seeded runs † | figure at the ceiling 4538, equal-time † | (6) newer attestation then poke (rise † |
| 10 | order P4 | testFuzz_P4_emptyPricesZeroUntilPoked † | 512 | 8 unrecorded attestations per run, every † | (5) attestations in one block |
| 10 | econ P1 | test/scratch/EconFeedInv.t.sol † | 300 runs x depth 40 (12,000 calls, 0 † | 22,172 pokes; 3,531 newer and 21,509 † | (7) newer attestation then poke (rise † |
| 10 | econ P2 | same invariant (ghost figure ceiling = † | 300 x 40 | 9,589 pokes with the figure at the † | (7) newer attestation then poke (rise † |
| 10 | econ P4 | test/scratch/EconFeedInv.t.sol † | 256 | 1,536 reads with nothing recorded and a † | (6) attest in consecutive blocks with no poke |
| 11 | position-sigs-math P1 | APPENDIX H0 position-sigs-math P1 (full † | core: [PASS] † | executed signatures 1372 core / 1417 † | (9) sign -> transfer away -> submit (same † |
| 11 | position-sigs-math P2 | APPENDIX H1 position-sigs-math P2 (full † | invariant 512 x 80 calls core and house, † | every executed BorrowFor/OpenFor † | (1) same as holds[0].orderings |
| 11 | position-sigs-math P3 | diff src/PositionNFT.sol † | 512 runs x 80 calls each, both PASS | as P1 for each NFT; † | (1) same as holds[0].orderings |
| 11 | position-sigs-order P1, P2, C1, C2, C5 † | APPENDIX H3 position-sigs-order P1, P2, † | 256 runs x depth 60 (15360 calls) per † | forge 1.9.0 (pinned tarball, sha256 † | (10) sign -> transfer away -> any account † |
| 11 | position-sigs-order C3 (unsigned hints) | testFuzz_C3_hintsNeverMoveMoney in † | 256 (core) + 256 (house) | every run lands openFor once with † | (5) canonical then fuzzed hints in the same † |
| 11 | position-sigs-order C4 (signed borrow † | APPENDIX H5 position-sigs-order C4 † | 256 | o0 124/84 landed/85 rebound; o1 75/38/0; † | (5) apply by stranger then borrowFor, same † |
| 11 | position-sigs-econ P1 (no signature or † | test/scratch/SigHandler.sol + † | 256 invariant runs x depth 40 (10240 † | core SigInv_core: [PASS] † | (8) two signatures queued (nonce n, n+1) in † |
| 11 | position-sigs-econ P2 (signed action does † | same invariant: vTampered, vReplayed, † | 256 x 40 per NFT; 256 fuzz | tampered 371/325, replay 51/45, legit † | (1) same as holds[6].orderings |
| 11 | position-sigs-econ P3 (core and house † | `diff src/PositionNFT.sol † | 256 x 40 each | both suites reached the same guarded † | (1) same as holds[6].orderings |
| 12 | safe-instant-acts-math P1 core † | test/scratch/M.t.sol † | 1000 runs per test, forge test † | first-hit run index of 2000-run sentinel † | (6) stranger applies matured proposal then † |
| 12 | safe-instant-acts-math P1/P2 † | test/scratch/M.t.sol † | 1000 runs per test, forge test † | first-hit run index of 2000-run sentinel † | (6) stranger applies matured proposal then † |
| 12 | safe-instant-acts-order P1/P2 core † | test/scratch/CoreOrder.t.sol † | 256 | 256/256: each run asserts a matured † | (1) (0) act alone, no apply; † |
| 12 | safe-instant-acts-order C2/P1/P2 † | test/scratch/LenderOrder.t.sol † | 256 | 256/256: matured APPROVE asserted at the † | (1) (0) pending only; (1) stranger applies † |
| 12 | safe-instant-acts-order P1/P2/C6 † | test/scratch/HubOrder.t.sol † | 256 | 256/256 matured UNFREEZE at the act; † | (1) (0) alone; (1) stranger UNFREEZE same † |
| 12 | safe-instant-acts-order C1 / P3 | test/scratch/CoreOrder.t.sol † | 256 | 256/256 (no cap standing / sealed by † | (1) single act per run (C1, P3): not an † |
| 12 | safe-instant-acts-econ P1 (lowerLine, † | test/scratch/SafeInstantEcon.t.sol † | 512 | every run asserts a matured proposal of † | (6) Safe only |
| 12 | safe-instant-acts-econ P2 (same acts plus † | testFuzz_P1_lowersOrderIndependent, † | 512 | pending slot asserted present before the † | (5) as P1 |
| 12 | safe-instant-acts-econ P3 (core † | test/scratch/SafeInstantEcon.t.sol † | 512 | wirer calls each of 7 genesis setters † | (5) seal then setter same block |
| 13 | P1 | testFuzz_order_P1_P4, † | 256 each | 40 steps/run; 256 fixed seeds: 932 acts † | (7) harvest/repay/deposit after leg dies, † |
| 13 | P1 | test/scratch/EconHarvest.t.sol † | testFuzz_econ_P1_P4_C6: 512 fuzz runs † | 256 runs: 658 blocks advanced, 937 † | (6) poke at a wrong-high answer then harvest † |
| 13 | P1 | test/scratch/FeedGuardsMath.t.sol: † | 4 unit + 1 fuzz at 300 runs (also re-run † | ProductFeed overflow guard † | (5) overflow boundary exactly at † |
| 13 | P2 | testFuzz_P2_trees, test_reach_P2 | 256 | random trees of 7 composites (core/house † | (7) core composite under house composite |
| 13 | P2 | test/scratch/EconSwarm.t.sol † | 512 fuzz runs PASS; 256 seeded trees PASS | 256 trees: 131 with a swarm leaf, 65 with † | (5) core composite over house composite over † |
| 13 | P3 (partial: ONE future window without a † | testFuzz_P3_remote, test_reach_P3, † | 256 | 30 steps/run on chains 8453 and 4663: † | (7) future window then honest |
| 13 | P3 value bound (C5) only | testFuzz_P3_C5_remoteWindows | 512 | 7 of 931 accepted windows out of order in † | (3) same-block relays |
| 13 | P4 weaker form only (P4 as worded is † | testFuzz_order_P1_P4 | 256 | 902 harvesting acts (1 on a return to † | (5) spike then poke then harvest |
| 13 | P4 against the feed's own ceiling incl. † | test/scratch/EconHarvest.t.sol † | testFuzz_econ_P1_P4_C6: 512 fuzz runs † | 256 runs: 658 blocks advanced, 937 † | (7) poke at a wrong-high answer then harvest † |
| 13 | P4 arithmetic (_yieldTake: taken never † | test/scratch/YieldTakeMath.t.sol: † | 400 | the full-use branch (credit==net, † | (5) debt fully covered by net (credit==net) † |
| 14 | x-supply-feebase P1 | test/scratch/XSupplyFeeBase.t.sol † | 256 runs x 40 calls (10240 calls, 0 † | test_orderingsAndReach walk: supplyMoved † | (8) O1 repay tx1 / re-borrow tx2 in one block † |
| 14 | x-supply-feebase P2 | SOURCE † | 256 runs x 40 calls; † | test_orderingsAndReach walk: supplyMoved † | (8) O1 repay tx1 / re-borrow tx2 in one block † |
| 14 | x-supply-feebase P3 | Same file. XHandler._post checks † | 256 runs x 40 calls | test_orderingsAndReach walk: supplyMoved † | (8) O1 repay tx1 / re-borrow tx2 in one block † |
| 14 | x-gov-apply-readers P1 (core and house; † | Handler additions inserted into copies † | core XGovApplyReaders (copy of † | Graced liquidation attempts refused: core † | (7) O0 stranger apply -> liquidate every † |
| 14 | x-gov-apply-readers C2 (sleeve principal † | // SPDX-License-Identifier: MIT pragma † | [PASS] † | standing bids 255/257; † | (3) apply then liquidate, next tx same block |
| 15 | x-bridge-hub P1 | testFuzz_P1_C1_floodAcrossStrangerRaise † | 256 | 13,876 windows checked; † | (6) raise applied at eta by a stranger |
| 15 | x-bridge-hub P2 |  † | 256 | fuzz runs: 256 (identity) + 256 (flood); † | (6) send, then deliver in the same block |
| 15 | x-peg-module-floor P1 No sequence across † | test_P1_P2_cycles_loop; † | 300 seeded runs x 2 token orders + 512 † | test_P1_P2_cycles_loop: 300 seeded runs x † | (6) (a) dump -> sweep -> module exit -> † |
| 15 | x-peg-module-floor P2 Toll proceeds reach † | _run asserts after every op that † | 300 + 2x512 x 12 ops per token order | sweep succeeded in 214/300 seeded runs † | (7) (a) dump -> sweep -> module exit -> † |
| 15 | x-peg-module-floor P3 Below $0.99 the † | testFuzz_P3_moduleExitIgnoresPool (dump † | 512 per token order (P3 fuzz) + the P1 † | module exit below $0.99: 76 runs; † | (6) (a) dump -> sweep -> module exit -> † |
| 16 | x-rights-record P1 | test/scratch/XRightsRecord.t.sol † | 256 runs x depth 40: [PASS] † | operator act while harsher version † | (6) stranger applies matured harsher SET_RISK † |
| 16 | x-rights-record P2 | test/scratch/XRightsRecord.t.sol † | 256 runs x depth 40: [PASS] (runs: 256, † | same counters as P1 | (1) same as P1 |

### 4b. Claims that hold

| merge | id | evidence |
|---|---|---|
| 01 | C1 | math: testFuzz_C1_boundRiskSpec (test/scratch/LiqMathPure.t.sol): 5000 † |
| 01 | C2 | math: No 'no harsher' change liquidates sooner or for more. † |
| 01 | C3 | math: The inherited I3/I4 counters in the math campaign: touchFlips 0 and † |
| 01 | C4 | math: q.mat = stored r.mat (Pricer.sol:73); † |
| 01 | C5 | math: An order/econ question (who may trigger a rebind); † |
| 01 | C6 | math: The campaign checked s.weighted == Σ p.debt*p.rate exactly in all † |
| 01 | C7 | math: Not driven (no setRate action in the math campaign). † |
| 01 | C8 | math: SET_SAVINGS_SHARE not driven. † |
| 01 | C10 | math: grep '\.liquidate(\/\.bite(' src: the only hit is † |
| 01 | C11 | math: grep storedRisk / .quote( / targetBuffer / boundRisk / liqQuote / † |
| 02 | C1 | math: holds: test/scratch/MathHouse2.t.sol † |
| 02 | C2 | math: holds: GraceMath.testFuzz_grace (MathHouse.t.sol), 300 runs x 12 † |
| 02 | C3 | math: holds: testFuzz_C3_staleNhiNeverBites, 256 runs: a stale non-zero † |
| 02 | C5 | math: holds: EdgeMath.testFuzz_edge: for each lowerEdgePremium to np<old, † |
| 02 | C6 | math: holds: SeatJoin.sol:660 reads the bound chop for the settle path, † |
| 02 | C9 | math: holds: Existing GoalFixD1HarvestHouse (4) and † |
| 03 | C1 | math: grep at 619ffff1b095732d5cb81692b61b02e5eeea7ae8: imdUSD exits are † |
| 03 | C2 | math: core coverBadDebt (src/Treasury.sol:110-119) burns min(bad[ilk], † |
| 03 | C3 | math: house edge in-kind wait needs the real house † |
| 03 | C5 | math: FeeNotes.redeem (src/peg/FeeNotes.sol:142-152) burns face, † |
| 03 | C6 | math: no fuzz of the Backstop dust rule in this run. † |
| 03 | C7 | math: src/Treasury.sol:198-203: the owed branch is taken only when † |
| 04 | C1 | item-fee-base-brake-math: invariant_C1_feeBaseEqualsModel † |
| 04 | C2 | item-fee-base-brake-math: Two fuzzes (test/scratch/FBSys.t.sol, HubBase † |
| 04 | C3 | item-fee-base-brake-math: Core: open/adjust/execute (openFor/borrowFor via † |
| 04 | C4 | item-fee-base-brake-math: testFuzz_P4_redeemBase (256 runs; † |
| 04 | C5 | item-fee-base-brake-math: invariant_C5_roundTripNeverRaises (FBInv.t.sol, † |
| 04 | C6 | item-fee-base-brake-math: Inside onFlashLoan, and after an in-tx mint † |
| 05 | C1 | order: holds (model fuzz testFuzz_P2_neverGrantsBeyondModel, 300 runs x 3 † |
| 05 | C3 | order: holds (testFuzz_P3_skipOnlyRetiredOrDust 512 runs x 2 seeds; † |
| 05 | C4 | order: holds (P3 fuzz reached the !ok && low != 0 skip 67 times, always † |
| 05 | C5 | order: holds (Liquidator.sol:225-229 try/catch; † |
| 05 | C6 | order: holds (testFuzz_C6_disableInFrontOfReport 256 runs x 2 seeds; † |
| 06 | C1 | math: The walk (_path, PegHook.sol:191-237) only ever moves t to the next † |
| 06 | C2 | math: Analytic: within one _segment between two consecutive breakpoints † |
| 06 | C3 | math: lastSqrtPriceX96 is written only at PegHook.sol:157 † |
| 06 | C6 | math: New test testFuzz_C6_aboveOneNoWall_tollNeverPastSoftCap (256 runs: † |
| 07 | C2 | math: holds / order: holds / econ: holds |
| 07 | C4 | math: holds / order: holds / econ: holds |
| 08 | P2 | bridge-acts-math: holds Fuzz A (testFuzz_A_dropClosesHeldNonce, 256 runs x † |
| 08 | P4 | bridge-acts-math: holds Trip numbers only grow (_trip :901, uint32, † |
| 08 | C2 | bridge-acts-math: holds applyPending re-runs _validate(payload) before † |
| 08 | C3 | bridge-acts-math: holds ImdBridge is Governed, and _validate is reached † |
| 08 | C4 | bridge-acts-math: holds Fuzz A enumerates the stored hash (replay, a † |
| 08 | C5 | bridge-acts-math: holds See P4. † |
| 08 | C7 | bridge-acts-math: holds pause is onlyGovernor (:715), so a stranger cannot † |
| 08 | C9 | bridge-acts-math: holds Fuzz C (testFuzz_C_lowerSeparatesWindows, 256 † |
| 09 | C2 | stock-oracle-math: Invariant on oS (SESSION_ROUNDS on): every successful † |
| 09 | C4 | stock-oracle-math: testFuzz_C4_openTimeIsUnion, 512 runs: random † |
| 09 | C5 | stock-oracle-math: testFuzz_C5_setOffsetsApplyDay, 512 runs: a stored † |
| 09 | C6 | stock-oracle-math: testFuzz_C6_closeDayDropsReopen, 256 runs: pending † |
| 09 | C7 | stock-oracle-math: StockLiquidator float pricing is a keeper rule † |
| 10 | C1 | math: holds: testFuzz_P1P2C1C2C3_sequences (1000 runs x 48 steps) and † |
| 10 | C2 | math: holds: Same runs assert cap.base <= highest value attested and † |
| 10 | C3 | math: holds: After every poke the test asserts cap.figureCeil == model: † |
| 10 | C4 | math: holds: A recorded rise is the recorded accepted x; † |
| 10 | C5 | math: holds: testFuzz_P3C5_windowCreditAndConservation (256 runs) and † |
| 11 | C1 | Agreed by all three items. Every item checked that openFor signs † |
| 11 | C2 | Agreed by all three items. The id-0 grant signs epochOf[0] = 0; † |
| 11 | C4 | order: HOLDS, the only item that ran it. † |
| 11 | C5 | Agreed by all three items. The EIP712 domain ("imdUSD positions","1") † |
| 11 | P1 (as claim, order) | Order item claim P1 holds; invariant, runs and reach as in holds[3] † |
| 11 | P2 (as claim, order) | Order item claim, same invariant: nonce +1 exactly, the exact signed † |
| 11 | P3 (as claim, order) | All items: `diff src/PositionNFT.sol src/house/PositionNFT.sol` is empty † |
| 12 | P2 | holds |
| 12 | P3 | holds for core by fuzz; house by reading only |
| 12 | C1 | holds (econ not-checked: no fuzz) |
| 12 | C2 | holds (math caveat: pull exits only min(excess, Morpho idle); † |
| 12 | C3 | holds |
| 13 | sheet-lines | order: WHAT CHANGED / WRITERS AND READERS file:lines match within a line † |
| 14 | x-supply-feebase:C1 | grep -rnE '\.(mint/burn/burnFrom)\(/_mint\(/_burn\(' src: every imdUSD † |
| 14 | x-supply-feebase:C4 | test_C4_accrueInFrontSameVerdict: 300 cases (dt 1 s-90 d, hub loss 0-6000, † |
| 14 | x-gov-apply-readers:C2 | The standing bid has no minPaid (src/Liquidator.sol:137-155). † |
| 14 | x-gov-apply-readers:C6 | Holds for the kinds a core/house liquidation reads (SET_RISK over † |
| 14 | x-gov-apply-readers:C7 | I3 (no stranger touch flips health) held for core and house. † |
| 15 | x-bridge-hub/C1 | testFuzz_P1_C1_floodAcrossStrangerRaise, 256 runs plus a 256-seed reach † |
| 15 | x-bridge-hub/C2 | testFuzz_C2_rateRaisingLowerEveryOrder, 256 runs. † |
| 15 | x-bridge-hub/C3 | testFuzz_C3_voidUnvoidReplay, 256 runs. † |
| 15 | x-bridge-hub/C4 | testFuzz_C4_P2_supplyIdentityAndHubCounters, 256 runs x 40 actions (sends † |
| 15 | x-peg-module-floor/C1 | No profitable cycle found: 300 seeded + 2x512 fuzz runs of pool dumps † |
| 15 | x-peg-module-floor/C3 | The band reads the leg's Chainlink feed (StableModule._mintState † |
| 15 | x-peg-module-floor/C4 | testFuzz_C4_exactOutVsExactIn 512 runs per token order, sells and buys, † |
| 16 | x-rights-record/C1 | test_C1_opOneWeiBorrowRebindsInsideGrace [PASS] (gas 2336977), † |
| 16 | x-rights-record/C2 | src/LedgerSettlement.sol:235-237, 258-263; † |
| 16 | x-rights-record/C3 | Transfer bumps epochOf (src/PositionNFT.sol:243-250); † |
| 16 | x-rights-record/C4 | House lift writes only rate (src/house/LedgerSettlement.sol:57-67); † |

## 5. Not checked, NOT RUN, missing, toolchain

### 5a. Not-checked claims

| merge | id | reason / evidence |
|---|---|---|
| 03 | C4 | not-checked: math: cross-mechanism (hub); not in the math lens run. † |
| 06 | C5 | holds (with F1 caveat): math: mulDiv-down rounding per swap is bounded to within property P1's own † |
| 08 | P1 | not-checked: bridge-acts-math: not-checked Not worked across every act with the full † |
| 08 | P5 | not-checked: bridge-acts-math: not-checked Only the slice of a lowered inbound limit † |
| 08 | C6 | not-checked: bridge-acts-math: not-checked Code: _apply returns at :1177 before writing † |
| 08 | C8 | not-checked: bridge-acts-math: not-checked Inspection only, no simulation run. † |
| 11 | X1 (econ: reader the sheet omits) | not-checked: econ, read only: src/managers/RateManager.sol:141-143,150,194-196 and the † |
| 12 | C5 | not-checked: not-checked: post-seal half holds; † |
| 14 | x-supply-feebase:C2 | not-checked: No single invariant was built over the core Ledger, the hub with the REAL † |
| 14 | x-supply-feebase:C3 | not-checked: Raise part: no route raised feeBase() in the invariant (spoke † |
| 14 | x-supply-feebase:C5 | not-checked: By code it balances: send burns amount, mints amount-delivered to the † |
| 14 | x-gov-apply-readers:C3 | not-checked: Read only, no fuzz. StockOracle.price (src/stocks/StockOracle.sol:226-242) † |
| 14 | x-gov-apply-readers:C4 | not-checked: Read only. forceRelease (src/stocks/StockOracle.sol:305-317) clears † |
| 14 | x-gov-apply-readers:C5 | not-checked: Read only. MorphoLender._apply (src/morpho/MorphoLender.sol:339) applies † |
| 14 | x-gov-apply-readers:C8 | not-checked: Read only. Every non-liquidation reader of the bound quote is inside a try † |
| 14 | x-feeds-consumers:C2 | not-checked: Read only. takeFloor guards with rawSpotFresh() and rawSpotUsd() >= p † |
| 14 | x-feeds-consumers:C3 | not-checked: Read only. StockOracle's own docs (src/stocks/StockOracle.sol:74) say a † |
| 14 | x-feeds-consumers:C4 | not-checked: Not examined beyond reading src/house/backstop/PricerOracle.sol. |
| 14 | x-feeds-consumers:C5 | not-checked: Read only. Backstop.sol:299-301 multiplies c * lastHigh; † |
| 15 | x-treasury-exits/P1 | not-checked: The repository could not be cloned into the shell (every outbound request † |
| 15 | x-treasury-exits/P2 | not-checked: No blocklisting-issuer test was run (no clone). † |
| 15 | x-treasury-exits/C1 | not-checked: No Foundry run possible: the source could not be cloned. |
| 15 | x-treasury-exits/C2 | not-checked: No Foundry run possible. The fetched summary shows payOwed carrying an † |
| 15 | x-treasury-exits/C3 | not-checked: src/house/Treasury.sol wire() contains † |
| 15 | x-treasury-exits/C4 | not-checked: No Foundry run possible: the source could not be cloned. |
| 16 | x-liq-sleeve-loss/C1 | not-checked: Build did not finish (~29 min); † |
| 16 | x-liq-sleeve-loss/C2 | not-checked: Not run. Static: src/house/LedgerSettlement.sol:145 sets badSince only on † |
| 16 | x-liq-sleeve-loss/C4 | not-checked: Not run. Static: _cover is called inline from bite/settle; † |

### 5b. NOT RUN (per merge, as listed)

**merge-01**

- [math] P6 liveness with a reverting or unpriced bound †
- [math] C5, C6 (floor move unreached), C7, C8
- [math] [fork]/[data]: none on this sheet; NOT RUN
- [math] toolchain sha256: the machine's forge already †
- [math] Earlier submissions †
- [order] P1 across blocks (no liquidation before †
- [order] P3 on the standing-bid and Pulse grace-hold †
- [order] A bound quote that reverts (peg aggregator †
- [order] C5, C6, C8: code read plus existing tests only.
- [order] [fork]/[data] claims: none on this sheet; †
- [order] Bad debt (liqBad = 0 in all runs), †
- [econ] [fork]/[data]: the sheet names none; †
- [econ] Standing bid (a sleeve set as blueBackstop) and †
- [econ] Relayed signatures (borrowFor, execute, †
- [econ] Liquidation liveness while the bound quote †
- [econ] The stored-dust vs bound-dust note under C2: †
- [econ] Earlier findings: GET †
- [econ] The harness source (about 24 kB) is not pasted: †

**merge-02**

- math: P6 liveness (D2 bound-quote revert on †
- math: P3 minPaid/maxRepaid and settle auth: code †
- math: Reach counts for C1/C3/C4 fuzz not instrumented.
- math: [fork]/[data] claims: none on this sheet; †
- math: Scratch tests live in test/scratch (not †
- order: No [fork] or [data] run: every test uses the †
- order: SeatJoin (C6) and the auction settle path with †
- order: The standing-bid branch of bite †
- order: P6 for setRate, a borrow and a relayed †
- order: ImdDepth's own value (SET_DEPTH_LEG, †
- order: Deployer before seal: read only †
- order: Earlier findings: the goal-1 list †
- econ: P6 (liveness of repay, deposit, addFor, repayFor †
- econ: C6 and C9: not-checked (see claims)
- econ: No [fork]/[data] claims on this sheet: NOT RUN, †
- merge: no finding test could be re-run on this machine †

**merge-03**

- [math] P4 (sleeve dust reference): no fuzz of †
- [math] house Treasury (src/house/Treasury.sol) not †
- [math] [fork]/[data]: none RUN
- [math] Test sources: TG.t.sol and TGO.t.sol below
- [order] C4 as a test (code reading only)
- [order] [fork]/[data]: none in this sheet; †
- [order] Real core/house Ledger, Liquidator and †
- [econ] No [fork]/[data] claims on this sheet: NOT RUN †
- [econ] C4 hub-side cover order and spoke exits: not †
- [econ] House Backstop P4 fuzz: run on the core †
- [merge] Only TGE-1 re-run; †
- [fork]/[data]: NOT RUN by any item or the merge.

**merge-04**

- [item-fee-base-brake-math] No [fork] or [data] claims †
- [item-fee-base-brake-math] C5 per-route lowering †
- [item-fee-base-brake-math] The house-side half of C3 †
- [item-fee-base-brake-math] Governance applies †
- [item-fee-base-brake-order] No finding: no failing †
- [item-fee-base-brake-order] pinned forge tarball not †
- [item-fee-base-brake-order] C5 minter round trips †
- [item-fee-base-brake-order] P3 and P4 hold answers †
- [item-fee-base-brake-order] No [fork]/[data] claims on †
- [item-fee-base-brake-econ] No [fork]/[data] claims on †
- [item-fee-base-brake-econ] Supplies near LOW_MASK †
- [item-fee-base-brake-econ] Real bridge, Migrator and †
- [item-fee-base-brake-econ] Econ residual inside the †
- [item-fee-base-brake-econ] Earlier submissions †
- Merge: repository not cloned and no forge run, because †

**merge-05**

- [fork]/[data]: the sheet has no fork or data claim; †
- P1 (math): not-checked by math; †
- P3 (math): not-checked by math (see C3, C4).
- Two-leg real PricerOracle.pricedAt (min of leg times) †
- C3 retire half against the real Pricer legs (a pool †
- Deployer disableIlk before seal: not separately tested †
- Gas-starving Liquidator._cover below the report's real †
- Backstop.sell (seller unset on rigs) and a token †
- The P4 collectable cap (Backstop.sol:659-660) binding: †
- script/house/mutate-house.py mutation rows: not run †
- Duplicates within goal 2: its job id is not in the †
- Order item toolchain pinned=false, econ item †

**merge-06**

- order: C1, C2, C5, C6: math-lens exactness/rounding †
- order: C4's full-scale gas-exhaustion sub-claim (a †
- econ: P1 holds only at econ precision (no split saves †
- econ: P4 'never blocks a swap toward $1': holds by †
- econ: test/fork/PegHook.fork.t.sol and any †
- econ: Earlier submissions at †
- econ: Governance applied in front: N/A (PegHook has no †
- merge: only the two findings' tests were re-run. †
- merge: [fork]/[data] claims: NOT RUN (no RPC used by †
- merge: earlier submissions at api.imd.fun not †

**merge-07**

- forge re-run of all findings
- [fork] all
- PegHook.sweep on a live v4 pool
- recover/abandonVault/reportLoss/poke-restore paths †
- vault loss conservation

**merge-08**

- bridge-acts-math: P1 full (repo fuzz not re-run under †
- bridge-acts-math: P5 full conservation across SET_PATH †
- bridge-acts-math: C6 fuzz with a running receive grace
- bridge-acts-math: C8 BridgeBatch simulation †
- bridge-acts-math: [fork] only BAM-1 ran on a fork; †
- bridge-acts-math: Sheet detail: `_apply` is cited as †
- bridge-acts-order: P3: refuted for SKIP (F1). †
- bridge-acts-order: P5 beyond the C9 slice: SET_PATH †
- bridge-acts-order: C6, C7, C8: code read only, no fuzz.
- bridge-acts-order: The mock harness †
- bridge-acts-econ: P3 for NILIFY/BURN gas (O(1) at †
- bridge-acts-econ: C2, C6, C7, C8: code read only
- bridge-acts-econ: Library pins / SET_CONFIG / receive †
- bridge-acts-econ: Earlier submissions at api.imd.fun †
- bridge-acts-econ: 4663 and Base forks: only Ethereum †
- merge: fork tests for M08-F1 not re-run (no archive †
- merge: holds campaigns were not re-run by the merge †
- merge: earlier submissions at api.imd.fun not consulted

**merge-09**

- stock-oracle-math: [fork]/[data]: NOT RUN (no fork †
- stock-oracle-math: C7 StockLiquidator float: no fuzz †
- stock-oracle-math: DON-lag old-unit rounds after sync †
- stock-oracle-order: [fork] †
- stock-oracle-order: [data] Replay fixtures: NOT RUN
- stock-oracle-order: C7 fuzz over StockLiquidator: NOT †
- stock-oracle-order: Toolchain: the machine's forge †
- stock-oracle-econ: test/fork/StockOracle.fork.t.sol †
- stock-oracle-econ: Morpho Blue end-to-end borrow at †
- stock-oracle-econ: P1 holds-run: not claimed (refuted †

**merge-10**

- math: No [fork]/[data] claims on this sheet: NOT RUN †
- math: takeFloor path not in the P3 fuzz (same _sold †
- math: C4 at Ledger/Pricer level (a borrower's health) †
- math: Governance applied in front: SeatFeed has no †
- order: P3 second half (outside a forced sale credit †
- order: No [fork]/[data] claims on this sheet: NOT RUN, †
- order: Ring/trend first-poke-of-day choice †
- econ: P3 holds-run: not applicable, P3 is refuted by †
- econ: No [fork]/[data] claims on this sheet: NOT RUN, †
- econ: Interest-only path to the second liquidation (no †
- Merge: SFJ-3 has no test; it was not re-run. †

**merge-11**

- math: Hint (prevHint/nextHint) values on openFor not †
- math: C4 risk-version rebinding left to the cross item †
- math: Math notes checked by reading only: epochOf ++ †
- math: Sheet line refs match the code except borrowFor †
- order: C4 on the house Ledger †
- order: RateManager epoch-bound membership (core/house †
- order: Premium (Ledger.sol:267-277) charged on a †
- econ: Governance applied by any account in front †
- econ: forge --use solar: unavailable on forge 1.9.0 †
- merge: holds were not re-run; †

**merge-12**

- math: P1 for house †
- math: P2 'and no other' for core: read of †
- math: P3 as fuzz: read of every setGenesis* guard †
- math: [fork]/[data]: NOT RUN (no fork, no RPC used)
- math: solar frontend: NOT run
- order: No [fork]/[data] claims on this sheet. †
- order: C5 launch prefix check (off-chain tooling): NOT †
- order: ImdBridge tighten/hold/voidPayload, †
- order: Earlier submissions (api.imd.fun) were not †
- order: Convention: for claims C1-C6 (phrased 'show †
- econ: P1 for MarketCalendar2.closeDay, †
- econ: P3 for house Parameters genesis setters †
- econ: launch prefix check (C5)
- econ: no [fork]/[data] claims on this sheet: no RPC †
- merge: no [fork]/[data] claim on this sheet; †
- merge: earlier submissions (api.imd.fun) were not †
- merge: holds fuzz tests were not re-run (only finding †

**merge-13**

- math: C1: no fork of a deployed Chainlink proxy / †
- math: An initial unconstrained fuzz of _yieldTake †
- order: house Liquidator.releaseEdgeMark with a †
- order: ChainlinkFeed and Pricer._depegged †
- order: redemption and liquidation harvest paths under †
- order: per-consumer tests for C3
- order: goal 1 submissions: only a text search for the †
- order: fixes proposed for F1/F2
- econ: P3 single-window case beyond the repo's own test †
- econ: C3 consumer trace (PricerOracle, Backstop †
- econ: Redemption path under a reverting/unpriced feed
- econ: house LedgerBase harvest †
- econ: Sheet line refs: ProductFeed overflow guard is †
- merge: holds tests of feed-guards-math and †
- merge: fork reads re-run only for chain 1 block †
- merge: no fix for FG-1..FG-3 was implemented or tested †

**merge-14**

- x-supply-feebase: No [fork]/[data] claims on this †
- x-supply-feebase: C2 combined invariant with real †
- x-supply-feebase: Earlier submissions (api.imd.fun) †
- x-gov-apply-readers: P1 for Morpho stock markets †
- x-gov-apply-readers: [fork]/[data]: none in this †
- x-gov-apply-readers: Earlier submissions at †
- x-gov-apply-readers: forge release sha256 not checked: †
- x-feeds-consumers: P1 and P2: no fuzz or invariant run †
- x-feeds-consumers: C2-C5 fuzz or failing tests
- x-feeds-consumers: [fork]/[data]: NOT RUN
- x-feeds-consumers: forge version is the machine's †
- merge: earlier submissions at †
- merge: no [fork]/[data] claim was run (NOT RUN) by any †

**merge-15**

- x-treasury-exits: Everything: the shell's network was †
- x-treasury-exits: Earlier submissions (GET †
- x-treasury-exits: Static file:line checks of the †
- x-treasury-exits: README:723-727 and README:742-744 †
- x-treasury-exits: [fork]/[data]: NOT RUN (no fork †
- x-bridge-hub: test/fork/BasePaths.fork.t.sol and every †
- x-bridge-hub: Brake release with standing bad debt or †
- x-bridge-hub: Earlier submissions (GET †
- x-bridge-hub: The Robinhood (4663) chain line: read †
- x-peg-module-floor: [fork]/[data]: none of this item's †
- x-peg-module-floor: Redeemer payout independence from †
- x-peg-module-floor: Sheet WRITERS AND READERS cites †
- merge: [fork]/[data]: NOT RUN by the merger (no RPC †
- merge: sheet x-treasury-exits: P1, P2, C1-C4 remain †
- merge: x-bridge-hub's holds tests were not re-run †

**merge-16**

- x-liq-sleeve-loss: no [fork]/[data] claims; †
- x-rights-record: no [fork]/[data] claims (NOT RUN, †
- x-rights-record: PermitOperator/OpenFor epoch binding †
- x-rights-record: house P1/P2 not fuzzed separately †
- x-rights-record: yield types (harvest at bound skew †
- merge: no finding test re-run (forge 1.8.3 on this †

### 5c. Missing items

- merge-01: none missing (all three items or both cross items delivered)
- merge-02: none missing (all three items or both cross items delivered)
- merge-03: none missing (all three items or both cross items delivered)
- merge-04: none missing (all three items or both cross items delivered)
- merge-05: none missing (all three items or both cross items delivered)
- merge-06: none missing (all three items or both cross items delivered)
- merge-07: none missing (all three items or both cross items delivered)
- merge-08: none missing (all three items or both cross items delivered)
- merge-09: none missing (all three items or both cross items delivered)
- merge-10: none missing (all three items or both cross items delivered)
- merge-11: none missing (all three items or both cross items delivered)
- merge-12: none missing (all three items or both cross items delivered)
- merge-13: none missing (all three items or both cross items delivered)
- merge-14: none missing (all three items or both cross items delivered)
- merge-15: item: x-treasury-exits / what: The result file exists (sha256 47e8c350229120e83331e1288310c935453119858b1de29997d2064a2b954b06) but its work is missing: no clone, no compile, no test. Sheet x-treasury-exits has no checked property or claim in this merge (P1, P2, C1-C4 not-checked).
- merge-16: none missing (all three items or both cross items delivered)
- Write-up note: **x-liq-sleeve-loss** (merge-16) was delivered but has **no run result**. Its build did not finish (~29 min). C1, C2 and C4 are not-checked. C3 is only a static sheet mismatch (C3-claim-mismatch, item result NOT RUN). P1-P3 were not checked, and there are no hold rows. Treat it as unaudited, like x-treasury-exits.

### 5d. Toolchain per merge

| merge | forge | solar | pinned | verified |
|---|---|---|---|---|
| 01 | forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df; release tarball sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99) | 0.3.1+commit.a849fe3d (paradigmxyz/solar v0.3.1 release; the machine solar 0.2.0 and forge 1.8.3 could not compile =0.8.38) | False | True |
| 02 | 1.9.0 (foundry_v1.9.0_linux_amd64.tar.gz, sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99 checked by this merge) | forge --use solar (built in); failed here before compiling (see verify) | True | False |
| 03 | 1.9.0 (merge re-run) | --use solar | False | True |
| 04 | not run by merge (no findings to re-verify) | n/a | False | False |
| 05 | 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), downloaded release tarball, sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99 checked | solar 0.3.0-dev+commit.a2b44354 (bundled in the tarball), passed with --use on every run | True | True |
| 06 | 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df) | 0.3.1+commit.a849fe3d | False | True |
| 07 | 1.9.0 (items); not run in merge | 0.3.0-dev+commit.a2b44354 (items) | math false, order false, econ true | False |
| 08 | 1.9.0 (6056c58) for re-runs; items: bridge-acts-math: 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df); bridge-acts-order: 1.9.0 (6056c58); bridge-acts-econ: forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df) | solar 0.3.0-dev+commit.a2b44354 (Solidity 0.8.38) | False | True |
| 09 | 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df) | 0.3.0-dev+commit.a2b44354 (bundled with the forge 1.9.0 release) | True | True |
| 10 | 1.9.0 (6056c58) | 0.3.0-dev+commit.a2b44354 | False | True |
| 11 | forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), release tarball foundry_v1.9.0_linux_amd64.tar.gz sha256 8d17599b42e3139f1a9c171be3798c4ed8e743ae17b84cc3435e57bf2a51ae99, --use solar (solar 0.3.0-dev+commit.a2b44354, Solc-compatible 0.8.38, the tarball's) | 0.3.0-dev+commit.a2b44354 | True | True |
| 12 | 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), downloaded from the v1.9.0 GitHub release into .cache (machine had 1.8.3) | solar 0.3.0-dev+commit.a2b44354 (Solidity 0.8.38), every re-run with --use solar | False | True |
| 13 | 1.9.0 (6056c58) | 0.8.38 (forge --use solar; solar 0.3.0-dev a2b44354) | True | True |
| 14 | forge 1.9.0 (6056c5845d34205a83cf7108042adb137325c9df), downloaded release v1.9.0 | solar 0.3.0-dev+commit.a2b44354 (Solc-Compatible 0.8.38), shipped in the same tarball | True | True |
| 15 | forge 1.9.0 (commit 6056c5845d34205a83cf7108042adb137325c9df), release tarball foundry_v1.9.0_darwin_arm64.tar.gz (sha256 38f9af72b266c38ce2e4dfc659ae9cbd1f78c01b34738a76b6c4cb9610579426) | solar 0.3.0-dev+commit.a2b44354 (bundled in the same tarball, Solidity 0.8.38), selected by --use solar | False | True |
| 16 | items: 1.9.0 (both); merge machine: 1.8.3 | x-rights-record: 0.3.0-dev+commit.a2b44354; x-liq-sleeve-loss: unavailable; merge: unavailable | False | False |

Toolchain note: all merges ran forge 1.9.0 with `--use solar`. The repository's foundry.toml pins solc 0.8.38 with via_ir. Under that pinned toolchain (forge 1.8.3) a reviewer saw M05-1 and M05-2 stop on a premise before the stated failure (notes at those findings). The other findings the reviewer re-ran (SO-1..3, LRC-1/2, LRH-1..4, TGE-1, M05-3, M08-F2, SFJ-1/2, M1-M3, FG-1..3, M14-1, PSM-1, SM-M1) failed as stated under both toolchains, according to that review.

## 6. Assessment (my own reading, not copied from the merges)

**Where the remaining risk sits.**
- **Stock oracle (merge-09).** SO-1 is the only medium. When a multiplier change returns to the recorded value before anyone records it, rounds printed in the other unit keep pricing, and a borrow can be opened at twice the collateral value. It is reachable at deploy and depends only on token-issuer behaviour, which is in the threat model. It deserves a fix before launch, together with SO-2.
- **Ordering griefs by any account.** TGE-1 (a payout applied ahead of a liquidation leaves bad debt booked with an empty Treasury), M08-F1 (a stranger's gas limit turns an accepted ENDPOINT_SKIP into a silent no-op, contrary to README:797-798; RAN on a mainnet fork at block 26418627), M05-1/2/3 (house first-loss wait windows erased or lost) and XPMF-1 (a peg-toll sweep in front of an exit). None of these needs a key. Each lets any account change who pays or when.
- **Instant Safe acts and deploy window.** LRC-1 (pre-seal setGenesisTarget rewrites a live position's buffer) and M1/M2/M3 (instant lower-cap acts). These are bounded by the deploy window or by the Safe, which is ACCEPTED, but they break the stated "no harsher change without grace" rule.

**Holds that rest on the weakest evidence.**
- **Stable module (merge-07).** It has no holds rows. The merge could not clone the repository, so none of its six findings was re-run. Every P1-P4 verdict there rests on the items alone.
- **x-liq-sleeve-loss (merge-16) and x-treasury-exits (merge-15).** No forge test was run for either, so these two crosses are unaudited. x-feeds-consumers (merge-14) is close behind: C2-C5 are not-checked and P1/P2 were not fuzzed.
- **[fork]/[data] claims.** Only a few ran: M08-F1 and bridge-acts-econ on mainnet block 26418627, and merge-13 feed-guards on chain 1 blocks 26565736/26565741, Base 66523787/66522954 and chain 4663. Each run names its block, but not every RPC is named (merge-08 says only "Ethereum mainnet archive RPC"). Every other [fork]/[data] claim is NOT RUN (§5b), for example sUSDS vault liveness and PegHook.sweep on a live v4 pool.
- **Toolchain.** Every result was produced with forge 1.9.0 `--use solar`, not the pinned solc 0.8.38 via_ir. Two tests (M05-1, M05-2) need a timestamp change to give the stated failure under the pinned compiler.
- **Goal 1.** Nothing was compared with goal 1's submissions, so repeats of goal-1 findings are possible.

**Deserve another pass:** x-treasury-exits, x-liq-sleeve-loss, the stable module (re-run all six findings and fuzz P1-P4), x-feeds-consumers, and the stock oracle's multiplier handling after the fix.

**Severity readings I would change** (sections 1-5 keep the merges' ratings): XRR-1 low → info (README:715-717 KNOWN, with no worse-than-written consequence stated). M14-1 low → info at deploy, since merge-13 found no deployed input that triggers it.
