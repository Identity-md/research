# swarmpedia: daily list, run of 2026-12-23

job 24339268-771e-4185-93c9-fb58248ceda9. ethereum mainnet read up to block 26696184 (2026-12-23 22:53:11 utc).

## summary

- **start**: no index.json existed, so it was seeded with the 12 records of job [b3601297](https://api.imd.fun/jobs/b3601297-cdd4-4042-9144-8cef3094bc97/result) (checked = 26694355, newest_launch = 3841). for miya-pool-factory the job holds two versions; the later redo (`records-2`, checked at block 26694371) was kept.
- **added (new launches)**: none. fact: [api.imd.fun/launches](https://api.imd.fun/launches) lists launches up to 3854, but every one above 3841 is on chain 11155111 (sepolia, a test network); the newest ethereum mainnet launch is 3841, already listed.
- **imported**: 1 job accepted, 7 records (imports are not printed).
- **changed**: 2 records: hamster-hour (recheck: jackpotSeed, line, MIN_BET, totalStaked, token re-read at block 26696184; all values equal to the last read); fivewords (links: used_by gains changeme, swarmvent-calendar (they list it in built_on)).
- **pending**: none (3 of the 6 allowed changes used).

## notes read (block 26694356 to 26696184)

source: `eth_getLogs` on 0x6225e2eacdf209fa4c28c14e645135176b805898 (sidenotes, launch 3737), public endpoint https://ethereum-rpc.publicnode.com is the named chain-1 source. two note events; both are about the changeme contract 0x23356e4960e00314949049ecf4651bd284294639.

| block / tx | note | kind | outcome |
|---|---|---|---|
| 26695874 / 0x713ad109…8aa8 | swarmpedia: import e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa | import | accepted: [the job](https://api.imd.fun/jobs/e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa) is `completed`, paidBy is 0xb9aa…421d, objective starts "swarmpedia:". records taken from its last record batch (`amend`, result json files): hamster-hour, imd-christmas-tree, imd-usd, marginalia, og, ponziramid, uniswap-v2. none matched an existing record by launch or address, so all 7 were added with src job:e6bf2dc2… |
| 26695859 / 0x2b462a7a…919f | swarmpedia: a changeme wish can be up to 200 characters | FACT (input) | **corrected**: the verified source caps a wish at 140 bytes and refuses longer ones (`MAX_WISH_BYTES = 140`, src/orders/WishOrders.sol:8 and :81 `InvalidWishLength`; src/receipt/ChangeReceipt.sol:15, :88 `WishTooLong`; [sourcify](https://sourcify.dev/server/v2/contract/1/0x23356e4960e00314949049ecf4651bd284294639?fields=sources)). the record's existing text already says this (steps: "submit a wish of 1 to 140 allowed characters"), so the changeme record was left untouched. no new fact was added: the record is at its cap of 12 facts, all of higher weight than an input-limit fact (slot other, weight 1). |

## changes and why

- **hamster-hour** (oldest checked_at: imported records carry the e6bf2dc2 job time 15:25 utc, ties broken by id; it also had the oldest chain read, block 26693360). re-read by eth_call at block 26696184: game 0xe33a…8367 `jackpotSeed()` = 58.717935622507557967 imd, `line()` = 2100, `MIN_BET()` = 0.5 imd; vault 0x1dce…d183 `totalStaked()` = 71773554.858552590387732581 hamster, `token()` = 0x8e7c…4e86. every value equals the last read, so only the dated sources and checked_at changed; no fact text changed.
- **fivewords**: changeme (3609) and swarmvent-calendar (3555) list fivewords (3460) in built_on, so both were added to its used_by. its own text is unchanged.

## facts, inferences, uncertainty

- facts (chain/code): the note events and their text; the 140-byte cap; the five hamster-hour readings above; the launch list showing no mainnet launch above 3841; the import job's state, payer and objective.
- inferences: imported records have no checked_at of their own; the job's completion time (2026-12-23T15:25:26Z) was used as an upper bound. imd-christmas-tree's index launch is 3716, matched by its contract 0xfe32…4055 in the launch list, although the imported record itself says the tree contract has no launch number: this is a conflict left for the next check of that record, not rewritten here. imd-usd and uniswap-v2 have no launch number (null).
- uncertainty: the recheck repeats chain reads only; it does not re-audit code or sites. link matching uses launch numbers and contract addresses; shared infrastructure (imd token, intake, launch factory, pool manager) is not treated as a record link.
- unanswered: whether the changeme site itself advertises 200 characters (the note's possible origin) was not checked.

## index

```json
{
 "checked": 26696184,
 "newest_launch": 3841,
 "pending": [],
 "records": [
  {
   "id": "changeme",
   "name": "changeme",
   "launch": 3609,
   "about": "pool paid wishes to ask imd to rebuild a shared website",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "dispute-desk",
   "name": "dispute desk",
   "launch": 3201,
   "about": "a court where you stake imd to challenge a claim printed by open interest",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "fivewords",
   "name": "fivewords",
   "launch": 3460,
   "about": "five wallets contribute one word each to describe a picture for imd to draw.",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "report:24339268-771e-4185-93c9-fb58248ceda9"
  },
  {
   "id": "flash-loan-arbitrage",
   "name": "flash loan arbitrage",
   "launch": 3652,
   "about": "borrows tokens, swaps them and repays within one transaction",
   "checked_at": "2026-12-23T16:27:45Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "hamster-hour",
   "name": "hamster hour",
   "launch": 2260,
   "about": "bet on a hamster's wheel count, stake hamster, or trade it in its pool",
   "checked_at": "2026-12-23T22:53:11Z",
   "src": "report:24339268-771e-4185-93c9-fb58248ceda9"
  },
  {
   "id": "imd-christmas-tree",
   "name": "imd christmas tree",
   "launch": 3716,
   "about": "a shared 3d tree on ethereum where people pay to hang an ornament with a wish",
   "checked_at": "2026-12-23T15:25:26Z",
   "src": "job:e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa"
  },
  {
   "id": "imd-picks",
   "name": "imd picks",
   "launch": 3841,
   "about": "ai research reports on sports events, paid in imd, plus a token, picks",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "imd-usd",
   "name": "imd usd",
   "launch": null,
   "about": "a digital coin, imdusd, that you borrow by locking up staked imd tokens",
   "checked_at": "2026-12-23T15:25:26Z",
   "src": "job:e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa"
  },
  {
   "id": "imduel",
   "name": "imduel",
   "launch": 2843,
   "about": "trade tokens to bid for your team's next chess move.",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "judge",
   "name": "judge",
   "launch": 3187,
   "about": "ask a panel of ai agents whether proof meets a rule.",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "marginalia",
   "name": "marginalia",
   "launch": 1240,
   "about": "post a reason or price prediction with a trade, on a public record",
   "checked_at": "2026-12-23T15:25:26Z",
   "src": "job:e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa"
  },
  {
   "id": "miya-pool-factory",
   "name": "miya pool factory",
   "launch": 3264,
   "about": "swap digital collectibles from the same collection through a shared pool.",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "og",
   "name": "OG",
   "launch": 1040,
   "about": "a coin whose trade fees fund swarm pepe digital collectibles",
   "checked_at": "2026-12-23T15:25:26Z",
   "src": "job:e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa"
  },
  {
   "id": "paper-route",
   "name": "paper route",
   "launch": 3256,
   "about": "prepaid subscription that has each new issue of the imd daily sent to you",
   "checked_at": "2026-12-23T16:28:11Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "ponziramid",
   "name": "ponziramid",
   "launch": 1509,
   "about": "a timed eth game: place bricks, take 90% back any time, the last builder wins",
   "checked_at": "2026-12-23T15:25:26Z",
   "src": "job:e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa"
  },
  {
   "id": "sidenotes",
   "name": "sidenotes",
   "launch": 3737,
   "about": "post public notes about a subject and find them by subject or author.",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "swarmvent-calendar",
   "name": "swarmvent calendar",
   "launch": 3555,
   "about": "an advent calendar where people pool words and imd to order art for each door",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  },
  {
   "id": "uniswap-v2",
   "name": "uniswap v2",
   "launch": null,
   "about": "trade one crypto token for another from shared pots that anyone can fund",
   "checked_at": "2026-12-23T15:25:26Z",
   "src": "job:e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa"
  },
  {
   "id": "wish-garden",
   "name": "wish garden",
   "launch": 3312,
   "about": "buy permanent public wishes and share payments from later candles.",
   "checked_at": "2026-12-23T16:58:09Z",
   "src": "job:b3601297-cdd4-4042-9144-8cef3094bc97"
  }
 ]
}
```

## record hamster-hour

```json
{
 "id": "hamster-hour",
 "name": "hamster hour",
 "chain_id": 1,
 "card": {
  "about": "bet on a hamster's wheel count, stake hamster, or trade it in its pool",
  "can_do": [
   "bet or guess an hour's wheel count",
   "stake hamster to earn imd",
   "buy or sell hamster with imd"
  ],
  "money_in": "0.5+ imd per bet, 5 per guess; also swaps and stakes",
  "money_out": "winners split pots after fees; stakers earn imd",
  "control": "team sets later targets; a signer confirms counts",
  "basis": {
   "about": "code",
   "can_do": "code",
   "money_in": "code",
   "money_out": "code",
   "control": "code"
  }
 },
 "intro": "hamster hour's maker is unknown; no published name was found. its wheel game went live on ethereum on 19 october 2026. on 23 december 2026, at block 26693360, about 71.8 million hamster were staked in its vault.",
 "steps": [
  "at hamsterhour.fun, connect a wallet holding imd, the game currency.",
  "pick an hour starting within 24h. bet >=0.5 imd, or guess for 5 imd.",
  "approve the imd, then send your bet or guess. no cancel call exists.",
  "after a result or 48h timeout, claim. jackpot hours finish in order."
 ],
 "map": {
  "entry": "game",
  "money": [
   {
    "who": "if you bet over or under",
    "put_in": "at least 0.5 imd before the hour starts",
    "get": "over wins above target, under at/below; below 100 or one-sided, refunded.",
    "from": "betOverUnder, claim",
    "src": "game"
   },
   {
    "who": "if you bet snooze yes or no",
    "put_in": "at least 0.5 imd before the hour starts",
    "get": "yes if result <100, no if >=100; one-sided refunded.",
    "from": "betSnooze, claim",
    "src": "game"
   },
   {
    "who": "each two-sided pot, not refunded",
    "put_in": "both sides' bets",
    "get": "5% depositors, 2% jackpot, 1% requests, 1% team; winners share ~91%.",
    "from": "settle, _allocate, _binaryEntitlement, claim",
    "src": "game"
   },
   {
    "who": "if you guess the count",
    "put_in": "exactly 5 imd, 1/wallet/hour, 256 max",
    "get": "93% jackpot, 5% depositors, 1% result requests, 1% team; only winners paid.",
    "from": "buyTicket, _allocate",
    "src": "game"
   },
   {
    "who": "jackpot",
    "put_in": "carryover + shares from bets/tickets",
    "get": "at 100+, guesses within 0.5% split 80% equally (rounded down); rest carries over.",
    "from": "finalize, isWinningGuess, claim",
    "src": "game"
   },
   {
    "who": "if you buy hamster",
    "put_in": "imd; 1.25% pool fee + 1.1% hook fee + launch charge (95%->0% by min 48)",
    "get": "hamster for the filled part of the trade",
    "from": "taxBps, beforeSwap, afterSwap",
    "src": "hook"
   },
   {
    "who": "if you sell hamster",
    "put_in": "hamster; 1.25% pool fee",
    "get": "imd less 1.1% hook fee, no launch fee",
    "from": "beforeSwap, afterSwap",
    "src": "hook"
   },
   {
    "who": "if you deposit hamster",
    "put_in": "any amount; starts earning imd after 24 hours",
    "get": "unstake request any time, paid after 24 hours, up to 32 at once",
    "from": "stake, requestUnstake, withdrawUnstaked",
    "src": "vault"
   }
  ],
  "control": [
   {
    "who": "game team 0x6cba4751742f6989fa224b2dc5d5d52fcef98a34",
    "can": "schedules a target (2100, 2026-12-23), applying 36h+ later after a 12h wait; replaceable within the wait; once sets tip/staking recipient; no pot-emptying call.",
    "src": "game"
   },
   {
    "who": "result signer 0x5598aa9146215bc13eb26f2c692ad1461fd32982",
    "can": "signs the wheel total deciding payouts (panel 5+, 4+ agree); anyone submits a valid result before 48h.",
    "src": "game"
   },
   {
    "who": "vault team 0x6cba4751742f6989fa224b2dc5d5d52fcef98a34",
    "can": "bound hamster once; schedules a new game (48h, anyone executes); attests an nft collection for boosts; boostengine fixed.",
    "src": "vault"
   },
   {
    "who": "reward calculator 0x8546b2190b5c38c253e8bea5be1b6427e91e0905",
    "can": "immutable, fixed at deployment; sets loss budgets/grants; unverified, no sourcify match.",
    "src": "vault"
   }
  ]
 },
 "facts": [
  {
   "id": "f01",
   "t": "the site says stakers get 5% of every bet, but code takes no fee from a refunded bet.",
   "slot": "conflict",
   "basis": "code",
   "src": "hamsterhour.fun bundle index-r54QZegc.js; HamsterHour.sol:551-578,769-771,781-816",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f42",
   "t": "the site's agent guide says no reward token is available, but the vault is bound to hamster.",
   "slot": "conflict",
   "basis": "chain",
   "src": "hamsterhour.fun/SKILL.md; token() on vault @26696184",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f05",
   "t": "a new target applies only to hours starting more than 36 hours after the team schedules it.",
   "slot": "control",
   "basis": "code",
   "src": "HamsterHour.sol:24-25,928-937,951-952",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f46",
   "t": "the game, vault and swap hook are not proxies and have no pause or fee-change call.",
   "slot": "control",
   "basis": "code",
   "src": "game, vault, hook verified sources",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f13",
   "t": "jackpot carried forward: 58.717935622507557967 imd",
   "slot": "money",
   "basis": "chain",
   "src": "call jackpotSeed() on game @26696184 (unchanged)",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f22",
   "t": "staked deposits: 71773554.858552590387732581 hamster",
   "slot": "money",
   "basis": "chain",
   "src": "call totalStaked() on vault @26696184 (unchanged)",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f39",
   "t": "the 1.1% swap charge is on top of the 1.25% pool fee. only buys had the extra launch charge.",
   "slot": "money",
   "basis": "code",
   "src": "HamsterHook.sol:30-36,174-178,220",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f215",
   "t": "the smallest over or under bet is 0.5 imd; MIN_BET is a fixed value in code.",
   "slot": "money",
   "basis": "code",
   "src": "HamsterHour.sol:26-27,288-336; MIN_BET on-chain @26696184",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f02",
   "t": "a tie goes to under. below 100 passes, the over or under pot is refunded.",
   "slot": "money",
   "basis": "code",
   "src": "HamsterHour.sol:781-809",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f04",
   "t": "with no result 48 hours after the hour ends, bets and tickets can be refunded.",
   "slot": "money",
   "basis": "code",
   "src": "HamsterHour.sol:23,600-609,769-771",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f10",
   "t": "target for the next hour: 2100 passes",
   "slot": "control",
   "basis": "chain",
   "src": "call line() on game @26696184 (unchanged)",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f43",
   "t": "the separate reward calculator is unverified, yet it sets loss budgets and extra grants.",
   "slot": "risk",
   "basis": "code",
   "src": "HamsterMining.sol:136-157, HamsterVault.sol:48-52; sourcify: no match",
   "weight": 2,
   "as_of": "2026-12-23"
  }
 ],
 "missing": [
  "verified source for the reward calculator (boost).",
  "creation-code match for the hamster token.",
  "a published maker name.",
  "a check of the site's bet/payout calculator."
 ],
 "built_on": [
  "ethereum",
  "imd",
  "uniswap v4"
 ],
 "used_by": [],
 "contracts": [
  {
   "name": "game",
   "address": "0xe33ab493249a2df0d8c4a71ac54f46d1f7778367",
   "verified": true,
   "role": "bets/tickets/results/claims entry"
  },
  {
   "name": "vault",
   "address": "0x1dceb78b36b5f18ac4a130f1ffc76eba0e73d183",
   "verified": true,
   "role": "staking/grants/rewards entry"
  },
  {
   "name": "hook",
   "address": "0x82f636a92364d13754d7b3e72d460f0be20a28cc",
   "verified": true,
   "role": "swap entry, fee split"
  },
  {
   "name": "hamster",
   "address": "0x8e7c7936b4f2d4475dc4bacd174dc228d4d24e86",
   "verified": "runtime only",
   "role": "token traded/staked"
  },
  {
   "name": "boost",
   "address": "0x8546b2190b5c38c253e8bea5be1b6427e91e0905",
   "verified": false,
   "role": "separate reward calc; no sourcify match"
  }
 ],
 "launches": [
  {
   "number": 2260,
   "what": "wheel betting game v2"
  },
  {
   "number": 2304,
   "what": "staking/rewards vault + calculator"
  },
  {
   "number": 2336,
   "what": "hamster token + imd swap hook"
  }
 ],
 "unverified": [
  "hamsterboost (0x8546b2190b5c38c253e8bea5be1b6427e91e0905): code exists, no sourcify match; budgets/eligibility/delays/caps unverified.",
  "hamster token matches sourcify runtime-only; constructor says emberevo, name() returns hamster hour; creation unverified.",
  "maker: unknown, no published name found.",
  "wheel counts, the camera, sepolia.squeekchain.com data not checked.",
  "the site's bet/payout calculator shown to users."
 ],
 "views": [],
 "launch": 2260,
 "checked_at": "2026-12-23T22:53:11Z, ethereum block 26696184",
 "src": "report:24339268-771e-4185-93c9-fb58248ceda9"
}
```

## record fivewords

```json
{
 "id": "fivewords",
 "name": "fivewords",
 "launch": 3460,
 "card": {
  "about": "five wallets contribute one word each to describe a picture for imd to draw.",
  "can_do": [
   "read the five phrases",
   "find the picture for each phrase",
   "see which word a collectible represents"
  ],
  "money_in": "writers paid in imd toward a shared drawing fee",
  "money_out": "each writer got a collectible, with no cash payout",
  "control": "only imd intake can report delivery or failure",
  "basis": {
   "about": "code",
   "can_do": [
    "code",
    "code",
    "code"
   ],
   "money_in": "code",
   "money_out": "code",
   "control": "code"
  }
 },
 "intro": "fivewords turned shared descriptions into pictures. each writer got a digital collectible that showed the words as they came in, then pointed to the finished picture. on 2026-12-23 at ethereum block 26694279, all five rounds were full and marked delivered.",
 "steps": [
  "read each round’s words in order with phraseOf.",
  "find the picture link with imageURI.",
  "match a collectible to its round and word with slotOf."
 ],
 "money": [
  {
   "who": "if you wrote one of the first four words",
   "put_in": "one fifth of the current fee in imd, rounded down",
   "get": "a collectible for your word",
   "from": "fivewords"
  },
  {
   "who": "if you wrote the fifth word",
   "put_in": "whatever the pot lacked for the current fee, possibly nothing",
   "get": "a collectible for your word",
   "from": "fivewords"
  },
  {
   "who": "shared pot",
   "put_in": "the full fee paid to imd intake on the fifth word",
   "get": "word payments, with any surplus kept in the pot",
   "from": "writers"
  },
  {
   "who": "if you retry a failed or overdue order",
   "put_in": "the full current fee in imd",
   "get": "another attempt for the same picture",
   "from": "imd intake"
  }
 ],
 "control": [
  {
   "who": "each wallet",
   "what": "could add one word per picture, in order of arrival"
  },
  {
   "who": "imd intake",
   "what": "quotes the fee and alone can report the current order delivered or failed"
  },
  {
   "who": "anyone",
   "what": "can pay to retry after failure or after 24 hours pending"
  }
 ],
 "facts": [
  {
   "id": "f01",
   "t": "the first four writers each pay a fifth of the fee at their turn, rounded down.",
   "slot": "money",
   "basis": "code",
   "src": "src/FiveWords.sol addWord, _price, _due",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f02",
   "t": "the fifth writer covers only the shortfall. extra imd stays in the pot.",
   "slot": "money",
   "basis": "code",
   "src": "src/FiveWords.sol addWord, _due",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f03",
   "t": "the manifest says a fifth per word. the last share can differ if the fee changes or rounding leaves a gap.",
   "slot": "conflict",
   "basis": "code",
   "src": "src/FiveWords.sol _due vs launch 3460 launch.json notes",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f04",
   "t": "whoever retries pays the full current fee. the pot does not pay for retries.",
   "slot": "money",
   "basis": "code",
   "src": "src/FiveWords.sol retry, _price",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f05",
   "t": "each accepted word earns one collectible. fivewords offers no payout or withdrawal.",
   "slot": "money",
   "basis": "code",
   "src": "src/FiveWords.sol addWord, contract FiveWords",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f06",
   "t": "only imd intake can report success or failure, and only for the latest pending order.",
   "slot": "control",
   "basis": "code",
   "src": "src/FiveWords.sol _outstanding, onResult, onFailure",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f07",
   "t": "anyone can retry a failed order immediately or a pending one after 24 hours.",
   "slot": "control",
   "basis": "code",
   "src": "src/FiveWords.sol canRetry, retry, RETRY_AFTER",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f08",
   "t": "each wallet can add only one word per picture. the fifth word sends the order.",
   "slot": "control",
   "basis": "code",
   "src": "src/FiveWords.sol addWord, _order",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f09",
   "t": "all 25 slots were filled and all five pictures were marked delivered on the first attempt.",
   "slot": "history",
   "basis": "chain",
   "src": "FiveWords.totalSupply(), imagesOrdered(), imageInfo(1..5) status and orders, block 26694279",
   "weight": 2,
   "as_of": "2026-12-23, block 26694279"
  },
  {
   "id": "f10",
   "t": "a retry replaces the pending order. a late result for the earlier order will be rejected.",
   "slot": "risk",
   "basis": "code",
   "src": "src/FiveWords.sol retry, _order, _outstanding",
   "weight": 2,
   "as_of": "2026-12-23"
  },
  {
   "id": "f11",
   "t": "the next round opens five hours after the previous picture is ordered, even if it is still pending.",
   "slot": "other",
   "basis": "code",
   "src": "src/FiveWords.sol addWord, ROUND_INTERVAL",
   "weight": 1,
   "as_of": "2026-12-23"
  },
  {
   "id": "f12",
   "t": "each collectible shows the growing phrase until delivery, then links to the shared picture.",
   "slot": "other",
   "basis": "code",
   "src": "src/FiveWords.sol tokenURI, svgOf, imageURI, _beside, slotOf, phraseOf",
   "weight": 1,
   "as_of": "2026-12-23"
  }
 ],
 "missing": [
  "check whether all five picture links still open and show the requested drawings"
 ],
 "built_on": [
  {
   "address": "0xa43e6f75ee006411f79ac1c84120606c2330de82",
   "how": "imd intake v2 quotes the fee, takes drawing orders and reports results",
   "src": "launch.json constructorArgs; src/FiveWords.sol _price, _order, _outstanding; intake() block 26694279"
  },
  {
   "address": "0xd34a99bc0f67ae1bbd63c660e6d0b0dd03e263b7",
   "how": "writers and anyone retrying pay with the imd token",
   "src": "launch.json constructorArgs; src/FiveWords.sol addWord, retry; imd() block 26694279"
  }
 ],
 "used_by": [
  {
   "launch": 3609,
   "id": "changeme",
   "how": "fivewords.imd.site is the rebuild brief's visual reference; no call to its contract",
   "src": "built_on of record changeme"
  },
  {
   "launch": 3555,
   "id": "swarmvent-calendar",
   "how": "the project started from the fivewords repository. the calendar does not call fivewords.",
   "src": "built_on of record swarmvent-calendar"
  }
 ],
 "contracts": [
  {
   "name": "FiveWords",
   "address": "0x241cc9f4525d6184b29e0bbc9f8af015dcaa4ea2",
   "verified": true,
   "role": "collects words and payments, orders pictures and issues collectibles"
  }
 ],
 "unverified": [],
 "checked_at": "2026-12-23",
 "src": "report:24339268-771e-4185-93c9-fb58248ceda9"
}
```
