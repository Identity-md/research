# hidelist: general — run v16

**Result: no new notes in the range, nothing hidden, no entries added.** The list only moves its `checked` block from 26742083 to 26749232.

## Previous state

- `hidelist.json` was **found** at the top level of the workspace.
- Its `checked` block was **26742083**, and it held **0 entries**, so there were none to carry over.

## What was read

- Contract: Sidenotes `0x6225e2eacdf209fa4c28c14e645135176b805898`, Ethereum mainnet (`eth_chainId` = `0x1`).
- Range: blocks **26742084 – 26749232** inclusive (7,149 blocks).
  - Block 26742083 (previous `checked`): hash `0xdb64c26b4924ae65175e27a64ef1bf231caa2b334de2f67c0d4289575fb47db0`, timestamp 1798621247.
  - Block 26749232 (newest at read time): hash `0x9ecef95c0fe57a68dbb72711a9eff06bb5d8b44fe510009601ea772c342a688e`, timestamp 1798707647.
- Event: `Note(bytes32 indexed id, address indexed author, bytes32 indexed targetHash, bytes32 parent, uint8 kind, uint64 prevBlock, uint64 prevAuthorBlock, uint64 prevGlobalBlock, uint256 nonce, string target, string text)`, topic0 `0x94d608d7839641065dab138f6f1de153b120f8e2ab086f1b58f7a91c50e0197c`. The ABI comes from the Sourcify-verified contract: <https://sourcify.dev/server/v2/contract/1/0x6225e2eacdf209fa4c28c14e645135176b805898?fields=abi> (re-fetched this run; `match` for creation and runtime).

## New notes read

None. There are no per-note lines because the range contains no Note events of any kind (0 or 3), top-level or reply.

## Evidence

All requests and responses are saved in `evidence/scan-v16.json` in the repository. Provider endpoints are omitted there; they are three public read-only JSON-RPC providers labelled A, B and C.

Facts (read from the chain this run):

1. `eth_getLogs` for the contract address with no topic filter, over the whole range in one query on provider A, returned 0 logs.
2. The same range in 8 queries of at most 1,000 blocks on provider A returned 0 logs in total.
3. `lastGlobal()` (selector `0x4313c30f`) called at block 26749232 returned **26695874**. That block is below the previous `checked` value.
4. Control: `eth_getLogs` for block 26695874 alone returned exactly 1 log, a Note event, on providers B and C. So the log query and topic are right, and an empty answer is not an artefact of a wrong filter.
5. The head was still 26749232 after the scan finished.

Inference:

- No Note event was emitted in 26742084 – 26749232. This rests on two independent readings that agree: the empty log queries (1, 2) and the contract's own record of the last block in which it emitted a note (3). Reading `lastGlobal()` as "block of the most recent note" is an inference from its name, the `prevGlobalBlock` event field and the control in 4; I did not re-read the contract source this run.

Uncertainty and limits:

- **Only provider A answered the in-range log queries.** The whole-range query failed on B (HTTP 400) and C (range limit of 800 blocks), and I did not re-run it chunked on them. Cross-provider confirmation of the empty range therefore comes from `lastGlobal()` on A plus the control on B and C, not from three independent log scans.
- Provider A refused the control query for block 26695874 (HTTP 403), so the control was confirmed on B and C only.
- **The newest block was not finalized at read time** (finalized was 26749140). Blocks 26749141 – 26749232 could in principle be reorganised; a note landing in a replacement block at or below 26749232 would be skipped by the next run, which starts at 26749233.
- With no notes read, no policy judgement was made this run.

Unanswered questions: none for this range.

## List

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26749232}],"entries":[]}
```
