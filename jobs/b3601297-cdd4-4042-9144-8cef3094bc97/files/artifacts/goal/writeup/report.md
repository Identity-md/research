# swarmpedia · backfill test 3

**12 records, 0 skipped, 141 facts.** all 12 ethereum mainnet launches matched by launch number and contract address on 2026-12-23. both links between projects lead to fivewords. neither describes a call to its contract.

## records

each row gives the item key and its exact `card.about` line. launch 3264 uses the second record only.

the counts follow the authors' labels, including those questioned below. **code** means contract rules, **chain** means data read from ethereum, **project** means the project's own material and **source** covers other evidence.

| launch | item | about | code | chain | project | source |
| ---: | --- | --- | ---: | ---: | ---: | ---: |
| 3841 | `records/imd-picks` | ai research reports on sports events, paid in imd, plus a token, picks | 2 | 7 | 2 | 1 |
| 3737 | `records/sidenotes` | post public notes about a subject and find them by subject or author. | 9 | 0 | 2 | 1 |
| 3652 | `records/flash-loan-arbitrage` | borrows tokens, swaps them and repays within one transaction | 8 | 2 | 0 | 0 |
| 3609 | `records/changeme` | pool paid wishes to ask imd to rebuild a shared website | 10 | 2 | 0 | 0 |
| 3555 | `records/swarmvent-calendar` | an advent calendar where people pool words and imd to order art for each door | 10 | 2 | 0 | 0 |
| 3460 | `records/fivewords` | five wallets contribute one word each to describe a picture for imd to draw. | 11 | 1 | 0 | 0 |
| 3312 | `records/wish-garden` | buy permanent public wishes and share payments from later candles. | 11 | 0 | 0 | 0 |
| 3264 | `records-2/miya-pool-factory` | swap digital collectibles from the same collection through a shared pool. | 10 | 2 | 0 | 0 |
| 3256 | `records/paper-route` | prepaid subscription that has each new issue of the imd daily sent to you | 9 | 2 | 1 | 0 |
| 3201 | `records/dispute-desk` | a court where you stake imd to challenge a claim printed by open interest | 0 | 4 | 8 | 0 |
| 3187 | `records/judge` | ask a panel of ai agents whether proof meets a rule. | 10 | 2 | 0 | 0 |
| 2843 | `records/imduel` | trade tokens to bid for your team's next chess move. | 11 | 0 | 1 | 0 |
| | **total** | **141 facts** | **101** | **24** | **14** | **2** |

## links between records

- **3609 changeme → 3460 fivewords** is a design link. the rebuild brief names fivewords as a visual reference.
- **3555 swarmvent-calendar → 3460 fivewords** traces the calendar's origins. its developers started with the fivewords code repository.

both links appear only in `built_on`. all 12 `used_by` lists are empty. imd-picks and changeme mention dispute-desk only in `missing`, where a possible link remains unresolved.

the orchestrator's episode 2 notes report a search of all 17 launch contracts at ethereum block 26694355. none had another listed launch's address written into its code. contracts can still use addresses saved separately or chosen when they run.

### shared imd services and outside links

the selected records list these shared services by address in `built_on`. sharing a service alone establishes no direct link between projects.

| service | launches |
| --- | --- |
| imd token | 3841, 3609, 3555, 3460, 3312, 3264, 3256, 3201, 3187, 2843 |
| imd intake for orders or verdicts | 3841, 3609, 3555, 3460, 3201, 3187 |
| same imd launch factory | 3841, 3652, 3555, 3187 |
| separate imd launch factory | 2843 |

3841 also cites the imd guard that restricts pool opening to the factory and an earlier checkout from launch 3528. 3652 lists morpho, balancer and aave as lenders. 3264 routes pick fees in imd or infer to the miyamints vault. 3256 calls the imd daily, whose launch number is unconfirmed. 3201 requires a signature from imd's designated signer for each verdict. 3737 lists no dependencies.

## merge findings

the reviews list 25 findings on the selected records and eight on the superseded version of 3264. both reviews use a 60-character limit for `card.money_out`.

### `records/merge-01`

