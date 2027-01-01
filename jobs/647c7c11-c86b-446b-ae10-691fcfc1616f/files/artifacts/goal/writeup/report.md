# Low Tide: audit report (second audit, after the eight fixes)

Code: https://github.com/garageswarm/siphons/tree/0d3b0fb73bbc59558d8e32c36fb37db210cf9ab4/low-tide (Solidity 0.8.26, for Ink, chain 57073). Only `low-tide/src` is in scope. All line numbers are from that commit. Paths are relative to `low-tide/`.

Sources: three merged results of this goal job, named here **[A]** = merge-01 (SIPHON accounting, HKT payouts, auctions), **[B]** = merge-02 (launch, level, economics), **[C]** = merge-03 (keeper and rounds, outside contracts, last fixes). Inside them, the item agents are named as the merges name them (for example AU1, SA2, E1, L2, V1, KR1, OC2, LF2).

## How to read this report

**Labels.** Every statement carries one of these:
- **confirmed (run)**: I ran it for this report. The test is in Appendix A, which is one complete Foundry file. It was run with forge on a clone of the repository at `0d3b0fb`, with the project's stand-ins for Hookit and Quotrons (`test/Sea.sol`, `test/stand/`). All 19 tests in it pass on the commit. Each test asserts the faulty behaviour, so a passing test means the finding holds.
- **confirmed (read)**: I read the source at `0d3b0fb` for this report.
- **confirmed (item)**: an item agent ran a test, a simulation or an on-chain read, as reported in [A], [B] or [C]. I did not repeat it. The merge is named.
- **inferred**: reasoned from the code or from the items, not run.
- **unknown**: not settled by anybody.

**Not proven** means there is no test for that statement in this report.

**Tests.** Appendix A is meant to be saved as `low-tide/test/Writeup.t.sol` and run with `forge test --match-path test/Writeup.t.sol -vv`. It sets the launch terms to `each() = 151e18`, `least() = 15.1e18`, `burns() = 30.2e18`, exactly as `test/Audit.t.sol:51-61` does. It declares every helper and every name it uses (`whale`, `mallory`, `thief`, `WORTH`, `TOP`, `_waitAndBuy`, `_list`, `_surface`, `_launchMine`). After a fix, the test of that finding should fail. Invert its last assertion to keep it as a regression test. One practical note: on a machine with less than about 16 GB, compiling all of `low-tide/test` at once with `via_ir` was killed for memory. Compiling `Writeup.t.sol` alone took about 78 s.

Nothing was run against the real Hookit, SIPHON, xStocks or Quotrons for this report. Where an item did run something on an Ink fork or with `eth_simulateV1`, that is said, and it is labelled confirmed (item).

---

## 1. All findings by severity

No high. One medium. Each severity below is settled to one value. Where items disagreed, the other view is kept in the text of the finding.

| # | Severity | Finding | File and lines | Status | Test (Appendix A) |
|---|---|---|---|---|---|
| F1 | Medium | A launch elsewhere raises the level, and a full idea is then launched at the new level. Its early feeders burn the same but get half the fees (a fifth with two launches first) | `src/parts/Ideas.sol:118-127`, `src/parts/Tide.sol:62-66` (`:64`), `src/parts/Shares.sol:80`, `src/LowTide.sol:70-77` | confirmed (run) | `test_F1_LiftingTheLevelHalvesEarlyFeeders` |
| F2 | Low | `surface` checks the recipe's answer at `LowTide.sol:73`, changes state, then asks the recipe again (`:78`, `Pad.sol:94`) and launches with the new answer. This gets around first-audit fix 8 | `src/LowTide.sol:73-81`, `src/parts/Pad.sol:93-94` | confirmed (run) | `test_F2_TheRecipeIsAskedAgainAfterTheCheck` |
| F3 | Low | `post` can be called again on a posted idea and rewrites `termsOf`. A second way around fix 8. In round 0 it needs no keeper, only a stock that fails `multiplier()` for one block | `src/parts/Ideas.sol:54-56`, `:150-156` (`:152`) | confirmed (run) | `test_F3_APostAgainRewritesTheTerms`, `test_F3_TheSameWithoutAKeeper` |
| F4 | Low | `Pad` refuses only plugins 4 and 37. A recipe can attach Hookit's Velocity Fee (id 24), which lets a sale cost up to 10% instead of 3% | `src/parts/Pad.sol:95-101` | confirmed (run) for `post` accepting it. The fee effect is confirmed (item) on a fork simulation | `test_F4_ARecipeCanAttachAFeePlugin` |
| F5 | Low | The 1.5× cap on the price memory is skipped for lots that start at `TOP`, and capped sales compound. One cheap purchase keeps the next lots of that xStock, for every coin on it, off sale for about 51 h. This undoes first-audit fix 4 for those lots | `src/parts/Clock.sol:91-94`, `:128`, `:134-139` | confirmed (run) for the TOP path. The compounding path is confirmed (item) but not proven here | `test_F5_ASaleFromTheTopIsNotCapped` |
| F6 | Low | A lot that nobody takes down during a halt keeps falling, and the cheap price becomes the shared memory. Most of this is the README's own known item (line 89). What goes beyond it is listed in the finding | `src/parts/Clock.sol:68-72`, `:91-93`, `:115-126`, `:134-139` | confirmed (run) for the Tap case. The Stall/TOP case and the "sleepy lot" are confirmed (item) but not proven here | `test_F6_HaltWithoutACallerSellsLow` |
| F7 | Low | Each list has its own tide, and a recipe can gate on `tx.origin`. A private round sinks to 15.1 and takes creatures that others are feeding in round 0, for a tenth of the price | `src/Rounds.sol:43-47`, `:72-73`, `src/parts/Tide.sol:47-52`, `src/LowTide.sol:78`, `src/parts/Ideas.sol:102-107` | confirmed (run) | `test_F7_APrivateTideTakesACreatureForATenth` |
| F8 | Low | A coin launches while its xStock is paused. The 10-minute wallet limit runs out with no trading | `src/LowTide.sol:70-89`, `src/parts/Pad.sol:28`, `:112` | confirmed (run) for the launch. The 49.2% buy after the pause is confirmed (item) on a fork | `test_F8_ACoinLaunchesWhileItsStockIsHalted` |
| F9 | Low | The burn and the next peak are taken from everything on the idea (`all`), not from the level (`needed`). A full idea launched late burns 20× what the level asks and raises the next level 20× | `src/LowTide.sol:74-77`, `src/parts/Ideas.sol:143-147` (`:145`), `src/parts/Tide.sol:64` | confirmed (run) | `test_F9_ALateLaunchBurnsForAnOldLevel` |
| F10 | Low | `gather` gives its whole gas to `collect`, `fetch` and `forward`. One outside call that burns its gas leaves less than `GAS_TO_MOVE`, so that coin's pocket is never sold | `src/parts/Shares.sol:91-93`, `src/parts/Clock.sol:119` | confirmed (run) | `test_F11_AnAgentThatBurnsItsGasStopsGather` |
| F11 | Low | The same at `Tap`: if the register's and the terminals' `donate` burn their gas, no amount of gas in one block gives the WETH, and stock in Tap can no longer be sold either | `src/Tap.sol:82-103` (`:85`) | confirmed (run) | `test_F12_QuotronsBurningGasStopsTheTap` |
| F12 | Low | `Tap` counts any `donate` that does not revert as given. A pot that returns without pulling leaves the WETH in Tap and the approval open | `src/Tap.sol:82-103` | confirmed (run) | `test_F13_ADonateThatTakesNothingCountsAsGiven` |
| F13 | Info | An idea posted while its stock does not answer `asset()`/`multiplier()` cannot launch once the stock answers again, until its author posts it a second time (another 0.151 SIPHON). With F3's fix applied it could never launch | `src/parts/Stocks.sol:9-23`, `src/parts/Pad.sol:93`, `src/parts/Ideas.sol:152`, `src/LowTide.sol:73` | confirmed (run) | `test_F10_AnIdeaPostedInAnOutageNeedsASecondPost` |
| F14 | Info | The queue of lists has no limit. 52 `add`s push the next list a year out, and `handOver(address(0))` does not undo it | `src/Rounds.sol:43-47` | confirmed (run) | `test_F14_TheQueueOfListsHasNoLimit` |
| F15 | Info | 1 wei of stray ETH makes `surface` revert for a calling contract without `receive` | `src/LowTide.sol:85-88`, `src/parts/Pad.sol:66` | confirmed (run) | `test_F15_OneWeiStopsALauncherWithoutReceive` |
| F16 | Info | A feeder who takes 1 wei back stops a `surface(idea, 0)` by somebody who brings no SIPHON, as often as they like | `src/parts/Ideas.sol:66-71`, `src/LowTide.sol:74-75` | confirmed (run) | `test_F16_OneWeiTakenBackStopsASurfaceWithoutSiphon` |
| F17 | Info | `gather` decodes the `uint256` that `FORWARD.forward` returns. A Fee Forward that returns nothing makes every `gather` revert, and there is no owner to fix it. Today this is only a deployment-mistake risk | `src/parts/Shares.sol:93`, `src/LowTide.sol:61` | confirmed (run) | `test_F17_AForwardThatReturnsNothingStopsEveryGather` |

