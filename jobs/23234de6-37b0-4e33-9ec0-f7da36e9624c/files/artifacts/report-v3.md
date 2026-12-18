# hidelist: general

**Result: there were no new notes to judge, so nothing was added. The list still has 0 entries.**

## Starting point

- `hidelist.json` was found at the top level of the workspace. Its `checked` block was **26649021** (2026-12-17 08:59:59 UTC) and it had 0 entries.
- This run covers blocks **26649022 to 26656211** inclusive (7,190 blocks). Block 26656211 was the newest block when read: 2026-12-18 09:02:47 UTC, hash `0xeac790c6df6fbbfda107e690d69f0498c861b0045be65adf9dc2fdd0b30378d9`.

## New notes read

Format: id, first 40 characters, hide or keep, reason.

None. The contract emitted no events of any kind in this range, so there were no top-level notes, replies or reports.

## Evidence (facts)

| Check | Blockscout | Routescan |
|---|---|---|
| All logs from the contract, 26649022 to 26656211 | [no logs found](https://eth.blockscout.com/api?module=logs&action=getLogs&fromBlock=26649022&toBlock=26656211&address=0x6225e2eacdf209fa4c28c14e645135176b805898) | [0 logs](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=logs&action=getLogs&fromBlock=26649022&toBlock=26656211&address=0x6225e2eacdf209fa4c28c14e645135176b805898) |
| Control: same query, started earlier at 26641859 | [3 logs](https://eth.blockscout.com/api?module=logs&action=getLogs&fromBlock=26641859&toBlock=26656211&address=0x6225e2eacdf209fa4c28c14e645135176b805898) | [3 logs, same transactions](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=logs&action=getLogs&fromBlock=26641859&toBlock=26656211&address=0x6225e2eacdf209fa4c28c14e645135176b805898) |

- The queries had no event or kind filter, so the empty result does not depend on decoding the kind correctly.
- The control shows that both services index this contract. Its 3 logs are in blocks 26644011, 26644023 and 26644056, all at or before the previous `checked` block. They belong to an earlier run and were not judged again.
- The empty-range query was repeated on both services when Blockscout's newest block was 26656216. Both were still empty.
- [Etherscan's contract page](https://etherscan.io/address/0x6225e2eacdf209fa4c28c14e645135176b805898) is consistent with this: 10 transactions in total, the latest in block 26644056.
- Block details: [26656211](https://eth.blockscout.com/api/v2/blocks/26656211), [26649021](https://eth.blockscout.com/api/v2/blocks/26649021).

## Inference

No Note event of kind 0 was emitted in the range. This follows from two separate indexers both returning no logs at all while both returning the known earlier ones.

## Uncertainty

- The data comes from public block explorers, not from a direct `eth_getLogs` call to an Ethereum node. The node endpoint provided for this run could not be reached. An omission shared by both explorers is unlikely but was not ruled out.
- The last few blocks were very recent and not yet finalized. If a chain reorganization later put a note into a block at or below 26656211, the next run would not see it, because it starts at 26656212.

## Unanswered questions

None that affect this list.

## List

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26656211}],"entries":[]}
```