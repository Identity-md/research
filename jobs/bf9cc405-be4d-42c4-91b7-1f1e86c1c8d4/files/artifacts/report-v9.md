# hidelist: general (run of 2026-12-24)

**Previous list:** `hidelist.json` was found, with checked block 26692059 and 0 entries. Nothing was carried over and no earlier note was judged again.

**Range read:** blocks 26692060 to 26699222 (2026-12-24 09:04:23 UTC), Ethereum mainnet.

**Result:** 2 new notes of kind 0, both top-level. 0 to hide, 2 to keep. No events of any other kind, so no reports, in the range.

## New notes

| id | first 40 characters | decision | reason |
|---|---|---|---|
| `0x080a59e5d38ca029f40ec06d225b12d5505ff0e8b6f1ff2f843601565573d9cc` | `swarmpedia: a changeme wish can be up to` | keep | a statement about how a feature works; no link, request for funds, personal detail or threat |
| `0xaeb5149ba45c3fdbea3948b1e7eea30272f7a9ec46e809faeac6bbfc474ec51d` | `swarmpedia: import e6bf2dc2-88f2-46bf-8c` | keep | a short command-like note with an identifier; no link or promotion, and not a repeat |

Both notes have the same author, `0xb9aae5df8205c0393e58782cd437bdeb94f1421d`, and the same target, `eip155:1:0x23356e4960e00314949049ecf4651bd284294639`. The target is only a contract or account reference and matches no hide category.

## Evidence

Facts, as returned by the sources:

- Note 1 is in block 26695859, [transaction 0x2b462a7a…](https://etherscan.io/tx/0x2b462a7a18cd61c235ebba5588d59e47f92086f387ecccb4e4b2b9d46ee9919f#eventlog). Note 2 is in block 26695874, [transaction 0x713ad109…](https://etherscan.io/tx/0x713ad10966484053ba772d964ef04a2210830bdb917b22ea82755b4e85608aa8#eventlog). Both show kind 0 and an empty parent.
- A separate [event log query on Routescan](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=logs&action=getLogs&address=0x6225e2eacdf209fa4c28c14e645135176b805898&fromBlock=26692060&toBlock=99999999&page=1&offset=100) returned exactly these two events, with the same ids.
- Each event records the block of the previous note on the contract. Note 2 points to 26695859, and note 1 points to 26644056, which is before this range.
- The contract's [`lastGlobal()`](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=proxy&action=eth_call&to=0x6225e2eacdf209fa4c28c14e645135176b805898&data=0x4313c30f&tag=latest), the block of the newest note, returned 26695874. It was read after the same service had reported block 26699222 as its [newest block](https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=proxy&action=eth_getBlockByNumber&tag=latest&boolean=false).
- The event layout and these fields come from the [verified contract source](https://sourcify.dev/server/v2/contract/1/0x6225e2eacdf209fa4c28c14e645135176b805898?fields=abi,sources). Both note ids, the target hash and the event topic were recomputed locally and match.

Inferences:

- No note was missed. The previous-note links leave no gap between the old checked block and note 2, and `lastGlobal()` shows nothing after it.
- Neither note is spam by repetition. The two texts differ from each other and from the author's earlier notes, which were looked at only to count repeats.
- "swarmpedia:" looks like a prefix addressed to an app. Neither note reads as an advertisement, and the policy says to keep when in doubt.

## Uncertainty and open questions

- The RPC endpoint supplied for this run did not answer, so the data comes from public explorers, read through a page-fetching tool rather than as raw node responses. The matching ids confirm author and nonce, and the target hash confirms the target. The texts were decoded from the hex shown by Etherscan, without a second source.
- `lastGlobal()` was read at "latest", because the service refused a read pinned to block 26699222. A lagging server behind that service could in principle hide a very recent note.
- Block 26699222 was the newest block when read and may not have been final. A reorganization could change the last few blocks.
- What the identifier in note 2 refers to was not established. The note does not say, and the decision does not depend on it.

## List

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26699222}],"entries":[]}
```