Further info items, I1–I12, are in section 2.18. Only I1 has a test (`test_I4_APutBeforeARoundBeginsTakesTheSiphon`, kept under that name). The others are **not proven** in this report.

Numbering note: this report's test names follow the numbering of the first version of this write-up. The tests for F10, F11, F12 and F13 are named `test_F11_…`, `test_F12_…`, `test_F13_…` and `test_F10_…`. The Test column gives the exact name for each finding.

---

## 2. Findings

### F1 (Medium): raising the level halves what early feeders get

**Lines.** confirmed (read):
- `Ideas.sol:122-126` measures what is missing against `level(idea.round)` at the moment of the call. No idea and no `put` has a ceiling.
- `Tide.sol:64` sets `top = 2 * taken` after every launch.
- `Shares.sol:80` pays each feeder `kind.fed * mine / on[idea]`.
- `LowTide.sol:72-77` burns a fifth of `all`.

**Steps** (confirmed (run), `test_F1_…`, terms 151 / 15.1 / 30.2):
1. Alice puts 151 on idea 9 (paired with HKT). It is full at level 151.
2. The whale launches idea 10 for 151. 30.2 burns, and `level(0)` becomes **302** (asserted).
3. The whale calls `surface(idea 9, 302)` through `up`. It adds 151 and launches. `on[id] = 302` (asserted).
4. 100,000 HKT are traded and `gather` is called. After 10 days the feeders of coin 9 have brought **599.99 HKT**, and `dueTo(9, alice)` is **299.99 HKT** (logged). Alice burned **30.2** of her 151 (asserted). She would burn the same 30.2 and get all 600 if the idea had come up at 151.

More numbers from the items, not rerun here:
- With two throwaway launches first, an idea with 120 on it comes up with 604, and the early feeders hold **19.9%** (confirmed (item), E1 in [B]).
- E2's variant: 140 of 151 drops from 92.71% to **46.35%**, and with one more launch to **23.17%**. The whale needs 192.4 SIPHON of capital and spends 62.75 (confirmed (item), [B]).
- Without an attacker, somebody in a hurry at level 302 takes half of what the others would have got: **298.01 instead of 596.03 HKT** (confirmed (item), V1 in [B]).

**Who loses what.** The early feeders of a popular idea lose about half of all future fees from that coin, for good, because a creature gets one coin (inferred). On $1,000,000 traded that is about $3,000 of $6,000 (inferred, E1/E2 in [B], from the 0.6% feeder share). Their principal is safe. The attacker pays 302 SIPHON of capital and 60.4 burned, and gets half the fee stream plus all of coin 10 (confirmed (item), [B]).

**Severity.** Medium. E1 and E2 rate it medium, and V1 rates it low ("dilution and not theft"). The code could prevent it, and the README's "Known and intended" list does not mention it (confirmed (read), README lines 74-90). If the authors mean it to work this way, it belongs on that list.

**Smallest fix** (inferred, not run here). Add a field `most` to `Idea`, inside its hash, and revert in `surface` when `all > idea.most` (V1). Fuller fixes were run by the items on patched copies and break tests that expect shares by amount:
- E1: only SIPHON up to the round's bed earns fees. Two `Money.t.sol` tests fail with it.
- E2: measure against `min(level, bed)`. Six tests in Tide, Surface and Money fail with it.

(confirmed (item), [B].)

### F2 (Low): the recipe is asked again after the check

**Lines** (confirmed (read)):
- `LowTide.sol:73` compares `_termsOf(idea)` with `termsOf[id]`.
- `:76` `_rise` and `:77` `_burn` then change state.
- `:78` asks `pairOf` again.
- `:81` `_launch` asks `own` again through `_terms` (`Pad.sol:93-94`).

**Steps** (confirmed (run), `test_F2_…`):
1. The keeper adds round 2 with recipe `TwoFaced`. It answers "this stock, all to holders" while `countOf(2) == 0`, and "BTC, deepen" after that.
2. A week passes. Alice puts 151 on idea 20.
3. Bob calls `surface`, and it does not revert. `kinds[20].pair == btc`, and Fee Forward has **1** recipient, so Quotrons' part is gone (both asserted).

L2 reproduced it on an Ink fork at block 65251336 with the real Hookit: posted with wTSLAx, came up with kBTC (confirmed (item), [B]). LF1 also showed a branch on `PADS.pausedOf(PAD)` that works for every launch, not only the first of a round (confirmed (item), [C]).

**Who loses what.**
- Feeders: 30.2 of 151 SIPHON burned for a coin they did not choose, and the creature is used up.
- Buyers and holders: up to about $13-16 of every $1,000 traded goes elsewhere (inferred, L1 in [B]).
- Quotrons: 0.3% of that coin's volume when the pair is not a stock.
- README properties 7 and 8 break for non-pure recipes.

Round 0's `PaysHolders` is `pure`, so it is not affected (confirmed (item), [B], [C]).

**Severity.** Low: it needs a hostile keeper or the keeper's key. KR1 rated it medium ([C]). Reading the recipe's answers for a week does not reveal it. Only reading its code does.

**Smallest fix** (confirmed (item): KR1 and L2 ran it, and no other project test changed, apart from the gas test described in section 3). Ask `pairOf` and `own` once, before any state changes. Hash that answer, compare it with `termsOf[id]`, and launch with the same values. The code is in [C] M1.

### F3 (Low): an idea can be posted again, which rewrites its terms

**Lines** (confirmed (read)):
- `Ideas.sol:54-56`: `post` calls `_post(idOf(idea), idea)` without an `isPosted` check.
- `Ideas.sol:152`: `termsOf[id] = _termsOf(idea)` runs every time.
- Only `_add` (`:120`) checks `isPosted`.

**Steps, keeper recipe with state** (confirmed (run), `test_F3_APostAgainRewritesTheTerms`):
1. Round 2 uses the `Turns` recipe (burn, then deepen after `turn()`).
2. Alice puts 151 on idea 20. The recipe turns, and `surface` reverts `NotAsPosted`, so fix 8 holds up to this point.
3. The artist calls `post` again, which burns 0.151 SIPHON and is accepted.
4. `surface` now launches (`isUp` asserted), and Alice has **120.8** of 151 free, so **30.2** burned (asserted).

**Steps, round 0, no keeper** (confirmed (run), `test_F3_TheSameWithoutAKeeper`):
1. Alice puts 151 on idea 9 (stockA).
2. `multiplier()` of stockA's asset reverts, mocked here.
3. The artist posts again, and `termsOf` changes (asserted).
4. `surface` launches a coin whose Fee Forward has **1** recipient: nothing for Quotrons on that coin, for good (asserted).

Whether a real xStock ever stops answering is unknown. L1 found that seven wrapped stocks on Ink all answered (confirmed (item), [B]).

**Who loses what.**
- Feeders: a fifth of their SIPHON for a coin with terms they did not feed. If the author is a contract, steps 2-4 fit in one transaction, so feeders get no block to leave (inferred).
- Quotrons: 0.3% of that coin's volume.

**Smallest fix** (confirmed (item), run by SA2 and L1: `Ideas.t.sol` 13/13 and `Audit.t.sol` 10/10 still pass): in `post`, `if (isPosted(id)) revert PostedBefore();`. Read F13 before applying it. This fix makes F13's stranded ideas permanent unless a repost is still allowed while `on[id] == 0`.

### F4 (Low): a recipe can attach a fee plugin

**Lines** (confirmed (read)):
- `Pad.sol:95` checks module bits against `Bits.ALL`.
- `Pad.sol:99-101` refuses only `own[i].moduleId == GATE || == FORWARD_FEES` (4 and 37). Every other Hookit plugin passes.

**Steps:**
1. The keeper adds a round whose recipe `Dearer` returns `PaysHolders`' split plus `Plugin(24, 0, …)` (Velocity Fee, 7% tier). confirmed (run), `test_F4_…`.
2. `post` is accepted, with no `NotUpToTheRecipe`. confirmed (run), `test_F4_…`.
3. On Ink, KR1's `previewLaunch` with the live hook answered `maxTotalFeeBps` = **1000** with module 24, against 300 without it (confirmed (item), [C]).
4. KR2's `eth_simulateV1` launch with the real LaunchpadsV3 (confirmed (item), [C]):
   - the coin came up with plugins `[4, 37, 24]`;
   - a late small seller got **0.172276 ETH** instead of **0.177078 ETH**, which is **2.71%** less.

The stand-in rail refuses every plugin except 4, 32 and 37 (`test/stand/Hookit.sol:315-327`, per [C]), so the launch itself cannot be shown on the stand-ins.

