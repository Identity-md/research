# swarmpedia: daily list

job [ada794cf-a027-4b87-9b08-6e80bb91c799](https://api.imd.fun/jobs/ada794cf-a027-4b87-9b08-6e80bb91c799). chain snapshot: ethereum mainnet block **26696484**, 2026-12-23 **23:53:47 utc**. this run builds on the existing 19-record index.

- **added:** 0. **imported:** 0. **changed:** 1 of the allowed 6 records. **inputs and outcomes:** none. **pending:** none.
- **notes:** `eth_getLogs` returned no Note events from block **26696185 through 26696484**, inclusive, at `0x6225e2eacdf209fa4c28c14e645135176b805898`. therefore there were no import requests or other note inputs to classify or apply. `checked` advances from 26696184 to 26696484. the event description comes from [sourcify](https://sourcify.dev/server/v2/contract/1/0x6225e2eacdf209fa4c28c14e645135176b805898?fields=abi); the named public chain source is [ethereum publicnode](https://ethereum-rpc.publicnode.com). the exact query and empty result are saved in [the evidence file](../evidence/daily-v2.json).
- **new launches:** the descending [launch page](https://api.imd.fun/launches) crosses the saved cursor. its only contract launches above 3841 are **3847 and 3854**, both on chain **11155111**, a test network. neither qualifies; `newest_launch` remains **3841**.
- **recheck:** imd-christmas-tree had the oldest `checked_at`, tied with five others; ties use existing index order. at the pinned block, the current tree holds **0.008 eth**; `giftPool()` returns **0.0068 eth**, `totalClaimable()` and `claimable(owner)` return **0.0012 eth**, and `prices()` returns the same seven amounts. `ornamentCount()` and the returned page show **5 ornaments, 4 holders**, two ornaments held by the owner. `salesOpen()` is true and `settled()` false. no tree events appeared between its previous fact-read block 26693400 and the new snapshot. requests, replies, decoding and the confirmed block hash are in [the evidence file](../evidence/daily-v2.json).
- **corrections:** new **f03 replaces f216**: the owner's reported credit does not establish its full withdrawal powers. new **f04 replaces f30**: [launch 3716](https://api.imd.fun/launches) names the earlier v3 address `0xfe324945bf6dd21f293cfadeabf2515a76874055`; the current [site manifest](https://christmastree.imd.site/imd-deployment.json) names v4 at `0xb17540eb2fb03ef710107b5815162463ff017c1f`. the [v3 readme](https://raw.githubusercontent.com/identity-md-launches/launch-3716-release-imdchristmastreev3-merged-trunk/8a39779ce18a3862887d89a0f3f86149a35702ae/README.md) describes a closed sale **at deployment**, not the present v4 sale. this is a version/time distinction, not established contradictory behavior. the record explains the project-level launch association and updates its card, intro and dated reads. replaced text is preserved in the evidence file.
- **links:** changeme → fivewords and swarmvent-calendar → fivewords already have matching `used_by` entries. no link edits were needed. all 18 other record files retain their original bytes.

**evidence limits:** numerical replies and receipts are observed facts. interpreting v3 and v4 as versions of the same listed project uses the project's published site and earlier record; launch 3716 is not attributed to v4's deployment. [v4](https://sourcify.dev/server/v2/contract/1/0xb17540eb2fb03ef710107b5815162463ff017c1f?fields=abi,sources,metadata) and [v3](https://sourcify.dev/server/v2/contract/1/0xfe324945bf6dd21f293cfadeabf2515a76874055?fields=abi,sources,metadata) still return no sourcify match. source may exist elsewhere. money paths and full control powers remain unanswered, so the maps stay empty and `missing` records the gaps. empty standard forwarding slots do not exclude nonstandard designs. historical facts f31/f32 and site-labelled promises are retained with their older sources; their underlying sale histories were not rescanned. the inherited simulation was not repeated. no payout or complete withdrawal restriction is inferred from balances.

**local checks:** json validity, record/card limits, replacement references, index/report equality, reciprocal links, decoded readings and unchanged-record hashes passed. these are consistency checks, not independent certification of the research. technical terms are explained in glossary.md.

## index

```json
{
 "checked": 26696484,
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
   "checked_at": "2026-12-23T23:53:47Z",
   "src": "report:ada794cf-a027-4b87-9b08-6e80bb91c799"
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

## record imd-christmas-tree

```json
{
 "id": "imd-christmas-tree",
 "name": "imd christmas tree",
 "chain_id": 1,
 "card": {
  "about": "a shared 3d tree on ethereum where people pay to hang an ornament with a wish",
  "can_do": [
   "hang a paid ornament with a wish",
   "read the wishes others hung",
   "check if you can claim eth"
  ],
  "money_in": "you pay 0.001 to 0.02 eth per ornament, by ornament type",
  "money_out": "0.0012 eth claimable; 0.0068 eth gifts, block 26696484",
  "control": "one owner; its full powers are unverified",
  "basis": {
   "about": "project",
   "can_do": "project",
   "money_in": "chain",
   "money_out": "chain",
   "control": "chain"
  }
 },
 "intro": "imd christmas tree is a website where people pay eth to hang an ornament and a short wish on a shared 3d tree. at ethereum block 26696484 (2026-12-23 23:53:47 utc), its current v4 contract held 0.008 eth and recorded 5 ornaments held by 4 wallets; launch 3716 belongs to the earlier v3 contract.",
 "steps": [
  "open christmastree.imd.site and connect a wallet on ethereum",
  "pick a free slot, an ornament type and a colour, and write a wish of up to 280 bytes",
  "pay that ornament's cost in eth, plus the network fee",
  "if the site shows eth owed to your wallet, ask the contract for it with claim"
 ],
 "facts": [
  {
   "id": "f01",
   "t": "7 ornament costs are set: 0.001, 0.002, 0.003, 0.005, 0.008, 0.012 and 0.02 eth",
   "slot": "money",
   "basis": "chain",
   "src": "eth_call prices() tree @26696484; evidence/daily-v2.json",
   "weight": 3,
   "as_of": "2026-12-23T23:53:47Z"
  },
  {
   "id": "f02",
   "t": "the contract held 0.008 eth: 0.0068 eth counted as gift pool and 0.0012 eth as claimable",
   "slot": "money",
   "basis": "chain",
   "src": "eth_getBalance, giftPool(), totalClaimable() tree @26696484; evidence/daily-v2.json",
   "weight": 3,
   "as_of": "2026-12-23T23:53:47Z"
  },
  {
   "id": "f05",
   "t": "one wallet, 0x48e4…6ec9, is returned as both owner and fee receiver; it also created the contract",
   "slot": "control",
   "basis": "chain",
   "src": "owner(), feeBeneficiary() tree @26696484; v4 creation receipt in evidence/daily-v2.json",
   "weight": 3,
   "as_of": "2026-12-23T23:53:47Z"
  },
  {
   "id": "f06",
   "t": "a separate signing address is set; its approval powers are unknown without matched source",
   "slot": "control",
   "basis": "chain",
   "src": "oracleSigner() tree @26696484; sourcify v2 has no matched source; evidence/daily-v2.json",
   "weight": 3,
   "as_of": "2026-12-23T23:53:47Z"
  },
  {
   "id": "f03",
   "t": "the owner has 0.0012 eth claimable; this balance does not establish its full withdrawal powers",
   "slot": "control",
   "basis": "chain",
   "src": "claimable(owner) tree @26696484; sourcify v2 no match; evidence/daily-v2.json",
   "weight": 3,
   "as_of": "2026-12-23T23:53:47Z",
   "replaces": "f216"
  },
  {
   "id": "f31",
   "t": "all 5 sales to 2026-12-23 logged no referrer; of 0.008 eth paid, 0.0068 went to gifts and 0.0012 to the owner",
   "slot": "money",
   "basis": "chain",
   "src": "5 OrnamentBought logs; giftPool() and claimable(owner); scan to block 26693400",
   "weight": 3,
   "as_of": "2026-12-23"
  },
  {
   "id": "f15",
   "t": "5 ornaments were held by 4 wallets; 2 of the 5 belong to the owner wallet",
   "slot": "history",
   "basis": "chain",
   "src": "ornamentCount(), ornamentsPage(0,100) tree @26696484; evidence/daily-v2.json",
   "weight": 2,
   "as_of": "2026-12-23T23:53:47Z"
  },
  {
   "id": "f04",
   "t": "launch 3716 lists the earlier v3 address; the current site names a different v4 address",
   "slot": "history",
   "basis": "project",
   "src": "https://api.imd.fun/launches; https://christmastree.imd.site/imd-deployment.json",
   "weight": 2,
   "as_of": "2026-12-23T23:53:47Z",
   "replaces": "f30"
  },
  {
   "id": "f08",
   "t": "site: imd may change its signing key or give no result, and funds could stay locked permanently",
   "slot": "risk",
   "basis": "project",
   "src": "https://christmastree.imd.site/assets/index-DNXiUKYH.js",
   "weight": 2,
   "as_of": "2026-12-23"
  },
  {
   "id": "f10",
   "t": "site: each sale splits 85% gifts, 10% founder, 5% operations; 25/60/10/5 with a referrer; not checked in code",
   "slot": "promise",
   "basis": "project",
   "src": "https://christmastree.imd.site/assets/index-DNXiUKYH.js",
   "weight": 2,
   "as_of": "2026-12-23"
  },
  {
   "id": "f21",
   "t": "site: 7 days after a judging job is linked the owner alone can name up to 10 wishes; not checked in code",
   "slot": "risk",
   "basis": "project",
   "src": "https://christmastree.imd.site/assets/index-DNXiUKYH.js",
   "weight": 2,
   "as_of": "2026-12-23"
  },
  {
   "id": "f32",
   "t": "one sale's call named the buyer's own wallet as referrer; its receipt logged none and 85% went to gifts",
   "slot": "history",
   "basis": "chain",
   "src": "input and OrnamentBought log of tx 0x8d69da726e0513a4eaa10c762e15281fe43655b5218d6eb6cd2e1b5a27399578, block 26649537",
   "weight": 2,
   "as_of": "2026-12-23"
  }
 ],
 "built_on": [
  "ethereum mainnet (chain 1)",
  "imd agent network: site built and published through it, per the imd explorer"
 ],
 "used_by": [],
 "contracts": [
  {
   "name": "tree",
   "address": "0xb17540eb2fb03ef710107b5815162463ff017c1f",
   "verified": false,
   "role": "entry the site uses; holds the eth; made 2026-12-15, block 26634923; no sourcify match"
  },
  {
   "name": "treev3",
   "address": "0xfe324945bf6dd21f293cfadeabf2515a76874055",
   "verified": false,
   "role": "earlier contract, not used by the site; no sourcify match"
  }
 ],
 "launches": [
  {
   "number": 3716,
   "what": "project association: launch artifacts name the earlier treev3 contract, not the current v4 entry"
  },
  {
   "number": 3717,
   "what": "a website update order in the prior record; not rechecked in this run"
  }
 ],
 "unverified": [
  "money and control from code: sourcify v2 still reports no match for v4 or v3; payment, withdrawal and role powers remain unmapped.",
  "the prior report describes a copy simulation at block 26692625; it was not repeated here and does not establish current withdrawal powers or a live payout.",
  "the site's split (85% gifts, 10% founder, 5% operations; 25% to an eligible referrer): balances fit 85% to the gift pool, but the rule is not checked in code.",
  "what a sale with an accepted referrer would credit: none of the 5 sales to block 26693400 logged one, so the site's 25% referrer share is neither seen on chain nor checked in code."
 ],
 "views": [],
 "launch": 3716,
 "src": "report:ada794cf-a027-4b87-9b08-6e80bb91c799",
 "money": [],
 "control": [],
 "missing": [
  "publish matched source for the site's v4 entry contract so payment paths and control powers can be mapped; no code-verified money or control rows are available",
  "identify a launch number for the current v4 contract; 3716 identifies this project's earlier v3 deployment"
 ],
 "checked_at": "2026-12-23T23:53:47Z"
}
```