| record | fact or field | finding |
| --- | --- | --- |
| imd-picks | f01 | the price check covered six of 14 possible event counts, leaving eight unchecked. |
| imd-picks | f05 | the site script's silence about picks does not contradict the token naming the site. |
| imd-picks | f06 | the site describes a no-refund policy. f10 says the current checkout rules remain unverified. |
| imd-picks | f11 | the pool manager's total balance cannot isolate the picks/imd pool's holdings. |
| imd-picks | `money` rows 5–6 | `who` names wallets where the rule requires an “if you” role or a pot. |
| imd-picks | `card.money_out` | 63 characters. |
| flash-loan-arbitrage | f06 and owner controls | neither explains “hooks”. |
| flash-loan-arbitrage | `card.money_out` | 61 characters. |
| changeme | f08 and intake owner controls | neither explains “callback gas”. |
| changeme | `card.money_out` | 73 characters. |
| fivewords | `used_by` | missing the reverse links to 3555 and 3609. |

the review found no issues for sidenotes or swarmvent-calendar.

### `records/merge-02`

| record | fact or field | finding |
| --- | --- | --- |
| wish-garden | `card.control` (f08, f10) | “burn dispatch” leaves out the transfer to the base network and the need for confirmation there. |
| wish-garden | `intro` | the second sentence starts with a capital letter. |
| paper-route | `card.about` (f09, f10) | “each new issue” overstates delivery. someone must deliver before the issue closes. each reader can receive at most one copy per 20 hours. |
| paper-route | `card.money_out` | 85 characters. |
| dispute-desk | f01 | the calls show the bond and fee amounts. they do not show when the fee moves. |
| dispute-desk | f02, f07 | the payout multiplier has no recorded block. both the payout and the required pool balance depend on it. |
| dispute-desk | f08 | the owner lookup identifies the current owner. the claim that ownership is permanent relies on unverified project code. |
| dispute-desk | f11 | the review marked the site's promise that open challenges always settle as provisional. |
| dispute-desk | `facts` order | among weight 3 facts, f05, f08 and f11 (2026-12-23) belong before f02 (2026-11-11). |
| dispute-desk | `money` rows 4–5 | `who` lists the owner wallet and oracle intake as recipients outside the “if you” or pot format. |
| dispute-desk | `intro` | the panel size and required vote count lack a date. |
| dispute-desk | `steps` | “hash”, “sha256” and “oracle intake” go unexplained. |
| judge | f12 | “ascii” leaves readers unsure which characters they can use. |
| imduel | f12 | the review marked the separate 1.25% trading fee as provisional. |

in the **superseded** `records/miya-pool-factory` (3264), all five `money` rows gave “code” as `from`, omitting who supplied the items, tokens or fees. `card.can_do` shared one basis across three lines and line 3 ran to 42 characters (limit 40). f01, f03, f04, f05 and f07 ran to 126, 122, 162, 168 and 181 characters respectively (limit 110). steps 2–3 used `1e18` without explaining the units. the review marked `more=1` without identifying the additional issue.

## follow-up checks and remaining gaps

- the network's source check **flagged dispute-desk and imduel** without identifying which sources failed. on 2026-12-23 the orchestrator found the settlement promise on the [dispute site](https://openinterest-ai.github.io/paper/disputes.html) and a fee field of 12500 (1.25%) in [launch 2843](https://api.imd.fun/launches/6ddec9d8-4015-4ead-8e9d-8a2891229fe6). this episode 2 check supports only the wording and the fee figure. dispute-desk f11 still raises the risk that a bond stays locked if the court never receives a reply.
- **dispute-desk has no sourcify match.** the record's author reports that building project commit `5d97e73` reproduced the deployed code after excluding values fixed at deployment. imd-picks lacks verified checkout, token and distributor code. imduel lacks verified distributor code.
- **the first 3264 record relied on project notes despite a full sourcify match.** episode 2 also found capitals in the intro and f03, f07 and f08, plus missing vault and payment links. episode 3 checked `records-2/miya-pool-factory` separately, without another merge. f02–f11 cite the verified code. in f04 “free” means no pick fee. f03 still requires a pool token. f07 and f09 leave the collection standards erc-721 and erc-1155 unexplained.
- **miya-pool-factory had created zero pools** at block 26694371 on 2026-12-23 (f12). the minimums in f01 were vault settings. no completed draw could be checked. wish-garden and imduel lack a live snapshot, so their activity remains unknown.