**Is the plugin inside the posted hash?** inferred (read): yes. `_termsOf` (`LowTide.sol:101-104`) hashes `abi.encode(pair, _terms(...))`, and `_terms` returns `abi.encode(HookConfig(1, BASE | modules, 0, plugins))` with the recipe's plugins in it (`Pad.sol:96-103`). So the plugin is visible in the posted terms. The harm comes from `Pad` allowing it.

**Who loses what.** Sellers pay up to 7% more per sale. The surcharge goes into the coin's pot, not to the keeper (inferred, KR1 in [C]).

**Severity.** Low, because it needs a hostile keeper. KR2 rated it medium because its simulation shows real money lost.

**Smallest fix** (confirmed (item), KR1: its test then reverts as it should, and no other test changes): in `Pad.sol:100`, allow only the plugins a recipe may add, `if (own[i].moduleId != 32) revert NotUpToTheRecipe();`.

### F5 (Low): the 1.5× cap on the price memory does not hold for lots from `TOP`, and capped sales compound

**Lines** (confirmed (read)):
- `Clock.sol:91-94`: `counts = 3 * start / (2 * ABOVE)`, then `_learn(goods, amount, start == TOP || price < counts ? price : counts)`. A lot from `TOP` is learned uncapped.
- `:128`: a lot that was not from `TOP` and ran out goes up again at `TOP`.
- `:134-139`: the next start is `ABOVE × memory`, clamped to `TOP`.
- `lastSale` is keyed by the goods, so it is shared by every coin on that xStock.

**Steps, path A** (confirmed (run), `test_F5_…`):
1. Hookit has no HKT price, so there is no memory. Mallory and Bob each launch a coin on stockA (9 and 10).
2. Stock worth 2 HKT goes into coin 9's pocket. `gather` puts it up at `TOP`.
3. Mallory waits until the price is ≤ 2,050 HKT and buys for **2,034.505 HKT** (logged). If Mallory is the coin's only feeder and author, the net cost after the 7/11 that comes back is **739.82 HKT** (logged).
4. 1 stockA in coin 10's pocket is put up at **4,069×** its worth (logged; asserted > 1,000×). At 36 h − 1 s it is still at **508×** (logged; asserted > 100×).
5. At 36 h it goes off sale unsold (`priceOf == 0`). The next `gather` restarts it at `TOP` (both asserted).

Items report 51-52 h until such a lot reaches its worth, instead of 24 h (confirmed (item), LF2 in [C], E2 in [B]).

**Path C, compounding, not proven here.** Two capped purchases of dust lots in one block make the memory **2.25×**. The next lot then starts at 9× its worth and is still at 1.125× at 36 h − 1 s (confirmed (item), AU1 in [A], LF1 in [C], E2 in [B]). The net cost was about 1,821 HKT ($12.40) in E2's setup, and about 3,031 HKT overpaid in LF1's (confirmed (item)).

**Who loses what.** Time, not goods (confirmed (item), all of AU1, E1, E2, LF1, LF2). The feeders (6/11), the author (1/11) and Fire (4/11, which burns SIPHON) of every coin on that xStock wait about 51 h instead of about 32 h each time. It can be repeated about 14 times a month, roughly $175 per stock (inferred, E2 in [B]). The false memory also survives launches since fix 5 (inferred, LF1 and LF2). AU2 in [A] judged one sale at a time and found only a delay. On loss, all items agree.

**Smallest fix** (inferred, not run here). In `buy`, cap the learned price against the remembered price (`last.price * amount / last.amount`), not against `start`, including lots from `TOP`. Allow at most one rise per `OPEN` (AU1 and E1; E1 ran a variant). E1 warns that this must come with F6's part (b), or one sleepy lot sells large lots at 49.8% three times in a row (confirmed (item), [B]).

### F6 (Low): a cheap sale after a halt becomes the shared memory

**What the README already says** (confirmed (read)):
- README line 89, "Known and intended": "A halted lot only comes down if somebody calls `gather` or `putUp` during the halt."
- README line 64, rule 10: "A lot never sells under half of its last price, except on the way down from the very top."

**Lines** (confirmed (read)):
- `Clock.sol:68-72`: the price keeps falling during a halt.
- `:115-126`: the lot comes down only inside `_putUp`.
- `:91-93`: the sale after the halt is learned.
- `:134-139`: the next start comes from that price.

**Case 1, Tap, slow lot** (confirmed (run), `test_F6_…`):
1. 1 stockA in Tap is bought at 17 h for **p1 = 0.07629 WETH**. The next 1 stockA starts at **0.30518 WETH**.
2. The stock is paused for 35 h, and nobody calls `putUp`.
3. Right after the pause the price is **0.041326 WETH = 0.54 × p1** (asserted below p1 and above p1/2), and that is what a buyer pays and what is learned.

This is exactly README line 89, and rule 10 holds (0.54 > 0.5). **This case is documented behaviour**, and I list it only because of what case 2 adds.

**Case 2, Stall, a lot from the top, then other coins** (confirmed (item), AU1 in [A]; not proven here):
1. Coin 9's lot of 10 stock (worth 173,238 HKT) is falling from `TOP`. It is paused for 6 h with no caller and sells after the pause for 5,404 HKT, **3%** of its worth.
2. That price is learned. Coin 10, on the same stock, then sells five lots worth **866,190 HKT** for about **283,000 HKT**.

The first sale is rule 10's exception. **What goes beyond the README:** its line 89 speaks of "a halted lot", but the loss spreads through the shared memory (README line 83) to *other* coins on the stock that were never halted. Their lots then sell far under half of the last honest price, which is exactly what rule 10 promises against for lots that are not from the top (inferred).

**Case 3, "one sleepy lot", no halt at all** (confirmed (item), E1 `test_3_OneSleepyLot` in [B]; not proven here):
1. A lot worth 16,100 HKT goes unbought for three hours after it reaches its worth. The whale buys it for 2,003 HKT, and the memory becomes an eighth of the worth.
2. The whale then buys coin 10's lot of 58 stock (worth 1,004,782 HKT) for 499,949 (49.8%), and the next lot for 74.6%.

