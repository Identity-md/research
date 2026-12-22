# General hidelist

Found `hidelist.json` with checked block 26,677,722 and no prior entries.

I queried Ethereum mainnet with `eth_getLogs` for the [Sidenotes contract](https://etherscan.io/address/0x6225e2eacdf209fa4c28c14e645135176b805898#events) from [block 26,677,723](https://etherscan.io/block/26677723) through [block 26,684,901](https://etherscan.io/block/26684901), inclusive. The latter was the latest block at the scan cutoff on 22 December 2026 at 09:00:35 UTC.

Eight consecutive queries covering all 7,179 blocks returned zero logs with no topic filter. There were no kind 0 notes or replies to review and no additions to the list.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26684901}],"entries":[]}
```
