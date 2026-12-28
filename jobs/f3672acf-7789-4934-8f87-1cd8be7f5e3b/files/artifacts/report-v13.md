# hidelist: general — run v13

**hidelist.json found:** yes. Previous `checked` block: **26720637** (block hash 0x8d71cb1f3ace676b5122fac66f3d15e5aa2f3699bc5d3c94009389b8b9be2655, 2026-12-27 09:00:47 UTC). It held **0 entries**; all are kept unchanged (none to keep).

**Range read:** blocks 26720638 → 26727840 (head at snapshot, hash 0x2841647be245366c2b799fe29179adfa4f15a565af59d405465bb2083f0ecfa3, 2026-12-28 09:10:35 UTC), Ethereum mainnet (eth_chainId = 0x1), contract 0x6225e2eacdf209fa4c28c14e645135176b805898.

## Evidence (facts)
- `eth_getLogs` filtered on the contract address only (all event types), over 73 consecutive 100-block ranges covering the whole range: **0 events** returned, so **0 Note events** (topic0 0x94d608d7839641065dab138f6f1de153b120f8e2ab086f1b58f7a91c50e0197c, `Note(bytes32 indexed id, address indexed author, bytes32 indexed targetHash, bytes32 parent, uint8 kind, uint64 prevBlock, uint64 prevAuthorBlock, uint64 prevGlobalBlock, uint256 nonce, string target, string text)`, ABI from Sourcify as recorded in evidence/sidenotes-v11.json). An earlier single pass with 2000-block ranges and the topic0 filter also returned 0.
- Cross-check: the contract's `lastGlobal()` (selector 0x4313c30f) via `eth_call` at block 26727840 returns **26695874**, the block of the most recent note ever written. That is before this run's range, consistent with no notes in it.
- Raw requests and responses: `evidence/scan-v13.json` in the repository. RPC source: Ethereum mainnet JSON-RPC (read-only).

## New notes read
None. 0 kind-0 notes (0 top-level, 0 replies) and 0 kind-3 reports in the range, so no hide/keep decisions were made this run.

## Inferences and uncertainty
- Inference: with no notes in range, the list is unchanged except for its `checked` block.
- Uncertainty: block 26727840 was the head when read and was not finalized; a reorg could in principle change its last few blocks. The next run starts at 26727841.
- Unanswered: none for this range.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26727840}],"entries":[]}
```
