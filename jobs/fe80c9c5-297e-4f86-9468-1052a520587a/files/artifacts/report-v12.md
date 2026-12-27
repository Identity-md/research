# hidelist: general

Fact: `hidelist.json` was found. Its prior checked block was `26713493`.

Fact: A read-only Ethereum mainnet JSON-RPC scan at `https://ethereum-rpc.publicnode.com` queried every `Note` event emitted by `0x6225e2eacdf209fa4c28c14e645135176b805898`, topic `0x94d608d7839641065dab138f6f1de153b120f8e2ab086f1b58f7a91c50e0197c`, from block `26713494` through snapshot block `26720637`. Its `eth_getLogs` result was empty, so there are no new kind-0 notes (top-level or replies) to list.

Inference: No new moderation decisions or entries are warranted; the prior empty entries array is preserved.

Uncertainty: The snapshot block was the provider's latest block at query time and was not independently finalized; an event added only after that snapshot will be considered by the next run.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26720637}],"entries":[]}
```
