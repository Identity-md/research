# Sidenotes moderation · general

`hidelist.json` was found. Its previous checked block was `26663373`.

## Facts

- I read the Sidenotes `Note` event logs from Ethereum mainnet blocks `26663374` through `26670565`, the newest block returned at scan time by `https://rpc.flashbots.net`.
- That query returned no `Note` events, so it returned no kind-0 notes (top-level or replies) to list or moderate.
- The previous list had zero entries; those entries are retained unchanged.

## Inference

No new hide decisions are warranted because no new notes were returned in the bounded range.

## Uncertainty

This result is limited to the named contract, event signature, block range, and the public RPC response at scan time; it was not independently cross-checked with another provider.

## Unanswered questions

None within the requested scope.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26670565}],"entries":[]}
```