The makers of coin 10 and Fire lose **759,693 HKT** (about $5,100 at E1's price). This is not covered by README line 89, because there was no halt.

**Who loses what.** The feeders, author and Fire of every coin on the stock lose the difference. The buyer gains it. How often xStocks pause, and whether bots will be watching, is unknown.

**Smallest fix** (inferred for (a); confirmed (item) by E1 for (a)+(b)): (a) never let one sale lower the memory below half of what it was, and (b) call `_ask(pair)` in `Stall._sell` before `_putUp`. With (b), four `Stall.t.sol` tests fail and need to be rewritten: `test_StockIsSoldForHkt`, `test_OldPricesDoNotCount`, `test_WhatComesLaterWaitsOrStartsOver`, `test_WhoeverDoesNotPayGetsNothing` (confirmed (item), [B]).

### F7 (Low): a private round takes creatures for a tenth

**Lines** (confirmed (read)):
- `Rounds.sol:72-73` accepts any code as a recipe: `require(address(recipe).code.length != 0 && subjects.length != 0)`.
- `Tide.sol:47-52`: each round has its own water, and a round with `count == 0` asks `FIRST`.
- `LowTide.sol:78`: `pairOf` may name any pair, including one on round 0's list, behind a made-up subject.
- `Ideas.sol:102-107`: `HasOne` stops every other idea for that creature.

**Steps** (confirmed (run), `test_F7_…`):
1. The keeper, or a thief with the key, adds a list with subject `0xd1` and recipe `Mine(thief, stockB)`, which requires `tx.origin == thief`. After 7 days Alice cannot even post in that round (asserted revert).
2. The thief launches once for **151**.
3. The crowd launches in round 0 every 4 days, 8 times, so round 0 stays at **151** (logged). Three days later the private round is at **15.1** (asserted).
4. Alice puts 150 on creature 50 in round 0. The thief launches creature 50 in the private round for **15.1** (asserted), burning about 3.02 plus the 0.151 post.
5. Alice's next `put` reverts `HasOne` (asserted). Her 150 are free (asserted).

KR1 also ran ten private lists: **all 151 creatures for 750.6 SIPHON burned in 110 days** (confirmed (item), [C]).

**Who loses what.** Whoever worked for a creature loses it for good. No SIPHON on ideas is lost. The thief becomes the only feeder and author of those coins, so they get 7/11 of the 1.1% (inferred). One limit: anybody who posts, fills and launches in one transaction cannot be beaten this way (inferred, KR1).

**Smallest fix** (confirmed (item), KR1: the hostile recipes of F2, F4 and F7 can no longer be added). In `Rounds._add`, accept only the codehashes of `PaysHolders` and `BuysCreatures`. (`subjects.length != 0` is already required at `Rounds.sol:73`, confirmed (read).) The cost: no third recipe ever. `test_8_ARecipeCannotChangeItsMind` and `test_ARecipeCannotTakeWhatIsNotItsOwn` then fail at `add` and need rewriting (confirmed (item), [C]). KR2 proposed a design change instead: start a new round at the highest live level rather than `FIRST` (inferred).

### F8 (Low): a coin launches while its stock is paused

**Lines** (confirmed (read)): nothing in `surface` (`LowTide.sol:70-89`) checks whether the pair can move. The wallet limit `CALM = 10 minutes` (`Pad.sol:28`) runs from the launch.

**Steps:**
1. Alice puts 151 on idea 9 (stockA). confirmed (run), `test_F8_…`.
2. stockA is paused, and Bob calls `surface`. confirmed (run).
3. The coin comes up (`isUp` asserted) and 30.2 burns. confirmed (run).
4. L2 repeated it on an Ink fork with the real wTSLAx paused by its real pauser. After the pause, one wallet bought **49.2%** of all coins for about $25,000, where the limit was meant to keep one wallet under 4% (confirmed (item), [B]).

**Who loses what.**
- Feeders: the burned fifth, on a coin that cannot trade, and the creature for good if the stock never comes back.
- Later buyers: they face one holder with half the coins.

How often Backed pauses is unknown.

**Smallest fix** (confirmed (item), L2). After line 78, `if (!Sending.send(pair, address(this), 0)) revert Halted();`. The real wrapper checks its pause on a 0 transfer. The cost: a pair that refuses 0-transfers can never launch.

### F9 (Low): a late launch burns for everything on the idea

**Lines** (confirmed (read)):
- `LowTide.sol:76-77`: `_rise(idea.round, all)` and `_burn(id, all)`.
- `Ideas.sol:145`: `burned = all * BURNS / EACH`.
- `Tide.sol:64`: `top = 2 * taken`.

**Steps** (confirmed (run), `test_F9_…`):
1. Bob launches the first coin at 151, and the level is 302.
2. Alice puts 302 on idea 10.
3. After 38 days the level is **15.1** (asserted).
4. Mallory, with no SIPHON of her own, calls `surface(idea 10, 0)`. **60.4** of Alice's SIPHON burns where 3.02 was asked (asserted).
5. The next level is **604** (asserted within 0.1%), not 30.2.

V1 showed the case feeders cannot avoid (confirmed (item), [B]): an idea that could not launch because its stock had no fresh Hookit price.
- Weekend case: 60.4 burned instead of 30.2.
- Month case: 30.2 instead of 3.02.

**Who loses what.** The feeders of the late idea lose the extra burn: **57.38** SIPHON in the test (60.4 − 3.02). Everybody in the round faces a level 20× higher for three days. README line 79 calls this "a little more than needed". It can be 20×.

**Severity.** Low, settled: V1 rated it low, and L2 and V2 rated it info (intended). Voluntarily parking SIPHON at a peak is info. The stale-price case costs feeders money the code could prevent.

**Smallest fix** (confirmed (item), V1 on a copy: its two tests pass, and 12 of 13 `Surface.t.sol` tests pass; the one that fails records the old behaviour). `_burn(id, all, needed)` with `burned = needed * BURNS / EACH`, and `_rise(round, needed)` (the latter inferred, not run).

### F10 (Low): an outside call that burns its gas stops `gather` for that coin

**Lines** (confirmed (read)): `Shares.sol:91-93` calls `collect`, `fetch` and `forward` in `try` without a gas limit. Then `Clock.sol:119` requires `gasleft() >= GAS_TO_MOVE` (400,000).

**Steps:**
1. Alice's stockA coin is traded. The agent's code is replaced with `INVALID` (0xfe), so every call to it burns all the gas it gets. confirmed (run), `test_F11_…`.
2. `gather` with **16,777,216** gas fails (asserted). confirmed (run).
3. OC2 measured the least gas that works on the stand-in: **29,931,396**. An Ink block holds 30,000,000 (confirmed (item), [C]).

The real agent calls the escrow and the buyback vault with all its gas (confirmed (item), OC2 read). Whether those can start burning gas is unknown.

**Who loses what.** The feeders, author and Fire of that coin: everything in its pocket and everything that arrives later stays unsold. `claim`, `takeBack` and other coins are unaffected (confirmed (item), OC2).

**Smallest fix** (confirmed (item), OC2 on a scratch copy: the Tap, Audit, Money and Stall suites pass). `collect{gas: 3_000_000}()`, `fetch{gas: 1_000_000}(…)`, `forward{gas: 3_000_000}(…)`. Whether these caps cover the real calls is unknown.

### F11 (Low): Quotrons burning gas stops the Tap

**Lines** (confirmed (read)): `Tap.sol:82-103`. `_give` requires 1,000,000 gas (`:85`), then calls `BUILDERS.donate` and `TERMINALS.donate` in `try` with all its gas. `Tap.sol:28` says "nobody can make it fail on purpose by sending too little".

**Steps:**
1. Tap is enrolled, so `code != 0` (asserted). confirmed (run), `test_F12_…`.
2. Both `donate` targets burn all their gas (0xfe). confirmed (run).
3. `putUp(WETH)` with **30,000,000** gas, a whole Ink block, fails (asserted). The 1 WETH stays in Tap (asserted). confirmed (run).
4. OC2's numbers (confirmed (item), [C]):
   - with only the register burning, **6,649,902** gas is needed;
   - with both burning, **117,152,831**.

`Tap._paid` calls `_give` on every purchase, so stock in Tap can no longer be sold either (inferred, read at `Tap.sol:77-80`).

**Who loses what.** Quotrons' 0.3% of stock-coin trades, and the README's promise "if neither takes the WETH, it goes to Siphons" (README line 72) fails. Whether the real Quotrons contracts can do this is unknown, because their addresses were not found.

**Smallest fix** (confirmed (item), OC2 on a scratch copy; `test_NobodyCanStarveIt` still passes). `GAS_TO_GIVE = 1_500_000`, and `donate{gas: 600_000}` for both calls.

### F12 (Low): a `donate` that takes nothing counts as given

**Lines** (confirmed (read)): `Tap.sol:88-97`. After `donate` succeeds, nothing checks that the WETH left, and the approval is not reset.

**Steps** (confirmed (run), `test_F13_…`):
1. The terminals' code is replaced with `function donate(uint256) external {}`.
2. 1 WETH goes to Tap, and `putUp(WETH)` is called twice.
3. Tap still holds **1 WETH**, the booth got **0**, and the allowance to the terminals is still **1 WETH** (all asserted).

**Who loses what.** Quotrons' share stays stuck in Tap while the condition lasts. The booth never gets its fallback. A later version of the pot can still pull the approved amount (inferred).

**Smallest fix** (inferred, not run). Compare Tap's WETH balance before and after `donate`. If less than `amount` left, set the approval to 0 and send the rest to `INSTEAD`.

### F13 (Info): an idea posted during a stock outage needs a second post

**Lines** (confirmed (read)):
- `Stocks.sol:9-23` asks `asset()` and `multiplier()` live.
- `Pad.sol:93` uses the answer for `forwarded`.
- `Ideas.sol:152` writes it into `termsOf`.
- `LowTide.sol:73` compares.

**Steps** (confirmed (run), `test_F10_…`):
1. stockB's `asset()` reverts (mocked), and Alice puts 151 on idea 11. It is posted with the hash of "not a stock".
2. The stock answers again, and `surface` reverts `NotAsPosted` (asserted).
3. The artist posts again for another 0.151 SIPHON, and the idea launches (`isUp` asserted).

**Correction of the first version of this report.** It said such ideas are stranded "for good". That is wrong on this commit. The repost of F3 repairs them. OC2's test in [C] showed only the first revert.

**Interaction with F3** (inferred). After F3's fix (no second post), these ideas could never launch. Feeders keep their SIPHON, but the creature's idea is dead. Apply F3's fix only together with the fix here.

**Who loses what.** The author pays 0.151 SIPHON again. If the answer stays changed, coins posted during the outage pay Quotrons nothing for good (`test_F3_TheSameWithoutAKeeper` shows 1 recipient). Only Backed can cause this (inferred, OC2). OC1 and OC2 rated it low, and KR1 and LF2 info. I settle on info because, on this commit, nothing is lost beyond 0.151 SIPHON.

**Smallest fix** (inferred, not run). Record the `isStock` answer at post (`wasStock[id]`), and use it at launch (OC2). Or allow a repost only while `on[id] == 0`.

### F14 (Info): the queue of lists has no limit

**Lines** (confirmed (read)): `Rounds.sol:45-46`: `begins = max(now, last) + NOTICE`. Nothing limits the queue.

**Steps** (confirmed (run), `test_F14_…`):
1. The keeper adds 52 lists in a row.
2. The keeper calls `handOver(address(0))`.
3. The last queued list begins **364 days** after now (logged; asserted ≥ 52 weeks).

KR1 ran 520 `add`s (78.7M gas), which pushed an honest list **3,640 days** out (confirmed (item), [C]).

**Who loses what.** No money. Whoever wanted a later honest list waits. It matters if the key was used once and recovered (KR1). KR1 rated it low, and KR2 and LF1 info.

**Smallest fix, and what it breaks.** KR1's `require(last <= block.timestamp + NOTICE);` after line 45 makes the third `add` in a row revert. It therefore **breaks `test/Audit.t.sol::test_7_ListsOpenAWeekApart`**, the regression test of first-audit fix 7, and `test_ARecipeCannotTakeWhatIsNotItsOwn`. This is stated in [C] and reproduced by the reviewer. Both tests must be rewritten to wait between adds. An alternative that keeps a short queue is to allow at most, say, four lists that have not begun (inferred, not run).

### F15 (Info): 1 wei blocks a launcher contract without `receive`

**Lines** (confirmed (read)): `LowTide.sol:85-88` returns `address(this).balance` to the caller and requires success. Anybody can send ETH (`Pad.sol:66`).

**Steps** (confirmed (run), `test_F15_…`):
1. Alice fills idea 9.
2. Mallory sends 1 wei to `LowTide`.
3. A contract without `receive` calls `surface` with exactly the fee. It reverts (asserted).

**Who loses what.** The caller loses gas, and possibly a race. No SIPHON is lost. Ordinary wallets are unaffected (inferred).

**Smallest fix** (inferred, L2 in [B]). Record `had = address(this).balance - msg.value` at the start, and at the end `require(sent || change <= had)`.

### F16 (Info): 1 wei taken back stops a launch by somebody without SIPHON

**Lines** (confirmed (read)): `Ideas.sol:66-71` (`takeBack` at any time), `LowTide.sol:74-75` (`TooDeep(needed - all)`).

**Steps** (confirmed (run), `test_F16_…`):
1. Alice has 150 and Mallory 1 on idea 9.
2. Mallory takes back 1 wei.
3. Bob's `surface(idea, 0)` reverts **`TooDeep(1)`** (asserted).

[A] reports SA2 repeating this 3 times, with Mallory ending with all her SIPHON (confirmed (item)).

**Who loses what.** Callers lose gas, and nobody loses SIPHON. Whether transactions can be ordered ahead on Ink is unknown.

**Fix.** None in the contract without changing "take back at any time" (inferred). The site should pass a small `amount` with an allowance as a ceiling.

### F17 (Info): a Fee Forward that returns nothing stops every `gather`

**Lines** (confirmed (read)):
- `Shares.sol:93`: `try FORWARD.forward(kind.coin) returns (uint256) {} catch {}`. If the return data does not decode, the revert is in the caller and is not caught.
- `FORWARD` is set once in the constructor (`LowTide.sol:61`).

**Steps** (confirmed (run), `test_F17_…`): after trading, Fee Forward's code is replaced with a contract whose fallback returns nothing, and `gather(9)` reverts (asserted).

**Who loses what.** If deployed with a wrong address, all income of all coins stays unsold, and there is no owner to fix it. The verified FeeForwardPlugin on Ink returns `uint256` (confirmed (item), OC1 in [C]), so this is a deployment-mistake risk only.

**Fix** (inferred). `require(address(ink.forward).code.length != 0)` in the constructor, and a low-level call instead of `returns (uint256)`.

### 2.18 Info items

- **I1. A `put` before a round begins takes the SIPHON; a `put` on a full idea takes nothing.** confirmed (run), `test_I4_APutBeforeARoundBeginsTakesTheSiphon`.
  - A round added now begins in 7 days. Alice's `put` of 100 on an idea of it takes all **100** (`on[id] == 100e18` asserted).
  - Bob's `put` of 10 on a full idea takes **0**, does not revert, and he keeps his 10 (asserted).

  *Correction of the first version*, which said the first case "takes nothing". Lines: `Tide.sol:49`, `:70` (before its first coin a round's level is 151), `Ideas.sol:122-127`, `LowTide.sol:71` (only `surface` checks the beginning). Mallory can fill a popular idea during the week of notice and take it back just before it begins (confirmed (item), V1 in [B]). Fix (inferred): `put` reverts if `amount != 0` and nothing is taken.
- **I2. An open `amount` in `surface` pays for whatever others did first.** Carol's `surface(idea, max)` put in 152 instead of 1 (confirmed (item), L1 and V1 in [B]). No contract fix: the site should send the exact amount missing. Not proven here.
- **I3. `bed = min(taken, EACH)` works both ways** (`Tide.sol:64`). Once the level has sunk, four hurried launches leave it at 151 a week later instead of 15.1. One quiet launch at 75.5 makes every later coin burn 15.1 instead of 30.2 (confirmed (item), V1 and V2 in [B]). This contradicts the NatSpec at `Tide.sol:8-10`. Not proven here.
- **I4. Holding the level up** costs about a fifth of what the crowd has, per launch: 10 launches in 30 days, about 302 SIPHON (confirmed (item), four items in [B]). This is the auction working. Not proven here.
- **I5. The Hookit hook is not in the hash** (`hookId` 0 means Hookit's default, which was 12 on chain, confirmed (item), [B]). This is trust in Hookit, so it is out of scope unless the authors pin it. Not proven here.
- **I6. First-block buying.** 1 signer gets 3.73%, 10 signers 27.9-28.0%, 25 signers **49.2%** (confirmed (item), fork runs by L1 and L2 in [B]). The README names the risk without numbers. Not proven here.
- **I7. SIPHON pool squeeze.** The pool held about 907-919 SIPHON, so 151 is a sixth of it (inferred, calculated, E1 and E2 in [B]). Not proven here.
- **I8. A copy of a nearly full idea** for the same creature can be launched by anyone with 151, which kills the original (`HasOne`). The copier's cost is **30.351** SIPHON (30.2 burned plus the 0.151 post, confirmed (item), E2 in [B]). Not proven here.
- **I9. Donating as much again as an open lot restarts it at 4× the memory** (`Clock.sol:127-129`). Bounded and documented in the NatSpec (`Clock.sol:112-114`). AU2 rated it low and AU1 info (confirmed (item), [A]). Not proven here.
- **I10. Unchecked narrowing** `uint120(amount)`, `uint96(price)` at `Clock.sol:103` and `:129`. With 2^120+5 units the lot holds 5 (confirmed (item), AU1 in [A]). No real stock is near that. Not proven here.
- **I11. Ferry** passes `atLeast = 0` and min-out 1 (`Ferry.sol:34`, `:47-49`). Only the caller's own `atLeast` protects them, and leftovers go to the next caller (inferred, [A]). Not proven here.
- **I12. Smaller items** (all from [A] and [C], none proven here):
  - rounding dust and SIPHON sent in directly stay in `LowTide`;
  - gifts to a pocket that are not its pair stay there;
  - `FORWARD` is immutable while Hookit plugins can have successors;
  - Hookit module ids and `Rules` are hard-coded;
  - if `mcapQuoteFor` could return 0, a 0 price would count as memory (unknown);
  - gas floors of 400k in `_putUp` and 1M in `Tap._give` were not measured against the real tokens (unknown).

---

## 3. The eight fixes of the first audit

The fix descriptions are from `audits/README.md` (confirmed (read)).

| Fix | What was fixed | Holds? |
|---|---|---|
| 1 (high) | `buy` takes a least amount (`atLeast`) | **Holds.** `Clock.sol:88` reverts `HoldsLess` (confirmed (read)). `test_1` passes per LF1 and LF2 (confirmed (item), [C]) |
| 2 (medium) | A halted lot comes down when somebody calls during the halt, with a gas floor against fake halts | **Holds as described.** Without a caller the lot keeps falling: README line 89, and F6 case 1 (confirmed (run)). LF1 swept `gather` from 380k to 2M gas and got 0 fake take-downs (confirmed (item), [C]). The spread through shared memory (F6 cases 2 and 3) is not covered |
| 3 (low) | The pocket fetches what the agent parked | **Holds on the stand-in** (confirmed (item), LF1 and LF2). Against the real agent: unknown (LF1) or inferred fine (LF2). F10 adds a way for the agent to stop `gather` by burning gas |
| 4 (low) | One sale raises the memory by half at most | **Does not hold for lots from `TOP`**, and capped sales compound: F5 (confirmed (run) for `TOP`) |
| 5 (low) | A sale of the last seven days counts more than Hookit's launch price | **Holds.** Side effect: a manipulated memory (F5) now also survives launches (inferred, LF1 and LF2) |
| 6 (low) | Auctions work after 2106 (`uint40`) | **Holds** (confirmed (item), LF1 and LF2) |
| 7 (low) | Each list begins at least a week after the one before | **Holds for spacing.** But the queue has no limit (F14), and each list is its own tide (F7, confirmed (run)) |
| 8 (low) | Terms are written at post and nothing else launches | **Does not hold.** It holds only between transactions. It fails inside one `surface` (F2, confirmed (run)) and through a second `post` (F3, confirmed (run)) |

**Project test suite.** `low-tide/test` at `0d3b0fb` holds **134** test and invariant functions (confirmed (read), by counting: Audit 10, Books 3, Cheats 9, Ferry 4, Fire 5, Ideas 13, Life 1, Money 11, Open 8, Record 1, Review4 3, Rounds 16, Stall 14, Surface 13, Tap 7, Tide 16). README line 94 also says 134.
- [C] reports that KR1 ran "all 132": 131 passed, and `test_AskingTheDoorIsCheap` failed on gas (5,317 ≥ 5,000). The difference of two is not explained in [C], and which two tests KR1 did not run is **unknown**. My inference is that they were the two long single-test files, Life and Record.
- The gas failure itself is confirmed (item) by L1, L2 and KR1, and put down to a newer forge (inferred).
- LF1 and LF2 each ran `test/Audit.t.sol`: **10/10 pass** (confirmed (item), [C]). I did not re-run the project suite. On this machine, compiling all of it at once was killed for memory, which says nothing about the code.

---

## 4. What was tried without result, by area

From [A], [B] and [C]. Each item is what an agent reported trying that did not give a finding. The labels are the agents' own.

**SIPHON accounting** ([A], SA1 and SA2):
- taking SIPHON twice through any mix of `move` and `takeBack`, before or after up (fuzzed, 256 runs, confirmed (item));
- inflating `onBy` by moving onto the same idea;
- putting on an idea that is up;
- flash-loan launch and take-back in the same second (`freeOf` is 0 while `upAt == block.timestamp`, confirmed (item));
- underflow in `freeOf`;
- locking a losing idea's SIPHON;
- re-entering through SIPHON or the ETH refund;
- posting or putting in another's name (`NotYours`);
- overflow or division by zero in `freeOf`, `_burn`, `level` (inferred);
- making a caller pay more than `amount`.

**HKT payouts** ([A], HP1 and HP2):
- a repeat claim returns 0;
- a third party cannot get maker HKT;
- delayed or failed collection converges;
- `Everybody` balances do not change weights;
- the vesting curve `t³(4T−3t)` was checked at all 864,001 integer seconds and never decreases (confirmed (item));
- receipts 176 + 177 gave the feeder 30 + 30 + 132, the author 32 and Fire 129 in two tests with different claim timings (confirmed (item)).

Slither was not available (HP1).

**Auctions** ([A], [B], [C]):
- paying for a lot and getting less (`atLeast`, `most`);
- goods without paying;
- re-entry from `onGoods` (`Busy`);
- pushing the memory low with small sales (`COUNTS_FROM`);
- dust to block a lot;
- adding cheaply to a fallen lot (it waits until 2×);
- a fake halt by gas (LF1, 380k-2M gas in steps of 1,000, 0 take-downs; LF1 did not check that each call succeeded);
- starving `Tap._give` from the caller's side;
- overflow in `_startOf`;
- `uint40` timestamps;
- `_ask` units;
- wash trading (loses at least about 1%, E1 and E2);
- selling cheap to oneself;
- buying one's own lots at a loss for others.

**Launch** ([B]):
- starving the `try` in `_ask` or `isStock` of gas (0 of 679 stand-in and 0 of 100 fork launches skipped it, L1; 2,119 stand-in and 96 fork launches, L2, confirmed (item));
- a stale or moved price for a cheap start;
- hash collisions (`abi.encode` over typed fields);
- calling Hookit directly (`LaunchpadPaused`), or from inside a launch (`Reentrant`);
- a second `surface` from the ETH refund (`Busy`);
- a recipe that adds a second gate or Fee Forward (refused);
- a pair Hookit refuses (the whole call reverts);
- setting up the coin's pool first (`NotPrepared`, inferred);
- more than the wallet limit with one signer (confirmed on fork, L2).

**Level** ([B], V1 and V2):
- raising the level by sending SIPHON or by overfilling;
- pushing it down other than by time;
- rounding to 0;
- `begins` in the past or future;
- underflow before `begins`;
- a step at a halving boundary;
- `move` in the same second;
- launching below the level by pre-filling.

V1 compared the code with a model written from the README over 5,000 random runs of 30 launches and found no difference (confirmed (item)). No overflow for any `taken` below 2^128 (fuzz, V2).

**Economics** ([B], E1 and E2):
- many wallets for shares (linear);
- leaving just before a launch;
- pouring goods into a cheap lot;
- restarting lots with dust (logarithmic cost, delay only);
- a memory high enough to start lots at 1e27 (harmless);
- blocking ideas by parking SIPHON;
- crashing HKT;
- pushing the level to 2,416 (burns 936, over in three days).

**Keeper and rounds** ([C], KR1 and KR2):
- taking others' SIPHON through a hostile round;
- re-entering from a recipe (`staticcall`);
- launching on the launchpad while it is open (LaunchpadsV3 refuses a launch inside a launch, confirmed in KR2's simulation);
- getting the 0.7% through the module word (bits outside `Bits.ALL`);
- Fee Forward under a second id (Hookit refuses duplicates, inferred);
- paying the coin's part to the thief with NFT plugins (32 and 38 take only listed collections; 45, 46, 49 and 50 unknown);
- a hostile token as pair (`setQuoteAllowed` is `onlyOwner`, inferred);
- stopping round 0 by adding lists;
- Evolve (28) to raise the fee (refused);
- flipping the pair between transactions (caught by `NotAsPosted`, project `test_8`).

`forge test --fork` was blocked by the sandbox, so KR2 used `eth_simulateV1`.

**Outside contracts** ([C], OC1 and OC2):
- starving `isStock` at `surface` or `post`;
- starving `mcapQuoteFor(HKT)` in `_ask` (it would need more than about 2.5M gas);
- starving the `try` calls in `gather` from the caller's side (Fee Forward keeps a failed payment owed, `PAY_GAS` = 600,000, confirmed (item));
- splits or multiplier changes upsetting the memory (coins pair with the ERC-4626 wrapper);
- a hostile `goods` at `Tap.putUp`;
- `launchFee` changing within a transaction;
- changing Fee Forward recipients (controller `0xdEaD`, confirmed (item));
- a sanctioned buyer or one who refuses ETH (only that buy reverts);
- squatting Tap's place in Quotrons' register (not possible on the stand-in; on the real register unknown).

SIPHON can always be taken back and shared HKT claimed, with every outside contract replaced by `0xfe` (confirmed (item), OC1 `test_TakeBackNeedsNothingOutside`, OC2 `test_4_TakingBackAndClaimingNeedNobody`).

**Last fixes** ([C], LF1 and LF2):
- getting around `atLeast` through Ferry (`NotWorthIt` protects the caller, inferred);
- using the take-down to reset a cheap lot (needs a real pause);
- `Pocket.fetch` to elsewhere (only BODY, pays the pocket);
- `Rounds` beginning earlier than a week after the previous list;
- `uint40` overflow and overflow in `dueTo` or `takeBack`.

**Unknown overall:**
- whether the real SIPHON and HKT are plain ERC-20s;
- whether wrapped stocks change their `asset()`/`multiplier()` answers;
- how often xStocks pause;
- transaction ordering on Ink;
- gas used by the real tokens and Quotrons;
- the addresses and behaviour of the real Quotrons contracts;
- whether bots will be running.

Every test in this report and in the items ran only against the stand-ins, unless a fork or simulation is named.

---

## Appendix A. The complete test file

Save as `low-tide/test/Writeup.t.sol` at commit `0d3b0fb`. Run with `forge test --match-path test/Writeup.t.sol -vv`. Result on the commit (confirmed (run)): `19 passed; 0 failed`. Logged values: F1 fed 599.999…, alice 299.999…; F5 paid 2034.505…, net 739.820…, start 4069× worth, 508× at 36 h − 1 s; F6 p1 0.0762939…, next start 0.3051757…, after the halt 0.0413258…; F7 round 0 level 151; F14 364 days.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.26;

// Save as low-tide/test/Writeup.t.sol at commit 0d3b0fb. Run: forge test --match-path test/Writeup.t.sol -vv
// Every test PASSES on the commit: each one asserts the faulty behaviour, so it shows the finding.
// After a fix, the test of that finding must FAIL (invert its last assertion to keep it as a regression test).

import {Bits} from "../src/recipes/Bits.sol";
import {PaysHolders} from "../src/recipes/PaysHolders.sol";
import {IRecipe} from "../src/interfaces/Recipe.sol";
import {Plugin} from "../src/interfaces/Hookit.sol";
import {Idea} from "../src/parts/Idea.sol";
import {Ideas} from "../src/parts/Ideas.sol";
import {LowTide} from "../src/LowTide.sol";
import {Sea} from "./Sea.sol";
import {StandStock} from "./stand/Hookit.sol";

/// F2: answers honestly until the round has its first coin, which happens inside surface, after the check.
contract TwoFaced is IRecipe {
    LowTide private immutable BODY;
    address private immutable OTHER;

    constructor(LowTide body, address other) {
        (BODY, OTHER) = (body, other);
    }

    function pairOf(address subject) external view returns (address) {
        return BODY.countOf(2) == 0 ? subject : OTHER;
    }

    function own(address, uint256 left) external view returns (uint256 modules, Plugin[] memory plugins) {
        return (BODY.countOf(2) == 0 ? Bits.holders(left, 1 hours) : Bits.deepen(left), plugins);
    }
}

/// F3: a recipe with state, like the audit's Turncoat.
contract Turns is IRecipe {
    bool private _turned;

    function turn() external {
        _turned = true;
    }

    function pairOf(address subject) external pure returns (address) {
        return subject;
    }

    function own(address, uint256 left) external view returns (uint256 modules, Plugin[] memory plugins) {
        return (_turned ? Bits.deepen(left) : Bits.burn(left), plugins);
    }
}

/// F4: PaysHolders plus Hookit's Velocity Fee plugin (id 24).
contract Dearer is IRecipe {
    function pairOf(address subject) external pure returns (address) {
        return subject;
    }

    function own(address, uint256 left) external pure returns (uint256 modules, Plugin[] memory plugins) {
        plugins = new Plugin[](1);
        plugins[0] = Plugin(24, 0, abi.encode(uint32(1 days), uint16(0), uint16(100), uint16(700), uint16(0)));
        return (Bits.holders(3_500, 1 hours) | Bits.burn(500) | Bits.deepen(left - 4_000), plugins);
    }
}

/// F7: a round only one person can use.
contract Mine is IRecipe {
    address private immutable ME;
    address private immutable PAIR;

    constructor(address me, address pair) {
        (ME, PAIR) = (me, pair);
    }

    function pairOf(address) external view returns (address) {
        require(tx.origin == ME);
        return PAIR;
    }

    function own(address, uint256 left) external pure returns (uint256 modules, Plugin[] memory plugins) {
        return (Bits.holders(3_500, 1 hours) | Bits.burn(500) | Bits.deepen(left - 4_000), plugins);
    }
}

/// F13: a Quotrons pot that returns without pulling.
contract Idle {
    function donate(uint256) external {}
}

/// F17: a Fee Forward that returns nothing.
contract Silent {
    fallback() external payable {}
}

/// F15: a contract without receive that launches ideas.
contract Launcher {
    function launch(LowTide body, Idea calldata it) external payable returns (address) {
        return body.surface{value: msg.value}(it, 0);
    }
}

contract WriteupTest is Sea {
    uint256 private constant WORTH = uint256(137.378e18) * 1e18 / 0.00793e18; // HKT for one stockA
    uint256 private constant TOP = 1e27;
    address private whale = makeAddr("whale");
    address private mallory = makeAddr("mallory");
    address private thief = makeAddr("thief");

    function each() internal pure override returns (uint256) {
        return 151e18;
    }

    function least() internal pure override returns (uint256) {
        return 15.1e18;
    }

    function burns() internal pure override returns (uint256) {
        return 30.2e18;
    }

    // ---------------------------------------------------------------- helpers

    function _list(IRecipe recipe, address subject) private {
        address[] memory one = new address[](1);
        one[0] = subject;
        vm.prank(keeper);
        rounds.add(recipe, one);
    }

    function _newStock() private returns (address stock) {
        stock = address(new StandStock());
        prices.set(stock, 100e18, 18);
    }

    function _surface(address who, Idea memory it) private returns (address) {
        vm.deal(who, who.balance + 1 ether);
        vm.prank(who);
        return body.surface{value: 0.0005 ether}(it, 0);
    }

    function _waitAndBuy(address who, uint256 what, uint256 most) private returns (uint256 price) {
        while ((price = body.priceOf(what)) > most) later(1 minutes);
        hkt.mint(who, price);
        vm.startPrank(who);
        hkt.approve(address(body), price);
        body.buy(what, 0, price, who, "");
        vm.stopPrank();
    }

    // ---------------------------------------------------------------- F1

    /// A launch elsewhere doubles the level; a full idea is then launched at the new level and its early feeder gets half.
    function test_F1_LiftingTheLevelHalvesEarlyFeeders() public {
        Idea memory a = idea(9, address(hkt));
        bytes32 id = put(alice, a, 151e18);
        up(whale, idea(10, address(hkt))); // 30.2 burns, level 302
        assertEq(body.level(0), 302e18);
        address made = up(whale, a); // tops idea 9 up to 302 and launches it
        assertEq(body.on(id), 302e18, "302 on the idea");
        later(11 minutes);
        trade(made, 100_000e18);
        body.gather(list(9));
        later(10 days);
        (uint256 fed,) = brought(9);
        uint256 hers = body.dueTo(9, alice);
        emit log_named_decimal_uint("fed", fed, 18);
        emit log_named_decimal_uint("alice", hers, 18);
        assertEq(151e18 - body.freeOf(id, alice), 30.2e18, "she burned a fifth of all she put");
        assertApproxEqRel(hers * 2, fed, 1e16, "and gets half of what feeders get");
    }

    // ---------------------------------------------------------------- F2

    function test_F2_TheRecipeIsAskedAgainAfterTheCheck() public {
        address stock = _newStock();
        _list(new TwoFaced(body, address(btc)), stock);
        later(7 days);
        Idea memory it = idea(20, stock);
        it.round = 2;
        put(alice, it, 151e18);
        address made = _surface(bob, it); // no NotAsPosted
        (,,, address pair,) = kind(20);
        assertEq(pair, address(btc), "launched with another pair than posted");
        (,, address[] memory to,) = rail.FORWARD().route(made);
        assertEq(to.length, 1, "no Quotrons part");
    }

    // ---------------------------------------------------------------- F3

    function test_F3_APostAgainRewritesTheTerms() public {
        address stock = _newStock();
        Turns recipe = new Turns();
        _list(recipe, stock);
        later(7 days);
        Idea memory it = idea(20, stock);
        it.round = 2;
        bytes32 id = put(alice, it, 151e18);
        recipe.turn();
        vm.deal(bob, 1 ether);
        vm.expectRevert(LowTide.NotAsPosted.selector);
        vm.prank(bob);
        body.surface{value: 0.0005 ether}(it, 0);
        coins(artist, body.TO_POST());
        vm.prank(artist);
        body.post(it); // accepted a second time
        _surface(bob, it);
        assertTrue(body.isUp(id), "launched with the changed terms");
        later(1);
        assertEq(body.freeOf(id, alice), 120.8e18, "30.2 of alice's SIPHON burned");
    }

    function test_F3_TheSameWithoutAKeeper() public {
        Idea memory it = idea(9, address(stockA));
        bytes32 id = put(alice, it, 151e18);
        bytes32 before = body.termsOf(id);
        vm.mockCallRevert(stockA.asset(), abi.encodeWithSignature("multiplier()"), "");
        coins(artist, body.TO_POST());
        vm.prank(artist);
        body.post(it);
        assertTrue(body.termsOf(id) != before, "terms rewritten");
        address made = _surface(bob, it);
        (,, address[] memory to,) = rail.FORWARD().route(made);
        assertEq(to.length, 1, "nothing for Quotrons, for good");
    }

    // ---------------------------------------------------------------- F4

    function test_F4_ARecipeCanAttachAFeePlugin() public {
        address stock = _newStock();
        _list(new Dearer(), stock);
        later(7 days);
        Idea memory it = idea(20, stock);
        it.round = 2;
        coins(artist, body.TO_POST());
        vm.prank(artist);
        body.post(it); // Pad only refuses 4 and 37: no NotUpToTheRecipe
        assertTrue(body.isPosted(keccak256(abi.encode(it))));
    }

    // ---------------------------------------------------------------- F5

    function test_F5_ASaleFromTheTopIsNotCapped() public {
        prices.set(address(hkt), 0, 18); // no memory for stockA
        up(mallory, idea(9, address(stockA)));
        up(bob, idea(10, address(stockA)));
        (,, address p9,,) = kind(9);
        (,, address p10,,) = kind(10);
        stockA.mint(p9, 2_000e18 * 1e18 / (1_000 * WORTH)); // worth 2 HKT
        body.gather(list(9));
        assertEq(body.priceOf(9), TOP);
        uint256 paid = _waitAndBuy(mallory, 9, 2_050e18);
        (uint256 fed, uint256 had) = brought(9);
        emit log_named_decimal_uint("paid", paid, 18);
        emit log_named_decimal_uint("net cost if mallory is sole feeder and author", paid - fed - had, 18);
        stockA.mint(p10, 1e18);
        body.gather(list(10));
        emit log_named_uint("next lot start / worth", body.priceOf(10) / WORTH);
        assertGt(body.priceOf(10), 1_000 * WORTH);
        later(36 hours - 1);
        emit log_named_uint("after 36h-1s / worth", body.priceOf(10) / WORTH);
        assertGt(body.priceOf(10), 100 * WORTH);
        later(1);
        assertEq(body.priceOf(10), 0, "off sale, unsold");
        body.gather(list(10));
        assertEq(body.priceOf(10), TOP, "and starts over from the top");
    }

    // ---------------------------------------------------------------- F6

    /// A Tap lot nobody takes down during a halt keeps falling; the first buyer after it sets the memory.
    function test_F6_HaltWithoutACallerSellsLow() public {
        uint256 what = uint160(address(stockA));
        stockA.mint(address(tap), 1e18);
        tap.putUp(address(stockA));
        later(17 hours);
        uint256 p1 = tap.priceOf(what);
        deal(address(weth), carol, p1);
        vm.startPrank(carol);
        weth.approve(address(tap), p1);
        tap.buy(what, 0, p1, carol, "");
        vm.stopPrank();
        stockA.mint(address(tap), 1e18);
        tap.putUp(address(stockA));
        emit log_named_decimal_uint("p1", p1, 18);
        emit log_named_decimal_uint("next start", tap.priceOf(what), 18);
        stockA.setPause(true);
        later(35 hours); // nobody calls putUp during the halt
        stockA.setPause(false);
        uint256 p2 = tap.priceOf(what);
        emit log_named_decimal_uint("price right after the halt", p2, 18);
        assertLt(p2, p1, "sells under the last sale");
        assertGt(p2, p1 / 2, "but above half of it");
    }

    // ---------------------------------------------------------------- F7

    function _launchMine(uint256 species) private returns (uint256 level) {
        Idea memory it = Idea(species, 2, address(0xd1), thief, "Mine", "MINE", "ar://mine");
        level = body.level(2);
        coins(thief, body.TO_POST() + level);
        vm.prank(thief, thief);
        body.post(it);
        vm.deal(thief, 1 ether);
        vm.prank(thief, thief);
        body.surface{value: 0.0005 ether}(it, level);
    }

    function test_F7_APrivateTideTakesACreatureForATenth() public {
        _list(new Mine(thief, address(stockB)), address(0xd1));
        later(7 days);
        Idea memory his = Idea(100, 2, address(0xd1), alice, "x", "X", "ar://x");
        coins(alice, 1e18);
        vm.expectRevert();
        vm.prank(alice, alice);
        body.post(his); // nobody else can use that round
        assertEq(_launchMine(100), 151e18);
        for (uint256 i; i < 8; ++i) {
            later(4 days);
            up(bob, idea(i, address(stockB)));
        }
        later(3 days);
        emit log_named_decimal_uint("round 0 level", body.level(0), 18);
        assertEq(body.level(2), 15.1e18, "the private round has sunk");
        Idea memory it = idea(50, address(stockB));
        bytes32 id = put(alice, it, 150e18);
        assertEq(_launchMine(50), 15.1e18, "creature 50 for 15.1");
        coins(alice, 1e18);
        vm.expectRevert(Ideas.HasOne.selector);
        vm.prank(alice);
        body.put(it, 1e18);
        assertEq(body.freeOf(id, alice), 150e18, "her SIPHON is safe, the creature is gone");
    }

    // ---------------------------------------------------------------- F8

    function test_F8_ACoinLaunchesWhileItsStockIsHalted() public {
        Idea memory it = idea(9, address(stockA));
        bytes32 id = put(alice, it, 151e18);
        stockA.setPause(true);
        _surface(bob, it);
        assertTrue(body.isUp(id), "launched while nobody can trade the pair");
    }

    // ---------------------------------------------------------------- F9

    function test_F9_ALateLaunchBurnsForAnOldLevel() public {
        up(bob, idea(9, address(hkt))); // level 302
        Idea memory b = idea(10, address(hkt));
        bytes32 id = put(alice, b, 302e18);
        later(38 days);
        assertEq(body.level(0), 15.1e18);
        _surface(mallory, b); // mallory brings no SIPHON
        later(1);
        assertEq(302e18 - body.freeOf(id, alice), 60.4e18, "60.4 burned where 3.02 was asked");
        assertApproxEqRel(body.level(0), 604e18, 1e15, "next level 604, not 30.2");
    }

    // ---------------------------------------------------------------- F10

    function test_F10_AnIdeaPostedInAnOutageNeedsASecondPost() public {
        vm.mockCallRevert(address(stockB), abi.encodeWithSignature("asset()"), "");
        Idea memory it = idea(11, address(stockB));
        bytes32 id = put(alice, it, 151e18); // posted as "not a stock"
        vm.clearMockedCalls();
        vm.deal(bob, 1 ether);
        vm.expectRevert(LowTide.NotAsPosted.selector);
        vm.prank(bob);
        body.surface{value: 0.0005 ether}(it, 0);
        coins(artist, body.TO_POST());
        vm.prank(artist);
        body.post(it); // a second 0.151 SIPHON repairs it (only because of F3)
        _surface(bob, it);
        assertTrue(body.isUp(id));
    }

    // ---------------------------------------------------------------- F11

    function test_F11_AnAgentThatBurnsItsGasStopsGather() public {
        address made = up(alice, idea(9, address(stockA)));
        opened();
        trade(made, 100e18);
        (, address agent,,,) = kind(9);
        vm.etch(agent, hex"fe"); // every call to the agent burns all the gas it gets
        (bool ok,) = address(body).call{gas: 16_777_216}(abi.encodeCall(body.gather, (list(9))));
        assertFalse(ok, "gather with 16.7M gas fails");
    }

    // ---------------------------------------------------------------- F12

    function test_F12_QuotronsBurningGasStopsTheTap() public {
        tap.enroll();
        assertTrue(tap.code() != 0);
        vm.etch(address(builders), hex"fe");
        vm.etch(address(terminals), hex"fe");
        deal(address(weth), address(tap), 1e18);
        (bool ok,) = address(tap).call{gas: 30_000_000}(abi.encodeCall(tap.putUp, (address(weth))));
        assertFalse(ok, "a whole Ink block of gas is not enough");
        assertEq(weth.balanceOf(address(tap)), 1e18, "nothing reaches the booth");
    }

    // ---------------------------------------------------------------- F13

    function test_F13_ADonateThatTakesNothingCountsAsGiven() public {
        vm.etch(address(terminals), address(new Idle()).code);
        deal(address(weth), address(tap), 1e18);
        tap.putUp(address(weth));
        tap.putUp(address(weth));
        assertEq(weth.balanceOf(address(tap)), 1e18, "stays in Tap");
        assertEq(weth.balanceOf(address(booth)), 0, "the booth gets nothing");
        assertEq(weth.allowance(address(tap), address(terminals)), 1e18, "approval left open");
    }

    // ---------------------------------------------------------------- F14

    function test_F14_TheQueueOfListsHasNoLimit() public {
        uint256 now_ = vm.getBlockTimestamp();
        for (uint256 i; i < 52; ++i) _list(new PaysHolders(), address(new StandStock()));
        vm.prank(keeper);
        rounds.handOver(address(0));
        uint256 last = rounds.all().length - 1;
        emit log_named_uint("days until the last queued list", (rounds.beginsAt(last) - now_) / 1 days);
        assertGe(rounds.beginsAt(last), now_ + 52 * 7 days, "a year of hostile lists, not undone by handOver");
    }

    // ---------------------------------------------------------------- F15

    function test_F15_OneWeiStopsALauncherWithoutReceive() public {
        Idea memory it = idea(9, address(stockA));
        put(alice, it, 151e18);
        Launcher launcher = new Launcher();
        vm.deal(mallory, 1);
        vm.prank(mallory);
        (bool sent,) = address(body).call{value: 1}("");
        assertTrue(sent);
        vm.expectRevert();
        launcher.launch{value: 0.0005 ether}(body, it);
    }

    // ---------------------------------------------------------------- F16

    function test_F16_OneWeiTakenBackStopsASurfaceWithoutSiphon() public {
        Idea memory it = idea(9, address(stockA));
        bytes32 id = put(alice, it, 150e18);
        put(mallory, it, 1e18);
        vm.prank(mallory);
        body.takeBack(id, 1);
        vm.deal(bob, 1 ether);
        vm.expectRevert(abi.encodeWithSelector(LowTide.TooDeep.selector, 1));
        vm.prank(bob);
        body.surface{value: 0.0005 ether}(it, 0);
    }

    // ---------------------------------------------------------------- F17

    function test_F17_AForwardThatReturnsNothingStopsEveryGather() public {
        address made = up(alice, idea(9, address(stockA)));
        opened();
        trade(made, 100e18);
        vm.etch(address(rail.FORWARD()), address(new Silent()).code);
        vm.expectRevert();
        body.gather(list(9));
    }

    // ---------------------------------------------------------------- I4 (corrected)

    function test_I4_APutBeforeARoundBeginsTakesTheSiphon() public {
        address stock = _newStock();
        _list(new PaysHolders(), stock);
        assertGt(rounds.beginsAt(2), vm.getBlockTimestamp());
        Idea memory it = idea(20, stock);
        it.round = 2;
        bytes32 id = put(alice, it, 100e18);
        assertEq(body.on(id), 100e18, "taken a week before the round begins");
        // and a put on a full idea takes nothing and does not revert:
        Idea memory full = idea(9, address(stockA));
        put(alice, full, 151e18);
        bytes32 fid = put(bob, full, 10e18);
        assertEq(body.on(fid), 151e18);
        assertEq(coin.balanceOf(bob), 10e18, "bob keeps his 10");
    }
}
```
